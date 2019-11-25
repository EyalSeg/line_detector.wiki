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

## Stepwise Description
### 2D Object Detection
![](https://user-images.githubusercontent.com/10437548/69552511-3ddbee00-0fa7-11ea-99b8-96dfde6c8108.png)
![](https://user-images.githubusercontent.com/10437548/69552527-42080b80-0fa7-11ea-9cbf-85884230ddd7.png)

First, the objects found in the camera's frame have to be detected. For this purpose we can use any technology we desire. Since many of these technologies use Python 3 and our version of ROS only supports Python 2, this detection has to be done in a different process, and the communication is done via HTTP.

An implementation of such server (using [MASK_RCNN](https://github.com/matterport/Mask_RCNN) ) can be found [here](https://github.com/EyalSeg/depthCamera/blob/master/src/detection_server.py).

Then, the detected objects must be filtered by class (in this case, person), so we are left with only the objects we desire.

### 3D Object Detection
After we have detected objects in our camera's frame, we need to find their position in 3D space.
We can use a PointCloud to transform each 2D pixel to a 3D voxel : 
![](https://user-images.githubusercontent.com/10437548/69553590-171eb700-0fa9-11ea-8f53-e5b6f608636e.png)

Note that due to a few erroneous pixels in the 2D detecion and due to sensor noise, some of the voxels are off or do not represent the object - in the 2D image above, the detection server classified a few pixels of the wall as a person (those next to the person's neck). We need to remove such outliers - we can filter by standard deviation.

After we compute the voxels of an object, we can compute the mean to retrieve the object's 3D coordinates.