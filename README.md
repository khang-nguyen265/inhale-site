# inhale-site

Support &amp; Privacy pages for **Inhale: Guided Breathwork** — static HTML, hosted on GitHub Pages.

- `index.html` — Support page (contact, FAQ, links)
- `privacy.html` — Privacy Policy
- `.nojekyll` — tells GitHub Pages to serve files as-is (no Jekyll build)

## Deploy with GitHub Pages

1. Create a new GitHub repo named `inhale-site` and push this folder to it:
   ```bash
   git init
   git add .
   git commit -m "Inhale support site"
   git branch -M main
   git remote add origin https://github.com/<your-username>/inhale-site.git
   git push -u origin main
   ```
2. On GitHub: **Settings → Pages → Build and deployment**
   - Source: **Deploy from a branch**
   - Branch: **main** · Folder: **/ (root)** → **Save**
3. Wait ~1 minute. Your pages will be live at:
   - Support:  `https://<your-username>.github.io/inhale-site/`
   - Privacy:  `https://<your-username>.github.io/inhale-site/privacy.html`

## Use in App Store Connect

- **Support URL** → `https://<your-username>.github.io/inhale-site/`
- **Privacy Policy URL** (App Information) → `https://<your-username>.github.io/inhale-site/privacy.html`

## Editing

Plain HTML + inline CSS, no build step. Edit the files and push — Pages redeploys automatically.
Update the contact email or copyright name by find-and-replacing in both HTML files.
