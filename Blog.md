# Blog

## How we do realtime pen tracking

This blog post focuses on how we retrieve image coordinates of the pen in each frame the webcam gives us. This is an interesting image processing problem that can be solved in many different ways depending on what assumptions you can make. Some things we considered were

- What will our stylus be? For the most generalizability, it would ideally be something most people have at home. However, for best results, we want something that is easily discernible from the surroundings and has some unique feature that can be tracked. In our case, we found that a normal pen with a green pen cap works really well. This is a good balance of being something commonly found at home and having a strongly trackable feature
- How fast does the algorithm have to be? There are several bottlenecks when it comes to processing real time camera feeds. However, the most crushing bottleneck is the camera itself, since cameras have maximum frame rates. No matter how fast our algorithm is, we can't produce tracking output faster than the rate the camera gives us a picture to process. For most webcams, this is 30fps, which gives us a maximum of 33.3ms per frame. Going any slower means that the kernel is dropping frames without us processing and producing better results them
- How hard will it be to implement? One thing to note is that we are new to computer vision, so it would be ideal to have as simple a solution as possible without compromising the quality of the tracking.

### The Pipeline: Preprocessing frames

```
		# process.py
		image_in = io.get_frame()
    image_hsv = cv2.cvtColor(image_in, cv2.COLOR_BGR2HSV)
    image_thresh = cv2.inRange(image_hsv, params.thresh_pen_min, params.thresh_pen_max)
    image_thresh = cv2.morphologyEx(image_thresh, cv2.MORPH_OPEN, np.ones((5,5), np.uint8))
```

The first part of the pipeline concerns itself with

- retrieving a single camera frame, which is a full color image
- producing an image that has green pixels, like the ones on our pen cap, colored completely white and everything else colored black

Lets break the code in `process.py` line by line:

```
    image_in = io.get_frame()
```

Using our wrapper class, get a single frame from the camera. This will return a numpy matrix with three dimensions. The row and column axis represent the height and width or the image. The third axis represents the different channels that make up a color image. The meaning of each channel is different based on the color space being used. In our case, the get_frame function returns an image in BGR colorspace, so `image_in[:, :, 0]` represents the blue channel, `image_in[:, :, 1]` represents the green channel and `image_in[:, :, 2]` represents the red channel. A side effect of this wrapper function is that it also starts a timer that we use to keep track of fps.

```
    image_hsv = cv2.cvtColor(image_in, cv2.COLOR_BGR2HSV)
```

The next step is to convert to HSV color space. HSV will make it much easier to identify the green pen cap in our image. The reason for this becomes more apparent when considering the meaning of each channel

- Hue - What color is it? Is it red, blue, green, purple, etc?
- Saturation - If the color is red, how intensely red is it? If it is blue, how intensely blue is it?
- Value - How light is the color?

The reason this is preferred over something more familiar like RGB is that it lets us threshold by a very narrow range of hues, but a very wide range of brightness and saturation. With RGB, it is impossible to isolate brightness from the shade of color in this way.

```
image_thresh = cv2.inRange(image_hsv, params.thresh_pen_min, params.thresh_pen_max)
```

Create a new image where all pixels that fall within a certain range are white and all pixels that fall outside a certain range are black. In our case, we set `params.thresh_pen_min` and `params.thresh_pen_max` such that for the most part, only pixels that are part of the green pen cap remain as white in the returned image. Note that this thresholding step is much more effective because the image is in HSV as opposed to RGB.

```
image_thresh = cv2.morphologyEx(image_thresh, cv2.MORPH_OPEN, np.ones((5,5), np.uint8))
```

This performs a morphological open operation. You can certainly look this up to get the exact details of what a convolution operation is and how it works, but the overall idea here is to remove small noisy areas of the image. More or less, any white regions in the image that are smaller than, in this case, 5px will get replaced by all black. We remove these regions because they are most certainly not our pen and we want as clean of an image as possible before trying to figure out what *is* our pen.

### The Pipeline: Extracting connected components

```
count, labeled, stats, centroids = cv2.connectedComponentsWithStats(image_thresh, 4, cv2.CV_32S)
```

To recap, we left off in the previous step with a black and white image. Pixels that have a possibility of being part of the pen are white and pixels that we've determined have no chance are black. Our next step is to identify not individual pixels, but groups of pixels. We know that the pen is not composed of a single pixel but rather a group of pixels. If we did our processing right, this should also be the largest group of pixels in the image.

The way we implement this is by using `connectedComponentsWithStats`. What this functions does is first produce a new 1 channel image. Each pixel in this image is assigned a value called its label. These labels signify which group of *connected* pixels it is part of.

### The Pipeline: Identifying the pen

While interesting, we don't really care about this returned label matrix too much. In our case, that is just a step OpenCV has to do internally to get to what we really want, which is the stats and centroids.

As mentioned before, we want to find the largest connected component. Since the stats are numpy arrays, we can do this really easily.

```
    if count > 1:
        largest_label = np.argmax(stats[1:, cv2.CC_STAT_AREA]) + 1
        pen_center = centroids[largest_label]
```

The most important thing to note is that `stats[0]` will always be the background of the image. After all, the black background pixels in our image are connected component as well. The code becomes slightly more complicated in order to ignore this first row of stats.

## Image Homography: Mapping from image coordinates to screen coordinates

## High Level Architecture

