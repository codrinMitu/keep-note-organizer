# Cultural & Recipes — GitHub Pages PWA (v7)

## What's Fixed in v7
- **Embeds Remain Enabled in Zen Browser:** Embeds stay active by default in Zen Browser (`noEmbedMode` defaults to `false`), while keeping the **No Embeds** toggle button in the header so you can hide embeds manually anytime.
- **Reliable Spotify Fallback & Download Later Action:** Uses CORS-safe JSONP catalog lookup + Spotify URL resolution for songs not matched on Apple Music (`RO`), surfacing the **⬇ Download Later** button on fallback songs and adding them to the **Download Later** tab.
