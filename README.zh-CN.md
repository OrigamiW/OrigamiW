# Yongrun Huang

我在威斯康星大学麦迪逊分校攻读统计学硕士（统计与数据科学方向），研究如何从生理信号中估计人的状态，并把估计结果用于实时反馈。目前也在探索神经信号解码和时间序列生成模型。

[LinkedIn](https://www.linkedin.com/in/yongrun-huang-39934744b/) · [ORCID](https://orcid.org/0009-0008-1325-4954) · [English](README.md)

## 代表项目

### [复旦大学 · AI 工程实习](projects/fudan.zh-CN.md)

我主导开发了一套原型系统，用 Evo2 和 XGBoost 对遗传变异排序，并列出相关基因、药物和文献。在一个回顾性案例中，预先选定的 6 个关键突变有 **3 个被列为高优先级**。

### [DOSE-I · ICASSP 2027 信号处理挑战赛](projects/dose-i.zh-CN.md)

我开发了一个两阶段模型，预测患者约一分钟后对外界刺激的反应。第一步用条件流匹配，根据过去 30 秒的脑电信号和 9 项给药特征模拟未来的脑电变化。第二步用双向门控循环单元（BiGRU）预测反应等级和变化方向。

三次提交中，第一版在最终测试中的误差最低，**按记录平衡的平均绝对误差（MAE）为 0.6863**。

### [SteadyStrike · 实时生物反馈系统](projects/steadystrike.zh-CN.md)

我开发了一款 Unity 游戏，根据腕带采集的皮肤电信号和皮肤温度，实时调整画面、声音和节奏。35 名玩家体验了三种模式，其中 **27 人最喜欢带教练提示的生物反馈模式**，28 人认为这种模式最能提供支持。

## [论文与研究分工](projects/affective-computing.zh-CN.md)

| 项目 | 我完成的工作 | 论文与代码 |
| --- | --- | --- |
| Phy-FusionNet | 参与模型设计，实现记忆、频率感知注意力和多模态融合模块。 | [IEEE TAFFC](https://doi.org/10.1109/TAFFC.2025.3609046) · [代码](https://github.com/AffectiveComputingXJTLU/Phy-FusionNet) |
| 多语言情绪分类 | 用 LoRA 微调 XLM-RoBERTa，实现注意力池化，开展消融实验和错误分析。 | [IEEE ICAIE](https://doi.org/10.1109/ICAIE64856.2025.11158599) |
| EmoMA-Net | 实现卷积、注意力和 LSTM 模块，在 WESAD 数据集上评估情绪识别效果。 | [ACM ICBDE](https://doi.org/10.1145/3704289.3704303) · [代码](https://github.com/XJTLUSURF20240123/EmoMA-Net) |

## 工程与算法

- **[BizTrack](https://github.com/OrigamiW/biztrack-contributions/blob/main/README.zh-CN.md)** · 团队合并了我提交的 4 个 PR。我修复了旧订单关联错误商品的问题，让销量随订单变化自动重算，并支持用键盘排序和操作侧栏。
- **[格筛算法](https://github.com/OrigamiW/lattice-svp/blob/main/README.zh-CN.md)** · 我分析了 Python 和 C++ 实现的性能，并用强化学习选择下一步要处理的格基区块。在 50 维实验中，搜索步数减少了 17%，每轮耗时减少了 13%。
- **[读者资料模块](https://github.com/OrigamiW/reader-profile/blob/main/README.zh-CN.md)** · 我在 ReadQuest 团队中负责个人资料模块，开发了读者和管理员的资料页，并参与实现头像上传、资料编辑和密码修改的 Spring MVC 接口。
- **[统计计算](https://github.com/OrigamiW/stat605-portfolio/blob/main/README.zh-CN.md)** · 我用 R 匹配星系光谱，通过 HTCondor 并行搜索 2,459 个数据包。我还用 Slurm 分析了 22 年的航班起飞延误数据。
