> Search Service Center = ผู้ใช้สามารถค้นหาสถานที่ให้บริการด้านสุขภาพจิตจากชื่อหรือจังหวัด
## User Flow
<img width="1112" alt="Screen Shot 2565-01-23 at 16 25 17" src="https://user-images.githubusercontent.com/56270434/151556551-224c09e9-4097-45f0-adc9-472c35829606.jpg">

1. เมื่อ User เข้าใช้งานเว็บก็จะพบกับหน้า Main
2. Click Service Center Tab หรือ Link to Service Center จากหน้า Main เพื่อไปยังหน้าสถานที่ให้บริการด้านสุขภาพจิต (Service Center)
3. User กรอกชื่อหรือจังหวัดของสถานที่ให้บริการด้านสุขภาพจิตลงในช่องค้นหา
4. หน้าเว็บจะแสดงข้อมูลรายชื่อสถานที่ให้บริการด้านสุขภาพจิตตามคำที่ค้นหา

## UI Flow
<img width="1112" alt="Screen Shot 2565-01-23 at 16 38 59" src="https://user-images.githubusercontent.com/56270434/151560008-b9fb662c-3590-4ac2-a965-354c7deb4b9d.jpg">

## Acceptance Tests

[[View more Search Service Center Acceptance Tests | #]]


## Technical

### Frontend
<p align="center">
<img width="600" src="https://user-images.githubusercontent.com/27803084/151695357-7ff7e5d3-ec30-48a1-aadc-94315a5bb766.svg">
</p>

<p align="center">
<img width="1200" src="https://user-images.githubusercontent.com/27803084/151695558-573cc51f-9c64-41a4-8ce9-0474bf76337b.png">
</p>

- [Ui For Frontend](https://miro.com/app/board/uXjVOR9ysJU=/)

1. Design 
2. เขียนโค้ดโดยใช้ React โดยเริ่มจากการสร้าง Component ที่จำเป็นและวาง Route ของแต่ละหน้า จากนั้นจึง Implement แต่ละหน้าตาม User Flow
3. Test ใช้ Acceptance Test ในการตรวจสอบการทำงานของ Website ว่าตรงกับ Business Logic ของโปรเจคหรือไม่
4. Deploy โดยใช้ Docker ในการ Deploy

### Backend

1. Design API

   * Main Page
     * [getProfile](https://github.com/pengpal/moodment/blob/main/docs/wiki/API-document.md#getprofile) 
   * Service Center Page
     * [getAllServiceCenter](https://github.com/pengpal/moodment/blob/main/docs/wiki/API-document.md#getAllServiceCenter)
   * All Page
     * [getImageById](https://github.com/pengpal/moodment/blob/main/docs/wiki/API-document.md#getImageById)

2. เขียนโค้ดโดยใช้ NestJS
3. Test API ด้วย Postman
4. Deploy โดยใช้ Docker ในการ Deploy 

### Database

<p align="center">

<img width="750" src="https://user-images.githubusercontent.com/56312673/152791444-0b705bb2-3525-400a-aae2-e12f6f70b7d2.png" >

</p>

- [MoodMent DBdiagram](https://dbdiagram.io/d/61f3afe285022f4ee5071a24)

Flow นี้มีการใช้ข้อมูลจากตาราง ดังนี้

* [USER Table](https://github.com/pengpal/moodment/blob/main/docs/wiki/DB-document.md#USER)
* [SERVICE_CENTER Table](https://github.com/pengpal/moodment/blob/main/docs/wiki/DB-document.md#SERVICE_CENTER)
* [IMAGE Table](https://github.com/pengpal/moodment/blob/main/docs/wiki/DB-document.md#happy_box) 


***
<a href="#top">Back to top</a>