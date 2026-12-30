# B11. TRILLsson: Distilled Universal Paralinguistic Speech Representations

**Citation:** Shor & Venugopalan (Verily, Google) · Interspeech 2022 · [TF Hub](https://tfhub.dev/s?q=trillsson)  
**Source access:** Partial text  
**PDF:** `voice_biomarkers_background/B11_Shor2022_TRILLsson.pdf`

## Aim
Release small public models that keep most of CAP12's accuracy.

## Method
Knowledge distillation from CAP12 into ResNet, EfficientNet and Transformer students, using public data only; evaluated on the NOSS benchmark.

## Key findings
- The largest model is under 15% of CAP12's size (314 MB vs 2.2 GB) and keeps over 96% of its accuracy on 6 of 7 tasks, trained on 6.5% of the data.
- The smallest (22 MB) keeps over 90% on 6 of 7 tasks.
- Outperforms open-source wav2vec 2.0 on 6 of 7 tasks.

## Limitations
Accuracy slightly below the teacher model.

## Relevance to Vocalysis
TRILLsson is already one of our two embedding backbones. The smaller variants are the first option if latency benchmarks show the embedding stage is too slow.
