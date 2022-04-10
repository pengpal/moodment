## Docker image

> เลขเวอร์ชั่นจะใส่ผ่าน tags ของ Docker image ใช้รูปแบบ Semantic Version ซึ่งสมาชิกในทีมจะเป็นคนกำหนด จะอยู่ในรูปของ `X.X.X`

รูปแบบ `x.x.x` ตัวอย่างเช่น `1.2.3`
* **Major** (**`Major.x.x`** อยู่หน้าสุด) เช่น `1` ในตัวอย่าง คือ เลขจะมีการอัพเดทเมื่อมีการเปลี่ยนแปลงครั้งใหญ่ เช่น เพิ่มความสามารถ (feature) ขนาดใหญ่ หรือเปลี่ยนเครื่องมือ
* **Minor** (**`x.Minor.x`** อยู่ตรงกลางระหว่างจุดตัวแรกและตัวที่สอง) เช่น `2` ในตัวอย่าง คือ เลขจะมีการอัพเดทเมื่อมีการเพิ่มความสามารถ (feature) เล็กน้อยที่ไม่กระทบของเดิมที่มีอยู่
* **Patch** (**`x.x.Patch`** อยู่หลังสุด) เช่น `3` ในตัวอย่าง คือ เลขจะมีการอัพเดทเมื่อมีการแก้ไขข้อผิดพลาดของระบบ

## Implementation

```
version: '3.8'

services:
    back_end:
        image: psppx/team-14-backend:1.0.0
        build:
            context: ./back-end
            target: production
            dockerfile: ./Dockerfile
    front_end:
        image: psppx/team-14-frontend:1.0.1
        build:
            context: ./front-end
            target: production
            dockerfile: ./Dockerfile
```
### Backend

```
image: psppx/team-14-backend:1.0.0
```
* ระบุ image ที่ต้องการเรียกใช้จาก Docker Registry

```
build:
     context: ./back-end
     target: production
     dockerfile: ./Dockerfile
```
* ระบุ path และ file ที่ต้องการให้ build

### Fromtend

```
image: psppx/team-14-frontend:1.0.1
```
* ระบุ image ที่ต้องการเรียกใช้จาก Docker Registry

```
build:
     context: ./front-end
     target: production
     dockerfile: ./Dockerfile
```
* ระบุ path และ file ที่ต้องการให้ build
