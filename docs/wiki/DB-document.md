## Database

> PostgreSQL

<p align="center">

![MoodMent](https://user-images.githubusercontent.com/56394181/152774841-d4c991bd-5a5e-4804-9989-4af1ddf22887.png)

</p>

- [MoodMent DBdiagram](https://dbdiagram.io/d/61f3afe285022f4ee5071a24)

| Table Name     | description                                                        |
| -------------- | ------------------------------------------------------------------ |
| user           | เก็บข้อมูลผู้ใช้                                                   |
| service_center | เก็บข้อมูลสถานที่ให้บริการด้านสุขภาพจิต                            |
| review         | เก็บข้อมูลความคิดเห็นเกี่ยวกับสถานที่ให้บริการด้านสุขภาพจิต        |
| favorite       | เก็บข้อมูลสถานที่ให้บริการด้านสุขภาพจิตที่ผู้ใช้แต่ละคนกด favorite |
| happy_box      | เก็บข้อมูลที่ผู้ใช้แต่ละคนใส่ลงใน happy-box                        |
| image          | เก็บข้อมูลรูปภาพทั้งหมดของระบบ                                     |

## USER

> ตารางสำหรับเก็บข้อมูลผู้ใช้

| name             | type         | description                                 |
| ---------------- | ------------ | ------------------------------------------- |
| id               | uuid         | PK                                          |
| profile_image_id | uuid         | FK, refers to id of Table IMAGE, รูปโปรไฟล์ |
| cover_image_id   | uuid         | FK, refers to id of Table IMAGE, รูปปก      |
| name             | varchar(255) | ชื่อจริง                                    |
| email            | varchar(255) | email                                       |
| username         | varchar(255) | ชื่อผู้ใช้                                  |
| password         | text         | รหัสผ่าน [hashed]                           |
| bio              | text         | คำอธิบาย/ประวัติส่วนตัวของผู้ใช้            |

## SERVICE_CENTER

> ตารางสำหรับเก็บข้อมูลสถานที่ให้บริการด้านสุขภาพจิต

| name         | type                         | description                                                       |
| ------------ | ---------------------------- | ----------------------------------------------------------------- |
| id           | uuid                         | PK                                                                |
| image_id     | uuid                         | FK, refers to id of Table IMAGE, รูปสถานที่ให้บริการด้านสุขภาพจิต |
| name         | varchar(255)                 | ชื่อสถานที่                                                       |
| description  | text                         | คำอธิบายสถานที่                                                   |
| address      | text                         | ที่อยู่                                                           |
| province     | varchar(255)                 | จังหวัด                                                           |
| type         | ENUM (BOTH, OFFLINE, ONLINE) | ประเภทการให้บริการ (ออนไลน์/ออฟไลน์/ทั้งสองอย่าง)                 |
| website      | text                         | url website                                                       |
| facebook     | text                         | url facebook                                                      |
| phone        | varchar(255)                 | เบอร์สำหรับติดต่อ                                                 |
| email        | varchar(255)                 | email สำหรับติดต่อ                                                |
| office_hours | varchar(255)                 | เวลาทำการ                                                         |
| cost         | varchar(255)                 | ค่าใช้จ่ายในการเข้ารับบริการ                                      |
| latitude     | double                       | พิกัดลองจิจูดของสถานที่                                           |
| longitude    | double                       | พิกัดละติจูดของสถานที่                                            |

## REVIEW

> ตารางสำหรับเก็บข้อมูลความคิดเห็นเกี่ยวกับสถานที่ให้บริการด้านสุขภาพจิต

| name              | type | description                                                                        |
| ----------------- | ---- | ---------------------------------------------------------------------------------- |
| id                | uuid | PK                                                                                 |
| service_center_id | uuid | FK, refers to id of Table SERVICE_CENTER, สถานที่ให้บริการด้านสุขภาพจิตที่ถูกรีวิว |
| user_id           | uuid | FK, refers to id of Table USER, ผู้ใช้ที่เขียนรีวิว                                |
| content           | text | เนื้อหาที่ผู้ใช้เขียนรีวิว                                                         |

## FAVORITE

> ตารางสำหรับเก็บข้อมูลสถานที่ให้บริการด้านสุขภาพจิตที่ผู้ใช้แต่ละคนกด favorite

| name              | type | description                                                                              |
| ----------------- | ---- | ---------------------------------------------------------------------------------------- |
| id                | uuid | PK                                                                                       |
| service_center_id | uuid | FK, refers to id of Table SERVICE_CENTER, สถานที่ให้บริการด้านสุขภาพจิตที่ถูกกด favorite |
| user_id           | uuid | FK, refers to id of Table USER, ผู้ใช้ที่กด favorite                                     |

## HAPPY_BOX

> ตารางสำหรับเก็บข้อมูลที่ผู้ใช้แต่ละคนใส่ลงใน happy-box

| name     | type | description                                                     |
| -------- | ---- | --------------------------------------------------------------- |
| id       | uuid | PK                                                              |
| user_id  | uuid | FK, refers to id of Table USER, ผู้ใช้ที่อัพโหลดรูปลง happy-box |
| image_id | uuid | FK, refers to id of Table IMAGE, รูปที่ถูกอัพโหลดลง happy-box   |

## IMAGE

> ตารางสำหรับเก็บข้อมูลรูปภาพทั้งหมดของระบบ

| name  | type  | description          |
| ----- | ----- | -------------------- |
| id    | uuid  | PK                   |
| image | bytea | image in bytes array |

---

<a href="#top">Back to top</a>
