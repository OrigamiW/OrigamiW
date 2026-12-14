# Yongrun Huang

I’m an M.S. student in Statistics (Statistics and Data Science option) at the University of Wisconsin–Madison. I study how machine learning can turn physiological signals into real-time feedback. My current interests include neural decoding and generative models for time series.

[LinkedIn](https://www.linkedin.com/in/yongrun-huang-39934744b/) · [ORCID](https://orcid.org/0009-0008-1325-4954) · [Simplified Chinese](https://github.com/OrigamiW/OrigamiW/blob/main/README.zh-CN.md)

## Selected projects

### [Biomedical AI at Fudan University](https://github.com/OrigamiW/OrigamiW/blob/main/projects/fudan.md)

As an AI engineering intern, I led development of a prototype that ranked genetic variants with Evo2 and XGBoost and linked candidates to published evidence. In an internal review of one retrospective case, it ranked **3 of 6 predefined key mutations** as high priority.

### [DOSE-I · ICASSP 2027 Grand Challenge](https://github.com/OrigamiW/OrigamiW/blob/main/projects/dose-i.md)

I built a two-stage model to forecast patient responsiveness about a minute ahead. I used conditional flow matching to generate future signal trajectories from 30 seconds of processed EEG and nine dosing features. A bidirectional GRU (BiGRU) used these trajectories to predict the patient’s score on the five-point MOAA/S scale and the direction of change.

In two follow-up submissions, I added pharmacokinetic features, path signatures and information from raw EEG and pulse waveforms. I evaluated these changes with repeated five-fold cross-validation. My first submission scored best on the final test set, with a **recording-balanced MAE of 0.6863**.

### [SteadyStrike · Real-time biofeedback](https://github.com/OrigamiW/OrigamiW/blob/main/projects/steadystrike.md)

I built a Unity game that adjusts its sound, visuals and pacing in response to wrist sensor signals. Each of 35 participants tried three forms of support. **27 preferred biofeedback with brief coaching**, and 28 rated it the most supportive.

## [Publications and research contributions](https://github.com/OrigamiW/OrigamiW/blob/main/projects/affective-computing.md)

| Project | My work | Paper and code |
| --- | --- | --- |
| Phy-FusionNet | Implemented the memory, frequency-aware attention and multimodal fusion modules for physiological signals. | [IEEE TAFFC](https://doi.org/10.1109/TAFFC.2025.3609046) · [Code](https://github.com/AffectiveComputingXJTLU/Phy-FusionNet) |
| Multilingual emotion classification | Adapted XLM-RoBERTa with LoRA and evaluated attention pooling. | [IEEE ICAIE](https://doi.org/10.1109/ICAIE64856.2025.11158599) |
| EmoMA-Net | Implemented and evaluated a convolutional and recurrent model for wearable sensor data. | [ACM ICBDE](https://doi.org/10.1145/3704289.3704303) · [Code](https://github.com/XJTLUSURF20240123/EmoMA-Net) |

## Engineering and algorithms

- **[BizTrack](https://github.com/OrigamiW/biztrack-contributions)** · I improved product matching, sales totals and keyboard navigation in a team inventory app. The standalone ledger demonstrates the changes from my four merged pull requests.
- **[Lattice sieving](https://github.com/OrigamiW/lattice-svp)** · I profiled Python and C++ code and tested a reinforcement learning approach. In 50-dimensional experiments, the learned policy reduced search steps by 17% and runtime per round by 13%.
- **[Reader Profile](https://github.com/OrigamiW/reader-profile)** · I co-developed the user profile module for Online Reading Tracker. The standalone Spring Boot demo reimplements profile editing with a live preview and separate browser sessions.
- **[Statistical computing](https://github.com/OrigamiW/stat605-portfolio)** · I matched galaxy spectra in R, distributed a search across 2,459 archives with HTCondor and used Slurm to analyze 22 years of flight delays.
