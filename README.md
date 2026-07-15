# DreamDeck — landing site

A single-file, inline-styled static landing page for the **DreamDeck** Android app: a dream journal with quick capture, a swipeable card deck of past dreams, a symbol dictionary, and insights on recurring themes.

## Structure

- `index.html` — the entire site (all styles inline, no external CSS/JS/CDNs)
- `logo.png` — brand mark (referenced by the nav and footer)
- `package.json` — uses [`serve`](https://www.npmjs.com/package/serve) to host the static file
- `railway.json` — Railway deploy config (NIXPACKS + `npm start`)

## Run locally

```bash
npm install
npm start
```

Then open [http://localhost:3000](http://localhost:3000).

The `PORT` env var is respected (Railway sets it automatically in production).
