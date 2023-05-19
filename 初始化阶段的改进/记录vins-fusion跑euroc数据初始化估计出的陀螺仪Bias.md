
记录vins-fusion跑euroc数据初始化估计出的陀螺仪Bias

```
MH_01
gyroscope bias initial calibration -0.00257247   0.0205992   0.0823817

```
上面取平均是
0.033469476666666
绝对值取平均 0.035184456666
euroc数据集给的值是  -0.003172,0.021267,0.078502
0.032199
绝对值取平均 0.0343136666
![输入图片说明](https://foruda.gitee.com/images/1684485771809688046/5c549dd1_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1684486040715633664/d7f1bca8_8668676.png "屏幕截图")
偏差百分之3.9457，和贺一家这个图对得上
按照绝对值算出的百分比 2.5377
![输入图片说明](https://foruda.gitee.com/images/1684486059007158811/5b0bdbb9_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1684490282744991565/ffc57394_8668676.png "屏幕截图")


这个是跑MH_02的

```
gyroscope bias initial calibration -0.00550696    0.025238   0.0765341
```
上面去平均值是 0.03208838
取绝对值相加再平均是 0.035759686666
![输入图片说明](https://foruda.gitee.com/images/1684486334756673928/cc5b2e8f_8668676.png "屏幕截图")
euroc数据集给的是 -0.002535,0.021162,0.077170
平均值0.03193233333
取绝对值相加再平均是0.0336223333
可以看出
![输入图片说明](https://foruda.gitee.com/images/1684487220805426510/db51e774_8668676.png "屏幕截图")
按照绝对值相加后对比结果是百分之6.357 似乎和贺一家的有点对不上了，是不是因为他跑的vins-mono,对，他是vins-mono,我是vins-fusion，不对等啊。
![输入图片说明](https://foruda.gitee.com/images/1684487920186696200/80ff2645_8668676.png "屏幕截图")

那我再用单目IMU的vins-fusion跑一遍

```
gyroscope bias initial calibration -0.000487972    0.0138243    0.0826478
```
绝对值的平均值是 0.032320024
![输入图片说明](https://foruda.gitee.com/images/1684488075708534425/af171d3d_8668676.png "屏幕截图")

这么对下来百分比是百分之3.8733  这样和贺一家那个表对的上一些了
![输入图片说明](https://foruda.gitee.com/images/1684488247751337940/3a0c2cbb_8668676.png "屏幕截图")


这是MH_03的陀螺仪旋转真值
-0.002571,0.021269,0.076861
绝对值平均值 0.033567
![输入图片说明](https://foruda.gitee.com/images/1684488392972153081/450881b6_8668676.png "屏幕截图")

跑单目IMU的vins-fusion估计出的

```
gyroscope bias initial calibration 0.000807465   0.0238408   0.0830754
```
绝对值平均值 0.0359075883333
![输入图片说明](https://foruda.gitee.com/images/1684488523269417752/1f9e1e6f_8668676.png "屏幕截图")
百分比是百分之6.9729  这个和贺一家的图对得上。。
![输入图片说明](https://foruda.gitee.com/images/1684488759865759433/99ddc953_8668676.png "屏幕截图")


MH_04 
euroc提供的陀螺仪bias真值

```
-0.002133,0.021059,0.076659
```
绝对值平均值  0.0332836666
![输入图片说明](https://foruda.gitee.com/images/1684488872855482683/368caad1_8668676.png "屏幕截图")

跑单目IMU的vins-fusion估计出的陀螺仪零偏
```
gyroscope bias initial calibration -0.000535899    0.0275763     0.078914
```
绝对值平均值 0.0356753996666
![输入图片说明](https://foruda.gitee.com/images/1684488975024307494/9550620d_8668676.png "屏幕截图")

百分比 7.1859 这个和贺一家的稍微有点小差距了，但是整体趋势是变大了的，可能Vins-fusion的单目IMU优化了点？
![输入图片说明](https://foruda.gitee.com/images/1684489217424300998/9f47b0a2_8668676.png "屏幕截图")



MH_05
euroc给的陀螺仪偏置的值

```
-0.001806,0.020940,0.076870
```
绝对值平均值 0.0332053333
跑单目IMU的vins-fusion估计出的陀螺仪零偏

```
gyroscope bias initial calibration -0.00132095   0.0229289   0.0776983
```
绝对值平均值0.033982716666
![输入图片说明](https://foruda.gitee.com/images/1684489494410369929/97374e9b_8668676.png "屏幕截图")
百分比 2.3411  这个也和贺一家的没有完全对上
![输入图片说明](https://foruda.gitee.com/images/1684489726210914322/b921d55b_8668676.png "屏幕截图")

这是用真的vins-mono跑，估计出的陀螺仪的Bias，确实和单目IMU的vins-fusion估计出的不完全一样。
```
gyroscope bias initial calibration  0.0058476 0.00256595  0.0902557
```
绝对值平均是 0.03288975，但是这个算出的百分比更不对的...
是否得单个轴去减，然后算总的百分比
第一个相差 0.0076536
第二个相差 0.02036295
第三个相差 0.0125574
这总偏差加起来有0.04057395了，这样算着也感觉不对劲。
![输入图片说明](https://foruda.gitee.com/images/1684491088251243896/51f4f3d9_8668676.png "屏幕截图")
我发现再运行一次，vins-mono估计出的陀螺仪的偏置又不完全一样了

```
gyroscope bias initial calibration -0.00109749   0.0135173    0.079055
```

![输入图片说明](https://foruda.gitee.com/images/1684491544237409994/c312e3e3_8668676.png "屏幕截图")