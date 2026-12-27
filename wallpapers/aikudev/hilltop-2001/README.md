# Hilltop 2001

A lag-free 90s VGA pixel-art animated live wallpaper for [Omalauncher](https://github.com/SimonSchubert/omalauncher) inspired by early-2000s rolling meadow desktops.

## Highlights

- **Fine PC-98 / 90s VGA pixel art:** 10-tone cerulean sky and 9-tone sunlit emerald-lime hills with narrow seam-only ordered Bayer dithering, organic cloud-shadow pools, a subtle CRT scanline sheen, a grounded split-rail wooden fence, and tiny wildflowers.
- **Zero-lag 60 fps animation:** No shaders and no `every frame` loops — only one lossless `4×` pixel-art backdrop, four billowing 6-shade cumulus cloud sprites drifting in parallax across an open skyline, flapping birds, swaying grass tufts, and drifting pollen specks (~40 KB total).
- **Day, dusk & starry night:** Shifts smoothly with the clock (`clock every 1m`), lighting up warm dusk tones around sunset/sunrise and twinkling pixel stars at night.
- **Battery friendly:** Holds still at `0 fps` when battery saver is enabled (`fps: modes.saver ? 0 : 60`).

## Privacy

- Wallpaper-only (`owl: 32`): no internet access, no shell commands, no external packages, and no personal data. Reads only `clock` and `android.modes` (for battery saver).

## License

MIT
