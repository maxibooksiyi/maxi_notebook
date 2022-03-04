我之前应该装过engin  opencv我看别人说3.2以上也可以 3.3.1是可以的。（这篇博客里面有说 https://blog.csdn.net/weixin_42705114/article/details/110875114?spm=1001.2014.3001.5501 )

我发现我自己笔记本的Ubuntu的opencv就是3.2.0的
![输入图片说明](https://images.gitee.com/uploads/images/2022/0304/221834_36ff907d_8668676.png "屏幕截图.png")


根据那篇博客和PL-vins的readme说的
看了下feature_tracker/CMakeLists.txt，里面确实有三条绝对路径需要修改为自己电脑上对应的路径，这个路径不改，直接编译肯定是有错的。
https://gitee.com/maxibooksiyi/PL-VINS/blob/master/feature_tracker/CMakeLists.txt

这里也说了是三个
![输入图片说明](https://images.gitee.com/uploads/images/2022/0304/223454_4e72fd63_8668676.png "屏幕截图.png")