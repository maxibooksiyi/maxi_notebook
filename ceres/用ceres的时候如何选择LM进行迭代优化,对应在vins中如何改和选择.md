用ceres的时候如何选择LM进行迭代优化

这里说可以选择线搜索方法或者信赖域搜索方法
拍自《视觉SLAM十四讲》P140
![输入图片说明](https://images.gitee.com/uploads/images/2022/0731/133558_3a1129d3_8668676.png "屏幕截图.png")


用ceres的话，你怎么去更改优化算法呢，似乎就没法改啊，除非你自己手写一个那更难啊。从零手写VIO的代码里面不是有不用ceres的代码么。
或者你去改ceres的代码
https://blog.csdn.net/xiechaoyi123/article/details/106876670/
![输入图片说明](https://images.gitee.com/uploads/images/2022/0731/135532_a49a2bb5_8668676.png "屏幕截图.png")


《视觉SLAM十四讲》P148里面也有说到DogLeg
![输入图片说明](https://images.gitee.com/uploads/images/2022/0731/135806_20c09f2c_8668676.png "屏幕截图.png")
https://blog.csdn.net/qq_35590091/article/details/94628887
![输入图片说明](https://images.gitee.com/uploads/images/2022/0731/135858_bd561a26_8668676.png "屏幕截图.png")

ceres里面有dogleg要么换成这个试试？

看来有必要把ceres玩得很烂。

或者换个核函数，也是可以的对吧。


g2o的话是可以在这里选择
拍自《视觉SLAM十四讲》P145
![输入图片说明](https://images.gitee.com/uploads/images/2022/0731/141910_21606288_8668676.png "屏幕截图.png")


ceres里面option选择的配置可以看这里，应该是可以在这里选择对应的方法
http://ceres-solver.org/nnls_solving.html#solver-options
![输入图片说明](https://images.gitee.com/uploads/images/2022/0731/142218_01ee3f7c_8668676.png "屏幕截图.png")