# KerbalThai (ThaiLocalization)

มอดภาษาไทยและการแสดงผลฟอนต์สำหรับเกม Kerbal Space Program (KSP 1.12.x)

Thai Localization and Typography Rendering Modification for Kerbal Space Program (KSP 1.12.x)

---

## ภาษาไทย (Thai)

### บทนำ

KerbalThai เป็นมอดภาษาไทยสำหรับเกม Kerbal Space Program พัฒนาขึ้นเพื่อส่งเสริมประสบการณ์การสำรวจอวกาศของผู้เล่นชาวไทยให้มีความสมบูรณ์แบบและราบรื่นยิ่งขึ้น มอดนี้ประกอบด้วยระบบจัดการฟอนต์ความละเอียดสูง (Signed Distance Field - SDF) ซึ่งผสานเข้ากับระบบแสดงผล TextMesh Pro ของตัวเกมโดยตรง ทำให้ตัวอักษร สระ และวรรณยุกต์ภาษาไทยได้รับการจัดวางอย่างประณีต คมชัดทุกระดับสายตา และปราศจากปัญหาการซ้อนทับหรือการตัดขอบ

นอกจากระบบการแสดงผลอักษรแล้ว มอดนี้ยังรวบรวมชุดคำแปลที่ครอบคลุมเนื้อหาสำคัญของเกม ตั้งแต่หน้าจอหลัก การตั้งค่า ส่วนต่อประสานการบิน (HUD) คลังชิ้นส่วนยานยนต์และคำอธิบาย ภารกิจการบิน บทเรียนฝึกสอน ตลอดจนข้อมูลทางดาราศาสตร์และวิทยาศาสตร์

### คุณสมบัติเด่น

- การแสดงผลอักษรไทยคุณภาพสูง: ใช้โครงสร้างฟอนต์แบบ Signed Distance Field ร่วมกับระบบ Fallback ของ TextMesh Pro เพื่อการแสดงผลที่คมชัดในทุกความละเอียดหน้าจอ
- การทำงานร่วมกับระบบเกมโดยสมบูรณ์: เชื่อมต่อเข้ากับระบบ Localizer ดั้งเดิมของเกม ข้อความที่ยังไม่ได้แปลจะแสดงผลเป็นภาษาอังกฤษตามปกติโดยไม่ส่งผลกระทบต่อเสถียรภาพของเกม
- ระบบปรับขนาดอักษรตามต้องการ: สามารถปรับขนาดตัวอักษรภาษาไทยได้ทันทีขณะอยู่ในเกม โดยระบบจะบันทึกการตั้งค่าแยกกันระหว่างหน้าเมนูหลักและฉากการควบคุมยาน
- รองรับเนื้อหาเสริมอย่างเป็นทางการ: สามารถใช้งานร่วมกับตัวเกมหลักและเนื้อหาเสริมทั้ง Making History และ Breaking Ground

### วิธีการติดตั้ง

1. คัดลอกโฟลเดอร์ `ThaiLocalization` ไปวางไว้ในโฟลเดอร์ `GameData` ของเกม Kerbal Space Program  
   (เส้นทางปลายทางจะมีลักษณะดังนี้: `Kerbal Space Program/GameData/ThaiLocalization/`)
2. ไปยังโฟลเดอร์หลักของเกม Kerbal Space Program แล้วเปิดไฟล์ `buildID64.txt` ด้วยโปรแกรมแก้ไขข้อความ เช่น Notepad หรือ TextEdit
3. ค้นหาบรรทัด `language = en-us` (หรือรหัสภาษาเดิมที่ตั้งไว้) แล้วแก้ไขเป็น `language = th`
4. บันทึกไฟล์และเริ่มเปิดเกมตามปกติ

#### ข้อควรทราบที่สำคัญ

- ตัวเกม Kerbal Space Program ตรวจสอบภาษาที่ใช้งานจากไฟล์ `buildID64.txt` ขณะเริ่มต้นระบบผ่านฟังก์ชัน `Localizer.GetLanguageIdFromFile()` เท่านั้น การเปลี่ยนค่าภาษาในไฟล์ `settings.cfg` จะไม่มีผลต่อการแสดงผลภาษาในเกม
- หากมีการตรวจสอบความสมบูรณ์ของไฟล์เกม (Verify Integrity of Game Files) หรือเมื่อตัวเกมได้รับการอัปเดตผ่าน Steam ไฟล์ `buildID64.txt` อาจถูกเขียนทับกลับเป็นค่าเริ่มต้น ในกรณีดังกล่าว จำเป็นต้องเข้าไปแก้ไขค่านั้นใหม่อีกครั้ง

### ปุ่มลัดการใช้งานในเกม

| ปุ่มลัด | การทำงาน |
| :--- | :--- |
| `Alt` + `=` | ปรับเพิ่มขนาดตัวอักษรภาษาไทยขึ้น 5% |
| `Alt` + `-` | ปรับลดขนาดตัวอักษรภาษาไทยลง 5% |
| `Alt` + `D` | บันทึกข้อมูลการวินิจฉัยฟอนต์และสถานะคำแปลลงในไฟล์ `KSP.log` |

หมายเหตุ: การปรับขนาดตัวอักษรจะแยกการบันทึกระหว่างฉากเมนูหลักและฉากจำลองการบิน โดยค่าที่ปรับจะถูกจัดเก็บลงในไฟล์ `PluginData/ThaiLocalization.cfg` โดยอัตโนมัติ

### ความต้องการของระบบและสภาพแวดล้อมที่ผ่านการทดสอบ

- Kerbal Space Program เวอร์ชัน 1.12.5 (ระบบปฏิบัติการ Windows, macOS และ Linux)
- ส่วนเสริม Making History เวอร์ชัน 1.12.1
- ส่วนเสริม Breaking Ground เวอร์ชัน 1.7.1

### ลิขสิทธิ์และคำขอบคุณ

- ฟอนต์ Noto Sans Thai ได้รับการเผยแพร่ภายใต้สัญญาอนุญาต SIL Open Font License เวอร์ชัน 1.1 (ดูรายละเอียดได้ที่ `PluginData/OFL.txt`)
- โครงการรวบรวมและพัฒนาคำแปล: [KSP-THTranslation](https://github.com/bankjirapan/KSP-THTranslation)

---

## English

### Overview

KerbalThai is a dedicated Thai localization and typography rendering modification for Kerbal Space Program. Designed to deliver an immersive and authentic space exploration experience for Thai-speaking players, the modification integrates a high-resolution Signed Distance Field (SDF) typography pipeline into the Unity TextMesh Pro fallback architecture. This implementation guarantees that Thai script, including tone marks and complex vowel placements, renders crisply across all resolutions without clipping or visual artifacts.

Alongside its typography engine, KerbalThai provides a comprehensive translation database encompassing core user interfaces, flight instruments, parts catalogs, contract missions, tutorials, celestial bodies, and scientific experiments.

### Key Features

- High-Fidelity Thai Typography: Powered by a dedicated Signed Distance Field font asset attached to the TextMesh Pro fallback system, preserving crisp glyph outlines and accurate diacritic alignment.
- Native Integration: Directly hooks into KSP's built-in localization pipeline. Untranslated text cleanly defaults to English without compromising performance or stability.
- Dynamic In-Game Font Scaling: Allows immediate adjustment of Thai text scaling during gameplay, with independent profiles preserved for the main menu and flight scenes.
- Expansion Support: Fully compatible with the base game as well as the Making History and Breaking Ground expansions.

### Installation Instructions

1. Copy the `ThaiLocalization` directory into the `GameData` folder of your Kerbal Space Program installation.  
   (The resulting directory path should be `Kerbal Space Program/GameData/ThaiLocalization/`).
2. Navigate to the root folder of Kerbal Space Program and open the `buildID64.txt` file using any text editor.
3. Locate the line specifying `language = en-us` (or your current language code) and modify it to `language = th`.
4. Save the file and launch the game.

#### Important Notes

- Kerbal Space Program reads its language identifier exclusively from `buildID64.txt` during the initial bootstrap sequence via `Localizer.GetLanguageIdFromFile()`. Editing the language field inside `settings.cfg` has no effect on runtime localization.
- If you perform an integrity check on game files or when Steam automatically updates the game, `buildID64.txt` may be reset to default values. If this occurs, simply re-apply the language modification above.

### In-Game Keyboard Shortcuts

| Shortcut | Description |
| :--- | :--- |
| `Alt` + `=` | Increase Thai font scale by 5% |
| `Alt` + `-` | Decrease Thai font scale by 5% |
| `Alt` + `D` | Output localization and typography diagnostic metrics to `KSP.log` |

Note: Font scaling values are maintained independently between the main menu and flight scenes. Customized settings are automatically saved to `PluginData/ThaiLocalization.cfg`.

### Compatibility and Tested Environment

- Kerbal Space Program version 1.12.5 (Windows, macOS, and Linux x64)
- Making History Expansion version 1.12.1
- Breaking Ground Expansion version 1.7.1

### Credits and Licenses

- Font Asset: Noto Sans Thai, distributed under the SIL Open Font License, Version 1.1 (see `PluginData/OFL.txt`).
- Translation and Tooling Project: [KSP-THTranslation](https://github.com/bankjirapan/KSP-THTranslation).
