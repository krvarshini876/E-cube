# E³ — Explain, Explore, Evolve (MVP)

Teach a topic to AI classmates, answer their doubts, get feedback. One static file, no server.

## Deploy on GitHub Pages
1. Create a new public repo (e.g. `e3-mvp`) and upload `index.html` and this README.
2. Repo **Settings → Pages → Build from branch → `main` / root → Save**.
3. After about a minute your link is `https://<your-username>.github.io/e3-mvp/`. Paste it (or a QR code of it) on slide 3.

## Before you present
- In `index.html`, set `CONFIG.WAITLIST_URL` to your Google Form link.
- Use Chrome or Edge for the Speak button. Typing works everywhere.

## AI mode
Demo mode works with no key (built-in topic checks for Java inheritance, binary search, photosynthesis). To get real AI doubts and feedback, paste an Anthropic API key on the Teach page. It is kept in that browser tab only. Never commit a key to the repo. For a public launch, move AI calls to a small backend.

## Not in this MVP
Study rooms, partner matching and accounts. Progress is saved only in the browser (localStorage).
