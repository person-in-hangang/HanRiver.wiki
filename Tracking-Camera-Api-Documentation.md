# Detection

<img src="https://user-images.githubusercontent.com/63892932/118247937-b659a600-b4de-11eb-8c86-cf1feaa1ccc5.png" width="350">

##  public void onImageAvailable(ImageReader reader)
**Real-time Detection & Initiates tracking when detected.**
 * Parameter : ImageReader
 * Return : None
 * call processing() 


## private List<String> readLabels(String file, Context context)
**Import classification name from label s.txt file**
* Parameter : labels.txt file
* Return : labels (array)


# Tracking
<img src="https://user-images.githubusercontent.com/63892932/118253882-6cc08980-b4e5-11eb-89f6-1fe6a5398ce1.png" width="350">

## private void processing()
**Track the person & keep drawing the bounding box while tracking it.**
 * Key Variables : 
    * mTargetLocked (boolean) : A variable that tell you whether a target is caught
    * first (boolean) : A variable that tells you if you're the first person to catch it, if you're the first to draw a new box
    * mProcessing (boolean) : A variable that tells if tracking is in progress, false, does not detect anyone else
 * Parameter : None
 * Return : None

# Draw Trajectory
<img src="https://user-images.githubusercontent.com/63892932/118253986-8b268500-b4e5-11eb-9842-73591386e96e.png" width="350">


## public void drawCallback(Canvas canvas)
**Continue to draw paths while tracking.**
 * Parameter : canvas
 * Return : None


# Networking
<img src="https://user-images.githubusercontent.com/63892932/118254639-44855a80-b4e6-11eb-9c50-9adee8b3d59a.png" width="600">


## public void send_server(Bitmap bm)
**send trajectory**
 * Parameter : bitmap
 * Return : None

## public void send_server2(double x, double y)
**send coordinate**
 * Parameter : double x, double y
 * Return : None

