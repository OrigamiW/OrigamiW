[← 返回个人主页](../README.zh-CN.md) · [English](affective-computing.md)

# 基于生理信号与文本的情绪识别

**研究助理 · 西交利物浦大学计算机系 · 2024 年 5 月至 2025 年 10 月**

我参与了三项研究，探索模型如何利用上下文识别情绪。处理可穿戴设备采集的数据时，难点在于融合变化节律不同的生理信号。处理文本时，模型需要识别句子中哪些词语传达了情绪。

## Phy-FusionNet

我参与设计了模型，并实现了记忆、频率感知注意力和多模态融合模块。模型通过先进先出的记忆队列保留先前时间窗口的上下文，借助傅里叶特征捕捉信号中反复出现的模式。

团队在五个公开数据集上评估了模型。论文报告的准确率在 **WESAD 三分类任务上为 99.1%**，在 **PPB-Emo 七分类任务上为 98.7%**。

[IEEE Transactions on Affective Computing · 2026](https://doi.org/10.1109/TAFFC.2025.3609046) · [模型与训练代码](https://github.com/AffectiveComputingXJTLU/Phy-FusionNet)

## EmoMA-Net

我实现了模型的核心模块，并在 WESAD 数据集上开展实验。卷积层提取局部模式，注意力模块为特征分配权重，长短期记忆网络（LSTM）跟踪信号随时间的变化。

[ACM ICBDE · 2024](https://doi.org/10.1145/3704289.3704303) · [模型与评估代码](https://github.com/XJTLUSURF20240123/EmoMA-Net)

## 多语言情绪分类

我用 LoRA 微调 XLM-RoBERTa，实现了多头自注意力和注意力池化。通过消融实验和分类错误分析，我考察了这些模块对不同语言情绪识别效果的影响。

[IEEE ICAIE · 2025](https://doi.org/10.1109/ICAIE64856.2025.11158599)
