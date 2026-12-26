# Ascended

A 2D platformer built in Unity with force-based movement, wall jumps and dashes. Made together with friends.

![Ascended](https://raw.githubusercontent.com/Saridpon/Portfolio/1481e8babacc034d2b313ac39431c89f09a5a3c1/image/Ascended.jpg)

Ascended เป็นเกม Platformer ที่ทำร่วมกับเพื่อน เน้น Movement ที่ใช้แรงและฟิสิกส์ พร้อมระบบช่วยผู้เล่นที่เกมแนวนี้ควรมี

[ดูคลิปเกม](https://www.youtube.com/watch?v=vynwzocZBfg)

## Controls

| ปุ่ม | การทำงาน |
| --- | --- |
| ลูกศรซ้ายขวา | เดิน |
| `Space` | กระโดด และ Wall jump เมื่อเกาะกำแพง |
| `C` | Dash ไปตามทิศที่กด |

## Features

- **เดินด้วยแรง** ใช้ `AddForce` ตามความเร็วที่ยังขาดอยู่ ตัวละครจึงเร่งและหยุดอย่างนุ่มนวล
- **Coyote Time และ Jump Buffer** อย่างละ 0.2 วินาที กดกระโดดช้าหรือเร็วไปนิดก็ยังกระโดดได้
- **Jump Cut** ปล่อยปุ่มเร็วกระโดดเตี้ย กดค้างกระโดดสูง
- **Wall slide, Wall jump และ Dash**
- **Checkpoint** โดนหนามแล้วกลับไปเกิดที่จุดล่าสุด
- **ผลไม้** เก็บเพื่อนับคะแนน และมีผลไม้พิเศษที่เพิ่มความเร็วชั่วคราว

## Scripts

| ไฟล์ | หน้าที่ |
| --- | --- |
| `Movement_Force.cs` | การเคลื่อนไหวทั้งหมดของผู้เล่น |
| `Dead.cs`, `CheckPoint.cs` | การตายและจุดเกิดใหม่ |
| `screenFlash.cs` | เอฟเฟกต์หน้าจอตอนตาย |
| `fruit collect.cs`, `fruit counter.cs` | เก็บและแสดงจำนวนผลไม้ |
| `Camera_Movement.cs`, `Camera_Transition.cs` | กล้องและการเปลี่ยนกล้องตามพื้นที่ |
| `Parallax.cs` | ฉากหลังแบบ Parallax |
| `LevelChange1.cs`, `ButtonClick.cs` | เปลี่ยนด่านและปุ่มเมนู |

## Note

Repository นี้มีเฉพาะโค้ด C# ไม่มี Scene และภาพ จึงเปิดเล่นใน Unity โดยตรงไม่ได้
