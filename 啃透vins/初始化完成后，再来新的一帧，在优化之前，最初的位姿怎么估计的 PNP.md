初始化完成后，再来新的一帧，在优化之前，最初的位姿怎么估计的  PNP？
https://blog.csdn.net/jdy_lyy/article/details/119258236
![输入图片说明](https://foruda.gitee.com/images/1663257098811491389/b5e2ffa0_8668676.png "屏幕截图")

看来确实还是如高翔所说，通过PNP ICP来提供优化初值
![输入图片说明](https://foruda.gitee.com/images/1663257188667010355/1bb9f338_8668676.png "屏幕截图")

从这也可以看出，要么是PNP，要么是滑窗优化后的值
下面是崔华坤的深蓝学院的vins-mono源码讲解的课程PPT，回环检测和初始化那节的。
![输入图片说明](https://foruda.gitee.com/images/1663257241757086580/286c3312_8668676.png "屏幕截图")

这里也说了pnp作为初值传入到滑窗去优化
![输入图片说明](https://foruda.gitee.com/images/1663261307706571344/919d12b7_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1663261350575421614/bf4af38d_8668676.png "屏幕截图")

从这似乎也可以看出是PNP
![输入图片说明](https://foruda.gitee.com/images/1663261210313823160/a11082b3_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1663261218334043703/db4e6d80_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1663261227528151616/dd135d62_8668676.png "屏幕截图")

20220918
![输入图片说明](https://foruda.gitee.com/images/1663440986626663369/1230df78_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1663441060629067648/c699c141_8668676.png "屏幕截图")

关键还是把Estimator::processImage这个函数弄清楚。
https://gitee.com/maxibooksiyi/VINS-Mono-Learning/blob/master/vins_estimator/src/estimator.cpp


https://mp.weixin.qq.com/s/hoPDnZhT7ltkKib6mqSTcA
![输入图片说明](https://foruda.gitee.com/images/1663446618072187638/88ec5bd0_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1663446725141841694/b8223e14_8668676.png "屏幕截图")

不是初始化的时候，是会先pnp一下的！！！！！！
![输入图片说明](https://foruda.gitee.com/images/1663446958693926875/dfd4e948_8668676.png "屏幕截图")
确认了代码，这里的Pnp和三角化不包含在初始化里面！！！！！！！！！！！！！！！！！！！如果不用IMU的话就先PNP，如果用了IMU，似乎就不PNP了，直接三角化了。可能是直接用IMU预积分的值了？
![输入图片说明](https://foruda.gitee.com/images/1663447046240627635/714e3dd3_8668676.png "屏幕截图")

vins-mono因为必然要用IMU，所以，那就跳过PNP直接三角化了，三角化的函数是放在solveOdometry函数里面的
https://gitee.com/maxibooksiyi/VINS-Mono-noted/blob/master/vins_estimator/src/estimator.cpp
![输入图片说明](https://foruda.gitee.com/images/1663447268116547068/89b17130_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1663447213653871970/7ad5aae2_8668676.png "屏幕截图")

这样真正从代码层面完全弄清楚了！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！初始化完成后，新来的一帧的初始位置值怎么得到的，你给到后端优化肯定得有个初始值，如果用了IMU，那似乎是直接用IMU预积分的值，如果没有用IMU，那就是PNP得到的值，总之可能都是一个不那么准确精确的值，需要优化。

这里也说到是当前帧位姿+IMU预积分
https://mp.weixin.qq.com/s/hoPDnZhT7ltkKib6mqSTcA
![输入图片说明](https://foruda.gitee.com/images/1663478637020547390/64b3b36e_8668676.png "屏幕截图")

崔华坤也在这里说IMU积分出来给视觉提供初始值
https://www.bilibili.com/video/av44472237/?vd_source=7485d91e473ff9c14cdf7554a8a9b6d1
![输入图片说明](https://foruda.gitee.com/images/1663502836915203925/057a53f9_8668676.png "屏幕截图")

所以初始化后，新来一帧图像的位姿计算的逻辑，有IMU的时候就用IMU预积分，没有IMU的时候就通过PNP，这或许就是为什么跑单纯基于双目的vins-fusion的时候转弯多转几下可能就转不回去的原因，偏航累计误差越来越大。



2023.1.13
这里也说初值由IMU提供
![输入图片说明](https://foruda.gitee.com/images/1673624549370440989/7e33ea45_8668676.png "屏幕截图")

2023.2.8
SLC-VIO这里也说IMU预积分得到相机位姿初值
![输入图片说明](https://foruda.gitee.com/images/1675840457107649128/54bfc0d6_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1676278201881009633/bed0ab8b_8668676.png "屏幕截图")