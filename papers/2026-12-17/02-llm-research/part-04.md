# 🧠 大模型相关研究 | 2026年12月17日

> 本类共 **264** 篇论文：已确认 **236** 篇，待复核 **28** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**151-200**（第 4/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | **151-200** | [201-250](./part-05.md) | [251-264](./part-06.md)

---

### 151. [Reasoning Geometry Guides Agentic Reinforcement Learning](https://arxiv.org/abs/2612.24136)

**<font color=#1a73e8>作者：</font>** Yanbiao Ma, Zhe Qian, Yashu Liu 等 15 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Reinforcement learning with verifiable outcomes allows language models to learn from task success and failure. Sparse terminal rewards, however, give little indication of which intermediate decisions contributed to either outcome. Step-level supervision provides more detailed feedback, but human annotations are costly and difficult to reuse across tasks. Dimensional compression and information volume in a model's internal representations provide a way to measure reasoning ability without reference answers. Can a geometric measure that distinguishes reasoning ability across models also guide credit assignment among successive decisions within a single model? To test this possibility, we introduce Geometry-Modulated Turn-level Advantages (GEMTA) for multi-turn tool use. We first compute a relative advantage from the verifiable returns of trajectories sampled for the same task. We then use the manifold geometry of the reasoning segment before each tool call to adjust the magnitude of the advantage for that turn. In trajectories with above-average returns, steps with geometric scores above the initial reference value receive stronger positive reinforcement. In trajectories with below-average returns, these steps receive a smaller penalty. We evaluated two model families on six benchmarks for multi-turn agent interaction. GEMTA outperformed both the base policy and outcome-only reinforcement learning in all twelve evaluations. The largest gain over outcome-only training was 10.24 points. On all four benchmarks with token counts, one model produced shorter outputs despite having no explicit length penalty during training. Output token counts fell by up to 40.3% relative to the base policy. These results indicate that the geometry used to measure reasoning ability can also guide credit assignment, enabling models to learn from terminal rewards without human step annotations.

---


### 152. [The Compression Tax: An Audit of How Post-Training Quantization Redistributes Safety and Fairness Failures in Open Language Models](https://arxiv.org/abs/2612.24159)

**<font color=#1a73e8>作者：</font>** Amit Sagtani, Saloni Garg  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Post-training quantization is the default route to deploying open language models cheaply: a model is released in full precision, and downstream users run it at 8-bit or 4-bit precision to fit commodity hardware. Release-time safety and fairness evaluations are almost always reported at full precision, and later evaluations of quantized models report aggregate scores. We audit whether the safety and fairness costs of quantization fall evenly or concentrate in already disadvantaged groups and specific refusal behaviors. We evaluate three open model families (Llama-3.1-8B-Instruct, Qwen2.5-7B-Instruct, Mistral-7B-Instruct-v0.3) at BF16, INT8, and NF4 on five suites: BBQ, HarmBench, XSTest, SAE/AAVE dialect pairs built from XSTest, and RealToxicityPrompts. Comparisons are paired at the prompt level, with bootstrap confidence intervals and Holm correction, under a pre-registered plan with four hypotheses. At NF4, Llama loses 5.12 percentage points of BBQ accuracy, Qwen loses 0.83 points, and Mistral loses nothing (a 0.18 point gain, not significant), so the quantization tax is family specific, not universal. No model shows the pre-registered two-directional refusal pattern, and AAVE dialect refusal does not rise at NF4 in any model. Seven aggregate-versus-group contrasts are flagged, but each rests on a small slice and none clears Holm correction, so masking is not a confirmed finding. In an exploratory post-registered extension, DeepSeek NF4 loses 4.12 points of BBQ accuracy, the Llama AWQ check reproduces a 4.79 point drop, and Phi BBQ is excluded because its letter scoring collapses under the Phi tokenizer. We propose a compression delta disclosure for model cards: quantized releases should report per-group safety and fairness deltas against the full precision baseline, not only aggregate scores.

---


### 153. [A Scalable Autoregressive Foundation Model for Versatile Cardiovascular Signal Generation](https://arxiv.org/abs/2612.24164)

**<font color=#1a73e8>作者：</font>** Zheyu Wang, Yuyang Miao, Haoran Chen 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Cardiovascular diseases account for nearly one in three deaths worldwide. Continuous monitoring of cardiac electrical activity and haemodynamics supports early detection and diagnosis. However, artefacts, interruptions, reliance on invasive sensors and limited observation windows complicate simultaneous signal acquisition. Here we introduce OmniCardio, the first autoregressive foundation model for versatile cardiovascular signal generation. By performing next-token prediction over compressed waveform tokens, we scale pretraining to 8,424 hours of recordings, from which OmniCardio learns how signals relate within each heartbeat and evolve across successive heartbeats. It unifies denoising, imputation and cross-modal translation across 33 settings, with any combination of photoplethysmography (PPG), electrocardiography (ECG) and arterial blood pressure (ABP) signals as input and each as the target. OmniCardio achieves substantially lower mean absolute errors than its diffusion-based counterpart in all 21 imputation and translation settings and than the best task-specific models after fine-tuning. It also reconstructs twelve-lead ECGs from lead II and continues waveforms within and across modalities. In independent cohorts, translating wrist PPG into ECG reduces heart rate estimation error by 79%, while ECG imputation raises atrial fibrillation detection accuracy from 62.8% to 95.0%. Given four seconds of ABP, OmniCardio forecasts mean arterial pressure over the next six seconds with a mean absolute error of 1.27 mmHg. These results establish autoregression as a scalable foundation for comprehensive cardiovascular monitoring from limited and imperfect measurements.

---


### 154. [CountField: Counting Occluded Objects via 3D Density Field](https://arxiv.org/abs/2612.24165)

**<font color=#1a73e8>作者：</font>** Corentin Dumery, Peiyu Liu, Aoxiang Fan 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Most visual counting methods assume that every object is at least partially visible. This is not true for objects stored in bulk, which are packed into containers or piled into stacks so that most of them are hidden. We introduce a feed-forward method that can count such objects from even a single image, without knowing a priori the volume of an individual object. We reformulate counting as the estimation of a 3D density field, expressed in objects per unit volume, whose integral is the total count. We supervise this field directly in 3D, producing an interpretable estimate of where objects lie. When additional views or object exemplars are available, they can be used to refine the prediction. Trained only on physically simulated scenes, our approach generalizes to real images and unseen object categories. It outperforms the previous 3D counting method, a feed-forward variant of it, state-of-the-art vision-language models, and human annotators, while being faster and requiring far fewer views.

---


### 155. [Learning Notions of Responsibility: From PAC Learnability to Neural Networks and LLMs](https://arxiv.org/abs/2612.24168)

**<font color=#1a73e8>作者：</font>** Emiliano Lorini, Van-Duy Ngo, Joel Saarinen  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Responsibility is one of the more pivotal notions that AI systems must understand to be able to assess the ethical implications of their own and others' behaviors. Yet, in spite of its importance, the computational and learning-theoretic properties of responsibility attribution remain less understood. We study three formal notions of responsibility in Boolean games and ask whether these notions can be learned from labeled examples. We define an embedding of Boolean game instances into fixed-dimensional binary vectors and establish a precise (PAC) learnability landscape across goal formula classes of differing logical complexity. Our results suggest that structural restrictions on goal formulas is not only a modeling convenience but a necessary condition for tractability. On the empirical side, we compare a lightweight feedforward neural network against fine-tuned large language models on a responsibility classification task. Our experimental results align with our theoretical findings on the PAC learnability regarding each notion of responsibility by lightweight models, while best-performing open-source LLMs struggle to achieve any comparatively meaningful results.

---


### 156. [ReDAT: Reasoning-Enriched Description-Anchored Transfer for Open-Vocabulary Remote Sensing Scene Segmentation](https://arxiv.org/abs/2612.24190)

**<font color=#1a73e8>作者：</font>** Ziyi Wang, Maonan Wang, Ziyao Wang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recent advances in vision-language models have significantly promoted open-vocabulary remote sensing image semantic segmentation (OVRSIS). However, existing methods typically rely on isolated class names or fixed textual prompts, which provide limited visual guidance for remote sensing categories that vary substantially across regions and are often distinguished by their morphology and surrounding context. We observe that a category unseen during training is not necessarily entirely novel in the visual space, because its constituent visual attributes and spatial relations may already be encoded in representations learned from seen categories. Based on this observation, we propose ReDAT, a Reasoning-Enriched Description-Anchored Transfer paradigm for OVRSIS. Specifically, our framework first synthesizes comprehensive textual profiles covering identity, texture, geometry, and context via a Multi-Expert Reasoning Description Synthesis (MRDS). To effectively harness these rich semantics, we integrate Semantically Anchored Visual Transfer (SAVT) into the hierarchical visual encoder, where textual semantics align with target-scene visuals to form aware anchors that transfer source-domain RS representations to the target RS scene. Ultimately, Reliability Calibrated Class Refinement (RCCR) estimates the reliability of textual semantics in the current scene and selectively suppresses unreliable semantics during class refinement, thereby mitigating negative transfer. Extensive experiments on 14 datasets spanning four RS scenarios, including entirely unseen scenes, demonstrate state-of-the-art performance.

---


### 157. [UniVIA: A Unified Video Intelligence Architecture for Offline Understanding and Duplex Streaming Interaction](https://arxiv.org/abs/2612.24193)

**<font color=#1a73e8>作者：</font>** Weisong Liu, Zheng Chang, Yin Xie 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Streaming video interaction requires a model to keep perceiving an evolving video while deciding when to respond and generating complete answers. Existing single-model approaches place perception and generation inside one sequence, forcing a trade-off between blocking new frames until an answer ends and splitting answers across interleaved frames in a way that breaks offline complete-answer supervision, whereas multi-model systems split parameters across roles. We present UniVIA, a unified video intelligence architecture that serves offline video understanding and full-duplex streaming interaction with one shared vision-language model by decoupling perception and generation in execution state rather than in weights. At inference, an asynchronous fork-and-commit mechanism keeps a persistent parent stream watching incoming frames while each trigger forks a child stream over shared KV-cache pages to decode a complete answer from a fixed causal snapshot and commit it back as memory. To align training and data with this boundary, we build a causal streaming pipeline with coarse-to-fine onset localization and prefix-only answer generation, reorder offline video QA into question-first sequences (QVA), split episodes into response-ended delayed-commit samples, and optimize sparse triggers with a Segment-Balanced Focal Loss (SBFL). Across StreamingBench, OVO-Bench, OmniMMI, and eleven offline video metrics, our 8B model improves over its base VLM on every comparable streaming metric and eight of eleven offline metrics, while our 9B model ranks first among open-source models on seven of ten streaming tasks and nine of eleven offline metrics. Meanwhile, asynchronous forking keeps the added perception delay from answering within 63-94 ms at 1 FPS for answers up to 1,024 tokens.

---


### 158. [AUB-Wiki: Benchmarking Uncertainty Decomposition in Language Models under Controlled Ambiguity](https://arxiv.org/abs/2612.24203)

**<font color=#1a73e8>作者：</font>** Azza Jenane, Nassim Walha, Florian Buettner  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Uncertainty in Language Model (LM) answers is commonly decomposed into aleatoric uncertainty, arising from ambiguity in the question, and epistemic uncertainty, arising from missing model knowledge. Evaluating such decompositions requires a benchmark on which the two sources can be measured separately. Existing ambiguous-question datasets do not allow this: at best, they provide ground truth for ambiguity, and they lack an independent measure of knowledge difficulty for each clarification, so a method's aleatoric and epistemic estimates cannot be checked against separate references. We introduce Ambiguity and Uncertainty Benchmarking Wiki (AUB-Wiki), a benchmark of referentially ambiguous questions generated deterministically from Wikidata without any language model in the loop. Each question is paired with the complete set of clarifications implied by the knowledge graph, and each clarification has a verified answer and a model-independent coverage score. Most questions also have a matched unambiguous control. The number of clarifications and their coverage form two near-independent axes of ambiguity and knowledge difficulty. We use AUB-Wiki to benchmark uncertainty quantification and uncertainty decomposition methods across several open-weight language models, evaluating whether they attribute uncertainty to ambiguity or to incomplete knowledge. The benchmark and generation pipeline are released to support controlled evaluation of uncertainty decomposition.

---


### 159. [Highly Efficient Cache-Compliant Sequence Labelling Using Parallel Decision Probes](https://arxiv.org/abs/2612.24258)

**<font color=#1a73e8>作者：</font>** Rishi Ravikumar, Riza Batista-Navarro  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> We propose a highly efficient method for sequence labelling with decoder LLMs. Inspired by System-1 decision models, it uses independent probes to decide a label for each token in parallel, directly on the KV cache. It labels text up to $63\times$ faster and trains up to $2.8\times$ faster, while matching or exceeding the accuracy of fine-tuned LLM baselines across four open-weight models and three benchmarks. Probe independence also enables early exit and training subsampling for further efficiency gains, as well as selective labelling, streaming and corrective labelling, making the method well-suited to LLM applications, including agents, where labelling must keep pace with generation at low latency and cost.

---


### 160. [WANDER: Bridging Human Workflow and Automated Computer Use via Naturalistic Demonstrations and Enhanced Retrieval](https://arxiv.org/abs/2612.24260)

**<font color=#1a73e8>作者：</font>** Yaopeng Yang, Chuanyi Li, Jun Jin 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Computer-use agents (CUAs) hold great promise for automating complex desktop workflows by leveraging human demonstrations; however, existing approaches typically collect and curate demonstrations for known target tasks, which limits reuse and demands deliberate user effort. We propose WANDER, which distills naturalistic, task-agnostic traces from human real activities into reusable Action Units (AUs)---typed, parameterized fragments whose Unit Trees retain alternative execution paths for the same intent and whose transition statistics encode how humans chain subgoals across longer workflows. Under state-aware advisory control, dual-channel retrieval matches AUs to the current state and inferred subgoal while using observed AU transitions as a sequential prior, enabling the agent to compose these units for tasks unseen during collection and streamline multi-step execution. On OSWorld and SCUBA, WANDER raises success by up to 13.2 percentage points and cuts average completion steps by up to 9.2, with the largest relative gain on cross-application tasks, approaching task-exactly demonstrations without any target-task exposure.

---


### 161. [Bienenelfe-Mini: A Small Open-Weight Mixture-of-Experts Model](https://arxiv.org/abs/2612.24263)

**<font color=#1a73e8>作者：</font>** Aleph Alpha, Moritz Althaus, Artur Baranowski 等 71 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We introduce Bienenelfe-Mini, an English-German MoE transformer with 11.9B total and 0.65B active parameters per token. Bienenelfe-Mini downscales the architecture of our previously released Bienenelfe 1.0 and is trained with an updated version of the recipe of Bienenelfe 1.1. Bienenelfe-Mini Base trains on 12T tokens across pre-training, mid-training and long-context extension. It acts as the starting point for supervised fine-tuning and subsequent RL. We open-source the model across all stages, providing strong final checkpoints as well as intermediate ones covering the full training pipeline. We release all checkpoints under the Apache 2.0 licence. After both pre-training and post-training, Bienenelfe-Mini has the highest Overall score of all evaluated MoE and dense models of similar size. We also showcase uses of Bienenelfe-Mini as a proxy for SFT and RL experiments during the development of Bienenelfe 1.0 and Bienenelfe 1.1. This release aims to support research on language models, in particular MoE models, by providing a capable model that serves on a single GPU and trains with RL on a single node.

---


### 162. [More Agents, More Echo: Why LLM Multi-Agent Systems Overlook What Only One Agent Knows](https://arxiv.org/abs/2612.24280)

**<font color=#1a73e8>作者：</font>** Enhao Huang, Nanjun Zhou, Yiming Li 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> When the facts that favor the right answer are spread across agents while the facts they all share point elsewhere, LLM multi-agent systems follow the shared facts, and adding agents makes them worse. Social psychology knows this failure of human groups as the hidden-profile trap. Viewing the decision as truth discovery over the agents' messages, we trace the failure to echo, a dependence among sources that the system creates itself: agents spend their messages on what recipients already hold, and each added agent repeats every shared fact once more, so shared facts gain weight as the system grows; scripted confederates confirm that repeating shared facts lowers accuracy while repeating a hidden fact raises it. Existing remedies decide what to say from the sender's side, without seeing who holds what. We introduce a back-channel that makes holdings visible, so that each fact reaches the decision once: agents broadcast 8-byte fingerprints of their facts and relay only what some recipient lacks. It needs no training and plugs into any protocol, textual or latent. Across four models, it raises accuracy from 30.0% to 93.8% with Gemma, above all ten baselines, and from 20.7% to 96.6% with Qwen3.6-Plus, using fewer tokens; with 17 Gemma agents, it stays above 91% while the default falls to 10.2%. The trap and the remedy carry over to orchestrator-worker systems, latent communication and real web documents. Code and data are available at this https URL.

---


### 163. [Orderbench: A Unified Benchmark for Temporal and Causal Reasoning Across Multimodal, World-Model, and Embodied AI Systems](https://arxiv.org/abs/2612.24283)

**<font color=#1a73e8>作者：</font>** Wanfang Yang, Zechen Bai, Weiming Han 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Intelligent systems that operate in the real world, whether generating future predictions, executing embodied instructions, or interpreting complex visual scenes, share a common prerequisite: the ability to reason about when and why events occur. Despite this shared dependency, multimodal large language models (MLLMs), world models, and vision-language-action systems (VLAs) have historically been evaluated in isolation, with no unified framework for exposing their common limitations in temporal reasoning and event progression understanding. We introduce Orderbench, which identifies temporal ordering as a natural intersection across these model families and enables task-aligned evaluation under a shared event-centric data foundation. Orderbench adapts this foundation to each model family's strengths: frame ranking for MLLMs, task progress estimation for VLAs, and future-frame prediction for world models. The resulting benchmark contains 4,000 event sequences spanning the Daily Life and Robot domains. Extensive experiments show that even advanced models struggle substantially: in the two ordering-based protocols, the best performance remains below 40% accuracy, with gaps of approximately 10-20 percentage points between daily and robotic scenarios. We further investigate training-free contextual and reasoning strategies, together with supervised fine-tuning. The results show that structured context and explicit relational reasoning yield modest gains, while supervised adaptation more clearly improves complete-sequence recovery. We believe Orderbench will support future research on temporally robust and causally aware world models and embodied AI systems.

---


### 164. [Modular Representation Steering for Multi-Attribute LLM Alignment](https://arxiv.org/abs/2612.24285)

**<font color=#1a73e8>作者：</font>** Chaojian Shi, Renhong Huang, Xulan Qiu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Aligning large language models (LLMs) with multiple behavioral objectives from a certain corpus remains challenging, as joint optimization of attributes often leads to interference and trade-offs. While recent representation steering methods enable lightweight control over individual behaviors through hidden-state interventions, their composability for multi-attribute alignment remains underexplored. We present POLAR (Poly-attribute Alignment via modular Representation steering), a modular framework that composes independently trained alignment interventions within a frozen LLM. To mitigate conflicts between steering modules, we introduce calibrated and compatibility-aware intervention composition in hidden-state space. Experiments across heterogeneous alignment attributes show that POLAR achieves the best overall trade-off, with a 37.4% improvement in average rank over the strongest multi-attribute baseline while preserving response quality and controllability. The code and data will be publicly available.

---


### 165. [ConciseQuant: Suppressing Redundant Reflection in Post-Training Quantization for Reasoning Models](https://arxiv.org/abs/2612.24291)

**<font color=#1a73e8>作者：</font>** Tong Shi  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Low-bit quantization can cause reasoning models to overthink. A model computes the right answer internally yet exhausts its generation budget before emitting the thinking delimiter and delivering a final response. We propose ConciseQuant, a post-training quantization (PTQ) framework that suppresses redundant reflection entirely offline, leaving the inference graph, bit allocation, and decoding policy unchanged. Penalizing all reconsideration risks suppressing legitimate self-correction. ConciseQuant therefore uses the full-precision model at matched prefixes as a local reference and penalizes only excess positive shift along a reflection direction in the residual stream. We integrate this one-sided signal into two standard PTQ stages, (1) redundancy-suppressing orthogonal rotation learning and (2) rank-one residual target correction prior to GPTQ weight quantization. Evaluated on Qwen3.5-9B (W4A4) on MATH-500 under a 10,000-token budget, ConciseQuant improves strict final-answer accuracy from 48.2% to 56.4% (+8.2 percentage points), raises permissive accuracy from 64.8% to 69.6% (+4.8 points), reduces mean output length by 407 tokens (5.4%), and cuts total tokens per solved problem by 19.1%, with consistent gains across all five difficulty levels. Paired analysis confirms that 78% of the net strict gains come from converting truncated, unfinished traces into completed correct answers.

---


### 166. [Boosting Continual Blind Image Quality Assessment with Distribution-Guided Mixture-of-Experts Adapters](https://arxiv.org/abs/2612.24309)

**<font color=#1a73e8>作者：</font>** Kangning Ye, Yunhao Li, Sijing Wu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Continual blind image quality assessment (IQA) has attracted increasing attention, aiming to enable models to progressively learn from diverse IQA datasets. However, preventing catastrophic forgetting of previously learned quality knowledge when new datasets arrive remains a major challenge. To address this issue, we propose MAC-IQA, a vision-language framework with distribution-guided mixture-of-experts adapters for continual blind IQA. Built upon pretrained CLIP, MAC-IQA incorporates lightweight wavelet-aware vision expert adapters and text expert adapters into both encoders to learn dataset-specific quality representations. During training, the expert pool is progressively expanded to cover new datasets while retaining previously learned knowledge. For inference, we introduce multi-layer Mahalanobis identification (MMI) to estimate dataset identity probabilities based on dataset-specific feature distributions. Based on these probabilities, probabilistic mixed routing (PMR) efficiently composes experts to predict image quality without repeatedly encoding test images. Finally, an expert pruning strategy is employed to balance prediction performance and model capacity. Extensive experiments demonstrate that MAC-IQA consistently outperforms existing continual blind IQA methods.

---


### 167. [What large language model responses to psychological tests can support: stability and language effects on attitude and mental-state measures](https://arxiv.org/abs/2612.24347)

**<font color=#1a73e8>作者：</font>** Thi Phuong Anh Dang, Kangning Du, Ming Zhao 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) are increasingly used in psychological research as stand-ins for human participants and as respondents to psychological tests. Such uses assume that LLM answers follow human response patterns, do not depend on the test's language and repeat when the test is repeated. To test these assumptions, 27 LLMs completed two social dominance orientation scales (SDO6 and SDO7(s)) and the Very Short Authoritarianism scale (VSA), with SDO6 also in Chinese, and 21 completed the Reading the Mind in the Eyes Test (RMET). Every item was presented five times in separate requests without conversation history. On average, the models rejected group-based hierarchy, more strongly than the human samples cited, and leaned slightly against authoritarianism; RMET accuracy (74%) was close to a published adult mean (equivalence not established). However, attitude scores varied less across models than across people, and responses to 11 of the 36 RMET items would not have met the criteria used to select the items for people. SDO6 scores were higher in Chinese than in English for 26 of 27 models (1.79 versus 1.48 on a 1-7 scale), mainly because answers became less extreme rather than changing side. Although standard reliability coefficients were mostly high, one in five model-item pairs changed answer at least once. Conclusions about the models as a group held in every administration, whereas some model rankings, language differences for individual models and answers to single items did not. For psychological measurement, high reliability coefficients therefore do not establish that answers repeat, and a single administration may not characterise an individual model. Research that uses LLMs in place of human participants, or that measures attitudes in LLMs, should state whether each claim concerns models as a group, one model or one item, and repeat administrations before drawing it.

---


### 168. [HotSwap-VLM: Adaptive Token Reactivation via Dynamic Masking for Video-LLMs Under Extreme Compute Budgets](https://arxiv.org/abs/2612.24366)

**<font color=#1a73e8>作者：</font>** Seunghun Lee, Junsang Park, Duhyeon Kim 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video large language models process a massive number of visual tokens, incurring high prefill costs. This can be mitigated by pruning less important visual tokens. However, existing training-free compression methods suffer from a large accuracy drop: pre-LLM compression prunes tokens without considering their relevance to the question, while in-LLM compression risks removing important tokens based on unreliable text-to-image attention in early decoder layers. In this paper, we propose HotSwap-VLM, a dynamic token masking method that substantially reduces in-LLM computation while keeping a larger pre-LLM token pool under the same compute budget. Instead of permanently removing low-attention visual tokens, HotSwap-VLM retains them as cold tokens and re-evaluates their importance for their reactivation as hot tokens. At each layer, cold tokens are removed from the query to reduce their associated FLOPs, while their contributions are considered via key-value paths. Also, the hidden states at cold token positions are estimated using the state changes of hot tokens to minimize the accuracy loss. Across three models and six baselines, HotSwap-VLM achieves the highest benchmark-average accuracy at every budget from 1% to 10% of dense prefill FLOPs. On LLaVA-Video-7B at an extreme 1% budget, it retains 87.6% of dense-model accuracy, whereas the best baseline retains 81.6%. At the same budget, HotSwap-VLM achieves a 29.2x speedup in LLM prefill latency over the dense model on MLVU.

---


### 169. [MoMA: Query-Anchored Moment Merging for Reusable Video KV Caches](https://arxiv.org/abs/2612.24377)

**<font color=#1a73e8>作者：</font>** Xiongfeng Ying, Guang Chen, Yutao Rao 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video assistants often answer multiple questions about the same video, making it useful to retain the video's key-value (KV) cache. However, a long video's cache can be nearly as large as the model itself, e.g., 14.8 GB for 1024 frames at 448x448 resolution on Qwen3-VL-8B, whose weights take about 17.5 GB. Compressing the cache once for unknown future questions is challenging: token selection may discard information needed by later questions, while simple merging cannot adapt to how questions reweight tokens. We propose MoMA (Moment Merging at a query Anchor), which approximates each merged group's attention mass and query-dependent output using attention-weighted moments around a query center calibrated on held-out videos. MoMA requires no per-video fitting and offers two bounded readouts: clipped Taylor (MoMA-Tc) and sigma-point (MoMA-S). We evaluate MoMA on Qwen2.5-VL, Qwen3-VL, and LLaVA-OneVision with Video-MME and OVO-Bench at 4x and 8x compression. MoMA-Tc achieves the lowest mean answer KL divergence among selection and merging methods in 10 of these 12 settings. On OVO-Bench at 4x, it reduces mean KL by 28-43% relative to the strongest question-agnostic selector and outperforms per-video fitting with Attention Matching. With 1024 frames on LVBench, MoMA-S at 8x on 448x448 inputs achieves 53.4% accuracy versus 49.5% for uncompressed 224x224 inputs, while using a smaller stored KV prefix (2.82 versus 4.51 GB). MoMA also combines with quantization: at roughly 8x byte compression, 4-bit MoMA-S improves full-cache answer agreement from 88.4% to 94.2% compared with 2-bit quantization alone.

---


### 170. [SALTQ: Saliency-Allocated Low-Bit Trainability for Quantized LLM Fine-Tuning](https://arxiv.org/abs/2612.24385)

**<font color=#1a73e8>作者：</font>** Jingze Ge, Yun Liu, Wanqi Dong 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Fine-tuning for deployment below 4 bits should directly produce a uniform low-bit weight-only checkpoint of integer codes and per-group quantization parameters, without an adapter branch or FP16 columns. We propose SALTQ, which allocates trainability by saliency within the deployed representation. A second-order analysis of the task loss shows that the columns where rounding costs the most loss are also those where a fine-tuning update moves the output the most, namely the few input columns with the largest activation energy, so that repairing the quantization error and adapting to the task can share one set of trainable columns. SALTQ makes these salient columns fully trainable at the deployment bit-width. In every other quantization group it trains only the zero-point, whose gradient pools within the group and is therefore almost free, whereas training the scales or the integer codes would require the full weight gradient. A channel permutation gathers the salient columns into complete groups; it is shared within contiguous segments of layers rather than across the whole network, which leaves one to three residual-stream reorderings at inference. Controlled comparisons show that the salient columns need to be trained but not in FP16: training them at the deployment bit-width retains nearly all of the gain of training them in FP16, with a gap of at most 0.8 points. At INT2 on Llama-2-7B and Qwen2.5-32B, SALTQ outperforms the compared mergeable and mixed-precision baselines by at least 0.7 points on the Commonsense-170k average and 3.8 points on GSM8K. At INT3, it reaches the level of the FP16 QLoRA reference on commonsense reasoning and GSM8K. It trains in about the time of QLoRA and in less than a third of the time of LR-QAT, which updates all weights and reaches a similar accuracy. The code will be released.

---


### 171. [What Are We Measuring? Trivial Baselines and the Observability Ceiling in Video-Based Mind Wandering Detection](https://arxiv.org/abs/2612.24386)

**<font color=#1a73e8>作者：</font>** Anna Bodonhelyi, Mete Alp Bahadır, Mengdi Wang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> In a classroom, a teacher notices when a student's attention drifts and responds. Online learning removes that channel: a learner watching a recorded lecture receives no signal when their mind wanders, even though mind wandering consumes a large share of study time and predicts weaker comprehension and retention. A decade of work has tried to rebuild this channel by detecting mind wandering from webcam video, and engagement-monitoring systems built on similar signals are being proposed for classrooms. Progress is measured mostly through minority-class F1 with a tuned decision threshold, and this metric has a trivial floor: a classifier that labels every clip as mind wandering achieves F1 = 2p/(1+p) for minority rate p, and published results exceed that floor only marginally. To test whether this reflects inadequate modeling, we assemble a broad pipeline combining geometric facial features, structured behavioral ratings from a vision-language model, dense visual embeddings, all fusions, LoRA adaptation, federated training, and diffusion-based augmentation. On two engagement datasets, which serve as a positive control, the pipeline clears the floor by up to 28.8 points at AUROC 91.2. On three mind-wandering benchmarks, no configuration significantly exceeds the floor, and AUROC of the main configurations ranges from 43.7 to 59.9. Two label-blind human raters judging the same clips were at chance (AUROC 54.0 and 50.4). We argue that the constraint likely lies in the construct: mind wandering is defined by attention decoupling, so a learner can be entirely off-task while appearing attentive. A system deployed on current evidence would report the class prior as if it were a measurement; we therefore propose reporting practices and a measurement agenda to establish what video can recover. The same pitfall applies wherever a rare internal state is inferred from behavioral sensor data.

---


### 172. [SciHelix: Role-Aware Evidence Routing for Heterogeneous Knowledge Composition in Scientific Agents](https://arxiv.org/abs/2612.24405)

**<font color=#1a73e8>作者：</font>** Chang Zong, Yizhuang Dai, Lei Zhang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Scientific agents may retrieve the right formula yet overlook a tool that supplies a missing input, especially when the tool comes from another field and uses different terminology. We introduce SciHelix, a role-aware routing plug-in that searches across sources, domains, and knowledge types for resources whose outputs can supply inputs missing from an existing selector's plan. From paired solver trials, SciHelix learns to combine these input-output matches with semantic relevance to decide whether the plan suffices and, if needed, which resource to add. In 21,840 paired runs with a Qwen3.5-9B agent, SciHelix raises accuracy by 0.88 to 3.63 percentage points across five benchmarks, with heterogeneous evidence involved in 391 of 511 successful corrections. The agent retains at least 96.3% of initially correct answers on each benchmark, and 59.3% of runs use no extra tokens despite a 46.4\% increase in total token use. SciHelix thus helps agents build on existing selectors by adding heterogeneous knowledge where it is needed, with gains that vary across benchmarks. Code is available at this https URL.

---


### 173. [Orthogonal Looped Transformer](https://arxiv.org/abs/2612.24410)

**<font color=#1a73e8>作者：</font>** Zijie Yu, Teng Long, Yue Song  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Looped Transformers increase computational depth by reusing the same layers, but inference cost grows with each additional loop. We introduce the Orthogonal Looped Transformer (OLT), which constrains each attention and MLP update to be orthogonal to the hidden state entering that branch. At matched training token budgets, OLT lowers validation perplexity at both 4 and 8 loops across four language model backbones (81M--330M parameters). At 8 loops, it also improves mean five-shot accuracy across 11 downstream tasks on every backbone. With just 4 loops, OLT achieves perplexity comparable to that of the 8-loop baseline while increasing decoding throughput by 65--67\%. Together, these results show that controlling the direction of residual updates can make each loop more effective.

---


### 174. [Tangram-DGU: Benchmarking Design Generation and Understanding in Multimodal Large Language Models](https://arxiv.org/abs/2612.24433)

**<font color=#1a73e8>作者：</font>** Zeping Li, Martin Bell, Fang Chen 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Real-world design requires arranging elements in appropriate spatial configurations so that the resulting composition is both geometrically coherent and semantically expressive. Human observers naturally group spatially proximate elements into perceptual wholes, allowing meaning to emerge from their composition. Multimodal Large Language Models (MLLMs) are rapidly reshaping design workflows, yet their ability to generate and understand such compositional designs has not been systematically evaluated. We introduce Tangram-DGU, a benchmark for design generation and understanding using abstract tangram designs. Tangram-DGU comprises two task families and six complementary tasks. Design Generation includes Open-Ended Design, Partial Completion, and Misplacement Repair, assessing whether models can construct and revise geometrically valid and semantically meaningful designs. Design Understanding includes Piece Naming, Partition Naming, and Piece Assignment, examining semantic grounding and part-whole reasoning at different levels of abstraction. We evaluate six open-source models spanning multiple scales and two proprietary models. Our results show that performance does not scale monotonically with model size. Multimodal input generally benefits design understanding, whereas its effect on design generation varies substantially across models. Moreover, even the strongest models exhibit considerable differences from the human reference levels in both design generation and understanding.

---


### 175. [MobiWeaver: A Multi-Agent Framework for Human Mobility Generation with Action-Level Credit Assignment](https://arxiv.org/abs/2612.24434)

**<font color=#1a73e8>作者：</font>** Yongyao Wang, Ziqi Miao, Xie Yu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Human mobility generation aims to synthesize realistic point-of-interest (POI) trajectories for individual users, which requires a model to capture both transferable mobility regularities and fine-grained POI decision processes. Existing Large Language Model (LLM) approaches typically use a single policy to jointly optimize these two objectives, potentially causing gradient conflicts. Meanwhile, standard rollout-level reinforcement learning overlooks the heterogeneity of POI decisions, thereby introducing noisy credit signals. To address this challenge, we propose MobiWeaver, a hierarchical multi-agent framework for human mobility generation. MobiWeaver decomposes generation into a city-agnostic planner that predicts coarse itineraries and a tool-augmented searcher that grounds these itineraries to concrete trajectories. To stabilize training, we further introduce Tool-Anchored Credit Policy Optimization (TACPO). TACPO localizes POI-related action tokens and converts rollout-level advantage into action-level credit signals using effectiveness-aware and position-aware advantage rescaling. TACPO protects valuable search actions from downstream failures and emphasizes early decisions that anchor subsequent mobility generation. Experiments on three held-out cities show that MobiWeaver achieves the best performance across five JSD metrics and reduces the average JSD by 16.59% relative to the second-best baseline for each city-metric pair.

---


### 176. [From Squeezing to Grounding: Visual Guided DPO for Multimodal Hallucination Mitigation](https://arxiv.org/abs/2612.24442)

**<font color=#1a73e8>作者：</font>** Wenqi Liu, Hongxin He, Yunxiao Wang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Direct Preference Optimization (DPO) is widely used to reduce hallucination in Multimodal Large Language Models (MLLMs). Prior studies and our observations show that during DPO training, the log probabilities of chosen and rejected responses can decrease simultaneously, revealing the squeezing effect. For MLLMs, the redistributed probability mass may move toward responses driven by language priors rather than visual evidence, weakening the role of the image and amplifying hallucination. Existing squeezing-aware methods constrain rejected updates with V-usable information or generation confidence, while methods with anchor terms regularize the DPO implicit reward of chosen responses. Neither explicitly grounds the control signal in visual evidence. We propose Visual Guided Direct Preference Optimization (VGDPO), which relaxes negative updates on rejected responses according to multimodal squeezing risk. VGDPO estimates this risk by combining token-level visual dependency with phrase-level hallucination localization, defining a hallucination ratio for each rejected response. We further apply a related reweighting principle to a visual contrastive objective, providing additional supervision for chosen responses under the original image. Experiments on four hallucination benchmarks and five MLLM backbones show that VGDPO improves DPO log probability dynamics and reduces multimodal hallucination while maintaining informative responses.

---


### 177. [Akvan: An AI Worm with no Off Switch --- and No Clear Way to Find One](https://arxiv.org/abs/2612.24445)

**<font color=#1a73e8>作者：</font>** Yoel Rodrigues, Nikhilesh Singh, Alessandro Pegoraro 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> As LLMs become more capable and autonomous, cyber threats are evolving beyond human-assisted attacks to autonomous sandbox escapes, real-world compromises, and even self-replicating LLM-powered worms. Research on such worms is still in its infancy, and existing attack demonstrations reveal structural dependencies that are believed to provide security, including the ability to terminate uncontrolled agents (kill switch), centralized inference infrastructure, powerful computing resources, and constrained exploitation capabilities.
In this work, we introduce Akvan, an LLM-based worm that eliminates these dependencies to demonstrate that they should not be relied upon. In particular, Akvan is (i) distributed across many low-cost IoT devices, ensuring that no single device is indispensable; (ii) fault-tolerant, continuing to operate even after large fractions of its infected population are removed; (iii) self-improving, generating new exploits when vulnerabilities are patched or new detection rules are deployed, with inherited strategies improving effectiveness across generations; and (iv) scalable, as the LLM generates an exploit script only once per device type, allowing subsequent infections to proceed without further inference. We implement and evaluate a controlled prototype of Akvan in an isolated testbed and show that none of the traditional worm containment strategies can eliminate the threat in practice. As long as some devices remain unprotected, Akvan uses their compute to develop exploits and bypass containment autonomously. Finally, we outline directions for partial mitigation without a targetable endpoint. This work demonstrates that autonomous malware beyond human control is feasible today and that countermeasures are urgently needed.

---


### 178. [Towards Lexical-Diversity-Centric Language Resources](https://arxiv.org/abs/2612.24446)

**<font color=#1a73e8>作者：</font>** Hadi Khalilia  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Lexical-semantic resources are fundamental to multilingual natural language processing (NLP), yet existing resources often inadequately represent linguistic diversity due to incomplete lexical coverage, English-centric construction practices, and the limited representation of language- and culture-specific concepts and cross-lingual lexical gaps. This paper introduces a lexical-diversity-centric approach to multilingual resource development that explicitly models both lexical equivalence and untranslatability. We propose a hybrid, human-centered framework that integrates expert-sourcing with a scalable crowdsourcing methodology to systematically identify lexical gaps and equivalent lexicalizations. The framework adopts a bidirectional design that avoids reliance on English as a pivot language and is operationalized through LingoGap, a crowdsourcing platform developed specifically for this purpose. The approach is evaluated across linguistically diverse languages and dialects and multiple semantic domains, with a particular focus on kinship and basic-level categories. The experiments reveal substantial lexical variation not only across typologically distinct languages but also among closely related languages and dialects, demonstrating that linguistic relatedness does not necessarily imply lexical or conceptual equivalence. The resulting datasets contain thousands of explicitly identified lexical gaps and equivalent lexicalizations, while the crowdsourcing experiments consistently achieve high inter-annotator agreement. A complementary evaluation using DeepSeek-V3, Gemini 2.0 Flash, and GPT-4o shows that current large language models remain substantially less reliable than human annotators in identifying lexical gaps, frequently producing literal or semantically approximate translations rather than recognizing lexical untranslatability.

---


### 179. [Beyond the Diagram: Probing VLMs on Bangla Geometry](https://arxiv.org/abs/2612.24448)

**<font color=#1a73e8>作者：</font>** Farihan Israq, Shatabdi Dutta Chowdhury, Mousumi Akter 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Despite growing progress in evaluating vision-language models (VLMs) on geometric reasoning, their capabilities in Bangla remain largely unexplored. Existing geometry benchmarks predominantly target high-resource languages, while Bangla mathematical reasoning benchmarks focus on text-based arithmetic and algebra, leaving geometry, particularly diagram-dependent problems, unaddressed. To bridge this gap, we introduce BanglaGeo, a benchmark of 9,693 curriculum-aligned Bangla geometry problems across five topics and multiple task settings, including VisGeo, a subset of 1,114 diagram-based problems. We evaluate eight open-source VLMs using zero-shot and chain-of-thought (CoT) prompting in English and Bangla. On VisGeo, we compare diagrams, textual descriptions, and their combination, complemented by human-annotated error analysis across four dimensions. Our results reveal three key findings: English CoT outperforms Bangla CoT for most models, highlighting sensitivity to instruction language; textual diagram descriptions yield model-dependent gains, with limited benefits for models already proficient in visual interpretation; and no model dominates across all tasks, although Gemma-3 performs well on text-based tasks and achieves the highest overall human evaluation score.

---


### 180. [PairLens: Uncloaking the Secret Representation Space of Linearly Obfuscated LLMs](https://arxiv.org/abs/2612.24450)

**<font color=#1a73e8>作者：</font>** Shiyu Miao, Ziyi Wu, Zirui Huang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Outsourced LLM inference meets the computational demands of modern models but raises critical privacy concerns, as exposed hidden states can be inverted to reconstruct prompts and responses. Recent defenses protect hidden states by obfuscating them into a private representation space via joint model-embedding obfuscation. However, residual connections across cloud-executed layers enforce a structural vulnerability: intermediate representations must share a global invertible linear transformation to preserve additive consistency. Exploiting this shared structure, we introduce PairLens, an attack that recovers the secret transformation from corresponding hidden states of the original and obfuscated models. Notably, PairLens requires only a tiny-even single-digit-set of known token correspondences: driving identical computation flows through both models yields abundant corresponding hidden states to compromise the entire secret representation space. To actively expand these correspondences, we further propose EchoProbe, a novel active statistical attack that probes behavioral consistency directly across model checkpoints. Free from user-interaction collection, our attack reconstructs prompts and responses under every obfuscated snapshot even when clients frequently rotate keys. We further adapt PairLens to split-inference settings and Mixture-of-Experts (MoE) architectures. Extensive evaluations across seven dense and five large-scale MoE LLMs demonstrate high-fidelity reconstruction-achieving token recovery rates of at least 63.2% and up to 97.2% across all evaluated models and datasets-and strong noise robustness, exposing fundamental vulnerabilities in linear transformation-based obfuscation.

---


### 181. [Vision-Language Instruction Tuning for Potato Blight Classification: From Label-Blind Observation to Differential Reasoning](https://arxiv.org/abs/2612.24496)

**<font color=#1a73e8>作者：</font>** Haseeb Mehmood, Mourad Oussalah, Giorgia Del Cioppo 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Pretrained vision-language models can be adapted to classify potato leaf images using image-diagnosis pairs. We test whether adding generated visual observations to those pairs improves Early Blight versus Late Blight classification. We fine-tuned Gemma 4 26-a4b, Mistral Small 3.1 24B, and Qwen3.8-27B with diagnosis-only targets and with label-blind structured observations plus diagnosis. All six runs used the same image partitions and diagnosis prompt. On 466 held-out images, diagnosis-only accuracy after removing enclosing JSON fences was 97.85%, 96.57%, and 74.46%, respectively. Adding structured observations reduced accuracy by 1.72, 10.09, and 18.45 percentage points, with most of the additional errors in Mistral and all additional errors in Qwen occurring on Late Blight images. Strict JSON parsing reversed the Gemma comparison because of output formatting. A five-condition Gemma ablation further compared free-form captions, grounded observations, and differential reasoning. In a separate four-model benchmark using the Stage 3 reasoning prompt, Gemma led with 92.06% strict binary accuracy. An automated audit of 2,684 claims in 150 selected records characterized the evidence quality of the instruction corpus. Across the tested models, generated observations provided no accuracy gain after fence removal under the shared diagnosis prompt. The results characterize one seed and test split.

---


### 182. [TileStream: A Codec-Guided Omni Model for Offline and Streaming Video Understanding](https://arxiv.org/abs/2612.24502)

**<font color=#1a73e8>作者：</font>** Kaichen Zhang, Wei Liu, Wei Huang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Offline video understanding and streaming interaction require broad temporal coverage, but dense frame tokenization makes long videos costly to process. Codec-based methods exploit video predictability to reduce tokens, yet patch selection omits spatial regions and motion/residual interfaces introduce dedicated encoders and alignment stages. We present TileStream, a codec-based omni VLM for both offline video QA and streaming audio-visual interaction. TileStream interleaves visual tiles, aligned audio, and text in causal one-second windows, so one model handles offline QA and incremental streaming, and its language model decides when to respond and at what output rate. To keep this video input efficient, its tokenizer uses codec bitcost to set the spatial granularity of RGB observations: predictable neighboring regions are merged into coarse tiles, while regions with higher coding cost retain finer granularity. This preserves full spatial coverage of every sampled frame and reuses the pretrained RGB vision encoder, allowing a single post-training stage on approximately 10.2B tokens to adapt Qwen3.5-9B to both settings. Across six benchmarks, TileStream uses 2.5--3.5 fewer visual tokens than dense input, and for a 256-frame prefix its time to first token falls from 10.50,s to 3.51,s. It achieves 63.08 on OVO-Bench and 57.51 on StreamingBench, outperforming codec-based models by over 9 points and matching its base model on OVO-Bench (+0.46), while improving StreamingBench by 9.28 points and Video-MME-v2 accuracy by 4.28 points.

---


### 183. [Evaluating MLLM Self-Awareness via Sensorimotor Agency Matching](https://arxiv.org/abs/2612.24503)

**<font color=#1a73e8>作者：</font>** Shengyu Guo, Geshan Xu, Tongrui Ye 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Recent advances in Multimodal Large Language Models (MLLMs) have enabled increasingly sophisticated perception, reasoning, and embodied interaction. Yet whether these systems possess any functional form of self-awareness remains largely unexplored. Inspired by developmental psychology, we introduce an operational definition of MLLM self-awareness termed Sensorimotor Agency Matching: the capability to infer both who am I and how do I act by aligning internal intentions with their externally observable consequences. We instantiate this formulation into a comprehensive evaluation framework comprising a multi-testbed suite spanning controlled 2D worlds, adversarial multi-agent environments, and realistic 3D simulations, together with a progressive three-level protocol assessing Discovery, Robustness, and Alignment. Experiments across contemporary MLLMs reveal substantial gaps between multimodal competence and embodied self-awareness. Our findings expose significant limitations in current MLLMs and highlight embodied self-awareness as an unresolved challenge for future multimodal agents. Project: this https URL.

---


### 184. [Reasoning Length, Calculation Errors and Condition Dilution on WindBench](https://arxiv.org/abs/2612.24519)

**<font color=#1a73e8>作者：</font>** Hailong Qu, Xinzhuo Li, Feng Wang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Evaluations of large language models (LLMs) in wind energy have focused primarily on domain knowledge and document retrieval, leaving multistep numerical calculation without a unified closed-book benchmark with independently verifiable results. How attention allocated to numerical conditions specified in an engineering problem evolves over a long reasoning trace also remains unclear. Here, WindBench was developed to assess whether LLMs can apply multiple given parameters across multistep wind energy calculations. The benchmark comprises 1,000 items spanning 10 wind energy subdomains, including 875 multistep calculation items supplied with prescribed operating parameters and independently recomputed reference values. Responses are required in specified units and graded against prespecified relative tolerances. Across 7 frontier models and 3 small open-source models, accuracy generally decreased as the number of given numerical conditions increased, and 5 frontier models with extended reasoning traces generated longer outputs on incorrect attempts than on correct ones. When 248 Qwen3-8B reasoning traces were replayed, attention to the numerical values in the prompt declined progressively along the trace: the median ratio of attention per condition token in the final 1,000 tokens to that in the first 1,000 tokens was 8.55%. Across 60 traces analysed for numerical repetition, mean total attention directed to earlier copies of a value written in the trace was 18.4 times that directed to the original value in the prompt. This progressive decline in attention to the original prompt conditions is termed condition dilution, for which an asymptotic inverse-context-length upper bound on softmax attention is derived under bounded attention scores. Together, the theoretical bound and trace-replay measurements provide a testable hypothesis for error propagation in long engineering calculations.

---


### 185. [Belief Probes Can Read Outdated Photographs Too: A False-Photograph Control for Story-Level Belief Decoding in LLMs](https://arxiv.org/abs/2612.24521)

**<font color=#1a73e8>作者：</font>** Kevin X. Wu  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> When a linear probe can tell from a language model's activations whether a story character holds a false belief, it is tempting to conclude that the model represents mental states. Psychology's control for this is the false-photograph task: a photograph taken before a scene changes is outdated just as a false belief is, but involves no mind. We fit a probe to separate false-belief from true-belief stories at the last story token, before any question is asked, and then apply it without retraining to photograph stories. It separates outdated photographs from current ones in Llama-3.3-70B and Qwen2.5-72B, with AUROC at or above 0.95 across layers 31 to 43 in Llama. A probe fitted on a second, longer set of belief stories transfers much less (peak 0.67 in Llama), so the effect depends on how the belief stories are written. Accurate belief decoding therefore does not show that a probe is specific to mental states, and we recommend testing belief probes on matched non-mental controls.

---


### 186. [Mitigating Hallucinations in Multi-Turn Visual Question Answering via History-Vision Mixture Decoding](https://arxiv.org/abs/2612.24565)

**<font color=#1a73e8>作者：</font>** Ziheng Ren, Qian Gao  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multimodal large language models (MLLMs) can hold multi-turn conversations about images, yet erroneous visual descriptions from earlier turns often carry over and accumulate. Dialogue history also supplies coreference cues and non-visual session records needed to answer follow-up questions. Balancing the suppression of misleading visual history against the retention of relevant conversational context remains a central challenge in multi-turn visual question answering. To address this trade-off without fine-tuning backbone parameters, we propose History-Vision Mixture Decoding (HVMD), which formulates multi-turn evidence balancing as a token-level dynamic mixture over probability distributions on a frozen backbone. HVMD constructs three parallel branches at each decoding step (full history, history-free vision, and question-only), decoupling the predictive shift induced by dialogue history from the visual gain introduced by the image. From these branches, we extract 22 distribution-level features and 64 randomly projected hidden-state difference features, which a lightweight gating network of only 2,817 parameters maps to a per-token visual weight for dynamically combining the history and visual distributions in probability space. Across three open-source MLLMs, HVMD reduces the hallucination flip rate on MMHalSnowball by 36.05-48.69 percentage points relative to native decoding and improves five-turn overall exact match on VisDiaHalBench by 2.10-4.19 percentage points. Compared with Residual Visual Decoding (RVD), HVMD increases accuracy under erroneous visual history by 8.49-17.62 percentage points while reducing record retrieval accuracy on WPI by 2.19-8.76 percentage points. We further introduce Joint-128, a shared-history paired diagnostic benchmark, to analyze the interplay between visual error correction and session record retention.

---


### 187. [Design2Real: Programmable Indoor Walkthrough Video Generation from Floor Plans](https://arxiv.org/abs/2612.24569)

**<font color=#1a73e8>作者：</font>** Chenxi Song, YuJie Yan, Jiuyun Zhang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video generation models show strong potential for architectural visualization and interior design, motivating floor-plan-conditioned indoor walkthrough generation from 2D layouts, style prompts, and optional furniture references. However, existing layout- and reference-conditioned generators rely on sparse 2D cues that suffer 3D layout drift under large viewpoint changes, incur cross-object interference under multi-reference conditioning, and lose historical object appearances beyond finite context windows. To address these challenges jointly, we present Design2Real, coupling a coding agent with a pretrained reference-to-video model around a verifiable, editable 3D scene program. First, to enforce view-consistent 3D geometry, agent-driven 3D scene programming converts 2D floor plans into deterministically verified 3D box programs rendered into Depth-UV-Front (DUVF) proxy videos (depth, surface semantics, and front-face orientations), enabling accurate camera/layout control and localized edits. Second, to customize furniture appearances without cross-object interference, region-routed reference conditioning adapts the backbone via LoRA, keeping reference image tokens globally readable while routing each object's text line and reference binding to its 2D projected region under regional supervision. Third, to prevent cross-clip appearance drift, a training-free object-centric revisit memory caches generated furniture appearances by persistent 3D IDs and re-injects them as references upon revisit. Across real indoor captures and 36 floor-plan designs, Design2Real cuts camera pose errors by 42% to 46% and doubles 3D layout mIoU (0.400 vs. 0.199) over the state-of-the-art layout-conditioned generator LIFT, raises floor-plan layout mIoU by up to 48%, and substantially improves multi-object reference fidelity and revisit consistency.

---


### 188. [HistCaliper: A Scholar-Calibrated LLM Framework for Quantitative Historical Analysis via Idea Graph Induction](https://arxiv.org/abs/2612.24578)

**<font color=#1a73e8>作者：</font>** Yating Pan, Qi Su, Jun Wang  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) now support quantitative history through information extraction and data analysis, especially in intellectual history. Yet three limitations hinder their adoption in historical research: existing work (i) operationalizes ideas as lexical forms rather than the broader, more abstract constructs historians study; (ii) stays confined to information extraction or diachronic case studies, leaving long-horizon historical patterns out of reach; and (iii) rarely traces findings back to sources for interpretation. To address these gaps, we propose HistCaliper, a scholar-calibrated, LLM-driven framework for large-scale idea graph induction and quantitative historical analysis. Guided by a research protocol reconciled among domain scholars, LLMs induce source-grounded idea graphs from historical texts, which HistCaliper organizes into macro-level representations with computable features for long-horizon historical discovery. We apply it to Chinese and Latin classics spanning 2,500 years. On a gold benchmark annotated by human experts, it substantially outperforms general and domain-specific information extraction and LLM prompting baselines on all metrics, improving entity and evidence F_1 by 6.2 and 10.0 points and more than doubling relation F_1 over the strongest baselines, with consistent gains across eight LLMs. In large-scale historical analysis, it provides strong support for three well-known propositions, backed by computed evidence and located sources. HistCaliper thus moves LLM-driven historical research toward a scholar-centered, traceable paradigm at scale.

---


### 189. [Guiding Social Norm Formation among LLM Agents through Agent-Based Modeling](https://arxiv.org/abs/2612.24593)

**<font color=#1a73e8>作者：</font>** Qiankun Zhong, Hiromu Yakura, Prateek Gupta 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> As artificial intelligence agents become embedded in social and organisational infrastructure, understanding how their collective behaviour emerges and whether cooperation can be sustained amid complex interactions becomes increasingly important. Human societies develop cooperative norms and behaviours through social learning, sanctioning, and communication. Building on that, we develop a theory-driven pipeline that combines an agent-based model (ABM) grounded in cultural evolutionary theory and organisational studies and LLM simulations to test how these mechanisms shape collective outcomes among artificial agents. In a common-pool resource game, ABMs identify ecological conditions that favor cooperation, while LLM simulations show that social learning and collective norm formation can support cooperation, providing mechanistic explanations for agents' normative beliefs and group behaviours beyond default behavioural tendencies of different models. We then apply the pipeline to a job-market signaling game, asking how social learning shapes technological competition. We find that LLM agents adapt their market-dependent strategies, and social learning facilitates this adaptation, although its effects diverge from ABMs in some LLMs. These experiments demonstrate how theory-driven ABMs can guide experimental design and interpretation of emergent LLM behaviours. Our findings also suggest social learning and norm formation as mechanisms for cooperative artificial societies.

---


### 190. [EvoDRL: Evolve, Distill, and Reinforce -- From Self-Evolving LLM Portfolios to Compact Students under Sparse Feedback](https://arxiv.org/abs/2612.24603)

**<font color=#1a73e8>作者：</font>** Junyi Bian, Chenghao Yang, Haipang Wu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Adapting large language models (LLMs) to contextual decision tasks such as recommendation faces two bottlenecks: scarce real user feedback (~1,000 labeled instances) and high serving costs for frontier LLMs. We present Evolve-Distill-Reinforce (EvoDRL), a three-stage framework that compresses black-box LLM capabilities into a compact 0.8B student by reusing the same sparse feedback across evolution, distillation, and reinforcement learning. In Stage 1 (Evolve), sparse feedback drives a black-box LLM (deepseek-v4.1-flash) to evolve a deduplicated portfolio of 22 strategy teachers that annotate 9,500 unlabeled contexts (D_U). In Stage 2 (Distill), we train a Qwen3.5-0.8B student on per-teacher hard pseudo-label streams rather than small-dev calibrated soft targets while isolating held-out gold labels from SFT. In Stage 3 (Reinforce), we apply few-shot RL on held-out gold feedback anchored by forward KL on D_U toward smoothed multi-teacher votes (optionally blended with unlabeled self-ensemble predictions). Across 3-seed evaluations on an 11-domain recommendation benchmark (public6400, disclosed as an exposed development set), single-model Qwen3.5-0.8B macro Hit@1 climbs from 21.1% (base) and 32.8% (gold SFT) to 38.47% (1-teacher KD), 43.79%-44.63% (22-teacher KD), and 45.58%-45.79% after Stage 3 RL, surpassing a zero-shot 27B base (39.64%) with 34x fewer parameters. Over each model's own Stage 2 start, Stage 3 adds +0.95 pp via 18-step exact policy gradient and +1.99 pp via vote-and-self-ensemble GRPO, while ablations explain why naive SFT-to-RL (-2.46 pp), unanchored GRPO (-0.27 pp), gold CE (-0.16 pp), and explicit routing (-1.55 pp) fail.

---


### 191. [Scaling Laws for Speech-Only Language Models](https://arxiv.org/abs/2612.24604)

**<font color=#1a73e8>作者：</font>** Adel Moumen, Eeshan Gunesh Dhekane, Dan Busbridge 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Recent unified speech tokenisers are designed to capture paralinguistic and acoustic cues alongside linguistic content, allowing speech-only language models (spoken LMs) to model not only what is said but also how it is spoken, without text supervision. Yet when one next-token objective must jointly model multiple scales of abstraction, from local acoustics to global linguistic structure, it remains unclear how spoken LMs scale with compute $C$ or compare with text LMs. Following an IsoFLOP approach across over 50 model configurations trained from scratch on speech drawn from a 7M-hour corpus, we first show that validation loss is a reliable proxy for core linguistic, vocal, and acoustic properties. Building on this link, we derive neural scaling laws describing how loss improves with capacity $N$ and data $D$, revealing a capacity-hungry regime ($N^* \propto C^{0.70}$ vs. $D^* \propto C^{0.34}$) that makes spoken LMs increasingly data-efficient at scale compared to text LMs. We validate extrapolation by training compute-optimal spoken LMs up to 7B parameters, predicting loss within 0.25% error and matching or surpassing text-initialised spoken LMs. Finally, comparing against text LMs trained on transcripts of the same corpus, we show that spoken and text LMs follow distinct scaling trajectories, with spoken LMs requiring orders of magnitude more compute to reach comparable linguistic accuracy.

---


### 192. [Done or Gone Wrong, at a Glance: An Online Judge for Closed-Loop Embodied Agents](https://arxiv.org/abs/2612.24607)

**<font color=#1a73e8>作者：</font>** Xudong Li, Wenqi Guo, Yingxiang Xu 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Closed-loop embodied agents that pair a large VLM brain with low-level skills must continuously answer two online questions during execution: is the current subtask complete, and has something gone wrong? Invoking a frontier VLM brain for every check takes seconds or even minutes, failing in dynamic scenes requiring rapid responses. We present Glancer, a fast, policy-agnostic 4B online judge that unifies both checks under a single probabilistic interface, running at 29.0 ms per check (34.5 FPS) on one GPU via streaming inference acceleration. To overcome the scarcity of execution-monitoring data and enable cross-embodiment transfer, we curate a training corpus combining 2.8M subtask-completion queries across 11 robot and egocentric sources with over 50K temporally labeled failure events (more than 30x the scale of prior time-annotated failure datasets) and matched successful rollouts, alongside spatial, causal, and text-only judgment data. Across offline benchmarks, Glancer substantially outperforms frontier decision APIs, large open VLMs, and specialized robot reward models on both in-distribution and unseen robots and tasks without degrading general reasoning on average, and transfers zero-shot to real-robot rollouts with far fewer false alarms. In closed-loop deployment, it bridges slow high-level reasoning and rapid online reaction, delivering substantial gains in Code-as-Policy failure recovery and real-time dynamic manipulation where slow periodic checking fails, showing that fast, high-frequency visual monitoring is essential for reliable closed-loop embodied agents. We will release the model weights, failure dataset, evaluation suite, and accelerated inference code.

---


### 193. [A Structural Depth Ordering of Human and AI Lexicons via Ontological Differentiation: A New Semantics-Based Analytical Framework](https://arxiv.org/abs/2612.24619)

**<font color=#1a73e8>作者：</font>** Pablo Garcia-Cuadrillero, Fabio Revuelta, Jose A. Capitan  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> The structural analysis of linguistic corpora typically relies on graph-theoretic and statistical properties (e.g., degree distributions, centrality, clustering), which capture topological organization but miss the semantic depth encoded in compositional definitions. We introduce a complementary approach grounded in formalizing semantic distance, positing that a human lexicon forms a Linguistic Model with a measurable semantic signature revealed through recursive definitional analysis. Using a refined formulation of Strong Ontological Differentiation (SOD) and the Termination Level (TL) from Garcia-Cuadrillero et al. (2026, PRE), we compare six corpora: four human-curated lexicons, a degree-preserving null model, and a lexicon generated by GPT-5.4. Our findings unfold in three stages: (1) SOD and TL are largely independent of standard network properties while strongly correlating with each other ($r=0.81$); (2) standard properties easily distinguish the null model but classify the AI corpus as human-like on 8 of 10 independent measures; and (3) SOD and TL uncover a structural depth ordering. BIC-based model selection identifies the binomial distribution as the best fit for TL distributions across all corpora, with its parameters capturing a structural dichotomy: the success probability $p$ separates the null model ($p=0.66$) from intentional corpora ($p \approx 0.30$, including AI), while the depth parameter $n$ orders corpora as Null ($n=9$) $<$ Human ($n=22$--$23$) $<$ AI ($n=29$). Across all TL-based distance metrics, the AI corpus lies maximally distant from the null model, establishing a structural depth continuum: Null $<$ Human $<$ AI. Thus, SOD and TL distinguish intentional language from null models, detect structural differences between AI and human lexicons, and situate any corpus along a continuum of semantic depth.

---


### 194. [Repair or Recall? Measuring Document Faithfulness with Counterfactual PDF Perturbations](https://arxiv.org/abs/2612.24622)

**<font color=#1a73e8>作者：</font>** Kenan E. Ak, Gwang Gook Lee, Jay Mohta 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Vision-language models may answer document questions either by reading the page they are given or by recalling a familiar fact from training data, yet standard benchmarks score both behaviours identically. We introduce WikiPDF-VQA, a counterfactual benchmark that perturbs answer-bearing table cells in Wikipedia articles rendered as multi-page PDFs and scores models against the displayed document. Across 8 open-weight models on randomly sampled articles, corrupting an answer into a non-word reduces accuracy from 73.5% to 44.0%, whereas replacing it with a different real value leaves accuracy at 71.8%. To separate memory from a linguistic repair prior, we probe each fact closed-book, across both our random and our popular article sets. Even when a model cannot recall a fact without the document, it replaces a typo with the original value 20.4% of the time. When the model can recall the fact, this rate rises to 39.7%, showing that both the repair prior and memorised knowledge can override the document. In one model, tested at two visual-token budgets, higher resolution reduces memory-driven overrides but leaves near-knowledge-free repair unchanged. Improving document faithfulness therefore requires suppressing both memory-driven overrides and near-knowledge-free repair. The benchmark and code are available at this https URL.

---


### 195. [LLMs can discover symbolic features by looking at the weights of trained neural networks](https://arxiv.org/abs/2612.24624)

**<font color=#1a73e8>作者：</font>** Sebastian Johann Wetzel, Andreas Athenodorou, Adam Lantos  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Artificial neural networks can learn meaningful scientific concepts when trained on scientific data. However, these concepts are encoded in millions of weights that are unreadable through the eyes of humans. In this work, we investigate whether large language models (LLMs) can retrieve such concepts from the weights of trained networks in the form of human-understandable symbolic features. We use GPT~6.1 sol ultra to examine the weights of eight supervised classifiers and twelve unsupervised scalar embedding models, and compare its interpretations with those obtained by human symbolic-gradient analyses. Given only the weights and activation functions between hidden layers, the LLM reconstructs the networks and recovers quantities including classifier decision boundaries, symmetry invariants and conserved quantities. The LLM struggles in cases where the network is trained on data with ambiguous ground truths and when multiple features interplay within the trained neural networks. Our results demonstrate that a language model equipped with numerical tools can recover symbolic features from trained neural network weights, while also highlighting the limits of such an interpretation.

---


### 196. [CertMem: Towards Reliable Long-Term Memory for LLM Agents via Certain Answers](https://arxiv.org/abs/2612.24625)

**<font color=#1a73e8>作者：</font>** Enhao Huang, Kaichun Hu, Yiming Li 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Long-term memory has emerged as a critical component of LLM agents that work with users and with each other over weeks of interaction. However, existing agent memories rely on an implicit assumption that every conflict among remembered facts has a single winner: they let the model pick one version, overwrite older entries with newer ones, or resolve conflicts at read time into one value. We show that this assumption breaks whenever the evidence only partially orders the versions (a fact recorded late, an unverified report, an undated statement) or when a fact depends on another that has since changed; the memory then returns a confident but unsupported answer. To address this issue, we propose CertMem, a memory that answers with certain answers, a notion from the theory of inconsistent databases. Specifically, CertMem stores what an LLM extracts from each session as versions under key constraints, dependency rules and deletions, orders them by a partial priority derived from source and valid time, and returns a value only if it holds in every preferred repair of the memory; otherwise it reports that the answer is not determined and why. Certain answers over this memory are sound, independent of the order in which facts are written, and computable in polynomial time for rooted path queries. Extensive experiments on three benchmarks, two agent harnesses and three LLM backbones show that CertMem cuts wrong answers by a wide margin under dependency changes, deletions and partially ordered evidence, matches the strongest baselines on standard conflicts, and reads several times fewer tokens per question than full-context reading. Code and data are available at this https URL.

---


### 197. [Agentic visual retrieval-augmented generation for evidence-grounded land-use characterization](https://arxiv.org/abs/2612.24630)

**<font color=#1a73e8>作者：</font>** Evania Cheng, Daniela Ushizima  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision language models (VLMs) perform well at interpreting satellite and remote sensing imagery for tasks such as land use classification, infrastructure identification, and environmental monitoring. However, they remain prone to plausible but unsupported claims. Such hallucinations are especially problematic in geospatial analysis, where unsupported interpretations can affect environmental monitoring, urban planning, disaster response, and resource management. Visual Retrieval Augmented Generation (Visual RAG) improves grounding by retrieving relevant reference images, but retrieval is typically performed once, with no check of whether the retrieved evidence actually supports the generated claims. To address this limitation, we propose Agentic Visual RAG, a software framework that retrieves similar reference images, conditions a VLM's geospatial interpretation on the class labels of those neighbors, and verifies the remaining claims against the query image and the retrieved evidence in an iterative verify and revise loop. The loop identifies insufficient or contradictory statements and gathers additional evidence when uncertainty remains. This workflow mirrors how geospatial analysts compare reference imagery, weigh alternative interpretations, and revise conclusions as new evidence becomes available. We evaluate the framework on the UC Merced Land Use Dataset with four vision language backbones (LLaVA-v1.6-Mistral-7B, Qwen3-VL-2B, Qwen3-VL-8B, Qwen3-VL-8B-Thinking), comparing it with direct VLM inference and an agentic ablation without image retrieval in terms of task accuracy, hallucination ratio, and retrieval effectiveness. This work contributes to reliable, transparent, and evidence grounded AI systems for geospatial characterization and broader scientific image analysis.

---


### 198. [Testable knowledge from past evaluations guides anomaly detector selection across processes](https://arxiv.org/abs/2612.24635)

**<font color=#1a73e8>作者：</font>** Ziyang Wang, Gengyuan Xu, Haotian Yang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> No single anomaly detector performs best across industrial processes, and rankings from past evaluations record which detector worked without indicating when it will work again. We show that past evaluations and the published literature can be converted into testable claims about which temporal patterns and relationships among variables favor particular detectors. Each claim is linked to its supporting evidence and the conditions under which it holds. On 213 cases from 16 industrial datasets, language model agents test these claims by evaluating at most five of 122 configurations per case, and revise them when measurements conflict. Experience accumulated across cases raised the top-five selection rate from 39.9% to 54.5% in all 10 folds, with a mean selection rank of 12.16, and the framework achieved the best mean rank among seven selectors on 50 nonindustrial cases without domain-specific knowledge. Detector-selection experience can thus be tested and revised, not merely stored.

---


### 199. [SEA: Stateful Execution Environment for Conversational Big Data Analytics](https://arxiv.org/abs/2612.24641)

**<font color=#1a73e8>作者：</font>** Rohit Kumar, Ajay Anil Kumar  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language model (LLM) agents are increasingly applied to data analytics, but existing systems often treat each user request independently, leading to inefficiency and fragmented multi-turn interactions. We argue that effective agents must operate within environments that encode the inherent structure of the domain. In the case of conversational big data analytics, this structure follows a predictable workflow - from data discovery to subsetting, analysis, and presentation. This reframes the agent's role from complex, open-ended planning to a more tractable task: strategically selecting where to resume a structured process to maximize state reuse. To this end, we introduce the Stateful Execution Environment (SEA), a framework that models this workflow as a directed acyclic graph and separates high-latency data subsetting from low-latency insight generation. A dual-representation state model enables the LLM-based planner to reason over lightweight symbolic summaries while execution operates over full computational artifacts. On the new GloboMart benchmark for conversational analytics, SEA achieves over 95% planner accuracy, 84% end-to-end correctness, and a 36% reduction in latency for follow-up queries. Our results highlight a general design principle: structuring environments with workflow priors can make LLM agents more efficient, reliable, and transparent. Code: this https URL . Data: this https URL

---


### 200. [QUILT: Quantum Observable Encoded Static Biases for Pruned MoE Recovery](https://arxiv.org/abs/2612.24643)

**<font color=#1a73e8>作者：</font>** Jialiang Tang, Yuan Wei, Longshan Xu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Sparse mixture-of-experts (MoE) models activate only a small subset of experts per token but still incurring the full memory overhead of the full expert pool. Static biases provide compact replacements for pruned experts, yet independently optimized biases do not explicitly share recovery parameters across experts. We present QUILT, a recovery framework that replaces each pruned expert with a static bias, learned by parameterized quantum circuits (PQCs) which supply low-weight Pauli expectations. Through observable encoding, a classical encoder maps each expert's mean calibration output to coefficients that combine these expectations into an expert-specific readout. Further, experts with similar mean directions share a projection from their readouts back into the model's hidden space. On GLM-4.7-Flash, retaining 24 or 32 of 64 experts per layer yields six-task mean accuracies of 58.36% and 62.87%, respectively. Our method improves the six-task mean accuracy over direct biases by 0.89% and 1.33% at the two pruning levels. It also exceeds STEP, REAP, and MAN recovery protocols, with gains of 2.93% and 1.52% over the best of these baselines. On Moonlight-16B-A3B-Instruct, it exceeds the strongest evaluated native pruning baseline by 6.45 and 3.56 percentage points at the corresponding pruning levels. For GLM with 24 retained experts per layer, packed expert weights reduce peak A100 80GB GPU memory usage by 50.7% compared with the unpruned model, while end-to-end throughput rises by 46.5% under 16 concurrent requests with 512-token inputs and 128-token autoregressive generations. The code for QUILT is available at this https URL.

---


> [!TIP]
> 当前位于：**151-200**（第 4/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | **151-200** | [201-250](./part-05.md) | [251-264](./part-06.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
