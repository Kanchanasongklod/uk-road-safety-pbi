## ตารางทดสอบ

ทดสอบบนหน้า `test` ของรายงาน ทั้งแบบไม่กรอง และกรองปี กลุ่มผู้ใช้ถนน และพื้นที่

| กรณี | ค่าที่คาด | ค่าที่ได้ |
| --- | --- | --- |
| Collisions ปี 2025 | 101,525 | 101,525 |
| Casualties ปี 2025 / 2024 | 127,883 / 128,272 | 127,883 / 128,272 |
| Killed ปี 2025 / 2024 | 1,538 / 1,602 | 1,538 / 1,602 |
| KSI ปี 2025 / 2024 | 29,918.4 / 28,875.9 | 29,918.4 / 28,875.9 |
| KSI (unadjusted) ปี 2025 | 29,296 | 29,296 |
| KSI per 100 Casualties ปี 2025 | 23.4 | 23.4 |
| Killed per 100 Casualties ปี 2025 | 1.20 | 1.20 |
| Casualties ปี 2025 กรอง road_user_group = จักรยาน | 16,042 | 16,042 |
| KSI ปี 2025 กรอง road_user_group = จักรยาน | 4,390.3 | 4,390.3 |
| % of Casualties ปี 2025 กรอง จักรยาน | 16,042 ÷ 127,883 = 12.5% | 12.5% |
| % of Casualties GB ปี 2025 กรอง จักรยาน ไม่กรองพื้นที่ | เท่ากับแถวก่อนหน้า | 12.5% |
| % of Casualties Diff vs GB (pp) ปี 2025 ไม่กรองพื้นที่ | 0.0 ทุกกลุ่ม | 0.0 ทุกกลุ่ม |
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
