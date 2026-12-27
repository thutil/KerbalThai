# KerbalThai (ThaiLocalization)

![Kerbal Space Program Version](https://img.shields.io/badge/KSP-1.12.x-0052cc)
![Translation Progress](https://img.shields.io/badge/Translation_Progress-Complete-2ea44f)
![License](https://img.shields.io/badge/License-MIT_%2F_OFL-5c6bc0)

มอดภาษาไทยและการแสดงผลฟอนต์สำหรับเกม Kerbal Space Program (KSP 1.12.x)

Thai Localization and Typography Rendering Modification for Kerbal Space Program (KSP 1.12.x)

![ศูนย์อวกาศพร้อมคำอธิบายอาคารภาษาไทย / Space Center with a Thai building tooltip](PluginData/screenshots/space-center.jpg)

| โรงประกอบยานและข้อมูลชิ้นส่วน / Editor and part info | หน้าจอการบิน / Flight HUD |
| :---: | :---: |
| ![โรงประกอบยานพร้อมข้อมูลชิ้นส่วนภาษาไทย / Editor with Thai part info](PluginData/screenshots/editor.jpg) | ![หน้าจอการบินภาษาไทย / Flight HUD in Thai](PluginData/screenshots/flight.jpg) |

---

## ภาษาไทย (Thai)

### บทนำ

KerbalThai เป็นมอดภาษาไทยสำหรับเกม Kerbal Space Program พัฒนาขึ้นเพื่อส่งเสริมประสบการณ์การสำรวจอวกาศของผู้เล่นชาวไทยให้มีความสมบูรณ์แบบและราบรื่นยิ่งขึ้น มอดนี้ประกอบด้วยระบบจัดการฟอนต์ความละเอียดสูง (Signed Distance Field - SDF) ซึ่งผสานเข้ากับระบบแสดงผล TextMesh Pro ของตัวเกมโดยตรง ทำให้ตัวอักษร สระ และวรรณยุกต์ภาษาไทยได้รับการจัดวางอย่างประณีต คมชัดทุกระดับสายตา และลดปัญหาการซ้อนทับหรือการตัดขอบของตัวอักษร

นอกจากระบบการแสดงผลอักษรแล้ว มอดนี้ยังรวบรวมชุดคำแปลที่ครอบคลุมเนื้อหาสำคัญของเกม ตั้งแต่หน้าจอหลัก การตั้งค่า ส่วนต่อประสานการบิน (HUD) คลังชิ้นส่วนยานยนต์และคำอธิบาย ภารกิจการบิน บทเรียนฝึกสอน ตลอดจนข้อมูลทางดาราศาสตร์และวิทยาศาสตร์

### ความคืบหน้าการแปลภาษา

- สัดส่วนความครอบคลุมคำแปล: แปลครบทุกข้อความที่ควรแปลแล้ว รวมส่วนเสริม Breaking Ground (11,568 จาก 12,750 ข้อความของเกม)
- mod อื่น ๆ: แปลเมนู ปุ่ม และข้อความอีกราว 2,900 รายการ (เช่น MechJeb, SCANsat, KIS/KAS, Station Parts Expansion Redux) และชื่อกับคำอธิบายของชิ้นส่วนจาก mod อีก 203 ชิ้น ส่วนชื่อชิ้นส่วนต้องติดตั้ง ModuleManager ด้วย
- ข้อความที่ตั้งใจคงไว้เป็นภาษาอังกฤษ: ศัพท์เทคนิค (เช่น Δv, SAS, RCS, Apoapsis/Periapsis) ชื่อเฉพาะ รหัสภายในเกม และคำค้นหาชิ้นส่วน (Part Search Tags) เพื่อให้ความหมายไม่คลาดเคลื่อนและช่องค้นหาชิ้นส่วนทำงานได้ตามปกติ
- ระบบสำรองข้อความ (Fallback): ข้อความหรือคีย์คำศัพท์ที่ยังมิได้รับการแปลเป็นภาษาไทย จะแสดงผลเป็นภาษาอังกฤษตามต้นฉบับโดยอัตโนมัติ ทำให้ผู้เล่นสามารถดำเนินเกมได้อย่างราบรื่นและไม่ส่งผลกระทบต่อเสถียรภาพของตัวเกม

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

### ข้อจำกัดทางเทคนิคและข้อจำกัดความรับผิดชอบ

#### ข้อจำกัดด้านการแสดงผลสระและวรรณยุกต์

ในบางหน้าต่างหรือส่วนต่อประสานผู้ใช้ (User Interface) อาจพบกรณีที่สระหรือวรรณยุกต์ไทยแสดงผลในลักษณะสระจม สระลอย หรือมีตำแหน่งเหลื่อมล้ำไม่สมบูรณ์ ทั้งนี้เป็นผลสืบเนื่องมาจากข้อจำกัดเชิงสถาปัตยกรรมของเอนจิน Unity และระบบแสดงผลข้อความดั้งเดิมของตัวเกม Kerbal Space Program ซึ่งมิได้ถูกสร้างขึ้นมาเพื่อรองรับกระบวนการจัดวางรูปอักขระซับซ้อนหลายชั้น (Complex Script Shaping) ของอักษรไทยแต่กำเนิด แม้ระบบ Signed Distance Field (SDF) และ TextMesh Pro Fallback ในมอดนี้จะช่วยจัดระยะและชดเชยการแสดงผลอย่างเต็มความสามารถแล้วก็ตาม แต่ข้อจำกัดเรื่องความสูงของบรรทัด (Line Height) และขนาดกรอบจำกัดข้อความ (Bounding Box) ในหน้าต่างดั้งเดิมบางส่วนของตัวเกม ยังคงส่งผลให้เกิดการตัดทอนหรือการเบี่ยงเบนของสระได้ในบางจุด

#### ข้อจำกัดความรับผิดชอบ

มอดนี้จัดทำขึ้นและเผยแพร่เพื่อให้ใช้งานตามสภาพจริง ("AS IS") โดยไม่มีการรับประกันความสมบูรณ์ ความถูกต้อง หรือความเหมาะสมต่อวัตถุประสงค์หนึ่งใดทั้งสิ้น ผู้พัฒนาขอปฏิเสธความรับผิดชอบต่อความเสียหาย การสูญหายของข้อมูลเซฟเกม ความขัดข้องของระบบ หรือผลกระทบใด ๆ ที่อาจเกิดขึ้นจากการติดตั้ง ใช้งาน หรือดัดแปลงมอดนี้ ผู้ใช้งานเป็นผู้ยอมรับความเสี่ยงที่อาจเกิดขึ้นทั้งหมดด้วยตนเอง จึงขอแนะนำให้ผู้เล่นสำรองข้อมูลเซฟเกม (Save Files) ไว้ก่อนเริ่มการติดตั้งเสมอ

### ความต้องการของระบบและสภาพแวดล้อมที่ผ่านการทดสอบ

- Kerbal Space Program เวอร์ชัน 1.12.5 (ระบบปฏิบัติการ Windows, macOS และ Linux)
- ส่วนเสริม Making History เวอร์ชัน 1.12.1
- ส่วนเสริม Breaking Ground เวอร์ชัน 1.7.1

### สัญญาอนุญาตและลิขสิทธิ์

- ฟอนต์ Noto Sans Thai ได้รับการเผยแพร่ภายใต้สัญญาอนุญาต SIL Open Font License เวอร์ชัน 1.1 (สามารถตรวจสอบรายละเอียดฉบับเต็มได้ที่ไฟล์ `PluginData/OFL.txt`)

---

## English

### Overview

KerbalThai is a dedicated Thai localization and typography rendering modification for Kerbal Space Program. Designed to deliver an authentic and seamless space exploration experience for Thai-speaking players, the modification integrates a high-resolution Signed Distance Field (SDF) typography pipeline into the Unity TextMesh Pro fallback architecture. This implementation ensures that Thai script, including tone marks and complex vowel placements, renders crisply across various display resolutions while minimizing clipping or visual artifacts.

Alongside its typography engine, KerbalThai provides a comprehensive translation catalog encompassing core user interfaces, flight instruments, parts catalogs, contract missions, tutorials, celestial bodies, and scientific experiments.

### Translation Progress

- Coverage Metric: Every string meant to be translated is now in Thai, including the Breaking Ground expansion (11,568 of 12,750 game strings).
- Other Mods: About 2,900 menu, button and message strings from other mods (such as MechJeb, SCANsat, KIS/KAS and Station Parts Expansion Redux) are translated, plus the names and descriptions of 203 mod parts. The part names need ModuleManager.
- Intentionally Kept in English: Technical terms (such as Δv, SAS, RCS, Apoapsis/Periapsis), proper names, internal identifiers, and part search tags, so that meanings stay precise and the in-game part search keeps working.
- Graceful Fallback: Strings that have not yet been translated into Thai automatically default to their original English text, ensuring full gameplay continuity and preserving game engine stability.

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

### Technical Limitations and Disclaimer

#### Typography and Diacritic Placement Limitations

Users may observe instances where certain Thai vowels or tone marks appear sunken, misaligned, or overlapping within specific user interface elements. This behavior originates from structural constraints within Unity and Kerbal Space Program's legacy text rendering pipelines, which were not natively designed to parse multi-tiered complex script shaping characteristic of the Thai writing system. Although our custom Signed Distance Field (SDF) font asset and TextMesh Pro fallback architecture substantially mitigate text alignment anomalies, hardcoded bounding boxes and rigid line-height parameters in select game interfaces may still cause occasional diacritic clipping or displacement.

#### Disclaimer of Liability

This modification is provided "as is", without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, or non-infringement. In no event shall the authors or copyright holders be held liable for any claim, damages, game crashes, corrupted saves, loss of progress, or other liabilities arising from, out of, or in connection with the installation, configuration, or use of this software. Users assume full responsibility for their game environment and are strongly advised to back up save data prior to installation.

### Compatibility and Tested Environment

- Kerbal Space Program version 1.12.5 (Windows, macOS, and Linux x64)
- Making History Expansion version 1.12.1
- Breaking Ground Expansion version 1.7.1

### Licenses and Attributions

- Font Asset: Noto Sans Thai, distributed under the SIL Open Font License, Version 1.1 (see `PluginData/OFL.txt`).
