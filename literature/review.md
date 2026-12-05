# Literature Review

Notes on papers covering Uzbek and Turkic NLP benchmarks, subword tokenization in agglutinative languages, and multilingual logical reasoning in LLMs.

## 1. Uzbek and Turkic benchmarks

### UzLiB: Uzbek Linguistic Benchmark
* **Authors:** Abror Shopulatov, Mukhammadsaid Mamasaidov, Mironshoh Inomjonov (Tahrirchi)
* **Year:** 2024
* **Link:** https://huggingface.co/datasets/tahrirchi/uzlib (code: https://github.com/tahrirchi/uzlib)
* **Main idea:** UzLiB is an open multiple-choice benchmark of 1,800+ questions built to test how well LLMs handle standard Uzbek spelling, grammar, lexical choice, and contextual usage.
* **Methodology:** Questions were collected from expert-run Uzbek linguistics quizzes on Telegram (including Orif Tolib, Tahrir.uz, and Tilmoch), cleaned and standardized manually, and evaluated zero-shot and few-shot across proprietary and open-weight models.
* **The Uzbek logic gap:** UzLiB measures surface-level linguistic competence and normative grammar. A model can pick the right suffix or synonym and still fail to chain two premises together in a deductive argument.
* **My takeaway:** Use UzLiB scores as a baseline filter when choosing candidate models. If an open-weight model scores poorly on basic Uzbek grammar here, its failures on my logic tasks may come from misreading the prompt instead of broken reasoning.

### UzBLiMP: A Benchmark of Linguistic Minimal Pairs for Uzbek in Three Alphabets
* **Authors:** Kattabek Norbaev, Javohir Matniyozov
* **Year:** 2026
* **Link:** https://arxiv.org/abs/2612.01807
* **Main idea:** Introduces 2,400 minimal pairs across 16 grammatical phenomena (150 pairs each) in three scripts: current Latin, Cyrillic, and the reformed Latin alphabet.
* **Methodology:** Base sentences were drawn from Uzbek books, Wikipedia, and legal codes, then minimally edited to introduce a single grammatical violation (12 categories adapted from TurBLiMP and 4 specific to Uzbek morphosyntax). Models are scored by comparing sequence log-probabilities on grammatical vs. ungrammatical pairs, validated against a 99.2% native-speaker baseline.
* **The Uzbek logic gap:** Minimal-pair likelihood tests whether a model assigns higher probability to well-formed morphosyntax, yet leaves multi-sentence entailment, negation scope, and counterfactual deduction untested.
* **My takeaway:** Their three-alphabet setup is worth borrowing directly. Testing identical logical syllogisms in both Latin and Cyrillic Uzbek will let me isolate script-induced tokenization noise from reasoning errors.

### TUMLU: A Unified and Native Language Understanding Benchmark for Turkic Languages
* **Authors:** Jafar Isbarov, Arofat Akhundjanova, Mammad Hajili, Kavsar Huseynova, Abdullatif Köksal, Samir Rustamov, Duygu Ataman, et al.
* **Year:** 2025
* **Link:** https://arxiv.org/abs/2502.11020
* **Main idea:** Builds a native MMLU-style benchmark across 8 Turkic languages (including Northern Uzbek and Karakalpak) covering 11 middle- and high-school subjects without relying on machine translation from English.
* **Methodology:** Questions were collected from native educational curricula; the Uzbek subset mirrors national university entrance exams. Frontier and open models were evaluated on both the full set and a manually verified subset (`TUMLU-mini`).
* **The Uzbek logic gap:** Subject-exam questions mix factual recall (history dates, chemistry formulas) with reasoning. When a model gets an Uzbek question wrong, we cannot tell whether it lacked the domain fact or lost track of the inference steps.
* **My takeaway:** My benchmark should keep world-knowledge requirements self-contained inside each prompt (for example, synthetic rules, relational puzzles, and everyday scenarios) so every error points to reasoning or language comprehension.

## 2. Multilingual Chain-of-Thought and internal representations

### Language Models are Multilingual Chain-of-Thought Reasoners
* **Authors:** Freda Shi, Mirac Suzgun, Markus Freitag, Xuezhi Wang, Suraj Srivats, Soroush Vosoughi, Hyung Won Chung, Yi Tay, Sebastian Ruder, Denny Zhou, Dipanjan Das, Jason Wei
* **Year:** 2023 (ICLR)
* **Link:** https://arxiv.org/abs/2210.03057
* **Main idea:** Introduces MGSM (250 GSM8K math word problems manually translated into 10 languages) and shows that prompting models to generate intermediate steps in English (`EN-CoT`) or translating inputs first often beats native-language CoT in underrepresented languages.
* **Methodology:** Evaluated PaLM and GPT-3.5 across high- and low-resource languages under direct answer prompting, native-language CoT, English CoT on non-English inputs, and machine-translated inputs.
* **The Uzbek logic gap:** MGSM includes no Turkic languages and focuses exclusively on arithmetic word problems. In math, equations (`12 * 3 = 36`) stay language-neutral, whereas in verbal deduction and commonsense logic, causal and conditional operators live inside Uzbek suffixes (`-sa`, `-gani uchun`, `-maslik`).
* **My takeaway:** Always run at least three prompting conditions per Uzbek task: direct answer in Uzbek, Chain-of-Thought in Uzbek, and Uzbek prompt with English reasoning steps (`EN-CoT`).

### Do Llamas Work in English? On the Latent Language of Multilingual Transformers
* **Authors:** Chris Wendler, Veniamin Veselovsky, Giovanni Monea, Robert West
* **Year:** 2024 (ACL)
* **Link:** https://arxiv.org/abs/2402.10588
* **Main idea:** Shows that English-dominated multilingual transformers (Llama-2) process non-English inputs in three stages: mapping tokens from the input language into an abstract concept space skewed toward English, operating there in middle layers, and projecting back into the target language in late layers.
* **Methodology:** Applied the logit lens and activation interventions across transformer layers during translation, cloze completion, and repetition tasks across multiple languages.
* **The Uzbek logic gap:** Their experiments analyze single-step token predictions on mid- and high-resource languages. In multi-step Uzbek reasoning, repeated projection between agglutinative Uzbek forms and an English-biased latent space can drop grammatical case roles, evidentiality (`-ekan`, `-emish`), or double negation.
* **My takeaway:** Directly informs Research Question 1. On open-weight models like Qwen3 or Llama, I can inspect intermediate layer logits on failed Uzbek syllogisms to check whether the premise-to-conclusion breakdown happens during input encoding or final Uzbek decoding.

### Think Natively: Unlocking Multilingual Reasoning with Consistency-Enhanced Reinforcement Learning
* **Authors:** Xue Zhang, Yunlong Liang, Fandong Meng, Songming Zhang, Kaiyu Huang, Yufeng Chen, Jinan Xu, Jie Zhou
* **Year:** 2025
* **Link:** https://arxiv.org/abs/2510.07300
* **Main idea:** Investigates why RL-trained reasoning models (such as DeepSeek-R1-Distill) switch into English or Chinese inside `<think>` blocks on non-English prompts, and proposes *M-Thinker* using Group Relative Policy Optimization (GRPO) with language-consistency and cross-lingual thinking alignment rewards.
* **Methodology:** Trained 1.5B and 7B reasoning checkpoints with a dual reward penalizing language mixing while aligning native-language reasoning trajectories to English ones, testing across multilingual math and reasoning suites.
* **The Uzbek logic gap:** Native-thinking rewards assume the base model already has enough target-language pretraining data to express complex derivations fluently. In low-resource Uzbek, forcing strict Uzbek `<think>` traces without sufficient pretraining depth can degrade reasoning accuracy or cause repetitive loops.
* **My takeaway:** When benchmarking reasoning models (DeepSeek-R1, Qwen3 thinking mode), log the language distribution inside `<think>` traces alongside final accuracy to measure whether spontaneous code-switching into English helps or hurts on Uzbek logic.

## 3. Tokenization and agglutinative morphology

### Language Model Tokenizers Introduce Unfairness Between Languages
* **Authors:** Aleksandar Petrov, Emanuele La Malfa, Philip H.S. Torr, Adel Bibi
* **Year:** 2023 (NeurIPS)
* **Link:** https://arxiv.org/abs/2305.15425
* **Main idea:** Demonstrates across 17 tokenizers on FLORES-200 (including Northern Uzbek) that identical sentences require up to 15x more tokens in underrepresented languages than in English, inflating API cost, latency, and context-window consumption.
* **Methodology:** Computed token-length parity ratios across parallel FLORES-200 translations for byte-level, character-level, and BPE/SentencePiece tokenizers used in GPT-4, Llama, BLOOM, and XLM-R.
* **The Uzbek logic gap:** Measures sequence length, cost, and latency, leaving open the cognitive side effect: when BPE splits an Uzbek word like `kelmaganligingizdan` ("because you did not come") across arbitrary character boundaries that cut right through the negation suffix `-ma-` and ablative causal suffix `-dan`, self-attention has to reconstruct morphology before it can even begin logical inference.
* **My takeaway:** For every benchmark prompt, record token fertility (tokens per word and tokens per morpheme) for each model's tokenizer and test whether higher morphological fragmentation predicts higher logical error rates.

## Paper note template

```markdown
### [Title of the Paper]
* **Authors:** 
* **Year:** 
* **Link:** 
* **Main idea:** (1-2 sentences)
* **Methodology:** (How did they evaluate the models?)
* **The Uzbek logic gap:** (What is missing regarding Uzbek morphology, culture, or deductive logic?)
* **My takeaway:** (How will I apply this in my experiments?)
```
