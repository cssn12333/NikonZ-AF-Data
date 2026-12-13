# 数据表目录

[项目首页](README.md) · [CSV 目录与逐表哈希](catalog.csv)

行数均不含表头。同一批样本可能参与多种分组，不能按行累计成独立观测。

## [Z8 连拍复算与次帧预测](Z8.md)

| 表格 | 内容 | 类型 | 数据行 |
|---|---|---|---:|
| [flags](data/z8/flags.csv) | 末次对焦结果、保持位与实验状态交叉计数 | 公开样本汇总 | 7 |
| [matched](data/z8/matched.csv) | 同趟内末次对焦结果不同的配对及拍摄先后对照 | 公开样本汇总 | 7 |
| [repeat](data/z8/repeat.csv) | 固定标志、框、曝光及两种位置码的组内波动 | 公开样本汇总 | 2 |
| [box-contrast](data/z8/box-contrast.csv) | 鸟靶相邻帧镜位码变化与两倍分数波动 | 公开样本汇总 | 4 |
| [position-bins](data/z8/position-bins.csv) | 同框相邻帧按距离码和镜位码差分层 | 公开样本汇总 | 8 |
| [reversals](data/z8/reversals.csv) | 最小码差阈值与镜位换向折算的往返率 | 公开样本汇总 | 8 |
| [harmonic](data/z8/harmonic.csv) | 镜位码 1 至 8 Hz 频率扫描与 5 至 7 Hz 频带检验 | 公开样本汇总 | 4 |
| [direction](data/z8/direction.csv) | 同距离码子集按升降方向、步长与波动阈值复核 | 公开样本汇总 | 48 |
| [clock](data/z8/clock.csv) | 名义连拍帧率、记录间隔与 AF 序号增量分布 | 公开样本汇总 | 18 |
| [metrics](data/z8/metrics.csv) | 两类次帧事件的折外预测表现 | 公开样本建模 | 80 |
| [gains](data/z8/gains.csv) | 预测模型两两比较及删除单趟后的变化范围 | 公开样本建模 | 96 |
| [calibration](data/z8/calibration.csv) | 按条件组留出预测的概率分箱校准 | 公开样本建模 | 70 |
| [review](data/z8/review.csv) | 假想延后复查的收益与错过局部高点的代价 | 公开样本建模 | 16 |
| [review-thresholds](data/z8/review-thresholds.csv) | 对称高低点门槛的敏感性对照 | 公开样本建模 | 20 |

## [Z5II 行特征与对焦点投影](Z5II.md)

| 表格 | 内容 | 类型 | 数据行 |
|---|---|---|---:|
| [row12_strict](data/z5ii/row12_strict.csv) | 蓝位水平残差的整数判号及解码器对照 | Z5II 样片汇总 | 4 |
| [row12_effects](data/z5ii/row12_effects.csv) | 六组蓝位行余数的平均残差降幅与最低点计数 | Z5II 样片汇总 | 12 |
| [spectral_grid](data/z5ii/spectral_grid.csv) | 三份归档无损样片的全频点一致性检验 | Z5II 样片汇总 | 368 |
| [projection](data/z5ii/projection.csv) | 按画幅比较候选对焦点中心的投影差异 | Z5II 样片汇总 | 4 |

## [光学估算与元数据验证](METADATA.md)

| 表格 | 内容 | 类型 | 数据行 |
|---|---|---|---:|
| [axial-defocus](data/optics/axial-defocus.csv) | 固定焦位下轴向位移、圆斑直径及条纹振幅响应 | 光学模型 | 66 |
| [nfview-size](data/tools/nfview-size.csv) | NFView 合成图的框中心与尺寸对照 | 合成测试 | 42 |
| [nfview-jpeg](data/tools/nfview-jpeg.csv) | NFView 两版读取 Z50II 大图的返回框计数 | 公开样本汇总 | 2 |
| [nfview-nef](data/tools/nfview-nef.csv) | NFView 读取 NEF 内嵌预览与裁切参照的中心差 | 公开样本汇总 | 7 |
| [exiftool-burst-enumeration](data/tools/exiftool-burst-enumeration.csv) | ExifTool 13.68 连拍起始编号分组枚举 | 合成测试 | 64 |
| [exiftool-burst-history](data/tools/exiftool-burst-history.csv) | ExifTool 13.51 至 13.68 逐版连拍解析专项测试 | 合成测试 | 18 |
| [bitmap-columns](data/tools/bitmap-columns.csv) | AFInfo2 位图候选列数与邻接得分 | 公开样本汇总 | 58 |
| [exiv2-0402-public](data/tools/exiv2-0402-public.csv) | Exiv2 0402 字段与字节重建对照（公开文件） | 公开样本汇总 | 2 |
| [exiv2-0402-synthetic](data/tools/exiv2-0402-synthetic.csv) | Exiv2 0402 字段与字节重建对照（合成 JPEG） | 合成测试 | 2 |

## [追焦模型与模拟判读](MODELS.md)

| 表格 | 内容 | 类型 | 数据行 |
|---|---|---|---:|
| [compare](data/motion/compare.csv) | 两批行人运动下的限速与预测对照 | 运动轨迹仿真 | 8 |
| [grid](data/motion/grid.csv) | Hermes 的 192 种拍摄与噪声条件 | 运动轨迹仿真 | 192 |
| [algorithms](data/motion/algorithms.csv) | Hermes 的五种指令与预测方法 | 运动轨迹仿真 | 3 |
| [opening](data/motion/opening.csv) | Hermes 的首张与后续曝光分开计分 | 运动轨迹仿真 | 6 |
| [prefix](data/motion/prefix.csv) | Hermes 的短连拍累计与单张差异 | 运动轨迹仿真 | 24 |
| [warmup](data/motion/warmup.csv) | Hermes 的固定曝光时刻与跟踪预热 | 运动轨迹仿真 | 34 |
| [weights](data/model/weights.csv) | 外推权重与曲率系数 | 合成模型 | 8 |
| [variance](data/model/variance.csv) | 不同自相关下的预测方差与偏差 | 合成模型 | 56 |
| [comparison](data/model/comparison.csv) | 二点与四点的噪声比和等误差边界 | 合成模型 | 28 |
| [simulation](data/model/simulation.csv) | 解析预测误差的独立数值核对 | 合成模型 | 8 |
| [stop](data/model/stop.csv) | 突然停止后的外推偏差 | 合成模型 | 32 |
| [correlation](data/model/correlation.csv) | 两套测距与控制组合的相关序列 | 合成模型 | 14 |
| [response](data/model/response.csv) | 静止目标下一阶响应与测量相关的混淆 | 合成模型 | 2 |
| [baseline](data/model/baseline.csv) | 七种场景与六种控制方法基线 | 合成模型 | 42 |
| [adaptive](data/model/adaptive.csv) | 急停和反向时的短窗口留出检验 | 合成模型 | 50 |
| [robust](data/model/robust.csv) | 误锁与换目标时的稳健策略留出检验 | 合成模型 | 120 |
| [wave](data/model/wave.csv) | 三卡衍射仿真与参考偏移 | 合成模型 | 36 |
| [witness](data/model/witness.csv) | 三卡标定和单侧异常对照 | 合成模型 | 90 |
| [spacing](data/model/spacing.csv) | 三卡间距和附加运动模糊对照 | 合成模型 | 72 |
