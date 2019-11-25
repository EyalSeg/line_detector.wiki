# Package overview
This page will run you through the basics of each node

## Run the package
1. Run an http image detection server. An implementation over [Mask RCNN](https://github.com/matterport/Mask_RCNN) can be found [here](https://github.com/EyalSeg/depthCamera/blob/master/src/detection_server.py). However, you can (and should) easily implement your own.
2. ROSRUN the `objects_scanning_service.py` script
3. ROSRUN the `line_detection_service.py` script
4. From your own node, send a detection request to the line detection service. A demo can be found [here](https://github.com/EyalSeg/line_detector/blob/master/scripts/demo.py).

## Understanding the Nodes
This project is built with different nodes, each fulfilling a specific task. This design reduces coupling and allows for easy replacement of nodes (if the technology used is changed), and allows for re-use of the nodes for other needs.

Each node acts a ROS service, awaiting the appropriate message.

### Image Detection Server
This HTTP server should wrap whatever image detection technology you intend to use. Note that it is not included in this package - an implementation over [Mask RCNN](https://github.com/matterport/Mask_RCNN) can be found [here](https://github.com/EyalSeg/depthCamera/blob/master/src/detection_server.py).

As of writing this line, MaskRCNN required python 3 and our version of ROS only supported python 2. For this reason the RCNN had to run on a different process than ROS, and communication has to be done via HTTP.

### [objects_scanning_service.py](https://github.com/EyalSeg/line_detector/blob/master/scripts/objects_scanning_service.py)
This service takes a [detection request](https://github.com/EyalSeg/line_detector/blob/master/srv/ObjectDetection.srv) containing an array of class names, and sends a classification request to the Image Detection Server via HTTP.
It will return 3D points where each point is a 3D location of an object matching the desired class. Refer to the [algorithm description](https://github.com/EyalSeg/line_detector/wiki/Algorithm-Description) to learn more.

### [line_detection_service.py](https://github.com/EyalSeg/line_detector/blob/master/scripts/line_detection_service.py)
This service takes a [Line Extrapolation request](https://github.com/EyalSeg/line_detector/blob/master/srv/NextPositionInLineService.srv). It will use the above-mentioned object scanning service to find the objects in the line and extrapolate to find the next position in the line (as in, where the robot should be to join). Refer to the [algorithm description](https://github.com/EyalSeg/line_detector/wiki/Algorithm-Description) to learn more.

