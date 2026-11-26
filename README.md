# 临时小文件传递

用于临时存放和传递小体积资料，不包含项目代码或完整工程。

## 本次自车轨迹

场景：clip_M18-2_07_20260109101544_DF_f0_100  
运行时间标识：20261126T170624  
数据：88帧，时间范围1.200001–9.900001秒，timestamp_us为微秒。

- ego_trajectory_streetgs.csv：StreetGS原生model world坐标；位置单位米；姿态四元数顺序qx,qy,qz,qw；参考点为自车rig原点。
- ego_trajectory.csv：原始Controller轨迹CSV，保留其全部字段和原坐标。

位置及姿态使用对应场景变换转换，时间戳保持不变。
