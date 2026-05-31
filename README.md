# BATMAN: Shadow Warden — Graphic Novel

A self-contained, single-file interactive graphic novel reader.
Everything (all comic pages) is embedded directly in `index.html`. No build step, no dependencies.

## Deploy to Vercel

### Option A — Drag & drop (easiest)
1. Go to https://vercel.com  → log in.
2. New Project → "Deploy" → drag this whole folder (or the .zip) into the upload box.
3. Vercel auto-detects a static site. Click **Deploy**.
4. Done — you get a live URL like `shadow-warden.vercel.app`.

### Option B — Vercel CLI
```
npm i -g vercel
cd shadow-warden-site
vercel
```
Follow the prompts (accept defaults). Then `vercel --prod` to publish.

### Option C — GitHub
1. Push this folder to a GitHub repo.
2. In Vercel: New Project → Import the repo → Deploy.

## Files
- `index.html` — the entire comic (open it locally in any browser too)
- `vercel.json` — basic static hosting config (clean URLs + caching)

## Updating chapters later
Replace the embedded image data in `index.html`, or ask Claude to rebuild it with new pages, then redeploy.
