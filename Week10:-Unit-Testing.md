## Agile Testing
![](http://69.164.212.71/wp-content/uploads/2015/03/Agile-Testing-Quadrants.png)

## Mobile Testing with Android
- **UI Testing test ** :ตามโฟลที่ใช้งานจริงๆ ทำงานแล้วสำเร็จ
- **UI-less Testing**
- **Unit Testing** ครอบคลุมส่วนอื่นๆที่ไม่ได้ใช้ด้วย เช็คทั้งสำเร็จ / ไม่สำเร็จ
- **Espresso/UI Automator**
- **Instrumentation test**
- **JUnit + Mockito**

Unit testing
/app/src/androidTesting
/app/src/**test**
อยู่ในfloder test เพื่อจะได้ไม่อยู่ใน apk

### ที่หน้า build.gradle(APP)
```java
...
apply plugin: 'jacoco' //import jacoco

android {
    ...
    }
    buildTypes {

        //-- เปิดการบันทึกผล Coverage --//
        debug {
            testCoverageEnabled true
        }
        ...
    }
}

//---- ประกาศ jacoco version ----//
jacoco {
    toolVersion = "0.7.4+"
}

dependencies {
    ...
}

//---- เพื่อสร้าง Full Coverage ----//
task fullCoverageReport(type: JacocoReport) {
    dependsOn 'createDebugCoverageReport'
    dependsOn 'testDebugUnitTest'
    reports {
        xml.enabled = true
        html.enabled = true
    }

    //ส่วนที่ไม่เอา
    def fileFilter = ['**/R.class', '**/R$*.class', '**/BuildConfig.*', '**/Manifest*.*',
                      '**/*Test*.*', 'android/**/*.*',
                      '**/*_MembersInjector.class',
                      '**/Dagger*Component.class',
                      '**/Dagger*Component$Builder.class',
                      '**/*_*Factory.class',
                      '**/*ComponentImpl.class',
                      '**/*SubComponentBuilder.class']
    def debugTree = fileTree(dir: "${buildDir}/intermediates/classes/debug", excludes: fileFilter)
    def mainSrc = "${project.projectDir}/src/main/java"

    sourceDirectories = files([mainSrc])
    classDirectories = files([debugTree])
    executionData = fileTree(dir: "$buildDir", includes: [
            "jacoco/testDebugUnitTest.exec",
            "outputs/code-coverage/connected/*coverage.ec"
    ])
}
```
### # RUN:<ที่ Terminal >
./gradlew fullCoverageReport
### # VIEW REPORT:
 app/build/reports/jacoco/fullCoverageReport/html/**index.html**
จะได้ประมาณนี้ ~~
![](http://www.lorenzobettini.it/wp-content/uploads/2017/02/jacoco-report.png)