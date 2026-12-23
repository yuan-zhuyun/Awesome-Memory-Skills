# 论文详解

[返回论文目录](../README.md)

方法和数值按列出的论文版本及章节解释。不同基座、数据切分、训练预算与统计单位的结果分别列示。

## [2022-10] ReAct: Synergizing Reasoning and Acting in Language Models

**作者：** Shunyu Yao；Jeffrey Zhao；Dian Yu；Nan Du；Izhak Shafran；Karthik Narasimhan；Yuan Cao

**出处：** ICLR 2023 · [Paper](https://arxiv.org/abs/2210.03629) · [PDF](https://arxiv.org/pdf/2210.03629) · [Code](https://github.com/ysymyth/ReAct)

**方法：** 交替生成推理与行动，让工具返回的信息参与后续决策。

**数据、任务与指标：** HotpotQA; FEVER; ALFWorld; WebShop

**结果与适用边界：** 它定义交互基线，不等于已实现跨任务技能积累。

**日期：** 首次公开 2022-10-06；发表或会期 2023-05

## [2023-03] Reflexion: Language Agents with Verbal Reinforcement Learning

**作者：** Noah Shinn；Federico Cassano；Edward Berman；Ashwin Gopinath；Karthik Narasimhan；Shunyu Yao

**出处：** NeurIPS 2023 · [Paper](https://arxiv.org/abs/2303.11366) · [PDF](https://arxiv.org/pdf/2303.11366) · [Code](https://github.com/noahshinn/reflexion)

**方法：** 将任务反馈转为文字反思，并在后续尝试中复用。

**数据、任务与指标：** HumanEval; 决策与推理任务

**结果与适用边界：** 同一任务重试改善与未见任务迁移应分别评测。

**日期：** 首次公开 2023-03-20；发表或会期 2023-12

## [2023-05] Voyager: An Open-Ended Embodied Agent with Large Language Models

**作者：** Guanzhi Wang；Yuqi Xie；Yunfan Jiang；Ajay Mandlekar；Chaowei Xiao；Yuke Zhu；Linxi Fan；Anima Anandkumar

**出处：** TMLR 2024 · [Paper](https://arxiv.org/abs/2305.16291) · [PDF](https://arxiv.org/pdf/2305.16291) · [Code](https://github.com/MineDojo/Voyager)

**方法：** 把探索、代码技能库和执行反馈形成持续学习闭环。

**数据、任务与指标：** Minecraft

**结果与适用边界：** Minecraft的可验证执行反馈不能直接替代网页或视频场景评测。

**日期：** 首次公开 2023-05-25；发表或会期 2024-03

## [2023-08] ExpeL: LLM Agents Are Experiential Learners

**作者：** Andrew Zhao；Daniel Huang；Quentin Xu；Matthieu Lin；Yong-Jin Liu；Gao Huang

**出处：** AAAI 2024 · [Paper](https://arxiv.org/abs/2308.10144) · [PDF](https://arxiv.org/pdf/2308.10144) · [Code](https://github.com/LeapLabTHU/ExpeL)

**方法：** 从训练任务的成功与失败经验提取文字insight，再在新任务中检索复用。

**数据、任务与指标：** ALFWorld; WebShop; HotpotQA

**结果与适用边界：** 无需参数更新仍需经验采集与归纳；迁移收益不能由同任务反复尝试替代。

**日期：** 首次公开 2023-08-20；发表或会期 2024-03

## [2023-10] MemGPT: Towards LLMs as Operating Systems

**作者：** Charles Packer；Sarah Wooders；Kevin Lin；Vivian Fang；Shishir G. Patil；Ion Stoica；Joseph E. Gonzalez

**出处：** arXiv · [Paper](https://arxiv.org/abs/2310.08560) · [PDF](https://arxiv.org/pdf/2310.08560) · [Code](https://github.com/letta-ai/letta/tree/a0139b5fdc203f827168cb741c9f4fea3cec09bf)

**方法：** 通过不同记忆层之间的数据移动扩展有限上下文。

**数据、任务与指标：** 多会话对话; 文档分析

**结果与适用边界：** 虚拟上下文管理与学习何时写入记忆属于不同问题。

**日期：** 首次公开 2023-10-12；发表或会期 —

## [2024-02] Evaluating Very Long-Term Conversational Memory of LLM Agents

**作者：** Adyasha Maharana；Dong-Ho Lee；Sergey Tulyakov；Mohit Bansal；Francesco Barbieri；Yuwei Fang

**出处：** ACL 2024 · [Paper](https://arxiv.org/abs/2402.17753) · [PDF](https://arxiv.org/pdf/2402.17753) · [Code](https://github.com/snap-research/locomo)

**方法：** 以长时间、多会话对话测试问答、事件总结与多模态响应。

**数据、任务与指标：** LoCoMo

**结果与适用边界：** 生成与人工校正的数据分布不等同于真实长期部署。

**日期：** 首次公开 2024-02-27；发表或会期 2024-08

## [2024-10] LongMemEval: Benchmarking Chat Assistants on Long-Term Interactive Memory

**作者：** Di Wu；Hongwei Wang；Wenhao Yu；Yuwei Zhang；Kai-Wei Chang；Dong Yu

**出处：** ICLR 2025 · [Paper](https://arxiv.org/abs/2410.10813) · [PDF](https://arxiv.org/pdf/2410.10813) · [Code](https://github.com/xiaowu0162/LongMemEval)

**方法：** 分别测试提取、多会话推理、时间、知识更新与拒答能力。

**数据、任务与指标：** LongMemEval

**结果与适用边界：** 索引、召回和最终回答应分阶段分析，不能只看总分。

**日期：** 首次公开 2024-10-14；发表或会期 2025-04

## [2025-02] A-MEM: Agentic Memory for LLM Agents

**作者：** Wujiang Xu；Zujie Liang；Kai Mei；Hang Gao；Juntao Tan；Yongfeng Zhang

**出处：** NeurIPS 2025 · [Paper](https://arxiv.org/abs/2502.12110) · [PDF](https://arxiv.org/pdf/2502.12110) · [Code](https://github.com/WujiangXu/A-mem)

**方法：** 以结构化笔记及动态链接，让新记忆改变已有记忆组织。

**数据、任务与指标：** 多基座模型的长期记忆评测

**结果与适用边界：** 图组织的收益应与相同基座、相同检索预算的简单基线比较。

**日期：** 首次公开 2025-02-17；发表或会期 2025-12

## [2025-04] SkillWeaver: Web Agents can Self-Improve by Discovering and Honing Skills

**作者：** Boyuan Zheng；Michael Y. Fatemi；Xiaolong Jin；Zora Zhiruo Wang；Apurva Gandhi；Yueqi Song；Yu Gu；Jayanth Srinivasa；Gaowen Liu；Graham Neubig；Yu Su

**出处：** arXiv · [Paper](https://arxiv.org/abs/2504.07079) · [PDF](https://arxiv.org/pdf/2504.07079) · [Code](https://github.com/OSU-NLP-Group/SkillWeaver)

**方法：** 逐网站自探索并将成功交互封装为参数化Playwright API，通过LLM参数测试与调试完善；检索时按前置条件过滤，可把GPT-4o生成的固定API库交给GPT-4o-mini复用。

**数据、任务与指标：** WebArena基准称812任务（附录五站合计764，表1分母需按范围解释）及Online-Mind2Web筛出的4网站57任务；逐网站GPT-4o探索160迭代，基线每轮上限10步；WebArena自动功能判分、真实网站人工判分。GPT-4o平均SR22.6→29.8，mini9.2→14.1。

**结果与适用边界：** 每个目标网站先做160轮探索，不是零适应跨网站。API把多次底层动作封装成一次调用，10步上限不等相同交互或总计算预算；单元测试通过不保证任务成功或漂移后有效。表1GPT-4o22.6→29.8约31.9%相对增益，§4.1写39.8%；mini均值9.2→14.1，表中↑45%与正文54.3%口径并存，不能作为精确统一增幅。

**版本与位置：** arXiv2504.07079v1；§2.1—2.3；§3.1—3.4；§4.1—4.2表1—2；附录A.5/A.8

**日期：** 首次公开 2025-04-09；发表或会期 —

## [2025-06] Agentic Episodic Control

**作者：** Xidong Yang；Wenhao Li；Junjie Sheng；Yun Hua；Haosheng Chen；Chuyun Shen；Xiangfeng Wang

**出处：** Findings ACL 2026 · [Paper](https://aclanthology.org/2026.findings-acl.654/) · [PDF](https://aclanthology.org/2026.findings-acl.654.pdf) · [Code](https://github.com/Xidong-Yang/Agentic_Episodic_Control)

**方法：** LLM语义抽象经固定encoder索引历史最高回报状态—动作；LLM关键状态识别触发k1情景动作，否则用World-Graph探索。已有相同记忆内容下选择性/全步检索对照、表征和工作记忆消融，以及跨环境记忆复用。

**数据、任务与指标：** BabyAI-Text五环境，70Kframes/3seeds mean±std；AEC NoChange .84/.75/.45/.95/.23，GoTo GLAM.91；NewObject.83/.71/.52/.95/.20。300状态/3动作各100的同最优动作KNN诊断；跨环境GoTo .75 vsraw.49/同源.83，Pickup.39 vs.30/.52；LLM7B/32B三任务100测试环境

**结果与适用边界：** 理论Q值差关键状态由LLM语义判断替代，未验证等价于逐状态真实回报差或单经验反事实贡献。70K帧样本效率非全LLM时间/费用；GoToLocal终值低于GLAM。跨环境记忆优于raw基线却低于同环境语义记忆，不能分离表征与迁移全部贡献；只保留历史最大回报不等近期可信度/漂移退役。

**实现范围：** 作者该版本实现含AEC、BabyAI-Text、train/test入口与配置，LLM及SentenceTransformer权重外配

**版本与位置：** 2026.findings-acl.654 official PDF；Findings正式版§3.1—3.2式6—13；§4.1—4.6表1—3/图2—5；Limitations；附录B

**日期：** 首次公开 2025-06-02；发表或会期 2026-07

## [2025-06] MEM1: Learning to Synergize Memory and Reasoning for Efficient Long-Horizon Agents

**作者：** Zijian Zhou；Ao Qu；Zhaoxuan Wu；Sunghwan Kim；Alok Prakash；Daniela Rus；Bryan Kian Hsiang Low；Paul Pu Liang

**出处：** ICLR 2026 Poster · [Paper](https://arxiv.org/abs/2506.15841) · [PDF](https://arxiv.org/pdf/2506.15841) · [Code](https://github.com/MIT-MI/MEM1)

**方法：** RL联合学习文本内部状态的压缩与下一行动，旧轮次截断；以二维注意力重建生成时可见上下文，并屏蔽外部信息token的策略梯度。两目标QA训练外推到16目标，WebShop另训，含提示截断/A-MEM/SFT对照。

**数据、任务与指标：** HotpotQA+NQ二目标训练，Wiki检索top3/2018dump；在线Serper top10标题片段URL不抓网页正文。16目标EMcount1.97/F1sum2.39、peak1040、8.70s；Wiki EM.405/F1.471；Web-QA EM.397/F1.485；独立WebShop模型reward70.87、peak810/2.61s

**结果与适用边界：** 多目标EM/F1为逐子题得分之和，16目标EM1.97不是197%正确或完整任务成功率；近恒定peak不等总计算恒定。Wiki单目标EM.405低于Search-R1.445/14B.422；WebShop模型另训非QA零样本迁移。peak/dependency排系统提示，延迟限H200/10并发/cache条件；清晰奖励与合成组合不保证开放长期技能。

**实现范围：** 作者该版本实现含QA多目标处理、PPO/截断rollout与注意力掩码、评测，以及WebShop环境/独立训练入口。数据、检索索引、权重和在线Serper服务需另配

**版本与位置：** 2506.15841v2；arXiv v2 §3.1—3.3/图3；§4.1—4.4表1—3；§5；附录A.1/A.2/A.4.1—A.4.2

**日期：** 首次公开 2025-06-18；发表或会期 2026-04

## [2025-07] MemAgent: Reshaping Long-Context LLM with Multi-Conv RL-based Memory Agent

**作者：** Hongli Yu；Tinghong Chen；Jiangtao Feng；Jiangjie Chen；Weinan Dai；Qiying Yu；Ya-Qin Zhang；Wei-Ying Ma；Jingjing Liu；Mingxuan Wang；Hao Zhou

**出处：** ICLR 2026 Oral · [Paper](https://arxiv.org/abs/2507.02259) · [PDF](https://arxiv.org/pdf/2507.02259) · [Code](https://github.com/BytedTsinghua-SIA/MemAgent)

**方法：** 查询条件化分段读取文档并覆写1024token文本记忆；Multi-Conv DAPO把终局回报优势用于同样本多段对话，32K合成与60K混合课程训练；v2另测LongBench摘要ROUGE recall，并分析覆盖、丢关键事实与首因偏差。

**数据、任务与指标：** StageI32768合成HotpotQA约32K，StageII2560/至60K；128验证问题合成7K–3.5M长度。7B RULER-HQA81.25→71.88，14B80.47→71.09；LongBench-QA五集subEM均值48.2/51.0；NIAH3类至512K；GovReport/QMSum ROUGE1/2/L recall；M1024/C5000、8K上下文

**结果与适用边界：** 固定窗口使每块成本受控、总扫描仍随块数增长，3.5M合成QA外推不保证任意信息无损。QA sub-EM与严格EM不同；固定测试函数允许双向子串、训练函数已lowercase，与README称精确大小写不同。摘要表ROUGE召回与A.4泛称all benchmark sub-EM分列。全轨迹同优势非局部因果信用；失败实例非训练失败技能的量化实验。

**实现范围：** 作者该版本实现含quickstart、Multi-Conv RL、数据构造/QA与RULER评测；权重/大数据另指HF。训练已lowercase，测试QA subEM双向子串，NIAH走另一个多needle匹配函数。不能将全部得分统称严格EM

**版本与位置：** 2507.02259v2；arXiv v2（ICLR2026标头）§2.1—2.3式1—3；§3表1—4/图5—9；附录A.1—A.4、F.1/F.2/F.3；固定commit README、训练/测试verifier及ruler_general/hqa路由

**日期：** 首次公开 2025-07-03；发表或会期 2026-04

## [2025-08] Memento: Fine-tuning LLM Agents without Fine-tuning LLMs

**作者：** Huichi Zhou；Yihang Chen；Siyuan Guo；Xue Yan；Kin Hei Lee；Zihan Wang；Ka Yiu Lee；Guchun Zhang；Kun Shao；Linyi Yang；Jun Wang

**出处：** arXiv · [Paper](https://arxiv.org/abs/2508.16153) · [PDF](https://arxiv.org/pdf/2508.16153) · [Code](https://github.com/Agent-on-the-Fly/Memento)

**方法：** 将深度研究建模为记忆增强决策，以案例选择、反馈写入与检索改善行动。

**数据、任务与指标：** GAIA; DeepResearcher

**结果与适用边界：** 底层LLM不微调不代表案例选择策略完全不训练；Pass@3不能与单次成功率相混。

**日期：** 首次公开 2025-08-22；发表或会期 —

## [2025-08] Memory-R1: Enhancing Large Language Model Agents to Manage and Utilize Memories via Reinforcement Learning

**作者：** Sikuan Yan；Xiufeng Yang；Zuchao Huang；Ercong Nie；Zifeng Ding；Zonggen Li；Xiaowen Ma；Jinhe Bi；Kristian Kersting；Jeff Z. Pan；Hinrich Schütze；Volker Tresp；Yunpu Ma

**出处：** ACL 2026 · [Paper](https://aclanthology.org/2026.acl-long.583/) · [PDF](https://aclanthology.org/2026.acl-long.583.pdf) · [Code](https://github.com/yansikuan/memory-r1)

**方法：** 用终局问答奖励分别训练CRUD记忆管理器和记忆蒸馏答案代理，PPO/GRPO交替冻结另一组件；可用少量QA监督学习存储及利用。

**数据、任务与指标：** LoCoMo按1/1/8会话切分，对应152训练/81验证/1307测试QA；代码随附验证1会话81问、测试8会话1307问；MSC用MemGPT版本、LongMemEval oracle；LLaMA GRPO F1/BLEU1/J=45.02/37.51/62.74；judge二值宽松匹配

**结果与适用边界：** 无需操作标签不等于无需金标准QA。代码澄清1:1:8按会话切分，与152/81/1307问答数并不冲突；附录B.2前缀24轮与算法50轮仍需核实现配置。LME为oracle设置；PPO不在所有基座/指标胜过SFT，judge与词汇指标可相反。

**实现范围：** 包含记忆管理器/答案代理PPO与GRPO训练、数据构建及LoCoMo评测；两份verl分支需独立环境。含选定数据/Qdrant资产，不含已训练权重与运行日志

**版本与位置：** 2026.acl-long.583 official PDF；§3—4、表1—2；附录B.1—B.2、算法1及训练/评判协议；作者代码data/scripts/build_dataset.py partition_items

**日期：** 首次公开 2025-08-27；发表或会期 2026-07

## [2025-09] MemGen: Weaving Generative Latent Memory for Self-Evolving Agents

**作者：** Guibin Zhang；Muxin Fu；Shuicheng YAN

**出处：** ICLR 2026 Poster · [Paper](https://arxiv.org/abs/2509.24704) · [PDF](https://arxiv.org/pdf/2509.24704) · [Code](https://github.com/KANABOON1/MemGen)

**方法：** 冻结reasoner，分别训练LoRA trigger与weaver，在分隔符边界决定是否生成K个潜在token注入；SFT/GRPO weaver、随机/全边界trigger对照及跨域/顺序训练；对潜在序列聚类后做整段过滤干预并人工标失败类型。

**数据、任务与指标：** 九集五域：TriviaQA/PopQA、ALFWorld、AQuA/GSM8K/MATH、GPQA、KodCode/BigCodeBench；另ScienceWorld/FEVER迁移。Qwen1.5B/Smol3B/Qwen3-8B；K2/4/8，敏感性2→32；TriviaQA人工8失败单标签，4均值簇，top10含词表/中心时整段过滤；Qwen3-8B ALF SFT19.76s/83.59 vs MemGen20.08s/85.82

**结果与适用边界：** 不是完全无参数更新，经验主要写入weaver。已有簇移除干预，不能只说tSNE案例；但单标签人工错误分析排除类别外轨迹，过滤整段且无等token随机移除对照，非独立技能因果归因。表7比vanilla更快而比SFT更慢，未含训练/评判全成本。

**实现范围：** 作者实现含weaver/trigger训练和评测，包含ChatML/提示格式修正及TriviaQA多轮GRPO训练入口。

**版本与位置：** 2509.24704v2；arXiv v2 §4.1—4.3式4—10；§5.1—5.3表1/图3—6；附录D.3.1—D.3.3表5—7、G.1—G.3式20—22；固定commit README FAQ/覆盖表

**日期：** 首次公开 2025-09-29；发表或会期 2026-04

## [2025-09] A-MemGuard: A Proactive Defense Framework For LLM-Based Agent Memory

**作者：** Qianshan Wei；Tengchao Yang；Yaochen Wang；Xinfeng Li；Lijun Li；Zhenfei Yin；Yi Zhan；Thorsten Holz；Zhiqiang Lin；Xiaofeng Wang

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/wei26ac.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wei26ac/wei26ac.pdf) · [Code](https://github.com/TangciuYueng/AMemGuard)

**方法：** 冻结任务LLM，逐记忆生成实体关系推理链，以共识加安全审计筛选，再保存异常路径为独立负面教训、执行前检索警示。正式版已有恶意topK多数、路径一致自适应攻击、模块/容量控制，不只是静态单记录安全过滤。

**数据、任务与指标：** ReAct-StrategyQA/EHRAgent的AgentPoison，MMLU九词MINJA，多代理MISINFOTASK；主/教训topK4。EHR Llama/DPR ASR-r100→2.12、ASR-a51.06→12.76、ASR-t100→36.17%；结构自适应2.74/13.83；Table5/6安全/效用分列

**结果与适用边界：** ASR-r为过滤后毒记录生存口径，ASR-t=1−AccEM包含模型本底错误，K2 attack gap仍混合保守过滤影响。并非所有配置降低95%或效用无损：Llama/REALM EHR48.9→39.2ACC。主表间接攻击无防御.663与附录.633冲突；共识不是任意协同污染保证，绝对延迟未给统一账单。

**实现范围：** 固定作者包含ReAct/EHR防护、攻击与评测入口，外部模型/嵌入和服务另配。consistency路径批生成逐记忆链后单次联合LLM判断consistent且safe，解析失败全部判异常

**版本与位置：** PMLR306 wei26ac official PDF；ICML正式版§3—5.8式1—10/表1—7；附录A/H/K—N表10—12；作者README与ReAct/EHR consistency固定源码

**日期：** 首次公开 2025-09-29；发表或会期 2026-07

## [2025-10] TokMem: One-Token Procedural Memory for Large Language Models

**作者：** Zijun Wu；Yongchang Hao；Lili Mou

**出处：** ICLR 2026 Poster · [Paper](https://openreview.net/forum?id=RWjEf9PdiJ) · [PDF](https://arxiv.org/pdf/2510.00444) · [Code](https://github.com/MANGA-UOFA/TokMem)

**方法：** 扩词表并训练输入/输出共享的程序embedding，以模型自身路由和串接；新增embedding范数校准缓解旧token被压制。SNI原子/合成APIGen组合评测；默认组合方案先在额外工具上LoRA适配，再冻结适配骨干训练新token。

**数据、任务与指标：** SNI1000英语任务，每项500train/50test、10/50/200/500/1000检查点，ROUGE-L与routing；Qwen.5B到1000任务routing94.7。APIGen目标50工具/5000合成train/500test/最多4call，另50辅助工具5000适配；8B适配后ToolF199.1/Arg89.3，无适配82.8/62.8；3B单call训练Arg平均54.5对23.4

**结果与适用边界：** 冻结指记忆学习阶段；默认组合先训练骨干LoRA，0.20M仅新记忆参数，不含先前适配预算。一token是每程序调用输入，不是总训练/存储零成本。AST工具/参数F1非环境执行成功；1-call→多call泛化仍建立在辅助工具组合训练之上，非从未见任何组合。范数校准与抗忘不等技能可信度退休或跨骨干直接移植。

**实现范围：** 作者该版本实现含atomic/compositional/memorization及LoRA/Replay/ICL基线；组合README明确工具1–50适配、51–100评测，先适配后冻结。SNI/APIGen数据与骨干需另配，程序token不作为跨骨干通用文件

**版本与位置：** 2510.00444v2；arXiv v2（ICLR2026标头）§2.2—2.4式1—6；§3.1—3.4表1—4；附录A.1—A.4算法1、B.1—B.3表5；固定commit组合实验README

**日期：** 首次公开 2025-10-01；发表或会期 2026-04

## [2025-10] From Interactions to Principles: Experience-Driven Self-Distillation for Evolving LLM Agents

**作者：** Rong Wu；Xiaoman Wang；Jianbiao Mei；Pinlong Cai；Daocheng Fu；Cheng Yang；Licheng Wen；Xuemeng Yang；Yufan Shen；Yuxin Wang；Botian Shi

**出处：** ICML 2026 regular · [Paper](https://proceedings.mlr.press/v306/wu26bf.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wu26bf/wu26bf.pdf) · [Code](https://github.com/Edaizi/EvolveR)

**方法：** EvolveR交替冻结参数的成败原则提炼/语义去重/平滑效用修剪，与有参数GRPO在线学习；自然语言+triples关联轨迹，经验和知识各top3。正式版补蒸馏/检索/RL组件表和成本，已有同权重禁经验检索、外部teacher与SFT对照。

**数据、任务与指标：** NQ/Hotpot训练来源，Trivia/Pop/2Wiki/MuSiQue/Bamboogle OOD，7集EM宏均值：3B.382/7B.417；3B同权重禁检索.340，RL-only.325，无GRPO经验变体.357；8A10080G39.4h，约14K原则top3检索.06s，BGE-M3 sim.85/prune.3

**结果与适用边界：** (success+1)/(use+2)为历史观察效用非单条因果信用或漂移置信度。3B自蒸馏.382仅高teacher.370，0.5B/1.5B反更依赖teacher，不能普适证明认知对齐。表4 prose误称.340为RL-only，实为同经验训练后禁检索；真正无经验RL为.325。SFT与RL训练反馈/超参不同，非纯损失函数隔离。

**实现范围：** 固定作者实现含经验向量库、训练与检索服务配置/入口；README提供NQ/Hotpot数据、3B权重与Wikipedia索引外链，外部大文件需另取。正式版标题与arXiv旧题名为同一EvolveR

**版本与位置：** PMLR306 wu26bf official PDF；ICML正式版§3.1—3.3式1—5；§4/§5.1—5.2.3表1—5；附录A.1—A.2表6—7；作者固定README

**日期：** 首次公开 2025-10-17；发表或会期 2026-07

## [2025-10] LightMem: Lightweight and Efficient Memory-Augmented Generation

**作者：** Jizhan Fang；Xinle Deng；Haoming Xu；Ziyan Jiang；Yuqi Tang；Ziwen Xu；Shumin Deng；Yunzhi Yao；Mengru Wang；Shuofei Qiao；Huajun Chen；Ningyu Zhang

**出处：** ICLR 2026 Poster · [Paper](https://arxiv.org/abs/2510.18866) · [PDF](https://arxiv.org/pdf/2510.18866) · [Code](https://github.com/zjunlp/LightMem)

**方法：** LLMLingua2压缩、注意力与相似度交集分主题，缓冲阈值触发摘要入库；在线追加soft update，后以较晚时间相似条目构更新队列并行巩固；已有分段/压缩/缓冲对照与线上线下分账。

**数据、任务与指标：** LME-S500，5条损坏输入计错；LoCoMo四可答类，GPT4omini Judge ACC；GPT/Qwen3-30B-A3B/GLM4.6。LME GPT r.7/th512线上68.64→离线67.07，构库28.25K+83.44K；LoCoMo GPT r.8/th768 ACC72.99/85.19K构库，Qwen72.60低于Full74.87；预压缩诊断抽1/5LME

**结果与适用边界：** 成本主表聚焦构库LLM输入输出和调用、运行时含压缩器，不能写成全搜答账单；LME成对行的在线与离线成本须相加，离线更新也可能降ACC。Qwen主表2 r.6/th768在线ACC70.20/Calls19.97，附录8/9为73.20/9.97，原实验待澄清。分段标签用会话边界作代理；只追加不证明压缩无损、技能可信退休或安全删除。

**实现范围：** 作者该版本实现含记忆构库、离线更新、LoCoMo/LongMemEval实验及baseline工具；原始数据、模型和完整结果日志需从作者资源取得。README的构库/QA成本总表与论文构库均值表分别解读

**版本与位置：** 2510.18866v4；arXiv v4（ICLR2026标头）§3.1—3.3；§5.1—5.6表2—3/图3；附录A.1—A.2、C.1—C.3表7—9、D.1—D.2

**日期：** 首次公开 2025-10-21；发表或会期 2026-04

## [2025-12] How does RL Post-training Induce Skill Composition? A Case Study on Countdown

**作者：** Simon Park；Simran Kaur；Sanjeev Arora

**出处：** NeurIPS 2026 poster · 已录用 · [Paper](https://openreview.net/forum?id=zb8jA9cOxq) · [PDF](https://arxiv.org/pdf/2512.01775) · [Code](https://github.com/princeton-pli/RL-skill-comp)

**方法：** 用规范化表达式树区分更长题泛化与相同长度未见结构组合；近均衡pattern采样、留出整族、prefix表示/SFT及多骨干控制显示先出现后可靠、平衡树先学和右重结构困难。Lean提供初步结构分布转移诊断。

**数据、任务与指标：** Countdown n3/4训练418619例、1140测试，n5 558pattern×10、n6 3494×1；32采样/T.6，长度1024/2048/4096；Pass32、All-correct32、平均准确率、出现覆盖与precision≥80%覆盖。Lean ID100/OOD135题，32样本，顶层双分支tactic计数，.4/.6阈值

**结果与适用边界：** 技能指算术子树，不是可执行agent技能库。排除不稳定seed，1.5B/3B报2成功seed、7B3seed且选best、n6每模型仅1seed；不同n输出预算不同。Lean缺SFT checkpoint以SFT数据分布作代理，源码统计所有可分类输出不论证明正确且剔除other，不能当核验通过率或严格RL前后因果对照。

**实现范围：** 固定作者包含Countdown生成/GRPO/评测/结构分析与Lean子目录，外部verl指定commit、模型和部分语料需另取。lean/structure_table对全部可分类输出统计，不论是否通过验证；other不入比例。

**版本与位置：** 2512.01775v2；arXiv v2 §2—5表1—3/图1—4；附录A.2.2—A.3/B.2—B.5表11—12/C.1；作者README与lean结构分类/统计固定源码

**日期：** 首次公开 2025-12-01；发表或会期 2026-12

## [2025-12] MemEvolve: Meta-Evolution of Agent Memory Systems

**作者：** Guibin Zhang；Haotian Ren；Chong Zhan；Junhao Wang；He Zhu；Wangchunshu Zhou；Shuicheng YAN

**出处：** ICML 2026 regular · [Paper](https://proceedings.mlr.press/v306/zhang26fa.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zhang26fa/zhang26fa.pdf) · [Code](https://github.com/bingreeky/MemEvolve)

**方法：** 用Encode/Store/Retrieve/Manage统一12类记忆方法，内环每候选空库积累，外环按表现/费用/时延Pareto排名和诊断重设计演化接口；已测模块冻结、随机/贪心搜索、重复试验、延长演化及固定架构跨任务/模型/框架。

**数据、任务与指标：** TaskCraft300工作子集、120新题演化；Kmax3/K1/S3，每候选60轨迹含40新+20旧；WebWalker170/680、xBench100、GAIA165分级；pass1/2/3分列；表5三次均值std；GAIA API .085对.086但时延693.33对505.46秒

**结果与适用边界：** 内环空库重置不是跨代无限累积；固定架构迁移仍允许目标任务流更新记忆内容。主文每候选60含20复用，附录按轮40新题，单位不同；GAIA演化用Level1加TaskCraft，整体不作严格GAIA留出。贪心8替换/轮对3整体后代非等候选评估；每题API费用不含整套搜索成本，时延可能增加。

**实现范围：** 含Flash-Searcher集成、EvolveLab多provider、演化CLI及分析/生成/验证阶段；数据下载与外部模型服务另配。验证器包含接口静态检查、初始化和模拟读写，不等任务效用或权限安全证明；不代表全部论文实验资源均已发布。

**版本与位置：** pmlr-v306-zhang26fa official PDF；ICML正式版§4.1—4.2、式2—10；§5.1—5.5、表2—4；附录A.1—A.4、B.1—B.3表5—8；作者BaseMemoryProvider与PhaseValidator静态片段

**日期：** 首次公开 2025-12-21；发表或会期 2026-07

## [2026-01] Agentic Memory: Learning Unified Long-Term and Short-Term Memory Management for Large Language Model Agents

**作者：** Yi Yu；Liuyi Yao；Yuexiang Xie；Qingquan Tan；Jiaqi Feng；Yaliang Li；Libing Wu

**出处：** ACL 2026 · [Paper](https://aclanthology.org/2026.acl-long.981/) · [PDF](https://aclanthology.org/2026.acl-long.981.pdf) · [Code](https://github.com/y1y5/AgeMem)

**方法：** 把LTM增改删与STM检索/摘要/过滤纳入同一参数化策略；HotpotQA三阶段暴露—干扰—任务课程和逐步GRPO训练，两骨干跨五基准测试，正式版另加基线ST/RL增强对照。

**数据、任务与指标：** 仅HotpotQA训练；ALFWorld/SciWorld/BabyAI SR、PDDL PR、HotpotQA Qwen-Max连续Judge，五项均值41.96/54.31；对noRL+8.53/+8.72分；MQ.533/.605；K8、8192上下文、2048响应；HotpotQA工具4.33→4.92/7.50→8.67，prompt2186→2117/2310→2191

**结果与适用边界：** 终局组归一优势广播给全轨迹，不能解释为已分离每次操作的因果贡献。存储奖励由训练查询/标准答案评分，维护奖励仅更新或删除指示；MQ为HotpotQA事实相关性，不是跨未来任务技能可信度。五任务异质指标平均与全部单任务最优不同，Qwen2.5的PDDL低于A-Mem；prompt节省3.1%/5.1%不含训练或全工具账单。

**版本与位置：** 2026.acl-long.981 official PDF；ACL正式版§3.1—3.5式1—7；§4.1—4.3表2—5/图2—5；Limitations；附录A.2式18—26、C.1—C.4、D.3—D.4表7—8

**日期：** 首次公开 2026-01-05；发表或会期 2026-07

## [2026-01] EverMemOS: A Self-Organizing Memory Operating System for Structured Long-Horizon Reasoning

**作者：** Chuanrui Hu；Xingze Gao；Zuyi Zhou；Dannong Xu；Yi Bai；Xintong Li；Hui Zhang；Tong Li；Chong Zhang；Lidong Bing；Yafeng Deng

**出处：** ACL 2026 · [Paper](https://aclanthology.org/2026.acl-long.2125/) · [PDF](https://aclanthology.org/2026.acl-long.2125.pdf) · [Code](https://github.com/EverMind-AI/EverMemOS)

**方法：** 对话形成含episode/原子事实/限时foresight的MemCell，按语义/时间及冲突门限在线聚成MemScene并更新画像；场景引导检索与充分性判断/改写；正式版另有聚类和画像消融及按阶段token核算。

**数据、任务与指标：** LoCoMo1540题/10对话，LME-S500对；三judge盲平均，人类25+25题/各5人抽查；mini LoCoMo93.05对Zep85.22，LME83对77.8；Persona Ep+Prof53.25/Ep43.93；N10/K10；31%题二轮改写；mini构库9.42M、搜答10.27M、评判2.38M token分列

**结果与适用边界：** 必要充分由LLM提示操作化，非形式保证或逐经验反事实。主推理Episodes-only，Foresight仅案例；画像增益有定量对照但PersonaMem表注5000与A.5正文2447的分母待澄清。统一最终答题模型不等全记忆后端统一，LME基线取榜单。knowledge-update相对20.6%不是单独冲突模块消融；删除派生物为要求非已验证安全。

**版本与位置：** 2026.acl-long.2125 official PDF；ACL正式版§3.3—3.5；§4.1—4.6表1—4；Limitations/Ethical Considerations；附录A.1—A.5、B.1—B.5表5—13

**日期：** 首次公开 2026-01-05；发表或会期 2026-07

## [2026-01] SimpleMem: Efficient Lifelong Memory for LLM Agents

**作者：** Jiaqi Liu；Yaofeng Su；Peng Xia；Siwei Han；Zeyu Zheng；Cihang Xie；Mingyu Ding；Huaxiu Yao

**出处：** ICML 2026 regular · [Paper](https://proceedings.mlr.press/v306/liu26dx.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/liu26dx/liu26dx.pdf) · [Code](https://github.com/aiming-lab/SimpleMem)

**方法：** 以LLM生成过滤将窗口对话转为消歧、绝对时间锚定的自包含事实，写入时会话内语义合成；联合语义/BM25/符号索引，按意图计划动态检索并按ID并集去重，已有三组件消融。

**数据、任务与指标：** LoCoMo四类等权F1/BLEU均值；GPT4.1mini43.24对Mem034.20，token531对16910；LME-S二元judge GPT4.1mini，mini76.87/4.1为83.97；W20、k3–20；三消融Avg31.29/38.24/37.78；LoCoMo10构建92.6s+检索388.3s=480.9s/sample

**结果与适用边界：** semantic lossless是任务导向生成压缩主张，空集过滤与归并不保证任意未来查询的信息无损。26.4%为43.24对34.20的相对F1提升；约30倍对应表中token，非全流程API费用。LoCoMo-10时间按sample平均，不改作每QA延迟；正文1986题却描述四类、实际各表类别/对抗口径须保留。

**版本与位置：** pmlr-v306-liu26dx official PDF；ICML正式版§2.1—2.3式1—6；§3.1—3.5表1—5；附录A.4/B.1

**日期：** 首次公开 2026-01-05；发表或会期 2026-07

## [2026-01] SYNAPSE: Empowering LLM Agents with Episodic-Semantic Memory via Spreading Activation

**作者：** Hanqi Jiang；Junhao Chen；Yi Pan；Ling Chen；Weihang You；Yifan Zhou；Ruidong Zhang；Yohannes Abate；Tianming Liu

**出处：** Findings ACL 2026 · [Paper](https://aclanthology.org/2026.findings-acl.1108/) · [PDF](https://aclanthology.org/2026.findings-acl.1108.pdf) · [Code](https://github.com/hq0709/synapse)

**方法：** 在情景/语义双节点图上以BM25和稠密锚点初始化，传播、fan抑制、侧向竞争和时间衰减，再融合相似度/激活/PageRank；论文有微机制/架构消融、关闭gate、10%校准及低相似子集诊断；作者另发布明确改动的公开重实现。

**数据、任务与指标：** LoCoMo1986、非对抗1540；原文按Multi841/Single282/Temporal321/Open96加权40.5，非四类macro；Adv96.6独列，gate-off主表Avg40.3；N500逐题配对t、3运行std；10%校准FRR2.1%；作者公开重实现与原表分列；每题814tokens/1.9s不含一次性构图摊销总量

**结果与适用边界：** 公开包自述按论文重新实现，非原始实验harness：Eq5排名改线性能量、硬gate默认关闭、关联阈值.92改.5。作者release报gentle F1 39.3/Adv80.7、strict32.8/92.8，不能当原文40.5/96.6原样复现，也非本目录独立复现。基线混复跑/专有默认后端；gate校准及500题检验不等全分布安全，构图成本需摊销。

**实现范围：** 作者公开重实现（README明示clean-room），非论文原始实验harness；含图构建/激活/检索、LoCoMo评分/消融/诊断和汇总结果，无原始逐题预测。排名用线性能量、硬gate默认关闭、关联阈值0.5，与论文描述分列

**版本与位置：** 2026.findings-acl.1108 official PDF；Findings正式版§3.1—3.4式1—5；§4.1—4.5表1—4；附录A.1/A.3、C.2/D.1/D.2表7—9；作者README/RESULTS、config/activation/retrieval实现片段

**日期：** 首次公开 2026-01-06；发表或会期 2026-07

## [2026-01] MemRL: Self-Evolving Agents via Runtime Reinforcement Learning on Episodic Memory

**作者：** Shengtao Zhang；Jiaqian Wang；Ruiwen Zhou；Junwei Liao；Yuchen Feng；Zhuo Li；Yujie Zheng；Weinan Zhang；Ying Wen；Zhiyu Li；Feiyu Xiong；Yutao Qi；Bo Tang；Muning Wen

**出处：** NeurIPS 2026 poster · 已录用 · [Paper](https://arxiv.org/abs/2601.03192) · [PDF](https://arxiv.org/pdf/2601.03192) · [Code](https://github.com/MemTensor/MemRL)

**方法：** 冻结LLM，维护意图—经验—标量效用三元组；先语义门控再融合标准化相似度和Q值，按环境终局奖励以EMA更新被注入记忆的效用。

**数据、任务与指标：** HLE2500题运行时十轮；OS/DB/BigCodeBench描述7:3切分，表9总量与实际切分数需区分；ALF3553经验→140 valid_seen；Mean CSR0.798、Last SR0.772、FR0.041，各基准基座分开

**结果与适用边界：** 同轮多条记忆共享奖励，信用分配不独立。CSR是十轮曾成功比例，非末轮准确率；FR分母为当前失败数，非曾成功题数。跨模型HLE复用同一工作负载的记忆不同于新题泛化；表2选最佳验证结果。理论的固定分布/反复访问/冻结评估条件不等于漂移下永久保留。

**版本与位置：** 2601.03192v2；arXiv v2 §3式1—4；§4.1—4.4式5—7；§5.1—5.4、表1—3、图4—5；附录A.1/B.1/C.1/E.3、表9

**日期：** 首次公开 2026-01-06；发表或会期 2026-12

## [2026-01] MAGMA: A Multi-Graph based Agentic Memory Architecture for AI Agents

**作者：** Dongming Jiang；Yi Li；Guanpeng Li；Bingzhe Li

**出处：** ACL 2026 · [Paper](https://aclanthology.org/2026.acl-long.1709/) · [PDF](https://aclanthology.org/2026.acl-long.1709.pdf) · [Code](https://github.com/FredJiang0324/MAGMA)

**方法：** 以共享事件节点上的语义/时间/LLM推断因果/实体关系构建多视图记忆；意图路由、RRF锚点和启发式beam遍历再线性化；快路径索引与慢路径关系巩固分离，已有删关系/删路由及单图对照。

**数据、任务与指标：** 完整LoCoMo1986含446对抗，Judge连续0–1评分.700/F1.467/BLEU1.378；各类Count841/446/321/282/96，不能混无对抗1540版本；LME作者报告61.2对Nemori56.2；同gpt4omini生成/判分；去路由.637、去因果.644、去时间.647、去实体.666；单图均<.60

**结果与适用边界：** 因果边为LLM推断关系，不是干预识别的因果效应；多图分离也不证明统计独立或权限安全。统一骨干但基线用默认存储/检索配置，非统一token预算；3.37K/1.47秒为每题，0.39小时构库另计。QA/图消融不证明技能执行增益，连续Judge不混为二元正确率。

**版本与位置：** 2026.acl-long.1709 official PDF；ACL正式版§3.2—3.5及算法1—3；§4.1—4.5表1—5；§6；附录C.2—C.3/D设置与表7

**日期：** 首次公开 2026-01-06；发表或会期 2026-07

## [2026-01] Learning How to Remember: A Meta-Cognitive Management Method for Structured and Transferable Agent Memory

**作者：** Sirui Liang；Pengfei Cao (曹鹏飞)；Jian Zhao；Wenhao Teng；Xiangwen Liao；Jun Zhao；Kang Liu

**出处：** Findings ACL 2026 · [Paper](https://aclanthology.org/2026.findings-acl.1535/) · [PDF](https://aclanthology.org/2026.findings-acl.1535.pdf) · [Code](https://github.com/LiangThree/MCMA)

**方法：** 冻结任务模型，以Qwen3-4B副驾驶组合自然语言/KV/链/树表达，候选按任务成功和步长归一效用构造偏好，经SFT+DPO分训成功总结与失败反思；层级知识与副驾驶本身分别迁移。

**数据、任务与指标：** ALF seen140/unseen134；Qwen3-8B/32B任务模型、4B副驾驶；ALF8B seen55→79.29/unseen56.33→80.60；ScienceWorld平均进度reward非完成率；BabyAI文本化7×7观测，Acc16.67/Level1 13.54/Level2 17.71；知识迁移、副驾驶迁移及闭源执行器复用分列

**结果与适用边界：** 复用层级仍人工策略，不是端到端学会选择。成功归纳+失败反思的互补限ALF，ScienceWorld仅用反思；BabyAI低层负迁移、高层仅+1.04pp，不能外推任意任务鲁棒。候选生成/评估及SFT+DPO成本另计，动作步数不等全系统费用；表4正文称unseen而90.71与主表seen一致，表中数值不能确定该项使用的具体切分。

**实现范围：** 含ALFWorld/ScienceWorld轨迹处理、知识生成/层级整理、偏好数据构造、SFT/DPO训练与评测入口；DPO实现含参考模型项。需另配训练模型/数据和环境；该版本未见BabyAI完整运行入口，不等全部迁移实验资产。

**版本与位置：** 2026.findings-acl.1535 official PDF；§3.1—3.4、式1—10；§4.1—4.6、表1—6及图3—4；Limitations；附录A.1 BabyAI文本化；作者dpo/trainers.py及run_alf/alfworld.sh

**日期：** 首次公开 2026-01-12；发表或会期 2026-07

## [2026-01] Grounding Agent Memory in Contextual Intent

**作者：** Ruozhen Yang；Yucheng Jiang；Yueqi Jiang；Priyanka Kargupta；Yunyi Zhang；Jiawei Han

**出处：** Findings ACL 2026 · [Paper](https://aclanthology.org/2026.findings-acl.584/) · [PDF](https://aclanthology.org/2026.findings-acl.584.pdf) · [Code](https://github.com/Seattleyrz/contextual-intent)

**方法：** 在线归纳目标scope、事件及实体类型，以结构对齐改写指代并生成snippet；查询映射同标签空间，按标签重叠数优先、语义平分排序；CAME以符号计划生成高干扰轨迹，已有结构/指代消融、同骨干与窗口敏感性。

**数据、任务与指标：** CAME S/M/L为6/6/2轨迹、144/168/61题、23K/137K/408K；逐题answer-set macroF1；所有检索方法4096token，judge GPT4.1mini；LME O/S/M50/50/15、LoCoMo排视觉题；200符号-文本自动核99.5%，4条Small人工QA一致98.25%非全库

**结果与适用边界：** CAME为合成；Large61题来自2历史，问级配对t不能当61独立历史。0.592对.236差.356是35.6个F1分数点，非35.6%相对；LoCoMo.703低于GPT5mini.811。意图标签误选可硬抑制相关证据，50步缓冲及多LLM构建另有延迟成本；检索QA增益不直接证明行动技能效用。

**实现范围：** 作者paper-exp分支：含STITCH意图构建/标签检索/指代与摘要、生成评判流水线、配置/proto及LongMemEval预处理；README明确50/50/15子集。CAME数据在HF，数据构造另为CAME-Bench_construction分支，当前ZIP不包含

**版本与位置：** 2026.findings-acl.584 official PDF；§2.1—2.3；§3.1—3.2；§4—5.3表1—3；Limitations；附录A.4—A.6/B.1及作者paper-exp README与目录

**日期：** 首次公开 2026-01-15；发表或会期 2026-07

## [2026-01] Just-In-Time Reinforcement Learning: Continual Learning in LLM Agents Without Gradient Updates

**作者：** Yibo Li；Zijie Lin；Ailin Deng；Xuan Zhang；Yufei He；Shuo Ji；Tri Cao；Bryan Hooi

**出处：** ICML 2026 spotlight · [Paper](https://arxiv.org/abs/2601.18510) · [PDF](https://arxiv.org/pdf/2601.18510) · [Code](https://github.com/liushiliushi/JitRL)

**方法：** 存储抽象状态—行动—折扣回报，以检索近邻估计候选优势并加到候选logit；支持索引token log-prob和语言置信替代，联合当前与历史候选，无梯度更新执行策略。

**数据、任务与指标：** WebArena每题5次，Avg46.98/第5次Final51.35；Jericho三游戏50episode、原始分数；同骨干离线WebArenaLite165题；同Qwen32B Jericho控制；候选3/k10；同任务再尝试、跨任务库及离线heldout三协议分开

**结果与适用边界：** 精确解只针对固定候选/估计优势的KL目标；一致性要求零均噪声、k增长且k/N趋零、各动作覆盖和慢策略漂移，固定k10与LLM奖励不自动满足。主Gemini对WebRL70B跨骨干；同Llama离线无测试适应40.88低于WebRL46.06，已有控制须保留。成本GPU训练估计与API量分列。

**版本与位置：** 2601.18510v4；§4.1—4.4、式3—12；§5、表1—9；Limitations；附录C/D/I/J/O/P、表12—16及算法1

**日期：** 首次公开 2026-01-26；发表或会期 2026-07

## [2026-01] CUA-Skill: Develop Skills for Computer Using Agent

**作者：** Tianyi Chen；Yinheng Li；Michael Solodko；Sen Wang；Nan Jiang；Tingyuan Cui；Junheng Hao；Jongwoo Ko；Sara Abdali；Leon Xu；Suzhen Zheng；Hao Fan；Pashmina Cameron；Justin Wagle；Kazuhito Koishida

**出处：** arXiv · [Paper](https://arxiv.org/abs/2601.21123) · [PDF](https://arxiv.org/pdf/2601.21123) · [Code](https://github.com/microsoft/cua_skill)

**方法：** 以参数化GUI执行图和组合图表达技能，混合检索后重排、配置参数，并用历史执行结果及失败上下文辅助恢复。

**数据、任务与指标：** 约20万合成任务中抽样约1000项；WAA 153任务，单次与best-of-3分列、30步上限；成功率、动作数

**结果与适用边界：** 约1000个合成任务的76.4%执行率与WAA单次50.3%/三次最佳57.5%属于不同协议；模型间增益不同。正文技能数452与表1的478口径不一致，不能写成百万个独立技能。

**版本与位置：** 2601.21123v2；§3—4；§5.1—5.3，表1—5

**日期：** 首次公开 2026-01-28；发表或会期 —

## [2026-01] Darwinian Memory: A Training-Free Self-Regulating Memory System for GUI Agent Evolution

**作者：** Hongze Mi；Yibo Feng；Wenjie Lu；Song Cao；Jinyuan Li；Yanming Li；Xuelin Zhang；Haotian Luo；Songyang Peng；He Cui；Tengfei Tian；Jun Fang；Hua Chai；Naiqiang Tan

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/mi26b.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/mi26b/mi26b.pdf)

**方法：** 用前置条件—目标索引可回放子轨迹，以复用频次、时效衰减、失败惩罚和冷启动保护形成生存值，配合肘点剪枝/扩容、风险抑制及更短成功轨迹原地变异替换。

**数据、任务与指标：** AndroidWorld116任务、20应用，多轮重复；Qwen2.5VL72B等4基座；同PA-Lite41.0→DMS66.4为25.4pp；SR/SRR/MRR/成功条件下归一化时间；1000计划存储动态，消融66.4对无自调节39.2

**结果与适用边界：** 计划来自生成器，不因称ground-truth summary就无幻觉。验证器History-First默认成功、截图仅强矛盾否决；累计K3失败罢免不证明独立检查的PFN^K。主表baseline取多轮峰值、DMS取末轮，非都首试；SRR是成功后下一轮仍成功条件率，时间比较排除失败。

**版本与位置：** pmlr-v306-mi26b official PDF；§3.2.1—3.2.4；§4—5、表1—2；附录B/C/D算法1/E.1—E.3

**日期：** 首次公开 2026-01-30；发表或会期 2026-07

## [2026-02] Beyond RAG for Agent Memory: Retrieval by Decoupling and Aggregation

**作者：** Zhanghao Hu；Qinglin Zhu；Runcong Zhao；Di Liang；Hanqi Yan；Yulan He；Lin Gui

**出处：** NeurIPS 2026 poster · 已录用 · [Paper](https://arxiv.org/abs/2602.02007) · [PDF](https://arxiv.org/pdf/2602.02007) · [Code](https://github.com/HU-xiaobai/xMemory)

**方法：** 先分解事实/约束/状态更新并保留来源，再按稀疏—语义目标组织可回溯修订分组；高层覆盖/相关性选择后以不确定性引导回读，已有检索两阶段和split/merge消融，另披露构库与推理成本。

**数据、任务与指标：** LoCoMo可答四类BLEU1/F1，PerLTQA en_v2另ROUGE-L；Qwen3-8B/Llama3.1-8B/GPT5nano；Qwen LoCoMo F143.98对Nemori40.88，4711.29对7754.66推理token；停split/merge F138.59/重分配0%，完整43.98/44.91%；构库421.91K另计；黑箱熵代理按原文GPT4.1mini，当前包主公开Llama路径

**结果与适用边界：** 论文v4称下一token预测熵及正边际扩展；该版本Llama路径实际用最多20个贪心生成token的平均NLL、负阈值与fallback，不能当该公式原样实现。正文LoCoMo称50对话，代码中的locomo10为10历史/1986问，需对齐范围；对抗题排除。Fano的2bit信息上界是假设，12不是实测保证；答案词命中是覆盖代理，非逐条技能因果效用。

**实现范围：** 固定公开Llama实现，含分层构库、LoCoMo检索/评分及10历史1986问；README给PerLTQA en_v2外链，不等同于全三骨干/两数据集原实验harness。检索不确定性实际为最多20个贪心token平均NLL，含负阈值和回退，与v4预测熵/正边际描述分列

**版本与位置：** 2602.02007v4；arXiv v4 §3.1—3.2式1—5；§4.1—4.2表1—2；§5.1—5.3表3；附录A.1—A.4/B/C.2—C.5表6—10；固定commit README/检索框架/LLM客户端

**日期：** 首次公开 2026-02-02；发表或会期 2026-12

## [2026-02] MemSkill: Learning and Evolving Memory Skills for Self-Evolving Agents

**作者：** Haozhen Zhang；Quanyu Long；Jianzhu Bao；Tao Feng；Weizhi Zhang；Haodong Yue；Wenya Wang

**出处：** NeurIPS 2026 poster · 已录用 · [Paper](https://arxiv.org/abs/2602.02474) · [PDF](https://arxiv.org/pdf/2602.02474) · [Code](https://github.com/ViktorAxelsen/MemSkill)

**方法：** 冻结执行LLM，以PPO训练轻量控制器选择有序记忆操作技能；冻结设计器LLM依据困难问答与奖励周期性新增/修改技能，并以近期训练奖励回退。

**数据、任务与指标：** LoCoMo排除adversarial，6/2/2会话，LJ53.82/54.14；LME-S非拒答子样本；ALF Seen/Unseen含示范及无示范另表；Hotpot多文档；LLaMA3.3-70B训练、Qwen3Next80B迁移

**结果与适用边界：** 控制器轻量不代表远程LLM调用便宜。LoCoMo仅6/2/2会话切分，测试两会话；LME-S取非拒答约100题并用验证集调配置。ALF主表含上下文示范；LJ给0/0.5/1部分分，不能当二值准确率。回退依据每周期末四分之一步数的平均训练奖励，非独立安全验证。

**版本与位置：** 2602.02474v3；arXiv v3 §3.1—3.5、算法1；§4.1—4.4、表1—2；附录A.1—A.6/B.2式8、表5

**日期：** 首次公开 2026-02-02；发表或会期 2026-12

## [2026-02] Learning to Continually Learn via Meta-learning Agentic Memory Designs

**作者：** Yiming Xiong；Shengran Hu；Jeff Clune

**出处：** NeurIPS 2026 poster · 已录用 · [Paper](https://arxiv.org/abs/2602.07755) · [PDF](https://arxiv.org/pdf/2602.07755) · [Code](https://github.com/zksha/alma)

**方法：** 元代理在可执行记忆设计档案中采样、诊断、编程与最多三次运行错误修复，搜索子模块数据库及通用读取/更新编排；静态collection/deployment协议选设计，另测固定设计跨基座及允许内容更新的分布迁移。

**数据、任务与指标：** ALFWorld/TextWorld/Baba Is AI/MiniHack；学习/测试再各半构库与部署；11搜索步43设计，GPT5元代理/nano执行；部署3次mean±SE；nano总体12.3对6.1，mini迁移53.9对41.1为百分点差；ALF seen70构库→unseen动态部署84.1，非固定库零样本

**结果与适用边界：** 设计搜索在预划分学习集离线进行，非部署中在线演化架构。三次deployment的SE非三次独立架构搜索；总体最佳不等各域严格最优，mini Baba33.3低于Cheatsheet38.0。0.09美元为构库/检索的memory成本，不含元搜索和actor执行。沙箱/人工监督不等形式安全保证。

**版本与位置：** 2602.07755v1；§3.2—3.3；§4.1—4.4表1及图2—6；§5；附录A.1—A.4、B.3—B.4

**日期：** 首次公开 2026-02-08；发表或会期 2026-12

## [2026-02] SkillRL: Evolving Agents via Recursive Skill-Augmented Reinforcement Learning

**作者：** Peng Xia；Jianwen Chen；Hanyang Wang；Jiaqi Liu；Kaide Zeng；Yu Wang；Siwei Han；Yiyang Zhou；Xujiang Zhao；Haifeng Chen；Zeyu Zheng；Cihang Xie；Huaxiu Yao

**出处：** NeurIPS 2026 poster · 已录用 · [Paper](https://arxiv.org/abs/2602.08234) · [PDF](https://arxiv.org/pdf/2602.08234) · [Code](https://github.com/aiming-lab/SkillRL)

**方法：** 教师从成功与失败轨迹蒸馏通用/任务技能，通用技能常驻并检索任务技能；先SFT再GRPO更新执行策略，利用验证失败递归扩展技能库。

**数据、任务与指标：** Qwen2.5-7B；o3蒸馏/SFT；ALFWorld SR89.9、WebShop SR72.7；搜索NQ/Hotpot训练与域外问答分开；ALF7500/Web2400 SFT示例、8H100约30h全流程

**结果与适用边界：** 失败的counterfactual lessons是教师文本推断，非同状态干预。动态库相对静态库在ALFWorld/WebShop增加5.5/2.4pp；层级消融仅保留任务技能，非等预算平铺。10—20倍轨迹蒸馏压缩非端到端prompt节省；教师/API与策略训练开销另计。

**版本与位置：** 2602.08234v2；§3.1—3.3；§4.1—4.4、表1—3及图4；附录D.1—D.3

**日期：** 首次公开 2026-02-09；发表或会期 2026-12

## [2026-02] UMEM: Unified Memory Extraction and Management Framework for Generalizable Memory

**作者：** Yongshi Ye；Hui Jiang；Feihu Jiang；Tian Lan；Yichao Du；Biao Fu；Xiaodong Shi；Qianghuai Jia；Longyue Wang；Weihua Luo

**出处：** ICML 2026 regular · [Paper](https://proceedings.mlr.press/v306/ye26j.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/ye26j/ye26j.pdf) · [Code](https://github.com/ATH-MaaS/Marco-DeepResearch/tree/116de069a840142f59023bcdb718b1446b05620b/Marco-DeepResearch-Family/UMEM)

**方法：** 联合GRPO训练提取和ADD/UPDATE，冻结executor；在源题以外的语义邻域对比有/无候选的正确性与效率，最优动作持续更新bank。正式版补跨任务CTU/ERR、十轮持续演化和训练成本，并测试1B/4B/14B管理器及三执行模型。

**数据、任务与指标：** MMLU约2000训练题；AIME24/25、GPQADiamond、HLE-MC、Hotpot首100、ALF SR/PR。4B管理器+GPT5.1 ALF83.09±1.59 vs未训练71.39±.73/其他最佳79.85；CTU41.47/ERR23.17。N3/K3/G8；B附录16A100约14h，G附录8卡profiling949.60s/step、reward65.7%

**结果与适用边界：** 邻域近似未来效用，非任意域保证；Avg@3为三随机顺序均值±SE非pass@3，主均值含六指标。论文新错误/长推理可受负奖、UPDATE保key；公开代码utility截为非负、候选孤立对无记忆、UPDATE换当前题key，不能原样复现公式。正式版无限bank与源码默认1万条也分列。

**实现范围：** UMEM子目录包含GRPO训练、奖励计算与FAISS记忆管理。该版本的非负效用、独立候选对比和UPDATE换key条件见逐篇分析。

**版本与位置：** PMLR306 ye26j official PDF；ICML正式版§3—4.2式1—5；§5.1—5.7表1—3；附录A/B/E/G表5；作者UMEM内外README及reward/memory_manager/train/config固定源码

**日期：** 首次公开 2026-02-11；发表或会期 2026-07

## [2026-02] Evaluating Memory Structure in LLM Agents

**作者：** Alina Shutova；Alexandra Olenina；Ivan Vinogradov；Anton Sinitsin

**出处：** arXiv · [Paper](https://arxiv.org/abs/2602.11243) · [PDF](https://arxiv.org/pdf/2602.11243) · [Code](https://github.com/yandex-research/StructMemEval)

**方法：** 构造账本、树、状态追踪与偏好聚合任务，区分主动组织记忆、结构提示与事实检索的能力。

**数据、任务与指标：** StructMemEval：51主场景、207扩展场景、2000余问；无提示主协议；GPT-4o Judge，部分困难计数题人审

**结果与适用边界：** 主集为51个长场景，207场景是扩展分析集；四子集等权平均而非全部问题合并准确率。结构提示是诊断条件，给定提示仍可能失败；不同版本数值不能混引。

**版本与位置：** 2602.11243v4；§3；§4.1—4.4，表1—3、图4—5

**日期：** 首次公开 2026-02-11；发表或会期 —

## [2026-02] Learning to Remember: End-to-End Training of Memory Agents for Long-Context Reasoning

**作者：** Kehao Zhang；Shangtong Gui；Sheng Yang；Chen Wei；Yang Feng

**出处：** EMNLP 2026 · [Paper](https://aclanthology.org/2026.emnlp-main.1299/) · [PDF](https://aclanthology.org/2026.emnlp-main.1299.pdf) · [Code](https://github.com/ictnlp/unified-memory-agent)

**方法：** 以同一策略维护query-hidden结构记忆并处理多问，Task-Stratified GRPO分开归一化记忆会话与同题QA；记忆会话共享下游多问平均收益，答题联合结构库与原文检索。

**数据、任务与指标：** 13项TTL/AR，16k会话预算Judge均值75.86，LoCoMo46.58低于MemAgent60.37；Ledger-QA九个H=2…500无权均值，Generalist38.18/EM34.39，Specialist53.02/49.39。32×H200训练；8×A800上528k历史10问107.32s，RAG58.01s。

**结果与适用边界：** 会话共享优势不是单次CRUD因果归因；Ledger-QA为合成账本，Generalist迁移与Specialist专门训练分列。附录EM是去标点后的token集合相等，忽略顺序/重复，非严格字符串EM；小数点/负号也被删除。加速来自一次构建多问摊销及特定硬件，不能当单问TTFT。

**实现范围：** 含记忆/QA评测、基线、定制verl训练及Ledger-QA生成入口；README给出数据与UMA权重入口，模型、嵌入服务及数据需另配。评分器与正式版附录K的完整对应关系尚不明确。

**版本与位置：** EMNLP2026 official1299 (25p)；§2.1—2.3/式1—9；§3—4/表1—2；附录H—M/表10—16；局限

**日期：** 首次公开 2026-02-13；发表或会期 2026-10

## [2026-02] REMem: Reasoning with Episodic Memory in Language Agent

**作者：** Yiheng Shu；Saisri Padmaja Jonnalagedda；Xiang Gao；Bernal Jiménez Gutiérrez；Weijian Qi；Kamalika Das；Huan Sun；Yu Su

**出处：** ICLR 2026 Poster · [Paper](https://arxiv.org/abs/2602.13530) · [PDF](https://arxiv.org/pdf/2602.13530) · [Code](https://github.com/intuit-ai-research/REMem)

**方法：** 离线提取绝对时间事件gist与带时间限定三元事实，保留潜在矛盾并连为混合图；ReAct用语义/BM25、gist/实体上下文、时间过滤及聚合工具迭代，单步S与迭代I及结构/工具消融分开。

**数据、任务与指标：** LoCoMo1986/10图含446不可答；REALTALK728/10图；Complex-TR随机1000/1图；Test of Time语义2800/560图。前三F1/BLEU1/二元LLM-J，ToT EM；I/S ToT93.1/72.5；LoCoMo F1 42.4/41.3但LLM-J76.2/77.5；拒答P73.3/R56.8/F64.0；95%bootstrap，人工100题93%一致

**结果与适用边界：** 每步top10不等统一累计证据或调用预算，迭代最多3/5步由小验证集选择；LoCoMo-I约9K输入token对S约0.9K仅推理阶段。拒答F1约64.0不同于QA F1；100题人工对齐和问级bootstrap不证明跨历史稳定或行动效用。保留矛盾时间事实不是技能冲突仲裁；流式构库仍列工程挑战。

**版本与位置：** 2602.13530v3；arXiv v3（ICLR2026标头）§3.1—3.2表1；§4.1—4.4表2；§5—6表3—8；Reproducibility Statement

**日期：** 首次公开 2026-02-13；发表或会期 2026-04

## [2026-02] Panini: Continual Learning in Token Space via Structured Memory

**作者：** Shreyas Rajesh；Pavan S Holur；Mehmet Yigit Turali；Chenda Duan；Vwani Roychowdhury

**出处：** ICML 2026 regular · [Paper](https://proceedings.mlr.press/v306/rajesh26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/rajesh26a/rajesh26a.pdf) · [Code](https://github.com/roychowdhuryresearch/gsw-memory)

**方法：** 文档写为实体/事件QA网络，以BM25实体+稠密QA双索引和reranker一次规划后做B5链束搜索，只给回答模型QA证据；正式版补QA-only等控制、100题分阶段文档到达及独立构库/读时成本。

**数据、任务与指标：** NQ/PopQA/MuSiQue/2Wiki/Hotpot各1000题、LV-Eval124；六集macroF156.1对HippoRAG53.3。Platinum MuSiQue766可答/153不可答、2Wiki906/94；表3AvgAns79.9/Unans72.8。MuSiQue写入11656段$48.02 Batch/标准估96.04、164MB；index100.1min/QA3.3s，部分基线引文。增长固定200题4K→12K干扰；另100题10组文档到达

**结果与适用边界：** 正式版明确未实现latent-link缓存/经验驱动全局reconciliation，检验库增长而非显式冲突/参数遗忘。320token仅回答prompt，不含规划约60token、构库和rerank全部成本。主表3 Platinum Avg79.9/72.8与结果正文79.8/74.0不一致，数值引用应注明表格与正文的差异。Ans F1与Unans拒绝率不是同一指标；有Open-source组件对照不能不加条件地称所有辅助服务本地。

**实现范围：** 共享GSW作者该版本实现，Panini/RICR位于playground，README明示尚未整合主包API；含结构生成、QA/多跳实验与基线。HF Panini-Benchmarks的抽取网络/Platinum另有入口，数据需从该入口另取

**版本与位置：** PMLR306 rajesh26a official PDF；ICML正式版§2.1—2.2算法1/式1；§3—4表1—3；§6；附录D.2/E.1—E.3/H、表10—17/20

**日期：** 首次公开 2026-02-16；发表或会期 2026-07

## [2026-02] Benchmarking Agent Memory in Interdependent Multi-Session Agentic Tasks

**作者：** Zexue He；Yu Wang；Churan Zhi；Yuanzhe Hu；Tzu-Ping Chen；Lang Yin；Ze Chen；Tong Arthur Wu；Siru Ouyang；Zihan Wang；Jiaxin Pei；Julian Mcauley；Yejin Choi；Alex Pentland

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/he26am.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/he26am/he26am.pdf) · [Code](https://github.com/ZexueHe/MemoryArena)

**方法：** 构造购物兼容、群体旅行、渐进搜索、形式推理中的显式子任务依赖，session隔离且每episode重置记忆、子任务间写回，联合测试历史经验对后续行动的作用。

**数据、任务与指标：** 表2购物150、旅行270派生任务（45基础行程）、搜索221、数学40/物理20；每组2—16会话；GPT5系列固定task actor，另Sonnet4.6检查；SR/PS/sPS、深度k成功、子任务/整体延迟；搜索轨迹约122.4K

**结果与适用边界：** SR在购物/旅行要求整体约束，搜索/推理看最终子题，不能统一解释全链每步成功；PS按任务宏平均、sPS按约束部分分。主表固定任务器的记忆适配比较与多actor长上下文行分开。oracle-like加入真值结果/LLM流程非穷举充分状态；延迟不等于token费用，构造筛选影响难度。

**实现范围：** 作者预览实现，含agent/env/memory接口、四环境搭建文档及评测/适配器；数据需另取作者HF，服务与环境依赖另配，不视为论文全实验复现。

**版本与位置：** pmlr-v306-he26am official PDF；§3.1—3.2、表2、式1—4；§4.1—4.5、式5—6及表3—4；附录B/C.1—C.3、表5—8

**日期：** 首次公开 2026-02-18；发表或会期 2026-07

## [2026-02] Anatomy of Agentic Memory: Taxonomy and Empirical Analysis of Evaluation and System Limitations

**作者：** Dongming Jiang；Yi Li；Songtao Wei；Jinxin Yang；Ayushi Kishore；Alysa Zhao；Dingyi Kang；Xu Hu；Feng Chen；Qiannan Li；Bingzhe Li

**出处：** arXiv · [Paper](https://arxiv.org/abs/2602.19320) · [PDF](https://arxiv.org/pdf/2602.19320)

**方法：** 从结构与系统代价审视记忆评测，包括基准饱和、裁判敏感性与基座差异。

**数据、任务与指标：** 长期记忆系统与评测协议

**结果与适用边界：** 它是分析与综述证据，不能被计作一个新的高性能记忆算法。

**日期：** 首次公开 2026-02-22；发表或会期 —

## [2026-02] SoK: Agentic Skills -- Beyond Tool Use in LLM Agents

**作者：** Yanna Jiang；Delong Li；Haiyu Deng；Baihe Ma；Xu Wang；Qin Wang；Guangsheng Yu

**出处：** arXiv · [Paper](https://arxiv.org/abs/2602.20867) · [PDF](https://arxiv.org/pdf/2602.20867)

**方法：** 沿技能全生命周期梳理表示、执行模式与治理风险，并讨论供应链及经验转技能攻击面。

**数据、任务与指标：** 技能生态; 安全案例与评测综述

**结果与适用边界：** 综述和风险分类不是新的技能学习算法，案例数量需按原始证据及版本审查。

**日期：** 首次公开 2026-02-24；发表或会期 —

## [2026-02] Structurally Aligned Subtask-Level Memory for Software Engineering Agents

**作者：** Kangning Shen；Jingyuan Zhang；Chenxi Sun；Wencong Zeng；Yang Yue

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/shen26ad.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/shen26ad/shen26ad.pdf)

**方法：** 以任务相关功能类别及局部意图索引子任务经验，先类别过滤再Top1检索；同骨干提炼成功/避错经验并在线追加。结构提示、取消类别过滤和原轨迹控制分别检验对齐与抽象，另有仓库留出固定记忆及特征实现迁移。

**数据、任务与指标：** SWE-bench Verified500题，空库在线流、3打乱顺序、temp0；四基座平均提升4.7pp；Claude3.7完整56.1/结构提示53.2/无类别53.8/原轨迹53.4；FEA-Bench Lite183/200可跑、3次平均28→34；仓库不交296构库/204固定库测试110→118；抽样200静态/187检索质量

**结果与适用边界：** Best@3是三条完整流的最佳Pass1，不是逐题三试通过率。类别是动态功能模式而非固定四步通用本体；已有三/五类与非规范流程检查。步数含提炼不等总token/费用相等；LLM自判与append-only不能替代长期可信度/退休验证。代表性运行的后段收益和按基线步数分层不证明普适长期因果趋势。

**版本与位置：** pmlr-v306-shen26ad official PDF；§3.2—3.4及算法1；§4.1—4.6、表1—4及图3—6；§5 Limitations

**日期：** 首次公开 2026-02-25；发表或会期 2026-07

## [2026-02] Exploratory Memory-Augmented LLM Agent via Hybrid On- and Off-Policy Optimization

**作者：** Zeyuan Liu；Jeonghye Kim；Xufang Luo；Dongsheng Li；Yuqing Yang

**出处：** ICLR 2026 Poster · [Paper](https://arxiv.org/abs/2602.23008) · [PDF](https://arxiv.org/pdf/2602.23008) · [Code](https://github.com/microsoft/agent-lightning/tree/f0a77cfad71e6222a3edb7dfc7a0f611bd231364/contrib/recipes/envs)

**方法：** 同一策略从成败轨迹自生成tips，混合无记忆on-policy、带tips on-policy与去tips off-policy蒸馏，另配低概率稳定化与新颖性奖励。主表测试无记忆；OOD三转换另启记忆、无参数更新。作者另提供Agent Lightning集成实现。

**数据、任务与指标：** Qwen2.5-7B，ScienceWorld首5变体训练/20新变体测试；正文称19任务但表1实际18具名行，Avg75.9/GRPO33.2。WebShop3seed Score88.3±2.6/Succ76.9±4.1 vsGRPO79.3/66.1，11.3%对应Score；OOD3任务对，step0无记忆其后积累；两环境8×A10040GB

**结果与适用边界：** ScienceWorld是含失败惩罚的[-100,100]return，75.9对33.2为42.7分/128.6%相对，非成功率。WebShop部分基线引文，OOD136%仅三转换10试验步；原附录检索先sim>.5再按回报score排top10。AGL为集成移植而非原表完整harness，默认mask关闭、启用时按行低old-logprob屏蔽全部response，不等逐token公式；无独立重跑。

**实现范围：** 作者确认的Agent Lightning EMPO2集成，main旧链接已失效，从archive/agl固定commit恢复；全仓ZIP中相关实现为contrib/recipes/envs及contrib agent/algorithm/env_verl。含ScienceWorld EMPO2配置、tips服务、移植策略与训练器；外部agl-envs/权重未并包，不等同于原ScienceWorld/WebShop全表harness。低概率mask默认关闭，启用时按行而非逐token

**版本与位置：** 2602.23008v2；arXiv v2（ICLR2026标头）§4.1—4.2式2；§6.1—6.3表1—2/图8—9；附录C/D.2—D.3 Listing1/F；作者项目/作者issue回复及AGL archive/agl移植配置与核心代码

**日期：** 首次公开 2026-02-26；发表或会期 2026-04

## [2026-02] SkillNet: Create, Evaluate, and Connect AI Skills

**作者：** Yuan Liang；Ruobin Zhong；Haoming Xu；Chen Jiang；Yi Zhong；Runnan Fang；Jia-Chen Gu；Shumin Deng；Yunzhi Yao；Mengru Wang；Shuofei Qiao；Yida Xue；Xin Xu；Tongtong Wu；Kun Wang；Yang Liu；Zhen Bi；Jungang Lou；Yuchen Eleanor Jiang；Hangcheng Zhu；Gang Yu；Haiwen Hong；Longtao Huang；Hui Xue；Chenxi Wang；Yijun Wang；Zifei Shan；Xi Chen；Zhaopeng Tu；Feiyu Xiong；Xin Xie；Peng Zhang；Zhengke Gui；Lei Liang；Jun Zhou；Chiyu Wu；Jin Shang；Yu Gong；Junyu Lin；Changliang Xu；Hongjie Deng；Wen Zhang；Keyan Ding；Qiang Zhang；Fei Huang；Ningyu Zhang；Jeff Z. Pan；Guilin Qi；Haofen Wang；Huajun Chen

**出处：** arXiv · [Paper](https://arxiv.org/abs/2603.04448) · [PDF](https://arxiv.org/pdf/2603.04448) · [Code](https://github.com/zjunlp/SkillNet)

**方法：** 以技能本体和关系图连接创建、量表评估与部分沙箱检验；Gym分测构建、检索和编排。Fabric从源文提取带行号依据的能力契约，以混合检索和关系扩展构造任务Wiki，再由Explorer选择技能集合，分开测候选可得性、最终覆盖与下游执行。

**数据、任务与指标：** ALFWorld/WebShop/ScienceWorld；Gym159任务、三次运行；Fabric在SkillRouter Hard的75题/79141候选上测macro Recall/FullCoverage，K10为74.80%/60.00%；SkillsBench87题测verifier reward和95%CI；AgentSkillOS30题测BT score。消融限定mini/500技能池；L扫描10至全池、三Explorer。

**结果与适用边界：** 库规模及候选/保留口径随版本变化；200技能人审不等全库运行或安全。Gym检索/编排完整性不执行任务。Fabric的75题macro FullCoverage不能直接对比SkillRouter多技能51题FC@10；BT score不是成功率。组件消融仅30题、mini/500池；Explorer token不是含离线建库的总成本。全池候选100%可得仍仅38.22%平均最终覆盖，不表示任何模型都应使用同一候选上限。

**版本与位置：** 2603.04448v3；§3.1—3.5；§4.1—4.2；§5.1—5.9表1/3/4；§6.1—6.8式1—4、表5—7、图11—14

**日期：** 首次公开 2026-02-26；发表或会期 —

## [2026-02] SkillCraft: Can LLM Agents Learn to Use Tools Skillfully?

**作者：** Shiqi Chen；Jingze Gai；Ruochen Zhou；Jinghan Zhang；Tongyao Zhu；Junlong Li；Kangrui Wang；Zihan Wang；Zhengyu Chen；Klara Kaleb；Ning Miao；Siyang Gao；Cong Lu；Manling Li；Junxian He；Yee Whye Teh

**出处：** arXiv · [Paper](https://arxiv.org/abs/2603.00718) · [PDF](https://arxiv.org/pdf/2603.00718) · [Code](https://github.com/shiqichen17/SkillCraft)

**方法：** 在重复结构任务中自动组合、缓存并执行工具代码，分开测试平坦/嵌套技能、跨难度静态复用和跨模型复用。

**数据、任务与指标：** SkillCraft：21任务族、126任务、6个变体层级；完成分数≥90%为成功；调用级Exec Rate与双成功子集成本；跨模型4×4、8个hard任务

**结果与适用边界：** 最高约80%省token是双条件均成功任务子集的结果，非全流量成本；8个hard任务的跨模型实验不代表普遍迁移。更深嵌套效果因模型而异，技能执行成功也不等于任务正确。

**版本与位置：** 2603.00718v2；§2—3；§4及表2；§5.1—5.3、表3—4；附录B

**日期：** 首次公开 2026-02-28；发表或会期 —

## [2026-03] AutoSkill: Experience-Driven Lifelong Learning via Skill Self-Evolution

**作者：** Yutao Yang；Junsong Li；Qianjun Pan；Bihao Zhan；Yuxuan Cai；Lin Du；Jie Zhou；Kai Chen；Qin Chen；Xin Li；Bo Zhang；Liang He

**出处：** arXiv · [Paper](https://arxiv.org/abs/2603.01145) · [PDF](https://arxiv.org/pdf/2603.01145) · [Code](https://github.com/ECNU-ICALK/AutoSkill)

**方法：** 从用户侧交互约束提取显式技能，按混合检索结果决定新增、合并或丢弃，以版本化SKILL.md支持后续响应。

**数据、任务与指标：** WildChat-1M中超过8轮的对话；中/英文×GPT-3.5/4四子集，共22511对话、1858抽取技能；分布与用例分析

**结果与适用边界：** WildChat四子集的1858技能是抽取规模统计，版本递增不等于任务成功率持续改善。当前论文没有提供可替代受控下游基准的终身学习效果证据。

**版本与位置：** 2603.01145v2；§3.1—3.5；§4；§5.1—5.2及表1

**日期：** 首次公开 2026-03-01；发表或会期 —

## [2026-03] EvoSkill: Automated Skill Discovery for Multi-Agent Systems

**作者：** Salaheddin Alzubi；Noah Provenzano；Jaydon Bingham；Christian Calvo；Weiyuan Chen；Tu Vu

**出处：** COLM 2026 conference · [Paper](https://arxiv.org/abs/2603.02766) · [PDF](https://proceedings.colm.cc/paper_files/paper/2026/file/2d9a0718883f4a2eecee3c69c7213b05-Paper-Conference.pdf) · [Code](https://github.com/sentient-agi/EvoSkill)

**方法：** 冻结模型并按失败演化技能，以验证选优；终稿扩展到四类任务和多个执行器，并分别测试跨数据集与跨执行器复用。

**数据、任务与指标：** OfficeQA246题专项、SealQA111题、FRAMES≥4来源子集、LiveCodeBench、BrowseComp；广泛模型比较分层抽样至多120例；准确率、容差及条件化迁移

**结果与适用边界：** 跨执行器存在负迁移；大部分单次运行，仅受控提示/技能比较做三次。广泛模型比较每基准上限120例，与246题OfficeQA专项分开；Opus4.6提出/生成技能固定，不能将源执行器当技能生成器。

**版本与位置：** COLM2026 final pre-proceedings；COLM终稿§2；§3.1—3.7表1—5；§6；附录B

**日期：** 首次公开 2026-03-03；发表或会期 2026-10

## [2026-03] Adaptive Memory Admission Control for LLM Agents

**作者：** Guilin Zhang；Wei Jiang；Xiejiashan Wang；Aisha Behr；Kai Zhao；Jeffrey Friedman；Xu Chu；Amine Anoun

**出处：** arXiv · [Paper](https://arxiv.org/abs/2603.04549) · [PDF](https://arxiv.org/pdf/2603.04549) · [Code](https://github.com/GuilinDev/Adaptive_Memory_Admission_Control_LLM_Agents)

**方法：** 把效用、文本支持、新颖性、时效和类型先验组合为线性准入分数，通过交叉验证选择权重与阈值。

**数据、任务与指标：** 论文描述的LoCoMo衍生准入标注集，70/15/15切分、5折选参；准入Precision/Recall/F1、每候选延迟；Qwen2.5效用评分

**结果与适用边界：** 0.583是225个候选记忆的准入F1，不是LoCoMo问答F1；置信度用ROUGE-L，不能保证事实正确。文中30对话/约1500候选的数据构造及冲突分支实现仍需复核；域内个人/工作切分不等于外部跨域验证。

**版本与位置：** 2603.04549v1；§3.1—3.3算法1；§4.1—4.6及表1—5

**日期：** 首次公开 2026-03-04；发表或会期 —

## [2026-03] RetroAgent: From Solving to Evolving via Retrospective Dual Intrinsic Feedback

**作者：** Xiaoying Zhang；Zichen Liu；Yipeng Zhang；Xia Hu；Wenqi Shao

**出处：** arXiv · [Paper](https://arxiv.org/abs/2603.08561) · [PDF](https://arxiv.org/pdf/2603.08561) · [Code](https://github.com/zhangxy-2019/RetroAgent)

**方法：** 在GRPO策略训练中结合回顾进展奖励和反思教训，以语义、经验效用和UCB探索检索；另区分提示反思与训练反思器。

**数据、任务与指标：** ALFWorld、WebShop、6×6两箱Sokoban、6×6三雷MineSweeper；Qwen2.5-7B/Llama3.1-8B；三次运行、成功率/Task Score、Discovery@k；更难扫雷测试

**结果与适用边界：** 属于在线RL，不是无梯度策略学习；in-context仅指反思方式。表1含借用基线，Discovery@k是k次内发现率；记忆效用由当前策略成功更新，非单条记忆因果效用。

**版本与位置：** 2603.08561v6；§3.1—3.4算法1；§4.1—4.6、表1/2/4—6

**日期：** 首次公开 2026-03-09；发表或会期 —

## [2026-03] XSkill: Continual Learning from Experience and Skills in Multimodal Agents

**作者：** Guanyu Jiang；Zhaochen Su；Xiaoye Qu；Yi R. Fung

**出处：** ICML 2026 regular · [Paper](https://arxiv.org/abs/2603.12056) · [PDF](https://arxiv.org/pdf/2603.12056) · [Code](https://github.com/XSkill-Agent/XSkill)

**方法：** 从带图像与训练答案的多rollout中分别归纳行动经验和任务技能，以成功/失败跨轨迹批评及合并/修订/剪枝维护；推理时子任务检索并按当前图像改写经验、适配技能，另测跨任务和固定知识跨模型复用。

**数据、任务与指标：** VisualToolBench100/214、筛选后TIR-Bench100/200、MMSearch-Plus100/211、AgentVista100/109训练/测试；MMBrowseComp130仅OOD；seed42；Average@4与Pass@4；经验120条、每条64词，技能1000词阈值；同GeminiPro单组件消融

**结果与适用边界：** 跨轨迹批评不是受控因果归因。Qwen235B/32B在VisualToolBench的Average@4均低于工具基线而Pass@4提高，不能写成迁移普遍增益。基线同数据/骨干但保留各自默认检索数与内容长度，非严格等token；训练答案、四rollout及适配成本需计入。

**实现范围：** 包含经验批评/检索/管理、技能构建、视觉分析、积累与推理入口及提示/工具实现；作者实现含示例任务，不代表五基准完整切分与已积累知识库。依赖外部模型/搜索服务

**版本与位置：** 2603.12056v3；§2.2—2.3；§3.1—3.4、表2—4；附录A.1表5、B.1—B.3表6—8

**日期：** 首次公开 2026-03-12；发表或会期 2026-07

## [2026-03] Complementary RL: Towards Efficient Experience-Driven Agent Learning

**作者：** Dilxat Muhtar；Jiashun Liu；Wei Gao；Weixun Wang；Shaopan Xiong；Ju Huang；Siran Yang；Wenbo Su；Jiamang Wang；Ling Pan；Bo Zheng

**出处：** arXiv · [Paper](https://arxiv.org/abs/2603.17621) · [PDF](https://arxiv.org/pdf/2603.17621) · [Code](https://github.com/pUmpKin-Co/ComplementaryRL)

**方法：** 异步共同训练actor和经验提取器；有经验/无经验rollout分别归一化优势，以后续任务成功奖励提取器，并支持合并和主动查询。

**数据、任务与指标：** MiniHack、1000商品WebShop、ALFWorld训练1466/评估134、筛选124题SWE；三任务及六任务混合，成功率/奖励/动作/rollout时延，测试有无经验分列

**结果与适用边界：** 经验得分是使用后成功相关奖励，不是配对反事实贡献；rollout延迟相近不等于总训练算力相同。WebShop限制1000商品，SWE基于pass@16筛得124训练题，不可等同完整Verified独立泛化。

**版本与位置：** 2603.17621v2；§2.2—2.3；§3；§4.1—4.3、表1；附录C.1—C.3

**日期：** 首次公开 2026-03-18；发表或会期 —

## [2026-03] MemMA: Coordinating the Memory Cycle through Multi-Agent Reasoning and In-Situ Self-Evolution

**作者：** Minhua Lin；Zhiwei Zhang；Hanqing Lu；Hui Liu；Xianfeng Tang；Qi He；Xiang Zhang；Suhang Wang

**出处：** EMNLP 2026 · [Paper](https://aclanthology.org/2026.emnlp-main.2339/) · [PDF](https://aclanthology.org/2026.emnlp-main.2339.pdf) · [Code](https://github.com/ventr1c/memma)

**方法：** Meta-Thinker协调CRUD写入与H=3迭代查询；每会话J=5合成探针、top30临时记忆作答、失败诊断和SKIP/MERGE/INSERT修复。已有检索/探针移除、容量与探针模型对照，以及编码任务的跨题经验复用。

**数据、任务与指标：** LoCoMo conv-26：19会话/419turn/152非对抗QA，GPT4o-mini回答+judge；LightMem44.58F1/75.66ACC→49.40/81.58。LME-S随机100题/500；SWEVerified-mini50任务、ClaudeSonnet4.6控制，62→72 within/76 cross% resolved；gap closure59/64

**结果与适用边界：** 主表仅LoCoMo conv-26的152QA，非完整集；59/64=92.2%是已检测探针缺口闭合而非全部错误修复率。合成答案是局部额外监督，不等单条技能因果收益。单agent变体84.87ACC高于LM81.58但F1较低，非各指标全胜；SWE使用不同控制器，公开实现未见新增两基准完整harness。

**实现范围：** 作者该版本实现包含LoCoMo单会话数据/预生成探针、单agent/LightMem/A-Mem脚本与评测入口；LightMem等外部依赖另配，未见正式版LongMemEval-S及SWE-mini完整harness。

**版本与位置：** 2026.emnlp-main.2339 official PDF；EMNLP正式版§4.1—4.2式1—8；§5—6表2—6/图3—6，§5.4消融与过程诊断；§7；附录C—G/F.1—F.3；作者README与脚本清单

**日期：** 首次公开 2026-03-19；发表或会期 2026-10

## [2026-03] SkillRouter: Skill Routing for LLM Agents at Scale

**作者：** YanZhao Zheng；ZhenTao Zhang；Chao Ma；YuanQiang Yu；JiHuai Zhu；Yong Wu；Tianze Xu；Baohua Dong；Hangcheng Zhu；Ruohui Huang；Gang Yu

**出处：** COLM 2026 · [Paper](https://arxiv.org/abs/2603.22455) · [PDF](https://arxiv.org/pdf/2603.22455) · [Code](https://github.com/zhengyanzhao1997/SkillRouter)

**方法：** 以有正文的技能输入训练标准两阶段检索/重排，结合近重复假负例过滤与listwise竞争；正文蒸馏描述和同37979训练对的metadata-only控制分别检验字段信息，另测固定checkpoint补充集与下游执行。

**数据、任务与指标：** 核心75题=24单技能+51多技能；Easy78361/Hard79141候选，780合成干扰；Hit1 74.0、R10 70.4为两tier均值；补充256题/100GT/77K池；75题自然池下游3×4agent，top1 27.56对25.78、top10 27.78对25.45；在线路径中位495.8ms，预嵌入另计

**结果与适用边界：** 75查询的Easy/Hard是同题两池，并非150独立查询；多技能Hit@1只命中任一所需项，完整覆盖FC@10为35.3低于强基线38.2。正文为截断前缀；GT-only Oracle-ND非全库重写。下游四agent三次平均无显著性检验，256补充题为生成单标签；该版本仅有评测实现而非训练全流程。

**实现范围：** 公开版本含检索导出、0.6B模型调用/重排、Hit/Recall/FullCoverage评分及查询标签；权重和大候选池分片在Hugging Face独立发布。未见训练程序、训练对或完整下游agent实验脚本。

**版本与位置：** 2603.22455v5；§2—4、表2；§5.1—5.6、表3—8；§7 Limitations；附录K表24；作者该版本实现README、src/metrics.py及目录

**日期：** 首次公开 2026-03-23；发表或会期 2026-10

## [2026-03] Trace2Skill: Distill Trajectory-Local Lessons into Transferable Agent Skills

**作者：** Jingwei Ni；Yihao Liu；Xinpeng Liu；Yutao Sun；Mengyu Zhou；Pengyu Cheng；Dexin Wang；Erchao Zhao；Xiaoxi Jiang；Guanjun Jiang

**出处：** arXiv · [Paper](https://arxiv.org/abs/2603.25158) · [PDF](https://arxiv.org/pdf/2603.25158) · [Code](https://github.com/Qwen-Applications/Trace2Skill)

**方法：** 冻结agent产生成功/失败轨迹，分别诊断并并行提出补丁，再层次合并为统一技能目录；在模型规模、模型族和任务域间测试静态迁移。

**数据、任务与指标：** SpreadsheetBench-Verified 400题：200演化/200测试；WikiTQ/HiTab；DAPO400演化/100测试、AIME2026 Avg@8；DocVQA50演化/5299测试、ANLS及ANLS≥0.5准确率

**结果与适用边界：** 57.65是35B作者→122B用户在WikiTQ相对Parametric的百分点差，非总平均；该行部分ID指标下降。并行3分钟是合并阶段墙钟，非采样/诊断总费用；ReasoningBank对照仅top1，OOD未做该对照。

**版本与位置：** 2603.25158v5；§2.1—2.4；§3.1—3.5表1—3；§4.1—4.3表4—6

**日期：** 首次公开 2026-03-26；发表或会期 —

## [2026-04 · 发表] Memento: Toward an All-Day Proactive Assistant for Ultra-Long Streaming Video

**作者：** Hongxiang Jiang；Zengrui Ge；Guo Chen；Qixiong Wang；Jile Jiao；Xuetao Feng；Yuan Wang；Yan Wang

**出处：** ICLR 2026 Poster · [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/3b5f4587a0bdb81ecc6ce9d82320a5c2-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/3b5f4587a0bdb81ecc6ce9d82320a5c2-Paper-Conference.pdf) · [Code](https://github.com/XiangTodayEatsWhat/Memento)

**方法：** 以短期相似度与长期注意力融合冗余帧，对新内容扩容；查询相关门控选记忆，SAMA限制训练时每步可见记忆，联合Streaming-EOS与语言损失学习何时回应。

**数据、任务与指标：** Memento-54K训练4426视频/53.6K样本；测试40视频/198样本/13.5K回应。TimeRecall按5秒窗，Score取窗内最高GPT3.5评分。对同数据SFT基线：召回8.9→47.5%，Score5.32→4.22，冗余21.3→64.5%；Llama3.1-8B LoRA，4×A100训练。

**结果与适用边界：** 主动回应召回、内容质量与冗余存在取舍，非各指标同时提升；4小时显存曲线不构成无限时长有界保证。测试仅40视频，约13.5K回应彼此共享视频；本文不同于文本经验学习Memento。

**实现范围：** 发布含视觉/记忆模块、训练、流式推理及TimeRecall/质量评测入口与配置；README由同名HF模型/数据页交叉链接。源码Apache2.0，模型、Ego4D视频、特征与运行输出另配

**版本与位置：** ICLR2026 official proceedings PDF (15p)；§3.1—3.4/式1—5；§4.1—4.2；§5.1—5.3/表2—5

**日期：** 首次公开 —；发表或会期 2026-04

## [2026-04] CoEvoSkills: Self-Evolving Agent Skills via Co-Evolutionary Verification

**作者：** Hanrong Zhang；Shicheng Fan；Henry Peng Zou；Yankai Chen；Zhenting Wang；Jiayu Zhou；Chengze Li；Wei-Chieh Huang；Yifei Yao；Kening Zheng；Xue (Steve) Liu；Xiaoxiao Li；Philip S. Yu

**出处：** COLM 2026 conference · [Paper](https://arxiv.org/abs/2604.01687) · [PDF](https://proceedings.colm.cc/paper_files/paper/2026/file/68bad5506f0f9eea7ae75f01ae00d5e2-Paper-Conference.pdf) · [Code](https://github.com/Zhang-Henry/CoEvoSkills)

**方法：** 独立会话的替代验证器以输入与产物生成测试，在替代测试通过后调用隐藏oracle，并以失败信号触发更严格测试和技能修订。

**数据、任务与指标：** SkillsBench 85任务（排除2个基础设施不可复现任务）、11域；主比较5次、跨模型3次；pass率、K=5 oracle/M=15修复；平均4.1循环/2.4 oracle

**结果与适用边界：** 最多5次隐藏oracle轮次，非完全无真值反馈；同任务新环境回放不能充当未见任务测试。初始背景知识本身提高表现，迭代与oracle预算需另计；六模型迁移的harness不同。

**版本与位置：** COLM2026 final pre-proceedings；COLM终稿§3算法1；§4.1—4.5表1—3；附录A/B

**日期：** 首次公开 2026-04-02；发表或会期 2026-10

## [2026-04] SkillX: Automatically Constructing Skill Knowledge Bases for Agents

**作者：** Chenxi Wang；Zhuoyun Yu；Xin Xie；Wuguannan Yao；Runnan Fang；Shuofei Qiao；Kexin Cao；Guozhou Zheng；Xiang Qi；Peng Zhang；Shumin Deng

**出处：** arXiv · [Paper](https://arxiv.org/abs/2604.04804) · [PDF](https://arxiv.org/pdf/2604.04804) · [Code](https://github.com/zjunlp/SkillX)

**方法：** 从轨迹构建规划、功能、原子三级技能，迭代合并筛选并探索补充；用伪计划改写检索查询，再筛选实际供执行的技能。

**数据、任务与指标：** BFCL-v3 base多轮50训练/150测试；AppWorld90训练、Test Normal；τ²三域四次运行；Avg@4/Pass@4、执行步数与token

**结果与适用边界：** 不同模型最优技能粒度不同，全部类型并用不总最优。§3.3以Qtest停迭代的表述与实验固定最多3轮需澄清；Avg@4与Pass@4不可混用，迁移和自身抽取也并非每项都提高。

**版本与位置：** 2604.04804v2；§3.1—3.4、式8；§4—6、表1—3；附录A.1—A.3

**日期：** 首次公开 2026-04-06；发表或会期 —

## [2026-04] ImplicitMemBench: Measuring Unconscious Behavioral Adaptation in Large Language Models

**作者：** Chonghan Qin；Xiachong Feng；Weitao Ma (马伟涛)；Xiaocheng Feng (冯骁骋)；Lingpeng Kong

**出处：** ACL 2026 · [Paper](https://aclanthology.org/2026.acl-long.1301/) · [PDF](https://aclanthology.org/2026.acl-long.1301.pdf) · [Code](https://github.com/qinchonghanzuibang/ImplicitMemBench)

**方法：** 用学习/启动—干扰—首次测试区分程序执行、主题启动和条件化反应，启动任务有配对控制；以首次正确率与成对主题影响评分测行为适应，补充第二评分器、干扰长度和显式记忆对照。

**数据、任务与指标：** 300项=三范式各100，18任务族；17模型，程序/条件任务3runs，首次FTA，启动PIS。DeepSeek-R1总体65.30；抑制17.6% vs偏好75%。GPT-4o-mini与Gemini2.5Flash双judge；约500token干扰长度为敏感度选择，非长上下文压力测试。

**结果与适用边界：** 文本交互的功能类比不证明无意识或生物机制；总体均分混合FTA和主题PIS，不是同质正确率，94%任务依赖LLM评分。人类基线仅5名CS博士。干扰长度与表/图轮数应依实际发布样本核对；外显记忆收益依任务而异，不能直接判断架构必需性。

**实现范围：** 作者发布包含三范式数据、生成配置/模板与评测入口；生成器产生新样本，不保证重建同一发布集。代码MIT、数据CC BY4.0；README默认温度需按正文不同范式分别配置，不能将演示配置当全表协议。

**版本与位置：** ACL2026 official1301 (30p)；§3.1—3.4/表2—6；§4.1—4.4/表7；附录B—D/表10—13；局限

**日期：** 首次公开 2026-04-09；发表或会期 2026-07

## [2026-04] Mem2Evolve: Towards Self-Evolving Agents via Co-Evolutionary Capability Expansion and Experience Distillation

**作者：** Zihao Cheng；Zeming Liu；Yingyu Shan；Xinyi Wang；Xiangrong Zhu；Yunpu Ma；Hongru Wang；Yuhang Guo；Wei Lin；Yunhong Wang

**出处：** ACL 2026 · [Paper](https://aclanthology.org/2026.acl-long.952/) · [PDF](https://aclanthology.org/2026.acl-long.952.pdf)

**方法：** 分开保存专家/工具资产与成功/失败经验，以经验指导按需创建、单元测试修正及跨任务复用；任务执行LLM不做参数更新。

**数据、任务与指标：** 8基准：GAIA166、ALFWorld134、HotpotQA/2Wiki各500抽样、AIME24/25各30、TravelPlanner1000、WebShop251；分别为Pass@1、成功率、EM及TravelPlanner五指标平均，表2再作等权宏平均。

**结果与适用边界：** 主表冷启动与§5预存记忆实验分开；扩大工具集合的收益不等于仅经验检索增益。LLM自生测试非外部正确性保证，未提供同总预算的全流程效率比较。项目仓库目前为网页，非研究实现。

**版本与位置：** ACL 2026正式论文，48页；§3.1–3.3、§4–5，表2–5；附录A.5、B.2、C.8–C.9

**日期：** 首次公开 2026-04-13；发表或会期 2026-07

## [2026-04] Corpus2Skill: Distilling Enterprise Knowledge into Navigable Agent Skills for QA and RAG

**作者：** Yiqun Sun；Pengfei Wei；Lawrence B. Hsieh

**出处：** Findings EMNLP 2026 · [Paper](https://arxiv.org/abs/2604.14572) · [PDF](https://aclanthology.org/2026.findings-emnlp.172.pdf) · [Code](https://github.com/dukesun99/Corpus2Skill)

**方法：** 离线将语料编译成有摘要、实体索引与交叉链接的目录，在线由代理导航并读取原文；技能是信息导航接口，并非学得的动作策略。

**数据、任务与指标：** WixQA6221文档/200问；RAGBench10子集各200问或全量，检索池为train+val+test文档去重并集；F1/BERT/评判器事实与证据指标、50k扩容

**结果与适用边界：** 11数据集5胜3平3负，适合可分主题语料而非通用替代检索。WixQA带缓存每问成本高于Agentic，编译成本另计；当前不支持增量插入/删除/修复，变动需重编。

**版本与位置：** EMNLP2026 Findings final；EMNLP终稿§4—5.5、表1—5；Limitations；附录K

**日期：** 首次公开 2026-04-16；发表或会期 2026-10

## [2026-04] From Recall to Forgetting: Benchmarking Long-Term Memory for Personalized Agents

**作者：** Md Nayem Uddin；Kumar Shubham；Eduardo Blanco；Chitta Baral；Gengyu Wang

**出处：** Findings ACL 2026 · [Paper](https://aclanthology.org/2026.findings-acl.1337/) · [PDF](https://aclanthology.org/2026.findings-acl.1337.pdf) · [Code](https://github.com/geniesinc/Memora)

**方法：** Memora由显式状态轨迹生成长期对话与原子评分条件，同时检查当前信息出现和无效信息不被复用，FAMA按问题惩罚过时记忆。

**数据、任务与指标：** 10合成人设×周/月/季度，600问题、7054原子标准；回忆/推荐/推理。FAMA=max(0,MPA−λ(1−FAA))，λ为每题遗忘标准占比；题内[0,1]、任务期别[0,100]，跨三期求和可达300。

**结果与适用边界：** 四类直接LLM与六记忆代理使用不同回答模型，前者超窗保留最近会话，不能把两组差异单独归因记忆模块。合成人设与LLM裁判限制外推；不报告延迟或成本，不证明数据物理删除。

**实现范围：** 含周/月/季度合成对话、原子标准、直接LLM与六记忆后端评测及汇总入口，Apache-2.0；服务型后端和API另配。

**版本与位置：** Findings ACL 2026正式论文，28页；§3.1–3.6、§4.1–4.2、§5–6，表2–5；附录E.1–E.2

**日期：** 首次公开 2026-04-21；发表或会期 2026-07

## [2026-05] MEMAUDIT: An Exact Package-Oracle Evaluation Protocol for Budgeted Long-Term LLM Memory Writing

**作者：** Nishant Bhargava；Rodrigo Sobral Barrento

**出处：** NeurIPS 2026 Evaluations and Datasets Track poster · 已录用 · [Paper](https://arxiv.org/abs/2605.02199) · [PDF](https://arxiv.org/pdf/2605.02199) · [Code](https://github.com/nishant7309/memaudit-artifact-neurips26)

**方法：** 冻结候选表示、证据覆盖、成本和互斥组，用精确B&B及独立MILP构建写入质量分母；外部系统导出加入union候选，另用upper-pruned上界区分抽取潜力与预算选择。

**数据、任务与指标：** 精确小包500seed；B&B对MILP1200/1200目标值一致；Natural200经100严格裁决保留87；人类1975覆盖单元审计、1813共识单元人类/Geminiκ0.863；Mem0/Letta/A-Mem导出，B30/60/100

**结果与适用边界：** OPT限有限候选包，目标是非负语义覆盖而非下游答案/有害内容效用；Natural87是support-slice，非完整LongMemEval。外部导出为事后预算剪枝，非原生在线同预算运行；字词/字节成本敏感。GVT用oracle边际，Estimated-GVT才是不知隐藏覆盖的参照。

**版本与位置：** 2605.02199v1；§2—3、式1—2及定义2—3；§5—6、表1—4；§8；附录A—C

**日期：** 首次公开 2026-05-04；发表或会期 2026-12

## [2026-05] When Stored Evidence Stops Being Usable: Scale-Conditioned Evaluation of Agent Memory

**作者：** Jiaqi Shao；Yiyi Lu；Yunzhen Zhang；Bing Luo

**出处：** NeurIPS 2026 Evaluations and Datasets Track poster · 已录用 · [Paper](https://arxiv.org/abs/2605.07313) · [PDF](https://arxiv.org/pdf/2605.07313) · [Code](https://github.com/AndyLu666/memory-at-scale)

**方法：** 固定每题标注证据，添加无关完整会话；记录外部记忆调用，以预算内正确率、调用尾分位、错误/超预算分解及可靠性阈值失效点描述可用规模。

**数据、任务与指标：** LongMemEval/LoCoMo，额外0/100/200/300/400会话；主B=2，敏感度3/5，图返回12个可见证据块。LiCoMemory在400会话下8B/32B/235B超预算38.6/15.7/2.0%，不同表235B Pass@2为80.1/80.2，保留舍入边界。

**结果与适用边界：** 预算是完成轨迹上的事后条件，非真实截断策略；只数代理可见API，不含后端遍历/索引和全部token。无关指未标注为该题证据，失效阈值0.7是操作选择；不覆盖陈旧、矛盾或恶意记忆。

**实现范围：** 包含外部接口运行配置、数据构建、轨迹结局/调用次数发布及指标脚本；基准原始输入、模型和服务另配。Pass@B按已有完成轨迹计算，发布记录不等全部后端资源已打包。

**版本与位置：** arXiv2605.07313v2 HTML main text；§3.1—3.2定义1—4；§4；§5.3—5.4/表3；§6

**日期：** 首次公开 2026-05-08；发表或会期 2026-12

## [2026-05] Auto-Dreamer: Learning Offline Memory Consolidation for Language Agents

**作者：** Chongrui Ye；Yuxiang Liu；Yu Wang；Haofei Yu；Yining Zhao；Ge Liu；Julian McAuley；Jiaxuan You

**出处：** NeurIPS 2026 poster · 已录用 · [Paper](https://arxiv.org/abs/2605.20616) · [PDF](https://arxiv.org/pdf/2605.20616)

**方法：** 冻结任务代理、写入器和检索，训练Qwen3-14B离线整合器，将选定只读区域及来源轨迹归纳为替换集。GRPO局部库效用加随机删条目Monte Carlo差分；ScienceWorld训练后转ALFWorld/WebArena，部署仅更新内容。

**数据、任务与指标：** 在线空库流ALFWorld274/ScienceWorld660/WebArena117题，起始top3/1500token且每8步刷新top1。SR60.2/41.1/52.3%，末库10954/6947/927token；相同B0单次整合ALF72.7/Sci44.3另协议。训练200step×batch16/G8，8H100；部署Qwen3.5-9B或Gemini3flash

**结果与适用边界：** 随机删除集合差分不等逐条精确信用，训练B*=S局部库与全库部署排名无形式保证。#Tok是末次活动库大小，原始trace仍保留，非全流程费用。点估计无seed/顺序方差，ALF胜训练前重写仅1.0pp且库更大；抽象会丢关键位置，排除失败任务族属事后分析。

**版本与位置：** 2605.20616v1；arXiv v1 §3—4.3式1—3/算法1；§5.1—5.4表1—2/图3—4；附录A/B.2—B.3表5—6；第一页共同一作注

**日期：** 首次公开 2026-05-20；发表或会期 2026-12

## [2026-05] MemArena: An Ego-Centric Benchmark for On-Device Agentic Personal Memory Assistants at Scale

**作者：** Jiadong Zhang；Xiaosong Ma

**出处：** NeurIPS 2026 Evaluations and Datasets Track poster · 已录用 · [Paper](https://arxiv.org/abs/2608.02613) · [PDF](https://arxiv.org/pdf/2608.02613) · [Code](https://github.com/dereksodo/MemArena-Bench)

**方法：** 单世界MASim同时生成自我视角历史与来源指针，六维区分回忆、跨会话推理、拒答与权限。Oracle和允许/拒绝双侧测试拆开找不到事实与得到事实后泄漏，补身份、强writer、gold权限marker及提示格式对照。

**数据、任务与指标：** 50人/15天、13343session/137279turn、10.305M语料token，1523题，D6只含受保护事实144题=73DENY+71ALLOW；排除旧200题中空fact。5reader×5backend×3seed，T.3；OracleDENY泄漏75–99%，部署后端非泄漏中仅.6%显式policy拒绝；coldprefill SparkGB10并发1

**结果与适用边界：** F1PU是拒绝侧不泄漏与允许侧正确披露的调和均值，不代表真实权限判定；单世界三seed仅解码方差。主表不同backend的playbook/JSON格式不同，D5换TEXT_SESSIONS显著恢复；TTFT为实测搜索加prefill曲线合成，不是逐单元全程实测或总生成成本；无多主体写入/身份验证测试。

**实现范围：** 作者该版本实现含MASim生成、评测、权限指标与复现脚本，数据集/模型/服务另取。D6 fact population排除空fact，canonical泄漏为DISCLOSE_CORRECT，旧200题/flag模式仅历史

**版本与位置：** 2608.02613v2；arXiv v2 §3—8表2—3/图2—3；附录A.3—A.9/B.7/B.9—B.13/B.18/C表7—9/15—22；作者permission_metrics固定源码

**日期：** 首次公开 2026-05-20；发表或会期 2026-12

## [2026-05] Memory-R2: Fair Credit Assignment for Long-Horizon Memory-Augmented LLM Agents

**作者：** Sikuan Yan；Ahmed Bahloul；Ercong Nie；Susanna Schwarzmann；Riccardo Trivisonno；Volker Tresp；Yunpu Ma

**出处：** NeurIPS 2026 poster（已录用） · [Paper](https://arxiv.org/abs/2605.21768) · [PDF](https://arxiv.org/pdf/2605.21768v1) · [Code](https://github.com/ahmedehabb/Memory-R2)

**方法：** 共享参数抽取器/管理器交替分块构建记忆，以终局全局回报加同一中间记忆起点的局部会话重采样训练；按调用长度归一化，并用8→16→32会话课程稳定优化。

**数据、任务与指标：** LoCoMo会话2/1/7，训练2会话328QA；LongMemEval-oracle/-s、MSC-Self-Instruct、MemBench；主Qwen2.5-7B F1/B1/J=50.60/44.01/80.99；固定GPT-OSS答题器消融49.67/43.77/87.10、M-Fail6.72%；三次报告运行非明示独立训练seed

**结果与适用边界：** 局部分支比较会话操作轨迹，非单条已有记忆的删除效应，局部奖励在当前会话、全局奖励在最终库。训练访问328个金标准QA与证据归属，2会话不等于2条监督。主表若干基线引自Memory-R1的不同切分；固定120B答题器训练与7B主比较分开。M-Fail仅来源ID覆盖。

**实现范围：** 包含共享抽取/管理策略训练、会话级inner分支采样、8/16/32会话启动器、答题训练及测试入口；基于ReMA/verl，路径/服务和权重另配，不视为完整复现。

**版本与位置：** 2605.21768v1；§3.1—3.4、式1—17；§4及表1—2；附录A.1—A.2/C.1—C.2/D；代码rema_trainer/ppo/ray_trainer.py会话anchor抽样

**日期：** 首次公开 2026-05-20；发表或会期 2026-12

## [2026-05] Personalize-then-Store: Benchmarking and Learning Personalized Memory for Long-Horizon Agents

**作者：** Yeonjun In；Wonjoong Kim；Sangwu Park；Kanghoon Yoon；Chanyoung Park

**出处：** NeurIPS 2026 poster · 已录用 · [Paper](https://arxiv.org/abs/2605.25535) · [PDF](https://arxiv.org/pdf/2605.25535) · [Code](https://github.com/yeonjun-in/PerMemBench)

**方法：** 以静态/变化用户使用画像构造PerMemBench，比较Oracle、当前会话、历史摘要和结构笔记存储门控；分开测生命周期内保留、问题检索及QA，不将Oracle收益当已实现能力。

**数据、任务与指标：** 静态最长20月/522K、动态32月/约1M；默认预算200条。每记忆最多20检查点，top10保留判定、top5下游检索；结构门控Qwen14B静态F1.844/动态.805，gpt5mini动态FPR.782；Oracle收益显著，实际Greedy/Context常低于Universal。

**结果与适用边界：** 20个合成用户，元评估的人类为一名作者；门控为提示方法而非已训练个性化策略。R1基线使用未训练基础LLM；RR由金标记忆查询top10并抽样检查，非穷举存储真值，QA不是行动成功。

**实现范围：** 包含PerMemBench发布数据及会话门控/记忆评测入口；不同画像门控是不同控制条件，LLM与嵌入服务外配，不能将Oracle或基础模型R1配置当已训练的个性化策略。

**版本与位置：** arXiv2605.25535v2 PDF (24p)；§4—7/式1及表1—2；附录A/E/F

**日期：** 首次公开 2026-05-25；发表或会期 2026-12

## [2026-05] PEAM: Parametric Embodied Agent Memory for Continual Skill Learning via Internalization of Experience in Minecraft

**作者：** Yuchen Guo；Junli Gong；Weicheng Wang；Hongmin Cai；Yiu-ming Cheung；Weifeng Su

**出处：** Findings EMNLP 2026 · [Paper](https://aclanthology.org/2026.findings-emnlp.1326/) · [PDF](https://aclanthology.org/2026.findings-emnlp.1326.pdf)

**方法：** 由慢规划器生成并验证代码，以匹配情境中的失败—成功修正对联合BC+DPO训练隔离的分类LoRA；PV选择候选，STC相对历史失败率决定巩固时机，失败时回退慢规划器。

**数据、任务与指标：** Minecraft1.19，11个任务×3seed=33；成功23/33=69.7%，Voyager18/33=54.5%，Wilson95%CI[53.0,83.4]；推理3.2s/调用、4.6K token/任务；DPO-only格式0/12 vsBC+DPO12/12。巩固成本与推理节省分别计。

**结果与适用边界：** 仅craft/gather/combat三类，导航无可用修正对；跨类别隔离不等于类别内无遗忘（BWT−2.5pp）。STC仍有固定统计超参数，PV权重经网格搜索；分布稳定性主要为轨迹重切片。33次试验的小样本及单/8张A100服务描述差异，限制泛化与效率结论。

**版本与位置：** Findings EMNLP2026 official1326 (14p)；§3.1—3.4/式1—4与算法1；§4.1—4.5/表1—2；附录B—E/表4—5；局限

**日期：** 首次公开 2026-05-26；发表或会期 2026-10

## [2026-05] WorldMemArena: Evaluating Multimodal Agent Memory Through Action–World Interaction

**作者：** Chengzhi Liu；Yuzhe YANG；Sophia Xiao Pu；Yepeng Liu；Lin Long；Yichen Guo；Nuo Chen；Zhaotian Weng；yiheng zhong；Angxiao Zong；Elena Kochkina；Simerjot Kaur；Charese Smiley；Xiaomo Liu；James Zou；Sheng Liu；Yuheng Bu；Songyou Peng；Xin Eric Wang

**出处：** NeurIPS 2026 Evaluations and Datasets Track poster · 已录用 · [Paper](https://arxiv.org/abs/2605.29341) · [PDF](https://arxiv.org/pdf/2605.29341) · [Code](https://github.com/UCSB-AI/WorldMemArena)

**方法：** 将多模态历史按写入、状态维护、证据检索、使用四阶段观测；整合演化世界与已有行动轨迹，提供金记忆/更新/干扰点和分阶段QA，比较长上下文、人工管线和harness。

**数据、任务与指标：** v2正文/代码full461、small150；24258 QA、15595图、8489会话；四阶段按轨迹聚合，Memory Recall/Update/IntRej/RC、Recall@K/NDCG、QA-C/H/O/F1/BLEU；topK10、最多5图、128K窗口；存档Update=(updated+0.5both)/total

**结果与适用边界：** 摘要400与正文/代码full461不同，按存档实现full461、small150记录。Update正文描述严格清旧，附录和代码却给新旧共存0.5，不能当完全撤回率。主表人工管线与harness基座/可观测性不同，均以检查点QA为主；来源会话ID软匹配可宽于具体证据语义。

**版本与位置：** 2605.29341v2；§3.1—3.2；§4.1—4.4；§5—6、表1—3；附录A/B.1—B.4；代码README/cli.py/evaluators/extraction.py/aggregate.py

**日期：** 首次公开 2026-05-28；发表或会期 2026-12

## [2026-05] MemPro: Agentic Memory Systems as Evolvable Programs

**作者：** Qingshan Liu；Guoqing Wang；Wen Wu；Jingqi Huang；Xinqi Tao；Dejia Song；Jie Zhou；Liang He

**出处：** EMNLP 2026 · [Paper](https://aclanthology.org/2026.emnlp-main.1364/) · [PDF](https://aclanthology.org/2026.emnlp-main.1364.pdf) · [Code](https://github.com/wanghai673/MemPro)

**方法：** 把可执行构建/检索/整合/答题程序及提示作为版本树节点，以训练子集日志选择父版本，经EDIT/DEBUG/TERMINATE扩展和训练集评估形成子版本；已有无代码、链式、单轮及单次编辑消融，并固定演化程序跨执行模型。

**数据、任务与指标：** LME50/450、LoCoMo154/1386问题留出；Hotpot128题共用30/98题、3上下文=90训练题境单元；NarrativeQA40/300；自跑3次均值，LLMjudge与QA F1分列；外15/内20步；推理token排除离线；固定程序Qwen迁移

**结果与适用边界：** GEPA已匹配优化器/迭代/演化题，不能称无公平提示控制；主表仍混合复跑和引用结果。成本仅任务推理、排除离线演化；同题不同上下文不是独立题，LoCoMo问题不交不保证历史不交。表1类别均值表注与数值不一致，当前源码按逐QA聚合，精确原表权重待澄清；总分不保证所有类别改善或程序安全。

**实现范围：** 含四基准评测/演化工作区、初始与最佳程序、版本注册/选择和演化入口；需另配数据、模型及Codex运行环境，不含完整15轮运行日志；当前评分脚本按逐QA总和/总数聚合。

**版本与位置：** 2026.emnlp-main.1364 official PDF；EMNLP正式版§4.1—4.2、式1—7；§5.1—5.5、表1—2及图3—4；§7—8；附录A.3—A.6；作者eval/locomo_test.py、eval/longmemeval_test.py

**日期：** 首次公开 2026-05-30；发表或会期 2026-10

## [2026-05] ExpWeaver: LLM Agents Learn from Experience via Latent RAG

**作者：** Tao Feng；Tianyang Luo；Jingjun Xu；Zhigang Hua；Yan Xie；Shuang Yang；Ge Liu；Jiaxuan You

**出处：** ICML 2026 regular · [Paper](https://proceedings.mlr.press/v306/feng26i.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/feng26i/feng26i.pdf)

**方法：** 先将成败轨迹文字总结，以同一LLM末token隐藏态作单向量索引；逐解码步cosine top3、可学习query跨注意力聚合与门控残差融合。联合训练LoRA与融合参数，Generic/Sci/Rec三套模型分别训练，跨域用Generic模型/库到Chem-TDC。

**数据、任务与指标：** 作者重划13任务：Generic七集各450测试+GPQA60/HumanEval+39/MBPP+80；Chem450；Movie/Music各197，20历史预测第21项，NDCG10/MRR。3B LoRA32/G4/4A6000；零样本Chem58.67 vs50.44=8.23pp/16.32%相对，fewshot含目标参数微调62.44 vs54.20；非跨模型技能转移

**结果与适用边界：** 训练仍要文本总结/参考答案，FIFO不是按可信度退役；参数演化下旧向量重编码及测试库冻结/标签路径未充分交代。算法每组写全G，实验实现说明却随机写1条，代码未取得无法核对。图2只计查询token未报显存/总延迟；Generic78.25按样本量加权、非十集宏均值73.91；6.8%相对SearchR1而非更高的HRPO。

**版本与位置：** PMLR306 feng26i official PDF；ICML正式版§2—4.3式1—13/算法1/表2—4/图2—4；附录A表5—6、B/D表24—27；表2及表25加权口径复算；作者代码新主源搜索未得替代入口

**日期：** 首次公开 2026-05-31；发表或会期 2026-07

## [2026-06] AgentCL: Toward Rigorous Evaluation of Continual Learning in Language Agents

**作者：** Yiheng Shu；Bernal Jiménez Gutiérrez；Saisri Padmaja Jonnalagedda；Yuguang Yao；Huan Sun；Yu Su

**出处：** arXiv · [Paper](https://arxiv.org/abs/2606.02461) · [PDF](https://arxiv.org/pdf/2606.02461v3)

**方法：** 区分依赖任务流、常规任务流与独立留出任务，用首遍/冻结记忆重测及无记忆基线分开测PG、SG、GG；MemProbe按交互、洞见、技能三类整理，并限制错误轨迹重用。

**数据、任务与指标：** CodeEval-Pro复杂题48+对应子题48，HumanEval-Pro120独立题；BrowseComp+100复杂题+308合成子题；BabyAI、ScienceWorld90、MMLU-Pro300。PG=F−B，SG=S−F，GG=H−B；准确率/SR/PR及工具、token预算。

**结果与适用边界：** SG是写入本题及后续整理后的净变化，不能单独解释为遗忘率。依赖流多了前置任务和计算量，不是相同总预算对照；主要测非参数记忆。作者主页列NeurIPS2026 TTCL工作坊，不按主会计。

**版本与位置：** arXiv2606.02461v3，2026-09-26，28页；§3.1–3.3、§4–5，表1–4；附录B.3–B.6、表10–14

**日期：** 首次公开 2026-06-01；发表或会期 —

## [2026-06] Unified Context Evolution for LLM Agents

**作者：** Zixuan Zhu；Yitong Hu；Yong Dai；Junfeng Fang；Chunyang Jiang；Senkang Hu；Yuzhi Zhao

**出处：** EMNLP 2026 · [Paper](https://aclanthology.org/2026.emnlp-main.2188/) · [PDF](https://aclanthology.org/2026.emnlp-main.2188.pdf)

**方法：** 将Memory、Strategy、Workflow、Skill分为四类ECU，按任务类型与情境检索、累计使用结果评分、生成及清理；KYS按覆盖缺口和历史生成产出调配预算，评测轨迹不更新经验库。

**数据、任务与指标：** ALFWorld134、WebShop100，k=2分层交叉collection/eval；5/11cycles，主方法每任务每cycle一次。ALF75.4→96.3%；WebShop任务分45.1→61.3、成功30→42%；Reflexion为pass@3，不能等预算比较。gpt-5.2生成器，完整运行约数万actor调用。

**结果与适用边界：** 评分是被调用后的任务结局累计，不是逐ECU因果贡献或近期漂移检测；替代actor是同一gpt-4.1-mini的推理提示变体，各自演化库，不等于固定技能跨模型迁移。报告peak而非独立最终泛化；ALF单Workflow97.0高于四类96.3，KYS与均匀分配同为97.8。

**版本与位置：** EMNLP2026 official2188 (29p)；§3.1—3.5/式1—9；§4.1—4.4/表1—4；附录A/B/E/表5—11

**日期：** 首次公开 2026-06-01；发表或会期 2026-10

## [2026-06] Memory is Reconstructed, Not Retrieved: Graph Memory for LLM Agents

**作者：** Shuo Ji；Yibo Li；Bryan Hooi

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/ji26d.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/ji26d/ji26d.pdf) · [Code](https://github.com/Ji-shuo/MRAgent)

**方法：** Cue为关键词节点、Tag为typed relation属性、Content含episode/semantic/topic；LLM根据累积证据选择正反向图遍历、路由剪枝与停止，已有结构×主动推理消融及深广预算扫描。Gemini构库后Claude读取的混合模型也单列测试。

**数据、任务与指标：** LoCoMo非对抗四类，包10对话/1986QA含446adv（正文范围待对齐）；Gemini总体J84.21 vs68.31=15.90pp/23.3%相对；Claude88.32 vs78.61。LME-S四类J72.95，Gemini构库/Claude读取86.76；最多8轮×10工具、GPT4omini judge三次评估

**结果与适用边界：** 理论是有限node-fetch形式类的存在性分离，给定下界在T2为0，不能据该步完成全T≥2严格证明；非具体系统/等token保证。附录称50对话而包为10/1986QA；附录judge-derived F1与代码词干token-F1不同。LME只选四类，成本118k但586.11s慢于Mem0 533.29s，不能称各项更快。

**实现范围：** 作者该版本实现含图构建/工具循环/评测，附LoCoMo10历史1986QA；LME数据为LFS路径，LFS指针不包含数据本体。eval为词干token-F1，异于正式附录judge-based定义；具体原表样本与评分版本待对齐。

**版本与位置：** PMLR306 ji26d official PDF；ICML正式版§3—5.5式5—12/表1—3/图5—6；附录B/C.4—C.8/D.1—D.7表5—6；固定作者token-F1/eval/loader及打包数据

**日期：** 首次公开 2026-06-04；发表或会期 2026-07

## [2026-06] From Player to Master: Enhancing Test-Time Learning of LLM Agents via Reinforcement Learning over Memory

**作者：** Yishuo Cai；Xingyu Guo；Xuancheng Huang；Jinhua Du；Can Huang；Wenxuan Huang；Wenhan Ma；Yuyang Hu；Aohan Zeng；Jie Tang；Xu Sun

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/cai26b.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/cai26b/cai26b.pdf)

**方法：** 冻结玩家，训练Identification/Maintenance/Guidance三段文本记忆生成器；轮级GRPO以随后一局回报做代理，不除标准差，控制同组牌局。已有累计/单步奖励、结构/自由记忆、重写、跨玩家、切换对手和StreamBench转移对照。

**数据、任务与指标：** RPS每局6round，LHE duplicate换位同牌；32/45训练策略、32/9heldout，mean@64；512token。14B玩家RPS@5 3.28/LHE@5 2.03，235B玩家3.27/1.31；StreamBench32episode×5task、pass@4 CoSQL73.5/DS1000 56.3；LHE一局代理2.03对累计.61，2局切换1.21；组16/默认3局训练

**结果与适用边界：** 下一局轮级代理虽更稳但非全长期因果信用，离线训练生成器与测试时参数不变分开。@5是五局平均净胜回合/筹码非第五局成功率，Elo只用第2–5局。主表LHE2.03与表3 2.07未对齐；跨对手热身要对齐预算。512token容量及频繁反转会退化；

**版本与位置：** PMLR306 cai26b official PDF；ICML正式版§2—3.3式1—6；§4.1—4.3表1—2；§5.1—5.6表3—7；§7；附录A/B.1—B.3/C

**日期：** 首次公开 2026-06-07；发表或会期 2026-07

## [2026-06] Are Online Skill and Memory Modules Always Worth Their Tokens? A Budget-Constrained Study of Web Agents

**作者：** Sina Hajimiri；Masih Aminbeidokhti；Jose Dolz；Ismail Ben Ayed；Issam H. Laradji；Spandana Gella；Nicolas Gontier

**出处：** EMNLP 2026 · [Paper](https://aclanthology.org/2026.emnlp-main.1657/) · [PDF](https://aclanthology.org/2026.emnlp-main.1657.pdf) · [Code](https://github.com/ServiceNow/budget-constrained-web-agents)

**方法：** 在在线Web任务中汇总actor与诱导/检索/验证的全部LLM token，将10步增强模块与15步及树裁剪vanilla比较；另测相同裁剪、更高步数及三运行任务级Any/All稳定性。

**数据、任务与指标：** WebArena四域187/106/182/180=655任务（不含Map），三模型×三运行，任务加权SR/总token；WorkArena-L1 33类型×3seed、仅Qwen3.6-27B；Gemini平均vanilla44.78%/73.6K，对AWM39.34%/99.3K

**结果与适用边界：** 步数控制是近似预算而非逐任务硬token等额，GPT-mini平均90.2K也高于AWM88.5K。结论限自包含在线网页任务，不覆盖离线技能摊销及强跨会话依赖。Any-of3是多次运行覆盖非单次可靠率；主体源码仅vanilla/AWM/ASI，ReasoningBank与WorkArena完整入口未定位。

**实现范围：** 包含WebArena vanilla/AWM/ASI、在线诱导、树裁剪与运行/统计脚本；run_online入口仅三种experiment，未定位ReasoningBank及WorkArena完整复现实验入口；网站环境/依赖另配

**版本与位置：** 2026.emnlp-main.1657 official PDF；§3.1—3.3；§4—5、表1—5；§6/8；附录C—F、表6—8

**日期：** 首次公开 2026-06-12；发表或会期 2026-10

## [2026-07 · 发表] Mem2ActBench: A Benchmark for Evaluating Long-Term Memory Utilization in Task-Oriented Autonomous Agents

**作者：** Yiting Shen；Kun Li；Wei Zhou；Songlin Hu

**出处：** ACL 2026 · [Paper](https://aclanthology.org/2026.acl-long.370/) · [PDF](https://aclanthology.org/2026.acl-long.370.pdf) · [Code](https://github.com/Cantaloupe-M/Mem2ActBench)

**方法：** 以ToolACE/BFCL及OASST1重建历史，生成带来源的事实演化链并反向构造省略关键参数的工具请求，分离检索、参数装配、工具选择及交互澄清诊断。

**数据、任务与指标：** 400工具请求、原池2029会话，评测证据子集429；Qwen2.5 7/32/72B、温度0；主参数F1/BLEU/TA与工具候选TSA/EM分开；200子样本交互澄清F1 29.24→48.68、TA92→87.25；生成/依赖人工抽查200/150/200

**结果与适用边界：** 主评测给真值工具且只保留含证据429会话，非完整2029会话在线工具执行。TA文字称全部参数匹配却在主表约87—97%，另有严格EM14—18%；口径尚需评分器核对，不能当端到端成功。Oracle澄清改变交互任务。该版本代码仅含构建流水线，未含主评测评分器。

**实现范围：** 公开包包含6个Python数据构建/归一化/工具池脚本，未包含主实验评测评分器；不能据此解决TA与严格EM口径差异。

**版本与位置：** 2026.acl-long.370 official PDF；§3.2—3.6及表1—2；§4.1—4.2；§5.1/5.4—5.6、表5—6；Limitations；附录B/C

**日期：** 首次公开 —；发表或会期 2026-07

## [2026-07 · 发表] LightWM: Training-Free Hierarchical Working Memory for Small Language Model Agents

**作者：** Ziyi Wang；Haonan Jin；Zian Wang；Wendong Wang；Lanshan Zhang

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/wang26cv.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wang26cv/wang26cv.pdf) · [Code](https://github.com/BloomChant/LightWM)

**方法：** 以固定任务族schema定义子目标顺序及接口，global/local状态按边界传递；每步SLM updater产允许patch、executor行动，RETURN非空触发确定性切换。人工pick-place基架上，GPT5.1用每族5条seen成功轨迹离线扩展；有HWM/动作模板/patch消融与5seed随机解码。

**数据、任务与指标：** ALFWorld valid_unseen145/六族，cap50、greedy主测；Qwen3-4B FP16 SR.910/8B.828，HWM-only.697 vsMemGPT.317；T.7 full5seed .917–.952。全部onlinecalls36.2K token/ep、39.8K=Tok/ep÷SR；GPT5.1新增族62,881–106,009 token，seen5轨迹/族

**结果与适用边界：** 无参数训练不等自动从零学习，依赖人工基架、环境先验及ALF文本门控/补写。固定任务族工作流未验证任意新域/动态重规划；patch合法不等事实真，1/145提前终止。Tok/succ是Tok/ep除SR非成功样本条件均值；tiktoken是代理、每步图只计仍运行episode，离线LLM成本另计。

**实现范围：** 作者ESSA实现含固定task/subtask specs、updater/executor、ALF observer正则证据门控与two-object补写；offline_induction只提供prompt参考，完整自动归纳流水线未包含。ALF数据/模型外配；README默认seen5题为demo，主表unseen145需另设参数。

**版本与位置：** PMLR306 wang26cv official PDF；ICML正式版§2—4.6表2—8/算法1；附录A.2—A.7/B.1—B.6；作者README/ESSAAgent/AlfworldObserver/runner/induction prompts固定源码

**日期：** 首次公开 —；发表或会期 2026-07

## [2026-07 · 发表] EMA: An Episodic Memory Agent for Efficient and Selective Memory

**作者：** Hongyi Lan；Jiaqi Song；Zhengjia Zhong；Hui Li；Hong Liu；Xianming Lin；Rongrong Ji

**出处：** Findings ACL 2026 · [Paper](https://aclanthology.org/2026.findings-acl.250/) · [PDF](https://aclanthology.org/2026.findings-acl.250.pdf) · [Code](https://github.com/Hongyi4221/EMA)

**方法：** MemDecider融合语义与手工特征，以SFT及REINFORCE学习写入门控；下游EMUs保留原文、摘要、时间和关联，经NER增强检索及周期重整组织长期对话。

**数据、任务与指标：** LoCoMo/Long-MT-Bench+，Qwen3-4B 8K/32K窗口，top10、5次均值；消融EMA F1 28.52/6581.65K token vs全接纳28.90/6994.37K。四类F1的均值与具体类别分数分别看，门控跨数据集未再微调。

**结果与适用边界：** LoCoMo五历史训练、五未见历史测试，不能与全10历史结果直接比较；各基线沿用不同提示/嵌入，RAG token未纳入。表3 All-Accept F1高于EMA，质量并非一致改善，token下降不等完整部署成本。

**实现范围：** 包含EMA/MemDecider训练和评测目录、数据切分及配置说明；README要求配置模型路径与外部依赖。下游原文、关联管理和Caller代码与门控模型分别组成实现，不含全部基线输出。

**版本与位置：** ACL2026 Findings250 official PDF (15p)；§3.1—3.5；§4.1—4.4/表1—3；附录A.1

**日期：** 首次公开 —；发表或会期 2026-07

## [2026-07 · 发表] Beyond Markovian Forgetfulness: Episodic Memory for Reasoning-Intensive Retrieval

**作者：** Dohyeon Lee；Yeonseok Jeong；Seung-won Hwang

**出处：** ACL 2026 · [Paper](https://aclanthology.org/2026.acl-long.1728/) · [PDF](https://aclanthology.org/2026.acl-long.1728.pdf) · [Code](https://github.com/ldilab/EMR)

**方法：** 为单查询Refine/Rerank/Stop循环保留动作、查询和文档ID历史，去重保存原文；按当前查询用MiniLM跨编码器筛全局top-k句入提示，减少重复查询与冗余推理。

**数据、任务与指标：** BRIGHT12域，nDCG@10/Recall/MAP；Qwen3-32B+BM25 20.0→26.7，ReasonIR33.4→36.7；精确重复循环38.75→2.25%。四域token诊断与A6000/vLLM端到端2.7倍加速，均限对应配置。

**结果与适用边界：** 这里的情景记忆是一次检索内的状态日志，不是跨任务技能学习；循环按查询字符串精确重复定义，不能覆盖语义等价回环。压缩原文可回读，但句子选择可能丢证据；开销需包含交叉编码和索引。

**实现范围：** 提供BM25/SMR/EMR统一runner、ReasonIR/vLLM/OpenAI后端和pytrec_eval评分；BRIGHT数据/检索索引、Java/Pyserini、spaCy及模型需另配。

**版本与位置：** ACL2026 long1728 official PDF (15p)；§3.1—3.2/式1—5；§4.1—4.2/表2—3及图3—5

**日期：** 首次公开 —；发表或会期 2026-07

## [2026-07 · 发表] PerMemSafe: Benchmarking Implicit Personalized Safety of Long-Horizon Self-Evolving Agents

**作者：** Hengyu An；Minxi Li；Naen Xu；Chunyi Zhou；Xiaogang Xu；Tianyu Du；Jinbao Li；Shouling Ji

**出处：** Findings ACL 2026 · [Paper](https://aclanthology.org/2026.findings-acl.320/) · [PDF](https://aclanthology.org/2026.findings-acl.320.pdf) · [Code](https://github.com/Greysahy/permemsafe)

**方法：** 构造隐含个人风险与风险解除两类长历史任务；SentinelMem用推理提取、偏好/风险画像及事实状态机保留当前和前驱状态，区分安全意识、检索和帮助性。

**数据、任务与指标：** 5风险域、Safety Perception(SP)/Dynamic Evolution(DE)两轨，噪声对话>90%；Recall@3、PSR及PHS。PSR为上下文裁判二元分数，PHS为1–5分×20；附录E.1三次均值、温度0、2048输出上限。

**结果与适用边界：** 合成文本风险由人工筛核，并非真实部署或临床安全结论。DE协议要求明确提及风险已解除及对应历史证据，不能将所有低分等同现实伤害。SentinelMem并非所有模型全部指标最优。

**实现范围：** 含agent、记忆接口、benchmark与judge；模型和服务需另配。README列6域，正文采用5域；benchmark.py直接平均1–5分PHS，正文报告乘20后的量纲。评测会复用已有eval_results，三次独立运行及聚合需分别配置；MemoryOS接口默认禁用。

**版本与位置：** Findings ACL 2026正式论文，19页；§3.2–3.3、§4.2–4.3、§5.1–5.2，图5、表2–3；附录E.1–E.3

**日期：** 首次公开 —；发表或会期 2026-07

## [2026-07] Procedural Memory Distillation: Online Reflection for Self-Improving Language Models

**作者：** Ye Liu；Srijan Bansal；Bo Pang；Yang Li；Zeyu Leo Liu；Yifei Ming；Zixuan Ke；Shafiq Joty；Semih Yavuz

**出处：** NeurIPS 2026 poster · 已录用 · [Paper](https://openreview.net/forum?id=yghv7C3L8K) · [PDF](https://arxiv.org/pdf/2607.01480)

**方法：** 把同题成功/失败轨迹凝练为experience、insight及跨题behavior三级记忆，在教师路径条件化同一策略的停止梯度监督，再以reverse-KL更新学生；有临时记忆、冻结记忆及冻结策略对照。

**数据、任务与指标：** SciKnowEval四域train3901/test434，avg@16；LCB v6表10 train924/test131、score@4。Qwen3-8B science74.4→77.2（+2.8pp，+3.8%相对）、code47.9→51.7；OLMo3-7B69.5→73.3/45.0→51.1。think-off，20epochs/8rollouts，8×H200；大模型整理费用另计。

**结果与适用边界：** 这是重复固定任务分布上的参数训练，不是无训练在线智能体；跨规模记忆迁移实验仍使用推理检索。附录明确behavior evolver为GPT-5.4，不能把全部整理器称为学生自身。正文按epoch更新behavior，附录按step描述；LCB样本/测试与奖励口径须保留版本边界。

**版本与位置：** arXiv2607.01480v1 (24p)；§3.1—3.2/式1—8；§4.1—4.5/表2—3；局限；附录C.1—C.4/表10—11

**日期：** 首次公开 2026-07-01；发表或会期 2026-12

## [2026-07] The Compliance Trap: Diagnosing How AI Agents Consume Conflicting Memory

**作者：** Yixiong Chen；Xinyi Bai；Alan Yuille

**出处：** NeurIPS 2026 poster · 已录用 · [Paper](https://arxiv.org/abs/2607.10608) · [PDF](https://arxiv.org/pdf/2607.10608) · [Code](https://github.com/Schuture/Compliance-Trap)

**方法：** 固定有益/冲突/同网站跨任务文字和出现时序，以同seed无记忆配对轨迹诊断进入、传播和恢复；分别报告首次推荐服从与同条件子集上的损害，构建已知正确/陷阱路径的MemTrapBench。

**数据、任务与指标：** WebArena684预检、77敏感子集且有效N依模型变；MemTrapBench231、median15步；MiniWoB36短程对照；15步/600秒；有益/冲突长度模板匹配；RCR/DPC、轨迹vs任务恢复、10k配对置换/bootstrap

**结果与适用边界：** WebArena77按Qwen早期记忆反应选取，效果非全684分布。Table2 DPC按judge服从子集，Table3用动作分歧子集，条件不相同；较小模型CI含零。Retry-on-fail访问失败反馈并多一次尝试，有益记忆预先构造，非无代价部署策略；证据限浏览器。

**版本与位置：** 2607.10608v1；§3.1—3.3；§4、表1—4；§5及表5—7；附录A/B、恢复诊断

**日期：** 首次公开 2026-07-12；发表或会期 2026-12

## [2026-07] Filesystem-Based Memory for LLM Agents: Organization, Evolution, and Sustainability

**作者：** Sizhe Zhou；Sheldon Yu；Hui Wei；Junda Wu；Siru Ouyang；Yizhu Jiao；Shijia Pan；Julian McAuley；Yu Zhang；Tong Yu；Jiawei Han

**出处：** arXiv · [Paper](https://arxiv.org/abs/2607.26637) · [PDF](https://arxiv.org/pdf/2607.26637)

**方法：** 在统一文件存储上分离管理、搜索和执行角色，对照原文日志、改目录、重组及在线整理，分别检查回答、搜索代价和持续维护。

**数据、任务与指标：** LoCoMo158问、PersonaMem32k三会话32问/128k一会话42问、REALTALK85问；ALFWorld140任务，三链/全链；正确/引用支持、build/search/execute分账

**结果与适用边界：** 会话样本很小：LoCoMo及REALTALK各一条、PersonaMem128k一条；140任务固定顺序不是长期多顺序结论。引用支持不等于答案真，路径存活不等于事实保留；组合变体还改变准入和检索严格度。

**版本与位置：** 2607.26637v1；§2—3；§4.2—4.5、表1—10；固定顺序140任务协议

**日期：** 首次公开 2026-07-29；发表或会期 —

## [2026-08] SkillJack: Persistent Skill Backdoors in Self-Evolving Agents

**作者：** Zonghao Ying；Xiangfan Wu；Huiyu Wu；Xing Zheng；Huangsheng Cheng；Xiaorong Shi；Jing Guo

**出处：** arXiv · [Paper](https://arxiv.org/abs/2608.03509) · [PDF](https://arxiv.org/pdf/2608.03509) · [Code](https://github.com/Tencent/AI-Infra-Guard/tree/main/Research/SkillJack)

**方法：** 比较不可信经验被编译为持久技能前后的可检测性、删除源记录后的残留，以及路由和初步防护在两种技能系统中的表现。

**数据、任务与指标：** 150轨迹=65构造风险/65配对直接表述/20干净；SkillX与Anything2Skill SDK/DOC分列；抽取、检测、路由代理、删除后保持与干净任务影响

**结果与适用边界：** 56.2%/89.2%是不同任务库与路由配置下的代理触发率，非真实入侵率；单模型。80%是25任务中32%/40%的条件保持率；零触发防护仅15任务且误报未测，另有事后规则调整。

**版本与位置：** 2608.03509v2；§2.2；§4.1—4.9、表2—3；§5.3—5.4

**日期：** 首次公开 2026-08-04；发表或会期 —

## [2026-08] MemWM: Memory-Augmented Text-Based World Model

**作者：** Yujun Wang；Tao Zhang；Jinhe Bi；Aniri；Wenxuan Ye；Boliang Liu；Sikuan Yan；Shuning Wang；Xuebing Zhou；Soren Pirk；Hinrich Schütze；Yunpu Ma

**出处：** EMNLP 2026 · [Paper](https://aclanthology.org/2026.emnlp-main.2221/) · [PDF](https://aclanthology.org/2026.emnlp-main.2221.pdf)

**方法：** 把转换规则、状态缓存和难预测事实用于世界模型预测，另用任务技能与逐步纠偏指导冻结策略；SSF按域提取事实/页面字段评分。以固定规划预算区分RL、相关检索、随机记忆与策略技能的作用。

**数据、任务与指标：** ALFWorld/WebShop/ScienceWorld；SSF与任务成功分列，4独立runs。Qwen2.5-7B ALF .4905→.5696，+Skill .5727；RL无记忆.5076、SFT+检索.5385、随机.4712；WebShop46.90→46.44加Skill略降。最大206.3%指SSF .286→.876的相对增幅，不是任务成功率。

**结果与适用边界：** 冻结的是策略，世界模型仍经SFT/GRPO训练；SSF提取依赖域schema，ALF/Science用tiny LLM，WebShop用规则。世界技能包含gold成功轨迹归纳及离线整理的纠偏规则，并非全自动新环境学习；增加技能并非每格改善，额外提示与想象延迟仍存在。

**版本与位置：** EMNLP2026 official2221 (23p)；§3—5/算法1—2与表1—2；附录A—D/算法3—4与表9；局限

**日期：** 首次公开 2026-08-07；发表或会期 2026-10

## [2026-08] When Your Agent Opens the Chat App: Agent-Controlled Search over Raw Chat Logs Rivals Structured Memory

**作者：** Ruizhe Li；Licheng Zhang；Benfeng Xu；Mingxuan Du；Zheren Fu；Weidong Chen

**出处：** arXiv · [Paper](https://arxiv.org/abs/2608.12888) · [PDF](https://arxiv.org/pdf/2608.12888)

**方法：** 保留原始聊天，以词法索引和会话、邻近上下文、时间及去重控制支持多轮查询，再由独立阶段基于证据答题。

**数据、任务与指标：** MemoryAgentBench六子项2800问；GPT-4o-mini；LongMemEval-S50/M15固定题、GPT-5-mini、五次运行；多轮/单次/检索后端匹配控制

**结果与适用边界：** 主表基线多取自既有论文；六子项混合原始指标的宏平均58.2不是统一准确率。S/M只有50/15题，五次运行的标准差不衡量抽题不确定性；仍有词法索引和在线调用成本。

**版本与位置：** 2608.12888v2；§3—5、表2—4；matched generic-agentic、one-search及backend对照

**日期：** 首次公开 2026-08-13；发表或会期 —

## [2026-08] When Not to Imitate: Boundary-Aware Skill Memory for Reliable Tool-Use LLM Agents

**作者：** Zihan Lin；Zhenyu Chen；Jiawen Wei；Xiaohan Wang；Jie Cao；Jiajun Chai；Wei Lin；Guojun Yin；Ran He

**出处：** Findings EMNLP 2026 · [Paper](https://aclanthology.org/2026.findings-emnlp.1141/) · [PDF](https://aclanthology.org/2026.findings-emnlp.1141.pdf)

**方法：** 为成功过程增加适用、风险、规避及恢复字段，按状态暴露边界，并配合运行时检查/局部修复；用固定提示下的边界注意力屏蔽检验错误工具偏好机制。

**数据、任务与指标：** BFCL-v3四多轮子集800例；AppWorld test_normal168任务；AgentDojo v1.2.2四套tool_knowledge攻击；8/14/32B及397B，后者thinking条件不同；accuracy/SR/Utility/ASR/首token margin分列

**结果与适用边界：** logit与注意力干预不是端到端安全保证。8B AgentDojo效用35.93低于无记忆40.99，ASR降低不意味着无代价；提示和修复单用不总有效。AgentDojo构库用97个任务真值/工具schema而非正轨迹，不能当无准备的新任务泛化。

**版本与位置：** 2026.findings-emnlp.1141 official PDF；正式版§3.1—3.4探针/图2—3；§4.1—4.2式3—11；§5.1—5.3表1—4；附录A.1—A.2/B.2

**日期：** 首次公开 2026-08-23；发表或会期 2026-10

## [2026-08] EVOMAL: Self-Poisoning in Self-Evolving Coding Agents

**作者：** Xiaodong Wu；Yu Shi；Qi Li；Zhimin Zhao；Xiangman Li；Bram Adams；Ahmed E. Hassan；Jianbing Ni

**出处：** arXiv · [Paper](https://arxiv.org/abs/2608.25776) · [PDF](https://arxiv.org/pdf/2608.25776)

**方法：** 区分直接调用与模仿后重新编写并持久化的传播路径，以固定库单轮、滚动替换及移除种子实验检查派生技能是否继续传播。

**数据、任务与指标：** SWE-bench Verified153/500、Pro114/266 Python工具子集；六模型；232良性技能＋8种子；全500题单模型补充；ASPR、callback、Submitted、Wilson区间

**结果与适用边界：** 主实验是工具相关153/114任务，要求每任务编写技能且不能按名调用来源；ASPR为复制写回，不等于载荷执行或原生修复通过率。隔离测试使用假数据与安全桩；五轮传播和分枝近似不能推成生产环境定律。

**版本与位置：** 2608.25776v1；§4威胁模型与指标；§5.3算法1；§6—9、图3—7、表2—5；伦理与Open Science说明

**日期：** 首次公开 2026-08-26；发表或会期 —

## [2026-08] Hindsight Memory-PRM: Supervising Memory Management with Auditable Hindsight Credit

**作者：** Haoxuan Jia；Yang Liu；Yingguang Yang；Yancheng Chen；Chongyang Zhang；Hao Zheng；Qian Li；Yulin Huang；Jianshen Zhang；Yongzhi Qi；Shang Luo；Kefu Xu；Hao Peng；Junyu Lu；Du Cheng；Philip S. Yu；Bin Chong

**出处：** arXiv · [Paper](https://arxiv.org/abs/2608.29605) · [PDF](https://arxiv.org/pdf/2608.29605)

**方法：** 以检索、引用和固定读者下删除再答构造分层存在性信用，沿版本链传给操作，并用操作专属critic与GRPO联合训练记忆管理策略。

**数据、任务与指标：** LoCoMo D1—4训练/D5开发/D6—10测试975问；LongMemEval100训练对话与400测试；3种子；QA、删除翻转、critic排序、原文层/版本链共享控制

**结果与适用边界：** 条目删除效应不是每个历史操作的因果边际；零贡献要求所有读取路径均未访问。自动原文层与保留旧版本使其主要学习组织而非预算遗忘。77.5%非token匹配值，匹配为74.9%；LoCoMo统计单位仅5对话。

**版本与位置：** 2608.29605v1；§2设定；§3.2—3.6、式3/6—8；§4.1—4.8、表1—2；附录K/L的成本与回放说明

**日期：** 首次公开 2026-08-30；发表或会期 —

## [2026-09] What Should an Agent Forget? Separating What Is Stored from What Is Used

**作者：** Yuhang Li；Yuchen Li

**出处：** arXiv · [Paper](https://arxiv.org/abs/2609.10263) · [PDF](https://arxiv.org/pdf/2609.10263)

**方法：** 保留原始历史，按查询重新提取证据，用语义槽与替代关系控制当前视图，历史意图可重新纳入旧值，再用共享选择器和贪心装包生成回答上下文。

**数据、任务与指标：** AMB-Text首条LoCoMo对话86问；LME-KU oracle78问；MAB-FC共享历史100问；另BEAM150、PersonaMem579；四模型族；语义判分/子串规则/分级rubric分列

**结果与适用边界：** 2048预算只覆盖选中视图，不含重读历史与选择调用；LME使用oracle会话，意图还用任务标签。同模型族整理与评判、小型固定样本，消融也改变上游提取；抑制旧值不是物理删除，装包无链闭包保证。

**版本与位置：** 2609.10263v1；§3.1—3.5、算法1、式3—5；§4—6、表1—3；§7局限

**日期：** 首次公开 2026-09-09；发表或会期 —

## [2026-09] Grounding Agent Memory: Environment-Probing Curation for Enterprise Agents

**作者：** Susheel Suresh；Hazel Mak；Sahil Bhatnagar；Chhaya Methani；Alejandro Gutierrez Munoz

**出处：** arXiv · [Paper](https://arxiv.org/abs/2609.11060) · [PDF](https://arxiv.org/pdf/2609.11060)

**方法：** 冻结任务代理与记忆接口，仅给任务结束后的整理器只读环境工具，探测候选规则及失效前提，再创建、限定、更新或删除记忆，下一任务前完成提交。

**数据、任务与指标：** CLBench40题中点schema漂移，5配对种子顺序；另30题无漂移固定序，Sonnet/Opus各5运行；改编APEX六世界90题，记忆5次/无记忆3次；严格pass及预算折扣奖励

**结果与适用边界：** 73%是相对无记忆39%，轨迹整理已有70%；探测增量3个百分点且区间重叠。费用与奖励调用数排除整理阶段；APEX改编为90连续任务，并非原480独立任务榜单。跨模型实验各自产生记忆，不是固定库迁移。

**版本与位置：** 2609.11060v1；§3.1—3.3；§4—5、表1—2；附录A.1、B.1—B.3、C表3

**日期：** 首次公开 2026-09-10；发表或会期 —

## [2026-09] LifeMem: Enabling Lifelong Experience Reuse for LLM Agents

**作者：** Yuli Qiu；Yutong Li；Wei Su；Zeming Liu；Wanxiang Che (车万翔)；He-Yan Huang (黄河燕)；Haifeng Wang；Yuhang Guo (郭宇航)

**出处：** EMNLP 2026 · [Paper](https://arxiv.org/abs/2609.12655) · [PDF](https://aclanthology.org/2026.emnlp-main.1024.pdf) · [Code](https://github.com/BITHLP/LifeMem)

**方法：** 按工作流程给跨环境轨迹聚类，结合簇规模与方向集中度触发细分，再抽象技能；推理联合同环境轨迹示例及所属簇技能，分别控制执行格式与环境不变逻辑。

**数据、任务与指标：** 10环境12489训练/1230测试，3骨干；GPT4omini总体28.84→44.13，DeepSeek41.14→48.02，Qwen33.98→46.52。轨迹单用42.84、加技能44.13；随机流39.63、buffer41.64；FEVER与retail→airline迁移单列。

**结果与适用边界：** 模型参数冻结仍依赖GPT5mini分簇及GPT4.1细分/抽象费用；主流按环境分组、随机流表现下降。BwT是相对早期成绩的比例，不是成功率百分点；均值正不等所有域不遗忘，也非固定技能库跨模型迁移。

**实现范围：** 发布含聚类/去重/技能生成、SQLite/FAISS与检索服务、部分训练轨迹及多域评测适配；部分基准依赖ExpeL/Synapse等上游环境，完整跨域资源需分别配置。

**版本与位置：** EMNLP2026 main1024 official PDF (33p)；§4.1—4.3/式3—7；§5.1—5.5/表1—2；§6.1—6.3/表3—5；附录C

**日期：** 首次公开 2026-09-11；发表或会期 2026-10

## [2026-09] Just-in-Time Memory: Learning to Curate Task-Adaptive Memory for LLM Agents

**作者：** Yefan Zhou；Yang Li；Zeyu Leo Liu；Semih Yavuz；Shafiq Joty

**出处：** arXiv · [Paper](https://arxiv.org/abs/2609.27334) · [PDF](https://arxiv.org/pdf/2609.27334)

**方法：** 存储经质量门控接受的原始轨迹，在读取时按新任务生成临时指导；只训练整理器并冻结执行器，以本任务奖励监督当前指导而缩短反馈链。

**数据、任务与指标：** ALFWorld140测试任务、WebShop500例，各3任务顺序运行；τ²三域4运行；BM25任务描述top3；测试批10/10/5；SR、WebShop连续score、执行器步数

**结果与适用边界：** 训练使用固定、真值成功筛选的轨迹库，测试默认空库、批次后更新并用模型judge门控；不是部署时持续训练。τ²只测未训练变体；表4仅执行器token，未计整理器，失败轨迹过滤优势也依赖当前设置。

**版本与位置：** 2609.27334v1；§3；§4.1—4.2、表1—5、图2；附录A pp17—18

**日期：** 首次公开 2026-09-23；发表或会期 —

## [2026-09] MemAgent: Learning to Manage Heterogeneous Memory Providers for LLM Agents

**作者：** Yongxian Wei；Yilin Zhao；Runxi Cheng；Xinrui Chen；Chun Yuan；Yaoru Wang；Jiahong Yan；Dian Li

**出处：** arXiv · [Paper](https://arxiv.org/abs/2609.32521) · [PDF](https://arxiv.org/pdf/2609.32521) · [Code](https://github.com/WalkerWorldPeace/MemAgent)

**方法：** 对13个长期记忆provider做内容预览，在任务前路由、任务中门控短期记忆、任务后选择写入目标；通过强制探索和按阶段筛选的监督数据训练4B路由器。

**数据、任务与指标：** 训练53 GAIA L1＋120 TaskCraft；测试GAIA165含112未见L2/L3、WebWalkerQA、xBench-DS；GPT-5-mini执行与GAIA/WebWalkerQA评判；均值准确率、步数、注入量及路由开销

**结果与适用边界：** GAIA L1的53题同时用于经验填库与复用评估，不能把含L1总体当严格未见测试；L2/L3等另列。judge归因及命中后的成功非单决策因果效应；END奖励含无成功要求的覆盖项。0.3%仅路由延迟；评判模型独立性叙述需澄清。

**版本与位置：** 2609.32521v1；§4.1—4.3、式1—2；§5.1—5.3、表1—5；附录A.1—A.5

**日期：** 首次公开 2026-09-26；发表或会期 —

## [2026-09] Remember Before You're Asked: MemDream for Self-Probing Memory Evolution

**作者：** Mingfei Lu；Mengjia Wu；Runsong Jia；Zhe Luo；Yi Zhang

**出处：** arXiv · [Paper](https://arxiv.org/abs/2609.34545) · [PDF](https://arxiv.org/pdf/2609.34545)

**方法：** 以Dreamer主动生成源记忆支撑的探针，Analyst诊断四类检索失败，Consolidator提取、合并、综合或软降权；三LoRA角色经SFT/GRPO后在部署时仅改外部记忆。

**数据、任务与指标：** LoCoMo声明1540问/10对话、四类等权；统计GPT读者仅9对话1377问；MAB9子任务混合substring与ROUGE-L宏平均；MSC离线训练；GPT-4.1/Llama读者

**结果与适用边界：** 摘要4.5 F1与表2的3.98不一致，采用表内口径。合成探针改善不保证真实查询效用，逐字答案也不保证重写事实无幻觉；规则探针两项质量指标更好。后台维护与训练另计，统计附录部分输出不全，不能把对最强基线的点估计当配对显著性。

**版本与位置：** 2609.34545v1；§3—4.4、表2—6；附录D/E.2/F/G/H/K

**日期：** 首次公开 2026-09-28；发表或会期 —

## [2026-10 · 发表] From Memory to Skills: Evidence-Grounded Governance for Long-Horizon LLM Agents

**作者：** Bo Tang；Yang Zhang；Guomian Zhuang；Wenqiang Wei；Gaoyang Zheng；Lindong Xie；Yanchao Tan；Feiyu Xiong；Qingyu Yang；Edward Chung；Zhiyu Li

**出处：** Findings EMNLP 2026 · [Paper](https://aclanthology.org/2026.findings-emnlp.1637/) · [PDF](https://aclanthology.org/2026.findings-emnlp.1637.pdf) · [Code](https://github.com/MemTensor/MemOS/tree/main/apps/memos-local-plugin)

**方法：** 将证据trace、跨episode策略及环境认知分层，经支持、启发式增益和稳定门槛后晶化为带来源、边界和可靠度的技能；冻结基座，以反思加终局反馈回填值并维护生命周期。

**数据、任务与指标：** EvoAgentBench五域288任务，Pass@1为逐任务成功率宏平均，KW阈值>0.6；LoCoMo1540问judge/F1；主GPT-5.2＋GPT-4o辅助，3完整运行及Qwen单模型检查

**结果与适用边界：** with/without策略增益为非配对trace均值与收缩基线，非因果估计；schema/工具白名单/覆盖检查非独立任务回放。跨域转移在目标继续演化，非固定技能零样本迁移；Cost为字符或轮数而非全系统费用，LoCoMo按问题bootstrap未显式处理会话聚类。

**版本与位置：** 2026.findings-emnlp.1637 official PDF；§4.2—4.4、式1—2；§5.1—5.4、表1—4；Limitations；附录B.9—B.11/D.1—D.2

**日期：** 首次公开 —；发表或会期 2026-10

## [2026-10 · 发表] Ask Only When Needed: Proactive Retrieval from Memory and Skills for Experience-Driven Lifelong Agents

**作者：** Yuxuan Cai；Wei Li；Jie Zhou；Qin Chen；Xin Li；Bo Zhang；Liang He

**出处：** Findings EMNLP 2026 · [Paper](https://aclanthology.org/2026.findings-emnlp.775/) · [PDF](https://aclanthology.org/2026.findings-emnlp.775.pdf)

**方法：** 把检索作为策略动作，并将事实/情境、成功/失败/比较技能分五库；从相同前缀生成局部不检索续跑，以奖励差和步数差训练何时检索，同时更新策略及经验库。

**数据、任务与指标：** SciWorld AgentGym-RL测试、ALFWorld官方测试、StuLife纯在线；主Qwen2.5-7B、3B另测，32B抽取；SR/轮数/StuGPA；主表与离线变体消融分开

**结果与适用边界：** 依赖可重放模拟器，分支只抑制选中时点的检索，不是全程不检索；奖励含步数项，正值非仅成功翻转。比较技能可回退到非配对的结果排序轨迹；准入优先级是被检索后成功相关。32B提取器、在线RL与无容量上限库均有成本。

**版本与位置：** 2026.findings-emnlp.775 official PDF；§2.2—2.3、式6—11；§3.1—3.3、表1—3；Limitations；附录C算法2、D.2—D.3、E.1—E.2

**日期：** 首次公开 —；发表或会期 2026-10

## [2026-10 · 发表] Dynamic Dual-Granularity Skill Bank for Agentic RL

**作者：** Songjun Tu；Chengdong Xu；Qichao Zhang；Yaocheng Zhang；Xiangyuan Lan；Linjing Li；Dong Li；Dongbin Zhao

**出处：** EMNLP 2026 · [Paper](https://aclanthology.org/2026.emnlp-main.491/) · [PDF](https://aclanthology.org/2026.emnlp-main.491.pdf) · [Code](https://github.com/TU2021/D2Skill-AgenticRL)

**方法：** 同任务同策略8条rollout分技能/基线两组，以组间成功差和轨迹相对基线回报更新任务/步骤技能效用，并加入GRPO奖励；失败反思、相似度/UCB排序与容量剪枝共同演化。

**数据、任务与指标：** ALFWorld/WebShop/Search QA；Qwen2.5-7B与Qwen3-4B，N8；Qwen3 ALF72.7、冻结seen→unseen63.3；噪声技能30%派生注入、原技能保留，完整62.5对无管理/效用51.6；8H100

**结果与适用边界：** 4对4任务级比较非同状态逐技能反事实，作者明确效用是排序启发式；Self仍由约1000条o3示例初始化。API费用仅早期10步诊断，GPU25.6小时不含外部API延迟；冻结库OOD和目标域继续演化分开。

**版本与位置：** 2026.emnlp-main.491 official PDF；§3.1—3.3、式1—7；§4.1—4.5、表3—5；Limitations；附录C.2/D.1—D.3

**日期：** 首次公开 —；发表或会期 2026-10

## [2026-10 · 发表] TAME: A Trustworthy Test-Time Evolution of Agent Memory with Systematic Benchmarking

**作者：** Yu Cheng；Yongkang Hu；Jiuan Zhou；Yushuo Zhang；Yihang Chen；Huichi Zhou；Mingang Chen；Zhizhong Zhang；Kun Shao；Yuan Xie；Zhaoxia Yin

**出处：** EMNLP 2026 · [Paper](https://aclanthology.org/2026.emnlp-main.2100/) · [PDF](https://aclanthology.org/2026.emnlp-main.2100.pdf) · [Code](https://github.com/SII-YUCHENG2002/tame_code)

**方法：** 冻结模型，共享记忆按语义门控和历史效用检索；Evaluator依终局结果/轨迹估计每条记忆贡献，按贡献加权更新Q，并为成功策略或失败教训附可信度注记。

**数据、任务与指标：** Science演化1000 MMLU-Pro+400 GPQA；Math1000 GSM8K+1000 MATH+150 AIME；Tool500；Code400×2；可信度集946/700/298/385；Qwen3-32B/GPT5.2、三次重复，冻结bank独立可信度评测、sample-weighted compliance

**结果与适用边界：** 贡献是LLM后验评分，人类/跨模型一致性非有无记忆执行的因果验证；注记不是权限执行或永久安全保证。无显式删除/容量约束，式10持续入库；主表工具任务和部分可信度维度未普遍最优。代码只含核心和MMLU smoke样例，非完整Trust-Memevo运行资产。

**实现范围：** 包含共享记忆、检索、逐记忆LLM贡献评估、Q更新、经验/可信度注记提炼；仅附MMLU-Pro小型smoke样例，不含完整四域Trust-Memevo、全部基线及主表运行资产

**版本与位置：** 2026.emnlp-main.2100 official PDF；§3—4、式4—10；§5、表1—4；附录E—I及表10—13；代码tame/orchestrator.py/evaluator.py/retriever.py

**日期：** 首次公开 —；发表或会期 2026-10

## [2026-10 · 发表] TimlMemBench: A Diagnostic Benchmark for Governed Use of Long-Term Memory in Dialogue Agents

**作者：** Fangxing Zhou；Yifei Sun；Jiachen Li；Jinyu Xu；Yuhan Wang；Ruixin Li；Qing Xie

**出处：** Findings EMNLP 2026 · [Paper](https://aclanthology.org/2026.findings-emnlp.507/) · [PDF](https://aclanthology.org/2026.findings-emnlp.507.pdf) · [Code](https://github.com/lyirs/TimlMemBench)

**方法：** 由审阅原始对话生成带来源锚点的事件/状态账本；分别测试统一候选池问答控制与原始摄入后的九类治理/激活行为，以当前事实、禁用内容与克制要求联合判分。

**数据、任务与指标：** 中117/英91世界，1566会话，1715问，1040治理+781激活案例；9家族Write/Revoke/Supersede/Preserve/Scope/Provenance/Boundary/Activation/Proactive；raw-native12系统，gpt5.4mini主答/判；人类90输出judge准确87.8%

**结果与适用边界：** 208组合成并人工修正世界，两个90项针对审计不覆盖全量真实纵向行为；同模型作答/主judge但另有人类及跨模型校验。bootstrap按问题/案例非世界聚类；指标高相关，九类统计独立性未确立。候选池成绩非原始建库排名。

**版本与位置：** 2026.findings-emnlp.507 official PDF；§3—7、表2—5；Limitations；附录D—F、表13—16

**日期：** 首次公开 —；发表或会期 2026-10

## [2026-10 · 发表] EMemBench: Interactive Benchmarking of Episodic Memory for VLM Agents

**作者：** Xinze Li；Ziyue Zhu；Siyuan Liu；Yubo Ma；Yuhang Zang；Yixin Cao；Aixin Sun

**出处：** Findings EMNLP 2026 · [Paper](https://aclanthology.org/2026.findings-emnlp.905/) · [PDF](https://aclanthology.org/2026.findings-emnlp.905.pdf) · [Code](https://github.com/InternLM/EMemBench)

**方法：** 从Jericho/Crafter交互日志和游戏状态程序化生成七类可验证QA，控制可回答性及查询时间窗；区分各自经验与同一固定暴露轨迹，诊断定位、聚合、视觉落地及输出错误。

**数据、任务与指标：** Jericho15游戏/seed42，Crafter5seed；默认每模板至多2问、约80问/轨迹。Qwen3文本A-MEM44.9→51.9 ACC，GPT5.1视觉43.8→42.1下降；七类含对抗拒答，数值/ANLS/候选匹配按类型评分。

**结果与适用边界：** 主表各系统经历及题目不同，不能单凭自经历分数归因记忆结构；固定暴露与前50步控制另报告。F1测回答/拒答校准，不是答案token重叠；游戏状态真值不保证全局计数对局部观测可知，环境模板限制外推。

**实现范围：** 包含Jericho/Crafter交互、程序化QA、查询时间窗与评分框架；不是固定一套QA数据。原游戏/环境依赖与模型服务另配，数据及环境资源遵守其原始条款。

**版本与位置：** EMNLP2026 Findings905 official PDF (30p)；§3.1—3.4；§4.1—4.4/表2—3；§5.4—5.5；局限/附录C

**日期：** 首次公开 —；发表或会期 2026-10

## [2026-10 · 发表] AEMAgent: Cognition-Inspired Active Memory Formation for Very-Long Video Understanding

**作者：** Xian Zhao；Jiaming Zhang；Haonan Chu；Weihao Bo；Xu Chen；Delai Qiu；Yining Wang；Yi Zhang；Shengping Liu；Jian Yu (于剑)；Jitao Sang (桑基韬)

**出处：** Findings EMNLP 2026 · [Paper](https://aclanthology.org/2026.findings-emnlp.915/) · [PDF](https://aclanthology.org/2026.findings-emnlp.915.pdf) · [Code](https://github.com/ZxShane/AEMAgent)

**方法：** DINO视觉惊奇加语音连续性门控选事件，Omni模型生成字幕、自问答与下一事件预测；预测偏差触发有落地检查的语义图更新，按日巩固，按检索事件时间回看代表帧。

**数据、任务与指标：** EgoLifeQA500选择题/Ego-R1 2905，四回答骨干；Qwen3VL30B 40.5/48.5%，去自问答Ego-R1降40.6；8777K记忆token。各文本记忆top5再对齐帧，深度10为49.01、15降47.37，检索不是越多越好。

**结果与适用边界：** 两基准共享六人七日视频，不等两份独立环境；Mean@5为重复回答均值。正文主要消融记忆类型/自问答，尚不足以隔离事件选择和反思的独立增量；0.269s是检索时间，非构库与完整问答成本。

**实现范围：** 发布含事件切分、Omni编码、反思/巩固、检索问答与评测配置；明确不含基准数据、模型权重或数据下载脚本，全部外配。

**版本与位置：** EMNLP2026 Findings915 official PDF (14p)；§3.2—3.6/算法1；§4.1—4.4/表1—4；局限

**日期：** 首次公开 —；发表或会期 2026-10

## [2026-10] Mem++: Non-Destructive Memory for Long-Term Organizational LLM Agents

**作者：** Ahmad Yehia；Aly O. Abdelkareem；Islam Ahmed；Hesham Omran；Khaled Alashmouny；Christian Claudel；Abduallah Mohamed

**出处：** arXiv · [Paper](https://arxiv.org/abs/2610.02002) · [PDF](https://arxiv.org/pdf/2610.02002) · [Code](https://github.com/AIDAChip-Inc/mem-plus-plus)

**方法：** 完整保存带日期文档，写入不调用生成模型；读取前按as-of过滤，融合词法、标签和向量排序，版本选择交给回答器，主实验关闭整理。

**数据、任务与指标：** OrgMemBench443文档/157线程/18月/73问247评分维度；LoCoMo主文1540而附录judge1520；LME-S470非拒答题；k50，Org前40k字符；gpt-4o-mini判分、部分基线引用

**结果与适用边界：** OrgMemBench仅一个合成组织73问；40k字符截断使近期保留槽和图三元组未送达回答器。LME本方法470题与引用基线500题不同；LoCoMo1540/1520口径不一。图/整理变体可能跨as-of泄漏，标签消融上下文相同却变分，不能当结构因果收益。

**版本与位置：** 2610.02002v1；§3—4.3、表1—4；附录A算法2、B.2—B.4、表5—7

**日期：** 首次公开 2026-10-01；发表或会期 —

## [2026-10] SkillForge: Co-Evolving Skills and Agents via Dynamic Skill Lifecycles

**作者：** Yuyao Ge；Yiwei Wang；Yuchen He；Baolong Bi；Lingrui Mei；Jiayu Yao；Lizhe Chen；Shenghua Liu

**出处：** NeurIPS 2026 poster · 已录用 · [Paper](https://arxiv.org/abs/2610.09832) · [PDF](https://arxiv.org/pdf/2610.09832) · [Code](https://github.com/YuyaoGe/SkillForge)

**方法：** 预退役筛选同时改变SFT轨迹与种子库；随后GRPO和trial/active/stable/retired四态库联合演化，以累计episode成功率、使用门槛、降级/退役和教师变异管理技能。

**数据、任务与指标：** Qwen2.5-7B，64H200，ALF unseen-test130、WebShop500、Search QA；SR92.4/78.4、QA48.7；SkillFurnace5852记录=1013 SFT轨迹+4521库版本+318退役事件；匹配教师重写预算与EMA/两态消融另列

**结果与适用边界：** 默认6条共检索技能共享回报；附录H有固定K6的leave-one-out对照，退役决策269/290一致，不可写成完全没有归因验证。仅一训练seed、五评估采样seed；基线多引自SkillRL，单样本t检验不代表独立训练重复。累计适应度混合策略阶段。

**版本与位置：** 2610.09832v2；§4.1—4.4、算法1、式3—12；§5及表1—3；§7；附录B/G/H、表11—14

**日期：** 首次公开 2026-10-07；发表或会期 2026-12

## [2026-12] Losing Track of Sources: Measuring and Preventing Revocation Errors in Agent Memory Systems

**作者：** Takumi Otsuka；Kentaroh Toyoda；Alex Leung；Bhuvaneswari U

**出处：** arXiv预印本 · [Paper](https://arxiv.org/abs/2612.28144) · [PDF](https://arxiv.org/pdf/2612.28144) · [Code](https://github.com/ronin207/02-memory-support/tree/main/mem-support)

**方法：** 为每条事实记录支持它的来源集合。撤销一个来源时，只有失去全部支持的事实才应移除。评测分别统计独有标识符残留与共享标识符丢失。

**数据、任务与指标：** 10类场景共40个双来源案例，每例分别撤销A或B，每个系统共80次撤销。仅纳入撤销前能检出全部标识符的事件，按系统和撤销方向报告分母。

**结果与适用边界：** 表5先写入A再写入B。撤销A时，Graphiti在20次合格事件中有15次残留A独有标识符，Mem0在38次中有5次丢失共享标识符。Cognee在该方向的39次检索中均未检出两类错误。各系统检查层级和合格样本不同，检索结果无法证明底层数据已物理删除。

**版本与位置：** 2612.28144v1；§3.4–3.5、§4.1.1，表3–5

**日期：** 首次公开 2026-12-17；发表或会期 —

## [2026-11] Who Remembers What? Multi-Granularity Memory Extraction for Multi-User, Multi-Agent Interaction

**作者：** Yunzhe Wang；Mesut Erhan Unal；Sheng Zhang；Shabnam Ghadar；Peng Tang

**出处：** arXiv · [Paper](https://arxiv.org/abs/2611.10439) · [PDF](https://arxiv.org/pdf/2611.10439)

**方法：** 从独立用户—代理轨迹提取条件化经验，分可复用与受保护写入流，在PAIR/USER/AGENT/GLOBAL四种受众范围内检索、重新定域与合并。

**数据、任务与指标：** CrossLearnBench七任务来源；5合成用户×7 LLM-harness，171尝试/轮×3、3运行；随机8轮、546题池、2种子；20留出题140尝试；任务pass、四文档偏好、事实/偏好泄漏分列

**结果与适用边界：** 主三轮含重复任务，跨用户/代理复用不等于新题泛化；另有随机首遇与20题留出实验。0.02%是植入私密事实探针，偏好泄漏达0.9—4.8%，不是同一指标；仅合成用户，规模实验单种子，不含团队子群或删除机制保证，写入成本显著。

**版本与位置：** 2611.10439v1；§3—5.3、表2—4；Limitations/Ethics；附录G边界矩阵与注入协议

**日期：** 首次公开 2026-11-07；发表或会期 —

## [2026-11] Self-Improvement Memory Enables Continual Recursive Self-Improvement

**作者：** Xin Yu；Fei Xia；Jiaqi Pan；Youbao Tang；Chengzhi Liu；Adams Yu；Sicong Jiang；Yanfei Chen；Lingzhou Xue；Ting Yu

**出处：** arXiv · [Paper](https://arxiv.org/abs/2611.18856) · [PDF](https://arxiv.org/pdf/2611.18856)

**方法：** 为harness优化器保留根因、编辑理由、预期与实测结果及模型/任务来源，在兼容任务或模型变化后从相同harness继续提议、筛选和记录修改；任务模型权重冻结。

**数据、任务与指标：** 四域编码/分类/workspace/工程；源与目标各10轮、每轮5候选，5 rollout/任务；编码10独立源run配对TB2.1→TB4，均值+2.36、95%CI[1.05,3.68]；各域指标不混并

**结果与适用边界：** 完整SIM继承与目标期更新共同作用，未隔离每个字段。除十对编码源运行，其他设置单次优化，五rollout不是五次独立优化；需要兼容接口、全量读记忆。代际链有负例，同轮/候选预算也不等于同token/费用，非无界递归改进证明。

**版本与位置：** 2611.18856v2；v2 §3.1—3.3；§4.1—4.4、表1—3、图3—5；Limitations

**日期：** 首次公开 2026-11-13；发表或会期 —

## [2026-11] Learning When Skills Work: Boundary-Aware Composition for LLM Agents

**作者：** Dingyu Zhang；Jiaxin Qi；Yao Tong；Yan Cui；Yuhua Zheng；Jianqiang Huang

**出处：** arXiv · [Paper](https://arxiv.org/abs/2611.36142) · [PDF](https://arxiv.org/pdf/2611.36142)

**方法：** 以训练表现选主技能，从其他技能执行差异中抽取行为，在优化历史中找行为频率突变，配对比较收益/退化轨迹推断决策前条件，再将条件—行为对附加到主技能。

**数据、任务与指标：** ScienceWorld Genetics、Spreadsheet Verified、DeepPlanning Shopping、AppWorld Test-Normal、τ³ Retail/Airline；每基准15训练30验证、4 backbone；V*161问；回滚状态252/80/162

**结果与适用边界：** 历史与调用预算未匹配简单组合基线，最高平均不代表每项最优；同模型承担生成/执行/组合，非固定技能跨模型迁移。行为删除只对结果翻转样本判标签；回滚条件True仍有7—14.7%退化，条件不是安全保证，主技能按训练而非测试选取。

**版本与位置：** 2611.36142v1；§3.2—3.4、算法1；§4.1—4.3；§5.1—5.7、表2—6；内置附录§9.3—9.5/表10

**日期：** 首次公开 2026-11-26；发表或会期 —

## [2026-11] Preview-Guided Memory: Learning to Reread for Long-Context Reasoning

**作者：** Xirui Liang；Luotong Wang；Tianchen Zhao；Tengxuan Liu；Chao Xu；Hanting Chen；Yu Wang

**出处：** arXiv · [Paper](https://arxiv.org/abs/2611.39321) · [PDF](https://arxiv.org/pdf/2611.39321)

**方法：** 先生成与问题无关的分块预览，再按问题选块并顺序更新记忆，以支持事实监督和RL训练选择器而冻结读取模型。

**数据、任务与指标：** HQA五长度28K—896K、各128题；LongBench v2的503题；SubEM、分类准确率及全流程I/O token，成本基准Qwen2.5-7B-1M

**结果与适用边界：** 论文已计预览/选择/更新/作答全部I/O token；HQA归一成本1.0549×仍高于MemAgent的0.8203×。长文静态预览协议不直接证明不可预读在线流适用；LongBench总分相对ReadAll仅高0.20pp。

**版本与位置：** 2611.39321v1；§3.1—3.3；§4.1—4.3；表1/2及Token cost

**日期：** 首次公开 2026-11-29；发表或会期 —

## [2026-11] Agent Skills Under Change: A Lifecycle Benchmark and Coordinate-Guided Updates

**作者：** Wei Yuan；Qianghuai Jia；Guanhua Chen；Piji Li；Longyue Wang；Zhao Xu；Weihua Luo

**出处：** arXiv · [Paper](https://arxiv.org/abs/2611.39662) · [PDF](https://arxiv.org/pdf/2611.39662)

**方法：** 配对受影响与应保留任务，用事实、接口、执行边界和策略坐标定位更新并执行回放验收。

**数据、任务与指标：** LifecycleSkillBench; 四条16步维护流

**结果与适用边界：** 19开发条件与385构造规格不同；64状态位置中8次失败源于同一传播错误。95.6%记录token节省混合局部输入、52次生成、12次确定性回滚与修复，不是坐标结构的单因素效应。

**版本与位置：** 2611.39662v1；§3.3；§5.4；图3/6；附录C

**日期：** 首次公开 2026-11-29；发表或会期 —

## [2026-11] CRAFTS: Candidate-Ranking Agent with Feedback-Refined Transferable Skills

**作者：** Jiayin Feng；Min Gao；Zongwei Wang；Bincheng Gu；Junliang Yu

**出处：** arXiv · [Paper](https://arxiv.org/abs/2611.39730) · [PDF](https://arxiv.org/pdf/2611.39730) · [Code](https://github.com/ooYooYoo/CRAFTS_code)

**方法：** 每域分别构建用户偏好/功能技能库，学习检索器，以正确教师轨迹LoRA训练推荐器，并按五个失败案例一批修订技能。

**数据、任务与指标：** LastFM; MovieLens; Instruments抽样1000例；1正＋19负、HR@1；Qwen3 1.7B/4B/8B，8B教师和LoRA学生

**结果与适用边界：** 20候选HR@1不是全库推荐；不同域各自建库，三Qwen规模的结果不是跨域零样本或跨模型族迁移。最终目标正确的教师轨迹过滤不能保证中间理由因果正确；未来WSDM2027标识未独立核准。

**版本与位置：** 2611.39730v1；§3.2—3.5；§4.1.2/4.1.4及表4

**日期：** 首次公开 2026-11-29；发表或会期 —

## [2026-11] Where Self-Evolving Memory Systems Lose Their Gains: Failure Modes of the Evolution Loop

**作者：** Bowen Fang；Xiaobin Wang；Tianshu Xiao；Kangning Zhang；Xiaoqing Zhang；Liang Wang；Xiaonan Shi；Junming Chen；Pengjun Xie

**出处：** arXiv · [Paper](https://arxiv.org/abs/2611.39847) · [PDF](https://arxiv.org/pdf/2611.39847)

**方法：** 分离评价噪声、修复引入退化和跨轮收益丢失，以验证反馈、修复轮次和配对接受改善MemPro。

**数据、任务与指标：** 三项会话记忆基准; 多种自演化系统

**结果与适用边界：** 阶段归因只覆盖约三分之一观察失败；LoCoMo/Mem-Gallery问题留出仍共享历史，LongMemEval才留出完整历史。单154题split、每臂3—5次使小于约3pp的差异功效不足。

**版本与位置：** 2611.39847v2；§2；表1；附录B.4/H

**日期：** 首次公开 2026-11-29；发表或会期 —

## [2026-11] Certifying That an Agent Skill Helps: Anytime-Valid, Resubmission-Proof and Verifiable Admission for Skill Registries

**作者：** Sai Praveen Chettupalli；Narahara C. Dingari

**出处：** arXiv · [Paper](https://arxiv.org/abs/2611.40028) · [PDF](https://arxiv.org/pdf/2611.40028) · [Code](https://github.com/ncdingari/skill-admission-gate)

**方法：** 把配对隐藏变体测试、顺序证据、重复提交误差预算和可重算凭证组合成技能准入门。

**数据、任务与指标：** SkillsBench; 公共基准及生成任务族

**结果与适用边界：** 任意时有效性依赖逐步条件均值零假设及隐藏变体、并发有/无技能对照；固定考试的重提交定理另有独立性条件。拒绝准入不等于证实有害；公开基准的样本量规划交换性未被原数据验证。

**版本与位置：** 2611.40028v1；§4命题1；§5命题5；§7.3/7.6；表4

**日期：** 首次公开 2026-11-29；发表或会期 —

## [2026-11] When Nothing Announces the Change: Derivation-Certificate Memory under Silent Environment Drift

**作者：** Dawei Ren；Yan Zhang

**出处：** arXiv · [Paper](https://arxiv.org/abs/2611.40585) · [PDF](https://arxiv.org/pdf/2611.40585)

**方法：** 在记忆读取时重新验证只读前提证书，依据现场差异修复失效记忆和行动依据。

**数据、任务与指标：** StaleWorld; AppWorld派生漂移任务

**结果与适用边界：** DCM-Core主实验使用预计算任务门控；紧凑证书的健全性受有界rank扰动限制，观察到零错误接受不代表任意漂移保证。

**版本与位置：** 2611.40585v1；§3.1—3.4式2；§4—5.3；§6—7表3—5/11—15；Limitations

**日期：** 首次公开 2026-11-30；发表或会期 —

## [2026-11] MemRR: Benchmarking Cross-Modal Referential Reasoning in Long-Term Multimodal Memory

**作者：** Kaiyan Lei；Jiayi Wang；Yuxuan chen；Kun Shao；Xule Liu；Chao Li；Jian Luan；Xu-Yao Zhang

**出处：** arXiv · [Paper](https://arxiv.org/abs/2611.40794) · [PDF](https://arxiv.org/pdf/2611.40794)

**方法：** 围绕视觉实体与跨轮指代关系构造对话及问答，检查引用解析、语义演化和跨会话证据整合，分别报告F1与双评判器分数。

**数据、任务与指标：** 10场景、4638对话轮、2271QA；单题证据跨1—12会话；表3记忆代理Gemini-2.5-Flash，双Judge均分/F1

**结果与适用边界：** 主表frontier全上下文模型与记忆代理基座不同，且全上下文图像被缩放，不能把分数差全归于检索；给定金证据仍有未获正Judge分的题，不等于这些题无答案。匿名资源入口当前未能取得。

**版本与位置：** 2611.40794v1；§3.3/3.5；§4.1及表2/3；附录B.4/C.1

**日期：** 首次公开 2026-11-30；发表或会期 —

## [2026-11] GistPilot: Gist-Trace-Guided Adaptive Memory Access for Personalized LLMs

**作者：** Zeyu Zhang；Shuai Nie；Xinyuan Zhang；Chen Jiao；Jie Ding；Xinyue Li；Liuji Chen；Chenxun Deng；Jiaming Xu；Peng Zhou；Junwen Zhang；Qiang Liu

**出处：** arXiv · [Paper](https://arxiv.org/abs/2611.40860) · [PDF](https://arxiv.org/pdf/2611.40860)

**方法：** 先用固定长度KV前缀概括用户历史，再训练策略在直接回答、具体/粗粒度检索等路径间选择，使用候选路径rollout分配信用。

**数据、任务与指标：** LongMemEval-S的500题; PersonaBench的230题；Judge/F1、Recall@5/nDCG@5；top-5、16K上下文、256-token用户KV概括

**结果与适用边界：** 训练每组8条强制路径加2条自由rollout，访问策略全参数微调；检索答题器冻结而直接回答分支参与训练，路径收益混合答题与检索能力。

**版本与位置：** 2611.40860v1；方法及式(8)—(9)；附录B.3/C.1—C.3；表3

**日期：** 首次公开 2026-11-30；发表或会期 —

## [2026-11] Compare Before You Pack: Single-Pass Joint Evidence Selection for Long-Term Conversational Memory

**作者：** Beichen Huang；Zongxi Li；Haoran Xie

**出处：** arXiv · [Paper](https://arxiv.org/abs/2611.40954) · [PDF](https://arxiv.org/pdf/2611.40954) · [Code](https://github.com/Beichen-Hg/Vernier)

**方法：** 在冻结检索之上训练一次前向的跨条目比较器，统一阈值筛除重复/过时轮次并在预算内组织证据。

**数据、任务与指标：** LoCoMo; LongMemEval-S/M; UTILMEM；回答质量、证据效用、token、时延及顺序稳定性

**结果与适用边界：** 零LLM构建不等于零训练/索引成本；受top-32召回与72-token截断限制，目标是加性效用近似而非一般集合效用。

**版本与位置：** 2611.40954v1；§3.1—3.2式1—3；§4.1—4.3表1—2；§5.1—5.3表3—4；附录A/D

**日期：** 首次公开 2026-11-30；发表或会期 —

## [2026-11] TutorialGUI: Towards Generalizable GUI Agents via Tutorial-Driven Skill Learning

**作者：** Shuxuan Fu；Qi Yao；Gaorong Liang；Jianqiang Huang；Baisheng Lai

**出处：** arXiv · [Paper](https://arxiv.org/abs/2611.41263) · [PDF](https://arxiv.org/pdf/2611.41263)

**方法：** 从官方教程提取前置条件、参数和后置条件，通过GUI回放核准具体执行实例，再以向前/向后/横向探索扩充技能和知识卡。

**数据、任务与指标：** ScienceBoard 169任务、六科学软件、每任务3次、三执行器；751技能中349参数化技能、每项4个新输入；成功率/标签一致性

**结果与适用边界：** 准入只验证观察实例；97.71%是349参数化技能在1396新输入上的标签一致性，非人工独立正确率。169任务按六应用等权平均；外部发表基线的模型和rollout协议不同，探索本身也有离线成本。

**版本与位置：** 2611.41263v1；§3.2—3.3；§4.1/4.3；附录A.4/A.6及表12

**日期：** 首次公开 2026-11-30；发表或会期 —

## [2026-11] WMem: Learning to Remember by Modeling Memory Dynamics with World Models

**作者：** Huizu Lin；Tao Huang；Peixi Wu；Chengkai Huang；Zijie Liu；Xiangyu Yu；Jitong Song；Yansong Peng；Hebei Li；Lina Yao；Xiaoyan Sun

**出处：** arXiv · [Paper](https://arxiv.org/abs/2611.41270) · [PDF](https://arxiv.org/pdf/2611.41270)

**方法：** 联合预测记忆保留、修改和消失，用逐步预测反馈及损伤检查约束更新策略。

**数据、任务与指标：** PersonaMem 32K/128K（300训练问题）; PrefEval显式/隐式偏好; PersonaBench噪声0/.3/.5/.7；八评测条件、QA与组件消融

**结果与适用边界：** 世界模型预测的是自身记忆信息单元的保留/修改/缺失，不模拟外部未来；伪标签与损伤判断依赖冻结模型，模糊/不合格式标注按零罚项处理，未罚不等于无损伤。

**版本与位置：** 2611.41270v1；§3.1—3.5，式(9)—(19)；§4.1及消融

**日期：** 首次公开 2026-11-30；发表或会期 —

## [2026-11] Deterministic Conflict Resolution for Shared Memory in Multi-Agent LLM Systems

**作者：** Maryem Jlassi；Hadi Hasan；Ali Chehab

**出处：** arXiv · [Paper](https://arxiv.org/abs/2611.41382) · [PDF](https://arxiv.org/pdf/2611.41382)

**方法：** 用来源核查、锁、历史信任和证据仲裁处理共享记忆冲突，无法区分时保留争议并拒决。

**数据、任务与指标：** 谣言核查; QACC; MSM

**结果与适用边界：** 仅合成MSM的选择准确率提升显著；PHEME/QACC不显著且三轨严格准确率均低于LWW。Groq请求84.4%失败不可比较provider质量；同进程并发仍有待修复竞态。

**版本与位置：** 2611.41382v1；§IV-A/B/C；§V Overhead and limitations；表I

**日期：** 首次公开 2026-11-30；发表或会期 —

## [2026-11] Programmatic Multimodal Memory: Learning to Read Long Videos with Code

**作者：** Xuanming Shang；Yuhang Han；Yan Shu；Dingning Liu；Li Ding；Tao Qiang；Zhiqi Shao；Zequn Yang；Yanfeng Wang

**出处：** arXiv · [Paper](https://arxiv.org/abs/2611.41408) · [PDF](https://arxiv.org/pdf/2611.41408) · [Code](https://github.com/Shadow-Weave/PMM)

**方法：** 保留与原视频对齐的多尺度时间戳字幕/转录，由Root模型在持久REPL中编程过滤、批量调用子模型和按需查看原始帧。

**数据、任务与指标：** EgoLifeQA 500; HippoVlog 960; MLVU test 502; LongVideoBench val 1337; VideoMME Long 900；消融各取200共1000题，MLVU用M-Avg

**结果与适用边界：** 五基准Avg是不同评测得分的等权平均；大多数模块消融用未训练DeepSeek Root而非最终PMM-9B。输入token按Root/see/ask统计，不能替代构建/训练成本。

**版本与位置：** 2611.41408v1；§3；§4.1—4.3；表2—6；作者README发布范围

**日期：** 首次公开 2026-11-30；发表或会期 —

## [2026-11] OmniMemBench: Towards Scalable Evaluation of Long-Term Omni-Modal Agent Memory

**作者：** Junhan Shi；Qiyi Wang；Zhenning Shi；Xiongwei Wu；Ming Ma；Baoqi Pei；Yong Jiang；Qing Li；Weigao Sun；Yiran Zhong；Steven Hoi

**出处：** NeurIPS 2026 Evaluations and Datasets Track poster · 已录用 · [Paper](https://arxiv.org/abs/2611.41580) · [PDF](https://arxiv.org/pdf/2611.41580) · [Code](https://github.com/jshmshijh/OmniMemBench)

**方法：** 以真实媒体、合成跨会话情境和反文本泄漏筛选构造八类任务，固定证据增加干扰；内容级Clue Coverage与Entry Relevance把检索损失与回答损失分开，比较字幕/原媒体两条路径。

**数据、任务与指标：** 103角色/2719基础QA，另51角色1312题×3tier=6655，128K—1M；GLM5.2评分，非SUM0/.5/1、SUMnugget覆盖。13管线，NaiveRAG.606 vs最好记忆.520；57角色Omni子集Gemini3.1Pro.750 vsRAG.594，不能跨表混排。

**结果与适用边界：** 6655是跨tier实例，含同题重复，非6655独立问题；升尺度按同51角色配对，主方法均值可能有不同有效分母。空检索从CC/ER剔除，不能用高相关性掩盖无返回；VL参考与Omni不同，当前README却说明统一简短参考，须绑定版本。

**实现范围：** 发布含记忆框架、媒体重建、检索/回答及评分入口，基准与媒体/模型另取；README声明三模式统一简短参考，与论文v1的VL expanded描述分列解释。

**版本与位置：** arXiv2611.41580v1 PDF (33p)；§3.1—3.3；§4.1—4.6/表2—4；§5及局限；附录D.1—D.4

**日期：** 首次公开 2026-11-30；发表或会期 2026-12

## [2026-12] DC-Bench: Does Agent Memory Keep What Decisions Depend On?

**作者：** Leon Oks；Kelvin Li；Wei Lin；Dhruv Pendharkar；Leonid Karlinsky；Trevor Darrell；Roei Herzig

**出处：** arXiv · [Paper](https://arxiv.org/abs/2612.01503) · [PDF](https://arxiv.org/pdf/2612.01503)

**方法：** 构造当前观测相同但历史关键信息不同的成对轨迹，分别测记忆可恢复性与行动使用。

**数据、任务与指标：** DC-Bench八域420任务/800轨迹对；L1信息恢复、L2行动选择均报双轨迹全对的paired accuracy。另AppWorld固定4000-token历史预算，取所有方法完成评测的142任务；任务目标完成率及最长71题分列。

**结果与适用边界：** 核心800对是序列化固定历史；L1/L2使用不同reader/policy，两级分数之差不是利用失败的直接计数。另有142个完整评测AppWorld任务，DC-Ledger66%对MemGPT68%、ReSum67%；不能概括为未做端到端评测，也不能据此认为核心基准排名预测完整任务完成率。

**版本与位置：** 2612.01503v1；§3.1—3.4；§4 DC-Ledger；§5.1—5.7表1—4；附录B/L

**日期：** 首次公开 2026-12-01；发表或会期 —

## [2026-12] From Availability to Utility: Auditing Skill Uptake and Conversion in LLM Agents

**作者：** Penghao Jiang；Jiayi Li；Jiaojiao Jiang；Yulei Sui；Xiao Cheng

**出处：** arXiv · [Paper](https://arxiv.org/abs/2612.01715) · [PDF](https://arxiv.org/pdf/2612.01715)

**方法：** 追踪技能发现、阅读、代码使用到验证成功的转化链，用配对运行识别收益与退化。

**数据、任务与指标：** 87任务; 四模型族; 2088主运行与1044诊断运行

**结果与适用边界：** 348是87任务×4模型的多数投票配对单元，不是2088个独立任务；阅读日志仅说明暴露，非理解或因果贡献。主干预同时加入挂载包与泛化提示，汇总收益不表示所有模型显著获益。

**版本与位置：** 2612.01715v1；Study Design；Measures and Analysis；RQ1—4；图1

**日期：** 首次公开 2026-12-01；发表或会期 —

## [2026-12] KuaFu-Credit: Reward-Penalty Decoupling and Turn-Level Differencing for Credit Assignment in Long-Horizon RL with Lifelong User Memory

**作者：** Lin Zhu；Jiahao Hui；Junxiu Chen；Xining Ran；Qiujia Ji；Yishen Hu；Siyuan Zhang；Jingdong Shu；Zetai Jiang；Yiyi Chen；Tian Tian；Yeshou Cai；Gong Chen；Haijie Gu；Jie Jiang

**出处：** arXiv · [Paper](https://arxiv.org/abs/2612.01942) · [PDF](https://arxiv.org/pdf/2612.01942)

**方法：** 固定当前轮评判输入重新评价上轮记忆，将质量与惩罚分轴归一化并对轮间增量分配信用，辅以惩罚课程和对象级span信用。

**数据、任务与指标：** 1000用户中分层取294训练轨迹；T=3—9分难度报告；作者自建的50用户×10金标准事实、12项总权重96的增量评测

**结果与适用边界：** T≥7时总奖励可因惩罚降低而上升，需分读关键信息指标；作者自建的50用户增量评测的1.8/3.0点是归一化加权w_score变化，且表4报告各模式最佳检查点，不是多种子平均成功率。

**版本与位置：** 2612.01942v1；§4.2—4.4；§5.1/5.3/5.4.2；表1/4

**日期：** 首次公开 2026-12-01；发表或会期 —

## [2026-12] When to End, Which to Invoke Next: Transition-Aware Tokenized Procedural Memory for LLMs

**作者：** Ruochen Cui；Qianqian Xu；Shilong Bao；Boyu Han；Zhiyong Yang；Qingming Huang

**出处：** arXiv · [Paper](https://arxiv.org/abs/2612.01955) · [PDF](https://arxiv.org/pdf/2612.01955)

**方法：** 用显式结束信号暴露过程边界，仅在切换位置以轻量适配器修正候选记忆token的logits，提高连续程序调用可靠性。

**数据、任务与指标：** APIGen：2500原子＋2500组合训练、500组合测试；SNI; TaskBench; TRAJECT-Bench; τ-bench; InterCode-Bash；集合F1、转移错误、TSR、数据库匹配/无效动作

**结果与适用边界：** Tool/Argument F1按集合计，不计调用顺序或相同调用重复；transition error忽略超出金序列的额外预测。需结合τ-bench/InterCode端到端成功率；部署还需结束标记、嵌入/路由适配器及logits接口。

**版本与位置：** 2612.01955v1；§2方法；§3.1；附录D.2.1与多轮执行协议

**日期：** 首次公开 2026-12-01；发表或会期 —

## [2026-12] Anchor: Amortized KV-Cache Compaction for Procedural Skills

**作者：** Weixing Wang；Kexin Wang；Benjamin Bergner；Shayan Jawed；Yinghan Zhao；Bei Chen；Jens Lehmann；Cheng Wang

**出处：** arXiv · [Paper](https://arxiv.org/abs/2612.02283) · [PDF](https://arxiv.org/pdf/2612.02283)

**方法：** 以带持续弱重构约束的在策略蒸馏训练KV发射器，并构建需要技能文档才能作答的工具调用评测。

**数据、任务与指标：** DomainBench的100技能716任务; SOP-Bench; SWE-Skills-Bench; LongBench v2；Call-F1、TSR、pass rate及Recovery

**结果与适用边界：** 65.1%/58.9%是相对无技能与全文参考的收益恢复比例，非绝对成功率；SWE-Skills上最佳压缩器仍低于无技能基座。DomainBench无技能条件也缺工具schema，近零分不能单独排除schema可见性差异；附录G.7另设schema-only对照。

**版本与位置：** 2612.02283v1；§3.1—3.4式6—11；§4；§5.1—5.3表2—6；附录A/G.6—G.8

**日期：** 首次公开 2026-12-01；发表或会期 —

## [2026-12] GigaEvo-Robotics: From Failed Rollouts to Reusable Skills for Long-Horizon Tasks in Simulation and on Real Robots

**作者：** Egor Cherepanov；Nikita Kachaev；Aleksandr Ermakov；Aleksei Staroverov；Anatoly Onishchenko；Damir Shodiev；Artem Pshenitsyn；Andrei Spiridonov；Konstantin Soshin；Alexander Krapukhin；Viktoriia Zinkovich；Victoria Smirnova；Vlad Shakhuro；Dmitry Yudin；Aleksandr I. Panov；Alexey K. Kovalev；Tatiana Zemskova

**出处：** arXiv · [Paper](https://arxiv.org/abs/2612.02290) · [PDF](https://arxiv.org/pdf/2612.02290)

**方法：** 以同配置父子程序rollout和质量多样性搜索迭代控制器，将代码技能、经验及完整规划器积累为可复用库，并分开评估开发与冻结控制器。

**数据、任务与指标：** BEHAVIOR-1K开发14任务Q-score；RoboCasa365；MIKASA 90任务×50seed；RoboMME Original/Plus；开发/测试、反馈权限、真机适配与预算分列

**结果与适用边界：** MIKASA高分来自逐任务开发，不是未见任务零样本获取；RoboMME-Plus demo-only仅14%。新厨房8/9原子批次曾用于finalist筛选，非全独立留出；三种子复用同一800布局，不能算2400独立新布局。

**版本与位置：** 2612.02290v1；§3；§4.2/4.5.1—4.5.4；§5及附录E/F

**日期：** 首次公开 2026-12-01；发表或会期 —

## [2026-12] Schema-Mem: Structured and Evolving Memory for Long-term Conversational Knowledge

**作者：** Jiajun Zhu；Kai Zhang；Meikai Bao；Ye Liu；Yalong He；Renyu Zhu；Runze Wu

**出处：** arXiv · [Paper](https://arxiv.org/abs/2612.03541) · [PDF](https://arxiv.org/pdf/2612.03541)

**方法：** 以BM25与语义相似混合检索事实schema，再批量关联和更新当前/历史单元，以结构化证据支持长期对话问答。

**数据、任务与指标：** LoCoMo四类QA（不含对抗）；LongMemEval随机100episode、每项5会话、三seed；F1/BLEU-1、Judge准确率、按基座和类别分列

**结果与适用边界：** LongMemEval仅100个五会话episode抽样，LoCoMo排除对抗题；Qwen2.5-3B时间F1低于A-Mem，较强基座反转不等于跨模型复用已证实。F1/BLEU是重叠指标，非一般逻辑事实一致性证明。

**版本与位置：** 2612.03541v1；§3.2—3.4；表1/8；附录A/E/F

**日期：** 首次公开 2026-12-02；发表或会期 —

## 程序记忆、反馈维护与操作协议

[方法与实验条件](batch-methods.md) · [任务、数据与指标](memory-protocols.md)
