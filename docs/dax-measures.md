## รายการ measure

| Measure | สูตร | รูปแบบ | หน่วย | ความหมาย |
| --- | --- | --- | --- | --- |
| Collisions | `COUNTROWS ( fact_collision )` | จำนวนเต็ม คั่นหลักพัน | ครั้ง | จำนวนอุบัติเหตุ นับแถวใน fact_collision |
| Casualties | `COUNTROWS ( fact_casualty )` | จำนวนเต็ม คั่นหลักพัน | คน | จำนวนผู้บาดเจ็บทุกระดับ นับแถวใน fact_casualty |
| Killed | `CALCULATE ( COUNTROWS ( fact_casualty ), fact_casualty[casualty_severity] = "1" )` | จำนวนเต็ม คั่นหลักพัน | คน | จำนวนผู้เสียชีวิต นับแถวใน fact_casualty ที่ casualty_severity = 1 |
| KSI | `[Killed] + SUM ( fact_casualty[casualty_adjusted_severity_serious] )` | ทศนิยม 1 ตำแหน่ง คั่นหลักพัน | คน | ผู้เสียชีวิตหรือบาดเจ็บสาหัส แบบปรับแก้ เท่ากับ Killed บวกผลรวม casualty_adjusted_severity_serious |
| KSI (unadjusted) | `CALCULATE ( COUNTROWS ( fact_casualty ), fact_casualty[casualty_severity] IN { "1", "2" } )` | จำนวนเต็ม คั่นหลักพัน | คน | ผู้เสียชีวิตหรือบาดเจ็บสาหัส ตามที่ตำรวจบันทึก ไม่ปรับแก้ นับแถวที่ casualty_severity = 1 หรือ 2 |
| KSI per 100 Casualties | `DIVIDE ( [KSI], [Casualties] ) * 100` | ทศนิยม 1 ตำแหน่ง | คนต่อผู้บาดเจ็บ 100 คน | KSI ต่อผู้บาดเจ็บ 100 คน เท่ากับ KSI ÷ Casualties × 100 |
| Killed per 100 Casualties | `DIVIDE ( [Killed] + 0, [Casualties] ) * 100` | ทศนิยม 2 ตำแหน่ง | คนต่อผู้บาดเจ็บ 100 คน | ผู้เสียชีวิตต่อผู้บาดเจ็บ 100 คน เท่ากับ Killed ÷ Casualties × 100 บวก 0 ให้ตัวตั้ง เพื่อให้กลุ่มที่มีผู้บาดเจ็บ แต่ไม่มีผู้เสียชีวิต แสดง 0.00 แทนค่าว่าง เช่น ถนนชนบท 30 mph แบบ One way street ปี 2025 |
| % of Casualties | `DIVIDE ( [Casualties], CALCULATE ( [Casualties], REMOVEFILTERS ( lk_casualty_type ) ) )` | Percentage ทศนิยม 1 ตำแหน่ง | % | สัดส่วนผู้บาดเจ็บของกลุ่มผู้ใช้ถนน เท่ากับ Casualties ของกลุ่ม ÷ Casualties ทุกกลุ่มในปีและพื้นที่เดียวกัน ใช้คู่กับ road_user_group ใน lk_casualty_type |
| % of Casualties GB | `CALCULATE ( [% of Casualties], REMOVEFILTERS ( dim_area ) )` | Percentage ทศนิยม 1 ตำแหน่ง | % | % of Casualties ของทั้ง Great Britain ไม่ขึ้นกับตัวกรองพื้นที่ |
| % of Casualties Diff vs GB (pp) | `( [% of Casualties] - [% of Casualties GB] ) * 100` | ทศนิยม 1 ตำแหน่ง | จุดร้อยละ | % of Casualties ของพื้นที่ ลบค่าของ Great Britain |
| % Injury-based | `DIVIDE ( CALCULATE ( [Casualties], fact_casualty[casualty_injury_based] = "1" ) + 0, [Casualties] )` | Percentage ทศนิยม 1 ตำแหน่ง | % | สัดส่วนผู้บาดเจ็บที่ตำรวจบันทึกความรุนแรงด้วยระบบตามการบาดเจ็บ (IBRS) เท่ากับ Casualties ที่ casualty_injury_based = 1 ÷ Casualties ไม่ใช้กับตารางที่แยกตาม casualty_injury_based เพราะ CALCULATE แทนตัวกรองของคอลัมน์นั้น บวก 0 ให้ตัวตั้ง เพื่อให้พื้นที่ที่มีผู้บาดเจ็บ แต่ไม่มีรายใดบันทึกด้วย IBRS แสดง 0% แทนค่าว่าง เช่น East Lindsey ซึ่ง tooltip ไม่แสดงแถวของ measure ที่เป็นค่าว่าง |
| Population | `CALCULATE ( SUM ( fact_population[population] ), TREATAS ( VALUES ( dim_date[Year] ), fact_population[year] ) )` | จำนวนเต็ม คั่นหลักพัน | คน | ประชากรกลางปีของพื้นที่และปีที่กรอง ส่งปีจาก dim_date ด้วย TREATAS |
| KSI per 100k | `DIVIDE ( [KSI], [Population] ) * 100000` | ทศนิยม 1 ตำแหน่ง | คนต่อประชากร 100,000 คน | KSI ÷ Population × 100,000 ว่างเมื่อพื้นที่ไม่มีประชากร เช่น EHEATHROW |
| KSI per 100k GB | `CALCULATE ( [KSI per 100k], REMOVEFILTERS ( dim_area ) )` | ทศนิยม 1 ตำแหน่ง | คนต่อประชากร 100,000 คน | KSI per 100k ของทั้ง Great Britain ไม่ขึ้นกับตัวกรองพื้นที่ ใช้กับคอลัมน์ของ dim_area |
| KSI per 100k Ratio to GB | `DIVIDE ( [KSI per 100k], [KSI per 100k GB] )` | ทศนิยม 2 ตำแหน่ง | เท่า | KSI per 100k ของพื้นที่ ÷ ค่าของ Great Britain |
| Area Rank | `IF ( HASONEVALUE ( dim_area[Code] ) && [Population] >= 20000, RANKX ( FILTER ( ALL ( dim_area ), [Population] >= 20000 ), [KSI per 100k] ) )` | จำนวนเต็ม | อันดับ | อันดับ district ตาม KSI per 100k (มากสุด = 1) เฉพาะพื้นที่ที่มีประชากรตั้งแต่ 20,000 คน |

## ตารางทดสอบ

ทดสอบบนหน้า `test` ของรายงาน ทั้งแบบไม่กรอง และกรองปี กลุ่มผู้ใช้ถนน และพื้นที่ หน้า `test` และ `analysis 3` ที่อ้างในไฟล์นี้ใช้ระหว่างทำงาน และลบออกก่อนเผยแพร่รายงาน

| กรณี | ค่าที่คาด | ค่าที่ได้ |
| --- | --- | --- |
| Collisions ปี 2025 | 101,525 | 101,525 |
| Casualties ปี 2025 / 2024 | 127,883 / 128,272 | 127,883 / 128,272 |
| Killed ปี 2025 / 2024 | 1,538 / 1,602 | 1,538 / 1,602 |
| KSI ปี 2025 / 2024 | 29,918.4 / 28,875.9 | 29,918.4 / 28,875.9 |
| KSI (unadjusted) ปี 2025 | 29,296 | 29,296 |
| KSI per 100 Casualties ปี 2025 | 23.4 | 23.4 |
| Killed per 100 Casualties ปี 2025 | 1.20 | 1.20 |
| Killed per 100 Casualties ปี 2025 ถนนชนบท 30 mph แบบ One way street (หน้า แบบถนน) | 0.00 (ผู้บาดเจ็บ 54 คน ไม่มีผู้เสียชีวิต) | 0.00 |
| Casualties ปี 2025 กรอง road_user_group = จักรยาน | 16,042 | 16,042 |
| KSI ปี 2025 กรอง road_user_group = จักรยาน | 4,390.3 | 4,390.3 |
| % of Casualties ปี 2025 กรอง จักรยาน | 16,042 ÷ 127,883 = 12.5% | 12.5% |
| % of Casualties GB ปี 2025 กรอง จักรยาน ไม่กรองพื้นที่ | เท่ากับแถวก่อนหน้า | 12.5% |
| % of Casualties Diff vs GB (pp) ปี 2025 ไม่กรองพื้นที่ | 0.0 ทุกกลุ่ม | 0.0 ทุกกลุ่ม |
| % Injury-based ปี 2025 ไม่กรองพื้นที่ (หน้า analysis 3) | 110,489 ÷ 127,883 = 86.4% | 86.4% |
| % Injury-based ปี 2025 กรอง East Lindsey | 0.0% (ไม่มีผู้บาดเจ็บที่เป็น 1) | 0.0% |
| KSI ปี 2025 กรอง Wiltshire | 380.1 | 380.1 |
| Population ปี 2025 ไม่กรองพื้นที่ | 67,555,493 | 67,555,493 |
| KSI per 100k ปี 2025 ไม่กรองพื้นที่ | 44.3 | 44.3 |
| KSI per 100k GB ปี 2025 กรอง Powys | 44.3 | 44.3 |
| KSI per 100k Ratio to GB ปี 2025 กรอง Powys | 134.2 ÷ 44.3 = 3.03 | 3.03 |
| KSI per 100k และ Area Rank ปี 2025 กรอง City of London | 435.0 และ Area Rank ว่าง | 435.0 / ว่าง |
| Area Rank ปี 2025 อันดับ 1 | Powys (KSI per 100k 134.2) | Powys (134.2) |
| ปี 2025 กรอง London Airport (Heathrow) | KSI 4.0 ส่วน KSI per 100k, Area Rank และ Ratio to GB ว่าง | KSI 4.0 ส่วน KSI per 100k, Area Rank และ Ratio to GB ว่าง |
| จำนวนพื้นที่ที่ได้อันดับ ปี 2025 | 348 | 348 |

ที่มาของค่าที่คาด: Killed, KSI และ Casualties ปี 2024–2025 ตรงกับรายงานทางการ [RRCGB 2025: Injury severity](https://www.gov.uk/government/statistics/reported-road-casualties-great-britain-final-results-2025/rrcgb-2025-injury-severity) (รายงานทางการปัด KSI เป็นจำนวนเต็ม) Casualties ของกลุ่มจักรยานนับจากไฟล์ดิบใน Power Query ก่อนสร้าง model สัดส่วนและอัตราส่วนคำนวณด้วยเครื่องคิดเลข ค่าอื่นเป็นค่าอ้างอิงจากคู่มือที่ใช้ทำโปรเจกต์นี้
