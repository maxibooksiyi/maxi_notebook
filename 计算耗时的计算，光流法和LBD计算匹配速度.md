计算耗时的计算
https://gitee.com/maxibooksiyi/slc-vio_ws/blob/master/line_feature/line_feature_tracker/src/linefeature_tracker.cpp
![输入图片说明](https://foruda.gitee.com/images/1675782152083886235/c37bb102_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1675782267011930473/390c790b_8668676.png "屏幕截图")

要用这个TicToc需要加头文件#include "tic_toc.h"
![输入图片说明](https://foruda.gitee.com/images/1675782563503259570/026a6376_8668676.png "屏幕截图")

不然编译会报错
![输入图片说明](https://foruda.gitee.com/images/1675782713191019649/b4fe10c3_8668676.png "屏幕截图")

这个头文件我看SLC-VIO是自己添加的呀，我把这个头文件拷贝过去就可以了
![输入图片说明](https://foruda.gitee.com/images/1675782800453416299/7cf6b4ef_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1675782848686610098/cec09359_8668676.png "屏幕截图")
再运行有打印出结果数据了
![输入图片说明](https://foruda.gitee.com/images/1675783004308401594/04304151_8668676.png "屏幕截图")

看了下MLSD和LSD的计算时间消耗，确实要大几倍
![输入图片说明](https://foruda.gitee.com/images/1675783855230913683/a45fa263_8668676.png "屏幕截图")
它的LBD匹配计算耗时大，希望我的光流能赢回来一些。
![输入图片说明](https://foruda.gitee.com/images/1675784074061465382/b0958bd1_8668676.png "屏幕截图")


光流法实现一次两帧的跟踪匹配用时1.5ms左右，LBD描述子计算+匹配，按照SLC-VIO论文给出的数据是66ms。我准备自己再测一遍。
![输入图片说明](https://foruda.gitee.com/images/1675787005398875587/ba3db3a9_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1675786775232337008/4cc0079b_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1675786963471124345/e3cef018_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1675786981794405838/3eb6b479_8668676.png "屏幕截图")


20230302

原来的终端应该是默认有打印LBD的计算时间的
![输入图片说明](https://foruda.gitee.com/images/1677743173610253198/b88cac55_8668676.png "屏幕截图")

可以看到之前作者写的LSD检测的耗时
![输入图片说明](https://foruda.gitee.com/images/1677744606342405915/9c1457ba_8668676.png "屏幕截图")


![输入图片说明](https://foruda.gitee.com/images/1677745418721225081/4670f8f2_8668676.png "屏幕截图")
你看看它单单LBD的计算就用了20毫秒，加上匹配用下来28毫秒。我多来几组，取平均
跑的V2_02数据集
![输入图片说明](https://foruda.gitee.com/images/1677745461088989138/2f55345c_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1677745952685608809/24ab3234_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1677745545329077239/77992a10_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1677745757306991895/218c055b_8668676.png "屏幕截图")


然后同样跑V2_02，光流跟踪+对跟踪结果检测，耗时，大部分在2ms左右，具体根据线的多或者少而来。注意我没有把少于50条就再次进行MLSD检测这个放进去算光流跟踪+对跟踪结果检测总耗时。
![输入图片说明](https://foruda.gitee.com/images/1677751704065697842/6c087956_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1677751302266617898/74a3db9b_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1677751308848568183/1328cc8a_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1677751369317306287/65babef7_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1677751596110026118/e0a37c56_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1677751521547631403/f190fd0e_8668676.png "屏幕截图")