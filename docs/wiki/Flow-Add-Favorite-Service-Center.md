> Add Favorite Service Center = ผู้ใช้สามารถเพิ่มสถานที่ให้บริการด้านสุขภาพจิต (Service Center)
## User Flow
<img width="1112" alt="Screen Shot 2565-01-23 at 21 58 38" src="https://user-images.githubusercontent.com/56270434/151561394-8ea6d00e-f67e-4657-991e-0cc4379471d4.jpg">

1. ผู้ใช้ที่เข้าสู่ระบบแล้ว คลิก Service Center Tab จากหน้า Main page เพื่อเข้าสู่หน้า Service center
2. คลิกเลือกดู Service center ที่สนใจ
3. คลิก Favorite button เพื่อทำการบันทึก Service center นั้นลงใน Favorite 

## UI Flow
<img width="1112" alt="Screen Shot 2565-01-23 at 21 58 38" src="https://user-images.githubusercontent.com/56270434/151562468-134a8520-65d5-43eb-af16-245f22482f1a.jpg" >

## Acceptance Tests

[[View more Add or Delete Favorite Service Center Acceptance Tests|#]]

## Technical

### Frontend
<p align="center">
<img width="600" src="https://user-images.githubusercontent.com/56270434/151692579-0a137ecf-9663-41e1-8e69-637aa8734c11.svg">
</p>

<p align="center">
<img width="1200" src="https://user-images.githubusercontent.com/56313629/151673641-2f499686-c6be-44c1-981e-0fb8683b90b8.jpg">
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
     * [getFavoriteByUserId](https://github.com/pengpal/moodment/blob/main/docs/wiki/API-document.md#getFavoriteByUserId)
     * [createFavorite](https://github.com/pengpal/moodment/blob/main/docs/wiki/API-document.md#createFavorite)
   * Detail Service Center Page
     * [getServiceCenterById](https://github.com/pengpal/moodment/blob/main/docs/wiki/API-document.md#getServiceCenterById)
     * [getReviewByServiceCenterId](https://github.com/pengpal/moodment/blob/main/docs/wiki/API-document.md#getReviewByServiceCenterId)
     * [createFavorite](https://github.com/pengpal/moodment/blob/main/docs/wiki/API-document.md#createFavorite)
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
