把ManhattanSLAM改为基于ROS的，是不是像把ORBSLAM弄成ROS的一样，因为ManhattanSLAM是基于ORBSLAM2的
https://blog.csdn.net/weixin_50508111/article/details/125428259?spm=1001.2014.3001.5502
![输入图片说明](https://foruda.gitee.com/images/1660989715372465894/屏幕截图.png "屏幕截图.png")


或者参考别人怎么把PlanarSLAM改为PlanarSLAM_ros
https://gitee.com/maxibooksiyi/PlanarSLAM_ros
![输入图片说明](https://foruda.gitee.com/images/1660990561572679707/屏幕截图.png "屏幕截图.png")



```
catkin_create_pkg ManhattanSLAM roscpp std_msgs cv_bridge message_filters
```
![输入图片说明](https://foruda.gitee.com/images/1660991291635675360/屏幕截图.png "屏幕截图.png")

似乎照着PlanarSLAM_ros的方法弄不成
catkin_make编译出来就是这个样子的，没有编译出节点
![输入图片说明](https://foruda.gitee.com/images/1660994759397309710/屏幕截图.png "屏幕截图.png")

没法用ROS跑，多多少少还是有些不足啊。