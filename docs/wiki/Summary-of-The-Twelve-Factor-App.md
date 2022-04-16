> คือหลักการสำหรับการสร้างแอปพลิเคชันแบบ Software as a service เพื่อที่จะช่วยลดความแตกต่างระหว่าง Production Environment และ Non Production Environment และสามารถทำให้สามารถ Scale Up/ Scale Down ทรัพยากรได้สะดวกมากขึ้น โดยจะแบ่งออกเป็น 12 หลักการ

## 1. Codebase

> One codebase tracked in revision control, many deploys

* จัดการและเก็บ Source Code ไว้ที่เดียว สำหรับสร้างแอปพลิเคชันเดียว และมีการใช้ Version Control ในการจัดการ อีกทั้ง Source Code ที่จะเก็บนั้นจะต้องอยู่ในเวอร์ชันที่พร้อมจะ Build และ Deploy อยู่เสมอ

<p align="center">
  <img src="https://user-images.githubusercontent.com/56313629/163670481-9f57b80f-d952-4bb3-9cae-dbbc1ed2bfaf.png" width="350" height="350">
</p>

## 2. Dependencies

> Explicitly declare and isolate dependencies

* ระบุแพคเกจและเลขเวอร์ชันของ Dependency ที่ใช้งานในแอปพลิเคชันอย่างชัดเจนใน Codebase โดยใส่ลงไปในไฟล์ที่ใช้จัดการ Dependency เช่น package.json ซึ่งจะทำให้ Developer ลดเวลาในการติดตั้ง Library หรือ Package ในการที่จะรันโค้ดลง อีกทั้งการมีไฟล์ที่รวบรวมสิ่งที่ต้องใช้สำหรับการรันโค้ดนั้นก็จะทำให้ทีมทราบถึงการเปลี่ยนแปลงและใช้ทุกอย่างในเวอร์ชันเดียวกัน

## 3. Config

> Store config in the environment

* หนึ่ง Codebase สามารถถูกรันได้ในหลายสภาพแวดล้อม เช่น ฐานข้อมูลบน Staging และบน Production จะเป็นคนละตัวกัน ทำให้ไม่สามารถใช้ Config เดียวกันได้ ทำให้จำเป็นที่จะต้องจัดการ Config ให้สามารถเปลี่ยนแปลงข้อมูลตามแต่ละสภาพแวดล้อมได้ โดยการตั้งค่า Config ไว้ใน Environment Variables ทำให้โค้ดที่เขียนจะสามารถรันได้แม้ว่าจะต่างแพลตฟอร์ม และเมื่อมีการเปลี่ยนแปลงก็ทำการแก้แค่ .env โดยที่ไม่จำเป็นจะต้องไปยุ่งกับ Source Code

<p align="center">
  <img src="https://user-images.githubusercontent.com/56313629/163670811-a537b6f7-9e60-40dc-b668-0a6f84b1c291.PNG">
</p>

## 4. Backing Services

> Treat backing services as attached resources

* Backing Service คือ บริการใด ๆ ที่แอปพลิเคชันใช้บริการผ่านระบบเครือข่ายซึ่งเป็นส่วนหนึ่งของการดำเนินงาน เช่น ฐานข้อมูล ระบบ Messaging / Queueing เป็นต้น ซึ่งควรจะแยก Backing Service ออกจากแอปพลิเคชันและสามารถเปลี่ยนแปลงได้ง่ายและไม่ต้องไปแก้ไข Source Code