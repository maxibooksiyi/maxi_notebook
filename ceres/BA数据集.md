BAL（Bundle Adjustment in large）数据集（http://grail.cs.washington.edu/projects/bal/）
是⼀个⼤型 BA 数据集，它提供了相机与点初始值与观测，你可以⽤它们进⾏ Bundle Adjustment。现在，
请你使⽤ g2o，⾃⼰定义 Vertex 和 Edge（不要使⽤⾃带的顶点类型，也不要像本书例程那边调⽤ Ceres
来求导），书写 BAL 上的 BA 程序。你可以挑选其中⼀个数据，运⾏你的 BA，并给出优化后的点云图。
本题不提供代码框架，请独⽴完成。提⽰：
1. 注意 BAL 的投影模型⽐教材中介绍的多了个负号；
![输入图片说明](https://images.gitee.com/uploads/images/2022/0723/073021_2d913592_8668676.png "屏幕截图.png")

看来是有数据集自己用来练手跑BA的
![输入图片说明](https://images.gitee.com/uploads/images/2022/0723/074315_e5459863_8668676.png "屏幕截图.png")

ceres官方文档里面给的BA的代码示例用的也是BAL数据集
http://ceres-solver.org/nnls_tutorial.html#bundle-adjustment
![输入图片说明](https://images.gitee.com/uploads/images/2022/0724/143554_a1daf441_8668676.png "屏幕截图.png")