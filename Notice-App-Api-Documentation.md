# Notice
# Server
### RealtimeFragment.java
<img src="https://user-images.githubusercontent.com/64126706/117408139-7298f680-af4a-11eb-94e8-8e73400998d8.png" width="800">

## connect()

**Receive Picture just before a person fell off a bridge.**

* parameter : none
* return : none

## connect2()

**Receive information of fallen person.**

* parameter : none
* return : none

## connect3()

**Receive Prediction of drown point.**

* parameter : none
* return : none

## connect4()

**Receive trajectory picture.**

* parameter : none
* return : none

## setFrag(int n)

**If the info of camera 1, this function shows picture of person on the bridge and person's information. And if the info of camera 2, it shows trajectory picture and location information.**

* parameter : camera number (camera 1 - on the bridge / camera 2 - under the bridge)
* return : none

# Google Map
### MapsActivity.java
<img src = "https://user-images.githubusercontent.com/64126706/117403835-c9e79880-af43-11eb-8f95-c82c9acb5588.png" width="500">

## onMapReady(GoogleMap googleMap)

**Put location on the map according to the latitude, longitude informations MainActivity.java sent to this Activity(MapsActivity.java).**

* parameter : google map
* return : none
***
# Graph
## Firebase
### ReportFragment.java
<img src="https://user-images.githubusercontent.com/64126706/117403138-aa03a500-af42-11eb-83bb-c12997b28499.png" width="300">
<img src="https://user-images.githubusercontent.com/64126706/117403198-c30c5600-af42-11eb-9655-c16a4f8d8ea2.png" width="300">

## onDataChange(DataSnapshot dataSnapshot)

**After receiving the data from the Firebase, this function put the data into each of the fallen people and bridge arrays to create a graph.**

* parameter : data of fallen person info and bridge info
* return : none

## list()

**Using data from the last six months, this function creates a line graph and a pie chart.**
**The line graph shows the change in the number of fallen people, and the pie chart shows the status of fallen by bridge.**

* parameter : none
* return : none