激光SLAM的前端特征点匹配就三种 scan-to-scan、scan-to-map、map-to-map
匹配问题分为scan-to-scan、scan-to-map、map-to-map。scan-to-scan匹配：优点是计算量小速度快，缺点是误差累计大，长距离误差累计后地图就无法看了; map-to-map的匹配：优点是精度高，误差累计小；缺点就是计算量大，实时性压力大。scan-to-map的匹配居中。LOAM的优点就是很好地利用力匹配的优缺点，首先，虽然scan-to-scan匹配精度差，但是我们可以只是使用它做一个获取粗的里程计，用获取的结果用于去除匀速运动造成的运动畸变，由于scan-to-scan的计算量较小因此我们可以高频执行。其次，有了里程计校正后的点云数据，接下来我们就可以做一个map-to-map的匹配了。但是map-to-map存在计算量大的问题，因此 我们可以让其执行的频率降低。这样的高低频率结合就保证了计算量的同时又兼具了精度。


对于不同的传感器，SLAM 系统在位姿估计和重建中应用的方法也大相径庭。对于依赖相机的（包括 RGB-D）系统，位姿估计可以分为2D − 2D，2D − 3D 和 3D − 3D 几种方式；对于激光雷达，有 scan − scan 和 scan − map 的位姿估计策略；而对于 IMU 和 GPS，则由预积分和差分法等方法进行位姿估计。而重建部分则包括稀疏，半稠密和稠密几种方式。
截图自《SLAM中的几何与学习方法》
![输入图片说明](https://foruda.gitee.com/images/1662172059461455077/7ac71a24_8668676.png "屏幕截图")


https://blog.csdn.net/hltt3838/article/details/109155687
![输入图片说明](https://foruda.gitee.com/images/1662172249275113738/0d75404c_8668676.png "屏幕截图")


可以想想，在走廊的环境，scan_to_map效果就会很差。