# Release notes — firmware 1.4.0 + WiFi bridge 1.1.10 (2026-12-07)

Firmware for WT9932P4-TINY / ESP32-P4, built with ESP-IDF 5.4.4. Firmware behavior was tried on the author's hardware with a Pocket Master running **CFW 1.1.1** (Stock MIDI map). Delay Mod parameters may still feel stepped; the author chose to release the current version. The WiFi bridge remains 1.1.10 and is unchanged. CFW 1.1.2 changes nothing for MIDI/USB.

Update with OTA: open `docs/index.html` (or the GitHub Pages link), connect, tab **Backup & firmware**, select `firmware/pedaliera-firmware.bin`. From 1.3.8 on this also works from an iPhone through the WiFi bridge. The bootloader, partition table and OTA data are unchanged. Stored configurations are compatible in both directions.

WiFi bridge: update it over WiFi (`http://192.168.4.1/aggiorna`) with `wifi-bridge/bridge-firmware.bin`. Its other files are unchanged.

## New in 1.4.0 — expression target synchronization

- All enabled expression targets use one shared pedal position and are staged in a fixed T1 → T2 → T3 order.
- The cycle is 60 ms, up to about 50 SysEx writes/s total with three targets; expression writes are separated by at least 10 ms.
- Targets still send their turn when their mapped range produces an unchanged value.
- Curves, ranges and jitter filtering are unchanged. No position slew limiter is applied.

## Included from 1.3.11 — second full review

### Firmware 1.3.11
- Footswitch task stack 3 → 6 KB (the deepest press left ~100 bytes of headroom); USB receive-recovery task stack 2 → 3 KB.
- Expression pedals: the ADC is switched on/off (killswitch, configuration save) and read under one lock, so the killswitch can no longer hang the ADC driver and trigger a watchdog reboot.
- Block presses kept during a preset load are dropped instead of being applied against the previous preset's states when the load fails, and the next idle check re-reads the real states; they are also dropped on a Pocket Master disconnect.
- Preset sync phase transitions are atomic across the two cores (a well-timed preset press is no longer cancelled).
- Manual SysEx from the web app is rejected when it contains F7 bytes inside (TX buffer overflow).
- USB MIDI mode: one message at a time to the computer (buttons, pedals and MIDI IN could interleave bytes).

### WiFi bridge 1.1.10
- Outgoing message queue rebuilt: lines live in the bridge's own 16-entry queue and the HTTP server only receives a wake-up, re-sent by the 2 s diagnostics, so no line or memory is ever lost and replies can never stop permanently (the 1.1.7 counter could leak when a phone left WiFi range).
- When the queue is full, status lines are dropped before replies (saved, configuration, firmware update).
- WebSocket frames are sent whole or the connection is closed (a slow phone no longer receives truncated data).

### Web app
- A save from the iPhone keeps the WiFi bridge enabled with its pins (with a warning), so the phone can never cut itself off.
- Configurations larger than the pedalboard's command line (~39 KB, many layers and extra functions) are blocked with a clear message instead of being silently dropped.
- Expression pedals keep their slot after another pedal is removed (per-patch profiles and the OLED bar stayed on the wrong slot).
- Pre-save check: GPIO -1 ("leave empty for none"), disabled pedals with a GPIO outside 49–54, 1–16 buttons and 1–6 layers; backups with invalid counts are rejected.
- The "memory full" message matches the firmware version; firmware-update controls are re-enabled if the cable is pulled mid-update; edits made before the first read and late save confirmations no longer lose changes; no layer-name prompt (the pedalboard does not store layer names); dialogs translated.

## Included from 1.3.10 — reliability review

A full review of the firmware, the web app and the bridge looked for concrete failure scenarios; the important ones are fixed.

### On stage (firmware)
- **Pocket Master unplugged or switched off while a command was being sent:** the pedalboard could restart (the TX task used a USB transfer that the disconnect had just freed). The transfer is now re-checked under a lock, the RX recovery is protected too, and half-received data is cleared on every connect/disconnect.
- **Preset stuck:** a lost preset selection left the pedalboard waiting forever for its confirmation (wrong preset on the OLED, block LEDs off, fallback check stopped). After about 1.2 s it now follows the preset the Pocket Master reports. The "waiting for preset X" state is set before the command is sent, so a late reply about the old preset is ignored.
- **Block switch right after a preset change:** within about 0.5 s the new preset's block states are unknown, so the toggle could go the wrong way. The press is kept (the OLED shows e.g. "DRV ...") and applied in the right direction when the states arrive.
- **Logging:** per-message console output (Pocket Master acknowledgements, button presses, pedal values) moved to debug level; the 115200-baud console blocked the caller. A configuration save no longer copies the whole ~11 KB command to the console.
- **Lines to the web app:** a long reply holds the channel until its newline; status lines are written whole or skipped, never in the middle (USB and bridge). A save damaged on the way now gets an error reply.
- **Bridge link:** stopping or reconfiguring the bridge no longer races status writes from other tasks; 16 KB receive buffer.
- `set_layer` accepts only valid layer numbers.

### Global EQ: next slot (CFW 1.1+)
- The pedalboard reads the active Global EQ slot with the CFW command `12 18 00` when the Pocket Master connects, uses the notification the pedal sends when the slot changes, and re-reads it every ~5 s while idle. The next press always continues from the slot that is really active. With older CFW versions the action works as before.

### Web app
- Unsaved changes: orange marker on the Save button, a label showing where the configuration comes from, a warning when closing the page; an automatic re-read (WiFi or USB reconnection) never overwrites unsaved changes.
- Pre-save check with the firmware's rules and exact messages (e.g. "GPIO 18 used twice: Button 3 and LED Button 5"); GPIO 10/11 (OLED) and 24/25 (USB) blocked; confirmation before saving defaults that were never read from the pedalboard; visible error when nothing was sent or no reply arrives.
- Automatic reconnection over USB after an unplug or a pedalboard restart (also after a firmware update); on iPhone a silent bridge (dead connection after sleep) triggers a reconnect.
- Preset menus P01…F50 instead of a 0–99 number (5 used to select P06).
- Backups are checked and summarized before they replace the configuration.
- Removing a button keeps USB MIDI profiles and button combinations on the right buttons; removing a pedal keeps per-patch profiles on the right pedal; a new layer is reachable from "Switch layer" buttons that cycled through all layers.
- Fields are no longer re-drawn while you type.

### iPhone layout fix (web app, WiFi bridge 1.1.9)
- On phones the Buttons tab no longer scrolls sideways: the layer tabs wrap onto two per row instead of a horizontally scrolling strip, and the page itself can never scroll horizontally. The pedalboard firmware is unchanged (1.3.10).

### WiFi bridge 1.1.8
- A phone that sleeps without closing the connection no longer stalls the bridge (1 s send timeout instead of 5 s per message, TCP keep-alive, failing clients closed).
- No memory leak when the HTTP server is busy (at most 5 queued messages; extra ones are dropped and freed).
- An interrupted bridge update (`/aggiorna`) is cancelled after ~30 s; the previous version stays.

### Pocket Master CFW
- Checked against CFW 1.1.2 (2026-11-29): a display-only fix. Effect data and MIDI map are unchanged.

## Included from 1.3.8
- Firmware updates from an iPhone/iPad through the WiFi bridge; scenes in sync with CFW 1.1.x (idle preset check); Global EQ slot commands (CC 116); `pm_rx` diagnostics.

## Included from 1.3.4 and 1.2.0
- Optional WiFi bridge, compressed configuration saving, phone layout; reliable multi-action footswitches, expression pedals in real units with soft takeover, Set parameter / Change effect actions, CFW tap tempo, 161 effects, Italian / English web app.

## Data sources
Effect data comes from the open-source SonicMaster editor and from the public data of the [Pocket Master CFW web app](https://pocketmaster-cfw.guitar-training-generator.com/). Pocket Master CFW is an unofficial community project; this pedalboard is not affiliated with Sonicake or the CFW authors.
