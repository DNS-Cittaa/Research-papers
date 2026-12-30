# B10. Universal Paralinguistic Speech Representations Using Self-Supervised Conformers (CAP12)

**Citation:** Shor, Jansen, Han, Park & Zhang (Verily, Google) · ICASSP 2022 · arXiv 2110.04621  
**Source access:** Partial text  
**PDF:** `voice_biomarkers_background/B10_Shor2021_CAP12_paralinguistic_conformers.pdf`

## Aim
Build a state-of-the-art speech representation for non-verbal tasks such as emotion, mask detection and real-vs-synthetic speech.

## Method
A 600M+ parameter Conformer trained with self-supervision; simple linear classifiers on time-averaged embeddings.

## Key findings
- New best results on 7 of 9 paralinguistic tasks using only linear models.
- 2-second windows reach 96% of full-context performance on 7 of 9 tasks; even 500 ms windows beat earlier models.

## Limitations
The model was not publicly released.

## Relevance to Vocalysis
The teacher model behind TRILLsson. The 2-second result shows our 15-second timeline windows could be shorter, which helps the real-time latency goal.
