[← Yongrun Huang](../README.md) · [Simplified Chinese](affective-computing.zh-CN.md)

# Emotion recognition across physiological signals and text

**Research assistant · Department of Computing, Xi’an Jiaotong–Liverpool University · May 2024–October 2025**

I worked on three studies of how models use context to recognize emotion. With wearable sensors, the challenge was to combine signals with different rhythms. With text, it was to identify which parts of a sentence carry an emotional cue.

## Phy-FusionNet

I co-designed the model and implemented its memory, frequency-aware attention and multimodal fusion modules. A first-in, first-out memory retained context from earlier windows. Fourier features helped the model capture recurring patterns in the signals.

Our team evaluated the model on five public datasets. The paper reports **99.1% accuracy on the three-class WESAD task** and **98.7% on the seven-class PPB-Emo task**.

[IEEE Transactions on Affective Computing · 2026](https://doi.org/10.1109/TAFFC.2025.3609046) · [Model and training code](https://github.com/AffectiveComputingXJTLU/Phy-FusionNet)

## EmoMA-Net

I implemented core model components and ran experiments on WESAD. Convolutions extracted local patterns, an attention module weighted features and an LSTM tracked how the signals evolved over time.

[ACM ICBDE · 2024](https://doi.org/10.1145/3704289.3704303) · [Model and evaluation code](https://github.com/XJTLUSURF20240123/EmoMA-Net)

## Multilingual emotion classification

I adapted XLM-RoBERTa with LoRA and implemented multi-head self-attention and attention pooling. I ran ablation experiments and examined classification errors to study how these components affected emotion recognition across languages.

[IEEE ICAIE · 2025](https://doi.org/10.1109/ICAIE64856.2025.11158599)
