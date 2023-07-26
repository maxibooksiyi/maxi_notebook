现在再看高飞路径规划功能包里的waypoint_generator和waypoint_trajectory_generator 知道什么意思了吧，一个生成航点，一个基于航点优化生成轨迹！！！！
https://gitee.com/maxibooksiyi/minisnap_ros
![输入图片说明](https://foruda.gitee.com/images/1690333748019780344/9683049e_8668676.png "屏幕截图")

这应该就是Qp问题求解
https://gitee.com/maxibooksiyi/minisnap_ros/blob/master/src/waypoint_trajectory_generator/src/trajectory_generator_waypoint.cpp
![输入图片说明](https://foruda.gitee.com/images/1690333867939899603/59bb36fb_8668676.png "屏幕截图")