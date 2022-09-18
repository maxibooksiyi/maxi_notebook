现在有些理解vins里的边缘化了，注意我画黑线的部分是关键

也就是不再优化那个位姿点或者路标点，但是别人的位姿点和这些位姿点比如构成的重投影误差这种约束还保留

所以残差项里面还有个先验残差项。是不是比如这种情况下额重投影误差约束选优化变量的时候其中一边的位姿点不作为优化变量进行优化。

之所以要考虑到这种情况也是因为如果你滑动窗口，确实在滑动窗口两边，就必然会出现这种是不再优化那个位姿点或者路标点，但是别人的位姿点和这些位姿点比如构成的重投影误差这种约束还保留的情况！！！！！这种情况可能就要单独考虑，于是单独弄出个所谓的先验项作为一个残差块？其实就是里面进行优化的时候选择优化变量不同，我暂且这么理解。

理解了之后就不用再死记硬背有这三种残差块，但是不明白为什么会有先验项这个残差块，似乎是从天上掉下里的，其实不是的，其实就是最普通最基础的逻辑。理解了之后，你自己再去改，也能很好地改了。

![输入图片说明](https://foruda.gitee.com/images/1662482487259920491/5399f94f_8668676.png "屏幕截图")


应该是用到了滑动窗口的都应该有这种先验残差项吧，有滑动窗口肯定就有边缘化，有边缘化就有先验残差项。
![输入图片说明](https://foruda.gitee.com/images/1662514597317484820/2301acd8_8668676.png "屏幕截图")

这两个图可以对比着理解，那些量不在了但是约束还在。
感觉滑动窗口已经是一个普遍的做法了。
https://guyuehome.com/35216
![输入图片说明](https://foruda.gitee.com/images/1662515177120820367/e3e85ddd_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1662515195276834668/ff4032f3_8668676.png "屏幕截图")


2022.9.10

边缘化的优化变量就是滑窗内第一帧和最后一帧相关的。


https://blog.csdn.net/hltt3838/article/details/119800560
![输入图片说明](https://foruda.gitee.com/images/1662779182645281180/a2968a29_8668676.png "屏幕截图")


先验残差项到底是谁减谁，优化变量我可以确定。
残差项应该是还是之前的残差项，包含视觉和IMU，就是优化变量少了，可以不可以这么理解呢，
![输入图片说明](https://foruda.gitee.com/images/1662779325427534787/2aeb6c5d_8668676.png "屏幕截图")

https://blog.csdn.net/hltt3838/article/details/109649675?spm=1001.2101.3001.6650.1&utm_medium=distribute.pc_relevant.none-task-blog-2%7Edefault%7ECTRLIST%7ERate-1-109649675-blog-119800560.pc_relevant_multi_platform_featuressortv2dupreplace&depth_1-utm_source=distribute.pc_relevant.none-task-blog-2%7Edefault%7ECTRLIST%7ERate-1-109649675-blog-119800560.pc_relevant_multi_platform_featuressortv2dupreplace&utm_relevant_index=2
![输入图片说明](https://foruda.gitee.com/images/1662779910164432525/55c097b9_8668676.png "屏幕截图")

https://blog.csdn.net/HozenChe/article/details/125291285
![输入图片说明](https://foruda.gitee.com/images/1662783761073919306/d631dc21_8668676.png "屏幕截图")


http://t.zoukankan.com/penuel-p-14518371.html
![输入图片说明](https://foruda.gitee.com/images/1662790848563284190/b46e7af3_8668676.png "屏幕截图")


下面三个连着合起来看，就清楚不少，都是说一个意思，加上视觉SLAM十四讲 P249讲舒尔补的部分也是的，舒尔补消元。
https://zhuanlan.zhihu.com/p/58770250
![输入图片说明](https://foruda.gitee.com/images/1662788631786241579/6ee445d3_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1662789113886488884/5b8433ac_8668676.png "屏幕截图")
https://www.likecs.com/show-204523665.html
![输入图片说明](https://foruda.gitee.com/images/1662790567325258422/204f5096_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1662482487259920491/5399f94f_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1662792162536016318/a63e2073_8668676.png "屏幕截图")
https://cloud.tencent.com/developer/article/1822512
![输入图片说明](https://foruda.gitee.com/images/1662792274269170041/2f4f869e_8668676.png "屏幕截图")


舒尔补消元是不是可以这么理解，就是只计算更新了我们想计算更新的量，不想计算的量就不算了。但是没有删掉。
https://blog.csdn.net/neptune4751/article/details/107654541
![输入图片说明](https://foruda.gitee.com/images/1662792889875377648/e3571b81_8668676.png "屏幕截图")


现在看了这么多，大体清楚舒尔补的意思了，视觉SLAM十四讲上说的舒尔补也是这个意思。作用都是一样的。


舒尔补好像是可以把一个矩阵变为对角矩阵是吧，也就是一个方程里面多个变量变为单个变量了？然后可以更快地解方程，消元的意思不是凭空消失，就像高斯消元法，只是用来解方程的。
比如一个二元一次方程组
a+b=1
2a+b=2
通过消元变为
a =1
a+b=2
这样第一个式子和b无关了。b算不算都没有影响，但是b的约束起到了，在消元过程中肯定是借助于b的约束消出a=1的对吧。
![输入图片说明](https://foruda.gitee.com/images/1662794216029529025/a247c5fc_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1662794245324625352/ffbed011_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1662797205440153389/fd6ea3d1_8668676.png "屏幕截图")

https://wenku.baidu.com/view/a86e963117791711cc7931b765ce0508763275f2.html
![输入图片说明](https://foruda.gitee.com/images/1662797181309055404/2832c73d_8668676.png "屏幕截图")


确实是变为了上三角或者下三角！！！！！！！！这可能才是关键，舒尔补是这种把一个矩阵变为上三角或者下三角的方法，应该是的，乘以一个舒尔补就可以变了！！！！！
注意这是矩阵乘
![输入图片说明](https://foruda.gitee.com/images/1662797651063510619/6ade87ea_8668676.png "屏幕截图")

这里也说了，舒尔补就是很简单的消元
![输入图片说明](https://foruda.gitee.com/images/1662863817689053699/7a13dc84_8668676.png "屏幕截图")

舒尔补消元的作用就是减小计算量，不需要知道的量就不用去算了。
https://blog.csdn.net/heyijia0327/article/details/52822104
![输入图片说明](https://foruda.gitee.com/images/1662864087144633357/cb278a65_8668676.png "屏幕截图")

现在这个细看也能看懂了
![输入图片说明](https://foruda.gitee.com/images/1662798939267551845/f661bab4_8668676.png "屏幕截图")

感觉从数学层面看没那么复杂，舒尔补里面叫我加上线的优化变量我想我也可以加。

现在应该也明白 构造先验项舒尔补AX=b的结构
https://blog.csdn.net/hltt3838/article/details/109649675?spm=1001.2101.3001.6650.1&utm_medium=distribute.pc_relevant.none-task-blog-2%7Edefault%7ECTRLIST%7ERate-1-109649675-blog-119800560.pc_relevant_multi_platform_featuressortv2dupreplace&depth_1-utm_source=distribute.pc_relevant.none-task-blog-2%7Edefault%7ECTRLIST%7ERate-1-109649675-blog-119800560.pc_relevant_multi_platform_featuressortv2dupreplace&utm_relevant_index=2
![输入图片说明](https://foruda.gitee.com/images/1662812411243624215/3e351623_8668676.png "屏幕截图")

在A和b中可以恢复出雅可比和残差，这个怎么理解
https://blog.csdn.net/hltt3838/article/details/109649675?spm=1001.2101.3001.6650.1&utm_medium=distribute.pc_relevant.none-task-blog-2%7Edefault%7ECTRLIST%7ERate-1-109649675-blog-119800560.pc_relevant_multi_platform_featuressortv2dupreplace&depth_1-utm_source=distribute.pc_relevant.none-task-blog-2%7Edefault%7ECTRLIST%7ERate-1-109649675-blog-119800560.pc_relevant_multi_platform_featuressortv2dupreplace&utm_relevant_index=2
![输入图片说明](https://foruda.gitee.com/images/1662828045634358220/d4c6073e_8668676.png "屏幕截图")

似乎是先算出了残差雅可比，然后构建海森矩阵H和b，再借助于舒尔补，得到A和b，最后恢复出残差和雅可比，这也是preMarginalize()和Marginalize()的区别。
是否最后恢复出的残差和雅可比再送到ceres里面去做优化。
https://blog.csdn.net/hltt3838/article/details/109649675?spm=1001.2101.3001.6650.1&utm_medium=distribute.pc_relevant.none-task-blog-2%7Edefault%7ECTRLIST%7ERate-1-109649675-blog-119800560.pc_relevant_multi_platform_featuressortv2dupreplace&depth_1-utm_source=distribute.pc_relevant.none-task-blog-2%7Edefault%7ECTRLIST%7ERate-1-109649675-blog-119800560.pc_relevant_multi_platform_featuressortv2dupreplace&utm_relevant_index=2
![输入图片说明](https://foruda.gitee.com/images/1662830591784122027/70b3fc20_8668676.png "屏幕截图")
是否这样就可以得到不带那些marg掉变量的雅克比了，是的，让残差和雅可比里面不带有那些要marg掉的变量，再送到ceres里面去。

从A和b李敏恢复出残差和雅可比是这么恢复的
![输入图片说明](https://foruda.gitee.com/images/1662868941544757249/72ba9ba0_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1662869386647318993/e46eb85f_8668676.png "屏幕截图")
舒尔补之后得到新的A和b，基于新的A和b恢复出残差和雅可比，数学真是有意思。
![输入图片说明](https://foruda.gitee.com/images/1662870152698072332/4d4185d4_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1662875464702051722/859d0233_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1662876231369539569/566401e5_8668676.png "屏幕截图")

这里说边缘化的优化没有调用ceres接口？怪不得边缘化的代码那么多。。
![输入图片说明](https://foruda.gitee.com/images/1662863614977647835/5a673b24_8668676.png "屏幕截图")


marg应该是SLAM普遍有的一个操作。okvis, dso都有这些marg，不是vins独创的
https://blog.csdn.net/heyijia0327/article/details/52822104
![输入图片说明](https://foruda.gitee.com/images/1662864016523503503/0a6916f8_8668676.png "屏幕截图")

边缘化和后端优化不是同时进行的？边缘化没有用ceres可能真的不是同时进行的，不是和IMU残差和视觉残差的优化同时进行的似乎。但是不放在一起优化怎么达到对应效果呢。
https://blog.csdn.net/hltt3838/article/details/109649675?spm=1001.2101.3001.6650.1&utm_medium=distribute.pc_relevant.none-task-blog-2%7Edefault%7ECTRLIST%7ERate-1-109649675-blog-119800560.pc_relevant_multi_platform_featuressortv2dupreplace&depth_1-utm_source=distribute.pc_relevant.none-task-blog-2%7Edefault%7ECTRLIST%7ERate-1-109649675-blog-119800560.pc_relevant_multi_platform_featuressortv2dupreplace&utm_relevant_index=2
![输入图片说明](https://foruda.gitee.com/images/1662877716482781974/8b3f632c_8668676.png "屏幕截图")

从代码层面看，也确实是先ceres优化完IMU和视觉残差，再来专门跑边缘化的，还专门留点时间给边缘化。ceres::Solve(options, &problem, &summary); 都运行完了，才去边缘化的，最终还是靠代码说明了一切。
https://gitee.com/maxibooksiyi/VINS-Mono-noted/blob/master/vins_estimator/src/estimator.cpp
![输入图片说明](https://foruda.gitee.com/images/1662980598258652832/4d39eccb_8668676.png "屏幕截图")

 19:24:20
所以边缘化的时候干了什么，优化那些优化变量减小残差？

 19:24:57
那迭代求解部分是在哪呢，现在我知道有残差，有雅可比，而且雅可比不会变。
最后计算是在哪。


感觉最后A和b分解出的残差雅可比是送到这个函数里面，去迭代更新残差了，那这个过程是怎么更新优化变量的呢。是不是更新的残差自然就更新了优化变量，这个感觉是必然的啊。
https://gitee.com/maxibooksiyi/VINS-Mono-noted/blob/master/vins_estimator/src/factor/marginalization_factor.cpp
![输入图片说明](https://foruda.gitee.com/images/1662982229309056806/53551b38_8668676.png "屏幕截图")

边缘化是处于ceres优化完成后，滑动窗口开始之前的操作，代码里也是这个顺序
https://blog.csdn.net/huanghaihui_123/article/details/90765155?utm_medium=distribute.pc_relevant.none-task-blog-2~default~baidujs_baidulandingword~default-1-90765155-blog-109649675.pc_relevant_aa_2&spm=1001.2101.3001.4242.2&utm_relevant_index=4
![输入图片说明](https://foruda.gitee.com/images/1662982771408766230/0e1771cd_8668676.png "屏幕截图")



还是有用到ceres的
https://gitee.com/maxibooksiyi/VINS-Mono-noted/blob/master/vins_estimator/src/factor/marginalization_factor.cpp
![输入图片说明](https://foruda.gitee.com/images/1662983916925808105/f170f4ce_8668676.png "屏幕截图")
https://blog.csdn.net/weixin_41394379/article/details/89975386
![输入图片说明](https://foruda.gitee.com/images/1662983694788271934/c6cc89d4_8668676.png "屏幕截图")

https://www.cnblogs.com/feifanrensheng/p/10532918.html
![输入图片说明](https://foruda.gitee.com/images/1662983772540841498/d504b977_8668676.png "屏幕截图")


求解增量方程是整个优化问题的核心所在

https://blog.csdn.net/weixin_41394379/article/details/89975386
![输入图片说明](https://foruda.gitee.com/images/1662985049392002688/e42362ab_8668676.png "屏幕截图")

拍自《视觉SLAM十四讲》
![输入图片说明](https://foruda.gitee.com/images/1662985123956970398/03cf37f1_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1662985934384756903/b0ca9e89_8668676.png "屏幕截图")

怪不得说边缘化到这里都可以自己手写后端了。


这是不是让你对后端的理解更深了一个层次


还有之前ceres添加IMU残差项，视觉残差项，是不是他们最后都合为一个H矩阵了！！！，你多加几个就叠几个？


还有弄清楚普通优化的时候是怎么求解这个增量方程的呢。

这个步骤不正和下下面的那个边缘化的步骤对应么，计算机视觉life的vins课里面也讲到了的，也是这个意思，现在看到官方正式描述了。
![输入图片说明](https://foruda.gitee.com/images/1662986952787952999/069c83fb_8668676.png "屏幕截图")
https://blog.csdn.net/weixin_41394379/article/details/89975386
![输入图片说明](https://foruda.gitee.com/images/1662986969335698328/7f451d9e_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1662987182107271182/72fdc95e_8668676.png "屏幕截图")

再结合这个看就明白为什么要求δx了！！！！！！！不断寻找下降增量。
![输入图片说明](https://foruda.gitee.com/images/1662987845637250147/343c3f0d_8668676.png "屏幕截图")
求出δx后就更新x,更新了x那么残差也相应更新，再根据新的残差结合H b又算出新的δx，循环往复
![输入图片说明](https://foruda.gitee.com/images/1662988180926196321/0d1a3588_8668676.png "屏幕截图")

那大部分计算量是不是就在解增量方程算出增量δx上面了，可以看到边缘化里面求解增量方程这步还是由ceres完成，算出来后更新相应的量也是ceres做的。那这样就好理解了。相关这部分代码应该都在MarginalizationFactor::Evaluate这个函数里面。
那么现在从这个角度看，边缘化里面的优化本质和IMU残差项和视觉残差项的优化一样，最后都是求增量方程那些，本质核心步骤都一样。当然顺序是先弄完IMU残差项和视觉残差项的优化再弄边缘化的优化。
边缘化的优化肯定也是不算算出δx，也会不断更新优化变量的值，去减小残差，更新优化变量的值这就相当于起作用了，在优化位姿等等的了。

那么现在是否理解了边缘化里面的优化。

每次边缘化要传给下一个时刻的是什么呢。

不管是边缘化还是IMU残差优化还是视觉残差优化，都是有那个海森矩阵的。只是边缘化的海森矩阵更小一些，而且还进一步消元减小。减小了计算量。
这个海森矩阵的计算不管怎么样看来都是这个后端优化的核心啊，包括利用它的稀疏性什么的。高翔叫它镐形矩阵。

H和g可以分解得到雅可比和残差，视觉SLAM十四讲里面其实也是有的。
拍自《视觉SLAM十四讲》P129
![输入图片说明](https://foruda.gitee.com/images/1662997537055525340/e330a1c3_8668676.png "屏幕截图")

清楚了海森矩阵，那么边缘化的这些操作可能都是一些优化里面的常规操作了。不会觉得有非常特殊的地方。


20220918
现在有些理解了！！！！！！！！！！！！！！！！！！！！！
![输入图片说明](https://foruda.gitee.com/images/1663475701192591035/0fc587de_8668676.png "屏幕截图")
https://mp.weixin.qq.com/s/hoPDnZhT7ltkKib6mqSTcA
![输入图片说明](https://foruda.gitee.com/images/1663475727925531122/f985346b_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1663475809707772960/5ed70b8d_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1663482428897011661/4751af1c_8668676.png "屏幕截图")

没有专门地迭代优化变量似乎，只是更新了先验残差项，应该还是放去和IMU 视觉残差项联合优化了应该，感觉是这样。

因为随着滑动窗口的移动，那些变量也在更新，对应的海森矩阵也更新，舒尔补后的矩阵也在更新，舒尔补后的海森矩阵分解出来的雅可比和残差也就跟着在变。


现在的关键就是，这个先验残差项和IMU和视觉残差项是不是放在一起通过ceres优化的

应该是先验残差项和IMU和视觉残差项联合在一起优化的
https://blog.csdn.net/HozenChe/article/details/125291285
![输入图片说明](https://foruda.gitee.com/images/1663484072082502917/7ff712fa_8668676.png "屏幕截图")