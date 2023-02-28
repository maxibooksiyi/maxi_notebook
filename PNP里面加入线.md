
EPNPL
https://blog.csdn.net/u013341645/article/details/78668316
![输入图片说明](https://foruda.gitee.com/images/1677209464410241090/53614bb3_8668676.png "屏幕截图")


![输入图片说明](https://foruda.gitee.com/images/1677209976919134053/bc7ee926_8668676.png "屏幕截图")


PL-SLAM里面的EPNPL就是指这篇论文
https://www.eccv2016.org/files/posters/P-3B-24.pdf
![输入图片说明](https://foruda.gitee.com/images/1677228837740265460/65b9e627_8668676.png "屏幕截图")
file:///D:/software/%E5%AE%89%E8%A3%85%E5%8C%85/1824-Accurate-and-Linear-Time-Pose-Estimation-from-Points-and-Lines-.pdf
![输入图片说明](https://foruda.gitee.com/images/1677228878383779533/c936161b_8668676.png "屏幕截图")

有对应pnpl的实现代码
![输入图片说明](https://foruda.gitee.com/images/1677230419609203371/6b797c55_8668676.png "屏幕截图")

EPNPL似乎还是最小化线的重投影误差。
![输入图片说明](https://foruda.gitee.com/images/1677230994821486758/c999f3c8_8668676.png "屏幕截图")

一种是初始化用，一种是单目IMU的时候，每新来一帧可以用，SLC-VIO，它是双目IMU的，所以可以不用它。它也没有介绍这方面。地大那篇点线SLAM是单目IMU的，所以得说一下。



PlanarSLAM里面也用了EPNPL似乎
![输入图片说明](https://foruda.gitee.com/images/1677403279700459658/afff4173_8668676.png "屏幕截图")

PNP+RANSAC是有这种操作的，opencv自带的就是的！！！！
![输入图片说明](https://foruda.gitee.com/images/1677403484552128160/e1d00273_8668676.png "屏幕截图")

这是vins和SLC-VIO的代码
![输入图片说明](https://foruda.gitee.com/images/1677411384241428051/741ae016_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1677411408122616907/9fcd0caa_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1677411428615584175/2a596001_8668676.png "屏幕截图")


vins里面有solvepnpransanc这个函数，有没有用就不清楚了，似乎主要用的还是solvepnp
![输入图片说明](https://foruda.gitee.com/images/1677411710420743140/cde85c8e_8668676.png "屏幕截图")


我在Github搜epnpl，发现一个cvxpnpl
![输入图片说明](https://foruda.gitee.com/images/1677416396952046825/7aefe58b_8668676.png "屏幕截图")
https://github.com/SergioRAgostinho/cvxpnpl
![输入图片说明](https://foruda.gitee.com/images/1677416375963934609/9f737ef6_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1677416414650501440/396d16e0_8668676.png "屏幕截图")
https://arxiv.org/abs/1907.10545
![输入图片说明](https://foruda.gitee.com/images/1677416515512665960/a7f0ab48_8668676.png "屏幕截图")


似乎vins还是用了ransac+pnp的

确实这里说要么是核函数，要么是Pnp
https://zhuanlan.zhihu.com/p/79386524
![输入图片说明](https://foruda.gitee.com/images/1677556637279283828/22d8d2d7_8668676.png "屏幕截图")


这里确实说清楚了基于RANSAC的PNP，现在也明白为什么要用RANSAC了，用RANSAC我感觉这个场景和灭点检测的场景一样，都是很多个点，但是只用先选几个点，那么这几个点会有随机性，这个时候就需要RANSAC了。很多个点选几个点这种涉及到采样，不知道怎么采用，就用RANSAC，随机采样一致性。大概是这个意思。
![输入图片说明](https://foruda.gitee.com/images/1677557036876611338/5c4f5b66_8668676.png "屏幕截图")
多视图几何里面也是那样
![输入图片说明](https://foruda.gitee.com/images/1677557201476999354/91b7cc1a_8668676.png "屏幕截图")

真正自己用了几次ransac之后，可能就对RANSAC有点感觉了。



![输入图片说明](https://foruda.gitee.com/images/1677558068989128409/f8a5036b_8668676.png "屏幕截图")