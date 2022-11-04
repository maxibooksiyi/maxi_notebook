ransac平面提取代码
![输入图片说明](https://foruda.gitee.com/images/1667476747474938337/1bac37b3_8668676.png "屏幕截图")

https://www.cnblogs.com/billwong/archive/2019/04/12/10697927.html
![输入图片说明](https://foruda.gitee.com/images/1667476831398952007/72d6bb6e_8668676.png "屏幕截图")


点云应该是pointcloud2数据，这个你需要自己写提取，处理。

每个点的xyz你是提取得出来的对吧，需要用什么去存储呢，对不对。还有最后怎么在rviz上显示平面图像呢？

真正自己写确实很多细节东西需要考虑，这样也不错，不要一个劲去百度了。


真正自己写的东西，最后才真正有底气。

杨振宁确实写过 宁拙毋巧



随机提取几个点之后，如何判断他们是否在一个平面呢，做平面拟合？看均方根误差多大？这些都得自己真正动脑思考才行。
先随机选三个点，组成一个平面，再继续选点，把所有和这个平面距离小于某个值的点选出来。
再随机选三个点，
这个迭代比如十次，选择点数最多的那个作为选出的平面。

根据三个点，得到一个平面，写一个函数。

计算点到平面的距离，写一个函数。


http://www.gaosan.com/gaokao/312941.html
![输入图片说明](https://foruda.gitee.com/images/1667522431451424233/22df1b65_8668676.png "屏幕截图")
https://zhidao.baidu.com/question/750433485205532332.html
![输入图片说明](https://foruda.gitee.com/images/1667522527847448985/1e420bc2_8668676.png "屏幕截图")


rviz绘制平面
https://cloud.tencent.com/developer/ask/sof/1100486
![输入图片说明](https://foruda.gitee.com/images/1667522685516163193/f445db33_8668676.png "屏幕截图")