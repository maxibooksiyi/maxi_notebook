SLAM本质就是构建各种残差项，然后优化优化减小残差。

前端也是为了给后端建立残差项服务的


关键是把这个把握好，构建好什么样的残差项。


所以我感觉一个SLAM的关键是 把各种残差项列出来。包括回环的。

在vins-fusion代码里面搜ceres::problem，应该就可以看出它真正构建了几次残差，进行了几次优化
![输入图片说明](https://foruda.gitee.com/images/1662210888234201170/6db74877_8668676.png "屏幕截图")


可以看到初始化有一个，相机标定有一个，融GPS的时候有一个，回环里面一个，后端一个，那正好就解释清楚了！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！好理解了！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！vins fusion一下子就理解打通了！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！


一般也写个optmize的函数
![输入图片说明](https://foruda.gitee.com/images/1662211445245168805/7be33e03_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1662218928840645964/6f9607d6_8668676.png "屏幕截图")

中间这有两个其实是对应两种情况，一种四自由度，一种六自由度。
![输入图片说明](https://foruda.gitee.com/images/1662211957693868901/f68a62c3_8668676.png "屏幕截图")



回环它是优化位姿，它优化位姿也应该是订阅后端给出的位姿，优化后的位姿是以新的话题显示的，也就是两个位姿话题并存的，并没有说再去动后端的优化部分，所以后端，回环，融GPS这三个的优化可以认为是解耦的。这样下来整个程序结构就清晰多了。怪不得global fusion和loop fusion是独立开的功能包，可以选择是否运行。

loop fusion的节点和global fusion的节点一样，都订阅了/vins_estimator/odometry话题，
https://gitee.com/maxibooksiyi/VINS-Fusion/blob/master/loop_fusion/src/pose_graph_node.cpp
![输入图片说明](https://foruda.gitee.com/images/1662212363860674246/8a1d3e63_8668676.png "屏幕截图")
https://gitee.com/maxibooksiyi/VINS-Fusion/blob/master/global_fusion/src/globalOptNode.cpp
![输入图片说明](https://foruda.gitee.com/images/1662212737609936810/05bd75fe_8668676.png "屏幕截图")


那么自己写基于线面特征的回环的时候也会写了对吧！！！！！没有那么复杂，自己单独写个优化即可！！！！！！


明白了这些确实是可以自己写VIO了。主要自己把初始化，前端，后端写出来基本就OK了。


加载旧有地图应该也是在回环里面，原有后端的位姿应该还在，根据旧有地图的定位应该是有个新的位姿话题的。


所以不开回环是可以节省CPU，少点优化计算。

loop fusion的节点和global fusion的节点都会另外再单独发odom话题，不改变原有的/vins_estimator/odometry话题
https://gitee.com/maxibooksiyi/VINS-Fusion/blob/master/global_fusion/src/globalOptNode.cpp
![输入图片说明](https://foruda.gitee.com/images/1662213972590128303/b056148f_8668676.png "屏幕截图")
https://gitee.com/maxibooksiyi/VINS-Fusion/blob/master/loop_fusion/src/pose_graph_node.cpp
![输入图片说明](https://foruda.gitee.com/images/1662214020599189937/9952f1ae_8668676.png "屏幕截图")



loop fusion的节点和global fusion的节点里面的优化都是用的ceres的自动求导，没有用解析求导，意味着不用自己写雅可比了！！！！！！！！！！！！！！！
自动求导对我们编程比较友好，只是实时性会差点。但是loop fusion的节点和global fusion的节点差不多，不需要特别强的实时性。自动求导的话只用定义残差的计算方式就可以了。
https://cvlife.net/detail/v_6210994ae4b04d7e2fcd795b/3?from=term_61809f630fbb4_kdvntH&type=25&parent_pro_id=
![输入图片说明](https://foruda.gitee.com/images/1662216128273492178/9209bea2_8668676.png "屏幕截图")

global fusion里面两个的相对平移做差，就是残差了
![输入图片说明](https://foruda.gitee.com/images/1662217805349455767/66fffe0e_8668676.png "屏幕截图")


所以后面再看一个SLAM代码的时候，可以先搜它的优化函数。

ORBSLAM里面搜g2o对应的 .optimize
似乎ORBSLAM3把所有的优化代码都放在了Optimizer.cc里面
有这么多可能对应各种不同的情况。
![输入图片说明](https://foruda.gitee.com/images/1662260266983522761/e933cfa7_8668676.png "屏幕截图")


我自己也可以写个独立的global fusion节点啊，还有我把vins fusion里面的global fusion节点订阅的odom话题改为T265的，不直接就是T265和GPS的基于优化的融合了么！！！！！这也可以作为论文改进的一个方向。



现在再给你一个SLAM，你去看代码就有思路了，知道先去看什么，就像其他的代码先去找main函数。


再去看cartographer的代码，就找ceres
https://blog.csdn.net/YGG12022/article/details/124057077
![输入图片说明](https://foruda.gitee.com/images/1662292226654419735/4342c9a6_8668676.png "屏幕截图")