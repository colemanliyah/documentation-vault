---
title: Kinetic Energy Operated Record Player
status: completed
tags:
  - project
  - archive
  - energy
  - circuitry
  - music
  - fabrication
portfolio: https://www.liyahcoleman.studio/
repo:
---

# Kinetic Energy Operated Record Player

![Turning the gears to play the record](attachments/record-player-demo.gif)

**Contents:** [Overview](#overview) · [Final](#final) · [Process](#process) · [Learnings](#learnings) · [Process for Future Self](#process-for-future-self)

## Overview

| | |
|---|---|
| Our project converts mechanical energy into electricity to power an analog record player.<br><br>**Keywords:** Energy, Circuitry, Music, Fabrication | **Team:** [Matthew Blanco](https://mattblanco.me/)<br><br>**My role:** Circuitry<br><br>**Status:** Completed |

## Final

| | |
|---|---|
| ![Record player and gear box](attachments/record-player-01.png) | ![Record player and gear box, front](attachments/record-player-18.png) |
| ![Gear box](attachments/record-player-19.png) | ![Gear box leaning on the player](attachments/record-player-20.png) |

| Final video | Cranking up close |
|---|---|
| [![Final video](attachments/record-player-video-final.jpg)](attachments/record-player-video-final.mp4)<br>*Click to watch* | [![Cranking up close](attachments/record-player-video-cranking.jpg)](attachments/record-player-video-cranking.mp4)<br>*Click to watch* |

| From above | Gears | Circuit inside the box |
|---|---|---|
| ![From above](attachments/record-player-15.png) | ![Gears](attachments/record-player-16.png) | ![Circuit inside the box](attachments/record-player-17.png) |

---

# Process

**Key decisions**
1. [Generate power with a stepper motor](#1-inside-the-record-player), since cranking one can reach the 12V the player needs
2. [Add capacitors](#1-inside-the-record-player), so the player continues briefly after motion stops
3. [Test with an LED first](#2-led-test), before connecting the record player
4. [Use gears](#3-prototyping-gears) to spin the motor more for the same work

## 1. Inside the record player

| | |
|---|---|
| ![Inside the record player](attachments/record-player-02.png) | ![The record player](attachments/record-player-03.png) |

We looked inside and found it was powered by simple analog circuits. It requires 12V.

**Decision:** crank a stepper motor to generate the voltage, and use capacitors to store energy so the player continues briefly after motion stops.

## 2. LED test

If the capacitors were working, the LED should stay on briefly after we stopped cranking.

| Circuit | Notes | Cranking by hand |
|---|---|---|
| ![Breadboard with motor, capacitors and LED](attachments/record-player-04.png) | ![Notebook page on capacitors](attachments/record-player-05.png) | ![Cranking the motor to light the LED](attachments/record-player-06.gif) |

**From the notes:** capacitors in parallel add up their capacitance and all receive the same voltage. One resistor controls how fast they fill, another controls the discharge.

**Challenge:** not enough continuous energy to charge the capacitors sufficiently.

**Question:** how do we preserve the work done?

**Decision:** use rotational energy and gears to spin the stepper motor more, producing more voltage.

## 3. Prototyping gears

| | |
|---|---|
| ![Testing gear sizes by hand](attachments/record-player-07.png) | ![First gear prototype on a plate](attachments/record-player-10.png) |
| ![Sketch: motor and shaft](attachments/record-player-08.png) | ![Sketch: anchoring the shafts](attachments/record-player-09.png) |

**Result:** it worked smoothly. The gears lit the LED and charged the capacitor enough for a smooth discharge.

![Gears lighting the LED](attachments/record-player-11.gif)

## 4. Playtesting

We tested with a Beatles record. With consistent cranking, the record played, though unevenly: without steady motion it sounded like a DJ remix.

| | |
|---|---|
| ![Playtesting with the record player](attachments/record-player-12.png) | [![Playtest video](attachments/record-player-video-playtest.jpg)](attachments/record-player-video-playtest.mp4)<br>*Click to watch* |

## 5. Calculations and energy storage

| | |
|---|---|
| **Known** | 12V, up to 1A. Draws about 0.5A, 15W max |
| **Capacitance needed for 1 minute** | About 3 farads: too large |
| **What we had (4700 µF)** | About 0.042 seconds: not enough |
| **Conclusion** | The capacitors mainly smooth the voltage. Most of the energy comes from real-time cranking |

**Interesting observation:** we heard about 2 seconds of music after stopping, which doesn't match the calculations.

| Rectifier circuit (reference) | Discharge circuit (ours) |
|---|---|
| ![Rectifier circuit](attachments/record-player-13.png) | ![Discharge circuit sketch](attachments/record-player-14.png) |

## Learnings

- Measure the stepper motor's output: open-circuit voltage (OCV) and short-circuit current (SCC).
- Make sure voltage is above 12V and current is above 0.5A.
- Calculate energy early:
  - P = VI → 6W
  - E = PT → 30J (for 5 seconds)
  - Capacitor energy = ½CV²

## Process for Future Self

1. Determine the electrical requirements (voltage, current, power, energy).
2. Calculate the required capacitance.
3. Measure the generator's output (OCV, SCC).
4. Design the energy conversion mechanism.
5. Optimize the energy transfer efficiency.
