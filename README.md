# Corne wireless — ZMK config

Typeractive Corne (nice!nano v2 + nice!view), ZMK **v0.3**.
Printable layout: [`keymap-drawer/corne.svg`](keymap-drawer/corne.svg), regenerated on every push.

## Computer setup
The keyboard sends US QWERTY codes; letters are in AZERTY positions.

| OS      | Input source                              | Keyboard OS mode |
|---------|-------------------------------------------|------------------|
| macOS   | **U.S.** (or ABC)                          | Mac (default)    |
| Windows | **United States-International**            | Win              |
| Linux   | **English (US, intl., with dead keys)**    | Win              |

Switch the mode with **ADJ → OS** (key under H). The nice!view shows `Win` while Win mode is on.

## Layers — hold a thumb key
| Thumb (left → right) | Tap   | Hold |
|---|---|---|
| left outer  |       | **FUN**: F-keys, media, volume |
| left middle | Tab   | **NAV**: arrows on H J K L, Home/End/PgUp/PgDn, mouse |
| left inner  | Space |  |
| right inner | Enter | **SYM**: symbols |
| right middle| Backspace | **NUM**: numpad on the right hand |
| right outer |       | **ACC**: accents (à â é è ê ë ù î ô œ / ä ï ç ö ü û « » € æ). Hold F or J for capitals |

**NAV + SYM** together = **ADJ**: Bluetooth 0–4 and clear, USB/BLE output, OS mode, Reset, Boot (bootloader).

Home-row mods (hold): Q/M Ctrl, S/L Alt, D/K Cmd (Win key), F/J Shift, G/H Hyper.
Combo: J + K + L = Esc.
AZERTY bottom row: Shift+`,` = `?`, Shift+`;` = `.`, Shift+`:` = `/`.

## Flashing
1. Push → GitHub **Actions** → latest "Build" run → download the `firmware` zip.
2. Connect one half by USB, double-tap its reset button → a `NICENANO` drive appears.
3. Copy that half's `.uf2` onto it (left → `corne_left…`, right → `corne_right…`). Repeat for the other half.
4. If the halves don't connect, or after a big upgrade: flash `settings_reset` on both halves, then the normal firmware on both, then remove and re-pair the keyboard in the computer's Bluetooth settings.
5. If ZMK Studio was used to change the layout, open Studio and click **Restore Stock Settings** so the keyboard uses this repo's keymap.

## Editing
The repo is the source of truth (`config/corne.keymap`). ZMK Studio (https://zmk.studio, USB on the left half) is handy for trying changes live, but it can't export them, so copy anything you keep back into the keymap.
