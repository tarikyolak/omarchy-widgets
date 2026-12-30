# Model Status

Monitor availability, time to first text (TTFT) and response-header latency for
models from up to three OpenAI-compatible API providers on a home-screen tile
and its full-screen view.

## Setup

Tap the tile to open the full-screen view. Select a slot and open **SETTINGS**
to configure it. Each slot has its own:

- **Display name** — shown on the slot tab and status card;
- **Base URL** — for example `https://api.example.com/v1`; a bare host gets
  `/v1` appended automatically;
- **API key** — optional, stored as secret widget state and bound to the exact
  HTTPS Base URL it was entered for;
- **Parallel requests** — how many models are probed at once (1–16).

 A slot is enabled as soon as it has a Base URL. Providers that need no key can
 leave the key field empty. Changing a Base URL invalidates its saved key until
 a new key is entered or the old key is removed.

 **TEST CONNECTION** checks the Base URL, TLS and API key with `GET /models`
 without using chat credits. A typed key stays a draft until **SAVE**; canceling
 or leaving settings discards it without touching the active key. Removing a
 saved key is reversible before **SAVE** and persistent after it. **SAVE**
 updates the slot atomically.

 **LOAD CATALOG** loads the provider's model catalog, and **REFRESH** loads it again. **CHECK** runs a confirmed full
check of the current chat candidates. **CHECK SELECTED** checks only chosen
models; **CHECK ALL** runs all ready slots. Requests stop when a provider
returns an authentication or quota error; a rate-limited model is retried up to
three times.

## What it shows

- **Availability** — answered, failed, inconclusive and unchecked models. The
  home tile uses a static current-state bar and counters, so it does not show a
  placeholder trend animation while no live results exist.
- **TTFT** — time from sending a streamed chat completion to the first
  non-empty text in an SSE `data:` event. SSE keepalive comments do not count.
  A non-streaming fallback records full-reply time separately.
- **Ping** — time until the provider returns response headers.
- **Per-model list** — status, reason, HTTP code, TTFT, header latency and
  timestamps, with filters, search and one-tap copy.
- **Charts** — a TTFT bucket chart and the share of answered models after each
  completed full check, retaining the last 48 full checks.
- **Freshness** — catalog age, last full-check time, and a warning when results
  are partial or older than one hour.

## Requirements and privacy

The widget declares `python`, `openssl` and `ca-certificates` in `requires`.
Each catalog load or CHECK starts a short-lived local helper. It listens only on
`127.0.0.1` at port 18766, 18767 or 18768, creates a loopback certificate
under the widget's cache directory, and accepts exactly one HTTPS handshake
whose certificate pin is supplied to the widget. The listener is shut down
before the helper contacts the configured provider. State and progress are
written under a per-widget cache directory in
`~/.cache/omalauncher-model-status/v2`; no helper process or listener remains
between checks.

API keys stay in secret widget states. They are sent only in the pinned local
handshake, then used by the helper as an `Authorization` header for the
configured provider. The helper does not put keys, credentials or upstream
response bodies in result files or logs. A provider URL and key are never
hardcoded in the widget.

## Themes

 Tap the theme button in the slot's settings screen to cycle through the
 launcher's Standard theme, **Paper** (warm and light) and **Amber** (amber on
 black). The full-screen view runs at 24 fps during checks, connection tests
 and transient copy/notice feedback, slows to 8 fps when idle and 6 fps in
 Android battery saver; the home tile remains static when idle.

 ## Changelog

### 1.4

- Expanded the coffee tip plaque with a network picker for TRON and Ethereum,
  payment QR codes, copy feedback, a share action and wallet/explorer shortcuts.
- Made the whole home tile open the full-screen view and let the TTFT chart use
  the tile's free space; tightened the availability counters and action bar.
- Combined the Models/Charts header with catalog age and a catalog refresh
  action, added a compact filter/sort row, vector checkmarks in the model list,
  a theme button in slot settings, and streamlined settings/confirmation actions.
- Included the 1.3.1 fixes: keys saved before 1.3 keep working, and **SET UP**
  opens Settings from the tile.

### 1.3.1

- Keys saved before 1.3 keep working, and **SET UP** opens Settings from the
  tile.
- Rate-limited models are retried up to three times.

### 1.3

 - Reworked the home tile and full-screen view with a compact header, slot tabs,
   contextual actions, a status banner, temporary notices and Models/Charts
   tabs.
 - Redesigned provider settings with per-slot draft keys, explicit **SAVE** and
   **CANCEL**, reversible key removal, atomic saving, URL/key binding checks
   and an in-form **TEST CONNECTION** action.
 - Added localized connection-test results and timeout handling. Test
   credentials use the same pinned loopback handshake and never enter command
   arguments or result files.
 - Made animation adaptive: 24 fps during checks, tests and transient feedback,
   8 fps when idle and 6 fps in battery saver.
 - Fixed relative age labels for full checks and catalogs, and removed the
   redundant provider map.

 ### 1.2.1

- The ring, charts and provider map move only while a check runs, on the tile
  and in the full-screen view, to save battery.

### 1.2

- Replaced the idle home-tile graph animation with current availability
  counters and a state bar, so the compact tile reflects real probe results.
- Bound saved API keys to their HTTPS Base URL and a configuration revision;
  changing the URL invalidates the old key.
- Added catalog loading, full and selected checks, confirmation before chat
  requests, progress, STOP/timeout recovery and per-model diagnostics.
- Added TTFT and header-latency measurements, error reason codes, freshness
  warnings and a 48-run full-check history chart.
- Added Standard, Paper and Amber themes, English/Russian localization, and
  `ca-certificates` to the declared packages.

### 1.1.1

- Renamed the themes to Paper and Amber, and gave the status plates plain
  labels: status, available, last check and slot.

### 1.1

- Added switchable Standard, light and dark themes.
- Added status plates, a waveform, connectors, an animated system map, a radar
  sweep, pulses and scanlines to the full-screen view.
- Compacted the full-screen header and status plates so the availability,
  latency and model sections sit higher on screen.
- Kept the three slots, English/Russian localization, helper protocol, cache
  paths and state keys unchanged.

## Languages

The interface is localized in English and Russian.
