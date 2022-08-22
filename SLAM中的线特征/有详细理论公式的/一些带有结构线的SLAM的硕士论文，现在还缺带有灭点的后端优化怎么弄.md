现在还缺带有灭点的后端优化怎么弄

![输入图片说明](https://foruda.gitee.com/images/1661082491448715336/屏幕截图.png "屏幕截图.png")
https://kns.cnki.net/kcms/detail/detail.aspx?dbcode=CMFD&dbname=CMFDTEMP&filename=1022437087.nh&uniplatform=NZKPT&v=38Tg8n98wuuxFNK7nBK2xOM-Xk0FeXgEhtHRQoGq4PcuA65N7bxi16HaZ-m8jsYd
![输入图片说明](https://foruda.gitee.com/images/1661082511485966392/屏幕截图.png "屏幕截图.png")

![输入图片说明](https://foruda.gitee.com/images/1661082646570808570/屏幕截图.png "屏幕截图.png")


灭点，曼哈顿引入后的优化策略是需要思考的。
![输入图片说明](https://foruda.gitee.com/images/1661082696300070093/屏幕截图.png "屏幕截图.png")


![输入图片说明](https://foruda.gitee.com/images/1661095253420190158/屏幕截图.png "屏幕截图.png")
https://kns.cnki.net/kcms/detail/detail.aspx?dbcode=CMFD&dbname=CMFD202201&filename=1021857708.nh&uniplatform=NZKPT&v=P6MlSxUu61RThasiDWhy37AGaDYoNZzsRvfVKBQkzlXD7Ry9DZYLbqLQ-6TnPQVq
![输入图片说明](https://foruda.gitee.com/images/1661095231057422444/屏幕截图.png "屏幕截图.png")
![输入图片说明](https://foruda.gitee.com/images/1661095425754328749/屏幕截图.png "屏幕截图.png")
这个人提出了PSL-SLAM
![输入图片说明](https://foruda.gitee.com/images/1661096249610779852/屏幕截图.png "屏幕截图.png")
![输入图片说明](https://foruda.gitee.com/images/1661096207641643932/屏幕截图.png "屏幕截图.png")


这个人的导师正是邹丹平
![输入图片说明](https://foruda.gitee.com/images/1661095708051307868/屏幕截图.png "屏幕截图.png")


我们回想BA三要素  残雅可比  协方差，把这些确定下来就可以了对吧。
但是这些真正严格叫你写公式你还真写不出来。这就是后面你需要弄。


你应该可以灵活加入一个残差项，不管是多加一个传感器还是多加一个结构线的残差项，我觉得你需要做到这个层次。

还是得先能够把vins严格推导一遍。