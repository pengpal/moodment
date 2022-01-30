> Delete Favorite Service Center = ผู้ใช้สามารถลบสถานที่ให้บริการด้านสุขภาพจิต (Service Center)
## User Flow
<img width="1112" alt="Screen Shot 2565-01-23 at 21 58 38" src="https://user-images.githubusercontent.com/56270434/151577949-57423558-5ff5-49df-946b-82e5382ddecb.jpg">

1. ผู้ใช้ที่เข้าสู่ระบบแล้ว คลิก Service Center Tab จากหน้า Main page เพื่อเข้าสู่หน้า Service center
2. คลิกเลือก Service center ที่เป็นรายการที่ชื่นชอบ (Favorite) ที่ต้องการลบออกจาก รายการที่ชื่นชอบ (Favorite) 
3. คลิก Favorite button เพื่อทำการลบบันทึก (Unfavorite) Service center นั้นจาก รายการที่ชื่อชอบ (Favorite) 

## UI Flow
<img width="1112" alt="Screen Shot 2565-01-23 at 21 58 38" src="https://user-images.githubusercontent.com/56270434/151578923-9e019a04-14a6-4a8e-939f-ee19c1dd1e78.jpg" >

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
     * [deleteFavoriteById](https://github.com/pengpal/moodment/blob/main/docs/wiki/API-document.md#deleteFavoriteById)
   * Detail Service Center Page
     * [getServiceCenterById](https://github.com/pengpal/moodment/blob/main/docs/wiki/API-document.md#getServiceCenterById)
     * [getReviewByServiceCenterId](https://github.com/pengpal/moodment/blob/main/docs/wiki/API-document.md#getReviewByServiceCenterId)
     * [deleteFavoriteById](https://github.com/pengpal/moodment/blob/main/docs/wiki/API-document.md#deleteFavoriteById)

2. เขียนโค้ดโดยใช้ NestJS
3. Test API ด้วย Postman
4. Deploy โดยใช้ Docker ในการ Deploy

### Database

***
<a href="#top">Back to top</a>