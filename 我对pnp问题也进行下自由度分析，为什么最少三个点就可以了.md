清楚了对极几何约束求本质矩阵之后


我对pnp问题也进行下自由度分析，为什么最少三个点就可以了
![输入图片说明](https://foruda.gitee.com/images/1690019117417304395/8734bd82_8668676.png "屏幕截图")

pnp按理是6个自由度

或者三个点的xyz都算上是9个变量？正好求一个矩阵？

这个直接构建一个变换阵，12个未知数，这个好理解啊！！！！！
https://it.cha138.com/php/show-32734.html
![输入图片说明](https://foruda.gitee.com/images/1690019290122624105/b4e3fa40_8668676.png "屏幕截图")

DLT方法里面，说12个变量，最少用6个点对就可以了，我理解应该是这12个变量自由度是6，所以6个点对？那p3p为什么3个点对就行了。
拍自《视觉SLAM十四讲》P182
![输入图片说明](https://foruda.gitee.com/images/1690019594983343168/6ce275be_8668676.png "屏幕截图")

那8点法是8个点对还是8个点？我看了下是8对点。


或者这么看，pnp的6对点对应6个自由度？是不是好理解了。

那p3p如何理解，为啥3个点对？
https://cloud.tencent.com/developer/article/1759587?areaSource=102001.14&traceId=R05IrUD54pIY15jqjQHKb
![输入图片说明](https://foruda.gitee.com/images/1690022347224101283/84843d9d_8668676.png "屏幕截图")

那为啥对极几何需要8个点对，5个点对？


2D-2D  6自由度，5对点
2D-3D  其中几个点的知道的信息变多了！！！！，所以降低到了3对？这么理解？


![输入图片说明](https://foruda.gitee.com/images/1690034451061249624/3858607d_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1690034504894748697/20f63af3_8668676.png "屏幕截图")
这回答就有点迷乱了。
![输入图片说明](https://foruda.gitee.com/images/1690034617702171711/126fe17c_8668676.png "屏幕截图")
我再新建一个对话问就成这样了
![输入图片说明](https://foruda.gitee.com/images/1690034711395380422/9cf0010d_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1690034855643775271/353dfdde_8668676.png "屏幕截图")


![输入图片说明](https://foruda.gitee.com/images/1690040927251513773/f3724537_8668676.png "屏幕截图")

pnp本质还是需要四个点对才能真正解出来啊
https://zhuanlan.zhihu.com/p/464174769
![输入图片说明](https://foruda.gitee.com/images/1690041033533979464/ffab881e_8668676.png "屏幕截图")

p3p之所以可以3个点对，应该是除了三个点对之外，还有其他的约束关系，比如上面汇聚于一点。所以只用三个点对。
https://zhuanlan.zhihu.com/p/464174769
![输入图片说明](https://foruda.gitee.com/images/1690041280962915319/57e703bd_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1690041795973576229/bb3a4ab7_8668676.png "屏幕截图")

还是这说得清楚，一个点对可以确定两个约束关系，可能对极几何里面，一个点对只能确定一个约束关系
https://blog.csdn.net/hankerbit/article/details/82229587
![输入图片说明](https://foruda.gitee.com/images/1690041811297722321/78f01f1f_8668676.png "屏幕截图")
上面博文里面说可以立两个方程是把像素坐标两个值拆开了，所以立了两个，照这样，对极约束里面拆不开么？好像确实拆不开......
![输入图片说明](https://foruda.gitee.com/images/1690124444689119489/fcdc8d7c_8668676.png "屏幕截图")

关于为什么pnp求解里面一个点对可以提供两个约束chatgpt这么回答
![输入图片说明](https://foruda.gitee.com/images/1690073349847771594/dce32d25_8668676.png "屏幕截图")

对极几何里面一个点对提供一个约束！！！！！！！！！！！！！！！！！！！那这样好解释了！！！！！！！！！！！！！！！！
这个约束就叫对极约束或者对极几何约束！！！！
![输入图片说明](https://foruda.gitee.com/images/1690073427405982598/0ff525ee_8668676.png "屏幕截图")

ICP最少需要三对点对
![输入图片说明](https://foruda.gitee.com/images/1690074627055076317/116e9b24_8668676.png "屏幕截图")

pnp里面一个点对可以列的方程是这也，那么这就是对应的约束形式。
![输入图片说明](https://foruda.gitee.com/images/1690123801309810145/fdabff34_8668676.png "屏幕截图")

视觉SLAM十四讲里面明确说了，这个可以得到两个约束！！！！！！！！！！！
![输入图片说明](https://foruda.gitee.com/images/1690182868897862590/b1f9ee30_8668676.png "屏幕截图")

对，对极约束那个式子没法拆，我推了下，没法拆，拆不了，只能算一个约束。