# DSAINet 当前研究认识

## 当前研究判断

**后续 001 开发和论文对标都从八名来源的提示后四秒任务出发。两枚种子只排复核顺序，五枚完整配对才作同条件对标。原生 B0 有参照价值，暂缓 R14 和新候选。** [V5.1 协议判决](v51_protocol_reliability_20261230/RESULT_ANALYSIS.md)已按[原合同判读](dsainet-protocol-reliability-r1_decision.yaml)。[交互对照](v51_protocol_reliability_20261230/PROTOCOL.html) · [逐案回顾](v51_protocol_reliability_20261230/HISTORICAL_REVIEW.md) · [结果外审及限制](v51_protocol_reliability_20261230/result_review/DISPOSITION.md)

| 改变判断的证据 | 科研处置 |
|---|---|
| 六项旧结构相对同期原生的增量，旧五人九折预报后三枚的平均绝对误差 2.223 点，同条件前两枚 0.457，预测零增益 1.715。D204C 从 +2.652 变成 −1.762 | 五人设置仅作来源较少、整人选模的压力条件。十种重叠分割没有合格正例，D170 还出现一次强负误放。不能用两枚永久淘汰，正例召回未证 |
| TA 五枚 B0 60.139%、EEGNet 60.266%、CTNet 59.780%。B0 在旧五人条件四枚对 EEGNet 落后 4.051 点，换到 TA 只低 0.127 | 未触发放弃宿主的条件。准确率接近不足以证明等效。B0 参数约为轻量端口的 22 倍，NLL 1.482 对 1.208，真类概率低于 1% 的次数 2,906 对 1,338 |
| 同一拟合改用 TN，B0 对 CTNet 从 +0.359 到 −1.142。前两枚同臂配对，加入重组使 CTNet 低 2.305 点，B0 高 0.492 | 只支持既定配方下的整法比较。关键结论必须并列 TN。要声称跨配方优势，先在正式计划加入全臂同预算无重组对照，不事后替任何一方挑高分 |
| [231 条前史](v51_protocol_reliability_20261230/HISTORICAL_AUDIT.csv)中 91 条涉及五人九折，16 次双库开发未过均有 PN 的单独理由。单长支 D213 主口径 +0.035，TN +1.049，参数少 38.34%，主要乘加仅少 5.49% | 保留旧判，限定外推范围。D213 作为复杂度参照。U 只在后端是否值得的问题上优先考虑，PN 的反例不消失。不批量重跑 |

### R14 在原条件内的结论

**停止以完整 R14 领先作为论文核心。保留 001 卷积前分配的局部证据，以及 PN 单试次空间校正在另一骨干上的收益。** 面向 BNCI2014001（001）与 PhysioNet MI（PN）的离线四分类，测试时无需目标被试校准。完整方法相对原生的收益已在两批初始化中重现。五种子强对手比较在旧五人 001 失利，PN 上给 CTNet 加同样校正后，完整 R14 的剩余增益未满足个人保护要求。两库、五个种子都已用于开发。下表 001 均为五人拟合，R14 没有在新八来源目标上实测。判决查[证据索引](EVIDENCE_INDEX.yaml)所指原件，主张查[台账](CLAIM_LEDGER.yaml)，运行查 [State](STATE.yaml)。

[实现](../../../../src/models/ai4s/dsainet/reflection_coupled_patch.py)先用源侧参考和当前试次的二阶矩校正，再用同一组空间核读取原导联顺序与左右重排后的信号。两向响应的半和、半差分别接受时间卷积，合成后才进入第二次非线性和池化，沿用单一后端。两向指空间顺序，时间轴始终向前。

| 完整 R14 减同期对手，准确率百分点 | 001 | PN | 对论文取舍的意义 |
|---|---:|---:|---|
| [原生 B0，种子 0、1](v5_signal_20261226/r14/RESULT_ANALYSIS.md) | +1.852 | +2.572 | [初筛](dsainet-reflection-coupled-patch-r1_decision.yaml)为 SCREEN_POSITIVE |
| [原生 B0，种子 2、3](v5_signal_20261226/replicate1/RESULT_ANALYSIS.md) | +3.154 | +2.881 | 两库整法增益重现 |
| 同校正的等参数分向卷积，种子 2、3 | +2.855 | +0.181 | 001 支持联合编码增量。PN 一枚反向、两对组内均退，[整轮](dsainet-reflection-coupled-patch-r2_decision.yaml)为 NO_SIGNAL / CONTROL_NOT_CLEARED |
| [普通早期混合 K，种子 2、3](v5_early_mixing_k_20261229/RESULT_ANALYSIS.md) | **+3.193** | 未测 | 保留 001 前置分配这一组约束。K 对同期 B0 为 −0.039，不能代替完整法 |
| [EEGNet，0 至 4](v5_strong_baselines_20261230/analysis/TABLES.md) | −1.354 | +5.410 | PN 五枚同向，89 人改善。001 只有一枚为正，4 人均退至少 5 点，其中 1 人退至少 10 点 |
| [CTNet，0 至 4](v5_strong_baselines_20261230/analysis/TABLES.md) | −2.145 | +3.577 | PN 五枚同向，85 人改善。001 只有一枚为正，3 人均退至少 5 点 |
| [同配方 CTNet，CTM，0 至 4](v5_pn_correction_transfer_20261230/analysis/TABLES.md) | 未测 | +3.370 | 80 人改善，5 人平均退至少 5 点。未校正对手，达到要求 |
| 同配方且同校正 CTNet，CTMF，0 至 4 | 未测 | +0.683 | 未达 1 点，2 人至少三个种子各退 10 点 |
| 原配方且同校正 CTNet，CTF，0 至 4 | 未测 | +1.234 | 1 人至少三个种子各退 10 点，亦出现在 CTMF 的两人中 |
| [去掉整套校正](v5_spatial_roles_20261228/01_raw_real/RESULT_ANALYSIS.md)，种子 2、3 | +0.704 | +1.912 | 仅 PN 支持保留校正。001 两枚反号 |
| [校正不变、第二向错配](v5_spatial_roles_20261228/02_fixed_reference/RESULT_ANALYSIS.md)，种子 2、3 | +0.550 | +0.750 | 两库均未确立同名电极读入的必要性 |

**原条件内的开发结论。** 同一前端在两库分别训练，均提高了相对本地原生的平均准确率。001 有理由在压缩前联合编码中保留卷积输入端的共同与差异分配，PN 的主要依据是保留空间校正。[空间拆分](v5_spatial_roles_20261228/RESULT_ANALYSIS.md)中完整法是对照，表中统一用完整法减变体。[无校正](dsainet-coupled-without-correction-r1_decision.yaml)和[错配读入](dsainet-coupled-reindexed-readout-r1_decision.yaml)两个变体均为 NO_SIGNAL / STOP_INSTANCE。[K 专项](v5_early_mixing_k_20261229/RESULT_ANALYSIS.md)、复现和两次空间拆分中重合的完整臂和原生预测，[只计一次](../../../_work/independent_topics_20261229/H/REPORT.md#L85)。这些条件差不能相加或证明两个部件协同、缺一不可。

**[公开对手验证](v5_strong_baselines_20261230/RESULT_ANALYSIS.md)后怎样取舍。** 首轮只在已暴露的 PN、V5 固定协议上保留相对原配方、未加校正的 EEGNet 与 CTNet 的优势。001 对两对手都出现个体损害越界，真类概率低于 1% 的比例为 9.28%，对手均约 3.80%。[正式结案](dsainet-r14-bench-joint-r1_decision.yaml)登记完整性，[独立增量审查](v5_strong_baselines_20261230/claim_review/delta/EXPERIMENT_AUDIT.md)和[台账](CLAIM_LEDGER.yaml)记录原双库主张仅 partial。保留首次 WARN、已授权的一次冷载补项与全部选择暴露。协议内对手差距不代表独立确认。

**[同一校正交给 CTNet](v5_pn_correction_transfer_20261230/RESULT_ANALYSIS.md)后改变了取舍。** 在 PN 同骨干、同优化器下，CTMF 减 CTM 为 +2.687 点，五个种子均正，91/109 人提高，17 人下降，1 人不变，无人平均下降 5 点或更多。两组内排序均提升。R14 对 CTMF 和 CTF 均提高左右拳组内排序，却降低双拳对双脚的排序。50 格 R14 锚的选点、状态与逐试次分数逐项复现，不计作新增独立重复。[原判](dsainet-r14-pn-transfer-r1_decision.yaml)登记评估完成。首审因材料截断 pending，补件后[完整性通过、主张仅 partial](v5_pn_correction_transfer_20261230/claim_review/delta/DISPOSITION.md)。保留本轮单项拟合例外，旧 V5.0 研究沿原包验收。

**投入边界。** [历史预测对齐](v5_strong_baselines_20261230/analysis/history/TABLES.md)显示，旧五人 001 前四枚对 B0 的 +2.503 点仍未补足 B0 对 CTNet 的 −4.326 点。PN 前四枚 B0 加固定校正 F 仅比 R14 低 0.584 点，保留校正的分向卷积在种子 2、3 上仅低 0.181 点。[事后核对](v5_pn_correction_transfer_20261230/analysis/context/REPORT.md)中两种骨干加校正同受益 71 人，按两边受益率随机对齐的期望为 70.72。个人增量相关 −0.007，同骨干更换种子组也只有约 0.20。保留平均收益证据，不据此选择受益人、主张共同机制或推断等效。

## 基模设计先验

原论文的 Fine／Coarse 分支从同一输入构建不同时间感受野，intra 后的 inter 执行跨注意力交互。尺度差异不能直接赋予生理功能。论文的双向交互、共享评分与回注标量的必要性尚未由单项消融分别识别。本地实现、窗口、规范宿主及实际读出须按具体合同核对。论文陈述、解读、本地行为和实验效用各自保留边界。[作者论文](../../../../refs/paper-cards/dsainet/DSAINet-paper.md) · [X-Ray](../../../../refs/paper-cards/dsainet/DSAINet-paper-xray.md) · [综合笔记](../../../../refs/paper-cards/dsainet/DSAINet-note.md)

**先共享、再分化是可检验的解释。** 本地 1000 点输入经 Avg4 和 Avg8 后只剩 31 格，内部相邻两格在原信号上仍重叠 123 点。粗细两支首次进入各自 intra 前，初始化时都得到两倍的同一输入。表征相似、固定权重下可替换、从头训练可删支是三个问题。改变分工时要辨明是否连共享直通也一起删掉。MVCNet 的辅助支只参加训练，其删支结果无法说明这里能否删掉一条推理支路。[原生实现](../../../../refs/models/DSAINet-main/DSAINet-main/model/DSAINet.py) · [A 原生结构](../../../_work/dsainet_scientific_retrospective_20261213/REPORT.md#native) · [B 辅助训练复盘](../../../_work/mvcnet_scientific_retrospective_20261213/REPORT.md)

[逐层实现](../../../_work/dsainet_architecture_deconstruction_20261224/ANATOMY.md) · [可表达的映射](../../../_work/dsainet_architecture_deconstruction_20261224/OPERATORS.md) · [已训练模型干预](../../../_work/dsainet_architecture_deconstruction_20261224/PROBES.md)。31 格是卷积后的坐标，前八格的支持范围与物理首秒不同。冻结时关掉直接头无法模拟从头重学。信息存在、表征可读和最终决策获益须分别比较。

## 宿主与数据边界

规范原生 DSAINet 为 B0，P 为当轮候选，C 在结构表内指相应控制，pp 指百分点差。[活动 L3](../PROJECT_PROMPT_v5.1.md)管理执行。新旧设置都只允许来源参与选模和归一化。九名 001 被试均已用于开发，新增种子只能检验训练重复性。

- **今后 001 对标。** [T 协议](v51_protocol_reliability_20261230/RESULT_ANALYSIS.md)取提示后 [0,4) 秒，外层九折留一人双会话。另八人分别分层切为 460 条拟合、116 条验证，合计 3680/928。100 轮，每轮 115 次原批更新，源拟合批内同类八段重组。A 取 1–100 轮验证正确数最高，同分按 FP64 交叉熵更小、再取早。N 取 15–100 轮验证原始 NLL 最低，同分取早。全臂同时封存，TA 为主，TN 为同拟合敏感性。两枚 0/1 全九折排序。五枚 0–4 报人等权结果，另列 2–4 和前两枚的开发暴露，报告风险与训练成本。
- **旧五人条件。** [旧九折](development_protocol_20261208/PROTOCOL.md)每折五人拟合、两人整人选模、一人开发审计、一人排除。旧版从第 1 轮，后期从第 15 轮到 100 轮，取双源等权 raw NLL 最低点，并列取早。协议报告简称 C。未明确提及 T 的下文既有九折结果均限原条件。已有[双库执行入口](../development_multidataset_v5/README.md)仍按旧合同工作。后续新任务需在适用活动链内另行绑定八来源角色、比较臂和判读路径。此处的科研判断不变更旧入口或启动新轮。

PhysioNet MI（PN）109 人十折，八组训练、下一组选模、当前组审计。两库独立训练、同一方法，001 先在人内等权 T/E，PN 按人等权，均按人配对。PN 双拳／双脚与左右拳来自不同运行组，报告两对组内表现。任务、标签、采集、训练人、批量均不同。反转不能单因归到人数、通道或动作。同人 CO 单列。研究范围按[人员用途](../../../references/CONFIRMATION_COHORTS.md)，保护 OpenBMI 和 Yang2025，不把本页的已暴露比较当独立主确认。

### 论文对标与适用条件

- **先对齐任务。** 近期 001 用提示后四秒，早期共享 UEP v1 取提示 [−2,2) 秒，两个窗口均[由原始数组复核](v51_protocol_reliability_20261230/PROTOCOL_BASIS.md)，PN 取任务标记后四秒。001 在连续记录上零相位滤波后截取，PN 也先在运行内滤波和重采样。模型只需当前试次和源侧参考，预处理可能依赖窗外样本。不能据此声称只采四秒、在线控制或跨库直接迁移。[时间支持与数据角色](../../../_work/independent_topics_20261229/H/REPORT.md#L71)
- **先选对手，再决定扩多大。** 旧五人九折与八来源目标有别，不能与[旧窗统一评价](../../../../experiments/UNIFIED_EVALUATION_PROTOCOL.md)或作者表格直接排分。按[原文对标](../../../_work/independent_topics_20261229/G/REPORT.md#L44)和[比较缺口](../../../_work/independent_topics_20261229/H/REPORT.md#L306)，优先找同样不使用目标人历史的紧凑卷积强基线与现代时空模型，核对事件、滤波、源人和验证角色、适配、选点机会与配对单位。单列使用目标统计、外库预训练或校准的方法。B0 回答原生增量，简单对照回答结构解释，均不能代替公开强方法。
- **主表与边界。** [实测](v5_strong_baselines_20261230/INFERENCE_COST.json)中 R14 比 CTNet 参数少，在 001、PN 形状的单线程 CPU 合成输入上单条中位耗时均较长。离线整法效用、分动作失误与校正的计算代价分别报告。两个端口来自原公开实现，固定一个配方，未证明更长训练或任意实现下领先。正式评价按[证据规则](../../../prompts/EVALUATION_EVIDENCE.md)处理。

## 主要认识与反例

### 结构初筛中哪些优势值得复核

下表 C、U、R、L 仅指[基模解构专项](../../../_work/dsainet_architecture_deconstruction_20261224/REPORT.md)里的隔离开发对象。这里的 C 与 R14 复现中的分向对照不同，时差 L/R 也另有所指。未登记为新 Program 轮次的结果只用于选题。001 结果限旧五人条件。

| 对象 | 证据支持的用途 | 不能据此推出 |
|---|---|---|
| C 完整网络加时间偏差直接头 | 旧五人 001 的简单控制解释相当部分原收益。D204C 在 TA 五枚转为 −1.678 | 延迟访问、两支协作产生增量或该头在八来源仍有优势 |
| U 卷积前端加完整线性读出 | 001 研究参照，挑战复杂后端。尚非新正式宿主 | 两库统一替换、独立方法创新或部署提速 |
| R 普通展平 | 检查 U 的特殊参数化是否必要 | 和 U 每条试次等效 |
| L 单长支 | PN 单路可追回部分收益的反例 | 满足个体保护、替代 B0 或必须保留长支 |

**在五人拟合的 001 上，物理删去后端可以保住收益。** [同期从零训练](../../../_work/dsainet_architecture_deconstruction_20261224/LOCAL_RESULTS.md)两枚、九人等权，B0 50.415%、C 55.855%、U 56.935%。U 仅保留第二次池化前端，读取逐格偏差、每个特征整段水平和类别偏置。U 对 B0 +6.520，对 C +1.080，均双正。21,347 个参数为 C 的 27.15%，前端仍承担主要运算，U 的部分错误更自信。R 56.742%，对 U 仅 −0.193，存在逐题差异。完整线性空间有竞争力，特殊分解的必要性未证。

**同一读法有实质反转。** [PN 复算](../../../_work/dsainet_architecture_deconstruction_20261224/pn/contrasts.csv) U 对 B0 −2.645，37 人平均退至少 5，10 人至少 10。[单长支 L](../../../_work/dsainet_architecture_deconstruction_20261224/SINGLE_RESULTS.md)对 B0 +0.764，对 U +3.409，但 109 号相对 U 两次各退 11.11，触发停止。单支能填一部分缺口，不能直接立为宿主。[减到同名 22 导](../../../_work/dsainet_architecture_deconstruction_20261224/CROP_RESULTS.md)让 D 与 B0 各降约 8，D−B0 的交互仅 +0.098。跨批拼接会[误改判断](../../../_work/dsainet_architecture_deconstruction_20261224/DEVICE.md)，不重复减导。

**不要把整法收益记到独有约束上。** [两库四臂](access_four_20261223/TWO_DATASET_RESULTS.md)中延后访问在旧五人 001 对 B0 +3.993，未胜同头全访问的 C 到足以归因。PN 已验收记录均差 −2.480，受[设备疑点](access_pn_20261223/RECOVERY_CLOSEOUT.md)限制，只支持停止此次扩大。[历史回放](../../../_work/workflow_v5_20261226/REPLAY.json)核对 228 格，三种双种子取法都出现 001 过门、PN 未过。组合共享原数据与模型，不能算三次独立重复，也不能消除设备疑点。与解构专项的独立重训分账。[空间响应](spatial_response_split_20261220/RESULT_ANALYSIS.md)可学与固定剂量对 B0 分别 +2.146、+2.169。控制继任时另立问题，不回改旧主臂。

### 粗细表征与交互

**时差关系。** [L/R 几何复核](lag_geometry_20261218/RESULT_ANALYSIS.md)有 001 整法信号，未支持真实时差专属。[恢复短支整图](lag_relation_cultivation_20261218/RESULT_ANALYSIS.md)没超过 B0。[PN](lag_physionet_20261219/RESULT_ANALYSIS.md)比 B0 低 0.614。[固定关系分配](branch_relation_20261219/RESULT_ANALYSIS.md)组内证据不足，按[复盘](action_structure_review_20261220/DISPOSITION.md)暂停。没有新的独立结构预测不续调两支分配。

共用空间组合投影曾在 seed 0/1 通过九折开发门，对 B0 为 +2.56 pp，对同初值独立更新的控制为 +2.91 pp。去掉 A08 后对 B0 仅 +0.11 pp。三个新 seed 上对 B0 为 −0.334 pp。保留原初筛通过和复验失败两个判断。这样可以区分首轮是否值得复核，与该结构是否已有稳定效用。[首轮逐人结果](serial_screen_v42_20261201c/repair_c0/analysis/SUBJECT_RESULTS.md) · [复验报告](spatial_projection_replication_20261202/analysis/REPORT.md)

粗支交互前直达读出相对对称细支控制在两轮中均占优（+3.13、+1.56 pp），相对 B0 却从 +2.97 变为 −1.59 pp，复验中 A08 平均回撤 13.31 pp。分散组间接线相对集中控制也两轮均值占优，但对 B0 的方向未跨 seed 复现。因此要同时看原生净效用、机制差异和逐人风险。[粗支首轮](serial_screen_v42_20261204c/analysis/REPORT.md) · [粗支复验](intra_direct_readout_replication_20261204/analysis/REPORT.md) · [组间接线复验](group_route_replication_20261204/analysis/REPORT.md)

**同一已选模型的 intra 和 inter 对供体选择的依赖很不同。** 38 份 B0 [源验证对照](inter_evidence_20261222/RESULT.md)中，双向 inter 全换成供体 V 的均值，001 / PN 四类 ACC +.039 / +.016 pp，NLL 均升约 .016。只切掉两条跨支消息，ACC −1.317 / −.915 pp，两库两次组内排序均降，NLL 却均好。相比之下，[intra 换均匀](event_or_query_20261220/SOURCE_RESULT.md)两库均损失超过 12 pp。保留分支独立的地址选择和 inter 全局值，暂缓更复杂的逐点派发。用共同查询的供体联合票调整 inter，排序未稳定胜错配。保留训练中可利用个别消息和动作的可能，固定点干预不说明平均重训足够。

**改变信息来源未必带来原生净收益。** 跨支 FFN 门控对等剂量自门控两 seed 均正，平均 +0.96 pp，对 B0 却为 −0.85 pp。同刻共波动读出没有稳定超过 B0 和错时读出。供体消息减同刻参照对 B0 和等范数错时参照仅 +0.28、+0.17 pp，均跨 seed 反向。三种固定接线均登记 NO_SIGNAL，不能合并推断双支无用。
- FFN 门控见[设计](inter_ffn_cross_gate_20261209/research_brief.md)、[分析](inter_ffn_cross_gate_20261209/analysis_verified/ANALYSIS.json)和[判决](dsainet-inter-ffn-cross-gate-r1_decision.yaml)。共波动读出见[分析](coscale_readout_20261208/analysis_verified/ANALYSIS.json)与[判决](dsainet-coscale-readout-r1_decision.yaml)。
- 同刻参照见[设计](inter_value_reference_20261208/research_brief.md)、[完整性核验](inter_value_reference_20261208_torch113_repair1/analysis_verified/RECOVERY_INTEGRITY.json)、[分析](inter_value_reference_20261208_torch113_repair1/analysis_verified/ANALYSIS.json)和[判决](dsainet-inter-value-reference-r1_decision.yaml)。

### 事件时间与共同学习

**先对齐事件，再解释尺度。** 001 的 DSAINet cue4 从提示起取 [0,4) 秒，MVCNet 旧四秒窗相对提示为 [−2,2) 秒，提示后首半秒落在其第 5 个均值格。PN 按任务标记截取，不能据此确定屏幕亮起或本人开始想象的时刻。[时间原点核查](../../../_work/mvcnet_time_coordinate_20261223/REPORT.md) · [PN 预处理](../../../../scripts/prepare_physionet_mi_for_dsainet.py)。按协议截窗时，提示附近的 EEG 可以为指令式任务提供有效预测信息。提示与动作类别绑定时，跨人收益仍不足以区分视觉、眼动、注意、动作准备及想象活动。[眼电与试次复核](../../../_work/mvcnet_time_iso_interpretation_20261223/REPORT.md)

[原生前端](../../../../refs/models/DSAINet-main/DSAINet-main/model/DSAINet.py)把 1000 点变为 31 格。步长 32 点，内部单格理论感受野 155 点，在 001 和 PN 的 250 Hz 输入上分别为 128 和 620 ms，在 [Zhou 的 200 Hz 输入](../../../../refs/models/DSAINet-main/DSAINet-main/preprocess/Zhou2016.py)上为 160 和 775 ms。位置表按输入序号取值。对各自独立训练的固定窗口，序号与相对标记的毫秒数一一对应。单改单位没有增加信息，物理尺度是否需要统一取决于判别规律能否跨协议复用。[MVCNet 的 Zhou 复核](../../mvcnet/research/zhou_clock_20261223/CLOSEOUT.md)将标记后 [1,6) 改为 [0,5) 秒，M4、A 分别提高 5.129、5.922 pp，同窗 A 仍低 1.841 pp。换窗同时改变首尾覆盖，不能单独归因于首秒，也不能当成 DSAINet 的结构收益。

**观察多长、依赖哪个时刻、是否保留局部先后和正负变化，要分开判断。** 对 38 份已选 B0，在参与选模的源被试上只交换前 8 格相邻位置向量，001／PN 的 ACC 分别变化 −4.731／−2.192 pp，只交换后段则为 −0.289／+0.054 pp。[内容与位置一起移动](spatiotemporal_access_20261220/CLOCK.md)比只移动一方损失小。后段对这组交换不敏感，尚未证明对真实波形时移不变。长支也可能依赖精确时刻，短支也可能跨位置识别局部模式。

**判别互补要看纠正和损失发生在哪里。** [MVCNet 001 的 S 与普通细分 F](../../mvcnet/research/signed_detail_001_20261222/CLOSEOUT.md)在提示后首半秒分别贡献附加项真类平均分差的 75.2% 和 70.8%。S 比 F 净多对 147 次，来自跨组少错 158 次、组内多错 11 次。S 对 M4 仍因手报脚舌增加 2.758 pp 而停止。DSAINet 两库 P、C、D 的[模板权重能量](access_four_20261223/TWO_DATASET_RESULTS.md)也都约有一半集中在前 8 格。权重能量、分差贡献、净改对数衡量不同性质。MVCNet 此轮按[每名源被试内部划分](../../mvcnet/research/mvcnet-signed-detail-001-v1.yaml)，DSAINet 四臂整人选模，两边只借鉴解释，不合并成绩。

**早段可预测不代表纯想象。** [物理时段隔离](../../../_work/dsainet_architecture_deconstruction_20261224/ISOLATED_RESULTS.md)和 [MVCNet 分段](../../mvcnet/research/time_iso_20261223/CLOSEOUT.md)都提醒区分提示、准备、注意和动作。两 Program 使用的人员角色和协议不同。[独立投影](../../../_work/dsainet_architecture_deconstruction_20261224/PROJECTION_RESULTS.md)中带符号位置优于位置能量，简单替代也可复现，且整法仍落后原生，不能晋级。主张脱离提示的解码需要能分开提示与动作的材料。

**跨项目借鉴只到可区分的解释为止。** [专题 D](../../../_work/independent_topics_20261229/D/REPORT.md#L141)核对同一批 001 题目，MVCNet 的普通细分已解释不少时间细节带来的纠正。源人构成、滤波范围和训练选择不同，不能直接排架构名次。[专题 C](../../../_work/independent_topics_20261229/C/REPORT.md#L98)还表明可写成受限模板的细节也可能改变共同学习。保留普通读出作反例，暂不据此拼接两种模型。

### 时间尺度与训练

**两库学习轨迹分化。** 对[001](../../../_work/dsainet_architecture_deconstruction_20261224/001/health_windows.csv)和[PN](../../../_work/dsainet_architecture_deconstruction_20261224/pn/health_windows.csv)按拟合格等权，U−B0 源验证 ACC 在 21–30 到 91–100 轮分别由 +6.03 到 +2.18、+0.77 到 −3.95。PN 末段 20/20 格落后。U 选点中位 17，B0 为 50，均训满。不能据此主张延长训练、延后选点就能挽救 U。

**在已压缩的 token 上重组时间，不能直接回答压缩前缺什么。** 两种完整后端对同期 B0 均为双 seed 下降。[有序三段切分与汇聚](dsainet-ordered-segment-evidence-r1_decision.yaml)平均 −1.56 pp，个体风险门通过。[多分辨率金字塔](dsainet-token-pyramid-r1_decision.yaml)平均 −2.71 pp，A09 回撤 11.46 pp。两项 NO_SIGNAL 只关闭原组合，各部分贡献未单独识别。

粗支逐 token 局部跨度 P−B0 两 seed 为 +5.57／+2.62 pp。P−C 方向和个体风险未过冻结门。固定已训权重后，换成试次均值可保留效用。结果削弱推理时逐位置调度必要性的解释。固定比例双跨度从头训练在三个新 seed 均劣于 B0，不能据此断定先前收益来源。[原筛查](coarse_local_span_20261206/analysis/REPORT.md) · [同权重诊断](coarse_local_span_replication_20261206/CPU_DIAGNOSTIC_REPORT.md) · [静态双跨度](coarse_static_span_20261206/analysis/REPORT.md)

### 早期编码与二阶线索

**组内纠正要扣掉组间新增错误。** [V5 整段整形与首秒符号头](v5_signal_20261226/r01/RESULT_ANALYSIS.md)在两个库各自的两枚种子都下降，001 −1.38 pp、PN −3.39 pp。001 左右手组内提高 5.05 pp，按人内组频率加权后组内赢率共提高 2.31 pp，却有额外 3.69 pp 在赢得组内后输给另一组。PN 两组内也都下降。共同训练前十轮源 ACC 升得快，末十轮 38 格中 37 格源 NLL 比原生更高。同种子旧 F 纠正的试次只有约一半在这次组合中仍答对，历史比较受设备与运算次序限制。关闭该组合，不能将代价单独归给头或整形。再次考虑局部信号时，要分辨保留了哪些原生判断，以及条件信息是在电极相消前还是相消后才进入。

[表征保留](../../../_work/dsainet_architecture_deconstruction_20261224/RETAIN.md)显示，在 PN 已选权重的源人上，U 能恢复首秒带符号波形相关分差，但对整段 8–30 Hz 空间二阶分差的重建弱于 B0/L。001 也可见恢复不足而分类更好，不能当作通用门。不同选点下尚未分清是共同训练塑造了前端还是末端利用不足。

[逐导与跨导](spatial_001_20261222/RESULT_ANALYSIS.md)和 [PN 三臂](spatial_diagonal_20261221/RESULT_ANALYSIS.md)限制跨导校正的专属解释。冻结输入或源验证可读无法替代从头训练的独有效用。尤其注意[初期投影](spatial_axis_delay_20261215/RESULT_ANALYSIS.md)前后可访问的方向。

**同人跨会话可重复的空间反差，仍须说明它给跨人解码增加了什么。** [滤波组间空间反差](filter_covariance_contrast_20261216/RESULT_ANALYSIS.md)在原生空间压缩前保留波形，按本组相对其余时间核的协方差反差做双侧加权。指定折五名拟合人的类别方向可重复，异人相似度却低于仅逐导的替代。已暴露九折中，P 末段拟合接近同期 B0，两个 seed 审计均下降，A01、A09 均触及 5 pp 损害线。[关闭此组合](dsainet-filter-covariance-contrast-r1_decision.yaml)，未训练逐导对照，跨导的独有作用仍未知。[四轮同参照核验](filter_covariance_contrast_20261216/FOCUS_REVIEW.txt)显示本轮与空间轴延迟、跨半段预测、时间模式分配的 B0 逐行相同。A01 seed 0 的回撤均伴随 P 早选，A09 seed 1 的重复回撤在选点接近时也出现。共享人员与基线，不能据此认定统一选点故障。再考虑相近结构时，优先区分能跨人保留的判别增量和仅在同人内稳定的变化。

**跨段可预测的空间成分可能仍含判别信息。** [跨半段空间预测](cross_half_spatial_20261216/RESULT_ANALYSIS.md)保留每组两行，在其正交补上用对侧半段估计校正。初值可预测方差大，同人错试次也近似。相同新人九折中末段训练 ACC 18/18 更高，选点源 ACC 均值却更低，审计两次均负，逐次留一不能逆转。[关闭此实例](dsainet-cross-half-spatial-r1_decision.yaml)。共模、有效信号误扣、源依赖仍未区分。与下项共享人群及 B0。再做分离，应解释保留哪部分判别线索，或给出可在源侧区分干扰与有用成分的预测。

**同刻乘积的历史参照有冲突。** 原 0.25 实例对 B0 平均 +2.87 pp，对总功率 C 仅 +0.13 pp，均跨 seed 反向，且两人回撤至少 5 pp。A 复盘 N150 的 A07、seed 1 中，B0 与其他记录的选中权重摘要、源轨迹及审计行一致，576 条分数却整组恒定，正确数为 144 对 306。差额足以改变 C−B0 的单 seed 方向，不影响 P−C。根因未明，原数和原判决保留，暂不据此提升总功率路线。复用需分别核对预测、拟合和权重身份。[原报告](tokenizer_pair_coactivation_20261207/analysis_capacity2g/REPORT.md) · [A 冲突定位](../../../_work/dsainet_scientific_retrospective_20261213/REPORT.md#anomaly) · [复用边界](../baseline_reuse/README.md)

### 选模与效用判读

**同一选点规则也会移动原生相对位置。** T 下 A 比 N 给原生 +0.656 点，却给 D213 −0.359、CTNet −0.845。六个相对原生的差值共享同一参照。[两种分解顺序](v51_protocol_reliability_20261230/RESULT_TABLES.md)中，D204C、D210、D213 的主要差异都出现在旧五人到八来源无重组的第一步，无法拆出人数组成、拟合量、验证角色的各自贡献。换成 TN 后三枚作[事后检查](v51_protocol_reliability_20261230/HISTORICAL_REVIEW.md)，旧五人对结构增量的平均误差仍为 2.025 点，同条件 TN 两枚为 1.043 点。主参照不变。

**统一换成双源 ACC 选点会提高这批人的分类准确率，也会改变候选相对原生模型的差距。** [双 checkpoint 专项](dual_selector_20261224/RESULT_ANALYSIS.md)在同一轨迹比较 R0（双源 raw NLL 最低）和 R1（双源 ACC 最高）。九人、seed 2/3、54 次新拟合含完整同期 B0。R1 三臂平均 +2.784 pp，两 seed 和九次留一均正，但三臂 NLL 各增加 0.197–0.477 nat。D170−B0 由 −0.858 变为 +0.849 pp，位移跨 seed 反号。D158−B0 由 −1.495 变为 −3.443 pp，下降至少 5 pp 的人从 A05 换成 A01。[配对图表](dual_selector_20261224/PAIRED.html) · [KEEP_R0 判决](dsainet-dual-checkpoint-fairness-r1_decision.yaml)。两例是按旧源人代理挑出的极端，未达到预设强交互。既有五人合同仍统一用 R0，解释微小结构差距时同时看学习阶段和个体风险。只有未用于挑极端的方法及独立人群再验证，才能把这种敏感性推广到其他架构。

旧双选点专项只覆盖 B0、D170、D158 在 001 的同次拟合，未覆盖 U/C/L 或 PN。保留 R0，不能按目标 ACC 在 R0/R1 间挑选，不追溯翻案。训练条件会改变关键结构投资时，按新问题预先对称冻结。

**两 seed 能揭示明显退化，近零时难分小增益。** [九折专项](../../../_work/dsainet_ninefold_reliability_20261213/REPORT.md)覆盖旧五人 15–100 轮选窗下的 12 轮，均未达到原宿主均值门，也没有一轮双 seed 均涨。最佳 D153 +0.280 pp，去掉最大贡献人后 −0.206。源验证与开发审计增量的相关性受极端退化主导。W3 虽会更换 173/216 个 P 的选点，没有替代点目标预测。保留原选点，通过训练记录判断是否值得有限适配。[配对复算](../../../_work/workflow_second_batch_20261213/RECHECK.json)

**重复基线不等于重复证据。** 216 格 B0 的 18 个坐标对应 21 种预测。D161 对 D155 的 A04 出现训练分叉，A07 seed 1 同登记权重却异输出。D161 相对 D160 的 T/E 各 9 行分数变化，集中于批内第 27 条，仅 1 次分类改变。即使仅让该格 B0 在全部可能正确数间变化，整轮增量上界仍为 +0.772 pp。保留原判决并隔离冲突身份，不拿多数结果替换。历史 D149 同坐标曾出现整组常数，根因仍待核。[逐会话核查](../../../_work/dsainet_ninefold_reliability_20261213/A07.csv) · [参考范围](../../../_work/workflow_second_batch_20261213/RECHECK.json)

八轮回放中，全九折双 seed 下按第 15–30 轮与第 15–100 轮选点，P 对 B0 的源侧平均差方向都一致。缩到三折单 seed 后，每轮 168 个组合中有 97–161 个同向。短训练或冻结探针阴性不能普遍否决需重学表征的结构。若合法源轨迹显示训练障碍，再考虑有界配方适配。[回放](../../../_work/architecture_maturation_20261210/HISTORICAL_REPLAY.json) · [配方入口](../development_recipe/README.md) · [75 轮截断的证据边界](../../../_work/integrated_research_strategy_20261213/EVIDENCE.md#d-cut)

### 旧 P0 与分支必要性

旧 P0 的结构相关观察与不同窗口及配方的多轮复核不能直接作为当前 B0 的增量，更不能单独证明双支必要性。匹配读出后的对照仍存在风险迁移，原因可能包括训练、选模或被试差异。原条件及历史关闭边界见[累计复评](p0-cumulative-review/research_brief.md)。

### 压缩前该保留什么

**人群平均收益和个人代价。** [四枚汇总](v5_signal_20261226/replicate1/REPLICATION.png)及[逐人稳定性](v5_signal_20261226/replicate1/STABILITY.md)只作开发描述。R14 对 B0 在 001／PN 人均 +2.503／+2.727 pp，7/9、85/109 人提高，两批均提高的为 5/9、62/109。[首筛](v5_signal_20261226/r14/PERSON_GAIN.png)去掉贡献最大的两人后仅剩 +0.16／+2.37，四枚合计后为 +1.35／+2.54。PN 复现时八人平均降至少 5 pp，与初筛受损两人不同。[风险历史](v5_signal_20261226/r14/RISK_HISTORY.md#第十四项验收后的对照)不支持宣称个人风险已解决。

**分类、动作可用性和置信度要分开。** [专题 E](../../../_work/independent_topics_20261229/E/REPORT.md#L18)核对 001 的 20,736 个重复判断，R14 对 B0 净多答对 519 次。真类概率低于 1% 的错误净增 335 次，其中 323 次来自两者都错的题。不能把这 335 次当作新增错分。仍有[个别动作持续漏判](../../../_work/independent_topics_20261229/E/REPORT.md#L159)，限制全动作可靠性和反馈用途。硬分类保留上述风险说明，若确实要用置信度拒答或反馈，再评估源侧校准。没有依据为尾部改选点或重训。

**校正与联合编码有不同替代解释。** PN 的分向卷积相对原生已高 2.700 pp，完整法相对分向的两对组内判断各低 0.226、0.471 pp。保留真实读入时，完整法相对无校正的两组均升。固定校正后，同名读入在两库的[组内加权胜率](v5_spatial_roles_20261228/FAMILY_CHECK.md)都没有改善。错配仍在校正参照中保留真实对应。相较原生，去校正和错配变体分别有 +2.45／+0.97 和 +2.60／+2.13 pp，不能据此称无损替换。原复现当时未外审，[后续反驳与处置](v5_spatial_roles_20261228/review/DISPOSITION.md)另有范围。

**普通空间校正 Q 是强参照。** [R7 的同期控制](v5_signal_20261226/r07/RESULT_ANALYSIS.md)在 PN 对 B0 +2.17 pp，001 仅 +0.27 且种子反号。额外成对交叉相对控制两库均负。控制与旧 F 的 38 格分数相同，不重复计证。[专题 A](../../../_work/independent_topics_20261229/A/REPORT.md#L165)指出普通 Q、对称化参照与 MVCNet Half 仅在特定条件下共享局部性质。只有当参照形式决定贡献时，才考虑在同一编码器内区分 Q 与对称化，不能从异轮差值推算各自份额。

**两向信息都值得保留，分工尚未证实。** [源侧回放](v5_signal_20261226/r11/REFLECTION.md)中的[简单中点](v5_signal_20261226/r11/EXCHANGE.md)已能解释大部分合并效用。[R12](v5_signal_20261226/r12/RESULT_ANALYSIS.md)保留原方向有用，逐试次调节未稳胜静态控制。[与普通校正的同题比较](v5_signal_20261226/r12/OVERLAP.md)、[符号拆分](v5_signal_20261226/r12/POLARITY.md)和[带外检查](v5_signal_20261226/r12/SELF_BAND.md)不足以预测联合收益。[R13](v5_signal_20261226/r13/RESULT_ANALYSIS.md)对原生 +2.045／+2.912 pp，却有 [PN 一人](v5_signal_20261226/r13/TAIL.md)两次退超 10 pp，停止该实例。[同题比较](v5_signal_20261226/r13/PAIRED.md)不能分离对称化贡献。[扣除参照](v5_signal_20261226/r13/REFERENCE.md)、[源人核查](v5_signal_20261226/r13/PAIR_SOURCE.md)与[复盘](v5_signal_20261226/r13/selection/DISPOSITION.md)显示仅保留差量可能损失另一对动作。[校正前后响应](v5_signal_20261226/r14/RAW_PATH.md)不足以支持把两向强制分配给不同尺度。

**优先纠正一类错误可能损害另一类判断。** [长支逐格读出](v5_signal_20261226/r06/RESULT_ANALYSIS.md)和[整段条件整流](v5_signal_20261226/r11/RESULT_ANALYSIS.md)在首秒波形与整段空间信息上得失相反。[前者的分差](v5_signal_20261226/r06/MARGIN_FINDINGS.md)、[拟合信号](v5_signal_20261226/r06/TRAJECTORY.md)、[后者的复盘](v5_signal_20261226/r11/REVIEW.md)及[整段受损反例](v5_signal_20261226/r06/TRADEOFF.md)均不支持按人或按真值路由。[时间对比](v5_signal_20261226/r08/RESULT_ANALYSIS.md)在 PN 胜原生却输普通校正，须核对[四类共同排序](v5_signal_20261226/r07/FOUR_RANK.md)和[组间损失](v5_signal_20261226/r08/REVIEW.md)。

**有输入差异不保证能改善判断。** [投影约束](v5_signal_20261226/r05/RESULT_ANALYSIS.md)在两库的第二组动作均受损，[既有答案分解](v5_signal_20261226/r05/READOUT.md)与[同人内比较](v5_signal_20261226/r05/COMPETITION.md)说明原生仍保有两路简单答案都漏掉的判断。[加宽分组](v5_signal_20261226/r09/RESULT_ANALYSIS.md)时，[方向重叠](v5_signal_20261226/r09/PLANES.md)不能预测类别收益。[按行压缩](v5_signal_20261226/r10/RESULT_ANALYSIS.md)降低极端错误却两库均越过个人损害界限，[旧特征乘积](v5_signal_20261226/r10/FLUCTUATIONS.md)缺乏稳定增量。重开需要能同时保住原正确判断的前瞻依据。

**拟合改善也可能扩大源侧误差。** [局部谱形调制](v5_signal_20261226/r02/RESULT_ANALYSIS.md)与[逐位置内容选择](v5_signal_20261226/r04/RESULT_ANALYSIS.md)在两库都落后原生。[互补分块](v5_signal_20261226/r03/RESULT_ANALYSIS.md)在 001 的微增依赖少数人，PN 下降 4.79 pp 且 12 人两次均退至少 10 pp。[分差分区](v5_signal_20261226/r02/RESULT_ANALYSIS.md#分差分区的结果)不支持只在原生小分差处放行新判断。保留这些反例，不把相关模块家族整体关闭。

**分清投影前后的可用信息。** [双速率专题第 2、5、9 节](../../../NESTED_RATE_ARCHITECTURE_REASSESSMENT.md)说明，保留两个半格可以恢复该接口上的整格均值，却不能让同组时间处理取回此前两条空间投影已同时丢弃的方向。两轮共五次 P−B0 为 −0.154 pp，只作已暴露九人的描述，未证非劣；普通双网格的单格异常不支持给 P 改配方。若再讨论反差分配，先给出不靠事后获益人分组的定位与取值反预测。转向空间时，区分在原两条投影上做滞后加工和让时间差直接访问行空间外的输入。[试次抵消](trial_spatial_canceller_20261212/research_brief.md)及[投影后轨迹](composed_spatial_trajectory_20261205/research_brief.md)未单独解决后一问题；[固定平面时延](electrode_delay_projection_20261118/QUALIFICATION_REPORT.md)不支持预设一个共同传导方向。

[双速率](nested_rate_replication_20261215/RESULT_ANALYSIS.md)、[有序格内池化](ordered_cell_pooling_20261213/RESULT_ANALYSIS.md)、[独立功率图](shell_path_contrast_20261214/RESULT_ANALYSIS.md)和[重复计票饱和](query_set_attention_20261220/RESULT_ANALYSIS.md)未建立整法优势。新设计应明确究竟在哪次不可逆压缩之前获得了原读法取不到的信息。

## 当前待区分的问题

### 继续投入原生复杂后端是否值得

**优先核基座价值，暂缓结构扩张。** 若要继续，先区分原生在八来源目标的竞争力有多少依赖重组与选点。固定共同原始更新、相同种子和选点机会，查看原生对 EEGNet、CTNet 的无重组比较、真类极低概率错误和人均损害。若轻量模型以更低代价保持效用，原生又无可复查的互补证据，就降低原生小改的优先级。若要追问后端必要性，最有价值的未复核旧案是精简 U，同期 B0 和直接头是关键控制。U 仍受 PN 明显退化限制。D213 已在 T 测过，勿按有利选点另起复验。正例识别需要有合格正例且未按当次结果选择的对照面板。[取舍与重估依据](v51_protocol_reliability_20261230/HISTORICAL_REVIEW.md)

以下 R14 问题只留作恢复研究时的原条件依据，当前不排队。

### 001 的收益是否需要在时间滤波前分配两向信息？

**旧五人条件已完成局部判别，保留前置分配证据。** [专题 B](../../../_work/independent_topics_20261229/B/REPORT.md#L146)指出分向卷积还同时取消了输出混合。[按 H 设计](v5_early_mixing_k_20261229/research_brief.md)保留同期 B0，用普通 K 在两向分别卷积后、共同 BN 和非线性之前做固定正交和差混合。完整 R14 还在卷积输入端分配共同与差异模式。两者等参数、等时间卷积乘加，校正、读入和后端相同。

[001 九人实测](v5_early_mixing_k_20261229/TABLES.md)中，R14、K、B0 准确率为 54.832%、51.640%、51.678%。K 源选点 NLL 略低于 R14，正常可学，对 B0 两枚却为 +1.080、−1.157 点。R14 对 B0 保住 +3.154 点，对 K 为 +3.193 点，两项均过方向、均值和人员保护。合同中 P 是 K，C 是完整法。[新候选 NO_SIGNAL](dsainet-early-mixing-k-001-r1-budget1_decision.yaml)关闭的是 K 优效假设，主诊断 C−P 为 RETAIN_INPUT_ALLOCATION_001。同期原生、完整臂的 36 格与[原受控复现](v5_signal_20261226/replicate1/RESULT_ANALYSIS.md)重放相符，只新增 18 格 K 的对照信息，沿用两枚不会增加独立重复。

**最强反例与范围。** [逐人图](v5_early_mixing_k_20261229/PERSON_EFFECTS.png)中九人双枚均值都胜 K，只有五人两枚都胜。seed 2、3 分别 +0.328、+6.057 点，净多答对的 331 次中 314 次来自 seed 3。相对 K，右手和舌合计净多 335 次，相对 B0 的舌召回仍低 2.28 点。R14 相对 B0 的极低真类事件多 178 次，166 次净差来自双方都错的题。后者与[四枚既有统计](../../../_work/independent_topics_20261229/E/REPORT.md#L18)重叠。结论限于当时选模与固定 K，分配、交换关系、共同 BN 与优化效应仍未单独识别。不能外推为生理侧化、优于所有普通混合或 PN 同样需要前置分配。[结案与边界](v5_early_mixing_k_20261229/RESULT_ANALYSIS.md) · [结果复核](v5_early_mixing_k_20261229/review_result/DISPOSITION.md)

**强对照已改变整法定位。** K 问的是与固定普通混合相比，输入端分配是否值得保留。五个种子的[双库强对手](v5_strong_baselines_20261230/RESULT_ANALYSIS.md)和[PN 同校正对照](v5_pn_correction_transfer_20261230/RESULT_ANALYSIS.md)问的是能否对外主张完整方法优越。前者的局部结果仍保留。后两项不支持这条整法主张，不靠换库、再补种子或改窗救判。

### 后续若恢复其他研究，什么证据会改变优先级

1. **普通拟合参考 Q 是否已足够？** [近邻核查](../../../_work/independent_topics_20261229/G/REPORT.md#L356)表明半球共享、镜像处理和空间收缩均有先例。若另立校正研究，先固定 CTNet 和训练机会，在无校正、普通 Q、左右平均参考 M 间只变相应输入。预定实用差异、简化容差与个体损害要求。普通 Q 能保住收益则不强调参考对称化，M 有清楚增量才考虑进一步验证。当前没有该项同期结果，旧 F 和分向读入只约束解释。
2. **何时回到架构探索？** 只有发现现有前端无法解释的可重复损失，或最强竞争方法暴露新的学习瓶颈，才优先改建对应路径。通用方案仍须同时面对两库的原优势和关键反例，[旧双库筛查](../development_multidataset_v5/README.md)的 001 条件不能直接代理八来源目标。局部诊断只决定相应范围的取舍，不凭单库修复推断通用性。
3. **何时重估旧控制？** 若要确定 001 的简化参照，才另行比较同期 B0、解构中的 C 与 U，事前冻结适用于八来源的容差和损害要求。U 在 PN 的反转限制统一替代。若前端与读出归因会影响投资，才考虑 PN 同进度、仅源侧的 B0/U 对照。现有精简包不足以重建逐轮特征，不追加目标审计。

[最小决策矩阵与停止条件](../../../_work/dsainet_architecture_deconstruction_20261224/NEXT.md)供方案设计，双选点已合并。[同人 CO](../development_co/PROTOCOL.md)只用于允许本人历史的应用主张。[A–F 综合](../../../_work/integrated_research_strategy_20261213/REPORT.md#s1)与[候选竞争](../../../_work/candidate_competition_20261213/REPORT.md)保留为反例和对照来源，旧优先级不构成派发顺序。

## 历史查找

[协议判决前总览](UNDERSTANDING_CHRONICLE_20261231.md)（SHA-256 `4d1a543c65ba44f098bfca3a715ac2fc1aab6fea0e1ecde695e10d42457b5fc1`）保留双库强基线与 PN 同校正之后的判断。按[研究回顾](v51_protocol_reliability_20261230/HISTORICAL_REVIEW.md)区分可留用的证据、被削弱的前提及仍有效的停止理由。

[本次重整前全文](UNDERSTANDING_CHRONICLE_20261226.md)（SHA-256 `dd183fc286109d75a127ce6336e804019572c71a9e4f5a80494e037f97c87e8f`）保留截至双选点的所有细节、原链接和暂缓依据。[逐轮索引](../../../_work/dsainet_architecture_deconstruction_20261224/HISTORY.md)与[近期判别](../../../_work/dsainet_architecture_deconstruction_20261224/RECENT.md)按解构专项截止范围查阅，之后查 Evidence Index。

[重整前完整总览](UNDERSTANDING_CHRONICLE_20261208.md)与原件逐字节一致（SHA-256 `7e95775890807cbc4edd827f26aba30c606f3e5db602af45bf20fc236b7cc598`）。旧轮次可按原候选名或标题在快照中定位。已有文档直接引用的历史段落如下。

- <a id="2026-11-12-首次池化内顺序筛查收束"></a>[首次池化内顺序](UNDERSTANDING_CHRONICLE_20261208.md#2026-11-12-首次池化内顺序筛查收束)
- <a id="现有证据不能把p0写成双支必要性或coarse特异机制"></a>[P0 与双支必要性](UNDERSTANDING_CHRONICLE_20261208.md#现有证据不能把p0写成双支必要性或coarse特异机制)
- <a id="2026-11-25-已知缺样计算等价与跨尺度时间定位"></a>[缺样等价与跨尺度时间定位](UNDERSTANDING_CHRONICLE_20261208.md#2026-11-25-已知缺样计算等价与跨尺度时间定位)
