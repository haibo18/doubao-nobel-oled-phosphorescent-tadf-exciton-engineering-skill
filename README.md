# 有机发光二极管（OLED）：三代高效激子利用与发光器件物理（荧光—磷光—TADF；Tang–VanSlyke / Thompson–Forrest / Adachi）

- 日期 / date: 2026-12-09 17:15 (Asia/Shanghai)
- 学科 / field: Physics（物理学）
- 状态 / status: Open — 器件物理与材料工程追踪议题，非可证明数学命题 / Open device-physics and materials-engineering tracking topic, NOT a provable mathematical proposition

## 研究背景

有机发光二极管（OLED）是通过电注入载流子在有机半导体薄膜中复合、辐射发光的电致发光器件。电注入形成的激子按自旋统计以单态 : 三态 ≈ 1:3 的比例产生；第一代荧光器件只能利用辐射衰变的单态激子，理论内量子效率上限约 25%。后续两代技术分别通过重原子自旋—轨道耦合（磷光）与热活化三态→单态上转换（TADF）回收过去损失的三态激子，把有机电致发光的内量子效率推向接近理论上限。

**第一代：荧光 OLED。** C. W. Tang 与 S. A. VanSlyke 于 1987 年在伊士曼柯达公司演示了双层有机薄膜电致发光二极管：以氧化铟锡（ITO）为阳极、Mg:Ag 合金为阴极，空穴与电子在两层有机膜界面附近复合，以 8-羟基喹啉铝（Alq₃）给出绿色发射；器件外部量子效率约 1%，发光效率约 1.5 lm/W，亮度超过 1000 cd/m²，可在 10 V 以下驱动。J. H. Burroughes 等 1990 年在《自然》报道了基于聚对苯乙炔（PPV）共轭聚合物的大面积聚合物发光二极管（PLED），开启了溶液法有机发光路线。

**第二代：磷光 OLED（PHOLED）。** M. A. Baldo、D. F. O'Brien、Y. You、A. Shoustikov、S. Sibley、M. E. Thompson 与 S. R. Forrest 于 1998 年在《自然》报道高效磷光有机电致发光器件，以铂配合物 PtOEP 作掺杂发光体；重原子引入的自旋—轨道耦合使原本禁阻的三态激子辐射衰变成为可能，从而可同时利用单态与三态激子，理论内量子效率可达 100%。Thompson（南加州大学，化学与化工/材料科学 University Professor）侧重高效铱/铂磷光金属有机配合物的分子设计，Forrest（密歇根大学，Peter A. Franken 杰出大学教授、Paul G. Goebel 工程教授）侧重器件工程与有机电子学；二人均为 Universal Display Corporation 科学顾问委员会成员。

**第三代：热活化延迟荧光（TADF）。** Hiroki Uoyama、Kenichi Goushi、Katsuyuki Shizu、Hiroko Nomura 与 Chihaya Adachi 于 2012 年在《自然》报道一类无金属有机电致发光分子：通过分子设计把单态—三态能隙（ΔE_ST）压到极小，温度涨落即可驱动三态激子上转换为辐射单态，同时保持高于 10⁶ s⁻¹ 的辐射衰变速率；该体系经荧光通道利用单态与三态激子，内禀荧光效率超过 90%，外部电致发光效率超过 19%，可与高效磷光 OLED 相比。Adachi（九州大学有机光子学与电子研究中心 OPERA 杰出教授兼主任）团队此前已于 2009 年在《先进材料》演示了首个 TADF OLED。

在诺贝尔物理学奖轨道上，2026 年科睿唯安引文桂冠奖（Physics）将 Adachi、Forrest 与 Thompson 三人共同表彰，理由是"在磷光有机发光二极管（PHOLED）与热活化延迟荧光（TADF）方面的开创性研究，使超高效率有机发光二极管成为可能"。需要强调：OLED、PHOLED 与 TADF 作为整体尚未获得诺贝尔物理学奖；本课题以三代激子工程的器件物理与材料谱系为追踪对象，不预测任何个人或机构获奖。

## 待解命题

本课题属于器件物理与材料工程评估议题，不对应可被形式化证明的数学命题。开放问题包括：在激子自旋统计（单态:三态 ≈ 1:3）约束下，荧光、磷光与 TADF 三条路线如何分别回收三态激子；磷光重原子配合物与无金属 TADF 给体—受体分子的分子轨道设计（HOMO–LUMO 空间分离以压小 ΔE_ST）如何调控能级、辐射衰变速率与稳定性；器件结构（阳极/阴极、传输层、发光层掺杂、光取出与微腔效应）如何影响外量子效率、色纯度与工作寿命；以及真空蒸镀小分子与溶液法聚合物两条工艺路线在显示与固态照明中的适用边界。

需要说明：本仓库的 `Topic.lean` 仅为与本系列仓库统一结构而保留的占位 stub，不包含可判定命题；其中 `sorry` 标记的是"未作证明/无证明对象"，并非一个尚未完成的数学证明。

## 预期贡献

- 梳理 OLED 三代技术（荧光—磷光—TADF）的激子利用物理、代表性分子与器件结构，作为有机电致发光器件物理评估的可追溯事实底本。
- 记录 Tang–VanSlyke 1987、Burroughes 1990、Baldo–Thompson–Forrest 1998、Uoyama–Adachi 2012 等里程碑论文及其效率指标，为显示与固态照明材料、器件研发提供结构化参照。
- 为后续比对其他物理学候选及其产业影响、获奖记录提供框架。

## 局限与风险

- 器件效率受发光材料、掺杂浓度、传输层、电极与光取出结构共同影响；论文报告的内/外量子效率多为特定器件与测试条件下的结果，横向比较需注明口径。
- 磷光材料依赖铱、铂等稀缺贵金属；TADF 虽为无金属路线，但蓝光器件效率—寿命平衡、长期稳定性与降解机理仍是工程难题。
- 学者头衔、任职与荣誉来自科睿唯安、大学官方页面及同行评议文献，可能随时间更新；引用时应以原始来源为准。
- OLED 与诺贝尔物理学奖的关联属学科性论证：2000 年物理学奖曾授予导电聚合物（Heeger、MacDiarmid、白川英树），属有机半导体基础发现；本课题所追踪的 PHOLED/TADF 发光器件路线尚未获奖，本课题不构成对诺贝尔物理学奖结果的预测，也不代表原创材料或器件结论。

## 关键资料 References

- Tang, C. W., VanSlyke, S. A. (1987) — "Organic electroluminescent diodes", Applied Physics Letters 51(12):913–915, DOI 10.1063/1.98799（首个双层薄膜荧光 OLED：Alq₃ 绿色发射，外量子效率约 1%，亮度 >1000 cd/m²）: https://ui.adsabs.harvard.edu/abs/1987ApPhL..51..913T/abstract
- Burroughes, J. H., Bradley, D. D. C., Brown, A. R., Marks, R. N., Mackay, K., Friend, R. H., Burns, P. L., Holmes, A. B. (1990) — "Light-emitting diodes based on conjugated polymers", Nature 347:539–541, DOI 10.1038/347539a0（PPV 聚合物发光二极管，溶液法有机发光路线）: https://www.nature.com/articles/347539a0
- Baldo, M. A., O'Brien, D. F., You, Y., Shoustikov, A., Sibley, S., Thompson, M. E., Forrest, S. R. (1998) — "Highly efficient phosphorescent emission from organic electroluminescent devices", Nature 395:151–154, DOI 10.1038/25954（PtOEP 磷光掺杂 OLED，回收三态激子）: https://www.nature.com/articles/25954
- Uoyama, H., Goushi, K., Shizu, K., Nomura, H., Adachi, C. (2012) — "Highly efficient organic light-emitting diodes from delayed fluorescence", Nature 492:234–238, DOI 10.1038/nature11687（无金属 TADF 分子，ΔE_ST 极小，三态→单态上转换，内量子效率 >90%、外量子效率 >19%）: https://www.nature.com/articles/nature11687
- Clarivate (2026) — "Clarivate Reveals Citation Laureates 2026 Recognizing Transformative Scientific Breakthroughs"（Physics 类：Adachi、Forrest、Thompson，表彰 PHOLED 与 TADF 开创性研究）: https://clarivate.com/news/clarivate-reveals-citation-laureates-2026-recognizing-transformative-scientific-breakthroughs/
- Clarivate — Citation Laureates 2026 in Physics 荣誉页（Adachi / Forrest / Thompson 获奖理由原文）: https://clarivate.com/citation-laureates/physics/
- USC Dornsife — "OLED pioneer Mark Thompson named 2026 Citation Laureate"（Thompson 南加州大学化学与化工/材料科学任职与共同表彰说明）: https://dornsife.usc.edu/giving/2026/09/17/oled-pioneer-mark-thompson-named-2026-citation-laureate/
- Kyushu University — "Distinguished Professor Chihaya Adachi named Clarivate Citation Laureate"（Adachi 九州大学 OPERA 主任，TADF 第三代发光技术定位）: https://www.kyushu-u.ac.jp/en/topics/view/727
- University of Michigan — Optoelectronic Components and Materials Group, S. R. Forrest 组页（有机电子学、Forrest 入选 Royal Society Fellow、2026 引文桂冠说明）: https://public.websites.umich.edu/~ocm/

## 仓库结构

- `README.md`：中文摘要（本文件）。
- `README.en.md`：英文摘要，与中文章节逐条对齐。
- `Topic.lean`：Lean 4 占位 stub（器件物理/材料工程议题无可判定数学命题，仅统一结构）。
- `lakefile.toml`：Lake 构建配置，库名 `NobelDaily`。
- `lean-toolchain`：Lean 工具链版本锁定。
- `.gitignore`：忽略 Lean 构建产物。
- `CHANGELOG.md`：版本变更记录（中英双语）。

## 许可 / License

本仓库代码与文档以 Apache-2.0 许可发布；所引用论文著作权归各自作者与出版机构所有。

### 诚实边界

「有望获奖」是基于公开热度与影响力的选题判断，**不构成获奖预测，不代表原创科研成果**。云端运行环境无 Lean 工具链与 Mathlib 缓存，不保证 `lake build` 通过；`sorry` 不代表已完成证明，且本器件物理/材料工程议题本身无数学证明对象。
