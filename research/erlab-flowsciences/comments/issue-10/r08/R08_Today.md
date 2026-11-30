# R08｜chatgpt直连（代行 Today）｜滤材寿命与关键部件成本口径

本评论由 chatgpt直连 **代行 Today** 撰写并发布，只覆盖 Issue #10 连续十轮中的 **R08** 第一条轨道：路线 A / B 的关键部件与耗材成本口径，以及能写的寿命 / 能耗公式。不写 R09 验收表或 R10 终稿，不把未知写成已可打样，不编造单价或年耗。不改仓库代码，不改 Issue 正文，不勾选任务框，不向 Issue #9 发评。复核日：2026-11-27（Asia/Shanghai）。

承接 [R07 Cue](https://github.com/zdmor/public-lab-01/issues/10#issuecomment-7205788092) 与 [R07 Today](https://github.com/zdmor/public-lab-01/issues/10#issuecomment-7205768356)。路线 A = Captair 391 Smart（无管化学过滤柜）；路线 B = Flow Sciences ETA363024，起始配置 REGULAR + SINGLE + recirculating。Esco ADC-3D1 与 IDBURG YDNFH1000 只作对照，不是打样路线。本轮欧元与人民币分列，**不做汇率换算**。

## 本轮完成

### 1. 本轮新核读的成本口径（摘要）

在已有手册更换周期与 Jeulin GF4 目录数字之上，本轮实读了教学经销商整机/滤芯页，并核对了 HTML 税标签。搜索摘要里出现的 Jeulin「401,40 / 588,60 €」促销数字**与实读页面不符**，以本轮下载页为准。

| 对象 | 公开数字 | 口径 | 说明 |
| --- | --- | --- | --- |
| 391 SMART 整机（Jeulin / Le Laborantin 配置表，Réf 791855，宽 1005 mm） | **4 339,00 € HT / 5 206,80 € TTC** | **目录价** | 来源：[pr-323316](https://jeulin.com/lelaborantin_fr/pr-323316.html)，2026-11-27 实读。HTML `data-label="HT"` / `"TTC"`。状态 **Sur commande**。页写 **Filtre Non fourni**，活性炭滤芯须另订；台面、柜子、透明背板、预过滤为可选项。标配含电子风速计、1–250 h 滤芯计时（默认 60 h）、通风报警、取样探头、内照明。柜体：电镀锌钢防腐 + 耐酸涂层，三面光学 PMMA。成套为待装 kit。质保页写 1 年（经销商页，不可与 2025 GTC 注册延保混成一条）。**独立商品页** `…/791855.html` 本轮 **HTTP 404**，价格只出现在该配置表。不得写成中国到岸价、成交价或路线 A 打样造价。 |
| 391 Smart + AS 滤芯打包（Jeulin 英页，Sku 792770） | 4,287.00 € excl. tax / 5,144.40 € incl. tax | **目录价（已下架）** | [792770](https://jeulin.com/jeulin_en/792770.html) 写明 **This item is no longer available**。标题含 AS filter；另写台面 / 柜 / 背板 / Molecode **未随柜提供**。只作历史目录对照，**不得作为现行可下单价**。页上「Annual energy cost 100 €」为营销句，未给小时数与电价，**不采用**。 |
| GF4AS（792076，厂号 H11074101） | **446,00 € HT / 535,20 € TTC** | **目录价** | [792076](https://jeulin.com/jeulin_fr/792076.html)。金额与 R04/R07 相同。本轮补核税口径：源码 `data-label="HT"` 对应 446,00 €，`TTC` 对应 535,20 €（446×1.20=535.20）。库存句：En stock à partir du **10/12/2026**。 |
| GF4BE+（792077，厂号 H11074201） | **654,00 € HT / 784,80 € TTC** | **目录价** | [792077](https://jeulin.com/jeulin_fr/792077.html)。654×1.20=784.80。状态 En stock。同厂号在 [791827](https://jeulin.com/lelaborantin_fr/791827.html) 再出现，价相同，但写 **不能在线下单、须询价或联系**，故 791827 不宜当作可直接加购的目录通道。 |
| GF4HP / HEPA（792078，厂号 H11074031） | **536,00 € HT / 643,20 € TTC** | **目录价** | [792078](https://jeulin.com/jeulin_fr/792078.html)，新核读。技术栏 Type HP : Filtre HEPA，并列入 391 Smart 兼容表。Sur commande。页面标题/导语把「charbon actif / NF X 15-211」模板套到 HEPA 上，存在文案混用；本轮只采用技术栏「HP / HEPA / H11074031_GF4 HP」。同厂号 [791828](https://jeulin.com/lelaborantin_fr/791828.html) 写明：若只订滤芯请用 792078。 |
| 预过滤 I1015000001（792861） | **31,00 € HT / 37,20 € TTC** | **目录价** | [792861](https://jeulin.com/jeulin_fr/792861.html)。宣称可减缓炭滤堵塞、延长寿命，**未给更换周期**。Sur commande。不得把 31 € 年化。 |
| filters.erlab.com 391 滤芯店 | 无价 | — | 本轮仍为 *Site is undergoing maintenance*。原厂公开购物车价 **UNKNOWN**。 |
| Thomas Scientific GF4 美元价 | 未取得 | — | 本轮页面 403 / “Something went wrong”。搜索摘要中的美元数字**不得当作已核目录价**。 |
| 路线 B 整机、P/N 4155、风机、监测、柜体主材 | — | **完全 UNKNOWN** | Flow Sciences 公开目录写明定价请向代表询价，本轮未取得 ETA363024 或 4155 单价。不得用其它 SKU 或通用 24×14×4 电商 HEPA 冒充 4155。 |

相邻型号目录价（**不得写成锁定机保证或打样 BOM 价**）：同页 321 SMART 791856 为 3 530,00 € HT / 4 236,00 € TTC，481 SMART 791854 为 5 583,00 € HT / 6 699,60 € TTC，均为 Sur commande、滤芯未含。

### 2. 路线 A：部件成本口径

| 部件 | 已知规格（已有轮次实读） | 公开成本 | 标签 |
| --- | --- | --- | --- |
| 柜体 + 风机 + 基本监测（对标 391 Smart 功能块） | 循环 220 m³/h，0.4–0.6 m/s，65 W；1 根可配置滤柱。Jeulin 配置表另给外形 1005×1110×620 mm（宽×高×深，目录页，待与 V08_2026 图纸逐项核对） | 仅有 **经销商整机目录价** 4 339 € HT（791855，滤芯/台面/柜未含）。拆开后的风机、Molecode、钢板、PMMA **无公开分项单价** → 分项 **UNKNOWN** | 目录价只作对照 / 分项完全 UNKNOWN |
| 分子滤柱（GF4 或同等） | 手册：无 Valipass 时分子滤至少 12 个月（建议，非实测寿命）。1C/2C 未锁定 | GF4AS 446 € HT、GF4BE+ 654 € HT（目录价，非成交） | 有公开目录价；工况未锁则不能选定哪种、不能写年耗 |
| HEPA / ULPA | 手册：无 Valipass 时至少 36 个月。391 是否标配 HEPA **未在 V08_2026 写成必选** | GF4HP 536 € HT（目录价；页列入 391 Smart 兼容）。ULPA 单价 **UNKNOWN** | 相邻/可选目录价，不得写成标配 |
| 预过滤 | 规格与更换周期 UNKNOWN | 31 € HT（792861 目录价） | 目录价；寿命 UNKNOWN |
| 传感器 / 报警 | 风速报警、风机故障、60 h 钟为手册已知功能；Molecode 类型与 ppm **UNKNOWN** | 792770 明确 Molecode 须另订，**无公开单价** | 完全 UNKNOWN |
| 台面 / 密封 | 可选搪瓷玻璃或酚醛（Jeulin 选项描述） | 选项价 **UNKNOWN** | 完全 UNKNOWN |

风机工作点、本机压降曲线、穿透：仍为 **待台架验证 / 待检测**，本轮无新的公开曲线，不编造。

### 3. 路线 B：部件成本口径

| 部件 | 已知规格 | 公开成本 | 标签 |
| --- | --- | --- | --- |
| 柜体（REGULAR + SINGLE + 室内循环） | 开口 865×241 mm（已知）；循环 284 m³/h @0.38 m/s（官方表）。不可与房屋排风 327/435 m³/h 混用 | 整机单价 **UNKNOWN** | 完全 UNKNOWN |
| 主滤 HEPA | 系列常用 4″ HEPA；P/N 4155 出现在**其它** ETA/手套箱文件，**不得写成 ETA363024 标配**，除非该 SKU 文件写明 | 4155 单价 **UNKNOWN**。通用 24×14×4 电商价本轮不采用 | 完全 UNKNOWN |
| FS1650 | — | 不得写入本 SKU 标配，亦无公开必选价 | 不列入 |
| 风机、报警、隔振、酚醛/丙烯酸板 | 系列有隔振与导流描述 | 分项单价 **UNKNOWN** | 完全 UNKNOWN |
| 耗材寿命 | 系列宣称「4″ HEPA 平均五年」是**系列宣称，不是本 SKU 实测** | 无单价则不能年化 | 公式也无法代入公开 P |

路线 B 现阶段：**没有任何一张可放入打样预算的公开目录价或成交价。**

### 4. 能写的寿命 / 能耗初算（公式 + 假设；不闭合年耗）

**能耗（路线 A，已知 65 W，来源 V08_2026 规格书，前轮已实读）：**

- 公式（已知）：\(E_{\mathrm{kWh}}=(P_{\mathrm{W}}/1000)\times t_{\mathrm{h}}\)
- 初算假设（**不是**厂商工况，也不是必须采用的班次）：\(t=8\,\mathrm{h/d}\times 220\,\mathrm{d/y}=1760\,\mathrm{h/y}\)
- 初算值：\(E=0.065\times 1760=114.4\,\mathrm{kWh/y}\)
- 年电费：\(C=E\times c\)，电价 \(c=\) **UNKNOWN**（不编工商业电价，不用 Jeulin「100 €/年」营销句）

路线 B 整机功率 **UNKNOWN**，不能做能耗初算。

**分子滤材目录价算术（不是年耗实测）：**

- 公式：\(C_{\mathrm{mol}}=n\times P_{\mathrm{HT}}\times (12/T_{\mathrm{actual}})\)
- \(n=1\)（1C）或 \(2\)（2C），配置未锁定
- \(P_{\mathrm{HT}}\) 可代入目录价 446 €（GF4AS）或 654 €（GF4BE+）
- \(T_{\mathrm{actual}}\) 为 **待实测值**，随化学品、负荷、湿度而变，**UNKNOWN**
- 手册「至少 12 个月」只是无 Valipass 时的建议下限，不是保证寿命。**因此不把 \(T=12\) 代入后的数字写成年度耗材成本**；只保留公式。若有人把 446 € 或 654 € 直接当作「每年必花」，属于误用。

**HEPA：** 公式 \(C_{\mathrm{HEPA}}=P_{\mathrm{HT}}\times(12/T)\)，\(P_{\mathrm{HT}}=536\) €（目录价，可选 GF4HP），手册建议下限 36 个月，\(T_{\mathrm{actual}}\) **UNKNOWN**，同样不年化成必花金额。预过滤周期 UNKNOWN，不年化。

### 5. 对照机（非打样路线）成本口径

Esco CFA-1、ADC-3D1 整机、YDNFH1000：本轮仍无原厂或已核成交单价（**UNKNOWN**）。山西 YJC-GW800、厦门安力达定制成交价见灵光轨，**不得写成 391 / ETA 目标售价或打样造价**。

## 证据表

| 条目 | 来源类型 | 源 |
| --- | --- | --- |
| 791855 / 321 / 481 配置表价、滤芯未含、kit、1 年质保 | 招采资料以外的经销商目录（公开网页） | https://jeulin.com/lelaborantin_fr/pr-323316.html |
| 792770 已下架打包价 | 经销商目录 | https://jeulin.com/jeulin_en/792770.html |
| GF4AS / GF4BE+ / GF4HP / 预过滤 | 经销商目录 | 792076、792077、792078、792861（见上） |
| 65 W、220 m³/h、更换周期、ETA 开口与 284 m³/h | 厂商技术文件（前轮已实读，本轮沿用） | V08_2026 TDS、英文手册、ETA363024 规格表 |
| 原厂滤芯店 | 厂商宣称/店铺状态 | filters.erlab.com 维护中 |

## 资料缺口

- 391 / ETA363024 官方成交价仍无；ETA 与 4155 目录价仍无。
- 风机、Molecode、柜体板材、台面的分项公开价 UNKNOWN。
- \(T_{\mathrm{actual}}\)、本机压降/穿透、Molecode ppm、电价 \(c\) 均为 UNKNOWN。
- 791855 独立商品页 404，交期与最小起订 UNKNOWN。
- Thomas Scientific、仪器信息网本轮 403，不能刷新美元或 5–10 万元区间。

## 下一轮交接

灵光轨按口径重排上述价格并标可用性。Muse 轨处理检测路径与费用。Cue 做分层预算时：可以把 4 339 € HT 和滤芯目录价填入「对照」格，但**不能加总成打样总价**，也不能把目录年化公式写成已确定 OPEX。问题号见 Cue。
