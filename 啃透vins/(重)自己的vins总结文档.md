![输入图片说明](https://foruda.gitee.com/images/1672050827577896645/6894b854_8668676.png "屏幕截图")
如图所示，第一部分是Measuremen Preprocessing：观测值数据预处理，包含图像数据跟踪IMU数据预积分；第二部分是Initialization：初始化，包含单纯的视觉初始化和视觉惯性联合初始化；第三部分Local Visual-Inertia BA and Relocalization：局部BA联合优化和重定位，包含一个基于滑动窗口的BA优化模型；第四部分Global Pose Graph Optimization：全局图优化，只对全局的位姿进行优化；第五部分Loop detection：回环检测。

## 1 前端
vins的前端只是起到特征点的检测和跟踪的作用(所以也就叫featureTracker),没有算pnp，和传图SLAM对前端的定义稍微有些区别。vins-mono的前端就是把提取好的点特征以点云话题的形式发布，给后端订阅，vins-fusion则是直接以数据结构的形式传递，前端和后端不是拆分为两个节点了，但是功能还是一样的，前端只是提取特征点和跟踪特征点或者叫特征点匹配，还没有计算出特征点的位置初值，计算出位置初始给优化进行优化都是放在后端的代码里的。

vins-mono前端发布的点云话题内容是这样的
![输入图片说明](https://foruda.gitee.com/images/1672499397778177481/df647800_8668676.png "屏幕截图")

前端给后端发这些
![输入图片说明](https://foruda.gitee.com/images/1672567473386723902/c753c2a1_8668676.png "屏幕截图")

readImage函数里面进行特征点的提取和光流跟踪


vins-fusion前端代码里搜了下calcOpticalFlowPyrLK，似乎只有两种光流跟踪，上一帧到这一帧的和左目到右目的（当然还有个右目到左目的反向验证）
https://gitee.com/maxibooksiyi/VINS-Fusion/blob/master/vins_estimator/src/featureTracker/feature_tracker.cpp
![输入图片说明](https://foruda.gitee.com/images/1672490833030759647/a5719132_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1672490704819236826/c4ba5196_8668676.png "屏幕截图")
vins-fusion里面双目的时候，左右摄像头图像里特征点的匹配跟踪也还是用的光流！也就是不光上下帧之间的特征点跟踪是用光流，左右目之间的也是靠光流。（在map<int, vector<pair<int, Eigen::Matrix<double, 7, 1>>>> FeatureTracker::trackImage(double _cur_time, const cv::Mat &_img, const cv::Mat &_img1)函数里面）
而且从左目到右目跟一次之后，再反过来右目跟左目一次，应该是反向确认一下。(SLC-VIO里的反向匹配确认可能也是从这学的)
https://gitee.com/maxibooksiyi/VINS-Fusion/blob/master/vins_estimator/src/featureTracker/feature_tracker.cpp
![输入图片说明](https://foruda.gitee.com/images/1672050573733221177/37faeec8_8668676.png "屏幕截图")





## 初始化

![输入图片说明](https://foruda.gitee.com/images/1672567534925217248/23532c7d_8668676.png "屏幕截图")
初始化后，新来一帧图像的位姿计算的逻辑，有IMU的时候就用IMU预积分，没有IMU的时候就通过PNP
我在这篇博文里面有结合代码的详细分析
![输入图片说明](https://foruda.gitee.com/images/1672567138015999766/2ec3a200_8668676.png "屏幕截图")

初始化也可以理解，最开始是没有滑窗的最开始总得现有一些初始位姿才能开始滑窗吧，这个阶段就叫初始化。初始化就是给滑窗优化做好准备，所以可见后端的核心就是维护好这个滑窗优化。如果你是一个SLAM的作者，叫你去写后端的滑窗优化，那就绕不开这些东西对吧。

不知道这里的初始化和他们讲的初始化是不是一个初始化，但是这里的初始化符合我的意思，先把滑窗填满。后来确认了，就是一个初始化，vins的初始化就包含把滑窗填满！！！这是我自己推出来的！！！
https://blog.csdn.net/weixin_43849505/article/details/126424570
![输入图片说明](https://foruda.gitee.com/images/1675865567891556224/7565bbd2_8668676.png "屏幕截图")

从这个IMU的系统图也可以看出初始化和滑窗优化的关系，初始化完成就可以进行滑窗优化了。
![输入图片说明](https://foruda.gitee.com/images/1677435770873719904/4728cf29_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1677435897368259994/660b13ff_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1675865709365306076/243b8e05_8668676.png "屏幕截图")
https://blog.csdn.net/qq_44991021/article/details/124229488
![输入图片说明](https://foruda.gitee.com/images/1675865821692541578/39a8731d_8668676.png "屏幕截图")

solver_flag == NON_LINEAR的时候就是进行滑窗优化了
https://blog.csdn.net/weixin_45626706/article/details/119252843
![输入图片说明](https://foruda.gitee.com/images/1675866635764551912/4cf4e0c2_8668676.png "屏幕截图")



## 2 后端
后端感觉一个核心就是在维护滑窗这个特征管理器。

特征管理器里面几个类之间的关系   FeatureManager   FeaturePerId   FeaturePerFrame
![输入图片说明](https://foruda.gitee.com/images/1683186169683129506/c264dc18_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1683186312604523780/ca12d2dc_8668676.png "屏幕截图")

### 三角化
特征点的位置初值是通过三角化得到的，得到位置初始后，有了初值才能送到后端去优化，当然优化的是逆深度。为什么只优化逆深度而不是优化特征点位置x y z也好理解了，因为另外两个值有观测值了，就是投影点的u和v，这个是观测值不用优化，确实只用优化逆深度就可以了！
![输入图片说明](https://foruda.gitee.com/images/1675840645104326198/9e9c20b8_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1675841031086946830/65caad5e_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1676278237957281211/7a3e0676_8668676.png "屏幕截图")

### 相机重投影误差(这个可以分析得非常透彻)
关键就是一个坐标再不同坐标系之间的层层转换，理解了这个看公式代码就一目了然。
有优化特征点的逆深度，为什么只优化逆深度而不是优化特征点位置x y z也好理解了，因为另外两个值有观测值了，就是投影点的u和v，这个是观测值不用优化，确实只用优化逆深度就可以了！！！！！！现在可以感受到这个参数的意义。确实把三个参数精简到一个参数了，实际确实变量也是一个。
https://zhuanlan.zhihu.com/p/492125536
![输入图片说明](https://foruda.gitee.com/images/1672567703976070872/d3f1a650_8668676.png "屏幕截图")
SLC-VIO的论文里面对vins的重投影解释说明得非常清楚细致
![输入图片说明](https://foruda.gitee.com/images/1676004543279719103/a27b49db_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1676004561751145332/90e13df0_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1676004580648275325/dd92fef1_8668676.png "屏幕截图")

可以配合这里的来看，这两个的误差公式一样，这种符合理解一些，vins结合球面那个就难以理解。
![输入图片说明](https://foruda.gitee.com/images/1676004643410870094/dccb7096_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1676004662624950121/284c6125_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1676004685302324346/c0cb0981_8668676.png "屏幕截图")

关于在不同的vins的资料里面可以看到vins的重投影误差公式有两种，一种和球平面有关，难以理解，一种很好理解符合基本的重投影的原理，是因为vins的代码里面确实就有两种residual计算方法，可以通过宏定义选择。
![输入图片说明](https://foruda.gitee.com/images/1676023440892016566/12db4be3_8668676.png "屏幕截图")
一种重投影误差公式是这种，崔华坤写的vins文档里，马朝伟写的vins-mono详解文档里给的是这个公式
![输入图片说明](https://foruda.gitee.com/images/1676023867398369552/9e48bcec_8668676.png "屏幕截图")
再一种重投影误差公式是这种，这种就符合理解。计算机视觉life的vins课程里面给的文档，SLC-VIO论文里给的是这个公式
![输入图片说明](https://foruda.gitee.com/images/1676023637266313686/7cb57ddc_8668676.png "屏幕截图")

那个进行选择的宏就是选择是用球面相机还是针孔相机的，vins-mono论文里面就是用的鱼眼镜头
![输入图片说明](https://foruda.gitee.com/images/1676024699720784235/6c111c9c_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1676024801666990867/2d30a6cf_8668676.png "屏幕截图")

#### 重投影残差优化变量
重投影残差优化里面优化变量的一个细节注意一下，就是位姿里面姿态部分不是四元数，是对应的李代数
最后一个优化变量是特征点的逆深度
![输入图片说明](https://foruda.gitee.com/images/1676052886033091174/d284bad5_8668676.png "屏幕截图")

#### 相机重投影误差雅可比计算
预备知识：矩阵求导，视觉SLAM十四讲里面有讲
然后我需要说明一点，视觉残差r的维度是2，但是崔华坤以及马朝伟的vins的pdf里面给的视觉残差对优化变量的雅可比矩阵的3乘7等等的，7是某个优化变量的维度，我觉得是错的，vins代码里面都是2乘以7的维度。这个没有自己实际推一下是不会发现的。
![输入图片说明](https://foruda.gitee.com/images/1676085162461805216/393d087c_8668676.png "屏幕截图")
计算步骤看了三个(计算机视觉life的vins课程，3D视觉工坊的vins课程，以及一个知乎文章)似乎都是同样的步骤，先残差r对某三维变量求导，再此变量对其他优化变量求导。
https://zhuanlan.zhihu.com/p/158907147
![输入图片说明](https://foruda.gitee.com/images/1676086114727747052/04e841d2_8668676.png "屏幕截图")
计算机视觉life的vins课程
![输入图片说明](https://foruda.gitee.com/images/1676086147701950693/5c93fd63_8668676.png "屏幕截图")
3D视觉工坊的vins课程
![输入图片说明](https://foruda.gitee.com/images/1676086160354816353/55acb42f_8668676.png "屏幕截图")
![](https://foruda.gitee.com/images/1676086167561047257/bd46ab19_8668676.png "屏幕截图")
再进一步看计算机视觉life的vins课程发现vins代码里面就是按照这个步骤算雅可比的
https://appafc4omci9700.h5.xiaoeknow.com/p/course/video/v_61d3187ee4b05006f9c4b3e6?product_id=term_61809f630fbb4_kdvntH
![输入图片说明](https://foruda.gitee.com/images/1676115338227646320/e0f8ce2c_8668676.png "屏幕截图")




### IMU残差
20230210
SLC-VIO这块也说了这点，现在我是清楚了在使用IMU的时候，相邻两帧在优化前的位姿初值是IMU预积分给的，再来回看这句话，就清楚一些含义了，再结合之前整理的预积分残差项的理解，现在应该可以理解得更深了，至少指点为什么这么用了。
总的来说用到IMU的地方主要是两处：第一，提供给优化的相机位姿初值，第二，构建IMU预积分残差项。，其他我还能想到用到的，比如单目IMU初始化的时候，进行视觉和IMU的对齐估计尺度信息，以及IMU可以提供横滚 俯仰两个维度的可观。
现在也不由地感叹SLC-VIO的作者已经把vins啃透了。
![输入图片说明](https://foruda.gitee.com/images/1676012202142213055/a557a56f_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1676012377844188856/0616f730_8668676.png "屏幕截图")

### 边缘化残差项
边缘化可能是vins里面最恶心的点，似乎有理似乎没理，不好理解。边缘化的意义我理解，但是它的边缘化的具体方法理论太好直观理解。

###  核心数据结构  特征管理器

### 2.2 边缘化

## 3 回环
回环用PNP了，用来确定当前帧和回环帧(之前的)之间的相对位姿，回环计算出当前帧和回环帧的相对位姿之后，那就可以得到当前帧回环后的位姿了嘛，也就出现突然拉回去的情况了！T265就是那样突然拉回去的嘛。
vins里面似乎是pnp得到初值之后，再加到滑窗里面进一步优化。
![输入图片说明](https://foruda.gitee.com/images/1677202886698859318/05c908d2_8668676.png "屏幕截图")


vins-fusion中的回环部分和VIO部分解耦，即回环结构不参与到VIO滑窗估计中，这个感觉和global fusion的一样(vins mono里面回环部分和VIO部分不是解耦的)
![输入图片说明](https://foruda.gitee.com/images/1672567259494383497/5e02c109_8668676.png "屏幕截图")
![](https://foruda.gitee.com/images/1672567269405305174/182c82cb_8668676.png "屏幕截图")

位姿图优化（就是只优化相机位姿了，不优化路标点了）是用在了回环里面
![输入图片说明](https://foruda.gitee.com/images/1672567931883277415/aa488ed9_8668676.png "屏幕截图")
位姿图优化用在了回环里面，就是回环优化的时候只优化了位姿，没有用优化路标点位置，因为全部都优化太多了。因为回环优化是要对对发现帧到回环帧之间的位姿进行优化，这个相比于滑窗量还是比较大的。
![输入图片说明](https://foruda.gitee.com/images/1677232127230395177/9a0df5a6_8668676.png "屏幕截图")


![输入图片说明](https://foruda.gitee.com/images/1677244995978880105/54af7a31_8668676.png "屏幕截图")

### 重定位（地图加载和保存）
https://cvlife.net/detail/v_61f1541be4b02b82584711f3/3?from=term_61809f630fbb4_kdvntH&type=25&parent_pro_id=
![输入图片说明](https://foruda.gitee.com/images/1672567356844860267/cf5658ef_8668676.png "屏幕截图")

## 4 融GPS