## Detection Camera


## Tracking Camera
[Tracker](https://github.com/longpth/Android-Object-Tracking-OpenCV)

## Server


## Notice App
### Notice


### Graph
The notice app's graph tab provide drown information using database.

<img src="https://user-images.githubusercontent.com/64126706/116655223-ad88b080-a9c5-11eb-9bdb-4a84b60f4a5f.png" width="300">

With [Firebase](https://firebase.google.com/), this application show graphs containing accident information.
1. graph showing the status of fall over the past six months
2. a pie graph showing the status of fall by bridge

What is used here is the realtime database. The Firebase project was created and connected to the Android device (camera 1 & notice app). We used realtime DB to upload and download the data. When camera 1 uploads the drown information into the realtime DB, the notice app takes the information on its own. Camera 1 uploads date, time, and location of the bridge information to the database whenever a drown sign is detected. The notice app then takes the data, organizes them by date, and produces two graphs. Graphs are made with information from the last six months.