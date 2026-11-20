## กฎตั้งชื่อ

- **ชื่อไฟล์:** ภาษาอังกฤษตัวเล็ก คั่นคำด้วยขีดกลาง ไม่เว้นวรรค เช่น `road-user-group.csv`
- **ชื่อ query:** ขึ้นต้นตามหน้าที่ของ query
  - `stg_` ตารางสำหรับทำความสะอาดและเตรียมข้อมูลก่อนส่งต่อให้ตารางอื่น โดยไม่โหลดเข้า Model เช่น `stg_collision`
  - `dim_` ตารางเก็บรายละเอียดที่ใช้แบ่งกลุ่มและกรองข้อมูล เช่น `dim_area`
  - `fact_` ตารางข้อมูลเหตุการณ์ที่นำมาวิเคราะห์ เช่น `fact_casualty`
  - `lk_` ตารางที่ใช้บอกว่ารหัสแต่ละตัวหมายถึงอะไร เช่น `lk_casualty_type`
- **ชื่อ measure:** ภาษาอังกฤษที่อ่านแล้วเข้าใจว่าคำนวณอะไร เว้นวรรคได้ เช่น `KSI per 100k`
- **ข้อความ commit:** ภาษาไทย สั้น กระชับ บอกว่าเปลี่ยนอะไร เช่น `เพิ่มข้อมูลอุบัติเหตุปี 2025`

## แหล่งข้อมูล

| ชุดข้อมูล | หน่วยงาน | ช่วงที่ใช้ |
| --- | --- | --- |
| [Road safety open data (STATS19)](https://www.gov.uk/government/statistical-data-sets/road-safety-open-data) | Department for Transport | ปี 2024–2025 |
| [Population estimates for the UK](https://www.ons.gov.uk/peoplepopulationandcommunity/populationandmigration/populationestimates/datasets/populationestimatesforukenglandandwalesscotlandandnorthernireland) | Office for National Statistics | Mid-2024 และ Mid-2025 |

ดาวน์โหลดเมื่อ 20/11/2026

**ขอบเขตของข้อมูล:** ครอบคลุมเฉพาะ Great Britain (ไม่รวมไอร์แลนด์เหนือ) และนับเฉพาะอุบัติเหตุบนถนนที่มีผู้บาดเจ็บและแจ้งตำรวจ

ที่มารายไฟล์ ลิงก์ดาวน์โหลด และขนาดไฟล์ ดูที่ [data/raw/README.md](data/raw/README.md)

Contains public sector information licensed under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/).
