# Frontend

<img src="https://user-images.githubusercontent.com/56313629/161435567-b0a593cc-fb13-4e79-8b58-ab74f0b1842f.PNG" />

#### `FROM node:lts-alpine AS builder`
 * เป็นคำสั่งเพื่อเรียกใช้ Base Image สำหรับงานที่ทำงานด้วย NodeJS จาก DockerHub ที่รันด้วย Alpine Linux long term support version

#### `WORKDIR /usr/src/front-end`
 * เป็นคำสั่งเพื่อกำหนด Work Directory เพื่อให้คำสั่งอื่น ๆ ที่จะทำการรันต่อจากนี้ถูกรันที่ Directory usr/src/front-end

#### `COPY package.json .`
 * เป็นคำสั่งเพื่อคัดลอกทุกอย่างที่อยู่ในไฟล์ package.json ไปยัง Work Directory

#### `RUN yarn install`
 * เป็นคำสั่งเพื่อให้รัน yarn install เพื่อติดตั้งสิ่งที่อยู่ในไฟล์ package.json ที่ถูกคัดลอกมาอยู่ใน Work Directory ที่ชื่อว่า front-end

#### `COPY . .`
 * เป็นคำสั่งเพื่อคัดลอกทุกไฟล์ไปยัง image ที่อยู่ในโฟลเดอร์ usr/src/front-end

#### `RUN ["yarn", "build"]`
 * เป็นคำสั่งเพื่อให้ build

#### `FROM nginx:1.14.2-alpine AS production`
 * เป็นคำสั่งเพื่อเรียกใช้ Base Image สำหรับงานที่ทำงานด้วย nginx จาก DockerHub ที่รันด้วย Alpine Linux version1.14.2

#### `COPY nginx.conf /etc/nginx/conf.d/default.conf`
 * เป็นคำสั่งเพื่อคัดลอกไฟล์ nginx config ไปยัง Destination Folder

#### `COPY --from=0 /usr/src/front-end/build /usr/share/nginx/html`
 * เป็นคำสั่งเพื่อคัดลอกไฟล์ที่เรา build ไว้แล้วมายัง image ที่สอง

#### `CMD ["nginx", "-g", "daemon off;"]`
 * เป็น Execute Command เพื่อใช้ nginx ในการรันโดยไม่ให้รันที่ Background

# Backend