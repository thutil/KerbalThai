# KerbalThai (ThaiLocalization)

![Kerbal Space Program Version](https://img.shields.io/badge/KSP-1.12.x-0052cc)
![Translation Progress](https://img.shields.io/badge/Translation_Progress-Complete-2ea44f)
![License](https://img.shields.io/badge/License-MIT_%2F_OFL-5c6bc0)

มอดภาษาไทยและการแสดงผลฟอนต์สำหรับเกม Kerbal Space Program (KSP 1.12.x)

Thai Localization and Typography Rendering Modification for Kerbal Space Program (KSP 1.12.x)

![โรงประกอบยานพร้อมธงชาติไทยและข้อมูลชิ้นส่วนภาษาไทย / Editor with the Thai flag and Thai part info](PluginData/screenshots/editor.jpg)

| ![หน้าโหลดเกม / Loading screen](PluginData/screenshots/loading.jpg)<br>หน้าโหลดเกม<br>Loading screen | ![ศูนย์อวกาศ / Space Center](PluginData/screenshots/space-center.jpg)<br>ศูนย์อวกาศ<br>Space Center | ![หน้าจอการบิน / Flight HUD](PluginData/screenshots/flight.jpg)<br>หน้าจอการบิน<br>Flight HUD |
| :---: | :---: | :---: |
| ![สัญญาทดสอบชิ้นส่วน / Part testing contract](PluginData/screenshots/contract-part-test.jpg)<br>สัญญาทดสอบชิ้นส่วน<br>Part testing contract | ![สัญญาสำรวจ Mun / Mun exploration contract](PluginData/screenshots/contract-explore-mun.jpg)<br>สัญญาสำรวจ Mun<br>Mun exploration contract | ![รายการสัญญาทั้งหมด / Contract list](PluginData/screenshots/contract-list.jpg)<br>รายการสัญญาทั้งหมด<br>Contract list |
| ![สัญญาจัดวางดาวเทียม / Satellite contract](PluginData/screenshots/contract-satellite.jpg)<br>สัญญาจัดวางดาวเทียม<br>Satellite contract | ![สัญญาจาก mod SCANsat / SCANsat mod contract](PluginData/screenshots/contract-scansat.jpg)<br>สัญญาจาก mod SCANsat<br>SCANsat mod contract | ![อาคารบริหาร / Administration Building](PluginData/screenshots/administration.jpg)<br>อาคารบริหาร<br>Administration Building |

---

## ภาษาไทย (Thai)

### บทนำ

KerbalThai เป็นมอดภาษาไทยสำหรับเกม Kerbal Space Program พัฒนาขึ้นเพื่อส่งเสริมประสบการณ์การสำรวจอวกาศของผู้เล่นชาวไทยให้มีความสมบูรณ์แบบและราบรื่นยิ่งขึ้น มอดนี้ประกอบด้วยระบบจัดการฟอนต์ความละเอียดสูง (Signed Distance Field - SDF) ซึ่งผสานเข้ากับระบบแสดงผล TextMesh Pro ของตัวเกมโดยตรง ทำให้ตัวอักษร สระ และวรรณยุกต์ภาษาไทยได้รับการจัดวางอย่างประณีต คมชัดทุกระดับสายตา และลดปัญหาการซ้อนทับหรือการตัดขอบของตัวอักษร ข้อความยาวส่วนใหญ่ เช่น รายละเอียดสัญญา จะขึ้นบรรทัดใหม่ตรงขอบคำไทย ไม่ตัดกลางคำ (คำอธิบายชิ้นส่วนยังตัดแบบเดิม)

นอกจากระบบการแสดงผลอักษรแล้ว มอดนี้ยังรวบรวมชุดคำแปลที่ครอบคลุมเนื้อหาสำคัญของเกม ตั้งแต่หน้าจอหลัก การตั้งค่า ส่วนต่อประสานการบิน (HUD) คลังชิ้นส่วนยานยนต์และคำอธิบาย ภารกิจการบิน บทเรียนฝึกสอน ตลอดจนข้อมูลทางดาราศาสตร์และวิทยาศาสตร์

### ความคืบหน้าการแปลภาษา

- สัดส่วนความครอบคลุมคำแปล: แปลครบทุกข้อความที่ควรแปลแล้ว รวมส่วนเสริม Breaking Ground (11,568 จาก 12,750 ข้อความของเกม)
- mod อื่น ๆ: แปลเมนู ปุ่ม และข้อความอีกราว 2,900 รายการ (เช่น MechJeb, SCANsat, KIS/KAS, Station Parts Expansion Redux) และชื่อกับคำอธิบายของชิ้นส่วนจาก mod อีก 203 ชิ้น ส่วนชื่อชิ้นส่วนต้องติดตั้ง ModuleManager ด้วย
- ข้อความที่ตั้งใจคงไว้เป็นภาษาอังกฤษ: ศัพท์เทคนิค (เช่น Δv, SAS, RCS, Apoapsis/Periapsis) ชื่อเฉพาะ รหัสภายในเกม และคำค้นหาชิ้นส่วน (Part Search Tags) เพื่อให้ความหมายไม่คลาดเคลื่อนและช่องค้นหาชิ้นส่วนทำงานได้ตามปกติ
- ชื่อบริษัทในสัญญา: ตั้งใหม่เป็นชื่อล้อเลียนแบบไทย เช่น "เจ๊บรับซื้อของเก่าและอะไหล่ยาน" (Jeb's Junkyard) ชื่อเดิมดูได้ในคำบรรยายของแต่ละบริษัท
- ระบบสำรองข้อความ (Fallback): ข้อความหรือคีย์คำศัพท์ที่ยังมิได้รับการแปลเป็นภาษาไทย จะแสดงผลเป็นภาษาอังกฤษตามต้นฉบับโดยอัตโนมัติ ทำให้ผู้เล่นสามารถดำเนินเกมได้อย่างราบรื่นและไม่ส่งผลกระทบต่อเสถียรภาพของตัวเกม

### วิธีการติดตั้ง

#### สิ่งที่ต้องมี

- Kerbal Space Program 1.12.x
- [ModuleManager](https://github.com/sarbian/ModuleManager/releases/latest) (ไม่บังคับ) ใช้เฉพาะการแปลชื่อและคำอธิบายชิ้นส่วนจากมอดอื่น ให้แตกไฟล์ ZIP แล้ววางไฟล์ `ModuleManager.x.x.x.dll` ไว้ใน `GameData` โดยตรง หากมีไฟล์นี้อยู่แล้ว ไม่ต้องติดตั้งซ้ำ

#### ขั้นตอนการติดตั้ง

1. **ปิดเกม** แล้วสำรองโฟลเดอร์ `saves` ไว้ก่อน
2. **ดาวน์โหลดมอด** จาก [ไฟล์ ZIP เวอร์ชันล่าสุด](https://github.com/thutil/KerbalThai/archive/refs/heads/main.zip) (หรือกดปุ่ม **Code → Download ZIP** ที่ด้านบนของหน้านี้) แล้วแตกไฟล์
3. **เปลี่ยนชื่อโฟลเดอร์** ที่แตกออกมาจาก `KerbalThai-main` เป็น `ThaiLocalization`
4. **เปิดโฟลเดอร์ของเกม** หากใช้ Steam ให้คลิกขวาที่ Kerbal Space Program → **Manage → Browse local files**
5. **ย้ายโฟลเดอร์ `ThaiLocalization`** ไปไว้ใน `GameData` ให้ได้โครงสร้างดังนี้

   ```text
   Kerbal Space Program/
   ├── buildID64.txt
   └── GameData/
       ├── Squad/
       └── ThaiLocalization/
           ├── Localization/
           ├── Patches/
           ├── PluginData/
           └── Plugins/
   ```

   หากเปิด `ThaiLocalization` แล้วพบโฟลเดอร์ `KerbalThai-main` ซ้อนอยู่ข้างใน ให้ย้ายไฟล์ข้างในออกมาหนึ่งชั้น

6. **ตั้งภาษาของเกม** เปิดไฟล์ `buildID64.txt` ในโฟลเดอร์หลักของเกมด้วย Notepad หรือ TextEdit แก้บรรทัด `language` เป็นค่านี้ แล้วบันทึก

   ```text
   language = th
   ```

7. **เปิดเกม** หากติดตั้งสำเร็จ เมนูหลักจะแสดงคำว่า `Start Game (เริ่มเกม)`

> ต้องแก้ภาษาที่ `buildID64.txt` เท่านั้น การแก้ `LANGUAGE` ใน `settings.cfg` ไม่มีผล

#### การแก้ปัญหาที่พบบ่อย

| อาการ | วิธีแก้ |
| :--- | :--- |
| เกมยังเป็นภาษาอังกฤษทั้งหมด | ตรวจว่า `buildID64.txt` เป็น `language = th` แล้วปิดและเปิดเกมใหม่ |
| เคยเป็นภาษาไทย แต่กลับไปเป็นภาษาอังกฤษ | Steam อาจเขียนทับ `buildID64.txt` หลังอัปเดตเกมหรือใช้ Verify integrity ให้ทำขั้นตอนที่ 6 ซ้ำ |
| ตัวอักษรไทยเป็นกรอบสี่เหลี่ยมหรือไม่แสดง | ตรวจว่ามี `Plugins/ThaiLocalization.dll`, `PluginData/ThaiSDF.png` และ `PluginData/ThaiSDF.json` ครบ |
| ชื่อชิ้นส่วนจากมอดอื่นยังเป็นภาษาอังกฤษ | ติดตั้ง ModuleManager ทั้งนี้มอดที่ยังไม่มีคำแปลจะแสดงภาษาอังกฤษตามเดิม |
| ตัวอักษรใหญ่หรือเล็กเกินไป | กด `Alt` + `=` หรือ `Alt` + `-` ในเกม |

หากยังไม่หาย ให้ค้นหาคำว่า `[ThaiLocalization]` ในไฟล์ `KSP.log` แล้วแนบบรรทัดที่พบมาในหน้า [Issues](https://github.com/thutil/KerbalThai/issues)

#### การอัปเดต

1. ปิดเกม
2. หากเคยปรับขนาดตัวอักษร ให้เก็บไฟล์ `ThaiLocalization/PluginData/ThaiLocalization.cfg` ไว้ก่อน
3. ลบโฟลเดอร์ `GameData/ThaiLocalization` เดิม แล้วทำขั้นตอนที่ 2, 3 และ 5 ใหม่ อย่าเก็บโฟลเดอร์เก่าไว้ใน `GameData` แม้จะเปลี่ยนชื่อแล้ว เพราะเกมจะโหลดทั้งสองชุด
4. นำ `ThaiLocalization.cfg` ที่เก็บไว้กลับไปวางใน `PluginData`

#### การถอนการติดตั้ง

ปิดเกม ลบโฟลเดอร์ `GameData/ThaiLocalization` แล้วแก้ `buildID64.txt` กลับเป็น `language = en-us` มอดนี้ไม่ได้เพิ่มชิ้นส่วนใหม่ ยานที่สร้างไว้จึงไม่ขึ้นกับมอดนี้

### ปุ่มลัดการใช้งานในเกม

| ปุ่มลัด | การทำงาน |
| :--- | :--- |
| `Alt` + `=` | ปรับเพิ่มขนาดตัวอักษรภาษาไทยขึ้น 5% |
| `Alt` + `-` | ปรับลดขนาดตัวอักษรภาษาไทยลง 5% |
| `Alt` + `O` (กดค้าง) | แสดงข้อความภาษาอังกฤษต้นฉบับของข้อความบนหน้าจอ เมื่อปล่อยปุ่มจะกลับเป็นภาษาไทย |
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

KerbalThai is a dedicated Thai localization and typography rendering modification for Kerbal Space Program. Designed to deliver an authentic and seamless space exploration experience for Thai-speaking players, the modification integrates a high-resolution Signed Distance Field (SDF) typography pipeline into the Unity TextMesh Pro fallback architecture. This implementation ensures that Thai script, including tone marks and complex vowel placements, renders crisply across various display resolutions while minimizing clipping or visual artifacts. Most long Thai text, such as contract details, wraps between words instead of in the middle of one; part descriptions do not yet.

Alongside its typography engine, KerbalThai provides a comprehensive translation catalog encompassing core user interfaces, flight instruments, parts catalogs, contract missions, tutorials, celestial bodies, and scientific experiments.

### Translation Progress

- Coverage Metric: Every string meant to be translated is now in Thai, including the Breaking Ground expansion (11,568 of 12,750 game strings).
- Other Mods: About 2,900 menu, button and message strings from other mods (such as MechJeb, SCANsat, KIS/KAS and Station Parts Expansion Redux) are translated, plus the names and descriptions of 203 mod parts. The part names need ModuleManager.
- Intentionally Kept in English: Technical terms (such as Δv, SAS, RCS, Apoapsis/Periapsis), proper names, internal identifiers, and part search tags, so that meanings stay precise and the in-game part search keeps working.
- Contract Companies: Renamed as Thai-style parodies, for example "เจ๊บรับซื้อของเก่าและอะไหล่ยาน" for Jeb's Junkyard. Each company's description gives its original name.
- Graceful Fallback: Strings that have not yet been translated into Thai automatically default to their original English text, ensuring full gameplay continuity and preserving game engine stability.

### Installation Instructions

#### Requirements

- Kerbal Space Program 1.12.x
- [ModuleManager](https://github.com/sarbian/ModuleManager/releases/latest) (optional). Only needed for the translated names and descriptions of parts from other mods. Extract its ZIP and put `ModuleManager.x.x.x.dll` directly in `GameData`. If that file is already there, you do not need to install it again.

#### Steps

1. **Close the game** and back up your `saves` folder.
2. **Download the mod** as the [latest ZIP file](https://github.com/thutil/KerbalThai/archive/refs/heads/main.zip) (or use **Code → Download ZIP** at the top of this page) and extract it.
3. **Rename the extracted folder** from `KerbalThai-main` to `ThaiLocalization`.
4. **Open the game folder.** On Steam, right-click Kerbal Space Program → **Manage → Browse local files**.
5. **Move the `ThaiLocalization` folder** into `GameData`, so that it looks like this:

   ```text
   Kerbal Space Program/
   ├── buildID64.txt
   └── GameData/
       ├── Squad/
       └── ThaiLocalization/
           ├── Localization/
           ├── Patches/
           ├── PluginData/
           └── Plugins/
   ```

   If `ThaiLocalization` contains another `KerbalThai-main` folder, move the inner files up one level.

6. **Set the game language.** Open `buildID64.txt` in the main game folder with any text editor, change the `language` line to the following, and save:

   ```text
   language = th
   ```

7. **Launch the game.** If the installation worked, the main menu shows `Start Game (เริ่มเกม)`.

> The language must be set in `buildID64.txt`. Changing `LANGUAGE` in `settings.cfg` has no effect.

#### Troubleshooting

| Symptom | Fix |
| :--- | :--- |
| The whole game is still in English | Check that `buildID64.txt` says `language = th`, then restart the game. |
| The game was in Thai but went back to English | Steam may overwrite `buildID64.txt` after an update or an integrity check. Repeat step 6. |
| Thai text shows as boxes or is missing | Check that `Plugins/ThaiLocalization.dll`, `PluginData/ThaiSDF.png` and `PluginData/ThaiSDF.json` are all present. |
| Part names from other mods are still in English | Install ModuleManager. Mods without a Thai translation stay in English. |
| The text is too large or too small | Press `Alt` + `=` or `Alt` + `-` in the game. |

If the problem remains, search `KSP.log` for `[ThaiLocalization]` and include the lines you find in a new [issue](https://github.com/thutil/KerbalThai/issues).

#### Updating

1. Close the game.
2. If you changed the font size, keep a copy of `ThaiLocalization/PluginData/ThaiLocalization.cfg`.
3. Delete the old `GameData/ThaiLocalization` folder, then repeat steps 2, 3 and 5. Do not keep the old folder in `GameData`, even under another name, because the game would load both copies.
4. Put your saved `ThaiLocalization.cfg` back into `PluginData`.

#### Uninstalling

Close the game, delete `GameData/ThaiLocalization`, and change `buildID64.txt` back to `language = en-us`. This mod adds no parts, so your crafts do not depend on it.

### In-Game Keyboard Shortcuts

| Shortcut | Description |
| :--- | :--- |
| `Alt` + `=` | Increase Thai font scale by 5% |
| `Alt` + `-` | Decrease Thai font scale by 5% |
| `Alt` + `O` (hold) | Show the original English for the text on screen; releasing the keys switches back to Thai |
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
