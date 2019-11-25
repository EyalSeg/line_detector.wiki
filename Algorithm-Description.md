# Algorithm Description

This package allows robots to detect queues and lines, and retrieve the next position in the queue.
The algorithm can be broken down to these steps:
1. Detect objects from a camera frame
2. Detect said object's position in 3D space
3. Extrapolate the next position

## Assumptions
The package makes the following assumptions about the queue:
* The last few objects of the queue are within the camera's frame
* The queue can be represented by a polynomial - that is, it does not curve backwards (like the shape of 'C')
* There are no "couples" in the queue - that is, each position in the queue is manned by exactly one object (no two friends standing in line together)
* the line is grounded, meaning that an object's height is not relevant for it's position within the line.

## Stepwise Description
### 2D Object Detection
![](https://user-images.githubusercontent.com/10437548/69552511-3ddbee00-0fa7-11ea-99b8-96dfde6c8108.png)
![](https://user-images.githubusercontent.com/10437548/69552527-42080b80-0fa7-11ea-9cbf-85884230ddd7.png)

First, the objects found in the camera's frame have to be detected. For this purpose we can use any technology we desire. Since many of these technologies use Python 3 and our version of ROS only supports Python 2, this detection has to be done in a different process, and the communication is done via HTTP.

An implementation of such server (using [MaskK_RCNN](https://github.com/matterport/Mask_RCNN) ) can be found [here](https://github.com/EyalSeg/depthCamera/blob/master/src/detection_server.py).

Then, the detected objects must be filtered by class (in this case, person), so we are left with only the objects we desire.

### 3D Object Detection
After we have detected objects in our camera's frame, we need to find their position in 3D space.
We can use a PointCloud to transform each 2D pixel to a 3D voxel : 

![](https://user-images.githubusercontent.com/10437548/69553590-171eb700-0fa9-11ea-8f53-e5b6f608636e.png)

Note that due to a few erroneous pixels in the 2D detecion and due to sensor noise, some of the voxels are off or do not represent the object - in the 2D image above, the detection server classified a few pixels of the wall as a person (those next to the person's neck). We need to remove such outliers - we can filter by standard deviation. A little bit of testing shown that removing everything above 1.8 standard deviations yields the best results.

After we compute the voxels of an object, we can compute the mean to retrieve the object's 3D coordinates.
We can now discard the objects height coordinates. Doing so will result in a "birds-eye" view of the line, where the axes are relative to the camera's frame

### Extrapolate the next position
Due to the prior assumption, we can assume that there is a polynomial that represents our queue. We can interpolate the computed positions to retrieve said polynomial. However, we need to be careful not to over/under-fit.
![](https://user-images.githubusercontent.com/10437548/69554999-31f22b00-0fab-11ea-867b-543218c75369.png)

Note that we will interpolate only with the last few people in the line. Thus, we can safely assume that the line (for these last people) can be interpolated by a polynomial with degree less than 4. So, we can compute 3 polynomials (each with a different degree) and score them by their accuracy. Then we will "punish" a polynomial by it's degree, so we would prefer lower degrees if possible. To do that we need a function to adjust a polynomial loss - we have used 
`loss = loss * (loss_magic_num ** degree)`.
 After some testing, a `loss_magic_num` of 4 seems well-adjusted.

We now need to extrapolate - find a position on the polynomial which is `distance` away from the last person.
Such position can be found in the following manner: 
* let `lp` be the position of the last person within the line.
* for some `a`, let `(a, p(a))` be a point on the polynomial with `a` being an x-coordinate
* let `f(a) = |(a, p(a) - lp|`, meaning the distance of the point in the polynomial matching `a` from the last person.
* let `g(a) = f(a) - distance`. Observe that for `a0` a root of `g`, the point `(a0, p(a0))` is exactly `distance` away from `lp` and is on the polynomial.
* find `a0` a root of `g` using some method
* compute the angle from `(a0, p(a0))` to `lp`
* return said angle and `(a0, p(a0))`

Observe that the computed angle and position represent a pose, which is the next position in the line.
The algorithm is finished.

