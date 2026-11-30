## 首轮公开资料深研终稿｜依拉勃（Erlab）与美国福赛 ETA（Flow Sciences）

调研完成时间：2026-11-26 Asia/Shanghai。范围：两家公司可查的产品资料、标准、原材料、专利、规格书与市场信息，并覆盖本 Issue 中与 Erlab / Captair 391 Smart 相关的条目。方法：仅使用公开网页与可直接下载的 PDF，用 curl 保存并用 pdftotext 实读。未联系厂商，未改仓库代码，未向 Issue #10 发评。Esco 与江苏埃德伯格本轮不做全线深研，仅在市场对照必要时提一笔。缺失一律写 UNKNOWN。厂商技术文件、厂商宣称、第三方测试、招采资料、官方标准或公告分开标注，不把营销口号写成第三方或标准保证。

本地证据（规格书 PDF、摘录与 SHA256）保留在执行环境 `/workspace/erlab-fosai-eta-research/`（含 `00_SOURCES.md`、`05_SHA256_MANIFEST.txt`）。本评论为对外交付正文。

### 1. 身份核实（先做）

#### 1.1 依拉勃 = Erlab（已核实）

- 欧洲母公司｜Erlab D.F.S S.A.S（简化股份有限公司）｜法律声明 PDF，制作日期 2020-11-26（文件 CreationDate）｜第 1 页｜总部 Parc d’Affaires des Portes BP 403, 27104 Val de Reuil cedex, France；注册 RCS Evreux；SIRET 667 250 096 000 43；资本 66 万欧元；网站出版总监 / 公司总裁为 Stéphane Hauville；声明亦用于推广集团内 Erlab, Inc.（美国）、Kunshan Erlab DFS Co. Ltd.（中国）、Erlab SL（西班牙）、Erlab Asia Sdn Bhd（马来西亚）｜https://www.erlab.com/wp-content/uploads/2021/02/legal_mentions_en.pdf ｜待验证点：本轮未打开法国登记原件核验 SIRET 扫描件｜来源类型：厂商技术/法律文件
- 中国主体｜昆山依拉勃无管过滤系统有限公司｜中国官网公司页（抓取日 2026-11-26）｜正文｜自称法国依拉勃集团在华全资子公司，2004 年进入中国，地址江苏省昆山市张浦德国工业园区俱进路 886 号；英文名在国际联系页写为 Kunshan Erlab D.F.S Co.,Ltd｜https://www.erlab.com.cn/the-erlab-company/ 与 https://www.erlab.com/en/company/contact-quote-request/ ｜待验证点：股权穿透未打开国家企业信用信息公示系统原页｜来源类型：厂商宣称
- 中国登记信息（第三方汇编）｜同一中文主体｜仪器信息网公司简介页｜工商信息栏｜统一社会信用代码 91320583765136591R；类型有限责任公司（外国法人独资）；成立 2004-09-13；法定代表人 STEPHANE ETIENNE HAUVILLE｜https://www.instrument.com.cn/netshow/sh100776/about.htm ｜待验证点：需以公示系统原页为准｜来源类型：第三方汇编（非官方登记原件）
- 官网｜国际 https://www.erlab.com/ ；中国 https://www.erlab.com.cn/ ｜抓取日 2026-11-26｜—｜两站均在运营，品牌系 Captair、GreenFumeHood、Halo、Chemtrap 等｜上述官网｜待验证点：无｜来源类型：厂商官方网站

#### 1.2 「美国福赛 ETA」= Flow Sciences, Inc. 的 ETA 系列（最高可核查度，非猜测）

本轮按官网、中文经销/企业页、产品型号前缀交叉核对，未把不同公司的资料混用。其他读法未发现同等匹配的「美国福赛 + ETA」实验室防护设备主体。

- 美国主体｜Flow Sciences, Inc.｜官网 Our Story 与页脚（抓取日 2026-11-26）｜正文 / 页脚｜地址 2025 Mercantile Dr, Leland, N.C. 28451；创始人及执行主席 Raymond Ryan｜https://flowsciences.com/our-story/ ｜待验证点：本轮未打开北卡州务卿企业登记原件｜来源类型：厂商官方网站
- 与 ETA 的关系｜ETA 系列｜官方 cutsheet VER 7.22（PDF 元数据 2022-08-22）及官方规格页｜全文｜ETA 是顶置式通风称量/密闭罩（Top Mount / Ventilated Balance Enclosure / Contained Vented Enclosure）的型号前缀，不是依拉勃那类无管道化学通风柜的别名。可配置单层/双层 HEPA 或无滤芯，可接房屋排风或室内循环｜https://flowsciences.com/wp-content/uploads/2023/09/FSI_ETA-Cutsheet_VER-7.22.pdf ；https://flowsciences.com/eta-series-specifications/ ｜待验证点：无｜来源类型：厂商技术文件
- 中国主体｜福赛气流科技（北京）有限公司｜中国站首页（抓取日 2026-11-26）｜首页｜自称 Flow Sciences, Inc.（FSI）在中国的子公司（FSC），位于北京昌平区；官网 https://www.flowsciences.com.cn/ ｜https://www.flowsciences.com.cn/ ｜待验证点：与美国母公司的具体股权链路｜来源类型：厂商宣称
- 中国登记信息（第三方企业库）｜同一中文主体｜企知道等（抓取日 2026-11-26）｜工商信息｜统一社会信用代码 91110114080491590A；成立 2013-11-07；法定代表人雷蒙德 弗兰克.瑞恩；企业类型为港澳台投资、非独资；大股东「福赛气流科技亚洲有限公司」约 55.39%｜https://qiye.qizhidao.com/company/d0a89217bba2bc96e3d0590b522424af.html ｜待验证点：登记类型与「美国全资子公司」表述不完全一致，需公示系统原页与亚洲公司注册地｜来源类型：第三方企业库
- 中文商品名对应｜美国福赛 / 美国福赛流体(FSI) / FLOW SCIENCES，型号 ETA、ETA-AAC｜仪器信息网等商品页｜标题与参数｜将「福赛 ETA」明确对应 Flow Sciences 负压天平称量罩｜例：https://www.instrument.com.cn/show/C435690.html ｜待验证点：经销商参数不可直接当成厂规｜来源类型：经销商/商业网站
- 不要混用的产品线｜SAF T FLOW 通风柜｜官方 cutsheet VER 7.22｜全文｜这是 Flow Sciences 另一条低风量排风通风柜产品，经销商常称「三证合一」，不可与 ETA 称量罩当成同一型号｜https://flowsciences.com/wp-content/uploads/2023/10/FSI_Fume-Hood-Cutsheet_VER-7.22.pdf ｜待验证点：无｜来源类型：厂商技术文件

### 2. 依拉勃产品线与规格书（已下载实读）

中国下载页 https://www.erlab.com.cn/downloads/ 列出开普泰 Smart 多型号的使用手册、安装说明等，但页面 HTML 无 PDF 直链，条目指向 `feedback4.php` 填表索取。本轮未取得使用手册与维护手册正文。国际官网 2025/06 路径下的 NewSmart 规格书可直接下载。

已保存并实读的官方或官方托管 PDF（哈希见本地 `05_SHA256_MANIFEST.txt`）包括：

- 通风柜：Captair Smart 321、391、392、481、483、633、714
- 储药柜：632B、834、1634
- 其他：Chemtrap H402 / V201；Bio 321 / 391；Flow 483；Halo 2021/2022 规格书；GreenFumeHood 2021 美国目录
- Chemical Listing 2021 第 10 版及一份 digital 版本

未直接下载到的：Captair 632（通风柜，与 632B 储药柜不同）在 `technical_datasheet_newsmart_632_EN.pdf` 返回 404。中国产品页仍列出 632 / S321 及铰链门变体。

#### 2.1 Captair 391 Smart（本 Issue 指定型号）

- 型号｜Captair 391 Smart，ductless filtering fume hoods｜文件标题 V08_2026_Technical_Datasheet_NewSmart_391_EN.indd；PDF 生成时间 2026-02-12 19:38:58 CST（Asia/Shanghai）；4 页｜产品规格表与图纸｜风量 220 m³/h；面风速 0.4–0.6 m/s；电源 110–230 V / 50–60 Hz；功耗 65 W；1 根可配置过滤柱（液体、粉末或两者，如 2C、1P 2C、2C 1P）；视窗为长圆形开口（Oblong）；LED 照明 >650 lux；高度随过滤柱为 1110–1445 mm，顶部还需预留 150 mm 以便换滤芯｜https://www.erlab.com/wp-content/uploads/2025/06/technical_datasheet_newsmart_391_EN.pdf ｜待验证点：中国在售机是否与此 V08_2026 英文规格完全同配置｜来源类型：厂商技术文件
- 外形尺寸｜同上规格书图纸 vs 中国产品页｜规格书第 1 页图纸；中国产品页（抓取日 2026-11-26）｜规格书标示宽度约 1013 mm，深度相关尺寸 607/621 mm；中国页写 391 为 1005 × 620 × 1110/1285 mm，二者不完全一致｜规格书同上；https://www.erlab.com.cn/ductless-fume-hood/ ｜待验证点：以订单配置和中文规格书为准｜来源类型：厂商技术文件 / 厂商宣称
- 台架选配｜Benchcap（固定）或 Mobicap（移动）｜391 规格书｜台架示意图及选配表｜水电气管口仅与 Trespa 台面及固定台兼容｜同上规格书｜待验证点：选配清单是否随地区变化｜来源类型：厂商技术文件

#### 2.2 同系列关键规格（便于对照，均来自已下载官方规格书，非第三方保证）

- Captair 481 Smart｜2025/06 英文规格书｜规格表｜同为无管道过滤通风柜，规格书可公开下载｜https://www.erlab.com/wp-content/uploads/2025/06/technical_datasheet_newsmart_481_en.pdf ｜待验证点：与 391 的风量/功耗差异以各文件规格表为准，此处不转抄未再逐行核对的全部数字｜来源类型：厂商技术文件
- Captair 632B Midcap｜文件标记 Captair_Smart_632B_V.02_Wifi_2024_10｜规格表末｜储药柜而非 632 通风柜；文内写 Technical data are not contractual｜https://www.erlab.com/wp-content/uploads/2025/06/technical_datasheet_newsmart_632B_EN.pdf ｜待验证点：无｜来源类型：厂商技术文件
- Chemtrap H402｜2025/06 规格书｜规格表｜独立过滤模块，用于防火/药品柜；风量 60 m³/h / 35 CFM；功耗 20 W；标准写 EN 1822:1998（HEPA H14）、EU Marking、EN 61010｜https://www.erlab.com/wp-content/uploads/2025/06/technical_datasheet_newsmart_Chemtrap_H_EN.pdf ｜待验证点：无｜来源类型：厂商技术文件
- Halo（实验室级天花净化）｜2021 规格书｜规格表｜Halo C 风量 220 m³/h，Halo P 300 m³/h；功耗 50 W；80–240 VAC 50/60 Hz；宣称按 NF X15-211:2009 测试过滤性能，并引 EN 1822:1998｜https://info.erlab.com/hubfs/Jesse%20Files/2021_Technical_datasheet_Halo.pdf ｜待验证点：是否仍为当前出货版本（另存 2022 规格书）｜来源类型：厂商技术文件

### 3. 依拉勃原材料与滤芯

- 柜体｜Captair 391 Smart｜V08_2026 规格书｜结构行｜耐腐蚀电镀锌钢，抗酸聚合物涂层。粉末涂料牌号 UNKNOWN｜391 规格书链接见上｜待验证点：涂层体系与膜厚｜来源类型：厂商技术文件
- 视窗/侧板｜同上｜同上｜侧板与前板行｜耐化学亚克力（chemical resistant acrylic）；可选透明背板｜同上｜待验证点：板厚未在已摘规格表中写明，UNKNOWN｜来源类型：厂商技术文件
- 台面｜同上｜同上｜Work surfaces with built-in spill tray｜可选钢化玻璃（留液 6 L）、Trespa Top LabPLUS（留液 6 L）、304L 不锈钢（留液 14 L）｜同上｜待验证点：标准供货台面是哪一种｜来源类型：厂商技术文件
- 气体滤芯｜AS：有机蒸气；BE+：酸+有机；Chemical Listing 还列 F、K｜391 规格书过滤表；Chemical Listing 2021 第 10 版约第 5–7 页分类表｜滤芯类型与适用｜活性炭原料产地、牌号、浸渍配方 UNKNOWN。Listing 提到 ASTM 涉及作为滤芯原料的碳，但未给出具体牌号｜https://info.erlab.com/hubfs/Gail/New%20Assets/Captair%20Chemical%20Listings%20Book%202021.pdf ｜待验证点：向厂商索取滤芯物料数据表｜来源类型：厂商技术文件
- 颗粒滤芯｜HEPA H14，99.995%（>0.1 μm）；标准栏还列 ULPA U16｜391 规格书｜过滤与 Safety standards 行｜ULPA U16 是否为 391 标配 UNKNOWN｜同上规格书｜待验证点：出厂默认滤芯组合｜来源类型：厂商技术文件
- 风机｜391 规格书｜全文｜未写风机品牌与叶轮材料｜—｜待验证点：品牌、轴承、可更换性｜来源类型：缺失（UNKNOWN）

### 4. 化学品清单与监测报警（对应 Issue 中 Today 相关条目）

- 化学品清单｜Chemical Listing，2021 英文第 10 版｜手册封面与第 2–5 页｜宣称依 AFNOR NF X15-211:2009 编写，随每台无管道过滤通风柜提供；吸附容量仅适用于依拉勃模块化过滤柱；391 规格书称 Approved Products Guide 覆盖 700 种以上化学品｜https://info.erlab.com/hubfs/Gail/New%20Assets/Captair%20Chemical%20Listings%20Book%202021.pdf ｜待验证点：2026 年出货是否仍用第 10 版，是否另有中文现行版｜来源类型：厂商技术文件
- 测试条件（手册）｜NF X15-211:2009 框架下的厂商说明｜Listing 约第 5–8 页｜VOC 滤芯须用环己烷与异丙醇连续两项测试；酸蒸气用盐酸；遏制测试用 SF6 示踪｜同上 PDF｜待验证点：独立实验室是否按同一协议复现，报告编号 UNKNOWN｜来源类型：厂商技术文件（不是已核验的第三方报告）
- Class 2 限制｜同上手册｜约第 7 页附近｜柜内取用量不得超过滤芯吸附容量的 1/8｜同上｜待验证点：与实际工艺的对应需按清单和 ESP 评估单看｜来源类型：厂商技术文件
- 厂商示例数据｜Captair Smart 714 + Class 1 BE+｜Listing 第 10 页｜异丙醇 2480 g、环己烷 3544 g、HCl 37% 8812 g。这是厂商手册中的演示数据，不是带认可范围的独立检测报告｜同上｜待验证点：不可外推为 391 或任意滤芯的商业保证｜来源类型：厂商宣称/厂商试验数据
- 监测与报警（391 标配，规格书）｜Smart technology｜V08_2026 规格书｜Smart / Anemometer 等行｜灯光与声音提示运行时间、面风速、过滤故障自动报警、通风设置、风机故障；带风速计与温度/湿度传感器｜391 规格书｜待验证点：过滤故障与风机故障的具体阈值数字，除面风速范围 0.4–0.6 m/s 外规格书未给出，UNKNOWN｜来源类型：厂商技术文件
- 可选传感器｜Molecode Type A（酸）、Type F（甲醛）、Type S（溶剂）｜同上选配表｜Options｜传感原理与报警浓度阈值 UNKNOWN｜同上｜待验证点：说明书｜来源类型：厂商技术文件
- eGuard 远程监控｜中国无管道通风柜产品页｜抓取日 2026-11-26｜产品说明｜宣称联网后可通过应用接收报警与使用统计。本轮未实读 App 商店页或用户手册｜https://www.erlab.com.cn/ductless-fume-hood/ ｜待验证点：功能范围与数据存储地点｜来源类型：厂商宣称

### 5. 依拉勃标准与检测报告

- 391 英文规格书写明的标准｜AFNOR NF X15-211:2009；EN 17242:2025；BS 7989:2001；EN 1822:1998（HEPA H14 与 ULPA U16）；EU Marking｜V08_2026 规格书｜Safety standards 行｜这是厂商声明符合，不是本轮已核对标准正文后的条款级结论｜https://www.erlab.com/wp-content/uploads/2025/06/technical_datasheet_newsmart_391_EN.pdf ｜待验证点：取得标准正文后逐条对照试验条件与判定｜来源类型：厂商技术文件
- 中国官网额外宣称｜JG/T 385-2012、SEFA 9、ANSI Z9.5 / ASHRAE 110:1995｜公司页与检测报告页（抓取日 2026-11-26）｜正文｜这些编号未出现在已实读的 391 英文 2026 规格书正文中，应视为厂商宣称，需另证｜https://www.erlab.com.cn/the-erlab-company/ ；https://www.erlab.com.cn/tests-reports/ ｜待验证点：针对 391 的证书/报告是否真正引用上述标准版本｜来源类型：厂商宣称
- 检测报告页对 NF X15-211 的说明｜面风速、过滤效率、泄露浓度、化学品清单｜https://www.erlab.com.cn/tests-reports/ ｜正文｜写固定前开口任意点面风速须在 0.4–0.6 m/s，且须连续监测通风。点名 Intertek、Airflux Concept、同济大学等，但本轮在该页及证书页 https://www.erlab.com.cn/certificates/ 未找到可下载、带报告编号和工况的独立检测 PDF｜—｜待验证点：索取带编号的报告并核对机构认可范围｜来源类型：厂商宣称（机构名单未经本轮报告原件核验）
- 标准全文获取状态｜JG/T 385-2012、NF X15-211、EN 17242:2025、ANSI/ASHRAE 110｜公开目录页｜—｜均为付费/受控标准，本轮只记录目录，未购正文，故不能填写条款级判定表｜JG/T：https://std.samr.gov.cn/hb/search/stdHBDetailed?id=8B1827F1B149BB19E05397BE0A0AB44A ；NF：https://www.boutique.afnor.org/en-gb/standard/nf-x15211/laboratory-equipment-recirculatory-filtration-fume-cupboard-general-classif/fa150779/33173 ；EN 17242：https://store.uni.com/en/en-17242-2025 ；ASHRAE 110：https://webstore.ansi.org/standards/ashrae/ansiashrae1102016r2025 ｜待验证点：购买或合法取得正文后补条款表｜来源类型：官方标准或公告（仅目录）

### 6. 依拉勃专利

官方对照页：https://www.erlab.com/patents 。该页把专利映射到 Captair Pyramid、滤芯、GreenFumeHood / Flex / Smart、Halo 等，属厂商对照宣称。本轮已打开 Google Patents 核验下列公开号的标题、登记权利人与页面所示状态。Google Patents 不替代 USPTO/CNIPA 登记原档。已核美国专利的登记权利人为 FIPAK Research and Development Co（Rowley, MA），发明人多为 Hauville 家族，授权文件上不是 Erlab D.F.S S.A.S。FIPAK 与 Erlab 的公司登记关系待另证（地址同在 Rowley，与 Erlab, Inc. 同城）。

- US7469977B2｜Mobile isolation glove box with disposable enclosure for investigations｜发明人 François P. Hauville；权利人 FIPAK｜Google Patents 显示 Expired - Lifetime｜厂商页对应 Captair Pyramid｜https://patents.google.com/patent/US7469977B2/en ｜待验证点：USPTO 当前法律状态再确认｜来源类型：官方专利库（经 Google Patents）
- US7563301B2｜Air filter with partial-depth, open-cell stabilizer to reduce detrimental shifting and settling of granular filter materials within the filter｜FIPAK；发明人 François Hauville｜Google Patents 显示 Active，调整到期约 2027-09-05。同族提示中国申请号 CN200710305171.5｜厂商页对应 F/MF/GF/T 等滤芯，并列中国号 ZL2007103051（位数短于常规授权号，疑为截断）｜https://patents.google.com/patent/US7563301B2/en ｜待验证点：中国授权号全文及 CNIPA 法律状态 UNKNOWN｜来源类型：官方专利库 / 厂商对照页
- US7766732B2｜Ductless fumehood system｜FIPAK；发明人 François P. Hauville｜Google Patents 显示 Expired - Fee Related，2022-08-03 因未缴年费失效｜厂商页将其与 US8715046、ZL200780023483.5 一起对应 GreenFumeHood 与 Captair Flex/Smart｜https://patents.google.com/patent/US7766732B2/en ｜待验证点：勿把已失效专利当成当前排他权；中国 ZL200780023483.5 待 CNIPA 独立核验｜来源类型：官方专利库 / 厂商对照页
- USD741463S1｜Air treatment device（外观）｜FIPAK；发明人 Stephan Hauville、Antoine Hauville｜Google Patents 显示 Active，预计到期约 2029-10-20｜厂商页对应 Halo｜https://patents.google.com/patent/USD741463S1/en ｜待验证点：无｜来源类型：官方专利库
- 厂商页还列、本轮未逐件打开状态页的美国/欧洲号｜US D485,366、US 8,715,046、US 8,152,899、US 9,108,141、US 9,114,338、US 8,986,427、EP 1930062、EP 2346594｜https://www.erlab.com/patents ｜标题、权利人、法律状态本轮 UNKNOWN（未在本评论写成已核）｜待验证点：USPTO / EPO 逐件核验｜来源类型：厂商对照页（未独立读全文法律状态）

不要把专利实验值或已失效专利当作产品商业保证。

### 7. 依拉勃市场信息

两家均无官方公开价目。询价平台标价不等于成交价。

- 五邑大学「有机高分子先进功能材料及其应用实验室通风系统设备采购项目」｜结果日期 2024-08-06｜项目编号 M4400000707524710001｜公告表：中标人广东汇绿实验室设备科技有限公司，总成交 2,880,000.00 元；其中「无管道通风柜」品牌依拉勃，2 套，单价 81,821.23 元，总价 163,642.46 元。第三方汇编页标题写「632 SMART」，但所转载公告表格的规格栏为「详见三、分项报价表」，本轮未独立打开该附件，故型号 632 SMART 仍待核｜https://www.antpedia.com/instrument/17872/price/131562.html ｜待验证点：打开分项报价表或政府采购网/高校招标中心原始公告 PDF｜来源类型：招采资料（经第三方转载，关键字段可追溯至项目编号）
- 山西医药学院预防医学实验教学设备采购项目｜公告发布 2025-12-29｜项目编号 1499002025AGK04133｜「无管道净气型通风柜」中标为苏州裕佳昌 YJC-GW800，4 台，单价 24,400 元。不是依拉勃，也不是福赛，仅作同品类市场对照｜https://www.sxum.edu.cn/info/1011/23397.htm ｜待验证点：无｜来源类型：招采资料（采购人公告）
- 商业询价｜Captair 391 Smart｜仪器信息网等｜常见标价区间 5–10 万元人民币，属询价/面议，不是成交｜例：https://www.instrument.com.cn/show/C473529.html ｜待验证点：含滤芯、安装、验收条件均 UNKNOWN｜来源类型：经销商宣称
- 中国市场存在｜昆山生产/销售主体 + 北京、广州、成都、青岛等联络处，见中国官网询价/公司页｜抓取日 2026-11-26｜—｜有持续中文官网与下载/证书栏目，可确认中国市场存在｜https://www.erlab.com.cn/ ｜待验证点：份额等营销表述无法从公开财报核验｜来源类型：厂商宣称

中国政府采购网本轮检索未直接打开一份可下载的依拉勃原始中标公告 HTML/PDF。

### 8. 美国福赛 ETA：产品线、规格书与原材料

官方标准产品页：https://flowsciences.com/standard-products/ 。除 ETA / Top Mount 外，还有 Nitrogenema、Hybrid Isolator、Glovebox / LFBC、Analytical Process Isolator、Drysolator、LEV III、Chemical Fume Hoods（SAF T FLOW）、Vented Balance Enclosure 等。中国站另列 EC/EG/EH 手套箱与 ETA-BIBO。

- 系列 cutsheet｜TOP MOUNT ENCLOSURE，VER 7.22｜PDF 元数据 2022-08-22，2 页｜可配置单层 HEPA、双层 HEPA 或无滤芯；宣称层流有助于称量稳定、风机振动不传到工作面；标准尺寸 2/3/4/5/6/8 英尺，可定制；酚醛树脂台面带导流边；透明亚克力壁板；可选白光或琥珀 LED；标配面风速声光报警；称可用于 USP 795/800 相关应用场景（这是应用说明，不是本轮见到的产品认证证书）｜https://flowsciences.com/wp-content/uploads/2023/09/FSI_ETA-Cutsheet_VER-7.22.pdf ｜待验证点：具体子型号的出厂配置｜来源类型：厂商技术文件
- 第三方粉末测试宣称｜同上 cutsheet 第 2 页｜正文及脚注｜称第三方替代粉末测试暴露水平低于 1 μg/m³，取决于工艺与药量；脚注写 containment 取决于 SOP。报告机构、报告编号、工况 UNKNOWN｜同上 PDF｜待验证点：索取完整第三方报告｜来源类型：厂商宣称（引用第三方，但报告原件未取得）
- 官方尺寸与风量表｜标准 ETA 系列｜https://flowsciences.com/eta-series-specifications/ （抓取日 2026-11-26）｜多表｜型号包括 ETA242424、ETA243024、ETA362424、ETA363024、ETA482424、ETA483024、ETA602427、ETA603027、ETA722427、ETA723027、ETA963027 等。风机类型 REGULAR / MESH / NONE，滤芯 SINGLE / DUAL / NONE，排风 HOUSE 或 RECIRCULATING。例：ETA242424 Regular / Single，外形 23.75 × 24.00 × 42.56 英寸；HOUSE 排风在 100 FPM 为 220 CFM，在 0.5 m/s 为 371 m³/h｜同上页｜待验证点：表中个别行（如 ETA363024 MESH SINGLE 外宽写成 35.00 英寸）是否为笔误｜来源类型：厂商技术文件
- 子型号规格书 ETA603027AAD｜Contained Vented Enclosure 技术规格，5 页，约 2021-04-02｜全文每页标有 “Confidential – Flow Sciences Design”，但文件位于官方网站公开 URL，本轮按已公开发布文件引用，且仅适用于该子型号，不能当成全部 ETA 的通用保证｜https://flowsciences.com/wp-content/uploads/2021/04/Final-Specification-for-ETA603027AAD.pdf ｜待验证点：该文件是否仍为当前出货配置｜来源类型：厂商技术文件（公开 URL，文本有机密标记）

ETA603027AAD 已实读要点（均出自该规格书，不是经销商页）：

- 用途｜提供人员与环境保护，不提供产品保护；称为 Class I Contained Vented Enclosures，可管道或无管道｜第 1 页｜Suitable for OEB Levels 1-3｜同上 PDF｜待验证点：经销商常见 OEB5 说法与此文件不一致，不能采用经销商更高分级｜来源类型：厂商技术文件
- 外形 / 内腔｜外 59.75 × 30.00 × 46.93 英寸；内 58.00 × 24.81 × 26.90 英寸｜第 1 页｜—｜同上｜待验证点：无｜来源类型：厂商技术文件
- 材料｜视窗与侧板：透明 0.375 英寸亚克力；后板：白色 0.375 英寸亚克力；台面：黑色 1 英寸酚醛树脂，内凹至 0.5 英寸；导流/静压箱：白色 0.375 英寸亚克力后导流板，透明上板｜第 1–2 页｜—｜同上｜待验证点：亚克力与酚醛的具体牌号 UNKNOWN｜来源类型：厂商技术文件
- HEPA｜顶部风机滤芯模块；HEPA 99.995% at mpps；4 英寸滤芯；可选 bag-out｜第 2–3 页｜替换滤芯件号 4155（需 2 只）｜同上｜待验证点：滤芯品牌在该文件中未写。仪器信息网等经销商所称 AAF 或 Camfil 未出现在此官方规格书，记为经销商宣称、未核｜来源类型：厂商技术文件
- 可选活性炭滤芯｜件号 AFC241408A/B/C/D｜第 4 页｜粉末涂料碳钢框，内含 8 个 ABS 罐；介质为椰壳活性炭（有机）或浸渍椰壳活性炭（酸、胺、醛）｜同上｜待验证点：与 HEPA 如何叠放、阻力与寿命｜来源类型：厂商技术文件
- 风机｜镀锌钢叶轮，玻璃钢外罩，直径 9.8 英寸；最大风量下 50–55 dB @ 3 英尺｜第 2 页｜电气：120 VAC 50/60 Hz；单台 270 W / 2.25 A；该配置合计两台 540 W｜同上｜待验证点：经销商所称「德国 EBM」未出现在此文件，记为经销商宣称、未核｜来源类型：厂商技术文件
- 面风速与风量｜建议 75 LFPM ±5（0.38 m/s），范围 60–100 LFPM（0.30–0.50 m/s）｜第 2 页｜100 LFPM 时：接房屋排风 579 CFM，室内循环 504 CFM｜同上｜待验证点：与系列规格页同一型号行是否完全一致｜来源类型：厂商技术文件
- 报警｜标配 FS1650 面风速报警，集成于左侧风机壳体；绿灯表示名义密闭风速，红灯+声音为低风速；带干接点｜第 2–3 页｜0.2 A｜同上｜待验证点：出厂报警设定点具体数值｜来源类型：厂商技术文件

### 9. 福赛标准、检测与专利

- ETA cutsheet 本身｜未列出 ASHRAE 110、UL 1805、EN 14175 的证书编号｜VER 7.22｜全文｜经销商页上的「三证合一」多指向通风柜产品而非 ETA 称量罩，不可自动套用｜cutsheet 链接见上｜待验证点：是否存在针对具体 ETA 型号的 ASHRAE/SMEPAC 公开报告｜来源类型：厂商技术文件（未记载）与经销商宣称（未核）
- SAF T FLOW 通风柜 cutsheet｜VER 7.22｜全文｜宣称 ASHRAE 110 遏制性能，属另一产品线｜https://flowsciences.com/wp-content/uploads/2023/10/FSI_Fume-Hood-Cutsheet_VER-7.22.pdf ｜待验证点：证书/报告编号｜来源类型：厂商技术文件
- ISO 9001:2015｜Our Story 页｜正文｜生产质量体系宣称｜https://flowsciences.com/our-story/ ｜待验证点：证书编号与覆盖场所｜来源类型：厂商宣称
- 中国站一篇关于 SMEPAC / ASHRAE-110 / 替代粉末的介绍文｜页面引用了外部 CDN PDF｜抓取日 2026-11-26｜本轮下载该 PDF 返回 403，未能实读｜https://www.flowsciences.com.cn/ ｜待验证点：报告是否针对 ETA 某型号、机构与编号｜来源类型：厂商宣称（原件未取得）

专利方面，官方 Pilot Plant 册子称持有 11 项美国专利，但未随文列出 11 个公开号：https://flowsciences.com/wp-content/uploads/2020/12/FlowSciences-PilotPlantBooklet.pdf 。本轮已核：

- US6659857B2｜Turbulence-free laboratory safety enclosure｜Flow Sciences, Inc.；发明人 Raymond F. Ryan、Alexy Y. Kolesnikov｜Google Patents 显示 Expired - Lifetime，预计到期 2022-07-11｜https://patents.google.com/patent/US6659857B2/en ｜待验证点：与现行 ETA 结构的权利要求对应关系｜来源类型：官方专利库
- US6896712B2｜Lateral-flow biohazard safety enclosure｜Flow Sciences, Inc.；发明人 Raymond F. Ryan、John H. McNally｜Google Patents 显示 Expired - Fee Related，2017-05-24 因未缴年费失效｜该专利对应 LFBC 侧向流，不要直接等同 ETA 系列｜https://patents.google.com/patent/US6896712B2/en ｜待验证点：无｜来源类型：官方专利库
- 文献中常与同一家族一起出现的 US6871170、US7217183｜Turbulence-free laboratory safety enclosure 家族｜本轮未逐件打开法律状态页，状态 UNKNOWN，不写成已核｜待验证点：USPTO 状态｜来源类型：专利索引（未独立读状态页）

其余所谓 11 项中的公开号清单 UNKNOWN，不要编造。

### 10. 福赛市场信息

- 官方公开价目｜无｜—｜—｜UNKNOWN｜待验证点：询价或招采附件｜来源类型：缺失
- 经销商询价｜福赛 ETA / ETA-AAC 负压罩｜仪器信息网等｜可见 5–10 万元或面议，不是成交价；经销商还写 OEB3–OEB5、SafeBridge、EBM、Camfil 等，均未在已读官方 ETA 规格书中出现｜https://www.instrument.com.cn/show/C435690.html ；https://www.instrument.com.cn/show/C662660.html ｜待验证点：不得把经销商参数写入招标技术规格除非官方确认｜来源类型：经销商宣称
- 公开招采成交｜本轮未取得明确写明品牌为福赛/Flow Sciences、型号为 ETA 且带单价的官方中标公告原件｜—｜UNKNOWN｜待验证点：中国政府采购网、省级平台、药企招标再检索｜来源类型：缺失
- 中国市场存在｜福赛气流科技（北京）有限公司与 https://www.flowsciences.com.cn/ 存在；历史行业论坛资料亦将其与依拉勃并列参展｜可确认有中国销售与服务窗口｜待验证点：授权经销商官方名单｜来源类型：厂商宣称 / 历史公开会议资料

### 11. 对照结论与主要缺口

两家都是可核实的实验室防护设备供应商，但不是同一类设备：依拉勃主打无管道净气型通风柜（化学蒸气过滤循环）；美国福赛 ETA 是顶置负压称量/密闭罩，主打粉末防护与称量稳定，可循环或接房屋排风，并可加选活性炭。不宜用 391 的 NF X15-211 指标直接对标 ETA 的 OEB/替代粉末指标。

本 Issue 相关条目进展（截至 2026-11-26 Asia/Shanghai，仅 Erlab/福赛范围；不在此勾选 Issue 任务框，也不改仓库）：

- 已完成：391 规格书实读；Chemical Listing 2021 第 10 版实读；391 监测项目按规格书记录；ETA 官方 cutsheet、系列尺寸风量表、ETA603027AAD 材料与电气规格实读
- 未完成：依拉勃使用/维护手册直链 PDF；带型号与报告编号的第三方检测报告；JG/T、NF、EN、ASHRAE 标准正文条款表
- 主要 UNKNOWN：依拉勃滤芯炭牌号与压降；Molecode 报警阈值；中国专利授权号全文与 CNIPA 状态；福赛 11 项专利完整清单；福赛 ETA 官方成交价；福赛中国主体与美国母公司的股权链路；五邑大学分项报价表中的准确型号

未向本 Issue 以外的仓库位置发帖，未改代码。
