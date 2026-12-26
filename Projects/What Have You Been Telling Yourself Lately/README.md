---
title: What Have You Been Telling Yourself Lately?
status: in progress
tags:
  - project
  - sound
  - chanting
  - voice
  - soft-circuit
portfolio: https://www.liyahcoleman.studio/
repo:
---

# What Have You Been Telling Yourself Lately?

***What is left of the things we tell ourselves once the words dissolve?***

![The piece: the setup, hands resting palms up, and someone listening](attachments/yourself-final.jpg)

**Contents:** [Overview](#overview) · [Final](#final) · [Process](#process) · [Challenges](#challenges) · [Future](#future)

## Overview

| | |
|---|---|
| An interactive sound piece that turns your internal dialogue into a chant. You answer the question, or say anything you like, and your voice plays back while the words slowly dissolve into a low drone. You experience it alone, but you can add your voice to a collective chant with the people who came before you.<br><br>I communicate best in stillness, and I get there through chanting and meditation, when words dissolve. Here the words matter less than letting them go.<br><br>**Solo:** your words dissolve into a chant.<br><br>**Collective:** everyone's voices dissolve into one.<br><br>**Keywords:** Sound, Voice, Chanting, Resonance, Soft Circuits | **Team:** Liyah Coleman<br><br>**My role:** Concept, sound design, code, electronics and fabrication<br><br>**Class:** Project Development Studio<br><br>**Status:** In progress, accepted into the "Shades" open call. Now making the audio interface as a textile. |

## Final

**Listen:** [the collective chant](attachments/yourself-collective-chant.mp3) (59 seconds, best with headphones and closed eyes)

The instruction poster, made in Illustrator, sits above the piece:

![Instruction poster: record, listen, add](attachments/yourself-instructions.jpg)

| The setup | Hands in place | Listening |
|---|---|---|
| ![Setup with microphone, headphones and hand interface](attachments/yourself-setup.jpg) | ![Hands resting palms up](attachments/yourself-hands.jpg) | ![Listening with eyes closed](attachments/yourself-listening.jpg) |

---

# Process

**Key decisions**
1. [Make it a chant](#1-from-speech-to-chant), because resonance comes from staying with a sound
2. [Let the voice sink](#2-how-a-voice-becomes-a-chant), so you hear the words go
3. [Keep almost nothing](#3-what-gets-kept), so people can speak freely
4. [Use the hands](#5-designing-the-interface), so it needs very little explaining
5. [Make it soft](#6-a-textile-interface-work-in-progress), a textile that fits the tradition of chanting (work in progress)

## Where it started: Phonetic Portrait

*An earlier project, 2025. I worked on the idea and the code, with Kassia Kang as my teammate.* [Code](https://github.com/colemanliyah/phonetic-portrait)

I've long felt that words carry distinct vibrations. *War* resonates differently than *clouds*. That made me wonder whether our inner dialogue, or the poetry we write, has a sonic character of its own, even as it shifts across cultures and languages.

Phonetic Portrait turned spoken language into music by listening to how words are built instead of what they mean. I made it in p5.js with speech recognition.

**Version 1: samples.** Each word is split into vowels and consonants. The share of consonants picks the audio sample, and the vowels build up over time to change the pace. The longer you speak, the more the soundscape evolves. [Watch the first playtest](attachments/phonetic-portrait-demo-1.mp4) (57 seconds)

**Version 2: oscillators.** I wanted the words themselves to make the sound. Letters are grouped by type, such as vowels, plosives and nasals, and each group gets an estimated frequency and length. The average for each word becomes a note in the C major pentatonic scale, so it always stays in harmony. [Watch the second playtest](attachments/phonetic-portrait-demo-2.mp4) (7 seconds)

| Notes for version 1 | Notes for version 2 |
|---|---|
| ![Notebook pages on frequency, vowels and consonants](attachments/phonetic-portrait-notes-1.jpg) | ![Notebook pages on waves, chords and prompts](attachments/phonetic-portrait-notes-2.jpg) |

**What I learned:** I had never used oscillators or envelopes, so I combined three by trial and error. The result felt too electronic, and I wanted the sound to stay rooted in the words. Feedback helped me see there was nothing wrong with using samples.

**Next:** I planned a phone booth with headphones and a microphone, where people could speak to themselves and sink into the sound.

| Booth sketch | Booth mockup |
|---|---|
| ![Sketch of the booth with side panels, computer and podium](attachments/phonetic-portrait-booth-sketch.jpg) | ![Mockup with a screen, microphone and headphones](attachments/phonetic-portrait-booth-mockup.jpg) |

## 1. From speech to chant

The phone booth translated the sounds of speech into a sound collage. People told me it felt like sound to sound, without the feeling of resonance. A later version with a mirror distracted people, because they waited for something to appear, while the music was the strongest part.

**Decision:** drop the visuals and work with chanting itself: low tones, repetition and time.

## 2. How a voice becomes a chant

Over 20 seconds, each recording:

- starts as your own voice, with the words clear
- is lowered steadily toward 136.1 Hz, the tuning people associate with "ohm"
- fades into a drone, with a body harmonic worked out from your own pitch layered underneath

In the collective, one voice goes down first, then the next joins, until they are all chanting together.

![The app: one voice sinking, then the collective joining](attachments/yourself-chant-app.gif)

*Sped up 8x. The app is written in Python and runs from an Arduino Nano 33 IoT.*

## 3. What gets kept

**Decision:** nothing is saved unless you add it to the collective. The collective plays only the 4 latest recordings, and the older ones are deleted.

## 4. Playtest

I tested the sound first, with labelled buttons and the title "What's on Your Mind?"

| The setup | Listening | Listening |
|---|---|---|
| ![Playtest table with buttons, microphone and laptop](attachments/yourself-playtest-setup.jpg) | ![Playtester with headphones](attachments/yourself-playtest-one.jpg) | ![Playtester listening](attachments/yourself-playtest-two.jpg) |

> "I think it's like how sound gets lost in your brain"

> "feels like a small encounter in the world"

> "I feel like it's the other side of spiritual self"

> "My comment went into the void, idk where it went"

People also described it as nostalgic, unsettling, and like being sucked into the void.

## 5. Designing the interface

The piece is about the sound. The interface helps communicate it and drives the experience, so I looked at how people chant.

| Breath | Closing the eyes | Hands in the lap |
|---|---|---|
| ![Breath interface sketch](attachments/yourself-sketch-breath.jpg) | ![Closed eyes interface sketch](attachments/yourself-sketch-eyes.jpg) | ![Hands interface sketch](attachments/yourself-sketch-hands.jpg) |
| Breathe in, and chant on the exhale | Closing your eyes starts the sound | Palms face up, as in meditation |

**Decision:** hands. They need the least onboarding, and keep the piece minimal.

| Cardboard hands | Fitting the fabric |
|---|---|
| ![Cardboard hands on the box](attachments/yourself-build-hands.jpg) | ![The interface next to a sewing machine](attachments/yourself-build-sewing.jpg) |

## 6. A textile interface (work in progress)

**Decision:** make the interface a blanket, because buttons alone couldn't tell this story. The material carries the mood: delicate, soft, eternal and subtle. Touch becomes the way you enter reflection, which pays homage to chanting.

I'm embroidering the hands now, with a soft circuit going underneath. I'm working out how to join conductive fabric, conductive thread and silicone wire so it's secure, and how to layer it.

| Soft circuit sketches | Embroidery test |
|---|---|
| ![Soft circuit sketches](attachments/yourself-sketch-soft-circuit.jpg) | ![Embroidered hand with the words Back of Left Hand to Record](attachments/yourself-embroidery.jpg) |

## Challenges

- **Making an inner feeling audible.** Resonance is felt in the body, and I didn't want an invasive sensor. Chanting gave me a way to suggest it with sound alone.
- **Enough instruction, but not too much.** People wanted a title and some onboarding, so everything is on one small poster.

## Future

- Finish the textile interface
- Show it with "Shades"
