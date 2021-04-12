# Fall Detection & Drown Prediction in Han River

## Graduation Project

video link~~


***

## Abstract
The Han River is a popular resting place, but there are often people who make tragic choices. Rescue work to save such people is very important. In this document, we propose a project that can help rescue work when a person falls from the Han River bridge. First, detector detects people only and automatically detects people falling and notifies them. It also provides information on the time when a person has fallen and prediction point of a person's fall through tracking. In addition, a graph showing the current status of projection over the past six months and the percentage of projection by bridge can be found. This project will be of great help to the faster structure.

***

## Demo

### 1. Camera on the bridge (Camera 1)

> * recognize fallen person
> * send picture to server

![detect](https://user-images.githubusercontent.com/64126706/114375943-27482e00-9bc0-11eb-81b3-292386bf75b1.png)<img src="https://user-images.githubusercontent.com/64126706/114375943-27482e00-9bc0-11eb-81b3-292386bf75b1.png" width="48">{: width="300px" height="180px"}
![detect](https://user-images.githubusercontent.com/64126706/114375996-34fdb380-9bc0-11eb-97be-5006d3e22687.png){: width="300" height="180"}



### 2. Server

> * measure fallen person's height at picture sent by Camera 1
> * send pictures send from Camera 1 and Camera 2 to app
> * send fallen time and fallen person's information to app

![server](https://user-images.githubusercontent.com/64126706/114375398-8f4a4480-9bbf-11eb-85ab-6177f744e257.png){: width="300" height="180"}
![server](https://user-images.githubusercontent.com/64126706/114375460-9f622400-9bbf-11eb-93c4-7aa2dafe05fe.png){: width="180" height="150"}



### 3. Camera under the bridge (Camera 2)

> * tracking fallen person
> * record trajectory
> * send picture to server

![tracking](https://user-images.githubusercontent.com/64126706/114376082-45ae2980-9bc0-11eb-8ea4-03c08d575980.png){: width="300" height="180"}
![tracking](https://user-images.githubusercontent.com/64126706/114375744-f36d0880-9bbf-11eb-84e1-e8a2154e8f1c.png){: width="300" height="180"}



### 4. App

> * display pictures and person information sent by server
> * can reset the screen
> * can check the map marked location installed cameras
> * display graphs of fall information from the last 6 months

![app](https://user-images.githubusercontent.com/64126706/114375515-b0129a00-9bbf-11eb-8b9b-99572d24e415.png){: width="100" height="220"}
![app](https://user-images.githubusercontent.com/64126706/114375536-b7d23e80-9bbf-11eb-8fb2-f1f04a34023a.png){: width="100" height="220"}
![app](https://user-images.githubusercontent.com/64126706/114375587-ca4c7800-9bbf-11eb-8b9f-73c0432fd1ca.png){: width="100" height="220"}