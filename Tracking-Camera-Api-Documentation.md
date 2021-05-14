# Detection

<img src="https://user-images.githubusercontent.com/63892932/118247937-b659a600-b4de-11eb-8c86-cf1feaa1ccc5.png" width="350">

## public Mat onCameraFrame(CvCameraViewFrame inputFrame)
**Real-time Sensing & Frame Flow Creation Function**
 * Parameter : camera input Frame 
 * Return : frame 


## private List<String> readLabels(String file, Context context)
**Import classification name from label s.txt file**
* Parameter : labels.txt file
* Return : labels (array)


# Tracking

# Draw Trajectory

## private void processing()
**Track the person & keep drawing the bounding box while tracking it.**
 * Key Variables : 
    * mTargetLocked (boolean) : A variable that tell you whether a target is caught
    * first (boolean) : A variable that tells you if you're the first person to catch it, if you're the first to draw a new box
    * mProcessing (boolean) : A variable that tells if tracking is in progress, false, does not detect anyone else
 * Parameter : None
 * Return : None


# Networking

# Firebase