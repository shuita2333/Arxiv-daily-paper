# 🧠 大模型相关研究 | 2026年12月09日

> 本类共 **558** 篇论文：已确认 **525** 篇，待复核 **33** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**401-450**（第 9/12 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | **401-450** | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-558](./part-12.md)

---

### 401. [Proximal Actor-Critic](https://arxiv.org/abs/2612.10857)

**<font color=#1a73e8>作者：</font>** Zikang Shan, Han Zhong, Xiaoyu Chen 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Credit assignment drives sample efficiency in reinforcement learning (RL), especially as large language model (LLM) RL shifts toward long-horizon, multi-turn tool use. Although actor-critic methods address credit assignment via a learned value model, critics are largely abandoned in LLM RL because they are difficult to train reliably and rarely justify their cost. We revisit value modeling and identify two root causes of critic failure: a) squared-error regression conflicts with cross-entropy pretraining, failing to leverage pretrained representations, and b) under proximal policy updates, small value drift is buried in large return variance, corrupting the critic online. To address both, we propose Proximal Actor-Critic (PAC), which pairs a pretraining-aligned binary cross-entropy objective with proximal online critic regularization. This regularization reduces in closed form to value-space smoothing, suppressing return noise without letting estimation errors compound. Changing only a few lines of code at zero overhead over PPO, PAC scales critics reliably from 0.6B to 32B, tracks the evolving policy online, and unlocks aggressive bootstrapping. On multi-turn search, PAC accelerates training over GRPO with up to $3.7\times$ higher sample efficiency and $2.4\times$ end-to-end wall-clock speedup. Surprisingly, PAC also learns distinct policy behavior, improving accuracy by +3.3 points in-distribution and +7.4 points zero-shot out-of-distribution while generating $3.1\times$ fewer tokens and 26% fewer tool calls. These gains emerge only when bootstrapping on our pretraining-aligned critic, introducing a favorable bias that we hypothesize stems from pretrained prior regularization against reward misspecification. Our results challenge prevailing skepticism toward value models, unlocking fine-grained credit assignment for efficient and generalizable LLM RL.

---


### 402. [Learning Editorial Decisions as Executable Caption Programs for Unscripted Entertainment](https://arxiv.org/abs/2612.10873)

**<font color=#1a73e8>作者：</font>** Oh Hyun-Bin, Kazuki Shimada, Yuhta Takida 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> In unscripted entertainment, editors add on-screen captions to convey dialogue, emphasize reactions, and comment on events. Producing these captions is labor-intensive: editors must repeatedly select moments, write the text, and coordinate its display times and visual appearance. We present a framework that learns to make these decisions from what participants say and do, how events unfold, and where people appear on screen. The model outputs a caption program: a set of instructions specifying what each caption says, when it appears, and how it is displayed. We construct training pairs by recovering caption programs from edited videos and removing those captions and graphics to obtain caption-removed inputs. Trained on these pairs, an audiovisual multimodal large language model (MLLM) first predicts caption wording and display times and then their appearance from video, audio, timestamped transcripts, and information linking speech to visible participants. A deterministic renderer draws the predicted program on the input video, producing editable caption tracks without generating new footage. On held-out episodes of Korean and Japanese entertainment shows, our model outperforms transcription-based captioning, zero-shot MLLMs, and editing agents in caption wording, display times, placement, size, and color. Code will be released.

---


### 403. [PATHOS: Evaluating Emotional Narration in LLM-Generated Long-Form News](https://arxiv.org/abs/2612.10880)

**<font color=#1a73e8>作者：</font>** Yushan Wei, Yimeng Chen, Jen-tse Huang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> As large language models (LLMs) become embedded across news production and distribution, including writing, editing, agentic journalism, and recommendation systems, they increasingly shape the emotional framing through which news influences public perception and interpretation. We introduce PATHOS, which evaluates emotional narrative in long-form LLM-generated news by combining a controlled, event-matched news corpus and generation protocol, a two-track affective evaluation framework, and segment- and article-level narrative measures. We evaluate six frontier LLMs across nine news topics and two information conditions, comparing 1,080 generated articles with 90 human-written references. Results show that LLM-generated news positions its reader at a greater emotional distance from the reported event than human reporting, with GPT-5.4 the most distant and Qwen3-Max the closest. LLMs also shift arousal peaks earlier in the article and draw on fewer dominant-emotion categories, but these differences in emotion dynamics are model-specific, with GPT-5.4 showing the strongest categorical narrowing. A factual-enrichment ablation reduces reader emotional distance but leaves the structure of emotion dynamics largely unchanged. These findings argue for treating emotional narrative as a first-class dimension in the evaluation and design of LLM-mediated news systems, particularly in how such systems position readers toward reported events.

---


### 404. [ProxyEditor: Learning Task-Agnostic Video Editing via Edit-Local Executable 3D Proxies](https://arxiv.org/abs/2612.10888)

**<font color=#1a73e8>作者：</font>** Yuanhong Zheng  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> While modern video editors reliably handle conventional spatial and appearance edits, even frontier closed-source systems struggle on harder tasks requiring temporal choreography, causal reasoning, or reference-guided structural transfer. End-to-end text-to-pixel editors entangle spatio-temporal planning with pixel synthesis, impeding multi-step motion and 3D physical changes from text alone. We present ProxyEditor, which decouples planning from rendering via executable 3D visual proxies: a multimodal coding agent plans timing, motion trajectories, physical contacts, and target geometry in explicit 3D code, rendering a proxy video conditioning a pretrained video generator for photorealistic, source-consistent synthesis. Rather than reconstructing full 3D scenes, which is redundant and cost-prohibitive for source-grounded editing, we leverage the source video's invariant appearance to model only the edit-local structural delta. We therefore design a structured Edit-Local Proxy Compiler via a plan-compile-verify-patch pipeline cutting proxy cost over 20x below full-scene reconstruction, paired with a video generator adapted for structural rendering. Trained solely on temporal corpus ProxyTemp-5K, ProxyEditor improves open-weight INT8 MiniMax-H3 on OmniEdit-Bench by 27.2% overall, 93.2% on temporal, and zero-shot by 45.8% on reasoning and 25.1% on reference, surpassing commercial editors including MiniMax-H3 (Proprietary), Wan 3.0, and Seedance 2.5. Rather than scaling multi-domain corpora per task, our results point to a modular paradigm where low-cost 3D programs handle open-world planning and a video generator learns general structural rendering once.

---


### 405. [From Global to Dense Representational Convergence: Shared Semantic Geometry Simplifies Vision-Language Connection](https://arxiv.org/abs/2612.10897)

**<font color=#1a73e8>作者：</font>** Giordano Cicchetti, Eleonora Grassucci, Danilo Comminiello  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recent work on representational convergence suggests that independently trained vision and language models can develop similar semantic geometries despite differing modalities and training objectives. Existing studies, however, have mainly examined global image and sentence embeddings. In this paper, we ask whether this convergence also emerges in the dense patch representations of vision transformers. Using images with detailed pixel annotations, we capture how a broad range of concepts is organized in the dense vision space and compare this structure with the corresponding text representations. Interestingly, we find substantial alignment at this level as well, with consistently stronger alignment for larger and more recent vision and language models. Furthermore, we learn linear mappings between the vision and text representation spaces to exploit the consequences of this compatibility. Better-aligned spaces are easier to connect: their mappings are more accurate, require fewer training concepts, and perform better in downstream tasks. Specifically, stronger intrinsic alignment is associated with greater generalization to held-out categories in cross-modal retrieval, higher mIoU in text-guided semantic segmentation, and higher scores in zero-shot image captioning. Altogether, these findings extend evidence of representational convergence from global embeddings to spatially grounded concepts and link intrinsic alignment to easier cross-modal mapping and better downstream performance.

---


### 406. [DiscoMol: A Novel Meta-Learning Framework for Discovering Training Rules of Molecular Property Predictors](https://arxiv.org/abs/2612.10898)

**<font color=#1a73e8>作者：</font>** Zhengjie Nie, Xuhan Liu, Hui Wang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Molecular property prediction (MPP) is fundamental to drug discovery but is often constrained by sparse and imbalanced data. Current approaches usually rely on large-scale pretraining, domain-specific models, or large language models, whereas learning effective optimization strategies directly from limited downstream data remains underexplored. Although meta-learning paradigms excel at rapid adaptation under data scarcity, their direct application to MPP often triggers label memorization rather than molecular feature learning. To overcome these limitations, we propose DiscoMol, a meta-learning framework capable of discovering update rules for molecular property predictors. DiscoMol combines traditional molecular features with task-specific graph neural network (GNN) representations to construct a multimodal feature space for base multilayer perceptron learners. Furthermore, it redesigns task formulations, sampling strategies, and feedback mechanisms to transform the MPP task into a bilevel meta-learning problem. Here, the inner loop trains base learners via targets generated by a meta-network based on long short-term memory (LSTM), while the outer loop optimizes this meta-network as the learned update rule for the subsequent fast training of newly initialized predictors. We further replace the learner architecture with GNNs and investigate multi-task meta-training, in which task identifiers and task-balanced sampling allow one shared update rule to learn across multiple molecular property datasets. Experiments on the MoleculeNet benchmark show that DiscoMol achieves competitive performance without large-scale external datasets or massive pre-trained models. These results further indicate that the effectiveness of our framework depends on the learner architecture and task composition, supporting meta-learned optimization as a practical direction for MPP.

---


### 407. [Mathes: Multi-Agent Tool Harness Framework with Evolving Strategies for Agentic Single-view 3D Reconstruction](https://arxiv.org/abs/2612.10899)

**<font color=#1a73e8>作者：</font>** Cheng Wan, Yongsen Mao, Zhiyang Dou 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Coding agents have demonstrated strong 3D generation capabilities, yet accurate single-view 3D scene reconstruction remains a challenge. Their reconstruction decisions primarily rely on 2D observations, leading to frequent spatial inconsistency, missing details, and physical implausibility. Specialized 3D modules can help bridge this 2D-3D gap. However, existing methods often confine coding agents to limited stages of predefined 3D pipelines, severely limiting agents' capability. To address these limitations, we propose Mathes, a multi-agent harness framework that enables coding agents to flexibly orchestrate 3D modules and improve their use through experience. Specifically, 3D subagents autonomously orchestrate standardized 3D tool bricks into executable pipelines, review their results, and return reliable 3D evidence to the main agent, reducing tool orchestration overhead. Meanwhile, we design an evolving advisor to abstract past reconstruction issues and repair outcomes into reusable strategies, guiding agents to prioritize promising repairs. Extensive experiments on Mathes-Bench demonstrate that Mathes outperforms GPT-6 Astra across multiple metrics and generalizes across foundation models and consistently outperforms different coding harnesses.

---


### 408. [StreamScribe: Streaming Audio-Visual Dense Video Captioning for Long Videos](https://arxiv.org/abs/2612.10902)

**<font color=#1a73e8>作者：</font>** Yuancheng Wei, Linli Yao, Lei Li 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Despite recent advances in audio-visual dense video captioning (DVC), existing benchmarks and methods remain largely restricted to short clips under five minutes. However, real-world videos often last much longer with continuous visual and auditory events, leaving long-form audio-visual DVC systematically unassessed. To bridge this gap, we introduce LongAVCap-Bench, a benchmark comprising 260 long audio-visual videos (154.7 hours total, averaging 35.7 minutes) with human-verified checklists, evaluated by SODA_m for content coverage and multi-scale Fluency for discourse coherence. Beyond evaluation, scaling existing models to long videos faces a fundamental dilemma: full-context processing either exceeds context limits or degrades caption quality due to attention dilution over excessive tokens, whereas sparse sampling inevitably misses events and details. To overcome this challenge, we propose StreamScribe, a streaming framework that processes incoming streams frame by frame and emits segment captions at detected semantic boundaries. StreamScribe couples Streaming DVC Inference to maintain a bounded, reusable KV cache over long streams with Stream-Consistent Training to align training context with streaming inference. Extensive experiments demonstrate that StreamScribe achieves state-of-the-art performance, surpassing Gemini 3.6 Flash, while its generated dense descriptions benefit downstream video question answering and generalize across diverse backbones.

---


### 409. [Executable Ontology: Assessing Applicability Limits on a Complex Temporal Task](https://arxiv.org/abs/2612.10909)

**<font color=#1a73e8>作者：</font>** Alexander Boldachev  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> The aim of this work is to demonstrate that executable ontologies (using the boldsea system as an example) are applicable to a complex temporal task typically addressed with specialized software. boldsea is an event-based engine designed to interpret executable models of business logic written in the declarative language BSL (boldsea Semantic Language). The task was selected from clinical practice for its high complexity and formal verifiability: from a stream of records that arrive late, the system must recognize two diseases and the link between them, revising conclusions it has already made. All the stated requirements are implemented in BSL models without domain-specific operators and without an external solver. The results were verified on the open MIMIC-IV Demo dataset and on synthetic patient histories. The BSL solution is compared with alternative implementations of the same task and with competing classes of technology. The advantages, limitations and computational cost of the approach are stated. The models, scripts and checks were written by LLM agents. This is an engineering study: it assesses the expressiveness of BSL and whether the requirements can be met on real data streams, not the clinical validity of the diagnoses.

---


### 410. [MemMESC: An Emotional Schema Memory Framework for Multimodal Emotional Support Conversation](https://arxiv.org/abs/2612.10920)

**<font color=#1a73e8>作者：</font>** Bojun Jin, Geng Tu, Taiyu Niu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Multimodal Emotional Support Conversation (MESC) aims to alleviate emotional issues by generating supportive and context-aware responses tailored to the client. Cognitive schema theory suggests that emotional issues are usually shaped by influential past events, significant people, and their interactions, which are gradually revealed throughout long-term conversation histories. However, existing methods typically generate responses based on current or short-term contexts, neglecting the client's long-term historical information. Furthermore, existing dialogue memory frameworks are primarily designed for general open-domain conversations, failing to capture these emotionally influential factors essential for effective MESC. To address these issues, we propose MemMESC, a novel emotional schema memory framework for MESC. We maintain a dynamic emotional schema memory bank (ESM) that organizes the client profile, important relationships, influential events, and their interactions within a coherent network. An ESM manager is trained to select appropriate ESM management skills, acting as guides for LLMs to generate schema-editing actions to update memories. An ESM management optimization module is further introduced to optimize the ESM manager and continuously evolve those ESM management skills, enhancing the system's ESM management capabilities. By retrieving relevant memories from the ESM, the system can produce more context-aware, tailored, and emotionally supportive responses. Extensive experiments on the MESC dataset demonstrate that MemMESC outperforms various baselines, validating its effectiveness.

---


### 411. [Mind the Gap: Isolating, Assessing and Improving Cross-Variate In-Context Learning for Multivariate Time-Series Foundation Models](https://arxiv.org/abs/2612.10921)

**<font color=#1a73e8>作者：</font>** Xiaokun Zhu, Felix Loth, Jens U. Brandt 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Multivariate Time-Series Foundation Models (TSFMs) are credited with cross-variate In-Context Learning (ICL), yet forecasting benchmarks cannot isolate it: they score within-variate extrapolation (a model's "X-mind") and cross-variate ICL (its "Y-mind") jointly, so neither success nor failure can be clearly attributed. We bridge this evaluation gap with the Noise Test, which silences the X-mind by construction, and Nowcasting, a practical task that carries the question to real data through disjoint contexts. Applied to five multivariate TSFMs, they expose a capability gap: Y-mind skill varies by two orders of magnitude across models, and no model is robust, with largely shared shortfalls in brittleness to distribution shift and lags, and easy preemption by the X-mind. A simple NaN-delimiter strategy makes Nowcasting accessible without retraining, but its gains stay bounded by these limitations. We trace them to a methodological gap, training pairs cut adjacently from a single recording, and show that continued pre-training of Chronos-2 on synthetic data improves it on all four Nowcasting test cases, by 7-40% in relMAE, at almost no cost to its forecasting performance.

---


### 412. [PR-Agent: A Collaborative Multi-Agent System with Proposal-to-Resolution Reasoning for Few-Shot Medical Image Segmentation](https://arxiv.org/abs/2612.10922)

**<font color=#1a73e8>作者：</font>** Zijie Shen, Aiwen Liu, Ahmad Muhammad 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Few-shot medical image segmentation (FSMIS) aims to segment unseen targets from only a few annotated examples. Existing training-free methods primarily rely on visual correspondence to transfer support annotations, making them vulnerable to appearance variations and visually similar distractors. Although multimodal large language models (MLLMs) provide semantic reasoning capabilities, directly applying them to training-free FSMIS is often unstable and susceptible to hallucinations. To address these limitations, we propose PR-Agent, a training-free collaborative multi-agent framework based on proposal-to-resolution reasoning. Rather than making open-ended spatial predictions, PR-Agent constructs compact slice and point proposals from support-guided visual evidence and employs MLLMs to resolve them through constrained reasoning. Four specialized agents collaborate on key-slice selection, target localization, segmentation, and verification. A verification-driven feedback mechanism further evaluates segmentation quality and support--query semantic consistency, enabling unreliable predictions to be iteratively corrected before error propagation. Extensive experiments on eleven tasks across three medical image datasets demonstrate that PR-Agent achieves state-of-the-art overall performance among training-free FSMIS methods and substantially outperforms existing MLLM-based segmentation agents.

---


### 413. [When Momentum Becomes Stale: Avoidable Forgetting in Muon at Language Model Data Switches](https://arxiv.org/abs/2612.10927)

**<font color=#1a73e8>作者：</font>** Yanxi Xu, Geng-Ming Jiang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Staged pretraining changes the data mixture at known boundaries, but the optimizer's momentum still summarizes the previous mixture. We study what this stale momentum does under Muon when a data source is removed. Its share of the update input decays geometrically, but its effect on the update lasts far longer: ten updates after a web-to-Python switch at width 2048 the stale part is about a third of the input yet changes the update by about the update's full norm, whereas under normalization alone its effect would stay at its input share. In our main configuration Muon also forgets the removed web text more than AdamW at equal progress on code. We trace the persistence to Muon's orthogonalization: finite Newton-Schulz iteration saturates the response to strong stale directions, so the stale contribution stays long while the stale input shrinks, and a proposition for orthogonal blocks makes the linear and saturated regimes precise. Interventions support this account. In four models, shrinking the stored momentum is much weaker than shrinking its contribution to the update, and a pre-registered counterfactual that changes only how fast the stale contribution's length decays recovers about 60% of the benefit of clearing. In practice, clearing only Muon's matrix momentum at the switch, a known zero-cost operation, lowers endpoint web loss by about 0.13 nats per token without hurting code loss and holds on public checkpoints from 360M to 7B parameters, most clearly when a source is removed completely. Automatic detection of the switch failed, so the remedy applies at known boundaries. The main claims rest on pre-registered tests; Appendix A lists every registered decision, including the failed ones.

---


### 414. [Meta-Learning for Token-level Visual Evidence Selection in On-Policy Self-Distillation](https://arxiv.org/abs/2612.10933)

**<font color=#1a73e8>作者：</font>** Shouang Wei, Shuzhen Bi, Renzhong Li 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recent studies use on-policy self-distillation (OPSD) to address the tendency of multimodal large language models (MLLMs) to overlook critical local details by giving teachers privileged inputs via pixel-level operations such as cropping and magnification. However, constructing evidence from contiguous regions includes irrelevant content and does not assess whether evidence improves learning. We propose TROVE, a meta-learning framework for token-level visual evidence selection. A question-conditioned visual evidence router assigns continuous weights to tokens from local views, constructing more targeted privileged evidence for teacher supervision. Since visual relevance does not necessarily imply effective supervision, we introduce bilevel optimization to align evidence selection with gains in student performance. In the inner loop, the evidence-enhanced teacher supervises the student through OPSD along student-generated trajectories. In the outer loop, two virtual distillation updates start from the same student state, with the teacher receiving or withholding selected evidence. A causal contrast loss on correct-answer probabilities and an answer cross-entropy loss, evaluated on a separate batch, jointly optimize Router through virtual updates. Alternating student and router updates progressively refine evidence selection and teacher supervision, helping the student better exploit critical visual details. TROVE achieves average accuracies of 81.49\% across six visual understanding benchmarks and 88.41\% across four out-of-distribution (OOD) benchmarks, exceeding the SOTA baseline by 1.81 and 2.31 percentage points, respectively. Ablation studies confirm the effectiveness of core components. Code is available at this https URL.

---


### 415. [JudgeFolio: Weighting LLM Judges Like a Portfolio with Training Priors Across Labeling Budgets](https://arxiv.org/abs/2612.10937)

**<font color=#1a73e8>作者：</font>** Chao Li, Yong Guan, Yingying Yu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> LLM judges that label items in place of human annotators are usually weighted equally, or by their accuracy on a few hand-labeled items. We cast judge weighting as a portfolio problem. Each judge is an asset whose return on an item is its correctness (1 or 0) minus the chance level. We propose JudgeFolio, to our knowledge the first method that selects and weights LLM judges by maximizing the Sharpe ratio of this portfolio, whose denominator grows when judges err together. The mean and covariance of judge returns are poorly estimated from a few labeled items, so JudgeFolio takes a training prior for each from historical tasks. The skill prior transfers only the part of a judge's historical accuracy not explained by agreement with the judges' majority vote; the correlation prior is the average correlation of judge returns. Both carry less weight as more items are labeled. JudgeFolio-1 is a simplified version with closed-form weights from first moments. With 30 frontier LLM judges, 197 training tasks, and 35 test tasks from 32 new data sources, the median Sharpe gain of both versions over equal weights, one-coin, the best single judge, and Dawid-Skene is positive at every labeling budget, and significant except against one-coin (JudgeFolio-1 significant at 17 of 19, JudgeFolio at 5). With 100 labeled items, JudgeFolio lowers the weighted-majority error rate by 11.5% relative to equal weights. Its aggregated labels then rank models at a Kendall correlation of 0.639 with the true ranking, against 0.310 for equal weights. JudgeFolio-1 matches one-coin in median Sharpe at 5, 10, and 20 labeled items with 38-43% fewer labels. With up to 50 labeled items the two versions are close; with 200 or more, JudgeFolio is significantly higher.

---


### 416. [Full-parameter Extraction of GPT-2](https://arxiv.org/abs/2612.10948)

**<font color=#1a73e8>作者：</font>** Shi Tang, Sunan Wang  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> We extract GPT-2 small, with 124 million parameters, twelve blocks, 144 attention heads and \(36{,}864\) GELU neurons, using \(7.5\times10^{8}\) queries and about 15 hours on one NVIDIA A100 GPU. In each query, the attacker chooses the input vectors after the embedding layer and receives the float64 logits at the last position. The extraction is functionally equivalent: it recovers all parameters of the model in canonical form, including the readout for all \(50{,}257\) tokens and all \(1{,}024\) position vectors, with every head and neuron in its correct block. The relative errors of the parameters are at most \(5.5\times10^{-7}\) for the heads and \(8.7\times10^{-5}\) for the neurons. On \(204{,}800\) positions of real text, the extracted model predicts the same next token as GPT-2 small at every position, and the perplexities of the two models, both \(29.02\), differ by a relative \(2.2\times10^{-7}\).

---


### 417. [ADAGE: Automated Discovery of Auto-Bidding via Blueprint Graph Evolution with a Wiki Knowledge Base](https://arxiv.org/abs/2612.10949)

**<font color=#1a73e8>作者：</font>** Binbin Zuo, Hao Zhao, Liang Wu 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Auto-bidding requires sequential decisions under limited budgets, and developing effective algorithms remains labor-intensive. LLM-based approaches can automate this process by treating each algorithm as a candidate and evolving candidates across generations. Existing methods, however, usually evolve source code directly, requiring every design change to be implemented as executable code. Moreover, knowledge from different search branches is not systematically organized, making prior search experience difficult to reuse. To address these limitations, we present ADAGE, the first end-to-end application of LLM-driven algorithm discovery to auto-bidding. ADAGE treats the blueprint graph itself as the evolutionary candidate, integrating a meta-and-design description with a computation graph. The meta-and-design description guides modifications to computational operators and their connections at the graph level. By linking design rationale with graph modifications, blueprint graphs provide a structured interface for the Wiki to distill evolutionary experience into reusable algorithmic knowledge for subsequent candidate generation. Across two core auto-bidding tasks, the best discovered bidding policy improves total gross merchandise value (GMV) by 3.1%, while the best environment model reduces mean absolute error (MAE) by 28.3% relative to corresponding task-specific baselines. An 11-day online A/B test further achieves a 3.25% increase in ROI and a 6.67% increase in GMV. Project blog is available at this https URL.

---


### 418. [CrossReplay: Prefix Caching Across Hybrid Language Models](https://arxiv.org/abs/2612.10955)

**<font color=#1a73e8>作者：</font>** Zimo Zhang, Yirui Liu, Zhan Qin 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> In multi-agent workflows, transferring internal states during cross-model communication can spare the receiving model from repeating prefill over context already processed by the sender. For hybrid models, however, existing transfer methods require recurrent states that may be unavailable at intermediate prefix boundaries. We present CrossReplay, to our knowledge the first framework for cross-model prefix caching in hybrid models that reconstructs the recurrent cache on demand at matched prefix boundaries without stored checkpoints. CrossReplay exploits heterogeneity in model computational cost and task accuracy by jointly designing what to transfer and where to reconstruct. Source Replay replays sparse hidden anchors on the source model, then transfers and maps the resulting recurrent cache state. Target Replay transfers the selected anchors, maps them into the target model's hidden space, and replays them on the target. Across seven long-context tasks on Qwen3.5 4B<->9B, the two paths achieve median utility of 98.8-99.8% for 4B->9B and 94.5% for 9B->4B relative to full target prefill. With source caches available, reconstruction of synthetic 64K-token prefixes achieves 91-98x and 68-73x speedups in cache-ready latency over target prefill in the two directions, respectively.

---


### 419. [RIVEL: From Intervention Responses to Visual Evidence for Frozen Vision-Language Models](https://arxiv.org/abs/2612.10960)

**<font color=#1a73e8>作者：</font>** Chao Huang, Maodong Wu, Jinyi Xu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Fine-grained visual question answering requires locating question-relevant regions and interpreting local details in their scene context. A vision-language model's internal response to an input intervention offers a localization cue, but its magnitude reflects sensitivity to the perturbation. We study how to use this signal to select evidence regions and organize them for answering. We introduce RIVEL, a training-free inference method that uses the same frozen vision-language model to locate evidence and answer questions. RIVEL intervenes on semantic spans of the question and generates multiscale region proposals from the resulting visual feature responses. To establish a reference for local responses, it applies the same feature perturbation to each candidate region and its geometrically matched controls, then compares the model responses to select evidence. It then extracts local detail views from the source image and, when multiple regions must be examined together, constructs a contiguous view that preserves their relative layout. These views let the model answer using both local details and spatial context. RIVEL improves answer accuracy on V*Bench and HR-Bench across multiple backbones. With Qwen3-VL-8B, it improves V*Bench accuracy by 8.38 percentage points over direct answering and by 2.10 percentage points over HiDe, the strongest baseline under the same evaluation protocol.

---


### 420. [GUAVA: GUiding Adaptation to Virtually Any Modality](https://arxiv.org/abs/2612.10961)

**<font color=#1a73e8>作者：</font>** Michelle Li, Milan Ganai, Marco Pavone  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> The physical world contains a wide range of modalities that are largely absent from foundation model pre-training, many of which may never be represented in internet-scale datasets. While modern foundation models have demonstrated increasing effectiveness in limited-data settings, it remains unclear whether these capabilities extend beyond text and images. To this end, we investigate modality onboarding, the adaptation of pre-trained models to novel input and output spaces. We specifically study how to best use the weights of a large pre-trained model to improve performance on low-data prediction challenges. Our study focuses on five such modalities: force, embodied navigation, EMG to pose, olfaction, and molecular toxicity. We systematically compare in-context, parametric, and agentic harness methods alongside specialist baselines across data budgets ranging from as few as 16 examples to full datasets. We find that leveraging the general knowledge of foundation models is not straightforward when inputs are unfamiliar. Across modalities, in-context methods alone provide limited benefits, while parametric methods and agentic harnesses enable substantially stronger adaptation. We also study scaling curves to quantify how difficult it is to learn each modality and how data-efficiently each method learns, and then identify specific design choices that facilitate onboarding new modalities. Together, these findings provide practical guidance for GUiding Adaptation to Virtually Any (GUAVA) new modality. More broadly, we view modality onboarding as a promising path toward foundation models that keep learning after training. As LLMs increasingly become the common interface to new sensors and data sources, the ability to adapt in a data-efficient manner to previously unseen modalities could be central to building general-purpose intelligent systems.

---


### 421. [Structured Intervention Modeling and Reinforcement Alignment for Cognitive Behavioral Therapy Counseling](https://arxiv.org/abs/2612.10964)

**<font color=#1a73e8>作者：</font>** Wenjie Zheng, Qiming Xie, Jianfei Yu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Amid persistent shortages in mental health services, large language models (LLMs) have emerged as promising tools for psychological counseling support. However, achieving principled, framework-aligned counseling remains challenging: existing LLM-synthesized datasets lack situational fidelity and professional intervention annotations, while standard prompting or supervised fine-tuning alone struggles to internalize structured therapeutic decision-making. To address this gap, we construct CBTDialog, a counseling dialogue dataset focused on Cognitive Behavioral Therapy (CBT), curated from recorded human-to-human counseling sessions and clinical teaching demonstrations and containing 81,486 utterances across counselor-client dialogues. Grounded in an authoritative CBT assessment tool and textbook, we provide a structured intervention annotation schema comprising two complementary dimensions: CBT skills capturing intervention goals and dialogue strategies describing how these goals are pursued. Building on this structured representation, we develop CBT-Counselor, a counselor model trained via two-stage supervised fine-tuning and reinforcement alignment to explicitly plan and constrain generation under CBT principles. Experiments validate the effectiveness of our approach in improving both CBT intervention competence and counseling response quality.

---


### 422. [Unlocking Native Fine-Grained Controllability for Token-Efficient Reasoning in LLMs and MLLMs](https://arxiv.org/abs/2612.10965)

**<font color=#1a73e8>作者：</font>** Weiyang Huang, Xuefeng Bai, Kehai Chen 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Reasoning difficulty varies across tasks and evolves during problem solving, yet LLMs and MLLMs typically offer only coarse, preset modes, with finer-grained control often incurring additional post-training or supervision-construction costs. In this work, we reveal and harness native fine-grained controllability in existing models for token-efficient reasoning. Specifically, we find that a pre-inserted reasoning-termination boundary shapes subsequent reasoning behavior, and that selectively masking the model's attention to this boundary enables explicit, fine-grained adjustment of reasoning effort without parameter updates. This controllability is observed in LLMs and MLLMs across multiple model scales, including both full-attention and hybrid-attention architectures. Building on these findings, we establish an explicit reasoning-effort control interface, on which we build uncertainty-driven, step-level effort allocation at test time and structured effort-diverse rollout sampling for reinforcement learning. Experiments across 13 model configurations and 8 benchmarks show up to 77.6% fewer tokens than native thinking, with mean relative token reductions of 32.9% and 35.4% and accuracy gains of 2.3 and 0.4 percentage points in textual and multimodal reasoning, respectively. Our rollout strategy further improves AIME24/25 accuracy by 1.7 percentage points on average over existing RL baselines while generating fewer tokens. Our code is available at this https URL .

---


### 423. [EvoSVA: Evolutionary SVA Generation via Skill Learning from Verification Trajectories](https://arxiv.org/abs/2612.10971)

**<font color=#1a73e8>作者：</font>** Wenbin Che, Hongce Zhang  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Assertion-based verification (ABV) is widely used to verify the intended behavior of hardware designs. However, writing high-quality SystemVerilog Assertions (SVAs) remains labor-intensive and requires expertise in RTL semantics, temporal reasoning, and formal verification. Existing LLM-based methods typically rely on one-shot generation or local repair, often producing assertions that are syntactically valid and formally provable but remain vacuous, exhibit weak connections to the design, or contribute little to coverage improvement. We present EvoSVA, a skill-learning multi-agent framework for evolutionary SVA generation. EvoSVA decomposes RTL specifications into verification obligations, generates diverse candidate assertion sets, evaluates them using syntax checking, formal verification, and coverage feedback, and promotes the most effective candidate across evolutionary rounds. It further distills promoted, failed, and non-promoted trajectories into reusable skills that guide subsequent generation. Experiments on multiple real-world designs demonstrate that EvoSVA achieves high syntactic validity and proof success rates while attaining extensive verification coverage. Code is available at this https URL.

---


### 424. [Hands-on Policy Distillation for Diffusion](https://arxiv.org/abs/2612.10977)

**<font color=#1a73e8>作者：</font>** Kuanning Wang, Tianyi Xu, Chuyu Shen 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We study cross-space long-trajectory distillation, a setting that has received limited research attention despite its substantial potential to advance diffusion models across both pretraining and post-training. In this setting, diffusion students inherit generative skills from pretrained teachers while preserving their original sampling schedules. Nonetheless, backpropagating supervision from generated samples through long denoising trajectories remains challenging, as increasing computation alone does not ensure steady convergence, a limitation also well known in Reinforcement Learning (RL) when optimizing rewards on final outputs. We present Hands-on Policy Distillation (HOPD), which achieves stable learning even with a small backward budget by matching distributions in teacher space. At its core is Additive Jump Backpropagation (AJB), a novel method that approximates trajectory outputs with bounded error using sparsely selected rollout steps and propagates supervision through independent local gradients. Moreover, AJB extends to and improves conventional step distillation and RL. Experiments demonstrate effective knowledge transfer even between vastly different models, e.g., from 22B LTX-2.5 to a 1.3B Wan2.1 student. Notably, incorporating HOPD during pretraining boosts the GenEval score to 66.55% in just 9 additional GPU-hours, while standard pretraining from the same checkpoint hovers around 37.73% despite about ten times as much compute. Our project page is available at this https URL

---


### 425. [Echo Distillation: Language Model Self-Improvement with Repeated Teacher Prompts](https://arxiv.org/abs/2612.10980)

**<font color=#1a73e8>作者：</font>** Deniz Özcan  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Repeating a prompt can improve a language model's predictions, at the cost of a longer input at inference. We test whether a frozen model's predictions under prompt repetition provide better fine-tuning targets for a student that receives a single copy. Echo Distillation uses the same checkpoint as a frozen teacher and as the starting point for a LoRA student. The teacher sees two copies of each training prompt, while the student sees one copy during both fine-tuning and evaluation. A matched student learns from targets generated by the same teacher with one copy. On Qwen3.5-4B, Echo improves exact match by 6.8--12.6 percentage points over this control across five synthetic list retrieval tests. The NameIndex gains replicate on two additional checkpoints. Using 1,536 arithmetic questions written and answered by the same model, Echo raises shortanswer accuracy over the frozen single-copy checkpoint from 60.40% to 65.60% on SVAMP and from 23.67% to 37.89% on MultiArith. The corresponding gains over the matched student are 4.93 and 13.94 points. On standard five-shot GSM8K, Echo shows no clear advantage over the control with either GSM8K or ASDiv training questions. Some non-arithmetic comparisons favor the control. Prompt repetition can support taskspecific self-improvement while preserving the original input at deployment. Its value depends on the task and evaluation protocol.

---


### 426. [Auditing and Extending Constant-Memory Hybrid Reasoning Models: Theory, Intervention-Based Diagnostics, and Transactional Serving on EdgeRock-4B](https://arxiv.org/abs/2612.10981)

**<font color=#1a73e8>作者：</font>** Yang Xiao  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We audit EdgeRock-4B, a hybrid reasoning model with bounded per-sequence history. We account for $372{,}310{,}272$ RMA parameters and $97.76$ MiB of persistent history under the audited 16-bit recurrent-state configuration. For immutable scores we derive a top-$K$ merge invariant and a nondecreasing full-bank threshold. We characterize null-slot mass and the absence of an LM gradient through discrete index selection alone. In five paired CPU runs on synthetic labels, auxiliary ranking improved held-out ranking accuracy by a mean of $47.17$ percentage points after 25 updates. We provide intervention probes for variable binding. Reanalysis of 29 published benchmarks yields eight gains and 21 declines, without isolating the effect of RMA. On one H100, median output rates were $205.04$ and $8{,}026.03$ tokens/s at batch sizes 1 and 512 for the $4\mathrm{K}+2\mathrm{K}$ workload. One HTTP comparison gave a cold-to-warm latency ratio of $1.26$. In a separate unequal-length trial, speculative decoding had higher observed decode cost per emitted token. Full-scale retraining and mechanism attribution on the published binding set remain open.

---


### 427. [TRACE: Training-Free Visual Anomaly Detection and Root-Cause Explanation for Multivariate Time Series](https://arxiv.org/abs/2612.10987)

**<font color=#1a73e8>作者：</font>** Shashank Mishra, Anasuya Chattopadhyay, Hans Schotten 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multivariate time-series anomaly detection requires identifying not just unusual temporal patterns but deviations in the relationships among variables. Existing visual foundation-model approaches process variables independently or rely on fixed channel-wise renderings that obscure this joint structure; moreover, they focus predominantly on detection and offer limited support for explaining which variables are responsible for an alarm. We present TRACE, a training-free framework for multivariate time-series anomaly detection and root-cause explanation. TRACE introduces a dependency-aware trajectory rendering, a window-level adaptation of parallel coordinates: each timestep becomes one trace across variables ordered by their dependencies, so a window's joint states and cross-variable structure become a single image. A frozen vision encoder compares these renderings with normal reference patterns, enabling anomaly detection from normal reference data at inference, without task-specific training or encoder adaptation. Because the joint rendering that exposes cross-variable anomalies reduces per-variable spatial separability, TRACE decouples detection from explanation: it contrasts an anomalous window with its nearest normal reference and supplies visual and variable-wise deviation evidence to a frozen vision-language model for ranking likely responsible variables. On TSB-AD-M, TRACE achieves 0.436 VUS-PR, the best reported performance among multimodal methods, and delivers root-cause identification on SWaT and MSDS competitive with methods trained on those systems. These results indicate that, given the right rendering, frozen vision and vision-language models already suffice for accurate anomaly detection and actionable root-cause explanation.

---


### 428. [Recursive Task Evolution: Learner-Guided Task Construction for Terminal Agents](https://arxiv.org/abs/2612.10994)

**<font color=#1a73e8>作者：</font>** Derek Li, Shaopeng Guo, Chen Zhong 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Environment scaling expands the set of executable tasks available for training terminal agents. We introduce Recursive Task Evolution (RTE), which uses a model's attempts on existing tasks to decide what to build next. A terminal agent's attempts can reveal operations it misses and intermediate states where it could use more practice. RTE uses these signals to decide what new training tasks should require and where they should begin. Skill grafting adapts an existing task to require a skill the model struggles to apply, while state grafting builds a new task from an intermediate state the model reached. Tasks constructed in one round can seed the next. An Environment Builder implements each change, and a separate Verifier Author writes tests from the public instructions and the resulting environment. We perform two rounds of evolution and use a total of 5.8k reviewed trajectories for supervised fine-tuning. On Terminal-Bench 2.1, Qwen3.5-27B's pass@1 rises from 42.70% to 62.64% and its pass@4 from 61.80% to 76.40%.

---


### 429. [Optimizing LLM Personas for the Two-Agent Divergent Association Task](https://arxiv.org/abs/2612.11008)

**<font color=#1a73e8>作者：</font>** Hiroya Makino, Hiroyuki Sakai  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Effective persona assignment in multi-agent LLMs remains unclear, especially for creativity tasks. We study this question using a two-agent setting for the Divergent Association Task (DAT), in which two LLM agents interact over two rounds and the final response is scored. We search all 1,024 pairs of binary Big Five personas with Gemma 4 26B A4B using an adaptive best-arm identification race. The race identified 18 high-scoring candidates, in 17 of which the second agent had the same persona: extroverted, antagonistic, conscientious, emotionally stable, and open to experience. The identified candidates also scored significantly higher than the rejected candidates on Qwen3.6-35B-A3B and Claude Opus 5, the two most persona-sensitive among five additional LLMs.

---


### 430. [Large language model priors for small-sample mode choice modelling](https://arxiv.org/abs/2612.11017)

**<font color=#1a73e8>作者：</font>** Bowen Dong, Zhong Cao, Heng Du 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Limited human choice data can undermine prediction and preference estimation in mode choice models. This study examines whether choices generated by a large language model (LLM) can provide parameter priors that are updated with small human samples. We compare global borrowing (F) and group-selective borrowing (S) with a weak-prior baseline (W) using identical human observations in Swissmetro and a Chilean interurban survey. Both approaches reduce mean test log loss across 12 sample sizes from 20 to 200 respondents. At 20 respondents, reductions are approximately 3.4% in Swissmetro and 8.7% in Chile. Borrowing models with 20 and 35 respondents, respectively, match or improve on the mean prediction loss of W with 50 respondents, using 60% and 30% fewer human response sets. These efficiencies concern choice responses given available respondent profiles and travel scenarios. At 20, 35 and 50 respondents, all seven directly borrowed coefficient ratios in each case have lower root mean square deviations from full-training-pool estimates, although improvements in original utility coefficients vary. Global and group-selective borrowing have similar predictive performance. The findings show how generated choices can become adjustable behavioural information for mode choice estimation with limited human data, with potential applications in preparing and updating activity-based model parameters.

---


### 431. [CATS: Evaluating Agentic LLMs Without Rollouts via Capability-Aware Trajectory Scoring](https://arxiv.org/abs/2612.11019)

**<font color=#1a73e8>作者：</font>** Wenkai Chen, Tianshu Li, Wenyong Huang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Standard LLM agent evaluation relies on costly live rollouts that primarily capture coarse-grained agentic capabilities and are impractical for unadapted base models. Recent work replaces rollouts with static trajectory scoring via next-token prediction, yet still struggles with fine-grained capability diagnosis and evaluation efficiency. To bridge this gap, we introduce Capability-Aware Trajectory Scoring (CATS), a zero-rollout framework for efficient, fine-grained capability diagnosis across both instruction-tuned and base models. CATS localizes distinct capability spans offline in verified teacher trajectories, projects them onto each candidate model's tokens, and aggregates their next-token rank signals to quantify each capability. To bound prefill cost and improve efficiency, CATS employs span-anchored \emph{First-$k$} selection to evaluate the union of each capability's earliest $k$ evidence turns, scoring roughly one-tenth of turns while preserving diagnostic fidelity. On multi-turn agent tasks, CATS recovers the exact rollout ranking of seven cross-family instruction-tuned models and aligns closely across ten capabilities (macro Spearman $\rho = 0.975$), cutting total evaluation compute by over $30\times$. Across pre-training base checkpoints, it tracks capability-specific emergence and predicts downstream agentic potential, supporting practical pre-rollout screening.

---


### 432. [Remembering Is Not Being Right: Long-Horizon Agents Hold State but Do Not Check It](https://arxiv.org/abs/2612.11030)

**<font color=#1a73e8>作者：</font>** Haoyu Wang, Zhiyu Yang, Zhen Wang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Language agents are now given work that runs far longer than one context window. Such work depends on state, what has been received, decided and promised so far, and agent systems hold it by compacting the context and by letting the agent write files. Whether held state stays correct is hard to study: in existing long-horizon benchmarks a failure may come from a hard step or from wrong state, and worlds that react to the agent leave no matched runs to compare. We present Vendor Onboarding, a scalable, controllable testbed in which every step is easy on its own, the amount of state is set by parameters, and a fixed stream of events gives every action a reference. Evaluating four frontier models in four agent harnesses, we find two failure patterns: one model misses required actions as its context grows, and the others act on wrong values, some from records and programs they wrote themselves. Controlled interventions show that compaction ends the first pattern but leaves the second, and that an agent follows its own record even after the record is silently edited. These results indicate that harnesses should check the state an agent holds against its source, not only preserve it.

---


### 433. [TAIL: Efficient Task-Specific Fine-Tuning Data Selection via Token-Level Attention-Guided In-Context Learning](https://arxiv.org/abs/2612.11042)

**<font color=#1a73e8>作者：</font>** Kaiyuan Tian, Linbo Qiao, Gongqingjian Jiang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Task-specific fine-tuning improves the practical utility of large language models, but training on the full task dataset can be computationally expensive. Data selection aims to reduce this cost while preserving downstream performance by selecting a compact training subset. However, existing methods often rely on costly procedures, whose overhead can offset or even exceed the savings from reduced fine-tuning. To reduce selection overhead while preserving the benefits of data selection, we introduce TAIL, an efficient task-specific fine-tuning data selection framework based on **T**oken-level **A**ttention-guided **I**n-context **L**earning. TAIL scores each candidate sample by comparing the target model's teacher-forced log-likelihood of a query response with and without the candidate as a demonstration. This forward-only comparison utilizes in-context learning as a probe to provide a lightweight token-level utility signal. Since response tokens differ in their dependence on the candidate demonstration and informativeness, TAIL further aggregates token-level utilities with attention-guided weights, emphasizing response tokens that attend more strongly to the candidate demonstration. Extensive experiments across various settings show that TAIL improves or matches downstream performance compared with state-of-the-art baselines. TAIL also substantially improves selection efficiency, achieving a 7.16$\times$ speedup in data selection and reducing peak GPU memory usage by 51.45\% in a representative setting.

---


### 434. [Scaling Long-Horizon Cyber Red-Teaming Capabilities for Frontier LLMs](https://arxiv.org/abs/2612.11046)

**<font color=#1a73e8>作者：</font>** Sheng Guo, Sheng He, Shuo Li 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> In this paper, we provide the principled designs for scaling the red-teaming capabilities (e.g., long-horizon system penetration and exploitation) for frontier LLMs. Genuine cyber red-teaming requires an autonomous agent to operate strictly black-box against live production systems, chain vulnerabilities across segmented networks, disregard non-productive decoy surfaces, adapt exploits to deployment-specific logic, and sustain multi-hour execution. Yet, existing single-vulnerability benchmarks omit these demands and saturate via public proof-of-concept (PoC) exploits, whereas manual cyber ranges remain confined to small static pools that cannot support reinforcement learning (RL) at scale. To satisfy these design principles without manual bottlenecks or private zero-days, we introduce Compositional Range Synthesis (CRS), an automated pipeline that compiles publicly disclosed CVEs into admission-gated, multi-segment Harbor environments, synthesizing hundreds of ranges in weeks. Built via CRS, DayAfter serves both as a frontier benchmark and as a scalable RL training corpus; we publicly release four representative ranges. Across 56 trials of eight frontier LLMs under an 8-hour Internet-enabled budget, pass@1 spans 0.0%-8.3%; the sole agentic run that solves a full range requires 1,281 steps (7.7 h), while unsolved runs expend a median of 1,438 steps (8.0 h). Decomposing the 18 main-chain CVEs into isolated tasks on identical containers elevates DeepSeek-V4.1-Flash from 0.0% to 99.4% pass@1 (100.0% pass@3) and cuts median runtime from 480.0 to 4.1 minutes, showing that composition governs difficulty and unlocks scalable RL synthesis from public disclosures. Code: this https URL.

---


### 435. [Ground3: Large Multimodal Model for Grounded Detection across Optical, SAR, and Text Modalities](https://arxiv.org/abs/2612.11050)

**<font color=#1a73e8>作者：</font>** Ruiqing Yu, Jiancheng Pan, Yanxing Liu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multimodal large language models (MLLMs) are increasingly applied to remote-sensing (RS) grounding, but existing approaches remain confined to text reference-guided grounding; visual reference-guided grounding offers a flexible complement that remote-sensing MLLMs have yet to acquire, particularly across the heterogeneous optical (OPT) and SAR sensing modalities. We therefore propose Multimodal Reference-Guided Grounding, unifying visual- and text-reference-guided grounding across OPT, SAR, and text. We construct Ground3-Bench, a manually verified benchmark covering six reference-target settings, and Ground3-160K, a large-scale training dataset with both visual and text references. Since fine-tuning on such data alone still falls short on cross-modal grounding, we propose Ground3, trained with a three-stage pipeline: a reference-guided grounding warmup establishes basic task capability; Contrastive Alignment via Modality Experts applies multi-level InfoNCE alignment to paired OPT-SAR representations while modality experts absorb the alignment-grounding interference; and Modality-Aware GRPO (MA-GRPO) optimizes box-level localization directly, with IoU-based soft-F1 rewards for OPT targets and DIoU-based rewards for SAR targets. Ground3 achieves the strongest overall performance on Ground3-Bench, reaching 76.9%/75.6% overall F1 under visual/text references, exceeding the strongest fine-tuned baseline by 9.3/9.5 points. We additionally propose a training-free Reference Token Compression strategy that discards background-dominated reference tokens, cutting LLM computation by 48.4% while matching the full-token F1.

---


### 436. [Cross-model Refusal Transfer](https://arxiv.org/abs/2612.11053)

**<font color=#1a73e8>作者：</font>** Anthony Nguyen, Wenjun Lin, Yan Yan  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Safety alignment in large language models normally requires post-training repeated from scratch for every new model family. We introduce Cross-model Refusal Transfer (CRT), a gradient-free method that transfers refusal behavior from an aligned donor LLM into an unaligned recipient from a different architecture family. CRT learns an orthogonal map between model spaces to transport and purify the donor's refusal direction, then permanently writes it into recipient MLP weights via closed-form conditional editing. Across four cross-family pairs spanning four model families, CRT reaches up to an 85.3% Safe Rate on held-out harmful benchmarks while preserving general capabilities and low over-refusal.

---


### 437. [SatMind: A Benchmark and Baseline for Target-Centric Satellite Video Understanding](https://arxiv.org/abs/2612.11058)

**<font color=#1a73e8>作者：</font>** Luxiao Xu, Enze Zhu, Zhan Chen 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision language models and video large language models can generate descriptions and answer questions for natural videos, but their performance degrades substantially when reasoning about a specified target in satellite videos. This limitation arises from two major challenges. First, target confusion occurs because satellite targets are extremely small, occupying less than 0.2% of a frame on average, and are often surrounded by visually similar instances, causing the query to be incorrectly associated with a neighboring target. Second, trajectory confusion arises because target motion is subtle under the overhead view, while clouds, shadows, and imaging noise further hinder the understanding of motion direction, trajectory attributes, and future trends. To facilitate systematic research on these challenges, we construct SatMind-Bench, the first large-scale benchmark for target-centric satellite video understanding. It contains 455 satellite videos and 48.83K instructions, covering four target categories and five complementary tasks that test target correspondence, trajectory reasoning, and future motion prediction. We further propose SatMind, a unified baseline that anchors the specified target using its initial region and multiple identity prototypes, propagates target information across frames to construct a visual trajectory tube, and incorporates explicit geometric trajectory prompts to condition language generation on the specified target and its estimated motion. Together with a three-stage training strategy progressing from regional semantics to trajectory reasoning, SatMind attains the highest aggregate scores, with a 4.95-point lead in TE and an estimated 6.41-point lead in QA accuracy over the strongest competing model.

---


### 438. [HOI-GPT: Agentic 4D Hand-Object Reconstruction](https://arxiv.org/abs/2612.11062)

**<font color=#1a73e8>作者：</font>** Dinglong Fang, Jingcheng Zheng, Hao Zhu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reconstructing 4D hand-object interactions from monocular video remains challenging due to severe occlusions, motion blur, rapidly changing contact states, and imperfect object geometry. Existing methods often rely on predefined optimization objectives and stable-contact assumptions, making them vulnerable to ambiguous visual observations and highly dynamic interactions. We introduce HOI-GPT, the first agentic framework that places a multimodal agent directly in the loop of 4D hand-object interaction reconstruction. Unlike conventional pipelines that follow fixed optimization procedures, HOI-GPT reformulates reconstruction as an adaptive, feedback-driven process of reasoning, geometric correction, and verification. HOI-GPT integrates visual-geometric reasoning, feedback-driven reconstruction refinement, and phase-adaptive temporal tracking, enabling robust reconstruction even under dynamic contacts and imperfect object geometry. Experiments on DexYCB, HO3D-v3, and challenging in-the-wild videos demonstrate improved contact consistency and robustness to imperfect object geometry and highly dynamic manipulations.

---


### 439. [Beyond Chance: Measuring and Reducing Within-Task Forgetting in RLVR](https://arxiv.org/abs/2612.11064)

**<font color=#1a73e8>作者：</font>** Zhijie Xia, Samuel Oliveira, Haruto Tanaka 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Recent work has found models trained with Reinforcement Learning with Verifiable Rewards (RLVR) forget what they learned during training within the same run. We propose a new measurement that counts this within-task forgetting, while accounting for the sampling error of prompt completions. Our measurement confirms that forgetting occurs when training using Dr.\ GRPO with the default learning rate of verl. It detects no forgetting while validation accuracy makes the first 90\% of its gain, and most of the forgetting builds up after accuracy has plateaued. We investigate whether imposing a KL penalty reduces forgetting, and find that holding the policy close to its plateau weights reduces forgetting but reduces further learning just as much. To study the causes of such forgetting, we split each optimizer step into an expected update and update noise. By freezing Adam's second moment and varying the expected update and the update noise independently, we find that forgetting grows in proportion to the update-noise variance. We turn these findings into a fixed-compute method called Adaptive Group Number (AGN). AGN moves answers from prompts that carry no gradient to prompts that still carry learning signal to reduce the update noise, and estimates the change in Adam's second moment to prevent Adam's renormalization from scaling the update noise back up. At three times the default learning rate, AGN removes two thirds of the forgetting on Qwen3-0.6B and achieves 2.4 points higher accuracy on the validation set under Dr.~GRPO. AGN also forgets less on Qwen3-1.7B and Llama-3.2-1B-Instruct, and under PPO and~DAPO.

---


### 440. [LynnReal-Omni 2.0: Scaling Agentic Multimodal Video Models with a Director LLM for 1080p Film Production and World Interaction](https://arxiv.org/abs/2612.11071)

**<font color=#1a73e8>作者：</font>** Xiaofeng Mao, Peijia Lin, Shaohao Rui 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Long-form audiovisual video production requires both narrative planning and fine-grained visual-acoustic synthesis, which neither standalone language models nor diffusion transformers achieve alone. We introduce LynnReal-Omni 2.0, an agentic multimodal video framework for native 1080p film production and world interaction. For planning, Omni-Agent adapts a community post-trained Qwen3.8-27B checkpoint via SFT and RLOO into our 27B Omni-Director, handling visual grounding, storyboarding, white-box 3D authoring, and closed-loop diffusion tool calling. For rendering, our 32B 50-block Omni-Base and 27B 42-block Omni-Flash share one end-to-end multimodal diffusion pipeline across text, image/video/audio references, body and hand pose, white-box 3D proxies, editing, native first-pass restoration, and bidirectional streaming with simulated history-error replay. Paired Reference-DINO bounding-box supervision, inverse-CFG training, and a T2V anchor mixture stabilize scaling and suppress pose and proxy leakage. To reach native HD without multi-step overhead, Omni-Refiner upgrades 756p drafts to 1080p in one forward pass while repairing white-box, pose, hand, and structural defects. A unified TDM and motion-region DMD distillation recipe accelerates both models, with Omni-Flash reaching 0.479 s latency on one H100 using a 3-step LoRA and Light-VAE, while aligning Omni-Director as the DiT's shared text encoder enables single-laptop deployment. Trained on ~190 TB of curated multimodal data and native-1080p repair pairs, Omni-Base ranks first on 432 WorldDraft conditions (66.81 overall, 82.64 realization, 78.44 persistence, 18.77 leakage), improves editing, reference generation, restoration, and visual reasoning, and directs a 12-shot, 120-second film. With bidirectional streaming and a 2B stereoscopic diffusion model, the system also supports interactive binocular 3D viewing on XR/VR displays.

---


### 441. [ExactLLM: Exhaustively Evaluated Language-Model Games for Benchmarking Shapley Value and Interaction Estimators](https://arxiv.org/abs/2612.11095)

**<font color=#1a73e8>作者：</font>** Oguzhan Katar  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Shapley values and Shapley interactions of large language model (LLM) inputs are computed by estimators that query the model on a few hundred coalitions, yet they are evaluated on games whose exact values are cheap: synthetic sums of unanimity games (SOUM) and a small DistilBERT classifier. We release ExactLLM, the complete value tables of 1,960 games from nine open instruction-tuned LLMs with 1 to 8 billion parameters on four classification tasks, with 12- or 16-word players, and their exact Shapley values, Shapley interaction indices (SII) and Faithful Shapley interaction indices (FSII). With 12 players, LLM games are far less additive than DistilBERT games with a log-odds or 2p-1 value: 11 to 23% of their variance lies in interactions of order four and above, against 3 to 4%, and they need 5 to 15 times as many Fourier coefficients to carry 90% of the variance; the jump-valued game of shapiq 1.4 lies in their range. Scoring 34 configurations of 19 estimators from shapiq 1.9 in 1,416,780 runs, we find that regression-adjusted Monte Carlo (RegressionMSR) is the most accurate Shapley value estimator at every budget for every model. For interactions, the tree-proxy estimator ProxySHAP leads up to 1,024 queries with 12 players, and SVARM-IQ or paired regression beyond. On log-odds DistilBERT, the Shapley value regression estimators and ProxySHAP appear four to six times more accurate than on LLM games, and two to three times on the same sentences. Rankings transfer better than error levels: on the same task the DistilBERT games order the estimators nearly as well as another LLM, but at small budgets log-odds DistilBERT does not favor RegressionMSR over estimators with up to twice its error on LLMs, and where the best interaction estimator changes, a choice made on it or on another LLM can have four times the lowest error. The value tables load as shapiq games and need no graphics card.

---


### 442. [Consistency Is Not Correctness: Measuring Surface-Form Sensitivity and Misgeneralization in Language Models](https://arxiv.org/abs/2612.11105)

**<font color=#1a73e8>作者：</font>** Krzysztof Krenc  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Consistency across paraphrases is a common criterion in evaluating language models, and is sometimes read as evidence of robust, rule-like behaviour. We show that consistency and correctness can come apart: language models can be perfectly consistent while systematically incorrect. We construct a benchmark of 10,843 equivalence groups across 39 categories of factual and logical transformations, where all inputs within a group are formally identical in meaning, and introduce two diagnostics: Semantic Sensitivity (SS), which measures distributional variation across equivalent inputs, and Contradiction Rate (CR), which measures top-1 disagreement. Across eight models, we find a robust factual-logical divide: models handle factual rephrasings reliably but fail systematically on logical transformations such as negation, contrapositive, and quantifier scope. More importantly, we uncover a distinct failure mode: consistent misgeneralization. Before fine-tuning, even strong models fail at depth generalisation: GPT-4o is at chance at depth 4 (54%). Fine-tuning repairs accuracy on trained depths, but installs consistent misgeneralization at unseen depths: models become perfectly consistent (SS and CR near zero) while accuracy at the generalisation frontier depends entirely on whether the anchored answer happens to match the correct one. We term this behaviour depth anchoring: models reproduce the last-trained depth's answer at all unseen depths, failing to generalise the underlying rule despite stable outputs. These results show that consistency-based evaluation can certify failure: models may appear robust under paraphrase while implementing incorrect rules.

---


### 443. [Code Currents: Visualizing Drift in How a Codebase Is Produced](https://arxiv.org/abs/2612.11109)

**<font color=#1a73e8>作者：</font>** Camilo Chacón Sartori  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Code-generating agents now build whole repositories faster than their changes can be read one by one, and the author on a commit no longer says what produced the code. Code Currents draws that process as a disc. Each file is an orbit and each commit a bead. Fixed scales let the disc show drift as a sustained departure from a reference. We measure overlap and separation of marks in the rendered discs. Two vision-language models correctly classified all 24 Rust repositories on a sheet as human-written or agent-built in 18 of 21 sessions with discs, including at 120 by 90 pixels per repository, and in 3 of 33 with flat charts of the same measurements. Disc sheets required less than one-twentieth as many input tokens as the same measurements presented as text. Fifteen of sixteen agent-built repositories had a higher median number of lines changed per commit than any of the 34 human-written repositories. In one planned case, a computed alarm triggered a fork at commit 32. Applying the alarm rule to three models' retrospective responses to the discs reproduced the trigger point. At commit 172, the share of code files exceeding the complexity threshold was 2.1% in the redirected branch and 80.6% in the other branch.

---


### 444. [ActionTTT: Geometry-Grounded Test-Time Training for Driving Action Models](https://arxiv.org/abs/2612.11112)

**<font color=#1a73e8>作者：</font>** YiZhan Qu, Ziming Liu, Di Yang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Pretrained driving models, including end-to-end planners, vision-language-action models, and world action models, can generate ego trajectories that appear plausible yet conflict with the estimated obstacle geometry in a test scene. While trajectory-obstacle conflicts can be measured before execution without labels, obstacle penalties alone do not specify road-compliant, intent-preserving trajectory corrections. Existing test-time training methods often rely on indirect objectives rather than explicit geometric clearance feedback, and traditional test-time optimization can push trajectories off the road because it lacks scene priors. We propose ActionTTT, a geometry-driven test-time training framework that freezes the pretrained action model, retains its original decoder for a reference trajectory, and adds a lightweight TTT trajectory head on the backbone features. Crucially, offline training supervises the post-update trajectory with ground-truth driving examples by backpropagating through a single network parameter update, teaching the head how to translate geometric feedback into trajectory-scene-consistent corrections. For camera-only input, DepthTTT lifts 2D images to 3D metric obstacle points through a one-step depth-head update under odometry-scaled reprojection. PointAhead forecasts 4D time-indexed obstacle points, aligning geometric feedback with future waypoints and accounting for space vacated by moving traffic. On NAVSIM and Bench2Drive, ActionTTT reaches state-of-the-art performance and reduces closed-loop collisions.

---


### 445. [Later-Use Memory: Attention While Watching Decides What a Streaming Video Model Keeps](https://arxiv.org/abs/2612.11121)

**<font color=#1a73e8>作者：</font>** Rena Gao, Yue Dai, Ming-Bin Chen  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> People remember what they see without knowing what they will later be asked. A model watching a video stream with limited memory faces the same problem, since it must decide what to keep before any question arrives. We ask whether a pretrained model already signals what is worth keeping through the attention it pays while watching. We introduce Later-Use Memory, a training-free rule that scores each visual token by the attention it receives in the first few seconds after it appears, fixes that score, and keeps the highest-scoring tokens. On LVBench, a benchmark of hour-long videos, it improves accuracy on Qwen3.5-2B and 9B by at least five percentage points over keeping a random selection of tokens and over our implementation of DeltaS at the same memory size. Two choices make the score work. Each token is scored only over those first few seconds, not by attention from all later frames, because attention between frames fades quickly and an accumulating score drifts towards recent tokens. The kept tokens are also stored only in the first half of the standard attention layers, which the model mainly reads when answering. The method helps most on questions about brief visual moments. Compared with keeping every token on 9B, it falls short mainly on evidence from half an hour to an hour back. These results suggest that, at least for this model family on hour-long video, a model's own attention gives a usable signal for deciding what to keep before any question arrives. Our code is available at this https URL

---


### 446. [Enhancing Structural Fitness Evaluation Fidelity in LLM-driven Automated Heuristic Design via Affordable Parameter Optimization](https://arxiv.org/abs/2612.11134)

**<font color=#1a73e8>作者：</font>** Qinglong Hu, Xialiang Tong, Mingxuan Yuan 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Existing Large Language Model-driven Heuristic Design (LHD) frameworks typically evaluate generated heuristics using the default parameters embedded within the generated code. We identify a key flaw in this evaluation practice: unoptimized parameters distort the structural fitness evaluation of candidate heuristics, triggering rank inversions that misdirect the search process. While integrating in-the-loop parameter optimization (PO) effectively mitigates this evaluation distortion, it creates prohibitive computational overhead due to the extensive evaluations required. To address this efficiency-effectiveness dilemma, we propose \textbf{O}nline \textbf{I}nstance \textbf{S}pace \textbf{A}nalysis (OISA), a framework-agnostic and feature-free plugin that makes in-the-loop PO computationally affordable. By analyzing the evaluation data accumulated during the LHD process, OISA continuously characterizes the instance space and dynamically distills the full set of instances into a representative coreset, thereby reducing evaluation costs while preserving structural evaluation fidelity. Experiments across three representative LHD methods spanning three tasks show that OISA consistently maintains final heuristic performance while reducing evaluation costs by up to 45.6\%, enabling high-fidelity heuristic design at lower computational cost.

---


### 447. [Agentic Demand Curves: When Large Language Models Become Consumers](https://arxiv.org/abs/2612.11150)

**<font color=#1a73e8>作者：</font>** Manon Reusens, Sofie Goethals, Nathalie Dens 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> As AI agents increasingly make purchasing decisions on behalf of consumers, demand is no longer generated solely by humans. When consumer choices are delegated to Large Language Models (LLMs), a new class of economic decision-makers enters the market, potentially altering demand patterns and market outcomes. Using a pricing study of 40 products from the Twin-2k-500 dataset, we replace 2,058 human respondents with agents and compare aggregate and product-level demand curves. While prior work primarily focuses on human-agent alignment or individual agent decisions, a systematic analysis of how consumer markets change under human-to-agent substitution is missing. Hence, we analyze demand formation in agentic markets and the role of heterogeneity in shaping demand. To characterize product-specific demand, we develop a taxonomy classifying demand curves as price-invariant, non-monotonic, or monotonic. We find that agentic demand differs systematically from human demand, exhibiting higher buy rates and more economically irrational behavior, characterized by larger violations of downward-sloping demand. After analyzing heterogeneous factors such as prompt variations and model choices individually, we simulate a heterogeneous agentic market where agents are deployed with combinations of these characteristics. Finally, we discuss the potential effect of agentic consumers on markets and the implications for marketers, consumers, and policymakers.

---


### 448. [Where, When, and How to Steer Diffusion Language Models](https://arxiv.org/abs/2612.11158)

**<font color=#1a73e8>作者：</font>** Simone Petruzzi, Maximo Rulli, Asia Beatrice Uboldi 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Activation steering edits language model generations without additional training. Compared to autoregressive models, diffusion language models (DLMs) work by unmasking tokens over multiple denoising steps; thus, steering algorithms require simultaneously choosing where to intervene (prompt, committed, or masked tokens), when (at which denoising step), and how (in what direction and with what magnitude). Prior work either fixes these choices by design, tests them in isolation, or evaluates methods under different protocols, leaving it open which choice most affects performance. We study all three systematically. We adapt contextual linear activation steering (CLAS) to DLMs, learning steering strength from hidden states via masked denoising, with one recipe per task, model, and region, so regions and schedules compare without retuning. On two DLM families and four tasks, prompt tokens carry most of the effect. The strength is flat along denoising: reading after part of the response is committed suffices. The learned strength matches or beats a constant tuned by grid search. The resulting configuration matches or outperforms three published methods in most conditions.

---


### 449. [TaskPart: Downstream-Oriented Part Decomposition of 3D Assets](https://arxiv.org/abs/2612.11164)

**<font color=#1a73e8>作者：</font>** Jiahao Chang, Chongjie Ye, Chuanyu Pan 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Generated 3D assets typically arrive as a single fused surface, yet the tasks that put them to use need parts, and each task needs its own: an articulated object needs its moving components, a character its body apart from clothing and props, and a printed figure pieces that print separately. Existing part methods, however, are built without the downstream task in mind: what counts as a part is fixed by a granularity parameter, by the training annotations or by user-supplied names, not by what the parts are for. We present TaskPart, a part decomposition system in which the downstream task decides the parts. Each task is specified by split rules that say which parts to separate and where each part ends. Given an asset, a language model plans named parts under these rules, and an image model segments them in multiple rendered views under the same rules, so that the boundary of a part follows the task and not its name alone. TexFuse, a flow model that treats part labels as a texture in a structured 3D latent space, then lifts this multi-view segmentation to a consistent segmentation of the 3D surface, and PartFill, a coarse-to-fine cascade of part-aware flow models, generates the complete geometry of every part from the labelled surface. By switching the split rules, TaskPart adapts the decomposition of the same asset to different downstream tasks (Figure 1) and delivers parts that each task can use directly. Experiments on a benchmark with human part annotations show that TaskPart decomposes objects more accurately than recent part segmentation and part generation methods, and that its parts benefit a range of downstream applications, including articulation, rigging, 3D printing and export.

---


### 450. [CCDiff: Inverse Canonical Correlation Analysis for Discovering Visual Differences in Natural Language](https://arxiv.org/abs/2612.11169)

**<font color=#1a73e8>作者：</font>** Neelesh Bisht, Xingjian Li, Zihan Li 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Set-level visual difference discovery is increasingly important for dataset auditing and for understanding model behavior under distribution shift, yet manually inspecting thousands of images is impractical. This motivates the emerging task of set difference captioning, i.e., describing concepts that are more often true for one image set than another. Different from existing approaches which heavily rely on large language models (LLMs), incurring substantial computational cost in terms of time and tokens, we introduce CCDiff, an efficient, auditable, statistically grounded, and training-free framework for set difference captioning that significantly reduces LLM dependence during core difference discovery, achieving over $2\times$ speedup and reducing token usage to zero. CCDiff operates in three stages: constructing a shared pool of candidate concepts from domain vocabularies or lightweight captioning models, filtering candidates to obtain set-specific concept pools, and performing inverse canonical correlation analysis (CCA) across sets to identify low-correlation directions that correspond to set differences. Candidate concepts are then ranked using a CCDiff score that balances inverse correlation with within-set representativeness. We evaluate CCDiff on VisDiffBench and further validate it on additional domains including MetaShift and MIMIC-CXR. Across benchmarks and real-world settings, CCDiff matches or exceeds prior LLM-based approaches while being substantially more efficient and scalable.

---


> [!TIP]
> 当前位于：**401-450**（第 9/12 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | **401-450** | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-558](./part-12.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
