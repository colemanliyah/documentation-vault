---
title: AI Constrained by Renewable Energy
status: completed
tags:
  - project
  - tinyml
  - solar
  - physical-computing
portfolio: https://www.liyahcoleman.studio/
repo:
---

# AI Constrained by Renewable Energy

![Final enclosure](attachments/ai-energy-07.jpg)

**Contents:** [Overview](#overview) · [Final Media + Interaction](#final-media--interaction) · [Process](#process) · [Final Notes](#final-notes)

## Overview

| | |
|---|---|
| A tiny ML audio recognition model that detects simple words like "house," "bird," "happy," "yes" and "no," powered entirely by a small solar panel. By limiting computation to the energy available in the environment, the project explores what it means to use AI within constraints rather than treating it as an unlimited resource.<br><br>**Keywords:** TinyML, Edge Impulse, Solar Panel, Microcontroller, E-ink, User-Centered Design | **Team:** Self-initiated project<br><br>**Status:** Completed (live demo)<br><br>**Hardware:** Arduino Nano RP2040, 6V solar panel, e-ink display, button, LED<br><br>**Notion log:** [Solar](https://app.notion.com/p/Solar-32108153eea38042ba02e273d946d888) |

## Final Media + Interaction

![Final demo](attachments/ai-energy-video-05.mp4)

| | |
|---|---|
| ![](attachments/ai-energy-07.jpg) | ![](attachments/ai-energy-08.jpg) |
| ![](attachments/ai-energy-09.jpg) | ![](attachments/ai-energy-10.jpg) |

**User journey** (it mimics voice typing on a phone):
1. Press the button, like tapping the microphone icon.
2. The LED pulses to show it's ready, like the glowing circle around the mic.
3. Press again and speak.
4. The word appears on the e-ink screen like typed text. Misheard words show too.

---

# Process

**Key decisions**
1. [Arduino Nano RP2040](#1-machine-learning) for Edge Impulse support and its built-in microphone, so no extra components
2. [Keyword spotting, not continuous classification](#1-machine-learning), to save energy; vocabulary kept small because of RAM (~1 MB)
3. [Green LED instead of red, Vin instead of 3.3V, plus a 100µF capacitor](#2-energy) to stop the board resetting under solar power
4. [A voice-typing interface with e-ink](#3-enclosure--interaction) instead of a chatbot interface, so failures read as energy limits, not software bugs
5. [No BQ25185 in the final build](#final-notes): in good sun the panel supplied enough current on its own

## 0. Starting point

Testing the solar panel on the first sunny day in over a week. Measured inside on the ITP floor: open-circuit voltage about **6V**. Short-circuit current couldn't be measured meaningfully because it changes directly with the light.

![](attachments/ai-energy-11.png)

**Early concerns:** the plan was a BLE Nano at 3.3V, and I worried about current draw with an ML model running continuously.
- If it runs well in lots of sun, that supports the point.
- Making it not continuous could also help.
- Might need energy storage.

## 1. Machine Learning

**Hardware:** the shop ran out of BLE Nanos, so I used an **Arduino Nano RP2040**, which has a built-in microphone and can run ML.

**Model:** I used a pre-collected Edge Impulse dataset to train a keyword model for "yes" and "no," with an MFE processing block and a classifier. After some data hygiene the results were strong (89.1% accuracy). I uploaded the model to the Arduino and added an LED: on for "yes," off for "no."

![Yes/no model results](attachments/ai-energy-01.png)

| Testing the model connected to the computer | Testing with a battery, not connected to the computer (to see real current draw while classifying) |
|---|---|
| ![](attachments/ai-energy-video-01.mp4) | ![](attachments/ai-energy-video-02.mp4) |

**Expanding the vocabulary:** adding words was limited more by RAM than by runtime, since the model is preloaded. I added "happy," "house" and "bird" (plus "noise" and "unknown" classes) to make it more interesting. Accuracy was 85.5%, with about 5 ms inference, 33.8K peak RAM and 46.8K flash.

| | |
|---|---|
| ![Five-word model results](attachments/ai-energy-02.png) | ![Data explorer and on-device performance](attachments/ai-energy-03.png) |

## 2. Energy

Running the model needs a steady current, and the system has spikes and dips when the model, LED and button all draw power, so I planned for energy storage.

**Testing with the Adafruit BQ25185:** on a bright day, with the panel on my windowsill in direct sun. Even with the battery and solar connected, I couldn't power the Arduino through USB. My LiPo was only 3.7V / 100 mA, which I suspected was too low for the ML draw.

![](attachments/ai-energy-12.png)

| With a red LED: it failed | With a green LED: it worked |
|---|---|
| It only ran during setup and failed once it reached the ML step. The LED added extra current draw. I was powering through the 3.3V pin, but the panel could supply a higher, unstable voltage. The board kept resetting, even after raising the resistor from 220Ω to 1000Ω. | A green LED draws less current, and it ran ML reliably. I also switched power input to **Vin** (more stable and correct) and added a **100µF capacitor** between Vin and GND to smooth spikes and drops. It worked with the BQ25185 alone, with the BQ25185 plus battery, and with the BQ25185 plus capacitor. |
| ![](attachments/ai-energy-video-03.mp4)<br>*Hard to see in this light: the LED lighting up is the Arduino restarting.* | ![](attachments/ai-energy-video-04.mp4) |

I still felt I was "playing with fate" on current. I had a 1000 mA LiPo, but it wasn't compatible with the BQ25185.

**Current calculations** (measured through the battery):

| State | Current |
|---|---|
| Startup + setup | ~40 mA |
| Pulsing LED | ~39–40 mA |
| ML + e-ink | ~44 mA |

Max power ≈ 4.5 V × 0.044 A ≈ **0.2 W to classify one word**. I may be missing short spikes from the e-ink.

## 3. Enclosure + Interaction

The key is to show that AI is constrained by, and negotiating with, energy, not just obeying it.

![Brainstorm sketches](attachments/ai-energy-04.png)

**First idea, a chatbot interface:** a box whose outer layer looks like a chat-AI screen ([Figma design](https://area-notice-13672368.figma.site)). Feedback: linking yes/no classification to chatbots was a stretch and not intuitive. I also looked at playing recorded audio as feedback (Mini Audio FX Board, 16 MB).

![Chat-AI interface concept](attachments/ai-energy-13.png)

**Recalibrating.** The idea: ML classification on a solar-powered Arduino, where intelligence is resource-dependent and failure means energy scarcity, not model error.

Design goals:
- Users should recognize "This is ML, it's not just reacting."
- Users should understand "This runs on solar energy."
- Users should take away "Energy affects intelligence."

I needed to show the energy with something already intuitive, while making the classification layer visible. Ideas along the way: the system asks "Do I have enough energy to classify?" and flickers when it doesn't. A "cost per thought" energy piggy bank was thrown out.

**Where do people already use audio recognition?** The microphone icon on your phone, Alexa, Shazam, smart home devices, customer service, voice biometrics. (Motion recognition: game controllers, fitness trackers, phone gestures.) That led to the voice-typing interaction, so failures read clearly as energy limits, not software issues.

| Sketch prototypes | Laser-cut prototypes |
|---|---|
| ![](attachments/ai-energy-05.png) | ![](attachments/ai-energy-06.png) |

I added an **e-ink display** to show detected and misheard words.

<details>
<summary>E-ink wiring (SPI)</summary>

| E-ink | Arduino |
|---|---|
| CLK | D13 |
| DIN | D11 |
| CS | D10 |
| DC | D9 |
| RESET | D8 |
| BUSY | D7 |

Library: `GxEPD2_BW.h`, driver `GxEPD2_BW<GxEPD2_213_B74>`
</details>

## Final Notes

- Continuous classification was possible, but I chose keyword spotting because of energy.
- Memory (~1 MB RAM) is a key limit, so the vocabulary stayed small: yes, no, happy, house, bird (plus noise).
- The final system didn't use the BQ25185. With the solar light we prototyped with, the panel gave enough current for the whole system.

**Future considerations**
- Try continuous classification and writing while tracking energy spikes, especially from the e-ink.
- Find the panel's max current output in different conditions.
- Compare this system's energy cost with inference in large models (still debated, no solid numbers yet), and think about the energy it takes to train models too.
