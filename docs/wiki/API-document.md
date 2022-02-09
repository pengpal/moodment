## getProfile

### endpoint

```
GET /profile
```

### header

```
Authorization : Bearier token
```

### response

> 200 ok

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

## getAllServiceCenter

### endpoint

```
GET /service_center
GET /service_center?search='value'
```

### request [optional]

```
query string
search: คำที่ต้องการค้นหา
```

### response

> 200 ok

```
[
    {
        "id": "610fe902-ce32-4646-b971-efa53cf521b4",
        "image_id" : "39eaaa15-56c8-493f-b22b-354239d00436",
        "name" : "OOCA",
        "description" : "platform ปรึกษาจิตแพทย์ออนไลน์ ที่ช่วยให้คุณสามารถพูดคุยปัญหาคาใจกับจิตแพทย์และนักจิตวิทยาได้ผ่าน video call โดยเข้าใช้งานได้อย่างเป็นส่วนตัวและปลอดภัย ทุกที่ ทุกเวลา ผ่านคอมพิวเตอร์หรือโทรศัพท์มือถือของคุณ",
        "address" : "",
        "province" : "",
        "type" : "ONLINE",
        "website" : "https://www.ooca.co/",
        "facebook" : "https://www.facebook.com/oocaok/",
        "phone" : "",
        "email" : "",
        "office_hours" : "ทุกวัน 8.00 - 23.00 น.",
        "cost" : "1000 - 1500",
        "latitude": "13.7246709",
        "longitude": "100.7705002"
    }
]
```

## getServiceCenterById

### endpoint

```
GET /service_center/:id
```

### request

```
path parameter : id of service_center
```

### response

> 200 ok

```
{
    "id": "610fe902-ce32-4646-b971-efa53cf521b4",
    "image_id" : "39eaaa15-56c8-493f-b22b-354239d00436",
    "name" : "OOCA",
    "description" : "platform ปรึกษาจิตแพทย์ออนไลน์ ที่ช่วยให้คุณสามารถพูดคุยปัญหาคาใจกับจิตแพทย์และนักจิตวิทยาได้ผ่าน video call โดยเข้าใช้งานได้อย่างเป็นส่วนตัวและปลอดภัย ทุกที่ ทุกเวลา ผ่านคอมพิวเตอร์หรือโทรศัพท์มือถือของคุณ",
    "address" : "",
    "province" : "",
    "type" : "ONLINE",
    "website" : "https://www.ooca.co/",
    "facebook" : "https://www.facebook.com/oocaok/",
    "phone" : "",
    "email" : "",
    "office_hours" : "ทุกวัน 8.00 - 23.00 น.",
    "cost" : "1000 - 1500",
    "latitude": "13.7246709",
    "longitude": "100.7705002"
}
```

## getServiceCenterByLocation

### endpoint

```
GET /service_center/location?lat='value'&lon='value'
```

### request

```
query string
lat: พิกัดละติจูดของผู้ใช้
lon: พิกัดลองจิจูดของผู้ใช้
```

### response

> 200 ok

```
[
    {
        "id": "610fe902-ce32-4646-b971-efa53cf521b4",
        "image_id" : "39eaaa15-56c8-493f-b22b-354239d00436",
        "name" : "OOCA",
        "description" : "platform ปรึกษาจิตแพทย์ออนไลน์ ที่ช่วยให้คุณสามารถพูดคุยปัญหาคาใจกับจิตแพทย์และนักจิตวิทยาได้ผ่าน video call โดยเข้าใช้งานได้อย่างเป็นส่วนตัวและปลอดภัย ทุกที่ ทุกเวลา ผ่านคอมพิวเตอร์หรือโทรศัพท์มือถือของคุณ",
        "address" : "",
        "province" : "",
        "type" : "ONLINE",
        "website" : "https://www.ooca.co/",
        "facebook" : "https://www.facebook.com/oocaok/",
        "phone" : "",
        "email" : "",
        "office_hours" : "ทุกวัน 8.00 - 23.00 น.",
        "cost" : "1000 - 1500",
        "latitude": "13.7246709",
        "longitude": "100.7705002"
    }
]
```

## getReviewByServiceCenterId

### endpoint

```
GET /review/:service_center_id
```

### request

```
path parameter : id of service_center
```

### response

> 200 ok

```
[
    {
        "id" : "22ddf76d-be96-44c1-a6a1-76e2ec82ead1",
        "service_center_id" : "610fe902-ce32-4646-b971-efa53cf521b4",
        "content" : "คุณหมอน่ารักและเข้าใจเรามาก ส่วนเจ้าหน้าที่ส่วนอื่นๆก็ให้ความช่วยเหลือดีมากเลยค่ะ",
        "create_at": "2022-01-20 11:45:29.232551",
        "user" : {
            "id": "67bdf890-21b6-4468-bf03-f70e42ad85c7",
            "profile_image_id" : "ebc060b8-f3ea-4d8c-962a-f748911029e8",
            "cover_image_id" : "fe60c0fd-7acd-425c-bf9c-afd3167eaec9",
            "name" : "Maggie Navarro",
            "email" : "orci.ut@yahoo.com",
            "username" : "mggnvrr",
            "bio" : "semper. Nam tempor diam dictum sapien. Aenean massa. Integer vitae"
        }
    }
]
```

## createReview

### endpoint

```
POST /review
```

### header

```
Authorization : Bearier token
```

### request

```
body
{
    "service_center_id" : "610fe902-ce32-4646-b971-efa53cf521b4",
    "content" : "คุณหมอน่ารักและเข้าใจเรามาก ส่วนเจ้าหน้าที่ส่วนอื่นๆก็ให้ความช่วยเหลือดีมากเลยค่ะ"
}
```

### response

> 200 ok

```
{
	"id" : "c64g2re4-9c8a-4f42-e47b-e8dg3466d449"
}
```

## updateReviewById

### endpoint

```
PATCH /review/:id
```

### header

```
Authorization : Bearier token
```

### request

```
path parameter : id of review
body
{
    "content" : "คุณหมอน่ารักและเข้าใจเรามากๆ ดีมากๆค่ะ"
}
```

### response

> 200 ok

## deleteReviewById

### endpoint

```
DEL /review/:id
```

### header

```
Authorization : Bearier token
```

### request

```
path parameter : id of review
```

### response

> 200 ok

## getFavoriteByUserId

### endpoint

```
GET /favorite/:id
```

### header

```
Authorization : Bearier token
```

### response

> 200 ok

```
[
    {
        "id": "610fe902-ce32-4646-b971-efa53cf521b4",
        "image_id" : "39eaaa15-56c8-493f-b22b-354239d00436",
        "name" : "OOCA",
        "description" : "platform ปรึกษาจิตแพทย์ออนไลน์ ที่ช่วยให้คุณสามารถพูดคุยปัญหาคาใจกับจิตแพทย์และนักจิตวิทยาได้ผ่าน video call โดยเข้าใช้งานได้อย่างเป็นส่วนตัวและปลอดภัย ทุกที่ ทุกเวลา ผ่านคอมพิวเตอร์หรือโทรศัพท์มือถือของคุณ",
        "address" : "",
        "province" : "",
        "type" : "ONLINE",
        "website" : "https://www.ooca.co/",
        "facebook" : "https://www.facebook.com/oocaok/",
        "phone" : "",
        "email" : "",
        "office_hours" : "ทุกวัน 8.00 - 23.00 น.",
        "cost" : "1000 - 1500",
        "latitude": "13.7246709",
        "longitude": "100.7705002"
    }
]
```

## createFavorite

### endpoint

```
POST /favorite
```

### header

```
Authorization : Bearier token
```

### request

```
body
{
    "service_center_id" : "610fe902-ce32-4646-b971-efa53cf521b4"
}
```

### response

> 200 ok

```
{
	"id" : "bf42e51e-4e8e-43ec-b87c-acfa28c57c54"
}
```

## deleteFavoriteById

### endpoint

```
DEL /favorite/:id
```

### header

```
Authorization : Bearier token
```

### request

```
path parameter : id of favorite
```

### response

> 200 ok

## getHappyBox

### endpoint

```
GET /happy_box
```

### header

```
Authorization : Bearier token
```

### response

> 200 ok

```
[
    "92a7927b-e39d-40d8-8d70-06d4b7636d7d",
    "53e45439-e64d-4d1f-bdb3-a8a580daa294",
    "713bb7b7-0694-4507-83e0-705341f10672"
]
```

## createHappyBox

### endpoint

```
POST /happy_box
```

### header

```
Authorization : Bearier token
```

### request

```
body
{
	"image" : "713bb7b7-0694-4507-83e0-705341f10672"
}
```

### response

> 200 ok

```
{
	"id" : "bf42e51e-4e8e-43ec-b87c-acfa28c57c54"
}
```

## uploadImage

### endpoint

```
POST /upload
```

### header

```
Authorization : Bearier token
```

### request

> form-data

| KEY   | TYPE | VALUE     |
| ----- | ---- | --------- |
| image | file | 12345.jpg |

### response

> 200 ok

```
{
	"id" : "713bb7b7-0694-4507-83e0-705341f10672"
}
```

## getImageById

### endpoint

```
GET /image/:id
```

### header

```
Authorization : Bearier token
```

### request

```
path parameter : id of image
```

### response

> 200 ok

```
รูปภาพที่ต้องการ
```

---

<a href="#top">Back to top</a>
