# Speed Reader

A single-file, static RSVP (Rapid Serial Visual Presentation) speed reader, in the spirit of the [readrrr](https://www.readrrr.app/) app: it flashes one word at a time in a fixed spot on screen so your eyes never move, letting you read well beyond normal scanning speed.

Live site: https://koljaklug.github.io/reader/
Repo: https://github.com/koljaklug/reader

## What it is

`index.html` is the entire application — no build step, no `npm install`, no bundler, no server-side logic. It's plain HTML/CSS/JavaScript that can be opened directly from disk or hosted anywhere that serves static files. The only external dependency is [pdf.js](https://mozilla.github.io/pdf.js/), loaded from a CDN, and only when a PDF is actually uploaded.

## Features

- **Paste or upload.** Paste text directly, or upload a `.txt` or `.pdf` file. PDF text is extracted entirely client-side.
- **200–800 WPM.** A slider sets reading speed, with a live word count and estimated reading time before you start.
- **Distraction-free reading mode.** Click "Start Reading" to go full-screen: black background, one word at a time in white, nothing else on screen except a small &times; in the corner to exit.
- **Optimal recognition point (ORP).** Each word's pivot letter — the one your eye should land on — is highlighted in red and horizontally fixed at the same screen position for every word, so your eyes stay still while words change under them. Word length sets the pivot position; very long words shrink to fit instead of overflowing.
- **Read aloud, synced to the screen.** An optional voice toggle uses the browser's built-in Web Speech API to speak each word as it's shown. With voice on, *speech drives the pace*: the next word only appears once the current word finishes being spoken, so the word on screen is always the word you hear. The WPM slider controls the speech rate directly.
- **Keyboard and mouse shortcuts**, not on-screen buttons, to keep reading mode distraction-free:
  | Action | Control |
  |---|---|
  | Pause / resume | Click the word, or press `Space` |
  | Step one word back/forward | `←` / `→` (also speaks the word, if voice is on) |
  | Exit reading mode | `Esc`, or click the &times; |
- **Remembers your settings.** Your last WPM and voice on/off choice are saved in `localStorage` for next time.

## How the pacing works

**Silent mode** uses a per-word timer based on the chosen WPM, with small adjustments so the *real* average pace tracks the slider instead of drifting: longer words and short words nudge the delay up or down from a 1x baseline, and sentence-ending punctuation (`.`, `!`, `?`) adds a bit more pause than a comma or semicolon.

**Voice mode** doesn't use that timer at all — each word is spoken with a `SpeechSynthesisUtterance`, and the display only advances to the next word in that utterance's `onend` callback. The WPM slider is translated into a speech `rate` (rate `1` ≈ a natural ~175 WPM in most engines), so turning the slider up both speaks and advances faster. A short safety timeout guards against the rare case where a browser's speech engine silently never fires `onend`.

**Why this matters:** natural, comprehensible speech tops out well below 800 WPM. With voice on, you'll notice speech (and therefore the whole reading pace) can't get as fast or sound as natural at the top of the slider's range — that's an inherent TTS limit, not a bug. Silent mode isn't affected and supports the full 200–800 WPM range.

## Browser support

Everything works in any modern browser. The one exception is the voice toggle, which needs [Web Speech API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Speech_API) support (`window.speechSynthesis`) — where it's unavailable, the toggle is automatically disabled with a note, and the rest of the app is unaffected.

## Running locally

No build step needed — just serve the folder:

```bash
git clone https://github.com/koljaklug/reader.git
cd reader
python3 -m http.server 8080
```

Then open `http://localhost:8080`.

Or just open `index.html` directly in a browser — everything except PDF upload (which needs `http(s)://`, not `file://`, for the CDN script and worker to load reliably) works from disk too.

## Deploying

Hosted via GitHub Pages from the `main` branch root:

1. On GitHub: **Settings → Pages → Source → Deploy from a branch**, branch `main`, folder `/ (root)`.
2. Push to `main` — GitHub Pages rebuilds automatically (usually within 1–2 minutes).
3. Visit `https://koljaklug.github.io/reader/`.

```bash
git add index.html
git commit -m "..."
git push
```

## File structure

```
reader/
├── index.html   # the entire app — setup screen, reading mode, PDF extraction, voice sync
└── README.md    # this file
```

## Known quirks

- **pdf.js is loaded on demand**, injected as a `<script>` tag only once a PDF is actually selected, so plain-text sessions never pay for it. If that load fails (offline, CDN blocked), uploading a PDF will show an error, but pasting text still works fine.
- **Scanned/image-only PDFs** have no extractable text layer — the app detects this (empty extraction) and tells you to paste the text instead, rather than silently doing nothing.
- **Voice quality and rate limits are entirely up to the browser/OS's installed voices** — there's no way to guarantee a specific voice or a perfectly natural sound at high speeds; this is a fundamental limit of the Web Speech API, not something this app can work around.
- The whole app is one file with no build step, no tests, and no type checking. Verify changes by serving locally and clicking through the UI (or checking the browser console for errors) before pushing.
