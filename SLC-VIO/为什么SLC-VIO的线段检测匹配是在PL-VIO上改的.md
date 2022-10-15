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


vins mono前后端似乎还是这样的形式的，vins fusion没有了对吧
看了下vins mono前端的代码，确实就是这样的
https://gitee.com/maxibooksiyi/VINS-Mono/blob/master/feature_tracker/src/feature_tracker_node.cpp
![输入图片说明](https://foruda.gitee.com/images/1665809584019315267/60fc00bf_8668676.png "屏幕截图")

vins的前端确实就是只做特征点的检测匹配，什么里程计这种都没有放在前端，和普通的SLAM前端概念有点区别，这个之前讲课整理的时候意识到了的！！！！！！！！哪怕PNP 三角化这种都似乎是放到estimator里面了的。
是的，从vins mono和vins fusion的功能包文件夹布局看得出来，原本是两个独立的功能包，到后面融为一体，融为一个功能包了，通信那也就不基于ROS话题了。
https://gitee.com/maxibooksiyi/VINS-Mono
![输入图片说明](https://foruda.gitee.com/images/1665809971410438744/6b12ad60_8668676.png "屏幕截图")
https://gitee.com/maxibooksiyi/VINS-Fusion/tree/master/vins_estimator/src/featureTracker
![输入图片说明](https://foruda.gitee.com/images/1665809953770530643/e84ce98b_8668676.png "屏幕截图")

所以SLC-VIO的前端后端是匹配vins的前端后端的，虽然和普通SLAM的前端后端概念有点小区别。

这样SLC-VIO的大体系统架构图你也可以画出来了。


我看SLC-VIO的前端是有进行灭点检测的，后面estimator进行结构线判断，以及曼哈顿世界判断是要结合灭点来判断的。
https://gitee.com/maxibooksiyi/slc-vio_ws/tree/master/line_feature/line_feature_tracker/src
![输入图片说明](https://foruda.gitee.com/images/1665813230074583628/c0748947_8668676.png "屏幕截图")

这是跑line_feature的时候的终端打印，明显有给出灭点
为什么没有在检测灭点的时候就把结构线挑出来呢，因为弄出结构线的前提是确定好曼哈顿世界！！！！可能是这样，所以不一定所有有灭点的线都是结构线！！！！！！
这是不是存在一个问题，如果曼哈顿世界丢失了呢，这让我想起ORBSLAM有个重定位，或者多个地图....
![输入图片说明](https://foruda.gitee.com/images/1665814396949156515/b4039c83_8668676.png "屏幕截图")


![输入图片说明](https://foruda.gitee.com/images/1665822989086020727/c23b3eed_8668676.png "屏幕截图")

line_feature发的时候已经是按照结构线整理好了的，所以是发三个！！！！！！！！！！！！！！！！！！！！！
https://gitee.com/maxibooksiyi/slc-vio_ws/blob/master/line_feature/line_feature_tracker/src/linefeature_tracker_node.cpp
![输入图片说明](https://foruda.gitee.com/images/1665829243983337473/c8a344b7_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1665829279509410827/1207dd36_8668676.png "屏幕截图")

所以它实际提取出的线就是这三个方向的线，而且跑vins的时候rviz上显示的线也非常明显的就只有三个方向的线！！！！

相当于结构线的筛选在line_feature这里已经完成了。仔细看linefeature_tracker_node.cpp的代码其实逻辑不复杂，主要内容都在void sync_process()函数里面。
https://gitee.com/maxibooksiyi/slc-vio_ws/blob/master/line_feature/line_feature_tracker/src/linefeature_tracker_node.cpp

现在也可以理解为什么Line_feature在VPS的size为2的地方就会挂掉。


line_feature基本可以认为是个非常简单的单一功能包了。

所以在跑line_feature的时候，显示的图片里面的线段是有三种颜色的，对应三个不同方向，说明已经是分类好了的
![](https://foruda.gitee.com/images/1665830769034982920/51877390_8668676.png "屏幕截图")
所以可以通过线的颜色来判断，整个结构线的分类结构如何。
![输入图片说明](https://foruda.gitee.com/images/1665830873878121464/a228a051_8668676.png "屏幕截图")

我感觉可能还是我VINS-FUSION里面某个地方没有处理好，是不是相机内参没有读取进去，TUM和自己的D435i的图像就和线对不上。