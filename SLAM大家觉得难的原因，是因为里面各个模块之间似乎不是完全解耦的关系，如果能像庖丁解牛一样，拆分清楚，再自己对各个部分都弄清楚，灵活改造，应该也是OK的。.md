SLAM大家觉得难的原因，是因为里面各个模块之间似乎不是完全解耦的关系，如果能像庖丁解牛一样，拆分清楚，再自己对各个部分都弄清楚，灵活改造，应该也是OK的。
甚至可以弄成ROS节点一样的解耦关系，就更好了。

那SLAM里面是如何实现各个模块之间的通信或者说信息传递的呢。

通过一个核心数据结构。大家都去里面存取。

我觉得可以自己先写一个简单的SLAM出来，就像自己当初写个一个T265定点一样，这样才能对一些本质的东西理解清楚，比你在那一个劲啃普罗米修斯好一些可能。

太多的大牛喜欢把简单的事情弄复杂。

尽量自己从底层亲自实现一遍，这样才能灵活自如。灵活自如搭积木。自己灵活更改。

不管是读取bag包还是订阅ROS话题，本质都是转为cv::Mat类型，然后进行处理，清楚这一点，你就可以把别人不是基于ROS的SLAM改为基于ROS的。

想真正弄清楚一个东西，就真正自己去做去写出来，不然感念是虚的
你自己加过后端残差优化对吧。

前端呢，有没有自己弄过简单的pnp，对吧。

自己重写个重投影误差公式。

你想学会什么，就去改进什么。

而且这么解耦之后，SLAM哪里出问题也好一步步排查。一步步梳理，一个环节一个环节调通了先。

用别人的SLAM一旦出问题就傻了，就像别人飞自主无人机，炸机了，不知道怎么排查，清楚原理就能一步步排查分析问题所在。

这个跟我想到一块去了！！！！
https://gitee.com/Immortalqx/pi-slam
![输入图片说明](https://foruda.gitee.com/images/1688287186891928833/f43fa2b1_8668676.png "屏幕截图")

https://gitee.com/Immortalqx/pi-slam/tree/master/GSLAM
![输入图片说明](https://foruda.gitee.com/images/1688287471020581311/ab89dd47_8668676.png "屏幕截图")

https://github.com/zdzhaoyong/GSLAM
GSLAM的文档在这里
https://gitee.com/Immortalqx/pi-slam/tree/master/GSLAM
![输入图片说明](https://foruda.gitee.com/images/1688289863979892169/e1604e2a_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1688289839856781717/46bb995f_8668676.png "屏幕截图")


就像裴丹把运维庖丁解牛，分成各个细小问题再单独解决。

https://www.cnblogs.com/luyb/p/9124950.html
![输入图片说明](https://foruda.gitee.com/images/1688444524407003641/c5b30d5e_8668676.png "屏幕截图")

https://blog.csdn.net/Yong_Qi2015/article/details/126900141
![输入图片说明](https://foruda.gitee.com/images/1688452938246394647/1ff4f0d6_8668676.png "屏幕截图")