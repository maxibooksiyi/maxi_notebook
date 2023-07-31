非常简单的mono-vo之前跑过

效果不好，现在回想有没有可能是标定参数没有给对？
![输入图片说明](https://foruda.gitee.com/images/1690772034598114984/394332ea_8668676.png "屏幕截图")

相机内参这块改下得
https://gitee.com/maxibooksiyi/ros_mono_vo/blob/master/src/mono_vo.cpp
![输入图片说明](https://foruda.gitee.com/images/1690772517044515744/99bdd733_8668676.png "屏幕截图")
里面的focal_length 是什么意思？

![输入图片说明](https://foruda.gitee.com/images/1690773015249885276/f2359448_8668676.png "屏幕截图")

我看它跑KIITI数据集还是不错的

这几个参数的含义感觉还是有必要弄懂的
https://gitee.com/maxibooksiyi/mono-vo/blob/master/src/visodo.cpp
![输入图片说明](https://foruda.gitee.com/images/1690773600495957810/076ffe34_8668676.png "屏幕截图")
https://www.likecs.com/ask-1143456.html
![输入图片说明](https://foruda.gitee.com/images/1690774770193731222/0b2f0023_8668676.png "屏幕截图")
视觉SLAM十四讲里面也是用的这种形式，而且给出了那两个相机内参参数的说明
![输入图片说明](https://foruda.gitee.com/images/1690775664251089520/9f23e1ad_8668676.png "屏幕截图")

已知相机内参似乎可以这么填
https://blog.csdn.net/qq_38204686/article/details/115018686
![输入图片说明](https://foruda.gitee.com/images/1690776139445775752/fb0064e8_8668676.png "屏幕截图")

终于看到一个给相机内参矩阵K赋值的示例代码了
https://stackoom.com/cn_en/question/3gcX4
![输入图片说明](https://foruda.gitee.com/images/1690776354130206857/3e8f85a6_8668676.png "屏幕截图")

插了下是有多种用法，我不如改为直接给相机内参矩阵的用法


![输入图片说明](https://foruda.gitee.com/images/1690776573985797856/edfb784c_8668676.png "屏幕截图")

终于可以确切找到一个相机矩阵的赋值了，就参考这里的！！！！！
https://blog.csdn.net/weixin_48592526/article/details/120393764
![输入图片说明](https://foruda.gitee.com/images/1690776830174080469/a00e0d5d_8668676.png "屏幕截图")

如果是填f和pp的话，f是不是填fx或者fy就行了，因为两个一般值基本一样？
然后pp两个数填相机内参矩阵里的cx和cy？
实际也是f和pp从内参矩阵K里面9个值取的，f取的第一个，pp取的第三个和第六个，那不久是fx和cx cy么
https://gitee.com/maxibooksiyi/ros_mono_vo-1/blob/main/src/mono_odom.cpp
![输入图片说明](https://foruda.gitee.com/images/1690783194883320647/d6042ee0_8668676.png "屏幕截图")



camera info话题里面就会由有内参矩阵K
![输入图片说明](https://foruda.gitee.com/images/1690783872143185939/dca0343e_8668676.png "屏幕截图")


确认了它读取的内参是OK的，基于D435i的RGB图跑了一遍，感觉还是一般
![输入图片说明](https://foruda.gitee.com/images/1690785306296343413/8019f6f7_8668676.png "屏幕截图")

我又换为D435i相机的灰度图试了下
绕办公桌走了一圈
感觉单纯走直线，或者转弯部分还行，就是转弯角度可能还是有些不太完全对。
![输入图片说明](https://foruda.gitee.com/images/1690786267645998093/7143f762_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1690786285858186779/a9602b8c_8668676.png "屏幕截图")

然后因为是没有尺度信息的，所以终端打印的xyz不用强行给个单位。

我感觉你是不是可以把它改为双目的呢？加上三角化和PNP嘛是不是呢？

github也有很多别人写的简单的双目VO
![输入图片说明](https://foruda.gitee.com/images/1690787449020174988/09a9dad4_8668676.png "屏幕截图")

或者改为特征点匹配的方式是不是好一点？

再绕桌子走了一圈，大体看得出是个椭圆的，就是Z轴上漂移比较大。不然轨迹是回得来的！！！！！你单纯从xy层面看，走直线和拐歪都挺好的！！！！！完全依靠对极几何约束。
而且基本都是拐弯的时候高度出现问题，这点上和SVO有点相似。毕竟视觉里程计，累计误差嘛，越来越大。
![输入图片说明](https://foruda.gitee.com/images/1690799595284192557/cecdc8c2_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1690799617428843749/dba64a60_8668676.png "屏幕截图")

这个真值我估计没下
https://www.cvlibs.net/datasets/kitti/eval_odometry.php
![输入图片说明](https://foruda.gitee.com/images/1690808416021397685/2fc5ceef_8668676.png "屏幕截图")

以前官方陈列的KITTI数据集和现在的目录似乎还不太一样
![输入图片说明](https://foruda.gitee.com/images/1690809365983889181/7a3653b7_8668676.png "屏幕截图")

我下下来了，00.txt确实在这里面，我注册了才下到的，KITTI注册的邮箱是1372740910@qq.com  密码是1372740910
![输入图片说明](https://foruda.gitee.com/images/1690810767981827670/0c16d6f4_8668676.png "屏幕截图")

不过从理论上来看，对极几何本身就对纯旋转情形不太适应对吧。