[返回论文目录](../README.md)

# 技能构建、路由与实际使用

技能库增大、检索命中和执行成功对应不同证据。以下八篇工作沿“资产从哪里来—如何筛选—如何使用—如何判定有效”展开比较；类内年月为首次公开月份，正式会期见专题条目。

[专题目录](../README.md) · [生命周期与迁移](lifecycle-transfer.md) · [经验效用协议](protocol-comparison.md) · [结构化比较](../data/skill-construction.json)

## 从构建到使用

| 年月 / 工作 | 保存的资产与构建依据 | 验证对象 | 预算条件 |
| --- | --- | --- | --- |
| 2026-01 [CUA-Skill](https://arxiv.org/abs/2601.21123) | 参数化GUI执行图及技能组合图。工程化原子技能，组合与参数实例化产生合成任务；失败上下文写入规划记忆 | 合成图执行检查与WAA端到端任务分别评估；失败记忆不是独立退役机制 | 30步是框架预算；图技能可封装多次GUI动作，不自动等低层动作预算 |
| 2026-02 [SkillNet / Fabric](https://arxiv.org/abs/2603.04448) | 带来源行号的能力契约、类型关系与任务Wiki。BM25/向量RRF种子、两跳扩展；L控制候选，K控制最终集合；Explorer读卡片和完整源文 | 区分候选可得、最终完整覆盖、下游verifier与BT评分；另有四组件删除消融 | 主路由100种子/L1000/K5或10；消融Explorer27.82K token/任务，不含离线建库总成本 |
| 2026-03 [AutoSkill](https://arxiv.org/abs/2603.01145) | 用户要求抽象为版本化SKILL.md。仅将用户侧要求视为抽取证据；混合检索邻居后add/merge/discard，保留身份递增版本 | 提示规则筛选与案例展示；未提供受控下游成功率随时间增长的验证 | 前台检索注入与后台抽取维护分开；无模型重训练不等于没有模型调用开销 |
| 2026-03 [RetroAgent](https://arxiv.org/abs/2603.08561) | 文字教训、来源轨迹、效用与检索计数。GRPO更新actor；回顾进展奖励+反思教训；SimUtil-UCB按相似、使用后成功及探索检索 | 训练反馈消融、检索消融与重复尝试Discovery@k分开；反思可提示生成或另训练 | 算法1将有/无记忆rollout各分N/2；仍需计入训练、反思和测试重试 |
| 2026-03 [XSkill](https://arxiv.org/abs/2603.12056) | 图像情境经验与任务技能分库存储。带训练答案的多rollout跨轨迹批评；合并/修订/剪枝；读取按子任务改写经验及适配技能 | 组件消融、留出任务及固定知识跨模型复用；转移负例需保留 | 经验上限120条/每条64词，技能1000词阈值；每子任务top3；四rollout和适配调用另计 |
| 2026-03 [Complementary RL](https://arxiv.org/abs/2603.17621) | 结构化经验库与共同训练的actor/提取器。有/无经验子组分别估计优势；提取器按使用后结果训练；异步Add/Update/Return及周期Merge | 静态/共同演化和优势设计消融；经验使用与参数收益分别报告 | 异步隐藏同步等待，不消除提取器训练/经验维护计算；rollout时延与总算力分开 |
| 2026-03 [SkillRouter](https://arxiv.org/abs/2603.22455) | 技能正文索引与两阶段检索/重排模型。37979合成训练对，近重复假负例过滤与listwise竞争；同训练对metadata-only控制 | 字段可见性、检索命中、完整覆盖和实际agent执行分别评估 | Easy/Hard为同题两池；495.8ms是在线查询中位时延，离线嵌入另计 |
| 2026-04 [SkillX](https://arxiv.org/abs/2604.04804) | 规划/功能/原子三级技能库。训练任务每题四轨迹，聚类合并筛选、至多三轮修订及探索扩展；伪计划检索再筛选 | 组件/粒度消融与跨模型复用；不同骨干的最优粒度不同 | top100候选，经阈值、去重与MMR至多8技能；建库与查询开销分别计算 |

## 结果如何解释

| 工作与原始资源 | 数据与指标锚点 | 结论边界 | 所据版本 / 章节 |
| --- | --- | --- | --- |
| [CUA-Skill](https://arxiv.org/abs/2601.21123) · [Code](https://github.com/microsoft/cua_skill) | 约1000合成任务76.4%；WAA单次50.3%与best-of-3 57.5%分列 | 452/478技能数量及分类总体统计口径保留疑点；合成执行率不能替代WAA成功率 | 2601.21123v2；§3—4；§5.1—5.3表1—5 |
| [SkillNet / Fabric](https://arxiv.org/abs/2603.04448) · [Code](https://github.com/zjunlp/SkillNet) | Hard75题、79141候选，K10 Recall74.80/FullCoverage60.00；全池可得100而三Explorer最终均值38.22 | 75题macro与SkillRouter多技能51题指标不直接对比；BT不等成功率；消融限定mini/500池 | 2603.04448v3；§6.1—6.8，表5—7、图11—14 |
| [AutoSkill](https://arxiv.org/abs/2603.01145) · [Code](https://github.com/ECNU-ICALK/AutoSkill) | 四WildChat子集22511对话/1858技能，是抽取规模 | 版本增加只能说明库变更，不能单独证明持续能力提升 | 2603.01145v2；§3.3—3.5；§4；§5.1—5.2表1 |
| [RetroAgent](https://arxiv.org/abs/2603.08561) · [Code](https://github.com/zhangxy-2019/RetroAgent) | 四任务三运行；Discovery@k表示k次内至少一次成功 | 使用后成功EMA是相关效用；测试去检索影响较小不能解释为无需训练或记忆无效 | 2603.08561v6；§3.1—3.4算法1；§4.1—4.6表1—6 |
| [XSkill](https://arxiv.org/abs/2603.12056) · [Code](https://github.com/XSkill-Agent/XSkill) | Average@4与Pass@4分列；Qwen两规模VisualToolBench平均下降但Pass@4提升 | 同数据/骨干仍保留不同基线检索数与文本长度，非严格等token；批评不是因果归因 | 2603.12056v3；§2.2—2.3；§3.1—3.4表2—4；附录A.1表5/B.1—B.3 |
| [Complementary RL](https://arxiv.org/abs/2603.17621) · [Code](https://github.com/pUmpKin-Co/ComplementaryRL) | SWE按pass@16筛至124训练题，报告训练过程成功率；WebShop仅1000商品 | SWE不是完整Verified独立测试；经验成功相关奖励不等配对反事实贡献 | 2603.17621v2；§2.2—2.3；§3；§4.1—4.3；附录C.1—C.3 |
| [SkillRouter](https://arxiv.org/abs/2603.22455) · [Code](https://github.com/zhengyanzhao1997/SkillRouter) | 75题中51多技能；多技能FC@10为35.3对强基线38.2；端到端另用自然池/四agent×三次 | Hit@1仅需命中任一标签；256补充题为生成单标签；正文前缀、该版本仅含评测实现 | 2603.22455v5；§2—5表2—8；§7；附录A/K |
| [SkillX](https://arxiv.org/abs/2604.04804) · [Code](https://github.com/zjunlp/SkillX) | BFCL-v3多轮50训练/150测试，AppWorld90训练，τ²三域；Avg@4/Pass@4分列 | 式8按Qtest停迭代与附录最多三轮的模型选择协议待澄清，不据此断言泄漏 | 2604.04804v2；§3.1—3.4式8；§4—6表1—3；附录A.1—A.3 |

## 候选可得，为什么仍可能选不全？

SkillNet-Fabric的候选上限扫描将两个失败位置分开：扩大候选空间能增加所需技能进入候选集的机会，也可能增加最终比较的干扰。全池包含全部所需技能，三种Explorer的平均最终FullCoverage@10仍为38.22%；这不能解释为继续扩大库就会改善执行，也不能据此给所有模型指定统一候选上限。[SkillNet §6.8、图14](https://arxiv.org/abs/2603.04448v3)

Fabric表5在75个Hard任务上报告macro FullCoverage；SkillRouter表5的FC@10专门针对51个多技能问题。比较前先对齐题目子集、池、选择预算和标签定义。技能集合完整也不代表参数配置、执行顺序和外部状态正确；下游verifier reward和Bradley–Terry评分另行报告。

## 经验形成能力，需要哪些证据？

- **抽取质量与行动收益分开。** AutoSkill提供了用户要求的抽取和维护机制；需要另用下游留出任务验证其是否改善行动。CUA-Skill则分别报告合成图执行和WAA任务结果。
- **失败原因与有效修正分开。** RetroAgent和XSkill保留失败信息或跨轨迹教训；使用后成功、模型批评和配对干预对应不同证据，不能统一写成逐条经验的因果收益。
- **外部资产与参数能力分开。** RetroAgent、Complementary RL会更新策略；测试去掉检索后的表现也受训练历史影响。AutoSkill维护外部技能时保持响应模型参数不变。
- **组合、迁移和成本同时保留反例。** XSkill的跨模型Average@4与Pass@4可反向变化；SkillX并非所有模型都适合同一粒度。建库、探索、适配、维护和重复尝试均进入成本说明，单次检索延迟不足以表示总效率。

这些区分将技能表示、经验效用、失败学习、跨模型复用与组合验证连接起来。它们是阅读和实验设计的比较维度，不意味着任一工作已经解决全部问题。
