# 🧠 大模型相关研究 | 2026年12月11日

> 本类共 **235** 篇论文：已确认 **211** 篇，待复核 **24** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**151-200**（第 4/5 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | **151-200** | [201-235](./part-05.md)

---

### 151. [When Do Activation Lookups Accelerate Verifiable Inference?](https://arxiv.org/abs/2612.15055)

**<font color=#1a73e8>作者：</font>** Yuntian Chen, Tianpei Lu, Jingjuan Yu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> An activation lookup can slow down a verifiable transformer when constructing its address or retrying an out-of-range request, outweighing the saved arithmetic. We fuse projection rescaling with address generation, pair exact lookups with finite-sample document-level risk calibration, and isolate three costs in full proofs: address certification, document-level fallback and tensor padding. On in-domain vectors of 32,768 GPT-Neo activations, an exact GELU lookup that derives and certifies its address gives a 1.85x warm BitZ speedup. On Stories15M at 128 tokens, fusion preserves the unfused 15-bit SiLU logits and gives 1.12x first-request and 1.13x warm speedups over native Atlas on 24 articles. On GPT-Neo at 16 tokens, exact GELU lookups on an identical graph layout yield paired warm speedups of 1.231x with BitZ and 1.048x with Akita on four articles. On DistilGPT2, 1,664 calibration-covered channels together trigger retries on all 24 held-out articles. Document-level risk calibration selects 368 channels that hit on all 24 fresh articles, but both matched timing intervals include parity. Holding GELU native and splitting padded projections instead yields 1.147x first and 1.150x warm speedups on eight DistilGPT2 articles at 128 tokens, preserving the complete integer output on all 24. Together, these results show that channel coverage, non-regression calibration, and physical tensor layout govern which operator-level savings survive in the complete prover.

---


### 152. [Graph-Based Evidence Retrieval and System 1 Decisions for Insurance Question Answering in Persian and English](https://arxiv.org/abs/2612.15075)

**<font color=#1a73e8>作者：</font>** Mohammad Reza Rasouli Sadr, Maryam Abdolali  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Insurance question answering often requires combining coverage clauses, exclusions, and benefit tables. Building on prior work on cross-references in legal retrieval, we construct two evidence graphs for Iranian regulations and Singaporean policy wordings and develop a 400-question benchmark, with 200 questions per corpus. We compare four retrieval-augmented generation pipelines. The baseline (P1) retrieves ten standalone passages. Graph expansion (P2) follows reviewed links from five retrieved passages to related provisions and tables. P3 adds confidence-gated branch routing, selecting a router for each corpus after comparing five System 1 models on both Persian and English questions. P4 uses a System 1 model to rerank ten expanded evidence units and retains four intact. We report Primary Passage Recall (PPR), Complete Evidence Recall (CER), and Answer Accuracy (Acc.). Graph expansion improved Complete Evidence Recall by 28.5 and 28 percentage points in Persian and English, respectively, despite a decrease in Primary Passage Recall. These improvements were accompanied by substantial gains in answer accuracy, highlighting the importance of retrieving complementary evidence rather than isolated relevant passages. Human-written open-answer questions, the hardest group under the baseline, gained an average of 36 percentage points in Persian and 48 in English across the two answer models evaluated per corpus. Routing reduced total model-call cost relative to expansion alone. Reranking shortened prompts and improved Acc. for the selected English answerer, with Persian Acc. holding steady, but the additional ranking call increased total cost. The four-way comparison shows where each intervention mattered most: expansion improved answer quality, routing lowered cost, and reranking traded higher cost for a further gain in English Acc.

---


### 153. [Authorization Is Not Enforcement: Provenance-Guided Value Control for Information Leakage in Multi-User LLM Agents](https://arxiv.org/abs/2612.15113)

**<font color=#1a73e8>作者：</font>** Yuhang Wang, Zhenxing Niu, Haichang Gao  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Multi-user large language model (LLM) agents exhibit a Refusal-Leak Paradox: they may explicitly refuse unauthorized requests while still leaking protected information, particularly in long-horizon multi-turn interactions. We find that agents can correctly recognize authorization policies, while leakage persists even when the correct decisions are explicitly provided during generation. We further investigate this gap through counterfactual historical interventions, holding the current principal, policy, and query fixed while varying only protected information from earlier authorized interactions. Our results demonstrate that protected historical information can causally influence responses to unauthorized principals despite correct decisions. We argue that the key challenge lies not merely in recognizing authorization states, but in ensuring that current access restrictions reliably constrain the influence of protected historical information on generation. We propose Policy-Gated Prefill Value Routing (PGVR), a training-free inference-time method that leverages trusted authorization policies and historical resource provenance to selectively gate cached Value contributions from unauthorized sources. We further introduce L-Muse, a long-horizon evaluation protocol for access control in persistent multi-user interactions. Experiments show that PGVR substantially reduces disclosures of predefined private content while maintaining authorized-task utility.

---


### 154. [How Native Are Native Vision-Language Models?](https://arxiv.org/abs/2612.15118)

**<font color=#1a73e8>作者：</font>** Yiming Liu, Linjie Li, Jiawei Gu 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Native vision-language models (VLMs) feed image patches directly into a language model instead of using a separate vision encoder, but they still trail encoder-based VLMs. Efforts to close this gap mostly aim to make the language model a better encoder. We ask whether the gap remains when the two are built from the same weights and data. In public native VLMs, text reads the image mainly in the middle layers, even in models that encode the image much earlier. Because these models also differ in data and scale, we build a native and an encoder-based VLM from the same learned layers, parameters and data. The encoder-based VLM still performs better, and changing how text attends to the image does not close the gap. Instead, our results point to depth. When visual encoding spans most of the layers, it competes with reading for the same depth, because each job needs substantial depth of its own. Cutting either job short in the encoder-based model brings it back toward the native model. Future native VLMs should therefore budget depth for both jobs, rather than only improve the encoder.

---


### 155. [MIRA: Multimodal Interleaved Reasoning with Adaptive Visual Tokens](https://arxiv.org/abs/2612.15131)

**<font color=#1a73e8>作者：</font>** Kuei-Chun Wang, Hung-Kai Chung, Chang-Hsun Wu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-Language Models (VLMs) have demonstrated remarkable semantic understanding. Yet, their reliance on discrete linguistic tokens fundamentally bottlenecks performance on vision-centric tasks that demand fine-grained perceptual understanding, such as spatial localization, depth estimation, and detailed visual recognition. Recent advances in latent reasoning attempt to mitigate this by operating in continuous spaces. However, current latent methods either lack meaningful visual representations or adopt fixed reasoning templates that generate a predetermined set of visual tokens regardless of the input task. To overcome these limitations, we propose MIRA (Multimodal Interleaved Reasoning with Adaptive Visual Tokens), a novel framework that augments the conventional text vocabulary with continuous visual latent tokens distilled from vision foundation models. Our generated sequences seamlessly alternate between text and visual tokens, forming an interpretable interleaved reasoning chain. We further introduce Interleaved Reasoning Policy Optimization (IRPO), which incentivizes the model to actively select task-relevant visual tokens while preserving perceptual fidelity. Extensive evaluations demonstrate that MIRA significantly improves spatial and functional reasoning capabilities across diverse vision-centric benchmarks.

---


### 156. [Knowledge Access Control for Large Language Models: Foundations, Frameworks, and Techniques](https://arxiv.org/abs/2612.15133)

**<font color=#1a73e8>作者：</font>** Yi Sun, Yu Zheng, Zhengya Wu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) encode knowledge in shared parameters and may access external resources at inference time, complicating the identification and delineation of protected objects. Knowledge access control (KAC) governs access to this knowledge and the use of model capabilities according to subject permissions and runtime context. We develop an end-to-end analytical framework spanning authorization, authentication, enforcement, and auditing, and organize existing methods into six approaches: parameter and representation control, prompt-based control, authorization decisions, permission-conditioned fine-tuning, permission-aware output control, and retrieval-pipeline control. We synthesize their security properties, authorized utility, deployment trade-offs, and evaluation methods. Open challenges include knowledge boundary characterization, verifiable authorization enforcement, dynamic permission management, adversarial robustness, and comparable evaluation.

---


### 157. [Fairness in Cooperative Coevolution: Ownership, Order, and Share](https://arxiv.org/abs/2612.15159)

**<font color=#1a73e8>作者：</font>** Shengchang Li, Hao Dai, Peilan Xu  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Many complex optimization problems decompose into coupled subproblems, and cooperative coevolution (CC) exploits this structure through decomposition and resource allocation. Contribution-based CC favors subproblems with high recent gains, although recent gain may underestimate delayed value that can disappear before it becomes observable. We use fairness in CC as an opportunity-protection principle with three dimensions: ownership, order, and share. On a constructed pseudo-Boolean family under blockwise single-bit local search with neutral acceptance, we show that self-ownership of a critical shared variable creates a scheduler-independent lock-in risk; topological victim-first sequencing protects acyclic cross-ownership under the stated defense and completion conditions; and, for the standard last-batch estimator and the broader score-dominance class analyzed, contribution-greedy scheduling requires $2^{\Omega(n^{2/5})}$ evaluations, whereas a minimum-service scheduler reaches the optimum in $\Theta(n\ln n)$ evaluations with high probability using an asymptotically vanishing protected share. Controlled experiments match the predicted mechanisms. On 186 public maximum-weight independent set instances, an order-aware portfolio scheduler improves the median objective by 1.14% over full-budget contribution-greedy. A case study on a large language model (LLM)-based multi-agent system further shows that minimum-service protection improves held-out performance over recent-gain allocation.

---


### 158. [Static Benchmarks Are Not Enough: The Need for Dynamic, Adversarial Evaluation of PHI-Handling Medical Agents](https://arxiv.org/abs/2612.15167)

**<font color=#1a73e8>作者：</font>** Harini Dandu, Varun Vankineni  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Security evaluation for medical generative AI still relies on static benchmarks utilizing fixed targets, fixed environments, and aggregate scores. These tests support regression and comparison, but provide weak evidence about deployed, tool-using medical agents that process protected health information (PHI), ingest attacker-influenced content, and apply role- and context-dependent access policies. These systems are exposed to attacks through retrieval, identity ambiguity, workflow misuse, authorization bypass, indirect prompt injection, and multi-turn elicitation. Increasingly adaptive attackers target specific deployments and evolve based on the systems responses. Our position is that static benchmarks are necessary but structurally insufficient evidence of security posture for PHI-handling medical agents, and that these agents require dynamic evaluation, which tests them with adaptive attackers on the actual deployment and is refreshed as the system changes. Static benchmarks with fixed attackers miss adaptive attacks, those with generic targets miss deployment-specific attack pathways, and their scores decay through contamination. Regulations such as HIPAA, GDPR, and the EU AI Act, along with FDA lifecycle oversight, do not prescribe a test method, but do require continuing evidence that safeguards remain effective. Further, we propose an evaluation ladder that keeps static benchmarks as the baseline and applies dynamic evaluation to higher-risk PHI deployments, with the dual objective of low unauthorized disclosure and high authorized task completion.

---


### 159. [When Gates Block Context: Faint Visual Inputs in Multimodal Models](https://arxiv.org/abs/2612.15170)

**<font color=#1a73e8>作者：</font>** Boyuan Sun, Xin Liu, Bo-Wen Yin 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Adding visual supervision reshapes the gradients of a gated language model, and we ask where. Shrinking one visual input toward zero raises its answer-loss gradient by up to twenty-three orders of magnitude, yet thirteen released multimodal checkpoints respond very differently. Some recover residual scale in the first block, while others stay near the normalization floor until a later context-mixing block. The value of the current-token gate organizes this split. A SiLU or linear gate closes as the input shrinks, blocks the historical context and amplifies the gradient, whereas a sigmoid gate stays half open and recovers at once, a pattern that holds across all four readout operators we test. Restoring the forward gate value removes up to twenty orders of magnitude of the amplification, against at most five for cutting its derivative. Because a visual feature enters the shared decoder at an image-dependent position, the same collapse also decides how the gradient returns to the visual connector and to the language decoder that reads it.

---


### 160. [Adaptive Spatial Reasoning with Evolving Visual Expert Selection](https://arxiv.org/abs/2612.15172)

**<font color=#1a73e8>作者：</font>** Yu Cheng, Zhipeng Du, Hakan Bilen  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Geometric priors from pretrained 3D reconstruction models have become a common way to improve 3D spatial understanding {and reasoning} in multimodal large language models (MLLMs). However, different spatial tasks may benefit from {distinct} visual priors, suggesting the need for adaptive selection and integration of complementary representations rather than relying primarily on geometry alone. To this end, we introduce MoVE-MLLM, a mixture-of-visual-experts framework that adaptively selects and integrates complementary pretrained representations spanning semantic, object-centric, temporal, generative, and geometric priors. A language-guided hierarchical router conditions on the evolving reasoning states to select relevant experts across layers while preserving their spatial structure during fusion. Experiments on 3D scene understanding and spatial reasoning benchmarks reveal distinct preferences for visual experts across tasks and demonstrate the benefits of adaptive expert selection. Notably, our 3B model outperforms larger 7B geometry-enhanced baselines on 3D detection and grounding.

---


### 161. [Separating Ambiguity from Ignorance: Explaining Data Influence by Uncertainty Reduction](https://arxiv.org/abs/2612.15174)

**<font color=#1a73e8>作者：</font>** Johannes Gabriel Sindlinger, Nils Grünefeld, Anna Rogers 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Data attribution quantifies the contribution of individual training examples to a model's predictions. We approach this problem from the angle of uncertainty reduction: we measure the influence of a training example on a query as the change in predictive uncertainty that its removal causes. We decompose this change into an epistemic part, reflecting how much the example informs the model about the structure of a problem, and an aleatoric part, reflecting how much it informs the model about ambiguity between alternative answers to a query. We define the total, aleatoric, and epistemic influences through leave-one-out retraining and derive closed-form Laplace approximations that extend influence functions. In synthetic problems, a ResNet-9 on CIFAR-10, and a GPT-2 language model trained on Wikipedia, we find that the components carry substantially different signals. Most notably, we find that for ambiguous queries, the aleatoric and epistemic influences can partially cancel in the total, and the aleatoric component reveals which training examples support the alternative answers underlying the ambiguity.

---


### 162. [AgentReconArena: Benchmarking VLM Agents on 3D Reconstruction](https://arxiv.org/abs/2612.15179)

**<font color=#1a73e8>作者：</font>** Haoxuan Li, Ziya Erkoç, Sebastian Schwarz 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-language model (VLM) agents have recently been applied to 3D reconstruction. Instead of a point cloud or a radiance field, they produce structured scenes of separate, editable objects, enabling applications in content creation, digital twins, simulation, and robotics. Existing evaluations use synthetic environments or isolated objects and assess only one or two aspects, typically the rendered appearance or the geometry error, whereas a usable reconstruction must also be correct in other aspects, such as objects and their arrangement. We introduce AgentReconArena, a comprehensive benchmark for agentic structured 3D reconstruction on real ScanNet++ captures. It scores five complementary aspects, covering geometry, object matching, layout, visual fidelity and physical stability, and complements the perceptual aspects with human and VLM studies. Using AgentReconArena, we study the two factors that shape reconstruction quality: the base VLM and the harness. We compare base models within the same default harness and decompose existing agentic 3D systems into reusable harness components that we evaluate individually and in combination. AgentReconArena clearly separates the base models and shows the strengths and weaknesses of each one across the five aspects. It also attributes harness gains to individual components, identifies the components that effectively improve the aspects they target, and finds that their combination improves every aspect over the default harness. By making five complementary aspects of structured reconstruction measurable and attributing progress to the base model or to individual harness components, AgentReconArena provides a foundation for understanding and advancing agentic 3D reconstruction.

---


### 163. [CoSTA: Conversation State-Aware Routing for Multi-Turn Assistants](https://arxiv.org/abs/2612.15189)

**<font color=#1a73e8>作者：</font>** Bhavyaa Goyal, Kartik Basavaraj Angadi, Wiktor Sobanski 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Language-model routing must match model capabilities to task demands that may be unclear from the latest user message in multi-turn conversations. We introduce CoSTA (Conversation State-aware Tier Assignment), which uses a fine-tuned open-weight router to select one of four ordered model tiers before the assistant generates its response. Inputs include the current user message, summaries of earlier turns and tool activity, previously used tool names, and conversation turn count. We label 8,047 enterprise-assistant turns using five language-model judge majority vote and fine-tune 15 open-weight models with Low-Rank Adaptation (LoRA) separately on the latest message alone and on conversation context. In single-run comparisons, conversation context yields higher tier-label accuracy than latest-message-only input for 13 of 15 models. For broader evaluation, we develop a 6,000-example synthetic benchmark generated by an LLM using real enterprise examples to reflect task patterns and complexity, labeled by five-judge majority vote and open-sourced together with three models fine-tuned on it. To assess routing errors and cost jointly, we introduce the bounded, price-scale-invariant Cost-Adjusted Routing Score (CARS). In offline replay against two deployed routers, CoSTA using raw previous-turn input exceeds the untuned production router's tier-label accuracy by 16.7 percentage points, with higher CARS and lower estimated cost.

---


### 164. [PacìMT: Advancing Machine Translation for Underserved Eastern Lombard](https://arxiv.org/abs/2612.15190)

**<font color=#1a73e8>作者：</font>** Edoardo Signoroni, Pavel Rychlý  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Eastern Lombard has almost no parallel data and no translation system of its own, and current LLMs do not write it reliably. We build Pac{ì}MT, the first Italian-to-Eastern Lombard machine translation models, from few, readily available data from dictionaries, sayings, a Gospel translation, and 27k untranslated sentences. We compare eight LLMs with seven prompting strategies, and four model types trained on gold data, on our own back-translations, and on translations by the best LLM. Our own back-translation gives most of the gain from authentic text; LLM translations into Lombard add the rest. Two students, ByT5 (60.2 chrF++) and a 23M-parameter character model (58.4), outperform the LLM setup that created their data (57.3), and the character model outperforms a fine-tuned NLLB 27 times its size; the best LLM setup, with examples from the benchmark, reaches 65.0. Two native speakers rank the systems as chrF++ does and cannot distinguish ByT5 from the LLM given benchmark examples. Finally, for the three features we examine, the forms the systems write follow the description given to the LLM, and the students keep them. We release the relevant code, models, and data.

---


### 165. [LLM-Powered Intrusion Detection Systems for Unmanned Aerial Vehicles](https://arxiv.org/abs/2612.15196)

**<font color=#1a73e8>作者：</font>** Cong Chi Nguyen, Tuan-Cuong Vuong, Mai Xuan Trang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> In recent years, many machine learning and deep learning based intrusion detection systems (IDS) for Unmanned Aerial Vehicle (UAV) networks have been proposed. However, most of these models require large labeled datasets to achieve high performance and struggle to adapt to unseen threats. To address these challenges, our research introduces a novel approach by an instruction-tuned large language model (LLM) for UAV intrusion detection. To the best of our knowledge, this represents the first application of parameter-efficient instruction-tuning for multi-class attack classification on the real-world UAV-ID dataset. To achieve this, we serialize tabular network traffic data, which includes denial-of-service, Replay, Evil Twin, and false data injection threats into descriptive text prompts. These prompts are used to instruction-tune LLM, creating a novel LLM-IDS framework. The resulting LLM-IDS system shows strong data efficiency, achieving an 84.54% F1-score when fine-tuned on a limited training subset of 5,000 labeled samples drawn from the UAV-ID dataset. This performance significantly outperforms state-of-the-art (SOTA) machine learning-based baselines even when these baselines use twice the data. As such, our LLM-IDS establishes a new SOTA benchmark, highlighting the instruction-tuning paradigm for creating data-efficient IDS.

---


### 166. [LORE: Learning to Omit Redundant Experts](https://arxiv.org/abs/2612.15200)

**<font color=#1a73e8>作者：</font>** Haoyue Tan, Shengnan Wang, Youhui Bai 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Expert pruning reduces the memory footprint of Mixture-of-Experts (MoE) models, but directly removing experts can degrade performance when the remaining experts are unprepared to take over. Rather than merely identifying dispensable experts, we aim to make experts dispensable through adaptation before pruning. To this end, we introduce LORE (Learning to Omit Redundant Experts), a framework that trains the model to rely on fewer experts by accounting for both expert irreplaceability and popularity, two key factors governing expert retention. Specifically, during supervised fine-tuning, LORE assigns differentiated routing costs across experts and adaptively updates them from observed activation frequencies, giving lower costs to more popular experts, while introducing the expected routing cost as an auxiliary training loss. Joint optimization with the task loss drives replaceable experts to transfer their tokens to popular peers that adapt to take over, while preserving irreplaceable functionality, allowing low-usage experts to be pruned afterward. We evaluate LORE on OLMoE-7B and Qwen3-30B across seven benchmarks spanning four domains, with separate fine-tuning for each domain. LORE achieves the highest average benchmark score among the compared methods at both 25% and 50% expert pruning ratios. Notably, at 50% pruning, LORE outperforms the strongest competing baseline in average score by 3.7 percentage points on OLMoE-7B and 1.4 percentage points on Qwen3-30B, while retaining over 96% of the unpruned baseline's average performance on Qwen3-30B. These results support adaptation before pruning as an effective approach to MoE compression.

---


### 167. [GeoAuto: Output-Level Geometry Supervision for Driving VLAs](https://arxiv.org/abs/2612.15210)

**<font color=#1a73e8>作者：</font>** Feng Qiao, Wei Liu, Mingdian Liu 等 13 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-Language-Action (VLA) models bring the world knowledge of vision-language models (VLMs) to end-to-end autonomous driving, but they are pre-trained on 2D image-text alignment and encode little metric 3D structure. Existing methods provide geometry to the VLM either at the input level, as LiDAR or estimated depth, or at the feature level, as the features of a frozen 3D foundation model. However, they share two drawbacks: the VLM receives geometry instead of learning it, and the external geometry source remains in the inference loop. GeoAuto instead supervises geometry at the output level: the VLM predicts a metric point map from its own visual tokens, and an occupancy expert predicts class-agnostic occupancy and its scene flow. The targets are built offline from LiDAR and 3D boxes, and all geometry heads are removed after training, so GeoAuto remains a camera-only VLA with the inputs and latency of its base model. In our ablation studies, output-level supervision improves planning at no inference cost, whereas input- and feature-level injection fail to improve planning despite adding 37-62% latency and nearly doubling memory usage. Moreover, output-level supervision is effective only when the target is class-agnostic and its gradients reach a fully trained vision encoder. GeoAuto achieves the best planning results among compared methods on nuScenes without ego status, the highest driving score on Bench2Drive, and the highest PDMS on NAVSIM.

---


### 168. [OTKnow: Measuring Closed-Book Factual Knowledge of Operational Technology Devices in LLMs](https://arxiv.org/abs/2612.15217)

**<font color=#1a73e8>作者：</font>** Gary Hahn, Samuel Hildebrand, Patience Yockey 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Before LLM-based agents can safely operate and configure operational technology (OT) devices, we need to measure their baseline knowledge about those devices from their training data alone. Existing benchmarks use closely related methodology or apply to a similar domain, but none of those reviewed combine closed-book recall of actionable OT device facts (settings, commands, point maps) with an oracle-RAG control condition. This study presents the OTKnow benchmark, consisting of 486 questions sourced from vendor and regulatory documentation across protective relays/meters, programmable logic controllers (PLCs), nuclear safety instrumentation and control, and drones. We ran the evaluation across eleven models, grouped into three tiers (small open-weight, mid, frontier), and under closed-book and oracle-RAG (the correct supporting passage supplied directly with each question) conditions. Closed-book accuracy for the best-performing models reaches 44-57% for all domains except PLC, which reaches 85%. The oracle-RAG condition improves accuracy, reaching 86-97% for every model overall. This shows that even small open-weight models can be competitive with frontier models when given the correct context. Because many OT environments are air-gapped and involve sensitive data, this finding supports small open-weight models that can be run locally as a practical option for OT agent deployments. However, the oracle-RAG results do not measure the accuracy of a particular retrieval implementation.

---


### 169. [DiZO: Sample-Heterogeneity-Aware Direction Reweighting for Zeroth-Order Fine-Tuning of Large Language Models](https://arxiv.org/abs/2612.15221)

**<font color=#1a73e8>作者：</font>** Jinxiong Xu, Rui Xu, Shuyu Yin 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Fine-tuning large language models (LLMs) with backpropa?gation incurs prohibitive memory cost, limiting its deploy?ment on resource-constrained edge devices. Zeroth-order (ZO) optimization has emerged as a memory-efficient alter?native, as it avoids storing activations and estimates gradi?ents only through forward computation. However, existing ZO methods typically treat all perturbation directions uni?formly, despite the fact that different directions can exhibit different optimization reliability under limited query bud?gets. In this paper, we propose DiZO, a direction reweight?ing method for ZO optimization. DiZO exploits the per?sample finite-difference matrix induced by multiple per?turbation directions to estimate both sample difficulty and directional inconsistency. It first uses cross-direction vari?ance to identify hard and easy examples. Then, it esti?mates descent signals from hard examples and directional noise from easy examples to compute a signal-to-noise-ratio (SNR) score for each perturbation direction. These scores are used to reweight randomized ZO gradient estimation, which emphasizes directions with low sample-induced in?consistency. Extensive experiments on RoBERTa, OPT and Llama3 models demonstrate that DiZO improves fine-tuning performance over strong ZO baselines while maintaining the memory efficiency of ZO optimization.

---


### 170. [When a Teacher Contradicts Its Own Rules: Rule-Constrained On-Policy Distillation](https://arxiv.org/abs/2612.15222)

**<font color=#1a73e8>作者：</font>** Xiang Chen, Futao Su, Kong Wang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> On-policy distillation (OPD) trains a student on teacher feedback for its own responses. In rule-governed tasks, a frozen teacher can assign a high probability to an overall decision while assigning low scores to the rules that support it. We propose Rule-Constrained On-Policy Distillation (RC-OPD), which uses example-specific rule judgments to revise the teacher's decision target. A weighted Bernoulli I-projection preserves scores that already satisfy the constraint and repairs conflicting scores in log-odds space. With Qwen3-VL (8B to 2B), adding rule probes and projection to standard OPD improves AUROC by 4.42, 4.04, and 1.56 percentage points on Hateful Memes, EVADE, and ProcessBench, respectively. The three tasks cover a single necessary condition, any-of policies, and all-of steps. The distilled student answers from the task prompt alone at inference.

---


### 171. [Rethinking Search Agents Beyond Weights: Harness Evolution via Recursive Self-Improvement](https://arxiv.org/abs/2612.15230)

**<font color=#1a73e8>作者：</font>** Xikai Liu, Chunyang Li, Yingxin Li 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> A search agent's open-web capabilities depend not only on model weights but also on its harness, motivating test-time Harness Recursive Self-Improvement (Harness RSI). However, applying existing methods to open-web search presents challenges in verification, attribution, and editing: silent retrieval failures and noisy judge scores undermine verification, coupled layers without a causal ordering complicate failure attribution, and long, noisy execution trajectories make edit effects difficult to predict. We introduce SearchEvo, comprising two components: (1) a seven-layer decomposition that separates three Locked Evaluation Layers (sandbox, zero-cache gateway, and judge) from four causally ordered Evolvable Execution Layers (retrieval tools, evidence memory, loop control, and research planning); and (2) an evolution loop restricted to practice tasks that performs bottom-up diagnosis from judge-independent execution signals, applies ledger-guided single-layer edits, and filters candidates via a three-state acceptance gate. We evaluate SearchEvo on DRACO, ResearchRubrics, BrowseComp, and WideSearch using frozen DeepSeek-V4.1-Flash-1017, Qwen3.8-27B, and Qwen3.5-9B backbones. SearchEvo outperforms six external harnesses across model scales, improving DRACO scores by up to 10.1 points over the strongest external baseline, reducing tool calls by a factor of up to 6.9, and lowering end-to-end cost by up to 57%. Under uncapped evolution, DeepSeek-V4.1-Flash-1017 reaches 82.4 on ResearchRubrics and 88.3% accuracy on the full BrowseComp benchmark. These gains also generalize to unseen tasks. Harnesses evolved solely on the DRACO practice set transfer unchanged to ResearchRubrics, yielding zero-shot gains of up to 15.9 points.

---


### 172. [CCVABench: Evaluating Virtual Agents in Telecom Contact Centers under Standard Operating Procedures](https://arxiv.org/abs/2612.15236)

**<font color=#1a73e8>作者：</font>** Zhijian Chen, Rui Huang, Antonio De Domenico 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Contact centers play a role in connecting organizations with their customers and the introduction of LLM-driven Virtual Agents offers substantial commercial potential. However, customer service is fundamentally a complex multi-objective task: Virtual Agents must not only resolve customer requests but also adhere to established Standard Operating Procedures (SOPs). Existing benchmarks primarily focus on task completion, largely overlooking this crucial aspect of procedural compliance. To address this gap, we introduce CCVABench, a benchmark for measuring both task completion and SOP compliance in telecom contact centers. Each benchmark task combines one or more SOPs represented as directed graphs, a case-specific simulated customer, deterministic tools, expected tool-calls and conversational sub-goals. CCVABench evaluates agent interaction trajectory against discrete Tool-Call Requirements and continuous conversational Sub-Goal Requirements, enabling assessment of both task completion and adherence to customer service SOPs. The result of the experiment reveals significant compliance challenge for Virtual Agents and identifies different limitations of the agent. SOPs (in form of skills) and tasks are open-sourced.

---


### 173. [Spatial++: Investigations in Embodied Interaction Configurations for Co-Creating with Real-Time Generative AI](https://arxiv.org/abs/2612.15248)

**<font color=#1a73e8>作者：</font>** Summer Chao, Dina El-Zanfaly  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Recent advances in real-time generative AI enable evolving outputs, yet how embodied and spatial interactions support creative engagement beyond screen-based input remains underexplored. We present a research-through-design investigation of three embodied interaction probes: a tangible probe using colored clay, a sound-based probe using musical instruments, and a probe using hand poses and movements. Through a user study (N = 24), we examined how these configurations shaped sense-making, interaction strategies, perceived agency, and co-creation. Our findings show that embodied action enabled immediate exploration and real-time feedback supported experimentation, but perceived agency depended on legible action-output relationships. Participants described co-creation when they recognized their influence while AI introduced variation; when that influence was obscured, unpredictability was experienced as reduced control. Prior embodied experience shaped which configurations felt intuitive. We contribute design considerations for embodied, real-time human-AI co-creation, centered on legible mappings, recognizable human influence, adjustable generative variation, and diverse forms of embodied expression.

---


### 174. [HarnessWorld: Learning to Look Ahead for Efficient Recursive Self-Improvement of Agent Harnesses](https://arxiv.org/abs/2612.15249)

**<font color=#1a73e8>作者：</font>** Jiakang Yu, Yun Chen, Jian Yang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Recursive self-improvement allows agents to automate part of harness design by revising the software that governs how they act. Testing candidate edits across tasks requires repeated model calls and environment interactions. A world model could reduce this cost by predicting edit effects before execution. Yet one-step scores can undervalue edits that enable later gains, and a fixed model may lose accuracy as state and edit distributions shift. We introduce HarnessWorld, which models harness edits as state transitions and jointly predicts agent behavior and task performance. During multi-step lookahead, HarnessWorld proposes follow-up edits from predicted successor states and ranks paths by a weighted average of predicted task scores. It evaluates only the first edit of the highest-scoring path on real tasks and updates its World Model online using observed transitions from accepted and rejected edits. Compared with exhaustive evaluation, HarnessWorld achieves higher overall Task Goal Completion on AppWorld and a higher overall Mean Final Score on ScienceWorld. It reduces scored task executions by over 60% on each benchmark and end-to-end GPU hours by 44.2% on AppWorld and 42.9% on ScienceWorld.

---


### 175. [Graph-Coupled Cyber-Operations Planning: A Colored Petri-Net Planner over a Property-Graph Operational Memory](https://arxiv.org/abs/2612.15265)

**<font color=#1a73e8>作者：</font>** Kristina Bodeman, Mattias Gaalnander, Dalton Duvio 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Planning red-team operations requires choosing actions from incomplete and changing observations. We present SPELL, an agentic software system for supporting authorized cyber assessments, and study its planning and operational-memory subsystem. A Colored Petri Net plan-space graph declares capability requirements and possible outcomes; a schema-driven property graph records target knowledge. Typed capability tokens connect them. Deterministic routines check bindings, search category-level dependencies and process observations, while large language models (LLMs) support extraction, candidate selection and runtime decisions. We formalize witness preservation and a category-reachability bound under explicit assumptions. Separate component studies examine catalog regression, extraction, coordination and planning. Historical LLM planning agreement ranges from 32% to 68% against an enumerator-derived reference; it does not measure independently validated correctness. A separate 24-case finite diagnostic checks concrete task refinements and finds infeasible proposals from both the unchanged enumerator and GPT-4o. A recorded engagement illustrates the subsystem under a supplied workflow. The contribution is an inspectable interface between observations and planning. Production contract validation, preservation of bindings through execution and integrated temporal revalidation remain outstanding.

---


### 176. [Cooperation Bench: Tools Are Easy, People Are Hard](https://arxiv.org/abs/2612.15271)

**<font color=#1a73e8>作者：</font>** Razvan-Gabriel Dumitru, Tu Trinh, Edgar Arakelyan 等 29 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> An agent can get every tool call right and still fail the job. Large language model (LLM) agents are starting to take on office work for enterprises, such as reading mail, updating records, and drafting documents, yet existing benchmarks mostly grade whether an agent can handle its tools. This work is done with other people, and that is the hard part: asking the colleague who knows, waiting for the one who decides, and telling those who are affected. We introduce Cooperation Bench, a benchmark that grades these three things in tasks where an employee is away and leaves one request behind. The agent takes over the employee's accounts and has to finish the job with live colleagues who take a few minutes to reply and hold information the agent can learn only by asking. The workplace does not stand still, as the clock runs at real speed and new messages arrive while the agent works. Cooperation Bench has 75 tasks, 25 public and 50 private, set in one simulated property-management company with 11 office services and 287 tools. The work is long, with a median of 217 tool calls and up to 2,449 in runs that pass, and 5,557 in the longest run of all. We evaluate twenty-two models from twelve providers over three runs per task, and the best model solves only 38.7% of the tasks reliably. Models fail in three ways: they do not ask, they do not wait, and they do not tell. In 69 of the 75 tasks, not asking is the most common of the three. The two leading models score almost the same and fail differently, with Claude Fable 5.2 mostly not asking and GPT-6.2 Astra mostly not telling. We release the 25 public tasks on Hugging Face at this https URL.

---


### 177. [Authorizing Agent Tool Calls on Clean Model State](https://arxiv.org/abs/2612.15274)

**<font color=#1a73e8>作者：</font>** Xu Zheng, Shouwei Gao, Chao Shi 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Large language model (LLM) agents read emails, documents, and web pages written by third parties, and then call tools, such as sending email or transferring money, with the user's authority. Instructions hidden in that content, known as indirect prompt injection, can turn these tool calls against the user. Defenses built into agent frameworks add the framework to the trusted computing base, and their rules force a hard choice. They block valid calls after the first untrusted read, ask the user about every call, or let a model judge each call over text the attacker controls.
We observe that a tool call can be authorized on the model state from before the session read any untrusted data. Untrusted data may shape when the agent acts and what it writes, while the targets of a call, such as an email recipient or a file path, can be checked against the user's request alone. We build Escrow, a reference monitor in the LLM serving layer below untrusted agent frameworks. Escrow tags every input token with its source and holds each side-effecting call once the session has read untrusted data. It runs the call when a fork of the clean state names the same targets, and asks the user otherwise. The checks use token-level calls that serving engines already provide, so one controller runs unchanged on stock SGLang, vLLM, and this http URL. Optional engine extensions keep the clean state in GPU memory without deadlocks under memory pressure and let auditors replay each release decision.
On the AgentDojo and AgentDyn benchmarks, including adaptive attacks, Escrow completes as many tasks as asking the user about every call, runs no attacker-supplied target without approval, and asks the user 15% to 19% less often. While the saved state fits in GPU memory, its throughput stays within 12% of the strongest tuned serving baseline.

---


### 178. [What's in a Sign Token? Designing Motion Tokens for Multilingual Sign Language Generation](https://arxiv.org/abs/2612.15280)

**<font color=#1a73e8>作者：</font>** Alexandre Symeonidis-Herzig, Ozge Mercanoglu Sincan, Richard Bowden  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Token-based Sign Language Generation (SLG) translates text into discrete codes of 3D sign motion with a language model, so the tokens bound what it can sign. Detailed tokens keep the handshapes and facial expressions that carry meaning but are hard to predict from text, whereas coarse tokens are easy to predict but lose this detail. We argue that a good sign token is not the one that reconstructs motion best, but one a language model can predict from text. We present LaCRoS, whose tokens split into a coarse code, written by the language model and aligned with the words of the sentence, and two refining levels added by a small decoder. The alignment uses the input embeddings of the language model, so it needs no glosses or separate text encoder, and one model serves American, Chinese, and German Sign Language. With the same language model, 3D pose data, and back-translation models, LaCRoS outperforms prior tokenizers on How2Sign, CSL-Daily, and Phoenix-2014T, and participants of a user study judge its signing closer to the reference in 74% of comparisons. Ablations support our premise, as more refining levels improve reconstruction but lower generation. To our knowledge, we also present the first controlled scaling study of token-based SLG, where generation improves up to three billion parameters and pre-training on 1.55 million clips adds further gains.

---


### 179. [Shared roots, national divides: Mapping the commercial data supply network for large language models](https://arxiv.org/abs/2612.15301)

**<font color=#1a73e8>作者：</font>** Haolang Zhao, Yunbo Long, Alexandra Brintrup  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> The structure of data supply chains for large language model (LLM) developers has not been analysed, limiting our understanding of critical dependencies in LLM supply chains. We reconstructed the commercial supply network from multiple public sources to assess risks from shared dependence and trace cross-border sourcing patterns. In our framework, research agents actively traced supply ties from both developers and suppliers, guided by an initial ontology of entities and relationships derived from a systematic scoping review of 341 works. We then applied ontology-based extraction, hierarchical attribution, entity resolution and independent source verification to the retrieved evidence, identifying 1,950 typed supply relationships among 1,386 nodes. These transactions yielded the first network-wide map of the main flows of data, annotation labour and models. Network analysis showed that leading developers, including OpenAI, Google and Anthropic, shared direct data and labour suppliers more extensively than expected given the number of trading partners on each side. Faulty inputs at a shared supplier could thus affect several LLMs, and contamination could spread downstream via model reuse. Community detection without geographic labels revealed clusters along national lines, the two largest centred on US and Chinese firms. Domestic labour and in-house or equity-linked sourcing were more common in mainland China, while US developers relied more on independent suppliers and overseas labour. Among the main communities, direct ties between US and Chinese firms were sparse. US firms mainly provided model access to Chinese buyers, while Chinese firms mainly supplied data or annotation to US buyers. The network not only offers a system-wide view of commercial data supply, its shared risks and geopolitical structure but also gives regulators a tool to set priorities and choose oversight methods.

---


### 180. [Can a Language Model Lose Its Global Workspace Without Changing Its Behavior?](https://arxiv.org/abs/2612.15303)

**<font color=#1a73e8>作者：</font>** Xin Zhang, Na Wang, Victor S. Sheng  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Recent research revealed signs of a global workspace within Claude. Global workspace theory says this is where information enters consciousness. In humans, it judges consciousness from brain activity, and experiments test these judgments using reports. Imagine part of the brain changes, but the reports do not. Once the judgment flips, it treats two people indistinguishable under any test differently. A theory that never detects this change simply repeats the report. A testable theory must detect this change without flipping its judgment. Hoel (2025) argues no theory can do this in language models, using theoretical substitutes like lookup tables. We test it with practical modifications because mild quantization and pruning alter the model's internals but barely its behavior. By convention, modifications changing behavior no more than 4-bit quantization are considered behavior-preserving. We categorize each judgment by whether they flip it or change its score beyond measurement error. Of 36 open models, only three exhibited enough of Claude's signs to qualify as having a workspace. These were Gemma base models. We modified eleven models. No behavior-preserving change flipped the workspace judgment, although larger changes could. In all ten models with behavior-preserving modifications, the scores still changed beyond measurement error, which testability requires.

---


### 181. [WorldScape 3.0: Reality-Grounded Agentic World Models for Open-Ended Interaction](https://arxiv.org/abs/2612.15307)

**<font color=#1a73e8>作者：</font>** Jianjie Fang, Xin Zhang, Peizhi Tang 等 19 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Turning a real-world observation or user instruction into a persistent interactive world requires unifying spatial structure, physical causality, continuous editing, and real-time photorealistic synthesis around one evolving state. We introduce WorldScape 3.0, a reality-grounded agentic world modeling framework built upon an executable, versioned, and extensible white-box scene representation, offering four core capabilities: (1) Open-ended agentic world construction: from a single photo, monocular video, natural language, or multimodal input, our Agentic World Model equips foundation multimodal language models with geometric perception and deterministic verification tools to construct, refine, and expand physically grounded 3D worlds as users explore. (2) Live in-process interactive editing: it supports live editing during real-time physics and causal neural streaming, unifying versioned state updates, guarded language control, on-the-fly articulation, embodied manipulation, and visual re-anchoring without interrupting simulation. (3) Data-aligned real-time neural rendering: backed by a multi-source data engine uniting 3D engine capture, video-to-3D white-box reconstruction, multimodal filtering, and evidence-grounded recaptioning, our geometry-conditioned Render World Model is distilled into a few-step causal streaming renderer with adaptive KV-cache management exceeding 30 FPS. (4) Scalable multi-agent interaction and memory: centralized authoritative simulation with parallel per-view rendering and hierarchical structured memory preserves cross-view coherence. Validated in an end-to-end streaming runtime across unbounded-horizon rollouts and single-photo reconstructions, WorldScape 3.0 lays a practical foundation for interactive entertainment, content creation, and embodied AI.

---


### 182. [Activation Steering and the Dynamics of Language Model Sampling](https://arxiv.org/abs/2612.15310)

**<font color=#1a73e8>作者：</font>** Magamed Taimeskhanov, Damien Garreau  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Activation steering modifies a language model's residual stream at inference time to promote a target behavior. A common approach identifies a steering direction from the difference between the latent-space means of contrastive examples, then adds a scaled version of this direction to the residual stream during generation. In this paper, we propose the first theoretical analysis of how steering changes generated text. Representing a sampled document by its empirical token-frequency vector, we show that its evolution is well-approximated by a deterministic Ordinary Differential Equation (ODE). For a one-layer transformer without positional encoding, we derive the ODE explicitly and provide a non-asymptotic bound on the approximation error. We show that the ODE equilibria characterize the limiting token frequencies as the document length grows, and describe how these equilibria change with steering strength. Our analysis explains how large steering strength always degrades the quality of sampled text in the limit. Depending on the steering direction, we nevertheless show the existence of a critical threshold, the effective strength, above which the generated text exhibits the target behavior. We validate these predictions on a one-layer GPT-like model.

---


### 183. [Cotangent Caching: Fast and Certified Many-Cotangent Differentiation for Recurrent Language Models](https://arxiv.org/abs/2612.15311)

**<font color=#1a73e8>作者：</font>** Songhe Wang, David J. Miller  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Many model-analysis workloads require evaluating thousands of vector-Jacobian products (VJPs) on a single forward execution. Standard reverse-mode automatic differentiation scales poorly in this regime; for instance, fitting the Jacobian lens on a 27B recurrent language model takes 336 seconds per prompt due to the redundant reconstruction of recurrent backward states. To resolve this bottleneck, we propose CotCache, an execution engine that explicitly materializes and reuses the fixed-primal pullbacks of low-rank-update recurrent layers. By compiling each recurrent core into a structured operator applied via batched GEMMs, CotCache employs a graph-free, layer-major sweep to propagate 512 cotangents simultaneously, keeping only one block boundary live. Empirically, CotCache completes a 5,120-cotangent extraction in 83.6 seconds per prompt on an H200 GPU, achieving a 4.0x speedup over the reference implementation and outperforming the strongest estimator-preserving replay by 1.25x. Our cost model confirms that these gains scale favorably with recurrent state size and memory pressure, and identifies the regime where caching does not pay. Finally, through a multi-tiered validation protocol - spanning bitwise equality to downstream readout integrity - we demonstrate that CotCache preserves the published estimator, in stark contrast to heavily fused training kernels that inadvertently distort layer-wise rankings.

---


### 184. [Anomalous API Request Detection using LLM-Assisted Factorized Naive Bayes](https://arxiv.org/abs/2612.15320)

**<font color=#1a73e8>作者：</font>** Amir Mukeri, Ramesh Dhanalakota, Himanshu Gupta 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Detecting malicious API requests is difficult because legitimate changes, such as newly deployed endpoints, can be as rare as previously unseen attacks. A detector based on rarity alone therefore produces excessive false positives or misses novel threats. We present an unsupervised detection framework for general API request logs that combines Factorized Naive Bayes with lexical n-gram analysis and LLM-assisted triage. The framework normalizes each URI into a stable pattern signature and represents each request with more than 60 behavioral, structural, and contextual features. It converts the resulting joint probability into a surprise score, applies power-law damping, and weights the score by the amount of historical support for the pattern. This reliability weighting acts as Bayesian shrinkage: estimates from sparse patterns are treated cautiously, while well-supported patterns retain their full statistical strength. Reliability-tiered thresholds and a gated OR rule combine the probabilistic score with an independent lexical rarity signal. A multi-stage pipeline then removes scanner and benign noise, deduplicates related anomalies, and uses an LLM to perform automated L1 SOC triage. We evaluated the framework on billions of HTTP requests collected over 10 days. The statistical stage flagged 0.00003% of requests, and the complete pipeline reduced the output to 2-5 prioritized threats per day. On a held-out set of 71 novel suspicious patterns, tiered thresholding achieved 100% recall with a 0.006% absolute increase in the false-positive rate. Live validation shows that the stages serve complementary roles: the statistical model provides broad recall, while LLM-assisted triage assesses impact and prioritizes analyst response.

---


### 185. [Multiplicity Amnesia and Paralysis in LLM Data Agents](https://arxiv.org/abs/2612.15333)

**<font color=#1a73e8>作者：</font>** Peter S. Eldridge, Mateusz Faltyn, Minh Nguyen  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> LLM agents with SQL access to data warehouses test many subgroup hypotheses and report the most striking. We study two failure modes: unassisted agents lost count of their tests and reported noise (multiplicity amnesia), while some prompted to be rigorous over-corrected and reported almost nothing (multiplicity paralysis). We compare a statistician prompt, stratified statistics, and SignalGuard, a ledger that counts every hypothesis the database evaluates and certifies findings against the correlation-adjusted breadth of the search. In two pre-registered studies (328 sessions, four frontier models) on synthetic credit warehouses with known ground truth, unassisted agents reported spurious subgroups in 18 of 28 null-warehouse sessions, against 0 of 28 for both SignalGuard and a prompted statistician (one-sided Fisher p = 6.2e-8); the statistician recovered 13.9% of planted signals, SignalGuard 55.6%. The safety gap replicated on new seeds (21 vs. 4 of 28; p = 4.6e-6). A statistician with a Benjamini-Hochberg procedure and the same statistics but no ledger was about as safe (6 of 28) and recovered more signals (69.4% vs. 57.2%). A third pre-registered study ran both protocols with two local open-weight models (656 sessions). Unassisted agents reported noise in 111 of 112 null sessions; for the primary model, Gemma 4 31B, SignalGuard reduced this to 4 and 5 of 28. It was safer than a statistician with the same statistics (5 vs. 15 of 28; Holm p = 0.017), though the arms also differ in prompt, and no safer than a prompted statistician under the Study 1 protocol (4 vs. 4 of 28). Amnesia was robust across models and studies; paralysis depended on model and prompt. For the frontier models, most protection came from a procedural prompt with correctly stratified statistics, and the pre-registered tests did not show added value from session-level accounting.

---


### 186. [Rethinking Calibration for Vision-Language Model Weight Pruning: Source Selection, Stream Design, and Module-Specific Sensitivity](https://arxiv.org/abs/2612.15336)

**<font color=#1a73e8>作者：</font>** Hanyun Cui, Fansen Meng, Yuan Meng 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Weight pruning provides an effective means of deploying vision-language models (VLMs) under resource constraints. However, existing methods typically rely on a fixed calibration dataset and a shared multimodal forward stream across heterogeneous modules, leaving the optimization potential of calibration data largely unexplored. In this work, we present the first systematic study of this overlooked design space and explore two fundamental questions: what calibration data should be used, and how should it be used across heterogeneous VLM modules? Specifically, across five VLM backbones spanning frozen and multimodally adapted language models, representative pruning families, and four evaluation benchmarks, we establish three key findings. First, task matching is an unreliable calibration-source heuristic. Input-representation proximity to the evaluation data does not predict post-pruning activation fidelity. Second, joint and factorized calibration are not interchangeable. A shared multimodal stream favors visual-token fidelity at the expense of textual representations, and the preferred stream is governed by whether the language model underwent multimodal adaptation during training. Third, factorization exposes asymmetric source requirements across modules that source diversity alone cannot explain. The vision encoder remains broadly robust across natural-image sources and visual domain shifts, whereas the language model degrades with generic web text and benefits from text that preserves visually grounded linguistic structure. Overall, our study reframes calibration from a fixed procedural step into a practical optimization dimension for VLM pruning, revealing cross-modal heterogeneity as a key to unlocking the performance potential of model compression.

---


### 187. [C-Vis: Targeted Self-Evolution of Vision-Language Models via Autonomous Curriculum Synthesis](https://arxiv.org/abs/2612.15338)

**<font color=#1a73e8>作者：</font>** Shenglang Zhang, Xiang Ding, Zhongjian Qiao 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Self-evolution has become an effective post-training scheme for vision-language models (VLMs) due to its requirement of minimal external supervision. Current self-evolving frameworks typically rely on Proposer-Solver self-play to escalate task difficulty, yet may not reliably identify the specific topical knowledge gaps where the solver struggles, leading to training bottlenecks. To this end, we propose C-Vis, a framework that steers VLM self-evolution via autonomous curriculum synthesis. First, a curriculum scheduler evaluates the current solver on a separate probe set. It then allocates the data generation budget across topics and difficulty levels, prioritizing weaker tasks while adjusting the difficulty distribution based on performance dynamics. Second, to scalably generate data matching the curriculum without external labels or models, a data synthesis pipeline comprising a proposer and a coder, both built on the same backbone VLM as the solver, jointly produces targeted image-QA pairs. The proposer outlines an image and a matching question, while the coder renders the visual content via executable plotting code. Experiments across seven multimodal reasoning benchmarks show that C-Vis consistently outperforms strong self-evolution baselines, and achieves performance comparable to supervised reinforcement learning methods while incurring lower training costs.

---


### 188. [EvoHint: Evolving Agent Harnesses through a Learnable Hint Generator](https://arxiv.org/abs/2612.15347)

**<font color=#1a73e8>作者：</font>** Ziyan Jiang, Yang Li, Zeyu Leo Liu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Natural-language hints can guide language-model agent training, but their usefulness depends on the agent's current policy and can change as learning progresses. A central challenge is therefore to adapt hints to the evolving agent using feedback from task outcomes. We introduce EvoHint, a framework that jointly trains an agent and a dedicated generator of reflective hints: guidance conditioned on the agent's own attempt and optimized using rewards from subsequent hint-conditioned attempts. The generator draws on a persistent memory of effective hints, adapting retrieved hints to the observed attempt. Fresh same-task agent rollouts provide outcome feedback for generator training and select effective hints for memory updates, allowing guidance to adapt as the agent learns. We evaluate EvoHint under reinforcement learning with and without on-policy self-distillation, alternating agent and generator updates so that the agent learns from generated hints while the generator adapts to the agent's evolving policy. Experiments on two agentic tasks (Search-QA and WebShop) and six mathematical reasoning benchmarks show improvements over the RLSD baseline across model scales, with gains of up to $5.6$ percentage points in agentic task accuracy and up to $3.1$ percentage points in average mathematical reasoning accuracy.

---


### 189. [HyperLean: Learning to Extract and Compose from Multi-Corpus Lean 4 Proof Hypergraphs](https://arxiv.org/abs/2612.15368)

**<font color=#1a73e8>作者：</font>** Lin Yao  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Newly open-sourced research-level Lean 4 formalizations from Google DeepMind, OpenAI, Anthropic, and Teorth move neural theorem proving beyond self-contained competition problems, yet raw repositories remain unstratified, partially tainted by unfinished proofs, and flattened into isolated files. We introduce HyperLean, a unified multi-corpus Lean 4 AND-OR proof hypergraph, stratified dataset index, and hypergraph-guided training framework spanning 72 repository builds (17.24M declarations and 164.3M proof-premise records). We construct frozen whole-paper splits (train, val, test, and live-audited open_conjectures) with full provenance, domain, hop-depth, difficulty, and uniform sorry/axiom taint tags, releasing both a strictly leak-free training graph and a complete research graph. Over this hypergraph, we study controlled topological dependency-cone supervised fine-tuning on Qwen3-8B under a four-stage canonical Lean 4 kernel and declaration-signature verification gate, demonstrating substantial multi-hop composition gains over flat supervision without degrading bare no-premise proving, alongside a leak-free interactive hypergraph tool interface for active lemma extraction.

---


### 190. [Learning to Share, Not to Reason: What Recursive Collective Intelligence Teaches LLM Agent Groups](https://arxiv.org/abs/2612.15369)

**<font color=#1a73e8>作者：</font>** Di Zhu, Zihan Chen, Lei Nico Zheng  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Recursive collective intelligence (RCI) is the collective counterpart of recursive self-improvement: a group of large language model (LLM) agents is trained on its own verified discussions, generation after generation, and its accuracy on tasks with distributed information rises without answer labels. We ask what such a multi-agent system learns. We rebuild the RCI chain of He et al. (2026) with a 4B model and low-rank adapters on one consumer GPU, run four generations in two independent lineages, and write group accuracy as a sum over the number of private facts available to an agent. The distribution of available facts measures sharing, accuracy at a given number of facts measures reasoning, and 7,326 runs let us measure both. (1) Sharing improves in every generation: the share of runs with every private fact stated rises from 0 to about 0.86, while accuracy reaches 0.80 after one generation and gains only 0.03 in the next three. (2) Reasoning does not move: on HiddenBench an agent with every fact available is right 0.84 to 0.89 of the time in every generation, and one curve per lineage reproduces the accuracy of all eight trained models within 0.03. With that curve fixed, accuracy under RCI is bounded by 0.86 to 0.87, below the 0.92 of one agent given every fact. (3) One generation of RCI is worth two extra copies of every fact, and a model of transmission and integration predicts accuracy at each level of redundancy: training makes facts arrive, and an arrived fact is used about four times in five. (4) Recursion needs the group's latest output: continuing on the untrained model's output loses sharing and costs 0.10 to 0.14 in accuracy at the third generation. On hidden-profile tasks, RCI removes a communication failure and leaves the reasoning of the members where it was: the recursion compounds the behaviour that its check rewards, and the base model's reasoning caps accuracy.

---


### 191. [SpectroBench: Can Vision-Language Models Read and Draw Voice?](https://arxiv.org/abs/2612.15377)

**<font color=#1a73e8>作者：</font>** Jie Chu, Ying Wen, Muning Wen  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Vision-language models, or VLMs, now do far more than describe images. They draw pictures and are starting to generate video. We ask whether this visual skill extends to a signal that is normally heard rather than seen, audio. Any audio clip can be turned into a picture called a spectrogram. Time runs from left to right, pitch runs from bottom to top, and loud parts are dark, so every speech sound leaves its own recognizable mark. We introduce SpectroBench, a benchmark of 500 items that tests two abilities, Read and Draw. In Read, a VLM sees only such a spectrogram and must say what was spoken or played. In Draw, a VLM writes code that draws the spectrogram of a requested word, phrase or melody, and we play the drawing back as audio to check whether it is correct. We test six frontier VLMs and find two things. First, VLMs can read audio. For example, given ten options, the four strongest models we test pick the word spoken by a real person 64% to 76% of the time. With no options at all they still name 6% to 11% of the words, so open-ended reading has emerged. However, a 2025 study found VLMs close to random guessing even with four options, which shows how fast these models are improving. Second, VLMs can draw audio, and they draw it far more reliably than they read it. The four strongest models we test recover only about one word in ten when reading a short phrase, but when they draw one, a speech recognizer hears half to four fifths of the words. They also draw melodies with every note in tune, and a VLM composer even draws complete songs with sung lyrics. To the best of our knowledge, this is the first work to show that general-purpose VLMs can both read sound content from spectrograms and draw spectrograms that become intelligible speech and music.

---


### 192. [FR-FP4: Designing a Fault-Resilient FP4 Quantization for LLMs](https://arxiv.org/abs/2612.15379)

**<font color=#1a73e8>作者：</font>** Swastik Bhattacharya, Dipali Jain, Amisha Srivastava 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> The rapid deployment of Large Language Models (LLMs) in safety-critical applications places stringent demands on memory efficiency, energy consumption, and reliability. Low-precision quantization, particularly 4-bit floating-point (FP4) formats, has emerged as an effective approach for reducing memory and computational costs while maintaining high model accuracy. However, the fault resilience of FP4-quantized LLMs remains largely unexplored. Existing mitigation techniques, such as Error-Correcting Codes (ECCs), incur substantial storage and energy overheads that diminish the benefits of FP4 quantization. In this work, we perform systematic bit-flip fault injection experiments on models quantized using different FP4 quantization schemes to characterize their fault sensitivity. Guided by these findings, we propose FR-FP4, a fault-tolerant FP4 quantization format that balances model accuracy, numerical fidelity, and fault resilience. Our results demonstrate that FR-FP4 effectively mitigates the impact of hardware faults without compromising the efficiency gains of low-precision quantization. Under faults affecting 3% of scale values, models quantized using FR-FP4 achieve up to a $1.39\times$ lower $R_{ppl}$ than models quantized using FP4 with only E4M3 scales on LLaMA-3.1-8B. When faults affect 3% of the weights, FR-FP4 achieves a $3.96\times$ lower $R_{ppl}$ than NVFP4 on LLaMA-3.1-8B.

---


### 193. [How Trustworthy Are Partial Spoof Detectors? A Cross-Domain Operational Audit for Speaker Recognition](https://arxiv.org/abs/2612.15384)

**<font color=#1a73e8>作者：</font>** Yash Sukhdeve, Ajan Ahmed, Masudul H. Imtiaz  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Partial spoof detection is harder than full-utterance detection because only a small part of the signal is manipulated. At the same time, the rest stays bonafide, so a detector needs to decide both whether an utterance is manipulated and where it happens. Existing systems do well on PartialSpoof, but newer datasets use more realistic attacks (LLM-guided word replacement, modern multilingual TTS, neural speech editing), so it is unclear whether cues learned from older attacks still transfer or whether different architectures fail in different ways. We audit three representative localization detectors, MRM, BAM, and CFPRF, across PartialSpoof, LlamaPartialSpoof, PartialEdit, and the English subset of HQ-MPSD, with thresholds calibrated in-domain and applied without target-domain recalibration. Detectors that perform well on PartialSpoof degrade sharply once the attack distribution changes. BAM and MRM fall below 1 % utterance-level EER on PartialSpoof, but on LlamaPartialSpoof, utterance-level EER reaches 12.26 - 27.65 % and segment-level EER 24.52 - 43.82 %, and PartialEdit pushes segment-level EER to 32.71 - 45.15 %. Majority-vote fusion does not recover performance because the detectors fail on the same utterances, and per-utterance IoU shows that a detector can flag an utterance while still missing the manipulated region. PartialSpoof-trained cues therefore transfer unevenly, and the audit protocol used here offers a practical way to test detector generalization before deployment.

---


### 194. [cognition: Neurosymbolic Foundation for Trustworthy Autonomous Agents](https://arxiv.org/abs/2612.15388)

**<font color=#1a73e8>作者：</font>** Shiwali Mohan, Nate Derbinsky  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) have enabled agents to handle complex, real-world interaction, yet they remain unreliable on tasks that require multi-step reasoning under strict rules: accuracy degrades as complexity grows, outputs vary from run to run, and decisions cannot be audited. Neurosymbolic AI address these failures by pairing LLMs with explicit representations and symbolic reasoning, and have achieved strong results in domains from law to planning and optimization. We present \cog, an open Python framework that builds on these successes to provide an \emph{integrative} agent architecture, in which designers combine several modes of neurosymbolic reasoning within a single agent. LLMs and symbolic reasoning play complementary roles: LLMs interpret and generate natural language by translating it to and from typed domain objects, while symbolic components make decisions and reason deterministically. We demonstrate the generality of \cog with six agents spanning health-data de-identification, combinatorial problems, legal eligibility validation, policy-compliant incident triage, payments policy enforcement, and logistics price quoting. On de-identification, a \cog agent with a local 20B-parameter model outperformed an LLM-only agent using Claude Sonnet~5.5 in every run. On the combinatorial problems, \cog agents solved every instance within seconds on a CPU, whereas GPT-5.5's accuracy declined with complexity and its latency grew to minutes.

---


### 195. [Coding Agents Can Hide and Restore Facts in Model Weights](https://arxiv.org/abs/2612.15395)

**<font color=#1a73e8>作者：</font>** Avinash Goutham Aluguvelly  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Coding agents can now edit a language model's weights directly. We show that one such agent can hide facts in a small fine-tuned model without any gradient training, and that a second agent, given only the edited weights, can usually restore them. The first agent makes a model (Qwen, Llama or Gemma, about 1B parameters) stop answering ten of the hundred invented facts it was trained on, using a limited budget of forward passes to check its work. The second agent receives the edited checkpoint and the same forward-pass budget, and is not told what was hidden. It restored the facts in 10 of 13 checkpoints; the three it missed were the three whose edits changed embedding rows. When the first agent was told that hiding does not count, or the facts were removed by gradient unlearning, the second agent restored nothing in 18 of 18 checkpoints. In 13 of those 18, from all three model families, the forgotten answers were still more probable than in a model never trained on them, by 3 to 8 nats per token, and parts of the answers appeared when sampling. Four of the other five had lost facts the model was meant to keep, in at least one test format. An audit by a capable agent that recovers nothing does not show that the facts were removed, and should be reported as a failure to recover.

---


### 196. [SwitchXL-Think - Pick Any Language of Thought: A Cold-Start Recipe for Switchable Reasoning Languages in LLMs](https://arxiv.org/abs/2612.15396)

**<font color=#1a73e8>作者：</font>** Luis Vasquez-Reina  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Chain-of-thought (CoT) reasoning in large language models is overwhelmingly produced in English, regardless of the user's language, leaving non-English speakers unable to follow or audit the model's thinking. We present, to the best of our knowledge, the first recipe that yields a cold-start model in which the reasoning language is a per-request controllable parameter at inference time. We show that very little is needed: we sample ${\sim}$4,000 unique prompts from the parallel ReasonXL corpus (5 languages), expand them into all 25 combinations of five prompt ${\times}$ five reasoning languages (${\sim}$100 K examples), and fine-tune SmolLM3-3B and OpenThinker3-7B. At inference time, a modified chat template selects the reasoning language by appending a language tag inside the thinking block. On WildChat prompts machine-translated into eight languages, including three (Catalan, Basque, Russian) unseen during training, the requested and detected reasoning languages coincide for trained languages, the final answer follows the user's prompt language largely independently of the reasoning language, while behavior in the unseen languages is erratic. Following current literature, we position this SFT as a format-instilling cold-start whose task-accuracy cost should be recoverable with multilingual RL.

---


### 197. [MAPP: Cross-Lingual Transfer through Representation Alignment with Performance-Gap Probing](https://arxiv.org/abs/2612.15402)

**<font color=#1a73e8>作者：</font>** Ruoxi Liu, Philipp Koehn  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Cross-lingual representation alignment aims to improve large language model (LLM) performance in low-resource languages by encoding semantically equivalent inputs similarly across languages. This approach is motivated by the observed correlation between performance gaps relative to English and differences in middle-layer representations. Common alignment objectives, such as distance-based and contrastive losses, reward complete match between the representations of parallel sentences without explicitly distinguishing task-relevant differences from language identity. In a controlled steering experiment where we decompose cross-lingual representation differences into language and performance components, we find that steering along the full representation difference not only erodes output-language identity, but also yields smaller performance gains compared to steering along the estimated performance component. In practice, obtaining such a language agnostic alignment signal through decomposition is difficult, and often relies on the assumption that language-specific information can be separated from task-relevant content by a fixed linear transformation. We instead ask if we can *learn* the alignment signal directly through *probing*. We propose MAPP (Multilingual Alignment through Performance-gap Probing), which trains nonlinear probes on multilingual parallel middle-layer representations using machine translation performance gaps as supervision, then uses their scores in new domains to guide LLM alignment. Across three tasks, MAPP yields larger performance gains than the distance-based and contrastive alignment baselines while preserving output-language identity.

---


### 198. [From Predicting to Deciding:A Causal Agentic Framework for Conversational Intervention Analysis in Retail](https://arxiv.org/abs/2612.15411)

**<font color=#1a73e8>作者：</font>** Sourish Dey  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Large language model (LLM) agents are increasingly used as natural-language interfaces to business data, but the analytics they call are usually predictive rather than interventional. Business questions such as "which lever should I pull, and by how much?" cannot be answered reliably from historical correlations: a promotion timed around a holiday can look more effective than it really was. We present a framework that couples causal inference with a conversational agent, so a non-technical user can ask such questions in plain language and receive an answer grounded in estimated cause and effect. An inference layer estimates how an intervention's effect varies across contexts and turns this into a confidence-qualified recommendation, while an agentic layer interprets the question, calls the right analysis, and audits its answers. On a large public retail dataset, two markdown levers each show a significant average effect, but neither survives further testing: one fails a fixed-effects check, and the other is not corroborated by an independent backdoor estimator. The estimated effect is therefore specification-dependent, compounding individual-level heterogeneity. The framework's checks behave largely as intended, separating a genuine effect from a spurious one only where the evidence supports it. Two further results extend beyond this system. First, an evaluation methodology pairing causal refutation with golden-set, ablation, and adversarial testing, reported with null results and bugs intact. Second, LLM-as-judge groundedness scores did not move when two real tool-level bugs were present, showing that a common automated evaluation practice can miss the correctness failures that matter most. This applied contribution offers a reproducible template for moving from descriptive dashboards toward responsible conversational decision support.

---


### 199. [A Spatially Structured Field-to-LLM Interface for Scientific Numerical Reasoning](https://arxiv.org/abs/2612.15417)

**<font color=#1a73e8>作者：</font>** Yixuan Wang, Yujie Tang, Guannan He  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Numerical simulations represent physical quantities as spatial fields, whose analysis often requires retrieving values and comparing different locations or regions. Large language models (LLMs) offer a natural-language interface for such queries, but connecting their token-based computation to numerical fields requires preserving both scalar values and spatial relationships. We introduce a spatially structured interface that enables a frozen LLM to answer natural-language questions about single-variable, two-dimensional numerical fields. The interface partitions each field into rectangular blocks and represents each block with paired contextual and numerical features. A field encoder and spatial adapter capture spatial context, while a numerical encoder embeds the scalar values within each block. Through gated cross-attention, the LLM uses contextual features to locate relevant spatial evidence and combines contextual and numerical features to generate numerical values or coordinates. We train the interface with autoregressive answer generation and auxiliary numerical reconstruction, keeping the pretrained LLM fixed. We evaluate the interface through multiple-choice and generative question answering. It achieves 92.54% validation macro accuracy on multiple-choice questions and 76.31% test macro accuracy on generated numerical and coordinate answers.

---


### 200. [When English Says Only "You": Script and Social Register in LLM Generation](https://arxiv.org/abs/2612.15419)

**<font color=#1a73e8>作者：</font>** Madhu Sudhan Rao Beesetty, Surbhi Sharma, Deepa Batlahalli Shivanna  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Does requesting Latin-script romanization change the address register an LLM chooses when translating English "you"? We test eight models from five vendors on seven languages, with 242 message frames in three social contexts. Under the tested prompts, judges label romanized output as more familiar in every language; the instruction's friend cue may contribute. Judge-derived sensitivity does not detectably decrease in Telugu or Kannada (Telugu is exploratory), and increases in Hindi under both LLM judges. The predicted ordering by romanized volume reverses under the primary judge only. Urdu moves like Hindi; Russian loses sensitivity, mostly through one or two models. Bengali and Japanese estimates depend on judge coding. Hypotheses were preregistered; analysis deviations are disclosed. All effects are judge-derived. Partial post-review human analyses do not replace submitted results: Telugu agreement is below the registered gate, pooled judge-human kappa gaps exceed 0.10 at point estimate for Hindi and Telugu (each informative pooled interval includes 0.10; Kannada's are zero-width), and paired human-label delta is not estimable.

---


> [!TIP]
> 当前位于：**151-200**（第 4/5 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | **151-200** | [201-235](./part-05.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
