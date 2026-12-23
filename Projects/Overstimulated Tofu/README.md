---
title: Overstimulated Tofu (Bio-Cube)
status: completed
tags:
  - project
  - biofabrication
  - sustainable-design
portfolio: https://www.liyahcoleman.studio/
repo: https://github.com/colemanliyah/OverstimulatedTofu
---

# Overstimulated Tofu (Bio-Cube)

![Overstimulated Tofu](attachments/overstimulated-tofu-51.png)

**Contents:** [Overview](#overview) · [Showcase + Demo](#showcase--demo) · [Playtesting + Reactions](#playtesting--reactions) · [Conclusion](#conclusion) · [Process](#process) · [Archive](#archive)

## Overview

***What if you could see the thing you're consuming become overstimulated?***

| | |
|---|---|
| A responsive biomaterial cube that turns consumption into a visible consequence. As people approach, its breathing mechanism shifts and deforms, nudging them from curious exploration toward care and restraint.<br><br>**Keywords:** Biocomposites, Hydrogel, Fusion 360, Bambu Studio, Microcontroller, Actuators | **Team Members:** Beverly Yip, with help from Yesuel Song, Matt Griffin, Alana and Audrey Oh (shop staff)<br><br>**My role:** Creating Biocomposite, 3D Modeling, Linear Actuator<br><br>**Status:** Completed, [GitHub](https://github.com/colemanliyah/OverstimulatedTofu)<br><br>**Notion logs:** [Curious Cube](https://app.notion.com/p/Curious-Cube-2fd08153eea380f5b0dbd1a3d21a8814) · [Final Continuation](https://app.notion.com/p/Final-Curious-Cube-Continuation-33e08153eea380f0849cc2e21d122bf9) (extra photos and videos) |

## Showcase + Demo

| | |
|---|---|
| ![](attachments/overstimulated-tofu-36.png) | ![Demo](attachments/overstimulated-tofu-37.gif) |

| | | |
|---|---|---|
| ![](attachments/overstimulated-tofu-38.png) | ![](attachments/overstimulated-tofu-39.png) | ![](attachments/overstimulated-tofu-40.png) |

## Playtesting + Reactions

*Playtest used the first cube, with the scissor mechanism.*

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

## Conclusion

A slow technology about interaction carrying consequence. Through sensing and actuation, the cube turns curiosity into visible cost, moving through three behavioral states as it grows more overstimulated over time.

---

# Process

Just like us, every living organism gets overstimulated. We set out to make a biomaterial cube from an agar agar biocomposite that senses human proximity and responds with a servo-driven breathing mechanism, like a living organism reacting to an overstimulating environment.

**Key decisions**
1. [Adapt an existing mechanism](#1-kinetics) instead of building movement from scratch
2. [Scissor actuator](#2-moving-walls-linear-actuators) over a 3D-printed gear actuator, with washers to fix friction. This powered the first cube, which we playtested
3. [Agar + glycerin + MCC + calcium chloride](#3-making-the-bioplastic) as the final material, kept in the fridge to control drying
4. [Small mechanism + larger servo](#5-mechanism-fit-and-servo) for torque inside a small cube
5. [LiDAR → ultrasonic](#6-assembly-and-interaction) for three distance-based behaviors
6. [Rack-and-pinion for the final version](#7-final-continuation-three-cubes), modeled in Fusion 360, when the scissor wouldn't scale down

## 1. Kinetics

My first idea was a moving mechanism inside the box: a motor with offset weights.

- **Feedback:** there likely wouldn't be enough force to move the box. Try a solenoid or an active gyroscope.
- An active gyroscope seemed too heavy, and braking the spinning wheel would be hard. Vibration motors kept coming back.
- **Feedback:** use traditional ways of making motion instead of recreating them. Focus on enclosing and hiding an existing mechanism.

Ideas to prototype: weights on the four corners, a solenoid, existing rotation or linear mechanisms hidden under the box, a covered ball bearing driven by a sensor or motor. Considerations: the biomaterial walls, friction, and whether components can be enclosed.

**Decision:** adapt an existing mechanism, prioritizing reliable movement that could be fully enclosed and hidden.

| | |
|---|---|
| ![](attachments/overstimulated-tofu-01.png) | ![](attachments/overstimulated-tofu-02.png) |

## 2. Moving walls: linear actuators

Options: a simple linear actuator (rack and pinion), a scissor linear actuator, or a wedge between the walls. The plain linear actuator needed a rigid body to hold the weight in place, which was harder to enclose than a scissor mechanism.

| | Approach 1: printed linear actuator | Approach 2: scissor actuator |
|---|---|---|
| ![](attachments/overstimulated-tofu-03.png) | Printing gear mechanisms is hard, especially from someone else's files; the linear part got stuck. The spaces are tiny, so the print has to be very accurate. | 3D printed and assembled with M3 nuts and screws. Friction made it inconsistent. **Fix:** reprinted on better printers and added washers between the joints, which helped a lot. |
| | ![](attachments/overstimulated-tofu-04.png) | ![](attachments/overstimulated-tofu-06.gif) |
| | ![](attachments/overstimulated-tofu-05.png) | ![](attachments/overstimulated-tofu-07.png) |

Plan: attach both sides of the mechanism to rigid walls tucked inside the biomaterial box.

<details>
<summary>Servo sweep test code</summary>

```cpp
#include "Servo.h"
Servo servoMotor;
int servoPin = 9;
void setup() {
  Serial.begin(9600);
  servoMotor.attach(servoPin);
}
void loop() {
  servoMotor.write(0);   Serial.println("Servo at 0 degrees");   delay(3000);
  servoMotor.write(90);  Serial.println("Servo at 90 degrees");  delay(3000);
  servoMotor.write(180); Serial.println("Servo at 180 degrees"); delay(3000);
  servoMotor.write(90);  Serial.println("Servo back at 90 degrees"); delay(3000);
}
```
</details>

## 3. Making the Bioplastic

**Goal:** a material flexible enough to morph and show the cube's breathing behavior, but rigid enough to hold its shape without breaking. Recipes were tracked in the [bioplastic tests sheet](https://docs.google.com/spreadsheets/d/1yA1I13xUT8bLluwK8IRHRRIifeXFShI6pINtCTUZNsk).

| Approach 1: Agar + glycerin sheet | Approach 2: + psyllium, calcium carbonate (box mold) |
|---|---|
| **Recipe:** 8 g agar · 13.5 g glycerin · 400 ml water<br><br>Full sheet with minimal shrinkage. **Next:** make it thick and rigid enough to hold a cast box, not just decorate one. | **Recipe:** 180 g water · 5–6 g agar · 6–8 g glycerine · 8–12 g calcium carbonate · 1 g psyllium (crack resistance), cast in a small cube mold<br><br>Solid mass only ~11.5%. The exposed bottom dried first, pulled on the walls and cracked. **Next:** slow drying for the first 24 hours, demold, keep air drying; try a stronger filler. |
| ![](attachments/overstimulated-tofu-08.png)<br>*After about a week of drying* | ![](attachments/overstimulated-tofu-09.png)<br>![](attachments/overstimulated-tofu-10.png)<br>*After 32 hours, then after over a week* |

| Approach 3: + wood flour filler | Approach 4: back to agar + glycerin, cube mold |
|---|---|
| **Recipe:** 400 ml water · 16 g agar · 10 g glycerin · 40 g wood flour<br><br>Solid mass ~14%, still too low (target 25–30%). Water evaporated and the cast shriveled and warped unevenly. Too rigid for our purposes anyway. | **Recipe:** 400 ml water · 8 g agar · 18 g glycerin · gauze around the center; bowl over the mold for the first 24 hours<br><br>Back to basics after trouble with fillers. Warped in the induction oven, but a partly wet cube works: the walls flex without tearing. **Control drying:** sealed bag, in the fridge. |
| ![](attachments/overstimulated-tofu-11.png)<br>*Right after casting* | ![](attachments/overstimulated-tofu-13.png)<br>*24 hours after casting, initial demolding* |
| ![](attachments/overstimulated-tofu-12.png)<br>*After the sheet dried* | ![](attachments/overstimulated-tofu-14.png)<br>*After the induction oven* |

### Approach 5 (chosen): agar, glycerin, MCC, calcium chloride

| | |
|---|---|
| **Recipe:** 600 ml water · 15 g agar · 20 g glycerin · 30 g MCC · 30 g calcium chloride · gauze around the center<br><br>A last-ditch try with fillers, and we got lucky: the right balance of flexible and sturdy. | ![](attachments/overstimulated-tofu-15.png)<br>![](attachments/overstimulated-tofu-16.png) |

**What I learned**

| Material type | Effect |
|---|---|
| Fibers (gauze) | stop cracks, allow flexible structures |
| Particle fillers | increase rigidity and dimensional stability |

| Solid mass % | Effect |
|---|---|
| 0–10% | loose structure, prone to shrinking |
| 10–20% | flexible structure |
| 20–35% | rigid composite structure |

**Sewing test:** agar agar tore more easily than MCC. MCC with gauze stayed flexible after days of drying and barely warped. Cardboard holds the mechanism better than a paper plate; stiffer plates may be needed.

## 4. Casting to silicone molds

The first mold big enough for the mechanism made a rectangular, gem-like box that told a different story. A second mold still meant giving up an actual cube. The problem: a mechanism we'd spent a long time perfecting was too big for the molds we wanted.

| Our mechanism worked in these molds, but… | Problem: we wanted a cube | Solution: scale the mechanism down (which we tried to avoid) and cast at our ideal cube size |
|---|---|---|
| ![](attachments/overstimulated-tofu-17.png) | ![](attachments/overstimulated-tofu-19.png) | ![](attachments/overstimulated-tofu-21.png) |
| ![](attachments/overstimulated-tofu-18.png) | ![](attachments/overstimulated-tofu-20.png) | ![](attachments/overstimulated-tofu-22.png) |

> Earlier strips were warping, so I kept the cube mold in the fridge to slow drying and control its lifespan.

## 5. Mechanism fit and servo

- **Scaling down:** scaling isn't just dragging a corner (lesson from Intro to Fab). The servo hole was fixed, so the legs couldn't change much without going out of proportion. I switched to a smaller SG90 servo, scaled the mechanism in Bambu, and it worked.
- **Hardware:** M3 holes were too small for M3 screws, so we used M2 screws and washers, which were loose. A hole slightly under M2 would give a press fit.
- **Torque test:** the SG90 could turn the mechanism. Breakthrough.
- **Problem:** in the cube, the SG90 couldn't push the walls. Getting a smooth scissor that fits *and* moves the walls was very hard. (We didn't document this part.)
- **Fix (from peers):** only the servo head coming out and a stable servo matter; the servo doesn't need a snug pocket. So: the small mechanism with a larger servo.
- **Height:** a screw-to-servo-head connection was too tall, so we sanded it to take a proper servo head. Still slightly tall, so I raised the lid with superglue and scrap pieces.

| | |
|---|---|
| ![](attachments/overstimulated-tofu-23.png) | ![](attachments/overstimulated-tofu-25.png) |
| ![](attachments/overstimulated-tofu-24.png) | ![](attachments/overstimulated-tofu-26.png) |

## 6. Assembly and interaction

| Carving the hole for the proximity sensor (very tricky, the material is sensitive) | Off the breadboard, powered by four 1.5 V alkaline batteries |
|---|---|
| ![](attachments/overstimulated-tofu-28.png) | ![](attachments/overstimulated-tofu-30.png) |
| ![](attachments/overstimulated-tofu-29.png) | ![](attachments/overstimulated-tofu-31.png) |

| First iteration: LiDAR | Second iteration: ultrasonic |
|---|---|
| Idle "breathing," light wall pulses, expansion when someone approaches and contraction when they leave. | Three behaviors: breathing when recognized, rapid expansion when approached, slow continuous expansion when someone gets too close. |
| ![](attachments/overstimulated-tofu-32.png) | ![](attachments/overstimulated-tofu-34.png) |
| ![](attachments/overstimulated-tofu-33.png) | ![](attachments/overstimulated-tofu-35.png) |

I made a backup mold and set up the final one for the presentation. Logo by Beverly.

## 7. Final continuation: three cubes

**Plan:** three cubes, each with a different intangible sensor, all using the same push-against-the-walls mechanism. Each senses the body without touch, and as stimuli accumulate the mechanism expands outward.

| Sensor | Represents |
|---|---|
| Photoresistors | light: visual overstimulation |
| Thermometer / IR thermometer | heat: accumulated presence (a slow interaction) |
| Capacitive | proximity: physical touch, invasion of space |
| IR beam | proximity: invasion of space |
| Ultrasonic or IR | proximity: too many people |

**Mechanism: the scissor wasn't working.** Scaling a premade file kept breaking the tolerances and holes, and I didn't understand it well enough to build one from scratch, so I pivoted to something I could prototype and understand faster.

- **Explored:** cardboard and laser-cut rack and pinions (reference: Hyunjoo Oh's Up-Down + Rack and Pinion), premade gear-based 3D files, and a sliding mechanism. The box is only 4.2 cm tall, and off-the-shelf gear systems need more room than that.
- **Final (chosen): rack and pinion.** I learned Fusion 360 and modeled my own rack and pinion to fit the box. This is the mechanism in the final version.

![](attachments/overstimulated-tofu-27.png)

**Conceptual pivot:** not all interactions have a cost. Unconscious or excessive interaction does. The piece is about making someone realize they crossed a line and are now responsible for harm. Direction: proximity may be the best sensor; keep the cube form but soften it; behavior should accumulate into slow damage.

**Open questions**
- Is a silicone cube mold the right form, or does it feel too neutral and geometric?
- Which sensor best carries the narrative: light (heat/light metaphor) or proximity (curiosity, hesitation)?
- Three motion behaviors to try: slow move in then pop out, stretching the sides a lot, gradual collapsing.

**For the open call:** how can an interface communicate consequence without language, so people infer their own impact from subtle material and behavioral changes? Placement: semi-dark space, window or corner installation, media arts lab, table-height object or pedestal. Behavior: time-based deformation.

**Next steps**
- See Beverly's blog for our version of adding optic fibers (Week 7, Midterms).
- Make 3–5 overstimulated cubes, each with a different intangible sensor.

---

# Archive

Text cut from the portfolio site, kept for reference.

**Original conclusion:** Overstimulated Tofu was a slow technology that explored how interaction carries consequence by inviting users to engage with a responsive bio-based object that physically deforms over time. Through a feedback loop of sensing and actuation, the system translates curiosity-driven input into visible "cost," shifting the user's relationship from exploration to care and restraint. Working with biomaterials as my practice, I use their malleability and responsiveness to embody this tension between interaction and consequence. The cube had three behavioral states, gradually becoming overstimulated over time.

**Original overview:** A responsive biomaterial cube that turns human consumption into a visible consequence. As viewers approach, the cube's breathing mechanism shifts and deforms, revealing how observation and overconsumption can overwhelm a living system.
