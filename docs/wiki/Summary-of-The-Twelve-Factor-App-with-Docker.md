# The Twelve-Factor App with Docker

### 1. Codebase

หนึ่งแอปพลิเคชัน หนึ่ง Codebase และใช้สำหรับ Deployment หลาย ๆ ครั้ง และใช้ Git Versioning สำหรับการจัดการ Source Code

### 2. Dependencies

ต้องมีการแยก Dependencies ออกจาก Source Code และระบุเวอร์ชันที่ใช้อย่างชัดเจน เช่น

### Frontend


#### package.json

```
"dependencies": {
    "@babel/plugin-proposal-private-property-in-object": "^7.16.7",
    "@cypress/instrument-cra": "^1.4.0",
    "@emotion/react": "^11.8.2",
    "@emotion/styled": "^11.8.1",
    "@mui/icons-material": "^5.3.1",
    "@mui/material": "^5.5.3",
    "@testing-library/jest-dom": "^5.14.1",
    "@testing-library/react": "^12.0.0",
    "@testing-library/user-event": "^13.2.1",
    "axios": "^0.25.0",
    "enzyme": "^3.11.0",
    "enzyme-adapter-react-16": "^1.15.6",
    "http-server": "^14.1.0",
    "react": "^17.0.2",
    "react-dom": "^17.0.2",
    "react-router-dom": "^6.2.1",
    "react-scripts": "5.0.0",
    "sass": "^1.49.7",
    "web-vitals": "^2.1.0"
  },
```
### Backend

#### package.json

```
"dependencies": {
    "@nestjs/common": "^8.0.0",
    "@nestjs/core": "^8.0.0",
    "@nestjs/platform-express": "^8.0.0",
    "@nestjs/typeorm": "^8.0.3",
    "class-transformer": "^0.5.1",
    "class-validator": "^0.13.2",
    "dotenv": "^16.0.0",
    "geolib": "^3.3.3",
    "pg": "^8.7.3",
    "reflect-metadata": "^0.1.13",
    "rimraf": "^3.0.2",
    "rxjs": "^7.2.0",
    "typeorm": "^0.2.41"
  },
```


### 3. Configuration

Config ควรอยู่ในไฟล์ .env

### Backend

#### .env

```
PORT=3000
MODE=DEV

POSTGRES_HOST=localhost
POSTGRES_PORT=xxxx
POSTGRES_USER=xxxx
POSTGRES_PASSWORD=xxxx
POSTGRES_DATABASE=dev_xxxx
POSTGRES_SYNC="false"
POSTGRES_DROP_SCHEMA="false"

JWT_SECRET="xxxx"
JWT_ACCESS_TOKEN_LIFE="1d"
JWT_REFRESH_TOKEN_LIFE="30d"
BCRYPT_SALT_ROUNDS=8
```

### 4. External services

จัดการ External Service ให้เป็น External Resource ของแอปพลิเคชัน เพื่อให้เป็นการเชื่อมต่อแบบ loosely coupled และทำให้เปลี่ยน Service ได้อย่างสะดวก

* มีการใช้ Database เป็น PostgreSQL

### 5. Build / Release / Run

ขั้นตอนการ Build Release และ Run ควรจะแยกออกจากกันโดยชัดเจน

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
            - POSTGRES_PORT=xxxx
            - POSTGRES_USER=xxxx
            - POSTGRES_PASSWORD=xxxx
            - POSTGRES_DATABASE=dev_xxxx
            - POSTGRES_SYNC="false"
            - POSTGRES_DROP_SCHEMA="false"
            - JWT_SECRET="xxxx"
            - JWT_ACCESS_TOKEN_LIFE="1d"
            - JWT_REFRESH_TOKEN_LIFE="30d"
            - BCRYPT_SALT_ROUNDS=8
    front_end:
        image: psppx/team-14-frontend:1.0.1
        ports:
            - 1414:80
```

### 6. Processes

แต่ละ Process ของแอปพลิเคชันควรจะทำงานแบบ Stateless และข้อมูลที่จำเป็นจะต้องถูกเก็บใน stateful resources

### 7. Port binding

Host มีหน้าที่รับผิดชอบในการกำหนดเส้นทางของ Request ไปยังแอปพลิเคชันที่ถูกต้องผ่านการ Port Mapping

### Frontend

#### docker-compose-deploy.yaml

```
ports:
    - 14141:3000
```

### Backend

#### docker-compose-deploy.yaml

```
ports:
    - 4141:3000
```

### 8. Concurrency

แอปพลิเคชันสามารถแบ่งออกได้เป็น 3 Process

1. Web Server
2. Worker
3. Cron

และทั้ง 3 Process นี้จะต้องสามารถขยายขนาดได้ และสามารถมี Internal Multiplexing เป็นของตัวเอง

### 9. Disposability

แอปพลิเคชันจะต้องเริ่มต้นทำงานได้ไวและสามารถจบการทำงานได้อย่างสมบูรณ์แบบ ความหมายคือ Startup Time จะต้องเร็ว และมีการจัดการข้อมูลเรียบร้อยเมื่อมีการ Shutdown เมื่อเปิดแอปพลิเคชันขึ้นมาอีกครั้งจะต้องมั่นใจได้ว่างานที่ทำไว้ในครั้งล่าสุดจะต้องถูกบันทึกหรือไม่มีส่วนใดเสียหาย

### 10. Dev / Prod parity

Environment ของ Development และ Production แตกต่างกันน้อยที่สุด

### 11. Logs

แอปพลิเคชันไม่ควรจัดการ Log ลงเครื่องแต่ควรเขียนแบบ stdout / stderr

### 12. Admin Processes

Admin Processes ควรถูกมองว่าเป็นกระบวนการแบบ one -off process และจะต้องอยู่ในโค้ดชุดเดียวกันกับที่ใช้ในแอปพลิเคชันหรือเป็น Release เดียวกัน

