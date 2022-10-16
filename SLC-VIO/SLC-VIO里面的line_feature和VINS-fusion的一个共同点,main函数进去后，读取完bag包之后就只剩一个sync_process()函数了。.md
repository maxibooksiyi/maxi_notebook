SLC-VIO里面的line_feature和VINS-fusion的一个共同点,main函数进去后，读取完bag包之后就只剩一个sync_process()函数了。
sync_process();

line_feature的主要部分就在sync_process()函数这个我昨天总结过了，今天发现VINS-fusion里面似乎也是的
https://gitee.com/maxibooksiyi/slc-vio_ws/blob/master/line_feature/line_feature_tracker/src/linefeature_tracker_node.cpp
![](https://foruda.gitee.com/images/1665898499522073351/ad11c111_8668676.png "屏幕截图")

https://gitee.com/maxibooksiyi/slc-vio_ws/blob/master/VINS-Fusion/structural_vio/src/rosNodeTest.cpp
![输入图片说明](https://foruda.gitee.com/images/1665898552747849442/a0254fda_8668676.png "屏幕截图")

sync_process()里面直接是个while(1)  是不是相当于替代掉while(ros::ok)
![输入图片说明](https://foruda.gitee.com/images/1665899186580413983/32742ae5_8668676.png "屏幕截图")


sync_process()调用了inputImage函数，inputImage函数调用了processMeasurements(); processMeasurements()调用processImage() processIMU(),似乎得到了位姿值
这么来看前端和后端似乎不是两个独立线程？


画圆画线都是在processImage()函数里面做的
https://gitee.com/maxibooksiyi/slc-vio_ws/blob/master/VINS-Fusion/structural_vio/src/estimator/estimator.cpp
![输入图片说明](https://foruda.gitee.com/images/1665899880962044230/1133e3a0_8668676.png "屏幕截图")


这是不是提供了一个新的看SLAM代码的思路，从main函数看起。