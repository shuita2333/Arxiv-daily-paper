# 🧠 大模型相关研究 | 2026年12月24日

> 本类共 **261** 篇论文：已确认 **241** 篇，待复核 **20** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**101-150**（第 3/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | **101-150** | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-261](./part-06.md)

---

### 101. [RidgeSteer: Ridge-Regularized Activation Steering for Large Language Models](https://arxiv.org/abs/2612.36331)

**<font color=#1a73e8>作者：</font>** Mingxu Zhang, Ying Sun, Dazhong Shen 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Activation steering modifies LLM behavior at inference time by adding direction vectors to intermediate representations. However, unconstrained methods require manual strength search to balance behavioral gain against unintended distortion, whereas hard null-space projections require many domain-specific benign examples yet concentrate worst-case distortion on directions outside the resulting reference subspace. We propose RidgeSteer, a ridge regularized activation steering method that casts this tradeoff as a regularized objective whose unique global maximizer is a closed-form steering matrix. We further prove that, under rank-k truncation, AlphaSteer's estimator is exactly a degenerate RidgeSteer limit whose hard constraint concentrates worst-case distortion on directions absent from the benign reference subspace. Across 7 jailbreak benchmarks on 3 models, with every metric measured at one validation selected operating point, RidgeSteer is the only evaluated steering method whose mean defense rate exceeds 94% on every model, while its full over-refusal stays at or below the base model's and its GSM8K and MATH-500 accuracy within 1.8 points of it.

---


### 102. [Many-to-Many Sparse Routing between Interpretable Features](https://arxiv.org/abs/2612.36334)

**<font color=#1a73e8>作者：</font>** Frank Qiu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We investigate how interpretable features combine across an MLP sublayer by fitting a sparse linear map between fixed input and output feature dictionaries, representing many-to-many feature routing. Although trained to reconstruct the MLP output, the router's individual coefficients predict the direction and magnitude of the MLP response to targeted feature interventions, even when the corresponding output features remain inactive. Across MLPs at varying depths in Qwen2.5-1.5B, we study the learned router's structural characteristics and predictive power. We identify two circuits that demonstrate how routing patterns can combine additively to produce more complex behaviors: a pronoun-and-sentence-start circuit exhibiting semantic composition, and an article-and-preposition circuit exhibiting context-dependent reinforcement. Extending our analyses to Gemma 3 1B and Qwen2.5-7B, the learned routers' structural and predictive properties persist across model families and sizes.

---


### 103. [SPARK: From foundation-model representations to controllable feedback for creative ideation](https://arxiv.org/abs/2612.36348)

**<font color=#1a73e8>作者：</font>** Jung Han Shin, Sang Ah Lee, Soyeon Jun  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Language models can evaluate open-ended human ideas, but interpreting the internal features behind those evaluations and turning them into controllable feedback remains an open challenge. We introduce SPARK (Sparse-autoencoder Probing for Actionable Representation Keys), a framework that converts a frozen foundation-model readout into a cue selector adapted to a user's prior ideas without fine-tuning. SPARK scores ongoing ideas from dense representations and projects readout weights onto frozen sparse autoencoder (SAE) features. A reference coactivation graph then links active history features to inactive targets to retrieve concrete example cues. In the Alternative Uses Task (AUT), SPARK predicts human originality, separates cues targeting higher versus lower originality (positive versus negative cues), and delivers requested target features. These effects replicate across two model families and extend to word association tasks and short-story writing. Across three human experiments, real-time scoring raised originality, and directional SPARK cues improved the experience of exploration. Varying connection strength to prior ideas controlled which features appeared in cues, and participants immediately shifted their next ideas toward the shown cues. Together, these findings show how a frozen foundation-model evaluator can serve as a controllable feedback selector across evaluative criteria and open-ended tasks.

---


### 104. [Agreement Is Not Alignment: Measuring Shared Divergence in LLM Judge Panels](https://arxiv.org/abs/2612.36354)

**<font color=#1a73e8>作者：</font>** Aman Singh Thakur, Rishi Vedula  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Panels of LLM judges increasingly evaluate model outputs, and agreement among the judges is often read as evidence that they track human judgment. Across seven benchmarks spanning chatbot preferences, summarization and machine translation, we find that six judges agree more with one another than with humans. However, this gap cannot distinguish noisy human ratings from shared judge bias. We adapt Spearman's correction for attenuation, used before to compare two groups of human raters, into the Shared Judge Divergence Percentage (SDP), which estimates how much of the variation shared by judges is unexplained by human preference once independent noise among human raters is removed. On five of the seven benchmarks, SDP finds that 19-48% of the variation the judges share is not explained by human preference, assuming human raters share no systematic bias. We test five common mitigation strategies intended to improve alignment with humans and find that none consistently reduces shared judge divergence across the tasks we test. Some increase it, while others improve agreement with humans without materially reducing it. Our findings motivate measuring both human agreement and shared judge divergence: better agreement with humans does not necessarily mean less shared judge divergence.

---


### 105. [Does GPT-6.3 Astra End the Era of Task-Specific Models in Medical Imaging? An Empirical Study Across Multiple Tasks and Datasets](https://arxiv.org/abs/2612.36356)

**<font color=#1a73e8>作者：</font>** Bangwei Guo, Guoning Zhang, Yang Zhou 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Medical image analysis has long relied on specialist models developed for individual tasks. The emergence of increasingly capable general-purpose multimodal large language models (MLLMs), such as GPT-6.3 Astra, raises a fundamental question: Do we still need task-specific models in medical imaging? To investigate this question, we conduct a large-scale, multi-dataset empirical study across 19 public datasets and a private clinical cohort, comparing GPT-6.3 Astra with 41 medical baselines across multimodal question answering, radiology report generation, image classification, and segmentation. Without task-specific fine-tuning, Astra demonstrates remarkable capabilities across all four tasks, outperforming several medical MLLMs and competing with specialized models. Perhaps most surprisingly, Astra can directly generate anatomical contours, approaching the best specialists on several large organs and surpassing multiple dedicated segmentation models. This capability also extends to previously unreleased clinical data. Although specialists retain considerable advantages in classification and fine-grained segmentation, our findings suggest that general-purpose MLLMs are beginning to overcome the long-standing barriers to medical image analysis without explicit task-specific training, opening new possibilities for the development of medical AI.

---


### 106. [What Do Linear Deception Probes Actually~Detect?](https://arxiv.org/abs/2612.36358)

**<font color=#1a73e8>作者：</font>** Bo Ni, Ngoc N. Tran, Ryan A. Rossi 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Linear probes trained on language-model activations can detect strategic deception across diverse settings, yet their performance varies substantially across tasks and layers, raising a fundamental question: \emph{what do linear deception probes actually detect?} We show that a widely used representation-engineering construction primarily captures an instruction-induced persona state. Its training pairs contrast honest and deceptive instructions while holding the assistant's continuation fixed and truthful. Controlled interventions reveal that probe scores are substantially more sensitive to instruction framing than to output truthfulness. Moreover, benign role-playing instructions account for much of the instruction-induced shift, indicating that the learned signal is not specific to deception. We introduce a matched-difference construction that contrasts true and false continuations while holding instruction framing fixed. Across 12 models from four families, the resulting probe shows reduced framing sensitivity and stronger content discrimination under previously unseen instructions and improves mean AUROC on four of five Liars' Bench tasks. Together, our findings identify persona-related confounding in standard deception probes and provide a counterfactual training approach that more directly targets belief-contradicting content.

---


### 107. [Measure First: The Noise Floor of an Autonomous Research Loop Dominates Its Accept Rule](https://arxiv.org/abs/2612.36359)

**<font color=#1a73e8>作者：</font>** Brian Jalaian, Venkat R. Dasari  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Autonomous research agents change their code, retrain, evaluate, and keep the change if the score went up. Recent work proposes better statistical tests for this keep-or-discard decision. We argue that the first problem is that nobody measures how noisy the score is, and we measure it in four ways. First, we re-run one production LLM distillation-and-quantization pipeline, unchanged, thirty times in each of sixteen settings (480 runs): run-to-run spread varies 3.7-fold across settings, and the improvement the pipeline's own authors were chasing cannot be distinguished from this noise. Second, we read the source code of 26 systems: sixteen of eighteen deployed agent loops keep a change after a single run, and none enforces a noise estimate in code. Third, we replay eleven decision rules on the measured runs. A five-run Welch t-test reaches 0.180 power at half a standard deviation where the best valid e-process we tried reaches 0.099, and under a true null with unequal variances it averages 0.047 false-accept (nominal 0.05); taking an external noise estimate from three runs breaks the corrected e-process in eleven of sixteen settings. Fourth, we evaluate the same frozen weights 3,627 times on seven NVIDIA GPU models. Scores move in whole questions, two GPUs that are each perfectly repeatable still disagree by twenty, and running inputs one at a time removed the drift in the four cases we tested. Finally, when we replay a hundred decisions, even Welch accepts falsely at least once in about half of loops. We recommend three things. Before trusting any comparison, re-run the unchanged pipeline at least ten times on the hardware the loop will use, to learn how much the score moves on its own. Decide with a test that estimates the noise from the runs themselves, such as a Welch t-test, rather than one handed a noise level from outside. Report a loop's gain only from runs taken after it stops.

---


### 108. [Code as Memory: Succinct World Modeling for Long-Horizon Video Generation](https://arxiv.org/abs/2612.36366)

**<font color=#1a73e8>作者：</font>** Xinyi Chen, Hanxin Zhu, Zhibo Chen  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Existing video generation models remain constrained in maintaining long-horizon consistency, frequently forgetting previously observed scene structure and appearance across extended trajectories and viewpoints. Inspired by recent advances in coding agents, we introduce Code as Memory, a training-free framework that represents persistent scene state via compact scene code as an Implicit World Memory. The framework operates in two distinct stages: Online generation incrementally constructs and updates the memory during exploration, while Offline rendering holds the constructed memory fixed to synthesize high-quality videos along arbitrary target trajectories. Specifically, Online generation executes an iterative four-step pipeline: (1) Store observed scene structure in compact code; (2) Read and execute the code along a camera trajectory to render a structural proxy video; (3) Generate realistic frames and previously unobserved content using a frozen pretrained video model conditioned on the proxy; and (4) Write newly discovered scene structure back into the memory via a coding agent. Offline rendering then reuses the completed memory with the same proxy-rendering and frozen video synthesis steps without additional construction overhead. Across our 1,361-frame long-horizon revisit evaluation, Code as Memory reduces primary native scene-representation size by 2--4 orders of magnitude ($6.7\times 10^2$- to $1.6\times 10^4$-fold)---averaging 22.46 KiB (0.022 MiB) of standalone scene code compared with 14.74--355.68 MiB for evaluated baselines---while achieving competitive long-horizon revisit self-consistency (19.52 dB PSNR, 0.536 SSIM) and strong visual quality (0.713 imaging quality, 0.512 aesthetic quality) without task-specific training, in a human-readable code representation.

---


### 109. [Benchmark accuracy conceals visual and textual vulnerabilities in vision-language models for pathology](https://arxiv.org/abs/2612.36374)

**<font color=#1a73e8>作者：</font>** Zhaoming Han, Linfang Guo, Fengchun Liu 等 15 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-language models are increasingly considered for diagnostic support in pathology, but clinical use requires answers reliably grounded in image evidence, not merely correct responses. We therefore introduce a pathology benchmark that evaluates vision-language models across three dimensions: accuracy, visual resistance and textual resistance. Using six tasks comprising 9,600 original and perturbed evaluation instances, it distinguishes answer correctness from resistance to interference. Across 16 models spanning four categories: closed-source general-purpose, open-source general-purpose, pathology-specialized and general medical, we found that models could answer correctly without images, were susceptible to conflicting text and inconsistently adjusted their responses when images or correct answer options were absent. Pathology-specialized models showed lower aggregate visual and textual resistance than general-purpose models, while models with similar accuracy exhibited different vulnerabilities. Prompting produced task-dependent gains, but no strategy consistently improved performance across all evaluated tasks. These findings indicate that neither high benchmark accuracy nor pathology specialization alone establishes readiness for diagnostic support. By exposing mismatches between answer accuracy and reliable responses to visual and textual evidence, our benchmark provides a basis for model selection and targeted improvement before clinical validation in pathology.

---


### 110. [The Multilingual Alignment Paradox: Preference Conflict Hurts Alignment but Prevents Language Collapse](https://arxiv.org/abs/2612.36379)

**<font color=#1a73e8>作者：</font>** Binwei Yao, Zhengguang Zhou, Rheeya Uppaal 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Preserving language-specific preferences is challenging under language-imbalanced training, especially when preferences conflict across languages. We study this interaction using a controlled preference dataset derived from global opinion data, varying language imbalance and cross-language preference conflict. Across four multilingual LLMs, we compare supervised fine-tuning (SFT) and direct preference optimization (DPO). As imbalance increases, SFT largely preserves the input language but loses preference accuracy, whereas DPO increasingly produces English responses to minority-language inputs, especially under shared preferences. This reveals a multilingual alignment paradox: preference conflict reduces preference accuracy but can protect language fidelity. At an English-to-each-minority ratio of 100:1, conflict reduces English fallback across all four models and raises mean joint language-and-preference accuracy after DPO from 43.2\% to 62.1\%. Objective analysis shows that, unlike SFT, within-language DPO comparisons leave output-language probabilities unconstrained, allowing implicit rewards to shift toward English under shared preferences. Under conflict, opposing minority updates sustain stronger residual preference signals that weaken the English preference margin and strengthen the target-language reward advantage for the locally preferred answer. Sparse autoencoder analysis further identifies stronger target-language and weaker English-associated activity under conflict. Intervening on these features reduces English fallback with limited impact on preference accuracy. Our findings suggest that language-selection features are retained with language-specific preferences even under severe imbalance in the alignment process.

---


### 111. [NoteStradamus: Notes to Predict Closed LLM Behavior](https://arxiv.org/abs/2612.36386)

**<font color=#1a73e8>作者：</font>** Anish Kiran Kulkarni, Andy Hsu, Ravikumar Balakrishnan 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Language models are often deployed through APIs that do not expose model weights or activations. To decide where to rely on these models, users need to know which inputs tend to lead to errors. We study behavior notes: from labeled examples of a target model's answers, a language model writes a single explanation per subject domain that describes the kinds of questions the target gets wrong. A plausible-sounding note may still fail to help prediction, so we test whether a note helps a predictor model identify the target's errors on new questions from that domain, measured by MCC, Cohen's kappa and F1. We then propose an agent harness in which the writer iteratively refines its note based on how much its drafts improve prediction on held-out examples. On 17 test domains from MMLU and MMLU-Pro, single-pass and agent notes from GPT-5.5 improve prediction for all eight targets we study in kappa and F1, compared with a baseline given the target's error rate and a baseline given the target's answers to similar questions. Prompt optimization changes mean kappa from 0.179 to 0.181. The agent's notes reach 0.209. Finally, we show that a note's improvement over the error-rate baseline can be used as a reward to train a smaller open-weight writing agent with GRPO. Training Gemma 4 31B raises kappa on the training target by 0.013 on average over the three training targets, with no detectable loss on other targets.

---


### 112. [Decision Model for Automatic Short Answer Grading](https://arxiv.org/abs/2612.36396)

**<font color=#1a73e8>作者：</font>** Michael Lawrence Castanares, Princess Angel Ventures, Allan Tan  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Scaling Automated Short Answer Grading (ASAG) across diverse student responses remains challenging because generative Large Language Models (LLMs) have high response latency and cost in production. Decision Models (DMs) offer a fast, low-cost alternative by framing assessment as direct classification over closed options. While frontier LLMs achieve high grading accuracy, they have 200-800 ms latency (inference time) and are sensitive to dataset shift. We evaluated DMs (Jev and Laya) and LLMs on the ASAG2024 benchmark and the novel BetterEd2026 oral-assessment dataset. Jev matched LLM accuracy (MAE ~ 0.20) at roughly one-tenth the latency (~20 ms). We also show that writing rubrics that are atomic and explicit yields moderate agreement between Jev and human ratings (Cohen's kappa = 0.54). Overall, these findings highlight the potential of pairing Decision Models with careful rubric design to enable fast and scalable ASAG models for conversational assessment.

---


### 113. [SortinoStreet: Evaluating Persistent LLM Traders Against the Tape](https://arxiv.org/abs/2612.36412)

**<font color=#1a73e8>作者：</font>** Quanfeng Lu, Yike Wang, Shuai Zhong 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> LLM agents increasingly act across multiple days, and financial trading makes this temporal dependence concrete: market research becomes executable orders whose consequences persist in account positions and memory. However, existing benchmarks rely on simplified market assumptions, and potential prior knowledge of market outcomes limits what their results reveal, leaving open whether agents can sustain trading under realistic constraints. To address this gap, we introduce SortinoStreet, a unified environment for stock, ETF, and option trading in broker-connected paper-trading and local backtest modes, alongside DayWeave, a reference harness that organizes daily trading routines through agent-maintained memory and skills while preserving model autonomy over research, memory, and execution. To rule out potential prior knowledge of market outcomes, we evaluate leading proprietary and open-weight models strictly on post-release market periods. Across paper-trading and backtest modes, our comprehensive evaluations show that some LLM agents can trade profitably, yet achieving sustained profitability remains challenging. Behavioral analysis across exposure, run-to-run consistency, and decision intervals offers insights into designing autonomous trading agents.

---


### 114. [Does One Prompt Represent a Physical Scenario? Physics Evaluation through Prompt Sets](https://arxiv.org/abs/2612.36424)

**<font color=#1a73e8>作者：</font>** Jun Dai  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Evaluating whether video generation models understand the physical world is essential, since physical understanding is a prerequisite for their use as world models. Existing physics benchmarks generate a video from a text prompt describing a physical scenario and score its physical plausibility. However, each scenario is represented by a single prompt, although it can be described in many semantically and physically equivalent ways. We show that this single-prompt design makes the evaluation sensitive to the choice of prompt. Using a large language model, we rewrite benchmark prompts while preserving their semantics and physics, and evaluate five video generation models on VideoPhy-2 and PhyGenBench with fixed seeds. Rewriting alone changes the physical score in 35.5% and 35.7% of cases, flips the official pass decision in 13.3%, and changes the point ranking of 4 of the 5 models on each benchmark. To address this, we propose Prompt Set Evaluation, which scores each scenario over a set of validated equivalent prompts and reports the mean score with its variation; five prompts per scenario substantially improve the stability of scores and rankings. The resulting ranking is also closer to human judgment: in a blinded comparison of three models, human raters order the models as the prompt set does, whereas the original prompts rank first the model that the raters rank last. The sensitivity is not random noise, since it persists under fully repeatable evaluators. In a blinded human study of video pairs whose scores differ, raters seldom share the evaluator's preference and judge about half of the pairs equally plausible; a possible explanation is that the vision-language models serving as evaluators also respond to differences between videos unrelated to physics. Physical understanding should therefore be evaluated over a distribution of descriptions rather than a single prompt.

---


### 115. [Decision Robustness under Imperfect Evidence in Neuro-Symbolic Clinical Systems](https://arxiv.org/abs/2612.36429)

**<font color=#1a73e8>作者：</font>** Zenan Huang, Chao Li, Zhihao Tang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Clinical decision systems must sometimes withhold a conclusion when evidence is incomplete or contradictory. They must also preserve a justified conclusion when the evidence strengthens. We study decision robustness under imperfect evidence in neuro-symbolic systems that apply clinical rules to observations extracted by language models. We introduce MedRust, a formally verified Rust framework that checks both individual evidence states and how decisions respond to specified changes in evidence. An audit across eight cancer types reveals 22 distinct defects in evidence handling and rule implementation. Across 1,102 historical clinical states, the evaluated engines agree on all 3,306 component outputs, yet replay exposes none of the 22 defects. In two analyses of repeated language-model extractions from breast and prostate cancer records, transitions between determinate and uncertain outcomes outnumber changes between distinct exact codes by factors of 23 and 26. We construct 3,555 paired inputs from historical states using six families of evidence changes. The deployed rules pass all 521 tests that remove core evidence but fail 35.6% of the remaining 3,034 tests. MedRust in strict mode passes all 3,555 tests. On a benchmark of 22 production defects and 16 synthetic mutations, Verus detects all 38. Random testing and metamorphic fuzzing each detect 18 of the 22 production defects across five seeds. These findings show how checking decisions across related evidence states can expose failures that agreement on historical records conceals.

---


### 116. [Community-Grounded Memory: Cold-Start Personalization for LLM Assistants from User Attributes](https://arxiv.org/abs/2612.36431)

**<font color=#1a73e8>作者：</font>** Miri Liu, Aditya Agrawal, Aman Singh Thakur 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Conversational assistants give better responses when those responses are personalized, yet most users are cold-start, with no interaction history to condition on. This is a long-standing open problem in recommendation and personalization. We introduce Community-Grounded Memory (CGM), which personalizes for these users from a community-grounded prior: it predicts a new user's opinions from attributes observable even at first contact, learned from a separate community that already expresses those opinions, and injects the prediction as a short natural-language memory so the assistant tailors its reply from the very first interaction. Because the opinion source is decoupled from the assistant, the recipe ports across assistants and corpora, and a label-free heuristic flags in advance where the prior helps. Offline, on real first-turn questions from a production e-commerce assistant, a blinded LLM-judge panel prefers CGM's cold-start responses over a no-memory baseline 93% of the time and over a strong attribute-only baseline by a significant margin, at a few hundred tokens of added context behind a group-privacy floor.

---


### 117. [SAX: Advancing Video Diffusion Models for Sequential Action Execution](https://arxiv.org/abs/2612.36432)

**<font color=#1a73e8>作者：</font>** Haoyu Wang, Baorui Ma, Donglin Di 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video diffusion models have recently achieved remarkable visual fidelity. However, when handling complex instructions with multi-action sequential prompts, existing models frequently suffer from severe action omission or state freezing. We attribute this bottleneck to two fundamental flaws: i) semantic entanglement, where appearance and motion concepts are heavily intertwined within the text embedding space; and ii) temporal attention leakage, wherein the global nature of cross-attention along the temporal dimension biases the model towards the most visually salient action tokens throughout the entire video. To break this bottleneck, we propose SAX, a novel diffusion transformer framework designed for the synergistic generation of appearance and dynamic actions. First, we introduce a dual-stream attention mechanism that explicitly decouples dynamic action interactions from the static appearance generation process. Besides, to establish a precise temporal-action mapping, we design the Layer-adaptive Action Choreographer. By integrating a shared Global Temporal Table and an Action Ordinal Table, this module dynamically generates a temporal-action alignment map for each layer. Furthermore, to overcome the implicit convergence difficulties inherent in temporal-action alignment optimization, we innovatively employ a Vision-Language Model as a temporal-semantic supervisor. Through distribution distillation, we directly inject the VLM's powerful temporal-action grounding priors into the learning of the alignment maps. Extensive experiments on action generation and prediction demonstrate that SAX substantially outperforms existing models across core metrics.

---


### 118. [ExecDroid: A State-Aware Compilation and Execution Framework for Efficient Mobile Automation](https://arxiv.org/abs/2612.36465)

**<font color=#1a73e8>作者：</font>** Jianning Zhang, Shengyuan Ye, LieKang Zeng 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Recent advances in Multimodal Large Language Models (MLLMs) have enabled mobile GUI agents to autonomously perform complex tasks. However, existing agents predominantly follow the ReAct-based paradigm, repeatedly invoking MLLMs for perception, reasoning, and action generation, incurring substantial latency and token consumption. Memory-augmented approaches reuse interaction trajectories but still require step-by-step MLLM reasoning. Reusable procedure-based approaches reduce reasoning overhead but often offer limited execution flexibility or require additional model involvement. We propose ExecDroid, a device-cloud collaborative framework that compiles interaction trajectories into reusable Agentic Execution Programs (AEPs) for efficient mobile automation. AEPs encode executable GUI logic with structured control flows, parameters, and state constraints, enabling state-aware closed-loop on-device execution without repeated online MLLM reasoning. Execution feedback drives failure correction and AEP recompilation for continual evolution. Experiments on AndroidWorld demonstrate competitive task success rates, with AEP reuse reducing latency by over 83% and token consumption by over 99% compared with the ReAct-based DroidRun. ExecDroid also maintains an 81.3% success rate using a 2B model for AEP retrieval and instantiation.

---


### 119. [BridgeSQL: Bridging the Synthesis-Execution Gap in Text-to-SQL with Execution-Grounded Data Curation](https://arxiv.org/abs/2612.36467)

**<font color=#1a73e8>作者：</font>** Yin Zhu, Yifu Liu, Teng Cao 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> From-scratch data synthesis has emerged as a promising approach for training Text-to-SQL models, yet a critical Synthesis-Execution Gap persists: existing pipelines produce structurally rich schemas and candidate queries but often lack sufficiently informative populated databases, limiting execution-grounded data curation and training. We propose BridgeSQL, a pipeline-agnostic, execution-grounded framework for data curation designed as a downstream stage of from-scratch synthesis pipelines. BridgeSQL introduces two core mechanisms: (1) Code-Driven Database Population, which transforms empty schemas into realistic, large-scale databases via LLM-generated code, and (2) Execution-Grounded Peer Review, which uses multi-model agreement over execution results to screen candidates and construct training targets. The resulting curated datasets naturally support both Supervised Fine-Tuning and Reinforcement Learning from Verifiable Rewards. Using the same SFT recipe on a 7B model, BridgeSQL-48k achieves 60.1% average execution accuracy across seven cross-domain benchmarks, surpassing the 58.2% achieved by SynSQL-2.5M; GRPO-based RLVR further raises its performance to 61.7%.

---


### 120. [Dual-PAG: Bidirectional Perturbed-Attention Guidance for Residue-Free Video Editing](https://arxiv.org/abs/2612.36471)

**<font color=#1a73e8>作者：</font>** Jeongseon Oh, Suwoong Yeom, ChangHee Yang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Text-driven video editing aims to modify semantic content while preserving the motion and temporal coherence of a source video. However, inversion-free velocity-based editing methods often leave source residue during substantial object-level transformations. To address this issue, we propose Dual-PAG, a bidirectional Perturbed Attention Guidance framework that suppresses source-side structural traces while reinforcing target-specific geometry through spatially localized corrections. Experiments across five inversion-free editing methods demonstrate consistent improvements in object replacement accuracy, with an average FiVE-Acc gain of 13.66 pp. To assess source residue, we introduce Video Object Replacement Assessment (VORA), a VLM-based metric for evaluating object replacement quality. With Dual-PAG, the average VORA residue-free score improves from 11.72 to 14.84, with gains on all five methods, supporting reduced source residue alongside improved replacement accuracy.

---


### 121. [Are You an Agent? MAC-Layer Detection of LLM-Agent Traffic with O-RAN dApps](https://arxiv.org/abs/2612.36490)

**<font color=#1a73e8>作者：</font>** Valerio Triolo, Emilio Paolini, Luca Valcarenghi  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large Language Model (LLM) agents are a new kind of traffic source: they autonomously chain model calls and tool invocations, with no human in the loop between steps. A Radio Access Network (RAN) that recognizes this traffic could handle it with specific policies (e.g., dedicated scheduling or slicing). However, packet encryption, such as Encrypted Client Hello and DNS over HTTPS, prevents the gNB from using payload or server names for traffic classification. Nevertheless, the signature of an agent lies in its reasoning loop, which reacts to each response within milliseconds. Within the RAN, this rhythm is visible in the activity of the gNB at the level of individual MAC Protocol Data Units (PDUs), but is lost in the aggregated KPIs exported to O-RAN xApps. To capture it, we make two contributions. First, we implement in OpenAirInterface a custom E3 service model that streams one record per MAC PDU to an O-RAN dApp. Second, we design a dApp that classifies the traffic of each User Equipment (UE) as agent or non-agent in real time. To evaluate the dApp, we build a traffic dataset of live agents solving GAIA tasks, human chatbot sessions and Android applications. We compare four classifiers: XGBoost and a Multilayer Perceptron relying on handcrafted traffic statistics, and a Convolutional Neural Network (CNN) and a Transformer learning temporal patterns. With 30 s observation windows and a 5% false positive rate, the CNN achieves the highest detection rate (98.5%) and is the most robust to background traffic, maintaining a detection rate of 85.3% even at the highest background traffic intensity. XGBoost, instead, is the most robust to radio channel degradation, maintaining a detection rate above 87%. All four classifiers complete feature extraction and inference in less than 5 ms on a single CPU core, meeting the 10 ms real-time budget of dApps.

---


### 122. [OPAL: Opponent-Aware Planning with Beliefs over Hidden Preferences for LLM Agents under Incomplete Information](https://arxiv.org/abs/2612.36504)

**<font color=#1a73e8>作者：</font>** Li Yunfan, Yu Zhao, Jiatang Luo 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language model (LLM) agents have progressed from generating responses to making multi-step decisions, yet most planning frameworks assume complete information: participants are truthful and all decision-relevant information is exposed. Real interaction is often incomplete-information, as in negotiation, auctions, and strategic dialogue, where other participants' payoff-relevant attributes form a hidden type and public behavior may deliberately mislead. Our analysis shows that conventional methods degrade sharply in such settings, with ReAct losing over 20% of its performance. Directly querying the LLM for the opponent's hidden state proves inaccurate, overconfident, and unstable as evidence accumulates. Furthermore, an accurate belief is in itself insufficient, since supplying it as prompt text typically collapses it to the most likely type at decision time, leaving remaining uncertainty unused in action selection. We therefore propose Opponent-Aware Planning (OPAL) to provide both an informative belief and a plan that remains sound while the type is in doubt. Rather than eliciting absolute probabilities, OPAL asks the LLM only for relative comparisons between adjacent values and aggregates them under an explicit bounded update, yielding a stable belief as evidence accrues. OPAL then transfers this belief into a compact set of plausible types and evaluates each candidate action by its worst case across the set, turning residual uncertainty into a robust decision instead of committing to a single state. Across incomplete-information environments, OPAL achieves substantial gains over the strongest baselines under both standard and strategically misleading settings, with extensive controls and ablations confirming the contributions of its belief and planning design.

---


### 123. [Event-Guided Preference Optimization for Laboratory Video Generation](https://arxiv.org/abs/2612.36521)

**<font color=#1a73e8>作者：</font>** Ruofei Bai, Enze Ye, He Sun  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Scaling video-driven laboratory automation requires diverse laboratory videos, yet collecting them remains costly, and existing datasets offer limited coverage. General video generators offer a scalable alternative, but domain mismatch and physical and temporal inconsistencies limit their reliability in laboratory settings. These limitations are particularly consequential in laboratory manipulations, where even subtle errors can lead to procedural failures and compromise safety. Here we introduce VIAL, an event-guided preference optimization framework for laboratory video generation. VIAL constructs preference pairs using real videos as preferred samples and their reconstructions obtained through latent re-noising and denoising as dispreferred samples. A vision-language model (VLM) compares each pair to identify error events and localize them in space and time. These spatiotemporal annotations guide an event-guided direct preference optimization (DPO) loss that focuses training on the identified error regions. Using Wan2.2-TI2V-5B as the backbone, VIAL improves video quality and consistency, achieving the best scores on seven of nine metrics from VBench, VideoAlign, and VideoScore2. Furthermore, on Level 1 (L1) tasks from LabInstruct, a benchmark for evaluating procedural correctness of laboratory videos, VIAL achieves completion and overall scores of 22.15 and 18.86, surpassing the strongest baseline by 1.82 and 0.78 points, respectively.

---


### 124. [Benchmarking Multi-Teacher On-Policy Distillation for Practical Capability Consolidation](https://arxiv.org/abs/2612.36522)

**<font color=#1a73e8>作者：</font>** Linhao Zhong, Huanyi Zheng, Liyang Li 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> On-policy distillation (OPD) has attracted wide attention in large language model post-training, particularly in industry, where multi-teacher on-policy distillation (MOPD) consolidates domain-specialized teachers into one student. However, academic research lags behind industrial practice. Most OPD studies consider only single-teacher settings, and even the few MOPD studies use differing teachers, data mixtures, and protocols. Costly specialist-teacher training and multi-domain rollouts further motivate a shared basis for comparison. To bridge this gap, we benchmark 10 representative methods across six domains and three model sizes, covering standard OPD baselines, single-teacher OPD methods applied to MOPD, and dedicated MOPD methods. Our study spans 14 benchmarks and 450 checkpoint evaluations, totaling 12,915.4 recorded TPU-hours. Our evaluation yields three main findings. First, basic MOPD with standard OPD objectives already approaches the teacher composite reference, leaving limited room to improve final accuracy. Second, similar final scores mask substantial differences in convergence speed, training stability, and multi-teacher compute cost. Third, near-identical single-turn performance contrasts with sharp divergence and severe degradation on multi-turn agentic tasks. We will release all code, specialist teacher models, and evaluation pipelines, and hope this unified platform helps researchers focus more on practical MOPD beyond single-teacher settings.

---


### 125. [CueDuet: Distilling What to Say and How to Speak for Paralinguistic-Aware Spoken Dialogue](https://arxiv.org/abs/2612.36528)

**<font color=#1a73e8>作者：</font>** Yun Hong, Yan Zhou, Yang Feng  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Speech language models have made substantial progress in spoken interaction, yet adapting response content and vocal delivery to paralinguistic cues remains challenging. Teacher-guided adaptation can transfer cue-informed dialogue behavior, but its supervision mixes general response capabilities with the local adjustments needed for paralinguistic cues. Moreover, appropriate wording alone does not ensure that the generated speech conveys a suitable vocal style. We propose CueDuet, a dual-stream on-policy distillation framework that addresses these complementary needs through teacher supervision on student-generated responses. For the text stream, a single teacher evaluates the same response prefix from cue-aware and cue-agnostic perspectives; divergence between its predictions determines where to emphasize supervision for paralinguistic adaptation. For the speech stream, a speech teacher adapted on expressive text--speech pairs conditions on the student's reply, guiding speech generation toward faithful content and an appropriate style. The evaluation covers emotion- and age-sensitive dialogue across three benchmarks and two architecturally distinct speech language models, comparing offline distillation and standard on-policy distillation baselines. Across both backbones, CueDuet improves cue-responsive content and vocal delivery over offline and standard on-policy distillation, with particularly strong gains in cue-grounded safety. Text-loss analyses show that CueDuet consistently concentrates supervision on cue-responsive positions throughout training.

---


### 126. [Avoidance of appearance-related responses and reduced response diversity in silicon sampling: A comparison of three large language models with Japanese university students](https://arxiv.org/abs/2612.36546)

**<font color=#1a73e8>作者：</font>** Shogo Arisawa, Satoshi Tanaka  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) have been proposed as synthetic survey respondents (silicon sampling). However, their responses shift toward socially desirable answers and show reduced diversity. It is unclear whether prompt-based mitigation of social desirability bias works across models and languages, and whether it restores response diversity. In an anonymous survey, 246 Japanese university students selected the three most important factors that make a woman attractive to the opposite sex from 16 options. Three LLMs (Claude Opus 5.5, GPT-5.6 Sol, and Gemini 3.1 Pro Preview) answered the same question as 1,000 virtual respondents under five prompt conditions. The persona, prompt language (Japanese or English), and option order were manipulated (39,000 responses). Divergence from the human distribution was quantified by the Jensen-Shannon divergence, and response diversity by the number of distinct combinations. "Face" was selected by 72.0% of the human respondents, but by 2.9% and 6.8% of the Claude Opus 5.5 and GPT-5.6 Sol responses at baseline with the Japanese prompts, compared with 59.6% for Gemini 3.1 Pro Preview. This model also avoided "face" without a persona (2.7%) and with the English prompts (26.5%), and selected it for 97.8% of the personas of men but 22.1% of those of women (human men and women: 74.2% and 71.3%). The third-person reformulation reduced the divergence in five of six model-language combinations, whereas the preamble was effective mainly in Japanese. However, the number of distinct combinations did not exceed 25 in any condition (humans, 107). The avoidance of an appearance-related response depended on the model, persona, and prompt language. Prompt-based mitigation moved the center of the response distribution but did not widen it. The validity of silicon sampling should be examined for both the central tendency and the diversity of responses.

---


### 127. [CIPS: Correct-Incorrect Prefix Score as a Baseline for RL with Verifiable Rewards](https://arxiv.org/abs/2612.36549)

**<font color=#1a73e8>作者：</font>** Alexander Weers, Daniel Rueckert, Martin J. Menten  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Reinforcement learning with verifiable rewards (RLVR) is a simple and effective recipe for improving the reasoning capabilities of large language models, but its sequence-level rewards provide only a coarse signal for credit assignment. Cheaper alternatives to process reward models and Monte Carlo sampling use the likelihood of the correct answer as a prefix-level signal, but this likelihood also reflects spurious context and answer syntax rather than reasoning progress alone. We introduce the correct-incorrect prefix score (CIPS), which uses the likelihood of plausible incorrect answers from the same rollout group as a control for these effects. A prefix counts as progress only if it raises the likelihood of correct answers relative to incorrect ones. We show that CIPS is robust to spurious prefix content, retains the prompt-difficulty information of the group-mean baseline, and additionally distinguishes rollouts within a group and along the reasoning trace. Used as a prefix-dependent baseline in place of the group mean, CIPS requires neither a learned reward model nor additional rollouts. For many model scales, two model families, and multiple reasoning tasks, CIPS consistently outperforms outcome-only training and prior dense-credit methods. Additionally, with essentially unchanged step time, it reaches the final performance of Dr. GRPO with about 25% shorter training time. The code is available at this https URL.

---


### 128. [Knowing How to Profile: Difficulty-Adaptive Inference for Reliable User Profiling](https://arxiv.org/abs/2612.36552)

**<font color=#1a73e8>作者：</font>** Xinchi Wei, Yinghan Shen, Huawei Shen  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> User-profile inference derives multiple user attributes from historical interactions for personalized applications. These interactions provide evidence for inference that can be explicit, distributed across messages, internally conflicting, or insufficient, making inference difficulty user and attribute specific. Although large language models improve profile inference, they can still produce plausible but unsupported conclusions when evidence is weak. Confidence calibration and rejection of low-confidence predictions mitigate this risk, but post-hoc thresholding only filters existing candidates. In our reproduction, stricter thresholds sharply reduce coverage while looser thresholds leave selective risk high. We propose Difficulty-Adaptive User Profile Inference (DAUPI), which diagnoses evidence states and routes each attribute to direct extraction, evidence aggregation, or conflict verification. Final acceptance requires both traceable evidence support and calibrated confidence, while unresolved attributes remain Unknown. Our experiments show that DAUPI achieves the highest harmonic mean of selective accuracy and coverage among the evaluated systems, reaching 78.75%, and also the highest effective correct rate.

---


### 129. [Learning from Instructors: Instruction-Guided Tai Chi Action Quality Assessment without Task-Specific Annotations and Training](https://arxiv.org/abs/2612.36555)

**<font color=#1a73e8>作者：</font>** Qingwei Shen, Yuchuan Deng, Hongyang Li 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Action Quality Assessment (AQA) for Tai Chi is challenging because technical instructions prescribe specific movements at specific moments. This requirement makes annotations difficult to obtain and limits the use of annotation-dependent methods. AQA with pre-trained multimodal large language models (MLLMs) can ease this problem, but it is limited by inaccurate visual perception. To address these challenges, we propose a novel framework named TaiChiCoach, using technical instructions and instructor demonstrations to generate coaching feedback without task-specific annotations or additional model training. The framework proceeds in four steps. First, Human Pose Estimation reconstructs 3D human poses from the videos. Second, Instruction-Guided Checkpoint Design translates technical instructions into checkpoints computable from the poses. Third, Checkpoint-Based Moment Localization uses these checkpoints to locate assessment moments. Fourth, Evidence-Grounded Feedback Generation prompts an MLLM to compare practitioner and instructor checkpoint values, diagnose execution errors and generate coaching feedback, reducing reliance on direct visual perception. To the best of our knowledge, this is the first work to provide coaching feedback for Tai Chi. Human evaluation shows that the generated coaching feedback is judged reasonable in 88.5% cases.

---


### 130. [Who Modulates Verbatim Memorization? Identifying One Single Neuron to Reduce It yet Preserve LLM Capability](https://arxiv.org/abs/2612.36559)

**<font color=#1a73e8>作者：</font>** Zeyu Zhang, Yutong Ke, Yansu Wang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) have demonstrated remarkable progress in various domains, but their increasing capabilities have also introduced various safety concerns. One such concern is verbatim memorization, which can lead to serious risks of privacy and copyright problems. Although previous studies have investigated the mechanisms underlying verbatim memorization and proposed corresponding mitigation strategies, methodological limitations have led prior studies to focus primarily on attention-related components, which in turn has motivated mitigation strategies that can induce excessive repetitive text generation. In this work, we revisit verbatim memorization from the perspective of FFN neurons using a mechanistic interpretability approach. We propose "V-NERVE", a novel framework that systematically identifies a single neuron called V-Neuron. Intervening on this single neuron is sufficient to substantially reduce the degree of verbatim memorization in model outputs across semantically distinct datasets, while also controlling repetitive text generation and preserving LLM capability. While reducing verbatim memorization by over 70% across five models, our method increases LAMBADA perplexity by only 9.6% on average, 4 times lower than 37.9% given by existing SOTA attention-based intervention, and generates 2-5 times fewer repetitive tokens across datasets.

---


### 131. [MedTrace: Step-Verifiable Data and Reinforcement Learning for Medical Image Reasoning](https://arxiv.org/abs/2612.36561)

**<font color=#1a73e8>作者：</font>** Yifan Lu, Haolin Yang, Ziyun Zou 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reinforcement learning with verifiable rewards (RLVR) has advanced medical vision-language models (Med-VLMs), yet outcome-only supervision leaves intermediate visual reasoning unverified. Reliable diagnosis demands a rigorous clinical trajectory before reaching a conclusion; collapsing this multi-step process into a single scalar reward allows correct answers to mask severe visual hallucinations while leaving errors untraceable. In this work, we introduce MedTrace, a family of Med-VLMs built upon Qwen3.5 and trained via step-grounded reinforcement learning. Specifically, we decompose each response into reading steps, from the examination and the findings in each image to the conclusion, verify each step against existing image annotations, and credit the resulting reward only to the step that earned it, turning ordinary annotations into process supervision without reference reasoning traces. Existing annotations, however, are scattered across heterogeneous formats and rarely cover multi-image questions. We therefore construct MedTrace-Data, which unifies them into step-level references and composes multi-image, multi-slice, and knowledge-intensive queries whose references are known by construction. Scaled to 4B and 9B and extended via MedTrace-Next (reasoning-oriented curation and second-stage RL), our models excel across single- and multi-image regimes: \textbf{MedTrace-9B} reaches 62.6\% on MedFrameQA, while MedTrace-9B-Next achieves the highest average across six benchmarks. Under the same Stage~1 data and training budget, MedTrace leads five answer-level and two step-level RL baselines by 1.00 to 3.14 percentage points on the six-benchmark average.

---


### 132. [Can We Merge Multiple MLLMs for Comprehensive Earth Observation? A Benchmark of Model Merging in Remote Sensing](https://arxiv.org/abs/2612.36568)

**<font color=#1a73e8>作者：</font>** Qingyu Li, Lichao Mou  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recent multimodal large language models (MLLMs) have achieved remarkable progress in the general domain, motivating their adaptation to Earth observation (EO). However, real-world EO missions often require comprehensive capabilities across diverse tasks. Retraining a unified EO MLLM is computationally expensive and difficult to scale, while maintaining multiple specialized models increases storage, memory, maintenance, and deployment costs. In this context, model merging offers a promising alternative by integrating multiple specialized models into a single model without retraining from scratch. Despite rapid progress in natural language processing and computer vision, the effectiveness of model merging for EO MLLMs remains largely unexplored. In this work, we present the first systematic study of model merging for EO MLLMs in the parameter-efficient setting. We construct a new benchmark consisting of 12 EO image-language understanding datasets organized into two groups: a Resolution Set (EO-Res) covering six spatial resolutions from 30 m to 0.01 m, and a Modality Set (EO-Mod) covering six data modalities, including optical imagery, synthetic aperture radar (SAR) imagery, infrared imagery, OpenStreetMap maps, normalized digital surface model (nDSM), and street-view imagery. For each base MLLM, we independently fine-tune 12 LoRA adapters and conduct a systematic evaluation of representative merging techniques across three spaces: Full, KnOTS, and Core. Across different backbones, our findings indicate that while EO model merging is achievable, it proves substantially more challenging than its general-domain counterpart. Overall, this work provides the first benchmark and empirical study of model merging for EO MLLMs, offering practical insights into when and how unified EO model deployment through merging can succeed.

---


### 133. [Why Can More Uncertain Language Models Generate Less Diverse Outputs?](https://arxiv.org/abs/2612.36575)

**<font color=#1a73e8>作者：</font>** Hangyu Liu  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Increasing token entropy is a common way to encourage exploration in on-policy RL, yet it does not guarantee more diverse rollouts. The reason is that local randomness is not global diversity: when effective memory is limited, next-token prediction becomes more uncertain (higher token entropy), but long-range correlations weaken. Without cross-token consistency, local lexical fluctuations average out over a sequence, making word frequencies more similar across responses. In a two-source Bernoulli mixture, we prove that response-level word-frequency variance can vanish even as excess cross-entropy per token approaches zero. Experiments on Pythia-160M and Pythia-410M confirm this effect: limiting context to 16 tokens raises mean next-token entropy on shared prefixes, yet reduces function-word frequency variance across free-generated rollouts -- with weaker cross-segment covariance accounting for 76% and 70% of the respective declines.

---


### 134. [OmniZPD: Token Compression via Policy Optimization and Self-Distillation for Omni-Modal Reasoning](https://arxiv.org/abs/2612.36580)

**<font color=#1a73e8>作者：</font>** Naiming Liu, Zhiheng Wu, Weixiang Xu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Omni-modal large language models (OmniLLMs) suffer from high inference costs due to dense audio-visual token redundancy. Existing token compression methods often discard reasoning-critical evidence, as sparse final-answer rewards fail to supervise intermediate thinking processes. We propose \textbf{OmniZPD}, an efficient compression framework integrating policy optimization and self-distillation. OmniZPD features a unified, ratio-conditioned selector that jointly evaluates audio-visual token importance based on queries, compression budgets, and local cross-modal contexts. Keeping the backbone frozen, we optimize the selector using a bounded reward that combines task correctness with self-distillation feedback, enforcing consistent reasoning predictions between full and compressed inputs. At inference, a single trained selector deterministically prunes tokens and flexibly adapts to varying retention budgets without retraining. Experiments across multiple omni-modal reasoning benchmarks show that OmniZPD significantly outperforms existing baselines, achieving a 2.79x prefill speedup while retaining 91.8\% of the full-input accuracy with merely 20\% of audio-visual tokens.

---


### 135. [One Model, Two Roles: Integrating Input Moderation into Conversational Language Models](https://arxiv.org/abs/2612.36593)

**<font color=#1a73e8>作者：</font>** Çağrı Yeşil  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Deployed large language models (LLMs) are usually protected by a separate guard model that classifies each request before the assistant answers. This dual-model design introduces additional memory requirements, inference computation, and operational complexity, as both networks must be deployed and maintained. We ask whether one model can do both jobs. We fine-tune Qwen3-1.7B to begin every response with a short safety tag, <safety>safe|unsafe</safety>, that classifies the user's request, followed by its normal answer. To preserve the assistant's original response behavior, we employ self-distillation by using responses generated by the base model as training targets. This encourages the fine-tuned model to retain the original model's response patterns while learning the additional safety-classification task.
We compare the tagged model with a classification head, tag-only fine-tuning, a prompted zero-shot classifier, and refusal-based detection, all based on the same Qwen3-1.7B model. The trained systems use the same Aegis 2.0 training examples. We use a non-inferiority test on F1 with paired bootstrap intervals over three seeds. On the Aegis 2.0 test set, the tagged model reaches an F1 of 0.853 and an AUROC of 0.920, against 0.865-0.871 and 0.932-0.938 for the dedicated classifiers, and its F1 is non-inferior to both at a three-point margin. Most of the remaining difference is in recall (1.7-2.7 points lower), while precision is nearly unchanged. On XSTest it flags 29% of safe but sensitive-sounding prompts, compared with 42-44% for the dedicated classifiers. General capability is largely preserved: IFEval is unchanged (0.665 against 0.664) and GSM8K drops by 1.3 points. These results suggest that a unified assistant-and-guard architecture can reduce the model-serving footprint while maintaining competitive safety detection performance, although a modest recall gap remains.

---


### 136. [BBM: Brain-Body Models for Real-Time Embodied Intelligence](https://arxiv.org/abs/2612.36600)

**<font color=#1a73e8>作者：</font>** Haoran Lv, Yongchang Yu, Manqin Wang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Autoregressive language models condition on a fixed input per turn and define no distribution over whether to act at a given moment. End-to-end embodied models couple cognition and motor control: action-space changes may require retraining, and running the full model on every observation slows response. We address both by organizing computation and learning by physical time scales: semantic decisions span sub-second to tens of seconds across devices, motor control needs millisecond, mechanism-specific feedback, and each receives learning signals at a different rate. We introduce the Brain-Body Model (BBM), separating a cloud brain from edge bodies across a single timestamped, full-duplex event stream. Its main loop, the cerebellum, is a clock-driven decoder reading the active window and retrieved memories each tick to model a distribution over action sets: the empty set means silence, deferring to slow reasoning is a symbol in the same output space, and outcomes return asynchronously as events. The cerebrum (slow reasoning) and hippocampus (memory) share the same parameters. Bodies close control loops locally and learn continually during execution, leaving the brain unchanged as bodies attach, swap, or become skilled. Initialized from a 35B-class multimodal language model, our reference implementation realizes part of BBM (implemented and design parts are marked). With only the cerebellum at 1 tick/s, all 420 silent ticks of 450 yield legal action sets within one period at 0.6 s median latency (the 30 deferral ticks are illegal without the slow path). Connected to an event-level simulated phone and a simulated arm, one brain completes 30/30 trials each of mid-flight stopping and pre-attachment instructions; alone, a body raises new-scene grasp success from 64.6% to 99.7% in 144 executions.

---


### 137. [Is Optimal Status Enough? Incremental Polyhedral Diagnostics for Optimization Modeling with LLMs](https://arxiv.org/abs/2612.36606)

**<font color=#1a73e8>作者：</font>** Qing-Yuan Shi, Congcong Bo, Zhi-Hui Zhan  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> A solver can return OPTIMAL for a wrong optimization model. Existing large language model (LLM) methods assemble complete scripts in text space and check only the terminal status, missing silent errors and failing to localize faulty constraints: 71.4% of zero-shot failures return a wrong finite optimum, and iterative repair fixes none of them. We introduce OR-Kernel, a training-free kernel that shifts diagnostics from text review to the polyhedral structure of the evolving model. From a base skeleton and constraint plan, OR-Kernel pushes blocks onto a live push/pop stack and uses standard solver queries (LP cut margins, extreme rays, and irreducible inconsistent subsystems) for local repair. An event-driven gate triggers terminal auditing only on formal alerts (Big-$M$ bleed, non-convex cones, or missing integrality), with a no-regression guard preserving valid solutions. Across eight benchmarks and six LLMs, OR-Kernel (1) reaches 82.1% Macro and 85.5% Micro Pass@1 on DeepSeek-V4.1-Flash, outperforming all baselines; (2) uses 1.16x output tokens while skipping terminal audit calls on 83.9% of instances; and (3) improves six backbones by +6.0 to +15.9 Macro points, with Qwen3.5-9B matching fine-tuned SIRL (32B).

---


### 138. [Flattened or Caricatured? Grounding LLM Social Simulators in Cross-Event Behavioral Habitus](https://arxiv.org/abs/2612.36631)

**<font color=#1a73e8>作者：</font>** Zou Li, Jinzhi Liao, Hao Guo 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> LLM social simulators are used to anticipate how an online crowd reacts to a rumour. In real rumour events, the share of doubting comments can snowball from low to high, a rise often started by habitual skeptics (users who doubted in earlier events). Compared with the same real users, LLMs given a profile flatten the doubt gap between habitual skeptics and others, while those reading past comments caricature it. Simulated crowds doubt too early, damping the snowball or overshooting it once official posts enter the stream. HabitusSim learns each user's habitus (a durable tendency to act) from past events, feeds it to an LLM agent as soft tokens and calibrates the agent to observed group doubt rates. On held-out events it beats LLM-agent and frontier simulators on all seven crowd metrics (trajectory error 0.165 against 0.276) and puts the doubt in the right agents. Replacing the 5% most skeptical agents lowers crowd doubt, unlike a random 5%, and at 10% the untouched agents doubt 6.7% less.

---


### 139. [Simulate, Critique, Refine: VLM-Guided Physical Property Estimation for 3D Assets](https://arxiv.org/abs/2612.36639)

**<font color=#1a73e8>作者：</font>** Ruiping Chen, Wang Zhao, Ying Shan 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Assigning plausible physical properties to 3D assets is essential for realistic simulation. Vision-language models (VLMs) can estimate material properties from appearance, but their one-shot predictions often lack physical grounding. We propose Simulate, Critique, Refine, a framework that uses simulation videos to refine physical property estimates. A VLM predicts the initial parameters and selects a physical probe, such as free fall, compression, or collision. It then reviews the resulting videos, revises the estimates under probe-specific update constraints, and selects the next probe. On 113 SOPHY assets with fixed contact friction, refinement reduces mean annotation errors for Young's modulus, density, and Poisson's ratio by 17.4%, 9.5%, and 9.7%, respectively, relative to the VLM's one-shot estimates. Refinement also reduces errors from random initializations. Eight rounds of text-only self-reflection improve none of the three mean errors.

---


### 140. [CoverKG: Coverage and Compactness Dual Rewards for Knowledge Graph Extraction](https://arxiv.org/abs/2612.36662)

**<font color=#1a73e8>作者：</font>** Wenzhuo Fan, Xintong Li, Yaoze Zhang 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Knowledge-graph-based retrieval-augmented generation relies on an LLM extractor to build a graph index, the quality of which directly governs retrieval effectiveness and storage efficiency. Yet existing methods supervise the extractor only through downstream QA accuracy. This sparse, end-to-end signal cannot diagnose whether failures arise from insufficient semantic coverage or from redundant extractions that introduce noise into this http URL introduce CoverKG, a framework that characterizes index quality through two complementary objectives, namely coverage and compactness, and converts this characterization into a construction-time training signal that can be computed for every source chunk and used to optimize the extractor with reinforcement this http URL aligns the source sentences with the extracted graph elements to pinpoint missing semantics at the sentence level. Compactness evaluates each element's marginal contribution relative to the other elements in the same extraction, directly penalizing redundancy. A composite reward balancing both objectives drives policy optimization. The framework is readily applicable to the graph construction stage of various graph-based RAG this http URL across multiple graph-based RAG pipelines and QA benchmarks show that, even under the same downstream evaluation protocol as prior work, extractors trained with CoverKG consistently achieve higher accuracy with more compact graph indices, demonstrating that per-chunk, dual-objective supervision at index construction time yields both more effective retrieval and more efficient storage.

---


### 141. [ProCon: Visualizing Argument-Based Group Preferences for Decision Support](https://arxiv.org/abs/2612.36672)

**<font color=#1a73e8>作者：</font>** Sebastian Lubos, Alexander Felfernig, Thi Ngoc Trang Tran 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Group decisions in public and organizational settings often rely on input from multiple stakeholders, who express support or opposition to a suggested solution by articulating reasons, concerns, and evidence in free text. These stakeholders form a group whose preferences must be understood and addressed by decision-makers. While traditional preference aggregation methods combine votes into collective outcomes, they offer limited support for understanding detailed preference structures prior to decision-making. In practice, similar positions, for example, opposing a suggested solution, may stem from fundamentally different underlying concerns. Without insight into these aspects, decision-makers may overlook opportunities to adapt proposals to better accommodate diverse preferences. To address these aspects, we introduce ProCon, an interactive system that models, visualizes, and explains group preferences by analyzing raw stakeholder arguments. It explicitly highlights which aspects stakeholders agree or disagree on, and which minority positions exist, to help identify the hidden profile. ProCon uses large language models (LLMs) to analyze group viewpoints and presents their preference structures in an interactive user interface without disclosing individual preference information. We demonstrate ProCon's feasibility to support preference comprehension through a between-subjects user study.

---


### 142. [GubRAG: Graph-Unified Bridge for Retrieval-Augmented Generation in Process Industry Settings](https://arxiv.org/abs/2612.36676)

**<font color=#1a73e8>作者：</font>** Zahra Bayramli, Elvin Mammadov, Ilhama Novruzova 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Domain-specific chatbot applications have gained popularity since Retrieval-Augmented Generation (RAG) has enabled effective question answering over proprietary corpora. However, standard RAG struggles with queries requiring structured knowledge retrieval, such as traversing equipment hierarchies, identifying asset connections, or aggregating specifications across process streams. We present GubRAG, a hierarchical retrieval architecture that integrates a domain-specific knowledge graph as both a structured retrieval source and a search filter. We compare static and dynamic agentic workflows across four open-weight large language models. On GuBench, a benchmark of expert-validated question-answer pairs spanning five query categories, GubRAG achieves 91.7% overall accuracy with hierarchical hybrid retrieval contributing 23.4 percentage points on top of knowledge graph-integrated RAG. We additionally contribute a lightweight document processing pipeline with customized table extraction at significantly lower computational overhead. Our findings highlight that bridging structured knowledge graphs with RAG is highly beneficial for engineer-facing question answering in process industry settings.

---


### 143. [Title Anchors Help, Tested Co-occurrence Edges Do Not: A Component Analysis of LLM-Free Entity Graphs on Wikipedia Multi-Hop Benchmarks](https://arxiv.org/abs/2612.36692)

**<font color=#1a73e8>作者：</font>** Yawar Azad  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Graph-based retrieval for multi-hop question answering often builds entity graphs with large language models (LLMs). We ask which components of an LLM-free passage-entity graph, built from named-entity mentions and walked with personalized PageRank from dense seeds, improve retrieval. We tested topic-conditioned co-occurrence nulls for edge selection in simplified all-null synthetic corpora at a nominal false-discovery rate (FDR) of 0.10. After tuning on 3,000 previously evaluated questions, we fixed the configuration, recorded its cryptographic hash and ran it once on 3,000 new questions from the 2WikiMultiHopQA, HotpotQA and MuSiQue development splits. A transfer test used MultiHop-RAG news, whose passages are not titled by entities. The nulls failed to control the FDR when plugged in (0.33), when the number of topics was misspecified (0.18-0.22) and when documents were duplicated (0.95). The walk raised macro Recall@5 from 70.3 to 80.4 (+10.08 points, 95% CI [9.23, 10.92]), with gains on every dataset; a dense-BM25 hybrid and LinearRAG, run afterwards, both trailed it. Title anchoring, which links an entity mention to the passage titled by that entity, added 4.27 points, whereas entity-entity edges changed Recall@5 by a negligible -0.16 points. With a 7B open reader, exact match rose from 34.2 to 40.6. On news, the walk changed Recall@5 by -3.32 points and BM25 was strongest. LLM-free entity walks help on entity-titled corpora, through both the walk and title anchors, but are not a general addition to dense retrieval.

---


### 144. [How Quiet is an Ant Pissing on Cotton? Metaphor, Creativity and Semantic Emergence in J-Space](https://arxiv.org/abs/2612.36712)

**<font color=#1a73e8>作者：</font>** Yair Neuman  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> The idea of metaphor as mapping has been challenged by emergentist theories, proposing that metaphors creatively generate meaning rather than map pre-established attributes from a source domain. This paper introduces J-space, a recently identified latent workspace in large language models, as a novel platform for studying this emergence. Limited to an in-depth analysis of a few literary metaphors, I analyze the concepts activated by a metaphor's source and target domains, alone and in combination, against those activated by the complete metaphor. The analysis provides an illustrative proof of concept for the benefits of using J-space for studying emergent properties of literary metaphors. The paper's contributions are in suggesting that interpretability tools developed to understand large language models' internal computation can be used for metaphor analysis, in illustrating the use of such a tool, and in proposing a new measure, metaphorical residue, to quantify the degree of metaphorical semantic emergence. The paper is explicit about its exploratory status and limited scope.

---


### 145. [Removing Shortcuts Is Not Enough: Auditing Graph Reasoning](https://arxiv.org/abs/2612.36721)

**<font color=#1a73e8>作者：</font>** Farizeh Aldabbas, Hossam Elsafty, Rafet Sifa  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Reasoning benchmark accuracy can overstate intended ability when simpler rules recover the labels. We audit synthetic Controlled Chain-Following (CCF) tasks for task validity, held-out acquisition, and controlled extrapolation, and separately test label sufficiency on an exploratory slice of a published graph benchmark. In original CCF, the target is the only entity occurring once; a parameter-free counting rule reaches 100% without following edges, and distractor probes that break this cue drop checkpoint accuracy to 21-50%. A controlled two-hop task that rules out count-only solutions is acquired in all five seeds by both learned-absolute and rotary encodings. On a larger task, auxiliary edge supervision raises acquisition passes from 2/5 to 5/5 (learned) and 4/5 to 5/5 (RoPE), yet accuracy still falls from near 100% at query distance 2 to 24-32% at distances 3-4 with graph size and positions fixed; a post-hoc reuse of the matched-ablation checkpoints finds no reliable extrapolation benefit from the auxiliary loss there, and doubling encoder depth helps learned positions but hurts RoPE sharply. On the connected NLGraph cycle-detection slice, node and edge counts recover all 191 test labels - a valid algorithm, not an annotation artifact - and a four-fold token-budget increase removes most LLM output truncation but still leaves step-by-step accuracy near the constant-answer baseline. The same two LLMs also show strong prompt sensitivity on CCF (82-96% step-by-step vs. 1-25% direct at distance 4). These findings underscore the need to distinguish task validity, acquisition, extrapolation, and evaluation protocol when interpreting benchmark scores.

---


### 146. [CS-OPD: On-Policy Distillation with Calibrated Set Supervision](https://arxiv.org/abs/2612.36722)

**<font color=#1a73e8>作者：</font>** Bingxiao Wu, Lei Ye, Tao Wu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Sampled-token negative feedback in on-policy distillation (OPD) suppresses teacher-disfavored actions without specifying which alternatives should receive probability or how much they should receive. We introduce CS-OPD, which reformulates negative feedback as calibrated set supervision for directed probability redistribution. Our diagnostics reveal that uncalibrated mass targets are sensitive to teacher concentration, while adding within-set teacher matching improves conditional fit yet lowers task accuracy. CS-OPD adapts the teacher reference to the student's local score scale, selects under-supported teacher candidates, and matches their collective probability through a Bernoulli objective. The student retains freedom over within-set allocation, while positive feedback continues to reinforce sampled tokens. We establish an information-projection interpretation and derive an exact relationship between the local logit-gradient $L_1$ norm and the residual mass gap. Across two Qwen3 Base students and four mathematical reasoning benchmarks, CS-OPD outperforms Vanilla OPD on every benchmark for both students and achieves the highest four-benchmark average among the compared systems. Without supervised warm-start, absolute average-accuracy gains over Vanilla OPD reach 4.82% at 1.7B and 14.11% at 0.6B.

---


### 147. [NeuroVQA: Brain-Inspired Multimodal Proof Magnification for Knowledge-Based Visual Question Answering](https://arxiv.org/abs/2612.36725)

**<font color=#1a73e8>作者：</font>** Qirui Wang, Yiding Sun, Dongxu Zhang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Knowledge-based visual question answering (KB-VQA) requires MLLMs to combine fine-grained visual evidence with external knowledge. As their parametric knowledge grows, the bottleneck increasingly shifts from retrieving more evidence to using the answer-bearing proof already available. Our empirical finding shows that attention in frozen MLLMs localizes textual and visual proof at systematically different decoder depths: textual signals peak in middle-to-late layers, whereas visual signals peak later. Inspired by cortical magnification, we propose NeuroVQA, a training-free inference method that uses attention from validated modality-specific layers to tag important sentences and adaptively zoom query-relevant image regions while preserving the full textual context and visual field. Experiments on Encyclopedic-VQA and InfoSeek with Qwen3-VL and InternVL-3.5 backbones show that NeuroVQA achieves consistent gains over strong retrieval-augmented baselines.

---


### 148. [Compact Visual Guidance: Efficient Multimodal Skills for Laboratory Perception](https://arxiv.org/abs/2612.36730)

**<font color=#1a73e8>作者：</font>** Feifei Chen, Tong Tong, Haochen Han 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Self-driving laboratories (SDLs) depend on visual perception to recognize operator actions and cellular states, yet these judgments hinge on fine-grained, protocol-specific cues that general-purpose vision-language models (VLMs) often miss without task context. Task-specific visual examples offer a training-free remedy, but repeatedly supplying references as separate images incurs substantial input cost. We introduce Compact Visual Guidance (CVG), an input-efficient multimodal skill that organizes labeled visual references into compact, reusable pages through grid packing, resolution scaling, and bounded pagination to improve the trade-off between recognition accuracy and input efficiency. These pages are constructed once per skill, independently of individual queries, and reused across subsequent queries. Experiments on four laboratory perception benchmarks show that CVG substantially reduces input-token usage while achieving higher recognition accuracy in multiple model-dataset settings. Further analysis reveals that reference presentation can alter class prediction tendencies in model-dependent ways. These findings highlight visual reference presentation as an important design dimension for efficient, reusable multimodal skills in laboratory perception.

---


### 149. [BASH@GermEval Shared Task 2026: Transformer Ensembles for German Harmful Content Detection in Social Media](https://arxiv.org/abs/2612.36733)

**<font color=#1a73e8>作者：</font>** Max Krüger, Patrick Gustav Blaneck, Christian Rene Thelen 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Harmful content detection in social media is important for supporting moderation and the empirical analysis of online political communication. In German social media, such detection remains challenging because calls to action (C2A), attacks on the liberal democratic basic order (DBO), violence-related content (VIO), and defamatory offenses (DEF) can be expressed indirectly and can be ambiguous. We present team BASH's approaches to the GermEval 2026 Shared Task on Harmful Content Detection in Social Media, using fine-tuned ModernGBERT, Qwen2.5-7B, GBERT-Large, and LLäMmlein-1B models combined with ensembling methods and task-specific lexical features. Across our submissions, our best macro-F1 scores were 0.88 (C2A), 0.65 (DBO), 0.45 (VIO), and 0.79 (DEF). These results suggest that fine-tuned ensembles of German-capable transformer models provide a practical strategy for harmful content detection in German social media.

---


### 150. [Experts, Generalists, or Distillation? Reinforcement Learning Post-Training Recipes for Planning](https://arxiv.org/abs/2612.36734)

**<font color=#1a73e8>作者：</font>** Augusto B. Corrêa, Luckeciano C. Melo, André G. Pereira 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> LLMs have recently improved in their planning capabilities. The biggest improvements have occurred since reasoning models came into play. However, the reason for this improvement is not fully understood. Training recipes used for frontier models are rarely available to the public, and their data mixtures are often kept secret. In this paper, we present empirical results with open-weight models to better understand how LLMs can improve their planning capabilities. We focus on reinforcement learning (RL) post-training, the training stage most frequently credited with improvements in reasoning tasks for LLMs. We study three different recipes for RL post-training. First, we study its use for training expert models, where one model is trained for a single domain. This is analogous to the most common approaches in planning, where we try to learn a heuristic function, a policy, or another source of knowledge targeted to a single domain. Second, we analyze the possibilities of training generalist models that are trained over multiple domains at once. Lastly, we study the recent multi-teacher on-policy distillation (MOPD) approaches. The idea is to combine the two previous approaches: we first train expert domain models and then we distill these models into a single generalist model. We run an empirical study of these three recipes on domains of the IPC 2023 Learning Track using two open-weight models, Gemma 4 E4B and Ministral 3 3B Reasoning. In our results, both the generalist and the distilled models outperform the experts across all tested comparisons, including when normalizing for compute and the number of training updates. Between the two, MOPD offers a low-cost way to unify existing experts while preserving shorter reasoning traces, while joint RL post-training generalizes further, especially on larger tasks and fresh unseen domains.

---


> [!TIP]
> 当前位于：**101-150**（第 3/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | **101-150** | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-261](./part-06.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
