# Scriptorium

Scriptorium is an offline writing app for Linux. Everything is stored as plain Markdown files in a folder you choose, so your work isn't locked into a proprietary format or a cloud account.

## What it does

Scriptorium starts with a few main workspaces depending on what you're writing:

- **Novel / Book Mode:** Organize chapters and arcs in a sidebar, track daily/weekly/project word goals, run writing sprints, keep character and worldbuilding notes alongside your draft, and map events on a story timeline.
- **University / Academic Mode:** Track assignment word limits (with a ±10% safe-zone meter), due dates, lecture notes, and APA 7th references, and export double-spaced 12pt PDF or DOCX essays with a cover page.
- **TTRPG Campaign Mode:** Keep session prep, NPCs, locations, `[[wiki-links]]`, GM-only blocks, a dice roller, initiative tracker, and progress clocks in one place.
- **Journal Mode:** Dated daily entries and quick notes.

Additional modes (screenwriting, poetry, research, blog, and more) can be turned on or off during setup or in Preferences.

## Notable features

- **Plain Markdown files:** Open any folder on disk. Snapshots and notes live alongside your project.
- **Writing tools:** Live spellcheck with capitalization and apostrophe auto-fixes, a prose/tense/passive-voice checker, whole-project Find & Replace, `[[draft markers]]`, and `Ctrl+P` quick switching.
- **Flexible layout:** Dock or hide sidebars, open multiple projects/modes in top tabs, or move panels to a second-screen Companion Window.
- **Export & Print:** Export to `.pdf`, `.docx`, `.odt`, `.epub`, and `.md`, with print preview and direct printing.
- **Themes & Focus:** Multiple light and dark themes, adjustable editor width, typewriter scrolling, and fullscreen focus mode.
- **Optional extras:** Works completely offline, with optional `rclone` cloud backup and optional AI review (auto-detects local CLIs like Ollama, Claude, or Gemini, or falls back to a copy-and-paste prompt builder).

## Installation (Linux x86_64)

1. Download `ScriptoriumPublic-Linux-x86_64.tar.gz` from the **Releases** page.
2. Extract it and run the menu installer:

```bash
tar -xzf ScriptoriumPublic-Linux-x86_64.tar.gz
cd ScriptoriumPublic
./install_menu.sh
```

Works on standard Linux distributions as well as immutable distros like Fedora Atomic / Bazzite (no system Python packages required).

## Bug reports & feedback

If something breaks, open an issue under the **Issues** tab or use **Help → Report a Bug / Log Issue...** inside the app. Reports never include your manuscript text or personal files.
