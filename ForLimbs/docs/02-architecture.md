# 02 · Architecture

Status: design for the prototype round. Numbers marked "target" are to be measured on the device.

## Overview

```mermaid
flowchart TB
  subgraph Band["ForLimbs band"]
    EL["3 dry electrode pairs<br/>forearm extensors / flexors"] --> AFE["Analogue front-end ×3"]
    AFE --> ADC["ESP32-C6 ADC<br/>1 kHz per channel"]
    ADC --> FW["Firmware<br/>notch + band-pass, pack"]
    FW --> BLE["BLE GATT notify<br/>every 20 ms"]
  end

  subgraph App["Android app on the iQOO 16"]
    direction TB
    BLE --> RX["BLE receiver<br/>ring buffer, gap check"]
    RX --> FEAT["Feature extractor<br/>150 ms windows, 50 ms hop"]
    FEAT --> INTENT["Intent model<br/>encoder + per-person prototypes"]
    INTENT --> SMOOTH["Smoothing<br/>vote + hysteresis"]

    CAM["CameraX ultra-wide"] --> HAND["MediaPipe Hand Landmarker"]
    CAM --> PASS["Passthrough texture"]
    IMU["Gyroscope 500 Hz"] --> REPROJ["Reprojection"]

    SMOOTH --> SESSION["Session engine<br/>state machine + safety rules"]
    HAND --> SESSION
    MIC["Microphone"] --> KWS["Command spotter<br/>(per person)"] --> SESSION
    MIC --> ASR["Speech-to-text"] --> AGENT["FunctionGemma 270M<br/>session agent"] --> SESSION
    SESSION --> RENDER["Stereo renderer 165 Hz<br/>virtual hand, UI"]
    PASS --> RENDER
    REPROJ --> RENDER
    SESSION --> COACH["Gemma 4 E2B<br/>coach + report"] --> TTS["Voice output"]
    SESSION --> STORE[("Encrypted local store")]
    STORE --> REPORT["Weekly report PDF<br/>shared by the user"]
  end
```

## Modules

| Module | Responsibility | Notes |
|---|---|---|
| `ble` | Scan, pair, subscribe, reassemble packets, detect gaps | Android BLE; requests 2M PHY and a larger MTU where supported |
| `signal` | Filtering check, windowing, features, fatigue flag | Pure Kotlin/C++; no allocation in the hot path |
| `intent` | Encoder + prototype head; calibration flow | LiteRT; prototypes stored per user profile |
| `vision` | Camera, hand landmarks, arm-end anchor | MediaPipe Tasks; camera at a high frame rate where supported |
| `render` | Stereo passthrough, lens distortion, virtual hand rig, UI | OpenGL ES 3.2; gyroscope reprojection |
| `speech` | Command spotter, speech-to-text, voice output | All offline |
| `agent` | FunctionGemma calls → validated actions | Strict JSON schema; unknown → no action |
| `coach` | Short feedback lines and weekly report | Gemma 4 E2B on LiteRT-LM |
| `session` | State machine, safety rules, rep counting, pain log | The only module allowed to change state |
| `data` | Profiles, sessions, calibration, reports | Encrypted local storage; export by the user only |

## Session state machine

```mermaid
stateDiagram-v2
  [*] --> Setup
  Setup --> Calibrate: band connected
  Calibrate --> Ready: prototypes saved
  Ready --> Trying: effort above threshold
  Trying --> Open: intent OPEN (smoothed)
  Trying --> Close: intent CLOSE (smoothed)
  Open --> Trying: effort rises again
  Close --> Trying: effort rises again
  Open --> Ready: rest
  Close --> Ready: rest
  Ready --> Paused: "pain" / "stop" / tap
  Trying --> Paused: "pain" / "stop" / tap
  Open --> Paused: "pain" / "stop" / tap
  Paused --> Ready: user resumes
  Paused --> Summary: user ends
  Ready --> Summary: plan complete or time cap
  Summary --> [*]
```

Rules enforced in `session`, never in a model:
- Any pain report moves to **Paused** and logs a pain entry.
- Session time and rep caps come from the therapist's plan.
- Agent actions are checked against the current state. For example, `set_boost` is ignored outside amplify mode.

## Rendering the virtual hand

- **Anchor:** in intent mode the band carries a small printed marker. Its pose, combined with the hand landmarks of the other hand where visible, gives the end of the residual limb. The virtual forearm continues from there to a wrist, and the hand rig attaches.
- **Rig:** 21-joint hand skeleton; poses are blended between open and closed by an intent-driven value with a spring, so the hand moves smoothly even if intent updates every 50 ms.
- **Stereo:** the passthrough texture is drawn twice with a small offset and barrel distortion for the headset lenses. A tabletop mode draws a single view on the phone screen.
- **Steadiness:** the gyroscope (500 Hz) predicts head rotation between camera frames, and the renderer re-projects the last frame.

## Latency budget (targets)

| Stage | Target |
|---|---|
| Band packet interval | 20 ms |
| BLE delivery | 10–30 ms |
| Window hop | 50 ms |
| Features + intent model | under 2 ms |
| Smoothing (vote of 3) | adds up to 1 hop when the intent changes |
| Render frame at 165 Hz | about 6 ms |
| **Intent to visible movement** | **under 250 ms** |
| Camera to screen | measured and reported; published Android figures are around 80 ms |

## Performance plan

- Hand tracking on the AI engine (Qualcomm AI Hub build of MediaPipe models).
- Gemma 4 E2B on the GPU through LiteRT-LM, or through Qualcomm's build; Gemma 4 is not yet in LiteRT-LM's list of models for Qualcomm's AI engine.
- FunctionGemma and the intent model on the CPU or AI engine; both are small.
- All models loaded at session start (16 GB RAM); nothing loads mid-session.
- HackTracker metrics captured: frame rate, heat, battery, memory, CPU/GPU load, features used, agent steps.

## Data stored on the phone

| Item | Content |
|---|---|
| Profile | Name or alias, language, affected side, mode, therapist plan |
| Calibration | Class prototypes and thresholds, date, signal-quality score |
| Session | Start/end, reps, intents per rep, pain before/after, pauses, signal-clarity score |
| Report | Weekly summary text and charts, created on the phone |

Raw muscle signal is not stored by default. Nothing is uploaded.
