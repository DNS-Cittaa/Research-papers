# B12. FRILL: A Non-Semantic Speech Embedding for Mobile Devices

**Citation:** Peplinski, Shor, Joglekar, Garrison & Patel (University of Washington, Google) · Interspeech 2021  
**Source access:** Partial text  
**PDF:** `voice_biomarkers_background/B12_Peplinski2021_FRILL.pdf`

## Aim
Make a non-verbal speech embedding fast enough to run in real time on a phone.

## Method
Knowledge distillation from TRILL with architectural changes; 144 models trained to map the speed-accuracy trade-off; evaluated on the NOSS benchmark.

## Key findings
- FRILL is 32× faster on a Pixel 1 phone and 40% of TRILL's size, with under 2% average accuracy loss.
- Works for mobile health tasks such as detecting non-speech sounds and masked speech.

## Limitations
Older (2021) baseline than current models.

## Relevance to Vocalysis
Shows on-device processing is practical. On-device analysis improves both privacy and latency, which supports keeping end-user audio processing local.
