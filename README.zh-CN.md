# Yongrun Huang

我在威斯康星大学麦迪逊分校攻读统计学硕士（统计与数据科学方向），研究如何从生理信号中估计人的状态，并把估计结果用于实时反馈。目前也在探索神经信号解码和时间序列生成模型。

[LinkedIn](https://www.linkedin.com/in/yongrun-huang-39934744b/) · [ORCID](https://orcid.org/0009-0008-1325-4954) · [English](README.md)

## 代表项目

### [复旦大学 · AI 工程实习](projects/fudan.zh-CN.md)

我负责设计和实现遗传变异优先级排序原型，用 Evo2 和 XGBoost 对候选变异进行排序，并通过知识图谱和文献检索展示相关研究依据。我还用 LoRA 微调了 Evo2 的 1B 和 7B 模型，测量不同训练配置的显存占用。在单个回顾性案例的内部评估中，预先指定的 6 个关键突变里有 **3 个进入高优先级组**。这项探索性评估未涉及临床验证或医疗决策。

### [DOSE-I · ICASSP 2027 信号处理挑战赛](projects/dose-i.zh-CN.md)

我开发了一个两阶段模型，预测患者约一分钟后的反应水平。第一阶段采用条件流匹配（Conditional Flow Matching），根据过去 30 秒的处理后脑电信号（pEEG）和九项给药特征，生成多条可能的未来脑电轨迹。第二阶段用双向门控循环单元（BiGRU）根据这些轨迹预测患者在五级 MOAA/S 量表上的评分及其变化方向。

在后两次提交中，我陆续加入药代动力学特征、路径签名以及原始脑电和脉搏波信息，并通过多轮五折交叉验证评估这些改动。三次提交中，首次提交的模型在最终测试集上误差最低，**按记录平衡的平均绝对误差（MAE）为 0.6863**。

### [SteadyStrike · 实时生物反馈系统](projects/steadystrike.zh-CN.md)

我用 Python 处理腕带采集的皮肤电活动和皮肤温度，每秒更新 4 次状态估计，驱动 Unity 调整画面、声音和任务节奏。35 名参与者分别体验了固定辅助、生物反馈、生物反馈加简短提示三种条件。**27 人最喜欢带提示的生物反馈，28 人认为它最能提供帮助。**

## [论文与研究分工](projects/affective-computing.zh-CN.md)

| 项目 | 我完成的工作 | 论文与代码 |
| --- | --- | --- |
| Phy-FusionNet | 参与模型设计，实现记忆模块、频率感知注意力和多模态融合。 | [IEEE TAFFC](https://doi.org/10.1109/TAFFC.2025.3609046) · [代码](https://github.com/AffectiveComputingXJTLU/Phy-FusionNet) |
| 多语言情绪分类 | 用 LoRA 微调 XLM-RoBERTa，完成注意力池化、消融实验和错误分析。 | [IEEE ICAIE](https://doi.org/10.1109/ICAIE64856.2025.11158599) |
| EmoMA-Net | 实现卷积、注意力和循环网络的核心模块，在 WESAD 上评估生理信号分类效果。 | [ACM ICBDE](https://doi.org/10.1145/3704289.3704303) · [代码](https://github.com/XJTLUSURF20240123/EmoMA-Net) |

## 工程与算法

- **[BizTrack](https://github.com/OrigamiW/biztrack-contributions/blob/main/README.zh-CN.md)** · 我在团队项目中改进了商品与订单匹配、销量重算和键盘操作。独立演示展示了这四个合并请求中的核心逻辑。
- **[格筛算法](https://github.com/OrigamiW/lattice-svp/blob/main/README.zh-CN.md)** · 分析 Python 和 C++ 实现的性能，研究用强化学习优化搜索。在 50 维实验中，搜索步数减少了 17%，每轮耗时减少了 13%。
- **[读者资料模块](https://github.com/OrigamiW/reader-profile/blob/main/README.zh-CN.md)** · 我参与了在线阅读追踪系统的用户资料模块开发。独立版本用 Spring Boot 重新实现了资料编辑、实时预览和会话隔离。
- **[统计计算](https://github.com/OrigamiW/stat605-portfolio/blob/main/README.zh-CN.md)** · 我用 R 匹配星系光谱，用 HTCondor 并行搜索 2,459 个数据包，并用 Slurm 分析 22 年的航班起飞延误。
