## Project Setup
งานอื่นใน Phase นี้ :
- กำหนดมาตรฐานการตั้งชื่อไฟล์ Query, Measure และข้อความ Commit ให้เป็นรูปแบบเดียวกัน เพื่อความเป็นระเบียบ ง่ายต่อการค้นหา เข้าใจหน้าที่ของข้อมูล และสะดวกต่อการจัดการและบำรุงรักษาในอนาคต

## Prepare
### ดาวน์โหลดและเก็บไฟล์ดิบ
- ทำอะไร: ดาวน์โหลดไฟล์ดิบ 8 ไฟล์จากต้นทาง ได้แก่ STATS19 ของ Department for Transport 7 ไฟล์ (collision, vehicle, casualty ปี 2024–2025 และ data guide) และไฟล์ประชากร mye25tablesuk.xlsx ของ Office for National Statistics 1 ไฟล์
- ผลลัพธ์: 8 ไฟล์ ขนาดรวม 101,413,216 bytes ไฟล์ใหญ่สุด 20,688,988 bytes (vehicle 2025) ไม่เกิน 50 MB ที่มาและขนาดรายไฟล์อยู่ใน data/raw/README.md ตรวจสอบขนาดไฟล์ด้วยคำสั่ง `Get-ChildItem` โดยดูค่าจากคอลัมน์ `Length` แล้วนำขนาดของไฟล์ data guide และ `mye25tablesuk.xlsx` ไปเปรียบเทียบกับขนาดที่แสดงบนเว็บไซต์ต้นทาง DfT และ ONS พบว่าตรงกันทั้งสองไฟล์

### สรุปไฟล์ดิบด้วย Power Query
- ทำอะไร: นำเข้าไฟล์ CSV จำนวน 6 ไฟล์ใน Power Query โดยเลือก Do not detect data types หรือลบขั้น Changed Type ออก เพื่อไม่ให้ระบบกำหนดชนิดข้อมูลอัตโนมัติ ตรวจสอบจำนวนแถว คอลัมน์ ค่าว่าง (Empty) และค่า -1 ในแต่ละคอลัมน์ พร้อมบันทึกค่า SHA-256 ของไฟล์ดิบทั้ง 8 ไฟล์ไว้ใน `data/raw/checksums.sha256`
- ทำไม: ตั้งค่า Column profiling เป็น Entire data set แทนค่าเริ่มต้นที่ตรวจเพียง 1,000 แถวแรก เพื่อให้ผลการตรวจสอบครอบคลุมข้อมูลทั้งหมด และแยกนับค่า -1 ออกจากค่าว่าง เนื่องจากข้อมูล STATS19 ใช้ -1 แทนค่าที่ไม่ทราบ (Unknown) ซึ่ง Power Query จัดเป็นค่าที่ถูกต้อง (Valid) ใน Column quality
- ผลลัพธ์: นับจำนวนแถวด้วย Count Rows ไม่พบค่าว่าง (Empty) ในทุกไฟล์ นับค่า -1 ผ่านขั้นตอน Unpivot Columns → Text Filters > Equals -1 → Group By และตรวจว่าจำนวนค่าไม่ซ้ำ (Distinct) ของคอลัมน์ Attribute หลัง Unpivot เท่ากับจำนวนคอลัมน์ของไฟล์ เพื่อยืนยันว่านับครบทุกคอลัมน์ ผลรายไฟล์อยู่ในตารางด้านล่าง

| ไฟล์ | แถว | คอลัมน์ | Empty | คอลัมน์ที่มี -1 |
| --- | --- | --- | --- | --- |
| dft-road-casualty-statistics-collision-2024.csv | 100,927 | 44 | 0 | 18 |
| dft-road-casualty-statistics-collision-2025.csv | 101,525 | 44 | 0 | 20 |
| dft-road-casualty-statistics-vehicle-2024.csv | 183,514 | 32 | 0 | 27 |
| dft-road-casualty-statistics-vehicle-2025.csv | 183,948 | 32 | 0 | 27 |
| dft-road-casualty-statistics-casualty-2024.csv | 128,272 | 24 | 0 | 13 |
| dft-road-casualty-statistics-casualty-2025.csv | 127,883 | 24 | 0 | 13 |

- ปัญหาและวิธีแก้: ในการนำเข้าไฟล์ collision 2025 ครั้งแรก Power Query กำหนดชนิดข้อมูลอัตโนมัติผ่านขั้นตอน Changed Type ทำให้บางคอลัมน์เป็นตัวเลขและบางคอลัมน์เป็นข้อความ ส่งผลให้การกรองค่า -1 นับได้ไม่ครบ สังเกตจากคอลัมน์ `lsoa_of_accident_location` ซึ่งพบค่า -1 จำนวน 4,168 แถวในปี 2024 แต่ไม่ปรากฏในผลตรวจสอบปี 2025 จึงลบขั้นตอน Changed Type เพื่อให้ทุกคอลัมน์เป็นข้อความ แล้วตรวจสอบใหม่ พบค่า -1 ในคอลัมน์ดังกล่าว 4,107 แถว และพบค่า -1 ในคอลัมน์ `local_authority_highway_current` เพิ่มอีก 2 แถว

## Ask

## Process

## Model

## Analyze

## Share

## Act

## Portfolio
