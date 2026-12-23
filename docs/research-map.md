[返回论文目录](../README.md)

# 研究主题与证据对照

记忆保留可复用的情境证据，技能提供可调用的行动结构。两者如何连接，取决于经验的筛选、表达、验证和失效处理。下表按研究问题组织已有证据；各论文使用不同模型、任务与预算，表中联系是跨论文综合，不表示已经完成统一实验。

| 研究问题 | 已有证据与区别 | 仍需辨别的条件 |
| --- | --- | --- |
| 情境证据怎样成为执行能力？ | [Mem²Evolve](https://aclanthology.org/2026.acl-long.952/)把工具/专家资产与经验分开，并以经验指导创建；[LifeMem](https://arxiv.org/abs/2609.12655)同时使用具体轨迹与抽象技能。 | 新工具能力、具体示例与抽象技能的收益应分别归因。双库命名本身不能证明协同；Mem²Evolve最大组件差来自工具创建。 |
| 经验价值怎样被验证？ | [UMEM](https://proceedings.mlr.press/v306/ye26j.html)比较邻题有/无候选，[Auto-Dreamer](https://arxiv.org/abs/2605.20616)干预替换集合，[EMA](https://aclanthology.org/2026.findings-acl.250/)学习写入门控。 | 条目、集合、邻域和最终任务的效用不同。门控省token与提高正确率分别报告，避免用保留率替代实际增益。 |
| 失败经验应保留到什么粒度？ | [Trace2Skill](https://arxiv.org/abs/2603.25158)由成功与失败分析汇总技能；[PEAM](https://aclanthology.org/2026.findings-emnlp.1326/)依赖可验证修正对；[MemProbe](https://arxiv.org/abs/2606.02461v3)限制错误完整轨迹，仍可保留失败洞见。 | 记录失败不等于重复错误动作；失败标签、定位到的原因与修正是否有效，是不同证据。相同数量的失败记录也可能含不同有效信息。 |
| 旧经验何时失效？ | [BASM](https://aclanthology.org/2026.findings-emnlp.1141/)强调适用边界；[Memora](https://aclanthology.org/2026.findings-acl.1337/)惩罚失效信息进入回答；[PerMemSafe](https://aclanthology.org/2026.findings-acl.320/)保留当前及前驱状态以识别风险演变。 | 停止调用、保留历史来源与擦除存储副本分别评估。风险解除测试要求显式识别解除证据，不能只检查旧事实是否消失。 |
| 跨模型技能是否稳定迁移？ | [Trace2Skill](https://arxiv.org/abs/2603.25158)和[SkillCraft](https://arxiv.org/abs/2603.00718)区分技能作者与执行器；[EvoSkill](https://proceedings.colm.cc/paper_files/paper/2026/hash/2d9a0718883f4a2eecee3c69c7213b05-Abstract-Conference.html)报告负迁移。 | 保留固定库、接收模型能力、接口兼容和额外改写条件。一个更强作者并不保证每个任务和每个执行器都获益。 |
| 技能组合是否超出了重复模板？ | [SkillCraft](https://arxiv.org/abs/2603.00718)测工具链执行，[AgentCL](https://arxiv.org/abs/2606.02461v3)明确构造子任务到复杂任务的复用关系。 | 更长流程、同长度新结构、工具参数正确和最终任务成功应分列。AgentCL第二遍包含本题经验，稳定复用分数不等于未知任务泛化。 |
| 冲突信息如何影响行动？ | [The Compliance Trap](https://arxiv.org/abs/2607.10608)追踪冲突建议的使用；[PerMemBench](https://arxiv.org/abs/2605.25535)显示画像和项目结构在偏好改变后可能失效。 | 分清当前事实、过时指令、权限限制与偏好差异。检索到相关材料，不表示执行器能正确处理冲突。 |
| 测试时适应的成本是什么？ | [MemRL](https://arxiv.org/abs/2601.03192)更新外部效用；[RetroAgent](https://arxiv.org/abs/2603.08561)包含策略训练；[预算约束研究](https://aclanthology.org/2026.emnlp-main.1657/)比较同总token预算。 | 任务模型、管理器、技能模块分别说明是否训练；离线归纳、检索、维护、失败重试与工具费用合并报告。“执行模型冻结”不等于系统零训练或零适应开销。 |
| 技能生态如何治理？ | [SoK](https://arxiv.org/abs/2602.20867)梳理形成、执行和治理界面；[SkillJack](https://arxiv.org/abs/2608.03509)与[EVOMAL](https://arxiv.org/abs/2608.25776)涉及技能派生与传播。 | 检索质量、准入、运行权限、来源撤回及后代残留各有责任边界。静态检查通过和小样本低攻击率都不足以证明普遍安全。 |

比较时还需同时保留三个结果：历史事实是否可恢复、记忆是否改善下一次行动，以及环境或事实改变后是否停止错误复用。详细协议与版本见[方法证据](evidence-notes.md)和[数据与指标](benchmarks.md)。

## 经验效用的证据尺度

[八篇论文的协议对照](protocol-comparison.md)进一步区分历史回报、内容探针、同起点会话重采样、邻题差分、集合遮挡和冻结库重测。关键是先确定改变的对象，再说明比较排除了什么；局部改善仍需与持久复用、独立任务表现和完整验证成本分别对齐。

## 技能生命周期与迁移的变化来源

[八篇论文的生命周期与迁移对照](lifecycle-transfer.md)区分产物固定后的消费者变化、策略训练过程中的库演化、以及外部事实/接口变化后的维护。状态名称、历史成功率和单次回放不能替代对当前适用性、保护行为、负迁移与总费用的说明。SkillForge已有固定检索数量的逐技能删除对照；评述不应遗漏。

## 跨论文阅读路线

从[方法比较](system-comparison.md)定位写入、组织、行动与验证的控制对象；再用[数据与指标矩阵](benchmark-matrix.md)核对共享历史、问题、episode和状态断言的统计单位；最后沿[发展脉络](development-map.md)追踪经历结构、巩固调度和反馈维护的变化。
