把MLSD写到SLC-VIO里面

我看了下EDLines和MLSD是有可替代性的，两者最后得到的线段的数据结构大体相同，都含有线段两个端点，有这就够后面的光流跟踪了。

![输入图片说明](https://foruda.gitee.com/images/1675172648585989871/a5bc06eb_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1675172660419513458/18496d3b_8668676.png "屏幕截图")

MLSD检测图片得到的线段类型返回值是放在这里的，输入参数这里
![输入图片说明](https://foruda.gitee.com/images/1675184674567767366/c4b6aaef_8668676.png "屏幕截图")

目前这样编译没有报错
![输入图片说明](https://foruda.gitee.com/images/1675219555337738825/56522d71_8668676.png "屏幕截图")

cv::Point2d和cv::Point的区别似乎就是类型不同。
![输入图片说明](https://foruda.gitee.com/images/1675219990976604185/7adf7e26_8668676.png "屏幕截图")


改完后，初次运行，报错挂掉了
![输入图片说明](https://foruda.gitee.com/images/1675237634542197650/3af9d624_8668676.png "屏幕截图")

我估计是那两个文件已经被读依次占用了，后面再读的时候就不行了。
我新建了两个文件夹还是这样
![输入图片说明](https://foruda.gitee.com/images/1675237861863581848/8e006021_8668676.png "屏幕截图")
两个文件赋予了777权限还是不行

是第一次读的时候就失败了是不是还是路径不对，对，应该是路径不对，路径应该是相对于可执行文件的路径

路径改为绝对路径可以了，但是运行完一次就挂掉了，跟我单独跑MLSD的线段检测一样，应该是检测完出现段错误转存储了，是不是文件读了没有关掉？
![输入图片说明](https://foruda.gitee.com/images/1675238120990944261/1c3c5de1_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1675238211369632308/df50ebba_8668676.png "屏幕截图")

看来我得把单纯的MLSD的报错解决掉先。

FATAL ERROR! unlocked pool allocator destroyed too early   是ncnn里的警告，那后面很多行我估计可能也是的。
![输入图片说明](https://foruda.gitee.com/images/1675240727626584483/4c95d8b0_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1675241261414369711/0ade733f_8668676.png "屏幕截图")

ncnn的issue里面也有这个问题
![输入图片说明](https://foruda.gitee.com/images/1675242035084386024/e1b4e380_8668676.png "屏幕截图")

https://github.com/Tencent/ncnn/issues/3582
![输入图片说明](https://foruda.gitee.com/images/1675242171959408870/5d411723_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1675242191366877472/8bf1d6f6_8668676.png "屏幕截图")

https://github.com/Tencent/ncnn/issues/2774
![输入图片说明](https://foruda.gitee.com/images/1675249463538867090/17630c7e_8668676.png "屏幕截图")

我看他写的MLSD这里有ncnn的析构函数！！！！是不是没有调用还是什么
还是说我没有专门定义MSLD的析构函数，那就再专门写个MLSD的析构函数？
https://gitee.com/maxibooksiyi/mlsd_cpp_someone/blob/maxitest/MLSD.h
![输入图片说明](https://foruda.gitee.com/images/1675249612988219306/3ef15c37_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1675249764598439194/32889fc9_8668676.png "屏幕截图")

ncnn是有wiki的
https://github.com/Tencent/ncnn/wiki/FAQ-ncnn-throw-error
![输入图片说明](https://foruda.gitee.com/images/1675248134120986760/1259eb9a_8668676.png "屏幕截图")

我建立了析构函数，似乎还是这样，是否要自己调用析构函数？
![输入图片说明](https://foruda.gitee.com/images/1675250869480093274/3992f940_8668676.png "屏幕截图")

是可以主动调用析构函数的
![输入图片说明](https://foruda.gitee.com/images/1675252111692343459/7d161e4c_8668676.png "屏幕截图")

用gdb会显示是这个函数这里出的问题
ncnn::UnlockedPoolAllocator::fastFree(void*)，看来是有自己调用析构函数的呀。
![输入图片说明](https://foruda.gitee.com/images/1675253559826312719/9b60a559_8668676.png "屏幕截图")

敢情是析构没有析构掉，所以说一直在in use！！！！！！！问题都是出在这个析构函数这里
https://blog.csdn.net/m0_37264397/article/details/124028431
![输入图片说明](https://foruda.gitee.com/images/1675253769191708543/e5b6ea4d_8668676.png "屏幕截图")

要么去改下这个析构函数的代码？


![输入图片说明](https://foruda.gitee.com/images/1675254705538135840/2d1917e4_8668676.png "屏幕截图")
发现还有一处这里！！！！
![输入图片说明](https://foruda.gitee.com/images/1675255984516974724/3fe5ae36_8668676.png "屏幕截图")

把两个的delete都注释掉之后这回没有段错误挂掉了
![输入图片说明](https://foruda.gitee.com/images/1675256100730187202/799a5150_8668676.png "屏幕截图")

我完整记录下，对ncnn的修改就是总共注释了四句代码，里面核心真正起作用的是注释掉了两个析构函数~PoolAllocator和~UnlockedPoolAllocator里delete d; 报段错误就是因为这两个delete d;
![输入图片说明](https://foruda.gitee.com/images/1675292276763894033/d2c2629a_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1675292294003829965/3a0a6b67_8668676.png "屏幕截图")

再运行起来会跑几帧再挂掉，似乎不是内存原因挂掉的了，可能因为检测到的线太少了
![输入图片说明](https://foruda.gitee.com/images/1675256205551005301/ef22dca8_8668676.png "屏幕截图")
这里都说没有足够的线去检测灭点了，然后挂掉了
![输入图片说明](https://foruda.gitee.com/images/1675256276010613949/e19d7d08_8668676.png "屏幕截图")

是不是一些检测参数需要改改。

这里的阈值是不是可以改改
![输入图片说明](https://foruda.gitee.com/images/1675257984525358226/9619d687_8668676.png "屏幕截图")
还有图像分辨率大小是不是也需要对应改，应该不需要，你看那些图片分辨率大小都不同，不照样转的没有问题。

再运行一次还是灭点不够挂掉
![输入图片说明](https://foruda.gitee.com/images/1675259440827987320/ec25877c_8668676.png "屏幕截图")

然后我自己看了检测的情况，似乎出来的图像里面检测到的线段也不太对似乎。

细看是有的，只是感觉似乎分辨率不对还是什么的。导致整个有点怪。
![输入图片说明](https://foruda.gitee.com/images/1675263173120576068/6041112a_8668676.png "屏幕截图")

或者模型训练的参数不对，或者应该是RGB图，我这是灰度图。所以上面的红线大概在三分之一的位置。

但是我给MLSD灰度图进行检测，发现没有问题呀
![输入图片说明](https://foruda.gitee.com/images/1675282004820800597/e1db6324_8668676.png "屏幕截图")
可以每张都调试打印出来看看，都imshow看看，一步步调试看问题出在哪里了。

是否跟这乘了一个比例有关
![输入图片说明](https://foruda.gitee.com/images/1675285663603556955/e826e45f_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1675285633723859244/330fe044_8668676.png "屏幕截图")
target_size的大小是320
![输入图片说明](https://foruda.gitee.com/images/1675285841904211604/a3943ac8_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1675285800816644154/1fc57535_8668676.png "屏幕截图")


![输入图片说明](https://foruda.gitee.com/images/1675291018920093043/552e918c_8668676.png "屏幕截图")

我专门把euroc bag包里的图片保存出来用MLSD进行检测，也是没有问题！！！！！莫非是我转换成L类型的时候出问题了。
![输入图片说明](https://foruda.gitee.com/images/1675291672758954033/0bca6008_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1675291648338769995/c17354f6_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1675291662382219642/40b87451_8668676.png "屏幕截图")

可能它最后生成的图像的分辨率是压缩了的！！！！所以对应的线段点的位置要乘以一个比例，这样才能在压缩的图像上显示得OK，是不是呢。似乎也不是，我看了下像素，还是一致的。

至少说明目前的模型是可以去对euroc数据集场景做检测的对吧。

MLSD的线段检测质量，连续性，完整性，比LSD或者EDline要好啊。
线段检测得好，建图才能建得好啊。
![输入图片说明](https://foruda.gitee.com/images/1675293158672336830/bd6e1229_8668676.png "屏幕截图")

https://blog.csdn.net/weixin_43042467/article/details/106146097
![输入图片说明](https://foruda.gitee.com/images/1675310892941587454/49ff6d3b_8668676.png "屏幕截图")
https://blog.csdn.net/weixin_46624734/article/details/120086916?spm=1001.2101.3001.6661.1&utm_medium=distribute.pc_relevant_t0.none-task-blog-2%7Edefault%7ECTRLIST%7ERate-1-120086916-blog-106146097.pc_relevant_3mothn_strategy_and_data_recovery&depth_1-utm_source=distribute.pc_relevant_t0.none-task-blog-2%7Edefault%7ECTRLIST%7ERate-1-120086916-blog-106146097.pc_relevant_3mothn_strategy_and_data_recovery&utm_relevant_index=1
![输入图片说明](https://foruda.gitee.com/images/1675311012430348056/7e338041_8668676.png "屏幕截图")

我这么一显示，发现问题了，原始的就有问题。waitKey(0)是个好东西，类似于断点，可以暂停下来。
![输入图片说明](https://foruda.gitee.com/images/1675313980330944074/d97d3da8_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1675313961118371929/4e860d1c_8668676.png "屏幕截图")

感觉没有道理呀，这些图，单独在MLSD做线段检测的时候是没有问题的，为什么现在出现问题了。

我在原始的MLSD线段检测打印显示看没有问题啊。
![输入图片说明](https://foruda.gitee.com/images/1675322072117726669/90f73cb0_8668676.png "屏幕截图")

现在就有点乱和奇怪了。

在那里加个读取图片的，看看检测后什么结果
这么也没有问题，在SLC-VIO里面加个读取图片再MLSD检测，是OK的。
![输入图片说明](https://foruda.gitee.com/images/1675328247565561509/a9b1505d_8668676.png "屏幕截图")

再改回这样，连显示的线段的颜色都不是彩色的了，是白色的了，为啥
![输入图片说明](https://foruda.gitee.com/images/1675328536700991621/cf88c441_8668676.png "屏幕截图")

是否图像输入变了

我改为没有去畸变的原图，又是检测成这样，感觉输入变了。
![输入图片说明](https://foruda.gitee.com/images/1675329265809866622/94b346d3_8668676.png "屏幕截图")

会不会因为一个是RGB图，一个是灰度图导致的！！！！！所以连直线都是白色的，之前保存为png可能是彩色图保存的，所以画出彩色的线段了！！！！！，可能是这里出现了差异一些地方需要改改。这样也好理解怎么是三倍的量。RGB三个通道，灰度图一个通道，把灰度图当成RGB图，那就轮着检测三次弄出三个？
![输入图片说明](https://foruda.gitee.com/images/1675329606907740031/b60d3c1a_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1675329923094682985/7bd8a1f5_8668676.png "屏幕截图")
改为ncnn::Mat::PIXEL_GRAY试试？
![输入图片说明](https://foruda.gitee.com/images/1675329950149170437/bcd39e61_8668676.png "屏幕截图")
这么改后运行就挂掉了，那我GRAY转BGR试试？
![](https://foruda.gitee.com/images/1675330067124101063/32fb05ce_8668676.png "屏幕截图")
我在ncnn代码搜了下有ncnn::Mat::PIXEL_GRAY2BGRA
![输入图片说明](https://foruda.gitee.com/images/1675330189043580231/83683306_8668676.png "屏幕截图")

这么改后这回OK了！！！！！！后面跑起来也OK！！！！！！！！！！！！！！！！！！！！！！！！！！！！虽然跑一段时间后挂掉了，但是线段检测现在OK了！！！！！！！！！！
挂是相机向下大部分朝着木板的时候挂掉的
![输入图片说明](https://foruda.gitee.com/images/1675330354094856312/6a889072_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1675330730302316588/0e2648d6_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1675330813091552173/810cb816_8668676.png "屏幕截图")

但是也可以很明显感受到耗时大了不少。

换了个V1_01数据集，按理结构线够，但是跑一段时间还是挂了，难道是因为我把析构函数里的delete注释掉哦，没有回收机制？
![输入图片说明](https://foruda.gitee.com/images/1675332133767731240/26b90891_8668676.png "屏幕截图")
用gdb看，没有说在哪句代码挂掉的，显示no stack，是不是说没有堆栈了。
![输入图片说明](https://foruda.gitee.com/images/1675332310136567415/f69cf35c_8668676.png "屏幕截图")

确实就是的，没有堆栈了
https://qa.1r1g.com/sf/ask/2908471331/
![输入图片说明](https://foruda.gitee.com/images/1675332881508229352/c88c558a_8668676.png "屏幕截图")

好像就是群主QQ里的照片
https://github.com/nihui
![输入图片说明](https://foruda.gitee.com/images/1675345073116471016/5643ea67_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1675345102048400782/a635d87d_8668676.png "屏幕截图")


![输入图片说明](https://foruda.gitee.com/images/1675347521602244712/1ccb5d03_8668676.png "屏幕截图")

这个要删掉的d到底是什么，有没有其他方式删掉？
![输入图片说明](https://foruda.gitee.com/images/1675397356100670284/c7e53e04_8668676.png "屏幕截图")

清楚了ncnn的用法之后，再看这个说把output定义放前面也明白什么意思了
![输入图片说明](https://foruda.gitee.com/images/1675397465471271716/1a761c7b_8668676.png "屏幕截图")

我用这个也会出现段错误核心转存储，
![输入图片说明](https://foruda.gitee.com/images/1675417783993622020/6e324515_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1675417792789363249/e124e614_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1675417870035422287/8552b131_8668676.png "屏幕截图")

payouts是这个类型
![输入图片说明](https://foruda.gitee.com/images/1675418236900815336/677a5ba1_8668676.png "屏幕截图")

现在可以理解之前有人说output放到前面什么意思了
![输入图片说明](https://foruda.gitee.com/images/1675423327112397945/8522bd0b_8668676.png "屏幕截图")
https://github.com/Tencent/ncnn/issues/3229
![输入图片说明](https://foruda.gitee.com/images/1675422240819169927/7b4920ba_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1675423497584382654/3bbf9529_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1675423654446420340/e28bcc5a_8668676.png "屏幕截图")

我改成每次循环都重新创建对象，就OK了！！！！！！现在也不会出现段错误了，ncnn里面改过的代码都恢复回去了的，也就是那个delete d;没有注释掉。
![输入图片说明](https://foruda.gitee.com/images/1675425444106390334/367cfd56_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1675425454568954348/e7113ecf_8668676.png "屏幕截图")

刚才跑SLC-VIO挂掉应该就是因为这里第二次没有重新创建对象
![输入图片说明](https://foruda.gitee.com/images/1675425662769141339/2462cb6e_8668676.png "屏幕截图")


现在基于MLSD的前端完整把V1_01跑完了。
![输入图片说明](https://foruda.gitee.com/images/1675426525771941389/b4388e52_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1675431464659296845/fef0b627_8668676.png "屏幕截图")

目前基于这里https://github.com/Tencent/ncnn/issues/3229的提示，把段错误的问题解决了，确实还是得多到issue里面去找，这次我在issue里面搜delete关键词搜出来的，相当于要自己加几句代码手动把那些依次清空，而且得有顺序，out需要在net实例析构前先析构(之前也在https://github.com/Tencent/ncnn/issues/2774这个issue里面看到别人这么说了但是没有说得很具体)，如调用out.clear()，加上今天上午对ncnn的使用有了大体的了解，也看得明白他们在说什么，知道in,out,net,Extractor这些概念了，弄下来能解决关键还是在于不放弃，真的原本很难相信自己可以解决的，但就是不放弃各种想办法。加的那几句代码是依次把out把Extractor和把net清空，我是放在MLSD::detect函数里面写的，因为out还有Extractor是在这里实例化的，具体你是这几句max_map.release();center_map.release();org_disp_map.release();ex.clear();lsdnet.clear();，因为它这里有三个out所以先release()了三个，这么加上后，ncnn在我没有改代码的情况下没有再报段错误了，也没有一大堆in use的打印了，注意在我没有注释掉ncnn两个析构函数里的delete d;的情况下，但是这么弄有个问题，执行完一次MLSD::detect之后下次要再执行MLSD::detect就得重新创建MLSD的实例化对象，所以可以看到在单纯的MLSD检测C++工程代码里main函数里面我把MLSD lsd和lsd.loadModel移动到循环的里面去了，不然进行第二次MLSD::detect就会报错了，SLC-VIO里面也是一样的，我也保证了在每次detect之前重新创建MLSD的实例化对象，这样之后再基于MLSD的前端跑V1_01数据集，完整跑完了，没有说跑了比较短时间因为no stack挂掉了，没有了现在。当然还可以明显感受到一点，基于MLSD的前端确实耗时比较长...


现在MH_01也可以跑完了用基于MLSD的前端之前跑一段挂了应该也是因为no stack。
![输入图片说明](https://foruda.gitee.com/images/1675431442563870459/5a314b86_8668676.png "屏幕截图")

基于MH_01  前端MLSD 跑录的line feature包跑后端也跑完了
![输入图片说明](https://foruda.gitee.com/images/1675433456461692393/7d27c3a8_8668676.png "屏幕截图")
感觉rviz似乎没有结构线建图诶，一个都没有。

后端实际跑的情况来看，线的效果也没有那么好
RMSE也不容乐观
![输入图片说明](https://foruda.gitee.com/images/1675433849437917276/9e7b8a23_8668676.png "屏幕截图")


弄半天，耗时增加了，准确率还降低了，做科研确实不容易啊。

V1_01后端也跑完了，基于MLSD录的前端的线特征包。这回rviz可以看到结构线，但是曼哈顿世界旋转似乎有点偏差
RMSE也是更差了，看来MLSD并没有表现更好，就是方法看起来高级一些。
![输入图片说明](https://foruda.gitee.com/images/1675484378040949490/f05fc043_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1675484440118019954/abd5383e_8668676.png "屏幕截图")

但我觉得是有意义的,PL-VIO，写出来，实时性确实没有vins-mono好，但是，确实有创新的，是一个方向。
你这算是真正把深度学习引入了SLAM。
物体级SLAM刚开始精度肯定也是没有传统高的对吧。
新东西需要一定包容性。


V1_02也完整前端后端跑完了，RMSE是27厘米，曼哈顿世界旋转有偏差，不对。

V1_03完整跑完了，RMSE是29.6，这个比之前EDLine+光流强啊，至少没有飘。曼哈顿世界旋转估计不对，水平方向对，垂直方向不对。
![输入图片说明](https://foruda.gitee.com/images/1675491929789375628/42c14491_8668676.png "屏幕截图")


V2_01跑完了，建图效果好很多！！！！！曼哈顿旋转估计正确，RMSE只有8.86厘米了，创造历史新低！！！！
![输入图片说明](https://foruda.gitee.com/images/1675502054366262637/7d4de0e1_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1675502108060291822/a38619dd_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1675502133616449296/cfada92a_8668676.png "屏幕截图")

V2_03的前端到一半挂了，说线不够，也确实，右摄像头的图像感觉和左摄像头图像亮度不一致，导致右摄像头图像检测到的线很少！！！！！不知道是数据集原因还是我没有处理好？
![输入图片说明](https://foruda.gitee.com/images/1675504914776659005/190f474d_8668676.png "屏幕截图")

MH_02完整跑完了，RMSE是19.9还算可以
rviz建图有红线
![输入图片说明](https://foruda.gitee.com/images/1675510116113474436/f54005eb_8668676.png "屏幕截图")

MH_04  MH_05有一些不错检测效果图可以用
![](https://foruda.gitee.com/images/1675514922460392097/0c35c8a0_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1675514942696222416/f3ee03e7_8668676.png "屏幕截图")

目前euroc的11个包都跑了，除了V2_03跑前端的时候因为检测到的线太少了挂掉了之外其他都完整跑完了。

整体比EDLines+光流要稳定一些，还有一个方面的原因可能是实际用到的线比较少？

感觉从头到尾，就是为了论文，为了有创新点，为了弄复杂点，加结构线，加MLSD，共面线等等，实际可能不需要这些....没办法，要看着高大上，有工作量，很多拿深度学习来做也是这样嘛。就像实际无人机PID够了。。
没办法，要看着高大上，有工作量，很多拿深度学习来做也是这样嘛
这或许就是写论文的套路
还是不能太老实了。
确实就有用看着高大上的方法，不然拿不出手来