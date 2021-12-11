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

### Running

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


### Object Detection with Navigation