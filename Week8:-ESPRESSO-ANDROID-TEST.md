![](https://image.slidesharecdn.com/automation-test-for-mobile-android-160523150403/95/automation-test-for-android-14-638.jpg?cb=1464016258)


### Unit test 
เป็นการ test functional ของระบบในแต่ละส่วนย่อยๆเพื่อให้แน่ใจว่าแต่ละส่วนทำงานได้ถูกต้อง
### Integration test 
เป็นการนำแต่ละ unit มาประกอบกันและทดสอบการติดต่อระหว่าง unit ว่าสามารถทำงานได้ถูกต้อง
End to end test เป็นการทดสอบระบบในภาพรวมโดยนำแต่ละส่วนของระบบมาประกอบกันให้สมบูรณ์ และทดสอบระบบประหนึ่งเป็น ผู้ใช้ของระบบ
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