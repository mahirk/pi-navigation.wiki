# The Indoor Navigation Device

The indoor navigation device is a wearable which aims to help those who are visually impaired navigate their everyday life. This specific iteration of the project will focus on a few areas, such as navigation indoors to avoid doors and obstacles. This was inspired by a project at Microsoft called Seeing AI which ideated a prototype virtual assistant using a pair of glasses. There is a [video](https://youtu.be/R2mC-NUAmMk) which provides a quick overview of the same. 

Links to Spaces
- [Idea and Plan](#idea)
- [Designs](https://github.com/mahirk/pi-navigation/wiki/Designs-and-Layout)


***


## Idea

The project will focus on the indoor navigation at places in the Tata building and at my apartment as those spaces are easy to access and fit the model to. The project will use path planning along with contour and object detection to help a user navigate themselves across a space. 
In the longer run, this would ideally be able to work at any location. The initial version of the project will aid a person in navigating a space but will not help them get from location A to location B, that would be a stretch goal of the project.


### Parts needed

The parts below have already been requested from the TAs or ordered from Amazon. 

#### Sensors
- Distance Sesnor
- Haptic Motor
- Raspberry Pi Camera

#### Misc Materials 
- Extra long camera wire
- Earphones
- Arm bands

### Risks

- The code is unable to accurately decipher where the user is at any given time
- The wearble is misconfigured and transmitting incorrect information

### Fall-back plan

An intermediate step of the flow is to recognize certain objects in the field. The fallback plan will be to stop here and inform the user what is in the field of view, and when to stop. 

## Timeline

Can also be viewed on this [board](https://github.com/mahirk/pi-navigation/projects/1)

Week 11/15 - 11/21

- Generate Layout and designs for 3D Model
- Identify and Order Parts
- Identify Technologies for navigation indoor space


Week 11/22 - 11/28

- 3D Print Layout
- Integrate camera with pi for basic object recognition
- Integrate haptic feedback mechanism

Week 11/29 - 12/06

- Integrate contour detection for path planning

Week 12/07 - 12/13

- Assemble project onto the devices


