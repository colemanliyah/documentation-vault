---
title: Using AI to Predict Dream Recall
status: completed
tags:
  - project
  - archive
  - machine-learning
  - eeg
  - dreams
portfolio: https://www.liyahcoleman.studio/
repo:
---

# Using AI to Predict Dream Recall

*Can we accurately predict, with AI algorithms, if someone will recall their dream when they wake up?*

[![Title slide of the final presentation](attachments/dream-recall-thumbnail.png)](attachments/dream-recall-presentation.pptx)

**Contents:** [Overview](#overview) · [Final](#final) · [Process](#process) · [Challenges](#challenges) · [Learnings + Future](#learnings--future)

## Overview

| | |
|---|---|
| My high school senior capstone and first research project. I took raw EEG recordings from a [2017 sleep study](https://www.nature.com/articles/nn.4545) by the University of Wisconsin-Madison, filtered them, and trained machine learning models to predict whether a person woke up remembering a dream.<br><br>**Keywords:** Machine Learning, EEG, FFT, Dreams | **My role:** Senior thesis, in collaboration with Intel<br><br>**Onsite mentors:** Claire Jackoski, Mariano Phielipp and Soe Soethiha<br><br>**School advisor:** Charlotte Hagerman<br><br>**Status:** Completed, Spring 2019 |

> **Note:** this project is kept in its original form. With what I know now about machine learning and research, I can see where my vocabulary and understanding were off, but it still tells a story of learning and growth.

## Final

| Report | Presentation | Blog |
|---|---|---|
| [Read the report (PDF)](attachments/dream-recall-report.pdf) | [Open the slides (PPTX)](attachments/dream-recall-presentation.pptx) | [All 20 posts, in one file](Blog.md) or on the [blog itself](https://predictingdreamrecall.blogspot.com/) |

**Results:** each row and column is one of three classes: no dream, dream without recall, dream with recall. A good model would have its high numbers on the diagonal.

| Support Vector Machine | Random Forest |
|---|---|
| **104** · 33 · 54<br>70 · **40** · 46<br>93 · 49 · **53** | **4** · 2 · 4<br>7 · **3** · 1<br>9 · 2 · **4** |
| 197 of 542 correct (36%) | 11 of 36 correct (31%) |

Neither model could predict dream recall yet. With three classes, guessing at random gets about 33%.

---

# Process

**Key decisions**
1. [Use machine learning](#1-question) instead of the linear, statistical models earlier studies used
2. [Stay with Python](#3-tools) instead of switching to MATLAB's EEGLAB
3. [Turn 150,000 readings per channel into 4 features](#4-from-raw-signal-to-features)
4. [Compare two models](#5-models) instead of relying on one

## 1. Question

Some people remember their dreams when they wake up and others don't, and the reasons aren't well defined. I chose the topic because of what it could say about consciousness and episodic memory, the memory of personal experiences.

## 2. Data

| The cap | 256 channels | One awakening | 11 awakenings, one person |
|---|---|---|---|
| ![EEG cap](attachments/eeg-cap.jpg) | ![Map of the EEG channels](attachments/eeg-channel-map.png) | ![Signal of one awakening](attachments/one-awakening.png) | ![Signals of eleven awakenings](attachments/eleven-awakenings.png) |

- **32 people** were recorded while sleeping, then woken up and asked if they had been dreaming and if they remembered it.
- **283 awakenings** were used, out of 287. Four were removed because their sleep stage or class was unclear.
- **150,000 readings x 256 channels** for each awakening: five minutes at 500 samples per second.

## 3. Tools

| Intel | My badge | EEG lab visit |
|---|---|---|
| ![Intel lobby](attachments/intel-lobby.jpg) | ![Intel guest badge](attachments/intel-badge.jpg) | ![Room at the EEG lab](attachments/eeg-lab-visit.jpg) |

I worked on site at Intel, visited the EEG lab at Arizona State University, and checked my ideas with Dr. Raphael Vallat, a sleep researcher at UC Berkeley. The ASU lab suggested EEGLAB, but it was slow and meant learning MATLAB on top of everything else.

**Decision:** stay with Python.

## 4. From raw signal to features

There were far more features than samples, which leads to overfitting: the model memorizes the data it has seen and does poorly on anything new. Most of the project went into shrinking the data.

| Step | What it does | What's left |
|---|---|---|
| **Butterworth filter** | Keeps 0.3 to 50 Hz and removes noise such as sweat and head movement | 150,000 x 256 |
| **Fourier transform** | Turns voltage over time into power by frequency, averaged into four bands: delta (1-4 Hz), theta (4-8 Hz), alpha (8-14 Hz) and high (20-50 Hz) | 4 x 256 |
| **Brain regions** | Groups the channels into 13 regions and picks one random channel from each per run | **4 x 13** |

| Before and after the filter | Sleep spindle |
|---|---|
| ![Raw and filtered signal](attachments/butterworth-before-after.png) | ![Sleep spindle](attachments/sleep-spindle.png) |
| Raw signal in blue, filtered in orange | Quick bursts during sleep that I came across while reading on dreaming |

## 5. Models

I first planned one machine learning and one deep learning model. Deep learning needs more samples than features, and 283 awakenings wasn't enough, so I compared two machine learning models.

| Machine learning vs. deep learning | Support Vector Machine | Random Forest |
|---|---|---|
| ![Machine learning and deep learning](attachments/deep-vs-machine-learning.png) | ![Support Vector Machine](attachments/svm.png) | ![Random Forest](attachments/random-forest.png) |
| Deep learning finds the features itself. In machine learning, you choose them | Finds the line that best separates the classes | Combines many decision trees. Handles overfitting well and shows which features matter |

| Neural network | Deep neural network |
|---|---|
| ![Neural network](attachments/neural-network.png) | ![Deep neural network](attachments/deep-neural-network.png) |

## Challenges

| Challenge | What I did or learned |
|---|---|
| **Too many features** for the number of samples | Filtering, frequency bands and brain regions brought them down to 4 x 13 |
| **Misunderstanding the Butterworth filter:** I thought it reduced the number of data points | It only limits the frequency range. I published a corrections post and updated my plan |
| **My hard drive failed** right before building the first model | I recovered it after 48 hours |
| **Slow code:** each person's file was about 1.2 GB, and a full run took over 17 hours | I installed more memory in my computer |
| **Working independently** for the first time | I set small checkpoints and learned how to ask for help |

## Learnings + Future

**Learnings**
- Most of a machine learning project is understanding and preparing the data.
- Learning something new often means unlearning it first.
- Physics and calculus became useful outside of the classroom.

**Future**
- Try more models and adjust the parameters
- Compare REM and NREM sleep, and different time windows
- Trace the results back to the brain regions that matter most for recall
