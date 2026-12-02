# Spandan Anaokar

**Machine Learning Research & Engineering**

[Website](https://spandan2003.github.io/) · [LinkedIn](https://www.linkedin.com/in/spandan-anaokar/) · [Publications](https://aclanthology.org/people/spandan-anaokar/unverified/)

I develop machine learning architectures and systems for **foundation models, sequential data and efficient deep learning**. My research spans time-series forecasting, language-model reasoning and reliability, and learning for downstream decision-making. I am particularly interested in connecting model design with rigorous experimentation and efficient implementation.

- **Carnegie Mellon University** — M.S. in Machine Learning, expected December 2026
- **IIT Bombay** — B.Tech. in Engineering Physics, 2025; dual minors in Computer Science and AI/Data Science; department rank 3
- Previously a Data Science Intern at **Microsoft** and co-founder of **NeuralThread.AI**.

## Selected Research & Engineering

### Foundation Models & Time Series

**Curriculum Learning for Time-Series Foundation Models** · CMU Auton Lab

Engineered a scalable synthetic multivariate time-series generation framework spanning nine base signal families, nonlinear cross-channel dependencies and configurable noise processes. Investigated curriculum-driven pretraining across varying channel counts and signal complexity using distributed GPU infrastructure.

**[Decision-Focused Fine-Tuning](https://github.com/saloper/decision-focused-fine-tuning)** · Carnegie Mellon University

Adapted MOMENT time-series foundation models using LoRA and differentiable convex optimization through CVXPYLayers to optimize battery-storage energy arbitrage. Benchmarked prediction-focused and decision-focused learning across six model families, evaluating downstream decision quality alongside forecasting accuracy.

**Timing Matters** · IIT Bombay · [Paper](https://arxiv.org/abs/2411.18719)

Co-first-authored research on temporal event prediction using a hybrid Transformer–TCN architecture with Time2Vec and radial basis function embeddings. Achieved **38.30% accuracy across 96 time bins** on **11,665 synthesized action sequences**, outperforming the strongest baseline by **5.83 percentage points** in the reported evaluation.

### Language Models & Reasoning

**HalluDetect** · **EMNLP 2025 Industry Track** · [Paper](https://aclanthology.org/2025.emnlp-industry.128/) · [Code](https://github.com/Spandan2003/halludetect)

First-authored research on factual reliability in multi-turn legal conversational systems. Developed and benchmarked an LLM-based hallucination detector achieving **68.92% F1** in the published evaluation. The study also evaluates five hallucination-mitigation architectures spanning retrieval, verification and multi-agent workflows.

**[CuriousLLMs / Semantic RND](https://github.com/k-rt-k/CuriousLLMs)** · Carnegie Mellon University

Developed semantic curiosity mechanisms for LLM post-training by integrating Random Network Distillation (RND), semantic embeddings and intrinsic novelty rewards with Group Relative Policy Optimization (GRPO). Implemented semantic encoding and normalization, and benchmarked **30 RND configurations across three embedding backbones** to investigate novelty estimation and reward behavior.

### Deep Learning Systems

**QPeedle — Memory-Efficient LLM Fine-Tuning** · Carnegie Mellon University

Extended a custom automatic differentiation framework with packed uint8 storage and blockwise NF4 dequantization on CPU and CUDA, supporting quantized low-rank adaptation of Transformer models. Our team integrated QLoRA and fused CUDA operators, benchmarking training memory, throughput and language-model perplexity against full fine-tuning and standard LoRA.

In team experiments on GPT-2 small, fused QLoRA reduced peak GPU memory from **7.12 to 3.74 GiB (~47%)** and training step time from **2.50 to 1.50 seconds (1.67× speedup)** relative to full fine-tuning, with test perplexity of 26.0 versus 25.7.

## Additional Engineering Projects

| Project | Technical focus |
| --- | --- |
| [Playlist Recommendation](https://github.com/k-rt-k/mlip) | Natural-language music recommendation, prompt-conditioned embedding retrieval, item co-occurrence baselines and ranking evaluation. |
| [DeepCarlsen](https://github.com/Spandan2003/soc23-DeepCarlsen) | Learned chess-position evaluation, structured board representations and game-tree search experiments. |
| [Noise Injection in Sequential Models](https://github.com/Nahush-27/Effect-of-Noise-Injection-in-Sequential-models) | Gradient-update perturbations and experimental analysis of convergence and generalization in recurrent and Transformer models. |
| [JPEG Image Compression](https://github.com/Spandan2003/jpeg-image-compression) | Python grayscale image codec implementing block DCT, quantization, coefficient coding, Huffman compression and reconstruction. |

## Industry Experience

- **Microsoft — Data Science Intern:** Developed privacy-oriented, quantized LLM inference and agentic system-log diagnostics for resource-constrained environments.
- **NeuralThread.AI — Co-founder:** Led technical development of generative-vision workflows integrating diffusion models, segmentation and super-resolution for automated apparel imagery.

## Selected Publications

- **[HalluDetect: Detecting, Mitigating, and Benchmarking Hallucinations in Conversational Systems in the Legal Domain](https://aclanthology.org/2025.emnlp-industry.128/)** — EMNLP 2025 Industry Track · First author.
- **[Timing Matters: Enhancing User Experience through Temporal Prediction in Smart Homes](https://arxiv.org/abs/2411.18719)** — arXiv preprint · Co-first author (equal contribution).
- **[Nyay-Darpan: Enhancing Decision Making Through Summarization and Case Retrieval for Consumer Law in India](https://aclanthology.org/2025.justnlp-main.8/)** — JUST-NLP 2025.
- **[Grahak-Nyay: Consumer Grievance Redressal through Large Language Models](https://aclanthology.org/2025.justnlp-main.7/)** — JUST-NLP 2025.

## Technical Expertise

**Programming & systems:** Python, C++, C, CUDA, Linux, Git  
**Machine learning:** PyTorch, TensorFlow, Hugging Face, Transformers, state-space models, LoRA, NF4 quantization  
**Research:** Foundation models, sequence modeling, LLM post-training, differentiable optimization, experimental design and benchmarking

---

Selected projects include collaborative research; linked repositories preserve their original authorship. Reported benchmarks refer to their respective team implementations and evaluation settings.

More about my research and experience: **[spandan2003.github.io](https://spandan2003.github.io/)**.
