---
title: Cookie Thief
status: completed
tags:
  - project
  - behavioral-psychology
  - systems
  - attention-economy
  - play
portfolio: https://www.liyahcoleman.studio/
repo:
---

# Cookie Thief

***What happens to boredom when every idle moment can be sold?***

![The three steps of the trap](attachments/cookie-thief-demo.gif)

**Contents:** [Overview](#overview) · [Final](#final) · [Process](#process) · [Challenges](#challenges) · [Future](#future)

## Overview

| | |
|---|---|
| A subway tunnel is one of the last places where you lose signal and have to be bored. Cookie Thief is a playful look at how systems get into that gap. The signal drops, a mouse game appears (our take on the Chrome dinosaur game), and you start tapping. While you play, the page quietly reloads, and your next tap gives away your data.<br><br>I made it to understand how habit, boredom and the spaces we move through shape what we do.<br><br>**Who it's about:** people riding the subway home at the end of the day, when most of their attention is already spent.<br><br>**Keywords:** Behavioral Psychology, Systems, Architecture, Attention Economy, Play | **Team:** Liyah Coleman and Amanda Zhang<br><br>**My role:** Concept, sketches, web prototype and playtesting<br><br>**Class:** Dark Patterns (DM-GY 9103)<br><br>**Status:** Completed, [play it](https://amanda.wiki/cookie-thief.html) |

## Final

The trap works in three steps:

1. **Addictive design:** the signal drops, and you start tapping to play.
2. **Sneaking:** a thin blue bar reloads the page where you aren't looking.
3. **Forced action:** the cookie card appears with Accept right under your thumb.

![Speed graphic: 60% to 100%](attachments/cookie-thief-speed.png)

**Results:** in the first version, 60% of testers tapped Accept without noticing the cookie card. In the final version, 100% did. Once they were told, all of them said they would have rejected the cookies. This was a small test, with 5 playtesters in total.

---

# Process

**Key decisions**
1. [Start from boredom](#1-boredom-as-an-opening), a moment people already fill by playing
2. [Set it on the subway](#3-set-on-the-subway), where there's no signal and nothing to do
3. [Keep a way to say no](#4-a-choice-that-habit-makes-first), so habit has something to beat
4. [Speed the game up](#5-speeding-up), so the reflex comes before the thought

## 1. Boredom as an opening

We started with around 30 ideas about coercion and learned behavior, from survey traps to subway ads, and picked the game because people already play when they're bored and waiting for wifi. We wanted to see:

- **Habit:** can [pop-up] → [close the tab] be retrained into [pop-up] → [give us information]?
- **Attention:** what can happen in the parts of the page where nobody is looking?
- **Boredom:** what can be taken from a moment that used to be empty?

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

## 3. Set on the subway

**Decision:** move from web to mobile. In a tunnel there's no signal and nothing to do, so you reach for whatever is on your phone, and your thumb stays in one spot.

| Web prototype | First mobile version |
|---|---|
| ![Web prototype](attachments/cookie-thief-web-prototype.gif) | <img src="attachments/cookie-thief-mobile-v1.png" width="260" alt="First mobile version"> |

## 4. A choice that habit makes first

Amanda's first prototype had no way to reject the cookies.

**Decision:** add a choice, then make it hard to use. Reject is small and stays in the corner. Accept is big and moves to wherever you last tapped.

We also mocked up an honest version. It's the same game, so the difference shows how much the setup decides for you.

| Trap | Honest: you choose to reload | Honest: equal buttons |
|---|---|---|
| ![Trap card](attachments/cookie-thief-trap-card.png) | ![Honest reload message](attachments/cookie-thief-honest-reload.png) | ![Honest card](attachments/cookie-thief-honest-card.png) |

## 5. Speeding up

At a steady speed, there was a beat between taps, and in that beat 40% of testers saw the card and stopped.

**Decision:** speed the game up gradually. By the time the card appears, the thumb is already moving.

## 6. Playtesting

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
