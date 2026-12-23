[返回论文目录](../README.md)

# 代码、数据与版本说明

本专题以论文正文、正式论文集和作者发布为来源。论文条目中的 Paper 指向文献来源，Code 指向作者实现；Project、Model、Dataset 分别表示项目、权重和数据入口。各入口按所提供的训练、检索、评测或数据功能归类。

## 实现覆盖范围

| 类型 | 阅读与使用时需确认的内容 |
| --- | --- |
| 训练与评测实现 | 训练器、模型版本、数据切分、评测器及环境是否完整对应论文 |
| 模块实现 | 写入、检索、巩固、更新等模块的输入输出与调用条件 |
| 框架集成或公开重实现 | 宿主框架版本、算法默认值、接口和实验配置 |
| 机制示例 | 所演示的操作、假设及任务设置 |
| 项目网站 | 论文、方法概览、作者及资源导航 |

每篇的具体覆盖范围见[结构化条目](../data/papers.csv)与网页展开区。外链权重、大型数据、检索索引和服务依赖需从原始发布方取得，并遵守各自条款。

## 需要按版本解释的实现

- [SYNAPSE](https://github.com/hq0709/synapse/tree/e58e7ffa8dcdf15105b01a2689ff16327182af27)：作者明确标为公开重实现，采用线性能量、默认关闭硬gate、关联阈值0.5；不能直接等同论文原始实验程序。
- [xMemory](https://github.com/HU-xiaobai/xMemory/tree/1a4f9dd8abd7f2da86bfe6afe4293a1ea1c63608)：公开Llama路径的token平均NLL、负阈值与回退策略，需与正文v4的预测熵、正边际表述分别解释；LoCoMo样本范围也应核对。
- [UMEM](https://github.com/ATH-MaaS/Marco-DeepResearch/tree/116de069a840142f59023bcdb718b1446b05620b/Marco-DeepResearch-Family/UMEM)：训练、reward和记忆管理在独立子目录；非负utility、候选评估、UPDATE换key与正式版存在差异。
- [EMPO²框架集成](https://github.com/microsoft/agent-lightning/tree/f0a77cfad71e6222a3edb7dfc7a0f611bd231364/contrib/recipes/envs)：作者确认的Agent Lightning移植；低概率mask默认值与粒度不同，外部环境及全部主表评测资源另配。
- [MRAgent](https://github.com/Ji-shuo/MRAgent/tree/7441506db984b7c4da32e8dbeb2527f2e351270a)：公开评分采用词干token-F1，正式附录为judge-based定义；比较分数前需要对齐评分版本和样本。
- [PerMemSafe](https://github.com/Greysahy/permemsafe/tree/58e73467bb70d773cd3d1133deed8b78b91dedeb)：公开README列6域，论文采用5域；benchmark直接平均1–5分PHS，论文将其乘20报告。评测会复用已有结果，三次独立运行及聚合需另行对齐；MemoryOS接口默认禁用。

实现中的奖励、门控和判分定义与对应论文版本一起阅读。更多证据见[方法证据](evidence-notes.md)。

## 数据、权重与外部环境

- [AgentCL](https://huggingface.co/datasets/osunlp/AgentCL)：有序任务流及明确配对，适用于比较任务顺序与经验迁移；数据仓库不等同MemProbe执行框架。
- [Memora](https://github.com/geniesinc/Memora)：周、月、季度合成对话、原子评价标准及直接模型/记忆代理入口；服务型后端需另配。
- [Panini-Benchmarks](https://huggingface.co/datasets/roychowdhuryresearch/Panini-Benchmarks)：抽取网络与Platinum等资源独立发布；共享GSW代码中的playground入口与主包API分别看待。
- [视频Memento模型](https://huggingface.co/liarzone/Memento-8B)与[数据](https://huggingface.co/datasets/liarzone/Memento-54K)：模型、源视频、特征与源码是不同资源；与文本经验学习Memento区分。
- [Mem²Evolve项目](https://buaa-irip-llm.github.io/Mem2Evolve/)：可执行资产扩展与经验提炼的框架概览及论文入口。

所有数据集和指标按任务、切分、判分及预算解释，详见[数据与指标](benchmarks.md)。原始数据、模型与依赖库的许可分别适用，数据、模型与代码分别保留原始发布方的许可及访问条件。

## 日期、出处与正文版本

首次公开月与正式发表月分别记录。首次公开于2025年、正式发表于2026年的论文保留两个时间；仅有正式发表月的条目标注“发表”。主会、工作坊和预印本分别标记。

经典路线中的[ReAct](https://openreview.net/pdf?id=WE_vluYUL-X)为ICLR 2023，[Reflexion](https://proceedings.neurips.cc/paper/2023/hash/1b44b878bb782e6954cd888628510e90-Abstract-Conference.html)为NeurIPS 2023，[Voyager](https://ut-austin-rpl.github.io/publications/)为TMLR 2024年3月，[ExpeL](https://ojs.aaai.org/index.php/AAAI/article/download/29936/31635)为AAAI 2024。Voyager另有NeurIPS 2023工作坊版本，Reflexion正式版与当前arXiv的作者名单存在版本差异。

正式正文与历史预印本不重复计算为多篇论文。所读版本、方法位置与对应评测设置共同记录，详见[时间线](timeline.md)及[完整条目](../data/papers.json)。
