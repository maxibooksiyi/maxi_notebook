

```
sudo apt-get install python3-catkin-tools python3-vcstool python3-osrf-pycommon
sudo apt-get install libglew-dev libopencv-dev libyaml-cpp-dev 
sudo apt-get install libblas-dev liblapack-dev libsuitesparse-dev
```


```
mkdir svo_ws && cd svo_ws
# see below for the reason for specifying the eigen path
catkin config --init --mkdirs --extend /opt/ros/<ROS-DISTRO> --cmake-args -DCMAKE_BUILD_TYPE=Release -DEIGEN3_INCLUDE_DIR=/usr/include/eigen3
```


catkin_build
![输入图片说明](https://foruda.gitee.com/images/1688994546680006744/77f96bc1_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1688994852601617560/353bf8f7_8668676.png "屏幕截图")