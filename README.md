# LangIndicator

**ป้ายบอกภาษาและ Caps Lock ใกล้จุดพิมพ์ สำหรับ Windows 11**  
**A floating keyboard-language and Caps Lock badge for Windows 11**

ช่วยให้สังเกตภาษาก่อนพิมพ์ / See the current input language before you type.

## ดาวน์โหลด / Download

**[ดาวน์โหลดเวอร์ชันล่าสุด / Download latest release](https://github.com/PornchaiOSK114/LangIndicator-releases/releases/latest)**

รุ่น **1.2.1**: เลือก `LangIndicator_Setup_1.2.1.exe` เพื่อติดตั้ง หรือ `LangIndicator.exe`
เพื่อลองรันโดยไม่ติดตั้ง ปิดรุ่นเดิมจากไอคอนข้างนาฬิกาก่อนเปิดรุ่นใหม่

Version **1.2.1**: download `LangIndicator_Setup_1.2.1.exe` to install, or
`LangIndicator.exe` to run without installation. Exit the previous version from its
tray menu first. Python is not required.

ไฟล์ยังไม่มีลายเซ็นดิจิทัล Windows อาจแสดงคำเตือน ให้ตรวจว่าเป็นไฟล์จากแหล่งที่ไว้ใจก่อนเปิด
และตรวจ SHA-256 เทียบกับ `SHA256SUMS.txt` ใน Release ได้

The application is not code-signed. Windows may show a warning; verify the source
before running it. Release assets include `SHA256SUMS.txt` for integrity checks.

## มีอะไรใหม่ / What's new in 1.2.1

- ป้องกันคำสั่งปิดหน้าต่างป้ายจากการปิดทั้งโปรแกรม  
  Prevents badge-window close requests from terminating the app.
- เปิดส่วนแสดงผลกลับเมื่อหยุดผิดปกติ โดยจำกัดจำนวนครั้ง  
  Restarts an unexpectedly stopped UI with a bounded retry policy.
- เลือกออกจากโปรแกรมผ่านเมนู tray แล้วยังปิดตามปกติ  
  Explicit tray Exit still closes normally.
- เพิ่ม log เพื่อช่วยตรวจกรณีป้ายหรือไอคอนหาย  
  Adds lifecycle and error logs to help diagnose disappearing badges or icons.

## ความสามารถหลัก / Main features

- แสดง `CAPS` เมื่อเปิด Caps Lock รวมกรณีเปิดค้างก่อนเริ่มโปรแกรม  
  Shows `CAPS` when Caps Lock is on, including at startup.
- สีไทย/อังกฤษแยกกัน พร้อมสีพื้นและอักษร CAPS ที่ปรับได้  
  Separate Thai/English colors and customizable CAPS colors.
- เน้นขอบชั่วคราวเมื่อสถานะเปลี่ยน เพื่อให้สังเกตง่ายขึ้น  
  Briefly highlights changes in language or Caps Lock state.
- ตรวจตำแหน่งพิมพ์ในเธรดแยก และทิ้งผลเก่าหลังเปลี่ยนช่องพิมพ์  
  Runs caret detection off the UI thread and discards obsolete focus results.
- ถ้ายืนยันภาษาไม่ได้จะแสดง `?`  
  Displays `?` when the target input language cannot be confirmed.
- ปรับสี ขนาด ระยะขอบ ความทึบ และโหมดตามขีดพิมพ์/เมาส์ได้  
  Customize colors, size, padding, opacity and caret/mouse placement.

![ป้ายภาษาไทยพร้อม Caps Lock / Thai badge with Caps Lock](images/thai-caps.png)

## คู่มือ / Guides

- [คู่มือภาษาไทย: ติดตั้ง ใช้งาน ตั้งค่า และถอนโปรแกรม](USER_GUIDE.md)
- [English user guide](USER_GUIDE_EN.md)
- [Release notes 1.2.1](RELEASE_NOTES_1.2.1.md)

ทดสอบบน Windows 11; บางแอปอาจไม่เปิดเผยตำแหน่งพิมพ์ ให้ลองโหมด `ibeam` หรือ `always`
CAPS บอกสถานะล็อก ไม่รับรองว่าอักษรถัดไปเป็นตัวใหญ่ เพราะยังขึ้นกับ Shift และแอป
โปรแกรมไม่แก้ข้อความหรือเลือกภาษาที่ตั้งใจให้โดยอัตโนมัติ และไม่บันทึกข้อความที่พิมพ์

Tested on Windows 11. Some applications do not expose their caret; use `ibeam` or
`always` mode in those cases. CAPS indicates lock state, not a guarantee of uppercase
output. The app does not infer your intended language, edit your text, or log typed text.
Mixed-DPI setups and individual applications may need additional testing.

## สนับสนุนผู้พัฒนา / Support

เปิดเมนู Donate ในแอปสำหรับ PromptPay หรือสนับสนุนผ่าน [Ko-fi](https://ko-fi.com/krutee)

Use the app's Donate menu for PromptPay, or support the developer on [Ko-fi](https://ko-fi.com/krutee).

ออกแบบและสร้างโดย พรชัย ครองธรรมชาติ / Designed and built by Pornchai Krongthammachart  
ติดต่อ / Contact: teenoy@hotmail.com
