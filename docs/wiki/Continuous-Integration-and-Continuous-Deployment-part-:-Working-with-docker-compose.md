### แก้ไข Design Pipeline and Description
* [Frontend](https://github.com/pengpal/moodment/blob/main/docs/wiki/Design-Pipeline.md#Frontend)
* [Backend](https://github.com/pengpal/moodment/blob/main/docs/wiki/Design-Pipeline.md#Backend)
* [MoodMent](https://github.com/pengpal/moodment/blob/main/docs/wiki/Design-Pipeline.md#moodment-pipeline)

### Update pipeline in http://server.example.com:8080/
* [Frontend](http://server.example.com:8080/job/team-14-frontend/) (team-14-frontend)
* [Backend](http://server.example.com:8080/job/team-14-backend/) (team-14-backend)
* [การจัดการ versioning](https://github.com/pengpal/moodment/blob/main/docs/wiki/Versioning.md)
* [ข้อดีและข้อเสียของการจัดการ versioning](https://github.com/pengpal/moodment/blob/main/docs/wiki/Versioning.md#%E0%B8%82%E0%B9%89%E0%B8%AD%E0%B8%94%E0%B8%B5%E0%B9%81%E0%B8%A5%E0%B8%B0%E0%B8%82%E0%B9%89%E0%B8%AD%E0%B9%80%E0%B8%AA%E0%B8%B5%E0%B8%A2%E0%B8%82%E0%B8%AD%E0%B8%87%E0%B8%81%E0%B8%B2%E0%B8%A3%E0%B8%88%E0%B8%B1%E0%B8%94%E0%B8%81%E0%B8%B2%E0%B8%A3-versioning)
* [Docker image versioning](https://github.com/pengpal/moodment/blob/main/docs/wiki/Docker-image-versioning-and-implementation.md)
* [Implementation](https://github.com/pengpal/moodment/blob/main/docs/wiki/Docker-image-versioning-and-implementation.md#implementation)

### Docker image
  * [team-14-frontend:1.0.1](https://hub.docker.com/r/psppx/team-14-frontend)
  * [team-14-backend:1.0.0](https://hub.docker.com/r/psppx/team-14-backend)

### Deploy ไปยังเครื่อง Server ที่กำหนดให้
* Frontend http://server.example.com:1414
* Backend http://localhost:3000
 
### Auto Build Summary
| Date | Build       | Build success           | Build failure |
| --- | ---------- | ------------------------- | ----------------- |
| 2022/04/10  | 10 | 8 | 2 |

### Line Change and Commit
  * สรุป Line Change และ จำนวน Commit ของ Wiki

| No. | Name       | Line Change (%)           | No. of Commit (%) |
| --- | ---------- | ------------------------- | ----------------- |
| 1   | it62070040 | lines changed: 1561 (18%) | commits: 96 (15%) |
| 2   | chulalak   | lines changed: 1361 (15%) | commits: 138 (21%) |
| 3   | Japanapi   | lines changed: 1395 (16%) | commits: 98 (15%) |
| 4   | Kanapakan  | lines changed: 1392 (16%) | commits: 109 (17%) |
| 5   | it62070041 | lines changed: 1732 (20%) | commits: 123 (19%) |
| 6   | pengpal  | lines changed: 1392 (16%) | commits: 95 (14%) |

   * สรุป Line Change และ จำนวน Commit ของ Code

| No. | Name       | Line Change (%) | No. of Commit (%) |
| --- | ---------- | --------------- | ----------------- |
| 1   | it62070040 | lines changed: 9544 (5%) | commits: 11 (6%) |
| 2   | chulalak   | lines changed: 79910 (40%) | commits: 20 (10%) |
| 3   | Japanapi   | lines changed: 13922 (7%) | commits: 21 (13%) |
| 4   | Kanapakan  | lines changed: 4266 (2%) | commits: 62 (32%) |
| 5   | it62070041 | lines changed: 45574 (23%) | commits: 12 (6%) |
| 6   | pengpal  | lines changed: 47215 (24%)  | commits: 63 (33%) |

`หมายเหตุ` เนื่องจาก code formatter ของแต่ละคนในทีมใช้ต่างกัน ทำให้ lines changed ของเพื่อนบางคนเยอะมากผิดปกติ ตอนนี้พยายามปรับให้มาใช้ code formatter ตัวเดียวกันแล้วค่ะ แต่ยังไม่เห็นความเปลี่ยนแปลงมากนัก จึงแจ้งมาเพื่อทราบ งานครั้งต่อๆไปจะแก้ไขให้ดีขึ้นค่ะ  ขอบคุณค่ะ🙏🏻

### List of Tasks
  * [Task 8 Working with docker compose](https://ourweus.atlassian.net/jira/software/projects/MM/boards/1/roadmap) in Jira