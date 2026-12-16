# Yongrun Huang

I’m an M.S. student in Statistics (Statistics and Data Science option) at the University of Wisconsin–Madison. I study how machine learning can turn physiological signals into real-time feedback. My current interests include neural decoding and generative models for time series.

[LinkedIn](https://www.linkedin.com/in/yongrun-huang-39934744b/) · [ORCID](https://orcid.org/0009-0008-1325-4954) · [Simplified Chinese](https://github.com/OrigamiW/OrigamiW/blob/main/README.zh-CN.md)

## Selected projects

### [Biomedical AI at Fudan University](https://github.com/OrigamiW/OrigamiW/blob/main/projects/fudan.md)

As an AI engineering intern, I led the development of a prototype that ranks genetic variants with Evo2 and XGBoost. Researchers can review each candidate alongside related genes, drugs and publications. In one retrospective case, the prototype flagged **3 of 6 predefined key mutations** as high priority.

### [DOSE-I · ICASSP 2027 Grand Challenge](https://github.com/OrigamiW/OrigamiW/blob/main/projects/dose-i.md)

I built a two-stage model to predict how a patient would respond to stimuli about a minute later. Given 30 seconds of processed EEG and nine dosing features, a conditional flow matching model simulated future EEG signals. A bidirectional GRU (BiGRU) then predicted the patient’s response level and direction of change.

My first submission had the lowest error of the three on the final test set, with a **recording-balanced mean absolute error (MAE) of 0.6863**.

### [SteadyStrike · Real-time biofeedback](https://github.com/OrigamiW/OrigamiW/blob/main/projects/steadystrike.md)

I built a Unity game that adjusts its visuals, sound and pacing in response to signals from a wristband. Each of the 35 players tried three modes. **27 preferred biofeedback with brief coaching**, and 28 rated it the most supportive.

## [Publications and research contributions](https://github.com/OrigamiW/OrigamiW/blob/main/projects/affective-computing.md)

| Project | My work | Paper and code |
| --- | --- | --- |
| Phy-FusionNet | Co-designed the model and implemented its memory, frequency-aware attention and multimodal fusion modules. | [IEEE TAFFC](https://doi.org/10.1109/TAFFC.2025.3609046) · [Code](https://github.com/AffectiveComputingXJTLU/Phy-FusionNet) |
| Multilingual emotion classification | Fine-tuned XLM-RoBERTa with LoRA, implemented attention pooling and evaluated the model through ablation studies and error analysis. | [IEEE ICAIE](https://doi.org/10.1109/ICAIE64856.2025.11158599) |
| EmoMA-Net | Implemented convolution, attention and LSTM modules and evaluated emotion recognition on WESAD. | [ACM ICBDE](https://doi.org/10.1145/3704289.3704303) · [Code](https://github.com/XJTLUSURF20240123/EmoMA-Net) |

## Engineering and algorithms

- **[BizTrack](https://github.com/OrigamiW/biztrack-contributions)** · I built a standalone ledger to demonstrate the changes from my four merged pull requests in a team inventory app. It matches past orders to products, recalculates units sold and supports keyboard navigation.
- **[Lattice sieving](https://github.com/OrigamiW/lattice-svp)** · I profiled Python and C++ implementations and used reinforcement learning to choose which block of lattice basis vectors to reduce next. In 50 dimensions, search steps fell by 17% and runtime per round by 13%.
- **[Reader Profile](https://github.com/OrigamiW/reader-profile)** · I was responsible for user profiles in ReadQuest. I built the reader and administrator profile pages and worked on the Spring MVC endpoints for avatar uploads, profile edits and password changes.
- **[Statistical computing](https://github.com/OrigamiW/stat605-portfolio)** · I matched galaxy spectra in R and used HTCondor to search 2,459 archives in parallel. I also used Slurm to analyze 22 years of flight departure delays.
