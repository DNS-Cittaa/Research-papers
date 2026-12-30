# H7. TADA: A Generative Framework for Speech Modeling via Text-Acoustic Dual Alignment

**Citation:** Dang, Rao, Gupta, Gagne, Tzirakis, Baird, Clapa, Chin & Cowen · arXiv preprint · February 2026 · [arXiv 2602.23068](https://arxiv.org/abs/2602.23068)  
**Source access:** Full text  
**PDF:** `hume_ai/07_Dang2026_TADA.pdf`

## Aim
Build a speech language model that pairs one acoustic vector with each text token, so it generates speech efficiently without the "hallucinated" words common in text-to-speech.

## Data
About 270k hours of English and 635k hours of speech in seven other languages; evaluated on SeedTTS-Eval, LibriTTS and EARS.

## Method
Forced alignment of speech to text, a VAE audio codec at 2–3 frames per second, a Llama 3.2 (1B/3B) generator with a flow-matching head.

## Key findings
- Zero hallucinations on the test set, against 17–41 for other leading systems.
- Real-time factor 0.09, with speech quality close to much heavier codecs.
- Keeps the text model's language ability while adding speech.

## Limitations
Speaker drift on long outputs; perceived quality trails some baselines.

## Relevance to Vocalysis
Not used in the pipeline, but a warning: synthetic voices are getting much harder to detect. This supports keeping the anti-spoof (liveness) gate fail-closed and re-testing it against new speech generators.
