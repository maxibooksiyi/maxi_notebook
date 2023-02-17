视频可以到这里看：https://www.bilibili.com/video/BV1mW4y1m754/?spm_id_from=333.337.search-card.all.click&vd_source=7485d91e473ff9c14cdf7554a8a9b6d1
难得的视频来讲这个点线SLAM的
![输入图片说明](https://foruda.gitee.com/images/1665159073743954851/042adf2b_8668676.png "屏幕截图")
他们的效果似乎比PL-VINS structVIO还要好，论文里面这么说的，但是他们没有开源代码，他们基于openVINS做的。

https://blog.csdn.net/qq_27399933/article/details/102614873
https://blog.csdn.net/weixin_50508111/article/details/125857158
![输入图片说明](https://foruda.gitee.com/images/1665158232421173143/2e68b2cf_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1665158240473261301/5783ccbf_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1665158247968056080/83da9047_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1665158261491694130/73596571_8668676.png "屏幕截图")
![](https://foruda.gitee.com/images/1665158277149184578/817bd054_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1665158290015148496/33d32dcc_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1665158348237621978/7b3885eb_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1665158356136694357/94a4c283_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1665158366170853940/2f407392_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1665158373674899737/b0009fcc_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1665158387369718358/a722efdf_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1665158398464097438/bf853394_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1665158412982930167/2b6718f0_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1665158428499483287/a2af1d5f_8668676.png "屏幕截图")


这是里面提到的那篇论文
Structural Regularity Aided Visual-Inertial Odometry With Novel Coordinate Alignment and Line Triangulation
![输入图片说明](https://foruda.gitee.com/images/1665159440397312045/807add83_8668676.png "屏幕截图")
https://ieeexplore.ieee.org/abstract/document/9842325
![输入图片说明](https://foruda.gitee.com/images/1665159498146812475/23102023_8668676.png "屏幕截图")
Abstract:
Man-made buildings exhibit structural regularity, which can provide strongly geometrical constraints for Visual-Inertial Odometry (VIO) systems. To make full use of the structural information, we propose a new structural regularity aided VIO with novel coordinate alignment and line triangulation under Manhattan world assumption. The proposed VIO system is built upon OpenVINS [1] and partly based on our previous work [2]. The proposed coordinate alignment method makes the Jacobians and reprojection errors become concise but also makes the required computation number for transformations decrease. In addition, a novel structural line triangulation method is provided, in which the global orientation of a structural line is used to refine its 3D position. All the novelties result in a more accurate and fast VIO system. The system is tested on EuRoC MAV dataset and a self-collected dataset. Experimental results demonstrate that the proposed method obtains better accuracy compared with state-of-the-art (SOTA) point-based systems (VINS-Mono [3] and OpenVINS [1]), point-line-based systems (PL-VINS [4] and Wei et al. [2]), and structural line-based system (StructVIO [5]). Notably, the self-collected dataset is recorded on Manhattan world scenes, and is also full of challenging weak texture and motion blur situations. On the dataset, the accuracy of our method is increased by 40.7% compared with the SOTA point-line-based systems.

![输入图片说明](https://foruda.gitee.com/images/1665159558862012739/75b990fc_8668676.png "屏幕截图")