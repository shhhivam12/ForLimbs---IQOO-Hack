# 04 · AI models and fine-tuning

Everything runs on the phone. No model call leaves the device.

## Models at a glance

| # | Model | Job | Runtime | Our work |
|---|---|---|---|---|
| 1 | MediaPipe hand detector + hand landmarks | Find hands; 21 points per hand, every frame | Qualcomm AI Hub build on the AI engine | Used as is |
| 2 | Intent model | Muscle signal → rest / open / close (+ fatigue flag) | LiteRT | Trained by us; per-person calibration on the phone |
| 3 | FunctionGemma 270M | Speech text → app actions | LiteRT-LM | LoRA fine-tune |
| 4 | Gemma 4 E2B (alternative: Dhīr 2B) | Coaching lines and weekly report in the user's language | LiteRT-LM (GPU) or Qualcomm build | LoRA fine-tune |
| 5 | Command spotter | "next", "stop", "pain", "repeat" in the user's own voice | LiteRT | Few-shot, per person, on the phone |
| 6 | Speech-to-text | Indian languages, offline | AI4Bharat IndicConformer (22 languages) | Used as is |
| 7 | Voice output | Indian languages, offline | AI4Bharat IndicF5 (11 languages) | Used as is |

Sizes and speeds from the publishers:
- MediaPipe models via Qualcomm AI Hub: about 0.33 ms (detector) and under 0.5 ms (landmarks) of model time on the Snapdragon 8 Elite Extreme Gen 6; about 3.8M parameters in total.
- FunctionGemma 270M: 288 MB at int8, about 550 MB peak memory on a recent flagship CPU; Mobile Actions accuracy 58% → 85% after fine-tuning (Google).
- Gemma 4 E2B: 2.58 GB LiteRT-LM file; about 47 tokens/s (CPU) and 52 tokens/s (GPU) decode on a current flagship (Google); Apache 2.0; text, image and audio input.
- Dhīr 2B: 2.03B parameters, English plus 10 Indian languages, Apache 2.0, 1.29 GB quantised (ZenteiQ, 2026).

## 1 · Intent model

- **Input:** 150 ms windows of 3-channel EMG, 50 ms hop.
- **Encoder:** hand-crafted features (RMS, mean absolute value, waveform length, zero crossings, slope sign changes), optionally concatenated with a small 1-D convolutional encoder pre-trained on open EMG data (licence permitting; several large open datasets are non-commercial).
- **Head:** class prototypes per person. Calibration stores the mean embedding of each class; inference picks the nearest prototype with a confidence margin. This needs no back-propagation on the phone, so calibration takes seconds.
- **Optional on-device update:** a linear last layer can be retrained on the phone with LiteRT's on-device training signatures if prototypes are not enough.
- **Evaluation:** per-person accuracy and transition accuracy (how quickly and cleanly it switches state), measured on team members first.

## 2 · Session agent: FunctionGemma 270M

**Action schema** (the only things the agent can do):

```json
[
  {"name": "start_exercise", "parameters": {"type": "open_close|grip_hold|pinch", "reps": "int"}},
  {"name": "set_mode", "parameters": {"mode": "intent|mirror|amplify"}},
  {"name": "set_boost", "parameters": {"level": "0-3"}},
  {"name": "log_pain", "parameters": {"score": "0-10 (optional)", "where": "text"}},
  {"name": "pause_session", "parameters": {}},
  {"name": "rest", "parameters": {"seconds": "int"}},
  {"name": "repeat_instruction", "parameters": {}},
  {"name": "end_session", "parameters": {}},
  {"name": "flag_for_therapist", "parameters": {"reason": "text"}},
  {"name": "set_plan", "parameters": {"exercise": "text", "reps_per_day": "int", "days": "int"}}
]
```

**Examples**

| Said | Output |
|---|---|
| "हाथ में जलन हो रही है" (my hand is burning) | `log_pain(where="hand")`, `pause_session()` |
| "ಮತ್ತೆ ಹೇಳಿ" (Kannada: say it again) | `repeat_instruction()` |
| "aaj bas, thak gaya" (enough today, I'm tired) | `end_session()` |
| "ten opens, twice a day, go easy on the wrist" (therapist) | `set_plan(exercise="open_close", reps_per_day=20, days=7)`, `flag_for_therapist(reason="go easy on the wrist")` |
| "what's the weather?" | no action |

**Data:** about 3,000–5,000 examples per language set, generated from the schema with a large model, then checked by hand. Includes Hindi, Kannada, Tamil, English and mixed-language (Hinglish) phrasing, slurred and short phrasings, and "no action" cases.

**Training:** LoRA (rank 8–16) with Unsloth or Hugging Face TRL on a single cloud GPU; merge the adapter into the base; export to `.litertlm` with `litert-torch export_hf`; run with LiteRT-LM on Android. LiteRT-LM loads merged models, not standalone adapters.

**Evaluation** (held-out set + live on the phone):
- exact-match action accuracy;
- **wrong-action rate** (the safety-critical number; target near zero for `end_session` and `set_plan`);
- no-action precision on out-of-scope speech;
- latency from end of speech to action;
- battery per 100 calls.

Every agent output is validated against the schema and the current session state before anything happens. Invalid output is ignored.

## 3 · Coach and reporter: Gemma 4 E2B

**Jobs:**
- One or two spoken sentences after a set, in the user's language, from the session numbers. Example: "बहुत बढ़िया, रवि! आज आपने 20 बार हाथ खोला।" (Well done, Ravi! You opened your hand 20 times today.)
- A one-page weekly report for the therapist in a fixed format: sessions, reps, signal clarity trend, pain log, flags, and the user's own words when they asked to flag something.
- Answers to "why am I doing this?" from the exercise notes.
- For medical questions: "Please ask your therapist." Nothing more.

**Data:** session-numbers-to-text pairs and report templates, generated and then reviewed by a physiotherapist; examples of declined medical questions.

**Why fine-tune instead of prompting:** a fixed tone and format, reliable refusals, and a much shorter prompt, so replies are faster and cheaper on battery. We report the before-and-after numbers.

**Model choice:** test Gemma 4 E2B and Dhīr 2B on the demo languages (Hindi, Kannada, Tamil) and keep the better one. Language lists differ between small models, so this is tested, not assumed.

## 4 · Per-person command spotter

Many stroke survivors and some amputees with head or facial injury have speech that general speech-to-text handles poorly. A tiny keyword model (about 128k parameters) learns "next", "stop", "pain" and "repeat" from five recordings each, on the phone. Published few-shot keyword spotting reaches about 82% accuracy from 10 examples (EdgeSpot, 2026). These four commands always work, even when full speech-to-text fails.

## Deployment summary

| Model | Placement | Loaded |
|---|---|---|
| Hand detector + landmarks | AI engine | Session start |
| Intent model | CPU / AI engine | Session start |
| Command spotter | CPU | Always during a session |
| Speech-to-text | CPU / GPU | Session start |
| FunctionGemma 270M | CPU | Session start |
| Gemma 4 E2B | GPU | Session start (16 GB RAM keeps it resident) |
| Voice output | CPU / GPU | Session start |

## Later (not in the hackathon build)

- 3D hand-shape models (WiLoR, Fast-HaMeR) for a more lifelike hand; desktop GPUs only today.
- Meta V-JEPA 2.1 (smallest version about 80M parameters) for scoring movement quality from video.
- Hand tracking tuned for stiff or clenched hands, where current trackers are less accurate (shown in a 2024 stroke study).

## Sources

- [FunctionGemma](https://blog.google/technology/developers/functiongemma/), [model card](https://gemma.ai/models/functiongemma/model-card/), [fine-tuning guide](https://ai.google.dev/gemma/docs/mobile-actions)
- [Gemma 4 model card](https://gemma.ai/models/gemma-4/model-card/), [Gemma 4 on LiteRT-LM](https://developers.google.com/edge/litert-lm/models/gemma-4), [LiteRT-LM on AI engines](https://developers.google.com/edge/litert/next/litert_lm_npu)
- [Qualcomm AI Hub Gemma 4 E2B](https://huggingface.co/qualcomm/Gemma-4-E2B-it), [Qualcomm AI Hub hand detection](https://huggingface.co/qualcomm/MediaPipe-Hand-Detection)
- [Unsloth: fine-tuning Gemma 4](https://unsloth.ai/docs/models/gemma-4/train)
- [Dhīr 2B](https://arxiv.org/abs/2612.09052)
- [AI4Bharat IndicConformer](https://huggingface.co/ai4bharat/indic-conformer-600m-multilingual), [IndicF5](https://huggingface.co/ai4bharat/IndicF5)
- [LiteRT on-device training](https://developers.google.com/edge/litert/models/ondevice_training)
- [MyoBench](https://arxiv.org/abs/2611.08199), [ReactEMG Stroke](https://roamlab.github.io/reactemg-stroke/), [EdgeSpot](https://arxiv.org/html/2601.16316)
- [MediaPipe hand tracking in stroke patients](https://pmc.ncbi.nlm.nih.gov/articles/PMC11274637/)
- [V-JEPA 2.1](https://arxiv.org/abs/2603.14482), [Fast-HaMeR](https://arxiv.org/abs/2603.16444)
