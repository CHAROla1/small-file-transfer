# 106场景 VLA Driver规划轨迹与GT偏差筛选

已将轨迹转换好，可直接使用streetgs/driver与streetgs/gt中的CSV，不需要再执行坐标转换。

## 覆盖与采用规则

- 场景全集：12月28日Edge RL step3000原106任务，逐完整clip匹配。
- 检查8批次、828任务记录，713条来源可比较，来自7个有有效数据的批次；12月24日Edge批次无有效Driver输出。12月29日Edge base尚无输出，未纳入。
- 每个场景从可比较来源中选择平均3秒ADE最大的那条结果，用于查找大偏差案例；这是跨模型、跨批次诊断组合，不能作为单批次总体效果或失败率。
- 105场景有效，275104个规划点（含每次预测的锚点）。clip_M18-2_07_20251223180751_DF_f191_291无Driver日志，保留清单及空表头，不补造数据。
- 成功/失败任务中已保存的有效规划均可纳入，任务状态和所有来源路径列在CSV。部分结果只有少量可比较预测，应同时看“有效3秒预测次数”。

## 直接打开哪些文件

- 106场景偏差排序.csv：从大到小的总清单，含ADE/FDE、采用批次、路径及已经转换的CSV位置。
- 偏差Top20.csv / 偏差Top20_StreetGS轨迹.zip：优先查看的20个大偏差案例。
- 偏差较大场景.csv：98场景满足本次诊断筛选条件。
- streetgs/driver/<clip>.csv：已转换到StreetGS原生模型世界坐标的位置，x/y/z单位m，timestamp_us单位微秒；含对应时间GT坐标。
- streetgs/gt/<clip>.csv：相同StreetGS坐标系的原始GT全轨迹，含xyzw姿态。
- trajectories/<clip>.csv：日志中的场景坐标位置及rig相对预测位置，保留GT对应和误差。
- gt/<clip>.csv：场景坐标GT全轨迹。
- previews/top12_driver_vs_gt.png：前12场景的最差3秒规划对比，图中使用场景XY坐标；标题ADE/FDE为该采用运行全部有效规划的均值，不是图中单次规划分数。
- all_candidate_runs.csv / all_plan_scores.csv：全部候选运行和每次有效规划的评分，供核验。

## 比较公式和筛选条件

选中候选轨迹（selected_candidate）每次预测的未来3秒，与原始GT按同一时间插值比较。统一10Hz的0.1、0.2、…、3.0秒共30个未来点；不计当前锚点。100ms与200ms规划先统一到此网格。

单次ADE＝30个未来时刻平面欧氏位置误差的平均；单次FDE＝3秒末端平面位置误差。每条候选运行再对其具有完整3秒GT覆盖的规划等权平均。

本次“偏差较大”参考条件为采用运行平均ADE≥3m，或平均FDE≥5m；仅用于筛选案例，不是正式验收标准。保留全部排序，也可直接挑Top20。

默认偏差是在原场景XY中计算，包含自车当前相对GT的累计偏移。另附“当前自车相对GT锚点偏差”和“锚点平移对齐后ADE”，便于区分累计偏移与后续规划差异；后者只消除起点平移，没有旋转对齐。

## 坐标转换和时间

StreetGS原生模型世界转换沿用convert_ego_to_streetgs.py，与renderer一致：

model_from_alpasim = model_from_scene_l3 × inverse(as_from_l3_basis)

读取每个场景当前l3-scenes.yaml，不是将rig相对坐标直接当作模型世界坐标。Driver和GT应用同一个变换，106个变换矩阵、配置SHA和GT SHA保存在coordinate_transforms.json。StreetGS模型世界不等于原始采集全局坐标。

Edge日志按完整三维anchor姿态转换，V6日志按原Driver代码的yaw平面转换；已对rig→scene与实际日志位置逐点校验。CSV保留日志中实际场景位置，再转换StreetGS，避免改变模型原输出。

每行保留session、step和预测时间。不同step的未来时间会重叠，这是滚动规划，不能把所有行首尾连接当成一条实际执行轨迹。Driver未来四元数未在所有批次日志中保留，所以Driver导出的是原始预测位置，不从位置反推或虚构完整姿态。

超出GT记录时间的预测点仍保留，但gt_available=0、GT和误差留空；不外推GT或将末端值重复补齐。106个场景之间坐标原点独立，不应拼接为一张全局地图。

## 验证

105有效场景的275104个点已转换。原生坐标逆变换最大位置误差1.71e-13m；三维距离不变误差最大7.05e-7m（配置矩阵有限精度）。全部点时间戳与step保持不变；从已导出CSV独立重算ADE/FDE与汇总一致。无新仿真、未修改原运行、未上传GitHub。
