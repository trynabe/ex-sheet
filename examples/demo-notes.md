# โน้ตตัวอย่างสำหรับทดลองสกิล

โจทย์สาธิตนี้เขียนขึ้นสำหรับ repo นี้ ใช้หัวข้อ Cache และ Pipeline เพื่อทดลองการคำนวณและการจัดรูปลงในชีต A4 สองหน้า

## Cache

- Cache มีความจุข้อมูล 64 bytes ขนาด 8 bytes ต่อ block เป็น Direct-mapped และใช้ byte address 12 บิต
- ให้หา Block number, Tag, Index และ Offset ของ `0x08D` แล้วอธิบายเงื่อนไขที่เป็น Hit
- จำนวน `lines = capacity ÷ block size` จำนวน sets ของ Direct-mapped เท่ากับจำนวน lines
- `offset bits = log₂(block size)` และ `index bits = log₂(sets)` ส่วนที่เหลือเป็น Tag bits
- `block = floor(byte address ÷ block size)` ส่วน `index = block mod sets` และ `offset = byte address mod block size`
- สำหรับ AMAT ให้ Hit time = 2 ns, Miss rate = 4%, Miss penalty = 30 ns ใช้ `AMAT = hit time + miss rate × miss penalty`

![ผังแบ่งบิตของตัวอย่าง Cache 12 บิต](cache-address.svg)

## Pipeline

- เครื่องใช้ pipeline 5 stages `IF, ID, EX, MEM, WB` เวลาแต่ละ stage ตามลำดับคือ 120, 90, 150, 130 และ 80 ps
- ให้มี 6 คำสั่งแบบ single-issue สมมติว่าทุกคำสั่งผ่านทั้ง 5 stages ค่า pipeline register overhead เป็นศูนย์ และ Single-cycle ต้องใช้ช่วงเวลารวมของ 5 stages ต่อคำสั่ง
- ใช้ `Tclk = max(stage times)` และ `cycles = N + k − 1 + stalls`
- ให้เปรียบเทียบ Single-cycle กับ Pipeline ทั้งแบบไม่มี stall และแบบเพิ่ม 2 stall cycles จากนั้นหา speedup ของทั้งสองกรณี
- แถวเวลาตัวอย่างด้านล่างแสดงเฉพาะ 2 คำสั่งแรกในกรณีไม่มี stall ตัวเลขเวลาสิ้นสุดของโจทย์ให้นับจากทั้ง 6 คำสั่ง

![ผังเวลา 2 คำสั่งแรกของ Pipeline](pipeline-timeline.svg)
