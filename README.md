# Pixel Strike v1.0

A compact pixel-art space shooter — single file, no dependencies, no audio assets.
Everything is synthesized live in the browser.

## Music

The soundtrack is an original trap-style score generated in code: 808 sub-bass with
pitch slides, triplet hi-hat rolls, halftime snares and dark detuned stabs in
minor/phrygian/harmonic modes.

**Every level switches to a new track.** Seven distinct themes with their own tempo
(118–154 BPM), key and drum pattern, plus a separate halftime theme for boss fights.
Intensity layers add hats, lead lines and sub-drops as you clear waves.

No audio files are included — the whole score is a few hundred lines of maths.

## Controls (v1.0)

| Key | Action |
|---|---|
| A / D or ← / → | Move left and right |
| Space | Fire |
| Shift | Dash (briefly invincible) |
| B | Bomb |
| C (hold) | Focus / slow-time |
| ESC / P | Pause menu |
| M | Mute |

**Note:** W and S do not move the ship in this version. Vertical movement is disabled —
the ship steers horizontally only.

## Play

Open `index.html` in any modern browser, or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Licence

MIT — see LICENSE.
