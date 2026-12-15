# Cultural & Recipes — GitHub Pages PWA (v9)

## What's Fixed in v9
- **Explicit `&headers=1` on Google Sheets `gviz` CSV Query (`index.html`):** Prevents Google Visualization API from auto-merging rows 1–99 into a multi-row header when a newly added row (like *Autosmile* by `@`) populates previously empty URL/Notes columns. Includes an automatic fallback to `/export?format=csv&gid=0` if malformed headers are ever returned.
- **Last-Known-Good Local Snapshot (`index.html`):** Caches valid sheet syncs in `localStorage` so a failed fetch never wipes out the songlist.
- **Filter Reset & `file://` Guard (`index.html`):** Clears stale browser-restored search text on page load, adds a **Reset Filters** button, and displays a clear notice if opened directly via `file://`.
- **Clean Service Worker (`sw.js`):** Bumps cache to `cultural-recipes-pwa-v9` and removes the missing `./icon.svg` entry from `APP_SHELL` so updates install cleanly.
