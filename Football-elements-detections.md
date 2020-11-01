Welcome to the ComputerVision4Melson wiki - football elements detections!

The main task for this repository is to create software for the humanoid robot Melson based on computer vision. This part mainly focuses on football part for Melson. It uses ROS 2 - foxy. 

# Ball detection

Detection of the ball is based on few parts:

1) Calibrate HSV filters for ball
2) Detect ball on image
a) based on HoughCircle transform
b) based on contours processing

The results: 
- yellow circle - detected ball
- black number - diameter of the detected ball
- red circle - position of the center of current detected ball and previous few detections

![Ball1](https://github.com/nels3/ComputerVision4Melson/blob/main/documentation/ball1.png)

![Ball2](https://github.com/nels3/ComputerVision4Melson/blob/main/documentation/ball2.png)

![Ball3](https://github.com/nels3/ComputerVision4Melson/blob/main/documentation/ball3.png)

3) Computing distance to the ball (TBA)
4) Outputting position of the ball in global coordinates + markers for visualization (TBA)