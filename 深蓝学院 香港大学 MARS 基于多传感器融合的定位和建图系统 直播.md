

地图很大的时候运行速度很慢,没法在无人机上用，鲁棒性和精度也不够，然后基于此提出FAST-LIO，比LINS好

用新的方法计算卡尔曼增益


FASTLIO基础上出了FASTLIO2，算得更快了，没有特征点提取了。

用KTTREE来维护地图的更新，解决传图方法地图越来越大，耗时越来越长。

![输入图片说明](https://foruda.gitee.com/images/1673872760141910353/875b90c0_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1673872789049764657/5f9e6e9a_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1673872804487311964/729cbd64_8668676.png "屏幕截图")

FASTLIO2和其他比的优势是增量式KT Tree的引进

![输入图片说明](https://foruda.gitee.com/images/1673872884518556041/ee768100_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1673872904793097212/7be96edb_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1673872944643203379/c7075fc3_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1673872952773624116/1aa1c7cb_8668676.png "屏幕截图")
无人机翻转测试鲁棒性
![输入图片说明](https://foruda.gitee.com/images/1673872987984488631/5d763263_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1673873053832755608/97eb99f3_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1673873075720733264/ef699484_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1673873083390185366/2051da65_8668676.png "屏幕截图")
[图片上传失败(image-yHq457uV7XohkPpnJAqJ)]
雷达可以看到细小的障碍物，视觉很难，比如一个杆子
![](https://foruda.gitee.com/images/1673873123754848668/39145648_8668676.png "屏幕截图")

超过14米每秒的在线规划，目前这个领域内最快的无人机之一了
![输入图片说明](https://foruda.gitee.com/images/1673873199682687703/28a23541_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1673873237694954231/45cabb89_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1673873257512203490/b24ce30d_8668676.png "屏幕截图")

全姿态的运动规划




![输入图片说明](https://foruda.gitee.com/images/1673873326233828930/38d206fa_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1673873392445086071/35aa90f6_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1673873433753912547/e2a56520_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1673873480597058052/d2e16a55_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1673873571319803501/d0778ba7_8668676.png "屏幕截图")



![](https://foruda.gitee.com/images/1673873755238568891/079580c7_8668676.png "屏幕截图")

FASTLIO目前没有回环

FASLLIO2用的点到面的残差做的观测


![输入图片说明](https://foruda.gitee.com/images/1673874099128931952/66f5742c_8668676.png "屏幕截图")

激光 视觉 惯导还是目前学术界的热门方向，目前还一些问题解决得不是很彻底。

![输入图片说明](https://foruda.gitee.com/images/1673874279054680841/57ad687a_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1673874404563321743/ccf86055_8668676.png "屏幕截图")

两个融合的系统在单个传感器失效的情况下，依靠另一个传感器也OK。


鲁棒性测试是真的牛逼，各种疯狂甩
![输入图片说明](https://foruda.gitee.com/images/1673874614349144486/8a67b1fd_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1673874703278837565/75b27609_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1673874788729888329/92043c72_8668676.png "屏幕截图")

有R3LIVE++了

![输入图片说明](https://foruda.gitee.com/images/1673874897988255446/eac477ab_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1673874858939672001/f0aa76e7_8668676.png "屏幕截图")


![输入图片说明](https://foruda.gitee.com/images/1673874913420654142/13f77987_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1673874940696835053/2741b05a_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1673875010654685268/8ce7d90b_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1673875132859107759/5ef2a5d0_8668676.png "屏幕截图")

对着地面，雷达会退化，但是有相机，就不会退化了
![输入图片说明](https://foruda.gitee.com/images/1673875202360028434/92c86167_8668676.png "屏幕截图")


![输入图片说明](https://foruda.gitee.com/images/1673875305102747966/87538629_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1673875332776251506/7eb65f39_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1673875415947249911/bacb2798_8668676.png "屏幕截图")

真彩地图重现
![输入图片说明](https://foruda.gitee.com/images/1673875503894182266/b87311cc_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1673875660565045538/d24d7da5_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1673875693266235077/139e0892_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1673875777683529893/3892e4a3_8668676.png "屏幕截图")

在CPU平台上不依赖GPU下完成这个建图

![输入图片说明](https://foruda.gitee.com/images/1673875899844238852/e3146f5c_8668676.png "屏幕截图")
和谷歌地图match
![输入图片说明](https://foruda.gitee.com/images/1673875938011858894/69204e00_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1673876003885423975/f3c7bb58_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1673876074611319737/693f8cc1_8668676.png "屏幕截图")

他们基于此开发一款游戏
![输入图片说明](https://foruda.gitee.com/images/1673876114838959209/8ac7994e_8668676.png "屏幕截图")


![输入图片说明](https://foruda.gitee.com/images/1673876365741252074/be94b82c_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1673876525466916297/64df4650_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1673876554511937987/8affa965_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1673876666313289147/9a3fedfb_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1673876728604087617/c93c5514_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1673876752509440465/864ac413_8668676.png "屏幕截图")