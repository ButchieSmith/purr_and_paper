# 04 — Art direction and asset pipeline

**Approved:** layered papercraft, genuine 2D, implied depth. **Proposed:** palette and production settings.

## Art brief

A handmade picture-book stage: cut paper silhouettes, soft fiber grain, visible folded edges, offset shadows and layers moving at different speeds. Nintendo's paper aesthetic is a high-level reference only. Create original cats, proportions, environments, icons, lettering and animations; do not copy characters, assets or signature layouts.

| Palette role | Suggested swatch |
|---|---|
| Cream paper | `#F3E8D4` |
| Ink / readable outline | `#433B35` |
| Sage forest | `#8EA68A` |
| Deep fern | `#546F5B` |
| Cardboard | `#B99670` |
| Clay accent | `#CC826F` |
| Sky | `#AFCBD1` |
| Warm gold | `#EAC57E` |

## Layer stack

| Back to front | Parallax factor* | Function |
|---|---:|---|
| Sky and distant silhouettes | 0–0.15 | Quiet background |
| Far hills / trees | 0.25 | Establish depth |
| Mid-ground foliage | 0.55 | Biome identity |
| Gameplay geometry and actors | 1.0 | Readable collision plane |
| Small foreground cutouts | 1.15 | Framing, not obstruction |
| UI | Screen space | Controls and information |

*Starting factors multiply camera displacement, not world positions. Keep gameplay camera independent of decoration. Use consistent z bands and sorting; never let a foreground prop obscure a required interaction, hazard or cat. Offer reduced parallax.

## Paper construction

Use irregular cut edges sparingly; clear collision silhouette takes priority. Bake a small down-right shadow into reusable sprites where practical or use a simple shared shadow sprite. Avoid large translucent full-screen textures and expensive dynamic lights. For folding, animate sprite scale/rotation around a hinge, switch frames at edge-on moments and keep collision state authoritative. Add paper rustle, soft paw taps and little meows; no intrusive audio loop.

### Cat kit

One modular silhouette with optional coat colors, ears, tail, expressions and accessories. Suggested animations: idle/blink, walk/run, jump rise/fall/land, crouch/stack, paw interact, push, tether, respawn/unfold. Start with idle, run, jump, land and interact. Use shared pivots/anchors so cosmetics align. No stat differences between coats. Avoid color-only distinction: each cat can have a unique name/icon and optional accessory.

## Asset conventions

- Keep source artwork in `art-source/` (SVG/Krita/Aseprite as chosen); export runtime assets into `assets/`. Commit source and attribution; use Git LFS only if needed for large binaries.
- Start with 32 px logical tiles, 64 px art tiles (2×) as a hypothesis; select a single consistent scale after device tests. A proposed logical viewport is 960×540 landscape with safe-area adaptation. Avoid stretching on non-16:9 screens.
- Export transparent PNG with consistent padding, origin and color treatment; group sprites into atlases by biome/usage. Avoid gigantic atlases; begin with 1024 or 2048 px pages and profile texture memory. Use texture profiles only after verifying artifacts on devices.
- File names: `forest_tree_far_01.png`, `bridge_fold_open.png`, `cat_body_idle_01.png`. Keep source paths stable and inventory licenses (creator, source URL, license, modification, date).
- Use Defold default render pipeline first, z ordering, sprites, tilemaps and camera/parallax scripts. Add custom shaders only where a measured or visual need exists.

## First art deliverable

One 16:9 greybox-to-art comparison room: two distinct cats, three background layers, grassy cardboard platform, folding bridge, switch and exit, with usable controls. Verify legibility at actual phone scale, motion readability, seams, and frame timings. This document is a brief, not a supplied final asset pack.

References: [Defold rendering](https://defold.com/manuals/render/), [graphics and assets manuals](https://defold.com/manuals/), [tilemaps](https://defold.com/manuals/tilemap/).
