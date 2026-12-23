---
title: "BAM Duo: Breathership"
status: completed
tags:
  - project
  - bam
parent: "[[Breath Activated Machines (BAM)]]"
portfolio: https://www.liyahcoleman.studio/
repo: https://github.com/colemanliyah/Breathership
---

# Duo: Breathership Installation

Part of [Breath Activated Machines (BAM)](../README.md) · Previous: [Solo: Meditation Wearable](../Solo%20-%20Meditation%20Wearable/README.md)

![](attachments/breathership-24.jpg)

**Contents:** [Overview](#overview) · [Final Media](#final-media) · [Feedback](#feedback) · [Process](#process) · [Future](#future)

## Overview

***Can synchronized breathing become a form of communication across distance?***

| | |
|---|---|
| Inspired by long-distance couples, friends and families. Building on the solo meditation wearable, two people each wear a breath sensor. When they breathe in sync, a shared balloon inflates; when they drift apart, it deflates. Synced pairs add their balloon to a growing "tree of Breatherships."<br><br>**Keywords:** Embodied Interaction, Microcontroller, IMU, C++, Programmable Air | **Team:** Brian Bishop, with help from Andre Lira, Christina Tang, Fabrizio Guccione, Audrey Oh and Avery<br><br>**My role:** Coding (C++ in Arduino IDE) and prototyping<br><br>**Status:** Completed, [GitHub](https://github.com/colemanliyah/Breathership), presented at the ITP Winter Show |

## Final Media

| Strangers finding their way to communicate | |
|---|---|
| ![](attachments/breathership-25.gif) | ![](attachments/breathership-26.png) |

| Parents & their kids | Friends compete for the largest Breathership |
|---|---|
| ![](attachments/breathership-27.gif) | ![](attachments/breathership-29.gif) |

| Watching the Breathership tree grow | | |
|---|---|---|
| ![](attachments/breathership-30.gif) | ![](attachments/breathership-31.jpg) | ![](attachments/breathership-32.png) |

**Video** (on Drive): [Timelapse of the Breathership tree](https://drive.google.com/file/d/1poQMAff-cm-APyzPBrUVeAlY2uKhL80D/view)

## Feedback

*You never know how people will interact with your work!*

| What people said |
|---|
| "I went into this feeling a little anxious and I left feeling so light. My partner's breath was grounding. I felt like she guided me into a calmer state."<br>"It's pretty incredible that you can induce intimacy & connection with a coded wooden box. Breath is life."<br>"Would be really powerful as a therapeutic exercise, especially in a hospital setting when patients are in distress and need a co-regulator."<br>"Really fun for close friends!"<br>"Should put a timer on it, so people can compare how in-sync they are with other people/couples."<br>"I love to take technology and produce emotion, cheers on tackling something intimate." |

| Show feedback | | Placard |
|---|---|---|
| ![](attachments/breathership-33.png) | ![](attachments/breathership-34.png) | ![](attachments/breathership-35.png) |

---

# Process

**Key decisions**
1. [Fully analog output](#1-framing-the-experience): touch, airflow and embodied interaction, no screen
2. [IMU with real-time recalibration, worn on the belly](#2-breath-sensing) over microphones and piezos
3. [Wi-Fi + serial with Nano 33 IoTs](#3-building-the-system) over Bluetooth or wired
4. [Pivot from "feel your partner" to a shared sync sculpture](#4-midway-playtest) after playtest feedback
5. [Digital signal + transistor isolation](#5-programmable-air) to drive Programmable Air
6. [Latex balloon over DIY inflatables](#6-diy-inflatable-and-enclosure), with butterfly-wing enclosures
7. [Lithium-ion batteries and a "tree of Breatherships"](#7-final-iteration) for the show

## 1. Framing the experience

Through research and critique, we shifted toward a **fully analog experience**: sensing two people's breathing and communicating synchronization through touch, airflow and embodied interaction.

| Ideation |
|---|
| ![](attachments/breathership-01.png) |

## 2. Breath sensing

| Tried | Result |
|---|---|
| Stethoscope microphone, piezo | Unstable results |
| **IMU (chosen)** | Refined with **real-time recalibration** and a **belly-mounted enclosure**, informed by body-movement research |

| Stethoscope mic test | IMU test: inhale → LED on, exhale → LED off |
|---|---|
| ![](attachments/breathership-02.png) | ![](attachments/breathership-03.gif) |

## 3. Building the system

Explored Bluetooth, Wi-Fi and wired communication between multiple microcontrollers.

**Decision:** hardware incompatibilities pushed us to a **Wi-Fi + serial** architecture: Arduino Nano 33 IoTs with the WiFiNINA library (two clients, one router).

| Server vs. client |
|---|
| ![](attachments/breathership-04.png) |

## 4. Midway playtest

**Idea tested:** Partner One inflates and deflates an inflatable with their breath. Partner Two closes their eyes and feels the other person's breathing through touch.

| IMU sensor | Programmable Air |
|---|---|
| Failed readings came from tense posture and pressing the sensor into the abdomen. Best results: leaning back and gently holding the sensor on the abdomen. | A simple program inflated and deflated a latex balloon automatically. |

| | | |
|---|---|---|
| ![](attachments/breathership-05.gif) | ![](attachments/breathership-06.gif) | ![](attachments/breathership-07.gif) |

**Challenge posed:** people loved feeling someone's breath through the inflatable, but asked *what is the role of technology here?* If it should be as analog as possible, what stops two people from sitting back to back to sync their breath?

**Pivot:** a DIY inflatable sculpture that **inflates when the pair is in sync and deflates when they're not**.

| Playtest feedback | Brainstorm |
|---|---|
| ![](attachments/breathership-08.png) | ![](attachments/breathership-09.png) |

## 5. Programmable Air

**Challenge:** connecting Programmable Air to the Arduino router. We ruled out serial (communication conflicts) and a hardware-heavy two-pump redesign.

**Decision:** a simple digital signal, with a **transistor-based isolation circuit** to fix unstable behavior.

| Connected with just a wire | Connected with a transistor |
|---|---|
| ![](attachments/breathership-10.png) | ![](attachments/breathership-11.png) |

## 6. DIY inflatable and enclosure

**Goal:** a butterfly inflatable symbolizing two people staying in sync while pursuing a common goal.

| Attempt | Result |
|---|---|
| Ironed plastic bags | Failed inflation tests |
| Fabric butterfly with Mylar | Material limits, failed inflation tests |
| **Latex balloon (chosen)** | The only reliable option, which made us rethink how to express the concept |

| | | |
|---|---|---|
| ![](attachments/breathership-12.png) | ![](attachments/breathership-13.jpg) | ![](attachments/breathership-14.png) |

**Enclosures:** laser cutting, woodworking and hand assembly for the Programmable Air system and the Arduino wearables. Butterfly wings play on *"butterflies in your stomach,"* tying the form to breath, emotion and connection.

**Decision:** keep a plain latex balloon so the metaphor isn't overdone.

| | | | |
|---|---|---|---|
| ![](attachments/breathership-15.png) | ![](attachments/breathership-16.jpg) | ![](attachments/breathership-17.png) | ![](attachments/breathership-18.jpg) |

## 7. Final iteration

| Challenge | Decision |
|---|---|
| **Power:** going wireless caused repeated brownouts. Four alkaline batteries couldn't supply enough current for the Wi-Fi module and servo. | Switched to **lithium-ion** batteries, which fixed it. |
| **Output pivot** for the show | A collaborative **"tree of Breatherships"**: synced pairs inflate balloons that join a shared tree, with custom placards carrying our original visual identity. |

| Final enclosure | Show setup | Brian and I playtesting: listen for the "click" when we breathe in sync | |
|---|---|---|---|
| ![](attachments/breathership-19.jpg) | ![](attachments/breathership-20.png) | ![](attachments/breathership-21.gif) | ![](attachments/breathership-23.jpg) |

---

# Future

The first iteration was a solo meditation experience. The second connected two people through synchronized breathing. A third would expand to a **group-breathing landscape**.

