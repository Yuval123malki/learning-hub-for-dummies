# Architecture, Pedagogy & UX Blueprint

## 1. Zero-Build Static Directory Layout (`hub/`)

Keep the app 100% static (no bundler required) so it runs via any local HTTP server, GitHub Pages, or Cloudflare Pages immediately:

```text
hub/
├── index.html                 # RTL Hebrew shell, KaTeX CDN, PWA meta, ?v= cache-busted scripts
├── styles.css                 # Base layout, components, highlighter, print crash-sheet CSS
├── editorial.css              # Editorial color tokens, typography, per-course accents, dark mode
├── mobile-ios.css             # iPhone Safari + PWA bottom tab bar, sheets, KaTeX cards, compact nav
├── manifest.webmanifest       # PWA standalone metadata
├── robots.txt                 # User-agent: * / Disallow: /
├── _headers                   # /* -> X-Robots-Tag: noindex, nofollow
├── _worker.js                 # Optional Cloudflare Pages Worker for /api/auth/* & /api/sync/* (KV)
├── assets/
│   ├── icons/                 # apple-touch-icon.png (180), icon-192.png, icon-512.png, favicon-32.png
│   ├── exams/                 # Extracted past-exam figures & diagrams
│   ├── assignments/           # Assignment figures
│   ├── audio/                 # Optional Extra B: section MP3 narrations
│   └── videos/                # Optional Extra A: NotebookLM MP4s (+faststart, <24 MB)
├── data/
│   ├── course.js              # Multi-course registry + default course metadata
│   ├── video-manifest.js      # Maps section IDs -> [{ title, src }]
│   ├── audio-manifest.js      # Optional audio mapping
│   └── <course-id>/
│       ├── course.js          # Syllabus units, grading, glossary, printable crashSheetHtml
│       ├── lectures/<id>.js   # Sections, callouts, traps, formulas, inline quiz questions
│       ├── assignments.js     # Homework walkthroughs
│       └── exams.js           # Past-exam bank with data-driven priority tiers & evidence
└── js/
    ├── icons.js               # Crisp inline SVG icon library
    ├── math-render.js         # Auto-detects formula blocks & renders crisp KaTeX cards
    ├── cloud-sync.js          # Username+password login, pull/push KV sync, resume toast
    ├── study-tools.js         # Floating glossary, cross-node highlighter, notes notebook, crash sheet
    ├── simulators.js          # Course-specific interactive labs
    ├── tts.js                 # Audio/TTS playback + Media Session API (Lock Screen controls)
    ├── exam-hub.js            # Filterable exam bank, Single-Card Focus Mode, zoomable lightbox
    ├── mobile-ios.js          # Bottom 5-tab bar, draggable bottom sheets, pull-up next lecture
    └── app.js                 # Router, per-course localStorage state, auto-resume location
```

## 2. Pedagogical Content Rules

- **Explain Every Concept First**: Before any formula, algorithm, or comparison table, include a concise intuitive box ("מה זה בעצם X?") explaining the concept from scratch.
- **Section Footer (Bottom of Every Section)**:
  - `סמני כהובן` (marks section completed, updates course progress bar).
  - `יש לחזור על זה` (flags section into a prominent **"דורש חזרה"** review queue on the Course Dashboard with 1-tap jump links).
- **Optional Per-Section Inline Quick-Check**:
  - Collapsed by default (`בדיקת הבנה קצרה על הפרק (לא חובה)`).
  - Must ONLY test material already taught in or before that section!
  - Always normalize quiz fields cleanly (`q.question || q.q || q.prompt`, `q.correct ?? q.answer`) so nothing ever renders `"undefined"`.
- **Lecture Bottom Navigation**:
  - Primary CTA button: `מעבר להרצאה הבאה: <next title>` (`46–48px` height).
  - Compact secondary buttons (`44px` height): `המשיכי למיקוד ושאלות מבחן` and `תרגלי במעבדות האינטראקטיביות`.
  - Aggressive bottom pull-up gesture on touch screens showing a floating progress pill that transitions straight to the next lecture on release.

## 3. Data-Driven Past-Exam Ranking Methodology

Never guess which questions matter. When analyzing past exams:
1. Parse every exam file (PDF/DOCX/JSON) and extract questions, year/semester/moed, topic tags, and embedded diagrams.
2. Compute a transparent score per question/topic using:
   - **Cross-exam frequency**: How many distinct exam dates tested the same concept/trap.
   - **Recency weight**: Higher weight for recent semesters.
   - **Syllabus / Exam Focus / Assignment overlap**: Bonus when explicitly mentioned in focus sheets or homework.
3. Assign clear tiers (`🔴 קריטי למבחן` / `🟠 חשוב מאוד` / `🟢 תרגול משלים`) and display the exact data justification (e.g., `"הופיע ב-5 מתוך 6 מועדים אחרונים + מופיע במיקוד"`).

## 4. Rock-Solid Highlighter (Desktop + iPhone Safari)

Always implement these 5 safeguards in `js/study-tools.js`:
1. **Live Context (`activeCtx`)**: Never freeze the first course's `ctx` in a closure — always update `activeCtx` on every `applyAllHighlights` call so switching courses or syncing from cloud never writes highlights to a stale state object.
2. **Touch + Desktop Events**: Listen to `selectionchange` (debounced ~110ms) + `mouseup` + `touchend`.
3. **iPhone Docked Bar**: On mobile viewports (`<= 900px`), dock `.hl-toolbar.hl-mobile-dock` cleanly right above the bottom tab bar so it NEVER collides with iOS Safari's native Copy/Look Up callout menu. Trigger actions on `pointerdown` + `click` (deduplicated) with `e.preventDefault()` so selection isn't lost before tap registers.
4. **Cross-Node Highlighting**: Walk all highlightable text nodes inside `.study-body`, concatenate into a position map (with whitespace-normalized fallback + optional `offset` disambiguation), and wrap each overlapping text-node slice individually in `<mark class="hl-mark hl-<color>" data-hl-id="...">`. This guarantees selections spanning `<strong>`, `<code>`, `<em>`, or `.gloss-term` never fail.
5. **Never Gets Stuck + 1-Tap Edit/Remove**: Auto-hide on collapsed selection, `Escape`, desktop scroll, outside tap, and route navigation, plus an explicit `✕` button. Clicking any existing `<mark>` opens the same bar in edit mode (change color or remove all sibling segments in 1 tap — no blocking `window.confirm()`).

## 5. Mandatory Pre-Deploy QA Checklist

Before reporting completion to the user, verify in the live browser at BOTH **`402×874`** (iPhone 17 Pro) and **`1280×800`** (Desktop):
- Zero JS console errors and zero HTTP `>= 400` responses.
- `document.body.scrollWidth <= window.innerWidth` (0 horizontal overflow on mobile).
- Bottom navigation buttons have compact height (`40–60px`), not stretched.
- KaTeX formulas render cleanly without clipping or RTL inversion.
- Highlighter creates, edits, and removes cross-node highlights on both mobile and desktop, persists after course switching, and dismisses cleanly on `Escape` / scroll.
- If videos/audio/sync are enabled: every MP4 returns HTTP `200` `video/mp4`, and `/api/health` returns `{"ok":true,"kv":true}`.
