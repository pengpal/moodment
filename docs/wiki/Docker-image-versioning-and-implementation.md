## Docker image

> เลขเวอร์ชั่นจะใส่ผ่าน tags ของ Docker image ใช้รูปแบบ Semantic Version ซึ่งสมาชิกในทีมจะเป็นคนกำหนด จะอยู่ในรูปของ `X.X.X`

รูปแบบ `x.x.x` ตัวอย่างเช่น `1.2.3`
* **Major** (**`Major.x.x`** อยู่หน้าสุด) เช่น `1` ในตัวอย่าง คือ เลขจะมีการอัพเดทเมื่อมีการเปลี่ยนแปลงครั้งใหญ่ เช่น เพิ่มความสามารถ (feature) ขนาดใหญ่ หรือเปลี่ยนเครื่องมือ
* **Minor** (**`x.Minor.x`** อยู่ตรงกลางระหว่างจุดตัวแรกและตัวที่สอง) เช่น `2` ในตัวอย่าง คือ เลขจะมีการอัพเดทเมื่อมีการเพิ่มความสามารถ (feature) เล็กน้อยที่ไม่กระทบของเดิมที่มีอยู่
* **Patch** (**`x.x.Patch`** อยู่หลังสุด) เช่น `3` ในตัวอย่าง คือ เลขจะมีการอัพเดทเมื่อมีการแก้ไขข้อผิดพลาดของระบบ

## Implementation

#### docker-compose-build.yaml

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

### Frontend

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


***


#### docker-compose-deploy.yaml

```
version: '3.8'

services:
    back_end:
        image: psppx/team-14-backend:1.0.0
        ports:
            - 4141:3000
        environment:
            - PORT=3000
            - MODE=DEV
            - POSTGRES_HOST=localhost
            - POSTGRES_PORT=5432
            - POSTGRES_USER=postgres
            - POSTGRES_PASSWORD=change-me
            - POSTGRES_DATABASE=dev_moodment
            - POSTGRES_SYNC="false"
            - POSTGRES_DROP_SCHEMA="false"
            - JWT_SECRET="change-me"
            - JWT_ACCESS_TOKEN_LIFE="1d"
            - JWT_REFRESH_TOKEN_LIFE="30d"
            - BCRYPT_SALT_ROUNDS=8
    front_end:
        image: psppx/team-14-frontend:1.0.1
        ports:
            - 1414:80
```
### Backend

```
image: psppx/team-14-backend:1.0.0
```
* ระบุ image ที่ต้องการเรียกใช้จาก Docker Registry

```
ports:
    - 4141:3000
```
* เป็นการทำ port mapping ระหว่าง host กับ container

```
environment:
    - PORT=3000
    - MODE=DEV
    - POSTGRES_HOST=localhost
    - POSTGRES_PORT=5432
    - POSTGRES_USER=postgres
    - POSTGRES_PASSWORD=change-me
    - POSTGRES_DATABASE=dev_moodment
    - POSTGRES_SYNC="false"
    - POSTGRES_DROP_SCHEMA="false"
    - JWT_SECRET="change-me"
    - JWT_ACCESS_TOKEN_LIFE="1d"
    - JWT_REFRESH_TOKEN_LIFE="30d"
    - BCRYPT_SALT_ROUNDS=8
```
* เป็นการประกาศ Environment Variable ที่จำเป็น

### Frontend

```
image: psppx/team-14-frontend:1.0.1
```
* ระบุ image ที่ต้องการเรียกใช้จาก Docker Registry

```
ports:
    - 1414:3000
```
* เป็นการทำ port mapping ระหว่าง host กับ container

***
## Implementation Steps

1. ทำการ Build Image
```
docker-compose -f ./docker-compose-build.yaml build
```
2. ทำการ Push Image
```
docker-compose -f ./docker-compose-build.yaml push
```
3. Log in เข้าเครื่อง Server

4. สร้างโฟลเดอร์สำหรับเก็บไฟล์ docker-compose-deploy.yaml

5. Pull
```
docker-compose -f docker-compose-deploy.yaml pull
```
6. Deploy
```
docker-compose -f docker-compose-deploy.yaml up -d
```