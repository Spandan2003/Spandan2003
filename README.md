# Spandan Anaokar

**Machine Learning Research & Engineering**

I build learning systems for language-model reasoning, time-series modeling and decision-making under uncertainty. My work connects foundation-model adaptation, reinforcement learning and differentiable optimization with careful experimental evaluation.

**Carnegie Mellon University** — M.S. Machine Learning, expected December 2026

**IIT Bombay** — B.Tech Engineering Physics, 2025; minors in Computer Science and AI/Data Science

[Website](https://spandan2003.github.io/) · [LinkedIn](https://www.linkedin.com/in/spandan-anaokar/)

## Foundation Models & Time Series

**[Decision-Focused Fine-Tuning](https://github.com/saloper/decision-focused-fine-tuning)**

Adapted MOMENT time-series foundation models with LoRA and coupled forecasting to differentiable convex optimization for battery-storage arbitrage. Compared prediction-focused and decision-focused training against linear, MLP, LSTM, GRU and TCN baselines, evaluating forecast error alongside decision profit.

**Timing Matters** · [Paper](https://arxiv.org/html/2411.18719v2)

Co-first-author research on next-action timing prediction with Transformer–TCN sequence modeling and Time2Vec/RBF embeddings. The paper reports **38.30% accuracy over 96 time bins** on **11,665 synthesized action sequences**, exceeding the strongest baseline by **5.83 percentage points**.

## Language Models & Reasoning

**HalluDetect** · [Paper](https://aclanthology.org/2025.emnlp-industry.128/) · [Code](https://github.com/Spandan2003/halludetect)

First-author **EMNLP 2025 Industry Track** research on hallucination detection and mitigation in multi-turn legal assistants. HalluDetect achieves **68.92% detector F1** in the published evaluation; the study also benchmarks five mitigation architectures.

**[CuriousLLMs / Semantic RND](https://github.com/k-rt-k/CuriousLLMs)**

Implemented semantic novelty estimation for LLM reinforcement learning using Random Network Distillation, embedding normalization and intrinsic rewards. Benchmarked **30 RND configurations across three embedding backbones** to study novelty estimation, reward normalization and predictor behavior.

## Deep Learning Systems

My systems experience spans tensor storage, automatic differentiation, low-bit quantization, adapter fine-tuning and CPU/CUDA operators. I am interested in making model adaptation more memory-efficient while preserving numerical correctness and measuring the full training cost.

## Additional Engineering

- **[Playlist recommendation](https://github.com/k-rt-k/mlip):** Ranking evaluation, co-occurrence baselines and prompt-conditioned embedding retrieval for natural-language requests and seed-track continuation.
- **[JPEG image compression](https://github.com/Spandan2003/jpeg-image-compression):** Python grayscale codec spanning block DCT, quantization, coefficient coding, Huffman compression and reconstruction.
- **[DeepCarlsen](https://github.com/Spandan2003/soc23-DeepCarlsen):** Learned chess-position evaluation from structured board features, with move-selection and search experiments.
- **[Noise injection in sequential models](https://github.com/Nahush-27/Effect-of-Noise-Injection-in-Sequential-models):** Experimental study of stochastic perturbations in sequence-model training.

Linked team repositories retain their original authorship and history. Publication metrics describe the reported systems and evaluation settings; implementation roles and experiment details are documented in the corresponding repositories and papers.

## Selected Publications

- **HalluDetect** — Anaokar et al., EMNLP 2025 Industry Track. [Paper](https://aclanthology.org/2025.emnlp-industry.128/)
- **Timing Matters** — Ganatra\*, Anaokar\* and Bhattacharyya, arXiv preprint. *Equal contribution.* [Paper](https://arxiv.org/abs/2411.18719)
- **Nyay-Darpan** — JUST-NLP 2025. [Paper](https://aclanthology.org/2025.justnlp-main.8/)
- **Grahak-Nyay** — JUST-NLP 2025. [Paper](https://aclanthology.org/2025.justnlp-main.7/)
