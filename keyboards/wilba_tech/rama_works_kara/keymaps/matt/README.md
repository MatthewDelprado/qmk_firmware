# Rama Works KARA: `matt` keymap

The firmware on the KARA: the master keymap (Symbols branch), reactive ripple lighting, and a layer reporter.

## Ripple lighting

Keys light where you press and the colour spreads out, lime green to hot pink by default. It takes VIA's effect 10
("Radial Color 1") so it shows in the Effect dropdown. Code: `keyboards/wilba_tech/wt_rgb_backlight.c`, switched on
by `RGB_BACKLIGHT_RIPPLE` in `config.h`. Lighting keys are on System (hold Fn); Z / X set the brightness floor.
`rama_works_kara.via.json` is a VIA definition with all the ripple controls.

## Layer reporter

`layer_report.c` prints `LAYER <highest> <state hex>` on the QMK console whenever the active layers change. The
Layer Overlay app (matt-keyboards/layer-overlay, also called Hickey) listens for it to show the held layer on screen.
Why it is needed: this board's VIA is "secure", so the app cannot read which switches are down (`id_switch_matrix_state`
returns zeros without `VIA_INSECURE`) and cannot know the exact layer any other way.
Turned on by `CONSOLE_ENABLE = yes` and `SRC += layer_report.c` in `rules.mk`, and `housekeeping_task_user` in
`keymap.c`. It sends layer numbers only, not keystrokes.

## Build

    qmk compile -e SKIP_GIT=yes -kb wilba_tech/rama_works_kara -km matt

`SKIP_GIT=yes` because the repo sits in iCloud and the build's `git status` hangs. A build can take over 10 minutes.
The hex lands in the repo root as `wilba_tech_rama_works_kara_matt.hex` (25,480 of 28,672 bytes on 2026-12-16).
The flashed copy is `~/Desktop/KARA-firmware/KARA_ripple_layer_report.hex`, with its build log
`build-ripple_layer_report.log`.

## Flash

1. Save your layout in VIA (Save + Load). A new build date resets the saved keymap and lighting.
2. Close VIA. Unplug the KARA, hold Esc, plug it back in.
3. `dfu-programmer atmega32u4 erase --force`, then `flash <hex>`, then `launch --no-reset` (no admin needed).

`~/Desktop/KARA-firmware` also holds stock-keymap builds with and without the reporter. Those have no ripple.

## History

- 2026-10-27: `matt` keymap and ripple written, flashed and confirmed.
- 2026-12-14: Symbols branch set over VIA. A separate reporter-only build from upstream QMK 0.22.14 (stock keymap, no
  ripple) was made for Layer Overlay.
- 2026-12-16: that build had replaced the ripple on the board, so the reporter was merged into `matt`, built and flashed.
