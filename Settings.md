# SETTINGS

Documentation 1.0 | Firmware baseline 1.0-r9

SETTINGS manages button feedback, firmware maintenance, network connectivity, and SD storage.

This category is intended for configuring persistent device behavior, checking the installed firmware, updating POOM, connecting to Wi-Fi, and managing SD-card storage used by applications across the device.

Press **A** to enter the category, use **UP/DOWN** to choose an option, and press **A** to select it. Press **B** to return to the main category menu.

Use caution with firmware-update and storage operations. Do not interrupt power, remove the SD card, or disconnect the active client while POOM is writing firmware or data.

## Menu options

| Option | What it does and why it is useful | How to use it |
| --- | --- | --- |
| `BTN SOUND ON/OFF` | Enables or disables persistent button feedback sounds. It is useful when audible confirmation is preferred while navigating POOM. Technically, the selected state is stored so it remains active after a normal restart. | Highlight the entry and press **A**. The menu label changes immediately to reflect the new state. No separate configuration screen is opened. |
| `DFU` | Starts POOM's local Wi-Fi firmware-update workflow. It is useful for installing a compatible firmware image without using a USB flashing tool. Technically, POOM starts a Wi-Fi access point and local HTTP update service, receives the uploaded firmware image, writes it to an OTA partition, and selects the updated image for the next boot when validation succeeds. | Open `DFU`, wait for the OLED to show the update network information, connect a computer or phone to that network, open the local update page, upload a compatible firmware image, and keep POOM powered until the process finishes and the device restarts. |
| `FW INFO` | Shows the installed firmware version, build date and time, running partition, and selected boot partition. It is useful for identifying the exact software state of a POOM when reporting problems, comparing devices, or validating an update. | Open `FW INFO`, record the displayed fields, and press **B** to return. Use this page after a firmware update or when reproducing behavior from another device. |
| `WI-FI` | Scans access points, accepts credentials, connects POOM to a selected network, and saves the connection settings. It is useful for applications that need normal IP connectivity, including Game Store, HTTP LOAD, POOM WEB, and supported online Edge AI workflows. | Open `WI-FI`, scan for nearby access points, select the intended network, enter credentials with the OLED keyboard, connect, and confirm the displayed connection state. |
| `SD` | Opens POOM's SD-card utilities. It is useful for checking card readiness, browsing files, reviewing card information, cleaning application content, and formatting storage used by games, Lua, IR, NFC, captures, and other file-based workflows. | Insert the SD card, open `SD`, choose the required utility, and follow the displayed confirmation prompts. Do not remove the card while POOM is reading or writing it. |

## BTN SOUND ON/OFF

`BTN SOUND ON/OFF` controls the persistent button-feedback preference.

The selected state remains stored after a normal restart.

1. Open **SETTINGS**.
2. Highlight `BTN SOUND ON` or `BTN SOUND OFF`.
3. Press **A** once.
4. Confirm that the label changes to the opposite state.

This setting controls button feedback only.

It does not disable every sound-capable feature in the firmware. Applications or scripts that use audio or buzzer resources can implement their own behavior independently.

## DFU

`DFU` is POOM's local firmware-update workflow.

It starts a temporary Wi-Fi access point and local HTTP update service. The OLED displays the network information and local address required by the update client.

### DFU workflow

1. Obtain a firmware image compatible with the POOM hardware target.
2. Open **SETTINGS > DFU**.
3. Wait for the OLED to display the update network information.
4. Connect a computer, phone, or tablet to the Wi-Fi access point shown by POOM.
5. Open [http://poom.local](http://poom.local) in a browser.
6. If `poom.local` does not resolve, open the IP address displayed on the OLED instead.
7. Select the compatible firmware image.
8. Start the upload.
9. Keep POOM powered while the upload and firmware update are in progress.
10. Wait for the successful-update restart.
11. Open **SETTINGS > FW INFO** and verify the installed firmware version.

DFU writes the uploaded firmware to an OTA application partition and selects the validated image for the following boot.

Do not power off POOM, disconnect the active update client, or interrupt the upload while the firmware image is being transferred or written.

A successful update restarts the device. If the update fails, review the error shown by the DFU interface before retrying.

POOM's `DFU` menu is a Wi-Fi HTTP firmware-update workflow. It is not USB DFU.

For development, low-level flashing, or recovery, use the normal ESP-IDF flashing workflow through the supported USB interface.

## FW INFO

`FW INFO` identifies the firmware state currently installed and selected on POOM.

It should be checked before reporting a bug, comparing behavior between devices, validating an update, or testing features that depend on a specific firmware release.

| Field | Meaning |
| --- | --- |
| `VER` | Firmware version stored in the application description. The baseline for this documentation is `1.0-r9`. |
| `BLD` | Firmware build date and time. |
| `RUN` | Application partition from which POOM is currently running. |
| `BOOT` | Application partition selected for the next boot. |

The normal build identifier can include the firmware version, release information, and Git commit count.

Modified source builds can use additional build metadata, and the version can be overridden during the build process with `POOM_FIRMWARE_VERSION`.

When `GAME SLOT` starts an external game, `RUN` and `BOOT` can help verify whether POOM is currently running the base firmware or the secondary game application.

See **THE GAMER** for the external game and one-shot boot behavior.

## WI-FI

`WI-FI` manages POOM's normal network connection.

It is separate from the Wi-Fi observation, capture, and test tools available under **THE BEAST**.

### WI-FI workflow

1. Open **SETTINGS > WI-FI**.
2. Start the access-point scan.
3. Wait for nearby networks to appear.
4. Select the intended access point.
5. Enter the password with the on-screen keyboard when required.
6. Confirm the connection state on the OLED.
7. Return to the menu.
8. Open the application that requires connectivity.

Applications that can depend on normal Wi-Fi connectivity include:

- `GAME STORE`
- `HTTP LOAD`
- `POOM WEB`
- supported online `EDGE AI` workflows
- other network-enabled features included in the installed build

POOM stores the selected Wi-Fi SSID and password in its persistent configuration or secrets storage.

If the connection fails, rescan for the network, verify the selected SSID, re-enter the password, check signal range, and confirm that the access point accepts the device.

For an Edge Impulse workflow, the API key is configured separately through **THE BEAST > CLI** with:

```text
cfg-edge-api-key-set <your_edge_impulse_api_key>
```

Do not confuse `WI-FI` with `WIFI DETECT`.

`WI-FI` connects POOM to an access point and provides normal network connectivity. `WIFI DETECT` observes nearby Wi-Fi activity without serving as the normal network-connection menu.

## SD

`SD` manages the card mounted at:

```text
/sdcard
```

It provides utilities for browsing, checking, cleaning, and formatting storage.

| SD option | What it does | How to use it |
| --- | --- | --- |
| `BROWSE FILES` | Navigates folders and displays available file information. It is useful for checking whether expected game, Lua, NFC, IR, or capture files are present. | Select a folder with **A** or **RIGHT**. Use **B** or **LEFT** to return. At the SD root, the back action exits the browser. |
| `CHECK CARD` | Checks whether the SD card is mounted and ready for use through the storage-management flow. It is useful before downloads, captures, script execution, or file-based applications. | Insert the card, select `CHECK CARD`, and review the result before starting an SD-dependent workflow. |
| `CARD INFO` | Displays available information about the mounted card and storage state. | Select `CARD INFO`, review the displayed information, and return using the shown controls. |
| `APP CLEAN` | Removes `/sdcard/apps`, including downloaded games, Game Store catalog cache, and cover images, then recreates the application directory. It is useful when clearing Game Store and external-game content without formatting the entire card. | Back up required files first, select `APP CLEAN`, review the confirmation screen, and press **A** only if you intend to remove the application content. |
| `FORMAT CARD` | Formats the SD card and erases its stored data. It is useful when preparing a card for reuse or recovering from a filesystem state that requires reformatting. | Back up all required files, select `FORMAT CARD`, review the warning, and confirm only when you intend to erase the entire card. |

### Common SD locations

| Path | Purpose |
| --- | --- |
| `/sdcard/apps` | External game files and Game Store content. |
| `/sdcard/apps/.catalog` | Cached Game Store catalog and cover images. |
| `/sdcard/main.lua` | Default Lua script path. |
| `/sdcard/nfc/MyAmiibo` | Amiibo data and catalog location used by the NFC workflow. |

Other applications can create additional directories or files depending on the installed firmware and active features.

### SD operating rules

- Use **CHECK CARD** before first use, game downloads, packet captures, script execution, or other SD-dependent workflows.
- Do not remove the SD card while POOM is reading, writing, downloading, saving, flashing from SD, or updating application content.
- `APP CLEAN` removes the application directory and its associated Game Store content.
- `FORMAT CARD` removes all data on the SD card.
- Back up important files before using either destructive storage operation.
- If the card is not detected, reinsert it, retry **CHECK CARD**, and verify that the card uses the expected FATFS-compatible format.

## Common troubleshooting

| Problem | First checks |
| --- | --- |
| USB serial port is missing | Use a known data-capable cable, connect directly to the host, and close other applications that may already be using the serial port. For the ESP32-C5 native USB CLI on Ubuntu, see the CLI instructions under **THE BEAST**. |
| DFU page does not open | Confirm that the client joined the Wi-Fi network created by `DFU`. If `poom.local` does not resolve, use the IP address displayed on the OLED. |
| Firmware update does not complete | Keep POOM powered, verify that the uploaded image matches the target hardware, reconnect to the DFU network if required, and retry only after reviewing the displayed error. |
| Wi-Fi cannot connect | Rescan, verify the selected access point, re-enter credentials, check signal range, and confirm that the network allows the connection. |
| SD card cannot mount | Reinsert the card, run `CHECK CARD`, verify the filesystem format, and ensure that no active operation was interrupted while the card was being written. |
| Feature behavior differs from another device | Compare `VER`, `BLD`, `RUN`, and `BOOT` in `FW INFO` before comparing application behavior. |
| Online feature cannot connect | Confirm normal Wi-Fi connectivity first, then verify any feature-specific credential such as the Edge Impulse API key. |

## Common operating rules

- Check **FW INFO** before reporting a problem or comparing behavior between devices.
- Keep POOM powered during firmware updates.
- Do not remove the SD card during active read, write, download, capture, or installation operations.
- Back up important SD-card content before using `APP CLEAN` or `FORMAT CARD`.
- Use **SETTINGS > WI-FI** for normal network connectivity and **THE BEAST** for observation, capture, and controlled network-testing tools.
- Keep passwords, API keys, and other secrets out of screenshots, logs intended for sharing, Issues, Pull Requests, and source-code commits.
- After a firmware update, confirm the installed version through **FW INFO** before continuing feature validation.

## Implementation references

- [Active menu entries](https://github.com/The-POOM/the_poom/tree/main/applications/poom_menu)
- [Firmware information screen](https://github.com/The-POOM/the_poom/blob/main/applications/poom_app_pack/src/menu_fw_info.c)
- [DFU screen](https://github.com/The-POOM/the_poom/blob/main/applications/poom_app_pack/src/menu_dfu.c)
- [Firmware-update module](https://github.com/The-POOM/the_poom/blob/main/modules/poom_fw_update/README.md)
- [Wi-Fi scan and configuration screen](https://github.com/The-POOM/the_poom/blob/main/applications/poom_app_pack/src/menu_poom_wifi_scan.c)
- [SD management screen](https://github.com/The-POOM/the_poom/blob/main/applications/poom_app_pack/src/menu_sd_browser.c)
- [SD-card driver](https://github.com/The-POOM/the_poom/blob/main/drivers/sd_card/README.md)
- [POOM Repository](https://github.com/The-POOM/the_poom)

## Development and support

- [Issues](https://github.com/The-POOM/the_poom/issues)
- [Pull Requests](https://github.com/The-POOM/the_poom/pulls)
- [Discussions](https://github.com/The-POOM/the_poom/discussions)