> Filter Service Center = ผู้ใช้สามารถ filter รูปแบบการให้บริการ (online/onsite)

## User Flow
<img width="1112" alt="Screen Shot 2565-01-23 at 17 14 00" src="https://user-images.githubusercontent.com/56270434/151557862-5a332513-8944-4016-ad95-29a536fc9072.jpg">

1. เมื่อ User เข้าใช้งานเว็บก็จะพบกับหน้า Main
2. Click Service Center Tab หรือ Link to Service Center จากหน้า Main เพื่อไปยังหน้าสถานที่ให้บริการด้านสุขภาพจิต (Service Center)
3. User กด checkbox เพื่อเลือกรูปแบบการให้บริการ
4. หน้าเว็บจะแสดงข้อมูลรายชื่อสถานที่ให้บริการด้านสุขภาพจิตตามรูปแบบที่เลือก

## UI Flow
<img width="1112" alt="Screen Shot 2565-01-23 at 17 10 05" src="https://user-images.githubusercontent.com/56270434/151558466-843891c9-e2c4-4e88-8d91-9c407486ce03.jpg">

## Acceptance Tests

[[View more Filter Service Center Acceptance Tests|#]]

## Technical

### Frontend

### Backend

1. Design API

   * Main Page
     * [getProfile](https://github.com/pengpal/moodment/blob/main/docs/wiki/API-document.md#getprofile)
   * Service Center Page
     * [getAllServiceCenter](https://github.com/pengpal/moodment/blob/main/docs/wiki/API-document.md#getAllServiceCenter)
2. เขียนโค้ดโดยใช้ NestJS
3. Test API ด้วย Postman
4. Deploy โดยใช้ Docker ในการ Deploy

### Database

***

<a href="#top">Back to top</a>