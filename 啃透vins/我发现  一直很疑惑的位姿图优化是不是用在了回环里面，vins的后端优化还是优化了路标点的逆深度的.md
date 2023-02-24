
我发现  一直很疑惑的位姿图优化是不是用在了回环里面，vins的后端优化还是优化了路标点的逆深度的


https://gitee.com/maxibooksiyi/VINS-Fusion/tree/master/loop_fusion/src
![输入图片说明](https://foruda.gitee.com/images/1663268646918572321/bbbd9722_8668676.png "屏幕截图")

还分四自由度的位姿图优化和六自由度的位姿图优化
https://www.bilibili.com/video/BV183411E7m2?spm_id_from=333.337.search-card.all.click&vd_source=7485d91e473ff9c14cdf7554a8a9b6d1
![输入图片说明](https://foruda.gitee.com/images/1663268166970838616/ef2f5e33_8668676.png "屏幕截图")

崔华坤的位姿图优化也是放在了回环这里讲的！！！！
![输入图片说明](https://foruda.gitee.com/images/1663268227484123380/37688174_8668676.png "屏幕截图")

所谓位姿图优化就是只优化相机位姿了，不优化路标点了。
![输入图片说明](https://foruda.gitee.com/images/1663268325740636911/71946abe_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1663268358316775810/3b9d83ab_8668676.png "屏幕截图")


是的，位姿图优化用在了回环里面
![输入图片说明](https://foruda.gitee.com/images/1677232036966417725/56f48461_8668676.png "屏幕截图")