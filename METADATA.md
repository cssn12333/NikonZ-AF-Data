# 光学估算与元数据验证

[项目首页](README.md) · [全部数据表](TABLES.md)

## 固定焦位下的轴向离焦

[轴向位移表](data/optics/axial-defocus.csv)用理想薄透镜估计被摄体移动后会产生多大的光斑。以 85 mm、f/1.4、焦平面到目标 2 m 为例，锁住焦位后目标靠近 10 mm，模型给出约 2.50 像素的光斑直径。表中没有模拟眼部识别、镜头驱动或相机确认合焦的规则。

- `focal_mm` 是焦距，`f_number` 是光圈值。`sensor_distance_m` 是初始焦平面到目标的距离，单位米。`object_mm` 和 `image_mm` 分别从薄透镜量到物体和成像面，单位毫米。`magnification` 取初始放大率的绝对值。
- `toward` 表示靠近，`away` 表示远离。`toward_10mm_px` 给出靠近 10 mm 后的光斑直径，`toward_for_2px_mm` 给出达到 2 像素直径所需的靠近量。同类列按列名换算。`signed_*px_period_toward_10mm` 是靠近 10 mm 时指定周期的正弦条纹振幅比，负值表示反相。
- 用[尼康 Z5II 规格](https://onlinemanual.nikonimglib.com/z5II/zh-cn-prc/specifications_379.html)估计横向尺度 `p = 35.9/6048` 毫米每像素。取焦距 `f`、初始物距 `u`、光圈值 `N` 和轴向位移 `Δ`，远离为正，长度统一为毫米。光斑直径为 `f² |Δ| / (N p (u − f) (u + Δ))` 像素。参见[薄透镜模型](https://www.pbr-book.org/4ed/Cameras_and_Film/Projective_Camera_Models)和[均匀圆斑的条纹响应，式 6](https://cave.cs.columbia.edu/Statics/publications/pdfs/Nayar_TR89.pdf#page=11)。模型未计像差、衍射、锐化或内对焦造成的变化。

## 连拍元数据与焦点框

下列数据衡量元数据读取、分组和坐标换算。软件读出的点名、框数或结果码不能单独证明曝光时眼部清晰。`Z5_2`、`Z50_2` 分别表示 Z5II 和 Z50II。`bitmap` 表示点阵位图，`direct` 表示直接记录的矩形。不同表会复用输入，请勿跨表累计样本数。

### ExifTool 连拍字段

[编号枚举](data/tools/exiftool-burst-enumeration.csv)比较 ExifTool 13.68 原版 `stock` 和本地试验版 `trial`。试验版仅将 [Nikon 0x0056 的 BurstFlag](https://github.com/exiftool/exiftool/blob/a0eb57a5eb9f043bd67530fec6efece88931bb64/lib/Image/ExifTool/Nikon.pm#L12299-L12356) 判断宽度从默认的 8 位改为 32 位。合成小端 0100 记录，目录号 100、趟内序号 5，起始编号遍历 [1 至 9999](https://onlinemanual.nikonimglib.com/z5II/zh-cn-prc/csmd_file_number_sequence_238.html)。

每行按卡槽 `slot`、起始类型 `type_code` 和起始编号除以 8 的余数 `remainder` 分组。`tested` 为非空输入总数，`exact` 为起始卡槽、目录、编号、类型和趟内序号五项全对的数量，`missing` 为五项全缺，`wrong` 为其他不符，`warnings` 记录警告或解析异常。原版每 39,996 条合成输入有 2,498 条全缺，均为类型 0 且余数 0。试验版全缺数为零。真实连拍的编号分布未知，不能据此估算用户的漏读率。

[逐版对照](data/tools/exiftool-burst-history.csv)覆盖 [13.51 到 13.68](https://github.com/exiftool/exiftool/blob/a0eb57a5eb9f043bd67530fec6efece88931bb64/Changes#L7-L291)。请按文本读取版本号，`production` 为 1 表示上游标记的生产版。`original` 和 `trial` 对应每版原件及本地试验副本。`tap_checks` 为 9 个输入的 18 项断言，`cases` 为另一组 11 条短例。各组的 `pass` 表示通过数，`unchanged` 表示 11 条中两版输出未变的条数。`empty_controls` 是短例中的空记录数，`kept_empty` 是仍保持为空的条数。

### AFInfo2 0402 点阵与字段

[候选列数表](data/tools/bitmap-columns.csv)按机型和列数 `columns` 汇总。将每份记录的置位从零开始按行排入候选网格。`files` 为文件数，`points` 为置位总数。`horizontal` 和 `vertical` 分别计向右、向下的相邻置位对，`edges` 为两者之和。`mean_edges_per_point` 是逐份计算边数除以点数后等权平均的值。`single_group_files` 统计四邻接下只有一个连通分量的文件数。`unique_best_files` 和 `tied_best_files` 统计当前列数在 11 至 39 列中边数独占最高和并列最高的文件数。

Z5II 的 13 份文件均在 23 列独占最高，Z50II 的 6 份文件均在 21 列独占最高，与 [ExifTool 点阵表](https://github.com/exiftool/exiftool/blob/a0eb57a5eb9f043bd67530fec6efece88931bb64/lib/Image/ExifTool/Nikon.pm#L1635-L1669)吻合。这里选择了紧密多点样本。单点会使所有列数同分，斜线也可能偏向错误列数。

Exiv2 的[公开样本表](data/tools/exiv2-0402-public.csv)和[合成输入表](data/tools/exiv2-0402-synthetic.csv)分别比较 [PR #9547 指定版本](https://github.com/Exiv2/exiv2/commit/51d04e3ab33690ae6b04589a5a5f3df2e6164e9c)与两个 `baseline`，即[父提交](https://github.com/Exiv2/exiv2/commit/6c0f61e1289bbb7688379ed60f052459206638f8)和 [0.28.9](https://github.com/Exiv2/exiv2/releases/tag/v0.28.9)。每张表两行使用相同输入。`records_0402` 按机型和记录方式拆分，`legacy_controls` 另计 D750 对照。`numeric_matches` 为与参照相符的非空数值数，`point_name_matches` 是外部程序按表生成并核对的点名数，保留重复。`reconstructed_bytes` 为逐字节重建相符的总量，每块 80 字节。`artist_preserved_0402` 为改写合成 JPEG 的 Artist 后原块保留数，空白表示该轮未测。

### NFView 读框与图像尺寸

- [合成尺寸表](data/tools/nfview-size.csv)调用[开发版读取函数](https://github.com/harrymings/NFView/blob/332209d8bdc03e64fa86305ed67d57761ce2e012/nfview/metadata.py#L280-L304)。`point` 取中心、偏心或边缘，`scenario` 的 L、M、S 假设视场相同，DX-crop 假设中心裁切。`w,h` 为输出尺寸。`compare_*` 是按假设计算的框，`actual_*` 是函数返回值。`x,y` 为中心，框宽高及中心欧氏距离 `error_output_px` 均以输出像素计。`status` 标记中心对齐、偏移、缺失或画外，`size_status` 单独比较宽高。无返回框时实测坐标留空。12 个 M 档用例中，4 个中心偏移，4 个缺框，4 个中心相同但宽高改变。尚缺真实 M 档照片验证这些假设。
- [大图对照](data/tools/nfview-jpeg.csv)在同一组 Z50II JPEG 上比较 [beta](https://github.com/harrymings/NFView/blob/e2c24ee3dd118aaab821f0f65a2d8e2a2f69cd5d/nfview/metadata.py#L21-L66) 和 [dev](https://github.com/harrymings/NFView/blob/332209d8bdc03e64fa86305ed67d57761ce2e012/nfview/metadata.py#L351-L375)。`files` 计文件，`nonempty_files` 计至少返回一个框的文件，`bitmap_boxes` 和 `direct_boxes` 分别计位图和直接框，`all_boxes` 计返回框总数。
- [NEF 预览对照](data/tools/nfview-nef.csv)比较开发版返回中心和按居中裁切、裁边后计算的参照中心。`layout` 区分原生画幅、DX 裁切、方形与宽幅。`median_center_error_px` 和 `max_center_error_px` 为各组按框统计的中心距离中位数与最大值，单位输出像素，保留到百分位。20 份预览共 296 个框，含重复场景。这里未用尼康回放位置校准，也未观察应用界面的最终绘制结果。

这些表使用的公开照片来自 [raw.pixls.us](https://raw.pixls.us/)、[Photography Blog](https://www.photographyblog.com/reviews/nikon_z5_ii_review)、[dkamera](https://www.dkamera.de/) 和 [Optyczne](https://www.optyczne.pl/509.10-Test_aparatu-Nikon_Z50_II_Zdj%C4%99cia_przyk%C5%82adowe.html)。本节仅提供聚合统计或自行生成的测试结果。
