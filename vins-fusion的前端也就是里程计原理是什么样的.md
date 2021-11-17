vins-fusion的前端也就是里程计原理是什么样的

之所以关注到这个问题是因为我最近看论文发现，实际很多时候我关心或者研究的是里程计，而不是整个SLAM，假如你要弄线特征，那也是对前端，你要对Vins-fusion做这个线特征的优化，

这里我也有个疑问，是不是无人机定位可以只用里程计也就是前端？前端是不是没有非线性优化图优化这些东西？

![输入图片说明](https://images.gitee.com/uploads/images/2021/1115/204630_9070fdd0_8668676.png "屏幕截图.png")

![输入图片说明](https://images.gitee.com/uploads/images/2021/1115/204638_8901b76a_8668676.png "屏幕截图.png")


实际无人机上跑vins-fusion应该不单单用到了里程计，我感觉后端优化应该是有的，虽然没开回环检测。

所以你要弄无人机定位，单单视觉惯性里程计是不是不够？

看了下《视觉SLAM十四讲》，不管EKF还是图优化都输属于后端，不是前段，前段也就是视觉里程计没有这些东西。所以我觉得你论文单单写视觉里程计是不够的吧？
![输入图片说明](https://images.gitee.com/uploads/images/2021/1115/211748_0a8f58ab_8668676.png "屏幕截图.png")

![输入图片说明](https://images.gitee.com/uploads/images/2021/1115/212939_3cfeb379_8668676.png "屏幕截图.png")

https://mp.weixin.qq.com/s/2IP1ykQZELdBUAfwLiZFVw
![输入图片说明](https://images.gitee.com/uploads/images/2021/1115/212514_65844f3b_8668676.png "屏幕截图.png")


或者他们有的人口中的里程计是前端+后端，没有建图和回环检测，可能是这个意思，单单的前端我认为是不够的。按照 视觉SLAM十四讲 的说法，里程计就是单单地指前端。

前端的PnP求解可能会用到非线性优化，拍自《视觉SLAM十四讲》P180
![输入图片说明](https://images.gitee.com/uploads/images/2021/1115/225231_ede72b1f_8668676.png "屏幕截图.png")


确实滑动窗口优化属于后端
![输入图片说明](https://images.gitee.com/uploads/images/2021/1117/124807_4006c9ed_8668676.png "屏幕截图.png")

这里也可以看出，前端就只有特征提取和匹配，所以前端分为直接法和特征点法，滑动窗口优化是后端。
![输入图片说明](https://images.gitee.com/uploads/images/2021/1117/181148_311b2be9_8668676.png "屏幕截图.png")