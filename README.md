# t3Themes

Custom themes for [T3 Code](https://github.com/pingdotgg/t3code) on web and desktop. Every theme supports light and dark mode.

**Gibson ’95** is an original 1990s cyberpunk design inspired by *Hackers*, with translucent towers, small pulses on a circuit board, and a tiny smiley that catches a floppy disk above the composer.

[![Gibson ’95 · Glass V4 in dark mode](themes/gibson-95-v4/dark.gif)](themes/gibson-95-v4/)

## Themes

Open a theme to preview both modes, or download its ZIP to install it.

| Theme | What changes | Download |
| --- | --- | --- |
| [Gibson ’95 · Glass V4](themes/gibson-95-v4/) | Fading tower lights, subtle PCB pulses and a blue-gray light mode | [ZIP](https://github.com/pseudoseed/t3Themes/raw/refs/heads/main/themes/gibson-95-v4/gibson-95-v4.zip) |
| [Gibson ’95 · Glass V3](themes/gibson-95-v3/) | Translucent sidebar and moving reflections | [ZIP](https://github.com/pseudoseed/t3Themes/raw/refs/heads/main/themes/gibson-95-v3/gibson-95-v3.zip) |
| [Gibson ’95 · PCB](themes/gibson-95-pcb/) | Copper traces, binary readouts and a solid sidebar | [ZIP](https://github.com/pseudoseed/t3Themes/raw/refs/heads/main/themes/gibson-95-pcb/gibson-95-pcb.zip) |

## Install

1. Unzip the download. Keep the matching JSON and WebP files together.
2. Copy both files directly into the themes folder on the machine running T3 Code. Create the folder if needed.
3. Open **Settings → Appearance** and select the theme. If it hasn't appeared yet, restart T3 Code.

| System | Default themes folder |
| --- | --- |
| macOS and Linux | `~/.t3/userdata/themes/` |
| Windows | `%USERPROFILE%\.t3\userdata\themes\` |

If you set `T3CODE_HOME`, use its `userdata/themes` folder.

**Missing artwork?** The JSON importer saves the colors and CSS only. A saved theme can hide the installed copy with the same ID. Back up any edits, remove the JSON-only copy in Appearance, then select the theme from the folder.

To uninstall, switch to another theme and delete the matching JSON and WebP files.
