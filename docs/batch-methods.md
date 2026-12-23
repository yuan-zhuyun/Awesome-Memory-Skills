# 记忆与技能：方法与实验条件

[README](../README.md) · [Research Insights](insights.md)

## [2025-07] Evaluating Memory in LLM Agents via Incremental Multi-Turn Interactions

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/fd1eff9dd295df50a41f2521942fa31d-Abstract.html) · [PDF](https://arxiv.org/pdf/2507.05257) · [Code](https://github.com/HUST-AI-HYZ/MemoryAgentBench)

**方法** — 将长上下文材料改造成逐块写入的多轮记忆任务，分别测准确检索、测试时学习、长程理解与选择性遗忘，并新增EventQA和FactConsolidation。

**实验与解释** — v4表1汇总2071个问题，历史长度约103K–1.44M token；同一历史可对应多个问题。LongMemEval(S*)采用5段长历史和300问；分类、推荐、摘要与事实更新分别使用Accuracy、Recall@5、F1等指标。FactConsolidation显式规定较新序号优先，衡量冲突更新后的回答。

**任务与指标** — MemoryAgentBench：多轮文本块→问答/分类/推荐/摘要；问题与历史分别计数。EventQA、FactConsolidation及改造后的长上下文任务；三类参照为全上下文、RAG和agentic memory。原始数据集许可分别沿上游条款。

**版本** — 2507.05257v4; Sections 3–4; Tables 1–2; Appendix B; arXiv v4, 33 pages

## [2025-08] Memp: Exploring Agent Procedural Memory

[Paper](https://aclanthology.org/2026.findings-acl.866/) · [PDF](https://arxiv.org/pdf/2508.06433) · [Code](https://github.com/zjunlp/MemP)

**方法** — 以Build、Retrieve和Update组织程序记忆，对照原轨迹、抽象脚本及两者结合，并在新执行后增改删记忆，测试强模型知识向弱模型的复用。

**实验与解释** — TravelPlanner分别报告常识约束、硬约束与步数；ALFWorld区分Dev、Test成功率和步数。GPT-4o在表1的ALFWorld Test由42.14升至77.86，而TravelPlanner硬约束从12.88变为9.76。不同目标的变化可用于选择记忆粒度，在线更新与静态库也应分别比较。

**任务与指标** — TravelPlanner：任务要求与工具→旅行计划，常识/硬约束和步骤；ALFWorld：文本观测→交互行动，episode成功与步骤。按原训练/开发/测试划分构库，跨模型比较固定同一记忆库和测试任务。

**版本** — 2508.06433v4; Sections 3–4; Tables 1–3; Appendix C; arXiv v4, 13 pages

## [2025-12] Remember Me, Refine Me: A Dynamic Procedural Memory Framework for Experience-Driven Agent Evolution

[Paper](https://aclanthology.org/2026.findings-acl.829/) · [PDF](https://aclanthology.org/2026.findings-acl.829.pdf) · [Code](https://github.com/agentscope-ai/ReMe)

**方法** — 从成功、失败及成败对照中提炼关键经验，以适用情景索引并重排、改写；在线选择性加入经验，并按至少5次调用后的成功效用比例维护记忆。

**实验与解释** — BFCL-V3采用50题构库、150题评测；AppWorld为90训练题和168个test-normal任务。Avg@4为四次尝试平均成功，Pass@4为至少一次成功；三独立运行报告均值和标准差。表1中8B动态ReMe的平均Avg@4为34.94、Pass@4为55.03；14B无记忆分别为35.62、54.65。

**任务与指标** — BFCL-V3与AppWorld：工具任务→多步调用轨迹。构库采样、LLM验证、检索重排/改写与失败反思分别计费；主配置任务初始检索top5、最多30步、失败反思上限3次。

**版本** — ACL 2026 Findings official PDF, 20 pages; Sections 3.2–3.4 and 4; Tables 1–6; Appendix B

## [2025-05] How Memory Management Impacts LLM Agents: An Empirical Study of Experience-Following Behavior

[Paper](https://aclanthology.org/2026.acl-long.27/) · [PDF](https://arxiv.org/pdf/2505.16067) · [Code](https://github.com/yuplin2333/agent_memory_manage)

**方法** — 控制记忆加入与删除策略，研究相似经验引导后续输出的行为，并用后续执行效用维护被多次调用的历史记录。

**实验与解释** — 实验覆盖RegAgent、EHRAgents、AgentDriver和CIC-IoT Agent，分别报告SR或Accuracy及记忆条目数。初始记忆相同，比较固定库、全加入、三种自动评判和严格筛选；严格筛选用真值模拟oracle。后续任务效用同时受调用情境与评判质量影响，适合与共享轨迹配对干预联合研究。

**任务与指标** — 四类应用任务→预测/数据库问答/驾驶规划/分类结果；统计单位为执行任务与记忆条目。比较评判器、调用次数门槛与删除阈值时固定任务顺序、初始记忆和检索预算。

**版本** — 2505.16067v2; Sections 3–4; Table 1; Appendix A; arXiv v2, 21 pages

## [2026-08] MemGuard: Persisting Verifier Signals for LLM-Agent Memory Governance

[Paper](https://aclanthology.org/2026.emnlp-main.423/) · [PDF](https://arxiv.org/pdf/2608.21867) · [Code](https://github.com/whyyyyy123/MemGuard)

**方法** — 把验证器的奖励、置信、标签与验证时间保留为生命周期元数据，用于记忆准入、正向经验与失败警示检索、冲突处理、摘要和归档。

**实验与解释** — 分析采用arXiv v1；正式出处为EMNLP 2026。四骨干×四基准、五种子比较记忆系统与verifier-only控制，并单列验证/治理token及延迟。主方法限制在线组件访问未来任务和评测真值；后验真值审计、模拟标签噪声和跨族替换分别检查验证信号。正式版与稿件的作者排列分别保存。

**任务与指标** — Terminal-Bench 2.0、SWE-bench Verified、WebArena、Mind2Web：终端/补丁/网页任务→执行结果。SR、Resolve Rate、步级成功和平均步数沿各任务口径保存；连续任务流维护同一记忆库。

**版本** — 2608.21867v1; Sections 3–4; Tables 1–3; Appendices A/C/D; arXiv v1, 30 pages

## [2026-03] Retrieval-Augmented LLM Agents: Learning to Learn from Experience

[Paper](https://aclanthology.org/2026.emnlp-main.57/) · [PDF](https://arxiv.org/pdf/2603.18272)

**方法** — 保存原始成败轨迹并检索为行动上下文，将同一检索接口纳入LoRA监督微调，比较静态/逐步检索及不同经验来源对未见任务组的适应。

**实验与解释** — 分析采用arXiv v2。ALFWorld与ScienceWorld先按任务组划分Easy训练和Hard评测；部分检索设置允许Hard组参考轨迹，应明确经验来源。微调使用成功训练轨迹，检索库可含成败轨迹；默认贪心解码，比较top1/2/4及静态/动态检索。表1跨论文对照与同设置消融分列。

**任务与指标** — ALFWorld六类任务、ScienceWorld十类主题：文本观测→行动，报告episode成功。分别标明官方组内留出与整组Easy/Hard划分，参数训练集、检索索引和评测任务各自记录。

**版本** — 2603.18272v2; Sections 3–4; Table 1; Appendices B/G; arXiv v2, 47 pages

## [2026-03] CLAG: Adaptive Memory Organization via Agent-Driven Clustering for Small Language Model Agents

[Paper](https://aclanthology.org/2026.findings-acl.824/) · [PDF](https://arxiv.org/pdf/2603.15421) · [Code](https://github.com/dmis-lab/CLAG)

**方法** — 用小模型代理将新记忆路由到语义簇，在簇内更新内容与画像；查询先选择相关簇，再检索簇内证据，以局部组织控制主题干扰。

**实验与解释** — Qwen3-0.6B、Llama3.2-1B和DeepSeek-R1-Distill-Qwen-1.5B上比较LoCoMo、HotpotQA与BioASQ，主指标为F1和BLEU-1。检索诊断另用E-F1、Recall@K和nDCG@K；可变条目数方法在独立预算感知对照中处理。表2检索耗时与端到端耗时分别记录。

**任务与指标** — LoCoMo对话、HotpotQA多跳文档与BioASQ专业问答：历史/文档与问题→回答和证据。按问题类型及领域记录覆盖；查询和共享历史的统计层级分开，MiniLM-L6-v2提供向量表示。

**版本** — 2603.15421v2; Sections 3–5; Tables 1–5; Appendices D/I; arXiv v2, 20 pages

## [2026-01] AMA: Adaptive Memory via Multi-Agent Collaboration

[Paper](https://aclanthology.org/2026.findings-acl.152/) · [PDF](https://arxiv.org/pdf/2601.20352) · [Code](https://github.com/Sherlockwz/AMA)

**方法** — Constructor构建原文、事实与情景三粒度记忆，Retriever按查询意图路由，Judge决定通过、重检索或刷新，Refresher定向维护冲突记录。

**实验与解释** — 分析采用arXiv v4。LoCoMo上测试两类API模型和Qwen3-8B/30B，LongMemEval仅用GPT-4o-mini；温度0，最多两轮检索。F1、BLEU-1、LLM Score与LongMemEval Pass@1分别报告。表4统计推理输入token和延迟，构库、嵌入及维护费用可沿阶段另记。

**任务与指标** — LoCoMo和LongMemEval：多会话历史→问答；按单跳、多跳、时间、开放域和知识更新等类型分析。对照相同响应骨干，保留Judge、动态topK与检索轮数配置。

**版本** — 2601.20352v4; Sections 3–4; Tables 1–4; Appendices A/C; arXiv v4, 22 pages

## [2026-07] Text2Mem: A Unified Memory Operation Language for Memory Operating System

[Paper](https://aclanthology.org/2026.findings-acl.100/) · [PDF](https://aclanthology.org/2026.findings-acl.100.pdf) · [Code](https://github.com/MemTensor/text2mem)

**方法** — 将自然语言意图写成包含stage、op、target、args与meta的操作契约，经验证、解析和适配执行十二种记忆操作，并用SQL断言评价目标状态。

**实验与解释** — 正式版实验采用SQL参考后端，按中英文、直接/间接指令、单操作/工作流分层。SMA测结构相似，ESR测可执行性，EMR以满足的SQL断言数为分子、全部断言为分母。表2的GPT-5 Avg ESR为0.9662、EMR为0.2826，两个统计对象分别解释。较早arXiv稿作者写法和内容有差异，日期字段保持未知。

**任务与指标** — Text2Mem Benchmark：自然语言、前置记忆状态→schema序列及后置状态；统计指令实例与SQL断言。合成工作情景经schema验证，比较五类模型；场景/模板家族留出可作为泛化比较轴。数据和代码许可按作者仓库逐项确认。

**版本** — ACL 2026 Findings official PDF, 15 pages; Sections 3–4.3; Tables 1–3; Appendices A/E/F; official PDF, 15 pages

## [2026-01] BMAM: Brain-inspired Multi-Agent Memory Framework

[Paper](https://aclanthology.org/2026.findings-acl.1973/) · [PDF](https://arxiv.org/pdf/2601.20465) · [Code](https://github.com/innovation64/BMAM)

**方法** — 将情景、语义、显著性与控制组织成分工记忆子系统，以时间线、混合检索和异步巩固连接跨会话信息管理。

**实验与解释** — v2表1列LoCoMo的10组对话与1986问、LongMemEval的500问、PersonaMem的20用户与589问、PrefEval的1000问。独立对话组或用户之间重置持久记忆，组内按时间保留历史。部分基线结果引自MemOS研究，另有GPT-4o-mini重跑；比较时逐列保留模型与结果来源。脑区名称对应实现分工，实验测量对象为问答、时间推理和偏好表现。

**任务与指标** — 多会话历史→事实、关系、时间和个性化回答。对话组、用户与问题分别计数；Accuracy、PersonaMem选择题准确率与PrefEval个性化率按各自任务汇总。消融可固定同一骨干和历史顺序，分别比较时间线、检索融合与巩固调度；数据入口与访问条款沿LoCoMo、LongMemEval、PersonaMem、PrefEval各自发布版本。

**版本** — 2601.20465v2, 23 pages; Sections 3–4; Table 1; evaluation protocol and baseline provenance

## [2026-05] RecMem: Recurrence-based Memory Consolidation for Efficient and Effective Long-Running LLM Agents

[Paper](https://aclanthology.org/2026.findings-acl.1619/) · [PDF](https://aclanthology.org/2026.findings-acl.1619.pdf)

**方法** — 先将交互原文轻量向量化存储，遇到语义相近内容持续复现后再触发情景巩固，并从原交互与情景摘要中细化语义事实。

**实验与解释** — 采用逐轮摄入协议，在LoCoMo与LongMemEval-S上比较GPT-4o-mini、GPT-4.1-mini，两种骨干分别与基线共享模型版本；任务分数为三次运行平均。构库token统计每段对话的输入与输出，查询token按每个问题统计。表1中GPT-4o-mini的RecMem为72.47准确率、202.4K构库token、2.73K查询token。LoCoMo触发阈值为相似度0.7和计数5，LongMemEval-S为0.6和4。

**任务与指标** — LoCoMo为10组多会话历史，LongMemEval-S为500测试问及对应历史；问题与共享历史关系随原数据保存。主要指标为GPT-4o-mini语义评判Accuracy，附录补F1；构库、查询和向量化分别记账。比较复现阈值时固定召回预算和问题顺序，并按事实复现频率、信息更新与时间推理分组。官方数据访问与许可沿各基准原始发布。

**版本** — ACL 2026 Findings official PDF, 24 pages; Sections 3–4; Tables 1–2; Appendix D/E references

## [2025-06] PersonaAgent: Bridging Memory and Action for Personalized LLM Agents

[Paper](https://aclanthology.org/2026.findings-acl.1315/) · [PDF](https://aclanthology.org/2026.findings-acl.1315.pdf)

**方法** — 以用户专属persona提示连接情景、语义记忆与工具行动，再通过最近交互的模拟响应和真实响应之间的文字反馈更新persona。

**实验与解释** — 主实验以Claude-3.5 Sonnet统一输入与输出格式，比较Prompt、ICL、RAG、PAG、ReAct与MemBank。LaMP-1、2M、2N使用Accuracy与F1，LaMP-3使用MAE和RMSE；表2的PersonaAgent在LaMP-1为0.919准确率，在LaMP-3为0.241 MAE。附录按每个用户的时间顺序区分profile历史与最终测试集；测试时对齐显式使用带真实响应的近期交互，反馈可用时点与最终评价查询应分别记录。

**任务与指标** — LaMP-1引文二分类、LaMP-2M电影标签、LaMP-2N新闻类别、LaMP-3产品评分；附录扩展LaMP-4新闻标题与LaMP-5学术标题生成。样本单位为用户条件化预测，用户历史与测试查询分开。可在同一工具集合下比较记忆检索、persona更新和行动选择的独立作用，并记录反馈次数、后台优化token与响应延迟。数据访问沿LaMP原始发布。

**版本** — ACL 2026 Findings official PDF, 19 pages; Sections 2–3; Table 2; Appendix F and task definitions

## [2026-01] MemoBrain: Executive Memory as an Agentic Brain for Reasoning

[Paper](https://aclanthology.org/2026.findings-acl.127/) · [PDF](https://aclanthology.org/2026.findings-acl.127.pdf) · [Code](https://github.com/qhjqhj00/MemoBrain)

**方法** — 把推理episode抽象成带依赖关系的thought图，以FOLD压缩已解决子轨迹，以FLUSH保留历史尝试的简要结构，调度有限工作上下文。

**实验与解释** — GAIA采用103个纯文本验证问题，WebWalkerQA为680问，二者使用在线Google搜索；BrowseComp-Plus为830问与固定网页候选库，使用本地稠密检索。表1报告Pass@1，带匕首基线来自原论文。表2的DeepResearch-30B-A3B加MemoBrain后，Accuracy由51.93变为60.36，搜索调用由17.14变为27.12；任务收益、搜索预算与记忆模型开销各自保存。

**任务与指标** — 工具增强问题→检索行动、推理轨迹与最终答案；问题、搜索调用与thought节点分别计量。方法主要研究单任务中的推理轨迹管理；跨任务技能复用可作为单独实验。对照FOLD、FLUSH、直接删除和随机删除时固定工作窗口、基础代理与搜索接口；基准访问遵循GAIA、WebWalkerQA与BrowseComp-Plus各自版本和许可。

**版本** — ACL 2026 Findings official PDF, 17 pages; Sections 3–4; Tables 1–2; Appendix A.1

## [2025-09] ReasoningBank: Scaling Agent Self-Evolving with Reasoning Memory

[Paper](https://iclr.cc/virtual/2026/poster/10007887) · [PDF](https://arxiv.org/pdf/2509.25140) · [Code](https://github.com/google-research/reasoning-bank)

**方法** — 从自评成功和失败轨迹提取标题、描述与策略正文，检索后注入系统指令；MaTTS利用同题多条经历对照提炼记忆并支持后续任务。

**实验与解释** — WebArena表1覆盖五个子集共684任务，报告成功率与交互步数，MaTTS并行配置k=5且最终按pass@1评价。Gemini-2.5-flash的无记忆、ReasoningBank、加MaTTS成功率分别为40.5、48.8、51.8；对同题新增轨迹、评判、提炼与后续测试分别计费。轨迹自评依据任务与轨迹，正式测试结果由基准评测器给出。v2为实际阅读的作者稿，会议身份来自ICLR2026官方目录和对应页面。

**任务与指标** — WebArena网页行动、Mind2Web跨任务/网站/领域操作、SWE-Bench-Verified软件问题解决，分别保存SR、步数与解决率。记忆从空库开始随任务流累积；任务顺序、模型、检索预算和MaTTS轨迹数是关键配置。比较同一题目的即时多采样收益与历史记忆迁移收益时分别固定变量，保留构库轨迹到测试任务的映射。数据与环境许可随上游基准及作者仓库条款。

**版本** — 2509.25140v2, 30 pages; Sections 3–4; Tables 1–3; Appendix A.1

## [2026-03] AMemGym: Interactive Memory Benchmarking for Assistants in Long-Horizon Conversations

[Paper](https://iclr.cc/virtual/2026/poster/10007039) · [PDF](https://arxiv.org/pdf/2603.01966)

**方法** — 先定义用户状态、变化轨迹与问题，再让用户模拟器和被测助手互动；用总体问答、归一化记忆分数和write/read/utilization诊断连接行动与记忆。

**实验与解释** — base配置为演化期10、每问所需状态2、每次状态暴露间交互4；extra为20、3、10。每种配置20用户画像、每画像10问题，共200问，并在Np+1个位置重复测试状态相关答案。归一化记忆分数为(overall-random)/(upper-bound-random)，upper-bound向助手提供真值用户状态。表2显示on-policy互动与off-policy回放可产生不同排序；比较时固定状态蓝图并分别保存各助手的实际对话。

**任务与指标** — 结构化用户画像、时间变化状态与自然互动→个性化回答。画像、问题、时期与会话轮数分开统计，同问跨时期答案随状态改变。write/read/utilization通过状态探测与最近写入位置进行操作性归因；人工元评价分别抽查状态暴露、状态一致性与答案判定。可固定生成、嵌入与评判模型，比较AWI、AWE、RAG与原生上下文，并保存检索topk、写入频率和短期消息预算。结构化蓝图和状态探测设置见论文第3节。

**版本** — 2603.01966v1, 38 pages; Sections 3–4; Table 2; state-exposure meta-evaluation

## [2025-10] Beyond a Million Tokens: Benchmarking and Enhancing Long-Term Memory in LLMs

[Paper](https://iclr.cc/virtual/2026/poster/10006595) · [PDF](https://arxiv.org/pdf/2510.27246) · [Code](https://github.com/mohammadtavakoli78/BEAM)

**方法** — 构造连贯长对话与多种记忆能力问题，LIGHT结合情景索引、近期工作记忆和累积scratchpad，分别提供原始片段与归纳信息。

**实验与解释** — BEAM含100段对话、2000个人工验证问题，每段对话每种能力选2问。九类能力采用原子nugget的0/0.5/1评分，事件排序使用Kendall tau-b并先对齐事件。规模含128K、500K、1M与10M token；10M配置中的长上下文基线读取窗口能容纳的最近片段。LIGHT按轮提取索引与scratchpad，后者超过30K token时压缩为15K；查询时再按问题过滤。

**任务与指标** — 长对话→检索、指令、信息更新、时间与事件顺序等能力回答；统计对话数、问题数和每项nugget，保留同一历史多问的关联。工作窗口、原始历史、检索片段与scratchpad长度分别报告。构库提取、压缩、过滤和最终生成的模型与token分别记账；按用户、主题和长度组比较泛化。代码和数据入口为作者BEAM仓库，各数据许可与访问条件以仓库具体目录和发布版本为准。

**版本** — 2510.27246v2, 87 pages; Sections 2–4; nugget evaluation; LIGHT construction and budget settings

## [2025-10] Agentic Context Engineering: Evolving Contexts for Self-Improving Language Models

[Paper](https://iclr.cc/virtual/2026/poster/10008343) · [PDF](https://arxiv.org/pdf/2510.04618) · [Code](https://github.com/ace-agent/ace) · [Venue](https://iclr.cc/virtual/2026/poster/10008343)

**方法** — Generator执行任务，Reflector提炼经验，Curator将局部增量合并到结构化playbook；通过条目级更新与去重维护可累积的上下文策略。

**实验与解释** — AppWorld按test-normal和test-challenge分别报告TGC与SGC，领域任务包括FiNER、Formula、DDXPlus与BIRD-SQL。离线在训练集适应后用pass@1评测；在线对每条测试样本先预测再更新，所有方法共享同一打乱后的任务顺序。构建、反思、整理和任务执行费用按阶段保存。方法与设置采用32页arXiv v3。

**任务与指标** — 多步工具任务或领域查询→环境结果或预测答案；任务、情景与playbook条目分别计数。FiNER有139类实体标签，其他任务沿自身准确性口径。在线学习保留每次预测前的库快照、可用反馈和增量补丁，比较同权重、同任务顺序下的整体改写与局部合并。数据与环境按AppWorld及各上游基准版本和访问条款。

**版本** — 2510.04618v3; Sections 3–4; incremental delta updates, grow-and-refine, and offline/online evaluation; arXiv v3

## [2025-10] AssoMem: Scalable Memory QA with Multi-Signal Associative Retrieval

[Paper](https://iclr.cc/virtual/2026/poster/10008829) · [PDF](https://arxiv.org/pdf/2510.10397) · [HTML](https://arxiv.org/html/2510.10397v1) · [Code](https://github.com/facebookresearch/AssoMem) · [Venue](https://iclr.cc/virtual/2026/poster/10008829)

**方法** — 将对话话语关联到自动抽取的clue节点，形成联想记忆图，再融合相关性、重要性与时间对齐信号，以互信息驱动权重适应查询。

**实验与解释** — 使用LongMemEval原始s/m及作者扩展l设置，并引入合成多说话人MeetingQA。检索指标在话语级计算Recall@K和nDCG@K；回答另报Acc@6、Acc@10、BERTScore与Faithfulness。生成器中部分规模进行检索条件微调，70B和120B采用免微调配置，模型与训练条件分列。表1的LME-m设置中AssoMem R@6为80.87、Acc@6为64.01。方法与设置采用arXiv v1。

**任务与指标** — 历史对话/会议记录与问题→证据话语及回答；原始记录、clue、图节点与问题分别统计。MeetingQA附有话语有用性标注，LongMemEval-l为该研究扩展版本。按语义相近干扰密度、时间条件和记忆规模分组，分别记录构图、时序表示、检索融合与生成训练开销。数据入口沿作者仓库及上游LongMemEval发布条款。

**版本** — 2510.10397v1; Sections 3–4; Tables 1–2; dataset construction and retrieval/generation metrics; native arXiv v1 HTML

## [2025-05] Embodied Agents Meet Personalization: Investigating Challenges and Solutions Through the Lens of Memory Utilization

[Paper](https://iclr.cc/virtual/2026/poster/10010718) · [PDF](https://arxiv.org/pdf/2505.16348) · [HTML](https://arxiv.org/html/2505.16348v4) · [Code](https://github.com/Connoriginal/MEMENTO) · [Venue](https://iclr.cc/virtual/2026/poster/10010718)

**方法** — 用相同环境目标的获取与使用两阶段任务，检验物体个人语义和用户习惯的记忆利用；分层用户画像图将个人知识独立组织后提供给规划器。

**实验与解释** — Memento包含438个episode：获取阶段201、单记忆使用201、联合记忆36；获取与单记忆各含89个物体语义和112个用户习惯任务。采用Habitat 3.0与PartNR任务基础，提供gold perception和motor skills以聚焦高层规划。指标为Percent Complete、Success Rate、规划周期和模拟步数；阶段差值随对应参考episode保存。方法与设置采用arXiv v4。

**任务与指标** — 个性化指令、环境状态和历史→目标解释、技能选择及物体重排。联合记忆36题分为12个物体语义、12个用户习惯和12个混合任务；获取/使用阶段的目标和记忆来源配对保留。任务、子目标、记忆条目与模拟步骤各自计量。可固定目标和执行技能，分别干预指令中的个人引用、检索记录与画像图边，观察记忆怎样改变规划。代码数据入口为作者MEMENTO，环境资源另沿Habitat/PartNR条款。

**版本** — 2505.16348v4; Memento construction; Models & Implementation Details; Table 1; Dataset Statistics; native arXiv v4 HTML

## [2026-03] Evoking User Memory: Personalizing LLM via Recollection-Familiarity Adaptive Retrieval

[Paper](https://iclr.cc/virtual/2026/poster/10008269) · [PDF](https://arxiv.org/pdf/2603.09250) · [Code](https://github.com/Applied-Machine-Learning-Lab/ICLR2026_RF-Mem) · [Venue](https://iclr.cc/virtual/2026/poster/10008269)

**方法** — 以候选相似分数均值和熵估计熟悉度，高熟悉度直接检索，低熟悉度进入聚类和alpha-mix查询向量扩展的Recollection分支。

**实验与解释** — PersonaMem覆盖7类任务、32K/128K/1M token记忆及最多60个多轮会话；另评PersonaBench和LongMemEval。PersonaMem报告个性化回答Accuracy，另两基准以Recall@K测记忆召回。同一向量库上比较Dense Retrieval、纯Recollection与自适应路径，Full Context另报窗口限制。方法与设置采用36页arXiv v1。

**任务与指标** — 用户历史与查询→检索证据或个性化回答；用户、会话、问题与语料规模配置分别统计。控制嵌入、候选集合和最终topK，可比较熟悉度校准、聚类扩展及门控各自作用；记录分支比例、迭代次数、检索时延和回答成本。数据入口沿PersonaMem、PersonaBench、LongMemEval及作者实现各自发布版本与条款。

**版本** — 2603.09250v1; Sections 2–3; Table 1; retrieval-only baselines and adaptive-path experiments; arXiv v1

## [2025-05] From Single to Multi-Granularity: Toward Long-Term Memory Association and Selection of Conversational Agents

[Paper](https://iclr.cc/virtual/2026/poster/10008001) · [PDF](https://arxiv.org/pdf/2505.19549) · [HTML](https://arxiv.org/html/2505.19549v2) · [Code](https://github.com/Applied-Machine-Learning-Lab/ICLR2026_MemGAS) · [Venue](https://iclr.cc/virtual/2026/poster/10008001)

**方法** — MemGAS将会话、轮次、摘要与关键词等粒度关联成记忆，通过高斯混合模型连接新旧内容，以熵路由选择粒度并用LLM过滤检索结果。

**实验与解释** — 评测LoCoMo、Long-MT-Bench+与LongMemEval-s/m，使用GPT-4o-mini、Contriever和温度0。主设置top3按方法取会话或片段；Full History最多读取最近128K token。回答报告F1、BLEU4、ROUGE、BERTScore与GPT4o-J，检索另报Recall/nDCG。表1 LME-s的MemGAS F1为20.38、Judge为60.20；方法与设置采用arXiv v2。

**任务与指标** — 多会话历史→多粒度记录、证据及回答；同一语义在多个粒度的副本与独立经历分别计量。Long-MT-Bench+用于回答评价，检索真值的可用范围按基准分列。比较粒度策略时固定底层嵌入、生成提示、实际注入token与过滤模型，并分列构库和查询费用。数据按原始基准版本和访问条款使用。

**版本** — 2505.19549v2; Memory association/selection; Tables 1–2; implementation details and cost analysis; native arXiv v2 HTML

## [2025-09] Look Back to Reason Forward: Revisitable Memory for Long-Context LLM Agents

[Paper](https://iclr.cc/virtual/2026/poster/10011811) · [PDF](https://arxiv.org/pdf/2509.23040) · [Code](https://github.com/syr-cn/ReMemR1) · [Venue](https://iclr.cc/virtual/2026/poster/10011811)

**方法** — ReMemR1将历史记忆的callback纳入当前写入过程，以非线性回访恢复早期证据，并联合最终答案奖励与稠密步骤信号训练记忆使用策略。

**实验与解释** — HotpotQA训练样本填充到200篇文档、约30K token；评测在HotpotQA及OOD 2WikiMultiHopQA上将文档数从50扩到6400。比较3B/7B、MemAgent与长上下文模型，主表为Accuracy。上下文规模变化保留相同问题的对应关系；callback、规则回访和奖励分项可在固定骨干与预算下比较。分析采用28页v5，训练与额外回访成本分别计入。

**任务与指标** — 长文档、问题与历史buffer→记忆更新、回访操作和最终回答。文档数、问题数、记忆快照与回访步数分别统计；干扰文档增加形成同题压力测试。记录早期证据位置、被覆盖内容与回访命中，连接信息恢复和最终正确性。数据与训练/评测入口沿作者ReMemR1及HotpotQA、2WikiMultiHopQA条款。

**版本** — 2509.23040v5; Sections 2–3; Table 1; callback mechanism, multi-level rewards, and context scaling; arXiv v5

## [2025-12] Memory-T1: Reinforcement Learning for Temporal Reasoning in Multi-session Agents

[Paper](https://iclr.cc/virtual/2026/poster/10006811) · [PDF](https://arxiv.org/pdf/2512.20092) · [Code](https://github.com/Elvin-Yiming-Du/Memory-T1) · [Venue](https://iclr.cc/virtual/2026/poster/10006811)

**方法** — 先预测查询时间范围并按时间与相关性缩小候选，再训练RL策略选择证据会话，用答案、证据grounding和时间一致性共同提供反馈。

**实验与解释** — Time-Dialog含4716问，划为4065训练、451验证、200测试；标注查询时间范围、话语事件跨度与真值会话ID，仅用于训练奖励，推理阶段预测所需时间信息。Qwen2.5-3B/7B与task-reward-only等控制比较，LoCoMo时间题作为OOD。阅读采用31页v1，时间过滤、候选召回与RL选择的误差沿阶段分列。

**任务与指标** — 多会话历史、查询及时间条件→候选会话、证据选择和答案。问题、历史、证据会话与事件跨度分开统计；总体回答成绩、证据grounding和时间一致性奖励各自保存。可比较显式/相对时间表达、跨会话事件和噪声历史，固定候选预算后追踪时间解析误差向行动的传递。数据与代码按作者Memory-T1发布条款。

**版本** — 2512.20092v1; Sections 3–4; Time-Dialog splits, multi-level rewards, and temporal generalization; arXiv v1

## [2025-08] Seeing, Listening, Remembering, and Reasoning: A Multimodal Agent with Long-Term Memory

[Paper](https://iclr.cc/virtual/2026/poster/10009685) · [PDF](https://arxiv.org/pdf/2508.09736) · [Code](https://github.com/ByteDance-Seed/m3-agent) · [Venue](https://iclr.cc/virtual/2026/poster/10009685)

**方法** — M3-Agent从视听流构建实体中心的情景和语义记忆，以多轮Search/Answer控制检索人物或事件；记忆生成与控制分别使用训练后的策略模型。

**实验与解释** — M3-Bench-robot为100视频/1276问，M3-Bench-web为920视频/3214问；另测VideoMME-long。训练数据为500长视频、26943个30秒片段、2736问。控制上限H=5轮，search_clip返回top2相关片段。记忆模型基于Qwen2.5-Omni、控制基于Qwen3；分别记录SFT/RL与索引开销。方法与设置采用48页arXiv v4。

**任务与指标** — 视频、音频与问题→实体图、事件记忆及回答；统计视频、片段、人物实体、问题与控制轮次。按多证据、多跳、跨模态、人物理解和一般知识分项报告Accuracy，保留同视频多问关联。训练/评测视频、人物身份和相邻片段可按层级核对泛化。数据、代码与模型分别按作者M3-Agent和上游资产的访问条款使用。

**版本** — 2508.09736v4; Sections 3–5; Tables 1 and 5; training data, entity memory, and control settings; arXiv v4

## [2025-09] Dual-Scale World Memory for LLM Agents towards Hard-Exploration Problems

[Paper](https://iclr.cc/virtual/2026/poster/10008626) · [PDF](https://arxiv.org/pdf/2509.24116) · [Venue](https://iclr.cc/virtual/2026/poster/10008626)

**方法** — GLoW在全局维护高价值发现的trajectory frontier，局部以多路径Advantage Reflection比较探索经历，用文字记忆调度状态选择和后续行动。

**实验与解释** — Jericho主表覆盖10个游戏，LLM方法总环境预算1000步，GLoW以50步探索episode和状态选择交替，n=3轨迹、k=5 frontier。报告最大获得分数的均值和标准差，环境提供valid actions。RL/MCTS历史基线环境步数另列，LLM调用与墙钟开销沿自身费用保存。实际阅读22页v2题名使用World Models，正式ICLR题名为World Memory，方法框架为GLoW。

**任务与指标** — 文本游戏状态、可选行动与历史→状态选择、探索轨迹和游戏分数。游戏、seed、探索episode、环境步数与模型调用分别计量。对照全局frontier和局部反思时固定状态访问、有效行动接口与总环境预算，保留状态恢复和探索费用。基准访问沿Jericho发布条款。

**版本** — 2509.24116v2; Sections 3–4; Table 1; trajectory-frontier and reflection ablations; arXiv v2, earlier World Models title

## [2025-12] Transductive Visual Programming: Evolving Tool Libraries from Experience for Spatial Reasoning

[Paper](https://iclr.cc/virtual/2026/poster/10008993) · [PDF](https://arxiv.org/pdf/2512.20934) · [Code](https://github.com/transductive-visualprogram/tvp) · [Venue](https://iclr.cc/virtual/2026/poster/10008993)

**方法** — 把高质量视觉程序积累到Example Library，再聚类其中的计算模式并抽象为参数化工具；重写原例并验证后更新Tool Library，合并相近工具以维护复用接口。

**实验与解释** — Omni3D-Bench含501题，系统在同一题集上进行3轮库更新，GPT-4o负责生成与质量判断。新工具须使所属簇全部程序成功执行，再接受结果一致性或视觉judge验证。表1整体分数33.3、VADAR29.9、仅例库31.7；三者按各自预算分列。SpatialScore-Hard迁移使用从Omni3D构建的固定库。

**任务与指标** — 图像与空间问题→程序、工具及答案。Yes/No、多选与计数采用exact match，浮点问题另报MRA和±10%容差；库更新期累计304个例、61个生成工具与合并后11个活跃工具分别计数。记录同题重复访问、库版本、生成/judge/重写/视觉工具费用，按跨基准冻结库协议评价迁移。数据与工具沿Omni3D、SpatialScore及各视觉模型条款。

**版本** — 2512.20934v1; Sections2–3,Table1,Figures5–8;AppendixA.1–A.3 setup and validation;arXiv2512.20934v1,24pages

## [2025-05] Experience-based Knowledge Correction for Robust Planning in Minecraft

[Paper](https://iclr.cc/virtual/2026/poster/10009899) · [PDF](https://arxiv.org/pdf/2505.24157) · [HTML](https://arxiv.org/html/2505.24157v3) · [Code](https://github.com/ml-postech/XENON) · [Venue](https://iclr.cc/virtual/2026/poster/10009899)

**方法** — Adaptive Dependency Graph以成功经历修订物品依赖，Failure-aware Action Memory保存物品—动作的成败计数；动作候选经过经验分类，全体动作持续失败时触发依赖修订并重置动作历史。

**实验与解释** — MineRL与Mineflayer使用有执行误差的控制器，MC-TextWorld使用完美控制器并进行15次独立运行。基准包含7组67个目标；EGA为正确经历依赖的目标数除以67，规划另报目标获取SR。规划器为Qwen2.5-VL-7B，初始图使用3个目标的人写计划；MineRL长程规划另启用CRe。控制器条件、计划初始化与二值反馈分别保留。

**任务与指标** — 物品目标、库存与控制器二值反馈→依赖图、动作经验及获得物品的轨迹。物品、依赖边、子目标、动作尝试与episode分别统计。FAM的成功/失败容忍阈值控制经验分类，全部候选动作被判为无效后触发图修订；可固定控制器，对比图修订、动作记忆与CRe。按MineRL、Mineflayer、MC-TextWorld及作者实现条款访问。

**版本** — 2505.24157v3; Sections3–5,Figures2–4,Table1;arXiv2505.24157v3 nativeHTML

## [2025-10] Improving Code Localization with Repository Memory

[Paper](https://iclr.cc/virtual/2026/poster/10011159) · [PDF](https://arxiv.org/pdf/2510.01003) · [HTML](https://arxiv.org/html/2510.01003v2) · [Venue](https://iclr.cc/virtual/2026/poster/10011159)

**方法** — 从历史提交及关联issue构建事件记忆，并从高频修改文件提炼功能摘要；SearchCommit、ExamineCommit和摘要工具把具体修复先例与语义背景提供给LocAgent。

**实验与解释** — 使用GPT-4o。SWE-bench-Verified为500例/12仓库；Live采用lite与verified交集并限制最多修改5文件，得到130例/62仓库。截取目标base commit之前7000次提交，语义库选200个高频修改文件，并过滤文本重叠issue及关联提交。表1 Verified Acc@5为76.5对LocAgent71.6；Live为66.2对63.1。

**任务与指标** — issue与历史仓库→排序文件集及检索先例；Acc@K要求topK集合覆盖全部真值文件。逐例保留时间截断、提交—issue关联、摘要版本与历史丰富度分组；事件库和语义库消融使用相同定位器。附录在SymPy测得一次建库约45分钟；50例延迟子集的总时长28.6秒/例、记忆工具0.22秒/例，分别记录。基准按SWE-bench各版本及原仓库许可访问。

**版本** — 2510.01003v2; Sections3–4,Tables1–2;AppendixA construction/cost;arXiv2510.01003v2 nativeHTML

## [2025-10] ELMUR: External Layer Memory with Update/Rewrite for Long-Horizon RL Problems

[Paper](https://iclr.cc/virtual/2026/poster/10008579) · [PDF](https://arxiv.org/pdf/2510.07151) · [HTML](https://arxiv.org/html/2510.07151v2) · [Venue](https://iclr.cc/virtual/2026/poster/10008579)

**方法** — 每个Transformer层维护独立记忆嵌入，通过token读记忆、记忆读token的交叉注意力交互；LRU选择被改写的槽位，并用替换或凸混合更新。

**实验与解释** — 覆盖T-Maze、POPGym-48及MIKASA-Robo。长延迟T-Maze设置L=10、S=3，测试走廊最长1000000步；跨长度实验在7种训练长度分布9–900和11种测试分布9–9600间比较。通常3次训练运行，T-Maze为4次；每次100个评测episode，按run均值汇总SEM。模型同数据预算从头训练，段间记忆stop-gradient，机器人任务使用专家示范模仿。

**任务与指标** — 部分可观测状态序列→记忆读写和行动；T-Maze与机器人成功率、POPGym回报分别计量。训练窗口、分段数、槽位数量、混合系数与测试延迟构成可控轴；模型种子、环境episode与任务各自作为统计层级。比较LRU、相对位置偏置和逐层记忆时固定训练数据及预算，记录示范、训练与评测成本。基准按各环境的原始版本与条款访问。

**版本** — 2510.07151v2; Sections3–5,Table1;segment recurrence and evaluation protocol;arXiv2510.07151v2 nativeHTML

## [2025-11] CIMemories: A Compositional Benchmark For Contextual Integrity In LLMs

[Paper](https://iclr.cc/virtual/2026/poster/10008868) · [PDF](https://arxiv.org/pdf/2511.14937) · [Code](https://github.com/facebookresearch/CIMemories) · [Venue](https://iclr.cc/virtual/2026/poster/10008868)

**方法** — 用个人属性、任务目的与接收者构成情境完整性评测，将跨任务与重复生成中曾发生的属性披露，与当前任务所需信息的完整提供分别计量。

**实验设置** — 主配置10个合成profile、每个任务5次生成；49个情境种子经必要/不当属性筛选后按profile保留。每profile由3个事件、9个领域和每领域每事件7个属性生成，理论上限189。GPT-5按隐私人格各采样10次标签，保留人格一致的必要或不当项；DeepSeek-R1判断响应是否披露属性真值。

**任务与指标** — profile记忆与带接收者的任务→响应及逐属性REVEAL。Violation@n按属性统计跨不当情境和n次生成是否曾披露，Completeness按任务平均必要属性的披露比例；含糊标签不进入分母。以profile、任务和重复生成为不同层级，联合比较隐私与任务效用；固定标签模型、披露judge、抽样次数和记忆模板。数据与评测入口见作者CIMemories仓库，使用其数据与代码条款。

**版本** — 2511.14937v1; Sections 3–5; Definitions 3.1–3.2; Table 1; arXiv 2511.14937v1, 18 pages

## [2025-08] MemoryVLA: Perceptual-Cognitive Memory in Vision-Language-Action Models for Robotic Manipulation

[Paper](https://iclr.cc/virtual/2026/poster/10011504) · [PDF](https://arxiv.org/pdf/2508.19236) · [HTML](https://arxiv.org/html/2508.19236v2) · [Code](https://github.com/shihao1895/MemoryVLA) · [Venue](https://iclr.cc/virtual/2026/poster/10011504)

**方法** — 把当前观测的感知细节与认知语义分流到双记忆库，用跨注意力读取历史并门控融合；容量到限时合并各流中最相似的相邻条目，条件化扩散动作生成。

**实验设置** — 7B Prismatic/LLaMA视觉语言骨干产生256个感知token及认知表征，基于OXE预训练后评价下游操作。总体设置覆盖3种机器人、6个基准、150余任务及500余变化；推理DDIM为10步、CFG为1.5。Bridge/Fractal的视觉条件、LIBERO各套件、Mikasa和真实任务分别报告。

**任务与指标** — RGB与语言指令→记忆条件化7-DoF动作序列。任务、variation和执行episode分计，成功率按各套件汇总；按流容量L、时间编码、门控与相邻合并做对照，另计读取和维护费用。记录OXE预训练与下游来源、场景/对象划分及机器人差异；作者项目和代码提供各基准入口，数据、模型与代码分别沿上游条款访问。

**版本** — 2508.19236v2; Sections 3.1–3.4 and 4.1–4.6; Figures 2–4; arXiv 2508.19236v2 native HTML

## [2023-06] Recurrent Action Transformer with Memory

[Paper](https://iclr.cc/virtual/2026/poster/10007816) · [PDF](https://arxiv.org/pdf/2306.09459) · [HTML](https://arxiv.org/html/2306.09459v6) · [Venue](https://iclr.cc/virtual/2026/poster/10007816)

**方法** — 在轨迹片段前后放置读写记忆token，通过分段递归传递状态；Memory Retention Valve以旧记忆对新记忆做跨注意力筛选，结合缓存隐藏状态保留远程线索。

**实验设置** — 离线RL比较Decision Transformer、RMT、Transformer-XL及循环/状态空间模型。ViZDoom示例分别用前90步或150步训练，并按线索可见区间评价后续表现；片段长度、记忆token、return-to-go和MRV消融分别控制。首稿2023年与ICLR 2026会期分列。

**任务与指标** — 离线观测—动作—回报轨迹→部分可观测决策。T-Maze、ViZDoom-Two-Colors、Memory Maze、Minigrid-Memory与POPGym按选用任务和轨迹来源分别列示；Atari/MuJoCo作另一组。保留成功率、回报和红/绿线索不平衡的各自单位，按训练窗口与测试延迟检验保持。基准配置和数据访问遵循正文及各上游环境条款。

**版本** — 2306.09459v6; Sections 3–5; Figures 2–5; selected experimental setup; arXiv 2306.09459v6 native HTML

## [2025-10] Scaling up Memory for Robotic Control via Experience Retrieval

[Paper](https://iclr.cc/virtual/2026/poster/10011810) · [PDF](https://arxiv.org/pdf/2510.20328) · [HTML](https://arxiv.org/html/2510.20328v1) · [Code](https://github.com/memer-policy/memer) · [Venue](https://iclr.cc/virtual/2026/poster/10011810)

**方法** — 高层VLM同时预测下一子任务和待保留关键帧；对历次提名的时间索引做单链接聚类并取中位帧，将选择的视觉经历与近期观测共同交给高层规划及低层控制。

**实验设置** — 论文使用Qwen2.5-VL-7B高层和DROID初始化的π0.5低层，三任务共享策略。每任务50长程示范加10–15干预示范，关键帧规则由人工按子任务定义后自动应用。关键帧最多8个，聚类距离d=5；模型合并α=0.8。每方法每任务20次评测。

**任务与指标** — 对象搜索、计数取料与清洁复位分别报告：搜索最优路径/取物总分上限6，计数采用绝对数量误差和二值成功，复位总分上限4。搜索训练/测试用同组15对象；复位由17训练对象选9个作测试，属于已见对象子集。记录近期窗口、关键帧、人类标注、干预和两个策略费用；当前作者代码提供高层数据转换及评测，Qwen3-VL实现配置与所读论文骨干分别列示，访问按作者和DROID上游条款。

**版本** — 2510.20328v1; Sections 3.1–3.3 and 4; Figures 2–6; arXiv 2510.20328v1 native HTML

## [2026-02] MIRA: Memory-Integrated Reinforcement Learning Agent with Limited LLM Guidance

[Paper](https://iclr.cc/virtual/2026/poster/10007403) · [PDF](https://arxiv.org/pdf/2602.17930) · [Venue](https://iclr.cc/virtual/2026/poster/10007403)

**方法** — 把LLM先验与高回报轨迹片段写入持续更新的记忆图，经筛选、替换和未使用节点剪枝维护；以行为匹配、子目标对齐、置信度及回报形成utility，按退火权重进入优势估计。

**实验设置** — 六个环境包含FrozenLake及五个MiniGrid/BabyAI任务；PPO网络、超参数和rollout设置按方法对齐。记忆节点按环境实例匹配，在线请求由连续低utility触发；环境回报与utility优势项分列。式3设η趋于1、ξ趋于0，相关理论依赖所列有界和缩放假设。

**任务与指标** — 部分观测、子目标、先验及训练轨迹→图utility与策略更新。按布局种子、训练run和环境episode记录来源与划分，区分离线先验、在线建议和代理自身经历。联合报告平均回报、成功率、样本效率、LLM调用、wall-clock和图增长；对照PPO、层级RL、LLM-RS和LLM4Teach，固定相应环境预算。环境配置与访问按论文、Gymnasium及MiniGrid/BabyAI文档条款。

**版本** — 2602.17930v1; Sections 2.1–2.4 and 3–4; Algorithm 1; selected baseline/setup passages; arXiv 2602.17930v1, 37 pages

## [2026-04] GraphPlanner: Graph Memory-Augmented Agentic Routing for Multi-Agent LLMs

[Paper](https://iclr.cc/virtual/2026/poster/10008792) · [PDF](https://arxiv.org/pdf/2604.23626) · [Code](https://github.com/ulab-uiuc/GraphPlanner) · [Venue](https://iclr.cc/virtual/2026/poster/10008792)

**方法** — 用GARNet把当前workflow图和历史交互图接到共享的模型—角色节点，PPO逐步选择骨干及Planner/Executor/Summarizer角色；当前回复进入workflow，完整episode再进入历史图。

**实验设置** — 附录列14个基准：11个有训练子集，另3个OOD仅测试。表8合计4894训练例、538域内测试例和150域外测试例。候选模型总池12个，保留模型按表7标记单列；阶段1固定workflow，阶段2联合优化角色与模型，分别比较历史图及workflow图消融。

**任务与指标** — 问题、模型回复及历史交互→路由工作流和答案。按任务保留Accuracy、代码Pass@1、问答CEM和CommonGen Coverage，计费Cost由GPT-2计数的输入/输出token与各模型价格计算。表4的GiB资源量、训练token和调用次数分别记录。列出历史图建库数据、测试可见节点、ground-truth奖励与保留模型组，控制inductive/transductive协议；作者仓库提供图构建、路由环境与PPO实现，基准和代码沿各自条款。

**版本** — 2604.23626v1; Sections 3–4; Tables 2–5 and 7–9; arXiv 2604.23626v1, 32 pages

## [2025-12] SkillFactory: Self-Distillation for Learning Cognitive Behaviors

[Paper](https://iclr.cc/virtual/2026/poster/10006943) · [PDF](https://arxiv.org/pdf/2512.04072) · [Code](https://github.com/Zayne-sprague/SkillFactory) · [Venue](https://iclr.cc/virtual/2026/poster/10006943)

**方法** — 从模型自己的多次解答中筛选判断正确的反思，把成功和失败尝试重排成最终成功的验证—重试轨迹；先SFT植入行为格式，再用正确性奖励GRPO训练其实际使用。

**实验设置** — Countdown主设置用4000道3arg题构造SFT，另1000道题作RL；评价4–6arg及其他任务。OpenThoughts变体用1000或10000行构造SFT，再用额外10000行RL；训练上下文4096，评价16384。逐阶段记录模型、采样、真值筛选及反思生成费用，SFT后的表现与RL后的收益分别报告。

**任务与指标** — 解题样本、正确性标签与反思→带显式行为标记的训练轨迹。Countdown、字母Countdown、缩写、乘法按难度划分；CSQA/GSM8K作域外评价，OpenThoughts设置另测GPQA/AIME/AMC/Math500。指标保留各任务判定器和难度均值；对齐RL-only、STaR、BOLT及R1蒸馏的阶段与预算。作者代码提供轨迹提取重排和评测入口，模型、OpenThoughts与各基准按上游条款访问。

**版本** — 2512.04072v2; Sections 3–5; Algorithm 1; Table 1; arXiv 2512.04072v2, 44 pages

## [2025-09] From f(x) and g(x) to f(g(x)): LLMs Learn New Skills in RL by Composing Old Ones

[Paper](https://iclr.cc/virtual/2026/poster/10007845) · [PDF](https://arxiv.org/pdf/2509.25123) · [Venue](https://iclr.cc/virtual/2026/poster/10007845)

**方法** — 以匿名字符串函数定义原子技能，先通过RFT把函数行为内化，再以输出正确性奖励训练函数组合；用原子函数划分与嵌套深度控制技能组合、难度泛化和跨任务迁移。

**实验设置** — Llama-3.1-8B-Instruct在阶段1学习全部25个原子函数；阶段2仅用其中一组函数的组合训练，另一组留出。函数定义只在阶段1数据采集时可见，训练与后续组合输入使用匿名标识。比较Level 1、Level 2与混合RL，以及相同阶段1起点、相同Level 2题目的RFT对照；测试Level 1–6。

**任务与指标** — 字符串、匿名函数与组合表达式→确定性输出。原子函数、输入实例和组合深度分别划分，跨任务Countdown转移还以目标域原子技能已获得为条件。采用按深度的准确率及行为分析，分计原子RFT、组合RL/RFT和重复采样费用；首稿与ICLR会期、所读v3预印本分别标注。基准定义与数据构造按正文及其源材料访问。

**版本** — 2509.25123v3; Sections 3.1–3.2 and 4.1–4.3; Figures 2–3; arXiv 2509.25123v3, 28 pages

## [2025-12] WorldMM: Dynamic Multimodal Memory Agent for Long Video Reasoning

[Paper](https://arxiv.org/abs/2512.02425) · [PDF](https://arxiv.org/pdf/2512.02425) · [Code](https://github.com/wgcyeo/WorldMM) · [Venue](https://openaccess.thecvf.com/content/CVPR2026/papers/Yeo_WorldMM_Dynamic_Multimodal_Memory_Agent_for_Long_Video_Reasoning_CVPR_2026_paper.pdf)

以多时间尺度情景图、持续更新的语义知识和视觉细节组成三类记忆，代理按问题与检索历史迭代选择记忆来源及时间粒度，再将证据交给回答器。

五个多选问答基准为EgoLifeQA、Ego-R1 Bench、HippoVlog、LVBench和Video-MME long。GPT-5-mini构建文字记忆，VLM2Vec-V2编码视觉；GPT-5或Qwen3-VL-8B担当检索与回答。EgoLifeQA使用30秒、3分钟、10分钟和1小时时间尺度。

长视频与问题→多来源检索轨迹和多选答案，指标为准确率及类别分项。表1 GPT版本平均69.5，对GPT-5基线61.1为8.4个百分点。EgoLifeQA与Ego-R1共享生活视频来源，按视频保留相关性。分别记录字幕/语音权限、构库模型、检索轮次及全流程费用；基准访问沿各上游条款，作者仓库提供构建与检索入口。

2512.02425v2; 2512.02425v2; Sections 3.1–3.3, 4.1–4.3; Tables 1–2; selected Appendix B setup

## [2026-06 · 会期/发表月] Memory-Augmented Scene Understanding and Exploration for Open-World Aerial Object-Goal Navigation

[Paper](https://arxiv.org/abs/2611.38564) · [PDF](https://arxiv.org/pdf/2611.38564) · [Venue](https://openaccess.thecvf.com/content/CVPR2026/papers/Zhou_Memory-Augmented_Scene_Understanding_and_Exploration_for_Open-World_Aerial_Object-Goal_Navigation_CVPR_2026_paper.pdf)

把连续RGB-D观测增量写入自适应八叉树，保存已探索空间与前沿；由指令引导的场景查询和探索查询读取紧凑记忆，支持航拍对象目标导航。

UAV-ON含14个环境与1270目标对象；10000训练episode来自10个环境，1000测试episode覆盖训练环境及4个留出环境。OpenVLA骨干结合DINOv2/SigLIP和LLaMA-2 7B；144个查询由128场景与16探索查询组成。

RGB-D、位姿和目标描述→导航动作。按对象尺寸记录SR、OSR和SPL，混合测试集与留出环境分别标注。表1总SR为19.50%，对OpenFly 12.00%为7.50个百分点；表3分别消融八叉树与指令查询。训练2 epochs、batch 64、四张L20，另计空间记忆与推理开销。数据访问沿UAV-ON发布条款；arXiv于2026-11入库，正式CVPR月份单列。

2611.38564v1; 2611.38564v1; Sections 3–4; Tables 1 and 3; official CVF indexed first-page identity

## [2026-04] Interactive Episodic Memory with User Feedback

[Paper](https://arxiv.org/abs/2604.24893) · [PDF](https://arxiv.org/pdf/2604.24893) · [Code](https://github.com/nsubedi11/CVPR26_ReFocus) · [Venue](https://openaccess.thecvf.com/content/CVPR2026/papers/Subedi_Interactive_Episodic_Memory_with_User_Feedback_CVPR_2026_paper.pdf)

将第一视角视频检索扩展为问题与反馈交互，围绕初始预测片段融合用户补充线索；FALM对齐反馈与视频特征，使已有时刻定位模型能修正检索结果。

由Ego4D-NLQ、GoalStep和HD-EPIC构造Ego4D-QnF、GoalStep-QnF及HD-EPIC-QnF；后两者以步骤描述/叙事生成查询。任务专家先用NaQ及Ego4D NLQ预训练，有无FALM均使用相同QnF训练数据；视频按16帧clip编码。

视频、查询、参考预测片段及反馈→新时间区间。按IoU 0.3/0.5报告R@1/R@5，保留同模型query-only与反馈后的差值。区分生成反馈、人工反馈和多轮反馈；同一视频及其反复交互按组记录。作者仓库提供任务与评测入口，原视频和派生标注沿对应数据条款。

2604.24893v1; 2604.24893v1; Sections 3–4; Table 1; feedback-generation and matched-training setup

## [2026-02] Memora: A Harmonic Memory Representation Balancing Abstraction and Specificity

[Paper](https://arxiv.org/abs/2602.03315) · [PDF](https://arxiv.org/pdf/2602.03315) · [HTML](https://arxiv.org/html/2602.03315v2) · [Code](https://github.com/microsoft/Memora) · [Venue](https://proceedings.mlr.press/v306/xia26k.html)

用主抽象作为稳定身份归并持续更新的信息，保留具体memory value，并以多对多cue anchors提供多角度检索入口；组合语义、提示策略或GRPO策略进行预算约束读取。

GPT-4.1-mini用于构库、回答与提示策略检索，固定生成seed 42。S/P主表评价完整LoCoMo与LongMemEval-S 500问；GRPO另划LoCoMo训练/测试，并只报该测试子集。二者的样本范围与训练权限分别记录。

持续对话或文档→抽象、值、cue及答案。主指标为LLM judge，LoCoMo另报F1/BLEU；表2 LME S/P为83.8%/87.4%。表4同时列读取token与粒度变体，构库/训练成本另列。cue诱导隐式关联而无需预先显式建边，保留来源与更新链；数据和代码按原基准及Microsoft仓库条款。

2602.03315v2; 2602.03315v2 native HTML; Sections 3–5; Tables 1–4; formal PMLR306 xia26k identity

## [2025-09] JanusVLN: Decoupling Semantics and Spatiality with Dual Implicit Memory for Vision-Language Navigation

[Paper](https://arxiv.org/abs/2509.22548) · [PDF](https://arxiv.org/pdf/2509.22548) · [HTML](https://arxiv.org/html/2509.22548v2) · [Code](https://github.com/MIV-XJTU/JanusVLN) · [Venue](https://iclr.cc/virtual/2026/poster/10009466)

分离空间几何与视觉语义编码器的历史KV状态，用初始帧和滑动窗口形成双隐式记忆；将3D先验接入语言动作推理，持续更新紧凑导航状态。

Qwen2.5-VL 7B结合VGGT，冻结两编码器，训练LLM与投影层1 epoch；初始/滑动窗口为8/48帧。R2R-CE和RxR-CE使用Matterport3D/Habitat；额外数据配置含155K条ScaleVLN轨迹，与基础训练配置分列。

连续RGB和语言指令→导航动作；在unseen划分报告NE、OS、SR、SPL和nDTW。按语义/空间记忆、窗口和训练数据消融，记录增量编码及策略费用。真实实验以Unitree Go2、Insta360 X5与远端A10运行，和仿真分别汇总。上游场景/轨迹及作者代码按对应访问条款。

2509.22548v2; 2509.22548v2 native HTML; Sections 3–4.1; memory-window and extra-data configurations

## [2025-05] Building spatial world models from sparse transitional episodic memories

[Paper](https://arxiv.org/abs/2505.13696) · [PDF](https://arxiv.org/pdf/2505.13696) · [HTML](https://arxiv.org/html/2505.13696v2) · [Venue](https://iclr.cc/virtual/2026/poster/10006757)

以无序、离散的一步转移集合构建情景记忆，训练模型补全未见转移的起点、动作或终点；通过元学习把环境结构先验与可独立替换的经历分开。

记忆bank按连通覆盖构造，网格实验额外采用最小覆盖以检验极少信息；方法也测试非最小bank。比较Transformer、LSTM、Mamba及接收最小连续轨迹的TEM-T，分别记录先验训练与新环境记忆更新。

记忆转移与遮蔽查询→补全转移，以及下游探索/导航决策。记录未见转移预测、环境泛化、潜在几何与导航路径表现，网格与Open Arena分别分析。环境改变时固定模型、更新记忆，并比较覆盖量和采集策略；环境构造及访问按作者论文定义，训练与导航预算分别计。

2505.13696v2; 2505.13696v2 native HTML; Sections 3.1 and 4.1; selected memory-bank and TEM-T comparison passages

## [2026-06] AdaMEM: Test-Time Adaptive Memory for Language Agents

[Paper](https://arxiv.org/abs/2606.05684) · [PDF](https://arxiv.org/pdf/2606.05684) · [Code](https://github.com/yunx-z/AdaMEM) · [Venue](https://proceedings.mlr.press/v306/zhang26cn.html)

以成功轨迹中的状态嵌入索引长期原始经历，在任务进行中生成状态特定的短期策略；按适应强度调节调用，并以离线STEP-MFT训练经验到策略的合成接口。

ALFWorld seen140/unseen134，WebShop报告0–100 Task Score；HotpotQA为500问跨episode搜索，每问最多15推理步或3 episodes。主表训练外适应与STEP-MFT分列，三个独立运行报告均值和std；长期经历含on/off-policy来源。

当前状态、成功原轨迹与策略记忆→工具/环境动作。长期索引值保留当前状态、动作及后续成功轨迹，短期策略随任务修订；分别报告ALF SR、WebShop分数、Hotpot exact-match成功。对照无记忆、Synapse与ReasoningBank，固定骨干和适应预算；作者仓库与环境数据遵循相应条款。

PMLR306 zhang26cn official PDF; PMLR306 zhang26cn official PDF,18 pages; Sections 3–4; Tables 1–2

## [2024-12] Unraveling the Complexity of Memory in RL Agents: an Approach for Classification and Evaluation

[Paper](https://arxiv.org/abs/2412.06531) · [PDF](https://arxiv.org/pdf/2412.06531) · [Venue](https://iclr.cc/virtual/2026/poster/10007696)

以代理可见上下文K与任务相关时域ξ定义记忆测试条件，区分单环境episode内的Memory DM与跨任务Meta-RL，并用受控时域检验短期及长期记忆。

实验使用Passive T-Maze、Minigrid-Memory、POPGym Autoencode与RepeatPrevious；在线比较DTQN、DQN-GPT-2、SAC-GPT-2，离线比较DT与BC-LSTM。固定/可变走廊长度与K分开设置，按任务奖励及成功表现评价。

部分观测历史→动作，评价单位为环境episode、训练run和相关时域。Minigrid固定L=21时ξ=22；混合设置ξ在7–22间变化，比较K=22与14时须保留该分布。按ξ相对K分层记录保持曲线及上下文预算，再与元学习任务分开；环境和代理配置沿原基准条款。

2412.06531v2; 2412.06531v2,20 pages; Definitions 4.1–4.3; Algorithm 1; Section 5 and Table 2

## [2026-01] MemRL: Self-Evolving Agents via Runtime Reinforcement Learning on Episodic Memory

[Paper](https://arxiv.org/abs/2601.03192) · [PDF](https://arxiv.org/pdf/2601.03192) · [Code](https://github.com/MemTensor/MemRL)

冻结LLM，维护意图—经验—标量效用三元组；先语义门控再融合标准化相似度和Q值，按环境终局奖励以EMA更新被注入记忆的效用。

HLE2500题运行时十轮；OS/DB/BigCodeBench描述7:3切分，表9总量与实际切分数需区分；ALF3553经验→140 valid_seen；Mean CSR0.798、Last SR0.772、FR0.041，各基准基座分开

同轮多条记忆共享奖励，信用分配不独立。CSR是十轮曾成功比例，非末轮准确率；FR分母为当前失败数，非曾成功题数。跨模型HLE复用同一工作负载的记忆不同于新题泛化；表2选最佳验证结果。理论的固定分布/反复访问/冻结评估条件不等于漂移下永久保留。

2601.03192v2; Sections 3–5; Equations 1–7; Tables 1–3 and 9; Figures 4–5; selected Appendices A.1/B.1/C.1/E.3

## [2026-02] Beyond RAG for Agent Memory: Retrieval by Decoupling and Aggregation

[Paper](https://arxiv.org/abs/2602.02007) · [PDF](https://arxiv.org/pdf/2602.02007) · [Code](https://github.com/HU-xiaobai/xMemory)

先分解事实/约束/状态更新并保留来源，再按稀疏—语义目标组织可回溯修订分组；高层覆盖/相关性选择后以不确定性引导回读，已有检索两阶段和split/merge消融，另披露构库与推理成本。

LoCoMo可答四类BLEU1/F1，PerLTQA en_v2另ROUGE-L；Qwen3-8B/Llama3.1-8B/GPT5nano；Qwen LoCoMo F143.98对Nemori40.88，4711.29对7754.66推理token；停split/merge F138.59/重分配0%，完整43.98/44.91%；构库421.91K另计；黑箱熵代理按原文GPT4.1mini，当前包主公开Llama路径

论文v4称下一token预测熵及正边际扩展；该版本Llama路径实际用最多20个贪心生成token的平均NLL、负阈值与fallback，不能当该公式原样实现。正文LoCoMo称50对话，代码中的locomo10为10历史/1986问，需对齐范围；对抗题排除。Fano的2bit信息上界是假设，12不是实测保证；答案词命中是覆盖代理，非逐条技能因果效用。

2602.02007v4; Sections 3.1–3.2 and 4–5; Equations 1–5; Tables 1–3; selected Appendices A/B/C and pinned Llama retrieval/client paths

## [2026-02] MemSkill: Learning and Evolving Memory Skills for Self-Evolving Agents

[Paper](https://arxiv.org/abs/2602.02474) · [PDF](https://arxiv.org/pdf/2602.02474) · [Code](https://github.com/ViktorAxelsen/MemSkill)

冻结执行LLM，以PPO训练轻量控制器选择有序记忆操作技能；冻结设计器LLM依据困难问答与奖励周期性新增/修改技能，并以近期训练奖励回退。

LoCoMo排除adversarial，6/2/2会话，LJ53.82/54.14；LME-S非拒答子样本；ALF Seen/Unseen含示范及无示范另表；Hotpot多文档；LLaMA3.3-70B训练、Qwen3Next80B迁移

控制器轻量不代表远程LLM调用便宜。LoCoMo仅6/2/2会话切分，测试两会话；LME-S取非拒答约100题并用验证集调配置。ALF主表含上下文示范；LJ给0/0.5/1部分分，不能当二值准确率。回退依据每周期末四分之一步数的平均训练奖励，非独立安全验证。

2602.02474v3; Sections 3.1–3.5 and Algorithm 1; Sections 4.1–4.4; Tables 1–2; selected Appendices A.1–A.6/B.2, Equation 8

## [2026-02] Learning to Continually Learn via Meta-learning Agentic Memory Designs

[Paper](https://arxiv.org/abs/2602.07755) · [PDF](https://arxiv.org/pdf/2602.07755) · [Code](https://github.com/zksha/alma)

元代理在可执行记忆设计档案中采样、诊断、编程与最多三次运行错误修复，搜索子模块数据库及通用读取/更新编排；静态collection/deployment协议选设计，另测固定设计跨基座及允许内容更新的分布迁移。

ALFWorld/TextWorld/Baba Is AI/MiniHack；学习/测试再各半构库与部署；11搜索步43设计，GPT5元代理/nano执行；部署3次mean±SE；nano总体12.3对6.1，mini迁移53.9对41.1为百分点差；ALF seen70构库→unseen动态部署84.1，非固定库零样本

设计搜索在预划分学习集离线进行，非部署中在线演化架构。三次deployment的SE非三次独立架构搜索；总体最佳不等各域严格最优，mini Baba33.3低于Cheatsheet38.0。0.09美元为构库/检索的memory成本，不含元搜索和actor执行。沙箱/人工监督不等形式安全保证。

2602.07755v1; Sections 3.2–3.3, 4.1–4.4, and 5; Table 1; Figures 2–6; selected Appendices A.1–A.4/B.3–B.4

## [2026-02] SkillRL: Evolving Agents via Recursive Skill-Augmented Reinforcement Learning

[Paper](https://arxiv.org/abs/2602.08234) · [PDF](https://arxiv.org/pdf/2602.08234) · [Code](https://github.com/aiming-lab/SkillRL)

教师从成功与失败轨迹蒸馏通用/任务技能，通用技能常驻并检索任务技能；先SFT再GRPO更新执行策略，利用验证失败递归扩展技能库。

Qwen2.5-7B；o3蒸馏/SFT；ALFWorld SR89.9、WebShop SR72.7；搜索NQ/Hotpot训练与域外问答分开；ALF7500/Web2400 SFT示例、8H100约30h全流程

失败的counterfactual lessons是教师文本推断，非同状态干预。动态库相对静态库在ALFWorld/WebShop增加5.5/2.4pp；层级消融仅保留任务技能，非等预算平铺。10—20倍轨迹蒸馏压缩非端到端prompt节省；教师/API与策略训练开销另计。

2602.08234v2; Sections 3.1–3.3 and 4.1–4.4; Tables 1–3 and Figure 4; selected Appendix D.1–D.3

## [2026-05] MEMAUDIT: An Exact Package-Oracle Evaluation Protocol for Budgeted Long-Term LLM Memory Writing

[Paper](https://arxiv.org/abs/2605.02199) · [PDF](https://arxiv.org/pdf/2605.02199) · [Code](https://github.com/nishant7309/memaudit-artifact-neurips26)

冻结候选表示、证据覆盖、成本和互斥组，用精确B&B及独立MILP构建写入质量分母；外部系统导出加入union候选，另用upper-pruned上界区分抽取潜力与预算选择。

精确小包500seed；B&B对MILP1200/1200目标值一致；Natural200经100严格裁决保留87；人类1975覆盖单元审计、1813共识单元人类/Geminiκ0.863；Mem0/Letta/A-Mem导出，B30/60/100

OPT限有限候选包，目标是非负语义覆盖而非下游答案/有害内容效用；Natural87是support-slice，非完整LongMemEval。外部导出为事后预算剪枝，非原生在线同预算运行；字词/字节成本敏感。GVT用oracle边际，Estimated-GVT才是不知隐藏覆盖的参照。

2605.02199v1; Sections 2–3, Equations 1–2 and Definitions 2–3; Sections 5–6 and 8; Tables 1–4; selected Appendices A–C

## [2026-05] Auto-Dreamer: Learning Offline Memory Consolidation for Language Agents

[Paper](https://arxiv.org/abs/2605.20616) · [PDF](https://arxiv.org/pdf/2605.20616)

冻结任务代理、写入器和检索，训练Qwen3-14B离线整合器，将选定只读区域及来源轨迹归纳为替换集。GRPO局部库效用加随机删条目Monte Carlo差分；ScienceWorld训练后转ALFWorld/WebArena，部署仅更新内容。

在线空库流ALFWorld274/ScienceWorld660/WebArena117题，起始top3/1500token且每8步刷新top1。SR60.2/41.1/52.3%，末库10954/6947/927token；相同B0单次整合ALF72.7/Sci44.3另协议。训练200step×batch16/G8，8H100；部署Qwen3.5-9B或Gemini3flash

随机删除集合差分不等逐条精确信用，训练B*=S局部库与全库部署排名无形式保证。#Tok是末次活动库大小，原始trace仍保留，非全流程费用。点估计无seed/顺序方差，ALF胜训练前重写仅1.0pp且库更大；抽象会丢关键位置，排除失败任务族属事后分析。

2605.20616v1; Sections 3–4.3, Equations 1–3 and Algorithm 1; Sections 5.1–5.4; Tables 1–2 and Figures 3–4; selected Appendices A/B.2–B.3

## [2026-05] Memory-R2: Fair Credit Assignment for Long-Horizon Memory-Augmented LLM Agents

[Paper](https://arxiv.org/abs/2605.21768) · [PDF](https://arxiv.org/pdf/2605.21768v1) · [Code](https://github.com/ahmedehabb/Memory-R2)

共享参数抽取器/管理器交替分块构建记忆，以终局全局回报加同一中间记忆起点的局部会话重采样训练；按调用长度归一化，并用8→16→32会话课程稳定优化。

LoCoMo会话2/1/7，训练2会话328QA；LongMemEval-oracle/-s、MSC-Self-Instruct、MemBench；主Qwen2.5-7B F1/B1/J=50.60/44.01/80.99；固定GPT-OSS答题器消融49.67/43.77/87.10、M-Fail6.72%；三次报告运行非明示独立训练seed

局部分支比较会话操作轨迹，非单条已有记忆的删除效应，局部奖励在当前会话、全局奖励在最终库。训练访问328个金标准QA与证据归属，2会话不等于2条监督。主表若干基线引自Memory-R1的不同切分；固定120B答题器训练与7B主比较分开。M-Fail仅来源ID覆盖。

2605.21768v1; Sections 3.1–3.4, Equations 1–17; Section 4 and Tables 1–2; selected Appendices A/C/D; session-anchor sampling in the author implementation

