把图片去畸变，应该有现成的opencv demo的！！！

https://github.com/ZhangAoCanada/Camera-Undistortion
![输入图片说明](https://foruda.gitee.com/images/1683367981829675532/58a695a2_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1683367989917065631/9dbb577c_8668676.png "屏幕截图")
https://github.com/ZhangAoCanada/Camera-Undistortion/blob/master/calibration_para_saved/libration_para.yml
![输入图片说明](https://foruda.gitee.com/images/1683368176987410160/f178c080_8668676.png "屏幕截图")

视觉SLAM十四讲里面有图像去畸变的代码
https://blog.csdn.net/qq_33898609/article/details/107591302?utm_medium=distribute.pc_relevant.none-task-blog-2~default~baidujs_baidulandingword~default-1-107591302-blog-106089841.235^v32^pc_relevant_default_base3&spm=1001.2101.3001.4242.2&utm_relevant_index=4
![输入图片说明](https://foruda.gitee.com/images/1683374830576550433/3820d47c_8668676.png "屏幕截图")

用高翔的代码实现了去畸变，而且它给的例子正好是euroc数据集的例子！！！！
![输入图片说明](https://foruda.gitee.com/images/1683378780560676381/7196839a_8668676.png "屏幕截图")
编译是在每章的文件夹里面新建一个build文件夹，按照普通C++工程编译
![输入图片说明](https://foruda.gitee.com/images/1683379413553248457/163a0fa9_8668676.png "屏幕截图")

编译完成后把可执行文件拷贝到这个文件夹下，运行即可，之所以是这个文件夹下是因为代码里写的图片的相对路径决定的。
![输入图片说明](https://foruda.gitee.com/images/1683379504158233946/223448e1_8668676.png "屏幕截图")

这是原始代码
```
#include <opencv2/opencv.hpp>
#include <string>

using namespace std;

string image_file = "./distorted.png";   // 请确保路径正确

int main(int argc, char **argv) {

  // 本程序实现去畸变部分的代码。尽管我们可以调用OpenCV的去畸变，但自己实现一遍有助于理解。
  // 畸变参数
  double k1 = -0.28340811, k2 = 0.07395907, p1 = 0.00019359, p2 = 1.76187114e-05;
  // 内参
  double fx = 458.654, fy = 457.296, cx = 367.215, cy = 248.375;

  cv::Mat image = cv::imread(image_file, 0);   // 图像是灰度图，CV_8UC1
  int rows = image.rows, cols = image.cols;
  cv::Mat image_undistort = cv::Mat(rows, cols, CV_8UC1);   // 去畸变以后的图

  // 计算去畸变后图像的内容
  for (int v = 0; v < rows; v++) {
    for (int u = 0; u < cols; u++) {
      // 按照公式，计算点(u,v)对应到畸变图像中的坐标(u_distorted, v_distorted)
      double x = (u - cx) / fx, y = (v - cy) / fy;
      double r = sqrt(x * x + y * y);
      double x_distorted = x * (1 + k1 * r * r + k2 * r * r * r * r) + 2 * p1 * x * y + p2 * (r * r + 2 * x * x);
      double y_distorted = y * (1 + k1 * r * r + k2 * r * r * r * r) + p1 * (r * r + 2 * y * y) + 2 * p2 * x * y;
      double u_distorted = fx * x_distorted + cx;
      double v_distorted = fy * y_distorted + cy;

      // 赋值 (最近邻插值)
      if (u_distorted >= 0 && v_distorted >= 0 && u_distorted < cols && v_distorted < rows) {
        image_undistort.at<uchar>(v, u) = image.at<uchar>((int) v_distorted, (int) u_distorted);
      } else {
        image_undistort.at<uchar>(v, u) = 0;
      }
    }
  }

  // 画图去畸变后图像
  cv::imshow("distorted", image);
  cv::imshow("undistorted", image_undistort);
  cv::waitKey();
  return 0;
}
```


我还想加上一个去畸变后保存的代码
保存的代码可以参考这个的来写
https://gitee.com/maxibooksiyi/Camera-Undistortion/blob/master/src/camera_calibration.cpp
![输入图片说明](https://foruda.gitee.com/images/1683379645581650457/9c3f003c_8668676.png "屏幕截图")

现在实现了去畸变后的图片保存了
![输入图片说明](https://foruda.gitee.com/images/1683380218724894368/368cbd54_8668676.png "屏幕截图")

代码如下
```
#include <opencv2/opencv.hpp>
#include <string>

using namespace std;

string image_file = "./distorted.png";   // 请确保路径正确

int main(int argc, char **argv) {

  // 本程序实现去畸变部分的代码。尽管我们可以调用OpenCV的去畸变，但自己实现一遍有助于理解。
  // 畸变参数
  double k1 = -0.28340811, k2 = 0.07395907, p1 = 0.00019359, p2 = 1.76187114e-05;
  // 内参
  double fx = 458.654, fy = 457.296, cx = 367.215, cy = 248.375;

  cv::Mat image = cv::imread(image_file, 0);   // 图像是灰度图，CV_8UC1
  int rows = image.rows, cols = image.cols;
  cv::Mat image_undistort = cv::Mat(rows, cols, CV_8UC1);   // 去畸变以后的图

  // 计算去畸变后图像的内容
  for (int v = 0; v < rows; v++) {
    for (int u = 0; u < cols; u++) {
      // 按照公式，计算点(u,v)对应到畸变图像中的坐标(u_distorted, v_distorted)
      double x = (u - cx) / fx, y = (v - cy) / fy;
      double r = sqrt(x * x + y * y);
      double x_distorted = x * (1 + k1 * r * r + k2 * r * r * r * r) + 2 * p1 * x * y + p2 * (r * r + 2 * x * x);
      double y_distorted = y * (1 + k1 * r * r + k2 * r * r * r * r) + p1 * (r * r + 2 * y * y) + 2 * p2 * x * y;
      double u_distorted = fx * x_distorted + cx;
      double v_distorted = fy * y_distorted + cy;

      // 赋值 (最近邻插值)
      if (u_distorted >= 0 && v_distorted >= 0 && u_distorted < cols && v_distorted < rows) {
        image_undistort.at<uchar>(v, u) = image.at<uchar>((int) v_distorted, (int) u_distorted);
      } else {
        image_undistort.at<uchar>(v, u) = 0;
      }
    }
  }

  // 画图去畸变后图像
  cv::imshow("distorted", image);
  cv::imshow("undistorted", image_undistort);
  string saving_image = "./undistorted.jpg";
  imwrite(saving_image, image_undistort);
  cv::waitKey();
  return 0;
}
```

去畸变后的MSLD检测图
![输入图片说明](https://foruda.gitee.com/images/1683381233607781288/266e5103_8668676.png "屏幕截图")

这去畸变了感觉还不如了
![输入图片说明](https://foruda.gitee.com/images/1683381597642925499/dc4581ae_8668676.png "屏幕截图")