# 来源索引

[论文目录](../README.md)

## AAAI 2024

- **[2023-08] ExpeL: LLM Agents Are Experiential Learners** · AAAI 2024 · [Paper](https://arxiv.org/abs/2308.10144) · [PDF](https://arxiv.org/pdf/2308.10144) · [Code](https://github.com/LeapLabTHU/ExpeL)
  从训练任务的成功与失败经验提取文字insight，再在新任务中检索复用。

## ACL 2024

- **[2024-02] Evaluating Very Long-Term Conversational Memory of LLM Agents** · ACL 2024 · [Paper](https://arxiv.org/abs/2402.17753) · [PDF](https://arxiv.org/pdf/2402.17753) · [Code](https://github.com/snap-research/locomo)
  以长时间、多会话对话测试问答、事件总结与多模态响应。

## ACL 2026

- **[2026-07 · 会期/发表月] Mem2ActBench: A Benchmark for Evaluating Long-Term Memory Utilization in Task-Oriented Autonomous Agents** · ACL 2026 · [Paper](https://aclanthology.org/2026.acl-long.370/) · [PDF](https://aclanthology.org/2026.acl-long.370.pdf) · [Code](https://github.com/Cantaloupe-M/Mem2ActBench)
  以ToolACE/BFCL及OASST1重建历史，生成带来源的事实演化链并反向构造省略关键参数的工具请求，分离检索、参数装配、工具选择及交互澄清诊断。

- **[2026-04] Mem2Evolve: Towards Self-Evolving Agents via Co-Evolutionary Capability Expansion and Experience Distillation** · ACL 2026 · [Paper](https://aclanthology.org/2026.acl-long.952/) · [PDF](https://aclanthology.org/2026.acl-long.952.pdf)
  经验记忆指导工具与专家资产的创建和复用，执行后分别保留验证资产与成功/失败经验。

- **[2026-04] ImplicitMemBench: Measuring Unconscious Behavioral Adaptation in Large Language Models** · ACL 2026 · [Paper](https://aclanthology.org/2026.acl-long.1301/) · [PDF](https://aclanthology.org/2026.acl-long.1301.pdf) · [Code](https://github.com/qinchonghanzuibang/ImplicitMemBench)
  从“能否回忆”转向“能否在干扰后首次正确行动”，区分三类行为适应。

- **[2026-01] MAGMA: A Multi-Graph based Agentic Memory Architecture for AI Agents** · ACL 2026 · [Paper](https://aclanthology.org/2026.acl-long.1709/) · [PDF](https://aclanthology.org/2026.acl-long.1709.pdf) · [Code](https://github.com/FredJiang0324/MAGMA)
  以共享事件节点上的语义/时间/LLM推断因果/实体关系构建多视图记忆；意图路由、RRF锚点和启发式beam遍历再线性化；快路径索引与慢路径关系巩固分离，已有删关系/删路由及单图对照。

- **[2026-01] EverMemOS: A Self-Organizing Memory Operating System for Structured Long-Horizon Reasoning** · ACL 2026 · [Paper](https://aclanthology.org/2026.acl-long.2125/) · [PDF](https://aclanthology.org/2026.acl-long.2125.pdf) · [Code](https://github.com/EverMind-AI/EverMemOS)
  对话形成含episode/原子事实/限时foresight的MemCell，按语义/时间及冲突门限在线聚成MemScene并更新画像；场景引导检索与充分性判断/改写；正式版另有聚类和画像消融及按阶段token核算。

- **[2026-01] Agentic Memory: Learning Unified Long-Term and Short-Term Memory Management for Large Language Model Agents** · ACL 2026 · [Paper](https://aclanthology.org/2026.acl-long.981/) · [PDF](https://aclanthology.org/2026.acl-long.981.pdf) · [Code](https://github.com/y1y5/AgeMem)
  把LTM增改删与STM检索/摘要/过滤纳入同一参数化策略；HotpotQA三阶段暴露—干扰—任务课程和逐步GRPO训练，两骨干跨五基准测试，正式版另加基线ST/RL增强对照。

- **[2025-08] Memory-R1: Enhancing Large Language Model Agents to Manage and Utilize Memories via Reinforcement Learning** · ACL 2026 · [Paper](https://aclanthology.org/2026.acl-long.583/) · [PDF](https://aclanthology.org/2026.acl-long.583.pdf) · [Code](https://github.com/yansikuan/memory-r1)
  用终局问答奖励分别训练CRUD记忆管理器和记忆蒸馏答案代理，PPO/GRPO交替冻结另一组件；可用少量QA监督学习存储及利用。

- **[2025-05] How Memory Management Impacts LLM Agents: An Empirical Study of Experience-Following Behavior** · ACL 2026 · [Paper](https://aclanthology.org/2026.acl-long.27/) · [PDF](https://arxiv.org/pdf/2505.16067) · [Code](https://github.com/yuplin2333/agent_memory_manage)
  控制记忆加入与删除策略，研究相似经验引导后续输出的行为，并用后续执行效用维护被多次调用的历史记录。

## ACL 2026 Findings

- **[2026-05] RecMem: Recurrence-based Memory Consolidation for Efficient and Effective Long-Running LLM Agents** · ACL 2026 Findings · [Paper](https://aclanthology.org/2026.findings-acl.1619/) · [PDF](https://aclanthology.org/2026.findings-acl.1619.pdf)
  先将交互原文轻量向量化存储，遇到语义相近内容持续复现后再触发情景巩固，并从原交互与情景摘要中细化语义事实。

- **[2026-01] BMAM: Brain-inspired Multi-Agent Memory Framework** · ACL 2026 Findings · [Paper](https://aclanthology.org/2026.findings-acl.1973/) · [PDF](https://arxiv.org/pdf/2601.20465) · [Code](https://github.com/innovation64/BMAM)
  将情景、语义、显著性与控制组织成分工记忆子系统，以时间线、混合检索和异步巩固连接跨会话信息管理。

- **[2026-01] MemoBrain: Executive Memory as an Agentic Brain for Reasoning** · ACL 2026 Findings · [Paper](https://aclanthology.org/2026.findings-acl.127/) · [PDF](https://aclanthology.org/2026.findings-acl.127.pdf) · [Code](https://github.com/qhjqhj00/MemoBrain)
  把推理episode抽象成带依赖关系的thought图，以FOLD压缩已解决子轨迹，以FLUSH保留历史尝试的简要结构，调度有限工作上下文。

- **[2025-06] PersonaAgent: Bridging Memory and Action for Personalized LLM Agents** · ACL 2026 Findings · [Paper](https://aclanthology.org/2026.findings-acl.1315/) · [PDF](https://aclanthology.org/2026.findings-acl.1315.pdf)
  以用户专属persona提示连接情景、语义记忆与工具行动，再通过最近交互的模拟响应和真实响应之间的文字反馈更新persona。

## COLM 2026

- **[2026-03] SkillRouter: Skill Routing for LLM Agents at Scale** · COLM 2026 · [Paper](https://arxiv.org/abs/2603.22455) · [PDF](https://arxiv.org/pdf/2603.22455) · [Code](https://github.com/zhengyanzhao1997/SkillRouter)
  以有正文的技能输入训练标准两阶段检索/重排，结合近重复假负例过滤与listwise竞争；正文蒸馏描述和同37979训练对的metadata-only控制分别检验字段信息，另测固定checkpoint补充集与下游执行。

## COLM 2026 conference

- **[2026-04] CoEvoSkills: Self-Evolving Agent Skills via Co-Evolutionary Verification** · COLM 2026 conference · [Paper](https://arxiv.org/abs/2604.01687) · [PDF](https://proceedings.colm.cc/paper_files/paper/2026/file/68bad5506f0f9eea7ae75f01ae00d5e2-Paper-Conference.pdf) · [Code](https://github.com/Zhang-Henry/CoEvoSkills)
  独立会话的替代验证器以输入与产物生成测试，在替代测试通过后调用隐藏oracle，并以失败信号触发更严格测试和技能修订。

- **[2026-03] EvoSkill: Automated Skill Discovery for Multi-Agent Systems** · COLM 2026 conference · [Paper](https://arxiv.org/abs/2603.02766) · [PDF](https://proceedings.colm.cc/paper_files/paper/2026/file/2d9a0718883f4a2eecee3c69c7213b05-Paper-Conference.pdf) · [Code](https://github.com/sentient-agi/EvoSkill)
  冻结模型并按失败演化技能，以验证选优；终稿扩展到四类任务和多个执行器，并分别测试跨数据集与跨执行器复用。

## CVPR 2026

- **[2026-06 · 会期/发表月] Memory-Augmented Scene Understanding and Exploration for Open-World Aerial Object-Goal Navigation** · CVPR 2026 · [Paper](https://arxiv.org/abs/2611.38564) · [PDF](https://arxiv.org/pdf/2611.38564)
  把连续RGB-D观测增量写入自适应八叉树，保存已探索空间与前沿；由指令引导的场景查询和探索查询读取紧凑记忆，支持航拍对象目标导航。

- **[2026-04] Interactive Episodic Memory with User Feedback** · CVPR 2026 · [Paper](https://arxiv.org/abs/2604.24893) · [PDF](https://arxiv.org/pdf/2604.24893) · [Code](https://github.com/nsubedi11/CVPR26_ReFocus)
  将第一视角视频检索扩展为问题与反馈交互，围绕初始预测片段融合用户补充线索；FALM对齐反馈与视频特征，使已有时刻定位模型能修正检索结果。

- **[2025-12] WorldMM: Dynamic Multimodal Memory Agent for Long Video Reasoning** · CVPR 2026 · [Paper](https://arxiv.org/abs/2512.02425) · [PDF](https://arxiv.org/pdf/2512.02425) · [Code](https://github.com/wgcyeo/WorldMM)
  以多时间尺度情景图、持续更新的语义知识和视觉细节组成三类记忆，代理按问题与检索历史迭代选择记忆来源及时间粒度，再将证据交给回答器。

## EMNLP 2026

- **[2026-10 · 会期/发表月] TAME: A Trustworthy Test-Time Evolution of Agent Memory with Systematic Benchmarking** · EMNLP 2026 · [Paper](https://aclanthology.org/2026.emnlp-main.2100/) · [PDF](https://aclanthology.org/2026.emnlp-main.2100.pdf) · [Code](https://github.com/SII-YUCHENG2002/tame_code)
  冻结模型，共享记忆按语义门控和历史效用检索；Evaluator依终局结果/轨迹估计每条记忆贡献，按贡献加权更新Q，并为成功策略或失败教训附可信度注记。

- **[2026-10 · 会期/发表月] Dynamic Dual-Granularity Skill Bank for Agentic RL** · EMNLP 2026 · [Paper](https://aclanthology.org/2026.emnlp-main.491/) · [PDF](https://aclanthology.org/2026.emnlp-main.491.pdf) · [Code](https://github.com/TU2021/D2Skill-AgenticRL)
  同任务同策略8条rollout分技能/基线两组，以组间成功差和轨迹相对基线回报更新任务/步骤技能效用，并加入GRPO奖励；失败反思、相似度/UCB排序与容量剪枝共同演化。

- **[2026-08] MemGuard: Persisting Verifier Signals for LLM-Agent Memory Governance** · EMNLP 2026 · [Paper](https://aclanthology.org/2026.emnlp-main.423/) · [PDF](https://arxiv.org/pdf/2608.21867) · [Code](https://github.com/whyyyyy123/MemGuard)
  把验证器的奖励、置信、标签与验证时间保留为生命周期元数据，用于记忆准入、正向经验与失败警示检索、冲突处理、摘要和归档。

- **[2026-08] MemWM: Memory-Augmented Text-Based World Model** · EMNLP 2026 · [Paper](https://aclanthology.org/2026.emnlp-main.2221/) · [PDF](https://aclanthology.org/2026.emnlp-main.2221.pdf)
  分别为状态预测和行动选择提供记忆，用结构化状态保真度检验规划中的事实错误。

- **[2026-06] Are Online Skill and Memory Modules Always Worth Their Tokens? A Budget-Constrained Study of Web Agents** · EMNLP 2026 · [Paper](https://aclanthology.org/2026.emnlp-main.1657/) · [PDF](https://aclanthology.org/2026.emnlp-main.1657.pdf) · [Code](https://github.com/ServiceNow/budget-constrained-web-agents)
  在在线Web任务中汇总actor与诱导/检索/验证的全部LLM token，将10步增强模块与15步及树裁剪vanilla比较；另测相同裁剪、更高步数及三运行任务级Any/All稳定性。

- **[2026-06] Unified Context Evolution for LLM Agents** · EMNLP 2026 · [Paper](https://aclanthology.org/2026.emnlp-main.2188/) · [PDF](https://aclanthology.org/2026.emnlp-main.2188.pdf)
  用四类经验单元、使用评分与清理机制，管理经验库的生成、检索和演化。

- **[2026-05] MemPro: Agentic Memory Systems as Evolvable Programs** · EMNLP 2026 · [Paper](https://aclanthology.org/2026.emnlp-main.1364/) · [PDF](https://aclanthology.org/2026.emnlp-main.1364.pdf) · [Code](https://github.com/wanghai673/MemPro)
  把可执行构建/检索/整合/答题程序及提示作为版本树节点，以训练子集日志选择父版本，经EDIT/DEBUG/TERMINATE扩展和训练集评估形成子版本；已有无代码、链式、单轮及单次编辑消融，并固定演化程序跨执行模型。

- **[2026-03] Retrieval-Augmented LLM Agents: Learning to Learn from Experience** · EMNLP 2026 · [Paper](https://aclanthology.org/2026.emnlp-main.57/) · [PDF](https://arxiv.org/pdf/2603.18272)
  保存原始成败轨迹并检索为行动上下文，将同一检索接口纳入LoRA监督微调，比较静态/逐步检索及不同经验来源对未见任务组的适应。

- **[2026-02] Learning to Remember: End-to-End Training of Memory Agents for Long-Context Reasoning** · EMNLP 2026 · [Paper](https://aclanthology.org/2026.emnlp-main.1299/) · [PDF](https://aclanthology.org/2026.emnlp-main.1299.pdf) · [Code](https://github.com/ictnlp/unified-memory-agent)
  联合训练记忆维护与答题，将一次构建的状态库复用于多个后续问题。

## Findings of ACL 2026

- **[2026-07 · 会期/发表月] Text2Mem: A Unified Memory Operation Language for Memory Operating System** · Findings of ACL 2026 · [Paper](https://aclanthology.org/2026.findings-acl.100/) · [PDF](https://aclanthology.org/2026.findings-acl.100.pdf) · [Code](https://github.com/MemTensor/text2mem)
  将自然语言意图写成包含stage、op、target、args与meta的操作契约，经验证、解析和适配执行十二种记忆操作，并用SQL断言评价目标状态。

- **[2026-07 · 会期/发表月] PerMemSafe: Benchmarking Implicit Personalized Safety of Long-Horizon Self-Evolving Agents** · Findings of ACL 2026 · [Paper](https://aclanthology.org/2026.findings-acl.320/) · [PDF](https://aclanthology.org/2026.findings-acl.320.pdf) · [Code](https://github.com/Greysahy/permemsafe)
  以隐含风险及风险解除任务诊断长期记忆，SentinelMem用事实状态转移保留风险演变线索。

- **[2026-04] From Recall to Forgetting: Benchmarking Long-Term Memory for Personalized Agents** · Findings of ACL 2026 · [Paper](https://aclanthology.org/2026.findings-acl.1337/) · [PDF](https://aclanthology.org/2026.findings-acl.1337.pdf) · [Code](https://github.com/geniesinc/Memora)
  Memora以显式状态变更构造长期对话，FAMA同时衡量有效信息使用与过时记忆复用。

- **[2026-03] CLAG: Adaptive Memory Organization via Agent-Driven Clustering for Small Language Model Agents** · Findings of ACL 2026 · [Paper](https://aclanthology.org/2026.findings-acl.824/) · [PDF](https://arxiv.org/pdf/2603.15421) · [Code](https://github.com/dmis-lab/CLAG)
  用小模型代理将新记忆路由到语义簇，在簇内更新内容与画像；查询先选择相关簇，再检索簇内证据，以局部组织控制主题干扰。

- **[2026-01] AMA: Adaptive Memory via Multi-Agent Collaboration** · Findings of ACL 2026 · [Paper](https://aclanthology.org/2026.findings-acl.152/) · [PDF](https://arxiv.org/pdf/2601.20352) · [Code](https://github.com/Sherlockwz/AMA)
  Constructor构建原文、事实与情景三粒度记忆，Retriever按查询意图路由，Judge决定通过、重检索或刷新，Refresher定向维护冲突记录。

- **[2026-01] Grounding Agent Memory in Contextual Intent** · Findings of ACL 2026 · [Paper](https://aclanthology.org/2026.findings-acl.584/) · [PDF](https://aclanthology.org/2026.findings-acl.584.pdf) · [Code](https://github.com/Seattleyrz/contextual-intent)
  在线归纳目标scope、事件及实体类型，以结构对齐改写指代并生成snippet；查询映射同标签空间，按标签重叠数优先、语义平分排序；CAME以符号计划生成高干扰轨迹，已有结构/指代消融、同骨干与窗口敏感性。

- **[2026-01] Learning How to Remember: A Meta-Cognitive Management Method for Structured and Transferable Agent Memory** · Findings of ACL 2026 · [Paper](https://aclanthology.org/2026.findings-acl.1535/) · [PDF](https://aclanthology.org/2026.findings-acl.1535.pdf) · [Code](https://github.com/LiangThree/MCMA)
  冻结任务模型，以Qwen3-4B副驾驶组合自然语言/KV/链/树表达，候选按任务成功和步长归一效用构造偏好，经SFT+DPO分训成功总结与失败反思；层级知识与副驾驶本身分别迁移。

- **[2026-01] SYNAPSE: Empowering LLM Agents with Episodic-Semantic Memory via Spreading Activation** · Findings of ACL 2026 · [Paper](https://aclanthology.org/2026.findings-acl.1108/) · [PDF](https://aclanthology.org/2026.findings-acl.1108.pdf) · [Code](https://github.com/hq0709/synapse)
  在情景/语义双节点图上以BM25和稠密锚点初始化，传播、fan抑制、侧向竞争和时间衰减，再融合相似度/激活/PageRank；论文有微机制/架构消融、关闭gate、10%校准及低相似子集诊断；作者另发布明确改动的公开重实现。

- **[2025-12] Remember Me, Refine Me: A Dynamic Procedural Memory Framework for Experience-Driven Agent Evolution** · Findings of ACL 2026 · [Paper](https://aclanthology.org/2026.findings-acl.829/) · [PDF](https://aclanthology.org/2026.findings-acl.829.pdf) · [Code](https://github.com/agentscope-ai/ReMe)
  从成功、失败及成败对照中提炼关键经验，以适用情景索引并重排、改写；在线选择性加入经验，并按至少5次调用后的成功效用比例维护记忆。

- **[2025-08] Memp: Exploring Agent Procedural Memory** · Findings of ACL 2026 · [Paper](https://aclanthology.org/2026.findings-acl.866/) · [PDF](https://arxiv.org/pdf/2508.06433) · [Code](https://github.com/zjunlp/MemP)
  以Build、Retrieve和Update组织程序记忆，对照原轨迹、抽象脚本及两者结合，并在新执行后增改删记忆，测试强模型知识向弱模型的复用。

## Findings of EMNLP 2026

- **[2026-10 · 会期/发表月] TimlMemBench: A Diagnostic Benchmark for Governed Use of Long-Term Memory in Dialogue Agents** · Findings of EMNLP 2026 · [Paper](https://aclanthology.org/2026.findings-emnlp.507/) · [PDF](https://aclanthology.org/2026.findings-emnlp.507.pdf) · [Code](https://github.com/lyirs/TimlMemBench)
  由审阅原始对话生成带来源锚点的事件/状态账本；分别测试统一候选池问答控制与原始摄入后的九类治理/激活行为，以当前事实、禁用内容与克制要求联合判分。

- **[2026-10 · 会期/发表月] From Memory to Skills: Evidence-Grounded Governance for Long-Horizon LLM Agents** · Findings of EMNLP 2026 · [Paper](https://aclanthology.org/2026.findings-emnlp.1637/) · [PDF](https://aclanthology.org/2026.findings-emnlp.1637.pdf) · [Code](https://github.com/MemTensor/MemOS/tree/main/apps/memos-local-plugin)
  将证据trace、跨episode策略及环境认知分层，经支持、启发式增益和稳定门槛后晶化为带来源、边界和可靠度的技能；冻结基座，以反思加终局反馈回填值并维护生命周期。

- **[2026-10 · 会期/发表月] EMemBench: Interactive Benchmarking of Episodic Memory for VLM Agents** · Findings of EMNLP 2026 · [Paper](https://aclanthology.org/2026.findings-emnlp.905/) · [PDF](https://aclanthology.org/2026.findings-emnlp.905.pdf) · [Code](https://github.com/InternLM/EMemBench)
  从代理真实游戏轨迹生成可验证问题，区分记忆能力与经历差异。

- **[2026-10 · 会期/发表月] Ask Only When Needed: Proactive Retrieval from Memory and Skills for Experience-Driven Lifelong Agents** · Findings of EMNLP 2026 · [Paper](https://aclanthology.org/2026.findings-emnlp.775/) · [PDF](https://aclanthology.org/2026.findings-emnlp.775.pdf)
  把检索作为策略动作，并将事实/情境、成功/失败/比较技能分五库；从相同前缀生成局部不检索续跑，以奖励差和步数差训练何时检索，同时更新策略及经验库。

- **[2026-08] When Not to Imitate: Boundary-Aware Skill Memory for Reliable Tool-Use LLM Agents** · Findings of EMNLP 2026 · [Paper](https://aclanthology.org/2026.findings-emnlp.1141/) · [PDF](https://aclanthology.org/2026.findings-emnlp.1141.pdf)
  为成功过程增加适用、风险、规避及恢复字段，按状态暴露边界，并配合运行时检查/局部修复；用固定提示下的边界注意力屏蔽检验错误工具偏好机制。

- **[2026-05] PEAM: Parametric Embodied Agent Memory for Continual Skill Learning via Internalization of Experience in Minecraft** · Findings of EMNLP 2026 · [Paper](https://aclanthology.org/2026.findings-emnlp.1326/) · [PDF](https://aclanthology.org/2026.findings-emnlp.1326.pdf)
  通过失败—修正轨迹训练隔离LoRA，把经验证的Minecraft经验内化为可执行技能。

- **[2026-04] Corpus2Skill: Distilling Enterprise Knowledge into Navigable Agent Skills for QA and RAG** · Findings of EMNLP 2026 · [Paper](https://arxiv.org/abs/2604.14572) · [PDF](https://aclanthology.org/2026.findings-emnlp.172.pdf) · [Code](https://github.com/dukesun99/Corpus2Skill)
  离线将语料编译成有摘要、实体索引与交叉链接的目录，在线由代理导航并读取原文；技能是信息导航接口，并非学得的动作策略。

## Findings of the Association for Computational Linguistics: ACL 2026

- **[2026-07 · 会期/发表月] EMA: An Episodic Memory Agent for Efficient and Selective Memory** · Findings of the Association for Computational Linguistics: ACL 2026 · [Paper](https://aclanthology.org/2026.findings-acl.250/) · [PDF](https://aclanthology.org/2026.findings-acl.250.pdf) · [Code](https://github.com/Hongyi4221/EMA)
  在构建记忆前筛选输入，减少无用写入，再用情景单元及关联支持回答。

- **[2025-06] Agentic Episodic Control** · Findings of the Association for Computational Linguistics: ACL 2026 · [Paper](https://aclanthology.org/2026.findings-acl.654/) · [PDF](https://aclanthology.org/2026.findings-acl.654.pdf) · [Code](https://github.com/Xidong-Yang/Agentic_Episodic_Control)
  LLM语义抽象经固定encoder索引历史最高回报状态—动作；LLM关键状态识别触发k1情景动作，否则用World-Graph探索。

## Findings of the Association for Computational Linguistics: EMNLP 2026

- **[2026-10 · 会期/发表月] AEMAgent: Cognition-Inspired Active Memory Formation for Very-Long Video Understanding** · Findings of the Association for Computational Linguistics: EMNLP 2026 · [Paper](https://aclanthology.org/2026.findings-emnlp.915/) · [PDF](https://aclanthology.org/2026.findings-emnlp.915.pdf) · [Code](https://github.com/ZxShane/AEMAgent)
  主动选择视频事件，以自问答丰富经验，并由预测偏差触发语义更新。

## ICLR 2023

- **[2022-10] ReAct: Synergizing Reasoning and Acting in Language Models** · ICLR 2023 · [Paper](https://arxiv.org/abs/2210.03629) · [PDF](https://arxiv.org/pdf/2210.03629) · [Code](https://github.com/ysymyth/ReAct)
  交替生成推理与行动，让工具返回的信息参与后续决策。

## ICLR 2025

- **[2024-10] LongMemEval: Benchmarking Chat Assistants on Long-Term Interactive Memory** · ICLR 2025 · [Paper](https://arxiv.org/abs/2410.10813) · [PDF](https://arxiv.org/pdf/2410.10813) · [Code](https://github.com/xiaowu0162/LongMemEval)
  分别测试提取、多会话推理、时间、知识更新与拒答能力。

## ICLR 2026

- **[2026-04] GraphPlanner: Graph Memory-Augmented Agentic Routing for Multi-Agent LLMs** · ICLR 2026 · [Paper](https://iclr.cc/virtual/2026/poster/10008792) · [PDF](https://arxiv.org/pdf/2604.23626) · [Code](https://github.com/ulab-uiuc/GraphPlanner)
  用GARNet把当前workflow图和历史交互图接到共享的模型—角色节点，PPO逐步选择骨干及Planner/Executor/Summarizer角色；当前回复进入workflow，完整episode再进入历史图。

- **[2026-03] Evoking User Memory: Personalizing LLM via Recollection-Familiarity Adaptive Retrieval** · ICLR 2026 · [Paper](https://iclr.cc/virtual/2026/poster/10008269) · [PDF](https://arxiv.org/pdf/2603.09250) · [Code](https://github.com/Applied-Machine-Learning-Lab/ICLR2026_RF-Mem)
  以候选相似分数均值和熵估计熟悉度，高熟悉度直接检索，低熟悉度进入聚类和alpha-mix查询向量扩展的Recollection分支。

- **[2026-03] AMemGym: Interactive Memory Benchmarking for Assistants in Long-Horizon Conversations** · ICLR 2026 · [Paper](https://iclr.cc/virtual/2026/poster/10007039) · [PDF](https://arxiv.org/pdf/2603.01966)
  先定义用户状态、变化轨迹与问题，再让用户模拟器和被测助手互动；用总体问答、归一化记忆分数和write/read/utilization诊断连接行动与记忆。

- **[2026-02] MIRA: Memory-Integrated Reinforcement Learning Agent with Limited LLM Guidance** · ICLR 2026 · [Paper](https://iclr.cc/virtual/2026/poster/10007403) · [PDF](https://arxiv.org/pdf/2602.17930)
  把LLM先验与高回报轨迹片段写入持续更新的记忆图，经筛选、替换和未使用节点剪枝维护；以行为匹配、子目标对齐、置信度及回报形成utility，按退火权重进入优势估计。

- **[2025-12] Transductive Visual Programming: Evolving Tool Libraries from Experience for Spatial Reasoning** · ICLR 2026 · [Paper](https://iclr.cc/virtual/2026/poster/10008993) · [PDF](https://arxiv.org/pdf/2512.20934) · [Code](https://github.com/transductive-visualprogram/tvp)
  把高质量视觉程序积累到Example Library，再聚类其中的计算模式并抽象为参数化工具；重写原例并验证后更新Tool Library，合并相近工具以维护复用接口。

- **[2025-12] Memory-T1: Reinforcement Learning for Temporal Reasoning in Multi-session Agents** · ICLR 2026 · [Paper](https://iclr.cc/virtual/2026/poster/10006811) · [PDF](https://arxiv.org/pdf/2512.20092) · [Code](https://github.com/Elvin-Yiming-Du/Memory-T1)
  先预测查询时间范围并按时间与相关性缩小候选，再训练RL策略选择证据会话，用答案、证据grounding和时间一致性共同提供反馈。

- **[2025-12] SkillFactory: Self-Distillation for Learning Cognitive Behaviors** · ICLR 2026 · [Paper](https://iclr.cc/virtual/2026/poster/10006943) · [PDF](https://arxiv.org/pdf/2512.04072) · [Code](https://github.com/Zayne-sprague/SkillFactory)
  从模型自己的多次解答中筛选判断正确的反思，把成功和失败尝试重排成最终成功的验证—重试轨迹；先SFT植入行为格式，再用正确性奖励GRPO训练其实际使用。

- **[2025-11] CIMemories: A Compositional Benchmark For Contextual Integrity In LLMs** · ICLR 2026 · [Paper](https://iclr.cc/virtual/2026/poster/10008868) · [PDF](https://arxiv.org/pdf/2511.14937) · [Code](https://github.com/facebookresearch/CIMemories)
  用个人属性、任务目的与接收者构成情境完整性评测，将跨任务与重复生成中曾发生的属性披露，与当前任务所需信息的完整提供分别计量。

- **[2025-10] Beyond a Million Tokens: Benchmarking and Enhancing Long-Term Memory in LLMs** · ICLR 2026 · [Paper](https://iclr.cc/virtual/2026/poster/10006595) · [PDF](https://arxiv.org/pdf/2510.27246) · [Code](https://github.com/mohammadtavakoli78/BEAM)
  构造连贯长对话与多种记忆能力问题，LIGHT结合情景索引、近期工作记忆和累积scratchpad，分别提供原始片段与归纳信息。

- **[2025-10] Scaling up Memory for Robotic Control via Experience Retrieval** · ICLR 2026 · [Paper](https://iclr.cc/virtual/2026/poster/10011810) · [PDF](https://arxiv.org/pdf/2510.20328) · [Code](https://github.com/memer-policy/memer)
  高层VLM同时预测下一子任务和待保留关键帧；对历次提名的时间索引做单链接聚类并取中位帧，将选择的视觉经历与近期观测共同交给高层规划及低层控制。

- **[2025-10] AssoMem: Scalable Memory QA with Multi-Signal Associative Retrieval** · ICLR 2026 · [Paper](https://iclr.cc/virtual/2026/poster/10008829) · [PDF](https://arxiv.org/pdf/2510.10397) · [Code](https://github.com/facebookresearch/AssoMem)
  将对话话语关联到自动抽取的clue节点，形成联想记忆图，再融合相关性、重要性与时间对齐信号，以互信息驱动权重适应查询。

- **[2025-10] ELMUR: External Layer Memory with Update/Rewrite for Long-Horizon RL Problems** · ICLR 2026 · [Paper](https://iclr.cc/virtual/2026/poster/10008579) · [PDF](https://arxiv.org/pdf/2510.07151)
  每个Transformer层维护独立记忆嵌入，通过token读记忆、记忆读token的交叉注意力交互；LRU选择被改写的槽位，并用替换或凸混合更新。

- **[2025-10] Agentic Context Engineering: Evolving Contexts for Self-Improving Language Models** · ICLR 2026 · [Paper](https://iclr.cc/virtual/2026/poster/10008343) · [PDF](https://arxiv.org/pdf/2510.04618) · [Code](https://github.com/ace-agent/ace)
  Generator执行任务，Reflector提炼经验，Curator将局部增量合并到结构化playbook；通过条目级更新与去重维护可累积的上下文策略。

- **[2025-10] Improving Code Localization with Repository Memory** · ICLR 2026 · [Paper](https://iclr.cc/virtual/2026/poster/10011159) · [PDF](https://arxiv.org/pdf/2510.01003)
  从历史提交及关联issue构建事件记忆，并从高频修改文件提炼功能摘要；SearchCommit、ExamineCommit和摘要工具把具体修复先例与语义背景提供给LocAgent。

- **[2025-09] ReasoningBank: Scaling Agent Self-Evolving with Reasoning Memory** · ICLR 2026 · [Paper](https://iclr.cc/virtual/2026/poster/10007887) · [PDF](https://arxiv.org/pdf/2509.25140) · [Code](https://github.com/google-research/reasoning-bank)
  从自评成功和失败轨迹提取标题、描述与策略正文，检索后注入系统指令；MaTTS利用同题多条经历对照提炼记忆并支持后续任务。

- **[2025-09] From f(x) and g(x) to f(g(x)): LLMs Learn New Skills in RL by Composing Old Ones** · ICLR 2026 · [Paper](https://iclr.cc/virtual/2026/poster/10007845) · [PDF](https://arxiv.org/pdf/2509.25123)
  以匿名字符串函数定义原子技能，先通过RFT把函数行为内化，再以输出正确性奖励训练函数组合；用原子函数划分与嵌套深度控制技能组合、难度泛化和跨任务迁移。

- **[2025-09] Dual-Scale World Memory for LLM Agents towards Hard-Exploration Problems** · ICLR 2026 · [Paper](https://iclr.cc/virtual/2026/poster/10008626) · [PDF](https://arxiv.org/pdf/2509.24116)
  GLoW在全局维护高价值发现的trajectory frontier，局部以多路径Advantage Reflection比较探索经历，用文字记忆调度状态选择和后续行动。

- **[2025-09] Look Back to Reason Forward: Revisitable Memory for Long-Context LLM Agents** · ICLR 2026 · [Paper](https://iclr.cc/virtual/2026/poster/10011811) · [PDF](https://arxiv.org/pdf/2509.23040) · [Code](https://github.com/syr-cn/ReMemR1)
  ReMemR1将历史记忆的callback纳入当前写入过程，以非线性回访恢复早期证据，并联合最终答案奖励与稠密步骤信号训练记忆使用策略。

- **[2025-09] JanusVLN: Decoupling Semantics and Spatiality with Dual Implicit Memory for Vision-Language Navigation** · ICLR 2026 · [Paper](https://arxiv.org/abs/2509.22548) · [PDF](https://arxiv.org/pdf/2509.22548) · [Code](https://github.com/MIV-XJTU/JanusVLN)
  分离空间几何与视觉语义编码器的历史KV状态，用初始帧和滑动窗口形成双隐式记忆；将3D先验接入语言动作推理，持续更新紧凑导航状态。

- **[2025-08] MemoryVLA: Perceptual-Cognitive Memory in Vision-Language-Action Models for Robotic Manipulation** · ICLR 2026 · [Paper](https://iclr.cc/virtual/2026/poster/10011504) · [PDF](https://arxiv.org/pdf/2508.19236) · [Code](https://github.com/shihao1895/MemoryVLA)
  把当前观测的感知细节与认知语义分流到双记忆库，用跨注意力读取历史并门控融合；容量到限时合并各流中最相似的相邻条目，条件化扩散动作生成。

- **[2025-08] Seeing, Listening, Remembering, and Reasoning: A Multimodal Agent with Long-Term Memory** · ICLR 2026 · [Paper](https://iclr.cc/virtual/2026/poster/10009685) · [PDF](https://arxiv.org/pdf/2508.09736) · [Code](https://github.com/ByteDance-Seed/m3-agent)
  M3-Agent从视听流构建实体中心的情景和语义记忆，以多轮Search/Answer控制检索人物或事件；记忆生成与控制分别使用训练后的策略模型。

- **[2025-07] Evaluating Memory in LLM Agents via Incremental Multi-Turn Interactions** · ICLR 2026 · [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/fd1eff9dd295df50a41f2521942fa31d-Abstract.html) · [PDF](https://arxiv.org/pdf/2507.05257) · [Code](https://github.com/HUST-AI-HYZ/MemoryAgentBench)
  将长上下文材料改造成逐块写入的多轮记忆任务，分别测准确检索、测试时学习、长程理解与选择性遗忘，并新增EventQA和FactConsolidation。

- **[2025-05] Experience-based Knowledge Correction for Robust Planning in Minecraft** · ICLR 2026 · [Paper](https://iclr.cc/virtual/2026/poster/10009899) · [PDF](https://arxiv.org/pdf/2505.24157) · [Code](https://github.com/ml-postech/XENON)
  Adaptive Dependency Graph以成功经历修订物品依赖，Failure-aware Action Memory保存物品—动作的成败计数；动作候选经过经验分类，全体动作持续失败时触发依赖修订并重置动作历史。

- **[2025-05] From Single to Multi-Granularity: Toward Long-Term Memory Association and Selection of Conversational Agents** · ICLR 2026 · [Paper](https://iclr.cc/virtual/2026/poster/10008001) · [PDF](https://arxiv.org/pdf/2505.19549) · [Code](https://github.com/Applied-Machine-Learning-Lab/ICLR2026_MemGAS)
  MemGAS将会话、轮次、摘要与关键词等粒度关联成记忆，通过高斯混合模型连接新旧内容，以熵路由选择粒度并用LLM过滤检索结果。

- **[2025-05] Embodied Agents Meet Personalization: Investigating Challenges and Solutions Through the Lens of Memory Utilization** · ICLR 2026 · [Paper](https://iclr.cc/virtual/2026/poster/10010718) · [PDF](https://arxiv.org/pdf/2505.16348) · [Code](https://github.com/Connoriginal/MEMENTO)
  用相同环境目标的获取与使用两阶段任务，检验物体个人语义和用户习惯的记忆利用；分层用户画像图将个人知识独立组织后提供给规划器。

- **[2025-05] Building spatial world models from sparse transitional episodic memories** · ICLR 2026 · [Paper](https://arxiv.org/abs/2505.13696) · [PDF](https://arxiv.org/pdf/2505.13696)
  以无序、离散的一步转移集合构建情景记忆，训练模型补全未见转移的起点、动作或终点；通过元学习把环境结构先验与可独立替换的经历分开。

- **[2024-12] Unraveling the Complexity of Memory in RL Agents: an Approach for Classification and Evaluation** · ICLR 2026 · [Paper](https://arxiv.org/abs/2412.06531) · [PDF](https://arxiv.org/pdf/2412.06531)
  以代理可见上下文K与任务相关时域ξ定义记忆测试条件，区分单环境episode内的Memory DM与跨任务Meta-RL，并用受控时域检验短期及长期记忆。

- **[2023-06] Recurrent Action Transformer with Memory** · ICLR 2026 · [Paper](https://iclr.cc/virtual/2026/poster/10007816) · [PDF](https://arxiv.org/pdf/2306.09459)
  在轨迹片段前后放置读写记忆token，通过分段递归传递状态；Memory Retention Valve以旧记忆对新记忆做跨注意力筛选，结合缓存隐藏状态保留远程线索。

## ICLR 2026 Oral

- **[2025-07] MemAgent: Reshaping Long-Context LLM with Multi-Conv RL-based Memory Agent** · ICLR 2026 Oral · [Paper](https://arxiv.org/abs/2507.02259) · [PDF](https://arxiv.org/pdf/2507.02259) · [Code](https://github.com/BytedTsinghua-SIA/MemAgent)
  查询条件化分段读取文档并覆写1024token文本记忆；Multi-Conv DAPO把终局回报优势用于同样本多段对话，32K合成与60K混合课程训练；v2另测LongBench摘要ROUGE recall，并分析覆盖、丢关键事实与首因偏差。

## ICLR 2026 Poster

- **[2026-04 · 会期/发表月] Memento: Toward an All-Day Proactive Assistant for Ultra-Long Streaming Video** · ICLR 2026 Poster · [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/3b5f4587a0bdb81ecc6ce9d82320a5c2-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/3b5f4587a0bdb81ecc6ce9d82320a5c2-Paper-Conference.pdf) · [Code](https://github.com/XiangTodayEatsWhat/Memento)
  以动态视觉记忆和时间步对齐注意力，学习在长视频流中何时主动回应。

- **[2026-02] Exploratory Memory-Augmented LLM Agent via Hybrid On- and Off-Policy Optimization** · ICLR 2026 Poster · [Paper](https://arxiv.org/abs/2602.23008) · [PDF](https://arxiv.org/pdf/2602.23008) · [Code](https://github.com/microsoft/agent-lightning/tree/f0a77cfad71e6222a3edb7dfc7a0f611bd231364/contrib/recipes/envs)
  同一策略从成败轨迹自生成tips，混合无记忆on-policy、带tips on-policy与去tips off-policy蒸馏，另配低概率稳定化与新颖性奖励。

- **[2026-02] REMem: Reasoning with Episodic Memory in Language Agent** · ICLR 2026 Poster · [Paper](https://arxiv.org/abs/2602.13530) · [PDF](https://arxiv.org/pdf/2602.13530) · [Code](https://github.com/intuit-ai-research/REMem)
  离线提取绝对时间事件gist与带时间限定三元事实，保留潜在矛盾并连为混合图；ReAct用语义/BM25、gist/实体上下文、时间过滤及聚合工具迭代，单步S与迭代I及结构/工具消融分开。

- **[2025-10] LightMem: Lightweight and Efficient Memory-Augmented Generation** · ICLR 2026 Poster · [Paper](https://arxiv.org/abs/2510.18866) · [PDF](https://arxiv.org/pdf/2510.18866) · [Code](https://github.com/zjunlp/LightMem)
  LLMLingua2压缩、注意力与相似度交集分主题，缓冲阈值触发摘要入库；在线追加soft update，后以较晚时间相似条目构更新队列并行巩固；已有分段/压缩/缓冲对照与线上线下分账。

- **[2025-10] TokMem: One-Token Procedural Memory for Large Language Models** · ICLR 2026 Poster · [Paper](https://iclr.cc/virtual/2026/poster/10009482) · [PDF](https://arxiv.org/pdf/2510.00444) · [Code](https://github.com/MANGA-UOFA/TokMem)
  扩词表并训练输入/输出共享的程序embedding，以模型自身路由和串接；新增embedding范数校准缓解旧token被压制。

- **[2025-09] MemGen: Weaving Generative Latent Memory for Self-Evolving Agents** · ICLR 2026 Poster · [Paper](https://arxiv.org/abs/2509.24704) · [PDF](https://arxiv.org/pdf/2509.24704) · [Code](https://github.com/KANABOON1/MemGen)
  冻结reasoner，分别训练LoRA trigger与weaver，在分隔符边界决定是否生成K个潜在token注入；SFT/GRPO weaver、随机/全边界trigger对照及跨域/顺序训练；对潜在序列聚类后做整段过滤干预并人工标失败类型。

- **[2025-06] MEM1: Learning to Synergize Memory and Reasoning for Efficient Long-Horizon Agents** · ICLR 2026 Poster · [Paper](https://arxiv.org/abs/2506.15841) · [PDF](https://arxiv.org/pdf/2506.15841) · [Code](https://github.com/MIT-MI/MEM1)
  RL联合学习文本内部状态的压缩与下一行动，旧轮次截断；以二维注意力重建生成时可见上下文，并屏蔽外部信息token的策略梯度。

## ICML 2026

- **[2026-07 · 会期/发表月] LightWM: Training-Free Hierarchical Working Memory for Small Language Model Agents** · ICML 2026 · [Paper](https://proceedings.mlr.press/v306/wang26cv.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wang26cv/wang26cv.pdf) · [Code](https://github.com/BloomChant/LightWM)
  以固定任务族schema定义子目标顺序及接口，global/local状态按边界传递；每步SLM updater产允许patch、executor行动，RETURN非空触发确定性切换。

- **[2026-06] From Player to Master: Enhancing Test-Time Learning of LLM Agents via Reinforcement Learning over Memory** · ICML 2026 · [Paper](https://proceedings.mlr.press/v306/cai26b.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/cai26b/cai26b.pdf)
  冻结玩家，训练Identification/Maintenance/Guidance三段文本记忆生成器；轮级GRPO以随后一局回报做代理，不除标准差，控制同组牌局。

- **[2026-06] Memory is Reconstructed, Not Retrieved: Graph Memory for LLM Agents** · ICML 2026 · [Paper](https://proceedings.mlr.press/v306/ji26d.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/ji26d/ji26d.pdf) · [Code](https://github.com/Ji-shuo/MRAgent)
  Cue为关键词节点、Tag为typed relation属性、Content含episode/semantic/topic；LLM根据累积证据选择正反向图遍历、路由剪枝与停止，已有结构×主动推理消融及深广预算扫描。

- **[2026-06] AdaMEM: Test-Time Adaptive Memory for Language Agents** · ICML 2026 · [Paper](https://arxiv.org/abs/2606.05684) · [PDF](https://arxiv.org/pdf/2606.05684) · [Code](https://github.com/yunx-z/AdaMEM)
  以成功轨迹中的状态嵌入索引长期原始经历，在任务进行中生成状态特定的短期策略；按适应强度调节调用，并以离线STEP-MFT训练经验到策略的合成接口。

- **[2026-02] Structurally Aligned Subtask-Level Memory for Software Engineering Agents** · ICML 2026 · [Paper](https://proceedings.mlr.press/v306/shen26ad.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/shen26ad/shen26ad.pdf)
  以任务相关功能类别及局部意图索引子任务经验，先类别过滤再Top1检索；同骨干提炼成功/避错经验并在线追加。

- **[2026-02] Benchmarking Agent Memory in Interdependent Multi-Session Agentic Tasks** · ICML 2026 · [Paper](https://proceedings.mlr.press/v306/he26am.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/he26am/he26am.pdf) · [Code](https://github.com/ZexueHe/MemoryArena)
  构造购物兼容、群体旅行、渐进搜索、形式推理中的显式子任务依赖，session隔离且每episode重置记忆、子任务间写回，联合测试历史经验对后续行动的作用。

- **[2026-02] Memora: A Harmonic Memory Representation Balancing Abstraction and Specificity** · ICML 2026 · [Paper](https://arxiv.org/abs/2602.03315) · [PDF](https://arxiv.org/pdf/2602.03315) · [Code](https://github.com/microsoft/Memora)
  用主抽象作为稳定身份归并持续更新的信息，保留具体memory value，并以多对多cue anchors提供多角度检索入口；组合语义、提示策略或GRPO策略进行预算约束读取。

- **[2026-01] Darwinian Memory: A Training-Free Self-Regulating Memory System for GUI Agent Evolution** · ICML 2026 · [Paper](https://proceedings.mlr.press/v306/mi26b.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/mi26b/mi26b.pdf)
  用前置条件—目标索引可回放子轨迹，以复用频次、时效衰减、失败惩罚和冷启动保护形成生存值，配合肘点剪枝/扩容、风险抑制及更短成功轨迹原地变异替换。

- **[2025-09] A-MemGuard: A Proactive Defense Framework For LLM-Based Agent Memory** · ICML 2026 · [Paper](https://proceedings.mlr.press/v306/wei26ac.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wei26ac/wei26ac.pdf) · [Code](https://github.com/TangciuYueng/AMemGuard)
  冻结任务LLM，逐记忆生成实体关系推理链，以共识加安全审计筛选，再保存异常路径为独立负面教训、执行前检索警示。

## ICML 2026 regular

- **[2026-05] ExpWeaver: LLM Agents Learn from Experience via Latent RAG** · ICML 2026 regular · [Paper](https://proceedings.mlr.press/v306/feng26i.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/feng26i/feng26i.pdf)
  先将成败轨迹文字总结，以同一LLM末token隐藏态作单向量索引；逐解码步cosine top3、可学习query跨注意力聚合与门控残差融合。

- **[2026-03] XSkill: Continual Learning from Experience and Skills in Multimodal Agents** · ICML 2026 regular · [Paper](https://arxiv.org/abs/2603.12056) · [PDF](https://arxiv.org/pdf/2603.12056) · [Code](https://github.com/XSkill-Agent/XSkill)
  从带图像与训练答案的多rollout中分别归纳行动经验和任务技能，以成功/失败跨轨迹批评及合并/修订/剪枝维护；推理时子任务检索并按当前图像改写经验、适配技能，另测跨任务和固定知识跨模型复用。

- **[2026-02] Panini: Continual Learning in Token Space via Structured Memory** · ICML 2026 regular · [Paper](https://proceedings.mlr.press/v306/rajesh26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/rajesh26a/rajesh26a.pdf) · [Code](https://github.com/roychowdhuryresearch/gsw-memory)
  文档写为实体/事件QA网络，以BM25实体+稠密QA双索引和reranker一次规划后做B5链束搜索，只给回答模型QA证据；正式版补QA-only等控制、100题分阶段文档到达及独立构库/读时成本。

- **[2026-02] UMEM: Unified Memory Extraction and Management Framework for Generalizable Memory** · ICML 2026 regular · [Paper](https://proceedings.mlr.press/v306/ye26j.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/ye26j/ye26j.pdf) · [Code](https://github.com/ATH-MaaS/Marco-DeepResearch/tree/116de069a840142f59023bcdb718b1446b05620b/Marco-DeepResearch-Family/UMEM)
  联合GRPO训练提取和ADD/UPDATE，冻结executor；在源题以外的语义邻域对比有/无候选的正确性与效率，最优动作持续更新bank。

- **[2026-01] SimpleMem: Efficient Lifelong Memory for LLM Agents** · ICML 2026 regular · [Paper](https://proceedings.mlr.press/v306/liu26dx.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/liu26dx/liu26dx.pdf) · [Code](https://github.com/aiming-lab/SimpleMem)
  以LLM生成过滤将窗口对话转为消歧、绝对时间锚定的自包含事实，写入时会话内语义合成；联合语义/BM25/符号索引，按意图计划动态检索并按ID并集去重，已有三组件消融。

- **[2025-12] MemEvolve: Meta-Evolution of Agent Memory Systems** · ICML 2026 regular · [Paper](https://proceedings.mlr.press/v306/zhang26fa.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zhang26fa/zhang26fa.pdf) · [Code](https://github.com/bingreeky/MemEvolve)
  用Encode/Store/Retrieve/Manage统一12类记忆方法，内环每候选空库积累，外环按表现/费用/时延Pareto排名和诊断重设计演化接口；已测模块冻结、随机/贪心搜索、重复试验、延长演化及固定架构跨任务/模型/框架。

- **[2025-10] From Interactions to Principles: Experience-Driven Self-Distillation for Evolving LLM Agents** · ICML 2026 regular · [Paper](https://proceedings.mlr.press/v306/wu26bf.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wu26bf/wu26bf.pdf) · [Code](https://github.com/Edaizi/EvolveR)
  EvolveR交替冻结参数的成败原则提炼/语义去重/平滑效用修剪，与有参数GRPO在线学习；自然语言+triples关联轨迹，经验和知识各top3。

## ICML 2026 spotlight

- **[2026-01] Just-In-Time Reinforcement Learning: Continual Learning in LLM Agents Without Gradient Updates** · ICML 2026 spotlight · [Paper](https://arxiv.org/abs/2601.18510) · [PDF](https://arxiv.org/pdf/2601.18510) · [Code](https://github.com/liushiliushi/JitRL)
  存储抽象状态—行动—折扣回报，以检索近邻估计候选优势并加到候选logit；支持索引token log-prob和语言置信替代，联合当前与历史候选，无梯度更新执行策略。

## NeurIPS 2023

- **[2023-03] Reflexion: Language Agents with Verbal Reinforcement Learning** · NeurIPS 2023 · [Paper](https://arxiv.org/abs/2303.11366) · [PDF](https://arxiv.org/pdf/2303.11366) · [Code](https://github.com/noahshinn/reflexion)
  将任务反馈转为文字反思，并在后续尝试中复用。

## NeurIPS 2025

- **[2025-02] A-MEM: Agentic Memory for LLM Agents** · NeurIPS 2025 · [Paper](https://arxiv.org/abs/2502.12110) · [PDF](https://arxiv.org/pdf/2502.12110) · [Code](https://github.com/WujiangXu/A-mem)
  以结构化笔记及动态链接，让新记忆改变已有记忆组织。

## NeurIPS 2026 Evaluations and Datasets Track poster · 已录用

- **[2026-11] OmniMemBench: Towards Scalable Evaluation of Long-Term Omni-Modal Agent Memory** · NeurIPS 2026 Evaluations and Datasets Track poster · 已录用 · [Paper](https://arxiv.org/abs/2611.41580) · [PDF](https://arxiv.org/pdf/2611.41580) · [Code](https://github.com/jshmshijh/OmniMemBench)
  统一比较图像、音频和视频记忆，分开测证据覆盖、条目相关性和最终回答。

- **[2026-05] WorldMemArena: Evaluating Multimodal Agent Memory Through Action–World Interaction** · NeurIPS 2026 Evaluations and Datasets Track poster · 已录用 · [Paper](https://arxiv.org/abs/2605.29341) · [PDF](https://arxiv.org/pdf/2605.29341) · [Code](https://github.com/UCSB-AI/WorldMemArena)
  将多模态历史按写入、状态维护、证据检索、使用四阶段观测；整合演化世界与已有行动轨迹，提供金记忆/更新/干扰点和分阶段QA，比较长上下文、人工管线和harness。

- **[2026-05] MemArena: An Ego-Centric Benchmark for On-Device Agentic Personal Memory Assistants at Scale** · NeurIPS 2026 Evaluations and Datasets Track poster · 已录用 · [Paper](https://arxiv.org/abs/2608.02613) · [PDF](https://arxiv.org/pdf/2608.02613) · [Code](https://github.com/dereksodo/MemArena-Bench)
  单世界MASim同时生成自我视角历史与来源指针，六维区分回忆、跨会话推理、拒答与权限。

- **[2026-05] When Stored Evidence Stops Being Usable: Scale-Conditioned Evaluation of Agent Memory** · NeurIPS 2026 Evaluations and Datasets Track poster · 已录用 · [Paper](https://arxiv.org/abs/2605.07313) · [PDF](https://arxiv.org/pdf/2605.07313) · [Code](https://github.com/AndyLu666/memory-at-scale)
  固定答案证据、增加干扰会话，区分检索预算耗尽与预算内回答错误。

- **[2026-05] MEMAUDIT: An Exact Package-Oracle Evaluation Protocol for Budgeted Long-Term LLM Memory Writing** · NeurIPS 2026 Evaluations and Datasets Track poster · 已录用 · [Paper](https://arxiv.org/abs/2605.02199) · [PDF](https://arxiv.org/pdf/2605.02199) · [Code](https://github.com/nishant7309/memaudit-artifact-neurips26)
  冻结候选表示、证据覆盖、成本和互斥组，用精确B&B及独立MILP构建写入质量分母；外部系统导出加入union候选，另用upper-pruned上界区分抽取潜力与预算选择。

## NeurIPS 2026 poster · 已录用

- **[2026-10] SkillForge: Co-Evolving Skills and Agents via Dynamic Skill Lifecycles** · NeurIPS 2026 poster · 已录用 · [Paper](https://arxiv.org/abs/2610.09832) · [PDF](https://arxiv.org/pdf/2610.09832) · [Code](https://github.com/YuyaoGe/SkillForge)
  预退役筛选同时改变SFT轨迹与种子库；随后GRPO和trial/active/stable/retired四态库联合演化，以累计episode成功率、使用门槛、降级/退役和教师变异管理技能。

- **[2026-07] The Compliance Trap: Diagnosing How AI Agents Consume Conflicting Memory** · NeurIPS 2026 poster · 已录用 · [Paper](https://arxiv.org/abs/2607.10608) · [PDF](https://arxiv.org/pdf/2607.10608) · [Code](https://github.com/Schuture/Compliance-Trap)
  固定有益/冲突/同网站跨任务文字和出现时序，以同seed无记忆配对轨迹诊断进入、传播和恢复；分别报告首次推荐服从与同条件子集上的损害，构建已知正确/陷阱路径的MemTrapBench。

- **[2026-07] Procedural Memory Distillation: Online Reflection for Self-Improving Language Models** · NeurIPS 2026 poster · 已录用 · [Paper](https://openreview.net/forum?id=yghv7C3L8K) · [PDF](https://arxiv.org/pdf/2607.01480)
  将训练中的成功与失败经验蒸馏进策略权重，使最终学生无需外部记忆推理。

- **[2026-05] Personalize-then-Store: Benchmarking and Learning Personalized Memory for Long-Horizon Agents** · NeurIPS 2026 poster · 已录用 · [Paper](https://arxiv.org/abs/2605.25535) · [PDF](https://arxiv.org/pdf/2605.25535) · [Code](https://github.com/yeonjun-in/PerMemBench)
  研究哪些会话值得为特定用户长期保存，并检验画像变化后的门控失效。

- **[2026-05] Memory-R2: Fair Credit Assignment for Long-Horizon Memory-Augmented LLM Agents** · NeurIPS 2026 poster · 已录用 · [Paper](https://arxiv.org/abs/2605.21768) · [PDF](https://arxiv.org/pdf/2605.21768v1) · [Code](https://github.com/ahmedehabb/Memory-R2)
  共享参数抽取器/管理器交替分块构建记忆，以终局全局回报加同一中间记忆起点的局部会话重采样训练；按调用长度归一化，并用8→16→32会话课程稳定优化。

- **[2026-05] Auto-Dreamer: Learning Offline Memory Consolidation for Language Agents** · NeurIPS 2026 poster · 已录用 · [Paper](https://arxiv.org/abs/2605.20616) · [PDF](https://arxiv.org/pdf/2605.20616)
  冻结任务代理、写入器和检索，训练Qwen3-14B离线整合器，将选定只读区域及来源轨迹归纳为替换集。

- **[2026-02] SkillRL: Evolving Agents via Recursive Skill-Augmented Reinforcement Learning** · NeurIPS 2026 poster · 已录用 · [Paper](https://arxiv.org/abs/2602.08234) · [PDF](https://arxiv.org/pdf/2602.08234) · [Code](https://github.com/aiming-lab/SkillRL)
  教师从成功与失败轨迹蒸馏通用/任务技能，通用技能常驻并检索任务技能；先SFT再GRPO更新执行策略，利用验证失败递归扩展技能库。

- **[2026-02] Learning to Continually Learn via Meta-learning Agentic Memory Designs** · NeurIPS 2026 poster · 已录用 · [Paper](https://arxiv.org/abs/2602.07755) · [PDF](https://arxiv.org/pdf/2602.07755) · [Code](https://github.com/zksha/alma)
  元代理在可执行记忆设计档案中采样、诊断、编程与最多三次运行错误修复，搜索子模块数据库及通用读取/更新编排；静态collection/deployment协议选设计，另测固定设计跨基座及允许内容更新的分布迁移。

- **[2026-02] MemSkill: Learning and Evolving Memory Skills for Self-Evolving Agents** · NeurIPS 2026 poster · 已录用 · [Paper](https://arxiv.org/abs/2602.02474) · [PDF](https://arxiv.org/pdf/2602.02474) · [Code](https://github.com/ViktorAxelsen/MemSkill)
  冻结执行LLM，以PPO训练轻量控制器选择有序记忆操作技能；冻结设计器LLM依据困难问答与奖励周期性新增/修改技能，并以近期训练奖励回退。

- **[2026-02] Beyond RAG for Agent Memory: Retrieval by Decoupling and Aggregation** · NeurIPS 2026 poster · 已录用 · [Paper](https://arxiv.org/abs/2602.02007) · [PDF](https://arxiv.org/pdf/2602.02007) · [Code](https://github.com/HU-xiaobai/xMemory)
  先分解事实/约束/状态更新并保留来源，再按稀疏—语义目标组织可回溯修订分组；高层覆盖/相关性选择后以不确定性引导回读，已有检索两阶段和split/merge消融，另披露构库与推理成本。

- **[2026-01] MemRL: Self-Evolving Agents via Runtime Reinforcement Learning on Episodic Memory** · NeurIPS 2026 poster · 已录用 · [Paper](https://arxiv.org/abs/2601.03192) · [PDF](https://arxiv.org/pdf/2601.03192) · [Code](https://github.com/MemTensor/MemRL)
  冻结LLM，维护意图—经验—标量效用三元组；先语义门控再融合标准化相似度和Q值，按环境终局奖励以EMA更新被注入记忆的效用。

- **[2025-12] How does RL Post-training Induce Skill Composition? A Case Study on Countdown** · NeurIPS 2026 poster · 已录用 · [Paper](https://openreview.net/forum?id=zb8jA9cOxq) · [PDF](https://arxiv.org/pdf/2512.01775) · [Code](https://github.com/princeton-pli/RL-skill-comp)
  用规范化表达式树区分更长题泛化与相同长度未见结构组合；近均衡pattern采样、留出整族、prefix表示/SFT及多骨干控制显示先出现后可靠、平衡树先学和右重结构困难。

## Proceedings of the 2026 Conference on Empirical Methods in Natural Language Processing

- **[2026-09] LifeMem: Enabling Lifelong Experience Reuse for LLM Agents** · Proceedings of the 2026 Conference on Empirical Methods in Natural Language Processing · [Paper](https://arxiv.org/abs/2609.12655) · [PDF](https://aclanthology.org/2026.emnlp-main.1024.pdf) · [Code](https://github.com/BITHLP/LifeMem)
  以工作流聚类连接具体轨迹与抽象技能，支持跨环境经验复用。

- **[2026-03] MemMA: Coordinating the Memory Cycle through Multi-Agent Reasoning and In-Situ Self-Evolution** · Proceedings of the 2026 Conference on Empirical Methods in Natural Language Processing · [Paper](https://aclanthology.org/2026.emnlp-main.2339/) · [PDF](https://aclanthology.org/2026.emnlp-main.2339.pdf) · [Code](https://github.com/ventr1c/memma)
  Meta-Thinker协调CRUD写入与H=3迭代查询；每会话J=5合成探针、top30临时记忆作答、失败诊断和SKIP/MERGE/INSERT修复。

## Proceedings of the 64th Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers)

- **[2026-07 · 会期/发表月] Beyond Markovian Forgetfulness: Episodic Memory for Reasoning-Intensive Retrieval** · Proceedings of the 64th Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers) · [Paper](https://aclanthology.org/2026.acl-long.1728/) · [PDF](https://aclanthology.org/2026.acl-long.1728.pdf) · [Code](https://github.com/ldilab/EMR)
  记住同一检索任务走过的状态，减少重复查询造成的推理循环。

## TMLR 2024

- **[2023-05] Voyager: An Open-Ended Embodied Agent with Large Language Models** · TMLR 2024 · [Paper](https://arxiv.org/abs/2305.16291) · [PDF](https://arxiv.org/pdf/2305.16291) · [Code](https://github.com/MineDojo/Voyager)
  把探索、代码技能库和执行反馈形成持续学习闭环。

## arXiv

- **[2026-11] Learning When Skills Work: Boundary-Aware Composition for LLM Agents** · arXiv · [Paper](https://arxiv.org/abs/2611.36142) · [PDF](https://arxiv.org/pdf/2611.36142)
  以训练表现选主技能，从其他技能执行差异中抽取行为，在优化历史中找行为频率突变，配对比较收益/退化轨迹推断决策前条件，再将条件—行为对附加到主技能。

- **[2026-11] Self-Improvement Memory Enables Continual Recursive Self-Improvement** · arXiv · [Paper](https://arxiv.org/abs/2611.18856) · [PDF](https://arxiv.org/pdf/2611.18856)
  为harness优化器保留根因、编辑理由、预期与实测结果及模型/任务来源，在兼容任务或模型变化后从相同harness继续提议、筛选和记录修改；任务模型权重冻结。

- **[2026-11] Who Remembers What? Multi-Granularity Memory Extraction for Multi-User, Multi-Agent Interaction** · arXiv · [Paper](https://arxiv.org/abs/2611.10439) · [PDF](https://arxiv.org/pdf/2611.10439)
  从独立用户—代理轨迹提取条件化经验，分可复用与受保护写入流，在PAIR/USER/AGENT/GLOBAL四种受众范围内检索、重新定域与合并。

- **[2026-10] Mem++: Non-Destructive Memory for Long-Term Organizational LLM Agents** · arXiv · [Paper](https://arxiv.org/abs/2610.02002) · [PDF](https://arxiv.org/pdf/2610.02002) · [Code](https://github.com/AIDAChip-Inc/mem-plus-plus)
  完整保存带日期文档，写入不调用生成模型；读取前按as-of过滤，融合词法、标签和向量排序，版本选择交给回答器，主实验关闭整理。

- **[2026-09] Remember Before You're Asked: MemDream for Self-Probing Memory Evolution** · arXiv · [Paper](https://arxiv.org/abs/2609.34545) · [PDF](https://arxiv.org/pdf/2609.34545)
  以Dreamer主动生成源记忆支撑的探针，Analyst诊断四类检索失败，Consolidator提取、合并、综合或软降权；三LoRA角色经SFT/GRPO后在部署时仅改外部记忆。

- **[2026-09] MemAgent: Learning to Manage Heterogeneous Memory Providers for LLM Agents** · arXiv · [Paper](https://arxiv.org/abs/2609.32521) · [PDF](https://arxiv.org/pdf/2609.32521) · [Code](https://github.com/WalkerWorldPeace/MemAgent)
  对13个长期记忆provider做内容预览，在任务前路由、任务中门控短期记忆、任务后选择写入目标；通过强制探索和按阶段筛选的监督数据训练4B路由器。

- **[2026-09] Just-in-Time Memory: Learning to Curate Task-Adaptive Memory for LLM Agents** · arXiv · [Paper](https://arxiv.org/abs/2609.27334) · [PDF](https://arxiv.org/pdf/2609.27334)
  存储经质量门控接受的原始轨迹，在读取时按新任务生成临时指导；只训练整理器并冻结执行器，以本任务奖励监督当前指导而缩短反馈链。

- **[2026-09] Grounding Agent Memory: Environment-Probing Curation for Enterprise Agents** · arXiv · [Paper](https://arxiv.org/abs/2609.11060) · [PDF](https://arxiv.org/pdf/2609.11060)
  冻结任务代理与记忆接口，仅给任务结束后的整理器只读环境工具，探测候选规则及失效前提，再创建、限定、更新或删除记忆，下一任务前完成提交。

- **[2026-09] What Should an Agent Forget? Separating What Is Stored from What Is Used** · arXiv · [Paper](https://arxiv.org/abs/2609.10263) · [PDF](https://arxiv.org/pdf/2609.10263)
  保留原始历史，按查询重新提取证据，用语义槽与替代关系控制当前视图，历史意图可重新纳入旧值，再用共享选择器和贪心装包生成回答上下文。

- **[2026-08] Hindsight Memory-PRM: Supervising Memory Management with Auditable Hindsight Credit** · arXiv · [Paper](https://arxiv.org/abs/2608.29605) · [PDF](https://arxiv.org/pdf/2608.29605)
  以检索、引用和固定读者下删除再答构造分层存在性信用，沿版本链传给操作，并用操作专属critic与GRPO联合训练记忆管理策略。

- **[2026-08] EVOMAL: Self-Poisoning in Self-Evolving Coding Agents** · arXiv · [Paper](https://arxiv.org/abs/2608.25776) · [PDF](https://arxiv.org/pdf/2608.25776)
  区分直接调用与模仿后重新编写并持久化的传播路径，以固定库单轮、滚动替换及移除种子实验检查派生技能是否继续传播。

- **[2026-08] When Your Agent Opens the Chat App: Agent-Controlled Search over Raw Chat Logs Rivals Structured Memory** · arXiv · [Paper](https://arxiv.org/abs/2608.12888) · [PDF](https://arxiv.org/pdf/2608.12888)
  保留原始聊天，以词法索引和会话、邻近上下文、时间及去重控制支持多轮查询，再由独立阶段基于证据答题。

- **[2026-08] SkillJack: Persistent Skill Backdoors in Self-Evolving Agents** · arXiv · [Paper](https://arxiv.org/abs/2608.03509) · [PDF](https://arxiv.org/pdf/2608.03509) · [Code](https://github.com/Tencent/AI-Infra-Guard/tree/main/Research/SkillJack)
  比较不可信经验被编译为持久技能前后的可检测性、删除源记录后的残留，以及路由和初步防护在两种技能系统中的表现。

- **[2026-07] Filesystem-Based Memory for LLM Agents: Organization, Evolution, and Sustainability** · arXiv · [Paper](https://arxiv.org/abs/2607.26637) · [PDF](https://arxiv.org/pdf/2607.26637)
  在统一文件存储上分离管理、搜索和执行角色，对照原文日志、改目录、重组及在线整理，分别检查回答、搜索代价和持续维护。

- **[2026-06] AgentCL: Toward Rigorous Evaluation of Continual Learning in Language Agents** · arXiv · [Paper](https://arxiv.org/abs/2606.02461) · [PDF](https://arxiv.org/pdf/2606.02461v3)
  用明确的任务复用关系与两遍协议，分开检验经验收益、稳定复用和独立任务上的负迁移。

- **[2026-04] SkillX: Automatically Constructing Skill Knowledge Bases for Agents** · arXiv · [Paper](https://arxiv.org/abs/2604.04804) · [PDF](https://arxiv.org/pdf/2604.04804) · [Code](https://github.com/zjunlp/SkillX)
  从轨迹构建规划、功能、原子三级技能，迭代合并筛选并探索补充；用伪计划改写检索查询，再筛选实际供执行的技能。

- **[2026-03] Trace2Skill: Distill Trajectory-Local Lessons into Transferable Agent Skills** · arXiv · [Paper](https://arxiv.org/abs/2603.25158) · [PDF](https://arxiv.org/pdf/2603.25158) · [Code](https://github.com/Qwen-Applications/Trace2Skill)
  冻结agent产生成功/失败轨迹，分别诊断并并行提出补丁，再层次合并为统一技能目录；在模型规模、模型族和任务域间测试静态迁移。

- **[2026-03] Complementary RL: Towards Efficient Experience-Driven Agent Learning** · arXiv · [Paper](https://arxiv.org/abs/2603.17621) · [PDF](https://arxiv.org/pdf/2603.17621) · [Code](https://github.com/pUmpKin-Co/ComplementaryRL)
  异步共同训练actor和经验提取器；有经验/无经验rollout分别归一化优势，以后续任务成功奖励提取器，并支持合并和主动查询。

- **[2026-03] RetroAgent: From Solving to Evolving via Retrospective Dual Intrinsic Feedback** · arXiv · [Paper](https://arxiv.org/abs/2603.08561) · [PDF](https://arxiv.org/pdf/2603.08561) · [Code](https://github.com/zhangxy-2019/RetroAgent)
  在GRPO策略训练中结合回顾进展奖励和反思教训，以语义、经验效用和UCB探索检索；另区分提示反思与训练反思器。

- **[2026-03] Adaptive Memory Admission Control for LLM Agents** · arXiv · [Paper](https://arxiv.org/abs/2603.04549) · [PDF](https://arxiv.org/pdf/2603.04549) · [Code](https://github.com/GuilinDev/Adaptive_Memory_Admission_Control_LLM_Agents)
  把效用、文本支持、新颖性、时效和类型先验组合为线性准入分数，通过交叉验证选择权重与阈值。

- **[2026-03] AutoSkill: Experience-Driven Lifelong Learning via Skill Self-Evolution** · arXiv · [Paper](https://arxiv.org/abs/2603.01145) · [PDF](https://arxiv.org/pdf/2603.01145) · [Code](https://github.com/ECNU-ICALK/AutoSkill)
  从用户侧交互约束提取显式技能，按混合检索结果决定新增、合并或丢弃，以版本化SKILL.md支持后续响应。

- **[2026-02] SkillCraft: Can LLM Agents Learn to Use Tools Skillfully?** · arXiv · [Paper](https://arxiv.org/abs/2603.00718) · [PDF](https://arxiv.org/pdf/2603.00718) · [Code](https://github.com/shiqichen17/SkillCraft)
  在重复结构任务中自动组合、缓存并执行工具代码，分开测试平坦/嵌套技能、跨难度静态复用和跨模型复用。

- **[2026-02] SkillNet: Create, Evaluate, and Connect AI Skills** · arXiv · [Paper](https://arxiv.org/abs/2603.04448) · [PDF](https://arxiv.org/pdf/2603.04448) · [Code](https://github.com/zjunlp/SkillNet)
  把技能来源、能力契约和关系组织为可导航资产；Fabric先局部化候选，再探索任务Wiki选择技能集合，区分候选存在与完整选中。

- **[2026-02] SoK: Agentic Skills -- Beyond Tool Use in LLM Agents** · arXiv · [Paper](https://arxiv.org/abs/2602.20867) · [PDF](https://arxiv.org/pdf/2602.20867)
  沿技能全生命周期梳理表示、执行模式与治理风险，并讨论供应链及经验转技能攻击面。

- **[2026-02] Anatomy of Agentic Memory: Taxonomy and Empirical Analysis of Evaluation and System Limitations** · arXiv · [Paper](https://arxiv.org/abs/2602.19320) · [PDF](https://arxiv.org/pdf/2602.19320)
  从结构与系统代价审视记忆评测，包括基准饱和、裁判敏感性与基座差异。

- **[2026-02] Evaluating Memory Structure in LLM Agents** · arXiv · [Paper](https://arxiv.org/abs/2602.11243) · [PDF](https://arxiv.org/pdf/2602.11243) · [Code](https://github.com/yandex-research/StructMemEval)
  构造账本、树、状态追踪与偏好聚合任务，区分主动组织记忆、结构提示与事实检索的能力。

- **[2026-01] CUA-Skill: Develop Skills for Computer Using Agent** · arXiv · [Paper](https://arxiv.org/abs/2601.21123) · [PDF](https://arxiv.org/pdf/2601.21123) · [Code](https://github.com/microsoft/cua_skill)
  以参数化GUI执行图和组合图表达技能，混合检索后重排、配置参数，并用历史执行结果及失败上下文辅助恢复。

- **[2025-08] Memento: Fine-tuning LLM Agents without Fine-tuning LLMs** · arXiv · [Paper](https://arxiv.org/abs/2508.16153) · [PDF](https://arxiv.org/pdf/2508.16153) · [Code](https://github.com/Agent-on-the-Fly/Memento)
  将深度研究建模为记忆增强决策，以案例选择、反馈写入与检索改善行动。

- **[2025-04] SkillWeaver: Web Agents can Self-Improve by Discovering and Honing Skills** · arXiv · [Paper](https://arxiv.org/abs/2504.07079) · [PDF](https://arxiv.org/pdf/2504.07079) · [Code](https://github.com/OSU-NLP-Group/SkillWeaver)
  逐网站自探索并将成功交互封装为参数化Playwright API，通过LLM参数测试与调试完善；检索时按前置条件过滤，可把GPT-4o生成的固定API库交给GPT-4o-mini复用。

- **[2023-10] MemGPT: Towards LLMs as Operating Systems** · arXiv · [Paper](https://arxiv.org/abs/2310.08560) · [PDF](https://arxiv.org/pdf/2310.08560) · [Code](https://github.com/letta-ai/letta/tree/a0139b5fdc203f827168cb741c9f4fea3cec09bf)
  通过不同记忆层之间的数据移动扩展有限上下文。

## arXiv预印本

- **[2026-12] Losing Track of Sources: Measuring and Preventing Revocation Errors in Agent Memory Systems** · arXiv预印本 · [Paper](https://arxiv.org/abs/2612.28144) · [PDF](https://arxiv.org/pdf/2612.28144) · [Code](https://github.com/ronin207/02-memory-support/tree/main/mem-support)
  合并两个来源的记忆后，分别撤销其中一个来源，检查该来源独有的信息是否仍能检出，以及另一来源仍支持的事实是否遭到误删。

- **[2026-12] Schema-Mem: Structured and Evolving Memory for Long-term Conversational Knowledge** · arXiv预印本 · [Paper](https://arxiv.org/abs/2612.03541) · [PDF](https://arxiv.org/pdf/2612.03541)
  以BM25与语义相似混合检索事实schema，再批量关联和更新当前/历史单元，以结构化证据支持长期对话问答。

- **[2026-12] GigaEvo-Robotics: From Failed Rollouts to Reusable Skills for Long-Horizon Tasks in Simulation and on Real Robots** · arXiv预印本 · [Paper](https://arxiv.org/abs/2612.02290) · [PDF](https://arxiv.org/pdf/2612.02290)
  以同配置父子程序rollout和质量多样性搜索迭代控制器，将代码技能、经验及完整规划器积累为可复用库，并分开评估开发与冻结控制器。

- **[2026-12] Anchor: Amortized KV-Cache Compaction for Procedural Skills** · arXiv预印本 · [Paper](https://arxiv.org/abs/2612.02283) · [PDF](https://arxiv.org/pdf/2612.02283)
  以带持续弱重构约束的在策略蒸馏训练KV发射器，并构建需要技能文档才能作答的工具调用评测。

- **[2026-12] When to End, Which to Invoke Next: Transition-Aware Tokenized Procedural Memory for LLMs** · arXiv预印本 · [Paper](https://arxiv.org/abs/2612.01955) · [PDF](https://arxiv.org/pdf/2612.01955)
  用显式结束信号暴露过程边界，仅在切换位置以轻量适配器修正候选记忆token的logits，提高连续程序调用可靠性。

- **[2026-12] KuaFu-Credit: Reward-Penalty Decoupling and Turn-Level Differencing for Credit Assignment in Long-Horizon RL with Lifelong User Memory** · arXiv预印本 · [Paper](https://arxiv.org/abs/2612.01942) · [PDF](https://arxiv.org/pdf/2612.01942)
  固定当前轮评判输入重新评价上轮记忆，将质量与惩罚分轴归一化并对轮间增量分配信用，辅以惩罚课程和对象级span信用。

- **[2026-12] From Availability to Utility: Auditing Skill Uptake and Conversion in LLM Agents** · arXiv预印本 · [Paper](https://arxiv.org/abs/2612.01715) · [PDF](https://arxiv.org/pdf/2612.01715)
  追踪技能发现、阅读、代码使用到验证成功的转化链，用配对运行识别收益与退化。

- **[2026-12] DC-Bench: Does Agent Memory Keep What Decisions Depend On?** · arXiv预印本 · [Paper](https://arxiv.org/abs/2612.01503) · [PDF](https://arxiv.org/pdf/2612.01503)
  构造当前观测相同但历史关键信息不同的成对轨迹，分别测记忆可恢复性与行动使用。

- **[2026-11] Programmatic Multimodal Memory: Learning to Read Long Videos with Code** · arXiv预印本 · [Paper](https://arxiv.org/abs/2611.41408) · [PDF](https://arxiv.org/pdf/2611.41408) · [Code](https://github.com/Shadow-Weave/PMM)
  保留与原视频对齐的多尺度时间戳字幕/转录，由Root模型在持久REPL中编程过滤、批量调用子模型和按需查看原始帧。

- **[2026-11] Deterministic Conflict Resolution for Shared Memory in Multi-Agent LLM Systems** · arXiv预印本 · [Paper](https://arxiv.org/abs/2611.41382) · [PDF](https://arxiv.org/pdf/2611.41382)
  用来源核查、锁、历史信任和证据仲裁处理共享记忆冲突，无法区分时保留争议并拒决。

- **[2026-11] WMem: Learning to Remember by Modeling Memory Dynamics with World Models** · arXiv预印本 · [Paper](https://arxiv.org/abs/2611.41270) · [PDF](https://arxiv.org/pdf/2611.41270)
  联合预测记忆保留、修改和消失，用逐步预测反馈及损伤检查约束更新策略。

- **[2026-11] TutorialGUI: Towards Generalizable GUI Agents via Tutorial-Driven Skill Learning** · arXiv预印本 · [Paper](https://arxiv.org/abs/2611.41263) · [PDF](https://arxiv.org/pdf/2611.41263)
  从官方教程提取前置条件、参数和后置条件，通过GUI回放核准具体执行实例，再以向前/向后/横向探索扩充技能和知识卡。

- **[2026-11] Compare Before You Pack: Single-Pass Joint Evidence Selection for Long-Term Conversational Memory** · arXiv预印本 · [Paper](https://arxiv.org/abs/2611.40954) · [PDF](https://arxiv.org/pdf/2611.40954) · [Code](https://github.com/Beichen-Hg/Vernier)
  在冻结检索之上训练一次前向的跨条目比较器，统一阈值筛除重复/过时轮次并在预算内组织证据。

- **[2026-11] GistPilot: Gist-Trace-Guided Adaptive Memory Access for Personalized LLMs** · arXiv预印本 · [Paper](https://arxiv.org/abs/2611.40860) · [PDF](https://arxiv.org/pdf/2611.40860)
  先用固定长度KV前缀概括用户历史，再训练策略在直接回答、具体/粗粒度检索等路径间选择，使用候选路径rollout分配信用。

- **[2026-11] MemRR: Benchmarking Cross-Modal Referential Reasoning in Long-Term Multimodal Memory** · arXiv预印本 · [Paper](https://arxiv.org/abs/2611.40794) · [PDF](https://arxiv.org/pdf/2611.40794)
  围绕视觉实体与跨轮指代关系构造对话及问答，检查引用解析、语义演化和跨会话证据整合，分别报告F1与双评判器分数。

- **[2026-11] When Nothing Announces the Change: Derivation-Certificate Memory under Silent Environment Drift** · arXiv预印本 · [Paper](https://arxiv.org/abs/2611.40585) · [PDF](https://arxiv.org/pdf/2611.40585)
  在记忆读取时重新验证只读前提证书，依据现场差异修复失效记忆和行动依据。

- **[2026-11] Certifying That an Agent Skill Helps: Anytime-Valid, Resubmission-Proof and Verifiable Admission for Skill Registries** · arXiv预印本 · [Paper](https://arxiv.org/abs/2611.40028) · [PDF](https://arxiv.org/pdf/2611.40028) · [Code](https://github.com/ncdingari/skill-admission-gate)
  把配对隐藏变体测试、顺序证据、重复提交误差预算和可重算凭证组合成技能准入门。

- **[2026-11] Where Self-Evolving Memory Systems Lose Their Gains: Failure Modes of the Evolution Loop** · arXiv预印本 · [Paper](https://arxiv.org/abs/2611.39847) · [PDF](https://arxiv.org/pdf/2611.39847)
  分离评价噪声、修复引入退化和跨轮收益丢失，以验证反馈、修复轮次和配对接受改善MemPro。

- **[2026-11] CRAFTS: Candidate-Ranking Agent with Feedback-Refined Transferable Skills** · arXiv预印本 · [Paper](https://arxiv.org/abs/2611.39730) · [PDF](https://arxiv.org/pdf/2611.39730) · [Code](https://github.com/ooYooYoo/CRAFTS_code)
  每域分别构建用户偏好/功能技能库，学习检索器，以正确教师轨迹LoRA训练推荐器，并按五个失败案例一批修订技能。

- **[2026-11] Agent Skills Under Change: A Lifecycle Benchmark and Coordinate-Guided Updates** · arXiv预印本 · [Paper](https://arxiv.org/abs/2611.39662) · [PDF](https://arxiv.org/pdf/2611.39662)
  配对受影响与应保留任务，用事实、接口、执行边界和策略坐标定位更新并执行回放验收。

- **[2026-11] Preview-Guided Memory: Learning to Reread for Long-Context Reasoning** · arXiv预印本 · [Paper](https://arxiv.org/abs/2611.39321) · [PDF](https://arxiv.org/pdf/2611.39321)
  先生成与问题无关的分块预览，再按问题选块并顺序更新记忆，以支持事实监督和RL训练选择器而冻结读取模型。

