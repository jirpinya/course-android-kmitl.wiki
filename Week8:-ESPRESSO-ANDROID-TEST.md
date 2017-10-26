![](https://jeroenmols.com/img/blog/androidmakers17/testingpyramid.png)

### # UI Test 
เป็นการ tes ส่วนที่ผู้ใช้งานเห็น และใช้งาน ทั้งการ click และ drag & drop ด้วย mouse ทั้งการกดปุ่มใน keyboard
### # Integration test 
เป็นการนำแต่ละ unit มาประกอบกันและทดสอบการติดต่อระหว่าง unit ว่าสามารถทำงานได้ถูกต้อง
End to end test เป็นการทดสอบระบบในภาพรวมโดยนำแต่ละส่วนของระบบมาประกอบกันให้สมบูรณ์ และทดสอบระบบประหนึ่งเป็น ผู้ใช้ของระบบ
### # Unit test 
เป็นการ test functional ของระบบในแต่ละส่วนย่อยๆเพื่อให้แน่ใจว่าแต่ละส่วนทำงานได้ถูกต้อง
***

# Espresso
คือ Android UI Test ทำงาน sync กับ UI Thread
### 1. Set up Espresso Lib ใน Gradle(App)
```gradle
dependencies {
    //Other dependencies
    androidTestCompile('com.android.support.test.espresso:espresso-core:2.2.2'
}
```
### 2. Set up InstrumentationRunner ใน Gradle(App)
```gradle
android {
    defaultConfig {
        //Other defaultConfig
        testInstrumentationRunner "android.support.test.runner.AndroidJUnitRunner"
    }
}
```

![](https://i.stack.imgur.com/SKODS.png)

### การเขียน UI test มี 3 ขั้นตอนใหญ่ ๆ คือ
- **Find :** หาตัว view ที่เราจะสั่งการหรือตรวจสอบ
- **Perform :** สั่งการทำงานให้กับ view ตัวนั้น
- **Check :** ตรวจสอบการแสดงผลของ view

### ตัวอย่าง
```java
@Test
public void test() {
    SystemClock.sleep(1000);
    onView(withId(R.id.editTextAge)).perform(replaceText("20"), closeSoftKeyboard());  //ใสข้อความ"20" >> ปิดKeyboard

    SystemClock.sleep(1000);
    onView(allOf(withId(R.id.buttonAdded), withText("ADDED"))).perform(click());       //กดปุ่ม ADDED

    SystemClock.sleep(1000);
    onView(withText("Please Enter user info")).check(matches(isDisplayed()));          //แสดงข้อความ Please Enter user info

    SystemClock.sleep(1000);
    onView(allOf(withId(android.R.id.button1), withText("OK"))).perform(click());      //กดปุ่ม OK
}
```
### ตัวอย่าง RecyclerView

1.เพิ่ม class 
[RecyclerViewMatcher.java](https://github.com/jirpinya/course-android-kmitl/blob/master/lab/lab08/Espresso/app/src/androidTest/java/com/project/demorecord/RecyclerViewMatcher.java)

2.เพิ่ม method ในหน้า test
```java
public static RecyclerViewMatcher withRecyclerView(final int recyclerViewId) {
     return new RecyclerViewMatcher(recyclerViewId);
}
```
3.เรียกใช้
```java
   //เช็คว่ามี Prayoch ใน list ลำดับ 4 มั้ย(index เริ่มที่ 0)
   onView(withRecyclerView(R.id.list).atPositionOnView(3, R.id.textName)).check(matches(withText("Prayoch")));
```

***
### เพิ่มเติม!!!
view ตัวไหนมีการเรียกใช้ซ้ำบ่อย ๆ เราสามารถเก็บเป็น object ได้
```java
    ViewInteraction addBtn = onView(withId(R.id.buttonAdded));
    ViewInteraction okBtn = onView(withId(android.R.id.button1));
    ViewInteraction buttonGotoList = onView(withId(R.id.buttonGotoList));
    ViewInteraction editTextName = onView(withId(R.id.editTExtName));
    ViewInteraction editTextAge = onView(withId(R.id.editTextAge));
```
วิธีเรียกใช้
```java
    addBtn.perform(click());
    okBtn.perform(click());
    buttonGotoList.perform(click());
    editTextName.perform(replaceText("Ying"), closeSoftKeyboard());
    editTextAge.perform(replaceText("20"), closeSoftKeyboard());
```

***

เพิ่มเติม
[Espresso Test Recorder](http://www.somkiat.cc/espresso-test-recorder-for-android/)
