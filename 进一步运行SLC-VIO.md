进一步运行SLC-VIO

下一步是不是真正录包跑vins了，录包应该是录那三个话题。

https://gitee.com/maxibooksiyi/Notes/blob/master/catkin_make_m/VINS-Fusion/structural_vio/src/rosNodeTest.cpp
![输入图片说明](https://foruda.gitee.com/images/1665414783309501150/892f356b_8668676.png "屏幕截图")

https://blog.csdn.net/QLeelq/article/details/123201294
![输入图片说明](https://foruda.gitee.com/images/1665416549473883526/0aa4c862_8668676.png "屏幕截图")
https://blog.csdn.net/The_Dream_Runner/article/details/106922495
![输入图片说明](https://foruda.gitee.com/images/1665416961295206363/efb56808_8668676.png "屏幕截图")


```
rosbag record -O MH_01_easy_line.bag /linefeature_tracker/linefeature_1 /linefeature_tracker/linefeature_2 /linefeature_tracker/linefeature_3
``` 


![输入图片说明](https://foruda.gitee.com/images/1665421003448365069/3b06b254_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1665420664669469377/3b58cbb0_8668676.png "屏幕截图")

我起了这个launch 
![输入图片说明](https://foruda.gitee.com/images/1665422280330830865/fd6c9231_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1665422261342920637/9225390f_8668676.png "屏幕截图")

是有一处读取的bag包名没有写对，改过来后跑起来了。
![输入图片说明](https://foruda.gitee.com/images/1665422931260660814/d613c1ef_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1665422971840626338/dc442569_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1665423069106447502/1c1e79f3_8668676.png "屏幕截图")


我看这里似乎就是有个CPU突然蹿得很高，然后就卡死了。
![输入图片说明](https://foruda.gitee.com/images/1665456378292386274/48868e0b_8668676.png "屏幕截图")

可能操作系统给它卡掉了。

每次都是卡在同一处
![输入图片说明](https://foruda.gitee.com/images/1665458129250127983/28f0aa67_8668676.png "屏幕截图")

前面正常的情况是这样
![输入图片说明](https://foruda.gitee.com/images/1665458193070192225/caa49a01_8668676.png "屏幕截图")
https://gitee.com/maxibooksiyi/Notes/blob/master/catkin_make_m/VINS-Fusion/structural_vio/src/estimator/estimator.cpp
![输入图片说明](https://foruda.gitee.com/images/1665459217022106312/e2c6e1e9_8668676.png "屏幕截图")