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
# RoomDatabase

### องค์ประกอบหลักของ Room มี 3 ส่วนได้แก่
- **Entity** คือ คลาสของฟิลด์ข้อมูลที่ต้องการจะเก็บลงในฐานข้อมูล ซึ่งจะอยู่ในรูปของ POJO นั้นเอง
- **DAO** คือ คลาสที่กำหนดการกระทำที่เกี่ยวข้องกับฐานข้อมูลเช่น การเพิ่ม/ลบ/อัพเดท และการ Query ของข้อมูล 
          ซึ่งจะต้องใช้ Annotation ในการระบุการกระทำได้แก่ @Insert, @Delete, @Update และ @Query
- **Database** คือ คลาสที่เอาไว้สร้างฐานข้อมูล ซึ่งจะมีการกำหนดรายการ Entity, หมายเลขเวอร์ชันของฐานข้อมูล และรายการของ DAO

![](https://cdn-images-1.medium.com/max/1000/1*nPLp8XsB7e529f82XgddyA.png)

### ตัวอย่างจาก RoomDemo
**Database** :MessageDB.class<br>
- Class ที่เราจะเอาไว้สั่งให้สร้างฐานข้อมูลนั้นต้อง Extends RoomDatabase แล้วเรียกใช้งาน @database
- เก็บ entities เพื่อบอกว่าฐานข้อมูลนี้จะเก็บอะไรบ้างในตัวอย่างเรากำหนดให้เก็บ Class MessageInfo
- version = 1 คือการกำหนดเวอร์ชั่นของฐานข้อมูลนี้
- ประกาศ abstract class ที่เป็น DAO ไว้เรียกใช้งาน
```java
@Database(entities = {MessageInfo.class}, version = 1)    //entities = {class ที่จะเก็บData}

public abstract class MessageDB extends RoomDatabase {
    public abstract MessageInfoDAO getMessageInfoDAO();
}
```
**Entity** :MessageInfoDAO.class
- Entity คือส่วนที่บอกว่า Class นี้เป็นตารางของฐานข้อมูลโดยกำหนด @Entity ให้กับ Class นั้นๆ
```java
@Entity(tableName = "MESSAGE_INFO")

class MessageInfo {

    @PrimaryKey(autoGenerate = true)
    private int id;

    @ColumnInfo(name = "TEXT")
    private String text;

    @ColumnInfo(name = "TIME")
    private String time;

    @Override
    public String toString(){
        return String.format("%s :: %s", text, time);
    }

    public String getText() {
        return text;
    }

    public void setText(String text) {
        this.text = text;
    }

    public String getTime() {
        return time;
    }

    public void setTime(String time) {
        this.time = time;
    }

    public int getId() {
        return id;
    }

    public void setId(int id) {
        this.id = id;
    }
}
```
**DAO** :MessageInfoDAO.class
- ส่วนติดต่อรับส่งข้อมูลระหว่าง Entity และ Database 
- เป็นตัวช่วยในการตรวจสอบความถูกต้องของคำสั่ง SQL ที่เรียกใช้งาน
- @Insert : คือคำสั่งที่เอาไว้สำหรับ inserts ข้อมูลเข้าไปยังฐานข้อมูล
```java
@Dao
interface MessageInfoDAO {

    @Insert
    void insert(MessageInfo message);

    @Query("SELECT * FROM MESSAGE_INFO")
    List<MessageInfo> findAll();
}
```
**MainActivity**
- Room.databaseBuilder() เพื่อสร้างฐานข้อมูลแบบถาวร ตัวแอพจะเก็บฐานข้อมูลไว้ภายในแอพพลิเคชั่น
- AsyncTask<parameter ที่ส่งไป, ค่าProgress ไว้สำหรับแสดง, ผลลัพท์>
- doInBackground เมธอดนี้ จะเป็นเมธอดที่ คอยทำงานเป็น Background
- onPostExecute ถูกเรียกเมื่อการทำงานที่ Background นั้นจบลงแล้ว ส่วนมากเมธอดนี้จะเอาไว้อัพเดท set ค่าต่างๆ 
```java
public class MainActivity extends AppCompatActivity implements View.OnClickListener {

    private MessageDB messageDB;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        messageDB = Room.databaseBuilder(this,
                MessageDB.class, "MESSAGE")
                .build();

        new AsyncTask<Void, Void, MessageInfo>() {
            @Override
            protected MessageInfo doInBackground(Void... params) {
                MessageInfo messageInfo = new MessageInfo();
                messageInfo.setText("Hello");
                messageInfo.setTime(new Date().toString());
                messageDB.getMessageInfoDAO().insert(messageInfo);
                return null;
            }
        }.execute();

        Button showMessagesButton = findViewById(R.id.showMessageBtn);
        showMessagesButton.setOnClickListener(this);
    }

    @Override
    public void onClick(View view) {
        new AsyncTask<Void, Void, List<MessageInfo>>() {
            @Override
            protected List<MessageInfo> doInBackground(Void... voids) {
                List<MessageInfo> result = messageDB.getMessageInfoDAO().findAll();
                return result;
            }

            @Override
            protected void onPostExecute(List<MessageInfo> messageInfos) {
                ArrayAdapter<MessageInfo> adapter = new ArrayAdapter<MessageInfo>(MainActivity.this,
                        android.R.layout.simple_list_item_1, messageInfos);
                ListView messageInfoList = findViewById(R.id.messageList);
                messageInfoList.setAdapter(adapter);
            }
        }.execute();
    }
}
```
เพิ่มเติม: https://blog.nextzy.me/android-architecture-components-ep-1-room-persistence-library-google-i-o-17-552f0ea4593f