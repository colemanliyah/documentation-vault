---
title: "BAM Duo: Breathership"
status: completed
tags:
  - project
  - bam
parent: "[[Breath Activated Machines (BAM)]]"
repo:
---

# Duo: Breathership Installation

Part of [Breath Activated Machines (BAM)](../README.md) · Previous: [Solo: Meditation Wearable](../Solo%20-%20Meditation%20Wearable/README.md)

Inspired by long-distance couples, friends and families: *can synchronized breathing become a form of communication?* Building on the solo meditation wearable, two people each wear a breath sensor. When they breathe in sync, a shared balloon inflates; when they drift apart, it deflates.

**Keywords:** Embodied Interaction, Microcontroller, IMU, C++, Programmable Air
**Team:** Brian Bishop, with help from Andre Lira, Christina Tang, Fabrizio Guccione, Audrey Oh and Avery
**My role:** Coding (C++ in Arduino IDE) and prototyping
**Status:** Completed, presented at the ITP Winter Show

## Final media

**Strangers finding their way to communicate**
![](attachments/breathership-25.gif)
![](attachments/breathership-24.jpg)

**Parents & their kids**
![](attachments/breathership-27.gif)
![](attachments/breathership-26.png)

**Friends compete for the largest Breathership**
![](attachments/breathership-29.gif)
![](attachments/breathership-28.png)

**Watching the Breathership tree grow**
![](attachments/breathership-30.gif)
![](attachments/breathership-31.jpg)
![](attachments/breathership-32.png)

Video (on Drive): [PXL_20251211_004249548 (33 MB)](https://drive.google.com/file/d/1poQMAff-cm-APyzPBrUVeAlY2uKhL80D/view)

## Process

### 1. Framing the experience
Through research and critique, we shifted toward a fully analog experience: sensing two people's breathing and communicating synchronization through touch, airflow and embodied interaction.

![](attachments/breathership-01.png)

### 2. Iterating on breath sensing
- Tested stethoscope microphones, piezos and IMUs for non-invasive breath detection.
- **Decision:** after unstable results, refined the IMU approach with real-time recalibration and a belly-mounted enclosure, informed by body-movement research.

![](attachments/breathership-02.png)
![](attachments/breathership-03.gif)

### 3. Building the system
- Explored Bluetooth, Wi-Fi and wired communication between multiple microcontrollers.
- **Decision:** hardware incompatibilities pushed us to a Wi-Fi + serial architecture using Arduino Nano 33 IoTs and the WiFiNINA library.

![](attachments/breathership-04.png)

### 4. Midway playtest
**Idea:** Partner One inflates and deflates an inflatable with their breath, while Partner Two closes their eyes and feels it through touch.

- **IMU test:** inhale → LED on, exhale → LED off. Failures came from tense posture and pressing the sensor into the abdomen; best results came from leaning back and gently holding the sensor on the abdomen.
- **Programmable Air test:** a simple program inflated and deflated a latex balloon automatically.
- **Feedback:** people liked feeling someone's breath through the inflatable, but asked *what is the role of technology here?* If it should be analog, what stops two people from just sitting back to back?
- **Pivot:** a DIY inflatable sculpture that inflates when the pair is in sync and deflates when they're not.

![](attachments/breathership-05.gif)
![](attachments/breathership-06.gif)
![](attachments/breathership-07.gif)
![](attachments/breathership-08.png)
![](attachments/breathership-09.png)

### 5. Programmable Air & DIY inflatable
- **Connecting Programmable Air to the Arduino router:** ruled out serial (communication conflicts) and a hardware-heavy two-pump redesign. **Decision:** simple digital signaling, with a transistor-based isolation circuit to fix unstable behavior (wire only → with transistor).
- **DIY inflatable:** a butterfly to symbolize two people staying in sync toward a shared goal. Tried ironed plastic bags, then fabric with Mylar; inflation tests failed, so latex was the only reliable material, which prompted rethinking how to express the concept.

![](attachments/breathership-10.png)
![](attachments/breathership-11.png)
![](attachments/breathership-12.png)
![](attachments/breathership-13.jpg)
![](attachments/breathership-14.png)
![](attachments/breathership-15.png)

### 6. Fabrication & butterfly enclosure
Custom enclosures for the Programmable Air system and the Arduino wearables, made with laser cutting, woodworking and hand assembly. Butterfly wings play on "butterflies in your stomach," tying form to breath, emotion and connection. We kept a plain latex balloon so the metaphor wasn't overdone.

![](attachments/breathership-16.jpg)
![](attachments/breathership-17.png)
![](attachments/breathership-18.jpg)
![](attachments/breathership-19.jpg)

### 7. Final testing & pivot
- **Power:** going wireless caused repeated brownouts; four alkaline batteries couldn't supply the Wi-Fi module and servo. **Decision:** switch to lithium-ion, which fixed it.
- **Output pivot:** a collaborative "tree of Breatherships," where synced pairs inflate balloons that are added to a shared tree, with custom placards carrying the original visual identity.
- Playtesting with Brian: listen for the "click" when they breathe in sync.

![](attachments/breathership-20.png)
![](attachments/breathership-21.gif)
![](attachments/breathership-22.png)
![](attachments/breathership-23.jpg)
![](attachments/breathership-35.png)

## Feedback
You never know how people will interact with your work.

![](attachments/breathership-33.png)
![](attachments/breathership-34.png)

## Future
Solo meditation → duo synchronized breathing → a third iteration expanding to a group-breathing landscape.
