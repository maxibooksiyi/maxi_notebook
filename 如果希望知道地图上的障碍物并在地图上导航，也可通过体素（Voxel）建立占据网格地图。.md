如果希望知道地图上的障碍物并在地图上导航，也可通过体素（Voxel）建立占据网格地图。
体素叫体积元素，有点像像素的概念。
![输入图片说明](https://foruda.gitee.com/images/1689640063282286736/93ebf222_8668676.png "屏幕截图")
视觉SLAM十四讲里面其实就有讲
![输入图片说明](https://foruda.gitee.com/images/1689640358428196465/139abded_8668676.png "屏幕截图")

https://blog.51cto.com/u_13157605/6318627
![输入图片说明](https://foruda.gitee.com/images/1689692064971418903/d80ad322_8668676.png "屏幕截图")

高飞亲自的回答
https://www.zhihu.com/question/58585356/answer/160183973
![输入图片说明](https://foruda.gitee.com/images/1689692226856467912/ca8c1e9f_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1689692240449410563/3a66057c_8668676.png "屏幕截图")

看来高飞做了这方面的工作！！！！
直接基于无序点云（这是一种常用于mapping，却对planning 不直观的地图形式，因为点与点之间无序），可不可以作path finding呢？答案也是可以的。在3d space里（无人机）可以参见我主页里的第一篇paper。

高飞之前一个工作确实就是直接基于点云做路径规划。
https://www.bilibili.com/video/BV1G4411P7cq/?spm_id_from=333.999.0.0&vd_source=7485d91e473ff9c14cdf7554a8a9b6d1
![输入图片说明](https://foruda.gitee.com/images/1689693237114807657/c86f1867_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1689693091035494121/d4eabc3b_8668676.png "屏幕截图")


TSDF里面就有体素的概念
https://bqleng.blog.csdn.net/article/details/108587958
![输入图片说明](https://foruda.gitee.com/images/1689821600945279085/f018af80_8668676.png "屏幕截图")
ESDF也有体素的概念
![输入图片说明](https://foruda.gitee.com/images/1689822372170052979/e68c5e4c_8668676.png "屏幕截图")

ESDF地图和可以占据栅格地图相互转换，那高翔所说的那个就好理解了！！！！如果希望知道地图上的障碍物并在地图上导航，也可通过体素（Voxel）建立占据网格地图。有了占据栅格地图，ESDF也就好说了。
https://blog.csdn.net/qq_41035283/article/details/120650704
![输入图片说明](https://foruda.gitee.com/images/1689822396032956329/9be42f47_8668676.png "屏幕截图")


可以看到，占据栅格地图，如果为了节省存储，可以转为八叉树地图，如果为了更好路径规划，可以转为ESDF地图。

这个可以把TSDF转为ESDF
https://www.sohu.com/a/336745141_715754
![输入图片说明](https://foruda.gitee.com/images/1689823764554004371/2c66777b_8668676.png "屏幕截图")

这里也可以看出，八叉树地图用来降低三维栅格地图或者体素地图的存储的！！！！高飞说的没错。
https://zhuanlan.zhihu.com/p/597338459
![输入图片说明](https://foruda.gitee.com/images/1689956765332222509/eba555a2_8668676.png "屏幕截图")