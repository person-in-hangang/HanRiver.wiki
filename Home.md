# Fall Detection & Drown Prediction in Han River

## Graduation Project

video link : https://youtu.be/liFreBQtg6E

***

## Abstract
The Han River is a popular resting place, but there are often people who make tragic choices. Rescue work to save such people is very important. In this document, we propose a project that can help rescue work when a person falls from the Han River bridge. First, detector detects people only and automatically detects people falling and notifies them. It also provides information on the time when a person has fallen and prediction point of a person's fall through tracking. In addition, a graph showing the current status of projection over the past six months and the percentage of projection by bridge can be found. This project will be of great help to the faster rescue.

***

## Demo

### 1. Camera on the bridge (Camera 1)

> * recognize fallen person
> * send picture to server

<img src="https://user-images.githubusercontent.com/64126706/114375943-27482e00-9bc0-11eb-81b3-292386bf75b1.png" width="300">
<img src="https://user-images.githubusercontent.com/64126706/114375996-34fdb380-9bc0-11eb-97be-5006d3e22687.png" width="300">
<img src="https://user-images.githubusercontent.com/64126706/115989981-ead2f400-a5fb-11eb-8d7d-0ff7ab26b170.png" width="100">



### 2. Server

> * measure fallen person's height at picture sent by Camera 1
> * send pictures send from Camera 1 and Camera 2 to app
> * send fallen time and fallen person's information to app

<img src="https://user-images.githubusercontent.com/64126706/114375398-8f4a4480-9bbf-11eb-85ab-6177f744e257.png" width="400">
<img src="https://user-images.githubusercontent.com/64126706/114375460-9f622400-9bbf-11eb-93c4-7aa2dafe05fe.png" width="180">


### 3. Camera under the bridge (Camera 2)

> * tracking fallen person
> * record trajectory
> * send picture to server

<img src="https://user-images.githubusercontent.com/64126706/114376082-45ae2980-9bc0-11eb-8ea4-03c08d575980.png" width="400">
<img src="https://user-images.githubusercontent.com/64126706/114375744-f36d0880-9bbf-11eb-84e1-e8a2154e8f1c.png" width="400">



### 4. App

> * display pictures and person information sent by server
> * can reset the screen
> * can check the map marked location installed cameras
> * display graphs of fall information from the last 6 months

<img src="https://user-images.githubusercontent.com/64126706/114375515-b0129a00-9bbf-11eb-8b9b-99572d24e415.png" width="200">
<img src="https://user-images.githubusercontent.com/64126706/115989892-96c80f80-a5fb-11eb-8514-0772f8b17c78.png" width="200">
<img src="https://user-images.githubusercontent.com/64126706/114375587-ca4c7800-9bbf-11eb-8b9f-73c0432fd1ca.png" width="200">