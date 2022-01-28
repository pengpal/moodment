Working process 
1. เริ่มจากสมาชิกแต่ละคนในทีม clone Main repository ไป Local Repository ของแต่ละคนเพื่อทำงานตามที่ได้รับมอบหมาย
2. ทำเสร็จแล้วก็ commit และ push จากนั้นก็ทำการขอ pull request มาที่ Main repository

Branch strategy
1. main : Branch หลัก
2. dev : Branch สำหรับใช้ทำงาน และต้อง test ให้เรียบร้อยก่อนจะ merge เข้า main
3. feature/name-of-feature : จะแตกออกมาจาก dev เพื่อทำแต่ละ feature และต้อง test feature เรียบร้อยก่อนจะ merge เข้า dev
    - การตั้งชื่อ Branch
        
        ขึ้นต้นด้วย feature/ และตามด้วยชื่อที่ต้องการตั้ง เช่น name-of-feature โดยคั่นแต่ละคำด้วย "-"

ข้อกำหนดของการเปิด Pull request

✅  feature —> dev / dev —> main

✅  ตั้งชื่อ Title เกี่ยวกับสิ่งที่จะ merge ให้อ่านเข้าใจได้ง่าย

✅  [optional] เขียน list ว่าทำอะไรไปบ้าง ควรเทสอะไรบ้าง ใน comment

✅  link pull request กับ issue

✅  request reviewer 2 คน จากทีมตัวเอง

✅  pull request จะถูก merge โดย reviewer คนใดคนหนึ่ง (ตกลงกันเอง)

🚫  feature —> main

🚫  เจ้าของ pull request ห้าม merge ของตัวเอง

🚫  ห้ามปิด pull request จนกว่าจะรีวิวเรียบร้อยทั้งสองคน

🚫  ห้ามปิด issue จนกว่าจะ pull request และ merge เรียบร้อย