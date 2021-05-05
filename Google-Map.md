## Google Map
Google offers a wide range of services, and Android developers are free to use Google's services to develop apps through a series of procedures. Among them, Google Map is the easiest and most useful to use. If you want to use this api, you have to log in the google cloud platform.

## How to install

### Step 1. Create a project
After login, go to Console. And create new project.

<img src="https://user-images.githubusercontent.com/64126706/117135247-a3115100-ade1-11eb-882f-4c89543f5cc3.png" width="600">
<img src="https://user-images.githubusercontent.com/64126706/117135338-c2a87980-ade1-11eb-84b5-280ce474d4ea.png" width="400">

### Step 2. Get an API keyEnable the APIs or SDKs to use with project on Cloud Console
Enter the user authentication information and get an API key.

<img src="https://user-images.githubusercontent.com/64126706/117139644-73654780-ade7-11eb-92e6-1e6fef085132.png" width="750">
<img src="https://user-images.githubusercontent.com/64126706/117139976-c9d28600-ade7-11eb-8c07-4b2bf04419d3.png" width="400">
<img src="https://user-images.githubusercontent.com/64126706/117141401-73fedd80-ade9-11eb-81d3-dc541586e0e8.png" width="80">

Then check Android in application restrictions. And enter package name and digital fingerprints in usage limits of Android app.

<img src="https://user-images.githubusercontent.com/64126706/117140170-11f1a880-ade8-11eb-8480-533cdd012e95.png" width="500">

### Step 3. Enable the APIs or SDKs to use with project on Cloud Console
Open Android studio and download Google Play services in SDK Tools.

<img src="https://user-images.githubusercontent.com/64126706/117143372-b88b7880-adeb-11eb-887e-9a50021d3cb7.png" width="700">

### Step 4. Code part
Set **build.gradle**.
```
dependencies {
    ...
    implementation 'com.google.android.gms:play-services-maps:17.0.0'
    ...
}
```
Add **API key** value and **required properties**.
```
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.example.notice">
    ...
    <uses-permission android:name="android.permission.INTERNET" />

    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION"/>
    <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION"/>
    ...
    ...
        <meta-data
            android:name="com.google.android.geo.API_KEY"
            android:value="google_maps_api" />
```
And make up the **layout**.
```
<?xml version="1.0" encoding="utf-8"?>
<fragment xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:map="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:id="@+id/map"
    android:name="com.google.android.gms.maps.SupportMapFragment"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".MapsActivity" />
```

<img src="https://user-images.githubusercontent.com/64126706/117141401-73fedd80-ade9-11eb-81d3-dc541586e0e8.png" width="200">

You can refer to [this](https://developers.google.com/maps/gmp-get-started#create-billing-account).