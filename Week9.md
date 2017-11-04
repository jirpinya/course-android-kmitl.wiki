# Shared Preferences

เป็นคลาสที่ใช้สำหรับเก็บข้อมูลถาวรเพื่อให้เราสามารถเซฟและอ่านข้อมูลได้นั่นเอง โดยข้อมูลจะเก็บเป็นแบบ key-value ที่เป็นค่าของตัวแปรธรรมดาๆ อย่างเช่น Boolean Integer หรือ Float ฯลฯ จะอยู่แม้ว่าเราจะปิดแอพแล้วก็ตาม แต่ข้อมูลจะหายไป หากเราทำการ uninstall app

### จะใช้เมื่อ???
- เช็คว่าใช้ แอพพลิเคชั่นครั้งแรกหรือไม่? 
- เช็คว่าแอพอัพเดทล่าสุดหรือยัง
- ใช้เซฟ Session ต่างๆ
- เก็บค่า Settings ของโปรแกรม
- เก็บค่า Location

โดย Shared Preferences จะมีอยู่ด้วยกันสองแบบคือ Shared Preferences กับ Preferences

![](https://qph.ec.quoracdn.net/main-qimg-1bde6ea87ce378182b5b0f0bc78beb0b)


**P** = Preference = ใช้ใน Activity เดียว<br>
**SP** = Share Preference = ใช้ร่วมหลาย Activity

### Using preference
**- Shared Preferences:** 
```java
SharedPreferences sp = getSharedPreferences(name, mode);
```

**- Preferences**
```java
SharedPreferences sp = getPreferences(mode);
```
### ตัวอย่างการเก็บข้อมูลลงใน Shared Preferences
```java
final String P_NAME = "App_Config";

EditText edtUserName;
CheckBox cbRemember;

protected void onCreate(Bundle savedInstanceState) {
    ...
    ...
    ...
 
    edtUserName = (EditText)findViewById(R.id.edtUserName);
    cbRemember = (CheckBox)findViewById(R.id.cbRemember);
 
    SharedPreferences sp = getSharedPreferences(P_NAME, Context.MODE_PRIVATE); 
                                                                  //P_NAME ชื่อไฟล์ที่เก็บลงในเครื่อง
                                                                  //Context.MODE_PRIVATE สามารถเข้าถึงได้จากแอปพลิเคชันนี้เท่านั้น
    SharedPreferences.Editor editor = sp.edit();
    editor.putBoolean("FirstRun", true);                          //กำหนด Keyword FirstRun เก็บ true
    editor.commit();                                              //บันทึกข้อมูลลงใน Shared Preferences 
} 
```
### ตัวอย่างการอ่านข้อมูลจาก Shared Preferences
```java
    SharedPreferences sp = getSharedPreferences("PREF_NAME", Context.MODE_PRIVATE);
    int user_id = sp.getInt("userId", -1);      //ถ้าไม่มี userId ที่อยู่ใน Shared Preferencesจะมีค่าเป็น -1 แทน (Default Value)
```
ข้อมูลเพิ่มเติม:
- http://www.akexorcist.com/2014/09/android-shared-preferences.html
- https://devahoy.com/posts/android-shared-preferences-tutorial/


***

องค์ประกอบหลักของ Room มี 3 ส่วนได้แก่
**- Entity** คือ คลาสของฟิลด์ข้อมูลที่ต้องการจะเก็บลงในฐานข้อมูล ซึ่งจะอยู่ในรูปของ POJO นั้นเอง
**- DAO** คือ คลาสที่เอาไว้กำหนดวิธีการที่เข้าถึงฐานข้อมูลโดยใช้ SQL Command ในการผูกคำสั่งเข้ากับแต่ละ method เช่น การเพิ่ม/ลบ หรือแก้ไข ข้อมูล
**- Database** คือ คลาสที่เอาไว้สร้างฐานข้อมูล ซึ่งจะมีการกำหนดรายการ Entity, หมายเลขเวอร์ชันของฐานข้อมูล และรายการของ DAO

Room Database :
Data Access Objects : เก็บว่าเราจะทำอะไรกับ Entity ตัวนี้บ้าง
```java
@Database(entities = {UserInfo.class}, version = 1)
public abstract class UserInfoDatabase  extends RoomDatabase{
    public abstract UserInfoDAO userInfoRoomDAO();
}

//entities = {class ที่จะเก็บData}
```