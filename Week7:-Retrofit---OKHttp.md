### Android Network Library
• HttpsURLConnection (Official)<br>
• Volley<br>
• Retrofit + OKHttp<br>
• Fast Android Networking<br>

### * Retrofit 
สามารถรองรับ Include Run in Background Thread, GSON/JACKSON, Support RxJava, Support REST Api !!!
```
Background process: ทำอะไรไว้ข้างหลังได้แต่เปลืองแบต เช่น เปิดเน็ตมือถือ, นาฬิกาปลุก
```
### * JSON vs XML
**JSON:** เก็บข้อมูลเป็น Key-Value ทำให้อ่านง่าย ประหยัด Bandwidth
**XML:** เก็บข้อมูลเป็น Hierarchy Tag ทำให้อ่านยาก เปลือง Bandwidth


***
# Workshop
## ขออนญาติเชื่อมต่อ Internet ใน Manifest file<br>
```xml 
<uses-permission android:name="android.permission.INTERNET"/> 
```

## Add Retrofit Library เพื่อโหลดข้อมูลจาก Internet
```
ใส่ใน dependencies ไฟล์ build.gradle(app)
    compile 'com.squareup.retrofit2:retrofit:2.3.0'
    compile 'com.google.code.gson:gson:2.8.1'
    compile 'com.squareup.retrofit2:converter-scalars:2.3.0'
    compile 'com.squareup.retrofit2:converter-gson:2.3.0' 
```
## เชื่อมต่อ api ด้วย Retrofit
### สร้าง class แบบ Interface
```java
public interface LazyInstagramApi {
    
    String BASE = "https://us-central1-retrofit-course.cloudfunctions.net";
    @GET("/getProfile")
    Call<String> getProfile(@Query("user") String userName);

    //จะเอา/getProfile ต่อ https://us-central1-retrofit-course.cloudfunctions.net
    //mapตัวแปร user จากข้อมูลกับ userName ใน Codeเรา

}
```
### สร้างส่วนเชื่อมต่อ Retrofit สำหรับดึงข้อมูลจาก Api
ในหน้า MainActivity
```java
    private void getUserProfile(String usrName) {

        OkHttpClient client = new OkHttpClient
                                .Builder()
                                .build();

        Retrofit retrofit = new Retrofit.Builder()
                                .baseUrl(LazyInstagramApi.BASE)
                                .client(client)
                                .addConverterFactory(ScalarsConverterFactory.create())
                                .build();

        //สร้างการเชื่อมต่อ = factory
        LazyInstagramApi lazyInstagramApi
                = retrofit.create(LazyInstagramApi.class);

        //เรียกใช้
        Call<String> call = lazyInstagramApi.getProfile(usrName);
        call.enqueue(new Callback<String>() {
            @Override
            public void onResponse(Call<String> call, Response<String> response) {
                if (response.isSuccessful()) {
                    String result = response.body();
                    TextView textName = (TextView) findViewById(R.id.textUser);
                    textName.setText(result);
                }
            }

            @Override
            public void onFailure(Call<String> call, Throwable t) {

            }
        });
    }
```
เวลาเรียกดู  `getUserProfile("android");` ใน onCreate