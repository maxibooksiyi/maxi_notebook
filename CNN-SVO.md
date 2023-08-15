CNN-SVO

https://github.com/yan99033/CNN-SVO

### 16.《CNN-SVO: Improving the Mapping in Semi-Direct Visual Odometry Using Single-Image Depth Prediction》
[code](https://github.com/yan99033/CNN-SVO)
SVO存在的问题：SVO在初始化新的地图点时将平均深度设置为参考帧的平均深度，具有很大的不确定性。大的深度不确定性会带来以下两个问题：
![](/images/posts/ICRA2019/CNNSVODepth.png)
采用单一图像预测网络去初始化深度的均值和方差，从而提升了SVO的建图效果，主要改进了三维点生成时的深度估计部分。
系统框架（CNN-SVO通过单一图像深度估计作为先验知识去获得均值和方差更小的深度滤波器）：