# H5. The ACII 2022 Affective Vocal Bursts Workshop & Competition

**Citation:** Baird, Tzirakis, Batliner, Brooks, Keltner, Gregory, Cowen & Schuller · ACII 2022 · [arXiv 2207.03572](https://arxiv.org/abs/2207.03572)  
**Source access:** Full text  
**PDF:** `hume_ai/05_Baird2022_ACII_A-VB.pdf`

## Aim
Set four affective vocal-burst tasks on the HUME-VB data and publish baselines.

## Data
HUME-VB (about 59,200 bursts, 1,702 speakers, four countries, 10 emotion intensities).

## Method
Four tasks: 10-emotion intensity regression (High), arousal and valence (Two), 40 culture-specific targets (Culture), and 8-class burst type (Type). Baselines: a feature network on ComParE (6,373 features) or eGeMAPS (88 features), and the End2You CNN plus LSTM. Metrics: CCC and UAR.

## Key findings
- 10-emotion intensity: test CCC 0.5687.
- Valence was easier than arousal (CCC 0.5701 vs 0.4468).
- Culture-specific task: CCC 0.4401, lowest for Venezuela and China.
- Burst type: UAR 0.4172 against 0.125 chance; gasps were the most confused.

## Limitations
Few samples for some cultures; class imbalance.

## Relevance to Vocalysis
Uses eGeMAPS, the same 88 features our pipeline already extracts, so we can test a burst detector cheaply first. The numbers give a realistic target for our own detector.
