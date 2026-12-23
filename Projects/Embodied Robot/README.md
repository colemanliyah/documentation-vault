---
title: Embodied Robot
status: completed
tags:
  - project
  - llm
  - robotics
  - ros
  - accessibility
portfolio: https://www.liyahcoleman.studio/
repo: https://github.com/colemanliyah/LLM-TurtleBot-Agent
---

# Embodied Robot

![TurtleBot3 following directions from an LLM](attachments/embodied-robot-03.gif)

**Contents:** [Overview](#overview) · [Demo](#demo) · [Process](#process) · [Challenges](#challenges) · [Learnings + Future](#learnings--future)

## Overview

***What if you could talk to a robot without having to speak?***

| | |
|---|---|
| An embodied agent that connects a large language model to a TurtleBot3 through ROS, so the robot can navigate on its own from a typed request. The goal was to improve communication with at-home robots, particularly for people with speech impediments such as stuttering or aphasia, and to explore ways to make embodied agents more reliable.<br><br>**Keywords:** LLM, Robotics, ROS, Hugging Face, Unity, Accessibility | **Team:** Self-initiated project, in collaboration with Hassam Khan Wazir at the NYU Mechatronics and Robotics Lab<br><br>**My role:** Conception of the idea, coding (LLM, Python and TurtleBot3 communication, running the LLM via Hugging Face), and demoing actions on the live robot<br><br>**Status:** Completed (June to September 2024), [GitHub](https://github.com/colemanliyah/LLM-TurtleBot-Agent)<br><br>**Hardware:** TurtleBot3 with a Raspberry Pi 4. Earlier version: humanoid toy robot, Arduino, IR transmitter |

## Demo

The robot performed successfully on all the test cases we tried. Left: the terminal, with the model's answer and the commands being sent. Right: the robot on the taped grid.

![Demo](attachments/embodied-robot-03.gif)

**The run in the demo:** (1,2) to (1,1), then (3,2), then (0,4), then (4,0), and back to (1,2).

**How it works**

1. The robot's current position and target are written into a short prompt.
2. Llama-3.1-70B answers with a list of grid moves, such as `["right", "right", "up"]`.
3. A Python script turns those into robot commands based on which way it's facing: `turn right`, `step forward`, and so on.
4. A ROS node drives the TurtleBot one command at a time.
5. The new position and direction are saved for the next request.

---

# Process

**Key decisions**
1. [Typed commands instead of gestures](#2-unity-prototype): gesturing takes physical effort, and the sensor was inconsistent
2. [Prototype in Unity first](#2-unity-prototype), before touching hardware
3. [Toy robot → TurtleBot3](#4-new-approach-turtlebot3), for a robot we had more control over
4. [Only three actions](#4-new-approach-turtlebot3): step forward, turn left, turn right
5. [Llama-3.1-70B on a Hugging Face Space](#5-running-the-llm), since smaller models didn't give accurate paths and my computer couldn't run a big one
6. [A detailed system prompt instead of fine-tuning](#6-prompts), so the user prompt could stay simple
7. [The model plans in up/down/left/right; code handles turning](#7-from-words-to-movement)

## 1. Sketch

The idea: control a humanoid toy robot with user commands instead of its remote. The first plan was to use gestures, detected by a camera, to prompt the robot.

**Planned pipeline:** gesture → camera (RGB) → Raspberry Pi → command → Arduino → command → the robot's microcontroller → motors.

![Sketch of the gesture-control pipeline](attachments/embodied-robot-01.png)

## 2. Unity prototype

| | |
|---|---|
| **Challenge:** gesturing took physical effort, and the gesture sensor responded inconsistently.<br><br>**Decision:** shift to a language model, so users type commands for the robot to follow.<br><br>I prototyped the idea in Unity with Hugging Face's Jammo robot:<br>• **First version:** the typed sentence was matched to the closest action in a fixed list (sentence similarity). Below a score of 0.2, Jammo just looked puzzled.<br>• **Next version:** the text went to Llama 3, running locally in Ollama. It returned a *sequence* of actions, which the virtual robot performed one at a time.<br><br>I then adjusted the virtual robot's movement to match how the real toy moved. | [![Unity demo: typing "move forward, slide backward, turn left"](attachments/embodied-robot-04.jpg)](https://drive.google.com/file/d/18sI5XPwLluAHtoYaSOh3PCkNWhI0VuoS/view)<br>*Unity demo. Click to watch (11 MB, Drive)* |

## 3. LLM + Arduino + IR

The model interpreted a command from the prompt, then the matching infrared signal was sent through an Arduino, so the toy picked it up as if it came from its own remote.

| Commanding the robot with the remote | Commanding the robot with the LLM and IR signal |
|---|---|
| [![Remote](attachments/embodied-robot-05.jpg)](https://drive.google.com/file/d/1ejChb0Uy68cQHxXT2qcIZYNTvoTiuoK7/view)<br>*Click to watch (35 MB, Drive)* | [![LLM and IR](attachments/embodied-robot-06.jpg)](https://drive.google.com/file/d/18wG9_3FuCT_mxX224Z3iFx66Ou6izEWh/view)<br>*Click to watch (13 MB, Drive)* |

**How the signal worked:** each action (slide, step, turn) was stored as the raw timing pattern of its IR signal. The pattern went to the Arduino over serial, and the Arduino replayed it through an IR LED at 38 kHz.

**Limitation:** the toy's IR receiver was weak, so it responded inconsistently to each command. That made it hard to send several signals in a row for multi-step instructions.

**Decision:** move to a more advanced robot that we had more control over.

## 4. New approach: TurtleBot3

| | |
|---|---|
| **Decision:** simplify the problem. The robot only needs to "step forward," "turn left" or "turn right."<br><br>**Setup**<br>• ROS Humble on the Raspberry Pi 4 inside the robot<br>• TurtleBot3 ROS packages to manage its movement<br>• A custom ROS package so the robot could receive and carry out instructions from the LLM | ![TurtleBot3](attachments/embodied-robot-02.png) |

## 5. Running the LLM

We used **Llama-3.1-70B**, the smallest model in the Ollama framework that could generate accurate navigation paths for the robot. It was too big for my computer, so we set up a Hugging Face Space with Gradio, and I wrote a Python script to talk to the model and relay its instructions to the robot.

The model was not fine-tuned. A system prompt made sure it understood the task.

## 6. Prompts

The appeal of a detailed system prompt was that the user prompt could stay simple. The robot starts out facing north.

**User prompt**

> The robot is at 'start_position': {'x': 25, 'y': 24}. What is the shortest list of actions to take in sequence to get to 'target_position': {'x': 27, 'y': 25}?

**Model response**

> The full list is: ["right", "right", "up"].

**How the system prompt changed**

| First version (toy robot, Llama 3) | Final version (TurtleBot3, Llama-3.1-70B) |
|---|---|
| Robot at (0,0) facing north | Robot on a 50×50 grid, with its position given each time |
| Model had to track direction: step forward, step back, turn left, turn right | Model only picks up, down, left or right |
| Asked for an array of commands | Strict format, a worked example, and an instruction to redo anything formatted wrong |

Both ask for the exact phrase "The full list is:" so the script can find the list in the reply.

<details>
<summary>Full system prompt</summary>

```text
You are controlling a 2 DOF robot on a 50x50 grid. The robot can move one step in any of the four cardinal directions. The robot can perform the following actions:

- 'up': Move one unit up (increasing y coordinate by 1).
- 'down': Move one unit down (decreasing y coordinate by 1).
- 'left': Move one unit left (decreasing x coordinate by 1).
- 'right': Move one unit right (increasing x coordinate by 1).
Given a target coordinate, your task is to calculate and output the shortest sequence of commands that will move the robot from its current position to the target position.

Output Format:
- Begin with the exact phrase: 'The full list is:'.
- Provide the sequence of commands as a JSON array, with each command as a string. Commands must be exactly 'up', 'down', 'left', or 'right'.
- All coordinates should be formatted as JSON objects with keys 'x' and 'y' and integer values. For example, the starting position should be output as {'x': 0, 'y': 0}.
- When calling tools, ensure that all arguments use this JSON object format for coordinates, with keys 'x' and 'y'.
- Example of correct output:
If the target coordinate is {'x': 2, 'y': 3}, your response should include:
'The full list is: ["right", "right", "up", "up", "up"]'

Please ensure that all output strictly adheres to these formats. If any output is not in the correct format, redo the task and correct the output before providing the final answer.
```
</details>

## 7. From words to movement

The model thinks in map directions, but the robot can only turn and go forward. A small script tracks which way the robot is facing and fills in the turns.

| Facing | Model says | Robot does |
|---|---|---|
| North | up | step forward |
| North | right | turn right, step forward |
| North | down | turn right, turn right, step forward |
| East | up | turn left, step forward |

Each command runs for 2 seconds, then the robot stops for a second before the next one. It moves forward at 0.15 m/s, so one grid step is about 0.3 m. There's no sensor feedback: movement is timed, so the robot trusts that each step landed where it should.

---

# Challenges

| Challenge | What we did |
|---|---|
| Gestures were tiring and detected inconsistently | Switched to typed commands and a language model |
| The toy's weak IR receiver missed signals, so sequences failed | Moved to a TurtleBot3 controlled through ROS |
| Too many possible actions | Cut down to step forward, turn left, turn right |
| Smaller models gave inaccurate paths | Used Llama-3.1-70B |
| Not enough GPU at home for a model that size | Ran it on a Hugging Face Space with Gradio |
| Free-form replies are hard for code to read | Strict output format and a fixed phrase in the system prompt |

# Learnings + Future

- **Access is still a barrier.** Despite the rise of open-source language models, getting the resources to work on in-depth projects with emerging technologies at home remains a challenge. I couldn't have run a capable enough model on my own computer.
- **Potential for accessibility.** The project highlighted how AI-driven systems could empower people with cognitive or motor impairments by enhancing or replacing sensory experiences.

**Next steps**
- Use the robot's other senses to give feedback while it carries out a task.
- Fine-tune a smaller model until it does about as well as Llama-3.1-70B.
- Capture richer sensory input from users, to widen accessibility and deepen the interaction, especially for people with sensory or motor limitations.
