CNN-SVO

https://github.com/yan99033/CNN-SVO

### 16.《CNN-SVO: Improving the Mapping in Semi-Direct Visual Odometry Using Single-Image Depth Prediction》
[code](https://github.com/yan99033/CNN-SVO)
SVO存在的问题：SVO在初始化新的地图点时将平均深度设置为参考帧的平均深度，具有很大的不确定性。大的深度不确定性会带来以下两个问题：
![](/images/posts/ICRA2019/CNNSVODepth.png)
采用单一图像预测网络去初始化深度的均值和方差，从而提升了SVO的建图效果，主要改进了三维点生成时的深度估计部分。
系统框架（CNN-SVO通过单一图像深度估计作为先验知识去获得均值和方差更小的深度滤波器）：


### 16.《CNN-SVO: Improving the Mapping in Semi-Direct Visual Odometry Using Single-Image Depth Prediction》

#### OpenSource

[code](https://github.com/yan99033/CNN-SVO)

#### Lab

University of Alberta（阿尔伯塔大学，加拿大），Universiti Putra Malaysia（博特拉大学，马来西亚）

#### Content

SVO存在的问题：SVO在初始化新的地图点时将平均深度设置为参考帧的平均深度，具有很大的不确定性。大的深度不确定性会带来以下两个问题：

1. 极线特征匹配误差增大；
2. 更多的深度测量值才能收敛到真实的深度值。

![](/images/posts/ICRA2019/CNNSVODepth.png)

采用单一图像预测网络去初始化深度的均值和方差，从而提升了SVO的建图效果，主要改进了三维点生成时的深度估计部分。

系统使用了《 Unsupervised Monocular Depth Sstimation with Left-Right Consistency 》（2017CVPR）中提出的神经网络。

系统框架（CNN-SVO通过单一图像深度估计作为先验知识去获得均值和方差更小的深度滤波器）：

![](/images/posts/ICRA2019/CNNSVOSys.png)

核心（改进每个三维特征深度滤波器的参数初值，使用CNN网络提供的值来初始化逆深度均值和方差）：

![](/images/posts/ICRA2019/CNNSVOEquation1.png)

在KITTI数据集上的实验结果：

![](/images/posts/ICRA2019/CNNSVOExp1.png)

在Oxford Robotcar数据集上的实验结果：

![](/images/posts/ICRA2019/CNNSVOExp2.png)

#### 总结

* 优点：论文选择了SVO，这实际上是非常适合结合深度估计神经网络的一个VO系统，因为SVO原版中三维点的初始深度是通过平均深度值直接指定的，便于嵌入单目深度分析算法。之前的点线结合SVO也是这样，选择一个合适的改进算法非常重要。
* 缺陷：需要GPU（实验中使用NVidia GeForce GTX Titan X），运行时间较长：10fps（KITTI数据集），其中深度估计每帧需要37ms