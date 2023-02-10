
https://zhuanlan.zhihu.com/p/534577566

![输入图片说明](https://images.gitee.com/uploads/images/2022/0731/185123_06ab21f9_8668676.png "屏幕截图.png")


![](https://images.gitee.com/uploads/images/2022/0731/185001_c42ba070_8668676.png "屏幕截图.png")


IMU预积分的本质就是把优化时不变的量提取出来，减少计算量
![输入图片说明](https://images.gitee.com/uploads/images/2022/0731/202009_234ec1d9_8668676.png "屏幕截图.png")

https://zhuanlan.zhihu.com/p/496251065
![输入图片说明](https://images.gitee.com/uploads/images/2022/0731/202323_ad896d71_8668676.png "屏幕截图.png")


结合这两篇来看就可以理得比较清晰了，比崔华坤的写得好多了
https://zhuanlan.zhihu.com/p/496251065
https://blog.csdn.net/walking_roll/article/details/119517861


计算误差传递是为了计算IMU残差项对应的信息矩阵也就是协方差。也就相当于权重。


IMU的残差到底指什么跟什么的差？
https://blog.csdn.net/weixin_39578197/article/details/110712642?spm=1001.2101.3001.6650.9&utm_medium=distribute.pc_relevant.none-task-blog-2%7Edefault%7EBlogCommendFromBaidu%7Edefault-9-110712642-blog-119517861.pc_relevant_aa&depth_1-utm_source=distribute.pc_relevant.none-task-blog-2%7Edefault%7EBlogCommendFromBaidu%7Edefault-9-110712642-blog-119517861.pc_relevant_aa&utm_relevant_index=12
![输入图片说明](https://images.gitee.com/uploads/images/2022/0731/222508_1c13d254_8668676.png "屏幕截图.png")



这个课里面说是通过这个等式构建的残差项，就是左边减右边，但是我不明白。
![输入图片说明](https://images.gitee.com/uploads/images/2022/0731/234332_4356ffd1_8668676.png "屏幕截图.png")


还有没有看明白这个IMU残差到底是怎么减出来的。
![输入图片说明](https://images.gitee.com/uploads/images/2022/0804/234333_47d280a4_8668676.png "屏幕截图.png")
https://blog.csdn.net/xiaoma_bk/article/details/124629199
![输入图片说明](https://images.gitee.com/uploads/images/2022/0804/234402_76daa418_8668676.png "屏幕截图.png")

https://zhuanlan.zhihu.com/p/148229464
![输入图片说明](https://images.gitee.com/uploads/images/2022/0804/234604_6efa0267_8668676.png "屏幕截图.png")


![输入图片说明](https://images.gitee.com/uploads/images/2022/0804/235457_4c52f48c_8668676.png "屏幕截图.png")

这里有谈到预积分量和bias的变化量
https://blog.csdn.net/shyjhyp11/article/details/115403769
![输入图片说明](https://images.gitee.com/uploads/images/2022/0804/235702_50d9563a_8668676.png "屏幕截图.png")

IMU的bias似乎也是要去优化的变量
https://zhuanlan.zhihu.com/p/438525032
![输入图片说明](https://images.gitee.com/uploads/images/2022/0805/004254_c6f0d81e_8668676.png "屏幕截图.png")

![输入图片说明](https://images.gitee.com/uploads/images/2022/0805/004520_0108a955_8668676.png "屏幕截图.png")

对比这两块可以找到些苗头，到底谁减谁。
https://zhuanlan.zhihu.com/p/148229464
![输入图片说明](https://images.gitee.com/uploads/images/2022/0805/010717_d3cb92fa_8668676.png "屏幕截图.png")
![输入图片说明](https://images.gitee.com/uploads/images/2022/0805/010741_9a4f2c48_8668676.png "屏幕截图.png")
确实真的就是左边减右边得到上面那个。这么相减感觉有些不对劲啊，不应该是0么？还是说后期会优化那个位姿，导致会变，变了之后就和之前不一样了，就有偏差了。所以就是估计值-测量值，这里偏差就是   这一帧位姿-(上一帧位姿+两帧之间相对量(包含预积分）)
![输入图片说明](https://images.gitee.com/uploads/images/2022/0805/011323_7db74702_8668676.png "屏幕截图.png")

![输入图片说明](https://images.gitee.com/uploads/images/2022/0805/012124_9439c14c_8668676.png "屏幕截图.png")

估计值-测量值=误差嘛，现在预积分量作为测量值，估计值是哪里来的。

https://blog.csdn.net/hltt3838/article/details/109443231
![输入图片说明](https://images.gitee.com/uploads/images/2022/0805/012454_02ab700b_8668676.png "屏幕截图.png")

这里讲清楚了些！！！！！！！！！！！！！！！！！！！！！！
https://blog.csdn.net/weixin_38358435/article/details/82423511
![输入图片说明](https://images.gitee.com/uploads/images/2022/0805/013409_55f296b2_8668676.png "屏幕截图.png")
![输入图片说明](https://images.gitee.com/uploads/images/2022/0805/013358_a017f621_8668676.png "屏幕截图.png")


2022.8.27
这里又更进一步讲清楚了，如果是单纯的IMU预积分，等号两边是成立的，但是加上重投影误差的约束，等号两边就有偏差了。
https://cvlife.net/detail/v_61d31875e4b07ecd8e1fc802/3?from=term_61809f630fbb4_kdvntH&type=25&parent_pro_id=
![输入图片说明](https://foruda.gitee.com/images/1661602624062907823/3791777d_8668676.png "屏幕截图")



20220828
 15:08:57
IMU相当于在视觉之后加入的，应该是IMU的观测值和视觉的估计值有差，他们三个残差是同步进行运算的还是异步进行运算的？

 15:09:25
就像如果再加入GPS或者其他传感器，可能也是这个思路。

 15:13:54
因为只有视觉有重投影一说，其他的传感器是没有的，他们没有多视图几何什么的，其他传感器的位置检测值只能和别的传感器的进行对比做差了，


是啊，对于普通的传感器，只能得到测量值，没法直接从自身得到估计值的，没法自己对自己做差的，
IMU也好 GPS也好，轮速计也好，UWB也好，你都只能得到测量值的，要做差优化，需要有估计值。当然也可以通过卡尔曼滤波估计，也可以通过其他方法估计。PNP估计。
https://blog.csdn.net/sinat_16643223/article/details/119711814?spm=1001.2014.3001.5502
![输入图片说明](https://foruda.gitee.com/images/1661671302225793816/d66ea8aa_8668676.png "屏幕截图")

卡尔曼滤波是不是相当于做差一次后，做一次优化，得到估计值，再和观测值做差，再做一次优化循环往复，而ceres相当于每次做多次优化迭代，ceres不光是多次迭代优化，做差也是可以多个时刻，多个做差，放在一起同时优化，卡尔曼滤波就和上一个时刻的做差对比。

包括融两种SLAM，融合两种SLAM，残差好算，关键是确定优化变量对吧，把优化变量确定了都好说，可能优化变量决定了是松耦合还是紧耦合。


还可以对比看看ORBSLAM里面的方案

ORBSLAM里面算重投影误差怎么算的，雅可比怎么算的，IMU的残差怎么算的，雅可比怎么算的。看看有没有相似点或者共同点。这么串起来看是不是会更有感觉，对VIO有个更为系统的把握。


应该是同时在ceres里面进行优化的，三个残差项最后构成一个大的残差公式送到ceres里面，应该是这样。



这里也说清楚了IMU预积分的残差
根据这里说的，似乎ORBSLAM和vins都是这种操作
![输入图片说明](https://foruda.gitee.com/images/1661680036362857062/a5d6c6ca_8668676.png "屏幕截图")


20220905
![输入图片说明](https://foruda.gitee.com/images/1662349036224026701/d5ca5945_8668676.png "屏幕截图")


![输入图片说明](https://foruda.gitee.com/images/1662349631810621066/ce276b3c_8668676.png "屏幕截图")


20230210
SLC-VIO这块也说了这点，现在我是清楚了在使用IMU的时候，相邻两帧在优化前的位姿初值是IMU预积分给的，再来回看这句话，就清楚一些含义了，再结合之前整理的预积分残差项的理解，现在应该可以理解得更深了，至少指点为什么这么用了。
现在也不由地感叹SLC-VIO的作者已经把vins啃透了。
![输入图片说明](https://foruda.gitee.com/images/1676012202142213055/a557a56f_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1676012377844188856/0616f730_8668676.png "屏幕截图")