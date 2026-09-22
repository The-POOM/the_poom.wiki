# THE ZEN

Documentation 1.0 | Firmware baseline 1.0-r9

THE ZEN contains music, BLE control, NFC, infrared, and local-web functions.

This category is intended for interaction, media control, NFC inspection and emulation, infrared control, and local browser-based access to POOM. Some applications use Bluetooth Low Energy, NFC, Wi-Fi, infrared, or SD storage, depending on the selected function.

Press **A** to enter the category, use **UP/DOWN** to select an application, and press **A** to start it. **B** normally returns to the menu; each application may provide additional OLED controls.

Stop the active application before starting another one so BLE, Wi-Fi, NFC, infrared, or storage resources are released correctly.

## Menu options

| Option | What it does and why it is useful | How to use it |
| --- | --- | --- |
| `MIDI` | Turns POOM into a BLE MIDI controller. It is useful for music creation, motion-based control, experimentation with MIDI applications, and custom performance interfaces. Technically, POOM sends BLE MIDI events generated from motion and button input, with note, melody, scale, drum, and threshold-based behavior depending on the selected mode. | Start `MIDI`, pair POOM from the receiving computer, tablet, phone, or MIDI host, and wait for the BLE connected state. Use the on-screen controls to select the desired note, threshold, melody scale, or drum mode. |
| `CONTROL` | Turns POOM into a BLE HID multimedia controller. It is useful for controlling music players, presentations, and applications that accept standard media-key input. Technically, POOM sends BLE HID consumer-control reports such as play/pause, previous track, next track, and volume actions. | Start `CONTROL`, pair POOM with the host, confirm the connected state, and use the buttons according to the mapping shown on the OLED. Exit the application before switching to another BLE controller mode. |
| `NFC` | Opens POOM's NFC workflows for card reading, Amiibo, compatible emulation, MIFARE Classic restore, and saved NFC data. It is useful for identifying supported tags, inspecting available information, working with saved images, and testing supported NFC behavior. Technically, POOM communicates with compatible NFC technologies through its NFC reader and processes supported NFC-A, MIFARE, Ultralight/NTAG, ISO-DEP, NDEF, EMV, and stored-image workflows. | Open `NFC`, choose `SCAN`, `AMIIBO`, `EMULATE`, `RESTORE MFC`, or `STORAGE`, then follow the instructions shown on the display while holding the card or tag close to the reader. |
| `PICOPASS` | Reads and inspects supported PicoPass/iCLASS credentials. It is useful for viewing available credential identifiers and saving supported results for authorized analysis. Technically, POOM communicates with compatible PicoPass/iCLASS credentials and displays information that can be obtained by the implemented reader workflow. | Start `PICOPASS`, hold a supported credential close to the reader, wait for the operation to complete, inspect the result, and use the save action when available. |
| `IR UNIV` | Turns POOM into a programmable infrared remote. It is useful for learning commands from existing remotes, storing them, browsing saved command sets, and transmitting them to supported devices. Technically, POOM captures compatible IR signals, stores supported command data, and retransmits selected commands through its infrared hardware. | Start `IR UNIV`, choose the desired operation, point POOM toward the target device for transmission, or point the original remote toward POOM when learning. Browse compatible `.ir` files from SD when needed. |
| `POOM WEB` | Starts POOM's local browser interface and device-side command bridge. It is useful for accessing supported POOM functions from a computer or phone without navigating every operation from the OLED. Technically, POOM starts a local HTTP service and exposes the pages and commands implemented by the installed firmware build. | Start `POOM WEB`, wait for the network and service information shown by POOM, connect a client to the relevant POOM network or configured local network, and open the displayed local address in a browser. Stop the service before changing Wi-Fi functions. |

## MIDI

`MIDI` sends MIDI over Bluetooth Low Energy. The display shows the pairing or connection state together with the active controller configuration.

In melody mode, POOM uses the selected note and the configured pentatonic major or minor scale. In drum mode, the configured hit threshold determines when motion produces an output event.

1. Open **THE ZEN > MIDI**.
2. Enable Bluetooth pairing on the computer, tablet, phone, or MIDI host.
3. Select the POOM MIDI device and wait until the OLED shows the connected state.
4. Choose a note, adjust the hit threshold when using drum mode, or select the desired melody scale.
5. Move or use POOM according to the active controller mapping.

A BLE connection confirms only the communication link between POOM and the host. The receiving MIDI application determines how notes are routed, recorded, synthesized, or played.

## CONTROL

`CONTROL` is a BLE HID media controller. It sends standard host multimedia actions instead of MIDI events.

It can be used with music players, presentation software, browsers, and other applications that accept operating-system media keys.

1. Open **THE ZEN > CONTROL**.
2. Open Bluetooth settings on the receiving device and pair with POOM.
3. Wait for the connected state on the OLED.
4. Open the target media application.
5. Test the button mapping displayed by POOM.
6. Exit the application when finished so the BLE controller resources are released.

The host operating system and the active application determine which media commands are accepted. If a command is ignored, first confirm the BLE connection and then test the same command with another compatible media application.

## NFC

The NFC application contains five top-level workflows.

| NFC option | What it does | How to use it |
| --- | --- | --- |
| `SCAN` | Reads and identifies supported cards and tags. Depending on the technology, POOM can display available NFC-A, MIFARE, Ultralight/NTAG, ISO-DEP, NDEF, and EMV information. | Select `SCAN`, hold one card or tag close and steady near the reader, and review the result pages shown on the OLED. |
| `AMIIBO` | Provides workflows for compatible NTAG215 Amiibo data, including copy, use, and catalog synchronization functions supported by the installed firmware. | Select `AMIIBO`, then choose `COPY AMIIBO`, `USE AMIIBO`, or `SYNC CATALOG`. A working Wi-Fi connection is required for catalog synchronization. |
| `EMULATE` | Emulates supported NFC images and modes stored by POOM. It is useful for testing supported tag behavior with compatible readers. | Select a compatible source from storage or SD, confirm the selected image or mode, and start emulation. Stop the session before choosing another NFC workflow. |
| `RESTORE MFC` | Restores selected MIFARE Classic data to a compatible target card. It is useful for authorized recovery, test-card preparation, and controlled duplication of supported data. | Choose a valid source, verify the target card and restore mode, review the displayed information, and confirm only when the selected source and destination are correct. |
| `STORAGE` | Browses compatible NFC data saved by POOM. It is useful for reviewing stored captures and selecting them for supported workflows such as inspection or emulation. | Open storage, select an entry, review its information, and use the actions offered by the installed firmware. Keep backups before replacing or deleting files. |

NFC results depend on the card technology, memory organization, configured access controls, keys, and information that the card makes available.

Detecting a card type or reading public information does not provide access to protected memory.

`RESTORE MFC` writes data to a target card. Always verify both the source data and the target card before confirming the operation.

Use NFC functions only with cards, tags, and credentials you own or are authorized to inspect, store, emulate, or restore.

## PICOPASS

`PICOPASS` reads supported PicoPass/iCLASS credentials and displays the information available through the implemented reader workflow.

Compatible results can be stored on the SD card for authorized inspection or later analysis.

1. Open **THE ZEN > PICOPASS**.
2. Hold one supported credential close to the reader.
3. Keep the credential steady while POOM performs the read operation.
4. Review the information shown on the display.
5. Use the available save action when required.
6. Protect saved files because they may contain credential identifiers.

Unsupported, protected, or unreadable credentials may provide limited information or no result.

## IR UNIV

`IR UNIV` manages compatible infrared remote-control signals.

It supports learning from a physical remote, browsing stored `.ir` files, and transmitting selected commands.

1. Open **THE ZEN > IR UNIV**.
2. Choose the required operation: learn, browse, or transmit.
3. For learning, point the original remote toward POOM and press the source button when prompted.
4. For stored commands, insert the SD card, browse to a compatible `.ir` file, and choose the desired command.
5. For transmission, point POOM toward the target device and activate the selected command.

Infrared range, direction, carrier compatibility, and command support depend on the target device and the captured signal.

Keep a clear line of sight between POOM and the target infrared receiver.

## POOM WEB

`POOM WEB` starts the local HTTP interface and device-side command bridge.

It provides browser-based access to the functions exposed by the installed firmware and allows supported workflows to be controlled from another device on the relevant network.

1. Open **THE ZEN > POOM WEB**.
2. Wait for POOM to display the network and service status.
3. Connect the computer, phone, or tablet to the relevant POOM network or configured local network.
4. Open the address shown by POOM in a web browser.
5. Use only the pages, endpoints, and commands exposed by the installed build.
6. Exit `POOM WEB` when finished before starting another Wi-Fi application.

The available web pages, commands, and endpoints depend on the installed firmware build.

Local service availability does not imply Internet access.

## Common operating rules

- Pair one BLE controller role at a time. Exit `MIDI` or `CONTROL` before starting another BLE application.
- Keep the NFC card or tag steady and close to the reader during a read, restore, or emulation-related workflow.
- Remove other nearby NFC cards or metal objects when communication is unreliable.
- Verify the selected NFC source and target before any operation that writes data to a card.
- Do not remove the SD card while NFC, infrared, web, or file-browser operations are reading or writing files.
- Stop `POOM WEB` before starting another Wi-Fi function that requires control of the same network resources.
- Record the installed version from **SETTINGS > FW INFO** when comparing feature behavior between firmware builds.

## Implementation references

- [Active menu entries](https://github.com/The-POOM/the_poom/tree/main/applications/poom_menu)
- [Application pack technical reference](https://github.com/The-POOM/the_poom/blob/main/applications/poom_app_pack/README.md)
- [NFC application component](https://github.com/The-POOM/the_poom/tree/main/applications/poom_nfc)
- [Infrared driver](https://github.com/The-POOM/the_poom/tree/main/drivers/ir)
- [Web module](https://github.com/The-POOM/the_poom/tree/main/modules/poom_web)
- [POOM Repository](https://github.com/The-POOM/the_poom)

## Development and support

- [Issues](https://github.com/The-POOM/the_poom/issues)
- [Pull Requests](https://github.com/The-POOM/the_poom/pulls)
- [Discussions](https://github.com/The-POOM/the_poom/discussions)