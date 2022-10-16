大部分SLAM系统都应用了静态环境假设，这使得它们难以在复杂动态环境中部署。此外，传统的基于学习的SLAM方法往往都是利用目标检测或语义分割剔除动态物体上的特征，但这样有两个弊端：其一是实际环境中的动态物体不一定被预训练，另一是算法无法区分"动态物体"和"静止但可能移动的物体"。

在2022论文"DytanVO: Joint Refinement of Visual Odometry and Motion Segmentation in Dynamic Environments"中，作者提出了一种动态环境下的直接视觉里程计，并认为相机位姿估计和动态物体分割应该联合优化，该文章来源于卡耐基梅隆大学，与TartanVO是同一团队。
https://mp.weixin.qq.com/s/aA01mQQQ8whKvVJ2QqnnkQ
![输入图片说明](https://foruda.gitee.com/images/1665902793678097264/83808fd0_8668676.png "屏幕截图")