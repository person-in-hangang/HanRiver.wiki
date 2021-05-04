## Firebase
Firebase is a mobile application development platform owned by Google. It stores data in JSON form in a fast and easy NoSQL cloud database and synchronizes it to the client in real time. It also supports Real Timestream Protocol (RTSP) databases, unlike other databases. And Firebase provides a server administrator page, or console, to increase convenience at the app server management level.

## Add Firebase to Android project

### Step 1. Create a Firebase project
Make new project in [Firebase Console](https://console.firebase.google.com/)

<img src="https://user-images.githubusercontent.com/64126706/116666400-e03aa500-a9d5-11eb-807c-13cc6da22777.png" width="300">

### Step 2. Register App with Firebase
1. Click the **Android** icon or **Add app** to launch the setup workflow

<img src="https://user-images.githubusercontent.com/64126706/116669328-686e7980-a9d9-11eb-97fd-c8d54c689186.png" width="380">

2. Enter **android package name**, **app nickname** and d**ebug signing certificate SHA-1**

<img src ="https://user-images.githubusercontent.com/64126706/116670446-b33cc100-a9da-11eb-8db3-1eee684372b9.png" width = "500">

### Step 3. Add a Firebase configuration File
1. Download **google-services.json** file

2. Move the configuration file to the **app's module directory (app-level)**

3. Set **build.gradle(Project)**
```
buildscript {
    
    repositories {
        google()
        jcenter()

    }
    dependencies {
        classpath 'com.android.tools.build:gradle:3.6.3'
        classpath 'com.google.gms:google-services:4.3.3'


        // NOTE: Do not place your application dependencies here; they belong
        // in the individual module build.gradle files
    }
}

allprojects {
    repositories {
        google()
        jcenter()
        
    }
}
```

4. Set **build.gradle(App)**
```
apply plugin: 'com.android.application'
apply plugin: 'com.google.gms.google-services'  // Google Service Plugin

android {
    compileSdkVersion 29
    buildToolsVersion "29.0.3"
```

### Step 4. Add Firebase SDKs to app
1. Declare the **dependencies **for the Firebase products in app (**build.gradle(App)**)
```
dependencies {
    ...

    implementation 'com.google.firebase:firebase-database:19.4.0'
    ...
}
```

2. Sync the app


This explanation is [referenced](https://firebase.google.com/docs/android/setup?hl=ko).
