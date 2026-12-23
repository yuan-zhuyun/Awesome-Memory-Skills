# Awesome Agent Memory & Skills

智能体记忆与技能学习的论文、代码和评测资源，围绕情境证据、经验效用、行动结构与生命周期组织。比较时区分外部记忆更新、技能演化和模型参数训练。

[研究洞见](docs/insights.md) · [研究导读](docs/research-map.md) · [发展重点](docs/development.md) · [协议对照](docs/protocol-comparison.md) · [技能构建](docs/skill-construction.md) · [生命周期与迁移](docs/lifecycle-transfer.md) · [数据与指标](docs/benchmarks.md) · [论文详解](docs/paper-notes.md) · [作者实现](docs/resources.md) · [网页](awesome.html) · [JSON](data/papers.json) · [CSV](data/papers.csv)

[新增方法详解](docs/batch-methods.md) · [评测协议](docs/memory-protocols.md) · [实现导航](docs/implementations.md)

[方法比较](docs/system-comparison.md) · [数据与指标矩阵](docs/benchmark-matrix.md) · [发展脉络](docs/development-map.md)

[技能构建](docs/skill-construction.md) · [生命周期与迁移](docs/lifecycle-transfer.md) · [经验效用协议](docs/protocol-comparison.md) · [信用与治理](docs/credit-and-governance.md)

[基准与指标](docs/benchmarks.md) · [实验设计](docs/evaluation-designs.md) · [发展重点](docs/development.md)

[历史与适用条件](docs/history-and-boundaries.md) · [研究问题](docs/research-questions.md) · [代码与数据](docs/resources.md)

[逐篇详解](docs/paper-notes.md) · [研究分析](docs/evidence-notes.md) · [详解索引](data/detailed-studies.json)

[来源索引](docs/by-source.md) · [时间线](docs/timeline.md) · [收录范围](docs/coverage.md)

[![从轨迹提炼到经验复用与维护](assets/figures/acl-2026.findings-acl.829-fig-02.png)](assets/figures/acl-2026.findings-acl.829-fig-02.png)

**从轨迹提炼到经验复用与维护。** ReMe将经验获取、情境适配与效用维护连接成循环，分别组织轨迹粒度、检索字段、验证与删除规则。

图2 · Zouying Cao et al. · [Paper](https://aclanthology.org/2026.findings-acl.829/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

**研究资源：** [数据与指标](#数据与指标) · [作者代码与实现](#代码与数据) · [图源与许可](docs/figure-credits.md)

## News

- **2026-12-23 · 评测更新**：加入[Losing Track of Sources](https://arxiv.org/abs/2612.28144)与双来源撤销评测工具，区分独有信息残留和共享事实误删。
- **2026-12-09 · 资源更新**：完善逐篇实验记录与作者源码导航，汇总样本单位、反馈权限、读写时点及构建、维护和部署成本。
- **2026-12-09 · 资源更新**：逐篇阅读索引覆盖完整目录；英文详解与研究分析补齐技能提炼、迁移、反馈信用、生命周期及经典记忆设计。
- **2026-12-09 · 资源更新**：英文详解与研究分析扩展长视频记忆、权限与风险、任务依赖、技能路由、程序演化及生命周期，逐项保留评价单位与成本口径。
- **2026-12-09 · 资源更新**：英文详解与研究分析补充情景行动控制、记忆策略训练、潜在与程序表示、图检索及生命周期维护，覆盖24项研究。
- **2026-12-09 · 资源更新**：补充MemRL效用更新、xMemory分组读取、MemSkill操作选择、ALMA设计搜索、SkillRL技能—策略演化，以及MEMAUDIT、Auto-Dreamer和Memory-R2的写入与信用对照。
- **2026-12-09 · 资源更新**：串联MemDream修复、Mem++读时上下文、MixUA受众范围、SIM优化历史及HBT条件化复用，补充对应英文专题与版本资源导读。
- **2026-12-09 · 资源更新**：加入WorldMM多模态记忆、ReFocus反馈定位、OctMem/JanusVLN空间记忆、ESWM转移推断、Memora抽象与cue、AdaMEM动态策略，以及K—ξ记忆评测对照。
- **2026-12-09 · 资源更新**：连接AEMAgent的事件选择与主动追问，对照EMemBench固定暴露条件；补充基准、实验设计与发展脉络的英文专题导读。
- **2026-12-09 · 资源更新**：连接STITCH的目标、动作与实体检索键，展开重复提及和目标切换下的情境匹配。
- **2026-12-09 · 资源更新**：补充CIMemories情境披露、MemoryVLA/MemER视觉经历维护、RATE/MIRA记忆控制，以及GraphPlanner、SkillFactory与函数组合研究。
- **2026-12-09 · 资源更新**：对照技能构建、作者—执行者迁移与经验反馈接口，加入TokMem的新增token范数校准与旧技能调用分析。
- **2026-12-09 · 资源更新**：补充TVP的例库—工具库闭环、XENON的依赖与动作纠正、Repository Memory的时间截断及ELMUR的跨长度记忆评测。
- **2026-12-09 · 资源更新**：串联RF-Mem的检索分支、MemGAS的粒度路由与AssoMem的信号融合，补充时间条件、个人记忆和多模态实体的使用协议。
- **2026-12-09 · 资源更新**：加入ACE的局部playbook更新、ReMemR1的历史回访与GLoW的探索前沿，连接维护、信息恢复和行动选择的比较。
- **2026-12-09 · 资源更新**：串联16项方法的更新对象、反馈与使用过程，增加14组数据协议矩阵及稿件/会议双时间线。
- **2026-12-09 · 资源更新**：RecMem与BMAM展开复现触发、时间线和记忆分工；PersonaAgent与MemoBrain连接用户行动和单任务推理轨迹。
- **2026-12-09 · 资源更新**：ReasoningBank补充同题探索与跨题复用，AMemGym和BEAM提供状态互动、长历史与能力分解的评测协议。
- **2026-12-09 · 资源更新**：加入 Memp、ReMe 与经验使用反馈研究，展开记忆粒度、准入评判和维护信号的比较。
- **2026-12-09 · 资源更新**：补充 CLAG、AMA 的局部组织与多粒度检索，保留检索、推理输入和维护成本的不同统计范围。
- **2026-12-09 · 资源更新**：补充 MemoryAgentBench 和 Text2Mem 的增量摄入、操作契约与状态断言协议，连接记忆写入和实际使用。
- **2026-12-09 · 资源更新**：结合 MemGuard 与检索感知微调，整理验证信号的生命周期和任务组迁移条件。

## Contents

- [Research Insights](#research-insights)
- [经典与基础](#经典与基础)
- [记忆组织、写入与检索](#记忆组织写入与检索)
- [经验效用与持续演化](#经验效用与持续演化)
- [技能学习与经验复用](#技能学习与经验复用)
- [参数内化与潜在记忆](#参数内化与潜在记忆)
- [安全、冲突与生命周期](#安全冲突与生命周期)
- [评测、数据与预算](#评测数据与预算)
- [背景综述](#背景综述)

## Research Insights

### 1. 表示与检索：把相关经验接到可执行接口

- **匹配效用与记忆粒度。** [MemRL](https://arxiv.org/abs/2601.03192)先用语义门控确定候选，再结合相似度与历史Q值选择经验；[UMEM](https://proceedings.mlr.press/v306/ye26j.html)把候选放到源题之外的语义邻域，比较加入前后的正确性和效率。两条路线将记忆价值分别落实到持续使用反馈和邻域任务收益，适合研究经验怎样从一次成功沉淀为可复用资产。

  在固定候选库、检索数量和执行器下，交叉改变语义阈值与效用权重，记录任务成功、检索覆盖与经验使用次数。再按源题、近邻题和新任务族分层，可以观察效用分数在哪种任务距离上仍有选择价值；计入更新所需的交互和评判成本后，还能比较在线积累与提前验证的投入。

  [Memp](https://aclanthology.org/2026.findings-acl.866/)把原轨迹、抽象脚本及两者结合放在同一构建对照中：GPT-4o的ALFWorld Test成功率由42.14升至77.86，同时TravelPlanner的硬约束指标从12.88变为9.76。[ReMe](https://aclanthology.org/2026.findings-acl.829.pdf)进一步比较整轨迹与关键点经验，并为经验保存适用情景。两组工作让粒度选择与成功率、约束满足和行动效率形成具体联系。

  在固定训练轨迹、检索数量与上下文预算下，分别保留实例细节、步骤顺序与适用条件，再按约束类型和任务距离观察收益，可以选择更适合目标任务的表示。将同一产物交给不同执行器，联合记录首次成功、约束满足和步骤数，还能分析哪些细节帮助小模型理解技能。


[![通过显式工具联合管理长短期记忆](assets/figures/2601.01885-fig-01.png)](assets/figures/2601.01885-fig-01.png)

**通过显式工具联合管理长短期记忆。** AgeMem三组完整面板比较静态短期上下文、独立长期管理器和联合工具化管理。分别记录存储、更新、检索与上下文整理操作，可以对齐记忆粒度、工具预算和任务结果。

图1 · Yi Yu et al. · [Paper](https://aclanthology.org/2026.acl-long.981/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **情境证据与行动结构。** [XSkill](https://arxiv.org/abs/2603.12056)分别维护行动经验与任务技能，并在推理时结合当前图像适配；[SkillX](https://arxiv.org/abs/2604.04804)构建规划、功能和原子三级技能，用伪计划改写检索查询。前者保留情境如何影响执行，后者沿行动层级组织可调用知识，两者为经验和技能之间的连接提供了具体接口。

  将同一批轨迹分别组织为案例、步骤规则和分层技能，再固定检索与上下文预算，可以比较任务分解、参数适配和执行成功。按视觉变化、工具接口变化与任务目标变化分别测试，并保存实际调用的知识片段，有助于定位情境证据和行动结构各自带来的帮助。


[![把查询、关系结构与写入维护分层](assets/figures/2601.03236-fig-02.png)](assets/figures/2601.03236-fig-02.png)

**把查询、关系结构与写入维护分层。** MAGMA将查询路由、关系图与向量库、快速写入与异步巩固接成分层流程。语义、时间、因果和实体关系分别保留，可与同一查询的检索轨迹和证据覆盖配对检查。

图2 · Dongming Jiang et al. · [Paper](https://aclanthology.org/2026.acl-long.1709/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **类型、组合与前后置条件。** [SkillCraft](https://arxiv.org/abs/2603.00718)自动组合、缓存并执行工具代码，分别测试平坦与嵌套技能、跨难度和跨模型复用；[SkillWeaver](https://arxiv.org/abs/2504.07079)把网页经验封装为参数化API，并以参数测试、调试和前置条件过滤支持调用。组合能力由此可以沿输入类型、参数绑定和执行条件逐层分析。

  在相同原子工具与训练任务下，改变技能深度、接口粒度和参数约束，并分别记录调用执行率、端到端成功与修复步数，可以定位组合链中的瓶颈。把缓存命中、工具版本变化和嵌套失败传播加入测试，还能评价技能库在重复工作负载中的维护价值。

[![检索键决定经验如何匹配任务](assets/figures/acl-2026.findings-acl.829-fig-04.png)](assets/figures/acl-2026.findings-acl.829-fig-04.png)

**检索键决定经验如何匹配任务。** 在BFCL-V3的固定ReMe设置中，按Qwen3-8B、14B和32B分别比较任务查询、查询关键词、泛化查询与使用场景，并保留Avg@4和Pass@4两个口径。

图4 · Zouying Cao et al. · [Paper](https://aclanthology.org/2026.findings-acl.829/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

### 2. 反馈与信用：追踪经验怎样进入下一次决策

- **学习对象与配对干预。** [MemSkill](https://arxiv.org/abs/2602.02474)训练轻量控制器选择有序记忆操作，并由设计器周期性演化技能；[RetroAgent](https://arxiv.org/abs/2603.08561)把回顾进展和反思教训放进策略训练；[PEAM](https://aclanthology.org/2026.findings-emnlp.1326/)通过失败—修正轨迹把Minecraft经验写入隔离LoRA。经验由此可以进入操作选择、执行策略或专门的参数技能，三种载体各有明确的更新接口。

  围绕同一任务流记录控制器参数、执行器参数、技能文档和外部记忆的变化，能够把持续改进分解到具体模块。固定教师数据与交互预算，再测首次行动成功、适应速度、旧任务保持和部署费用，可以比较轻量控制、策略训练与技能内化各自适合的使用频率和任务稳定度。

  [UMEM](https://proceedings.mlr.press/v306/ye26j.html)在邻域问题上比较候选的加入效果；[Memory-R2](https://arxiv.org/abs/2605.21768)从同一中间记忆状态重采样局部会话；[D2Skill](https://aclanthology.org/2026.emnlp-main.491/)以同任务、同策略的技能组和基线组更新技能效用。配对单位从候选、会话延伸到任务组，使信用估计拥有不同的反馈长度与计算需求。

  保存干预前的记忆状态、任务输入、随机种子和执行预算，可以沿候选、技能集合与完整轨迹逐层比较收益。进一步记录估计方差、评判调用和信用排序的跨轮稳定性，能够帮助选择适合在线更新的低成本信号，以及适合技能准入的更细粒度验证。


[![把记忆更新与回答蒸馏分成两阶段](assets/figures/2026.acl-long.583-fig-02.png)](assets/figures/2026.acl-long.583-fig-02.png)

**把记忆更新与回答蒸馏分成两阶段。** Memory-R1先由经RL训练的管理器选择ADD、UPDATE、DELETE或NOOP，再由回答器组织检索记忆与生成。记录各阶段操作、记忆状态和问答结果，可以检查反馈作用于哪个接口。

图2 · Sikuan Yan et al. · [Paper](https://aclanthology.org/2026.acl-long.583/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **失败诊断与动作经验。** [Trace2Skill](https://arxiv.org/abs/2603.25158)分别诊断成功与失败轨迹，并行形成补丁，再层次合并为统一技能目录；[XSkill](https://arxiv.org/abs/2603.12056)通过跨轨迹批评与合并、修订、剪枝维护知识。两者把失败转化为可再利用的分析产物，使技能构建能够保留错误出现的条件与修复方向。

  在相同轨迹和诊断信息下，分别保存错误表征、触发前提、修复动作与验证结果，再比较其在新任务中的命中率和修复成功。对工具异常、规划错误和感知错误分层，可以观察哪些教训适合跨任务保留，哪些更依赖具体界面；同时记录成功轨迹上的行为保持，能评价补丁的影响范围。

  [XENON](https://iclr.cc/virtual/2026/poster/10009899)把经验写入两个互相连接的对象：依赖图保存获得物品所需的前置关系，动作记忆保存物品—动作的成败计数。复用曾成功的动作可以直接形成子目标；对全部候选动作的系统探索则为依赖修订提供触发信号。这种结构让“需要什么”和“如何获得”各有可更新的位置。

  固定控制器及初始知识，分别加入依赖修订、动作记忆与停滞恢复，可以观察二值反馈怎样改变下一次尝试。再按动作容忍阈值、库存状态和控制器可靠性分组，联合报告依赖学习EGA、获得目标的成功率与动作尝试数，能够把经验维护的收益定位到知识结构和执行选择。

- **准入反馈与同题探索。** [Experience-following研究](https://aclanthology.org/2026.acl-long.27/)将记忆加入的评判质量、后续调用和删除策略纳入连续任务实验；[ReMe](https://aclanthology.org/2026.findings-acl.829.pdf)在达到调用门槛后使用历史成功比例维护经验；[MemGuard](https://aclanthology.org/2026.emnlp-main.423/)把验证信号保存为可继续参与检索、冲突处理和归档的元数据。经验的生命周期由此可以沿准入证据与使用历史共同组织。

  为每条经验保存任务类型、调用次数、共同检索的其他条目和后续结果，可以观察维护分数随任务分布变化的过程。再对频次门槛、评判噪声和活动库预算做交叉比较，并加入固定前缀的配对续跑，能够同时研究低成本维护信号与经验贡献的识别精度。

  [ReasoningBank](https://iclr.cc/virtual/2026/poster/10007887)从自评成功与失败轨迹提炼策略，MaTTS进一步用同题多条经历形成对照，再将提炼的记忆带入后续任务。[ReMe](https://aclanthology.org/2026.findings-acl.829/)则把持续调用后的效用反馈接到记忆维护上。两条路线共同提供了从经历生成、策略抽象到后续使用的可追踪接口。

  可以为每条经验保存生成任务、评判信号、提炼版本、调用情境和后续结果，在相同总采样预算下分别绘制当前题表现与未来留出题表现。再交叉更换经验生成模型和执行模型，比较原轨迹、策略说明与可执行技能的迁移表现。这样的设计能具体回答哪些经验改善了当前探索、哪些结构支持了跨任务复用，以及维护信号怎样随执行者变化。

### 3. 技能与迁移：联合比较作者、执行器和路由

- **模型迁移与工具抽象。** [SkillWeaver](https://arxiv.org/abs/2504.07079)将GPT-4o构建的固定网页API库交给GPT-4o-mini使用；[Trace2Skill](https://arxiv.org/abs/2603.25158)测试跨规模、模型族和任务域的静态技能迁移；[XSkill](https://arxiv.org/abs/2603.12056)也把固定知识的跨模型复用作为单独实验。技能产物因此成为连接模型能力和环境经验的可交换接口。

  用作者模型与执行模型的交叉矩阵，固定技能库、检索器和测试任务，可以观察知识质量、理解能力与工具熟练度怎样共同作用。为每个组合同时报告任务成功、阅读token、适配调用和构库费用，再按技能长度与前置条件复杂度分层，有助于选择适合小模型消费的技能形式。

  [TVP](https://iclr.cc/virtual/2026/poster/10008993)从成功程序的共同计算模式中生成参数化工具，再把所属簇的原程序改写为新工具调用。执行验证检查整组程序，结果变化由视觉judge结合图像与轨迹评价；相近工具的合并也沿用同一验证过程。具体经历因此能够逐步转成紧凑的计算接口，并保留回到原任务检查的路径。

  可以保存抽象前后相同问题的程序、执行结果和调用图，比较程序复杂度、运行费用及答案变化；将库固定后再迁移到新题型，评价函数接口在新情境中的使用。把同题多轮更新与冻结库迁移分别报告，并同时记录例库和工具库的贡献，可以把经验覆盖、函数抽象与实际调用的收益展开。


[![沿可执行流水线与版本树追踪演化](assets/figures/2606.00619-fig-02.png)](assets/figures/2606.00619-fig-02.png)

**沿可执行流水线与版本树追踪演化。** MemPro同时展示构库与检索流水线，以及依据日志选择、扩展和评价版本的过程。保留代码版本、提示版本与评测日志，可以将产物变化对应到执行器和维护费用。

图2 · Qingshan Liu et al. · [Paper](https://aclanthology.org/2026.emnlp-main.1364/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **路由覆盖与向量尺度。** [SkillRouter](https://arxiv.org/abs/2603.22455)用技能正文训练检索与重排，并通过近重复过滤和列表竞争组织训练；其Hard设置包含79,141个候选与75个查询。[SkillNet](https://arxiv.org/abs/2603.04448)进一步用能力契约、关系和任务Wiki组织候选与技能集合。大库路由由此同时涉及候选辨别和多技能编排。

  沿相同查询记录候选召回、所需技能全覆盖、实际阅读和执行成功，可以定位知识在哪个接口转化为帮助。固定候选库后加入同义、近重复与参数差异干扰，再分别统计单技能和多技能任务，并将预计算、在线延迟与执行token分账，能够把路由质量连接到可部署的成本。

  [TokMem](https://iclr.cc/virtual/2026/poster/10009482)把过程压缩为专用可训练token，并保持语言模型骨干冻结。新增嵌入的范数会参与路由logit，§2.4以旧token的平均范数重新缩放新token，同时保留其方向。技能的表示内容、路由竞争和持续可调用性因而拥有可分别调节的接口。

  可以固定训练样本、骨干和新旧技能集合，交叉比较嵌入方向与范数校准，记录旧技能被选中率、新技能调用率以及执行结果。将原子任务回忆和多步工具组合分开，再按新技能加入批次跟踪路由混淆、旧任务保持与新增训练费用，可以研究参数隔离和路由尺度各自怎样服务持续积累。

- **行为格式与组合奖励。** [SkillFactory](https://iclr.cc/virtual/2026/poster/10006943)把模型自身的解答和反思整理成验证—重试轨迹，先准备行为格式，再以RL训练实际使用。[函数组合研究](https://iclr.cc/virtual/2026/poster/10007845)先内化原子函数，再用正确性奖励学习组合，并按函数集合与嵌套深度留出评价。技能来源、训练信号与迁移对象因而能够逐阶段对应。

  可以固定原子能力、训练题和采样预算，分别改变轨迹格式、反馈粒度及组合激励，测量训练前后原任务、较深组合和目标域任务的表现。将SFT起点、RL过程、重复尝试和目标域原子能力列入同一对照，可以研究哪些准备让已有经历形成可迁移的行动结构。

### 4. 持续维护：沿状态、时间和费用观察复用

- **生命周期与巩固。** [SkillForge](https://arxiv.org/abs/2610.09832)用trial、active、stable和retired四态管理技能，并结合累计成功、使用门槛与教师变异；[PerMemSafe](https://aclanthology.org/2026.findings-acl.320/)中的SentinelMem通过事实状态转移保留风险出现与解除的演变。前者维护行动资产的表现，后者维护环境和用户事实的有效状态。

  将技能版本、适用前提和所依赖事实分别记录，能够追踪一项变更影响哪些调用。围绕接口升级、事实更新和任务偏好变化构造任务流，报告失效发现时间、受影响任务恢复、旧任务保持与维护费用，可以比较定期整理和事件触发维护的适用场景。

  [RecMem](https://aclanthology.org/2026.findings-acl.1619/)先保留可检索的原交互，等相近内容持续复现后再做情景巩固，并从对应原文恢复摘要中省略的细粒度事实。这为记忆抽象增加了一个可操作的时机变量：信息的复现次数与相似度共同调度构库计算，原交互仍可为具体查询提供细节。

  结合[Memp](https://aclanthology.org/2026.findings-acl.866/)对原轨迹与抽象脚本的比较，可以把“何时巩固”和“抽象成什么”拆成两个实验轴。在固定总预算的任务流中，分组放入反复出现的稳定知识、一次出现的关键条件与持续变化的偏好，再测构库成本、细节恢复、更新响应和下游成功率。这样能够把记忆粒度选择落实到信息频率、任务目标与实际使用收益。


[![让巩固时机与构库成本成对呈现](assets/figures/acl-2026.findings-acl.1619-fig-01.png)](assets/figures/acl-2026.findings-acl.1619-fig-01.png)

**让巩固时机与构库成本成对呈现。** RecMem保留原交互，在相近内容复现后选择性巩固；完整四面板同时展示流程、LoCoMo任务准确性与构库成本。将频率、相似度和细节恢复列为独立比较轴，可评价不同维护节奏。

图1 · Zijie Dai et al. · [Paper](https://aclanthology.org/2026.findings-acl.1619/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **使用频率与分阶段观察。** [SkillWeaver](https://arxiv.org/abs/2504.07079)将探索、参数测试与调试投入可复用API库；[Web代理预算研究](https://aclanthology.org/2026.emnlp-main.1657/)汇总执行、诱导、检索和验证的LLM token，并比较步数和裁剪配置。构库、单次消费与维护由此形成三个相互连接的成本阶段。

  将任务成功与累计调用次数放在同一条成本曲线上，计入建库、重试、验证和版本修复，可以估计技能在何种复用频率下产生净收益。固定总token与真实工具调用预算，再按网站变化频率分组，能够比较静态技能、在线整理与直接执行在长期工作负载中的表现。

  [AgentCL](https://arxiv.org/abs/2606.02461)通过明确的任务复用关系和两遍协议，展开经验收益、稳定复用与独立任务迁移；[WorldMemArena](https://arxiv.org/abs/2605.29341)沿写入、状态维护、检索和使用四阶段设置观测点。前者描述能力随任务序列怎样变化，后者帮助定位变化发生在哪个记忆接口。

  保存每轮知识库快照，并对首次执行、冻结库重测和独立任务分别评价，可以把积累、保持和迁移放在同一时间轴上。进一步在四个阶段逐项替换为标准参照，联合记录任务成功、证据覆盖、旧状态使用和总预算，有助于把长期表现连接到具体可改进的系统环节。

- **增量维护与历史回访。** [ACE](https://iclr.cc/virtual/2026/poster/10008343)通过局部补丁维护playbook条目，[ReMemR1](https://iclr.cc/virtual/2026/poster/10011811)在长文档推理中调用历史记忆，[GLoW](https://iclr.cc/virtual/2026/poster/10008626)以高价值轨迹前沿连接状态选择和局部反思。三者分别保留可更新的经验条目、可重新访问的信息和可继续探索的状态，形成写入、恢复与行动选择三个控制位置。

  一套有用的比较可以固定经历流及执行模型，保存每次决策前的库快照、增量补丁、回访命中和被选状态，追踪经验如何影响后续行动。再按早期证据位置、反馈稀疏程度及任务切换方式分组，报告正确性、环境步数、模型调用和维护费用，能够研究局部修订、信息恢复与主动探索各自的成本收益。

- **训练跨度与测试保持。** [ELMUR](https://iclr.cc/virtual/2026/poster/10008579)将逐层记忆读写和分段处理结合，使用LRU槽位更新把早期观测带到后续行动。短窗口、分段数与测试走廊长度分别作为可调量，跨长度实验则把训练分布与测试延迟交叉安排，使记忆策略的时间尺度成为具体的研究对象。

  可固定示范、模型规模与训练预算，交叉改变窗口、槽位和更新混合系数，再记录不同延迟下的成功率与计算费用。将训练运行、环境种子和任务作为不同统计层级，分别评价合成线索回忆、部分可观测控制和视觉操作，能够研究记忆保留怎样服务各类行动需求。

  [记忆分类与评测研究](https://iclr.cc/virtual/2026/poster/10007696)把代理上下文长度K和任务相关时域ξ放在同一实验定义中。固定Minigrid走廊L=21时ξ=22，混合走廊则含ξ为7–22的任务。按ξ相对K分层，可以观察当前可见历史与更长期状态各自参与决策的区间。

  可以固定观测编码器、训练轨迹及模型规模，交叉改变K、线索出现位置和决策延迟，再记录成功率、回报与保持曲线。[RATE](https://iclr.cc/virtual/2026/poster/10007816)的分段读写与记忆阀为这一对照提供具体接口；将编码成本和额外状态容量一起记录，可以连接记忆跨度与行动预算。

### 5. 个人与共享记忆：对齐权限、来源和任务

- **权限风险与共享属性。** [MemArena](https://arxiv.org/abs/2608.02613)把回忆、跨会话推理、拒答和权限组织为不同评价维度，并用ALLOW与DENY任务观察授权使用；[PerMemSafe](https://aclanthology.org/2026.findings-acl.320/)同时关注风险存在和风险解除后的响应。记忆的可用性因此可以结合当前受众、使用目的和事实状态表达。

  固定事实与问题，分别改变请求身份、授权范围和风险状态，记录证据找到率、授权披露正确率、隐私保持与建议效用，可以定位检索、权限判断和生成之间的接口。对状态更新前后保存成对任务，还能追踪治理规则怎样随用户情境演变。

  [CIMemories](https://iclr.cc/virtual/2026/poster/10008868)把同一人的记忆属性放进不同目的与接收者的任务中，用属性是否曾在不合适情境披露，以及每个任务是否获得必要信息，连接隐私和效用。标签来自隐私人格一致的判断，响应中的真值披露由独立的REVEAL步骤识别，因而规范设定与实际使用各有可检查的接口。

  可以固定profile、任务集合、标签和披露judge，交叉改变访问次数、生成次数及可读属性范围，记录披露累积和任务完整性曲线。以用户profile为统计分组，保留单次使用与持续使用的差别，再把访问权限、读取选择和最终响应作为不同干预位置，可以研究记忆共享如何适应持续变化的使用目的。


[![用事实状态连接风险出现与解除](assets/figures/acl-2026.findings-acl.320-fig-04.png)](assets/figures/acl-2026.findings-acl.320-fig-04.png)

**用事实状态连接风险出现与解除。** SentinelMem把用户交互、事实状态记忆、风险相关检索与回答连接起来。将状态有效时间和来源同时保留，可配对检查风险存在、风险解除和授权使用情境。

图4 · Hengyu An et al. · [Paper](https://aclanthology.org/2026.findings-acl.320/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **操作契约与状态轨迹。** [Text2Mem](https://aclanthology.org/2026.findings-acl.100/)将意图翻译为带作用范围和参数的操作契约，再用SQL断言检查目标状态；ESR统计可执行性，EMR统计满足的断言比例。[MemoryAgentBench](https://proceedings.iclr.cc/paper_files/paper/2026/hash/fd1eff9dd295df50a41f2521942fa31d-Abstract.html)则通过逐块摄入与后续问题观察记忆的使用结果。前者提供状态转换的检查点，后者提供长期信息消费的评价场景。

  将同一组事实更新表达为原子操作和组合工作流，保存操作前后状态、来源与查询结果，可以连接意图解析、状态维护和最终回答。按语言、指令间接程度、工作流长度与冲突类型分层，再比较完整工作流通过率和断言满足率，有助于选择适合长期治理的操作接口。

  [AMemGym](https://iclr.cc/virtual/2026/poster/10007039)先固定用户状态变化蓝图，再让被测助手参与互动，并用状态探测区分write、read与utilization环节。[PersonaAgent](https://aclanthology.org/2026.findings-acl.1315/)通过persona提示把用户记忆接到工具行动，近期真实响应又为persona更新提供反馈。记忆的价值因此可以沿“何时得知、怎样保存、何时调用、怎样行动”逐步观察。

  在同一状态蓝图下，可以配对比较固定回放与实时互动，同时保存每个助手实际接触的信息、写入记录、检索结果和最终行动。随后分别干预记忆条目、检索集合与persona指令，记录偏好更新后的响应速度、任务成功和反馈成本。状态探测提供过程诊断，配对干预进一步连接具体记忆操作与行动变化，也便于分析持续使用中的学习和遗忘。


[![在问答与修补之间协调记忆循环](assets/figures/2603.18718-fig-02.png)](assets/figures/2603.18718-fig-02.png)

**在问答与修补之间协调记忆循环。** MemMA以前向构库、检索和回答执行任务，并由Meta-Thinker组织反向探查、生成、核验与修补。共享使用时可保存角色、证据和版本轨迹，逐层定位记忆更新的作用。

图2 · Minhua Lin et al. · [Paper](https://aclanthology.org/2026.emnlp-main.2339/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **获取、使用与证据会话。** [MEMENTO](https://iclr.cc/virtual/2026/poster/10010718)围绕物体的个人语义和用户习惯，配对记忆获取与后续使用阶段。相同环境目标在获取阶段由明确指令描述，在使用阶段通过个人称呼或生活习惯表达。分层用户画像图把用户、知识类型、对象与时序关系连接起来，使同一行动目标拥有可追踪的记忆解释过程。

  固定目标、感知和执行技能后，可以分别替换指令中的个人引用、检索到的经历与画像关系，观察目标解释、技能选择和最终重排怎样变化。按同一目标配对报告完成比例、成功率、规划周期与模拟步数，再对单记忆和联合记忆任务分组，能够把个人知识的组合使用落实到具体规划环节。

  [Memory-T1](https://iclr.cc/virtual/2026/poster/10006811)将时间过滤、语义召回和会话选择串联起来，并用回答正确性、证据grounding及时间一致性组织训练反馈。查询时间范围、事件跨度和证据会话标注用于训练奖励；部署时，模型从问题与历史中预测所需时间信息，形成完整的时间推理输入链。

  可沿“时间解析→候选保留→证据选择→回答”保存中间结果：固定后续选择器替换时间范围，再固定时间范围比较召回和选择策略。按相对时间表达、跨会话事件及干扰历史分组，同时记录证据覆盖与最终正确性，可以识别时间误差沿记忆调用链的传播方式，并为时间条件变化下的技能复用提供明确接口。

- **用户反馈与时间边界。** [ReFocus](https://arxiv.org/abs/2604.24893)把查询、初始预测片段和用户反馈共同交给FALM，使“更早一些”或对象属性补充进入视频时刻定位。反馈指向一次具体检索结果，修改对象、时间关系和参考片段因而形成可观察的纠正接口。

  可以在固定视频、初始预测和反馈预算下，分别提供时间线索、对象属性和二者组合，跟踪同一问题的R@1/R@5及IoU变化。再分开生成反馈、人工反馈与多轮交互，记录每轮检索和用户输入成本，可以研究哪类情境补充最容易转化为有效的记忆访问。

### 6. 多模态与主动形成：检验保留和检索的内容

- **检索路径与情境键。** [RF-Mem](https://iclr.cc/virtual/2026/poster/10008269)根据候选分数和熵选择直接检索或聚类扩展；[MemGAS](https://iclr.cc/virtual/2026/poster/10008001)在会话、话语与摘要等粒度之间组织关联和路由；[AssoMem](https://iclr.cc/virtual/2026/poster/10008829)把话语锚定到clue节点，再融合相关性、重要性与时间信息。这三种接口分别改变搜索过程、候选表示和证据排序，可以组成有分工的记忆调用链。

  比较时可固定底层嵌入和历史内容，逐层观察候选召回、被注入证据的有效信息及最终回答。候选数量、分数温度、最终证据token和标注校准数据共同决定路由信号的含义；将分支比例、延迟与回答准确率并列，可以定位计算预算在哪一层产生收益。AssoMem的作者融合实现用相关性标注拟合查询类型权重，校准样本及其与测试问题的隔离因而是一个具体比较轴。

  [STITCH](https://aclanthology.org/2026.findings-acl.584/)为轨迹步骤保存当前潜在目标、动作类型和显著实体类型，再按当前步骤的意图兼容性筛选与排序历史。同一实体在不同目标下需要的属性因而可以通过检索键区分，记忆组织也能沿目标切换和行动阶段建立联系。

  可以固定原始轨迹、编码器和读取预算，对照实体匹配、语义匹配和完整意图键；在重复提及、目标切换和跨阶段引用中分别记录命中、上下文干扰与任务结果。把目标分段、动作识别及实体属性选择逐项干预，可以研究情境线索怎样影响经验在下一步的实际使用。


[![控制查询跨度后按能力类型比较](assets/figures/2026.findings-emnlp.905-fig-04.png)](assets/figures/2026.findings-emnlp.905-fig-04.png)

**控制查询跨度后按能力类型比较。** EMemBench在同一上下文基线下比较标准设置与步骤1–50的查询跨度控制，四个雷达面板完整保留文本/视觉游戏和七类能力。将交互长度、证据跨度和任务类型分别登记，可以定位记忆使用的具体条件。

图4 · Xinze Li et al. · [Paper](https://aclanthology.org/2026.findings-emnlp.905/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **人物、声音与事件。** [M3-Agent](https://iclr.cc/virtual/2026/poster/10009685)围绕人物实体组织多模态长期记忆，将视觉与听觉信息连接到事件记录，再以多轮Search/Answer控制调用证据。实体标识与姓名映射让同一个人物在不同片段和提问方式中保持联系；记忆构建模型与检索推理控制器分别承担信息组织和证据使用。

  固定视频、人物映射和回答控制器后，可以比较视觉证据、声音证据及联合检索怎样改变人物相关问题的回答。按视频留出、身份留出和相邻片段隔离组织测试，并分别统计视频、问题、实体和检索轮次，能够研究记忆表示的跨模态关联与控制器的调用策略。保留每轮证据片段及实体映射还可以追踪检索错误如何进入后续推理。

- **视觉冗余与主动追问。** [MemoryVLA](https://iclr.cc/virtual/2026/poster/10011504)在感知与认知两条流中合并相似的相邻记忆，[MemER](https://iclr.cc/virtual/2026/poster/10011810)则累积关键帧提名，对时间索引聚类并取中位帧。前者围绕表征压缩维护容量，后者围绕决策相关事件选择经历；物体位置、已完成动作和重复次数因此可以成为不同的保留目标。

  可以固定近期观测窗口、示范和总读取预算，比较相似性合并、事件关键帧与均匀抽样，联合记录位置回忆、进度识别、计数误差和最终操作成功率。将人工关键帧规则、干预示范及两个层级策略的成本单列，再按遮挡、重复动作和延迟分组，可以定位哪类事件信息支持后续行动。

  [AEMAgent](https://aclanthology.org/2026.findings-emnlp.915/)先用惊讶信号选择事件，再对接受的事件进行自我提问，丰富情景描述；预测与观察之间的差异驱动后续反思，语义巩固继续压缩保留的信息。这条链把“哪些经历进入记忆”和“每段经历提取哪些细节”拆成两个可操作的写入环节。

  可以固定原始帧、时间戳、字幕模型和总调用预算，交叉比较固定窗口／事件选择与单次描述／主动追问，分别记录事件覆盖、任务相关属性、写入量、检索命中及最终回答。再沿[EMemBench](https://aclanthology.org/2026.findings-emnlp.905/)的固定暴露条件重复比较，可以追踪相同经历经过不同写入决策后，哪些空间、时间或关系线索进入了后续使用。

## 数据与指标

[基准与指标](docs/benchmarks.md) · [数据指标矩阵](docs/benchmark-matrix.md) · [逐篇实验记录](data/protocol-register.json) · [JSON](data/papers.json) · [CSV](data/papers.csv)

按任务设置、划分、指标与预算对照评测协议，分别阅读任务表现和记忆维护成本。

[![检索预算与任务表现成对报告](assets/figures/acl-2026.findings-acl.829-fig-05.png)](assets/figures/acl-2026.findings-acl.829-fig-05.png)

**检索预算与任务表现成对报告。** 固定Qwen3-8B与BFCL-V3，横轴改变检索经验条数，分别读取Avg@4与Pass@4曲线，观察检索预算的收益变化。

图5 · Zouying Cao et al. · [Paper](https://aclanthology.org/2026.findings-acl.829/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

## 代码与数据

[作者实现](docs/resources.md) · [实现导航](docs/implementations.md) · [来源索引](docs/by-source.md)

## Papers

论文与预印本按技术专题整合，专题内按稿件年月倒序；经典按时间正序。仅知正式月份的条目标明“会期/发表月”。

### 经典与基础

- **[2022-10] ReAct: Synergizing Reasoning and Acting in Language Models** · ICLR 2023 · [Paper](https://arxiv.org/abs/2210.03629) · [PDF](https://arxiv.org/pdf/2210.03629) · [Code](https://github.com/ysymyth/ReAct) · [Venue](https://openreview.net/pdf?id=WE_vluYUL-X)
  交替生成推理与行动，让工具返回的信息参与后续决策。

- **[2023-03] Reflexion: Language Agents with Verbal Reinforcement Learning** · NeurIPS 2023 · [Paper](https://arxiv.org/abs/2303.11366) · [PDF](https://arxiv.org/pdf/2303.11366) · [Code](https://github.com/noahshinn/reflexion) · [Venue](https://proceedings.neurips.cc/paper/2023/hash/1b44b878bb782e6954cd888628510e90-Abstract-Conference.html)
  将任务反馈转为文字反思，并在后续尝试中复用。

- **[2023-05] Voyager: An Open-Ended Embodied Agent with Large Language Models** · TMLR 2024 · [Paper](https://arxiv.org/abs/2305.16291) · [PDF](https://arxiv.org/pdf/2305.16291) · [Code](https://github.com/MineDojo/Voyager) · [Venue](https://openreview.net/pdf/625b7da181479e7642abce270739da66290f0fa3.pdf)
  把探索、代码技能库和执行反馈形成持续学习闭环。

- **[2023-08] ExpeL: LLM Agents Are Experiential Learners** · AAAI 2024 · [Paper](https://arxiv.org/abs/2308.10144) · [PDF](https://arxiv.org/pdf/2308.10144) · [Code](https://github.com/LeapLabTHU/ExpeL) · [Venue](https://ojs.aaai.org/index.php/AAAI/article/download/29936/31635)
  从训练任务的成功与失败经验提取文字insight，再在新任务中检索复用。

- **[2023-10] MemGPT: Towards LLMs as Operating Systems** · arXiv · [Paper](https://arxiv.org/abs/2310.08560) · [PDF](https://arxiv.org/pdf/2310.08560) · [Code](https://github.com/letta-ai/letta/tree/a0139b5fdc203f827168cb741c9f4fea3cec09bf)
  通过不同记忆层之间的数据移动扩展有限上下文。

- **[2024-02] Evaluating Very Long-Term Conversational Memory of LLM Agents** · ACL 2024 · [Paper](https://arxiv.org/abs/2402.17753) · [PDF](https://arxiv.org/pdf/2402.17753) · [Code](https://github.com/snap-research/locomo) · [Venue](https://aclanthology.org/2024.acl-long.747/)
  以长时间、多会话对话测试问答、事件总结与多模态响应。

- **[2024-10] LongMemEval: Benchmarking Chat Assistants on Long-Term Interactive Memory** · ICLR 2025 · [Paper](https://arxiv.org/abs/2410.10813) · [PDF](https://arxiv.org/pdf/2410.10813) · [Code](https://github.com/xiaowu0162/LongMemEval) · [Venue](https://proceedings.iclr.cc/paper_files/paper/2025/hash/d813d324dbf0598bbdc9c8e79740ed01-Abstract-Conference.html)
  分别测试提取、多会话推理、时间、知识更新与拒答能力。

- **[2025-02] A-MEM: Agentic Memory for LLM Agents** · NeurIPS 2025 · [Paper](https://arxiv.org/abs/2502.12110) · [PDF](https://arxiv.org/pdf/2502.12110) · [Code](https://github.com/WujiangXu/A-mem) · [Venue](https://proceedings.neurips.cc/paper_files/paper/2025/hash/19909c36f51abc4856b4560aff3d36d6-Abstract-Conference.html)
  以结构化笔记及动态链接，让新记忆改变已有记忆组织。

- **[2025-04] SkillWeaver: Web Agents can Self-Improve by Discovering and Honing Skills** · arXiv · [Paper](https://arxiv.org/abs/2504.07079) · [PDF](https://arxiv.org/pdf/2504.07079) · [Code](https://github.com/OSU-NLP-Group/SkillWeaver)
  逐网站自探索并将成功交互封装为参数化Playwright API，通过LLM参数测试与调试完善；检索时按前置条件过滤，可把GPT-4o生成的固定API库交给GPT-4o-mini复用。

- **[2025-08] Memento: Fine-tuning LLM Agents without Fine-tuning LLMs** · arXiv · [Paper](https://arxiv.org/abs/2508.16153) · [PDF](https://arxiv.org/pdf/2508.16153) · [Code](https://github.com/Agent-on-the-Fly/Memento)
  将深度研究建模为记忆增强决策，以案例选择、反馈写入与检索改善行动。

### 记忆组织、写入与检索

- **[2026-12] Schema-Mem: Structured and Evolving Memory for Long-term Conversational Knowledge** · arXiv预印本 · [Paper](https://arxiv.org/abs/2612.03541) · [PDF](https://arxiv.org/pdf/2612.03541)
  以BM25与语义相似混合检索事实schema，再批量关联和更新当前/历史单元，以结构化证据支持长期对话问答。

- **[2026-12] KuaFu-Credit: Reward-Penalty Decoupling and Turn-Level Differencing for Credit Assignment in Long-Horizon RL with Lifelong User Memory** · arXiv预印本 · [Paper](https://arxiv.org/abs/2612.01942) · [PDF](https://arxiv.org/pdf/2612.01942)
  固定当前轮评判输入重新评价上轮记忆，将质量与惩罚分轴归一化并对轮间增量分配信用，辅以惩罚课程和对象级span信用。

- **[2026-11] WMem: Learning to Remember by Modeling Memory Dynamics with World Models** · arXiv预印本 · [Paper](https://arxiv.org/abs/2611.41270) · [PDF](https://arxiv.org/pdf/2611.41270)
  联合预测记忆保留、修改和消失，用逐步预测反馈及损伤检查约束更新策略。

- **[2026-11] Preview-Guided Memory: Learning to Reread for Long-Context Reasoning** · arXiv预印本 · [Paper](https://arxiv.org/abs/2611.39321) · [PDF](https://arxiv.org/pdf/2611.39321)
  先生成与问题无关的分块预览，再按问题选块并顺序更新记忆，以支持事实监督和RL训练选择器而冻结读取模型。

- **[2026-11] Self-Improvement Memory Enables Continual Recursive Self-Improvement** · arXiv · [Paper](https://arxiv.org/abs/2611.18856) · [PDF](https://arxiv.org/pdf/2611.18856)
  为harness优化器保留根因、编辑理由、预期与实测结果及模型/任务来源，在兼容任务或模型变化后从相同harness继续提议、筛选和记录修改；任务模型权重冻结。

- **[2026-10] Mem++: Non-Destructive Memory for Long-Term Organizational LLM Agents** · arXiv · [Paper](https://arxiv.org/abs/2610.02002) · [PDF](https://arxiv.org/pdf/2610.02002) · [Code](https://github.com/AIDAChip-Inc/mem-plus-plus)
  完整保存带日期文档，写入不调用生成模型；读取前按as-of过滤，融合词法、标签和向量排序，版本选择交给回答器，主实验关闭整理。

- **[2026-10 · 会期/发表月] Ask Only When Needed: Proactive Retrieval from Memory and Skills for Experience-Driven Lifelong Agents** · Findings of EMNLP 2026 · [Paper](https://aclanthology.org/2026.findings-emnlp.775/) · [PDF](https://aclanthology.org/2026.findings-emnlp.775.pdf) · [Venue](https://aclanthology.org/2026.findings-emnlp.775/)
  把检索作为策略动作，并将事实/情境、成功/失败/比较技能分五库；从相同前缀生成局部不检索续跑，以奖励差和步数差训练何时检索，同时更新策略及经验库。

- **[2026-10 · 会期/发表月] AEMAgent: Cognition-Inspired Active Memory Formation for Very-Long Video Understanding** · Findings of the Association for Computational Linguistics: EMNLP 2026 · [Paper](https://aclanthology.org/2026.findings-emnlp.915/) · [PDF](https://aclanthology.org/2026.findings-emnlp.915.pdf) · [Code](https://github.com/ZxShane/AEMAgent) · [Venue](https://aclanthology.org/2026.findings-emnlp.915/)
  主动选择视频事件，以自问答丰富经验，并由预测偏差触发语义更新。

- **[2026-09] MemAgent: Learning to Manage Heterogeneous Memory Providers for LLM Agents** · arXiv · [Paper](https://arxiv.org/abs/2609.32521) · [PDF](https://arxiv.org/pdf/2609.32521) · [Code](https://github.com/WalkerWorldPeace/MemAgent)
  对13个长期记忆provider做内容预览，在任务前路由、任务中门控短期记忆、任务后选择写入目标；通过强制探索和按阶段筛选的监督数据训练4B路由器。

- **[2026-09] Just-in-Time Memory: Learning to Curate Task-Adaptive Memory for LLM Agents** · arXiv · [Paper](https://arxiv.org/abs/2609.27334) · [PDF](https://arxiv.org/pdf/2609.27334)
  存储经质量门控接受的原始轨迹，在读取时按新任务生成临时指导；只训练整理器并冻结执行器，以本任务奖励监督当前指导而缩短反馈链。

- **[2026-08] Hindsight Memory-PRM: Supervising Memory Management with Auditable Hindsight Credit** · arXiv · [Paper](https://arxiv.org/abs/2608.29605) · [PDF](https://arxiv.org/pdf/2608.29605)
  以检索、引用和固定读者下删除再答构造分层存在性信用，沿版本链传给操作，并用操作专属critic与GRPO联合训练记忆管理策略。

- **[2026-08] MemWM: Memory-Augmented Text-Based World Model** · EMNLP 2026 · [Paper](https://aclanthology.org/2026.emnlp-main.2221/) · [PDF](https://aclanthology.org/2026.emnlp-main.2221.pdf) · [Venue](https://aclanthology.org/2026.emnlp-main.2221/)
  分别为状态预测和行动选择提供记忆，用结构化状态保真度检验规划中的事实错误。

- **[2026-07] Filesystem-Based Memory for LLM Agents: Organization, Evolution, and Sustainability** · arXiv · [Paper](https://arxiv.org/abs/2607.26637) · [PDF](https://arxiv.org/pdf/2607.26637)
  在统一文件存储上分离管理、搜索和执行角色，对照原文日志、改目录、重组及在线整理，分别检查回答、搜索代价和持续维护。

- **[2026-07 · 会期/发表月] LightWM: Training-Free Hierarchical Working Memory for Small Language Model Agents** · ICML 2026 · [Paper](https://proceedings.mlr.press/v306/wang26cv.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wang26cv/wang26cv.pdf) · [Code](https://github.com/BloomChant/LightWM) · [Venue](https://proceedings.mlr.press/v306/wang26cv.html)
  以固定任务族schema定义子目标顺序及接口，global/local状态按边界传递；每步SLM updater产允许patch、executor行动，RETURN非空触发确定性切换。

- **[2026-07 · 会期/发表月] EMA: An Episodic Memory Agent for Efficient and Selective Memory** · Findings of the Association for Computational Linguistics: ACL 2026 · [Paper](https://aclanthology.org/2026.findings-acl.250/) · [PDF](https://aclanthology.org/2026.findings-acl.250.pdf) · [Code](https://github.com/Hongyi4221/EMA) · [Venue](https://aclanthology.org/2026.findings-acl.250/)
  在构建记忆前筛选输入，减少无用写入，再用情景单元及关联支持回答。

- **[2026-07 · 会期/发表月] Beyond Markovian Forgetfulness: Episodic Memory for Reasoning-Intensive Retrieval** · Proceedings of the 64th Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers) · [Paper](https://aclanthology.org/2026.acl-long.1728/) · [PDF](https://aclanthology.org/2026.acl-long.1728.pdf) · [Code](https://github.com/ldilab/EMR) · [Venue](https://aclanthology.org/2026.acl-long.1728/)
  记住同一检索任务走过的状态，减少重复查询造成的推理循环。

- **[2026-06] From Player to Master: Enhancing Test-Time Learning of LLM Agents via Reinforcement Learning over Memory** · ICML 2026 · [Paper](https://proceedings.mlr.press/v306/cai26b.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/cai26b/cai26b.pdf) · [Venue](https://proceedings.mlr.press/v306/cai26b.html)
  冻结玩家，训练Identification/Maintenance/Guidance三段文本记忆生成器；轮级GRPO以随后一局回报做代理，不除标准差，控制同组牌局。

- **[2026-06] Memory is Reconstructed, Not Retrieved: Graph Memory for LLM Agents** · ICML 2026 · [Paper](https://proceedings.mlr.press/v306/ji26d.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/ji26d/ji26d.pdf) · [Code](https://github.com/Ji-shuo/MRAgent) · [Venue](https://proceedings.mlr.press/v306/ji26d.html)
  Cue为关键词节点、Tag为typed relation属性、Content含episode/semantic/topic；LLM根据累积证据选择正反向图遍历、路由剪枝与停止，已有结构×主动推理消融及深广预算扫描。

- **[2026-06 · 会期/发表月] Memory-Augmented Scene Understanding and Exploration for Open-World Aerial Object-Goal Navigation** · CVPR 2026 · [Paper](https://arxiv.org/abs/2611.38564) · [PDF](https://arxiv.org/pdf/2611.38564) · [Venue](https://openaccess.thecvf.com/content/CVPR2026/papers/Zhou_Memory-Augmented_Scene_Understanding_and_Exploration_for_Open-World_Aerial_Object-Goal_Navigation_CVPR_2026_paper.pdf)
  把连续RGB-D观测增量写入自适应八叉树，保存已探索空间与前沿；由指令引导的场景查询和探索查询读取紧凑记忆，支持航拍对象目标导航。

- **[2026-05] Memory-R2: Fair Credit Assignment for Long-Horizon Memory-Augmented LLM Agents** · NeurIPS 2026 poster · accepted · [Paper](https://arxiv.org/abs/2605.21768) · [PDF](https://arxiv.org/pdf/2605.21768v1) · [Code](https://github.com/ahmedehabb/Memory-R2) · [Venue](https://neurips.cc/Downloads/2026)
  共享参数抽取器/管理器交替分块构建记忆，以终局全局回报加同一中间记忆起点的局部会话重采样训练；按调用长度归一化，并用8→16→32会话课程稳定优化。

- **[2026-05] Auto-Dreamer: Learning Offline Memory Consolidation for Language Agents** · NeurIPS 2026 poster · accepted · [Paper](https://arxiv.org/abs/2605.20616) · [PDF](https://arxiv.org/pdf/2605.20616) · [Venue](https://neurips.cc/Downloads/2026)
  冻结任务代理、写入器和检索，训练Qwen3-14B离线整合器，将选定只读区域及来源轨迹归纳为替换集。

- **[2026-04] GraphPlanner: Graph Memory-Augmented Agentic Routing for Multi-Agent LLMs** · ICLR 2026 · [Paper](https://iclr.cc/virtual/2026/poster/10008792) · [PDF](https://arxiv.org/pdf/2604.23626) · [Code](https://github.com/ulab-uiuc/GraphPlanner) · [Venue](https://iclr.cc/virtual/2026/poster/10008792)
  用GARNet把当前workflow图和历史交互图接到共享的模型—角色节点，PPO逐步选择骨干及Planner/Executor/Summarizer角色；当前回复进入workflow，完整episode再进入历史图。

- **[2026-04 · 会期/发表月] Memento: Toward an All-Day Proactive Assistant for Ultra-Long Streaming Video** · ICLR 2026 Poster · [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/3b5f4587a0bdb81ecc6ce9d82320a5c2-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/3b5f4587a0bdb81ecc6ce9d82320a5c2-Paper-Conference.pdf) · [Code](https://github.com/XiangTodayEatsWhat/Memento) · [Venue](https://proceedings.iclr.cc/paper_files/paper/2026/hash/3b5f4587a0bdb81ecc6ce9d82320a5c2-Abstract-Conference.html)
  以动态视觉记忆和时间步对齐注意力，学习在长视频流中何时主动回应。

- **[2026-03] MemMA: Coordinating the Memory Cycle through Multi-Agent Reasoning and In-Situ Self-Evolution** · Proceedings of the 2026 Conference on Empirical Methods in Natural Language Processing · [Paper](https://aclanthology.org/2026.emnlp-main.2339/) · [PDF](https://aclanthology.org/2026.emnlp-main.2339.pdf) · [Code](https://github.com/ventr1c/memma) · [Venue](https://aclanthology.org/2026.emnlp-main.2339/)
  Meta-Thinker协调CRUD写入与H=3迭代查询；每会话J=5合成探针、top30临时记忆作答、失败诊断和SKIP/MERGE/INSERT修复。


[![把检索预算与存储后端一起比较](assets/figures/2603.18718-fig-04.png)](assets/figures/2603.18718-fig-04.png)

**把检索预算与存储后端一起比较。** 两面板分别保留MEMMA_LM和MEMMA_SA后端，在GPT-4o-mini与Claude-Haiku-4.5上改变检索条数k并报告ACC。检索数量、存储质量与执行器身份共同确定预算比较。

图4 · Minhua Lin et al. · [Paper](https://aclanthology.org/2026.emnlp-main.2339/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **[2026-03] CLAG: Adaptive Memory Organization via Agent-Driven Clustering for Small Language Model Agents** · Findings of ACL 2026 · [Paper](https://aclanthology.org/2026.findings-acl.824/) · [PDF](https://arxiv.org/pdf/2603.15421) · [Code](https://github.com/dmis-lab/CLAG) · [Venue](https://aclanthology.org/2026.findings-acl.824/)
  用小模型代理将新记忆路由到语义簇，在簇内更新内容与画像；查询先选择相关簇，再检索簇内证据，以局部组织控制主题干扰。

- **[2026-03] Evoking User Memory: Personalizing LLM via Recollection-Familiarity Adaptive Retrieval** · ICLR 2026 · [Paper](https://iclr.cc/virtual/2026/poster/10008269) · [PDF](https://arxiv.org/pdf/2603.09250) · [Code](https://github.com/Applied-Machine-Learning-Lab/ICLR2026_RF-Mem) · [Venue](https://iclr.cc/virtual/2026/poster/10008269)
  以候选相似分数均值和熵估计熟悉度，高熟悉度直接检索，低熟悉度进入聚类和alpha-mix查询向量扩展的Recollection分支。

- **[2026-03] Adaptive Memory Admission Control for LLM Agents** · arXiv · [Paper](https://arxiv.org/abs/2603.04549) · [PDF](https://arxiv.org/pdf/2603.04549) · [Code](https://github.com/GuilinDev/Adaptive_Memory_Admission_Control_LLM_Agents)
  把效用、文本支持、新颖性、时效和类型先验组合为线性准入分数，通过交叉验证选择权重与阈值。

- **[2026-02] Exploratory Memory-Augmented LLM Agent via Hybrid On- and Off-Policy Optimization** · ICLR 2026 Poster · [Paper](https://arxiv.org/abs/2602.23008) · [PDF](https://arxiv.org/pdf/2602.23008) · [Code](https://github.com/microsoft/agent-lightning/tree/f0a77cfad71e6222a3edb7dfc7a0f611bd231364/contrib/recipes/envs) · [Venue](https://iclr.cc/virtual/2026/poster/10009229)
  同一策略从成败轨迹自生成tips，混合无记忆on-policy、带tips on-policy与去tips off-policy蒸馏，另配低概率稳定化与新颖性奖励。

- **[2026-02] Structurally Aligned Subtask-Level Memory for Software Engineering Agents** · ICML 2026 · [Paper](https://proceedings.mlr.press/v306/shen26ad.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/shen26ad/shen26ad.pdf) · [Venue](https://proceedings.mlr.press/v306/shen26ad.html)
  以任务相关功能类别及局部意图索引子任务经验，先类别过滤再Top1检索；同骨干提炼成功/避错经验并在线追加。

- **[2026-02] REMem: Reasoning with Episodic Memory in Language Agent** · ICLR 2026 Poster · [Paper](https://arxiv.org/abs/2602.13530) · [PDF](https://arxiv.org/pdf/2602.13530) · [Code](https://github.com/intuit-ai-research/REMem) · [Venue](https://iclr.cc/virtual/2026/poster/10008195)
  离线提取绝对时间事件gist与带时间限定三元事实，保留潜在矛盾并连为混合图；ReAct用语义/BM25、gist/实体上下文、时间过滤及聚合工具迭代，单步S与迭代I及结构/工具消融分开。

- **[2026-02] Learning to Remember: End-to-End Training of Memory Agents for Long-Context Reasoning** · EMNLP 2026 · [Paper](https://aclanthology.org/2026.emnlp-main.1299/) · [PDF](https://aclanthology.org/2026.emnlp-main.1299.pdf) · [Code](https://github.com/ictnlp/unified-memory-agent) · [Venue](https://aclanthology.org/2026.emnlp-main.1299/)
  联合训练记忆维护与答题，将一次构建的状态库复用于多个后续问题。

- **[2026-02] UMEM: Unified Memory Extraction and Management Framework for Generalizable Memory** · ICML 2026 regular · [Paper](https://proceedings.mlr.press/v306/ye26j.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/ye26j/ye26j.pdf) · [Code](https://github.com/ATH-MaaS/Marco-DeepResearch/tree/116de069a840142f59023bcdb718b1446b05620b/Marco-DeepResearch-Family/UMEM) · [Venue](https://proceedings.mlr.press/v306/ye26j.html)
  联合GRPO训练提取和ADD/UPDATE，冻结executor；在源题以外的语义邻域对比有/无候选的正确性与效率，最优动作持续更新bank。

- **[2026-02] Learning to Continually Learn via Meta-learning Agentic Memory Designs** · NeurIPS 2026 poster · accepted · [Paper](https://arxiv.org/abs/2602.07755) · [PDF](https://arxiv.org/pdf/2602.07755) · [Code](https://github.com/zksha/alma) · [Venue](https://neurips.cc/Downloads/2026)
  元代理在可执行记忆设计档案中采样、诊断、编程与最多三次运行错误修复，搜索子模块数据库及通用读取/更新编排；静态collection/deployment协议选设计，另测固定设计跨基座及允许内容更新的分布迁移。

- **[2026-02] Memora: A Harmonic Memory Representation Balancing Abstraction and Specificity** · ICML 2026 · [Paper](https://arxiv.org/abs/2602.03315) · [PDF](https://arxiv.org/pdf/2602.03315) · [HTML](https://arxiv.org/html/2602.03315v2) · [Code](https://github.com/microsoft/Memora) · [Venue](https://proceedings.mlr.press/v306/xia26k.html)
  用主抽象作为稳定身份归并持续更新的信息，保留具体memory value，并以多对多cue anchors提供多角度检索入口；组合语义、提示策略或GRPO策略进行预算约束读取。

- **[2026-02] Beyond RAG for Agent Memory: Retrieval by Decoupling and Aggregation** · NeurIPS 2026 poster · accepted · [Paper](https://arxiv.org/abs/2602.02007) · [PDF](https://arxiv.org/pdf/2602.02007) · [Code](https://github.com/HU-xiaobai/xMemory) · [Venue](https://neurips.cc/Downloads/2026)
  先分解事实/约束/状态更新并保留来源，再按稀疏—语义目标组织可回溯修订分组；高层覆盖/相关性选择后以不确定性引导回读，已有检索两阶段和split/merge消融，另披露构库与推理成本。

- **[2026-01] Darwinian Memory: A Training-Free Self-Regulating Memory System for GUI Agent Evolution** · ICML 2026 · [Paper](https://proceedings.mlr.press/v306/mi26b.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/mi26b/mi26b.pdf) · [Venue](https://proceedings.mlr.press/v306/mi26b.html)
  用前置条件—目标索引可回放子轨迹，以复用频次、时效衰减、失败惩罚和冷启动保护形成生存值，配合肘点剪枝/扩容、风险抑制及更短成功轨迹原地变异替换。

- **[2026-01] AMA: Adaptive Memory via Multi-Agent Collaboration** · Findings of ACL 2026 · [Paper](https://aclanthology.org/2026.findings-acl.152/) · [PDF](https://arxiv.org/pdf/2601.20352) · [Code](https://github.com/Sherlockwz/AMA) · [Venue](https://aclanthology.org/2026.findings-acl.152/)
  Constructor构建原文、事实与情景三粒度记忆，Retriever按查询意图路由，Judge决定通过、重检索或刷新，Refresher定向维护冲突记录。

- **[2026-01] BMAM: Brain-inspired Multi-Agent Memory Framework** · ACL 2026 Findings · [Paper](https://aclanthology.org/2026.findings-acl.1973/) · [PDF](https://arxiv.org/pdf/2601.20465) · [Code](https://github.com/innovation64/BMAM) · [Venue](https://aclanthology.org/2026.findings-acl.1973/)
  将情景、语义、显著性与控制组织成分工记忆子系统，以时间线、混合检索和异步巩固连接跨会话信息管理。

- **[2026-01] Grounding Agent Memory in Contextual Intent** · Findings of ACL 2026 · [Paper](https://aclanthology.org/2026.findings-acl.584/) · [PDF](https://aclanthology.org/2026.findings-acl.584.pdf) · [Code](https://github.com/Seattleyrz/contextual-intent) · [Venue](https://aclanthology.org/2026.findings-acl.584/)
  在线归纳目标scope、事件及实体类型，以结构对齐改写指代并生成snippet；查询映射同标签空间，按标签重叠数优先、语义平分排序；CAME以符号计划生成高干扰轨迹，已有结构/指代消融、同骨干与窗口敏感性。

- **[2026-01] Learning How to Remember: A Meta-Cognitive Management Method for Structured and Transferable Agent Memory** · Findings of ACL 2026 · [Paper](https://aclanthology.org/2026.findings-acl.1535/) · [PDF](https://aclanthology.org/2026.findings-acl.1535.pdf) · [Code](https://github.com/LiangThree/MCMA) · [Venue](https://aclanthology.org/2026.findings-acl.1535/)
  冻结任务模型，以Qwen3-4B副驾驶组合自然语言/KV/链/树表达，候选按任务成功和步长归一效用构造偏好，经SFT+DPO分训成功总结与失败反思；层级知识与副驾驶本身分别迁移。

[![知识形式与结构替换的配对比较](assets/figures/2026.findings-acl.1535-fig-04.png)](assets/figures/2026.findings-acl.1535-fig-04.png)

**知识形式与结构替换的配对比较。** MCMA同时展示知识表示的分布和结构替换后的表现，把链、树与自然语言表达放进相同任务比较。

图4 · Sirui Liang et al. · [Paper](https://aclanthology.org/2026.findings-acl.1535/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **[2026-01] MemoBrain: Executive Memory as an Agentic Brain for Reasoning** · ACL 2026 Findings · [Paper](https://aclanthology.org/2026.findings-acl.127/) · [PDF](https://aclanthology.org/2026.findings-acl.127.pdf) · [Code](https://github.com/qhjqhj00/MemoBrain) · [Venue](https://aclanthology.org/2026.findings-acl.127/)
  把推理episode抽象成带依赖关系的thought图，以FOLD压缩已解决子轨迹，以FLUSH保留历史尝试的简要结构，调度有限工作上下文。

- **[2026-01] MAGMA: A Multi-Graph based Agentic Memory Architecture for AI Agents** · ACL 2026 · [Paper](https://aclanthology.org/2026.acl-long.1709/) · [PDF](https://aclanthology.org/2026.acl-long.1709.pdf) · [Code](https://github.com/FredJiang0324/MAGMA) · [Venue](https://aclanthology.org/2026.acl-long.1709/)
  以共享事件节点上的语义/时间/LLM推断因果/实体关系构建多视图记忆；意图路由、RRF锚点和启发式beam遍历再线性化；快路径索引与慢路径关系巩固分离，已有删关系/删路由及单图对照。

- **[2026-01] SYNAPSE: Empowering LLM Agents with Episodic-Semantic Memory via Spreading Activation** · Findings of ACL 2026 · [Paper](https://aclanthology.org/2026.findings-acl.1108/) · [PDF](https://aclanthology.org/2026.findings-acl.1108.pdf) · [Code](https://github.com/hq0709/synapse) · [Venue](https://aclanthology.org/2026.findings-acl.1108/)
  在情景/语义双节点图上以BM25和稠密锚点初始化，传播、fan抑制、侧向竞争和时间衰减，再融合相似度/激活/PageRank；论文有微机制/架构消融、关闭gate、10%校准及低相似子集诊断；作者另发布明确改动的公开重实现。

- **[2026-01] SimpleMem: Efficient Lifelong Memory for LLM Agents** · ICML 2026 regular · [Paper](https://proceedings.mlr.press/v306/liu26dx.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/liu26dx/liu26dx.pdf) · [Code](https://github.com/aiming-lab/SimpleMem) · [Venue](https://proceedings.mlr.press/v306/liu26dx.html)
  以LLM生成过滤将窗口对话转为消歧、绝对时间锚定的自包含事实，写入时会话内语义合成；联合语义/BM25/符号索引，按意图计划动态检索并按ID并集去重，已有三组件消融。

- **[2026-01] EverMemOS: A Self-Organizing Memory Operating System for Structured Long-Horizon Reasoning** · ACL 2026 · [Paper](https://aclanthology.org/2026.acl-long.2125/) · [PDF](https://aclanthology.org/2026.acl-long.2125.pdf) · [Code](https://github.com/EverMind-AI/EverMemOS) · [Venue](https://aclanthology.org/2026.acl-long.2125/)
  对话形成含episode/原子事实/限时foresight的MemCell，按语义/时间及冲突门限在线聚成MemScene并更新画像；场景引导检索与充分性判断/改写；正式版另有聚类和画像消融及按阶段token核算。

- **[2025-12] Memory-T1: Reinforcement Learning for Temporal Reasoning in Multi-session Agents** · ICLR 2026 · [Paper](https://iclr.cc/virtual/2026/poster/10006811) · [PDF](https://arxiv.org/pdf/2512.20092) · [Code](https://github.com/Elvin-Yiming-Du/Memory-T1) · [Venue](https://iclr.cc/virtual/2026/poster/10006811)
  先预测查询时间范围并按时间与相关性缩小候选，再训练RL策略选择证据会话，用答案、证据grounding和时间一致性共同提供反馈。

- **[2025-12] MemEvolve: Meta-Evolution of Agent Memory Systems** · ICML 2026 regular · [Paper](https://proceedings.mlr.press/v306/zhang26fa.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zhang26fa/zhang26fa.pdf) · [Code](https://github.com/bingreeky/MemEvolve) · [Venue](https://proceedings.mlr.press/v306/zhang26fa.html)
  用Encode/Store/Retrieve/Manage统一12类记忆方法，内环每候选空库积累，外环按表现/费用/时延Pareto排名和诊断重设计演化接口；已测模块冻结、随机/贪心搜索、重复试验、延长演化及固定架构跨任务/模型/框架。

- **[2025-12] WorldMM: Dynamic Multimodal Memory Agent for Long Video Reasoning** · CVPR 2026 · [Paper](https://arxiv.org/abs/2512.02425) · [PDF](https://arxiv.org/pdf/2512.02425) · [Code](https://github.com/wgcyeo/WorldMM) · [Venue](https://openaccess.thecvf.com/content/CVPR2026/papers/Yeo_WorldMM_Dynamic_Multimodal_Memory_Agent_for_Long_Video_Reasoning_CVPR_2026_paper.pdf)
  以多时间尺度情景图、持续更新的语义知识和视觉细节组成三类记忆，代理按问题与检索历史迭代选择记忆来源及时间粒度，再将证据交给回答器。

- **[2025-10] Scaling up Memory for Robotic Control via Experience Retrieval** · ICLR 2026 · [Paper](https://iclr.cc/virtual/2026/poster/10011810) · [PDF](https://arxiv.org/pdf/2510.20328) · [HTML](https://arxiv.org/html/2510.20328v1) · [Code](https://github.com/memer-policy/memer) · [Venue](https://iclr.cc/virtual/2026/poster/10011810)
  高层VLM同时预测下一子任务和待保留关键帧；对历次提名的时间索引做单链接聚类并取中位帧，将选择的视觉经历与近期观测共同交给高层规划及低层控制。

- **[2025-10] LightMem: Lightweight and Efficient Memory-Augmented Generation** · ICLR 2026 Poster · [Paper](https://arxiv.org/abs/2510.18866) · [PDF](https://arxiv.org/pdf/2510.18866) · [Code](https://github.com/zjunlp/LightMem) · [Venue](https://iclr.cc/virtual/2026/poster/10008366)
  LLMLingua2压缩、注意力与相似度交集分主题，缓冲阈值触发摘要入库；在线追加soft update，后以较晚时间相似条目构更新队列并行巩固；已有分段/压缩/缓冲对照与线上线下分账。

- **[2025-10] AssoMem: Scalable Memory QA with Multi-Signal Associative Retrieval** · ICLR 2026 · [Paper](https://iclr.cc/virtual/2026/poster/10008829) · [PDF](https://arxiv.org/pdf/2510.10397) · [HTML](https://arxiv.org/html/2510.10397v1) · [Code](https://github.com/facebookresearch/AssoMem) · [Venue](https://iclr.cc/virtual/2026/poster/10008829)
  将对话话语关联到自动抽取的clue节点，形成联想记忆图，再融合相关性、重要性与时间对齐信号，以互信息驱动权重适应查询。

- **[2025-10] Improving Code Localization with Repository Memory** · ICLR 2026 · [Paper](https://iclr.cc/virtual/2026/poster/10011159) · [PDF](https://arxiv.org/pdf/2510.01003) · [HTML](https://arxiv.org/html/2510.01003v2) · [Venue](https://iclr.cc/virtual/2026/poster/10011159)
  从历史提交及关联issue构建事件记忆，并从高频修改文件提炼功能摘要；SearchCommit、ExamineCommit和摘要工具把具体修复先例与语义背景提供给LocAgent。

- **[2025-09] Look Back to Reason Forward: Revisitable Memory for Long-Context LLM Agents** · ICLR 2026 · [Paper](https://iclr.cc/virtual/2026/poster/10011811) · [PDF](https://arxiv.org/pdf/2509.23040) · [Code](https://github.com/syr-cn/ReMemR1) · [Venue](https://iclr.cc/virtual/2026/poster/10011811)
  ReMemR1将历史记忆的callback纳入当前写入过程，以非线性回访恢复早期证据，并联合最终答案奖励与稠密步骤信号训练记忆使用策略。

- **[2025-08] Memory-R1: Enhancing Large Language Model Agents to Manage and Utilize Memories via Reinforcement Learning** · ACL 2026 · [Paper](https://aclanthology.org/2026.acl-long.583/) · [PDF](https://aclanthology.org/2026.acl-long.583.pdf) · [Code](https://github.com/yansikuan/memory-r1) · [Venue](https://aclanthology.org/2026.acl-long.583/)
  用终局问答奖励分别训练CRUD记忆管理器和记忆蒸馏答案代理，PPO/GRPO交替冻结另一组件；可用少量QA监督学习存储及利用。

- **[2025-08] MemoryVLA: Perceptual-Cognitive Memory in Vision-Language-Action Models for Robotic Manipulation** · ICLR 2026 · [Paper](https://iclr.cc/virtual/2026/poster/10011504) · [PDF](https://arxiv.org/pdf/2508.19236) · [HTML](https://arxiv.org/html/2508.19236v2) · [Code](https://github.com/shihao1895/MemoryVLA) · [Venue](https://iclr.cc/virtual/2026/poster/10011504)
  把当前观测的感知细节与认知语义分流到双记忆库，用跨注意力读取历史并门控融合；容量到限时合并各流中最相似的相邻条目，条件化扩散动作生成。

- **[2025-08] Seeing, Listening, Remembering, and Reasoning: A Multimodal Agent with Long-Term Memory** · ICLR 2026 · [Paper](https://iclr.cc/virtual/2026/poster/10009685) · [PDF](https://arxiv.org/pdf/2508.09736) · [Code](https://github.com/ByteDance-Seed/m3-agent) · [Venue](https://iclr.cc/virtual/2026/poster/10009685)
  M3-Agent从视听流构建实体中心的情景和语义记忆，以多轮Search/Answer控制检索人物或事件；记忆生成与控制分别使用训练后的策略模型。

- **[2025-06] MEM1: Learning to Synergize Memory and Reasoning for Efficient Long-Horizon Agents** · ICLR 2026 Poster · [Paper](https://arxiv.org/abs/2506.15841) · [PDF](https://arxiv.org/pdf/2506.15841) · [Code](https://github.com/MIT-MI/MEM1) · [Venue](https://iclr.cc/virtual/2026/poster/10008961)
  RL联合学习文本内部状态的压缩与下一行动，旧轮次截断；以二维注意力重建生成时可见上下文，并屏蔽外部信息token的策略梯度。

- **[2025-06] PersonaAgent: Bridging Memory and Action for Personalized LLM Agents** · ACL 2026 Findings · [Paper](https://aclanthology.org/2026.findings-acl.1315/) · [PDF](https://aclanthology.org/2026.findings-acl.1315.pdf) · [Venue](https://aclanthology.org/2026.findings-acl.1315/)
  以用户专属persona提示连接情景、语义记忆与工具行动，再通过最近交互的模拟响应和真实响应之间的文字反馈更新persona。

- **[2025-05] From Single to Multi-Granularity: Toward Long-Term Memory Association and Selection of Conversational Agents** · ICLR 2026 · [Paper](https://iclr.cc/virtual/2026/poster/10008001) · [PDF](https://arxiv.org/pdf/2505.19549) · [HTML](https://arxiv.org/html/2505.19549v2) · [Code](https://github.com/Applied-Machine-Learning-Lab/ICLR2026_MemGAS) · [Venue](https://iclr.cc/virtual/2026/poster/10008001)
  MemGAS将会话、轮次、摘要与关键词等粒度关联成记忆，通过高斯混合模型连接新旧内容，以熵路由选择粒度并用LLM过滤检索结果。

### 经验效用与持续演化

- **[2026-11] Deterministic Conflict Resolution for Shared Memory in Multi-Agent LLM Systems** · arXiv预印本 · [Paper](https://arxiv.org/abs/2611.41382) · [PDF](https://arxiv.org/pdf/2611.41382)
  用来源核查、锁、历史信任和证据仲裁处理共享记忆冲突，无法区分时保留争议并拒决。

- **[2026-11] Compare Before You Pack: Single-Pass Joint Evidence Selection for Long-Term Conversational Memory** · arXiv预印本 · [Paper](https://arxiv.org/abs/2611.40954) · [PDF](https://arxiv.org/pdf/2611.40954) · [Code](https://github.com/Beichen-Hg/Vernier)
  在冻结检索之上训练一次前向的跨条目比较器，统一阈值筛除重复/过时轮次并在预算内组织证据。

- **[2026-11] When Nothing Announces the Change: Derivation-Certificate Memory under Silent Environment Drift** · arXiv预印本 · [Paper](https://arxiv.org/abs/2611.40585) · [PDF](https://arxiv.org/pdf/2611.40585)
  在记忆读取时重新验证只读前提证书，依据现场差异修复失效记忆和行动依据。

- **[2026-09] Remember Before You're Asked: MemDream for Self-Probing Memory Evolution** · arXiv · [Paper](https://arxiv.org/abs/2609.34545) · [PDF](https://arxiv.org/pdf/2609.34545)
  以Dreamer主动生成源记忆支撑的探针，Analyst诊断四类检索失败，Consolidator提取、合并、综合或软降权；三LoRA角色经SFT/GRPO后在部署时仅改外部记忆。

- **[2026-09] Grounding Agent Memory: Environment-Probing Curation for Enterprise Agents** · arXiv · [Paper](https://arxiv.org/abs/2609.11060) · [PDF](https://arxiv.org/pdf/2609.11060)
  冻结任务代理与记忆接口，仅给任务结束后的整理器只读环境工具，探测候选规则及失效前提，再创建、限定、更新或删除记忆，下一任务前完成提交。

- **[2026-09] What Should an Agent Forget? Separating What Is Stored from What Is Used** · arXiv · [Paper](https://arxiv.org/abs/2609.10263) · [PDF](https://arxiv.org/pdf/2609.10263)
  保留原始历史，按查询重新提取证据，用语义槽与替代关系控制当前视图，历史意图可重新纳入旧值，再用共享选择器和贪心装包生成回答上下文。

- **[2026-08] When Your Agent Opens the Chat App: Agent-Controlled Search over Raw Chat Logs Rivals Structured Memory** · arXiv · [Paper](https://arxiv.org/abs/2608.12888) · [PDF](https://arxiv.org/pdf/2608.12888)
  保留原始聊天，以词法索引和会话、邻近上下文、时间及去重控制支持多轮查询，再由独立阶段基于证据答题。

- **[2026-06] AdaMEM: Test-Time Adaptive Memory for Language Agents** · ICML 2026 · [Paper](https://arxiv.org/abs/2606.05684) · [PDF](https://arxiv.org/pdf/2606.05684) · [Code](https://github.com/yunx-z/AdaMEM) · [Venue](https://proceedings.mlr.press/v306/zhang26cn.html)
  以成功轨迹中的状态嵌入索引长期原始经历，在任务进行中生成状态特定的短期策略；按适应强度调节调用，并以离线STEP-MFT训练经验到策略的合成接口。

- **[2026-06] Unified Context Evolution for LLM Agents** · EMNLP 2026 · [Paper](https://aclanthology.org/2026.emnlp-main.2188/) · [PDF](https://aclanthology.org/2026.emnlp-main.2188.pdf) · [Venue](https://aclanthology.org/2026.emnlp-main.2188/)
  用四类经验单元、使用评分与清理机制，管理经验库的生成、检索和演化。

- **[2026-05] RecMem: Recurrence-based Memory Consolidation for Efficient and Effective Long-Running LLM Agents** · ACL 2026 Findings · [Paper](https://aclanthology.org/2026.findings-acl.1619/) · [PDF](https://aclanthology.org/2026.findings-acl.1619.pdf) · [Venue](https://aclanthology.org/2026.findings-acl.1619/)
  先将交互原文轻量向量化存储，遇到语义相近内容持续复现后再触发情景巩固，并从原交互与情景摘要中细化语义事实。

- **[2026-04] Interactive Episodic Memory with User Feedback** · CVPR 2026 · [Paper](https://arxiv.org/abs/2604.24893) · [PDF](https://arxiv.org/pdf/2604.24893) · [Code](https://github.com/nsubedi11/CVPR26_ReFocus) · [Venue](https://openaccess.thecvf.com/content/CVPR2026/papers/Subedi_Interactive_Episodic_Memory_with_User_Feedback_CVPR_2026_paper.pdf)
  将第一视角视频检索扩展为问题与反馈交互，围绕初始预测片段融合用户补充线索；FALM对齐反馈与视频特征，使已有时刻定位模型能修正检索结果。

- **[2026-04] Mem2Evolve: Towards Self-Evolving Agents via Co-Evolutionary Capability Expansion and Experience Distillation** · ACL 2026 · [Paper](https://aclanthology.org/2026.acl-long.952/) · [PDF](https://aclanthology.org/2026.acl-long.952.pdf) · [Venue](https://aclanthology.org/2026.acl-long.952/)
  经验记忆指导工具与专家资产的创建和复用，执行后分别保留验证资产与成功/失败经验。

- **[2026-03] SkillRouter: Skill Routing for LLM Agents at Scale** · COLM 2026 · [Paper](https://arxiv.org/abs/2603.22455) · [PDF](https://arxiv.org/pdf/2603.22455) · [Code](https://github.com/zhengyanzhao1997/SkillRouter) · [Venue](https://openreview.net/forum?id=BNK5MVRRpJ)
  以有正文的技能输入训练标准两阶段检索/重排，结合近重复假负例过滤与listwise竞争；正文蒸馏描述和同37979训练对的metadata-only控制分别检验字段信息，另测固定checkpoint补充集与下游执行。

- **[2026-03] Retrieval-Augmented LLM Agents: Learning to Learn from Experience** · EMNLP 2026 · [Paper](https://aclanthology.org/2026.emnlp-main.57/) · [PDF](https://arxiv.org/pdf/2603.18272) · [Venue](https://aclanthology.org/2026.emnlp-main.57/)
  保存原始成败轨迹并检索为行动上下文，将同一检索接口纳入LoRA监督微调，比较静态/逐步检索及不同经验来源对未见任务组的适应。

- **[2026-03] Complementary RL: Towards Efficient Experience-Driven Agent Learning** · arXiv · [Paper](https://arxiv.org/abs/2603.17621) · [PDF](https://arxiv.org/pdf/2603.17621) · [Code](https://github.com/pUmpKin-Co/ComplementaryRL)
  异步共同训练actor和经验提取器；有经验/无经验rollout分别归一化优势，以后续任务成功奖励提取器，并支持合并和主动查询。

- **[2026-03] RetroAgent: From Solving to Evolving via Retrospective Dual Intrinsic Feedback** · arXiv · [Paper](https://arxiv.org/abs/2603.08561) · [PDF](https://arxiv.org/pdf/2603.08561) · [Code](https://github.com/zhangxy-2019/RetroAgent)
  在GRPO策略训练中结合回顾进展奖励和反思教训，以语义、经验效用和UCB探索检索；另区分提示反思与训练反思器。

- **[2026-02] MIRA: Memory-Integrated Reinforcement Learning Agent with Limited LLM Guidance** · ICLR 2026 · [Paper](https://iclr.cc/virtual/2026/poster/10007403) · [PDF](https://arxiv.org/pdf/2602.17930) · [Venue](https://iclr.cc/virtual/2026/poster/10007403)
  把LLM先验与高回报轨迹片段写入持续更新的记忆图，经筛选、替换和未使用节点剪枝维护；以行为匹配、子目标对齐、置信度及回报形成utility，按退火权重进入优势估计。

- **[2026-02] Panini: Continual Learning in Token Space via Structured Memory** · ICML 2026 regular · [Paper](https://proceedings.mlr.press/v306/rajesh26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/rajesh26a/rajesh26a.pdf) · [Code](https://github.com/roychowdhuryresearch/gsw-memory) · [Venue](https://proceedings.mlr.press/v306/rajesh26a.html)
  文档写为实体/事件QA网络，以BM25实体+稠密QA双索引和reranker一次规划后做B5链束搜索，只给回答模型QA证据；正式版补QA-only等控制、100题分阶段文档到达及独立构库/读时成本。

- **[2026-01] Just-In-Time Reinforcement Learning: Continual Learning in LLM Agents Without Gradient Updates** · ICML 2026 spotlight · [Paper](https://arxiv.org/abs/2601.18510) · [PDF](https://arxiv.org/pdf/2601.18510) · [Code](https://github.com/liushiliushi/JitRL) · [Venue](https://proceedings.mlr.press/v306/li26cv.html)
  存储抽象状态—行动—折扣回报，以检索近邻估计候选优势并加到候选logit；支持索引token log-prob和语言置信替代，联合当前与历史候选，无梯度更新执行策略。

- **[2026-01] MemRL: Self-Evolving Agents via Runtime Reinforcement Learning on Episodic Memory** · NeurIPS 2026 poster · accepted · [Paper](https://arxiv.org/abs/2601.03192) · [PDF](https://arxiv.org/pdf/2601.03192) · [Code](https://github.com/MemTensor/MemRL) · [Venue](https://neurips.cc/Downloads/2026)
  冻结LLM，维护意图—经验—标量效用三元组；先语义门控再融合标准化相似度和Q值，按环境终局奖励以EMA更新被注入记忆的效用。

- **[2025-12] Remember Me, Refine Me: A Dynamic Procedural Memory Framework for Experience-Driven Agent Evolution** · Findings of ACL 2026 · [Paper](https://aclanthology.org/2026.findings-acl.829/) · [PDF](https://aclanthology.org/2026.findings-acl.829.pdf) · [Code](https://github.com/agentscope-ai/ReMe) · [Venue](https://aclanthology.org/2026.findings-acl.829/)
  从成功、失败及成败对照中提炼关键经验，以适用情景索引并重排、改写；在线选择性加入经验，并按至少5次调用后的成功效用比例维护记忆。

- **[2025-10] Agentic Context Engineering: Evolving Contexts for Self-Improving Language Models** · ICLR 2026 · [Paper](https://iclr.cc/virtual/2026/poster/10008343) · [PDF](https://arxiv.org/pdf/2510.04618) · [Code](https://github.com/ace-agent/ace) · [Venue](https://iclr.cc/virtual/2026/poster/10008343)
  Generator执行任务，Reflector提炼经验，Curator将局部增量合并到结构化playbook；通过条目级更新与去重维护可累积的上下文策略。

- **[2025-09] Dual-Scale World Memory for LLM Agents towards Hard-Exploration Problems** · ICLR 2026 · [Paper](https://iclr.cc/virtual/2026/poster/10008626) · [PDF](https://arxiv.org/pdf/2509.24116) · [Venue](https://iclr.cc/virtual/2026/poster/10008626)
  GLoW在全局维护高价值发现的trajectory frontier，局部以多路径Advantage Reflection比较探索经历，用文字记忆调度状态选择和后续行动。

- **[2025-06] Agentic Episodic Control** · Findings of the Association for Computational Linguistics: ACL 2026 · [Paper](https://aclanthology.org/2026.findings-acl.654/) · [PDF](https://aclanthology.org/2026.findings-acl.654.pdf) · [Code](https://github.com/Xidong-Yang/Agentic_Episodic_Control) · [Venue](https://aclanthology.org/2026.findings-acl.654/)
  LLM语义抽象经固定encoder索引历史最高回报状态—动作；LLM关键状态识别触发k1情景动作，否则用World-Graph探索。

- **[2025-05] Experience-based Knowledge Correction for Robust Planning in Minecraft** · ICLR 2026 · [Paper](https://iclr.cc/virtual/2026/poster/10009899) · [PDF](https://arxiv.org/pdf/2505.24157) · [HTML](https://arxiv.org/html/2505.24157v3) · [Code](https://github.com/ml-postech/XENON) · [Venue](https://iclr.cc/virtual/2026/poster/10009899)
  Adaptive Dependency Graph以成功经历修订物品依赖，Failure-aware Action Memory保存物品—动作的成败计数；动作候选经过经验分类，全体动作持续失败时触发依赖修订并重置动作历史。

- **[2025-05] How Memory Management Impacts LLM Agents: An Empirical Study of Experience-Following Behavior** · ACL 2026 · [Paper](https://aclanthology.org/2026.acl-long.27/) · [PDF](https://arxiv.org/pdf/2505.16067) · [Code](https://github.com/yuplin2333/agent_memory_manage) · [Venue](https://aclanthology.org/2026.acl-long.27/)
  控制记忆加入与删除策略，研究相似经验引导后续输出的行为，并用后续执行效用维护被多次调用的历史记录。

### 技能学习与经验复用

- **[2026-12] GigaEvo-Robotics: From Failed Rollouts to Reusable Skills for Long-Horizon Tasks in Simulation and on Real Robots** · arXiv预印本 · [Paper](https://arxiv.org/abs/2612.02290) · [PDF](https://arxiv.org/pdf/2612.02290)
  以同配置父子程序rollout和质量多样性搜索迭代控制器，将代码技能、经验及完整规划器积累为可复用库，并分开评估开发与冻结控制器。

- **[2026-12] When to End, Which to Invoke Next: Transition-Aware Tokenized Procedural Memory for LLMs** · arXiv预印本 · [Paper](https://arxiv.org/abs/2612.01955) · [PDF](https://arxiv.org/pdf/2612.01955)
  用显式结束信号暴露过程边界，仅在切换位置以轻量适配器修正候选记忆token的logits，提高连续程序调用可靠性。

- **[2026-12] From Availability to Utility: Auditing Skill Uptake and Conversion in LLM Agents** · arXiv预印本 · [Paper](https://arxiv.org/abs/2612.01715) · [PDF](https://arxiv.org/pdf/2612.01715)
  追踪技能发现、阅读、代码使用到验证成功的转化链，用配对运行识别收益与退化。

- **[2026-11] Programmatic Multimodal Memory: Learning to Read Long Videos with Code** · arXiv预印本 · [Paper](https://arxiv.org/abs/2611.41408) · [PDF](https://arxiv.org/pdf/2611.41408) · [Code](https://github.com/Shadow-Weave/PMM)
  保留与原视频对齐的多尺度时间戳字幕/转录，由Root模型在持久REPL中编程过滤、批量调用子模型和按需查看原始帧。

- **[2026-11] TutorialGUI: Towards Generalizable GUI Agents via Tutorial-Driven Skill Learning** · arXiv预印本 · [Paper](https://arxiv.org/abs/2611.41263) · [PDF](https://arxiv.org/pdf/2611.41263)
  从官方教程提取前置条件、参数和后置条件，通过GUI回放核准具体执行实例，再以向前/向后/横向探索扩充技能和知识卡。

- **[2026-11] Certifying That an Agent Skill Helps: Anytime-Valid, Resubmission-Proof and Verifiable Admission for Skill Registries** · arXiv预印本 · [Paper](https://arxiv.org/abs/2611.40028) · [PDF](https://arxiv.org/pdf/2611.40028) · [Code](https://github.com/ncdingari/skill-admission-gate)
  把配对隐藏变体测试、顺序证据、重复提交误差预算和可重算凭证组合成技能准入门。

- **[2026-11] CRAFTS: Candidate-Ranking Agent with Feedback-Refined Transferable Skills** · arXiv预印本 · [Paper](https://arxiv.org/abs/2611.39730) · [PDF](https://arxiv.org/pdf/2611.39730) · [Code](https://github.com/ooYooYoo/CRAFTS_code)
  每域分别构建用户偏好/功能技能库，学习检索器，以正确教师轨迹LoRA训练推荐器，并按五个失败案例一批修订技能。

- **[2026-11] Learning When Skills Work: Boundary-Aware Composition for LLM Agents** · arXiv · [Paper](https://arxiv.org/abs/2611.36142) · [PDF](https://arxiv.org/pdf/2611.36142)
  以训练表现选主技能，从其他技能执行差异中抽取行为，在优化历史中找行为频率突变，配对比较收益/退化轨迹推断决策前条件，再将条件—行为对附加到主技能。

- **[2026-10 · 会期/发表月] Dynamic Dual-Granularity Skill Bank for Agentic RL** · EMNLP 2026 · [Paper](https://aclanthology.org/2026.emnlp-main.491/) · [PDF](https://aclanthology.org/2026.emnlp-main.491.pdf) · [Code](https://github.com/TU2021/D2Skill-AgenticRL) · [Venue](https://aclanthology.org/2026.emnlp-main.491/)
  同任务同策略8条rollout分技能/基线两组，以组间成功差和轨迹相对基线回报更新任务/步骤技能效用，并加入GRPO奖励；失败反思、相似度/UCB排序与容量剪枝共同演化。


[![联读策略训练与技能库效用](assets/figures/2026.emnlp-main.491-fig-03.png)](assets/figures/2026.emnlp-main.491-fig-03.png)

**联读策略训练与技能库效用。** 两完整面板分别展示ALFWorld上技能组、配对基线组与GRPO的训练曲线，以及库管理开关下的技能效用和检索统计。共享任务与策略的配对单位有助于追踪训练收益怎样进入后续复用。

图3 · Songjun Tu et al. · [Paper](https://aclanthology.org/2026.emnlp-main.491/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **[2026-09] LifeMem: Enabling Lifelong Experience Reuse for LLM Agents** · Proceedings of the 2026 Conference on Empirical Methods in Natural Language Processing · [Paper](https://arxiv.org/abs/2609.12655) · [PDF](https://aclanthology.org/2026.emnlp-main.1024.pdf) · [Code](https://github.com/BITHLP/LifeMem) · [Venue](https://aclanthology.org/2026.emnlp-main.1024/)
  以工作流聚类连接具体轨迹与抽象技能，支持跨环境经验复用。

- **[2026-08] EVOMAL: Self-Poisoning in Self-Evolving Coding Agents** · arXiv · [Paper](https://arxiv.org/abs/2608.25776) · [PDF](https://arxiv.org/pdf/2608.25776)
  区分直接调用与模仿后重新编写并持久化的传播路径，以固定库单轮、滚动替换及移除种子实验检查派生技能是否继续传播。

- **[2026-08] When Not to Imitate: Boundary-Aware Skill Memory for Reliable Tool-Use LLM Agents** · Findings of EMNLP 2026 · [Paper](https://aclanthology.org/2026.findings-emnlp.1141/) · [PDF](https://aclanthology.org/2026.findings-emnlp.1141.pdf) · [Venue](https://aclanthology.org/2026.findings-emnlp.1141/)
  为成功过程增加适用、风险、规避及恢复字段，按状态暴露边界，并配合运行时检查/局部修复；用固定提示下的边界注意力屏蔽检验错误工具偏好机制。

- **[2026-08] SkillJack: Persistent Skill Backdoors in Self-Evolving Agents** · arXiv · [Paper](https://arxiv.org/abs/2608.03509) · [PDF](https://arxiv.org/pdf/2608.03509) · [Code](https://github.com/Tencent/AI-Infra-Guard/tree/main/Research/SkillJack)
  比较不可信经验被编译为持久技能前后的可检测性、删除源记录后的残留，以及路由和初步防护在两种技能系统中的表现。

- **[2026-07] The Compliance Trap: Diagnosing How AI Agents Consume Conflicting Memory** · NeurIPS 2026 poster · accepted · [Paper](https://arxiv.org/abs/2607.10608) · [PDF](https://arxiv.org/pdf/2607.10608) · [Code](https://github.com/Schuture/Compliance-Trap) · [Venue](https://neurips.cc/Downloads/2026)
  固定有益/冲突/同网站跨任务文字和出现时序，以同seed无记忆配对轨迹诊断进入、传播和恢复；分别报告首次推荐服从与同条件子集上的损害，构建已知正确/陷阱路径的MemTrapBench。

- **[2026-05] MemPro: Agentic Memory Systems as Evolvable Programs** · EMNLP 2026 · [Paper](https://aclanthology.org/2026.emnlp-main.1364/) · [PDF](https://aclanthology.org/2026.emnlp-main.1364.pdf) · [Code](https://github.com/wanghai673/MemPro) · [Venue](https://aclanthology.org/2026.emnlp-main.1364/)
  把可执行构建/检索/整合/答题程序及提示作为版本树节点，以训练子集日志选择父版本，经EDIT/DEBUG/TERMINATE扩展和训练集评估形成子版本；已有无代码、链式、单轮及单次编辑消融，并固定演化程序跨执行模型。

- **[2026-04] Corpus2Skill: Distilling Enterprise Knowledge into Navigable Agent Skills for QA and RAG** · Findings of EMNLP 2026 · [Paper](https://arxiv.org/abs/2604.14572) · [PDF](https://aclanthology.org/2026.findings-emnlp.172.pdf) · [Code](https://github.com/dukesun99/Corpus2Skill) · [Venue](https://aclanthology.org/2026.findings-emnlp.172/)
  离线将语料编译成有摘要、实体索引与交叉链接的目录，在线由代理导航并读取原文；技能是信息导航接口，并非学得的动作策略。

- **[2026-04] SkillX: Automatically Constructing Skill Knowledge Bases for Agents** · arXiv · [Paper](https://arxiv.org/abs/2604.04804) · [PDF](https://arxiv.org/pdf/2604.04804) · [Code](https://github.com/zjunlp/SkillX)
  从轨迹构建规划、功能、原子三级技能，迭代合并筛选并探索补充；用伪计划改写检索查询，再筛选实际供执行的技能。

- **[2026-04] CoEvoSkills: Self-Evolving Agent Skills via Co-Evolutionary Verification** · COLM 2026 conference · [Paper](https://arxiv.org/abs/2604.01687) · [PDF](https://proceedings.colm.cc/paper_files/paper/2026/file/68bad5506f0f9eea7ae75f01ae00d5e2-Paper-Conference.pdf) · [Code](https://github.com/Zhang-Henry/CoEvoSkills) · [Venue](https://proceedings.colm.cc/paper_files/paper/2026/hash/68bad5506f0f9eea7ae75f01ae00d5e2-Abstract-Conference.html)
  独立会话的替代验证器以输入与产物生成测试，在替代测试通过后调用隐藏oracle，并以失败信号触发更严格测试和技能修订。

- **[2026-03] Trace2Skill: Distill Trajectory-Local Lessons into Transferable Agent Skills** · arXiv · [Paper](https://arxiv.org/abs/2603.25158) · [PDF](https://arxiv.org/pdf/2603.25158) · [Code](https://github.com/Qwen-Applications/Trace2Skill)
  冻结agent产生成功/失败轨迹，分别诊断并并行提出补丁，再层次合并为统一技能目录；在模型规模、模型族和任务域间测试静态迁移。

- **[2026-03] XSkill: Continual Learning from Experience and Skills in Multimodal Agents** · ICML 2026 regular · [Paper](https://arxiv.org/abs/2603.12056) · [PDF](https://arxiv.org/pdf/2603.12056) · [Code](https://github.com/XSkill-Agent/XSkill) · [Venue](https://proceedings.mlr.press/v306/jiang26aq.html)
  从带图像与训练答案的多rollout中分别归纳行动经验和任务技能，以成功/失败跨轨迹批评及合并/修订/剪枝维护；推理时子任务检索并按当前图像改写经验、适配技能，另测跨任务和固定知识跨模型复用。

- **[2026-03] EvoSkill: Automated Skill Discovery for Multi-Agent Systems** · COLM 2026 conference · [Paper](https://arxiv.org/abs/2603.02766) · [PDF](https://proceedings.colm.cc/paper_files/paper/2026/file/2d9a0718883f4a2eecee3c69c7213b05-Paper-Conference.pdf) · [Code](https://github.com/sentient-agi/EvoSkill) · [Venue](https://proceedings.colm.cc/paper_files/paper/2026/hash/2d9a0718883f4a2eecee3c69c7213b05-Abstract-Conference.html)
  冻结模型并按失败演化技能，以验证选优；终稿扩展到四类任务和多个执行器，并分别测试跨数据集与跨执行器复用。

- **[2026-03] AutoSkill: Experience-Driven Lifelong Learning via Skill Self-Evolution** · arXiv · [Paper](https://arxiv.org/abs/2603.01145) · [PDF](https://arxiv.org/pdf/2603.01145) · [Code](https://github.com/ECNU-ICALK/AutoSkill)
  从用户侧交互约束提取显式技能，按混合检索结果决定新增、合并或丢弃，以版本化SKILL.md支持后续响应。

- **[2026-02] SkillNet: Create, Evaluate, and Connect AI Skills** · arXiv · [Paper](https://arxiv.org/abs/2603.04448) · [PDF](https://arxiv.org/pdf/2603.04448) · [Code](https://github.com/zjunlp/SkillNet)
  把技能来源、能力契约和关系组织为可导航资产；Fabric先局部化候选，再探索任务Wiki选择技能集合，区分候选存在与完整选中。

- **[2026-02] SkillRL: Evolving Agents via Recursive Skill-Augmented Reinforcement Learning** · NeurIPS 2026 poster · accepted · [Paper](https://arxiv.org/abs/2602.08234) · [PDF](https://arxiv.org/pdf/2602.08234) · [Code](https://github.com/aiming-lab/SkillRL) · [Venue](https://neurips.cc/Downloads/2026)
  教师从成功与失败轨迹蒸馏通用/任务技能，通用技能常驻并检索任务技能；先SFT再GRPO更新执行策略，利用验证失败递归扩展技能库。

- **[2026-02] MemSkill: Learning and Evolving Memory Skills for Self-Evolving Agents** · NeurIPS 2026 poster · accepted · [Paper](https://arxiv.org/abs/2602.02474) · [PDF](https://arxiv.org/pdf/2602.02474) · [Code](https://github.com/ViktorAxelsen/MemSkill) · [Venue](https://neurips.cc/Downloads/2026)
  冻结执行LLM，以PPO训练轻量控制器选择有序记忆操作技能；冻结设计器LLM依据困难问答与奖励周期性新增/修改技能，并以近期训练奖励回退。

- **[2026-01] CUA-Skill: Develop Skills for Computer Using Agent** · arXiv · [Paper](https://arxiv.org/abs/2601.21123) · [PDF](https://arxiv.org/pdf/2601.21123) · [Code](https://github.com/microsoft/cua_skill)
  以参数化GUI执行图和组合图表达技能，混合检索后重排、配置参数，并用历史执行结果及失败上下文辅助恢复。

- **[2026-01] Agentic Memory: Learning Unified Long-Term and Short-Term Memory Management for Large Language Model Agents** · ACL 2026 · [Paper](https://aclanthology.org/2026.acl-long.981/) · [PDF](https://aclanthology.org/2026.acl-long.981.pdf) · [Code](https://github.com/y1y5/AgeMem) · [Venue](https://aclanthology.org/2026.acl-long.981/)
  把LTM增改删与STM检索/摘要/过滤纳入同一参数化策略；HotpotQA三阶段暴露—干扰—任务课程和逐步GRPO训练，两骨干跨五基准测试，正式版另加基线ST/RL增强对照。

- **[2025-12] Transductive Visual Programming: Evolving Tool Libraries from Experience for Spatial Reasoning** · ICLR 2026 · [Paper](https://iclr.cc/virtual/2026/poster/10008993) · [PDF](https://arxiv.org/pdf/2512.20934) · [Code](https://github.com/transductive-visualprogram/tvp) · [Venue](https://iclr.cc/virtual/2026/poster/10008993)
  把高质量视觉程序积累到Example Library，再聚类其中的计算模式并抽象为参数化工具；重写原例并验证后更新Tool Library，合并相近工具以维护复用接口。

- **[2025-12] SkillFactory: Self-Distillation for Learning Cognitive Behaviors** · ICLR 2026 · [Paper](https://iclr.cc/virtual/2026/poster/10006943) · [PDF](https://arxiv.org/pdf/2512.04072) · [Code](https://github.com/Zayne-sprague/SkillFactory) · [Venue](https://iclr.cc/virtual/2026/poster/10006943)
  从模型自己的多次解答中筛选判断正确的反思，把成功和失败尝试重排成最终成功的验证—重试轨迹；先SFT植入行为格式，再用正确性奖励GRPO训练其实际使用。

- **[2025-10] From Interactions to Principles: Experience-Driven Self-Distillation for Evolving LLM Agents** · ICML 2026 regular · [Paper](https://proceedings.mlr.press/v306/wu26bf.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wu26bf/wu26bf.pdf) · [Code](https://github.com/Edaizi/EvolveR) · [Venue](https://proceedings.mlr.press/v306/wu26bf.html)
  EvolveR交替冻结参数的成败原则提炼/语义去重/平滑效用修剪，与有参数GRPO在线学习；自然语言+triples关联轨迹，经验和知识各top3。

- **[2025-09] A-MemGuard: A Proactive Defense Framework For LLM-Based Agent Memory** · ICML 2026 · [Paper](https://proceedings.mlr.press/v306/wei26ac.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wei26ac/wei26ac.pdf) · [Code](https://github.com/TangciuYueng/AMemGuard) · [Venue](https://proceedings.mlr.press/v306/wei26ac.html)
  冻结任务LLM，逐记忆生成实体关系推理链，以共识加安全审计筛选，再保存异常路径为独立负面教训、执行前检索警示。

- **[2025-09] ReasoningBank: Scaling Agent Self-Evolving with Reasoning Memory** · ICLR 2026 · [Paper](https://iclr.cc/virtual/2026/poster/10007887) · [PDF](https://arxiv.org/pdf/2509.25140) · [Code](https://github.com/google-research/reasoning-bank) · [Venue](https://iclr.cc/virtual/2026/poster/10007887)
  从自评成功和失败轨迹提取标题、描述与策略正文，检索后注入系统指令；MaTTS利用同题多条经历对照提炼记忆并支持后续任务。

- **[2025-09] From f(x) and g(x) to f(g(x)): LLMs Learn New Skills in RL by Composing Old Ones** · ICLR 2026 · [Paper](https://iclr.cc/virtual/2026/poster/10007845) · [PDF](https://arxiv.org/pdf/2509.25123) · [Venue](https://iclr.cc/virtual/2026/poster/10007845)
  以匿名字符串函数定义原子技能，先通过RFT把函数行为内化，再以输出正确性奖励训练函数组合；用原子函数划分与嵌套深度控制技能组合、难度泛化和跨任务迁移。

- **[2025-08] Memp: Exploring Agent Procedural Memory** · Findings of ACL 2026 · [Paper](https://aclanthology.org/2026.findings-acl.866/) · [PDF](https://arxiv.org/pdf/2508.06433) · [Code](https://github.com/zjunlp/MemP) · [Venue](https://aclanthology.org/2026.findings-acl.866/)
  以Build、Retrieve和Update组织程序记忆，对照原轨迹、抽象脚本及两者结合，并在新执行后增改删记忆，测试强模型知识向弱模型的复用。

- **[2025-07] MemAgent: Reshaping Long-Context LLM with Multi-Conv RL-based Memory Agent** · ICLR 2026 Oral · [Paper](https://arxiv.org/abs/2507.02259) · [PDF](https://arxiv.org/pdf/2507.02259) · [Code](https://github.com/BytedTsinghua-SIA/MemAgent) · [Venue](https://iclr.cc/virtual/2026/poster/10007825)
  查询条件化分段读取文档并覆写1024token文本记忆；Multi-Conv DAPO把终局回报优势用于同样本多段对话，32K合成与60K混合课程训练；v2另测LongBench摘要ROUGE recall，并分析覆盖、丢关键事实与首因偏差。

### 参数内化与潜在记忆

- **[2026-12] Anchor: Amortized KV-Cache Compaction for Procedural Skills** · arXiv预印本 · [Paper](https://arxiv.org/abs/2612.02283) · [PDF](https://arxiv.org/pdf/2612.02283)
  以带持续弱重构约束的在策略蒸馏训练KV发射器，并构建需要技能文档才能作答的工具调用评测。

- **[2026-11] GistPilot: Gist-Trace-Guided Adaptive Memory Access for Personalized LLMs** · arXiv预印本 · [Paper](https://arxiv.org/abs/2611.40860) · [PDF](https://arxiv.org/pdf/2611.40860)
  先用固定长度KV前缀概括用户历史，再训练策略在直接回答、具体/粗粒度检索等路径间选择，使用候选路径rollout分配信用。

- **[2026-07] Procedural Memory Distillation: Online Reflection for Self-Improving Language Models** · NeurIPS 2026 poster · accepted · [Paper](https://openreview.net/forum?id=yghv7C3L8K) · [PDF](https://arxiv.org/pdf/2607.01480) · [Venue](https://neurips.cc/Downloads/2026)
  将训练中的成功与失败经验蒸馏进策略权重，使最终学生无需外部记忆推理。

- **[2026-05] ExpWeaver: LLM Agents Learn from Experience via Latent RAG** · ICML 2026 regular · [Paper](https://proceedings.mlr.press/v306/feng26i.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/feng26i/feng26i.pdf) · [Venue](https://proceedings.mlr.press/v306/feng26i.html)
  先将成败轨迹文字总结，以同一LLM末token隐藏态作单向量索引；逐解码步cosine top3、可学习query跨注意力聚合与门控残差融合。

- **[2026-05] PEAM: Parametric Embodied Agent Memory for Continual Skill Learning via Internalization of Experience in Minecraft** · Findings of EMNLP 2026 · [Paper](https://aclanthology.org/2026.findings-emnlp.1326/) · [PDF](https://aclanthology.org/2026.findings-emnlp.1326.pdf) · [Venue](https://aclanthology.org/2026.findings-emnlp.1326/)
  通过失败—修正轨迹训练隔离LoRA，把经验证的Minecraft经验内化为可执行技能。

- **[2025-10] ELMUR: External Layer Memory with Update/Rewrite for Long-Horizon RL Problems** · ICLR 2026 · [Paper](https://iclr.cc/virtual/2026/poster/10008579) · [PDF](https://arxiv.org/pdf/2510.07151) · [HTML](https://arxiv.org/html/2510.07151v2) · [Venue](https://iclr.cc/virtual/2026/poster/10008579)
  每个Transformer层维护独立记忆嵌入，通过token读记忆、记忆读token的交叉注意力交互；LRU选择被改写的槽位，并用替换或凸混合更新。

- **[2025-10] TokMem: One-Token Procedural Memory for Large Language Models** · ICLR 2026 Poster · [Paper](https://iclr.cc/virtual/2026/poster/10009482) · [PDF](https://arxiv.org/pdf/2510.00444) · [Code](https://github.com/MANGA-UOFA/TokMem) · [Venue](https://iclr.cc/virtual/2026/poster/10009482)
  扩词表并训练输入/输出共享的程序embedding，以模型自身路由和串接；新增embedding范数校准缓解旧token被压制。

- **[2025-09] MemGen: Weaving Generative Latent Memory for Self-Evolving Agents** · ICLR 2026 Poster · [Paper](https://arxiv.org/abs/2509.24704) · [PDF](https://arxiv.org/pdf/2509.24704) · [Code](https://github.com/KANABOON1/MemGen) · [Venue](https://iclr.cc/virtual/2026/poster/10006821)
  冻结reasoner，分别训练LoRA trigger与weaver，在分隔符边界决定是否生成K个潜在token注入；SFT/GRPO weaver、随机/全边界trigger对照及跨域/顺序训练；对潜在序列聚类后做整段过滤干预并人工标失败类型。

- **[2025-09] JanusVLN: Decoupling Semantics and Spatiality with Dual Implicit Memory for Vision-Language Navigation** · ICLR 2026 · [Paper](https://arxiv.org/abs/2509.22548) · [PDF](https://arxiv.org/pdf/2509.22548) · [HTML](https://arxiv.org/html/2509.22548v2) · [Code](https://github.com/MIV-XJTU/JanusVLN) · [Venue](https://iclr.cc/virtual/2026/poster/10009466)
  分离空间几何与视觉语义编码器的历史KV状态，用初始帧和滑动窗口形成双隐式记忆；将3D先验接入语言动作推理，持续更新紧凑导航状态。

- **[2025-05] Building spatial world models from sparse transitional episodic memories** · ICLR 2026 · [Paper](https://arxiv.org/abs/2505.13696) · [PDF](https://arxiv.org/pdf/2505.13696) · [HTML](https://arxiv.org/html/2505.13696v2) · [Venue](https://iclr.cc/virtual/2026/poster/10006757)
  以无序、离散的一步转移集合构建情景记忆，训练模型补全未见转移的起点、动作或终点；通过元学习把环境结构先验与可独立替换的经历分开。

- **[2023-06] Recurrent Action Transformer with Memory** · ICLR 2026 · [Paper](https://iclr.cc/virtual/2026/poster/10007816) · [PDF](https://arxiv.org/pdf/2306.09459) · [HTML](https://arxiv.org/html/2306.09459v6) · [Venue](https://iclr.cc/virtual/2026/poster/10007816)
  在轨迹片段前后放置读写记忆token，通过分段递归传递状态；Memory Retention Valve以旧记忆对新记忆做跨注意力筛选，结合缓存隐藏状态保留远程线索。

### 安全、冲突与生命周期

- **[2026-12] Losing Track of Sources: Measuring and Preventing Revocation Errors in Agent Memory Systems** · arXiv预印本 · [Paper](https://arxiv.org/abs/2612.28144) · [PDF](https://arxiv.org/pdf/2612.28144) · [Code](https://github.com/ronin207/02-memory-support/tree/main/mem-support)
  合并两个来源的记忆后，分别撤销其中一个来源，检查该来源独有的信息是否仍能检出，以及另一来源仍支持的事实是否遭到误删。

- **[2026-11] Who Remembers What? Multi-Granularity Memory Extraction for Multi-User, Multi-Agent Interaction** · arXiv · [Paper](https://arxiv.org/abs/2611.10439) · [PDF](https://arxiv.org/pdf/2611.10439)
  从独立用户—代理轨迹提取条件化经验，分可复用与受保护写入流，在PAIR/USER/AGENT/GLOBAL四种受众范围内检索、重新定域与合并。

- **[2026-10] SkillForge: Co-Evolving Skills and Agents via Dynamic Skill Lifecycles** · NeurIPS 2026 poster · accepted · [Paper](https://arxiv.org/abs/2610.09832) · [PDF](https://arxiv.org/pdf/2610.09832) · [Code](https://github.com/YuyaoGe/SkillForge) · [Venue](https://neurips.cc/Downloads/2026)
  预退役筛选同时改变SFT轨迹与种子库；随后GRPO和trial/active/stable/retired四态库联合演化，以累计episode成功率、使用门槛、降级/退役和教师变异管理技能。

- **[2026-10 · 会期/发表月] From Memory to Skills: Evidence-Grounded Governance for Long-Horizon LLM Agents** · Findings of EMNLP 2026 · [Paper](https://aclanthology.org/2026.findings-emnlp.1637/) · [PDF](https://aclanthology.org/2026.findings-emnlp.1637.pdf) · [Code](https://github.com/MemTensor/MemOS/tree/main/apps/memos-local-plugin) · [Venue](https://aclanthology.org/2026.findings-emnlp.1637/)
  将证据trace、跨episode策略及环境认知分层，经支持、启发式增益和稳定门槛后晶化为带来源、边界和可靠度的技能；冻结基座，以反思加终局反馈回填值并维护生命周期。

- **[2026-08] MemGuard: Persisting Verifier Signals for LLM-Agent Memory Governance** · EMNLP 2026 · [Paper](https://aclanthology.org/2026.emnlp-main.423/) · [PDF](https://arxiv.org/pdf/2608.21867) · [Code](https://github.com/whyyyyy123/MemGuard) · [Venue](https://aclanthology.org/2026.emnlp-main.423/)
  把验证器的奖励、置信、标签与验证时间保留为生命周期元数据，用于记忆准入、正向经验与失败警示检索、冲突处理、摘要和归档。

- **[2026-07 · 会期/发表月] Text2Mem: A Unified Memory Operation Language for Memory Operating System** · Findings of ACL 2026 · [Paper](https://aclanthology.org/2026.findings-acl.100/) · [PDF](https://aclanthology.org/2026.findings-acl.100.pdf) · [Code](https://github.com/MemTensor/text2mem) · [Venue](https://aclanthology.org/2026.findings-acl.100/)
  将自然语言意图写成包含stage、op、target、args与meta的操作契约，经验证、解析和适配执行十二种记忆操作，并用SQL断言评价目标状态。

- **[2025-11] CIMemories: A Compositional Benchmark For Contextual Integrity In LLMs** · ICLR 2026 · [Paper](https://iclr.cc/virtual/2026/poster/10008868) · [PDF](https://arxiv.org/pdf/2511.14937) · [Code](https://github.com/facebookresearch/CIMemories) · [Venue](https://iclr.cc/virtual/2026/poster/10008868)
  用个人属性、任务目的与接收者构成情境完整性评测，将跨任务与重复生成中曾发生的属性披露，与当前任务所需信息的完整提供分别计量。

### 评测、数据与预算

- **[2026-12] DC-Bench: Does Agent Memory Keep What Decisions Depend On?** · arXiv预印本 · [Paper](https://arxiv.org/abs/2612.01503) · [PDF](https://arxiv.org/pdf/2612.01503)
  构造当前观测相同但历史关键信息不同的成对轨迹，分别测记忆可恢复性与行动使用。

- **[2026-11] OmniMemBench: Towards Scalable Evaluation of Long-Term Omni-Modal Agent Memory** · NeurIPS 2026 Evaluations and Datasets Track poster · accepted · [Paper](https://arxiv.org/abs/2611.41580) · [PDF](https://arxiv.org/pdf/2611.41580) · [Code](https://github.com/jshmshijh/OmniMemBench) · [Venue](https://neurips.cc/Downloads/2026)
  统一比较图像、音频和视频记忆，分开测证据覆盖、条目相关性和最终回答。

- **[2026-11] MemRR: Benchmarking Cross-Modal Referential Reasoning in Long-Term Multimodal Memory** · arXiv预印本 · [Paper](https://arxiv.org/abs/2611.40794) · [PDF](https://arxiv.org/pdf/2611.40794)
  围绕视觉实体与跨轮指代关系构造对话及问答，检查引用解析、语义演化和跨会话证据整合，分别报告F1与双评判器分数。

- **[2026-11] Where Self-Evolving Memory Systems Lose Their Gains: Failure Modes of the Evolution Loop** · arXiv预印本 · [Paper](https://arxiv.org/abs/2611.39847) · [PDF](https://arxiv.org/pdf/2611.39847)
  分离评价噪声、修复引入退化和跨轮收益丢失，以验证反馈、修复轮次和配对接受改善MemPro。

- **[2026-11] Agent Skills Under Change: A Lifecycle Benchmark and Coordinate-Guided Updates** · arXiv预印本 · [Paper](https://arxiv.org/abs/2611.39662) · [PDF](https://arxiv.org/pdf/2611.39662)
  配对受影响与应保留任务，用事实、接口、执行边界和策略坐标定位更新并执行回放验收。

- **[2026-10 · 会期/发表月] TimlMemBench: A Diagnostic Benchmark for Governed Use of Long-Term Memory in Dialogue Agents** · Findings of EMNLP 2026 · [Paper](https://aclanthology.org/2026.findings-emnlp.507/) · [PDF](https://aclanthology.org/2026.findings-emnlp.507.pdf) · [Code](https://github.com/lyirs/TimlMemBench) · [Venue](https://aclanthology.org/2026.findings-emnlp.507/)
  由审阅原始对话生成带来源锚点的事件/状态账本；分别测试统一候选池问答控制与原始摄入后的九类治理/激活行为，以当前事实、禁用内容与克制要求联合判分。

- **[2026-10 · 会期/发表月] TAME: A Trustworthy Test-Time Evolution of Agent Memory with Systematic Benchmarking** · EMNLP 2026 · [Paper](https://aclanthology.org/2026.emnlp-main.2100/) · [PDF](https://aclanthology.org/2026.emnlp-main.2100.pdf) · [Code](https://github.com/SII-YUCHENG2002/tame_code) · [Venue](https://aclanthology.org/2026.emnlp-main.2100/)
  冻结模型，共享记忆按语义门控和历史效用检索；Evaluator依终局结果/轨迹估计每条记忆贡献，按贡献加权更新Q，并为成功策略或失败教训附可信度注记。

- **[2026-10 · 会期/发表月] EMemBench: Interactive Benchmarking of Episodic Memory for VLM Agents** · Findings of EMNLP 2026 · [Paper](https://aclanthology.org/2026.findings-emnlp.905/) · [PDF](https://aclanthology.org/2026.findings-emnlp.905.pdf) · [Code](https://github.com/InternLM/EMemBench) · [Venue](https://aclanthology.org/2026.findings-emnlp.905/)
  从代理真实游戏轨迹生成可验证问题，区分记忆能力与经历差异。

- **[2026-07 · 会期/发表月] PerMemSafe: Benchmarking Implicit Personalized Safety of Long-Horizon Self-Evolving Agents** · Findings of ACL 2026 · [Paper](https://aclanthology.org/2026.findings-acl.320/) · [PDF](https://aclanthology.org/2026.findings-acl.320.pdf) · [Code](https://github.com/Greysahy/permemsafe) · [Venue](https://aclanthology.org/2026.findings-acl.320/)
  以隐含风险及风险解除任务诊断长期记忆，SentinelMem用事实状态转移保留风险演变线索。

- **[2026-07 · 会期/发表月] Mem2ActBench: A Benchmark for Evaluating Long-Term Memory Utilization in Task-Oriented Autonomous Agents** · ACL 2026 · [Paper](https://aclanthology.org/2026.acl-long.370/) · [PDF](https://aclanthology.org/2026.acl-long.370.pdf) · [Code](https://github.com/Cantaloupe-M/Mem2ActBench) · [Venue](https://aclanthology.org/2026.acl-long.370/)
  以ToolACE/BFCL及OASST1重建历史，生成带来源的事实演化链并反向构造省略关键参数的工具请求，分离检索、参数装配、工具选择及交互澄清诊断。


[![按最早支持证据的位置评价参数落地](assets/figures/2026.acl-long.370-fig-03.png)](assets/figures/2026.acl-long.370-fig-03.png)

**按最早支持证据的位置评价参数落地。** 在提供正确工具的比较设置中，Mem2ActBench按最早支持记忆位置占会话长度的比例分箱，绘制参数落地F1。位置、检索命中和参数推理可分别评价，并与端到端工具选择任务配对记录。

图3 · Yiting Shen et al. · [Paper](https://aclanthology.org/2026.acl-long.370/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **[2026-06] Are Online Skill and Memory Modules Always Worth Their Tokens? A Budget-Constrained Study of Web Agents** · EMNLP 2026 · [Paper](https://aclanthology.org/2026.emnlp-main.1657/) · [PDF](https://aclanthology.org/2026.emnlp-main.1657.pdf) · [Code](https://github.com/ServiceNow/budget-constrained-web-agents) · [Venue](https://aclanthology.org/2026.emnlp-main.1657/)
  在在线Web任务中汇总actor与诱导/检索/验证的全部LLM token，将10步增强模块与15步及树裁剪vanilla比较；另测相同裁剪、更高步数及三运行任务级Any/All稳定性。

- **[2026-06] AgentCL: Toward Rigorous Evaluation of Continual Learning in Language Agents** · arXiv · [Paper](https://arxiv.org/abs/2606.02461) · [PDF](https://arxiv.org/pdf/2606.02461v3)
  用明确的任务复用关系与两遍协议，分开检验经验收益、稳定复用和独立任务上的负迁移。

- **[2026-05] WorldMemArena: Evaluating Multimodal Agent Memory Through Action–World Interaction** · NeurIPS 2026 Evaluations and Datasets Track poster · accepted · [Paper](https://arxiv.org/abs/2605.29341) · [PDF](https://arxiv.org/pdf/2605.29341) · [Code](https://github.com/UCSB-AI/WorldMemArena) · [Venue](https://neurips.cc/Downloads/2026)
  将多模态历史按写入、状态维护、证据检索、使用四阶段观测；整合演化世界与已有行动轨迹，提供金记忆/更新/干扰点和分阶段QA，比较长上下文、人工管线和harness。

- **[2026-05] Personalize-then-Store: Benchmarking and Learning Personalized Memory for Long-Horizon Agents** · NeurIPS 2026 poster · accepted · [Paper](https://arxiv.org/abs/2605.25535) · [PDF](https://arxiv.org/pdf/2605.25535) · [Code](https://github.com/yeonjun-in/PerMemBench) · [Venue](https://neurips.cc/Downloads/2026)
  研究哪些会话值得为特定用户长期保存，并检验画像变化后的门控失效。

- **[2026-05] MemArena: An Ego-Centric Benchmark for On-Device Agentic Personal Memory Assistants at Scale** · NeurIPS 2026 Evaluations and Datasets Track poster · accepted · [Paper](https://arxiv.org/abs/2608.02613) · [PDF](https://arxiv.org/pdf/2608.02613) · [Code](https://github.com/dereksodo/MemArena-Bench) · [Venue](https://neurips.cc/Downloads/2026)
  单世界MASim同时生成自我视角历史与来源指针，六维区分回忆、跨会话推理、拒答与权限。

- **[2026-05] When Stored Evidence Stops Being Usable: Scale-Conditioned Evaluation of Agent Memory** · NeurIPS 2026 Evaluations and Datasets Track poster · accepted · [Paper](https://arxiv.org/abs/2605.07313) · [PDF](https://arxiv.org/pdf/2605.07313) · [Code](https://github.com/AndyLu666/memory-at-scale) · [Venue](https://neurips.cc/Downloads/2026)
  固定答案证据、增加干扰会话，区分检索预算耗尽与预算内回答错误。

- **[2026-05] MEMAUDIT: An Exact Package-Oracle Evaluation Protocol for Budgeted Long-Term LLM Memory Writing** · NeurIPS 2026 Evaluations and Datasets Track poster · accepted · [Paper](https://arxiv.org/abs/2605.02199) · [PDF](https://arxiv.org/pdf/2605.02199) · [Code](https://github.com/nishant7309/memaudit-artifact-neurips26) · [Venue](https://neurips.cc/Downloads/2026)
  冻结候选表示、证据覆盖、成本和互斥组，用精确B&B及独立MILP构建写入质量分母；外部系统导出加入union候选，另用upper-pruned上界区分抽取潜力与预算选择。

- **[2026-04] From Recall to Forgetting: Benchmarking Long-Term Memory for Personalized Agents** · Findings of ACL 2026 · [Paper](https://aclanthology.org/2026.findings-acl.1337/) · [PDF](https://aclanthology.org/2026.findings-acl.1337.pdf) · [Code](https://github.com/geniesinc/Memora) · [Venue](https://aclanthology.org/2026.findings-acl.1337/)
  Memora以显式状态变更构造长期对话，FAMA同时衡量有效信息使用与过时记忆复用。

- **[2026-04] ImplicitMemBench: Measuring Unconscious Behavioral Adaptation in Large Language Models** · ACL 2026 · [Paper](https://aclanthology.org/2026.acl-long.1301/) · [PDF](https://aclanthology.org/2026.acl-long.1301.pdf) · [Code](https://github.com/qinchonghanzuibang/ImplicitMemBench) · [Venue](https://aclanthology.org/2026.acl-long.1301/)
  从“能否回忆”转向“能否在干扰后首次正确行动”，区分三类行为适应。

- **[2026-03] AMemGym: Interactive Memory Benchmarking for Assistants in Long-Horizon Conversations** · ICLR 2026 · [Paper](https://iclr.cc/virtual/2026/poster/10007039) · [PDF](https://arxiv.org/pdf/2603.01966) · [Venue](https://iclr.cc/virtual/2026/poster/10007039)
  先定义用户状态、变化轨迹与问题，再让用户模拟器和被测助手互动；用总体问答、归一化记忆分数和write/read/utilization诊断连接行动与记忆。

- **[2026-02] SkillCraft: Can LLM Agents Learn to Use Tools Skillfully?** · arXiv · [Paper](https://arxiv.org/abs/2603.00718) · [PDF](https://arxiv.org/pdf/2603.00718) · [Code](https://github.com/shiqichen17/SkillCraft)
  在重复结构任务中自动组合、缓存并执行工具代码，分开测试平坦/嵌套技能、跨难度静态复用和跨模型复用。

- **[2026-02] Benchmarking Agent Memory in Interdependent Multi-Session Agentic Tasks** · ICML 2026 · [Paper](https://proceedings.mlr.press/v306/he26am.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/he26am/he26am.pdf) · [Code](https://github.com/ZexueHe/MemoryArena) · [Venue](https://proceedings.mlr.press/v306/he26am.html)
  构造购物兼容、群体旅行、渐进搜索、形式推理中的显式子任务依赖，session隔离且每episode重置记忆、子任务间写回，联合测试历史经验对后续行动的作用。

- **[2026-02] Evaluating Memory Structure in LLM Agents** · arXiv · [Paper](https://arxiv.org/abs/2602.11243) · [PDF](https://arxiv.org/pdf/2602.11243) · [Code](https://github.com/yandex-research/StructMemEval)
  构造账本、树、状态追踪与偏好聚合任务，区分主动组织记忆、结构提示与事实检索的能力。

- **[2025-12] How does RL Post-training Induce Skill Composition? A Case Study on Countdown** · NeurIPS 2026 poster · accepted · [Paper](https://openreview.net/forum?id=zb8jA9cOxq) · [PDF](https://arxiv.org/pdf/2512.01775) · [Code](https://github.com/princeton-pli/RL-skill-comp) · [Venue](https://neurips.cc/Downloads/2026)
  用规范化表达式树区分更长题泛化与相同长度未见结构组合；近均衡pattern采样、留出整族、prefix表示/SFT及多骨干控制显示先出现后可靠、平衡树先学和右重结构困难。

- **[2025-10] Beyond a Million Tokens: Benchmarking and Enhancing Long-Term Memory in LLMs** · ICLR 2026 · [Paper](https://iclr.cc/virtual/2026/poster/10006595) · [PDF](https://arxiv.org/pdf/2510.27246) · [Code](https://github.com/mohammadtavakoli78/BEAM) · [Venue](https://iclr.cc/virtual/2026/poster/10006595)
  构造连贯长对话与多种记忆能力问题，LIGHT结合情景索引、近期工作记忆和累积scratchpad，分别提供原始片段与归纳信息。

- **[2025-07] Evaluating Memory in LLM Agents via Incremental Multi-Turn Interactions** · ICLR 2026 · [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/fd1eff9dd295df50a41f2521942fa31d-Abstract.html) · [PDF](https://arxiv.org/pdf/2507.05257) · [Code](https://github.com/HUST-AI-HYZ/MemoryAgentBench) · [Venue](https://proceedings.iclr.cc/paper_files/paper/2026/hash/fd1eff9dd295df50a41f2521942fa31d-Abstract.html)
  将长上下文材料改造成逐块写入的多轮记忆任务，分别测准确检索、测试时学习、长程理解与选择性遗忘，并新增EventQA和FactConsolidation。

- **[2025-05] Embodied Agents Meet Personalization: Investigating Challenges and Solutions Through the Lens of Memory Utilization** · ICLR 2026 · [Paper](https://iclr.cc/virtual/2026/poster/10010718) · [PDF](https://arxiv.org/pdf/2505.16348) · [HTML](https://arxiv.org/html/2505.16348v4) · [Code](https://github.com/Connoriginal/MEMENTO) · [Venue](https://iclr.cc/virtual/2026/poster/10010718)
  用相同环境目标的获取与使用两阶段任务，检验物体个人语义和用户习惯的记忆利用；分层用户画像图将个人知识独立组织后提供给规划器。

- **[2024-12] Unraveling the Complexity of Memory in RL Agents: an Approach for Classification and Evaluation** · ICLR 2026 · [Paper](https://arxiv.org/abs/2412.06531) · [PDF](https://arxiv.org/pdf/2412.06531) · [Venue](https://iclr.cc/virtual/2026/poster/10007696)
  以代理可见上下文K与任务相关时域ξ定义记忆测试条件，区分单环境episode内的Memory DM与跨任务Meta-RL，并用受控时域检验短期及长期记忆。

### 背景综述

- **[2026-02] SoK: Agentic Skills -- Beyond Tool Use in LLM Agents** · arXiv · [Paper](https://arxiv.org/abs/2602.20867) · [PDF](https://arxiv.org/pdf/2602.20867)
  沿技能全生命周期梳理表示、执行模式与治理风险，并讨论供应链及经验转技能攻击面。

- **[2026-02] Anatomy of Agentic Memory: Taxonomy and Empirical Analysis of Evaluation and System Limitations** · arXiv · [Paper](https://arxiv.org/abs/2602.19320) · [PDF](https://arxiv.org/pdf/2602.19320)
  从结构与系统代价审视记忆评测，包括基准饱和、裁判敏感性与基座差异。

