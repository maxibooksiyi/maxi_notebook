山东大学一个本科生是写的YOLO+vins实现的动态环境下的SLAM

通过极线约束来判断是否满足动态特征点。


特征点到极线的距离

旋转矩阵平移矩阵。


综合通过 YOLO+极线约束 来进行动态特征点判断

参考过哈工大的Dynamic vins
但是哈工大的Dynamic vins是基于RGBD vins的，他们这个是基于双目灰度vins的。

在TUM数据集跑过，精度和原始vins有一点点提升。

主要是就是做了前端的改进。




一个本科生就做出来了，感受一下



![输入图片说明](https://foruda.gitee.com/images/1686627577201567458/fef1c7c7_8668676.png "屏幕截图")


![输入图片说明](https://foruda.gitee.com/images/1686628194746339462/c17a6e92_8668676.png "屏幕截图")
https://mp.weixin.qq.com/s?__biz=MzU1NjEwMTY0Mw==&mid=2247520622&idx=2&sn=adcadb1e1b02ddc0303eee643fe17c0e&chksm=fbc8e80accbf611ca65904552075d164d9a2a9b0a604803ae1bf7b27ffa986eff851f27d7553&scene=27
![输入图片说明](https://foruda.gitee.com/images/1686628256658503260/30876892_8668676.png "屏幕截图")

不过我看南航已经有人做了而且申请了专利
https://d.wanfangdata.com.cn/patent/CN202310013414.7
![输入图片说明](https://foruda.gitee.com/images/1686628337496975758/39951f4d_8668676.png "屏幕截图")
https://d.wanfangdata.com.cn/patent/CN202310013414.7
![输入图片说明](https://foruda.gitee.com/images/1686628363961551136/f641dfb7_8668676.png "屏幕截图")


好像之前就看到有本科生把YOLO融合进了vins，想作为毕设练手。



问了下她用的YOLOv5

https://blog.csdn.net/ns2942826077/article/details/103961937
![输入图片说明](https://foruda.gitee.com/images/1687663836071349977/24b46140_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1687792618154010468/063cddce_8668676.png "屏幕截图")




清楚了对极几何，对极约束之后，再看之前的基于极线约束判断是否为动态特征点原理也就清楚了。
![输入图片说明](https://foruda.gitee.com/images/1690159376045492165/d0e660b7_8668676.png "屏幕截图")