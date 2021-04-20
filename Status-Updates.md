# Status Updates

## Mid Semester Update

[Link to presentation](https://docs.google.com/presentation/d/1GbcqotEZ67AAzG_r51ScXwde2uAEddxPCvR9wzHBfnE/edit)

By mid semester, we finalized our project idea, goals, and set up an empty repository. At this point, we had spent considerable time discussing different ideas and narrowing our general interest in Computer Vision down to a concrete project proposal.

## Status Update 1

Did initial work setting up the repository and decided on the best way to structure the code. In the end, I decided on having a root level `app.py` file that would pull from 2 packages as necessary: `core`, `server`. At the moment, the server package is mostly empty, but the intent is that at some point we can build a UI with something more UI friendly than Python and bridge to the processing code with a locally hosted server.

After laying the groundwork, I did some work on the image processing pipeline. After installing OpenCV and Numpy, I wrote code that retrieves images from the camera and displays them in a matplotlib window. One thing to note is that I had to explicitly get permissions for the Terminal app through System Preferences, so it would be worth finding out how to automate this.

***

Written by Samarth Patel