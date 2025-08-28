# Tilbud Landing Page (Static)
A static, high-converting *Tilbud* (Offer) page for a window cleaning business. Built with Tailwind (CDN) so you can deploy instantly on Vercel without a build step.

## Quick Start
1. **Download** the ZIP from ChatGPT.
2. Unzip and open the folder.
3. Open `index.html` locally to preview.

## Deploy to GitHub + Vercel
```bash
# inside the folder
git init
git add .
git commit -m "Initial commit: tilbud landing page"
# Create a repo on GitHub (or use GitHub CLI)
# then add your remote (example)
git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin main
```
- Go to Vercel → **New Project** → Import your GitHub repo → **Framework Preset: Other** (static).
- Root directory: repository root (where `index.html` lives).
- No build command, no output directory (static hosting).

## Customize
- Replace `/assets/logo.svg` and `/assets/hero.svg` with your brand images.
- Edit the form `action` to your provider (Formspree, GHL Webhook, Make/Zapier, etc.).
- Update phone, email, areas, and **schema.org** JSON-LD in `<head>`.

## Notes
- This uses the Tailwind CDN for speed of setup. For larger sites, switch to a build-based Tailwind setup.
- All copy here is original and generic; adapt to your tone and offers.
