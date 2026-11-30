# Uzay Savaşı 2D (Space War 2D)

*[Türkçe](README.md) | English*

**▶ Play:** https://hamikumbasar.github.io/uzay-savasi/

A 2D space shooter with a story mode, an endless mode and an XP system. It runs in the browser on both desktop and mobile, with nothing to install.

## Features

- Five-chapter story mode and an infinite Endless mode; every chapter can be played directly from the **Bölüm Seç** (chapter select) screen
- Player levels and XP: levelling up unlocks double shot, triple shot, laser and homing missiles
- Normal, fast, armored, zigzag and shooter enemies, with a boss at the end of each chapter
- Four ships, permanent upgrades bought with coins, three difficulty levels
- Power-ups, mega bomb, explosions and screen-shake effects

## Controls

| | Desktop | Phone |
|---|---|---|
| Move | `WASD` / arrow keys | Drag with your finger |
| Fire | `SPACE` | Automatic while touching the screen |
| Mega bomb | `B` | `B` button, bottom right |
| Pause | `P` | `II` button, top right |
| Sound | `M` | From the menu |
| Back to menu | `ESC` | On-screen buttons |

Progress and high scores are stored in the browser.

## Project structure

- `index.html`, `css/`, `js/` — the game itself (plain JavaScript, no dependencies)
- `arsiv/java/` — the original Java Swing desktop version. **Archived and no longer updated**; new features go into the web version only.

To run it locally, just open `index.html` in a browser. Every push to `main` deploys to GitHub Pages.

The web version is a rewrite of my earlier Java Swing game, built with AI-assisted development (Claude).
