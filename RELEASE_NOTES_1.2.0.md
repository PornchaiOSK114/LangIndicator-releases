# LangIndicator 1.2.0

## ดาวน์โหลด / Downloads

- `LangIndicator_Setup_1.2.0.exe` — ตัวติดตั้ง Windows / Windows installer
- `LangIndicator.exe` — รันโดยไม่ติดตั้ง / Standalone executable
- `SHA256SUMS.txt` — ค่า SHA-256 สำหรับตรวจไฟล์ / File integrity hashes

## สิ่งที่เปลี่ยน

- เพิ่มป้าย CAPS เมื่อเปิด Caps Lock ทั้งภาษาไทยและอังกฤษ รวมกรณีเปิดค้างก่อนเริ่มโปรแกรม
- แยกสีภาษาไทย/อังกฤษและสี CAPS ปรับแต่งได้ พร้อมเน้นสถานะที่เปลี่ยนชั่วคราว
- แยกการตรวจตำแหน่งพิมพ์ออกจากลูปหน้าจอ และทิ้งข้อมูลโฟกัสที่ล้าสมัย
- อ่านภาษาไม่ได้แสดง ?; ตรวจค่าตั้งค่าก่อนใช้และบันทึกอย่างปลอดภัย

## What's new

- Caps Lock status for Thai and English, including when already enabled at startup.
- Customizable language/CAPS colors and brief state-change highlighting.
- Caret detection runs separately from the display loop; stale results are discarded.
- Unknown input language displays ?; settings are validated and saved atomically.

## Install / Upgrade

Exit the previous version from its tray menu before installing or running this version.
The installer preserves existing settings and enables startup with Windows.
The files are not code-signed; verify the download source before running them.

## Validation and limitations

10 regression tests passed. A separate Windows text-field fixture verified all four
Thai/English × Caps Lock on/off states and the Caps-Lock-on-at-startup case. Source
and packaged EXE diagnostics passed. The installer compiled successfully.

These checks do not establish compatibility with every application, mixed-DPI monitor
setup, or an installation/uninstallation cycle. The badge helps users notice state;
it cannot guarantee that users will never type in the wrong language.

คู่มือ / Guides: [ไทย](https://github.com/PornchaiOSK114/LangIndicator-releases/blob/main/USER_GUIDE.md) · [English](https://github.com/PornchaiOSK114/LangIndicator-releases/blob/main/USER_GUIDE_EN.md)
