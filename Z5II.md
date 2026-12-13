# Z5II 行特征与对焦点投影

[项目首页](README.md) · [全部数据表](TABLES.md)

## Z5II 的 RAW 行特征与对焦点投影

7 份无损 NEF 经 rawpy 解码后，在未旋转数组中从 0 开始数，行号除以 12 余 9 的蓝位组都给出了最低的平均水平残差。初始归档样本 3 份满足全部条件，另外 4 份评测样本中只有 3 份满足，未达到事先设定的全部复现要求。行统计无法识别物理测距像素，也不能说明一张照片是否合焦。

### 样本和解码器

`archive` 来自 [raw.pixls.us](https://raw.pixls.us/) 的 [CC0](https://creativecommons.org/publicdomain/zero/1.0/) 样片。几何表使用其中 11 份，RAW 表仅用可解码的 3 份无损文件。其余 8 份 HE 系列未计作阴性。用 1 份全幅文件选定余数，另外 2 份固定检验。`reviews` 取自 [dkamera](https://www.dkamera.de/testbericht/nikon-z5ii/beispielaufnahmen.html) 和 [Photography Blog](https://www.photographyblog.com/reviews/nikon_z5_ii_review)，每家各 2 份无损样片。`cohort` 区分这两组，`files` 为组内文件数。rawpy 0.28.0 使用 LibRaw 0.22.2，dnglab 0.8.0 对同一批文件复算，两组解码结果不能相加当作拍摄次数。

### 表格与口径

- [六个行余数](data/z5ii/row12_effects.csv) 只用 rawpy。对每个蓝位计算 `|2 × 中心 − 左邻 − 右邻|`，左右各隔两列。按 48 × 48 个蓝位分块，按行余数 `remainder` 分成六组。三点均须高于黑电平加 32 且低于白电平的 95%，每组至少保留 192 个位置，六组中位数的中位数至少为 2。每组残差中位数加 0.5 取自然对数，减去另五组的对数均值。单片内各合格块等权平均得 d，降幅取 `100 × (1 − exp(d))`。`mean_reduction_pct` 再对各片降幅等权平均，负值表示升高。`files_lowest` 为该组严格最低的文件数。
- [严格计数](data/z5ii/row12_strict.csv) 采用 v1.1 整数判号。对组中位数 m 令 `v = 2m + 1`，把目标组的 v 五次方与另五组 v 的乘积比较。`strict`、`ties`、`higher` 分别计小于、相等和大于，三者之和为 `tiles`。`strict_pct` 为同一解码器和来源组内 `100 × strict / tiles`，平手留在分母。各片合格块数不同，解码读数变化也可能改变入选块数。`files_passed` 统计同时满足五项条件的文件数。每片至少 100 个合格块、余 9 严格最低、降幅至少 10%、严格同向超过 60%、按 96 行条带做 8192 次随机轮换所得尾部比例不超过 0.01。
- [频谱网格](data/z5ii/spectral_grid.csv) 用同一批 3 份归档无损样片，换用可见阵列及另一项统计量。`axis` 为行或列，`parity` 中 p 后两位依次表示行列奇偶，0 为偶。按 96 × 96 同色块计算相邻同色样本差的绝对值加一后取自然对数，逐带去趋势、加 Hann 窗并比对相位。`m` 为频点，`period_px = 192 / m`，单位为原始行或列。`mean_R` 为各片相位一致度的平均值，越接近 1 越一致。每片通过 8191 次条带随机移位，以 368 项中最大的一致度加权统计量 `R × √条带数` 为对照，采用加一修正。`files_passed` 统计校正后尾部比例不高于 0.01 的文件数。全部 3 份都通过的 4 项均沿行，其中 p01、p11 在 12 行处都通过。不能将同片两种分析视作独立采样。
- [画幅投影](data/z5ii/projection.csv) 汇总 11 份文件的 287 条点记录。`crop`、`frames`、`observations`、`distinct_points` 分别为画幅、文件数、点记录数和画幅内去重格点数。`fp_full` 与 `fp_output` 对应 [Focus Points v3.6](https://github.com/FocusPointsLrC/Focus-Points/blob/v3.6/focuspoints.lrplugin/NikonDelegates.lua#L284-L293) 按完整画布与输出画布传入尺寸的两种假设。`digikam` 使用 [digiKam 9.2.0](https://invent.kde.org/graphics/digikam/-/blob/v9.2.0/core/libs/metadataengine/focuspoint/focuspoints_extractor_nikon.cpp#L93-151) 多点公式。`outside` 计裁边前中心越界次数，`median_px` 和 `max_px` 为相对 `fp_full` 的欧氏距离中位数和最大值，单位为对应画幅的输出像素。1:1 组有 16 个 digiKam 公式中心越界。这里只比较公式，尚无相机回放位置真值。
