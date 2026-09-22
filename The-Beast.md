# THE BEAST

Documentation 1.0 | Firmware baseline 1.0-r9

THE BEAST contains Wi-Fi, BLE, RF, packet-capture, and network-diagnostics tools.

This category is intended for wireless analysis, protocol inspection, device discovery, packet capture, connectivity diagnostics, and controlled security testing. Some applications operate passively by observing radio traffic, while others actively transmit frames or generate test traffic.

Press **A** to enter the category, use **UP/DOWN** to choose an application, and press **A** to start it. **B** normally returns to the menu; individual applications may show additional OLED controls.

Use active radio, capture, and network-testing tools only on systems, devices, networks, and infrastructure you own or are authorized to test.

## Menu options

| Option | What it does and why it is useful | How to use it |
| --- | --- | --- |
| `CLI` | Opens the POOM USB command-line interface. It is useful for accessing functions that are easier to operate from a terminal, inspecting device behavior, testing commands, and accessing application, NFC, configuration, and drone-related functions. Technically, POOM exposes a serial console through the ESP32-C5 native USB CDC/ACM interface. | Select `CLI` and connect POOM to the computer using the USB data port. On Ubuntu, the ESP32-C5 native USB interface normally appears as `/dev/ttyACM0`. Before opening the terminal, disable `HUPCL` with `stty -F /dev/ttyACM0 -hupcl`, then open the console with `minicom -o -D /dev/ttyACM0 -b 115200`. Type `help` to display the available commands. Press **B** to return. |
| `OPENTHREAD CLI` | Opens the OpenThread command-line interface for inspecting and configuring Thread functionality. It can be used to review network state, interfaces, addresses, channels, and other Thread parameters available in the installed firmware. Technically, it exposes the OpenThread CLI through the POOM USB console. | Select it and open the USB serial console. It is available only when `CONFIG_OPENTHREAD_ENABLED` and `CONFIG_OPENTHREAD_CLI` are enabled in the firmware build. |
| `DEAUTH` | Provides controlled Wi-Fi deauthentication testing. It is useful for validating how owned access points and clients behave when management frames interrupt an active connection. Technically, POOM scans nearby APs, allows one to be selected, and transmits supported Wi-Fi management test frames according to the selected mode. | Start a scan, choose the test AP, select a mode, review the status on the display, and stop the test before leaving the application. |
| `DEAUTH DET` | Detects Wi-Fi deauthentication activity without actively transmitting. It is useful for observing abnormal disconnect activity, troubleshooting unstable wireless environments, or validating deauthentication tests performed in a lab. Technically, POOM monitors Wi-Fi management frames and displays detected events, reason information, correlation data, and detector settings. | Leave the detector running and review its pages when an event appears. An alert indicates that matching frames were observed; it does not by itself identify the cause or source. |
| `KARMA` | Tests Wi-Fi probe-response and association behavior using owned test clients. It is useful for evaluating how a client reacts to advertised networks and saved SSIDs in a controlled environment. Technically, POOM observes probe behavior and can generate compatible responses during the test session. | Configure the test SSID if prompted, start the session, observe the displayed state, and stop the test when finished. |
| `SPAM WIFI` | Generates multiple Wi-Fi beacon advertisements with test SSIDs. It is useful for testing Wi-Fi scanners, user interfaces, filtering behavior, or receiver performance. Technically, POOM transmits beacon frames containing generated or configured network names. These advertisements represent test networks and do not provide Internet connectivity. | Start transmission from the screen and observe the advertisements using a test receiver. Stop transmission before leaving the application. |
| `SPAM BLE` | Generates BLE advertisements for testing scanners, applications, and BLE detection behavior. Technically, POOM transmits supported Bluetooth Low Energy advertising payloads according to the selected mode. | Choose an available mode, start advertising, observe the advertisements with a test receiver, and stop transmission when finished. |
| `CAPTIVE PORTAL` | Creates a local Wi-Fi access point with a captive-portal workflow. It is useful for testing browser redirection, local onboarding interfaces, or captive-portal behavior on owned devices. Technically, POOM creates an AP and serves a local web interface to connected test clients. | Configure the requested parameters with the OLED keyboard, start the service, connect a test client to the displayed Wi-Fi network, and open its browser. |
| `BLE DETECT` | Scans and inventories nearby Bluetooth Low Energy advertisers. It is useful for discovering BLE devices, comparing signal strength, reviewing advertising information, and organizing observed devices. Available filters include `BLE DEVICES`, `TRACKERS`, and `WEARABLES`. Technically, POOM processes BLE advertisements, RSSI values, device information, and known signatures. | Select a filter, wait for the list to refresh, and press **A** on an item to view details. Save aliases when available. Signature matches are classification candidates and are not proof of device identity. |
| `WIFI DETECT` | Provides a structured view of nearby Wi-Fi activity. It is useful for identifying access points, observing clients associated with a selected AP, and filtering certain detected device categories. Available views include `WIFI DEVICES`, `AP CLIENTS`, `FLOCK/ALPR`, and `IP CAMERAS`. Technically, POOM observes Wi-Fi frames and extracts identifiers and traffic relationships visible on the monitored channel. | Select a filter and wait for scanning. For `AP CLIENTS`, select an AP first; POOM locks to its channel and derives observed client relationships from captured traffic. |
| `SNIFFER` | Captures raw wireless traffic for later protocol analysis. It is useful when traffic needs to be inspected in tools such as Wireshark or preserved for debugging. POOM supports Wi-Fi, BLE, and IEEE 802.15.4 capture modes and can save compatible PCAP data to SD or send capture data through UART. | Select the radio technology, channel, and capture mode. In Wi-Fi mode, `WPS` filters WPS EAP-Expanded/WFA traffic transported over EAPOL. Confirm the desired output and stop the capture before leaving. |
| `SNNIFER RT` | Provides host-assisted real-time capture for BLE or IEEE 802.15.4 traffic. It is useful when packets need to be inspected on a computer while they are being received instead of being analyzed later from the SD card. Technically, POOM receives radio frames and forwards capture data to the connected host. | Select BLE or IEEE 802.15.4. For IEEE 802.15.4, select the desired channel. Start the compatible host capture tool and stop the session before changing radio modes. |
| `SCAN CHANNELS` | Displays wireless activity by channel. It is useful for identifying active or quieter channels before starting captures, diagnostics, or controlled radio tests. Technically, POOM measures observable Wi-Fi or IEEE 802.15.4 activity and summarizes it on the display. | Select the radio technology and browse the available channels. In Wi-Fi mode, `A:AIR` opens `WIFI AIR`; `A:MIX` displays the observed frame mix and RTS/CTS rates. |
| `SCAN NET` | Discovers devices on the local IP network. It is useful for identifying reachable hosts after POOM connects to a Wi-Fi network and for basic LAN diagnostics. Technically, POOM uses ARP-based discovery and displays network parameters and discovered hosts. | Connect POOM through **SETTINGS > WI-FI**, open `SCAN NET`, review the network parameters, start discovery, and open a result to view available details. |
| `CLI ZIGBEE` | Opens the Zigbee command console included in supported firmware builds. It is useful for development, protocol testing, and inspecting Zigbee functionality from a terminal. Technically, it exposes the Zigbee command interface over the POOM USB console. | Select it, connect to the USB serial console, and use `help` to display available commands. It appears only when `CONFIG_ZB_ENABLED` is enabled. |
| `HTTP LOAD` | Generates repeated HTTP requests to a configured server. It is useful for controlled endpoint, network, and application load testing. Technically, POOM establishes network connections through its configured Wi-Fi interface, sends HTTP requests, and displays runtime counters. | Connect through **SETTINGS > WI-FI**, configure the target host and test parameters, start the test, inspect the counters, and stop the run when finished. |
| `PROBE REQ` | Observes Wi-Fi probe-request frames transmitted by nearby devices. It is useful for studying Wi-Fi discovery behavior and understanding what management traffic is visible on the active channel. Technically, POOM listens for probe-request management frames and displays the information available in the captured packet. | Wait for records to appear, navigate with **UP/DOWN**, and press **A** for details. A probe request does not prove that the sender is currently connected to the requested network. |

## CLI on Ubuntu

POOM uses the ESP32-C5 native USB CDC/ACM interface for the CLI.

On Ubuntu, the USB interface normally appears as:

```bash
/dev/ttyACM0
```

Before opening the serial console, disable `HUPCL`:

```bash
stty -F /dev/ttyACM0 -hupcl
```

This prevents the host from changing the serial-line state when the terminal session is opened or closed, which can interfere with the ESP32-C5 native USB CDC/ACM connection.

Then open the POOM CLI at `115200` baud:

```bash
minicom -o -D /dev/ttyACM0 -b 115200
```

Once the console is open, type:

```text
help
```

to display the available POOM commands.

If another ACM device is already connected, POOM may appear as `/dev/ttyACM1`, `/dev/ttyACM2`, or another number.

The active ACM devices can be checked with:

```bash
ls /dev/ttyACM*
```

If access to the serial port is denied, verify the current user permissions for the serial device.

The same USB console is also used by firmware features such as `OPENTHREAD CLI` and `CLI ZIGBEE` when those components are enabled in the firmware build.

## Common operating rules

- Stop one radio application before starting another so Wi-Fi, BLE, or IEEE 802.15.4 resources are released correctly.
- Configure a normal network connection through **SETTINGS > WI-FI** before using applications such as `SCAN NET` or `HTTP LOAD`.
- Scanner and detector results represent only traffic that POOM can receive at that moment. A device may not appear because it is out of range, not currently transmitting, using another channel, or operating with behavior that does not match the selected filter.
- RSSI indicates received signal strength and can help compare nearby transmitters, but it should not be interpreted as an exact distance measurement.
- Packet captures contain the traffic observable by the selected radio interface and channel. A capture may therefore represent only part of the complete communication.
- Preserve captures and test data on SD before powering the device off.
- Do not remove the SD card while a capture, download, save, or file operation is active.
- Stop active transmission tests before leaving the application whenever the interface provides an explicit stop function.

## Implementation references

- [Active menu entries](https://github.com/The-POOM/the_poom/tree/main/applications/poom_menu)
- [Application pack technical reference](https://github.com/The-POOM/the_poom/blob/main/applications/poom_app_pack/README.md)
- [PCAP capture](https://github.com/The-POOM/the_poom/blob/main/modules/poom_pcap/README.md)
- [Wireshark Bridge](https://github.com/The-POOM/poom-wireshark-bridge)
- [POOM Repository](https://github.com/The-POOM/the_poom)

## Development and support

- [Issues](https://github.com/The-POOM/the_poom/issues)
- [Pull Requests](https://github.com/The-POOM/the_poom/pulls)
- [Discussions](https://github.com/The-POOM/the_poom/discussions)
