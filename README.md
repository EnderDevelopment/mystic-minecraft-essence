# Stylistic Animated Lighting

A client-side Minecraft resource pack art set that adds warm, subtle animated lighting to torches, lanterns and glowstone while preserving a classic pixel-art palette. The look stays true to vanilla Minecraft: blocky crisp edges, soft warm glow layers and looping color shifts instead of realistic shaders. Everything is purely visual and runs fully client side — no server plugin, no mods, no gameplay changes.

## Included assets

- `assets/textures/torch_flame.svg` — flickering torch flame with a bobbing hot core.
- `assets/textures/lantern_glow.svg` — pulsing lantern flame with a soft outer glow halo.
- `assets/textures/glowstone_shimmer.svg` — shifting highlight patches across the glowstone surface.
- `assets/gui/lighting_effects_preview.svg` — animated preview artwork of the lighting style.
- `pack.mcmeta` — Java resource pack metadata (pack_format 34; adjust for your Java version).

## Install

1. Place this project folder in your `.minecraft/resourcepacks` directory, or zip the folder contents (`pack.mcmeta` and `assets/` at the top level of the ZIP).
2. Open Minecraft Java Edition, go to Options → Resource Packs, and enable the pack.
3. Important: vanilla Minecraft loads PNG textures, not SVG. Use an SVG-capable resource pack workflow or a converter (e.g. rasterize the SVGs to PNG at their native resolutions of 16x16, 32x32, etc.) and place the PNGs in the matching texture paths before enabling the pack in-game.
4. Bedrock Edition users need their own `manifest.json` and PNG conversion before the pack will load.

## Use

1. After enabling the pack, load or create any world — no server-side setup is needed.
2. Place torches, lanterns or glowstone and observe the animated flicker, pulse and shimmer effects.
3. All effects are local artwork only; other players see them only if they also have the pack installed.
4. To tweak the look, edit the SVG animation timings or colors and re-rasterize to PNG.

---

More Minecraft texture projects by EnderDevelopment: https://github.com/EnderDevelopment

Project page: https://dash.enderdevelopment.com/community/122545b0-bb17-4c7e-87e1-8446ba1c1407?utm_source=github&utm_medium=readme&utm_campaign=auto_publish&utm_content=122545b0-bb17-4c7e-87e1-8446ba1c1407
