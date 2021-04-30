## Detection Camera


## Tracking Camera
우리는 트래킹을 [Tracker](https://github.com/longpth/Android-Object-Tracking-OpenCV)를 사용해 구현했다. 하지만 이 코드에는 사용자가 트래킹할 물체를 직접 드래그 해주어야 했다.
하지만 우리의 프로젝트는 자동으로 사람을 타겟으로 잡아 트래킹을 해야했다. 그래서 사람을 자동으로 탐지해주는 detector를 tracking 앞에 붙여주었다.
이로 인해, 2번 카메라는 사람만 감지하고 바운딩 박스를 추출한다. 그 다음 바운딩 박스를 트래커에 넣어주고 트래킹을 시작한다.
트래킹을 하면 사람이 카메라로부터 멀어질수록 바운딩 박스가 점점 작아진다. 이 때 사람이 물에 빠졌다고 인식할 박스 사이즈를 미리 설정해 둔 후 해당 박스 사이즈가 되면 트래킹을 중지한다.
이 박스 사이즈는 실험을 통해 결정했다. 실제로 한강에서 실험을 진행할 수는 없기 때문에 파란 천과 인형으로 실험했다. 인형을 파란 천에 여러 번 떨어뜨린 후 인형이 떨어질 때 마다 트래커에 보여지는 박스 사이즈를 계산했다.
그리고 계산된 박스 사이즈들을 통해 평균 박스 사이즈를 구했다. 그런데 여기서 계산된 박스 사이즈는 인형을 기준으로 만들어진 것이기 때문에 인형과 사람의 비율을 계산해 최종 박스 사이즈를 결정했다.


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