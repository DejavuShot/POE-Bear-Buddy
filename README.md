# 🐻 POE Bear Buddy

ตัวช่วยเช็กราคา **Ritual / Expedition** สำหรับ Path of Exile 2 บน Windows x64 — ฟรี (Public Beta)

## ดาวน์โหลด

**[⬇️ ดาวน์โหลด POE Bear Buddy v0.1.1 — Setup Wizard Beta (55.4 MB)](https://github.com/DejavuShot/POE-Bear-Buddy/releases/download/v0.1.1-beta/POE_Bear_Buddy_Public_Beta_v0.1.1_Windows_x64.zip)**

ปิดรุ่นเก่าก่อน แตก ZIP แล้วเปิด `POE Bear Buddy.exe` ไม่ต้องโหลด Source code และไม่ต้องติดตั้ง .NET เพิ่ม

**ใหม่:** Setup Wizard จะเปิดตอนเริ่มใช้งานครั้งแรก ให้เลือกลีก → เลือกคอนเทนต์ → ตั้งกรอบ → ลองสแกนทีละขั้น และข้ามหรือกลับมาเปิดใหม่ได้ที่ปุ่ม **เริ่มตั้งค่าทีละขั้น** การตั้งค่าเดิมยังอยู่

[รายละเอียด v0.1.1](https://github.com/DejavuShot/POE-Bear-Buddy/releases/tag/v0.1.1-beta) · [ย้อนกลับรุ่น v0.1.0](https://github.com/DejavuShot/POE-Bear-Buddy/releases/tag/v0.1.0-beta)

## เริ่มใช้งานครั้งแรก (3 ขั้นตอน)

### ① เตรียมโปรแกรม

- เปิดเกมแบบ **Windowed Fullscreen** (ภาษาอังกฤษ)
- เปิด **POE Bear Buddy** → เลือกลีกให้ตรงเกม → รอโหลดราคาและไอคอน
- เลือกคอนเทนต์ที่เล่น: [ตั้งกรอบ Ritual](#ตั้งกรอบ-ritual) หรือ [ตั้งกรอบ Expedition](#ตั้งกรอบ-expedition)

### ตั้งกรอบ Ritual

**แค่ครั้งแรก**

1. ใน Bear Buddy กดปุ่ม **ตั้งกรอบ Ritual** → กด OK
2. กลับเข้าเกม เปิดหน้า Ritual ที่มีคำว่า **Favours** → กด **Ctrl+F8**
3. หน้าตั้งกรอบจะเปิดขึ้นเอง ให้ลากกรอบแรกที่คำว่า Favours แล้วลากกรอบที่สองครอบช่องรางวัลทั้งหมด
4. ตั้งจำนวนคอลัมน์และแถวให้ตรงหน้าจอจริง → กด **บันทึก**

![ภาพจำลอง Ritual แสดงกรอบแรกและกรอบที่สอง](docs/ritual-setup.svg)

### ตั้งกรอบ Expedition

**แค่ครั้งแรก**

1. ใน Bear Buddy กดปุ่ม **ตั้งกรอบ Expedition** → กด OK
2. กลับเข้าเกม เปิดหน้า **Runeshape Combinations** (หน้ารายการรางวัล) → กด **Ctrl+F8**
3. หน้าตั้งกรอบจะเปิดขึ้นเอง ให้ลากกรอบแรกที่คำว่า Runeshape Combinations แล้วลากกรอบที่สองครอบรายการรางวัลทั้งหมด
4. กด **บันทึก**

![ภาพจำลอง Expedition แสดงกรอบแรกและกรอบที่สอง](docs/expedition-setup.svg)

### ③ ใช้งานได้เลย!

| ปุ่ม | ทำอะไร |
| --- | --- |
| **Ctrl+F8** | สแกนราคาบนหน้ารางวัล |
| **Ctrl+F9** | ซ่อนราคา |

ตั้งโหมด **Auto** ไว้ได้เลย ไม่ต้องตั้งกรอบใหม่ทุกครั้ง เว้นแต่ตำแหน่งหรือขนาดหน้าต่างเปลี่ยน

> EX = Exalted Orb · C = Chaos Orb · DV = Divine Orb

<details>
<summary>ทางลัดสำหรับหน้าจอ 16:9 ที่ตำแหน่งตรงกับตัวอย่าง</summary>

ใช้ปุ่ม **กรอบ 16:9 (12 × 10)** สำหรับ Ritual หรือ **กรอบ Expedition 16:9** หากสแกนไม่ได้ ให้ตั้งกรอบเองตามขั้นตอนด้านบน

</details>

## ถ้ากดแล้วไม่ขึ้นราคา

| อาการ | วิธีแก้ |
| --- | --- |
| โปรแกรมจับภาพดำ / ไม่พบเกม | ใช้ Windowed Fullscreen และให้เกมอยู่ด้านหน้าตอนกดสแกน |
| ไม่พบ Favours / Runeshape | ตั้งกรอบหัวข้อสีเขียวและกรอบรางวัลสีทองใหม่ |
| ไม่พบราคาบางชิ้น | รอราคาและไอคอนโหลดครบ; ของที่ยังไม่มีราคาตลาดหรือระบุไม่ได้จะไม่ตีราคา |
| กด Ctrl+F8 ไม่ได้ | ปิดโปรแกรมเก่าที่ใช้ปุ่มซ้ำ หรือเปลี่ยนที่ตั้งปุ่มลัด |
| ราคาถูกซ่อน | ตรวจช่อง **ซ่อนราคาต่ำกว่า EX** และโหมดสแกน |
| Windows English OCR ยังไม่พร้อม | ติดตั้ง English language pack / OCR ผ่าน Windows Settings แล้วเปิดแอปใหม่ |

## รายงานปัญหา / ส่งฟีดแบ็ก

กด **รายงานปัญหา** ในแอป จะคัดลอกผลตรวจและเปิด [แบบฟอร์มรายงานปัญหาส่วนตัว](https://bear-buddy-public-beta.jubilantcondor128.chatgpt.site/report) ตรวจข้อความก่อนวางหรือส่งด้วยตัวเอง รายงานไม่แสดงต่อสาธารณะ

## ความปลอดภัยและข้อจำกัด

- Public Beta ยังอาจมีบั๊ก และราคาตลาดอาจเปลี่ยนได้
- จับภาพเมื่อผู้ใช้กดปุ่มเอง ไม่อ่านหน่วยความจำเกม ไม่แก้ไฟล์เกม ไม่กดแทนผู้เล่น
- EXE ยังไม่ได้ลงนามดิจิทัล SmartScreen อาจเตือน ตรวจสอบค่า SHA-256 และสแกนไฟล์ด้วย Windows Security ก่อนใช้ ไม่ควรปิดระบบป้องกัน
- SHA-256 ZIP: `f4d747d5fcef75f73cab223146639182b3a8aa6b9126ad69ad11e96fdf5b3972`
- ไม่มีการรับรองโดย Grinding Gear Games

## Credits / Creator

**DejavuShot (พี่แหบ)** · [Twitch](https://www.twitch.tv/dejavushot) · [YouTube — พี่แหบยังไม่แก่](https://www.youtube.com/channel/UCItq_DR5qiueyFmfXJ6_nQQ)

This product is not affiliated with or endorsed by Grinding Gear Games in any way.
