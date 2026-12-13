# MF80-Orthodox firmware

[VIA · Frogox-TrackBall](via.json) · [Trackball settings](config.h)

Hold the key just left of middle click (`DRG_SCR`) and roll the trackball to scroll. Both keymaps start at 900 CPI.

- [default](keymaps/default/keymap.c) — single layer with mouse buttons
- [myfi](keymaps/myfi/keymap.c) — six layers with navigation, symbols and OS shortcuts

## QMK

`qmk_firmware/keyboards/myfi/frogox_tr/`

```sh
qmk compile -kb myfi/frogox_tr -km default
qmk compile -kb myfi/frogox_tr -km myfi
```
