ceres使用教程(自己总结)

ceres有三种求导，自动求导，数值求导，解析求导
这里针对自己写雅可比时的解析求导的情况。

关键是先自己继承ceres::SizedCostFunction类
在一个头文件里面

```
class lineCoplaneFactor : public ceres::SizedCostFunction<2, 7, 7, 4>
{
  public:
    lineCoplaneFactor(const Eigen::Vector4d &_pts_i);  //maxi add，构造函数输入参数是那些需要已知的变量
    virtual bool Evaluate(double const *const *parameters, double *residuals, double **jacobians) const;   //maxi add，输入参数是那些待优化变量
    void check(double **parameters);

    //这里定义的变量和构造函数输入的变量一致
    Eigen::Vector4d obs_i;

    Eigen::Matrix<double, 2, 3> tangent_base;
    static Eigen::Matrix2d sqrt_info;
    static double sum_t;
};
```

重写evaluate函数，残差和雅可比的计算都写在evaluate函数里面
```
Eigen::Matrix2d lineCoplaneFactor::sqrt_info;//maxi add ,为什么他们都要先定义好这两个变量呢，可能着两个量不是原有的已知变量。类里面定义的那些变量就这两个不是构造函数输入的，vins的原始代码也是这么弄的。
double lineCoplaneFactor::sum_t;

lineCoplaneFactor::lineCoplaneFactor(const Eigen::Vector4d &_obs_i) : obs_i(_obs_i)
{
};

//maxi add,如果不写下面的Evaluate函数只写上面几句，也是会报错的
bool lineCoplaneFactor::Evaluate(double const *const *parameters, double *residuals, double **jacobians) const
{
//maxi add,那我就需要确定，计算结构线共面残差的时候涉及到哪些变量，包含已知变量和待优化变量。
//maxi add，最基本的，获得结构线曼哈顿世界系下的交点坐标。这个交点也是优化变量对吧。
//maxi add,残差相对于优化变量的雅可比你还需要写出来。
//maxi add,我感觉输入两个变量就好了，确定好的平面，以及对应的结构线的交点坐标。
//maxi add，我是否还要确定协方差

    return true;
}

```




用的时候这么用，先创建一个lineCoplaneFactor类的实例化对象，然后添加残差块
在主函数cpp里面
```
            lineProjectionFactor *f = new lineProjectionFactor(obs);     // 参数是对应构造函数需要输入的已知变量
            problem.AddResidualBlock(f, loss_function,
                                     para_Pose[imu_j],
                                     para_Ex_Pose[0],
                                     para_LineFeature[feature_index]);   //参数对应待优化变量
```

```
    ceres::Solver::Options options;
    options.linear_solver_type = ceres::DENSE_SCHUR;
    //options.trust_region_strategy_type = ceres::DOGLEG;
    options.max_num_iterations = NUM_ITERATIONS;
    ceres::Solver::Summary summary;
    ceres::Solve (options, &problem, & summary);
```

参数对应上我得着重说一下，以ProjectionStructuralLine 为例，他们之间的对应关系是这样的

```
class ProjectionStructuralLine : public ceres::SizedCostFunction<2, 7, 7, 2>
{
  public:
    ProjectionStructuralLine(const Eigen::Vector4d &_pts_i, const Eigen::Matrix3d &_Rsl, 
			     const Eigen::Matrix3d &_ric, const Eigen::Vector3d &_tic);
    virtual bool Evaluate(double const *const *parameters, double *residuals, double **jacobians) const;
    void check(double **parameters);

    Eigen::Vector4d obs_i;
    Eigen::Matrix3d Rsl;
    Eigen::Matrix3d ric;
    Eigen::Vector3d tic;
    
    Eigen::Matrix<double, 2, 3> tangent_base;
    static Eigen::Matrix2d sqrt_info;
    static double sum_t;
};

```

```
	    // 在第j帧图像上的观测
            ProjectionStructuralLine *f = new ProjectionStructuralLine(obs, it_per_id.Rsl, ric[0], tic[0]); 
	   //重投影参差的构造函数，给一些固定的参数赋值
            problem.AddResidualBlock(f, loss_function,
                                     para_Pose[imu_j],
                                     para_Rws[0],
				     para_structural_line[feature_index]);

```

![输入图片说明](https://foruda.gitee.com/images/1670751427171803303/2c3350f5_8668676.png "屏幕截图")



vector2double
ceres用的double类型，所以需要把一些vector转为double类型再去参与ceres的运算。
![输入图片说明](https://foruda.gitee.com/images/1670514006338479407/3f6498d1_8668676.png "屏幕截图")


sqrt_info是协方差
![输入图片说明](https://foruda.gitee.com/images/1670585332864449856/a2522dcc_8668676.png "屏幕截图")
这是我自己写的共面线残差的协方差
![输入图片说明](https://foruda.gitee.com/images/1670749965710228558/206e8111_8668676.png "屏幕截图")

```
lineCoplaneFactor::sqrt_info = FOCAL_LENGTH / 1.2 * Matrix2d::Identity();  //maxi add，这是残差的协方差
```


这里有个细节需要注意地方是，你写成图二图三的形式，编译都会报错。
![输入图片说明](https://foruda.gitee.com/images/1670752076930627012/99365b54_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1670752474699637899/40565e0d_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1670752489830846263/22f93bd3_8668676.png "屏幕截图")