ceres使用教程(自己总结)

ceres有三种求导，自动求导，数值求导，解析求导
这里针对自己写雅可比时的解析求导的情况。

关键是先自己继承ceres::SizedCostFunction类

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


用的时候这么用，先创建一个lineCoplaneFactor类的实例化对象，然后添加残差块
```
            lineProjectionFactor *f = new lineProjectionFactor(obs);     // 特征重投影误差
            problem.AddResidualBlock(f, loss_function,
                                     para_Pose[imu_j],
                                     para_Ex_Pose[0],
                                     para_LineFeature[feature_index]);
```

```
    ceres::Solver::Options options;
    options.linear_solver_type = ceres::DENSE_SCHUR;
    //options.trust_region_strategy_type = ceres::DOGLEG;
    options.max_num_iterations = NUM_ITERATIONS;
    ceres::Solver::Summary summary;
    ceres::Solve (options, &problem, & summary);
```
