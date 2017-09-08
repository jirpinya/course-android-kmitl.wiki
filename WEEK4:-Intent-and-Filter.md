# Intent 
: มาตราฐานใน android จากหน้าหนึ่งไปอีกหน้าหนึ่ง หรือไปยังออกไปแอปนอกที่อยู่ใน device ของเรา
มี 2 แบบ <br><br>
**1.EXPLICIT INTENT** เปิดหน้าหนึ่งไปหน้าหนึ่ง
```
หน้าแรก
    Intent intent = new Intent(SecondActivity.this, MainActivity.class);
    startActivity(intent); //ต้อง start ก่อนถึงจะเริ่มทำงาน
```
```
หน้าอื่นๆที่ไม่ใช่หน้าแรก
    finish(); //กลับไปหน้าก่อนหน้า 
```
```
***เพิ่มเติม สำหรับหน้าอยากให้แสดงแค่รอบเดียวกดมาอีกครัง --> ปิดแอป
   startActivity(intent);
   finish();
```
<br>

**2.IMPLICIT INTENT**
เมื่อ start Android System จะเช็คเงื่อนไขว่า app ไหนใน device ตรงกับเงื่อนไข
intent.putExtra("xValue", 30); //ส่งค่า
int x = getIntent().getIntExtra("xValue", 0);

```
ตัวอย่าง:
        TextView tvValueX = (TextView) findViewById(R.id.tvValueX);
        int x = getIntent().getIntExtra("xValue", 0);
        tvValueX.setText(String.valueOf(x)); //TextView แสดงผลเป็น String ต้องแปลงint>>string
```

***

## * SERIALIZABLE 
copy model ใส่ Extra<br>

**ตัวอย่างจากในClass Room**

class DotSerializable **implements Serializable**
```
หน้า main 
        final DotSerializable dotSerializable = new DotSerializable();
        dotSerializable.setCenterX(150);
        dotSerializable.setCenterY(150);
        dotSerializable.setColor(Color.RED);
        dotSerializable.setRadius(30);

        intent.putExtra("dotSerializable", dotSerializable);  //ส่งค่า
```
```
หน้า second
        TextView tvDot = (TextView) findViewById(R.id.tvDot);
        DotSerializable dotSerializable = (DotSerializable) getIntent().getSerializableExtra("dotSerializable");
        tvValueX.setText(String.valueOf(x));

        tvDot.setText("centerX : " + dotSerializable.getCenterX() +
                "centerY :" + dotSerializable.getCenterY() +
                "Radius : " + dotSerializable.getRadius());

        tvDot.setTextColor(dotSerializable.getColor());

ปล.ใช้  tvDot.setText(dotSerializable.toString()); >>> แสดงค่าที่รับเข้ามาวิธีนี้ก้ได้
```

## * PARCELABLE
คล้ายๆ SERIALIZABLE extraแค่ค่า เวลาอ่านจะอ่านเรียงตามลำดับ
class DotParcelable **implements Parcelable**
```
หน้า main 
        final DotParcelable dotParcelable = new DotParcelable(150,150,50);  //เขียนเข้าmethod public voidwriteToParcel(Parcel dest, int flags) เรียงตามลำดับ
        intent.putExtra("dotParcelable", dotParcelable);
```
```
หน้า second
       TextView tvDot = (TextView) findViewById(R.id.tvDot);
       DotParcelable dotParcelable = getIntent().getParcelableExtra("dotParcelable");
       tvDot.setText("CenterX : " + dotParcelable.getCenterX() + "\nCenterY : " + dotParcelable.getCenterY() + 
                     "\nRadius : " + dotParcelable.getRadius());
```
    
