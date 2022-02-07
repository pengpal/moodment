> View Service Center = ผู้ใช้สามารถดูสถานที่ให้บริการด้านสุขภาพจิตของแต่ละแห่ง

## User Flow
<img width="1112" alt="Screen Shot 2565-01-23 at 21 58 38" src="https://user-images.githubusercontent.com/56270434/151554594-046833f8-3f8a-46bf-b07d-01f675c6f921.jpg">

1. เมื่อ User เข้าใช้งานเว็บก็จะพบกับหน้า Main
2. Click Service Center Tab หรือ Link to Service Center จากหน้า Main เพื่อไปยังหน้าสถานที่ให้บริการด้านสุขภาพจิต (Service Center)
3. User จะต้องเลือกสถานที่บริการ เพื่อที่จะเข้าไปดูรายละเอียดของ สถานที่บริการนั้น ๆ
4. เมื่อ User กดเลือกแล้ว ตัวเว็บไซต์ก็จะนำพาไปยังหน้ารายละเอียดของสถานที่บริการ

## UI Flow
<img width="1112" alt="Screen Shot 2565-01-23 at 21 57 50" src="https://user-images.githubusercontent.com/56270434/152805302-d33aebae-87d3-4eac-932e-4a4279eaac4c.jpg">

## Acceptance Tests

[[View more Service Center Acceptance Tests | #]]

## Technical

### Frontend
<p align="center">
<img width="600" src="https://user-images.githubusercontent.com/56313629/151670462-69b2a430-f1bc-434a-b9fe-d756c8a8f14d.svg">
</p>

<p align="center">
<img width="1200" src="https://user-images.githubusercontent.com/56270434/152805292-2438dce6-1048-4c15-89dd-0fbc99d3f533.jpg">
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
        * [getAllServiceCenter](https://github.com/pengpal/moodment/blob/main/docs/wiki/API-document.md#getallservicecenter)
        * [getFavoriteByUserId](https://github.com/pengpal/moodment/blob/main/docs/wiki/API-document.md#getfavoritebyuserid)
    * Service Center Info Page
        * [getServiceCenterById](https://github.com/pengpal/moodment/blob/main/docs/wiki/API-document.md#getservicecenterbyid)
        * [getReviewByServiceCenterId](https://github.com/pengpal/moodment/blob/main/docs/wiki/API-document.md#getreviewbyservicecenterid)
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
* [REVIEW Table](https://github.com/pengpal/moodment/blob/main/docs/wiki/DB-document.md#review)
* [FAVORITE Table](https://github.com/pengpal/moodment/blob/main/docs/wiki/DB-document.md#favorite)
* [IMAGE Table](https://github.com/pengpal/moodment/blob/main/docs/wiki/DB-document.md#happy_box) 


***
<a href="#top">Back to top</a>