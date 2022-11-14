自己部署编译了下
![输入图片说明](https://foruda.gitee.com/images/1664725797510499692/4ac9e601_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1664725767870555566/2e5cbb7e_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1664725904230737624/7c7c9b24_8668676.png "屏幕截图")
https://blog.csdn.net/u010420283/article/details/112787685
![输入图片说明](https://foruda.gitee.com/images/1664725985962872602/b33371ea_8668676.png "屏幕截图")
https://www.thinbug.com/q/16868230
![输入图片说明](https://foruda.gitee.com/images/1664725965818240069/72aff2d2_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1664726042395928485/df0eac6f_8668676.png "屏幕截图")
我现在加上#include <vector>
![输入图片说明](https://foruda.gitee.com/images/1664726070808654110/78f0d6b9_8668676.png "屏幕截图")
这么改完再catkin_make就可以百分之百编译通过了
![输入图片说明](https://foruda.gitee.com/images/1664727175770854920/70f74844_8668676.png "屏幕截图")


工作空间的src下就这两个文件夹
![输入图片说明](https://foruda.gitee.com/images/1664727236581295106/f4d606b4_8668676.png "屏幕截图")


自己想基于bag包运行跑一下
![输入图片说明](https://foruda.gitee.com/images/1664730124194523868/bf13de1b_8668676.png "屏幕截图")

会不会是opencv版本的问题
![输入图片说明](https://foruda.gitee.com/images/1664730857919441443/bf669912_8668676.png "屏幕截图")

https://www.codenong.com/js6fe251c80579/
![输入图片说明](https://foruda.gitee.com/images/1664733342277739217/6bf466a9_8668676.png "屏幕截图")

这里需要改下路径赋值，否则跑不起来的
![输入图片说明](https://foruda.gitee.com/images/1664735376931373673/eca298a4_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1664735413734527521/ede9a15c_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1664735811848899600/3355287c_8668676.png "屏幕截图")
改了之后还需要注意重新catkin_make才能生效
![输入图片说明](https://foruda.gitee.com/images/1664735545480246013/4740b334_8668676.png "屏幕截图")

再运行rosrun structural_vio vins_node 就不会报之前那样的错误了，这里没有跑起来是说没有找到一个bag包
![输入图片说明](https://foruda.gitee.com/images/1664735830046400333/753a0d59_8668676.png "屏幕截图")

代码里搜了下确实写死了一个bag包的路径，那我改为我实际bag包的路径看看
![输入图片说明](https://foruda.gitee.com/images/1664735910868599372/605c5217_8668676.png "屏幕截图")
这还有一处也需要改
![输入图片说明](https://foruda.gitee.com/images/1664736136567920811/9ebdb161_8668676.png "屏幕截图")
否则会有这个报错
![输入图片说明](https://foruda.gitee.com/images/1664736194822352242/ed68c6a0_8668676.png "屏幕截图")


改完后重新编译再运行rosrun structural_vio vins_node，再把bag跑也放起来，没有出现语法上的报错了，这个挂掉可能是我自己笔记本性能不行。
![输入图片说明](https://foruda.gitee.com/images/1664736382238511097/425362cc_8668676.png "屏幕截图")


line_feature 这个起不来应该没有关系，这个应该是对应PL-VIO的。而我看作者的测试记录都是起vins的就可以了
https://gitee.com/maxibooksiyi/Notes/blob/master/%E7%AC%94%E8%AE%B0%E6%96%87%E6%A1%A3/%E5%B0%8F%E8%A7%85%E6%B5%8B%E8%AF%95.md

我发现在公司更好的笔记本上运行还是报段错误 核心已转存储

会不会因为我同时都去打开一个bag包了啊。


应该就是bag包加载这块出了问题。
![输入图片说明](https://foruda.gitee.com/images/1664775091478170324/457029aa_8668676.png "屏幕截图")


果然那个线的bag包里的话题是这个功能包发出来的，看来还得先用这个功能包录一个包啊。
![输入图片说明](https://foruda.gitee.com/images/1664776570931121452/ec1c4f17_8668676.png "屏幕截图")

这个也是先读取bag包
![输入图片说明](https://foruda.gitee.com/images/1664776918489855986/75c27432_8668676.png "屏幕截图")

这两处都需要改
![输入图片说明](https://foruda.gitee.com/images/1664777410293771123/9f0ff6a9_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1664777636429158613/9533f438_8668676.png "屏幕截图")


![输入图片说明](https://foruda.gitee.com/images/1664777754467160650/30975004_8668676.png "屏幕截图")


但是起线检测的这个总是会有opencv的报错
![输入图片说明](https://foruda.gitee.com/images/1664777943643690607/c8f71e6a_8668676.png "屏幕截图")



怀疑是eadparameter那个函数出了问题
![输入图片说明](https://foruda.gitee.com/images/1664780620125054453/15ad20e2_8668676.png "屏幕截图")


应该是这里参数读取出问题
![输入图片说明](https://foruda.gitee.com/images/1664781221095264437/f93dcbda_8668676.png "屏幕截图")



这种的配置文件里面才有这个矩阵
![输入图片说明](https://foruda.gitee.com/images/1664781822148644895/d5e04e07_8668676.png "屏幕截图")


我自己手动在这个配置yaml文件里面加上这个矩阵后
![输入图片说明](https://foruda.gitee.com/images/1664782422525321728/489a5a3a_8668676.png "屏幕截图")
再运行就运行得起来了。
![输入图片说明](https://foruda.gitee.com/images/1664782434029947390/64b61c52_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1664782496308963241/514937f7_8668676.png "屏幕截图")

把时间戳这里改为对应得之后,imu数据加载得出来了，最湖挂掉了难道是因为算力不够？
![输入图片说明](https://foruda.gitee.com/images/1664783017674399442/9a22c7b3_8668676.png "屏幕截图")

```
maxi@maxi:~/SLC-VIO_ws/src/line_feature/launch$ source ~/SLC-VIO_ws/devel/setup.bash
maxi@maxi:~/SLC-VIO_ws/src/line_feature/launch$ roslaunch euroc_line_maxitest.launch
```

![输入图片说明](https://foruda.gitee.com/images/1664783003462567791/488a2d48_8668676.png "屏幕截图")

换到公司性能更强的笔记本上也还是挂掉了。。。。


上回这么挂掉似乎是在2566板卡上跑二维码检测，是不是因为都用到了多线程。

```
[linefeature_tracker-1] process has died [pid 18093, exit code -11, cmd /home/maxi/SLC-VIO_ws/devel/lib/line_feature_tracker/LineFeature_tracker __name:=linefeature_tracker __log:=/home/maxi/catkin_ws2/log/a24a1904-42e2-11ed-96c6-3c6aa712cb18/linefeature_tracker-1.log].
log file: /home/maxi/catkin_ws2/log/a24a1904-42e2-11ed-96c6-3c6aa712cb18/linefeature_tracker-1*.log

```

百度这个 exit code -11 的报错还真的是不少的，之前3566上跑二维码检测就是的，明明其他平台上OK，在这上面就报错，会不会是环境问题，作者当时是不是可能用的Ubuntu16.04?
https://blog.csdn.net/qq_43536313/article/details/107764000
![输入图片说明](https://foruda.gitee.com/images/1665022430170545675/38e53777_8668676.png "屏幕截图")
https://blog.csdn.net/qq_38204686/article/details/116377795?spm=1001.2101.3001.6661.1&utm_medium=distribute.pc_relevant_t0.none-task-blog-2%7Edefault%7ECTRLIST%7ERate-1-116377795-blog-107764000.pc_relevant_layerdownloadsortv1&depth_1-utm_source=distribute.pc_relevant_t0.none-task-blog-2%7Edefault%7ECTRLIST%7ERate-1-116377795-blog-107764000.pc_relevant_layerdownloadsortv1&utm_relevant_index=1
![输入图片说明](https://foruda.gitee.com/images/1665022449536514428/86a299f2_8668676.png "屏幕截图")



确实我把这句注释掉了，再运行，就不会挂掉了
![输入图片说明](https://foruda.gitee.com/images/1665027699223722427/d7d006aa_8668676.png "屏幕截图")

std::thread是写多线程的时候用的
![输入图片说明](https://foruda.gitee.com/images/1665027765603437904/20108b1b_8668676.png "屏幕截图")

https://gitee.com/maxibooksiyi/Notes/blob/master/catkin_make_m/git_log
![输入图片说明](https://foruda.gitee.com/images/1665028108626160755/15258bf9_8668676.png "屏幕截图")


![输入图片说明](https://foruda.gitee.com/images/1665028897546513389/752ed793_8668676.png "屏幕截图")

说明在那个多线程里面，还是运行到了这一句的。
![输入图片说明](https://foruda.gitee.com/images/1665028946875145052/067d6149_8668676.png "屏幕截图")


这里也运行到了
![输入图片说明](https://foruda.gitee.com/images/1665029240883648040/3f7b1616_8668676.png "屏幕截图")

确实就可以通过自己加终端打印，看看，到底是在哪一步挂掉了，目前可以定位到就是这里挂掉了。
![输入图片说明](https://foruda.gitee.com/images/1665029662978827381/5a5044bb_8668676.png "屏幕截图")

就是这个函数
![输入图片说明](https://foruda.gitee.com/images/1665029780391323210/ce41a9e8_8668676.png "屏幕截图")

多线程里面再套多线程
![输入图片说明](https://foruda.gitee.com/images/1665030150398573703/eec082db_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1665030949138489865/193c9524_8668676.png "屏幕截图")

进一步定位到这里
![输入图片说明](https://foruda.gitee.com/images/1665031064556806947/25a2b748_8668676.png "屏幕截图")

把这两句注释掉再运行可以推进到这里
![输入图片说明](https://foruda.gitee.com/images/1665031524302541808/dd1d1c14_8668676.png "屏幕截图")

这代码是PL-VINS里面就这么写的啊
![输入图片说明](https://foruda.gitee.com/images/1665031957451487585/94b8f82e_8668676.png "屏幕截图")

https://blog.csdn.net/ydy1107/article/details/121337321
![输入图片说明](https://foruda.gitee.com/images/1665032268592628237/154adabf_8668676.png "屏幕截图")
https://wenku.baidu.com/view/8b1a3f075a0102020740be1e650e52ea5518ceaf.html
![输入图片说明](https://foruda.gitee.com/images/1665032667229985855/8de39231_8668676.png "屏幕截图")

是不是我什么相机IMU外参没有给正确？

https://blog.csdn.net/qq_41861406/article/details/124668170
![输入图片说明](https://foruda.gitee.com/images/1665033193515081341/ad7cad08_8668676.png "屏幕截图")

我暂时注释掉cv::remap那两句，直接对两个img img_right赋值，也就是不经过重映射赋值了，重新编译再运行终于有前进了！！！！说明确实就是cv::remap的锅！！！！！
![](https://foruda.gitee.com/images/1665038374012461112/a3faa467_8668676.png "屏幕截图")

这步的挂解决了，但是运行完到maxitest 0后面又出现节点挂掉了，真的是一点一点地调啊。。。。
![输入图片说明](https://foruda.gitee.com/images/1665038475997931922/a1907f11_8668676.png "屏幕截图")

经过打印判断应该是灭点检测这里挂掉，话说为什么这么容易挂掉，是我电脑内存不够了么。真的是太容易挂掉了。
![输入图片说明](https://foruda.gitee.com/images/1665038906800645450/06fca25a_8668676.png "屏幕截图")

或者是不是我的bag包没有下对
我换为MH_01_easy.bag，运行后还是这样.....
![输入图片说明](https://foruda.gitee.com/images/1665045698750842040/c62ba110_8668676.png "屏幕截图")



20221009
是不是这个没有被赋值啊
![输入图片说明](https://foruda.gitee.com/images/1665322470362339263/4fa6098d_8668676.png "屏幕截图")