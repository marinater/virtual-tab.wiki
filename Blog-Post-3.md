# High Level Project Architecture

This blog post is a discussion of how our internal modules interact with each other to core functionality like

- processing images
- working with image IO
- deciding when and where to move the mouse

The process diagram below is something I made to help show the complex relationships between different parts of our code. These distinctions translate into major divisions in the code -- usually new modules or new classes at the minimum.

![High Level Flow Diagram](https://github.com/marinater/virtual-tab/blob/main/wiki_images/flow-diagram.png)

## IO

The IO block contains code for receiving images from the webcam as well as displaying them. One key advantage of coupling IO like this is that it makes tracking FPS very easy and holistic. We start a timer when we receive an image frame request and reset it once the next request comes in. Then, we display this information on the output stream.

I like this approach because even if we move away from using opencv's built in webcam and image displaying features, the image io interface can stay the same. All we would have to do is implement `get_image()` and `show_image()` and the rest of the project wouldn't know the difference.

This modularity was a key idea when making design decisions, because I knew there is a lot of potential room for improvement even after we accomplish the set of basic goals we laid out. Keeping modules as isolated from each other as possible means that we can improve one module without having to redo everything that uses it.

## Processing

The processing section represents code that continuously requests for a camera frame and identifies the pen inside the image. It communicates information about the pen in two ways: by updating the tracking state and displaying processed images.

The processed images are shown by using the `show_image()` function mentioned before. While these have no direct impact on the actual tracking of the pen, I felt that the images created during the processing pipeline could be useful for the user in whatever shape the GUI takes on. That's why I decided to fully bake this functionality in as opposed to developing with the intention of removing after working out the kinks in the processing algorithm.

One potential direction I can see us going with this module is to stream these images as a video over a local server. This would open up the door for making much more attractive UIs if we want since we would no longer limited to what we can do in Python.

The other way the processing section communicates pen information is through the `set_position()` call. Whenever the algorithm detects the pen, we call `set_position()` with the pen coordinates and let the Tracking class take it from there.

## Tracking

The final piece of the puzzle is the Tracking code. The Tracking code maintains a conceptual "Tracking State" that represents where the pen currently is as well as the coordinates of the tablet.

Together, these two pieces of information are enough to determine where the mouse should be moved. See Blog Post 2 for more information about how we convert image coordinates into screen coordinates.

Two important notes about this code:

- Note how the arrow from `show_image` to `handle_keypress` in the diagram passes through the processing section, even through it doesn't seem conceptually needed. Unfortunately, this is actually an implementation detail that I found necessary to avoid making the IO and Tracking classes singletons. The processing code already makes use of the tracking state, so it is trivial for it to forward the reference to the IO class.
- Surprisingly, this block of code is currently the biggest bottleneck in the entire project. More precisely, it's the call to move mouse that is the issue. Without controlling the mouse, the project runs at about 30fps, meaning that we are basically being capped by the camera frame rate. However, as soon as I start using the mouse controlling library, the frame rate drops to less than 15fps. This is definitely the area that I want to work focus on the most now.

***

Written by Samarth Patel
