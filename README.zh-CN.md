# Yongrun Huang

我在威斯康星大学麦迪逊分校攻读统计学硕士，研究如何从生理信号中估计人的状态，并把估计结果用于实时反馈。目前也在探索神经信号解码和时间序列生成模型。

[LinkedIn](https://www.linkedin.com/in/yongrun-huang-39934744b/) · [ORCID](https://orcid.org/0009-0008-1325-4954) · [English](https://github.com/OrigamiW)

## 代表项目

### [复旦大学 · AI 工程实习](projects/fudan.md)

我负责设计和实现遗传变异优先级排序原型，用 Evo2 和 XGBoost 对候选变异进行排序，并通过知识图谱和文献检索展示相关研究依据。我还用 LoRA 微调了 Evo2 的 1B 和 7B 模型，测量不同训练配置的显存占用。在单个回顾性案例的内部评估中，预先指定的 6 个关键突变里有 **3 个进入高优先级组**。这项探索性评估未涉及临床验证或医疗决策。

### [SteadyStrike · 实时生物反馈系统](projects/steadystrike.md)

我用 Python 处理腕带采集的皮肤电活动和皮肤温度，每秒更新 4 次状态估计，驱动 Unity 调整画面、声音和任务节奏。35 名参与者分别体验了固定辅助、生物反馈、生物反馈加简短提示三种条件。**27 人最喜欢带提示的生物反馈，28 人认为它最能提供帮助。**

### [Flow Matching · Two Moons 与 MNIST](https://github.com/OrigamiW/flow-matching)

我研究了噪声与训练样本的配对方式如何影响生成模型的学习。在 Two Moons 实验中，批内最优传输将配对点的平均平方距离从 3.136 降到 0.475。MNIST 实验记录了随机配对、匈牙利算法和 Sinkhorn 采样各训练一万步后的生成样本、训练损失与耗时。

[![从左到右为初始噪声、随机配对生成结果、批内最优传输生成结果和目标数据](https://raw.githubusercontent.com/OrigamiW/flow-matching/main/results/two_moons.png)](https://github.com/OrigamiW/flow-matching#two-moons)

## [论文与研究分工](projects/affective-computing.md)

| 项目 | 我完成的工作 | 论文与代码 |
| --- | --- | --- |
| Phy-FusionNet | 参与模型设计，实现记忆模块、频率感知注意力和多模态融合。 | [IEEE TAFFC](https://doi.org/10.1109/TAFFC.2025.3609046) · [代码](https://github.com/AffectiveComputingXJTLU/Phy-FusionNet) |
| 多语言情绪分类 | 用 LoRA 微调 XLM-RoBERTa，完成注意力池化、消融实验和错误分析。 | [IEEE ICAIE](https://doi.org/10.1109/ICAIE64856.2025.11158599) |
| EmoMA-Net | 实现卷积、注意力和循环网络的核心模块，在 WESAD 上评估生理信号分类效果。 | [ACM ICBDE](https://doi.org/10.1145/3704289.3704303) · [代码](https://github.com/XJTLUSURF20240123/EmoMA-Net) |

## 工程与算法

- **DOSE-I · 脑电时间序列** · 我用处理后的脑电信号做五级预测，逐级检查模型的分类结果，分析哪些等级最容易混淆。
- **[BizTrack](https://github.com/OrigamiW/biztrack)** · 在团队项目中实现商品与订单关联，修正仪表盘的销售额计算，加入键盘操作与回归测试。
- **格筛算法** · 分析 Python 和 C++ 实现的性能，研究用强化学习优化搜索。在 50 维实验中，搜索步数减少了 17%，每轮耗时减少了 13%。
- **在线阅读追踪系统** · 基于 Spring Boot 和 MySQL，支持 JWT 身份验证、权限控制和活动日志。
