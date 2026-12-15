# 08 · Prototype plan and roadmap

## Hackathon timeline

| Date | Round | What we show |
|---|---|---|
| 9–15 Dec 2026 | Idea round | This concept, the video and this repository |
| 16–20 Dec 2026 | Prototype round (any Android phone) | Working app on a phone we own |
| 22 Dec 2026 | Top 15 announced | — |
| 26–27 Dec 2026 | 30-hour finale, Bengaluru, on the iQOO 16 | Full build with HackTracker metrics |

## Five-day prototype (16–20 Dec)

| Day | Build | Done when |
|---|---|---|
| 1 | Camera passthrough, stereo split view, MediaPipe hand tracking on both hands | Stable frame rate; camera-to-screen delay measured |
| 2 | Band (or off-the-shelf BLE EMG armband) streaming to the phone; ring buffer, windows, features | Live signal trace on screen with no dropped packets |
| 3 | Calibration flow and intent model; virtual hand rig anchored to the arm; mirror mode | Team members can open and close the virtual hand by trying |
| 4 | Speech-to-text, FunctionGemma fine-tune exported to LiteRT-LM and wired to the session engine; safety rules; pain pause | "My hand is burning" in Hindi pauses the session every time |
| 5 | Coach lines and weekly report (fine-tuned Gemma 4 E2B, or recorded lines as a fallback); report screen; team video; measured numbers | End-to-end demo in airplane mode |

Fallback order if time runs short: recorded coach lines instead of the coach model → mirror mode only on a phone without the band → tabletop mode without a headset.

## Finale demo (about 3 minutes)

1. Airplane mode on, shown to the judges.
2. A judge straps on the band and puts on the headset, one hand resting still.
3. Calibration in under a minute.
4. "Try to open your hand without moving it." The judge tenses the muscle and watches the virtual hand open.
5. "My hand is burning", said in Hindi: the session pauses and the pain is logged.
6. The weekly report appears, then HackTracker's frame rate, heat and battery.

## Metrics we will publish

- Intent accuracy and transition accuracy per person (team members).
- Intent-to-movement delay and camera-to-screen delay.
- FunctionGemma: correct-action and wrong-action rates before and after fine-tuning; latency.
- Battery and temperature over a 20-minute session.

## Risks

| Risk | Response |
|---|---|
| Camera delay causes discomfort | Seated, short sessions; tabletop mode; delay measured and reported |
| Band placement gives a noisy signal | Placement guide overlay; signal-quality check in calibration |
| Off-the-shelf EMG hardware not available in time | Use an 8-channel BLE armband or a single-channel board; the app supports 1–8 channels |
| Gemma 4 on Qualcomm's AI engine is not yet supported in LiteRT-LM | Run it on the GPU or with Qualcomm's build |
| Language coverage of small models | Test demo languages before choosing the base model |
| Hardware at the finale | Confirm the hardware rule with the organisers; the app also demos phone-only (mirror mode) |

## After the hackathon

1. Pilot with a physiotherapy college: usability, comfort and signal-clarity change over four weeks.
2. Prosthetist partnership: does a pre-fitting signal-clarity score predict early prosthesis control?
3. More languages; amplify mode for stroke; a lower-cost tabletop-only edition.
4. Electrical stimulation only with a certified partner.
5. Regulatory path before any treatment claim.
