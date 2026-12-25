## Tools
- Unit Testing
  - Frontend : Jest
  - Backend : Jest
- Component Testing
  - Frontend : Jest
  - Backend : Jest
- End-to-End Testing
  - Frontend : Cypress
  - Backend : Jest
## Testing Strategies

### Unit Testing
  - Frontend
    - ServiceCenter.js
      - แสดง Component ต่าง ๆ ได้ถูกต้อง
      - เมื่อกรอกข้อความที่ใช้ค้นหา ได้แก่ ชื่อสถานที่ให้บริการ หรือชื่อจังหวัดของสถานที่ให้บริการ จะแสดงสถานที่ให้บริการค้นหาได้ถูกต้อง
    - ServiceCard.js
      - แสดง Component ต่าง ๆ ได้ถูกต้อง
      - แสดงรายละเอียดสถานที่ให้บริการถูก id
  - Backend | [doc](https://docs.nestjs.com/fundamentals/testing#unit-testing)
    - Main Page
    - Service Center Page
      - getAllServiceCenter : ทดสอบว่า function ทำการ get ข้อมูลสถานที่ให้บริการทั้งหมด
      - getServiceCenterBySearch : ทดสอบว่า function ทำการ get ข้อมูลสถานที่ให้บริการได้ถูกต้องตามคำค้นหาที่ถูกส่งมาที่ถูกส่งมา 

***

### Component Testing
  - Frontend | [doc](https://docs.cypress.io/guides/overview/why-cypress#Component)
    - ทดสอบการเรียก Service Center มาแสดง หลังจากทำการค้นหาด้วยชื่อสถานที่ให้บริการด้านสุขภาพจิต ด้วยการ mock ข้อมูล (mockGetAllServiceCenter) ตาม getServiceCenterBySearch
    - ทดสอบการเรียก Service Center มาแสดง หลังจากทำการค้นหาด้วยจังหวัดของสถานที่ให้บริการด้านสุขภาพจิต ด้วยการ mock ข้อมูล (mockGetAllServiceCenter) ตาม getServiceCenterBySearch
  - Backend
    > เป็นการทดสอบการทำงานของ api โดยมีการเชื่อมต่อ mock up database
    - Service Module
       - ทดสอบการเรียกใช้ทุกฟังก์ชันใน Service Center Module

***

### End-to-End 
  - Frontend | [doc](https://docs.cypress.io/guides/overview/why-cypress#End-to-end)
    - ทดสอบการทำงานของทั้งระบบว่าทำงานถูกต้องหรือไม่
  - Backend | [doc](https://docs.nestjs.com/fundamentals/testing#end-to-end-testing)
    - ทดสอบว่าทุก function ที่ถูกเรียกใช้ใน Flow ทำงานถูกต้องหรือไม่ โดยต่อกับ database จริง