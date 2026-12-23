# 记忆系统比较：更新对象、反馈与使用过程

[README](../README.md) · [方法详解](batch-methods.md) · [数据与指标矩阵](benchmark-matrix.md) · [发展脉络](development-map.md)

记忆系统可以沿四个连续问题比较：交互怎样转成记录，记录怎样组织，当前任务怎样读取，以及使用结果怎样反馈到后续状态。把这四步展开，能够定位计算开销、信息压缩与行动收益发生的位置。

## 写入时机与表示粒度共同分配记忆预算

[RecMem](https://aclanthology.org/2026.findings-acl.1619/)先用轻量向量表示保留原交互，在语义相近内容持续复现后触发情景巩固，再从关联原文细化事实。这种安排把每轮交互的存储与昂贵的语义整理分成两个时间尺度。复现阈值直接影响构库开销，原文通道则保留低频细节的查询入口。

[BMAM](https://aclanthology.org/2026.findings-acl.1973/)把情景、语义、显著性与控制分给专门子系统，并通过时间线和检索融合处理长期信息；[CLAG](https://aclanthology.org/2026.findings-acl.824/)先把记录路由到语义簇，再进行簇内更新和读取。两者提供不同的组织接口：前者沿功能分工，后者沿主题局部性。可以在同一历史、骨干和检索预算下，记录路由、巩固与跨簇检索的成本，观察时间问题与跨主题问题怎样使用这些接口。

[AMA](https://aclanthology.org/2026.findings-acl.152/)同时维护原文、事实和情景三种粒度，由查询意图和Judge调度读取及刷新。[LIGHT](https://iclr.cc/virtual/2026/poster/10006595)则把检索到的原始片段、近期工作记忆与累积scratchpad共同交给回答模型。比较这类混合表示时，适合分别统计每条信息的原文占用、抽象占用和实际注入量，并保存压缩前后的对应关系。这样可以把表示收益接到具体回答依据和维护费用。

## 推理轨迹管理与长期复用对应不同使用尺度

[MemoBrain](https://aclanthology.org/2026.findings-acl.127/)在单任务推理中把episode转成带依赖关系的thought图，以FOLD整理已解决子轨迹，以FLUSH压缩历史尝试。它管理的是正在进行的推理过程，关键输出包括当前上下文、保留的依赖关系、搜索行动与最终答案。固定上下文窗口和检索接口后，任务正确率、调用数与记忆副驾驶开销可以共同解释效果。

[Memp](https://aclanthology.org/2026.findings-acl.866/)把已完成经历保留为原轨迹、抽象脚本或二者结合，再用于新的环境任务；[ReasoningBank](https://iclr.cc/virtual/2026/poster/10007887)从自评成败轨迹提炼策略说明并持续加入经验库。它们把任务之间的知识转移显式化。一个清楚的对照是冻结同一批经历，分别给执行器原轨迹、策略描述和可执行程序，再按条件满足、成功率、步骤和读取预算评价后续任务。

## 使用反馈连接准入、维护与验证

[Experience-following](https://aclanthology.org/2026.acl-long.27/)研究记忆加入与删除怎样改变后续输出，并利用多次调用后的结果维护记录。[ReMe](https://aclanthology.org/2026.findings-acl.829/)进一步把成败对照提炼、情景索引、重排和改写接到持续使用反馈上。维护阈值、检索上下文与任务顺序因此成为实验变量；同一条记录的调用次数和成功次数应随版本一起保存。

[MemGuard](https://aclanthology.org/2026.emnlp-main.423/)把奖励、置信、验证标签和验证时间写入生命周期元数据，为准入、正向经验和失败警示提供可追溯信号。它的verifier-only对照以及评判器替换实验，提供了区分验证收益与治理收益的具体接口。比较时可固定同一执行器和任务流，逐项增加验证、存储与生命周期规则，再记录后续任务收益和各阶段费用。

## 参数更新与外部状态更新分别记录

[Retrieval-Augmented LLM Agents](https://aclanthology.org/2026.emnlp-main.57/)将轨迹检索接口纳入LoRA监督微调，参数训练数据、检索索引和评测任务分别影响结果。[PersonaAgent](https://aclanthology.org/2026.findings-acl.1315/)更新用户专属persona提示，以近期真实响应的文字反馈调整行动。[Text2Mem](https://aclanthology.org/2026.findings-acl.100/)则将记忆操作写成有stage、op、target、args和meta的契约，并通过SQL后置状态断言检查效果。

这三类工作分别暴露模型参数、提示状态和存储状态三个控制对象。复用同一套“训练开销”或“记忆准确率”概括它们，会丢失关键的实验接口。更有用的记录方式是保存更新前状态、触发反馈、实际执行操作和更新后状态，并为每个对象指定独立的评价量。

## 方法接口总表

下面按写入、组织、行动与验证接口比较。每篇的方法细节、具体模型和所读版本见[逐篇方法与实验条件](batch-methods.md)。

| 工作 | 更新或评价接口 | 核心对照 |
| --- | --- | --- |
| [Evaluating Memory in LLM Agents via Incremental Multi-Turn Interactions](https://proceedings.iclr.cc/paper_files/paper/2026/hash/fd1eff9dd295df50a41f2521942fa31d-Abstract.html) | 增量写入与多能力问答 | 按能力与历史长度分组 |
| [Memp: Exploring Agent Procedural Memory](https://aclanthology.org/2026.findings-acl.866/) | 原轨迹/脚本的构建、检索与更新 | 约束满足、成功率与步骤 |
| [Remember Me, Refine Me: A Dynamic Procedural Memory Framework for Experience-Driven Agent Evolution](https://aclanthology.org/2026.findings-acl.829/) | 经验提炼、重排、改写与效用维护 | 构库与部署，Avg@4与Pass@4 |
| [How Memory Management Impacts LLM Agents: An Empirical Study of Experience-Following Behavior](https://aclanthology.org/2026.acl-long.27/) | 记忆准入与使用后删除 | 初始库、评判器与任务顺序 |
| [MemGuard: Persisting Verifier Signals for LLM-Agent Memory Governance](https://aclanthology.org/2026.emnlp-main.423/) | 验证元数据驱动的记忆生命周期 | 验证器、治理规则与累计费用 |
| [Retrieval-Augmented LLM Agents: Learning to Learn from Experience](https://aclanthology.org/2026.emnlp-main.57/) | 原轨迹检索与LoRA监督微调 | 训练数据、索引与评测组 |
| [CLAG: Adaptive Memory Organization via Agent-Driven Clustering for Small Language Model Agents](https://aclanthology.org/2026.findings-acl.824/) | 主题簇内组织与分层读取 | 路由、证据召回与回答 |
| [AMA: Adaptive Memory via Multi-Agent Collaboration](https://aclanthology.org/2026.findings-acl.152/) | 多粒度记忆、查询路由与刷新 | Judge、检索轮次与输入预算 |
| [Text2Mem: A Unified Memory Operation Language for Memory Operating System](https://aclanthology.org/2026.findings-acl.100/) | 类型化操作契约与状态执行 | schema可执行性与SQL断言满足 |
| [BMAM: Brain-inspired Multi-Agent Memory Framework](https://aclanthology.org/2026.findings-acl.1973/) | 分工子系统、时间线与混合检索 | 独立用户重置与组内持续历史 |
| [RecMem: Recurrence-based Memory Consolidation for Efficient and Effective Long-Running LLM Agents](https://aclanthology.org/2026.findings-acl.1619/) | 轻量存储、复现触发巩固与语义细化 | 每对话构库与每问题查询 |
| [PersonaAgent: Bridging Memory and Action for Personalized LLM Agents](https://aclanthology.org/2026.findings-acl.1315/) | 用户persona、记忆与工具行动 | 历史profile、反馈时点与最终测试 |
| [MemoBrain: Executive Memory as an Agentic Brain for Reasoning](https://aclanthology.org/2026.findings-acl.127/) | 依赖图、FOLD与FLUSH工作记忆 | 上下文窗口、搜索调用与任务成功 |
| [ReasoningBank: Scaling Agent Self-Evolving with Reasoning Memory](https://iclr.cc/virtual/2026/poster/10007887) | 成败策略提炼与MaTTS经验扩展 | 同题额外轨迹与后续任务复用 |
| [AMemGym: Interactive Memory Benchmarking for Assistants in Long-Horizon Conversations](https://iclr.cc/virtual/2026/poster/10007039) | 状态蓝图、互动和阶段诊断 | 状态暴露、write/read/utilization |
| [Beyond a Million Tokens: Benchmarking and Enhancing Long-Term Memory in LLMs](https://iclr.cc/virtual/2026/poster/10006595) | 长历史探测与LIGHT多通道记忆 | 共享历史、能力分项与全阶段成本 |
| [Agentic Context Engineering: Evolving Contexts for Self-Improving Language Models](https://iclr.cc/virtual/2026/poster/10008343) | Generator执行任务，Reflector提炼经验，Curator将局部增量合并到结构化playbook；通过条目级更新与去重维护可累积的上下文策略。 | 相同权重与任务顺序下比较整体改写、局部合并及阶段费用 |
| [AssoMem: Scalable Memory QA with Multi-Signal Associative Retrieval](https://iclr.cc/virtual/2026/poster/10008829) | 将对话话语关联到自动抽取的clue节点，形成联想记忆图，再融合相关性、重要性与时间对齐信号，以互信息驱动权重适应查询。 | 固定候选、标注校准划分与生成训练，比较相关性、重要性和时间信号 |
| [Embodied Agents Meet Personalization: Investigating Challenges and Solutions Through the Lens of Memory Utilization](https://iclr.cc/virtual/2026/poster/10010718) | 用相同环境目标的获取与使用两阶段任务，检验物体个人语义和用户习惯的记忆利用；分层用户画像图将个人知识独立组织后提供给规划器。 | 配对环境目标，分别干预个人引用、检索经历与画像关系 |
| [Evoking User Memory: Personalizing LLM via Recollection-Familiarity Adaptive Retrieval](https://iclr.cc/virtual/2026/poster/10008269) | 以候选相似分数均值和熵估计熟悉度，高熟悉度直接检索，低熟悉度进入聚类和alpha-mix查询向量扩展的Recollection分支。 | 固定向量库与topK，比较直接检索、扩展和自适应门控 |
| [From Single to Multi-Granularity: Toward Long-Term Memory Association and Selection of Conversational Agents](https://iclr.cc/virtual/2026/poster/10008001) | MemGAS将会话、轮次、摘要与关键词等粒度关联成记忆，通过高斯混合模型连接新旧内容，以熵路由选择粒度并用LLM过滤检索结果。 | 固定注入token、候选规模和温度，比较粒度关联及路由 |
| [Look Back to Reason Forward: Revisitable Memory for Long-Context LLM Agents](https://iclr.cc/virtual/2026/poster/10011811) | ReMemR1将历史记忆的callback纳入当前写入过程，以非线性回访恢复早期证据，并联合最终答案奖励与稠密步骤信号训练记忆使用策略。 | 按相同问题扩充干扰文档，比较回访命中与最终正确性 |
| [Memory-T1: Reinforcement Learning for Temporal Reasoning in Multi-session Agents](https://iclr.cc/virtual/2026/poster/10006811) | 先预测查询时间范围并按时间与相关性缩小候选，再训练RL策略选择证据会话，用答案、证据grounding和时间一致性共同提供反馈。 | 分别记录时间解析、候选召回、会话选择及答案 |
| [Seeing, Listening, Remembering, and Reasoning: A Multimodal Agent with Long-Term Memory](https://iclr.cc/virtual/2026/poster/10009685) | M3-Agent从视听流构建实体中心的情景和语义记忆，以多轮Search/Answer控制检索人物或事件；记忆生成与控制分别使用训练后的策略模型。 | 固定实体映射与视频，比较视觉、声音和联合证据及控制轮次 |
| [Dual-Scale World Memory for LLM Agents towards Hard-Exploration Problems](https://iclr.cc/virtual/2026/poster/10008626) | GLoW在全局维护高价值发现的trajectory frontier，局部以多路径Advantage Reflection比较探索经历，用文字记忆调度状态选择和后续行动。 | 固定有效行动、状态访问和环境步数，比较全局前沿与局部反思 |
| [Transductive Visual Programming: Evolving Tool Libraries from Experience for Spatial Reasoning](https://iclr.cc/virtual/2026/poster/10008993) | 把高质量视觉程序积累到Example Library，再聚类其中的计算模式并抽象为参数化工具；重写原例并验证后更新Tool Library，合并相近工具以维护复用接口。 | 固定例库、工具库与生成预算，比较同题更新和冻结库迁移 |
| [Experience-based Knowledge Correction for Robust Planning in Minecraft](https://iclr.cc/virtual/2026/poster/10009899) | Adaptive Dependency Graph以成功经历修订物品依赖，Failure-aware Action Memory保存物品—动作的成败计数；动作候选经过经验分类，全体动作持续失败时触发依赖修订并重置动作历史。 | 固定控制器和初始计划，逐项比较依赖、动作记忆与停滞恢复 |
| [Improving Code Localization with Repository Memory](https://iclr.cc/virtual/2026/poster/10011159) | 从历史提交及关联issue构建事件记忆，并从高频修改文件提炼功能摘要；SearchCommit、ExamineCommit和摘要工具把具体修复先例与语义背景提供给LocAgent。 | 固定定位器与时间截断，比较历史事件、功能摘要及历史丰富度 |
| [ELMUR: External Layer Memory with Update/Rewrite for Long-Horizon RL Problems](https://iclr.cc/virtual/2026/poster/10008579) | 每个Transformer层维护独立记忆嵌入，通过token读记忆、记忆读token的交叉注意力交互；LRU选择被改写的槽位，并用替换或凸混合更新。 | 固定示范和训练预算，交叉比较训练窗口、记忆槽位与测试延迟 |
| [CIMemories: A Compositional Benchmark For Contextual Integrity In LLMs](https://iclr.cc/virtual/2026/poster/10008868) | 用个人属性、任务目的与接收者构成情境完整性评测，将跨任务与重复生成中曾发生的属性披露，与当前任务所需信息的完整提供分别计量。 | 固定profile与标注，分别变更任务组合和生成次数 |
| [MemoryVLA: Perceptual-Cognitive Memory in Vision-Language-Action Models for Robotic Manipulation](https://iclr.cc/virtual/2026/poster/10011504) | 把当前观测的感知细节与认知语义分流到双记忆库，用跨注意力读取历史并门控融合；容量到限时合并各流中最相似的相邻条目，条件化扩散动作生成。 | 固定观测和示范，对照双流读取、门控与相邻合并 |
| [Recurrent Action Transformer with Memory](https://iclr.cc/virtual/2026/poster/10007816) | 在轨迹片段前后放置读写记忆token，通过分段递归传递状态；Memory Retention Valve以旧记忆对新记忆做跨注意力筛选，结合缓存隐藏状态保留远程线索。 | 固定离线数据与窗口，对照MRV及测试延迟 |
| [Scaling up Memory for Robotic Control via Experience Retrieval](https://iclr.cc/virtual/2026/poster/10011810) | 高层VLM同时预测下一子任务和待保留关键帧；对历次提名的时间索引做单链接聚类并取中位帧，将选择的视觉经历与近期观测共同交给高层规划及低层控制。 | 固定窗口与控制器，对照关键帧、均匀历史和标注预算 |
| [MIRA: Memory-Integrated Reinforcement Learning Agent with Limited LLM Guidance](https://iclr.cc/virtual/2026/poster/10007403) | 把LLM先验与高回报轨迹片段写入持续更新的记忆图，经筛选、替换和未使用节点剪枝维护；以行为匹配、子目标对齐、置信度及回报形成utility，按退火权重进入优势估计。 | 固定PPO与交互预算，对照图utility、来源和退火 |
| [GraphPlanner: Graph Memory-Augmented Agentic Routing for Multi-Agent LLMs](https://iclr.cc/virtual/2026/poster/10008792) | 用GARNet把当前workflow图和历史交互图接到共享的模型—角色节点，PPO逐步选择骨干及Planner/Executor/Summarizer角色；当前回复进入workflow，完整episode再进入历史图。 | 固定图可见性、任务划分与骨干池，对照workflow和历史图 |
| [SkillFactory: Self-Distillation for Learning Cognitive Behaviors](https://iclr.cc/virtual/2026/poster/10006943) | 从模型自己的多次解答中筛选判断正确的反思，把成功和失败尝试重排成最终成功的验证—重试轨迹；先SFT植入行为格式，再用正确性奖励GRPO训练其实际使用。 | 固定基座、采样和RL，比较行为格式准备与训练阶段 |
| [From f(x) and g(x) to f(g(x)): LLMs Learn New Skills in RL by Composing Old Ones](https://iclr.cc/virtual/2026/poster/10007845) | 以匿名字符串函数定义原子技能，先通过RFT把函数行为内化，再以输出正确性奖励训练函数组合；用原子函数划分与嵌套深度控制技能组合、难度泛化和跨任务迁移。 | 固定Stage1与题目，比较RL/RFT和组合激励 |
| [WorldMM: Dynamic Multimodal Memory Agent for Long Video Reasoning](https://arxiv.org/abs/2512.02425) | 以多时间尺度情景图、持续更新的语义知识和视觉细节组成三类记忆，代理按问题与检索历史迭代选择记忆来源及时间粒度，再将证据交给回答器。 | 五个多选问答基准为EgoLifeQA、Ego-R1 Bench、HippoVlog、LVBench和Video-MME long。GPT-5-mini构建文字记忆，VLM2Vec-V2编码视觉；GPT-5或Qwen3-VL-8B担当检索与回答。EgoLifeQA使用30秒、3分钟、10分钟和1小时时间尺度。 |
| [Memory-Augmented Scene Understanding and Exploration for Open-World Aerial Object-Goal Navigation](https://arxiv.org/abs/2611.38564) | 把连续RGB-D观测增量写入自适应八叉树，保存已探索空间与前沿；由指令引导的场景查询和探索查询读取紧凑记忆，支持航拍对象目标导航。 | UAV-ON含14个环境与1270目标对象；10000训练episode来自10个环境，1000测试episode覆盖训练环境及4个留出环境。OpenVLA骨干结合DINOv2/SigLIP和LLaMA-2 7B；144个查询由128场景与16探索查询组成。 |
| [Interactive Episodic Memory with User Feedback](https://arxiv.org/abs/2604.24893) | 将第一视角视频检索扩展为问题与反馈交互，围绕初始预测片段融合用户补充线索；FALM对齐反馈与视频特征，使已有时刻定位模型能修正检索结果。 | 由Ego4D-NLQ、GoalStep和HD-EPIC构造Ego4D-QnF、GoalStep-QnF及HD-EPIC-QnF；后两者以步骤描述/叙事生成查询。任务专家先用NaQ及Ego4D NLQ预训练，有无FALM均使用相同QnF训练数据；视频按16帧clip编码。 |
| [Memora: A Harmonic Memory Representation Balancing Abstraction and Specificity](https://arxiv.org/abs/2602.03315) | 用主抽象作为稳定身份归并持续更新的信息，保留具体memory value，并以多对多cue anchors提供多角度检索入口；组合语义、提示策略或GRPO策略进行预算约束读取。 | GPT-4.1-mini用于构库、回答与提示策略检索，固定生成seed 42。S/P主表评价完整LoCoMo与LongMemEval-S 500问；GRPO另划LoCoMo训练/测试，并只报该测试子集。二者的样本范围与训练权限分别记录。 |
| [JanusVLN: Decoupling Semantics and Spatiality with Dual Implicit Memory for Vision-Language Navigation](https://arxiv.org/abs/2509.22548) | 分离空间几何与视觉语义编码器的历史KV状态，用初始帧和滑动窗口形成双隐式记忆；将3D先验接入语言动作推理，持续更新紧凑导航状态。 | Qwen2.5-VL 7B结合VGGT，冻结两编码器，训练LLM与投影层1 epoch；初始/滑动窗口为8/48帧。R2R-CE和RxR-CE使用Matterport3D/Habitat；额外数据配置含155K条ScaleVLN轨迹，与基础训练配置分列。 |
| [Building spatial world models from sparse transitional episodic memories](https://arxiv.org/abs/2505.13696) | 以无序、离散的一步转移集合构建情景记忆，训练模型补全未见转移的起点、动作或终点；通过元学习把环境结构先验与可独立替换的经历分开。 | 记忆bank按连通覆盖构造，网格实验额外采用最小覆盖以检验极少信息；方法也测试非最小bank。比较Transformer、LSTM、Mamba及接收最小连续轨迹的TEM-T，分别记录先验训练与新环境记忆更新。 |
| [AdaMEM: Test-Time Adaptive Memory for Language Agents](https://arxiv.org/abs/2606.05684) | 以成功轨迹中的状态嵌入索引长期原始经历，在任务进行中生成状态特定的短期策略；按适应强度调节调用，并以离线STEP-MFT训练经验到策略的合成接口。 | ALFWorld seen140/unseen134，WebShop报告0–100 Task Score；HotpotQA为500问跨episode搜索，每问最多15推理步或3 episodes。主表训练外适应与STEP-MFT分列，三个独立运行报告均值和std；长期经历含on/off-policy来源。 |
| [Unraveling the Complexity of Memory in RL Agents: an Approach for Classification and Evaluation](https://arxiv.org/abs/2412.06531) | 以代理可见上下文K与任务相关时域ξ定义记忆测试条件，区分单环境episode内的Memory DM与跨任务Meta-RL，并用受控时域检验短期及长期记忆。 | 实验使用Passive T-Maze、Minigrid-Memory、POPGym Autoencode与RepeatPrevious；在线比较DTQN、DQN-GPT-2、SAC-GPT-2，离线比较DT与BC-LSTM。固定/可变走廊长度与K分开设置，按任务奖励及成功表现评价。 |
| [MemRL: Self-Evolving Agents via Runtime Reinforcement Learning on Episodic Memory](https://arxiv.org/abs/2601.03192) | 冻结LLM，维护意图—经验—标量效用三元组；先语义门控再融合标准化相似度和Q值，按环境终局奖励以EMA更新被注入记忆的效用。 | HLE2500题运行时十轮；OS/DB/BigCodeBench描述7:3切分，表9总量与实际切分数需区分；ALF3553经验→140 valid_seen；Mean CSR0.798、Last SR0.772、FR0.041，各基准基座分开 |
| [Beyond RAG for Agent Memory: Retrieval by Decoupling and Aggregation](https://arxiv.org/abs/2602.02007) | 先分解事实/约束/状态更新并保留来源，再按稀疏—语义目标组织可回溯修订分组；高层覆盖/相关性选择后以不确定性引导回读，已有检索两阶段和split/merge消融，另披露构库与推理成本。 | LoCoMo可答四类BLEU1/F1，PerLTQA en_v2另ROUGE-L；Qwen3-8B/Llama3.1-8B/GPT5nano；Qwen LoCoMo F143.98对Nemori40.88，4711.29对7754.66推理token；停split/merge F138.59/重分配0%，完整43.98/44.91%；构库421.91K另计；黑箱熵代理按原文GPT4.1mini，当前包主公开Llama路径 |
| [MemSkill: Learning and Evolving Memory Skills for Self-Evolving Agents](https://arxiv.org/abs/2602.02474) | 冻结执行LLM，以PPO训练轻量控制器选择有序记忆操作技能；冻结设计器LLM依据困难问答与奖励周期性新增/修改技能，并以近期训练奖励回退。 | LoCoMo排除adversarial，6/2/2会话，LJ53.82/54.14；LME-S非拒答子样本；ALF Seen/Unseen含示范及无示范另表；Hotpot多文档；LLaMA3.3-70B训练、Qwen3Next80B迁移 |
| [Learning to Continually Learn via Meta-learning Agentic Memory Designs](https://arxiv.org/abs/2602.07755) | 元代理在可执行记忆设计档案中采样、诊断、编程与最多三次运行错误修复，搜索子模块数据库及通用读取/更新编排；静态collection/deployment协议选设计，另测固定设计跨基座及允许内容更新的分布迁移。 | ALFWorld/TextWorld/Baba Is AI/MiniHack；学习/测试再各半构库与部署；11搜索步43设计，GPT5元代理/nano执行；部署3次mean±SE；nano总体12.3对6.1，mini迁移53.9对41.1为百分点差；ALF seen70构库→unseen动态部署84.1，非固定库零样本 |
| [SkillRL: Evolving Agents via Recursive Skill-Augmented Reinforcement Learning](https://arxiv.org/abs/2602.08234) | 教师从成功与失败轨迹蒸馏通用/任务技能，通用技能常驻并检索任务技能；先SFT再GRPO更新执行策略，利用验证失败递归扩展技能库。 | Qwen2.5-7B；o3蒸馏/SFT；ALFWorld SR89.9、WebShop SR72.7；搜索NQ/Hotpot训练与域外问答分开；ALF7500/Web2400 SFT示例、8H100约30h全流程 |
| [MEMAUDIT: An Exact Package-Oracle Evaluation Protocol for Budgeted Long-Term LLM Memory Writing](https://arxiv.org/abs/2605.02199) | 冻结候选表示、证据覆盖、成本和互斥组，用精确B&B及独立MILP构建写入质量分母；外部系统导出加入union候选，另用upper-pruned上界区分抽取潜力与预算选择。 | 精确小包500seed；B&B对MILP1200/1200目标值一致；Natural200经100严格裁决保留87；人类1975覆盖单元审计、1813共识单元人类/Geminiκ0.863；Mem0/Letta/A-Mem导出，B30/60/100 |
| [Auto-Dreamer: Learning Offline Memory Consolidation for Language Agents](https://arxiv.org/abs/2605.20616) | 冻结任务代理、写入器和检索，训练Qwen3-14B离线整合器，将选定只读区域及来源轨迹归纳为替换集。GRPO局部库效用加随机删条目Monte Carlo差分；ScienceWorld训练后转ALFWorld/WebArena，部署仅更新内容。 | 在线空库流ALFWorld274/ScienceWorld660/WebArena117题，起始top3/1500token且每8步刷新top1。SR60.2/41.1/52.3%，末库10954/6947/927token；相同B0单次整合ALF72.7/Sci44.3另协议。训练200step×batch16/G8，8H100；部署Qwen3.5-9B或Gemini3flash |
| [Memory-R2: Fair Credit Assignment for Long-Horizon Memory-Augmented LLM Agents](https://arxiv.org/abs/2605.21768) | 共享参数抽取器/管理器交替分块构建记忆，以终局全局回报加同一中间记忆起点的局部会话重采样训练；按调用长度归一化，并用8→16→32会话课程稳定优化。 | LoCoMo会话2/1/7，训练2会话328QA；LongMemEval-oracle/-s、MSC-Self-Instruct、MemBench；主Qwen2.5-7B F1/B1/J=50.60/44.01/80.99；固定GPT-OSS答题器消融49.67/43.77/87.10、M-Fail6.72%；三次报告运行非明示独立训练seed |

## 一次可比较的实验运行需要保存什么

| 环节 | 运行记录 | 对应研究问题 |
| --- | --- | --- |
| 任务进入 | 任务ID、顺序、历史可见范围、起始记忆版本 | 什么经历影响了当前任务？ |
| 写入与巩固 | 原交互、候选抽象、触发条件、写入操作 | 信息频率与抽象粒度怎样分配计算？ |
| 检索与注入 | 候选集合、排序、选中记录、注入token | 哪些可用记录实际进入执行器？ |
| 执行与评判 | 工具行动、环境结果、自评和独立评判 | 经验怎样转成行动，反馈来自何处？ |
| 维护与迁移 | 记录版本、累计调用、更新/退役事件、目标执行器 | 历史效用怎样随状态与执行者变化？ |
| 成本 | 构库、嵌入、检索、重排、验证、执行、维护 | 性能收益对应多少累计资源？ |

这些记录支持两组互补比较：在同一起点干预具体记忆操作，以及在相同总预算下比较完整任务流。前者定位操作与结果的联系，后者评价部署过程的综合收益。


## 程序经历与历史变更提供可追踪的复用对象

[TVP](https://iclr.cc/virtual/2026/poster/10008993)保留生成程序、执行轨迹及视觉judge反馈，再将同类解法抽象为参数化函数。[Repository Memory](https://iclr.cc/virtual/2026/poster/10011159)使用目标时间之前的真实提交、关联issue和功能摘要，为定位器提供历史先例。前者可沿原例重写验证函数抽象，后者可沿时间截断和全目标文件覆盖检验检索价值；经历来源、维护费用及迁移任务分别保存。

## 外部图修订与嵌入槽位更新提供两类控制量

[XENON](https://iclr.cc/virtual/2026/poster/10009899)以物品—动作的成败计数连接依赖图修订，[ELMUR](https://iclr.cc/virtual/2026/poster/10008579)以逐层槽位、LRU和更新混合系数控制长期信息。固定控制器可以研究前者的知识修订；固定示范和训练窗口可以研究后者的记忆读写。图边、动作尝试、槽位更新和测试延迟因而各有明确的统计与干预位置。


## 视觉经历的维护目标可以落到后续行动

[MemoryVLA](https://iclr.cc/virtual/2026/poster/10011504)以双流特征、门控和相邻合并维护表征，[MemER](https://iclr.cc/virtual/2026/poster/10011810)以关键帧提名和时间聚类保留经历。位置、动作进展和计数提供不同的检验目标。[RATE](https://iclr.cc/virtual/2026/poster/10007816)的分段读写与MRV则把线索保持放在离线策略学习中。比较时同时固定示范/离线数据、可见历史、执行器和读取预算，分别测记忆保持与行动结果。

## 反馈可以作用于内容使用、优势估计和技能准备

[CIMemories](https://iclr.cc/virtual/2026/poster/10008868)按属性披露和任务完整性测量共享记忆；[MIRA](https://iclr.cc/virtual/2026/poster/10007403)把图utility送入退火的优势估计；[GraphPlanner](https://iclr.cc/virtual/2026/poster/10008792)通过历史图和workflow图控制模型—角色选择。[SkillFactory](https://iclr.cc/virtual/2026/poster/10006943)与[函数组合研究](https://iclr.cc/virtual/2026/poster/10007845)提供行为格式准备和组合激励的分阶段对照。各方法的标注来源、更新对象与结果时间窗分别列示，可以把外部经历、策略训练和后续使用连接起来。
