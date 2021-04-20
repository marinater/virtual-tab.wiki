# Status Updates

## Mid Semester Update

[Link to presentation](https://docs.google.com/presentation/d/1GbcqotEZ67AAzG_r51ScXwde2uAEddxPCvR9wzHBfnE/edit)

By mid semester, we finalized our project idea, goals, and set up an empty repository. At this point, we had spent considerable time discussing different ideas and narrowing our general interest in Computer Vision down to a concrete project proposal.

------

## Status Update 1

### What I worked on

Did initial work setting up the repository and decided on the best way to structure the code. In the end, I decided on having a root level `app.py` file that would pull from 2 packages as necessary: `core`, `server`. At the moment, the server package is mostly empty, but the intent is that at some point we can build a UI with something more UI friendly than Python and bridge to the processing code with a locally hosted server.

After laying the groundwork, I did some work on the image processing pipeline. After installing OpenCV and Numpy, I wrote code that retrieves images from the camera and displays them in a matplotlib window. One thing to note is that I had to explicitly get permissions for the Terminal app through System Preferences, so it would be worth finding out how to automate this.

### What I will work on next time

Start work on tracking the pen

### Blockers

None

------

## Status Update 2

### What I worked on

At this point, I've created several abstractions to make working with the images much easier. I also did some work to automatically add a FPS counter to the displayed images based on how long it takes you to request frames. After this, I worked on tracking the pen tip. The goal is to take an input image and extract the x and y coordinates of the pen tip. I got this successfully working and have a demo of it [on Google Drive](https://drive.google.com/file/d/14illV0ajU8f7uxzA7wYorXHfnm_FDVag/view?usp=sharing)

### What I will work on next time

Work on creating a system of defining the tablet's bounding area

### Blockers

None

***

## Status Update 3

### What I worked on

After being able to track pen coordinates, the next step was to create a way to define tablet boundaries. These boundaries provide a frame of reference so that I can create a mapping between the real world and screen coordinates. The simplest solution here is to have the user "enter" in the four corners of their tablet area by moving the stylus to a corner of their desired tablet and pressing enter. After pressing enter four times, it uses those four points to calculate a homography matrix, which is used to map points in the image to screen coordinates. I have a demo of this successfully working [on Google Drive](https://drive.google.com/file/d/14MM0zOjTAaqYq1UmtHAErXTJuMLs-Bj_/view?usp=sharing)

### What I will work on next time

I will get use the screen coordinates that I've calculated to actually move the mouse

### Blockers

None

------

## Status Update 4

### What I worked on

Today I got the mouse to actually move using the screen coordinates I now calculate. This works, but I am not very happy with the performance of the mouse library. Without moving the mouse, the program runs at roughly 30fps, being totally capped by the webcam's frame rate. However, with the mouse control on, the program drops to roughly 12fps. While workable, this is not ideal because it makes the mouse control feel much choppier than it could be. Regardless, I have a working demo [on Google Drive](https://drive.google.com/file/d/1Y2s656STp0rMRIdquLLErJcvbzwrqZyF/view?usp=sharing)

### What I will work on next time

Find alternative mouse library that does not drop performance so significantly

### Blockers

None

------

Written by Samarth Patel
