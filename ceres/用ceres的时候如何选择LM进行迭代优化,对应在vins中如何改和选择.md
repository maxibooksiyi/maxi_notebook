用ceres的时候如何选择LM进行迭代优化

这里说可以选择线搜索方法或者信赖域搜索方法
拍自《视觉SLAM十四讲》P140
![输入图片说明](https://images.gitee.com/uploads/images/2022/0731/133558_3a1129d3_8668676.png "屏幕截图.png")


用ceres的话，你怎么去更改优化算法呢，似乎就没法改啊，除非你自己手写一个那更难啊。从零手写VIO的代码里面不是有不用ceres的代码么。
或者你去改ceres的代码
https://blog.csdn.net/xiechaoyi123/article/details/106876670/
![输入图片说明](https://images.gitee.com/uploads/images/2022/0731/135532_a49a2bb5_8668676.png "屏幕截图.png")