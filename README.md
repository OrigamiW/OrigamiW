# Yongrun Huang

I’m an M.S. student in Statistics at the University of Wisconsin–Madison. I study how machine learning can turn physiological signals into real-time feedback. My current interests include neural decoding and generative models for time series.

[LinkedIn](https://www.linkedin.com/in/yongrun-huang-39934744b/) · [ORCID](https://orcid.org/0009-0008-1325-4954) · [中文](https://github.com/OrigamiW/OrigamiW/blob/main/README.zh-CN.md)

## Selected projects

### [Biomedical AI at Fudan University](https://github.com/OrigamiW/OrigamiW/blob/main/projects/fudan.md)

As an AI engineering intern, I led development of a prototype that ranked genetic variants with Evo2 and XGBoost and linked candidates to published evidence. In an internal review of one retrospective case, it ranked **3 of 6 predefined key mutations** as high priority.

### [SteadyStrike · Real-time biofeedback](https://github.com/OrigamiW/OrigamiW/blob/main/projects/steadystrike.md)

I built a Unity game that adjusts its sound, visuals and pacing in response to wrist sensor signals. Each of 35 participants tried three forms of support. **27 preferred biofeedback with brief coaching**, and 28 rated it the most supportive.

### [Flow matching on Two Moons and MNIST](https://github.com/OrigamiW/flow-matching)

How does the choice of training pairs affect what a generative model learns? I tested random pairing, Hungarian assignment and Sinkhorn sampling. On Two Moons, optimal transport reduced the mean squared distance between paired points by **84.9%**.

[![Gaussian noise, generated samples from two pairing methods, and the Two Moons target distribution](https://raw.githubusercontent.com/OrigamiW/flow-matching/main/results/two_moons.png)](https://github.com/OrigamiW/flow-matching#two-moons)

## [Publications and research contributions](https://github.com/OrigamiW/OrigamiW/blob/main/projects/affective-computing.md)

| Project | My work | Paper and code |
| --- | --- | --- |
| Phy-FusionNet | Implemented the memory, frequency-aware attention and multimodal fusion modules for physiological signals. | [IEEE TAFFC](https://doi.org/10.1109/TAFFC.2025.3609046) · [Code](https://github.com/AffectiveComputingXJTLU/Phy-FusionNet) |
| Multilingual emotion classification | Adapted XLM-RoBERTa with LoRA and evaluated attention pooling. | [IEEE ICAIE](https://doi.org/10.1109/ICAIE64856.2025.11158599) |
| EmoMA-Net | Implemented and evaluated a convolutional and recurrent model for wearable sensor data. | [ACM ICBDE](https://doi.org/10.1145/3704289.3704303) · [Code](https://github.com/XJTLUSURF20240123/EmoMA-Net) |

## Engineering and algorithms

- **DOSE-I · Processed EEG** · I evaluated time-series models on a five-level prediction task and analyzed which response levels the models confused most often.
- **[BizTrack](https://github.com/OrigamiW/biztrack)** · I linked orders to products, corrected dashboard totals and added keyboard controls and regression tests to a team inventory app.
- **Lattice sieving** · I profiled Python and C++ code and tested a reinforcement learning approach. In 50-dimensional experiments, the learned policy reduced search steps by 17% and runtime per round by 13%.
- **Online Reading Tracker** · A Spring Boot and MySQL project with JWT authentication, access controls and activity logging.
