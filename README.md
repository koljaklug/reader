# Speed Reader

A single-file, static RSVP (Rapid Serial Visual Presentation) speed reader: it flashes one word at a time in a fixed spot on screen so your eyes never move, letting you read well beyond normal scanning speed.

Live site: https://koljaklug.github.io/reader/
Repo: https://github.com/koljaklug/reader

## What it is

`index.html` is the entire application — no build step, no `npm install`, no bundler, no server-side logic. It's plain HTML/CSS/JavaScript that can be opened directly from disk or hosted anywhere that serves static files. The only external dependency is [pdf.js](https://mozilla.github.io/pdf.js/), loaded from a CDN, and only when a PDF is actually uploaded.

## Features

- **Paste or upload.** Paste text directly, or upload a `.txt` or `.pdf` file. PDF text is extracted entirely client-side.
- **200–800 WPM.** A slider sets reading speed, with a live word count and estimated reading time before you start.
- **Distraction-free reading mode.** Click "Start Reading" to go full-screen: black background, one word at a time in white, nothing else on screen except a small &times; in the corner to exit.
- **Optimal recognition point (ORP).** Each word's pivot letter — the one your eye should land on — is highlighted in red and horizontally fixed at the same screen position for every word, so your eyes stay still while words change under them. Word length sets the pivot position; very long words shrink to fit instead of overflowing.
- **Read aloud, synced to the screen.** An optional voice toggle uses the browser's built-in Web Speech API to speak each word as it's shown. With voice on, *speech drives the pace*: the next word only appears once the current word finishes being spoken, so the word on screen is always the word you hear. The WPM slider controls the speech rate directly, and a name-matching heuristic prefers a male-sounding voice (e.g. "David", "Daniel", "Google UK English Male") over whatever the browser's default happens to be — the setup screen shows which voice was picked once it's loaded.
- **Keyboard and mouse shortcuts**, not on-screen buttons, to keep reading mode distraction-free:
  | Action | Control |
  |---|---|
  | Pause / resume | Click the word, or press `Space` |
  | Step one word back/forward | `←` / `→` (also speaks the word, if voice is on) |
  | Exit reading mode | `Esc`, or click the &times; |
- **Remembers your settings.** Your last WPM and voice on/off choice are saved in `localStorage` for next time.

## How the pacing works

**Silent mode** doesn't give every word the same slice of time. Instead, each word's display time is proportional to its length relative to the average word length of the pasted text — a long word lingers, a short word flicks by — while the *average* pace across the whole text still comes out to exactly the WPM you set (some words take a bit more time, some a bit less, and it nets out). A floor keeps one-letter words from flashing by unreadably fast; a deliberately loose ceiling only steps in for a genuinely pathological outlier (e.g. one 80-character compound word or URL), since a tight ceiling would fight the averaging the same way the floor already does for very short words. On ordinary prose the measured average pace lands within a fraction of a percent of the slider's WPM.

**Voice mode** doesn't use that timer at all — each word is spoken with a `SpeechSynthesisUtterance`, and the display only advances to the next word in that utterance's `onend` callback. The WPM slider is translated into a speech `rate` (rate `1` ≈ a natural ~175 WPM in most engines), so turning the slider up both speaks and advances faster. A short safety timeout guards against the rare case where a browser's speech engine silently never fires `onend`.

**Why this matters:** natural, comprehensible speech tops out well below 800 WPM. With voice on, you'll notice speech (and therefore the whole reading pace) can't get as fast or sound as natural at the top of the slider's range — that's an inherent TTS limit, not a bug. Silent mode isn't affected and supports the full 200–800 WPM range.

## Voice selection

The Web Speech API exposes no real "gender" field on a voice, so picking a male-sounding one is a name-matching heuristic: among the browser's installed English voices, it looks for common names used by Chrome, Edge, Safari and Firefox for male voices (e.g. `Male`, `David`, `Daniel`, `Alex`, `Fred`, `George`, `Mark`) and falls back to the browser's own default voice if none match. Which voices are actually installed — and therefore which one gets picked, and how natural it sounds — is entirely up to the browser and OS; there's no way to bundle or guarantee a specific voice from a static web page.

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
