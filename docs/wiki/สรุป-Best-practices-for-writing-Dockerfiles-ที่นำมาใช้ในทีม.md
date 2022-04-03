## 1.  Use multi-stage builds
```
FROM node:lts-alpine AS builder
WORKDIR /usr/src/front-end
COPY package.json .
RUN yarn install
COPY . .
RUN ["yarn", "build"]

FROM nginx:1.14.2-alpine AS production
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=0 /usr/src/front-end/build /usr/share/nginx/html
CMD ["nginx", "-g", "daemon off;"]
```
มีการทำ Multi-stages builds โดยแบ่ง Dockerfile เป็น 2 ส่วน คือ ส่วนสำหรับ Build และ ส่วนที่คัดลอกไฟล์ที่ Build นั้นไปใช้งาน

## 2.  Exclude with .dockerignore
เพื่อให้ไฟล์ที่ไม่เกี่ยวข้อง หรือไฟล์ที่มีขนาดใหญ่ จะไม่ต้องเสียเวลาอ่านเข้าไปใน context ซึ่งจะทำให้สร้าง image ได้เร็วขึ้น และไม่นำไฟล์ที่ไม่จำเป็นที่ต้อง run ขึ้นไป