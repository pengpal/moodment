> Add Review = ผู้ใช้สามารถเพิ่ม Review ในสถานที่ให้บริการด้านสุขภาพจิต (Service Center) ได้
## User Flow
<img width="1112" alt="Screen Shot 2565-01-23 at 21 58 38"  src="https://user-images.githubusercontent.com/56270434/151565411-222d43a1-fb86-4ef2-ab47-5becf06baa66.jpg" >

1. เมื่อ User เข้าใช้งานเว็บก็จะพบกับหน้า Main
2. Click tab Service Center จากหน้า Main จากนั้นจะเข้าสู่หน้าสถานที่ให้บริการด้านสุขภาพจิต (Service Center)
3. Click สถานที่ให้บริการด้านสุขภาพจิต (Service Center) ที่สนใจ จากนั้นจะเข้าสู่หน้าสถานที่ให้บริการด้านสุขภาพจิต (Service Center) ที่มีข้อมูลรายละเอียดต่าง ๆ
4. Click ตรงช่องที่มีไว้ให้สำหรับ Review จากนั้นก็พิมพ์ข้อความที่ต้องการลงไป
5. Click ปุ่ม Send เพื่อเพิ่ม Review ในสถานที่ให้บริการด้านสุขภาพจิต (Service Center)

## UI Flow
<img width="1112" alt="Screen Shot 2565-01-23 at 21 58 38"  src="https://user-images.githubusercontent.com/56270434/151565811-91a89800-386b-4f76-a8cf-73e1f33d0b78.jpg">

## Acceptance Tests

[[View more Add Review Acceptance Tests|#]]

## Technical

### Frontend
<p align="center">
<img width="600" src="https://user-images.githubusercontent.com/27803084/151696209-24d652a2-56f6-4429-be94-adb6ad858195.svg">
</p>

<p align="center">
<img width="1200" src="https://user-images.githubusercontent.com/27803084/151696324-81182d28-05a3-4bdc-b8ff-6e969701a0d6.png">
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
   * Detail Service Center Page
     * [getServiceCenterById](https://github.com/pengpal/moodment/blob/main/docs/wiki/API-document.md#getServiceCenterById)
     * [getReviewByServiceCenterId](https://github.com/pengpal/moodment/blob/main/docs/wiki/API-document.md#getReviewByServiceCenterId)
     * [createReview](https://github.com/pengpal/moodment/blob/main/docs/wiki/API-document.md#createReview)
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