---
title: Breath Activated Machines (BAM)
status: completed
tags:
  - project
  - bam
repo: https://github.com/colemanliyah/breath
---

# Breath Activated Machines (BAM): breath as input

***What if your breath could be the controller?***

BAM is a series of physical experiences that use breath as input. A motion sensor worn on the body reads each inhale and exhale, and the machine answers with something you can see or feel instead of a screen. It grew from a solo meditation wearable into a two-person installation, with a group version as the next step.

**Keywords:** Embodied Interaction, Wearables, IMU Sensing, Arduino, C++, Programmable Air
**My role:** Coding (C++ in Arduino IDE) and prototyping
**Repos:** [breath](https://github.com/colemanliyah/breath) (main) · [BAM](https://github.com/colemanliyah/BAM) (solo) · [Breathership](https://github.com/colemanliyah/Breathership) (duo)

## The series

| | |
|---|---|
| ![](Solo%20-%20Meditation%20Wearable/attachments/bam-wearable-13.png) | ![](Duo%20-%20Breathership/attachments/breathership-24.jpg) |
| **[Solo: Meditation Wearable](Solo%20-%20Meditation%20Wearable/README.md)**<br>A necklace senses your breathing, and polarized goggles slowly dim and brighten to guide you through a timed meditation. | **[Duo: Breathership](Duo%20-%20Breathership/README.md)**<br>Two people each wear a breath sensor. When they breathe in sync, a shared balloon inflates; when they drift apart, it deflates. |

## What carried over from solo to duo

- **Sensing:** a chest necklace IMU became a belly-mounted sensor that recalibrates in real time.
- **Power:** a 9V battery, then 4 AAs, then lithium-ion, to stop brownouts from the servo and Wi-Fi.
- **Output:** kept physical and screen-free, from dimming goggles to a shared inflating balloon.

## Next
Solo → duo → a group-breathing landscape.
