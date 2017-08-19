``
``
### Files ที่ต้องรู้จัก
```
MainActivity.java    : จุดเริ่มต้นการทำงาน จะรันไฟล์ที่นี่
activity_main.xml    : xml เป็นตัวสร้าง UI สำหรับครั้งแรก
AndroidManifest.xml  : อธิบายพื้นฐานApp ( เพิ่มเพื่อใช้สำหรับแนวตั้งเท่านั้น >>> android:screenOrientation ="portrait")
```

### GRADLE : ตัวที่ทำให้ Source Code กับ Android Studio รู้จักกัน
```build.gradle(App) : บอกรายละเอียดต่างๆเกี่ยวกับApp```

### ANDROID BASIC UI
```**Activity** ส่วนแสดงผลที่ใช้งานมีปฎิสัมพันธ์กับแอป ประกอบไปด้วย **view **จำนวนมาก อยู่ใน **ViewGroup**```

### KEYลัด
```Alt +l = จัดหน้า
command + d = duplication color```
```
### LAYOUT
**match_parent** : layout ให้พอดีกับจอ
android:layout_width="match_parent"
android:layout_height="match_parent"

**wrap_content** : กว้าง/สูงเท่ากับขนาดของ content ภายใน View
android:layout_height="wrap_content"

**dp  : หน่วยเป็นตัวเลข
android:layout_height="90dp"
```
### LinearLayout >>> view แต่ละตัวไม่ทับกัน
    android:orientation ="vertical"    //แบ่งแนวนอน (บนลงล่าง)
    android:orientation ="horizontal"  //แบ่งแนวตั้ง (ซ้ายไปขวา)
    android:weightSum ="3"             //กระจายเป็น3ส่วน  default=1

    LayoutParams:
    android:layout_gravity ="center|top|start|bottom|left|right"   //ปรับตำแหน่งแบบ outside
    android:gravity ="center|top|start|bottom|left|right"          //ปรับตำแหน่งแบบ inside อ้างอิงภายใน View
    android:layout_weight="1"                                      //กระจายสัดส่วน(เทียบสัดส่วนกับ weightSum)
    android:layout_weight="0.5"                                    //ครึ่งจอ                 

### RelativeLayout >>> View Group ตัวหนึ่งที่เอาไว้สำหรับแสดง Child View โดยที่การจัดเรียงกันจะมีความสัมพันธ์หรือเกี่ยวข้องกัน 
    มี 2 แบบ
    1.แบบ Parent ="true"
        android:layout_centerInParent : ตรงกลาง
        android:layout_alignParentLeft : ชิดซ้าย
        android:layout_alignParentRight : ชิดขวา
        android:layout_alignParentTop : บนซ้าย
        android:layout_alignParentBottom : ล่างซ้าย
        android:layout_centerHorizontal : กึ่งกลางของจอในแบบแนวนอน
        android:layout_centerVertical : กึ่งกลางของจอในแบบแนวตั้ง

   2.แบบ View (กำหนดตำแหน่ง โดยอ้างอิงจาก View อีกตัวหนึ่ง)
        Ex: text2 ขอบซ้ายตรงกับ text1
            android:id ="@id/text2"
            android:layout_alignLeft ="@id/text1"

        android:layout_alignBottom : ขอบล่างตรงกัน
        android:layout_alignTop : ขอบบนตรงกัน
        android:layout_alignLeft : ขอบซ้ายตรงกัน
        android:layout_alignRight : ขอบขวาตรงกัน
        android:layout_above : อยู่ด้านบน
        android:layout_below : อยู่ด้านล่างของ
        android:layout_toLeftOf : อยู่ซ้ายมือของ
        android:layout_toRightOf : อยู่ขวามือของ

        #เว้นขอบ marginTop, marginLeft, marginRight
        Ex: android:layout_marginTop="16dp"
        