
## 前端

前端是基于PL-VIO的前端改的，大体风格跟vins-mono差不多，前端实际做的事情是，LSD线段检测，LBD描述子计算，线段描述子匹配，灭点检测，分出三个方向的结构线段并以三个线特征话题的形式发出，给后端订阅，PNP 三角化都放在了后端（vins也是这样，注意这和普通传统的SLAM前端定义不同）。

### 前端代码结构图
![输入图片说明](https://foruda.gitee.com/images/1672565313851119619/18c8fa4e_8668676.png "屏幕截图")

前端的核心数据结构在 linefeature_tracker.h里
Line类是存储一根线的信息，FrameLines类是存储一帧里面所有特征线的信息(最关键的有lineID keyline 描述子)，LineFeatureTracker是存放前端进行跟踪匹配的时候所需要的所有帧的信息(一般是上一帧和当前帧)


前端的readImage函数其实就是标准的三部分组成，LSD线段检测，LBD描述子计算，线段描述子匹配！！！！！！（其实LSD线段检测，LBD描述子计算部分就是直接用的PL-VIO的，匹配部分因为是双目了，所以得改动下，大部分代码是匹配的代码）
作者在匹配里面用到的反向匹配也是一种基本操作，vins里面光流跟踪的时候也有反向验证。

LBD的全称是line binary descriptor，就是线段二进制描述符
LSD检测后会生成对应线段的keyline类型信息，LBD计算函数就根据keyline类型里面的信息计算出对应的LBD。
下面是LBD的计算函数，计算出的LBD是放在函数第三个参数里面也就是mLdesc和mLdesc_right里面，最后会存放在FrameLines类型的描述子的项里面。
https://gitee.com/maxibooksiyi/slc-vio_ws/blob/master/line_feature/line_feature_tracker/src/linefeature_tracker.cpp
![输入图片说明](https://foruda.gitee.com/images/1672566770867861317/c256dc4a_8668676.png "屏幕截图")

opencv的keyline数据结构（SLC-VIO也是延续的PL-VIO继续用这个）
![输入图片说明](https://foruda.gitee.com/images/1672558346204517432/99ff87fe_8668676.png "屏幕截图")


前端和后端的通信是仿照vins-mono，前端给后端发点云话题实现的
下图是vins-mono发的点云话题的内容结构
![输入图片说明](https://foruda.gitee.com/images/1672503269937711218/869b5caf_8668676.png "屏幕截图")

话题里面7行value正好和这起个对应！！！！！第一个是ID，第二三是灭点坐标，四五六七是点线其实点坐标的xy。
有不少赋值为-99的，代码里说了，-99代表没有右目观测
![输入图片说明](https://foruda.gitee.com/images/1672500381249373337/2bd7915e_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1672500552833533285/b03898bc_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1672500566622672316/25bfe278_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1672500579853873821/f16ee836_8668676.png "屏幕截图")

点云话题里的points,我怀疑是不是所有检测到的灭点的坐标。

这也印证了话题前面的points确实是灭点坐标
![输入图片说明](https://foruda.gitee.com/images/1672502985977825843/9497097d_8668676.png "屏幕截图")


后端在读取这些话题的bag包的时候，就会把里面的点提取出来，放到一个数据结构里面
![输入图片说明](https://foruda.gitee.com/images/1672502924701858247/e34b3ca7_8668676.png "屏幕截图")


##### 灭点检测函数
灭点检测函数的输入主要就是图像以及对应线段的keyline类型(LSD检测结果)
https://gitee.com/maxibooksiyi/slc-vio_ws/blob/master/line_feature/line_feature_tracker/src/vanishing_point/vanishing_point_detect.h
![输入图片说明](https://foruda.gitee.com/images/1672566248044851196/6a900857_8668676.png "屏幕截图")
灭点检测函数就调用了一次
![输入图片说明](https://foruda.gitee.com/images/1672566078112256411/c7c779f8_8668676.png "屏幕截图")


## 后端

### 后端代码结构图
![输入图片说明](https://foruda.gitee.com/images/1672565419939317707/5b3dd421_8668676.png "屏幕截图")

后端的核心是在维护  特征管理器这个核心数据结构

可以在特征管理器里面获得滑窗内所有特征点 特征点 在各个坐标系下的坐标