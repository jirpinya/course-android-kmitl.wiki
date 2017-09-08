# Intent 
: มาตราฐานใน android จากหน้าหนึ่งไปอีกหน้าหนึ่ง หรือไปยังออกไปแอปนอกที่อยู่ใน device ของเรา
มี 2 แบบ 
**1.EXPLICIT INTENT** เปิดหน้าหนึ่งไปหน้าหนึ่ง
```
Intent intent = new Intent(SecondActivity.this, MainActivity.class);
startActivity(intent); //ต้อง start ก่อนถึงจะเริ่มทำงาน
```
```
finish(); //กลับไปหน้าก่อนหน้า
```
**2.IMPLICIT INTENT**
เมื่อ start Android System จะเช็คเงื่อนไขว่า app ไหนใน device ตรงกับเงื่อนไข

intent.putExtra("xValue", 30); //ส่งค่า
int x = getIntent().getIntExtra("xValue", 0);

ตัวอย่าง:
        TextView tvValueX = (TextView) findViewById(R.id.tvValueX);
        int x = getIntent().getIntExtra("xValue", 0);
        tvValueX.setText(String.valueOf(x)); //TextView แสดงผลเป็น String ต้องแปลงint>>string