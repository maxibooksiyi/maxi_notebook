TSDF-FUSION
https://github.com/naitri/tsdf-fusion
![输入图片说明](https://foruda.gitee.com/images/1691739492996665880/6862cb47_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1691741586172413411/20d0ae11_8668676.png "屏幕截图")
https://zhuanlan.zhihu.com/p/526811246?utm_id=0
![输入图片说明](https://foruda.gitee.com/images/1691741686364575269/7f702624_8668676.png "屏幕截图")
fusion就是融合的意思
![输入图片说明](https://foruda.gitee.com/images/1691741745255347562/96ee6668_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1691741802457622889/30f50977_8668676.png "屏幕截图")
https://github.com/andyzeng/tsdf-fusion-python
![输入图片说明](https://foruda.gitee.com/images/1691741832331793280/666f1592_8668676.png "屏幕截图")

我看TANDEM稠密建图的步骤就是依靠MVSNET得到深度图，再用TSDF-FUSION融合深度图，感觉是个独立的模块，而且TANDEM就是直接把MVSNET的代码放进来的
https://gitee.com/maxibooksiyi/tandem/tree/master
![输入图片说明](https://foruda.gitee.com/images/1691739534189817625/28dcf042_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1691739817954704289/037b1615_8668676.png "屏幕截图")


所以那些想要稠密建图的SLAM的关键是，有深度图，同时做深度图融合。
RGBDSLAM是已经有深度图了，就直接做深度图融合了！！！！！！！！！TSDF也用用到，所以现在清楚那些fusion系列为什么叫fusion了吧！！！！！
他们就主要干这些事情。
没有深度图的就需要先做立体匹配得到深度图，再做融合！！！！！
可以看出稠密建图基本都离不开深度图。这叫基于深度图的三维重建。

ego可能连深度图都没有融合直接叠加了吧？只是注意更新一下？


所以你要拿vins做稠密重建，一种VINS RGBD，一种还是自己估计出深度图，再做融合。


深度图的融合，就有点类似于ICP了是吧？


徐浩说，SLAM发展到现在，没必要什么稠密重建，位姿估计准确，直接往上贴，关键还是状态估计。（其实我感觉像ego就是基于位姿叠深度图，建出的地图效果也挺OK是吧，只要位姿OK就行了）徐浩的这种说法其实就是省去深度图融合这个步骤对吧。


之前跑的这个DenseSurfelMapping其关键也还是说怎么实时地融合深度图，估计出深度图不在这里面。估计出深度图有另外的深度学习方案。
https://gitee.com/maxibooksiyi/DenseSurfelMapping
![输入图片说明](https://foruda.gitee.com/images/1691742665441732161/e3c1f9b6_8668676.png "屏幕截图")

你看这个CVP-MVSNet的步骤也是先生成深度图，再fusion
https://blog.csdn.net/double_ZZZ/article/details/122617236?spm=1001.2101.3001.6650.9&utm_medium=distribute.pc_relevant.none-task-blog-2%7Edefault%7EBlogCommendFromBaidu%7ERate-9-122617236-blog-128011842.235%5Ev38%5Epc_relevant_sort_base1&depth_1-utm_source=distribute.pc_relevant.none-task-blog-2%7Edefault%7EBlogCommendFromBaidu%7ERate-9-122617236-blog-128011842.235%5Ev38%5Epc_relevant_sort_base1&utm_relevant_index=13
![输入图片说明](https://foruda.gitee.com/images/1691743789151387891/317d46ca_8668676.png "屏幕截图")

从这也可以看出，MVSNet里面也有 depthfusion
![输入图片说明](https://foruda.gitee.com/images/1691743915694657233/dccacc5a_8668676.png "屏幕截图")

MVSNet里面也是有深度图融合的，最后一步，似乎作者是简单写的一个融合？
MVSNet的关键创新点应该是基于深度学习得到深度图吧？深度图的融合应该没有深度学习，应该传统方法就够了？所以tandem只是用MVSNet获取深度图，然后自己拿深度图做融合？
https://gitee.com/maxibooksiyi/MVSNet_pytorch
![输入图片说明](https://foruda.gitee.com/images/1691744001296969925/b23d874a_8668676.png "屏幕截图")


现在算是对这些fusion   MVSNet   DenseSurfelMapping  TANDEM 等有点清晰的认识了

PointMVSNet也是最后一步融合深度图，感觉这些MVSNet的变种都步骤差不多。
https://blog.csdn.net/shenpeizhang/article/details/106248795?spm=1001.2101.3001.6650.14&utm_medium=distribute.pc_relevant.none-task-blog-2%7Edefault%7ECTRLIST%7ERate-14-106248795-blog-128011842.235%5Ev38%5Epc_relevant_sort_base1&depth_1-utm_source=distribute.pc_relevant.none-task-blog-2%7Edefault%7ECTRLIST%7ERate-14-106248795-blog-128011842.235%5Ev38%5Epc_relevant_sort_base1&utm_relevant_index=18
![输入图片说明](https://foruda.gitee.com/images/1691744472120819607/59b42e2d_8668676.png "屏幕截图")


而且之前的fusion系列是需要GPU的对吧