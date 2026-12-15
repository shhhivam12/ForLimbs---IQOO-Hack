# 01 · Idea brief

**ForLimbs: virtual limb therapy on a phone.** AR/XR + an IoT muscle band + on-device AI, built for the iQOO 16.
Track: HealthTech (also fits Open Innovation).

## The problem

- 57.7 million people worldwide live with a limb amputation after an injury [1]. Most are in South and East Asia.
- About 64% feel pain in the limb that is gone (phantom limb pain) [2].
- About one in four adults stops using an upper-limb prosthesis [3].
- People typically wait around six months for a first prosthesis, with no training in between [4]. The forearm muscles that will one day drive a myoelectric hand get no practice.
- Therapy that helps (mirror therapy, a virtual limb driven by muscle signals) exists, but as clinic equipment in a few cities. In India, 69% of people with a disability live in rural areas [5].

## The user

**Primary:** an upper-limb amputee waiting for, or learning to use, a prosthesis. For example Ravi (illustrative), a farmer who lost his right hand to farm machinery.
**Also:** stroke survivors with a weak hand, through the same engine.
**Around them:** the physiotherapist or prosthetist who sets the plan and reads the weekly report, and the family member who helps put the band on.

## The solution

The phone goes into a headset and shows the room through its camera. At the end of the person's arm it draws a hand. A muscle band on the forearm reads the electrical signal of *trying* to open or close. A model on the phone turns that signal into intent, and the virtual hand moves. The person sees a hand respond to them, practises the exact signals a prosthesis will need, and logs pain before and after.

Three ways to drive the hand:
1. **Intent:** muscle signals from the band (works even with no visible movement, and for people who have lost both hands).
2. **Mirror:** the camera mirrors the healthy hand.
3. **Amplify:** the camera shows a weak hand's small movement larger (stroke).

Two fine-tuned small language models run on the phone:
- **FunctionGemma 270M** turns speech into app actions in Indian languages ("my hand is burning" → log pain, pause).
- **Gemma 4 E2B** coaches in the person's language and writes a weekly report for the therapist.

Everything runs offline on the iQOO 16.

## What is new

- A **muscle-driven virtual hand on a phone**, where until now this has been clinic equipment.
- **Calibration to each person on the device**, in under a minute.
- **Fine-tuned small language models** that run the session by voice in Indian languages, with safety rules no model can override.
- **The phone as the measuring instrument:** signal clarity, reps, pain, and for stroke users tremor and tapping.

## Why the iQOO 16

The demo needs a high-frame-rate stereo view, hand tracking every frame, a muscle model, speech and a 2B-parameter language model all running together, for 20 minutes on someone's face. That is what the Snapdragon 8 Elite Extreme Gen 6, 16 GB RAM, 165 Hz 2K display, 500 Hz gyroscope, large battery and vapour chamber are for. Detail: [05 · iQOO 16 usage](05-iqoo16-hardware-usage.md).

## Impact

- **Amputees:** practice and pain relief work at home during the months of waiting; a measurable head start on prosthesis control.
- **Therapists:** weekly numbers from patients they cannot see daily.
- **System:** one phone and band in a district hospital, rehabilitation camp or prosthetics centre can serve many people.

## Who would pay (no figures yet)

- Prosthetics and rehabilitation centres: a kit per therapist.
- Hospitals and government disability programmes: for camps and district hospitals.
- Prosthesis makers: pre-fitting training that lowers abandonment.

## Honest limits

- Evidence for this kind of therapy is promising but mixed for phantom pain (see [06](06-research-and-evidence.md)). ForLimbs offers both muscle-driven and mirror modes and measures each person's response.
- Not a medical device. It starts as a practice and measurement tool used with a therapist.

References: see [06 · Research and evidence](06-research-and-evidence.md).
