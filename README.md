# MIDI Pedalboard — public release package

This lightweight package is for users of the **WT9932P4-TINY board with ESP32-P4**. It contains the web app and prebuilt firmware binaries. It does not contain build caches, development logs, the ESP-IDF SDK, or dependency source trees.

**[Open the web app](docs/index.html)** — this single self-contained HTML file is the app included in this release.

> **Supported hardware:** WT9932P4-TINY with ESP32-P4 and the USB routing used by this project. Do not use this firmware or the eFuse procedure on another board or hardware revision unless you have verified its USB wiring.

## Development and installation help

This project was developed using **Antigravity IDE**. You can open the extracted release folder in Antigravity and ask its assistant to guide you through the installation one step at a time. The release package contains prebuilt firmware; it is not a source project to compile.

For example, ask Antigravity:

```text
Read this repository's README.md and guide me one step at a time through the first installation on my WT9932P4-TINY / ESP32-P4 using Windows and ESP-IDF 5.4.4. Help me identify the correct USB Serial/JTAG COM port and explain each command before I run it. Stop if the board, port, or eFuse state does not match the README. Do not run or approve the irreversible USB_PHY_SEL eFuse burn on my behalf; wait for me to review the warning and explicitly confirm it.
```

Antigravity can explain the steps and help interpret errors. Follow the hardware-specific instructions in this README; the eFuse change is permanent.

## Which installation path do I need?

| Board state | What to do |
| --- | --- |
| First installation; FUSB appears as **Espressif USB Serial/JTAG** in Windows | Follow **First-time installation** below. It flashes the firmware and then permanently programs one eFuse. |
| The board already exposes **USB CDC** and **USB MIDI** on FUSB | Do not run the initial installer. Use **Firmware updates** and upload only `firmware/pedaliera-firmware.bin` in the web app. |
| The eFuse is set, but the board does not start or CDC/MIDI do not appear | Stop and request help. The initial installer intentionally refuses to run again; do not try to burn the eFuse a second time. |

> **Important — do not reverse this order:** on a blank board, the initial installer first flashes the bootloader, partition table, OTA data, and firmware over USB Serial/JTAG. Only after that flash succeeds does it burn `USB_PHY_SEL`. After the board reboots, the firmware already on the ESP32-P4 exposes USB CDC and USB MIDI on FUSB. The web app can then connect for **future OTA updates**. The web app is not used to install the first firmware image. Burning the eFuse first can remove the FUSB Serial/JTAG path before the firmware that provides CDC/OTA is installed.

## First-time installation (Windows)

This is a one-time setup for a board that has not yet been switched to native USB MIDI. It installs the **prebuilt firmware files included in this repository**; it does not compile the source code. No Arduino IDE, VS Code, or manually installed Python is required.

### Programs and hardware you need

1. **Windows 10 or 11**.
2. **Espressif ESP-IDF 5.4.4 Tools Installer for Windows.** Use Espressif's [installer page](https://dl.espressif.com/dl/esp-idf/) and select version **5.4.4**, or follow the [official ESP32-P4 Windows setup guide](https://docs.espressif.com/projects/esp-idf/en/v5.4/esp32p4/get-started/windows-setup.html). When asked for install folders, use paths without spaces, such as `C:\Espressif`. Choose the ESP-IDF PowerShell environment at the end of setup. The installer provides the required Python environment, `esptool.py`, `espefuse.py`, and other ESP-IDF tools; do not install these separately.
3. **Chrome or Microsoft Edge** for the web app.
4. A **USB data cable** and the supported WT9932P4-TINY / ESP32-P4 board.
5. A way to download/extract the GitHub ZIP. Git is optional; downloading the ZIP in a browser is enough.

### A. Download and prepare the package

1. On the GitHub repository page, choose **Code → Download ZIP**.
2. Extract the ZIP and move/rename the extracted folder to a short path without spaces, for example `C:\pedaliera-release`.
3. Connect the board to the PC with the cable plugged into **FUSB**. Do not use a charge-only cable.
4. Find the correct COM port before continuing:
   - Press **Windows key + X → Device Manager**.
   - Expand **Ports (COM & LPT)**. Find the entry named **Espressif USB Serial/JTAG** (the exact wording may vary); the port is the value in parentheses, for example `COM18`.
   - To confirm which entry belongs to this board, unplug FUSB and note which entry disappears; reconnect FUSB and use the COM entry that returns. Do not choose another device's COM port.
   - You can also list the matching Espressif device from PowerShell with:

     ```powershell
     Get-CimInstance Win32_SerialPort |
       Where-Object { $_.PNPDeviceID -match 'VID_303A&PID_1001' } |
       Select-Object DeviceID, Name, PNPDeviceID
     ```

     Use the `DeviceID` shown, such as `COM18`, in the installer command. The installer checks for this USB ID itself and stops if the selected COM port is not the expected USB Serial/JTAG device.

   If no Espressif entry appears, check that the cable supports data, is connected to **FUSB**, and that the board is still in its initial USB Serial/JTAG state. A board that has already had `USB_PHY_SEL` programmed follows the OTA update procedure instead.

### B. Open the correct terminal and check the tools

1. Open the Start menu and launch **ESP-IDF 5.4.4 PowerShell**. Do not use a regular PowerShell window for the installer.
2. Run these commands one at a time:

   ```powershell
   idf.py --version
   python --version
   $env:IDF_PATH
   Test-Path "$env:IDF_PATH\components\esptool_py\esptool\esptool.py"
   Test-Path "$env:IDF_PATH\components\esptool_py\esptool\espefuse.py"
   ```

   Confirm the ESP-IDF version is **5.4.4** and both `Test-Path` commands return `True`. The Python command should work in this ESP-IDF terminal because its bundled environment has been activated.
3. Change to the extracted package directory:

   ```powershell
   cd C:\pedaliera-release
   ```

   If you chose a different folder, use its actual path.
4. If you did not identify the port in Device Manager, run the filtered PowerShell command in section **A** now and note its `DeviceID` value.

### C. Flash firmware and program the eFuse

Run this command, replacing `COM18` with the port found above:

```powershell
.\installazione-iniziale.ps1 -Port COM18
```

If PowerShell says scripts are disabled, run this command in the **same ESP-IDF PowerShell window**:

```powershell
Set-ExecutionPolicy -Scope Process Bypass
```

Then run the installer command again. This changes the policy only for that terminal session.

The installer checks that the COM port is the expected Espressif USB Serial/JTAG interface, reads `USB_PHY_SEL`, and verifies that all four firmware files are present. It asks for the exact confirmation `ATTIVA USB MIDI`, then writes the bootloader, partition table, initial OTA data, and application to the ESP32-P4. After the flash, inspect the board startup (display/LEDs, if present). The installer then asks you to enter ROM download mode manually: hold **BOOT**, press and release **RESET**, then release **BOOT**. Leave FUSB connected and type `DOWNLOAD MODE`. The script calls `espefuse.py --before no_reset` so it does not reset the chip out of download mode before communicating. Only then does it program `USB_PHY_SEL`. If flash fails or you do not confirm download mode, the eFuse is left unchanged. Keep the cable connected and do not close the terminal while it runs.

When it reports completion:

1. Unplug the USB cable.
2. Reconnect it to **FUSB** without holding BOOT.
3. In Device Manager, confirm that Windows now detects the board's USB CDC serial port and USB MIDI device.
4. Continue to [Open the web app](#open-the-web-app) and connect to the CDC port.

If the flash fails, the script stops without programming the eFuse. If the eFuse command reports a disconnect, do not run the burn again blindly: reconnect FUSB and check whether CDC and USB MIDI appeared. See [What the eFuse does](#what-the-efuse-does) before asking for recovery help.

### What the eFuse does

On the supported WT9932P4-TINY board, FUSB initially uses the USB Serial/JTAG function. This firmware needs FUSB to operate as USB OTG Full-Speed so it can expose USB CDC (for the web app) and native USB MIDI at the same time. The **`USB_PHY_SEL` eFuse** selects that routing.

Programming this eFuse is **permanent and cannot be undone**. Afterward, FUSB is no longer available for Serial/JTAG flashing or debugging. **HUSB remains the USB host connector for the Pocket Master.** The installer reads the fuse first and stops if it is already set; never run an eFuse burn command manually to get around that check.

The installer writes the bootloader, partition table, OTA data, and app at their required flash offsets. It does not run `erase_flash`. If you are reinstalling a board that already contains settings, export a configuration backup from the web app first; settings may not be compatible with a changed partition layout.

## Open the web app

Open `docs/index.html`; it contains the app's HTML, CSS, and JavaScript in one file. It is ready for local use and GitHub Pages without additional app files.

- **Open locally:** extract the GitHub ZIP, then double-click `docs/index.html` and open it with Chrome or Microsoft Edge.
- **Open online:** enable GitHub Pages for the repository (Settings → Pages → deploy from the `main` branch and the `/docs` folder), then visit `https://<your-account>.github.io/<repository>/`.

Web Serial is available only in supported browsers and secure contexts. A local `file://` page is treated as a secure context by current browsers; if your browser or organization policy blocks serial access from local files, use the GitHub Pages HTTPS link instead. Connect FUSB and press **Connetti Seriale**. The app's interface is currently in Italian. Configuration and firmware update commands require **Pocket Master mode**; native USB MIDI mode suspends those commands.

## Firmware updates

Use this path only after the board already exposes CDC and USB MIDI on FUSB. **Do not burn the eFuse again and do not run the initial installer for a normal update.**

1. Download the new `pedaliera-firmware.bin` from the GitHub **Releases** page.
2. Open the web app, connect the board over FUSB, and switch to **Pocket Master mode**. If the board is in USB MIDI mode, hold the two configured mode-switch footswitches together for about 3 seconds. The button combination can be changed in the configuration.
3. In the web app's firmware update section, select the downloaded `.bin` file and start the update.
4. Keep the USB cable connected and the web app open. Wait for the transfer to finish and for the board to restart.

**Over WiFi from an iPhone/iPad (firmware 1.3.8 or later already installed, optional WiFi bridge 1.1.6 or later):** save `pedaliera-firmware.bin` in the Files app, join the `Pedaliera` network, open `http://192.168.4.1`, tab **Backup & firmware**, choose the file and start the update. Keep Safari open and the screen on until the green message (about a minute). The first update to 1.3.8 must be done with the USB cable: older firmware refuses updates over WiFi, and the web app says so. If the WiFi drops or the file is damaged, the board keeps its previous firmware (the image is SHA-256 verified before it is activated).

For OTA, select **only** the application `.bin`. Do not select `bootloader.bin`, `partition-table.bin`, or `ota_data_initial.bin`; those files are for first-time wired installation. OTA writes the application to the inactive app slot and leaves the partition table unchanged. A release that changes the partition table, bootloader, or eFuse requirements must provide its own recovery/update instructions.

## Features

- Controls a Sonicake Pocket Master connected to **HUSB**: reads/synchronizes state, selects among 100 presets, moves to the previous/next preset, sends tap tempo, and toggles effect modules.
- **Controls the Pocket Master from a traditional MIDI controller over 5-pin DIN:** connect the controller's MIDI OUT to the pedalboard's female **MIDI IN** socket. The pedalboard receives MIDI through its 6N138 optocoupler and forwards supported messages to the Pocket Master over USB. This is a physical DIN MIDI input; it does not require USB MIDI from the external controller. Enable/configure MIDI IN in the web app as needed.
- Exposes a composite USB device on **FUSB**: class-compliant USB MIDI for a DAW or MIDI software, plus USB CDC for the web app. A configurable two-footswitch hold switches modes.
- Configures up to 16 footswitch profiles and 6 layers. This firmware snapshot starts with 9 buttons and 2 layers. Actions include short/long press, module toggle, preset selection, tap tempo, layer switching, custom CC, custom SysEx, patch-scene jumps with return, **Set parameter** (value A / value B of any parameter, e.g. a solo boost) and **Change effect** (effect A / effect B in a block, optionally with up to 4 parameter values).
- Effect-aware data for **161 effects / 730 parameters**, taken from SonicMaster and the Pocket Master CFW web app, including the CFW's own models (Studio, Tape, Dual, Shimmer, Swell and Lo-Fi Delay; Studio Verb, Ambient, Freeze, Duck Verb, Gated; Studio EQ, Cut 24, Parametric 3, Tilt EQ) and the extra knobs the CFW adds to the stock delays and reverbs.
- The firmware reads the active preset from the Pocket Master: the effect loaded in every block, every parameter's real value and the preset BPM. LEDs of Set parameter / Change effect follow the real patch state.
- In Pocket Master mode, each footswitch supports one main action and up to three additional actions, executed in order (the order can be changed in the web app). Each can use its own action and short/long press behavior. Commands are paced by the Pocket Master's acknowledgements, so several actions on one switch all arrive. Custom CC buttons can send a configured fixed value, a momentary value, or toggle between 127 and 0, and offer a menu of ready-made **Pocket Master CFW commands** (looper, tap, tap + note value, Sync, delay note, bank/preset, block on/off, footswitch modes, tuner, Global EQ on/off and Global EQ slots 1–4, drum).
- Tap tempo can write the DLY Time (default) or set the **preset BPM on the Pocket Master CFW** (CC 68/69), so every delay and modulation with Sync on follows; a third mode also writes the DLY Time when the delay's Sync is off.
- Native Pocket Master scenes are separate named actions: **Base (CC 85)**, **Scene 1 (CC 82)**, and **Scene 2 (CC 83)**. They always send only value 127. After any preset change the pedalboard returns to Base (and tells the Pocket Master so); a preset changed on the Pocket Master itself is detected within about one second even when the CFW does not announce it. A mapped base-scene button LED starts on; selecting Scene 1 or 2 moves the indicator to the mapped button. A custom CC with the same CC number remains a normal custom CC and keeps its selected behavior. Native scene actions are also separate from **Scene / Patch Jump**, which selects firmware-managed presets and returns to the origin patch.
- **Global EQ: next slot** action (Pocket Master CFW 1.1+, CC 116): each press moves to the next Global EQ slot among the ones you tick (for example 1 → 3 → 4 → 1) and shows it on the OLED. The pedalboard reads the active slot from the Pocket Master (SysEx `12 18 00`, also pushed by the pedal when the slot changes), so it always continues from the right slot.
- Configures footswitch LEDs and the OLED layout, including preset, layer, USB, BPM, and expression-pedal information.
- Supports up to 6 expression pedals with calibration, soft takeover, Pocket Master parameter assignments, or USB MIDI CC output. Assignments can vary by preset. Parameters are chosen by **block → effect → parameter**, with heel/toe values in the parameter's real unit (ms, Hz, %, dB, option) and a "Test" button. Soft takeover uses the real value read from the preset. The web app warns when the preset holds a different effect. A configurable footswitch combination can act as an expression killswitch.
- In USB MIDI mode, footswitches can send CC, Note, Program Change, and Tap Tempo messages with configurable values and momentary/toggle behavior. Expression pedals can send CC messages.
- Supports 5-pin DIN MIDI IN with passthrough, channel filtering, and remapping of all 16 MIDI channels, depending on the installed hardware wiring. Supported channel messages include Note On/Off, Control Change, Program Change, Channel Pressure, Pitch Bend, and Poly Aftertouch.
- The web app (Italian / English) is organized in tabs (Live, Buttons, Pedals, USB MIDI, Backup & firmware, Advanced) and adapts to phone screens. It reads the pedalboard configuration automatically on connect, shows the firmware version, provides live status, manual CC/SysEx sending, named and dated backups, and firmware updates (USB cable, or WiFi through the optional bridge). Every save shows a clear "saved" / "not saved (reason)" message and reads the configuration back. Before saving, the app checks the configuration with the same rules as the firmware and names exactly what to fix (for example a GPIO used twice); unsaved changes are marked on the Save button, are never overwritten by an automatic re-read, and trigger a warning when closing the page. The app reconnects by itself after a cable unplug or a pedalboard restart. Configuration is stored compressed in the board's NVS flash.
- **Optional WiFi bridge for iPhone/iPad** (Safari has no WebSerial): a small ESP32-S3 board on 3 wires creates its own WiFi network and serves the same web app at `http://192.168.4.1`. See [`wifi-bridge/README.md`](wifi-bridge/README.md).

## Latest firmware changes (1.4.0)

The expression pedal now publishes all enabled targets from one shared position sample in a fixed T1 → T2 → T3 order. The cycle is 60 ms (up to about 50 SysEx writes/s total for three targets), with at least 10 ms between writes. An unchanged value is still sent when a target's range is clamped, so that target keeps its place in the sequence. Curves, ranges and jitter filtering are unchanged; there is no position slew limiter. The author reports the pedal works well after changing the T3 assignment; delay Mod parameters may still feel stepped.

## Included in firmware 1.3.11 — reliability review

The 1.3.11 release followed a second full review of the firmware, the web app and the WiFi bridge.

- **Footswitch task stack doubled** (3 → 6 KB): the deepest press ("Change effect" plus the status line) left only about 100 bytes of headroom. The USB receive-recovery task also got more stack.
- **Expression pedal killswitch can no longer reboot the board:** switching the ADC off (killswitch, or a configuration save) while the pedal task was reading it could hang inside the ADC driver until the watchdog restarted the board. The ADC lifecycle and every read now share one lock (a few milliseconds at most).
- **Block presses kept during a preset load** are dropped (not guessed) if the preset's states never arrive, and the next idle check (~1 s) re-reads the real states; presses are also dropped on a Pocket Master disconnect. Sync phase changes are atomic across the two cores.
- A manually typed SysEx with F7 bytes inside is rejected (it could overflow the TX conversion buffer); in USB MIDI mode messages from buttons, pedals and MIDI IN are sent one at a time (no mixed bytes, no stuck notes).
- **WiFi bridge 1.1.10:** the outgoing message queue was rebuilt. The 1.1.7 in-flight counter could leak when a phone left WiFi range and, after five leaks, stop all replies to the iPhone until a power cycle. Lines now live in the bridge's own queue (16 entries) and the HTTP server only receives a wake-up, re-sent every 2 s; when the queue is full, status lines are dropped before replies. WebSocket frames are sent whole or the connection is closed (no truncated frames).
- **Web app:** a save from the iPhone can no longer switch off the bridge or change its pins (e.g. after "Restore defaults" or an old backup, which would cut the iPhone off until a USB cable is used); configurations too large for the pedalboard's 40 KB command line are blocked with a clear message; expression pedals keep their slot ("index") after another pedal is removed; GPIO -1, disabled pedals with an invalid GPIO and invalid button/layer counts are caught before saving; the "memory full" message matches the firmware version; dialogs are translated.

## Changes in 1.3.10

Reliability release after a full review of the firmware, the web app and the WiFi bridge.

- **No restart on a Pocket Master unplug:** unplugging or switching off the Pocket Master while a command was being sent could restart the pedalboard. The USB transfer is now re-checked under a lock; the pedalboard simply waits for the Pocket Master and reconnects.
- **No preset "stuck":** if a preset selection was lost, the pedalboard could wait forever for its confirmation (wrong preset on the OLED, block LEDs off). After about 1.2 s it now follows the preset the Pocket Master reports, and the sync state is set before the command is sent, so a late reply about the old preset cannot confuse it.
- **Block switch pressed right after a preset change:** within about 0.5 s the new preset's block states are not known yet; the press is now kept and applied in the right direction as soon as they arrive.
- **Footswitches never delayed by logging:** per-message console logs moved to debug level, and a configuration save no longer copies ~11 KB to the console (up to about 1 s of blocking before).
- **Lines to the web app are never split or mixed** (USB and WiFi bridge); a damaged save over WiFi now answers with an error instead of silence.
- **Global EQ: next slot** reads the active slot from the Pocket Master (CFW 1.1+).
- **Web app:** unsaved-changes marker and warnings, pre-save check with precise messages (GPIO 10/11 for the OLED and 24/25 for USB blocked), visible result of every save, automatic reconnection over USB, dead-WiFi detection on iPhone, preset menus P01…F50 instead of 0–99, backups checked before they replace the configuration, consistent references when removing buttons, pedals or adding layers.
- **WiFi bridge 1.1.9** (1.1.8 + phone layout fix: the Buttons tab no longer scrolls sideways): a sleeping phone can no longer stall the bridge (1 s send timeout, TCP keep-alive, dead clients closed), no memory leak when the server is busy, and an interrupted bridge update is cancelled after ~30 s instead of hanging.

## Changes in 1.3.8

- **Firmware updates from an iPhone/iPad** through the optional WiFi bridge (bridge 1.1.6). Each chunk carries its position, so a lost or repeated chunk is rejected at once; an update running from one link (USB or WiFi) cannot be disturbed by the other; the image is SHA-256 verified before activation and rollback stays enabled. The first update to 1.3.8 still needs the USB cable.
- **Scenes stay in sync with Pocket Master CFW 1.1.1:** changing preset on the Pocket Master while in SC1/SC2 is not always announced by CFW 1.1.x; the pedalboard now checks the current preset once per second while idle (a 14-byte request that never delays the footswitches) and resynchronizes scene, LEDs, OLED and preset values. After a preset change from SC1/SC2 the pedalboard also sends Base (CC 85).
- **Global EQ slots (CFW 1.1+, CC 116):** ready-made commands for slots 1–4 and a new **Global EQ: next slot** action with a checklist of the slots to cycle through.
- Diagnostics: short Pocket Master messages the pedalboard does not recognize appear in the web app monitor (tab Advanced) as `pm_rx` lines.
- Effect data checked against Pocket Master CFW 1.1.1: unchanged from CFW 1.0.3.

## Changes in 1.3.4

- **Optional WiFi bridge** (ESP32-S3, firmware in `wifi-bridge/`) to use the web app from an iPhone or iPad: own WiFi network with password, no router needed, the bridge updates itself over WiFi. The pedalboard side is off by default and uses UART2 on two free GPIOs (IO6/IO9 suggested); it never delays footswitches or MIDI.
- **Configuration saving fixed:** the configuration is stored compressed (about 10.9 KB → 3.2 KB) and the save uses much less RAM. If a save ever fails, the previous configuration is kept and the web app shows the reason.
- Web app: layout for phones, save confirmation messages, WiFi diagnostics; the status message reports free RAM.

## Changes in 1.2.0

- Firmware version shown on the OLED at startup and in the web app.
- Footswitches with several actions: every SysEx write waits for the Pocket Master's acknowledgement, and preset/scene changes get a short settle time, so no action is lost. Fast preset scrolling keeps only the latest selection.
- Expression pedals: block → effect → parameter selector with real units, soft takeover based on the value stored in the preset, effect-mismatch warning, automatic conversion of older percentage assignments when the transmitted values stay identical.
- New footswitch actions: Set parameter (A/B) and Change effect (A/B, with parameters); their LEDs follow the real preset state.
- Tap tempo can set the preset BPM on the Pocket Master CFW (CC 68/69).
- Ready-made Pocket Master CFW commands for the CC action.
- Web app: tabs, English language, automatic configuration read, named and dated backups, reorderable additional actions.
- The public release app is the single self-contained web app (now `docs/index.html`), bundled from the current development app sources.

Available features depend on the physical pedalboard wiring. FUSB pins are reserved for USB and cannot be assigned to buttons or LEDs.

## Pocket Master CFW compatibility

The pedalboard can send its native scene and Freeze commands to the community Pocket Master CFW using the CFW's **Stock MIDI map**: Base / Scene 1 / Scene 2 use CC 85 / 82 / 83, and FREEZE uses CC 114. FREEZE alternates 127 (on) and 0 (off), matching the CFW's documented threshold behavior. If the Pocket Master uses a **Custom MIDI map**, keep these CC assignments mapped to the same functions. See the [CFW MIDI manual](https://pocketmaster-cfw.guitar-training-generator.com/manual/#midi) and [CC recipes](https://pocketmaster-cfw.guitar-training-generator.com/midi/recipes/).

This is MIDI compatibility; the pedalboard does not install or update the Pocket Master CFW. Firmware 1.4.0 was tested by the author with Pocket Master **CFW 1.1.1** on the Stock MIDI map (earlier versions with CFW 1.0.3). CFW 1.1.2 (2026-11-29) only fixes a screen-theme drawing issue and changes nothing for MIDI/USB. The Global EQ slot commands need CFW 1.1 or later. The CFW-only features (BPM tap, ready-made CFW commands, CFW effect models) need the CFW; everything else also works with the stock Pocket Master firmware.

## Parts list and wiring reference

This is the parts list and default pin map for the current WT9932P4-TINY build. Some items depend on the enclosure and how many controls you install.

### Parts

| Qty. | Part | Notes |
| ---: | --- | --- |
| 1 | WT9932P4-TINY board with ESP32-P4 | Required target board. |
| 1 | 0.96-inch 128×64 I²C OLED, SSD1306 | Four-wire module: VCC, GND, SDA, SCL. A compatible SSD1306 I²C module is required. |
| 9 | SPST momentary footswitches, normally closed (NC) | Current default configuration has 9 switches. |
| 8 | 3 mm two-lead indicator LEDs for footswitches | Default map assigns individual LEDs to buttons 1–7 and 9; button 8 has no individual LED. |
| 3 | 3 mm two-lead indicator LEDs for layer/status indication | Default layer LED pins are GPIO12, GPIO13, and GPIO31. This makes **11 LEDs total** in the default build: 8 footswitch LEDs + 3 layer LEDs. |
| Up to 6 | Expression pedals or compatible potentiometer assemblies | Each needs 3.3 V, GND, and a wiper/signal connection. The pedals themselves are optional. |
| 1 | Female 5-pin DIN socket | MIDI IN only. |
| 1 | 6N138 optocoupler | MIDI IN isolation stage. Power pin 8 from 5 V; keep its output at ESP32-safe 3.3 V with the pull-up resistor below. |
| 1 | 220 Ω resistor | Series resistor on the MIDI DIN input side of the 6N138. |
| 1 | 10 kΩ resistor | Pull-up from 6N138 pin 6 (output) to 3.3 V; connect pin 6 to GPIO15. Do not pull the output up to 5 V. |
| As required | One current-limiting resistor per LED | Do not connect an LED directly to an ESP32 GPIO. Choose LED resistors for the LED and 3.3 V supply. |
| Optional, 1 | Panel-mount 4-pin USB-C female socket/breakout | Only if you want a panel-mounted FUSB connection. It must carry USB D+, D−, 5 V, and GND correctly; the board's existing FUSB port is sufficient. |
| As required | Wire, perfboard/PCB, enclosure, headers, and USB data cable | Match wire and connector ratings to the circuit; keep USB data lines short and correctly paired. |

### Default GPIO assignments

Use these assignments when building the default 9-button layout. In the web app, hardware GPIO assignments can be changed, but each physical wire must match the configured GPIO. Keep GPIO24 and GPIO25 reserved for FUSB USB data.

| Control | GPIO assignment |
| --- | --- |
| Footswitch 1–9 inputs | GPIO16, 17, 18, 19, 20, 21, 22, 14, 23, respectively |
| Footswitch 1–9 LEDs | GPIO27, 30, 33, 34, 26, 32, 28, unassigned, 29, respectively |
| Layer LEDs 1–3 | GPIO13, GPIO12, GPIO31, respectively |
| Expression pedal signal inputs | Any supported ADC GPIO from GPIO49 through GPIO54; assign a different pin to each pedal. Firmware supports up to 6 pedals. |
| OLED SDA | GPIO10; I²C at 400 kHz. The firmware probes I²C addresses 0x3C and 0x3D. |
| OLED SCL | GPIO11. |
| MIDI IN data from 6N138 output | GPIO15 (UART1 RX), 31,250 baud. This is the default and must not be shared with another control. |
| Optional WiFi bridge (ESP32-S3) | GPIO6 = TX → bridge RX, GPIO9 = RX ← bridge TX (UART2, 921,600 baud), plus GND. Enabled in the web app; see `wifi-bridge/README.md`. |
| Onboard resources to avoid | GPIO51 drives the board's RGB LED (do not use it for a pedal), GPIO35 is the onboard button, GPIO36–38 are strapping pins (37/38 = console UART), GPIO39–44 are the microSD slot. |

### Basic connections

- **NC footswitch:** connect the switch between its assigned GPIO and GND. The firmware uses the internal pull-up and treats the pressed/closed state as active.
- **LED:** connect each GPIO to its LED through its own current-limiting resistor, observing LED polarity; connect the other LED lead to GND. Confirm the chosen GPIO can drive the intended current and use a transistor driver if needed.
- **Expression pedal:** connect 3.3 V, GND, and the wiper to one assigned ADC GPIO (GPIO49–GPIO54). Do not feed 5 V into an ESP32-P4 input.
- **OLED:** connect VCC to 3.3 V, GND to GND, SDA to GPIO10, and SCL to GPIO11. Verify the module accepts 3.3 V logic.
- **MIDI IN to control Pocket Master:** use the pin-by-pin 6N138 wiring instructions below. The firmware reads MIDI at 31,250 baud on GPIO15 (UART1 RX) and forwards supported incoming channel messages to the Pocket Master over USB. Never connect the DIN socket directly to GPIO15.
- **Panel USB-C socket (optional):** use it only as a correctly wired extension/breakout of FUSB. USB D+/D− route to the board's FUSB data path (GPIO24/25 on this target), with 5 V and GND wired as specified by the board/socket. Do not use this socket for MIDI DIN or connect its data pins to GPIO15.

#### MIDI IN: exact 6N138 wiring

Connect the circuit with power off. Read the molded pin numbers on the DIN socket; do not infer pin numbers from a front- or rear-view drawing. The 6N138 numbers below are viewed from the top, with the notch at the top: pins 1–4 run down the left side, and pins 8–5 run down the right side.

| Part/pin | Connect it to |
| --- | --- |
| DIN socket pin 4 | One lead of the **220 Ω** series resistor. |
| Other lead of the 220 Ω resistor | 6N138 **pin 2** (input LED anode). |
| DIN socket pin 5 | 6N138 **pin 3** (input LED cathode). |
| 6N138 pin 8 (VCC) | The board's **5 V** supply. This powers the optocoupler only; it is not the GPIO signal voltage. |
| 6N138 pin 5 (GND) | Board GND. This is the ESP32-side ground; do not connect it to DIN pin 2. |
| 6N138 pin 6 (output) | GPIO15 (UART1 RX), and one end of the **10 kΩ** pull-up resistor. |
| Other end of the 10 kΩ pull-up resistor | **3.3 V**. This sets the output high level safe for GPIO15. |
| 6N138 pins 1, 4, and 7 | Leave unconnected for this wiring. |
| DIN socket pins 1, 2, and 3 | Leave unconnected for this MIDI IN circuit. |

In short: the 220 Ω resistor is in series between DIN pin 4 and 6N138 pin 2; DIN pin 5 goes to 6N138 pin 3; the optocoupler output at pin 6 goes to GPIO15 and is pulled up to 3.3 V through 10 kΩ. Pin 8 receives 5 V, but **5 V must never connect to pin 6, GPIO15, or the 10 kΩ pull-up's 3.3 V end**. The optocoupler keeps the DIN input electrically isolated from the ESP32 side.

**MIDI IN circuit tutorial:** [Watch the user-provided tutorial](https://www.youtube.com/watch?v=GxfHijjn0ZM). Follow the pin-by-pin wiring and resistor values above for this pedalboard if the tutorial shows a different output pull-up or signal voltage.

The pin map above is taken from the firmware defaults. Confirm the physical board header labels and the exact revision of your WT9932P4-TINY before soldering; do not assume GPIO numbers are the same as header pin numbers.

### Default pedalboard shortcuts

These are firmware defaults and can be changed in the web app:

- **Pedalboard mode switch:** hold physical footswitches **3 + 8** together for **3 seconds** to switch between Pocket Master control mode and USB MIDI mode.
- **Expression pedal killswitch:** hold physical footswitches **5 + 2** together for **5 seconds** to toggle the expression pedal killswitch. This disables or re-enables expression pedal output without unplugging the pedals.

The two combinations are separate. Make sure the corresponding footswitches are installed and configured; do not assign the same pair to both functions.

## Troubleshooting

- **No COM port appears:** try a known data cable and another USB port, then check Device Manager. The initial installer accepts only the Espressif USB Serial/JTAG interface on FUSB.
- **The installer says `USB_PHY_SEL` is already set:** do not run the initial installation again. Use OTA from the web app if CDC is working.
- **The browser does not offer a serial port:** use Chrome or Edge, serve the app through GitHub Pages/HTTPS or `localhost`, and reconnect FUSB.
- **The web app cannot communicate or OTA will not start:** make sure the selected port is the board's CDC port, close other applications using it, and switch to Pocket Master mode.
- **The board disconnects during eFuse programming:** do not retry the burn blindly. Reconnect FUSB and check whether USB CDC and MIDI have appeared.
