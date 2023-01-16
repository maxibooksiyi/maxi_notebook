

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


![输入图片说明](https://foruda.gitee.com/images/1673876811014367968/94ebedc0_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1673876850684724986/c61d930e_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1673876922784580807/fbd67a46_8668676.png "屏幕截图")

实时的网格重建
![输入图片说明](https://foruda.gitee.com/images/1673876956752135791/e7b7acfe_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1673877142539593983/b60e2760_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1673877204592368003/b46bdea9_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1673877268001952885/fff2d2d9_8668676.png "屏幕截图")


![输入图片说明](https://foruda.gitee.com/images/1673877404171740683/138f4660_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1673877482079833676/7a86214b_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1673877522720734379/3a022108_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1673877603904211892/5c524b63_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1673877616215878612/a98a780f_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1673877671090889177/b40ba8d7_8668676.png "屏幕截图")

精度足够高，不需要回环也能回到起点
![输入图片说明](https://foruda.gitee.com/images/1673877690564448965/9508d9e6_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1673877728837164099/dad11eb3_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1673877748609219396/485fd4b9_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1673877762299405743/15702c4f_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1673877797107809890/5f5eccf9_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1673877895777757874/3aae8a8b_8668676.png "屏幕截图")


![输入图片说明](https://foruda.gitee.com/images/1673877927680511817/0d335df6_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1673877960583210825/94c0d1de_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1673878161145787507/885fcb2b_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1673878393026884739/215eaf38_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1673878487526349744/e75641c2_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1673878528483551809/30804af2_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1673878549059627797/feb2a93f_8668676.png "屏幕截图")


我看飞这么高估计的位姿也很OK啊  对地可以视觉+激光啊！！！，单单激光或者单单视觉可能都不够。
![输入图片说明](https://foruda.gitee.com/images/1673878626406194698/8bc490f2_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1673878637101745548/0581116a_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1673878654843684081/97334991_8668676.png "屏幕截图")
![](https://foruda.gitee.com/images/1673878664989042969/85595a92_8668676.png "屏幕截图")


![输入图片说明](https://foruda.gitee.com/images/1673878701979850021/7800ed8f_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1673878710692561152/909ceb80_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1673878802021641171/6133b1c3_8668676.png "屏幕截图")


![输入图片说明](https://foruda.gitee.com/images/1673878818585969002/da148a8d_8668676.png "屏幕截图")

i9上的
![输入图片说明](https://foruda.gitee.com/images/1673878865426033034/21eb1d9f_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1673878910821841130/ef8d49b3_8668676.png "屏幕截图")

高度在几十米左右
![输入图片说明](https://foruda.gitee.com/images/1673878983952103585/689a18c0_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1673879008763078059/edb12e0d_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1673879021012080381/ef2f5055_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1673879067739780713/18599a22_8668676.png "屏幕截图")、

![输入图片说明](https://foruda.gitee.com/images/1673879143238487109/05586fdf_8668676.png "屏幕截图")

我所有的工作都开源
![输入图片说明](https://foruda.gitee.com/images/1673879151233926805/3c500bab_8668676.png "屏幕截图")


![输入图片说明](https://foruda.gitee.com/images/1673879189341891765/3485cd73_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1673879323752128922/f8a16108_8668676.png "屏幕截图")


![输入图片说明](https://foruda.gitee.com/images/1673879472046467155/484c1180_8668676.png "屏幕截图")


R3LIVE更像视觉里面的直接法，直接拿RGB信息去做。


激光打到玻璃上，一种直接反射，一种透视过去。
有玻璃的场景，激光雷达还是个很难的，可以用相机用learning的方法把玻璃检测出来。


张富老师人还是比较nice的


个人和学术上的使用可以完全运行了（不用经过我们的运行），做产品化的话，量产产品，是需要征得学校技术转移部门的许可，不然可能有法律上的问题，当然我只是个写代码的，具体也不清楚。
![输入图片说明](https://foruda.gitee.com/images/1673880149127497963/3922f6f1_8668676.png "屏幕截图")


改善R3LIVE内存可以把距离当前远的帧就丢掉。

![输入图片说明](https://foruda.gitee.com/images/1673880287389725056/97409e4a_8668676.png "屏幕截图")


不要超过5ms左右，在线估计可以纠正回来很大概率。
![输入图片说明](https://foruda.gitee.com/images/1673880374308015513/00fdedb8_8668676.png "屏幕截图")


再有什么问题可以发邮件问问。


结束了，我听了将近两个小时。
![输入图片说明](https://foruda.gitee.com/images/1673880472335702905/903111be_8668676.png "屏幕截图")