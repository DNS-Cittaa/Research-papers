# H8. The MuSe 2022 Multimodal Sentiment Analysis Challenge: Humor, Emotional Reactions, and Stress

**Citation:** Christ, Amiriparian, Baird, Tzirakis et al. · ACM Multimedia 2022 workshop · [arXiv 2207.05691](https://arxiv.org/abs/2207.05691)  
**Source access:** Full text  
**PDF:** `hume_ai/08_Christ2022_MuSe2022.pdf`

## Aim
Release three datasets with features and baselines for humour detection, emotional-reaction recognition, and stress (valence and arousal) prediction, to encourage multimodal fusion research.

## Data
Passau-SFCH (football press conferences, 11 h); Hume-Reaction (2,222 people in the USA and South Africa, over 70 h); Ulm-TSST (69 people in a stress-inducing interview, about 6 h).

## Method
Audio features (eGeMAPS, DeepSpectrum), video features (facial action units, VGGFace2), text features (BERT); LSTM models with early or late fusion. Metrics: AUC, Pearson correlation, CCC.

## Key findings
- Stress valence was predicted best from audio alone (DeepSpectrum, CCC 0.4931).
- Stress arousal was predicted best by fusing audio and text (CCC 0.4761).
- Large drops from validation to test, for example facial arousal 0.5191 to 0.0785.

## Limitations
Many models failed to generalise; fusion was tested with one configuration per task.

## Relevance to Vocalysis
The stress task (TSST) is the closest public analogue to our anxiety signal. Audio-plus-text fusion helping arousal supports our fusion stage, and the generalisation gap is why we need a withheld test set.
