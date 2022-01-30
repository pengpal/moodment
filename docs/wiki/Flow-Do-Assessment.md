> Do Assessment = ผู้ใช้สามารถทำแบบประเมินคัดกรองภาวะซึมเศร้าได้
## User Flow
<img width="1112" alt="Screen Shot 2565-01-23 at 21 58 38"  src="https://user-images.githubusercontent.com/56270434/151570772-efa17851-fd69-41a8-82d7-d53eabce4c33.jpg"/>

1. เมื่อ User เข้าใช้งานเว็บก็จะพบกับหน้า Main
2. Click Assessment Tab หรือ Link to Assessment จากหน้า Main เพื่อไปยังหน้าทำแบบประเมินต่าง ๆ (Assessment Page)
3. User เลือกแบบประเมินที่ต้องการทำ
4. หน้าเว็บจะแสดง Disclaimer เพื่อให้ผู้ใช้รับทราบและกดยืนยัน
5. User ทำแบบประเมินเสร็จเรียบร้อยและกดประเมินผล
6. หน้าเว็บแสดงผลการทำแบบประเมินแก่ User

## UI Flow
<img width="1112" alt="Screen Shot 2565-01-23 at 21 58 38"  src="https://user-images.githubusercontent.com/56270434/151572796-d6d7a78c-29be-423b-a2e5-c2109abdd159.jpg" >

## Acceptance Tests

[[View more Do Assessment Acceptance Tests|#]]

## Technical

### Frontend
<p align="center">
<img width="600" src="https://user-images.githubusercontent.com/27803084/151697491-134e80a9-6a2d-4caf-86fe-12f79958f7a5.svg">
</p>

<p align="center">
<img width="1200" src="https://user-images.githubusercontent.com/27803084/151697620-ff745ff1-bf07-4984-9442-72aa8e61f837.png">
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
* [IMAGE Table](https://github.com/pengpal/moodment/blob/main/docs/wiki/DB-document.md#happy_box)


***

<a href="#top">Back to top</a>