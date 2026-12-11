# 图型识别、数据结构与 R 技术选择

根据截图证据选择方法；下表为候选，不代表源图使用的真实软件。优先核对当前版本官方帮助。

| 图型 / 识别线索 | 教学数据结构（外部文件） | 常用 R 包与实现线索 |
|---|---|---|
| 散点、拟合、分组回归 | 每行一个观测；x、y、group、id | ggplot2：geom_point、geom_smooth；明确拟合模型与置信带 |
| 条形/柱形、堆叠比例 | 类别、组别、计数或原始数值、重复样本 | ggplot2：geom_col/geom_bar；区分给定数值/计数，明确堆叠或比例分母 |
| 箱线、抖动点、小提琴、雨云 | 样本 ID、组、数值；独立或配对 ID | ggplot2：geom_boxplot、geom_jitter、geom_violin；ggdist 适用于区间和半分布 |
| 折线与误差带 | 样本 ID、时间、组、观测值 | ggplot2：geom_line、geom_ribbon；同一样本连接、汇总均值和区间须正确 |
| 火山图、MA 图 | feature、log2FC、pvalue/padj；MA 加平均表达 | ggplot2 + ggrepel；明确 y 为 -log10 的概率类型、阈值与标签选取规则 |
| 富集气泡图 | term、gene_count、gene_ratio、padj、category | ggplot2；clusterProfiler/enrichplot 仅在已有兼容真实对象或确实需要执行富集时使用 |
| 矩阵热图、注释与聚类 | 行 feature、列 sample 的数值矩阵；独立 sample/feature 注释表 | ComplexHeatmap + circlize；简单热图可用 pheatmap 或 ggplot2；明确标准化方向、距离及聚类 |
| 相关热图 | 样本 × 连续指标矩阵 | cor + ggplot2/ComplexHeatmap/corrplot；不可把表达矩阵误称相关矩阵 |
| PCA/PCoA 与椭圆 | 样本 × 特征矩阵、分组表；或明确模拟的坐标表 | stats::prcomp / cmdscale 或 vegan（距离/生态排序）+ ggplot2；轴解释率必须由真实示例计算；椭圆不是默认置信区间 |
| UMAP/t-SNE 嵌入 | cell_id, dim1, dim2, cell_type；若要演示算法用模拟特征矩阵 | 仅展示坐标用 ggplot2；算法流程用 uwot / Rtsne；Seurat 只在确实有相应对象并需要其接口时加载 |
| 单细胞 DotPlot | cell_type × gene 的平均表达与检测比例，或细胞表达和元数据 | ggplot2；Seurat::DotPlot 适用于 Seurat 对象；明确色值是否缩放、百分比定义 |
| 密度山脊、核密度 | group、value 或二维观测 | ggridges / ggplot2；注意带宽、密度的归一化和样本量 |
| UpSet、Venn | element 与集合归属的布尔列或长表 | ComplexUpset/ComplexHeatmap；简单 Venn 可用 ggVennDiagram；交集计数而非任意权重 |
| Alluvial/Sankey、弦图 | 逐阶段类别及流量，或者 source、target、weight；需要时独立节点表 | ggalluvial / circlize，核对流向、计数和守恒；区分阶段数据和任意网络 |
| 网络、系统发育 | node_id、edge from/to/weight，树可另用结构化树文件（必要时附元数据表） | igraph + ggraph；树用 ape/ggtree；不根据枝形猜测真实进化关系 |
| Circos、环形热图 | sector、start、end、value/组别，或矩阵及行分组 | circlize、ComplexHeatmap；核对扇区、方向、轨道与坐标体系 |
| 生存曲线 | 每个虚拟对象的随访时间、事件状态、组 | survival + survminer 或 ggplot2；模拟删失，KM 估计来自输入，不编造风险表 |
| 生态组成、群落排序 | 样本 × taxa 矩阵及 metadata | vegan + ggplot2；明确相对丰度分母、距离算法、转换 |
| 复杂多面板 | 每个子图所需独立或共享输入文件，同一 ID 对齐 | patchwork/cowplot 组合 ggplot；混合 grid/base 对象优先验证可行的组合与导出方式 |

## 图义与模拟数据细节

- 一行对应一个观察单位；用同一 ID 表达配对、重复测量或多面板关联，避免把技术重复当生物重复。
- 模拟 pvalue/padj 必须在 [0,1]，若需从观测检验得到则按示例假设选择方法并解释；不要把虚拟 p 值称为真实推断。零值遇 log10 需明确处理，不悄悄制造有限值。
- 计数为非负整数，相对丰度或百分比范围正确，比例图组内总和符合定义；相关矩阵应由观测计算、对称、对角线为 1。
- 箱线须由观测计算四分位数，小提琴须有足够点；误差棒不明时向用户确认，或者明确选择示例所用 SD/SE/CI，绝不声称与原图一致。
- 图例和轴应与派生变量一致，不能仅改标签实现 log 转换；色板、阈值与各组因子顺序集中在适当分区。
- 复杂矩阵读取后保留行列 ID；仅对数据列转换矩阵；按 ID 对齐注释与矩阵。统计标准化需说明按行还是按列。
- 数据表应适于手工替换：简明字段名、第一行为表头、无多余行号、非必要避免缺失值；XLSX 不使用复杂公式/合并单元格。
- 若图用模拟坐标/统计结果，不能宣称重跑原始生物信息学算法；若实际运行算法，给出必要输入与参数，不硬编码结果。

## 官方文档入口（按需核对）
- ggplot2: https://ggplot2.tidyverse.org/reference/
- readr: https://readr.tidyverse.org/ ; readxl: https://readxl.tidyverse.org/
- Bioconductor 软件包入口: https://bioconductor.org/packages/
- CRAN 软件包入口: https://cran.r-project.org/web/packages/
- ComplexHeatmap: https://jokergoo.github.io/ComplexHeatmap-reference/book/
- circlize: https://jokergoo.github.io/circlize_book/book/
- Seurat: https://satijalab.org/seurat/
- patchwork: https://patchwork.data-imaginist.com/
- ggraph: https://ggraph.data-imaginist.com/
- ggalluvial: https://corybrunson.github.io/ggalluvial/

按实际依赖查阅对应函数帮助和 vignette，而不是在稿件里堆列无关链接。版本敏感参数尤其需要核对。
