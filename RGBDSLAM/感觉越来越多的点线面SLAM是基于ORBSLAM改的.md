感觉越来越多的点线面SLAM是基于ORBSLAM改的，因为涉及到面的话一般是RGBDSLAM，ORBSLAM支持RGBD,但是vins不支持

盐粒的那几个

![输入图片说明](https://foruda.gitee.com/images/1661020319406033147/屏幕截图.png "屏幕截图.png")
https://github.com/PeterFWS/Structure-PLP-SLAM
![输入图片说明](https://foruda.gitee.com/images/1661020331892114311/屏幕截图.png "屏幕截图.png")

https://github.com/joanpepcompany/MSC-VO
![输入图片说明](https://foruda.gitee.com/images/1664635914073319722/c314aa87_8668676.png "屏幕截图")

https://download.csdn.net/download/weixin_42116585/15937107?spm=1001.2101.3001.6661.1&utm_medium=distribute.pc_relevant_t0.none-task-download-2%7Edefault%7ECTRLIST%7EPaid-1-15937107-blog-121231148.pc_relevant_3mothn_strategy_recovery&depth_1-utm_source=distribute.pc_relevant_t0.none-task-download-2%7Edefault%7ECTRLIST%7EPaid-1-15937107-blog-121231148.pc_relevant_3mothn_strategy_recovery&utm_relevant_index=1
![输入图片说明](https://foruda.gitee.com/images/1664640008725847569/ebeef56c_8668676.png "屏幕截图")


PL-SLAM也是基于ORBSLAM改的



https://www.zhangqiaokeyan.com/academic-journal-cn_journal-zhejiang-university-engineering-science_thesis/0201288831857.html
这里可以全文阅读
https://www.doc88.com/p-03373034432817.html 
![输入图片说明](https://foruda.gitee.com/images/1664690203811813185/318d4626_8668676.png "屏幕截图")


这个PSL-SLAM似乎也是的，基于ORBSLAM改的
![输入图片说明](https://foruda.gitee.com/images/1664715782693653769/27b6b139_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1664715716762568507/f84badc9_8668676.png "屏幕截图")


感觉还是在ORBSLAM上这块有更多代码可以参考，vins的话很少，自己弄又太艰难，不如转啃ORBSLAM算了？基于ORBSLAM有这么多写好的基于结构化线特征的例子，基于Vins的只有基于线特征的，没有完整基于结构线特征的，PLS-VIO，又只是简单的demo基于仿真的一个结构化线特征的例子，不是基于vins改的。
长远还是得回归到ORBSLAM啊，这样RGBDSLAM也可以用上了，可以把线面SLAM做得更好。


github上搜到的PL-SLAM基本都是基于ORBSLAM改的
![输入图片说明](https://foruda.gitee.com/images/1664974763727521983/4e3029c1_8668676.png "屏幕截图")