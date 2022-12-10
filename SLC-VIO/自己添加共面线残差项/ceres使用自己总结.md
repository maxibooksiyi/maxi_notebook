ceres使用自己总结

先用高翔给的示例代码跑跑
https://gitee.com/maxibooksiyi/slambook2/tree/master/ch6
![输入图片说明](https://foruda.gitee.com/images/1670161698440887944/1851dd03_8668676.png "屏幕截图")
运行就这么运行
![输入图片说明](https://foruda.gitee.com/images/1670162516199597827/26a29e67_8668676.png "屏幕截图")

自己基于这篇博文加了个解析求导的例子
https://blog.csdn.net/weixin_45860565/article/details/126532570
![输入图片说明](https://foruda.gitee.com/images/1670171209709178562/5bd96a44_8668676.png "屏幕截图")

这么可以看出写解析求导的一些关键因素是哪些，关键代码有哪些。


注意costfunction和lossfunction的区别
![输入图片说明](https://foruda.gitee.com/images/1670171818123808598/a77eda8a_8668676.png "屏幕截图")

这个感觉讲得比较清楚
https://blog.csdn.net/qq_32761549/article/details/123850009
![输入图片说明](https://foruda.gitee.com/images/1670172683352107480/9098352b_8668676.png "屏幕截图")

那几个数字现在也看得懂对得上了。
![输入图片说明](https://foruda.gitee.com/images/1670173112598811995/1266b875_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1670173129955286522/876282fd_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1670173147666762723/bdd3d92e_8668676.png "屏幕截图")

关于为什么还会专门有一个pose_local_parameterization.h,现在或许相对好理解了一些
https://blog.csdn.net/qq_32761549/article/details/123850009
![输入图片说明](https://foruda.gitee.com/images/1670173230532491224/e925c4e0_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1670173210632785986/3a7724ad_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1670173589959492254/1ca404f8_8668676.png "屏幕截图")


有个问题来了，计算残差的，那些实际的值怎么传进去，比如滑窗内所有点的特征值，计算残差的时候
所以是循环添加残差块？
所以，比如有50个观测值，就会有50个残差项，并不是之前想的就三种残差项那么简单！！！！所以实际是很多残差项的
https://gitee.com/maxibooksiyi/slambook2/blob/master/ch9/bundle_adjustment_ceres.cpp
![输入图片说明](https://foruda.gitee.com/images/1670175619969997681/69763588_8668676.png "屏幕截图")
https://gitee.com/maxibooksiyi/maxi-ceres-learning/blob/master/ceresCurveFitting.cpp
![输入图片说明](https://foruda.gitee.com/images/1670175688046233582/54f193a3_8668676.png "屏幕截图")

所以这里面平方项很多的，现在也可以更好理解多个平方项相加了吧。
![输入图片说明](https://foruda.gitee.com/images/1670175852768157188/750d5538_8668676.png "屏幕截图")

原始的ceres对应的最小二乘问题也就是这样的。
http://www.ceres-solver.org/nnls_modeling.html
![输入图片说明](https://foruda.gitee.com/images/1670175924846926796/bd0381d0_8668676.png "屏幕截图")

vins里面也是循环添加残差项，这么把滑窗里的也就是feature_manager里的都遍历一遍，应该是这样的。你弄共面的残差的时候也可以这么弄。
![输入图片说明](https://foruda.gitee.com/images/1670176352190993307/a3ae9d83_8668676.png "屏幕截图")

用ceres的核心也就是添加这些残差块。

如果边缘化的残差块也是这么添加的，那说明就是放在一起优化的呗。


evaluate函数的输入参数永远都是这三个
![输入图片说明](https://foruda.gitee.com/images/1670178743075616487/180a8704_8668676.png "屏幕截图")

evaluate输入的具体参数值似乎是这个时候传进去的
![输入图片说明](https://foruda.gitee.com/images/1670179950937811544/175517e0_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1670180192968635603/2246b198_8668676.png "屏幕截图")

具体应该是这么对应的，对于evalutae，肯定优化变量一个都不能少的。至少一个残差块也就是残差项涉及到的优化变量都得传进来对吧。
![输入图片说明](https://foruda.gitee.com/images/1670180087159153130/7671106b_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1670180193700124583/399a688c_8668676.png "屏幕截图")

现在感觉啊一些东西只有自己真正去改，去写，去讲，才能真正弄清楚，现在才发现原来ceres这么多地方没有弄清楚。

用problem.AddResidualBlock添加残差块的时候，才会把具体的每个优化变量的值传进去。


![输入图片说明](https://foruda.gitee.com/images/1670183070563359578/5a5ef595_8668676.png "屏幕截图")

应该是这么对应的，现在清楚了用problem.AddResidualBlock添加残差块的时候，传入参数具体传那些传多少怎么写，顺序怎么写，清楚了对吧。vector转为double类型是不是就指转了这里用的？
这里正好三个对三个
![输入图片说明](https://foruda.gitee.com/images/1670183720621852695/da1ec1c4_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1670183746741380939/5dfdb8ad_8668676.png "屏幕截图")

这里正好五个对五个
![输入图片说明](https://foruda.gitee.com/images/1670183813149060523/ec7068e0_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1670183833634333687/4b1a0782_8668676.png "屏幕截图")


![输入图片说明](https://foruda.gitee.com/images/1670184174480695673/cc24bd11_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1670184219984542744/8beaeb63_8668676.png "屏幕截图")
似乎就是把特征管理器里的那些参数转为double类型。看来我后面在特征管理器里面加了参数，也需要转一下，这个步骤注意了！！！！！！！！！！！！！！！！！！！
![输入图片说明](https://foruda.gitee.com/images/1670184312652921270/5d3db4ae_8668676.png "屏幕截图")

确实problem.AddResidualBlock时传的参数就是vector2doule函数里面转为double类型后的
![输入图片说明](https://foruda.gitee.com/images/1670184648508867920/4bb252f3_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1670184691817988045/4c4ba60f_8668676.png "屏幕截图")

但是我要用到的特征管理器里面的

这种写法叫继承，通用的写法都是继承一个ceres::SizedCostFunction
https://blog.csdn.net/weixin_38216573/article/details/121816838
![输入图片说明](https://foruda.gitee.com/images/1670216702683292786/7233ea51_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1670216684168481875/f190effd_8668676.png "屏幕截图")


通过构造函数输入的应该是需要已知的参数，不是待优化变量，
![输入图片说明](https://foruda.gitee.com/images/1670217944258140021/42378519_8668676.png "屏幕截图")
这也是下面这两处输入参数的区别
![输入图片说明](https://foruda.gitee.com/images/1670218046806670951/737091b3_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1670218011689156874/dd929ac3_8668676.png "屏幕截图")



其实我可以不用再新建cpp或者头文件，就直接在这里面继续新建类就可以了。
![输入图片说明](https://foruda.gitee.com/images/1670220324496879097/46b8bcf3_8668676.png "屏幕截图")

确实这里定义的变量都是构造函数里的，包括那个obs_i就是opt_i !!!
![输入图片说明](https://foruda.gitee.com/images/1670225301055421926/41fc6985_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1670225351835676179/849508e5_8668676.png "屏幕截图")



 22:23:44
本质就一个个残差块嘛，保证所有残差块都加进去就行了，

 22:24:23
一个滑窗，共线的残差，我觉得，加的次数就是共面线的个数呗

 22:24:44
现在关键是如何存储共面线

feature_manager里面是有一个类存储滑窗内所有的东西的，我觉得可以放在这里面。

一个数据结构存储共面的线，有几种共面就分几组，我们初期可以就先选不超过三组共面的我觉得。通过RANSAC。或者自己写个简单的算法排查，找到这些共面线后，算出面的最优估计，那就可以得到残差了！！！！！

![输入图片说明](https://foruda.gitee.com/images/1670252859903687453/ba355f57_8668676.png "屏幕截图")


20221207
在真正进行ceres solver之前把该添加的残差块都添加到位就行，所以你添加共面线残差的时候，代码位置应该只需要在ceres solver之前就可以了。


这里说固定pose，是啥意思。
![输入图片说明](https://foruda.gitee.com/images/1670578719150441817/f1bc4e22_8668676.png "屏幕截图")


协方差是不是在这确定的！！！
![输入图片说明](https://foruda.gitee.com/images/1670585146915690164/aeceb8a0_8668676.png "屏幕截图")
确实那个sqrt_info就是协方差！！！
![](https://foruda.gitee.com/images/1670585263401432762/9558bc97_8668676.png "屏幕截图")






![输入图片说明](https://foruda.gitee.com/images/1670582195968300438/50e4a8af_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1670583973119006462/bfab6129_8668676.png "屏幕截图")


![输入图片说明](https://foruda.gitee.com/images/1670597966338933793/cda4daa8_8668676.png "屏幕截图")
https://stackoverflow.com/questions/56434365/solving-a-nonlinear-system-using-ceres-solver-compilation-problem
![输入图片说明](https://foruda.gitee.com/images/1670597946978157414/0347e076_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1670598832338256844/b8cb2636_8668676.png "屏幕截图")
改为这么写之后这回编译通过了！！！！！！！完全是受这里的启发！！！！https://stackoverflow.com/questions/56434365/solving-a-nonlinear-system-using-ceres-solver-compilation-problem
![](https://foruda.gitee.com/images/1670598949918346480/c8eabc3b_8668676.png "屏幕截图")

然后我运行了下，很快挂掉了。是不是我的协方差还没有加，加上协方差之后也还是很快挂掉了
![输入图片说明](https://foruda.gitee.com/images/1670599515650070419/2c922423_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1670600123328772291/c17df40b_8668676.png "屏幕截图")



用gdb调试跑了下
![输入图片说明](https://foruda.gitee.com/images/1670637344980893536/5fe19803_8668676.png "屏幕截图")


![输入图片说明](https://foruda.gitee.com/images/1670637526108309444/ad5199fd_8668676.png "屏幕截图")


w问题好像出在这个输入变量coplaneLine_pos

应该还没有运行到这句，因为终端还没有打印。
![输入图片说明](https://foruda.gitee.com/images/1670638051725358874/d213894d_8668676.png "屏幕截图")

从终端打印可以看出是这个区间的出了问题。
![输入图片说明](https://foruda.gitee.com/images/1670643974507876878/b70eb460_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1670644200546314589/3f97502d_8668676.png "屏幕截图")

这回确定问题出在哪句了，确实是这句。
![](https://foruda.gitee.com/images/1670644372613294397/d275e1d4_8668676.png "屏幕截图")
应该得这么push_back才行
![输入图片说明](https://foruda.gitee.com/images/1670644986698351223/a193b549_8668676.png "屏幕截图")


https://blog.csdn.net/Jason_Lee155/article/details/124968040
![输入图片说明](https://foruda.gitee.com/images/1670645432697797800/f22082c8_8668676.png "屏幕截图")