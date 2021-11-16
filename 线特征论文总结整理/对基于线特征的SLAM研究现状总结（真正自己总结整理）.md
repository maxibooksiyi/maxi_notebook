提取线特征  很多是用的 LSD方法 ，后面也看到一篇论文说 LSD是目前最为优秀的线段提取算法之一。 （但似乎LSD-SLAM不是线段匹配的？因为我看别的论文里面介绍线特征匹配的SLAM算法里面没有LSD-SLAM ）

主要现有的工作就是PL-SVO 和PL-SLAM  

基于平面特征的KDP-SLAM

![输入图片说明](https://images.gitee.com/uploads/images/2021/1116/084217_2c360e19_8668676.png "屏幕截图.png")
![输入图片说明](https://images.gitee.com/uploads/images/2021/1116/084052_c58cb352_8668676.png "屏幕截图.png")
![输入图片说明](https://images.gitee.com/uploads/images/2021/1116/084134_28b71121_8668676.png "屏幕截图.png")
![输入图片说明](https://images.gitee.com/uploads/images/2021/1116/084159_287fd774_8668676.png "屏幕截图.png")

![输入图片说明](https://images.gitee.com/uploads/images/2021/1116/084348_144c7317_8668676.png "屏幕截图.png")
![输入图片说明](https://images.gitee.com/uploads/images/2021/1116/084312_0ab314f7_8668676.png "屏幕截图.png")
![输入图片说明](https://images.gitee.com/uploads/images/2021/1116/084332_4bd070de_8668676.png "屏幕截图.png")

这篇论文对线特征SLAM总结得也非常多和详细
![输入图片说明](https://images.gitee.com/uploads/images/2021/1116/084924_9c61fb4d_8668676.png "屏幕截图.png")
![输入图片说明](https://images.gitee.com/uploads/images/2021/1116/084752_b5b1d23f_8668676.png "屏幕截图.png")
![输入图片说明](https://images.gitee.com/uploads/images/2021/1116/084908_eab7f3ec_8668676.png "屏幕截图.png")
![输入图片说明](https://images.gitee.com/uploads/images/2021/1116/084951_9c203e3b_8668676.png "屏幕截图.png")

这里说了 目前最为优秀的线段提取算法之一的 LSD 算法以及线特征的 LBD 描述子
![输入图片说明](https://images.gitee.com/uploads/images/2021/1116/085603_276326f3_8668676.png "屏幕截图.png")

![输入图片说明](https://images.gitee.com/uploads/images/2021/1116/090154_1ff386ed_8668676.png "屏幕截图.png")


这篇非常系统总结了点特征匹配和线特征匹配的方法（这个可以总结一下写在报告和PPT里面）
![输入图片说明](https://images.gitee.com/uploads/images/2021/1116/090743_2846f747_8668676.png "屏幕截图.png")
![输入图片说明](https://images.gitee.com/uploads/images/2021/1116/090257_cd60d71a_8668676.png "屏幕截图.png")
![输入图片说明](https://images.gitee.com/uploads/images/2021/1116/090325_7a6d40c6_8668676.png "屏幕截图.png")
![输入图片说明](https://images.gitee.com/uploads/images/2021/1116/090342_5f1f7436_8668676.png "屏幕截图.png")
![输入图片说明](https://images.gitee.com/uploads/images/2021/1116/090358_5098a906_8668676.png "屏幕截图.png")
![输入图片说明](https://images.gitee.com/uploads/images/2021/1116/090709_bcfa82b8_8668676.png "屏幕截图.png")

这里也是说了常用的线段提取算法就是LSD
![输入图片说明](https://images.gitee.com/uploads/images/2021/1116/092206_e1eb5d74_8668676.png "屏幕截图.png")

可以看到基本就是LSD，然后一些论文就是对LSD做改进。
![输入图片说明](https://images.gitee.com/uploads/images/2021/1116/101217_75287f5c_8668676.png "屏幕截图.png")


这里也说了上述工作无一例外都采用LSD作为线特征提取的工具
![输入图片说明](https://images.gitee.com/uploads/images/2021/1116/103617_774525cd_8668676.png "屏幕截图.png")


现有的线特征提取方法包括霍夫变换、LSD(Line Segment Detector)线段检测器、EDlines(Edge Drawing)[56]线段检测器等。EDlines 算法具有精度高、速度快等优点，更适合于对实时性要求较高的无人机平台。
![输入图片说明](https://images.gitee.com/uploads/images/2021/1116/142936_160a452c_8668676.png "屏幕截图.png")
![输入图片说明](https://images.gitee.com/uploads/images/2021/1116/142927_ed48e3d8_8668676.png "屏幕截图.png")
![输入图片说明](https://images.gitee.com/uploads/images/2021/1116/142957_f82c6725_8668676.png "屏幕截图.png")