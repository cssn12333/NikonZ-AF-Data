# Nikon Z AF Data · 尼康 Z 自动对焦衍生数据

**原创数据与文档 · [CC BY 4.0](LICENSE)**　·　[引用信息](CITATION.cff)　·　[署名示例与来源](#许可与署名)

**相机记录了合焦，能说明曝光时眼睛清楚吗？** 这批数据从三个角度检查这个问题。连拍复算比较机身记录与框内锐度，光学和追焦模型估计目标移动的影响，元数据测试检查看图软件能否读对焦点框。三类结果分别标明依据和局限。

[浏览 46 张数据表](TABLES.md) · [下载全部 CSV 和说明](https://github.com/cssn12333/NikonZ-AF-Data/archive/refs/heads/main.zip) · [机器可读目录](catalog.csv) · [校验清单](SHA256SUMS.txt)

[离线重建全部 46 张表](https://github.com/cssn12333/NikonZ-AF-Lab/tree/main/research/data-build) · [独立复算和外部输入](https://github.com/cssn12333/NikonZ-AF-Lab/tree/main/research) · [11 份 Z5II 样片与对焦点叠加页](https://github.com/cssn12333/NikonZ-AF-Samples)

## 先看一个容易误读的结果

Z8 公开实验有 34 趟连拍、1,651 帧。只有 4 趟同时出现 `FocusResult=0` 和 `1`。在同一趟中挑一张 0 和一张 1，要求对焦框、曝光和距离码相同，得到 **389 对**，实际只用了 **87 张照片**。

|用什么方法挑出结果为 1 的那张|选中次数|逐趟等权后的比例|
|---|---:|---:|
|挑框内梯度分数更高的|384 / 389|74.83%|
|只挑拍得更晚的|385 / 389|75.00%|

再要求镜位码也相同，符合条件的配对降到 **0 对**。这批照片中，拍摄顺序本身就能解释相近的对应比例。缺少与曝光同步的取景器框色和独立的眼部清晰度盲评，**无法据此估算绿框误报率**。

可在[配对表](data/z8/matched.csv)中对照 `distance` 和 `equal` 两行。[复算方法与原始来源](Z8.md)

## 按问题查数据

|想查的问题|一项可复核的结果|数据与说明|
|---|---|---|
|距离码没变，分数还会大幅波动吗？|静态鸟靶同框、同距离码的 699 对相邻帧中，55 对分数相差至少两倍，其中 53 对镜位码差至少为 10。|[按码差分组](data/z8/position-bins.csv) · [Z8](Z8.md)|
|能根据预测提示自动跳过下一张吗？|按每段提示的首次出现延后复查 175 张，29 张分数减半。有前后两张可比的 173 张里，42 张反而是局部高点。|[复查代价](data/z8/review.csv) · [门槛敏感性](data/z8/review-thresholds.csv)|
|Z5II 的 RAW 行特征能重复看到吗？|7 份无损样片的蓝位统计最低点都在行号除以 12 余 9 的组。6 份达到全部 5 项条件，尚不能据此定位物理测距像素。|[严格计数](data/z5ii/row12_strict.csv) · [解码与几何](Z5II.md)|
|大光圈下靠近 1 厘米影响多大？|85 mm、f/1.4、初始距离 2 m、焦位固定时，理想薄透镜估计光斑直径为 2.50 个 Z5II 大图像素。|[离焦表](data/optics/axial-defocus.csv) · [公式与假设](METADATA.md)|
|看图软件会漏掉连拍信息吗？|ExifTool 13.68 的 39,996 条非空合成输入中，原版有 2,498 条缺少整组起始字段，本地试验版为 0 条。|[编号枚举](data/tools/exiftool-burst-enumeration.csv) · [工具与版本](METADATA.md)|
|预测能弥补对焦速度差吗？|在 Hermes 运动轨迹上，限速较低的四点预测与限速较高的两点预测相比，测距误差独立时领先 5.57 个百分点，相邻误差相关系数为 0.85 时落后 4.68 个百分点。|[两批运动对照](data/motion/compare.csv) · [模型条件](MODELS.md)|

## 数据范围与引用

- **46 张 CSV，共 1,862 行**，不计表头。不同表会复用相同样本，行数不表示独立拍摄次数。模型的命中判据只适用于表中指定的参数和场景。
- 数据按 UTF-8 编码，使用英文逗号分隔，空值表示缺测或不适用。建议把版本号、画幅比例和类别列按文本导入。`_pct` 表示百分比，`_pp` 表示百分点。文件行列数、说明页和 SHA-256 见[目录](catalog.csv)。
- 这里只收录派生统计、模型输出和合成测试数值，以及解释和校验它们所需的文档。未附原片、逐张拍摄记录、个人轨迹、固件、源代码或第三方原表。

## 许可与署名

© 2026 cssn12333。本仓库中原创的研究说明、表格编排、模型输出及数据汇编，在维护者有权许可的范围内采用 [Creative Commons 署名 4.0 国际许可协议](https://creativecommons.org/licenses/by/4.0/)（[全文](LICENSE)）。可以复制、改编、再发布及商用。对外分享受许可保护的内容时，请保留适用的署名与许可信息，链接到来源和许可，标明所作修改并保留已有的变更说明。无需另行申请，也无需公开自己的源代码。公共领域材料、单纯事实及法律已允许的使用不因这份声明增加限制。

**署名示例**（节选并重绘时）

> © 2026 cssn12333，取自 [NikonZ-AF-Data 的配对统计](https://github.com/cssn12333/NikonZ-AF-Data/blob/main/data/z8/matched.csv)，[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)。已节选行并重绘。原始观测来自 [Tony-Liu217 的 Z8 公开实验](https://github.com/Tony-Liu217/Nikon-Z8-Expeed7-AF-Research-and-Optimization/tree/3e77842768520eded453d0a0907fa7e2c874fd68/data/4.24_official)。

实际使用时换成相应表格、来源和修改说明。学术引用可补充具体提交号，方便复算。项目没有替上游授予原始表、照片、轨迹、代码或其他独立材料的使用权。上游署名和原始许可请按对应的 [Z8](Z8.md)、[Z5II](Z5II.md)、[运动与模型](MODELS.md)、[元数据与光学](METADATA.md) 说明核对。计算这些统计量的[原创程序](https://github.com/cssn12333/NikonZ-AF-Lab/blob/main/RIGHTS.md)采用 MIT。

Original research text and dataset contributions are licensed under [CC BY 4.0](LICENSE) to the extent controlled by cssn12333. Third-party sources retain their own terms.
