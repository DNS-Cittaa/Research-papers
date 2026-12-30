# H4. The ICML 2022 Expressive Vocalizations Workshop and Competition: Recognizing, generating, and personalizing vocal bursts

**Citation:** Baird, Tzirakis, Gidel, Jiralerspong, Muller, Mathewson, Schuller, Cambria, Keltner & Cowen · ICML 2022 workshop · [arXiv 2205.01780](https://arxiv.org/abs/2205.01780)  
**Source access:** Partial text  
**PDF:** `hume_ai/04_Baird2022_ICML_ExVo.pdf`

## Aim
Launch the ExVo competition with three tracks (recognition, generation and personalisation of vocal bursts) and publish baselines.

## Data
HUME-VB dataset: 59,201 recordings (36 h 47 min) from 1,702 speakers aged 20–39, recorded at home in the USA, China, South Africa and Venezuela. Each burst is rated for the intensity of 10 emotions by about 85 raters on average.

## Method
MultiTask track: predict emotion, age and country from ComParE, eGeMAPS, bag-of-audio-words and DeepSpectrum features. Generate track: a GAN on mel spectrograms. FewShot track: a CNN plus LSTM fine-tuned on two samples per speaker. Metrics: CCC, UAR, MAE and FID.

## Key findings
- MultiTask test score 0.335 with ComParE features.
- Country identification reached UAR 0.51 against a chance level of 0.25; age error was 4.01 years.
- Personalising to a speaker from just two samples gave CCC 0.444.

## Limitations
Some emotions (Triumph) have few samples; the generator was trained on US data only; no Indian speakers.

## Relevance to Vocalysis
HUME-VB is the main candidate dataset for training our vocal-burst detector, so its licence is part of the January milestone. The FewShot result supports per-user personalisation, which matches our per-user baseline design.
