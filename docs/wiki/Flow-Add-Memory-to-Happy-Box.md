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

### Backend

1. Design API

   * Main Page
     * [getProfile](https://github.com/pengpal/moodment/blob/main/docs/wiki/API-document.md#getprofile)
   * Profile Page
     * [getProfile](https://github.com/pengpal/moodment/blob/main/docs/wiki/API-document.md#getprofile)
     * [getHappyBox](https://github.com/pengpal/moodment/blob/main/docs/wiki/API-document.md#getHappyBox)
     * [createHappyBox](https://github.com/pengpal/moodment/blob/main/docs/wiki/API-document.md#createHappyBox)

2. เขียนโค้ดโดยใช้ NestJS
3. Test API ด้วย Postman
4. Deploy โดยใช้ Docker ในการ Deploy

### Database

***

<a href="#top">Back to top</a>