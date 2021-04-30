# Architecture


![](https://user-images.githubusercontent.com/32676310/114366927-e0a20600-9bb6-11eb-90b8-28fc81bcfef4.JPG)
***
![](https://user-images.githubusercontent.com/32676310/114367044-016a5b80-9bb7-11eb-8e9e-6e83fb0167ab.JPG)

**_Server receives information & processes information & sends it to 119 App_**

### `Receive`
> from Detection
- Detected person's picture, bounding box coordinates

> from Tracking
- tracked person's picture(tracked path), tracked person's latitude & longitude

### `Processing` 
- Joint-based height measurement
- By using height, guess human's age group
- Find extracted human's 26 features, then select the three most probable features
  ex) age less than, carrying a backpack..

### `Send` 
> to 119 App 
- Detected person's picture, person's age group
- Tracked person's picture(with tracked path), tracked person's latitude & longitude
- Person's three most probable features

***

# Diagram

Activity Diagram

![](https://user-images.githubusercontent.com/32676310/114380019-8740d380-9bc4-11eb-9b8e-73b02f6b7376.png)
