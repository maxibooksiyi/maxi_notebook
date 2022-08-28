用g2o的话是否要列写残差和雅可比，我记得好像也是需要的啊。

在写边的时候是要写误差函数的
![输入图片说明](https://foruda.gitee.com/images/1661687160283907669/81350c47_8668676.png "屏幕截图")

这里讲到说，边代表误差，对于投影过程，边代表重投影误差。
![输入图片说明](https://foruda.gitee.com/images/1661688450848510079/5808a586_8668676.png "屏幕截图")


ORBSLAM3里面有好多种模式，单目，双目，双目IMU，RGBD，对于不同的模式，它的边也是不一样的。

计算误差   视频里面也说了计算雅可比
![输入图片说明](https://foruda.gitee.com/images/1661689125522642249/1d9961d6_8668676.png "屏幕截图")
两个作差就是重投影误差了。
![输入图片说明](https://foruda.gitee.com/images/1661689248293160750/ed0b83dc_8668676.png "屏幕截图")

g2o里面是可以设置雅可比的
https://www.jianshu.com/p/2e96e554a1d0
![输入图片说明](https://foruda.gitee.com/images/1661689887544725375/24fcaa7c_8668676.png "屏幕截图")


![输入图片说明](https://foruda.gitee.com/images/1661690628671738826/3db96d70_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1661690939257709372/5bc22ab8_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1661691553682692977/a89d218b_8668676.png "屏幕截图")

但是我搜ORBSLAM3的雅可比推导的时候，就搜不到东西，不知道为什么。
![输入图片说明](https://foruda.gitee.com/images/1661691650011918728/306db408_8668676.png "屏幕截图")


onlypose的意思是只优化位姿，不优化三维点，它是一个一元边。这是否就是高翔在《视觉SLAM十四讲》里面说到的位姿图优化，不优化路标点了
![输入图片说明](https://foruda.gitee.com/images/1661695534388267251/bf027786_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1661696157857529177/80ca8d16_8668676.png "屏幕截图")