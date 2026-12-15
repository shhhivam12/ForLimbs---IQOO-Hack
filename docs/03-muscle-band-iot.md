# 03 · The ForLimbs muscle band (IoT)

Status: design for the prototype round. The band only **listens** to muscles; it never sends current into the body.

## What it does

The band sits on the forearm (or the residual limb) and measures surface electromyography (EMG): the small electrical signal muscles produce when a person tries to move, even when nothing visibly moves. It streams that signal to the phone over Bluetooth Low Energy. All decisions are made on the phone.

## Hardware

| Part | Choice for the prototype | Why |
|---|---|---|
| Controller | ESP32-C6 module | BLE 5, low power, fast ADC; used by open EMG boards such as Upside Down Labs' NPG Lite |
| Front-end | 3 single-channel EMG amplifiers (Upside Down Labs BioAmp EXG Pill or MyoWare 2.0 class) | Small, well documented, analogue output |
| Electrodes | Dry electrode pairs (stainless steel or conductive rubber) on a soft fabric strap, plus a reference | Reusable, no gel; quick to put on at home |
| Placement | Ch 1 and 2 over the wrist/finger extensors (open), ch 3 over the flexors (close) | The muscles a myoelectric hand uses |
| Power | Small LiPo cell with charger IC; streaming is disabled while charging | Safety: never connected to mains while worn |
| Indicator | One teal LED (the logo mark) | Shows connection and effort level |

For an off-the-shelf fallback during the hackathon, an 8-channel BLE armband (for example OYMotion gForce, up to 1,000 Hz at 8-bit) can stand in for the custom band.

## Firmware loop

```text
every 1 ms (timer + ADC DMA):
    read ch1, ch2, ch3 (12-bit)
    remove DC offset (running mean)
    50 Hz notch → 20–450 Hz band-pass (biquad cascade)
    push int16 samples into the frame buffer

every 20 ms (20 frames collected):
    build packet (header + 20 × 3 samples)
    set flags: electrode contact, clipping, low battery
    send as a BLE notification
    LED brightness ← recent effort level (for the person wearing it)
```

## Bluetooth LE protocol

One custom GATT service with three characteristics (UUIDs to be generated for the build):

| Characteristic | Properties | Content |
|---|---|---|
| `emg_stream` | Notify | Signal packets, below |
| `control` | Write | Start / stop streaming; gain; test mode |
| `status` | Read, notify | Battery %, firmware version, electrode-contact bits |

`emg_stream` packet (little-endian, 128 bytes, 50 per second, about 6.4 KB/s):

| Offset | Size | Field |
|---|---|---|
| 0 | 1 | Protocol version |
| 1 | 1 | Flags: bit 0 contact lost, bit 1 clipping, bit 2 low battery |
| 2 | 2 | Sequence number (wraps) |
| 4 | 4 | Band time in ms |
| 8 | 120 | 20 frames × 3 channels × int16 |

The phone checks sequence numbers. Missing packets are reported in the session log and shown as a signal-quality warning, never silently filled in.

## On the phone

1. **Ring buffer** of the last 2 s per channel.
2. **Windows** of 150 ms every 50 ms.
3. **Features** per channel: root mean square, mean absolute value, waveform length, zero crossings, slope sign changes. Optional: a small learned encoder over the raw window.
4. **Intent:** nearest class prototype (rest, open, close) with a confidence margin; below the margin the output stays at the previous state.
5. **Fatigue flag:** a falling median frequency over a set of reps suggests a rest.
6. **Smoothing:** majority vote over 3 windows plus hysteresis.

## Calibration (30–60 seconds, every session or when quality drops)

1. "Relax your hand" (5 s) → rest prototype and noise floor.
2. "Try to open your hand" × 3 (3 s each) → open prototype.
3. "Try to make a fist" × 3 → close prototype.
4. The app computes a **signal-clarity score**: how far apart the open and close clusters are relative to their spread. This is the number shared with the prosthetist.

Why per person: general muscle-signal models lose accuracy sharply on new people (MyoBench, 2026), and a few calibration examples per person improved intent accuracy in a small 2026 stroke study (ReactEMG Stroke).

## Fit and hygiene

- Soft strap with a single magnetic or hook-and-loop closure, so it can go on with one hand.
- Electrodes wipe clean; strap washable.
- Placement guide in the app: a camera overlay shows where to put the band.

## Safety

- Passive sensing only; no stimulation.
- Low-voltage battery; streaming disabled while charging.
- Skin check prompt after each session in the first week.

Electrical stimulation (shown in research to help in some stroke trials) is **out of scope**: passing current through the body needs a certified device. It is on the roadmap only with a certified partner.
