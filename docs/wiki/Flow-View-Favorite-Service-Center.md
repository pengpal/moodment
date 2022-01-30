> View Favorite Service Center = ผู้ใช้สามารถดูสถานที่ให้บริการด้านสุขภาพจิต (Service Center) ที่บันทึกไว้ในรายที่ชื่อชอบ (Favorite) ได้
## User Flow
<img width="1112" alt="Screen Shot 2565-01-23 at 21 58 38" src="https://user-images.githubusercontent.com/56270434/151563821-43508a6e-5bb9-4d31-8c17-628053a5b70f.jpg" >


มีวิธีเข้าดูสถานที่ให้บริการด้านสุขภาพจิต (Service Center) ที่บันทึกไว้ในรายที่ชื่อชอบ 2 วิธี

`เข้าดูจากหน้า User Profile`
1. เมื่อ User เข้าใช้งานเว็บก็จะพบกับหน้า Main
2. Click Profile tab เพื่อไปยังหน้าประวัติของผู้ใช้
3. Click Favorite tab เพื่อเข้าสู่หน้า Favorite
4. ในหน้า Favorite จากแสดงรายการของ Service Center ที่ชื่อชอบของผู้ใช้ที่ได้ทำการบันทึกไว้

`เข้าดูจากการ Filter Favorite`
1. เมื่อ User เข้าใช้งานเว็บก็จะพบกับหน้า Main
2. Click Service Center Tab หรือ Link to Service Center จากหน้า Main เพื่อไปยังหน้าสถานที่ให้บริการด้านสุขภาพจิต (Service Center)
3. คลิกเลือก Filter Favorite เพื่อทำการเลือกดูแค่รายการที่ Service Center ที่บันทึกไว้

## UI Flow
<img width="1112" alt="Screen Shot 2565-01-23 at 21 58 38"  src="https://user-images.githubusercontent.com/56270434/151564846-c9559f3f-42a8-425b-b4c8-f61a98497705.jpg" >

## Acceptance Tests

[[View more Favorite Service Center Acceptance Tests|#]]

## Technical

### Frontend
<p align="center">
<img width="600" src="https://user-images.githubusercontent.com/56270434/151692973-66c00450-4b86-4020-b992-5e200eb47818.svg">
</p>

<p align="center">
<img width="1200" src="https://user-images.githubusercontent.com/56270434/151693478-625dfc86-b1e9-4c01-8d49-6ac1ad983634.jpg">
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
   * Profile Page
     * [getProfile](https://github.com/pengpal/moodment/blob/main/docs/wiki/API-document.md#getprofile)
     * [getFavoriteByUserId](https://github.com/pengpal/moodment/blob/main/docs/wiki/API-document.md#getFavoriteByUserId)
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
* [FAVORITE Table](https://github.com/pengpal/moodment/blob/main/docs/wiki/DB-document.md#favorite)
* [IMAGE Table](https://github.com/pengpal/moodment/blob/main/docs/wiki/DB-document.md#happy_box)



***
<a href="#top">Back to top</a>