---
title: "BAM Solo: Meditation Wearable"
status: completed
tags:
  - project
  - bam
parent: "[[Breath Activated Machines (BAM)]]"
repo:
---

# Solo: Breath Activated Meditation Wearable

Part of [Breath Activated Machines (BAM)](../README.md) · Next: [Duo: Breathership](../Duo%20-%20Breathership/README.md)

A calm, screen-free way to guide breathing and meditation. A chest necklace tracks breathing in real time from IMU pitch and roll, and polarized goggles darken and brighten with each breath to guide the user through a timed meditation.

**Keywords:** Wearable, Arduino, Gyroscope/Accelerometer (IMU), C++
**Team:** Brian Bishop, with help from Andre Lira, Christina Tang, Fabrizio Guccione, Audrey Oh and Jacob
**My role:** Coding (C++ in Arduino IDE) and prototyping
**Status:** Completed

## Final media

![](attachments/bam-wearable-13.png)
![](attachments/bam-wearable-11.gif)
![](attachments/bam-wearable-12.png)

Videos (too large for git, on Drive):
- [IMG_7774 (96 MB)](https://drive.google.com/file/d/1e247fjHovrI--MsFTfhemXhzSuwtBXn2/view)
- [IMG_7776 (89 MB)](https://drive.google.com/file/d/16nq_5Eh_hSDFz62cAZdrhGMT-0glmTQE/view)
- [IMG_7829, full sped-up session (557 MB)](https://drive.google.com/file/d/14ZhpmgJsY4TN-ra0Pr_hop4JqgJwVEaN/view)
- [Breath sequence (72 MB)](https://drive.google.com/file/d/1YNAut_jcGjLwP8dQ2zzZeJLQg6NCcy8-/view)
- [Prototype sensor data (sheet)](https://docs.google.com/spreadsheets/d/10YyqYhgZY3eV_7olyvVEMOhIgxpv4gNxOAGfyB8AQ_s)

## Workflow

1. The system calibrates the user's breath.
2. The user is guided to take longer, deeper breaths.
3. The first four extended breaths rotate the polarized lens 90° to darken.
4. The next four breaths let the user meditate without feedback.
5. The final four breaths rotate the lens 90° back to lighten.

## Process

### 1. Initial idea: breath as color
A sensor monitors a person's breathing cadence and maps it to color strokes on a screen (fast = red, slow = blue).
Alternatives researched: Polar H10, Seeed XIAO BLE Sense, MPU6050.

![](attachments/bam-wearable-01.png)

### 2. Prototype: the necklace
- **Decision:** use the Nano 33 IoT's built-in IMU instead of a separate sensor. On the chest, the difference between pitch and roll decreases on inhale and increases on exhale.
- **Decision:** a laser-cut necklace box instead of a chest strap, so it feels less invasive. The Arduino and wires are soldered onto a protoboard to fit inside.

![](attachments/bam-wearable-02.png)
![](attachments/bam-wearable-03.png)
![](attachments/bam-wearable-04.png)
![](attachments/bam-wearable-05.png)
![](attachments/bam-wearable-06.png)

### 3. Pivot: screen to polarized goggles
- **Decision:** drop the screen for an immersive, electronics-free output. Two polarized lenses sit on a servo; rotating 90° darkens them during meditation and another 90° brightens them when the session ends.

![](attachments/bam-wearable-07.png)
![](attachments/bam-wearable-08.png)
![](attachments/bam-wearable-09.png)
![](attachments/bam-wearable-10.png)

### 4. Challenges
- **Power:** a 9V alkaline battery couldn't give the servo steady current, even with a smaller servo. Switched to four 1.5V alkaline batteries in series. Lithium-ion was the planned next step (and was used in the duo version).
- **Breath calibration:** a sliding window of 50 IMU readings with pitch/roll variation below 0.5 sets a stable baseline; the system then detects deeper/slower breaths and prompts users to "slow their breath down." Works for most people, but struggles when users move or shift posture.

## Feedback
- Can teach people how to breathe
- Coding breathing patterns
- "It felt like the ability to meditate anywhere"

## Future directions
- Grow into a larger ecosystem for deeper meditation through other modalities: sound, noise cancelling, lights, haptics, wind, or a partner (this became [Breathership](../Duo%20-%20Breathership/README.md)).
- Pressure-test in a noisy environment.
- Transparent box lid to see the debug lights.
- Iterate on the goggles and servo/lens positioning.
- Add a button to start calibration.
