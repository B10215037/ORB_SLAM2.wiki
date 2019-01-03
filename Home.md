# [Ubuntu install of ROS Melodic](http://wiki.ros.org/melodic/Installation/Ubuntu)

```sh
sudo apt-get install git cmake
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
sudo apt-key adv --keyserver hkp://ha.pool.sks-keyservers.net:80 --recv-key 421C365BD9FF1F717815A3895523BAEEB01FA116
sudo apt update
sudo apt install ros-melodic-desktop-full
rosdep update
# echo "source /opt/ros/melodic/setup.bash" >> ~/.bashrc
# source ~/.bashrc
sudo apt install python-rosinstall python-rosinstall-generator python-wstool build-essential
```

# Set environment variables

```sh
echo "export MY_WORKSPACE=XXX" >> ~/.bashrc
echo "export MY_CATKIN_WORKSPACE=XXX" >> ~/.bashrc
```


# [Build Pangolin for visualization and user interface](https://github.com/stevenlovegrove/Pangolin#required-dependencies)

```sh
sudo apt-get install libglew-dev
cd $MY_WORKSPACE
git clone https://github.com/stevenlovegrove/Pangolin.git
cd Pangolin
mkdir build
cd build
cmake ..
cmake --build .
```

# [Create ROS workspace](https://www.jianshu.com/p/dbf39b9e4617)

```sh
mkdir -p $MY_CATKIN_WORKSPACE/src
cd $MY_CATKIN_WORKSPACE
catkin_make
echo "source \$MY_CATKIN_WORKSPACE/devel/setup.bash" >> ~/.bashrc
```

# [(Optional) Build usb_cam](https://www.jianshu.com/p/dbf39b9e4617)

```sh
cd $MY_CATKIN_WORKSPACE/src
git clone https://github.com/ros-drivers/usb_cam.git
cd usb_cam
mkdir build
cd build
cmake ..
make
sudo apt-get install v4l-utils
```

# [(Optional) Build gscam](https://github.com/ros-drivers/gscam)

```sh
sudo apt-get install gstreamer1.0-tools libgstreamer1.0-dev libgstreamer-plugins-base1.0-dev libgstreamer-plugins-good1.0-dev
cd $MY_CATKIN_WORKSPACE/src
git clone https://github.com/ros-drivers/gscam.git
cd ..
catkin_make pkg:=gscam
```
## [Run gscam](http://wiki.ros.org/gscam)

```sh
roscd gscam
mkdir launch
cd launch
```

* Create launch file, ex:

```xml
<launch>
  <!-- Set this to your camera's name -->
  <arg name="cam_name" value="my_cam" />

  <!-- Start the GSCAM node -->
  <env name="GSCAM_CONFIG" value="rtspsrc location=rtsp://USERNAME:PASSWORD@IP:PORT latency=10 ! rtph264depay ! decodebin ! videoconvert" />
  <node pkg="gscam" type="gscam" name="$(arg cam_name)">
    <param name="camera_name" value="$(arg cam_name)" />
    <!-- <param name="camera_info_url" value="package://localcam/calibrations/NAME.yaml" /> -->
    <remap from="camera/image_raw" to="$(arg cam_name)/image_raw" />
  </node>

  <!-- Provide rectification -->
  <!-- <node pkg="image_proc" type="image_proc" name="ip_cam_image_proc" ns="$(arg cam_name)" /> -->

  <!-- View the raw and rectified output -->
  <!-- <node pkg="image_view" type="image_view" name="my_cam_view" >
    <remap from="image" to="$(arg cam_name)/image_raw" />
  </node> -->
    
  <!-- <node pkg="image_view" type="image_view" name="my_cam_view_rect" >
    <remap from="image" to="/$(arg cam_name)/image_rect_color" />
  </node> -->
</launch>

```

```sh
roscore

roslaunch gscam XXX.launch
```

## [Run calibration](https://www.jianshu.com/p/dbf39b9e4617)

* [Calibration chessboard (A4).pdf](https://github.com/artoolkit/artoolkit5/blob/master/doc/patterns/Calibration%20chessboard%20(A4).pdf)

```sh
roscore

roslaunch usb_cam usb_cam-test.launch

rosrun camera_calibration cameracalibrator.py --size 7x5 --square 0.03 image:=/usb_cam/image_raw camera:=/usb_cam
```

# [Build ORB-SLAM2](https://github.com/B10215037/ORB_SLAM2#ros-optional)

```sh
cd src
git clone https://github.com/B10215037/ORB_SLAM2.git
cd ORB_SLAM2
chmod +x build.sh
./build.sh
chmod +x build_ros.sh
./build_ros.sh
```

## [Running Monocular Node](https://github.com/raulmur/ORB_SLAM2#running-monocular-node)

```sh
roscore

roslaunch usb_cam usb_cam-test.launch

rosrun ORB_SLAM2 Mono PATH_TO_VOCABULARY PATH_TO_SETTINGS_FILE
```

# Install CUDA

## [Install driver](https://blog.csdn.net/qq_37935670/article/details/80377196)

* Open BIOS to set supervisor password ([ACER](https://itsfoss.com/disable-secure-boot-in-acer/))
* Disable secure boot

```sh
ubuntu-drivers devices
sudo ubuntu-drivers autoinstall
```

## Install CUDA Toolkit

```sh
sudo apt install nvidia-cuda-toolkit
```

## [Check CUDA toolkit and compatible driver versions](https://docs.nvidia.com/cuda/cuda-toolkit-release-notes/index.html#major-components)

```sh
nvidia-smi
cat /proc/driver/nvidia/version
nvcc --version
```

# [Build SVO](https://github.com/uzh-rpg/rpg_svo/wiki/Installation:-ROS#vikit---some-useful-tools-that-we-need)

## [Fix Sophus](https://blog.csdn.net/qq_40641575/article/details/81006349)

```sh
cd $MY_WORKSPACE
git clone https://github.com/strasdat/Sophus.git
cd Sophus
git checkout a621ff
mkdir build
cd build
cmake ..
make
```

```sh
cd $MY_WORKSPACE
git clone https://github.com/uzh-rpg/fast.git
cd fast
mkdir build
cd build
cmake ..
make
cd $MY_CATKIN_WORKSPACE/src
git clone https://github.com/uzh-rpg/rpg_vikit.git
git clone https://github.com/uzh-rpg/rpg_svo.git
cd ..
catkin_make
```

# [Build REMODE](https://github.com/uzh-rpg/rpg_open_remode/wiki/Build-REMODE#dependencies)

## Install googletest 1.7

```sh
cd $MY_WORKSPACE
git clone https://github.com/google/googletest.git
cd googletest
git checkout release-1.7.0
mkdir build && cd build
cmake ..
make
cd ..
mkdir install
cp -r include install
cp build/*.a install
```

## [Build REMODE without ROS](https://github.com/uzh-rpg/rpg_open_remode/wiki/Build-REMODE#build-without-ros)

```sh
cd $MY_WORKSPACE
git clone https://github.com/ayushgaud/rpg_open_remode.git
cd $MY_WORKSPACE/rpg_open_remode
mkdir build && cd build
cmake -DGTEST_ROOT=$MY_WORKSPACE/googletest/install -DBUILD_ROS_NODE=OFF ..
make
```

### [Test REMODE](https://github.com/uzh-rpg/rpg_open_remode/wiki/Test-REMODE)

```sh
cd $MY_WORKSPACE/rpg_open_remode
wget http://rpg.ifi.uzh.ch/datasets/remode_test_data.zip
unzip remode_test_data.zip
echo "export RMD_TEST_DATA_PATH=\$MY_WORKSPACE/rpg_open_remode/test_data"  >> ~/.bashrc
cd $MY_WORKSPACE/rpg_open_remode/bin
./dataset_main
```

## Build REMODE ROS node

```sh
cd $MY_CATKIN_WORKSPACE/src
git clone https://github.com/ayushgaud/rpg_open_remode.git
cd ..
source devel/setup.sh
catkin_make -DGTEST_ROOT=$MY_WORKSPACE/googletest/install
```

# Run ORB-SLAM2 + REMODE with USB camera

## REMODE launch file

* Same calibration parameter as orb-slam 2 yaml
* Add `<remap from="/svo/dense_input" to="/ORB/DenseInput"/>`

```sh
roscore

# roslaunch usb_cam usb_cam-test.launch
roslaunch gscam rtsp.launch

rosrun ORB_SLAM2 Mono $MY_CATKIN_WORKSPACE/src/ORB_SLAM2/Vocabulary/ORBvoc.bin $MY_CATKIN_WORKSPACE/src/ORB_SLAM2/myCam.yaml

roslaunch rpg_open_remode myCam.launch

rosrun rviz rviz -d $MY_CATKIN_WORKSPACE/src/rpg_open_remode/open_remode.rviz
```