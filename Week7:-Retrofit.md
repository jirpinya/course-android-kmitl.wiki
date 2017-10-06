## Android Network Library
• HttpsURLConnection (Official)<br>
• Volley<br>
• Retrofit + OKHttp<br>
• Fast Android Networking<br>

## * Retrofit 
สามารถรองรับ Include Run in Background Thread, GSON/JACKSON, Support RxJava, Support REST Api !!!
```
Background process: ทำอะไรไว้ข้างหลังได้แต่เปลืองแบต เช่น เปิดเน็ตมือถือ, นาฬิกาปลุก
```
## * JSON vs XML
**JSON:** เก็บข้อมูลเป็น Key-Value ทำให้อ่านง่าย ประหยัด Bandwidth
**XML:** เก็บข้อมูลเป็น Hierarchy Tag ทำให้อ่านยาก เปลือง Bandwidth

## * RecyclerView
```
ประกอบด้วย
1. RecyclerView เป็นวิวหลัก
3. Adapter เป็นตัวจัดการวิว
2. ItemView เป็นวิวย่อย ที่แสดงแต่ละอัน
```

***
***

# Workshop
## - ขออนุญาติเชื่อมต่อ Internet ใน Manifest file<br>
```xml 
<uses-permission android:name="android.permission.INTERNET"/> 
```

## - Add Retrofit Library เพื่อโหลดข้อมูลจาก Internet
```
ใส่ใน dependencies ไฟล์ build.gradle(app)
    compile 'com.squareup.retrofit2:retrofit:2.3.0'
    compile 'com.google.code.gson:gson:2.8.1'
    compile 'com.squareup.retrofit2:converter-scalars:2.3.0'
    compile 'com.squareup.retrofit2:converter-gson:2.3.0' 
```
## - เชื่อมต่อ api ด้วย Retrofit
### * สร้าง class แบบ Interface
```java
public interface LazyInstagramApi {
    
    String BASE = "https://us-central1-retrofit-course.cloudfunctions.net";
    @GET("/getProfile")
    Call<String> getProfile(@Query("user") String userName);

    //จะเอา/getProfile ต่อ https://us-central1-retrofit-course.cloudfunctions.net
    //mapตัวแปร user จากข้อมูลกับ userName ใน Codeเรา

}
```
### * สร้างส่วนเชื่อมต่อ Retrofit สำหรับดึงข้อมูลจาก Api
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
เวลาเรียกดู  `getUserProfile("nature");` ใน onCreate
### แต่!!!! 
จะเอามาเป็น String ยาวๆดังนั้นเปลี่ยน โดยการสร้าง class UserProfile สิ่งที่เรียกต้องเป็น subset ใน Json file และใช้ชื่อตัวแปรตรงกัน 

**สร้าง class UserProfile**
```java
public class UserProfile {
    private  String user;

    public String getUser() {
        return user;
    }

    public void setUser(String user) {
        this.user = user;
    }
}
```
**ที่หน้า LazyInstagramApi**
```java
public interface LazyInstagramApi {

    String BASE = "https://us-central1-retrofit-course.cloudfunctions.net";

    @GET("/getProfile")
    Call<UserProfile> getProfile(@Query("user") String user);
    //จาก Call<String> getProfile(@Query("user") String userName);
    //ผลลัพธ์เป็น Object
}
```

**ที่หน้า main**
```java
    private void getUserProfile(String usrName) {

        OkHttpClient client = new OkHttpClient
                                .Builder()
                                .build();

        Retrofit retrofit = new Retrofit.Builder()
                                .baseUrl(LazyInstagramApi.BASE)
                                .client(client)
                                .addConverterFactory(
                                        GsonConverterFactory.create())  
                                        //แก้จาก ScalarsConverterFactory เป็น GsonConverterFactory
                                .build();

        //สร้างการเชื่อมต่อ = factory
        LazyInstagramApi lazyInstagramApi
                = retrofit.create(LazyInstagramApi.class);

    //------------------------------------ แก้!!!! ------------------------------------//
        Call<UserProfile> call = lazyInstagramApi.getProfile(usrName);
        call.enqueue(new Callback<UserProfile>() {
            @Override
            public void onResponse(Call<UserProfile> call, Response<UserProfile> response) {
                if (response.isSuccessful()) {
                    UserProfile userProfile = response.body();
                    TextView textName = (TextView) findViewById(R.id.textUser);
                    textName.setText("@"+userProfile.getUser());
                }
            }

            @Override
            public void onFailure(Call<UserProfile> call, Throwable t) {

            }
        });
    //----------------------------------------------------------------------------------//

    }
```
## - แสดงรูป Profile
ใช Library (Glide) ช่วยในการ โหลดรูปจาก Internet
**เพิ่ม build.gradle ของ Project**
```
allprojects {
     repositories {
     jcenter()
     mavenCentral()
     maven { url 'https://maven.google.com' }
}
```
**เพิ่ม build.gradle ของ App**
```
compile 'com.github.bumptech.glide:glide:4.1.1'
annotationProcessor 'com.github.bumptech.glide:compiler:4.1.1' 
```
```java
    @Override
    public void onResponse(Call<UserProfile> call, Response<UserProfile> response) {
        if (response.isSuccessful()) {
            UserProfile userProfile = response.body();
            TextView textName = (TextView) findViewById(R.id.textUser);
            textName.setText("@"+userProfile.getUser());

            //---------------------------------เพิ่ม------------------------------------//
            ImageView imageProfile = (ImageView) findViewById(R.id.imageProfile);
            Glide.with(MainActivity.this).load(userProfile.getUrlProfile()).into(imageProfile);

        }
    }
```
เพิ่ม UrlProfile ใน class UserProfile
```java
    private String urlProfile;

    public String getUrlProfile() {
        return urlProfile;
    }

    public void setUrlProfile(String urlProfile) {
        this.urlProfile = urlProfile;
    }
```

***

## - RecyclerView
เพิ่มที่ build.gradle(app)
```
    compile 'com.android.support:recyclerview-v7:26.1.0'
````
เพิ่ม 
```xml
<android.support.v7.widget.RecyclerView
     android:id="@+id/list"
     android:layout_width="match_parent"
     android:layout_height="0dp"
     android:layout_marginTop="8dp"
     android:layout_weight="1" /> 
```
สร้าง class **PostAdapter** ไว้เป็นแหล่งข้อมูลของ RecyclerView
```java

class Holder extends RecyclerView.ViewHolder{

    public ImageView image;

    public Holder(View itemView){
        super(itemView);
        image = (ImageView) itemView.findViewById(R.id.image);  //เอา image ผูก holder
    }
}

public class PostAdapter extends RecyclerView.Adapter<Holder>{
    private Context context;   //Adapter ของ Holder

    //ข้อมูล
    String[] data = {
            "https://raw.githubusercontent.com/iangkub/gitdemo/master/nature/n1.jpg",
            "https://raw.githubusercontent.com/iangkub/gitdemo/master/nature/n2.jpg",
            "https://raw.githubusercontent.com/iangkub/gitdemo/master/nature/n3.jpg",
            "https://raw.githubusercontent.com/iangkub/gitdemo/master/nature/n4.jpg",
            "https://raw.githubusercontent.com/iangkub/gitdemo/master/nature/n5.jpg"

    };

    //รับ context จากหน้า main
    public PostAdapter(Context context) {
        this.context=context;
    }

    //Holder item มาจากไหนเอา itemView ยัดใส่
    @Override
    public Holder onCreateViewHolder(ViewGroup parent, int viewType) {
        LayoutInflater inflater =
                LayoutInflater.from(parent.getContext());
        View itemView =
                inflater.inflate(R.layout.post_item, null, false);

        Holder holder = new Holder(itemView); //วิธีนี้จะใช้ memory เท่าที่แสดงบนหน้าจอ ประหยัด!!!
        return holder;
    }

    @Override
    public void onBindViewHolder(Holder holder, int position) {
        ImageView image = holder.image;
        Glide.with(context).load(data[position]).into(image); //ยัดรูปลง Holder

    }

    //บอกว่าเรามีข้อมูลเท่าไหร่
    @Override
    public int getItemCount() {
        return data.length;
    }

}

```
ที่หน้า main ใน onCreate
```java
   //ส่ง context ไป PostAdapter
   PostAdapter postAdapter = new PostAdapter(this);

   RecyclerView recyclerView = (RecyclerView) findViewById(R.id.list);
   recyclerView.setLayoutManager(new GridLayoutManager(this,3));    //แบ่งซ้ายไปขวา 3 = 3 column (ถ้าเป็น Linear บนลงล่าง)
   recyclerView.setAdapter(postAdapter);  //ยัดPostAdapter ให้แสดงบน recyclerView
```