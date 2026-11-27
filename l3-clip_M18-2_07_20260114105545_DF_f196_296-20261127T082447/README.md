# 自车轨迹

场景：clip_M18-2_07_20260114105545_DF_f196_296  
运行标识：20261127T082447  
共88帧，时间范围1.200001–9.900001秒。

- ego_trajectory_streetgs.csv：StreetGS原生model world坐标；位置单位米，参考点为rig原点，姿态四元数顺序qx,qy,qz,qw。
- ego_trajectory.csv：Controller原始轨迹及其全部字段，保留原坐标。

位置和姿态使用对应场景变换，timestamp_us保持不变。全部帧逆变换校验通过。
