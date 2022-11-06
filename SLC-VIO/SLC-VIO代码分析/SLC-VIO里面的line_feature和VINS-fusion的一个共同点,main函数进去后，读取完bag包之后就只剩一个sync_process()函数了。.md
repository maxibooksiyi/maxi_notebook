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
Check left窗口的显示也就是在这里
![输入图片说明](https://foruda.gitee.com/images/1665904134477196955/8356c516_8668676.png "屏幕截图")


这是不是提供了一个新的看SLAM代码的思路，从main函数看起。

这些关键的东西都在processImage()里面了，结构线的三角化函数是f_manager.triangulateLine(Ps, tic, ric, Rws, Which_Rws, Rws_state);
![](https://foruda.gitee.com/images/1665900200829338752/f843f274_8668676.png "屏幕截图")
processImage()里面调用了优化函数实现优化，没有多线程进行，就是一个mian函数干到底！！！！可能它这也不追求实时性。
那现在整个关系明了了
![](https://foruda.gitee.com/images/1665900249480323219/8f23ea62_8668676.png "屏幕截图")


![输入图片说明](https://foruda.gitee.com/images/1665900779343168412/685e4151_8668676.png "屏幕截图")

这里也是分为初始化和滑窗两个来弄的
![输入图片说明](https://foruda.gitee.com/images/1665903154856919071/08cc1992_8668676.png "屏幕截图")

processImage()里面也有调用Estimator::get_start_frame函数，根据消失点探测曼哈顿世界方向
![输入图片说明](https://foruda.gitee.com/images/1665903331382006150/c288170c_8668676.png "屏幕截图")

自己可以整理写出一个流程图出来，一个函数调用图，一个逻辑框图。
![输入图片说明](https://foruda.gitee.com/images/1665903768228151916/d03cd2a5_8668676.png "屏幕截图")



![输入图片说明](https://foruda.gitee.com/images/1665904355788660071/8ab589ac_8668676.png "屏幕截图")



这个流程感觉和VINS的代码是对应的，VINS原本的代码也是processImage()函数里面，三角化后调用优化函数。
![](https://foruda.gitee.com/images/1665904766730993444/27c8d07e_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1665905448322349029/a4d5b6fb_8668676.png "屏幕截图")


这应该是给ceres添加结构线的残差项
https://gitee.com/maxibooksiyi/slc-vio_ws/blob/master/VINS-Fusion/structural_vio/src/estimator/estimator.cpp
![输入图片说明](https://foruda.gitee.com/images/1665933974185235863/d7ca715e_8668676.png "屏幕截图")

后面紧接着就开始总的优化了。
![输入图片说明](https://foruda.gitee.com/images/1665934033166854576/8ab9126d_8668676.png "屏幕截图")


但似乎并没有看到共线点线的残差项啊。

结构线重投影误差的计算函数的定义在这里，里面似乎还有雅可比的计算。
https://gitee.com/maxibooksiyi/slc-vio_ws/blob/master/VINS-Fusion/structural_vio/src/factor/line_projection_factor.cpp
![输入图片说明](https://foruda.gitee.com/images/1665936075415240858/9fe7b4d7_8668676.png "屏幕截图")

我搜遍了，可以确认没有。没有共线点线的残差项。
![输入图片说明](https://foruda.gitee.com/images/1665936995846455393/a4387624_8668676.png "屏幕截图")



![输入图片说明](https://foruda.gitee.com/images/1667729359646157496/f9a1035c_8668676.png "屏幕截图")