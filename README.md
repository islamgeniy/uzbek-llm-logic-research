# Logical Reasoning in Uzbek LLMs

## About the project
I am a junior Computer Science and Engineering student at INHA University in Tashkent (Class of 2028). This repository holds my ongoing research on how Large Language Models handle deductive, causal, and commonsense reasoning in Uzbek.

As a native Uzbek speaker, I keep running into a sharp drop in logical coherence when prompting models in Uzbek compared to English. Recent benchmarks such as [UzLiB](https://huggingface.co/datasets/tahrirchi/uzlib), [TUMLU](https://arxiv.org/abs/2502.11020), and [UzBLiMP](https://arxiv.org/abs/2612.01807) test grammar, morphosyntax, and school-curriculum knowledge, yet multi-step logical inference in Uzbek remains largely unmeasured. My goal is to isolate why this reasoning gap happens in an agglutinative, low-resource language and test practical ways to narrow it.

## Research questions
1. Why do current frontier and open-weight models (including GPT-4o, o-series, Claude, Gemini, DeepSeek-R1, Qwen3, and Llama 3.3) lose deductive accuracy when the same premises are stated in Uzbek instead of English?
2. How do Uzbek's stacked suffixes (case, possession, negation, and conditionals such as `-maslik` or `-gani uchun`) and parallel scripts (Latin and Cyrillic) fragment subword tokenization and disrupt multi-step inference?
3. When reasoning models generate explicit `<think>` traces, when does native Uzbek Chain-of-Thought help, and when does pivoting through English work better across formal logic vs. local cultural commonsense?

## Roadmap (2026-2028)
- [x] **Phase 0: Repository and environment setup (Spring 2026)** - Initial repository structure and local workspace setup.
- [x] **Phase 1: Foundations and literature survey (Summer - Fall 2026)** - Coursework in deep learning and NLP fundamentals, plus a structured survey of Uzbek/Turkic benchmarks, tokenizer disparity, and multilingual Chain-of-Thought research.
- [ ] **Phase 2: Benchmark design and data collection (2027, in progress)** - Creating a self-contained Uzbek logic dataset covering syllogisms, negation scope, relational puzzles, and cultural commonsense across Latin and Cyrillic scripts, paired with English controls.
- [ ] **Phase 3: Evaluation and model adaptation (2027)** - Comparing native Uzbek CoT against English-pivoted reasoning, correlating subword fertility with logical failure modes, and testing lightweight LoRA / RL post-training on open-weight models.
- [ ] **Phase 4: Senior thesis and publication (2028)** - Releasing the dataset, evaluation suite, and error analysis for my IUT Senior Project and graduate school applications.

## Tools and methods
* **Stack:** Python, SQL, PyTorch, Hugging Face (`transformers`, `datasets`, `tokenizers`)
* **Evaluation:** Zero-shot and CoT prompting (`Native-CoT` vs. `EN-CoT`), reasoning trace inspection, tokenizer fertility analysis across Latin and Cyrillic scripts, and formal auditing of failure cases

## Repository structure
* [`literature/review.md`](literature/review.md) - Paper summaries, methodology notes, and open gaps for Uzbek logical reasoning.
* [`benchmarks/`](benchmarks/) - Pilot tasks and schema work for the Uzbek logic benchmark (in progress).
* [`notes/`](notes/) - Research log, hypotheses, and experiment notes.
* [`scripts/`](scripts/) - Data processing and model evaluation scripts.

---

**Contact**  
If you work on Uzbek NLP, Turkic language models, or multilingual reasoning, feel free to reach out. I am always open to academic discussions and collaboration.

*Current focus (Winter 2026/2027): Designing pilot deductive and commonsense logic tasks for Phase 2.*
