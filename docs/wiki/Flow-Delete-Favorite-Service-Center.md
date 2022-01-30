> Delete Favorite Service Center = ผู้ใช้สามารถลบสถานที่ให้บริการด้านสุขภาพจิต (Service Center)
## User Flow
<img width="1112" alt="Screen Shot 2565-01-23 at 21 58 38" src="https://user-images.githubusercontent.com/56270434/151577949-57423558-5ff5-49df-946b-82e5382ddecb.jpg">

1. เมื่อ User เข้าใช้งานเว็บก็จะพบกับหน้า Main 
2. Click Service Center Tab หรือ Link to Service Center จากหน้า Main เพื่อไปยังหน้าสถานที่ให้บริการด้านสุขภาพจิต (Service Center)
3. คลิกเลือก Service Center ที่เป็นรายการที่ชื่นชอบ (Favorite) ที่ต้องการลบออกจาก รายการที่ชื่นชอบ (Favorite) 
4. คลิก Favorite button เพื่อทำการลบบันทึก (Unfavorite) Service center นั้นจาก รายการที่ชื่อชอบ (Favorite) 

## UI Flow
<img width="1112" alt="Screen Shot 2565-01-23 at 21 58 38" src="https://user-images.githubusercontent.com/56270434/151578923-9e019a04-14a6-4a8e-939f-ee19c1dd1e78.jpg" >

## Acceptance Tests
[[View more Add or Delete Favorite Service Center Acceptance Tests|#]]

## Technical

### Frontend
<p align="center">
<img width="600" src="https://user-images.githubusercontent.com/56270434/151693817-662c5e68-9d77-47dc-acc7-96bc10fdd39c.svg">
</p>

<p align="center">
<img width="1200" src="https://user-images.githubusercontent.com/56313629/151673641-2f499686-c6be-44c1-981e-0fb8683b90b8.jpg">
</p>

- [Ui For Frontend](https://miro.com/app/board/uXjVOR9ysJU=/)

1. Design 
2. เขียนโค้ดโดยใช้ React โดยเริ่มจากการสร้าง Component ที่จำเป็นและวาง Route ของแต่ละหน้า จากนั้นจึง Implement แต่ละหน้าตาม User Flow
3. Test ใช้ Acceptance Test ในการตรวจสอบการทำงานของ Website ว่าตรงกับ Business Logic ของโปรเจคหรือไม่
4. Deploy โดยใช้ Docker ในการ Deploy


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
   * All Page
     * [getImageById](https://github.com/pengpal/moodment/blob/main/docs/wiki/API-document.md#getImageById)

2. เขียนโค้ดโดยใช้ NestJS
3. Test API ด้วย Postman
4. Deploy โดยใช้ Docker ในการ Deploy

### Database


<p align="center">

<img width="750" src="https://user-images.githubusercontent.com/56394181/151676196-09323159-d5af-45e0-b3cf-f2915d5c943a.png" >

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