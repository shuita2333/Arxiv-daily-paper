# 🧠 大模型相关研究 | 2026年12月16日

> 本类共 **486** 篇论文：已确认 **455** 篇，待复核 **31** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**101-150**（第 3/10 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | **101-150** | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-486](./part-10.md)

---

### 101. [Right Verdict, Right Evidence: Evidence-Contract Post-Training for Vulnerability Detection](https://arxiv.org/abs/2612.19788)

**<font color=#1a73e8>作者：</font>** Yihao Hu, Xianglong Zeng, Pan Wang 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> LLM-based vulnerability detectors are often trained and judged on their verdicts, yet a correct verdict can have unsupported evidence. We call this verdict-evidence decoupling and show that it is measurable: fine-tuning on labels alone raises accuracy while the supporting evidence gets worse. We present VulEvidence, which makes the evidence part of the target. A typed Evidence Contract, comprising the verdict, execution trace, root cause or guard, security impact, and cited program entities, makes source-evidence claims explicit for auditing; evidence-contract post-training learns contracts from four complementary views of vulnerable-patched pairs and aligns them with a reward that scores grounding as well as the verdict; and VulEvidence-Bench scores outputs against expert-audited references written in the same contract. On BenchVul, VulEvidence raises Qwen3-4B accuracy from 71.4% to 83.5% (85.0% with Qwen3-8B), surpassing prompted frontier models in both accuracy and evidence quality as well as published task-specific detectors, and its findings in real codebases have earned 12 CVEs. One contract, shared by training, alignment, and evaluation, lets a detector's verdict and its evidence improve together.

---


### 102. [Near-Miss Context Contamination and Language-Asymmetric Evidence Arbitration in LLMs](https://arxiv.org/abs/2612.19806)

**<font color=#1a73e8>作者：</font>** Jebish Purbey, Sanjeeb Prasad Panday, Barnnita Shrestha 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Retrieval-augmented generation assumes that language models can use relevant context while rejecting semantically related but non-evidential context. Further, multilingual retrieval adds a second assumption that when evidence appears in different languages, models arbitrate by factual content instead of language cues. We test both these assumptions as generator-side failures to understand how models bind, compare, and trust evidence across languages. We first study near-miss contamination where we add true, relation-matched context about a nearby entity that does not answer the target question. Across Mintaka and PopQA, this context raises distractor adoption before any direct contradiction is introduced, and the effect persists across every tested model and language.
We then study language evidence arbitration where English and local-language evidence disagree. We find that language preference is model-family dependent. GPT-5.4-mini leans toward English across all four languages, while DeepSeek models lean toward local-language evidence for all tested languages. We also run a label-only control where both snippets are written in English, and only the source label varies, and find that evidence labeled as English is over-trusted, with 95\% bootstrap confidence intervals excluding zero across all 16 model-language pairs. Our results thus show that context use is shaped by entity proximity, language preference, and source-language metadata.

---


### 103. [Tracking Evolving Needs: Discovering and Naming Dynamic Intents in Customer Service Dialogues](https://arxiv.org/abs/2612.19824)

**<font color=#1a73e8>作者：</font>** Tzung-Sheng Lin, Shu-Yun Chen, Yun-Nung Chen  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Open-world dialogue systems must handle utterances with unseen intents, making new intent discovery (NID) an essential task. We propose a novel NID framework that integrates contrastive learning with frozen large language model (LLM) embeddings to produce discriminative representations while preserving pretrained generalization. The modular pipeline explicitly separates embedding generation, representation learning, and clustering, allowing flexible adoption of future advances in LLMs or clustering techniques. To enhance interpretability in practice, we introduce an automatic naming mechanism that assigns human-readable labels to discovered intents, a crucial yet often overlooked component for real-world deployment. In addition, we present a naming-based evaluation method that quantifies the alignment between system-generated and human-annotated intent names, directly reflecting the semantic quality of discovery results. Experiments on benchmark datasets and a challenging real-world multi-turn ASR corpus demonstrate the effectiveness, generalization, and robustness of our approach.

---


### 104. [Similar but Not Asserted: RELEVER, a Benchmark for Relation Evidence Retrieval](https://arxiv.org/abs/2612.19826)

**<font color=#1a73e8>作者：</font>** Eyal Stolov, Yoav Goldberg, Oren Glickman  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> High-stakes applications demand retrieving textual evidence for specific relational facts rather than broad topical similarity. However, standard retrieval benchmarks focus on general semantic relevance, masking dense models' inability to filter out superficially similar distractors. To address this gap, we introduce RELEVER, a benchmark formalizing RELation EVidence Retrieval at scale. Instead of relying on broad semantic matching, systems must identify passages that explicitly assert a targeted relational fact between entities. RELEVER spans 1,100 queries over 1.08M English Wikipedia paragraphs, producing over 2.24M query-passage pairs annotated by a human-validated LLM judge. Evaluating 18 competitive retrievers and 10 rerankers reveals a severe performance ceiling, where the top retriever, ColBERTv2, achieves a Precision@R of only 0.245, while general retrieval leaderboards fail to predict task performance. Ultimately, RELEVER exposes a critical blind spot in current neural search architectures and establishes a benchmark to drive the next generation of relation-aware retrieval engines. All code, data, and evaluation artifacts are publicly available.

---


### 105. [Associate, Match, and Propagate: Full-Spectrum Guidance for Training-free Zero-Shot Hyperspectral Classification](https://arxiv.org/abs/2612.19830)

**<font color=#1a73e8>作者：</font>** Zhiyu Wang, Wang Liu, Puhong Duan 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Zero-shot hyperspectral image classification aims to recognize land-cover categories without labeled training examples. Vision--language models (VLMs) provide transferable semantic knowledge, but their predictions on RGB proxies do not directly exploit the full spectral measurements. We present Associate, Match, and Propagate (AMP), a training-free framework that incorporates full-spectrum information into frozen VLM inference. Associate constructs class-agnostic spectral prototypes and models pixel--prototype and prototype--prototype associations. Match then projects these associations onto visual patches to modulate CLIP attention, producing spectrally guided semantic predictions. Finally, Propagate refines these predictions through global prototype propagation and local pixel propagation, followed by class-score calibration. We conduct extensive experiments on 10 hyperspectral datasets spanning various environments, with diverse sensors and spatial resolutions. Experimental results show that AMP achieves the highest average OA, AA, and $\kappa$ among all compared methods, outperforming previous state-of-the-art RGB-proxy methods by $+14.8$, $+13.3$, and $+17.6$ points in average OA, AA, and $\kappa\times100$, respectively.

---


### 106. [DSparse: A Block Diffusion Drafter with Block-Shared Sparse Attention](https://arxiv.org/abs/2612.19852)

**<font color=#1a73e8>作者：</font>** Nuo Shen, Ziyu Zhong, Yuhuan Zhao 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Block diffusion drafters propose several tokens in parallel, but reading the full history on every draft pass becomes expensive as the context grows. Dynamic sparse attention can reduce these reads, yet retrieving history independently for each draft position repeats the search and limits key-value reuse across positions. We find that draft positions can share a dynamically selected set of history tokens and make nearly as many consecutive correct predictions as with full attention. We introduce DSparse, a block diffusion drafter with block-shared sparse attention. For each layer and key-value head, we train an indexer to select one set of history blocks for the entire draft block using the attention weights of its prediction positions. At inference time, the indexer uses features available at the start of the round to batch retrieval across layers, and the attention kernel reuses the selected keys and values across positions. Across three long-context workloads at 32 concurrent requests, DSparse delivers 21-30% higher decode throughput than full-attention DFlash2 on Qwen3.5-4B and 16-24% higher throughput on Qwen3.5-9B.

---


### 107. [APEX: Adaptively Balancing Off-Policy Guidance and On-Policy Exploration for LLM Reasoning](https://arxiv.org/abs/2612.19853)

**<font color=#1a73e8>作者：</font>** Yuchen Wang, Zikang Zhang, Duo Xu 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> In post-training large language models (LLMs), supervised fine-tuning (SFT) provides expert guidance but can overfit, while reinforcement learning (RL) enables exploration but often suffers from cold-start and sparse-reward issues. Although combining SFT with RL is intuitive, naively mixing off-policy expert data into on-policy RL can induce distribution shift and destabilize optimization. We propose APEX, a framework that harmonizes off-policy guidance and on-policy exploration via a Cognitive State Awareness mechanism. Specifically, APEX leverages a perplexity-based Student's $t$-test to compare the sequence-level perplexity distributions of on-policy generations against candidate offline data. This comparison diagnoses whether failures reflect sampling stochasticity or missing knowledge. Guided by this diagnosis, APEX adaptively gates GRPO optimization and modulates SFT supervision. The framework preferentially selects offline samples that are statistically consistent with the current on-policy distribution to guide RL updates, while filtering out high-shift data and verifiably incorrect samples that could destabilize training. APEX also uses a dynamically weighted SFT loss when needed. Extensive experiments show that APEX improves over SFT-then-RL by +7.10 points in average pass@1 on six math benchmarks and by +15.50 points on three general reasoning benchmarks.

---


### 108. [Predicting LLM Deobfuscation Failure from Structural Code Complexity](https://arxiv.org/abs/2612.19865)

**<font color=#1a73e8>作者：</font>** Sebastian Raubitzek, Ammara Zamir, David Schmidt 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) are increasingly used for reverse engineering native binaries, raising concerns about the effectiveness of code obfuscation against automated analysis. Existing studies have evaluated how successfully LLMs reconstruct obfuscated programs, but provide limited insight into the structural properties associated with deobfuscation failure. In this work, we investigate whether structural code-complexity measurements can help predict when LLM-based deobfuscation fails, before a reverse-engineering attempt is performed. We reuse a benchmark of C programs protected with single and layered Tigress transformations and combine the recorded deobfuscation outcomes with complexity measurements derived from the corresponding code samples. We formulate deobfuscation failure prediction as a binary classification problem using 56 structural features and train a CatBoost classifier using the deobfuscation outcomes obtained with Binary Ninja (Binja). For the Binary Ninja setting, the dataset contains 12,372 samples, of which 27.06% correspond to failed deobfuscation attempts. The classifier achieves a mean balanced accuracy of 0.8660, failure recall of 0.8215, and failure PR-AUC of 0.8786. We further use SHAP analysis to identify the structural features and value ranges associated with successful and failed deobfuscation. Our findings show that, within the evaluated benchmark, structural code complexity provides useful information for predicting LLM deobfuscation outcomes, allowing us to study resistance at the level of individual protected programs rather than relying only on the obfuscation techniques applied. Failed deobfuscation, and thus higher resistance, is associated with code and decision logic concentrated in single large functions, many conditional statements and compound conditions, few explicit loops, and few parameters per function.

---


### 109. [ARD-Review: Generating Accurate, Reasonable, and Diverse AI Peer Reviews](https://arxiv.org/abs/2612.19869)

**<font color=#1a73e8>作者：</font>** Wenqi Marshall Guo, Shiyu Zhou, Guangzeng Han 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Current AI review systems tend to generate generic, unsuited, nitpicky, and invalid (GUNI) feedback, and this failure mode risks homogenizing not only reviews but, through defensive writing, the papers themselves. Many of these approaches also evaluate the paper without relying on previous human reviews, so their scores may not match human ratings. We propose ARD-Review, a split-role pipeline that combines a high-recall harsh critic, an adversarial merger that aggressively filters GUNI content, and a retrieval-based calibration step that anchors scores to human-reviewed reference papers. We also introduce a new evaluation suite, ARD-Bench, to quantify the GUNI tendency in AI-generated reviews. On ARD-Bench, our method achieves the best scoring correlation among non-commercial review systems. The DeepSeek-based ARD-Review is the only non-commercial method that significantly outperforms the human one-vs-one baseline on both correlation metrics and MAE. When paired with the stronger Sonnet 4.6 backbone, it outperforms the one-vs-rest human baseline and even surpasses the commercial CSPaper method. Its review content quality is also significantly better than that of all other methods tested. It wins 85.53% of pairwise validity comparisons while keeping cross-paper overlap close to the direct-review level.

---


### 110. [What Does a Language Model Mean by "Almost Certain"? A Measurement Model for Verbal Uncertainty](https://arxiv.org/abs/2612.19880)

**<font color=#1a73e8>作者：</font>** Tom Diethe  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> A language model's verbal confidence is a communication channel, yet evaluations summarise it with a single expected calibration error (ECE) statistic. This conflates three separate failures: whether the phrase carries information about correctness (discrimination), whether the model is over- or under-confident (level), and whether its phrases mean what readers' phrases mean (lexicon). We treat a verbal probability lexicon as a measurement instrument, with cutpoint priors from human elicitation, and build a Bayesian latent variable model that separates the three. Discrimination cannot be identified from one model's responses without an assumption about item difficulty, but items shared across models remove the need for it. Simulation-based calibration exposed a bias in our two-stage procedure. We correct it, and the correction barely moves the real-data results. A 0.5B model looks severely overconfident by ECE (0.76), yet its confidence is uninformative (AUROC 0.52). Across Qwen2.5 models from 0.5B to 72B, sensitivity rises with scale, with a slope of 0.034 per unit of log parameter count (90% interval 0.021-0.047, or 0.014 under a 2PL). With Llama and Gemma, fourteen models share one curve (0.037). Token probabilities rank items better than the stated term.

---


### 111. [Rescaling Removes Most of the Rounded-Loss Advantage of Training Under NVFP4](https://arxiv.org/abs/2612.19886)

**<font color=#1a73e8>作者：</font>** Harvey Dam, Vinu Joseph, Ganesh Gopalakrishnan  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> A language model to be served in a block-scaled format, in which a block of numbers shares one scale, can be trained in a wider format that scales each number by its own exponent and rounded afterwards, or trained with the rounding in its forward pass; the second route is expected to give the lower loss after rounding, the served loss, because the model learns a function that tolerates the rounding. We show that for NVIDIA's NVFP4 most of the format-trained model's advantage lies in how the model is stored, not in the predictions it makes. Before rounding, a transformer makes the same predictions when the scale of a hidden coordinate moves between the layer that writes it and the layer that reads it. One such rescaling, set by a SmoothQuant-style balancing rule for both models of a matched pair, lowers the served loss of the model rounded afterwards, whose scales are unbalanced for the block format, and raises that of the format-trained model, whose weights, trained under the rounding, sit where rounding them costs unusually little loss. Afterwards the format-trained model serves the higher loss in 8 of 9 pairs: it still tolerates rounding better, but that tolerance costs more loss before rounding than it saves after; in the ninth, one of the two trained longest, the rescaling removes 90% of its lead. Comparisons of the two routes therefore also measure each model's scale balance and weight placement, and should rescale both models before attributing a difference to the function.

---


### 112. [Ariadne: Discrete Tokenization for the Physical Sciences on Arbitrary Domains](https://arxiv.org/abs/2612.19893)

**<font color=#1a73e8>作者：</font>** Levi Lingsch, Sepehr Mousavi, Laura De Lorenzis 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Discrete tokens are the fundamental representation of next-token prediction models for language, image, and video generation. Simultaneously, they are highly compressed units of information. In scientific computing, both properties are valuable: tokens enable cost-efficient storage of simulation data and serve as representations for downstream learning. Discrete tokens for scalar physical fields and numerical solutions to PDEs have recently been developed, but these rely on convolutions for regular grids. Much of the data in science and engineering, meanwhile, lies on unstructured meshes and point clouds, and contains geometry which is itself part of the data. To address this gap, we present Ariadne, a discrete tokenizer for physical fields and geometries on arbitrary domains, generating tokens from a common vocabulary for data from many solvers and discretizations. Ariadne divides a sample into patches, refined according to the point density, and represents each patch with a 23-bit token. Tokens are decoded as neural fields which may be queried anywhere within the support of the patch. Surface geometries are represented as the zero level set of a signed distance function. One model is trained jointly on 22 datasets of 2D fields, 3D fields, surface fields, and 3 geometric shape datasets. We compare our approach against CNN-based tokenizers on 11 datasets on regular grids and transformer-based tokenizers on 29 PDE datasets, where Ariadne is more accurate on 9 and 26 of them, respectively. We also demonstrate that our discrete tokenizer is a competitive alternative to implicit neural representations, reconstructing with similar accuracy, while encoding 20x to 8,000x faster and into one vocabulary shared by all samples rather than one network per sample. On geometries, Ariadne reconstructs surfaces more accurately than both classical codecs and learned approaches at identical bit rates.

---


### 113. [NaCo: Visual Context Compression for Native MLLMs via Atomic Cluster--Singleton Coverage](https://arxiv.org/abs/2612.19903)

**<font color=#1a73e8>作者：</font>** Xiuyang Wu, Yangning Li, Shuo Guo 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Visual context compression is essential for efficient inference in multimodal large language models (MLLMs). However, existing methods are designed for adapter-based MLLMs and rely on stage-specific signals: encoder class-token attention, a learned projector, or shallow projector-induced alignment. Native MLLMs jointly model vision and language in one unified space without adapters, providing none of these signals. Even when adapted to native backbones, prior methods degrade sharply under high compression because they score tokens individually and rely on shallow query relevance. To understand why, we explore the native spaces of continuous-token SenseNova-U1-8B and discrete-token LongCat-Next-74B. In both, visually homogeneous regions produce near-duplicate tokens in tight clusters, whereas distinct regions remain singletons, which we call the Cluster-Singleton Structure. This structure exposes redundancy, yet query relevance is absent at the input and emerges only in deeper layers. Based on these findings, we propose NaCo (Native Atomic Coverage), which treats each cluster or singleton as an atomic unit and keeps the top-K tokens by unit-smoothed importance minus local duplication, preserving singletons while sparsely sampling clusters. To predict input relevance while keeping the backbone frozen, NaCo distills deep gradient attribution into a single-block Importance Scorer. To further reduce training cost, we also propose NaCo-Free, a training-free variant using only intrinsic token statistics: embedding norm and discrete code rarity. Extensive experiments across six benchmarks at 50%, 75%, and 90% token reduction show that both variants surpass all adapted baselines, outperforming the best baseline at 90% reduction by 6.5 and 9.0 average points (NaCo) and 5.5 and 8.6 points (NaCo-Free) on SenseNova-U1-8B and LongCat-Next-74B, respectively.

---


### 114. [CG-DIS: Confidence-Gated Dynamic Inference for Energy-Efficient Large Language Models on Consumer Laptops](https://arxiv.org/abs/2612.19911)

**<font color=#1a73e8>作者：</font>** Sghir Abderrahman, Anouar Imel, Fuad Al-Yarimi 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Consumer laptops can now keep a small and a large language model resident on one GPU, but answering every request with the large model costs 4.6 times more energy. Routers that pick the model from the prompt barely help: across five benchmarks they gain less than 0.6 points over random routing, because for two models of the same family the prompt says little about which model is needed. We present CG-DIS, a confidence-gated dynamic inference system that lets the small model answer first and escalates only when its probability for its own answer falls below a calibrated gate, with no router model and no extra memory. We prove that at a fixed escalation budget only the ranking of the gate signal matters, give a two-measurement energy model that predicts the measured saving to within one point, and replace brittle temperature thresholds with a battery- and thermal-aware controller with hysteresis. In a prospective test on an RTX 5060 laptop with Qwen2.5-1.5B and -7B, on 4,000 questions unseen during calibration and with GPU energy measured through NVML, CG-DIS keeps 60.3% of requests on the small model, cuts energy by 40.8% and answers 45% faster for 2.9 points of accuracy. It is 2.4-3.6 points more accurate than prompt routers, including RouteLLM-BERT ($p<10^{-6}$), and spends 43 J per additional correct answer against 61-79 J.

---


### 115. [FuseCorrect: Beyond Pointwise Recovery for Layer-Pruned LLMs via Causal Token-Graph Unrolling](https://arxiv.org/abs/2612.19916)

**<font color=#1a73e8>作者：</font>** Jie Wang, Longyi Liu, Hongxiang Peng 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Layer pruning deletes a contiguous segment of decoder layers, shortening every token's forward path but leaving the retained layers with inputs they were never trained to consume. Existing boundary correctors -- channel alignment, per-token replacement -- are pointwise: they repair token-local mismatch but cannot, by construction, reproduce the cross-token response of the removed self-attention sublayers. Reinserting attention would restore that response at exactly the cost pruning seeks to remove. We introduce FuseCorrect: from a shared anchor produced by closed-form channel alignment, a pointwise affine branch and a causal token-graph branch run in parallel. The graph branch learns sparse local connectivity from feature distances and unrolls graph-smoothness-inspired diffusion updates, giving constrained cross-token refinement at a cost linear in sequence length. Across five OPT and Llama backbones under seven-layer compression, FuseCorrect trains only 0.21-0.53M parameters -- 20-49 times fewer than fine-tuned LinearPatch (LP+FT) -- yet attains the lowest six-corpus aggregate perplexity (up to 24% below LP+FT) and the highest mean multiple-choice accuracy among evaluated compressed methods on every backbone. Controlled ablations further show that its learned connectivity contributes beyond added pointwise capacity and fixed local topologies.

---


### 116. [Beyond News Sentiment: Decoupling Fact, Belief, and Price for Uncertainty-Aware LLM Trading](https://arxiv.org/abs/2612.19943)

**<font color=#1a73e8>作者：</font>** Xinyue Shen, HaoWen Deng, Xiaoling Hao  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language model (LLM) trading agents increasingly process breaking news and social streams, yet text-mediated pipelines conflate claim veracity, echo-amplified crowd belief, and market pricing, causing costly hype chasing or panic selling. We observe that sustainable event-driven edge arises not from raw sentiment, but from explicit gaps among grounded facts, crowd consensus, and priced-in expectations, paired with restraint under thin margins. Accordingly, we propose \textbf{FBPA} (\textbf{F}act--\textbf{B}elief--\textbf{P}rice--\textbf{A}ction), a cognitively decoupled multi-agent framework combining LLM reasoning with supervised numerical control across causal snapshots. FBPA estimates 3-month event corroboration probabilities via a supervised text-based estimator, aligns crowd belief and market-implied expectations onto $[0,1]$ to expose hype and mispricing probability gaps, and pairs centralized managerial auditing with an asymmetric friction-aware execution policy. Evaluated on dual-LLM annotated, spot-checked US (US200, including its held-out US100-OOS half) and Chinese A-share (CN100) benchmarks across DeepSeek-v4.1-flash and GPT-5.2 under $0.1\%$ one-sided fees, FBPA outperforms seven baselines on both backbones---achieving $+0.4591\%$ 5-day net return ($0.3454$ Sharpe) on US200, $+0.5491\%$ ($0.3728$) on US100-OOS, and $+0.4593\%$ ($0.3078$) on CN100 with DeepSeek---while ablations, fee-tier, 15-day, noise, and de-identification analyses support robustness across settings.

---


### 117. [Knowing When to Stop: Risk-Controlled Internal Stopping for Vision-Language-Action Policies](https://arxiv.org/abs/2612.19947)

**<font color=#1a73e8>作者：</font>** Zerui Yang, Quan Xue, Weikang Guo 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> A robot policy can solve a task and then undo its own work. Standard manipulation benchmarks hide this failure by ending an episode as soon as the simulator detects success. We disable this automatic termination and evaluate four pretrained vision-language-action (VLA) policies across 90 tasks. On Meta-World MT50, SmolVLA reaches the goal in 52.6% of episodes but retains it in only 26.8% at the standard horizon. On LIBERO, the gap between goal attainment and retention reaches 12.0-15.1 percentage points (pp) for pi0.5, pi0, and OpenVLA-OFT at twice the standard horizon. Success lasting fewer than 10 consecutive steps accounts for only 1-6% of these regressions. We introduce risk-controlled internal stopping for frozen VLAs. A lightweight head reuses hidden states computed during action generation to predict whether the goal will remain satisfied after a 30-step physical hold. It requires no extra Transformer forward pass and runs in under 0.1 ms on CPU. We calibrate the stopping rule with Learn-then-Test at a 5% risk budget. In live closed-loop trials at the standard Meta-World horizon, conservative calibration raises post-hold success from 26.5% to 35.6%, rescuing 92 episodes at the cost of one premature-stop failure and reducing rollout time by 20.3%. Calibrating for counterfactual harm raises success to 39.8% and reduces rollout time by 32.2%. On LIBERO, stopping improves retention by 0.9-3.5 pp and cuts rollout time by 29.9-35.8% across all three policies at the standard horizon. Under conservative calibration on Meta-World, training on hold outcomes outperforms an otherwise identical instantaneous-success classifier by 2.9-4.9 pp. On unseen tasks, retention improves by 3.9-5.1 pp across all four policy-benchmark pairs. On seen LIBERO tasks, 28 paired comparisons detect no significant retention difference between frozen-policy stopping and LoRA stop fine-tuning.

---


### 118. [When Conditions Change: Measuring Target-Set Robustness in Visual Grounding](https://arxiv.org/abs/2612.19959)

**<font color=#1a73e8>作者：</font>** Liting Luo, Jing Yuan, Zemin Liu  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Visual grounding is a key capability because it connects linguistic instructions to the specific image regions on which downstream reasoning and action depend. However, existing systems are commonly evaluated on independent image-query pairs, which can hide whether they actually follow the complete visual and linguistic conditions that determine a referent and update their predictions when those conditions change. Therefore, we introduce CounterGround, a benchmark for measuring target-set robustness under matched image-side and query-side interventions. Specifically, CounterGround contains 13,760 cases across Attribute, Quantity, Disambiguation, Spatial, and Language tasks, with a 1,024-case Test split organized into 303 complete source families that require preservation, rebinding, cardinality changes, or empty outputs. Unfortunately, across 13 external systems, five-task macro accuracy drops on average from 60.00% on positive cases to 42.43% on counterfactual cases (a 17.57-percentage-point gap), revealing substantial target-set inconsistency. In this paper, we further study a controlled mitigation by adapting Qwen3-VL-8B with condition-focused supervision on the 7,207-case Train split. Our adapted model reaches 79.78% positive accuracy, 66.05% counterfactual accuracy, and improves macro Family ACC from 30.32% to 52.15% over the backbone. These results show that conventional localization accuracy can overstate grounding reliability and that matched-family evaluation, together with targeted reasoning supervision, provides a practical foundation for more evidence-sensitive visual grounding. Project page, code, and datasets: this https URL

---


### 119. [ToolRoute: QoS-Aware Context Routing for Agent-as-a-Service Runtimes](https://arxiv.org/abs/2612.19969)

**<font color=#1a73e8>作者：</font>** Jize Wang, Zifei Shan, Hongbo Jin 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Agent-as-a-Service (AaaS) runtimes like OpenClaw have emerged as a new paradigm for general-purpose task solving: an LLM orchestrator selects and invokes external services in open-ended loops with high autonomy, and acts on the user's behalf. However, such autonomy often degrades the quality of service (QoS): inefficient service usage leads to excessive context growth, unnecessary interactions, and poor token efficiency. We identify three failure modes across the service invocation lifecycle: irrelevant service descriptions inflate context before execution; important observations become difficult to recover as invocation histories accumulate; and without termination control, agents sink into unproductive redundant exploration and ultimately fail to deliver valid solutions. We present ToolRoute, a training-free runtime middleware that integrates task-relevant service selection, observation recaps, and interaction budget control. These components respectively manage capability exposure, evidence accessibility, and trajectory growth. Across three agent runtimes evaluated on GAIA, Terminal-Bench V2.0, and SWE-Verified Easy100, ToolRoute improves QoS in most settings. On GAIA, it improves OpenClaw's accuracy from 50.9% to 54.5% while reducing token consumption by 26.0% and cost by 20.4%. Ablations characterize the distinct component roles and their combined accuracy-efficiency trade-offs, and cross-model and skill routing experiments further verify its generalizability.

---


### 120. [Fast Agent-native Filesystem Recovery via Dependency-Guided Rollback with Lancet](https://arxiv.org/abs/2612.19986)

**<font color=#1a73e8>作者：</font>** Fangqi Bi, Yanqi Pan, Hao Huang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Agent-native filesystem recovery is important for long-running tasks that need to undo unexpected file and directory modifications, such as those caused by LLM hallucinations. Existing approaches roll back all effects after a checkpoint, including changes to unrelated files and directories. This wastes 54.02% to 56.98% of task progress and increases recovery time and token costs.
We propose Lancet, an agent-native filesystem recovery framework for fast rollback. Its key idea is dependency-guided rollback: undo effects related to user-specified files or directories while preserving unrelated effects. This approach must identify related effects and keep filesystem state consistent with agent context. Lancet addresses these challenges with a state tracer and a state synchronizer. We implement Lancet on Linux OverlayFS over Ext4 and XFS, and integrate it with SWE-agent and Codex. Experiments with microbenchmarks and real-world workloads show that Lancet limits rollback effects to user-specified files and directories, speeds up task recovery, and reduces token costs.

---


### 121. [From One Lesson to Every Child: Constraint-Grounded LLM Adaptation of Special-Education Materials](https://arxiv.org/abs/2612.20010)

**<font color=#1a73e8>作者：</font>** Dongjie Wang, Ye Zhang, Mao Tian 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Every child deserves an education that enables them to learn, participate, and thrive; for students with disabilities in particular, personalization is not an optional preference but a fundamental necessity. While an Individualized Education Program (IEP) records each student's needs, manually preparing compliant materials for every lesson exceeds teachers' available time and effort. Although Large Language Models (LLMs) could reduce this workload, simple prompt-based interactions often fail to meet documented compliance requirements. Furthermore, repeated prompting introduces a regression risk, in which subsequent revisions create new violations that were absent from the preceding draft.
To address these challenges, we propose a constraint-grounded framework comprising a profile-to-constraint compiler, a rubric-grounded revision loop, and a deterministic verifier. The compiler translates student profiles into machine-checkable constraints to guide initial generation; the revision loop restates these constraints to prevent compliance drift; and the verifier checks outputs and provides rule-level evidence for teacher review. We evaluate the framework across multiple conditions, models, and languages, generating 4,318 artifacts.
Our evaluation shows that profile conditioning substantially improves compliance across all model tiers, increasing rule-verified compliance from as low as 0.56 without profile conditioning to as high as 0.99 with profile-grounded constraints. Explicitly restating constraints during revision further prevents compliance drift, while rubric grounding steers qualitative improvements toward appropriate language use and student-interest integration. Finally, we find that symbolic feedback is highly effective for verification but provides minimal direct improvement in generation quality. Our code and data are available in the supplementary materials.

---


### 122. [Agentic AI Optimization of a Verifiable $1/\sqrt{x}$ Quantum Circuit](https://arxiv.org/abs/2612.20052)

**<font color=#1a73e8>作者：</font>** Gianluca Longoni  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Google's Kaggle competition google-verifiable-quantum-circuit-compilation seeks better compilations of three bottleneck subroutines in fault-tolerant quantum algorithms. Benchmark I is a kickmix circuit applying the phase exp(2 pi i / sqrt(x)) for every x in [1, 3133452] (n_p = 10), the dominant primitive in first-quantized Coulomb simulations for inertial confinement fusion. Kickmix circuits are classically verifiable by fuzz testing, so the design space is searchable by an AI agent in a closed loop. I built a harness that closes this loop: an agent proposes a change, an exact fixed-point model screens it in milliseconds, and the competition's frozen verifier decides what survives. A seeded, model-aware proposer reduces the verified score from 1,629,315 to 1,449,681 (-11.0%) at n_p = 6 and from 2,076,774 to 1,941,281 (-6.5%) at competition scale (n_p = 10), every promoted candidate passing the frozen fuzz test. Search-based proposers (tabu, GA, annealing) then reduce the n_p = 6 score to 1,402,426 (-14.0% overall). An open-weight LLM identifies the same direction as the search proposers but fails to find the feasible combination at n_p = 6; at n_p = 10 it finds a different kind of win (fewer set bits in the coefficient constants). A hybrid proposer (LLM direction + search repair) promotes a further polynomial refit at n_p = 10, reaching 1,939,830 (-6.6% overall), the submission I reported. A tabu search run at n_p = 10 finds a substantially better candidate (1,819,124, -12.4% overall), not submitted (err/tol 0.952 vs 0.734). A self-reprompting proposer shows the LLM can diagnose its own mistakes but not yet beat the champion. I argue the two are complementary, and fine-tuning the LLM on quantum-circuit optimization traces is a promising direction. The n_p = 6 optimum does not transfer to n_p = 10, and the exact model is cheap enough (about 1.5 s) to run the loop at competition scale.

---


### 123. [GHOST: Botnets as a Swarm Execution Platform for an Adversarial Multi-Agent Orchestrator](https://arxiv.org/abs/2612.20060)

**<font color=#1a73e8>作者：</font>** Harrison Simpson, Kshitiz Aryal, Maanak Gupta  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Motivated by a lack of empirical telemetry on agentic orchestration of distributed attacks, we introduce the Generative Hierarchical Orchestration of Swarm Topologies (GHOST) framework to evaluate the risks of a hierarchical multi-agent system (HMAS) orchestrating a stateless, distributed, and ephemeral botnet as a swarm execution platform. We conduct an extensive evaluation comprising 100 runs across five adversarial scenarios using GPT-5.4 series models to identify the capabilities and limitations of an HMAS-orchestrated botnet. Notably, GHOST demonstrated high effectiveness in coordinating distributed adversarial actions, achieving an 80% success rate in stateless privilege escalation and 65% success in securing initial access to a vulnerable workstation. Through verbose logs of agent communication and command outputs, as well as in-depth API usage data, we analyze GHOST's capabilities to identify failure modes and inform future defense against such a system.

---


### 124. [Agentic Continual Pre-training for Data Science Agents](https://arxiv.org/abs/2612.20062)

**<font color=#1a73e8>作者：</font>** Bingnan Xiao, Shupeng Kang, Mingjun Ma 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) are increasingly used as data-science agents that perform tasks by analyzing complex datasets. Data-science agents connect analysis procedures to the meaning and structure of the data and revise their analyses in response to execution feedback, and are typically developed through supervised fine-tuning (SFT) and reinforcement learning (RL). In this paper, we introduce Agentic Continual Pre-training (Agentic CPT) to train models on data analysis tasks before post-training. We first generate capability cards from analysis code and its input data, and run selected questions from the cards on the same data to collect tool-interaction trajectories. We apply Agentic CPT to Qwen3.5-4B and Qwen3.5-9B. Evaluation on DABStep and CoDA-Bench shows effective improvements over the corresponding models trained without CPT, indicating that data-science agents significantly benefit from learning analysis knowledge and tool interaction through Agentic CPT.

---


### 125. [Enhancing RT-DETR Efficiency with Mixture of Experts Approach and Matrix Decomposition](https://arxiv.org/abs/2612.20065)

**<font color=#1a73e8>作者：</font>** Thanh-Thien Nguyen, Quoc-Cuong Nguyen, Duc-Lung Vu  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> In real-time object detection, convolutional neural networks (CNNs) have traditionally dominated the field. Recently, however, RT-DETR - a transformer-based object detection model - has emerged as a competitor to the CNN-based YOLO series by tackling limitations introduced by non-maximum suppression (NMS) in YOLO. Despite its strong potential, RT-DETR requires extensive runtime optimizations, such as conversion to a TensorRT environment, to achieve competitive processing speeds. Additionally, RT-DETR's scaling approach focuses solely on adjustments within the decoder stage. In this paper, we propose a novel enhancement by integrating Mixture of Experts (MoE) and matrix decomposition techniques into RT-DETR's encoder stage. This enhanced encoder significantly reduces computational complexity while preserving accuracy. Our model achieves a 50% reduction in FLOPs of encoder for a 640x640 input size, with only a minimal 0.4% drop in average precision (AP) on the COCO dataset, compared to the original RT-DETR. The official implementation code of our method is available at this https URL

---


### 126. [Plotscape: An Authoring Environment for Forming and Maintaining Logic in Branching Narratives](https://arxiv.org/abs/2612.20069)

**<font color=#1a73e8>作者：</font>** Zhenglei Liu, Jiaping Li, Huanchen Wang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Authors of branching narratives write content and encode, through variables and conditions, how choices shape later plots. As stories grow, these cross-path effects become hard to track. Existing tools support expressing such logic but offer little help forming it as intentions evolve. A formative study with seven experienced creators showed that authors often decide what an event changes before knowing how to encode it, and struggle to trace how local edits propagate. We present Plotscape, an authoring environment whose Unified Narrative Representation links narrative text and branch intent to variable writes and conditions. Authors can defer numerical values, inspect cross-path reachability after edits, and collaborate with an LLM grounded in that structure. In a within-subjects study (N=12) against a feature-ablated baseline, participants reported lower workload. Qualitative analysis also showed three limits. Reachability feedback did not replace narrative judgment, deferred values were sometimes forgotten, and delegation eroded authors' understanding.

---


### 127. [Online Habit Compilation with Sublinear Epistemic Wakeups under Non-Stationary Dynamics](https://arxiv.org/abs/2612.20085)

**<font color=#1a73e8>作者：</font>** Shiqi Cao  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Querying a large language model (LLM) at every embodied step incurs multi-second latency and linear token cost on repetitive routines, while frozen fast policies or single-signal deferral gates fail under unseen hazards or silent reward reversals. We present HabitController, a zero-pretraining online CPU habit compiler (0.03-0.05 ms median local step; 0.91-1.11 ms with rehearsal). It pairs Sherman-Morrison epistemic gating and an expanding 2-layer tanh MLP with an asymmetric outcome-shortfall predictor that triggers directional rank-1 eligibility-trace covariance inflation and localized replay decay on unexpected outcomes or hazards. Under covariance updates on completed wakeups, we give worst-case failure bounds for pure state-novelty and pure post-hoc gates (Proposition 1) and separate i.i.d. slip denoising from deterministic bias ceilings (Proposition 2). Directional rank-1 inflation bounds epistemic-exceedance wakeups $N_{\text{epi}}(T)$ by $[d\log(1+T/(d\lambda))+ML\log(1+T/\lambda)]/\log(1+\tau_{\text{epi}}^2)$, which is $o(T)$ when $(d+ML)\log T=o(T)$, whereas isotropic resets force $\Omega(Md)$ orthogonal re-wakeups (Theorem 1); periodic stagnation caps remain $\Theta(T)$. Across 870 live-LM runs (123,872 calls) on qwen4-35b-a3b and qwen3.5-9b, HabitController on 10-seed MiniGrid (35B) cuts calls by 70.3% (trading 9.7 pp overall success vs. Always-LLM). It raises hidden pad-reversal success from 0.0% to 72.5% ($p_{\text{Holm}}=0.014$) over ThriftyDAgger-style, Epi+FailMem, and kNN Cache, and lowers P5 return calls from 42.5% (Dual-Global) to 15.0%. Under slow-thinking Crafter drift, it cuts LM wait by 59.9% and leads equal-rate baselines in mean post-drift achievements on 8-9/10 seeds ($p_{\text{Holm}}\ge0.211$).

---


### 128. [HighSchoolBench: Is Your Multimodal LLM Smarter Than a High Schooler?](https://arxiv.org/abs/2612.20086)

**<font color=#1a73e8>作者：</font>** Krishna Rani, Jennifer D'Souza  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> We introduce HighSchoolBench, a multimodal benchmark of 9,856 authentic multiple-choice and open-ended questions from 24 Grades 9--12 assessments and competitions across 11 subjects. It preserves required passages, equations, diagrams, charts, maps, and tables; 30.0\% are open-ended and 26.7\% require images. A reusable pipeline combines optical character recognition, source-specific preprocessing, large language model-based information extraction, and human validation. We evaluate 22 instruction-tuned and reasoning language and vision-language models in zero- and few-shot settings. Reasoning models lead on multiple-choice questions, but open-ended, image-based, and worked-solution tasks remain difficult, with inconsistent few-shot gains.

---


### 129. [Let the Request Read the Memory: Affordable Joint Computation for Implicit Memory Retrieval](https://arxiv.org/abs/2612.20088)

**<font color=#1a73e8>作者：</font>** Zitong Shi, Yixuan Tang, Anthony Kum Hoe Tung  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> LLM assistants retrieve a few lines from a growing conversation history for each reply, but the memory a request needs is often relevant through an implication rather than through shared content, so retrievers that rank by similarity miss it. On the data side, current benchmarks insert LLM-written cues into human chat, so a cue can be found by its style without reading the request. On the method side, retrievers that encode the request and each memory apart miss links that appear only when both are read together, while rerankers run a full LLM pass per memory. We build ImpliMem, 9.4K synthetic requests whose memories share one style and whose hard negatives are facts of the same kind, so the needed memory can only be found through the request. We also propose ImpliRead, which writes each memory once as the per-layer KV states of a frozen LLM and lets the request read them twice: a list read screens many memories in one pass, and a joint read asks whether each surviving candidate should change the reply, so joint reading is paid only for screened candidates. On 927 implicit test cases from LoCoMo-Plus and InMind, the reader answers 70.66% correctly with ImpliRead, against 44.34% with the strongest off-the-shelf model and 68.39% with Qwen3-Reranker-8B fine-tuned on ImpliMem, at 0.36x that reranker's latency and 0.10x its FLOPs, and ImpliRead is slightly more accurate on LoCoMo QA (70.58% vs. 70.25%).

---


### 130. [Xatu: Robust One-Turn Search and Two-Scale Adaptation for Best-of-Three Pokémon VGC](https://arxiv.org/abs/2612.20094)

**<font color=#1a73e8>作者：</font>** Xin Li  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Many competitive settings pit the same two players against each other repeatedly, both within a short match series and across rematches on an online ladder. We study how far a lightweight agent can go in Pokémon VGC, a simultaneous-move, stochastic, imperfect-information doubles game played in best-of-three (Bo3) sets, where existing strong agents train for hundreds of GPU-hours and treat every game independently. Our agent, Xatu, pairs a small policy cloned from human Bo3 games (1.4 GPU-hours on a single consumer GPU) with two lightweight laptop-CPU mechanisms: (1) a robust one-turn matrix-game search that anchors choices to the cloned prior while guarding against the opponent's worst plausible reply--carrying a formal safe-exploitation guarantee--and (2) two-scale adaptation that tracks opponent behavior and hidden parameters across both games of a set and repeated matches. In controlled multi-team evaluations, Xatu outperforms classical game-theoretic baselines (Pure Nash equilibrium and Restricted Nash Response) as well as ablations without cover or adaptation, and a domain-independent noisy matrix-game benchmark reproduces the same ranking outside Pokémon. On the public ranked ladder, our pre-registered 225-set runs on fresh accounts reached the top 1% of ranked accounts, with our final configuration winning 75.6% of its sets. Against six invited tournament experts up to a World Championships top-8 finisher, our frozen agent won 12 of 18 mirror sets and every three-set series.

---


### 131. [Samanvaya: Word-Grouping for Indian Languages](https://arxiv.org/abs/2612.20097)

**<font color=#1a73e8>作者：</font>** Karthika Nhayakkat, Shubhangi Agarwal, Chaitali Dangarikar 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> The same linguistic and semantic content can take very different surface forms across Indian languages, especially between isolating, fusional and agglutinative languages. A unit expressed as one space-separated word in one language may span several words in another, which makes cross-lingual representation and comparison inconsistent. Prior work on tokenizer unfairness has largely measured token-count disparities. We argue that fair comparison requires a more linguistically grounded unit. Building on the Samanvaya interlingua framework, we refine the concept of semantically cohesive word grouping, in which orthographic tokens that function together as a single linguistic unit are joined on the basis of syntactic dependency, grammatical function and semantic unity rather than surface adjacency. We present a refined word-group categorisation with detailed rules and examples, a linguistically grounded prompting framework for Indic word grouping developed with language experts for Hindi language. We also benchmark gemma4:31b-cloud on this task. On Hindi, the model achieves a precision of 0.93 and a recall of 0.90 over all groups, and 0.83 precision and 0.89 recall on multiword groups, suggesting that LLMs can produce high-quality word groupings that need only modest expert correction.

---


### 132. [ToothFairy-VQA: Ontology-Driven Visual Question Answering on 3D Maxillofacial CBCT](https://arxiv.org/abs/2612.20110)

**<font color=#1a73e8>作者：</font>** Kevin Marchesini, Nicola Morelli, Costantino Grana 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Medical vision-language models (Med-VLMs) have made substantial progress in visual question answering (VQA) on 2D images, yet extending these capabilities to 3D medical imaging remains challenging due to the scarcity and high cost of annotated volumetric data. In dentistry, existing CBCT vision-language research has primarily focused on radiology report generation, with poor results, while VQA, offering a more targeted and easier-to-evaluate approach, remains unexplored. To address this gap, we introduce ToothFairy-VQA, a dataset including 140,147 question-answer pairs from 622 maxillofacial CBCT scans, coming from ToothFairy4. In order to build the dataset, we define an ontology that unifies segmentation masks and radiology reports into patient knowledge graphs. These graphs enable clinicians to resolve inconsistencies between the two annotation sources and are then queried to generate reliable question-answer pairs. Given the challenges of evaluating heterogeneous VQA answers, we also introduce ToothFairy-Bench, which defines task-specific metrics for structured answers and a clinician-calibrated metric for free-text descriptions. Using this benchmark, we evaluate four open-weight 3D medical VLMs in zero-shot and fine-tuned settings, with blind controls assessing reliance on linguistic priors. Fine-tuning on ToothFairy-VQA substantially improves performance, demonstrating the dataset's utility for adapting existing models to dental CBCT. The code is publicly released at this https URL, and the dataset at this https URL.

---


### 133. [DxSkill: How Feedback Shapes Clinical Agents' Learning from Experience](https://arxiv.org/abs/2612.20113)

**<font color=#1a73e8>作者：</font>** Jiawei Xu, Yiming Xiong, Yining Wu 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Physicians continually refine their diagnostic reasoning by learning from patient encounters and feedback. Can language-model-based clinical agents similarly turn experience into reusable skills that improve future diagnoses? We introduce DxSkill, a framework in which agents diagnose patients, reflect on each encounter, and revise skills without changing model weights. On the MIMIC Clinical Decision Making (MIMIC-CDM) benchmark, we compare five feedback conditions, ranging from reflection on the encounter alone to clinical guidelines and personalized advice from a stronger model. For the Qwen student, reflection without correctness feedback reduces accuracy from 77.5% to 28.2%, whereas providing the correct diagnosis yields 86.9%. Personalized teacher advice reaches 89.1% while lowering simulated clinical costs relative to no skill learning. Further experiments show that skill organization and patient order affect learning, while the advantage of a stronger skill reviser narrows when the correct diagnosis is provided. Tracing skill revisions reveals how agents discard useful instructions or retain harmful rules. Targeted edits to these skills improve diagnosis or restore laboratory access in the skill libraries examined. These findings suggest that reusable agent skills can support learning across clinical encounters, but their value depends on the feedback received and how experience is translated into guidance for future patients. Our code is hosted at this https URL.

---


### 134. [The Problem Is the Problem: REDUCE to Easier Representations for LLM Reasoning](https://arxiv.org/abs/2612.20119)

**<font color=#1a73e8>作者：</font>** Adar Avsian, Larry Heck  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Mathematically equivalent problems need not be equally easy for language models to solve. Prior work demonstrates sensitivity to problem wording. We investigate whether restructuring the mathematics itself can improve solve probability while preserving valid answers. We introduce REDUCE, a pipeline for generating alternative mathematical representations with certified answer equivalence. Given a trusted formalization, the same language model used for solving proposes structural reformulations, which are certified in Lean, rendered into natural language, and checked through automated verification and blind human fidelity auditing. Representations are frozen before their solve outcomes are observed. Across two datasets and four models, REDUCE improves solve accuracy on covered, prospectively identified hard problems by 8.9 to 24.0 percentage points on NuminaMath-LEAN, with positive gains for three of four models on FormalMATH. These results show that mathematical restructuring can make problems easier for the same solver under explicit checks on task preservation.

---


### 135. [LokoKotha: Model, Not Culture, Shapes LLM-Generated Folk Narratives for Twelve Bangladeshi Communities](https://arxiv.org/abs/2612.20122)

**<font color=#1a73e8>作者：</font>** Adib Sakhawat, Fardeen Sadab, Md. Rowshon Jahid 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> When a large language model writes a folk tale for a particular community, does the community shape the story, or does the model? We test the hypothesis that current models flatten culture, each writing its own kind of story and attaching community names to it rather than rendering distinct cultural worlds. We introduce LokoKotha, a fully crossed corpus of 599 Bangla folk stories generated by five LLMs for twelve Bangladeshi communities and ten story types. Four annotators, two of them professors of folklore, rated every story on four dimensions (9,584 judgments, Krippendorff's $\alpha$ = 0.81-0.87). The best model averages 2.79 of 5. Model identity explains 24$\times$ more rating variance than the target community, and no community is consistently harder than another. Cultural differentiation is largely lexical and unrelated to judged authenticity; the model whose stories are easiest to attribute to their community is rated fourth of five. Community-specific substance is omitted rather than distorted, and none of the 100 stories for the two Christian-majority communities mentions Christianity. Once the model is held fixed, neither surface features nor sentence embeddings predict the ratings. Automatic measures of cultural differentiation would therefore rank these models wrongly, so culturally grounded generation needs expert evaluation.

---


### 136. [SceneVAU-Bench: Benchmarking Scene-Specific Video Anomaly Understanding](https://arxiv.org/abs/2612.20127)

**<font color=#1a73e8>作者：</font>** Furkan Mumcu, Lokman Bekit, Nghia T. Nguyen 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video Anomaly Detection (VAD) has gained significant attention with the emergence of Large Language Models (LLMs) and Multimodal Large Language Models (MLLMs), enabling increasingly sophisticated anomaly understanding. However, recent approaches predominantly focus on multi-scene benchmarks featuring recognizable anomaly categories, often overlooking the more challenging problem of detecting deviations from scene-specific normal behavior. Moreover, existing evaluations largely emphasize anomaly recognition and temporal detection, with limited attention to spatial localization, object tracking, and contextual understanding. To address these limitations, we introduce SceneVAU-Bench, a benchmark for scene-specific Video Anomaly Understanding (VAU). We enrich established single-scene VAD datasets with natural-language anomaly descriptions and evaluate twelve existing methods across multiple dimensions of anomaly understanding. Our results reveal significant limitations in current approaches, highlighting the gap between recognizing anomalous actions and accurately detecting, localizing, and explaining context-dependent anomalies.

---


### 137. [Sindhi-English Conversational Parallel Corpus for Low-Resource Neural Machine Translation](https://arxiv.org/abs/2612.20129)

**<font color=#1a73e8>作者：</font>** Ahmed Faraz, Wazir Ali  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Multilingual neural machine translation models such as NLLB-200 support Sindhi, but their training data are dominated by formal and web-crawled text, limiting their ability to translate conversational and dialogue-oriented Sindhi. To the best of our knowledge, no publicly available conversational Sindhi-English parallel corpus has been developed specifically for this setting. We address this gap by constructing a conversational Sindhi-English parallel corpus from 142 printed Sindhi books, comprising novels and short stories. The corpus construction pipeline combines image preprocessing, Tesseract-based OCR, rule-based dialogue filtering, and large language model (LLM)-assisted correction, translation, and contextual labelling. The resulting corpus contains 35{,}411 sentence pairs distributed across ten context categories. We further adapt the 1.3B-parameter NLLB-200 model using low-rank adaptation (LoRA) on a single NVIDIA T4 GPU. Before training, we perform Unicode normalization to correct visually confusable characters and rebalance the training data across context categories. On a held-out conversational test set, the adapted model achieves a SacreBLEU score of 53.90, compared with 26.74 for the unadapted NLLB-200 model, representing an absolute improvement of 27.16 BLEU points. Qualitative analysis further shows that adaptation reduces the generation of hallucinated and archaic English observed for idiomatic Sindhi inputs. We release the corpus and adapted model weights and discuss the limitations of the proposed resource and approach.

---


### 138. [Probe-Guided Reinforcement Learning for Vision-Language Models](https://arxiv.org/abs/2612.20130)

**<font color=#1a73e8>作者：</font>** Sathwik Reddy, Arihant Rastogi, Hari Aakash K 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-language models (VLMs) frequently hallucinate, generating objects, attributes, and relations that are not grounded in the input image. Although reinforcement learning (RL) has emerged as a promising mitigation strategy, existing methods rely on costly external reward signals, such as LLM judges, object detectors, or human annotations, that typically only score responses globally. In this work, we introduce SPIRO (Self-Probe Internal Reward Optimisation), a novel framework that trains lightweight probes on a frozen model's activations and uses them as token-span rewards for RL fine-tuning via Group Relative Policy Optimization (GRPO). On average across five VLMs from three model families, we show that SPIRO is highly effective and generalizable, where it reduces hallucinations by 37.14% on MSCOCO. Furthermore, it demonstrates strong cross-dataset generalization, achieving an average hallucination reduction of 32.23% on out-of-distribution images from DOCCI. We also show that probes trained on MSCOCO transfer seamlessly as reward models when RL fine-tuning on DOCCI and Open Images, yielding a 42.59% and 41.14% reduction in hallucinations respectively. Notably, SPIRO achieves these results using only 1,200 images and 300 training steps, offering a highly data and compute-efficient framework that outperforms existing mitigation techniques. Beyond image captioning, SPIRO extends to visual question-answering tasks, significantly improving the reliability of object existence predictions and multimodal reasoning. To our knowledge, SPIRO is the first framework to repurpose interpretability probes as intrinsic RL rewards, establishing a highly efficient new paradigm for grounding large vision-language models.

---


### 139. [ScaleShift: Shifting Block Scales to Accelerate Decode Attention on NVFP4 KV Caches](https://arxiv.org/abs/2612.20134)

**<font color=#1a73e8>作者：</font>** Bosung An, Donghwee Son, Jae-Joon Kim  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Attention during large language model (LLM) decoding reads the entire KV cache at every step, limiting long-context serving performance. On datacenter Blackwell GPUs, serving engines now use 4-bit NVFP4 KV caches to reduce HBM footprint and traffic. Yet we find that decode attention with these caches is no longer memory-bound and fails to fully utilize the available bandwidth. Our analysis of the trtllm-gen decode attention kernel used by serving engines reveals that faster KV cache reads expose two bottlenecks on the streaming multiprocessors: dequantization and softmax. Dequantization requires every key and value to pass through registers before reaching the Tensor Cores. Softmax maintains a running maximum, requiring cross-warp reductions and repeated rescaling of the intermediate output and running sum. We present ScaleShift, which restructures attention computation to address both bottlenecks. To eliminate this register-mediated dequantization path, ScaleShift feeds raw FP4 keys and values directly into mixed-precision MMAs and applies block scales to per-block partial results and attention probabilities rather than individual key and value elements. To eliminate running-maximum updates, it uses a fixed maximum and prevents exponential overflow with a power-of-two scale that adjusts the representable range. On B200, ScaleShift accelerates decode attention by up to 1.50x over trtllm-gen using the same NVFP4 format, achieving up to 93% of peak memory bandwidth. We integrate ScaleShift into vLLM and evaluate it on three models. It accelerates decoding steps by up to 1.23x and improves end-to-end throughput by 1.15x on a decode-heavy workload, with accuracy comparable to trtllm-gen on reasoning and long-context benchmarks. The code is available at this https URL.

---


### 140. [Look Before You Answer: Active Evidence Seeking for Multi-Video, Multi-Stream Reasoning](https://arxiv.org/abs/2612.20142)

**<font color=#1a73e8>作者：</font>** Yuanhao Zou, Benjamin Planche, Zhongpai Gao 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multimodal large language models (MLLMs) have made rapid progress in video semantic understanding, yet real-world scenes are often recorded as multiple videos, each with multiple streams from different cameras and sensors (e.g., RGB, thermal and depth), and only a few frames carry the evidence that a question requires. A model must therefore actively seek the evidence by choosing which video, stream and moment to look at. To evaluate this ability, we build HayStream, a benchmark of 974 questions in four tasks, each asked over a haystack of 100 to 1,000 frames in which the evidence can lie in any stream with look-alike scenes; we evaluate both answer accuracy and evidence recall. We further propose Evi-Seeker, an agent that skims thumbnails of every stream, plans which evidence to look for, calls a tool to inspect one stream at full resolution, and verifies each observation, correcting its search until it has enough evidence to answer. It is trained with reinforcement learning under evidence rewards, which reward a correct answer in proportion to the evidence found. On HayStream, Evi-Seeker raises the joint score of answer accuracy and evidence recall over its baselines by 20.2% to 45.6% at haystack size 1,000 and performs comparably to proprietary MLLMs; on external cross-video benchmarks, it outperforms the previous state of the art.

---


### 141. [Pose Is Not All You Need: Task-Adaptive Perception Routing and Conformal Distillation for Animal Behavior](https://arxiv.org/abs/2612.20160)

**<font color=#1a73e8>作者：</font>** Chen Yang  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Computational ethology has converged on a default workflow: annotate keypoints, train a pose estimator, and infer behavior from coordinates. As vision-language models (VLMs) automate keypoint drafting and video reasoning, a foundational question comes into focus: when should we estimate pose at all, and when do sparse coordinates discard the biological signal? We develop an information-theoretic and V-information framework--the Q1-Q4 Representation-Task Phase Diagram--implemented in Annolid via dual-system routing, offline distillation, and Mondrian conformal calibration. Across four public benchmarks (44+ animals, >560,000 frames: Sturman OFT, CalMS21, coat-identical maDLC Tri-Mouse, and MARS), we establish four enduring findings: (i) sparse landmarks incur arena and morphological bottlenecks, yielding cross-camera collapse (69.7% to 63.4%), non-significant grooming bout correlation (r=0.30), and chance implant detection (45.0% vs. 100.0% zero-shot VLM); (ii) real Cutie segmentation rescues +35.1 pp human-GT F1 on mouse083 and achieves 100.0% zero-reset identity on coat-identical Tri-Mouse (luminance Re-ID: 28.7%); (iii) distilling recall-gated VLM labels with +20% active review beats 100/100 random draws (p_MC < 0.01) and matches 100%-human pose across four classifiers at >170-300x lower 100-hour cost; and (iv) Mondrian calibration on thinking_tokens achieves 90.6%-95.5% coverage (352 windows) without logits while documenting five negative results.

---


### 142. [Intelligent Dialog Agent Modeling in Human-Centered Artificial Intelligence Applications](https://arxiv.org/abs/2612.20172)

**<font color=#1a73e8>作者：</font>** Roland Oruche  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Dialog systems have been integral in which ways humans and AI models can interact across multiple domains such as healthcare, customer service, and education. With the recent advancements in deep learning and pre-trained language models (PLMs), dialog systems have shown impressive performance in various downstream natural language processing tasks for the purposes of providing confidence in human decision making in real-world applications. Despite the recent success, traditional dialog systems are challenged in two ways: (a) dialog systems that are trained/pre-trained autonomously -- which does not require human involvement -- can lead to training inefficiencies, lack of human alignment, and lack of feedback loops; (b) fully autonomous systems that lack prediction justifications can be harmful if humans blindly follow the prediction outcomes.

---


### 143. [Fine-Tuning Orpheus-3B for Tajik Speech Synthesis](https://arxiv.org/abs/2612.20173)

**<font color=#1a73e8>作者：</font>** Tohir Saidzoda, Madina Abdusalomzoda, Akhrorkhon Ikromov 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> We present Orpheus-Tajik-TTS, a Tajik text-to-speech model obtained by fully fine-tuning Orpheus-3B, an open speech model that combines a Llama-3 language model with the SNAC audio codec. The model is trained on 5.79 hours of read speech from one Tajik narrator, following the new-language recipe of the Orpheus authors. We describe a sweep of 28 training runs covering repeated single-epoch continuation, a second voice, and joint training on several voices. Intelligibility is measured by synthesising text and transcribing it with a Tajik Whisper model. On training sentences of the narrator, the released checkpoint reaches 15.91% word error rate (WER) and 6.99% character error rate; on held-out sentences of the FLEURS Tajik test set it reaches 62.53% WER, against 11.10% for the real recordings. In a small test of joint training on several voices, starting from the single-voice model gave a lower error rate in the first run than starting from the base model, and a check of the training data found clips whose speaking rate indicates that the transcript does not match the audio. The model is released under the Apache-2.0 licence with gated access.

---


### 144. [Shaping Gradient Feedback through Parameter Interventions for Language Model Pretraining](https://arxiv.org/abs/2612.20176)

**<font color=#1a73e8>作者：</font>** Hanzhen Zhao, Anji Liu, Pan Zhou 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Language model pretraining requires learning predictive relationships beyond those already represented by the current parameters. We study how parameter geometry affects the corrective signals returned by subsequent batches. We introduce LIFT, an adaptive parameter intervention that couples spectral redistribution with bounded radial compensation after a base optimizer step. In a streaming model with two independently trained matrices and correlated inputs, we show that small interventions strengthen the next gradient's corrective projection per unit remaining error when covariance interference is controlled. This gain leads to a larger fractional error reduction after a joint SGD step on the next batch. Our analysis retains the change in the residual and the variability of the batch gradient. Moreover, it permits different recovery errors across responses. An initially zero response can benefit from the next update even when the intervention leaves its current prediction unchanged. We also establish immediate prediction benefits and compare finite sample test risk under a stable fitting map. In six C4 pretraining comparisons, LIFT lowers training and validation loss with Muon as the common base optimizer. The models include five dense configurations from 130M to 1.3B parameters and a MoE with 3.65B total and 1.10B active parameters per token.

---


### 145. [One Learning Rate, Many Positional Steps: Position-Aware RoPE Preconditioning](https://arxiv.org/abs/2612.20186)

**<font color=#1a73e8>作者：</font>** Hanzhen Zhao, Zhisheng Tao, Zhaochen Yu 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Rotary positional embeddings (RoPE) assign different frequencies to two-dimensional query/key pairs, yet standard optimizers ignore this structure. We identify a potential RoPE-induced learning-rate mismatch: the same parameter-space turn can induce different positional steps across pairs, with sensitive pairs potentially limiting the stable global learning rate. We derive an analytic sensitivity for each pair and show that the same frequency-dependent structure appears in a RoPE-specific component of the local generalized Gauss--Newton geometry. Based on this, we propose Position-Aware Preconditioning (PA), which preserves the scale-changing part of a base-optimizer update and recalibrates only its turning part using RoPE information. PA requires no extra forward/backward pass or per-parameter optimizer state and retains first-order convergence guarantees for its gradient specialization. On C4 pretraining with 130M- and 350M-parameter LLaMA-style models, PA improves AdamW and Muon, reaching baseline training-loss levels with 13--27\% fewer optimizer updates.

---


### 146. [Algebraic Decomposition of the Fisher Matrix: Where Kronecker Approximations Lose Information](https://arxiv.org/abs/2612.20195)

**<font color=#1a73e8>作者：</font>** Bao Lugherini, Mahdi S. Hosseini  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> The Fisher information matrix measures how sensitive a model's predictive distribution is to parameter changes and provides curvature information for second-order methods. Kronecker approximations make its use tractable but often miss much of its structure in modern architectures, where the role of interactions between positions sharing weights remains poorly understood. Using the rearrangement operator, which transforms a Kronecker product into a rank-one matrix, we derive an exact four-term decomposition of layer-wise Fisher blocks that separates products of averaged activation and gradient second moments from their covariance, within and across positions such as tokens or spatial locations. We analyze 180 training runs across six vision architectures, five optimizers, and two datasets, alongside checkpoints of two language models. In vision networks trained on CIFAR-10 with AdamW, cross-position terms have median signed Frobenius shares of 62%-94% across architectures with shared weights. Cross-position mean products dominate in convolutions, while cross-position covariance dominates in attention input projections. These patterns are largely consistent across optimizers and datasets but evolve differently during training. Yet, the dominant Fisher terms need not dominate curvature along the damped natural gradient step. These findings suggest that Fisher approximations should reflect each layer's structure and be evaluated for their intended use.

---


### 147. [On Measuring Alignment and Pluralism in Large Language Models](https://arxiv.org/abs/2612.20197)

**<font color=#1a73e8>作者：</font>** Uma Gayatri Kothuri, Hemant Tilwani, Deepa Tilwani 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) often produce similar responses to the same prompt. However, this similarity may reflect shared understanding, or it may result from repeated memorized patterns. We study this distinction through pluralistic alignment: the ability of models to provide different but equally appropriate responses that preserve the intent of a prompt. We introduce three complementary metrics: Purity, which measures semantic agreement across models; Discoverable Memorization Score (DMS), which measures how much of a response is reproduced when its prefix is provided; and ParaScore, which measures meaning preservation under paraphrase. We evaluate several LLM families on the IMHI and ValuePrism (PRISM) datasets. Our analysis reveals distinct patterns of response agreement, reference proximity, and continuation overlap across models and prompting conditions. These diagnostics may inform future model-selection studies, although their usefulness for ensembling remains to be validated.

---


### 148. [Fixing the Errors That Flip Answers: Output-Weighted Low-Rank Correction for Quantized Vision-Language Models](https://arxiv.org/abs/2612.20204)

**<font color=#1a73e8>作者：</font>** Jihyung Ko, Sanghyun Jo, Kyungsu Kim  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A small low-rank correction added to a low-bit vision-language model (VLM) can repair only part of its quantization error. We ask which error directions such a limited correction budget should repair to preserve the answers of the full-precision (FP16) teacher. Starting from the observation that flips concentrate where the teacher's answer margin is small, so that small output changes decide them, we weight the low-rank reconstruction of the quantization residual by input-activation statistics and by the second moment of an output gradient that measures how strongly each output direction moves the answer; we call this output-weighted quantization error reconstruction OQER. With the same correction storage (rank 64, +0.4 bits/weight) on a 3-bit LLaVA-1.5-7B, it removes 57.5% (POPE) and 33.1% (MME) of the teacher disagreements, against 34.3% and 16.6% for activation-weighted reconstruction, and at rank 32, half the extra storage, it still exceeds activation-weighted rank 64. The gain holds on top of the MBQ and QIG quantizers, on LLaVA-1.5-13B and Qwen2.5-VL-7B. In the tested settings, retaining the structure and alignment of the output weighting improves fidelity, and several output gradients are effective. Code will be released upon publication.

---


### 149. [Where Does AI Fit? Integrating Generative AI into Academic Work](https://arxiv.org/abs/2612.20210)

**<font color=#1a73e8>作者：</font>** Ziyang Xu  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Generative AI (GAI) is becoming embedded in academic work, supporting information seeking, writing, coding, and teaching. Recent studies document growing GAI use in research, but less is known about how people fit these tools into existing academic practices and decide when to rely on them. This study draws on semi-structured interviews with 17 faculty members, graduate students, academic staff, and librarians across disciplines. Participants used GAI alongside scholarly databases, search engines, reference-management tools, and other people. They checked sources and assessed task fit, although time constraints and gaps in expertise limited verification. They restricted AI involvement when it offered limited value, required substantial correction, or conflicted with their judgement, writing voice, or responsibility for the work. The findings show how participants position AI within existing information practices, assess its outputs, and set boundaries around its use. The paper concludes with design implications for academic AI tools.

---


### 150. [EgoShift: Bounding the Action-Only Shortcut in Egocentric Spatial Updating for Vision-Language Models](https://arxiv.org/abs/2612.20218)

**<font color=#1a73e8>作者：</font>** Faisal Ahmed, John Quarles, Kevin Desai  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Robots and augmented-reality systems must track objects as their cameras move. A model may name an object correctly yet place it in the wrong direction after the camera turns. Recent benchmarks test this ability. They report one pooled accuracy per model, and guard against guessing with balanced answers, human references and text-only controls. By that measure the strongest models look close to solving the task. We show that a pooled score hides a failure those guards do not catch. These benchmarks ask where an object will be after a stated camera turn, and that turn alone rules out some answers. A model can therefore score well from the turn and never use the image. We call this an action-only shortcut. We present EgoShift, a benchmark of 12,786 questions in simulated indoor scenes. A model must match an object across two views, say where it lies after a stated turn, and judge whether it is visible, out of view, or hidden. Our main contribution is a test for the shortcut. The camera geometry determines which answers each turn can produce. We compute the highest score the shortcut can reach, then build every turn to sit exactly there. The test catches what the usual guards miss. An earlier version of our data looked balanced, yet a system that saw only the stated turn scored 72.3%. Across 36 systems, accuracy does not fall as the turn grows larger. At $90^\circ$ and $180^\circ$ no frontier configuration scores above 50%, and most give the same answer they give with no image. Trained annotators score far higher. A benchmark whose questions state an action should report accuracy per action. A pooled number reports progress that has not happened. The benchmark, model responses and audit code are public at this https URL.

---


> [!TIP]
> 当前位于：**101-150**（第 3/10 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | **101-150** | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-486](./part-10.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
