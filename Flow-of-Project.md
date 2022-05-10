> Search = ผู้ใช้สามารถค้นหาหลักสูตรปริญญาเอกจากฟอร์ม
## User Flow
<img width="1112" alt="Screen Shot 2565-01-23 at 16 25 17" src="https://user-images.githubusercontent.com/56312650/167574020-e97350e0-ea98-4be3-86ef-e11355bf9665.png">

1. เมื่อ User เข้าใช้งานเว็บก็จะพบกับหน้า Search
2. User กรอกรายละเอียดลงในช่องค้นหาหลักสูตรที่เปิดสอน
4. หน้าเว็บจะแสดงผลการค้นหาหลักสูตรของสถาบัน

## UI Flow
<img width="1112" alt="Screen Shot 2565-01-23 at 16 38 59" src="https://user-images.githubusercontent.com/56312650/167574696-b6daffcd-7939-4eb1-8df6-2d109fac80d9.png">

## Acceptance Tests

[[View more Search Service Center Acceptance Tests | ]]


## Technical

### Frontend
<p align="center">
<img width="600" src="">
</p>

<p align="center">
<img width="1200" src="">
</p>

- [Ui For Frontend]()

1. Design 
2. เขียนโค้ดโดยใช้ React โดยเริ่มจากการสร้าง Component ที่จำเป็นและวาง Route ของแต่ละหน้า จากนั้นจึง Implement แต่ละหน้าตาม User Flow
3. Test ใช้ Acceptance Test ในการตรวจสอบการทำงานของ Website ว่าตรงกับ Business Logic ของโปรเจคหรือไม่
4. Deploy โดยใช้ Docker ในการ Deploy

### Backend

1. Design API

  
2. เขียนโค้ดโดยใช้ NestJS
3. Test API ด้วย Postman
4. Deploy โดยใช้ Docker ในการ Deploy 

### Database

<p align="center">

<img width="750" src="" >

</p>

- [MoodMent DBdiagram]()

Flow นี้มีการใช้ข้อมูลจากตาราง ดังนี้

* [USER Table]()
* [SERVICE_CENTER Table]()


***
<a href="#top">Back to top</a>