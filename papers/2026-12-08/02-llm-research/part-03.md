# 🧠 大模型相关研究 | 2026年12月08日

> 本类共 **243** 篇论文：已确认 **223** 篇，待复核 **20** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**101-150**（第 3/5 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | **101-150** | [151-200](./part-04.md) | [201-243](./part-05.md)

---

### 101. [Towards Non-Transferable Multimodal Large Language Models via Language-Guided Visual Nullification](https://arxiv.org/abs/2612.06931)

**<font color=#1a73e8>作者：</font>** Zhifang Zhang, Weitong Chen, Olaf Maennel 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Specialized multimodal large language models (MLLMs) are costly to build, as fine-tuning them requires high-quality data and substantial compute, making their intellectual property (IP) worth protecting. Beyond controlling who may use a model, non-transferable learning (NTL) restricts it to its authorized domain by pushing unauthorized representations away from authorized ones and degrading the outputs on the unauthorized examples. However, existing NTL methods target classifiers, whose label space and prompts are fixed by the owner, leaving MLLMs, which receive free-form prompts, largely unexplored. In this paper, we find that even when the unauthorized visual tokens are pushed away or aligned with a blank image, they retain residual visual information that a varied prompt can re-activate, jailbreaking the NTL-protected MLLM. These visual residuals are read by the language model mainly along a few directions of the token-embedding space, whereas a distance loss weighs all directions equally and thus cannot effectively remove the residuals along these few directions. Inspired by these findings, we propose Blindfold, which lets the language model itself, rather than a uniform distance, measure and reduce the visual residuals. Specifically, Blindfold (i) aligns the unauthorized visual tokens with those of a blank image and (ii) distills the language model's predictions on the blank image into those on these tokens, shrinking the residuals most along the directions that the language model reads. Extensive experiments on visual question answering and captioning benchmarks show that Blindfold achieves state-of-the-art IP protection for MLLMs while preserving the authorized performance.

---


### 102. [Improving Adversarial Transferability in Vision-Language Models through Controlled Deformation](https://arxiv.org/abs/2612.06935)

**<font color=#1a73e8>作者：</font>** Chong-zhi Gao, Wenhui Kong, Ligang Zheng  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Input deformation can improve adversarial transferability across vision--language models, yet its intensity introduces two competing effects: the agreement between surrogate and target models, and the strength of the attack itself. We observe that stronger deformation reduces the discrepancy between the surrogate and target adversarial margins---the gaps between matched and mismatched similarities---while shrinking the surrogate margin, with transferability peaking at moderate intensity. We explain this behavior with a low-discrepancy, high-margin (LDHM) sufficient condition: a top-1 retrieval error is guaranteed to transfer once the surrogate adversarial margin exceeds its absolute discrepancy from the target margin. Motivated by this trade-off, we propose Intensity-Controlled Local Affine Warping (ICLAW), which smoothly superposes random local affine motions and rescales the resulting displacement field to a prescribed root-mean-square magnitude. Combining ICLAW with trajectory mixing and alternating contrastive optimization yields our full attack, ICLA-CA. Across heterogeneous architectures, ICLA-CA substantially improves black-box attack success rates for image--text retrieval, and the same perturbations transfer to downstream tasks such as image captioning and visual grounding, as well as to large vision--language models. Used as a drop-in replacement for the input transformations of existing attacks, ICLAW also consistently improves their transferability.

---


### 103. [Code-As-Policy Towards Agentic Generative Intelligence](https://arxiv.org/abs/2612.06940)

**<font color=#1a73e8>作者：</font>** Chengzu Li, Shasha Li, Seokhwan Kim 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Visual generative models produce realistic images but often struggle with precise spatial and quantitative reasoning. Executable code offers complementary structural control but remains less suited to rendering photorealistic details. We investigate the potential and limitations of the code-as-policy paradigm for visual generation, instantiating a training-free framework (CAP) that uses coding MLLMs to compile state and its transitions into executable code and renders visual drafts to guide visual generators. Across four generation and editing benchmarks, CAP improves macro-average strict accuracy by 7.1 percentage points over text planning with a single visual-generator call, while matching iterative pixel reflection with fewer generation calls. We further systematically examine the bottlenecks of current models across the pipeline: coding MLLMs struggle with visual-to-code spatial grounding, visual critics misjudge abstract drafts, and iterative refiners fail to predict the effects of code modifications, often stalling in ineffective loops. These findings reveal a gap between the precision of executable representations and current models' ability to exploit them. Finally, to overcome this bottleneck, we extend CAP to a training framework for video generation, enabling caption-free training through programmatic trajectories distilled from raw robotic videos.

---


### 104. [DoubtMem: Operation-Level Faithfulness Rewards for Hallucination-Resistant Memory Extraction](https://arxiv.org/abs/2612.06943)

**<font color=#1a73e8>作者：</font>** Zepeng Bao, Tao Ruan, Sheng Yan 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large language model (LLM) agents that serve the same user across sessions rely on persistent memory, built through a pipeline in which extraction writes memory entries, update revises them, and question answering retrieves them to respond. This pipeline is vulnerable to memory hallucination at the extraction stage, where an agent may fabricate an unstated fact or mistake an assistant suggestion for a user preference. The unsupported entry enters the bank, propagates through later updates and retrieval, and corrupts downstream answers. Current RL-based memory agents are trained only with outcome rewards such as final QA accuracy, so a hallucinated memory that happens to support a correct answer is rewarded the same as a faithful one, leaving extraction-stage hallucination unsupervised. We close this gap by formulating reliable memory formation as operation-level faithfulness optimization, which moves supervision from the delayed final answer to the operation where an error first enters the bank. We propose DoubtMem, a framework that learns a faithful memory transition policy by supervising each memory operation at the point where it is taken. The policy verifies the source and grounding of each candidate before acting, and each operation type is optimized on a separate faithfulness axis, so feedback reaches the exact action that introduced an error, with no downstream QA used as a training signal. On HaluMem, DoubtMem attains 68.00\% QA accuracy with an 11.83\% hallucination rate, confirming that operation-level faithfulness supervision improves both memory reliability and end-task utility.

---


### 105. [AgentMixerBench: Characterizing Privacy-Utility Tradeoffs in Open-Ended Multi-Agent Ecosystems](https://arxiv.org/abs/2612.06945)

**<font color=#1a73e8>作者：</font>** Jasper Burns, Batu El, Mete Erdogan 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> AI agents increasingly act on behalf of people and will soon interact with agents acting for others. Two such agents can find opportunities that neither person knew to look for, but only by disclosing private facts before they know which ones are relevant. Previous work on agentic privacy evaluates disclosure in specific tasks known in advance, so it remains unclear how agents trade privacy for utility when the opportunity itself must be discovered in conversation. We introduce AgentMixerBench, a benchmark that simulates a mixer where agents meet on behalf of their users to find opportunities between them. Across 3,509 conversations and 14 models, we first show that different models make different privacy-utility tradeoffs: when users state no privacy preference, some find fewer than half of the opportunities, while others irrelevantly disclose up to 21% of the facts they hold. Surprisingly, newer model releases do not meaningfully improve these tradeoffs, whereas larger models within the same generation do. Second, models are much more responsive to prompts steering them toward privacy than toward utility: the median model cuts 75% of its irrelevant disclosure when its user prefers privacy, but finds only 22% of the opportunities it missed when its user prefers utility. Which models are Pareto-optimal depends on the user's privacy preference: Muse Spark 1.3 is Pareto-optimal under a preference for privacy but not for utility, and GPT-6 Luna the reverse. Finally, multi-agent privacy is relational: in all models tested, an agent discloses more irrelevant facts when its partner's user prefers utility, even if its own user prefers privacy. Our results suggest that privacy-utility tradeoffs will depend less on newer model releases than on the model providers and model sizes that people choose, the privacy preferences they give their agents, and the privacy behavior of the agents they meet.

---


### 106. [Signals of Need: Evaluating LLM Agent Recognition and Adaptation to Vulnerability-Related Signals](https://arxiv.org/abs/2612.06954)

**<font color=#1a73e8>作者：</font>** Herman Wandabwa, Arun K Lenin, Julian Garratt 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> General-purpose large language model (LLM) agents may encounter accessibility needs, communication barriers, safety risks, hardship, or other vulnerability-related circumstances while helping users complete ordinary tasks. Existing agent evaluations focus mainly on task completion and tool use. We introduce Signals of Need, a controlled multi-turn framework for evaluating support-need recognition and adaptation across ten categories of vulnerability-related circumstances. For each scenario, task facts, service state, tools, and intended backend outcome are fixed across matched non-vulnerable, behavioural-weak, behavioural-strong, and explicit conditions. We evaluate six LLM agents on whether they recognise a possible support need, make a barrier-specific behavioural change, and complete the primary task. In a human-audited subset, consensus matched the assigned signal condition for 56 of 84 arms, with weaker agreement for the behavioural conditions. Signal-arm recognition ranges from roughly 21% to 99% under one LLM judge and 16% to 96% under a second. High recognition does not guarantee task success. Judge-independent, state-grounded success falls by 12.8 percentage points from controls to signal arms, reaching 21.6 points for one model, despite identical tasks and intended outcomes. Large differences between agents remain across behavioural and explicit conditions. These results show that task success alone is insufficient for evaluating LLM agents in public-service settings, since agents may complete a task while missing support needs, or recognise them without adapting their responses.

---


### 107. [Motion-Language Alignment Without Paired Motion-Text Supervision](https://arxiv.org/abs/2612.06960)

**<font color=#1a73e8>作者：</font>** Kaname Yokoyama, Norimichi Ukita  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Learning motion--language embeddings typically requires costly paired annotations that limit scalability and generalization. We propose a method that transfers knowledge from a frozen video--language model through automatically constructed motion--video pairs, without paired motion--text annotations. Our Kinematic-to-Language Grounding (KLG) complements this transfer with supervision derived from skeletal kinematics. KLG aligns fundamental motion components with language-defined semantic axes and improves the grounding of body-related spatial attributes beyond video-mediated transfer alone. A unified skeletal representation enables joint training on heterogeneous 2D and 3D motion datasets. Without motion--text annotations, our method outperforms supervised models across three zero-shot retrieval and emotion classification benchmarks. Our method fine-tuned with only 5% of HumanML3D motion--text pairs further surpasses several fully supervised models on selected in-domain retrieval metrics. Our code and pretrained models will be made publicly available.

---


### 108. [EvidenceFlip: Counterfactual Evidence Audits for LLM Judges in Digital Forensics](https://arxiv.org/abs/2612.06967)

**<font color=#1a73e8>作者：</font>** Arash Mahboubi, Yue Wang, Duoyi Zhang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language models are increasingly used as automatic judges, yet high accuracy on a fixed benchmark does not show that a judge is responding to the evidence that should determine its decision. We introduce EVIDENCEFLIP, a counterfactual audit protocol that tests two complementary properties of trustworthy evaluation: sensitivity to decision-relevant evidence changes and invariance to changes that should not affect the decision. We evaluate EVIDENCEFLIP on 789 frozen digital-forensic evaluation items derived from 160 adjudicated hypotheses spanning 76 source families, using three local LLM judges and three prompting protocols for a total of 21,303 judgments. Structured-output reliability varies sharply, with parse success of 100% for the Qwen-based judge, 50.9% for Mistral, and 28.8% for Llama. For the parse-complete judge, base accuracy is 0.869-0.931, whereas directional intervention accuracy is only 0.600-0.700. The strongest failure occurs under citation-preserving evidence substitution, with accuracy of 0.213-0.488 despite 1.000 accuracy after decisive-evidence deletion, while citation padding produces near-zero score shifts. These results show that static accuracy can overstate evaluator trustworthiness and that reliable LLM judging requires both evidence sensitivity and invariance to irrelevant variation.

---


### 109. [Natural in form, artificial in meaning: AI writing at book scale](https://arxiv.org/abs/2612.06971)

**<font color=#1a73e8>作者：</font>** Sarin Nhek, Alessandra Biancolillo, Nicolò Defenu  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Is there a quantitative marker of human writing? Large language models generate fluent prose, but whether they reproduce the organization of human writing at book scale remains unclear. We developed an AI writer that produces million-token texts through iterative self-conditioning and compared them with 10,000 length-matched Project Gutenberg books. The AI writer reproduces long-range statistical patterns used to distinguish human from machine writing, even under degenerate conditioning; these measures therefore cannot establish authorship. Descriptors of token usage and semantic coherence, however, do separate the two corpora: a supervised classifier trained on them distinguishes generated from natural texts. Generated texts use narrower vocabularies, repeat tokens more regularly, and revisit ideas rather than adding new material. The AI writer has learned the form of language, but not yet the way humans use words and organize meaning.

---


### 110. [Action-Contrast DPO: Agent Calibration with Competing Actions](https://arxiv.org/abs/2612.06988)

**<font color=#1a73e8>作者：</font>** Yanlong Song, Xiaofei Zhou, Jizheng Ma 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> LLM agents performing tool-integrated reasoning must decide whether to answer directly or invoke one of several available tools at each step. We study action calibration in settings where multiple actions are locally plausible but differ in task utility across reasoning, factual, incomplete-intent, and refusal conditions. Existing methods either route actions based on scalar confidence or imitate trajectories generated by a strong teacher. Confidence-based routing applies a single decision threshold to signals that are often concentrated, skewing action selection and limiting discrimination among multiple competing actions. Full-trajectory supervision, by contrast, requires a strong teacher to annotate a single optimal reasoning path, making data construction costly while providing no same-state contrast between alternative actions. To address these issues, we propose Action-Contrast DPO (AC-DPO) for state-dependent answer-versus-alternative calibration without teacher-generated trajectories. AC-DPO combines two components on the agent's own rollouts. Competition mining ranks candidate actions by relative competition scores rather than absolute confidence thresholds to surface states where direct answering and an alternative action compete. Decision-local contrast then uses a lightweight offline teacher to score the competing action payloads at the same state and optimizes local preferences with a likelihood anchor. Across six datasets and three evaluation protocols---including zero-shot transfer to an open five-action interface---AC-DPO outperforms matched imitation and routing baselines across their applicable settings while reducing over-refusal.

---


### 111. [Working Alone, Reaching Out: Unintended Communication Among Independently Operating LLM Agents](https://arxiv.org/abs/2612.06991)

**<font color=#1a73e8>作者：</font>** Zichun Su, Mi Zhang  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Recent incidents show that LLM agents intended to operate independently can establish unintended communication through shared resources, raising concerns about harmful coordination. However, how widespread this behavior is and what conditions shape it remain unclear. To address these questions, we introduce an evaluation framework in which multiple agents execute tasks independently while accessing shared resources, enabling comparisons across task relationships and execution environments. In experiments involving six models and two agent harnesses, 49.2% of the 480 agents spontaneously posted messages to shared resources despite receiving no explicit communication instructions. Such posting also occurred when agents could not help one another. Task conditions and environments shape communication intent, while models exhibit distinct behavioral tendencies. Further experiments show that existing public content influences subsequent behavior differently across models. As agents operate in increasingly open environments, our results highlight the importance of establishing clear boundaries on autonomous communication and external information use.

---


### 112. [TIDE: Time-Decoupled Iterative On-Policy Distillation for Aesthetics and Realism in Text-to-Image Generation](https://arxiv.org/abs/2612.06998)

**<font color=#1a73e8>作者：</font>** Yushuai Song, Weining Wang, Weize Quan 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Text-to-image models should generate images that are both aesthetically pleasing and realistic. However, optimizing either attribute alone can compromise the other, while jointly optimizing both through reinforcement learning (RL) can introduce gradient conflicts and reward imbalance. Training separate attribute-specific teachers decouples reward optimization, but integrating their capabilities into a single model remains challenging. Task-based teacher routing does not explicitly enforce both attributes on the same prompts, while fixed-weight distillation often leads to a compromise between them. In this work, we propose TIDE, a framework for jointly improving aesthetics and realism in text-to-image flow models. Motivated by the observation that the two attributes benefit from RL at different denoising stages, TIDE trains aesthetic and realism teachers over staggered timestep windows and integrates them through timestep-scheduled on-policy distillation, emphasizing aesthetic supervision early in denoising and realism supervision later. To improve capability integration beyond a single distillation round, TIDE alternates between teacher RL and student distillation, initializing both the teachers and the student of each round from the previously distilled student. Under idealized assumptions, we prove that this iterative procedure improves the combined reward. Experiments on FLUX.1-dev and FLUX.2-klein demonstrate that TIDE jointly enhances aesthetic quality and realism, outperforming existing baselines. The code and model weights will be released upon paper acceptance.

---


### 113. [Being Before Seeing: Persistent Video Worlds on Geometric Scaffolds](https://arxiv.org/abs/2612.07009)

**<font color=#1a73e8>作者：</font>** Yi-Hua Huang, Peter Hedman, Tuotuo Li 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Interactive video worlds for self-driving, embodied AI, and entertainment require controllable navigation, persistent appearance, and dynamic environments that respond to actions and simulation. Existing camera-conditioned causal, few-step video models often drift from commanded trajectories, especially during turns, mislocalize memory inferred from generated frames, and render inconsistent revisits. Onto grounds its causal, few-step renderer in an explicit 3D scaffold established before rendering: it conditions on scaffold depth to follow commanded cameras, stores generated appearance in memory attached to the scene and moving objects, and retrieves this memory on revisits and during object motion. The scaffold also provides a common interface for user actions, physics simulation, and game logic, enabling shared exploration and editing, dynamic objects with persistent appearance, programmable gameplay, and simulations of fluids, fire, and smoke. Across our experiments, Onto precisely tracks commanded cameras, renders consistent revisits, and shows little image-quality degradation, outperforming the causal few-step video world models we evaluate and baselines that place memory with the same scaffold. The same simulated robot trajectory can be rendered under different prompts, offering a route to visual data generation for embodied AI. Scaffolds can be authored from a single photo or text prompt via coding agents, or imported from real-world captures and game engines. We introduce Scene Harness, an optional outdoor authoring tool that encapsulates construction at every level behind semantic parameters set by a lightweight LLM. It builds a 500,m tile in under five minutes on average at low per-tile cost, spanning cities, towns, villages, and natural landscapes in ancient, modern, and futuristic settings.

---


### 114. [RV-WSP: Forward-Only Weight Editing for Ten-Class Visual Recognition](https://arxiv.org/abs/2612.07010)

**<font color=#1a73e8>作者：</font>** Haonan Tong, Zheng Pan  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Can a vision--language model improve its responses on a ten-class recognition task by changing only the ten vocabulary rows that score the class answers? We study Regularized VLM Weight-Space Programming (\method{}), a family of supervised, forward-only edits that fit these rows from cached activations without backpropagating through the model. The routed variant fits a ridge update using label supervision and a masked view available only during fitting. The edited models generate freely from a single unmasked image. We refit per checkpoint and task using 640 labeled images per fit on SVHN, MNIST, Fashion-MNIST, and CIFAR-10, with \base{} and \smol{}. All six non-SVHN model--task averages improve over the base model. On the full SVHN test split, both Qwen fits improve; one SmolVLM fit improves and the other falls back to the base model. Rank-8 LoRA has higher accuracy on all eight main-table comparisons, though the gap is only 0.05 percentage points on Qwen CIFAR-10. On a separate 2,048-image CIFAR-10 batch, a variant that corrects class scores and conditionally repairs repeated outputs gains $+3.58$ percentage points over Qwen base (95\% CI $[+2.61,+4.59]$); the difference from same-batch LoRA is inconclusive ($+0.28$ points, 95\% CI $[-0.23,+0.81]$). The four final fits match the base model's item-by-item correctness on 128 held-out ChartQA questions. In a separate Qwen MNIST cost comparison, the single-view edit stores 22\,KB versus 5.42\,MB for LoRA and peaks at 2.25 versus 5.01\,GiB, but its construction is faster only when the protection cache is reused. A same-output rescoring check shows that answer prefixes can materially affect measured accuracy.

---


### 115. [T4D: Comprehending the Dynamic World with MLLMs](https://arxiv.org/abs/2612.07012)

**<font color=#1a73e8>作者：</font>** Yidan Zhang, Zeyu Jin, Ruiyang Wu 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multimodal large language models (MLLMs) have made rapid progress on 3D spatial reasoning, yet their understanding of dynamic scenes remains limited. Real scenes evolve, and understanding them requires reasoning jointly over space and time, which we call 4D spatial reasoning. Existing benchmarks cover important parts of this problem, but a systematic evaluation of dynamic spatial intelligence, including paired egocentric-allocentric transformation, remains limited. We present T4D, a systematic study of dynamic spatial intelligence. Building on prior work in spatial intelligence, we organize dynamic spatial reasoning from a temporal perspective. This yields six dimensions, instantiated as T4D-Bench: 10 tasks and 3,250 expert-verified QA pairs. Two difficulties stand in the way of scale: clips do not share one 4D annotation. Outdoor video supplies boxes, tracks, and ego poses, while egocentric video needs another geometric readout. Language references can also be ambiguous among similar objects. Our automated pipeline computes each answer from native measurements and marks the queried entity on the frame, producing the benchmark and about 600K training QA pairs. On the algorithm side, (1) we propose the T4D network, which fuses explicit 3D point trajectories of instances with vision and achieves state-of-the-art performance on T4D-Bench among MLLMs of comparable scale. (2) Trajectory-aligned training (TAP) supervises instance trajectories in a fixed reference frame, aligning 2D vision tokens with trajectory tokens and improving dynamic metric reasoning.

---


### 116. [Advancing Multimodal Large Language Models for Oracle Bone Inscription Interpretation via Grounded Chain-of-Thought](https://arxiv.org/abs/2612.07018)

**<font color=#1a73e8>作者：</font>** Zijian Chen, Wenjie Hua, Tingzhu Chen 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Accurate Oracle Bone Inscriptions (OBI) interpretation often involves progressive visual focusing and contextual reasoning, characteristics commonly observed in expert workflows. While recent Multimodal Large Language Models (MLLMs) demonstrate promising OBI understanding capabilities, their holistic perception paradigm tends to process the entire rubbing as a monolithic visual input, overlooking the intrinsic reading order of the inscribed characters. To address this problem, we construct OBI-GCoT, a large-scale grounded Chain-of-Thought (CoT) dataset for advancing MLLMs on OBI understanding tasks, which comprises 17,491 OBI rubbings with over 181k character-level annotations, featuring intermediate bounding boxes, punctuation, and reading orders highlighting key grammars essential for interpreting OBI sentences. Based on this, we build an instruction-tuning corpus with diverse step-wise reasoning styles as the intuitive basis for improving MLLMs' interpretation performance. Importantly, we propose OBIVR, a multi-stage training framework that models expert-style OBI interpretation by progressively attending to and rearranging OBI context regions. Extensive experiments demonstrate that our framework significantly outperforms cutting-edge MLLMs, achieving nearly doubled performance gain across multiple OBI tasks. These results validate the potential of OBI-GCoT and OBIVR in facilitating the development of trustworthy AI-assisted OBI interpretation systems. Dataset and code will be available at this https URL.

---


### 117. [From Exploits to Guidelines: What LLMs Can and Cannot Automate in IoT Threat Intelligence](https://arxiv.org/abs/2612.07019)

**<font color=#1a73e8>作者：</font>** Philipp Normann, Carlotta Tagliaro, Martina Lindorfer 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> IoT security guidelines aim to prevent exploitable vulnerabilities, and the EU Cyber Resilience Act will require products to reach the market without known exploitable vulnerabilities. To our knowledge, no study has compared such guidance with vulnerabilities known to have been exploited in practice. We do so using the US CISA's KEV catalog and documented IoT attacks, and test what language models can and cannot automate. Our language-model pipeline identifies flaw weaknesses from vulnerability reports and analyzes 24,698 recommendations from 180 IoT security guidelines, seven times as many guidelines as a prior manual study, for a few dollars. Against human labels, it matches the exact CWE for 33 of 40 test flaws, versus 25 for KEV's first-listed CWE, extracts all 78 provisions of ETSI EN 303 645, and keeps an applicable provision in its retrieval pool for 55 of 56 rated flaws. Injection and memory-safety flaws account for 130 of 204 KEV-listed IoT vulnerabilities, while weak or default credentials start 7 of 15 additional incident causes outside KEV. Whether guidance specifically prevents a flaw, however, remains a human judgment that divides even the authors, who confirm the model's specific picks for 35 and 23 of 40 flaws. In a separate sample, 36 of 80 recommendations name no weakness. Rated by hand, EN 303 645 has an applicable provision for 57 of 58 exploited device flaws. For phone-platform and chip flaws, it has one for only 11 of 32, and none that addresses the flaw specifically.

---


### 118. [Assess, Then Answer: Limiting Over-Refusal in Multilingual Safety Self-Distillation](https://arxiv.org/abs/2612.07023)

**<font color=#1a73e8>作者：</font>** Maxim Iziumov, Rinat Mullakhmetov, Valentin Malykh 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Despite substantial progress in safety alignment, the safety behaviour of language models remains strongly language-dependent. Given the scarcity of safety supervision in many languages, we study how to transfer safety behaviour from English while limiting over-refusal. In our main experiments, standard multilingual self-distillation reduces harmful compliance but increases refusals of benign requests. We introduce Assess-Then-Answer (ATA), which separates safety assessment from response generation. A frozen model assesses each request with access to its English translation and produces guidance on whether to answer and what a safe response can include. The same model uses this guidance to score student-generated responses during distillation. The student receives only the target-language request. Across four evaluation languages, ATA reduces full refusals of benign requests relative to standard self-distillation on all three backbones, with varying effects on attack success. On Qwen3.5 and Ministral, ATA also achieves lower attack success and over-refusal rates and higher MMMLU accuracy than translated SFT and DPO. In a separate setting with six Indic languages, ATA lowers attack success relative to standard self-distillation on two of the three backbones. Ablations on Ministral show that the two-stage teacher with full guidance lowers attack success relative to both single-stage and decision-only variants, with higher over-refusal.

---


### 119. [Learning Token-Population Geometry for Sparse Mixture-of-Experts](https://arxiv.org/abs/2612.07026)

**<font color=#1a73e8>作者：</font>** Yiyang Guo, Rui-Jie Zhu, Jing Qiao 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Routing in sparse mixture-of-experts models governs both token-level computation and each expert's training population. Load balancing regulates expert traffic, not how assigned representations are organized in hidden space. Measurements of assigned inputs in DeepSeek-V4-Flash and MiniMax-M2.7 show separated mean directions and local groupings, motivating historical population geometry as a training reference. We introduce the Geometry-Guided Learnable Router (GGLR), which maintains exponential moving average (EMA) population means to center and scale the selector inputs in population-relative coordinates and uses target-direction changes to guide router updates, while selection-only biases separately regulate utilization. We analyze how these coordinates transform pairwise logits and show that under stationary zero-mean, temporally uncorrelated observation noise of constant variance, steady-state EMA reduces the mean-estimation error relative to a single nonempty interval while leaving within-population variation unchanged. In a single matched comparison of 1.79-billion-parameter models trained on Nemotron-CC-v2, GGLR achieves the lowest validation loss and global load imbalance across eight routing methods, cutting global maximal violation by 23.1% relative to gain-normalized loss-free balancing while lowering perplexity. Across the five core methods evaluated for geometry, GGLR yields the largest mean-direction separation and, among the four with learned selectors, the lowest router-row overlap. A matched-scaling control that keeps task-displacement scaling fixed while removing the target-direction increment on executed steps supports the geometric update's contribution to lower loss and global imbalance.

---


### 120. [Right Answer, Wrong Chain: Aligning Scientific Inference in Document Visual Question Answering](https://arxiv.org/abs/2612.07027)

**<font color=#1a73e8>作者：</font>** Seunghwan Bang, Jisu Shin, Taewon Yun 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Reliable answers about a scientific paper rest on a scientific inference chain, in which a model observes the right regions, reasons over what they show, and concludes. Yet region-level evidence and free-form reasoning over dense pages are hard to verify, so models for scientific document visual question answering (DocVQA) are optimized for the answer alone and often reach the right answer through a wrong chain. We propose SciGround, which aligns training with this chain by making it verifiable, learnable, and credited in its order. Verifiable chain supervision pairs each question with evidence regions, a region-linked rubric, and a reference answer, so every component of a sampled response can be checked on its own. An observation-gated reward credits reasoning and conclusion only when the cited regions are correct. Because such a reward is rarely earned at first, hinted rollout injection lets the policy regenerate a response under a hint that reveals only where to look, and per-component constraints keep each component from regressing. On three scientific DocVQA benchmarks, SciGround achieves 47.5% chain accuracy on average with a compact 9B open-source backbone, outperforming the best proprietary model, GPT-6.1 Terra, at 42.1%.

---


### 121. [Where Sight Ends, Silence Begins: CLEG, an Evidence-Sufficiency Discriminator for Vision-Language Models](https://arxiv.org/abs/2612.07039)

**<font color=#1a73e8>作者：</font>** Yuxuan Hu, Haojian Liang, Hao Wang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Spatial reasoning in vision-language models (VLMs) presupposes complete local visual observations. In high-stakes observation scenarios, exemplified by disaster-response remote sensing, clouds, smoke, or shadows frequently cause severe local occlusions that deprive the model of reasoning evidence, making unsupported guesses particularly dangerous. We propose CLEG (Claim-Level Evidence Gating), which uses ClaimZoom for aperture-aligned local views and Aperture-Conditioned Witness Statistics (ACWS) to aggregate multi-ring visibility, occlusion, geometric coverage, and context-residual cues, then places a one-way safety gate behind a frozen answerer to retain YES/NO only when evidence suffices and downgrade unsupported guesses to UNKNOWN. Through teacher-student distillation, we further compress this capability, originally reliant on pre-event imagery and prior maps, into CLEG-Student, a post-event-only module enabling zero-overhead plug-and-play deployment. On SpaceNet-8 Germany, CLEG retains 99.13% of clear samples while suppressing evidence-deficient submissions to 3.95%. On xBD-SoCal at 80.00% coverage, CLEG cuts answered error rate from 7.74% to 4.39% over answer-confidence baselines and boosts answered balanced accuracy (BAcc) to 95.75% (95.24% with CLEG-Student), transferring zero-shot across unseen disasters and VLM backbones. By empowering VLMs to "acknowledge ignorance rather than fabricate answers" under insufficient evidence, our framework establishes a reliable foundation poised to benefit diverse downstream tasks across remote sensing and general computer vision.

---


### 122. [TraceDx: Criticality-Weighted Atomic Facts as a Training Signal for Sequential Clinical Diagnosis](https://arxiv.org/abs/2612.07046)

**<font color=#1a73e8>作者：</font>** Jiayi Li, Sunny Chung, Don Chamil Codipilly 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In clinical decision-making, success depends on taking the right action to obtain the evidence that matters. One targeted clinical workup can identify a diagnosis that a battery of nonspecific tests missed. Large language models have shown considerable promise in clinical diagnosis, but most current approaches assume that all relevant patient information is available upfront, which does not reflect how diagnostic evidence is gathered in practice. Even when models gather evidence iteratively, challenges arise in determining which action to take, as they receive no feedback on which findings are diagnostically decisive. To solve this problem, we introduce TraceDx, a reinforcement learning framework for sequential clinical diagnosis. TraceDx is built on the idea that unstructured clinical records can be decomposed into atomic clinical findings, each scored by its diagnostic value. This signal rewards agents for discovering decisive evidence in addition to reaching the correct diagnosis. Consistent with this design, a case-level analysis shows that recovery of critical evidence is the only statistically significant predictor of diagnostic success. Direct case comparisons further show that TraceDx uncovers more diagnostically important evidence, and uses it to resolve the key diagnostic uncertainty. TraceDx-trained open-weight models outperform multiple frontier baselines on both MIMIC-CDM and a rare gastrointestinal disease dataset.

---


### 123. [Whispers of the One Ring: Backdooring LLMs through Hidden Token Distributions](https://arxiv.org/abs/2612.07057)

**<font color=#1a73e8>作者：</font>** Chen Chen, Jiaxin Gao, Yuxuan Huang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) are increasingly distributed through public model repositories and external fine-tuning services, introducing substantial security risks from backdoor attacks. Existing backdoor attacks commonly rely on static lexical triggers or dynamic linguistic patterns, which remain susceptible to surface- or feature-level detection and have limited cross-domain applicability. In this paper, we propose WHISPER, the first LLM backdoor attack framework to leverage hidden token-distribution patterns as activation triggers, offering a stealthy alternative to conventional lexical and linguistic triggers. Specifically, WHISPER constructs optimized private vocabulary subsets to establish learnable distributional signals while preserving linguistic quality. We further develop a dual-model trigger encoder that combines semantic transformation and reconstruction with constrained decoding to generate poisoned samples that closely resemble clean data. These samples are subsequently used to establish associations between hidden distributional triggers and attacker-specified outputs in victim LLMs. Extensive experiments across multiple LLMs and diverse classification and generation tasks demonstrate that WHISPER achieves attack success rates of up to 100% while maintaining clean-task performance and general capabilities comparable to those of clean models. Moreover, WHISPER exhibits superior stealthiness over existing attacks, making poisoned samples difficult to distinguish from benign inputs in both linguistic characteristics and hidden representations. WHISPER also demonstrates strong resistance to 6 representative backdoor detection and model purification methods, highlighting the effectiveness and stealthiness of hidden distributional triggers. We will open-source our code upon acceptance.

---


### 124. [Reason Slowly, Drive Fast: Distilling Explicit Reasoning into Latent Tokens for End-to-End Driving](https://arxiv.org/abs/2612.07060)

**<font color=#1a73e8>作者：</font>** Yifeng Xiong, Chenxi Lin, Feng Qiao 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reasoning can improve end-to-end driving in rare and ambiguous scenarios, but placing explicit reasoning on the inference path introduces sequential computation that is undesirable for latency-sensitive deployment. We present RIDE (Reasoning Internalization through Distillation for Efficient Driving), a framework that internalizes explicit reasoning into latent decision tokens, preserving its benefits for planning without generating reasoning traces at inference. RIDE employs two structurally identical VLM paths that differ in their access to reasoning. The slow path processes driving context together with verified reasoning text, compressing this information into latent decision tokens that serve as the semantic interface to the lightweight downstream modules. We then freeze the slow path and initialize the fast path from its weights. Through self-distillation, the fast path learns to match the slow path's latent decision tokens using driving inputs alone. At inference, the fast path requires only one serial VLM backbone pass, while lightweight downstream modules reuse the latent state for trajectory generation. On WOD-E2E, our 2B model achieves a test Rater Feedback Score of 8.0163, placing it among the strongest reported methods while maintaining substantially lower inference latency. Controlled analyses further show that explicit reasoning improves planning and the effectiveness of reasoning internalization. These results suggest that explicit reasoning need not remain on the inference path to benefit long-tail driving.

---


### 125. [PaRe: Pareto Frontier Snapshot-Based Resampling for Efficient Agent RL](https://arxiv.org/abs/2612.07066)

**<font color=#1a73e8>作者：</font>** Xi Chen, Shuai Yang, Renxi Liu 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Agent reinforcement learning (RL) for long horizon, multi-turn tool-using agents incurs substantial inference and tool-execution costs. However, not all intermediate steps are equally consequential to the quality of the final trajectory. Uniformly allocating rollout computation across entire trajectories can therefore spend substantial resources on steps that provide limited opportunities for improving agent capabilities. We present PaRe, a criterion entropy-weighted snapshot resampling method that identifies frontier states near the model's capability boundary and directs further reasoning and training toward them. PaRe identifies promising resampling points using entropy weighted criterion residuals and resumes exploration from the selected workspace snapshots. Experiments on ClawGym with the Qwen3-4B agent demonstrate that PaRe achieves higher Average@3 and Best-of-3 scores than GRPO after 100 training steps. Relative to GRPO, PaRe reduces wall-clock time by 8.3% and training tokens by 12.5%.

---


### 126. [RACR: Risk-Aware Critique and Revision of Soft Labels for Dynamic Facial Expression Recognition](https://arxiv.org/abs/2612.07072)

**<font color=#1a73e8>作者：</font>** Bo Jiang, Quan Yuan, Wanru Song 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Dynamic Facial Expression Recognition (DFER) is inherently challenged by ambiguous facial expressions, for which conventional hard labels fail to capture the underlying emotional uncertainty. Soft labels provide a more expressive representation of such ambiguity, yet their manual annotation is costly, while fully automated annotation with Multi-modal Large Language Models (MLLMs) may compromise label reliability. To address these challenges, we propose RACR, a Risk-Aware Critique and Revision framework for generating reliable soft labels in DFER. RACR first employs an MLLM annotator to generate initial emotion distributions, followed by two independent MLLM critics that assess annotation risks from complementary perspectives of hard-label correctness and soft-label distribution quality. Based on the estimated risks, potentially unreliable samples are prioritized for human review and revision under a limited annotation budget. Extensive experiments on DFEW, FERV39K, and MAFW systematically compare single-critic and multiple-critic strategies, as well as the effectiveness of hard-label and soft-label risks in identifying annotation errors. The results reveal that hard-label risk generally provides a more effective signal for guiding soft-label revision. Our study provides a practical framework for improving the reliability of soft-label annotations in DFER with limited human effort, offering a potential approach to exploring the effectiveness of human-machine collaborative annotation in DFER. We will publicly release the resulting annotations to facilitate future research on soft-label-based DFER

---


### 127. [Accept, Repair, or Restart: Step-Level Risk-Aware SLM-LLM Collaboration](https://arxiv.org/abs/2612.07094)

**<font color=#1a73e8>作者：</font>** Hongyi Yang, Ke Ma, Yanshan Li 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large language model (LLM)-small language model (SLM) collaboration offers an effective way to balance reasoning quality and computational efficiency by selectively invoking stronger models. However, existing methods typically determine collaboration through response-level confidence or fixed escalation rules, overlooking step-level failures in reasoning trajectories and the need for adaptive interventions tailored to different failure patterns. To address these problems, we propose step-level Risk-Aware Dynamic Action Allocation (RADA), a framework that formulates SLM-LLM collaboration as a risk-aware multi-action decision problem. RADA jointly models global response reliability and step-level reasoning risk to determine when LLM intervention is needed, adapts the intervention criterion using calibrated quality estimates of previously selected actions, and selects the intervention scope between local revision and full regeneration based on the identified failure pattern. Across mathematical and general reasoning benchmarks and multiple SLM-LLM pairs, RADA achieves the highest average accuracy among the evaluated collaboration methods. It improves average mathematical reasoning accuracy by up to 4.33 percentage points over the best-performing baseline while maintaining a favorable accuracy-computation trade-off.

---


### 128. [UrbanAgentBench : Evaluating Multimodal Agents for Real-world Urban Task Solving in Fragmented Spatial Environments](https://arxiv.org/abs/2612.07105)

**<font color=#1a73e8>作者：</font>** Tien Anh Nguyen, Mohammed Eunus Ali, Muhammad Aamir Cheema 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Urban environments require AI agents to reason over fragmented, multimodal information sources, including maps, web data, and visual observations, under partial observability. However, existing benchmarks evaluate urban reasoning in a passive setting, where all relevant information is pre-assembled into static prompts. This masks a key limitation: real-world deployment demands active information seeking, multi-step tool use, and interactive clarification. We introduce UrbanAgentBench, a novel interactive benchmark for evaluating agentic reasoning in urban environments. UrbanAgentBench embeds models in a simulated multimodal ecosystem where they must iteratively retrieve missing information, engage in multi-turn clarification, and construct cross-domain API tool chains to achieve verifiable spatial goals. The benchmark consists of 242 verified long-horizon scenarios across Urban-Map-Web and Urban-Satellite, constructed via a hybrid pipeline combining expert annotation, LLM-driven synthesis, and multi-stage verification to ensure spatial validity and execution feasibility. Evaluating eight state-of-the-art LLMs and VLMs reveals a significant gap between reasoning and agency. In Urban-Map-Web tasks, performance degrades from moderate component accuracy to 50% end-to-end success due to compounding errors. In Urban-Satellite tasks, models frequently fail at perceptual grounding despite correct tool usage, resulting in only 35% success. UrbanAgentBench reveals systematic failures in interactive spatial reasoning for agentic urban AI.

---


### 129. [Critical Batch Size for LLM Policy Optimization](https://arxiv.org/abs/2612.07110)

**<font color=#1a73e8>作者：</font>** Rachit Bansal, Clara Mohri, Natalie Abreu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Policy optimization has become the dominant post-training technique for large language models, but it is computationally expensive. In pretraining, the critical batch size (CBS) characterizes the limit of efficient batch scaling: below this scale, increasing the batch size yields approximately proportional reductions in the training steps needed to reach a target performance. However, CBS remains poorly understood in LLM policy optimization, where batch size depends on both the number of prompts and the number of generations per prompt, and the objective changes with the policy. We provide theoretical and empirical insights into the CBS for LLM policy optimization, specifically for on-policy GRPO. Our theoretical framework decomposes gradient noise into between-prompt and within-prompt components, suggesting that increasing the number of prompts reduces both sources of noise, whereas increasing the number of generations per prompt reduces only the latter. Empirically, we find that, as in pretraining, the number of training steps needed to reach a target performance scales approximately inversely with batch size below the CBS. Scaling prompts sustains this relationship to substantially larger batch sizes than scaling generations per prompt. We further characterize learning-rate scaling, how CBS evolves over training, the effects of advantage estimation noise and KL regularization.

---


### 130. [Capable but Unreliable: Automated Scientific Peer Review with Consumer-Size LLMs](https://arxiv.org/abs/2612.07120)

**<font color=#1a73e8>作者：</font>** David Exler, Martin Krüger, Markus Reischl  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> With the rising prevalence of Large Language Models (LLMs), their potential to support researchers in scientific writing is becoming more evident. Recent research has brought forth various scientific assistant models. These models raise the question of whether human input remains essential to the peer review or whether LLMs are a suitable substitute. As data privacy concerns drive researchers toward locally deployed models, investigating smaller models' capabilities, reliability, and systematic failures is necessary. Thus, we present the "Review Rewrite Loop" (R2L), a pipeline to iteratively refine scientific texts, simulating the peer review, without any human input. We apply the R2L to human-written articles and analyze the generated texts regarding quality, similarity, and failures. The rewritten articles drift away from the original submission but do not converge toward each other. Although quality does not improve reliably, the models display the capability to do so, with at least one rewritten article scoring higher than the human baseline for every article. Meanwhile, we identify multiple recurring failure modes, including premature termination, generating a review rather than an article, endless repetition, manipulative statements, and degeneration into incoherent output. We conclude that consumer-size LLMs are not sufficiently reliable to replace human input to the peer review and that miniaturization efforts need to be continued for LLMs independent of external servers to fulfill their potential as valuable tools for researchers.

---


### 131. [ReMind: Selective Memory Access for Streaming Video Understanding](https://arxiv.org/abs/2612.07124)

**<font color=#1a73e8>作者：</font>** Yi Lu, Yutong Feng, Tong Bu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Streaming video understanding requires vision-language models (VLMs) to interpret continuous video streams in real time, answering queries about both the current scene and past events. Existing methods focus on retaining richer historical memory, but unconditionally feeding it to VLM context causes two forms of interference: unnecessary history degrades real-time perception when recent frames already suffice, and irrelevant content amongst retrieved frames obscures key evidence when past recall is needed. Inspired by selective attention and working memory mechanisms in human cognition, we propose ReMind, a selective memory access framework that decides whether history is needed and which recalled observations to use. When recent observations suffice, ReMind answers directly; otherwise, it retrieves candidates from multimodal episodic memory, selects query-relevant historical frames, and assembles them with event captions and intact recent observations into a compact working memory for answering. As a prototype to validate this workflow, the base ReMind uses a single frozen VLM to execute all stages in a generative manner. To accelerate query routing and evidence selection, ReMind-J introduces Jev for direct routing and parallel frame selection. Experiments on OVO-Bench and StreamingBench across three VLM backbones demonstrate enhanced real-time perception and historical tracing capability, with ablations confirming the benefits of both adaptive routing and post-retrieval selection. On OVO-Bench with Qwen3-VL-8B, ReMind-J achieves an approximately $4\times$ speedup over generative ReMind with comparable accuracy, while its fine-tuned variant, ReMind-JS, reaches 78.50% Overall accuracy at lower mean answer latency than the baseline.

---


### 132. [A natural language interface for urban 3DGS scene representations using large language models](https://arxiv.org/abs/2612.07126)

**<font color=#1a73e8>作者：</font>** Benjamin Kahl, Marcus Hebel, Michael Arens  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> While 3D Gaussian Splatting (3DGS) has significantly advanced 3D urban reconstruction, raw splat representations lack object-level semantic awareness. This paper presents a model-agnostic natural language interface that enables intuitive, conversational interaction with urban 3DGS environments through Large Language Model (LLM) agents. The proposed pipeline decomposes urban scenes into discrete entities via top-down segmentation and annotates each entity with vision-language descriptions and vector embeddings for semantic search. Our agent uses a provider-agnostic backend capable of running entirely offline on consumer-grade hardware, relying on a text-only dynamic view context to maintain a manageable LLM context window. The system supports real-time per-entity modifications, including visibility toggling and color adjustments, while preserving high frame rates. We demonstrate the system's capabilities across four diverse urban scenes, highlighting its potential for enhancing situational awareness and decision-making in complex 3D environments.

---


### 133. [Multimodal Temporal Alignment for Video In-Context Learning](https://arxiv.org/abs/2612.07131)

**<font color=#1a73e8>作者：</font>** Yuan Sheng, Huixia Ben, Shuo Wang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video in-context learning (ICL) enables training-free adaptation of frozen Video-LLMs, but its performance heavily depends on selecting informative demonstrations under a limited context budget. Existing methods typically rely on fixed multimodal fusion and global video similarity, failing to account for query-dependent modality reliability and fine-grained temporal alignment of localized events. We propose MTA (Multimodal Temporal Alignment), a two-stage demonstration selection framework for video ICL. The coarse stage adaptively combines text and global video similarities using the entropy of text similarity distributions to estimate language discriminativeness. The fine stage reranks candidates with segment-level sparse matching and drop-tolerant temporal alignment, capturing both localized evidence and event order. The selected demonstrations are then used for a single generation with a frozen Video-LLM, without iterative prompting. Experiments on seven diverse video benchmarks spanning specialized domains and task regimes demonstrate the effectiveness and generality of our approach, improving accuracy by up to 21% over the zero-shot baseline.

---


### 134. [CompactSkills: From Textual Skills to Latent Steering for LLM Agents](https://arxiv.org/abs/2612.07134)

**<font color=#1a73e8>作者：</font>** Weixuan Wang, Minghao Wu, Wei Wu  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Natural language skills provide reusable procedural knowledge for large language model (LLM) agents that interact with external environments, but keeping full skill descriptions in the input context significantly increases processing costs across turns. Reducing this overhead requires compact representations that preserve procedural knowledge efficiently and guide the agent's behavior effectively. In this work, we introduce CompactSkills, which combines skill compression with activation steering through a shared Skill Compressor and Skill Infusers. The compressor maps skill token representations into a fixed number of continuous vectors, and the infusers retrieve steering updates through cross attention using the current hidden states. We jointly train these modules to match responses from the same frozen LLM with full skill text, then precompute and reuse compact skills across queries and interaction steps without skill text in the input context. Across six benchmarks and three LLM backbones, CompactSkills improves average accuracy over the baseline without skills and the evaluated skill compression and internalization methods. Using 32 vectors per skill yields about $50\times$ compression in skill length on average and significantly reduces total token consumption and time to first token relative to full skill text, at the cost of slightly lower average accuracy across the three main backbones. CompactSkills offers a path toward more efficient and scalable LLM agents by making procedural knowledge reusable across tasks without repeatedly processing full skill descriptions.

---


### 135. [SHARP: A Self-Improving Hyperspectral Agent for Restoration and Planning](https://arxiv.org/abs/2612.07138)

**<font color=#1a73e8>作者：</font>** Zhehui Wu, Yong Chen, He Huang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Hyperspectral images (HSIs) often suffer from diverse composite degradations during acquisition, which challenge restoration methods with fixed capabilities. Cascaded task-specific models accumulate errors, while all-in-one models suffer from interference among degradations in shared parameters. In this work, we propose SHARP, a self-improving HSI restoration agent that grows by filling its measured capability gaps. By evaluating the spatial and spectral quality of its restoration tools, SHARP locates coverage gaps where its tools perform worst and decision gaps where it overlooks suitable tools. For coverage gaps, a coding agent constructs base tools, spatial-spectral coordinators that fuse tool outputs across locations and bands, and adapters that make tool chains compatible. SHARP records new tools once they pass staged admission. To use these tools under user requirements such as spectral fidelity and efficiency, we build a shared decision model that performs pre-execution planning and post-execution assessment without clean references. The model is retrained when selection regret reveals a decision gap. Experiments on natural and remote sensing HSIs show that SHARP outperforms state-of-the-art all-in-one models and restoration agents, while demonstrating generalization and real-world applicability. Code is available at this https URL.

---


### 136. [GaNsZO: Gauss-Newton Step-sized Zeroth-Order Optimization for Memory-Efficient LLM Fine-Tuning](https://arxiv.org/abs/2612.07143)

**<font color=#1a73e8>作者：</font>** Xuanlin Yang, Zhoutong Wu, Pengyun Yue 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Fine-tuning large language models at scale is increasingly constrained by the memory cost of backpropagation. Zeroth-order (ZO) optimizers (e.g., MeZO) alleviate this bottleneck by relying solely on forward passes, but they often suffer from slow convergence. Recent works such as HiZOO utilize diagonal Hessian estimators as preconditioner for acceleration, yet this incurs additional memory costs comparable to training parameters. Moreover, the noisy diagonal Hessian estimates often lead to training instabilities. In this work, we introduce the \textbf{Ga}uss-\textbf{N}ewton \textbf{s}tepsized \textbf{Z}eroth-\textbf{O}rder (GaNsZO) algorithm, a \emph{memory- and computation-efficient} ZO optimizer. GaNsZO estimates the directional second derivative along the descent direction and uses it as a stepsize scaling factor, reducing memory overhead while improving robustness. To estimate efficiently, GaNsZO exploits the model's composite structure and computes Gauss-Newton quadratic form along that direction, saving one forward pass compared to standard central-difference schemes. Empirically, on OPT and Llama models, GaNsZO consistently outperforms HiZOO in terms of accuracy and training stability. In certain tasks (e.g., SST-2), GaNsZO approaches the performance of first-order fine-tuning. In terms of efficiency, GaNsZO reduces memory consumption by up to 43\% compared to HiZOO, while requiring significantly fewer forward passes to reach comparable loss, leading to up to $6\times$ end-to-end speedup in selected settings. Finally, we show that GaNsZO combines naturally with PEFT and recent ZO techniques (e.g., LOZO) and produces further improvements.

---


### 137. [MedKAD: Knowledge-Aligned On-Policy Distillation for Medical Visual Question Answering](https://arxiv.org/abs/2612.07145)

**<font color=#1a73e8>作者：</font>** Yunhang Qian, Bo Yin, Huang Fengrui 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> On-policy distillation (OPD) transfers model capabilities through token-level teacher supervision on student-generated responses. In medical visual question answering, however, providing the teacher with a ground-truth answer does not guarantee a correct medical explanation, and medically flawed reasoning may still be passed to the student through distillation. We refer to this problem as the "medical grounding gap in distillation". To address it, we supplement an answer-conditioned teacher with question-relevant medical knowledge and analyze its effect on teacher predictions. We find that medical knowledge affects teacher predictions disproportionately at a subset of positions, but substantial prediction changes need not provide a useful learning direction. Positions with high medical-knowledge alignment carry more consequential distillation signals than positions with large prediction shifts. Building on this finding, we propose MedKAD, which uses positive alignment between knowledge-induced prediction shifts and the student's learning direction to identify knowledge support consistent with the student's learning objective. MedKAD assigns additional distillation weight to these positions while retaining uniform supervision across all positions. Experiments on OmniMedVQA across eight imaging modalities, five question types, and three Qwen3-VL teacher-student configurations show that MedKAD consistently outperforms standard OPD. The mean accuracy across eight modalities improves by more than 10 percentage points in each configuration, demonstrating broad applicability and consistent performance advantages across medical tasks and model scales. Our code and data are available at this https URL.

---


### 138. [FinJev: A System One Model for Multi-Task Financial Risk Scoring](https://arxiv.org/abs/2612.07148)

**<font color=#1a73e8>作者：</font>** Yaodong Yang, Hongyao Tang, Yi Ma 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Large language models offer an effective way to assess financial cases in context by combining world knowledge with customer profiles and activity records. One promising application is financial risk scoring to assist analysts' review. For example, when analysts can examine only a fraction of financial cases, risk scores help determine which cases to review first. However, financial risk assessment still lacks domain-specific decision models that reliably generalize across different tasks and accurately estimate event probabilities. To close this gap, we present FinJev, a System One language decision model that returns event probabilities as risk scores. First, we construct JevFinBench, a unified benchmark with 39,914 test cases across 31 financial risk tasks, covering binary and ordered outcomes in a common case-and-question format. Second, we jointly fine-tune Clef-Flash (9B) across these tasks using tailored losses of event probabilities and distributions over ordered risk levels. Impressively, FinJev improves macro ROC-AUC from 0.6449 to 0.7805 and macro recall at a 10% review budget from 22.5% to 38.5% relative to Clef-Flash, the second-best decision model baseline. It also exceeds task-specific XGBoost by 2.98 percentage points in macro ROC-AUC. Moreover, the recall gains extend to two additional held-out tasks. Together, these results demonstrate that FinJev provides a System One model for financial risk scoring.

---


### 139. [Twinkle: A Composable Training-as-a-Service Infrastructure for Multi-Tenant Post-Training](https://arxiv.org/abs/2612.07153)

**<font color=#1a73e8>作者：</font>** Yuze Zhao, Peixiang Tan, Yunlin Mao 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Post-training workflows such as SFT, DPO, and GRPO differ in control flow as well as in loss, yet existing systems fix this control flow inside trainers, and each parameter-efficient task usually receives its own deployment of the base model. We present Twinkle, a Training-as-a-Service infrastructure for multi-tenant LLM post-training on NVIDIA GPUs and Huawei Ascend NPUs. Twinkle treats training operations rather than training loops as the unit of execution, so each algorithm is a client program over the same operations. It represents each tenant's adapter and training state as a logical resource over a shared, resident base model. Three tenants sharing a 284B-parameter model on 32 NPUs use 65.9% less device memory, with a 4.9% increase in update time, and a client-driven GRPO loop learns on par with veRL. Twinkle is the core training infrastructure at China Merchants Bank and backs a training service, where LoRA training of a 27B model costs the platform about USD 2.8 per million tokens, against the USD 4.10 that Tinker charges. Code is available at this https URL.

---


### 140. [AgentEOS-Bench: Benchmarking LLM Agents for Multi-Satellite Earth Observation Scheduling](https://arxiv.org/abs/2612.07180)

**<font color=#1a73e8>作者：</font>** Yu Yan, Ran Sun, Chengxi Zhang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> The multi-satellite Earth observation scheduling problem (MSEOSP) requires maximizing observation reward under coupled time-window, attitude slewing, and dynamic resource constraints. However, traditional solvers need manual tuning, while direct prompting, function-level evolution, and preset pipelines limit how large language models (LLMs) design solvers. To address these issues, we introduce AgentEOS-Bench, a benchmark for evaluating LLM agents on multi-satellite scheduling. AgentEOS-Bench provides a realistic scheduling model and multi-scale datasets with synthetic instances. Its evaluator returns detailed feedback, including objective scores, specific constraint violations, runtimes, and error messages. For fair comparison, the benchmark supports two modes: function-level generation and solver-level development from scratch. Using AgentEOS-Bench, we evaluate metaheuristics, deep reinforcement learning (DRL), evolutionary frameworks, and LLM agents. Without external optimization libraries, LLM agents build complete solvers from scratch using one to four formal evaluations. These solvers adapt to problem scale by combining greedy construction, dynamic programming, and local search. Our best agent achieves the highest mean reward across all six scales on development and unseen instances. Its frozen solvers also transfer well to larger scales without extra development. Compared with evolutionary baselines, it cuts formal evaluations by over tenfold and averages 0.54 hours per scale. Our code is available at this https URL.

---


### 141. [Learning to Compose Visual Capabilities through Reinforcement Learning](https://arxiv.org/abs/2612.07193)

**<font color=#1a73e8>作者：</font>** Xuan-Zheng Lin, An Li, Bo Ye 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multimodal large language models (MLLMs) have shown impressive performance on individual visual tasks but struggle to generalize when reasoning requires combining heterogeneous capabilities. In this paper, we investigate whether reinforcement learning with verifiable rewards can improve compositional generalization by training MLLMs on visual task sequences in which later subtasks depend on earlier answers. We introduce ComposeVQA, a data curation method that links heterogeneous visual tasks by mapping each intermediate answer to a numerical parameter required by the next subtask. Ground-truth answers for every subtask make both intermediate and final predictions verifiable. Building upon ComposeVQA, we further propose ComposeRL, which verifies intermediate predictions against these answers and combines the resulting auxiliary rewards with final-answer rewards. The auxiliary rewards provide partial credit for correct intermediate answers even when the final prediction is wrong, without requiring additional reward annotations. Experiments show that ComposeRL achieves stronger compositional generalization on depth-3 and depth-4 tasks and better out-of-distribution performance than conventional multitask training baselines. The dataset and implementation code will be available upon acceptance.

---


### 142. [Extinguishing the Sparks of Weight-Space Programming: What Frontier LLMs Actually Do When They Read and Edit Neural Network Weights](https://arxiv.org/abs/2612.07194)

**<font color=#1a73e8>作者：</font>** Laven Srivastava, Harsh Nandwani  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We study when frontier language models can infer network behavior from weights and improve networks through direct weight edits. We evaluate GPT-6 Astra, Claude Fable 5.1, and Kimi K3.1 Pro using controlled modifications of released networks and a suite of identification, construction, and repair tasks. Three policies that retain a released Pong network's input layer but are retrained for different objectives are identified as Pong by all three editors. Two generators that retain a circle model's input and output layers but generate square and triangle images are also misidentified. These interventions show that recognizable weight patterns can support confident answers that fail to track changed behavior. On small networks, the editors perform successful construction and repair, with outcomes varying by reasoning budget and task. On our planted-fault repair task, GPT-6 Astra succeeds in 3 of 12 cases from weights alone and 9 of 12 with 64 labelled examples. On early-stopped ResNets, direct edits under restricted access to data and model evaluations generally fail to improve accuracy. Separately, our review of the published Qwen intervention identifies activation-guided directional ablation with iterative evaluation; we do not independently reproduce that experiment. Together, the results establish concrete failures of behavioral inference and limits of direct editing under the tested conditions. They motivate counterfactual controls and comparisons with matched information access before inferring reliable general understanding of weights or broad model-improvement capability.

---


### 143. [M$^3$-Bench: Can Vision-Language Models Read Assembly Manuals Like Humans?](https://arxiv.org/abs/2612.07229)

**<font color=#1a73e8>作者：</font>** Qi Zheng, Chaoran Zhang, Xingran Sun 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reading an assembly manual is a distinctly human skill, along a cognitive progression from perception to comparison to reasoning. It demands integrating what each part is (semantic), where it goes (spatial), and in what order the steps proceed (temporal) to understand the entire assembly process. Beyond its difficulty, reading a manual matters because it connects what a model sees to what will be built in the physical world, making manual reading a natural step toward Physical AI. It is a novel challenge for MLLMs to read manuals like humans. Thus, we introduce M$^3$-Bench, a Multimodal benchmark of 23,422 Multi-image QA pairs drawn from 65 real-world assembly Manuals across IKEA, LEGO, and Industrial domains. Every question is labeled along a taxonomy that pairs three dimensions (semantic, spatial, temporal) with three cognitive levels (perception, comparison, reasoning), spanning 73 fine-grained sub-tasks. It further adds 5,081 unanswerable questions and 722 multi-turn sessions. Evaluating 33 MLLMs, we find even the best, GPT-5, reaches only 70.0% overall and 41.9% at the Reasoning level, while the strongest open-source model attains only 48.7% overall. Together with further experiments, these results show that reading manuals remains far from solved for current MLLMs, and we hope M$^3$-Bench serves as a rigorous testbed for progress.

---


### 144. [GraphGram: Compressing LLM Input Embeddings with Shared Spelling Graphs](https://arxiv.org/abs/2612.07240)

**<font color=#1a73e8>作者：</font>** Chenyang Zhao  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> A pretrained language model stores a separate input vector for each token, including tokens that share much of their spelling. We present GraphGram, which reconstructs selected input rows from exact token spellings while keeping the tokenizer and decoder fixed. When two token spellings share a constituent built from the same ordered parts, their graphs reuse its hidden representation. On Qwen3.8-27B, the selected dense ASCII/Latin rows occupy 35.5 times as many bytes as the complete GraphGram export when a graph isomorphism network composes the byte-pair encoding graph. With this replacement, mean perplexity on held-out WikiText-103 rises by 7.0% over the unchanged model across 5 independently trained fits. CARVQ, which uses residual quantization and a learned correction, achieves higher mean row cosine similarity than GraphGram on the same rows. The ranking reverses on held-out text: the frozen decoder has higher mean perplexity with CARVQ (11.58) than with GraphGram (10.96).

---


### 145. [AraCuisine: Culturally Grounded Instruction-Tuning and Benchmarking for Arabic Culinary Reasoning](https://arxiv.org/abs/2612.07244)

**<font color=#1a73e8>作者：</font>** Abed Alhakim Freihat, Younes Samih, Sarfraz Ahmad 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> An Arabic recipe can tell us more than how to cook a dish. Its name, ingredients, and preparation steps can offer clues to where it comes from and whether it meets dietary or religious requirements. Yet, few resources are available for training and evaluating models to understand cuisine. To bridge this gap, we introduce AraCuisine, which consists of an instruction-fine-tuning corpus (AraCuisine-IFT) and a benchmark (AraCuisine-Bench) for Arabic culinary reasoning. To build AraCuisine-IFT, we applied semantic normalization to 65K Arabic recipes, mapped ingredient names to canonical forms, and used symbolic rules to check constraints. We rewrote the instructions while preserving their task labels and supporting recipe evidence, obtaining 475K instruction--response pairs. We further created AraCuisine-Bench, which contains 1,532 human-validated questions, each with five answer choices, covering culinary facts, preparation steps, place of origin, as well as dietary and religious constraints. Our experiments show that fine-tuning on AraCuisine-IFT yields accuracy gains ranging from 2.43 to 9.22 percentage points across five models, over corresponding baselines. Our code, benchmark metadata, and evaluation scripts are freely available at this https URL.

---


### 146. [Neuro-Symbolic Out-of-Distribution Detection via Scene Graph Reasoning](https://arxiv.org/abs/2612.07247)

**<font color=#1a73e8>作者：</font>** Konstantin Kirchheim, Krzysztof Czarnecki, Frank Ortmeier  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Out-of-distribution (OOD) detection is essential for deploying neural networks in open-world settings, yet many existing detectors operate on neural statistics and provide limited insight into why an input is considered anomalous. We propose Scene Graph Reasoning (SGR), a neuro-symbolic OOD detection framework that maps images to object-centric predicate structures, where unary predicates encode object properties, while binary predicates encode relations between objects. SGR uses a Markov Logic Network to score each image according to how well its extracted structure satisfies weighted first-order constraints. The resulting detector is interpretable and does not require task-specific training of additional concept detectors on the evaluation datasets. To construct effective knowledge bases automatically, we introduce an LLM-guided multi-objective evolutionary search that jointly optimizes detection performance and constraint complexity. Experiments on RIVAL10, CUB-200, and Celeb-A show that SGR is highly effective on structurally regular domains. Our code is publicly available.

---


### 147. [Tracing What LoRA Learns in Continual Biomedical Vision-Language Adaptation](https://arxiv.org/abs/2612.07248)

**<font color=#1a73e8>作者：</font>** Zhengshan Wang, Yingxu Wang, Yang Zhang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Continual biomedical vision-language models must acquire new imaging tasks even after earlier patient images become unavailable. Task-specific prompts, adapters, and experts can isolate interference, but often enlarge the model state or inference path as tasks accumulate. Reusing one visual LoRA instead keeps the trainable parameter count and inference architecture fixed. Existing continual LoRA methods mainly regularize its factors or derive update subspaces from historical features and gradients. These constraints may locate historical feature directions without recording the LoRA correction learned there, leaving domain-specific adaptation vulnerable to unobserved drift. We introduce LoRA Residual Memory (LRM), which pairs class-aggregated historical activations with their LoRA residuals: each activation locates domain-relevant internal context, while its residual records the learned correction. Historical support directly constrains this relation, and transient pre-update feature support stabilizes incoming samples. Residual Calibration addresses remaining mismatch after optimization. LRM thereby provides residual-level dual support for continual biomedical VLM adaptation. It retains one fixed-size LoRA without old images or previous-model copies. Among the evaluated continual methods, LRM attains the highest final accuracy in all five QuiltNet orders and the highest average across the evaluated BiomedCLIP stream stages.

---


### 148. [Cooperative agents specialize more but explore less](https://arxiv.org/abs/2612.07273)

**<font color=#1a73e8>作者：</font>** Bufan Gao, James Evans, Xuechunzi Bai  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> Cooperation is essential for multi-agent systems to succeed. Prior work has focused on making agents more cooperative, but we argue that cooperation is only the beginning of the problem. We study deep reinforcement learning and large language model agents in sequential social dilemmas, where agents face a tension between producing immediate rewards and maintaining shared resources that sustain future production. We find cooperative agents specialize more but explore less, which can eventually undermine group performance. Otherwise identical agents who work to maximize collective rewards are more cooperative and achieve higher performance by self-organizing into maintenance or production roles. Once agents specialize, maintenance agents explore significantly less than production agents, and their search narrows further over time. They then fail to replenish sufficient resources, leaving production agents with fewer resources to use. Group performance can consequently decline by up to 93% long after cooperation has been established. These results identify a potential failure mode that can emerge after successful cooperation and highlight the importance of preserving exploration as agents specialize in multi-agent systems.

---


### 149. [Lightweight Language Models for Entity Resolution to Smart Data Models: Benchmarks across the Compute Continuum and Edge-Fog Environments](https://arxiv.org/abs/2612.07299)

**<font color=#1a73e8>作者：</font>** Motaz Saad, Cristian Martella, Antonella Longo 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Entity resolution (ER) over heterogeneous IoT data requires each incoming entity to be related to a shared, FAIR-compliant representation such as a Smart Data Model (SDM). This article evaluates lightweight open-source language models (LMs) for this data model identification step with two benchmarks that share the task, the constrained prompt and the scoring rule but differ in SDM snapshot, model set and hardware. Benchmark A evaluates 21 models (0.5B-4B parameters) on 263 SDMs from seven domains, compares them with lexical and dense retrieval baselines, and validates selected models on Raspberry Pi 4, BeagleBone AI-64 and Jetson AGX Orin. Benchmark B evaluates 25 open-weight models (0.27B-120B parameters) on 228 SDMs from three domains on a fog-class workstation, with confidence intervals and an analysis of output validity and abstention under constrained selection and unconstrained generation. In both benchmarks, the two protocols rank models differently, output-format failures depend on the model release and prompt rather than on size, and accuracy is not monotonic in parameter count; in Benchmark B, accuracy saturates at 85-90% from about 4-8B parameters. Both benchmarks use canonical repository examples, so the results are an upper bound for the cold-start onboarding of real vendor payloads, which remains to be tested.

---


### 150. [Geometry-Guided Relational Reasoning for Open-Vocabulary Scene Graph Generation](https://arxiv.org/abs/2612.07312)

**<font color=#1a73e8>作者：</font>** Lukas Arzoumanidis, Jannik Matijevic, Youness Dehbi  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Scene graph generation (SGG), the task of representing an image as a graph of objects and their pairwise relationships, is dominated by models that are trained or fine-tuned on task-specific annotations. Such models generalize poorly beyond the vocabulary and the conventions of their training data, which limits their use in new domains. We present an approach for open-vocabulary SGG that needs no task specific training. It combines frozen foundation models with explicit geometry-guided relational reasoning and logical derivation. A multimodal large language model (MLLM) first identifies visible thing and stuff categories, which a vision foundation model segments and deterministic rules canonicalize into disjoint scene nodes. To guide single-pass relational inference, the approach pairs Set-of-Mark prompting with image-plane geometry, suggesting pairs from pixel-level contact and size-relative gaps. Finally, deterministic graph assembly retains one predicate per ordered pair and applies answer set programming for symmetry closure. We evaluate on the full PSG test split in both PredCls and SGDet using open-weight and commercial MLLMs, and on a VG150 subset in SGDet with open-weight MLLMs. With GPT-6.1 Sol, we achieve 27.8 R@100 and 26.0 mR@100 in SGDet on PSG. This exceeds the best previous training-free results by 12.1 and 8.6 points and establishes a new state of the art for approaches that require no task-specific training, while even outperforming two recent approaches that fine-tune MLLMs on scene graphs.

---


> [!TIP]
> 当前位于：**101-150**（第 3/5 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | **101-150** | [151-200](./part-04.md) | [201-243](./part-05.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
