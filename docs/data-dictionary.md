# Data dictionary

| ตาราง | คอลัมน์ | ชนิดข้อมูล | ความหมาย | ที่มา | ตัวอย่าง |
| --- | --- | --- | --- | --- | --- |
| fact_collision | collision_index | Text | รหัสอุบัติเหตุ 1 ค่าต่อ 1 ครั้ง ใช้เชื่อมกับ fact_casualty | collision CSV | 202417S112324 |
| fact_collision | collision_year | Whole number | ปีที่เกิดอุบัติเหตุ | collision CSV | 2024 |
| fact_collision | date | Date | วันที่เกิดอุบัติเหตุ แปลงจากข้อความ dd/mm/yyyy ด้วย locale English (United Kingdom) | collision CSV | 2024-10-28 |
| fact_collision | time | Time | เวลาที่เกิดอุบัติเหตุ | collision CSV | 15:30 |
| fact_collision | local_authority_ons_district | Text | รหัส ONS ของเขตที่เกิดอุบัติเหตุตามไฟล์ต้นทาง ปี 2025 มีรหัสใหม่ของ Barnsley และ Sheffield | collision CSV | E06000004 |
| fact_collision | road_type | Text | รหัสประเภทถนน ชื่ออยู่ใน lk_road_type | collision CSV | 6 |
| fact_collision | speed_limit | Text | ความเร็วจำกัดของถนน (ไมล์ต่อชั่วโมง) ค่า -1 เปลี่ยนเป็น "ไม่ทราบ" | collision CSV | 30 |
| fact_collision | light_conditions | Text | รหัสสภาพแสง ชื่ออยู่ใน lk_light_conditions | collision CSV | 1 |
| fact_collision | urban_or_rural_area | Text | รหัสเขตเมืองหรือชนบท ชื่ออยู่ใน lk_urban_or_rural_area | collision CSV | 1 |
| fact_collision | hour | Whole number | ชั่วโมงของเวลาเกิดเหตุ (0–23) | สร้างจาก time | 15 |
| fact_collision | time_band | Text | ช่วงเวลา 5 ช่วงตามกฎใน docs/kpi-definitions.md | สร้างจาก hour | 10-15 |
| fact_collision | area_code | Text | รหัสพื้นที่สำหรับเชื่อมกับ dim_area และ fact_population รหัสใหม่ของ Barnsley และ Sheffield เปลี่ยนกลับเป็นรหัสเดิม | สร้างจาก local_authority_ons_district และ data/reference/la-code-map.csv | E06000004 |
| fact_casualty | collision_index | Text | รหัสอุบัติเหตุที่ผู้บาดเจ็บคนนี้เกี่ยวข้อง | casualty CSV | 2024622400448 |
| fact_casualty | collision_year | Whole number | ปีที่เกิดอุบัติเหตุ | casualty CSV | 2024 |
| fact_casualty | casualty_severity | Text | รหัสระดับความรุนแรง ชื่ออยู่ใน lk_casualty_severity | casualty CSV | 3 |
| fact_casualty | casualty_type | Text | รหัสประเภทผู้บาดเจ็บ ชื่อและกลุ่มผู้ใช้ถนนอยู่ใน lk_casualty_type | casualty CSV | 9 |
| fact_casualty | casualty_adjusted_severity_serious | Decimal number | ความน่าจะเป็นที่ผู้บาดเจ็บคนนี้จะเป็น "สาหัส" ตามการปรับแก้ของ DfT (ผู้เสียชีวิต = 0) คู่มือข้อมูลเขียนชื่อคอลัมน์นี้ว่า casualty_adjusted_serious | casualty CSV คอลัมน์ชื่อเดียวกัน | 0.05441 |
| fact_casualty | casualty_injury_based | Text | 1 = ตำรวจบันทึกความรุนแรงของผู้บาดเจ็บคนนี้ด้วยระบบตามการบาดเจ็บ (IBRS) 0 = ไม่ได้บันทึกด้วย IBRS ปี 2025 มีแค่ค่า 0 กับ 1 | casualty CSV | 1 |
| fact_population | Code | Text | รหัสพื้นที่ ONS | mye25tablesuk.xlsx ตาราง Table7 | S12000030 |
| fact_population | year | Whole number | ปีของประมาณการประชากรกลางปี | ชื่อคอลัมน์ Mid-2024 และ Mid-2025 ใน Table7 | 2024 |
| fact_population | population | Whole number | ประชากรประมาณการกลางปีของพื้นที่ | Table7 | 94620 |
| dim_area | Code | Text | รหัสพื้นที่ 350 เขตจาก ONS และ EHEATHROW | Table7 (Geography 5 ระดับ) และเพิ่มแถว EHEATHROW เอง | E06000047 |
| dim_area | Name | Text | ชื่อพื้นที่ | Table7 | County Durham |
| dim_date | Date | Date | วันที่ 1 แถวต่อ 1 วัน ตั้งแต่ 2024-01-01 ถึง 2025-12-31 ใช้เป็นตารางวันที่ของ model | สร้างด้วย DAX CALENDAR | 2024-01-01 |
| dim_date | Year | Whole number | ปี | สร้างจาก Date ด้วย YEAR | 2024 |
| dim_date | Month No | Whole number | เลขเดือน 1–12 ใช้เรียง Month Name | สร้างจาก Date ด้วย MONTH | 1 |
| dim_date | Month Name | Text | ชื่อเดือนภาษาอังกฤษ เรียงตาม Month No | สร้างจาก Date ด้วย FORMAT | January |
| dim_date | Day of Week No | Whole number | เลขวันในสัปดาห์ จันทร์ = 1 ถึงอาทิตย์ = 7 ใช้เรียง Day of Week | สร้างจาก Date ด้วย WEEKDAY | 1 |
| dim_date | Day of Week | Text | ชื่อวันภาษาอังกฤษ เรียงตาม Day of Week No | สร้างจาก Date ด้วย FORMAT | Monday |
| lk_casualty_type | code | Text | รหัสประเภทผู้บาดเจ็บ | data guide ชีต 2024_code_list และเพิ่มรหัส 33 เอง | 33 |
| lk_casualty_type | label | Text | ชื่อประเภทผู้บาดเจ็บ รหัส -1 แสดงเป็น "ไม่ทราบ" | data guide ชีต 2024_code_list | Personal powered transporter |
| lk_casualty_type | road_user_group | Text | กลุ่มผู้ใช้ถนน 9 กลุ่ม | data/reference/road-user-group.csv | ยานพาหนะไฟฟ้าส่วนบุคคล |
| lk_casualty_severity | code | Text | รหัสระดับความรุนแรง | data guide ชีต 2024_code_list | 1 |
| lk_casualty_severity | label | Text | ชื่อระดับความรุนแรง | data guide ชีต 2024_code_list | Fatal |
| lk_light_conditions | code | Text | รหัสสภาพแสง | data guide ชีต 2024_code_list | 4 |
| lk_light_conditions | label | Text | ชื่อสภาพแสง รหัส -1 แสดงเป็น "ไม่ทราบ" | data guide ชีต 2024_code_list | Darkness - lights lit |
| lk_road_type | code | Text | รหัสประเภทถนน | data guide ชีต 2024_code_list | 6 |
| lk_road_type | label | Text | ชื่อประเภทถนน รหัส -1 แสดงเป็น "ไม่ทราบ" | data guide ชีต 2024_code_list | Single carriageway |
| lk_urban_or_rural_area | code | Text | รหัสเขตเมืองหรือชนบท | data guide ชีต 2024_code_list | 1 |
| lk_urban_or_rural_area | label | Text | ชื่อเขตเมืองหรือชนบท รหัส -1 แสดงเป็น "ไม่ทราบ" | data guide ชีต 2024_code_list | Urban |

ในไฟล์ `data/processed/fact_collision.csv` คอลัมน์ date เขียนเป็น `2024-10-28 00:00:00.000` และ time มีวันที่ 1899-12-30 นำหน้า เช่น `1899-12-30 15:30:00.000` ให้อ่านเฉพาะส่วนวันที่และส่วนเวลา
