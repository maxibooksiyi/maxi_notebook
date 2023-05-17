
initialStructure函数调用了visualInitialAlign函数，visualInitialAlign函数调用VisualIMUAlignment函数，VisualIMUAlignment函数调用了solveGyroscopeBias函数(求陀螺仪偏置)和LinearAlignment函数，LinearAlignment函数里面有调用修正重力矢量的RefineGravity()函数。

我发现initialStructure函数是原始vinsfusion就有的代码。
![输入图片说明](https://foruda.gitee.com/images/1684292378993546988/08b90718_8668676.png "屏幕截图")
在原始vinsfusion里面initialStructure函数只在单目IMU初始化的时候被调用了
![输入图片说明](https://foruda.gitee.com/images/1684292451292230349/227925f4_8668676.png "屏幕截图")

这似乎是个很重要的初始化cpp文件，除了陀螺仪偏置函数，重力的函数也在里面，但是我发现这个重力相关的函数，层层往上找，最终也是只在单目IMU初始化的时候被调用了，双目IMU初始化的时候，没有估计重力了是？从代码层面看似乎是这样的，但是实际应该是有基于重力方向确定世界坐标系的啊。莫非初始静止的时候直接采集了？
![](https://foruda.gitee.com/images/1684292611259116006/c857b737_8668676.png "屏幕截图")


solveGyroscopeBias函数在单目IMU初始化也有被调用，只是双目IMU初始化时只单独调用了这个。也就是尺度和速度，完全靠双目去弄了？重力方向，单独靠IMU了？

看看Vins-fusion课程里面讲初始化的部分。



![输入图片说明](https://foruda.gitee.com/images/1684294959785528556/0dbc30eb_8668676.png "屏幕截图")

这里应该是确定一帧位姿态，也就是世界系的代码，双目IMU的时候，这个有个缺点，那就是一旦初始状态不是0，可能导致初始化失败。导致位姿发散。
这个课讲这块的时候，也说了一开始是静止的时候，这么去估计重力和横滚俯仰，是离真值比较近的，那就好说了，确实如果初始时候就有个加速度，它的方法就估计不准确了。
他也说了vins-mono没有这么做，vins-mono的初始化更复杂一点。
所以双目IMU的话，重力方向在第一帧这里做了，尺度靠双目，陀螺仪偏置会专门弄一下。初始速度估计也是靠双目了。那我们可以在重力方向这块优化一下。尺度这块可以优化。
而且就算仅有双目模式的情况下，也可以进行世界系的对齐。
![输入图片说明](https://foruda.gitee.com/images/1684295066285741231/bc71d5dc_8668676.png "屏幕截图")

他也说双目IMU的初始化比单目IMU的要简单很多。

确实双目IMU初始化不需要估计尺度了！！！
![输入图片说明](https://foruda.gitee.com/images/1684327084330324098/a30b11f2_8668676.png "屏幕截图")