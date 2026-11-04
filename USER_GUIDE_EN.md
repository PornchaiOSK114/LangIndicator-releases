# LangIndicator 1.2.1 — User guide

## Install or upgrade

1. Exit the previous version from the LangIndicator tray icon beside the clock.
2. Download `LangIndicator_Setup_1.2.1.exe` from the latest Release.
3. Run the installer. It installs for the current Windows user; Python is not needed.
4. The installer enables startup with Windows and offers to launch the app when finished.

The application is not digitally signed. Verify the download source before proceeding
past any Windows warning. `SHA256SUMS.txt` in the Release lists the expected file hashes.

Upgrades retain settings in `%APPDATA%\LangIndicator\config.json`. Missing new options
use defaults. Save from Settings to persist them. To try without installation, download
and run `LangIndicator.exe`; it uses the same settings folder but does not add startup.

## Understand the badge

- `ENG`: English input layout. `ไทย`: Thai input layout.
- Yellow `CAPS`: Caps Lock is on, for either language. No CAPS: it is off.
- `?`: the input language could not be confirmed on this update.
- A brief outline draws attention to state changes or entry into a text field.

CAPS reports the lock state. Shift, keyboard layout and the application can change
actual letter case. The app does not infer your intended language or correct text.

## Customize

Right-click the ก/A tray icon → Settings. Check the hidden tray icons if needed.

- `caret`: follows the text caret; some controls use a field corner as a fallback.
- `ibeam`: follows the mouse while its cursor is an I-beam.
- `always`: follows the mouse continuously.
- Adjust font size, bold, padding, corner radius, opacity and offsets.
- Enable separate Thai/English colors, or disable them to use the common background.
- CAPS background/text colors are separate; its font size and padding follow the badge.
- Highlight duration defaults to 700 ms; set 0 to disable it.
- The default language polling interval is 50 ms. This is not a latency guarantee.

Save applies changes only after validation and successful writing. The tray Enable/Disable
command pauses temporarily; use Settings and Save to persist the enabled state.

## Troubleshooting and privacy

Try mouse modes if a particular app does not expose a caret. The badge may briefly hide
while switching fields or when a provider is slow, to avoid displaying stale positions.
Elevated apps, UAC and the lock screen may restrict access. Physical mixed-DPI monitor
setups and your specific applications may need further testing.

Invalid configuration files are not automatically overwritten; defaults are used.
Logs are stored in `%APPDATA%\LangIndicator\LangIndicator.log`.
When reporting a problem, include the app/version, badge mode and reproduction steps.
The app does not record typed text. Contact/Donate opens the relevant external app or
website only when selected.

## Uninstall

Windows Settings → Apps → Installed apps → LangIndicator → Uninstall.
Uninstallation removes the startup entry and settings folder. Back up
`%APPDATA%\LangIndicator\config.json` first if you want to retain your preferences.
For a standalone EXE, exit the app and delete the EXE. Delete only its settings folder
separately if you also want to remove settings.

## Recovery in 1.2.1

If the UI process stops unexpectedly, a supervisor attempts to restart it, with at most
three retries in a rolling 60 seconds. Repeated failures beyond that limit produce a
message instead of an endless restart loop. Explicit Exit from the tray is not restarted.

Task Manager may show several LangIndicator processes for the supervisor and UI.
Only one badge and tray icon should be displayed.

If the issue recurs, note the approximate time and application in use. Diagnostic files
are in `%APPDATA%\LangIndicator`: `LangIndicator.log`, `supervisor.log`, and
`native-crash.log`. These logs do not record typed text.
