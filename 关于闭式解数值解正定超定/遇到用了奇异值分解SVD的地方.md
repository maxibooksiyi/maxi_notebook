
ICP的线性方法计算

本质矩阵解算出R T也用到了奇异值分解 SVD


看高翔最新的 自动驾驶与机器人中的SLAM 这本书
里面说，线性最小二乘问题，核心解法依旧是SVD或者特征值分解
![输入图片说明](https://foruda.gitee.com/images/1690387387251690526/eef883d5_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1690387407048707477/b16a4394_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1690388685275313832/714453c5_8668676.png "屏幕截图")

EPNP里面也用到了奇异值分解
https://mp.weixin.qq.com/s/qg2H9TLliIw1h9BaDI69Bw
![输入图片说明](https://foruda.gitee.com/images/1690470047968628301/a137d4be_8668676.png "屏幕截图")

看最后，对H矩阵SVD分解反推出雅可比矩阵和残差e0。
https://blog.csdn.net/HozenChe/article/details/125291285
![输入图片说明](https://foruda.gitee.com/images/1690639424693713726/1730589d_8668676.png "屏幕截图")