# Mahima Upadhyay — Portfolio

A single-page portfolio site (`index.html`, no build step) themed around a phone lock screen — status bar, live IST clock, and notification cards that surface the highlights, with Play-Store-style cards for projects.

## Files
- `index.html` — the whole site (HTML + CSS + JS in one file)
- `Mahima_Upadhyay_Resume.pdf` — résumé, linked from the "Résumé" buttons

## Deploy to GitHub Pages (5 minutes)

1. **Create a new repo** on GitHub → [github.com/new](https://github.com/new)
   - Name it anything, e.g. `portfolio` (for a URL like `username.github.io/portfolio`) or `username.github.io` (for a URL that's just `username.github.io`)
   - Keep it **Public**, don't initialize with a README (this folder already has one)

2. **Push this folder** to it:
   ```bash
   cd portfolio
   git init
   git add .
   git commit -m "Initial portfolio"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<repo-name>.git
   git push -u origin main
   ```

3. **Turn on Pages**:
   - Go to the repo on GitHub → **Settings** → **Pages**
   - Under "Build and deployment", set **Source** to `Deploy from a branch`
   - Branch: `main`, folder: `/ (root)` → **Save**
   - Wait ~1 minute, then your site is live at:
     - `https://<your-username>.github.io/<repo-name>/` (or `https://<your-username>.github.io/` if you named the repo `<your-username>.github.io`)

## Updating content later
Everything — text, links, the résumé filename — lives in `index.html`. Open it in any editor, edit the relevant section, commit, and push; Pages redeploys automatically within a minute or two.

To swap the résumé, replace `Mahima_Upadhyay_Resume.pdf` with a new PDF of the same filename (or update the `href` in the "Résumé" buttons in `index.html` if you rename it).
