## Core Implementation

The system uses contour detection, polynomial and linear regression to estimate how a user should turn. Here are the steps the program takes:
- Records the video capture using cv2
- Extracts a frame from the video and draws the contours on the bottom half of the frame. This is what is the region of interest is.
- It checks if there is something immediately in front of the user using the distance sensor, if there is, it will ask the user to turn as there is something in front. 
- If there is nothing blocking the users path, it will cluster the contour lines and attempt to run a polynomial regression over the contours, and then a linear regression to draw lines of possible intersection
- An intersection is defined as a location where two lines meet, the intersection function locates the position of those lines
- Based on the location of the intersection, it is able to estimate if the user should go straight, right or left.

### Libraries and Technology used
- For the polynomial fit, the code uses the skikit learns `curve_fit` 
- For the linear fit, no additional learning takes place, its assumes the best lines using 3 points on the polynomial line created.


## Partially Complete

The file [object_detect.py](https://github.com/mahirk/pi-navigation/blob/main/src/object_detect.py) implements the navigation technology in the primary file but integrates it along with object detection. This helps in multiple ways (1) it allows the user to speak out what the object is in front of them when they are too close to an obstruction (2) It is able to work along with contours to ignore the contours created by people, as that was one of the main problems. 

## Future Workings




## Inspiration

A lot of inspiration was taken from https://umaine.edu/vemi/wp-content/uploads/sites/220/2018/05/Giudice-in-press-ch15-in-Montello-principles-of-blind-navigation.pdf