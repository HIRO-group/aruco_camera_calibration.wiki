1. Clone [HIRO's calibration package](https://github.com/HIRO-group/aruco_camera_calibration) in your home directory.

## Intrinsics (repeat for each camera)
_Compute camera focal length, center, and distortion parameters. Only need to do this once per camera._

1. Clone the [ROS ```camera_calibration``` package](http://wiki.ros.org/camera_calibration) in your catkin workspace + build + source.
2. Start a ```roscore``` in a terminal.
3. In another terminal, publish camera frames to a ROS topic: ```cd ~/aruco_camera_calibration/autolab_aruco && python publish_raw_img.py --cam=[left/right]```. Verify your image stream by running ```rosrun image_view image_view image:=/logitech/image``` in another terminal.
4. Confirm that your printed chessboard pattern has 10x7 squares (1 extra row + column of padding to 9x6). Also confirm that any given square has a width of 2.4cm.
<p align="center">
<img src="https://github.com/HIRO-group/hiro-workflow/assets/2506958/3b52438c-04dc-4a9a-b81f-ae31458fadeb" width=25% height=25%>
</p>

5. In yet another terminal, start the camera calibration routine: ```rosrun camera_calibration cameracalibrator.py --size 9x6 --square 0.024 image:=/logitech/image camera:=/logitech```.
6. Move the chessboard around in the camera frame to get complete coverage of x- and y-directions. Entire chessboard should be visible for data capture. Ensure there is ample coverage of chessboard skew and size by tilting the pattern and moving it further away from/closer to the camera center. When all bars in calibration GUI are green and full (besides skew), hit save and be patient until the window unfreezes.
<p align="center">
<img src="https://github.com/HIRO-group/hiro-workflow/assets/2506958/5572da67-f3aa-4b7d-9d28-b63a072335df" width=45% height=45%>
</p>

7. You can now terminate the ```roscore```, ```camera_publisher.py```, and ```cameracalibrator.py``` processes.
7. Grab the ```ost.yaml``` from ```/tmp/calibrationdata.tar.gz``` and place it in ```~/aruco_camera_calibration/autolab_aruco/```. Prepend ```[unique_identifier]_``` to filename. Example final name: ```left_ost.yaml```

## Extrinsics (repeat for each camera and robot)
_Compute camera pose in robot frame. Redo if camera or robot are relocated._

1. Tape the ArUco marker in a spot where it is both visible in the camera frame and accessible by the robot end-effector. Navigate to HIRO's calibration package: ```cd ~/aruco_camera_calibration/autolab_aruco```
<p align="center">
<img src="https://github.com/HIRO-group/hiro-workflow/assets/2506958/6fa7ff49-84f3-4ed4-b4e1-ecc46530a5af" width=25% height=25%>
</p>

2. Make sure marker is not occluded in the camera frame. Run ```python capture_image.py --cam=[left/right]```. Verify you're viewing the correct camera if multiple cameras are plugged in; change the ```--cam``` argument if not. Press SPACE to capture an image and then ESC to quit. 
3. Compute the transformation from tag to camera frame: ```python tag_to_camera.py --cam=[left/right]```
4. Touch each corner of the ArUco marker (in the order specified by the image below) with the robot end-effector and capture the end-effector positions in each state. Copy these xyz coordinates into ```~/aruco_camera_calibration/autolab_aruco/ee_positions.yaml```. You may use the provided ```capture_ee_positions.py``` script to capture and append a single EE position (for the Franka Emika Panda arm) to the ```ee_positions.txt``` file.
<p align="center">
<img src="https://github.com/HIRO-group/hiro-workflow/assets/2506958/2c35043c-0244-4760-8391-27b66740922b" width=20% height=20%>
<img src="https://github.com/HIRO-group/hiro-workflow/assets/2506958/818de99e-9d4a-4820-8f32-f02dc84e620a" width=20% height=20%>
<img src="https://github.com/HIRO-group/hiro-workflow/assets/2506958/a4371ddf-54ad-43d8-890b-dbb5e80394de" width=20% height=20%>
<img src="https://github.com/HIRO-group/hiro-workflow/assets/2506958/17c2b229-e2b6-4bb5-b433-18254d6f31f8" width=20% height=20%>
</p>

5. Make sure the ```ee_positions.txt``` file contains only 4 lines, i.e., 1 xyz tuple per corner, in the order specified above. Compute the transformation from the tag to the robot frame: ```python tag_to_robot.py```
6. Compute the transformation from the camera to the robot frame: ```python camera_to_robot.py```
7. Export camera to robot transform to ```yaml```: ```python transform_to_yaml.py --filename=T_cam_robot.tf```
8. Verify calibration by positioning the yellow AprilTag object anywhere on the table and moving end-effector to object location: ```test```. Check for XY position accuracy and z-orientation alignment of EE with object.
<p align="center">
<img src="https://github.com/HIRO-group/hiro-workflow/assets/2506958/af26ef48-85c9-4fd7-b781-89cef3b094fd" width=25% height=25%>
</p>
