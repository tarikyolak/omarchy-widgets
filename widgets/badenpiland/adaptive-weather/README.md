# Adaptive Weather

A minimal, standalone weather widget powered by [Open-Meteo](https://open-meteo.com/) that adapts to whatever size you drag it to — revealing more data naturally as you resize.

## Progressive Sizing (`1x1` to `6x6+`)

Layouts adapt smoothly to the tile's dp dimensions (`tileWidth` / `tileHeight`):

- **`1x1`**: Weather icon and current temperature
- **`2x1` – `6x1` (slim bar)**: Icon, temperature, and high/low; wider bars add condition, city, upcoming hourly temperatures, and feels-like
- **`2x2`**: Location, icon, large temperature, condition, and high/low
- **`3x2` – `6x2`**: Hero view plus a clean metrics strip (`feels`, `wind`, `rain`, expanding to `humidity` and `uv` as width grows)
- **`3x3` – `6x3`**: Adds an hourly forecast strip (3–6 upcoming steps)
- **`3x4` – `6x5`**: Adds a multi-day forecast (3–7 days) with rain probability and temperature range bars
- **`4x6` – `6x6+`**: Adds a sunrise/sunset, pressure, and visibility footer

## Customizable Location & Units

Tap the tile to open the full-screen view:

- **Forecast tab**: 24-hour temperature curve, 7-day forecast, atmospheric details, pull-to-refresh, and a quick `°F` / `°C` toggle
- **Location & units tab**:
  - **Location**: Auto mode (phone GPS with reverse geocoding, or a lookup of your IP address) or any custom city via live Open-Meteo city search
  - **Units**: One-tap `auto` / `metric` / `imperial` presets or independent settings for temperature (`°C`/`°F`), wind (`km/h`, `mph`, `m/s`, `kn`), precipitation (`mm`/`in`), pressure (`hPa`/`inHg`), and clock (`12h`/`24h`)

## Requirements

None — runs directly from Android HTTP (`requires { pacman: [] }`, no Linux packages or companion app needed).

## Services it contacts

- [Open-Meteo](https://open-meteo.com/) for the forecast and the city search, with coordinates rounded to two decimals
- [BigDataCloud](https://www.bigdatacloud.com/) for the name of your place, with the same rounded coordinates, once you allow location
- [geojs.io](https://www.geojs.io/) for a rough location from your IP address while location isn't allowed
