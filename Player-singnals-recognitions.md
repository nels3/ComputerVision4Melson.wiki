Welcome to the ComputerVision4Melson wiki - player signals recognitions!

The main task for this repository is to create software for the humanoid robot Melson based on computer vision. This part mainly focuses on freestyle for Melson. It uses ROS 2 - foxy. 

# Part 1 - user face recognition
package - person recognition

Algorithm:
1. Based on the OpenCV face detector find the areas with a human face
2. Using an earlier trained detector find out who's face is in the image
3. If this is main player face -> return the "main player detected" flag in msg. Latch the result, so it could be more stable
Trained on "smiling" face. Result:

a) detected

![Detected green1](https://github.com/nels3/ComputerVision4Melson/blob/main/documentation/face_green2.png)
![Detected green2](https://github.com/nels3/ComputerVision4Melson/blob/main/documentation/face_green3.png)
***

b) not detected (correct behavior and expected)

![Not detected red1](https://github.com/nels3/ComputerVision4Melson/blob/main/documentation/face_red1.png)
![Not detected red2](https://github.com/nels3/ComputerVision4Melson/blob/main/documentation/face_red2.png)
***

4. Create ROI under the face and search with template matching for KNR logo

5. If KNR logo present -> mark it in the result

Search template:

![Logo template](https://github.com/nels3/ComputerVision4Melson/blob/main/documentation/logo2.jpg)

Result:

![Detected logo](https://github.com/nels3/ComputerVision4Melson/blob/main/documentation/logo1.jpg)

TODO: 
Working on logo recognition to improve not finding logo if there is no logo on the image

# Part 2 - palm signal recognition
package - palm_signal_recognition

Algorithm:
1. Calibrate HSV filter for hand color skin

Thresholds windows:

![Thresholds1](https://github.com/nels3/ComputerVision4Melson/blob/main/documentation/calibration_thresholds1.jpg)
![Thresholds2](https://github.com/nels3/ComputerVision4Melson/blob/main/documentation/calibration_thresholds2.jpg)

Output mask:

![Output mask1](https://github.com/nels3/ComputerVision4Melson/blob/main/documentation/calibration1.jpg)
![Output mask2](https://github.com/nels3/ComputerVision4Melson/blob/main/documentation/calibration3.jpg)
![Output mask3](https://github.com/nels3/ComputerVision4Melson/blob/main/documentation/calibration2.jpg)

(beige wall behind)

2. Create ROI

![ROI](https://github.com/nels3/ComputerVision4Melson/blob/main/documentation/palm1_roi.jpg)

3. Create a mask for hand color skin
4. Do morphological processing on the mask
5. Calculate the position of the biggest area
6. Find mass center and position of defects
7. Find fingers that are enough far away of the center of the mass so they should be classified as finger's signal
8. Return numbers of fingers

Result:

***
![finger_mask0](https://github.com/nels3/ComputerVision4Melson/blob/main/documentation/palm0_mask.jpg)
![finger_res0](https://github.com/nels3/ComputerVision4Melson/blob/main/documentation/palm0_fingers.jpg)
***
![finger_mask1](https://github.com/nels3/ComputerVision4Melson/blob/main/documentation/palm1_mask.jpg)
![finger_res1](https://github.com/nels3/ComputerVision4Melson/blob/main/documentation/palm1_fingers.jpg)
***
![finger_mask3](https://github.com/nels3/ComputerVision4Melson/blob/main/documentation/palm3_mask.jpg)
![finger_res3](https://github.com/nels3/ComputerVision4Melson/blob/main/documentation/palm3_fingers.jpg)
***
![finger_mask5](https://github.com/nels3/ComputerVision4Melson/blob/main/documentation/palm5_mask.jpg)
![finger_res5](https://github.com/nels3/ComputerVision4Melson/blob/main/documentation/palm5_fingers.jpg)

TODO:
Stable the result.

# Part3 - hand signal recognition
package - hand_signal_detector 

Algorithm1:
1. Train hand detector
2. Apply detector on real image
3. Return the position of the hand on the image

Algorithm2:
1. Get the position of the hand on the image
2. Remember the last position
3. Wait for accept sign (bigger hand on image)
4. Send chosen gesture further
5. Wait for the robot to accomplish the task
