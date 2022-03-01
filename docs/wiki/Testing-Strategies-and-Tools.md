## Tools
- Unit Testing
  - Frontend : Jest
  - Backend : Jest
- Integration Testing
  - Frontend : Cypress
  - Backend : Jest
- Component Testing
  - Frontend : Cypress
  - Backend : Jest
- End-to-End Testing
  - Frontend : Cypress
  - Backend : Jest

## Testing Strategies

### Unit Testing
  - Frontend
    - Home.js
      - Request user current location ได้
      - ถ้าเป็นผู้ใช้ที่ไม่เคยทำแบบประเมินมาก่อน หน้า Home จะต้องแสดง Modal ให้ทำแบบประเมิน
      - ที่ Modal ให้ทำแบบประเมิน ปุ่ม 'Start an Assessment' สามารถกดเพื่อไปหน้า Assessment ได้
      - ปุ่ม 'Make an Assessment' สามารถกดเพื่อไปหน้า Assessment ได้
    - DisclaimerModal.js
      - กดปุ่ม 'ยอมรับ' แล้ว Modal จะถูกปิด
      - กดปุ่ม 'ไม่ยอมรับ' แล้วจะต้องแสดงหน้า Home
    - Assessment.js
      - เมื่อตอบคำถามครบทุกข้อและกดปุ่ม 'Submit' Result Modal จะแสดงผลขึ้นมา
      - ถ้าตอบคำถามไม่ครบและกดปุ่ม 'Submit' จะมี Alert แจ้งขึ้นมาให้ตอบคำถามให้ครบ
    - ResultModal.js
      - ประมวลผลและแสดงผลแบบประเมินตาม Logic
      - กดปุ่ม 'Back to Home' เพื่อกลับไปยังหน้า Home
      - แสดงสถานที่ให้บริการที่ใกล้กับผู้ใช้ด้วยข้อมูลที่ถูกต้อง
      - เมื่อกดที่สถานที่ให้บริการที่แนะนำจะแสดงหน้า Service Center Info Page ของสถานที่นั้นขึ้นมา
    - ServiceCenterInfo.js
      - แสดงรายละเอียดสถานที่ให้บริการถูก id
  - Backend | [doc](https://docs.nestjs.com/fundamentals/testing#unit-testing)
    - Service Center Service
      - getServiceCenterByLocation : ทดสอบว่า function ทำการ get ข้อมูลสถานที่ให้บริการที่มีพิกัดอยู่ใกล้พิกัด(lat, lon)ที่ถูกส่งมาได้อย่างถูกต้อง โดยต้องมีระยะทางห่างกันไม่เกิน 30 km
      - getServiceCenterById : ทดสอบว่า function ทำการ get ข้อมูลสถานที่ให้บริการได้ถูกต้องตาม id ที่ถูกส่งมา และ เมื่อไม่พบข้อมูลจะต้องทำการ throw error ได้อย่างถูกต้อง
    - Review Service
      - getReviewByServiceCenterId : ทดสอบว่า function ทำการ get ข้อมูลรีวิวได้ถูกต้องตาม serviceId ที่ถูกส่งมา

***

### Integration Testing
  - Frontend
    - Home
      - เมื่อกดปุ่ม 'Start an Assessment' และ 'Make an Assessment' Service จะไปเรียก Path /Assessment
    - Assessment
      - เมื่อกดปุ่ม 'ไม่ยอมรับ' Service จะไปเรียก Path /Home
      - เมื่อกดปุ่ม 'Submit' Service จะไปเรียก API getServiceCenterByLocation และแสดงข้อมูลสถานที่ให้บริการที่ใกล้ผู้ใช้อย่างถูกต้อง
      - เมื่อกดปุ่ม 'Home' Service จะไปเรียก Path /Home
    - Service Center Info
      - Service จะไปเรียก API getServiceCenterById และแสดงข้อมูลสถานที่ให้บริการนั้น ๆ อย่างถูกต้อง
  - Backend
      - ทดสอบว่าทุก function ที่ถูกเรียกใช้ใน Flow ทำงานถูกต้องหรือไม่ แต่ละโมดูลทำงานร่วมกันถูกต้องหรือไม่

***

### Component Testing
  - Frontend | [doc](https://docs.cypress.io/guides/overview/why-cypress#Component)
    - ทดสอบว่าสามารถเรียกหน้า Home -> Assessment -> ServiceCenterInfo ได้อย่างถูกต้อง
    - ทดสอบว่าสามารถส่ง id จากหน้า Assessment ไปยังหน้า ServiceCenterInfo ได้ถูกต้อง
    - สามารถเรียก API getServiceCenterByLocation ได้ถูกต้อง
  - Backend
    - Service Module
      - ทดสอบการเรียกใช้ทุกฟังก์ชันใน Service Center Module
    - Review Module
      - ทดสอบการเรียกใช้ทุกฟังก์ชันใน Review Module

***

### End-to-End 
  - Frontend | [doc](https://docs.cypress.io/guides/overview/why-cypress#End-to-end)
    - ทดสอบการทำงานของทั้งระบบว่าทำงานถูกต้องหรือไม่
  - Backend | [doc](https://docs.nestjs.com/fundamentals/testing#end-to-end-testing)
    - ทดสอบว่าทุก function ที่ถูกเรียกใช้ใน Flow ทำงานถูกต้องหรือไม่ โดยต่อกับ database จริง