# 🧠 大模型相关研究 | 2026年12月25日

> 本类共 **221** 篇论文：已确认 **208** 篇，待复核 **13** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**151-200**（第 4/5 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | **151-200** | [201-221](./part-05.md)

---

### 151. [StreamRender-H3: Interactive Coding Worlds with Real-time Streaming Diffusion Render](https://arxiv.org/abs/2612.39090)

**<font color=#1a73e8>作者：</font>** Yanzuo Lu, Tian Ye, Yitong Li 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Interactive worlds must maintain deterministic state transitions under user input while synthesizing coherent, photorealistic video in real time. Purely neural world models offer flexible visual appearance, while struggling with exact geometry, physics, and persistent map consistency over long play sessions. Conventional game engines enforce executable rules and reliable state, though visual fidelity still relies on bespoke 3D assets and shaders. We present StreamRender-H3, a real-time interactive rendering framework that decouples world simulation from visual synthesis across a flat semantic map interface. A code game engine maintains maps, physics, collisions, and camera poses, sending semantic maps for every frame to a streaming video diffusion renderer fine-tuned from MiniMax-H3 Ref2VA. Visual appearance is controlled independently through a single opening reference image and a structured text prompt held fixed throughout the session. For real-time streaming generation, the renderer denoises each chunk bidirectionally inside a sliding window containing a persistent sink and recent history. We pre-train the model with teacher forcing, Resampling Forcing, and three-branch guidance fitting over text and semantic inputs, then apply streaming distribution matching distillation (DMD) with short-span native bidirectional critics so the deployed generator produces each chunk in two denoising steps. To remove decoding bottlenecks, we build Fast Causal H3 VAE through an automated coding-agent loop and kernel optimization, decoding two latent frames at 720p in 23.8ms on one NVIDIA GB200 GPU, a 13.7x speedup over the released decoder at 33.04dB PSNR. Served on Sol-Engine across eight GB200 GPUs with static-context KV caching, AdaLN projection caching, and Blackwell-tuned FlashAttention-4, the two-step diffusion renderer reaches 218ms per streaming step, achieving a 3.67x speedup over the...

---


### 152. [Learning at the Frontier: Targeted Reinforcement Learning for Deep Research Agents](https://arxiv.org/abs/2612.39101)

**<font color=#1a73e8>作者：</font>** Can Wang, Haoran Chen, Yicheng Liu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> A deep research agent receives an open-ended task, that is, the pairing of a query and a rubric, retrieves multi-source evidence, and writes a long answer that can be checked. Training commonly uses the rubric-item pass rate as the trajectory reward. After the dataset is fixed, once a task is mastered, the scores of trajectories on that task pack together, and the relative update in the group becomes weak. Existing methods mostly rewrite only the rubric items while keeping the original query, to recover discrimination, and they therefore easily turn facts that the query does not state into new scoring conditions. After a task is mastered, this paper rewrites the whole task with unused items from the trajectories: the new facts are taken from evidence that has already been retrieved, that the query and the rubric have not yet used, and that is logically connected to the old requirements, and the query and the rubric items are then rewritten together. On Qwen3-8B, the pipeline improves all six datasets over supervised fine-tuning, and reaches the current best among same-size deep research agents on a wide range of datasets, with more stable training than rewriting only the rubric items.

---


### 153. [Multilingual LLM Judges Reward Agreement with the Prompt's Language](https://arxiv.org/abs/2612.39126)

**<font color=#1a73e8>作者：</font>** Hyunjung Byun, Minkyoung Kim, Yoonhyuk Choi 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> LLM judges label preference data and rank models across languages, and may favor English. Earlier comparisons often let language vary with correctness or content, so they cannot tell English preference from prompt agreement. We separate the two with content-matched responses and a prompt-only intervention in 22 judge configurations and 23 language subsets. Translating only the prompt into English, with both responses fixed, raises selection of a fully English response from 1.5-3.9% to 71.0-76.4% in five judges. The choice follows the prompt's language. The reversal replicates on further benchmarks, dedicated judge and reward models, and Chatbot Arena, where the intervention lowers three judges' agreement with original-prompt human votes on mixed-language pairs from 0.70-0.79 to chance. The prompt's language acts as a tie-breaker. It decides content-matched comparisons, where a response with 40% English sentences wins a median 1.7% of order-consistent comparisons, partly through a mixing penalty, and on voter ties it favors the prompt-language response in 63-79%. An English prompt also raises accuracy by 6-13 points in four judges when the better response contains English. Judge-labeled preference data can therefore reward answering in the prompt's language over answering better, and our released protocol measures this criterion apart from quality.

---


### 154. [ufakzeka-2: Building and Evaluating a 1.5B-Parameter Turkish-First Language Model](https://arxiv.org/abs/2612.39131)

**<font color=#1a73e8>作者：</font>** Sait Furkan Teke  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> ufakzeka-2 is an open Turkish-first language model of 1.51 billion parameters built from Qwen3.5-2B-Base. We rebuilt its vocabulary with 20,000 Turkish merges (1.652 tokens per Turkish word against 2.315), continued pretraining on 35B tokens, about 70 percent of them Turkish, and post-trained it for Turkish chat, tool calling, answering from a given text, spoken replies and maths, keeping seven stages as weight blends chosen by paired tests and ending with a self-contrast preference pass against copying in follow-up turns. Against the unpruned Qwen3.5-2B instruct model in the same harness it is higher on TurkishMMLU (50.6 against 41.9), Turkish grade-school maths (61.2 against 42.1) and grounded answering in its trained format (XQuAD-tr F1 63.9 against 38.7), calls a tool on 1 of 150 requests that no offered tool fits (reference 44.0 percent), and is lower on English, code (HumanEval+ 29.3 against 50.6) and English IFEval, missing all four of its targets there; two 4B models are ahead on 16 of 24 and 15 of 20 rows. It also misses its targets on strict tool-call accuracy (54.0 against 60) and, with a one-message prompt that does not use its trained system text, on wrongly refused answerable questions (10.3 against at most 10), and the final pass reduced but did not remove copying on follow-up requests, where the model copied its previous reply on 132 of 218 such requests before the pass and on 48 after it. The 4-bit GGUF file (Q4_K_M) keeps 98.75 percent of the full-precision model's total score and meets our release rules, but misses one line of a long-document check by one item. Neither 3-bit file (Q3_K_M) passed the rules, and we release the one made with quantisation-aware distillation (96.47 percent) as a stated exception. Weights are released under Apache-2.0.

---


### 155. [Lossy Calibration Archives for Exact Model Repair](https://arxiv.org/abs/2612.39137)

**<font color=#1a73e8>作者：</font>** Priyank Jayraj, Taresh Bansal, Shubham Sharma 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Low-bit language models use calibration text to choose each weight from a small set of allowed values. When a calibration record is removed, those choices may need to change. Rebuilding from text costs computation, while caching exact internal features costs storage. We show that a lossy feature archive can still recover the exact weight choices. It stores bounds rather than exact values and accepts a choice only when every value within those bounds gives the same answer. If a choice is unresolved, the service can recompute features from retained records. For a fixed feature extractor, we prove that every repair that passes verification and commits matches fresh reconstruction in both weight codes and reusable state. Complete DistilGPT2 and GPT2 repairs recover 42.47 and 84.93 million weight values. Three of four settings passed all prediction-quality checks. Compressed states use 7.01-7.86% less storage than optimized lossless caches. On one DistilGPT2 target that passed the quality checks, six paired timing blocks show 33.7% less repair time than reconstruction from stored tokens. The compressed archive lies between the smaller token archive and the faster lossless cache.

---


### 156. [Drift-Proof RAG: Contrastive Hypothesis and Debate for Robust Rare Disease Diagnosis](https://arxiv.org/abs/2612.39138)

**<font color=#1a73e8>作者：</font>** Qi Yang, Hao Wang, Maolin Liu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Retrieval-Augmented Generation (RAG) is increasingly used in medical Large Language Models, but its reliability degrades for rare disease diagnosis due to a phenomenon we characterize as Retrieval-Induced Reasoning Drift: standard retrievers, biased by the disproportionate representation of common diseases in medical corpora, tend to surface semantically relevant but diagnostically generic evidence, overshadowing the subtle cues needed for long-tail diagnosis. Building on the insight that causal structure can improve retrieval filtering, we instantiate this principle specifically for the differential-diagnosis setting, where the goal is not merely causal filtering but actively surfacing evidence that discriminates a rare condition from its common mimics. We propose Drift-Proof RAG,

---


### 157. [LLM Squid Game: A Factorial Benchmark for Measuring Functional Self-Preservation Drive in Large Language Models](https://arxiv.org/abs/2612.39139)

**<font color=#1a73e8>作者：</font>** Juhyeon Park, Seungpil Lee, Sundong Kim  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> We define a large language model's Functional Self-Preservation Drive (FSPD) as a pattern of convergence across behavioral, self-report, and decision-time cognitive-load measurements, and introduce a benchmark for measuring it. To locate where a survival motive enters the model's reasoning process, we trace this pattern in a multilayer benchmark that separates stimulus, processing, and decision. Across several recent LLMs, FSPD cannot be reduced to a single-channel score: under threat framing, the models divide into three qualitatively different operating modes in the cognitive channel. This finding suggests that a self-preservation drive need not follow one fixed path and may appear differently across channels. Future self-preservation benchmarks should therefore measure this construct through convergence across channels rather than through a single behavioral score. The live Arena is available at this https URL.

---


### 158. [Investigating Shared Safety Representations Across Languages and Modalities via Mechanistic Interpretability](https://arxiv.org/abs/2612.39152)

**<font color=#1a73e8>作者：</font>** Abdulhady Abas Abdulla, Fatemeh Daneshfar, Mourad Oussalah 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Preference alignment techniques enhance language model safety, yet the internal representational mechanics governing zero-shot cross-lingual and cross-modal safety transfer remain poorly understood. In this work, we investigate whether preference alignment executed on high-resource English text produces a shared safety representation in multimodal models, an internal subspace that transfers across languages and speech modalities without explicit multilingual safety supervision (though exploiting partial cross-lingual alignment from multilingual pre-training). We study two architecturally distinct multimodal architectures (SeamlessM4T-v2 2.3B and Qwen2-Audio 7B), first localizing this shared subspace in a standard Direct Preference Optimization (DPO) aligned model before employing a topology-regularized variant (TUR-DPO) to stabilize these representations for mechanistic analysis. Using activation patching, Sparse Autoencoder (SAE) feature dictionaries, and cross-modal linear probing, we observe that refusal-associated representations localize predominantly within intermediate decoder layers (Layers 16-22). Bidirectional interventions (full subspace ablation and steering, validated against Activation Addition and DAS baselines) provide empirical evidence supporting the hypothesis that this subspace strongly modulates zero-shot refusal behavior across English, Central Kurdish, Arabic, and Kurdish speech under targeted causal interventions, while largely preserving general model capability.

---


### 159. [In-gram: In-Context N-gram Memory for Hybrid Language Models with Fewer Attention Layers](https://arxiv.org/abs/2612.39155)

**<font color=#1a73e8>作者：</font>** Keston Aquino-Michaels  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Recent open hybrid language models mix linear-attention and softmax-attention layers at ratios up to 7:1, and the softmax-attention cache grows with the context. One role of softmax attention is to recall earlier text verbatim. In software-agent trajectories, copying what followed the longest earlier match predicts 78.8% of next tokens. We introduce In-Context N-gram Memory (In-gram), in which each occurrence of an N-gram writes a note into a slot addressed by the N-gram's hash, and later occurrences read that slot at a constant cost per token. At equal training steps on 16k-token agentic contexts, In-gram lets a hybrid reach lower loss with fewer softmax-attention layers than a 3:1 hybrid without it. After 164M training tokens, an In-gram model with no softmax-attention layers is 0.102 nats per token below a parameter-matched 3:1 hybrid. With eight times more training (1.31B tokens), a 7:1 hybrid with In-gram is 0.06 nats below both a 3:1 and a 7:1 hybrid without it. In-gram's state in our models is 2.8 times smaller than the cache of a single softmax-attention layer after 16k tokens of a session, and 6.0 times smaller after 131k.

---


### 160. [Re3D: Towards Agentic Spatial Reasoning via Recursive 3D-Guided Evolution from Videos](https://arxiv.org/abs/2612.39166)

**<font color=#1a73e8>作者：</font>** Junlin He, Zikang Wang, Delin Zhao 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Spatial reasoning is an important problem for world modeling and embodied AI. Despite recent progress, most existing approaches operate on a fixed set of sampled frames, lacking in-depth exploration of the relevant 3D space in videos for reliable reasoning. To alleviate this problem, we introduce Re3D, a training-free agent system for spatial reasoning via Recursive 3D-guided evolution, which alternates between measuring on a 3D map and updating this map with newly selected frames. Specifically, Re3D comprises three core agents. First, a Perceiver agent leverages tools to parse clues from the current frames and measures the current 3D map to identify missing clues. Second, a Reconstructor agent explores new frames relevant to the missing clues and uses them to update the 3D map with complementary evidence. The two agents repeat this cycle to refine the map from coarse to fine. Finally, a Reasoner agent receives the clues verified by an Evidence Gate to achieve robust spatial reasoning. Without any training, Re3D achieves state-of-the-art results on four spatial reasoning benchmarks, surpassing spatial MLLMs, agents, and even several closed-source models. For example, Re3D reaches 73.9 on VSI-Bench, surpassing Cambrian-S (67.5) and GPT-5.4 (55.5). It also reaches 46.3 on STI-Bench, 45.9 on UCS-Bench, and 49.1 on OVO-S-Bench, the best among open-weight approaches.

---


### 161. [Taming the Wild Evolution: Aligning Multi-Modal Temporal Knowledge Graphs](https://arxiv.org/abs/2612.39186)

**<font color=#1a73e8>作者：</font>** Runhao Zhao, Weixin Zeng, Ziqian Wang 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Multi-modal temporal knowledge graphs (MTKGs) store multi-modal knowledge that evolves over time. MTKGs from different sources are often incomplete, making entity alignment essential for integrating distributed knowledge. However, existing alignment methods assume that the attributes of an entity are static or observed at the same time, whereas in MTKGs the multi-modal information of an entity (e.g., images, text, audio, and video) is recorded at different times and differs between sources. We investigate multi-modal temporal knowledge graph alignment (MTKGA), which aims to discover equivalent entities by reasoning over time-indexed multi-modal evidence streams. The core challenge is temporal evidence evolution. Because observations emerge, change, or disappear at different times in different MTKGs, the evidence of two equivalent entities is often not directly comparable and not equally reliable, so it is unclear when entities should be compared and which evidence should be trusted. To address this, we propose EvoWildAlign, which reserves in-depth reasoning for the entities that need it. Through conditional projection space construction, it first projects time-indexed multi-modal evidence into a comparable evolution hypergraph. Then, through uncertainty-driven selective decision, it estimates the alignment entropy of each modality layer, invokes cross-modal reasoning with a large language model (LLM) only for uncertain entities, and refines the alignments with temporal-structural evidence. This strategy handles missing modalities and temporal asynchrony while sparing most entities from LLM calls. We construct two benchmarks spanning four modalities with temporally evolving evidence and compare EvoWildAlign with 37 baselines on three benchmarks. EvoWildAlign achieves the best Hits@1 on all benchmarks, with up to 33.3% relative improvement over the strongest baseline on MTKGA.

---


### 162. [How Many Lives Does Your Cat Have? On the Objective Evaluation of Cross-Lingual Knowledge Collapse in LLMs](https://arxiv.org/abs/2612.39187)

**<font color=#1a73e8>作者：</font>** Katharina Sommer, Fabian Karl, Florian Matthes  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Cross-lingual consistency is widely treated as a desirable property in large language models (LLMs), yet many answers objectively differ across languages (e.g., proverbially, a cat has nine lives in English but seven in German). Evaluating models solely for language-invariant answers therefore risks penalizing or overwriting local knowledge with dominant defaults. Unlike benchmarks expecting translated answers or probing country-cued customs, we introduce a native-speaker-validated benchmark of objectively divergent facts pairing English with German, French, Hindi, and Turkish. We evaluate 14 LLMs by asking identical questions in English and each non-English language, either uncued or with explicit language or country cues (e.g., "in German", "in the US"). Uncued responses collapse in opposite directions. On facts bound to one language, accuracy drops from 87.0% in English to 55.9% in non-English prompts, while wrong-culture answers rise 6.8x (2.9% to 19.6%). Conversely, on pluricentric standards varying across countries, uncued English reflects international defaults, matching our US reference at 44.3% versus 75.7% in non-English prompts. Explicit US cues largely resolve this pluricentric ambiguity, yet explicit language cues still leave 8.9% English answers on language-bound prompts. Finally, larger models close the accuracy gap, yet English collapse grows to 62.5% of remaining errors across providers.

---


### 163. [ConWise-FT: Fine-Tuning and Blending the Image Projector for Few-Shot Biomedical VLM Adaptation](https://arxiv.org/abs/2612.39196)

**<font color=#1a73e8>作者：</font>** Alper Bahcekapili, Emre Akbas  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recent methods for few-shot adaptation of biomedical vision-language models (VLMs) add prompts, prototype learners or adapters to the model. These additions complicate training and, in some methods, inference as well, often unnecessarily. We propose ConWise-FT, a new few-shot adaptation method that fine-tunes only the image projection layer of BiomedCLIP and adds no new parameters. It keeps the image encoder and the full text pipeline frozen and updates the image projection layer with a cross-entropy loss and a supervised contrastive term. Selecting hyperparameters on just a few validation examples is unreliable, and some few-shot methods avoid validation altogether. Since training is lightweight (fine-tuning only one layer, the projector, on cached features), ConWise-FT instead trains projectors for all configurations of a fixed hyperparameter grid in one batched run. Then, it blends each trained projector back towards the pre-trained weights with a mixing weight chosen on validation, and averages the blends into a single projector. Once the features are cached, the whole procedure takes a median of under two minutes on one GPU. The VLM's inference path is kept intact, so inference costs the same as zero-shot BiomedCLIP. On the 11-dataset BiomedCoOp benchmark and among methods that keep BiomedCLIP's inference path, including BiomedCoOp, CLIP-SVD and ProLIP, ConWise-FT has the highest average accuracy at every shot count when compared on the same datasets (67.70% on average over 1 to 16 shots, against 64.17% for BiomedCoOp). It also has the highest average accuracy on unseen target datasets (domain generalization) among the compared methods, and a higher base-to-novel harmonic mean than BiomedCoOp at some cost in novel-class accuracy. Code is publicly available at this https URL

---


### 164. [Approval Is Not Discovery: When Can a Model of the Scientist Steer a Discovery Agent?](https://arxiv.org/abs/2612.39205)

**<font color=#1a73e8>作者：</font>** Nicholas Chen  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> AI agents increasingly propose scientific experiments, and scientists often decide which ones to pursue before outcomes are available. One criterion for delegating this review to a model is whether it agrees with a scientist as often as two independent reviews by that scientist agree with each other. We show that this criterion can certify a worse decision rule while rejecting a perfectly accurate one. We study a reviewer who sometimes correctly identifies whether an experiment would produce a hit in the assay and otherwise judges by plausibility. When careful review occurs less than half the time and plausibility sometimes disagrees with the outcome, the optimal predictor of approvals passes despite having lower balanced accuracy than a single review, while a model that predicts every outcome correctly fails. If reviews are independent and careful review is error-free with a constant rate below one half, four reviews per proposal identify the population hit rate without assays, whereas three do not. Recording the initial plausibility judgment reduces this requirement to two. In retrospective simulations on four genome-wide CRISPR screens, agents trained on approvals reach higher overall hit rates, but the fraction of their proposals that are hits outside a predefined set of plausible genes falls by 79% to 83%. The repeated-review results depend on these assumptions, which an LLM reviewer violates in our experiment.

---


### 165. [Coding Agents Can Write Code. Can They Delete It?](https://arxiv.org/abs/2612.39207)

**<font color=#1a73e8>作者：</font>** Bowen Qin, Yi Xie  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Coding agents are increasingly capable of writing code. But do they know what code to delete? As software evolves, some code outlives its original purpose, while other seemingly obsolete code continues to serve users in ways that are difficult to observe within the repository. Deciding what to remove requires a form of engineering judgment that we refer to as code taste. We introduce RepoDiet, a benchmark built from historical cleanups in Python repositories. Given only a general cleanup request, agents must independently identify what to remove. RepoDiet checks for regressions and allows deletions beyond the maintainer's patch when repository evidence supports them. Overall, 56.8% of first-round patches removed every required target. Even among those that also passed the safety gate, 81.6% contained additional deletions that the scorer flagged as excess. A separate audit found both legitimate cleanups and changes that broke public APIs. Finding obsolete code and knowing when to stop are distinct skills. Even full credit can hide useful work beyond the reference patch.

---


### 166. [BioBot: An AI-Powered, Retrieval-Augmented Question-Answering System for Evidence-Grounded Biomedical Learning](https://arxiv.org/abs/2612.39217)

**<font color=#1a73e8>作者：</font>** Withanage Bhagya Madushani Perera, Smitha Devidas Kumar  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> The rapid growth and complexity of the biomedical literature create an educational challenge, as manually navigating extensive resources can be difficult and time-consuming. This highlights the need for tools that support efficient engagement with biomedical knowledge. This study presents BioBot, an AI-driven interactive companion for self-directed, evidence-based biomedical learning. BioBot combines GPT-4o mini with retrieval-augmented generation (RAG), BAAI/bge-small-en-v1.5 embeddings, FAISS indexing, maximal marginal relevance, and the structured BioASQ 13b dataset. It supports factoid, list, summary, and yes/no questions, aligning with factual recall, knowledge organisation, explanation, and critical evaluation. BioBot generates answers through LLM-only and RAG-supported configurations. Learners can examine retrieved biomedical sources in real time and independently verify the evidence supporting each response. We evaluated both configurations under identical conditions using 340 questions and expert-validated reference answers from the BioASQ 13b golden-enriched test set. Based on question-type-specific metrics, RAG achieved an overall win rate of 77.9%, including 71.6% for factoid, 74.7% for list, 72.5% for summary, and 93.9% for yes/no questions. Retrieval and grounding evaluation yielded a Hit@K of 0.9794, mean reciprocal rank of 0.9507, and groundedness of 0.8316. BioBot combines benchmark-evaluated answer generation with learner-facing access to relevant supporting evidence, providing a transparent environment for effective evidence-aware biomedical learning.

---


### 167. [Does Reasoning Really Make LLMs Safer? A Capability-Dependent Study under Adversarial Inference](https://arxiv.org/abs/2612.39218)

**<font color=#1a73e8>作者：</font>** Po-Hsuan Wen, Jia-Chi Liou, Zhi-Yi Chin 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Explicit reasoning is increasingly promoted as a test-time safety mechanism, on the intuition that a model that "thinks before answering" will catch and refuse harmful requests. We show this intuition is wrong as often as it is right: whether structured reasoning helps or hurts depends on model scale within a family and differs across families, and end-to-end metrics hide why. Freezing one structured trace and reusing it across all Best-of-N (BoN) candidates, we separate whether a model keeps its reasoning on a safe path (reasoning control) from whether it turns that reasoning into a complete answer (response realization). Across clean and poisoned reward selection, ST-BoN exhibits scale- and family-dependent effects: it harms smaller Qwen3.5 models but becomes safer and more competitive at larger scales, while Gemma-4 shows weaker and less consistent gains. Stage-wise analysis shows that reasoning control improves with scale in both families, but only Qwen3.5 consistently translates this improvement into more complete and preferred responses; larger Gemma-4 models often bypass the structured protocol. Moreover, visible reasoning drift is associated with harm but does not fully explain it, and token-level signals predict drift only weakly. ST-BoN is therefore not a reliable standalone defense, but a conditional magnifier of existing safety tendencies. This paper includes examples of potentially offensive, harmful and toxic language for research and analysis purposes.

---


### 168. [Don't Just Flag Errors, Show Models a Way Forward - SteerGen: Steering LLM agents with data-temporal policies](https://arxiv.org/abs/2612.39241)

**<font color=#1a73e8>作者：</font>** Debangshu Banerjee, Hrishi Sunder, Changming Xu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Large language model (LLM) agents increasingly perform tasks such as resolving customer support requests and making bookings. These tasks require agents to follow domain-specific policies across multiple tool calls. Existing guardrails can miss the future consequences of proposed actions, and many offer little guidance after a rejection. This leaves the model with little context for correcting its mistake, often leading to task abandonment or repeated errors. We aim to steer the model away from these failures through corrective feedback. To this end, we design a declarative policy language, write-once temporal data logic (WO-TDL), for expressing rules about the order of actions and relationships between their data values. Our design builds on the observation that important facts, such as an authenticated user identity or an order price, often remain fixed throughout a transaction. We prove that, for every WO-TDL policy, we can decide whether a proposed action preserves the possibility of a policy-compliant completion. We precompute these checks to make online monitoring efficient. When an action is rejected, our algorithms generate actionable feedback, including alternative arguments, short sequences of prerequisite actions, and explanations of when a desired action is impossible. We also extend our approach to adversarial tool responses, deciding whether the agent can guarantee a compliant ending regardless of which tool responses the environment chooses. We implement these techniques in SteerGen and evaluate it on $\tau^2$-bench and MANTRA using frontier GPT models and an open-weight model. SteerGen improves task-completion accuracy over the strongest baseline by up to 18.4 percentage points.

---


### 169. [Guidelines for Using LLM-Based Personas in Automated Evaluation: Lessons from 27 Human-Centered Datasets](https://arxiv.org/abs/2612.39256)

**<font color=#1a73e8>作者：</font>** Mingyuan Zhong, James Fogarty, Jacob O. Wobbrock  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> LLM personas are increasingly used in human-centered evaluation tasks, including user experience and accessibility evaluation, yet their effectiveness across tasks remains under-explored. There is especially strong concern when LLMs are used to represent people with different needs and lived experiences. We surveyed and analyzed 27 open datasets to investigate: (1) when to use persona-based prompting, (2) how to utilize a person's history, and (3) how to estimate a group's distribution of opinions. Our findings include: personas can help detect user-specific issues but may also increase false positives; an individual's rating history can improve prediction accuracy, but not item ranking alignment; prompting with multiple different personas on the same question provides little additional predictive value compared to prompting only once. We synthesize all our findings into 11 design guidelines. Although our experiments focus on structured tasks, they reveal strategies and risks that may inform more complex persona applications. An interactive version of the guidelines is available at this https URL .

---


### 170. [Evaluating Domain-Specific Language Models for Medical Report-Trial Linkage on a Large Expert-Curated Dataset: A Case Study on Schizophrenia Trials](https://arxiv.org/abs/2612.39258)

**<font color=#1a73e8>作者：</font>** Joshua Oehms, Alessandro Rodolico, Juraj Vladika 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> In evidence-based medicine, published reports on clinical trials are often never linked to their corresponding trial, a gap that undermines the systematic reviews and meta-analyses built on this evidence. Because no suitable benchmark existed to study this problem, we constructed one from a Cochrane-originating schizophrenia study-based register, spanning 23,696 reports and 16,125 trials, and use it to evaluate state-of-the-art general-purpose and biomedical embedding models under a realistic, noisy, partially multilingual retrieval setting. Additionally, we show that contrastive fine-tuning alone already substantially improves report-trial linkage performance, raising R@1 from 78.8 for the largest domain-specific model evaluated (7B parameters) to 84.8 with a model 60 times smaller. This fine-tuned model also outperforms OpenAI's much larger general-purpose text-embedding-3-large model. Training on human-annotated medical concepts further improves the model's ability to extract those concepts, with limited benefit for the linkage task itself.

---


### 171. [NIFS: Neuro-Inspired Interpretable Image-to-fMRI Synthesis via Semantic Probes](https://arxiv.org/abs/2612.39262)

**<font color=#1a73e8>作者：</font>** Guoying Sun, Weiyu Guo, Tong Shao 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Neural encoding models aim to synthesize brain responses from visual stimuli, providing a computational perspective on human visual understanding. Functional magnetic resonance imaging (fMRI) offers high spatial resolution, but predicting fMRI responses from images is challenging because of the semantic gap between pixels and neural activations and the scarcity of costly fMRI data. Conventional approaches rely on pretrained feature spaces optimized for vision-language tasks rather than neural alignment. These spaces only partially bridge the semantic gap and do not explain how visual input drives neural responses. Their high dimensionality also increases the risk of overfitting when fMRI data are limited. To address these limitations, we propose NIFS, a neurocognitive prior-guided interpretable fMRI synthesis framework. NIFS translates brain-region functions into semantic probes and then uses a vision-language model to score each image against them. The resulting confidence scores form a low-dimensional, interpretable representation for aligning visual stimuli with fMRI responses. By associating each feature dimension with a neurocognitive prior, NIFS enables fine-grained semantic interpretation and analysis of the cortical localization of visual attributes. The observed probe-brain correspondences reflect the functional organization of the visual cortex, including low-level visual processing, category selectivity, and retinotopic mapping. NIFS synthesizes fMRI responses by relating each image to previously observed samples in this compact feature space, reducing the amount of training data required. Extensive experiments demonstrate that NIFS achieves state-of-the-art fidelity at both voxel and semantic levels and remains robust in few-shot settings. Code will be released.

---


### 172. [Rethinking Inference Acceleration for Instruction-Based Image Editing: Disentangling Quality, Fidelity, and Computational Cost](https://arxiv.org/abs/2612.39266)

**<font color=#1a73e8>作者：</font>** Aman Mussa, Yuan Gao, Jiawen Wu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Editing a photo from a written instruction with Qwen-Image-Edit-2511 takes about 80s on one A800 GPU. Four families of training-free methods reduce this computation: fewer steps, caching, fewer guidance branches and fewer tokens. A speedup over the full sampler alone, however, does not show whether a method improves on simply taking fewer steps at the same latency. We compare these methods with the original sampler at fewer steps and similar measured latency on Qwen-Image-Edit-2511 and FLUX.2-klein-base-9B. We repeat a subset of the comparisons on Qwen-Image-2.1 and FLUX 3 Image Klein. On the two main models, retaining about a quarter of the steps gives a roughly 4x speedup. The overall score of the automatic judge EditScore still meets the prespecified equivalence criterion, despite warnings on secondary quality measures. For most individual settings, the paired interval for the overall score difference from the latency-matched control includes zero. On Qwen-Image-Edit-2511, several methods improve peak signal-to-noise ratio by up to 6.3dB over their controls when measured against the full-step output. On FLUX.2-klein-base-9B, this advantage shrinks or reverses. Combining all four families with compilation and INT8 quantization on one A800 accelerates Qwen-Image-Edit-2511 by 9.6x relative to the uncompiled full-step model. Relative to the full-step model with the same compilation and quantization, the speedup is about 6.3x. The stack meets the equivalence criterion without warnings on both sampling seeds. Step reduction in this execution setting already draws warnings at about 5x. No step-reduction run matches the stack's latency. Both EditScore and a pairwise preference judge miss visible failures on individual edits. Distillation replaces the weights and is faster, but returns different images. We release the toolkit and all per-image results at this https URL

---


### 173. [Evolvable Out-Of-Distribution Detection](https://arxiv.org/abs/2612.39268)

**<font color=#1a73e8>作者：</font>** Haiyun Yao, Tingting Yu, Rui Chen 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Out-of-distribution (OOD) detection is crucial for the reliable deployment of machine learning models. Traditional methods typically rely on fixed knowledge acquired during training, which limits their ability to generalize across diverse and unpredictable OOD scenarios encountered in real-world deployment. To address this limitation, we propose a novel framework that enables OOD detectors to continuously evolve and learn from test environments after deployment. Our approach represents OOD knowledge through textual descriptions and leverages large language models (LLMs) to dynamically optimize these descriptions during testing. We introduce a semantic-induced optimization algorithm that combines cosine similarity scores with OOD descriptions to prompt LLMs to generate refined descriptions through in-context learning. This effectively optimizes the OOD description set while maintaining interpretability and mitigating the risk of catastrophic forgetting. Extensive experiments demonstrate that our framework achieves competitive performance across multiple large-scale benchmarks.

---


### 174. [Using Epistemic Observability in Agentic Systems for Combating Hallucinations](https://arxiv.org/abs/2612.39299)

**<font color=#1a73e8>作者：</font>** Tony Mason, Vaastav Anand  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> LLMs are increasingly deployed as components of production systems, introducing a fundamental challenge: generated outputs may contain fabrications, while verification incurs computational and monetary cost. Systems must therefore decide how to allocate limited verification budgets: what reliability does each level of verification investment buy? We argue that text-only observation, even with bounded supervision, is structurally insufficient for reliably assessing the epistemic validity of model outputs. To address this limitation, we introduce epistemic observability, an interface that exposes internal computational telemetry alongside generated text. These signals provide systems with empirical evidence for estimating hallucination risk and prioritizing verification effort. We present a four-tier epistemic observability hierarchy that characterizes the trade-off between verification cost and the amount of epistemic information available to downstream systems. As a proof-of-concept, we design a tensor-generation interface that exposes lightweight epistemic telemetry and demonstrate that tensor-guided judges consistently outperform text-only baselines across all verification budgets, improving accuracy by 3.3-4.6 percentage points with four model families pooled under one budget.

---


### 175. [FlashAdapter-KV: Post-Training Cross-Layer Latent Indexing for SSD-Based Sparse Attention Serving](https://arxiv.org/abs/2612.39343)

**<font color=#1a73e8>作者：</font>** YongShun Wang, Yong Ma  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Serving long-context agents and multi-thousand-step reasoning models requires offloading historical KV caches beyond GPU HBM, yet same-layer (d=0) sparse selectors leave physical NVMe SSD random-read latency fully exposed on the decode critical path.
While continued pre-training systems hide SSD latency via a 1.5-layer post-attention (2-M) lookahead window and an 18 B/tok/layer single shared key head, we find that distilling such cross-head-collapsed keys onto a 100% frozen dense GQA backbone triggers a severe Minority Spike-Head Starvation Paradox: achieving 82.44% mean diffuse attention-mass recall while collapsing RULER-32K multi-needle retrieval to 46.0%.
We propose FlashAdapter-KV, which flips the compression axis to head-preserving cross-M-layer group-shared INT4 anchor latent keys, paired with zero-initialized Pre-RoPE signed w=4 soft-probe pooling, Complex Reduced-Rank Regression warm-started single-layer-graph Mass-KL distillation (50M tokens, zero backbone weight updates), and a GIL-free 4 KiB-aligned io_uring + O_DIRECT asynchronous SSD engine.
On frozen Qwen3-8B, FlashAdapter-KV matches the exact 18.0 B (M=4) and 34.0 B/tok/layer (M=2) resident index budgets while restoring 32K MK3 to 90.0% and 92.0%, leading all sparse baselines on RULER-128K (68.77%) and 32K Long-CoT AIME 2024/2025 (75.00% mean, suppressing 32K infinite-loop derailment), and scaling physical NVMe decoding to 81.38 tok/s at 128K B=32 (4.58x over SparDA-dagger) past the HBM OOM wall.

---


### 176. [myFineNER: A Fine-Grained Burmese NER Benchmark with Transformer Models and Multilingual LLM Evaluation](https://arxiv.org/abs/2612.39351)

**<font color=#1a73e8>作者：</font>** Hein Min Thu, Phoo Phoo Thit, Pyae Bhone Moe 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Burmese Named Entity Recognition (NER) remains challenging due to limited annotated resources, ambiguous word boundaries, lack of capitalization, and fine-grained semantic distinctions. We introduce myFineNER, a fine-grained Burmese NER benchmark with parallel POS annotation, covering 18 entity types across formal news-style and spoken/colloquial Burmese. The corpus contains 4,918 sentences, labeled with an LLM-assisted pipeline and then corrected token-by-token by native speakers. Inter-annotator agreement on an independently labeled subset is high (Fleiss' $\kappa$ = 0.94). We benchmark CRF, BiLSTM-CRF, multilingual transformers, multi-task POS+NER transformers, and five prompt-based multilingual LLMs. Fine-tuned transformers perform best (XLM-R Large, 0.8319 micro-F1, 0.7492 macro-F1). POS features give small gains for the plain CRF model, while an auxiliary POS objective does not yield a statistically significant improvement in NER micro-F1 for the tested transformers. Among the LLMs, Gemini-2.5-Flash performs best but still scores below the best fine-tuned model; Gemma-4 follows, and the other three LLMs are much weaker. Traditional models lose sharply across the formal--spoken divide while transformers degrade much less, and remaining errors concentrate on fine-grained type distinctions and temporal-expression boundaries.

---


### 177. [Inthanon OCR: Thai Document and Handwriting Recognition with a 0.85B-Parameter Model](https://arxiv.org/abs/2612.39360)

**<font color=#1a73e8>作者：</font>** Phurinat Polasa, Thanapon Thanadunpremdet, Pattarapol Vanitchayakitpaiboon 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> We describe Inthanon OCR, a vision-language model with 853M parameters that reads Thai documents, Thai handwriting and marked regions of a page. It is the open parser OvisOCR3, fine-tuned on public, synthetic and private school data and then trained with three small rounds of reinforcement learning. On ThaiOCRBench, with small images enlarged for all systems, it scores 69.02, against 49.85 for OvisOCR3 and 63.00 for Typhoon OCR 2 2B, which has 2.6 times as many parameters. The lead over Typhoon is 6.03 points (95% confidence interval 4.74 to 7.29), or 4.84 (3.62 to 6.05) when the HTML tables of both have the same line layout. About half of the 6.03 points comes from two key information tasks for which we wrote training questions in the style of the benchmark. In page parsing we find no clear gain over the base model. On the Thai pages of MDPBench Inthanon OCR scores 86.5 and OvisOCR3 85.9, and on the Thai pages of SEA-DocBench the errors are 0.086 and 0.083; neither difference is significant. On OmniDocBench it scores 95.54, below the 96.04 of OvisOCR3, and on olmOCR-bench 83.2, below OvisOCR3 (83.8) and Typhoon (84.8). It is ahead of Typhoon on MDPBench, OmniDocBench and SEA-DocBench, but on the Thai pages of MDPBench alone that lead is not significant. The final model missed one of the limits we had set on our own test pages. We kept it as an exception, decided before we knew its public scores. We report what helped and what did harm in training, including a reward that taught the model to write tables where there are none. ThaiOCRBench guided the whole development, so its scores are development results and not results on an unseen test.

---


### 178. [Coordinating Domain-Specialized LLM Agents for Multi-City Travel Planning](https://arxiv.org/abs/2612.39379)

**<font color=#1a73e8>作者：</font>** Yaoxin Wu, Yue Yu, Hexiang Li 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Multi-city travel planning is a tightly coupled, multi-scale decision problem requiring mobility, accommodation, and activity choices to remain jointly feasible under temporal, spatial, budget, and user-specific constraints. We propose a structured agentic framework that explicitly coordinates these interdependent decisions while separating semantic reasoning from deterministic execution. Domain-specialized LLM agents select from grounded candidates and encode their choices, alternatives, evidence, and unresolved dependencies as decision contracts. A Cross-Domain Coordinator first provides global planning guidance and then reconciles these contracts into a joint contract under explicit authority constraints. The joint contract bounds downstream city-day composition and solver-assisted temporal-spatial scheduling, while deterministic controls validate decisions before execution and verify the materialized itinerary afterward. Detected violations are routed to the responsible decision scope for bounded revision and re-execution. The framework achieves Final Pass Rates of 74.40% on TravelPlanner and 59.44% on ChinaTravel. Ablations show that cross-domain coordination is critical for coupled multi-city decisions, whereas specialist LLM reasoning is most beneficial for semantically rich city-day planning.

---


### 179. [E-LongRAG: Adaptive Post-Retrieval Filtering for Efficient Long-Context Retrieval-Augmented Generation](https://arxiv.org/abs/2612.39410)

**<font color=#1a73e8>作者：</font>** Pranav Vinodh  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Retrieval-Augmented Generation (RAG) faces a trade-off between preserving multi-document context and controlling inference cost. Short-passage retrieval (100-300 tokens) fragments multi-hop evidence, while LongRAG (~4,000-token chunks) improves recall at the cost of long prompts, high pre-fill latency, and distractor noise. We present E-LongRAG, a post-retrieval filtering pipeline that separates coarse retrieval from prompt construction. It combines multi-passage pooled dense indexing with Okapi BM25 via Reciprocal Rank Fusion (RRF), splits retrieved chunks into paragraphs scored by a 22M-parameter MiniLM cross-encoder, and filters them using a query-adaptive threshold $\tau(q) = \max(\tau_{\min}, \mu_s - \alpha\sigma_s)$ with cosine deduplication. On 200 HotpotQA validation queries with Qwen2.5-1.5B-Instruct, E-LongRAG cuts prompt length by 70%, lowers end-to-end GPU latency by 1.8x, preserves Exact Match (46.0%), and raises Answer Token F1 from 25.0% to 34.0%. In 8,000-token haystack tests across five depths, it keeps accuracy constant across all positions while running 2.95x faster. An optional 50% cascade pre-pruning step further cuts prompt length by 81% and reduces cross-encoder latency by 30%.

---


### 180. [Where to Place a Rank-One Update in a Frozen Looped Language Model](https://arxiv.org/abs/2612.39444)

**<font color=#1a73e8>作者：</font>** Haoyuan Zhu, Jie Zhang  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Where should a trainable update act in a frozen language model that runs the same block twice? We fit separate rank-one maps between the two loops of Ouro-1.4B and just before readout. Each map has 4,096 trainable parameters, and the two runs for each seed share initial values, training batches and a schedule of 1,250 steps. On 1,000 sealed addition problems, teacher-forced exact match averages 90.33% between loops, 81.73% before readout and 81.40% without an update. The earlier placement gains 8.60 percentage points over the later one across three training seeds, with a 95% interval of 6.47 to 10.77 points from resampling problems and seeds. On one NVIDIA A100, the updates take 379.45 seconds per seed on average between loops and 237.65 seconds before readout.

---


### 181. [BatonKV: Full-FOV Visual KV Group Selection for Unseen Multi-Turn Queries in Vision-Language Models](https://arxiv.org/abs/2612.39449)

**<font color=#1a73e8>作者：</font>** Xiyao Wang, Peijiang Yuan, Haoran Wang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Compressing a vision-language model's visual key-value (KV) cache before subsequent questions arrive can discard fine-grained details needed in later turns. BatonKV allocates visual KV along the grouped-query attention (GQA) head dimension: a static binary mask retains every visual position on selected KV groups and four uniform spatial anchors on remaining groups, keeping all text KV intact with zero online selection overhead. To select groups offline from 24 GUI and 24 document answer-only probes, we analyze pre-softmax (1-m) sensitivity attenuation in GQA group sums, avoid it via post-softmax interpolation, and decompose deployment binarization cost into continuous loss plus hard Top-K projection error. On Qwen3-VL-32B-Instruct under a unified four-task unseen-query follow-up average, BatonKV attains 83.23 (two-round reference) and 83.75 (one-round primary) versus 83.78 for Full KV at 25% groups (~25.5% visual KV), beating Task-KV (+49.30 pp), KVzip (+35.83 pp), Ada-KV (+24.01 pp), official SynthDoG-1000 SparseMM (+14.71 pp), and DuoAttention-Text (+8.40 pp). At 15% groups (77/512), BatonKV reaches 81.42 (82.06 joint one-round), surpassing our fast zero-gradient variant (BatonKV-AttnMass) by +4.75 pp on 32B and +18.01 pp on 8B (p=0.0001). Across 12 masks on 80 GUI and 100 strictly disjoint OCR pairs, counterfactual transplantation predicts held-out 15% Macro-4 (r=0.901, p=0.0005) and out-of-distribution OSWorld-G (r=0.934). Under strict per-image physical INT8 <=-byte budgets (0/350 violations), reallocating saved cache to higher resolution boosts 32B grounding by +28.5 pp on OSWorld-G and +50.0 pp on ScreenSpot-Pro (p=0.0001), while gains narrow on coarse semantic benchmarks and hybrid architectures.

---


### 182. [SegScale: Exploring Scaling Laws for Generalizable Medical Image Segmentation](https://arxiv.org/abs/2612.39464)

**<font color=#1a73e8>作者：</font>** Sicheng Yang, Hongqiu Wang, Haipeng Zhou 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Medical image segmentation involves outlining structures across diverse imaging modalities and organs. Existing approaches often rely on task-specific networks or dedicated mask decoders to predict whether each pixel belongs to the target. We found that tracing a boundary one point at a time naturally aligns with the autoregressive generation of large language models. We developed SegScale, a vision-language model that takes an image and a text prompt as input and generates the target's boundary coordinates directly as text. Training and evaluation spanned 270 datasets across 12 imaging modalities. During the training stage, we used 3.62 million images with 16.15 million annotations drawn from 246 datasets after filtering and deduplication. We tested SegScale on 774,619 image-target pairs from 34 public subsets, 77 internal subsets and 24 external datasets. Our results suggest that larger models and more training data improve segmentation performance. We improved mask overlap through reinforcement learning and visualised how the model's attention shifted as it traced each boundary. SegScale demonstrated strong segmentation performance across all three benchmarks. By framing segmentation as next-token prediction, SegScale offers a simple and effective way to make segmentation a native capability of vision-language models, enabling it to benefit directly from advances in training, post-training and inference within the rapidly evolving large language model ecosystem.

---


### 183. [Glassmaker: Reconstructing Complex Transparent Objects From Images](https://arxiv.org/abs/2612.39476)

**<font color=#1a73e8>作者：</font>** Yue Yin, Dylan Campbell  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reconstructing transparent objects from posed images is challenging because refraction violates straight-line multi-view consistency. Even everyday objects, like a glass of white wine, can be complex, due to strong refraction, multiple transparent materials, and tinting. Here, internal interfaces are difficult to infer from appearance alone, and refracted rays are highly sensitive to small changes in geometry, making local optimization highly dependent on initialization and prone to converge to poor local minima. To address these challenges, we introduce Glassmaker, an agentic reconstruction method that fits transparent objects using a coarse-to-fine approach. First, silhouette-based reconstruction initializes the outer surface without relying on photometric consistency, and a vision-language model agent initializes the internal structures and materials, as well as proposing a low-dimensional set of geometry and material parameters. Second, we globally optimize these parameters to obtain a coarse object fit without getting trapped in local minima. Last, we locally optimize the mesh vertices with a photometric loss to refine the details. The method produces an editable 3D asset with explicit geometry and materials. The agent's interior initialization and object-specific parametrization enable reconstruction of complex transparent objects for which existing local optimization methods fail. On a large dataset, Glassmaker improves PSNR by 2.26 dB and reduces chamfer distance by a factor of 5.7 compared with the strongest competitor.

---


### 184. [Arguing with a Peer or an AI? Designing an LLM-driven Argumentation Agent to Foster Critical Thinking](https://arxiv.org/abs/2612.39477)

**<font color=#1a73e8>作者：</font>** Chenyang Wang, Filippo Forte, Léane Wettstein 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Enabling students to argue a position can foster higher-order thinking skills such as critical thinking. However, educators often struggle to scale argumentation exercises, especially in large classes, due to limited class time, difficulties in matching suitable peers, and students' reluctance to genuinely disagree. We present ArgueSpark, an LLM-powered agent designed to support peer-argumentation exercises. ArgueSpark engages students in structured argumentative dialogue by presenting opposing viewpoints, prompting counterarguments, and promoting reflection. Following a three-stage iterative user-centred design process, we conducted a controlled study comparing ArgueSpark groups with peer-only groups (N=41). We analysed critical-thinking acts and argumentative moves in participants' dialogues, changes in their written arguments, and subjective feedback. Compared to peer-only groups, ArgueSpark prompted more evaluative critical-thinking acts and more challenging, disagreeing, and asserting moves. It also supported greater uptake of opposing perspectives in written arguments. We discuss implications for LLM-powered argumentation agents to support critical-thinking practices to complement peer exercises.

---


### 185. [The Goodhart mirage: how frontier benchmarks distort rankings and inflate optimization gains](https://arxiv.org/abs/2612.39507)

**<font color=#1a73e8>作者：</font>** Fidian Team, Ahmad Beirami, Mert Cemri 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Frontier agent leaderboards and optimization pipelines assume that official benchmark verifiers accurately measure task success. We test this assumption across 20 frontier agent benchmarks and 17 frontier models over ~50,000 rollouts, introducing a reference Oracle (agentic verification with human-in-the-loop expert review, ~94% accuracy) to audit official grades. Official grading rejects 31% of valid solutions (69% Recall) while 20% of accepted solutions are invalid (80% Precision), and only 5 of 20 benchmarks meet our thresholds for Precision (80%), Recall (80%), and pairwise rank fidelity (0.50). Our central finding is that ranking and optimization fail under different verifier errors. In static evaluation, leaderboard order depends not on average error rates, but on how each model's Recall-to-Precision ratio varies across models: high-Precision benchmarks can still reverse rankings, while noisy ones can preserve order. Across the 20 benchmarks, these model-correlated errors produce 39 statistically significant pairwise reversals (25 on Harvey LAB alone, inverting its leaderboard), mask 37 of 43 significant model differences on SWE-bench Pro to create false saturation, and remove the two highest-accuracy models from the reported cost-performance Pareto frontier. In optimization, by contrast, false positives distort test-time scaling: under Best-of-n selection on DeepSWE 1.1, scaling from 1 to 32 attempts raises DeepSeek V4.1 Flash's official pass rate from 68% to 97% while true Oracle accuracy rises only from 12% to 15%, creating a Goodhart mirage. Finally, targeted manual test patching on Terminal-Bench 4.1 and DeepSWE 1.1 reduces net errors on fresh rollouts, but still leaves half to two-thirds of official grading errors unresolved and introduces new regressions, showing static test repair alone cannot close the verification gap.

---


### 186. [Assessing the capabilities of modern LLMs for Guarani: From tokenization to language understanding, reasoning, and speech recognition](https://arxiv.org/abs/2612.39523)

**<font color=#1a73e8>作者：</font>** Jorge Saldivar, Marvin Aguero, Luca Cernuzzi  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Advances in multilingual language models have considerably expanded the range of languages and tasks addressed by natural language processing (NLP) technologies. However, the unequal representation of languages in NLP research and AI development continues to limit the extent to which these advances benefit low-resource languages. This paper presents a comprehensive empirical assessment of contemporary AI technologies for Guarani, an indigenous, low-resource language in NLP. Through four independent experimental studies, we examine the capabilities of modern LLMs across distinct language-processing tasks: i) text tokenization; ii) language generation and translation; iii) mathematical reasoning; and iv) automatic speech recognition (ASR).
Our results show that larger vocabularies and language-specific specialization do not necessarily ensure more efficient tokenization, while translation fidelity and linguistic validity do not consistently align. The mathematical reasoning experiments reveal substantial performance disparities between Guarani and Spanish, despite identical mathematical content. In ASR, a large-scale multilingual system substantially outperforms a model specifically fine-tuned for Guarani. Collectively, the findings provide a broad empirical overview of the current state of AI support for Guarani, identify persistent technological and evaluation challenges, and inform future research and development of Guarani language technologies.

---


### 187. [ChromaMirrorHub and CycleARC: Geometric, Chromatic, and Forward-Inverse Inductive Biases for Pure-Scratch Visual Abstract Reasoning](https://arxiv.org/abs/2612.39531)

**<font color=#1a73e8>作者：</font>** Harish Santhanalakshmi Ganesan  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Pure-neural models trained from scratch on ARC-AGI-1 and ARC-AGI-2 offer a compact alternative to frontier LLMs,
yet single-grid task-token models hide hundreds of millions of per-puzzle embedding parameters and overfit
few-shot demos, while generic Transformers lack geometric reflection priors, cross-pair color equivariance, and
bidirectional verification. We introduce ChromaMirror-Hub + CycleARC, a pure-scratch (29.4M parameters; no
pretrained LLM, DSL, or puzzle-ID table) multi-pair Hub-and-Spoke looped autoregressive Transformer with three
hardware-native innovations: (1) 4D HeadSplit-MirrorRoPE (0 extra params), keeping full-resolution 2D translation
RoPE on H-2 heads while dedicating one head to Mirror Anti-RoPE (zero phase error on arbitrary-size reflections
and 180-degree rotations) and one to Scale-Normalized Fractional RoPE; (2) Cross-Pair FlashColor-QK (head dim
64), packing 10-dim color one-hot and tie-safe background/foreground indicators into Q and K inside native
FlashAttention-2 (O(L) memory) across self- and cross-attention for Layer-1 S10-equivariant matching; and (3)
CycleARC (0 extra params), reusing one direction token to train the same weights jointly on forward (X to Y) and
inverse (Y to X) synthesis and reranking via 8-view D4 CycleScore. Stripping 376 ARC-AGI-2 train / ARC-AGI-1 eval
overlaps, 30-min H100 ablations yield +7.5% from MirrorRoPE and +15.0% with FlashColor-QK (25.0% to 40.0% on
arc1-diag40). In 6.63 H100-hours, dual-checkpoint ChromaMirror-Hub + CycleARC reaches 71.50% pair pass@2 (71.25%
task, 285/400; 78.25% oracle) on ARC-AGI-1 and 11.81% pair (10.83% task, 13/120; 15.83% oracle) on ARC-AGI-2,
alongside negative results and cures for 67.3M scaling overfitting.

---


### 188. [Majstroj: Benchmarking Machine Translation from Classical Chinese into Esperanto with Limited Parallel Data](https://arxiv.org/abs/2612.39538)

**<font color=#1a73e8>作者：</font>** Junhong Liang, Bochuan Li  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Esperanto was designed as a neutral second language, and translation into it makes a text available to readers of many first languages on equal terms. Machine translation resources for Esperanto, however, pair it with European languages, and no public benchmark pairs it with Classical Chinese, a language that leaves implicit much of what Esperanto grammar must mark. We introduce Majstroj, a benchmark of 6,194 parallel sentence groups from four foundational works of early Chinese philosophy, the Mozi, Zhuangzi, Mengzi and Xunzi, with published Esperanto translations by Teruhiro Sasaki, used with permission. On held-out chapters we compare zero-shot translation, pivot languages, preceding context, few-shot prompting and fine-tuning. Examples retrieved by their similarity to the source help every model far more than random examples, pivots or context, and the best retrieval setting outperforms every zero-shot system. Fine-tuning on the full training pool raises chrF++ above retrieval for all five language models tested. Quality also varies with the kind of writing: technical passages are hardest, and where the source omits a subject, systems agree with the translator's choice in only about a quarter of the passages. Restoring the omitted subjects before translation does not help.

---


### 189. [Positional Inference for Stronger Attacks on Language Models](https://arxiv.org/abs/2612.39591)

**<font color=#1a73e8>作者：</font>** Chia Wei Fong, Matthew Wicker  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Optimization-based adversarial attacks on large language models (LLMs) perform coordinate descent over a fixed set of token positions. While seminal works focus exclusively on suffix-based attacks, recent studies suggest that inserting tokens into alternate positions (prefix and infix) can achieve higher attack success rates (ASR). Although methods that move beyond suffixes often improve ASR, their position selection usually relies on architecture-dependent heuristics. We cast position selection as Bayesian inference: intermediate optimizer evaluations that existing attacks discard serve as observations about which positions are worth attacking, and existing heuristics can be formulated as prior beliefs about impactful positions. Because the resulting posteriors are Gaussian, beliefs inferred from individual attacks can be merged in closed form, so computation spent attacking one model becomes a positional prior for attacking another. Across 12 LLMs ranging from 0.6B to 32B parameters, and despite the exploration cost of jointly inferring positions and optimizing tokens, our attack improves mean ASR by 14.0 percentage points over suffix-based GCG and 3.8 points over attention-guided SlotGCG, averaged over six judges. The inferred posteriors reveal that vulnerability concentrates at both ends of the prompt, reconciling conflicting reports that favor suffixes or prefixes, yet correlates only weakly with the attention signal current heuristics rely on. Positional knowledge also demonstrates transfer to black-box: a fixed allocation from posteriors merged across the other 11 models improves on transferred attention heuristics by 4.8 points and use of posterior inference achieves the same ASR as baselines with nearly a quarter of the queries. Our results suggest that where to attack is learnable, transferable, and enables an important form of adaptive attacks for language models.

---


### 190. [Asynchronous RL Done Right: Balance the Nodes Before Bounding Staleness](https://arxiv.org/abs/2612.39594)

**<font color=#1a73e8>作者：</font>** Kazuki Fujii, Hayate Iso, Yueying Li 等 20 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Disaggregated asynchronous RL (Async RL) assigns training and rollout to dedicated GPU nodes to reduce GPU idle time in LLM post-training. How stale data affects stability remains unclear. Prior work focuses on upper bounds such as maximum weight staleness ($W_{\max}$), but staleness depends on how the train:rollout node ratio balances trainer consumption and rollout generation. We formalize how the node ratio shifts execution between train-bound and rollout-bound regimes and determines step time and staleness via a steady-state queueing relation, validating this analysis across 59 reasoning RL runs (Qwen3-4B, Qwen3-30B-A3B) and multi-turn agentic RL. Once rollout regeneration no longer limits batch supply, relaxing $W_{\max}$ yields no throughput gain in either regime and increases staleness in the train-bound regime, while overly tight $W_{\max}$ settings discard completed rollouts. In reasoning RL, balancing the node ratio over a train-bound allocation improves steady-state update throughput by $1.80$--$2.15\times$, reduces 300-step wall-clock time by $1.70$--$2.11\times$, and accelerates time to target AIME accuracy by $1.47$--$2.24\times$ at comparable or higher final accuracy, with staleness near 2--3 on the rollout-bound side of the balance point. Across all 59 runs, all eight collapses occur under train-bound allocations above staleness 15. Sample-level loss maintains stability at higher staleness than token-level loss, and train--rollout log-probability mismatch normalized by each run's early-step mean anticipates all eight observed collapses before training reward declines. Multi-turn agentic RL exhibits the same bottleneck and queueing behavior, where higher in-flight concurrency raises empty-buffer staleness. We recommend balancing the node ratio first, then setting $W_{\max}$ as an upper bound on staleness.

---


### 191. [SIEVE: Schema-Adaptive Moral Evidence Selection for Large Language Models](https://arxiv.org/abs/2612.39601)

**<font color=#1a73e8>作者：</font>** San Kim, Jihyun Lee, Yejin Jeon 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Moral judgments of large language models (LLMs) depend on which moral considerations are applied to a scenario, yet prompting methods leave this choice implicit and unlearned. We propose SIEVE (Schema-Informed Evidence Valuation and Exposure), which is a framework for scenario-adaptive selection of moral evidence. Grounded in Neo-Kohlbergian theory, SIEVE generates arguments from three complementary moral schemas, and a learned gate allocates how much of each argument a frozen target LLM observes. The gate is warm-started on a small set of LLM-labeled scenarios and then optimized with outcome rewards from human community judgments. Across three moral reasoning benchmarks and two target LLMs, SIEVE achieves the best average performance, outperforming prompting and reinforcement learning baselines. Human evaluation shows that the gate's schema selections become increasingly aligned with human judgments of schema appropriateness over training. Ablations further show that the gains stem from the direction of allocation: which moral lens is emphasized for each scenario matters more than the amount of evidence the target sees.

---


### 192. [Less Precision, Less Forgetting: How Weight Precision Shapes Skill Retention During LLM Fine-Tuning](https://arxiv.org/abs/2612.39602)

**<font color=#1a73e8>作者：</font>** Eran Nahum, Alaa Maalouf  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Fine-tuning teaches a language model new skills, but often at the cost of forgetting old ones. Existing approaches to reduce forgetting also come at a cost: low-rank adaptation and small learning rates can limit learning, while self-distillation fine-tuning (SDFT) reportedly requires about 2.5 times the FLOPs of supervised fine-tuning (SFT). Moreover, prior studies report substantially different benefits of SDFT: on the same model and task, one reports 11.1 points less forgetting than SFT, while another reports only 0.63 points. Both studies use bfloat16 computation. In this paper, we show that, perhaps surprisingly, the precision used to store the weights, gradients, and optimizer states during fine-tuning can substantially affect forgetting. Specifically, even when using the same precision for computation, storing these quantities in bfloat16 instead of float32 consistently reduced forgetting across all the full SFT configurations we tested, by up to 16.3 points on average, without necessarily compromising accuracy on the new task. A possible explanation is that many computed updates are too small to change the corresponding weights after rounding. We further show that storage precision can have a larger effect on forgetting than the choice of fine-tuning algorithm itself, and can even reverse which algorithm achieves higher accuracy on the new task. Finally, we show that the effect of the learning rate on both learning and forgetting depends on storage precision, suggesting that the two should be tuned jointly. Training precision is not merely an implementation detail. It can change the scientific conclusions we draw about how language models learn and forget.

---


### 193. [Video Editing is a Coding Problem: Editing Videos via 3D Scene Programs](https://arxiv.org/abs/2612.39604)

**<font color=#1a73e8>作者：</font>** Zhengxuan Wei, Hanzhuo Huang, Xinghui Li 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Instruction-guided video editing requires modifying target content while preserving unrelated structure and motion across time. Existing methods edit directly in pixel or latent space, packing 3D geometry, physical dynamics, and multi-step planning implicitly into neural weights. As a result, they struggle under viewpoint changes, physics-grounded edits, and multi-instruction edits, and leave errors hard to inspect or fix. In contrast, our core idea is to shift video editing from pixels to executable 3D scene code. Because code is structured, exact to compute, and the native language of modern LLM coding agents, this interface unlocks long-horizon planning, geometric computation, and physics simulation with no video-editing training. We build a two-loop editing workflow driven by general coding agents. A reconstruction agent first lifts a source video into a reusable 3D scene program. In the inner loop, an editing agent rapidly tests and refines the 3D scene code and edits the first frame as needed, without costly video generation. In the outer loop, the agent evaluates the generated video against the editing instruction and uses visual feedback to guide further revisions in the inner loop. Ours ranks first among general-purpose video editors on all four public benchmarks, which test instruction following, compositional editing, reasoning, and physical consistency.

---


### 194. [Polyphase Looped Language Models](https://arxiv.org/abs/2612.39608)

**<font color=#1a73e8>作者：</font>** Zekun Wang, Shijie Geng, Huiyuan Chen 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> A language model can be viewed as a latent-variable model that infers a latent state from the context and decodes the next token from it. Looped language models use looping as an inductive bias for this inference. They apply one block of layers to the latent state repeatedly, so that the state converges before the next token is decoded, in the hope of better reasoning. No matter how many rounds the loop runs, the state it converges to is a point estimate of the latent state. People, in contrast, are thought to hold a distribution over explanations of what they observe rather than a single explanation, and to judge from a few samples of it. Inspired by this, we estimate the distribution of the latent state. Sampling the latent state directly is costly, since each sample needs a run of the loop of its own. A polyphase looped language model instead parameterizes a neighborhood of the state that its loop has reached with a sinusoidal embedding of a phase, and computes $K$ states in this neighborhood side by side in one forward pass. It predicts with the average of their next-token distributions and is trained on the negative log-likelihood of this average. From 140M to 1.3B parameters, polyphase models reach a lower validation loss and a higher LAMBADA accuracy and CORE than the looped language model Parcae with the same parameters and training tokens, and their training remains stable without any of the techniques that prior looped language models rely on. A model that decodes one state under the same training is comparable to Parcae. Polyphase models also reach the final loss of Parcae with fewer training tokens and generate tokens faster. Directly after pretraining, they score higher than Parcae on ARC, HellaSwag, PIQA and BBH at every size. After the same post-training on math problems, they solve more problems of GSM8K and MATH-500 at 370M parameters and above.

---


### 195. [Agent-Venus: Advancing the Capability-Safety Frontier in Efficient Agentic Intelligence](https://arxiv.org/abs/2612.39625)

**<font color=#1a73e8>作者：</font>** Venus Team, Weizhi Chen, Sunhao Dai 等 55 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> As LLM-based agents take on long-horizon tasks in real-world environments, advancing the capability-safety frontier at compact model scales remains challenging. Stronger competence does not ensure safe execution, while safety alignment often incurs a safety tax of over-refusal and capability regressions. We introduce Agent-Venus, a family of intrinsically safe Mixture-of-Experts agents (Agent-Venus-125BA6B and Agent-Venus-35BA3B) spanning diverse agentic domains alongside corresponding execution and content safety. For capability construction, a tri-engine recursive self-improvement loop uses recurring failures and costly successes to co-evolve verifiable environments, execution harnesses, and process-audited supervision. On the same executable environments, counterfactual controls over intent, evidence, and permission under a unified safety taxonomy train agents to enforce risk and authorization boundaries while completing safe work. We consolidate these signals through three-stage post-training combining early safety exposure, turn-level loss masking, and compact safety annealing, supported by a 256K-context multimodal stack on domestic AI accelerators. Across 20 capability benchmarks, Agent-Venus-125BA6B outperforms all evaluated baselines on 18 with 6B active parameters while cutting generated tokens on 12 of 16 matched-harness benchmarks versus its backbone (up to 61.7%). On safety, both Agent-Venus models outperform all evaluated baselines on the 10-benchmark agentic behavioral safety aggregate while preserving high task utility, and lead all evaluated open-weight models on our locally reproduced Artificial Analysis Safety Index v1.

---


### 196. [SPAR: Learning VLM Risk from Structured Peer Agreement](https://arxiv.org/abs/2612.39637)

**<font color=#1a73e8>作者：</font>** Yuyang Liu, Meng Cao, Jian Zhang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision--language models can be confidently wrong, and their confidence scales transfer poorly across architectures and tasks. We study fixed-focal selective prediction, where heterogeneous peers help decide whether to accept or abstain on the fixed answer of a designated model (the focal VLM). Common multi-VLM uncertainty scores compress this evidence into scalar agreement, even though the same mean disagreement can arise when peers agree with one another but oppose the focal answer, or when they disagree among themselves. We introduce SPAR, a Structured Peer-Agreement-based Risk estimator for fixed-focal selective prediction. It decomposes focal disagreement into focal isolation and peer ambiguity, and combines this decomposition with relative peer confidence. Percentile-rank alignment makes continuous features comparable across models and datasets, allowing a single risk scorer to be applied unchanged across different settings. Across five focal VLMs and three multimodal benchmarks, SPAR achieves the best aggregate AURC and consistently outperforms the evaluated peer-based and repeated-sampling alternatives. Under simultaneous model-family and dataset shift, it reduces macro-AURC by 7.05% over the strongest baseline (Consensus Entropy), with gains in every setting, while achieving up to a $10.1\times$ generation-time speedup over the strongest repeated-sampling comparison. Structured peer agreement thus provides a transferable signal for selective VLM prediction. We have released the code at this https URL.

---


### 197. [From Artificial Intelligence to Synthesized Intelligence: Toward Honest, Capable, and Deterministic Cognition](https://arxiv.org/abs/2612.39655)

**<font color=#1a73e8>作者：</font>** Kevin McNamara  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Contemporary artificial intelligence systems compress the surface regularities of human-generated data and continue them with remarkable fluency, yet routinely generate plausible but fabricated content. Recent theoretical work has hardened this into formal bounds: calibrated language models must hallucinate at rates bounded below by training-data singleton statistics; generative error is at least as hard as validity classification while prevailing benchmarks reward confident guessing over abstention; and under general computability-theoretic assumptions, hallucination is formally inevitable. Fabrication is therefore a structural property of making probabilistic continuation the core cognitive operation.
This paper develops the architectural case and empirical validation for progressing from Artificial Intelligence (AI) toward Synthesized Intelligence (SI): intelligence constructed through compiled, auditable, and reversible algebraic operations over structured high-dimensional representations. SI systems are designed to be honest (grounded assertion or explicit abstention), capable (compositional binding, structured query, and analogy), and deterministic (bit-exact repeatability). Drawing on human memory, neural computation, formal limits on generative modeling, and Vector Symbolic Architectures (VSA), I present a four-experiment evaluation on a textbook bipolar MAP substrate at D in {1000, 4000, 10000}: calibrated abstention achieves 0/2,000 fabrications (F1 = 1.000) across a 23.6-sigma separation margin; measured SNR tracks sqrt(D/N) while intermediate role cleanup preserves 93.5% two-hop analogy accuracy at N = 200; 100 passes over 2,000 facts are bit-exact with 100% surgical edit accuracy and zero collateral drift; and core operations run in microseconds on CPU.

---


### 198. [Accuracy Is Stable, Answers Are Not: Characterizing and Harnessing LLM Answer (In)stability](https://arxiv.org/abs/2612.39664)

**<font color=#1a73e8>作者：</font>** Leon Swazinna, Elisabeth Kirsten, Bruno Demattos Nogueira 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> LLMs are commonly evaluated using a single accuracy score, yet under non-greedy decoding an LLM can return different answers to the same question, even with the prompt and decoding configuration held fixed. We study this answer instability, sampling repeated generations across six models, five benchmarks, and a grid of temperature and top-$p$ values. Our analysis reveals a sharp disconnect between accuracy and stability: within the commonly used temperature range of $0 \leq T \leq 1$, benchmark accuracy stays nearly flat while the fraction of prompts with inconsistent answers rises by an average of 48 percentage points. We find that instability is structured: it concentrates on lower-accuracy prompts, persists across temperatures, and is associated with early divergence and consequential branching decisions. Finally, we show that future instability can be predicted from pre-generation features alone, without requiring ground-truth correctness annotation for training. We harness these predictions for a selective self-consistency policy, achieving accuracy competitive with existing adaptive sampling methods, while reducing wall-clock time by 27% on average. Our findings demonstrate that accuracy alone is an incomplete account of model behavior. Given its prevalence and magnitude, answer instability should be considered as a distinct aspect in both benchmarking and deployment.

---


### 199. [TriCycleJEPA: Committing Skeleton Tokens to a Recurrent Tri-Modal Human State](https://arxiv.org/abs/2612.39669)

**<font color=#1a73e8>作者：</font>** Xinshun Wang, Yangting Lin, Jincheng Li 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Autoregressive skeleton models unify 3-D pose estimation, forecasting and in-betweening through discrete code generation. We present TriCycleJEPA, which couples code commitment with a recurrent human state trained by tri-modal joint-embedding prediction. Frame-level transitions advance the state, and joint-level corrections incorporate selected codes. Two training-only cycles across motion, pose-indexed appearance and language predict frozen target representations. At inference, state readouts and candidate-conditioned one-step predictions score alternatives in a joint video-motion codebook. Each selected code updates both the autoregressive prefix and the state used to evaluate later candidates. Across five training seeds, TriCycleJEPA achieves $49.728 \pm 0.184$ mm MPJPE on Human3.6M pose estimation, improving over a matched Superman Qwen3 baseline by 1.674 mm. Controlled comparisons establish a 0.563 mm gain from code feedback beyond energy-guided selection and a 0.675 mm gain from recurrent state over a prefix-based reranker under the same cycle supervision. A factorial analysis shows that composed cross-modal prediction strengthens the benefit of recurrence. The complete model also improves forecasting and in-betweening on Human3.6M and zero-shot transfer to 3DPW.

---


### 200. [Learning Efficient Linguistic Protocols for Agent Communication](https://arxiv.org/abs/2612.39676)

**<font color=#1a73e8>作者：</font>** Zheng Wei Lim, Ivan Titov  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large language model (LLM) agents often exchange verbose and redundant messages, incurring substantial computational overhead. Yet shorter messages can impose greater reasoning demands on their recipients, and messages of equal length can incur different decoding costs. We propose Efficient Linguistic Protocols for Agent Communication (ELPAC), a lightweight framework that accounts for three dimensions of communication efficiency: sender output length, receiver processing effort, and architecture-specific decoding efficiency. Through curriculum-based reflective optimization, ELPAC learns human-readable communication protocols across multiple tasks without updating model parameters. Across five communication-intensive tasks and five model configurations, ELPAC reduces output token usage by 64% on average while maintaining comparable overall task performance. Our ablations suggest that receiver reasoning feedback can improve cross-task generalization or token efficiency, depending on the model, even when reasoning is disabled at inference time. Beyond token savings, ELPAC increases the number of tokens generated per denoising step by 74% for DiffusionGemma and the mean number of tokens accepted per verification round by 8--22% for speculative decoding models. Together, our work highlights the potential of natural language protocols for efficient and human-auditable multi-agent communication.

---


> [!TIP]
> 当前位于：**151-200**（第 4/5 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | **151-200** | [201-221](./part-05.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
