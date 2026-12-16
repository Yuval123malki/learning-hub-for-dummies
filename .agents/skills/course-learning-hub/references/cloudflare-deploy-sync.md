# Free Hosting & Cross-Device Cloud Sync (Cloudflare Pages + KV)

## Why Cloudflare Pages?
- **100% Free** (unlimited bandwidth, global CDN, automatic HTTPS).
- **Private / Unlisted**: Adding `<meta name="robots" content="noindex, nofollow" />`, `robots.txt` (`Disallow: /`), and `_headers` (`X-Robots-Tag: noindex, nofollow`) keeps the site out of Google search results while letting the student share the link privately with classmates and open it on their phone.
- **Native Video Streaming**: Static MP4 files under `25 MiB` each serve directly with `Content-Type: video/mp4` and HTTP `206` byte-range seeking for smooth iPhone Safari playback (no credit card / R2 required).
- **Built-in Free Cloud Sync**: A single `hub/_worker.js` file bound to a free Cloudflare KV namespace (`SYNC_KV`) gives lightweight username + password sync across phone and computer — plus auto-resume to the exact lecture, tab, and scroll position!

## Step-by-Step Deployment Procedure

### 1. Privacy Headers & Robots
Ensure `hub/` contains:
- `hub/robots.txt`:
  ```text
  User-agent: *
  Disallow: /
  ```
- `hub/_headers`:
  ```text
  /*
    X-Robots-Tag: noindex, nofollow
  ```
- `<meta name="robots" content="noindex, nofollow" />` in `hub/index.html`.

### 2. Cloud Sync Worker (`hub/_worker.js`) + KV Binding
- Create a KV namespace named `SYNC_KV` in Cloudflare and bind it as `SYNC_KV` on the Pages project's production (and preview) environment.
- Implement these minimal JSON endpoints in `hub/_worker.js` (and pass all non-`/api/*` requests directly to `env.ASSETS.fetch(request)`):
  - `GET /api/health` → `{ ok: true, kv: Boolean(env.SYNC_KV), ts }`
  - `POST /api/auth/register` → `{ username, password, payload? }`
  - `POST /api/auth/login` → `{ username, password }`
  - `POST /api/sync/pull` → `{ username, token }`
  - `POST /api/sync/push` → `{ username, token, payload }` (cap payload at ~900 KB)
- Compute a deterministic salted SHA-256 auth token (`SHA-256("hub-v1::" + normalizedUsername + "::" + password)`), store user records under `user:<normalizedUsername>`, and merge local + cloud progress safely (union of completed sections, review flags, highlights, notes, quiz answers; latest timestamp wins for `lastLocation`).

### 3. Safe Upload & Deployment Rules
- **Cache-Busting**: Update `?v=<date>` query strings on modified `.css` / `.js` tags in `hub/index.html` so iOS Safari standalone PWAs immediately fetch updates.
- **CRITICAL — HTTP `206 Partial Content` Range Streaming for Videos/Audio in `_worker.js`**:
  - Cloudflare Pages' `env.ASSETS.fetch(request)` inside `_worker.js` strips/ignores `Range: bytes=...` headers and returns `HTTP 200` without `Accept-Ranges: bytes`, which breaks video seeking/scrubbing on Desktop Chrome!
  - Always intercept `/assets/videos/` and `/assets/audio/` in `_worker.js` before falling through to `env.ASSETS.fetch(request)`: cache the asset in `caches.default`, parse `Range: bytes=start-end` (capping open-ended `bytes=start-` to a 2 MB chunk), and return proper RFC-7233 `HTTP 206 Partial Content` + `Accept-Ranges: bytes` + `Content-Range: bytes start-end/total` + `Content-Length`!
- **Include `_worker.js` & `_headers` on EVERY Deployment**: When deploying via Cloudflare Pages Direct Upload API (or `wrangler pages deploy hub`), NEVER omit `_worker.js` or `_headers` — otherwise `/api/*` sync endpoints silently break!
- **Pre-Flight Asset Check**: When using the Direct Upload API, always read the manifest directly from the generated JSON file (never hand-type hashes), ensure `.mp4` assets are uploaded with `contentType: "video/mp4"`, and verify `/pages/assets/check-missing` returns `[]` before calling `POST /deployments`.
- **Post-Deploy Check**: Verify `https://<project>.pages.dev/api/health` returns `{"ok":true,"kv":true}`.

## Zero-Account Simpler Alternatives (Static Only — No Cloud Sync)
If a student only wants static hosting without setting up Cloudflare KV:
- **GitHub Pages** (free, push `hub/` to a repo and enable Pages in Settings).
- **Netlify Drop** (drag-and-drop the `hub/` folder onto `app.netlify.com/drop`).
*(Note: Progress still saves locally in each device's `localStorage`, just without phone↔computer sync.)*
