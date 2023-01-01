确实感觉前端只需要检测到特征点，跟踪到特征点就可以了
给后端提供特征点的ID号以及哪些帧看到这些特征点。
https://gitee.com/maxibooksiyi/slc-vio_ws/blob/master/line_feature/line_feature_tracker/src/linefeature_tracker_node.cpp

那就只需要对每次输入的图像做固定的处理，检测特征点，以及匹配，然后存放到对应的数据结构里面，我们应该是可以去改检测算法匹配算法，只需要维护好那个数据结构就可以了应该。

前端确实就两块，特征点检测和特征点跟踪。
![输入图片说明](https://foruda.gitee.com/images/1671849101832302475/ade53eaf_8668676.png "屏幕截图")

SLC-VIO的前端还会把结构线和灭点坐标提取好对吧。


SLC-VIO前端给后端的就是一些点云数据啊

我看了下原始的vins-mono前端给后端发的也是点云类型数据
![输入图片说明](https://foruda.gitee.com/images/1671849826401454544/9001aa2c_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1671879738063316082/8a6ed8c1_8668676.png "屏幕截图")

可以看下点云里面是存的什么内容，这是原始vins-mono的。是不是点的ID号代表跟踪结果。
![输入图片说明](https://foruda.gitee.com/images/1671849915237498561/16f9e3f9_8668676.png "屏幕截图")


SLC-VIO的话，前端发布的点云话题里面，可以看到包含线段ID，还有端点坐标！！！！！
所以我们自己做好线段检测和线段跟踪给出相应的线段ID和端点坐标，那么前端一样可以自己写了对吧。


SLC-VIO应该用的LSD
![输入图片说明](https://foruda.gitee.com/images/1671864814366871622/73f79496_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1671869853606727145/157f681d_8668676.png "屏幕截图")

linefeature_tracker.h里面有相应核心的数据结构，就像后端的feature_manager一样。
![输入图片说明](https://foruda.gitee.com/images/1671867467572744979/6f5ea1fe_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1671867493460168860/a59433d5_8668676.png "屏幕截图")


我发现RTPL-VIO的 linefeature_tracker.h和SLC-VIO的 linefeature_tracker.h结构基本一致，估计都是参考PL-VIO的。

https://gitee.com/maxibooksiyi/PL-VIO/blob/master/feature_tracker/src/linefeature_tracker.h

https://gitee.com/maxibooksiyi/slc-vio_ws/blob/master/line_feature/line_feature_tracker/src/linefeature_tracker.h

https://gitee.com/maxibooksiyi/Real-Time-PL-VIO/blob/master/feature_tracker/src/linefeature_tracker.h

灭点检测函数就调用了一次，我更换线段检测和跟踪应该可以不影响灭点检测，把线段检测的结果给到灭点检测函数就可以了应该。在调用灭点检测前的readImage函数里面应该把线段检测和匹配给做了。所以可能主要是改linefeature_tracker.cpp里的void readImage(const cv::Mat &_img,const cv::Mat &_image1, cv::Mat &outImg);函数。
![输入图片说明](https://foruda.gitee.com/images/1671891719065858084/970a70cc_8668676.png "屏幕截图")

readImage函数里面用LSD进行线段检测的地方在这，检测好后得到描述子，根据描述子进行排序得到匹配关系
![](https://foruda.gitee.com/images/1671894189537498706/f090e88f_8668676.png "屏幕截图")

拿到描述子之后，匹配逻辑可以自己写。
![输入图片说明](https://foruda.gitee.com/images/1671895358736235898/b94f13ad_8668676.png "屏幕截图")

匹配是不是有好几种，左右目匹配，上下帧匹配。


这是vins原本的readImage函数
![输入图片说明](https://foruda.gitee.com/images/1671901914625167991/b1b6ee69_8668676.png "屏幕截图")


先把灭点检测函数这里面所有的参数含义弄明白吧
![输入图片说明](https://foruda.gitee.com/images/1671933022699147768/c5a50b6b_8668676.png "屏幕截图")



```
 
    cv::Point2d uv2xy( cv::Point2d  &point_uv);         
    //maxi add，这个看函数实现似乎是得到归一化平面坐标，似乎和undistortedPts函数类似
    vector<Line> undistortedLineEndPoints();         
    //maxi add,似乎是从像素坐标得到矫正的归一化平面坐标，参考feature_tracker.h里的undistortedPts函数，似乎可能也不是，uv2xy函数似乎才是得到归一化平面坐标的
    vector<Line> undistortedLineEndPoints_right();
    cv::Point2d To_picture( cv::Point2d  &point_xy);
    cv::Point2d uv2xy( cv::Point2d  &point_uv);         
    //maxi add，这个看函数实现似乎是得到归一化平面坐标，似乎和undistortedPts函数类似
    cv::Point2d To_picture_right( cv::Point2d  &point_xy);
```



我现在有个问题，光流跟也只能跟上下帧的吧，左右双目匹配是怎么弄的呢？

双目的时候，匹配关系是要理清楚哪些匹配关系呢。

现在线段检测我没什么问题，都调用对应函数就可以检测出线段了，然后剩下的一个很大问题就是线段的跟踪和匹配了。真正自己改自己写就要考虑这些细节问题了。

确实双目的时候重投影误差可以分好几种情况,说明这些情况下的图像都是可以匹配得上的，光流如何解决这一点的呢，有描述子是好说的。
两个摄像头的同一帧，一个摄像头的不同帧，两个摄像头的不同帧。
![输入图片说明](https://foruda.gitee.com/images/1671988134103584306/c0a3ecab_8668676.png "屏幕截图")


后来看代码发现改为EDline，灭点检测部分也需要改，原有的灭点检测输入有LSD，而且我发现灭点检测是作者自己写的。

所以我感觉是否可以自己改下灭点检测部分，这样改动小一些，同时确实也有所创新。
https://gitee.com/maxibooksiyi/slc-vio_ws/blob/master/line_feature/line_feature_tracker/src/vanishing_point/vanishing_point_detect.h
![输入图片说明](https://foruda.gitee.com/images/1672018387962542045/6a74c834_8668676.png "屏幕截图")

可以看到这个keylsd就是lsd的产物啊，所以你不跑LSD，就没有这个东西，也就用不了作者的灭点检测。
![输入图片说明](https://foruda.gitee.com/images/1672018531342427026/63bd2e69_8668676.png "屏幕截图")

目前的灭点检测主要分为四类
https://wenku.baidu.com/view/bdded4d9f405cc1755270722192e453610665b64.html?_wkts_=1672018682937&bdQuery=%E7%81%AD%E7%82%B9%E6%A3%80%E6%B5%8B
![输入图片说明](https://foruda.gitee.com/images/1672018729873591220/99ac99b2_8668676.png "屏幕截图")

keyline似乎是opencv里的一种数据类型
![输入图片说明](https://foruda.gitee.com/images/1672019255293502961/3f7c7e91_8668676.png "屏幕截图")
里面的东西还挺多的
https://www.thinbug.com/q/48679507
![输入图片说明](https://foruda.gitee.com/images/1672019334601165038/a8078e15_8668676.png "屏幕截图")

这么来看keyline如果说是一个

opencv还有kepoint这个数据结构
![输入图片说明](https://foruda.gitee.com/images/1672027349325650767/660c9db7_8668676.png "屏幕截图")


我发现EDline也有配合LBD描述子实现的代码
https://www.p-chao.com/2019-05-24/%e5%bf%ab%e9%80%9f%e7%ba%bf%e6%ae%b5%e6%a3%80%e6%b5%8b%e4%b9%8bedlines%e7%ae%97%e6%b3%95/
![输入图片说明](https://foruda.gitee.com/images/1672028189025808843/09f0d06a_8668676.png "屏幕截图")

https://github.com/mtamburrano/LBD_Descriptor
![输入图片说明](https://foruda.gitee.com/images/1672028457211576416/4564298a_8668676.png "屏幕截图")

那是否可以不用光流，改为EDline+LBD描述子？这样匹配部分暂时不用改？

灭点检测确实是有不少代码库
![输入图片说明](https://foruda.gitee.com/images/1672028911396311084/b9cac22f_8668676.png "屏幕截图")

像这就是配合LSD来做的灭点检测，那就跟我的代码很匹配了，目前的代码，
https://github.com/xiaohulugo/VanishingPointDetection
![输入图片说明](https://foruda.gitee.com/images/1672028901890552790/bed5d278_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1672029034155387126/287ecc39_8668676.png "屏幕截图")

这个灭点检测也是基于LSD
![输入图片说明](https://foruda.gitee.com/images/1672029658492774981/5dc64e73_8668676.png "屏幕截图")
https://github.com/simbaforrest/vpdetection
![输入图片说明](https://foruda.gitee.com/images/1672029674006599133/e09b4460_8668676.png "屏幕截图")


我感觉灭点检测这种几何性质更为明显的还是适合用几何的方法，而不是用深度学习的方法来弄。


或者检测部分不改，灭点检测也不该，就把LBD匹配改为光流跟踪看是否可以呢。

话说光流怎么跟线呢，要跟也是跟点吧？


https://gitee.com/maxibooksiyi/Real-Time-PL-VIO/blob/master/feature_tracker/src/linefeature_tracker.cpp
![输入图片说明](https://foruda.gitee.com/images/1672031490353211535/8296e4d3_8668676.png "屏幕截图")
https://blog.csdn.net/weixin_39068873/article/details/116258938
![输入图片说明](https://foruda.gitee.com/images/1672031539976269682/aff7ac12_8668676.png "屏幕截图")
https://blog.csdn.net/weixin_42905141/article/details/93745116
![输入图片说明](https://foruda.gitee.com/images/1672032534054639891/ee8487e4_8668676.png "屏幕截图")

从这看光流似乎是可以跟线的！！！！！！！！！！！！！！！！！！！！！！
https://gitee.com/maxibooksiyi/Real-Time-PL-VIO/blob/master/feature_tracker/src/linefeature_tracker.cpp
![输入图片说明](https://foruda.gitee.com/images/1672031793124749625/6d5f8452_8668676.png "屏幕截图")

我明白了，它光流跟踪线就是改为光流跟踪线的两个端点！！！！！所以可以继续用之前的光流跟踪函数，光流跟踪函数的输入本来也就是一串点，不是一个点。

有光流跟踪了，还需要先特征提取么，应该是需要的，新的帧会出现一些新的线段，这个光流没法跟。
我看到RTPL-VIO的逻辑了，跟踪到的线特征少于50的话就才开始新的EDline线检测！！！！！！
https://gitee.com/maxibooksiyi/Real-Time-PL-VIO/blob/master/feature_tracker/src/linefeature_tracker.cpp
![输入图片说明](https://foruda.gitee.com/images/1672046669217835735/0efbf1c4_8668676.png "屏幕截图")

参考这里的把线段的端点坐标取到，我还真把光流跟踪的代码初步加进来，而且编译通过了！！！！
https://gitee.com/maxibooksiyi/Real-Time-PL-VIO/blob/master/feature_tracker/src/linefeature_tracker.cpp
![输入图片说明](https://foruda.gitee.com/images/1672043523259879496/286dee5d_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1672043514526173516/92f1dec3_8668676.png "屏幕截图")
是把这段代码改编加进去的
![输入图片说明](https://foruda.gitee.com/images/1672043614756492312/17ed0afb_8668676.png "屏幕截图")



光流的话，双目之间如何进行匹配呢，这个没法光流吧？

我看了下似乎原始vins里左右目的匹配也是用的光流！！！！！！好像还用了个反向检查，是不是SLC-VIO里的反向检查就是学的vins-fusion里的！！！！！！
https://gitee.com/maxibooksiyi/VINS-Fusion/blob/master/vins_estimator/src/featureTracker/feature_tracker.cpp
![输入图片说明](https://foruda.gitee.com/images/1672048409033968115/6bc80526_8668676.png "屏幕截图")
确实是用了反向检查
![输入图片说明](https://foruda.gitee.com/images/1672050638420871743/824fec3c_8668676.png "屏幕截图")


前端总是看到的pts是什么意思？
https://gitee.com/maxibooksiyi/VINS-Fusion/blob/master/vins_estimator/src/featureTracker/feature_tracker.cpp
![输入图片说明](https://foruda.gitee.com/images/1672049179391587134/199c3544_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1672049220981347542/06148474_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1672049321731823205/2c955eb8_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1672055728157504771/6253f7da_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1672056393312458582/f7d13882_8668676.png "屏幕截图")
s难道是世界系的意思？
![输入图片说明](https://foruda.gitee.com/images/1672056455354375692/0ca094be_8668676.png "屏幕截图")


匹配里面确实是有反向匹配这种方法的
![输入图片说明](https://foruda.gitee.com/images/1672050424427051037/92aecaf8_8668676.png "屏幕截图")

这样一下，双目情况下所有的特征线都可以得到唯一的ID号了，在双目之间，在上下帧之间进行跟踪。可以统一进行管理，这种前提确实在动态环境下是不利的。

既然RTPL VIO可以两种方法切换，我觉得SLC VIO应该也可以啊


真的是你把别人代码都真正完全看懂了，再去改就好得多，先把代码老老实实都看懂啃透，每句都啃透。

把人家光流跟踪的代码策略真正完全啃透啃烂。

然后你自然就能自己写了

通过LSD 或者EDline获得所有线段的端点坐标后，就可以灌给光流跟踪函数，得到跟踪结果，也可以描述子匹配，思路就这么简单。
代码能不能给别人一句一句讲清楚。

把PL-VIO RTPL-VIO SLC-VIO的前端合起来看，都看懂，应该就有感觉了，也应该就能灵活地改了。

先把RTPL-VIO的光流跟踪的完整逻辑弄清楚，这样才好自己写移植。

继而我可以不再束缚于SLC-VIO，我可以指点它是怎么从PL-VIO改过来的，那我也可以改回去，融会贯通，灵活改动，而不再束缚于他的代码


有一些对PL-VINS PL-VIO代码解读的博客，可以更快方便我们去读懂代码
https://blog.csdn.net/ydy1107/article/details/121337321


这还有个基于双目vins-fusion改的点线vins,这些代码都可以对比着看，应该会更有感觉。
https://gitee.com/maxibooksiyi/PLS-FUSION/blob/master/PLS-VINS/vins_estimator/src/featureTracker/linefeature_tracker.cpp

https://gitee.com/maxibooksiyi/Fast_PLVIO_code/blob/master/PL-VIO-Me/feature_tracker/src/linefeature_tracker.cpp#L219

看看人家Fast_PLVIO，还可以对EDline做改进
https://blog.csdn.net/weixin_43849505/article/details/125855461?spm=1001.2101.3001.6650.6&utm_medium=distribute.pc_relevant.none-task-blog-2%7Edefault%7EBlogCommendFromBaidu%7ERate-6-125855461-blog-103119283.pc_relevant_multi_platform_whitelistv3&depth_1-utm_source=distribute.pc_relevant.none-task-blog-2%7Edefault%7EBlogCommendFromBaidu%7ERate-6-125855461-blog-103119283.pc_relevant_multi_platform_whitelistv3&utm_relevant_index=7
![输入图片说明](https://foruda.gitee.com/images/1672077830825042696/0e2e7e72_8668676.png "屏幕截图")

我觉得，你可以找找，有没有改进的LSD算法，比如PL-VINS就是改进了LSD，你看看还有没有其他的改进的，移植进来，这样更轻松，是不是，替换起来。



|   | 前端  |   |
|---|---|---|
| vins  | 特征点+光流  |   |
|  PL-VIO | LSD+LBD 单目 |   |
|  PL-VINS | 改进的LSD+LBD 单目 |   |
|  SLC-VIO | LSD+LBD 双目  |   |
| PLS-VINS  | LSD+LBD 双目  |  https://gitee.com/maxibooksiyi/PLS-FUSION/blob/master/PLS-VINS |
| Fast_PLVIO  | 改进的EDline+似乎自己弄了个EDline的匹配 单目 | https://gitee.com/maxibooksiyi/Fast_PLVIO_code  |
| RTPL-VIO  | EDline+光流 单目 |  https://gitee.com/maxibooksiyi/Real-Time-PL-VIO |


与其在那搭积木，描述子换光流，不如真弄个LSD算法的改进，外部接口还是一样的，这样程序不用大改，论文也有得写。
甚至TPLSD也行啊，只要能返回线段坐标以及LBD就可以啦。你看还有M-LSD，应该不少的。M-LSD看着似乎还挺眼熟。
https://blog.csdn.net/weixin_43849505/article/details/125855461?spm=1001.2101.3001.6650.6&utm_medium=distribute.pc_relevant.none-task-blog-2%7Edefault%7EBlogCommendFromBaidu%7ERate-6-125855461-blog-103119283.pc_relevant_multi_platform_whitelistv3&depth_1-utm_source=distribute.pc_relevant.none-task-blog-2%7Edefault%7EBlogCommendFromBaidu%7ERate-6-125855461-blog-103119283.pc_relevant_multi_platform_whitelistv3&utm_relevant_index=7
![输入图片说明](https://foruda.gitee.com/images/1672079097318727565/03301a22_8668676.png "屏幕截图")
我想起来了，M-LSD是在这里看到的
![输入图片说明](https://foruda.gitee.com/images/1672108277003585000/97800e52_8668676.png "屏幕截图")
https://zhuanlan.zhihu.com/p/440116883
![输入图片说明](https://foruda.gitee.com/images/1672108361438615822/5afb29ea_8668676.png "屏幕截图")
看来M-LSD知名度还挺高的
https://zhuanlan.zhihu.com/p/67280339
![输入图片说明](https://foruda.gitee.com/images/1672110790361603290/f1326080_8668676.png "屏幕截图")


![输入图片说明](https://foruda.gitee.com/images/1672078802376537777/7fa92bf6_8668676.png "屏幕截图")

改进LSD的论文应该不少
![输入图片说明](https://foruda.gitee.com/images/1672079005846600476/4336c665_8668676.png "屏幕截图")

https://blog.csdn.net/ydy1107/article/details/121337321
![输入图片说明](https://foruda.gitee.com/images/1672105729620585762/b2f01c92_8668676.png "屏幕截图")


还有个疑问，EDline能否配合LBD描述子？LBD和LSD是否是相互独立的？

这是LBD的计算函数，要是能提供这些输入就OK了是吧
![输入图片说明](https://foruda.gitee.com/images/1672108479289717942/668f98da_8668676.png "屏幕截图")

再仔细看下，其实实际是输入是两个参数，img和keyline，第三个参数在输入之前都没有值，说明计算出的LBD就赋值给第三个参数mLdesc了！！！！
![输入图片说明](https://foruda.gitee.com/images/1672108652594666790/29a340dd_8668676.png "屏幕截图")
所以你用其他的线段检测方法是可以的，只要能得到keyline就OK了对吧！！！！！也就是EDline+LBD是可行的应该。

百度搜了下确实是有EDline+LBD的。
https://wenku.baidu.com/view/5f8c99e7b107e87101f69e3143323968001cf41e.html?_wkts_=1672108919231&bdQuery=EDLine+LBD
![输入图片说明](https://foruda.gitee.com/images/1672108944714284197/680faf5a_8668676.png "屏幕截图")
https://toscode.gitee.com/jiajiewu/LBD_and_LineMatching/tree/master
![输入图片说明](https://foruda.gitee.com/images/1672117241042678640/bf4a84a1_8668676.png "屏幕截图")


这个注意，实际就用到这几个性质。
https://blog.csdn.net/ydy1107/article/details/121337321
![输入图片说明](https://foruda.gitee.com/images/1672111941187576478/a8c76385_8668676.png "屏幕截图")
他们把LSD的keyline类型转为line类型的时候，也就赋值了这三个量，也就是线段端点坐标以及线段长度。
![输入图片说明](https://foruda.gitee.com/images/1672112837280610562/f55f2389_8668676.png "屏幕截图")


lsd的检测结果应该是返回到这个keylsd里面去了。
![输入图片说明](https://foruda.gitee.com/images/1672118665623174463/9158bde8_8668676.png "屏幕截图")

计算LBD用到的keylines不正是LSD检测结果存放的forwframe_->keylsd么！！！！！！！
![输入图片说明](https://foruda.gitee.com/images/1672119713464455558/20f218d2_8668676.png "屏幕截图")

现在感觉只要把EDline的检测结果存放到forwframe_->keylsd里面是不是就可以完成替换了。
下面这个代码完成了
![输入图片说明](https://foruda.gitee.com/images/1672123312452115472/06b9e8c0_8668676.png "屏幕截图")

还得自己写多线程？能否两张图片交替处理？原始vins双目的时候怎么弄的？
https://www.cnblogs.com/yanghh/p/12965858.html
![输入图片说明](https://foruda.gitee.com/images/1672126421876646880/4e7e045d_8668676.png "屏幕截图")

我暂时注释掉着四句话

结果运行起来就挂掉了
![输入图片说明](https://foruda.gitee.com/images/1672142855854409506/fbb88537_8668676.png "屏幕截图")

我把光流部分的代码注释掉后，再运行可以到这里再挂掉，好像是到计算lbd那里挂掉的，是不是我keyline里面给的一些信息还不够，不够进行lbd计算的，可能是的，EDline得到的一些信息可能还不够。
![输入图片说明](https://foruda.gitee.com/images/1672143007375192488/3eda766f_8668676.png "屏幕截图")

opencv3.4似乎已经移除了
![输入图片说明](https://foruda.gitee.com/images/1672146734608102826/df4f6d9d_8668676.png "屏幕截图")
https://gitee.com/maxibooksiyi/opencv/blob/3.3.1/modules/imgproc/src/lsd.cpp
![输入图片说明](https://foruda.gitee.com/images/1672146784280014004/a1408084_8668676.png "屏幕截图")

opencv的文档里面
https://docs.opencv.org/3.4.0/d1/dbd/classcv_1_1line__descriptor_1_1LSDDetector.html
![输入图片说明](https://foruda.gitee.com/images/1672148370026343779/0540dd6c_8668676.png "屏幕截图")

注意在opencv_contrib里面
![输入图片说明](https://foruda.gitee.com/images/1672148424675189229/339233ce_8668676.png "屏幕截图")

这里可以找到LSD的detect函数的实现了，怪不得opencv里面没有实现，具体函数实现在opencv_contrib里面。
https://gitee.com/maxibooksiyi/opencv_contrib/blob/3.4/modules/line_descriptor/src/LSDDetector.cpp
![输入图片说明](https://foruda.gitee.com/images/1672148660048437619/cb8d7deb_8668676.png "屏幕截图")
detect函数里面又是调用的LSDDetector::detectImpl函数，所以真正的函数实现在LSDDetector::detectImpl这里
https://gitee.com/maxibooksiyi/opencv_contrib/blob/3.4/modules/line_descriptor/src/LSDDetector.cpp
![输入图片说明](https://foruda.gitee.com/images/1672150555943249005/33cc448e_8668676.png "屏幕截图")
可以看到对keyline的赋值项有这些
![输入图片说明](https://foruda.gitee.com/images/1672150658234463838/c6209a2e_8668676.png "屏幕截图")
我对keyline又加上了这些项的赋值
![](https://foruda.gitee.com/images/1672151621563642825/4c7041ab_8668676.png "屏幕截图")
运行还是在计算lbd的地方挂掉了
gdb看了下
![输入图片说明](https://foruda.gitee.com/images/1672151584762080850/3505d89d_8668676.png "屏幕截图")

确实有先清零的操作
![输入图片说明](https://foruda.gitee.com/images/1672151735208774383/b9331f2a_8668676.png "屏幕截图")


感觉还是keyline里面一些参数没有赋值全可能，我们可以看下LDB的计算函数，也就是compute函数，compute函数里面应该也是调用的computeImpl函数,从gbd报错显示的函数看出来的。
![输入图片说明](https://foruda.gitee.com/images/1672152812299954412/f14518d7_8668676.png "屏幕截图")
gdb报错显示也出现了这个函数
![输入图片说明](https://foruda.gitee.com/images/1672152786346243371/2c503314_8668676.png "屏幕截图")
https://gitee.com/maxibooksiyi/opencv_contrib/blob/3.4/modules/line_descriptor/src/binary_descriptor.cpp
![输入图片说明](https://foruda.gitee.com/images/1672152271964920589/e181dea3_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1672152333372145111/6e2bc0a6_8668676.png "屏幕截图")
可以看到确实有些用到的keyline参数值我没有进行赋值
https://gitee.com/maxibooksiyi/opencv_contrib/blob/3.4/modules/line_descriptor/src/binary_descriptor.cpp
![](https://foruda.gitee.com/images/1672152374958455861/cadb57c6_8668676.png "屏幕截图")

那我是否可以参考下这个代码，别人写的EDline线段检测和LBD描述子
https://gitee.com/maxibooksiyi/LBD_and_LineMatching


 22:56:30
把那些项的含义弄清楚，自己写出来

 22:56:34
自己算出来


那些项的含义这里有写
https://www.thinbug.com/q/48679507
![输入图片说明](https://foruda.gitee.com/images/1672153603312361864/a5200cd7_8668676.png "屏幕截图")


要么就是EDline不适合用LBD描述子，LBD描述子里面需要的一些东西是LSD里面内置函数计算出来的....
仔细看下其实也还好，有些量知道具体含义之后是可以自己去算的，并不一定飞要调用LSD的函数。


这篇论文上是提出了新的描述子，看来每一个小点都可以改进呐，关键还是深入啊，不求多求大。
https://mp.weixin.qq.com/s/YQC8tGx3Yo4bt1JomNn8tg
![输入图片说明](https://foruda.gitee.com/images/1672155604726639022/529d2b9b_8668676.png "屏幕截图")

https://www.zhihu.com/question/43328717/answer/2254056255
![输入图片说明](https://foruda.gitee.com/images/1672157807825681990/86eae468_8668676.png "屏幕截图")

这里也有对keyline的说明
https://docs.opencv.org/3.4/d1/dd7/structcv_1_1line__descriptor_1_1KeyLine.html#a260a577f6dc5778ef2fc668c5df32eb7
![](https://foruda.gitee.com/images/1672162046610946468/febe7f09_8668676.png "屏幕截图")


github搜EDline LBD搜到的
https://github.com/jiamen/D-PL-VINS/blob/403a8f4406acdbed32c51c8076110d1a904a83ed/feature_tracker/src/linefeature_tracker.cpp
![输入图片说明](https://foruda.gitee.com/images/1672162752054166505/b0705154_8668676.png "屏幕截图")


或者找找有没有其他的EDline检测库，能够返回keyline类型的

我又补充了一些keyline项的赋值之后，再运行，还真的跑起来了！！！！！！有的项比如numOfPixels我是先给个固定值，按理要算出像素个数的，我就先看跑不跑得通。
有些赋值我原本不确定的，受到上面那个的启发，填了一些赋值。
那目前算是基于EDline+LBD初步跑起来了，也可以确认之前挂掉就是因为Keyline里面一些项的值没有给全。
![输入图片说明](https://foruda.gitee.com/images/1672163637459046258/12981724_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1672163594617709449/eb62ad67_8668676.png "屏幕截图")

虽然跑到一半因为某个其他原因挂掉了，但是至少初步跑起来了。
![输入图片说明](https://foruda.gitee.com/images/1672163953494910951/528f8d9d_8668676.png "屏幕截图")


20221228  0229
一般对着代码磨几天一个星期，一般是能磨出一些东西。关键还是时间。得留出大块时间出来。


这么看来双目我没有用多线程的方式也是可以的。



是这块假设不成立挂掉的
![输入图片说明](https://foruda.gitee.com/images/1672203942740237510/72ff7a5e_8668676.png "屏幕截图")

我把那个假设去掉，再运行还是到这里挂了。难不成是因为只有两个方向的结构线导致的？
![输入图片说明](https://foruda.gitee.com/images/1672204248756369278/6f30a1cb_8668676.png "屏幕截图")
![](https://foruda.gitee.com/images/1672204472720510946/61f3a9fb_8668676.png "屏幕截图")
话说line_observe_check的作用是？根据前面的注释，似乎是装载线的观测值，前两个Point2d为左目观测，后两个为右目观测，这么讲它确实可能不为4 啊。
可以看看挂掉时候的匹配图，只有三根线，是不是有的端点没有匹配上，是不是我还得继续改改keyline里面的值。
![输入图片说明](https://foruda.gitee.com/images/1672209168049023632/36d59974_8668676.png "屏幕截图")

我换了个V2_01数据集，也跑一段时间挂掉了，当然这次挂掉的原因应该是我keyline里面有些值不对导致的，和上面跑V2_03挂掉的原因不是一样的，这个要解决应该是得好好把keyline里面的值弄正确了先。
![输入图片说明](https://foruda.gitee.com/images/1672205796411024235/892082f0_8668676.png "屏幕截图")

V1_01也跑一段时间后挂掉了，可能大概一分钟左右，V2_01也差不多的时间挂掉，当然精确时间我没有计时。
![](https://foruda.gitee.com/images/1672209690626774195/70c49a8c_8668676.png "屏幕截图")

我想着我吧opencv里面对应头文件加进来是不是也可以调用opencv那些函数计算keyline里面一些项的值了...
我看这个能用我应该也能用啊
https://github.com/jiamen/D-PL-VINS/blob/403a8f4406acdbed32c51c8076110d1a904a83ed/feature_tracker/src/linefeature_tracker.cpp
我参照加了这个头文件目前编译没有报错。
![输入图片说明](https://foruda.gitee.com/images/1672211343237853406/913e6ae1_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1672211328566300223/2ad3e996_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1672211248448015715/513e49d8_8668676.png "屏幕截图")

LBD的BD就是binary_descriptor，就是二进制描述符。
![输入图片说明](https://foruda.gitee.com/images/1672211853348097003/4603488d_8668676.png "屏幕截图")

然后我把这加上了，编译没有报错
![](https://foruda.gitee.com/images/1672212464475898942/828a9c13_8668676.png "屏幕截图")

再运行，V1_01似乎还是在相同的地方挂掉了。


感觉可能是序号什么的错了，都差不多时候挂掉的。
注意是有两个编号，第一个可能是代表第几个图像，第二个代表第几条线段。

![输入图片说明](https://foruda.gitee.com/images/1672220527168411082/11e6208c_8668676.png "屏幕截图")

这是计算高斯金字塔的意思
![输入图片说明](https://foruda.gitee.com/images/1672221539961078629/8e8ec8ee_8668676.png "屏幕截图")

把LBD原理看懂里面一些东西可能就好懂了。
![输入图片说明](https://foruda.gitee.com/images/1672223686863281242/c2667dbf_8668676.png "屏幕截图")

这个也有keyline
https://github.com/yosungho/LineTR
![输入图片说明](https://foruda.gitee.com/images/1672225709548370458/97d0ba29_8668676.png "屏幕截图")


TP-LSD+LineTR这个组合就无敌了，相比于LSD+LBD
可以研究研究，这样论文可以写得非常漂亮，但是做不出来。

我还是想实际自己能做出个简单的改进，论文可以再写复杂些。


LBD描述子最后算出来得到的是什么，一个数字么？
似乎是MAT类型的
![](https://foruda.gitee.com/images/1672229319992934730/dbec82d1_8668676.png "屏幕截图")

从这看我在gaussianPyrs[octaveIdx]写成img感觉也没错啊。
![输入图片说明](https://foruda.gitee.com/images/1672237263010176452/e7f98d63_8668676.png "屏幕截图")


到底是因为什么原因或者哪个参数挂掉的，可不可以找出来
![输入图片说明](https://foruda.gitee.com/images/1672237489465071828/b48ae2a5_8668676.png "屏幕截图")

看这线段数已经到九千多了
![输入图片说明](https://foruda.gitee.com/images/1672237572443514451/37ca72d7_8668676.png "屏幕截图")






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


我在SLC-VIO的cmakelists里面加上对应EDLine_LBD部分的调用，我直接把所有CPP和头文件放进去了，PairwiseLineMatching.cpp和PairwiseLineMatching.hh没有放里面，因为一个调用的额头文件找不到，我看这个cpp可能用不到先干脆删了，因为之前单独编译ELine_LBD的时候也没有问题啊。再加上我目前不用它的匹配部分，只是先用下EDLine部分，
![输入图片说明](https://foruda.gitee.com/images/1672281867530362814/7697d925_8668676.png "屏幕截图")
然后这么加编译没有问题
![输入图片说明](https://foruda.gitee.com/images/1672282099274921016/afc81449_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1672282078464550242/6c942898_8668676.png "屏幕截图")


https://gitee.com/maxibooksiyi/LBD_Descriptor/blob/maxitest/TestLineMatchingAlgorithm.cpp
![输入图片说明](https://foruda.gitee.com/images/1672283030657283315/6942afe3_8668676.png "屏幕截图")


改了后，运行下，什么都没起来就挂了....
![输入图片说明](https://foruda.gitee.com/images/1672286628717299009/c8af6a3e_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1672286596628327195/4b8e5781_8668676.png "屏幕截图")


估计，这个EDLine_LBD里面也并不是所有项都有值，可能还不如我写的。我的至少还可以跑一段时间。

那我的那个挂掉的原因到底是什么呢？？？？
![输入图片说明](https://foruda.gitee.com/images/1672305802032886396/abdfd56e_8668676.png "屏幕截图")
细看每次挂掉的时间点不是完全一致的，但是相差也在一秒内。
![输入图片说明](https://foruda.gitee.com/images/1672305949190964252/8ca4fd48_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1672305986946361843/c12edd80_8668676.png "屏幕截图")

跑MH_01也过一阵子卡住了，可能也是几十秒左右，或者十几秒，感觉是通病。
跑了两次，都是在同一时刻卡住的
![输入图片说明](https://foruda.gitee.com/images/1672306150012011590/557d5fa0_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1672316775705986703/ec35bb95_8668676.png "屏幕截图")

我再运行了一次，这次运行时间变长了许多才卡住。
![输入图片说明](https://foruda.gitee.com/images/1672316946550791013/27b6f361_8668676.png "屏幕截图")
再运行了一次，又不太一样。
![输入图片说明](https://foruda.gitee.com/images/1672317023451955464/72656ba8_8668676.png "屏幕截图")
再跑有个因为这个原因挂掉的
![输入图片说明](https://foruda.gitee.com/images/1672317772591678862/ef60cc03_8668676.png "屏幕截图")


会不会是什么变量存储爆了，什么vector不够存了？


这么，我花一晚上，不为了工程实现，就单纯把LBD看懂。就能够把LBD讲清楚。


那不如直接用RTPL-VIO的前端算了，有现成的啊。只要最后拿到匹配的结果就可以了啊。


https://gitee.com/maxibooksiyi/Real-Time-PL-VIO/blob/maxi_add_comment/feature_tracker/src/linefeature_tracker.cpp
![输入图片说明](https://foruda.gitee.com/images/1672312465383719697/d5ecaef5_8668676.png "屏幕截图")


找到最后线匹配的存储方式，通过ID？还是什么，我估计可能是ID。这个匹配结果后端还需要用呢。


你看看写特征匹配多繁琐，还不如光流跟踪来得省事啊。


NFA的意思
https://blog.csdn.net/West_brook/article/details/103086927
![输入图片说明](https://foruda.gitee.com/images/1672323178554469927/04bc5607_8668676.png "屏幕截图")

线段的匹配结果应该只影响具体的ID号吧，不影响灭点检测应该。


good_match里面存放着最终的匹配结果，根据good_match，给对应线段赋予相同ID
![输入图片说明](https://foruda.gitee.com/images/1672329091615128134/f21707c6_8668676.png "屏幕截图")

DMatch是opencv里的一种类型
![](https://foruda.gitee.com/images/1672329433676673795/bfad31e0_8668676.png "屏幕截图")

RTPL-VIO  光流跟踪后的也是对lineID赋值的！！！！所以最后是保证对应的lineID是对的就可以了对吧。
![输入图片说明](https://foruda.gitee.com/images/1672329716709945419/f868c367_8668676.png "屏幕截图")

lineID是FrameLines里的项。


可以看出，总共进行了四次匹配。
![输入图片说明](https://foruda.gitee.com/images/1672331722818746387/fe880e73_8668676.png "屏幕截图")

而且看match函数的前两项看得出来，谁跟谁匹配，实际是进行了两次匹配，还有两次是反向匹配，一次是当前帧和上一帧的，一次是左右目的
![输入图片说明](https://foruda.gitee.com/images/1672331834813974238/5dbea6de_8668676.png "屏幕截图")


既然如此，我觉得，光流，是否做两次跟踪就可以了呢？要么还是做三次吧。。算了，先做两次跟踪。


我现在发现不光lineID要更新，keylsd也要更新，灭点检测的函数输入也有lsd的
![输入图片说明](https://foruda.gitee.com/images/1672378285002093054/a4b52000_8668676.png "屏幕截图")


灭点检测只对左目的图像做了检测，那讲道理我跟踪了左目就可以让程序跑下去了呀。
![输入图片说明](https://foruda.gitee.com/images/1672378421557257444/0429578a_8668676.png "屏幕截图")
RTPL-VIO光流跟踪完之后也是更新一个线类型(LS类型)以及一个lineID
https://gitee.com/maxibooksiyi/Real-Time-PL-VIO/blob/maxi_add_comment/feature_tracker/src/linefeature_tracker.cpp
![输入图片说明](https://foruda.gitee.com/images/1672379100917045042/1f84db58_8668676.png "屏幕截图")
PL-VIO光流跟踪完之后也是更新一个线类型(Line类型)以及一个lineID
https://gitee.com/maxibooksiyi/PL-VIO-Learning/blob/master/linefeature_tracker.cpp
![输入图片说明](https://foruda.gitee.com/images/1672378985640591633/6e75e645_8668676.png "屏幕截图")

更新线类型应该对新检测到的线去添加。
![输入图片说明](https://foruda.gitee.com/images/1672379805265566455/3c926d40_8668676.png "屏幕截图")

每张图片最开始会进行一次线段检测，检测完， forwframe_->keylsd 里面就应该有值了，再继而计算LBD，再跟踪的时候再次更新 forwframe_->keylsd ，应该是这次是只让 forwframe_->keylsd 里面存跟踪上的线，不是所有检测到的线都存了，可能是这个意思。
![输入图片说明](https://foruda.gitee.com/images/1672383546399086199/5ca2ad7b_8668676.png "屏幕截图")

这块就可以说明了对每个图像进行LSD检测后， forwframe_->keylsd 里面就有值了。每一幅图像里面的keyline的vector更新了,lineID的vector也更新那是自然啊。
![输入图片说明](https://foruda.gitee.com/images/1672383778173972139/596f6864_8668676.png "屏幕截图")
这个FrameLines类就是存放一幅图像里面的所有的线的嘛！！！！！！这么去理解好理解了
forwframe_->keylsd 就是最新一幅图像里的。
![输入图片说明](https://foruda.gitee.com/images/1672384027908022849/9d67c291_8668676.png "屏幕截图")

就是你时刻要维护好当前图像里的所有线的keyline和lineID,你现在回看FrameLines里的变量，确实最主要的可能就是这两个了。

所以你特征匹配的时候也是要维护好这两个。后面灭点检测也是读取keyline去做灭点检测的。

维护好当前帧，和上一帧，以及左右目的FrameLines。这就好像找到后端里面的核心数据结构，featuremanager一样。


当然FrameLines里的描述子这个变量也重要

所以你回看readImage函数，从线段提取到计算描述子到匹配，是不是都在维护这个FrameLines这个数据结构，而且主要就那三个量。

所以我改代码是不是只要保证对应数据结构里面是有值的，就行，就可以保证程序包括后面的灭点检测正常运行下去。


实际运行的时候，这句话都没有打印出来，说明在上面光流跟踪匹配的代码里面就运行出现了报错。
![输入图片说明](https://foruda.gitee.com/images/1672392416585111377/a3a33527_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1672392490373216531/ee339914_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1672392534087238848/c40e402b_8668676.png "屏幕截图")

我加了终端打印，目前可以找到报错的位置
![输入图片说明](https://foruda.gitee.com/images/1672393233211075921/1241924c_8668676.png "屏幕截图")

我继续加终端打印，又进一步定位到这里
![](https://foruda.gitee.com/images/1672394265858626826/2270d40e_8668676.png "屏幕截图")

再对比下RTPL-VIO源代码，确实我之前lineID都没有赋值的！！！！！
https://gitee.com/maxibooksiyi/Real-Time-PL-VIO/blob/maxi_add_comment/feature_tracker/src/linefeature_tracker.cpp
![输入图片说明](https://foruda.gitee.com/images/1672394364804132432/eddbf9cc_8668676.png "屏幕截图")


![输入图片说明](https://foruda.gitee.com/images/1672399772488967629/3c782bd6_8668676.png "屏幕截图")


把keyls转keylsd加上后，keylsd里面有值，再运行后面灭点检测也检测出来了，虽然挂掉了也最后，但是还是相比于之前前进了的。
![输入图片说明](https://foruda.gitee.com/images/1672400308164329868/05c81c46_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1672400389093663574/bcaae429_8668676.png "屏幕截图")

是在这里挂的，因为我现在还没有加上右目的检测
![输入图片说明](https://foruda.gitee.com/images/1672400459138576246/9dd69552_8668676.png "屏幕截图")

我把这几行注释掉，不再访问那个反向匹配的ID，因为我把原本的SLC-VIO注释掉了嘛，在运行就可以了
![输入图片说明](https://foruda.gitee.com/images/1672404327691144323/2d195d63_8668676.png "屏幕截图")

然后进行到第二帧这回是到光流那里报错了应该。
![输入图片说明](https://foruda.gitee.com/images/1672404413595174878/ce70e3fc_8668676.png "屏幕截图")

我把这里这几处原本我改为了forwframe_   现在改回到curframe_，因为原本RTPL-VIO代码里就是curframe_，原本代码是第二帧才开始光流检测，第二帧一开始不是进行EDline线段检测所以，当前帧里面没有线段端点所以会报错，既然我现在较为原本地移植RTPL-VIO的前端了，就再改回一致，之前是单纯的就移植个光流跟踪函数过来。
![输入图片说明](https://foruda.gitee.com/images/1672404853959119170/09541ba7_8668676.png "屏幕截图")

刚刚把MH_01完整跑完了！！！！！！！！！！！！！！！！！！！！！
![输入图片说明](https://foruda.gitee.com/images/1672404806854399785/d76cda2c_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1672405359061992831/82d0a6c6_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1672405368582893360/e730b91c_8668676.png "屏幕截图")

虽然目前没有右目的，但是确实完整跑完了！！！！！！！而且感觉似乎是比之前运行速度快些，是不是光流快了些。
看来我那么大段注释掉SLC-VIO的匹配还是过得去的啊。

https://gitee.com/maxibooksiyi/slc-vio_ws/commit/f13276985c3bd5a4e01b93741cec29f2e8ba25dc
![输入图片说明](https://foruda.gitee.com/images/1672409255973323971/af8d1fa1_8668676.png "屏幕截图")

双目的问题，你终究还是得解决一下的。


这样的前端，就相对而言对得起一篇论文了。


没有右目，灭点检测没有受影响，可能是因为，灭点检测只检测了左目图像

这个的匹配图是光流跟踪代码给出来的，不是SLC-VIO的那个了，SLC-VIO的匹配图估计跟着匹配代码一起注释掉了，原本的那个匹配图是黑白的。
所以这里显示的匹配关系实际是上下帧之间的，不是左右目的，当然自己可以再加个左右目的。
![](https://foruda.gitee.com/images/1672411841930740126/e64a42db_8668676.png "屏幕截图")


可以把右目的图像当成下一帧图像一样处理，这样代码差不多，就是变量名改改。line_ID也不乱。

再看看，发现问题了，右目图像没有检测出线段，结构线，灭点。
![输入图片说明](https://foruda.gitee.com/images/1672413019353369573/4f7c94f8_8668676.png "屏幕截图")

我在代码里面临时这样弄，给forwframe_->lineID_right和forwframe_->keylsd_right.赋值，只是赋的左目的值，这样再跑右目图像里面就有结构线了，只是和实际图像有序诶对不上
![输入图片说明](https://foruda.gitee.com/images/1672414177554583524/4b501023_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1672414161316068887/b0e58208_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1672414268071258993/3e47c9de_8668676.png "屏幕截图")


不过看效果上下帧的跟踪匹配感觉还是挺好的呀。


我初步加上左目对右目的光流跟踪，似乎都没有跟上，不知道是不是我代码的问题...还是双目视差太大，太大也不应该一个都没有呀....
![](https://foruda.gitee.com/images/1672419545478848283/38ecb20c_8668676.png "屏幕截图")

还有对于左右目的匹配，这个阈值是不是需要改大一些
![输入图片说明](https://foruda.gitee.com/images/1672461519607402691/17ece2af_8668676.png "屏幕截图")


再改了几个变量之后，现在实现左目到右目的光流跟踪了，关键是改了这个变量，从forwframe_->keyls_right.size()改为forwframe_->keyls.size()，因为要知道那个时候forwframe_->keyls_right.size()是没有值的，所以造成之前跑的右目图根本没有检测出线段。也没有匹配，最后是改了这个变量就好了。当然前面也改了不少变量，但是这个不改，右目图的线段检测是出不来的。
![](https://foruda.gitee.com/images/1672464562449368970/ac7b9b54_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1672464547773405589/3b92e7af_8668676.png "屏幕截图")



然后跑的时候这些话题是有值的，可以尝试录包给后端跑跑看看。
![输入图片说明](https://foruda.gitee.com/images/1672473060798082731/3875ae74_8668676.png "屏幕截图")

录了一个包，似乎线数比之前的少
![输入图片说明](https://foruda.gitee.com/images/1672473920728056750/dadbe32a_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1672473932868741628/a18d9b3c_8668676.png "屏幕截图")



拿着录的包再去跑后端，报错挂掉了
![输入图片说明](https://foruda.gitee.com/images/1672474359503182152/d5db15ac_8668676.png "屏幕截图")
rviz有点零星的显示，摄像头朝向也不太对。
![输入图片说明](https://foruda.gitee.com/images/1672474393970709538/485e5cf9_8668676.png "屏幕截图")

会不会因为这个挂掉的
![](https://foruda.gitee.com/images/1672474449464290922/064dee16_8668676.png "屏幕截图")

我改成从第四十秒处开始还是不行
![输入图片说明](https://foruda.gitee.com/images/1672474606900647475/f35b575e_8668676.png "屏幕截图")

改为从第50秒开始跑，跑起来了
![输入图片说明](https://foruda.gitee.com/images/1672475203388901047/b4b9c5fa_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1672475222573947499/d647302e_8668676.png "屏幕截图")
![](https://foruda.gitee.com/images/1672475237039069191/e4f73359_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1672475247974161729/1da57200_8668676.png "屏幕截图")
跑了一段时间后位姿有些飘了
![输入图片说明](https://foruda.gitee.com/images/1672475255470377485/612fb5aa_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1672475280548700930/ed5b0a9f_8668676.png "屏幕截图")
飘了一段时间后它自己又稳定住了
![输入图片说明](https://foruda.gitee.com/images/1672475287572996521/cee3081f_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1672475322919706379/e817af09_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1672475326385543298/4d55359f_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1672475335671936064/547c96f3_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1672475353840117346/7b02ca71_8668676.png "屏幕截图")


感觉光流匹配得确实没有特征点好啊，怪不得ORBSLAM精度高啊。

至少还能跑起来，就是右目的图像没有线段结构线。估计实际跑的单目IMU。


问题是不是可能出在lineID赋值这块，对右目的lineID_right的赋值。


似乎需要那种左右目匹配的线
![](https://foruda.gitee.com/images/1672490775380883555/f667a422_8668676.png "屏幕截图")

vins-fusion前端代码里搜了下calcOpticalFlowPyrLK，似乎只有两种光流跟踪，上一帧到这一帧的和左目到右目的（当然还有个右目到左目的反向验证）
https://gitee.com/maxibooksiyi/VINS-Fusion/blob/master/vins_estimator/src/featureTracker/feature_tracker.cpp
![输入图片说明](https://foruda.gitee.com/images/1672490833030759647/a5719132_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1672490704819236826/c4ba5196_8668676.png "屏幕截图")



我从显示端着手排查一下，Check right这个图像上面没有画出线，说明这里的pt1 pt2没有值
![输入图片说明](https://foruda.gitee.com/images/1672492772469815048/c8c73bfb_8668676.png "屏幕截图")
pt1 pt2又来自于last_observe.lineobs_R
![输入图片说明](https://foruda.gitee.com/images/1672492855813307398/df47d4bc_8668676.png "屏幕截图")
last_observe其实是这个，似乎又回到了特征管理器里面。
![输入图片说明](https://foruda.gitee.com/images/1672493615863746745/0e562bff_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1672495091231254612/d6cd8938_8668676.png "屏幕截图")

可以看到这里把读取到的装载进去
![输入图片说明](https://foruda.gitee.com/images/1672495251615682172/5a834850_8668676.png "屏幕截图")
那我们可以看看终端打印这里有没有值
![](https://foruda.gitee.com/images/1672495304457247991/96e6c9f0_8668676.png "屏幕截图")


感觉大概率就是line_feature这端当初发话题就没有发出来，你看后端就是拿到端点直接显示的，没有显示说明没有拿到端点。那些端点值应该都是bag包里面读取出来的。

人家就是可视化显示接收到的线特征，没有说明没有接收到，估计是前端没有发出来。
![输入图片说明](https://foruda.gitee.com/images/1672496681788839945/5ff69960_8668676.png "屏幕截图")

查看一下录包里的话题不就清楚了


![输入图片说明](https://foruda.gitee.com/images/1672499363282243814/a65f2bb9_8668676.png "屏幕截图")

第一组这里估计是lineID
![输入图片说明](https://foruda.gitee.com/images/1672499510134158846/86d45765_8668676.png "屏幕截图")

下面有不少赋值为-99的，代码里说了，-99代表没有右目观测
但是也不是全部都是-99呀，
![输入图片说明](https://foruda.gitee.com/images/1672499578908371502/d47444eb_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1672499662810596329/9d865fbc_8668676.png "屏幕截图")
话题里面7行value正好和这起个对应！！！！！第一个是ID，第二三是灭点坐标，四五六七是点线其实点坐标的xy。
![输入图片说明](https://foruda.gitee.com/images/1672500381249373337/2bd7915e_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1672500552833533285/b03898bc_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1672500566622672316/25bfe278_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1672500579853873821/f16ee836_8668676.png "屏幕截图")

点云话题里的points,我怀疑是不是所有检测到的灭点的坐标。

我看话题里面基本右目观测线段都是有的呀。并不是全部都是-99
![](https://foruda.gitee.com/images/1672500741340556013/315a3166_8668676.png "屏幕截图")



跨年啦，2023年啦
![](https://foruda.gitee.com/images/1672502536742900931/b36fcce6_8668676.png "屏幕截图")

后端在读取这些话题的bag包的时候，就会把里面的点提取出来，放到一个数据结构里面
![输入图片说明](https://foruda.gitee.com/images/1672502924701858247/e34b3ca7_8668676.png "屏幕截图")
这也印证了话题前面的points确实是灭点坐标
![输入图片说明](https://foruda.gitee.com/images/1672502985977825843/9497097d_8668676.png "屏幕截图")


那说明前端把点发给后端了呀

一次性读取存到line_1_Buf line_2_Buf line_3_Buf里
![输入图片说明](https://foruda.gitee.com/images/1672504400527003551/7ee630dd_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1672504413699222233/dfc50993_8668676.png "屏幕截图")
再要用这些线的时候，line_1_Buf line_2_Buf line_3_Buf依次弹出来，一次循环提取一组线特征，然后后面传入processImage函数，一次循环传一次，直到提取完成，这就保证从bag包一次性提取出来的线特征可以一词随着图像处理完
![输入图片说明](https://foruda.gitee.com/images/1672504344767570516/db8065c5_8668676.png "屏幕截图")

我们就这么依次排查数据流，看看数据到底在哪里断了。

在processImage函数里面，就有对线的可视化，弹出的那些图像就是在这里写的。
![输入图片说明](https://foruda.gitee.com/images/1672505027135711473/894aa44f_8668676.png "屏幕截图")

我把这个判断条件注释掉看看，看看是不是这个导致右目图像的线没有画出来，注释掉了运行起来右目还是没有线，看来不是这个原因。
![](https://foruda.gitee.com/images/1672542215864228750/30c04752_8668676.png "屏幕截图")

我加了终端打印发现那块代码根本没有运行，是不是因为这个if(0)的原因，我改为if(1)看看
![](https://foruda.gitee.com/images/1672543829490178740/4a8d7834_8668676.png "屏幕截图")

现在有线显示了，右目也有了，但只是线段，没有结构线延长线的显示，但是这个至少说明我右目的点是传给后端了的
![输入图片说明](https://foruda.gitee.com/images/1672543981659185256/b98f08b4_8668676.png "屏幕截图")
![](https://foruda.gitee.com/images/1672544032054938468/7e3e3417_8668676.png "屏幕截图")

我看了下之前跑SLC-VIO的录屏，本身只有两个窗口弹出，只有一个left，没有right的，是不是原本就是这样的。
![输入图片说明](https://foruda.gitee.com/images/1672544566705100610/9f60d48f_8668676.png "屏幕截图")


是不是我后来把什么注释去掉了导致右目显示出来了？
确实我回看了下原始我没有改动过的SLC-VIO的代码  Check right图像的显示确实是注释掉的！！！！！！现在也可以理解作者为什么注释掉了，因为确实没什么显示！！！！！！应该是原本就是如此！！！！！看来折腾了一点，发现原来没错，也怪不得前面显示线段和ID那里是if(0)，当然这里if(0)也导致左目的线段和ID不显示了，我觉得可以加上来显示
原始的LSC-VIO的显示就显示个原图像和左目图像，应该是它在前端的时候只对左目进行了灭点检测。
https://gitee.com/maxibooksiyi/slc-vio_ws/blob/80bb267f05bdc8d79d3c19c15d0bda49a1a06500/VINS-Fusion/structural_vio/src/estimator/estimator.cpp
![输入图片说明](https://foruda.gitee.com/images/1672545305948650703/b177b93b_8668676.png "屏幕截图")


那现在存在的问题就是开始的时候似乎检测不出曼哈顿世界，我实际看了下话题，确实刚开始的时候结构线非常少，应该可能跟光流跟踪，近处视差大跟得不好有关系。

我暂时把线段和ID的显示加上把，方便调试，后面万一不想用了就去这里把if(0)前的注释符去掉吧。
![](https://foruda.gitee.com/images/1672549912444910218/60a3bd7e_8668676.png "屏幕截图")


把V1_01完整跑完了，前端后端都完整跑完了，可能没有MH数据集那样刚开始那些木板的影响。所以一开始就能正常运行
而且全程轨迹没有飘。
![输入图片说明](https://foruda.gitee.com/images/1672551284390850246/e4a24b26_8668676.png "屏幕截图")
感觉线条比之前多些啊
![输入图片说明](https://foruda.gitee.com/images/1672551321749514471/47186550_8668676.png "屏幕截图")

RMSE出来了是14厘米，虽然比之前大了，但是能完整跑完已经感觉很不错了
![输入图片说明](https://foruda.gitee.com/images/1672552697351731840/60806563_8668676.png "屏幕截图")



每次差不多连着一个星期多点或十天左右是可以做出一些东西的，前面的准备中期，还有加共面线残差，到这次改前端，都差不多是这样。希望下次花个十天把它改为可以在线跑的呗！！！之前准备中期的时候也意识到了，两个星期可以前进这么多，要是真有一两个月的时间，那就非常....之前周末弄进度太慢了。