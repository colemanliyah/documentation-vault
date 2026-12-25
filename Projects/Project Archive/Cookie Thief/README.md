---
title: Cookie Thief
status: completed
tags:
  - project
  - archive
  - dark-patterns
  - interaction-design
  - game
portfolio: https://www.liyahcoleman.studio/
repo:
---

# Cookie Thief

***What if you gave away your data without ever noticing?***

![The three steps of the trap](attachments/cookie-thief-demo.gif)

**Contents:** [Overview](#overview) · [Final](#final) · [Process](#process) · [Challenges](#challenges) · [Future](#future)

## Overview

| | |
|---|---|
| A dark pattern disguised as a game. When the subway goes into a tunnel and your signal drops, the page turns into a mouse game, our take on the Chrome dinosaur game. While you tap, the page quietly reloads, and your next tap accepts the cookies.<br><br>**Audience:** people riding the subway home at the end of the day, when most of their attention is already spent.<br><br>**Keywords:** Dark Patterns, Interaction Design, Prototyping, User Testing | **Team:** Liyah Coleman and Amanda Zhang<br><br>**My role:** Concept, wireframes, web prototype and user testing<br><br>**Class:** Dark Patterns (DM-GY 9103)<br><br>**Status:** Completed, [play it](https://amanda.wiki/cookie-thief.html) |

## Final

1. **Addictive design:** the signal drops, and you start tapping to play.
2. **Sneaking:** a thin blue bar reloads the page where you aren't looking.
3. **Forced action:** the cookie card appears with Accept right under your thumb.

![Speed graphic: 60% to 100%](attachments/cookie-thief-speed.png)

**Results:** in the first version, 60% of testers tapped Accept without noticing the cookie card. In the final version, 100% did. Once they were told, all of them said they would have rejected the cookies. This was a small test, with 5 playtesters in total.

---

# Process

**Key decisions**
1. [Hide the pop-up in the flow](#1-goal) instead of interrupting it
2. [Move from web to mobile](#3-from-web-to-mobile)
3. [Keep a Reject button](#4-the-cookie-card), so there is technically a choice
4. [Speed the game up](#5-speeding-up) as you play

## 1. Goal

We started with around 30 ideas about coercion and learned behavior, from survey traps to subway ads, and picked the game because people already play when they're bored and waiting for wifi.

- Build the pop-up into the game, so it never feels like an interruption
- Retrain the habit from [pop-up] → [close the tab] to [pop-up] → [give us information]
- Collect data from a moment of boredom, and hide it where nobody is looking

## 2. Sketches and wireframes

| Can't exit | Falling cookies | Gesture training |
|---|---|---|
| ![Sketch of a pop-up you can't exit](attachments/cookie-thief-sketch-cant-exit.jpg) | ![Sketch of catching falling cookies](attachments/cookie-thief-sketch-falling-cookies.jpg) | ![Sketch of gesture training](attachments/cookie-thief-sketch-gesture-training.jpg) |
| Try to exit, the dinosaur cries, and it pops up again | Catch the cookies in a game you can't leave | Train a gesture, then measure how long until people press Accept |

| Hiding the disclosure | Feed, game over, restart |
|---|---|
| ![Wireframe with the disclosure in the error text](attachments/cookie-thief-wireframe-disclosure.jpg) | ![Wireframe of the feeding loop](attachments/cookie-thief-wireframe-feed-loop.jpg) |
| The user is informed, but inside the offline error text: `DNS_PROBE_FEEDING_THE_DINO_STOLE_YOUR_COOKIES` | Every round repeats the same click, with urgency built in |

**Feedback:** the class pointed us to WarioWare, where each micro-game trains one action. We took that and made the game's own tap the gesture we train, so the same tap lands on Accept.

## 3. From web to mobile

**Decision:** move to mobile. On the subway you're on your phone, and your thumb stays in one spot.

| Web prototype | First mobile version |
|---|---|
| ![Web prototype](attachments/cookie-thief-web-prototype.gif) | <img src="attachments/cookie-thief-mobile-v1.png" width="260" alt="First mobile version"> |

## 4. The cookie card

Amanda's first prototype had no way to reject the cookies.

**Decision:** add a choice, then make it hard to use. Reject is small and stays in the corner. Accept is big and moves to wherever you last tapped.

We also mocked up an honest version, to show that the design is what does the work.

| Trap | Honest: you choose to reload | Honest: equal buttons |
|---|---|---|
| ![Trap card](attachments/cookie-thief-trap-card.png) | ![Honest reload message](attachments/cookie-thief-honest-reload.png) | ![Honest card](attachments/cookie-thief-honest-card.png) |

## 5. Speeding up

At a steady speed, there was a beat between taps, and in that beat 40% of testers saw the card and stopped.

**Decision:** speed the game up gradually. By the time the card appears, the thumb is already moving.

## 6. User testing

![Three user tests](attachments/cookie-thief-user-tests.gif)

We said it was a playtest of a dinosaur game remake, recorded the screens, and never mentioned cookies. Afterwards we asked:

- What is this application? What happened?
- How did the experience make you feel?
- What are your thoughts on the design and UI?

Most people were confused, because the card was gone before they could register it.

## Challenges

- **The reload was too noticeable.** In my web prototype the speed worked well, but people had time to realize what was going on. We combined my speed with Amanda's quieter reload.
- **Forcing people wasn't enough.** There had to be a choice for the trick to be about how people choose.

## Future

- Test with more people, to see if the result holds
- Add sound and haptics, such as a "signal is back" chime before the card
- Show players what they agreed to at the end
- Try more rounds with bigger asks: cookies, email, notifications, location
