结合这篇来看
![输入图片说明](https://foruda.gitee.com/images/1661187820712578633/屏幕截图.png "屏幕截图.png")
所以初始化的过程，是先2D-2D的三角化，再2D-3D的pnp，再2D-2D的三角化，循环往复

要么单目+IMU  要么双目  要么双目+IMU

我感觉初始化的时候，要么得有双目，要么得有IMU，不然没法完成初始化，或者说初始几帧的位姿估计。

单纯的单目没法PNP的

![输入图片说明](https://foruda.gitee.com/images/1661186310165509681/屏幕截图.png "屏幕截图.png")


https://blog.csdn.net/tmfighting/article/details/125350294
![输入图片说明](https://foruda.gitee.com/images/1661186981105358701/屏幕截图.png "屏幕截图.png")


单目SLAM初始化中的pnp是指相对尺度下的pnp
![输入图片说明](https://foruda.gitee.com/images/1661186913837066784/屏幕截图.png "屏幕截图.png")

感觉后面跟IMU对齐的时候才能恢复出真实尺度，这可能才是初始化的真正意义。


看到没有，在进行和IMU对齐的时候有尺度缩放
https://blog.csdn.net/tmfighting/article/details/125350294
![输入图片说明](https://foruda.gitee.com/images/1661187326944222318/屏幕截图.png "屏幕截图.png")


这里明确说了，和IMU轨迹对齐的时候明确了VSLAM的尺度。
https://blog.csdn.net/jdy_lyy/article/details/119258236
![输入图片说明](https://foruda.gitee.com/images/1661187460283623393/屏幕截图.png "屏幕截图.png")


初始化完成后，有了尺度信息，后面的位姿似乎是可以直接根据Pnp得到了。那时已经知道特征点真实的3D坐标了对吧。确实是可以这样，好像也不优化特征点坐标了，位姿图优化。

现在理解了，为什么初始化的尺度很关键，初始化尺度没有估计好，就直接影响到后面，T265就是有这种毛病的对吧。移动很长距离但是位姿只显示移动了一点距离。

明白了这些，其实那些线特征参不参与到初始化里面感觉影响不是特别大，甚至没必要，把初始化弄复杂了。


这些真正理解清楚了，很多东西就不需要死记了，可以基于一些基本的东西推出来。