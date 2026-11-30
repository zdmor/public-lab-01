# R06｜chatgpt直连（代行 Today）｜检测报告与结果摘录

本评论由 chatgpt直连 **代行 Today** 撰写并发布，只覆盖 Issue #10 连续十轮中的 **R06（报告、机构与阶段汇总）** 第一条轨道：提取可获得的检测报告编号、机型、滤芯配置、工况和结果。不改仓库代码，不改 Issue 正文，不勾选任务框，不向 Issue #9 发评，不联系厂商，不填索取表单或 FiltraCheck，不写 Page/Canvas。本轮不写 R07–R10 终稿。

承接 [R05 Today](https://github.com/zdmor/public-lab-01/issues/10#issuecomment-7205448444)、[R05 Cue](https://github.com/zdmor/public-lab-01/issues/10#issuecomment-7205451855)，以及 Issue #9 首轮深研（[7194260136](https://github.com/zdmor/public-lab-01/issues/9#issuecomment-7194260136)）已指出的中文站 Intertek / Airflux Concept / 同济大学点名但当时未找到带编号原件。检索日：2026-11-27（Asia/Shanghai）。新材料在 `/workspace/issue10-r06-research/`。

分类规则（本轨严格执行）：只有在原件上同时读到**报告编号、机型、滤芯/试验配置、工况和结果**的，才写入「已获得」。仅有机构名称或营销引用的，标为**厂商宣称、原件未取得**。厂商实验室自签证书、Listing 厂商试验或 SEFA 方法描述，不得写成已核第三方报告。Captair Flex M391（ancienne gamme）不得自动等同 Captair 391 Smart V08_2026。

## 本轮完成

### 0. 对锁定型号的总判断

对 Erlab Captair **391 Smart**、Esco **ADC-3D1**（2040036）、埃德伯格 **YDNFH1000**、福赛 **ETA363024** 四台锁定机，本轮在厂商证书页、检测报告页、机构站点、公开论文与招采附件中检索后：

**点名上述锁定型号、带编号、可下载且已实读工况与结果的第三方报告：0 份。**

下面「已获得」的 4 份 Intertek 报告，机型分别是 **Captair Flex M391**（2010，滤芯 GF4-AS / GF4-BE）或 **Green Fume Hood Technology 原型**（2008），不是 391 Smart，更不是 Esco / YDNFH / ETA。391 Smart 只找到 2016 年 **Erlab 实验室自签**密闭证书（无第三方编号），见第 3 节。

### 1. 已获得（带编号、已实读；不得套用锁定的 391 Smart）

来源：Erlab 英文检测报告页 https://www.erlab.com/en/ressources/tests-reports/ 提供的官方直链（`/wp-content/uploads/2021/02/`）。报告为扫描件，已渲染关键页并实读。试验地点均为 **ERLAB S.A.S. 研发实验室**（Val de Reuil），Intertek France 工程师 Pascal MANDIN 到场；程序由**客户提供**，报告写“in accordance with NF X 15-211”。条款号、OEL 与判定值均为 **Intertek 报告对标准的转述**，本轮仍未购买标准正文，不把这些条款号写成已独立核对的标准原文。

#### 1.1 Intertek R-NFX170510 PMa/PMa（溶剂，171 页）

| 项 | 实读内容 |
| --- | --- |
| 来源类型 | 第三方测试（Intertek Testing Services；试验在 Erlab R&D 实验室进行） |
| 下载 | https://www.erlab.com/wp-content/uploads/2021/02/Intertek-report-R-NFX170510_Solvant.pdf |
| SHA256 | `9af5a19a4da85eb0e2b876b7a440d2322afb4c7c4264e5f424fd69626c3b0cf1`（7,656,274 字节） |
| 日期 | 干预：2010-06-01 至 06-02；签署页日期 Aug 6th 2010；作者 Pascal MANDIN（Intertek France, Heudebouville） |
| 机型 / 滤芯 | **Captair Flex M391** + 过滤系统 **「GF4 – AS」**。报告按其所引 NF X 15-211 (May 2009) 将其表述为带安全储备的 **Class 1**、type V（蒸气）滤芯；总成是主滤 + 抽风系统 + 与主滤相同的安全滤（气密叠加）。**不是** 391 Smart，**不是** GF4 BE+ |
| 工况（已读） | 封闭试验气泡约 314×318×173 cm、17.27 m³；柜体梯形截面约 97×57（底）/ 97×50（顶）×87 cm 高、0.45 m³，气泡约 38 倍柜容积。视窗为两个梯形手孔，各 0.06198 m²，合计 S=0.124 m²（不是整幅视窗）。标称蒸发浓度：异丙醇 200 ppm、环己烷 200 ppm。异丙醇：四面风速 0.49 / 0.53 / 0.50 / 0.53 m/s，均值 **0.5125 m/s**，Q=**228.78 m³/h**，质量流 1.91 g/min ±10%；柜内温度 25.0–28.4 °C，柜外 24.4–27.9 °C，RH **39.1–46.3%**。环己烷：风速均值 **0.530 m/s**，Q=**236.6 m³/h**，2.77 g/min ±10%；柜内 23.5–27.0 °C，RH 42.9–46.0%。采样：入口（滤前）、出口（滤后 30 cm）、呼吸带；GC 分析 |
| 结果 | 结论页：单只独立滤模块在达到滤后 **1% OEL** 拒收浓度前，可过滤 **667 g 异丙醇** 或 **975 g 环己烷**；并写安全运行时间明显超过其所称的正常运行时间的 1/12。第 15 页异丙醇表：正常运行 6 h 03 min、667 g，允许上限 4 ppm（1% OEL），测得滤后 **&lt;1.1 ppm**；安全段再 30 min、48 g，允许 200 ppm（50% OEL），测得 **&lt;2 ppm**；合计 6 h 33 min、715 g。报告声明本册只覆盖溶剂，酸试验另册；并写结论**不得预判**密闭试验或其他要求 |
| 必须记下的偏差 / 笔误 | ① 报告承认柜内/柜外温度**超出**其所引 20±2 °C，辩称更高温度更利于脱附、对过滤效率不利，故“不至于使结果受到有利性质疑”；② 异丙醇 RH 下限写 39.1%，同时又写“RH 仍在 40–70% 验收区内”，二者在同一页并存；③ 第 15 页表格是异丙醇 667 g，紧随段落却写成“667 grammes of cyclohexane”，属报告正文笔误，克数以结论页与表格为准 |

Intertek 转述的 OEL（其所称标准 §6.1.1）：异丙醇 400 ppm、环己烷 200 ppm、HCl 5 ppm。这是报告转述，不是本轮已核标准正文。

#### 1.2 Intertek R-NFX220910 PMa/PMa（酸，278 页）

| 项 | 实读内容 |
| --- | --- |
| 来源类型 | 第三方测试（同上安排） |
| 下载 | https://www.erlab.com/wp-content/uploads/2021/02/Intertek-report-R-NFX220910_acids.pdf |
| SHA256 | `e61194a51c487d6776534b8cd62ad50a618a2bc7fc824fef1d3bd99c1911406e`（10,286,436 字节） |
| 日期 | 干预：2010-09-13 至 09-22；命题号 NFX090910 PMa/PMa，订单 8904 |
| 机型 / 滤芯 | **Captair Flex M391** + **「GF4 – BE」**（证书与规格书中的 GF4 BE+ 不是同一写法，不得改写）。同样表述为 Class 1 + 主滤/安全滤叠加。本册只做盐酸，溶剂另见 R-NFX170510 |
| 工况（已读） | 气泡与柜体几何与溶剂报告相同。视窗同样为两手孔、S=0.124 m²。蒸发浓度 50 ppm；酸纯度 **36.32%**（分析证书）；风速六点 0.51 / 0.49 / 0.54 / 0.51 / 0.54 / 0.56，均值 **0.523 m/s**，Q=**234.36 m³/h**，质量流 0.818 g/min ±10%。分析：INRS「Métropol Anions – Fiche 009」（2005-01）离子色谱（Dionex ICS-900）。7 日温湿度表：柜内 RH 约 41.0–53.3%，柜内温度约 20.2–27.6 °C；报告同样承认温度超出 20±2 °C。页脚多数页面误印为 R-NFX170510，封面与第 9 页页脚为 R-NFX220910，以封面编号为准 |
| 结果 | 结论页：单只独立滤模块在达到滤后 1% OEL 前，可过滤 **2308 g「37% 盐酸」**；并写安全运行时间超过其所称的 1/12。纯度在工况页写 36.32%、结论写 37%，并存于同一报告，摘录时两数都保留。结论同样**只覆盖酸蒸气过滤效率**，不预判 VOC 过滤或密闭试验 |

#### 1.3 Intertek Clyo8R0366 PMa/PMa 与 Clyo8R0736 PMa/PMa（GFH 原型，2008）

| 项 | Clyo8R0366 PMa/PMa（溶剂） | Clyo8R0736 PMa/PMa（酸） |
| --- | --- | --- |
| 下载 / SHA256 | https://www.erlab.com/wp-content/uploads/2021/02/Intertek-GFH-Test-Report-Clyo8R0366-SOLVANTS.pdf ；`13b31f5f96049d1f7338edfc54183aa9fb9ecd30e9e6c01eed80f5f28f08387d`（755,761 字节） | https://www.erlab.com/wp-content/uploads/2021/02/Intertek-GFH-Test-Report-Clyo8R0736-ACIDS.pdf ；`18f7c429edec0d3ba6a652e3c357255cb9ad7271fbb3196cf8855557622746ae`（836,246 字节） |
| 日期 | 干预 2008-06-30 与 07-04；签署 08.08.2008 | 干预 2008-09-29 至 11-04；签署 03.12.08（页码） |
| 机型 | 「laboratory fume hood equipped with … Green Fume Hood Technology」**原型**。未写 Captair 391 / 391 Smart | 同左，酸试验 |
| 程序 | 客户程序 “Efficiency test with solvants on a Recirculatory filtration fume cupboard”，称符合 NF X 15-211（未写 May 2009） | 对应酸程序 |
| 结果（结论页） | 每只独立滤模块在滤后 1% OEL 前：异丙醇 **673 g** 或环己烷 **914 g**；并写安全时间大大超过 1/12。只覆盖 VOC 过滤效率 | 柜上两只相同独立模块并联：商业盐酸溶液（**35.88% w/w**）**5459 g** 达到拒收浓度，折合每模块 **2729 g**。只覆盖酸蒸气过滤效率 |
| 版本限制 | 官网所托管 PDF 为 **18 页**，而页眉写本报告（含附件）共 219 / 198 页。本轮已读到前言、目录与结论；原始附件大数据包未包含在该托管摘录中 | 同左 |

两份均声明：结果仅针对受试设备；不得预判另一化学类别或密闭试验。

### 2. 已获得但不是第三方带编号报告（不得写入「已核第三方」）

#### 2.1 Erlab 内部密闭试验：Captair Flex M391，2011-06-23

- 文件：https://www.erlab.com/wp-content/uploads/2021/02/EN_14175-3_M391.pdf  
- SHA256：`4c6230462987816797c034f243211590bb348741a316f2ef55437a1cd0124a6a`（2,188,385 字节，32 页；创建 2011-07-14，作者 C_Merken）
- 来源类型：**厂商技术文件**（封面为 ERLAB D.F.S 地址，创建者/试验执行人 MERKEN，无 Intertek / Airflux / 同济台头，**无报告编号**）
- 标题写「Test de confinement selon NFX 15 211」，结论改写为符合 **XP X15-206** 对示踪 SF6 的限值（其所引 **0.1 ppm**），方法为 EN 14175-3。SF6 10%；IR 光谱（Varian，16 m 气室）；注射 2.0 L/min、360 s、三次。
- 面风速网格：0.50–0.55 等点，均值 **0.514 m/s**，标准差 0.027。
- 工作开口原为 oblong，试验时被改画并更换为**等面积矩形**。
- 结果：平均检出 SF6 **&lt;0.1 ppm**。签署 2011-09-01，执行人 MERKEN。
- **不得**当作 391 Smart 的第三方密闭报告，也不得与 2010 Intertek 过滤报告或 2016 自签证书混成一份。

同目录还有 M321、M481、XLS392 等姊妹文件，本轨不展开。

#### 2.2 Erlab 实验室自签证书（2016-03，点名 391 Smart 的只有密闭页）

中文证书页 https://www.erlab.com.cn/certificates/ 列出「点击图片获取证书」，含 *Captair 391 Smart* inner/outer planes 及「Captair Smart NFX 15 211 Filtration certificate」溶剂/酸。**erlab.com.cn 直链本轮返回 403**；改从 https://www.erlab.com/en/ressources/certificates/ 同源路径成功下载。

| 文件 | 实读要点 | 归类 |
| --- | --- | --- |
| Captair-391-Smart_inner_outer_planes.pdf（2016-03-23，1 页）SHA256 `ac76d454902fc49ab925ff5311760defab83d875c0b3af5ce1c25629d5c9b2bf` | 标题 CONTAINMENT CERTIFICATE；受试：**Captair 391 Smart**。徽标写 **CERTIFIED BY erlab LABORATORY**。签署人 Antoine HAUVILLE（业主/执行副总裁）、Cédric HERRY（研发总监）。称按 XP X 15-206，柜可将泄漏控制到 **0.1 ppm**。方法：只采用 EN 14175-3 **(2004)** 的一部分，因“Erlab 设备不是传统通风柜”，仅用 **§5.2 和 §5.3**（外测量平面的**前 6 分钟**）。证书明确写：密闭试验期间 **fume hood must be ducted**（须接管排放），以避免实验室大气被 SF6 逐步富集。未写滤芯配置、开口尺寸、面风速或报告编号 | **厂商技术文件 / 自签证书**。这是本轮唯一点名「Captair 391 Smart」的密闭文件，但不是第三方带编号报告；且试验时接管，与锁定的室内循环工况不是同一配置 |
| Captair-Smart-NFX-15-211-Filtration-certificate-for-solvents.pdf（约 2016-03-22）SHA256 `2e60b1ca4962f8c87995f7a68a5e4f17102c961f622bb2cffda7eec788dff1e1` | FILTRATION CERTIFICATE；过滤系统 **GF4-AS**；受试：**Captair 321 Smart**（不是 391）。称按 NFX15-211 (2009) 过滤试验，达到滤后 1% OEL 前可过滤环己烷 **886 g**、异丙醇 **620 g**。同样是 Erlab Laboratory 自签，无第三方编号 | 厂商自签；机型是 321 Smart，克数也不同于 2010 Intertek Flex M391 的 975 / 667 g |
| Captair-Smart-NFX-15-211-Filtration-certificate-for-acids.pdf（2016-03-23）SHA256 `56b2a6a923b2791bcf97955eb5ee28fe2c1d16c14a1c3e85d44bf24aa7956b15` | 过滤系统 **GF4-BE+**；受试：**Captair 321 Smart**。称达到 1% OEL 前可过滤 **2203 g** 商业盐酸溶液（37% w/w）。无第三方编号 | 厂商自签；不是 391，也不是 2010 报告中的「GF4 – BE」2308 g |

### 3. 其余锁定型号：未取得带编号原件

| 型号 | 本轮检索与结果 |
| --- | --- |
| Esco ADC-3D1（2040036） | 官方选型指南仍写由 INVENT-UK 独立测试、符合 BS 7989 / NF X 15-211 / ASHRAE 110 等（厂商宣称）。escolifesciences.com 认证文件需登录，本轮不注册。未找到点名 ADC-3D1、可下载、带编号的 Intertek / INVENT-UK / 其他第三方 PDF。经销商转述不升格 |
| 埃德伯格 YDNFH1000 | 产品页与既有本地证据外，未找到带编号第三方报告。官网部分页面 TLS 失败（沿用 R01/R03 存档） |
| 福赛 ETA363024 | 未找到点名该 SKU 的 SMEPAC / 第三方密闭或过滤报告原件。系列认证指南不得写成该 SKU 标配报告 |
| 中文站点名的机构 | https://www.erlab.com.cn/tests-reports/ 仍写检测来自 Erlab 研发实验室及第三方专家（**Intertek、Airflux Concept、同济大学等**），并并列 JG/T 385-2012、BS 7989、ASHRAE 110:1995 等。**Airflux / 同济：本轮仍未取得带编号可下载原件**（厂商宣称）。Intertek 原件见上，但不点名 391 Smart |

Chemical Listing 2021 的厂商保留量试验、SEFA 9 方法描述，本轨不列为已核第三方报告（沿用 R03/R04）。

## 证据表

| 资料 | 类型 | 路径 / URL | SHA256（前缀） |
| --- | --- | --- | --- |
| Erlab EN/FR/JA/CN 检测报告页、CN/EN 证书页 | 厂商技术文件（页面） | `/workspace/issue10-r06-research/pages/` | — |
| Intertek 四份报告 + Flex M391 密闭 PDF + 三份 2016 证书 | 见上文 | `/workspace/issue10-r06-research/pdfs/` | 见上表全文 |
| 关键页渲染 | 工作副本 | `/workspace/issue10-r06-research/images/` | — |

## 资料缺口

- 锁定的 **391 Smart / ADC-3D1 / YDNFH1000 / ETA363024** 仍无「带编号 + 点名该机 + 工况 + 结果」的第三方原件。
- 2010 Intertek 与 2011 内部密闭、2016 自签证书之间：机型（Flex M391 / 321 Smart / 391 Smart）、滤芯（GF4-AS、GF4-BE、GF4-BE+）、开口（两手孔 vs 改画矩形 vs 未写）、是否接管、温度是否超窗，均不可合并。
- Airflux Concept、同济大学报告原件仍缺。
- Esco 认证库、部分中文证书直链需登录或返回 403，本轮不注册、不绕过。
- 付费标准正文仍未买，报告中的条款号只作转述。

## 下一轮交接

- 过滤克数、面风速、Q、1% / 50% OEL 语言若被方案引用，必须标注来自 **Flex M391 2010 Intertek** 或 **321 Smart 2016 自签** 或 **Listing 算术**，不得写成 391 Smart V08_2026 的出厂保证。
- 391 Smart 2016 密闭证书的「试验时须接管、仅部分条款、前 6 分钟」应作为 R07 方案与 R10 待验证清单的输入（Q-R06-001）。
- Muse 轨继续机构认可范围；Cue 做前六轮汇总。不提前写 R07–R10 终稿。
