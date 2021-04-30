# Architecture


![](https://user-images.githubusercontent.com/32676310/116668959-f72ec680-a9d8-11eb-814b-7bb8522b276d.png)
***

**_Server receives information & processes data & sends it to 119 App_**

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

![](https://user-images.githubusercontent.com/32676310/116656630-f5103c00-a9c7-11eb-99a0-460e6fb75852.png)
