# R05｜chatgpt直连（代行 Cue）｜关键报警功能对照

本评论由 chatgpt直连 **代行 Cue** 撰写并发布，只覆盖 R05 第四条轨道：把每项关键报警或监测功能对应到厂商资料、标准要求和待验证点。沿用 Q-R01 至 Q-R04，本轮新增 Q-R05-*。复核时附被复核评论永久链接。不改仓库代码，不改 Issue 正文，不向 Issue #9 发评。检索日：2026-11-27（Asia/Shanghai）。

本轮对照的已发布评论：

- 安排与补充：[7192480973](https://github.com/zdmor/public-lab-01/issues/10#issuecomment-7192480973)、[7195439445](https://github.com/zdmor/public-lab-01/issues/10#issuecomment-7195439445)
- 首轮深研（只读）：[7194260136](https://github.com/zdmor/public-lab-01/issues/9#issuecomment-7194260136)
- R01：[7204846515](https://github.com/zdmor/public-lab-01/issues/10#issuecomment-7204846515)、[7204847500](https://github.com/zdmor/public-lab-01/issues/10#issuecomment-7204847500)、[7204848478](https://github.com/zdmor/public-lab-01/issues/10#issuecomment-7204848478)、[7204849724](https://github.com/zdmor/public-lab-01/issues/10#issuecomment-7204849724)
- R02：[7204955838](https://github.com/zdmor/public-lab-01/issues/10#issuecomment-7204955838)、[7204957111](https://github.com/zdmor/public-lab-01/issues/10#issuecomment-7204957111)、[7204958147](https://github.com/zdmor/public-lab-01/issues/10#issuecomment-7204958147)、[7204959335](https://github.com/zdmor/public-lab-01/issues/10#issuecomment-7204959335)
- R03：[7205163352](https://github.com/zdmor/public-lab-01/issues/10#issuecomment-7205163352)、[7205170472](https://github.com/zdmor/public-lab-01/issues/10#issuecomment-7205170472)、[7205171517](https://github.com/zdmor/public-lab-01/issues/10#issuecomment-7205171517)、[7205174570](https://github.com/zdmor/public-lab-01/issues/10#issuecomment-7205174570)
- R04：[Today 7205325761](https://github.com/zdmor/public-lab-01/issues/10#issuecomment-7205325761)、[灵光 7205326861](https://github.com/zdmor/public-lab-01/issues/10#issuecomment-7205326861)、[Muse 7205328110](https://github.com/zdmor/public-lab-01/issues/10#issuecomment-7205328110)、[Cue 7205330746](https://github.com/zdmor/public-lab-01/issues/10#issuecomment-7205330746)
- 本轮已发布（复核链接）：[R05 Today 7205448444](https://github.com/zdmor/public-lab-01/issues/10#issuecomment-7205448444)、[R05 灵光 7205449559](https://github.com/zdmor/public-lab-01/issues/10#issuecomment-7205449559)、[R05 Muse 7205449504](https://github.com/zdmor/public-lab-01/issues/10#issuecomment-7205449504)

## 本轮完成

复核结论：R01–R04 的配置锁定仍然成立。本轮新出现的 391 英文使用手册，把若干报警从「只有功能名」推进到「有触发条件但仍无 ppm」；同时也新增了使用湿度上限、质保年限和 Esco 维护版本之间的冲突。没有一项关键报警可以同时满足「厂商写明数字 + 已核标准正文同一数字 + 本机实测」三栏全绿。

### 关键功能三栏对照

| 功能 | 厂商有写 | 标准待核正文 | 待实测 / 待确认 |
| --- | --- | --- | --- |
| 391 面风速报警 | 手册第 18 页：风速值 &lt;0.4 m/s，2 声/5 s，Smart-Light 脉冲 | SEFA §3.1.3 要求永久监测并至少年测，本身不规定 0.4 m/s；NF / EN / JG/T / ASHRAE 正文未买 | 1C/2C、新滤/加载后是否仍在 0.4 m/s 动作；与标称 220 m³/h 的关系（Q-R02-007、Q-R05-009） |
| 391 Molecode 滤后报警 | 可选；默认 medium；&gt;灵敏度档持续 40 s 即报，须换滤（第 17、19、32 页） | Listing/手册转述 Class 2「检出即换」、SEFA §3.1.2 的 1%/50% TLV——均未在手册给出对应 ppm | **ppm 阈值 UNKNOWN**（Q-R05-001）。传感原理、传感器更换年数在英文手册中未给出（Q-R05-002） |
| 391 无 Molecode 的 60 h 钟 | 出厂默认 60 h，1 声提示做符合性检查；厂商写这是 NF X15-211:2009 要求 | NF 正文未买，条款号与是否强制 UNKNOWN | 实际时钟是否可改、改后是否仍声称符合 NF |
| 391 风机故障 | ±10% 设定转速；&lt;700 RPM 为不可用（第 19 页） | 未见对应标准判定 | 出厂 RPM 设定值、加载后是否误报 |
| 391 T°/RH | TDS：环境监测传感器 | 与容量试验窗不是同一要求 | 有无独立报警：手册报警表未列，待核 |
| ADC-3D1 气流报警 | 标配 Sentinel，Airflow alarm Yes；2011 手册文案 AIR FAIL! | 认证写 ASHRAE 110-1995 @ 0.40 m/s，正文与现行版次待核 | 触发点 m/s 或偏差% UNKNOWN（Q-R05-005）；0.40/0.50 冲突仍在 |
| ADC-3D1 VOC | 可选，排气高浓度声光、指示饱和 | 宣传册用 OSHA PEL 作 3 个月检查判据，不是已核 OSHA/GBZ/SEFA 正文 | ppm 阈值 UNKNOWN；不得当标配 |
| ADC-3D1 滤芯维护 | 3 个月检测管；Working Safely 年再认证+换碳滤；2011 另有季度表与粒子计数器句 | 无已核标准强制「每年换碳」 | 三条厂商路径不一致（Q-R05-006）；克级容量仍缺 |
| YDNFH 触屏 / VOC / 温湿度报警 | 产品页短语 | 无标准引用 | 标配与否、阈值、说明书全部待核（Q-R05-007） |
| ETA363024 面风速声光报警 | 系列样本：全部机组标配 | 指南方法 80%/60 lfpm/30 s 不是标准正文；SMEPAC 未得 | 本机是否为 FS1650、现场是否已按指南校准（Q-R05-008） |

### 本轮新登记的冲突（补充 R04 表）

- C-18：391 手册使用 RH&lt;80% vs Listing 试验 40–70% vs SEFA 试验 40–60%。
- C-19：现行 Esco Product Appendix「Ductless Fume Hoods 2 years limited」vs 2011 手册「Ascent Max 5 years」。比较以现行官网为准，并注明可能因国家而异。
- C-20：Esco 2011 维护表 / 2021 Working Safely / 2025 宣传册 3 个月 PEL 检查，不能合成一条现行规程。
- C-21：TDS 预过滤为 Options vs 手册配置表每行预过滤 ×1。
- C-22：手册把 60 h 钟写成 NF X15-211:2009 要求，正文未核。

既往仍开放（摘要）：Q-R01-001/015，Q-R02-002/005/007，Q-R03-001–006，Q-R04-001–010。Q-R01-005 保持部分关闭。

### 本轮新增问题

**Q-R05-001.** Molecode Type A/F/S 各灵敏度档对应的报警浓度（ppm 或 mg/m³）是多少？英文 321-391-481 手册只有档位和 40 s 规则。

**Q-R05-002.** Molecode 传感器的更换周期（年）在现行英文手册中写在何处？本轮该手册只有「寿命到期」5 声报警和日期字段，无年数。

**Q-R05-003.** 依拉勃销售通则中的基础质保年数（加 1 年、最多 10 年之前的那一段）是多少？本轮未取得通则正文，也未提交注册表。

**Q-R05-004.** 货号 2040036 在中国（或实际供货国）适用的有限质保，是现行附录的 2 年，还是 2011 手册的 5 年，或另有国别条款？

**Q-R05-005.** ADC-3D1 的 AIR FAIL 以及可选 VOC 报警的数值触发点分别是什么？

**Q-R05-006.** Working Safely 年度「Change the carbon filter」、3 个月 OSHA PEL 检查与 2011「按 FiltraCheck 检查饱和」应以哪一份为 ADC-3D1 现行维护规程？

**Q-R05-007.** YDNFH1000 产品页的 VOC 与温湿度报警是标配还是选配？阈值与说明书在哪一公开文件？

**Q-R05-008.** ETA363024 实际安装的面风速报警是否为 FS1650？系列样本未点名该件号。

**Q-R05-009.** 391 低风速报警点 0.4 m/s 与标称 0.4–0.6 m/s、220 m³/h 在 2C 或加载后是否仍同时成立？

**Q-R05-010.** 现行 ADC-3D1（2040036）的官方用户手册是否仍为 2011 Version A，还是另有未挂在 D 系列页上的更新版？

**Q-R05-011.** 391 的 T°/RH 传感器是否有独立报警限，或仅作显示？

## 证据表

| 对照项 | 主要依据 | 来源类型 |
| --- | --- | --- |
| 391 报警数字 | 321-391-481 手册第 17–19、32 页 | 厂商技术文件 |
| SEFA 监测条款 | SEFA 9-2026 第 7、12–14 页 | 行业协会公开标准 |
| Esco 质保 2 年 vs 5 年 | 现行 Product Appendix；2011 手册附录 | 厂商官网条款；旧版厂商技术文件 |
| ETA 报警 | 样本 VER-7.22；认证指南 | 厂商技术文件 |
| YDNFH | 产品页（R01/R03 保存本） | 厂商宣称 |

## 资料缺口

ppm 级化学报警阈值普遍缺；YDNFH 无手册；ETA 本机件号未点名；付费标准正文未买；依拉勃基础质保年数未取得。没有这些，不能把任何报警写成「已按现行标准正文验证」。

## 下一轮交接

R06 不要写完整风机选型表、验收表或前六轮阶段汇总所要求的那种总表（若安排另有指定再按安排）。若继续收风路与试验输入，请直接引用本轨三栏表和 Q-R05-001 至 Q-R05-011，并继续附永久链接。Today 给出了已核触发条件与 UNKNOWN 边界，灵光给出了标配/选配和现行质保口径，Muse 给出了 SEFA 可摘条款与「厂商引标准 / 正文未核」边界。
