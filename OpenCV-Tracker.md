**reference**
https://ehsangazar.com/object-tracking-with-opencv-fd18ccdd7369

##  Object Tracking with OpenCV

What is Object Tracking ?
Simply put, locating an object in successive frames of a video is called tracking.
Usually tracking algorithms are faster than detection algorithms. The reason is simple. 
When you are tracking an object that was detected in the previous frame, you know a lot about the appearance of the object.

You also know the location in the previous frame and the direction and speed of its motion.

If you are running a face detector on a video and the person’s face get’s occluded by an object, the face detector will most likely fail. 
A good tracking algorithm, on the other hand, will handle some level of occlusion.

##  What are the OpenCV Tracker Algorithms - CSRT tracker

In the Discriminative Correlation Filter with Channel and Spatial Reliability (DCF-CSR), we use the spatial reliability map for adjusting the filter support to the part of the selected region from the frame for tracking. 
This ensures enlarging and localization of the selected region and improved tracking of the non-rectangular regions or objects.
 It uses only 2 standard features (HoGs and Colornames). It also operates at a comparatively lower fps (25 fps) but gives higher accuracy for object tracking.
Higher accuracy, a little bit better speed is what CSRT gives us.

<img src="https://user-images.githubusercontent.com/63892932/117403824-c0f6c700-af43-11eb-9539-4d1b1c175527.png" width="600">

## How It Works

Prior detection systems repurpose classifiers or localizers to perform detection. They apply the model to an image at multiple locations and scales. High scoring regions of the image are considered detections.

We use a totally different approach. We apply a single neural network to the full image. This network divides the image into regions and predicts bounding boxes and probabilities for each region. These bounding boxes are weighted by the predicted probabilities.

Our model has several advantages over classifier-based systems. It looks at the whole image at test time so its predictions are informed by global context in the image. It also makes predictions with a single network evaluation unlike systems like R-CNN which require thousands for a single image. This makes it extremely fast, more than 1000x faster than R-CNN and 100x faster than Fast R-CNN. See our paper for more details on the full system.


## YOLOv3 Architecture
<img src="https://user-images.githubusercontent.com/63892932/117405653-eb964f00-af46-11eb-8fc9-90dba3d4d173.png" width="850">

**YOLOv3 is similar in structure to the typical FPN above.**
- The left side of the figure above is a typical SSD-like structure, with feature maps from the front of feature extract lacking expression.
- To compensate for this, expand the size of the feature map back to deconvolution, as shown on the right, to pull out the high-level feature.
- Used by concatting feature maps on the left and right (such as importing location information from the left) to improve expression

## How to load in Android

Load convolutional net from *.cfg and *.weights files and read labels name (COCO Dataset) 
in assets folder when calls onCameraViewStarted() using Dnn.readNetFromDarknet(String path_cfg, String path_weights).
NOTE: this repo doesn't contain weights file. You have to download it from YOLO site.

**In Android**


~~~
    @Override
    public void onCameraViewStarted(int width, int height) {

        String modelConfiguration = getAssetsFile("yolov3-tiny.cfg", this);
        String modelWeights = getAssetsFile("yolov3-tiny.weights", this); 
        net = Dnn.readNetFromDarknet(modelConfiguration, modelWeights); 
    }
~~~
