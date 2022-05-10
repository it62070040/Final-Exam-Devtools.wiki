> Search = ผู้ใช้สามารถค้นหาหลักสูตรปริญญาเอกจากฟอร์ม
## User Flow
<img width="1112" alt="Screen Shot 2565-01-23 at 16 25 17" src="https://user-images.githubusercontent.com/56312650/167574020-e97350e0-ea98-4be3-86ef-e11355bf9665.png">

1. เมื่อ User เข้าใช้งานเว็บก็จะพบกับหน้า Search
2. User กรอกรายละเอียดลงในช่องค้นหาหลักสูตรที่เปิดสอน
4. หน้าเว็บจะแสดงผลการค้นหาหลักสูตรของสถาบัน

## UI Flow
<img width="1112" alt="Screen Shot 2565-01-23 at 16 38 59" src="https://user-images.githubusercontent.com/56312650/167574696-b6daffcd-7939-4eb1-8df6-2d109fac80d9.png">

## Acceptance Tests

<p align="center">
<img width="600" src="https://user-images.githubusercontent.com/56312650/167588144-bc28248e-4082-40d6-b3e1-5699944cc030.png">
</p>

## Technical

### Frontend
<p align="center">
<img width="600" src="https://user-images.githubusercontent.com/56312650/167578724-2a130f2f-2219-46de-a552-281d6c58fb20.png">
</p>

<p align="center">
<img width="1200" src="https://user-images.githubusercontent.com/56312650/167582371-71daadfc-4e76-42ec-914a-c160cd0889a2.png">
</p>

1. Design 
2. เขียนโค้ดโดยใช้ React โดยเริ่มจากการสร้าง Component ที่จำเป็น
3. Test ใช้ Acceptance Test ในการตรวจสอบการทำงานของ Website ว่าตรงกับ Business Logic ของโปรเจคหรือไม่
4. Deploy โดยใช้ Docker ในการ Deploy

### Backend

1. Design API

  
2. เขียนโค้ดโดยใช้ NodeJS
3. Test API ด้วย Postman
4. Deploy โดยใช้ Docker ในการ Deploy 

### Database

<p align="center">

<img width="750" src="https://user-images.githubusercontent.com/56312650/167602023-043ee03f-bba7-41a5-a94b-a4ee1905a71c.png" >

</p>

>คือ ข้อความที่เกิดจากข้อตกลงอย่างง่ายที่สร้างขึ้นเพื่อที่ใช้อธิบายถึงสิ่งที่เปลี่ยนแปลงใน git commit เพื่อให้ผู้ที่อ่านสามารถเข้าใจในสิ่งที่เรา commit 

## **Commit Message**

```
<type>: <description>
```

มีส่วนประกอบทั้งหมด 2 ส่วนคือ
* **`type`** หรือชนิดของ commit มี type ที่ใช้งานบ่อย คือ feat และ fix 

  **เงื่อนไขดังนี้**
  
  * ใช้ภาษาอังกฤษ
  * เลือก type ให้เหมาะสมกับสิ่งที่ commit

* **`description`** หรือคำอธิบาย commit คือ ข้อความ commit แบบสรุปสั้น ๆ ว่า commit นี้เกี่ยวกับอะไร ทำอะไรไป ทำที่ไหน

  **เงื่อนไขดังนี้**
  * ใช้ภาษาอังกฤษ
  * เขียนอธิบายรายละเอียดอย่างชัดเจน 

## **Types of commit messages**

```
build:    ใช้เมื่อมีการทำงานที่เกี่ยวกับการ Build (เช่น คำสั่ง npm หรือ การเพิ่ม External Dependencies เป็นต้น)
docs:     ใช้เมื่อมีการทำงานที่เกี่ยวกับการปรับหรือแก้ไขเอกสาร
feat:     ใช้เมื่อมีการเพิ่ม Feature
fix:      ใช้เมื่อมีการแก้ไข Bug หรือแก้ไขตามรีวิว
hotfix:   ใช้เมื่อมีการแก้ไข Bug หรือแก้ไขตามรีวิวที่เร่งด่วน
perf:     ใช้เมื่อมีการทำงานที่เกี่ยวกับการปรับปรุงประสิทธิภาพ (เช่น ตัวระบบ หรือ Application)
refactor: ใช้เมื่อมีการปรับปรุง Code เก่าที่เคยเขียนไว้แล้ว ให้ดีขึ้น สั้น กระชับ และมีประสิทธิภาพมากขึ้น
style:    ใช้เมื่อมีการแก้หรือปรับ Format ต่าง ๆ ของ Code ที่ไม่กระทบกับการใช้งานของผู้ใช้ (เช่น semi-colons, quotes, trailing commas)
test:     ใช้เมื่อมีการทำงานที่เกี่ยวกับการทดสอบ (เช่น การทำ Test Case เพิ่ม หรือปรับปรุง Test Case)
update:   ใช้เมื่อมีการเพิ่มเติมเกี่ยวกับ Feature ที่กำลังทำ
chore:    ใช้เมื่อทำงานทั่วไป เช่น เพิ่มไฟล์ ลบไฟล์ หรือทำงานที่ไม่ตรงตาม Type ที่มีข้างบนทั้งหมด
```
## Example 

![commit_message_type](https://imgur.com/oRom5ew.png)

**ตัวอย่างการ commit message**
```
build: npm update dsevents to 1.0.14
```

```
docs: correct spelling of changelog
```

```
feat: add authen for users resource 
```

```
fix: correct image loading behaviour in view
```

```
perf: remove check for function type in render stringify
```

```
refactor: simplify & cleanup reflection
```

```
style: use single quote consistently 
```

```
test: add test for missing translation parameter
```

```
update: add author to schema create note
```

***
<a href="#top">Back to top</a>