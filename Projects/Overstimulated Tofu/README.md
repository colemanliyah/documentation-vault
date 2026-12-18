---
title: Overstimulated Tofu (Bio-Cube)
status: completed
tags: [project, biofabrication, sustainable-design]
portfolio: 
repo: 
---

# Overstimulated Tofu (Bio-Cube)

*Biomaterial exploring overconsumption.*

## Overview
A responsive biomaterial cube that turns human proximity into a visible consequence. As viewers approach, the cube's breathing mechanism shifts and deforms, revealing how observation and overconsumption can overwhelm a living system.

- **Keywords:** Biocomposites, Fusion 360, Bambu Studio, Microcontroller, Actuators
- **Team:** Bverly Yip, with help from Yesuel Song, Matt Griffin, Alana and Audrey Oh (shop staff)
- **My role:** Creating the biocomposite, 3D modeling, linear actuator
- **Skills:** Biocomposite, 3D Modeling (Fusion 360), Linear Actuators
- **Status:** Completed


## Final Outputs
![[attachments/overstimulated-tofu-final.png]]

Showcase and demo: *(add video/photos)*

## Assets & Links
- Code / GitHub: 
- Portfolio page: 

## Process

### Mechanical mechanism
We were set on housing the mechanism inside the box. Explored offset motors, solenoids, gyroscopes and vibrational motors. Ultimately chose to adapt an existing mechanism rather than build from scratch, prioritizing reliable movement that could be fully enclosed and hidden.

#### Prototyping linear actuators
- **Approach 1:** 3D printed a linear actuator, but the gear mechanism kept getting stuck. Printing precise gear systems that rely on fine spacing, from existing files, was difficult.
- **Approach 2:** Pivoted fully to a scissor linear actuator. In testing, friction caused inconsistent movement.

### Making the bioplastic

Goal: an agar agar biocomposite strong enough to hold a cube shape while staying flexible.

| # | Recipe | Result |
|---|---|---|
| 1 | Agar Agar + Glycerin sheet: 8 g agar, 13.5 g glycerin, 400 ml water | Full sheet with minimal shrinkage. Next goal: thicker, more rigid so it can hold a box mold. |
| 2 | Agar, Glycerin, Psyllium, Calcium Carbonate (cube mold): 180 g water, 5–6 g agar, 6–8 g glycerine, 8–12 g calcium carbonate, 1 g psyllium (crack resistance) | Solid mass (~11.5%) too low. Air drying exposed the bottom, pulling on the walls and causing cracks. Needs slower drying for the first 24 h, then demold and keep air drying. Stronger fillers may help. |
| 3 | Agar, Glycerin, Wood Flour: 400 ml water, 16 g agar, 10 g glycerin, 40 g wood flour | Solid mass (~14%) still too low; target is 25–30%. Low solids caused shriveling and warping. Texture too rigid. |
| 4 | Agar, Glycerin, cube mold: 400 ml water, 8 g agar, 18 g glycerin, gauze around the center. Bowl over the mold for the first 24 h to slow evaporation | Rapid drying caused warping, but a partially wet cube worked well because the walls stayed flexible. Drying can be controlled by storing in a sealed bag in the fridge. |
| 5 | Agar, Glycerin, MCC, Calcium Chloride: 600 ml water, 15 g agar, 20 g glycerin, 30 g MCC, 30 g calcium chloride, gauze around the center | Best balance of flexibility and strength. |

#### Silicone molds
Options were limited. The mechanism worked well in these molds, but they didn't suit the vision of a cube. Solution: scale down the mechanism (which we tried to avoid). In the meantime, cast a cube at the ideal size and slowed drying by keeping it in the fridge, since earlier test strips had started to warp.


### 3D modeling & printing
- Switched to a smaller SG90 servo to fit the box's tight space and confirmed it had enough torque. Balancing smooth scissor motion, wall force and fit inside the cube stayed difficult.
- After feedback, paired the compact mechanism with a larger servo for stability and torque, modifying the mounting and reducing mechanism height. Scaled the mechanism down in Bambu.
- Playtesting showed the mechanism was unpredictable and hard to scale within the box. Rather than keep iterating on unstable tolerances, I learned Fusion 360 and switched to a rack-and-pinion mechanism.
- Carved out the hole for the proximity sensor.
- Battery-powered the circuit off the breadboard.

### Interaction iterations
- **First iteration:** hole for a LiDAR sensor. Programmed idle "breathing" motion, light wall pulses, and expansion when someone approaches / contraction when they leave.
- **Second iteration:** ultrasonic sensor with three behaviors: breathing when recognized, rapid expansion when approached, slow continuous expansion when someone gets too close.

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

## Playtesting & Reactions

### Favorite quotes
- "It feels like air, but it's not!"
- "Hello…?"
- "Oh! It's pumping!"
- "Is someone inside?"
- "….inviting me to touch and smell"
- "It's opening the mouth!"
- "It's like a belly"
- "Cheese?"

### Observations
- Everyone wants to touch it.
- Participants explored with their senses:
  - Some people spoke into it.
  - Some people put their ear up to it to listen.

![[attachments/]]
