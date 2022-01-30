> View Favorite Service Center = ผู้ใช้สามารถดูสถานที่ให้บริการด้านสุขภาพจิต (Service Center) ที่บันทึกไว้ในรายที่ชื่อชอบ (Favorite) ได้
## User Flow
<img width="1112" alt="Screen Shot 2565-01-23 at 21 58 38" src="https://user-images.githubusercontent.com/56270434/151563821-43508a6e-5bb9-4d31-8c17-628053a5b70f.jpg" >


มีวิธีเข้าดูสถานที่ให้บริการด้านสุขภาพจิต (Service Center) ที่บันทึกไว้ในรายที่ชื่อชอบ 2 วิธี

`เข้าดูจากหน้า User Profile`
1. ผู้ใช้ที่ทำการเข้าสู่ระบบแล้ว เข้าใช้งานเว็บก็จะพบกับหน้า Main
2. คลิก User tab จากหน้า Main เพื่อไปที่หน้า User Profile
3. ในหน้า User Profile คลิก Favorite tab เพื่อเข้าสู่หน้า Favorite
4. ในหน้า Favorite จากแสดงรายการของ Service Center ที่ชื่อชอบของผู้ใช้ที่ได้ทำการบันทึกไว้

`เข้าดูจากการ Filter Favorite`
1. ผู้ใช้ที่ทำการเข้าสู่ระบบแล้ว เข้าใช้งานเว็บก็จะพบกับหน้า Main
2. คลิก Service Center Tab เพื่อเข้าสู่หน้า Service Center Page
3. คลิกเลือก Filter Favorite เพื่อทำการเลือกดูแค่รายการที่ Service Center ที่บันทึกไว้

## UI Flow
<img width="1112" alt="Screen Shot 2565-01-23 at 21 58 38"  src="https://user-images.githubusercontent.com/56270434/151564846-c9559f3f-42a8-425b-b4c8-f61a98497705.jpg" >

## Acceptance Tests

[[View more Favorite Service Center Acceptance Tests|#]]

## Technical

### Frontend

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

2. เขียนโค้ดโดยใช้ NestJS
3. Test API ด้วย Postman
4. Deploy โดยใช้ Docker ในการ Deploy

### Database

***
<a href="#top">Back to top</a>