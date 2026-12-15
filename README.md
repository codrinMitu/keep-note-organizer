# Cultural & Recipes — GitHub Pages PWA (v6)

## What's New in v6
- **No-Embed Mode for Zen Browser:** Adds a **No Embeds** toggle in the header (automatically enabled when Zen Browser is detected) to hide audio `<iframe>` embeds cleanly while keeping one-click **Apple Music ↗** and **Spotify ↗** links.
- **Spotify Search Fallback:** When a track, album, or playlist is not matched on Apple Music (`RO`), searches Spotify as a fallback and mounts a Spotify embed (`open.spotify.com/embed/...`) or direct Spotify search link.
- **Download Later Tab & Action:** Songs with a Spotify embed include a **⬇ Download Later** button alongside **✓ Added** (Archive), saving items to a dedicated **Download Later** tab.

## Deployment
1. Extract `cultural-recipes-github-pages-pwa-v6.zip` and upload `index.html`, `manifest.json`, `sw.js`, `icon.svg`, and `README.md` to the root (`/`) of your GitHub repository.
2. Wait ~60 seconds for GitHub Pages Actions to finish, then hard-refresh (`Cmd + Shift + R` or `Ctrl + Shift + R`).
