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

### Backend

1. Design API

   * Main Page
     * [getProfile](https://github.com/pengpal/moodment/blob/main/docs/wiki/API-document.md#getprofile)

2. เขียนโค้ดโดยใช้ NestJS
3. Test API ด้วย Postman
4. Deploy โดยใช้ Docker ในการ Deploy

### Database

***

<a href="#top">Back to top</a>