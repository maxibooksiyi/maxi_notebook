

```
sudo apt-get install python3-catkin-tools python3-vcstool python3-osrf-pycommon
sudo apt-get install libglew-dev libopencv-dev libyaml-cpp-dev 
sudo apt-get install libblas-dev liblapack-dev libsuitesparse-dev
```


```
mkdir svo_ws && cd svo_ws
# see below for the reason for specifying the eigen path
catkin config --init --mkdirs --extend /opt/ros/<ROS-DISTRO> --cmake-args -DCMAKE_BUILD_TYPE=Release -DEIGEN3_INCLUDE_DIR=/usr/include/eigen3
```


catkin build
![输入图片说明](https://foruda.gitee.com/images/1688994546680006744/77f96bc1_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1688994852601617560/353bf8f7_8668676.png "屏幕截图")
https://blog.csdn.net/weixin_41821317/article/details/122439795
![输入图片说明](https://foruda.gitee.com/images/1688994919066208310/988aff3a_8668676.png "屏幕截图")

这里说可以在非x86系统上移除掉这些
https://github.com/koide3/ndt_omp/issues/15
![输入图片说明](https://foruda.gitee.com/images/1688994951454456056/1f05839d_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1688995020474617345/24af2ef7_8668676.png "屏幕截图")

把那几个去掉再编译又有这几个报红。
![输入图片说明](https://foruda.gitee.com/images/1688995119943929219/c227518e_8668676.png "屏幕截图")

这有个报红Git下载失败，这个好说，连个xi you
![输入图片说明](https://foruda.gitee.com/images/1688995198335636776/79ec0424_8668676.png "屏幕截图")

我看有人在fast_neon仓库说在arm编译不通过的问题
https://github.com/uzh-rpg/fast_neon/issues/2
![输入图片说明](https://foruda.gitee.com/images/1688996959646561511/55f1d30c_8668676.png "屏幕截图")
确实有人在NX上编译SVO2.0 也是遇到fast_neon的编译报错，看来之前有人尝试在NX上装SVO2.0
https://github.com/uzh-rpg/rpg_svo_pro_open/issues/9
![输入图片说明](https://foruda.gitee.com/images/1689082625271824715/14796adb_8668676.png "屏幕截图")
我看有这么一个分支到时候试试
![输入图片说明](https://foruda.gitee.com/images/1688997072395408293/f23376e5_8668676.png "屏幕截图")

https://www.zhihu.com/question/21381796
![输入图片说明](https://foruda.gitee.com/images/1689132492292870205/9eaa5005_8668676.png "屏幕截图")

第12个包感觉编译的时间好长
![输入图片说明](https://foruda.gitee.com/images/1688998744934531308/c61e5297_8668676.png "屏幕截图")

时间太长，我暂时先中止，明天再弄
![输入图片说明](https://foruda.gitee.com/images/1689000612793681980/9fb3cc98_8668676.png "屏幕截图")

fast_neon替换为test/aarch64-compilation分支后重新编译
![输入图片说明](https://foruda.gitee.com/images/1689055151656279664/9de00258_8668676.png "屏幕截图")
这个是连不上Github出现的报错
![输入图片说明](https://foruda.gitee.com/images/1689055232371522562/b2731169_8668676.png "屏幕截图")
fast_neon的编译应该是没有报错了，但是这里编译了三个多小时还没有编译完
![](https://foruda.gitee.com/images/1689068654833609848/c3664f76_8668676.png "屏幕截图")

应该还在编译，因为我看CPU还在占用
![输入图片说明](https://foruda.gitee.com/images/1689076221931384454/faeed206_8668676.png "屏幕截图")

SVO似乎是有在TX1上部署的
![输入图片说明](https://foruda.gitee.com/images/1689082775067245046/f4bf4842_8668676.png "屏幕截图")

从这可以看出有人在NX上部署了SVO2.0
https://github.com/uzh-rpg/rpg_svo_pro_open/pull/23
![输入图片说明](https://foruda.gitee.com/images/1689083284395572482/aec514f8_8668676.png "屏幕截图")

编译了20个小时还是没有结束，不管了
![输入图片说明](https://foruda.gitee.com/images/1689129855489005498/646e06c8_8668676.png "屏幕截图")

ctrl c掉了
![输入图片说明](https://foruda.gitee.com/images/1689129991257847051/67d7e21c_8668676.png "屏幕截图")

编译失败基本都是因为这个github下不下来
![输入图片说明](https://foruda.gitee.com/images/1689131017138321670/8b3ae545_8668676.png "屏幕截图")


他们这些仓库确实是奇怪，克隆下来里面没什么东西，cmakelists里面反而还有个Github链接。
![输入图片说明](https://foruda.gitee.com/images/1689147175061499401/4b16e42d_8668676.png "屏幕截图")

现在再Orin NX上配好V P N之后，现在是连得上，但是没有权限。这个问题Ubuntu电脑上也有
![输入图片说明](https://foruda.gitee.com/images/1689171645841886894/1faac361_8668676.png "屏幕截图")


实在搞不定要么换个思路，改,github地址为gitee,还得是公开仓库的Gitee

既然git clone https://github.com和 git clone git@github.com 本质差不多，没有多克隆什么东西，要么就改为Gitee的吧
![输入图片说明](https://foruda.gitee.com/images/1689221395106737409/292d0fc1_8668676.png "屏幕截图")

https://github.com/uzh-rpg/rpg_svo_pro_open
![输入图片说明](https://foruda.gitee.com/images/1689221833691357287/51e2f441_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1689221825792135022/b8e99e98_8668676.png "屏幕截图")
git@github.com:dorian3d/DBoW2.git
![输入图片说明](https://foruda.gitee.com/images/1689227522513583081/86dc13e1_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1689227679445728125/c4112d82_8668676.png "屏幕截图")
https://github.com/gflags/gflags/archive/v2.2.1.zip
https://github.com/google/glog/archive/v${VERSION}.zip
![输入图片说明](https://foruda.gitee.com/images/1689227730473624722/1206aa0f_8668676.png "屏幕截图")
https://github.com/ceres-solver/ceres-solver.git
![输入图片说明](https://foruda.gitee.com/images/1689228306719901017/5f0fba4d_8668676.png "屏幕截图")

应该就是这几个要替换
git@github.com:dorian3d/DBoW2.git
https://github.com/gflags/gflags/archive/v2.2.1.zip
https://github.com/google/glog/archive/v${VERSION}.zip
https://github.com/ceres-solver/ceres-solver.git、



https://github.com/gflags/gflags/archive/v2.2.1.zip
https://gitee.com/maxibooksiyi/gflags/archive/v2.2.1.zip
这个似乎还不太好处理，还没法gitee替换掉
![输入图片说明](https://foruda.gitee.com/images/1689229987754907253/83d9f1c3_8668676.png "屏幕截图")

我发现可以用Github镜像网站的形式去下载
https://developer.aliyun.com/article/1178146
![输入图片说明](https://foruda.gitee.com/images/1689234156647251554/1da16c0b_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1689234145593313046/d41bb255_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1689234371368736070/ea0f0d86_8668676.png "屏幕截图")

四处cmakelists里带有Github地址的改为这样
![输入图片说明](https://foruda.gitee.com/images/1689234954107087789/00e07e1a_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1689234938853349530/f1d41107_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1689234925621288642/783d9beb_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1689234915882854544/8df53523_8668676.png "屏幕截图")

现在似乎没有出现和Github相关的爆红的，出现了cv_brigde相关的报红，有两个
![输入图片说明](https://foruda.gitee.com/images/1689234864396361424/c49fdc5f_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1689234853309839958/c27245da_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1689234995620843102/eee6bde5_8668676.png "屏幕截图")

我在catkin_simple功能包的cmakelists里面加上这一句看看
set(cv_bridge_DIR /home/nvidia/cv_bridge_ws/devel/share/cv_bridge/cmake)
![输入图片说明](https://foruda.gitee.com/images/1689235794810892195/f39e621e_8668676.png "屏幕截图")

再catkin build还是出现了
![输入图片说明](https://foruda.gitee.com/images/1689236088745504269/59df1234_8668676.png "屏幕截图")

我这应该算是按照他提的要求做了呀
![输入图片说明](https://foruda.gitee.com/images/1689236208582371270/a8e08183_8668676.png "屏幕截图")


这也加一句试试看
![输入图片说明](https://foruda.gitee.com/images/1689236786343849296/2966d645_8668676.png "屏幕截图")

再catkin build 这回好像就没有报cv_bridge的错了，现在报这个了，这个之前编译fast遇到过
![输入图片说明](https://foruda.gitee.com/images/1689237114612133844/38c4e5ae_8668676.png "屏幕截图")

是SVO里的代码，似乎还不好动
![输入图片说明](https://foruda.gitee.com/images/1689237453342704033/d0cae084_8668676.png "屏幕截图")

但是我看对应cmakelists里面有区分吧，ARM不运行那个
![输入图片说明](https://foruda.gitee.com/images/1689237530469239610/c2265d9e_8668676.png "屏幕截图")

是可以通过一个宏定义来选的
![输入图片说明](https://foruda.gitee.com/images/1689237635565217877/266ae265_8668676.png "屏幕截图")
我干脆先把那个ELSE注释掉把，不选择了，直接运行ARM选项里面的
![输入图片说明](https://foruda.gitee.com/images/1689237799528477078/82a5148e_8668676.png "屏幕截图")
这么改回再catkin build有这个报错
![输入图片说明](https://foruda.gitee.com/images/1689238111756996783/a7513ece_8668676.png "屏幕截图")

那就不加试试？
https://blog.csdn.net/weixin_34296641/article/details/93516748
![输入图片说明](https://foruda.gitee.com/images/1689238194751012358/598fb97f_8668676.png "屏幕截图")

那我再进一步注释这一句
![输入图片说明](https://foruda.gitee.com/images/1689238253185512197/714971e1_8668676.png "屏幕截图")

再catkin build没有出现上面的报错，但是出现这样的报错
![输入图片说明](https://foruda.gitee.com/images/1689238589173745344/b102dd9a_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1689238633107543216/f7e802f8_8668676.png "屏幕截图")

use copy-assignment or copy-initialization instead [-Werror=class-memaccess]
https://blog.csdn.net/llm_hao/article/details/124592044
![输入图片说明](https://foruda.gitee.com/images/1689244482014717181/09f9c418_8668676.png "屏幕截图")
https://www.cnblogs.com/saikaimei/p/14396369.html
![输入图片说明](https://foruda.gitee.com/images/1689244633573331379/600d2a56_8668676.png "屏幕截图")

https://blog.csdn.net/llm_hao/article/details/124315503
![输入图片说明](https://foruda.gitee.com/images/1689245199901829142/785c24e8_8668676.png "屏幕截图")

我想先粗暴解决下这个，那如何加这个编译选项呢？在哪里加呢？
![输入图片说明](https://foruda.gitee.com/images/1689245914950695215/415c6880_8668676.png "屏幕截图")

https://blog.csdn.net/fuhanghang/article/details/130383032
![输入图片说明](https://foruda.gitee.com/images/1689245976423280718/ffa60cee_8668676.png "屏幕截图")

https://bbs.csdn.net/topics/392137961
![输入图片说明](https://foruda.gitee.com/images/1689246185288791089/f2f1407d_8668676.png "屏幕截图")

https://blog.csdn.net/bandaoyu/article/details/115165199
![输入图片说明](https://foruda.gitee.com/images/1689252800676551235/4f85d2f5_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1689252790362433236/33804f6a_8668676.png "屏幕截图")


```
Errors     << vikit_common:make /home/nvidia/svo_ws/logs/vikit_common/build.make.000.log
In file included from /home/nvidia/opencv341/opencv/modules/core/include/opencv2/core/core_c.h:48,
                 from /home/nvidia/opencv341/opencv/modules/core/include/opencv2/core/utility.hpp:1237,
                 from /home/nvidia/opencv341/opencv/modules/core/include/opencv2/core.hpp:3261,
                 from /home/nvidia/opencv341/opencv/modules/core/include/opencv2/core/core.hpp:48,
                 from /home/nvidia/svo_ws/src/rpg_svo_pro_open/vikit/vikit_common/include/vikit/homography_decomp.h:50,
                 from /home/nvidia/svo_ws/src/rpg_svo_pro_open/vikit/vikit_common/src/homography.cpp:11:
/home/nvidia/opencv341/opencv/modules/core/include/opencv2/core/types_c.h: In copy constructor ‘CvMat::CvMat(const CvMat&)’:
/home/nvidia/opencv341/opencv/modules/core/include/opencv2/core/types_c.h:461:59: error: ‘void* memcpy(void*, const void*, size_t)’ writing to an object of non-trivially copyable type ‘struct CvMat’; use copy-assignment or copy-initialization instead [-Werror=class-memaccess]
  461 |     CvMat(const CvMat& m) { memcpy(this, &m, sizeof(CvMat));}
      |                                                           ^
/home/nvidia/opencv341/opencv/modules/core/include/opencv2/core/types_c.h:423:16: note: ‘struct CvMat’ declared here
  423 | typedef struct CvMat
      |                ^~~~~
In file included from /home/nvidia/opencv341/opencv/modules/core/include/opencv2/core/core_c.h:48,
                 from /home/nvidia/opencv341/opencv/modules/core/include/opencv2/core/utility.hpp:1237,
                 from /home/nvidia/opencv341/opencv/modules/core/include/opencv2/core.hpp:3261,
                 from /home/nvidia/opencv341/opencv/modules/core/include/opencv2/core/core.hpp:48,
                 from /home/nvidia/svo_ws/src/rpg_svo_pro_open/vikit/vikit_common/include/vikit/vision.h:13,
                 from /home/nvidia/svo_ws/src/rpg_svo_pro_open/vikit/vikit_common/src/vision.cpp:8:
/home/nvidia/opencv341/opencv/modules/core/include/opencv2/core/types_c.h: In copy constructor ‘CvMat::CvMat(const CvMat&)’:
/home/nvidia/opencv341/opencv/modules/core/include/opencv2/core/types_c.h:461:59: error: ‘void* memcpy(void*, const void*, size_t)’ writing to an object of non-trivially copyable type ‘struct CvMat’; use copy-assignment or copy-initialization instead [-Werror=class-memaccess]
  461 |     CvMat(const CvMat& m) { memcpy(this, &m, sizeof(CvMat));}
      |                                                           ^
/home/nvidia/opencv341/opencv/modules/core/include/opencv2/core/types_c.h:423:16: note: ‘struct CvMat’ declared here
  423 | typedef struct CvMat
      |                ^~~~~
cc1plus: all warnings being treated as errors
make[2]: *** [CMakeFiles/vikit_common.dir/build.make:146: CMakeFiles/vikit_common.dir/src/vision.cpp.o] Error 1
make[2]: *** Waiting for unfinished jobs....
cc1plus: all warnings being treated as errors
make[2]: *** [CMakeFiles/vikit_common.dir/build.make:76: CMakeFiles/vikit_common.dir/src/homography.cpp.o] Error 1
make[1]: *** [CMakeFiles/Makefile2:600: CMakeFiles/vikit_common.dir/all] Error 2
make: *** [Makefile:146: all] Error 2

```

CPPFLAGS 是makefile的编译选项  cmakelists和makefile又是什么关系
![输入图片说明](https://foruda.gitee.com/images/1689482813304596642/2463f7a6_8668676.png "屏幕截图")

就是基于cmakelists生成的makefile
![输入图片说明](https://foruda.gitee.com/images/1689482892189989789/22f8b544_8668676.png "屏幕截图")



![输入图片说明](https://foruda.gitee.com/images/1689484848341101012/16035ac2_8668676.png "屏幕截图")

加个这个看看
![输入图片说明](https://foruda.gitee.com/images/1689485314306924714/ddc0516c_8668676.png "屏幕截图")
再catkin build好像还是有
![](https://foruda.gitee.com/images/1689485379529030877/574917ee_8668676.png "屏幕截图")

我又问了下chatgpt
![输入图片说明](https://foruda.gitee.com/images/1689485836569760589/35e56a42_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1689485846096724717/8bf9a982_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1689485857100830999/c4f7604d_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1689485822784185611/dc8d3d53_8668676.png "屏幕截图")

再catkin build，修改了cmakelists的vikit_common功能包编译通过了vikit_cameras功能包出现了相同的报错，我对应也改一下cmakelists
![输入图片说明](https://foruda.gitee.com/images/1689486202846709707/e2c5d632_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1689486369555079467/2285008e_8668676.png "屏幕截图")

再catkin build，vikit_cameras功能包没问题了vikit_ros出现相同报错，看来都得改？
![输入图片说明](https://foruda.gitee.com/images/1689486434211697071/c83542cd_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1689486497635526201/4209fe9d_8668676.png "屏幕截图")

接着轮到svo_common功能包报这个错，那继续改。
![输入图片说明](https://foruda.gitee.com/images/1689486804303346725/e6003f01_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1689486858264983738/e209ea4e_8668676.png "屏幕截图")

接着轮到svo_test_utils功能包和svo_pgo功能包
![输入图片说明](https://foruda.gitee.com/images/1689486972661494501/8f9a4d9f_8668676.png "屏幕截图")
![](https://foruda.gitee.com/images/1689487065303398497/38ff65d6_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1689487029974497184/c9c402da_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1689487097264832038/f060f6d4_8668676.png "屏幕截图")

然后是svo_direct功能包
![输入图片说明](https://foruda.gitee.com/images/1689487249048779384/39335778_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1689487300220692528/acf3086f_8668676.png "屏幕截图")

然后是svo_online_loopclosing功能包
![输入图片说明](https://foruda.gitee.com/images/1689487359478317435/c7fc233b_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1689487402806701964/8f33171a_8668676.png "屏幕截图")

然后是svo_tracker功能包和svo_img_align功能包
![输入图片说明](https://foruda.gitee.com/images/1689487520696831995/80457404_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1689487754178414051/f959a6e1_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1689487649208577794/c0cc4d66_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1689487693407560506/dbf6dd42_8668676.png "屏幕截图")

这回是svo功能包出现
![输入图片说明](https://foruda.gitee.com/images/1689488021154740801/f2d6fdd9_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1689488060473772502/44972ed2_8668676.png "屏幕截图")

这回是 svo_ceres_backend 功能包
![输入图片说明](https://foruda.gitee.com/images/1689488215511715437/93b6d218_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1689488256835970509/853feff2_8668676.png "屏幕截图")

这回是svo_ros包
![输入图片说明](https://foruda.gitee.com/images/1689488674602130256/d084a31b_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1689488708814431083/e886c736_8668676.png "屏幕截图")

这回真正完整编译完了！！！！
![输入图片说明](https://foruda.gitee.com/images/1689488882713504765/ce1ebac8_8668676.png "屏幕截图")


```
roslaunch svo_ros euroc_vio_stereo.launch    //注意先source
rosbag play MH_01_easy.bag
```

在Orin NX上基于euroc数据集跑了SVO2.0是OK的
![输入图片说明](https://foruda.gitee.com/images/1689489451708503767/a5720ed1_8668676.png "屏幕截图")


```
roslaunch svo_ros d435i_office_stereo.launch    //注意先source
rosbag play maxi_d435i_20221017_1.bag
```

在Orin NX上基于D435i的bag包跑了SVO2.0是OK的,而且跑的那个长直走廊的，110米下来累计偏差3米多，这个比vins好！！！！也比PL-VIO好。
而且我发现SVO2.0似乎是带有一些线特征的检测的
![输入图片说明](https://foruda.gitee.com/images/1689489764901141445/096726fe_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1689489862340664709/7f96147d_8668676.png "屏幕截图")


上面那些操作都是我先在3521系统上进行尝试部署先的，后面再在3531系统上去部署。