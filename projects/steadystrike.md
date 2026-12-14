[← Yongrun Huang](../README.md) · [Simplified Chinese](steadystrike.zh-CN.md)

# SteadyStrike

**Undergraduate thesis · Xi’an Jiaotong–Liverpool University · 2025–2026**

When a task gets stressful, would players prefer the game to adjust quietly or give them a brief prompt as well? I built a Unity game that could do both and ran a study with 35 participants.

## From a wrist sensor to a change on screen

A wrist-worn EmotiBit streamed electrodermal activity and skin temperature to Python. Every quarter second, a random forest estimated arousal and valence from the previous eight seconds of signals. The Python process sent session-relative control values to Unity over UDP at 20 Hz.

Unity used those values to adjust visuals, sound and pacing. In the coaching condition, a change in the player’s estimated state could also trigger a short prompt.

## What players experienced

Each participant completed the same 90-second task under all three conditions. I collected a questionnaire after each round and conducted brief interviews.

| Condition | Support during the task |
| --- | --- |
| Fixed | The game used the same support settings throughout the round. |
| Biofeedback | The game adapted visuals, audio and pacing to the player’s signals. |
| Biofeedback + coaching | The game also provided brief prompts when the player’s state met the trigger criteria. |

## What players chose

![27 of 35 preferred biofeedback plus coaching overall and 28 of 35 rated it most supportive.](../assets/steadystrike-results.svg)

I checked all 105 Unity logs against the assigned conditions. **Two of the 35 coaching rounds recorded no prompts.** The preference counts describe the coaching condition as a whole, including rounds in which players may have received only the adaptive cues.
