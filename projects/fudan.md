[← Yongrun Huang](../README.md) · [Simplified Chinese](fudan.zh-CN.md)

# Prioritizing genetic variants for research review

**AI Engineer Intern · Institute of Engineering and Applied Technology, Fudan University** · July–October 2025

I led the development of a research prototype that let reviewers see a genetic variant’s priority ranking alongside published evidence about the associated genes and drugs.

## What I built

| Research question | My work |
| --- | --- |
| Which variants should a researcher review first? | I built the data processing and ranking pipeline. It combined sequence features from Evo2 with an XGBoost model that ranked candidate variants. |
| What would it take to run the models on available GPUs? | I fine-tuned Evo2-1B and Evo2-7B with LoRA in PyTorch, measured GPU memory use and estimated compute requirements across training configurations. |
| What evidence is available for a candidate? | I connected a biomedical knowledge graph to a literature retrieval system. The prototype brought drug–gene relationships and supporting sources together for review. |

## Internal evaluation

I checked the ranked list against six key mutations defined in advance for one retrospective case. **Three of the six appeared among the high-priority candidates.**

The team used this result for exploratory research. The prototype had no clinical validation or role in medical decisions.
