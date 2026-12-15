# 05 · How ForLimbs uses the iQOO 16

Specifications as announced at the iQOO 16 China launch (29 September 2026). Confirmed for India so far: Snapdragon 8 Elite Extreme Gen 6 with the Q4 gaming chip, the 2K 165 Hz display, and OriginOS 7. India launch: 7 January 2027.

## Feature by feature

| iQOO 16 feature | ForLimbs use | Why it matters |
|---|---|---|
| **Snapdragon 8 Elite Extreme Gen 6** (2 nm) | Hand tracking on the AI engine (about 0.33 ms detector + under 0.5 ms landmarks of model time, Qualcomm AI Hub); intent model; speech; FunctionGemma; Gemma 4 E2B on the GPU | Everything runs at once, every frame, without a server |
| **Up to 16 GB LPDDR5X RAM** | All models stay loaded for the whole session (Gemma 4 E2B alone is a 2.58 GB file) | No loading pause in the middle of an exercise |
| **6.85" 2K LTPO AMOLED, 165 Hz** | Stereo view split between two eyes; the virtual hand redrawn up to 165 times a second | Sharp image when magnified by headset lenses; less delay between trying and seeing |
| **500 Hz gyroscope** | Re-projects the passthrough image between camera frames; detects leaning instead of trying; tremor measurement in the stroke check-up | Steadier view, less discomfort, honest exercise data |
| **50 MP ultra-wide camera** | Passthrough view of the arm and the space where the hand appears; band-marker tracking | Arm and hand space in one frame at arm's length |
| **50 MP periscope (3x)** | Optional: reading a prosthetist's printed plan or QR code from a distance | Quick set-up |
| **5,000 Hz touch sampling** | Finger-tapping test (taps per 10 s, timing evenness) for stroke users | Precise timing for a clinical-style measure |
| **X+Z dual-axis linear motor** | Haptic "rep done", "rest" and "stop" patterns | The user's eyes are in the headset |
| **8,400 mAh battery** | Long sessions; a clinic can run patients back to back | Rehab is daily and repetitive |
| **8,500 mm² vapour chamber** | Sustained AI and graphics load on the face without heat build-up | Comfort and stable frame rate |
| **Bluetooth LE** | Link to the muscle band | The IoT half of the product |

## HackTracker: what we will report

| Metric | How we report it |
|---|---|
| Frame rate | Mean and 1% low of the stereo renderer during a 10-minute session |
| Heat | Device temperature at start and end of the session |
| Battery | % used per 20-minute session |
| Memory | Peak with all models loaded |
| CPU / GPU load | Mean during intent mode with the coach active |
| Phone features used | Camera, gyroscope, AI engine, GPU, Bluetooth, microphone, speaker, haptics, touch |
| AI agent steps | Every FunctionGemma action with its trigger phrase and the session rule that accepted or ignored it |
| Our own numbers | Intent-to-movement delay; camera-to-screen delay; calibration time; signal-clarity score |

## Why a flagship is needed

Holding a high frame rate in a stereo headset view while a 2B-parameter language model, speech recognition, hand tracking and a muscle-signal model run beside it is a flagship-class load, sustained for 20 minutes on someone's face. That combination of AI engine, memory, display, sensors, battery and cooling is what this build is designed around.

## Sources

- [iQOO 16 China launch specifications](https://www.phonebunch.com/news/iqoo-16-launch-price-specifications-cn_9747.html)
- [iQOO 16 India launch](https://www.gizbot.com/mobile/news/iqoo-announces-launch-date-for-iqoo-16-and-iqoo-16s-in-india-what-to-expect-130143.html), [India chipset confirmation](https://www.gizbot.com/mobile/news/iqoo-16-dual-chip-setup-confirmed-for-india-snapdragon-8-elite-extreme-gen-6-q4-gaming-chip-130023.html)
- [500 Hz gyroscope claim](https://gadgets.beebom.com/news/iqoo-16-launched-in-china-key-specs-pricing-availability)
- [Qualcomm AI Hub hand detection timings](https://huggingface.co/qualcomm/MediaPipe-Hand-Detection)
- [Hackathon rules and HackTracker](https://iqoobuilderscup.reskilll.com/)
