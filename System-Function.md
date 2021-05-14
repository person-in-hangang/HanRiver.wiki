# Detection Camera


# Tracking Camera
We implemented tracking using [this open source](https://github.com/longpth/Android-Object-Tracking-OpenCV). However, this open source required the user to drag the object to be tracked directly. But our project had to automatically target people and track them. So we put a detector that automatically detects peole in front of tracking. As a result, camera number 2 detects only humans and extracts bounding boxes. Then put the bounding box in the tracker and start tracking. 
When tracking, the bounding box becomes smaller and smaller as people move away from the camera. At this time, set the box size in advance to recognize that a person has fallen into the water, and stop tracking when the box size is reached.
 
<img src ="https://user-images.githubusercontent.com/64126706/116671746-41657700-a9dc-11eb-8c38-49554d3d94f8.png" width = "350">

This box size was determined through experiments. In fact, the experiment was conducted with blue cloth and dolls because it could not be carried out in the Han River. After dropping the doll on a blue cloth several times, I calculated the box size shown on the tracker whenever the doll fell. And I got the average box size through the calculated box sizes.

<img src ="https://user-images.githubusercontent.com/64126706/116671890-74a80600-a9dc-11eb-9b02-e0b88e836440.png" width="330">

However, since the box size calculated here is based on dolls, the final box size was determined by calculating the ratio of dolls to people.

Camera 2 also makes a picture showing what path a person fell until they fell into the water and sends it to the server. The basic picture is the moment when a person was first recognized on camera 2. On top of that, it saves all tracked paths and draws a trajectory. The trajectory is made of bounding boxes. The bounding box of the first time a person was recognized is blue and the bounding box of the moment when he fell into the water is red. And the bounding box is black during the falling. Then, a picture of the trajectory is made like this way.

<img src="https://user-images.githubusercontent.com/64126706/118222473-b051ce00-b4ba-11eb-9c69-788b2c0355fb.png" width="400">

This picture and location info of fallen point are sent to server.

> Tracker performance was important to track the falling person well. Therefore, we chose CSRT, the best performing tracker, after trying all 8 trackers provided in openCV 3.4.8. Several trackers, such as MedianFlow and KCF, missed objects while tracking or failed to follow fast-moving objects to the end. However, CSRT does not miss objects and follows objects that move fast without any problems.

# Server


# Notice App
## Notice


## Graph
The notice app's graph tab provide drown information using database.

<img src="https://user-images.githubusercontent.com/64126706/116655223-ad88b080-a9c5-11eb-9bdb-4a84b60f4a5f.png" width="300">

With [Firebase](https://firebase.google.com/), this application show graphs containing accident information.
1. graph showing the status of fall over the past six months
2. a pie graph showing the status of fall by bridge

What is used here is the realtime database. The Firebase project was created and connected to the Android device (camera 1 & notice app). We used realtime DB to upload and download the data. When camera 1 uploads the drown information into the realtime DB, the notice app takes the information on its own. Camera 1 uploads date, time, and location of the bridge information to the database whenever a drown sign is detected. The notice app then takes the data, organizes them by date, and produces two graphs. Graphs are made with information from the last six months.