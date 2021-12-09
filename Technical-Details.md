## Core Implementation

The system uses contour detection, polynomial and linear regression to estimate how a user should turn. 


## Partially Complete

The file [object_detect.py](https://github.com/mahirk/pi-navigation/blob/main/src/object_detect.py) implements the navigation technology in the primary file but integrates it along with object detection. This helps in multiple ways (1) it allows the user to speak out what the object is in front of them when they are too close to an obstruction (2) It is able to work along with contours to ignore the contours created by people, as that was one of the main problems. 

## Future Workings




## Inspiration

A lot of inspiration was taken from https://umaine.edu/vemi/wp-content/uploads/sites/220/2018/05/Giudice-in-press-ch15-in-Montello-principles-of-blind-navigation.pdf