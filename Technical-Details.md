All code can be located under the `src` folder: https://github.com/mahirk/pi-navigation/tree/main/src

## Core Implementation

### Navigation

The system uses contour detection, polynomial and linear regression to estimate how a user should turn. Here are the steps the program takes:
- Records the video capture using cv2
- Extracts a frame from the video and draws the contours on the bottom half of the frame. This is what is the region of interest is.
- It checks if there is something immediately in front of the user using the distance sensor, if there is, it will ask the user to turn as there is something in front. 
- If there is nothing blocking the users path, it will cluster the contour lines and attempt to run a polynomial regression over the contours, and then a linear regression to draw lines of possible intersection
- An intersection is defined as a location where two lines meet, the intersection function locates the position of those lines
- Based on the location of the intersection, it is able to estimate if the user should go straight, right or left.

### Instructions

- Once the navigation program recognizes the intersection, or distance for the user, it is written to a file
- This file is then read by a competing program with the responsibility of only reading the file and speaking it to the user. This decoupling helps with the efficiency of the program.

#### Small visualization of the display
> Note: Dark Blue lines are contours, light blue lines are polynomial regressions and black lines are linear regressions

[![](https://github.com/mahirk/pi-navigation/blob/main/assets/video_comp_2.png)](https://drive.google.com/file/d/1Z7CmCHEMY3694L5DmT28--DhPX-1hUjn/view?usp=sharing)

### Libraries and Technology used
- For the polynomial fit, the code uses the skikit learns `curve_fit` 
- For the linear fit, no additional learning takes place, it assumes the best linear fit using 3 points on the polynomial line created.


## Partially Complete

The file [object_detect.py](https://github.com/mahirk/pi-navigation/blob/main/src/object_detect.py) implements the navigation technology in the primary file but integrates it along with object detection. This helps in multiple ways (1) it allows the user to speak out what the object is in front of them when they are too close to an obstruction (2) It is able to work along with contours to ignore the contours created by people, as that was one of the main problems. 

## Future Workings

- Sending instructions using MQTT, which will allow other systems to interact with this as well.
- The haptic sensor could not be loaded as only C libraries were available. As a future note, it would be good to have the haptic sensors work.


## Inspiration

A lot of inspiration was taken from https://umaine.edu/vemi/wp-content/uploads/sites/220/2018/05/Giudice-in-press-ch15-in-Montello-principles-of-blind-navigation.pdf

The idea of using contours to detect potential labels was found from https://magpi.raspberrypi.com/articles/add-navigation-to-a-low-cost-robot and other hackathon posts 