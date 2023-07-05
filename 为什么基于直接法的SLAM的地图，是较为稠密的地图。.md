为什么基于直接法的SLAM的地图，是较为稠密的地图。

块匹配估计深度？
https://www.bilibili.com/read/cv24113718/
![输入图片说明](https://foruda.gitee.com/images/1688565493393675310/8c78f025_8668676.png "屏幕截图")

直接法相对于其它两种方法在速度上有着巨大优势，同时在建立稠密地图上也比另外两种方法更有优势 作者：这个橙子好辣 https://www.bilibili.com/read/cv24113718/ 出处：bilibili
![输入图片说明](https://foruda.gitee.com/images/1688565998670831367/1827ee9d_8668676.png "屏幕截图")

基于直接法的SVO里面还有深度滤波
https://zhuanlan.zhihu.com/p/505521734
![输入图片说明](https://foruda.gitee.com/images/1688568044665455833/9317085e_8668676.png "屏幕截图")

而块匹配和深度滤波，都是立体视觉里的内容（视觉SLAM十四讲里面有讲到）

这可能就是为什么直接法可以产生稠密地图的原因。

回看这，它可能就是立体匹配产生深度，稠密点云，再基于稠密点云+vins位姿就可以直接得到八叉树地图了呀。
![输入图片说明](https://foruda.gitee.com/images/1688568507465167096/45c96fbd_8668676.png "屏幕截图")

SVO的运行速度甚至可以达到400帧每秒
https://www.zhihu.com/question/39904950
![输入图片说明](https://foruda.gitee.com/images/1688571245785881631/6e0feb2d_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1688571236911487382/2d3bd7b8_8668676.png "屏幕截图")