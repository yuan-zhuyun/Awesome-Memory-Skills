[返回论文目录](../README.md)

# 发展重点与方法比较

## 2022—2024：从行动反馈到可复用经验

[ReAct](https://arxiv.org/abs/2210.03629) 把推理与环境行动连接起来；[Reflexion](https://arxiv.org/abs/2303.11366) 进一步保存文字反馈，用于后续尝试；[Voyager](https://arxiv.org/abs/2305.16291) 则把可执行代码技能作为长期资产。三者依次强调“获得反馈”“保留反馈”和“复用行动结构”，但这些能力并不自动等价于跨任务泛化。

[MemGPT](https://arxiv.org/abs/2310.08560) 从有限上下文出发引入分层记忆管理。[LoCoMo](https://arxiv.org/abs/2402.17753) 与 [LongMemEval](https://arxiv.org/abs/2410.10813) 将长期对话中的事实、时间和知识更新转为可测任务。研究由此形成两个相互关联的目标：记住交互信息，以及根据经验改善行为。

## 2025—2026年初：表示结构与经验效用分化

[A-MEM](https://arxiv.org/abs/2502.12110) 关注记忆笔记之间如何动态关联；[EverMemOS](https://arxiv.org/abs/2601.02163) 连接情景形成、语义整合与回忆；[MAGMA](https://aclanthology.org/2026.acl-long.1709/) 显式拆分时间、因果、实体与语义关系。这条路线主要改变信息组织方式。

另一条路线改变经验使用策略。[MemRL](https://arxiv.org/abs/2601.03192) 用环境反馈区分相关经验和高效用经验；[JitRL](https://arxiv.org/abs/2601.18510) 从检索轨迹估计行动优势并调整logits；[AgeMem](https://aclanthology.org/2026.acl-long.981/) 把记忆操作纳入可训练策略。对比这些方法时，必须先区分模型参数更新、外部记忆更新和推理时输出调整，避免把不同训练条件下的结果放进同一排行榜。

1月公开的[Darwinian Memory](https://proceedings.mlr.press/v306/mi26b.html) 已将GUI经验的生存值、风险抑制、变异和修剪合成自调节循环；2月的[阶段对齐子任务记忆](https://proceedings.mlr.press/v306/shen26ad.html) 则指出整任务相似并不保证分析、复现、编辑与验证阶段都能复用同一经验。生命周期与粒度应沿着这些具体近邻比较，单纯给经验加状态名或层级名不足以说明方法差异。

## 2026年2—4月：技能成为显式学习对象

[SkillRL](https://arxiv.org/abs/2602.08234) 从轨迹抽象行为技能，并让技能库与策略共同演化。[MemSkill](https://arxiv.org/abs/2602.02474) 学习的是如何提取、整合和修剪记忆的操作技能。[CoEvoSkills](https://arxiv.org/abs/2604.01687) 面向包含多个文件的技能包，以协同演化的替代验证器提供反馈。

“技能学习”因此至少包含行为策略、记忆管理程序和可执行资源包三种对象。它们的输入输出、验证方式与成本不同。统一比较应说明技能是文字、代码还是策略，如何触发调用，以及失败后如何撤回或修改。

[ALMA](https://arxiv.org/abs/2602.07755) 进一步把存储、读取与更新程序本身纳入搜索；[MemMA](https://arxiv.org/abs/2603.18718) 则以局部问答探针修复记忆。前者改变管理程序，后者改变记忆内容，两者都不能仅按“经验自演化”合并描述。2025年首次公开、2026年发表于ICLR的[MEM1](https://arxiv.org/abs/2506.15841)、[MemAgent](https://arxiv.org/abs/2507.02259) 和[MemGen](https://arxiv.org/abs/2509.24704) 分别提供紧凑推理状态、分段覆写与潜在生成记忆的训练路线。

## 2026年2—5月：从相关性管理到邻域效用与离线整合

2月的[UMEM](https://proceedings.mlr.press/v306/ye26j.html)直接训练提取与管理，用相关邻题上的有/无候选执行定义边际效用；3月的[MemMA](https://aclanthology.org/2026.emnlp-main.2339/)以合成探针修复事实覆盖；5月的[Auto-Dreamer](https://arxiv.org/abs/2605.20616v1)将跨会话整合独立为可训练模块，并用随机删除替换集的部分条目提供效用差分。它们把局部内容验证、邻域泛化和集合干预推进到不同层次。

已有这些参照后，进一步增量应落在干预粒度、分布变化、错误复用和信息保留上，而不是只增加“可信”“反思”或“巩固”的命名。UMEM的公开训练路径和公式仍有负奖及索引差异，Auto-Dreamer也有过度抽象丢关键位置的失败；低成本、可迁移与可靠维护需要分别给出测量证据。

5月底公开的[ExpWeaver](https://proceedings.mlr.press/v306/feng26i.html)将经验总结编码成同骨干隐藏向量，在每步生成中检索、聚合并门控融合，联合训练LoRA与融合参数。它扩展了文本指导之外的复用接口，但仍依赖离线文字总结和参考反馈；跨域实验保持骨干，不能直接当跨模型技能迁移。索引随模型版本变化是否稳定、逐步检索的全成本与测试库更新权限，是这一路线需要单独比较的条件。

## 2026年8—11月：读取时整理、边界控制与更强基线

[ReFind](https://arxiv.org/abs/2608.12888) 说明，对精确聊天证据检索，具有交互控制的原始记录搜索是有竞争力的基线。[JitMem](https://arxiv.org/abs/2609.27334) 保留原始轨迹，在新任务到来时生成适配记忆；[Mem++](https://arxiv.org/abs/2610.02002) 保留完整文档和版本信息，把选择留到读取阶段。它们共同挑战“写入时必须尽量总结”的默认设计，但读取成本、存储量与历史保真之间仍有取舍。

[环境探测整理](https://arxiv.org/abs/2609.11060) 将只读环境验证加入记忆整理过程。[BASM](https://aclanthology.org/2026.findings-emnlp.1141/) 强调成功经验的适用边界；[MSCE](https://aclanthology.org/2026.findings-emnlp.1637/) 研究证据支持的记忆与技能演化；[ProactAgent](https://aclanthology.org/2026.findings-emnlp.775/) 用配对续跑学习何时检索。它们支持把“存下来”之后的验证、选择和失效处理作为独立研究对象。

[预算约束研究](https://aclanthology.org/2026.emnlp-main.1657/) 在所测网页任务中发现，在线技能和记忆模块的优势可能在同总token预算下消失。这不否定所有记忆学习，但要求把模块维护、检索、额外模型调用及任务执行的总成本一起报告。[SIM](https://arxiv.org/abs/2611.18856) 则把记忆放到harness优化器中，提示持续改进还需记录修改理由及其评估条件，而不仅保留最终版本。

9月公开、10月发表于EMNLP的[LifeMem](https://arxiv.org/abs/2609.12655) 把轨迹聚类、技能提炼和持续迁移放在同一实验中。其组件对照显示，仅轨迹已提供主要收益，加入技能后仍有增量，但幅度取决于生成模型；这使“经验与技能互补”成为可以检验的命题，也要求报告内容组成和各自成本。具体数值见[全文证据对照](evidence-notes.md)。

## 2026年11—12月：更新、调用与程序切换进一步分化

[WMem](https://arxiv.org/abs/2611.41270) 预测自身记忆的信息变化并检查语义损伤；[GistPilot](https://arxiv.org/abs/2611.40860) 借用户KV概括决定直接回答或如何检索；[KuaFu-Credit](https://arxiv.org/abs/2612.01942) 处理多轮记忆构建的奖励继承和质量／惩罚混合；[TapMem](https://arxiv.org/abs/2612.01955) 将过程结束与下一程序选择分开。四者分别改变更新监督、访问策略、信用分配和程序路由，不能统一解释为同一种技能治理机制。

[PMM](https://arxiv.org/abs/2611.41408) 在多模态历史上用代码访问时间记忆和原始帧，[PGM](https://arxiv.org/abs/2611.39321) 则用完整文档的预览辅助后续选择和写入。它们支持把重要性判断推迟到读时，但成本口径不同：PGM报告全流程输入输出token，PMM组件表主要报告读取阶段各模型的输入token。研究比较应先对齐模型、信息可见性与计费范围，具体结果见[全文证据对照](evidence-notes.md)。

## 后续实验应辨别的变量

| 比较维度 | 建议对照 | 能辨别的问题 |
| --- | --- | --- |
| 经验内容 | 原始轨迹、摘要、技能、无记忆 | 收益来自压缩还是信息本身？ |
| 调用策略 | 每步检索、任务开始检索、学习触发 | 是否检索与检索什么各贡献多少？ |
| 验证条件 | 只看成功轨迹、加入失败轨迹、环境核实 | 技能是否掩盖错误前提或过时状态？ |
| 总预算 | 相同token、相同工具调用上限、相同墙钟时间 | 收益是否能由更多基础代理步骤解释？ |
| 持续性 | 固定任务分布、环境变化、历史事实修订 | 记忆是否随着累积变得过时或干扰新任务？ |
| 可迁移性 | 同模型、跨模型、跨领域 | 复用的究竟是任务特例还是通用程序？ |

这些维度是跨论文综合形成的实验组织建议，并非已经得到普适验证的结论。

## 从“是否更新模型”细化到“更新哪个模块”

2026年的方法已经难以仅用“有训练/无训练”划分。[MemRL](https://openreview.net/forum?id=FBlIaSaXnX) 更新外部经验价值，[MCMA](https://aclanthology.org/2026.findings-acl.1535/) 训练记忆副驾驶，[PEAM](https://aclanthology.org/2026.findings-emnlp.1326/) 更新技能适配器，[D2Skill](https://aclanthology.org/2026.emnlp-main.491/) 联合演化策略与技能库，[LightWM](https://proceedings.mlr.press/v306/wang26cv.html) 则把大模型归纳成本放到离线schema构建阶段。

这组对照要求同时说明任务模型、记忆管理器、技能模块和验证器各自是否训练，哪些开销发生在离线阶段，哪些会随部署任务持续增长。“任务模型冻结”“不在线调用大模型”和“全系统无需训练”应分别陈述。

[MEMOPILOT](https://proceedings.mlr.press/v306/cai26b.html) 是一个清楚的例子：任务执行LLM冻结，但记忆副驾驶通过多轮GRPO训练。其512-token记忆预算和博弈奖励提供受控测试条件，却不意味着记忆更新在开放环境中没有训练需求或预算限制。

## 评测从回答历史事实扩展到驱动行动与管理失效

[MemoryArena](https://proceedings.mlr.press/v306/he26am.html) 用相互依赖的多会话子任务，把记忆形成与后续使用连接起来；[Mem2ActBench](https://aclanthology.org/2026.acl-long.370/) 检查历史偏好与状态能否正确填入工具参数；[TimlMemBench](https://aclanthology.org/2026.findings-emnlp.507/) 进一步检验撤销、更新和使用边界；[EMemBench](https://aclanthology.org/2026.findings-emnlp.905/) 引入可验证游戏轨迹及视觉情景。

因此，研究结论至少应区分三类结果：能否回答关于过去的问题，能否据此改善新任务行动，以及旧信息失效后能否停止错误复用。只报告一个平均问答分数，无法充分支撑“记忆系统已具备持续学习能力”的结论。

[MEMAUDIT](https://arxiv.org/abs/2605.02199) 将写入选择单独审计，[WorldMemArena](https://arxiv.org/abs/2605.29341) 对写入、维护、读取与使用分阶段诊断，[The Compliance Trap](https://arxiv.org/abs/2607.10608) 进一步追踪冲突建议如何改变行动和传播错误。它们把“记忆是否有用”细化成可观察的机制和失败条件，但各自的合成数据、网页任务或有限候选包仍有适用范围。

## 从可维护产物到可验证收益

技能显式化之后，研究需要回答产物是否有益。[AutoSkill](https://arxiv.org/abs/2603.01145)把稳定用户要求外化并版本化；[EvoSkill](https://arxiv.org/abs/2603.02766)通过失败分析与验证选择演化程序；[CUA-Skill](https://arxiv.org/abs/2601.21123)展示相同库供不同模型使用的受控比较。版本、失败归因与迁移增益分别对应不同证据，不能互相替代。

[StructMemEval](https://arxiv.org/abs/2602.11243)的结构提示对照和[SkillNet-Gym](https://arxiv.org/abs/2603.04448)的节点/边完整性进一步拆开了“知道选什么”和“能否正确执行”。技能生态的评价因此需同时覆盖选择、依赖维护、执行与负迁移，尤其保留无需技能或简单检索即可完成的基线。

## 训练发生在哪里，决定了如何解释持续改进

[RetroAgent](https://arxiv.org/abs/2603.08561)更新决策策略，[Complementary RL](https://arxiv.org/abs/2603.17621)还共同训练经验提取器；[Trace2Skill](https://arxiv.org/abs/2603.25158)则冻结执行模型、离线整合外部技能。测试时不反向传播，不能抹去已有训练与采集成本，也不能据此宣称适合任意闭源接口或已解决灾难性遗忘。

迁移的方向也并非固定为强教弱。Trace2Skill提供35B经验帮助122B的实例；[SkillCraft](https://arxiv.org/abs/2603.00718)的技能作者×执行器矩阵与[EvoSkill终稿](https://proceedings.colm.cc/paper_files/paper/2026/hash/2d9a0718883f4a2eecee3c69c7213b05-Abstract-Conference.html)都表明，技能质量、任务结构和执行器兼容性共同影响结果。后者还出现明确负迁移。评价时应保留固定库、不再编辑的迁移条件，同时另测任务正确、执行成功和总预算。

## 结构需要通过工作负载与维护成本证明价值

[Corpus2Skill](https://aclanthology.org/2026.findings-emnlp.172/)显示可分主题的知识库能从导航受益，但开放域或同质表格可能不适合；[ReFind](https://arxiv.org/abs/2608.12888)说明精确聊天检索可以把语义适应留给查询控制器。[文件系统记忆研究](https://arxiv.org/abs/2607.26637)再把写入、搜索与执行分开，发现组织形状、搜索费用和答案正确性并不同步。比较图、树和文件目录时，必须匹配语料、读取工具与执行器，再计入建库和更新开销。

技能生命周期还跨越派生边界。[SkillJack](https://arxiv.org/abs/2608.03509)的代理实验提示，删除来源不自动删除已提炼产物。来源追溯、后代检查、准入评价和运行时监测因此各有职责；它们在小样本中也可能相互影响，不能假设叠加后效果单调提高。

## 整理发生的时点改变了信用与治理对象

[Hindsight Memory-PRM](https://arxiv.org/abs/2608.29605v1)在写入学习中增加条目删除校准，[JitMem](https://arxiv.org/abs/2609.27334v1)把指导生成移到当前任务，使整理奖励即时可见；[异构provider MemAgent](https://arxiv.org/abs/2609.32521v1)再把检索、注入和存储决策分开训练。它们分别改变监督信号、整理时点与决策对象，不能仅以“学会记忆”归为同一种机制。

[RD-Forget](https://arxiv.org/abs/2609.10263v1)保留历史而限制当前使用，[环境探测整理](https://arxiv.org/abs/2609.11060v1)在提交前补查真实环境，[EVOMAL](https://arxiv.org/abs/2608.25776v1)追踪派生技能的再传播。三者分别处理使用资格、写入证据和来源撤回后的后代，组合研究应保留这些边界，并计入提取、探测、训练与维护费用。详细证据见[经验信用、读取时整理与技能治理](credit-and-governance.md)。

## 历史证据开始用于约束下一次复用

[MemDream](https://arxiv.org/abs/2609.34545v1)用源内探针主动发现检索弱点；[MixUA](https://arxiv.org/abs/2611.10439v1)再把经验归入有效且允许访问的受众范围。它们说明维护不仅涉及记多少，还涉及何时检查、谁能使用；源内探针和有限隐私测试各有边界。

[SIM](https://arxiv.org/abs/2611.18856v2)将修改理由与实测留给下一阶段harness优化器，[HBT](https://arxiv.org/abs/2611.36142v1)利用收益/退化历史推断行为的决策前条件。相同起点的配对继续优化与同状态回滚比单纯保留版本提供更多证据，但分别验证完整优化过程和局部行为，不能混作普遍安全或迁移保证。[专项对照](history-and-boundaries.md)还说明[Mem++](https://arxiv.org/abs/2610.02002v1)的上下文截断与评测题集限制：可见接口、实际消费和结果分母必须统一。

## 写入选择、经验粒度与评测对象

选择性写入应同时看保留质量与后续效用。[EMA](https://aclanthology.org/2026.findings-acl.250/)表明门控可减少处理量，但全接纳在F1上仍略高；[PerMemBench](https://arxiv.org/abs/2605.25535)进一步区分知道用户真实需求的Oracle与实际可推断的门控，画像改变后旧项目结构会误导判断。存得少不自动等于存得更好。

经验的时间范围也需分清。[EMR](https://aclanthology.org/2026.acl-long.1728/)保存一次检索内的历史状态来打破重复查询；[LifeMem](https://aclanthology.org/2026.emnlp-main.1024/)则在跨任务流中组织轨迹，并把具体操作示例与抽象技能分层调用。二者都用情景经验，学习对象与迁移问题却不同。

多模态记忆的高分可能来自更好的经历、更细的字幕、更准的检索或更强的读者。[EMemBench](https://aclanthology.org/2026.findings-emnlp.905/)用固定暴露控制经历差异；[OmniMemBench](https://arxiv.org/abs/2611.41580)用覆盖和相关性诊断检索；[Memento](https://proceedings.iclr.cc/paper_files/paper/2026/hash/3b5f4587a0bdb81ecc6ce9d82320a5c2-Abstract-Conference.html)把主动回应时机与冗余一起衡量。这些控制帮助判断记忆何时改善行动，何时仅改变了观察或评分方式。

## 经验资产与任务流使“持续改进”可以分解检验

[Mem²Evolve](https://aclanthology.org/2026.acl-long.952/)把可执行资产与经验分开，补足仅保存案例无法扩展工具能力的边界。但其组件对照中工具创建贡献最大，不能把全框架收益都归于记忆。[AgentCL](https://arxiv.org/abs/2606.02461v3)进一步把可复用子任务、常规任务和独立留出任务分开，显示首遍收益、冻结记忆后的旧题重测与独立题迁移可能方向相反；积累更多经历不等于普遍能力提升。

状态治理也需要区分目标。[Memora](https://aclanthology.org/2026.findings-acl.1337/)检查回答是否避开无效信息，[PerMemSafe](https://aclanthology.org/2026.findings-acl.320/)检查风险解除及对应历史证据。保留事实演变和停止错误使用可以同时成立；这两类结果都不提供物理擦除保证。九项研究问题的证据与尚需辨别的条件见[研究主题对照](research-map.md)。
