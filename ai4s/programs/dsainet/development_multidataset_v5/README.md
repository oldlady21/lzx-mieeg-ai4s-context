# DSAINet V5 多库开发入口

只供 [活动索引](../../../PROMPT_INDEX.yaml)选择 v5.1 的 DSAINet 新工作。先读[研究总览](../research/CURRENT_UNDERSTANDING.md#当前研究判断)、[项目协议](../PROJECT_PROMPT_v5.1.md#新候选按研究问题选择开发协议)和[多库前置筛查](../../../prompts/LEVEL2_EXECUTION_v5.1.md#多库前置筛查)。旧 campaign 和 Run 保持原绑定。本目录不包含已批准的候选或调度命令。

## 按待决问题选最小矩阵

| `design.purpose` | 正式待决问题 | 同期臂 | 固定工作量 |
|---|---|---|---|
| `utility` | 统一方法在两种开发条件下是否都值得复核 | B0、P | 2 个技术任务、76 个拟合和 76 个审计 |
| `controlled` | 除了改善原生，是否还胜过会改变去留的强控制 | B0、P、C | 2 个技术任务、114 个拟合和 114 个审计 |
| `simplify_001` | 在 001 能否用更小的 P 替代复杂 C 作当地挑战者 | B0、P、C | 1 个技术任务、54 个拟合和 54 个审计 |
| `early_mixing_001` | 001 的卷积前分配是否比指定的普通早期混合 K 有独立增量 | B0、P 为 K、C 为完整 R14 | 1 个技术任务、54 个拟合和 54 个审计 |

通用结构默认首个正式 Run 同时覆盖 BNCI2014001 和 PhysioNet MI。一个科学节点、分库训练、全部拟合封存后再审计。方法与作用路径跨库不变，输入通道数随库变化。拟合数已计入完整同期参照。已暴露库的重训适用性、同人应用和严格跨库迁移分别表述。不能用前两者宣称直接迁移或独立确认。

一个明确的局部问题可以单独做。保留[原普通九折](../development_utility_v2/README.md)的有条件部分复用、[源侧配方开发](../development_recipe/README.md)和[同人 CO](../development_co/PROTOCOL.md)。它们不自动扩大成多库授权。若两库任务或预算不合法，先说明无法判断的范围。禁止借旧单库先跑、看到结果后决定第二库能否计入同一次通用初筛。

若要区分空间校正与额外结构的贡献，先查[普通校正 Q 的同期比较](../research/v5_signal_20261226/r07/RESULT_ANALYSIS.md)和[适用条件](../../../_work/independent_topics_20261229/A/REPORT.md)。Q 在 PN 上有竞争力，在 001 上两枚种子方向不同。按相同输入、预处理和统计来源判断它能否解释拟议增益，其他问题按各自的替代解释选对照。

## 合同与执行入口

从仓库根工作。按常规合同准备已经绑定的 `round_id`、同名 `research_id`、`campaign_id`、`run_prefix`、`bundle_id`、`governance_binding`、`authorization_transition`、`research_identity` 和 `candidate_qualification`。简报绑定本 Program 研究目录中的 `research_brief.md` 与 `sha256.research_brief`。新草稿另给 `transaction_timeout_seconds`、`node_timeout_seconds.smoke`、`node_timeout_seconds.screen` 及下表所列的 `design`。这些字段沿用真实的授权和剩余预算，不能复制离线测试的身份、门槛或耗时。

| 字段 | 如何填写 |
|---|---|
| `purpose`、`seeds` | 上表一种用途。同一对递增的非负整数用于全部臂、库和折。简化资格避开本地探索所用种子，另核实两枚尚未用于该提案 |
| `factories` | 只填 P 与需要的 C。每个值为 `src.models.ai4s.dsainet.<模块>:<函数>`，工厂接受关键字 `seed` 和 `channels`，返回接收 [B,22 或 64,1000]、输出 [B,4] logits 的模型。可显式选本目录 `models:full_control` 或 `models:complete_readout` 的完整模块路径。没有默认候选 |
| `fixed_p_recipe` | 仅 `utility` 可选。用 `lr`、`weight_decay` 和 `basis` 事前固定一个 P 的 Adam 配方，两库相同，B0 保持原配方。说明先验依据及双方适配机会。此处不执行多配置选优，已有源侧选配回执须走能绑定其来源的专用入口 |
| `minimum_gain_pp` | 按 `001`、`pn` 填各库最低有价值的 P−B0 增益，简化用途只填 `001`。结合科学价值与当地稳定性事前确定 |
| `minimum_control_gain_pp` | `controlled` 填分库相对强控制的正向最低增益。`early_mixing_001` 固定为 001 的 0.5 点 |
| `resources` | 按库给出 `fit_mib`、`audit_mib`、`fit_seconds`、`audit_seconds` 及 `basis`。由同环境、输入、配方、架构与实测上界估计，不能跨库照搬 |
| `sustained_gpu_lanes`、`closeout_seconds`、`pre_cuda_wait_seconds` | 预计可持续并行度、收尾额度、分配前设备复核时限。预计并行度不构成启动卡数门 |

任务标识、处理器、基准、两库共同适配和审计范围需要同一授权覆盖。旧单库或其他阶段的权限不能自动沿用。

有动态导入的 DSAINet 模型源码时用顶层 `candidate_sources` 补全。工厂、执行与消费源码全部进入冻结清单。按[共享运行规范](../../../prompts/TRANSACTION_RUNTIME.md)核对代码身份、技术资格、资源与运输。

```text
python -B ai4s/programs/dsainet/development_multidataset_v5/prepare_screen.py <草稿输入> <新合同草稿>
python -B scripts/ai4s/transaction.py validate-new --contract <新合同草稿>
```

以上命令只生成或校验草稿。冻结、组包、派发、回收、核验和登记均走原 Program 控制器与授权。禁止直接运行节点代替控制器。新入口的阶段标识为 `DSAINET_MULTIDATASET_V5`。Lab10 仍按原共享队列、共卡、实测遥测与 OOM 队尾重试规则处理。预检逐库验证资产、拟合样例、各臂梯度、输出与显存，基于分库预计时间和实测成本较高者、可承载设备、收尾与恢复余量复核额度。即时空闲卡数不作为计划并行度。任何一库技术失败均挡住共同科学节点。

若技术进程已完成测量，仅剩成本估算受阻，可参考[原始测量与失败节点的区分](../research/v5_early_mixing_k_20261229/budget1/review/DISPOSITION.md)。先核对原件、任务与设备身份、测量完整性和剩余额度。该例的 CPU 复核只适用于原绑定，不继承失败节点的资格，不增加预算。

## 配对、选模和判决

[固定输入与划分](cohorts.json)取自已核验的 [001 四臂](../research/dsainet-access-four-r1.yaml)与 [PhysioNet 四臂](../research/dsainet-access-pn-r1.yaml)。不继承其具体候选、判决或授权。按仅来自拟合人员的统计量逐导标准化。默认训练为单精度、Adam、学习率 0.001、权重衰减 0.0001、原始四分类 CE。组件对照保留共同配方。配方适配必须明确来源、适配机会和用途，不可隐式写入模型工厂。

| 开发库 | 原始输入和划分 | 每臂、每 seed 的监督与审计 |
|---|---|---|
| 001 | 5,184 条，9 人，22 导，九折 5 人拟合、2 人选择、1 人审计、1 人排除 | B32，选模在每人 T/E 内等权再按人等权。审计每人两会话各 288 条，9 人各出现一次 |
| pn | 9,837 条，109 人，64 导，十折固定轮转，八组拟合、一组选模、一组审计 | B128 保留尾批，按选模人等权。按实际审计人配对，109 人各出现一次，不能用十折等权代替 |

两库均完整训练 100 轮，在 15–100 轮中取源验证 raw NLL 最低点，完全同分取最早。一次单点审计。其他选点或多次目标审计需独立方案。两个 seed 各自算每人差，再对人等权，门以未经四舍五入的配对数值为准。

- 通用效用要求每个必要比较的双方在每枚 seed 上均超过 25%，P−B0 达预定均值且两枚均正。三臂优效还要 P−C 独立过门。另报 C−B0，不把对照的贡献归给 P。
- 所有必要比较均单独核对个人两枚平均退至少 5、至少 10 个百分点的人数。001 上限分别为 1、0，pn 为 12、2。两枚都退至少 10 点的人数上限为 0。pn 的动作家族与采集运行组关联，沿用两对组内准确率差均正、两对等权均值至少 +0.5 点的保护，防止仅靠识别运行组过关。
- [001 简化门](../../../_work/dsainet_architecture_deconstruction_20261224/NEXT.md)要求 P−B0 均值至少 +1 点且两枚正，P−C 均值至少 −1 点且每枚至少 −2 点。P 的注册参数不超过 C 的 35%，逐臂能力和对两个参照的个体损害都要合格。容差只回答局部可替代性，不能当统计等效、整机提速或论文机制证据。
- [001 普通早期混合专项](../research/v5_early_mixing_k_20261229/research_brief.md)固定种子 2、3，P 与 C 均为 75,613 参数。主诊断为 C−P，两个相对 B0 的实用门各为 +1 点且双枚正。前置分配的保留要求 C−B0 过门且 C−P 至少 +0.5 点和双枚正。放弃必要性要求 P−B0 过门且 P−C 每枚不低于零。每条路径各检查其两个必要方向的个人保护。只有 P−C 另达 +0.5 点且双枚正才可支持 K 优效。不得套参数节省或容差门。
- 每库独立报告改对、改坏、各人差异、去单人和去折范围、NLL、Brier、极低真类概率与分组分差。总体优效门要求两库均通过。只过一库暂停通用推广。风险越界收束该实例。只胜原生保留对应效用，专属解释仍须强控制。合格只建议扩大复核，无自动训练、换宿主或新 Claim。

涉及动作覆盖或置信度用途时，按[已验收预测的判读示例](../../../_work/independent_topics_20261229/E/REPORT.md)追查逐人逐类召回及样本数，或把最高预测概率对“首选是否正确”的二元对数损失与多类 NLL 分开看。注明受损集中在哪些人和动作。按主张选用，保留原选点与冻结判决。

## 完整性与回收

[调度器](schedule_screen.py)先读两库技术回执，再提交全部拟合。每项绑定初值、批顺序、标准化、完整选模轨迹和唯一 checkpoint。在同一设备用选中权重按原批序复读源验证，逐人（001 另分 T/E）准确率须一致，raw NLL 绝对差须小于 10⁻⁵。沿用[历史源侧复读](../development_access_pn/contract_support.py)的数值约束。失败按技术异常保留原始轨迹，不换选点、不触碰审计集。通过只说明这次源复读一致，不能证明设备或历史训练无偏。全量 [封存核验](receipts.py) 后才释放审计。任务重放检查载入状态、审计人和原行序，审计完成后沿用驱动采样确认。回收 `analysis_v1` 只传分析所需的预测、轨迹、阶段清单和技术回执，实体权重保留在源端。verified intake 后由冻结 [分析器](analyze_screen.py) 重算，不接受调用方填分数。

在原判决的 `round_result.screen_analysis` 查 `by_dataset`、`training_health` 和 `recommendation`。原始完整性异常阻断消费。恒定或重复分数、同状态同输入却输出冲突标记 `REVIEW`，暂停相关解释与复用，单类输出另列。常规入口比较本 Run，历史同一参照按可比性另查。K 专项还在发布前核对原 36 格参照重放、初值、拟合参照、随机流和掩码。其候选状态只指 K 的双重优效，论文取舍看 `screen_analysis.diagnostic` 的主差与处置，不得反转两臂。技术缺件与合格阴性分开。训练健康按早段、共同中段、末段和各自选点核对，只作诊断。

[离线检查](../../../tests/check_dsainet_multidataset_v5.py)仅使用本地标签和人员元数据、合成输入与模拟调度回执，在临时目录运行。检查命令为 `python -B ai4s/tests/check_dsainet_multidataset_v5.py`。它不执行拟合或远端操作，不能代替真实 Lab10 技术预检。
