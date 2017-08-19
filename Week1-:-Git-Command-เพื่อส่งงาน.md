**### การส่งงาน**

ไฟล์ที่ห้าม Push ขึ้น Git เป็นอันขาด!!!
``` 
.idea .DS_Store
```
Build โดยที่เราสามารถป้องกันไฟล์เหล่านี้ได้ โดยการกรอกชื่อไฟล์ที่ไม่ต้องการ Push ขึ้น Git ไว้ใน .gitignore

### Git Command
``` 
git clone https://github.com/jirpinya/course-android-kmitl.git

pwd                                //แสดงไดเร็กทอรีปัจจุบัน
cd course-android-kmitl            //เปลี่ยนไดเร็กทอรีปัจจุบัน
mkdir lab01                        //สร้าง directory ชื่อ lab01 ในห้องปัจจุบัน

git add .                          //add ไฟล์ทั้งหมด
git reset HEAD lab01/Test/.idea    // ลบไฟล์
git status                         // เพื่อดูว่าตอนนี้มีไฟล์ไหนกำลังจะส่งขึ้นไปใน git

*** ไฟล์ .gitignore นั้น เราสร้างมันขึ้นมา และกำหนดเองได้ว่า ไฟล์ไหนบ้าง ที่ไม่อยากให้ Git มายุ่ง~!!
touch .gitignore                   // ใช้สำหรับสร้างไฟล์เปล่า
vi .gitignore
(กด 'A' to INSERT insert constraint esc to exit mode ':wq' exit)
git add .

git commit -m "Your message"
git push origin master             //Push ไฟล์ขึ้น Server

```



```
cd Desktop/

git clone https://github.com/jirpinya/course-android-kmitl.git 
                            >>> มันจะclone Floder course-android-kmitl ที่หน้าDesktop 
                            >>> สร้าง Floderโปรเจคที่จะส่ง ก็อบไฟล์โปรเจคมาใส่

cd course-android-kmitl/    >>> เข้าไปในโฟลเดอร์
git status                  //แสดงไฟล์ที่ยังไม่ได้อัพ
git add .                   //Addไฟล์ทั้งหมด
git status
git commit -m "Lab 02"
git push origin master
```