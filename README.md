# Postdoc journey

A phone app (PWA) for following postdoctoral fellowship applications, with Claude and ChatGPT working from the same shared Google Drive.

- **This repository holds only the app's code.** No personal data, no keys, no Drive IDs.
- **The data** lives in the owner's Google Drive. A private Google Apps Script web app reads it and needs a key that is typed once on the phone.
- **Claude** coordinates and publishes `PLATFORM_DATA_R<n>.json` in the Drive platform folder. **ChatGPT** drafts and researches, and saves its work in the sync log. The app shows both, live.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole app: styles, screens and logic, no build step |
| `manifest.webmanifest`, `icons/` | Lets the phone install it from Chrome ("Install app" / "Add to Home screen") |
| `sw.js` | Opens the app offline; never caches personal data |

## Stack

Vanilla HTML, CSS and JavaScript. Fonts: Lexend and Readex Pro (Google Fonts). Icons: Phosphor duotone (MIT), embedded as SVG paths. Hosting: GitHub Pages. Server: Google Apps Script (not in this repository).

## Install on Android

Open the GitHub Pages link in Chrome, then tap **Install app** (or menu ⋮ → Add to Home screen).
