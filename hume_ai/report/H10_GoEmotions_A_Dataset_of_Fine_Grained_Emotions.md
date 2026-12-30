# H10. GoEmotions: A Dataset of Fine-Grained Emotions

**Citation:** Demszky, Movshovitz-Attias, Ko, Cowen, Nemade & Ravi · ACL 2020, 4040–4054 · [ACL Anthology](https://aclanthology.org/2020.acl-main.372/)  
**Source access:** Partial text  
**PDF:** `hume_ai/10_Demszky2020_GoEmotions.pdf`

## Aim
Build a large text-emotion dataset with a fine-grained label set that can serve many downstream tasks.

## Data
58,000 English Reddit comments labelled with 27 emotion categories or Neutral.

## Method
Manual annotation, quality checked with principal preserved component analysis; transfer-learning tests on other emotion benchmarks; a fine-tuned BERT baseline.

## Key findings
- The BERT baseline reached an average F1 of 0.46 across the 27 categories, leaving room for improvement.
- The data transferred well to other domains and emotion taxonomies.
- The annotators were all native English speakers from India.

## Limitations
Reddit user-base biases; English only; not representative of global diversity.

## Relevance to Vocalysis
The model for replacing our coarse positive/neutral/negative sentiment with fine-grained text emotion. We still need a multilingual equivalent for Hindi and code-switched transcripts.
