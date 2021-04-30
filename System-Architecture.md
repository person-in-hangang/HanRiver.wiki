# Architecture


![](https://user-images.githubusercontent.com/32676310/114366927-e0a20600-9bb6-11eb-90b8-28fc81bcfef4.JPG)
***
![](https://user-images.githubusercontent.com/32676310/114367044-016a5b80-9bb7-11eb-8e9e-6e83fb0167ab.JPG)

_Server receives information & sends it to 119 App_

### `Receive`
> from Detection
- Detected person's picture, bounding box coordinates

> from Tracking
- tracked person's picture(tracked path), tracked person's latitude & longitude

### `Processing` 
- Joint-based height measurement, then guessing age group
- 

### `Send` 
> to 119 App 
- Detected person's picture, person's age group
- tracked person's picture(tracked path), tracked person's latitude & longitude

***

# Diagram

Activity Diagram

![](https://user-images.githubusercontent.com/32676310/114380019-8740d380-9bc4-11eb-9b8e-73b02f6b7376.png)
