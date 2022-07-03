可以先找一个简单小巧的SLAM代码啃透并改进，很小的那种，就几个cpp的
总比你这么久还没能开始写代码改代码强，改vins 啃vins确实不是一下子能搞定的。

比如这个
https://gitee.com/maxibooksiyi/pl-slam
![输入图片说明](https://images.gitee.com/uploads/images/2022/0516/002752_d7dc4c39_8668676.png "屏幕截图.png")

高翔不也是写了一个么
https://gitee.com/Is235300/slambook2/tree/master/ch13/include


我搜tiny SLAM还真能搜到东西
http://wiki.ros.org/tiny_slam
![输入图片说明](https://images.gitee.com/uploads/images/2022/0516/122534_e348899c_8668676.png "屏幕截图.png")


我现在怀疑很多东西把本来简单的东西复杂化了
普罗米修斯  EGO_ws  让你看着感觉很庞大复杂，不敢自己去写。实际可以自己写，自己用简单的代码实现，这也是最近自己写ego外围代码，自己写圆框跟踪给我的体会和启发，让我有新的思路来弄SLAM，我是否也是被vins这种庞大的代码吓到了，是否可以用更简短的代码实现，找找别人简短的代码。应该可以自己写。
确实需要换个思路了，之前很多东西看着都不敢自己去写。
只敢去读别人的代码，改别人的代码。



飞控也是的，PX4那么庞大，但是其实自己可以基于一个STM32板子做出来。所以有些东西是可以自己做的，自己用更简单的方法实现的。