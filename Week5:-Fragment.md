# Fragment 
- ช่วยจัดหน้าเป็นGroup แปะที่หน้า Activity
- Fragment สามารถวางซ้อนกันหลายๆชั้น บน Activirty ได้ 
- เมื่อ Fragment ซ้อนกันเยอะๆ Fragment ที่อยู่ลึกๆ จะตายเก็บไว้ในประวัติแทนเพื่อให้ไม่กิน Ram
- เมื่อกด Back กลับถึงหน้าที่มันตาย มันจะทำการเช็ตประวัติ >> กลับเป็น Fragment


- Declaratively ประกาศใน .xml files โดยใ  tag <Fragment>
- Programmatically ประกาศเป็น instance ได้โดยการใช้  FragmentManager

### MANUAL CREATING A FRAGMENT
1. Create Fragment Layout.xml 
2. Create Fragment class
3. Extends Fragment
4. Override onCreateView
5. Inflate fragment layout to Fragment class



***

### ตัวอย่าง
สร้าง Fragment
หน้า MainFragment.java >>> import android.support.v4.app.Fragment;
ที่ fragment_main.xml
``` java
    <TextView
        android:id="@+id/mainTextView"
        android:textSize="36dp"
        android:name="jirpinya.jirpinya58070014.kmitl.a01_lab05_workshop.fragment.MainFragment"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:text="@string/hello_blank_fragment" />
```

### วิธีที่ 1
ที่หน้า activity_main.xml
``` java
    <fragment
        android:id="@+id/fragmentContainer"
        android:name="jirpinya.jirpinya58070014.kmitl.a01_lab05_workshop.fragment.MainFragment"
        android:layout_width="368dp"
        android:layout_height="495dp"
        tools:layout="@layout/fragment_main"
        tools:layout_editor_absoluteY="8dp"
        tools:layout_editor_absoluteX="8dp" />
````

### วิธีที่ 2
เรียก MainFragment() ที่หน้า Main.java
ที่หน้า MainActivity
``` java
        FragmentManager fragmentManager = getSupportFragmentManager();
        fragmentManager.beginTransaction()
                .add(R.id.fragmentContainer, new MainFragment())
                .commit();
```

ที่หน้า activity_main.xml
``` java
    <FrameLayout
        android:id="@+id/fragmentContainer"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:background="@color/colorAccent" />
```

***

### การใช้งานแบบออกเป็น 2 แบบ 
1. Replace : เอาตัวใหม่มาแทนที่
2. Backstact : เรียงซ้อนเป็นชั้นๆ

- Replace จะการ pop Fragment ตัวบนสุด
- Add จะซ้อนทับตัวเดิม