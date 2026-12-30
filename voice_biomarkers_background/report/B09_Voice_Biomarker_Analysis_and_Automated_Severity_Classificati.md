# B09. Voice Biomarker Analysis and Automated Severity Classification of Dysarthric Speech in a Multilingual Context

**Citation:** Yeo · PhD thesis, Seoul National University · 2024 · arXiv 2412.12111  
**Source access:** Partial text  
**PDF:** `voice_biomarkers_background/B09_Yeo2024_Multilingual_dysarthria_thesis.pdf`

## Aim
Build a dysarthria (motor speech disorder) severity classifier that works across English, Korean and Tamil.

## Data
Dysarthric speech in English, Korean and Tamil.

## Method
Paralinguistic features (phonation, articulation, prosody) plus phoneme-level pronunciation scores; clinically informed feature sets; XGBoost.

## Key findings
- Some features are universal across languages and others are language-specific.
- Combining both types beat models that use only universal features.

## Limitations
Dysarthria rather than mental health; three languages.

## Relevance to Vocalysis
Includes Tamil, an Indian language. It shows one global feature set is not enough, so per-language calibration should be tested for Indian languages.
