改进前端线特征提取算法(提出基于改进的 EDLines 的点线特征视觉惯性里程计),后端用了滑动窗口大小可变的滑动窗口
![输入图片说明](https://images.gitee.com/uploads/images/2022/0724/063730_2fab2241_8668676.png "屏幕截图.png")

改进前端线特征提取算法
![输入图片说明](https://images.gitee.com/uploads/images/2022/0724/063956_8d1344de_8668676.png "屏幕截图.png")

改进前端线特征提取算法
![输入图片说明](https://images.gitee.com/uploads/images/2022/0724/064106_e22bd9b5_8668676.png "屏幕截图.png")
![输入图片说明](https://images.gitee.com/uploads/images/2022/0724/064342_7073f061_8668676.png "屏幕截图.png")

用不同的线特征提取算法EDLine，给出的不同的IMU预积分方法。
![输入图片说明](https://images.gitee.com/uploads/images/2022/0724/064601_8728dd40_8668676.png "屏幕截图.png")

这个前端改进了LSD，后端改变了优化算法。这个思路和我之前想的很匹配啊。
![输入图片说明](https://images.gitee.com/uploads/images/2022/0724/065600_b62b109e_8668676.png "屏幕截图.png")
![输入图片说明](https://images.gitee.com/uploads/images/2022/0724/065650_5b973642_8668676.png "屏幕截图.png")
![输入图片说明](https://images.gitee.com/uploads/images/2022/0724/065747_b8538989_8668676.png "屏幕截图.png")

对LSD进行改进
![输入图片说明](https://images.gitee.com/uploads/images/2022/0724/065859_9122dbbe_8668676.png "屏幕截图.png")


这篇说线检测的时候说到LSD和EDlines，是否主要就是这两种线检测算法。
![输入图片说明](https://images.gitee.com/uploads/images/2022/0724/070207_57625dab_8668676.png "屏幕截图.png")
![输入图片说明](https://images.gitee.com/uploads/images/2022/0724/071843_948b3822_8668676.png "屏幕截图.png")


总体感觉能有两个创新点算是不错了，前端一个后端一个。


这个在ORBSLAM上加的线特征
![输入图片说明](https://images.gitee.com/uploads/images/2022/0724/070547_7870f832_8668676.png "屏幕截图.png")




20220731
零散搜集
![输入图片说明](https://images.gitee.com/uploads/images/2022/0731/172447_d734bbbd_8668676.png "屏幕截图.png")


这个通过引入线特征改进回环检测
![输入图片说明](https://images.gitee.com/uploads/images/2022/0731/172617_dd705521_8668676.png "屏幕截图.png")

这有点线+语义的，你也可以点线+其他啊，搭积木，点线+动态...
![输入图片说明](https://images.gitee.com/uploads/images/2022/0731/173254_df6f6725_8668676.png "屏幕截图.png")