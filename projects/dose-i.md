[← Yongrun Huang](../README.md) · [Simplified Chinese](dose-i.zh-CN.md)

# DOSE-I · Forecasting patient responsiveness

[ICASSP 2027 Signal Processing Grand Challenge](https://safe-ai-research.github.io/DOSE-I-Challenge/)

I used conditional flow matching to forecast how a patient’s brain signals might evolve over the next minute. A second model used these simulated trajectories to predict the patient’s level of responsiveness on the five-point MOAA/S scale and whether it would rise, fall or stay the same.

## From EEG to a forecast

I built the two stages in PyTorch. The generator took 30 seconds of processed EEG (pEEG), a mask for missing values and nine features describing the current dose and dosing history. During training, I used optimal transport to pair noise samples with future pEEG windows within each mini-batch.

At inference, the model generated multiple possible trajectories for the 30–60 second window after the reference time. A two-layer bidirectional GRU (BiGRU) encoded each trajectory. I averaged the predicted probabilities across trajectories to make one forecast per episode.

## Three submissions

| Submission | Model changes | Final test MAE |
| --- | --- | ---: |
| First | Conditional flow matching and a BiGRU, with dosing features at both stages | **0.6863** |
| Second | Added four Eleveld pharmacokinetic features and combined the neural predictions with ExtraTrees and path signatures of the signal history | 0.6990 |
| Third | Added a correction based on raw EEG and pulse waveforms, with a pulse template for zero-dose episodes | 0.6916 |

The primary score measures absolute error in the predicted MOAA/S level. Within each dose group, the organizers averaged errors first within each recording and then across recordings. Positive-dose and zero-dose groups each contributed half the score. Lower scores indicate smaller errors.

## What the validation results showed

I used five-fold cross-validation on 1,324 episodes from 169 recordings, keeping all episodes from a recording in the same fold. I repeated training across different splits and random seeds to see how consistently the added features helped.

Both extensions reduced error in local validation. On the hidden final test set, the third model reduced MAE by 0.0074 relative to the second but still scored 0.0053 above the first.
