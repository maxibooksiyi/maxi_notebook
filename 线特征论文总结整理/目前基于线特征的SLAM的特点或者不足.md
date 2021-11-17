目前基于线特征的SLAM的特点或者不足

![输入图片说明](https://images.gitee.com/uploads/images/2021/1113/181648_51f506c8_8668676.png "屏幕截图.png")

LSD 存在线过分割
![输入图片说明](https://images.gitee.com/uploads/images/2021/1113/182118_e65cb6ea_8668676.png "屏幕截图.png")

词袋模型我看到多次了
![输入图片说明](https://images.gitee.com/uploads/images/2021/1113/183011_c3d56a8b_8668676.png "屏幕截图.png")
![输入图片说明](https://images.gitee.com/uploads/images/2021/1113/183122_a6ef8eae_8668676.png "屏幕截图.png")
![输入图片说明](https://images.gitee.com/uploads/images/2021/1113/183059_eaf7203c_8668676.png "屏幕截图.png")
《视觉SLAM十四讲》里面是在回环检测里说到词袋模型
![输入图片说明](https://images.gitee.com/uploads/images/2021/1113/235738_944e9a2b_8668676.png "屏幕截图.png")

---------------------------------------------


![输入图片说明](https://images.gitee.com/uploads/images/2021/1113/183252_28bfdf00_8668676.png "屏幕截图.png")

![输入图片说明](https://images.gitee.com/uploads/images/2021/1113/183444_011038bb_8668676.png "屏幕截图.png")


这篇对线特征SLAM的研究现状写得比较详细
![输入图片说明](https://images.gitee.com/uploads/images/2021/1113/183623_2030956e_8668676.png "屏幕截图.png")

![输入图片说明](https://images.gitee.com/uploads/images/2021/1113/183936_0f73a8e9_8668676.png "屏幕截图.png")

这个说得不错，也说明了我对线特征 语义SLAM的理解是对的。
![输入图片说明](https://images.gitee.com/uploads/images/2021/1113/192941_27145ebc_8668676.png "屏幕截图.png")


该文提出的PL-SLAM是在ORB-SLAM的框架基础之上，添加了一些与线特征有关的模块，从而构建了一套单目SLAM系统。
这个PL-SLAM虽然精度和鲁棒性有着显著提升，但是实时性反而没有了保证（loop closure中点线特征描述子都使用了。），具体我还没有跑过代码，没有亲身感受，只是从作者给的数据得知的。
https://zhuanlan.zhihu.com/p/41316938
![输入图片说明](https://images.gitee.com/uploads/images/2021/1116/082510_767460a7_8668676.png "屏幕截图.png")

这里也说了线特征的引入会增加系统负担
![输入图片说明](https://images.gitee.com/uploads/images/2021/1116/084624_a17d1d29_8668676.png "屏幕截图.png")

这里也是说用LSD没法保证实时性
![输入图片说明](https://images.gitee.com/uploads/images/2021/1116/092004_6d1a0c3b_8668676.png "屏幕截图.png")


![输入图片说明](https://images.gitee.com/uploads/images/2021/1116/095416_18285f8d_8668676.png "屏幕截图.png")

可以看到一些论文就是对LSD做改进
![输入图片说明](https://images.gitee.com/uploads/images/2021/1116/101139_09c1cf1a_8668676.png "屏幕截图.png")

这也是对LSD进行优化
![输入图片说明](https://images.gitee.com/uploads/images/2021/1116/101651_0ca351de_8668676.png "屏幕截图.png")

这个也是改进线特征提取算法
![输入图片说明](https://images.gitee.com/uploads/images/2021/1116/102213_8c484597_8668676.png "屏幕截图.png")
很好地表述了LSD问题，这里也说到了LSD提取速度比较慢。
![输入图片说明](https://images.gitee.com/uploads/images/2021/1116/102339_9a853657_8668676.png "屏幕截图.png")


我觉得这种分析方法或许是可以的，就是我最开始是搜集论文，看视觉惯性SLAM的缺点不足，最后发现很多是用线特征，我再进一步搜集论文，看线特征SLAM的论文，发现很多是改进原有的线特征提取算法LSD。

这个也是对LSD做了改进
![输入图片说明](https://images.gitee.com/uploads/images/2021/1116/141018_7393ca0f_8668676.png "屏幕截图.png")
![输入图片说明](https://images.gitee.com/uploads/images/2021/1116/141134_3ef8d875_8668676.png "屏幕截图.png")



现有的线特征提取方法包括霍夫变换、LSD(Line Segment Detector)线段检测器、EDlines(Edge Drawing)[56]线段检测器等。EDlines 算法具有精度高、速度快等优点，更适合于对实时性要求较高的无人机平台。这篇也说到了 EDlines
![输入图片说明](https://images.gitee.com/uploads/images/2021/1116/142936_160a452c_8668676.png "屏幕截图.png")
![输入图片说明](https://images.gitee.com/uploads/images/2021/1116/142927_ed48e3d8_8668676.png "屏幕截图.png")
![输入图片说明](https://images.gitee.com/uploads/images/2021/1116/142957_f82c6725_8668676.png "屏幕截图.png")

这个也是改进了线特征提取算法，和上面那篇武汉理工的硕士论文一样都用到了EDLine,可以弄清楚一下这个。
![输入图片说明](https://images.gitee.com/uploads/images/2021/1116/142522_5a6c0a81_8668676.png "屏幕截图.png")

这里也说到LBD计算量比较大
![输入图片说明](https://images.gitee.com/uploads/images/2021/1116/145604_0aede598_8668676.png "屏幕截图.png")

这里也系统总结了LSD的优点和缺点
![输入图片说明](https://images.gitee.com/uploads/images/2021/1117/130317_f67e82f9_8668676.png "屏幕截图.png")

这里也说LSD提取的线容易断裂。
![输入图片说明](https://images.gitee.com/uploads/images/2021/1117/172814_24151e9d_8668676.png "屏幕截图.png")