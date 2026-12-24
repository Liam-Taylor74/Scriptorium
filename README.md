# Quire Studio

Quire Studio *(formerly Scriptorium)* is an offline Linux writing app built around plain Markdown files. Your work stays in normal folders on your disk—no accounts, no proprietary databases, and no cloud lock-in.

## What It Covers

Quire Studio adapts its sidebar, notes tabs, stages, and tools to 11 writing modes:

- **Novel / Book** — multi-level Arc and chapter folders, Story Timeline, Corkboard index cards, snapshots, and EPUB/PDF/DOCX export.
- **University / Coursework** — word-cap ±10% meter, due-date pacing, lecture-note exclusion, APA 7th citation/reference helpers, and a BibTeX source library.
- **Knowledge Base / Wiki** — nested topic folders, Browse Wiki mode (`Ctrl+Shift+V`) with Back/Forward history, in-place `[[Wiki-Links]]`, one-click missing page creation, `#tags`, and live backlinks.
- **TTRPG Campaign** — `[[GM: ...]]` / `[[SECRET: ...]]` blocks stripped from player handouts, dice roller, clocks, rollable tables, and combat tracker.
- **Daily Journal**, **Screenplay**, **Short Story**, **Research / Thesis**, **Poetry / Lyrics**, **Blog / Newsletter**, and **Comic / Game Narrative**.

## Key Features

- **Plain-text storage:** Standard UTF-8 `.md` files with arbitrary folder nesting, sidecar notes (`.notes/`), and timestamped snapshots (`.snapshots/`).
- **Focused editor:** Live inline formatting, auto-continuing bullets/checkboxes/numbered lists, typewriter scroll, paragraph dimming, Focus Mode, Reading/Preview Mode, Split Reference View, and multi-monitor Companion Window support.
- **Proofreading:** Built-in offline spellcheck with custom dictionary, optional minor auto-correct (apostrophes and capitalization), and prose/grammar checks (`F7`).
- **Goals & tracking:** Daily, weekly (with configurable writing days per week), and project word targets, active typing timer, writing sprints, and app-wide streaks with a 12-week heatmap.
- **Import & export:** Import `.docx`, `.odt`, `.rtf`, `.html`, `.epub`, `.txt`, and PDFs into Markdown; export to `.pdf`, `.docx`, `.odt`, `.epub`, `.md`, or a full `.zip` backup.
- **Self-contained Linux bundle:** Ships with Python, PySide6, Pandoc, and dictionaries bundled—works on standard distros and immutable systems like Bazzite/Fedora Atomic, with built-in GitHub release update checks.

## Installing on Linux

1. Download `QuireStudio-Linux-x86_64.tar.gz` from [Releases](https://github.com/Liam-Taylor74/Quire-studio/releases/latest).
2. Extract it anywhere you want to keep the app (for example `~/Apps/`):
   ```sh
   tar -xzf QuireStudio-Linux-x86_64.tar.gz
   cd QuireStudio
   ./install_menu.sh
   ```
3. Launch **Quire Studio** from your application menu (or `~/.local/bin/quire-studio`).

*(Upgrading from Scriptorium Public v1.1.0? Install Quire Studio 2.0.0 once manually—your settings and custom dictionary in `~/.config/scriptorium-public*.json` are copied over automatically on first launch. Your project folders do not need any changes.)*

## Running from Source

Requires Python 3.10+ with `venv`:

```sh
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
QUIRE_EDITION=public .venv/bin/python main.py
```

## Reporting Bugs

Use **Help → Report a Bug...** inside Quire Studio to generate a sanitized diagnostics report, or open an issue directly on GitHub.

## License & Bundled Software

Quire Studio's source code is released under the [MIT License](LICENSE).

Standalone release bundles also include the following third-party components under their own licenses:
- **PySide6 / Qt 6** — LGPLv3 (dynamically linked inside the bundle)
- **Pandoc** (via `pypandoc_binary`) — GPLv2+ (invoked as a separate binary)
- **pyspellchecker** — MIT
- **en_NZ Hunspell dictionary** — MPL / GPL / LGPL
