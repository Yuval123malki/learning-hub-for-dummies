# Optional Extras Playbooks

Activate each playbook ONLY when the user explicitly requests that extra feature.

---

## Extra A — NotebookLM Chapter Video Overviews (Hebrew)

Generate detailed Hebrew explainer videos (`סרטון הסבר`) for every chapter directly from the user's NotebookLM account, optimize them for fast iPhone Safari streaming, and embed them in the matching study sections.

### Procedure
1. **Prepare Complete Text Source Packets**:
   - Export each chapter's full study content (definitions, examples, formulas, exam traps) as clean `.txt` source packets.
   - **Split dense chapters** (e.g., 6+ dense sections) into 2 balanced parts (`Part 1: Secs 1–4`, `Part 2: Secs 5–8`) so NotebookLM covers every topic in full depth without skipping details.
   - Stage `.txt` packets in `<Artifact Directory>/browser_sandbox/references/` so the browser subagent can read them via `read_file`.
2. **Connect to NotebookLM**:
   - Always open **`https://notebook.google.com/`** (NOT `notebooklm.google.com`, which often bounces through blocked login redirects).
   - If the user is not signed in, pause and ask the user to sign in inside the visible browser pane, then resume the SAME browser subagent via `send_message`.
3. **Create One Notebook Per Course & Add Sources**:
   - Never attempt `setInputFiles` on Google domains (blocked on auth origins). Instead, paste each `.txt` packet via NotebookLM's native **`הוספת מקור` → `טקסט שהועתק`** (Copied Text) dialog and rename each source clearly (e.g., `l1_p1 — הרצאה 1 חלק 1`).
4. **Generate Hebrew Explainer Videos**:
   - Check ONLY ONE source checkbox at a time.
   - Open Studio → `סקירה בווידאו` customize (pencil icon) → Format: **`סרטון הסבר`** (Explainer, NOT Brief/`קצר`) → Language: **`עברית`** → Detailed Hebrew focus prompt instructing deep coverage of every concept, example, and exam trap in that unit.
   - **Daily Quota Handling**: NotebookLM Pro enforces a daily AI video cap (and schedules excess videos into a queue after reset time). If the user ran with `/goal`, schedule a wakeup timer (`schedule` tool) ~20 minutes after the displayed quota reset time to download scheduled videos and finish remaining units automatically.
5. **Download, Verify & Optimize for iPhone Safari**:
   - Always verify each downloaded file's duration with `ffprobe` (and extract a title frame if filenames were stripped of non-ASCII Hebrew characters) BEFORE encoding to prevent mismatched/duplicate videos!
   - Encode every MP4 for fast iOS streaming and `< 25 MiB` Cloudflare Pages compatibility:
     ```bash
     ffmpeg -y -i "<raw>" \
       -vf "scale='min(1280,iw)':-2" -r 24 \
       -c:v libx264 -preset fast -crf 28 -tune stillimage -pix_fmt yuv420p \
       -c:a aac -b:a 96k -movflags +faststart \
       "hub/assets/videos/<slug>.mp4"
     ```
   - Register every video in `hub/data/video-manifest.js` mapped to its exact starting section ID (`l1-s1`, `l1-s5`, etc.), render `<video controls playsinline preload="metadata">`, deploy, and verify HTTP `200` `video/mp4`.

---

## Extra B — Hebrew Audio Narration / TTS (הקראה)

- Present the user clear options before building:
  1. **Pre-generated Neural Hebrew MP3s** (e.g., Microsoft Edge-TTS `he-IL-HilaNeural` / `he-IL-AvriNeural` via Python script `generate_audio.py`, saved to `hub/assets/audio/<secId>.mp3` and registered in `data/audio-manifest.js`) — natural voice, works offline and identically on iPhone!
  2. **Browser Web Speech API** — zero file size, instant fallback if MP3 is missing.
- Always implement **Media Session API** (`navigator.mediaSession`) in `js/tts.js` so iPhone Lock Screen & Dynamic Island show the current lecture/section title and play/pause/next/prev controls, plus playback speed (`0.85x`–`1.75x`) and continuous auto-advance across sections.

---

## Extra C — Authenticated Course Website MCQ Scraper

When the user has an official course portal with practice MCQs behind login:
1. Open the portal URL in a dedicated `browser` subagent.
2. Pause and ask the user to enter their username/password directly in the visible browser pane (never ask the user to paste their password in chat!).
3. Once signed in, resume the same browser subagent to navigate through every unit/quiz page, extract questions + choices + correct answers + explanations into structured JSON, deduplicate, and merge into `hub/data/<course>/exams.js` with full data-driven ranking.

---

## Extra D — Mac `.app` One-Click Local Launcher

When the user wants offline desktop access on macOS without opening Terminal:
1. Generate a clean custom app icon (`.png` → `.icns` via `iconutil`).
2. Create `<AppName>.app/Contents/MacOS/launcher` + `Info.plist` that checks if a local Python `http.server` is already listening on a chosen port (e.g., `8765`), starts it rooted at `hub/` if not, and opens `http://127.0.0.1:8765` in the default browser.
3. Verify the `.app` launches cleanly and opens the Hub with 0 errors.
