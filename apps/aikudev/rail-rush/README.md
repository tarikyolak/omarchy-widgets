# Rail Rush: Jungle Temple

3D endless runner for Omalauncher (`v7.4`) featuring a custom CC0 Hiker (Grab3D), carved **Timber** wood hoverboard, lush 3D jungle ruins, waterfalls, fireflies, procedural synthwave music, a redesigned Jungle-Temple glass UI, and simple 3-tier graphics presets (**Smooth**, **Standard**, **Max**).

## What's new in v7.4
- **Full UI/UX overhaul** (zero gameplay item or pricing changes):
  - Clean `font: "sans"` typography hierarchy across every screen, modal, and HUD pill.
  - **Lobby:** Soft top/bottom gradient scrims, uniform `36dp` top bar with compact number formatting, sculpted `JUNGLE TEMPLE` + layered drop-shadow `RAIL RUSH` title, tappable `Hiker · Timber ›` loadout pill, crisp hint pill, and 3D-beveled `HERO` / `PLAY` / `SHOP` dock.
  - **Gameplay HUD:** Uniform `40dp` score/coin/audio/pause capsules, `NEW` best badge, custom `HudPowerBar` timers with gradient progress & low-time crimson alert, crimson stumble vignette, animated toast banner, mini speed meter, and beveled cyan Hoverboard pill.
  - **Pause & Game Over:** Centered stat cards, progress-to-best bar, inline `Music`/`Haptics` quick toggles inside Pause, distinct crimson `WIPEOUT` vs golden `NEW RECORD` cards, plus `SHOP` and `LOBBY` actions.
  - **Modals:** Tap-outside scrim close and `×` buttons on every sheet, bottom-sheet handle on `Hiker & Board`, glossy `UpgradePips` + custom coin-price & `MAX` badges in `Boost Shop`, animated `SwitchPill` toggles + segmented `Normal`/`Fast` `Swipe Feel` selector in `Settings`, and themed `BugModal` with vector checkmark.
- **Simplified 3-tier graphics presets:** Removed the `0–9` debug graphics levels, AO B&W debug pass, and lobby switcher drawer. Settings now offers **Smooth** (`level 5`), **Standard** (`level 6`), and **Max** (`level 9`, default).

## Requirements
- No extra Arch packages (`requires { pacman: [] }`).
