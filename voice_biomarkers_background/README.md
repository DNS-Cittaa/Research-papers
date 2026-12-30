# Voice biomarkers: background papers

12 papers on using the voice to measure health, read between May and August 2026 while designing the original Vocalysis pipeline. They cover clinical evidence for voice biomarkers in mental health, and the speech models the pipeline is built on.

```
voice_biomarkers_background/
  README.md                  this file
  B01_... .pdf to B12_... .pdf   all 12 papers
  report/
    B01_... .md to B12_... .md   one detailed summary per paper
```

Each summary covers the citation, aim, data, method, key findings, limitations and relevance to Vocalysis. The combined literature review, with these papers in section F, is at `../hume_ai/report/literature_review.html`.

## What this research shows

- **Track symptoms, not diagnoses.** Clinicians gain little from an automated diagnosis; symptom-level signals fit clinical practice better (B02).
- **One session cannot separate depression from bipolar disorder.** Voice features gave AUC 0.5 for that comparison, which supports keeping the bipolar signal at "abstain" until a user has several sessions (B06).
- **Repeated sampling works much better.** A single 30-second sample gave a risk ratio of 1.53; two weeks of samples raised it to 2.00, and 5–6 recordings a week reached 8.50 (B07).
- **Some depression features hold across languages, others don't.** Twelve acoustic features worked for both Vietnamese and Japanese speakers (B08), but language-specific features also matter, including for Tamil (B09).
- **Small models and short windows are enough.** 2-second windows keep 96% of full-context accuracy, and distilled models at 1–15% of the size keep 90–96% of it (B10, B11, B12).

## Papers

### Clinical and review papers
| No. | Paper | Year | Summary based on | PDF | Summary |
|---|---|---|---|---|---|
| B01 | Voice for Health: The Use of Vocal Biomarkers from Research to Clinical Practice | 2021 | Partial text | [PDF](B01_Fagherazzi2021_Voice_for_Health.pdf) | [summary](report/B01_Voice_for_Health_The_Use_of_Vocal_Biomarkers_from_Research_t.md) |
| B02 | Why Voice Biomarkers of Psychiatric Disorders are not used in Clinical Practice? Deconstructing the Myth of the Need for Objective Diagnoses | 2024 | Partial text | [PDF](B02_Martin2024_Why_voice_biomarkers_not_used.pdf) | [summary](report/B02_Why_Voice_Biomarkers_of_Psychiatric_Disorders_are_not_used_i.md) |
| B03 | Guess What We Can Hear: Novel Voice Biomarkers for the Remote Detection of Disease | 2023 | Partial text | [PDF](B03_Sara2023_Guess_what_we_can_hear.pdf) | [summary](report/B03_Guess_What_We_Can_Hear_Novel_Voice_Biomarkers_for_the_Remote.md) |
| B04 | Automated assessment of psychiatric disorders using speech: A systematic review | 2020 | Partial text | [PDF](B04_Low2020_Psychiatric_speech_systematic_review.pdf) | [summary](report/B04_Automated_assessment_of_psychiatric_disorders_using_speech_A.md) |
| B05 | Listening to the Mind: Integrating Vocal Biomarkers into Digital Health | 2025 | Partial text | [PDF](B05_Rodrigo2025_Listening_to_the_mind.pdf) | [summary](report/B05_Listening_to_the_Mind_Integrating_Vocal_Biomarkers_into_Digi.md) |
| B06 | Exploring the ability of vocal biomarkers in distinguishing depression from bipolar disorder, schizophrenia, and healthy controls | 2023 | Partial text | [PDF](B06_Pan2023_Depression_vs_bipolar_schizophrenia.pdf) | [summary](report/B06_Exploring_the_ability_of_vocal_biomarkers_in_distinguishing.md) |
| B07 | Validating the efficacy and value proposition of mental fitness vocal biomarkers in a psychiatric population: prospective cohort study | 2024 | Partial text | [PDF](B07_Larsen2024_Mental_fitness_vocal_biomarker.pdf) | [summary](report/B07_Validating_the_efficacy_and_value_proposition_of_mental_fitn.md) |
| B08 | Cross-Cultural Identification of Acoustic Voice Features for Depression: A Cross-Sectional Study of Vietnamese and Japanese Datasets | 2025 | Partial text | [PDF](B08_Le2025_Cross_cultural_depression_features.pdf) | [summary](report/B08_Cross_Cultural_Identification_of_Acoustic_Voice_Features_for.md) |
| B09 | Voice Biomarker Analysis and Automated Severity Classification of Dysarthric Speech in a Multilingual Context | 2024 | Partial text | [PDF](B09_Yeo2024_Multilingual_dysarthria_thesis.pdf) | [summary](report/B09_Voice_Biomarker_Analysis_and_Automated_Severity_Classificati.md) |

### Speech representation models
| No. | Paper | Year | Summary based on | PDF | Summary |
|---|---|---|---|---|---|
| B10 | Universal Paralinguistic Speech Representations Using Self-Supervised Conformers (CAP12) | 2022 | Partial text | [PDF](B10_Shor2021_CAP12_paralinguistic_conformers.pdf) | [summary](report/B10_Universal_Paralinguistic_Speech_Representations_Using_Self_S.md) |
| B11 | TRILLsson: Distilled Universal Paralinguistic Speech Representations | 2022 | Partial text | [PDF](B11_Shor2022_TRILLsson.pdf) | [summary](report/B11_TRILLsson_Distilled_Universal_Paralinguistic_Speech_Represen.md) |
| B12 | FRILL: A Non-Semantic Speech Embedding for Mobile Devices | 2021 | Partial text | [PDF](B12_Peplinski2021_FRILL.pdf) | [summary](report/B12_FRILL_A_Non_Semantic_Speech_Embedding_for_Mobile_Devices.md) |

## Note

`cap12-external-code-lists_0.pdf` from the original Downloads folder was an X12 billing-code policy document, not a research paper, so it is not included here.
