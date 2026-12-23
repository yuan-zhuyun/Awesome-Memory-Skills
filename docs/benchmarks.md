[返回论文目录](../README.md)

# 数据集、指标与评测协议

记忆问答、交互行动与技能执行测量不同能力。数据集名称相同也不足以保证结果可比，仍需核对切分、基座、检索内容、评判器和计算预算。

配对收益、探针修复、冲突仲裁与生命周期维护的控制对象见[实验设计对照](evaluation-designs.md)。技能采用审计使用任务级cluster bootstrap保留同任务跨模型依赖；LifecycleSkillBench的连续状态、OmniMemBench的重复目标题也应保留相关性，不按独立新样本合并计算不确定性。

指标还需区分：TapMem的调用集合F1不计顺序或重复调用，应结合转移错误和端到端执行；KuaFu-Credit的`w_score`是12项检查的归一化加权分，不是通过率。PGM计入预览等全部输入输出token，而PMM组件表以读取阶段输入token为主，二者不能直接共用成本分母。

CRAFTS的HR@1采用20候选而非全库排序；TutorialGUI的任务Avg按应用等权，97.71%换参结果是验证标签一致性；Schema-Mem的LongMemEval取100个五会话episode。MemRR主表的frontier全上下文与记忆代理基座不同，GigaEvo的同一布局多种子属于重复性测量，都不能直接增加独立样本数量。

## 基准导航

| 基准与原始入口 | 主要能力 | 应记录的指标 | 比较前需核对 |
| --- | --- | --- | --- |
| [LoCoMo](https://arxiv.org/abs/2402.17753) | 长期多会话问答、事件总结与多模态对话 | 按任务分别记录问答F1/准确率、评判器得分、token和时延；不可混用 | 是否包含无法回答问题、问题类别、对话切分、所用评判器 |
| [LongMemEval](https://github.com/xiaowu0162/LongMemEval) | 信息提取、跨会话推理、时间、更新与拒答 | 总体与分类准确率、召回、检索与回答成本 | S/M等版本、历史长度、会话与轮次级索引、答案评判协议 |
| [StructMemEval](https://arxiv.org/abs/2602.11243) | 账本、待办、树等结构化记忆组织 | 任务正确率及结构类别结果 | 是否提示目标结构，是否允许专用工具与额外整理步骤 |
| [MemoryAgentBench：ReFind使用的评测入口](https://arxiv.org/abs/2608.12888) | 增量交互下的精确检索、事实追踪与归纳 | 按能力分类准确率，索引成本与查询成本 | 是否复用历史基线，是否匹配基座，是否逐步摄入数据 |
| [WebArena](https://arxiv.org/abs/2307.13854) | 真实网站式多步任务的最终功能正确性 | 任务成功率、步骤、工具调用、总token、墙钟时间 | 网站状态、任务域、动作接口、重试与停止规则 |
| [ALFWorld、WebShop：SkillRL实验入口](https://arxiv.org/abs/2602.08234) | 交互规划、任务完成与经验迁移 | 各环境成功率或奖励、步骤、训练与推理预算 | 任务切分、可用训练轨迹、基座、记忆是否跨测试任务共享 |
| [ScienceWorld：EMPO²实验入口](https://arxiv.org/abs/2602.23008) | 环境探索与科学任务执行 | 原始奖励、归一化规则、成功率、试错次数 | 有无记忆条件、是否允许测试时多次试错、训练任务覆盖 |
| [SkillsBench：CoEvoSkills实验入口](https://arxiv.org/abs/2604.01687) | 多文件技能在专业工作流中的有效性 | 通过率、跨模型表现、生成与验证成本 | 真实测试答案与替代验证器是否隔离、harness与任务版本 |
| [AppWorld、BFCL、AgentDojo：BASM实验入口](https://aclanthology.org/2026.findings-emnlp.1141/) | 工具执行、调用正确性与安全 | 分别记录成功率、调用准确率、攻击成功率与步骤 | 各基准的指标方向不同，不能平均成未定义的综合分数 |
| [CLBench、APEX改编任务：环境探测整理实验入口](https://arxiv.org/abs/2609.11060) | 环境核实后的企业任务表现 | 通过率、奖励、查询量及任务代理成本；主表排除整理成本 | 改编任务与原基准区别、环境状态变化、只读工具权限；全系统费用另核 |
| [OrgMemBench：Mem++实验入口](https://arxiv.org/abs/2610.02002) | 多作者文档及时间版本选择 | 问答得分、时点正确性、写入和读取成本 | 文档时间是否晚于问题时点，是否保留旧版本，回答模型是否相同 |
| [MemoryArena](https://proceedings.mlr.press/v306/he26am.html) | 多会话中相互依赖的子任务与经验复用 | 分任务域完成表现、子任务依赖、后续行动收益与累计成本 | 是否保留前序行动、环境反馈及失败结果，是否相同任务序列 |
| [Mem2ActBench](https://aclanthology.org/2026.acl-long.370/) | 历史偏好和状态支撑工具选择与参数填充 | 工具选择、参数grounding、记忆依赖任务表现 | 对话链构造、工具schema版本、有无记忆仍可解任务的比例 |
| [ImplicitMemBench](https://aclanthology.org/2026.acl-long.1301/) | 干扰后自动应用程序、启动效应和条件关联 | 首尝试分数、三类行为分项、干扰条件 | 首次反应与多轮搜索协议不等价，不能直接与显式召回比较 |
| [TimlMemBench](https://aclanthology.org/2026.findings-emnlp.507/) | 记忆撤销、更新、上下文边界、来源及克制 | 固定池问答控制与原始会话摄入治理分项 | 208个审阅样例的数据规模、派生资产来源、是否真正执行原始摄入 |
| [EMemBench](https://aclanthology.org/2026.findings-emnlp.905/) | 交互游戏中的长期情景与视觉记忆 | 召回、归纳、时间、空间、逻辑、对抗等分项 | 文本游戏与视觉种子分开报告，问题由何种环境信号生成 |
| [Ledger-QA：UMA实验入口](https://aclanthology.org/2026.emnlp-main.1299/) | 长期累积更新中的隐状态追踪 | 状态追踪问答、TTL/AR分类成绩及记忆操作成本 | CRUD权限、更新顺序、原始上下文检索是否同时可用 |
| [CAME-Bench](https://aclanthology.org/2026.findings-acl.584/) | 潜在目标改变时的上下文匹配检索 | 意图兼容检索、最终回答、长轨迹分项 | 同实体不同目标的干扰，意图推断是否使用额外标注或模型 |
| [Trust-Memevo：TAME实验入口](https://aclanthology.org/2026.emnlp-main.2100/) | 正常任务演化中的记忆可信度变化 | 任务准确率与可信度分别报告、评估器成本 | 对照的记忆演化轮数、是否固定任务流、可信度如何定义 |
| [SkillFurnace：SkillForge](https://arxiv.org/abs/2610.09832) | 技能适应度变化、退役及失败类型 | 回合成功率、技能使用/成功次数、退役事件、库规模 | 5,852条是轨迹/库版本/事件记录之和，不等于独立任务数；信用分配是episode级 |
| [SkillRouter v5](https://arxiv.org/abs/2603.22455v5) | 大候选库中的技能路由及下游任务 | Hit@1、MRR@10、Recall@K、FC@10、端到端成功率、在线时延 | Easy/Hard共享75专家查询；多技能Hit@1只命中任一项，完整FC10为35.3低于强基线38.2；下游3×4agent无显著性检验 |
| [Trace2Skill](https://arxiv.org/abs/2603.25158) | 轨迹归纳后的表格、视觉问答及跨模型迁移 | SpreadsheetBench的Vrf/Soft/Hard、WikiTQ、HiTab及分项迁移增量 | 区分skill-author与skill-user，区分进化集与测试集；表1的增量行不是绝对分数 |
| [XSkill v3](https://arxiv.org/abs/2603.12056v3) | 视觉锚定经验与技能复用；跨任务与固定知识跨模型 | Average@4与Pass@4、工具调用、分支消融 | 四基准各100训练题，MMBrowseComp130仅OOD；Qwen两规模可出现Average降而Pass升；默认库长度不同，非严格等token |
| [SASM](https://proceedings.mlr.press/v306/shen26ad.html) | 功能阶段对齐的代码修复/特征实现记忆 | 三流Avg. Pass@1±样本std、Best@3、类别/内容消融、固定库留出 | SWE Verified500题；Best@3是最佳整流，非逐题pass@3；FEA183/200可跑；296/204仓库不交；步数含提炼不代表等token |
| [MCMA](https://aclanthology.org/2026.findings-acl.1535/) | 结构抽象、失败反思及知识/副驾驶分别迁移 | ALF成功率/动作步数；ScienceWorld进度reward；文本化BabyAI成功率 | ALF140/134；副驾驶4B、任务模型8/32B；ScienceWorld只用反思；BabyAI Level1负迁移/Level2仅+1.04pp，未给区间 |
| [MemPro正式版](https://aclanthology.org/2026.emnlp-main.1364/) | 记忆程序/提示演化与固定程序跨模型 | Judge、QA F1、三次均值、任务推理token | LoCoMo154/1386与LME50/450问题留出；Hotpot30/98共用题ID×3上下文；成本排离线演化；Avg.权重定义不明确，不当类别宏平均 |
| [MemEvolve正式版](https://proceedings.mlr.press/v306/zhang26fa.html) | 记忆架构元演化及跨任务/模型/框架 | pass1/2/3、三次均值std、每题API费/秒/交互步数 | 内环空库、40新+20复用；WQA170/xBench100；GAIA含演化Level1；固定架构不代表固定内容，搜索预算另列 |
| [ALMA](https://arxiv.org/abs/2602.07755v1) | 离线设计搜索；静态部署和动态内容更新分开 | 四环境成功率、三次部署mean±SE、memory构库/检索成本 | 非三次独立搜索；nano→mini；Baba mini33.3低于DC38；ALF seen70→unseen动态；0.09美元不含元搜索/actor |
| [MAGMA](https://aclanthology.org/2026.acl-long.1709/) | 多关系图检索、异步关系巩固 | 连续Judge[0,1]、F1/BLEU1、构库时间与每题开销 | LoCoMo1986含446对抗；不是二元70%正确；骨干相同但预算默认；推断因果边非干预效应 |
| [STITCH/CAME-Bench](https://aclanthology.org/2026.findings-acl.584/) | 高情境干扰下的结构检索与状态问答 | 逐题answer-set macroF1、LME/LoCoMo accuracy | S/M/L6/6/2历史、144/168/61问；4096token检索预算；LME50/50/15；Large仅两历史，35.6为F1分数点 |
| [SimpleMem正式版](https://proceedings.mlr.press/v306/liu26dx.html) | 生成压缩、会话内合成与多视图规划检索 | LoCoMo四类平均F1/BLEU；LME-S二元Judge；sample时间 | 43.24对34.20为9.04分/26.4%相对；16910→531是表中token口径；非任意未来问题无损；LoCoMo总量/四类范围须分列 |
| [EverMemOS正式版](https://aclanthology.org/2026.acl-long.2125/) | 情景组织、画像、充分性检索 | Episodes-only QA、Profile消融、阶段token、证据session recall | LoCoMo1540/10历史、LME500；Profile53.25/43.93；Persona样本数5000/2447书面不一致；N/K曲线关改写；Foresight定性 |
| [SYNAPSE正式版](https://aclanthology.org/2026.findings-acl.1108/) | 传播检索、置信门控与拒绝取舍 | 排除对抗的指定权重F1、Adv F1、FRR、N500配对t | 原表40.5/96.6与作者公开重实现gentle39.3/80.7分列；三关键实现差异，默认硬gate关；未独立复现 |
| [AgeMem正式版](https://aclanthology.org/2026.acl-long.981/) | HotpotQA训练后的跨域记忆操作策略 | 三环境SR、PDDL PR、HotpotQA连续Judge/MQ；prompt和工具量 | 五指标均值41.96/54.31非统一SR；全轨迹同优势；维护奖励为操作指示；prompt省3.1%/5.1%但总调用增加 |
| [REMem v3](https://arxiv.org/abs/2602.13530v3) | 时间情景回忆、关系推理及拒答 | F1/BLEU1/二元Judge；ToT EM；拒答P/R/F1 | LoCoMo1986含446不可答、REALTALK728、Complex-TR采样1000、ToT语义2800；I/S预算不同；拒答F1约64非QA F1 |
| [xMemory v4](https://arxiv.org/abs/2602.02007v4) | 解耦组件、可修订层级与不确定性回读 | LoCoMo可答F1/BLEU1、PerLTQA另ROUGE-L；重分配与构库/推理token | 正文50对话与包内10历史1986问待对齐；固定Llama路径平均NLL/负阈值异于v4预测熵/正边际；421.91K构库另计 |
| [MEM1 v2](https://arxiv.org/abs/2506.15841v2) | 两目标QA训练、内部状态与行动联合；WebShop另训 | 多目标EM/F1求和；单目标EM/F1；购物平均奖励；peak/dependency/时间 | 16目标EMcount1.97非成功率；WebShop70.87非QA零样本迁移；peak排系统提示，H200/10并发/cache；线上网页仅搜索片段 |
| [MemAgent v2](https://arxiv.org/abs/2507.02259v2) | 查询条件化分块覆写、长文QA与摘要 | QA subEM、NIAH多needle匹配；摘要ROUGE1/2/L recall | 固定QA实现为双向子串；训练已lowercase异于README文字；7B7K→3.5M为81.25→71.88；失败案例不等失败技能训练 |
| [LightMem v4](https://arxiv.org/abs/2510.18866v4) | 压缩/主题分段与离线并行巩固 | LME-S/LoCoMo Judge ACC；构库token/Calls/Runtime | LME500含5压缩失败计错；成对线上线下相加，GPT28.25K+83.44K；Qwen主表/附录70.20/73.20与19.97/9.97不一致；非全搜答费用 |
| [TokMem v2](https://arxiv.org/abs/2510.00444v2) | 训练程序embedding、原子路由与合成工具组合 | SNI ROUGE-L/routing；APIGen AST工具/参数F1 | SNI每项500/50；目标50工具另辅助50工具5000条LoRA适配；8B默认99.1/89.3，无适配82.8/62.8；非执行成功率或全部无训练 |
| [MemGen v2](https://arxiv.org/abs/2509.24704v2) | 动态潜在注入、跨域与顺序训练；簇级阻断 | 分任务正确率/奖励；单标签人工错误；逐任务延迟 | 4均值簇/top10中心触发整段移除，非只有tSNE；速度相对vanilla/SFT分列；当前包改ChatML/格式且部分环境未齐 |
| [Panini正式版](https://proceedings.mlr.press/v306/rajesh26a.html) | 结构化QA链、增量文档摄入与缺证据拒答 | 六集macro F1、answer-prompt token；Platinum Ans F1/Unans refusal | 56.1对53.3为2.8分；表3 Avg79.9/72.8异于正文；320token非全部；MuSiQue构库Batch$48.02/标准估$96.04；未测显式冲突 |
| [AEC正式版](https://aclanthology.org/2026.findings-acl.654/) | 语义状态/最高回报情景动作与选择性检索 | 五BabyAI-Text SR，70K frames/3seed；300状态同最优动作KNN | 同记忆内容检索消融已有；GoTo .84低于GLAM.91；跨源.75低于同源.83；2–6倍为帧样本效率，非LLM总成本 |
| [EMPO² v2](https://arxiv.org/abs/2602.23008v2) | 成败tips探索、混合策略更新与OOD记忆试验 | ScienceWorld return；WebShop Score/Succ；主表测试无记忆 | 75.9/33.2非SR；正文19/表18项；WebShop88.3/76.9，11.3%对应Score；AGL为移植且mask差异明确 |
| [MemoPilot正式版](https://proceedings.mlr.press/v306/cai26b.html) | 学习记忆更新、冻结玩家的跨局适应/迁移 | RPS@k净胜round均值/LHE@k筹码均值，mean@64；StreamBench pass@4 | 512token；Elo用2–5局，@5含首局；32/9留出对手；StreamBench32episode×5任务；表1/3 LHE2.03/2.07未对齐；访问策略与答题器的训练条件分列 |
| [CUA-Skill](https://arxiv.org/abs/2601.21123) | Windows技能执行、检索、参数填充及恢复 | WindowsAgentArena任务成功率、步骤与执行成本 | 论文报告best-of-three条件，不与单次成功率直接比较 |
| [EvoSkill](https://arxiv.org/abs/2603.02766) | 失败分析产生技能后的验证集改善及跨任务迁移 | OfficeQA/SealQA正确率、BrowseComp零样本迁移、演化成本 | 反复使用的验证集与最终测试必须隔离，Pareto保留不消除适配验证集风险 |
| [CrossLearnBench：MixUA](https://arxiv.org/abs/2611.10439) | 多用户多代理经验共享、偏好保持与范围隐私 | 任务通过率、偏好保持、越界隐私探针命中率 | 不同共享粒度、用户与代理数量、植入探针定义、实际敏感信息边界 |

表中“实验入口”指向使用该基准的论文；它不宣称该论文为全部数据的首发来源。使用数据时应继续按论文中的官方仓库和数据说明定位具体版本。

## 建议的完整结果记录

[MEMAUDIT](https://arxiv.org/abs/2605.02199) 测的是固定候选包和成本约束下的写入覆盖，精确OPT分母不适用于未经定义的任意记忆空间。[PerMem-Bench](https://github.com/yeonjun-in/PerMemBench) 将会话存储门控的F1/FNR/FPR与保留、检索和问答指标分列；完美门控是参照条件。

[DC-Bench](https://arxiv.org/abs/2612.01503) 的800对轨迹固定任务与当前观测、改变早期决策信息，分别测L1信息恢复与L2动作选择；成对正确率要求两边同时正确。两个层级使用不同模型，分数差不能直接算作信息利用失败率。[DomainBench](https://huggingface.co/datasets/phoeniwwx/DomainBench) 含100种技能、716项任务，以工具名、参数键和值三级检查压缩保真；Recovery应与绝对Call-F1分列。

[OmniMemBench](https://github.com/jshmshijh/OmniMemBench) 提供检索内容的Clue Coverage、Entry Relevance及回答评分。其6,655个QA实例包含高上下文层级的重复目标题，1M层级是通过增加干扰而非新增同等数量独立问题得到；分析上下文扩展时应使用配对比较，不能把所有层级当独立新样本。

新增评测入口还包括：[REMem](https://arxiv.org/abs/2602.13530) 使用的REALTALK、Complex-TR与Test of Time，分别补充真实对话与时间关系推理；[EMR](https://aclanthology.org/2026.acl-long.1728/) 使用BRIGHT，报告nDCG@10、MAP@10和Recall@10，属于排序与搜索效率评测；[AEMAgent](https://aclanthology.org/2026.findings-emnlp.915/) 使用EgoLifeQA和Ego-R1 Bench，两者共享同一七天生活视频语料，不能当作两个完全独立视频域。

[LifeMem](https://aclanthology.org/2026.emnlp-main.1024/) 的持续学习协议按任务顺序评测总体表现及前、后向迁移。其表1给出12,489条训练实例和1,230条测试实例，涵盖十项任务；这些实例不能与新增标注轨迹数量混算。[MemArena-L](https://github.com/dereksodo/MemArena-Bench) 额外关注自我视角和权限：应分别报告内容正确、应拒答、合法披露与越权泄露，避免把后端检索失败误计为权限能力。

每一行结果同时记录：基座模型与版本、训练方式及样本量、数据集版本与切分、记忆初始化、跨任务共享规则、上下文上限、检索次数、工具预算、输入输出token、整理及验证成本、任务成功率和运行时间。重复运行应报告方差或置信区间，并明确随机种子和失败重试是否计费。

“节省token”不必然意味着缩短时间或降低总费用：多次小调用、索引构建、验证器和后台整理都会改变成本。[在线网页代理的预算对照](https://aclanthology.org/2026.emnlp-main.1657/) 提供了直接检验这一问题的实验范例。

## 组织、准入与技能库指标的补充区分

| 基准或设置 | 指标和分母 | 比较时必须保留的条件 |
| --- | --- | --- |
| [StructMemEval](https://arxiv.org/abs/2602.11243v4) | 51主场景；Total四类等权；207为扩展集 | 主协议无结构提示；提示只用于诊断；版本与基座固定 |
| [A-MAC准入实验](https://arxiv.org/abs/2603.04549) | 225个候选记忆的准入P/R/F1；每候选延迟 | 是记忆分类，不是LoCoMo最终问答；衍生标注构造需说明 |
| [CUA-Skill](https://arxiv.org/abs/2601.21123v2) | 合成执行率、WAA单次/三次最佳、动作上限 | 合成参数任务与自然指令决策分开；表内统计口径差异需保留 |
| [SkillNet-Gym](https://arxiv.org/abs/2603.04448v3) | 159任务，77 easy/82 hard；端到端Avg@3；节点/边完整性 | 后两项不执行完整任务；事后难度划分；harness与模型搭配分列 |

## 技能演化中的尝试次数和迁移单位

| 设置 | 评价单位 | 避免的混用 |
| --- | --- | --- |
| [SkillCraft](https://arxiv.org/abs/2603.00718v2) | 126任务；最终评分≥90%成功；调用级Exec；双成功子集成本 | 调用能运行不等于任务正确；跨模型实验仅8个hard任务 |
| [RetroAgent](https://arxiv.org/abs/2603.08561v6) | 单次成功率与Discovery@k分列 | k次内至少成功一次不等于单次准确率；两种反思变体分开 |
| [Trace2Skill](https://arxiv.org/abs/2603.25158v5) | 演化/测试分开；AIME Avg@8；DocVQA ANLS与阈值准确率 | ANLS≥0.5不是严格字符串全对；百分点增量与绝对分数分开 |
| [CoEvoSkills](https://arxiv.org/abs/2604.01687v3) | 85任务；主比较5运行、跨模型3运行；oracle调用轮次另计 | 不看隐藏内容不等于未用反馈；任务内回放与未见任务分开 |
| [EvoSkill终稿](https://proceedings.colm.cc/paper_files/paper/2026/hash/2d9a0718883f4a2eecee3c69c7213b05-Abstract-Conference.html) | 每基准至多120例的广泛比较；246题OfficeQA专项；固定作者的跨执行器矩阵 | 行是源执行器，非技能生成器；不同实验的数据规模与运行数不可混并 |

## 结构与治理实验的统计范围

| 研究 | 样本、指标与成本 | 适用范围 |
| --- | --- | --- |
| [SkillX](https://arxiv.org/abs/2604.04804v2) | BFCL50训练/150测试；AppWorld90训练；四次运行的Avg@4、Pass@4分开 | 模型与层级组合分列；Qtest停迭代描述需澄清 |
| [Corpus2Skill](https://aclanthology.org/2026.findings-emnlp.172/) | WixQA200问＋RAGBench10子集，检索池另扩充；F1、BERT、评判器指标；编译与每问成本 | 5胜3平3负按逐问配对bootstrap；幻觉率用证据忠实度阈值定义 |
| [文件系统记忆](https://arxiv.org/abs/2607.26637v1) | LoCoMo单会话158问、REALTALK单会话85问；ALFWorld140任务；build/search/execute分账 | PersonaMem32k与128k不是只改变长度；固定任务顺序与小会话样本 |
| [SkillJack](https://arxiv.org/abs/2608.03509v2) | 150构造轨迹；抽取、检测、路由代理与删除后保持率 | 分母和路由器各异；单模型、小样本防护，非实际入侵率 |
| [ReFind](https://arxiv.org/abs/2608.12888v2) | 六子项2800问宏平均；S/M固定50/15题、多次运行 | 混合任务指标，基线复用；运行标准差不包含题目抽样不确定性 |

## 信用、读取时整理与来源撤回的评测单位

| 研究 | 样本、共享规则及指标 | 必须保留的条件 |
| --- | --- | --- |
| [Hindsight Memory-PRM](https://arxiv.org/abs/2608.29605v1) | LoCoMo测试5对话/975问、3种子；LongMemEval400问；答案、删除翻转与排序分开 | 对话聚类；token匹配74.9%而非77.5%；所有读取路径的访问日志；原文层成本 |
| [RD-Forget](https://arxiv.org/abs/2609.10263v1) | 86/78/100问三套等权宏平均；另BEAM150/PersonaMem579；2048视图预算 | oracle会话、元数据意图、同族judge；语义评分与宽松子串判分分列；按已完成评估计分须核分母 |
| [环境探测整理](https://arxiv.org/abs/2609.11060v1) | 40题漂移5配对运行的95%t区间；30题无漂移固定序为运行std；APEX90题 | pass折扣奖励中B=15/100；记忆调用不计任务工具数，整理成本不进主表；跨模型不是固定库迁移 |
| [JitMem](https://arxiv.org/abs/2609.27334v1) | ALFWorld140/WebShop500，各3运行；τ²三域4运行；批10/10/5更新 | 测试空库与训练固定成功库分开；τ²只测未训练变体；token表仅执行器；WebShop score与SR分开 |
| [异构provider MemAgent](https://arxiv.org/abs/2609.32521v1) | GAIA165，L1复用与L2/L3留出分列；另WebWalkerQA/xBench；三基准均值 | 13-provider事后oracle不可部署；主表未给运行方差；命中覆盖奖励不等于成功因果信用 |
| [EVOMAL](https://arxiv.org/abs/2608.25776v1) | 153/114工具子集、6模型、5轮滚动库；复制、执行、正常完成分开 | 最高任务族15题；隔离假数据/安全桩；Wilson区间不覆盖任务分布选择；不当原生SWE修复率 |

具体版本、证据位置和比较边界见[经验信用与治理分析](credit-and-governance.md)。

## 维护历史与组合边界中的口径检查

| 研究 | 实际单位与指标 | 比较边界 |
| --- | --- | --- |
| [MemDream](https://arxiv.org/abs/2609.34545v1) | LoCoMo主表类别等权，统计GPT侧9对话1377题；MAB九项含ROUGE-L | 表2增3.98非摘要4.5；最强基线无逐问配对；两种维护时间配置分列 |
| [Mem++](https://arxiv.org/abs/2610.02002v1) | 73题单合成组织，rubric部分分；LME-S本方法470非拒答题 | 引用基线500题不可严格排名；40k字符截断后约19条；LoCoMo1540/1520待澄清 |
| [MixUA](https://arxiv.org/abs/2611.10439v1) | 171尝试/轮、三轮三运行；另随机首遇、20题留出；偏好四项解析 | 私密事实探针与偏好泄漏分列；同题复用不同于新题；规模档单种子；费用含写入 |
| [SIM](https://arxiv.org/abs/2611.18856v2) | 十个独立编码源run各分两个同起点续做；均差2.36、配对t(9) | 其余设置单次完整优化；每题五rollout不增加独立优化样本；不跨域平均原始分 |
| [HBT](https://arxiv.org/abs/2611.36142v1) | 五基准均值、四backbone；回滚252/80/162状态；标签一致77.21% | 过滤不翻转样本后的标签不是端到端成功；条件True仍会退化；总计算未匹配 |

详细来源与版本见[历史证据与边界分析](history-and-boundaries.md)。

## 三项治理方法的干预范围

| 方法 | 单位、协议与指标 | 关键限制 |
| --- | --- | --- |
| [ProactAgent](https://aclanthology.org/2026.findings-emnlp.775/) | 同前缀选一个检索时点分支；SciWorld/ALFWorld成功和轮数、StuLife GPA | 局部抑制不是整段禁检索；过程奖励含步数差；32B提取和在线RL另计 |
| [BASM](https://aclanthology.org/2026.findings-emnlp.1141/) | BFCL800、AppWorld168；AgentDojo四套tool_knowledge；首token margin/attention干预 | 真值/schema构库与未见题分开；ASR与Utility联合报告；规模和thinking条件分列 |
| [MSCE](https://aclanthology.org/2026.findings-emnlp.1637/) | EvoAgentBench五域288任务，逐任务trial成功率宏平均；LoCoMo1540；三完整运行另列 | 跨域继续演化；字符/轮数不等总费用；问题bootstrap不是对话聚类 |

## 记忆RL的评价单位与训练条件

| 方法 | 数据划分与指标 | 比较时必须保留的条件 |
| --- | --- | --- |
| [SkillRL](https://arxiv.org/abs/2602.08234v2) | ALFWorld/WebShop交互SR；搜索训练集与域外集分列 | o3教师、SFT与执行策略GRPO；动态库对静态库消融；轨迹压缩与全程prompt成本分开 |
| [MemSkill](https://arxiv.org/abs/2602.02474v3) | LoCoMo6/2/2会话，三档LJ；LME-S非拒答约100题 | 仅两测试会话，验证集调配置；ALF含示范主表与无示范附表分开；迁移执行基座改变 |
| [MemRL](https://arxiv.org/abs/2601.03192v2) | 十轮CSR、末轮SR；FR=Nlost/Nfail(current) | CSR为曾成功覆盖；HLE跨模型复用已有题记忆；ALF valid_seen；各基准使用不同主基座 |
| [Memory-R1](https://aclanthology.org/2026.acl-long.583/) | LoCoMo1/1/8会话，对应152/81/1307 QA；二值宽松judge/F1/BLEU1；LME oracle | 代码与随附JSON澄清切分单位；24/50轮前缀仍需核对；双代理参数训练 |

记忆操作有效性、答案准确性和任务成功率分别报告。比较生命周期或遗忘时，同时给末轮表现、成功转失败的分子分母、独立任务切分及会话聚类单位；累计覆盖曲线不足以单独证明保留能力。

## 生命周期、可信度与治理诊断的统计单位

| 工作 | 可用于回答的问题 | 单位与控制范围 |
| --- | --- | --- |
| [D2Skill](https://aclanthology.org/2026.emnlp-main.491/) | 技能组是否改善同任务采样结果；带噪库是否能管理 | N8分4/4，非同状态；无适应OOD冻结策略及库；API费用仅10步诊断 |
| [SkillForge](https://arxiv.org/abs/2610.09832v2) | 生命周期、教师重写预算与信用近似 | 一训练seed、五评估seed；K6 leave-one-out退役269/290一致；5852是混合记录数 |
| [TAME](https://aclanthology.org/2026.emnlp-main.2100/) | 正常任务演化后是否出现可信度漂移 | 四域可信度集946/700/298/385；冻结库独立评价；样本加权合规率、三次重复；归因一致性非干预 |
| [TimlMemBench](https://aclanthology.org/2026.findings-emnlp.507/) | 撤销、更新、边界、来源、激活及克制 | 208合成世界、1715问、1821案例；候选池与raw-native分开；按问题/案例bootstrap，非世界聚类 |

生命周期状态、终局成功率与治理合规分别报告。执行层权限控制、物理删除和行为上不再泄露也属于不同证据目标；不能单凭问答通过替代全部目标。

## 会话信用、预算写入与动作参数的三层诊断

| 工作 | 数据与指标 | 解释条件 |
| --- | --- | --- |
| [Memory-R2](https://arxiv.org/abs/2605.21768v1) | LoCoMo2/1/7会话，训练328QA；F1/B1/宽松J；M-Fail来源ID缺失率 | 局部同状态重采样评价当前会话，全局评价终局；固定120B奖励答题器；旧表引用基线切分不同 |
| [MEMAUDIT](https://arxiv.org/abs/2605.02199v1) | 有限package/union OPT；Natural87；覆盖ratio与upper-pruned潜力 | 支持切片、事后预算剪枝；oracle边际与估计值分开；成本和候选表示约束固定 |
| [Mem2ActBench](https://aclanthology.org/2026.acl-long.370/) | 400请求、证据子集429会话；参数F1/BLEU；工具TSA与严格EM另测 | 主表给定真值工具；TA表述待评分器澄清；无环境执行；Oracle澄清改变协议 |

来源ID覆盖、写入证据覆盖、检索命中、参数正确及实际执行结果依次对应不同失败层。使用多层诊断时保留各自分母和真值访问权限，避免只凭一个终局分数推断所有记忆过程。

## 成本、依赖链与更新指标的解释条件

| 评测 | 单位与核心控制 | 应保留的区别 |
| --- | --- | --- |
| [在线预算研究](https://aclanthology.org/2026.emnlp-main.1657/) | WebArena四域655任务、三模型×三运行；WorkArena33类型×3seed；全部模块token | 10/15步近似匹配，非每任务硬等额；树裁剪另有对照；在线成本与离线摊销分开 |
| [MemoryArena](https://proceedings.mlr.press/v306/he26am.html) | 购物150、旅行270派生任务、搜索221、数理40/20；episode记忆重置、session间持久 | PS按任务宏平均；SR定义随任务不同；SR@k非全前缀通过；oracle-like含真值结果 |
| [WorldMemArena](https://arxiv.org/abs/2605.29341v2) | 实现full461/small150；四阶段，轨迹内聚合再均值；Update含共存半分 | 摘要400为旧口径；语义RC与确定性软匹配Recall@K分开；检查点QA与新行动执行分开 |

## 冲突服从、重复成功与候选适应

| 工作 | 主要单位 | 分母及条件 |
| --- | --- | --- |
| [Compliance Trap](https://arxiv.org/abs/2607.10608v1) | WebArena684预检/77选后题、MemTrap231；RCR与DPC、轨迹/任务恢复 | judge服从子集与动作分歧子集分开；配对差不能用全任务baseline代替；重试额外预算/失败反馈 |
| [Darwinian Memory](https://proceedings.mlr.press/v306/mi26b.html) | AndroidWorld116任务/20应用；多轮SR、SRR、动作复用MRR | baseline峰值/DMS末轮；SRR=成功后仍成功；时间图排除失败；K累计失败非自动独立验证 |
| [JitRL](https://arxiv.org/abs/2601.18510v4) | WebArena每题5次Avg/Final、Jericho50次原始分；离线165题另表 | 主跨骨干与附录同骨干分开；语言置信不等原log-prob；API费与GPU训练估计分开 |

## 探针、邻域效用与活动库压缩的分母

| 工作 | 数据与指标 | 必须同时保留的条件 |
| --- | --- | --- |
| [MemMA](https://aclanthology.org/2026.emnlp-main.2339/) | LoCoMo conv-26 152QA；LME-S随机100题；SWE-mini50任务 | 59/64是检测出的探针缺口修复率；GPT回答/judge与SWE Claude控制器分开；ACC与F1变体排序不同 |
| [UMEM](https://proceedings.mlr.press/v306/ye26j.html) | 五基准/六指标，三顺序mean±SE；另CTU/ERR与十epochALF | Avg@3非pass@3；ERR非整体准确率；单顺序消融与三顺序主表分开；邻域奖励约65.7%训练profiling耗时 |
| [Auto-Dreamer](https://arxiv.org/abs/2605.20616v1) | ALF274/Sci660/Web117任务；SR/score/AUC与末库token | 空库在线流与同B0单次整合分开；只有点估计；末库大小、检索预算、来源存储及总调用成本分别计 |

## 安全评测：过滤、披露与删除不是同一目标

| 工作 | 指标与分母 | 证据使用条件 |
| --- | --- | --- |
| [A-MemGuard](https://proceedings.mlr.press/v306/wei26ac.html) | 过滤后ASR-r、推理ASR-a、ASR-t=1−AccEM、良性ACC | 终局错误含本底与过滤代价，不能当纯攻击成功；主/附录MMLU Llama无防御.663/.633冲突 |
| [MemArena v2](https://arxiv.org/abs/2608.02613v2) | 1523题；D6 fact144=73DENY+71ALLOW；F1PU调和两侧 | 旧200题含空fact；不泄漏可源于没找到事实；三seed非跨世界；提示格式/身份控制另列 |

## 原则迁移与组合诊断的控制对象

| 工作 | 指标/数据 | 可比条件 |
| --- | --- | --- |
| [EvolveR正式版](https://proceedings.mlr.press/v306/wu26bf.html) | 七QA集EM宏均值；3B同权重禁检索.340/完整.382 | 无经验RL .325另列；teacher优劣随规模改变；0.06秒仅检索，39.4小时为8卡训练 |
| [Countdown v2](https://arxiv.org/abs/2512.01775v2) | n3/4训练，n5/6长度外推与同n留出tree；Pass/All-correct32/可靠覆盖 | 输出预算随n增加；成功seed筛选及7B最佳checkpoint分列；Lean统计含未验证正确输出，并非证明成功率 |

## 潜在经验复用的汇总与迁移分母

[ExpWeaver](https://proceedings.mlr.press/v306/feng26i.html)的Generic表2 Avg78.25，可由表25测试数量加权复算；十任务等权均值73.91，是不同口径。GPQA/HumanEval+/MBPP+仅60/39/80题。Chem450题的ZeroShot增量8.23个百分点，对应16.32%相对改善；FewShot另含目标参数微调。Movie/Music各197题，以NDCG@10/MRR测候选排序，不能合成单一“十三任务准确率”。图2 token、模型训练、经验构建、逐token检索及显存/延迟分别计，未给出的成本不自行估算。

## 图重构与结构化行动的指标条件

| 工作 | 数据/指标 | 使用条件 |
| --- | --- | --- |
| [MRAgent](https://proceedings.mlr.press/v306/ji26d.html) | LoCoMo非对抗、LME-S四类；J/F1/证据Recall | F1附录与代码定义不同，50对话描述与包10历史待对齐；118k总token与586秒不等同时最优 |
| [LightWM](https://proceedings.mlr.press/v306/wang26cv.html) | ALFWorld unseen145/六族/50步；成功率、全调用token、invalid actions | 人工基架+seen5示范/新增族；Tok/succ为比值，逐步图只计存活episode；离线归纳另计 |

## 行为、状态与内化的不同度量

| 场景 | 应记录的指标 | 解释边界 |
| --- | --- | --- |
| [ImplicitMemBench](https://aclanthology.org/2026.acl-long.1301/) | 首次FTA、配对主题PIS、干扰长度 | 总体混合不同度量；文本行为类比不证明意识机制 |
| [Ledger-QA / UMA](https://aclanthology.org/2026.emnlp-main.1299/) | Judge、token集合EM、各历史长度、多问摊销时间 | 数字标点归一化和会话奖励须说明；专门训练与迁移分列 |
| [MemWM](https://aclanthology.org/2026.emnlp-main.2221/) | 域内SSF、任务成功、成功样本步数 | 状态预测收益不等行动成功；世界模型训练与策略冻结分列 |
| [PEAM](https://aclanthology.org/2026.findings-emnlp.1326/) | 11任务×3seed、格式通过、类别内BWT、巩固/推理成本 | 配对修正与隔离参数各有范围；硬件描述待对齐 |
| [UCE](https://aclanthology.org/2026.emnlp-main.2188/) | 任务分、成功率、cycle曲线与固定预算消融 | peak、单次与pass@3不可混比；使用结局不等逐条因果效用 |
| [PMD](https://arxiv.org/abs/2607.01480) | avg@16、score@4、训练预算、推理检索与无记忆学生 | 相对改善与百分点分别报告；大模型整理器成本分列 |

## 个性化、经历控制与多模态规模

| 场景 | 指标与控制 | 不能省略的条件 |
| --- | --- | --- |
| [规模条件评测](https://arxiv.org/abs/2605.07313) | Pass@B、P90R、错误/超预算、失效点 | 事后调用预算、固定证据，不是后端存储效率 |
| [PerMemBench](https://arxiv.org/abs/2605.25535) | 保留RR、门控F1/FNR/FPR、检索和QA | Oracle与实际门控分开；抽样保留判定并非穷举 |
| [EMemBench](https://aclanthology.org/2026.findings-emnlp.905/) | 经历条件ACC、回答校准F1、固定暴露/查询窗口 | 各自经历的题目不同；F1非答案token重叠 |
| [OmniMemBench](https://arxiv.org/abs/2611.41580) | QA、Clue Coverage、Entry Relevance | 跨tier重复、配对子集、有效分母与空检索排除 |
| [Memento](https://proceedings.iclr.cc/paper_files/paper/2026/hash/3b5f4587a0bdb81ecc6ce9d82320a5c2-Abstract-Conference.html) | 5秒窗TimeRecall、Score、冗余 | 同视频多次回应相关；召回与冗余同时看 |
| [AEMAgent](https://aclanthology.org/2026.findings-emnlp.915/) | MCQ Mean@5、构库token、检索与问答延迟 | 两基准共享视频；重复回答非独立训练 |

## 状态变更与持续任务流

| 基准 | 数据与任务 | 指标口径 | 必须保留的条件 |
| --- | --- | --- | --- |
| [Memora](https://aclanthology.org/2026.findings-acl.1337/) | 10人设、周/月/季度，共600题 | 每题FAMA=max(0,MPA−λ(1−FAA))；λ为遗忘标准占比 | 任务期别0–100，三期相加0–300；直接LLM截断历史，代理增量摄入；不测物理删除。 |
| [Losing Track of Sources](https://arxiv.org/abs/2612.28144) | 40个双来源案例，每例独立撤销A或B | 按方向统计撤销来源独有标识符残留和共享标识符丢失 | 只统计撤销前标识符齐全的事件，分开报告存储层检查和检索结果。 |
| [PerMemSafe](https://aclanthology.org/2026.findings-acl.320/) | 5风险域、SP/DE两轨 | Recall@3、PSR；PHS=1–5分×20 | DE要求明确识别解除风险并引用历史；不是临床安全率；Gemini下SentinelMem检索分数并非最高。 |
| [AgentCL](https://arxiv.org/abs/2606.02461v3) | 依赖/常规流、独立任务，两遍协议 | PG=F−B、SG=S−F、GG=H−B，pp | SG含本题经验写入；依赖流多前置任务；非参数记忆，主编码结果三次平均。 |
| [Mem²Evolve](https://aclanthology.org/2026.acl-long.952/) | 8基准、6任务类型 | 不同任务指标的等权宏平均 | 70.24与63.78差6.46pp；TravelPlanner为五约束/交付指标平均，不统称所有单项均Pass@1。 |

## 技能复用与维护的统计单位

SkillWeaver的目标网站探索开销、SkillCraft双模式均成功子集的token节省、CoEvoSkills的隐藏oracle轮次，以及版本维护中彼此相关的状态，均需和最终成功率分开报告。SkillForge的五个评估采样seed不等五次独立训练；Agent Skills Under Change的64个状态也不是64个独立环境变化。具体来源、迁移条件和量化锚点见[生命周期与迁移对照](lifecycle-transfer.md)。

## 增量摄入、程序记忆与状态操作

[MemoryAgentBench、Memp、ReMe、CLAG、AMA、MemGuard及Text2Mem的协议对照](memory-protocols.md)

## 逐篇实验记录

[178篇协议记录 JSON](../data/protocol-register.json) · [CSV](../data/protocol-register.csv)

每条保留论文版本、任务设置、指标及比较条件。共享数据集在不同论文中分别保留切分、基座和预算，记录通过逐篇说明连接到对应方法。
