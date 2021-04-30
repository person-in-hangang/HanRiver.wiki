### Firebase
Firebase is sdajkflsadkjflas

## Add Firebase to Android project

### Step 1. Create a Firebase project

### Step 2. Register your App with Firebase

### Step 3. Add Firebase configuration File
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

### Step 4. Add Firebase SDKs to your app



This explanation is [referenced](https://firebase.google.com/docs/android/setup?hl=ko).