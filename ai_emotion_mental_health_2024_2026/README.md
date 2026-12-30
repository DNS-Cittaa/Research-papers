# AI, emotion and mental health: research collection, 2024–2026

Collected 30 December 2026 for the Vocalysis project. This folder covers how AI connects to human emotion, how AI is being used to understand and support mental health, and who is doing this work.

```
ai_emotion_mental_health_2024_2026/
  README.md                 this index
  papers/                   33 open-access PDFs, sorted into 7 themes
  github_readmes/           README files of 7 key GitHub repositories
```

- **Downloaded:** 33 papers (all from arXiv) and 7 GitHub READMEs.
- **Linked only:** journal papers, news, blogs and organisation pages that block automated downloads. Open them in a browser.
- **Dates:** 30 of the 33 papers are from 2024–2026. Three older ones (EQ-Bench, emotion2vec, and the early-2024 EmoBench) are kept because the newer work builds on them. They are marked *foundational*.

---

## The big picture

1. **Speech LLMs are taking over emotion recognition.** Large audio-language models (LALMs) can now describe emotion in free text instead of picking from a fixed list. They still trail purpose-built classifiers on exact labels, but they match the spread of human judgments better (VoxEmo). Surveys flag paralinguistic cues and trustworthiness as their weak points.
2. **Emotion labels are getting finer.** New resources go well beyond 6–10 basic emotions. EmoNet-Voice covers 40 emotions and MERaLiON-SER combines categories with arousal, valence and dominance. This matches Hume's research.
3. **Speech-based depression detection is moving from labels to symptoms.** The 2025–26 papers model individual symptoms (sleep, loss of interest, concentration), use self-supervised speech features from several layers, and test fairness and interpretability, not just accuracy.
4. **Suicide-risk screening from speech has its first shared benchmark.** The Interspeech 2025 SpeechWellness Challenge used recordings of about 600 adolescents. LLM-based methods worked across languages. A systematic review of 33 studies finds the evidence promising but uneven.
5. **Chatbots for emotional support carry risks as well as benefits.** The first randomised trial of a generative-AI therapy bot (Therabot, NEJM AI, 2025) found symptom improvement. A Stanford study found therapy bots showed stigma and missed suicidal intent. The OpenAI and MIT studies linked heavy voice-chat use to loneliness and emotional dependence.
6. **Governance is catching up.** The EU AI Act bans emotion recognition in workplaces and schools, with medical uses exempt. In March 2026, WHO called generative-AI use a public mental health concern.
7. **India is now an active site.** NIMHANS, IIT Kharagpur and LGBRIMH are building an open-source depression screening system for five Indian languages. The SamaVaani audit shows off-the-shelf speech recognition falls short on Indian psychiatric interviews.

---

## Papers (downloaded)

### 1. Speech emotion recognition and audio LLMs
`papers/1_speech_emotion_and_audio_llms/`

| Paper | Date | What it does or finds | Link |
|---|---|---|---|
| Towards Holistic Evaluation of Large Audio-Language Models: A Comprehensive Survey (Yang et al.) | May 2025 | Organises the scattered benchmarks for audio LLMs into one taxonomy, including how well models pick up emotion and prosody. | [2505.15957](https://arxiv.org/abs/2505.15957) |
| A Survey of Large Audio Language Models: Generalization, Trustworthiness, and Outlook (Luo et al.) | May 2026 | Reviews how far audio LLMs can be trusted, an area that has lagged behind their capabilities. | [2605.20266](https://arxiv.org/abs/2605.20266) |
| A Survey on Speech Large Language Models for Understanding (Peng et al.) | Oct 2024 | Overview of speech LLMs across linguistic, paralinguistic and non-linguistic understanding. | [2410.18908](https://arxiv.org/abs/2410.18908) |
| Multimodal LLMs Meet Multimodal Emotion Recognition and Reasoning: A Survey (Shou et al.) | Sep 2025 | Survey of LLMs and multimodal LLMs for emotion recognition and reasoning across text, vision and audio. | [2509.24322](https://arxiv.org/abs/2509.24322) |
| VoxEmo: Benchmarking Speech Emotion Recognition with Speech LLMs (Zhang et al.) | Mar 2026 | Benchmark across 35 emotion corpora. Speech LLMs trail supervised models on exact labels but align better with the spread of human judgments. | [2603.08936](https://arxiv.org/abs/2603.08936) |
| MERaLiON-SER: Robust SER for English and Southeast Asian Languages (Sailor et al., A*STAR) | Nov 2025 | Emotion model that predicts both categories and arousal, valence and dominance. Built on a Whisper encoder. | [2511.04914](https://arxiv.org/abs/2511.04914) |
| EmoNet-Voice: A Fine-Grained, Expert-Verified Benchmark for Speech Emotion Detection (Schuhmann et al., LAION) | Jun 2025 | A 5,000-hour multilingual dataset covering 40 emotions, plus expert-verified test data. | [2506.09827](https://arxiv.org/abs/2506.09827) |
| Benchmarking Open-Source SER in Naturalistic Mandarin Clinic Consultations (Yeung et al.) | Aug 2026 | Tests emotion2vec+, SenseVoice and FunASR on real clinic speech, not acted speech. | [2609.26054](https://arxiv.org/abs/2609.26054) |
| emotion2vec: Self-Supervised Pre-Training for Speech Emotion Representation (Ma et al.) *foundational* | Dec 2023 | The emotion model already used in the Vocalysis pipeline. | [2312.15185](https://arxiv.org/abs/2312.15185) |

### 2. Detecting depression and anxiety from speech
`papers/2_speech_depression_anxiety/`

| Paper | Date | What it does or finds | Link |
|---|---|---|---|
| Voice Biomarkers for Depression and Anxiety (Abramenko et al.) | May 2026 | Deep learning on raw speech, trained on about 65,000 utterances from more than 23,000 people. Model released on Hugging Face. | [2605.09908](https://arxiv.org/abs/2605.09908) |
| Hierarchical Self-Supervised Representation Learning for Depression Detection from Speech (Li et al.) | Oct 2025 | Combines features from several layers of a self-supervised speech model. Reports macro-F1 0.81 on DAIC-WOZ and 0.82 on MODMA. | [2510.08593](https://arxiv.org/abs/2510.08593) |
| Clinically Inspired Symptom-Guided Depression Detection from Emotion-Aware Speech Representations (Nerella et al.) | Feb 2026 | Predicts individual depression symptoms (sleep, interest, concentration) instead of one label. | [2602.15578](https://arxiv.org/abs/2602.15578) |
| SpeechT-RAG: Reliable Depression Detection in LLMs Using Speech Timing Information (Zhang et al.) | Feb 2025 | Adds speech timing (pauses, pace) to retrieval-augmented LLM depression detection, where text-only retrieval did not help. | [2502.10950](https://arxiv.org/abs/2502.10950) |
| A Fair and Transparent Framework for Speech-Based Depression Detection (Estevez et al.) | Jun 2026 | Tests robustness, interpretability and demographic bias using simple, explainable models. | [2606.31730](https://arxiv.org/abs/2606.31730) |
| Density Adaptive Attention-based Speech Network for Mental Health Disorders (Ioannides et al.) | Aug 2024 | Small, explainable depression models. Reports macro-F1 0.72 on DAIC-WOZ. | [2409.00391](https://arxiv.org/abs/2409.00391) |
| Leveraging Audio and Text Modalities in Mental Health: A Study of LLMs Performance (Ali et al.) | Dec 2024 | Compares LLMs on text and audio for depression and PTSD (E-DAIC). Models that accept both inputs did better with both. | [2412.10417](https://arxiv.org/abs/2412.10417) |
| Depression Detection and Analysis using LLMs on Textual and Audio-Visual Modalities (Tank et al.) | Jul 2024 | LLM-based depression detection from interviews, combining text with audio-visual features. | [2407.06125](https://arxiv.org/abs/2407.06125) |

### 3. Suicide and crisis risk
`papers/3_suicide_and_crisis_risk/`

| Paper | Date | What it does or finds | Link |
|---|---|---|---|
| Acoustic and Machine Learning Methods for Speech-Based Suicide Risk Assessment: A Systematic Review (Marie et al.) | May 2025 | PRISMA review of 33 studies. Promising, but sample sizes and quality vary widely. | [2505.18195](https://arxiv.org/abs/2505.18195) |
| Suicide Risk Assessment Using Multimodal Speech Features: SW1 Challenge (Marie et al.) | May 2025 | Combines WhisperX transcripts, Chinese RoBERTa text embeddings, WavLM audio embeddings and hand-crafted acoustic features. | [2505.13069](https://arxiv.org/abs/2505.13069) |
| Language-Agnostic Suicidal Risk Detection Using LLMs (Kim et al.) | May 2025 | Uses LLM prompts on speech-recognition transcripts to extract risk features. Designed to work across languages. | [2505.20109](https://arxiv.org/abs/2505.20109) |
| Leveraging LLMs for Spontaneous Speech-Based Suicide Risk Detection (Gao et al.) | Jul 2025 | SpeechWellness Challenge entry using LLM-extracted features alongside acoustic and text features. | [2507.00693](https://arxiv.org/abs/2507.00693) |

### 4. Surveys of AI for mental health
`papers/4_surveys_ai_mental_health/`

| Paper | Date | What it covers | Link |
|---|---|---|---|
| Survey and Experiments on Mental Disorder Detection via Social Media: LLMs, RAG and Agents (Ge et al.) | Apr 2025 | LLMs, retrieval and agent systems for detecting depression, suicide risk and other disorders. Notes hallucination and memory limits. | [2504.02800](https://arxiv.org/abs/2504.02800) |
| A Survey of LLMs in Psychotherapy: Current Landscape and Future Directions (Na et al.) | Feb 2025 | A taxonomy of LLM uses across the therapy process, including symptom detection. | [2502.11095](https://arxiv.org/abs/2502.11095) |
| Multimodal Machine Learning in Mental Health: A Survey of Data, Algorithms, and Challenges (Al Sahili et al.) | Jul 2024 (updated 2025) | Speech, text and wearable fusion, with a table of public multimodal datasets. | [2407.16804](https://arxiv.org/abs/2407.16804) |
| AI Models for Depressive Disorder Detection and Diagnosis: A Review (Aleagha et al.) | Aug 2025 | Systematic review of 55 studies, organised by data type. | [2508.12022](https://arxiv.org/abs/2508.12022) |
| A Comprehensive Review of Datasets for Clinical Mental Health AI Systems (Mandal et al.) | Aug 2025 | Which clinical mental health datasets exist and where the gaps are. Useful for planning the Vocalysis evaluation set. | [2508.09809](https://arxiv.org/abs/2508.09809) |

### 5. Chatbots, emotional wellbeing and safety
`papers/5_chatbots_wellbeing_safety/`

| Paper | Date | What it finds | Link |
|---|---|---|---|
| Expressing stigma and inappropriate responses prevents LLMs from safely replacing mental health providers (Moore et al., Stanford; FAccT 2025) | Apr 2025 | Therapy bots showed stigma toward some conditions and failed to recognise suicidal intent. Newer, larger models were no better. | [2504.18412](https://arxiv.org/abs/2504.18412) |
| How AI and Human Behaviors Shape Psychosocial Effects of Extended Chatbot Use (Fang et al., MIT Media Lab) | Mar 2025 | Four-week randomised trial (n = 981). Brief voice use was linked to better wellbeing, but heavy daily use to more loneliness and dependence. | [2503.17473](https://arxiv.org/abs/2503.17473) |
| Investigating Affective Use and Emotional Well-being on ChatGPT (Phang et al., OpenAI) | Apr 2025 | Analysis of about 40 million conversations. Emotional use is rare overall but concentrated among a small group of heavy users. | [2504.03888](https://arxiv.org/abs/2504.03888) |

### 6. Emotional intelligence of LLMs
`papers/6_emotional_intelligence_of_llms/`

| Paper | Date | What it does | Link |
|---|---|---|---|
| AttuneBench: A Conversation-Based Benchmark for LLM Emotional Intelligence (Lubrano et al.) | May 2026 | Tests whether models read emotional subtext in real conversations and match human judgments. | [2605.21739](https://arxiv.org/abs/2605.21739) |
| EmoBench: Evaluating the Emotional Intelligence of LLMs (Sabour et al.) *foundational* | Feb 2024 | 400 hand-written questions in English and Chinese. Models trail humans considerably. | [2402.12071](https://arxiv.org/abs/2402.12071) |
| EQ-Bench (Paech) *foundational* | Dec 2023 | Models rate the emotional intensity of characters in a dialogue. Scores correlate strongly with general ability benchmarks. | [2312.06281](https://arxiv.org/abs/2312.06281) |

### 7. India and Indian languages
`papers/7_india_indian_languages/`

| Paper | Date | What it finds | Link |
|---|---|---|---|
| SamaVaani: Auditing and Debiasing Multilingual Clinical ASR for Indian Languages (Kumar et al.) | Jun 2026 | Audits eight speech recognition models, including IndicWhisper, on real psychiatric interviews in Kannada, Hindi and Indian English. Directly relevant to Milestone 2. | [2606.26901](https://arxiv.org/abs/2606.26901) |

---

## Important papers to open in a browser

These publishers block automated downloads.

| Paper | Why it matters | Link |
|---|---|---|
| Heinz et al., *Randomized Trial of a Generative AI Chatbot for Mental Health Treatment* (Therabot), NEJM AI, 2025 | First randomised trial of a generative-AI therapy bot. Symptom improvement in depression, anxiety and eating disorders. | DOI 10.1056/AIoa2400802 · [Dartmouth summary](https://tto.dartmouth.edu/news/2025/03/first-therapy-chatbot-trial-yields-mental-health-benefits) |
| Mazur et al., *Evaluation of an AI-Based Voice Biomarker Tool to Detect Signals Consistent With Moderate to Severe Depression*, Annals of Family Medicine 23(1), 2025 | Independent journal evaluation of Kintsugi Voice (authors are Kintsugi-affiliated). A reader's letter cites 71.3% sensitivity and 73.5% specificity against PHQ-9 ≥ 10; check these in the full paper. | [annfammed.org](https://www.annfammed.org/content/23/1/60) |
| Su et al., acoustic features for suicide risk in crisis hotline callers, JMIR 2025 | Voice-based early warning for hotline counsellors. | [jmir.org/2025/1/e67772](https://jmir.org/2025/1/e67772) |
| Torous & Cipriani, viewpoint on generative AI in mental health care, JMIR Mental Health 2025 | Where the evidence stands and why regulation is needed. | [mental.jmir.org/2025/1/e82369](https://mental.jmir.org/2025/1/e82369) |
| "Feasible but Fragile", interview with John Torous after his November 2025 US House testimony, JMIR 2025 | The end of "AI exceptionalism" in mental health. | [jmir.org/2025/1/e89202](https://jmir.org/2025/1/e89202) |
| *Large Language Models for Depression Detection: A Review with Prospects of Incomplete Multimodality*, Brain Sciences (MDPI) | LLM methods for depression when some data types are missing. | [mdpi.com/2076-3425/16/6/593](https://www.mdpi.com/2076-3425/16/6/593) |
| *Open-access AI-detected auditory findings of depression and suicide risk*, Brazilian Journal of Psychiatry | MFCC voice features for depression and suicide risk in a small clinical sample. | [scielo.br](https://www.scielo.br/j/rbp/a/pyYzfnMQ5yrnBsvN6Rv64vm/?lang=en) |
| PRISMA review of 195 multimodal depression studies (preprint, searched to November 2025) | 72% of studies use a single data type; most are from 2022–2025. | [preprints.org/manuscript/202611.2550](https://www.preprints.org/manuscript/202611.2550) |

---

## Institutions and what they are doing

| Institution | Work |
|---|---|
| **NIMHANS, IIT Kharagpur, LGBRIMH Tezpur** (India; Wellcome-funded) | **HEADS** project, announced September 2026: an open-source AI depression screening system for clinical interviews in Kannada, Hindi, Bengali, Assamese and English, with 4,500 participants. Clinicians keep the final decision. [ThePrint](https://theprint.in/india/nimhans-iit-kharagpur-lgbrimh-launch-ai-depression-screening-project-in-indian-languages/3052734/) |
| **MIT Media Lab, Affective Computing group** (Rosalind Picard) | Vocal and facial depression biomarkers in large remote recordings (Interspeech 2025); chronic stress from wearables with NEC; the ChatGPT wellbeing trial with OpenAI. [Group page](https://www.media.mit.edu/groups/affective-computing/) |
| **OpenAI** | Affective-use study of ChatGPT and Advanced Voice Mode (March 2025). [Blog](https://openai.com/index/affective-use-study) |
| **Stanford HAI** | FAccT 2025 study on stigma and dangerous responses in therapy chatbots. [Stanford news](https://hai.stanford.edu/news/exploring-the-dangers-of-ai-in-mental-health-care) |
| **Dartmouth** (Nicholas Jacobson, Michael Heinz) | Therabot, the first randomised trial of a generative-AI therapy chatbot. |
| **Beth Israel Deaconess / Harvard** (John Torous, digital psychiatry) | MindBench.ai, patient-centred benchmarks for mental health AI, with NAMI. |
| **A*STAR, Singapore** | MERaLiON-SER emotion model for English and Southeast Asian languages. |
| **LAION** | EmoNet-Voice dataset and Empathic Insight Voice models (40 emotions). |
| **Alibaba Tongyi Lab / FunAudioLLM** | emotion2vec+ and SenseVoice, open-source emotion and speech models. |
| **USC SAIL** | Vox-Profile, speaker trait and emotion models. |
| **Hume AI** | Expression measurement research; see the earlier Hume literature review in this repo. |
| **Interspeech 2025** | First SpeechWellness Challenge on speech-based suicide risk in adolescents. |
| **IIIT-Delhi, IIT Patna** | IndieMH (code-mixed counselling text with emotion labels) and POEM (counselling dialogues). |
| **WHO** | March 2026: three recommendations for responsible AI in mental health. [WHO news](https://www.who.int/news/item/20-03-2026-towards-responsible-ai-for-mental-health-and-well-being--experts-chart-a-way-forward) |
| **European Commission** | AI Act guidelines (February 2025) banning emotion recognition in workplaces and education, with medical and safety uses exempt. [FPF analysis](https://fpf.org/blog/red-lines-under-eu-ai-act-unpacking-the-prohibition-of-emotion-recognition-in-the-workplace-and-education-institutions/) |
| **American Psychiatric Association** | January 2026 overview: voice biomarkers are promising but not ready for practice. [APA blog](https://www.psychiatry.org/news-room/apa-blogs/vocal-biomarkers-for-mental-health) |

## Companies in voice-based mental health

| Company | Notes |
|---|---|
| **Kintsugi** (Berkeley) | Depression and anxiety from about 20 seconds of speech; evaluated in Annals of Family Medicine 2025; core model open-sourced on Hugging Face (already in Vocalysis). |
| **Sonde Health** (Boston) | Mental Fitness vocal biomarker, validated in a 104-patient cohort (paper B07 in `voice_biomarkers_background/`). |
| **Ellipsis Health** (San Francisco) | Voice-based care management. |
| **Canary Speech** | Voice biomarker technology for healthcare. |
| **thymia** (London) | AI assessments for monitoring mental health. |
| **Hume AI** | Expression and voice emotion measurement API. |

## People to follow

- **Rosalind Picard** (MIT Media Lab): founder of affective computing; 2026 IEEE Medal for wearable affective computing.
- **John Torous** (BIDMC / Harvard): digital psychiatry; testified to the US House in November 2025 on AI chatbots.
- **Nicholas Jacobson and Michael Heinz** (Dartmouth): Therabot trial.
- **Alan Cowen** (Hume AI): emotion science and semantic space theory.
- **Björn Schuller** (Imperial College London / TU Munich): affective computing and speech challenges; co-author on many of the Hume challenge papers.
- **Jared Moore** (Stanford): lead author of the therapy-chatbot stigma study.

I did not find a reliable list of YouTube creators, podcasts or newsletters on this topic, so none are listed here.

## GitHub repositories
READMEs saved in `github_readmes/`.

| Repository | What it is |
|---|---|
| [abikaki/awesome-speech-emotion-recognition](https://github.com/abikaki/awesome-speech-emotion-recognition) | Curated list of speech emotion recognition papers, datasets and tools. |
| [SuperKogito/SER-datasets](https://github.com/SuperKogito/SER-datasets) | 77 speech emotion datasets with languages and licences. |
| [michen00/multilingual_speech_valence_classification_datasets](https://github.com/michen00/multilingual_speech_valence_classification_datasets) | Multilingual speech datasets labelled for valence. |
| [ddlBoJack/emotion2vec](https://github.com/ddlBoJack/emotion2vec) | emotion2vec and emotion2vec+ models. Check the licence before commercial use. |
| [FunAudioLLM/SenseVoice](https://github.com/FunAudioLLM/SenseVoice) | One model for speech recognition, emotion and audio events such as laughter. |
| [tiantiaf0627/vox-profile-release](https://github.com/tiantiaf0627/vox-profile-release) | USC Vox-Profile speaker trait and emotion models. |
| [aaivu/KuralHub](https://github.com/aaivu/KuralHub) | Catalogue of emotion datasets for 70 languages and a benchmark of 11 speech models (Interspeech 2026). |

No curated "awesome" list for mental health AI turned up.

## News and explainers

- MIT Technology Review: [first trial of generative AI therapy](https://www.technologyreview.com/2025/03/28/1114001/the-first-trial-of-generative-ai-therapy-shows-it-might-help-with-depression/amp/), [OpenAI's research on ChatGPT and wellbeing](https://www.technologyreview.com/2025/03/21/1113635/)
- TechCrunch: [study warns of significant risks in AI therapy chatbots](https://techcrunch.com/2025/07/13/study-warns-of-significant-risks-in-using-ai-therapy-chatbots)
- Harvard Medical School magazine: [millions already turn to AI therapy; is it safe?](https://magazine.hms.harvard.edu/articles/millions-already-turn-ai-therapy-it-safe)
- MIT Media Lab: [OpenAI study finds links between ChatGPT use and loneliness](https://www.media.mit.edu/articles/openai-study-finds-links-between-chatgpt-use-and-loneliness/)
- Psychology Today: [study finds AI chatbot can improve mental health](https://www.psychologytoday.com/us/blog/urban-survival/202504/ai-therapy-breakthrough-new-study-reveals-promising-results)
- NVIDIA: [open models for Hindi-English code-switching](https://perspectives.nvidia.com/nemotron-speech/task/faq/what-open-speech-models-handle-hindi-english-or-mandarin-english-code-switching/)

## Gaps in this collection

- Numbers for the linked-only papers come from search snippets and abstracts, not full texts.
- Coverage of podcasts, creators and newsletters is thin; this needs a dedicated search.
- No 2025 Wellcome funding information was found beyond the HEADS project.
- The PDFs are kept out of git by the `research_papers/**/*.pdf` rule in `.gitignore`.
