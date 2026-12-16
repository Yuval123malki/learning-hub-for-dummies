# Editorial & Apple-HIG Design System (Anti-Vibe-Coding)

Never ship default "AI / vibe-coding" aesthetics (neon purple-to-cyan gradients, heavy glowing drop shadows, random emojis inside every heading/button, bloated cards, or unreadable decorative fonts).

## 1. Visual Identity & Surfaces

- **Light Mode — Warm Archival Paper** (reduces eye strain during long exam study sessions):
  - `--bg: #f8f7f4` (warm paper canvas)
  - `--sidebar-bg: #f1efe9`
  - `--surface: #ffffff` (cards)
  - `--surface-2: #f4f2ec` (subtle inset callouts & formula trays)
  - `--border: rgba(23, 22, 20, 0.09)` | `--border-strong: rgba(23, 22, 20, 0.16)`
  - `--text: #171614` | `--text-secondary: #4e4b45` | `--text-muted: #7a766d`
- **Dark Mode — Warm Obsidian** (NOT cold blue-slate SaaS dark mode):
  - Deep warm charcoal `#141413` background, `#1d1c1a` elevated cards, crisp off-white `#f2f0ea` ink, subtle hairline borders `rgba(255,255,255,0.09)`.
- **Per-Course Signature Accent Ink** (`[data-course="<id>"]` overrides `--accent`):
  - Course 1 (e.g. ML): Deep Oxford Ink `#27407a`
  - Course 2 (e.g. DB): Deep Archival Teal `#145959`
  - Course 3 (e.g. PTM): Deep Burgundy `#7d2e38`
  - Additional courses: Forest `#1b5e3c`, Slate Indigo `#3b3c7a`, Ochre Bronze `#8a4f12`
  - Keep soft tints at `8%` alpha and semantic borders at `22%` alpha.

## 2. Typography (Readable Hebrew + Crisp Math/Code)

- **UI & Headings**: `'Heebo', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif` (weights 400–800). Avoid decorative or serif Hebrew display fonts that degrade scanability at small sizes.
- **Code & Technical Identifiers**: `'JetBrains Mono', ui-monospace, SFMono-Regular, Menlo, monospace`.
- **Math Formulas**: Render via **KaTeX** (`katex.min.css` + `katex.min.js`) inside centered LTR-isolated (`.math-katex-eq { direction: ltr; unicode-bidi: isolate; overflow-x: auto; }`) formula cards with a clear Hebrew top caption so formulas never break or render crooked in RTL Hebrew text on mobile!
- **Paragraph Rhythm**: `line-height: 1.72` on desktop, `1.65` on mobile, generous whitespace between concept blocks, concise scannable bullet points with bold lead-ins.

## 3. Iconography & Restraint

- Use a dedicated inline SVG icon helper (`js/icons.js`, `stroke-width: 1.7`, crisp `15–18px` icons) for navigation, buttons, and tabs instead of emoji spam.
- Reserve subtle color dots or tiny icons for status pills (e.g. CSS color circles `#fde047`, `#6ee7b7`, `#f9a8d4` in the highlighter toolbar).

## 4. iPhone Safari & Standalone PWA Craft

- Always include `viewport-fit=cover`, `apple-mobile-web-app-capable="yes"`, `apple-mobile-web-app-status-bar-style="black-translucent"`, `manifest.webmanifest`, and custom `180x180` / `192x192` / `512x512` PNG icons.
- Respect all safe-area insets: `env(safe-area-inset-top)`, `env(safe-area-inset-bottom)`, `left`, `right`.
- **Touch targets**: `min-height: 44px` on interactive mobile controls, `touch-action: manipulation`, `-webkit-tap-highlight-color: transparent`.
- **CRITICAL Flexbox Pitfall to Avoid**:
  - NEVER keep `flex: 1 1 200px` on buttons inside a container that switches to `flex-direction: column` on mobile — `flex-basis: 200px` becomes `200px` **height**! Always use `display: grid` or explicitly set `flex: 0 0 auto; height: auto; min-height: 44px;` on stacked mobile buttons.
- **Toasts**: Use compact single-line floating pills (`border-radius: 14px; white-space: nowrap;`) positioned cleanly above the bottom tab bar and FAB without overlapping.
- **Mobile Mini-Player**: Avoid `left: 50%; transform: translateX(-50%)` combined with wide fixed widths that clip on `390–402px` screens; anchor with `left: 10px; right: 10px; width: auto;`.
