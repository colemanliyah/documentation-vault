---
title: "BAM Solo: Meditation Wearable"
status: completed
tags:
  - project
  - bam
parent: "[[Breath Activated Machines (BAM)]]"
portfolio: https://www.liyahcoleman.studio/
repo: https://github.com/colemanliyah/BAM
---

# Solo: Breath Activated Meditation Wearable

Part of [Breath Activated Machines (BAM)](../README.md) · Next: [Duo: Breathership](../Duo%20-%20Breathership/README.md)

![](attachments/bam-wearable-13.png)

**Contents:** [Overview](#overview) · [Final Media](#final-media) · [Feedback](#feedback) · [Process](#process) · [Future](#future)

## Overview

***Can a wearable guide your breathing without a screen?***

| | |
|---|---|
| A calm, screen-free way to guide breathing and meditation. By reading the difference between pitch and roll from an IMU on the chest, the necklace tracks breathing in real time, and polarized goggles darken and brighten with each breath to guide the user through a timed meditation.<br><br>**Keywords:** Wearable, Arduino, Gyroscope/Accelerometer (IMU), C++ | **Team:** Brian Bishop, with help from Andre Lira, Christina Tang, Fabrizio Guccione, Audrey Oh and Jacob<br><br>**My role:** Coding (C++ in Arduino IDE) and prototyping<br><br>**Status:** Completed, [GitHub](https://github.com/colemanliyah/BAM)<br><br>**Data:** [Prototype sensor tests (sheet)](https://docs.google.com/spreadsheets/d/10YyqYhgZY3eV_7olyvVEMOhIgxpv4gNxOAGfyB8AQ_s) |

## Final Media

| | |
|---|---|
| ![](attachments/bam-wearable-11.gif) | ![](attachments/bam-wearable-12.png) |
| ![](attachments/bam-wearable-14.jpg) | ![](attachments/bam-wearable-15.jpg) |

**How a session works**
1. The system calibrates to the user's breath.
2. The user is guided to take longer, deeper breaths.
3. The first four extended breaths rotate the polarized lens 90° to darken.
4. The next four breaths: meditate with no feedback.
5. The final four breaths rotate the lens 90° back to lighten.

**Videos** (too large for git, on Drive): [IMG_7774](https://drive.google.com/file/d/1e247fjHovrI--MsFTfhemXhzSuwtBXn2/view) · [IMG_7776](https://drive.google.com/file/d/16nq_5Eh_hSDFz62cAZdrhGMT-0glmTQE/view) · [Full session, sped up](https://drive.google.com/file/d/14ZhpmgJsY4TN-ra0Pr_hop4JqgJwVEaN/view) · [Breath sequence](https://drive.google.com/file/d/1YNAut_jcGjLwP8dQ2zzZeJLQg6NCcy8-/view)

## Feedback

| What people said | Critique notes (feedback sheet) |
|---|---|
| "Can teach people how to breathe"<br>"Coding breathing patterns"<br>"It felt like the ability to meditate anywhere" | • Add a latch to the necklace for easier adjustment<br>• The room matters<br>• Sound and visual cues together teach the person when to breathe<br>• People shift in their chairs; better seating or a guided meditation could help<br>• The goggles' nose piece gets in the way<br>• The "coming back up" (lens brightening) is very helpful<br>• Guided meditation without another person: guiding your own meditation<br>• "The joy is in the journey" · "You can breathe through anything" |

![Feedback sheet](attachments/bam-wearable-16.jpg)

---|
| "Can teach people how to breathe"<br>"Coding breathing patterns"<br>"It felt like the ability to meditate anywhere" |

---

# Process

**Key decisions**
1. [IMU (gyro + accelerometer)](#1-choosing-a-sensor) over stretch sensors, microphones or accelerometer alone
2. [A necklace, not a chest strap](#2-prototype-the-necklace), so it feels less invasive
3. [Screen → polarized goggles](#3-pivot-screen-to-polarized-goggles) for an immersive, electronics-free output
4. [9V → four AAs](#4-challenges) for steadier servo power
5. [Sliding-window calibration](#4-challenges) to set a per-user baseline

## 1. Choosing a sensor

**Initial idea:** monitor breathing cadence and map it to color strokes on a screen (fast = red, slow = blue). Alternatives researched: Polar H10, Seeed XIAO BLE Sense, MPU6050.

| Sensor tested | Result |
|---|---|
| Stretch sensor | Could see a difference, but the change was too drastic |
| Microphone | Picked up too much background noise |
| Accelerometer | Inhale and exhale speeds can differ |
| **Gyroscope + accelerometer (chosen)** | Best for micro-movements, but needs calibration and zooming in on small changes |

**Decision:** use the Nano 33 IoT's built-in IMU. On the chest, the difference between pitch and roll **decreases on inhale and increases on exhale**.

| Concept | Casing sketch | Necklace sketch | Breath sensing |
|---|---|---|---|
| ![](attachments/bam-wearable-01.png) | ![](attachments/bam-wearable-02.png) | ![](attachments/bam-wearable-03.png) | ![](attachments/bam-wearable-04.png) |

## 2. Prototype: the necklace

A laser-cut box hangs at the center of the chest. The Arduino and wires are soldered onto a protoboard to fit inside.

**Decision:** a necklace rather than a chest strap, so it feels less invasive.

| Protoboard in the box | Worn on the chest |
|---|---|
| ![](attachments/bam-wearable-05.png) | ![](attachments/bam-wearable-06.png) |

## 3. Pivot: screen to polarized goggles

**Decision:** drop the screen for a more immersive, electronics-free experience. Two polarized lenses sit on a servo: rotating 90° darkens the view during meditation, and another 90° brightens it when the session ends, a subtle cue that mirrors the user's breathing.

| Lens on servo | Goggle tests | | Full setup |
|---|---|---|---|
| ![](attachments/bam-wearable-07.png) | ![](attachments/bam-wearable-08.png) | ![](attachments/bam-wearable-09.png) | ![](attachments/bam-wearable-10.png) |

## 4. Challenges

| Challenge | What happened | Decision |
|---|---|---|
| **Power** | A 9V alkaline battery couldn't give the servo consistent current, even after switching to a smaller servo. | Four 1.5V alkaline batteries in series for steadier power. Lithium-ion planned next (used in [Breathership](../Duo%20-%20Breathership/README.md)). |
| **Breath calibration** | Every user breathes differently. | Sliding window + threshold: 50 IMU readings with pitch/roll variation under 0.5 set a stable baseline. The system then detects deeper/slower breaths and prompts users to "slow their breath down." Works for most, but struggles when users move or shift posture. |

---

# Future

**Directions**
- Grow into a larger ecosystem for deeper meditation through other modalities: sound, noise cancelling, lights, haptics, wind, or a partner. *(The partner version became [Breathership](../Duo%20-%20Breathership/README.md).)*
- Pressure-test it in a noisy environment.

**Improvements**
- Transparent box lid, to see the debug lights with the box closed
- Iterate on the goggles and the servo/lens positioning
- A button to start calibration
- Lithium-ion battery for stable current and longer runtime
