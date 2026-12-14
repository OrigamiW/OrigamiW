[← 返回个人主页](../README.zh-CN.md) · [English](affective-computing.md)

# 从生理信号和文本中识别情绪

**研究助理 · 西交利物浦大学计算机系 · 2024 年 5 月至 2025 年 10 月**

我参与了三项情绪识别研究。两项使用可穿戴设备采集的生理信号，另一项使用多种语言的文本。

## Phy-FusionNet

我参与设计了 Phy-FusionNet，负责记忆、频率感知注意力和多模态融合三个模块。模型保留最近几段信号的特征，结合当前信号判断情绪。我还用傅里叶特征识别信号中反复出现的变化。

团队在 5 个公开数据集上评估了模型。在 WESAD 三分类任务中，模型的准确率为 **99.1%**，在 PPB-Emo 七分类任务中为 **98.7%**。

[IEEE Transactions on Affective Computing · 2026](https://doi.org/10.1109/TAFFC.2025.3609046) · [模型与训练代码](https://github.com/AffectiveComputingXJTLU/Phy-FusionNet)

## 多语言情绪分类

我用 LoRA 微调 XLM-RoBERTa，实现了多头自注意力和注意力池化，让模型关注句子中表达情绪的词语。我还通过消融实验评估各模块的作用，并分析了模型分错的样本。

[IEEE ICAIE · 2025](https://doi.org/10.1109/ICAIE64856.2025.11158599)

## EmoMA-Net

我实现了三个核心模块，并在 WESAD 数据集上评估模型。卷积层提取短时间内的信号特征，注意力模块为重要特征分配更高的权重，长短期记忆网络（LSTM）跟踪这些特征随时间的变化。

[ACM ICBDE · 2024](https://doi.org/10.1145/3704289.3704303) · [模型与评估代码](https://github.com/XJTLUSURF20240123/EmoMA-Net)
