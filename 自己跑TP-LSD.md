
![输入图片说明](https://foruda.gitee.com/images/1671544460645600841/31024a0b_8668676.png "屏幕截图")

搜了下发现这是TP-LSD自己的库
![输入图片说明](https://foruda.gitee.com/images/1671544603869103783/966cff29_8668676.png "屏幕截图")


![输入图片说明](https://foruda.gitee.com/images/1671544742994534616/62fd8e4f_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1671545048378098941/f75d4448_8668676.png "屏幕截图")

我参考这篇博客建立了软链接
https://blog.csdn.net/qq_42138662/article/details/105677869
![输入图片说明](https://foruda.gitee.com/images/1671546202117407816/f97670e8_8668676.png "屏幕截图")

再cmake 就通过了
![](https://foruda.gitee.com/images/1671546251864059726/bc2ebbc7_8668676.png "屏幕截图")

再make
![](https://foruda.gitee.com/images/1671546314515118595/4c4312ac_8668676.png "屏幕截图")



这个报错我搜了下，传统方法没有解决
我找到Python.h所在位置
![输入图片说明](https://foruda.gitee.com/images/1671547447672495495/3759a167_8668676.png "屏幕截图")
那我把这里的路径改为绝对路径吧
![输入图片说明](https://foruda.gitee.com/images/1671547550930806734/4e125361_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1671547721653662164/43c8787f_8668676.png "屏幕截图")

那我把这里的也改了吧。
![输入图片说明](https://foruda.gitee.com/images/1671549492163938797/87314dc2_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1671549565106326425/3da9c7ff_8668676.png "屏幕截图")
再编译还是有东西需要改
![输入图片说明](https://foruda.gitee.com/images/1671549597421426659/330d71ad_8668676.png "屏幕截图")


那我接着改这个
![输入图片说明](https://foruda.gitee.com/images/1671549665318419449/e548f3df_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1671549689064738662/a8eb0592_8668676.png "屏幕截图")

再编译，还有，发现改不完，算了，我把numpy的那两处改回去了
![输入图片说明](https://foruda.gitee.com/images/1671549714915783393/14a6dfa3_8668676.png "屏幕截图")


我在ubuntu虚拟机上弄，也还是这样。
![输入图片说明](https://foruda.gitee.com/images/1671631040115335085/9bf4ac99_8668676.png "屏幕截图")

看到这里受到启发
![](https://foruda.gitee.com/images/1671631290789281472/99a5b90f_8668676.png "屏幕截图")
我打开cmakelists发现问题了，为什么找不到Python.h
![输入图片说明](https://foruda.gitee.com/images/1671631202880624379/db89329f_8668676.png "屏幕截图")
确实python路径不对，我改为3.6
![](https://foruda.gitee.com/images/1671631349599152255/36817b92_8668676.png "屏幕截图")

再编译那个报错就跳过了
![输入图片说明](https://foruda.gitee.com/images/1671631382755459409/b3aa1199_8668676.png "屏幕截图")

我百度了一下这个爆错
https://blog.csdn.net/qq_44624722/article/details/125275805
![](https://foruda.gitee.com/images/1671631783507697906/16f8891e_8668676.png "屏幕截图")
我打开报错的代码文件，发现附近有个跟上面类似的代码，我再类似的代码地方添加两句宏定义，再编译居然通过了！！！
gedit /home/wsh/TP-LSD/lbdmod/cpp/src/python_module.cpp
![输入图片说明](https://foruda.gitee.com/images/1671631757060114571/afe9a5f0_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1671631873075935926/8843908c_8668676.png "屏幕截图")

我再运行了下python demo_line.py imgdir_path --method=tplsd说还是缺包，于是我sudo make install了下lbdmod，但是再运行还是说缺这个包。
![输入图片说明](https://foruda.gitee.com/images/1671631942444175702/3dcf5ed5_8668676.png "屏幕截图")


我想可能我的python命令默认对应的python2.7，不是python3.6,于是我改为python3 demo_line.py imgdir_path --method=tplsd，这个命令，就没有报错说找不到lbdmod包了，现在是缺torch包。
![输入图片说明](https://foruda.gitee.com/images/1671632068387635529/a50375e1_8668676.png "屏幕截图")

参考下面，我运行pip3 install torch，确保torch装在了python3.6上面。辛亏当初帮仿真那边弄过一些python库的安装。
![输入图片说明](https://foruda.gitee.com/images/1671632180220863009/d005c794_8668676.png "屏幕截图")

torch装完了再运行说缺这个
![输入图片说明](https://foruda.gitee.com/images/1671638796829910793/eb16366e_8668676.png "屏幕截图")
那就继续pip3 install
https://blog.csdn.net/qq_40902709/article/details/123838935
![输入图片说明](https://foruda.gitee.com/images/1671638842880845353/66ba8e75_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1671638925801516581/fa52f604_8668676.png "屏幕截图")

再运行又说缺scipy,那就继续pip3 install scipy
![输入图片说明](https://foruda.gitee.com/images/1671670530888463397/05892600_8668676.png "屏幕截图")

再运行终于说找不到图片了
![输入图片说明](https://foruda.gitee.com/images/1671670595003452427/577b54d8_8668676.png "屏幕截图")

我把图片路径改对，改为包里面提供的图片路径，再运行又说缺包。

```
python3 demo_line.py /home/wsh/TP-LSD/lbdmod/test_imgs/000000.png --method=tplsd
```

![输入图片说明](https://foruda.gitee.com/images/1671670672848320683/69af5e45_8668676.png "屏幕截图")
百度了下这种问题的不少
![输入图片说明](https://foruda.gitee.com/images/1671670756113441497/180d3701_8668676.png "屏幕截图")

我这好像也确实是有这个DCNv2
![输入图片说明](https://foruda.gitee.com/images/1671673735196020225/c1f1d2ef_8668676.png "屏幕截图")

好像TP-LSD提供了DCNv2
![输入图片说明](https://foruda.gitee.com/images/1671673845385614242/5b13318d_8668676.png "屏幕截图")

看到了setup.py
![输入图片说明](https://foruda.gitee.com/images/1671673889398907291/a5b339cb_8668676.png "屏幕截图")

那我在这个文件夹下运行python3 setup.py install develop，结果说这个，看来不能在虚拟机里面弄了？
![输入图片说明](https://foruda.gitee.com/images/1671673978030186908/98b4c089_8668676.png "屏幕截图")
百度了一下说DCNv2编译需要用GPU
https://blog.csdn.net/Jverson2009/article/details/107067997/
![输入图片说明](https://foruda.gitee.com/images/1671674082623920959/312ebb7b_8668676.png "屏幕截图")


在自己笔记本ubuntu上运行
![输入图片说明](https://foruda.gitee.com/images/1671718432733731204/d3f6da3f_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1671718845945303456/429a3441_8668676.png "屏幕截图")


![输入图片说明](https://foruda.gitee.com/images/1671719373572140866/4595ee38_8668676.png "屏幕截图")
照着这个弄解决了，就运行了第一个命令
https://blog.csdn.net/weixin_44996884/article/details/108678298
![输入图片说明](https://foruda.gitee.com/images/1671719438439674362/d919f835_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1671720848878814332/1cb7d89b_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1671720833654632180/d1fc5c24_8668676.png "屏幕截图")

继续运行又出现了这个，那继续装
![输入图片说明](https://foruda.gitee.com/images/1671720911448400406/2dbdb430_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1671725711781373073/1ef63b6a_8668676.png "屏幕截图")


又说缺scipy
![输入图片说明](https://foruda.gitee.com/images/1671754665861906381/d7fa00ac_8668676.png "屏幕截图")
再运行又到这里了。
![输入图片说明](https://foruda.gitee.com/images/1671754722084948374/4bd618af_8668676.png "屏幕截图")

在自己笔记本ubuntu上运行，不是在虚拟机上，还是说cuda的问题
![输入图片说明](https://foruda.gitee.com/images/1671754784255246545/c6774897_8668676.png "屏幕截图")


看这是说python3.6未安装cuda驱动。
![](https://foruda.gitee.com/images/1671759697284591613/30bb303f_8668676.png "屏幕截图")


感觉可能自己没有装cuda
因为我电脑找不到这个路径
![输入图片说明](https://foruda.gitee.com/images/1671808639776314885/a23f7dd1_8668676.png "屏幕截图")
https://github.com/dbolya/yolact/issues/405
![输入图片说明](https://foruda.gitee.com/images/1671808670331079089/a30b5e1e_8668676.png "屏幕截图")

https://blog.csdn.net/moneymyone/article/details/122711846
https://blog.csdn.net/weixin_34910922/article/details/118046455

https://developer.nvidia.com/cuda-toolkit-archive

![输入图片说明](https://foruda.gitee.com/images/1671809135477685567/849d8a7d_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1671809166065266277/9ca923e5_8668676.png "屏幕截图")

```
wget https://developer.download.nvidia.com/compute/cuda/10.2/Prod/local_installers/cuda_10.2.89_440.33.01_linux.run
sudo sh cuda_10.2.89_440.33.01_linux.run
```

居然还安装失败了，看了下日志说驱动安装失败
![输入图片说明](https://foruda.gitee.com/images/1671810762050983823/9797769e_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1671810751332484741/425fe0da_8668676.png "屏幕截图")

我改为博客里说的，先单独装驱动，然后在装CUDA的时候不选择驱动，就装成了！！！！
![输入图片说明](https://foruda.gitee.com/images/1671811394455207322/bcd8951b_8668676.png "屏幕截图")
装驱动我用的命令是
![输入图片说明](https://foruda.gitee.com/images/1671811503684608769/3bc41b46_8668676.png "屏幕截图")

现在这个文件夹下就有CUDA了
![输入图片说明](https://foruda.gitee.com/images/1671811460800739104/14d0136c_8668676.png "屏幕截图")

参照博客加这两条
![输入图片说明](https://foruda.gitee.com/images/1671811770587858689/fa13f673_8668676.png "屏幕截图")


再运行出现这个问题，搜了下是说torch和CUDA的版本需要对应。
![输入图片说明](https://foruda.gitee.com/images/1671812235071644618/98aea69b_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1671812224675161714/fb37b944_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1671812316031138672/75357dcd_8668676.png "屏幕截图")
按照博文说了可以直接安装指定版本torch覆盖掉之前版本的
https://blog.csdn.net/threestooegs/article/details/119531414
![输入图片说明](https://foruda.gitee.com/images/1671812402360091446/6201cdff_8668676.png "屏幕截图")