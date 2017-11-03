**P** = Preference = ใช้ใน Activity เดียว<br>
**SP** = Share Preference = ใช้ร่วมหลาย Activity

Room Database :
Data Access Objects : เก็บว่าเราจะทำอะไรกับ Entity ตัวนี้บ้าง
```java
@Database(entities = {UserInfo.class}, version = 1)
public abstract class UserInfoDatabase  extends RoomDatabase{
    public abstract UserInfoDAO userInfoRoomDAO();
}

//entities = {class ที่จะเก็บData}
```