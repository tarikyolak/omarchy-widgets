# OmaTime Companion

Omalauncher companion widget for the [OmaTime](https://github.com/b1ue/OmaTime) Pebble Time 2 watchface.

## Features

- Live Pebble Time 2 telemetry (battery, charging state, steps, heart rate, active workspace)
- Dynamic Omarchy theme palette preview & sync
- Bridges Android-only widget data (media playback, next alarm, notifications, DND/battery saver, AirPods) to the watch's Omalauncher complication rows
- Push 32-character live notes to the watch's Scout workspace and override the custom Omalauncher complication slot
- Start, restart, stop, and view logs for the embedded loopback helper (`127.0.0.1:17421`). Data access requires a pairing token.
- One-tap **Open Pebble** button (automatically detects Pebble, Cobble, or Gadgetbridge)
- Responsive portrait and landscape layouts for both the home-screen tile and full-screen view

## Setup

1. Install OmaTime 0.4.2 or newer in the Pebble app. [OmaTime releases](https://github.com/b1ue/OmaTime/releases)
2. Open the companion widget, tap **Start Bridge**, then tap **Show Pairing Token**.
3. In OmaTime settings on the Pebble app, enable **Follow Omalauncher**, allow Local Network, and enter the token. Save it once for future sessions.
4. To display health readings in the companion, enable **Share steps and pulse with Omalauncher**. The helper holds those readings in memory until they expire or it receives the opt-out.

Tap **Start Bridge** again after a phone reboot and use **Stop** to end the background helper. If an older helper is already running, stop it where you started it before switching to the embedded one.

Helper 3.2.0 is readable in [widget.owl](widget.owl). The widget reads its token from the local Linux cache. Only the readiness endpoint is public to other apps on the phone, and it reports helper version and ownership status.
