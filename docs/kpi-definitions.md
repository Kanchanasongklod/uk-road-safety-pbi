## โจทย์
หัวหน้าทีมวิเคราะห์ความปลอดภัยทางถนนระดับประเทศต้องเลือกว่างบรณรงค์และงบปรับปรุงถนนปีหน้าควรลงที่พื้นที่ไหน ผู้ใช้ถนนกลุ่มไหน ถนนแบบไหน และช่วงเวลาไหน แต่ยังไม่รู้ว่า
- district ไหนมีอัตราผู้เสียชีวิตและบาดเจ็บสาหัสต่อประชากร 100,000 คนสูงที่สุด
- ใน district เหล่านั้น ผู้ใช้ถนนกลุ่มไหนมีสัดส่วนผู้บาดเจ็บสูงกว่าภาพรวมทั้งประเทศ
- ถนนแบบไหน (ประเภทถนน × ความเร็วจำกัด × เมือง/ชนบท) ที่อุบัติเหตุรุนแรงที่สุด
- ช่วงเวลาไหนและสภาพแสงแบบไหน (กลางวัน หรือกลางคืนที่ไม่มีไฟถนน) ที่อุบัติเหตุรุนแรงที่สุด

## คำถาม
| # | คำถาม | คอลัมน์ที่ใช้ตอบ | ความครบ (จากผลสรุปไฟล์ดิบ) |
| --- | --- | --- | --- |
| 1 | ในปี 2025 district ไหนมี KSI (ผู้เสียชีวิตและบาดเจ็บสาหัส) ต่อประชากร 100,000 คนสูงที่สุด และสูงกว่าค่าทั้งประเทศกี่เท่า | collision `local_authority_ons_district`, casualty `casualty_severity`, `casualty_adjusted_severity_serious` และประชากร Mid-2025 จากไฟล์ ONS | -1 เป็น 0 แถวทุกคอลัมน์ แต่ `local_authority_ons_district` มี `EHEATHROW` 30 แถวที่ไม่มีประชากร และรหัสใหม่ของ Barnsley กับ Sheffield 1,202 แถวที่ไฟล์ประชากรไม่มี (จดไว้ใน `data-quality-log.md`) |
| 2 | ใน 10 district แรกจากข้อ 1 ผู้ใช้ถนนกลุ่มไหนมีสัดส่วนผู้บาดเจ็บสูงกว่าสัดส่วนของกลุ่มเดียวกันทั้งประเทศในปี 2025 | casualty `casualty_type`, collision `local_authority_ons_district` | `casualty_type` เป็น -1 2 แถว (0.002%) และรหัส 33 ที่ไม่มีในรายการรหัสของ data guide 1,227 แถว (จดไว้ใน `data-quality-log.md`) |
| 3 | ในปี 2025 ถนนแบบไหน (ประเภทถนน × ความเร็วจำกัด × เมือง/ชนบท) มี KSI ต่อผู้บาดเจ็บ 100 คนสูงที่สุด | collision `road_type`, `speed_limit`, `urban_or_rural_area`, casualty `casualty_severity`, `casualty_adjusted_severity_serious` | -1 เป็น 0 แถวทุกคอลัมน์ในปี 2025 (`speed_limit` ปี 2024 มี 3 แถว) |
| 4 | ในปี 2025 ช่วงเวลาไหนและสภาพแสงแบบไหน (กลางวัน หรือกลางคืนที่ไม่มีไฟถนน) มี KSI ต่อผู้บาดเจ็บ 100 คนสูงที่สุด | collision `time`, `light_conditions`, casualty `casualty_severity`, `casualty_adjusted_severity_serious` | `light_conditions` เป็น -1 16 แถว (0.016%) คอลัมน์อื่นเป็น -1 0 แถว |

ทุกข้อเชื่อมไฟล์ casualty กับ collision ด้วย `collision_index`

## KPI
| ชื่อ KPI | หน่วย | สูตร (ตัวตั้ง ÷ ตัวหาร) | ตารางและคอลัมน์ที่ใช้ |
| --- | --- | --- | --- |
| ผู้บาดเจ็บทุกระดับ | คน | นับแถวของ casualty (1 แถวคือผู้บาดเจ็บ 1 คน) | casualty ทุกแถว |
| ผู้เสียชีวิต | คน | นับผู้บาดเจ็บที่ `casualty_severity` = 1 | casualty `casualty_severity` |
| KSI (ปรับแก้) | คน | ผู้เสียชีวิต + ผลรวมค่าปรับแก้ของผู้บาดเจ็บสาหัส | casualty `casualty_severity`, `casualty_adjusted_severity_serious` |
| KSI ต่อประชากร 100,000 คน | คนต่อประชากร 100,000 คน | KSI ÷ ประชากร Mid-2025 ของพื้นที่เดียวกัน × 100,000 คิดทั้งราย district และทั้ง Great Britain | KSI จาก casualty เชื่อมกับ collision `local_authority_ons_district` ด้วย `collision_index` และประชากรจาก ONS `Table7` คอลัมน์ `Code`, `Mid-2025` |
| อัตราเทียบทั้งประเทศ | เท่า | KSI ต่อประชากร 100,000 คนของ district ÷ KSI ต่อประชากร 100,000 คนของ Great Britain | KPI ในแถวก่อนหน้า |
| สัดส่วนผู้บาดเจ็บของกลุ่มผู้ใช้ถนน | % | ผู้บาดเจ็บของกลุ่ม ÷ ผู้บาดเจ็บทุกกลุ่มในพื้นที่เดียวกัน × 100 คิดทั้งราย district และทั้ง Great Britain | casualty `casualty_type` (รวมรหัสเป็นกลุ่มผู้ใช้ถนน) เชื่อมกับ collision `local_authority_ons_district` ด้วย `collision_index` |
| ส่วนต่างสัดส่วนเทียบทั้งประเทศ | จุดร้อยละ | สัดส่วนของกลุ่มใน district − สัดส่วนของกลุ่มเดียวกันใน Great Britain | KPI ในแถวก่อนหน้า |
| KSI ต่อผู้บาดเจ็บ 100 คน | คนต่อผู้บาดเจ็บ 100 คน | KSI ÷ ผู้บาดเจ็บทุกระดับ × 100 แยกตามแบบถนน (คำถามข้อ 3) หรือช่วงเวลาและสภาพแสง (คำถามข้อ 4) | casualty `casualty_severity`, `casualty_adjusted_severity_serious` เชื่อมกับ collision `road_type`, `speed_limit`, `urban_or_rural_area`, `time`, `light_conditions` ด้วย `collision_index` |

ทุก KPI ใช้ข้อมูลปี 2025 และ "ทั้งประเทศ" หมายถึง Great Britain เพราะ STATS19 ไม่รวมไอร์แลนด์เหนือ
