## GitHub Working Process

<p align="center">
<img alt="" src="https://user-images.githubusercontent.com/56312673/151586323-87d821cd-0050-4f2d-9346-46d1c6ee9ea9.png" >
</p>

1. เริ่มจากสมาชิกแต่ละคนในทีม clone Remote Repository ไปที่ Local Repository ของแต่ละคนเพื่อทำงานตามที่ได้รับมอบหมาย
2. ทำการแตก branch ออกจาก dev branch โดยตั้งชื่อเป็น feature/... ตามงานที่ได้รับมอบหมาย
3. ทำเสร็จแล้วก็ commit และ push ไปที่ Remote Repository
4. เปิด pull request เพื่อขอ merge feature/... branch เข้า dev branch ของ Remote Repository
5. request reviewer 2 คน เมื่อรีวิวเรียบร้อยจึงทำการ merge

## Branch Strategy

> คือ สิ่งที่สมาชิกในทีมตกลงร่วมกันในเรื่องของรูปแบบการแยก Branch เพื่อให้มีรูปแบบการทำงานที่เหมาะสมกับทีมของตัวเอง ป้องกันปัญหาต่าง ๆ ที่อาจเกิดขึ้นได้เมื่อมีการทำงานร่วมกันหลายคนหรือเป็นงานที่มีขนาดใหญ่

<p align="center">
<img width="700" height="600" alt=""  src="https://user-images.githubusercontent.com/56312673/151573039-104336f2-1a11-4cd5-98e8-bb4cd11a4146.png" >
</p>

1. `main` : Branch หลัก เป็น branch หลักที่ถูกสร้างขึ้นมา โดย branch main นี้ ใช้สำหรับเก็บโปรเจคทั้งหมด
2. `dev` : Branch สำหรับใช้ทำงาน และต้อง test ให้เรียบร้อยก่อนจะ merge เข้า main
3. `feature/name-of-feature` : จะแตกออกมาจาก dev เพื่อทำแต่ละ feature และต้อง test feature เรียบร้อยก่อนจะ merge เข้า dev
4. `fix/name-of-fix` : จะแตกออกมาจาก dev เพื่อแก้ไข code ที่มีอยู่เดิม

### **การตั้งชื่อ Branch**
* ขึ้นต้นด้วย `feature/` หรือ `fix/`
* ตามด้วยชื่อที่ต้องการตั้ง เช่น name-of-feature โดยคั่นแต่ละคำด้วย `-`
* ตัวอย่างเช่น `feature/add-review`

## ข้อกำหนดของการเปิด Pull request

✅  feature —> dev

✅  ตั้งชื่อ title เกี่ยวกับสิ่งที่จะ merge ให้อ่านเข้าใจได้ง่าย

✅  [optional] เขียน list ว่าทำอะไรไปบ้าง ควรเทสอะไรบ้าง ใน comment

✅  request reviewer 2 คน จากทีมตัวเอง

✅  pull request จะถูก merge โดย reviewer คนใดคนหนึ่ง (ตกลงกันเอง)

🚫  feature —> main

🚫  เจ้าของ pull request ห้าม merge ของตัวเอง

🚫  ห้ามปิด pull request จนกว่าจะรีวิวเรียบร้อยทั้งสองคน


***

<a href="#top">Back to top</a>