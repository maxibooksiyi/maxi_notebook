https://gitee.com/maxibooksiyi/LBD_and_LineMatching/tree/master
后来发现这个代码仓库就是和https://blog.csdn.net/chishuideyu/article/details/78132093这个博客对应的，这个博客就是在讲这个代码仓库。
![输入图片说明](https://foruda.gitee.com/images/1672162512122991753/e023a170_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1672162484654411547/ca9c915c_8668676.png "屏幕截图")


![输入图片说明](https://foruda.gitee.com/images/1672162461043390506/1cea4488_8668676.png "屏幕截图")
https://blog.csdn.net/chishuideyu/article/details/78132093
![输入图片说明](https://foruda.gitee.com/images/1672162484654411547/ca9c915c_8668676.png "屏幕截图")


![输入图片说明](https://foruda.gitee.com/images/1672162630482102555/f653dfd3_8668676.png "屏幕截图")


github搜EDline LBD搜到的
https://github.com/jiamen/D-PL-VINS/blob/403a8f4406acdbed32c51c8076110d1a904a83ed/feature_tracker/src/linefeature_tracker.cpp
![输入图片说明](https://foruda.gitee.com/images/1672162752054166505/b0705154_8668676.png "屏幕截图")


![输入图片说明](https://foruda.gitee.com/images/1672227395180817956/1411703f_8668676.png "屏幕截图")
https://gitee.com/maxibooksiyi/LineSegmentsDetection/tree/f2475e76d3aaa7279e35ae082f6a9c33c1ccf309/EDline-LBD
![输入图片说明](https://foruda.gitee.com/images/1672227677025060016/eb6c92db_8668676.png "屏幕截图")



这篇论文细看是EDline+LBD,准确地讲是改进的EDline+LBD
![输入图片说明](https://foruda.gitee.com/images/1672230569815960281/2578f2e4_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1672231044899974125/18bb1af2_8668676.png "屏幕截图")

这篇看论文是EDline+LBD
![输入图片说明](https://foruda.gitee.com/images/1672230685861934117/115fedf5_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1672230928386013486/9f57c6ab_8668676.png "屏幕截图")

你看看别人硕士论文都弄出来了，我也应该弄得出来啊。

我发现这个就是https://gitee.com/maxibooksiyi/LineSegmentsDetection/tree/f2475e76d3aaa7279e35ae082f6a9c33c1ccf309/EDline-LBD里面的这个EDline-LBD
居然七年前就写出来了
https://gitee.com/maxibooksiyi/LBD_Descriptor
https://github.com/mtamburrano/LBD_Descriptor/blob/master/EDLineDetector.cpp
![输入图片说明](https://foruda.gitee.com/images/1672237067929258891/a1a971d7_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1672233689250332262/6acbe795_8668676.png "屏幕截图")
用法可以看这里的代码，不是用的opencv里的LBD
https://gitee.com/maxibooksiyi/LBD_Descriptor/blob/master/TestLineMatchingAlgorithm.cpp

你看这个和keyline不是差不多么，而且这里也看到了Octave这个单词
https://gitee.com/maxibooksiyi/LBD_Descriptor/blob/binary_descriptor/LineStructure.hh
![输入图片说明](https://foruda.gitee.com/images/1672239107327377409/819031f6_8668676.png "屏幕截图")
这是计算LDB函数
https://gitee.com/maxibooksiyi/LBD_Descriptor/blob/binary_descriptor/LineDescriptor.cpp
![](https://foruda.gitee.com/images/1672239225077272200/1f2f7bd9_8668676.png "屏幕截图")
https://gitee.com/maxibooksiyi/LBD_Descriptor/blob/binary_descriptor/TestLineMatchingAlgorithm.cpp
![输入图片说明](https://foruda.gitee.com/images/1672239553677583836/bc29f51a_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1672239679511196069/cf1b7a69_8668676.png "屏幕截图")

自己编译还有这么多未定义的引用，估计是没有调用opencv在cmakelists里面。
![输入图片说明](https://foruda.gitee.com/images/1672241029930120039/ca77a4ba_8668676.png "屏幕截图")
我加了opencv的链接之后现在编译通过了
![输入图片说明](https://foruda.gitee.com/images/1672245540772020617/99401fa8_8668676.png "屏幕截图")
![](https://foruda.gitee.com/images/1672245552798844882/16737bb7_8668676.png "屏幕截图")

然后用的话是这么用
![输入图片说明](https://foruda.gitee.com/images/1672245623008077423/a08b6f76_8668676.png "屏幕截图")
我放了两张图片，运行命令，跑出了结果
![输入图片说明](https://foruda.gitee.com/images/1672246876027949167/29599f42_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1672246926766933413/9c14344f_8668676.png "屏幕截图")

现在发现这个工程也是来自于此应该，所以实际搜到的EDline+LBD的代码基本是来自于这个仓库应该。对，他的readme里面也说了！！！！！
https://gitee.com/maxibooksiyi/LBD_and_LineMatching/tree/master
![输入图片说明](https://foruda.gitee.com/images/1672248808461543133/709726a7_8668676.png "屏幕截图")


就是这个的EDline+LBD可能是自己写的
https://github.com/jiamen/D-PL-VINS/blob/403a8f4406acdbed32c51c8076110d1a904a83ed/feature_tracker/src/linefeature_tracker.cpp



![输入图片说明](https://foruda.gitee.com/images/1672281867530362814/7697d925_8668676.png "屏幕截图")


要么线段检测，描述子计算，线段匹配一次性都给替换了。

应该是有个专门的数据结构存放匹配好的线段的吧。


这里面就是存放匹配相关信息的吧，应该是的
![输入图片说明](https://foruda.gitee.com/images/1672309520761946917/590ae78f_8668676.png "屏幕截图")
看看这还有专门的左右目匹配的逻辑。
![输入图片说明](https://foruda.gitee.com/images/1672309584798005909/8efaeba2_8668676.png "屏幕截图")

又找到一个EDLines+LBD的代码实现，TP-LSD有用到
https://github.com/Siyuada7/TP-LSD/tree/master/lbdmod
![输入图片说明](https://foruda.gitee.com/images/1675398044633214288/a3967d4f_8668676.png "屏幕截图")