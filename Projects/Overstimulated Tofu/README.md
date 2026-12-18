---
title: Overstimulated Tofu (Bio-Cube)
status: completed
tags:
  - project
  - biofabrication
  - sustainable-design
portfolio:
repo: https://github.com/colemanliyah/OverstimulatedTofu
---

# Overstimulated Tofu (Bio-Cube)

![Overstimulated Tofu](attachments/overstimulated-tofu-51.png)

## Overview

| | |
|---|---|
| A responsive biomaterial cube that turns human proximity into a visible consequence. As viewers approach, the cube's breathing mechanism shifts and deforms, revealing how observation and overconsumption can overwhelm a living system.<br><br>**Keywords:** Biocomposites, Fusion 360, Bambu Studio, Microcontroller, Actuators | **Team Members:** Bverly Yip, with help from Yesuel Song, Matt Griffin, Alana and Audrey Oh (shop staff)<br><br>**My role:** Creating Biocomposite, 3D Modeling, Linear Actuator<br><br>**Status:** Completed, [GitHub](https://github.com/colemanliyah/OverstimulatedTofu)<br><br>**Contents:** [Mechanical Mechanism](#mechanical-mechanism) · [Making the Bioplastic](#making-the-bioplastic) · [3D Modeling & Printing](#3d-modeling--printing) · [Final Media & Interaction](#showcase--demo) |

## Final Outputs

| | |
|---|---|
| ![Demo](attachments/overstimulated-tofu-37.gif) | ![Showcase](attachments/overstimulated-tofu-36.png) |

Full set in [Showcase + Demo](#showcase--demo) and [Playtesting + Reactions](#playtesting--reactions).

# Process

## Mechanical Mechanism

We were set on having the mechanism housed inside the box. We explored several internal movement systems, including offset motors, solenoids, gyroscopes, and vibrational motors. Ultimately, we chose to adapt an existing mechanism rather than build one from scratch, prioritizing reliable movement that could be fully enclosed and hidden.

| | |
|---|---|
| ![](attachments/overstimulated-tofu-01.png) | ![](attachments/overstimulated-tofu-02.png) |

### Prototyping linear actuators

| | Approach 1 | Approach 2 |
|---|---|---|
| ![](attachments/overstimulated-tofu-03.png) | We 3D printed a linear actuator, but the gear mechanism kept getting stuck. Printing precise gear systems that rely on a fine space to work from existing files was difficult. | We pivoted fully to a scissor linear actuator. But during testing, friction caused inconsistent movement. |
| | ![](attachments/overstimulated-tofu-04.png) | ![](attachments/overstimulated-tofu-06.gif) |
| | ![](attachments/overstimulated-tofu-05.png) | ![](attachments/overstimulated-tofu-07.png) |

## Making the Bioplastic

We want to make the cube out of an agar agar biocomposite material. The tests and findings are as follows. Recipes were tracked in the [bioplastic tests sheet](https://docs.google.com/spreadsheets/d/1yA1I13xUT8bLluwK8IRHRRIifeXFShI6pINtCTUZNsk).

| Approach 1: Agar Agar Glycerin Sheet | Approach 2: Agar Agar, Glycerin, Psyllium, Calcium Carbonate Mold Box |
|---|---|
| **Recipe:** 8 g agar · 13.5 g glycerin · 400 ml water<br><br>**Observations & Objective:** We were able to achieve a full sheet with minimal shrinkage. Goal now is to test how to make the sheet thicker and more rigid so it could hold a box mold instead of just decorating a structure. | **Recipe:** 180 g water · 5–6 g agar · 6–8 g glycerine · 8–12 g calcium carbonate · 1 g psyllium (for crack resistance). Cast into a small cube mold.<br><br>**Observations & Objective:** The solid mass (~11.5%) was too low. Air drying exposed the bottom, pulling on the walls and causing cracks. Future iterations need slower drying in the first 24 hours, then demolding and continued air drying. Stronger fillers may also help. |
| ![](attachments/overstimulated-tofu-08.png)<br>*After about a week of drying* | ![](attachments/overstimulated-tofu-09.png)<br>![](attachments/overstimulated-tofu-10.png)<br>*After over a week of drying* |

| Approach 3: Agar Agar, Glycerin, Wood Flour Filler | Approach 4: Back to Agar Agar, Glycerin, but Cast to Cube Mold |
|---|---|
| **Recipe:** 400 ml water · 16 g agar · 10 g glycerin · 40 g wood flour<br><br>**Observations & Objective:** Solid mass (~14%) was still too low. Target should be 25–30%. Low solids caused shriveling and warping as water evaporated. The texture also became too rigid for our needs. | **Recipe:** 400 ml water · 8 g agar · 18 g glycerin · gauze around the center of the cube. I put a bowl over the mold after casting to let it evaporate slowly for the first 24 hours.<br><br>**Observations & Objective:** Rapid drying caused warping, but a partially wet cube worked well because the walls remained flexible. Drying can be controlled by storing in a sealed bag in the fridge. |
| ![](attachments/overstimulated-tofu-11.png)<br>*Right after casting* | ![](attachments/overstimulated-tofu-13.png)<br>*24 hours after casting, initial demolding* |
| ![](attachments/overstimulated-tofu-12.png)<br>*After the sheet has dried* | ![](attachments/overstimulated-tofu-14.png)<br>*After drying for a bit in the induction oven* |

### Approach 5: Agar, Glycerin, MCC, Calcium Chloride

Last ditch effort to try fillers.

| | |
|---|---|
| **Recipe:** 600 ml water · 15 g agar · 20 g glycerin · 30 g MCC · 30 g calcium chloride<br><br>**Observations & Objective:** This produced the best balance of flexibility and strength. | ![](attachments/overstimulated-tofu-15.png)<br>![](attachments/overstimulated-tofu-16.png) |

### Casting to Silicone Molds

Our options were limited.

| | Problem | Solution |
|---|---|---|
| Our mechanism worked well in these molds, but… | The molds didn't suit our vision because we wanted it to be a cube. | Scale down the mechanism (which we tried to avoid). In the meantime, I cast a cube in our ideal size and slowed drying by storing it in the fridge for more control. |
| ![](attachments/overstimulated-tofu-17.png) | ![](attachments/overstimulated-tofu-19.png) | ![](attachments/overstimulated-tofu-21.png) |
| ![](attachments/overstimulated-tofu-18.png) | ![](attachments/overstimulated-tofu-20.png) | ![](attachments/overstimulated-tofu-22.png) |

> **Note:** Since I noticed the previous test strips/molds were starting to warp, I decided to leave our cube mold in the fridge to significantly slow down drying so we could have more control over its life span.

## 3D Modeling & Printing

We switched to a smaller SG90 servo to fit the box's tight spatial constraints and confirmed it had enough torque to drive the mechanism. However, balancing smooth scissor motion, wall force, and fit within the cube remained difficult. After feedback, we paired the compact mechanism with a larger servo for stability and torque, modifying the mounting and reducing mechanism height to make everything fit inside the box. We scaled down the mechanism in Bambu.

| | |
|---|---|
| ![](attachments/overstimulated-tofu-23.png) | ![](attachments/overstimulated-tofu-25.png) |
| ![](attachments/overstimulated-tofu-24.png) | ![](attachments/overstimulated-tofu-26.png) |

However, through playtesting, this mechanism proved unpredictable and difficult to scale within the box's constraints. Rather than continuing to iterate on unstable tolerances, I learned Fusion 360 and switched to a rack-and-pinion mechanism.

![](attachments/overstimulated-tofu-27.png)

| Delicately carving out the hole for the proximity sensor | We battery-powered the circuit off the breadboard |
|---|---|
| ![](attachments/overstimulated-tofu-28.png) | ![](attachments/overstimulated-tofu-30.png) |
| ![](attachments/overstimulated-tofu-29.png) | ![](attachments/overstimulated-tofu-31.png) |

## Interaction Iterations

| First Iteration | Second Iteration |
|---|---|
| We added a hole for the LiDAR sensor and programmed: idle "breathing" motion, light wall pulses, and expansion when someone approaches, contraction when they leave. | I used an ultrasonic sensor. I programmed three behaviors: breathing when recognized, rapid expansion when approached, and slow continuous expansion when someone gets too close. |
| ![](attachments/overstimulated-tofu-32.png) | ![](attachments/overstimulated-tofu-34.png) |
| ![](attachments/overstimulated-tofu-33.png) | ![](attachments/overstimulated-tofu-35.png) |

# Showcase + Demo

| | |
|---|---|
| ![](attachments/overstimulated-tofu-36.png) | ![](attachments/overstimulated-tofu-37.gif) |

| | | |
|---|---|---|
| ![](attachments/overstimulated-tofu-38.png) | ![](attachments/overstimulated-tofu-39.png) | ![](attachments/overstimulated-tofu-40.png) |

# Playtesting + Reactions

| | | |
|---|---|---|
| ![](attachments/overstimulated-tofu-41.png) | ![](attachments/overstimulated-tofu-42.png) | ![](attachments/overstimulated-tofu-43.png) |

| | |
|---|---|
| ![](attachments/overstimulated-tofu-44.png) | ![](attachments/overstimulated-tofu-45.png) |
| ![](attachments/overstimulated-tofu-46.png) | ![](attachments/overstimulated-tofu-47.png) |

| | | |
|---|---|---|
| ![](attachments/overstimulated-tofu-48.png) | ![](attachments/overstimulated-tofu-49.png) | ![](attachments/overstimulated-tofu-50.png) |

| Favorite Quotes | Observations |
|---|---|
| "It feels like air, but it's not!"<br>"Hello…?"<br>"Oh! It's pumping!"<br>"Is someone inside?"<br>"….inviting me to touch and smell"<br>"It's opening the mouth!"<br>"It's like a belly"<br>"Cheese?" | Everyone wants to touch it.<br><br>Participants really explored with their senses:<br>• Some people spoke into it<br>• Some people put their ear up to it to listen to it |

## Decisions

### Adapt an existing mechanism instead of building one
**Options:** offset motors, solenoids, gyroscopes, vibrational motors, or a custom mechanism.
**Decision & why:** adapt an existing mechanism. Reliable movement that could be fully enclosed and hidden inside the box mattered most.

### Scissor actuator, then rack-and-pinion
**Context:** printed gear actuator kept sticking; scissor actuator had inconsistent movement from friction; scaled-down version was unpredictable.
**Decision & why:** learned Fusion 360 and switched to rack-and-pinion rather than keep iterating on unstable tolerances.

### Pair the compact mechanism with a larger servo
**Context:** SG90 had enough torque but balance and fit were hard.
**Decision & why:** after feedback, a larger servo for stability and torque, with a modified mounting and lower mechanism height.

### Final biomaterial: agar, glycerin, MCC, calcium chloride
**Decision & why:** best balance of flexibility and strength.

### Control drying by refrigerating the cast cube
**Decision & why:** earlier strips and molds warped as they dried, so the cube was left in the fridge to slow drying and control its lifespan.

### Switch from LiDAR to ultrasonic sensor
**Decision & why:** second iteration used an ultrasonic sensor to program three distance-based behaviors.

