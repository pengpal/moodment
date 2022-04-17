# The Twelve-Factor App
> คือหลักการสำหรับการสร้างแอปพลิเคชันแบบ Software as a service เพื่อที่จะช่วยลดความแตกต่างระหว่าง Production Environment และ Non Production Environment และสามารถทำให้สามารถ Scale Up/ Scale Down ทรัพยากรได้สะดวกมากขึ้น โดยจะแบ่งออกเป็น 12 หลักการ

## 1. Codebase

> One codebase tracked in revision control, many deploys

จัดการและเก็บ Source Code ไว้ที่เดียว สำหรับสร้างแอปพลิเคชันเดียว และมีการใช้ Version Control ในการจัดการ อีกทั้ง Source Code ที่จะเก็บนั้นจะต้องอยู่ในเวอร์ชันที่พร้อมจะ Build และ Deploy อยู่เสมอ

<p align="center">
  <img src="https://user-images.githubusercontent.com/56313629/163670481-9f57b80f-d952-4bb3-9cae-dbbc1ed2bfaf.png" width="350" height="350">
</p>

## 2. Dependencies

> Explicitly declare and isolate dependencies

ระบุแพคเกจและเลขเวอร์ชันของ Dependency ที่ใช้งานในแอปพลิเคชันอย่างชัดเจนใน Codebase โดยใส่ลงไปในไฟล์ที่ใช้จัดการ Dependency เช่น package.json ซึ่งจะทำให้ Developer ลดเวลาในการติดตั้ง Library หรือ Package ในการที่จะรันโค้ดลง อีกทั้งการมีไฟล์ที่รวบรวมสิ่งที่ต้องใช้สำหรับการรันโค้ดนั้นก็จะทำให้ทีมทราบถึงการเปลี่ยนแปลงและใช้ทุกอย่างในเวอร์ชันเดียวกัน

## 3. Config

> Store config in the environment

หนึ่ง Codebase สามารถถูกรันได้ในหลายสภาพแวดล้อม เช่น ฐานข้อมูลบน Staging และบน Production จะเป็นคนละตัวกัน ทำให้ไม่สามารถใช้ Config เดียวกันได้ ทำให้จำเป็นที่จะต้องจัดการ Config ให้สามารถเปลี่ยนแปลงข้อมูลตามแต่ละสภาพแวดล้อมได้ โดยการตั้งค่า Config ไว้ใน Environment Variables ทำให้โค้ดที่เขียนจะสามารถรันได้แม้ว่าจะต่างแพลตฟอร์ม และเมื่อมีการเปลี่ยนแปลงก็ทำการแก้แค่ .env โดยที่ไม่จำเป็นจะต้องไปยุ่งกับ Source Code

<p align="center">
  <img src="https://user-images.githubusercontent.com/56313629/163670811-a537b6f7-9e60-40dc-b668-0a6f84b1c291.PNG">
</p>

## 4. Backing Services

> Treat backing services as attached resources

Backing Service คือ บริการใด ๆ ที่แอปพลิเคชันใช้บริการผ่านระบบเครือข่ายซึ่งเป็นส่วนหนึ่งของการดำเนินงาน เช่น ฐานข้อมูล ระบบ Messaging / Queueing เป็นต้น ซึ่งควรจะแยก Backing Service ออกจากแอปพลิเคชันและสามารถเปลี่ยนแปลงได้ง่ายและไม่ต้องไปแก้ไข Source Code

## 5. Build, Release, Run

> Strictly separate build and run stages

แบ่งการ Deploy ออกเป็น 3 ขั้นตอน คือ

    1.Build - เปลี่ยน Source Code ไปเป็น Executable Bundle

    2.Release - นำ Executable Bundle มารวมกับ Config เพื่อเตรียมนำไปใช้งาน

    3.Run - นำซอฟต์แวร์ที่ได้ไปรันใน Environment ต่าง ๆ

 และทั้ง 3 ขั้นตอนนี้จะต้องแยกจากกันโดยชัดเจน เผื่อในกรณีที่ในขั้นตอนใดขั้นตอนหนึ่งมีปัญหาก็ไม่ต้องทำทุกอย่างใหม่หมด ทำให้เราจะต้องกำหนด Build Version, Release Version ด้วย

## 6. Process

> Execute the app as one or more stateless process

แอปพลิเคชันไม่ควรที่จะมีการ Cache ข้อมูลเก็บไว้ภายใต้หน่วยความจำของ Process นั้น ๆ แอปพลิเคชันควรที่จะเก็บสถานะบน Backing Service เช่น Redis, Memcached หรือก็คือให้แอปพลิเคชันทำงานแบบ Stateless เพื่อป้องกันการประมวลผลใหม่ในทุก ๆ Process

## 7. Port Binding

> Export services via port binding

ถ้า Service มีการเปลี่ยนแปลงตลอดเวลา เราจะไม่สามารถระบุที่อยู่ปลายทางได้อย่างชัดเจน การให้ผู้ใช้เข้าถึงแอปพลิเคชันโดยการเรียกผ่าน PORT ของ HTTP นั้นจึงเป็นสิ่งที่เหมาะสมกว่า อีกทั้งการทำ Port Binding จะทำให้แอปพลิเคชันของเรากลายเป็น Backing Service สำหรับแอปพลิเคชันอื่นได้เช่นเดียวกัน

## 8. Concurrency

> Scale out via the process model

ควรจะมีการใช้ Process Manager ในการจัดการ Process ต่าง ๆ แทน และควรที่จะมีการแบ่ง Process ออกเป็นชนิดต่าง ๆ เช่น Web, Worker และในกรณีที่มีงานที่ต้องประมวลผลจำนวนมาก เราก็เพิ่ม Process Type ประเภท Worker เข้าไปในระบบเพิ่ม การวางโครงสร้างแบบนี้จะทำให้ขยายขนาดของระบบได้ง่ายมากขึ้น

<p align="center">
  <img src="https://user-images.githubusercontent.com/56313629/163670755-e955010e-99bb-4672-930d-7ed7383dcd14.png" width="350" height="350">
</p>

## 9. Disposability

> Maximize robustness with fast startup and graceful shutdown

แอปพลิเคชันจะต้องเริ่มต้นทำงานได้ไวและสามารถจบการทำงานได้อย่างสมบูรณ์แบบ ความหมายคือ Startup Time จะต้องเร็ว และมีการจัดการข้อมูลเรียบร้อยเมื่อมีการ Shutdown เมื่อเปิดแอปพลิเคชันขึ้นมาอีกครั้งจะต้องมั่นใจได้ว่างานที่ทำไว้ในครั้งล่าสุดจะต้องถูกบันทึกหรือไม่มีส่วนใดเสียหาย

## 10. Dev/Prod parity

> Keep development, staging and production as similar as possible

คือการทำให้ Environment ของ Development และ Production แตกต่างกันน้อยที่สุด ให้มีซอฟต์แวร์ เวอร์ชันเดียวกันทุกที่ และมี config ที่ใกล้เคียงกันทุกอย่าง ซึ่งโดยปกติแล้วจะมีช่องว่างของความแตกต่างระหว่าง Development และ Production อยู่ 3 อย่างด้วยกัน

    1.Time Gap - การที่ทำหลาย ๆ ฟีเจอร์แล้วค่อย Deploy ทีเดียวอาจจะทำให้ Enviroment ในแต่ละขั้นนั้นแตกต่างกันมากเกินไป จึงควรที่จะ Deploy บ่อย ๆ ตามความเหมาะสมเพื่อให้แต่ละขั้นตอนมีความแตกต่างกันน้อยที่สุด

    2.Personnel Gap - ต้องการให้ในทุกกระบวนการตั้งแต่เขียนโค้ด ทดสอบระบบ และ Deploy เป็นนักพัฒนาเท่านั้น

    3.Tools Gap - Tools ที่ใช้ใน Development จะต้องเหมือนกับของ Production มากที่สุด

## 11. Logs

> Treat logs as event streams

ควรเก็บ Logs ในรูแบบของ stdout (Standard Output) จากนั้นนำซอฟต์แวร์อื่นมาจัดการในเรื่องของการบันทึก Logs อีกที ทำให้เมื่อต้องการที่จะดู Logs ย้อนหลัง เราสามารถที่จะไปย้อนดูได้ที่ระบบ Logs ได้อีกครั้ง ซึ่งเป็นการทำงานที่ไวและครอบคลุมกว่า

## 12. Admin Process

> Run admin/management tasks as one-off processes

ควรมีคำสั่งแยกสำหรับการทำงานในระดับ Admin เช่น Database Migration โดยที่จะไม่เกี่ยวข้องกับแอปพลิเคชันของเรา และจะต้องอยู่ในโค้ดชุดเดียวกับที่ใช้ทำงานในแอปพลิเคชัน หรือก็คือต้องเป็น Release เดียวกัน อีกทั้งจะต้องถูกทำลายหลังจากใช้งานเสร็จสิ้น

