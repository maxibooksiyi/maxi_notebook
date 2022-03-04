我之前应该装过engin  opencv我看别人说3.2以上也可以 3.3.1是可以的。（这篇博客里面有说 https://blog.csdn.net/weixin_42705114/article/details/110875114?spm=1001.2014.3001.5501 )

我发现我自己笔记本的Ubuntu的opencv就是3.2.0的
![输入图片说明](https://images.gitee.com/uploads/images/2022/0304/221834_36ff907d_8668676.png "屏幕截图.png")


根据那篇博客和PL-vins的readme说的
看了下feature_tracker/CMakeLists.txt，里面确实有三条绝对路径需要修改为自己电脑上对应的路径，这个路径不改，直接编译肯定是有错的。
https://gitee.com/maxibooksiyi/PL-VINS/blob/master/feature_tracker/CMakeLists.txt

这里也说了是三个
![输入图片说明](https://images.gitee.com/uploads/images/2022/0304/223454_4e72fd63_8668676.png "屏幕截图.png")


因为我的Ubuntu自带opencv3.2.0，默认找到的opencv就是3.2.0，所以我把那个cmaklist里面opencv的路径注释掉了，没必要专门找。
另外两个改下home及工作空间路径名称就可以了。

我居然一次性编译成了！！！！看来我对cmaklists里面oepncv路径的理解没错。
![输入图片说明](https://images.gitee.com/uploads/images/2022/0304/224452_e9e53c93_8668676.png "屏幕截图.png")


可以运行但是我没有下bag包。
![输入图片说明](https://images.gitee.com/uploads/images/2022/0304/224948_408b4bac_8668676.png "屏幕截图.png")
![输入图片说明](https://images.gitee.com/uploads/images/2022/0304/225016_8ddc369e_8668676.png "屏幕截图.png")