# The POOM Wiki

Official documentation for **The POOM** firmware.

| Document information | Version |
| --- | --- |
| Documentation edition | 1.0 |
| Firmware baseline | 1.0-r9 |

The firmware version is defined in the root [`CMakeLists.txt`](https://github.com/The-POOM/the_poom/blob/main/CMakeLists.txt).
The complete build identifier also includes the Git commit count and may be overridden during the build.

## Project links

- [GitHub Repository](https://github.com/The-POOM/the_poom)
- [Source Code](https://github.com/The-POOM/the_poom/tree/main)
- [Issues](https://github.com/The-POOM/the_poom/issues)
- [Pull Requests](https://github.com/The-POOM/the_poom/pulls)
- [Discussions](https://github.com/The-POOM/the_poom/discussions)
- [Releases](https://github.com/The-POOM/the_poom/releases)

## Menu categories

- [THE BEAST](The-Beast) — Wi-Fi, BLE, RF, capture, and network tools.
- [THE ZEN](The-Zen) — MIDI, controls, NFC, infrared, and POOM Web.
- [THE GAMER](The-Gamer) — Games, Game Store, and controller modes.
- [THE MAKER](The-Maker) — Sensors, I2C, Lua, Remote ID, and Edge AI.
- [SETTINGS](Settings) — Device configuration, firmware, Wi-Fi, and SD storage.

## Getting started

1. Power POOM through a USB data cable.
2. Use **LEFT/RIGHT** to choose a category and **A** to open it.
3. Use **UP/DOWN** to select an application, **A** to launch it, and **B** to return.
4. Open **SETTINGS > FW INFO** to identify the installed firmware.
5. Use **SETTINGS > SD > CHECK CARD** before using SD-based functions.

Features depend on the installed firmware, its build configuration, and the hardware target.

For the implementation-level inventory, see the
[application pack menu reference](https://github.com/The-POOM/the_poom/blob/main/applications/poom_app_pack/README.md).

## Development

POOM uses ESP-IDF `v6.1.0` and supports ESP32-C5 and ESP32-C6 targets.

```bash
. "$HOME/esp/esp-idf/export.sh"
idf.py set-target esp32c5
idf.py build
idf.py flash monitor
```

## Contributing

Contributions are welcome.

When preparing a Pull Request:

1. Keep each Pull Request focused on one feature or fix.
2. Test the change on POOM hardware when possible.
3. Describe the firmware version and hardware target used for testing.
4. Update the documentation when the change affects user-visible behavior.

- [Open Pull Requests](https://github.com/The-POOM/the_poom/pulls)
- [Open Issues](https://github.com/The-POOM/the_poom/issues)
- [Project Discussions](https://github.com/The-POOM/the_poom/discussions)

## Responsible Use

POOM is designed for education, development, diagnostics, interoperability testing, and authorized security research.

Use radio, network, NFC, and security-related features only on systems, devices, networks, and infrastructure you own or are authorized to test.
