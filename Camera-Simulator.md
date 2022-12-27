## Camera Simulator

I used [ROS2 video streamer](https://github.com/klintan/ros2_video_streamer) node to simulate a camera sensor. 

Here are the steps to install it:

### 1. Install ROS2 

You can either install it on the host Ubuntu machine or use docker. Here are the steps for installing ROS2 on Ubuntu:
- Follow the instruction from the [official docs](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debians.html).
- Next, install `rosdep` and `colcon`. We will need them to build the node: 

```bash
sudo apt-get install python3-rosdep
sudo rosdep init
rosdep update
sudo apt-get install python3-colcon-common-extensions
```
- Finally, create workspace folder if you don't have it already.

If you decide to use docker, then just run the following command:
```bash
sudo docker run -it osrf/ros:humble-desktop
```

### 2. Setup ROS2 Video Streamer 
- Clone [this](https://github.com/klintan/ros2_video_streamer) git repo. Run the following command inside your ROS2 workspace directory: 

```bash
mkdir src
cd src
git clone https://github.com/klintan/ros2_video_streamer
```

- Install dependencies and build node (run inside workspace directory, not inside `src` directory)

```bash
sudo apt-get update
sudo apt-get install -y python3-natsort
rosdep install -i --from . -y
colcon build --symlink-install
```
- One last thing, source workspace

```bash
source ./install/setup.bash
```

**Note:** you will need to have a video when running the node. If you don't have a video, then you can download one from [here](https://github.com/Ankur-singh/ros2_prac/blob/main/assets/demo_video.mp4) by running the following command:

```bash
wget https://github.com/Ankur-singh/ros2_prac/blob/main/assets/demo_video.mp4
```
or if you are using docker then you can also copy the video file inside the docker using `docker cp` command.

Now you can run the `camera_simulator` node using the following command:

```bash
ros2 run camera_simulator camera_simulator --type video --path ./demo_video.mp4 --loop
```
### 3. Visualization
To see the image, open another terminal and run `rqt`. Make sure you source both *ros2* and your workspace's `setup.bash` file else you will get error.

- Inside *rqt* GUI, first selection *Image View* from Plugins > Visualization > Image View

![image](https://github.com/Ankur-singh/ros2_prac/blob/main/assets/01_image_viewer.png)

- Next from the drop down, selection `/image/image_raw` topic. You should be able to see the video.

![image](https://github.com/Ankur-singh/ros2_prac/blob/main/assets/02_image_raw.png)

Since this node is simulating a camera, the message type is `sensor_msgs/msg/Image`. This is the exact message type expected by our yolov5 inference pipeline.

Next, I plan to get ROS nodes for ZED and IP camera working. I faced several dependency and build issues last time I tried. Will give a try again. 