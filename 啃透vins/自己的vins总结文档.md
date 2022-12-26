
## 1 前端
vins的前端只是起到特征点的检测和跟踪的作用，和传图SLAM对前端的定义稍微有些区别。vins-mono的前端就是把提取好的点特征以点云话题的形式发布，给后端订阅，vins-fusion则是直接以数据结构的形式传递，前端和后端不是拆分为两个节点了，但是功能还是一样的，前端只是提取特征点和跟踪特征点或者叫特征点匹配，还没有计算出特征点的位置初值，计算出位置初始给优化进行优化都是放在后端的代码里的。

readImage函数里面进行特征点的提取和光流跟踪

vins-fusion里面双目的时候，左右摄像头图像里特征点的匹配跟踪也还是用的光流！也就是不光上下帧之间的特征点跟踪是用光流，左右目之间的也是靠光流。（在map<int, vector<pair<int, Eigen::Matrix<double, 7, 1>>>> FeatureTracker::trackImage(double _cur_time, const cv::Mat &_img, const cv::Mat &_img1)函数里面）
而且从左目到右目跟一次之后，再反过来右目跟左目一次，应该是反向确认一下。(SLC-VIO里的反向匹配确认可能也是从这学的)
https://gitee.com/maxibooksiyi/VINS-Fusion/blob/master/vins_estimator/src/featureTracker/feature_tracker.cpp
![输入图片说明](https://foruda.gitee.com/images/1672050573733221177/37faeec8_8668676.png "屏幕截图")

## 初始化
## 2 后端
后端感觉一个核心就是在维护滑窗这个特征管理器。

###  核心数据结构  特征管理器

### 2.2 边缘化

## 3 回环

## 4 融GPS