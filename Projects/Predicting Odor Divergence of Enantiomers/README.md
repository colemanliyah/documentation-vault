---
title: Predicting Odor Divergence of Enantiomers
status: completed
tags:
  - project
  - perception
  - olfaction
  - computational-neuroscience
  - machine-learning
portfolio: https://www.liyahcoleman.studio/
repo: https://github.com/colemanliyah/enantiomerlist
---

# Predicting Odor Divergence of Enantiomers

***How can we predict the odor divergence of enantiomers?***

![Presenting the poster](attachments/enantiomers-thumbnail.jpg)

**Contents:** [Overview](#overview) · [Final](#final) · [Process](#process) · [Challenges](#challenges) · [Learnings + Future](#learnings--future)

## Overview

| | |
|---|---|
| Enantiomers are pairs of molecules that mirror each other, like a left and right hand. Some pairs smell the same. Others don't: one form of carvone smells like spearmint, and its mirror image smells like caraway. That gap is called odor divergence. For my honors thesis, I built a machine learning model that uses a molecule's structure to predict how large it will be.<br><br>I was a computer science student who wanted to cross into something else. This came out of four years in a neuroinformatics lab, and out of my curiosity about how our inner experience and the outside world shape each other.<br><br>**Keywords:** Perception, Olfaction, Computational Neuroscience, Machine Learning, Data Collection | **Team:** Liyah Coleman, Hannah C. Shadmany, Harris N. Shadmany and Richard C. Gerkin (poster), at the [ICON Lab](https://iconlab.asu.edu/), Arizona State University<br><br>**Thesis directors:** Dr. Theodore P. Pavlic and Dr. Richard C. Gerkin<br><br>**My role:** Honors thesis: data, modeling, writing and tutorial<br><br>**Tools:** Python, pandas, scikit-learn, RDKit, Mordred, Jupyter Book<br><br>**Status:** Completed (February 2023), presented at the Osmonauts Meeting (virtual, August 2020, and Cold Spring Harbor, NY, November 2021) and the International Symposium on Olfaction and Taste (virtual, August 2020)<br><br>**Links:** [Thesis](https://drive.google.com/file/d/12WF6tBD3qDMb1otSqxEZn-UrZ-J7Xoyt/view) · [Tutorial](https://colemanliyah.github.io/enantiomerlist/intro.html) · [Code](https://github.com/colemanliyah/enantiomerlist) |

## Final

**Result:** the model's predictions correlated with the measured values at about R = 0.57, on pairs it hadn't seen. That explains roughly 30% of the variance. Earlier models couldn't tell the two molecules in a pair apart at all.

![Research poster](attachments/enantiomers-poster.jpg)

| Interactive tutorial |
|---|
| [![Interactive tutorial](attachments/enantiomers-tutorial.jpg)](https://colemanliyah.github.io/enantiomerlist/intro.html) |
| A Jupyter Book that walks through the background, the approach and the code |

---

# Process

**Key decisions**
1. [Ask how different a pair is](#2-changing-the-question), not which one smells stronger
2. [Use detection threshold](#2-changing-the-question) as the measure of difference
3. [Keep one molecule from each pair](#3-building-the-dataset), and compare across pairs
4. [Use structure as the input](#4-the-model), with Mordred and Morgan features

## 1. Mirror images

You can't rotate a left hand to sit perfectly on top of a right hand. That's what makes it **chiral**. A letter E is different: flip it, rotate it, and it matches.

Enantiomers are chiral molecules, so the two versions are never quite the same. Sometimes your nose notices. Carvone smells like spearmint in one form and caraway in the other. Linalool smells lemony in both.

![Hands can't be superimposed on their mirror image, but the letter E can](attachments/enantiomers-hands.jpg)

## 2. Changing the question

Earlier models predicted smell from properties like molecular weight and vapor pressure. Those are identical for both molecules in a pair, so the predicted difference always came out as none.

**Decision:** stop asking which molecule smells stronger, and ask how far apart the pair is.

**Decision:** measure that with **detection threshold**, the lowest concentration at which you can smell something. It's hard to find data on whether two things smell alike, but thresholds have been measured. The difference is the ratio between the two.

| Pair | Thresholds | Ratio |
|---|---|---|
| Carvone | 2 and 130 ppb | about 65 to 1 |
| Linalool | 0.0008 and 0.0074 ppb | about 9 to 1 |

The ratio describes intensity. It doesn't say whether the two smell like the same thing.

## 3. Building the dataset

I gathered thresholds for more than 400 molecules, mainly from the Leffingwell website, and organized them into pairs.

- Took the ratio for each pair, then the absolute log, because the ratios span several orders of magnitude and the order within a pair is arbitrary
- Generated a SMILES string (a text version of a molecule's structure) for each one from PubChem, then rebuilt every molecule in Cactus to check it
- Removed pairs with missing values

**Decision:** keep only one molecule from each pair. The features are identical within a pair, so the model has to learn by comparing across pairs.

That left **174 pairs**. Most differ only a little, but the most divergent differ by more than 1,000 times.

![How far apart the pairs are](attachments/enantiomers-dataset.jpg)

## 4. The model

**Decision:** describe each molecule by its structure, in two ways: **Mordred** descriptors (features calculated from the structure) and **Morgan** fingerprints (the structure encoded as numbers).

The features went into a support vector regression model. With so little data, I tested it by leaving one pair out at a time and predicting it from all the others.

| | Mordred | Morgan |
|---|---|---|
| Finding a model that doesn't overfit | ![Mordred, correlation by C](attachments/enantiomers-mordred-fit.png) | ![Morgan, correlation by C](attachments/enantiomers-morgan-fit.png) |
| Predicted vs. measured, on unseen pairs | ![Mordred, R = 0.56](attachments/enantiomers-mordred-result.png) | ![Morgan, R = 0.57](attachments/enantiomers-morgan-result.png) |

The blue line is how well the model does on data it has already seen. It keeps climbing, but the lines for unseen pairs level off around C = 1. Past that point, the model gets more complex without getting better.

## 5. Other things I tried

| Attempt | What happened |
|---|---|
| Embeddings from an industry partner, in place of structure | Worse on unseen pairs, only slightly above 0.3 |
| PCA with vibrational circular dichroism (VCD) data | No overlap between the molecules with VCD values and the ones with thresholds, so there was nothing to test |

![Industry embeddings, correlation by C](attachments/enantiomers-embeddings-fit.png)

## Challenges

| Challenge | What I did |
|---|---|
| **The features can't tell a pair apart** | Changed the question from "which is stronger" to "how different are they" |
| **A small dataset** | Cross-validated by leaving one pair out at a time |
| **Missing or complicated structures** | Rebuilt each molecule in Cactus, to check it and fill in missing SMILES strings |

## Learnings + Future

- A high-quality, complete dataset was as hard to get as a good model
- The rest of the difference probably comes from how each molecule binds to the receptors in your nose, which are chiral too. Structure alone doesn't show that
- I want to keep exploring perception by combining this kind of research with interactive tools, signals and sensors

**What came next:** the data and code fed into [Pyrfume](https://github.com/pyrfume), an open framework of olfactory datasets. I'm a co-author on the paper: J.B. Castro\*, T.J. Gould\*, R. Pellegrino, Z. Liang, **L. Coleman**, F. Patel, D. Wallace, T. Bhatnagar, J.D. Mainland, R.C. Gerkin, [Pyrfume: A Window to the World's Olfactory Data](https://www.biorxiv.org/content/10.1101/2022.09.08.507170), bioRxiv, 2022.

**Related poster:** Low-Dimensional Embeddings of Mouse Olfactory Perceptual Space, School of Life Sciences Undergraduate Research (virtual, April 2021).
