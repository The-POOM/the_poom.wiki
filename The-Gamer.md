# THE GAMER

Documentation 1.0 | Firmware baseline 1.0-r9

THE GAMER contains game installation, Game Store, and controller functions.

This category is intended for launching compatible external games, downloading and managing game content, and using POOM as a controller for supported host applications. Some functions use SD storage, Wi-Fi, BLE, or the secondary application partition.

Press **A** to enter the category, use **UP/DOWN** to choose an application, and press **A** to start it. **B** normally returns to the menu. `TINY CONTROL` uses **LEFT+RIGHT** to exit because its buttons are exposed as controller keys while the application is active.

Do not remove the SD card, interrupt power, or reset POOM while a game image is being downloaded or written to flash.

## Menu options

| Option | What it does and why it is useful | How to use it |
| --- | --- | --- |
| `GAME SLOT` | Manages the external game image stored in POOM's secondary application partition. It is useful for launching the currently installed game or installing a compatible `.bin` game directly from SD without requiring the Game Store. Technically, POOM validates the selected application image and writes it to the `ota_1` partition while keeping the main POOM firmware in `ota_0`. | Select `GAME SLOT`, then choose `PLAY CURRENT GAME` to launch the installed game or `LOAD NEW BIN` to browse compatible game images stored on SD. |
| `GAME STORE` | Provides POOM's network-based game catalog. It is useful for browsing categories, downloading games, updating stored titles, viewing cached content offline, and launching compatible games. Technically, POOM retrieves the catalog over Wi-Fi, stores catalog data and covers on SD, downloads game binaries, and uses the same game installation flow as GAME SLOT. | Connect POOM through **SETTINGS > WI-FI**, verify the SD card, open `GAME STORE`, and choose `BROWSE`, `DOWNLOAD ALL`, or `OFFLINE`. |
| `TINY CONTROL` | Turns POOM into a BLE HID keyboard-style controller. It is useful for games, emulators, presentations, custom software, or other host applications that can map keyboard input to actions. Technically, POOM sends BLE HID keyboard reports generated from its physical buttons. | Start `TINY CONTROL`, pair POOM from the host Bluetooth settings, wait for the connected state, and use the buttons according to the target application's mapping. Press **LEFT+RIGHT** together to exit. |
| `WII` | Sends POOM button activity through the configured `poom_wii` controller backend. It is useful when a host-side application expects the controller mapping implemented by that backend. Technically, POOM translates physical button state into controller events handled by the active `poom_wii` transport. | Start `WII`, wait for the running state on the OLED, use the buttons according to the configured host mapping, and exit the application when finished. |

## GAME SLOT

`GAME SLOT` manages the game image stored in POOM's secondary application slot.

The normal POOM firmware remains in `ota_0`, while a compatible external game can be installed in `ota_1`.

| GAME SLOT action | What it does | How to use it |
| --- | --- | --- |
| `PLAY CURRENT GAME` | Selects the game already installed in `ota_1` as the next boot target and restarts POOM into that application. | Use it only after confirming that a valid compatible game is installed. POOM restarts automatically when the boot selection succeeds. |
| `LOAD NEW BIN` | Opens the SD browser and installs a compatible game firmware image into `ota_1`. | Place the game `.bin` under `/sdcard/apps`, select the file, review the selected image, confirm installation, and wait until the write process completes. |

The selected game must be a valid application image for the POOM hardware target and must fit in the `ota_1` partition.

During installation, POOM validates the image before writing it to flash. An invalid, incomplete, oversized, or incompatible image should not be used as a game image.

When a game starts, it is treated as a one-shot boot target. The POOM boot policy prepares the device so the following restart or power cycle returns to the base firmware in `ota_0`.

This allows external games to run without permanently replacing the normal POOM launcher.

Do not power off POOM, remove the SD card, or interrupt the installation while the OLED indicates that flashing is in progress.

## GAME STORE

`GAME STORE` retrieves and manages a catalog of compatible POOM games.

Online actions require Wi-Fi. SD storage is used for the downloaded game binaries, catalog information, covers, and offline cache.

| GAME STORE home action | What it does | How to use it |
| --- | --- | --- |
| `BROWSE` | Connects to the current catalog and displays categories and games. It is useful for discovering available titles and checking their current download or installation state. | Connect POOM to Wi-Fi, choose `BROWSE`, select a category, choose a game, and use the action offered on its detail screen. |
| `DOWNLOAD ALL` | Downloads the available games from the current catalog to SD. It is useful for preparing a local game library for later offline use. | Use it only when the SD card has sufficient free space and the Wi-Fi connection is stable. Wait until the download process completes before removing the card or leaving the application. |
| `OFFLINE` | Loads the last validated catalog stored on SD without requesting it from the network. It is useful when POOM has no Wi-Fi connection but previously cached Game Store content is available. | Select `OFFLINE` when a catalog has already been downloaded. Only previously cached catalog entries and locally available game data can be shown. |

Game detail actions depend on the state of the selected game:

| Detail action | Purpose |
| --- | --- |
| `GET` | Downloads a game that is not currently stored on SD. |
| `UPDATE` | Downloads the current catalog version when the locally stored game is outdated. |
| `PLAY` | Starts the supported installation and boot flow for an available game. |

Downloaded games are stored under:

```text
/sdcard/apps
```

The Game Store catalog and cover cache are stored under:

```text
/sdcard/apps/.catalog
```

`APP CLEAN` under **SETTINGS > SD** removes `/sdcard/apps`, including downloaded games, covers, and the cached offline catalog.

### GAME STORE workflow

1. Insert the SD card.
2. Open **SETTINGS > SD > CHECK CARD** and confirm that the card is available.
3. Connect POOM through **SETTINGS > WI-FI**.
4. Open **THE GAMER > GAME STORE**.
5. Select `BROWSE`.
6. Choose a category and select a game.
7. Use `GET` or `UPDATE` when offered.
8. Wait until the download completes successfully.
9. Select the available play or install action.
10. Wait for POOM to complete the installation or restart.
11. Use `OFFLINE` later when a cached catalog is available and Wi-Fi is not required.

Game Store operations can fail when Wi-Fi is unavailable, network access is interrupted, the SD card is missing or full, or downloaded content cannot be validated.

Resolve the displayed error before retrying the operation.

## TINY CONTROL

`TINY CONTROL` exposes POOM as a Bluetooth Low Energy HID keyboard-style controller.

The physical POOM buttons generate keyboard input that is sent to a paired computer, tablet, phone, or other compatible BLE HID host.

The host application determines how the received keys are mapped.

1. Open **THE GAMER > TINY CONTROL**.
2. Open Bluetooth settings on the host.
3. Pair with the POOM controller.
4. Wait until POOM shows the connected state.
5. Open the target game or application.
6. Configure the received keys in the host application when custom mapping is required.
7. Use the POOM buttons as controller inputs.
8. Press **LEFT+RIGHT** together to exit.

`LEFT+RIGHT` is used as the exit combination because the normal buttons remain available as controller inputs while the application is running.

If the host receives no input, confirm that POOM is paired and connected, verify that no other POOM BLE application is active, and test with an application that accepts keyboard input.

## WII

`WII` uses the `poom_wii` backend to send POOM button activity through its configured controller transport.

It is separate from BLE HID and separate from a game installed in `GAME SLOT`.

1. Open **THE GAMER > WII**.
2. Wait for the initialization or running state on the OLED.
3. Start or prepare the compatible host-side application.
4. Use the POOM buttons according to the configured controller mapping.
5. Exit the application when finished.

Exiting stops the active controller backend and releases any active button state.

A running state on POOM indicates that the controller backend is active. It does not independently confirm that the host application is connected, configured correctly, or accepting the generated controller events.

## Common operating rules

- Check the installed firmware version in **SETTINGS > FW INFO** before comparing game or controller behavior between builds.
- Use a mounted and working SD card for `GAME SLOT` installations and Game Store storage.
- Do not remove the SD card while a game is downloading, being validated, or being written to flash.
- Do not interrupt power while POOM is writing a game image to `ota_1`.
- Back up game files before using **SETTINGS > SD > APP CLEAN** or `FORMAT CARD`.
- Exit `TINY CONTROL` before starting `MIDI`, `CONTROL`, or another BLE application.
- A game `.bin` must be compatible with the POOM hardware target and fit in the external game partition.
- Arbitrary archives, desktop executables, or unrelated firmware images are not valid POOM game images.
- A successful game installation does not permanently replace the POOM base firmware; the boot policy preserves the normal firmware in `ota_0`.

## Implementation references

- [Active menu entries](https://github.com/The-POOM/the_poom/tree/main/applications/poom_menu)
- [Game boot policy](https://github.com/The-POOM/the_poom/blob/main/modules/poom_boot_policy/README.md)
- [Game Store implementation](https://github.com/The-POOM/the_poom/blob/main/modules/poom_game_store/poom_game_store.c)
- [GAME SLOT screen](https://github.com/The-POOM/the_poom/blob/main/applications/poom_app_pack/src/menu_poom_boot_policy.c)
- [GAME STORE screen](https://github.com/The-POOM/the_poom/blob/main/applications/poom_app_pack/src/menu_poom_game_store.c)
- [BLE keyboard module](https://github.com/The-POOM/the_poom/blob/main/applications/poom_ble_keyboard/README.md)
- [POOM Repository](https://github.com/The-POOM/the_poom)

## Development and support

- [Issues](https://github.com/The-POOM/the_poom/issues)
- [Pull Requests](https://github.com/The-POOM/the_poom/pulls)
- [Discussions](https://github.com/The-POOM/the_poom/discussions)