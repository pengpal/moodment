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

2. เขียนโค้ดโดยใช้ NestJS
3. Test API ด้วย Postman
4. Deploy โดยใช้ Docker ในการ Deploy

### Database

***
<a href="#top">Back to top</a>