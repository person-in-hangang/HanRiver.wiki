# Detection



<img src="https://user-images.githubusercontent.com/63892932/117407890-2948a700-af4a-11eb-8be9-9b662f23e5e9.png" width="500">

<img src="https://user-images.githubusercontent.com/63892932/117408376-d15e7000-af4a-11eb-8c72-62d3ac5483e2.png" width="500">


## public Mat onCameraFrame(CvCameraViewFrame inputFrame)
**Real-time Sensing & Frame Flow Creation Function**
 * Parameter : camera input Frame 
 * Return : frame 


## private List<String> readLabels(String file, Context context)
**Import classification name from label s.txt file**
* Parameter : labels.txt file
* Return : labels (array)

## boolean detect(float x,float y)
**Detects crossing the line**
* Parameter : Bounding box center coordinate
* Return : boolean variable



# Networking

<img src="https://user-images.githubusercontent.com/63892932/117409348-0f0fc880-af4c-11eb-96c1-77c48d09ece8.png" width="800">


##  void connect()
**Send bounding box and image to server**
* Parameter : None
* Return : None

~~~
Thread checkUpdate = new Thread() {
            public void run() {
                // 서버 접속
                String newip = "210.102.181.248";
                int port = 7002;
                try {
                    socket = new Socket(newip, port);
                } catch (IOException e1) {
                    e1.printStackTrace();
                }
~~~
~~~
while(true) {
                    try {
                        dos.writeUTF(":1:"+"@" +left +"@"+width+"@"+top+"@"+height+"@");
                        dos.flush();
                        dos.write(total, 0, total.length);
                        dos.flush();
                        socket.close();
                        break;
                    }
~~~

# Firebase

<img src="https://user-images.githubusercontent.com/63892932/117410113-f5bb4c00-af4c-11eb-86cf-b42ed3fd8f1a.png" width="900">

## public void postFirebaseDatabase(boolean add)
**Send location information of the Bridge and detection time to the database.**
* Parameter : boolean variable
* Return : None

