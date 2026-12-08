# วิเคราะห์อุบัติเหตุทางถนน Great Britain ปี 2025 ด้วย Power BI

รายงาน Power BI นี้สร้างจากโจทย์สมมติ โดยสมมติให้หัวหน้าทีมวิเคราะห์ความปลอดภัยทางถนนระดับประเทศของ Great Britain เป็นผู้ใช้รายงาน และต้องเลือกว่างบรณรงค์และงบปรับปรุงถนนควรลงที่พื้นที่ไหน ผู้ใช้ถนนกลุ่มไหน ถนนแบบไหน และช่วงเวลาไหน

ใช้ข้อมูลอุบัติเหตุทางถนน STATS19 ของ Department for Transport และประชากรจาก ONS ข้อค้นพบทั้งหมดเป็นของปี 2025

![หน้าพื้นที่: 10 district ที่มี KSI ต่อประชากร 100,000 คนสูงสุด](images/share-area.png)

[เปิดรายงานบนเว็บ](https://app.powerbi.com/view?r=eyJrIjoiNGVjYjJmZDctZGE1Mi00MjkwLWFhZDItMTBjZjhjMWQ0NDAwIiwidCI6IjBkNjI1YWNlLTAwZGQtNGY0Mi1iMTM1LWUxNWI0YjljNzU0MCIsImMiOjEwfQ%3D%3D&pageName=de8784ad73f6b5294ba0) ได้โดยไม่ต้องลงชื่อเข้าใช้ ในหน้าพื้นที่ คลิกขวาแท่ง district แล้วเลือก Drill through > รายละเอียดพื้นที่ เพื่อดูรายละเอียดของพื้นที่นั้น

## ข้อค้นพบ ปี 2025

- Powys มีอัตราผู้เสียชีวิตหรือบาดเจ็บสาหัส (เรียกย่อว่า KSI) สูงที่สุดใน 348 district (เขตปกครองท้องถิ่น) ที่มีประชากรตั้งแต่ 20,000 คน คือ 134.2 คนต่อประชากร 100,000 คน (KSI 181 คน) สูงเป็น 3.03 เท่าของค่าทั้ง Great Britain ที่ 44.3 คน
- ใน 10 district ที่มี KSI ต่อประชากรสูงสุด Westminster และ Kensington and Chelsea มีสัดส่วนผู้บาดเจ็บที่เป็นนักปั่นจักรยานสูงกว่าทั้ง Great Britain 24.5 และ 24.9 จุดร้อยละ (464 และ 230 คน) จุดร้อยละคือผลต่างของเปอร์เซ็นต์ เช่น 40% กับ 15% ต่างกัน 25 จุดร้อยละ ส่วนอีก 8 district มีสัดส่วนผู้บาดเจ็บที่ใช้รถยนต์สูงกว่าทั้งประเทศ 0.7–17.4 จุดร้อยละ

![หน้าผู้ใช้ถนน: ส่วนต่างสัดส่วนผู้บาดเจ็บรายกลุ่มเทียบกับทั้ง Great Britain ใน 10 district แรก](images/share-road-users.png)

- บนถนนชนบทที่จำกัดความเร็ว 60 ไมล์ต่อชั่วโมงแบบ Single carriageway (ถนนที่รถวิ่งสวนกันโดยไม่มีเกาะกลาง) ผู้บาดเจ็บทุก 100 คน เป็น KSI 31.9 คน (จากผู้บาดเจ็บ 16,652 คน) ขณะที่ค่าทั้ง Great Britain คือ 23.4 คน ส่วนถนนในเมืองที่จำกัดความเร็ว 30 ไมล์ต่อชั่วโมงแบบเดียวกันมีผู้บาดเจ็บมากที่สุด 39,855 คน

![หน้าแบบถนน: แบบถนนเรียงตาม KSI ต่อผู้บาดเจ็บ 100 คน](images/share-road-type.png)

- ผู้บาดเจ็บทุก 100 คน ช่วง 00:00–06:59 เป็น KSI 28.3 คน เทียบกับ 20.4 คนในช่วง 07:00–09:59 และบนถนนมืดที่ไม่มีไฟส่องสว่างเป็น KSI 31.3 คน เทียบกับ 22.5 คนตอนกลางวัน

![หน้าช่วงเวลาและแสง: KSI ต่อผู้บาดเจ็บ 100 คนตามช่วงเวลาและสภาพแสง](images/share-time-light.png)

## ข้อควรระวัง

- ข้อมูลไม่มีปริมาณจราจรหรือระยะทางที่เดินทาง ตัวเลขจึงบอกไม่ได้ว่าพื้นที่ ถนน หรือช่วงเวลาไหนเสี่ยงกว่าเมื่อคิดต่อการเดินทาง และบอกไม่ได้ว่าอะไรเป็นสาเหตุ
- อัตราต่อประชากรนับผู้บาดเจ็บตามพื้นที่ที่เกิดเหตุ แต่หารด้วยจำนวนคนที่อาศัยในพื้นที่ พื้นที่ที่มีคนเข้ามาทำงานหรือเที่ยวมาก เช่น Westminster จึงอาจได้อัตราสูง
- ใช้ข้อมูลปี 2025 ปีเดียว ผลอาจเป็นความผันผวนของปีนั้น

ข้อจำกัดทั้ง 13 ข้อดูที่ [docs/kpi-definitions.md](docs/kpi-definitions.md)

## แหล่งข้อมูล

| ชุดข้อมูล | หน่วยงาน | ช่วงที่ใช้ |
| --- | --- | --- |
| [Road safety open data (STATS19)](https://www.gov.uk/government/statistical-data-sets/road-safety-open-data) | Department for Transport | ปี 2024–2025 |
| [Population estimates for the UK](https://www.ons.gov.uk/peoplepopulationandcommunity/populationandmigration/populationestimates/datasets/populationestimatesforukenglandandwalesscotlandandnorthernireland) | Office for National Statistics | Mid-2024 และ Mid-2025 |

ดาวน์โหลดเมื่อ 20/11/2026

**ขอบเขตของข้อมูล:** ครอบคลุมเฉพาะ Great Britain (ไม่รวมไอร์แลนด์เหนือ) และนับเฉพาะอุบัติเหตุบนถนนที่มีผู้บาดเจ็บและแจ้งตำรวจ

ที่มารายไฟล์ ลิงก์ดาวน์โหลด และขนาดไฟล์ ดูที่ [data/raw/README.md](data/raw/README.md)

Contains public sector information licensed under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/).

## วิธีทำ

1. รวมไฟล์ดิบ: Power Query อ่านไฟล์ STATS19 ปี 2024–2025 จาก `data/raw` ผ่าน parameter `RootFolder` แล้วรวม 2 ปีเป็นอุบัติเหตุ 202,452 ครั้ง และผู้บาดเจ็บ 256,155 คน
2. ทำความสะอาดใน query `stg_`: แปลงวันที่ด้วย locale English (United Kingdom) เปลี่ยนค่า -1 ในคอลัมน์รหัสเป็น "ไม่ทราบ" เพิ่มช่วงเวลา 5 ช่วง และสร้าง lookup 5 ตัวจาก data guide ด้วยฟังก์ชันเดียว
3. สร้างตารางพื้นที่และประชากรจากไฟล์ ONS และจับคู่รหัสพื้นที่ใหม่ของ Barnsley และ Sheffield กลับไปที่รหัสเดิมด้วย `data/reference/la-code-map.csv`
4. โหลดตาราง fact 3 ตาราง `dim_area` lookup 5 ตัว และ `dim_date` เข้า model เชื่อมด้วยความสัมพันธ์แบบ 1-to-many ทิศเดียว 9 เส้น และ export ตารางที่ clean แล้ว 9 ตารางเป็น CSV ไว้ใน `data/processed`
5. เขียน measure DAX เช่น KSI ที่รวมค่าปรับแก้ความรุนแรงของ DfT (ปี 2025 ได้ 29,918.4 ตรงกับตัวเลขทางการ 29,918) และ KSI ต่อประชากร 100,000 คน แล้วทดสอบทั้งแบบไม่กรองและกรองปี กลุ่มผู้ใช้ถนน และ district
6. สร้างรายงาน 4 หน้า (พื้นที่ ผู้ใช้ถนน แบบถนน ช่วงเวลาและแสง) และหน้า drill-through รายละเอียดพื้นที่

![ความสัมพันธ์ของตารางใน model](images/model-relationships.png)

## แผนที่โฟลเดอร์

```text
uk-road-safety-pbi/
├── README.md                ← สรุปงาน แหล่งข้อมูล และวิธีเปิดไฟล์
├── .gitignore               ← ไฟล์ที่ Git ไม่ต้องเก็บ
├── .gitattributes           ← ให้ Git จัดการ line ending
├── data/
│   ├── raw/                 ← ไฟล์ต้นฉบับ ห้ามแก้ไข
│   │   ├── README.md        ← ที่มาของทุกไฟล์: หน่วยงาน ลิงก์ วันที่โหลด ขนาด
│   │   ├── checksums.sha256 ← ค่า SHA-256 ของทุกไฟล์ ใช้ตรวจว่าไฟล์ไม่ถูกแก้
│   │   ├── stats19/         ← collision / vehicle / casualty 2024, 2025 + data guide
│   │   └── ons/             ← mye25tablesuk.xlsx
│   ├── reference/           ← ตารางที่สร้างเอง เช่น la-code-map.csv
│   │   └── README.md        ← แต่ละไฟล์สร้างจากหลักฐานอะไร เมื่อไร
│   └── processed/           ← ตารางที่ clean แล้ว export เป็น CSV
├── powerbi/                 ← Power BI Project (.pbip)
├── docs/
│   ├── kpi-definitions.md   ← โจทย์ นิยาม KPI business rule และข้อจำกัด
│   ├── data-dictionary.md
│   ├── data-quality-log.md
│   ├── dax-measures.md
│   └── work-log.md          ← บันทึกการทำงานทีละงาน
└── images/                  ← ภาพหน้าจอที่ใช้ใน README
```

## กฎตั้งชื่อ

- **ชื่อไฟล์:** ภาษาอังกฤษตัวเล็ก คั่นคำด้วยขีดกลาง ไม่เว้นวรรค เช่น `road-user-group.csv`
- **ชื่อ query:** ขึ้นต้นตามหน้าที่ของ query
  - `stg_` ตารางสำหรับทำความสะอาดและเตรียมข้อมูลก่อนส่งต่อให้ตารางอื่น โดยไม่โหลดเข้า Model เช่น `stg_collision`
  - `dim_` ตารางเก็บรายละเอียดที่ใช้แบ่งกลุ่มและกรองข้อมูล เช่น `dim_area`
  - `fact_` ตารางข้อมูลเหตุการณ์ที่นำมาวิเคราะห์ เช่น `fact_casualty`
  - `lk_` ตารางที่ใช้บอกว่ารหัสแต่ละตัวหมายถึงอะไร เช่น `lk_casualty_type`
- **ชื่อ measure:** ภาษาอังกฤษที่อ่านแล้วเข้าใจว่าคำนวณอะไร เว้นวรรคได้ เช่น `KSI per 100k`
- **ข้อความ commit:** ภาษาไทย สั้น กระชับ บอกว่าเปลี่ยนอะไร เช่น `เพิ่มไฟล์ดิบ STATS19 และ ONS`

## วิธีเปิดไฟล์และ refresh

1. ติดตั้ง Power BI Desktop รุ่นล่าสุด (ใช้บน Windows)
2. ดาวน์โหลด repo นี้ (ปุ่ม Code > Download ZIP แล้วแตกไฟล์) หรือ clone ด้วย Git
3. เปิด `powerbi/uk-road-safety.pbip`
4. ไปที่ Home > Transform data เพื่อเปิด Power Query Editor แล้วไปที่ Home > Manage Parameters เลือก `RootFolder` ใส่ที่อยู่โฟลเดอร์ `data` ในเครื่องของคุณ โดยลงท้ายด้วย `\` เช่น `C:\work\uk-road-safety-pbi\data\` เพราะ query ต่อชื่อโฟลเดอร์ย่อยท้ายค่านี้ เช่น `RootFolder & "raw\stats19"` แล้วกด OK
5. กด Close & Apply แล้วกด Refresh
6. ตรวจว่าโหลดครบ: ใน Table view ตาราง `fact_collision` มี 202,452 แถว และ `fact_casualty` มี 256,155 แถว

กราฟจะยังว่างจนกว่าจะ Refresh เพราะ `.gitignore` ไม่เก็บไฟล์ `cache.abf` ที่มีข้อมูลซึ่งโหลดไว้แล้ว

หน้ารายละเอียดพื้นที่เปิดได้โดยคลิกขวาแท่ง district ในกราฟ 10 district บนหน้าพื้นที่ > Drill through > รายละเอียดพื้นที่

## เอกสาร

- [docs/kpi-definitions.md](docs/kpi-definitions.md) โจทย์ คำถาม 4 ข้อ นิยาม KPI business rule ข้อจำกัด และการจัดกลุ่มผู้ใช้ถนน
- [docs/data-dictionary.md](docs/data-dictionary.md) คอลัมน์ของทุกตาราง ชนิดข้อมูล ความหมาย และที่มา
- [docs/data-quality-log.md](docs/data-quality-log.md) ปัญหาในข้อมูลที่พบ ผลกระทบ วิธีแก้ และสถานะ
- [docs/dax-measures.md](docs/dax-measures.md) สูตรและความหมายของ measure พร้อมตารางทดสอบ
- [docs/work-log.md](docs/work-log.md) บันทึกการทำงานทีละงาน: ทำอะไร ทำไม ผลลัพธ์ และปัญหาที่เจอ
- [data/raw/README.md](data/raw/README.md) และ [data/reference/README.md](data/reference/README.md) ที่มาของไฟล์ข้อมูลแต่ละไฟล์

## ติดต่อ

- GitHub: [Kanchanasongklod](https://github.com/Kanchanasongklod)
