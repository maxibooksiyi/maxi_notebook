
现在听了高翔讲才清楚这个 2D-2D 3D-2D 3D-3D是什么意思！！！！
![输入图片说明](https://images.gitee.com/uploads/images/2021/1116/074008_592ee3cd_8668676.png "屏幕截图.png")
刚刚发现《视觉SLAM十四讲》P165里面已经讲到了这个
![输入图片说明](https://images.gitee.com/uploads/images/2021/1116/091149_9de0819a_8668676.png "屏幕截图.png")

提取的时间需要在几毫秒内比较合适
![输入图片说明](https://images.gitee.com/uploads/images/2021/1116/154428_ce3ef967_8668676.png "屏幕截图.png")

描述子是用来判断这几个点是不是同一个点的。

SIFT会用128个浮点数去存放描述子。
ORB的描述子是二进制的  01010101这样的

![输入图片说明](https://images.gitee.com/uploads/images/2021/1116/205044_6b26daf5_8668676.png "屏幕截图.png")

ORB算法其实非常非常地简单
FAST的优势在于它提角点的速度非常非常地快，所以它叫FAST   缺点是特征点容易扎堆。
![输入图片说明](https://images.gitee.com/uploads/images/2021/1116/205750_fe439fb8_8668676.png "屏幕截图.png")
确实很多还是听高翔讲要清晰一些。
![输入图片说明](https://images.gitee.com/uploads/images/2021/1116/210354_c999da4a_8668676.png "屏幕截图.png")

![输入图片说明](https://images.gitee.com/uploads/images/2021/1116/210503_87762819_8668676.png "屏幕截图.png")

![输入图片说明](https://images.gitee.com/uploads/images/2021/1116/211152_57866dda_8668676.png "屏幕截图.png")
ORB满足旋转不变性，平移不变性，尺度不变性没有。  SIFT特征点旋转不变性，平移不变性，尺度不变性三个都满足，但是算起来非常耗时。所以倾向于用比较简单但是性能没那么好的ORB。

暴力匹配缺点就是计算量大了点，是可以去加速匹配的。
![输入图片说明](https://images.gitee.com/uploads/images/2021/1116/211558_ea21871d_8668676.png "屏幕截图.png")

![输入图片说明](https://images.gitee.com/uploads/images/2021/1116/212744_3c9fcbcd_8668676.png "屏幕截图.png")

2D-2D是三个里面最麻烦的，因为信息越少，你估计的东西就越多。
![输入图片说明](https://images.gitee.com/uploads/images/2021/1116/213922_d1738780_8668676.png "屏幕截图.png")

![输入图片说明](https://images.gitee.com/uploads/images/2021/1116/225407_43cacab8_8668676.png "屏幕截图.png")

![输入图片说明](https://images.gitee.com/uploads/images/2021/1116/225943_059009d7_8668676.png "屏幕截图.png")

![输入图片说明](https://images.gitee.com/uploads/images/2021/1116/230159_c11ee69b_8668676.png "屏幕截图.png")

![输入图片说明](https://images.gitee.com/uploads/images/2021/1116/231825_d2984658_8668676.png "屏幕截图.png")

单目初始化的时候相当于是2D-2D，初始化完，有了尺度信息，后面是3D-2D的，也就是PnP。后面都会依靠初始化的这个尺度信息（所以看来初始化是比较重要的？）
![输入图片说明](https://images.gitee.com/uploads/images/2021/1116/232841_50a5c8ef_8668676.png "屏幕截图.png")

![输入图片说明](https://images.gitee.com/uploads/images/2021/1116/234620_240c3ccd_8668676.png "屏幕截图.png")

![输入图片说明](https://images.gitee.com/uploads/images/2021/1117/130733_aeb2870c_8668676.png "屏幕截图.png")
![输入图片说明](https://images.gitee.com/uploads/images/2021/1117/131057_26c0ca40_8668676.png "屏幕截图.png")
![输入图片说明](https://images.gitee.com/uploads/images/2021/1117/131318_68b285a3_8668676.png "屏幕截图.png")
![输入图片说明](https://images.gitee.com/uploads/images/2021/1117/131408_4e916fdf_8668676.png "屏幕截图.png")

![输入图片说明](https://images.gitee.com/uploads/images/2021/1117/131515_c5e50d70_8668676.png "屏幕截图.png")
ICP叫迭代最近点（我怎么感觉2D上似乎也有迭代最近点？）

RGBD要简单很多，因为匹配点你是知道的。
PPT每页应该有打错，应该是3D-3D，不是3D-2D
![输入图片说明](https://images.gitee.com/uploads/images/2021/1117/131536_597bb326_8668676.png "屏幕截图.png")
![输入图片说明](https://images.gitee.com/uploads/images/2021/1117/132220_b04732cf_8668676.png "屏幕截图.png")
![输入图片说明](https://images.gitee.com/uploads/images/2021/1117/132437_085bfe87_8668676.png "屏幕截图.png")
[图片上传中…(image-FlP9T02SIZ26tmm6DwOw)]
![输入图片说明](https://images.gitee.com/uploads/images/2021/1117/141014_095a531d_8668676.png "屏幕截图.png")