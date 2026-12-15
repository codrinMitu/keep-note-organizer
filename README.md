# Cultural & Recipes — GitHub Pages PWA (v5)

## What's New in v5
1. **Romania (`RO`) Apple Music Storefront:** Queries Apple Music with `country=RO` and rewrites `/us/` catalog/embed URLs to `/ro/` so embeds match a Romanian Apple Music subscription.
2. **Check as Watched / Added → Text-Only Archive:** Every active card has a **✓ Added** (Music), **✓ Watched** (Watch & Read), or **✓ Done** (Recipes & Misc) button that immediately relegates the item into the **Archive** tab, where only clean text appears (no embeds or media players), with a **Restore** button to uncheck anytime.
3. **Collapsible Section Headers:** Each tab groups its items under clear section headers (**Songs**, **Albums**, **Artists**, **Playlists**, **TV Shows**, **Movies**, **Books**, **Misc Cultural**, **Recipes**, **Resources**, **Personal Notes**) containing the list beneath.

## Setup & Update Instructions
1. **Deploy to GitHub Pages:**
   - Upload `index.html`, `manifest.json`, `sw.js`, `icon.svg`, and `README.md` directly to the root (`/`) of your repository (replacing earlier files).
2. **Hard-Refresh After Deployment:**
   - Wait ~60 seconds for GitHub Pages Actions to finish, then hard-refresh (`Cmd + Shift + R` on Mac or `Ctrl + Shift + R` on Windows) so `sw.js` updates to `cultural-recipes-pwa-v5`.
