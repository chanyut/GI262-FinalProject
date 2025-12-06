# รีวิวโปรเจกต์

- Project มีการออกแบบโครงสร้างพื้นฐานของเกม (Player, Inventory, Warp/Save, UI) ทำงานได้เป็นเบื้องต้น แต่มีบางจุดที่อาจทำให้เกิด runtime error หรือพฤติกรรมไม่คาดคิด

## Code Quality Review

- **WarpPointAutoSave.cs (method `Update`) :** พบการเรียก `UseRequiredKey()` ซ้ำสองครั้ง (if ซ้่อน if) ซึ่งอาจทำให้จำนวน key ถูกลดลงสองครั้งหรือพลาดเงื่อนไข ทำให้ผู้เล่นสูญเสีย key โดยไม่ตั้งใจ แต่ถ้าเป็นการตั้งใจให้ลด key ลง 2 key ก็ถือว่าเป็นการออกแบบ function ที่ยังไม่ดีพอครับ

- **Inventory.cs :** ใช้ `FindGameObjectWithTag` และ `FindObjectsOfType<InventoryUI>()` ตรง ๆ — ทำงานได้แต่ไม่เหมาะสมถ้าต้องเรียกบ่อยๆ
  Recommendation: เก็บ reference ที่จำเป็นผ่าน Inspector หรือใช้ event/callback เพื่ออัพเดต UI แทนการค้นหาแบบ global ทุกครั้ง

## การวิเคราะห์การใช้ Data Structures

- โครงสร้างที่ใช้หลักๆ: primitive types (int), enum (`ItemType`), MonoBehaviour components, และ switch/case เพื่อแยกชนิดไอเท็ม

- การประเมิน:
  - โครงสร้างข้อมูลที่ใช้เป็นแบบพื้นฐาน (`int` fields สำหรับเก็บจำนวน key แต่ละระดับ) — ใช้งานได้ตรงไปตรงมา แต่ไม่ยืดหยุ่นเมื่อมีชนิดไอเท็มใหม่
  - ไม่มีการใช้ data structures ขั้นสูง (เช่น `Dictionary`, `List` ที่ถูกออกแบบเพื่อจัดการ item แบบทั่วไป) หรือ algorithm พิเศษที่แสดงความเข้าใจของสาขา Data Structures & Algorithms

Recommendation:

- พิจารณาเปลี่ยนจากหลาย `int` fields (keyLv1Count, keyLv2Count, ...) เป็น `Dictionary<ItemType, int>` หรือ `SortedDictionary` เพื่อให้จัดการไอเท็มใหม่ได้ง่ายและลดการเขียน switch/case ซ้ำ ๆ
- ถ้าต้องการ iterate, add/remove, หรือ query เงื่อนไขบ่อย ๆ โครงสร้างแบบ `Dictionary` จะทำให้โค้ดกระชับและขยายได้

## สรุป

- โค้ดเข้าใจได้ง่ายและเป็นไปตามแนวทาง Unity พื้นฐาน แต่มีบางจุดที่ควรแก้ไขเพื่อหลีกเลี่ยง NullReferenceException และพฤติกรรมไม่คาดคิด (โดยเฉพาะ `WarpPointAutoSave.UseRequiredKey()` ที่ถูกเรียกซ้ำ)
- ในส่วนของ Data Structures ยังใช้เฉพาะ primitive/enum และ switch — ถ้าต้องการแสดงความเข้าใจเนื้อหาในรายวิชา ควรใช้ `Dictionary`, `List` หรือออกแบบระบบ inventory ให้มี abstraction มากขึ้น
