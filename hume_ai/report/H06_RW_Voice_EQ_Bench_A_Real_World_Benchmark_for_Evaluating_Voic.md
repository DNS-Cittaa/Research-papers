# H6. RW-Voice-EQ Bench: A Real World Benchmark for Evaluating Voice AI Systems

**Citation:** Ayllon, Baird, Brooks et al. (Hume AI) · arXiv preprint · July 2026 · [arXiv 2607.14846](https://arxiv.org/abs/2607.14846)  
**Source access:** Partial text  
**PDF:** `hume_ai/06_Ayllon2026_RW-Voice-EQ_Bench.pdf`

## Aim
Evaluate voice AI on real-world speech across text-to-speech, speech-to-speech, speech understanding and speech-recognition robustness, and report a profile of scores rather than one number.

## Data
785,679 human ratings of text-to-speech and 48,053 of speech-to-speech, from native English speakers in the USA, UK and Canada. The speech-recognition track covers about 40 models on roughly 17 hours of English audio.

## Method
Blinded human Likert ratings for generation; automatic scoring against references for understanding and recognition (word error rate); mixed-effects z-scored composites.

## Key findings
- Speech-language-model judges agreed with humans at r = 0.47 when the text carried emotional cues, but only r = 0.25 without them.
- 11 speech-recognition models showed signs of over-fitting to a public benchmark (VoxPopuli).
- Systems that look equal on one score differ sharply across dimensions.

## Limitations
English only; raters from three countries; the authors work at Hume AI, which built parts of the evaluation.

## Relevance to Vocalysis
Public benchmark scores can mislead. Model choices in the February benchmark will use our own withheld Indian test set, and results will be reported as a profile per stage.
