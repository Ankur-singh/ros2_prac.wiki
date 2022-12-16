## 1. Setting up CUDA

I have tried building Isaac ROS container and ROS nodes with CUDA 11.5, 11.7 and 12.0. I was only able to get it working for CUDA 11.7

You can skip this step if you already have CUDA 11.7 installed. To check your CUDA version, run `nvcc --version`. 

If you have some other version of CUDA, then you will have to uninstall it first. On Ubuntu you can run the following commands

remove CUDA toolkit:

```bash
sudo zypper remove "cuda*" "*cublas*" "*cufft*" "*cufile*" "*curand*" \
 "*cusolver*" "*cusparse*" "*gds-tools*" "*npp*" "*nvjpeg*" "nsight*" "*nvvm*"
```

remove NVIDIA Drivers:

```bash
sudo apt-get --purge remove "*nvidia*" "*libxnvctrl*"
```

finally, clean up the uninstall:

```bash
sudo apt-get autoremove
```

To make sure everything was uninstalled properly, again try running `nvcc --version`. You should get an error that `nvcc` command is not found.

Now, we can install CUDA toolkit by running the following :

```bash
wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2004/x86_64/cuda-ubuntu2004.pin
sudo mv cuda-ubuntu2004.pin /etc/apt/preferences.d/cuda-repository-pin-600
sudo apt-key adv --fetch-keys https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2004/x86_64/3bf863cc.pub
sudo add-apt-repository "deb https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2004/x86_64/ /"
sudo apt-get update
sudo apt-get -y install cuda-11-7
```

if you get any error while executing the above commands, follow the installation instructions [here](https://developer.nvidia.com/cuda-11-7-0-download-archive?target_os=Linux&target_arch=x86_64&Distribution=Ubuntu&target_version=20.04).

**Note:** when running the last command (i.e. `sudo apt-get -y install cuda`) replace `cuda` with `cuda-11-7` because `cuda` will install the latest version of the toolkit.

Next, we will have to install `nvidia-container-runtime`

```bash
sudo apt-get install nvidia-container-runtime
```

Last step would be to make `nvidia` as your default docker runtime

```bash
tee /etc/docker/daemon.json << EOF
{
    "runtimes": {
        "nvidia": {
            "path": "/usr/bin/nvidia-container-runtime",
            "runtimeArgs": []
        }
    },
    "default-runtime": "nvidia"
}
EOF
```

Lets restart the docker daemon and check if everything is fine 

```bash
sudo systemctl restart docker
```

then run `nvidia-smi` and `nvcc --version`

## 2. Setting up YOLOv5 with Isaac ROS

First, you will have to install `git-lfs` 

```bash
sudo apt-get install git-lfs
```

Next, you can follow the instructions from this [GitHub repo](https://github.com/NVIDIA-AI-IOT/YOLOv5-with-Isaac-ROS)

## 3. Connecting to FoxGlove

Once you are inside the container, run the following to start the rosbridge server

```bash
ros2 launch rosbridge_server rosbridge_websocket_launch.xml
```

This will start the server at port `ws://localhost:9090` . Note, its starts with `ws` because its a WebSocket connection. For more details, and for other connection options refer [this](https://foxglove.dev/docs/studio/connection/ros2).

## 4. Zed Camera

I was able to run the zed camera on the host machine but when I tried installing it in the Isaac ROS container I ran into errors. I after trying a couple of different approaches but it was all in vain. Finally, I ran the zed node in different docker container. Here are the steps for both:

### Host Machine

First, install `zstd`

```bash
sudo apt install zstd
```

Next, download the ZED SDK. Here, I am downloading the SDK for Ubuntu 20 and CUDA 11.7 

```bash
wget -O ZED_SDK_Ubuntu20_cuda11.7_v3.8.2.zstd.run https://download.stereolabs.com/zedsdk/3.8/cu117/ubuntu20 
```

make it executable and run it

```bash
chmod +x ZED_SDK_Ubuntu20_cuda11.7_v3.8.2.zstd.run
./ZED_SDK_Ubuntu20_cuda11.7_v3.8.2.zstd.run
```

This will prompt a few questions regarding various packages you want to install. So, depending on your use-case, you can select the packages you need. I will suggest installing the **samples** because it comes with various tools that you can use to test your installation. Try opening ZED explorer to see if you are able to access the camera feed.

### Docker

Other option is to used Docker. This one is pretty straight forward

```bash
docker pull stereolabs/zed:3.8-runtime-cuda11.7-ubuntu20.04
xhost +si:localuser:root
docker run --gpus all -it --privileged -e DISPLAY -v /tmp/.X11-unix:/tmp/.X11-unix stereolabs/zed:3.8-runtime-cuda11.7-ubuntu20.04
```

The **`--gpus all`** command adds all available GPUs to the container, and **`--privileged`**
 grants permission to the container to access the camera connected on USB.

Once you have setup the SDK using either one of the above methods, you can install `zed-ros2-wrapper` node that lets you access ZED camera

```bash
cd ~/ros2_ws/src/ #use your current ros2 workspace folder
git clone  --recursive https://github.com/stereolabs/zed-ros2-wrapper.git
cd ..
rosdep install --from-paths src --ignore-src -r -y
colcon build --symlink-install --cmake-args=-DCMAKE_BUILD_TYPE=Release
echo source $(pwd)/install/local_setup.bash >> ~/.bashrc
source ~/.bashrc
```

Time to launch ZED node

```bash
ros2 launch zed_wrapper zed2.launch.py
```

The node will publish both original and stereo rectified left and right images. Here is a list of the image topics:

- `rgb/image_rect_color`: Color rectified image (left image by default)
- `rgb/image_raw_color`: Color unrectified image (left image by default)
- `right/image_rect_color`: Color rectified right image
- `right/image_raw_color`: Color unrectified right image
- `left/image_rect_color`: Color rectified left image
- `left/image_raw_color`: Color unrectified left image
- `confidence/confidence_image`: Confidence map

Complete list of image topics can be found [here](https://www.stereolabs.com/docs/ros2/zed-node/#published-topics).

## Next Step:
- complete ROS launch documentation
- understand the message type of zed node topics and compare it with the message type of Realsense node topic (used by the source repo) 
- If required, update the `isaac_ros_dnn_encoder` node
- Complete the end2end pipeline. Zed node captures the image and publishes it to a topic that can be consumed by `isaac_ros_dnn_encoder` node running in another docker container. 
