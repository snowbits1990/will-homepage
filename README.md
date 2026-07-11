# Will · Personal Homepage

Single-page personal site for Will — HRBP in manufacturing.

## Stack
- Vanilla HTML + CSS (no build step)
- Google Fonts: Instrument Serif + Inter
- One avatar image (`avatar.png`)

## Files
- `index.html` — the page
- `avatar.png` — headshot
- `.gitignore` — excludes OS/editor junk

## Local preview
```bash
# from this folder
python -m http.server 19870
# then open http://localhost:19870/
```

Or just double-click `index.html` (some features like the cursor glow won't work over `file://`).

## Editing content
Open `index.html` in any editor. Key sections:
- Avatar `src` (around line 400)
- Name + period `<h1>` (~405)
- Role label (~410)
- English + Chinese tagline (~412-418)
- About paragraphs (~430-440)
- Social links at the bottom (~445-490)
- Footer copyright (~490)

## Deployment
Hosted on GitHub Pages: <https://snowbits.github.io/will-homepage/>

To redeploy after edits:
```bash
git add -A
git commit -m "Update content"
git push
```
GitHub Pages rebuilds automatically within ~30 seconds.