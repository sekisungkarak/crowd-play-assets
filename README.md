# CrowdPlay Assets

Public lightweight sprite assets for the **CrowdPlay** OBS Studio plugin.

## Chibi Hero Sprites

- `chibi/<hero_slug>.png`: **256×256** transparent 2D chibi sprites for all **134 / 134** Mobile Legends heroes (~21 KB each, ~2.83 MB total).
- Used by the dedicated **`CrowdPlay Chibi HUD`** OBS source for full-body Kill & Die animations (kept independent from viewer Help/Troll alerts on **`CrowdPlay Chaos HUD`**).

## Setup in OBS Studio

1. Add the **`CrowdPlay Chibi HUD`** source to your OBS scene and place it wherever you want Kill/Die chibi overlays to appear.
2. Open **Tools -> CrowdPlay -> Settings -> Safety & Overlay** and click **Download All Heroes** to pre-sync all 134 sprites in one click (missing heroes also auto-download on demand during matches).
3. Optional: click **Open Chibi Folder** to replace any `<hero_slug>.png` with your own custom artwork.
