> Do Assessment Suggest Service Center = ผู้ใช้สามารถทำแบบประเมินคัดกรองภาวะซึมเศร้า เพื่อดูสถานที่ให้บริการด้านสุขภาพจิตที่แนะนำ

## User Flow

<img width="1112" alt="Screen Shot 2565-01-23 at 21 58 38" src="https://user-images.githubusercontent.com/56270434/152649222-035b3fa1-3b81-4e76-8c70-26d18172ec84.jpg">

1. เมื่อ User เข้าใช้งานเว็บก็จะพบกับหน้า Main
2. ในหน้า Main จะแสดง Assessment Modal
3. Click ปุ่มเพื่อทำแบบประเมิน จาก Assessment Modal ในหน้า Main เพื่อไปยังหน้าทำแบบประเมิน (Do Assessment Page)
4. หน้าเว็บจะแสดง Disclaimer เพื่อให้ผู้ใช้รับทราบและกดยืนยัน
5. User ทำแบบประเมินเสร็จเรียบร้อยและกดประเมินผล
6. หน้าเว็บแสดงผลการทำแบบประเมินแก่ User โดยจะมีให้เลือกว่าจะย้อนกลับหน้าหลัก (Back to Home) หรือทำแบบประเมินต่อไป (Next to ?Q) หรือต้องการดูสถานที่ให้บริการที่แนะนำ (Suggest Service Center)
7. กรณีที่ User เลือกดูสถานที่ให้บริการที่แนะนำ (Suggest Service Center) และทำการเลือกสถานที่ที่สนใจ ตัวเว็บไซต์ก็จะนำพาไปยังหน้ารายละเอียดของสถานที่บริการ

## UI Flow

<img width="1112" alt="Screen Shot 2565-01-23 at 21 58 38" src="https://user-images.githubusercontent.com/56270434/153755780-1145114e-3ea8-466f-98fa-fb0e55b99a81.jpg">

## Acceptance Tests

[[View more Do Assessment Suggest Service Center Acceptance Tests | #]]

## Technical

### Frontend

<p align="center">
<img width="600" src="https://user-images.githubusercontent.com/56312650/152649331-e6e65e68-27fa-4fdb-aeeb-e30f42b9b542.svg">
</p>

<p align="center">
<img width="1200" src="https://user-images.githubusercontent.com/56270434/153755776-31e108c3-e35f-4699-a746-459172471a93.jpg">
</p>

- [Ui For Frontend](https://miro.com/app/board/uXjVOR9ysJU=/)

1. Design
2. เขียนโค้ดโดยใช้ React โดยเริ่มจากการสร้าง Component ที่จำเป็นและวาง Route ของแต่ละหน้า จากนั้นจึง Implement แต่ละหน้าตาม User Flow
3. Test ใช้ Acceptance Test ในการตรวจสอบการทำงานของ Website ว่าตรงกับ Business Logic ของโปรเจคหรือไม่
4. Deploy โดยใช้ Docker ในการ Deploy

### Backend

1. Design API
   - Do Assessment Page
     - [getServiceCenterByLocation](https://github.com/pengpal/moodment/blob/main/docs/wiki/API-document.md#getServiceCenterByLocation)
   - Service Center Info Page
     - [getServiceCenterById](https://github.com/pengpal/moodment/blob/main/docs/wiki/API-document.md#getServiceCenterById)
     - [getReviewByServiceCenterId](https://github.com/pengpal/moodment/blob/main/docs/wiki/API-document.md#getReviewByServiceCenterId)
2. เขียนโค้ดโดยใช้ NestJS
3. Test API ด้วย Postman
4. Deploy โดยใช้ Docker ในการ Deploy

### Database

<p align="center">

<img width="750" src="https://user-images.githubusercontent.com/56394181/153286327-9d026d8d-5de5-4996-802f-59a36f7d094b.png" >

</p>

- [MoodMent DBdiagram](https://dbdiagram.io/d/61f3afe285022f4ee5071a24)

Flow นี้มีการใช้ข้อมูลจากตาราง ดังนี้

- [SERVICE_CENTER Table](https://github.com/pengpal/moodment/blob/main/docs/wiki/DB-document.md#SERVICE_CENTER)
- [REVIEW Table](https://github.com/pengpal/moodment/blob/main/docs/wiki/DB-document.md#review)
- [FAVORITE Table](https://github.com/pengpal/moodment/blob/main/docs/wiki/DB-document.md#favorite)

## Deployment on Target Server
- [Deploy on DigitalOcean](https://www.digitalocean.com/)
1. เขียน GitHub Action สำหรับการ Continuous Delivery และ Continuous Deployment
2. Setting Infrastructure บน DigitalOcean โดยติดตั้ง Docker
3. Run Container Traefik สำหรับทำ Reverse proxy
4. สร้าง docker-compose สำหรับรัน front-end และ back-end
> GitHub Action จะรันก็ต่อเมื่อมีการ create releases
- [Visit MoodMent Here!](https://moodment.ourweus.space/)

## Review
* Navbar ยังแสดงผลได้ไม่ถูกต้อง ในส่วนที่เป็นเส้นใต้ชื่อหน้า
* Result Modal มีขนาดที่ไม่พอดีสำหรับขนาดหน้าจอบางเครื่อง
* กรณีที่อินเทอร์เน็ตช้า การโหลดแผนที่จะต้องใช้เวลาประมาณหนึ่ง
* ยังขาดการทำ Skeleton เพื่อรอการ fetch ข้อมูล
* [Acceptance Test](#) in Google Sheet


---

<a href="#top">Back to top</a>
