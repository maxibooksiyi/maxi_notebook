如何把superpoint superglue融到vins里面

最理想的，superglue就是一个函数调用即可，输出的是匹配好的结果，直接取缔vins光流跟踪的结果。

最好就是有C++版的superglue

https://gitee.com/maxibooksiyi/VINS-Fusion/blob/master/vins_estimator/src/featureTracker/feature_tracker.cpp
![输入图片说明](https://foruda.gitee.com/images/1692095907745837888/9c65b184_8668676.png "屏幕截图")

这个通过tensorRT部署的superpoint和superglue使用起来我看也挺简单的，就像之前ncnn部署的MLSD一样。
https://gitee.com/maxibooksiyi/SuperPoint-SuperGlue-TensorRT
![输入图片说明](https://foruda.gitee.com/images/1692154900819660128/1d37708a_8668676.png "屏幕截图")

那现在这么看，我把它加到vins里面也没有那么难。


匹配好的结果用这个存储 std::vector<cv::DMatch> superglue_matches;


vins里面光流跟踪结果是这么存的
https://gitee.com/maxibooksiyi/VINS-Fusion/blob/master/vins_estimator/src/featureTracker/feature_tracker.cpp
![输入图片说明](https://foruda.gitee.com/images/1692155833780048175/497b5094_8668676.png "屏幕截图")

估计还得做下类型转换。

vins似乎是在这里存储光流跟踪匹配的点的
https://gitee.com/maxibooksiyi/VINS-Fusion/blob/master/vins_estimator/src/featureTracker/feature_tracker.cpp
![输入图片说明](https://foruda.gitee.com/images/1692158548850500992/8693d7cc_8668676.png "屏幕截图")


CNN-VINS，则是前端特征提取匹配全部python了，也是，vins的这部分没有pnp那些东西好像，直接就匹配好的发出话题给后端节点了是？

应该是在这里
https://gitee.com/maxibooksiyi/Real-Time-PL-VIO/blob/master/feature_tracker/src/feature_tracker.cpp
![输入图片说明](https://foruda.gitee.com/images/1692165604526169980/7e81a00a_8668676.png "屏幕截图")

是不是可以参考这里面的代码
https://github.com/sunjiayuanro/VINS-Mask/blob/main/feature_tracker/src/feature_tracker.cpp

要不先实现个superpoint的，暂时先不移动superglue，这样改动的一个小一点。

我现在觉得把vins改为提取ORB特征点也一点不难。

https://gitee.com/maxibooksiyi/Real-Time-PL-VIO/blob/master/feature_tracker/src/feature_tracker.cpp
![输入图片说明](https://foruda.gitee.com/images/1692181445128221705/1e9f1d22_8668676.png "屏幕截图")


![输入图片说明](https://foruda.gitee.com/images/1692241451494436847/ece1c382_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1692241521260665876/4f3869c7_8668676.png "屏幕截图")

std::vector<cv::KeyPoint> keyPnt;  这个类型

也就是你需要把Eigen::Matrix<double, 259, Eigen::Dynamic>类型转为std::vector<cv::KeyPoint>类型

![输入图片说明](https://foruda.gitee.com/images/1692241699796278512/aef0de6e_8668676.png "屏幕截图")

```
#include <Eigen/Core>
#include <opencv2/core.hpp>
#include <vector>

std::vector<cv::KeyPoint> eigenMatrixToKeyPoints(const Eigen::Matrix<double, 259, Eigen::Dynamic>& eigenMatrix) {
    std::vector<cv::KeyPoint> keypoints;
    
    for (int col = 0; col < eigenMatrix.cols(); ++col) {
        double x = eigenMatrix(0, col);  // 获取 x 坐标
        double y = eigenMatrix(1, col);  // 获取 y 坐标
        
        // 创建 cv::KeyPoint 对象，并设置属性值
        cv::KeyPoint keypoint(x, y, 1.0);  // 设置尺度为 1.0，得分和方向使用默认值
        
        keypoints.push_back(keypoint);  // 添加到关键点列表
    }
    
    return keypoints;
}

```



那么把superpoint移植到vins里面是不是就可以参考superpoint
徐浩的D2SLAM也有superpoint
![输入图片说明](https://foruda.gitee.com/images/1692170258208961249/6413e052_8668676.png "屏幕截图")
这是实锤了，D2SLAM就是用的superpoint+光流
![输入图片说明](https://foruda.gitee.com/images/1692371758893591401/540d75a2_8668676.png "屏幕截图")