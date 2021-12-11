## Getting Started

There are two different programs in this repository, the basic navigation and a draft object detection with navigation, to run the latter, please first make sure the former can run. 

Its best to create a python3 venv, using

```
$ python3 -m venv pi_nav
$ source pi_nav/bin/activate
(pi_nav) $
```

## Basic Navigation

### Install Dependencies

The program depends on opencv, scikit and a text to speech engine. The repository comes with a `requirments.txt` file which contains all the required items.

```
(pi_nav) $ pip install -r requirements.txt
```

### Running the navigation program

The program can be run using the following commands:
```
(pi_nav) $ cd src
(pi_nav) src/ $
```
```
(pi_nav) src/ $ python main_nav.py --help
usage: main_nav.py [-h] [--show_display SHOW_DISPLAY]

optional arguments:
  -h, --help            show this help message and exit
  --show_display SHOW_DISPLAY
                        boolean representation on whether to show display as 0 or 1. Default: 0
```

The `show_display` flag will allow you to run the program without requiring the VNC viewer. If you want to run it with the VNC viewer, you can run it as:

```
(pi_nav) src/ $ python main_nav.py --show_display 1
```

### Running the speech program

Once the above file is running, it will automatically output to a local file, which will need to be read to provide instructions to the user. This can be done using the following command, in a new terminal window. Be sure to activate the venv.

```
src/ $ source pi_nav/bin/activate
(pi_nav) src/ $ python quick_speak.py
```

Once you have these two files running, you are ready to get started!


## Object Detection with Navigation

There is a second file, called `object_detect.py`, which will run the navigation in object detection mode as well. There are more requirements needed in this file.

> BEFORE PROCEEDING, PLEASE END ALL RUNNING NAV PROGRAMS

### Installing additional dependencies

> N.B.: Feel free to create a new venv for these requirements, but please be sure to re-run the steps from #1. 

#### Tensorflow

```
(pi_nav) src/ $ wget https://github.com/bitsy-ai/tensorflow-arm-bin/releases/download/v2.4.0/tensorflow-2.4.0-cp37-none-linux_armv7l.whl
(pi_nav) src/ $ pip install -r requirements_obj.txt
```

#### Other Deps
```
(pi_nav) src/ $ sudo apt -y install libjpeg-dev libtiff5-dev libjasper-dev libpng12-dev libavcodec-dev libavformat-dev libswscale-dev libv4l-dev libxvidcore-dev libx264-dev
(pi_nav) src/ $ sudo apt -y install qt4-dev-tools libatlas-base-dev libhdf5-103 
```

#### Detection

The object detection module uses the COCO dataset from MSFT and a build model, you can download this and unzip this using

```
(pi_nav) src/ $ wget https://storage.googleapis.com/download.tensorflow.org/models/tflite/coco_ssd_mobilenet_v1_1.0_quant_2018_06_29.zip
(pi_nav) src/ $ unzip coco_ssd_mobilenet_v1_1.0_quant_2018_06_29.zip -d coco_ssd_mobilenet_v1
```

### Running

> NOTE: You need to be connected via VNC for object detection to work.

```
(pi_nav) src/ $ python object_detect.py --modeldir coco_ssd_mobilenet_v1
```

```
(pi_nav) src/ $ python object_detect.py -h
usage: object_detect.py [-h] --modeldir MODELDIR

optional arguments:
  -h, --help            show this help message and exit
  --modeldir MODELDIR   Folder the .tflite file is located in
```

#### FAQ

Q1. What do I do if I get an error of different builds of numpy? `RuntimeError: module compiled against API version 0xe but this version of numpy is 0xd`

You should run the following:
```
(pi_nav) src/ $ pip install numpy -U
```

