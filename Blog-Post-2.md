# Mapping from image coordinates to screen coordinates

After we pinpoint the center of your pen in the camera frames, our next job is to move your mouse to a position on your screen. How do we know where on screen that pen location maps to though?

Let's recap what information is available:

- Pixel coordinates for each of the four tablet corners in the image. We obtained these during setup by having the user press enter while holding the pen over each corner.

- The coordinates of the pen at the current moment

Conveniently, the idea of a perspective transform perfectly encapsulates this scenario into two steps. First, we create a mapping by using `cv2.getPerspectiveTransform`. What this does is takes two equal length lists of points, say `X` and `Y`, and produces a perspective transform, `p`, such that `p(X_i) = Y_i` for all `i`. There are an infinitely many number of mappings that satisfy this constraint, however, so we have to apply additional constraints. The additional constraints applied are derived from the properties of a perspective transform, which is a really good approximation of what happens when 3d points are mapped to 2d ones by a camera.

So what does this mapping look like? It's essentially a 3x3 matrix. You take a 2d point as input, append a 1 to it, so that it looks like `(X, Y, 1)`, and then multiply it by this mapping matrix to determine where that point maps to after the transformation. `cv2.warpPerspective` can be used to apply this transformation to every pixel in an image, or we can use `cv2.perspectiveTransform` to apply this transformation to a single point.

In practice, this looks like the following:

```
src = self.corners
dst = np.array(
    [
        [0, 0],
        [h_max - 1, 0],
        [h_max - 1, w_max - 1],
        [0, w_max - 1],
    ],
    dtype=np.float32,
)

self.transform = cv2.getPerspectiveTransform(src, dst)
screenPoint = cv2.perspectiveTransform(src, self.transform)[0][0]
```

## Side notes on Image Homography

Pictures are 2d snapshots of a 3d world. Two interesting things to note here:
- The process is lossy. Depth information is lost during the process, meaning you cannot recover the 3d scene from a single picture. However, you *can* recover this depth information by taking pictures of the scene from slightly different angles, which is what the field of stereo image processing revolves around. See (wikipedia for more info)[https://en.wikipedia.org/wiki/Computer_stereo_vision]

- Properties of the camera, like focal length, can be used to form the "intrinsic matrix". Properties of the camera's placement in the real world, like orientation, can be used to form what called the "extrinsic matrix". These two matrices together are called the "camera matrix". What this matrix describes is the mapping of 3d points in the real world to 2d points in the resulting images. This is a building block for a lot of concepts in the field of Image Homography, which focuses on how the position of things relate to each other in images. Perspective transformation generalizations can be derived from math about the camera matrix. See (wikipedia for more info) [https://en.wikipedia.org/wiki/Camera_matrix]


***

Written by Samarth Patel