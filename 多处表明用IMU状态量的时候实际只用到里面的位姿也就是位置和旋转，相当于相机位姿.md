多处表明用IMU状态量的时候实际只用到里面的位姿也就是位置和旋转，相当于相机位姿

SLC-VIO论文里
![输入图片说明](https://foruda.gitee.com/images/1676709903016750538/52598dc3_8668676.png "屏幕截图")

PL-VIO论文里
![输入图片说明](https://foruda.gitee.com/images/1676709980166492395/fa60309d_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1676709995972262196/13bad677_8668676.png "屏幕截图")

这里解读PL-VIO论文里面残差对IMU状态量求导的时候，也是说了，实际只用了位置和旋转
https://zhuanlan.zhihu.com/p/65674067
![输入图片说明](https://foruda.gitee.com/images/1676710084520263774/a2d709be_8668676.png "屏幕截图")