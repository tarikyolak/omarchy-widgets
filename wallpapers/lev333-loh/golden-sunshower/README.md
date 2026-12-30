# Golden Sunshower

A warm, sunlit rain live wallpaper for [Omalauncher](https://github.com/SimonSchubert/omalauncher): golden crepuscular rays pouring through backlit clouds over a misty mountain valley and rain-rippled lake, with refracting raindrops landing and trickling down the glass.

## Highlights

- **Sunlit valley & rippled lake:** Three atmospheric mountain ridges receding into golden rain mist above a reflective lake with shimmering sunlight and expanding raindrop ripples.
- **Refracting glass raindrops:** Multi-layered raindrops land on the screen, trickle downward with natural sticky-slip motion and wet micro-bead trails, and optically refract the sky and mountains behind them with warm specular highlights and amber caustics.
- **Theme-aware & living:** Weaves your Omarchy theme's accent and warm tones into the golden-hour palette, shifts subtly with phone tilt (`android.motion`), deepens gently at night (`clock every 1m`), and glows warmer while charging (`android.battery`).
- **Smooth & battery-friendly:** Pure procedural AGSL shader (tiny loop budget, zero external assets) running at `20 fps` and resting at `0 fps` when battery saver is enabled (`fps: modes.saver ? 0 : 20`).

## Privacy

- Wallpaper-only (`owl: 32`): no internet access, no shell commands, no external packages, and no personal data. Reads only `clock`, `android.modes`, `android.motion`, and `android.battery`.

## License

MIT
