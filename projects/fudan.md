[← Yongrun Huang](../README.md) · [Simplified Chinese](fudan.zh-CN.md)

# Ranking genetic variants

**AI Engineer Intern · Institute of Engineering and Applied Technology, Fudan University** · July–October 2025

I led the development of a prototype that helps researchers decide which genetic variants to review first. The ranked list shows related genes, drugs and publications alongside the candidates.

## What I built

- **Variant ranking.** I built a data pipeline that extracts sequence features with Evo2 and ranks candidate variants with XGBoost.
- **Model fine-tuning.** I used LoRA in PyTorch to fine-tune the 1B and 7B versions of Evo2. I measured GPU memory use and estimated compute needs for each training configuration.
- **Literature search.** I connected a biomedical knowledge graph to the search system so researchers could trace drug–gene relationships back to the papers that reported them.

## Internal evaluation

I checked the rankings against six key mutations identified in advance for one retrospective case. The prototype flagged **three of the six** as high priority.
