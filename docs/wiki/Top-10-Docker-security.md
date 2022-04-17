โครงการหนึ่งของ OWASP ที่จัดอันดับ 10 ความเสี่ยงทางด้านความปลอดภัย เพื่อเป็นแนวทางในการวางแผนและสร้าง container ด้วย Docker อย่างปลอดภัย 
## Description
* มีไว้สำหรับ developers, auditors, architects, system and networking engineers
* ความปลอดภัยใน Docker มักถูกเข้าใจผิด และเป็นเรื่องที่ถกเถียงกันอย่างมากว่าภัยคุกคามควรเป็นอย่างไร ดังนั้นควรจำลอง threats เพื่อช่วยให้เข้าใจผลกระทบด้านความปลอดภัยมากขึ้น และช่วยจัดลำดับความสำคัญของงานได้อีกด้วย


***

# ตัวอย่างการนำ Top 10 Docker security จาก OWASP ไปใช้
### 1. D01 Secure User Mapping 
ไม่ทำการ run application ใน container ด้วย root
### 2. D04 Secure Defaults And Hardening 
ทำการตรวจสอบว่ามีสิ่งที่ต้องการใช้งานเท่านั้นที่ถูกติดตั้งและทำงานอยู่
### 3. D05 Maintain Security Contexts
แยกการทำงานของแต่ละส่วนงาน เช่น frontend กับ backend เพื่อให้ช่วยในเรื่องของการจัดการความปลอดภัย
### 4. D06 Protect Secrets
จัดการ secret ต่างๆ ให้ได้รับการป้องกันให้ดีที่สุดเท่าที่จะเป็นไปได้
### 5. D08 Container Image Integrity And Origin
จัดการ image ให้ปลอดภัย ไม่ให้ถูกเปลี่ยนแปลงหรือแทรกแซง
### 6. D09 Follow Immutable Paradigm
ทำงานแบบ read-only ไม่ถูกแก้ไขหรือเขียนข้อมูลทับ
### 7. D10 Logging 
บันทึกเหตุการณ์ไว้เสมอ เพื่อให้สามารถพิสูจน์การทำงานแ> ละตัวตน