# Recruits Diving Addon (NeoForge 1.21.1)

มอดเสริมสำหรับ **Recruits** และ **Create** บน **Minecraft 1.21.1 (NeoForge)** ที่เพิ่มพฤติกรรมการว่ายน้ำแบบ Drowned และการเดินใต้น้ำเมื่อสวมใส่อุปกรณ์ดำน้ำ

## สิ่งที่ปรับปรุงสำหรับ 1.21.1 (NeoForge)
- ใช้ **Java 21** และ **NeoForge ModDev Gradle**
- ใช้ไฟล์คอนฟิก `src/main/resources/META-INF/neoforge.mods.toml` (แทน `mods.toml` ของ Forge)
- เปลี่ยน `new ResourceLocation(...)` เป็น `ResourceLocation.fromNamespaceAndPath(...)`
- เปลี่ยน `ForgeRegistries.ITEMS` เป็น `BuiltInRegistries.ITEM`
- เปลี่ยน `BlockPathTypes` เป็น `PathType` (ชื่อคลาสใหม่ใน 1.21.1)

## วิธีนำไปคอมไพล์ (Compile)
1. นำไฟล์ `.jar` ของมอด **Recruits** และ **Create** (เวอร์ชัน 1.21.1 NeoForge) มาวางไว้ในโฟลเดอร์ `libs/`
2. เปิด Terminal / Command Prompt ในโฟลเดอร์โปรเจกต์นี้
3. หากยังไม่มี Gradle Wrapper ให้รัน `gradle wrapper` ก่อน หรือใช้ Gradle ที่ติดตั้งในเครื่อง
4. รันคำสั่ง:
   ```bash
   ./gradlew build
   ```
   (บน Windows ใช้ `gradlew.bat build`)
5. ไฟล์ `.jar` ที่พร้อมใช้งานจะอยู่ที่ `build/libs/recruitsdiving-1.21.1-1.0.0.jar`

## เงื่อนไขการทำงาน
- **ใส่ Backtank + Diving Helmet (ไม่ใส่ Boots):** Recruit จะว่ายน้ำแบบ Drowned (ใช้ `AsyncWaterBoundPathNavigation`) และไม่ลอยขึ้นผิวน้ำ
- **ใส่ครบเซ็ต (Backtank + Diving Helmet + Diving Boots):** Recruit จะเดินบนพื้นใต้น้ำ ไม่ลอย ไม่โดนกระแสน้ำพัด และไม่ขาดอากาศหายใจ
