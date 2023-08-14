大疆据说用的MSCKF，T265也据说用的MSCKF，感觉有必要自己拿D435i把MSCKF跑一遍。

这里看到一个人写的针对MSCKF的D435i的标定参数文件
https://github.com/minxuanjun/smsckf/blob/master/config/d435i.yaml
![输入图片说明](https://foruda.gitee.com/images/1691841170050547954/3d7cf665_8668676.png "屏幕截图")


```
# The modifications of the output file from Kalibr:
# 1. For each matrix (e.g. cam0/T_cam_imu), remove the brackets and minus sign for each line. Use one pair of brackets for each matrix.
# 2. Add the T_imu_body at the end of the calibration file (usually set to identity).
cam0:
  T_cam_imu:
    [0.00741782,   -0.99988674,   0.01309531,  0.00416013,
     -0.00982635,  -0.01316792,  -0.99986502, -0.01410818,
     0.99992421,    0.00728814,  -0.00992291, -0.0311931,
     0.0,           0.0,          0.0,         1.000000000000]
  camera_model: pinhole
  distortion_coeffs: [0, 0., 0.0, 0]
  distortion_model: radtan
  intrinsics: [384.484, 384.484, 316.198, 234.772]
  resolution: [640, 480]
  timeshift_cam_imu: 0.0
  rostopic: /camera/infra1/image_rect_raw
cam1:
  T_cam_imu:
    [0.00741782,   -0.99988674,  0.01309531,   -0.04584277,
     -0.00982635,  -0.01316792,  -0.99986502,  -0.01410818,
     0.99992421,   0.00728814,   -0.00992291,  -0.0311931,
     0,   0,  0,   1.000000000000000]
  T_cn_cnm1:
    [1,   0.0,   0,  -0.0500029,
     0,     1,   0,   0,
     0,     0,   1,   0.0,
     0,     0,   0,   1.000]
  camera_model: pinhole
  distortion_coeffs: [0,  0.0, 0.0, 0]
  distortion_model: radtan
  intrinsics: [384.484, 384.484, 316.198, 234.772]
  resolution: [640, 480]
  timeshift_cam_imu: 0.0
  rostopic: /camera/infra2/image_rect_raw
T_imu_body:
  [1.0000, 0.0000, 0.0000, 0.0000,
  0.0000, 1.0000, 0.0000, 0.0000,
  0.0000, 0.0000, 1.0000, 0.0000,
  0.0000, 0.0000, 0.0000, 1.0000]
```

还有两个对应的launch文件
![输入图片说明](https://foruda.gitee.com/images/1691977973236594583/00c08e6a_8668676.png "屏幕截图")

MSCKF从代码文件上看似乎并不多啊，感觉似乎还是有信心把它看懂的...

![输入图片说明](https://foruda.gitee.com/images/1691841398164034749/692e63b5_8668676.png "屏幕截图")

高飞他们似乎也有用MSCKF
https://github.com/ZJU-FAST-Lab/Elastic-Tracker/blob/0a302a2a9cc8b733e74941fdd4af3fb449447bea/src/mapping/launch/run.launch#L14
![输入图片说明](https://foruda.gitee.com/images/1691844335702774391/f2318830_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1691844362830865895/374c52dd_8668676.png "屏幕截图")