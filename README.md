# Cultural & Recipes — GitHub Pages PWA (v4)

## Setup Instructions
1. **Make your Google Sheet readable by the app:**
   - Open your **Cultural & Recipes** Google Sheet (`https://docs.google.com/spreadsheets/d/16PqKrByC3ZIcEChCzpXyKVEp2fPGjgWJxLWgabl-RSA/edit`).
   - Click **Share** (top right) and set General Access to **Anyone with the link → Viewer**.
2. **Deploy to GitHub Pages:**
   - Create a new GitHub repository (e.g. `cultural-recipes`).
   - Upload `index.html`, `manifest.json`, `sw.js`, `icon.svg`, and `README.md` directly to the root (`/`) of the repository (replacing any earlier files).
   - Go to **Settings → Pages**, set **Source** to `Deploy from a branch`, select `main` / `/ (root)`, and click **Save**.
3. **Install as an App:**
   - Open your GitHub Pages URL (`https://<your-username>.github.io/cultural-recipes/`).
   - Sign into `music.apple.com` in that same browser so every Apple Music widget shows full playback and the **`+` (Add to Library)** button.
   - Click **+ Install App** (or **Share → Add to Home Screen** on iOS/Safari) to use it as a standalone app.

## Built-in Edge-Case & Exception Handling (v4)
- **RFC-4180 CSV Line-Break Fix:** Properly escaped `\r\n`, `\n`, and `\r` row-ending checks in `parseCSV()` so CSV exports from Google Sheets parse cleanly without JavaScript syntax errors.
- **New, Aliased, or Missing Categories:** Normalizes casing and aliases (`Books / Literature`, `Podcasts`, etc.) to canonical categories, dynamically creates filter options and `New Category` badges for brand-new category names, and groups blank cells under `Uncategorized`.
- **Failed Apple Music Searches:** Runs a two-pass search (exact title/artist, then cleaned title without parentheticals), avoids caching network errors, and provides per-card **Retry**, **Search Apple Music ↗**, and header **↻ Re-check Apple Music** buttons.
- **Incorrect or Mismatched CSV Links:** Repairs schemeless URLs, flags malformed URLs with a warning badge instead of broken links, auto-routes non-Apple links out of the `Apple Music URL` column (and Apple links out of `External URL`), and provides a **Wrong link?** button on each card to bypass bad CSV links.
