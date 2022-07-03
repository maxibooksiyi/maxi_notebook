初始化的时候，图像就是SFM处理

后面跑的时候，先用光流跟踪特征点，把这些图像特征点保存，再三角化（在estimate.cpp里面）。


https://gitee.com/maxibooksiyi/CUGB_kaitibaogao/wikis/%E6%84%9F%E8%A7%89%E5%8F%AF%E4%BB%A5%E8%87%AA%E5%B7%B1%E5%85%88%E7%94%A8opencv%E5%AE%9E%E7%8E%B0%E4%B8%80%E4%B8%AA%E7%AE%80%E5%8D%95%E7%9A%84SFM
![输入图片说明](https://images.gitee.com/uploads/images/2022/0703/222642_782e723b_8668676.png "屏幕截图.png")
![输入图片说明](https://images.gitee.com/uploads/images/2022/0703/222706_8caa67e4_8668676.png "屏幕截图.png")
![输入图片说明](https://images.gitee.com/uploads/images/2022/0703/222727_a7e1cf21_8668676.png "屏幕截图.png")