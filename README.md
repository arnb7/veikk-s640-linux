# VEIKK S640 Linux Driver & Settings App

Open-source Linux userspace driver daemon and GTK4/Libadwaita settings tool for the **VEIKK S640** drawing tablet (`0x2feb:0001`).

Works on Wayland and X11 with adaptive stroke smoothing, hover/contact motion scaling, 8192-level pressure curves, and barrel button remapping via [input-remapper](https://github.com/sezanzeb/input-remapper) or native stylus events.

## Features

- Full 5080 LPI (`30480 x 20320`) tablet tracking mapped cleanly to single or multi-monitor setups.
- Speed-adaptive anti-jitter filter to smooth slow lines without delaying fast strokes.
- Separate hover/contact motion distance scaling (`0.50x` - `0.75x`, etc.) so cursor jumps when hovering feel manageable on high-res screens.
- 8192-level linear or gamma pressure curves with contact threshold and a `Gtk.GestureStylus` Cairo test pad.
- In-app barrel button configuration with presets for Krita, GIMP, Blender, and undo/redo.
- Splits pen input (`VEIKK S640 Pen`) from barrel buttons (`VEIKK S640 Buttons`) so remappers don't hijack or lag drawing coordinates.

## Quick start

### Standalone app
Download `veikk-config.pyz` (or the AppImage from Releases) and run:
```bash
chmod +x veikk-config.pyz
./veikk-config.pyz
```

### Full system install
Installs `veikk-s640.service`, udev rules, desktop entries, and CLI/GUI tools:
```bash
git clone https://github.com/arnb7/veikk-s640-linux.git
cd veikk-s640-linux
sudo ./install.sh
```

After installing:
- Open **VEIKK Tablet Settings** from your app launcher or run `veikk-config`.
- Check daemon logs with `journalctl -u veikk-s640 -f`.

## Architecture

```
                  +----------------------------------+
                  |  VEIKK S640 Hardware (2feb:0001) |
                  +-----------------+----------------+
                                    | USB Interface 2 (Interrupt Transfers)
                                    v
                           [ veikk-s640d ]
                            /            \
                           /              \
                          v                v
          +-----------------------+   +--------------------------+
          |    VEIKK S640 Pen     |   |    VEIKK S640 Buttons    |
          |  (evdev Tablet Tool)  |   |    (evdev Button Pad)    |
          +-----------+-----------+   +------------+-------------+
                      |                            |
                      | ABS_X / ABS_Y              | BTN_0 (Lower Button)
                      | ABS_PRESSURE (0..8191)     | BTN_1 (Upper Button)
                      | BTN_TOUCH / BTN_TOOL_PEN   | BTN_2 (Eraser)
                      v                            v
          +-----------------------+   +--------------------------+
          | libinput / OS Desktop |   |      input-remapper      |
          |  (Krita / GIMP / etc) |   |  (Presets, Macros, Hotkeys)
          +-----------------------+   +--------------------------+
```

`VEIKK S640 Pen` sends coordinates, proximity (`BTN_TOOL_PEN`), contact (`BTN_TOUCH`), and `ABS_PRESSURE` straight to `libinput`. `VEIKK S640 Buttons` stays separate for `input-remapper` so drawing strokes aren't intercepted.

## Protocol notes

| Item | Detail | Source |
| :--- | :--- | :--- |
| USB VID / PID | `0x2feb : 0x0001` | Hardware descriptors / udev |
| Interface | Interface 2 (`bInterfaceNumber = 2`) | Endpoint discovery |
| Report header | Byte 0 = `0x09`, Byte 1 = `0x41` | Packet capture |
| Proximity mask | `(byte[2] & 0xA0) == 0xA0` | Status byte |
| Tip contact | Byte 2 = `0xA1` or bit `0x01` / pressure > 0 | Digitizer state |
| Barrel button 1 | Byte 2 bit `0x04` (`0xA4` hover / `0xA5` tip) | Lower button |
| Barrel button 2 | Byte 2 bit `0x02` (`0xA2` hover / `0xA3` tip) | Upper button |
| Active area | 30480 x 20320 (5080 LPI, 6" x 4") | String descriptor `0x14` |
| Pressure range | 0 to 8191 (16-bit little-endian) | String descriptor `0x14` |
| Init handshake | Out reports: `09 01 04`, `09 02 02`, `09 03 02` | USB init |

## Config file

User config lives in `~/.config/veikk-s640/config.toml` (system fallback `/etc/veikk-s640/config.toml`):

```toml
[tablet]
button_mode = "remapper"
orientation = 0
coord_width = 3
max_x = 30480
max_y = 20320
max_pressure = 8191

[smoothing]
enable = true
factor = 0.45
deadzone = 4
pressure_smoothing = 0.30

[motion]
hover_scale = 1.00
contact_scale = 1.00
lock_scales = true

[buttons]
button1_action = "mouse:btn_right"
button2_action = "keyboard:Control_L + z"
button1_custom = ""
button2_custom = ""
autoload = true

[area]
min_x = 0.000
max_x = 1.000
min_y = 0.000
max_y = 1.000

[pressure]
curve = "linear"
gamma = 1.00
threshold = 0
```

## Tests

```bash
python3 -m unittest discover -s tests -v
```
39 unit tests covering packet parsing, proximity handling, 0/90/180/270 deg rotations, active area cropping, anti-jitter filter, deadzone, linear/gamma pressure curves, hover scaling, input-remapper button payloads, and native stylus buttons (`BTN_STYLUS` / `BTN_STYLUS2`).

## Rnote setup

- `libwacom/veikk-s640.tablet` adds tablet detection for GNOME / libinput.
- Set `button_mode = "native"` to pass barrel buttons straight into Rnote (eraser/selector toggle).
- Notes on scribble-to-erase (G1), hold-to-snap shapes (G2/G12), pressure curves (G3/G14), and One-Euro stabilization (G4) are in `rnote/docs/veikk_s640.md`.

## License

GPL-3.0
