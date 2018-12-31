# [Ubuntu install of ROS Melodic](http://wiki.ros.org/melodic/Installation/Ubuntu)

```sh
sudo apt-get install git cmake
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
sudo apt-key adv --keyserver hkp://ha.pool.sks-keyservers.net:80 --recv-key 421C365BD9FF1F717815A3895523BAEEB01FA116
sudo apt update
sudo apt install ros-melodic-desktop-full
rosdep update
echo "source /opt/ros/melodic/setup.bash" >> ~/.bashrc
source ~/.bashrc
sudo apt install python-rosinstall python-rosinstall-generator python-wstool build-essential
```

# [Install Pangolin for visualization and user interface](https://github.com/stevenlovegrove/Pangolin#required-dependencies)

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
```

# [Install ORB-SLAM2](https://github.com/B10215037/ORB_SLAM2#ros-optional)

```sh
cd src
git clone https://github.com/B10215037/ORB_SLAM2.git
cd ORB_SLAM2
chmod +x build.sh
./build.sh
```

# [Install CUDA](https://developer.nvidia.com/cuda-downloads?target_os=Linux&target_arch=x86_64&target_distro=Ubuntu&target_version=1804&target_type=runfilelocal)

## [Install driver](https://blog.csdn.net/qq_37935670/article/details/80377196)

* Open BIOS to set supervisor password ([ACER](https://itsfoss.com/disable-secure-boot-in-acer/))
* Disable secure boot

```sh
ubuntu-drivers devices
sudo ubuntu-drivers autoinstall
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
## Build the ROS node

```sh
cd $MY_CATKIN_WORKSPACE/src
git clone https://github.com/uzh-rpg/rpg_open_remode.git
cd ..
source devel/setup.sh
catkin_make -DGTEST_ROOT=$MY_WORKSPACE/googletest/install
```