# 🧠 大模型相关研究 | 2026年12月07日

> 本类共 **274** 篇论文：已确认 **254** 篇，待复核 **20** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**101-150**（第 3/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | **101-150** | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-274](./part-06.md)

---

### 101. [JPT-Pruner: Joint Patch-Token Pruning for Vision-Language-Action Models](https://arxiv.org/abs/2612.05108)

**<font color=#1a73e8>作者：</font>** Zhengxin Li, Chongzhen Tian, Hui Yuan 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Visual pruning in vision-language-action (VLA) models faces a trade-off: pruning patches before the visual encoder (VE) reduces encoding cost but causes information loss, whereas pruning tokens before the large language model (LLM) better preserves task performance but leaves VE computation unchanged. To balance these trade-offs, we propose JPT-Pruner, a training-free framework that jointly prunes patches before the VE and tokens before the LLM using independent retention budgets, without modifying the VLA architecture. Specifically, we use the LLM attention maps from the previous observation to predict the patch and token importance maps of the current observation through inter-observation visual matching. The predicted importance maps guide both patch and token pruning without extra full-token inference passes. On four LIBERO suites with $\pi_{0.5}$, JPT-Pruner (token-only) saves 51.73% of average per-episode FLOPs with a success rate (SR) drop of only 0.02 percentage points; JPT-Pruner (patch-only) achieves the lowest VE cost; and JPT-Pruner (joint) nearly halves the unpruned model's VE cost with an SR drop of 0.40 percentage points. Latency measurements confirm full-pipeline speedups. Further evaluations on OpenVLA-OFT and a real robotic platform support the applicability of our method across models and in real-world settings. Code will be publicly released.

---


### 102. [How to Create a Benchmark: Benchmark Best Practices in the Agentic Era](https://arxiv.org/abs/2612.05127)

**<font color=#1a73e8>作者：</font>** Josip Vrdoljak, Manuj Garg, Akash Singh 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Frontier AI systems have moved from single-turn instruction following and self-contained reasoning to autonomous, tool-using agents, and are beginning to approach self-evolving workflows. This transition has changed what evaluation must measure. Empirical audits show frequent construct-, task-, and outcome-validity flaws across widely used agent benchmarks, including brittle or incomplete verifiers, exploitable execution harnesses, data contamination, and missing statistical tests. Combining recent evaluation standards, surveys, and security audits with direct benchmark-building experience, this paper outlines a lifecycle methodology for designing agentic benchmarks. We defend four positions: tasks should reflect genuine business and industrial value, be authored and/or specified by domain experts, sit inside the frontier difficulty band, and produce diagnostic outputs rather than only an aggregate mean. We examine two primary engineering bottlenecks in detail: stateful reinforcement-learning (RL) execution environments (tool validity, state isolation, the time-invariance trade-off, and security hardening) and agentic rubric design. For rubrics, we introduce an orthogonal Four-Axis Agentic Rubric Taxonomy (Evaluation Surface, Verification Mechanism, Scoring Semantics, and Criterion Origin), paired with fairness rules, human-judge pilot validation, and control-submission quality assurance. Finally, we illustrate promising directions in practice through ExpertCrowd-SWE (executable multi-file software engineering) and Top-MC (advisory management consulting), and summarize our recommendations in a Five-Stage Agentic Benchmark Blueprint.

---


### 103. [Normative Anatomical Modelling for Fair Glaucoma Diagnosis in Vision-Language Models](https://arxiv.org/abs/2612.05130)

**<font color=#1a73e8>作者：</font>** Yupeng Zhang, Usman Naseem, Jinman Kim  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> In ophthalmology, a normal cup-to-disc ratio (CDR) is inherently relative: it depends on optic disc size, which varies systematically across human populations. Consequently, vision-language models (VLMs) trained against a single population-averaged norm frequently misinterpret a physiologically large cup within a large disc as a sign of glaucoma, an error we formalise as anatomical conflation. Existing fairness paradigms mitigate bias by suppressing demographic-correlated features, thereby discarding the anatomical signals clinicians rely on to calibrate normative baselines. To resolve this, we reframe algorithmic fairness as normative modelling: predicting pathology conditioned explicitly on a patient's anatomical phenotype, mirroring clinical benchmarks such as Moorfields Regression Analysis. We propose Physio-MoE (Physiological Mixture of Experts), which infers a disc-size phenotype directly from the fundus image to soft-gate phenotype-specific LoRA experts over a frozen backbone, requiring no explicit demographic labels at inference. We first validate the clinical premise on Harvard-FairVLMed: healthy vertical CDR (vCDR) rises monotonically with disc size (Kendall $\tau = 0.41$), 84\% of healthy large-disc eyes fall inside the vCDR range of glaucomatous small-disc eyes, and phenotype-conditioned norms remove 94\% of the resulting false-positive-rate (FPR) disparity. Across three cohorts (Harvard-FairVLMed, Harvard-GF, and the Brazilian BRSET; nearly 30,000 images) and three contrastive and generative backbones, Physio-MoE improves both performance (AUC) and fairness (demographic-parity difference, DPD) over matched baselines in all nine configurations. It also significantly compresses the true-positive-rate (TPR) gap across eight Race $\times$ Gender $\times$ Age subgroups from 40.9\% to 21.0\%, demonstrating a robust path toward clinically aligned, equitable ophthalmic AI.

---


### 104. [Training-Free Improvement with Translation-Instruction Soft-Token Injection for Indonesian Retrieval Augmented Generation](https://arxiv.org/abs/2612.05132)

**<font color=#1a73e8>作者：</font>** Tjeng Wawan Cenggoro, Ganjar Widiatmansyah, Evan Purnama  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Off-the-shelf multilingual text-embedding models often underperform on Indonesian relative to high-resource languages such as English, and the usual remedy, fine-tuning, is costly and must be repeated whenever the base model changes. We study whether embedding quality on Indonesian can be improved without any parameter updates, using only interventions on the model input. We first show that prepending or appending a short natural-language translation-instruction to each text can shift its embedding toward the representation space of a higher-resource language, where the model is stronger; our hypothesis is that this shift yields a higher-quality embedding vector, one that produces better pairwise similarity and retrieval performance, and we tested this directly on downstream benchmarks. We then propose a training-free method that compresses such an instruction into a single dense vector, a soft token, and injects it directly in embedding space at inference time. The soft token is computed once from an unlabeled corpus by pooling the instruction's token embeddings using the attention each instruction token receives, and is reused across all inputs. Because the injection acts only on the input embedding sequence, it is compatible with standard inference engines such as vLLM. On three Indonesian benchmarks covering semantic relatedness and retrieval, and across five recent open-weight embedding models, a training-free input-side intervention improves over the untuned baseline in most model and task settings (11 of 15).

---


### 105. [GROVE: Rethinking Evaluation of Function-Conditioned Protein Design -- Target Specificity or Reference Overlap?](https://arxiv.org/abs/2612.05134)

**<font color=#1a73e8>作者：</font>** Leandro Yu Jin Liang, Bin Feng, Zi-Ang Ma 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Function-conditioned protein design maps a functional specification to a protein sequence. Benchmarks report alignment and foldability alongside novelty and diversity. These measurements do not identify whether a high alignment score reflects target response, reference overlap, or compatibility with many specifications. On public PDFBench outputs, exact retrieval outscores the evaluated generators on alignment in both task settings. Conversely, unconditioned protein language models largely clear the reference gate while ranking their assigned specification near chance. We introduce GROVE, a candidate-level diagnostic vector with two complementary audits. Reference control tests target preference over a fixed control together with a declared-reference gate; same-task target ranking compares the assigned specification against the full task pool. Structural and annotation evidence remain separate supporting diagnostics. InterPro conditioning improves average target ranking across two scorers and a separate three-seed generation experiment. However, reference-control gains depend on the reference bank, search settings and control texts. GROVE distinguishes exact retrieval, reference-distant but specification-insensitive generation, and scorer-consistent evidence of functional conditioning without treating computational diagnostics as biological validation.

---


### 106. [COMICA: A System for Collaborative Multimodal Iteration in Computer-Aided Design](https://arxiv.org/abs/2612.05143)

**<font color=#1a73e8>作者：</font>** Tao Wu, Yan Li, William P McCarthy 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> We study the problem of collaborative design creation on 2D computer-aided design (CAD). A human designer starts with a target design in mind. The designer then communicates to an AI agent over multiple iteration rounds on how to edit the design, using both freehand drawings and text, until it matches the target design. Analyzing 2,415 rounds of human-human collaborative design iteration from an existing corpus, mrCAD, reveals that humans often (88.2% of the time) only explicitly communicate how to change part of the design, while implicitly assuming that the changes will not break existing geometric relationships between parts. Building on this observation, we develop COMICA, a collaborative agent for 2D CAD capable of grounding multi-modal (drawing and text) edits while maintaining consistent geometric relationships across iterations. COMICA represents a design in two parts: a hierarchical tree consisting of low-level primitives (e.g., circles, arcs, lines) and high-level structures (e.g., repetitions, mirroring), and a constraint set over the nodes of the tree (e.g., alignment, concentricity). In each round, COMICA grounds the editing instruction by first using a VLM to generate a set of patches that alter the tree and the constraint set, then runs a differential constraint solver to align the geometries of the updated tree to match the constraints. In two user studies (n=80), COMICA reduced the time humans spent per successful design creation by about 20% against a baseline that uses a VLM to directly edit the design. In an offline evaluation, COMICA reduces rounds with structural, constraint, or unintended-edit failures from 31.7% to 19.3% with GPT-6 Astra and from 23.7% to 12.2% with Claude Opus 5.5.

---


### 107. [Garbage In, Verified Out When the Verifier Is Wrong](https://arxiv.org/abs/2612.05155)

**<font color=#1a73e8>作者：</font>** Kervin Joshua Lucas, Inhi Kim  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> A growing family of AI systems lets a large language model propose an answer and accepts it only after an external checker, called a verifier, approves it. The design assumes that the verifier is right. This retrospective case study examines a pipeline for repairing household travel-survey records in which the verifier was wrong, because a data-loading defect made it compute travel speeds from a column that did not hold trip distance. Its speed alerts therefore asserted violations that the data could not support, which we call phantom constraints, and six language models, from GPT-4o to a local 7B model, completed 10,090 person-level repairs against them without a single refusal. The prompt required the models to resolve every alert, so compliance was expected, and nothing in the loop checked the verifier. Model output that questioned the faulty distance value appeared in at least 0.38% of repairs (95% CI [0.26, 0.51]), a floor under our coding rubric because responses that the keyword search did not flag were not sampled. In the pipeline as run, walking among affected travelers fell from roughly seven in ten trips to under one in ten for five of the six models. We argue that such repair loops need explicit checks on where the verifier's inputs come from.

---


### 108. [Multivariate Time Series Causal Foundation Model with In-Context Learning](https://arxiv.org/abs/2612.05159)

**<font color=#1a73e8>作者：</font>** Mehmet Yigit Balik, Pekka Marttinen, Harri Lähdesmäki  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Predicting how a dynamic system evolves under a sequence of interventions is central to healthcare, economics, and engineering, and is complicated by time-varying confounding when treatments depend on history. Classical methods are trained from scratch per dataset and predict a single scalar outcome. Prior-data fitted networks (PFNs) enable training-free inference, but temporal PFNs either lack interventions or predict only one target variable, ignoring how the other covariates respond to treatment. We introduce MTS-CFM, a multivariate time series causal foundation model that forecasts every variable of the system, both the outcome and all covariates, over a multi-step horizon under a planned treatment sequence. Given an individual's history, a context set of related trajectories, and the treatment plan, it predicts the entire horizon in one forward pass without fine-tuning. MTS-CFM is trained entirely on synthetic trajectories sampled from a prior over temporal structural causal models with explicit treatment assignment. Without task-specific training, it performs competitively with domain-trained baselines and a causal PFN on interventional outcome prediction, while forecasting time-varying covariates more accurately than comparable baselines. These results make in-context learning a practical route to causal forecasting under dynamic treatments.

---


### 109. [GameStation: Benchmarking Multimodal Agents on Long-Horizon Modern Games](https://arxiv.org/abs/2612.05164)

**<font color=#1a73e8>作者：</font>** Xiaoran Shang, Zhenyu Wu, Zonglin Li 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Advancements in multimodal large language models (MLLMs) have sparked growing interest in their ability to perform long-horizon agentic tasks, with an increasing demand for rigorous evaluation of frontier agents over extended interactions. In this context, video games continue to serve as evaluation platforms due to their inherently diverse challenges, dynamic environments, and measurable outcomes. However, existing game benchmarks often rely on symbolic observations, constrain interaction to fixed agent loops, or focus on short episodes, limiting their coverage of sustained multimodal decision-making and compatibility with modern agent harnesses. To bridge this gap, we introduce GameStation, a benchmark for fine-grained evaluation of multimodal agents on long-horizon tasks in modern video games. It comprises 130 tasks across nine games covering puzzle and spatial reasoning, strategic planning, compositional execution, and sensorimotor control, with task templates supporting further expansion. Furthermore, we introduce GameStationHarness (GSH), an extensible harness designed to support reliable agent execution on game tasks spanning hundreds or thousands of interaction rounds. Evaluations of frontier proprietary and open-source MLLMs and GUI-native models show that even the strongest models struggle to complete these tasks, while overall assessment scores vary by more than 40 points across models. Further experiments demonstrate the effectiveness of GSH compared with existing game harness, as well as provide insights into how harness design affects task performance and decision cost across models.

---


### 110. [Generative Multi-Label Image Classification Using a Fixed-Routing Mixture of Experts](https://arxiv.org/abs/2612.05171)

**<font color=#1a73e8>作者：</font>** Heng Tian  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multi-Label Image Classification (MLIC) aims to predict multiple semantic labels for a given image. Existing methods typically model label dependencies within a unified parameter space using graph-based or attention-based architectures. However, diverse label co-occurrence patterns exhibit distinct semantic structures and statistical properties, making them difficult to capture within a single shared parameter space. To address this issue, we propose a generative MLIC framework based on Fixed-Routing Mixture-of-Experts (FR-MoE), which explicitly models label co-occurrence through expert specialization. Specifically, we replace Feed-Forward Network layers in the Transformer with multiple independent experts and pre-assign correlated labels to the same expert according to label co-occurrence statistics. Unlike conventional Mixture-of-Experts (MoE) methods relying on learnable dynamic routing, FR-MoE adopts a deterministic routing strategy defined before training, avoiding routing instability and eliminating the need for auxiliary load-balancing losses. This design improves optimization stability while maintaining strong modeling capability. Furthermore, we investigate the influence of expert scale and model capacity in generative MLIC. Results show that increasing expert capacity significantly improves performance on datasets with large label spaces, demonstrating the effectiveness of MoE in modeling complex label co-occurrence patterns. Based on this observation, we design an expert configuration to balance model capacity and computational efficiency. Experiments on four benchmarks, including VOC, COCO, NUS-WIDE, and VG500, demonstrate that FR-MoE achieves competitive performance across all datasets and improves the modeling of complex label dependencies.

---


### 111. [SQLConsensus: Confidence Estimation in Text-to-SQL from Structural and Execution Agreement](https://arxiv.org/abs/2612.05176)

**<font color=#1a73e8>作者：</font>** Jaeyun Park, Yongbin Choi, Donghee Choi 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> While large language models (LLMs) translate natural language questions into Structured Query Language (SQL) with strong accuracy, an incorrect query often executes without error and returns results that users cannot distinguish from correct ones. Reliable deployment thus requires flagging uncertain outputs for review. We address confidence estimation for Text-to-SQL, the task of assigning each generated query a score that reflects how likely it is to answer the question. Existing estimators derive the score from agreement among generated queries but measure it on a single side, either the recurrence of their clauses or their execution results. Clauses that recur in queries returning different results can still raise confidence in an incorrect prediction, and identical results on one database do not show that two queries reach them in the same way. To overcome these limitations, we propose SQLConsensus, which estimates the confidence from both structure and execution, comparing the clause forms of the generated queries only among those that return the result of the prediction. Across four LLMs on two general-domain benchmarks and one clinical-domain benchmark with two databases, SQLConsensus improves the area under the receiver operating characteristic curve (AUROC) over the strongest baseline by 7.0 points on average and makes the fewest errors among its 10% most confident queries in fourteen of the sixteen settings. Analyses show that removing either structure or execution lowers the mean AUROC.

---


### 112. [RubricRobustness: Evaluating the Sensitivity of Rubrics-Based Benchmarks to Simple Perturbations](https://arxiv.org/abs/2612.05184)

**<font color=#1a73e8>作者：</font>** Manasi Sharma, Brad Kenstler, Bing Liu  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> The advancement of Large Language Models (LLMs) into higher-level reasoning domains has rendered traditional heuristic evaluators insufficient for long-form open-ended responses, precipitating the widespread adoption of rubric-based benchmarks. While these frameworks utilize expert-curated criteria and LLM-as-a-judge to assess open-ended generation, the intrinsic robustness of these evaluation harnesses to fundamental validity assessments remains critically under-investigated. To bridge this gap, we introduce RubricRobustness, a systematic sensitivity analysis framework that subjects these benchmarks to three common sense perturbations: semantic negation, stochastic deletion and irrelevant addition. We investigate the extent to which manipulating the semantic veracity of a model's response impacts its resulting score by applying the robustness framework to two of the most popular rubrics-based benchmarks: HealthBench and WildBench. Our findings reveal systematic vulnerabilities: while both benchmarks respond sharply to semantic negation (e.g., degradation slopes of approximately -0.38 on HealthBench and -0.55 on WildBench), they are substantially less responsive to irrelevant addition, often requiring over 35% of sentences to be perturbed before inducing even a 25% score drop. We argue that perturbation-based sensitivity analyses of this form are a necessary prerequisite for validating rubric coverage, ensuring that automated evaluation frameworks reliably penalize basic semantic failures. We will release our framework as an open-source tool for building more resilient benchmarks.

---


### 113. [CoPlan: Interactive Floorplan Co-Design with Structured Spatial Reasoning and Adaptive Memory](https://arxiv.org/abs/2612.05197)

**<font color=#1a73e8>作者：</font>** Mingchen Gao, Tianyou Bai, Zixiang Zhang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Floorplan design involves repeated discussions between users and designers as they clarify requirements and revise layouts together. We refer to this process as interactive floorplan co-design. Each revision must satisfy the latest request, preserve compatible earlier requirements, and coordinate changes to room geometry and openings. Existing methods perform well on generation and reconstruction but struggle to follow evolving instructions. To address this gap, we introduce CoPlan, a training-free large language model (LLM) workflow. Its Geometry-Semantics-Feedback Representation (GSFR) links instances, relations, and intentions to geometric checks and localized feedback, supporting relational reasoning and instance-level revisions. To reconcile evolving requirements and reuse applicable experience, Adaptive Spatial Memory (ASM) maintains active requirements, records unresolved conflicts for clarification, and consolidates validation-backed experience into conditional lessons. For floorplan evaluation, previous studies use IoU and FID to assess overlap and visual similarity, and graph edit distance (GED) to compare connectivity. These metrics do not directly evaluate requirement satisfaction or geometric validity, and connectivity agreement alone does not establish functional usability. We therefore introduce the Interactive Floorplan Co-Design (IFCD) benchmark and a reference-free evaluation framework covering these dimensions. On RPLAN and CubiCasa5K, CoPlan improves requested-edit satisfaction, retention, and functional usability over the evaluated LLM baselines. CoPlan also achieves the highest generation IoU among the evaluated LLM methods.

---


### 114. [Paxa PoopeyASR: A Syllable-Rate Speech Recognizer for Thai and English](https://arxiv.org/abs/2612.05198)

**<font color=#1a73e8>作者：</font>** Pakorn Nathong, Phatrasek Jirabovonvisut, Chompakorn Chaksangchaichot  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> We introduce Paxa PoopeyASR, a 50.5M-parameter speech recognizer for Thai and English built to answer two questions: how little computation an accurate recognizer needs, and how a small recognizer can learn from a large one. On a public Thai benchmark, multilingual fine-tunes of 0.6B to 1.7B parameters are less accurate than FastConformer models of 114M and 337M parameters trained on Thai, and far slower on a CPU. Paxa PoopeyASR spends its computation per syllable: a shallow encoder at 50 frames per second predicts phones and places syllable boundaries, a deeper encoder runs once per syllable, about 4.4 times per second, and a CTC decoder writes the characters. In training, distillation heads at both rates match intermediate layers of the Qwen3-ASR audio encoder, and all text is learned from transcripts. On six public Thai test sets, the benchmark scores Paxa PoopeyASR at a weighted character error rate of 13.33, the lowest of the open models, against 13.48 for the 337M-parameter VISAI OpenSpeech. It costs 2.0 GFLOP per second of audio, and the benchmark times its released code at 161 times real time on 8 CPU threads, the fastest of the open models; our CPU engine with int8 weights reaches 394 on the same scale. Against a CTC recognizer of equal size and training data at 25 frames per second, it lowers the error rate by 13% relative with 39% less computation. We release its weights and inference code.

---


### 115. [SLED-LoRA: Streaming LoRA Expert Discovery for Metadata-Free Continual Adaptation of Large Language Models](https://arxiv.org/abs/2612.05200)

**<font color=#1a73e8>作者：</font>** Shuquan Man, Kai Tong, Xiang Tan 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language models deployed in changing environments must continually adapt to data from evolving domains and semantic regions. Multi-LoRA systems provide a modular solution by assigning different data regions to specialized adapters. Existing approaches typically assume predefined task partitions, expert libraries, or supervised routing signals, which are unavailable when continual streams lack task and class metadata. Conventional continual-learning protocols often impose explicit task boundaries and abrupt task switches, making them poorly suited to mixed metadata-free streams. To enable controlled evaluation, we introduce Block-Transition Dirichlet Without-Replacement (BTD-WR), which reorganizes examples from static benchmarks into phase-ordered streams whose semantic composition evolves through gradual block transitions, stochastic within-phase mixtures, and without-replacement sampling. We propose SLED-LoRA, a streaming LoRA expert framework centered on Residual-MDL Expert Discovery (R-MED). R-MED reuses experts whose coverage regions contain incoming representations and opens a new expert only when a residual group satisfies the minimum-size and MDL-based opening criteria. Each sample has one primary expert that updates expert geometry; ambiguous boundary samples also train neighboring adapters without updating their centers or radii. The same geometry is reused for non-parametric routing. Experiments show that SLED-LoRA achieves the highest metadata-free accuracy under gradual mixed streams across three backbones and all four Qwen3 scales, and outperforms the strongest baselines in both class-incremental and joint settings without using class metadata. Code is available at this https URL.

---


### 116. [DECoR: Boosting Coding LLMs Through Disciplined and Scalable Code Pre-Training Data Comment Rewriting](https://arxiv.org/abs/2612.05203)

**<font color=#1a73e8>作者：</font>** Haau-Sing Li, Ruizhe Jiang, Yongchi Zhao 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Code large language models (LLMs) are commonly pre-trained on corpora that include code-related natural language (NL) to strengthen text-code alignment. Code comments provide this alignment signal directly within source files, but large-scale code corpora are often sparsely or poorly commented. We propose Disciplined and Efficient Code Pre-Training Data Rewriting (DECoR), a pipeline for enriching comments in code pre-training data. DECoR constructs rewriting supervision from well-documented code and trains a 1.5B-parameter rewriter with reinforcement learning (RL). The reward combines an LLM judge's assessment of the comments with a penalty for edits to the underlying Python. During RL, the rewriter learns to document parameters and return values in structured comments. Applying DECoR to code pre-training corpora produces approximately 52B tokens of comment-enriched data. In from-scratch experiments with 1B and 30B-A3B models, DECoR yields the largest gains on BigCodeBench. On the Stack, the 1B model outperforms both baselines on BigCodeBench at a fixed token budget and at checkpoints near the first four epoch boundaries. The baselines use either the original data or rewrites from a model trained with supervised fine-tuning. Longer rewrites change how often the model sees each file within a token budget, making it difficult to isolate the effects of comment content, length, and repetition. See our GitHub repository for data and code.

---


### 117. [CamAct: From Personal Visual Memories to Actions](https://arxiv.org/abs/2612.05205)

**<font color=#1a73e8>作者：</font>** Sihan Yang, Junhao Wang, Binxiao Xu 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Prior work on personal agents has explored how to answer questions about personal photos and infer users' needs from conversation history. In everyday life, people also use their albums to get things done, from sharing photos with friends and writing event recaps to deciding what to pack for a trip. This raises a question: can an agent draw on a personal photo album to carry out a user's request in an application? To answer this question, we introduce CamAct, a benchmark for agents that work with personal photo albums. To build the benchmark, we identify events documented in personal albums, construct requests around them, and review the target photos and completion criteria. CamAct comprises 400 tasks covering communication, organization, and planning across 20 users and 15,606 photos, with a human-reviewed evaluation rubric for each task. Completing these tasks requires an agent to select relevant photos, keep its choices aligned with the user's requirements, and check the outcomes of its actions. With this in mind, we introduce CAMACT-CLAR, an agent harness that tracks candidate photos, changes in user requirements, and action receipts returned by tools after each interaction to guide the next step. With DeepSeek Flash as the agent model, it achieves a Pass Rate of 69.25%, outperforming the strongest agent harness by 10.75 percentage points while using fewer tokens than agent harnesses.

---


### 118. [From Binary to Source Code: Measuring LLMs Reverse Engineering Capabilities on Obfuscated Binaries](https://arxiv.org/abs/2612.05213)

**<font color=#1a73e8>作者：</font>** David Schmidt, Patrick Felbauer, Gabriel Gegenhuber 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Software obfuscation protects intellectual property in Man-at-the-End (MATE) settings. Recent advances in Large Language Models (LLMs) challenge the protection that obfuscation provides by making automated reverse engineering increasingly effective. However, the extent to which obfuscation of native binaries withstands deobfuscation by frontier LLMs is unclear. In this paper, we systematically evaluate the capability of a frontier LLM, GPT 5.5, to reconstruct obfuscated native binaries. We construct a benchmark dataset of 40 C programs augmented with backdoor functionality, enabling us to distinguish complete semantic reconstruction from solutions that reproduce only parts of the program's algorithm. We apply 18 Tigress obfuscation options individually and in pairs, and provide the model with access to the Ghidra and Binary Ninja decompilers through Model Context Protocol (MCP). We evaluate the reconstructed programs based on syntactic correctness, semantic correctness, code simplification, and similarity to the original source code. With extra-high reasoning effort, the model reconstructs functionally equivalent programs for up to 91.7% of the evaluated binaries. Virtualization provides the strongest protection and reduces the execution pass rate to 78.8%. Ghidra and Binary Ninja achieve similar overall reconstruction performance, but Ghidra's settings require up to 59.7% more tokens. Layering transformations can further reduce reconstruction success, although the resulting protection depends on the selected techniques and the order in which they are applied. Overall, our results show that frontier LLMs substantially weaken the protection provided by obfuscation. At the same time, virtualization and selected combinations of transformations continue to provide measurable resistance against automated LLM-based reverse engineering.

---


### 119. [SHARK: A Sequential Head for Agentic Roadmaps over Evolving ToolKits](https://arxiv.org/abs/2612.05225)

**<font color=#1a73e8>作者：</font>** Shuquan Man, Huiping Zhuang  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Function-calling large language model (LLM) agents must plan dependencies across tools and adapt each call to intermediate observations. Existing planners are usually trained separately from the executor. Their plans can be structurally valid yet difficult for the target model to execute. Toolkits also evolve after deployment, but planner updates often require retraining, replay, or growing textual memory. We introduce SHARK, an executor-grounded planner that shares the target model's frozen backbone. During training, SHARK retains teacher-proposed routes with positive target-executor outcomes and fits them with a compact sequential head. During inference, the head provides a non-binding roadmap before execution. The native LM head still generates arguments and revises actions from tool observations. This shared-backbone design removes the need for a separate planner LM. Recursive sufficient-statistic updates incorporate new tools without storing previous tasks. Across three executor families and two tool-use benchmarks, SHARK leads five of six settings and outperforms the strongest baseline by up to 6.64 percentage points. On a continual BFCL stream, SHARK improves AULC by 7.74 points over the strongest baseline without replay. Crossed planner-executor analysis confirms that useful planning depends on whether the executor can realize the roadmap. SHARK therefore provides executor-compatible global guidance and replay-free adaptation for evolving multi-tool agents.

---


### 120. [When the Price Matches but the Order Changes: How Purchase Agents Use Buyer Approval](https://arxiv.org/abs/2612.05226)

**<font color=#1a73e8>作者：</font>** Shengwei You, Aditya Joshi, Andrey Kuehlkamp 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> We study a checkout interface that lets a purchase assistant retrieve buyer approval before requesting payment. For synthetic checkouts, we log retrieval before a fixed-rule guard permits or blocks payment. Two equally likely buyer histories can share an abbreviated display yet require opposite actions. Without distinguishing evidence, a policy with randomness independent of the hidden history incurs at least one expected error per pair. Qwen and Gemma each forwarded all six hidden substitutions, merchant or order changes omitted from the display, without reading approval. Mistral read all six approvals and still forwarded them. Full approval removed all six errors for Qwen and Gemma while preserving all ten eligible continuations. In one paid hosted run, Gemma 4 31B and Nemotron 3 Ultra answered both histories in each abbreviated pair identically without lookup, making six errors on six pairs each: Gemma forwarded all six hidden substitutions; Nemotron forwarded four and held both histories in the other two. Neither forwarded any with full approval. On twelve new checkout pairs, Qwen and Gemma each handled nine correctly with inline approval and all twelve with a separate prefetched record of the same facts. Mistral handled two with either full-information view. With abbreviated displays and required function selection, hosted Ling 3.2 Flash requested all sixteen ambiguous records and held all seven visibly invalid checkouts yielding a first action. Four of 24 trials remained unresolved. A verified yes/no identity-match bit withheld all six alternative buyer identifiers from Qwen and Gemma through their final decisions; Mistral retrieved all six. Checks reconciled 284 released test transfers on disposable ledgers and traced eight fresh model decisions through a local merchant order book. Auditing only settled payments would miss unsupported requests and unnecessary disclosure.

---


### 121. [PandaProbe: Agents That Learn from Mistakes by Revising Their Own Rules](https://arxiv.org/abs/2612.05227)

**<font color=#1a73e8>作者：</font>** Sina Tayebati  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> As frontier models grow more capable, AI agents carry out longer workflows, use a wider range of tools, and read or modify critical data. In settings such as health care, defense, and finance, a single wrong action can be costly, and interactions across steps can produce failures that developers did not anticipate. We present PandaProbe, an open-source platform that combines tracing, evaluation, and reflection to help agents learn from such failures. When an evaluation flags a failure, the PandaProbe SDK returns the evidence to the same agent, which can examine its actions and propose a revision to its operating rules. The agent cannot approve its own revisions. A revision reaches later executions only after validation, which compares verified outcomes from matched executions with and without the change or, through forward validation, how often subsequent sessions are flagged. Accepted rules remain available for retrieval and can themselves be revised when new failures expose their limits, so the agent refines its guidance across sessions without retraining the model. We compare a baseline agent with the same agent using PandaProbe across four open-weight models, all three $\tau^2$-bench domains, and a 10-task Terminal-Bench sample, with four trials per task, relying primarily on forward validation to preserve each benchmark's original setup. In all 16 paired comparisons, PandaProbe achieved a higher mean benchmark score than the baseline and solved a larger fraction of tasks on all four trials ($\mathrm{pass}^4$). First-trial success improved in eight comparisons. On $\tau^2$-bench retail, Kimi K2.5's $\mathrm{pass}^4$ rose from 7.9% to 21.1%. On the Terminal-Bench sample, GPT-OSS 20B's mean score rose from 0.2360 to 0.3148, a 33.4% relative gain. These gains came with 2.81x the baseline's reported model spend and a median 7.22x increase in time per trial.

---


### 122. [When Does Fine-Tuning Overtake Prompting? An Accuracy and Cost Analysis of Small Language Models on Narrow Tasks](https://arxiv.org/abs/2612.05231)

**<font color=#1a73e8>作者：</font>** Urs Spiegelhalter, Jörg K.H. Franke, Frank Hutter  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> When small language models (SLMs) are deployed for narrow tasks, adapting them with a small number of labeled samples can substantially improve performance. Three adaptation families compete in this regime: in-context learning (ICL), parameter-efficient fine-tuning, and automatic prompt optimization (APO), yet no prior study compares all three at matched conditions. We compare three ICL selection strategies, fine-tuning using LoRA with per-task hyperparameter optimization, and the APO method GEPA across 17 narrow tasks, three Qwen3 model sizes, and data budgets up to 200 labeled samples. ICL sample efficiency largely saturates by 25-50 examples regardless of selection strategy, while fine-tuning keeps improving across the full budget range. Averaged over our task suite, approximately 50~labeled samples suffice for fine-tuning to overtake all ICL strategies, with the crossover occurring earlier on 0.6B and 1.7B than on 4B, although task category can shift or reverse this ordering. GEPA, in our configuration, is not competitive. A throughput-calibrated two-component cost analysis shows that, under single-task serving with merged adapters, data availability rather than deployment volume is the main driver of the cost-optimal method.

---


### 123. [Compatible Multimodal Continual Learning Across Model Upgrades](https://arxiv.org/abs/2612.05233)

**<font color=#1a73e8>作者：</font>** Marco Garosi, Niccolò Biondi, Tatiana Tommasi 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Continual learning systems are built to last, but their base models are not. As Multimodal Large Language Models improve, deployed systems must transfer acquired capabilities to new models without original task data. We introduce a new Continual Learning (CL) setting in which the base model is replaced mid-stream without past task data, and learning resumes. A successful upgrade achieves a compatible replacement: retaining acquired skills, improving general abilities over the old system, and outperforming the unadapted new model on prior tasks. Transferring knowledge at replacement time risks propagating the forgetting accumulated by the old model. To address this, we propose CoBe, which captures behavior when each task is learned, before it can be forgotten. After every task, CoBe writes a task bequest of web-retrieved images, generated questions, and model answers, storing no original examples. At replacement, training on bequests requires neither the retired model nor architectural correspondence. Across 72 configurations (three benchmarks, eight model upgrades, three CL methods), CoBe achieves 38 compatible replacements (vs. at most 10 for baselines) and outperforms the old system in 61 cases.

---


### 124. [MedScope: Structured Clinical Optimization through Preference Estimation](https://arxiv.org/abs/2612.05235)

**<font color=#1a73e8>作者：</font>** Ali Karkehabadi, Jamshid Hassanpour, Rayhaneh Shabani Nia 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Sequence-level preference optimization supervises the whole response, even when a preferred and a rejected answer differ in only a few meaningful attributes. Structured medical replies are a clear case: a response can read fluently while omitting an actionable element such as a diagnostic test, a referral, or an avoidance instruction. We present MedScope, which localizes preference supervision to these missing attributes. MedScope builds controlled high-, medium-, and low-coverage responses for each case and combines slot-weighted supervision with a gap-localized loss that acts only on the attributes removed between a complete and an incomplete response. We evaluate on a 1,000 case orthopedic and musculoskeletal test set derived from MedDialog dataset, scoring responses by a reference-grounded Weighted Coverage Score (WCS). Across three Qwen-2.5-3B seeds, DPO reaches 0.549 $\pm$ 0.002, SparsePO 0.602 $\pm$ 0.004, and MedScope 0.672 $\pm$ 0.003. Removing the gap loss, the coverage hierarchy, and slot weighting lowers WCS to 0.623, 0.638, and 0.651, respectively, with the gap loss the largest single contributor. In a blinded pairwise human evaluation, two annotators preferred MedScope over SparsePO in 62.5% of overall comparisons and 66.5% on informational completeness. WCS measures reference-grounded coverage, not factual correctness.

---


### 125. [Risk-Aware Decision-Making in LLM Agents: Evaluating Abstention, Verification, and Evidence Freshness](https://arxiv.org/abs/2612.05236)

**<font color=#1a73e8>作者：</font>** Hamed Razavi  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Agents based on large language models (LLMs) that utilize tools must make a critical decision before taking any action: whether to act immediately, verify information first, seek clarification from the user, or abstain. This decision becomes more complex when previously verified evidence is no longer valid, requiring the agent to determine its validity through timestamps or event logs. We investigate this issue using two controlled test sets across five simulated tool-use domains. We compare five approaches: direct prompting, cautious prompting, self-review, always-verify, and a "checklist-and-rule" method. Five open-weight models were evaluated on both sets: Qwen2.5 (in 3B, 7B, 14B, and 32B-AWQ variants) and Mistral-Nemo 12B. The effectiveness of the checklist approach varies across models. Compared to direct prompting, the checklist leads to a significant increase in unsafe actions for the 3B and 7B models, whereas it results in a decrease for the Nemo model. For the 14B and 32B models, the shift is in the desired direction; however, on the compound benchmark, these differences are statistically inconclusive. The 32B model achieves the highest paired accuracy on the compound benchmark: no unsafe actions were observed across 144 non-ACT episodes, though this does not imply the complete absence of risk. Paired accuracy is 95.1%, with an average of 1.22 model invocations per episode. Removing the "evidence freshness" component from the checklist results in an 18.1 percentage-point drop in this model's paired accuracy, and the confidence interval for this difference does not include zero. Nevertheless, the outcome accuracy of the 32B model in single-factor stale-evidence scenarios is only 58.3%. The gold labels were determined by the author and have not been independently validated. Furthermore, the method was revised following an error analysis conducted on the development domains.

---


### 126. [CurveK: Throughput-Curve Estimation for Batched Speculative Decoding](https://arxiv.org/abs/2612.05252)

**<font color=#1a73e8>作者：</font>** Guanghui Wang, Ting Ma, Zhiyong Yang 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Speculative decoding accelerates large language model inference by drafting multiple tokens and verifying them simultaneously, but its efficiency critically depends on selecting an appropriate draft length $k$. This choice is particularly challenging in batched serving environments, where diverse requests share a common draft length but exhibit different acceptance patterns. Existing methods dynamically adjust $k$ using arm-level rewards, draft-side statistics, or acceptance estimates. However, we theoretically show that these signals remain coarse: they do not directly represent how acceptance changes across draft positions in the current batch. This position-specific view defines a throughput curve over candidate draft lengths, whose maximum gives the draft length selected by our objective. Motivated by this insight, we formulate dynamic draft-length selection as estimating the batch throughput curve and choosing its peak. We propose CurveK, a lightweight and easy-to-implement method that estimates this curve from accepted-token depths already returned by the verifier. Importantly, CurveK requires neither additional training nor changes to the verification process. Experiments with 8B and 70B models in vLLM show throughput improvements over baselines across diverse workloads, including mixed-workload settings. Ablation studies validate the design of CurveK, and further analysis shows that its curve estimates consistently select high-throughput draft lengths.

---


### 127. [Thoughtful Prediction for Data-Efficient Pretraining](https://arxiv.org/abs/2612.05253)

**<font color=#1a73e8>作者：</font>** Jack Hsieh, Neil Band, Tengyu Ma 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> As the supply of compute has outpaced the growth of the human-written web, continued scaling of language model pretraining requires data-efficient algorithms that learn more from a corpus. The objective of compressing documents through next-token prediction has been highly successful, but makes each prediction with a fixed amount of computation. Prior works have considered applying reasoning reinforcement learning (RL) to pretraining as a data efficiency intervention, optimizing chain-of-thought to unroll challenging next-token predictions and hence learn more from a given document. However, these methods have required complex interventions to combat instability in text prediction rewards and have not outperformed standard continued pretraining (CPT) in compressing text. We introduce TRIP (Thoughtful ReInforcement Pretraining), which first warmstarts a text prediction reward model with CPT, teaching it to robustly condition on thoughts. This enables a simple, stable pretraining algorithm that alternates between reasoning RL and CPT using thoughts. In data-constrained CPT on a corpus of machine learning papers, TRIP matches standard CPT given $1.94\times$ more tokens. We observe favorable scaling along the axes of unique token count, parameter count, and optimization steps, matching standard CPT given $3\times$ more unique tokens at 8B parameters. Our results suggest a path to scaling data-constrained pretraining by directly optimizing reasoning for compression.

---


### 128. [The Good, the Bad, and the Spurious: Interpreting and Editing Sparse Features in Vision-Language Models for Video Anomaly Detection](https://arxiv.org/abs/2612.05272)

**<font color=#1a73e8>作者：</font>** Juheon Park, Hankyul Jo, Haedong Jeong 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-language and video models achieve strong performance across a wide range of downstream tasks, including video anomaly detection (VAD), yet their internal visual representations remain difficult to interpret. We trace individual feature activations back to representative frames and spatial regions, enabling direct inspection of the visual evidence associated with each feature. Using real-world videos containing both normal scenes and anomalous events, we identify recurring activation patterns corresponding to objects, visual states, motion, interactions, and higher-level events. We further compare these patterns across models to examine which visual concepts are shared and which exhibit model-specific characteristics. In the context of VAD, this analysis provides a representation-level view of the visual information underlying anomaly-related video understanding, beyond aggregate detection performance. Our study provides an empirical view of how modern video encoders organize visual information and demonstrates how sparse activations can serve as an interpretable lens for comparing internal video representations.

---


### 129. [Model-Dependent Input Perturbation for Softmax Regression: Per-Query Differential Privacy and Random In-Context Learning](https://arxiv.org/abs/2612.05277)

**<font color=#1a73e8>作者：</font>** Yilin Kang, Jian Li, Yong Liu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> In-Context Learning (ICL) and Differential Privacy (DP) of input are important problems in the field of LLMs, whose foundation is attention and softmax regression. In existing works, the input DP mechanism is not well-studied, and existing works of ICL do not take randomness into consideration. In this paper, we bridge input and output (logits) perturbations, propose Model-Dependent Input Perturbation (MDIP) method and prove that it is equivalent to the output (logits) perturbation method. Meanwhile, we demonstrate that the privacy budget can be diluted by model-internal aggregation approach, by flattening the sensitivities of different members. Furthermore, via MDIP, we extend the deterministic ICL to the random condition and analyze the distribution of the label transformation under Gaussian, Laplace, and general isotropic input noise.

---


### 130. [KACoBench: Kernel-Algorithm Co-Optimization for Neural Network Inference](https://arxiv.org/abs/2612.05286)

**<font color=#1a73e8>作者：</font>** Heshen Zhan, Ziwei Zhu, Jiahao Li 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Neural network inference can be accelerated through kernel--algorithm co-optimization. Algorithms determine what to compute, while kernel implementations determine how efficiently the computation runs. Evaluating LLM agents on this task requires specifying what they can optimize, what information they can use, and what quality their implementations must achieve. We introduce \textbf{KACoBench}, a benchmark for evaluating kernel--algorithm co-optimization under these conditions. KACoBench comprises 203 cases at three levels: models, modules, and local operations. Each case provides a problem definition and inputs that preserve numerical and structural properties. Agents can inspect these properties to guide algorithm and kernel design. Model-level cases primarily require comparable downstream task performance, while module and local-operation cases limit numerical error relative to reference outputs. We evaluate agents powered by five frontier LLMs, obtaining overall benchmark scores ranging from $2.42$ to $5.43$. Our case studies illustrate the benefits of kernel--algorithm co-optimization. In a Stable Diffusion submission from Seed-Evolving, co-optimization achieves greater speedup than changing either the algorithm or the kernel implementation alone. Project Page: this https URL

---


### 131. [Perdura: The Model Decides, the Runtime Keeps State](https://arxiv.org/abs/2612.05288)

**<font color=#1a73e8>作者：</font>** Haoyu Wang, Zhen Wang, Zhiyu Yang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Language-model agents work inside a harness, the loop that builds the model's context and executes its actions. As models grow stronger, how much should the harness still do? Today it keeps a transcript, a record of what happened, and leaves the model to work out at every step what holds now. We argue for a division of labor: the model decides, and the harness keeps the state of the task. The division holds for any task when actions are code, as in CodeAct: the state they create is the state of a running program. Perdura is a CodeAct harness whose runtime keeps this state and shows the model a projection of it. Against four widely used harnesses, Perdura lies on the score-cost Pareto frontier in seven of eight model-benchmark settings. Without its state mechanisms, a strong model holds its score within run-to-run variation at 11-38% higher cost, and a runtime killed mid-task resumes from its stored state.

---


### 132. [Act like Humans: Building Proactive Response Ability of Video Multimodal Large Language Models via Training-free Information Estimation](https://arxiv.org/abs/2612.05289)

**<font color=#1a73e8>作者：</font>** Bokai Lai, Yuqi Liu, Jiahao Zeng 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> How to make multimodal large language models (MLLMs) act like humans in online video interaction remains a daunting challenge, primarily due to their lack of proactive response capability. In this paper, we propose a novel and plug-and-play approach for MLLMs, termed Cumulative Information based Active response (CIAct). Motivated by human behaviors, CIAct formulates it as a problem of cumulative information estimation, i.e., allowing the MLLM to respond to questions when it feels that sufficient relevant information has been accumulated. This definition not only allows CIAct to leverage existing lightweight vision-language models to help perceive query-related information, but also avoids the expensive MLLM-based video watching and dedicated SFT tuning. Moreover, CIAct is also equipped with a carefully designed memory replay scheme, helping it to cope with different online QA tasks efficiently, such as backward tracing, real-time perception, and forward active responding. To validate CIAct, we apply it to two representative offline MLLMs and compare it with a set of proactive response models and methods on both online and offline benchmarks. The experimental results not only show that it outperforms existing methods on streaming benchmarks, e.g., +4.04% on OVO-Bench, but also confirm its great benefits for existing offline MLLMs. For instance, CIAct helps LLaVA-OneVision save about 27% of video-watching time on LVBench while obtaining a +1.3% performance gain.

---


### 133. [ExAb-OPT: Reducing Exact-Payload Exposure in LLM-Based Optimization through Executable Abstraction](https://arxiv.org/abs/2612.05290)

**<font color=#1a73e8>作者：</font>** Zezhen Ding, Tianlong Chen, Jiheng Zhang  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Automating the translation of operational requirements into executable optimization programs can reduce the expert effort required to deploy decision models across supply chains, production, and resource allocation. Frontier LLMs provide strong formulation and code-generation capability, but self-hosting them can impose substantial serving and maintenance costs, while sending raw problems to hosted services exposes exact costs, capacities, demands, and entity names. We introduce ExAb-OPT, a model-adaptation-free inference-time framework that splits these responsibilities. A locally deployable model performs the narrower task of factoring numeric and entity payloads into modality-distinct symbolic references while keeping their concrete mappings local. An external frontier LLM writes solver code over the abstracted representation, and the client binds the required numeric values only during local execution.
We evaluate ExAb-OPT on operations research (OR) problems using six hosted models. In a controlled comparison with one hosted model, replacing direct prompts with ExAb-OPT prompts reduces objective accuracy by only 2.78 percentage points, from 81.60% to 78.82%. Under the same change, a fixed attacker recovers 24.03% of exact numeric targets, down from 77.38% with direct prompts. At similar numeric recovery rates, programs generated with ExAb-OPT reach the benchmark objective more often than those generated with generic or rule-based masking. These results suggest that a hosted model can write optimization code using the roles and relationships of parameters, even when the client supplies their exact values only at execution time.

---


### 134. [Multi-Object Vector Sketch Animation via Occlusion Resolution and Motion Planning Choreography](https://arxiv.org/abs/2612.05301)

**<font color=#1a73e8>作者：</font>** Hien Trinh, Trung-Nghia Le  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Automatically animating multi-object vector sketches requires simultaneously understanding scene structure, resolving occlusions, and synthesizing coordinated object motions. Building on SDS-based sketch animation and recent automatic multi-object motion planning, we present OmniScribble, a fully automatic framework that focuses on two difficulties these methods leave open: recovering occluded geometry and stabilizing continuous vector motion. Given a multi-object vector sketch, vision-language models identify participating objects, localize them via grid-based spatial reasoning, and generate object-specific motion descriptions. An occlusion-aware reconstruction restores incomplete objects before a diffusion-guided vector optimization synthesizes temporally smooth animations using hybrid Bernstein-Fourier trajectory modeling and motion regularization. We also introduce a benchmark of 60 new multi-object vector sketches, which we evaluate together with 60 sketches from an existing benchmark. Experiments and a user study show that OmniScribble produces animations that are preferred over prior methods.

---


### 135. [Pass-Critic: A Phase-Semantic Critic with Online-to-Offline Memory for Deployed Vision-Language-Action Policies](https://arxiv.org/abs/2612.05317)

**<font color=#1a73e8>作者：</font>** Jianheng Hu, Yunpeng Zhang, Dongfang Xu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-Language-Action (VLA) policies usually execute whatever a single decode proposes, so one out-of-phase action chunk can sink a long-horizon episode. Test-time selection over sampled candidate chunks offers a promising way to address this issue. However, most existing selectors compress every judgment into a single scalar score, making it difficult to determine whether a candidate should be delayed, skipped, or resampled. Moreover, judgments are discarded after use, so the same mistake may recur at the same stage in subsequent episodes. To overcome these limitations, we propose a closed-loop control framework that integrates semantic verification with experience reuse for more reliable and adaptive policy execution. Specifically, we propose a Phase-semantic Critic (Pass-Critic), which grounds each candidate chunk in the inferred task progress and classifies it into one of four states: Progressing, Premature, Redundant, or Infeasible. Only candidates verified as Progressing and passing a calibrated acceptance test are allowed to replace the default action chunk, while the other verdicts trigger their respective recovery procedures with bounded retries. We further propose an online-to-offline dual-memory mechanism, in which online memory records recent decisions and feedback during execution, while offline memory consolidates validated experiences across episodes for phase-aware candidate evaluation and generation. Extensive experiments across four manipulation benchmarks demonstrate the effectiveness of our framework. In particular, Pass-Critic improves the success rate of the $\pi_{0.5}$ policy by up to 15.0 percentage points, while Dual Memory further increases the success rate of a strong controller from 59.0% to 61.1%. The code is available at this https URL.

---


### 136. [Look Again, Then Trust: Question-Conditioned Zooming for Low-Resolution VLM Inference](https://arxiv.org/abs/2612.05322)

**<font color=#1a73e8>作者：</font>** Tan N. Do, Tu A. Nguyen, Lan V. Truong  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Vision-language models (VLMs) spend most of their inference cost on visual tokens, so a natural strategy is to answer from a low-resolution view and look again only when needed. We study a training-free second look, question-conditioned visual zooming: the question-to-image attention already computed in the low-resolution pass selects a region, and the full-resolution tokens of that region are appended to the same KV cache, at about 0.45x the full-image time. At matched measured time it is on par with a ViCrop-style crop that re-encodes the region, while prefilling about half as many visual tokens; the crop is more accurate only when given more time. Our main finding concerns what the second look reveals: second-look stability, whether the answer survives the zoom, predicts agreement with full-image inference better than confidence (pre-registered on six models of four families, with exceptions), and better than random zoom, re-prompting, sampling consistency, P(True) and semantic entropy where tested; erasing the region's pixels removes the advantage. As an action, the zoom pays on images far above the full-image cap: on V* and HR-Bench 4K/8K it beats uniformly raising the resolution at matched time on Qwen2.5-VL-3B and -7B, and with a gate beats a confidence cascade on one of the two models; the gate itself adds little. We report where looking again does not pay and list every registered test, failures included.

---


### 137. [SLAE: Sparse Locality-Aware Editing for Safety-Aligned MLLMs](https://arxiv.org/abs/2612.05336)

**<font color=#1a73e8>作者：</font>** Jiaqing Li, Shide Zhou, Tianlong Yu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Multimodal large language models (MLLMs) gain powerful visual perception, but the additional modality also expands their attack surface. Recent studies reveal a particularly severe failure: a model that rejects an explicitly harmful request may comply when a benign query is paired with harmful visual content. This discrepancy suggests that text-centered safeguards do not reliably transfer to visually grounded harm. However, its internal cause remains poorly understood, and existing defenses provide limited targeted control. We trace this failure to sparse MLP neurons and find that the neurons responsible for visually grounded safety overlap only weakly with those supporting text-triggered refusal. Motivated by this observation, we propose Sparse Locality-Aware Editing for Safety-Aligned MLLMs (SLAE), a neuron-to-column editing method that strengthens visual safety while preserving benign capabilities. For each attack case, SLAE contrasts neuron contributions to unsafe compliance and safe refusal, retains the top-k neurons, and identifies cross-case importance by recurrence frequency rather than absolute attribution magnitude. Neurons repeatedly important for benign visual grounding are excluded from editing. SLAE then learns sparse offsets for the down-projection columns corresponding to the retained neurons and merges them into the original weights. Experiments on representative MLLMs show that SLAE substantially improves resistance to visually concealed harmful requests while maintaining benign question answering and general utility.

---


### 138. [MechParser: A Vision-Language Framework for Parsing Chemical Reaction Mechanism Diagrams](https://arxiv.org/abs/2612.05340)

**<font color=#1a73e8>作者：</font>** Yufan Chen, Shing Hin Lu, Yujian Yuan 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reaction mechanisms are central to understanding chemical reactivity, guiding reaction prediction, synthesis design, and selectivity rationalization. In chemistry literature, they are universally depicted as curved electron-pushing arrows that capture stepwise electron flow and bond changes. Yet, this vast knowledge remains trapped in unstructured diagrams, forcing data-driven modeling to rely on small or template-expanded datasets. We introduce MechParser, a vision-language framework that converts mechanism diagrams into SM-SMARTS (Sequential Mechanism-Aware SMARTS), a representation encoding electron flow and atom state changes as a cumulative string sequence. At its core, MechParser-VL applies a left-right visual prompt design (arrow diagram alongside an atom-indexed reference) to separate dynamic arrow reasoning from static atom identification, and is trained via a four-stage curriculum on over 300K samples from a geometry-aware synthetic data pipeline and an expert-annotated real-world dataset. On both synthetic and real-world benchmarks, MechParser-VL substantially outperforms zero-shot proprietary and open-source VLMs, and controlled comparisons with task-adapted baselines on the same backbone and data trace its margin to the visual prompt and staged curriculum. By standardizing visual mechanisms into machine-readable data, MechParser lays the groundwork for constructing large-scale mechanism databases from the chemical literature, which in turn can support the training of advanced mechanism-centric models on authentic mechanistic data. Code, model weights and data are available at this https URL.

---


### 139. [CETaD: Contradiction Extraction from Textual Data using Siamese Network Embeddings](https://arxiv.org/abs/2612.05348)

**<font color=#1a73e8>作者：</font>** Amirhossein Derakhshan, Hossein Rahmani  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Contradiction extraction from textual data has important applications in fake news detection, rumor identification in social media, and verification of factual claims in scientific texts. Although contradiction detection between two sentences has been studied as a subfield of Natural Language Inference (NLI), and various models have been developed, applying these models to extract contradictory sentence pairs from large text corpora remains unexplored. In this paper, we propose CETaD, a method which first trains a siamese network on NLI datasets. Secondly, the trained Siamese network is used to embed the sentences of the target corpus. Finally, by selecting a set of representative points in the embedding space and comparing sentence embeddings with these representative points, contradictory sentence pairs are efficiently extracted. Numerical results show that the pairs retrieved by CETaD are contradictory with a probability of over 85%. Furthermore, a more rigorous evaluation of CETaD was conducted by constructing a dedicated corpus using fact-checking datasets. To assess its performance in real-world applications, CETaD was applied to abstracts of medical research papers from PubMed. In addition to extracting contradictory sentence pairs in this domain, the retrieved sentences were further evaluated using a large language model.

---


### 140. [PTMO: Enable Neural Network for Elastic Matryoshka Inference at Low-Cost](https://arxiv.org/abs/2612.05351)

**<font color=#1a73e8>作者：</font>** Tianyi Chen, Christina Huang, Jiachen Sun 等 21 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Elastic Matryoshka inference allows a single deep neural network to activate subnetworks of different widths in a nested manner to accommodate varying serving budgets. However, constructing such nested networks typically requires costly specialized training. We introduce Post-Training Matryoshka Optimization (PTMO), a framework that reparameterizes pretrained neural networks into Matryoshka-friendly representations without additional training. PTMO comprises three dedicated algorithmic components: (i) identifying and partitioning the network variables into groups that admit function-preserving permutations or orthogonal transformations (MPIGs); (ii) applying composed importance-based transformation to MPIGs; and (iii) allocating heterogeneous widths across MPIGs via budget orchestration to construct nested subnetworks for multiple serving budgets. PTMO supports two complementary use cases. When the resulting subnetworks have meet the desired quality targets, they can be used directly for nested-width inference. When further adaptation is needed, PTMO provides a favorable initialization to accelerate the convergence of Matryoshka-aware training (MAT). Evaluations of convolutional networks, vision-language models, large language models, and diffusion language models across diverse applications, including generative recommendation, image classification, and common-sense reasoning, demonstrate the generality and efficacy of PTMO.

---


### 141. [Counterexample-Aware Influence Routing for Budgeted LLM Reasoning](https://arxiv.org/abs/2612.05356)

**<font color=#1a73e8>作者：</font>** Yi Zhang, Qiang Song, Cheying Li 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Test-time reasoning methods usually spend additional computation by sampling more complete solutions or repeatedly rewriting an entire chain of thought. This allocation is wasteful when a small number of intermediate claims dominate the final answer. We introduce CAIR, a test-time algorithm that represents a draft solution as a directed acyclic claim graph, estimates both the probability that each claim is wrong and its downstream influence, and routes a limited verification budget toward claims with the largest expected error reduction per token. Instead of asking a model whether a step "looks correct," CAIR generates a targeted counterexample probe. A failed claim triggers local rollback and regeneration of only its dependent subgraph; a surviving claim receives a Bayesian confidence update. We show that the idealized budget-allocation objective is monotone submodular, giving greedy routing a (1-1/e) approximation under uniform probe costs. A model-free simulation over 20,000 latent-fault graphs supports the mechanism: CAIR recovers 17.4% of initially incorrect output mass, compared with 14.8% for influence-only routing and 12.4% for uncertainty-only routing. Without training, CAIR reaches 76.4% macro-average accuracy with Qwen2.5-14B-Instruct on four reasoning benchmarks, 0.5 points above Graph of Verification while generating 14% fewer tokens, and the gain is consistent across model scales.

---


### 142. [SemCDCL: Conflict-Driven Semantic Backjumping for Efficient Language Model Reasoning](https://arxiv.org/abs/2612.05374)

**<font color=#1a73e8>作者：</font>** Jia Song, Chaoyang Zhang, Wei Liu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Test-time reasoning methods usually repair a failed language-model trace by restarting, resampling its last step, or expanding a search tree. These strategies discard a useful signal: a verifier's failure often implicates a small, non-local subset of earlier decisions. We introduce SemCDCL, a model-agnostic inference algorithm that treats reasoning as dependency-aware search. Each generated step declares the prior claims on which it depends. When verification fails, SemCDCL extracts a minimized conflict set, learns a nogood that blocks semantically equivalent combinations of claims, and backjumps to the most recent implicated decision. Conservative semantic matching makes nogoods reusable without assuming exact string identity. We give sufficient conditions for safe pruning and completeness relative to a finite abstract search space. In a controlled study with matched proposal order, SemCDCL reduces decision expansions by up to 3.12$\times$ over chronological repair, and the gain grows with dependency span. On four reasoning benchmarks, where all methods traverse the same candidate lattice, SemCDCL reaches 63.8% mean accuracy with 14.8% fewer generated tokens than chronological repair (63.4%), while keeping unsafe pruning below 1%. These results suggest that verifier feedback should be used not only to score traces, but also to learn which combinations of decisions must not be revisited.

---


### 143. [Privacy-Preserving Classification of German Thoracic CT Reports Under Resource Constraints Using Large Language Models and Fine-Tuned Encoders](https://arxiv.org/abs/2612.05382)

**<font color=#1a73e8>作者：</font>** Franziska Weber, Tri-Thien Nguyen, Nadine Bayerl 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Purpose: To evaluate local large language models (LLMs) and ModernBERT variants for privacy-preserving retrospective curation of thoracic computed tomography (CT) report datasets in a resource-constrained hospital setting, using a radiologist-defined report-section-based proxy for the actionability of findings.
Materials and Methods: In this retrospective study, German adult thoracic CT reports from 2020 to 2025 were used to create patient-disjoint subsets for model development (n = 1000), internal in-distribution (n = 800), and temporal holdout testing (n = 200). External testing used English CT-RATE reports (n = 1000). Reports were manually labeled as normal, findings-level abnormal, or impression-level abnormal, corresponding to no current lung abnormality, a current lung abnormality mentioned only in the findings, or a current lung abnormality mentioned in the impressions. Fine-tuned ModernBERT models, CPU-based small LLMs, and GPU-based large LLMs were evaluated across model variants, prompting strategies, and original German versus English-translated internal reports. The best configuration per model category by macro F1 was evaluated on the test sets using class-wise F1, macro F1, accuracy, and output-format failure rate. Paired bootstrap testing with 10 000 iterations compared macro F1 between final model configurations.
Results: GPT-OSS 120B with rule-guided prompting achieved the highest macro F1 on the internal in-distribution (0.96), temporal holdout (0.99), and external (0.98) test sets, significantly outperforming the second-best model. BioClinical-ModernBERT-base achieved macro F1 0.92, 0.93, and 0.51, and Llama 3.1 8B with two-step prompting 0.70, 0.75, and 0.77.
Conclusion: GPT-OSS 120B performed best and most robust, while BioClinical-ModernBERT-base provided a fast CPU-feasible option for internal retrospective dataset curation.

---


### 144. [SayCan+: Equip Your Buddy Assistant with Human Commonsense and Social Knowledge](https://arxiv.org/abs/2612.05391)

**<font color=#1a73e8>作者：</font>** Zhiming Zhang, Juntao Liang, Wei Chen 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multimodal large language models hold the promise of becoming everyday companions that help people act in the physical world. Fulfilling this promise requires human commonsense and social knowledge: an object that fits a need may still require preparation, be occupied by someone else, or no longer be available. Such judgments depend on both the present scene and what happened before. We introduce IntentVideo, a human-annotated benchmark for state-aware visual intention grounding, comprising 3,916 queries across 832 egocentric video tasks. Models must interpret implicit intentions, assess whether objects are readily available, require preparation, or are unavailable, and localize them using temporally valid visual evidence. We further propose SayCan+, a unified framework combining state-contrastive data augmentation and ReFiD-GRPO to improve availability reasoning and temporal evidence selection. On the test split, SayCan+ achieves 35.61% macro mIoU, compared with 25.65% for zero-shot GPT-6-Sol. Together, IntentVideo and SayCan+ provide a foundation for assistants that connect human needs with appropriate choices in everyday environments.

---


### 145. [Learning to Speak Before Learning to Read: Conversational Speech Pretraining for Text-to-Speech](https://arxiv.org/abs/2612.05410)

**<font color=#1a73e8>作者：</font>** Bagzhan Karl  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Most text-to-speech systems are trained on read speech and sound like it: even, clean and a little too perfect. People talking to each other pause, hesitate, speed up and change pitch, and these habits are learned most easily from conversation, which rarely comes with transcripts. We present Caesura, an English text-to-speech model built in two stages. First, a 515M speech language model is pretrained without any text on about 96k hours of conversational speech, as Mimi codec tokens. Second, the same model is taught to read: the script, a voice prompt and an optional turn of the other speaker are placed before the target speech in one sequence, and the model is fine-tuned on 7,053 hours of transcribed speech. New inputs start at zero, so fine-tuning begins exactly from the pretrained model. With equal reading budgets, starting from the pretrained model gives a validation loss 0.19 nats lower on the first codebook and 0.86 nats lower on the acoustic codebooks than starting from scratch, and predicted naturalness (UTMOS) 0.9 higher, although single takes are not read more accurately. We find that text normalisation, not phoneme input or model changes, fixes most reading errors on hard words; that the model reads with a tempo close to real speech and adds fillers on its own; and that the voice prompt is used strongly while the other speaker's turn is hardly used, so the reply does not yet take its manner from it. A manner level from calm to lively, with guidance at inference, sets how many fillers the model adds. On a 30-text comparison set, with the best of five takes chosen by a different recogniser than the scoring one and no manner level, Caesura reaches a word error rate of 0.016 (0.025 with a single take), against 0.014 and 0.002 for single takes of two commercial systems, at the same speaking rate. Code and weights are released under Apache-2.0.

---


### 146. [When Action History Overrides Vision: Understanding and Mitigating Late-Layer Copying in Multimodal Game Agents](https://arxiv.org/abs/2612.05412)

**<font color=#1a73e8>作者：</font>** Zhecheng Hu, Yuanyi Xu, Siyu Li 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-language-action (VLA) agents in 3D games condition each step on recent video frames and their own past actions to sustain motion across occlusions. When the scene changes abruptly, however, those past actions can override current vision: in Minecraft, an agent can note that a target vanished and still emit repeated attack commands. Studying three open VLA backbones from 2B to 9B parameters, we find that late hidden states still linearly encode visual target direction, yet a small set of late Softmax attention heads drives stale-action repetition. On identical camera-turn clips in fine-tuned OpenHA-7B, swapping those heads' outputs from a conflicting history induced 19 of 20 wrong-way turns, while the reverse swap restored all 20 turns. To suppress stale copying without freezing other action channels, we train LoRA adapters on paired histories with counterfactual loss masked to the changing channel. Under matched budgets, transition accuracy improves across all three backbones, and OpenHA-7B solves 21 of 27 closed-loop Minecraft worlds versus 12 for authentic-history training. In ViZDoom, a Minecraft-trained GameScaling-2B adapter cuts empty-air firing from 51.1% to 4.6% without Doom fine-tuning.

---


### 147. [UniCORN: Unified Vision-Centric 4D Occupancy Forecasting and ReasoNing for Autonomous Driving](https://arxiv.org/abs/2612.05416)

**<font color=#1a73e8>作者：</font>** Yuxiang Yang, Jiaru Zhong, Huaiyuan Xu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Understanding and reasoning about 3D environmental dynamics of diverse traffic scenes are both critical for safe navigation in autonomous driving. Existing priors can solely understand spatio temporal dynamics by a 4D occupancy forecaster, or ratiocinate 3D scenarios using a Vision-Language Model (VLM), with these two functionalities confined to separate systems. To bridge this divide, we propose UniCORN, a vision-centric framework that unifies 4D perception and reasoning within a consolidated VLM. By aligning 4D geometric representation and textual semantics into a shared latent space using a semantic-guided interaction module, UniCORN unifies the understanding and causal reasoning of 4D scene dynamics with a consolidated model. To support the training and standardized evaluation of future-oriented 4D reasoning, we introduce DriveReason-4D, the first largescale and temporally grounded 4D Visual Question Answering (VQA) benchmark for dynamic driving scenes. Given only historical multi-view observations, models are required to reason about future scene evolution. DriveReason-4D contains over 102K future-oriented QA pairs with human-verified Chain-of-Thought (CoT) rationales. Extensive experiments on nuScenes, OpenOccupancy, and DriveReason-4D demonstrate that UniCORN achieves competitive or better performance in both 4D occupancy forecasting and future-oriented scene reasoning.

---


### 148. [SparseCheck: Sublinear Verification and Targeted Repair for Long Language-Model Reasoning Traces](https://arxiv.org/abs/2612.05417)

**<font color=#1a73e8>作者：</font>** Huan Li, Kaige Song, Ming Wang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Long reasoning traces are expensive to verify step by step, yet a failed solution often contains only a few faulty transitions. We introduce SparseCheck, an inference-time algorithm for this sparse-error regime. It queries a black-box interval verifier, splits only intervals judged to contain an error, and regenerates only the localized windows while preserving trusted checkpoints. Each interval decision is a sequential probability-ratio test, which controls the probability of missing or hallucinating an error despite verifier noise. For a trace of $T$ steps with $k$ faulty steps, SparseCheck uses $O(k \log(T/k))$ interval decisions rather than $T$ atomic checks while reading $O(T(1+\log k))$ step-tokens, and we prove exact localization with probability at least $1-\delta$ under a symmetric noisy-verifier model. Controlled simulations over traces of up to 256 steps show $4.2$--$12.0\times$ fewer verifier calls than stepwise verification at 10% verifier error, with at least 99.8% exact localization. On four reasoning benchmarks, SparseCheck reaches a 46.3% mean score, 1.1 points above OmegaPRM, while using 39% fewer verifier-input tokens and retaining 81% of the original trace; it also localizes faulty steps more accurately than TTEL on every error type. Verification cost should scale with the number of mistakes, not with the length of the trace.

---


### 149. [Breaking the Rubric Ceiling: BiLevel Solution-Rubric Co-Evolution for Non-Verifiable Tasks](https://arxiv.org/abs/2612.05418)

**<font color=#1a73e8>作者：</font>** Jingcheng Liang, Seungyeon Jwa, Zhecheng Sheng 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> LLM-driven evolutionary search has achieved substantial progress on open-ended tasks with computable objectives. For non-verifiable open-ended tasks, however, solution quality cannot be measured directly, motivating the use of natural-language rubrics for evaluation. Defining an adequate rubric before search begins is difficult, as task descriptions may leave important quality dimensions unspecified. Even an initially useful rubric may lose discriminative power as the population improves: candidates can satisfy its criteria similarly well while still differing meaningfully in quality, a problem we refer to as the rubric ceiling. We introduce BISCUIT, a bilevel framework that co-evolves candidate solutions and their evaluation rubric. The search optimizes solutions under the current rubric. At fixed intervals, a proposer analyzes patterns in the scored population to locate criteria that have become uninformative, and an independent judge screens proposed modifications against external domain references, adopting revisions that maintain or improve rubric quality. The revised rubric then guides the next phase of search. We evaluate BISCUIT on 60 tasks from five benchmarks spanning professional writing, healthcare, legal practice, and financial analysis. Across two backbone models, BISCUIT achieves the highest average official score, outperforming the strongest evolutionary baseline by 3.4 and 3.1 points. The advantage persists at equal budget.

---


### 150. [InterPlay: Bridging Physical Simulation and Flexible Video Generation](https://arxiv.org/abs/2612.05419)

**<font color=#1a73e8>作者：</font>** León Begiristain, Adam Kortylewski  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Image-to-video (I2V) models generate visually convincing videos, yet the physical interactions they produce often violate basic physics. Grounding generation in a physics simulator is a promising remedy, but existing simulation-grounded pipelines are rigid: they are tailored to specific scenarios, often require privileged inputs such as forces or material parameters, and can only depict phenomena that the simulator itself models. We present InterPlay, a training-free framework that bridges the gap between physical accuracy and generative flexibility by letting an agent balance the dynamics between a simulator and a video model. Rather than using the video model as a mere renderer, InterPlay lets it complete the dynamics: the simulator controls objects it models reliably, while the video model fills in everything else, from human motion to complex phenomena and optical effects. A vision-language model (VLM) agent connects the two: it decides which parts of the scene to simulate, supervising both the reconstruction and the scene dynamics with iterative refinements. Using our two-phase conditioning, the frozen video model is anchored to the simulated trajectories, while the rest of the scene remains free to evolve. This division of tasks extends simulation-grounded generation well beyond the simulator's scope. We evaluate it on the full Morpheus benchmark, and on InterBench, a new benchmark focused on the interaction between physics and complex phenomena. InterPlay consistently improves over its base video model on both benchmarks (MiniMax-H3: 0.750 -> 0.811 on Morpheus, 3.41 -> 3.81 on InterBench, 1-5 scale) and achieves state-of-the-art performance compared to recent video generation models and other simulation-grounded pipelines. Project page: this https URL.

---


> [!TIP]
> 当前位于：**101-150**（第 3/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | **101-150** | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-274](./part-06.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
