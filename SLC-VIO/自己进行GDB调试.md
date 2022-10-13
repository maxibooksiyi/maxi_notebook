自己进行GDB调试

因为我看到这个已经是debug模式编译生成的
![输入图片说明](https://foruda.gitee.com/images/1665230681664456106/58af7d20_8668676.png "屏幕截图")


![输入图片说明](https://foruda.gitee.com/images/1665230543270862896/f2d97f40_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1665230593329347936/a9acf3ac_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1665230660360537440/65486aac_8668676.png "屏幕截图")

输入run我是从这里学到的
https://blog.csdn.net/zdy0_2004/article/details/80102076
![输入图片说明](https://foruda.gitee.com/images/1665231235358354705/946939a2_8668676.png "屏幕截图")

现在问题是gdb调试的时候如何像launch文件一样传参，不然也不好调试

![输入图片说明](https://foruda.gitee.com/images/1665231596788199390/9e8a4504_8668676.png "屏幕截图")

现在明白他的launch文件为什么这么写了
https://blog.csdn.net/Fang_cheng_/article/details/120133154
![输入图片说明](https://foruda.gitee.com/images/1665231617967769045/b18b3585_8668676.png "屏幕截图")
现在也明白为什么后面加这一句了。
![输入图片说明](https://foruda.gitee.com/images/1665231661043659964/1eb116f6_8668676.png "屏幕截图")

需要装xterm
http://t.zoukankan.com/lvchaoshun-p-9253701.html
![输入图片说明](https://foruda.gitee.com/images/1665231742370812325/a0ddeb89_8668676.png "屏幕截图")

装了xterm之后，现在再运行auroc_line.launch，就可以起来了，而且看到GDB调试信息了！！！！
![输入图片说明](https://foruda.gitee.com/images/1665232002490628581/5f37eaaa_8668676.png "屏幕截图")


```
his=0x7fff1e0d9de0, m=...)
    at /usr/include/opencv2/core/mat.inl.hpp:408
408         : flags(m.flags), dims(m.dims), rows(m.rows), cols(m.cols---Type <return> to continue, or q <return> to quit---
```

```
Thread 6 "LineFeature_tra" received signal SIGSEGV, Segmentation faul
[Switching to Thread 0x7fff1e0e2700 (LWP 1277
```
https://blog.csdn.net/weixin_64336132/article/details/123614404
![输入图片说明](https://foruda.gitee.com/images/1665232109911558822/ea338a87_8668676.png "屏幕截图")

似乎是在图像拷贝那里
![输入图片说明](https://foruda.gitee.com/images/1665232819561236212/f433ee5d_8668676.png "屏幕截图")

可能就是调用灭点检测函数的时候进行图像拷贝那里出问题了。


GDB调试出现报错之后还可以继续运行这些命令查看
https://blog.csdn.net/oriel123/article/details/77715620?spm=1001.2101.3001.6661.1&utm_medium=distribute.pc_relevant_t0.none-task-blog-2%7Edefault%7ECTRLIST%7ERate-1-77715620-blog-115791864.t0_edu_mix&depth_1-utm_source=distribute.pc_relevant_t0.none-task-blog-2%7Edefault%7ECTRLIST%7ERate-1-77715620-blog-115791864.t0_edu_mix&utm_relevant_index=1
![输入图片说明](https://foruda.gitee.com/images/1665325090651706338/99e3ced7_8668676.png "屏幕截图")

我自己继续打where查看
![输入图片说明](https://foruda.gitee.com/images/1665325242120124879/63182240_8668676.png "屏幕截图")

里面确实说到了这个的477行，正是这个检测灭点的函数
![输入图片说明](https://foruda.gitee.com/images/1665325311508987721/7d0a4bd4_8668676.png "屏幕截图")

这里也说where很好用，直接找到了出错的地方
![输入图片说明](https://foruda.gitee.com/images/1665325470490396236/4629a0dc_8668676.png "屏幕截图")

会不会是指针没有初始化
![输入图片说明](https://foruda.gitee.com/images/1665325514869573009/20a42eed_8668676.png "屏幕截图")

是不是可能还是图像拷贝出问题了，是不是我自己写的图像拷贝那里！！！
![输入图片说明](https://foruda.gitee.com/images/1665326775677742123/649d0bcc_8668676.png "屏幕截图")


我把代码完全恢复回去再GDB调试了下，就是把我自己写的那两个图像拷贝的语句去掉了，我现在怀疑是我那两句出问题了
![输入图片说明](https://foruda.gitee.com/images/1665326936842431021/e3d8a0fe_8668676.png "屏幕截图")

感觉是不是这两个大小不匹配造成的
![输入图片说明](https://foruda.gitee.com/images/1665397561247293320/00865e1a_8668676.png "屏幕截图")
明白了这些参数的含义
![输入图片说明](https://foruda.gitee.com/images/1665397615622204704/4ffe88b0_8668676.png "屏幕截图")
加了这个的打印没有打印出东西，难道没有值。
![输入图片说明](https://foruda.gitee.com/images/1665397810660374662/e9a9b854_8668676.png "屏幕截图")

我最后找到这个函数的调用被注释掉了，我去掉注释，再编译，运行，跑起来了！！！！！！！！！！！
那个函数没有调用，没有读取yaml文件参数，导致map1 map2没有赋值，导致那里出现段错误
![输入图片说明](https://foruda.gitee.com/images/1665398673859422941/803c51b8_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1665398750945061929/a24e5165_8668676.png "屏幕截图")

它的这个问题很明显，就是没能实时运行。
![输入图片说明](https://foruda.gitee.com/images/1665398826007743885/af8a4660_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1665398938486119811/977f8b44_8668676.png "屏幕截图")
最后跑完是这样
![输入图片说明](https://foruda.gitee.com/images/1665401369539317852/1cf598db_8668676.png "屏幕截图")
终端打印的提取到的灭点。
![输入图片说明](https://foruda.gitee.com/images/1665401709376636569/16f2c138_8668676.png "屏幕截图")

这是改变的最关键一点。
![输入图片说明](https://foruda.gitee.com/images/1665402169920793081/58ce4a31_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1665404703596679798/9ac00eac_8668676.png "屏幕截图")

这个时候打印这个话题就是有值的。
![输入图片说明](https://foruda.gitee.com/images/1665404748661646039/2e20aacb_8668676.png "屏幕截图")


这个速度确实，一个bag包跑了半个小时
![输入图片说明](https://foruda.gitee.com/images/1665406759076423906/20c60223_8668676.png "屏幕截图")

https://gitee.com/maxibooksiyi/Notes/blob/master/catkin_make_m/git_log
![输入图片说明](https://foruda.gitee.com/images/1665460138348611481/417f3c0b_8668676.png "屏幕截图")

感觉很多bag包都没有完整跑完，所以作者弄了个截取开头和结尾？通过时间戳截取？