


居然又碰到opencv版本的问题
![输入图片说明](https://foruda.gitee.com/images/1664938601055878826/be395259_8668676.png "屏幕截图")


那要么再单独装个opencv4？

这里显示opencv3.3.1也是可以的
![输入图片说明](https://foruda.gitee.com/images/1664939934713615355/883952a1_8668676.png "屏幕截图")

我暂时改为opencv3.2.0,再cmake .. 现在是显示缺g2o
![输入图片说明](https://foruda.gitee.com/images/1664940035644256250/91913132_8668676.png "屏幕截图")


g2o是要在这个cmakelists里面改
![输入图片说明](https://foruda.gitee.com/images/1664954587043426279/4e7d004e_8668676.png "屏幕截图")
这么改了还是没什么用，

```
list( APPEND CMAKE_MODULE_PATH /home/maxi/ManhattanSLAM/Thirdparty/g2o/cmake_modules )
set(G2O_ROOT /home/maxi/ManhattanSLAM/Thirdparty/g2o/g2o/core)
```

![输入图片说明](https://foruda.gitee.com/images/1664961187029067690/f262ec65_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1664961408011095080/db5f29d4_8668676.png "屏幕截图")


那我自己装下g2o吧
https://www.jianshu.com/p/dd4af1c42b1a
![输入图片说明](https://foruda.gitee.com/images/1664961157236509119/23ea260c_8668676.png "屏幕截图")

g2o按照上面装完了，现在又缺DBoW2
![输入图片说明](https://foruda.gitee.com/images/1664964438162984339/94172bf5_8668676.png "屏幕截图")

https://blog.csdn.net/abcwoabcwo/article/details/108588048
![输入图片说明](https://foruda.gitee.com/images/1664965395458438812/d4f39808_8668676.png "屏幕截图")
按照上面装DBoW2没有问题
![输入图片说明](https://foruda.gitee.com/images/1664965593005277532/e7ba8ee1_8668676.png "屏幕截图")

再去cmake ..     Structure-PLP-SLAM
![输入图片说明](https://foruda.gitee.com/images/1664965656851945740/5931c79d_8668676.png "屏幕截图")

make编译报错
![输入图片说明](https://foruda.gitee.com/images/1664965751729440506/7328b3fc_8668676.png "屏幕截图")

我换成opencv3.3.1再编译还是有这个问题
![输入图片说明](https://foruda.gitee.com/images/1664973736803101552/35bb1b37_8668676.png "屏幕截图")

搜了下这个报错有人遇到过，然后报错也可以去Github里面issue看看有没有类似的
![输入图片说明](https://foruda.gitee.com/images/1665047868939108622/c81b4fb7_8668676.png "屏幕截图")
https://blog.csdn.net/zjf2543771964/article/details/103119548/
![输入图片说明](https://foruda.gitee.com/images/1665047861422572304/a3f40244_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1665056181338021397/fffea891_8668676.png "屏幕截图")
http://www.javashuo.com/article/p-heupamsk-bt.html
![输入图片说明](https://foruda.gitee.com/images/1665056261399214337/a84a3f39_8668676.png "屏幕截图")

可能是DBoW2版本的问题，那我改用ORBSLAM里面的DBoW2看看

没想到这个还没法用sudo make uninstall卸载，那我直接去对应安装目录删掉吧。辛亏当初sudo make install的时候有截图，知道装到哪些目录下面了
![输入图片说明](https://foruda.gitee.com/images/1665049710313055532/8acea465_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1665049916841453700/b2dc64e6_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1665049923262567488/95b837fd_8668676.png "屏幕截图")


出现这个问题极寒头文件路径改为绝对路径
![输入图片说明](https://foruda.gitee.com/images/1665054617884365309/647ae26f_8668676.png "屏幕截图")

但是最终还是有这个问题，用的ORBSLAM3里面DBoW2
![输入图片说明](https://foruda.gitee.com/images/1665054821990408290/c9bfd34a_8668676.png "屏幕截图")


换了个DBoW2，再弄，这个报错过去了
这个DBoW2没法sudo make install ，那就让cmakelists里面指定库文件路径（生成的.so文件在DBoW2/lib文件夹里面，不在build文件夹里面，这个需要注意，也是看来ORBSLAM3的cmakelists发现的DBoW2的头文件和库文件路径），引用头文件的地方改为绝对路径，我是这么做的
http://www.javashuo.com/article/p-heupamsk-bt.html   （因为这里明确说了这个里面的DBoW2添加了loadFromBinaryFile函数）
https://gitee.com/maxibooksiyi/ORB-SLAM2
![输入图片说明](https://foruda.gitee.com/images/1665057159021524776/faa4cfa0_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1665057588740498542/d77b91f1_8668676.png "屏幕截图")
改为绝对路径
![输入图片说明](https://foruda.gitee.com/images/1665057694823451224/ab781cd7_8668676.png "屏幕截图")

继续make出现新的中止原因
![输入图片说明](https://foruda.gitee.com/images/1665058378936675859/2a0a6671_8668676.png "屏幕截图")
‘setprecision’ is not a member of ‘std’ 这应该是个比较常见的问题
![输入图片说明](https://foruda.gitee.com/images/1665058460288715901/8f0d3102_8668676.png "屏幕截图")
https://blog.csdn.net/Quner6/article/details/117639223
![输入图片说明](https://foruda.gitee.com/images/1665058482857573478/2c537771_8668676.png "屏幕截图")
我加了个这个头文件include
![输入图片说明](https://foruda.gitee.com/images/1665058562164786583/617cd2b4_8668676.png "屏幕截图")

继续编译又碰到新的问题中止了
![输入图片说明](https://foruda.gitee.com/images/1665059026379333969/272653b4_8668676.png "屏幕截图")
error: ‘glCopyImageSubDataNV’ was not declared in this scope
百度了一下
https://blog.csdn.net/changym5/article/details/125033110
![输入图片说明](https://foruda.gitee.com/images/1665059085932019275/83a75540_8668676.png "屏幕截图")
https://blog.csdn.net/weixin_44235615/article/details/125636460
![输入图片说明](https://foruda.gitee.com/images/1665059130556561965/8c6156b2_8668676.png "屏幕截图")
https://blog.csdn.net/WYB_2018/article/details/124965045
![输入图片说明](https://foruda.gitee.com/images/1665059172622785065/a1306508_8668676.png "屏幕截图")

在PLPSLAM里的pangolin_viewer对应的cmakelists里面加了下
![输入图片说明](https://foruda.gitee.com/images/1665059719532527238/81c37eac_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1665059759134431372/008dc1f7_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1665059867773118932/a8c615f1_8668676.png "屏幕截图")

记得ORBSLAM3和manhattan的pangolin的版本不一样，这么来回切换过的，对吧。
https://blog.51cto.com/u_15262460/2883153
![输入图片说明](https://foruda.gitee.com/images/1665061256106055381/1be23700_8668676.png "屏幕截图")

我locate pangolin
![输入图片说明](https://foruda.gitee.com/images/1665061333134756887/17814a29_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1665061351232651884/775e4740_8668676.png "屏幕截图")

我把cmakelists原来这块的pangolin去掉再make就好了，我也是奇怪，不应该是找pangolin库么，写${Pangolin_LIBRARIES}才是，为什么写个pangolin，我之前是加上了${Pangolin_LIBRARIES}但是没删掉pangolin，现在删掉了再编译这块就过了
![输入图片说明](https://foruda.gitee.com/images/1665062425002693372/7e1f2370_8668676.png "屏幕截图")
至少pangolin_viewer现在编译生成了，我没有动Pangolin的本身的安装，按理也不需要动
当然出现了新的报错看看，难道又是DBoW2出问题了？
![输入图片说明](https://foruda.gitee.com/images/1665062536953741844/f855d1e0_8668676.png "屏幕截图")

https://blog.csdn.net/weixin_44401286/article/details/111468851
![输入图片说明](https://foruda.gitee.com/images/1665065301153547881/d25ff69a_8668676.png "屏幕截图")

应该是因为我的DBoW2没有装到系统目录下面。
https://blog.csdn.net/chishuideyu/article/details/77189561
![输入图片说明](https://foruda.gitee.com/images/1665066764836178126/497d61f7_8668676.png "屏幕截图")

https://blog.csdn.net/qq_41685265/article/details/104296344
![输入图片说明](https://foruda.gitee.com/images/1665072500802388964/2185bc6d_8668676.png "屏幕截图")

仔细看问题是出在编译run_euroc_slam_with_line这里，那就是找编译run_euroc_slam_with_line对应的cmakelists，这样试了不行，run_euroc_slam_with_line是link libPLPSLAM,不是直接link libDBoW2.so，所以还是不能在这改，得去PLPSLAM的cmakelists里面改
![输入图片说明](https://foruda.gitee.com/images/1665073139569917901/2b6b1c4d_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1665073120735910471/d87ed150_8668676.png "屏幕截图")

我把libDBoW2.so复制一份到系统目录下看看，这样还是不行
![输入图片说明](https://foruda.gitee.com/images/1665073303768404130/352949a3_8668676.png "屏幕截图")

所以还是回到PLPSLAM的cmakelists里面改，我怀疑没有直接set(BoW_LIBRARY ${DBoW2_LIBS})多多少少可能有些问题，之前弄opencv的交叉编译移植的时候试过直接指定include和lib目录不指定opencvdir的目录，不行，还是直接指定opencvdir的目录就OK。
之所以确认是没有找到libDBoW2.so，是因为上面百度的结果也说了https://blog.csdn.net/qq_41685265/article/details/104296344，这种没有定义，那就是函数实现没有找到，不是头文件没有找到，所以是.so文件没有找到，头文件是有的。再加上前面https://blog.csdn.net/changym5/article/details/125033110 这个没有定义也是没有link上库文件，所以基本可以总结下，显示什么什么未定义的引用，基本都是因为库文件没有链接上，之前传图的opencv别人编译的时候有未定义的引用，也是这个问题，target link的时候加上opencv库的链接就好了！！！！！！
我直接在这里target link的时候加上libDBoW2.so的绝对路径，之前manhatunSLAM也这么干过，再编译就OK了，根本还是这个libPLPSLAM生成的时候没有找到libDBoW2.so
![输入图片说明](https://foruda.gitee.com/images/1665073939599280196/21ea402e_8668676.png "屏幕截图")
这回make就百分之百编译通过了
![输入图片说明](https://foruda.gitee.com/images/1665074031411289972/f98a577d_8668676.png "屏幕截图")


试着拿euroc数据集跑下总是核心转存储
![输入图片说明](https://foruda.gitee.com/images/1665074750950806508/f0e53cfa_8668676.png "屏幕截图")

https://blog.csdn.net/yaojiawan/article/details/100045298
![输入图片说明](https://foruda.gitee.com/images/1665075078444995820/ec9bfeb2_8668676.png "屏幕截图")
应该是可以不写到bashrc里面的，每个终端自己手动运行一下
https://blog.csdn.net/jnulzl/article/details/80907411
![输入图片说明](https://foruda.gitee.com/images/1665075236203387967/2507871c_8668676.png "屏幕截图")

似乎发现问题了，可能是我的数据集文件没有下全，还有一些csv文件什么的。
![输入图片说明](https://foruda.gitee.com/images/1665077935573029190/8a6f483e_8668676.png "屏幕截图")
现在就清楚为什么路径里面有个mav0了对吧！！！
![输入图片说明](https://foruda.gitee.com/images/1665078447779418959/6eac33ee_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1665078471290822093/58fccd55_8668676.png "屏幕截图")

```
./build/run_euroc_slam \
-v ./orb_vocab/orb_vocab.dbow2 \
-d /home/maxi/MH_01_easy/mav0 \
-c ./example/euroc/EuRoC_mono.yaml
```

```
./build/run_euroc_slam_with_line \
-v ./orb_vocab/orb_vocab.dbow2 \
-d /home/maxi/MH_01_easy/mav0 \
-c ./example/euroc/EuRoC_mono.yaml
```

现在跑倒是跑起来了，但是很快就挂掉了。
![输入图片说明](https://foruda.gitee.com/images/1665078560581873608/1424e60f_8668676.png "屏幕截图")

又是段错误 核心转存储
![输入图片说明](https://foruda.gitee.com/images/1665078681746614142/7895237d_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1665078650697267948/0961d284_8668676.png "屏幕截图")



会不会可能还是因为程序或者版本不对，就像ORBSLAM3别人挂掉了似乎可能也是opencv版本不对的原因？

有一次起起来多跑了一两秒

我主要是特别期待看到这种效果
![输入图片说明](https://foruda.gitee.com/images/1665079558328914721/e1be5d5a_8668676.png "屏幕截图")

issue里面看到有这种问题，解答说可能装的g2o版本不同
![输入图片说明](https://foruda.gitee.com/images/1665079691683860675/76311a53_8668676.png "屏幕截图")
将-DBUILD_WITH_MARCH_NATIVE=ON替换成-DBUILD_WITH_MARCH_NATIVE=OFF,然后重新编译  这个看来不是个例
![输入图片说明](https://foruda.gitee.com/images/1665079896724650276/8d365c45_8668676.png "屏幕截图")
https://blog.csdn.net/weixin_45617478/article/details/116592698
![输入图片说明](https://foruda.gitee.com/images/1665079848758172208/9070a7c1_8668676.png "屏幕截图")

我把cmake命令改为这样，改动就是第一个DBUILD_WITH_MARCH_NATIVE由ON改为OFF
```
cmake \
    -DBUILD_WITH_MARCH_NATIVE=OFF \
    -DUSE_PANGOLIN_VIEWER=ON \
    -DUSE_SOCKET_PUBLISHER=OFF \
    -DUSE_STACK_TRACE_LOGGER=ON \
    -DBOW_FRAMEWORK=DBoW2 \
    -DBUILD_TESTS=OFF \
    ..
```


这么重新编译了还是不行。。。

看来这种个人开源的SLAM真的可靠性不是很高啊，这个十一弄的struct PLP SLAM以及SLC-VIO，都.....之前自己跑的VINS RGBD FAST，虽然可以跑，但是效果很差....

所以能找到个靠谱的真的不容易，PL-VINS算是不错的了，或者盐粒的。

TUM数据集能多坚持几秒

```
./build/run_tum_rgbd_slam \
-v ./orb_vocab/orb_vocab.dbow2 \
-d /home/maxi/下载/rgbd_dataset_freiburg1_xyz \
-c ./example/tum_rgbd/TUM_RGBD_mono_3.yaml
```

![输入图片说明](https://foruda.gitee.com/images/1665121160319945790/687aee1a_8668676.png "屏幕截图")


这个数据集可以坚持更长时间，似乎达到10秒左右，感觉是不是跟环境没有关系，跟处理性能有关系？
```
./build/run_tum_rgbd_slam \
-v ./orb_vocab/orb_vocab.dbow2 \
-d /home/maxi/下载/rgbd_dataset_freiburg3_structure_notexture_near \
-c ./example/tum_rgbd/TUM_RGBD_mono_3.yaml
```

![输入图片说明](https://foruda.gitee.com/images/1665121629248175651/128a5472_8668676.png "屏幕截图")


看了下，他们是基于opencv3.4.6，有没有可能是opencv版本不太匹配
https://github.com/PeterFWS/Structure-PLP-SLAM
![输入图片说明](https://foruda.gitee.com/images/1665123953307374803/e4413b1c_8668676.png "屏幕截图")


那我就再装个3.4.6呗opencv和oepncv_conrtib都下，cmake命令赋值普罗米修斯3.3.1的，对应opencv_controb路径改下即可应该
下直接去opencv和opencv_contrib官方github下对应版本zip代码压缩包即可
```
cmake -D CMAKE_BUILD_TYPE=Release -D WITH_CUDA=OFF -D CMAKE_INSTALL_PREFIX=/usr/local -D OPENCV_EXTRA_MODULES_PATH=../../opencv_contrib-3.4.6/modules ..
```
![输入图片说明](https://foruda.gitee.com/images/1665124863095868310/46d7cb95_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1665124822022661594/87e46a84_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1665124898623717033/0c1289f9_8668676.png "屏幕截图")

make的时候出现报错
![输入图片说明](https://foruda.gitee.com/images/1665125020532827957/a857ec1a_8668676.png "屏幕截图")
需要改一处代码
https://www.shuzhiduo.com/A/qVdeEVagdP/
![输入图片说明](https://foruda.gitee.com/images/1665125111028324750/7b808e8a_8668676.png "屏幕截图")

我照着改
![输入图片说明](https://foruda.gitee.com/images/1665125248356565449/91e3e1b0_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1665125254120923535/50d0c381_8668676.png "屏幕截图")
改完再make又报了上面所说的编码错误
![输入图片说明](https://foruda.gitee.com/images/1665125307987839565/9893e0df_8668676.png "屏幕截图")

我这是在484行，直接搜索对应代码，不用按照行数找
![输入图片说明](https://foruda.gitee.com/images/1665125433960389228/d2974e60_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1665125467456769904/3d5b7afa_8668676.png "屏幕截图")
这么改完再make就没有了

接着出现新报错
![输入图片说明](https://foruda.gitee.com/images/1665125775338457716/02300578_8668676.png "屏幕截图")

搜了下也是常见错误
![输入图片说明](https://foruda.gitee.com/images/1665125822878896237/599d454f_8668676.png "屏幕截图")

照着这个弄就OK了
https://www.cnblogs.com/zhang-hongbo/p/12859405.html
![输入图片说明](https://foruda.gitee.com/images/1665126179142193387/e8896c58_8668676.png "屏幕截图")

再make，出现新报错，这个之前也见过
![输入图片说明](https://foruda.gitee.com/images/1665126211585250693/b25b481b_8668676.png "屏幕截图")

我直接把对应头文件路径改为绝对路径
![输入图片说明](https://foruda.gitee.com/images/1665126304618841224/529b9a79_8668676.png "屏幕截图")

这个一样，改为绝对路径
![输入图片说明](https://foruda.gitee.com/images/1665126366396887980/e2180dde_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1665126495999752681/265a90f3_8668676.png "屏幕截图")
一样继续改
![输入图片说明](https://foruda.gitee.com/images/1665126514751289588/184d9370_8668676.png "屏幕截图")

改完那些头文件路径，最后终于编译完了
![输入图片说明](https://foruda.gitee.com/images/1665127056660338722/f3d8f77b_8668676.png "屏幕截图")

那把struct-PLP-SLAM这里改过来并重新编译下
![输入图片说明](https://foruda.gitee.com/images/1665127114691186362/a5c7f222_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1665127162283494063/6fa571b1_8668676.png "屏幕截图")

cmake现在确实找到的3.4.6
cmake命令用的下面这个
```
cmake \
    -DBUILD_WITH_MARCH_NATIVE=OFF \
    -DUSE_PANGOLIN_VIEWER=ON \
    -DUSE_SOCKET_PUBLISHER=OFF \
    -DUSE_STACK_TRACE_LOGGER=ON \
    -DBOW_FRAMEWORK=DBoW2 \
    -DBUILD_TESTS=OFF \
    ..
```
![输入图片说明](https://foruda.gitee.com/images/1665127231642537637/daca3a4d_8668676.png "屏幕截图")

再make编译完了
![输入图片说明](https://foruda.gitee.com/images/1665127560645158568/4975371f_8668676.png "屏幕截图")

再跑了下，可能相对好了一丁点，可能也就多跑个一两秒，然后挂掉了，没有实质性的改进。
![输入图片说明](https://foruda.gitee.com/images/1665127810371844856/6a03c9e9_8668676.png "屏幕截图")


这个国庆7天有3天是在弄Structure-PLP-SLAM，可惜结果不太满意。个人开源的SLAM还是需要谨慎。


自己改动后可以编译通过的Structure-PLP-SLAM代码我也上传到了  https://gitee.com/maxibooksiyi/Structure-PLP-SLAM/tree/maxitest/