[← Yongrun Huang](../README.md) · [Simplified Chinese](dose-i.zh-CN.md)

# DOSE-I · Forecasting patient responsiveness

[ICASSP 2027 Signal Processing Grand Challenge](https://safe-ai-research.github.io/DOSE-I-Challenge/)

I used EEG signals and dosing history to predict how a patient would respond to stimuli about a minute later. The model estimates a score from 1 to 5 on the MOAA/S scale and predicts whether responsiveness will rise, fall or stay the same.

## From EEG to a forecast

I built the model in two stages with PyTorch.

1. **Simulate future EEG signals.** The input included 30 seconds of processed EEG (pEEG), a mask for missing values and nine dosing features. I used conditional flow matching to generate several possible pEEG trajectories for the interval from 30 to 60 seconds after the prediction time. During training, I used optimal transport to pair noise samples with observed trajectories within each batch.
2. **Predict responsiveness.** I used a two-layer bidirectional GRU (BiGRU) to encode each simulated trajectory. The classifier combined that information with dosing features to predict the score. It also used past EEG to predict the direction of change. I averaged the probabilities across trajectories to make the final prediction.

## Three submissions

Mean absolute error (MAE) measures how far the predicted score is from the recorded score. Lower is better. The positive-dose and zero-dose groups each contributed half the final score, with equal weight for each recording within a group.

| Version | Model and changes | Test MAE |
| --- | --- | ---: |
| 1 | Conditional flow matching and a BiGRU, with dosing features in both stages | **0.6863** |
| 2 | Added four Eleveld pharmacokinetic features and path signatures of past signals, then combined predictions from ExtraTrees and the neural network | 0.6990 |
| 3 | Used raw EEG and pulse waveforms to adjust predictions and added a pulse template for zero-dose episodes | 0.6916 |

## What the validation results showed

I retrained all three models under the same protocol and ran five-fold cross-validation 46 times. **The second and third models had lower error than the first in every run. On the final test set, the first model had the lowest error.**

I think part of the explanation is that every run used the same 1,324 episodes from 169 recordings. I kept all episodes from a recording together when I assigned the folds.

Suppose the first model consistently predicts 4 for an episode with a true score of 5, and the third model gets it right. That same correction lowers the third model’s error in every run, regardless of which fold contains the episode. New recordings may have fewer cases like it.

When I compared the last two models on zero-dose episodes, I found that the third model sometimes raised the second model’s prediction to level 4 or 5.

- **Local validation.** In six runs grouped by recording ID or signal features, those changes accounted for **about 58%** of the drop in MAE from the second model to the third.
- **Final test.** The two models gave different scores for 21 of 400 episodes. **Only one** involved such an increase, from 4 to 5.
