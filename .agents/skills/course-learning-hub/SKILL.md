---
name: course-learning-hub
description: >-
  Builds, upgrades, and deploys an interactive, phone-first (iPhone Safari PWA)
  multi-course university Learning Hub website directly from raw course folders
  (syllabus, slides, Word/PDF lecture summaries, transcripts, past exams,
  assignments, and exam focus sheets). Use when a student asks to create a
  study website from course materials, add new lectures/courses, rank past-exam
  questions using data analysis, add study tools (glossary tooltips, persistent
  highlighter, personal notes, printable one-page crash sheet, KaTeX formulas),
  optimize for iPhone Safari / Add to Home Screen, deploy for free with
  cross-device Cloud Sync, or run optional extras (NotebookLM chapter videos,
  Hebrew audio narration, authenticated course-site MCQ scraping, or a Mac
  launcher app).
---

# Course Learning Hub Builder Skill

Transform raw university course files into a calm, editorial, mobile-native Learning Hub — with **zero missed syllabus material**, intuitive **"explain before using"** pedagogy, data-driven exam prioritization, and zero generic "vibe-coding" clutter.

## Core Principles (Always Enforce)

1. **Zero Missed Material**: Read every uploaded file in the user's course folder (PDF, DOCX, PPTX, TXT, MD, images, archives). Cross-check against the syllabus so no concept, formula, edge case, or lecturer trap is omitted.
2. **Explain Before Using**: Never introduce an equation, acronym, or theorem before explaining *what it is and why it exists* in plain, intuitive language with a concrete everyday example.
3. **Intentional Editorial Design (Anti-Vibe-Coding)**: Follow [design-system.md](./references/design-system.md). Warm archival paper surfaces, crisp readable Hebrew/LTR typography (`Heebo` + `JetBrains Mono`), subtle per-course ink accents, zero neon gradients, zero emoji spam in UI chrome.
4. **iPhone & Standalone PWA First**: Follow [architecture-and-ux.md](./references/architecture-and-ux.md). Design for iPhone Safari + "Add to Home Screen" (`402×874` / `390×844`), zero horizontal overflow, clean compact buttons (`44–48px` height), KaTeX math cards, and a touch-friendly cross-node highlighter.
5. **Data-Driven Exam Ranking (Never Guess)**: When past exams are provided, compute frequency, recency, and syllabus/focus alignment across all years to assign transparent priority tiers (`חובה`, `חשוב מאוד`, `טוב לדעת`) with explicit evidence counts.
6. **Verify Before Declaring Done**: Syntax-check all JS (`node -c`), and verify desktop (`1280×800`) + mobile (`402×874`) rendering, zero console errors, zero horizontal overflow, and interactive controls in the built-in browser.

## Standard Workflow

### Phase 1 — Inventory & Plan
1. Scan the user's course folder(s) (`my-courses/` or any folder the user points to) and inspect every file: syllabus, lecture decks/docs, transcripts, past exams, assignments, and exam focus sheets.
2. Extract raw text and embedded diagrams/images (e.g., via Python `python-docx`, `pypdf`/`pdfplumber`, `python-pptx`, or `unzip` for `.docx`/`.pptx` media) into clean structured assets under `hub/assets/`.
3. Organize the course structure strictly according to the syllabus units (if provided) and list any missing lectures or ambiguities cleanly.

### Phase 2 — Build Static Zero-Build Multi-Course Hub (`hub/`)
Read [architecture-and-ux.md](./references/architecture-and-ux.md) and [design-system.md](./references/design-system.md) before writing code.
- Create a zero-build static web app under `hub/` (`index.html`, `styles.css`, `editorial.css`, `mobile-ios.css`, `manifest.webmanifest`, `robots.txt`, `_headers`, `js/`, `data/`).
- Include by default:
  - **Multi-Course Portal + Per-Course Dashboard** (syllabus map, readiness %, "Needs Review" queue).
  - **Per-Lecture Deep Study View**: full structured sections, intuitive "explain first" callouts, KaTeX textbook-grade formulas, lecturer exam traps, optional per-section inline quick-check quiz (only testable on already-taught material), bottom `סמני כהובן` + `יש לחזור על זה` footer, and primary `מעבר להרצאה הבאה` button + aggressive bottom pull-up gesture.
  - **Study Tools**: Floating Glossary Tooltips (hover on desktop, bottom sheet on phone), Cross-Node Persistent Highlighter + Personal Notes Notebook (works on Desktop & iPhone Safari without ever getting stuck), and Printable One-Page Crash Sheet (`@media print` PDF).
  - **Interactive Labs & Simulators**: 2–4 domain-appropriate visual simulators tailored to the course's core concepts.
  - **Past Exams Hub**: Extracted real questions + diagram lightbox (zoomable on phone), Single-Card Focus Mode on mobile, and data-driven importance ranking with evidence badges.

### Phase 3 — Incremental Updates (Adding New Lectures / Courses)
When the user uploads new files:
1. Diff the course folder against existing `hub/data/` files.
2. Summarize detected new/moved files briefly if major reorganization occurred, or add the new lecture section(s) cleanly without overwriting existing progress keys.
3. Re-run exam frequency ranking if new past exams were added, and bump `?v=` cache-busting query params in `hub/index.html`.

### Phase 4 — Free Deployment & Cross-Device Cloud Sync
When the user asks to publish online for free and/or sync progress between phone and computer, read [cloudflare-deploy-sync.md](./references/cloudflare-deploy-sync.md).
- Default recommendation: **Cloudflare Pages** (free, private `noindex, nofollow`, custom `<name>.pages.dev` URL) + **`_worker.js` bound to a KV namespace (`SYNC_KV`)** for lightweight username+password sync & auto-resume last scroll position.
- Always include `_worker.js` and `_headers` on every Pages deployment and verify `/api/health` returns `{"ok":true,"kv":true}`.

### Phase 5 — Optional Extras (Only When Requested)
Read [extras-playbooks.md](./references/extras-playbooks.md) when the user pastes an Extra prompt:
- **Extra A — NotebookLM Chapter Video Overviews**: Generate detailed Hebrew explainer videos per chapter (splitting dense chapters), compress with `ffmpeg` (`+faststart`, `<24 MB`), and embed via `data/video-manifest.js`.
- **Extra B — Hebrew Audio Narration / TTS**: Pre-generate neural Hebrew MP3s per section + Web Speech fallback + Media Session API for iPhone Lock Screen / Dynamic Island controls.
- **Extra C — Course Website MCQ Scraper**: Open the authenticated course portal in the browser subagent, pause for the user to enter their password, then extract all MCQs into the course's exam bank.
- **Extra D — Mac `.app` Local Launcher**: Package a one-click macOS `.app` bundle with a custom icon that starts a local HTTP server and opens the Hub.
