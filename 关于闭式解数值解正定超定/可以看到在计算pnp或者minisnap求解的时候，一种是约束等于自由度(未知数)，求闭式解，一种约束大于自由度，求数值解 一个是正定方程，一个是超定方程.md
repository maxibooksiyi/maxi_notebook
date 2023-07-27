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