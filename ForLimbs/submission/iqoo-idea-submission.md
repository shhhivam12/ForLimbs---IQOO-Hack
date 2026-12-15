# iQOO Builders Cup: idea-round submission

Copy the parts the form asks for. Word counts are approximate.

## Project name

**ForLimbs**

## Tagline (under 15 words)

Virtual limb therapy on a phone: AR/XR, an IoT muscle band and on-device AI.

## Track

HealthTech

## One-line pitch (about 30 words)

ForLimbs turns the iQOO 16 into virtual-limb therapy for amputees: a muscle band reads the attempt to move, on-device AI turns it into intent, and a virtual hand opens in the headset.

## Short description (about 80 words)

57.7 million people live with limb loss after injury, and about two in three feel pain in the limb that is gone. They wait months for a prosthesis with no training. ForLimbs puts the iQOO 16 in a headset and shows the person a hand at the end of their arm. A muscle band reads the signal of *trying* to move, an on-device model turns it into intent, and the virtual hand opens. Fine-tuned Gemma models run the session by voice in Indian languages. Fully offline.

## Detailed idea (about 420 words)

**Problem.** 57.7 million people worldwide live with a limb amputation after an injury, and 64% feel pain in the limb that is no longer there (phantom limb pain), often a clenched, burning fist that will not open. People typically wait around six months for a first prosthesis with no training, so the forearm muscles that will control a myoelectric hand go quiet, and about one in four adults later stops using their prosthetic arm. Therapy that helps, such as mirror therapy or a virtual limb driven by muscle signals, exists as clinic equipment in a few cities. In India, 69% of people with a disability live in rural areas.

**Solution.** ForLimbs turns the iQOO 16 into that therapy at home.
- **Headset view:** the phone sits in a headset and shows the room through its camera, with a virtual hand drawn at the end of the person's arm.
- **Muscle band (IoT):** a small band on the forearm (3 EMG channels, 1,000 samples a second, Bluetooth LE) picks up the electrical signal of *trying* to open or close, even when nothing visibly moves.
- **Intent model:** a model on the phone, calibrated to each person in under a minute, classifies the signal as rest, open or close, and the virtual hand moves.
- **Mirror and amplify modes:** the camera mirrors a healthy hand, or enlarges a weak hand's small movements for stroke survivors.
- **Prosthesis readiness:** the app scores how clean and separate the person's open and close signals are, the same signals a myoelectric prosthesis needs, and shares the score with the prosthetist.

**AI on the phone, including fine-tuned models.**
- MediaPipe hand tracking runs on the Snapdragon AI engine in under a millisecond of model time.
- A **fine-tuned FunctionGemma 270M** turns speech in Hindi, Kannada, Tamil or English into app actions: "हाथ में जलन हो रही है" ("my hand is burning") logs the pain and pauses the session.
- A **fine-tuned Gemma 4 E2B** coaches in the person's language and writes a weekly report for the therapist.
- A per-person command spotter keeps "stop" and "pain" working even with slurred speech.
- Safety rules sit outside every model: pain means stop, and no model can override a rule.
- No internet, no cloud.

**Why the iQOO 16.**
- The Snapdragon 8 Elite Extreme Gen 6 and 16 GB RAM keep hand tracking, the intent model, speech and a 2B-parameter language model running together.
- The 165 Hz 2K display gives a smooth stereo view.
- The 500 Hz gyroscope steadies the view between camera frames.
- The 50 MP ultra-wide camera keeps the arm in view.
- The 8,400 mAh battery and vapour chamber carry 20-minute sessions on the face.

**Impact.**
- Amputees get daily practice and a pain record during the months of waiting, and arrive at their fitting with trained muscles.
- Stroke survivors with a weak hand use the same engine.
- Therapists get weekly numbers.
- One phone and one band can serve a district hospital or rehabilitation camp.

**Feasibility.**
- The build uses published, open parts: MediaPipe, LiteRT-LM, Gemma models, AI4Bharat speech, and open EMG hardware.
- There is a five-day prototype plan and a phone-only fallback (mirror mode).
- Concept video and full technical documentation: <add your GitHub link>.

## How it meets the judging criteria

| Criterion | Our answer |
|---|---|
| Innovation | A muscle-driven virtual hand on a phone, calibrated per person on the device, with fine-tuned small language models running the session by voice in Indian languages |
| Mobile relevance | The phone is the display, camera, motion sensor, AI computer and measuring instrument. Nothing runs in the cloud. |
| Feasibility | Built from published, open models and hardware; phone-only fallback; day-by-day plan |
| Real-world impact | Tens of millions of amputees worldwide, most far from rehabilitation; extends to stroke survivors |

## Links to paste

- Video: <YouTube link after upload>
- Repository: <GitHub link after upload>
