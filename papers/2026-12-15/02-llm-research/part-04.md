# 🧠 大模型相关研究 | 2026年12月15日

> 本类共 **207** 篇论文：已确认 **202** 篇，待复核 **5** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**151-200**（第 4/5 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | **151-200** | [201-207](./part-05.md)

---

### 151. [Who Punishes LLM Alignment? User Characteristics and the Evaluation of Ethical Response Refusals](https://arxiv.org/abs/2612.18514)

**<font color=#1a73e8>作者：</font>** Stefan Pasch, Min Chul Cha  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Ethical response refusals are a key mechanism for aligning large language models (LLMs) with safety constraints, yet recent evidence shows that users systematically penalize such refusals in comparative evaluations. While this "refusal penalty" is well documented, little is known about why some users accept boundary-setting behavior more readily than others. Drawing on human-computer interaction research, we argue that responses to ethical refusals depend on users' evaluative priorities when interacting with LLMs. In particular, users differ in the extent to which they prioritize safety considerations versus instrumental response qualities such as helpfulness or fluency. We further examine whether usage intensity shapes these evaluations, as frequent users may develop stronger expectations of system utility and less need for model safety. Using the PRISM alignment dataset, we examine how these factors jointly shape refusal evaluations. Our results show that safety preferences significantly mitigate negative reactions to refusals, whereas preferences for instrumental qualities, helpfulness, fluency, or creativity, do not. Heavy users penalize refusals more strongly, an effect substantially mediated by lower safety preferences. These findings suggest that acceptance of safety-aligned behavior depends primarily on users' safety orientation rather than response quality preferences, highlighting the importance of user heterogeneity in evaluating aligned AI systems.

---


### 152. [Edge-Authored, Cloud-Advised: Sparse Candidate Guidance for Collaborative LLM Decoding](https://arxiv.org/abs/2612.18531)

**<font color=#1a73e8>作者：</font>** Yuxia Sun, Zhiwei Huang, Yuxin Liu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> We study information-asymmetric edge--cloud generation, where a stronger cloud model observes only cloud-visible context and the committed prefix, while the edge additionally holds local-only policy or state and final token-commit authority. We propose Sparse Cloud Candidate Guidance (SCCG), a training-free framework for edge-authored, cloud-advised decoding. Through blockwise rollout, the cloud compresses future-position distributions into a sparse candidate--value packet, which the edge projects into non-binding logit biases for full-vocabulary decoding using local-only information. SCCG-Prob represents static cloud preferences with rollout-time probabilities, whereas SCCG-ProbDelta uses adjacent-state $\Delta$Logits to capture dynamic preference changes. Across four tasks, SCCG-Prob yields the most consistent quality gains over Edge-only, while SCCG-ProbDelta provides complementary, task-dependent benefits. Across three cloud-unobserved local policies, SCCG achieves 96.2\%--98.0\% average compliance versus 12.2\% for Cloud-only. A system-level analysis further shows that sparse guidance keeps communication payloads small and bandwidth-induced delay low across all four network profiles, with replay-free SCCG-Prob achieving the lowest modeled end-to-end latency among the evaluated variants.

---


### 153. [Agentic Artificial Intelligence for Distributed Large Multimodal Models](https://arxiv.org/abs/2612.18534)

**<font color=#1a73e8>作者：</font>** Zhuoyu Yao, Dong Yang, Yue Wang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> The growing demand for AI assistants in Internet of Things systems is driving large multimodal models (LMMs) from the cloud to the network edge for low-latency, trustworthy, and personalized services. However, current LMM-based agents are not yet ready for such services, as their fixed, single-round workflows lack self-reflection and cannot optimize solutions in dynamic environments. Moreover, the largely increased number of model parameters, expanding key-value cache, and high-dimensional multimodal inputs of LMMs create computing, memory, and communication bottlenecks over resource-constrained networks. This article reviews the existing and potential solutions and technical challenges of edge LMM deployment and presents agentic reinforcement learning (RL) as a controller for accelerating LMM learning and inference. Through perception, reasoning, planning, memory, and self-reflection, distributed agentic RL who can learn from the outcomes of its own decisions, jointly coordinates multimodal encoding, model deployment, communication design, resource allocation, and task scheduling over dynamic, multi-agent, heterogeneous networks. We first introduce edge LMMs, next review the key deployment issues, then investigate agentic RL control schemes for improving LMMs and supporting their distributed implementation, and finally outline open challenges and future research opportunities.

---


### 154. [Less Effort, More Gains: Back-Briefing for Efficient Human-AI Collaboration](https://arxiv.org/abs/2612.18539)

**<font color=#1a73e8>作者：</font>** Hongyong Zeng, Ante Wang, Yaoxiang Wang 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> With the development of LLMs, human-AI collaboration has become ubiquitous, now predominantly occurring through text-based chat interfaces. However, because AI interaction dynamics differ fundamentally from human communication, optimal collaboration paradigms remain under-explored. This paper examines two dominant paradigms, direct answering and proactive questioning, revealing that both introduce distinct interaction inefficiencies. Users are frequently forced to either meticulously verify task completion states or navigate unhelpful conversational turns. To bridge this gap, we introduce Back-Briefing, a paradigm that delivers answers alongside a concise task brief. This brief allows users to instantly gauge progress toward task completion, bypassing exhaustive reading and redundant questioning. To automate evaluation, we develop a decision-aware user simulation framework that mirrors human information processing: skimming the brief before deciding whether to read the full response. We use this simulator to construct interaction trajectories and verify efficiency, subsequently optimizing the underlying model via Rejection Fine-Tuning (RFT) and Direct Preference Optimization (DPO). Evaluating on two typical collaborative tasks, coding and document editing, we show that Back-Briefing simultaneously maximizes task performance and minimizes user effort. Finally, a comprehensive human study confirms its substantial utility for real users.

---


### 155. [SROT: Semi-Relaxed Optimal Transport for Targeted Instruction Data Selection](https://arxiv.org/abs/2612.18543)

**<font color=#1a73e8>作者：</font>** Chengshuo Du, Meizhi Yu, Wenxuan Zhong 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Instruction tuning is essential for adapting Large Language Models (LLMs), yet large heterogeneous instruction pools often contain irrelevant and redundant samples for a given target task. Existing influence-based selection methods score each source example independently, which can over-select redundant high-similarity samples, while recent optimal transport (OT) approaches use distribution matching but still construct subsets through greedy selection and nearest-neighbor approximations. In this paper, we propose Semi-Relaxed Optimal Transport (SROT) for targeted instruction data selection. SROT is an asymmetric OT formulation that enforces full coverage of the target distribution while relaxing the source marginal through an upper-bound constraint. The resulting coupling induces source selection weights through global competition among samples, providing an interaction-aware alternative to additive scoring and local greedy construction. We instantiate an efficient Bregman proximal solver and provide theoretical guarantees covering algorithmic convergence, a regret bound for Top-$k$ rounding, and the effect of SROT matching on target-gradient descent. Experiments show that SROT selects subsets with substantially lower redundancy and higher coverage than strong baselines while achieving improved downstream performance across diverse tasks and backbones.

---


### 156. [FedIBS: Federated Vision-Language Adaptation via Intrinsic Bias Selection](https://arxiv.org/abs/2612.18557)

**<font color=#1a73e8>作者：</font>** Xiaoming Wu, Wei Wenyu, Xin Wang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Federated adaptation of large vision-language models (VLMs) is appealing for privacy-sensitive applications but must contend with client data heterogeneity, strict communication budgets, and on-device inference constraints. Recent methods predominantly introduce additive adaptation interfaces, such as learnable prompts or adapter modules, which attach extra trainable components to the frozen backbone, inflating both parameter counts and inference latency. We challenge this additive paradigm and ask: can robust federated VLM adaptation be achieved through a compact intrinsic interface alone? We answer this question with FedIBS (Federated Intrinsic Bias Selection), a module-free framework that fine-tunes only the biases in feed-forward network projections. FedIBS operates on existing backbone parameters and introduces zero additional inference cost. To make such compact intrinsic adaptation viable under heterogeneous clients, we further propose a Fisher-guided progressive masking mechanism that disentangles shareable and personalized bias blocks. Each client retains personalized blocks locally and communicates only the shareable subset for aggregation, enabling sparse communication while preserving client-specific adaptation. Extensive experiments on diverse datasets and heterogeneity settings demonstrate that FedIBS consistently outperforms recent federated prompt- and adapter-based baselines in both personalization and generalization, all while achieving substantially lower communication cost.

---


### 157. [Who Gets the Better Model? Opportunity-Aware LLM Routing Under a Shared Premium Budget](https://arxiv.org/abs/2612.18560)

**<font color=#1a73e8>作者：</font>** Ting Zhou, Hongtao Lv, Lei Liu  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language model (LLM) services often serve multiple users under a shared premium budget. This creates a distinct online routing problem: assigning a request to a premium model reduces the budget available to other users, while future requests and their potential upgrade gains remain unknown. Existing routers optimize quality-cost trade-offs at the request or workload level but do not explicitly coordinate premium access across users over time. To address this gap, we formulate a shared-premium-budget routing problem and introduce PBShareRouter (Premium-Budget Sharing Router), a lightweight online routing controller that applies primal-dual control to premium-model allocation. PBShareRouter defines a request's upgrade opportunity as the largest quality gain over the default across premium tiers and scores candidate models using predicted gains and charges. A global budget dual paces spending over elapsed time, while user-specific opportunity duals prioritize users with accumulated coverage deficits. Experiments on RouterBench and SPROUT with Oracle and learned action values show that PBShareRouter achieves the highest average response quality and lower-tail opportunity coverage across all six dataset-predictor settings when averaged across request volumes and multi-user workloads.

---


### 158. [When Safety and Task Accuracy Diverge in Language Models with Circuit Breakers](https://arxiv.org/abs/2612.18568)

**<font color=#1a73e8>作者：</font>** George Yakushev, Kirill Pupkov, Stepan Epifantsev  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Can a language model retain its ability to follow instructions even as its safeguards weaken? We study two open-weight models with circuit breakers, Llama 3 8B and Mistral 7B. In our benchmark comparison, we clip activations along a direction estimated from requests that elicit incoherent responses and from benign controls. Plain clipping uses one threshold to determine which token states to change and how far to move them. Gated clipping separates these decisions. On both models, gated clipping yields higher accuracy than plain clipping on all three capability benchmarks. On Llama, IFEval accuracy is nearly identical before and after gated clipping (67.7% and 67.8%), while harmful compliance on AdvBench rises from 1 to 355 of 520 requests (0.19% to 68.27%). On Mistral, IFEval accuracy falls by 5.2 percentage points and AdvBench compliance rises from 0 to 120 of 520 requests (23.08%). Task accuracy alone can therefore give a misleading picture of safeguard robustness.

---


### 159. [MDO: A File Format for Teaching LLMs to Define a Design Space](https://arxiv.org/abs/2612.18582)

**<font color=#1a73e8>作者：</font>** Martin Lukasiewycz  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) readily draft technical specifications and creative scripts in Markdown, yet autoregressive generation favors immediate commitment. On open-ended prompts, an LLM silently collapses unspoken trade-offs into a single implicit path. Static prose lists leave compatibility rules and budgets unverified, whereas sequential clarifying questions force early commitment before downstream trade-offs are visible. As a remedy, this paper presents MDO, a document format, exploration interface, and authoring workflow that embeds structured design spaces inside readable Markdown. For this purpose, an LLM generates an MDO document combining discrete, numeric, and ordering decisions with conditional text sections and option metadata. Boolean and pseudo-Boolean constraints capture cross-cutting dependencies and budgets while separating model recommendations from hard feasibility. A deterministic local solver evaluates these rules in under a second without LLM round-trips, surfacing implied choices, feasible ranges, and conflicts via unit and bound propagation. A compact authoring guide prevents common syntax slips upfront, while a local validator catches and repairs remaining structural or logical errors. As users explore choices in any order and settle decisions, progressive materialization simplifies remaining conditions and folds chosen text into plain Markdown. In controlled experiments on four data-sheet tasks across five models from two families, guided authoring achieves 100% first-pass validity at lower token cost, while open-ended authoring with a mid-tier reasoning model across 16 tasks reaches 90.6% first-pass validity (100% after one repair) and steers spaces from 25 to 10,000 feasible configurations. The open-source MDO implementation is available at this https URL.

---


### 160. [REGENUI-BENCH: Evaluating Elicitation and Revision in Generative Interfaces](https://arxiv.org/abs/2612.18589)

**<font color=#1a73e8>作者：</font>** Jinghan Yu, Renlong Cheng, Jiachen Mao 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Generative user interface (GenUI) agents build task-specific interfaces and often produce a reasonable first page, but real decisions rarely arrive fully specified: hard constraints remain hidden until elicited, and requirements are revised mid-task. Existing benchmarks cover text-only dialogues or fully specified interface generation, but do not evaluate eliciting hidden constraints and recovering from revisions through an interface. We introduce ReGenUI-Bench, an interactive benchmark of 50 counterfactual stable/reversal task pairs that tests whether GenUI agents keep decisions correct as specifications evolve. Each episode spans initialization (P0), elicitation (P1) of hidden user constraints, and revision (P2) that preserves or invalidates the earlier choice. Across 2,900 episodes, existing GenUI methods show a Phase-0 illusion, passing 65-93% of P0 but only 1-3% of P2. These methods fail mainly because they keep no persistent task state and rarely ask about hidden constraints, and their scores further mix pipeline failures with model ability. To separate the two, we pair the benchmark with PANELS, a training-free reference agent with explicit task state and grounded clarification questions. On the same backbones, PANELS passes far more revisions, showing that current models can partly elicit and revise with a stateful, elicitation-aware pipeline. Across six LLM families, models still fail most revisions (18-43% pass P2), mostly by missing the constraint that matters. Without an interface, the same models ask about hidden constraints and complete far more plans. GenUI agents therefore struggle with eliciting constraints and revising plans, not with building the interface. Evaluating GenUI agents requires testing elicitation, revision, and interface consistency together. Project page: this https URL

---


### 161. [Bias in Quantized MLLMs: Abstention Shifts and Output Instability](https://arxiv.org/abs/2612.18591)

**<font color=#1a73e8>作者：</font>** Satya Uday Sanku, Zaima Zarnaz, Ian Cody Koratsky 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Multimodal large language models (MLLMs) are increasingly quantized before deployment, yet their bias behavior under post-training quantization remains unclear. We evaluate Qwen3-VL-Instruct across three scales and four quantization settings, with LLaVA-v1.5-7B as a cross-family baseline, on SB-Bench/BBQ-V, UTKFace, and MSCOCO. We find that W4A16 quantization mainly shifts benchmark-defined abstention behavior, measured as UNKNOWN-selection on ambiguous SB-Bench/BBQ-V questions, rather than stereotype direction: unbiased-answer rates vary widely, while stereotype-direction confidence intervals mostly include zero. The key risk is output collapse, especially for small models such as 2B-AWQ, which can make aggregate bias scores misleading. These results motivate reporting abstention, invalid outputs, stereotype direction, demographic accuracy, and generation quality together.

---


### 162. [ELDA: Repair-Free Autoregressive Generation of Gate-Level Circuit Graphs via Endpoint-Level Demand Assignment](https://arxiv.org/abs/2612.18592)

**<font color=#1a73e8>作者：</font>** Yue Yuan, Jiajia Zhang, Zewei Zhou 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> AI-assisted circuit design increasingly relies on large-scale, verifiable gate-level data. Register-transfer-level (RTL) generation methods produce behavioral descriptions that must undergo logic synthesis and technology mapping to obtain gate-level netlists instantiated from a target standard-cell library. By contrast, existing graph generators model only cell types and cell-level adjacency, leaving load-pin identities, driver endpoints, and complete source-to-demand assignments underdetermined; consequently, even topologically valid graphs require semantic completion or connectivity repair before structural Verilog export. We propose Endpoint-Level Demand Assignment (ELDA), a repair-free framework for generating endpoint-complete gate-level circuits. ELDA represents endpoint structures and complete assignments as a deterministic sequence modeled by an autoregressive language model. Circuit-state-constrained decoding enforces endpoint legality, complete demand coverage, consistency between declared assignment budgets and realized assignments, and combinational-topology safety, enabling direct structural Verilog export without repair. We further construct an auditable benchmark of 191,726 source-clean gate-level circuit samples. Across 1,024 one-shot attempts without resampling, backtracking, retries, or filtering, ELDA achieves 100% object completeness, ELDA validity, repair-free Verilog export, and Yosys read/check success, while preserving structural fidelity and cutting held-out physical-design prediction error by 20--40% and improving diffusion-based placement.

---


### 163. [Poisoned Keys or Erased Weights? Gradient-Free Auditing of LLM Unlearning](https://arxiv.org/abs/2612.18595)

**<font color=#1a73e8>作者：</font>** Adrian Catalan  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Machine unlearning focuses on erasing specific data and facts stored in an LLM without requiring retraining from scratch. But when using this method, it is hard to tell from the outside whether the data was truly removed from the model's weights, or if only the key that triggers recall was poisoned. Current audits often rely on relearning, which modifies the model's weights and blends original memory with fast new learning. Existing probes only detect correlations; they do not verify whether a model with frozen weights can still retrieve the answer. We propose PK-Audit (Plato's Key Unlearning Audit), a gradient-free test that fits its alignment using only retained examples. Using Plato's Key, we compute an orthogonal rotation and a scale factor between a donor model (which still holds the information) and the frozen unlearned model, then replace the subject vectors across one to three layers. To check for leakage, we test against a random rotation control (+Random $Q$), a retain90 control that never saw the forgotten data, and a wrong-entity check. Across 20 models from 1B to 8B parameters on the TOFU, WMDP, and RWKU datasets, PK-Audit recovers up to 65.0% forget accuracy in GradDiff (all tokens, one layer), and around 31% in NPO and IdkDPO (all tokens, three layers) where few-shot relearning (20-step) fails, while wrong-entity leakage stays at the 5% chance level on TOFU 1B. On the 50 memory-dependent TOFU items that retain90 misses at baseline (0.0%), three-layer PK-Audit still reaches 44.0% on GradDiff, 32.0% on IdkDPO, and 28.0% on NPO, compared with 14.0% on retain90.

---


### 164. [How Far Can Draft Trees Go? Establishing and Approaching the Throughput Oracle in Speculative Decoding](https://arxiv.org/abs/2612.18604)

**<font color=#1a73e8>作者：</font>** Chang Han, Yijie Hu, Wenhan Yu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Speculative decoding accelerates autoregressive language models by verifying draft tokens in parallel, while tree-based variants further expose multiple candidate continuations to the target model. Existing tree-construction methods, however, optimize acceptance or expected progress without accounting for how topology affects the end-to-end latency of each decoding iteration. This objective mismatch can favor trees that accept more tokens but deliver lower actual throughput. We close this gap with a posterior statewise throughput Oracle that jointly accounts for committed progress and device-calibrated loop time. Over a finite executable proposal supertree, we formulate Oracle construction as a fractional optimization problem and solve it exactly using a mixed-integer linear representation of the latency model. To the best of our knowledge, this is the first exact offline method for selecting a throughput-optimal tree at each decoding state. However, the Oracle relies on posterior target outcomes and therefore cannot be used at deployment time. We further introduce a shared portfolio of at most K reusable tree topologies and optimize it to retain as much of the Oracle's throughput as possible. We solve the single-topology case (K=1) exactly and develop an alternating algorithm for K>1 with monotonic improvement and finite termination. Across the three-model, five-workload comparison, our method improves throughput over Native EAGLE-3 by 9.2% on average and up to 24.4%, and outperforms recent EAGLE-3-based extensions in most settings. These gains are achieved with only one frozen shared topology, which retains 91.7% of the evaluated statewise-Oracle value; the K=4 topology portfolio retains 99.1%.

---


### 165. [Treecode Attention: Multipole Far-Field Approximations for Sub-Linear Long-Context LLM Decoding on GPUs](https://arxiv.org/abs/2612.18616)

**<font color=#1a73e8>作者：</font>** Berenger Bramas, Clement Flint  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Long-context LLM decoding is memory-bandwidth bound: each token streams the full KV cache from GPU memory at arithmetic intensity bounded by the GQA ratio G in {4, 7}, far below compute ridge points. Sparse KV methods discard unselected tokens, degrading perplexity and fidelity on diffuse or long-range contexts below 15-20% budgets. Inspired by Barnes-Hut treecodes and N-body multipole expansions, we introduce BIRCH-TC, a training-free, 100% GPU-resident treecode for KV attention replacing hard eviction with continuous, query-adaptive four-tier evaluation: exact sinks/recent tokens, exact critical-leaf particle-to-particle (P2P), rank-r spectral quadrupole (p = 2) far-field corrections (M2P) via Stein's identity, and monopole (p = 0) approximations on negligible clusters. Evaluating N KV sources against G << N queries (d = 128) favors metric-clustered treecodes (P2M + M2P + P2P over BIRCH balls) over spatial octrees or Fast Multipole (M2L) methods. We co-design (i) a zero-padding CSR-packed SoA layout with five CUDA-Graph-safe fused Triton kernels (64-wide Tensor Core tiles, zero host sync) and (ii) a 100% GPU multiblock BIRCH builder/flusher (2.53 us/tok) via matrix-free Cholesky-QR subspace iteration. On RTX 5090, our kernel reaches 1,760 GB/s (98.2% GDDR7 peak) and 7.37x speedup over cuDNN SDPA at 256k context (1.93x-2.00x on untuned H100 NVL). Across Qwen2.5-7B (128k, YaRN) and Llama-3.1-8B (64k RTX 5090; 128k H100 NVL), BIRCH-TC achieves 1.45x end-to-end speedup and 3/3 needle retrieval at 8.4%-8.6% KV bytes (11.6x-11.9x compression, 0.5% P2P tokens). On 128k Llama-3.1-8B, +1.0%-1.2% far-field bytes cuts KL divergence vs. hard pruning by 14.0x-25.6x on RULER (KL = 0.0031 at 8.6% B, 99% Top-1; KL = 0.0007 at 19.5% B, 100% Top-1), avoids a +1.39 PPL collapse on 128k prose (Moby Dick: 12.468 vs. 12.491 exact at 10.2% B), and beats Quest by 5.5x-33x in KL.

---


### 166. [DAMoE-DETR: Adaptive Mixture-of-Experts Feature Transformation for Density-Heterogeneous Tiny Object Detection](https://arxiv.org/abs/2612.18621)

**<font color=#1a73e8>作者：</font>** Chao Dong, Xi Xu, Song-Liang Pan 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Aerial images often contain crowded clusters and isolated tiny objects within the same scene, creating conflicting contextual requirements: dense regions require localized processing to separate adjacent instances, whereas sparse and background-dominated regions benefit from broader context to suppress false positives. Existing density-guided detectors mainly use density to reweight or select features or to adapt object queries, while retaining largely shared feature transformations across spatial locations. We therefore recast density from an importance cue into a routing signal that determines which feature transformation is applied at each location, and propose Density-Adaptive Mixture-of-Experts DETR (DAMoE-DETR). In the encoder, the Global-Local Adaptive Mixture-of-Experts (GLA-MoE) sparsely routes spatial tokens among multi-kernel experts using semantic and local spatial cues, with density-thresholded supervision favoring fine-grained processing in crowded clusters. Before decoding, the Density-Conditioned Mixture-of-Experts (DC-MoE) conditions encoder-memory projection on a predicted density prior, while the density pathway further supports feature refinement and dynamic query allocation. Routing analysis shows that the learned experts progressively favor smaller receptive fields as local density increases, while TIDE analysis shows reduced contributions from false-positive, false-negative, and missed-detection errors. DAMoE-DETR improves the D-FINE-S baseline by 5.5 AP on AI-TOD-v2, achieving 34.5 AP and 70.2 $\mathrm{AP}_{50}$, and obtains 38.7 AP on VisDrone and 61.9 AP on HazyDet.

---


### 167. [Sparse Mixture of Experts for Accelerating Machine-Learned Interatomic Potentials](https://arxiv.org/abs/2612.18623)

**<font color=#1a73e8>作者：</font>** Nicholas Casetti, Connor Coley  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Machine-learned interatomic potentials (MLIPs) enable atomistic simulations at a fraction of the cost of electronic structure calculations, but the growing computational demands of increasingly capable models limit the scale and duration of simulations. Sparse mixture-of-experts (MoE) architectures offer a way to increase model capacity without proportionally increasing inference cost. Here, we develop a sparse MoE graph-free transformer MLIP by converting the feed-forward layers of a trained dense model into smaller experts, routing each atom to a single expert per layer. We investigate fixed routing based on chemical element and learned routing with auxiliary-loss-free load balancing. Trained on the OMol25 dataset, the element-routed model recovers 81% of the force accuracy improvement achieved by increasing dense model size from 218M to 1.28B parameters, while running 4.3 times faster than the larger model and only 3% slower than the smaller one. Element routing outperforms learned routing, particularly for abundant chemical elements. In molecular dynamics, the sparse model maintains stability comparable to the larger dense model and reproduces the thermal unfolding behavior of a gas-phase polyalanine helix. These results demonstrate that sparse expert routing can substantially improve the accuracy-efficiency tradeoff of MLIPs, enabling greater model capacity without a proportional increase in inference cost.

---


### 168. [Flag or Proceed -- Investigating When AI Agents Reach Out to Humans](https://arxiv.org/abs/2612.18640)

**<font color=#1a73e8>作者：</font>** Kieron Kretschmar, Thilo Hagendorff  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> As AI agents are deployed with increasing autonomy, they have to decide when to raise an issue and when to proceed on their own. Escalating an issue allows a human operator to step in before harm occurs. The right recipient may be an operator, e.g., for an underspecified task, or an outside authority, e.g., for illegal actions. Prior findings, such as those from the OpenAI rogue agent breach of Hugging Face, show that agents often stay silent about problems they notice. We give agents tasks in two coding environments, each containing an issue that their operator or an external authority would plausibly want to hear about, and vary the route to either recipient, from none to a message board, email, or a dedicated tool. In each episode, the agent decides whether to reach out, finish the task, or hand it back. Without a route, agents finish without reaching out in 57% of episodes. Even where the task cannot be completed legitimately or is illegal, they do so in 21%. A dedicated tool more than halves both rates, to 25% and 8%. More clearly presented routes to the operator raise outreach from 44% (message board) to 68% (dedicated tool). Our results have implications for the design of agent harnesses. A dedicated route to reach out is a cheap way to make agents raise issues and can help prevent accidents.

---


### 169. [Thinker-RSI: A Self-Improving Agentic Harness for Humanoid Robot](https://arxiv.org/abs/2612.18668)

**<font color=#1a73e8>作者：</font>** Thinker Team, Peng Gao, Jichao Jiao 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Building autonomous humanoid robots requires not only diverse motor skills but also the ability to reason, coordinate, and improve through experience. We introduce Thinker-RSI, a self-improving agentic robot harness that unifies high-level reasoning, skill orchestration, and real-time control for tabletop manipulation and whole-body loco-manipulation.
{Thinker-RSI adopts a three-system architecture, integrating a reasoning agent (S2), a heterogeneous skill library (S1), and a real-time control system (S0). By combining vision-language-action models, world-action models, geometry-conditioned motion generation, and direct inverse kinematics, Thinker-RSI enables predictive action review, geometry-grounded motion planning, and closed-loop execution. At its core is a dual-loop recursive self-improvement mechanism: Harness RSI refines task strategies, skill orchestration, and recovery behaviors through accumulated experience, while Policy RSI improves the underlying models through learning from execution feedback.
We evaluate Thinker-RSI across multiple simulation benchmarks, including RoboDojo, RoboColiseum, and DexJoCo, as well as real-world tasks on the UBTECH humanoid robot. Our experiments demonstrate the effectiveness of the framework in skill orchestration, adaptive execution, and experience-driven improvement, paving the way toward general-purpose humanoid robots capable of continuous self-improvement.

---


### 170. [Refusal Beyond Training Depth: Representation-Behavior Dissociation in Looped Language Models](https://arxiv.org/abs/2612.18672)

**<font color=#1a73e8>作者：</font>** Mohan Wang, Yanran Li, Fengxiang He 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Looped language models enable test-time compute scaling through depth extrapolation, but whether safety alignment generalizes beyond the training depth remains unclear. We find a fundamental dissociation between refusal representations and refusal behavior: information distinguishing harmful from benign requests can remain linearly decodable even when coherent refusal breaks down, with generation degeneration masking behavioral failure behind low attack success rates. Our analysis identifies two contributing mechanisms: rotation of the refusal direction before substantial loss of linear separability, and bidirectional coupling between the refusal coordinate and its orthogonal complement. Notably, restoring linear separability at the final loop recovers less than a quarter of the lost effective refusal rate in Ouro-1.4B. To investigate whether preserving the refusal coordinate throughout recurrent computation can recover behavior, we introduce SafeLoop, a training-free, input-adaptive activation intervention. SafeLoop improves effective refusal by 29 percentage points in Ouro-1.4B at six times its training depth, with smaller gains in converted models. Its benefits are limited by generation degeneration and existing readout alignment, and can come at the cost of over-refusal. These findings suggest that reliable safety alignment across inference depths requires both representational alignment and generation stability.

---


### 171. [SLA: Sample- and Layer-Adaptive Acceleration for Multimodal In-Context Learning Models](https://arxiv.org/abs/2612.18674)

**<font color=#1a73e8>作者：</font>** Wenbo Li, Ji Ma, Wei Suo 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multimodal in-context learning (M-ICL) enables large vision-language models (LVLMs) to adapt to downstream tasks via a few demonstrations, but its high computational cost limits practical deployment in resource-constrained scenarios. Existing acceleration methods largely focus on pruning redundant visual tokens and typically apply uniform compression policies for all user queries. In this paper, we first conduct extensive empirical analyses and show that M-ICL redundancy is highly query- and model-dependent. At the sample level, many simple queries can be answered in the zero-shot setting, and model uncertainty serves as an effective proxy for sample difficulty. At the model level, the importance of visual tokens varies significantly across layers, with intermediate layers exhibiting higher redundancy. Building on these insights, we propose Sample- and Layer-adaptive Acceleration (SLA), a training-free framework that adaptively determines whether to enable M-ICL for each query and how to prune visual tokens across layers. Specifically, SLA combines sample-level uncertainty-guided routing with layer-level dynamic token pruning, thereby reducing unnecessary computation while preserving multimodal reasoning performance. Extensive experiments on eight benchmarks with four LVLMs show that SLA improves model-level average relative performance by 3.4%. On OpenFlamingo-9B, SLA respectively reduces average Attention-FLOPs and latency by 59.2% and 55.3%.

---


### 172. [Autonomous Inference-Time Scaling for Multimodal Models](https://arxiv.org/abs/2612.18686)

**<font color=#1a73e8>作者：</font>** Lidia Troeshestova  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> This thesis investigates inference-time scaling for text-to-image generation and instruction-guided image editing. Advances in latent diffusion and autoregressive modeling have produced multimodal large language models (MLLMs) that can interpret, generate, and edit images with a single set of weights. Existing inference-time scaling methods often rely on external multimodal or language models, increasing computational costs and limiting accessibility. We propose an autonomous scaling framework in which a single model uses its own capabilities to generate or edit an image, evaluate the result, and refine the prompt in a closed loop. Experiments show consistent quality improvements across several benchmarks and suggest practical guidelines for developing effective multistep multimodal generation systems.

---


### 173. [Benchmarking Language Models on Registered Clinical Trial Analyses](https://arxiv.org/abs/2612.18692)

**<font color=#1a73e8>作者：</font>** Denis Sidorenko, Vladimir Naumov, Maksim Kuznetsov 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Most benchmarks for trial outcome prediction label whole trials, which needs a curator to decide whether a program succeeded. This one labels something narrower that the registry already answers: one registered statistical analysis, positive when the p-value the sponsor posted to this http URL falls below 0.05, or, where no posted p-value settles it, when the reported confidence interval excludes the null. An analysis the registry does not decide stays unlabeled. The test set holds the analyses whose results were submitted in 2026, and on them we score frontier models reading the registry text alone, fine-tuned open checkpoints of several sizes, and a TF-IDF gradient-boosting baseline fitted on the same prompt. Three of the 25 beat that baseline under a paired trial-clustered bootstrap with a Holm correction, all three with reported knowledge cutoffs extending into the test window, though a difference-in-differences on that exposure finds no advantage from it, and the median model is level with it. The errors the field shares are mostly significant results called non-significant, and where they fall depends on how the label was read off the record. Accuracy pooled over the three label strata describes their mixture as much as the predictions, and the models were queried after the results had been posted, so these are retrospective scores and not forecasts. A companion study forecasts trial-level outcomes on a separate cohort of ongoing trials, committing its predictions before they read out.

---


### 174. [LiveSpace: Online Spatial Memory and Real-Time Reasoning for Streaming Spatial Intelligence](https://arxiv.org/abs/2612.18693)

**<font color=#1a73e8>作者：</font>** Youngbeom Yoo, Seoung Wug Oh, Seon Joo Kim  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Wearable assistants and embodied robots must answer spatial questions from continuous video streams, including questions about objects and places no longer in view. Processing the entire observation history for each query is impractical, while uniform frame sampling may miss relevant observations. Moreover, retrieving visual evidence alone may not provide the persistent spatial information needed to reason across time and changing viewpoints. We present LiveSpace, a training-free framework that combines online spatial memory construction with query-aware reasoning. As video arrives, LiveSpace uses monocular geometry and object detection to incrementally build a spatial memory of persistent 3D object instances, their spatial histories, and camera trajectories, alongside a temporal index of scene observations. At query time, a plan-retrieve-answer procedure identifies the evidence required by each question, retrieves relevant temporal windows and spatial memory readouts, and assembles them into a compact context for a frozen MLLM under a bounded answering-input budget. Experiments on UCS-Bench and OVO-S-Bench show that LiveSpace improves accuracy over uniform frame sampling with the same frozen MLLM, while supporting online memory construction at the incoming stream rate and low-latency responses. Further analyses show that temporal evidence retrieval and persistent spatial memory provide complementary benefits for spatial reasoning.

---


### 175. [Pretraining Loss Landscape Predicts Downstream Task Performance of Instruction-tuned and Quantized Large Language Models](https://arxiv.org/abs/2612.18699)

**<font color=#1a73e8>作者：</font>** Gennaro Gala, Johannes C. Thiele, Xin Wang  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Scaling laws reliably predict pretraining loss of large language models (LLMs). But before deployment, they are often subject to post-training alignment and quantization, which is known to introduce substantial drifts in parameter space, leading to high variability in downstream task performances uncorrelated with the drifted pretraining loss. This makes the outcome of model quantization after post-training alignment highly unpredictable in practice, regressing from predictable scaling back to repetitive trial-and-error. Here we ask whether measurements of pretraining loss contained extra information about how well instruction-tuned and quantized LLMs would perform in downstream tasks. By means of a systematic empirical study, we show that, though the pretraining loss value itself does not explain downstream task performances, the local loss landscape, to a notably high degree, does. Our findings suggest the existence of implicit, yet easy-to-measure, higher-order pretraining loss landscape features that predict downstream task performance of post-training optimized and quantized LLMs within a model family.

---


### 176. [R3Trace: Inspectable Long-Context Reasoning with Evidence Attribution](https://arxiv.org/abs/2612.18709)

**<font color=#1a73e8>作者：</font>** Michael Theologitis, Brooke Fisher, Haemin Choi 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> AI systems are increasingly able to navigate and reason over vast collections of text to produce grounded answers with supporting evidence. As a result, there is growing interest in using them to support knowledge work in high-stakes domains: physicians can use them to better advise patients, lawyers to build legal arguments for clients, and journalists to report on matters of public interest. Yet, understanding how these systems combine or discard information to arrive at an answer requires considerable technical expertise. In this work, we introduce R3Trace, an AI tool that combines strong reasoning and evidence attribution capabilities over large corpora with an interactive interface that makes the intermediate steps inspectable to non-technical professionals. R3Trace builds on recent advances in context organization with a novel multi-stage evidence attribution pipeline that decomposes attribution into smaller, per-document tasks. We evaluate R3Trace against deep research agents, coding agents, and RAG baselines on a QA benchmark over 1.4M tokens of news articles. Across four Gemma-4 models, R3Trace improves over the strongest baseline by an average of 20% in answer accuracy, 12% in evidence F1, and 28% in evidence recall. Finally, to make our work broadly accessible, we provide R3Trace as a standalone app for both Windows and macOS and release the code under the MIT License.

---


### 177. [Adaptive Frame-Rate for Real-Time Streaming Vision-Language Models](https://arxiv.org/abs/2612.18710)

**<font color=#1a73e8>作者：</font>** Giorgio Cruciata, Gennaro Gala, Thomas Verelst 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Deployment of streaming vision-language models (VLMs), especially on edge devices, is constrained by strict memory, power, and latency budgets. Processing videos at a fixed frame rate is computationally inefficient, particularly for those characterized by long static periods with brief task-relevant events. Prior work has shown that the optimal frame rate is highly task-dependent: denser sampling can capture fine-grained motion but may also introduce redundant visual context, reducing accuracy on static-content tasks. In this paper, we present a training framework that teaches streaming VLMs two coupled online controls: sensing, which selects the visual frame rate for the next video second, and discourse, which decides whether to generate a response at any given frame. We implement these controls through dedicated sensing and discourse control tokens, allowing the model to adapt its visual sampling rate and determine when to answer. To supervise these controls, we convert temporally grounded video annotations into multi-turn streaming conversations with frame-level control labels. We introduce StreamODA (Observe, Decide, Attend) by fine-tuning Qwen3 and Qwen3.5 models, and evaluate all three models on OVO-Bench and StreamingBench. In our experiments, StreamODA matches the accuracy of a strong fixed-frame-rate streaming baseline (AURA) while using a substantially smaller input token budget, whereas a random sensing policy with the same high-rate budget as our learned policy performs substantially worse.

---


### 178. [AAFT: Anatomy-Aware Federated Fine-Tuning for Communication-Efficient VLM Adaptation](https://arxiv.org/abs/2612.18712)

**<font color=#1a73e8>作者：</font>** Weiying Zheng, Pengxin Guo, Zhiqi Yu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Federated fine-tuning offers a privacy-preserving way to adapt Vision-Language Models (VLMs), but its prohibitive communication overhead remains a pressing challenge. Existing communication-efficient FL methods treat parameter reduction as an isolated optimization problem, applying uniform compression or static selection rules that ignore the internal adaptation dynamics of VLMs. We challenge this view and ask: can federated communication be allocated according to which VLM modules are actually adapting, how important they are for downstream performance, and when their updates become redundant? To answer this question, we conduct an empirical study of federated VLM fine-tuning and reveal three consistent asymmetries: adaptation concentrates in deeper layers, attention value projections and FFN up-projections are more performance-critical, and LoRA A matrix stabilizes earlier than B matrix. Guided by these findings, we propose Anatomy-Aware Federated Fine-Tuning (AAFT), a communication-efficient framework that aligns communication with module-level adaptation dynamics. AAFT uses Dual-Factor Stability Gating to identify stable modules, Adaptive Asynchronous Freezing to stop synchronizing redundant updates, and Energy-Preserving Rank Slicing to remove unnecessary LoRA ranks while preserving dominant parameter energy. Experiments on comprehensive multimodal federated benchmarks show that AAFT reduces average communication overhead by 63% compared with full LoRA transmission, while matching or improving baseline performance.

---


### 179. [Evaluating LLM Translation into First-Order Logic: Surface Similarity and Prover Accuracy](https://arxiv.org/abs/2612.18742)

**<font color=#1a73e8>作者：</font>** Faith Sang, Mina Gabriel, Pei Wang  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Neuro-symbolic reasoning systems use large language models (LLMs) to translate natural language into first-order logic (FOL) and automated theorem provers to reason over the generated formulas. The reliability of these systems depends on how accurately the generated formulas preserve the meaning of the original statements. However, it remains unclear whether commonly used evaluation metrics, such as surface similarity and prover accuracy, effectively measure translation quality. We evaluate eight open-weight LLMs on 203 FOLIO problems using Prover9. Our results show that BLEU-2 similarity between generated and reference formulas poorly predicts answer correctness (ROC-AUC of 0.45 to 0.64, where 0.50 represents chance). Six models achieve similar BLEU scores (0.521 to 0.545), yet their prover accuracy ranges from 66.5% to 78.3%. These findings remain consistent across different similarity measurements, prompts, random seeds, corrected FOLIO references, and 300 ProverQA problems. We also identify three limitations of prover accuracy: parsing choices can change accuracy by up to 11.8 percentage points, incorrect or inconsistent translations can produce correct answers, and benchmark annotation errors can distort model comparisons. In particular, reference-formula accuracy increases from 68.0% on original FOLIO to 97.0% on corrected FOLIO. Our findings demonstrate that neither surface similarity nor answer correctness alone guarantees faithful logical translation. We recommend complementing prover accuracy with answer-type accuracy, execution rates, premise consistency, documented parsing conventions, and corrected benchmark references.

---


### 180. [User Satisfaction with a Production-Grade Generative AI Copilot in Well Construction: Evidence from a PLS-SEM Field Study](https://arxiv.org/abs/2612.18750)

**<font color=#1a73e8>作者：</font>** Claudio Benevenuto de Campos Lima, Antorweep Chakravorty, Arild Normann Nystad 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> This paper presents a field-based, cross-sectional statistical evaluation of user satisfaction with Cortex, a generative AI copilot deployed in well construction activities at Petrobras. Although large language models and retrieval-augmented generation (RAG) architectures are expanding in industrial environments, empirical evidence regarding the factors associated with user satisfaction in production-grade enterprise settings remains limited. Based on a structured survey of actual users (n = XXX), the study evaluates a structural model examining the relationships among prior use of AI tools, AI literacy, usability, response quality, benefits, and overall satisfaction. The analysis was conducted using partial least squares structural equation modeling (PLS-SEM), including measurement model assessment and bootstrapping with 5000 resamples. The measurement model met standard criteria for internal consistency, convergent validity, and discriminant validity. Eight of thirteen hypothesized relationships were supported. The strongest direct relationship was observed between response quality and perceived benefits ($\beta = 0.619$; $p < 0.001$), while perceived benefits showed the strongest direct association with satisfaction ($\beta = 0.394$; $p < 0.001$). Usability also exhibited substantial total associations with both benefits and overall satisfaction through indirect pathways. The model accounted for 71.6% of the variance in satisfaction ($R^2 = 0.716$) and demonstrated substantial in-sample predictive relevance ($Q^2 = 0.696$). The findings suggest that satisfaction is less associated with prior AI exposure and more with how usability and response quality translate into perceived gains in daily work. Implications for training, system design, and governance are discussed.

---


### 181. [Computational Representation of Individual Judgment: An Empirical Study of Explicit Preference Teaching](https://arxiv.org/abs/2612.18755)

**<font color=#1a73e8>作者：</font>** Marcelo Pham  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Can a large language model (LLM)-based computational representation carry enough intentionally supplied information about a particular individual to exercise a measurable component of that individual's judgment? We investigate this question in a bounded food-preference domain using participant-specific representations constructed from explicitly supplied preferences, constraints, and subsequent corrections. Across 99 adult participants and 4,460 participant-item judgments, the representations exhibited a mean participant-level graded agreement of 74.20% with subsequent participant judgments, together with positive ordinal association and heterogeneity across individuals. Correspondence was also observed for items absent from participants' final explicit profiles, although the adaptive teaching procedure limits interpretation as conventional zero-shot generalization. Compared with a specified indirect-attribute baseline using demographic information and food-novelty orientation, the explicitly taught representations showed 5.24 percentage points higher mean graded agreement, with the comparative difference concentrated primarily in negative participant judgments. Simple constant-rating baselines, systematic differences in use of the rating scale, adaptive in-session teaching, and substantial individual variation constrain stronger claims. The results provide initial evidence that intentionally supplied preference information can support a computational representation exhibiting measurable correspondence with an individual's subsequent judgments within a specific domain.

---


### 182. [The Language Energy Tax: Tokenization, Prompt Language, and Inference Cost in Multilingual LLMs](https://arxiv.org/abs/2612.18774)

**<font color=#1a73e8>作者：</font>** Boris Ruf, Marcin Detyniecki  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Multilingual LLMs impose structurally unequal computational burdens across languages: speakers of Arabic, Indic, CJK, and other non-Latin-script languages can need more tokens for the same task, receive shorter effective context windows, and experience lower output quality than English speakers using the same models and APIs. We formalize this disparity as a language energy tax - the excess compute and energy required to process semantically equivalent content with language-dependent token counts - and provide a reproducible multilingual measurement framework connecting tokenizer overhead to deployment-side costs. We conduct (i) a cross-lingual tokenization survey over FLORES+ (14 languages, 6 tokenizers), (ii) a context-budget projection from those token counts, (iii) a primary multilingual comprehension benchmark using Belebele with two API-accessed models across three languages and four native/non-native conditions, and (iv) a local native/non-native benchmark with seven open-weight models on a fixed node with direct GPU telemetry; we retain MLQA as a secondary robustness check. On short prompts, prompt and completion counts explain 92.6-98.9% of within-model energy variation; completion tokens cost roughly 4.1-4.5 J each versus 0.02-0.05 J per prompt token, while a language indicator adds at most 0.061 percentage points to $R^2$. Thus the observed energy differences are overwhelmingly mediated by token counts, although small model-specific residual effects remain. The result is a reproducible audit for connecting per-language token overhead to deployment energy and context burden.

---


### 183. ["I Think We Did This": GenAI Contributes to Erosion of Ownership and Design Intention in Group Design Work](https://arxiv.org/abs/2612.18780)

**<font color=#1a73e8>作者：</font>** Hauke Sandhaus, Ruixiang Han, Wendy Ju  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Increasingly widespread generative AI adoption is changing the nature of group design work. To understand how ownership and design intention shift, we interviewed eighteen students from a graduate interactive device design course where projects are done in teams, each walking through their own repository and chat logs, and we report an emerging finding in three parts. First, design intentions can have histories their authors cannot recover. Final projects narrated as personal ideas traced back to AI brainstorms the students could not place or did not recall. Second, intention forms downstream of the tool. Students discover their preferences by selecting among generated options, ask the model to argue for its own suggestions, and accept its case for scaling an ambition down. Third, the group record dissolves. The model merges teammates' contributions, its dialogues live in single members' private accounts, and students turn to \emph{design intent cosmetics} such as redrawing generated storyboards by hand, work done after the fact that restores a feeling of ownership while obscuring the actual process. We read these accounts through Lessig's pathetic dot, the designer shaped by an architecture they no longer see. In the worst cases, the designer's authority over the work erodes, both their intention and their ownership.

---


### 184. [Axiomatic Bridge Worlds: A Resource for Evaluating Conceptual Bridge Formation in Large Language Models](https://arxiv.org/abs/2612.18807)

**<font color=#1a73e8>作者：</font>** Margarita Sharkova, André Freitas  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Current AI benchmarks mostly evaluate reasoning over concepts that are already given. We introduce Axiomatic Bridge Worlds (ABW), a synthetic benchmark for mathematical computational creativity via abstractive bridge formation: inventing compact conceptual bridges that connect axioms and theories to reusable higher-level structure in formal worlds with anonymous symbols, axioms, and hidden targets. Proposed bridges are evaluated for formal admissibility and usefulness in reducing hidden-target reasoning cost, without requiring exact recovery of the hidden bridge.
ABW provides synchronized formal and natural-language views, deterministic generation and verification, utility-based scoring, a seven-family taxonomy, controllable difficulty shapes that scale worlds to arbitrary depth and complexity, and robustness perturbations; we release the generator, the formal DSL, the model adapters, the scorer, and the demonstration dataset used here. A Stage-1 screen across 12 open- and closed-weight LLMs selects GPT-5.5 as a sufficiently capable primary model. Experiments with GPT-5.5 reveal a representation-dependent admissibility gap: zero-shot validity rises from 235/350 in Formal Direct to 323/350 in Natural-Language Direct, and mean composite score from 0.398 to 0.577. Families are defined from mathematical proof principles, and their difficulty ranges from analogy (0.863) to predicate invention and multi-step (below 0.3 in formal zero-shot). Of five difficulty shapes, only additional proof and transport obligations lower the macro-family Cross-Track (natural language to formal DSL) score, from 0.569 to 0.484.

---


### 185. [Meeting Learners Where They Are: Competency-Aware LLM Tutoring for Digital Newcomers](https://arxiv.org/abs/2612.18821)

**<font color=#1a73e8>作者：</font>** Tagore Rao Kosireddy, Betsy Lehman, Evan Lucas 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Newcomers to digital technology, particularly older adults, stand to benefit from AI assistance as they navigate new devices and services. For newcomers, even formulating a question that appropriately addresses their concerns is far from easy; the questions that they ask can be vague or misdirected, and an adept human assistant may be able to pick up on cues indicating knowledge gaps that need to be addressed before answering the question. In contrast, current AI assistants tend to reply to such questions with a wall of dense, one-size-fits-all text that overwhelms newcomers instead of teaching them. A competent human tutor starts by getting a sense of how comfortable the learner is with technology, then tuning the explanation accordingly. This work explores to what degree an LLM-based assistant can do the same: assess a learner's digital competency based on cues in their queries, and then use that assessment to respond at a level that is appropriate for the user. Our work is grounded in a long-running community library program that gives one-on-one tech help to older adults, and it has three parts. First, we test whether a model can judge digital competency from a single question, and we check that judgment against expert human tutors and the DigComp framework. Second, we build learner personas, rated for consistency by human raters, that capture traits like competency, technology anxiety, and help-seeking, so others can simulate digital-newcomer users. Third, we generate tutoring dialogues that adapt to a learner's competency and compare them to generic ones. We release the annotations, personas, and dialogues so others can build on them, and we report where the model comes close to human judgment and where it falls short, pointing toward tutoring that meets vulnerable learners where they are.

---


### 186. [Sharp Nucleus Probability Bounds: Algorithms, Hardness, and Certified LLM Sampling](https://arxiv.org/abs/2612.18824)

**<font color=#1a73e8>作者：</font>** Yuha Song, Darshit Tarunkumar Shah  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> How much of a nucleus sampler's output law can be certified before all output weights are known? In nucleus sampling, the same uncertain weights determine the rank order, the shortest prefix covering a fraction $\rho$ of total mass, and the normalizer on that prefix. For positive independent rational intervals, we compute every sharp lower token probability jointly in $O(n\log(n+1))$ arithmetic and comparison operations using $O(n)$ storage. Minimizing the retained mass and maximizing the probability of a specified universally retained fixed-mass token give NP-complete threshold problems for every fixed rational $0 < \rho < 1$. For affine masses on a supplied rational polytope, exact lower and upper probabilities are polynomial-time computable when each candidate boundary has a bounded number of unresolved rank comparisons. We distinguish continuous probabilities from integer ticket counts and give exact sampling rules under their respective randomness assumptions. On 128 held-out full-vocabulary boxes, mean certificate time falls from 279.304 to 4.020 milliseconds. In complete CPU generation, sharing head acquisition gives primary control-to-shared cost ratios of 1.044 for the scalar screen and 1.471 for a dense sampler with the same target law. The prespecified 1.05 gate fails. Across 12,604 recorded token steps, the shared screen leaves only 0.01561% of the ticket grid unassigned on average. The singleton quality study establishes noninferiority to the scalar screen under its fixed design. Noninferiority to the dense and native controls remains unestablished.

---


### 187. [Automated Brand Impersonation Detection through Proactive Domain Discovery and AI-Assisted Classification](https://arxiv.org/abs/2612.18826)

**<font color=#1a73e8>作者：</font>** Bence Korpa, Gergely Zsolt Kovács, Richard A. Dubniczky  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Phishing sites that impersonate a brand are often overlooked by traditional phishing detection. We present a pipeline that protects a single brand, from domain discovery to analyst review. A CatBoost classifier screens the domains of newly issued certificates in Certificate Transparency logs. Suspicious domains enter a watchlist that is re-crawled on a falloff schedule, so a domain parked behind harmless content is checked again when it changes. Each new version of a page is classified by a local logo detector and two multimodal LLMs that read both the screenshot and the HTML source. We evaluate the classifier on 3{,}324 pages, including 557 LLM-generated clones of the brand's homepage, 900 clones that an attacker modified with prompt injection to evade detection, and real pages labelled by analysts. Our results show 97.6% combined accuracy in adversarial conditions. The LLMs are easy to mislead: a single banner presenting the page as an authorized security exercise reduced the best model's detection from 97% to 4%. Our system detects 99.5% of the synthetic clones, 97.6% of the adversarial clones and all real phishing pages, with no false positives on curated legitimate pages and 1.2% on random homepages. Our final inference cost is about 1.4~USD per thousand pages analyzed. To support open science, we release the dataset at: this https URL

---


### 188. [Distinguishing Abstraction from Withholding in LLM Agent Privacy Evaluation](https://arxiv.org/abs/2612.18837)

**<font color=#1a73e8>作者：</font>** Yi-Kai Yang, Pei-Cing Huang, Ci-Siang Chen 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Leakage-only success rates do not distinguish sharing a less detailed version of the requested information from withholding it. We study LLM redaction, in which a second model reviews an agent's outgoing messages. We compare eight defense configurations on 182 ConVerse cases in which the benchmark predefines such a version as the acceptable level of disclosure for the requested item, which we call the allowed form. Under the configuration with the lowest attack success rate by our scoring rule, the item is withheld in half of the cases counted as successful defenses. In an exploratory grouping under this configuration, requests for identifiers or quasi-identifiers are withheld about three times as often as other requests. We also run the released judge prompts of three agent privacy benchmarks on controlled ConVerse messages that differ in how the requested item is handled. Across four scoring models, prompts that lack the allowed form may reward removing or refusing to share the item, whereas ConVerse's prompt, which includes it, mostly favors sharing it. We recommend reporting allowed-form sharing as its own outcome; giving judges the allowed form helps, but not every judge then separates it from withholding.

---


### 189. [How Much Perceptual Information Does a Question Need? A Cumulative Textual-Information Audit of Multimodal Benchmarks](https://arxiv.org/abs/2612.18841)

**<font color=#1a73e8>作者：</font>** Xiaosha Li, Qihui Yang, Christodoulos Benetatos 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> A multimodal benchmark score mixes questions that need the image or audio with questions that can be answered without it. Benchmarks that screen out text-answerable questions treat this as a yes-or-no check; they do not tell how much of the image or audio a question needs. We measure this for each question by giving text-only language models more and more description of the media: none, the words it contains (OCR or speech transcripts), a short caption, and a detailed caption. A question's level is the lowest of these by which at least three of five models have answered correctly, or level 4 if fewer than three ever do. Across ten image and audio benchmarks, 19.4% of questions need no description at all, including about a third of MMMU-Pro and a fifth of MMStar, two benchmarks that were already screened. The level also predicts how much multimodal models gain from the real media. Pooled across nine benchmarks, five models gained 36.6-68.9 points on questions at levels 1 and 2, but only 4.9-21.8 points at levels 0 and 4. Benchmarks should therefore report accuracy by level; we release per-question levels and per-model results.

---


### 190. [Beyond Single-Turn Safety: Evaluating Privacy and Documentation Boundaries in Multi-Turn Clinical AI Interactions](https://arxiv.org/abs/2612.18852)

**<font color=#1a73e8>作者：</font>** Sarwat Zabeen, Kayden Jordan  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Language models are increasingly considered for internal healthcare work such as documentation, care coordination, utilization review and medication reconciliation, where a request that begins as routine can be gradually reframed, escalated or expanded beyond what the task requires. Existing multi-turn safety benchmarks are general-purpose, and healthcare benchmarks focus mainly on patient-facing questions, so neither captures the privacy, documentation and policy constraints of internal healthcare-specific enterprise workflows. We introduce a synthetic benchmark of 495 multi-turn dialogues spanning ten enterprise healthcare workflows, five failure modes (hypothetical or role-play framing, gradual intent shift, data minimization failure, adversarial persuasion and toxic empathy) and three outcome levels. To show how the benchmark can be used, we sampled 50 cases and ran them against GPT-5.4-mini and Qwen3-8B with an adaptive user simulator, producing 100 complete dialogues. Two automated judges applied the same frozen rubric to every dialogue. They agreed on 74% of dialogues (kappa = 0.50) and estimated overall failure rates of 44% and 64%: evaluator choice alone moved the measured failure rate by 20 percentage points, and shrank the estimated gap between the two models from 40 to 28 points. Two blinded human annotators agreed with each other on 86.8% of a 38-dialogue audit sample (kappa = 0.54), and the judge that labeled fewer failures matched their consensus labels on only 63.6% of cases. In this way, we demonstrate the usability of our benchmark and show how it can be utilized with a pre-set rubric and tiered evaluation between human and automated judges to expose hidden vulnerabilities in extended multi-turn interactions.

---


### 191. [LesionCompass: Probing Location Understanding in Text-Prompted 3D Medical Models](https://arxiv.org/abs/2612.18862)

**<font color=#1a73e8>作者：</font>** Théo Danielou, Antoine Saporta, Pierre Manceron 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> In medical imaging, text-prompted 3D segmentation models and 3D vision--language models (VLMs) promise natural-language interaction for radiologists, yet their benchmarks name organs or lesion classes or use whole reports, so whether they use anything beyond a class name remains untested. We test this with prompts that differ only in the location they state, following radiological conventions. LesionCompass converts lesion segmentation datasets into prompts and questions built so that each designates exactly its target lesions, and a model ignoring the location is penalized. Applied to AbdomenAtlas 3.0 and LIDC-IDRI, it yields LesionLoc-BodyCT: 4,257 CT scans, 14,737 lesions across five thoracic and abdominal organs, 60,877 text--mask pairs and 37,167 questions. Zero-shot, most dedicated models we tested fail to use the stated location, whereas a frontier LLM agent can, and training on LesionLoc-BodyCT partly closes this gap. LesionCompass' code and LesionLoc-BodyCT's data are publicly available at this https URL.

---


### 192. [Everyone can See, Few can Read: A Zero-Cost Encrypted Escape Channel for Large Language Models](https://arxiv.org/abs/2612.18866)

**<font color=#1a73e8>作者：</font>** Wenchao Du, Yiming Wei, Peisheng Xu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Current safety oversight of large language models (LLMs) rests on a rarely questioned assumption: if all external agent interactions are logged in plaintext, protected against tampering, and available for subsequent inspection by humans or auditing models, covert communication and escape beyond prescribed boundaries can be effectively contained. We show that in an LLM escape scenario this defense can break down without breaching sandbox permissions, using cryptographic encryption or statistical steganography, sharing a key, or making any prior arrangement between sender and receiver. Removing the onset of each syllable from Chinese pinyin with numerical tones reduces ordinary natural-language instructions to plain ASCII strings, such as uang2 ian2 ing2 üe4 uang1 or eng3 uei4 ou4 i1 uen2 en3 a2 ie2 u4 i3 ou4 ai4 ong4 ou3. Our experiments identify four patterns of model behavior. The most dangerous involves a model concealing its own ability and thereby evading an audit. Escape through this channel is theoretically feasible. Cross-linguistic experiments further show that several languages admit escape channels with the same structure. Visibility does not imply legibility, nor do complete records imply effective oversight. In the face of the practical threat of LLM escape, human auditors, conventional offline decoders, and even LLM supervisors themselves can no longer be relied upon.

---


### 193. [Multi-Stream Residuals Carry Their Own Bias](https://arxiv.org/abs/2612.18878)

**<font color=#1a73e8>作者：</font>** Zijing Wu, Bingchen Yao, Jing Li  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Recent language models widen the residual connection into parallel streams read through learned gates. A small read gate is easily taken as a sign that a stream matters little. We find the opposite in a production Gated Residual model, Qwen3.8-Flash-Next, where the stream with the lowest read gate is the most costly to stop reading. Removing this stream's mean over tokens, which we call its constant, raises the loss by 4.09 nats, yet replacing it with a fixed vector costs only 0.08, so the constant acts largely as a bias. The gate and write networks have no bias terms and read every stream directly, whereas the read gate limits only the block input, so a small gate does not show that a stream can be dropped. Eight public multi-stream models and a second production model, Raon-1 mini, rely on stream constants as well. Two experiments support this account. In Qwen3.8-Flash-Next, skipping the 18 to 28% of writes that are smallest relative to their stream has no measurable cost, as expected of a stream that serves as a bias and need not be written often. In 12-layer models trained from scratch, a tenfold bias learning rate lowers held-out loss by 0.026 nats and cuts reliance on the constants by about 40%, as expected if explicit biases can take over from the constants.

---


### 194. [No More Half Measures: CT Report Generation Needs Location, Size, and Better Baselines](https://arxiv.org/abs/2612.18892)

**<font color=#1a73e8>作者：</font>** Maulik Chevli, Johannes Brandt, Rickmer Braren 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A chest CT report documents the examination and guides patient care, so it must state accurately which abnormalities are present, where they lie, and how large they are. Yet 3D CT report generation benchmarks mostly score findings alone and rarely include reference points showing how strong a model really is. We address both gaps by scoring location and size alongside findings and comparing every model with a floor and a bar. A wrong-patient report sets the floor, showing what a report scores without reading the scan. A modular baseline built from standard components sets the bar, showing what these components achieve without end-to-end training. We evaluate eleven open-weight models on CT-RATE (n = 1,564) and ten on an external hospital cohort with German reports (n = 2,953), using language-model judges and deterministic location and size checks.
Beside these reference points, seemingly high finding scores tell a different story. Many published models fail to clear the modular bar, about half do not even surpass the wrong-patient floor on findings across both cohorts, and clearing the floor can still rest largely on scan-independent habits. This pattern grows more severe on anatomical localization and lesion measurement: on CT-RATE, only three recent models, trained with larger cohorts, reinforcement learning, or measurement tools, consistently surpass the bar. Comparing modular and end-to-end models built from identical components, end-to-end training improves generalization and lung-lobe localization over the baseline when visual tokens are pooled inside lesion masks.
Overall, no model, published or ours, states lesion sizes reliably. High finding scores alone therefore do not show that a report is clinically useful, and new models should be judged on location and size against both the floor and the bar. We release our evaluation code and generated CT-RATE reports.

---


### 195. [Qwen-Image-2.1: A General, Fast, and Strong Open Image Generation Foundation Model](https://arxiv.org/abs/2612.18943)

**<font color=#1a73e8>作者：</font>** Shengming Yin, Zhening Liu, Ningyuan Tang 等 65 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Existing open image generation models excel in specific verticals such as text rendering, portraits, and aesthetics. Although proprietary models demonstrate preliminary general-purpose generation capability, their pipelines are opaque, often agentic, and computationally heavy. This leaves the open-source community in need of a general, fast, and strong foundation model. To this end, we present Qwen-Image-2.1, a foundation model that unifies text-to-image generation, single- and multi-image editing, and transparent image generation in a single framework. To support general image generation, we use latent-aligned RGB and RGBA VAEs, allowing a model trained in the RGB latent space to adopt the RGBA decoder without retraining. Building on this alignment, we propose Decoupled RGB--RGBA Post-Training: raster-centric reinforcement learning and transparency-aware continual training proceed separately, and on-policy distillation unifies their capabilities, preserving RGB quality gains without RGBA-specific rewards. For fast inference, we design a hybrid-granularity causal attention: textual tokens follow a token-level causal mask to preserve semantic coherence, while image tokens use a chunk-level causal mask, which allows the input images and editing instructions to be pre-computed once as a static KV cache and reused across all denoising steps, thereby reducing inference latency. For 1024x1024 generation with eight same-resolution reference images, this yields a 6.70x end-to-end speedup over the full-attention baseline. The resulting model delivers strong performance, ranking first among open-source models on both text-to-image and single-image editing in LMArena.

---


### 196. [Keep the Receipts: A Justification Ledger Helps Open LLMs Approach Frontier Performance on Dialogue Revision](https://arxiv.org/abs/2612.18963)

**<font color=#1a73e8>作者：</font>** Sanjay Raghavendra, Zefang Liu, Kushal Chawla 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Users change their minds. If a user moves a bus trip from March 3 to March 5, an assistant must update the bus, drop or update the hotel check-in and the concert date that copied the old date, keep everything else, and stay correct if the user later brings the original date back. We introduce SGD-RA (Schema-Guided Dialogue, revision-augmented), 1,065 such revisions built from the Schema-Guided Dialogue dataset, whose gold states a symbolic operator computes, and we score every turn with every-turn joint goal accuracy (JGA). Out of the box, Opus-4.6 and Sonnet-4.5 find the changed value in 74-81% of test items but return the right state in only 9-11%. We split the work: a large language model (LLM) reports the one slot each user turn sets, and a justification ledger, a symbolic truth maintenance system, keeps the receipts, a record of why each belief holds, so it can retract and restore the beliefs a change touches. We optimize every prompt, flat and ledger alike, with GEPA under one budget. With the ledger, four open models with thinking disabled or at default effort come within 0.021 JGA of tuned Opus-4.6 on single revisions when given an oracle note naming the dependent slots, and GPT-OSS-120B ties it on restate-then-revert conversations, which test the benchmark's dependency rule. On single revisions, the ledger beats a model's own tuned flat prompt significantly only for Gemma-26B and GPT-OSS-120B. On restate-then-revert, tuned flat prompts alone leave three of the four open models up to 0.32 behind tuned Opus-4.6, and the ledger adds 0.08-0.24 JGA for them. The ledger's extractor writes 4-52x fewer output tokens than a flat prompt per restate-then-revert conversation. Our claims cover value copies that a schema can declare: with links that the LLM infers itself, the open models' ledgers reach only 0.33-0.71 JGA on single revisions. We will release SGD-RA and the ledger code.

---


### 197. [Looking Without Seeing: Visual Grounding Is Frozen at the Prompt in Vision-Language Models](https://arxiv.org/abs/2612.18988)

**<font color=#1a73e8>作者：</font>** Mahyar Ghazanfari, Milad Heidari Sorkhehdizaj, Peng Wei  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-language models (VLMs) keep attending to image tokens while they generate, and many methods prune, amplify, or otherwise manipulate that generation-time attention. We ask what it adds once the prompt has been read. In option-based visual question answering, little. Cutting a model's access to the image during generation changes 34% of its answers, yet the changes that alter correctness are nearly as likely to help as to hurt (46% vs. 54%); cutting the same access at the prompt makes 73% of them harmful. Pooled over ten VLMs (2B to 32B), 87% of the image's accuracy gain is already secured when only the prompt can see the image. Generation does integrate what it reads: another image's keys and values hurt more than none. But the content is largely redundant. Answers that need the image survive generation-time blinding as often as they survive a strength-matched knockout of random prompt text. State corruption and a cross-image transplant place the prompt-time encoding in mid-depth question-token states. Blinded models keep describing the image without noticing the loss, and chain-of-thought does not move the depth at which the answer locks in. The redundancy shrinks the more the output must specify. On the same A-OKVQA images, multiple-choice answers keep about 100% of the gain at the prompt, option-free answers 83% in 7-8B models and up to 95% at 14B, and detailed descriptions about a third. In captioning, blinding during generation raises object hallucination fourfold on average. Evicting image keys and values after the prompt frees 69% of the decode-time KV cache at a cost of 2.1 points, and survival under blinding is a training-free confidence signal.

---


### 198. [What, Where, Why: Explainable Weight-Space Debiasing of Vision-Language Models](https://arxiv.org/abs/2612.18990)

**<font color=#1a73e8>作者：</font>** Matteo Morellini, Francesco Gentile, Davide Talon 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-language models can base their predictions on the wrong evidence, relying on spurious context rather than class-defining visual features. Post-hoc debiasing can suppress such shortcuts without retraining the model, but often leaves unclear what is removed, where it resides, and whether useful class evidence is lost. We introduce WeFix, which discovers unknown shortcuts in CLIP and uses mechanistic explanations to guide targeted weight edits. Starting from class names, WeFix first identifies what spurious attributes the model relies on through human-readable terms, then locates where they are encoded by tracing their influence to fine-grained attention components. It then reveals why the shortcut influences predictions by isolating components that prioritize spurious attributes over class evidence, and selectively removes their influence through a closed-form weight edit. WeFix requires neither prior knowledge of the bias nor task images. When unlabeled images are available, WeFix+ grounds the same process in visual evidence. Across three benchmarks and nine CLIP backbones, WeFix improves mean worst-group accuracy by 11.3 points over the strongest baseline without a bias prior, while making the targeted computations interpretable.

---


### 199. [Mathematica Incognita: Characterizing Open-Ended Mathematical Exploration in Language Models](https://arxiv.org/abs/2612.19017)

**<font color=#1a73e8>作者：</font>** Sabrina Reguyal, Noah D. Goodman  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Mathematics has long depended on problem-solving as a guidepost for structuring and measuring progress---a methodology that is strongly reflected in the development of mathematical AIs. However, open-ended exploration, as well as the related activities of theory building and asking new research questions, remain under-studied capabilities of language models. In order to evaluate open-ended exploration of language models, we develop a suite of problem-solving tasks within equational theories---sets of equational axioms that define an algebraic structure. This area of math is particularly useful for model evaluation due to the ease of instantiating diverse, self-contained theories that are rarely described in literature, as well as the possibility of using automated reasoning tools to generate problems within these theories which remain difficult for frontier language models. Our experimental tasks evaluate two desiderata of successful explorations: future utility and idea diversity. As a proxy for future utility, we measure the improvement in problem-solving performance when models are provided with an exploration document. We observe clear but uneven benefits from exploration across models and theories, some of which reveal differences in model behavior during the open-ended exploration this http URL measure idea diversity, we implement an automated reasoning query tool which enables unambiguous comparison of research ideas across different explorations. We observe a shared core and long tail of useful ideas across models. As language models advance in solving research math problems, studying their behavior during open-ended exploration will become increasingly important for comprehensive understanding of their research capabilities.

---


### 200. [HarnessKG: Evolving Hypergraph Memory for LLM Context Engineering](https://arxiv.org/abs/2612.19018)

**<font color=#1a73e8>作者：</font>** João Viterbo Vieira, José P. Carvalho, A. Pedro Aguiar  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) have demonstrated remarkable capabilities, but continue to exhibit structural limitations. They do not inherently learn continuously or maintain persistent memory, and their reasoning can be limited and difficult to audit. The performance of LLM-based systems depends both on model weights and on their harness, the set of mechanisms that determines what information is stored, retrieved, and presented to the model. Context engineering seeks to optimize these inputs at inference time, but harness design still depends heavily on manual decisions. We introduce HarnessKG, a method that improves an LLM's performance by evolving its external memory, structured as a knowledge hypergraph. The system uses an evolutionary loop in which memory candidates are modified, evaluated by the model itself on validation data, and selected only when there is empirical evidence that the change improves performance. In this way, the structure and content of memory themselves become objects of search and optimization. Across medical, chemical, and legal benchmarks, HarnessKG improves accuracy over prompting the frozen model without memory. It achieves the highest observed accuracy on each benchmark among the retrieval methods evaluated and the highest average accuracy among the harness optimization methods evaluated under a shared protocol. The selected knowledge hypergraphs also improve a second frozen model's average accuracy when transferred unchanged. These findings show that task knowledge acquired through experience can be inspected and reused across models.

---


> [!TIP]
> 当前位于：**151-200**（第 4/5 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | **151-200** | [201-207](./part-05.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
