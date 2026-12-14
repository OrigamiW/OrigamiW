[← Yongrun Huang](../README.md) · [Simplified Chinese](steadystrike.zh-CN.md)

# SteadyStrike

**Undergraduate thesis · Xi’an Jiaotong–Liverpool University · 2025–2026**

I built a Unity game that adjusts its visuals, sound and pacing in response to the player’s physiological signals. I wanted to know whether players would also welcome brief coaching prompts as they played.

## From a wrist sensor to a change on screen

An EmotiBit wristband streamed measurements of electrodermal activity and skin temperature to Python. Two random forests used the last eight seconds of data to estimate arousal (how calm or excited the player felt) and valence (how positive or negative they felt).

The models produced estimates up to four times a second. I scaled and smoothed the estimates using each player’s recent readings, then sent control signals to Unity over UDP at 20 Hz. The game used them to adjust lighting, field of view, sound and pacing.

## What players experienced

Each of the 35 players tried all three modes on the same 90-second task, for a total of 105 rounds. Players filled out a questionnaire after each round. I also conducted brief interviews.

| Mode | How the game responded |
| --- | --- |
| Fixed | The game kept its support settings constant. |
| Biofeedback | The game adjusted visuals, sound and pacing to the player’s signals. |
| Biofeedback + coaching | The game also offered brief prompts based on changes in the player’s state. |

I reviewed all 105 game logs. The game delivered prompts in 33 of the 35 rounds with coaching enabled.

## What players chose

![27 of 35 preferred biofeedback plus coaching overall and 28 of 35 rated it most supportive.](../assets/steadystrike-results.svg)
