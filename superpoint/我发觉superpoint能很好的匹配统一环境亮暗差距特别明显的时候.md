我发觉superpoint能很好的匹配统一环境亮暗差距特别明显的时候，动态光照条件下。
https://github.com/MichiganLu/Superpoint_Android
![输入图片说明](https://foruda.gitee.com/images/1692098722615134210/7315ec1a_8668676.png "屏幕截图")


AirVO在这种灯一开一关的环境还OK，vins就G了。确实基于光流对光度还是很敏感的。
https://github.com/sair-lab/AirVO/tree/master
![输入图片说明](https://foruda.gitee.com/images/1692098586465448882/28eec840_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1692099077909627401/9f55ef02_8668676.png "屏幕截图")
https://blog.csdn.net/llllldm/article/details/128470115
![输入图片说明](https://foruda.gitee.com/images/1692104325412296027/6b448e59_8668676.png "屏幕截图")

如果对动态光照鲁棒，那岂不是夜晚跑SLAM也有解了，挂个手电筒就好！！！！！
AirVO跑的一个OIVIO数据集就是在黑暗隧道里面，手电筒照着这么走的！！！
https://github.com/sair-lab/AirVO/tree/master
![输入图片说明](https://foruda.gitee.com/images/1692107474644300081/92b0d51e_8668676.png "屏幕截图")

AirVO自己也在黑暗环境下测试了，没有开什么手电筒的
https://github.com/sair-lab/AirVO/tree/master
![输入图片说明](https://foruda.gitee.com/images/1692106445155400652/b80c137f_8668676.png "屏幕截图")