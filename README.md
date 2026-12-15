<p align="center">
  <img src="brand/forlimbs-mark.svg" width="96" alt="ForLimbs logo" />
</p>

<h1 align="center">ForLimbs</h1>

<p align="center"><b>Virtual limb therapy on a phone. AR/XR + an IoT muscle band + on-device AI.</b><br/>
Built for the iQOO 16 · iQOO Builders Cup, India Edition · Open Innovation track</p>

<!--
  EMBED THE VIDEO HERE (one-time step on github.com):
  1. Open README.md on github.com and click the pencil icon (Edit).
  2. Drag media/ForLimbs-video-github.mp4 (8.6 MB) from your computer onto the empty line below this comment.
  3. Wait until GitHub replaces the "Uploading…" text with a link that starts with https://github.com/user-attachments/assets/
  4. Commit. GitHub shows that link as a video player at the top of the README.
-->



<p align="center">
  <a href="media/ForLimbs-video.mp4"><img src="media/teaser.gif" alt="ForLimbs: particles form a virtual hand at the end of his arm. His hand, back in view." width="100%" /></a>
</p>

<p align="center">
  <a href="media/ForLimbs-video.mp4"><b>▶ Watch the full 3-minute concept video</b></a>
  <!-- After uploading to YouTube, add: · <a href="YOUR-YOUTUBE-LINK">YouTube</a> -->
</p>

---

## In one paragraph

Someone who loses a hand still feels it, often as a clenched, burning fist that will not open (phantom limb pain). For months they wait for a prosthesis with no training, and the forearm muscles that will one day control it go quiet. ForLimbs turns a phone into the therapy that today needs a specialist clinic. The phone sits in a headset and shows the person a hand at the end of their arm. A small muscle band on the forearm reads the electrical signal of *trying* to move, a model on the phone turns that signal into intent, and the virtual hand opens or closes. A fine-tuned small language model runs the session by voice in the person's language, and a second one writes a weekly report for their therapist. Everything runs on the iQOO 16. Nothing goes to the cloud.

## Project status

| Part | Status |
|---|---|
| Concept, research and system design | Done (this repository) |
| Concept video, logo and brand | Done (`media/`, `brand/`) |
| Android app, band firmware, model fine-tunes | Planned for the prototype round (16–20 Dec 2026), see the [prototype plan](docs/08-prototype-plan-and-roadmap.md) |

The video shows how the product is meant to work. The people, the report and the progress bars in it are illustrative.

---

## Contents

1. [The problem](#the-problem)
2. [What ForLimbs does](#what-forlimbs-does)
3. [How it works](#how-it-works)
4. [System design](#system-design)
5. [On-device AI and fine-tuning](#on-device-ai-and-fine-tuning)
6. [Why the iQOO 16](#why-the-iqoo-16)
7. [How it compares](#how-it-compares)
8. [Evidence](#evidence)
9. [Impact](#impact)
10. [Roadmap](#roadmap)
11. [Repository layout](#repository-layout)
12. [Documentation](#documentation)
13. [References](#references)

---

## The problem

| | |
|---|---|
| People worldwide living with a limb amputation after injury | **57.7 million** [1] |
| Amputees who feel pain in a limb that is no longer there | **64%** (pooled, 39 studies) [2] |
| Adults who stop using an upper-limb prosthesis | **26%** body-powered, **23%** electric [3] |
| Typical wait from amputation to a first prosthesis, with no training | **about 6 months** (international) [4] |
| People with a disability in India | **26.8 million**, about one in five with a movement disability, **69%** rural [5] |

What an amputee faces today:

- **Pain in a hand that is not there.** Burning, stabbing, a fist that will not unclench.
- **Months of waiting with no training.** The muscles that will drive a myoelectric prosthesis get no practice.
- **A prosthesis that is hard to control.** It needs clean, separate "open" and "close" signals from the forearm. Many people give up.
- **Therapy out of reach.** Mirror therapy needs a healthy opposite hand and a therapist. Systems that read muscle signals and drive a virtual limb exist, but as clinic equipment. Most people in India live far from such a clinic.
- **Nobody measures progress** between clinic visits.

## What ForLimbs does

One engine drives a virtual hand in three ways:

| Mode | How the hand moves | Who it serves |
|---|---|---|
| **Intent** | The band reads the muscle signal of trying to open or close; the phone classifies it; the hand moves | Amputees, including those who have lost both hands; stroke survivors with no visible movement |
| **Mirror** | The camera tracks the healthy hand and mirrors it onto the missing or weak side | One-sided amputees; stroke survivors |
| **Amplify** | The camera tracks a weak hand's small movement and shows it larger, with the boost reduced week by week | Stroke survivors with partial movement |

Around the engine:

- **Voice-run sessions** in Indian languages: "next", "stop", "my hand is burning" (pauses and logs pain).
- **Prosthesis readiness**: the band reads the same signals a myoelectric hand uses. The app scores how clean and separate the person's open and close signals are, and hands that score to the prosthetist.
- **Pain log** before and after every session.
- **Weekly report** for the therapist, written on the phone and shared only by the user.
- **Fully offline.** Works in airplane mode.

## How it works

```mermaid
flowchart LR
  subgraph Band["ForLimbs band (IoT)"]
    E["3-channel surface EMG<br/>1,000 samples/s"] --> MCU["ESP32-C6<br/>filter + pack"]
  end
  MCU -- "Bluetooth LE<br/>every 20 ms" --> SIG

  subgraph Phone["iQOO 16 · everything on-device"]
    SIG["Signal pipeline<br/>windows + features"] --> INT["Intent model<br/>rest / open / close / tired<br/>calibrated per person"]
    CAM["Ultra-wide camera<br/>passthrough"] --> HT["Hand tracking<br/>MediaPipe on the AI engine"]
    GYRO["500 Hz gyroscope"] --> REN
    INT --> RULES["Safety rules<br/>pain = stop, caps"]
    HT --> REN["Virtual-hand renderer<br/>stereo, 165 Hz"]
    RULES --> REN
    MIC["Microphone"] --> ASR["Speech-to-text<br/>Indian languages"] --> AG["Session agent<br/>FunctionGemma 270M (fine-tuned)"]
    AG --> RULES
    AG --> COACH["Coach + weekly report<br/>Gemma 4 E2B (fine-tuned)"] --> TTS["Voice output"]
    COACH --> DB[("Local encrypted store")]
  end
  REN --> HS["Headset view"]
```

### From the video

| | |
|---|---|
| ![First-person view: his hand, back in view](media/screens/01-pov-virtual-hand.jpg) | ![He only tries, the hand opens](media/screens/02-intent-hand-opens.jpg) |
| ![Muscle signal to movement, all on the phone](media/screens/03-data-path-offline.jpg) | ![Two fine-tuned Gemma models](media/screens/04-fine-tuned-models.jpg) |
| ![iQOO 16 hardware callouts](media/screens/05-iqoo16-hardware.jpg) | ![A child takes his prosthetic hand](media/screens/06-closing.jpg) |

A single "open" in the demo, step by step:

1. Ravi tries to open his missing hand. His forearm does not move.
2. The band's electrodes pick up the muscle activity, sampled 1,000 times a second, and stream it to the phone in 20 ms packets.
3. The phone cuts the stream into short overlapping windows, extracts features, and the intent model (calibrated to Ravi in a short session) says **OPEN**.
4. A short smoothing step stops a single noisy window from flipping the hand.
5. The renderer opens the virtual hand, placed at the end of his real arm in the camera view. The gyroscope keeps it steady as he moves his head.
6. A rep is counted, a chime plays, and the coach speaks in Hindi.

## System design

Full detail: [Architecture](docs/02-architecture.md) · [Muscle band](docs/03-muscle-band-iot.md) · [AI and fine-tuning](docs/04-ai-models-and-fine-tuning.md)

### Components

| Layer | Component | Technology (planned) |
|---|---|---|
| Band | Sensing | 3 surface-EMG channels with dry electrodes over the forearm extensors and flexors; analogue front-end per channel (for example Upside Down Labs BioAmp or MyoWare 2.0 class) |
| Band | Controller | ESP32-C6: 12-bit ADC at 1 kHz per channel, notch and band-pass filtering, packing, BLE |
| Band | Link | Bluetooth LE GATT notifications, 20 ms packets (protocol in the [band doc](docs/03-muscle-band-iot.md)) |
| Phone | Passthrough and rendering | CameraX (ultra-wide) → OpenGL ES stereo renderer with lens distortion; gyroscope-based reprojection between camera frames |
| Phone | Hand tracking | MediaPipe Hand Landmarker (Qualcomm AI Hub build on the AI engine) |
| Phone | Intent | Feature extractor + small encoder + per-person prototype head (LiteRT) |
| Phone | Language | FunctionGemma 270M session agent; Gemma 4 E2B coach and reporter (LiteRT-LM) |
| Phone | Speech | Indian-language speech-to-text (AI4Bharat IndicConformer) and voice output (AI4Bharat IndicF5); a small per-person command spotter |
| Phone | Data | Local encrypted database; report exported as a PDF the user chooses to share |

### Intent pipeline

| Step | Setting (starting point, tuned in the prototype) |
|---|---|
| Sampling | 3 channels × 1,000 Hz |
| Filtering | 50 Hz notch (Indian mains), 20–450 Hz band-pass |
| Windows | 150 ms, 50 ms hop |
| Features per channel | RMS, mean absolute value, waveform length, zero crossings, slope sign changes |
| Classes | rest, open, close, plus a fatigue flag from a falling median frequency |
| Personalisation | 30–60 s calibration: a few seconds each of rest, open and close; stored as class prototypes on a frozen encoder (no heavy on-device training) |
| Smoothing | Majority vote over the last 3 windows, with hysteresis |

Why per-person calibration: a 2026 benchmark found general muscle-signal models "degrade sharply on unseen subjects" [6], and a small 2026 stroke study raised accuracy from 0.69 to 0.78 with a few examples per person [7].

### Latency budget (targets to measure in the prototype)

| Stage | Target |
|---|---|
| Band packet interval | 20 ms |
| Bluetooth LE delivery | 10–30 ms |
| Signal window (hop) | 50 ms |
| Intent model | under 2 ms |
| Hand tracking (model time on this chip) | under 1 ms [8] |
| Render at 165 Hz | about 6 ms per frame |
| **Intent to visible hand movement** | **under 250 ms** |
| Camera to screen (passthrough) | measured and reported; published Android figures are about 80 ms [9] |

### Safety rules (outside every model)

- Pain reported, by voice or tap, means the session stops.
- Session length and rep counts have hard caps.
- No model can override a rule or give medical advice. The coach answers medical questions with "ask your therapist".
- Seated use only in headset mode, plus a tabletop mode without a headset.

## On-device AI and fine-tuning

| Model | Job | Size | Work we do |
|---|---|---|---|
| MediaPipe hand detector + landmarks | 21 points per hand, every frame | about 3.8M parameters | Used as is |
| Intent model | rest / open / close / tired | tiny | Trained by us; **calibrated per person on the phone** |
| **FunctionGemma 270M** | Speech → app actions | 288 MB (int8) [10] | **Fine-tuned (LoRA)** |
| **Gemma 4 E2B** (or Dhīr 2B) | Coach sentences + weekly report | 2.58 GB (LiteRT-LM) [11] | **Fine-tuned (LoRA)** |
| Command spotter | "next", "stop", "pain", "repeat" in the person's voice | about 128k parameters | **Few-shot, per person, on the phone** |
| Speech-to-text / voice | Indian languages | — | Used as is |

**Fine-tune 1: the session agent.** Google built FunctionGemma 270M for function calling and for fine-tuning; on its Mobile Actions benchmark, accuracy rose from 58% to 85% after fine-tuning [10]. We fine-tune it on a fixed action set:

```text
start_exercise(type, reps)     set_mode(intent | mirror | amplify)     set_boost(level)
log_pain(score, where)         pause_session()                          rest(seconds)
repeat_instruction()           end_session()                            flag_for_therapist(reason)
set_plan(exercise, reps_per_day, days)
```

"हाथ में जलन हो रही है" ("my hand is burning") becomes `log_pain(where="hand")` + `pause_session()`. The published model was evaluated in English; our data adds Hindi, Kannada, Tamil and mixed-language speech, and "no action" for anything outside the list.

**Fine-tune 2: the coach and reporter.** Gemma 4 E2B (Apache 2.0, text, image and audio input) is Google's phone-sized model; Google reports about 47–52 tokens/s on a current flagship [11]. We also test Dhīr 2B, an open Indian model covering English and 10 Indian languages [12], and keep whichever handles our demo languages better. Fine-tuning gives a steady tone, a fixed report format, a firm refusal on medical questions, and a much shorter prompt (faster and lighter on battery).

**Pipeline:** examples generated from the action list and session data, checked by hand (coaching set reviewed by a physiotherapist) → LoRA with Unsloth or Hugging Face TRL → merge → export to `.litertlm` → run with LiteRT-LM on Android. We report before-and-after numbers measured on the phone: correct-action rate, wrong-action rate, response time and battery per session.

Details: [AI models and fine-tuning](docs/04-ai-models-and-fine-tuning.md).

## Why the iQOO 16

| iQOO 16 feature | What ForLimbs uses it for |
|---|---|
| Snapdragon 8 Elite Extreme Gen 6 AI engine | Hand tracking in under 1 ms of model time [8], leaving room for the intent and language models |
| 16 GB RAM | Every model stays loaded: no pause mid-session |
| 6.85" 2K, 165 Hz display | Sharp stereo view and less delay between trying and seeing the hand move |
| 500 Hz gyroscope | Steadies the view between camera frames; catches leaning instead of trying; tremor measurement |
| 50 MP ultra-wide camera | Keeps the arm and the hand space in view at arm's length |
| 5,000 Hz touch sampling | Precise finger-tapping test for stroke users |
| X+Z dual-axis motor | Haptic "rep done" and "stop" when eyes are in the headset |
| 8,400 mAh battery + 8,500 mm² vapour chamber | Sessions on the face without heat build-up; a clinic can run patients all day |

Specifications as announced at the China launch (September 2026); chip and display confirmed for India. HackTracker will record frame rate, heat, battery, memory, phone features used and every agent step. More: [iQOO 16 usage](docs/05-iqoo16-hardware-usage.md).

## How it compares

| | Works without a healthy other hand | Reads the attempt to move | Measures progress | Home, offline | Indian languages |
|---|---|---|---|---|---|
| Mirror box | No | No | No | Yes | — |
| Phone mirror apps | No | No | No | Yes | Not found |
| Clinic muscle-driven system (Neuromotus) | Yes | Yes | Yes | Clinic-based | Not found |
| VR headset mirror therapy (research) | No | Mostly no | Some | Needs a dedicated headset | Not found |
| Robot mirror glove | No | No | Not found | Yes | — |
| **ForLimbs** | **Yes** | **Yes** | **Yes** | **Yes** | **Yes** |

"Not found" means we did not find it, not that it does not exist. More: [research and comparison](docs/06-research-and-evidence.md).

## Evidence

- **Muscle-driven virtual limb for phantom pain** (Ortiz-Catalan et al., *Lancet* 2016, 14 upper-limb amputees): pain fell 32–51%, still lower at six months; no control group [13].
- **International randomised trial** (Lendaro et al., *Pain* 2025, 81 amputees, 9 clinics): pain fell about 65% with muscle-driven control and about 68% with watching and imagining; no placebo group [14]. ForLimbs offers both modes.
- **Virtual and augmented reality for amputees** (meta-analysis, 2023): pain fell 2.3 points on a 10-point scale; mostly small studies [15].
- **Virtual reality after stroke** (Cochrane 2025, 190 trials): probably improves arm function when added to usual care [16].
- **Mirror therapy after stroke** (Cochrane 2018): moderate improvement in movement [17].

**What is not proven:** reviews limited to placebo-controlled trials have not confirmed mirror therapy for phantom pain, and evidence that virtual practice transfers to prosthesis skill is not yet firm. Nobody has tested this combination on a phone. ForLimbs is an access tool for therapies clinics already use, not a new treatment claim.

## Impact

- **Amputee:** daily practice during the months of waiting, a pain record, and trained muscles plus a signal score on fitting day.
- **Stroke survivor:** guided attempts at home, including with no visible movement (intent mode).
- **Therapist:** weekly numbers from patients they cannot see every day.
- **Health system:** one phone and one band in a district hospital, rehabilitation camp or prosthetics centre can serve many patients a day, with no data leaving the device.

## Roadmap

| When | Milestone |
|---|---|
| 16–20 Dec 2026 | Prototype on any Android phone: passthrough + hand tracking, band streaming, intent mode with calibration, voice agent, report ([plan](docs/08-prototype-plan-and-roadmap.md)) |
| 26–27 Dec 2026 | Finale build on the iQOO 16 with HackTracker metrics |
| Next | Pilot with a physiotherapy college; more languages; amplify mode for stroke; work with a certified stimulation partner |

Not a medical device. Any treatment claim would need clinical evidence and regulatory approval first.

## Repository layout

```text
ForLimbs/
├── README.md
├── brand/                      logo mark (SVG), logo card, app icon
├── media/
│   ├── ForLimbs-video.mp4      concept video (2:55, 1080p)
│   ├── ForLimbs-video-github.mp4  720p copy under 10 MB, for embedding in the README
│   ├── teaser.gif              autoplaying teaser at the top of the README
│   ├── hero.jpg                banner / video poster
│   ├── youtube-thumbnail-1280x720.jpg
│   └── screens/                stills from the video
├── docs/                       detailed documentation (below)
└── submission/                 iQOO idea-round text, YouTube title and description
```

Planned code folders for the prototype round: `app/` (Android, Kotlin), `firmware/` (ESP32-C6 band), `ml/` (training and export scripts).

## Documentation

| Doc | What's in it |
|---|---|
| [01 · Idea brief](docs/01-idea-brief.md) | One-page summary for judges |
| [02 · Architecture](docs/02-architecture.md) | Components, data flow, session state machine, latency |
| [03 · Muscle band (IoT)](docs/03-muscle-band-iot.md) | Hardware, firmware loop, BLE protocol, calibration |
| [04 · AI models and fine-tuning](docs/04-ai-models-and-fine-tuning.md) | Every model, datasets, fine-tuning, evaluation, deployment |
| [05 · iQOO 16 usage](docs/05-iqoo16-hardware-usage.md) | Feature-by-feature use and HackTracker metrics |
| [06 · Research and evidence](docs/06-research-and-evidence.md) | Scale, studies, comparison, full references |
| [07 · Safety, privacy and ethics](docs/07-safety-privacy-ethics.md) | Rules, data handling, portrayal, regulation |
| [08 · Prototype plan and roadmap](docs/08-prototype-plan-and-roadmap.md) | Five-day build, finale demo, risks |
| [09 · Video script](docs/09-video-script.md) | Narration and storyboard |

## About the video

The video was made entirely in code with [Remotion](https://www.remotion.dev/) (React + SVG). Every frame is drawn, with no stock footage. The narration uses the open Kokoro-82M voice model run locally, and the music and sound effects are synthesized. Fonts: Plus Jakarta Sans, Inter, JetBrains Mono, Hind. Ravi is an illustrative character.

## References

1. McDonald et al., [Global prevalence of traumatic non-fatal limb amputation](https://pubmed.ncbi.nlm.nih.gov/33274665/), 2021
2. Limakatso et al., [Prevalence of phantom limb pain: systematic review and meta-analysis](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0240431), 2020
3. Biddiss and Chau, [Upper-limb prosthesis use and abandonment](https://www.pubmed.gov/17979010/), 2007
4. [Virtual training for upper-limb prosthesis users: review](https://www.frontiersin.org/journals/bioengineering-and-biotechnology/articles/10.3389/fbioe.2023.1334771/full), 2024
5. Government of India, [Disabled Persons in India: A Statistical Profile](https://www.mospi.gov.in/sites/default/files/publication_reports/Disabled_persons_in_India_2016.pdf), 2016
6. [MyoBench: muscle-signal foundation models](https://arxiv.org/abs/2611.08199), 2026
7. [ReactEMG Stroke](https://roamlab.github.io/reactemg-stroke/), 2026
8. [Qualcomm AI Hub: MediaPipe hand detection](https://huggingface.co/qualcomm/MediaPipe-Hand-Detection)
9. [Glass-to-glass latency on Android](https://www.inovex.de/de/blog/the-glass-to-glass-latency-on-android/), 2024
10. Google, [FunctionGemma](https://blog.google/technology/developers/functiongemma/) and [model card](https://gemma.ai/models/functiongemma/model-card/)
11. Google, [Gemma 4 model card](https://gemma.ai/models/gemma-4/model-card/) and [Gemma 4 on LiteRT-LM](https://developers.google.com/edge/litert-lm/models/gemma-4)
12. ZenteiQ, [Dhīr 2B](https://arxiv.org/abs/2612.09052), 2026
13. Ortiz-Catalan et al., [Phantom motor execution for chronic phantom limb pain](https://research.chalmers.se/en/publication/246855), *Lancet*, 2016
14. Lendaro et al., [Phantom motor execution vs phantom motor imagery](https://research.chalmers.se/en/publication/542931), *Pain*, 2025
15. [X-reality for phantom limb management: meta-analysis](https://doaj.org/article/6aeee78093814d4a84427e75fc639051), 2023
16. Laver et al., [Virtual reality for stroke rehabilitation](https://www.cochrane.org/evidence/CD008349_virtual-reality-stroke-rehabilitation), Cochrane, 2025
17. Thieme et al., [Mirror therapy after stroke](https://pubmed.ncbi.nlm.nih.gov/29993119/), Cochrane, 2018

Full list: [docs/06-research-and-evidence.md](docs/06-research-and-evidence.md).

## Team

<!-- Add team member names, roles and links here. -->

## Licence

No licence has been chosen yet. Until one is added, all rights are reserved by the authors.
