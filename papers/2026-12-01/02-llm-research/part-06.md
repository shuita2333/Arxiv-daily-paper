# 🧠 大模型相关研究 | 2026年12月01日

> 本类共 **436** 篇论文：已确认 **411** 篇，待复核 **25** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**251-300**（第 6/9 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | **251-300** | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-436](./part-09.md)

---

### 251. [HumanCtrl-Bench: Evaluating Controllability in Human-Centric Audiovisual Generation and Editing](https://arxiv.org/abs/2611.36824)

**<font color=#1a73e8>作者：</font>** Xiyang Li, Tengjie Li, Tao Liu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Human-centered content production needs to reuse recognizable characters and voices while changing dialogue, actions, and scenes. This requires models to selectively control appearance, performance, and speech, bind changes to the intended actors, and preserve specified source content. Existing benchmarks do not comprehensively assess human controllability across reference-conditioned generation and source-video editing, particularly attribute transfer, actor binding, and source preservation. We introduce HumanCtrl-Bench, covering eight generation and editing families with 606 cases: 298 single-subject and 308 multi-subject instances with explicit reference roles, dialogue assignments, and editing scopes. We evaluate 3,030 outputs from five models through task-condition measurements, multimodal large language model (MLLM) evaluations, and quality estimators. Wan 3.0 ranks first by overall mean rank in both task-condition measurements and MiMo-based MLLM assessment on their respective comparable subsets. Kling 4.0 leads several visual quality and audio production quality estimators.

---


### 252. [More Informed Teachers, Less Reliable Supervision: An Empirical Analysis of Privileged On-Policy Distillation for Retrieval-Augmented Generation](https://arxiv.org/abs/2611.36826)

**<font color=#1a73e8>作者：</font>** Shaoping Huang, Chenhui Hu, Zhuoran Jin 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> On-policy distillation (OPD) trains a student by asking a teacher to score the student's own generated response. Privileged OPD additionally gives the teacher gold answers or supporting evidence, with the natural expectation that more information yields better supervision. Unlike supervised fine-tuning, however, OPD updates the student's sampled tokens rather than the teacher's answer. We uncover a counterintuitive phenomenon: a more informed teacher can produce less useful OPD supervision. Across three complete development sets and three seeds, adding gold evidence does not reliably improve OPD; on HotpotQA, it reduces F1 by 2.05 under otherwise matched conditions. We explain this reversal through reachability, projection, and compatibility. The more informed teacher selects correct responses more often yet can assign incompatible credit to their answer tokens. Matching the answer sequence scored by OPD and supervised fine-tuning contracts 93.8--99.3% of their layer-wise gradient-coherence gap across four datasets. Matched interventions show that reward rescaling alone is insufficient. Answer-space projection and answer-aware selection help only when they target the active bottleneck. Overall, the supervised sequence links teacher knowledge to student learning and determines whether privilege yields useful OPD updates.

---


### 253. [Description-Guided Intermediate Representations: Synthesizing Schemas for Smart Home Automation](https://arxiv.org/abs/2611.36829)

**<font color=#1a73e8>作者：</font>** Hyeongnam Jang  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> SmartThings, Samsung Electronics' smart home platform with hundreds of millions of registered users, provides automations called routines that execute actions when specified conditions are met. We develop a library that converts natural-language requests into these routines. We automate its design with a high-performance LLM, iteratively refining it for a separate LLM that generates routines in the service. The platform's JSON requires complex nesting and explicit value types that LLMs often generate incorrectly. An intermediate representation (IR) can express behavior more simply. However, designing its schema from routine JSON can reproduce that complexity, leaving LLMs with complex structures to generate. We propose Description-Guided IR. We generate natural-language descriptions from requests and paired routine examples, preserving behavior while excluding the platform's JSON structure. Requests and descriptions guide automatic design of the IR's format and semantics. Conversion code transforms LLM-generated IR into final routines. RoutineGen Refiner implements this process, evaluating routines from the service LLM and incorporating failure analysis and developer review. The library is deployed in SmartThings Pet Care Assistant. With the same service LLM, mean offline accuracy was 98% with Description-Guided IR, 95% with IR designed from routine JSON, and 85% with direct generation without IR.

---


### 254. [A2Optimizer: Accelerating Time-to-Efficiency of LLM Serving with Agents](https://arxiv.org/abs/2611.36831)

**<font color=#1a73e8>作者：</font>** Taekwon Lee, Kyoungho Jeun, Hyeseong Kim 等 15 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Serving large language models (LLMs) efficiently is a recurring, time-critical optimization problem: each new model, hardware platform, and workload reopens the search for the serving configuration and code that maximize tokens per GPU under a latency objective. We call the time this search takes to reach a competitive operating point the time-to-efficiency of a deployment. The search is increasingly delegated to AI coding agents, yet writing code is no longer what limits time-to-efficiency. Every optimization candidate must be benchmarked end to end on GPUs that could otherwise serve traffic, and new candidates for coding agents cannot start until these benchmarks finish. This paper presents A2Optimizer, an Agentic AI based serving-stack Optimizer that shortens time-to-efficiency by removing most of this GPU benchmarking from the optimization loop. A2Optimizer couples coding agents with A2Sim, our performance simulator, which serves as a surrogate for the target LLM serving infrastructure. Most candidates are thus evaluated in simulation on CPUs, and GPUs are needed mainly for validation, which lets A2Optimizer substantially reduce time-to-efficiency compared with a baseline agent loop for optimizing LLM serving.

---


### 255. [Token Tells: Prompt Tokens That Copy a Steering Vector Need Its Direction](https://arxiv.org/abs/2611.36832)

**<font color=#1a73e8>作者：</font>** Aniket Ghosh, Mohamed Amine Merzouk, Adam Oberman  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We introduce token steering, a search for a few prompt tokens (a slot) that make an unmodified language model behave like a modified one, and a route test, which removes the modification's direction from the model and rescores the slot. On gemma-2b-it, Llama-3-8B-Instruct and Yi-6B-Chat, three searched tokens make the model refuse harmless requests, and removing the refusal direction takes all $62$ slots we judged to $0.004$ or less on a harm-grounded judge, while removing a random direction does not. Plain instructions depend on the direction only partly: on Llama-3-8B-Instruct, instructions that state a harm reason keep most of their harm-grounded refusal without it. Slots that imitate a Spanish SAE feature, a Spanish steering vector, function vectors, a French backdoor and an evil persona vector also need their direction, and for all but the persona plain instructions need it too. Refusal moves between models through text alone: slots searched against a steered model's saved replies teach it across model families, and slots pasted unchanged into other models, one of them ten times larger, act through the receiving model's own refusal direction and, where they transfer, give more harm-grounded refusal than a plain instruction to refuse. Given examples of a backdoor firing, the word that independent searches share is a true trigger word for eight of twelve backdoors, and searching against refusal metrics shows what they miscount: a harm-grounded judge reads $0.806$ on declines of material that a slot injects, where hand labels give $0.442$.

---


### 256. [SpatialToM: Modeling Multi-Agent Theory of Mind for Embodied Spatial Intelligence](https://arxiv.org/abs/2611.36849)

**<font color=#1a73e8>作者：</font>** Han Yin, Yining Hong, Jiageng Liu 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Spatial intelligence is not merely egocentric, but fundamentally intersubjective: it emerges where our perceived world and the unseen worlds of other agents seamlessly interlock. We introduce SpatialToM, a benchmark for embodied spatial theory of mind, where agents must reconstruct others' mental states from spatial perspectives, observation histories, and goal-directed actions. SpatialToM organizes 14 task types into three hierarchical tiers: (L0) Perception, reasoning about perspective and visibility; (L1) Cognition, attributing and integrating others' knowledge and beliefs; and (L2) Action, leveraging these inferences for guidance and multi-agent coordination. Built in VirtualHome, SpatialToM comprises 1,172 questions grounded in agents' distinct perceptual, cognitive and active experiences. Evaluation of state-of-the-art VLMs reveals that explicit memory and denser observations offer selective gains in spatial grounding and knowledge attribution, but remain vulnerable to perceptual errors and belief reconstruction failures. Oracle physical records improve accuracy from 61.1% to 87.1%, yet models still struggle with belief uncertainty, spatial-temporal reasoning, and collaborative actions. These findings expose a gap between perceiving the world and understanding the minds that inhabit it.

---


### 257. [HandContextLLM: Task-Aware Evidence Selection for Continuous Hand-Task Understanding and Forecasting](https://arxiv.org/abs/2611.36854)

**<font color=#1a73e8>作者：</font>** Chiyue Wang, Dong She, Yang Gao 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Interactive wearable agents operating in continuous hand-object tasks must infer not only the current motion, but also its position in the task flow and the likely next action. In this setting, the relevant evidence is query-dependent: current-action understanding, task-stage localization, and next-action forecasting may require different sensor and contextual inputs. We present HandContextLLM, a sensor-language model for continuous hand-task understanding and forecasting. The model combines IMU/sEMG sensor encoders, predicted rolling memory built from its previous outputs, and a frozen Task-Aware Context Selection policy that selects task-relevant evidence according to the query role. We evaluate HandContextLLM on HandContext, a benchmark constructed from self-collected multimodal wearable data and covering current-action understanding, task-stage localization, and conditional next-action forecasting. The results indicate that predicted memory helps recover task progress, sEMG provides useful cues for conditional forecasting, and task-aware evidence selection improves aggregate headline performance relative to fixed input configurations. These findings support sensor-language designs that treat evidence selection as part of task-level context reasoning rather than as a fixed preprocessing choice.

---


### 258. [OpenTableRAG: Open-Domain Table Question Answering over Enterprise-Scale Database through Interactive Reasoning](https://arxiv.org/abs/2611.36856)

**<font color=#1a73e8>作者：</font>** Yu-Hsuan Lin, Tzu-Hsuan Chou, Chun-Nan Chou 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> The applicability of existing open-domain table question answering (OTQA) methods to large production databases remains uncertain. We investigate OTQA in a financial data platform where full-table exports are prohibited, and SQL execution is resource-constrained. We propose OpenTableRAG, extending TableRAG from closed-domain to open-domain table question answering under platform constraints. Evaluated on real user queries over production tables, OpenTableRAG improves test-set accuracy over the Top-1 setting by more than 40 percentage points with both GPT-6.1 Terra and Qwen3.8-27B. The results demonstrate the feasibility of OTQA over enterprise-scale databases.

---


### 259. [Reducing Hallucinations in Multimodal LLMs with Modality-Aware Sparse Autoencoders](https://arxiv.org/abs/2611.36866)

**<font color=#1a73e8>作者：</font>** Zhongyuan Liang, Thomas Hartvigsen, Irene Y. Chen 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multimodal large language models (MLLMs) often hallucinate visual content absent from input images. Preference optimization is a common post-training approach to mitigate hallucinations, but existing preference signals often rely on LLM judges that can favor linguistic style over visual grounding. We thus introduce Modality-Aware Sparse Autoencoders (MA-SAE), an SAE architecture that separates vision-specific, text-specific, and cross-modal features to provide a visual grounding signal for preference labeling. By isolating modality-specific patterns, such as hedging and stylistic scaffolding, MA-SAE learns interpretable cross-modal features from which we derive a grounding score measuring how well a response is supported by the image. Using its grounding score for preference labeling, MA-SAE substantially reduces hallucinations under Direct Preference Optimization (DPO), consistently outperforming LLM-as-Judge and other preference-labeling methods across three MLLM backbones and three benchmarks. The grounding signal further transfers to mDPO and on-policy preference tuning, where MA-SAE achieves strong overall performance. Further analysis shows that MA-SAE learns more coherent and better-aligned cross-modal features than existing SAE baselines, achieving the best performance across five feature-quality metrics. These results show that interpretable cross-modal features can provide a direct signal of visual grounding, offering an alternative to LLM-as-Judge supervision.

---


### 260. [Enhancing Protocol Fuzzing via LLM-Generated Semantic-Aware Mutators](https://arxiv.org/abs/2611.36867)

**<font color=#1a73e8>作者：</font>** Keyi Wang, Yiutak Choi, Pengda Li 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Network protocol implementations are critical to system security but vulnerable due to their complexity. Mutation-based protocol fuzzing is widely used to find such flaws, but its general-purpose mutators often violate field semantics and cross-field constraints, producing invalid messages rejected early. This paper introduces a novel system design that enhances mutation-based protocol fuzzing with protocol-specific, semantic-aware mutators. These mutators generate more valid messages reaching deep protocol states, which general-purpose mutators could exploit to cover more edge cases. To this end, we use large language models (LLMs) to generate four protocol-specific components: message templates, parsers/reassemblers, semantic-aware field-level mutators, and constraint fixers, enabling raw-byte parsing, semantic field mutation, cross-field constraint repair, and message reassembly. To ensure the quality of these four LLM-generated components, we design three automated quality checkers: a metamorphic checker for parsers/reassemblers, a parseability checker for mutators, and a constraint-violation checker for fixers. We implement LEMUR-Fuzz on vanilla AFLNet and evaluate twelve implementations across ten protocols, covering all ProFuzzBench protocols with publicly available RFCs. Results show that LEMUR-Fuzz improves the average branch coverage by 6.93% and 5.28% over AFLNet and ChatAFL, respectively. LEMUR-Fuzz also discovers a previously unknown vulnerability in the latest Mosquitto, which has been confirmed and fixed by developers.

---


### 261. [HumanVQA: Human Baselines for VQA Under Controlled Viewing Conditions](https://arxiv.org/abs/2611.36878)

**<font color=#1a73e8>作者：</font>** Raphi Kang, Olivia Wang, Katelyn Haly 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-Language Models (VLMs) are frequently evaluated on benchmarks, which offer human baselines as a guide. How reproducible are these baselines? We conduct an audit of 101 VQA benchmark reports and find roughly half do not include a human baseline and very few describe the viewing conditions. Further, we show human accuracy can vary greatly based on testing protocol. To address this gap, we introduce HumanVQA, a dataset of human responses collected under controlled viewing conditions. 153 participants completed 35,136 trials on 960 image-question pairs from ten VQA benchmarks, under four conditions that cross image exposure (80 ms or self-paced) with question order (before or after the image), using a mix of binarized and multiple choice options. In parallel we test 20 VLMs on the same visual questions. We find that viewing conditions change human accuracy by as much as 24 percentage points, and that whether a model exceeds humans depends on human evaluation protocol and model architecture. Beyond accuracy, we examine whether humans and models tend to err on the same questions. Dual encoder models share error patterns with participants who glimpse the image briefly, about as much as their accuracy alone predicts - while autoregressive VLMs, on average and most clearly among the more accurate ones, share error patterns with participants who view the image at their own pace. We will release the human responses, model outputs and experiment protocol in the hopes of supporting more reproducible and consistent VLM evaluations.

---


### 262. [DSArena: Evaluating LLMs as Data Science Agents through Human Preferences](https://arxiv.org/abs/2611.36888)

**<font color=#1a73e8>作者：</font>** Maojun Sun, Jian Huang, Ruijian Han 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language model (LLM)-based data science agents show strong potential for automating end-to-end analytical workflows, yet evaluating their performance remains challenging because real-world problems are open-ended and rarely have a single correct solution. Existing benchmarks rely largely on rule-based checks or LLM judges, capturing only a partial view of what users value. We introduce DSArena, an online platform for evaluating LLMs as data science agents through human preferences. Users submit their own tasks and datasets and compare two complete analyses in randomized A/B positions, with model identities hidden until voting. Applying Bradley--Terry estimation to 2,038 votes from 779 users across 12 LLMs, we find that Claude Opus 5 leads the leaderboard, followed by GPT-5.6 Sol and DeepSeek V4.1 Flash. Analyzing both subjective voting reasons and objective execution and report features shows that users most often cite completeness, while longer runtimes and more figures and tables consistently increase the odds of preference. Comparing human votes with three LLM judges on 500 sampled pairs reveals clear differences: humans select reports with more figures and pages 13.0% and 11.3% more often than the judge mean, respectively, whereas LLM judges more often favor more tool calls and generated files and emphasize validation, numerical consistency, and statistical support. These findings clarify human-AI evaluation gaps and provide preference data for reward modeling and agent training.

---


### 263. [Believing Is Seeing: How Vision-Language Models Decide to Believe an Image](https://arxiv.org/abs/2611.36891)

**<font color=#1a73e8>作者：</font>** Vijay Vankadaru, Vasha DuTell  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> When responding to a prompt, vision-language models must integrate both text and visual information, along with their priors. When the image contradicts what a model expects to see, the model often decides to answer based on its prior, rather than an answer grounded in the image. We explore how this decision is made in eleven open models across eight different architectures. We measure how strongly the model prefers an image-based answer over a prior-based one, and we intervene on this preference at multiple stages from the input pixels to the output. We find that the decision weighs two independent cues, how clear the image is and how strong the prior is, and that blurring the image lowers a model's image reliance whether the prior is weak or strong. Within the image, the aspect that matters most is the object that contradicts the prior. Degrading the contradicting object can change the decision, degrading an equal area elsewhere does not, and restoring the object alone on a blurred image raises a model's image reliance. Inside the model, we show that the object's evidence moves from the image tokens to the answer position at a characteristic depth, in the second half of the network, where a small set of attention heads write it into the answer. The model uses this pathway whether or not the image conflicts with its prior. Removing the heads hands decisions to the prior, but amplifying them wins back only 12 to 33% of the overridden images, and no edit of a clean input image that we tried raises the image's win rate. Prior override therefore arises on the model's ordinary pathway for reading images, and our results point to that pathway, not the input image, as the place where a correction must act.

---


### 264. [WEAVE: Compressing State Changes Along Native Evolution in Linear Attention LLMs](https://arxiv.org/abs/2611.36893)

**<font color=#1a73e8>作者：</font>** Zedong Liu, Xinyang Ma, Man Liu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> A new generation of hybrid linear-attention models replaces much of the growing KV cache with fixed-size recurrent states. Yet agent serving must retain many of these states as checkpoints for prefix reuse across turns and branches, creating substantial GPU-memory pressure and costly prefix recomputation under load. We present WEAVE, a training-free approach that encodes state changes from a shared anchor and efficiently constructs these compact representations from the model's native updates. WEAVE combines shared-anchor residuals, recurrence-driven encoding from native model updates, and periodic compaction with fused GPU kernels for efficient online serving. We evaluate WEAVE on Qwen3.5-35B-A3B and Kimi-Linear-48B across reasoning, long-context, and agentic workloads. WEAVE compresses recurrent checkpoints by up to 4.26x while maintaining task quality and outperforming INT8 and INT4 quantization on all six benchmarks. Integrated into vLLM's native prefix-cache path, the reduced state footprint lowers prefix eviction and recomputation under memory pressure, yielding up to 6.96x lower TTFT and 3.14x higher token goodput under SLO constraints.

---


### 265. [MAS4BE: An LLM-Driven Multi-Agent Sandbox for B2B Ecosystem Simulation](https://arxiv.org/abs/2611.36894)

**<font color=#1a73e8>作者：</font>** Zeyu Wang, Yao Zhao, Tengyue Ma  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> B2B e-commerce platforms sell services such as paid memberships and advertising to large merchant populations, making the allocation of limited sales resources a central planning problem. Existing approaches typically rank merchants by predicted purchase propensity to prioritize outreach. Although effective at merchant ranking, these models learn only static associations from historically observed sales actions; they struggle to capture the state evolution and interaction processes underlying purchase propensity, let alone simulate the outcomes of alternative resource allocations before execution.
To address these limitations, we present MAS4BE, an LLM-driven multi-agent sandbox that recasts B2B resource allocation as ecosystem simulation. It transforms longitudinal operational logs into an executable environment in which stateful customer and sales agents co-evolve through repeated interactions, linking individual decisions to population dynamics. This design makes population trajectories traceable, enables interpretable, model-based what-if analysis of alternative resource allocations, and generates transferable population signals for downstream tasks.
MAS4BE has been deployed for daily decision support in a real B2B sales environment. Results from offline experiments and a randomized online A/B test show that it faithfully reproduces daily conversion trajectories, responds coherently to contact-budget interventions, and generates population signals that improve the mean AUC-ROC of downstream prediction models. These results demonstrate MAS4BE's cross-product generalization, ability to explore resource allocations under controlled interventions, and downstream utility.

---


### 266. [PlantWeaver: Growing Simulation-Ready Plant Populations with Botanically Grounded Agents](https://arxiv.org/abs/2611.36896)

**<font color=#1a73e8>作者：</font>** Junhao Xing, Risa Shinoda, Yang Yang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Synthetic plant scenes support agricultural perception and robotic simulation, but authoring diverse, botanically faithful assets remains labor-intensive. We present PlantWeaver, an agentic framework for generating simulation-ready plant populations from text. An LLM agent compiles species-specific botanical profiles from web sources and reference photographs to guide autonomous authoring, validation, and revision of reusable developmental descriptions. These descriptions encode branching, organ formation, and trait distributions, allowing a shared growth engine to generate diverse individuals without further LLM inference. The plants retain organ identities and connectivity for compilation into articulated simulation assets. Experiments across species and LLMs show improved botanical correctness and comparable or better human preference than individually authored baselines, while population tests demonstrate consistency with botanical profiles. We will release our implementation and plant generator.

---


### 267. [OralDetect: An Open and Unified Model Family for Multi-Modality Dental Object Detection](https://arxiv.org/abs/2611.36898)

**<font color=#1a73e8>作者：</font>** Siyuan Dai, Jing Hao, Jiahao Bao 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-language foundation models excel on general-domain, vision-centric benchmarks, yet computer-aided oral image analysis is clinically important and practical but remains underexplored. General models lack oral domain knowledge, and oral diagnosis relies on multiple fine-grained semantics. Especially in the cross-modality clinical setting, where the same textual concept maps to different visual evidence across modalities, e.g., ``caries'' denotes a discolored surface in an intraoral photograph but a radiolucency on a radiograph. Consequently, general-domain detectors transfer poorly, and naively fine-tuning general foundation models with multi-modal datasets may conflate text semantics with visual semantics. To this end, we present OralDetect Suite, an open model family for open-vocabulary oral condition detection across modalities. We curate and purify 718,839 dental image-text pairs, 466,951 of them diagnostic images from eight modalities, and pretrain OralDetect, which couples an OralCLIP vision-language model with an OralBERT text encoder. To address the cross-modality gap, we inject a modality special token into the vision tower and a modality-conditioned semantic calibration module into the text tower. We further build cross-modality benchmarks for open-vocabulary detection and vision-language retrieval. Our proposed OralDetect family surpasses general-domain and domain-specific baselines on both benchmarks. All data, benchmarks, and models will be released to the community.

---


### 268. [CodingVBench: Rethinking Video Quality Evaluation Beyond Generative Models](https://arxiv.org/abs/2611.36927)

**<font color=#1a73e8>作者：</font>** Yuxia Zhu, Junhan Zhu, Shiying Zhang 等 13 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video generation benchmarks such as VBench assess visual quality and prompt adherence using metrics validated against human judgments on pixel-generated clips. Coding agents now answer the same prompts through executable scene programs. Yet action scores can reverse visible completion: a code-rendered baby wakes and stretches but scores zero, while a pixel-generated baby stays asleep but scores one. Recognition-based semantic scores can accept familiar content without verifying the requested event. We introduce CodingVBench, a benchmark for testing video evaluators across both production routes. It contains 360 matched code-rendered and MiniMax-H3 videos labeled by three annotators for task completion and visual preference, and 60 controlled pairs in which an edit to a verified scene program either removes a required behavior or only shifts the hue. Native modules often give an edited video the same score as its original, accept videos that lack the requested event, and rank aesthetics against human preference. Two eight-frame VLM judges outperform them in agreement with human completion, reaching 92.7% and 93.9% against 71.6%, and the primary judge ranks every behavioral violation below its original. Cross-route comparison therefore needs task completion, visual quality, and scoring coverage reported separately, and we will release the videos, labels, controlled pairs, and evaluation code.

---


### 269. [HBFresh: Selective Refresh Management for LLM Inference on High-Bandwidth Flash](https://arxiv.org/abs/2611.36929)

**<font color=#1a73e8>作者：</font>** Yuanwu Zhu, Yanpeng Hu, Jingwei Sun 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> High-bandwidth flash (HBF) is an emerging NAND-based memory technology that expands memory capacity next to the GPU for LLM inference. HBF holds model weights, which are written once and read many times, yet repeated reads accumulate read disturb and force refresh writes that consume program/erase endurance. Whole-block refresh rewrites still-healthy pages. Selective refresh rewrites fewer pages but leaves partially valid blocks that complicate later garbage collection (GC). Our simulation of single-level-cell (SLC) read disturb with real model weights shows that a block serves a median of 4.2x the one-million-read interval of baseline whole-block refresh before its first page needs refresh. Therefore, the refresh of healthy pages can be deferred. We present HBFresh, which uses a Markov model of per-page placement and read-disturb history to forecast future free-space demand, and jointly decides where refreshed data is placed and when GC is triggered. Simulations driven by LLM inference workloads show that HBFresh uses 18.75%-60.6% fewer page programs than the best static GC threshold at each occupancy and, at the lowest tested occupancy, lowers the worst-case inference latency from 73 ms to 17 ms.

---


### 270. [ESEA: Error-Aware Sparse Expert Allocation for Efficient Diffusion MoE Inference](https://arxiv.org/abs/2611.36930)

**<font color=#1a73e8>作者：</font>** Jing Xu, Jiateng Wei, Chenqian Yan 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Mixture-of-Experts (MoE) has emerged as a promising paradigm for scaling diffusion models, yet activating a fixed number of experts for all tokens leaves computational redundancy. Existing expert skipping methods mainly target LLMs and overlook the iterative denoising nature of diffusion models, leading to degraded generation quality when directly applied to diffusion MoE models. We analyze the underlying error mechanisms and identify three insights: (i) approximation error depends on expert similarity; (ii) local errors exhibit timestep-layer heterogeneity and cross-prompt consistency; (iii) the impacts of local errors on global error vary across timesteps. Based on these insights, we propose ESEA (Error-Aware Sparse Expert Allocation), a training-free method for diffusion MoE inference. ESEA first adjusts routing weights based on expert similarity to reduce approximation error, then weights calibrated 3D local errors tensor to reflect their timestep-dependent impacts on global error. Finally, dynamic programming minimizes the weighted local error, jointly allocating experts across timesteps and layers under a fixed total expert budget. The routing weight adjustment strategy and expert allocation are determined offline, introducing negligible overhead during inference. Extensive experiments on HunyuanImage-3.0-Instruct, its distilled variant, and LingBot-Video demonstrate that ESEA achieves the best performance among the compared methods under the same expert budget.

---


### 271. [Aynaz: Offline, Document-Grounded Explanations of Words and Figures with Small Local Language Models](https://arxiv.org/abs/2611.36934)

**<font color=#1a73e8>作者：</font>** Azharul Islam  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Readers of technical documents often meet words whose meaning depends on the field (kernel, moment or resistance mean different things in a physics paper, a statistics paper and a clinical study) and figures that are hard to read. A common alternative is to upload the document to a cloud chat assistant, at the cost of network access, usage quota and, for confidential documents, privacy. We present Aynaz, a free desktop reader that explains a selected word the way the surrounding document uses it, with a meaning, an example and a small diagram, and explains a figure the reader draws a box around. Everything runs locally: Qwen3-4B for text and Qwen3-VL-4B for figures, both 4-bit (Q4_K_M) quantised and served by this http URL, with a compact context packet, BM25 retrieval and schema-constrained decoding. On 131 cases built around words with several meanings across 8 fields, scored by a larger model, Aynaz picks the document's sense in 91 of 93 polysemous cases (97.8%, 95% CI [92.5, 99.4]); its first words appear after a median of 249 ms and the full answer after 1018 ms on one consumer GPU. All 28 figure explanations were judged correct in context (95% CI lower bound 87.9%). In two evaluation runs the answers were identical, while the judge's verdicts moved in 24 of 131 cases when its server configuration changed.

---


### 272. [G-Skill: Graph-Grounded Skill Evolution for Agentic Reinforcement Learning](https://arxiv.org/abs/2611.36935)

**<font color=#1a73e8>作者：</font>** Jue Hou, Chengyi Yang, Renxu Bao 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Equipping large language model agents with reusable skills improves exploration and generalization in agentic reinforcement learning. However, existing skill-learning methods typically distill trajectories into isolated skills via costly language-model generation and update the bank only by adding or removing whole skills, leaving cross-trajectory experience underutilized and local flaws hard to revise. We propose G-Skill, a graph-grounded skill evolution framework that represents accumulated experience as persistent task-specific state-transition graphs rather than standalone skills. Through Graph-Grounded Skill Construction, G-Skill exploits shared states across rollouts to derive dual-granularity Task Skills and Step Skills from graph structure without additional language-model generation. Through Skill Evolution, new rollouts expand each graph so task-level procedures and state-level action experience are continually refined in place and retrieved to guide subsequent policy learning, letting skills and the policy co-evolve. Experiments on ALFWorld and WebShop across two model families show that G-Skill outperforms existing skill-based baselines and improves diverse reinforcement learning methods, while ablations and analyses support its cross-trajectory path recombination and fine-grained local refinement. Code is available at this https URL.

---


### 273. [Analyzing Large Language Models on Japanese Focus Particle Inference](https://arxiv.org/abs/2611.36939)

**<font color=#1a73e8>作者：</font>** Yosuke Mikami, Hitomi Yanaka  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Japanese focus particles, such as mo ("also") and shika ("only"), place semantic focus on a particular constituent against a set of alternatives, conveying meanings such as restriction, emphasis, or inclusion. Consequently, sentences that are otherwise identical in their surface composition may receive diametrically opposed interpretations depending solely on the presence or absence of a focus particle. Natural language inference (NLI) for such sentences is challenging, as models must grasp not only surface similarities but also subtle differences in meaning. Furthermore, existing evaluation resources lack sufficient instances involving focus particles, making it difficult to evaluate how robustly models handle diverse lexical combinations and challenges like presupposition. To address this, we introduce FoNLI, an NLI dataset specialized for Japanese focus particles, constructed by expanding an existing dataset through semi-automated generation and human validation. Experiments on several LLMs show that the models 1) achieve high accuracy on straightforward problems, 2) demonstrate strong lexical robustness, and 3) exhibit well-calibrated prediction confidence. However, all models struggle with presupposition and superficially similar but semantically distinct expressions, often making incorrect inferences with high confidence. Analyses of thinking model outputs and internal representations suggest that these errors might be associated with an insufficient understanding of presupposition and an over-reliance on surface-level similarity.

---


### 274. [Are All Models Multimodal? Linear Bridges Connect Frozen Models Within, Not Outside, Their Training Subspaces](https://arxiv.org/abs/2611.36942)

**<font color=#1a73e8>作者：</font>** Gregory Kielian, Shenil Dodhia, Phan Douangphachanh 等 26 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Connecting a new input modality or a new language model normally requires training a connector for each pair. If the input-embedding spaces of independently trained models are linearly related, connectors could be computed in closed form or reused. We test this hypothesis across three experiments with all encoders and language models frozen: (1) transplanting vocabulary embeddings across model families, tokenizers, and widths into a frozen target via closed-form least squares plus one radius scalar retains up to 77.48% PIQA (vs. 78.73% unmodified) with zero gradient steps; (2) a single normalized linear layer from a frozen speech encoder into a frozen language model, with no frame stacking and no hidden nonlinearity, trained on LibriSpeech, reaches 2.98% / 7.31% word error rate (clean / other) from Whisper-Small into Gemma-3-4B-IT, below Whisper-Small's own decoder used zero-shot (4.05% / 8.36%); (3) chaining a speech adapter with a linear bridge into a second language model succeeds when the bridge is fit on that adapter's soft-prompt outputs (3.22% / 7.53% composed WER) but fails when fit on vocabulary tokens or text (0.00% of 628,167 decoded utterances below 50% WER, over all 113 configurations that never saw audio) and does not generalize to another speech encoder's adapter (14 of 16 cells fail completely) unless the bridge is fit on both adapters' outputs. Each linear map works on the inputs and the task it was fit on, and not on the others.

---


### 275. [Skill or Threat? Risks and Scanner Gaps in the Large Language Model Skill Ecosystem](https://arxiv.org/abs/2611.36948)

**<font color=#1a73e8>作者：</font>** Xinghao Gao, Xinhe Zhang, Yanxiang Mao 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Agent Skill scanners use different risk categories, making it difficult to tell whether reports for the same Skill describe the same behavior or provide additional information. We synthesize threat classifications from 34 academic papers and 15 industry reports, standards, and frameworks, along with benchmark labels, scanner categories, and rules, into a taxonomy organized by Source, Mechanism, and Target. We compare public reports from four scanners for 386 marketplace Skills. We also scan 350 Skills labeled as malicious by MalSkillBench with three open-source scanners and compare reports for the 317 Skills with results from all three.
Native categories often omit threat information or overlap in scope. Counting each (Skill, Mechanism) pair once, 79.9% of marketplace pairs and 82.4% of malicious-Skill pairs appear in only one scanner's reports. Among the analyzed malicious Skills, 85.5% have at least two Mechanisms and 53.3% have at least two Targets. The taxonomy and evidence from the original reports help distinguish different descriptions of the same operation from additional reported risks and provide a common basis for combining reports.

---


### 276. [Examining Multilingual Emotion Network Topology and Probing Its Underlying Valence-Arousal Structure](https://arxiv.org/abs/2611.36951)

**<font color=#1a73e8>作者：</font>** Jennifer Jane Ries, Nicholas Deas, Kathleen McKeown  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> As large language models (LLMs) interact with an increasingly wide and diverse group of users, it is critical that LLMs represent emotion concepts in culturally appropriate ways. We conduct an exploratory analysis on monolingual and multilingual networks based on similarity between token-level representations of affective state terms in three LLMs: Qwen3-8B, Ministral-3-8B-Base-2512 and Gemma-3-12B-pt. Using Louvain community detection on monolingual networks, we first surface language-specific differences in emotion space structure, and determine that the semantic relationships encoded between emotion concepts largely match human conceptual similarities reflected in prior linguistic work. In cross-lingual networks, we find that networks show cohesive, conceptually related multilingual emotion communities. In order to better understand our network results, we then examine to what extent these models encode language-specific valence and arousal structure in models' hidden representations using Minimum Description Length probes. Thus, we present a systematic analysis of fine-grained emotion representation structure across languages through both inductive and deductive lenses.

---


### 277. [Beyond Feature Fidelity: Recovery and Readout Adaptation in Multimodal Large Language Models](https://arxiv.org/abs/2611.36966)

**<font color=#1a73e8>作者：</font>** Zhiliang Zhu, Jiazheng Huang, Chubin Peng 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Feature recovery targets the geometry of a clean visual representation; multimodal prediction depends on how a readout uses that representation. We examine this distinction in controlled systems connecting a shared visual encoder to frozen language-side models through learned readouts. Across four downstream models and nine benchmarks, recovery has mixed effects under a clean-trained readout. Readout adaptation improves the reported utility in most evaluated model--benchmark combinations, yet adapting directly to raw features is often competitive with or better than adapting after explicit recovery. In a GQA control, additional readout training on recovered clean features raises the score from 58.82 to 59.35, while adaptation using recovered clean and corrupted features reaches 59.67. This limits attribution of the entire adaptation gain to distribution matching. Separate fidelity analyses characterize task-specific and task-agnostic recovery settings. Together, the results motivate evaluating the representation--readout pair through distinct measurements of feature fidelity, fixed-readout utility, and adapted-readout utility.

---


### 278. [From Task Supervision to Natural-Language Rules through Global Explanation Spaces](https://arxiv.org/abs/2611.36973)

**<font color=#1a73e8>作者：</font>** Long Wang  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> A customer-service reply depends on what the customer wants and what has already happened in the conversation. We learn global explanation spaces that describe dialogue states and response attributes using named dimensions shared across examples. Feedback from a supervised intent classifier guides revisions to the input dimensions. A mapping learned from demonstrated replies predicts which response attributes to emphasize given the dialogue state. On six ABCD customer-service intents, the revised features achieved a macro-F1 of 0.8615, compared with 0.6593 for TF-IDF. Inaseparatematch ing analysis, a nonlinear mapping improved mean reciprocal rank over ranking by a constant response profile. To guide generation, we approximated the original ridge mapping with a regression tree and translated its seven root-to-leaf paths into conditional rules. Under shared factual constraints, rule guided generation succeeded on 29 of 30 dialogues, compared with 28 for the basic prompt, as judged by roles of the same language model. This exploratory study shows how to use a learned relation ship between dialogue states and response priorities without running a separate feature extractor or numerical mapping for each reply.

---


### 279. [Lightweight Tool Probing: Showing LLM Agents What Their Tools Return](https://arxiv.org/abs/2611.36974)

**<font color=#1a73e8>作者：</font>** Yuchen Mao, Zhihao Wen, Yiwen Zhao 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Tool documentation tells an agent how to call a tool, but only calling it shows what it returns. Multi-turn function calling runs on exactly this missing knowledge. Arguments must match the formats a tool expects, and identifiers returned by one call must feed the next. Existing remedies either keep the agent reading, rewriting the documentation into better text about the tool, or keep it paying, rediscovering tool behavior inside every task; and task success alone cannot show whether such guidance helps. We introduce Lightweight Tool Probing (LTP): before any task, a model probes a toolset once in an isolated sandbox and keeps the raw responses it observed in a frozen evidence bank; during a task, it retrieves at most three short response excerpts per step, while identifiers still come from the live environment. LTP needs no gold solutions, no task feedback, and no parameter updates. To locate where the evidence helps, we also introduce execution diagnostics that score how much of a task's requirements an execution covers. On BFCL, LTP lifts DeepSeek-V4-Flash from 41.75% to 49.75% at 1.09 times the tokens of plain tool calling, outperforming all five baselines, the strongest of which need at least twice the tokens. The gain travels to GLM-5.3 and Qwen3.5-397B, and to ACEBench, AppWorld, and WorkBench. It is interpretable. The tasks LTP rescues gain argument-constraint coverage. Even its trajectories are better training data. They beat plain trajectories for all four student models, by up to 10.75 points. Showing an agent what its tools actually return is a cheap complement to telling it how to call them.

---


### 280. [Which World-Model Errors Matter for Training Language Agents?](https://arxiv.org/abs/2611.36982)

**<font color=#1a73e8>作者：</font>** Yuchen Mao, Zhihao Wen, Yiwen Zhao 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Language agents can practice in text world models instead of slow real environments, but simulated feedback is often wrong, and checking it by execution gives up the savings. Which errors are worth checking? Not necessarily the likeliest mislabels. Group-relative learners such as GRPO score each attempt against its peers, so errors differ sharply in how much they change the learning signal. In WebShop, executable and simulated feedback prove complementary. After a short executable warm-up, mixing them ends above either alone, while executing 40% fewer groups than executable training. Replay shows that simulator errors are common, nearly always distort advantages, and are mostly false successes. A group's reward structure, more than predictor accuracy, decides which checks change advantages most. These findings yield advantage-change querying, which spends scarce execution on the groups whose advantages a CPU classifier expects to change most. Continuing a world-model-trained policy with a quarter of groups checked, it gains 7.5 points of strict success over random checks. It also outperforms heuristic and error-based checks, improves other learners, and its selections transfer to frozen ALFWorld rollouts. World models should therefore be judged by which errors reach the learner, not by label accuracy alone.

---


### 281. [When Models Disagree with the Majority: Human-Supported Errors in Dynamic Facial Expression Recognition](https://arxiv.org/abs/2611.36984)

**<font color=#1a73e8>作者：</font>** Yash Pandey, Mahsa Baktashmotlagh, Marius Portmann 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Annotators can assign different emotion labels to the same facial expression in a video. Yet dynamic facial expression recognition benchmarks typically score each prediction against a single reference label. A prediction may therefore be marked incorrect even when some annotators chose the same emotion. We examine how often these errors match an annotated alternative and whether the matches can be explained by the emotions each model commonly confuses. We evaluate Qwen3-VL-8B-Instruct and Gemma4-12B-IT using zero-shot inference on 11,697 DFEW test videos and 9,172 MAFW videos. To estimate the expected match rate, we shuffle incorrect predictions among videos with the same reference label and similar annotation characteristics. On DFEW videos where annotators disagreed, 61.69\% of the incorrect zero-shot predictions from Qwen3-VL matched a minority vote, compared with 43.13\% after shuffling. Across three fine-tuned Qwen3-VL methods, the observed rates ranged from 69.45\% to 70.51\%, compared with shuffled baselines of 40.83--43.69\%. For Gemma~4, the observed rate was 64.33\%, compared with 50.78\% after shuffling. On MAFW videos with multiple valid emotion labels, Qwen3-VL and Gemma~4 matched an annotated alternative in 29.73\% and 19.44\% of their errors, respectively. The corresponding shuffled baselines were 14.75\% and 11.64\%. We therefore recommend retaining individual annotations and reporting how often benchmark errors match an annotated alternative alongside standard accuracy.

---


### 282. [Par for the Proof: Agentic Compression of Lean 4 Proofs under Exact Compiler Feedback](https://arxiv.org/abs/2611.36985)

**<font color=#1a73e8>作者：</font>** Supreeth Rao, Anirudh Gupta, Ajay Kumar Nair 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> We describe our closed-track entry to the Lean Refactor Arena, where Lean 4 proofs must be rewritten to be shorter (fewer tokens) and cheaper to check (fewer heartbeats) while still compiling on every listed toolchain, for at most \$3 of API spend per problem. We treat the task as a search against an exact, compiler-defined cost. A frontier model (gpt-6.1-sol) proposes proofs. A Lean metaprogram inserted into the target file measures each candidate as the competition does, at the cost of elaborating one declaration, and the best candidate so far is replaced only by one with a strictly higher three-axis score. A deterministic Lean optimizer then polishes the winner with verified local rewrites, and a reproduction of the competition scorer judges it. On the 60-problem final benchmark, our submission scores a combined 87.88 on the arena (length -80.2%, heartbeats -83.4%, all 67 cross-toolchain checks passed), at \$2.83 per problem on average and \$2.97 at most. The score tracked the number of verified evaluations the budget bought: a cheaper model per turn, a session policy that spends the whole allowance, and half-price Flex tokens each raised it, while more information, more structure, or forced diversity did not.

---


### 283. [Towards Hyper Agents for Long-Horizon Computer Use: Harness Mechanisms in openJiuwen](https://arxiv.org/abs/2611.36988)

**<font color=#1a73e8>作者：</font>** Tao Yu, Xinyu Zhang, Kwangyang Chia 等 15 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Computer-use agents operate real desktop applications through the screen, and a single task can take dozens of steps across several applications. Over such long horizons, three challenges recur: state and context drift, as screenshots crowd out the instruction and the progress that matters most never appears on screen; a knowledge gap, as the agent starts from a wrong picture of the installed software, the named resources and whether the task can be done at all; and error accumulation, as GUI outcomes are only partly observable and an uncaught error becomes the starting state of every later step. We propose a set of harness mechanisms that address these challenges around one fixed general model, with no training and no extra model calls in the main loop. State and Context Management keeps task-wide facts in fixed positions, bounds the screenshots in view and tracks for the model the budget, unsaved work and repeated failures it cannot see. Probing Before Acting checks the task against the machine in a read-only pass before the first action and ends a task as infeasible only with evidence. Verifying After Acting makes every desktop action report what it actually did, with an explicit mark and a fresh capture of its window. Implemented on openJiuwen's agent-core and evaluated on OSWorld-Verified, the harness achieves 93.5%, 3.3 percentage points above the strongest leaderboard entry and 10.1 percentage points above Anthropic's own agent for the same model, and removing any one mechanism lowers accuracy or raises cost.

---


### 284. [PhraseSAM: Phrase Selection and Class Correction for Open-Vocabulary Remote Sensing Segmentation](https://arxiv.org/abs/2611.36989)

**<font color=#1a73e8>作者：</font>** Zining Zhu, Shukai Yang, Haoxuan Li 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Open-vocabulary semantic segmentation uses text phrases to flexibly specify categories of interest across diverse remote-sensing tasks. However, the same class can have very different appearances across remote-sensing scenes. A single phrase may therefore cover only part of the class. Although expanding the phrase set can improve coverage, some phrases repeat existing responses, while others may activate competing classes and alter pixel labels. Semantically similar classes can still compete for the same pixels after phrase selection. We propose PhraseSAM, a training-free framework built on frozen SAM 3 that selects complementary phrases and corrects class conflicts. A large language model directly generates foreground candidate phrases and a background phrase set from the full class list. Foreground phrases are selected for class support, separation from competing classes, and complementary coverage; the background phrase set remains fixed. PhraseSAM identifies competing classes from their mutual responses and uses calibration pixels to set thresholds for changing pixel labels between those classes. The selected phrase set and correction rules are fixed before inference, with at most one correction per pixel. Across eight remote-sensing datasets, PhraseSAM achieves 60.5% mean mIoU, compared with 54.2% for GLoP-SAM3.

---


### 285. [Self-Supervised On-Policy Distillation for Omni-Modal Video Captioning](https://arxiv.org/abs/2611.36990)

**<font color=#1a73e8>作者：</font>** Zinuo Li, Yongxin Guo, Xin Li 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video captioning directly reflects a Video Large Language Model's perception, making caption fidelity a strong proxy for audio-visual grounding. Existing approaches often rely on costly annotations or stronger external teachers, limiting scalability. In this paper, we instead explore whether a VideoLLM can improve its own captions by exploiting structure already present within the model through self-supervision. Our exploration builds on two asymmetries we observe in current VideoLLMs. The first is a task asymmetry: captioning requires broad open-ended perception, whereas question answering narrows reasoning to specific dimensions. The second is an information asymmetry: the same model reasons more reliably with richer context or higher-fidelity audio-visual inputs. Motivated by these observations, we propose SODA (Self-Supervised On-Policy Distillation via Dual-Stream Auditing), a framework that enables a VideoLLM to critique and refine its own captions. A student first produces an initial caption from a low-budget video view, followed by a dual-stream audit: a Caption QA Stream identifies factual errors, and a Video QA Stream detects omitted content. Conditioned on this Revision QA Bank, a teacher using a larger input budget rewrites the caption, and the refined outputs are distilled back into the student. Experiments suggest that, despite training only on the captioning objective, SODA improves caption fidelity, reduces hallucination, and remains competitive on general video understanding.

---


### 286. [InstructMontage: Beat-Aware Learning for Instruction-Guided Multi-Track Video Editing](https://arxiv.org/abs/2611.36998)

**<font color=#1a73e8>作者：</font>** Zhengtong Zhu, Wenjie Dong, Zhi Xu 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Instruction-guided video editing requires organizing visual content into a coherent narrative while coordinating multiple tracks on a shared timeline. Learning this capability is challenging: exact-position rewards provide limited guidance for shot ordering, processing numerous shots incurs visual token costs, and existing video annotations offer limited supervision for structured multi-track editing. We introduce InstructMontage, a unified vision-language model to jointly generate shot arrangements, subtitles, and stylized text within a single executable multi-track timeline from editing instructions and source shots. At its core is Beat-Aware Hierarchical Reward (BAHR), which uses narrative beats as an intermediate level of supervision between individual shots and the complete sequence. Derived from reference edits, pseudo beats support complementary rewards for beat-level grouping and within-beat relative ordering, alongside an exact-position objective. These signals guide narrative organization without requiring beat annotations at inference time. To reduce visual input costs, we develop Instruction-Aware Shot Compression (IASC), which uses a lightweight token selector distilled from a frozen model's instruction-to-visual attention to retain native visual tokens and their spatiotemporal positions. We construct MTVE-Bench (Multi-Track Video Editing Benchmark), featuring aligned video, subtitle, and stylized-text annotations. Through supervised fine-tuning followed by group-relative policy optimization, InstructMontage learns to produce structured timelines that can be deterministically rendered into edited videos. We connect narrative-level learning, efficient multi-shot understanding, and executable multi-track editing within a unified framework.

---


### 287. [Quantitative Motion Memory: Enabling Vision-Language Models to Measure Motion Across Videos and Time](https://arxiv.org/abs/2611.37019)

**<font color=#1a73e8>作者：</font>** Kyoungjin Jung, Heeyun Park, Jonghyuk Park 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-language models (VLMs) describe what people do in a video, but they do not reliably measure how people move. Asked which video shows the fastest hand movement, or when the hands rise highest in a video of several activities, a VLM judging RGB frames estimates the answer visually. We propose Quantitative Motion Memory (QMM), a general training-free design in which a VLM answers from values measured on an explicit, time-indexed record. The record is estimated once per video from ordinary monocular RGB, without motion capture or other sensors. Operators apply measurement definitions shared by all records, so a value has the same meaning in every video and interval. The VLM chooses what to measure and where, and views frames for visual judgments. We instantiate QMM for human motion with estimated joint coordinates. Against the datasets' 3D references and across seven VLMs, QMM raises accuracy from 2-40% to 95-98% in finding the interval where a quantity peaks in untrimmed videos of several activities, and from 7-49% to 85-95% on the quantitative steps of multi-step questions over videos from different datasets. Without QMM, VLMs find at most 82% of these intervals even with 55 times the input of QMM, and with QMM even the smallest evaluated VLMs outperform the strongest one without it on both tasks. On independent human judgments, QMM agrees with 92-94% of VidDiff annotations and with raters on 90-91% of clip pairs from in-the-wild TED talks. Ablations show that the record allows the VLM to locate intervals, the definitions make cross-video comparisons valid, and the operators make both hold across VLMs.

---


### 288. [Continuo: Ledger-Based Planning and Request-Space Evaluation for Ultra-Long-Form Video Generation](https://arxiv.org/abs/2611.37030)

**<font color=#1a73e8>作者：</font>** Ritwik Reddy Munagala, Sai Krishna Mendu, Mahesh KMB  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Current video generation methods mostly extend one continuous video to a few minutes or plan stories of a few dozen shots. This leaves a gap in ultra-long-form video generation, where a feature film spans about a thousand shots over two hours and what one scene establishes must still hold many scenes later. We introduce Continuo, an engine that plans and checks a shot plan for an entire film. Its core is the planner, which takes the right information into context for each scene, including the id and name of every person and prop registered earlier, and consults the story ledger system: typed facts over story time, each naming the operation, rule or checked proposal that wrote it, with the checks and repairs that keep them consistent. Continuo plans each scene from only the part of the ledger it depends on, so its ledger context is selected by dependency, not recency (the whole draft request still grows $\times$1.41 over a film), and it checks every planned shot against the ledger before any frame is rendered. To measure coherence at this scale, we introduce request-space evaluation, which judges what a planner would send to the video model; it measures the plan, not the rendered film. On Scene-Pair Eval (SPE), 823 frozen questions on scene pairs from nine feature screenplays planned into 7,635 shots (198 person-designed and verified questions on objects that return in a later scene, 625 on scene pairs 20 or more scenes apart), Continuo's shot requests are answered correctly .80 of the time by a jury of three LLMs (.84 by a second judge), against at most .66 (.68) for StoryEngine, ViMax, VideoMemory and CineCrew, run plan-only through our adapters with some stages disabled, on the same planning LLM; on the object questions alone, .59 (.65) against at most .40 (.44). If request-space fidelity carries to the screen, much of what is lost between scenes is lost in the plan.

---


### 289. [ICL-R: Reconstructing the Computational Effects of Demonstrations for Implicit Multimodal In-Context Learning](https://arxiv.org/abs/2611.37031)

**<font color=#1a73e8>作者：</font>** Shi Qiu, Ziwei Yan, Yunkai Dang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Multimodal in-context learning (ICL) enables multimodal large language models (MLLMs) to adapt to downstream tasks through interleaved image and text demonstrations. However, retaining these demonstrations not only increases the sequence length and latency at inference time but also makes predictions sensitive to how demonstrations are selected and presented. Although existing implicit ICL methods approximate demonstration effects through representation shifts or attention routing, they still suffer from coarse or partial reconstruction of these effects. To address these limitations, we first decompose the change in attention output caused by demonstrations into the attention routing shift, the value shift, their interaction, and information contributed directly by demonstration tokens. Based on this decomposition, we propose In-Context Learning via Reconstruction (ICL-R), a lightweight framework for jointly reconstructing these computational effects. Aiming at incomplete reconstruction under demonstration removal, we propose mass-restoring joint attention-value calibration which jointly calibrates attention routing and value representations while rescaling the attention output. To further extend supervision beyond isolated state matching, we introduce a Riemannian state transition objective that aligns both incoming states and the transitions induced by attention. Extensive experiments across multiple MLLMs and benchmarks show that ICL-R improves performance while maintaining an inference cost close to that of standard zero-shot inference.

---


### 290. [ChainVul: A Root-Cause-Chain-Based Vulnerability Benchmark for Precise LLM and Agent Assessment](https://arxiv.org/abs/2611.37035)

**<font color=#1a73e8>作者：</font>** Tiantian Sun, Yuyang Xie, Jinlong He 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) and agents are increasingly adopted for vulnerability detection, yet precisely evaluating their effectiveness on real-world vulnerabilities remains challenging. Existing benchmarks suffer from two major limitations: (1) unclear boundaries of complete vulnerability relevant code contexts, and (2) coarse-grained metrics for judging detection results. These limitations hinder the reliable evaluation of vulnerability detection results produced by LLMs and agents. To address these issues, we propose an LLM- and agent-oriented approach to constructing vulnerability benchmarks and build ChainVul, which comprises 1,000 vulnerability samples. The core design of ChainVul is the extraction of Root Cause Chain (RCC), a novel representation for capturing the root cause of vulnerabilities. Based on RCC, ChainVul enables more precise evaluation through both RCC-oriented code context identification and fine-grained RCC-based assessment metrics. Our evaluation demonstrates the effectiveness of this design. In ChainVul, nearly 60% of the samples involve complex vulnerability contexts that cannot be adequately characterized by conventional patch-based annotations alone, highlighting the necessity of explicit RCC modeling. Through manual inspection, we find that the extracted RCCs achieve 87.8% key-statement coverage and 98.0% triggering-condition accuracy. We also observe that RCC-based matching improves evaluation accuracy by around 30%. Finally, we evaluate four LLMs and two agents on ChainVul, providing deeper insights into their strengths and limitations in real-world vulnerability detection scenarios.

---


### 291. [FANE: Function-Aligned Neural Engine for Rule-Consistent Video Game Simulation](https://arxiv.org/abs/2611.37049)

**<font color=#1a73e8>作者：</font>** Ziyuan Zhao, Yuxuan Wu, Gus Xia  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Current video generation models can produce high-quality, game-style videos from text prompts. Game world models build on this by injecting action control into video backbones, turning generative models into interactive game simulators. While such works move toward playable world models, maintaining consistency with underlying game rules remains a key challenge, which is crucial for human gameplay. Recent works typically address this by explicitly modeling rule-based states. However, these methods depend on deterministic logic programmed by humans or LLM agents, or on full-parameter joint fine-tuning, which limits the models' generalizability and flexibility. In this paper, we propose FANE, a hierarchical architecture that aligns a neural state engine with a pretrained video backbone so that the two levels complement each other: the engine provides the rules that the video lacks, and the video provides the geometry of the map that the engine lacks. With the backbone frozen, we train only one lightweight neural state engine and lightweight adaptation modules, achieving rule-consistent game simulation. To test our method, we release DoomState, a benchmark with exact ground truth on both videos and game states from engine simulation. Experiments show that our method maintains strong rule adherence, state accuracy and visual quality on both trained maps and unseen maps compared with other control architectures. Overall, our bi-directionally aligned neural engine architecture is rule-consistent and training-efficient, and it offers a new perspective on designing playable game world models.

---


### 292. [Pub2FedIE: Public biomedical adapter preparation for efficient federated clinical information extraction with large language models](https://arxiv.org/abs/2611.37057)

**<font color=#1a73e8>作者：</font>** Tianle Cao, Anran Li, Hua Xu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Clinical information extraction (IE) converts unstructured clinical narratives into structured patient information. Adapting large language models (LLMs) for IE requires task-specific annotations that are difficult to pool across institutions. Federated learning enables collaborative LLM adaptation without sharing raw clinical records. Existing approaches typically start with task-naive adapters and rely on local annotations to learn extraction. Pub2FedIE prepares reusable low-rank adaptation (LoRA) adapters on public biomedical named-entity recognition (NER) and relation extraction (RE) datasets. It uses supervised fine-tuning (SFT) or aggregation-aware meta-learning before federated adaptation on private clinical data. We evaluated NER and RE across local training budgets on MIMIC-III, MTSamples, and UT Physicians with Qwen3.5-9B and Llama-3.1-8B-Instruct. We used i2b2 as an independent external test set. Public preparation provided the largest benefit when local training was limited. At 30 steps per client, SFT followed by direct continuation improved mean source NER F1 over training without public preparation by 14.8 points for Qwen3.5 and 18.7 points for Llama3.1, with corresponding RE gains of 10.6 and 8.9 points. These gains progressively narrowed as local training increased. Direct continuation also consistently outperformed freezing the public adapter and learning a separate residual adapter. In addition, one-round SFT continuation with 30 private training steps per client outperformed one- and two-round baselines trained with 60 steps per client, requiring half as many private training steps and one fewer communication round than the two-round schedules. Public biomedical supervision can provide reusable starting points for federated LLM adaptation and reduce reliance on institution-specific training, particularly when local clinical training is constrained.

---


### 293. [Babelfish: Balancing Quality and Latency in SimulST](https://arxiv.org/abs/2611.37088)

**<font color=#1a73e8>作者：</font>** Shiyang Deng, Nanjie Li, Haihua Xu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Simultaneous speech translation requires deciding both when to translate and what to output from an incomplete speech input. We present Babelfish, an open end-to-end model for English-to-Chinese and Chinese-to-English simultaneous speech-to-text translation, fine-tuned from Qwen3-Omni-30B-A3B-Instruct. Our key idea is to derive streaming supervision from an offline model: Qwen3-Omni scores teacher-generated translations conditioned on progressively longer audio prefixes, and changes in these scores indicate when target content is likely to be supported by the observed speech. We use these signals to construct prefix-to-prefix (P2P) training data without external alignment tools, using pseudo-labels for both translations and emission times. At inference time, Babelfish processes speech in 320 ms chunks and either emits translation tokens or waits after each chunk, without voice activity detection or a separate read/write policy. A bounded audio window and text context enable translation of unsegmented streams of arbitrary length. Across 11 sentence-level and long-form test sets, Babelfish achieves the highest COMET scores on 10 sets and the highest CometKiwi scores on 9 among the evaluated systems, including Hy-SimulMT and four commercial simultaneous interpretation services. It outperforms Hy-SimulMT in COMET on all 11 sets, with average gains of 2.9 points for English-to-Chinese and 2.3 points for Chinese-to-English. Average LAAL is 1.74 s and 2.08 s for the two directions, respectively. Latency is lower than Hy-SimulMT on 7 sets. Babelfish also achieves lower reported latency than the commercial services, although their wall-clock measurements include network and server-side processing delays. These results demonstrate a strong translation quality-latency trade-off among the evaluated systems. We release the model weights and inference code.

---


### 294. [Bidirectional Across Items, Sequential Within IDs: Hierarchy-Preserving Masked Discrete Diffusion for Generative Recommendation](https://arxiv.org/abs/2611.37093)

**<font color=#1a73e8>作者：</font>** Katherine Tieu, Dongqi Fu, Si Zhang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Generative recommendation represents items with hierarchical semantic IDs (SIDs) and casts next-item prediction as sequence generation. Autoregressive language models preserve the coarse-to-fine order imposed by residual quantization but apply the same causal factorization across the interaction sequence. Masked discrete diffusion enables bidirectional learning across items; however, independently masking SID components can expose a fine residual code while hiding its required coarse prefix. We introduce Hierarchy-Preserving Diffusion (HPD), a masked discrete diffusion language modeling formulation that separates two dependency levels: (1) Across SIDs, full self-attention captures relations across the interaction sequence. (2) Within each SID, prefix-independent masking restricts each corrupted sequence to an observed prefix followed by a masked suffix. HPD combines this corruption with a training pipeline that first optimizes new SID-token embeddings and output weights with a fixed backbone and then jointly optimizes all parameters. Catalog-constrained beam search decodes the target SID from coarse to fine. HPD requires no task-specific architectural changes. Across three domains, Industrial and Scientific, Office Products, and Baby Products, we compare Qwen3-8B/LLaDA-8B-Base and Qwen2.5-7B/Dream-7B-Base autoregressive/diffusion large language model (AR-LLM/dLLM) pairs. At the final checkpoint, HPD achieves higher Hit Rate and NDCG than its matched AR-LLM at every evaluated cutoff. In the 8B LLaDA comparison, HPD obtains the best or tied-best score across all 18 metric--domain combinations. Comparisons with standard MDLM and DiffGRM evaluate HPD against alternative masked discrete diffusion objectives. An ablation shows that the proposed HPD pipeline outperforms the SID-token-only variant on every metric for Dream-7B-Base on Industrial and Scientific and LLaDA-8B-Base on Baby Products.

---


### 295. [Localizing and Fixing the Instability of Hadamard Rotations on 4-bit Vision Transformers](https://arxiv.org/abs/2611.37100)

**<font color=#1a73e8>作者：</font>** Keshan Yang, Xiaowen Duan, Zelin Yang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Hadamard rotations make 4-bit weights and activations (W4A4) practical for large language models, whose activations tend to concentrate in a few outlier channels. However, on some vision transformers, such as DINOv3, the unsigned Hadamard that these methods apply online loses much of the accuracy. We trace this loss to the GELU output entering the second MLP layer (fc2): its channel means do not cancel, so a full-width Hadamard collects each token's channel sum into one coordinate that sets the quantization range. The same coordinate appears in GELU and ReLU language models and is absent in SwiGLU models. Random signs remove it but cost a separate pass at fc2. We instead propose a grouped Hadamard (GH) that rotates the fc2 input in groups of 64 channels. GH bounds the coordinate and runs inside the kernel of the first MLP layer (fc1) that produces the input, at 0.7 to 2.3\% of encoder latency. On ImageNet, inserted before the unchanged quantizers of four post-training quantization (PTQ) methods, GH improves all 28 method-model pairs. On the SAM2.1 image encoders, our INT4 engine built on GH and two frozen-weight corrections loses at most 0.4 mIoU against floating point and runs 1.12 to 1.27 times faster than the W8A8 path of the same engine, and 1.78 to 2.78 times faster than TensorRT FP16. Code and the INT4 engine are available at this https URL.

---


### 296. [CAUSE: Context-Anchored State Editing for Modality-Consistent Multimodal Unlearning](https://arxiv.org/abs/2611.37104)

**<font color=#1a73e8>作者：</font>** Xinghao Li, Chenchen Tan, Youyang Qu 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Multimodal large language models (MLLMs) can disclose memorized factual associations through both visual evidence and textual query information. Achieving modality-consistent forgetting remains a fundamental challenge in multimodal unlearning, as suppressing target knowledge through one modality does not necessarily prevent its recovery through another. Moreover, the entanglement of target and retained knowledge in shared representations complicates selective forgetting. We propose CAUSE, Context-Anchored Unlearning via State Editing, a multimodal unlearning framework that establishes the context-to-answer transition as a shared intervention interface across modalities. CAUSE calibrates factual suppression according to identity-related differences in predictive support and adaptively coordinates modality-specific suppression objectives. To preserve non-target knowledge, CAUSE combines multi-view distillation with modality-specific gradient protection while keeping the pretrained backbone frozen. Experiments on MLLMU-Bench and UMU-Bench demonstrate that CAUSE can achieve effective factual suppression across multiple tasks, including classification, cloze completion, and generation, with more consistent forgetting across visual and textual access routes. It also achieves a stronger unlearning-retention trade-off than representative LLM and MLLM unlearning baselines.

---


### 297. [LineageForge: Large Language Model for Constructing Verifiable Smart Contract Vulnerability Datasets at Scale](https://arxiv.org/abs/2611.37105)

**<font color=#1a73e8>作者：</font>** Yucheng Huang, Jinbo Wen, Jiawen Kang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Smart contract vulnerabilities pose serious security risks to decentralized applications. Given that deployed smart contract code is generally immutable, detecting vulnerabilities before deployment is crucial. Smart Contract Vulnerability (SCV) datasets play a key role in developing and evaluating vulnerability detection tools. Existing SCV datasets are commonly constructed through tool-based labeling, manual curation, or predefined vulnerability injection. However, these approaches face three key challenges: First, vulnerability samples often lack traceable origins in real-world security incidents. Second, ground-truth labels often lack empirical validation. Third, the number of instances per vulnerability type remains limited even when both provenance and validation are available. To address these challenges, we present LineageForge, a framework that leverages Large Language Models (LLMs) to construct verifiable SCV datasets at scale from vulnerabilities exploited in real-world attacks. LineageForge consists of two modules: 1) The incident-guided discovery module identifies compatible contracts whose business logic supports the target vulnerability and collects supporting source evidence. 2) Guided by this evidence, the Evidence-Grounded Contract Construction (EGCC) module constructs a protected contract free of the target vulnerability and derives its vulnerable counterpart through targeted code changes. EGCC then adapts and executes the attack against both versions. Based on seven real-world incidents, LineageForge produces 1,059 validated instances, each pairing a protected contract with its vulnerable counterpart and providing executable proofs of concept and the execution environment for reproducible verification. LineageForge is available at this https URL.

---


### 298. [TEEM: Task-Guided Event Evidence Memory for Long-Horizon Manipulation](https://arxiv.org/abs/2611.37109)

**<font color=#1a73e8>作者：</font>** Bang Hu, Jiacheng Liu, Ping Chen 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Memory remains a challenge in long-horizon robotic manipulation, particularly for VLA policies that must rely on visual information that may disappear before a later action requires it. We introduce \textbf{TEEM} (\emph{Task-Guided Event Evidence Memory}), which uses subtask-linked targets to guide the sampling of task-relevant visual evidence. At initialization, a VLM planner organizes the instruction into ordered, subtask-linked targets and evidence descriptions. During execution, we use motion prominence $P$ to identify observations near deceleration-to-stability transitions, target-conditioned visual quality $Q$ evaluates the active target regions, and temporal stability $S$ selects a representative RGB observation for each plan node. TEEM supplies these observations through the receiving policy's native memory pathway without changing its backbone or action-generation mechanism. We evaluate TEEM with MemoryVLA on LIBERO-Long, with EventVLA on RoboTwin-MeM, and on three physical-robot tasks. On LIBERO-Long, TEEM matches or improves success on every evaluated task, raising mean success from 90.0\% to 91.8\% on Long-10 and from 93.4\% to 94.2\% on the selected Long-90 subset. On RoboTwin-MeM, TEEM reaches an 86.0\% mean success rate, compared with 77.1\% for EventVLA under the same evaluation. On a DOBOT CR5V, TEEM also achieves remarkable improvement with the 5$\pi_{0.5}$ policy. These results show that TEEM can improve access to earlier visual evidence across distinct VLA memory pathways and physical-robot execution.

---


### 299. [EvidenceAgentBench: rubric-scored evaluation of LLM agents on clinical evidence synthesis](https://arxiv.org/abs/2611.37125)

**<font color=#1a73e8>作者：</font>** Abdurrahman Gumus  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Clinicians increasingly ask language models what the evidence says about a treatment, and agents that search the literature are now practical. Whether their answers match the best available synthesis, and state its certainty correctly, is rarely measured. EvidenceAgentBench is a benchmark of 65 clinical PICO questions from 50 Cochrane systematic reviews published between July and October 2026, newer than the published training cut-offs of major commercial models. An agent searches PubMed and Europe PMC and submits a structured answer, which an LLM judge grades criterion by criterion against an item-specific rubric: direction, estimate, GRADE certainty and its wording, harms, and penalties such as unretrieved citations and overclaiming. All inference and grading run locally. For four open-weight agents (780 Open and 160 Clean-room rollouts), mean Open scores, where the review can be found, were 0.839 to 0.895; no pair of agents could be ranked, and certainty-matched wording was the most frequent loss (19% to 33% of rollouts), worded too strongly in 78% of those answers. Answers that read the review failed in 2.3% of cases, against 29.8% of those that never retrieved it. With the review hidden and the tools stopped at its search date, scores fell to 0.320 to 0.570, and a run with twice the message budget showed that the Clean-room ranking depends on the budget. A second judge from another model family agreed with the first on 94% of Open criterion decisions and left the wording result unchanged; one penalty, for citing an irrelevant source, carried most of the disagreement and moved agent rankings. The rubrics are author-drafted: their physician review is under way and blinded physician grading of 52 answers frozen in advance is planned, under a pre-specified protocol; both will be reported in a revised version. Code, items, rubrics and most transcripts are openly released.

---


### 300. [EngineTailor: Minimal Complete Inference Engines for Agent-Driven Optimization](https://arxiv.org/abs/2611.37129)

**<font color=#1a73e8>作者：</font>** Haiyan Qin, Rui Wan, Jinchen Han 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Production inference frameworks such as vLLM and SGLang span models, devices, schedulers, and workloads. Their breadth creates a large, coupled optimization surface: retrieving editable fragments does not give a coding agent a coherent view of the complete execution path or a change's end-to-end effects. EngineTailor instead provides each model-device-workload target with a minimal but complete inference engine. It excludes unrelated serving functionality while retaining the target's complete execution and verification path. A Manager Agent turns measured bottlenecks into bounded tasks for fresh Worker Agents, while a protected acceptance plane admits only independently verified changes that pass correctness and clear a target-specific performance bar. Verified changes strengthen the current target engine, while reusable implementations and their applicability conditions accumulate in a shared substrate for re-qualification on later targets. We evaluate seven targets spanning autoregressive LLM, embodied VLA, and interactive world-model inference; four are edge-oriented. On a matched Qwen3-4B/SM100 BF16 task under the same agent configuration, EngineTailor obtains verified prefill gains after matching token-generation latency, whereas five direct SGLang attempts yield no admitted improvement. On Jetson AGX Orin, the accepted strict-BF16 Pi0.5 product reduces end-to-end action latency by 43.0% relative to PhyAI (190.3 versus 333.9 ms). On SM100, re-qualifying a fixed-contract graph boundary for Qwen raises concurrency-16 (c16) throughput from 3078.6 to 4654.8 tokens/s (51.2%). These results show that target-scoped engines can evolve without discarding reusable implementation knowledge. Source code and artifacts are available at this https URL.

---


> [!TIP]
> 当前位于：**251-300**（第 6/9 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | **251-300** | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-436](./part-09.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
