在SLAM中，一般概率模型都是建模成高斯分布，如相机的位姿都是一个高斯分布，轨迹和特征点形成了一个多元高斯分布p(x1,x2,x3,pt1…)，然后图优化或者BA就从一个概率问题变成一个最小二乘问题。因此，从这个多元高斯分布中去掉一个变量的正确做法是把他从这个多元高斯分布中边缘化出去。边缘化就是使用Schur complement（舒尔补）

原文链接：https://blog.csdn.net/neptune4751/article/details/107654541

![输入图片说明](https://images.gitee.com/uploads/images/2022/0710/181019_879c94c8_8668676.png "屏幕截图.png")