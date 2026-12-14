[← Yongrun Huang](../README.md) · [Simplified Chinese](affective-computing.zh-CN.md)

# Recognizing emotion from physiological signals and text

**Research assistant · Department of Computing, Xi’an Jiaotong–Liverpool University · May 2024–October 2025**

I worked on three studies of emotion recognition. Two used physiological signals from wearable sensors. The third explored how people express emotion in text across languages.

## Phy-FusionNet

I co-designed Phy-FusionNet and implemented its memory, frequency-aware attention and multimodal fusion modules. The model combines features from recent signal windows with the current readings. I used Fourier features to capture recurring patterns in the signals.

Our team evaluated the model on five public datasets. It reached **99.1% accuracy** on the three-class WESAD task and **98.7%** on the seven-class PPB-Emo task.

[IEEE Transactions on Affective Computing · 2026](https://doi.org/10.1109/TAFFC.2025.3609046) · [Model and training code](https://github.com/AffectiveComputingXJTLU/Phy-FusionNet)

## Multilingual emotion classification

I fine-tuned XLM-RoBERTa with LoRA and implemented multi-head self-attention and attention pooling to help the model identify words that convey emotion. I ran ablation studies to measure each component’s contribution and examined examples the model misclassified.

[IEEE ICAIE · 2025](https://doi.org/10.1109/ICAIE64856.2025.11158599)

## EmoMA-Net

I implemented three core components and evaluated the model on WESAD. Convolutions captured short-term signal patterns, attention gave more weight to relevant features, and an LSTM tracked how those features changed over time.

[ACM ICBDE · 2024](https://doi.org/10.1145/3704289.3704303) · [Model and evaluation code](https://github.com/XJTLUSURF20240123/EmoMA-Net)
