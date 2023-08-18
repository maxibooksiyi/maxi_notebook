为什么用superpoint得花很长时间生成引擎呢

我自己把superpoint加入到vins里面是否也是需要这样呢


![输入图片说明](https://foruda.gitee.com/images/1692345046133879879/6e5637b9_8668676.png "屏幕截图")

似乎tensorRT就是这样的
![输入图片说明](https://foruda.gitee.com/images/1692345073231003384/b4e18ce8_8668676.png "屏幕截图")
https://zhuanlan.zhihu.com/p/548442570
![输入图片说明](https://foruda.gitee.com/images/1692345156929114904/00851496_8668676.png "屏幕截图")

有点像模型文件？可以移动？那我生成一次就行了，后面直接拷贝了是不是，在OrinNX上
![输入图片说明](https://foruda.gitee.com/images/1692345258842821760/daa84b12_8668676.png "屏幕截图")

我弄SuperPoint-SuperGlue-TensorRT生成的engine文件是在weight文件夹下
![输入图片说明](https://foruda.gitee.com/images/1692345432823808878/8f0efb4e_8668676.png "屏幕截图")
不对，我看原始的weight文件夹下就有这些文件了
![输入图片说明](https://foruda.gitee.com/images/1692345476248337587/5cf17dbe_8668676.png "屏幕截图")
我看了下这些engine文件的时间，应该是新生成的，他们的生成时间和其他文件的时间不一样
![输入图片说明](https://foruda.gitee.com/images/1692345766119344230/a6874dd9_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1692345813817986910/c1986521_8668676.png "屏幕截图")

使用代码里面就有生成engine这一步，所以你加到vins里面估计可能也是有这一步的。
![输入图片说明](https://foruda.gitee.com/images/1692345685485526973/4caca787_8668676.png "屏幕截图")