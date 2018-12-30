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
cd XXX
git clone https://github.com/stevenlovegrove/Pangolin.git
cd Pangolin
mkdir build
cd build
cmake ..
cmake --build .
```

# [Create ROS workspace](https://www.jianshu.com/p/dbf39b9e4617)

```sh
mkdir -p ~/XXX/src
cd ~/XXX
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