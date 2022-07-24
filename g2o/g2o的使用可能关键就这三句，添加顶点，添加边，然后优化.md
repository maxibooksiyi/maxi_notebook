g2o的使用可能关键就这三句，添加顶点，添加边，然后优化，g2o用起来也不麻烦的，应该是可以ceres和g2o都会用，这样你就可以去看《视觉SLAM十四讲》最后高翔自己写的一个简单的SLAM了。这样你应该就可以比较轻松地写出一个后端，这样我们借助opencv 和ceres/g2o，可以很快写出一个简单的slam.
拍自《视觉SLAM十四讲》P261
![输入图片说明](https://images.gitee.com/uploads/images/2022/0724/140836_90dcc61b_8668676.png "屏幕截图.png")

github搜ceres的时候就看到有人把ORBSLAM里的g2o替换为ceres来实现的对吧，应该难度还好？