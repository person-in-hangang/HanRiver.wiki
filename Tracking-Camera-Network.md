## Connect with Server - Socket Settings

This is a connection operation for socket communication with the server.
Through this connection, **Tracking Application can send Trajectory and Falling point .**

### Step 1. Add the following permission to the manifest.
~~~xml
...
<uses-permission android:name="android.permission.INTERNET"></uses-permission>
...
~~~

### Step 2. Enter the IP address and PORT number of the server.
**In CameraFragment.java**

line 755
```java
public void send_server(Bitmap bm){
        try{

            Socket socket = new Socket("210.102.181.248",7002);
            OutputStream outputStream = socket.getOutputStream();
            DataOutputStream dos = new DataOutputStream(outputStream);
    }
```
