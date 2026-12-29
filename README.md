# XY Pen Plotter · Arduino Motion Control

An Arduino-based XY plotter reproduces vector paths by moving a drawing tool along two axes. This repository brings together the electronics, controller code, machine settings and sample jobs.

**Technology stack** · Arduino, GRBL-Plotter, G-code, INI machine settings

## How it works

Each drawing is a sequence of coordinates and movement commands. The plotter software sends the path to the controller, which drives the axes. Start with a preview of a sample drawing to understand the path before adjusting the machine settings.

## Explore the build

1. Start with the [wiring diagram](docs/schemat_drukarka2D.jpg) and [project presentation](docs/Presentation%20for%20AGH.pptx).
2. Inspect the [firmware archive](firmware/) and [plotter settings](config/).
3. Preview [AGH.nc](examples/AGH.nc) or another [sample path](examples/) in a G-code viewer. Check travel limits, origin and scale before connecting the motors.

The [tools folder](tools/) retains the original Windows installer.

## Project photos and diagrams

![image](https://github.com/kkkasprzyk/2D-Printer/assets/56090710/8b1a6074-8e1c-4c65-9834-6e07178364bf)

![image](https://github.com/kkkasprzyk/2D-Printer/assets/56090710/0499da62-f71e-482e-aabe-882b55aa3a9e)

![image](https://github.com/kkkasprzyk/2D-Printer/assets/56090710/a4b8683a-5384-406e-af4b-7b551272181d)

![image](https://github.com/kkkasprzyk/2D-Printer/assets/56090710/b16b981c-8cb3-4582-a7b1-c471bbe5943c)

![image](https://github.com/kkkasprzyk/2D-Printer/assets/56090710/caac54b3-e84b-4a0c-b425-f38aae9c9e59)
