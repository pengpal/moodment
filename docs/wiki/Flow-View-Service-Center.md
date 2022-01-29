> View Service Center = ผู้ใช้สามารถดูสถานที่ให้บริการด้านสุขภาพจิตของแต่ละแห่ง

## User Flow
<img width="1112" alt="Screen Shot 2565-01-23 at 21 58 38" src="https://user-images.githubusercontent.com/56270434/151554594-046833f8-3f8a-46bf-b07d-01f675c6f921.jpg">

1. เมื่อ User เข้าใช้งานเว็บก็จะพบกับหน้า Main
2. Click Service Center Tab หรือ Link to Service Center จากหน้า Main เพื่อไปยังหน้าสถานที่ให้บริการด้านสุขภาพจิต (Service Center)
3. User จะต้องเลือกสภานที่บริการ เพื่อที่จะเข้าไปดูรายละเอียดของ สถานที่บริการนั้นๆ
4. เมื่อ User กดเลือกแล้ว ตัวเว็บไซต์ ก็จะนำพาไปยังหน้า รายละเอียดของสถานที่บริการ

## UI Flow
<img width="1112" alt="Screen Shot 2565-01-23 at 21 57 50" src="https://user-images.githubusercontent.com/56270434/151556222-30aa5bf3-19d9-4ebd-8694-2ecc505ab1b1.jpg">

## Acceptance Tests

[[View more Service Center Acceptance Tests | #]]

## Technical

### Frontend

### Backend
* Main Page
  * getProfile
    * endpoint
    ```
    GET /profile
    ```
    * request `Bearier token`
    * response
    ```
    {
       "id": "67bdf890-21b6-4468-bf03-f70e42ad85c7",
       "profile_image_id" : "ebc060b8-f3ea-4d8c-962a-f748911029e8",
       "cover_image_id" : "fe60c0fd-7acd-425c-bf9c-afd3167eaec9",
       "name" : "Maggie Navarro",
       "email" : "orci.ut@yahoo.com",
       "username" : "mggnvrr",
       "bio" : "semper. Nam tempor diam dictum sapien. Aenean massa. Integer vitae"
    }
    ```
* Service Center Page
* Service Center Info Page

### Database

***
<a href="#top">Back to top</a>