估计重力方向，估计尺度，我好理解，估计速度是为啥，因为你匀速的时候加速度是为0的？加速度计检测不出来？


![输入图片说明](https://foruda.gitee.com/images/1684246686400534571/a7f99c1e_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1684420873790416492/c2d1a107_8668676.png "屏幕截图")

https://www.sohu.com/a/348863653_715754
![输入图片说明](https://foruda.gitee.com/images/1684248445756847233/8ce37664_8668676.png "屏幕截图")

https://mp.weixin.qq.com/s/qZzWz-ZMXiOhU2L7Kpy78g
![输入图片说明](https://foruda.gitee.com/images/1684248963418711113/dc092cd9_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1684250385204599032/9ede1a37_8668676.png "屏幕截图")

这里也有人发问，为什么要优化速度？
https://blog.csdn.net/iwanderu/article/details/104672579
![输入图片说明](https://foruda.gitee.com/images/1684250601592099135/84022ffd_8668676.png "屏幕截图")


估计重力方向，一方面确实是要确定世界坐标系的方向，另一方面，加速度计剔除了重力才能得到真正的自身的加速度
![输入图片说明](https://foruda.gitee.com/images/1684250759469999845/6182e607_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1684251109879720192/ccf5d503_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1684254797705577880/0e772a29_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1684254775405825999/19335bb0_8668676.png "屏幕截图")

这从vins代码中直接明确了， 优化变量就这几个，速度 重力 尺度           还有一个陀螺仪偏置没有放在这里
![输入图片说明](https://foruda.gitee.com/images/1684257725944565912/0da6f31a_8668676.png "屏幕截图")

https://mp.weixin.qq.com/s/qZzWz-ZMXiOhU2L7Kpy78g
![输入图片说明](https://foruda.gitee.com/images/1684289364712229609/40c34f19_8668676.png "屏幕截图")

为什么有的优化加速度的偏置有的不优化加速度的偏置
https://mp.weixin.qq.com/s/qZzWz-ZMXiOhU2L7Kpy78g
![输入图片说明](https://foruda.gitee.com/images/1684289458362133752/9ec95124_8668676.png "屏幕截图")


需要知道图像帧的初始速度的原因是，加速度积分是基于图像帧初始速度来的，加速度积分是测的加速度。举个例子，你车子匀速往前，那默认横向加速度为0.预积分为0，得出的位移为0，那肯定不对，所以初始化需要算出每帧的速度，后面下面再来一帧的时候，再预积分给初值才准确啊，你双目IMU下一帧的初值不是靠的IMU预积分么。所以之前看到一个CSDN里面有人发问，为什么要优化速度，现在知道原因了吧。
![输入图片说明](https://foruda.gitee.com/images/1684327848728731067/e4ec993d_8668676.png "屏幕截图")

看这个公式就好理解了，为什么要估计bias和重力。噪声可能没法避免就不估计了，IMU的偏置影响不大就不估计了，所以最后就只剩下估计陀螺仪的bias和重力了，为了得到准确的角速度和不包含重力的机体加速度。
![输入图片说明](https://foruda.gitee.com/images/1684334859189340852/3afdca93_8668676.png "屏幕截图")

这里也解释了我什么要估计速度。
https://zhuanlan.zhihu.com/p/590537683
![输入图片说明](https://foruda.gitee.com/images/1684338884222962004/05f4b05b_8668676.png "屏幕截图")

这里也说了，不进行IMU初始化，无法消除重力对IMU预积分的影响。IMU预积分用的加速度是自身实际的加速度，不包含重力加速度的加速度。
![输入图片说明](https://foruda.gitee.com/images/1684379997322605056/c29e40bc_8668676.png "屏幕截图")

你看IMU预积分的时候，加速度上的积分都得先减去重力！！！！！现在从公式层面理解了吧！！！！，估计出的重力用在了哪里，并如何减去！！！！
![输入图片说明](https://foruda.gitee.com/images/1684380186297762117/e6d10b57_8668676.png "屏幕截图")

这里也说了为什么不估计加速度计的bias
![输入图片说明](https://foruda.gitee.com/images/1690365610217264553/7fa299f5_8668676.png "屏幕截图")

从这也可以看出这几个量是视觉惯性SLAM初始化里面通常要估计的几个量。
https://mp.weixin.qq.com/s/7nnk8E7s7DMd2uJKJ4dS7A
![输入图片说明](https://foruda.gitee.com/images/1690372519669712916/a1a2a0ce_8668676.png "屏幕截图")