**FinalProject**
```อย่างต่ำ 5 ฟังค์ชัน ควรไปดึงข้อมูลจากชาวโลก```
```โปรแกรมตรวจ dryrun```

## GUI Architecture of Android
* **Single thread (Main Thread)** : Android มีแค่ 1 Thread ในการทำงานหนึ่งๆ <br>
* **Event-driven** : แต่ละการใช้งานจะเข้าคิวไว้ รอ Single thread เรียกใช้งาน<br>
* **Nestable components**: view ซ้อนกันได้ ** Layout ไม่ควรเกิน3-5 ชั้น<br>
* **Model-View-Controller pattern** <br>

## MVC


![](https://www.ecanarys.com/sites/default/files/naresh.reddy-87/MVC.jpg)





* **Model** : ส่วนของ data ดึงข้อมูลมาแล้วเก็บไว้
* **View** : เอาข้อมูลจาก Model มาแสดงผล (แต่ไม่มีหน้าที่ว่าจะแสดงเมื่อไหร่ จะเปิดก็ต่อเมื่อ Event Action จากผู้ใช้งาน) <br>
             - View ทุกตัวจะถูก extend from View class <br>
             - รูปแแบบ Tree ดังนั้นระดับชั้นอย่าเยอะ จะทำให้ทำงานช้า
* **Controller** : ดักจับ Event ที่เกิดจากผู้ใช้งาน 

เพิ่มเติม : android devices refresh the screen 60 times/second

***

![](https://www.packtpub.com/sites/default/files/Article-Images/B05062_04.png)


### ปัญหา **Blocking Operation !!** 
* ต้อง ให้ Blocking Operation ไปทำงานใน Background Thread แทน UI Thread เพราะจะทำให้เครื่องช้า และตัดทิ้งถ้ารันนานเกินไป

### Asynchronous Techniques  
- ที่จะทำบน Background Thread และ UI Thread ไม่ถูก Block
- ได้แก่ Thread, AsyncTask, Loader, IntentService, JobScheduler, RxJava 


***


### Android View
- Widgets : สิ่งที่ Display บน Screen และผู้ใช้งานเห็น เช่น Button, TextView, EditText, ListView
- Container views : เป็นกลุ่มของ View เช่น Button, TextView, EditText, ListView


***

### กด option + enter เป็นปุ่มมหัศจรรย์ 
* Extract String Resource เพื่อให้text อยู่ใน string.xml >>> ทำให้ได้หลากหลายภาษา

### ศึกษาโค้ดแอปอื่นด้วย UiautomatorViewer
```
cd /Users/student/Library/Android/sdk
cd tools
cd bin
./uiautomatorviewer
```

### แหล่ง Libraries ของ Andriod
```
https://android-arsenal.com/
https://github.com/wasabeef/awesome-android-ui
```
### วิธีรันด้วย dryrun
```
$dryrun https://github.com/<yourname>/course-android-kmitl -p /lab/lab03/SimpleMyDot 
```

***
### เพิ่มเติมจากการทำHomeWork
`dotView.invalidate();`    //update หน้าจอ