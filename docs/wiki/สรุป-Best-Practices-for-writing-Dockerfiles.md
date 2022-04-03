# สรุป Best Practices for writing Dockerfiles 
Docker สร้าง image โดยอัตโนมัติโดยอ่าน instructions จาก Dockerfile ซึ่งเป็นไฟล์ข้อความที่มีคำสั่งในการสร้าง image

Dockerfile ยึดตามรูปแบบเฉพาะและชุดคำสั่งที่ได้จาก Dockerfile reference

```
# syntax=docker/dockerfile:1
FROM ubuntu:18.04
COPY . /app
RUN make /app
CMD python /app/app.py
```

แต่ละคำสั่งสร้าง 1 layer
* FROM สร้าง layer จาก `ubuntu:18.04` Docker image
* COPY เพิ่มไฟล์ Docker client’s จาก directory ปัจจุบันของคุณ
* RUN สร้าง application ของคุณด้วย `make`
* CMD ระบุ command ที่จะ run ภายใน container

# General guidelines and recommendations
## Create ephemeral containers
* image ที่กำหนดโดย Dockerfile ควรสร้างคอนเทนเนอร์ที่สามารถหยุดและลบได้ จากนั้นสร้างใหม่และแทนที่ด้วยการตั้งค่าและการกำหนดค่าขั้นต่ำที่แน่นอน

## Understand build context
* เมื่อใช้คำสั่ง docker build command, directory การทำงานปัจจุบันจะเรียกว่า the build context
* โดยปกติ dockerfile จะถือว่าอยู่ที่นี่ แต่คุณสามารถระบุตำแหน่งอื่นได้ด้วย file flag (-f)  ไม่ว่า dockerfile จะอยู่ที่ใด
all recursive contents ของไฟล์และ directory ใน directory ปัจจุบันจะถูกส่งไปยัง Docker daemon

## Pipe Dockerfile through
Docker มีความสามารถในการสร้าง image โดย piping Dockerfile ผ่าน `stdin` ด้วย local หรือ remote build context 
* ใช้สร้าง image โดยใช้ dockerfile จาก `stdi` โดยไม่ต้องส่งไฟล์เพิ่มเติม เป็น build context
* ใช้สร้าง image โดยใช้ไฟล์ใน local filesystem ของคุณ แต่ใช้ Dockerfile จาก `stdin`
* ใช้สร้าง image โดยใช้ไฟล์จาก remote git repository โดยใช้ Dockerfile จาก `stdin` 
* ใช้กรณีที่ต้องการสร้าง image จากที่เก็บที่ไม่มี Dockerfile หรือสร้าง custom Dockerfile โดยไม่ต้อง maintain fork of the repository ของคุณ
## Exclude with .dockerignore
* หากต้องการแยกไฟล์ที่เกี่ยวข้องกับ build ให้ใช้ไฟล์ .dockerignore ไฟล์นี้ support exclusion patterns คล้ายกับ .gitignore files

## Use multi-stage builds
* ช่วยลดขนาดของ final image ได้อย่างมาก โดยไม่ต้องพยายามลดจำนวน layers และ files เนื่องจาก image ถูกสร้างขึ้นในระหว่างขั้นตอนสุดท้ายของกระบวนการ build จึงสามารถย่อขนาด image layer โดยใช้ cache build

## Don’t install unnecessary packages
* เพื่อลดความซับซ้อนของ dependencies, ขนาดไฟล์ และเวลาที่ใช้ในการ build ให้หลีกเลี่ยงการติดตั้ง package พิเศษหรือ package ที่ไม่จำเป็น
