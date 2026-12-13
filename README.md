# Pixel Strike

A compact, one-screen **pixel-art space shooter** built with HTML5 Canvas and the Web Audio API — no dependencies, no build step, no audio files. Survive the waves, clear 5 sectors, and face a boss at the end of each one.

![license](https://img.shields.io/badge/license-MIT-blue.svg)

## Features

- **5 hand-tuned levels** — Deep Space, Asteroid Belt, Ion Nebula, Alien Hive, Void Core — each with its own look, enemy mix, hazards, and music key/tempo
- **4 enemy types** — drones, weavers, darts, tanks — plus drifting asteroids in later sectors
- **A boss every 5th wave** with rotating attack patterns: aimed volleys, fan spreads, radial bullet rings, minion spawns, and spiral barrages
- **Free 2D movement**, an i-frame **dash**, a **combo score multiplier**, and power-ups (weapon upgrade, shield, extra life)
- **Retro synth soundtrack + 20+ sound effects** generated live with Web Audio — zero audio files
- Full pause menu (ESC), New Game+ loop, persistent high score

## Controls

| Key | Action |
|---|---|
| WASD / Arrow keys | Move (any direction) |
| Space | Fire |
| Shift | Dash (briefly invincible) |
| ESC / P | Pause menu |
| M | Mute |
| Touch / mouse drag | Move + auto-fire (double-tap to dash) |

## Run locally

Just open `index.html` in any modern browser — or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploy on GitHub Pages

This repo ships with a GitHub Actions workflow (`.github/workflows/pages.yml`) that publishes the game automatically on every push to `main`. Your live link will be:

```
https://<your-username>.github.io/<repo-name>/
```

## License

MIT — see [LICENSE](LICENSE). Fork it, remix it, ship it.
