# 第二阶段 P1–P7：公开资料事实底稿（2026-12-01）

本文件对应 [Issue #16](https://github.com/zdmor/public-lab-01/issues/16) 的 P1–P7，按分派表逐阶段产出。依据为仓库内 `FEASIBILITY.md`、`INDEX.md`、`comments/` 下已发布的 Issue #9 / #10 / #13 评论，以及本次新打开的公开页面。**本阶段只准备事实基础：不做「做不做」的决策，不碰价格与预算，不下专利侵权 / 自由实施（FTO）/ 有效性结论。**

## 0. 使用说明

- 日期口径：Asia/Shanghai。本文件编制日 2026-12-01；沿用事实的原始访问日期一律照录，不改成编制日。
- 编号：`P<阶段>-<代理缩写>-<两位序号>`。按 #16 分派表，P1、P5 用 L（灵光），P2、P6 用 G（gork），P3、P4、P7 用 M（Muse）。本文件由单一执行会话按分派表逐阶段写成，编号沿用各阶段主责缩写，便于维护者按原协议检索。
- 两条路线不混：路线 A = 依拉勃无管化学过滤柜（对标 Captair 391 Smart）；路线 B = 福赛顶置称量/密闭罩（对标 ETA363024，REGULAR + SINGLE + 室内循环）。路线 A 与路线 B 的指标、标准、滤芯不互相套用；「国产」「滤芯」「通用」另标。
- 只认打开过的原件。搜索摘要、经销商说法、AI 摘要只作线索，不升格为已核事实。查不到写 UNKNOWN，并在各阶段「查过但没找到」列出入口、检索词与日期。
- 版权：不复制厂商 PDF、标准正文或第三方图片；原文短引英文不超过 15 词、中文不超过 15 字。
- 与 #17 的关系：滤芯物理层次、材料分项、制造工序、检验方法依赖 #17（A1–A5）的实物或厂商原件。本文件中凡需拆解或需厂商材料表才能确认的字段，标「待 #17」，不用推断填补。

### 阶段状态总览

| 阶段 | 主题 | 主责缩写 | 状态 | 主要缺口 |
| --- | --- | --- | --- | --- |
| P1 | 产品架构 | L | partial | 依拉勃 S321 / 632 英文规格与铰链变体；福赛 ETA 除 363024 外逐型号规格 |
| P2 | 滤芯结构与材料 | G | partial | 滤芯内部层次、床深、炭装填量、浸渍剂与含量、密封材料牌号；**待 #17** |
| P3 | 测试标准 | M | partial | 标准正文限值与分级细节未购；EN 17242 公开分级未见 |
| P4 | 压降与第三方检测报告 | M | partial | 三台锁定/对照机本机压降曲线与滤芯初阻；锁定机带编号报告为 0 |
| P5 | 滤芯来源与替代 | L | partial | 依拉勃 OEM 与炭厂未公开；芯片是否强制 UNKNOWN；底板孔距 |
| P6 | 专利 | G | partial | 原站现行法律状态（USPTO/EPO/CNIPA）未核；产品族权利要求要素未提取 |
| P7 | 国产对照 | M | partial | 裕佳昌 YJC-GW800、厦门安力达官方规格与报告号；其余国产品牌公开规格不足 |

---

## P1 产品架构（P1-L）

**status: partial。** 已能画出依拉勃与福赛两条产品线的架构树、型号表和部件清单；依拉勃 Smart 通风柜的数字较完整，福赛 ETA 仅有 ETA363024 与系列配置矩阵较完整，其余逐型号规格未深读。

### P1.1 本阶段结论

1. 依拉勃是「同一过滤平台 + 多品类外壳」的结构：无管化学过滤通风柜（Captair Smart）、储药柜（632B / 834 / 1634）、独立过滤模块（Chemtrap）、天花净化（Halo）、PCR 工作站（Bio）、洁净空气围罩（Flow）、集成技术包（GreenFumeHood）。各品类共用「过滤后循环」原理，但风量、功耗、滤柱数不同，不能互相套用。
2. 福赛是「顶置围罩 + 多产品线」的结构：ETA / Top Mount 是称量/密闭罩主线，另有 VBSE、SAF T FLOW 排风通风柜、Nitrogenema、Hybrid Isolator、Glovebox / LFBC、Analytical Process Isolator、Drysolator、LEV III。ETA 用「REGULAR / MESH / NONE 风机 × SINGLE / DUAL / NONE 滤芯 × HOUSE / RECIRCULATING 排风」组合出型号。
3. 两家的部件构成可在公开规格书上列出（滤芯、风机、报警/传感器、前窗、台面、柜体材料、照明）；但风机 OEM、滤芯内部结构、部分材料牌号仍为 UNKNOWN。

### P1.2 依拉勃产品架构树（文本）

```text
依拉勃 Erlab
├─ 无管化学过滤通风柜 Captair Smart
│  ├─ 321 / 391 / 481（1 柱平台，220 m³/h，65 W）
│  ├─ 392（2 柱，440 m³/h，105 W）
│  ├─ 483 / 633（3 柱，660 m³/h，160 W）
│  ├─ 714（4 柱，880 m³/h，220 W）
│  ├─ 632（440 m³/h，125 W；柱数在官方文件内冲突，未锁）
│  └─ S321（中国站在售；英文规格未打开）
├─ 储药柜（无管过滤，不是通风柜）
│  ├─ 632B Smart & Midcap（11 m³/h，20 W）
│  └─ 834 / 1634（220 m³/h，45 W）
├─ 独立过滤模块 Chemtrap
│  ├─ H402（60 m³/h，20 W）
│  └─ V201（35 m³/h，15 W）
├─ 实验室天花净化 Halo
│  ├─ Halo C（220 m³/h，50 W）
│  └─ Halo P（300 m³/h，50 W）
├─ PCR / 洁净操作 Bio
│  ├─ Bio 321
│  └─ Bio 391（抽出风量 245 m³/h；功耗按配置 40–55 W 分列）
├─ 洁净空气围罩 Flow 483（抽出风量 530 m³/h；90 / 95 W 分列）
├─ 称量站（另一产品线，不与 391 净气柜混用）
│  ├─ 321W
│  └─ 391W
└─ 集成技术包 GreenFumeHood 3（把过滤柱集成到常规通风柜，面向集成伙伴）
```

### P1.3 依拉勃型号表

口径：数字均来自官方规格书或官方产品页，属厂商技术文件，不是第三方型式保证。空格为 UNKNOWN。

| 型号 | 用途 | 循环风量 | 面风速 | 功率 | 滤柱数 | 外形 / 开口 | 官方规格书 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 321 | 无管化学过滤通风柜 | 220 m³/h | 0.4–0.6 m/s | 65 W | 1 柱（可配置） | 外形 UNKNOWN（同系列 391 为宽 1013 mm） | `technical_datasheet_newsmart_321_EN.pdf`（2025/06 路径） |
| **391**（对标） | 无管化学过滤通风柜 | 220 m³/h | 0.4–0.6 m/s | 65 W | 1 柱 | 宽 1013 mm；深 607 / 621 mm；高 1110–1445 mm；Oblong 门；顶隙 150 mm | https://www.erlab.com/wp-content/uploads/2025/06/technical_datasheet_newsmart_391_EN.pdf |
| 392 | 无管化学过滤通风柜 | 440 m³/h | 0.4–0.6 m/s | 105 W | 2 柱 | UNKNOWN | `technical_datasheet_newsmart_392_EN.pdf`（V10_2026） |
| 481 | 无管化学过滤通风柜 | 220 m³/h | 0.4–0.6 m/s | 65 W | 1 柱 | 英文规格宽 1288 mm | `technical_datasheet_newsmart_481_EN.pdf` |
| 483 | 无管化学过滤通风柜 | 660 m³/h | 0.4–0.6 m/s | 160 W | 3 柱 | UNKNOWN | `technical_datasheet_newsmart_483_EN.pdf`（V10_2026） |
| 633 | 无管化学过滤通风柜 | 660 m³/h | 0.4–0.6 m/s | 160 W | 3 柱 | 宽 1620 mm | `technical_datasheet_newsmart_633_EN.pdf`（V11_2026） |
| 714 | 无管化学过滤通风柜 | 880 m³/h | 0.4–0.6 m/s | 220 W | 4 柱 | UNKNOWN | `technical_datasheet_newsmart_714_EN.pdf`（V10_2026） |
| 632 | 无管化学过滤通风柜 | 440 m³/h（亚洲版） | 0.4–0.6 m/s | 125 W（亚洲版）/ 130 W（中国页） | 未锁：同页「1 column」与「2 filtration columns」并存 | A 1606 mm、D 1556 mm（亚洲版图面）；高度随柱组合 1107 / 1204 / 1289 mm | https://www.erlab.com/wp-content/uploads/2024/10/Captair-Smart-632-V.05_2022_03-Erlab-Asia.pdf |
| S321 | 无管化学过滤通风柜（中国站） | UNKNOWN | UNKNOWN | 65 W | UNKNOWN | 800 × 556 × 968 / 1154 mm 或 804 × 556 × 969 / 1151 mm（两页分行） | 中国站产品页；英文规格未打开 |
| 632B | 过滤储药柜 | 11 m³/h | — | 20 W | — | UNKNOWN | https://www.erlab.com/wp-content/uploads/2025/06/technical_datasheet_newsmart_632B_EN.pdf |
| 834 / 1634 | 过滤储药柜 | 220 m³/h | — | 45 W | — | UNKNOWN | 2025/06 路径规格书 |
| Chemtrap H402 | 独立过滤模块（防火/药品柜） | 60 m³/h | — | 20 W | — | 模块，无开口 | https://www.erlab.com/wp-content/uploads/2025/06/technical_datasheet_newsmart_Chemtrap_H_EN.pdf |
| Chemtrap V201 | 独立过滤模块 | 35 m³/h | — | 15 W | — | 模块，无开口 | 同上系列 |
| Bio 321 / Bio 391 | 移动式无管过滤 PCR 工作站 | 245 m³/h | — | 40–55 W（按配置分列） | UNKNOWN | UNKNOWN | 2025/06 路径规格书 |
| Flow 483 | 移动式无管过滤洁净空气围罩 | 530 m³/h | — | 90 / 95 W（按配置分列） | UNKNOWN | UNKNOWN | 2025/06 路径规格书 |
| Halo C / P | 实验室天花净化 | 220 / 300 m³/h | — | 50 W | — | 天花安装 | https://info.erlab.com/hubfs/Jesse%20Files/2021_Technical_datasheet_Halo.pdf |
| GreenFumeHood 3 | 集成技术包 | — | — | — | — | 集成到常规通风柜 | 2021 美国目录 |

说明：上表不合并中国站与英文站的尺寸冲突；`technical_datasheet_newsmart_632_EN.pdf`（2025/06）仍为 HTTP 404。

### P1.4 福赛产品架构树（文本）

```text
福赛 Flow Sciences
├─ ETA / Top Mount 顶置称量·密闭罩（主线）
│  ├─ 配置维度：风机 REGULAR / MESH / NONE
│  ├─ 配置维度：滤芯 SINGLE / DUAL / NONE
│  ├─ 配置维度：排风 HOUSE / RECIRCULATING
│  └─ 型号：ETA242424、ETA243024、ETA362424、ETA363024、ETA482424、
│             ETA483024、ETA602427、ETA603027、ETA722427、ETA723027、ETA963027 等
├─ Vented Balance Enclosure（VBSE）
├─ Chemical Fume Hoods / SAF T FLOW（排风通风柜，另一条线）
├─ Nitrogenema
├─ Hybrid Isolator
├─ Glovebox / LFBC
├─ Analytical Process Isolator
├─ Drysolator
├─ LEV III
└─ 中国站另列：EC / EG / EH 手套箱、ETA-BIBO、ETA-AAC
```

### P1.5 福赛 ETA 型号表（仅已核部分）

口径：ETA 是「顶置围罩」，可单层/双层 HEPA 或无滤芯，可接房屋排风或室内循环；标准宽度 2–8 英尺，可定制。

| 型号 | 配置 | 开口 | 循环风量 | 面风速 | 外形 | 滤芯 | 官方文件 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ETA242424 | REGULAR + SINGLE | UNKNOWN | HOUSE 100 FPM 220 CFM / 0.5 m/s 371 m³/h | — | 23.75 × 24.00 × 42.56 in | SINGLE | https://flowsciences.com/eta-series-specifications/ |
| **ETA363024**（对标） | REGULAR + SINGLE + 室内循环 | 34.04″ × 9.50″（865 × 241 mm） | 284 m³/h @ 0.38 m/s（75 FPM）；379 m³/h @ 0.5 m/s | 工厂建议 75 LFPM ±5；操作范围 60–100 LFPM | 35.75″ × 30.00″ × 42.56″（908 × 762 × 1081 mm） | 单只 4″ HEPA；AAD 更换件号 4135 | https://flowsciences.com/eta-series-specifications/ ；https://flowsciences.com/wp-content/uploads/2021/04/Final-Specification-for-ETA363024AAD.pdf |
| ETA363024AAD | 同上配置型 SKU | 同上 | 同上 | 同上 | 同上 | HEPA 99.995% at mpps；P/N 4135 | 同上 AAD 规格书 |
| ETA603027AAD | 另一子型号（参照） | UNKNOWN | 100 LFPM：房屋排风 579 CFM；室内循环 504 CFM | 75 LFPM ±5 | 59.75 × 30.00 × 46.93 in | HEPA 4″，P/N 4155 × 2 | https://flowsciences.com/wp-content/uploads/2021/04/Final-Specification-for-ETA603027AAD.pdf |
| ETA 其他型号 | REGULAR/MESH/NONE × SINGLE/DUAL/NONE × HOUSE/RECIRCULATING | UNKNOWN | 系列表逐行有值，本次未逐行抄录 | UNKNOWN | 系列表逐行有值 | UNKNOWN | https://flowsciences.com/eta-series-specifications/ |

### P1.6 部件清单表

| 产品 | 滤芯 | 风机 | 报警 / 传感器 | 前窗 / 视窗 | 台面 | 柜体材料 | 照明 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 依拉勃 391 | GF4 分子滤（AS / BE+ / F / K）+ HEPA H14（ULPA U16 表述并存） | 风机盒 Z3FM004（321/391/481 共用）；OEM UNKNOWN；1C 设定 2200 RPM | 面风速报警（<0.4 m/s）；可选 Molecode A / F / S | 耐化学亚克力；Oblong 门；可选透明背板 | 钢化玻璃 / Trespa TopLabPLUS / 304L 不锈钢 | 电镀锌钢 + 抗酸聚合物涂层 | LED >650 lux |
| 依拉勃 632 | 分子滤 + 颗粒滤（柱数未锁） | UNKNOWN | UNKNOWN | Ergonomic oblong holes | UNKNOWN | UNKNOWN | UNKNOWN |
| 依拉勃 632B / 834 / 1634 | 分子滤 | UNKNOWN | UNKNOWN | — | — | UNKNOWN | UNKNOWN |
| 依拉勃 Chemtrap | 分子滤 + HEPA H14 | UNKNOWN | UNKNOWN | — | — | UNKNOWN | — |
| 依拉勃 Halo | 分子滤 + HEPA | UNKNOWN | UNKNOWN | — | — | 天花机组 | — |
| 依拉勃 Bio / Flow | 分子滤 + HEPA | UNKNOWN | UNKNOWN | 围罩视窗 | UNKNOWN | UNKNOWN | UNKNOWN |
| 福赛 ETA363024AAD | 单只 4″ HEPA，P/N 4135；可选椰壳炭罐 AFC183008A–D | 顶置风机箱 4710A-18X30；镀锌钢叶轮 9.8″；玻璃钢罩；OEM UNKNOWN | FS1650 面风速报警；出厂未校准 | 透明亚克力；前开口 | 酚醛树脂（ETA603027AAD 写 1″） | UNKNOWN（ETA603027AAD 写亚克力壁板） | 可选白光 / 琥珀 LED |
| 福赛 ETA603027AAD | HEPA 4155 × 2；可选炭罐 AFC241408A–D（8 个 ABS 罐） | 镀锌钢叶轮 9.8″；2 台合计 540 W；OEM UNKNOWN | FS1650 | 0.375″ 亚克力 | 1″ 酚醛，内凹至 0.5″ | 亚克力 + 粉末涂料碳钢框 | 可选 LED |

### P1.7 已核事实（P1-L）

| 编号 | 对象 | 项目 | 事实 | 来源类型 | URL | 位置 | 访问日期 | 原文短引 | 置信度 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| P1-L-01 | A | 依拉勃品类 | 依拉勃公开品类包括 Captair Smart 通风柜、632B/834/1634 储药柜、Chemtrap 独立过滤模块、Halo 天花净化、Bio PCR、Flow 洁净围罩、GreenFumeHood 集成包。 | 厂商技术文件 | 见下表各规格书 | FEASIBILITY §2.2 | 2026-11-29 | — | 高 |
| P1-L-02 | A | 391 规格 | 391：220 m³/h；0.4–0.6 m/s；65 W；1 柱；宽 1013 mm；深 607/621 mm；高 1110–1445 mm；Oblong 门；顶隙 150 mm。 | 厂商技术文件 | https://www.erlab.com/wp-content/uploads/2025/06/technical_datasheet_newsmart_391_EN.pdf | 第 1–2 页规格表与图纸 | 2026-11-29 | 「1 column that can be configured」 | 高 |
| P1-L-03 | A | 同系列风量/柱数 | 321/391/481 为 220 m³/h、65 W、1 柱；392 为 440 m³/h、105 W、2 柱；483/633 为 660 m³/h、160 W、3 柱；714 为 880 m³/h、220 W、4 柱。 | 厂商技术文件 | 各 `technical_datasheet_newsmart_<model>_EN.pdf`（2025/06） | 各文件规格表 | 2026-11-29 | — | 高 |
| P1-L-04 | A | 632 冲突 | 632 亚洲版：440 m³/h、125 W；同页「1 column」与「Width of (2) filtration columns」并存；中国页功耗 130 W。 | 厂商技术文件 / 厂商宣称 | https://www.erlab.com/wp-content/uploads/2024/10/Captair-Smart-632-V.05_2022_03-Erlab-Asia.pdf ；https://www.erlab.com.cn/ductless-fume-hood/ | 亚洲版第 2 页；中国产品卡 | 2026-11-29 | 「Width of (2) filtration columns」 | 高（冲突已核） |
| P1-L-05 | A | 储药柜/模块/天花 | 632B 11 m³/h、20 W；834/1634 220 m³/h、45 W；Chemtrap H402 60 m³/h、20 W、V201 35 m³/h、15 W；Halo C 220 / P 300 m³/h、50 W。 | 厂商技术文件 | 各 `technical_datasheet_newsmart_*` 与 Halo 2021 规格书 | 各文件规格表 | 2026-11-29 | — | 高 |
| P1-L-06 | B | 福赛品类 | 官方标准产品页列 ETA / Top Mount、VBSE、SAF T FLOW、Nitrogenema、Hybrid Isolator、Glovebox / LFBC、Analytical Process Isolator、Drysolator、LEV III。 | 厂商技术文件 | https://flowsciences.com/standard-products/ | 产品导航 | 2026-11-29 | — | 高 |
| P1-L-07 | B | ETA 配置矩阵 | ETA 由风机 REGULAR/MESH/NONE、滤芯 SINGLE/DUAL/NONE、排风 HOUSE/RECIRCULATING 组合；型号从 ETA242424 到 ETA963027。 | 厂商技术文件 | https://flowsciences.com/eta-series-specifications/ | 系列配置表 | 2026-11-29 | — | 高 |
| P1-L-08 | B | 363024 规格 | 开口 865 × 241 mm；循环 284 m³/h @ 0.38 m/s、379 m³/h @ 0.5 m/s；外形 908 × 762 × 1081 mm；单只 4″ HEPA。 | 厂商技术文件 | https://flowsciences.com/eta-series-specifications/ ；https://flowsciences.com/wp-content/uploads/2021/04/Final-Specification-for-ETA363024AAD.pdf | 系列表 ETA363024 行；AAD 第 1–4 页 | 2026-11-29 | 「865 x 241」 | 高 |
| P1-L-09 | A/B | 部件缺失 | 两家的风机 OEM、391 的滤芯内部层次与炭装填量、ETA 主滤除 4″ 外的外形，公开文件中均未给出。 | 缺失已核 | 见 P1.7 检索日志 | — | 2026-11-29 | — | 高（缺失已核） |

### P1.8 查过但没找到

| 项目 | 入口 | 检索词 | 日期 | 结果 |
| --- | --- | --- | --- | --- |
| 依拉勃 S321 英文规格 | erlab.com 2025/06 与 2024/10 路径 | technical_datasheet_newsmart_S321_EN.pdf | 2026-11-29 | HTTP 404；中国下载条目指向填表，未提交 |
| 依拉勃 632 V08_2026 英文规格 | erlab.com 2025/06 路径 | technical_datasheet_newsmart_632_EN.pdf | 2026-11-29 | HTTP 404；仅有 V.05_2022_03 Erlab Asia |
| 依拉勃铰链 / 翻转门变体独立规格 | 中国下载目录、safe.erlab.com.cn | 铰链、翻转前门 | 2026-11-29 | 只有目录名与功能说明，无尺寸表 |
| 福赛 ETA 除 363024 外逐型号规格 | flowsciences.com 系列表与手册 | ETA242424、ETA483024 等 | 2026-11-29 | 系列表有外形与部分风量；单型号专属规格书未逐一打开 |
| 福赛 VBSE / Nitrogenema / Drysolator 等规格 | flowsciences.com | 各产品线名 | 2026-11-29 | 只见产品线名称，未逐本深读 |

### P1.9 受限入口

| 入口 | 限制 | 可能内容 |
| --- | --- | --- |
| https://www.erlab.com.cn/downloads/feedback4.php?id=… | 必填下载留言表单，未提交 | 中文样本、铰链技术参数 |
| https://usa.erlab.com/product-manuals/ | Cloudflare 人机验证，未绕过 | 更多手册 |
| https://flowsciences.com/download-library/ | Elementor 索取弹窗，未提交 | 手册与认证文件索引 |
| https://www.erlab.com.cn/downloads/ | 无直接 PDF 链接 | 样本目录 |

### P1.10 与其他来源冲突

| 冲突 | 处理 |
| --- | --- |
| 391 英文 V08 宽 1013 mm vs 中国页 1005×620 / 1009×615 mm | 分行记录，不合并成单一「中国现行尺寸」 |
| 632 亚洲版「1 column」vs「2 filtration columns」 | 并列，不锁柱数，不用 440 m³/h 反推 |
| 632 亚洲版 125 W vs 中国页 130 W | 分行记录 |
| 633 中国页 1620/160 W vs 部分页 1295/130 W | 分行记录，不择优 |
| ETA 内长 31.79″（AAD）vs 系列表 34.04″ | 并列，不取其一 |

### P1.11 下一步建议

- 优先补齐依拉勃 S321 与 632 的 V08_2026 英文规格、铰链变体独立规格（若厂商公开）。
- 福赛侧按「与 363024 同尺寸档」逐型号核对 ETA362424 / ETA363024 / ETA483024 的专属规格，不套用 AAD 数据。
- 待 #17 A1/A2 提供实物图与结构图后，再补部件清单中的滤芯层次与密封位置。

### P1.12 检索日志

| 入口 | 检索词 / 打开页 | 结果 |
| --- | --- | --- |
| 仓库 `FEASIBILITY.md` §2.2、§3.2、§3.3 | 通读 | 取得已核型号与部件描述 |
| `comments/issue-13/R27` | 通读 | 中国在售型号、632 冲突、铰链变体 |
| `comments/issue-13/R12`、`R13` | 通读 | ETA363024AAD 与称量罩竞品 |
| `comments/issue-9/06_ISSUE9_COMMENT_FINAL.md` §2、§8 | 通读 | 依拉勃与福赛产品线、材料 |
| erlab.com、flowsciences.com 官方规格书 | 复核链接 | 见 P1.7 |

---

## P2 滤芯结构与材料（P2-G）

**status: partial（大量字段待 #17）。** 已能给出「公开文件可证实的结构要素表」和「进风到出风的概念层次」，但滤芯内部层次、床深、炭装填量、浸渍剂与含量、密封材料牌号等多依赖拆解或厂商材料表，按任务要求标「待 #17」。

### P2.1 本阶段结论

1. 依拉勃 GF4 分子滤芯公开规格只写到「聚丙烯结构 + 颗粒活性炭」；AS / BE+ / F / K 只按用途分列，无炭牌号、无浸渍剂名称、无含量、无床深。GF4 HP 是独立颗粒滤芯：金属壳体 + 无纺纤维网，99.995% MPPS（EN1822-1:1998），不是活性炭滤芯。
2. Neutrodine 的公开表述是「非炭共混配方、不含重金属浸渍剂」，但无 SDS、无牌号、无含量。
3. 福赛 ETA 主滤是单只 4″ HEPA，ETA363024AAD 更换件号 4135；除「4″」外的外形、滤框、密封、初阻未公开。ETA603027AAD 的 4155（需 2 只）不得移用到 363024。
4. 康斐尔 CamCarb CG 是 ABS 同心圆筒、双密封模塑 TPE、三只卡口、标称床深 25 mm、环形装填；这些是可公开核对的结构要素，但与 GF4 不是同一形态。
5. 公开专利 US7563301B2 描述「中空框架 + 两面筛网 + 两段部分深度开孔稳定层 + 紧密装填颗粒」，可作为理解 GF4 类结构的公开线索，但**不是**对实物拆解的确认。

### P2.2 结构要素表

| 对象 | 外形 / 尺寸 | 质量 | 壳体材料 | 密封（数量 / 位置 / 材料） | 炭类型 / 浸渍 | 装填量 / 床深 | HEPA / ULPA | 芯片位置 / 接口 | 进风面 / 出风面 | 来源等级 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 依拉勃 GF4 AS（H11074101） | 756 × 404 × 104 mm | 约 10.5 kg | 聚丙烯结构 | 突出密封 2 处；材料 UNKNOWN（待 #17） | 颗粒活性炭；用于有机蒸气为主；牌号/浸渍 UNKNOWN | UNKNOWN（待 #17） | 无（分子滤芯） | 芯片位置 UNKNOWN；接口 UNKNOWN（待 #17） | UNKNOWN（待 #17） | 官方规格书（概括） |
| 依拉勃 GF4 BE+（H11074201） | 同上 | 约 10.5 kg | 聚丙烯结构 | 同上 | 颗粒活性炭；酸为主；浸渍 UNKNOWN | UNKNOWN（待 #17） | 无 | 同上 | 同上 | 官方规格书（概括） |
| 依拉勃 GF4 F（H11074401） | 同上 | 约 10.5 kg | 聚丙烯结构 | 同上 | 颗粒活性炭；甲醛为主；浸渍 UNKNOWN | UNKNOWN（待 #17） | 无 | 同上 | 同上 | 官方规格书（概括） |
| 依拉勃 GF4 K（H11074301） | 同上 | 约 10.5 kg | 聚丙烯结构 | 同上 | 颗粒活性炭；氨为主；浸渍 UNKNOWN | UNKNOWN（待 #17） | 无 | 同上 | 同上 | 官方规格书（概括） |
| 依拉勃 GF4 HP（H11074031） | 745.5 × 394.5 × 89.5 mm | 约 6 kg | 金属结构 | UNKNOWN（待 #17） | 无（颗粒滤芯） | 无纺纤维网；厚度 UNKNOWN | HEPA H14，99.995% MPPS，EN1822-1:1998 | UNKNOWN | UNKNOWN | 官方规格书 |
| 依拉勃 Neutrodine Unisorb | UNKNOWN | UNKNOWN | UNKNOWN | UNKNOWN | 「非炭共混、不含重金属浸渍剂」；牌号/含量 UNKNOWN | UNKNOWN | 视配置 | UNKNOWN | UNKNOWN | 厂商目录宣称 |
| 福赛 ETA363024AAD 主滤 4135 | 4″ HEPA；其余外形 UNKNOWN | UNKNOWN | 滤框材料 UNKNOWN | UNKNOWN（待 #17） | 无（HEPA） | — | HEPA 99.995% at mpps | 无芯片公开说明 | UNKNOWN（待 #17） | 官方规格书 |
| 福赛 ETA603027AAD 主滤 4155 | 4″ HEPA × 2 | UNKNOWN | UNKNOWN | UNKNOWN | 无 | — | HEPA 99.995% at mpps | 无 | UNKNOWN | 官方规格书（仅该子型号） |
| 福赛 ETA 可选炭罐 AFC241408A–D | 粉末涂料碳钢框 + 8 个 ABS 罐 | UNKNOWN | 碳钢框 / ABS 罐 | UNKNOWN | 椰壳活性炭或浸渍椰壳炭（酸、胺、醛） | UNKNOWN | — | — | — | 官方规格书（仅 603027AAD） |
| 康斐尔 CamCarb CG 1300 | ⌀148 × 240 mm | 1.5–2.4 kg（随介质） | ABS | 双密封模塑 TPE；进口盖；三只卡口 | 可装松装分子介质；介质牌号随型号 | 标称床深 25 mm（1″）；环形装填 | 无 | 无 | 进口网布 / 出口网布 | 官方产品单 |
| 康斐尔 CamCarb CG 2600 / 3500 | ⌀148 × 452 / 595 mm | 2.8–5.7 kg（随介质） | ABS | 同上 | 同上 | 25 mm（1″） | 无 | 无 | 同上 | 官方产品单 |
| 康斐尔底板 G8 / G12 / G16 | 305×610×70 / 508 或 457×610×70 / 610×610×70 mm | 3 / 5.7 / 6 kg | 不锈钢或镀锌钢 | 卡口；框厚 1.5 / 2.0 mm | — | — | — | — | — | 官方规格书（G12 宽度冲突） |
| AAF SAAF Canister 18″ / 24″ | 17.7×5.8 / 23.6×5.8 in | 6.5 / 8.5 lb | ABS | 卡口 + 密封垫 | SAAFCarb / SAAFOxidant 等 | 床深 1″；体积 0.16 / 0.21 ft³ | 无 | 无 | — | 官方规格书 |

### P2.3 进风到出风的层次描述（只写公开可证实部分）

**依拉勃 GF4 分子滤芯（概念层次，非拆解确认）：**

1. 进风面：面向柜内操作区的滤芯表面；网面材质与开孔率 UNKNOWN（待 #17）。
2. 颗粒活性炭床：官方只写「Granular activated carbon」；炭粒径、堆密度、碘值/CTC、装填量、床深均 UNKNOWN（待 #17）。
3. 稳定层 / 筛网：公开专利 US7563301B2 描述两面筛网与两段部分深度开孔稳定层，用于固定颗粒；实物是否采用该结构、层数与厚度 UNKNOWN（待 #17）。该专利为公开线索，不当作实物确认。
4. 壳体与密封：聚丙烯壳体；突出密封 2 处；密封材料、压缩量、密封位置尺寸 UNKNOWN（待 #17）。
5. 出风面：回到柜内循环风路；出风网与气流分配结构 UNKNOWN（待 #17）。

**依拉勃 GF4 HP 颗粒滤芯：**

1. 进风面 → 无纺纤维网滤材 → 出风面；金属壳体。滤材层数、褶高、边框胶、密封方式 UNKNOWN（待 #17）。

**福赛 ETA 主滤（4″ HEPA）：**

1. 进风面 → HEPA 滤材 → 出风面；滤框与密封形式 UNKNOWN（待 #17）。除「4 inch」外的尺寸、褶距、分隔、边框材料均 UNKNOWN。

**康斐尔 CamCarb CG（公开结构最完整）：**

1. 进口盖（带两道共模 TPE 密封）→ 环形颗粒介质床（标称床深 25 mm）→ 内/外网布 → 出口；ABS 同心圆筒，全焊接无胶；三只卡口装入底板安装框。介质为松装分子滤介质，牌号随型号。

### P2.4 已核事实（P2-G）

| 编号 | 对象 | 项目 | 事实 | 来源类型 | URL | 位置 | 访问日期 | 原文短引 | 置信度 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| P2-G-01 | 滤芯 | GF4 组成 | GF4 AS/BE+/F/K 共用规格书：件号 H11074101 / H11074201 / H11074401 / H11074301；756 × 404 × 104 mm；约 10.5 kg；Filter Composition 为 Polypropylene structure 与 Granular activated carbon。 | 厂商技术文件 | https://filters.erlab.com/generate_pdf.php?lang=en_GB&product_id=10131 | 规格表 Filter Composition | 2026-11-29 | 「Granular activated carbon」 | 高 |
| P2-G-02 | 滤芯 | GF4 炭检测方法 | 页内列 ASTM D2854-83、D2862-82、D5742-95、D2866-83、D2867-83，仅方法名，无限值。 | 厂商技术文件 | 同上 | Quality 栏 | 2026-11-29 | — | 高 |
| P2-G-03 | 滤芯 | GF4 HP | H11074031；745.5 × 394.5 × 89.5 mm；约 6 kg；Metal structure、Non-woven fiber mesh；99.995% MPPS（EN1822-1:1998）。 | 厂商技术文件 | https://filters.erlab.com/generate_pdf.php?lang=en_GB&product_id=10125 | 规格表 | 2026-11-29 | 「Non-woven fiber mesh」 | 高 |
| P2-G-04 | 滤芯 | 无 SDS | 已打开的官方站点、滤芯目录、中国站与公开检索中，未找到 GF4AS/BE+/F/K/HP 或 Neutrodine 的 SDS/FDS/MSDS 原文。 | 缺失已核 | 见 P2.5 | — | 2026-11-29 | — | 高（缺失已核） |
| P2-G-05 | 滤芯 | Neutrodine 表述 | 官方目录写「Unique formulation without carbon blend」「No heavy metal impregnation」；中国站写「不含重金属浸渍剂」。无牌号、CAS、含量。 | 厂商技术文件 / 厂商宣称 | https://www.erlab.com/patents ；erlab.com.cn | GFH3 目录 Filtration 节；过滤原理页 | 2026-11-29 | 「No heavy metal impregnation」 | 高 |
| P2-G-06 | 滤芯 | 专利描述的结构 | US7563301B2 权利要求 1（唯一独立权利要求）：中空框架、两面筛网、两段部分深度开孔稳定层、紧密装填颗粒；稳定层总深度小于滤芯深度。 | 官方专利库（经 Google Patents） | https://patents.google.com/patent/US7563301B2/en | 权利要求 1 | 2026-11-29 | — | 中 |
| P2-G-07 | B | ETA 主滤 4135 | ETA363024AAD：「Setup includes single 4″ HEPA Filter and Fan」；更换滤芯 PART # 4135；效率 HEPA（99.995% at mpps）。 | 厂商技术文件 | https://flowsciences.com/wp-content/uploads/2021/04/Final-Specification-for-ETA363024AAD.pdf | 第 1 页 CONFIGURATION；第 4 页 PART # 4135 | 2026-11-29 | 「PART #: 4135」 | 高 |
| P2-G-08 | B | 4155 边界 | 4155 出现在 ETA603027AAD（需 2 只）与系列通用套件列表，不在 363024AAD 更换滤芯栏。 | 厂商技术文件 | https://flowsciences.com/wp-content/uploads/2021/04/Final-Specification-for-ETA603027AAD.pdf | 第 2–3 页 | 2026-11-29 | 「PART #: 4155」 | 高 |
| P2-G-09 | 滤芯 | CamCarb CG 结构 | ABS 同心圆筒；双密封模塑 TPE 进口盖；三只卡口；标称床深 25 mm；环形装填；进/出口网布；全焊接无胶。 | 厂商技术文件 | https://www.camfil.com/dam/files/981/1226781/Product-Sheet-CamCarb-CG-ENG.pdf | 第 1 页结构段 | 2026-11-29 | 「Three bayonet fittings」 | 高 |
| P2-G-10 | 滤芯 | CamCarb 尺寸/重量 | CG 1300 / 2600 / 3500：⌀148 × 240 / 452 / 595 mm；单只标称重量 1.5–2.4 / 2.8–4.4 / 3.7–5.7 kg（随介质）。 | 厂商技术文件 | https://www.camfil.com/dam/files/13023/1626954/Data-Sheet---Canada-(en-US)---CamCarb-CG.pdf | 型谱表 | 2026-11-29 | — | 高 |
| P2-G-11 | 滤芯 | AAF SAAF 结构 | ABS 圆筒；床深 1″；出厂预装填；卡口 + 密封垫；18″ 型 17.7×5.8 in、0.16 ft³、6.5 lb；24″ 型 23.6×5.8 in、0.21 ft³、8.5 lb。 | 厂商技术文件 | AAF SAAF Canister 规格书 AFP-1-814A | 规格表 | 2026-11-29 | — | 高 |
| P2-G-12 | 滤芯 | 待 #17 字段 | GF4 的炭装填量、床深、炭粒径、浸渍剂与含量、密封材料牌号、滤芯内部层数与厚度；ETA 4135 的外形、滤框、密封、初阻。 | 缺失已核 | — | — | 2026-12-01 | — | 高（缺失已核） |

### P2.5 查过但没找到

| 项目 | 入口 | 检索词 | 日期 | 结果 |
| --- | --- | --- | --- | --- |
| GF4 / Neutrodine SDS | erlab.com、usa.erlab.com、erlab.com.cn、filters.erlab.com、公开检索 | Erlab SDS filter；GF4BE+ SDS；Neutrodine SDS；H11074101 safety data sheet | 2026-11-29 | 只有技术规格书或产品页，无 SDS 原文 |
| 炭牌号 / 浸渍配方 / 含量 | 官方规格书、中国站文章、公开检索 | 活性炭 牌号；浸渍；碘值；CTC | 2026-11-29 | UNKNOWN |
| 昆山环评 / 排污许可（可能含原辅材料） | ks.gov.cn、苏州市生态环境局、permit.mee.gov.cn | 昆山依拉勃 环境影响；验收监测；排污 | 2026-11-29 | 页面 TLS/504/500 或验证登录，未读到原件 |
| ETA 4135 外形 / 滤框 / 密封 | C-2541、AAD 规格、系列规格页、公开检索 | 4135；FS4135；Flow Sciences HEPA replacement | 2026-11-29 | 只有 4″ 与件号，无外形与初阻 |
| 底板孔距 | Camfil Mounting Frames / Holding Frame / 销售图 | hole spacing、base plate、drawing | 2026-11-29 | 无孔距标注 |

### P2.6 受限入口

| 入口 | 限制 | 可能内容 |
| --- | --- | --- |
| https://www.ks.gov.cn/kss/slgs/201906/942403fd47554f90912b932498847116.shtml | TLS / 504 / 500 | 环评拟审批公示正文 |
| https://permit.mee.gov.cn/ | 验证 + 登录 | 排污许可 / 登记 |
| 依拉勃资料下载 / 询价表单 | 未提交 | SDS 或更详细规格 |

### P2.7 与其他来源冲突

| 冲突 | 处理 |
| --- | --- |
| 若报告写入 CAS 7440-44-0、浸渍剂名称或含量 | 删除或改 UNKNOWN；公开规格书无这些字段 |
| 若把 GFH3「内嵌芯片」写成 391 必有 | 分产品线；391 手册无 RFID / chip |
| 若用 ETA603027AAD 的 4155 顶替 363024 | 改为 4135（仅 ETA363024AAD） |
| 若用第三方 SDS 或介质指标反推 GF4 | 禁止；第三方只作功能对照 |

### P2.8 下一步建议

- 等待 #17 A2（结构图与层次）、A3（材料组成）、A4（制造工艺）提供实物或厂商原件后，补齐 P2.2 中所有「待 #17」字段。
- 在 #17 之前，不从专利描述反推实物层次，不把康斐尔圆筒结构套到 GF4。

### P2.9 检索日志

| 入口 | 检索词 / 打开页 | 结果 |
| --- | --- | --- |
| `comments/issue-13/R15`、`R16`、`R17` | 通读 | GF4 组成、第三方介质、圆筒结构 |
| `comments/issue-13/R12` | 通读 | ETA 4135 与效率口径 |
| `comments/issue-13/R11` | 通读 | CamCarb CG/XG 尺寸、重量、压降 |
| filters.erlab.com product_id=10131 / 10125 | 打开 | GF4 与 HP 规格 |
| camfil.com CG 产品单与规格书 | 打开 | CG 结构与尺寸 |

---

## P3 测试标准与测试方法（P3-M）

**status: partial。** 计划清单中的标准均已列入下表，状态多能对到官方目录页；但标准正文限值与分级细节未购买，EN 17242 的公开分级代号未见。

### P3.1 本阶段结论

1. NF X15-211:2009 在 AFNOR 目录为 Current（1996 版 Cancelled）。EN 17242:2025 已由 BSI 标为 Current（发布 2025-11-30，AFNOR 记 2025-12-03），BS 7989:2001 已于 2025-11-11 撤回并由 BS EN 17242:2025 取代。
2. JG/T 385-2012 在全国标准信息公共服务平台徽标为「推荐性、现行」；未见替代标准。JB/T 6412-2025 只代替 JB/T 6412-1999，不是 JG/T 385 的替代版。
3. EN 14175-3:2019 的 BSI Overview 明确：循环过滤通风柜的试验适用 EN 17242，外排柜才走 EN 14175-3。这条对路线 A 的适用标准判断很关键。
4. ASHRAE 110-2016 (RA 2025) 已可购，2026-06-24 有勘误；它是试验方法，不给合格限值。SMEPAC 是 ISPE 指南第三版（2024-12），不是 ISO/CEN 编号标准。
5. ISO 10121-1:2014 / -2:2013 仍为 Published/current；第 2 版自 2026-11-18 起 Under publication，尚未正式出版。
6. 路线 A 与路线 B 的滤芯测试不能互相套用：路线 A 的 NF X15-211 / EN 17242 面向循环过滤柜；路线 B 的 HEPA 走 EN 1822，粉体遏制走 SMEPAC / ASHRAE 110 / 代用粉。

### P3.2 标准表

| 标准 | 现行状态（官方目录） | 覆盖对象 | 公开可见的试验要素 / 限值 | 来源类型 | 入口 | 日期 |
| --- | --- | --- | --- | --- | --- | --- |
| NF X15-211:2009 | AFNOR：Standard Current（2009-05，13 页）；1996 版 Cancelled | 循环风（recirculation）过滤柜的制造商与用户 | 二手转述：固定前开口任意点面风速 0.4–0.6 m/s；§5.4 下游 ≤1% OEL（正常运行）/ ≤30%（安全运行）；安全运行时间 > 正常运行时间 1/12；class 1、V 型滤芯 | 官方目录 + 厂商/检测报告转述 | https://www.boutique.afnor.org/en-gb/standard/nf-x15211/laboratory-equipment-recirculatory-filtration-fume-cupboard-general-classif/fa150779/33173 | 2026-11-29 |
| EN 17242:2025 / BS EN 17242:2025 | BSI：Current，发布 2025-11-30；AFNOR Norm'Info：2025-12-03 发布，2030-11-05 复审 | 循环过滤通风柜（RFFC）的设计、制造、型式与现场试验 | 目录未给公开分级代码或数值限值；厂商规格书的 Class A/2/1 等属厂商宣称 | 官方目录 | https://knowledge.bsigroup.com/products/recirculatory-filtration-fume-cabinets | 2026-11-29 |
| JG/T 385-2012《无风管自净型排风柜》 | 全国标准信息公共服务平台：推荐性、现行；发布 2012-05-16，实施 2012-11-01 | 无风管自净型排风柜 | 目录未列限值；二手转述：过滤效率、控制浓度、面风速 | 官方目录 | https://std.samr.gov.cn/hb/search/stdHBDetailed?id=8B1827F1B149BB19E05397BE0A0AB44A | 2026-11-29 |
| EN 14175-3:2019（BS EN 14175-3:2019） | BSI：Current；产品页 Published 31 Jan 2025（与 2019 年号并存） | 连接到排风系统的通风柜型式试验 | 循环过滤通风柜试验适用 EN 17242；正文限值未在目录页给出 | 官方目录 | https://knowledge.bsigroup.com/products/fume-cupboards-type-test-methods-6 | 2026-11-29 |
| ASHRAE 110-2016 (RA 2025) | 官方 Standards Actions（2025-10-10）列「可购」；2026-06-24 勘误 | 实验室通风柜性能试验方法 | 方法标准，目录与勘误不给合格限值 | 官方通知 | https://www.ashrae.org/published-standards | 2026-11-29 |
| ISPE SMEPAC（GPG，第三版） | 官方产品页：2024-12 出版，122 页 | 制药设备粉体遏制性能评价 | 原则与标准化方法（代用物料空气发射与表面沉降）；无公开数值限值 | 官方产品页 | https://ispe.org/publications/guidance-documents/good-practice-guide-smepac-standardized-methodology-evaluation-pharmaceutical-airborne | 2026-11-29 |
| SEFA 9 | 官方现行清单：SEFA 9-2020（免费下载）；SEFA 9-2026 PDF 存在但未列入现行表 | 无管柜 / 无管通风柜（ductless enclosures） | 本轮不摘录正文限值 | 官方清单 | https://www.sefalabs.com/standards | 2026-11-29 |
| BS 7989:2001 | BSI：Withdrawn（2025-11-11）；由 BS EN 17242:2025 取代 | 循环过滤通风柜 | 目录可见适用范围与排除项；无数值限值 | 官方目录 | https://knowledge.bsigroup.com/products/specification-for-recirculatory-filtration-fume-cupboards | 2026-11-29 |
| ISO 10121-1:2014 | iso.org：Published；2019 确认；stage 90.92（to be revised） | 一般通风用气相净化介质实验室挑战试验 | 比较用试验方法，无产品必须达到的效率/容量限值 | 官方目录 | https://www.iso.org/standard/51372.html | 2026-11-29 |
| ISO 10121-2:2013 | iso.org：Published；2018 确认；stage 90.92；第 2 版 2026-11-18 起 60.00 Under publication | 完整气相净化装置试验方法 | 同上；核与军事用途排除 | 官方目录 | https://www.iso.org/standard/51373.html | 2026-11-29 |
| ASHRAE 145.2-2016 | 2024 出版物目录列入；未确认 145.2-2025 是否已上架 | 气相空气净化系统（装置）实验室试验方法 | 方法标准，无通过限值 | 官方目录 | https://www.ashrae.org/published-standards | 2026-11-29 |
| GB/T 12496.8-2015（碘值） | SAMR：现行；将被 GB/T 12496-2026 于 2027-03-01 全部代替 | 木质活性炭碘吸附值测定 | 方法标准，目录无限值 | 官方目录 | https://std.samr.gov.cn/gb/search/gbDetailed?id=71F772D80522D3A7E05397BE0A0AB82A | 2026-11-29 |

补充：QB/T 5589-2021（实验室家具 通风柜，现行）、GB/T 24820-2024（实验室家具通用技术条件，现行）、JB/T 6412-2025（排风柜，现行，2026-07-01 实施，只代替 JB/T 6412-1999）均已在 SAMR 打开；均不是 JG/T 385 的替代标准。

### P3.3 路线 A / B 滤芯需要过的测试对照

| 路线 | 整柜 | 分子滤芯 | 颗粒滤芯 | 说明 |
| --- | --- | --- | --- | --- |
| A（依拉勃 391 类） | NF X15-211:2009 过滤与密闭试验；EN 17242:2025（循环柜） | 按 NF X15-211 §5.4 的 VOC（异丙醇 / 环己烷）与酸（盐酸）试验；过滤效率、控制浓度、安全运行时间 | HEPA 按 EN 1822 分级（H14 / ULPA U16 表述） | EN 14175-3 适用于外排柜；循环柜试验适用 EN 17242 |
| B（福赛 ETA 类） | ASHRAE 110（面风速 / 示踪）；SMEPAC 或代用粉（粉体遏制） | 可选活性炭模块（若有）按供应商方法，非 NF X15-211 | HEPA 按 EN 1822（99.995% at mpps） | 不得把路线 A 的 NF X15-211 吸附量套到 ETA |

### P3.4 已核事实（P3-M）

| 编号 | 对象 | 项目 | 事实 | 来源类型 | URL | 位置 | 访问日期 | 原文短引 | 置信度 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| P3-M-01 | 通用 | NF X15-211 状态 | AFNOR 标 Standard Current（2009-05，13 页）；1996 版 Cancelled。 | 官方目录 | 见 P3.2 | 产品页状态行 | 2026-11-29 | 「Standard Current」 | 高 |
| P3-M-02 | 通用 | EN 17242 状态 | BSI Current，2025-11-30 发布；AFNOR 记 2025-12-03 发布。 | 官方目录 | 见 P3.2 | 状态行 | 2026-11-29 | 「Current」 | 高 |
| P3-M-03 | 通用 | BS 7989 撤回 | BS 7989:2001 Withdrawn 2025-11-11，由 BS EN 17242:2025 取代。 | 官方目录 | 见 P3.2 | 状态行 | 2026-11-29 | 「Withdrawn: 11 Nov 2025」 | 高 |
| P3-M-04 | 通用 | JG/T 385 状态 | 推荐性、现行；发布 2012-05-16，实施 2012-11-01；未见替代。 | 官方目录 | 见 P3.2 | 徽标与时间轴 | 2026-11-29 | 「现行」 | 高 |
| P3-M-05 | 通用 | JB/T 6412-2025 | 现行，2026-07-01 实施，只代替 JB/T 6412-1999。 | 官方目录 | 见 P3.2 | 「全部代替标准」字段 | 2026-11-29 | — | 高 |
| P3-M-06 | 通用 | EN 14175-3 分工 | 循环过滤通风柜试验适用 EN 17242；EN 14175-3 面向连接排风系统的通风柜。 | 官方目录摘要 | 见 P3.2 | Overview | 2026-11-29 | 「recirculatory ... EN 17242」 | 高 |
| P3-M-07 | 通用 | ASHRAE 110 | 110-2016 (RA 2025) 可购；2026-06-24 勘误；方法标准，无限值。 | 官方通知 | 见 P3.2 | Standards Actions / 勘误 | 2026-11-29 | 「now available for purchase」 | 高 |
| P3-M-08 | 通用 | SMEPAC | ISPE GPG 第三版，2024-12，122 页；会员 USD 405 / 非会员 USD 980。 | 官方产品页 | 见 P3.2 | 产品页 | 2026-11-29 | 「Third Edition」 | 中高 |
| P3-M-09 | 通用 | ISO 10121 | -1:2014 与 -2:2013 仍 current；第 2 版 2026-11-18 起 Under publication。 | 官方目录 | 见 P3.2 | 生命周期 | 2026-11-29 | 「Under publication」 | 中高 |
| P3-M-10 | 通用 | 国内新标准 | 2020–2026 未见专门替代无管柜 / 称量罩的新国标或行标；QB/T 5589-2021、GB/T 24820-2024、JB/T 6412-2025 范围不同。 | 官方目录 | 见 P3.2 | 各详页 | 2026-11-29 | — | 高 |
| P3-M-11 | 通用 | 标准正文限值 | 上述标准正文的合格限值、分级细节未购；EN 17242 公开分级未见。 | 缺失已核 | — | — | 2026-12-01 | — | 高（缺失已核） |

### P3.5 查过但没找到

| 项目 | 入口 | 检索词 | 日期 | 结果 |
| --- | --- | --- | --- | --- |
| EN 17242 公开分级代号与数值 | BSI / AFNOR / UNI 目录 | EN 17242 class、RFFC classification | 2026-11-29 | 目录无；仅厂商规格书自称 |
| 各标准正文限值 | AFNOR / BSI / ISO / ASHRAE / SAMR | 各标准号 | 2026-11-29 | 付费墙，未购 |
| 现行 145.2 年号 | ASHRAE 书店 | 145.2-2025 | 2026-11-29 | 未确认是否已上架 |
| 国内团标原页 | ttbz.org.cn | 无管柜、称量罩 | 2026-11-29 | HTTP 504 |

### P3.6 受限入口

| 入口 | 限制 |
| --- | --- |
| AFNOR boutique、BSI Knowledge | 价格区脚本加载，未登录未购买 |
| iso.org | 本环境 curl 403 |
| spc.org.cn | TLS 失败 |
| ttbz.org.cn | HTTP 504 |

### P3.7 与其他来源冲突

| 冲突 | 处理 |
| --- | --- |
| 若把 BS 7989:2001 写成现行 | 改为 2025-11-11 撤回，由 BS EN 17242:2025 取代 |
| 若把 JG/T 385 写成已废止或已被 JB/T 6412-2025 代替 | 平台徽标为现行；6412-2025 只代替 6412-1999 |
| 若把 EN 17242 的 Class A/x/x 写成型式认证 | 改为厂商宣称；正文分级 UNKNOWN |
| 若把 50 ppb 或 0.4–0.6 m/s 写成「已对照标准正文」 | 改为二手转述 |

### P3.8 下一步建议

- 若后续获准购买标准正文（不在本阶段），再补 EN 17242 分级、NF X15-211 判定条件、JG/T 385 吸附量试验方法。
- 本阶段维持「标准引用 ≠ 已合格」的写法，不把规格书标准栏当认证。

### P3.9 检索日志

| 入口 | 检索词 / 打开页 | 结果 |
| --- | --- | --- |
| `comments/issue-13/R19`、`R18` | 通读 | 标准状态与二手限值 |
| AFNOR、BSI、SAMR、iso.org、ASHRAE、ISPE、SEFA | 各标准页 | 见 P3.2 |

---

## P4 压降与第三方检测报告（P4-M）

**status: partial。** 压降方面，三台锁定/对照机的本机风量–静压曲线与滤芯安装态初阻均未公开；报告方面，公开可下载、点名锁定机或对照机、带编号的第三方型式报告为 0 份。

### P4.1 本阶段结论

1. 依拉勃 391：整机 220 m³/h、65 W；无压降曲线；风机盒件号 Z3FM004（321/391/481 共用）；1C 设定转速 2200 RPM；OEM 与厂方曲线 UNKNOWN。
2. 福赛 ETA363024AAD：风机 4710A-18X30，最大风量 100 W / 0.85 A / 120 VAC；滤芯更换判据为安装后压降翻倍或面风速无法维持，无初阻数值；本机压降曲线 UNKNOWN。
3. 对照机 Esco ADC-3D1：整柜标称 236 W、FLA 2 A（220–240 V / 50 Hz，0.9 m 列）；风机内部件号 EQR/EL-BLOWER-14；无体积风量、无压降曲线。
4. 康斐尔 CamCarb CG：额定风量与表列压降按「每 610×610 mm 底板 16 只」合计；单只风量约为 78 / 156 / 212 m³/h（我方计算）；这是滤芯级数据，不是 391 工作点。
5. 第三方报告：锁定机 391 Smart 与 ETA363024 的带编号、可下载第三方型式报告为 0。Intertek 带编号报告受试机为 Flex M391 或 GFH 原型；2016 年点名 391 Smart 的密闭证书是厂商自签、须接管、只做 EN 14175-3 前 6 分钟。
6. 对照机 ADC-3D1、YDNFH1000 同样未见带编号、可下载、点名型号的第三方报告。
7. 招采中见到「要求提供针对本型号的 CNAS+CMA 第三方报告」，但未写出报告编号。

### P4.2 压降参数表

| 对象 | 整机风量 | 整机静压 / 压降曲线 | 滤芯初阻 | 滤芯终阻 / 更换判据 | 风机型号 / 功率 | 来源 |
| --- | --- | --- | --- | --- | --- | --- |
| 依拉勃 391 | 220 m³/h | UNKNOWN | UNKNOWN | 无 Valipass 时分子滤 ≥12 个月、HEPA/ULPA ≥36 个月（维保建议，不是压降值） | 风机盒 Z3FM004；65 W；1C 2200 RPM；OEM UNKNOWN | 391 V08 规格书；321-391-481 2025 手册 |
| 依拉勃 632 | 440 m³/h（亚洲版） | UNKNOWN | UNKNOWN | UNKNOWN | UNKNOWN；125 / 130 W | 632 亚洲版规格书；中国页 |
| 福赛 ETA363024AAD | 循环 284 m³/h @0.38 m/s；379 @0.5 m/s | UNKNOWN | UNKNOWN | 安装后压降翻倍 / 面风速无法维持 / 5 年或库存 10 年 | 4710A-18X30；100 W；0.85 A；120 VAC；OEM UNKNOWN | AAD 规格书；C-2541 |
| 福赛 ETA603027AAD | 室内循环 504 CFM @100 FPM | UNKNOWN | UNKNOWN | UNKNOWN | 2 台合计 540 W；OEM UNKNOWN | 603027AAD 规格书 |
| Esco ADC-3D1 | 体积风量 UNKNOWN | UNKNOWN | UNKNOWN | UNKNOWN | EQR/EL-BLOWER-14；整柜 236 W | Esco 2025 样本；2011 服务手册 |
| 埃德伯格 YDNFH1000 | 图面写「0-220³/h」 | UNKNOWN | UNKNOWN | UNKNOWN | PSC 风机；整柜功耗 UNKNOWN | 官网规格图 |
| CamCarb CG 1300 / 2600 / 3500 | 单只约 78 / 156 / 212 m³/h（16 只合计 ÷16，我方计算） | 各介质 60–210 Pa（16 只合计额定风量下） | — | — | — | Camfil CG 规格书；R11 计算 |

### P4.3 第三方报告清单

| 对象 | 有带编号、可下载的第三方型式报告 | 说明 |
| --- | --- | --- |
| 依拉勃 391 Smart | **无** | Intertek R-NFX220910 / R-NFX170510 受试机为 Flex M391；Clyo8R0736 / Clyo8R0366 为 GFH 原型；2016 密闭证书为厂商自签、须接管、只做前 6 分钟；过滤自签证书受试机为 321 Smart |
| 福赛 ETA363024 | **无** | 官方矩阵把 ETA 列入 ASHRAE 110 / 代用粉测试，但报告「应要求提供」，未见报告号；未打开点名 363024 的报告 |
| Esco ADC-3D1 | **无** | 手册写「certified to ASHRAE 110-1995」，无报告号 |
| 埃德伯格 YDNFH1000 | **无（公开检索）** | 官网未提供带编号报告；站点曾 TLS/500，不能写成「已排除全部」 |
| 蝶莱 DT1300 | **有，但受试机是 DT1300 或滤材，不是锁定机** | J2019257359（风速/风量/噪声）；RQ19080501001（控制浓度）；KJ20202249（滤材） |
| 依拉勃 Flex M391 | 有（Intertek） | R-NFX220910 酸、R-NFX170510 溶剂；受试机不是 391 Smart |
| GFH 原型 | 有（Intertek） | Clyo8R0736 酸、Clyo8R0366 溶剂；受试机是原型 |

### P4.4 已核事实（P4-M）

| 编号 | 对象 | 项目 | 事实 | 来源类型 | URL | 位置 | 访问日期 | 原文短引 | 置信度 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| P4-M-01 | A | 391 无压降 | 391 V08 未给风量–静压曲线；本机压降曲线 UNKNOWN。 | 缺失已核 | https://www.erlab.com/wp-content/uploads/2025/06/technical_datasheet_newsmart_391_EN.pdf | 全文 | 2026-11-29 | — | 高 |
| P4-M-02 | A | 391 风机 | 风机盒 H1 Z3FM004（321/391/481 共用）；1C 设定 2200 RPM；OEM UNKNOWN。 | 厂商技术文件 | https://6548208.fs1.hubspotusercontent-na1.net/hubfs/6548208/2025%20Product%20Manuals/Captair_DFH_321_391_481.pdf | 零件表；转速表 | 2026-11-29 | 「H1 Fan box」 | 高 |
| P4-M-03 | B | ETA 风机与功率 | 4710A-18X30；最大风量 100 W / 0.85 A / 120 VAC；叶轮 9.8″ 镀锌钢；OEM UNKNOWN。 | 厂商技术文件 | https://flowsciences.com/wp-content/uploads/2021/04/Final-Specification-for-ETA363024AAD.pdf | 第 4 页 | 2026-11-29 | 「4710A-18X30」 | 高 |
| P4-M-04 | B | ETA 更换判据 | 压降翻倍、面风速无法维持、5 年或库存 10 年；无初阻数值。 | 厂商技术文件 | https://flowsciences.com/wp-content/uploads/2023/11/Top-Mount_ETA-Series-Manual_Single-HEPA_C-2541.pdf | Chapter VI | 2026-11-29 | 「doubled since installation」 | 高 |
| P4-M-05 | 对照 | ADC-3D1 | 整柜 236 W、FLA 2 A（220–240 V/50 Hz，0.9 m 列）；风机 EQR/EL-BLOWER-14；体积风量 UNKNOWN。 | 厂商样本 / 服务手册 | Esco 2025 系列样本；https://assets.wolflabs.co.uk/assetsstore/Esco_fume-cupboards-recirculating_Ascent-Max_manual.pdf | General Specifications；电路图 EP-P-ADC-_X1/3 | 2026-11-29 | 「Cabinet Nominal Power」 | 高 |
| P4-M-06 | 对照 | YDNFH1000 | 图面写空气处理量「0-220³/h」；风机 1；过滤器 2；整柜功耗 UNKNOWN。 | 厂商官网产品图 | https://www.idburg.com/pdetail/1376.html | 「更多参数」图 | 2026-11-29 | 「0-220³/h」 | 高 |
| P4-M-07 | 滤芯 | CamCarb 压降口径 | 额定风量与表列压降按每 610×610 mm 底板 16 只合计；单只风量 78.125/156.25/212.5 m³/h（我方计算）。 | 厂商技术文件 + 我方计算 | https://www.camfil.com/dam/files/13023/1626954/Data-Sheet---Canada-(en-US)---CamCarb-CG.pdf | 型谱表与脚注 | 2026-11-29 | 「for 16 cylinders」 | 高 |
| P4-M-08 | A | 锁定机报告 0 | 公开可下载、点名 391 Smart、带编号的第三方型式报告为 0。 | 缺失已核 | https://www.erlab.com/en/ressources/tests-reports/ ；https://www.erlab.com/en/ressources/certificates/ | 下载清单 | 2026-11-29 | — | 高 |
| P4-M-09 | B | ETA 报告 0 | ETA 系列列 ASHRAE 110 / 代用粉，报告应要求提供；未见 363024 报告号。 | 厂商技术文件 | https://flowsciences.com/wp-content/uploads/2021/05/Testing-Performed.pdf | 系列矩阵 | 2026-11-29 | 「available on request」 | 高 |
| P4-M-10 | 对照 | 对照机报告 0 | ADC-3D1、YDNFH1000 未见带编号、可下载、点名型号的报告。 | 缺失已核 | Esco 手册；idburg.com | — | 2026-11-29 | — | 中 |
| P4-M-11 | A | 招采要求无编号 | 2026-03-19 转载申购信息要求 391smart 提供 CNAS+CMA 报告，但全文无报告编号。 | 第三方转载 | https://www.yiliaozhaobiao.com/news-efd1764776d0d35d96509cfc5061001b/ | 技术要求段 | 2026-11-29 | — | 中 |

### P4.5 查过但没找到

| 项目 | 入口 | 检索词 | 日期 | 结果 |
| --- | --- | --- | --- | --- |
| 391 / ETA363024 / ADC-3D1 本机压降曲线 | 各规格书、手册、样本 | pressure drop、static pressure、Pa、in.wg | 2026-11-29 | 无 |
| 391 / ETA 滤芯初阻 | 同上 | initial resistance、初阻 | 2026-11-29 | 无 |
| 锁定机带编号报告 | 依拉勃 tests-reports / certificates；Flow Sciences；Esco；CNAS | 391 Smart、ETA363024、ADC-3D1、报告号 | 2026-11-29 | 0 |
| 招采写出报告编号的案例 | 中国政府采购网、医疗招标网 | 净气型通风柜 报告编号 | 2026-11-29 | 只见「要求提供」，无编号 |

### P4.6 受限入口

| 入口 | 限制 |
| --- | --- |
| 依拉勃「Receive tests for standards other than Afnor」 | 需填表，未提交 |
| Golder / SIMT / LNE 报告 | 应要求提供，未索取 |
| CNAS 认可信息查询 | 脚本页，未完成按型号查询 |
| idburg.com | 曾 TLS / 500 |

### P4.7 与其他来源冲突

| 冲突 | 处理 |
| --- | --- |
| 若把 Intertek 报告写成 391 Smart 循环工况型式报告 | 维持「0 份」；脚注受试机为 Flex M391 / GFH 原型 |
| 若把 2016 自签证书当合格依据 | 改为厂商自签、须接管、只做前 6 分钟 |
| 若把 NMB 4710PS 当作 ETA 风机 | 排除；编号、外形、功率不符 |
| 若把 CamCarb 额定压降折到 220/284 m³/h | 禁止；不是本机工作点 |

### P4.8 下一步建议

- 若后续获准向厂商索取报告或做台架试验（不在本阶段），再补本机压降曲线与初阻。
- 维持「锁定机带编号第三方报告为 0」与「对照机报告为 0」的写法。

### P4.9 检索日志

| 入口 | 检索词 / 打开页 | 结果 |
| --- | --- | --- |
| `comments/issue-13/R18`、`R23`、`R12`、`R11` | 通读 | 报告清单、风机、压降 |
| 依拉勃 tests-reports / certificates | 打开清单 | 相邻报告 |
| flowsciences.com Testing-Performed / FAQ | 打开 | 应要求提供 |

---

## P5 滤芯来源与替代（P5-L）

**status: partial。** 已能回答「依拉勃滤芯由谁生产」公开信息为 UNKNOWN、芯片作用分产品线写、现成件没有可直接装入 391 滤柱的官方声明；接口对照表已出。

### P5.1 本阶段结论

1. 依拉勃滤芯来源：官方文件未点名任何 OEM 或炭厂；昆山环评 / 排污原件未打开。因此 OEM、炭厂、产地均为 UNKNOWN。
2. 芯片：GFH3 目录写「内嵌芯片 + 自动识别」，EH&S 页写 RFID 防止装错；但 Captair 321-391-481 手册全文无 RFID / chip / microchip，也未写「拒绝无芯片滤芯」。**391 是否只认带芯片滤芯 = UNKNOWN。**
3. 现成件：康斐尔 CamCarb CG / XG、AAF SAAF Canister 都是圆筒 + 底板卡口体系；GF4 是 756×404×104 mm 矩形滤芯，装入 391 滤柱的官方声明不存在。按安装接口判断，圆筒件与 GF4 不是同一接口，**需改接口 / 重新设计**，不是「可直接替换」。
4. 介质层面对照：AS 对应未浸渍/高活性气相炭；BE+ 对应浸渍酸气介质；F 对应甲醛氧化介质；K 对应氨/碱性气体介质。第三方介质指标不能反推 GF4 浸渍或含量。
5. 国内成型滤芯：毕恩思、蝶莱有公开滤芯尺寸或柜级参数；蝶莱宣称适用依拉勃，但页内声明「仅供参考」，不是已核兼容或等效。
6. 「可直接替换」的现成件：本轮公开资料中为 0。每行结论见 P5.2。

### P5.2 替代候选对照表（以安装接口为核心）

| 候选 | 外形 / 接口 | 风量（单只 / 合计） | 压降 | 介质类型 | 重量 | 安装方式 | 与 GF4 的接口判断 | 结论标签 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 依拉勃 GF4（基准） | 756 × 404 × 104 mm 矩形；突出密封 2 处 | 适配 391 的 220 m³/h 整机（非单芯额定） | UNKNOWN | 颗粒活性炭；AS/BE+/F/K | 约 10.5 kg | 装入 391 滤柱 | 基准 | — |
| 康斐尔 CamCarb CG 1300 | ⌀148 × 240 mm 圆筒；三只卡口 + 双 TPE 密封 | 16 只合计 1250 m³/h；单只约 78 m³/h | 60–100 Pa（16 只合计额定） | 松装分子介质，多介质代码 | 1.5–2.4 kg | 底板 G8/G12/G16 卡口 | 圆筒 vs 矩形；需底板与风道重设计 | 需改接口 |
| 康斐尔 CamCarb CG 2600 | ⌀148 × 452 mm | 单只约 156 m³/h | 100–150 Pa | 同上 | 2.8–4.4 kg | 同上 | 同上 | 需改接口 |
| 康斐尔 CamCarb CG 3500 | ⌀148 × 595 mm | 单只约 212 m³/h | 165–210 Pa | 同上 | 3.7–5.7 kg | 同上 | 同上 | 需改接口 |
| 康斐尔 CamCarb XG 2600 / 3500 | ⌀146 × 452 / 595 mm 锥形圆筒 | 单只约 156 / 212 m³/h | 85–125 Pa | 多介质 | 2.3–4.4 kg | 底板卡口 | 同上 | 需改接口 |
| AAF SAAF Canister 18″ / 24″ | ⌀5.8 in × 17.7 / 23.6 in 圆筒；卡口 + 密封垫 | UNKNOWN（图未抽数） | 图未抽数 | SAAFCarb / SAAFOxidant 等 | 6.5 / 8.5 lb | 卡口 | 同上；厂称「可互换」仅为宣称 | 需改接口 |
| Purafil PK-12 / PK-18 | 610×305×305 / 610×152×457 mm 匣式模块 | 850 m³/h / 200 或 130 Pa（每套 2 只） | 见左 | Purafil 干式介质 | UNKNOWN | 框架 | 匣式，不是圆筒，也不是 GF4 矩形 | 需定制 |
| MANN+HUMMEL Carboactiv Module 12 / 18 | 305×610×305 / 153×610×457 mm 模块 | 850 m³/h / 200 或 130 Pa | 见左 | Carb/Acid/Alkali 等 | UNKNOWN | 610×610 框架 | 模块化，需重设计 | 需定制 |
| 蝶莱滤芯 | 公开页无尺寸表 | UNKNOWN | UNKNOWN | 有机/无机/甲醛/氨等 | UNKNOWN | UNKNOWN | 宣称适用依拉勃，未核接口 | UNKNOWN（厂商宣称） |
| 毕恩思滤芯 | 370×395×50 mm（分子滤）；初效 370×395×21 mm | 柜级 230 / 690 m³/h | UNKNOWN | OG/AG/AM/FO/HEPA | UNKNOWN | 柜内 | 尺寸与 GF4 不同 | 需定制 |
| 君勒铂键合炭滤器 | 公开技术文无几何表 | UNKNOWN | UNKNOWN | 键合式活性炭 | UNKNOWN | UNKNOWN | 无接口资料 | UNKNOWN |
| 裕佳昌 / 安力达 | UNKNOWN | UNKNOWN | UNKNOWN | UNKNOWN | UNKNOWN | UNKNOWN | 无公开规格 | UNKNOWN |

### P5.3 依拉勃滤芯来源与芯片

| 项目 | 公开信息 | 状态 |
| --- | --- | --- |
| 滤芯制造方 / OEM | 官方文件未点名；未见 OEM 合同或声明 | UNKNOWN |
| 活性炭厂 / 产地 | 官方规格书只写 Granular activated carbon；昆山环评未打开 | UNKNOWN |
| GF4 件号 | AS H11074101、BE+ H11074201、F H11074401、K H11074301、HP H11074031 | 已核 |
| 芯片（GFH3 / Neutrodine 线） | 「Intelligent filter: An embedded microchip…」「Smart handles: Automatic filter recognition」 | 厂商技术文件 |
| 芯片（Captair 321/391/481） | 手册无 RFID / chip / microchip；保修要求 replacement filters must be manufactured by Erlab | 已核（手册） |
| 391 是否拒绝无芯片滤芯 | 无公开原文 | UNKNOWN |
| Molecode | 可选 A/F/S；未设定时默认 medium；ppm 量程与 OEM UNKNOWN | 部分 |

### P5.4 已核事实（P5-L）

| 编号 | 对象 | 项目 | 事实 | 来源类型 | URL | 位置 | 访问日期 | 原文短引 | 置信度 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| P5-L-01 | 滤芯 | GF4 件号 | AS H11074101、BE+ H11074201、F H11074401、K H11074301；HP H11074031。 | 厂商技术文件 | https://filters.erlab.com/generate_pdf.php?lang=en_GB&product_id=10131 | 规格表 | 2026-11-29 | — | 高 |
| P5-L-02 | 滤芯 | OEM / 炭厂 | 已打开官方文件未点名 OEM、炭厂或产地。 | 缺失已核 | 见 P5.5 | — | 2026-11-29 | — | 高（缺失已核） |
| P5-L-03 | 滤芯 | GFH3 芯片 | GFH3 目录写内嵌芯片与自动识别。 | 厂商技术文件 | GFH3 2022_10 V02 目录 | Filtration 节 | 2026-11-29 | 「embedded microchip」 | 高 |
| P5-L-04 | 滤芯 | 391 手册无芯片 | 321-391-481 手册全文无 RFID / chip / microchip；保修要求 Erlab 制造滤芯。 | 厂商技术文件 | https://6548208.fs1.hubspotusercontent-na1.net/hubfs/6548208/2025%20Product%20Manuals/Captair_DFH_321_391_481.pdf | 保修条款 | 2026-11-29 | 「must be manufactured by Erlab」 | 高 |
| P5-L-05 | 滤芯 | 拒绝无芯片 UNKNOWN | 无公开原文证明 391 拒绝无芯片滤芯。 | 缺失已核 | — | — | 2026-11-29 | — | 高（缺失已核） |
| P5-L-06 | 滤芯 | CamCarb 接口 | ABS 圆筒、三只卡口、双 TPE 密封、底板安装框；单只约 78/156/212 m³/h。 | 厂商技术文件 | Camfil CG 产品单 / 规格书 | 结构段；型谱表 | 2026-11-29 | 「Three bayonet fittings」 | 高 |
| P5-L-07 | 滤芯 | AAF 接口 | ABS 圆筒、卡口 + 密封垫；厂称「interchangeable with existing canisters」为宣称。 | 厂商技术文件 | AAF SAAF Canister AFP-1-814A | 结构段 | 2026-11-29 | 「interchangeable with existing canisters」 | 高 |
| P5-L-08 | 滤芯 | 蝶莱宣称 | 蝶莱滤芯页称适用依拉勃等品牌，页内声明仅供参考。 | 厂商宣称 | https://www.dealye.cn/filter/302.html | 正文 | 2026-11-29 | 「均只适用于参考」 | 高（仅宣称） |
| P5-L-09 | 滤芯 | 第三方介质对照 | AS→未浸渍/高活性气相炭；BE+→浸渍酸气介质；F→甲醛氧化介质；K→氨/碱性介质。 | 厂商技术文件 | R16 所列 Purafil / Calgon / Jacobi / MH | 介质公报 | 2026-11-29 | — | 高 |
| P5-L-10 | 滤芯 | 无直接替换件 | 公开资料中没有一件现成件被官方声明可直接装入 391 滤柱。 | 缺失已核 | 见 P5.5 | — | 2026-12-01 | — | 高（缺失已核） |

### P5.5 查过但没找到

| 项目 | 入口 | 检索词 | 日期 | 结果 |
| --- | --- | --- | --- | --- |
| 依拉勃 OEM / 炭厂 | erlab.com、filters.erlab.com、中国站、公开检索 | Erlab filter OEM；activated carbon supplier；炭厂 | 2026-11-29 | 无官方声明 |
| 391 拒绝无芯片滤芯原文 | 321-391-481 手册、GFH3 目录、EH&S 页 | RFID、chip、filter recognition | 2026-11-29 | 手册无；EH&S 只说防止装错 |
| 底板孔距 | Camfil Mounting Frames / Holding Frame | hole spacing | 2026-11-29 | 无 |
| 可直接替换 GF4 的现成件 | Camfil、AAF、Purafil、Freudenberg、国内厂 | GF4 replacement、Erlab compatible filter | 2026-11-29 | 无官方声明；蝶莱仅宣称 |
| 裕佳昌 / 安力达滤芯 | 官网与公开检索 | YJC-GW800、安力达 滤芯 | 2026-12-01 | 无公开规格 |

### P5.6 受限入口

| 入口 | 限制 |
| --- | --- |
| 依拉勃 / 蝶莱 / 康斐尔资料或报价表单 | 未提交 |
| 昆山环评、排污平台 | TLS / 验证 / 登录 |
| 经销商目录标价 | 403 / JS / 验证码 |

### P5.7 与其他来源冲突

| 冲突 | 处理 |
| --- | --- |
| 若把 CamCarb / AAF 写成「可直接替换 GF4」 | 改为需改接口；无官方声明 |
| 若把蝶莱「适用依拉勃」写成已核兼容 | 改为厂商宣称 |
| 若用第三方介质反推 GF4 浸渍 | 禁止 |
| 若把 GFH3 芯片写成 391 必有 | 分产品线 |

### P5.8 下一步建议

- 待 #17 A3/A4 给出材料与工艺后，再判断国内滤芯厂是否能按 GF4 外形与介质做定制件；本阶段不下「能做 / 不能做」结论。
- 若后续获准，向依拉勃索取滤芯材料声明，或查昆山环评原辅材料页。

### P5.9 检索日志

| 入口 | 检索词 / 打开页 | 结果 |
| --- | --- | --- |
| `comments/issue-13/R15`、`R16`、`R17` | 通读 | 来源、介质、圆筒 |
| `comments/issue-13/R30` | 通读 | Purafil / Camfil 补查 |
| Camfil、AAF、Purafil 官方 PDF | 打开 | 接口与指标 |
| 蝶莱、毕恩思、君勒铂官方页 | 打开 | 国内滤芯 |

---

## P6 专利（P6-G）

**status: partial。** 已完成归属分类、滤芯相关独立权利要求要素与中国状态表；产品/系统专利只列书目与分组，未逐件提取权利要求要素；原站现行法律状态未核。

### P6.1 本阶段结论

1. 滤芯/滤材结构优先件：US7563301B2、CN101274184B、US8152899B2、US9108141B2、US10478517B2、US7566354B2、WO2009108743A1、网关标签族（US20190110193A1 等）。Google Patents 显示 US7563301B2、CN101274184B、US8152899B2、US9108141B2、US10478517B2、US7566354B2 为 Active；网关标签族 Abandoned/Withdrawn/Ceased；WO2009108743A1 Ceased。
2. 产品/系统相关件：US8715046B2、US10697229B2、US12649250B1、US12011826B1、US7980927B2、US12492585B2、US12468273B2、US8986427B2 等。本阶段只记书目、分组与状态，**不分析权利范围**；其中多数未逐件提取权利要求要素。
3. 中国状态：CN102113032B、CN104259170B 在 Google Patents 显示已终止（欠年费）；CN101274184B Active（预计 2027-11-21）；CN105848794B Active（2034-08-21）；CN104968413B Active（2033-10-04）；CN106164936B Active（2035-03-02）。以上均非 CNIPA 原档。
4. 福赛「11 项美国专利」：官方页与宣传册只写数字，无公开号清单；Google Patents 中当前权利人为 Flow Sciences, Inc. 的已授权美国专利核到 14 件（Active 5、Expired 9）。这不是对宣传语的裁决。
5. Molecode：在 FIPAK / Erlab / 依拉勃申请人范围内检索为 0；未见公开文本把网关标签族命名为 Molecode。
6. 本阶段不下侵权、FTO 或有效性结论。

### P6.2 归属分类表

| 公开号 | 归属类别 | Google Patents 状态 | 预计到期字段 | 权利人 | 查询日期 |
| --- | --- | --- | --- | --- | --- |
| US7563301B2 | 滤芯 / 滤材结构 | Active | Adjusted expiration 2027-09-05 | FIPAK | 2026-11-29 |
| CN101274184B | 滤芯 / 滤材结构（中文同族） | Active | Anticipated expiration 2027-11-21 | FIPAK | 2026-11-29 |
| US8152899B2 | 滤芯 / 排气净化 | Active | Adjusted expiration 2029-11-11 | FIPAK | 2026-11-29 |
| US9108141B2 | 滤芯 / 排气净化 | Active | Anticipated expiration 2029-05-13 | FIPAK | 2026-11-29 |
| US9114338B2 | 滤芯 / 排气净化 | Active | Adjusted expiration 2029-06-11 | FIPAK | 2026-11-29 |
| US10478517B2 | 滤芯 / 排气净化 | Active | Anticipated expiration 2029-05-13 | FIPAK | 2026-11-29 |
| US12280184B2 | 滤芯 / 排气净化 | Active | Adjusted expiration 2029-09-05 | FIPAK | 2026-11-29 |
| US7566354B2 | 滤芯 / 袋进袋出组件 | Active | Adjusted expiration 2027-03-18 | Flow Sciences | 2026-11-29 |
| WO2009108743A1 | 滤芯 / 模块化滤柱（PCT） | Ceased | 国际阶段结束 | — | 2026-11-29 |
| US20190110193A1 | 芯片 / 标签（网关标签族） | Abandoned | — | FIPAK | 2026-11-29 |
| CN111886563A | 芯片 / 标签 | Withdrawn | — | — | 2026-11-29 |
| EP3679450A1 | 芯片 / 标签 | Withdrawn | — | — | 2026-11-29 |
| WO2019051295A1 | 芯片 / 标签（PCT） | Ceased | — | — | 2026-11-29 |
| US8715046B2 | 产品或系统（无管柜系统） | Active | Adjusted expiration 2028-06-05 | FIPAK | 2026-11-29 |
| US10697229B2 | 产品或系统（前窗扇） | Active | Adjusted expiration 2036-10-26 | FIPAK | 2026-11-29 |
| US12649250B1 | 产品或系统（负压防护系统） | Active | Anticipated expiration 2041-04-27 | Flow Sciences | 2026-11-29 |
| US12011826B1 | 产品或系统（负压手套箱） | Active | Adjusted expiration 2041-08-28 | Flow Sciences | 2026-11-29 |
| US7980927B2 | 产品或系统（地面开口通风柜） | Active | Adjusted expiration 2029-08-31 | Flow Sciences | 2026-11-29 |
| US12492585B2 | 产品或系统（定位卡滞铰链） | Active | Anticipated expiration 2043-08-28 | Flow Sciences | 2026-11-29 |
| US12468273B2 | 产品或系统（移动式过滤隔离） | Active | Anticipated expiration 2034-05-19 | FIPAK | 2026-11-29 |
| US8986427B2 | 产品或系统（室内空气质量） | Active | Anticipated expiration 2034-05-19 | FIPAK | 2026-11-29 |
| US7766732B2 | 产品或系统（无管柜系统） | Expired - Fee Related | 2022-08-03 失效生效 | FIPAK | 2026-11-29 |
| CN102113032B | 产品或系统（无管柜系统，中文同族） | Expired - Fee Related | 终止日 2021-06-25 | Individual（页内声明可能不准） | 2026-11-29 |
| CN104259170B | 产品或系统（分案） | Expired - Fee Related | 2023-07-07 公告终止 | Individual | 2026-11-29 |

### P6.3 独立权利要求要素表（滤芯相关，用自己的话，每条一行）

**US7563301B2（唯一独立权利要求 1）**
- 一个中空框架，限定出滤芯的外形。
- 框架的两面各有一层筛网。
- 两段「部分深度」的开孔稳定层，分别位于两面筛网内侧。
- 两段稳定层之间紧密装填颗粒过滤介质。
- 两段稳定层的总深度小于滤芯整体深度。

**CN101274184B（译文权利要求 1，结构同上）**
- 中空框架。
- 两面筛网。
- 两段部分深度开孔稳定层。
- 紧密装填的颗粒介质。
- 稳定层总深度小于滤芯深度。

**US8152899B2（独立权利要求 1、5、10、13、14）**
- 权利要求 1：一种多级空气净化装置，含透气骨架，骨架上附着酸性中和物质；另有由两层透气网夹持的溶剂吸附颗粒段；权利要求 1 还要求骨架含玻纤与聚氨酯纤维。
- 权利要求 5：在前述装置中限定酸性中和物质与溶剂吸附段的布置关系。
- 权利要求 10：限定颗粒段的夹持结构。
- 权利要求 13：限定骨架材料组成。
- 权利要求 14：限定装置在通风柜排气路径中的使用方式。

**US9108141B2 / US10478517B2（同族，独立权利要求）**
- 通风柜排气先经非热等离子体单元处理。
- 再经催化段处理。
- 处理风道带侧通道。
- 各段按气流方向串联。

**US7566354B2（权利要求 1、4）**
- 一个可连接污染空气排口法兰的过滤器组件。
- 过滤器与柔性导管相连。
- 组件含侧向闭口软管突起。
- 用双卡箍固定在壳体上。
- 形成袋进袋出式更换结构。

**WO2009108743A1（模块化滤柱，PCT 已结束）**
- 由相同外形的多层盒组成。
- 各层盒分别承担送风或过滤功能。
- 层间设密封机构。
- 用于无管通风柜的模块化过滤柱。

### P6.4 中国状态表

| 公开号 | Google Patents 状态 | 到期 / 终止 | 与 Google 是否一致（CNIPA） |
| --- | --- | --- | --- |
| CN101274184B | Active | Anticipated expiration 2027-11-21 | 未核（CNIPA 原站未打开） |
| CN102113032B | Expired - Fee Related | 终止日 2021-06-25；公告 2022-06-03 | 未核 |
| CN104259170B | Expired - Fee Related | 2023-07-07 公告终止 | 未核 |
| CN105848794B | Active | Anticipated expiration 2034-08-21 | 未核 |
| CN104968413B | Active | Anticipated expiration 2033-10-04 | 未核 |
| CN106164936B | Active | Anticipated expiration 2035-03-02 | 未核 |

说明：CNIPA 查询站需验证码 / 登录，本轮未绕过；上表仅为 Google Patents 显示，不替代官方登记原档。

### P6.5 已核事实（P6-G）

| 编号 | 对象 | 项目 | 事实 | 来源类型 | URL | 位置 | 访问日期 | 原文短引 | 置信度 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| P6-G-01 | 滤芯 | US7563301 要素 | 中空框架、两面筛网、两段部分深度开孔稳定层、紧密装填颗粒、稳定层总深度小于滤芯深度。 | 官方专利库（经 Google Patents） | https://patents.google.com/patent/US7563301B2/en | 权利要求 1 | 2026-11-29 | 「partial-depth」 | 中 |
| P6-G-02 | 滤芯 | US8152899 要素 | 骨架附着酸性中和物质 + 两层透气网夹持溶剂吸附颗粒；权利要求 1 要求骨架含玻纤与聚氨酯纤维；独立权利要求 1、5、10、13、14。 | 官方专利库（经 Google Patents） | https://patents.google.com/patent/US8152899B2/en | 权利要求 1、5、10、13、14 | 2026-11-29 | — | 中 |
| P6-G-03 | 滤芯 | US7566354 要素 | 柔性导管、侧向闭口软管突起、双卡箍、袋进袋出组件；权利要求 1、4。 | 官方专利库（经 Google Patents） | https://patents.google.com/patent/US7566354B2/en | 权利要求 1、4 | 2026-11-29 | 「bag-in/bag-out」 | 中 |
| P6-G-04 | 滤芯 | 网关标签族 | US20190110193A1 Abandoned；CN111886563A Withdrawn；EP3679450A1 Withdrawn；WO2019051295A1 Ceased；申请人限定下 Molecode 检索为 0。 | 官方专利库（经 Google Patents） | https://patents.google.com/patent/US20190110193A1/en | 书目与法律事件 | 2026-11-29 | 「Abandoned」 | 中 |
| P6-G-05 | 产品/系统 | 无管柜系统族 | US7766732B2 Expired（2022-08-03）；US8715046B2 Active（2028-06-05）；CN102113032B 终止 2021-06-25；CN104259170B 2023-07-07 公告终止。 | 官方专利库（经 Google Patents） | 各件 Google Patents 页 | 法律事件 | 2026-11-29 | — | 中 |
| P6-G-06 | 产品/系统 | 前窗扇族 | US10697229B2 Active（2036-10-26）；EP3036051B1、CN105848794B、JP6423882B2 Active。 | 官方专利库（经 Google Patents） | https://patents.google.com/patent/US10697229B2/en | 书目 | 2026-11-29 | — | 中 |
| P6-G-07 | 产品/系统 | 福赛件 | US12649250B1、US12011826B1、US12492585B2、US7980927B2、US7566354B2 Active；另 9 件 Expired。 | 官方专利库（经 Google Patents） | 各件页 | 书目 | 2026-11-29 | — | 中 |
| P6-G-08 | 通用 | 福赛「11 项」 | 官方页写 11 US Patents，无公开号清单；库中 Flow Sciences, Inc. 已授权美国专利 14 件。 | 厂商宣称 + 官方专利库 | https://flowsciences.com/containment-projects-performance/ | 页脚 | 2026-11-29 | 「11 US Patents」 | 高 |
| P6-G-09 | 通用 | 原站状态 | USPTO / EPO Register / CNIPA 的现行法律状态未核；Google Patents 不等于原档。 | 缺失已核 | — | — | 2026-12-01 | — | 高（缺失已核） |
| P6-G-10 | 产品/系统 | 产品族权利要求要素 | 产品/系统专利（US8715046B2、US10697229B2、US12649250B1 等）本阶段未逐件提取独立权利要求要素。 | 缺失已核 | — | — | 2026-12-01 | — | 高（缺失已核） |

### P6.6 查过但没找到

| 项目 | 入口 | 检索词 | 日期 | 结果 |
| --- | --- | --- | --- | --- |
| Molecode 专利 | Google Patents | q=Molecode&assignee=FIPAK / Erlab / 依拉勃 | 2026-11-29 | 0 |
| 昆山依拉勃发明/实用新型 | Google Patents | assignee=昆山依拉勃 | 2026-11-29 | 仅 10 件外观 |
| 福赛中国主体专利 | Google Patents | assignee=福赛气流 | 2026-11-29 | 0 |
| 「11 项」公开号清单 | 福赛官网/宣传册 | 11 US Patents | 2026-11-29 | 只有数字 |
| Espacenet / PATENTSCOPE | 各站 | FIPAK | 2026-11-29 | 403 / 脚本壳 |
| WO2024076644A1 | Google Patents | 该号 | 2026-11-29 | 503 |

### P6.7 受限入口

| 入口 | 限制 |
| --- | --- |
| worldwide.espacenet.com | 403 Cloudflare |
| ops.epo.org | 匿名配额 403 |
| patentcenter.uspto.gov | 403 |
| CNIPA cpquery / epub | 412 / 验证码 |
| patentscope.wipo.int | 脚本壳 |

### P6.8 与其他来源冲突

| 冲突 | 处理 |
| --- | --- |
| 若把 US8986427B2 概括为「手持、扫描、联网」 | 摘要无此概括；待核权利要求，本阶段不写 |
| 若把福赛「11 项」写成错误或正确 | 只记「无公开号清单，库中核到 14 件」 |
| 若把 Google Patents 状态写成官方现行状态 | 注明非原档，原站 UNKNOWN |
| 若下侵权 / FTO 结论 | 禁止 |

### P6.9 下一步建议

- 若后续获准，用 USPTO Patent Center / EPO Register / CNIPA 原站核实现行状态。
- 第二轮再对 US8715046B2、US10697229B2、US12649250B1、US12011826B1、US7980927B2、US12492585B2、US12468273B2、US8986427B2 逐件提取独立权利要求要素。

### P6.10 检索日志

| 入口 | 检索词 / 打开页 | 结果 |
| --- | --- | --- |
| `comments/issue-13/R20`、`R21`、`R11` | 通读 | 检索式、分组、法律状态 |
| Google Patents | 各公开号 | 见 P6.2 |
| Espacenet / PATENTSCOPE / Patent Center / CNIPA | FIPAK | 受限 |

---

## P7 国产对照（P7-M）

**status: partial。** 埃德伯格 YDNFH1000 有官方规格图可填；裕佳昌 YJC-GW800 与厦门安力达的官方规格与报告号仍为 UNKNOWN；毕恩思、格润、蝶莱可作为补充行。

### P7.1 本阶段结论

1. 埃德伯格 YDNFH1000：官网产品页标题「无管道净气型通风柜」，规格图给出内尺寸 790×986×560 mm、外尺寸 1260×1000×620 mm、过滤器 2、风机 1、空气处理量图面「0-220³/h」；整柜功耗未列；官网未见 JG/T 385 宣称或报告号。
2. 苏州裕佳昌 YJC-GW800：检索未见可确认的独立官网（yujiachang.com 为域名出售页，szyjc.com 为 Cloudflare 验证页）。官方规格、滤芯、报告号均为 UNKNOWN。**不得用招采成交或第三方同类页顶替。**
3. 厦门安力达：官网 2026-12-01 可打开，但首页为内容/资讯页，未找到无管柜型号规格表；官方规格、滤芯、报告号 UNKNOWN。
4. 毕恩思 BC-DL1500 / BC-DL1600：有官方规格表（风量 690 m³/h、功率 126 / 110 W、过滤器 6 组、滤芯 370×395×50 mm）；符合 JG/T 385 为厂商宣称，无报告号。
5. 格润 GR-F150：官网只有系列宣称与「可提供第三方检测报告」，无该型号尺寸、风量、功耗或报告号。
6. 蝶莱 DT1300：官网公开三份带编号扫描件，但受试机是 DT1300 或滤材样品，只测风速/风量/噪声、控制浓度或滤材效率，不是整柜 JG/T 385 吸附量型式报告，也不得回填其他型号。
7. 国产对照整体：带编号、点名型号、可下载的整柜第三方型式报告仍很少；多数为厂商符合性宣称。

### P7.2 国产对照表

口径：只写公开原件；UNKNOWN 不用相邻型号或经销商说法顶替。不含价格。

| 厂商 | 型号 | 外形 | 开口 | 循环风量 | 面风速 | 滤芯类型与来源 | 宣称标准 | 报告号（有/无） | 第三方报告 | 官方原件 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 江苏埃德伯格电气 | YDNFH1000 | 外 1260×1000×620 mm；内 790×986×560 mm | UNKNOWN | 图面「0-220³/h」 | 0.4–0.6 m/s | ID-01 有机 / ID-02 无机酸 / HEPA 99.995% @ >0.3 μm；来源 UNKNOWN | 官网未见 JG/T 385 宣称 | 无 | 未见 | https://www.idburg.com/pdetail/1376.html |
| 苏州裕佳昌 | YJC-GW800 | UNKNOWN | UNKNOWN | UNKNOWN | UNKNOWN | UNKNOWN | UNKNOWN（仅招采出现型号） | UNKNOWN | UNKNOWN | 未找到可确认官网 |
| 厦门安力达 | 定制无管柜 | UNKNOWN | UNKNOWN | UNKNOWN | UNKNOWN | UNKNOWN | UNKNOWN | UNKNOWN | UNKNOWN | https://www.xmaldsys.com/ （首页无型号规格） |
| 毕恩思 | BC-DL1500 | 1500×620×1100 mm | UNKNOWN | 690 m³/h | 0.4–0.6 m/s | OG/AG/AM/FO/HEPA H14；滤芯 370×395×50 mm（6 组）；来源 UNKNOWN | 宣称 NFX 15 211:2009、ASHRAE 110:1995、JG/T 385:2012 | 无 | 「可提供」，未见编号 | https://www.bandclab.cn/products/xinpin/filtered-fume-hoods/ductless-fume-hood/ |
| 毕恩思 | BC-DL1600 | 1600×790×1313–1495 mm | UNKNOWN | 690 m³/h | 0.4–0.6 m/s | SFGL OG/AG/FO/AM + HEPA H14（6 组，370×395×50 mm）；来源 UNKNOWN | 宣称 JG/T 385:2012 | 无 | 「可提供」，未见编号 | https://www.bandc.cn/products/172.html |
| 济南格润 | GR-F150 | UNKNOWN | UNKNOWN | UNKNOWN | UNKNOWN | 单块活性炭「有效吸附物质净重 10 kg」；型号/来源 UNKNOWN | 宣称 JG/T385-2012、SEFA 9、SGS、ISO9001、CE | 无 | 「可提供」，未见编号 | https://www.greenlabcn.com/ |
| 广东蝶莱 | DT1300 | UNKNOWN | UNKNOWN | 378 m³/h（报告实测） | 0.50 m/s（报告实测） | 干式化学过滤器；滤网 01–06（有机/无机/甲醛/氨/放射性碘/HEPA） | 宣称 JG/T 385-2012 | J2019257359；RQ19080501001；KJ20202249 | 有，但受试机为 DT1300 或滤材 | https://www.dealye.cn/evaluating/398.html 等 |
| 蝶莱 | DT800/1000/1300/1600/1800 | UNKNOWN | UNKNOWN | 240/240/480/720/960 m³/h | 0.4–0.6 m/s | 滤网 01–06；单芯尺寸/初阻/重量 UNKNOWN | 宣称 JB-T 6412-1999、JGT385-2012 | 无（该系列） | 无 | https://www.dealye.cn/ductless-fume-hoods/ |

### P7.3 已核事实（P7-M）

| 编号 | 对象 | 项目 | 事实 | 来源类型 | URL | 位置 | 访问日期 | 原文短引 | 置信度 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| P7-M-01 | 国产 | YDNFH1000 规格 | 内 790×986×560 mm；外 1260×1000×620 mm；过滤器 2；风机 1；图面「0-220³/h」；整柜功耗 UNKNOWN。 | 厂商官网产品图 | https://www.idburg.com/pdetail/1376.html | 「更多参数」图 | 2026-11-29 | 「0-220³/h」 | 高 |
| P7-M-02 | 国产 | YDNFH1000 滤芯 | ID-01 有机、ID-02 无机酸、HEPA 99.995% @ >0.3 μm；来源 UNKNOWN。 | 厂商官网产品图 | 同上 | 规格图 | 2026-11-29 | — | 高 |
| P7-M-03 | 国产 | 埃德伯格 JG/T 与报告 | 官网搜索约 0 条；About 参编标准未列 JG/T 385；未见报告号。 | 缺失已核 | https://www.idburg.com/About.html | 检索与参编标准 | 2026-11-29 | — | 高（缺失已核） |
| P7-M-04 | 国产 | 裕佳昌 UNKNOWN | 未找到可确认独立官网；yujiachang.com 为域名出售页，szyjc.com 为 Cloudflare 验证页。 | 缺失已核 | — | — | 2026-12-01 | — | 中 |
| P7-M-05 | 国产 | 安力达 UNKNOWN | 官网 2026-12-01 可打开，首页为内容页，未见无管柜型号规格表或报告号。 | 缺失已核 | https://www.xmaldsys.com/ | 首页 | 2026-12-01 | — | 中 |
| P7-M-06 | 国产 | 毕恩思 BC-DL1500 | 1500×620×1100 mm；690 m³/h；126 W；6 组 370×395×50 mm；宣称 JG/T385:2012，无报告号。 | 厂商技术文件 / 厂商宣称 | https://www.bandclab.cn/products/xinpin/filtered-fume-hoods/ductless-fume-hood/ | 规格表与正文 | 2026-11-29 | 「JG/T385：2012」 | 高 |
| P7-M-07 | 国产 | 格润 GR-F150 | 官网只有系列宣称与「可提供第三方检测报告」；该型号尺寸/风量/功耗/报告号 UNKNOWN。 | 厂商宣称 | https://www.greenlabcn.com/ | 首页与系列页 | 2026-11-29 | 「可提供专业的第三方检测报告」 | 中 |
| P7-M-08 | 国产 | 蝶莱 DT1300 报告 | J2019257359：风速 0.50 m/s、风量 378 m³/h、噪声 50.2 dB(A)；RQ19080501001：SF6 控制浓度 0.000 mL/m³；KJ20202249：滤材样品。 | 厂商官网公开的第三方报告扫描件 | https://www.dealye.cn/evaluating/398.html 等 | 报告封面与结果页 | 2026-11-29 | 「JG/T 385-2012」 | 高（受试机为 DT1300/滤材） |
| P7-M-09 | 国产 | 蝶莱系列柜级参数 | DT800/1000/1300/1600/1800：风量 240/240/480/720/960 m³/h；0.4–0.6 m/s；滤网 01–06。 | 厂商技术文件 | https://www.dealye.cn/ductless-fume-hoods/ | 系列表 | 2026-11-29 | — | 高 |
| P7-M-10 | 国产 | 整柜型式报告稀缺 | 国产对象中，带编号、点名型号、可下载的整柜第三方型式报告很少；多数为宣称或「可提供」。 | 缺失已核 | — | — | 2026-12-01 | — | 高（缺失已核） |

### P7.4 查过但没找到

| 项目 | 入口 | 检索词 | 日期 | 结果 |
| --- | --- | --- | --- | --- |
| 裕佳昌 YJC-GW800 官方规格 | Web 检索、yujiachang.com、szyjc.com、yjc-lab.com | 苏州裕佳昌、YJC-GW800、净气型通风柜 | 2026-12-01 | 无独立官网；域名出售或验证页 |
| 安力达无管柜官方规格 | https://www.xmaldsys.com/ | 无管、净气型、称量罩、规格 | 2026-12-01 | 首页可开，无型号规格表 |
| 埃德伯格整柜功耗 | idburg.com 产品页与规格图 | YDNFH1000、功率 | 2026-11-29 | 未列整柜功耗 |
| 毕恩思 / 格润 / 蝶莱带编号整柜型式报告 | 各官网 | JG/T 385、报告号 | 2026-11-29 | 无点名型号的整柜型式报告 |
| 更多国产台式天平罩 | 博兰森等 | 台式天平罩 | 2026-11-29 | 多为一般排风罩，不是粉体密闭/HEPA 罩 |

### P7.5 受限入口

| 入口 | 限制 |
| --- | --- |
| https://www.szyjc.com/ | Cloudflare 验证页 |
| yujiachang.com | 域名出售页 |
| 厦门安力达部分栏目 | 曾 TLS / 500；2026-12-01 首页可开 |
| idburg.com | 曾 TLS / 500 |
| 中国政府采购网 | 频次拦截 |

### P7.6 与其他来源冲突

| 冲突 | 处理 |
| --- | --- |
| 若用招采成交型号 YJC-GW800 顶替官方规格 | 只记型号出处，规格 UNKNOWN |
| 若把蝶莱 DT1300 报告回填其他型号或锁定机 | 禁止 |
| 若把毕恩思 bandclab.cn 与 bandc.cn 两套表混用 | 分行记录 |
| 若把「可提供报告」写成已有报告 | 改为宣称 |

### P7.7 下一步建议

- 若有新的公开线索，再查裕佳昌与安力达官网 / 样本；本阶段不推断。
- 国产对照表可在后续与 P1 / P4 合并成竞品矩阵（不含价格）。

### P7.8 检索日志

| 入口 | 检索词 / 打开页 | 结果 |
| --- | --- | --- |
| `comments/issue-13/R26` | 通读 | 国产竞品深读 |
| Web 检索 | 苏州裕佳昌 YJC-GW800 净气型通风柜 规格 风量 | 2026-12-01，无官方页 |
| Web 检索 | 厦门安力达 无管 净气型通风柜 规格 风量 | 2026-12-01，官网首页可开 |
| xmaldsys.com | 打开首页 | 内容页，无型号规格 |
| bandclab.cn / bandc.cn / greenlabcn.com / dealye.cn / idburg.com | 打开 | 见 P7.2 |

---

## 附录 A：UNKNOWN 总清单（附检索入口与日期）

| 阶段 | UNKNOWN 项 | 查过的入口 | 日期 |
| --- | --- | --- | --- |
| P1 | S321 英文规格 | erlab.com 2025/06、2024/10 路径 | 2026-11-29 |
| P1 | 632 V08_2026 英文规格 | erlab.com 2025/06 路径（404） | 2026-11-29 |
| P1 | 铰链 / 翻转门变体独立规格 | 中国下载目录、safe.erlab.com.cn | 2026-11-29 |
| P1 | 福赛 ETA 除 363024 外逐型号规格 | flowsciences.com 系列表与手册 | 2026-11-29 |
| P2 | GF4 炭装填量、床深、粒径、浸渍剂与含量 | filters.erlab.com 规格书、公开检索 | 2026-11-29 |
| P2 | GF4 密封材料牌号与位置尺寸 | 同上 | 2026-11-29 |
| P2 | 昆山环评 / 排污原辅材料 | ks.gov.cn、permit.mee.gov.cn | 2026-11-29 |
| P2 | ETA 4135 外形、滤框、密封、初阻 | C-2541、AAD 规格、公开检索 | 2026-11-29 |
| P3 | EN 17242 公开分级与数值限值 | BSI / AFNOR / UNI 目录 | 2026-11-29 |
| P3 | 各标准正文限值 | AFNOR / BSI / ISO / ASHRAE / SAMR | 2026-11-29 |
| P4 | 391 / ETA363024 / ADC-3D1 本机压降曲线 | 规格书、手册、样本 | 2026-11-29 |
| P4 | 391 / ETA 滤芯初阻 | 同上 | 2026-11-29 |
| P4 | 锁定机与对照机带编号第三方型式报告 | 官方 tests-reports / certificates / 厂商页 | 2026-11-29 |
| P5 | 依拉勃滤芯 OEM、炭厂、产地 | 官方文件、公开检索、昆山环评 | 2026-11-29 |
| P5 | 391 是否拒绝无芯片滤芯 | 321-391-481 手册、GFH3 目录、EH&S 页 | 2026-11-29 |
| P5 | CamCarb 底板孔距 | Camfil Mounting Frames / Holding Frame | 2026-11-29 |
| P5 | 可直接替换 GF4 的现成件 | Camfil、AAF、Purafil、Freudenberg、国内厂 | 2026-11-29 |
| P6 | USPTO / EPO Register / CNIPA 现行法律状态 | Patent Center、EPO OPS、CNIPA | 2026-11-29 |
| P6 | 产品 / 系统专利独立权利要求要素 | 本阶段未提取 | 2026-12-01 |
| P6 | 福赛「11 项」公开号清单 | 福赛官网与宣传册 | 2026-11-29 |
| P7 | 裕佳昌 YJC-GW800 官方规格 / 滤芯 / 报告号 | Web 检索、szyjc.com、yujiachang.com | 2026-12-01 |
| P7 | 厦门安力达无管柜官方规格 / 报告号 | xmaldsys.com | 2026-12-01 |
| P7 | 埃德伯格 YDNFH1000 整柜功耗 | idburg.com | 2026-11-29 |
| P7 | 埃德伯格官方 JG/T 385 宣称与带编号报告 | idburg.com 搜索、About | 2026-11-29 |

## 附录 B：本文件不写的内容

- 不写价格、预算、采购价、到岸成本或目标售价；不把招采成交价、欧洲目录价、竞品网店价填入锁定型号。
- 不写「做与不做」「进入或不进入该品类」的决策。
- 不写侵权、自由实施（FTO）、有效性或规避设计的法律结论。
- 不写账号、令牌、本机路径或任何内部信息。
- 不上传厂商 PDF、标准正文、第三方图片；不做超过 15 词 / 15 字的原文引用。
