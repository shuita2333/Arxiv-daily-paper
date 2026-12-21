# 🧠 大模型相关研究 | 2026年12月22日

> 本类共 **249** 篇论文：已确认 **237** 篇，待复核 **12** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**101-150**（第 3/5 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | **101-150** | [151-200](./part-04.md) | [201-249](./part-05.md)

---

### 101. [Patch-Bench: Evaluating Data and Privilege Minimization in Skill-Using Agents](https://arxiv.org/abs/2612.30302)

**<font color=#1a73e8>作者：</font>** Haoran Li, Yulin Chen, Yuxuan Liu 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Agent skills encode vital domain knowledge and procedures to help agents generalize to unfamiliar tasks. As agents execute skills in real environments, these agents may access sensitive data or invoke system privileges that are unnecessary for the given task. Existing coding-agent benchmarks primarily evaluate whether an agent completes a task successfully, but do not assess whether it completes the task using only the minimal data and privileges required. To assess whether the minimization principle holds, we introduce Workflow Analyzer to identify potential privacy and security vulnerabilities in skill-conditioned coding agents and patch existing tasks to capture these overlooked risks through iterative task evolution. Following Workflow Analyzer, we present Patch-Bench, which contains 100 synthetic coding tasks constructed from existing skill-use tasks with functionally benign but security-relevant minimization requirements. Patch-Bench turns identified potential risks into reproducible and verifiable tests. For each task, we let agents run on Docker environments with independent utility and safety verifiers. This design distinguishes task competence from least-privilege execution. Patch-Bench enables systematic measurement of whether skill-using agents can preserve task utility while minimizing data exposure and operational authority. We conduct comprehensive evaluations on Patch-Bench to validate that existing benign skill-use agents may unintentionally request excessive data access and privileges out of the task scope. The results further suggest that functional success does not guarantee adherence to data-access and privilege boundaries during agent execution. Our code and benchmark are available at this https URL, and the task catalog and leaderboard are hosted at this https URL.

---


### 102. [MappedAttention: Grouping Similar Keys into Virtual Pages for Sparse Attention](https://arxiv.org/abs/2612.30315)

**<font color=#1a73e8>作者：</font>** Xiangzhong Ye, Qiuzhen Lin, Xiangtao Li 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Native sparse attention cuts attention cost by grouping tokens into pages, scoring one router key per page and attending only to the top pages. Each router has to scan every key at each decode step; for example, at one million tokens, the routers occupy 32.3% of each Qwen4-35B-A3B decode step at the batch size of 32. Enlarging contiguous pages can accelerate the scan but mixes unrelated neighboring tokens and dilutes page context. We present MappedAttention, a training-free router that enlarges pages with coherent page keys while retaining performance across multiple models on different tasks. Specifically, we propose a causal online rule to group similar blocks into virtual pages based on key similarity and rotary span with a local adjacency bonus without moving the KV cache. Split-plane NVFP4 page keys with a split refresh cadence further cut router key reads by 12.64x. At one million tokens, the in-model router runs 7.88x faster and the decode step runs 1.39x faster than its original instance. Qwen4 averages 77.6% over five reasoning, long-code and retrieval tasks, against 76.3% with its original router and 75.8% with enlarged contiguous pages. Without any calibration, MappedAttention can be generalized to DeepSeek-V4-Flash and GLM-5.3-Flash and sparsifies the full-attention layers of three hybrid models.

---


### 103. [Accounting for Seed Noise in Language Model Pretraining: From Checkpoint Spread to Proxy Recipe Rankings](https://arxiv.org/abs/2612.30317)

**<font color=#1a73e8>作者：</font>** Jinyu Tian  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Small-scale language model pretraining routinely guides billion-parameter recipe and architecture choices, yet cost-saving shortcuts often obscure random seed noise. Separating genuine gains from seed noise hinges on three sequential questions: whether cross-seed variance can be estimated from one run, which random sources multi-seed runs must vary, and when few-seed proxy rankings support scaling up. Combining formal bounds with four public multi-seed suites and a controlled crossed grid, we link these stages into one evaluation framework. (1) Within-run checkpoint spread cannot certify high cross-task correlation at few-seed budgets, and its error-bar bias flips sign between discrete accuracy and log-perplexity even after linear detrending, requiring direct multi-seed runs. (2) Two-way variance decomposition and our crossed grid show that single-source runs leave all-source floors unidentified at any seed count while cross-recipe heteroscedasticity rules out variance pooling, requiring bundled or crossed seeds with recipe-specific variances. (3) Using those variances, dependence-aware Welch testing separates pairwise transfer, certified winners, and top-1 picks, while target-free $\mathrm{SNR}_{\mathrm{sep}}$ tracks observed pairwise transfer at Spearman $+0.839$ on single-run 8.7B Datablations targets and $+0.813$ on DataDecide. Together, these bounds, designs, and diagnostics turn heuristic proxy shortcuts into principled pretraining experiments.

---


### 104. [Solving 3D Brain MRI Tasks Out of the Box with a Frozen Multimodal Language Model](https://arxiv.org/abs/2612.30321)

**<font color=#1a73e8>作者：</font>** Shuting Xu, Weidong Guo, Yangyang Li 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We show that a frozen generalist multimodal language model (e.g., GPT) can solve 3D brain MRI segmentation and classification out of the box, without task-specific training, labeled examples, or external medical predictors. Rather than predicting voxel maps or diagnoses directly from raw images, we give the model a 3D volume and a Python interpreter inside a simple offline sandbox, where it inspects 2D slices, writes and executes classical 3D image-processing code, and visually checks its outputs. In effect, it solves each scan by synthesizing a case-specific analysis program at test time. Across nine public brain MRI benchmarks, this zero-shot approach matches or outperforms four 3D MRI foundation models and supervised baselines on most tasks, and naturally adapts to an external postoperative glioma cohort lacking contrast-enhanced scans where fixed multi-sequence networks degrade. Analyzing the generated programs and errors reveals that fine-grained subregion classification can remain challenging even when targets are accurately localized, and motivates a simple adaptive controller that substantially cuts inference cost while preserving error recovery on difficult scans. More broadly, these findings point to an alternative paradigm for medical image analysis: using generalist models to revisit classical image processing on demand, rather than training specialist discriminative networks for every new task. The code is publicly available at this https URL.

---


### 105. [AutoIR: Auto Research for Image Restoration with LLM Agents](https://arxiv.org/abs/2612.30322)

**<font color=#1a73e8>作者：</font>** Zheyuan Li, Boyun Li, Jinjin Gu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Existing image restoration (IR) research follows a human-driven paradigm, where researchers manually characterize degradations, design specialized architectures, and iteratively tune models through empirical evaluation. Despite significant progress, this paradigm requires substantial per-scenario human expertise and is difficult to scale manually across diverse degradation scenarios. In this work, we introduce the first instantiation of the Auto Research paradigm to IR, enabling an autonomous closed-loop workflow that characterizes observed degradations, specializes restoration models, and iteratively refines with minimal human intervention. Based on this paradigm, we present AutoIR, an agentic IR framework consisting of three key components: Degradation Characterization (DC), Restorer Specialization (RS), and Closed-loop Refinement (CR). Specifically, DC characterizes target degradations, RS develops degradation-specialized restorers, and CR iteratively refines both degradation perception and restoration models through autonomous feedback loops. Unlike existing approaches, such as all-in-one image restoration, neural architecture search, and agentic model composition, which only reduce human effort in specific aspects of IR, AutoIR automates the research process as a whole in a closed-loop manner.

---


### 106. [SparseDFlash: Dynamic Context Retrieval for Long-Video Speculative Decoding](https://arxiv.org/abs/2612.30324)

**<font color=#1a73e8>作者：</font>** Won Young Jhoo, Youngjae Cho, Jongsuk Kim  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Block-diffusion drafters accelerate speculative decoding through parallel token prediction, but repeatedly attending to long video contexts can make drafting a bottleneck to overall speedup. Existing approaches reduce this overhead by restricting the draft context through sliding-window attention or visual token pruning. However, permanently discarding context can remove evidence needed for subsequent predictions. This limitation is particularly relevant to long videos, where successive predictions may depend on different, temporally distant events. We introduce SparseDFlash, an attention framework for efficient long-video speculative decoding that reuses the drafter's existing attention parameters without introducing additional learnable parameters. The framework preserves the complete context while dynamically restricting attention to evidence relevant to each drafting step. This allows the drafter to revisit distant evidence as generation progresses without repeatedly attending to the entire context. We further address a limitation of naive raster-order block construction, which can separate spatiotemporally adjacent visual tokens across retrieval blocks. Locality-aware ordering based on a three-dimensional Hilbert curve organizes these blocks according to the video's spatial and temporal structure. The framework preserves the target model's output distribution through standard speculative verification. Experiments on long-video description tasks using videos from four video understanding benchmarks show that SparseDFlash achieves state-of-the-art performance across all four benchmarks with both Qwen3-VL-8B and Qwen3.5-9B, while consistently outperforming the full-attention drafter using the same checkpoint.

---


### 107. [Semantic Compass: Directional Self-Check Test-Time Scaling for Prompt-Faithful Image Generation](https://arxiv.org/abs/2612.30338)

**<font color=#1a73e8>作者：</font>** Yu Zhang, Jialei Zhou, Jiankai Zuo 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Unified multimodal diffusion models (UMDMs) have been advancing rapidly, yet their image generation still struggles to maintain semantic faithfulness to the prompt. Since the understanding branch of a UMDM can analyze semantics and verify results, test-time scaling (TTS) offers a training-free remedy. However, existing TTS methods return the verification feedback either as a score, which can only rank candidates, or as a rewritten prompt, which risks semantic drift and lacks strength control. We therefore ask: for TTS on UMDMs, is there a better form in which to return this feedback? We propose Semantic Compass, a self-check TTS framework for UMDMs that returns the feedback as a direction in the conditioning space. Semantic Compass leverages the understanding branch to check the semantic attribute consistency between the decoded intermediate image and the original prompt. It then constructs a contrastive prompt from the inconsistent attributes, which describes what the image actually shows, and takes the difference between the original and the contrastive prompt in the conditioning space to obtain a semantic attribute residual. This residual is scaled and injected into the early timesteps of the next generation attempt, providing a targeted correction of adjustable strength while leaving the original prompt intact. Extensive experiments and analysis validate the effectiveness and efficiency of Semantic Compass.

---


### 108. [Uninterrupted Retrievals: Depleting Resources in Retrieval-Augmented Generation](https://arxiv.org/abs/2612.30341)

**<font color=#1a73e8>作者：</font>** Ziyang Wang, Shichao Lv, Haining Wang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Iterative retrieval-augmented generation (RAG) powers modern Web services including search engines and AI-driven platforms that operate over Web-scale corpora, incurring costs for both token generation and retrieval operations. However, iterative RAG relies on model-generated outputs to determine when to terminate retrieval; this design choice exposes RAG system resources to depletion attacks. We introduce the Forced-Iteration State Attack (FISA), in which a query-only adversary induces the model to withhold the termination signal, expanding one request into dozens of retrieval round-trips and model invocations. Conventional rate limiting cannot prevent such attacks, because it restricts request frequency rather than the computational work performed per request. Two surface-form variants, FISA-SD and FISA-GSD, disrupt termination parsing, increasing retrieval steps by up to 4.04x and server-side latency by up to 3.85x. We reveal that the fundamental vulnerability lies in delegating termination decisions to the model, rather than in fragile output parsing, and thus cannot be eliminated through grammar-constrained decoding alone. Beyond resource depletion, FISA-DV, a schema-compliant decision-vector variant, prevents questions from being answered in seven of nine configurations, while the surface-form variants suppress 79-99% of answers despite requiring fewer retrieval steps than benign requests, evading cost-based defenses. To address these threats, we propose the Semantic Entropy Guard, which monitors semantic progress rather than output format or resource consumption. It eliminates 65.78% of attack-induced overhead, with an average processing cost of 4.26 ms per step and a false-alarm rate of 0.35%. Securing iterative RAG services therefore requires monitoring whether each request makes meaningful progress, rather than merely limiting its resource consumption.

---


### 109. [Same Question, Different Fault: Testing Agent Failure Attribution on Matched Traces](https://arxiv.org/abs/2612.30344)

**<font color=#1a73e8>作者：</font>** Mehmet Murat Huyut  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Can a large language model locate an injected fault when its position varies across attempts at the same task? We identify 339 pairs of Who&When Pro traces with the same question and actor sequence but different injection positions. Each model evaluates one trace at a time. With direct answers, Gemma, DeepSeek and GLM locate 73.8%, 70.4% and 54.8% of individual injections, respectively. They locate both injections in 56.6%, 49.3% and 29.8% of pairs. Under the same prompt, Gemma solves 66.1% of pairs with thinking enabled and a higher output limit. Pair counts in all four settings fall within the 95% reference ranges obtained by shuffling hits while preserving individual accuracy by framework and true injection position. In an exploratory analysis of Magentic-One, Gemma's gain appears only in pairs where the marked actor changes. A supervised classifier also solves many pairs by scoring each message separately. Pair success alone therefore offers limited evidence that a model reasoned across the conversation.

---


### 110. [Semantically Grounded Reliability Estimation for Medical Vision-Language Models](https://arxiv.org/abs/2612.30349)

**<font color=#1a73e8>作者：</font>** Uliana Vedenina, Sebastian Kranz, Birte Glimm 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-language models (VLMs) can detect findings on chest radiographs, but their reasoning is not transparent, and safe clinical use would require assessing the reliability of each prediction. Because errors depend on clinical context, the VLM's own description of the radiograph may indicate when its prediction can be trusted. Based on this hypothesis, we propose semantically grounded reliability estimation: the frozen VLM infers clinical features grounded in radiological knowledge, and a meta-model aggregates their values with the confidence score to estimate whether the prediction is correct and refine it, requiring only the image at inference and no manual annotation. The inferred features were noisy, but the meta-model used them effectively. It relied most on feature values that were inferred more correctly and, in line with the disease hierarchy, on clinically related findings. Across eight medical and general-purpose VLMs, 11 findings and two datasets, this estimate identified incorrect predictions significantly better than class-conditionally calibrated confidence scores (AUC 0.85-0.90 versus 0.76-0.86 for medical VLMs). Refined predictions significantly improved the mean diagnostic AUC by 0.08 and achieved significantly better Brier scores than calibration. Failure-mode analysis traced these gains to model-specific situations.

---


### 111. [FedTASC: Global VLM Calibration and Tail-Aware Sampling for One-Shot Federated Active Learning](https://arxiv.org/abs/2612.30350)

**<font color=#1a73e8>作者：</font>** Lei Cui, Lixiang Lian  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Federated active learning (FAL) reduces annotation costs by selecting informative samples without sharing raw client data. However, sample selection becomes difficult when global long-tailed distributions and local client heterogene?ity coexist, particularly in one-shot cold-start settings where no initial labels or trained task classifiers are available to guide selection. We propose FedTASC, Federated Tail?Aware Sampling with Calibration, a VLM-assisted one-shot FAL framework. Specifically, FedTASC leverages a frozen vision-language model (VLM) to generate initial predic?tions and aggregates class-wise confidence statistics across clients to mitigate VLM prediction biases through global calibration. Based on the calibrated predictions, FedTASC estimates the global class distribution and jointly exploits global class rarity and local client specialization to al?locate annotation budgets, prioritizing globally rare but locally concentrated classes. Representative samples are then selected within each pseudo-labeled class for one shot annotation. Experiments across four datasets demon?strate that FedTASC improves tail-class accuracy by up to 17.26 percentage points while maintaining strong overall performance. Ablation studies further validate the bene?fits of global VLM calibration and tail-aware sampling in improving pseudo-label reliability, distribution estimation and classification performance.

---


### 112. [LCPO: Towards Addressing Reward Degeneration in Direct Preference Optimization](https://arxiv.org/abs/2612.30352)

**<font color=#1a73e8>作者：</font>** Chen Yang, Pengbo Zhang, Yue Liu  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Direct Preference Optimization (DPO) and its variants are widely used for preference alignment in large language models. However, prior work has shown that DPO often suffers from reward degeneration during training, where the implicit rewards of both chosen and rejected responses drift into extremely negative regions. In this paper, we analyze this phenomenon through the lens of reward margin and reward level. We show that DPO enlarges the reward margin but provides no lower-bound control along the reward-level direction. Consequently, once optimization enters a low-level region, vanilla DPO has no intrinsic mechanism to restore the reward level. We further show that pairwise preference data do not identify the absolute reward value, so correcting reward degeneration necessarily requires introducing additional priors. This motivates us to formulate degeneration correction as a prior design problem. Under this view, we propose three design principles for such priors: level-active, target-preserving, and calibration-free. Guided by these principles, we introduce Level-Constrained Preference Optimization (LCPO), a simple and general solution that imposes a relational constraint between chosen and rejected rewards to counteract reward-level collapse. Empirical results on representative benchmarks show that LCPO effectively mitigates reward degeneration and consistently outperforms existing baselines.

---


### 113. [LR-Bench: Diagnosing and Mitigating Left-Right Confusion in MLLMs for Human-Centric Spatial Understanding](https://arxiv.org/abs/2612.30357)

**<font color=#1a73e8>作者：</font>** Jiahang Zhang, Yushuo Guan, Yuanxing Zhang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Human subject-centered left-right (LR) discrimination, i.e., answering ``which is his left hand'' in the depicted person's own frame of reference (FoR) rather than in screen coordinates, is a fundamental capability for human-centric vision-language applications. We find that current multimodal large language models (MLLMs) fail at this task in a systematic way. Most open-source models score near chance, and for most mirror pairs their prediction stays the same after the input is horizontally flipped, which means the errors are systematic rather than random. To diagnose this failure, we introduce LR-Bench, a benchmark of 8,048 human-annotated binary QA pairs over 2,942 in-the-wild images and 1,809 video clips, spanning appearance, action & pose, spatial relation, and temporal dynamics, and evaluated with binary accuracy, a mirror-paired consistency score, and an LLM-judged caption protocol. Beyond evaluation, we propose Spatial Latent Prompt (SLP), a plug-in that injects an input-derived human structural prior, a Mesh-Derived Part Map from an off-the-shelf mesh recovery model, into frozen visual tokens through learnable part embeddings and a person-relative positional channel. With fewer than 0.1M trainable parameters and a frozen backbone, SLP improves three MLLM backbones by 36.9--48.7 points on images and 27.9--35.8 points on videos, and clearly outperforms full-parameter SFT and LoRA trained on the same data. The gain therefore comes from how the structural prior is represented and injected, not simply from in-domain supervision. SLP thus establishes a lightweight, parameter-efficient paradigm for human-centric spatial perception in MLLMs.

---


### 114. [Can Multi-Agent Systems Synthesize Knowledge through Discussions? Analyzing Argumentative Reasoning in Distributed Knowledge Settings](https://arxiv.org/abs/2612.30367)

**<font color=#1a73e8>作者：</font>** Jana Grimm, Michael A. Hedderich, Barbara Plank  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> Language model-based multi-agent systems (MAS) have recently demonstrated performance gains over single-agent systems on knowledge-intensive tasks. However, current evaluations mostly assess MAS in settings that do not require knowledge synthesis, as each agent has complete knowledge to solve a task. We aim to bridge the gap of knowledge synthesis evaluation by proposing communication games, where agents must distinguish and relate their individual knowledge. Our approach realizes communication games by prompt-level discussions between agents. The results indicate that MAS with distributed knowledge do not consistently reach the performance of single agents holding complete knowledge. We investigate how deliberative discussions affect decision-making and hypothesize three factors to play a role: general argumentative reasoning, exploration of diverse solutions, and answer correctness. A manual analysis of the generated conversations shows that MAS already seem to use deliberative processes to some degree, by exchanging individual information, arguments, and potential solutions. To test our hypothesis, we systematically forward subsets of the conversation (e.g., arguments for correct solutions). The results under these manipulations suggest that only oracle information can help recover performance gains over single agents, while general argumentative reasoning and exploration only slightly affect the performance.

---


### 115. [FaceRoute: Reweighting Reference Access for Multi-Person Identity Preservation](https://arxiv.org/abs/2612.30379)

**<font color=#1a73e8>作者：</font>** Boyu Deng, Zhiping Luo, Hsinyu Chen  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A multi-person editor can make faces look more like their input photographs without preserving identity any better in a new scene. How much of the gain from a routing rule can we obtain simply by strengthening attention to the references? We study this question with FaceRoute, a training-free intervention that adds $\log\alpha$ to attention logits from target-image queries to all reference image keys or just those inside detected faces. On both MultiID-Bench splits, whole-image routing at $\alpha=1.5$ improves similarity to the input references and to unseen photographs of the same people with both Qwen-Image-Edit-2511 and FLUX.2-klein-base-9B. All eight paired 95% bootstrap intervals exclude zero. Copy-paste preference also rises, and aesthetic scores fall slightly. On the 1,125 three- to five-person cases of MultiHuman-Testbench, whole-image routing raises the official Multi-ID score from 27.9 to 34.3 on FLUX, with count accuracy of 84.9% versus 85.0%. To isolate what routing adds beyond strength, we compare each configuration with a face-local strength sweep at the same mean gain in reference similarity. Of 43 comparisons, 37 fall within the sweep for unseen-photo similarity and 36 for copy-paste preference. After correction within each backbone and split, none shows a reliable improvement over the sweep. This distinction matters for individual faces: even when average identity improves, stronger reference access can benefit one person while increasing reference preference for another.

---


### 116. [MOFAgent: A Knowledge-Enhanced Self-Evolving Agent for Accelerated Discovery of Metal--Organic Frameworks](https://arxiv.org/abs/2612.30384)

**<font color=#1a73e8>作者：</font>** Hao Wang, Kehua Feng, Jiyu Cui 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Metal--organic frameworks (MOFs) have demonstrated strong performance in gas adsorption, storage, and separation. However, their modular construction from diverse metal nodes, organic linkers, and framework topologies gives rise to a vast combinatorial design space, making efficient inverse design challenging. Existing MOF generative models can propose candidate structures, yet they often rely heavily on training distributions, underuse explicit scientific knowledge, and follow one-shot generate-and-screen pipelines that fail to learn from unsuccessful trials. We propose MOFAgent, a knowledge-enhanced self-evolving agent framework for accelerated MOF discovery. MOFAgent integrates MOF knowledge graphs, literature-derived design rules, and historical design experience into an LLM-based planning process, enabling domain-grounded candidate proposal and validation. To improve search under limited proposal budgets, we introduce a self-evolving feedback loop that updates the agent's design strategy from validation results, failure logs, and performance trends. Across three CO$_2$ and H$_2$ adsorption settings, MOFAgent improves the quality and yield of high-performing candidates over task-aligned generative baselines. Budgeted search trajectories show particularly strong performance on the 0.5-bar CO$_2$ and H$_2$ tasks, while the low-pressure CO$_2$ task remains more competitive. Ablations demonstrate that explicit knowledge provides effective search direction, while outcome-conditioned self-evolution sustains improvement as evidence accumulates. Together, these mechanisms enable accelerated, evaluation-efficient discovery of high-performing MOF candidates.

---


### 117. [Profile, Adapt, Lock: Row-Sparse Fine-Tuning for Continual and Test-Time Adaptation](https://arxiv.org/abs/2612.30389)

**<font color=#1a73e8>作者：</font>** Choo Sin Wai, Dake Zhong, Jingye Zhang 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Continual fine-tuning of foundation models must preserve both newly learned tasks and pretrained capabilities. We introduce Profile, Adapt, Lock (PAL), an in-place fine-tuning method that requires neither replay nor changes to the inference graph. In one forward pass over U-PROBE, PAL profiles row activity in the upper gated feed-forward layers across ten text and multimodal capabilities. An $L_p$ envelope highlights rows that specialize in a single skill. PAL adapts rows that respond strongly to the new task and weakly to prior skills. Once a row is committed, PAL locks its weights and releases its optimizer state. The row remains active in the forward pass. On continual sequences spanning mathematics, logic puzzles and video reasoning, two-stage PAL beats all four supervised baselines in final average accuracy on three of four checkpoints, including both vision-language models, and yields the least off-domain forgetting after logic training alone. On these three models, only PAL exceeds the frozen model while preserving code generation and instruction following, via two-stage commit on Gemma-3-12B and Qwen3-8B and idle-based locking on Qwen3.5-4B and Qwen3-8B. In closed-loop online self-distillation across five reasoning models, PAL uniquely sustains the chain-of-thought consensus needed to generate reliable training targets.

---


### 118. [ViPAIR: Reading Between Views for Attribute-Object Assignment](https://arxiv.org/abs/2612.30395)

**<font color=#1a73e8>作者：</font>** Junhan Zhou, Leilei Deng, Rui Zheng  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-language models can recognize the attributes and objects in an image yet struggle to determine which attribute belongs to which object. Peak-based local matching scores an attribute-object pair by its strongest joint local response, leaving open whether the two concepts co-vary across views. We show that this cross-view association helps distinguish competing attribute assignments. We introduce ViPAIR, a training-free method that independently measures attribute and object responses with a frozen vision-language encoder over the same set of multiscale crops. ViPAIR standardizes each concept's response vector across views and scores each candidate assignment by summing the Pearson correlations of its paired concepts. On 500 held-out ARO image groups, ViPAIR achieves 84.8% accuracy with CLIP-B/32 and 270 crops, compared with 76.2% for standardized joint-peak matching. This 8.6 percentage-point gain isolates the effect of the aggregation rule by holding prompts, crops, and standardization fixed. On SugarCrepe, the complete ViPAIR pipeline improves over phrase-maximum matching by 3.46 percentage points across all 664 attribute-swap pairs. These results show that cross-view response associations provide evidence for attribute-object assignment in frozen vision-language models.

---


### 119. [CueMem: Discovering Shared Visual Cues in Large Image Collections](https://arxiv.org/abs/2612.30400)

**<font color=#1a73e8>作者：</font>** Zhiqiang Yuan, Liwei Yang, Chongyang Li 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Large visual collections contain recurring evidence that links images beyond their dominant content, enabling collection-level organization and exploration. In this paper, we define query-free shared visual cue discovery: given a large image collection, a model must identify image subsets grounded in recurring, interpretable visual cues and describe what each subset shares, without cue-specific queries or a predefined cue inventory. Conventional VLMs must recover sparse recurring evidence amid increasingly many distractors, yet standard token-level supervision does not directly separate supporting images from irrelevant ones. To study this problem, we introduce CueSel, a diagnostic benchmark with 4k packed collections and 73k human-filtered cue groups spanning object, appearance, instance, and scene cues. To overcome the lack of explicit support modeling, we propose CueMem, which transforms internal VLM query/key interactions into cue-induced image affinities and uses inferred supports to ground cue generation. It achieves 0.747 Pairwise Grouping F1 (PGF1), compared with 0.405 for the strongest supervised flat VLM. Its advantage over flat VLMs grows as cue support becomes sparse relative to the collection, indicating that explicit relation learning and support-conditioned generation help VLMs recover recurring evidence under increasing visual distraction. Data and code are coming soon.

---


### 120. [Ask Less, Ask Right: Evaluating Multi-Turn History Taking in Single- and Multi-Specialty Clinical LLM Agents](https://arxiv.org/abs/2612.30413)

**<font color=#1a73e8>作者：</font>** Aniruddha Mukherjee, Adithya Ubaradka, Hrishikesh Haritas  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> LLM doctors are increasingly popular due to their accessibility, speed and low cost. However, most benchmarks evaluating them are exam-style MCQs - where the full case history is available ab initio and 4 options are provided. Whereas, in the real clinics, patients arrive with an initial complaint, and clinicians ask questions to uncover key case information to make a diagnosis i.e. a multi-turn conversation. Several works examine the drop in performance from exam-style benchmarks to realistic multi-turn settings without 4 answer choices (i.e. free text evaluation). Recently, Multi-agent clinical LLM frameworks, which mimic a hospital -- with various agents specializing in different fields of medicine -- have emerged as the new standard for LLM medical diagnosis. However, Multi-agent frameworks have only been evaluated on exam-style benchmarks. Remedying this, we measure the deterioration of single and multi-agents when switching from these benchmarks to the realistic multi-turn free text setup across $1{,}389$ cases ($1{,}269$ MedQA and $120$ NEJM). Importantly, both frameworks are given the same limit on the number of questions they can ask. On MedQA, single-agent frameworks drop from $85.0\%$ to $39.8\%$, multi-agents drop from $84.6\%$ to $46.4\%$. This reduction in deterioration is backed by the higher fraction of patient facts uncovered through conversations. While the gap has reduced in multi-agent frameworks, it is still significant. To this end, we propose techniques including better architectures (the hub) and applying post-training techniques through GRPO-RLVR (left for future work) to improve the doctor's question asking abilities.

---


### 121. [DiffAR: Intra-Block Autoregressive Decoding for Efficient Diffusion Language Models](https://arxiv.org/abs/2612.30417)

**<font color=#1a73e8>作者：</font>** Peng Xu, Jingwei Zhang, Jiacheng Sun  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Masked diffusion language models parallelize generation across positions, yet they trail autoregressive (AR) models at equal training compute and degrade when each step emits multiple tokens. Both costs stem from known properties: masked-diffusion training averages the AR loss over all decoding orders, and parallel emission errs by at least its conditional multi-information. We introduce DiffAR to separate these two roles within an AR architecture. A bidirectional encoder represents each masked block in parallel, and a causal decoder emits tokens sequentially under a dual-stream objective pairing denoising with exact next-token supervision. At 1B, DiffAR matches GPT-1B on a six-task average while decoding 1.97x faster under block refresh, and refreshing the encoder per token on the same weights outperforms GPT-1B. Scaling to 16B at equal training tokens transfers this token-refresh lead across pretraining and midtraining, while midtraining closes the MMLU gap and brings block refresh to six-task parity with AR. Separating parallel block encoding from exact autoregressive emission lets one model trade test-time compute for accuracy.

---


### 122. [VQ-LLMTS: Vector Quantization-based Large Language Models for Time Series Forecasting and Understanding](https://arxiv.org/abs/2612.30433)

**<font color=#1a73e8>作者：</font>** Zha Zhongyi, Jiawen Wei, Guangrui Ma 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Integrating continuous time series with a discrete language-model vocabulary requires a representation that supports both numerical patterns and textual context. We propose VQ-LLMTS, which learns hierarchical temporal codes through residual vector quantization and adds them to an LLM's input and output vocabulary. A hybrid synthetic generator trains the temporal codebooks, followed by joint next-token alignment on synthetic tasks and real-world univariate series. The generative model produces text and temporal tokens through a shared head; a separately adapted regression variant provides numerical forecasts. Evaluation distinguishes history-only, history-predicted text, and target-derived oracle text. On M4, the regression variant achieves weighted OWA 0.8685 without future text and 0.8485 with PatchTST-predicted L2 context, although gains vary across datasets and the added TOTEM baseline remains stronger overall. The model also leads five held-out synthetic understanding metrics and achieves the lowest context-conditioned RCRPS among the compared CiK methods. Reconstruction, continuous-latent, and text-perturbation studies support the complete temporal-vocabulary framework without isolating RVQ's incremental downstream contribution.

---


### 123. [Cross Encoders for Natural Logic: Data and Models](https://arxiv.org/abs/2612.30435)

**<font color=#1a73e8>作者：</font>** Maximilian Petrowitsch, David Bourget, Chris Kapulkin  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Natural language inference is almost always treated as a three-way task with the labels entailment, contradiction and neutral. Natural logic distinguishes seven relations instead, separating for example equivalence from entailment and the denial of a sentence from a merely incompatible sentence, but there is almost no data to learn them from. We build a seven-way training corpus from existing three-way and paraphrase datasets. Each human annotation fixes a set of possible relations, and an LLM decides which member of the set holds. We add pairs manufactured by logical operations and a synthetic corpus with exactly computed labels. On this corpus we train cross-encoders that predict the seven relations directly, through the four primitives of natural logic, or both, with a loss that learns from label sets. The LLM labels clearly improve every test of logical relations, while label sets add little. Building the primitives into the model helps only where the labels leave the relation open. How disagreements between the LLM and the human annotators are treated decides a trade-off between agreement with crowd-labelled test sets and accuracy on benchmarks of logical inference. Our models come close to three-way models of the same size on three-way test sets and outperform them on most benchmarks of logical inference. Finetuned on philosophical theses, a model classifies the relations between philosophical positions and is competitive with current LLMs.

---


### 124. [RIGI-1: Hill-Climbing Medicine](https://arxiv.org/abs/2612.30445)

**<font color=#1a73e8>作者：</font>** Saikiran Akkapaka, Elias Baumann, Bogdan Danciu 等 30 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> We present RIGI-1, a 122B-parameter assistant for healthcare professionals that rivals frontier models. Across nine medical benchmarks, seven of them public, RIGI-1 scores 72.9 on average, up from 64.4 for its base model, Qwen3.5-122B, and within 1.4 points of GPT-6.1 Sol, the highest-scoring model in our evaluation. RIGI-1 has the highest mean score among the open-weight medical models we evaluate, including one several times its size. On MEDEC, NOHARM, AgentClinic and SCT-Public, it scores highest of all models evaluated. Its estimated serving cost per token is about one-fifteenth of the API price for GPT-6.1 Sol. To obtain a reliable training signal for the complex, open-ended work of healthcare professionals, we develop a pipeline that turns simulated patient records, clinical guidelines and existing datasets into automatically scored tasks. Together with healthcare professionals, we design 53 task families with more than 500,000 distinct tasks. They range from calculating a risk score and drafting a clinical note to flagging an unsafe dose unprompted and reasoning over the full record of a patient. We train RIGI-1 on these tasks over eight rounds of agentic reinforcement learning, interleaved with policy distillation.

---


### 125. [PITA: Unified Multimodal Flow Modeling in Raw Pixel Space](https://arxiv.org/abs/2612.30448)

**<font color=#1a73e8>作者：</font>** Yi Zhang, Run Luo, Xiaohao Liu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Unified continuous multimodal flows model images and text inside a single flow-matching Transformer, yet existing methods still operate in frozen latent spaces through external visual codecs. This design imposes a single-encoder trade-off between spatial structure and semantics, adds deployment overhead, and relies on lossy fixed-resolution representations. In this work, we propose PITA, a unified continuous multimodal flow operating directly on raw pixels without external visual encoders or decoders at inference. During training, PITA internalizes complementary geometric and semantic priors into a middle Transformer layer through bidirectional dual-teacher alignment, paired with stabilized single-pass pixel-text flow modeling and confidence-gated parallel text decoding. Controlled comparisons show that training-time dual-teacher supervision breaks the single-encoder trade-off of frozen codecs with less than half the deployed parameters, improves steadily with model scale, and also boosts the weaker modality of frozen-codec backbones. Trained from scratch without pretrained language models, PITA matches or surpasses strong generation-only, LLM-initialized, and latent-flow baselines on text-to-image generation at half the sampling evaluations, while leading non-LLM unified models across most visual understanding benchmarks. Combining zero visual-codec overhead with single-pass guided generation and few-step parallel decoding, it runs 1.6$\times$ faster on generation and 6.5$\times$ faster on visual question answering than JUICE-2B on a single GPU with far fewer deployed parameters. Operating directly in pixel space further enables local image editing with bit-exact preservation outside edited patches, order-free coupled spatial planning, and zero-shot resolution and aspect-ratio extrapolation.

---


### 126. [Look Closer, Segment Better: Query-Guided Visual Token Unfolding](https://arxiv.org/abs/2612.30454)

**<font color=#1a73e8>作者：</font>** Wenbin Liao, Heyu Sun, Xinyuan Liu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multimodal large language models (MLLMs) demonstrate strong vision-language understanding capabilities, yet precise pixel-level segmentation remains challenging. Existing methods primarily focus on mask representation and generation, while the visual tokens fed into the large language model are typically spatially compressed, weakening local details and limiting segmentation accuracy for complex objects. To address this issue, we propose query-guided Visual Token Unfolding (VTU), which enables fine-grained visual tokens to directly perform in vision-language interaction before mask prediction. VTU first processes coarse-grained visual tokens to achieve a global understanding of the image and the text query, and employs a lightweight router to select tokens for unfolding. The corresponding tokens are inserted before the segmentation token, allowing the segmentation representation to integrate global context and local details. We further introduce router supervision targeting mixed-region and a simple-sample skipping strategy to incorporate informative tokens while reducing unnecessary unfolding. Extensive experiments demonstrate that VTU achieves state-of-the-art performance across multiple segmentation tasks and different model scales with only a small number of additional visual tokens, while remaining competitive on general visual understanding tasks.

---


### 127. [Weight Averaging Silently Drops Exclusive Knowledge: Retention and Allocation in Language Model Merging](https://arxiv.org/abs/2612.30467)

**<font color=#1a73e8>作者：</font>** Jinyu Tian  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Does weight averaging of fine-tuned language models genuinely combine each parent's specialized knowledge, or does it preserve shared capabilities while quietly erasing branch-exclusive facts? We investigate this retention asymmetry, where flat loss barriers and strong overall scores mask selective forgetting: a merged Llama-3-8B checkpoint beats both parents on aggregate candidate-strip accuracy while losing 33-49% of parent-exclusive items. We introduce MergeWorld, a controlled environment with exact fact-level provenance, paired with controlled OLMo-2-1B interventions and five 1.5B-8B fine-tuned merges. Across controlled and real merges, we uncover pervasive Silent Exclusive-Fact Loss: equal-weight averaging retains only 29-47% of branch-exclusive facts in MergeWorld, a selective drop that aggregate storing-parent loss cannot quantify or localize, whereas thresholded per-fact $\Delta\mathrm{NLL}$ screens individual lost facts. Fixed-setting TIES fails to rescue concentrated facts post hoc, yet pre-merge training obeys an Allocation Law: splitting a fixed per-fact exposure budget equally across branches lifts MergeWorld retention from 23-29% to 69-98% and OLMo-2-1B retention by +28 to +32 percentage points. Mechanistic tests show that weight dilution and drift interference erode singly-stored facts, while concave single-branch dose response converts split exposures into dilution-resistant dual-branch storage. Overall, weight averaging acts as a consensus filter that favors shared capabilities over unique facts, requiring pre-merge exposure allocation when training is controllable and scale-invariant, fact-level auditing on fixed checkpoints.

---


### 128. [AlphaResearch: A Self-Evolving Agentic Approach for Alpha Mining and Optimization](https://arxiv.org/abs/2612.30481)

**<font color=#1a73e8>作者：</font>** Zhehao Yin, Yifei Li, Wencheng Wu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Automated alpha mining aims to extract predictive signals from noisy, nonstationary financial data. However, existing frameworks primarily focus on guiding factor search directions while struggling to systematically refine accumulated factor libraries or evolve the mining methodology itself. To address this limitation, we propose AlphaResearch, a self-evolving agentic apapproach that integrates automated factor discovery with feedback-guided factor refinement. The first stage constructs a parent-factor library through hypothesis generation, factor evaluation, trajectory evolution, and knowledge accumulation. The second stage employs Pairwise Factor Feedback Refinement (PFFR), which shifts the focus from factor-level selection toward modification-level feedback. By generating localized modifications of existing factors and evaluating the resulting child factors relative to their parents under a unified protocol, PFFR associates specific modifications with changes in predictive performance. Successful modification patterns and failure experiences are progressively distilled into reusable natural language refinement skills that guide subsequent factor optimization. A validation-based selection mechanism identifies the skill used for final refinement without updating the underlying language model parameters. We evaluate AlphaResearch against 16 baselines on the CSI300, CSI500, and CSI800 stock universes within the Chinese A-share market, considering both predictive quality and downstream strategy performance, where AlphaResearch achieves the best overall performance with annualized returns of 4.87%, 10.96%, and 10.21%, respectively. Ablation studies further confirm that PFFR-driven by pairwise evaluation and experience accumulation -- consistently delivers substantial improvements across all three stock universes.

---


### 129. [The NewsLabs Leaderboard: Evaluating Language Models on the Work of Journalists](https://arxiv.org/abs/2612.30496)

**<font color=#1a73e8>作者：</font>** Bruno Nad, Paulo Sankovic, Ivan Muzic  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> A newsroom that puts a language model behind a writing tool needs to know how often that model's stories can be published without correction, how long an editor waits for them and what they cost. General benchmarks answer none of these questions, and audits of consumer assistants show that a problem exists without saying which model to use. We describe the method behind the NewsLabs Leaderboard, which measures models on the work itself. The test instances are requests that editors made in the NewsLabs product, captured as the product sent them and replayed unchanged to every model. Each request carries its own definition of a correct answer (its sources, the structure and length of the story and the newsroom's house style), which we turn into checks in six areas: facts, quotes, links, structure, length and style. Checking has three stages. A program decides everything that can be counted or parsed; a model-based judge answers narrow questions about short passages, citing the source sentences that support each claim; and a person confirms or dismisses every flagged error. A story counts as correct only when no confirmed error remains, and every result is reported with the time to the first words, the time to the full story and the cost at list prices. Transcription is tested separately on parliamentary debate against hand-corrected references, with the word error rate reported overall and per speaker. A snapshot of December 2026, with ten model setups from six makers, illustrates what a release reports and how far its numbers can be trusted at the present sample size. Such results change with every model release; the method is what this paper is about, and we give its definitions, statistical treatment and limits in full.

---


### 130. [JevSched: Empowering Pre-trained System One Models to Solve Shop Scheduling Problems](https://arxiv.org/abs/2612.30503)

**<font color=#1a73e8>作者：</font>** Litao Zhang, Rongkai Wang, Ziyi Lu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Shop scheduling involves sequential decisions under complex precedence and resource constraints. Pre-trained System One (Sys-1) models assign probabilities to candidate actions, yet their potential for high-quality scheduling without task-specific training remains underexplored. We propose JevSched, a unified framework for job shop scheduling (JSP), flexible job shop scheduling (FJSP), and distributed flexible job shop scheduling (DFJSP). It converts disjunctive graph states into structured prompts, enabling a pre-trained Sys-1 model to evaluate feasible operations, machine assignments, and factory allocations. Top-K candidate evaluation links model preferences to final schedule quality through heuristic completion, while feedback-guided iterative search (FGIS) and localized Monte Carlo tree search (MCTS) further refine scheduling decisions. Across standard benchmarks, JevSched achieves the lowest average gaps to state-of-the-art (SOTA) solutions among the compared heuristic, learning-based, and LLM-based methods. Evaluations with eight Sys-1 models on JSP further demonstrate the framework's compatibility with different model backbones at low inference costs. Our code will be available at this https URL.

---


### 131. [Sample the Order, Not the Token: Test-Time Scaling for Masked Diffusion Language Models](https://arxiv.org/abs/2612.30508)

**<font color=#1a73e8>作者：</font>** Maryam Hashemzadeh, Jerry Huang, Sarath Chandar 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Standard test-time scaling methods like temperature-sampled self-consistency are highly effective for autoregressive models, but we show it is not true for masked diffusion language models (dLLMs) with their default samplers. Attempting to scale dLLMs via temperature sampling collapses generation length and plummets accuracy (e.g., from 35% to 6% on MATH500), failing to yield the diversity required for ensembling. Motivated by this misalignment, we propose Order-Space Exploration (OSE), a novel decoding strategy demonstrating that dLLM diversity should originate from the order of token generation, not the token distribution itself. We first observe that a perfect model's answer distribution is invariant to unmasking order, thus shuffling this schedule yields diversity that keeps the answer distribution unchanged at exactness, driven entirely by the model's internal disagreement across generation paths, avoiding the accuracy penalty of temperature scaling. OSE introduces a one-parameter Plackett-Luce perturbation of the sampler's position ranking and aggregates the N draws with a majority vote over their answers. Empirically, OSE raises answer diversity by 2-5$\times$ while leaving single-draw accuracy unchanged. This unlocks test-time scaling for dLLMs, beating standard self-consistency on Dream by up to 45.5 points on a variety of downstream tasks. A block decoder with a temperature tuned per task reaches a similar vote, but its best temperature changes from task to task and a wrong one breaks long generation; OSE uses one fixed setting at the default temperature. Additionally, OSE rollouts restore the learning signal in GRPO, removing nearly all zero-gradient steps on generation tasks and about half on multiple choice. It improves the trained policy where the base model has room to learn (+7.6 on MATH500, +8.5 on COUNTDOWN), with no change to the model or the inference cost.

---


### 132. [VideoAHE: Annotation-Free Harness Evolution for Multi-Task Video Understanding](https://arxiv.org/abs/2612.30523)

**<font color=#1a73e8>作者：</font>** Wenhao Zhang, Jiaqi Ma, Yuxuan Chen 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> The performance of multimodal large language model (MLLM) systems on video understanding depends on both the model and its harness. Recent work employs a coding agent to iteratively propose, evaluate, and retain harness variants. However, current methods face three limitations: overfitting to a single pre-selected dataset, yielding dataset-specific rather than generalizable gains; lacking prior knowledge to navigate vast search spaces and open-world exploration; and retaining revisions whenever repairs outnumber regressions, regardless of actual capability gains. To address these issues, we propose VideoAHE, a framework that evolves video harnesses directly from unannotated videos. For video question answering, temporal grounding, and retrieval, it automatically generates and verifies evidence-grounded tasks from raw videos. Evolution then proceeds in two stages: an exploration stage actively interacts with the open world, examining the impact of individual component modifications before committing to an evolution direction, and an evolution stage retains a revision only if it passes newly generated validation tasks. Across all three tasks, the evolved harnesses consistently outperform their seeds on multiple external benchmarks never used during evolution, under a cumulative input-token budget matched to the seeds. These results demonstrate the effectiveness and generalizability of VideoAHE for harness evolution.

---


### 133. [R$^2$-Transfer: Evidence-Grounded Verbal Reflection for Cross-City Few-Shot Forecasting](https://arxiv.org/abs/2612.30525)

**<font color=#1a73e8>作者：</font>** Haichen Lyu, Tong Li, Bo Liu 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Cross-city few-shot forecasting transfers spatio-temporal knowledge to data-scarce cities, yet adaptation under limited target-city feedback faces attribution ambiguity and uncertain edit applicability. In this paper, we propose R$^2$-Transfer, an evidence-grounded verbal reflection framework that learns reliably from cross-city errors. Specifically, to resolve attribution ambiguity, R$^2$-Transfer retrieves aligned entries from a knowledge base and generates forecasts with explicit reasoning traces, grounding targeted updates in verifiable evidence. To address uncertain applicability, R$^2$-Transfer stores context-specific lessons as conditional verbal memories, refines prompts for recurring biases, and filters unstable edits via bounded checks and rollback. Evaluated on three cross-city benchmarks, R$^2$-Transfer outperforms state-of-the-art baselines on 15 of 18 few-shot evaluations. Further analyses confirm the necessity of reasoning traces, verbal guidance, and targeted multi-component reflection, while demonstrating strong portability across diverse LLM backbones. Our source code is available at: this https URL

---


### 134. [PolicyProbe: Using Robot Policies to Prioritize and Evaluate Explanations of Embodied Skill](https://arxiv.org/abs/2612.30529)

**<font color=#1a73e8>作者：</font>** Hyunyoung Han, Jieyeon Woo, Mingyu Han 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Embodied skills often rely on control relations that performers enact but cannot readily articulate, making them hard to teach. Video demonstrations show skilled performance but not which of many cues are critical. We investigate how learned robot policies can support the identification of candidate control relations. In paddle-ball bouncing, six competent humanoid policies serve as instrumented probes: a common outcome-loading score ranks eight candidates alongside complementary control diagnostics. We examine 256 human-observer explanations and 192 VLM explanations crossing three information sources with structured and unstructured elicitation. Structured elicitation yields more complete explanations, whereas policy-derived information yields more observationally aligned VLM explanations in our fixed model panel, without increasing completeness. Some complete and aligned explanations also receive model-conditioned support under counterfactual intervention. Calibration and sensitivity analyses characterize the physical model's uncertainty. Our work treats embodied-skill explanation as a two-stage process: identifying and validating candidate relations, then determining how to communicate them.

---


### 135. [When to KISS Machine Learning Goodbye? An Experimental Comparison of Alarm-Based Prescriptive Process Monitoring Techniques](https://arxiv.org/abs/2612.30534)

**<font color=#1a73e8>作者：</font>** Andreas Metzger, Vincent Dennis Judyanto  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Alarm-based prescriptive process monitoring techniques augment process-aware information systems with proactive decision support. They raise alarms during ongoing process executions that in turn may trigger process adaptations to prevent or mitigate undesirable outcomes. To balance alarm earliness and prediction accuracy, existing techniques resort to machine learning (ML), which, however, introduces training, calibration, validation, and inference overhead. Adopting the "Keep It Simple, Stupid" (KISS) principle, we experimentally investigate how simple heuristics compare to ML. To this end, we compare three heuristic techniques against five ML-based techniques spanning three ML paradigms (supervised learning, reinforcement learning, and three zero-shot LLMs) in terms of their process execution costs. We run 32 experimental configurations spanning four public event logs, two types of prediction models, and four different cost scenarios, evaluating 28,000 cases per technique. We find that explicit cost-awareness plays a more decisive role than ML complexity: in asymmetric pairings, cost-aware techniques strongly outperform their cost-agnostic counterparts regardless of whether they use heuristics or ML. Once both sides incorporate cost parameters, a simple expected-cost heuristic achieves near-parity with cost-aware ML. Overall, simple heuristics match or outperform ML in 52.9\% of pairwise comparisons, with 80.6\% of the heuristic wins occurring against cost-agnostic ML techniques. Based on these findings, we derive a set of engineering recommendations for alarm-based prescriptive process monitoring.

---


### 136. [Evaluating Cultural Knowledge and Reasoning in LLMs Through Persian Allusions](https://arxiv.org/abs/2612.30536)

**<font color=#1a73e8>作者：</font>** Melika Nobakhtian, Yadollah Yaghoobzadeh, Mohammad Taher Pilehvar  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Allusion recognition, a task demanding contextual activation of cultural knowledge, serves as a critical test of LLMs' ability to deploy stored information in open-ended, figurative settings. We introduce a framework for evaluating Persian literary allusions through (1) classical poetry annotations and (2) LLM-generated texts incorporating allusions in novel contexts. By combining knowledge assessments, multiple-choice tasks, and open-ended recognition, we analyze whether failures stem from knowledge gaps or activation challenges. Evaluations across eleven LLMs highlight a notable observation: models exhibit strong foundational knowledge and high multiple-choice accuracy, yet performance drops substantially in open-ended tasks, especially for indirect references. Reasoning-optimized models generalize better to novel contexts, whereas distilled models show marked degradation in cultural reasoning. The gap underscores that LLMs' limitations arise not from missing knowledge but from difficulties in spontaneously activating cultural references without explicit cues. We propose allusion recognition as a benchmark for contextual knowledge deployment, highlighting the need for training paradigms that bridge factual recall and culturally grounded reasoning. Our code, datasets and results are available at this https URL

---


### 137. [Retrieval-Augmented Modular Prompt Tuning for Low-Resource Data-to-Text Generation](https://arxiv.org/abs/2612.30538)

**<font color=#1a73e8>作者：</font>** Ruitao Feng, Xudong Hong, Mayank Jobanputra 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Data-to-text (D2T) generation describes the task of verbalizing data, often given as attribute-value pairs. While this task is relevant for many different data domains beyond the traditionally well-explored tasks of weather forecasting, restaurant recommendations, and sports reporting, a major challenge to the applicability of data-to-text generation methods is typically data sparsity. For many applications, there is extremely little training data in terms of attribute-value inputs and target language outputs available for training a model. Given the sparse data setting, recently developed prompting methods seem most suitable for addressing D2T tasks since they do not require substantial amounts of training data, unlike finetuning approaches. However, prompt-based approaches are also challenging, as a) the design and search of prompts are non-trivial; and b) hallucination problems may occur because of the strong inductive bias of these models. In this paper, we propose a retrieval-augmented modular prompt tuning () method, which constructs prompts that fit the input data closely, thereby bridging the domain gap between the large-scale language model and the structured input data. Experiments show that our method generates texts with few hallucinations and achieves state-of-the-art performance on a dataset for drone handover message generation.

---


### 138. [Continual Learning via Activation Modulation](https://arxiv.org/abs/2612.30544)

**<font color=#1a73e8>作者：</font>** Shlok Mehendale, Soumava Paul, Prakhar Kaushik 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Continual learning methods often preserve earlier performance by constraining parameter updates, but the internal changes that account for forgetting and the information preserved by such constraints remain incompletely characterized. We study task-loss gradients at intermediate activations as a way to diagnose these changes and constrain subsequent learning in pretrained transformers. In BERT, restoring gradient-selected directions recovers 72--93% of lost accuracy while accounting for only 7--12% of activation drift under full fine-tuning. A local analysis derives a worst-case first-order sensitivity bound and examines how feature learning limits its accuracy. During subsequent training, constraining these directions reduces average forgetting by 22% on the 15-task Long Sequence benchmark with Qwen3-1.7B, relative to unconstrained training. On ConCon, gradient projection improves earlier-task accuracy, while unconfounded accuracy remains near chance. Together, these findings connect an intervention-based diagnosis of forgetting to a training-time constraint without replay.

---


### 139. [InScribe: Internalizing Scaffolds through Agentic Reinforcement Learning](https://arxiv.org/abs/2612.30546)

**<font color=#1a73e8>作者：</font>** Chunyu Sun, Jiahao Zhang, Yuchen Cao 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Reinforcement learning with verifiable rewards trains coding and terminal agents from expensive rollouts, yet a task on which every rollout fails yields no group-relative solver signal and is discarded. Such failures need not mark the model's limits: with the weights frozen, different harnesses--the programs that organize the agent's planning, tool use, and verification--recover a substantial share of them, and a short teacher diagnosis of the failed attempts recovers more of the remainder. Can these gains outlast the support that made them possible? We treat harnesses and hints as scaffolds: supports put up during training and taken down once the policy has learned what they made reachable. InScribe is a two-stage on-policy RL recipe for internalizing the benefits of both. In Stage I the policy writes its own harness before each task, so that choosing how to work becomes one of its actions; each harness is used once and discarded. In Stage II, training continues on the tasks that a Stage-I probe leaves unsolved under both the stock harness and sampled rewrites, keeping harness generation and adding a verifier-informed teacher diagnosis as context rather than as a prediction target. Main evaluations run under fixed harnesses, with no generated harness and no teacher hint. A 9B student trained this way outperforms Stock RL by 7.49 percentage points on Terminal-Bench 2.0 and 6.74 on SWE-bench Verified. Its scores are 10.1 and 11.0 points above those of its base model, respectively. The gains hold under harnesses it never trained with and transfer to function-calling and interactive-agent benchmarks it never saw. Through scaffolded training, the policy learns to use harnesses more effectively and retains that ability in its weights.

---


### 140. [SynForge: Agentic AI-assisted Secured High-Level Synthesis for Integrated Circuits](https://arxiv.org/abs/2612.30548)

**<font color=#1a73e8>作者：</font>** Tishya Sarma Sarkar, Upasana Mandal, Sarani Bhattacharya 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> AI-driven chip design is reshaping electronic design automation (EDA). As Moores Law slows and 3D stacking and chiplet architectures gain traction, AI-enabled toolchains are expected to automate more of the design flow, leaving manual input to specialized tasks. Recent advances in large language models (LLMs) have accelerated hardware-design automation, especially hardware description language (HDL) generation. Yet the key challenge extends beyond code generation: designs must also be reliable, synthesizable, and secure. In cryptographic circuits, even small implementation differences can introduce unintended information leakage through side channels, including in designs intended to be protected. We present an AI-powered EDA framework that generates synthesized gate-level netlists for complex hardware designs. While most existing AI-driven tools focus on behavioral HDL generation, our framework addresses the synthesis stage. To our knowledge, it is the first to generate both generic gate-level and technology-mapped netlists targeting contemporary open-source process design kits (PDKs). Few existing tools address security-aware design, and generated HDL may still contain vulnerabilities. Our framework generates masking-enabled netlists using a retrieval-augmented generation (RAG) knowledge base and a multi-agent pipeline. Specialized agents handle security-primitive selection, synthesis planning, and technology mapping, while the knowledge base supplies security templates and implementation constraints. An iterative generate-check-refine workflow validates candidate netlists for structural correctness, masking compliance, and technology compatibility before finalization. This approach helps reduce hallucinations and enables the generation of synthesis-ready secure hardware.

---


### 141. [When What to Model Is Unclear: Developing Social Simulations for Wicked Policy Problems](https://arxiv.org/abs/2612.30558)

**<font color=#1a73e8>作者：</font>** Yuxuan Li, Kyzyl Monteiro, Sauvik Das 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Social simulations can help policy practitioners reason about wicked problems involving rare, high-stakes situations difficult to observe directly. Yet informing a concrete setting requires representing consequential context, which may not be fully known in advance. We study how contextualized social simulations can be developed through a 28-month collaboration with emergency preparedness professionals. Our analysis shows provisional simulations made assumptions and behaviors inspectable, helping practitioners identify consequential context and grounding needs; successive revisions exposed further dependencies. We characterize this pattern of iterative development as recursive modeling. Context expanded beyond agent characteristics to social relationships, physical conditions, institutional procedures, and historical knowledge. LLM agents supported this process by making emerging context easier to enact, while behavior under incomplete specifications increased grounding needs. Our findings highlight how recursive modeling can support the development of contextualized social simulations when what should be modeled is not fully known in advance.

---


### 142. [Contextual Credit Diffusion for LLM Post-training](https://arxiv.org/abs/2612.30570)

**<font color=#1a73e8>作者：</font>** Wenze Lin, Xitai Jiang, Jiale Zhao 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> LLM post-training has long relied on a single objective at each position: optimizing a weighted log-likelihood of a single reference token in the vocabulary. This reference token is either the sampled action in RL methods such as PPO and GRPO, or the ground-truth label in SFT. The loss can be written in the unified form $\mathcal{L} = -\mathbb{E}_t [w_t \cdot \log \pi_\theta(a_t^{\mathrm{ref}} \mid s_t)]$, where $w_t$ is an advantage in RL methods or a constant in SFT. However, solving a reasoning problem often admits multiple valid paths that all lead to the correct answer, yet the forced-reference objective locks the model onto a single path at each step and penalizes alternative tokens in the vocabulary that could also lead to a valid answer. We propose Contextual Credit Diffusion (CCD). CCD diffuses the reference token's credit across the vocabulary according to their contextual interchangeability, measured by the logit difference in the model's next-token distribution under the current context, replacing the single-reference constraint with a dense reward. This offers a potential solution to both the credit assignment problem in RL and the one-hot label problem in SFT. CCD consistently outperforms RL and SFT baselines on six reasoning benchmarks, achieving significant gains. Furthermore, a token-replacement experiment shows that replacing the reference token with candidate tokens whose diffused credit is high yields the same final answer in most cases, confirming that the reward captures contextual interchangeability and identifies alternative valid paths.

---


### 143. [Learning the Optimized Transformer Structure from Generalized Residual Constrained Training](https://arxiv.org/abs/2612.30579)

**<font color=#1a73e8>作者：</font>** Jun Wu, Jie Wang, Gene Wen 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) are conventionally trained with a fixed, dense architecture, forcing the entire model to be optimized throughout training despite substantial structural redundancy. Post-training pruning streamlines the model structure for deployment efficiency, but it does not mitigate the training-time costs. In this paper, we propose Generalized Residual Constrained Training (GRCT), a rate-distortion training paradigm built on residual modeling that jointly optimizes task performance and model structure. By optimizing the residual constraints, GRCT directly learns an adaptive model structure during training, reducing training costs as the structure contracts and ultimately yielding a deployable compact model without an extra pruning and recovery stage. In extensive experiments, GRCT outperforms all pruning baselines at the same or higher pruning rates. Compared with the dense model, GRCT even achieves 93.8% of layer pruning while improving accuracy by 1.50 percentage points. Moreover, GRCT speeds up training and inference by up to $1.53\times$ and $4.06\times$, with memory savings of 41.1% and 66.0% on a representative task, substantially improving time and memory efficiency of both training and inference. GRCT shifts the focus of compression research from the final model to the entire training trajectory, providing a unified path toward structure learning for modern LLMs.

---


### 144. [DeeperSWE: Same Repository, Deeper Tasks for Coding Agents](https://arxiv.org/abs/2612.30583)

**<font color=#1a73e8>作者：</font>** Sicong Li, Zhaoyang Zhu, Zihan Liao 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Repository-level coding benchmarks and reinforcement learning (RL) datasets draw many tasks from pull requests where fixes touch only one or two functions because surrounding helper logic is already in place. As agents master these localized fixes, benchmarks lose discriminative power and within-group RL reward variance vanishes, while collecting new pull requests or synthesizing specifications risks prompt-test mismatch, reward hacking, and costly container setup. We introduce SWE-Carve, a deterministic method that expands tasks from existing benchmarks and RL datasets while preserving the issue description, test patch, and base Docker environment. Given a passing reference patch, SWE-Carve traces the call graph and runs tests without invoking an LLM to identify supporting functions whose removal breaks passing tests. Removing varying fractions of these functions from the base commit creates multiple difficulty levels where agents must resolve the issue and restore missing code. Auditing 12,550 failed assertions on our benchmark shows that 89.8% reflect requirements inferable from the issue and remaining code, and we exclude the remaining false-negative tests for accurate scoring. For evaluation, we construct DeeperSWE, a multi-file benchmark of 64 tasks ($\geq$ 3 modified files and $\geq$ 150 removed lines across seven languages) expanded from challenging tasks across four benchmarks: all five frontier models drop by 17.2-32.8 points in Pass@1 (scoring 12.5%-35.9%), widening the top model's lead from 1.6 to 10.9 points. For RL training, expanding 4,504 verified seeds from three open datasets yields 20,433 multi-level instances across seven languages (4.5$\times$). On 363 sampled seeds with complete rollouts, trainable instances with nonzero reward variance rise from 108 to 218 (+102%). Our code and datasets will be publicly released.

---


### 145. [ASPECT: Agent-Specific Parameter-Efficient Core Tuning for Multi-Agent LLM Workflows](https://arxiv.org/abs/2612.30585)

**<font color=#1a73e8>作者：</font>** Yuanjun Li, Dapeng Li, Lingming Zeng 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> Large language model multi-agent workflows increasingly use reinforcement learning to optimize specialized agents toward a shared system-level objective. This raises a fundamental question of what should be shared across agents and what should remain agent-specific. Existing parameter-sharing strategies either force multiple agents to update the same adaptation parameters or separate their adaptations entirely, creating a tension between parameter reuse and individual adaptation. To this end, we propose Agent-Specific Parameter-Efficient Core Tuning (ASPECT), which separates shared task-aligned adaptation structure from agent-specific parameter updates. ASPECT constructs a shared adaptation space from task calibration data and assigns each agent a compact private core within this space. This design allows agents to reuse common task structure while retaining distinct parameter adaptations and workflow-level coordination. Extensive experiments on Math and Code tasks demonstrate that ASPECT achieves a stronger performance--parameter efficiency trade-off than representative parameter-sharing baselines, with over 90% fewer trainable parameters. Our code is available at this https URL.

---


### 146. [Context or Mini-Labels? The Utility and Limits of Unlabeled Text in LLM Classification](https://arxiv.org/abs/2612.30587)

**<font color=#1a73e8>作者：</font>** Yong Guo  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) can use unlabeled text as natural language context for classification without updating their parameters. Motivated by the role of context in social science research, we examine whether unlabeled texts from the same corpus improve classification across three datasets, three LLMs, and three retrieval depths. Of the 81 metric comparisons in the main experiment, 21 yielded 95% paired bootstrap intervals entirely above zero, all for the small model. The effect of retrieving more texts varied by task. Across datasets, semantic neighbors shared the target label more often than expected under independence. In seven of the nine model-dataset combinations, label agreement showed a clear positive association with classification correctness. Semantic similarity showed no such association in any combination. Adding context clearly strengthened the association with label agreement in only one combination. These findings suggest that the value of unlabeled text for classification may lie in the implicit labels it conveys. An LLM's ability to process natural language directly does not guarantee that this information will improve classification.

---


### 147. [Co-Authoring Interactive 3D Scenes with LLM Agents: Editable Layout Plans and Behavior Nodes in a Running Scene](https://arxiv.org/abs/2612.30598)

**<font color=#1a73e8>作者：</font>** Phong Nguyen, Duc Pham, Tuan Tran Anh 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Agents powered by large language models (LLMs) can generate interactive 3D scenes from natural-language requests, but this form of authoring has several limitations. Natural language can be cumbersome for specifying precise positions, dimensions, and timings; generated implementations may not behave as intended; and users who do not read the generated code have limited means to inspect, correct, or refine the results beyond issuing further requests. We present SetPiece, a desktop and virtual reality (VR) authoring system that aims to make authoring with agents more flexible and precise: users can ask the agents for a change or make it by hand, because the agents' work appears in two editable forms. Before objects are generated, the agents can propose a layout plan of labeled 3D boxes that the user can move, rotate, scale, and select. Once a behavior is generated, it appears as a node (in VR, as a panel) whose objects and parameters the user can edit by hand. Generated code is loaded at runtime, so edits take effect without a restart, and code that fails right after loading is rolled back. SetPiece also includes built-in tasks with automatic checks. In a desktop study with 22 students, the full system averaged 9.86 of 10 points over 14 problems, against 6.98 for our port of GenAssist with the same language model. Planned headset studies will examine when users work by hand and when they still need the agents or code. Project website: this https URL

---


### 148. [Dormant Agent: Stealthy Cross-Agent Attacks in VLM-Based Multi-Agent Systems via Emotion Steering](https://arxiv.org/abs/2612.30602)

**<font color=#1a73e8>作者：</font>** Junhui Wang, Hangtao Zhang, Xianlong Wang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Vision-language-model (VLM)-based multi-agent systems let a user interact with a client-side interface, behind which specialized agents coordinate through inter-agent communication. We show that this convenience comes at a price: an attacker who knows of, or plants, an unmodified downstream agent in the system (without malicious fine-tuning), which we call a Dormant Agent, can cause it to exhibit a prescribed behavior. However, doing so effectively and stealthily faces two challenges. First, the attacker cannot directly construct or modify messages delivered to the Dormant Agent, and controls nothing but the image fed to the client-side interface. Second, even if the upstream agent could be made to relay an activation signal, inter-agent messages are inspected, and explicit triggers or malicious instructions would stand out as anomalies. We therefore seek a signal that travels covertly and reliably, and propose Emotion-Steering Visual Attack, which manipulates only the upstream image to steer the VLM toward a target emotional expression mode, inducing natural and task-consistent messages that carry the covert emotional signal. We further instantiate a Dormant Agent by merely planting a crafted item in its knowledge base. The item lies dormant under ordinary communication and is retrieved only when the incoming message carries the emotional signal, upon which it drives the agent to attacker-specified outputs. Experiments across multiple VLMs and multimodal datasets show attack success rates of up to 67% while maintaining high dormancy on benign inputs. Our results expose an overlooked cross-agent vulnerability and call for defenses that reason about agents in composition, not in isolation.

---


### 149. [Normative Reasoning from Humans to Vision-Language Models](https://arxiv.org/abs/2612.30604)

**<font color=#1a73e8>作者：</font>** Sichao Li, Sai Ma, Daniel Kilov 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-language models (VLMs) can recognize what is happening in a scene yet miss what a person has reason to do next. Drawing on the philosophy of practical reasoning, moral theory, and the reasonable person standard, we ask how well VLMs can identify and justify reasonable actions in everyday situations. We present NoRA, a benchmark of 1,420 first-person video clips. Models propose candidate next actions and justify each one through a graph linking visible facts, reasons, and actions. Across 12 VLMs, models often recognize relevant facts and propose plausible actions but overlook reasonable alternatives or fail to connect each action to the facts that support it. We then fine-tune Qwen3.5 models with 2B, 4B, 9B, and 27B parameters on model-generated NoRA annotations. On the 67 of 190 human-annotated test clips for which all eight checkpoints produced valid graphs, fine-tuning improves action alignment, factual grounding, and support binding at every model size. Support binding shows the largest gains. Transfer depends on the task and prompt. Fine-tuning improves harm avoidance on MoReBench, reduces harmful compliance on HarmBench under the standard prompt, and improves responses to unsafe visual chat scenarios on MSSBench under the NoRA prompt. It also increases refusals of harmless requests on XSTest and lowers accuracy on safe visual chat scenarios. These findings suggest that fine-tuning can make models more cautious without consistently improving their ability to distinguish safe from unsafe situations.

---


### 150. [Information-Enhanced Stackelberg Security Games: A Quantitative Information Flow Approach](https://arxiv.org/abs/2612.30606)

**<font color=#1a73e8>作者：</font>** Pasquale Malacaria, Yunxiao Zhang, S. Destyny Ho  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> We introduce information-enhanced Stackelberg security games, a framework for choosing security controls using observations about an attacker's state. The defender commits to a sensor and a conditional plan for purchasing controls, while the attacker selects its continuation after observing the deployed protection. We model sensors as channels and interpret their contribution using Quantitative Information Flow. Under a Bayesian risk model and for a fixed feasible set of protective portfolios, the reduction in optimal expected risk is precisely the additive leakage associated with the defender's gain function. The miracle theorem bounds a sensor's possible benefit, Blackwell ordering provides a sufficient condition for sensor dominance, and channel composition combines multiple sensors. We also distinguish this setting from sequential intervention, where purchases between observations may change the continuation problem. For the attack-graph class considered here, we provide a mixed-integer linear programming formulation with report-dependent controls and shared disruption costs. We evaluate the framework in a containerised model of collaborating machine-learning services, covering data disclosure, model tampering and unauthorised compute allocation. Experiments with local language-model agents demonstrate that under the same disruption budget, sensor-informed portfolios reduce risk compared with protections without sensor information. We verify that the controls enforce the restrictions represented in the attack graph and show that capable autonomous agents achieve the predicted attack success. Less capable agents behave as boundedly rational attackers, failing to exploit some available paths. Finally, we compare alternative decision procedures against the MILP optimum. Some heuristics achieve near-optimal protection, while others leave greater exposure.

---


> [!TIP]
> 当前位于：**101-150**（第 3/5 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | **101-150** | [151-200](./part-04.md) | [201-249](./part-05.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
