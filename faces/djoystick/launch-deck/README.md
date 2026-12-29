<h1 align="center">Launch Deck</h1>

<p align="center">
  A project launcher face for <a href="https://github.com/SimonSchubert/omalauncher">Omalauncher</a>.<br>
  Save commands as cards and tap one to open it in a terminal.
</p>

<p align="center">
  <a href="../../../LICENSE"><img src="https://img.shields.io/badge/license-MIT-f08724?style=flat-square" alt="MIT license"></a>
  <img src="https://img.shields.io/badge/OWL-19-f08724?style=flat-square" alt="OWL 19">
  <img src="https://img.shields.io/badge/Omalauncher-1.0%2B-5ee39b?style=flat-square" alt="Omalauncher 1.0 or newer">
  <img src="https://img.shields.io/badge/category-productivity-f08724?style=flat-square" alt="Category: productivity">
  <img src="https://img.shields.io/badge/languages-EN%20%2F%20RU-f08724?style=flat-square" alt="English and Russian">
</p>

<p align="center">
  <img src="preview.png" alt="Launch Deck home page with project cards" width="270">
  <img src="screens/2/tokyo-night.webp" alt="Project settings screen" width="225">
  <img src="screens/3/tokyo-night.webp" alt="Editing a project" width="225">
</p>

<p align="center"><sub>Sample projects shown.</sub></p>

## Usage

Each saved project is a card with a name, an optional note, and a **Launch** button. Tapping the card or the button opens the command in a terminal titled with the project name:

```sh
bash -lc '<command>'
```

The command is passed as one quoted argument, so shell syntax such as `cd ~/project && ./run.sh` works as written. Commands run on the phone as your Linux user; only save commands you trust.

The **Buy me a coffee** plaque stays pinned at the bottom of Settings so it stays out of the main project view and remains visible while the list scrolls. It is optional: tapping its TRON or Ethereum circle copies the matching wallet address to the clipboard, without opening a payment screen.

## Settings

Open **Settings** from the footer, or use the button in the empty state when no projects are saved.

| Action | How |
| --- | --- |
| Add a project | Fill in **Project name** and **Launch command**, optionally add a note, then tap **Save**. The note is shown under the name; if it is empty, the command is shown. |
| Edit a project | Tap a saved project, change its fields, then tap **Save**. |
| Delete a project | Open the project for editing, tap **Delete**, then tap **Delete?** to confirm. |
| Clear the form | Tap **Clear**; while editing, **Cancel** leaves edit mode. |

Projects are stored in Omalauncher's local widget state and persist across restarts. The interface follows the phone language: English or Russian.

## Install

Install **Launch Deck** from Omalauncher's face market. It sits left of home page 1. To install by hand, copy `face.owl` to `~/.config/omalauncher/widgets/launch-deck.owl`.

Requires OWL 19 (Omalauncher 1.0.0 or newer) and `bash`. No extra packages are needed.

## Privacy

Saved projects stay in local widget state. The face itself sends no project data anywhere; its only network requests download the three fonts from Google Fonts' GitHub repository. Tapping a tip circle copies its wallet address to the phone's clipboard. Commands you launch are ordinary shell commands and may do anything you write.

## Credits

[Roboto Condensed](https://fonts.google.com/specimen/Roboto+Condensed), [JetBrains Mono](https://fonts.google.com/specimen/JetBrains+Mono) and [Fraunces](https://fonts.google.com/specimen/Fraunces) are licensed under the SIL Open Font License. Launch Deck is released under the [MIT License](../../../LICENSE).
