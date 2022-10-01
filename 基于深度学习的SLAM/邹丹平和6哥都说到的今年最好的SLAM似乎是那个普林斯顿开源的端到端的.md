邹丹平和6哥都说到的今年最好的SLAM似乎是那个普林斯顿开源的端到端的
应该是2021年，现在也清楚端到端是什么意思了。

https://gitee.com/maxibooksiyi/CUGB_kaitibaogao/wikis/%E9%82%B9%E4%B8%B9%E5%B9%B3/%E5%90%AC%E9%82%B9%E4%B8%B9%E5%B9%B3%E8%AE%B2%E8%AF%BE%E7%9A%84%E4%B8%80%E4%BA%9B%E7%AC%94%E8%AE%B0
![输入图片说明](https://foruda.gitee.com/images/1663294169047714629/9c880147_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1663293464911018432/1e5964db_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1663293484798538194/7c8690e1_8668676.png "屏幕截图")

通过深度学习来更新相机位姿和像素深度

本文提出了DROID-SLAM, 一个全新的基于深度学习的SLAM系统. DROID-SLAM通过一个深度BA层来循环迭代的更新相机位姿和像素深度值. 实验证明, DROID-SLAM比传统SLAM取得了更高的精度和鲁棒性, 在实验场景中几乎不会失败. 尽管我们只在单目视频上训练了我们的网络, 但是在测试阶段，这个网络仍然可以在双目和RGB-D视频上取得很好的表现.


基于学习的SLAM系统中，Droid-slam是所有SLAM中定位精度最高，其在TUM-RGBDI和EuRoC上的性能远超ORB-SLAM3，它在所有的序列上都能达到厘米级的精度，其缺点在于非常消耗计算资源，需要两块3090才能实时运行；
https://zhuanlan.zhihu.com/p/535532999
![输入图片说明](https://foruda.gitee.com/images/1663300252191073444/2a336228_8668676.png "屏幕截图")