为什么SLC-VIO的线段检测匹配是在PL-VIO上改的，是不是PL-VIO也是提取出来之后，发出话题

他可能就是仿照PL-VIO来的，PL-VIO后端是用的vins，所以SLC-VIO后面也是用的vins。

我把PL-VIO跑起来了，节点图是这样子的
![输入图片说明](https://foruda.gitee.com/images/1665807166075496929/d56ecb07_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1665807649485470347/5d4ddeca_8668676.png "屏幕截图")


SLC-VIO的line_feature部分就是把PL-VIO的vins_estimator删掉了，现在大体明白这个逻辑了，作者最开始就是想仿照或者基于PL-VIO改。
![输入图片说明](https://foruda.gitee.com/images/1665807271378334827/826954ee_8668676.png "屏幕截图")

PL-VIO的这种设计不正是一种解耦的设计么！！！！！！！！！！！！！真的是太棒了啊。你可以独立地改前端也可以独立地改后端。

PL-VIO的后端确实就订阅这几个话题，这也是为什么SLC-VIO的VINS-FUSION要读两个bag包的原因了
https://gitee.com/maxibooksiyi/PL-VIO/blob/master/vins_estimator/src/estimator_node.cpp
![输入图片说明](https://foruda.gitee.com/images/1665808011676624919/c96808c3_8668676.png "屏幕截图")