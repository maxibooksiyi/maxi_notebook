SLC-VIO的作者是写了线的边缘化部分的
https://gitee.com/maxibooksiyi/slc-vio_ws/blob/master/VINS-Fusion/structural_vio/src/estimator/estimator.cpp
![输入图片说明](https://foruda.gitee.com/images/1671360018217870430/196a744a_8668676.png "屏幕截图")


边缘化这块我感觉你还没有完全弄清楚。

包括就算原本vins的边缘化。


这块代码好好研究一下，似乎直接像原本的边缘化优化里面添加线相关的残差块了啊。没有什么复杂操作。
![输入图片说明](https://foruda.gitee.com/images/1675830157073860220/f9ec59a1_8668676.png "屏幕截图")
添加的是点线距离重投影误差？
![输入图片说明](https://foruda.gitee.com/images/1675830409463688705/932cc05f_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1675830995720118095/7b61cf00_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1675831041451596337/8c2cac91_8668676.png "屏幕截图")

PL-VIO里面边缘化部分的代码里面也有线特征的边缘化
https://gitee.com/maxibooksiyi/PL-VIO/blob/master/vins_estimator/src/estimator.cpp
![输入图片说明](https://foruda.gitee.com/images/1675831335188265024/3c2209f1_8668676.png "屏幕截图")

你看看marge里面点的残差也是添加的重投影的，应该是模仿点这么写的。所以你需要再好好弄清楚marg里残差项怎么弄的是，你还没有完全弄清楚。
https://gitee.com/maxibooksiyi/PL-VIO/blob/master/vins_estimator/src/estimator.cpp
![输入图片说明](https://foruda.gitee.com/images/1675872140520748039/99824e70_8668676.png "屏幕截图")

你看普通的vins的marginalization也是有这些残差项添加的，你好好理解一下。
https://gitee.com/maxibooksiyi/VINS-Fusion/blob/master/vins_estimator/src/estimator/estimator.cpp
![输入图片说明](https://foruda.gitee.com/images/1675874451100424664/fb8c773b_8668676.png "屏幕截图")

可以看下带有注释版本的vins
https://gitee.com/maxibooksiyi/VINS-Mono-noted/blob/master/vins_estimator/src/estimator.cpp

似乎PL-VIO里的注释已经比较详细了
https://gitee.com/maxibooksiyi/PL-VIO/blob/master/vins_estimator/src/estimator.cpp
![输入图片说明](https://foruda.gitee.com/images/1675875309448824915/5ecead17_8668676.png "屏幕截图")