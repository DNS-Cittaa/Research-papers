# B06. Exploring the ability of vocal biomarkers in distinguishing depression from bipolar disorder, schizophrenia, and healthy controls

**Citation:** Pan, Deng, Wang, Hang, Zhou & Zhu · Frontiers in Psychiatry 14, 1079448 · 2023  
**Source access:** Partial text  
**PDF:** `voice_biomarkers_background/B06_Pan2023_Depression_vs_bipolar_schizophrenia.pdf`

## Aim
Test whether voice changes are specific to depression or shared with other disorders that affect mood.

## Data
106 people with depression, 32 with bipolar disorder, 20 with schizophrenia and 114 healthy controls, in China.

## Method
i-vectors from MFCC features; ridge-regularised logistic regression with 5-fold cross-validation; seven classification tasks.

## Key findings
- Depression vs bipolar disorder: AUC 0.5, no better than chance.
- All other comparisons: AUC 0.75–0.92.

## Limitations
Small bipolar and schizophrenia groups; one language.

## Relevance to Vocalysis
Directly confirms a design choice: a single session cannot tell depression from bipolar disorder. Our pipeline keeps the bipolar signal at "abstain" until a user has a multi-session baseline.
