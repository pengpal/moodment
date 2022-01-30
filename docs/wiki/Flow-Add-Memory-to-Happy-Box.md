> Add Memory to Happy Box = อัปโหลดรูปภาพในพื้นที่สำหรับเก็บรูป/ความทรงจำที่มีความหมายของผู้ใช้

## User Flow
<img width="1112" alt="Screen Shot 2565-01-23 at 21 58 38"  src="https://user-images.githubusercontent.com/56270434/151573600-fb550c21-8316-45e8-992f-a1811a03fbb1.jpg" >

1. เมื่อ User เข้าใช้งานเว็บก็จะพบกับหน้า Main
2. Click Profile tab เพื่อไปยังหน้าประวัติของผู้ใช้
3. User กดปุ่ม add happy เพื่อให้สามารถอัปโหลดรูปภาพได้
4. User อัปโหลดรูปภาพ
5. หน้าเว็บแสดง happy box แบบที่มีรูปภาพใหม่เพิ่มเข้าไปเรียบร้อย

## UI Flow
<img width="1112" alt="Screen Shot 2565-01-23 at 21 58 38"  src="https://user-images.githubusercontent.com/56270434/151574274-e8e27a38-627d-44af-902a-ea0fddef05b0.jpg">

## Acceptance Tests

[[View more Add Memory to Happy Box Acceptance Tests | #]]

## Technical

### Frontend
<p align="center">
<img width="600" src="https://user-images.githubusercontent.com/27803084/151697310-bae9f088-f1a7-436f-864f-320aa0aa510b.svg">
</p>

<p align="center">
<img width="1200" src="https://user-images.githubusercontent.com/27803084/151697439-937ce661-8b4e-4bf3-a3f8-0e0c237dc53c.png">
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
     * [getImageById](https://github.com/pengpal/moodment/blob/main/docs/wiki/API-document.md#getImageById)
   * Profile Page
     * [getProfile](https://github.com/pengpal/moodment/blob/main/docs/wiki/API-document.md#getprofile)
     * [getHappyBox](https://github.com/pengpal/moodment/blob/main/docs/wiki/API-document.md#getHappyBox)
     * [createHappyBox](https://github.com/pengpal/moodment/blob/main/docs/wiki/API-document.md#createHappyBox)
     * [getImageById](https://github.com/pengpal/moodment/blob/main/docs/wiki/API-document.md#getImageById)
     * [uploadImage](https://github.com/pengpal/moodment/blob/main/docs/wiki/API-document.md#uploadImage)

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
* [HAPPY_BOX Table](https://github.com/pengpal/moodment/blob/main/docs/wiki/DB-document.md#happy_box
)
* [IMAGE Table](https://github.com/pengpal/moodment/blob/main/docs/wiki/DB-document.md#happy_box) 
***
<a href="#top">Back to top</a>