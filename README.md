# Landmark Property Photo Checklist

Internal-only field checklist for Landmark leasing agents. A single self-contained HTML page that leasing agents add to their iPhone home screen and use during property photo shoots. The checklist hands off to OneDrive for photo uploads.

## What's in this folder

- `index.html` — the entire checklist (self-contained, no external dependencies)
- `vercel.json` — sets a `noindex` header so search engines don't list this URL, plus a 5-minute cache so updates push quickly
- `README.md` — this file

## How to deploy

**Option A — Vercel CLI**
```bash
cd vercel-deploy
vercel --prod
```
Choose the Landmark Vercel team/scope when prompted. First deploy creates the project; subsequent runs update it.

**Option B — Import as a Git repo**
1. Push this folder to a GitHub repo (e.g. `landmark/photo-checklist`)
2. In the Vercel dashboard: Add New → Project → import the repo
3. Framework Preset: **Other** (no build step needed)
4. Deploy

## Updating the checklist

Replace `index.html` with the new version, then either:
- Run `vercel --prod` again (CLI path), or
- Commit and push to the linked Git repo (auto-deploys)

The `Cache-Control` header is set to 5 minutes, so updates reach all installed home-screen icons quickly.

## URL notes

- The page sets `noindex` so it won't be discoverable via search engines
- Treat the URL as internal — share via Slack/email to leasing agents, not public-facing
- No login required; agents only need to be signed into their Landmark OneDrive account on their iPhone for the upload step to work

## Contact

Haley Vander Wel · haley@muljat.com
