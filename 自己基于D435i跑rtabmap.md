
![输入图片说明](https://foruda.gitee.com/images/1689908058579133009/e65fc12d_8668676.png "屏幕截图")



然后我二进制装了下
sudo apt-get install ros-noetic-rtabmap ros-noetic-rtabmap-ros

roslaunch realsense2_camera rs_rtabmap.launch
终端报红找不到t265
![输入图片说明](https://foruda.gitee.com/images/1689908265357199295/69a4ed8a_8668676.png "屏幕截图")
它这rtabmap需要配合T265一起！！！！！


我拿这个单靠一个D435i跑成了
https://blog.csdn.net/rosfreshman/article/details/116404077?spm=1001.2101.3001.6650.17&utm_medium=distribute.pc_relevant.none-task-blog-2%7Edefault%7EBlogCommendFromBaidu%7ERate-17-116404077-blog-127528855.235%5Ev38%5Epc_relevant_sort_base1&depth_1-utm_source=distribute.pc_relevant.none-task-blog-2%7Edefault%7EBlogCommendFromBaidu%7ERate-17-116404077-blog-127528855.235%5Ev38%5Epc_relevant_sort_base1&utm_relevant_index=21
![输入图片说明](https://foruda.gitee.com/images/1689913162521894498/4b864c70_8668676.png "屏幕截图")

roslaunch realsense2_camera opensource_tracking.launch
![](https://foruda.gitee.com/images/1689913208036766644/944a74b1_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1689913299078781159/10e7defc_8668676.png "屏幕截图")
这个确实本质还是rtabmap，可能我之前二进制安装了rtabmap所以这里不用再装了
![输入图片说明](https://foruda.gitee.com/images/1689913368110613003/31d0e51b_8668676.png "屏幕截图")

这是在Orin NX上跑opensource_tracking.launch时的CPU占用情况
![输入图片说明](https://foruda.gitee.com/images/1689913496363796655/194da987_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1689913658953111591/6393818d_8668676.png "屏幕截图")
rtabmap是有输出位姿的，还是没有怎么飘或者发散的
![输入图片说明](https://foruda.gitee.com/images/1689913727696137975/b9152dcd_8668676.png "屏幕截图")

这样不依赖于T265，是真正的rtabmap
看来RTABmap满足增量建图需求，有没有GPU加速的RTABMAP
http://blog.75271.com/43856.html
![输入图片说明](https://foruda.gitee.com/images/1689914137103353309/d3f46050_8668676.png "屏幕截图")

甚至还有在nano上装跑rtabmap的
![输入图片说明](https://foruda.gitee.com/images/1689914282018155945/092006dc_8668676.png "屏幕截图")

rtabmap地图似乎自动保存到~/.ros/rtabmap.db里面就可以了
![输入图片说明](https://foruda.gitee.com/images/1689915052313546783/138b35a3_8668676.png "屏幕截图")
我看rtabmap.db里面是是刚创建的。说明确实可以保存
![输入图片说明](https://foruda.gitee.com/images/1689915200842709481/a1cf8b33_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1689915357554578693/d1bcae9f_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1689915403049134926/3221e510_8668676.png "屏幕截图")

确实可以用rtabmap-databaseViewer ~/.ros/rtabmap.db这个命令查看
![输入图片说明](https://foruda.gitee.com/images/1689915477931125331/d6214555_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1689915507748055484/bbd368a7_8668676.png "屏幕截图")

时间放长了就卡住了我感觉可能是Orin NX的内存撑不住了。


![输入图片说明](https://foruda.gitee.com/images/1689918468932451108/abca3890_8668676.png "屏幕截图")

看这里rtabmap是可以输出八叉树地图的，可以输出二维栅格地图的。进一步说明这些地图是通的。
https://blog.csdn.net/qq_15536485/article/details/121783692?spm=1001.2101.3001.6650.16&utm_medium=distribute.pc_relevant.none-task-blog-2%7Edefault%7EBlogCommendFromBaidu%7ERate-16-121783692-blog-116404077.235%5Ev38%5Epc_relevant_sort_base1&depth_1-utm_source=distribute.pc_relevant.none-task-blog-2%7Edefault%7EBlogCommendFromBaidu%7ERate-16-121783692-blog-116404077.235%5Ev38%5Epc_relevant_sort_base1&utm_relevant_index=26
![输入图片说明](https://foruda.gitee.com/images/1689919375013207792/c756c781_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1689919511334739066/477fde2b_8668676.png "屏幕截图")