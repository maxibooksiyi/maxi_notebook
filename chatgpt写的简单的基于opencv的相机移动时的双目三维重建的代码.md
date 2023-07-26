![输入图片说明](https://foruda.gitee.com/images/1690355643469338332/8774fc29_8668676.png "屏幕截图")

在进行相机移动时的双目三维重建时，需要使用视差图配准方法来解决不同图像间的匹配问题。以下是一个简单的基于OpenCV的相机移动时双目三维重建的代码示例：
```
#include <iostream>
#include <opencv2/opencv.hpp>

int main()
{
    // 相机参数
    cv::Mat cameraMatrix = (cv::Mat_<double>(3, 3) << fx, 0, cx, 0, fy, cy, 0, 0, 1);
    cv::Mat distCoeffs = cv::Mat::zeros(4, 1, CV_64F);

    // 视频捕获对象
    cv::VideoCapture cap(0); // 或者从文件读取： cap("video.mp4");
    if (!cap.isOpened())
    {
        std::cout << "无法打开摄像头或视频文件" << std::endl;
        return -1;
    }

    // 读取第一帧图像
    cv::Mat imgPrev, imgPrevGray;
    cap >> imgPrev;
    cv::cvtColor(imgPrev, imgPrevGray, cv::COLOR_BGR2GRAY);

    cv::Mat prevPose = cv::Mat::eye(4, 4, CV_64F);

    while (true)
    {
        cv::Mat imgCurr, imgCurrGray;
        cap >> imgCurr;
        cv::cvtColor(imgCurr, imgCurrGray, cv::COLOR_BGR2GRAY);

        // 计算相机运动估计
        cv::Mat essentialMatrix, mask;
        cv::Mat R, t;
        cv::Mat currPose = cv::Mat::eye(4, 4, CV_64F);
        cv::findEssentialMat(imgPrevGray, imgCurrGray, cameraMatrix, cv::RANSAC, 0.999, 1.0, mask);
        cv::recoverPose(essentialMatrix, imgPrevGray, imgCurrGray, cameraMatrix, R, t, mask);
        currPose(cv::Range(0, 3), cv::Range(0, 3)) = R;
        currPose(cv::Range(0, 3), cv::Range(3, 4)) = t;

        // 计算视差图
        cv::Mat disp;
        cv::Ptr<cv::StereoSGBM> stereo = cv::StereoSGBM::create(0, 16, 3);
        stereo->compute(imgPrevGray, imgCurrGray, disp);

        // 执行三角测量
        cv::Mat points3D;
        cv::reprojectImageTo3D(disp, points3D, Q, true);

        // 转换点云坐标到世界坐标系
        cv::Mat transformedPoints;
        cv::transform(points3D, transformedPoints, prevPose.inv());

        // 将变换后的点云合并到整体点云中
        cv::hconcat(prevPointCloud, transformedPoints, prevPointCloud);

        // 更新前一帧图像和位姿
        imgPrevGray = imgCurrGray.clone();
        prevPose = currPose;

        // 显示点云结果
        cv::viz::Viz3d viz("Point Cloud");
        cv::viz::WCloud cloud(prevPointCloud, cv::viz::Color::white());
        viz.showWidget("Point Cloud", cloud);
        viz.spinOnce(1, true);
        
        if (cv::waitKey(1) == 'q')
        {
            break;
        }
    }

    return 0;
}

```
在上述代码中，首先，通过VideoCapture对象读取相机的实时图像，您也可以从视频文件中读取。然后，计算相邻帧之间的运动估计，可以使用基本矩阵和RANSAC算法进行姿态恢复。接下来，根据相机内参和视差图计算三维点云。然后，将点云从相机坐标系转换到世界坐标系，并将变换后的点云合并到整体点云中。最后，使用OpenCV的可视化模块（viz）显示点云结果。

请注意，上述代码中的相机参数、视频源、视差图对应的深度映射矩阵等需要根据实际情况进行设置。此外，还可以根据需求调整cv::StereoSGBM算法的参数以获得更好的双目匹配效果。

希望这个简单的示例代码能帮助到您！如有其他问题，请随时提问。