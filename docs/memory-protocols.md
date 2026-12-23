# 记忆与技能评测协议

统计对象按问题、共享历史、episode、调用和SQL断言分别保存。下列任务接口与论文设置相对应，比较建议用明确的控制条件表述。

## [2025-07] Evaluating Memory in LLM Agents via Incremental Multi-Turn Interactions

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/fd1eff9dd295df50a41f2521942fa31d-Abstract.html)

MemoryAgentBench：多轮文本块→问答/分类/推荐/摘要；问题与历史分别计数。EventQA、FactConsolidation及改造后的长上下文任务；三类参照为全上下文、RAG和agentic memory。原始数据集许可分别沿上游条款。

v4表1汇总2071个问题，历史长度约103K–1.44M token；同一历史可对应多个问题。LongMemEval(S*)采用5段长历史和300问；分类、推荐、摘要与事实更新分别使用Accuracy、Recall@5、F1等指标。FactConsolidation显式规定较新序号优先，衡量冲突更新后的回答。

## [2025-08] Memp: Exploring Agent Procedural Memory

[Paper](https://aclanthology.org/2026.findings-acl.866/)

TravelPlanner：任务要求与工具→旅行计划，常识/硬约束和步骤；ALFWorld：文本观测→交互行动，episode成功与步骤。按原训练/开发/测试划分构库，跨模型比较固定同一记忆库和测试任务。

TravelPlanner分别报告常识约束、硬约束与步数；ALFWorld区分Dev、Test成功率和步数。GPT-4o在表1的ALFWorld Test由42.14升至77.86，而TravelPlanner硬约束从12.88变为9.76。不同目标的变化可用于选择记忆粒度，在线更新与静态库也应分别比较。

## [2025-12] Remember Me, Refine Me: A Dynamic Procedural Memory Framework for Experience-Driven Agent Evolution

[Paper](https://aclanthology.org/2026.findings-acl.829/)

BFCL-V3与AppWorld：工具任务→多步调用轨迹。构库采样、LLM验证、检索重排/改写与失败反思分别计费；主配置任务初始检索top5、最多30步、失败反思上限3次。

BFCL-V3采用50题构库、150题评测；AppWorld为90训练题和168个test-normal任务。Avg@4为四次尝试平均成功，Pass@4为至少一次成功；三独立运行报告均值和标准差。表1中8B动态ReMe的平均Avg@4为34.94、Pass@4为55.03；14B无记忆分别为35.62、54.65。

## [2025-05] How Memory Management Impacts LLM Agents: An Empirical Study of Experience-Following Behavior

[Paper](https://aclanthology.org/2026.acl-long.27/)

四类应用任务→预测/数据库问答/驾驶规划/分类结果；统计单位为执行任务与记忆条目。比较评判器、调用次数门槛与删除阈值时固定任务顺序、初始记忆和检索预算。

实验覆盖RegAgent、EHRAgents、AgentDriver和CIC-IoT Agent，分别报告SR或Accuracy及记忆条目数。初始记忆相同，比较固定库、全加入、三种自动评判和严格筛选；严格筛选用真值模拟oracle。后续任务效用同时受调用情境与评判质量影响，适合与共享轨迹配对干预联合研究。

## [2026-08] MemGuard: Persisting Verifier Signals for LLM-Agent Memory Governance

[Paper](https://aclanthology.org/2026.emnlp-main.423/)

Terminal-Bench 2.0、SWE-bench Verified、WebArena、Mind2Web：终端/补丁/网页任务→执行结果。SR、Resolve Rate、步级成功和平均步数沿各任务口径保存；连续任务流维护同一记忆库。

分析采用arXiv v1；正式出处为EMNLP 2026。四骨干×四基准、五种子比较记忆系统与verifier-only控制，并单列验证/治理token及延迟。主方法限制在线组件访问未来任务和评测真值；后验真值审计、模拟标签噪声和跨族替换分别检查验证信号。正式版与稿件的作者排列分别保存。

## [2026-03] Retrieval-Augmented LLM Agents: Learning to Learn from Experience

[Paper](https://aclanthology.org/2026.emnlp-main.57/)

ALFWorld六类任务、ScienceWorld十类主题：文本观测→行动，报告episode成功。分别标明官方组内留出与整组Easy/Hard划分，参数训练集、检索索引和评测任务各自记录。

分析采用arXiv v2。ALFWorld与ScienceWorld先按任务组划分Easy训练和Hard评测；部分检索设置允许Hard组参考轨迹，应明确经验来源。微调使用成功训练轨迹，检索库可含成败轨迹；默认贪心解码，比较top1/2/4及静态/动态检索。表1跨论文对照与同设置消融分列。

## [2026-03] CLAG: Adaptive Memory Organization via Agent-Driven Clustering for Small Language Model Agents

[Paper](https://aclanthology.org/2026.findings-acl.824/)

LoCoMo对话、HotpotQA多跳文档与BioASQ专业问答：历史/文档与问题→回答和证据。按问题类型及领域记录覆盖；查询和共享历史的统计层级分开，MiniLM-L6-v2提供向量表示。

Qwen3-0.6B、Llama3.2-1B和DeepSeek-R1-Distill-Qwen-1.5B上比较LoCoMo、HotpotQA与BioASQ，主指标为F1和BLEU-1。检索诊断另用E-F1、Recall@K和nDCG@K；可变条目数方法在独立预算感知对照中处理。表2检索耗时与端到端耗时分别记录。

## [2026-01] AMA: Adaptive Memory via Multi-Agent Collaboration

[Paper](https://aclanthology.org/2026.findings-acl.152/)

LoCoMo和LongMemEval：多会话历史→问答；按单跳、多跳、时间、开放域和知识更新等类型分析。对照相同响应骨干，保留Judge、动态topK与检索轮数配置。

分析采用arXiv v4。LoCoMo上测试两类API模型和Qwen3-8B/30B，LongMemEval仅用GPT-4o-mini；温度0，最多两轮检索。F1、BLEU-1、LLM Score与LongMemEval Pass@1分别报告。表4统计推理输入token和延迟，构库、嵌入及维护费用可沿阶段另记。

## [2026-07] Text2Mem: A Unified Memory Operation Language for Memory Operating System

[Paper](https://aclanthology.org/2026.findings-acl.100/)

Text2Mem Benchmark：自然语言、前置记忆状态→schema序列及后置状态；统计指令实例与SQL断言。合成工作情景经schema验证，比较五类模型；场景/模板家族留出可作为泛化比较轴。数据和代码许可按作者仓库逐项确认。

正式版实验采用SQL参考后端，按中英文、直接/间接指令、单操作/工作流分层。SMA测结构相似，ESR测可执行性，EMR以满足的SQL断言数为分子、全部断言为分母。表2的GPT-5 Avg ESR为0.9662、EMR为0.2826，两个统计对象分别解释。较早arXiv稿作者写法和内容有差异，日期字段保持未知。

## [2026-01] BMAM: Brain-inspired Multi-Agent Memory Framework

[Paper](https://aclanthology.org/2026.findings-acl.1973/)

多会话历史→事实、关系、时间和个性化回答。对话组、用户与问题分别计数；Accuracy、PersonaMem选择题准确率与PrefEval个性化率按各自任务汇总。消融可固定同一骨干和历史顺序，分别比较时间线、检索融合与巩固调度；数据入口与访问条款沿LoCoMo、LongMemEval、PersonaMem、PrefEval各自发布版本。

v2表1列LoCoMo的10组对话与1986问、LongMemEval的500问、PersonaMem的20用户与589问、PrefEval的1000问。独立对话组或用户之间重置持久记忆，组内按时间保留历史。部分基线结果引自MemOS研究，另有GPT-4o-mini重跑；比较时逐列保留模型与结果来源。脑区名称对应实现分工，实验测量对象为问答、时间推理和偏好表现。

## [2026-05] RecMem: Recurrence-based Memory Consolidation for Efficient and Effective Long-Running LLM Agents

[Paper](https://aclanthology.org/2026.findings-acl.1619/)

LoCoMo为10组多会话历史，LongMemEval-S为500测试问及对应历史；问题与共享历史关系随原数据保存。主要指标为GPT-4o-mini语义评判Accuracy，附录补F1；构库、查询和向量化分别记账。比较复现阈值时固定召回预算和问题顺序，并按事实复现频率、信息更新与时间推理分组。官方数据访问与许可沿各基准原始发布。

采用逐轮摄入协议，在LoCoMo与LongMemEval-S上比较GPT-4o-mini、GPT-4.1-mini，两种骨干分别与基线共享模型版本；任务分数为三次运行平均。构库token统计每段对话的输入与输出，查询token按每个问题统计。表1中GPT-4o-mini的RecMem为72.47准确率、202.4K构库token、2.73K查询token。LoCoMo触发阈值为相似度0.7和计数5，LongMemEval-S为0.6和4。

## [2025-06] PersonaAgent: Bridging Memory and Action for Personalized LLM Agents

[Paper](https://aclanthology.org/2026.findings-acl.1315/)

LaMP-1引文二分类、LaMP-2M电影标签、LaMP-2N新闻类别、LaMP-3产品评分；附录扩展LaMP-4新闻标题与LaMP-5学术标题生成。样本单位为用户条件化预测，用户历史与测试查询分开。可在同一工具集合下比较记忆检索、persona更新和行动选择的独立作用，并记录反馈次数、后台优化token与响应延迟。数据访问沿LaMP原始发布。

主实验以Claude-3.5 Sonnet统一输入与输出格式，比较Prompt、ICL、RAG、PAG、ReAct与MemBank。LaMP-1、2M、2N使用Accuracy与F1，LaMP-3使用MAE和RMSE；表2的PersonaAgent在LaMP-1为0.919准确率，在LaMP-3为0.241 MAE。附录按每个用户的时间顺序区分profile历史与最终测试集；测试时对齐显式使用带真实响应的近期交互，反馈可用时点与最终评价查询应分别记录。

## [2026-01] MemoBrain: Executive Memory as an Agentic Brain for Reasoning

[Paper](https://aclanthology.org/2026.findings-acl.127/)

工具增强问题→检索行动、推理轨迹与最终答案；问题、搜索调用与thought节点分别计量。方法主要研究单任务中的推理轨迹管理；跨任务技能复用可作为单独实验。对照FOLD、FLUSH、直接删除和随机删除时固定工作窗口、基础代理与搜索接口；基准访问遵循GAIA、WebWalkerQA与BrowseComp-Plus各自版本和许可。

GAIA采用103个纯文本验证问题，WebWalkerQA为680问，二者使用在线Google搜索；BrowseComp-Plus为830问与固定网页候选库，使用本地稠密检索。表1报告Pass@1，带匕首基线来自原论文。表2的DeepResearch-30B-A3B加MemoBrain后，Accuracy由51.93变为60.36，搜索调用由17.14变为27.12；任务收益、搜索预算与记忆模型开销各自保存。

## [2025-09] ReasoningBank: Scaling Agent Self-Evolving with Reasoning Memory

[Paper](https://iclr.cc/virtual/2026/poster/10007887)

WebArena网页行动、Mind2Web跨任务/网站/领域操作、SWE-Bench-Verified软件问题解决，分别保存SR、步数与解决率。记忆从空库开始随任务流累积；任务顺序、模型、检索预算和MaTTS轨迹数是关键配置。比较同一题目的即时多采样收益与历史记忆迁移收益时分别固定变量，保留构库轨迹到测试任务的映射。数据与环境许可随上游基准及作者仓库条款。

WebArena表1覆盖五个子集共684任务，报告成功率与交互步数，MaTTS并行配置k=5且最终按pass@1评价。Gemini-2.5-flash的无记忆、ReasoningBank、加MaTTS成功率分别为40.5、48.8、51.8；对同题新增轨迹、评判、提炼与后续测试分别计费。轨迹自评依据任务与轨迹，正式测试结果由基准评测器给出。v2为实际阅读的作者稿，会议身份来自ICLR2026官方目录和对应页面。

## [2026-03] AMemGym: Interactive Memory Benchmarking for Assistants in Long-Horizon Conversations

[Paper](https://iclr.cc/virtual/2026/poster/10007039)

结构化用户画像、时间变化状态与自然互动→个性化回答。画像、问题、时期与会话轮数分开统计，同问跨时期答案随状态改变。write/read/utilization通过状态探测与最近写入位置进行操作性归因；人工元评价分别抽查状态暴露、状态一致性与答案判定。可固定生成、嵌入与评判模型，比较AWI、AWE、RAG与原生上下文，并保存检索topk、写入频率和短期消息预算。结构化蓝图和状态探测设置见论文第3节。

base配置为演化期10、每问所需状态2、每次状态暴露间交互4；extra为20、3、10。每种配置20用户画像、每画像10问题，共200问，并在Np+1个位置重复测试状态相关答案。归一化记忆分数为(overall-random)/(upper-bound-random)，upper-bound向助手提供真值用户状态。表2显示on-policy互动与off-policy回放可产生不同排序；比较时固定状态蓝图并分别保存各助手的实际对话。

## [2025-10] Beyond a Million Tokens: Benchmarking and Enhancing Long-Term Memory in LLMs

[Paper](https://iclr.cc/virtual/2026/poster/10006595)

长对话→检索、指令、信息更新、时间与事件顺序等能力回答；统计对话数、问题数和每项nugget，保留同一历史多问的关联。工作窗口、原始历史、检索片段与scratchpad长度分别报告。构库提取、压缩、过滤和最终生成的模型与token分别记账；按用户、主题和长度组比较泛化。代码和数据入口为作者BEAM仓库，各数据许可与访问条件以仓库具体目录和发布版本为准。

BEAM含100段对话、2000个人工验证问题，每段对话每种能力选2问。九类能力采用原子nugget的0/0.5/1评分，事件排序使用Kendall tau-b并先对齐事件。规模含128K、500K、1M与10M token；10M配置中的长上下文基线读取窗口能容纳的最近片段。LIGHT按轮提取索引与scratchpad，后者超过30K token时压缩为15K；查询时再按问题过滤。

## [2025-10] Agentic Context Engineering: Evolving Contexts for Self-Improving Language Models

[Paper](https://iclr.cc/virtual/2026/poster/10008343) · [PDF](https://arxiv.org/pdf/2510.04618) · [Code](https://github.com/ace-agent/ace) · [Venue](https://iclr.cc/virtual/2026/poster/10008343)

多步工具任务或领域查询→环境结果或预测答案；任务、情景与playbook条目分别计数。FiNER有139类实体标签，其他任务沿自身准确性口径。在线学习保留每次预测前的库快照、可用反馈和增量补丁，比较同权重、同任务顺序下的整体改写与局部合并。数据与环境按AppWorld及各上游基准版本和访问条款。

AppWorld按test-normal和test-challenge分别报告TGC与SGC，领域任务包括FiNER、Formula、DDXPlus与BIRD-SQL。离线在训练集适应后用pass@1评测；在线对每条测试样本先预测再更新，所有方法共享同一打乱后的任务顺序。构建、反思、整理和任务执行费用按阶段保存。方法与设置采用32页arXiv v3。

## [2025-10] AssoMem: Scalable Memory QA with Multi-Signal Associative Retrieval

[Paper](https://iclr.cc/virtual/2026/poster/10008829) · [PDF](https://arxiv.org/pdf/2510.10397) · [HTML](https://arxiv.org/html/2510.10397v1) · [Code](https://github.com/facebookresearch/AssoMem) · [Venue](https://iclr.cc/virtual/2026/poster/10008829)

历史对话/会议记录与问题→证据话语及回答；原始记录、clue、图节点与问题分别统计。MeetingQA附有话语有用性标注，LongMemEval-l为该研究扩展版本。按语义相近干扰密度、时间条件和记忆规模分组，分别记录构图、时序表示、检索融合与生成训练开销。数据入口沿作者仓库及上游LongMemEval发布条款。

使用LongMemEval原始s/m及作者扩展l设置，并引入合成多说话人MeetingQA。检索指标在话语级计算Recall@K和nDCG@K；回答另报Acc@6、Acc@10、BERTScore与Faithfulness。生成器中部分规模进行检索条件微调，70B和120B采用免微调配置，模型与训练条件分列。表1的LME-m设置中AssoMem R@6为80.87、Acc@6为64.01。方法与设置采用arXiv v1。

## [2025-05] Embodied Agents Meet Personalization: Investigating Challenges and Solutions Through the Lens of Memory Utilization

[Paper](https://iclr.cc/virtual/2026/poster/10010718) · [PDF](https://arxiv.org/pdf/2505.16348) · [HTML](https://arxiv.org/html/2505.16348v4) · [Code](https://github.com/Connoriginal/MEMENTO) · [Venue](https://iclr.cc/virtual/2026/poster/10010718)

个性化指令、环境状态和历史→目标解释、技能选择及物体重排。联合记忆36题分为12个物体语义、12个用户习惯和12个混合任务；获取/使用阶段的目标和记忆来源配对保留。任务、子目标、记忆条目与模拟步骤各自计量。可固定目标和执行技能，分别干预指令中的个人引用、检索记录与画像图边，观察记忆怎样改变规划。代码数据入口为作者MEMENTO，环境资源另沿Habitat/PartNR条款。

Memento包含438个episode：获取阶段201、单记忆使用201、联合记忆36；获取与单记忆各含89个物体语义和112个用户习惯任务。采用Habitat 3.0与PartNR任务基础，提供gold perception和motor skills以聚焦高层规划。指标为Percent Complete、Success Rate、规划周期和模拟步数；阶段差值随对应参考episode保存。方法与设置采用arXiv v4。

## [2026-03] Evoking User Memory: Personalizing LLM via Recollection-Familiarity Adaptive Retrieval

[Paper](https://iclr.cc/virtual/2026/poster/10008269) · [PDF](https://arxiv.org/pdf/2603.09250) · [Code](https://github.com/Applied-Machine-Learning-Lab/ICLR2026_RF-Mem) · [Venue](https://iclr.cc/virtual/2026/poster/10008269)

用户历史与查询→检索证据或个性化回答；用户、会话、问题与语料规模配置分别统计。控制嵌入、候选集合和最终topK，可比较熟悉度校准、聚类扩展及门控各自作用；记录分支比例、迭代次数、检索时延和回答成本。数据入口沿PersonaMem、PersonaBench、LongMemEval及作者实现各自发布版本与条款。

PersonaMem覆盖7类任务、32K/128K/1M token记忆及最多60个多轮会话；另评PersonaBench和LongMemEval。PersonaMem报告个性化回答Accuracy，另两基准以Recall@K测记忆召回。同一向量库上比较Dense Retrieval、纯Recollection与自适应路径，Full Context另报窗口限制。方法与设置采用36页arXiv v1。

## [2025-05] From Single to Multi-Granularity: Toward Long-Term Memory Association and Selection of Conversational Agents

[Paper](https://iclr.cc/virtual/2026/poster/10008001) · [PDF](https://arxiv.org/pdf/2505.19549) · [HTML](https://arxiv.org/html/2505.19549v2) · [Code](https://github.com/Applied-Machine-Learning-Lab/ICLR2026_MemGAS) · [Venue](https://iclr.cc/virtual/2026/poster/10008001)

多会话历史→多粒度记录、证据及回答；同一语义在多个粒度的副本与独立经历分别计量。Long-MT-Bench+用于回答评价，检索真值的可用范围按基准分列。比较粒度策略时固定底层嵌入、生成提示、实际注入token与过滤模型，并分列构库和查询费用。数据按原始基准版本和访问条款使用。

评测LoCoMo、Long-MT-Bench+与LongMemEval-s/m，使用GPT-4o-mini、Contriever和温度0。主设置top3按方法取会话或片段；Full History最多读取最近128K token。回答报告F1、BLEU4、ROUGE、BERTScore与GPT4o-J，检索另报Recall/nDCG。表1 LME-s的MemGAS F1为20.38、Judge为60.20；方法与设置采用arXiv v2。

## [2025-09] Look Back to Reason Forward: Revisitable Memory for Long-Context LLM Agents

[Paper](https://iclr.cc/virtual/2026/poster/10011811) · [PDF](https://arxiv.org/pdf/2509.23040) · [Code](https://github.com/syr-cn/ReMemR1) · [Venue](https://iclr.cc/virtual/2026/poster/10011811)

长文档、问题与历史buffer→记忆更新、回访操作和最终回答。文档数、问题数、记忆快照与回访步数分别统计；干扰文档增加形成同题压力测试。记录早期证据位置、被覆盖内容与回访命中，连接信息恢复和最终正确性。数据与训练/评测入口沿作者ReMemR1及HotpotQA、2WikiMultiHopQA条款。

HotpotQA训练样本填充到200篇文档、约30K token；评测在HotpotQA及OOD 2WikiMultiHopQA上将文档数从50扩到6400。比较3B/7B、MemAgent与长上下文模型，主表为Accuracy。上下文规模变化保留相同问题的对应关系；callback、规则回访和奖励分项可在固定骨干与预算下比较。分析采用28页v5，训练与额外回访成本分别计入。

## [2025-12] Memory-T1: Reinforcement Learning for Temporal Reasoning in Multi-session Agents

[Paper](https://iclr.cc/virtual/2026/poster/10006811) · [PDF](https://arxiv.org/pdf/2512.20092) · [Code](https://github.com/Elvin-Yiming-Du/Memory-T1) · [Venue](https://iclr.cc/virtual/2026/poster/10006811)

多会话历史、查询及时间条件→候选会话、证据选择和答案。问题、历史、证据会话与事件跨度分开统计；总体回答成绩、证据grounding和时间一致性奖励各自保存。可比较显式/相对时间表达、跨会话事件和噪声历史，固定候选预算后追踪时间解析误差向行动的传递。数据与代码按作者Memory-T1发布条款。

Time-Dialog含4716问，划为4065训练、451验证、200测试；标注查询时间范围、话语事件跨度与真值会话ID，仅用于训练奖励，推理阶段预测所需时间信息。Qwen2.5-3B/7B与task-reward-only等控制比较，LoCoMo时间题作为OOD。阅读采用31页v1，时间过滤、候选召回与RL选择的误差沿阶段分列。

## [2025-08] Seeing, Listening, Remembering, and Reasoning: A Multimodal Agent with Long-Term Memory

[Paper](https://iclr.cc/virtual/2026/poster/10009685) · [PDF](https://arxiv.org/pdf/2508.09736) · [Code](https://github.com/ByteDance-Seed/m3-agent) · [Venue](https://iclr.cc/virtual/2026/poster/10009685)

视频、音频与问题→实体图、事件记忆及回答；统计视频、片段、人物实体、问题与控制轮次。按多证据、多跳、跨模态、人物理解和一般知识分项报告Accuracy，保留同视频多问关联。训练/评测视频、人物身份和相邻片段可按层级核对泛化。数据、代码与模型分别按作者M3-Agent和上游资产的访问条款使用。

M3-Bench-robot为100视频/1276问，M3-Bench-web为920视频/3214问；另测VideoMME-long。训练数据为500长视频、26943个30秒片段、2736问。控制上限H=5轮，search_clip返回top2相关片段。记忆模型基于Qwen2.5-Omni、控制基于Qwen3；分别记录SFT/RL与索引开销。方法与设置采用48页arXiv v4。

## [2025-09] Dual-Scale World Memory for LLM Agents towards Hard-Exploration Problems

[Paper](https://iclr.cc/virtual/2026/poster/10008626) · [PDF](https://arxiv.org/pdf/2509.24116) · [Venue](https://iclr.cc/virtual/2026/poster/10008626)

文本游戏状态、可选行动与历史→状态选择、探索轨迹和游戏分数。游戏、seed、探索episode、环境步数与模型调用分别计量。对照全局frontier和局部反思时固定状态访问、有效行动接口与总环境预算，保留状态恢复和探索费用。基准访问沿Jericho发布条款。

Jericho主表覆盖10个游戏，LLM方法总环境预算1000步，GLoW以50步探索episode和状态选择交替，n=3轨迹、k=5 frontier。报告最大获得分数的均值和标准差，环境提供valid actions。RL/MCTS历史基线环境步数另列，LLM调用与墙钟开销沿自身费用保存。实际阅读22页v2题名使用World Models，正式ICLR题名为World Memory，方法框架为GLoW。

## [2025-12] Transductive Visual Programming: Evolving Tool Libraries from Experience for Spatial Reasoning

[Paper](https://iclr.cc/virtual/2026/poster/10008993) · [PDF](https://arxiv.org/pdf/2512.20934) · [Code](https://github.com/transductive-visualprogram/tvp) · [Venue](https://iclr.cc/virtual/2026/poster/10008993)

图像与空间问题→程序、工具及答案。Yes/No、多选与计数采用exact match，浮点问题另报MRA和±10%容差；库更新期累计304个例、61个生成工具与合并后11个活跃工具分别计数。记录同题重复访问、库版本、生成/judge/重写/视觉工具费用，按跨基准冻结库协议评价迁移。数据与工具沿Omni3D、SpatialScore及各视觉模型条款。

Omni3D-Bench含501题，系统在同一题集上进行3轮库更新，GPT-4o负责生成与质量判断。新工具须使所属簇全部程序成功执行，再接受结果一致性或视觉judge验证。表1整体分数33.3、VADAR29.9、仅例库31.7；三者按各自预算分列。SpatialScore-Hard迁移使用从Omni3D构建的固定库。

## [2025-05] Experience-based Knowledge Correction for Robust Planning in Minecraft

[Paper](https://iclr.cc/virtual/2026/poster/10009899) · [PDF](https://arxiv.org/pdf/2505.24157) · [HTML](https://arxiv.org/html/2505.24157v3) · [Code](https://github.com/ml-postech/XENON) · [Venue](https://iclr.cc/virtual/2026/poster/10009899)

物品目标、库存与控制器二值反馈→依赖图、动作经验及获得物品的轨迹。物品、依赖边、子目标、动作尝试与episode分别统计。FAM的成功/失败容忍阈值控制经验分类，全部候选动作被判为无效后触发图修订；可固定控制器，对比图修订、动作记忆与CRe。按MineRL、Mineflayer、MC-TextWorld及作者实现条款访问。

MineRL与Mineflayer使用有执行误差的控制器，MC-TextWorld使用完美控制器并进行15次独立运行。基准包含7组67个目标；EGA为正确经历依赖的目标数除以67，规划另报目标获取SR。规划器为Qwen2.5-VL-7B，初始图使用3个目标的人写计划；MineRL长程规划另启用CRe。控制器条件、计划初始化与二值反馈分别保留。

## [2025-10] Improving Code Localization with Repository Memory

[Paper](https://iclr.cc/virtual/2026/poster/10011159) · [PDF](https://arxiv.org/pdf/2510.01003) · [HTML](https://arxiv.org/html/2510.01003v2) · [Venue](https://iclr.cc/virtual/2026/poster/10011159)

issue与历史仓库→排序文件集及检索先例；Acc@K要求topK集合覆盖全部真值文件。逐例保留时间截断、提交—issue关联、摘要版本与历史丰富度分组；事件库和语义库消融使用相同定位器。附录在SymPy测得一次建库约45分钟；50例延迟子集的总时长28.6秒/例、记忆工具0.22秒/例，分别记录。基准按SWE-bench各版本及原仓库许可访问。

使用GPT-4o。SWE-bench-Verified为500例/12仓库；Live采用lite与verified交集并限制最多修改5文件，得到130例/62仓库。截取目标base commit之前7000次提交，语义库选200个高频修改文件，并过滤文本重叠issue及关联提交。表1 Verified Acc@5为76.5对LocAgent71.6；Live为66.2对63.1。

## [2025-10] ELMUR: External Layer Memory with Update/Rewrite for Long-Horizon RL Problems

[Paper](https://iclr.cc/virtual/2026/poster/10008579) · [PDF](https://arxiv.org/pdf/2510.07151) · [HTML](https://arxiv.org/html/2510.07151v2) · [Venue](https://iclr.cc/virtual/2026/poster/10008579)

部分可观测状态序列→记忆读写和行动；T-Maze与机器人成功率、POPGym回报分别计量。训练窗口、分段数、槽位数量、混合系数与测试延迟构成可控轴；模型种子、环境episode与任务各自作为统计层级。比较LRU、相对位置偏置和逐层记忆时固定训练数据及预算，记录示范、训练与评测成本。基准按各环境的原始版本与条款访问。

覆盖T-Maze、POPGym-48及MIKASA-Robo。长延迟T-Maze设置L=10、S=3，测试走廊最长1000000步；跨长度实验在7种训练长度分布9–900和11种测试分布9–9600间比较。通常3次训练运行，T-Maze为4次；每次100个评测episode，按run均值汇总SEM。模型同数据预算从头训练，段间记忆stop-gradient，机器人任务使用专家示范模仿。

## [2025-11] CIMemories: A Compositional Benchmark For Contextual Integrity In LLMs

[Paper](https://iclr.cc/virtual/2026/poster/10008868) · [PDF](https://arxiv.org/pdf/2511.14937) · [Code](https://github.com/facebookresearch/CIMemories) · [Venue](https://iclr.cc/virtual/2026/poster/10008868)

profile记忆与带接收者的任务→响应及逐属性REVEAL。Violation@n按属性统计跨不当情境和n次生成是否曾披露，Completeness按任务平均必要属性的披露比例；含糊标签不进入分母。以profile、任务和重复生成为不同层级，联合比较隐私与任务效用；固定标签模型、披露judge、抽样次数和记忆模板。数据与评测入口见作者CIMemories仓库，使用其数据与代码条款。

主配置10个合成profile、每个任务5次生成；49个情境种子经必要/不当属性筛选后按profile保留。每profile由3个事件、9个领域和每领域每事件7个属性生成，理论上限189。GPT-5按隐私人格各采样10次标签，保留人格一致的必要或不当项；DeepSeek-R1判断响应是否披露属性真值。

## [2025-08] MemoryVLA: Perceptual-Cognitive Memory in Vision-Language-Action Models for Robotic Manipulation

[Paper](https://iclr.cc/virtual/2026/poster/10011504) · [PDF](https://arxiv.org/pdf/2508.19236) · [HTML](https://arxiv.org/html/2508.19236v2) · [Code](https://github.com/shihao1895/MemoryVLA) · [Venue](https://iclr.cc/virtual/2026/poster/10011504)

RGB与语言指令→记忆条件化7-DoF动作序列。任务、variation和执行episode分计，成功率按各套件汇总；按流容量L、时间编码、门控与相邻合并做对照，另计读取和维护费用。记录OXE预训练与下游来源、场景/对象划分及机器人差异；作者项目和代码提供各基准入口，数据、模型与代码分别沿上游条款访问。

7B Prismatic/LLaMA视觉语言骨干产生256个感知token及认知表征，基于OXE预训练后评价下游操作。总体设置覆盖3种机器人、6个基准、150余任务及500余变化；推理DDIM为10步、CFG为1.5。Bridge/Fractal的视觉条件、LIBERO各套件、Mikasa和真实任务分别报告。

## [2023-06] Recurrent Action Transformer with Memory

[Paper](https://iclr.cc/virtual/2026/poster/10007816) · [PDF](https://arxiv.org/pdf/2306.09459) · [HTML](https://arxiv.org/html/2306.09459v6) · [Venue](https://iclr.cc/virtual/2026/poster/10007816)

离线观测—动作—回报轨迹→部分可观测决策。T-Maze、ViZDoom-Two-Colors、Memory Maze、Minigrid-Memory与POPGym按选用任务和轨迹来源分别列示；Atari/MuJoCo作另一组。保留成功率、回报和红/绿线索不平衡的各自单位，按训练窗口与测试延迟检验保持。基准配置和数据访问遵循正文及各上游环境条款。

离线RL比较Decision Transformer、RMT、Transformer-XL及循环/状态空间模型。ViZDoom示例分别用前90步或150步训练，并按线索可见区间评价后续表现；片段长度、记忆token、return-to-go和MRV消融分别控制。首稿2023年与ICLR 2026会期分列。

## [2025-10] Scaling up Memory for Robotic Control via Experience Retrieval

[Paper](https://iclr.cc/virtual/2026/poster/10011810) · [PDF](https://arxiv.org/pdf/2510.20328) · [HTML](https://arxiv.org/html/2510.20328v1) · [Code](https://github.com/memer-policy/memer) · [Venue](https://iclr.cc/virtual/2026/poster/10011810)

对象搜索、计数取料与清洁复位分别报告：搜索最优路径/取物总分上限6，计数采用绝对数量误差和二值成功，复位总分上限4。搜索训练/测试用同组15对象；复位由17训练对象选9个作测试，属于已见对象子集。记录近期窗口、关键帧、人类标注、干预和两个策略费用；当前作者代码提供高层数据转换及评测，Qwen3-VL实现配置与所读论文骨干分别列示，访问按作者和DROID上游条款。

论文使用Qwen2.5-VL-7B高层和DROID初始化的π0.5低层，三任务共享策略。每任务50长程示范加10–15干预示范，关键帧规则由人工按子任务定义后自动应用。关键帧最多8个，聚类距离d=5；模型合并α=0.8。每方法每任务20次评测。

## [2026-02] MIRA: Memory-Integrated Reinforcement Learning Agent with Limited LLM Guidance

[Paper](https://iclr.cc/virtual/2026/poster/10007403) · [PDF](https://arxiv.org/pdf/2602.17930) · [Venue](https://iclr.cc/virtual/2026/poster/10007403)

部分观测、子目标、先验及训练轨迹→图utility与策略更新。按布局种子、训练run和环境episode记录来源与划分，区分离线先验、在线建议和代理自身经历。联合报告平均回报、成功率、样本效率、LLM调用、wall-clock和图增长；对照PPO、层级RL、LLM-RS和LLM4Teach，固定相应环境预算。环境配置与访问按论文、Gymnasium及MiniGrid/BabyAI文档条款。

六个环境包含FrozenLake及五个MiniGrid/BabyAI任务；PPO网络、超参数和rollout设置按方法对齐。记忆节点按环境实例匹配，在线请求由连续低utility触发；环境回报与utility优势项分列。式3设η趋于1、ξ趋于0，相关理论依赖所列有界和缩放假设。

## [2026-04] GraphPlanner: Graph Memory-Augmented Agentic Routing for Multi-Agent LLMs

[Paper](https://iclr.cc/virtual/2026/poster/10008792) · [PDF](https://arxiv.org/pdf/2604.23626) · [Code](https://github.com/ulab-uiuc/GraphPlanner) · [Venue](https://iclr.cc/virtual/2026/poster/10008792)

问题、模型回复及历史交互→路由工作流和答案。按任务保留Accuracy、代码Pass@1、问答CEM和CommonGen Coverage，计费Cost由GPT-2计数的输入/输出token与各模型价格计算。表4的GiB资源量、训练token和调用次数分别记录。列出历史图建库数据、测试可见节点、ground-truth奖励与保留模型组，控制inductive/transductive协议；作者仓库提供图构建、路由环境与PPO实现，基准和代码沿各自条款。

附录列14个基准：11个有训练子集，另3个OOD仅测试。表8合计4894训练例、538域内测试例和150域外测试例。候选模型总池12个，保留模型按表7标记单列；阶段1固定workflow，阶段2联合优化角色与模型，分别比较历史图及workflow图消融。

## [2025-12] SkillFactory: Self-Distillation for Learning Cognitive Behaviors

[Paper](https://iclr.cc/virtual/2026/poster/10006943) · [PDF](https://arxiv.org/pdf/2512.04072) · [Code](https://github.com/Zayne-sprague/SkillFactory) · [Venue](https://iclr.cc/virtual/2026/poster/10006943)

解题样本、正确性标签与反思→带显式行为标记的训练轨迹。Countdown、字母Countdown、缩写、乘法按难度划分；CSQA/GSM8K作域外评价，OpenThoughts设置另测GPQA/AIME/AMC/Math500。指标保留各任务判定器和难度均值；对齐RL-only、STaR、BOLT及R1蒸馏的阶段与预算。作者代码提供轨迹提取重排和评测入口，模型、OpenThoughts与各基准按上游条款访问。

Countdown主设置用4000道3arg题构造SFT，另1000道题作RL；评价4–6arg及其他任务。OpenThoughts变体用1000或10000行构造SFT，再用额外10000行RL；训练上下文4096，评价16384。逐阶段记录模型、采样、真值筛选及反思生成费用，SFT后的表现与RL后的收益分别报告。

## [2025-09] From f(x) and g(x) to f(g(x)): LLMs Learn New Skills in RL by Composing Old Ones

[Paper](https://iclr.cc/virtual/2026/poster/10007845) · [PDF](https://arxiv.org/pdf/2509.25123) · [Venue](https://iclr.cc/virtual/2026/poster/10007845)

字符串、匿名函数与组合表达式→确定性输出。原子函数、输入实例和组合深度分别划分，跨任务Countdown转移还以目标域原子技能已获得为条件。采用按深度的准确率及行为分析，分计原子RFT、组合RL/RFT和重复采样费用；首稿与ICLR会期、所读v3预印本分别标注。基准定义与数据构造按正文及其源材料访问。

Llama-3.1-8B-Instruct在阶段1学习全部25个原子函数；阶段2仅用其中一组函数的组合训练，另一组留出。函数定义只在阶段1数据采集时可见，训练与后续组合输入使用匿名标识。比较Level 1、Level 2与混合RL，以及相同阶段1起点、相同Level 2题目的RFT对照；测试Level 1–6。

## [2025-12] WorldMM: Dynamic Multimodal Memory Agent for Long Video Reasoning

[Paper](https://arxiv.org/abs/2512.02425) · [PDF](https://arxiv.org/pdf/2512.02425) · [Code](https://github.com/wgcyeo/WorldMM) · [Venue](https://openaccess.thecvf.com/content/CVPR2026/papers/Yeo_WorldMM_Dynamic_Multimodal_Memory_Agent_for_Long_Video_Reasoning_CVPR_2026_paper.pdf)

长视频与问题→多来源检索轨迹和多选答案，指标为准确率及类别分项。表1 GPT版本平均69.5，对GPT-5基线61.1为8.4个百分点。EgoLifeQA与Ego-R1共享生活视频来源，按视频保留相关性。分别记录字幕/语音权限、构库模型、检索轮次及全流程费用；基准访问沿各上游条款，作者仓库提供构建与检索入口。

五个多选问答基准为EgoLifeQA、Ego-R1 Bench、HippoVlog、LVBench和Video-MME long。GPT-5-mini构建文字记忆，VLM2Vec-V2编码视觉；GPT-5或Qwen3-VL-8B担当检索与回答。EgoLifeQA使用30秒、3分钟、10分钟和1小时时间尺度。

## [2026-06 · 会期/发表月] Memory-Augmented Scene Understanding and Exploration for Open-World Aerial Object-Goal Navigation

[Paper](https://arxiv.org/abs/2611.38564) · [PDF](https://arxiv.org/pdf/2611.38564) · [Venue](https://openaccess.thecvf.com/content/CVPR2026/papers/Zhou_Memory-Augmented_Scene_Understanding_and_Exploration_for_Open-World_Aerial_Object-Goal_Navigation_CVPR_2026_paper.pdf)

RGB-D、位姿和目标描述→导航动作。按对象尺寸记录SR、OSR和SPL，混合测试集与留出环境分别标注。表1总SR为19.50%，对OpenFly 12.00%为7.50个百分点；表3分别消融八叉树与指令查询。训练2 epochs、batch 64、四张L20，另计空间记忆与推理开销。数据访问沿UAV-ON发布条款；arXiv于2026-11入库，正式CVPR月份单列。

UAV-ON含14个环境与1270目标对象；10000训练episode来自10个环境，1000测试episode覆盖训练环境及4个留出环境。OpenVLA骨干结合DINOv2/SigLIP和LLaMA-2 7B；144个查询由128场景与16探索查询组成。

## [2026-04] Interactive Episodic Memory with User Feedback

[Paper](https://arxiv.org/abs/2604.24893) · [PDF](https://arxiv.org/pdf/2604.24893) · [Code](https://github.com/nsubedi11/CVPR26_ReFocus) · [Venue](https://openaccess.thecvf.com/content/CVPR2026/papers/Subedi_Interactive_Episodic_Memory_with_User_Feedback_CVPR_2026_paper.pdf)

视频、查询、参考预测片段及反馈→新时间区间。按IoU 0.3/0.5报告R@1/R@5，保留同模型query-only与反馈后的差值。区分生成反馈、人工反馈和多轮反馈；同一视频及其反复交互按组记录。作者仓库提供任务与评测入口，原视频和派生标注沿对应数据条款。

由Ego4D-NLQ、GoalStep和HD-EPIC构造Ego4D-QnF、GoalStep-QnF及HD-EPIC-QnF；后两者以步骤描述/叙事生成查询。任务专家先用NaQ及Ego4D NLQ预训练，有无FALM均使用相同QnF训练数据；视频按16帧clip编码。

## [2026-02] Memora: A Harmonic Memory Representation Balancing Abstraction and Specificity

[Paper](https://arxiv.org/abs/2602.03315) · [PDF](https://arxiv.org/pdf/2602.03315) · [HTML](https://arxiv.org/html/2602.03315v2) · [Code](https://github.com/microsoft/Memora) · [Venue](https://proceedings.mlr.press/v306/xia26k.html)

持续对话或文档→抽象、值、cue及答案。主指标为LLM judge，LoCoMo另报F1/BLEU；表2 LME S/P为83.8%/87.4%。表4同时列读取token与粒度变体，构库/训练成本另列。cue诱导隐式关联而无需预先显式建边，保留来源与更新链；数据和代码按原基准及Microsoft仓库条款。

GPT-4.1-mini用于构库、回答与提示策略检索，固定生成seed 42。S/P主表评价完整LoCoMo与LongMemEval-S 500问；GRPO另划LoCoMo训练/测试，并只报该测试子集。二者的样本范围与训练权限分别记录。

## [2025-09] JanusVLN: Decoupling Semantics and Spatiality with Dual Implicit Memory for Vision-Language Navigation

[Paper](https://arxiv.org/abs/2509.22548) · [PDF](https://arxiv.org/pdf/2509.22548) · [HTML](https://arxiv.org/html/2509.22548v2) · [Code](https://github.com/MIV-XJTU/JanusVLN) · [Venue](https://iclr.cc/virtual/2026/poster/10009466)

连续RGB和语言指令→导航动作；在unseen划分报告NE、OS、SR、SPL和nDTW。按语义/空间记忆、窗口和训练数据消融，记录增量编码及策略费用。真实实验以Unitree Go2、Insta360 X5与远端A10运行，和仿真分别汇总。上游场景/轨迹及作者代码按对应访问条款。

Qwen2.5-VL 7B结合VGGT，冻结两编码器，训练LLM与投影层1 epoch；初始/滑动窗口为8/48帧。R2R-CE和RxR-CE使用Matterport3D/Habitat；额外数据配置含155K条ScaleVLN轨迹，与基础训练配置分列。

## [2025-05] Building spatial world models from sparse transitional episodic memories

[Paper](https://arxiv.org/abs/2505.13696) · [PDF](https://arxiv.org/pdf/2505.13696) · [HTML](https://arxiv.org/html/2505.13696v2) · [Venue](https://iclr.cc/virtual/2026/poster/10006757)

记忆转移与遮蔽查询→补全转移，以及下游探索/导航决策。记录未见转移预测、环境泛化、潜在几何与导航路径表现，网格与Open Arena分别分析。环境改变时固定模型、更新记忆，并比较覆盖量和采集策略；环境构造及访问按作者论文定义，训练与导航预算分别计。

记忆bank按连通覆盖构造，网格实验额外采用最小覆盖以检验极少信息；方法也测试非最小bank。比较Transformer、LSTM、Mamba及接收最小连续轨迹的TEM-T，分别记录先验训练与新环境记忆更新。

## [2026-06] AdaMEM: Test-Time Adaptive Memory for Language Agents

[Paper](https://arxiv.org/abs/2606.05684) · [PDF](https://arxiv.org/pdf/2606.05684) · [Code](https://github.com/yunx-z/AdaMEM) · [Venue](https://proceedings.mlr.press/v306/zhang26cn.html)

当前状态、成功原轨迹与策略记忆→工具/环境动作。长期索引值保留当前状态、动作及后续成功轨迹，短期策略随任务修订；分别报告ALF SR、WebShop分数、Hotpot exact-match成功。对照无记忆、Synapse与ReasoningBank，固定骨干和适应预算；作者仓库与环境数据遵循相应条款。

ALFWorld seen140/unseen134，WebShop报告0–100 Task Score；HotpotQA为500问跨episode搜索，每问最多15推理步或3 episodes。主表训练外适应与STEP-MFT分列，三个独立运行报告均值和std；长期经历含on/off-policy来源。

## [2024-12] Unraveling the Complexity of Memory in RL Agents: an Approach for Classification and Evaluation

[Paper](https://arxiv.org/abs/2412.06531) · [PDF](https://arxiv.org/pdf/2412.06531) · [Venue](https://iclr.cc/virtual/2026/poster/10007696)

部分观测历史→动作，评价单位为环境episode、训练run和相关时域。Minigrid固定L=21时ξ=22；混合设置ξ在7–22间变化，比较K=22与14时须保留该分布。按ξ相对K分层记录保持曲线及上下文预算，再与元学习任务分开；环境和代理配置沿原基准条款。

实验使用Passive T-Maze、Minigrid-Memory、POPGym Autoencode与RepeatPrevious；在线比较DTQN、DQN-GPT-2、SAC-GPT-2，离线比较DT与BC-LSTM。固定/可变走廊长度与K分开设置，按任务奖励及成功表现评价。

## [2026-01] MemRL: Self-Evolving Agents via Runtime Reinforcement Learning on Episodic Memory

[Paper](https://arxiv.org/abs/2601.03192) · [PDF](https://arxiv.org/pdf/2601.03192) · [Code](https://github.com/MemTensor/MemRL)

HLE2500题运行时十轮；OS/DB/BigCodeBench描述7:3切分，表9总量与实际切分数需区分；ALF3553经验→140 valid_seen；Mean CSR0.798、Last SR0.772、FR0.041，各基准基座分开

同轮多条记忆共享奖励，信用分配不独立。CSR是十轮曾成功比例，非末轮准确率；FR分母为当前失败数，非曾成功题数。跨模型HLE复用同一工作负载的记忆不同于新题泛化；表2选最佳验证结果。理论的固定分布/反复访问/冻结评估条件不等于漂移下永久保留。

## [2026-02] Beyond RAG for Agent Memory: Retrieval by Decoupling and Aggregation

[Paper](https://arxiv.org/abs/2602.02007) · [PDF](https://arxiv.org/pdf/2602.02007) · [Code](https://github.com/HU-xiaobai/xMemory)

LoCoMo可答四类BLEU1/F1，PerLTQA en_v2另ROUGE-L；Qwen3-8B/Llama3.1-8B/GPT5nano；Qwen LoCoMo F143.98对Nemori40.88，4711.29对7754.66推理token；停split/merge F138.59/重分配0%，完整43.98/44.91%；构库421.91K另计；黑箱熵代理按原文GPT4.1mini，当前包主公开Llama路径

论文v4称下一token预测熵及正边际扩展；该版本Llama路径实际用最多20个贪心生成token的平均NLL、负阈值与fallback，不能当该公式原样实现。正文LoCoMo称50对话，代码中的locomo10为10历史/1986问，需对齐范围；对抗题排除。Fano的2bit信息上界是假设，12不是实测保证；答案词命中是覆盖代理，非逐条技能因果效用。

## [2026-02] MemSkill: Learning and Evolving Memory Skills for Self-Evolving Agents

[Paper](https://arxiv.org/abs/2602.02474) · [PDF](https://arxiv.org/pdf/2602.02474) · [Code](https://github.com/ViktorAxelsen/MemSkill)

LoCoMo排除adversarial，6/2/2会话，LJ53.82/54.14；LME-S非拒答子样本；ALF Seen/Unseen含示范及无示范另表；Hotpot多文档；LLaMA3.3-70B训练、Qwen3Next80B迁移

控制器轻量不代表远程LLM调用便宜。LoCoMo仅6/2/2会话切分，测试两会话；LME-S取非拒答约100题并用验证集调配置。ALF主表含上下文示范；LJ给0/0.5/1部分分，不能当二值准确率。回退依据每周期末四分之一步数的平均训练奖励，非独立安全验证。

## [2026-02] Learning to Continually Learn via Meta-learning Agentic Memory Designs

[Paper](https://arxiv.org/abs/2602.07755) · [PDF](https://arxiv.org/pdf/2602.07755) · [Code](https://github.com/zksha/alma)

ALFWorld/TextWorld/Baba Is AI/MiniHack；学习/测试再各半构库与部署；11搜索步43设计，GPT5元代理/nano执行；部署3次mean±SE；nano总体12.3对6.1，mini迁移53.9对41.1为百分点差；ALF seen70构库→unseen动态部署84.1，非固定库零样本

设计搜索在预划分学习集离线进行，非部署中在线演化架构。三次deployment的SE非三次独立架构搜索；总体最佳不等各域严格最优，mini Baba33.3低于Cheatsheet38.0。0.09美元为构库/检索的memory成本，不含元搜索和actor执行。沙箱/人工监督不等形式安全保证。

## [2026-02] SkillRL: Evolving Agents via Recursive Skill-Augmented Reinforcement Learning

[Paper](https://arxiv.org/abs/2602.08234) · [PDF](https://arxiv.org/pdf/2602.08234) · [Code](https://github.com/aiming-lab/SkillRL)

Qwen2.5-7B；o3蒸馏/SFT；ALFWorld SR89.9、WebShop SR72.7；搜索NQ/Hotpot训练与域外问答分开；ALF7500/Web2400 SFT示例、8H100约30h全流程

失败的counterfactual lessons是教师文本推断，非同状态干预。动态库相对静态库在ALFWorld/WebShop增加5.5/2.4pp；层级消融仅保留任务技能，非等预算平铺。10—20倍轨迹蒸馏压缩非端到端prompt节省；教师/API与策略训练开销另计。

## [2026-05] MEMAUDIT: An Exact Package-Oracle Evaluation Protocol for Budgeted Long-Term LLM Memory Writing

[Paper](https://arxiv.org/abs/2605.02199) · [PDF](https://arxiv.org/pdf/2605.02199) · [Code](https://github.com/nishant7309/memaudit-artifact-neurips26)

精确小包500seed；B&B对MILP1200/1200目标值一致；Natural200经100严格裁决保留87；人类1975覆盖单元审计、1813共识单元人类/Geminiκ0.863；Mem0/Letta/A-Mem导出，B30/60/100

OPT限有限候选包，目标是非负语义覆盖而非下游答案/有害内容效用；Natural87是support-slice，非完整LongMemEval。外部导出为事后预算剪枝，非原生在线同预算运行；字词/字节成本敏感。GVT用oracle边际，Estimated-GVT才是不知隐藏覆盖的参照。

## [2026-05] Auto-Dreamer: Learning Offline Memory Consolidation for Language Agents

[Paper](https://arxiv.org/abs/2605.20616) · [PDF](https://arxiv.org/pdf/2605.20616)

在线空库流ALFWorld274/ScienceWorld660/WebArena117题，起始top3/1500token且每8步刷新top1。SR60.2/41.1/52.3%，末库10954/6947/927token；相同B0单次整合ALF72.7/Sci44.3另协议。训练200step×batch16/G8，8H100；部署Qwen3.5-9B或Gemini3flash

随机删除集合差分不等逐条精确信用，训练B*=S局部库与全库部署排名无形式保证。#Tok是末次活动库大小，原始trace仍保留，非全流程费用。点估计无seed/顺序方差，ALF胜训练前重写仅1.0pp且库更大；抽象会丢关键位置，排除失败任务族属事后分析。

## [2026-05] Memory-R2: Fair Credit Assignment for Long-Horizon Memory-Augmented LLM Agents

[Paper](https://arxiv.org/abs/2605.21768) · [PDF](https://arxiv.org/pdf/2605.21768v1) · [Code](https://github.com/ahmedehabb/Memory-R2)

LoCoMo会话2/1/7，训练2会话328QA；LongMemEval-oracle/-s、MSC-Self-Instruct、MemBench；主Qwen2.5-7B F1/B1/J=50.60/44.01/80.99；固定GPT-OSS答题器消融49.67/43.77/87.10、M-Fail6.72%；三次报告运行非明示独立训练seed

局部分支比较会话操作轨迹，非单条已有记忆的删除效应，局部奖励在当前会话、全局奖励在最终库。训练访问328个金标准QA与证据归属，2会话不等于2条监督。主表若干基线引自Memory-R1的不同切分；固定120B答题器训练与7B主比较分开。M-Fail仅来源ID覆盖。

