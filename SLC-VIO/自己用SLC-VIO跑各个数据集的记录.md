自己用SLC-VIO跑各个数据集的记录

MH_01_easy   可以跑完，中间有一段位姿会飘
V1_01_easy   可以跑完，轨迹效果不错，RMSE只有6厘米。
MH_03_medium  line_feature可以运行3分34秒 vins fusion也可以运行3分34秒。
跑MH_04_difficult.bag挂了，大概跑1分40秒会挂，单纯line_feature跑的时候。这段距离VINS跑完后RMSE是15厘米
MH_02_easy.bag 跑line_feature的时候在开头20秒处会挂掉，也是因为单朝一个平面了，可以先跳过这段开始，所以从30秒开始，大概可以跑2分45秒左右然后又挂掉.vins跑了之后，RMSE是12厘米。
MH_05_difficult.bag  从22秒处开始运行，line_feature可以跑1分零5秒大概，为什么是22秒因为看SLC-VIO之前跑MH_05_difficult.bag的记录是从22秒开始所以我干脆也按照这个时间开始。这个RMSE居然达到了40厘米


tum dataset-corridor4_512_16.bag   line_feature大概跑50秒左右挂掉，这个数据集场景不做，房间走廊，就是在走廊转头的时候挂掉了。 TUM的还是没法真正跑成，缺少对应双目IMU的yaml文件，只找到了单目IMU的。那euroc的yaml文件跑也不准，位姿飘。暂时不用TUM的了

20221017_1.bag可以从第17秒开始跑

跑20221016_2.bag包还是有跑飞的情况，尽管跳过了出门那里，看来确实程序鲁棒性还不够。