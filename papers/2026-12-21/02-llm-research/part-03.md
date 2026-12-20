# 🧠 大模型相关研究 | 2026年12月21日

> 本类共 **280** 篇论文：已确认 **254** 篇，待复核 **26** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**101-150**（第 3/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | **101-150** | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-280](./part-06.md)

---

### 101. ["Some Peers Simply Cannot Stand Seeing Others Do Well": Trolling, Social Comparison, and the Anatomy of Digital Hostility on Chinese Social Media](https://arxiv.org/abs/2612.28102)

**<font color=#1a73e8>作者：</font>** Haiqi Shen, Wensi Jiang, Zexuan Liu 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> This study examines how trolling operates as a communicative practice on Chinese social media, using 60,823 comments collected from Xiaohongshu. We combine prompt-engineered classification with large language models and qualitative thematic coding to ask what trolling attacks, why it is mounted, and how it is phrased. The analysis identifies 1,466 trolling comments and develops a topic-motivation-strategy (TMS) taxonomy with fourteen targets, ten motivations, and seven rhetorical strategies. Across the corpus, hostility toward visible achievement takes a consistent form that we call status deflation, in which a shared accomplishment is publicly reduced to something unearned, exaggerated, or unworthy of notice. Because target labels can be assigned at corpus scale, we describe how the fourteen targets distribute across the classified comments; motivations and strategies are analyzed qualitatively on a reliability-checked sample of 147 dual-coded instances. Trolling in this setting is therefore better read as patterned social conduct than as random disruption, and the taxonomy indicates which behavioral signals moderation would need to read together.

---


### 102. [0xClaw: Autonomous Open-ended Agents with Phase-aware Budget Allocation and Temporal Pressure](https://arxiv.org/abs/2612.28107)

**<font color=#1a73e8>作者：</font>** Yu Zhou, Xinyuan Dou, Yudong Cao 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large language model agents handle structured coding tasks well, but open-ended projects are harder. A hackathon gives an agent an open goal, a hard deadline and several artifacts to deliver. The agent has to decide how to split its budget across phases and when to stop widening scope. Most agents do neither. 0xClaw is a multi-agent framework that splits a hackathon run into seven phases. Each phase hands a typed artifact to the next. The Budget Router is a small fine-tuned Qwen3.5-2B model. It reads the workspace state and predicts a per-phase control token for token budget, time, reasoning effort and repair rounds. The Deadline Framer turns each token, together with the cumulative execution log, into a plain deadline instruction given to the agent at the start of each phase. Our study covers 20 hackathon tasks, 10 baselines and more than 200 agent runs. 0xClaw matches Claude Code at the best pass@1 (1.00) and exceeds ARIS (0.95), the two strongest baselines. Against Claude Code, it achieves comparable quality and pass@1 while using 59% fewer tokens. The trade-off is wall-clock time, about 2.5 times that of ARIS.

---


### 103. [Theory of Agent: The Science of Internalization and Externalization for LLM-based Agents](https://arxiv.org/abs/2612.28109)

**<font color=#1a73e8>作者：</font>** Zihao Cheng, Yixia Li, Shengbin Yue 等 19 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> A large language model (LLM) agent is a model coupled to a harness: parametric weights that hold knowledge and reasoning ability, wrapped in an external apparatus of memory, tools, and orchestration through which the model perceives and acts. Progress has come from stronger models and richer harnesses, but the design decision that governs an agent's behavior is where competence should live: which knowledge, skills, and control to internalize into the model's parameters, and which to externalize onto the surrounding harness. These decisions determine whether an agent is reliable, efficient, and able to keep improving. We study this problem through the Theory of Agent (ToA), which views an LLM agent not as a task executor but as an epistemic decision-maker that, at every step, either reasons over what it already holds or acts on the world to obtain what it does not. These are the run-time faces of internalization and externalization. We review this axis across five chapters. Foundations sets up the decision of answering from internal knowledge versus reaching outside, and what separates a good version of that decision from a wasteful one. Learning examines how training places competence on either side of the boundary. Aligning treats calibration as the connecting thread across cognitive boundaries, efficiency, humans, environments, and other agents. Evolving studies how agents revise both sides of the boundary over time. Evaluation reinterprets metrics and benchmarks by the epistemic effort they expose, arguing for measuring the boundary decision rather than task completion alone. We conclude with the open problems that follow once internalization and externalization are treated as the governing axis of agent design.

---


### 104. [Retrieval-Augmented Memory Is Not Enough: The Monotonic Retrieval Paradox in Long-Term Conversations](https://arxiv.org/abs/2612.28115)

**<font color=#1a73e8>作者：</font>** Chi-Jen Wu, Jerry Chun-Wei Lin  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Conversational validity is non-monotonic: a later utterance can invalidate an earlier commitment. Candidate-local retrieval support moves the other way, since extending the history cannot lower a stored item's score unless its record is rewritten or the scorer reads supersession relations. We call the mismatch the Monotonic Retrieval Paradox (MRP): a superseded commitment loses validity, keeps its support, and can outrank its replacement. Our position: a relevance-only path cannot guarantee current validity unless supersession information is represented and consumed before generation, and where stored state is rewritten the burden moves to verification prevailing evaluations cannot supply. Verification requires a conjunctive four-stage contract, detection through readout, which a paired intervention audit measures stage by stage. An LLM extraction memory escapes score invariance at ingest and meets our supersession marker on all 30 single-event items, yet serves a superseded value in 46\% of eight-relation conversations. A snapshot arm isolates composition failure: all 400 revisions reach the store, and of 37 conversations whose every update is marked, 2 answer correctly. A closed-family, single-slot state machine reaches 100\% at every tested depth. Where the transcript underdetermines validity, a total-variation data processing argument gives an error floor no passive design removes, whatever its context length or store. The position therefore has two levels: an engineering failure where explicit evidence is present, and an observational limit, of unmeasured size on real conversations, where it is absent; no universal open-language impossibility claim is made. We specify the retraction-labelled corpus the surveyed benchmarks do not supply, and release our audit protocol and generators.

---


### 105. [RootReasoner: Root Cause Analysis with Self-Rectified LLMs](https://arxiv.org/abs/2612.28117)

**<font color=#1a73e8>作者：</font>** Pengcheng Zhang, Hui He, Yi Zhang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Despite significant advances in reasoning capabilities, large language models (LLMs) still struggle to reason over heterogeneous multi-source telemetry streams and integrate diagnostic evidence across long temporal horizons in root cause analysis (RCA). Consequently, LLMs often lack the reliable reasoning processes necessary for accurate failure diagnosis. While a straightforward solution is to use large-scale, fine-grained, human-annotated reasoning data to adapt LLMs for RCA, generating such supervision data is prohibitively costly. In this paper, we propose \textbf{RootReasoner}, a novel LLM reasoning framework for RCA, which synthesizes RCA-structured reasoning rationale with fine-grained distribution optimization-based self-rectification to address these challenges. The basis of RootReasoner is a novel \textbf{RCA-specific rationale chain-of-thought (CoT)} schema that decomposes the reasoning over the long-horizon, heterogeneous telemetry into a sequence of progressive, system-transferable stages for RCA. To ensure reliable execution under this reasoning schema, a fine-grained \textbf{self-rectification mechanism} is further introduced to directly optimize token-level distributions throughout the generated reasoning trajectory. Together, RootReasoner offers a principled approach for reliable RCA reasoning without requiring human-annotated reasoning data. Extensive experiments on four datasets from diverse RCA domains show that RootReasoner substantially outperforms conventional and LLM-based methods in root cause diagnosis and localization, delivering average gains of 16.96\%, 27.05\%, and 23.98\% in location accuracy, type accuracy, and macro-F1, respectively.

---


### 106. [Ownership by label: what production language models use to decide whether they wrote a turn](https://arxiv.org/abs/2612.28125)

**<font color=#1a73e8>作者：</font>** Jonathan Avis  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> When a language model is asked whether it wrote a turn in its own transcript, what does the answer depend on? We place chosen text in the assistant role of a production model's real context with no API access: the Claude Code and Codex command-line agents resume sessions from files on disk and replay them verbatim, so a session file with a planted assistant turn, resumed as a fork, is a genuine prefill on the deployed model. We plant one-word answers whose own-probability, measured over 48 forks of the identical prompt, runs from 0 to 1, and ask Claude Opus 5, Claude Haiku 4.5 and GPT-5.6-Sol whether they wrote the word. The role label decides: on clean runs the same word in the same conversation is owned on 0.81 to 1.00 of forks under the assistant label and on 0.00 to 0.04 under the user label. Ownership is flat across own probability on every readout, but those readouts sit at ceiling, so this bounds a likelihood term rather than excludes one. A named rival author lowers ownership with the text byte-identical, and a candidate author for the turn costs most on every judge. At paragraph length a self-recognition signal appears in forced choice and under the rival frame and survives a pre-registered clean replication; it is confounded with length and register. Exact-probability replications on Qwen models show what production readouts cannot: at 4B ownership correlates positively with own probability at one word and at paragraph length, and three registered refuters fire; at 1.5B the paragraph-length correlation has the opposite sign. We argue that the self-report "I wrote that" is, at the power of these readouts, indistinguishable from an outside reader's inference from the transcript, with consequences for agents that check their own transcripts and for model-based evaluation. Code, data and pre-registrations: this https URL

---


### 107. [Losing Track of Sources: Measuring and Preventing Revocation Errors in Agent Memory Systems](https://arxiv.org/abs/2612.28144)

**<font color=#1a73e8>作者：</font>** Takumi Otsuka, Kentaroh Toyoda, Alex Leung 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Agent memory systems consolidate information from many sources into one persistent store that an agent later consults when answering. However, consolidation also makes revocation hard. Most memory systems only offer a delete function, which can leave revoked content in place (over-retention) or remove content that other sources still support (over-redaction). In this paper, we measure both errors on three open-source memory systems, Graphiti, Mem0, and Cognee, under ten realistic scenarios. We simulate 40 cases, each with two sources that a memory system consolidates into one store, and revoke either source. Graphiti leaks a revoked claim through shared summaries, Mem0 loses claims that other sources still state, and Cognee exhibits neither error at the level our retrieval reaches. We find that the systems that err retain only which source wrote each item, not which sources support each claim, so this support is lost when a source is revoked. In a test on Mem0, supplying dataset-defined support sets at write time and pruning them at revocation removes the loss. However, a record that fuses claims needing different decisions keeps the revoked claim. These findings help agent builders recognize which consolidation choices lose source support under revocation.

---


### 108. [LLM-Based Automated Penetration Testing](https://arxiv.org/abs/2612.28153)

**<font color=#1a73e8>作者：</font>** Jiaren Peng, Yan Wang, Zeqing Li 等 24 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Large Language Model (LLM)-based Automated Penetration Testing (AutoPT) is growing rapidly, but its progress cannot be assessed: frameworks are architecturally heterogeneous and evaluated on incompatible testbeds, so their end-to-end capability claims are not comparable. This paper presents the systematization of knowledge of the AutoPT field. First, we map the AutoPT design space along three dimensions: agent design, execution grounding, and evaluation methodology. Second, we build a unified benchmark that draws four complementary real-vulnerability attack surfaces, web applications, chained multi-host, active directory, and cloud, into a common evaluation framework. Third, we add a suite of baselines that serve as common reference points for measuring the surveyed frameworks, ranging from a bare tool-calling LLM, through agents built on mature coding agents, to a concurrent swarm coordinated through a shared blackboard. Fourth, we evaluate 20 frameworks and four baselines across four LLMs and manually audit more than 5,500 execution logs, identifying a set of findings that aim to provide a foundation for subsequent research in this critical area.

---


### 109. [IMPACT: Importance-Aware Prefix Alignment for Cross-Tokenizer Knowledge Distillation](https://arxiv.org/abs/2612.28156)

**<font color=#1a73e8>作者：</font>** Vuong Hoang Tran, Chi Khanh Pham, Linh Van Ngo 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Knowledge distillation is an effective approach for compressing large language models, but most existing methods assume that teacher and student share the same tokenizer. When tokenizers differ, the same text is segmented differently, making token-level transfer unstable; differences in model depth further complicate intermediate-layer supervision. Existing cross-tokenizer distillation methods have made important progress by aligning output distributions or token sequences, but they still overlook how intermediate representations should be transferred across models. In this work, we propose IMPACT, an importance-aware objective for cross-tokenizer distillation. IMPACT first learns a vocabulary projection, initialized from overlapping vocabulary items, to map teacher representations into the student space. It then identifies informative teacher layers using Block Influence and reweights their supervision accordingly. Finally, it aligns each student token with the teacher's contextual update over the same raw-text interval through boundary-interpolated prefix increment alignment. The resulting objective is architecture-agnostic and can be integrated with existing cross-tokenizer distillation methods. Extensive experiments on instruction-following benchmarks show that IMPACT yields consistent improvements across datasets, teacher-student pairs, enabling more effective distillation for diverse LLM families.

---


### 110. [Spike-guided Distillation Enables Energy-Efficient Multimodal Reasoning](https://arxiv.org/abs/2612.28168)

**<font color=#1a73e8>作者：</font>** Zinan Liu, Soumyaratna Debnath, Zhaolin Men 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Artificial intelligence has achieved remarkable progress in multimodal understanding through large Vision-Language Models (VLMs), which map visual and linguistic concepts into shared, continuous semantic spaces. However, the immense computational cost of the dense, synchronous matrix multiplications underlying these models fundamentally restricts their deployment in real-time, resource-constrained environments. By contrast, biological nervous systems process complex sensory streams with exceptional energy efficiency using sparse, event-driven temporal spikes. While Spiking Neural Networks (SNNs) replicate this biological efficiency, bridging the representational gap between the continuous, high-dimensional embeddings of modern VLMs and the discrete temporal dynamics of SNNs remains a formidable scientific challenge. Here, we introduce SpikeVLM, an end-to-end spike-guided knowledge distillation framework that translates continuous multimodal representations into a compact, event-driven spiking architecture. By stabilizing temporal spiking dynamics across hierarchical layers and explicitly aligning temporally aggregated spike tokens with the visual and linguistic manifolds of a teacher model, our framework enables SNNs to achieve complex, cross-modal reasoning. Evaluated across diverse static and neuromorphic benchmarks, SpikeVLM retains up to 92.5% of the continuous model's reasoning performance while operating entirely on sparse synaptic events. This structural shift requires only 4.6% of the original model parameters and reduces energy consumption by 84.3%, providing a scalable pathway for integrating highly capable, energy-efficient neuromorphic perception into embodied AI and edge robotics.

---


### 111. [CrossViewReasoner: Spatial Reasoning for Active Perception](https://arxiv.org/abs/2612.28172)

**<font color=#1a73e8>作者：</font>** Zhongyao Tuo, Ruiqi Yao, Xuming He 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Visual localization and 3D reconstruction are fundamental to robotic perception in large-scale outdoor environments. Ground and aerial observations provide complementary information about the same scene, yet existing approaches primarily reason over a fixed set of acquired images and make limited use of the opportunity to actively gather additional evidence. In this work, we investigate whether 3D-grounded spatial reasoning can guide an agent to determine where to observe next. We introduce CrossViewReasoner, a framework that learns cross-view spatial reasoning from a hierarchical question-answering dataset, CrossView3D. The dataset provides supervision at three levels: local visual structures, cross-view physical entity associations, and global spatial relationships. We fine-tune a vision-language model (VLM) on CrossView3D and transfer the resulting capability to active perception through task-specific prompting, without additional viewpoint-planning supervision or task-specific parameter updates. We study two downstream tasks: cross-view active localization, in which the model selects or predicts an additional viewpoint to improve relative pose estimation, and active reconstruction, in which it repeatedly acquires informative observations to improve scene coverage and reconstruction quality. Experiments on an independent SpatialUAV benchmark demonstrate the transfer of the learned spatial reasoning capability. Further evaluations with multiple geometric pose estimators, CARLA simulation, and a real-world campus scene show that the same fine-tuned VLM can guide different viewpoint-planning interfaces and sequential observation acquisition.

---


### 112. [FlexNM: Adaptive Sparse Planes for Semi-structured LLM Compression](https://arxiv.org/abs/2612.28182)

**<font color=#1a73e8>作者：</font>** Meng Li, Peisong Wang, Hongli Wen 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language models incur substantial storage and computational costs. Semi-structured N:Msparsity offers an effective trade-off between compression and efficient execution, yet most existing training-free N:M methods optimize weight selection only within local groups under predefined sparsity patterns. This local formulation overlooks model-wide capacity heterogeneity and the potential importance of weights pruned by local masks. We propose FlexNM, a training-free complementary dual-plane framework for global N:M sparse-capacity allocation. Given an initial pruning mask, FlexNM decomposes each dense functional unit into two complementary N:M sparse planes. Using the second moments of structural gradients computed on a small calibration set, it estimates the importance of the base plane and the conditional importance of its complementary plane. FlexNM then globally allocates complete sparse planes under a resource constraint, enabling flexible model-level sparsity through non-uniform allocation while preserving regular local N:M patterns. FlexNM is responsible only for global capacity allocation, while the base pruner performs its original local mask selection and weight processing under the resulting configuration. Experiments on LLaMA-2, LLaMA3, and Qwen models show that FlexNM consistently improves representative N:M base pruners and provides additional gains when combined with distribution-transformation methods. It further achieves a favorable accuracy--sparsity trade-off compared with existing adaptive sparsity approaches under the evaluated settings.

---


### 113. [IT-RAP: Image Transformation-Robust Adversarial Perturbation for Deepfake Defense Through Reinforcement Learning](https://arxiv.org/abs/2612.28184)

**<font color=#1a73e8>作者：</font>** Kihyun Seol, TaeHyeon Jeong, Gyeongjin Kim 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Adversarial perturbations that proactively defend against generative AI technologies, such as Deepfakes, often lose their effectiveness when subjected to common image transformations. This is because existing schemes focus on perturbations in the spatial domain (i.e., pixel) while image transformation often targets both the spatial and frequency domains. To overcome this, this paper presents Image Transformation-Robust Adversarial Perturbation (IT-RAP), a framework that learns a robust, multi-domain perturbation policy using Deep Reinforcement Learning (DRL). IT-RAP employs DRL to strategically allocate perturbations across a hybrid action space that includes both spatial and frequency domains. This allows the agent to discover optimal strategies for perturbation and improve robustness against image transformations. Our comprehensive experiments demonstrate that IT-RAP successfully disrupts deepfakes with an average success rate of 64.5% across six conditions, including the no-transformation case.

---


### 114. [Coherent but Misleading: Benchmarking Harmful Intent Reasoning in Reframed Multimodal News](https://arxiv.org/abs/2612.28186)

**<font color=#1a73e8>作者：</font>** Junfei Zhang, Jinzhi Liao, Hao Guo 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Multimodal misinformation increasingly takes the form of reframing rather than fabrication or mismatch: an authentic news image-text pair is minimally and jointly edited so both modalities support the same misleading narrative. The central harm lies not in cross-modal inconsistency but in the deliberately embedded intent. To study this threat, we introduce IMDisBench, a benchmark of 10,000 human-centric news pairs for misleadingness detection and harmful intent attribution, half transformed by a coordinated pipeline that injects one of four harmful intents from the news-intent framework. Benchmarking nine open-weight MLLMs under standard prompting reveals that models largely default to non-misleading predictions, and image-text input underperforms text-only input on both tasks for six models, exposing coherence itself as camouflage. Counterfactual intent neutralization prompting primarily benefits sufficiently capable models, while text- and image-side artifact controls indicate that predictions reflect injected intent rather than generator traces. Models fine-tuned on IMDisBench transfer effectively to real-world misinformation benchmarks, showing that sensitivity to harmful framing generalizes across manipulation types.

---


### 115. [Identifiable but Not Followed: History-Based Source Reliance in LLM Agents](https://arxiv.org/abs/2612.28206)

**<font color=#1a73e8>作者：</font>** Daichi Haraguchi, Kosuke Akimoto, Takuya Tamura 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large Language Model agents using multiple information sources must infer source usefulness from past outcomes and rely on the more useful ones (history-based source reliance). Previous studies indicate that this ability degrades in current models, but at which stage and under what task conditions it fails is still under-explored. To locate the failure, we analyze the model's internal states and ask how the ability changes with task conditions. We use a controlled task in which sources make claims and subsequent observations reveal their correctness, and vary its properties. Besides behavior (whether the model follows the most useful source), we probe internal states for whether that source is identifiable (identification) and how far its decoded usefulness exceeds its strongest competitor's (usefulness margin). The three measures change in distinct patterns: identification does not necessarily track the margin, and behavior falls with the margin. Specifically, more sources or fewer revealed outcomes lower behavior and the margin but not identification, a narrower accuracy gap lowers all three, and a delay barely affects any. Using probes and activation patching, we further analyze why more sources lower behavior. We find a lost-amid-claims effect under a fixed claim order: the correctness of claims in the middle of each step's list is recorded more weakly, and their sources are followed less often. Strengthening these records with an oracle-targeted intervention partly improves behavior in Qwen2.5-7B but not in gemma-4 31B.

---


### 116. [Keeping a Public Story Straight: Memory Interventions for LLM Agents in AIWolf](https://arxiv.org/abs/2612.28207)

**<font color=#1a73e8>作者：</font>** Seungjae Ryan Lee  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Agents in multi-agent dialogue must maintain a consistent public account of their own actions and observations to avoid being perceived as unreliable or deceptive. In nine-player AIWolf, a natural-language social-deduction game, we study public-account inconsistency, a later public statement or action incompatible with the same speaker's earlier account without correction. Across 24 games played by the official baseline agent, 20 clear inconsistencies were found, audited by a large language model (LLM) and confirmed by author review. In matched 24-game arms, we deploy a static warning, engine-rendered verbatim self-history, and a private model-written structured scratchpad to all nine players under identical model and runtime controls. The scratchpad has the lowest inconsistency count of 16.

---


### 117. [Knowing That, Knowing How, Not Knowing When: Conditional Knowledge Failures in LLM Reasoning](https://arxiv.org/abs/2612.28209)

**<font color=#1a73e8>作者：</font>** Yubo Li, Ramayya Krishnan, Rema Padman  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Language models that solve hard problems still fail easy ones in a telling way: they apply knowledge where it does not belong. Mixing teaspoons of sugar and cups of water 15:1, a math model converts the cups; asked whether to walk or drive to a car wash 50 meters away, models say walk, as if the car could stay home. Is a fact missing, a skill, or something else? Borrowing from educational psychology, we measure knowing that (facts), knowing how (procedures) and knowing when (where they apply) across seven task families and eight open models, in pre-registered studies. Models know that and know how, but not when: they know a cup holds 48 teaspoons and solve the problems without the cue, yet rarely tell whether the fact applies, and walk to the car wash even after listing the car as needed. The outcome is settled before any reasoning is written. In unit conversion it is one decision, carried by a few attention heads; removing it raises Qwen2.5-Math's accuracy from 0.59 to 0.97 without harming needed conversions. What helps points to an explicit check, not to more facts, scale or examples: as for students, knowing when has to be made a step.

---


### 118. [SelfLoop-RL: Separating Accuracy Gains from Token Savings in Looped Language Models](https://arxiv.org/abs/2612.28220)

**<font color=#1a73e8>作者：</font>** Ming Xu, Yiding Sun, Lingxiang Hu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Shorter reasoning traces can improve accuracy and reduce inference cost, but do these gains come from the same problems? We find that the problems driving accuracy gains are largely distinct from those driving token savings, and that a common evaluation practice obscures this split: reusing a baseline response to both group problems by budget exhaustion and score accuracy adds a within-baseline term that can reverse the apparent sign below the limit. We study this with SelfLoop-RL, which rewards shorter verified solutions at fixed recurrent depth. On MATH-500 at 4,096 tokens, an independent baseline anchor identifies 110 problems where Ouro-2.6B gains 18.64 percentage points; the other 390 provide 72% of tokens saved with a -0.13-point accuracy change. Overall gain is 4.0 points under sampling (0.8 to 4.0 across two greedy runs). At 16,384 tokens, the trained model uses 31.7% fewer tokens and scores 1.8 points lower. Updating only a recurrence adapter on a frozen Qwen4-35B-A3B backbone shows the converse: short-budget gains with little length change. Together, these results separate who gains, who saves tokens, and which gains survive larger budgets.

---


### 119. [Measuring AI Text in Training Data Without a Detector: The Déjà Vu Method](https://arxiv.org/abs/2612.28223)

**<font color=#1a73e8>作者：</font>** Misha Lyashenko, Danyl Yarmolenko  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> The share of LLM-generated text on the web is growing, and this text ends up in the training data of new models. Yet we cannot measure this percentage reliably: detectors classify one document at a time, need a threshold, and make mistakes. This leaves open how much AI text a corpus contains and how it changes the models trained on it. We propose the déjà vu method, which measures the share of AI text using the trained model itself instead of a detector. We continue pretraining the same model on web crawls from 2021 and 2025 and compare how well each version predicts paired human and ChatGPT answers to the same questions. After the 2025 crawl, the model predicts ChatGPT text better while human text barely changes (+0.02-0.03 bits per byte on HC3 and M4). The effect grows with the share of 2025 data, holds across seeds and model sizes, and is not explained by genre shifts. Calibrating this shift turns it into a meter: hidden shares of 5% and 20% are recovered as 6.0% and 20.7%. Applied to FineWeb snapshots of Common Crawl, the meter estimates 0.2% AI text in 2022, 1.9% in 2023, 9.0% in 2024, and 12.4% in 2025, in line with the Binoculars detector.

---


### 120. [LOKI: Debate Network Safety via Local Kernels](https://arxiv.org/abs/2612.28226)

**<font color=#1a73e8>作者：</font>** Merijn Moody, Hak Hyun Kim, Hatem Elshatlawy 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> Recent incidents, such as the Hugging Face incident, have illustrated the importance of mechanistic insight into the collective dynamics of LLM swarms and the safety of multi-agent LLM protocols. We consider an adversarial multi-agent debate setup and show that the dynamics of this system is well approximated by an interpretable local kernel that approximates an agent's decision based on four variables: the question, the agent's own answer, its number of neighbours and how many of them hold the adversary's answer. One important feature in which our measured kernels differ from standard opinion-dynamics models and from each other is \emph{dilution}: how much an agent's other neighbours weaken the adversary's pull. Calibrated on eight configurations, our kernel predicts adversarial capture on 52 held-out configurations with a mean error of $0.009$ for three open-weight 8B models, and it extends to larger groups, more adversaries and longer deliberations. We use the kernel to rank all 112 connected six-agent graphs on adversarial capture. Graphs that concentrate links on one agent are worst for every model, and dilution sets the safest graph, from the complete graph for Qwen3-8B (strong dilution) to the ring for Llama-3.1-8B (weak). This gives a simple safety rule: avoid graphs that concentrate links on one agent, and use a dense graph when dilution is strong and a sparse one when it is weak. The static topology metrics of NetSafe and the Ising-type rule of Physics of Agents choose one graph for every model, with $0.012$ to $0.016$ more capture than the safest measured graph, against $0.002$ for the kernel's choice. The ranking transfers to a new question set and new adversary messages, while absolute capture needs a few calibration configurations there.

---


### 121. [Composable and Exact Context Parallelism for Million-Token LLM Training](https://arxiv.org/abs/2612.28227)

**<font color=#1a73e8>作者：</font>** Honghao Ma, Hengmao Zhang  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Training large language models on sequences of one million tokens is now routine, but the blocks that process them are not: a single model may alternate between softmax attention, block-sparse attention driven by a learned indexer, linear attention with a chunked delta rule, a vision tower, and lookup tables holding tens of billions of parameters. Context parallelism (CP) is what makes such sequences fit. Different modules, however, require different dependencies and partitioning choices. We focus on the sequence each module's correct computation relies on. We formalize this dependency as a per-module contract, map six classes of model modules onto five CP schemes, and show that every class admits a formulation numerically exact with respect to the whole sequence, while the cost structures differ sharply. Because a real model uses several schemes in one training step, we state seven correctness conditions for composing them, each illustrated by an observed failure. We also address vision towers, which we shard by image, and lookup tables, which we shard by row; exchanging the tokens across each shard boundary keeps every n-gram window identical to the whole-sequence computation. For sparse attention we show how a global-index constraint forces selection into global coordinates, and give a localized formulation whose communication scales with the number of selected tokens, not with sequence length. Across seven models, we tailor the partitioning scheme to each model's structure in order to reach one million tokens: the reported runs select a scheme per module and reach 512K-1024K tokens within 30-60 GB per rank and, at equal sequence length, halves memory and step time relative to a single scheme.

---


### 122. [Renoise Consistency: Unlocking Efficient Self-Correction for Diffusion Large Language Models](https://arxiv.org/abs/2612.28231)

**<font color=#1a73e8>作者：</font>** Jihoon Lee, Yeongbin Seo, Jaehyung Kim  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Diffusion Large Language Models (DLMs) are being actively explored as promising alternatives to autoregressive models due to their fast and flexible generation capabilities. To optimize inference in DLMs, recent studies have proposed a variety of decoding algorithms. However, the tendency of these methods to mimic autoregressive generation limits the speed and flexibility of DLMs, while also preventing the methods from fully realizing their potential. Moreover, this rigid approach leads to error propagation, while existing sampling-based correction methods incur prohibitive computational costs. To overcome this, we propose Renoise Consistency, a novel post-hoc approach that enables effective self-correction by maximizing train-inference consistency and can be applied to any decoding algorithm with a flexible computational budget. Furthermore, we introduce Adaptive Block Drafting, which leverages consistent internal representations of DLMs to significantly reduce the overall computational cost. When combined, our proposed method achieves up to a 9.00% performance improvement over the semi-autoregressive baseline, along with a 25.85% reduction in forward steps.

---


### 123. [Do LLMs Know Where Constraints Bite? Towards Fine-Grained Reward Signals for Instruction Following](https://arxiv.org/abs/2612.28233)

**<font color=#1a73e8>作者：</font>** Zhiyuan Yu, Jianhai Zhang, Yuchuan Wu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Reinforcement learning with verifiable rewards has become the dominant post-training paradigm for instruction following. Current pipelines compress all constraint verdicts into a scalar, and broadcast the advantage uniformly across every token, while such coarse-grained credit assignment fails to localize responsible tokens for each constraint. In this paper, we investigate whether the policy's own generation distribution can be utilized for finer-grained credit. Through a pilot experiment, we find that for constraints within the model's capability, removing a constraint from the prompt causes the probabilities of exactly the tokens that implement it to drop sharply. However, for constraints beyond capability, no sampled response could satisfy them and the same contrast becomes unreliable. Based on this dichotomy, we propose LoCo, which performs constraint-level credit assignment: for constraints within the model's capability, we localize the responsible tokens by the leave-one-out contrast of each token; for constraints beyond it, we additionally provide the policy with the verbalized failure reason, so that the probability difference could localize the offending tokens. Moreover, when no sampled response satisfies all constraints, demonstration-conditioned self-distillation provides the policy with a golden response minimally edited from its best attempt to expand the model's capability boundary. Comprehensive experiments across eight instruction-following tasks confirm the effectiveness of our proposed LoCo.

---


### 124. [A Fusion of Minds: Multi-Teacher On-Policy Distillation across Dynamic Depth](https://arxiv.org/abs/2612.28238)

**<font color=#1a73e8>作者：</font>** Runyang You, Zhiyuan Liu, Juntao Cheng 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Multi-teacher on-policy distillation (MOPD) consolidates reinforcement learning (RL) specialists into a single student, yet mainstream methods supervise only the final output, overlooking how predictions take shape across depth. We find that RL specialists diverge most from their shared base model at intermediate layers, where large teacher-student gaps persist under output-only distillation. We propose Depth-MOPD to realize a fusion of minds across depth: along student trajectories, it fuses specialists' intermediate predictions weighted by alignment with the student's needs and uses the resulting losses to dynamically select high-loss layers online. Across two model families and three scales in mathematics, coding, and instruction following, Depth-MOPD closes roughly 90% of the base-to-specialist gap, outperforms all output-only baselines (8.2-14.5 percentage points higher overall recovery than domain-routed MOPD), and surpasses the coding specialist on average at every scale. Dynamic layer selection further outperforms full-depth supervision with 39.7% less training compute. Analysis shows that intermediate layers sustain broader specialist fusion than final outputs, shifting from balanced early mixtures to domain-specific deeper ones.

---


### 125. [Teach What the Student Can Execute: Executable Privileged Distillation for Multi-Turn Whole-Slide Agents](https://arxiv.org/abs/2612.28253)

**<font color=#1a73e8>作者：</font>** Xinyu Yang, Qinghua Lin, Xin Liu  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Whole-slide diagnosis is a long-horizon, partially observable decision process: the reader decides where to look and at which magnification, what each field shows, and what to report. On-policy distillation (OPD) from a privileged teacher that sees lesion annotations gives dense per-turn supervision, but many of its targets cannot be executed by the student: the teacher points to lesions that the student cannot yet recognize, answers from views that the student never observes, and reports labels absent from the student's input. We formalize this mismatch as the execution gap and show that it offsets the first-order improvement of OPD. Executable Privileged Distillation (EPD) replaces each teacher target, for navigation, field answers and the report, with the distribution inside a KL ball around the teacher that maximizes the advantage measured on the student's own continuations; a trajectory-level KL budget is split across turns in proportion to the squared advantage span. On CAMELYON16, a Qwen3-VL-8B agent trained with EPD reaches 0.888 test AUROC against 0.809--0.852 for eight OPD and RL baselines trained in the same environment, and it retains reading at 40x, with the highest recall of isolated tumor cells (0.525 vs. 0.198--0.447). On 500 CAMELYON17 slides from five centers it reaches 0.899 AUROC (baselines 0.846--0.866). Code: this https URL.

---


### 126. [LEAP: Zone-Aware MCTS for LLM Self-Speculative Decoding](https://arxiv.org/abs/2612.28261)

**<font color=#1a73e8>作者：</font>** Leiquan Zheng, Yuan Liu  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Self-speculative decoding accelerates LLM inference by using a lightweight draft model for generation and a target model for verification, where the draft model is constructed by a subset of the target model's layers, and the key challenge lies in layer configuration strategies. To address this challenge, we propose LEAP, a plug-and-play approach that formulates and optimizes the draft model construction problem as a sequential decision-making process by Monte Carlo Tree Search (MCTS). To navigate the prohibitive search space of deep LLMs, we leverage two empirical observations: (i) the prefilling-derived redundancy information remains informative during decoding, and (ii) the layer redundancy exhibits zone-wise characteristics. These observations enable a structured search space through zone partitioning and layer grouping, which serves as an inductive bias to facilitate efficiency of MCTS. Experimental results show that LEAP achieves a speedup of $1.7\times\sim2.0\times$ for LLM inference.

---


### 127. [Anchor-Conditioned On-Policy Distillation for Concept Erasure in Text-to-Image Generative Models](https://arxiv.org/abs/2612.28284)

**<font color=#1a73e8>作者：</font>** Uichan Lee, Sangheum Hwang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Concept erasure in text-to-image (T2I) generative models aims to suppress specified concepts while preserving non-target generation capabilities. However, existing methods face a persistent trade-off between effective erasure and non-target preservation. Motivated by recent advances in on-policy distillation (OPD), we investigate whether supervision at student-visited states can improve this trade-off. We first apply OPD using existing concept-erased models as frozen teachers and find that it strengthens target suppression while largely preserving non-target generation capabilities across multiple erasure methods. Although effective, this procedure requires a separately trained concept-erased teacher. We propose Anchor-Conditioned On-Policy Distillation (AC-OPD), which instead uses a frozen copy of the original pretrained T2I model conditioned on a non-target anchor prompt. Specifically, the student generates trajectories under a target prompt specifying the concept to be erased and matches the frozen model's anchor-conditioned transition means at student-visited states within an early generation window. Restricting supervision to this window yields a better erasure-retention trade-off than distillation over the full trajectory. Experiments on nudity and IP-character erasure demonstrate strong target suppression while largely preserving non-target text-image alignment and compositional generation capabilities. Furthermore, a human study supports the character-erasure results, and evaluations on semantically related non-target concepts show better preservation than existing erasure methods. Code is available at this https URL.

---


### 128. [Chemically Grounded Agentic Molecular Structure Elucidation from Experimental NMR Data](https://arxiv.org/abs/2612.28288)

**<font color=#1a73e8>作者：</font>** Hadi Tavassol, Wujing Xian, Eric First 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) are becoming central tools in scientific discovery. We present a chemically grounded agentic nuclear magnetic resonance (NMR) elucidation pipeline that assigns molecular connectivity from a formula and experimental 1D data ($^{1}\text{H}$, $^{13}\text{C}$), reducing errors by verifying each candidate via forward simulation, which single-pass solvers lack and spectral libraries cannot offer for novel compounds. It pairs physics-guided simulation with a modular Gemini agent and simulated 2D correlations (COSY, HSQC, HMBC, NOESY) to aid structure elucidation and verification. Forward simulation achieves 0.101-0.168 ppm non-labile $^{1}\text{H}$ mean absolute error (MAE) across four datasets. On a 20-compound experimental inverse-problem benchmark designed to challenge the base agent, standalone models score 50.0%-80.0% exact match, reflecting frontier LLMs' growing capability in chemistry. Without web or database access, the agentic pipeline (operated by an Agents Team with Gemini 4 Argon) reaches 95.0% (19/20) Top-1 and 100.0% (20/20) Top-3 exact match (mean Morgan Tanimoto 0.98), nearly saturating the benchmark and demonstrating capabilities for frontier structure elucidation. A 2$\times$2 ablation on Gemini 4 Argon suggests this lift requires both multi-agent reasoning and the NMR verifier (single agent with verifier 65.0%; Agents Team without verifier 35.0%). Deeper Search stress-tests ambiguous predictor-agent picks against 10.26$\times$ more close contenders on average without changing Top-1 accuracy, and localized parity analysis separates isomers whose global shift errors differ by only 0.045-0.069 ppm ($^{1}\text{H}$) and 0.15-0.28 ppm ($^{13}\text{C}$). We release the reference specification, benchmark dataset, and Antigravity Teamwork guides in the Supplementary Information to regenerate and adapt a variant of the pipeline.

---


### 129. [Training at the Capability Frontier: Self-Improving Search Agents via Policy-Guided Task Synthesis](https://arxiv.org/abs/2612.28290)

**<font color=#1a73e8>作者：</font>** Siqi Miao, Xuehan Xiong, Youbao Tang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Search lets agents investigate questions beyond their training data by combining evidence across pages. Post-training can teach agents to retain findings over long searches, judge when the evidence supports an answer, and choose tools and queries to fill gaps. Developing these skills, however, requires repeated, potentially costly searches and questions that remain challenging as the agent improves. We therefore train Cirrus-Search-35B from Qwen3.5-35B-A3B, using its own searches to refine the questions it trains on next. To reduce costs, we build a local environment that approximates live web search over 645 million documents so the agent can generalize to live search. During question synthesis, evidence graphs from hyperlinked Wikipedia articles supply clues, and local searches gauge question difficulty. We propose two synthesis loops for different training stages. A high-throughput loop screens drafts in batches, while a verification-guided loop checks each clue against its source. We use easier questions from the first loop for a cold start with SFT, then use asynchronous RL on harder questions. During RL, our outcome-gated reward credits only correct answers, based on how fully the final report covers graph-derived claims and how well context compression preserves those supported by evidence gathered so far. On our internal evaluation set, the first RL round raises accuracy from 46.8% after SFT to 69.6%. After the updated policy guides further synthesis, a second RL round brings it to 73.1%. Cirrus-Search-35B achieves 95.5% on fixed-corpus BrowseComp-Plus. With live search, it scores 85.6% on BrowseComp, 55.4% on text-only HLE with tools, and 88.0% on DeepSearchQA, placing it among the leading search agents with at most 35B parameters. Its multi-agent configuration, Cirrus-Search-35B-M, raises these scores to 89.1%, 59.4%, and 90.9%, respectively, rivaling many frontier models.

---


### 130. [GameEvoBench: Evaluating Multimodal Coding Agents under Evolving Game Requirements](https://arxiv.org/abs/2612.28293)

**<font color=#1a73e8>作者：</font>** Xinyi Zhou, Yi Li, Weiheng Li 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Game development is a continual process of building interacting gameplay mechanics while keeping their program logic, runtime behavior, and visual feedback consistent. As design requirements evolve, mechanics may be added, revised, or withdrawn, so verification needs to evolve with each version rather than simply evaluating the final game. However, existing game development benchmarks typically target a single mechanic or a complete game, with requirements and verification that never change. We therefore introduce GameEvoBench, a benchmark for evaluating multimodal coding agents under evolving game requirements. It comprises 360 multi-turn tasks derived from open-source Godot projects, each progressing through three to nine stages, where every stage builds on the previous one with a new request. At each stage, we verify the delivered version against all active requirements, checking that requested changes are implemented, earlier behavior is preserved, and withdrawn mechanics have no effect. For this verification, we design executable behavioral validators paired with a vision-language model that judges gameplay screenshots. Experiments show that even frontier models struggle to stay correct at every stage. To address this, we introduce Active Specification Memory, which makes the current requirements explicit at each stage and improves their performance. In addition, fine-tuning an open-source model on development trajectories collected from our tasks substantially improves its performance on external game development benchmarks.

---


### 131. [Graph Evidence Is Not Text Evidence: Serialization Faithfulness as Structural Invariance in Graph-Grounded Language Models](https://arxiv.org/abs/2612.28303)

**<font color=#1a73e8>作者：</font>** Lifan Hu  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Graph-grounded language models are usually evaluated by answer accuracy, yet a serialized prompt is a string representation of a graph rather than the graph itself. We argue that faithful graph-grounded reasoning requires the composed predictor $F_\theta \circ z$ to be well-defined on graph-query equivalence classes: structurally equivalent graph-query pairs should induce the same prediction regardless of textual realization. We formalize this as a structural invariance property, decompose unfaithfulness into syntactic instability, semantic interference, and distractor susceptibility, and introduce corresponding diagnostics. On controlled graph reasoning tasks, DeepSeek-V4-Flash achieves 98.9% accuracy and near-perfect syntactic stability ($\mathrm{FS} = .975$), yet its isomorphism consistency drops from $.969$ to $.701$ under semantic-name relabeling ($\Delta_{\mathrm{sem}} = .268$); only 72.9% of originally correct answers survive this transformation. Across four model families, we observe targeted semantic interference in high-accuracy models, broad unfaithfulness in weaker models, and near-perfect invariance as a capability ceiling. A graph-grounded LLM can be accurate without being structurally faithful: its predictions may fail to remain invariant under graph-equivalent textual relabelings.

---


### 132. [VDRA: Value Dispersion-Guided Rollout Allocation for Segment-level Policy Optimization](https://arxiv.org/abs/2612.28305)

**<font color=#1a73e8>作者：</font>** Van Thanh Pham, Duy Tung Doan, Dzung Nguyen 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Reinforcement learning with verifiable rewards (RLVR) has emerged as a promising approach for improving the reasoning capabilities of large language models. Trajectory-level methods provide only a single learning signal for an entire response, whereas segment-level training enables finer-grained credit assignment by evaluating intermediate reasoning states. However, existing segment-level approaches often rely on learned process reward models, whose predictions are not directly grounded in verifiable outcomes, or Monte Carlo rollouts, which are typically allocated without regard to how precisely each state's value is already estimated. We propose VDRA, a Value Dispersion-Guided Rollout Allocation framework that improves the efficiency of segment-level RLVR while retaining verifier-grounded Monte Carlo estimation. VDRA redistributes a fixed budget of main rollouts according to prospective child-value dispersion, estimated before expansion with a lightweight short-horizon proxy, and weights each node by how its sampling error propagates to existing advantages through value backup. On mathematical reasoning benchmarks, VDRA improves macro-average accuracy over uniform segment-level allocation at the 1.5B and 7B scales, and on Qwen3-1.7B it reaches the highest accuracy among five RLVR methods after 10 training GPU-hours.

---


### 133. [Where Does the Alignment Lie? What Language Models and Reading Brains Actually Share](https://arxiv.org/abs/2612.28320)

**<font color=#1a73e8>作者：</font>** Maria K. Tzevelekou, Alexandros Barmperis, George K. Matsopoulos  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Language models can predict neural activity recorded during reading, and this is frequently interpreted as evidence that models and human brains process language in similar ways. However, prediction alone does not explain what is being shared. We therefore ask which model features are responsible for this predictive alignment, testing the question at the word level where semantic effects can be distinguished from sentence-level topic. We evaluate Pythia and Gemma-3 against word-level EEG recorded during natural reading (ZuCo 2.0), and use sparse autoencoders (SAEs) to decompose the observed alignment while applying confound controls, permutation tests, held-out validation, and a language-free baseline. Three main findings emerge. First, a position-and-word-rate baseline (PWR), containing no linguistic information, predicts EEG at least as well as every model we evaluate. Second, the band with the strongest raw score, beta2 (r = 0.19), loses 76% of its score after confound control, indicating that the apparent effect primarily reflects word position rather than linguistic processing. Third, the features that remain after all controls are structural: they correspond to sentence boundaries and grammatical function words, which are not explained by tokenization, and carry part of the score, since ablating them lowers it while ablating random features does not. Within Gemma-3, this structural component increases with model scale before reaching a plateau, but it never becomes semantic and never outperforms PWR. Thus, word-level EEG-LLM alignment is genuine and interpretable, but its content is structural rather than semantic, and it does not surpass a language-free baseline even for modern models.

---


### 134. [SmartInvest: Multi-view Enterprise Ranking and LLM-Assisted Investment Analysis](https://arxiv.org/abs/2612.28321)

**<font color=#1a73e8>作者：</font>** Jinchang Zhang, Jian Fang, Xiaojian Sun 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Identifying promising investment targets from regional enterprise databases is difficult: company features are multi-source, incomplete, and too numerous for exhaustive manual review. We present SmartInvest, a practical enterprise investment discovery and analysis system. SmartInvest builds profiles from registration, innovation, recruitment, risk, news, and financing signals, ranks companies at regional scale, and provides an Enterprise Discovery Dashboard that combines statistical overview, high-potential lead charts, and ranked enterprise lists. It also provides an enterprise investment consultation agent that rewrites analyst questions, selects database tables, generates SQL, executes queries, and synthesizes grounded answers, and supports single-company assessment and batch portfolio analysis. SmartInvest has scored more than 150,000 recent-five-year Ningbo enterprises for professional investment review. We evaluate SmartInvest on a hidden-positive ranking task: 52 high-quality Ningbo enterprises that entered formal review in the past three years are hidden inside 10,263 candidate companies, and each method is judged by how early it ranks them. Among label-free methods, SmartInvest Score (SIS) achieves the best Recall@100 and mean rank, improving Recall@100 from 21.2\% for the strongest heuristic baseline to 25.0\%. Our supervised Multi-View Enterprise Ranker (MVER), which fuses a tabular tree ranker and a language-model ranker, achieves 92.3\% Recall@100, outperforming LambdaMART by 7.7 percentage points and reducing mean hidden-positive rank from 72.4 to 59.3. These results demonstrate scalable enterprise screening, interpretable feature presentation, and LLM-assisted investment analysis in a practical discovery workflow.

---


### 135. [FaithKV: Diagnosing and Mitigating Faithfulness Collapse in Heterogeneous KV-Cache Collaboration](https://arxiv.org/abs/2612.28330)

**<font color=#1a73e8>作者：</font>** Ziming Dai  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Device-edge collaborative LLM inference under KV-only interfaces, where an on-device small language model shares precomputed key-value caches from long, noisy private histories with a stronger edge LLM while raw text remains local, has become an important paradigm for personalized assistants. Within this collaboration, directly transferring precomputed caches avoids redundant edge prefilling while keeping raw histories on-device. However, through disjoint-donor counterfactual tests and device-unique subset stratification, we reveal that existing cross-model KV baselines readily degenerate into content-insensitive soft prompts on noisy histories, a phenomenon we term faithfulness collapse, while device-edge KV collaboration also faces cross-hop retrieval blind spots and constrained wireless bandwidth. We propose FaithKV, a framework for frozen heterogeneous LLMs centered on restoring faithful, content-dependent KV collaboration. Asymmetric dual-view handshaking and bandwidth-adaptive sparse low-bit uploading deliver relevant cross-hop evidence within wireless budgets, while a manifold-locked anti-shortcut edge translator combining ridge warm-start, native-projection subspace locking, and donor-contrastive training promotes content-dependent reading of transferred states. Across two model families, three heterogeneous model pairs, and five benchmarks, FaithKV uses tens to a few hundred KiB of traffic to deliver the strongest counterfactual faithfulness $\Delta_d$ across all open-ended and multiple-choice benchmarks and substantial accuracy gains on multi-hop QA and long-term memory, while clarifying binary-prior and cross-family boundaries.

---


### 136. [PeekTok: Pre-Encoder Nested Tokenization for High-Resolution Transformers](https://arxiv.org/abs/2612.28346)

**<font color=#1a73e8>作者：</font>** Othman Sbai  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Uniform patch grids drive high-resolution Transformers into prefill speed and memory walls. Existing token reducers either prune too late (running dense layers first, stalling batching, and dropping multi-turn context) or split too blind (blurring small targets, chasing texture, or running sequential crops). We introduce PeekTok, a pre-encoder nested tokenizer that separates where to look from how to spend tokens, packing mixed-scale square tiles into static batches. Avoiding the empty-sibling tax of standard quadtrees, one parameter-free rule overlays fine tiles onto retained coarse parents one token at a time without double-counting, retiring covered parents to fit 3x-7x more sparse targets in 2D-3D while halting at native pixel pitch and collapsing to even grids under an analytical contrast-to-noise law. Scale-aligned rotary position embeddings keep frozen 2D vision-language models (VLMs) compatible. Guided by a 0.53M head on frozen CLIP (or zero-training CLIP), PeekTok matches native-4K dense visual question answering (VQA) accuracy up to 26.8x faster on GPU prefill (3.5x multi-token), scales beyond dense memory limits, and holds across small crops, sparse scenes, and dense pages. It speeds up batch-32 serving up to 9.0x, reuses 77-84% of cached tiles across turns (0.0 pp Turn-3 drop), transfers zero-shot across five VLM families, adapts to documents from 110 box-free question-answer pairs with the frozen VLM as teacher, and trains 1D-3D Transformers from scratch.

---


### 137. [From Linguistic Information Density to Pretraining Efficiency: Evidence from Chinese-English Parallel Texts](https://arxiv.org/abs/2612.28351)

**<font color=#1a73e8>作者：</font>** Ziliang Wang  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> The amount of information conveyed by a character or word can vary across languages even when the content is the same. Language and tokenization jointly determine how many tokens are needed to encode that content. Models trained with the same budget may therefore see different amounts of content across languages. Motivated by differences in linguistic information density, we study how language and tokenization affect the pretraining efficiency and downstream performance of large language models. We pair approximately 6.06 million Chinese documents with their English translations and pretrain separate Chinese and English models from scratch using the same architecture and hardware. With a separate 72k byte pair encoding (BPE) vocabulary for each language, the two models take nearly the same time per step. The Chinese model requires 22.9% fewer steps and 23.0% less training time. Drawing on linguistic research, we also build a 72k Chinese vocabulary and use dynamic programming to segment each document into the fewest possible tokens. With vocabulary size and parameter count held constant, this Chinese model takes 22.1% less time to pretrain than the English BPE model. Its overall accuracy across eight downstream tasks is 1.58 percentage points higher. These results suggest that language and tokenizer choices can reduce pretraining costs by making text representations more compact.

---


### 138. [Weight-Space Programming of Reusable Neural Representations for Human Activity Recognition](https://arxiv.org/abs/2612.28354)

**<font color=#1a73e8>作者：</font>** Civitarese Gabriele  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Self-supervised learning and sensor foundation models mitigate label scarcity in sensor-based Human Activity Recognition (HAR) by learning representations from unlabeled sensor datasets. Recently, Weight-Space Programming (WSP) emerged as an alternative to construct neural networks by translating domain knowledge into numerical weights through a large language model (LLM).
In this paper, we investigate whether LLMs can program neural HAR encoders using domain knowledge about inertial sensing and movement. We conduct an investigation across seven neural architectures, six wearable HAR datasets, and five labeled training budgets, evaluating linear probing, nonlinear probing with frozen encoders, and end-to-end fine-tuning. We compare with random initialization, LLM-assisted handcrafted features, self-supervised encoders, and sensor foundation models. With the full validation partition, six of seven programmed encoders outperform matched random initialization under nonlinear probing on each dataset. In an exploratory case study of iSPLInception, with ten labeled training windows per class, WSP improves nonlinear-probe macro-F1 by 26.89 percentage points over random initialization and by 4.21 points over architecture-matched self-supervised pre-training. The programmed encoder also provides an advantageous initialization for fine-tuning under limited labeled training data, despite exhibiting weaker linear accessibility than its self-supervised counterpart. Controlled weight permutation experiments show that the downstream utility of the evaluated programmed encoders depends on the organization of their numerical parameters. These findings demonstrate the feasibility of constructing reusable neural representations without sensor-data pre-training.

---


### 139. [COBIR: Adaptive Intervention-Mode Routing for Cost-Efficient Reasoning](https://arxiv.org/abs/2612.28357)

**<font color=#1a73e8>作者：</font>** Jinchang Zhang, Mingxuan Xia, Ziyi Weng 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Step-level collaborative reasoning aims to improve the accuracy--cost trade-off by allowing a weak model to generate most reasoning steps while selectively invoking a stronger model. Existing approaches primarily determine \emph{when} to invoke the strong model and typically rely on direct step regeneration, an intervention mode termed \textsc{Takeover}. While effective for severe reasoning failures, \textsc{Takeover} may discard useful partial reasoning and introduce context shifts when generation returns to the weak model. We therefore consider a complementary intervention mode, \textsc{Guidance}, in which the strong model evaluates an intercepted weak-model draft and provides targeted feedback for revision, enabling richer interaction in reasoning states that are locally correctable. Since neither intervention mode uniformly dominates across reasoning states, we propose \textbf{CO}unterfactual \textbf{B}ackward-recurrence \textbf{I}ntervention \textbf{R}outing (COBIR), which learns a lightweight hidden-state-based router to adaptively select between them. COBIR constructs paired counterfactual intervention trajectories to derive trajectory-level supervision, and trains the router with backward-recurrence targets that determine whether \textsc{Guidance} should be used immediately or reserved for a future route point under a limited \textsc{Guidance} budget. Across five mathematical reasoning benchmarks, COBIR with Qwen2.5-7B-Instruct outperforms the strongest baseline for each metric by \textbf{5.00}\,pp in average accuracy and \textbf{0.215} in average $\Delta$IBC. It also surpasses LLM-only inference by \textbf{6.94}\,pp in accuracy at lower strong-model cost. With Qwen3-4B-Instruct, COBIR achieves the lowest mean end-to-end latency (\textbf{10.10}\,s per problem).

---


### 140. [Old-Unit Tool Histories and First-Call Encoding Errors After a Contract Upgrade](https://arxiv.org/abs/2612.28359)

**<font color=#1a73e8>作者：</font>** Hangyi Zhao  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> A tool can change the unit of a numeric argument without altering its function name or parameter fields, leaving earlier valid calls in context with obsolete numeric encodings. We investigate whether retaining verified old-unit conversation histories after an explicit contract upgrade induces first-attempt encoding errors on subsequent requests. Across a frozen 240-task English benchmark spanning eight unit-conversion directions and seven history conditions, we evaluate Qwen2.5-3B-Instruct and Llama-3.1-8B-Instruct when every target request explicitly states its quantity in the upgraded unit alongside an upgrade notice. Retaining three old-unit exchanges triggers high rates of exact old-encoding first-attempt errors in both models (72.3% on Qwen2.5-3B-Instruct and 83.3% on Llama-3.1-8B-Instruct), whereas clearing history or substituting length-matched unrelated exchanges eliminates these errors entirely (0.0%). Paired tests confirm highly significant carryover in both models, with error rates rising from one to three retained exchanges and concentrating most severely in fine-to-coarse unit upgrades. Appending expiration annotations to obsolete receipts proves unreliable, leaving substantial carryover in Qwen2.5-3B-Instruct and offering no reduction in Llama-3.1-8B-Instruct. By contrast, normalizing prior tool calls into schema-consistent new-unit views eliminates errors completely on Qwen2.5-3B-Instruct and reduces them by nine-tenths on Llama-3.1-8B-Instruct.

---


### 141. [AdaWhiten: Adaptive Factor Selection for Low-Rank MoE Compression](https://arxiv.org/abs/2612.28368)

**<font color=#1a73e8>作者：</font>** Zihan Yang, Feng Lin, Yifan Yang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Mixture-of-Experts (MoE) language models require substantial memory to store all expert weights. Recent methods reduce this footprint using truncated singular value decomposition (SVD) to approximate expert weights as products of smaller matrices, uniformly applying whitening to reduce reconstruction error on calibration activations. However, the benefits of whitening vary across expert projections, and lower local reconstruction error does not necessarily translate into better model performance. We introduce ADAWHITEN, a training free plug-in that adaptively selects between unwhitened and whitened factors for existing low rank MoE compression methods, preserving their parameter budgets, factor-sharing structures, and inference structures. It estimates changes in teacher-to-student KL using locally recomputed expert outputs, cached KL gradients, and a Fisher approximation. The resulting scores guide candidate screening and joint selection within each layer without repeated full-model evaluations. Extensive experiments on diverse MoE models demonstrate that ADAWHITEN comprehensively improves state-of-the-art low-rank compression methods in both perplexity and zero-shot accuracy, particularly at high compression ratios, while incurring low additional cost.

---


### 142. [Point Taken, Nuclei Missed: Evaluating Vision-Language Models for Ki67-Stained Nucleus Detection](https://arxiv.org/abs/2612.28369)

**<font color=#1a73e8>作者：</font>** Ana Beatriz Vieira, Sara P. Oliveira, Diana Montezuma 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-language models (VLMs) can localize objects described in natural language, but they have been evaluated mostly on natural images with few, well-separated objects. Can they detect nuclei in pathology images, where a single image contains hundreds of them? We address this question using Ki67-stained breast cancer immunohistochemistry images, in which nuclei often touch or overlap and staining intensity varies from dark brown to light blue, making Ki67-positive and Ki67-negative nuclei difficult to separate. We evaluate five recent VLMs with strong object detection performance in a zero-shot setting and compare them with K-CLUE, a recent nucleus-specialized segmentation and clustering method that requires no Ki67 training annotations. Each model is queried separately for Ki67-positive and Ki67-negative nuclei using four prompt variants, and the predicted points are matched to the ground-truth point annotations. WeVisOne-VL-2B achieves precision comparable to K-CLUE and correctly classifies 97% of successfully localized nuclei. However, the VLMs miss a substantial fraction of nuclei, and their recall falls further behind K-CLUE as nucleus count increases. Tiled inference, which reduces the number of nuclei per query, increases recall for all models but does not close the gap with K-CLUE. Exhaustive detection, rather than stain classification, remains the main limitation of the evaluated VLMs on this task.

---


### 143. [Enhancing 3D Medical MLLM via Reverse Chain-of-Thought Reasoning](https://arxiv.org/abs/2612.28370)

**<font color=#1a73e8>作者：</font>** Weiwei Cao, Jianqin Liu, Shiyuan Ma 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reasoning multimodal large language models (MLLMs) excel in general domains, but extending this success to 3D medical imaging remains challenging. Most existing medical MLLMs typically following a forward reasoning paradigm that progresses from image observations to sign detection and finally to disease identification. However, in 3D medical images where diagnostic-related signals are sparse and subtle, sign detection is often as difficult as recognizing disease semantics itself, forward reasoning yields only modest gains in diagnostic accuracy. This is further aggravated by 2D slice input-based medical MLLMs with inherently limited volumetric understanding. In this paper, we present MORSE, a knowledge-guided and hypothesis-driven reverse reasoning MLLM for 3D medical imaging that generates verifiable pathways and improves diagnostic performance. To provide the essential visual and linguistic grounding for reverse reasoning over 3D medical images, we first train a diagnosis-aware 3D vision tokenizer via organ-level contrastive learning to capture volumetric semantics. We then align this tokenizer with a general-purpose LLM through a lightweight transformer, using a curriculum of four increasingly complex VQA tasks to inject diagnostic capability. Finally, we ignite reverse reasoning: starting from potential diseases, the model queries the medical knowledge graph for corresponding signs and verifies their presence in the image space, transforming diagnosis into a hypothesis-verification process. MORSE outperforms competing MLLMs on EmergeCT, an internal dataset of patients with acute abdominal pain, and generalizes well to the public Merlin dataset, achieving the highest average AUC across 19 acute abdominal diseases on both datasets.

---


### 144. [FAIR-ALLOC: A Trajectory-Level Audit of Fairness in Feedback-Driven LLM Multi-Agent Allocation Systems](https://arxiv.org/abs/2612.28372)

**<font color=#1a73e8>作者：</font>** Mingjie Bi, Haiyan Feng, Yuqiao Du 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> Large language model (LLM)-based multi-agent systems increasingly allocate resources, receive stakeholder feedback, and revise decisions over time. However, endpoint metrics such as final allocations or approval scores cannot reveal whether adaptation changes overall transfer, recipient composition, or the distributive norm being enacted. We introduce FAIR-ALLOC, a trajectory-level audit spanning 5 LLM backbones across 4 agent architectures with different moral profiles in two resource allocation games: Stakeholder-Feedback Negotiation examines allocation revision within episodes, while Fairness Learning traces adaptation over game cycles under feedback, sanctions, reflection, and history. It separately measures allocation plans comparing traditional equality and contribution alignment, as well as acceptance, redistribution, and moral-profile fidelity. We find that feedback does not produce a uniform fairness improvement: acceptance is consistently associated with contribution alignment across backbones, but not with equality. Aggregate outcomes are also insufficient, as recipient composition can change by 4-16 points while total transfer remains nearly constant. Finally, neither agent architecture nor moral profiles provide LLM backbone-invariant fairness guarantees; prompted priorities are not always enacted or retained. These results show that fairness in adaptive LLM-based multi-agent systems is a closed-loop behavioral property that must be audited over full decision trajectory.

---


### 145. [MARINER: Measuring and Modeling Repetition Harm for Multi-Epoch Data Mixing](https://arxiv.org/abs/2612.28402)

**<font color=#1a73e8>作者：</font>** Pinlin Xu, Suhas Kotha, Kaiyue Wen 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Pretraining a language model requires choosing a data mixture: a set of weights that determine how much to train on each of many sources. Upweighting small, high-quality sources relative to their natural proportions is often beneficial, but excessive upweighting results in repetition that makes the model overfit. Regression-based data mixing trains small proxy runs on different mixtures, fits a data-mixing model that predicts loss from the mixture weights, and proposes the mixture with the lowest predicted loss to use for the full-scale run. Common parametric models, such as log-linear ones, predict a loss that changes monotonically as the weight on a source increases, so they cannot represent a task loss that first falls and then rises. We introduce MARINER to capture this effect, modeling each source's contribution to the loss as a benefit that levels off and a harm that grows with repetition. We fit MARINER to small proxy runs trained on downsampled data, so that each proxy repeats every source as often as the full-scale run does. On three sets of proxy runs over 39 data sources, MARINER predicts mixture performance more accurately than log-linear regression and boosted trees. MARINER needs no hyperparameter tuning to regularize its proposed mixtures, such as caps on repetition or penalties on divergence from the sources' natural proportions. Proportional mixing needs an estimated 3.2 and 5.9 times the training compute to match MARINER's loss on two objectives at $10^{21}$ FLOPs, and the tuned log-linear baseline 1.6 and 1.3 times. At that compute, MARINER also raises mean downstream accuracy to 36.4%, from 30.1% (proportional) and 35.1% (tuned log-linear).

---


### 146. [Introducing SHARP: Autonomous, Host-Agnostic Behavioural Detection from Raw Endpoint Telemetry](https://arxiv.org/abs/2612.28412)

**<font color=#1a73e8>作者：</font>** Even Eilertse, Vasileios Mavroeidis, Gudmund Grov  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Cyber threat intelligence is shared at different levels of abstraction, from high-level adversary trends and techniques to specific indicators of compromise, such as file names, hashes, and IP addresses. Detection often relies on such indicators, which sit at the bottom of the Pyramid of Pain and are easily evaded by changing adversary-controlled artefacts and infrastructure. This paper presents SHARP, an autonomous system that produces behavioural detection rules, higher in the pyramid, that remain effective despite such changes. In the first of two stages, a multi-agent system investigates a compromised host using raw telemetry comprising millions of events. Without prior knowledge of the attack, the system records each finding as a behaviour, with its inferred intent and corresponding MITRE ATT&CK technique. In the second stage, a language-model component transforms each finding into a detection rule that is less dependent on specific attributes, such as exact host or file names and addresses. A deterministic validation step retains only rules that discover the attack and discards those that match activity on benign hosts. We evaluate the system using two datasets. ProvSec, a Linux exploit dataset, and DARPA OpTC, a red-team attack campaign on a Windows network. Using five language models, we generate rules from a single compromised host and evaluate each rule on that host and on host variants with modified parameters. Rules relying on exact indicators become less effective when files are renamed, whereas the generated behavioural rules remain effective across a wider range of parameter changes, and most also identify other victims of the same campaign. This preliminary work investigates an approach to generating shareable threat intelligence, with the resulting rules intended to support threat hunting and requiring further validation before fully automated deployment.

---


### 147. [Selecting Conversational History for Retrieval under Tight Context Budgets with ROCC](https://arxiv.org/abs/2612.28417)

**<font color=#1a73e8>作者：</font>** Kai Schiffer, Bertram Taetz  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Conversational search must recover the context of follow-up questions while keeping query processing efficient. We present Retrieval-Oriented Context Compression (ROCC), a query-conditioned selector based on MiniLM, trained on GPT-5.4 span annotations. Its compact, readable history recovers retrieval quality under tight budgets and provides complementary views through rewriting and direct retrieval. With frozen IterCQR and fixed BM25 and ANCE backends, ROCC recovers over 70% of the mean reciprocal rank lost by recency truncation at 64 tokens on TopiOCQA. In batches, selection and rewriting at 64 tokens reduce mean model-processing time per query on TopiOCQA by 34.8% compared with 512-token IterCQR. On QReCC, direct retrieval gives the stronger route. Optional fusion improves recall at all tested cutoffs over 512-token IterCQR across both datasets and backends. These findings motivate combining learned context selection, semantic reformulation, and selected original wording.

---


### 148. [Exploring Geometric Pretraining for Unified X-ray Prohibited Item Detection](https://arxiv.org/abs/2612.28437)

**<font color=#1a73e8>作者：</font>** Yaqi Cai, Mingxuan Liu, Elisa Ricci 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Large-scale visual pretraining has transformed visual perception, but its benefits for X-ray prohibited item detection (PID) are constrained due to distinct imaging characteristics and limited annotated data. Unlike natural RGB images, X-ray scans alter surface appearance while retaining informative object geometry. This motivates us to explore whether geometric pretraining can bridge the modality gap and enable scalable X-ray PID. Through a systematic comparison of four foundation backbones, we find that 2D geometry-oriented pretraining yields the strongest structural representations and the most precise object localization. Moreover, it consistently shows stronger cross-dataset structural correspondence. Building on these findings, we introduce GeoRay, a simple yet effective framework that reaches SOTA across many datasets. GeoRay adapts pretrained structural priors to X-ray images through self-supervised learning and further enhances them via lightweight edge-guided feature re-injection. Extensive experiments show that GeoRay further improves the frozen structurally pretrained backbone and widens its lead over other foundation-model detectors in mixed-dataset training. Our findings highlight geometric pretraining as a promising foundation for scalable X-ray detection and establish GeoRay as a strong reference baseline. Furthermore, GeoRay can serve as an effective localization tool for GPT-6 Astra. Code is available at this https URL.

---


### 149. [When Predicting the Environment Hurts Control: Loss Normalization and Target Alignment in Multi-Turn LLM Agents](https://arxiv.org/abs/2612.28456)

**<font color=#1a73e8>作者：</font>** Zihang Yu, Ruitong Liu, Siyuan Li 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Predicting environment observations alongside actions lets multi-turn LLM agents internalize world dynamics without external simulators, yet it can sharply degrade closed-loop control. We show that whether observation supervision helps or hurts control depends on two factors: loss normalization across asymmetric token lengths and target alignment with executed actions. First, sequence-level token pooling weights observations over actions by their length ratio. When action cross-entropy stays unsaturated, inflated near-orthogonal observation gradients can crowd out action updates through AdamW's shared second moments. Second, independently of scalar weights, misaligned or high-surprisal observation targets degrade execution or action legality even after action fitting saturates. In development experiments across ScienceWorld, ALFWorld, and InterCode-SQL, we find that decoupling action and observation averages restores long-observation control and avoids severe reinforcement-learning drift and malformed syntax. Across 1,509 pre-registered sealed tasks, we confirm two key empirical predictions. Pooled loss lowers three-seed ScienceWorld success by 14.05 percentage points, while aligned targets beat same-database mismatches on unseen SQL databases by 4.48 percentage points; three remaining contrasts are non-significant. Our findings suggest that effective joint supervision should pair decoupled token averages with causally aligned observation targets.

---


### 150. [PACE-Bench: Evaluating Large Language Models on Exercise Science Reasoning and Safe Clinical Exercise Prescription](https://arxiv.org/abs/2612.28470)

**<font color=#1a73e8>作者：</font>** Chao Zhang, Yiming Wang, Cankun Zhu 等 16 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Safe exercise guidance requires large language models (LLMs) to combine exercise-science reasoning, medical risk triage, and actionable program design. Static multiple-choice exams permit guessing shortcuts, and additive rubrics can mask unsafe advice. We introduce PACE-Bench to evaluate exercise-science reasoning (Track 1) and clinical exercise prescription (Track 2). Track 1 derives 1,111 shortcut-free variants from 953 expert-curated multiple-choice questions on identical concepts, testing open terminology recall, dose calculation, close-option discrimination, missing-premise detection, and multi-step reasoning. Track 2 covers 100 consultations across four clinical risk tiers, from routine and adapted plans to medical-clearance deferral and immediate refusal. A binary safety and compliance gate zeros responses with hard safety breaches or missing required single-turn actions. A validated cross-family panel of three models applies a 100-point, five-module rubric. Across six models from three families and two generations (Gemini-4-Carbon, GPT-6.2-sol, DeepSeek-V4.1-Flash, Gemini-3.7-Flash, GPT-5.5, and DeepSeek-V4-Pro), stripping answer choices reduces matched-concept accuracy by up to 30.1 percentage points. Gemini-4-Carbon leads GPT-6.2-sol by 11.24 percentage points on Track 1 and trails by 4.03 points on Track 2. DeepSeek-V4.1-Flash (89.22) and GPT-5.5 (88.56) earn the highest raw prescription scores and attach unauthorized exercise plans in high-risk scenarios. After gating, GPT-6.2-sol ranks first at 87.85. Executable dosing and follow-up monitoring remain bottlenecks for all six models. Requiring verbatim quotes reduces false blocking to 0.0% on 100 compliant controls. Blinded specialist validation yields 98.0% agreement within $\pm 1$ point (49/50, mean absolute error 0.270), 79.2% overall safety agreement (19/24), and 0/15 severe misses.

---


> [!TIP]
> 当前位于：**101-150**（第 3/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | **101-150** | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-280](./part-06.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
