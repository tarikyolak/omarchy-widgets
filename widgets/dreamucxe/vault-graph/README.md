# Vault Graph

A 3×3 Omalauncher home-screen widget that turns your Obsidian vault into a spinning 3D neural sphere. Set your vault folder in the widget's field at the top; notes become dots, `[[wikilinks]]` become threads, and the note at the front gets a ring with its name and link count. Drag to turn the sphere with momentum, tap a dot to bring it to the front, and tap empty space to open the companion app if one is installed.

The graph builder is built into the widget: there is no separate script to save or run. Enter the vault folder path, press Enter or tap the refresh button, and the widget builds the graph. It remembers the folder across restarts, rebuilds automatically every 10 minutes while the tile is on screen, and rebuilds immediately when you enter another folder or tap refresh. A vault with more than 400 notes or 600 links shows its most linked ones.

- **Store category:** productivity
- **Needs:** Omalauncher with OWL 23+, Python 3 on the Linux side (`python` package)
- **Reads:** the Markdown notes in the vault folder you enter, and `~/.local/share/dream-graph/graph.json`
- **Writes:** `~/.local/share/dream-graph/graph.json` only (never inside the vault)
- **Network:** none. Nothing is uploaded or sent anywhere

## Setup with an AI agent

An AI coding agent with shell access to Omalauncher's Linux side can install the widget for you. Use this prompt:

```text
Install the Vault Graph Omalauncher widget for my Obsidian vault.

1. Find my Obsidian vault directory (it contains a .obsidian folder). If there is
   more than one and it is unclear, ask me which path to use.
2. Install the "Vault Graph" widget from the store, or copy widget.owl to
   ~/.config/omalauncher/widgets/vault-graph.owl.
3. Run: owl-check ~/.config/omalauncher/widgets/vault-graph.owl
   Fix any error it reports; then add the Vault Graph tile to a home page.
4. Tell me the vault path to type into the widget's "Obsidian vault folder" field
   (or set its remembered vault state if you can). Do not read, copy, print, or
   upload note contents yourself.
```

## Manual setup

1. Add the widget:
   - from the store: install **Vault Graph**; or
   - manually: copy `widget.owl` to `~/.config/omalauncher/widgets/vault-graph.owl` and check it with `owl-check ~/.config/omalauncher/widgets/vault-graph.owl`.
2. Put the tile on a home page.
3. Type your Obsidian vault folder path into the field at the top of the tile and press Enter, or tap the ↻ button. Hidden folders, `.obsidian`, and `CLAUDE.md` / `AGENTS.md` notes are skipped.
4. To update after changing notes, wait for the automatic 10-minute rebuild or tap ↻ to rebuild now. The widget shows the new graph as soon as `graph.json` is written.

While there is no graph yet, the tile shows a short message: enter a vault folder, the folder was not found, or the folder has no Markdown notes. An invalid or empty folder leaves any existing graph untouched. The built-in builder only stores what the widget draws, so summaries and note paths are never written to `graph.json`.

## Controls

- **Vault folder field** at the top: type or paste the vault folder path, then press Enter to save and rebuild.
- **↻ button** at the top right: rebuild the graph now and reload it.
- **Spins by itself** when untouched.
- **Drag** to rotate; release with speed to fling it and let it settle.
- **Tap a dot** to turn that note to the front.
- **Tap the front dot again** (or empty space) to open a companion OWL app named "Vault Graph" or "Dream Vault" if one is installed; otherwise nothing happens.

## What it reads and privacy

The widget runs an embedded Python builder locally, using only the standard library. It reads `.md` files inside the folder you entered (read-only, skipping `.obsidian`, hidden files/folders, and notes named `CLAUDE` or `AGENTS`), never modifies or deletes them, and writes a single local file at `~/.local/share/dream-graph/graph.json`.

`graph.json` contains only what the widget needs: note display names and shortened labels, link counts, hub flags, 3D sphere positions, link edges with animation values, and counts. It does **not** contain note bodies, summaries, or note paths. The widget itself reads that file plus the launcher's standard theme/mode values and installed-app drawer names (to find its optional companion app). It makes no network requests.

## Credits

The globe's rotation and flick handling are based on [magic-globe](https://github.com/SimonSchubert/omarchy-widgets/tree/main/widgets/jeboaa/magic-globe) by jeboaa (MIT).
