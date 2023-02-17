结构线重投影残差的雅可比推导，现在发现SLC-VIO的雅可比或者优化变量可能有些不对

(为什么这里优化的是IMU的位置不是相机位姿，研究清楚，看看能否自己改，vins里面优化的是两个坐标系之间的值，相机到IMU，IMU body系到世界系，这么看来确实是IMU的位置啊，只是它这没有优化相机到IMU 的外参。所以SLC-VIO这里这么做合情合理，不优化相机IMU外参那么知道IMU的位置就知道相机的位置了，那我这里可以改动的不多，按理它的优化状态量应该和vins的重投影残差的优化变量差不多...SLC-VIO还优化IMU速度加速度零偏，我觉得错了，它可能把IMU残差项的优化也拉过来了，没有真正理解优化变量的含义！！！！！！而且我们要先列出一个原型公式再求导啊，SLC-VIO没有列出来，所以问题还是不少的，可能得自己亲自推一遍，这个原型公式可能真的比较复杂...但感觉也可以属于自己的创新点了啊！！！！真正自己推的东西是有底气来写的。我再看了东南大学的一篇结构线SLAM的硕士论文，里面结构线重投影残差的优化变量就没有什么IMU速度加速度那些东西！！！！我的理解是对的！！！)

![输入图片说明](https://foruda.gitee.com/images/1676439229207233309/6fa8c566_8668676.png "屏幕截图")


虽然结构线重投影残差不多，但是线的重投影残差应该是不少的，你看看他们的优化变量

看了下PL-VIO，SLC-VIO那弄那么多IMU状态量似乎是模仿PL-VIO来的！！！！！！！！！！！！！！！！也是15维，PL-VIO为什么这么弄呢
看来SLC-VIO的作者没有瞎弄。
![输入图片说明](https://foruda.gitee.com/images/1676452165211268963/df93ece3_8668676.png "屏幕截图")


![输入图片说明](https://foruda.gitee.com/images/1676454169563722533/3c5c9c4a_8668676.png "屏幕截图")


PL-VIO弄点的重投影的时候优化变量也是把IMU的一大串带上了！！！！！应该是为了简洁统一一些？不同残差都对所有优化变量求导，这样也没有问题，不相关的优化变量导数就为0嘛，只是感觉多余。

![输入图片说明](https://foruda.gitee.com/images/1676457232607624536/d599584e_8668676.png "屏幕截图")

PL-VIO点重投影误差雅可比和vins的区别就是，vins是对i j帧的p q求雅可比，PL-VIO是对i j帧pvq等所有的IMU状态量求雅可比，多余了，是的，我的理解没有错。
![输入图片说明](https://foruda.gitee.com/images/1676460833847578791/904e1216_8668676.png "屏幕截图")
别人博客里说PL-VIO的点重投影和vins-mono一样，也可以这么理解。
![输入图片说明](https://foruda.gitee.com/images/1676460926646247142/f35a05f6_8668676.png "屏幕截图")



他们线都是先对l1 l2 l3求导，有点像点的重投影误差里面先对点的x y z求导一样，感觉这也是模仿点的重投影误差来的。





![输入图片说明](https://foruda.gitee.com/images/1676531961048741949/7b6f81b1_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1676523156410612115/90743e0f_8668676.png "屏幕截图")
这里也有
![输入图片说明](https://foruda.gitee.com/images/1676523424556173381/d77f7f3c_8668676.png "屏幕截图")

这里也说清楚了这个关系
![输入图片说明](https://foruda.gitee.com/images/1676526207168664916/2cf3ffcd_8668676.png "屏幕截图")


![输入图片说明](https://foruda.gitee.com/images/1676530921973571041/83f017cc_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1676531799932171579/6294137c_8668676.png "屏幕截图")



![输入图片说明](https://foruda.gitee.com/images/1676532267013315975/601c9c0b_8668676.png "屏幕截图")




多次看到对位姿求导的时候分母是，我感觉这个情况不能无视了。
![输入图片说明](https://foruda.gitee.com/images/1676541559654071184/b660f6ff_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1676541578808207425/369acc9f_8668676.png "屏幕截图")

有一点可以确定在线重投影这里，只优化一帧的相机位姿
![输入图片说明](https://foruda.gitee.com/images/1676543280629752239/bf144c7b_8668676.png "屏幕截图")

具体看PL-VIO论文发现他说公式具体推导放在附录B了，我看了下确实是有的！！！！！！
![输入图片说明](https://foruda.gitee.com/images/1676546258493221656/18649ea0_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1676568140276144139/6fdc89fc_8668676.png "屏幕截图")

而且对于IMU的状态量他也只求导了旋转和位置，所以其实还是位姿，不影响！！！！本质一样的！！！！！就跟它点特征重投影里面用IMU状态量实质一样！！！！
![输入图片说明](https://foruda.gitee.com/images/1676546375109237321/a6ce7910_8668676.png "屏幕截图")

这里也是让我们详细推导看PL-VIO论文
![输入图片说明](https://foruda.gitee.com/images/1676546896589296291/23d6cfd2_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1676546823697782474/a7783b79_8668676.png "屏幕截图")

看，对相机或者IMU帧的位置旋转求导的时候就是基于那个核心转换公式展开后求导的！！！！！那这个似乎和点重投影误差里的就一样！！！！！！！！！！！！！！
![输入图片说明](https://foruda.gitee.com/images/1676572676134890685/854ce1be_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1676572682934529694/e6db1523_8668676.png "屏幕截图")


感觉有必要把PL-VIO这里面的公式内容啃烂，这样再去弄其他的就比较自如。

这是PL-VIO里面对直线的普朗克参数表示法里四个参数求偏导。
![输入图片说明](https://foruda.gitee.com/images/1676554985333785574/b7e8bb2d_8668676.png "屏幕截图")

这是PL-VIO里的
https://blog.csdn.net/qq_37394634/article/details/124282337
![输入图片说明](https://foruda.gitee.com/images/1676556629584437440/824e1fb8_8668676.png "屏幕截图")


![输入图片说明](https://foruda.gitee.com/images/1676568604461909510/fb5fef4d_8668676.png "屏幕截图")


这里有推导
https://gitee.com/maxibooksiyi/CUGB_kaitibaogao/wikis/SLAM%E4%B8%AD%E7%9A%84%E7%BA%BF%E7%89%B9%E5%BE%81/%E6%9C%89%E8%AF%A6%E7%BB%86%E7%90%86%E8%AE%BA%E5%85%AC%E5%BC%8F%E7%9A%84/(%E8%BD%AC%E8%BD%BD)SLAM%E4%B8%AD%E7%BA%BF%E7%89%B9%E5%BE%81%E7%9A%84%E5%8F%82%E6%95%B0%E5%8C%96%E5%92%8C%E6%B1%82%E5%AF%BC
![输入图片说明](https://foruda.gitee.com/images/1676631657691334510/0ee70c33_8668676.png "屏幕截图")

这个也可以看看
https://zhuanlan.zhihu.com/p/60844446

这个红线部分是扰动求导
![输入图片说明](https://foruda.gitee.com/images/1676633331184981757/2dbb2bec_8668676.png "屏幕截图")



吴毅红这里也有详细的结构线的雅可比
![输入图片说明](https://foruda.gitee.com/images/1676646548896241734/e919c552_8668676.png "屏幕截图")