## Trials

During trials and running I had walked around the TATA COLAB using the device. To view a different space, I tried the video out in the Bloomberg Hall, here is a video of the same:

### Navigation

[![](https://github.com/mahirk/pi-navigation/blob/main/assets/video_screenshot.png)](https://drive.google.com/file/d/15cBiNc-12MiZRo2ls54AcytLzEQKXJ3w/view)

### Computer Understanding

> Note: Dark Blue lines are contours, light blue lines are polynomial regressions and black lines are linear regressions

[![](https://github.com/mahirk/pi-navigation/blob/main/assets/video_comp_1.png)](https://drive.google.com/file/d/15kPMRojqOIOaKkdfL8u9SBDcT8T1OdIA/view?usp=sharing)


## Learnings

Learnings from people in the IDD Exhibition, and friends who tried out the system, along with a few comments

_Feedback_: Better when there is open space and the main detection is around the walls and corners of a room. 

_Response Comment_: This is because when there are many items which can be detected as a contour, the system gets confused and tends to think that there is always an obtruction and forces them to turn. (Wendy and Rei experienced this first hand in the exhibition)

_Feedback_: Cannot recognize objects below the distance sensor

_Response Comment_: The distance sensor only measures against the horizon, this needs to be solved. 

_Feedback_: The system is very good at directions in a corridor, but fails when there are windows

## Observations

I tested out the device in two different ways, some folks who were brave enough were asked to close their eyes and walk, while others were asked to walk with their sight. During the trials I noticed similar items as above i.e. the open space being a better area, and the distance sensor not being accurate enough, in addition, I noticed a few other things.

- Sighted users tended to be distracted by their ability to see items around them and thus moved their head in directions different than the body. Specifically this causes the system to get a different view than the direction in which the body is facing, which meant the instructions for the direction to turn would be different.

## What would I do different

- I would probably choose to use a ultrasound sensor to help measure distance, as compared to the distance sensor, this is specifically because the distance sensor has a measurement along its horizon but ultrasound and other sensors may be able to map a 3D space much more accurately.

- The camera region of interest should eliminate objects which are not close enough, by integrating the distance sensor with the region of interest, it would be easier to not have items which are far away impact the understanding. 

- The design to ensure the user gets the right region of interest and right view, would likely be to integrate the camera at a lower part, likely the body of the user, tilted at a slight angle to maximize field of view. While this would not be a natural fitting per earlier design decisions, it would be the most seamless.
