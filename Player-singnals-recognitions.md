Welcome to the ComputerVision4Melson wiki!

The main task for this repository is to create software for the humanoid robot Melson based on computer vision. It uses ROS 2 - foxy. 

# Part 1 - user face recognition
package - person recognition

Algorithm:
1. Based on the OpenCV face detector find the areas with a human face
2. Using an earlier trained detector find out who's face is in the image
3. If this is main player face -> return the "main player detected" flag in msg. Latch the result, so it could be more stable
4. Create ROI under the face and search with template matching for KNR logo
5. If KNR logo present -> mark it in the result

TODO: 
Working on logo recognition to no find logo if there is no logo on the image

# Part 2 - palm signal recognition
package - palm_signal_recognition

Algorithm:
1. Calibrate HSV filter for hand color skin
2. Create a mask for hand color skin
3. Do morphological processing on the mask
4. Calculate the position of the biggest area
5. Find mass center and position of defects
6. Find fingers that are enough far away of the center of the mass so they should be classified as finger's signal
7. Return numbers of filter

TODO:
Stable the result.

#Part3 - hand signal recognition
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