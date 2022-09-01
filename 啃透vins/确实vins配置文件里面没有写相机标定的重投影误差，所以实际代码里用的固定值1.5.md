确实vins配置文件里面没有写相机标定的重投影误差，所以实际代码里用的固定值1.5,记得当时讲代码的时候也看到了，就是直接用的1.5

所以等于vins的视觉残差项的协方差是个固定值，只能通过调整IMU的协方差来调整视觉和IMU之间的权重？我之前调整IMU那些噪声项大小是可以影响最后的轨迹的，IMU噪声大了，跑双目IMU的时候的轨迹更接近于单纯跑双目的（从偏移程度看），应该是系统信双目多一些。当然整体还是双目IMU好些。

https://gitee.com/maxibooksiyi/VINS-Fusion/blob/master/vins_estimator/src/estimator/estimator.cpp
![输入图片说明](https://foruda.gitee.com/images/1662045456107860078/867fdb20_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1662045512162659621/3f7fc4dd_8668676.png "屏幕截图")