# ผีรวยไม่ไหว (Rich Phantom) – Fabric 1.20.1

Mob ผอมสูง 2.75 บล็อก สไตล์ Cave Dweller / Man from the Fog
- เสกไข่/สปอนในที่มืดและถ้ำ (หายาก), HP 60, ดาเมจ 8
- ตาเรืองแสงในที่มืด, วิ่งเร็วเมื่อไม่มีใครมอง และช้าลงเมื่อผู้เล่นมองมัน
- **ฆ่าผู้เล่นได้** → เล่นเสียง `enough.ogg` (4 วินาที) + ส่งแชท `<ผีรวยไม่ไหว> พอแล้วๆรวยไม่ไหวแล้วโว้ย`
- ส่งข้อความเดียวกันตอนเจอผู้เล่นครั้งแรก/สุ่มตอนไล่ล่า (คูลดาวน์ 45 วินาที)

## Build
ต้องใช้ JDK 17+ และอินเทอร์เน็ต (ไม่มี gradle wrapper มาให้ เพราะ build ที่ฝั่งผมออนไลน์ไม่ได้):
    gradle wrapper --gradle-version 8.5    # ครั้งแรกครั้งเดียว (หรือเปิดโฟลเดอร์ด้วย IntelliJ แล้ว import Gradle)
    ./gradlew build                        # Windows: gradlew.bat build
ไฟล์ม็อดอยู่ที่ build/libs/fogman-1.0.0.jar → ใส่โฟลเดอร์ mods (ต้องมี Fabric Loader + Fabric API 0.92.2+1.20.1)

ทดสอบ: `./gradlew runClient` แล้วพิมพ์ `/summon fogman:fogman` หรือใช้ไข่เสก (Creative > Spawn Eggs)

## ปรับแต่ง
- ข้อความ: `FogManMod.CHAT_LINE`
- ช่วงเสียง: `tools/make_sound.sh ไฟล์.mp3 [วินาทีเริ่ม]` (ตอนนี้ตัดจากวินาทีที่ 0 ยาว 4 วิ)
- หน้า/ชุด: แก้ `tools/make_texture.py` (ใช้รูปหน้าใน `tools/face_source.png`) หรือแก้ PNG ตรง ๆ
  ที่ `assets/fogman/textures/entity/` (ภาพ 1024x1024, ตาเรืองแสงอยู่ใน `fogman_eyes.png`)
- ความหายาก: เลข `3` ใน `BiomeModifications.addSpawn(...)`
