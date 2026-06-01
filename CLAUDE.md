# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**イワケの大冒険** (Iwake's Great Adventure) — a Japanese gamified excuse generator. Users pick or type a "pinch situation" and the app calls the Gemini API to generate a quirky, endearing Japanese excuse.

## Running the App

No build step or package manager. Open `index.html` directly in a browser, or serve it with any static file server:

```bash
python3 -m http.server 8080
# then visit http://localhost:8080
```

## Architecture

The entire app lives in a single file: **`index.html`** (~783 lines), structured as:

- **Lines 1–461**: `<head>` with ~460 lines of embedded CSS (CSS variables for theming, custom animations, responsive layout)
- **Lines 463–781**: `<script>` block containing all application logic

### Screen Routing

Navigation is handled by `renderScreen(screenName, data)`, which:
1. Clears `document.body.innerHTML` entirely
2. Calls `applyRandomColors()` to pick one of 5 color palettes
3. Injects the matching HTML template string and re-attaches all event listeners

The four screen names are: `'title'`, `'pinchSelection'`, `'inputPinch'`, `'excuseGenerator'`.

HTML for each screen is defined as template-literal constants at the top of the script (`titleScreenHtml`, `pinchSituationsHtml`, `inputPinchHtml`, `excuseGeneratorHtml`). Because `renderScreen` wipes the DOM on every transition, **event listeners must be re-registered inside `renderScreen` each time a screen is rendered** — there is no persistent DOM.

### State

A single module-level variable `currentPinchSituation` (string) holds the selected or typed situation across screen transitions.

### Gemini API Integration

`generateExcuse(situation)` is defined inside the `'excuseGenerator'` branch of `renderScreen`. It:
- POSTs to `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.0-flash:generateContent`
- Requests 30 excuses as a JSON array (`{"excuses": [...]}`) using `responseMimeType: "application/json"` and a `responseSchema`
- Displays one randomly selected excuse from the returned array

The API key is hardcoded in the client-side JS at line 717. To change models or the prompt, edit the `apiUrl` and `prompt` variables inside `generateExcuse`.

### Color Theming

`colorPalettes` (array of 5 objects) defines gradient colors for buttons and backgrounds. `applyRandomColors()` picks one at random and sets CSS custom properties (`--body-bg`, `--container-bg`, `--button-gradient-start`, etc.) on `document.documentElement`. All styled elements reference these variables, so the entire UI re-themes on every screen transition.

## External Dependencies (CDN only)

| Dependency | Purpose |
|---|---|
| `https://cdn.tailwindcss.com` | Utility classes used in dynamically created elements |
| Google Fonts — M PLUS Rounded 1c, Mochiy Pop P One | Japanese UI typography |
| Gemini API (`generativelanguage.googleapis.com`) | AI excuse generation |

## Key Conventions

- **No framework, no bundler.** All JS is vanilla; avoid introducing npm or build tooling.
- **Single-file constraint.** CSS, JS, and HTML all live in `index.html`.
- **Re-render, don't patch.** The routing pattern always replaces the full body; do not try to surgically update the DOM between screens.
- **Japanese UI strings.** All user-visible text is in Japanese. Keep additions consistent with this.
- **Social sharing** uses `window.open` with Twitter intent URLs and LINE share URLs, constructed from the currently displayed excuse text.
