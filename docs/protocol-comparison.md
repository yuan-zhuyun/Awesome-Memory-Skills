[返回论文目录](../README.md)

# 经验效用与验证：八篇论文的协议比较

相似、被调用、回答正确和改善未来行动，是不同层次的证据。下表按首次公开年月排列，发表月或已录用会期另列；围绕各论文实际改变的对象比较，不把方法标签当成统一的因果保证。

[论文清单](../README.md) · [时间线](timeline.md) · [数据与指标](benchmarks.md) · [结构化对照](../data/protocol-comparison.json)

## 方法与控制对象

| 首次公开 / 发表或会期 | 工作与资源 | 更新对象 | 反馈与比较 | 能支持的结论及边界 |
| --- | --- | --- | --- | --- |
| 2025-10 / 2026-07（发表） | [EvolveR](https://proceedings.mlr.press/v306/wu26bf.html) · ICML 2026 regular · [Code](https://github.com/Edaizi/EvolveR) | 原则库与历史评分；在线阶段另有任务策略GRPO训练 | 原则使用/成功计数；同权重推理时开放或关闭经验检索；历史评分估计使用后的表现；禁检索消融检验整个经验通道 | 评分不是逐原则删除增益；检索消融不能单独分解每条原则贡献 |
| 2026-01 / 2026-12（会期，已录用） | [MemRL](https://arxiv.org/abs/2601.03192) · NeurIPS 2026 poster · [Code](https://github.com/MemTensor/MemRL) | 外部记忆内容与标量Q；任务LLM权重冻结 | 环境终局回报，通过EMA更新实际注入上下文的记忆；语义门控后的相似度/Q加权检索，对比不更新Q及不同权重 | 同轮多条记忆共享回报，不能从Q直接推断每条记忆的边际贡献 |
| 2026-02 / 2026-12（会期，已录用） | [MemSkill](https://arxiv.org/abs/2602.02474) · NeurIPS 2026 poster · [Code](https://github.com/ViktorAxelsen/MemSkill) | PPO选择控制器与可编辑技能库；执行器、设计器LLM冻结 | 用构建后记忆回答训练问题，回报指导有序Top-K技能选择；随机选择、固定初始技能、仅修改不新增技能的组件消融 | 选择与演化的整体作用不等于单技能信用；训练回退不是独立安全验收 |
| 2026-02 / 2026-07（发表） | [UMEM](https://proceedings.mlr.press/v306/ye26j.html) · ICML 2026 regular · [Code](https://github.com/ATH-MaaS/Marco-DeepResearch/tree/116de069a840142f59023bcdb718b1446b05620b/Marco-DeepResearch-Family/UMEM) | 抽取/管理优化器GRPO训练，同时更新记忆库；executor冻结 | 在源题之外的语义邻题上比较有/无候选更新的正确性与长度；候选更新的邻域平均差分；仅双方正确时计效率项 | 邻域是未来复用代理；正式公式与公开代码基线、符号和UPDATE规则不同 |
| 2026-03 / 2026-10（发表） | [MemMA](https://aclanthology.org/2026.emnlp-main.2339/) · Proceedings of the 2026 Conference on Empirical Methods in Natural Language Processing · [Code](https://github.com/ventr1c/memma) | 当前会话的记忆状态与修复内容；使用合成探针反馈 | 探针答案相对合成参考的失败，触发诊断、SKIP/MERGE/INSERT；移除探针修复、协调构建或迭代检索，检验模块作用 | 内容可回答性不是对未来行动收益的独立测量；探针只覆盖已检测缺口 |
| 2026-05 / 2026-12（会期，已录用） | [Auto-Dreamer](https://arxiv.org/abs/2605.20616) · NeurIPS 2026 poster | 离线整理器GRPO训练；写入器、检索器和任务代理冻结 | 局部替换集S的任务回报，加随机遮挡固定比例条目后的回报差；训练局部库B*=S；比较S与随机子集；另有训练/未训练整理器对照 | 集合遮挡是平均扰动效应，不提供精确逐条贡献；局部库与部署全库分列 |
| 2026-05 / 2026-12（会期，已录用） | [Memory-R2](https://arxiv.org/abs/2605.21768) · NeurIPS 2026 poster · [Code](https://github.com/ahmedehabb/Memory-R2) | 共享抽取/管理策略；消融固定答题器，主表另有训练答题器变体 | 同一会话前记忆anchor重采样，按该会话QA-F1与超预算惩罚打分；共享起始状态的局部组比较，联合最终记忆库的全局组回报 | 控制早期记忆分叉，不等逐条删除信用或完整未来轨迹反事实 |
| 2026-06 | [AgentCL / MemProbe](https://arxiv.org/abs/2606.02461) · arXiv | 首遍更新外部记忆；第二遍冻结记忆；另测独立留出任务 | PG=首遍−无记忆，SG=重测−首遍，GG=独立题−无记忆；已知依赖流、常规流和独立题；区分积累、稳定复用与泛化 | SG含本题经验写入的净效应，不是纯遗忘率；额外前置任务改变总预算 |

## 实验锚点与读法

下列数值保留各自模型、数据与指标，不用于跨论文排榜。所读预印本与正式论文的出处分别记录，不默认已读到最终会刊PDF。

- **EvolveR**：3B宏平均EM从0.382降至同权重禁检索0.340；真正无经验RL为0.325。两种消融不要混用。 证据：ICML正式版§3.2式2、§5.2.2–5.2.3、表3–4；版本：PMLR306 wu26bf official PDF。[Paper](https://proceedings.mlr.press/v306/wu26bf.html)

- **MemRL**：CSR累计“曾成功”与末轮SR分别报告。固定策略和固定任务分布下的稳定性分析不能直接推广到环境漂移。 证据：arXiv v2 §3式3–4、§4.1–4.4式5–7、§5.3图4–5；版本：2601.03192v2。[Paper](https://arxiv.org/abs/2601.03192)

- **MemSkill**：LoCoMo LLaMA的L-J为53.82，随机选择48.43；L-J含部分分，不是二值准确率。回退使用每个训练周期最后四分之一步数的平均奖励。 证据：arXiv v3 §3.3–3.5、§4.4表2、附录B.2式8；版本：2602.02474v3。[Paper](https://arxiv.org/abs/2602.02474)

- **UMEM**：正式版允许错误引入带来负增益；双正确门控不等于任意短答案奖励。移除邻域后GPT-5.1 AIME由51.67降至41.67，属于该训练消融，非单条记忆平均效果。 证据：ICML正式版§4.1–4.2式1–5、§5.3表2、附录E/G；版本：PMLR306 ye26j official PDF。[Paper](https://proceedings.mlr.press/v306/ye26j.html)

- **MemMA**：59/64=92.2%是检测到的构建缺口闭合比例；主LoCoMo为conv-26的152个非对抗问题，不能表述为全部任务错误修复率。 证据：EMNLP正式版§4.2式5–8、§5.4图3与过程诊断；版本：2026.emnlp-main.2339 official PDF。[Paper](https://aclanthology.org/2026.emnlp-main.2339/)

- **Auto-Dreamer**：在线ALFWorld训练后60.2%对未训练59.2%，同时末库10954对6900token。与writer-only48.0%的对比回答不同问题；活动库大小不等全部训练或使用成本。 证据：arXiv v1 §4.3式2–3与算法1、§5.3–5.4表1–2/图3、附录B.3；版本：2605.20616v1。[Paper](https://arxiv.org/abs/2605.20616)

- **Memory-R2**：固定GPT-OSS答题器消融中，LoGo-GRPO的F1为49.67，GRPO为46.62，差3.05分；局部分支、课程与长度归一化分别讨论。 证据：arXiv v1 §3.3式8–17、§4.1/4.3表2；版本：2605.21768v1。[Paper](https://arxiv.org/abs/2605.21768)

- **AgentCL / MemProbe**：依赖编码流MemProbe的PG+21.9pp、SG−2.1pp、独立GG−0.8pp不能合成“持续全面变强”。失败洞见可保留，明确错误的完整交互轨迹限制复用。 证据：arXiv v3 §3.2式1–3、§4.2、附录B.6表10–14；版本：arXiv2606.02461v3，2026-09-26，28页。[Paper](https://arxiv.org/abs/2606.02461)

## 从局部反馈到长期能力

**先区分反馈尺度。** MemMA的探针检查当前内容缺口；Memory-R2控制会话操作的起始记忆；UMEM考察邻题上的候选更新；Auto-Dreamer考察替换集及其随机子集。控制范围不同，分数不能直接相互替代，也不能只按是否使用“反事实”一词排序。

**再区分训练与部署。** MemRL在运行时改外部Q，MemSkill、UMEM和Auto-Dreamer包含不同模块的参数训练，EvolveR还更新任务策略。比较低成本适应时，要列出哪些参数改变、训练监督来自哪里、部署继续更新什么，以及后台验证费用。

**失败是监督来源，也是潜在污染。** MemSkill用训练难例更新技能，MemMA用探针失败修复当前内容，MemProbe限制错误轨迹完整复用而保留失败洞见。它们并未证明任意失败记录都能转化为有效纠错技能；失败定位、修复正确性和跨题收益仍应分别验证。

**最后检查持久复用。** 局部探针通过、候选邻题改善和整个任务流泛化是不同结果。AgentCL的三种增益提供了一个诊断接口：先前经验是否帮助当前题、最终库是否仍支持旧题、独立题是否受益。持续改进的陈述应同时保留负迁移、遗失细节与预算代价。以上是基于这组论文的综合判断，不是已完成的统一实验。
