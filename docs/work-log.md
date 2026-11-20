## Project Setup
งานอื่นใน Phase นี้ :
- กำหนดมาตรฐานการตั้งชื่อไฟล์ Query, Measure และข้อความ Commit ให้เป็นรูปแบบเดียวกัน เพื่อความเป็นระเบียบ ง่ายต่อการค้นหา เข้าใจหน้าที่ของข้อมูล และสะดวกต่อการจัดการและบำรุงรักษาในอนาคต

## Prepare
### ดาวน์โหลดและเก็บไฟล์ดิบ
- ทำอะไร: ดาวน์โหลดไฟล์ดิบ 8 ไฟล์จากต้นทาง ได้แก่ STATS19 ของ Department for Transport 7 ไฟล์ (collision, vehicle, casualty ปี 2024–2025 และ data guide) และไฟล์ประชากร mye25tablesuk.xlsx ของ Office for National Statistics 1 ไฟล์
- ผลลัพธ์: 8 ไฟล์ ขนาดรวม 101,413,216 bytes ไฟล์ใหญ่สุด 20,688,988 bytes (vehicle 2025) ไม่เกิน 50 MB ที่มาและขนาดรายไฟล์อยู่ใน data/raw/README.md ตรวจสอบขนาดไฟล์ด้วยคำสั่ง `Get-ChildItem` โดยดูค่าจากคอลัมน์ `Length` แล้วนำขนาดของไฟล์ data guide และ `mye25tablesuk.xlsx` ไปเปรียบเทียบกับขนาดที่แสดงบนเว็บไซต์ต้นทาง DfT และ ONS พบว่าตรงกันทั้งสองไฟล์

## Ask

## Process

## Model

## Analyze

## Share

## Act

## Portfolio
