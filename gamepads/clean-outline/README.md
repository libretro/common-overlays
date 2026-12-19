# clean-outline

Outline-style touch gamepads for phones: see-through buttons with a white outline and label,
one layout per system, each with a portrait and a landscape page that RetroArch's
auto-rotate switches between.

| File | System |
|---|---|
| `nes.cfg` | NES / Famicom |
| `snes.cfg` | SNES / Super Famicom |
| `gb_gbc.cfg` | Game Boy / Game Boy Color |
| `gba.cfg` | Game Boy Advance |
| `genesis.cfg` | Genesis / Mega Drive |
| `sms_gg.cfg` | Master System / Game Gear |
| `pce.cfg` | PC Engine / TurboGrafx-16 |
| `atari2600.cfg` | Atari 2600 (with the console switches) |
| `ps1.cfg` | PlayStation |
| `n64.cfg` | Nintendo 64 (C-buttons on the right stick) |
| `psp.cfg` | PSP |
| `ds.cfg` | Nintendo DS |
| `saturn.cfg` | Saturn |
| `dreamcast.cfg` | Dreamcast |
| `neogeo.cfg` | Neo Geo |
| `arcade.cfg` | Arcade |
| `retropad.cfg` | The full RetroPad |

Every layout has the same arrangement:

- **LOAD / RESET / SAVE** across the top. LOAD and SAVE use the current state slot.
  RESET asks for a second press while Settings → Input → "Confirm Quit/Close/Reset" is on.
- The left shoulder and **FF ▶▶** (fast-forward on/off) above the D-pad.
- **SELECT / START**, **MENU** (the Quick Menu) and the right shoulder above the face
  buttons.
- The D-pad lights up only the pressed direction, diagonals included.

## Screen shapes

- The files in this folder are made for 16:9 and fit any wider phone. With
  Settings → On-Screen Display → On-Screen Overlay → **Auto-Scale Overlay** on (the
  default on Android and iOS), buttons keep their shape and stay at the screen's edges.
- `19.5x9/` has the same layouts computed exactly for 19.5:9 screens. It uses the images
  in `img/`.

## Licence

CC-BY-4.0, as this repository. By Sharique Hassan Malik.
