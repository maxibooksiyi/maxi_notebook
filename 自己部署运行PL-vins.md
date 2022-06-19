我之前应该装过engin  opencv我看别人说3.2以上也可以 3.3.1是可以的。（这篇博客里面有说 https://blog.csdn.net/weixin_42705114/article/details/110875114?spm=1001.2014.3001.5501 )

![输入图片说明](https://images.gitee.com/uploads/images/2022/0305/001033_4769e65c_8668676.png "屏幕截图.png")

我发现我自己笔记本的Ubuntu的opencv就是3.2.0的
![输入图片说明](https://images.gitee.com/uploads/images/2022/0304/221834_36ff907d_8668676.png "屏幕截图.png")


根据那篇博客和PL-vins的readme说的
看了下feature_tracker/CMakeLists.txt，里面确实有三条绝对路径需要修改为自己电脑上对应的路径，这个路径不改，直接编译肯定是有错的。
https://gitee.com/maxibooksiyi/PL-VINS/blob/master/feature_tracker/CMakeLists.txt

这里也说了是三个
![输入图片说明](https://images.gitee.com/uploads/images/2022/0304/223454_4e72fd63_8668676.png "屏幕截图.png")


因为我的Ubuntu自带opencv3.2.0，默认找到的opencv就是3.2.0，所以我把那个cmaklist里面opencv的路径注释掉了，没必要专门找。
另外两个改下home及工作空间路径名称就可以了。
此时的feature_tracker/CMakeLists.txt，也是可以在我自己笔记本Ubuntu上编译通过的feature_tracker/CMakeLists.txt

```
cmake_minimum_required(VERSION 2.8.3)
project(feature_tracker)

set(CMAKE_BUILD_TYPE "Release")
set(CMAKE_CXX_FLAGS "-std=c++11")
set(CMAKE_CXX_FLAGS_RELEASE "-O3 -Wall -g")

find_package(catkin REQUIRED COMPONENTS
    roscpp
    std_msgs
    sensor_msgs
    cv_bridge
    camera_model
    message_filters
    )
#Set(OpenCV_DIR "/home/healer/Downloads/opencv3.2/opencv-3.2.0/build") # important find opencv version
find_package(OpenCV 3.2 QUIET)

catkin_package()

include_directories(
    ${catkin_INCLUDE_DIRS}
    )

set(CMAKE_MODULE_PATH ${PROJECT_SOURCE_DIR}/cmake)
find_package(Eigen3  REQUIRED)
include_directories(
  ${catkin_INCLUDE_DIRS}
  ${EIGEN3_INCLUDE_DIR}
  /home/maxi/PLvins_ws/src/PL-VINS/feature_tracker/src/line_descriptor/include # find LSD 
) 

add_executable(feature_tracker
    src/feature_tracker_node.cpp
    src/parameters.cpp
    src/feature_tracker.cpp
    )

target_link_libraries(feature_tracker ${catkin_LIBRARIES} ${OpenCV_LIBS})

# line detect and match
add_executable(LineFeature_tracker    
    src/linefeature_tracker_node.cpp
    src/parameters.cpp
    src/linefeature_tracker.cpp
    src/tic_toc.h

    src/line_descriptor/src/binary_descriptor_custom.cpp
    src/line_descriptor/src/binary_descriptor_matcher.cpp
    src/line_descriptor/src/bitarray_custom.hpp
    src/line_descriptor/src/bitops_custom.hpp
    src/line_descriptor/src/draw_custom.cpp
    src/line_descriptor/src/LSDDetector_custom.cpp
    src/line_descriptor/src/precomp_custom.hpp
    src/line_descriptor/src/types_custom.hpp
)
# /home/healer/PL-VINS/PLVINS/PL-VINS/feature_tracker
target_link_libraries(LineFeature_tracker 
${catkin_LIBRARIES} 
${OpenCV_LIBS}
/home/maxi/PLvins_ws/src/PL-VINS/feature_tracker/src/line_descriptor/lib/liblinedesc.so  # line feature
)
```


我居然一次性编译成了！！！！看来我对cmaklists里面oepncv路径的理解没错。
![输入图片说明](https://images.gitee.com/uploads/images/2022/0304/224452_e9e53c93_8668676.png "屏幕截图.png")


可以运行但是我没有下bag包。
运行命令是

```
roslaunch plvins_estimator euroc_fix_extrinsic.launch
rosbag play YOUR_PATH_TO_DATASET/MH_05_difficult.bag
```

![输入图片说明](https://images.gitee.com/uploads/images/2022/0304/224948_408b4bac_8668676.png "屏幕截图.png")
![输入图片说明](https://images.gitee.com/uploads/images/2022/0304/225016_8ddc369e_8668676.png "屏幕截图.png")


看来在装了vins fusion的环境下装PL-vins应该比较快，很多需要的依赖都应该有了。


加载的config文件，还是config文件夹下的。
https://gitee.com/maxibooksiyi/PL-VINS/blob/master/vins_estimator/launch/euroc_fix_extrinsic.launch
![输入图片说明](https://images.gitee.com/uploads/images/2022/0305/083138_fc5d0709_8668676.png "屏幕截图.png")




开始试着用D435i跑
![输入图片说明](https://images.gitee.com/uploads/images/2022/0305/203807_1d05ef75_8668676.png "屏幕截图.png")


似乎不能直接套vins-fusion的配置文件，因为它是基于单目IMU的,应该是用vins mono的配置文件。


确实换成vins-mono的配置文件就好了（我用的之前电子科大的vins mono的yaml文件），而且要先把D435i移动几下才会有位姿数据发出，rviz也才有显示
![输入图片说明](https://images.gitee.com/uploads/images/2022/0305/205251_60aae693_8668676.png "屏幕截图.png")



初步跑了下似乎效果还不错，定位还是挺准的。
![输入图片说明](https://images.gitee.com/uploads/images/2022/0305/205818_8834f8a0_8668676.png "屏幕截图.png")


不知道最后为什么卡死了。

![输入图片说明](https://images.gitee.com/uploads/images/2022/0305/211052_b0c28edd_8668676.png "屏幕截图.png")
每次都是我在比较大的转弯的时候它就会卡死或者挂掉。


这回算是相对完整跑完了一回，拐弯的时候我特地拐大一点，不急。没有中途卡死，起点和终点没有重合是因为确实不是在一个位置。

从这可以看到，回来的时候其实重得没有那么好，有点像单纯跑双目的时候。不过我是不是可以把回环打开？
![输入图片说明](https://images.gitee.com/uploads/images/2022/0305/211729_d9bbc6b7_8668676.png "屏幕截图.png")



发出的位姿话题频率是10hz。
![输入图片说明](https://images.gitee.com/uploads/images/2022/0305/212249_08c032d7_8668676.png "屏幕截图.png")


这个开始晃也是有技巧的，晃完需要放回桌面这个时候才有位姿数据输出，你不放回桌面一直在那晃也是不行的。


我想跑一下那个带有回环的，报错。
![](https://images.gitee.com/uploads/images/2022/0305/213326_f0f6e4c9_8668676.png "屏幕截图.png")


用D435i跑PLVINS的命令

```
roslaunch realsense2_camera rs_camera_vins.launch
roslaunch plvins_estimator euroc_fix_extrinsic_maxi_d435i.launch
```



20220619
之前在跑这个PLVINS的时候，在转弯比较大的时候会挂掉或者卡死，可能是这个原因
https://blog.csdn.net/weixin_44580210/article/details/98661696
![输入图片说明](https://images.gitee.com/uploads/images/2022/0619/140425_ffd61c7c_8668676.png "屏幕截图.png")