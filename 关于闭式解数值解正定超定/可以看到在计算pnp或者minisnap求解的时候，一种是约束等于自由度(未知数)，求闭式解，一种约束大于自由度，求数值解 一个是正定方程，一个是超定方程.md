可以看到在计算pnp或者minisnap求解的时候，一种是约束等于自由度(未知数)，求闭式解，一种约束大于自由度，求数值解。
一个是正定方程，一个是超定方程

所以计算pnp ICP，你可以几个点算出闭式解，也可以转为优化问题，超定方程，用最小重投影误差，计算数值解


minisnap把目标函数写成了半正定二次型，也是正定方程
![输入图片说明](https://foruda.gitee.com/images/1690252861178160993/670685d0_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1690252844777977585/afb4bbcf_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1690253147531517552/991374b6_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1690272674661955717/950a727f_8668676.png "屏幕截图")

还有什么叫解析解 数值解  解析解就是闭式解吧？
![输入图片说明](https://foruda.gitee.com/images/1690272803410045928/ba1db590_8668676.png "屏幕截图")

确实是闭式解和数值解
![输入图片说明](https://foruda.gitee.com/images/1690285011387461653/7ed3707d_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1690285086776475658/a7131cea_8668676.png "屏幕截图")

确实超定方程就是约束量大于自由度，找不到精确解！！！！
![输入图片说明](https://foruda.gitee.com/images/1690285150159027830/a8dca0d7_8668676.png "屏幕截图")


超定方程最小二乘解
![输入图片说明](https://foruda.gitee.com/images/1690464706201141526/7c37b145_8668676.png "屏幕截图")



![输入图片说明](https://foruda.gitee.com/images/1690468045891540445/c44d603c_8668676.png "屏幕截图")



SLAM后端中的增量方程就是超定方程，求解就是最小二乘求解，算雅可比是为了得到近似的线性方程
![输入图片说明](https://foruda.gitee.com/images/1690512954529873720/8fd260d7_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1690512965346423666/38179251_8668676.png "屏幕截图")

超定方程的求解方法有最小二乘和奇异值分解
![输入图片说明](https://foruda.gitee.com/images/1690513818600979473/494fcef2_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1690514427120745035/18a48574_8668676.png "屏幕截图")


线性优化和非线性优化的关键可能是，线性优化可以求出解析解，非线性优化只能求数值解或者近似解
https://zhuanlan.zhihu.com/p/412754415
![输入图片说明](https://foruda.gitee.com/images/1690532861674541778/d22fd751_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1690532936176446161/e40e1484_8668676.png "屏幕截图")