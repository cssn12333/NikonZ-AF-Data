# 追焦模型与模拟判读

[项目首页](README.md) · [全部数据表](TABLES.md)

## 运动轨迹上的虚拟追焦

先看 [两批行人运动下的八组对照](data/motion/compare.csv)。在 Hermes 中，独立测距误差下，限速较低的四点预测方案比限速较高的两点预测方案多命中 559,780 次。用 `(5,772,872 − 5,213,092) / (157,103 × 64) × 100` 可得 **+5.57 个百分点**。只把相邻测距误差的相关系数改为 0.85，差值变成 **−4.68 个百分点**。换一批行走轨迹，BaSiGo 的对应结果为 **+5.50** 和 **−1.26**。两侧都用四点提前、误差独立时，慢侧分别落后 1.84 和 2.65 个百分点。

实测输入只有行人平面运动。两批资料均在杜塞尔多夫采集。Hermes 使用可用的 25 场、5,010 段，原清单还有 3 场缺失。BaSiGo 取 5 场，每场按轨迹排序分层选 80 条，筛后保留 384 段。轨迹段数不能换算成独立人数。光学、误差、时钟和控制响应均由模型指定，无法从中推断具体机身或镜头的实际命中率。

- **轨迹来源**　Forschungszentrum Jülich、University of Wuppertal、Cologne University 等的 [Hermes 2009 开边界走廊实验](https://doi.org/10.34735/ped.2009.14)，以及 Forschungszentrum Jülich、University of Wuppertal、Stefan Holl、Maik Boltes、Wolfgang Mehner、Armin Seyfried 的 [BaSiGo 2013 单向走廊实验](https://doi.org/10.34735/ped.2013.6)。原始资料的使用说明见[行人动力学数据档案](https://ped.fz-juelich.de/da/)。这里仅给聚合计数与模型比较。
- **条件**　主设置为 85 mm、f/1.8、7 张/秒。每 62.5 ms 采样一次倒数物距 `q = 1/d`，d 以米计。读数延迟 30 ms，执行器一阶响应时间常数 31.25 ms。初焦与首次读数准确。`exact` 无噪声，`iid` 为独立高斯误差，`ar85` 为相邻相关系数 0.85 的一阶自回归误差。后两组的非初始读数误差标准差均为 0.0015 m⁻¹。曝光时几何弥散圆直径不超过 12 µm 计为命中。
- **方法**　`secant` 取最近两读外推到下一次送达，限速直奔目标。`ramp` 改为在一个读数周期内匀速执行。`fit4` 将匀速法改成最近至多四读拟合。`lead2` 和 `lead4` 在对应的二点、四点匀速法上再提前 31.25 ms。`28` 和 `56` 对应慢、快侧指令限速 0.28 和 0.56 m⁻¹/s。因此跨方法比较同时改变限速、拟合、提前量和移动方式。
- **分母**　`runs` 为场数，`segments` 或 `trajectories` 为段数，`shots` 为每轮曝光时点数，`draws` 为配对噪声轮数，`total` 为所有轮的判断次数。无噪声跑 1 轮，其余 64 轮。`visible` 只统计每轮目标点水平落在 36 mm 画幅内的时点，`_in` 标记该子集，画外仍能测距。重复轮次和相邻曝光相互依赖。`_pct` 是百分比，`_pp` 是百分点。

|数据表|读法|
|---|---|
|[compare](data/motion/compare.csv)|`all` 全程，`first` 首张，`first3` 前三张累计。`sec28、lead28、sec56、lead56` 依次为慢两点、慢四点、快两点、快四点的命中数。`baseline_pp、cross_pp、same_pp` 分别比较慢两点减快两点、慢四点减快两点、慢四点减快四点。|
|[grid](data/motion/grid.csv)|Hermes 的 192 组参数。`fps、delay、mm、aperture、tau_ms` 分别为帧率、读数延迟毫秒、焦距毫米、光圈值和响应时间常数毫秒。`old、slow、fast、both` 顺序同上四种计数。`gain_pp` 是跨方法合并差，`equal_run_pp` 是各场等权差。`reversals` 数出满足慢两点 < 快两点 < 慢四点的场次，`run_wins、run_ties` 比较慢四点与快两点。|
|[algorithms](data/motion/algorithms.csv) 与 [opening](data/motion/opening.csv)|前表按速度拆开五种方法，`minus` 表示前项减后项。后表将首张与其余曝光分开。独立误差时，首张差 −24.42，后续差 +6.56 个百分点。|
|[prefix](data/motion/prefix.csv)|事后检查连拍前 k 张。`available` 计已有曝光，`at_least_12` 仅取至少 12 张的段。`base、slow、fast、same` 沿用四种计数次序。`gap、pp` 为累计的跨方法命中数差、百分点差。`kth_` 只计第 k 张，分母是 `appearing × 64`。胜平负按段计，`runs_` 按场计。|
|[warmup](data/motion/warmup.csv)|另一项事后检查。将临场启动设在段首后 500 ms。`phase` 取 early、minus、nominal、plus 时，首拍分别在临场启动后 80、111.61、142.86、174.11 ms。`mode` 是提前跟踪的读数周期数，`history` 保留历史并重置焦位。`own` 与同相位临场慢四点比较。不同相位的目标时刻也变了。|

## 合成模型与判读对照

### 预测误差和可辨识性

计算对象为读数给出的预测目标。最终曝光还受到命令限速和响应滞后的影响。设采样周期 H 为 62.5 ms，`h = 1 + (delay_ms + extra_ms) / 62.5` 是从最新采样到预测目标的周期数，`n` 是拟合点数，`rho` 是一阶误差相关系数。

|数据表|读法|
|---|---|
|[weights](data/model/weights.csv) 与 [variance](data/model/variance.csv)|`w0` 到 `w3` 从新到旧，未使用的权重留空。`curvature` 为二次轨迹的偏差系数 C，偏差为 −aH²C/2，H 换算为秒，a = 0.12 m⁻¹/s²。`level、slope、target、delta` 分别看窗口均值、每周期斜率、预测值、相邻预测之差。`gain` 是方差除以单读误差方差。`sd、bias、rmse` 为标准差、偏差、均方根误差，单位 m⁻¹。|
|[comparison](data/model/comparison.csv) 与 [simulation](data/model/simulation.csv)|`sd4_over_sd2` 比较同一时距的四点与两点标准差，`unadvanced` 的两点不额外提前。`break_even_abs_acceleration` 为两者均方误差相等时倒数物距二阶导数的绝对值，单位 m⁻¹/s²。另用 131,072 组合成窗口检查预测误差均值、方差增益和均方根误差，`expected` 是理论值，`se_units` 是偏离理论值的标准误倍数。|
|[stop](data/model/stop.csv)|令 q 先以 0.20 m⁻¹/s 增加，恰在采样点停止。`after_samples` 为停住后又收到的读数数，`bias` 为无噪声外推偏差，单位 m⁻¹。|
|[correlation](data/model/correlation.csv) 与 [response](data/model/response.csv)|静止目标反例。`lag` 是更新步数。A、B 两套系统交换测量与输出滤波器，测量误差的一阶相关分别为 0 和 0.5，输出均为 10/11。第二表改变误差标准差 `error_sd` 和响应记忆系数 `response_memory`，输出相关仍可相同。`theory、true` 表示理论值，`sample` 为模拟估计。单凭焦位平滑程度无法选定测距误差模型。|

### 追焦策略的合成留出测试

[七场景基线](data/model/baseline.csv)、[短窗口](data/model/adaptive.csv)、[稳健策略](data/model/robust.csv) 使用倒数物距误差绝对值不超过 0.004 m⁻¹ 的判界，与上面的 12 µm 判界分开。基线模拟 2 秒、7 张/秒、20 ms 采样，8 组噪声和 4 种曝光相位。后两表来自各自留出的参数组合，仅选主要方法和窗口。

- `hold` 保持最新读数，`fit5` 做五点拟合，`cv2、cv5` 做两点或五点外推，`guard5` 加入跳变检查。`future` 可看未来真值，`speed_only_ceiling_pct` 是只保留限速约束的上界。`short_2.0` 检出减速后依次改用二、三、四点，`once` 只改一次，`half` 将提前量减半，`robust` 用折线拟合和候选轨迹确认应对转向与跳变。
- `scene` 区分静止、迎面、急停、反向、缺测、误锁和目标切换等情形。`primary` 为主窗口，静止看全程，迎面与变速从 400 ms 起。短窗口表的停转看首张，异常看前三张。稳健表换目标看前五张，其余事件看前三张。`first` 是首张，`next_two` 是第 2–3 张，与主窗口可能重叠。
- 基线分母 `visible` 排除 `hidden`。`phase_min_pct、phase_max_pct` 为跨曝光相位极值，`first_after_event_pct` 无对应事件时留空，`worst_miss_streak` 是最长连续可见失焦张数。留出表分母为 `n`，`near_miss、far_miss` 是偏近、偏远失误。`delta_pp = (wins_vs_cv5 − losses_vs_cv5) × 100 / n`。`bias_q、median_abs_q、p95_abs_q、mae_q` 分别为平均偏差、绝对误差中位数、第 95 百分位和平均绝对误差，单位 m⁻¹。

### 三卡合成图上的方向判读

[衍射与标定](data/model/wave.csv) 改变像差、场曲和中央参考位置。[单侧干扰](data/model/witness.csv) 比较三种中央参考 `cal` 和局部变暗、变糊等条件 `condition`。[间距扫描](data/model/spacing.csv) 改变侧卡的几何离焦光斑直径 `gap` 和附加运动模糊核的均方根半径 `rms`，均以像素计。运动核形状参考 [Levin、Weiss、Durand、Freeman，CVPR 2009，第 4.2 节](https://people.csail.mit.edu/billf/papers/deconvLevinEtalCVPR09.pdf#page=6)和[作者资料](https://webee.technion.ac.il/people/anat.levin/)，只汇总合成判读结果。

`raw` 取三卡最高分，`guarded` 加标定与判读限制，`display` 对质量警告额外拒判，`reciprocal` 要求两侧清晰度变化相反。`bucket` 中 `strong` 为主测试，`weak、small` 为小偏差，`zero` 为几何零位。`correct、wrong_direction、held_center、unknown` 是正确、报反、偏离时仍报中间、未知，合计为 `total`。零位报中间计正确，报近或远计误报。不同处理会复用相同待测图，未知保留在分母中。
