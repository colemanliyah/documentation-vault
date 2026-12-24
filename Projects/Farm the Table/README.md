---
title: Farm the Table
status: completed
tags:
  - project
  - energy-harvesting
  - game
  - sustainable-design
portfolio: https://www.liyahcoleman.studio/
repo:
---

# Farm the Table

![People playing Farm the Table](attachments/farm-the-table-demo.gif)

**Contents:** [Overview](#overview) · [Final](#final) · [Feedback](#feedback) · [Process](#process) · [Challenges](#challenges) · [Future](#future)

## Overview

| | |
|---|---|
| A multiplayer energy-harvesting game. Players tap piezo harvest pads to store enough energy to "grow" and harvest fruit. It runs without batteries or external power, and explores playful, tactile interaction through self-generated energy.<br><br>**Keywords:** Energy Harvesting, Circuitry, Piezos, Silicone Casting | **Team:** Self-initiated<br><br>**Status:** Completed, presented at the NYC Resistor show (June 2026) |

## Final

| | |
|---|---|
| ![Both boards](attachments/farm-the-table-final-boards.jpg) | ![One board](attachments/farm-the-table-final-board.jpg) |

| | | |
|---|---|---|
| ![Players on one board](attachments/farm-the-table-playtest-1.jpg) | ![Both boards from above](attachments/farm-the-table-final-boards-top.jpg) | ![Two players](attachments/farm-the-table-playtest-2.jpg) |

## Feedback

- Make the LED light last longer, maybe with a small battery
- Add more resistance to each LED, so it's clearer which fruit takes more energy
- It works as short-term play. Longer play would need slower, bigger decisions
- Make the baskets larger and more complex
- Keep score automatically
- Add a grand finale with all the LEDs, such as a last switch that releases all the stored energy at once

---

# Process

**Key decisions**
1. [Move from a box to a circle](#2-designing-for-multiplayer-play), so people can play together
2. [Wire the piezos in series](#2-designing-for-multiplayer-play) to build up voltage
3. [Remove the meter](#3-removing-the-meter), so players learn by feel
4. [Cast silicone pads](#4-tactility-and-silicone-molds) for a more tactile, cohesive look

## 1. Housing the piezos

Piezo discs generate energy when their ceramic layer bends. Early prototypes used a box designed for strong tapping.

| Testing a piezo | Box, front | Box, top |
|---|---|---|
| ![Piezo lighting an LED](attachments/farm-the-table-piezo-test.gif) | ![Front of the box](attachments/farm-the-table-box-front.jpg) | ![Top of the box](attachments/farm-the-table-box-top.jpg) |

## 2. Designing for multiplayer play

**Decision:** move to a circle to encourage people to play together. The piezos are wired in series to build up voltage, so two players per board can generate energy together.

| Sketch | First round prototype |
|---|---|
| ![Sketch](attachments/farm-the-table-sketch.jpg) | ![First round prototype](attachments/farm-the-table-round-prototype.jpg) |

| Two boards | With all four buttons |
|---|---|
| ![Two cardboard boards](attachments/farm-the-table-two-boards-prototype.jpg) | ![Board with four buttons](attachments/farm-the-table-round-prototype-buttons.jpg) |

## 3. Removing the meter

Early versions had a multimeter that showed the stored voltage.

**Decision:** remove it. It didn't fit the game's visual language, and without it players build their own sense of how much energy each fruit needs.

| | |
|---|---|
| ![Playing the cardboard version](attachments/farm-the-table-meter-1.gif) | ![Close-up of the cardboard version](attachments/farm-the-table-meter-2.gif) |

## 4. Tactility and silicone molds

**Decision:** cast silicone pads for the piezos, to make the game more tactile and cohesive. They also changed how people play: without them, pressing generated the most energy. With them, tapping took over.

![Blue silicone pads](attachments/farm-the-table-silicone-molds.jpg)

## Challenges

| Challenge | What I did |
|---|---|
| **Securing the piezos:** the discs are fragile and need a surface that can vibrate | The box couldn't hold them securely. The round board replaced it, with silicone pads over the piezos |
| **Generating enough energy** by hand | Wired the piezos in series to build up voltage |
| **Showing energy without numbers** | Removed the meter, so players judge how much each fruit needs |

## Future

The next version would build on the [feedback](#feedback): longer-lasting light, clearer differences between fruits, and longer play.
