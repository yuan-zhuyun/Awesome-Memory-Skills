# 发展脉络：从保存经历到调度行动

[README](../README.md) · [方法比较](system-comparison.md) · [数据指标](benchmark-matrix.md) · [研究洞见](insights.md)

这一发展线索围绕记忆的使用接口展开。经历保存让历史可访问，抽象组织决定读取对象，行动反馈为维护提供信号，状态协议则把操作和结果连接起来。不同工作沿这些接口并行推进，形成可组合的研究路线。

## 稿件与会议时间线

首次作者稿日期与正式发表月分别列出。已知稿件日期按年月排序；仅知正式月份的记录单独标明日期口径。表中的阅读版本与首稿时间分别保存。

| 首次稿件年月 | 正式发表月 | 工作与发展重点 | 阅读版本 |
| --- | --- | --- | --- |
| 2023-06 | 2026-04 · ICLR 2026 | [Recurrent Action Transformer with Memory](https://iclr.cc/virtual/2026/poster/10007816); 在轨迹片段前后放置读写记忆token，通过分段递归传递状态；Memory Retention Valve以旧记忆对新记忆做跨注意力筛选，结合缓存隐藏状态保留远程线索。 | 2306.09459v6 |
| 2024-12 | 2026-04 · ICLR 2026 | [Unraveling the Complexity of Memory in RL Agents: an Approach for Classification and Evaluation](https://arxiv.org/abs/2412.06531); 以代理可见上下文K与任务相关时域ξ定义记忆测试条件，区分单环境episode内的Memory DM与跨任务Meta-RL，并用受控时域检验短期及长期记忆。 | 2412.06531v2 |
| 2025-05 | 2026-04 · ICLR 2026 | [Building spatial world models from sparse transitional episodic memories](https://arxiv.org/abs/2505.13696); 以无序、离散的一步转移集合构建情景记忆，训练模型补全未见转移的起点、动作或终点；通过元学习把环境结构先验与可独立替换的经历分开。 | 2505.13696v2 |
| 2025-05 | 2026-07 · ACL 2026 | [How Memory Management Impacts LLM Agents: An Empirical Study of Experience-Following Behavior](https://aclanthology.org/2026.acl-long.27/); 控制记忆加入与删除策略，研究相似经验引导后续输出的行为，并用后续执行效用维护被多次调用的历史记录。 | 2505.16067v2 |
| 2025-05 | 2026-04 · ICLR 2026 | [Embodied Agents Meet Personalization: Investigating Challenges and Solutions Through the Lens of Memory Utilization](https://iclr.cc/virtual/2026/poster/10010718); 用相同环境目标的获取与使用两阶段任务，检验物体个人语义和用户习惯的记忆利用；分层用户画像图将个人知识独立组织后提供给规划器。 | 2505.16348v4 |
| 2025-05 | 2026-04 · ICLR 2026 | [From Single to Multi-Granularity: Toward Long-Term Memory Association and Selection of Conversational Agents](https://iclr.cc/virtual/2026/poster/10008001); MemGAS将会话、轮次、摘要与关键词等粒度关联成记忆，通过高斯混合模型连接新旧内容，以熵路由选择粒度并用LLM过滤检索结果。 | 2505.19549v2 |
| 2025-05 | 2026-04 · ICLR 2026 | [Experience-based Knowledge Correction for Robust Planning in Minecraft](https://iclr.cc/virtual/2026/poster/10009899); Adaptive Dependency Graph以成功经历修订物品依赖，Failure-aware Action Memory保存物品—动作的成败计数；动作候选经过经验分类，全体动作持续失败时触发依赖修订并重置动作历史。 | 2505.24157v3 |
| 2025-06 | 2026-07 · ACL 2026 Findings | [PersonaAgent: Bridging Memory and Action for Personalized LLM Agents](https://aclanthology.org/2026.findings-acl.1315/); 以用户专属persona提示连接情景、语义记忆与工具行动，再通过最近交互的模拟响应和真实响应之间的文字反馈更新persona。 | ACL 2026 Findings official PDF, 19 pages |
| 2025-07 | 2026-04 · ICLR 2026 | [Evaluating Memory in LLM Agents via Incremental Multi-Turn Interactions](https://proceedings.iclr.cc/paper_files/paper/2026/hash/fd1eff9dd295df50a41f2521942fa31d-Abstract.html); 将长上下文材料改造成逐块写入的多轮记忆任务，分别测准确检索、测试时学习、长程理解与选择性遗忘，并新增EventQA和FactConsolidation。 | 2507.05257v4 |
| 2025-08 | 2026-07 · Findings of ACL 2026 | [Memp: Exploring Agent Procedural Memory](https://aclanthology.org/2026.findings-acl.866/); 以Build、Retrieve和Update组织程序记忆，对照原轨迹、抽象脚本及两者结合，并在新执行后增改删记忆，测试强模型知识向弱模型的复用。 | 2508.06433v4 |
| 2025-08 | 2026-04 · ICLR 2026 | [Seeing, Listening, Remembering, and Reasoning: A Multimodal Agent with Long-Term Memory](https://iclr.cc/virtual/2026/poster/10009685); M3-Agent从视听流构建实体中心的情景和语义记忆，以多轮Search/Answer控制检索人物或事件；记忆生成与控制分别使用训练后的策略模型。 | 2508.09736v4 |
| 2025-08 | 2026-04 · ICLR 2026 | [MemoryVLA: Perceptual-Cognitive Memory in Vision-Language-Action Models for Robotic Manipulation](https://iclr.cc/virtual/2026/poster/10011504); 把当前观测的感知细节与认知语义分流到双记忆库，用跨注意力读取历史并门控融合；容量到限时合并各流中最相似的相邻条目，条件化扩散动作生成。 | 2508.19236v2 |
| 2025-09 | 2026-04 · ICLR 2026 | [JanusVLN: Decoupling Semantics and Spatiality with Dual Implicit Memory for Vision-Language Navigation](https://arxiv.org/abs/2509.22548); 分离空间几何与视觉语义编码器的历史KV状态，用初始帧和滑动窗口形成双隐式记忆；将3D先验接入语言动作推理，持续更新紧凑导航状态。 | 2509.22548v2 |
| 2025-09 | 2026-04 · ICLR 2026 | [Look Back to Reason Forward: Revisitable Memory for Long-Context LLM Agents](https://iclr.cc/virtual/2026/poster/10011811); ReMemR1将历史记忆的callback纳入当前写入过程，以非线性回访恢复早期证据，并联合最终答案奖励与稠密步骤信号训练记忆使用策略。 | 2509.23040v5 |
| 2025-09 | 2026-04 · ICLR 2026 | [Dual-Scale World Memory for LLM Agents towards Hard-Exploration Problems](https://iclr.cc/virtual/2026/poster/10008626); GLoW在全局维护高价值发现的trajectory frontier，局部以多路径Advantage Reflection比较探索经历，用文字记忆调度状态选择和后续行动。 | 2509.24116v2 |
| 2025-09 | 2026-04 · ICLR 2026 | [From f(x) and g(x) to f(g(x)): LLMs Learn New Skills in RL by Composing Old Ones](https://iclr.cc/virtual/2026/poster/10007845); 以匿名字符串函数定义原子技能，先通过RFT把函数行为内化，再以输出正确性奖励训练函数组合；用原子函数划分与嵌套深度控制技能组合、难度泛化和跨任务迁移。 | 2509.25123v3 |
| 2025-09 | 2026-04 · ICLR 2026 | [ReasoningBank: Scaling Agent Self-Evolving with Reasoning Memory](https://iclr.cc/virtual/2026/poster/10007887); 从自评成功和失败轨迹提取标题、描述与策略正文，检索后注入系统指令；MaTTS利用同题多条经历对照提炼记忆并支持后续任务。 | 2509.25140v2, 30 pages |
| 2025-10 | 2026-04 · ICLR 2026 | [Improving Code Localization with Repository Memory](https://iclr.cc/virtual/2026/poster/10011159); 从历史提交及关联issue构建事件记忆，并从高频修改文件提炼功能摘要；SearchCommit、ExamineCommit和摘要工具把具体修复先例与语义背景提供给LocAgent。 | 2510.01003v2 |
| 2025-10 | 2026-04 · ICLR 2026 | [Agentic Context Engineering: Evolving Contexts for Self-Improving Language Models](https://iclr.cc/virtual/2026/poster/10008343); Generator执行任务，Reflector提炼经验，Curator将局部增量合并到结构化playbook；通过条目级更新与去重维护可累积的上下文策略。 | 2510.04618v3 |
| 2025-10 | 2026-04 · ICLR 2026 | [ELMUR: External Layer Memory with Update/Rewrite for Long-Horizon RL Problems](https://iclr.cc/virtual/2026/poster/10008579); 每个Transformer层维护独立记忆嵌入，通过token读记忆、记忆读token的交叉注意力交互；LRU选择被改写的槽位，并用替换或凸混合更新。 | 2510.07151v2 |
| 2025-10 | 2026-04 · ICLR 2026 | [AssoMem: Scalable Memory QA with Multi-Signal Associative Retrieval](https://iclr.cc/virtual/2026/poster/10008829); 将对话话语关联到自动抽取的clue节点，形成联想记忆图，再融合相关性、重要性与时间对齐信号，以互信息驱动权重适应查询。 | 2510.10397v1 |
| 2025-10 | 2026-04 · ICLR 2026 | [Scaling up Memory for Robotic Control via Experience Retrieval](https://iclr.cc/virtual/2026/poster/10011810); 高层VLM同时预测下一子任务和待保留关键帧；对历次提名的时间索引做单链接聚类并取中位帧，将选择的视觉经历与近期观测共同交给高层规划及低层控制。 | 2510.20328v1 |
| 2025-10 | 2026-04 · ICLR 2026 | [Beyond a Million Tokens: Benchmarking and Enhancing Long-Term Memory in LLMs](https://iclr.cc/virtual/2026/poster/10006595); 构造连贯长对话与多种记忆能力问题，LIGHT结合情景索引、近期工作记忆和累积scratchpad，分别提供原始片段与归纳信息。 | 2510.27246v2, 87 pages |
| 2025-11 | 2026-04 · ICLR 2026 | [CIMemories: A Compositional Benchmark For Contextual Integrity In LLMs](https://iclr.cc/virtual/2026/poster/10008868); 用个人属性、任务目的与接收者构成情境完整性评测，将跨任务与重复生成中曾发生的属性披露，与当前任务所需信息的完整提供分别计量。 | 2511.14937v1 |
| 2025-12 | 2026-06 · CVPR 2026 | [WorldMM: Dynamic Multimodal Memory Agent for Long Video Reasoning](https://arxiv.org/abs/2512.02425); 以多时间尺度情景图、持续更新的语义知识和视觉细节组成三类记忆，代理按问题与检索历史迭代选择记忆来源及时间粒度，再将证据交给回答器。 | 2512.02425v2 |
| 2025-12 | 2026-04 · ICLR 2026 | [SkillFactory: Self-Distillation for Learning Cognitive Behaviors](https://iclr.cc/virtual/2026/poster/10006943); 从模型自己的多次解答中筛选判断正确的反思，把成功和失败尝试重排成最终成功的验证—重试轨迹；先SFT植入行为格式，再用正确性奖励GRPO训练其实际使用。 | 2512.04072v2 |
| 2025-12 | 2026-07 · Findings of ACL 2026 | [Remember Me, Refine Me: A Dynamic Procedural Memory Framework for Experience-Driven Agent Evolution](https://aclanthology.org/2026.findings-acl.829/); 从成功、失败及成败对照中提炼关键经验，以适用情景索引并重排、改写；在线选择性加入经验，并按至少5次调用后的成功效用比例维护记忆。 | ACL 2026 Findings official PDF, 20 pages |
| 2025-12 | 2026-04 · ICLR 2026 | [Memory-T1: Reinforcement Learning for Temporal Reasoning in Multi-session Agents](https://iclr.cc/virtual/2026/poster/10006811); 先预测查询时间范围并按时间与相关性缩小候选，再训练RL策略选择证据会话，用答案、证据grounding和时间一致性共同提供反馈。 | 2512.20092v1 |
| 2025-12 | 2026-04 · ICLR 2026 | [Transductive Visual Programming: Evolving Tool Libraries from Experience for Spatial Reasoning](https://iclr.cc/virtual/2026/poster/10008993); 把高质量视觉程序积累到Example Library，再聚类其中的计算模式并抽象为参数化工具；重写原例并验证后更新Tool Library，合并相近工具以维护复用接口。 | 2512.20934v1 |
| 2026-01 | 2026-12 · NeurIPS 2026 poster · accepted | [MemRL: Self-Evolving Agents via Runtime Reinforcement Learning on Episodic Memory](https://arxiv.org/abs/2601.03192); 冻结LLM，维护意图—经验—标量效用三元组；先语义门控再融合标准化相似度和Q值，按环境终局奖励以EMA更新被注入记忆的效用。 | 2601.03192v2 |
| 2026-01 | 2026-07 · ACL 2026 Findings | [MemoBrain: Executive Memory as an Agentic Brain for Reasoning](https://aclanthology.org/2026.findings-acl.127/); 把推理episode抽象成带依赖关系的thought图，以FOLD压缩已解决子轨迹，以FLUSH保留历史尝试的简要结构，调度有限工作上下文。 | ACL 2026 Findings official PDF, 17 pages |
| 2026-01 | 2026-07 · ACL 2026 Findings | [BMAM: Brain-inspired Multi-Agent Memory Framework](https://aclanthology.org/2026.findings-acl.1973/); 将情景、语义、显著性与控制组织成分工记忆子系统，以时间线、混合检索和异步巩固连接跨会话信息管理。 | 2601.20465v2, 23 pages |
| 2026-01 | 2026-07 · Findings of ACL 2026 | [AMA: Adaptive Memory via Multi-Agent Collaboration](https://aclanthology.org/2026.findings-acl.152/); Constructor构建原文、事实与情景三粒度记忆，Retriever按查询意图路由，Judge决定通过、重检索或刷新，Refresher定向维护冲突记录。 | 2601.20352v4 |
| 2026-02 | 2026-12 · NeurIPS 2026 poster · accepted | [Beyond RAG for Agent Memory: Retrieval by Decoupling and Aggregation](https://arxiv.org/abs/2602.02007); 先分解事实/约束/状态更新并保留来源，再按稀疏—语义目标组织可回溯修订分组；高层覆盖/相关性选择后以不确定性引导回读，已有检索两阶段和split/merge消融，另披露构库与推理成本。 | 2602.02007v4 |
| 2026-02 | 2026-12 · NeurIPS 2026 poster · accepted | [MemSkill: Learning and Evolving Memory Skills for Self-Evolving Agents](https://arxiv.org/abs/2602.02474); 冻结执行LLM，以PPO训练轻量控制器选择有序记忆操作技能；冻结设计器LLM依据困难问答与奖励周期性新增/修改技能，并以近期训练奖励回退。 | 2602.02474v3 |
| 2026-02 | 2026-07 · ICML 2026 | [Memora: A Harmonic Memory Representation Balancing Abstraction and Specificity](https://arxiv.org/abs/2602.03315); 用主抽象作为稳定身份归并持续更新的信息，保留具体memory value，并以多对多cue anchors提供多角度检索入口；组合语义、提示策略或GRPO策略进行预算约束读取。 | 2602.03315v2 |
| 2026-02 | 2026-12 · NeurIPS 2026 poster · accepted | [Learning to Continually Learn via Meta-learning Agentic Memory Designs](https://arxiv.org/abs/2602.07755); 元代理在可执行记忆设计档案中采样、诊断、编程与最多三次运行错误修复，搜索子模块数据库及通用读取/更新编排；静态collection/deployment协议选设计，另测固定设计跨基座及允许内容更新的分布迁移。 | 2602.07755v1 |
| 2026-02 | 2026-12 · NeurIPS 2026 poster · accepted | [SkillRL: Evolving Agents via Recursive Skill-Augmented Reinforcement Learning](https://arxiv.org/abs/2602.08234); 教师从成功与失败轨迹蒸馏通用/任务技能，通用技能常驻并检索任务技能；先SFT再GRPO更新执行策略，利用验证失败递归扩展技能库。 | 2602.08234v2 |
| 2026-02 | 2026-04 · ICLR 2026 | [MIRA: Memory-Integrated Reinforcement Learning Agent with Limited LLM Guidance](https://iclr.cc/virtual/2026/poster/10007403); 把LLM先验与高回报轨迹片段写入持续更新的记忆图，经筛选、替换和未使用节点剪枝维护；以行为匹配、子目标对齐、置信度及回报形成utility，按退火权重进入优势估计。 | 2602.17930v1 |
| 2026-03 | 2026-04 · ICLR 2026 | [AMemGym: Interactive Memory Benchmarking for Assistants in Long-Horizon Conversations](https://iclr.cc/virtual/2026/poster/10007039); 先定义用户状态、变化轨迹与问题，再让用户模拟器和被测助手互动；用总体问答、归一化记忆分数和write/read/utilization诊断连接行动与记忆。 | 2603.01966v1, 38 pages |
| 2026-03 | 2026-04 · ICLR 2026 | [Evoking User Memory: Personalizing LLM via Recollection-Familiarity Adaptive Retrieval](https://iclr.cc/virtual/2026/poster/10008269); 以候选相似分数均值和熵估计熟悉度，高熟悉度直接检索，低熟悉度进入聚类和alpha-mix查询向量扩展的Recollection分支。 | 2603.09250v1 |
| 2026-03 | 2026-07 · Findings of ACL 2026 | [CLAG: Adaptive Memory Organization via Agent-Driven Clustering for Small Language Model Agents](https://aclanthology.org/2026.findings-acl.824/); 用小模型代理将新记忆路由到语义簇，在簇内更新内容与画像；查询先选择相关簇，再检索簇内证据，以局部组织控制主题干扰。 | 2603.15421v2 |
| 2026-03 | 2026-10 · EMNLP 2026 | [Retrieval-Augmented LLM Agents: Learning to Learn from Experience](https://aclanthology.org/2026.emnlp-main.57/); 保存原始成败轨迹并检索为行动上下文，将同一检索接口纳入LoRA监督微调，比较静态/逐步检索及不同经验来源对未见任务组的适应。 | 2603.18272v2 |
| 2026-04 | 2026-04 · ICLR 2026 | [GraphPlanner: Graph Memory-Augmented Agentic Routing for Multi-Agent LLMs](https://iclr.cc/virtual/2026/poster/10008792); 用GARNet把当前workflow图和历史交互图接到共享的模型—角色节点，PPO逐步选择骨干及Planner/Executor/Summarizer角色；当前回复进入workflow，完整episode再进入历史图。 | 2604.23626v1 |
| 2026-04 | 2026-06 · CVPR 2026 | [Interactive Episodic Memory with User Feedback](https://arxiv.org/abs/2604.24893); 将第一视角视频检索扩展为问题与反馈交互，围绕初始预测片段融合用户补充线索；FALM对齐反馈与视频特征，使已有时刻定位模型能修正检索结果。 | 2604.24893v1 |
| 2026-05 | 2026-12 · NeurIPS 2026 Evaluations and Datasets Track poster · accepted | [MEMAUDIT: An Exact Package-Oracle Evaluation Protocol for Budgeted Long-Term LLM Memory Writing](https://arxiv.org/abs/2605.02199); 冻结候选表示、证据覆盖、成本和互斥组，用精确B&B及独立MILP构建写入质量分母；外部系统导出加入union候选，另用upper-pruned上界区分抽取潜力与预算选择。 | 2605.02199v1 |
| 2026-05 | 2026-07 · ACL 2026 Findings | [RecMem: Recurrence-based Memory Consolidation for Efficient and Effective Long-Running LLM Agents](https://aclanthology.org/2026.findings-acl.1619/); 先将交互原文轻量向量化存储，遇到语义相近内容持续复现后再触发情景巩固，并从原交互与情景摘要中细化语义事实。 | ACL 2026 Findings official PDF, 24 pages |
| 2026-05 | 2026-12 · NeurIPS 2026 poster · accepted | [Auto-Dreamer: Learning Offline Memory Consolidation for Language Agents](https://arxiv.org/abs/2605.20616); 冻结任务代理、写入器和检索，训练Qwen3-14B离线整合器，将选定只读区域及来源轨迹归纳为替换集。GRPO局部库效用加随机删条目Monte Carlo差分；ScienceWorld训练后转ALFWorld/WebArena，部署仅更新内容。 | 2605.20616v1 |
| 2026-05 | 2026-12 · NeurIPS 2026 poster · accepted | [Memory-R2: Fair Credit Assignment for Long-Horizon Memory-Augmented LLM Agents](https://arxiv.org/abs/2605.21768); 共享参数抽取器/管理器交替分块构建记忆，以终局全局回报加同一中间记忆起点的局部会话重采样训练；按调用长度归一化，并用8→16→32会话课程稳定优化。 | 2605.21768v1 |
| 2026-06 | 2026-07 · ICML 2026 | [AdaMEM: Test-Time Adaptive Memory for Language Agents](https://arxiv.org/abs/2606.05684); 以成功轨迹中的状态嵌入索引长期原始经历，在任务进行中生成状态特定的短期策略；按适应强度调节调用，并以离线STEP-MFT训练经验到策略的合成接口。 | PMLR306 zhang26cn official PDF |
| 2026-08 | 2026-10 · EMNLP 2026 | [MemGuard: Persisting Verifier Signals for LLM-Agent Memory Governance](https://aclanthology.org/2026.emnlp-main.423/); 把验证器的奖励、置信、标签与验证时间保留为生命周期元数据，用于记忆准入、正向经验与失败警示检索、冲突处理、摘要和归档。 | 2608.21867v1 |
| 未知；另列正式月 | 2026-06 · CVPR 2026 | [Memory-Augmented Scene Understanding and Exploration for Open-World Aerial Object-Goal Navigation](https://arxiv.org/abs/2611.38564); 把连续RGB-D观测增量写入自适应八叉树，保存已探索空间与前沿；由指令引导的场景查询和探索查询读取紧凑记忆，支持航拍对象目标导航。 | 2611.38564v1 |
| 未知；另列正式月 | 2026-07 · Findings of ACL 2026 | [Text2Mem: A Unified Memory Operation Language for Memory Operating System](https://aclanthology.org/2026.findings-acl.100/); 将自然语言意图写成包含stage、op、target、args与meta的操作契约，经验证、解析和适配执行十二种记忆操作，并用SQL断言评价目标状态。 | ACL 2026 Findings official PDF, 15 pages |

## 经历逐渐获得可复用的结构

[Experience-following](https://aclanthology.org/2026.acl-long.27/)通过准入和删除观察后续输出怎样随经验库变化。[Memp](https://aclanthology.org/2026.findings-acl.866/)把原轨迹与抽象脚本作为可比较的记忆内容，[ReasoningBank](https://iclr.cc/virtual/2026/poster/10007887)进一步从成功与失败中提炼策略说明。共同的发展重点是把“过去发生了什么”转成“当前任务可以使用什么”。

原始经历提供具体情境与行动结果，抽象策略提供更紧凑的调用对象。研究可以冻结同一批源经历，分别改变内容表示、检索策略和执行器；将任务正确、约束满足和读取成本放在一起，能够定位压缩与迁移各自的贡献。

## 组织从统一存储扩展到分层与调度

[BMAM](https://aclanthology.org/2026.findings-acl.1973/)沿记忆功能划分子系统，[CLAG](https://aclanthology.org/2026.findings-acl.824/)沿主题划分局部簇，[AMA](https://aclanthology.org/2026.findings-acl.152/)沿原文、事实与情景划分表示。[RecMem](https://aclanthology.org/2026.findings-acl.1619/)把复现作为巩固触发信号，[LIGHT](https://iclr.cc/virtual/2026/poster/10006595)把长期索引、工作记忆和scratchpad组合到查询过程。表示选择与整理时机逐渐成为两类独立的控制变量。

这些路线可以通过信息到达频率、主题交错和目标变化建立共同工作负载。在相同原始历史与总预算下，比较高频信息、稀有关键事实和持续修订的状态，可以研究分层组织怎样分配构库与查询资源。保存每轮库状态还便于观察信息在各表示之间的迁移。

## 使用结果开始决定后续维护

[ReMe](https://aclanthology.org/2026.findings-acl.829/)以持续调用后的效用参与增删维护，[MemGuard](https://aclanthology.org/2026.emnlp-main.423/)把验证标签、置信和时间嵌入生命周期。两者都把当前调用与后续可用状态联系起来，但反馈来源和决策位置各有具体定义。

为经验保存生成任务、调用情境、执行者与后续结果，可以把维护研究接到明确的使用历史。固定同一起点比较保留、改写、降权和删除，再在目标变化后重测，能够分析历史效用怎样影响当前资格与未来收益。

## 当前推理与跨任务学习形成互补时间尺度

[MemoBrain](https://aclanthology.org/2026.findings-acl.127/)调度正在进行的推理轨迹，让依赖关系和已完成子任务参与上下文压缩。[Retrieval-Augmented LLM Agents](https://aclanthology.org/2026.emnlp-main.57/)把经验检索纳入参数训练，研究执行器对记忆接口的适应。[PersonaAgent](https://aclanthology.org/2026.findings-acl.1315/)则用用户近期反馈更新persona提示，连接稳定偏好与具体工具行动。

由此可以区分当前任务的上下文管理、任务流中的外部资产演化，以及模型或提示的学习。分别冻结执行器、记忆库和管理器，再交叉改变经验生成模型，能够观察结构复用、接口兼容和训练收益。每个时间尺度都应保留其初始条件和反馈来源。

## 评测沿写入、读取、使用和状态变化展开

[MemoryAgentBench](https://proceedings.iclr.cc/paper_files/paper/2026/hash/fd1eff9dd295df50a41f2521942fa31d-Abstract.html)从增量摄入切入，覆盖检索、测试时学习、长程理解和选择性遗忘。[BEAM](https://iclr.cc/virtual/2026/poster/10006595)用连贯长历史和多能力问题展开长期使用，[AMemGym](https://iclr.cc/virtual/2026/poster/10007039)让助手参与状态演化下的互动。[Text2Mem](https://aclanthology.org/2026.findings-acl.100/)再把自然语言操作与可执行schema、SQL后置状态连在一起。

这些接口支持一条更细的评价链：信息是否暴露，写入了什么，读到了什么，怎样改变行动，以及目标状态是否达到。问题分数、环境成功、schema可执行性和状态断言分别描述链上的不同位置。将同状态的配对干预与完整任务流评价结合，可以同时研究局部机制和长期使用效果。

## 三个可开展的研究方向

| 方向 | 受控比较 | 观察量 |
| --- | --- | --- |
| 目标相关的巩固 | 固定历史，交叉改变复现阈值与抽象粒度 | 稀有条件恢复、更新响应、构库与查询成本、任务成功 |
| 可迁移的经验资产 | 固定源经历，交叉更换生成者、执行者和内容形式 | 固定库迁移、条件满足、读取成本、失效类型 |
| 反馈驱动的生命周期 | 固定起始库与状态轨迹，逐项干预写入、调用和维护 | 后续收益、信息时效、错误归因、验证与维护总费 |

这三组实验把内容、操作与使用环境逐一接起来，也给数据集选择、预算配置和复现实验留下明确接口。
