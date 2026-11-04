# LangIndicator 1.2.1

## ดาวน์โหลด / Downloads

- `LangIndicator_Setup_1.2.1.exe` — ตัวติดตั้ง Windows / Windows installer
- `LangIndicator.exe` — รันโดยไม่ติดตั้ง / Standalone executable
- `SHA256SUMS.txt` — ค่า SHA-256 สำหรับตรวจไฟล์ / File integrity hashes

## สิ่งที่แก้ไข

- แก้กรณีคำสั่งปิดหน้าต่างป้ายทำให้ทั้งป้ายและไอคอน tray ปิดไปด้วย
- เพิ่มตัวดูแลเพื่อเปิดส่วนแสดงผลกลับหลังหยุดผิดปกติ จำกัด 3 ครั้งใน 60 วินาที
- คำสั่งออกจากโปรแกรมในเมนู tray ยังปิดตามปกติ โดยไม่เปิดกลับเอง
- กู้เธรดไอคอนที่หยุด และรักษาวงรอบอัปเดตเมื่อ callback เกิดข้อผิดพลาด
- เพิ่มบันทึกการเริ่ม/จบงานและข้อผิดพลาด โดยไม่เก็บข้อความที่พิมพ์

## Fixes

- Prevents a close request to the badge window from terminating the entire app.
- Adds bounded recovery of an unexpectedly terminated UI process: at most three
  restarts in a rolling 60-second window.
- Explicit Exit from the tray still closes normally, without restarting.
- Recreates a stopped tray thread and keeps display updates scheduled after callback errors.
- Adds lifecycle, exception and native-fault diagnostics without logging typed text.

## Install / Upgrade

Exit the previous version from its tray menu, then run the installer. Existing settings
are retained. The installer enables startup with Windows. Python is not required.
The files are not digitally signed; verify the download source before running them.
Multiple LangIndicator processes in Task Manager are expected for the supervisor and UI;
the app should still display only one badge and one tray icon.

## Validation and scope

19 regression tests passed. A Windows close-message test reproduced the defect on 1.2.0
and confirmed that 1.2.1 stays running. In a controlled packaged-EXE test, terminating
only the UI was followed by a ready replacement UI in about 2.9 seconds. Actual tray Exit
returned normally. An in-place upgrade to 1.2.1 preserved configuration, and diagnostics
from the installed EXE passed.

The exact trigger of the original disappearance remains unconfirmed; this release does
not claim that Visual Studio Code caused it. The 2.9-second result is one controlled test,
not a universal recovery-time guarantee. Fresh interactive Caps Lock smoke testing in
this patch run was interrupted by test-fixture/file-focus issues; it is not claimed as
passed. The language and Caps Lock readers were unchanged by this patch.

คู่มือ / Guides: [ไทย](https://github.com/PornchaiOSK114/LangIndicator-releases/blob/main/USER_GUIDE.md) · [English](https://github.com/PornchaiOSK114/LangIndicator-releases/blob/main/USER_GUIDE_EN.md)
