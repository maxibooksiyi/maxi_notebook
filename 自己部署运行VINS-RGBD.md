https://github.com/STAR-Center/VINS-RGBD

VINS-RGBD-FAST是基于这个VINS-RGBD改的，当然我也看到这个VINS-RGBD已经三年没有更新代码了。

在装了VINS-RGBD-FAST的ubuntu上一次性编译通过，关键是已经装了Sophus  opencv版本是3.2.0

运行出现报错
![输入图片说明](https://foruda.gitee.com/images/1663409606501242020/1594d3f5_8668676.png "屏幕截图")

感觉可能是opencv的版本问题
https://blog.csdn.net/wszswllnzn_/article/details/101026508
![输入图片说明](https://foruda.gitee.com/images/1663409768779310144/ac4bfd1a_8668676.png "屏幕截图")

我的启动命令是

```
roslaunch realsense2_camera rs_camera_temp.launch   //启动D435i，确保发出深度图对齐RGB的图像话题
roslaunch vins_estimator vins_rviz.launch
roslaunch vins_estimator realsense_color.launch
```
