自己尝试进行SVO2.0的安装

我首先参考这个教程
https://blog.csdn.net/qq_39441268/article/details/120674076?spm=1001.2101.3001.6650.17&utm_medium=distribute.pc_relevant.none-task-blog-2%7Edefault%7EBlogCommendFromBaidu%7ERate-17-120674076-blog-121655393.235%5Ev38%5Epc_relevant_sort_base1&depth_1-utm_source=distribute.pc_relevant.none-task-blog-2%7Edefault%7EBlogCommendFromBaidu%7ERate-17-120674076-blog-121655393.235%5Ev38%5Epc_relevant_sort_base1&utm_relevant_index=19


```
sudo apt-get install python-catkin-tools python-vcstool
sudo apt-get install libglew-dev libopencv-dev libyaml-cpp-dev 
sudo apt-get install libblas-dev liblapack-dev libsuitesparse-dev
```


![输入图片说明](https://foruda.gitee.com/images/1688735645621308033/8aa512f6_8668676.png "屏幕截图")

我发现这就是SVO2.0官方给的部署步骤
![输入图片说明](https://foruda.gitee.com/images/1688787837465502625/fe2438cd_8668676.png "屏幕截图")

https://www.yii666.com/blog/501731.html?action=onAll
![输入图片说明](https://foruda.gitee.com/images/1688794879743341653/6be5fa3c_8668676.png "屏幕截图")

他们说的其实就是指这个文件，现在知道他们所说的改是改什么了
![输入图片说明](https://foruda.gitee.com/images/1688794910976971879/06ba54a3_8668676.png "屏幕截图")

注意这些依赖库和SVO是平级关系，都放在src文件夹下
https://blog.csdn.net/iwanderu/article/details/126557733
![输入图片说明](https://foruda.gitee.com/images/1688795168355146079/f333477c_8668676.png "屏幕截图")

https://blog.csdn.net/qq_43111963/article/details/119786538?spm=1001.2101.3001.6650.7&utm_medium=distribute.pc_relevant.none-task-blog-2%7Edefault%7EBlogCommendFromBaidu%7ERate-7-119786538-blog-126557733.235%5Ev38%5Epc_relevant_sort_base1&depth_1-utm_source=distribute.pc_relevant.none-task-blog-2%7Edefault%7EBlogCommendFromBaidu%7ERate-7-119786538-blog-126557733.235%5Ev38%5Epc_relevant_sort_base1&utm_relevant_index=8
![输入图片说明](https://foruda.gitee.com/images/1688795264160337320/3d339509_8668676.png "屏幕截图")

看yaml文件里面第一个要下载的
还真有个catkin/catkin_simple的仓库
https://github.com/catkin/catkin_simple
![输入图片说明](https://foruda.gitee.com/images/1688830659755834465/5a0a5639_8668676.png "屏幕截图")

用xiyou把ubuntu端的V 配好，现在git clone OK了
![输入图片说明](https://foruda.gitee.com/images/1688833270875563534/0a25e81b_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1688833307102711696/1c3aa14a_8668676.png "屏幕截图")

这样我就很快把yaml文件里面要下的仓库都下完了
![输入图片说明](https://foruda.gitee.com/images/1688833980907268714/09bb2dc9_8668676.png "屏幕截图")

然后安装官方文档以及其他人的教程，再运行一个这个 touch minkindr/minkindr_python/CATKIN_IGNORE  虽然我也不知道做什么用的
![输入图片说明](https://foruda.gitee.com/images/1688834138053681920/193bfc53_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1688834147145600333/e693b71f_8668676.png "屏幕截图")

再接着是这步下载词袋，也是官方教程里的步骤，我看别人挺顺利的，
https://blog.csdn.net/qq_43111963/article/details/119786538?spm=1001.2101.3001.6650.7&utm_medium=distribute.pc_relevant.none-task-blog-2%7Edefault%7EBlogCommendFromBaidu%7ERate-7-119786538-blog-126557733.235%5Ev38%5Epc_relevant_sort_base1&depth_1-utm_source=distribute.pc_relevant.none-task-blog-2%7Edefault%7EBlogCommendFromBaidu%7ERate-7-119786538-blog-126557733.235%5Ev38%5Epc_relevant_sort_base1&utm_relevant_index=8
![输入图片说明](https://foruda.gitee.com/images/1688834217104074575/ce3f14a1_8668676.png "屏幕截图")
https://github.com/uzh-rpg/rpg_svo_pro_open/tree/master
![输入图片说明](https://foruda.gitee.com/images/1688834224071367469/67c2cdcd_8668676.png "屏幕截图")


![输入图片说明](https://foruda.gitee.com/images/1688834332554202676/87d0ac2b_8668676.png "屏幕截图")
这个现在也下完了
![输入图片说明](https://foruda.gitee.com/images/1688900250964947740/8b550d6d_8668676.png "屏幕截图")

接着我看有两篇博客都说到了这个
https://blog.csdn.net/iwanderu/article/details/126557733
![输入图片说明](https://foruda.gitee.com/images/1688900511925660935/f8c134e0_8668676.png "屏幕截图")
https://blog.csdn.net/qq_43111963/article/details/119786538?spm=1001.2101.3001.6650.7&utm_medium=distribute.pc_relevant.none-task-blog-2%7Edefault%7EBlogCommendFromBaidu%7ERate-7-119786538-blog-126557733.235%5Ev38%5Epc_relevant_sort_base1&depth_1-utm_source=distribute.pc_relevant.none-task-blog-2%7Edefault%7EBlogCommendFromBaidu%7ERate-7-119786538-blog-126557733.235%5Ev38%5Epc_relevant_sort_base1&utm_relevant_index=8
![输入图片说明](https://foruda.gitee.com/images/1688900551172893886/ab4161df_8668676.png "屏幕截图")

也就是这个文件
![输入图片说明](https://foruda.gitee.com/images/1688901694226861793/3c1f4174_8668676.png "屏幕截图")


但是我感觉我现在连了xi you 应该不怕这个吧。还是说下的时候需要密钥？

我发觉我现在运行这个命令是可以下载成的。那我暂时先不改看看。
![输入图片说明](https://foruda.gitee.com/images/1688903840213264541/0487015a_8668676.png "屏幕截图")

那我就下一步是进入到编译环节了。都说有两种编译方式，再看官方github里的readme，原来是readme里面就这么说的有两种编译方式，那我就先试一下简单的第一种catkin build
https://github.com/uzh-rpg/rpg_svo_pro_open/tree/master
![输入图片说明](https://foruda.gitee.com/images/1688904376056241562/e250168c_8668676.png "屏幕截图")

出现了一个fail，细看发现这是内存不够卡死报的错。
![输入图片说明](https://foruda.gitee.com/images/1688904740912567897/dfbcf1c3_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1688905015425738677/696053c9_8668676.png "屏幕截图")

之前虚拟机分配的内存是4G，我现在分为8G看看
![输入图片说明](https://foruda.gitee.com/images/1688907405745498524/898e3fb5_8668676.png "屏幕截图")

这回看着似乎全编译完了，总共34个包，处理业务内存不够挂掉，没有因为其他原因编译挂掉或者终止。
![输入图片说明](https://foruda.gitee.com/images/1688908021813687780/cf3ff59c_8668676.png "屏幕截图")
在下面这个人的博客里说是38个包
https://blog.csdn.net/qq_43111963/article/details/119786538?spm=1001.2101.3001.6650.7&utm_medium=distribute.pc_relevant.none-task-blog-2%7Edefault%7EBlogCommendFromBaidu%7ERate-7-119786538-blog-126557733.235%5Ev38%5Epc_relevant_sort_base1&depth_1-utm_source=distribute.pc_relevant.none-task-blog-2%7Edefault%7EBlogCommendFromBaidu%7ERate-7-119786538-blog-126557733.235%5Ev38%5Epc_relevant_sort_base1&utm_relevant_index=8
![输入图片说明](https://foruda.gitee.com/images/1688908058632307151/fce2e393_8668676.png "屏幕截图")


那下一步是不是可以运行bag包了？官方readme 没有找到运行命令，看下面博客说运行命令是这个
https://blog.csdn.net/iwanderu/article/details/126557733
![输入图片说明](https://foruda.gitee.com/images/1688908227598638093/6e220005_8668676.png "屏幕截图")
那我帮个euroc的bag包进去跑试试。


```
roslaunch svo_ros euroc_vio_stereo.launch    //注意先source
rosbag play MH_01_easy.bag
```


![输入图片说明](https://foruda.gitee.com/images/1688909059244511187/29391d10_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1688909188484118597/cda1b7fd_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1688909171257210070/839ebe7a_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1688909236571355913/7c6e8fa0_8668676.png "屏幕截图")
MH_01整个跑完
![输入图片说明](https://foruda.gitee.com/images/1688909251917145851/82fc64b6_8668676.png "屏幕截图")

之前看到一篇博客说SVO是他装过的最难装的代码，差点把我吓到了。
https://blog.csdn.net/iwanderu/article/details/126557733
![输入图片说明](https://foruda.gitee.com/images/1688909636062451573/f2928a48_8668676.png "屏幕截图")


我再试着跑个D435i的包
参考这个仓库 https://gitee.com/maxibooksiyi/SvoPro4Realsense
我再svo_ros对应文件夹下新建了下面两个文件
svo_ros/launch/d435i_office_stereo.launch
svo_ros/param/calib/realsense_stereo.yaml


```
roslaunch svo_ros d435i_office_stereo.launch    //注意先source
rosbag play maxi_d435i_20221017_1.bag
```

真的基于我录的D435i的bag包跑起来了！！！！！！！！！！！！！！！！！！效果还不错看着。
![输入图片说明](https://foruda.gitee.com/images/1688948071956001820/8ca3aeb6_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1688948190444129140/a2af00d3_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1688948281644982572/57539e24_8668676.png "屏幕截图")

跑D435i的bag包的时候，图像话题频率30hz,输出位姿频率15hz。
![输入图片说明](https://foruda.gitee.com/images/1688952706222796164/6d6a9aeb_8668676.png "屏幕截图")

确实好像就是用/svo/pose_imu话题作为最终输出的位姿的，也是rviz里面那个蓝色的大箭头，
![输入图片说明](https://foruda.gitee.com/images/1688953000468255041/3adb4177_8668676.png "屏幕截图")


感觉基本按照官方readme走就没有问题应该
我这个虚拟机ubuntu18.04上的opencv版本是3.2.0
![输入图片说明](https://foruda.gitee.com/images/1688954420457387806/65fce5b5_8668676.png "屏幕截图")