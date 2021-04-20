Over the course of this project, we learned a lot about image processing with OpenCV and Numpy.

## OpenCV Learning Path

The most helpful documentation that I've come across is a [library overview found on the official opencv docs](https://docs.opencv.org/master/d7/da8/tutorial_table_of_content_imgproc.html). There are several modules that are bundled with OpenCV, but I found that the `imgproc` documentation goes over the fundamentals of image processing really well and gives you a good understanding of some operations used to extract information from images.

> Note that the name `imgproc` holds little to no meaning in the Python opencv library. Imgproc is a package name that is frequently imported when using the C++ or Java version of the library, but that is not true for Python. In python, most every function is available directly through the cv2 import.

The readings that were the most useful for this project

- Eroding and Dilating
- Thresholding Operations using inRange
- Affine Transformations

## Numpy

Note that the OpenCV docs will not teach you anything about Numpy. Numpy is a fast matrix and vector operations library that OpenCV uses to accept and return image matrices. For Numpy tutorials, I found the [Numpy absolute beginners guide](https://numpy.org/doc/stable/user/absolute_beginners.html) to be an incredibly useful resource. Everything you need for OpenCV work and beyond is in this "absolute beginners guide". The concepts that I used the most frequently in the project

- [Matrix indexing](https://numpy.org/doc/stable/user/absolute_beginners.html#indexing-and-slicing)
- [Shape and Size](https://numpy.org/doc/stable/user/absolute_beginners.html#how-do-you-know-the-shape-and-size-of-an-array)
- [Reshaping](https://numpy.org/doc/stable/user/absolute_beginners.html#transposing-and-reshaping-a-matrix)
- [Min and Max](https://numpy.org/doc/stable/user/absolute_beginners.html#more-useful-array-operations)

------

Written by Samarth Patel