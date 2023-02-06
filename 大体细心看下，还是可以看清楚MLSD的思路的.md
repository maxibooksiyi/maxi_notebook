大体细心看下，还是可以看清楚MLSD的思路的，看清楚之后自己也可以改。
https://blog.csdn.net/weixin_34910922/article/details/124645864?spm=1001.2101.3001.6650.10&utm_medium=distribute.pc_relevant.none-task-blog-2%7Edefault%7EBlogCommendFromBaidu%7ERate-10-124645864-blog-124362068.pc_relevant_3mothn_strategy_recovery&depth_1-utm_source=distribute.pc_relevant.none-task-blog-2%7Edefault%7EBlogCommendFromBaidu%7ERate-10-124645864-blog-124362068.pc_relevant_3mothn_strategy_recovery&utm_relevant_index=17

它首先得训练一个网络，线段通过三点表示，然后还需要定义那个偏差大小怎么计算，就像定义残差一样，来改善这个网络优化。

用的一个轻量级的神经网络
![输入图片说明](https://foruda.gitee.com/images/1675677176988450963/c2a43da2_8668676.png "屏幕截图")

现在明白分为网络结构，线段分割表示，匹配损失，SoL增强，几何信息学习这几步来了吧，弄清楚了之后你自己可以组织语言去描述了。

应该有专门的标注好的数据集进行训练。