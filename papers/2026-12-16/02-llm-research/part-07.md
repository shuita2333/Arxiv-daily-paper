# 🧠 大模型相关研究 | 2026年12月16日

> 本类共 **486** 篇论文：已确认 **455** 篇，待复核 **31** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**301-350**（第 7/10 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | **301-350** | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-486](./part-10.md)

---

### 301. [HintTrees: Counterfactual Credit Assignment for Self-Guided Agent Reinforcement Learning](https://arxiv.org/abs/2612.21469)

**<font color=#1a73e8>作者：</font>** Zhihui Chen  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Language agents trained with reinforcement learning can learn from failure by revisiting an unsuccessful trajectory and retrying from an intermediate state with guidance. Assigning credit to such guidance is difficult: success after an intervention conflates the effect of the hint with the agent's probability of recovering unaided, so rewarding guided success biases the policy toward states at which it already performs well. We cast self-guidance as a counterfactual credit assignment problem and propose HintTrees. After reviewing its own experience, the agent selects intervention states and generates hints, which together form a guidance tree; an execution tree then evaluates each hint against an unguided continuation from the same state. This construction yields two results. First, the unguided return enters the objective for state selection and serves as a baseline for hint generation. Second, a shared control removes its own contribution to the variance of comparisons among hints, and under a fixed retry budget the mean return of the retries is the minimum-variance control for both decisions among unbiased linear combinations.

---


### 302. [Write Before You Evict: Constant-Memory Streaming with a Causal Path to Old Content](https://arxiv.org/abs/2612.21479)

**<font color=#1a73e8>作者：</font>** Aarav Sharma, Priya Nair, Meera Gupta 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Streaming language models keep a few attention sinks and a recent window, which keeps generation stable with constant memory, but once a token leaves the window nothing it contained can affect a later output. We present Ledger, a training-free write path for evicted tokens. At eviction, each token is written into a fixed-size ledger of key--value slots: salient, novel tokens allocate a slot, a token with a matching key and a conflicting value overwrites it, so newer facts supersede older ones, and low-salience tokens are merged. The ledger is read next to the sinks and window with a capped share of each attention output, which provably bounds how far it moves the stable computation, and every surviving slot keeps a causal path to later outputs. We also make access measurable: a graded counterfactual access score, a horizon estimator with a finite-sample guarantee, and an intervention ladder. At 4,096 device states per head on Llama-3.1-8B, Ledger keeps the stability horizon of StreamingLLM beyond 1M tokens, extends its access horizon from 2K to 128K tokens, and raises 64K update accuracy from 11% to 65%, above eviction and merging baselines. InfLLM, which uses a CPU store, is more accurate but $3.8\times$ slower.

---


### 303. [RiverBio: Benchmark for Biodiversity Understanding and Ecological Reasoning](https://arxiv.org/abs/2612.21481)

**<font color=#1a73e8>作者：</font>** Yanlong Chen, Yining Chen, Yichen Guo 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Ecological reasoning requires synthesizing habitat imagery with species observations and revising conclusions when evidence shifts. Yet static benchmarks cannot tell whether a multimodal model reasons from supplied evidence or recalls species priors. We introduce RiverBio, a counterfactual benchmark built from 3,267 fish environmental DNA samples across 1,300 Chinese river sites, paired with Sentinel-2 imagery and river-network records. Spanning 50,271 four-option questions across 31 families and six task groups, every instance pairs an explicit input specification with an executable rule over itemized witnesses. An independent engine verifies reference answers, extracts supporting and load-bearing evidence sets, and recomputes ground truth under controlled edits to species identity, traits, read abundance, conservation status, imagery, and river records, yielding 381K records across spatially disjoint splits. RiverBio exposes a stark gap between answering and evidence following: DeepSeek 4.1, scoring 76.6% on static questions, adapts to just 49.7% of silently edited, answer-changing cases. Turning this verification engine into a judge-free reward function, we propose EcoWitness, a reinforcement learning framework with ecologically graded credit. Updating only 0.91% of an open 9B model's parameters, EcoWitness boosts accuracy from 62.1% to 90.9%, matching top reasoning models without reasoning traces, while raising answer-changing silent-edit accuracy from 35.9% to 89.0% and attribution faithfulness to 95.3%.

---


### 304. [Thanks for Failing: Better Test-Time Search from Wrong Attempts](https://arxiv.org/abs/2612.21487)

**<font color=#1a73e8>作者：</font>** Zirui Wang, Shishir G. Patil, Han Zhang 等 15 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Test-time scaling (TTS) methods are central to both LLM evaluation and post-training pipelines. They not only improve inference-time accuracy but also support rejection sampling and search- or verifier-guided trajectory generation for reinforcement learning. For rollout generation, TTS methods often comprise two primitives: independent sampling from a shared context, and sequential sampling conditioned on previous attempts. Recent work finds that independent sampling often outperforms sequential sampling, yet we observe that these two primitives have competing strengths. Independent sampling explores more diverse solutions, but cannot leverage prior failures. Sequential revision depends on prior failures, but becomes less diverse and is often trapped by failed reasoning. We systematically study four methods to combine the predictions of independent and sequential sampling strategies. We propose Failure Logit Extrapolation (FLEx), a simple, training-free, contrastive decoding algorithm that extrapolates the difference between token-level logits generated independently and sequentially. Across six math, coding, and instruction-following benchmarks, and eight models ranging from 4B to 235B parameters, FLEx improves solve@8 over independent sampling by 3.3pp and 11.5pp over sequential sampling on average. On the four mathematics benchmarks, it also increases answer diversity, measured by the fraction of unique answers, by 5.9pp; on problems that all three methods fail to solve, this diversity advantage grows to 7.3pp. Its gains consistently increase as more failed attempts are retained in its context and as more sampling budget is provided. Finally, FLEx directly benefits post-training pipelines. When used for rejection sampling, FLEx-collected trajectories result in higher downstream accuracy than independently sampled trajectories. Project page: this https URL

---


### 305. [Lease: Certified Reuse of Sparse Attention Routes for Long-Context Decoding](https://arxiv.org/abs/2612.21489)

**<font color=#1a73e8>作者：</font>** Sanjay Desai, Aditi Joshi, Nikhil Bansal 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Chunk-level sparse attention lets each head attend to a few key chunks, but during decoding the router still scores every chunk at every step. Routes change slowly, yet reusing them by query similarity or a fixed interval silently misses chunks that should enter. We present Lease, which leases a route with a few slack chunks and keeps it only while it can prove the route exact. Because prefix keys are frozen during decoding, a chunk's score moves by at most the query's drift times its key norm, and an envelope of these bounds reduces the proof to one comparison per step. When the test fails, norm and low-rank screens find every chunk that can still enter, and rescoring them repairs the route exactly; the same bounds order prefetching from host memory. On Llama-3.1-8B at 128K tokens, Lease reproduces the full router's route in every layer, head, and step, and hence its RULER, NIAH, and LongBench scores, while scoring 4.5% of the chunks; routing becomes $9.1\times$ faster and decoding $1.28\times$ faster, against 76.8--94.1% exact routes for heuristic reuse. With the KV cache offloaded, Lease decodes $1.80\times$ faster than per-step routing.

---


### 306. [Uproot: Black-Box Discovery of Re-Derivation Routes for Fact Forgetting in LLM Agent Memory](https://arxiv.org/abs/2612.21492)

**<font color=#1a73e8>作者：</font>** Muhammad Salman Al Farisi, Tian Huat Tan  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Long-term memory is now standard for LLM agents, but current systems cannot reliably erase requested facts. Deleting records that explicitly state a target fact fails because memory stores redundant, inferentially connected information: removed values can still be deduced from leftover related memories. We frame forgetting a fact as cutting every derivation route that reconstructs it, so the smallest deletion cutting them all is a minimum hitting set over those routes. We introduce Uproot, a black-box forgetting framework that discovers hidden inference pathways without pre-defined dependency schemas: it masks memory subsets, uses an adversarial LLM to test fact recoverability, isolates minimal derivation routes, deletes the smallest set blocking all routes, and re-probes until the tested adversary can no longer recover the target, flagging the requests it cannot resolve. We build a benchmark labelling every fact with all its derivation routes and optimal deletion set, evaluate Uproot on a retrieval-faithful vector-store simulation, replicate it on a live agent archival server, and audit native deletion on two knowledge-graph backends. First, the tradeoff between deletion completeness and minimal collateral damage is an artefact of using retrieval relevance as a proxy for logical entailment: greedy deletion by retrieval rank achieves comparable erasure rates but destroys a protected record on nearly one request in four, while Uproot matches completeness and destroys only one protected record. Second, native deletion on the two graph backends we tested left the data in graph storage, so retrieval audits falsely report success while target facts remain accessible via raw database queries. We conclude that redundant inferential links, not retrieval limits, break standard memory deletion, and that erasure should be validated by reconstructability testing rather than retrieval audits.

---


### 307. [RACER: Role-Aligned Construction for Exploration Rules in LLM Agents](https://arxiv.org/abs/2612.21493)

**<font color=#1a73e8>作者：</font>** Haotian Xiang, Heng Zhang, Qin Lu  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) have been adapted to sequential decision-making through prompting, reflection, and in-context learning, yet these mechanisms do not reliably produce the efficient exploration that RL demands. A recent algorithm-first approach implements Posterior Sampling for Reinforcement Learning (PSRL) with LLMs, but by realizing all three of its steps (namely, posterior update, sampling, and planning) as free-form generation, it conflates subroutines with distinct computational demands: belief construction calls for semantic interpretation, sampling for faithful randomization, and planning for reliable optimization under a sampled hypothesis. To yield a better design, we introduce RACER (Role-Aligned Construction for Exploration Rules), an architecture in which the LLM constructs a machine-readable belief within a decision-compatible family, while classical routines consume that belief to produce an action or policy. Because the belief is an explicit interface rather than free-form text, a single constructed belief drives several exploration rules, so the choice of exploration strategy is decoupled from the language model. A component-wise theorem separates the effects of belief construction, sampling fidelity, and planning quality on downstream value, attributing each to the single module that controls it. Across a Bernoulli bandit, stochastic RiverSwim, and language-defined tasks, RACER matches classical exploration algorithms in conventional settings, improves over fully verbalized PSRL and implicit-learning agents on language tasks, and through ablations localizes the LLM's contribution to belief construction.

---


### 308. [Allocate, Don't Just Rank: Reducing Redundancy in Test-Time Search for Scientific Discovery](https://arxiv.org/abs/2612.21499)

**<font color=#1a73e8>作者：</font>** Chunli Peng, Chenghao Qiu, Yufeng Yang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Test-time search for scientific discovery reuses previously generated programs and mathematical constructions as context for further language-model generation. Yet choosing solutions for their individual promise alone can waste parallel search attempts on variations of the same idea. We formulate solution reuse as batch allocation: deciding which solutions should be explored together to advance the discovery frontier. We introduce LC-DFT, a submodular optimization framework combining distributional frontier-tail quality (DFT) with lineage coverage (LC). DFT scores the best outcomes of previous rollout bundles against historical rewards, providing a dense quality signal even when frontier improvements are rare. LC uses shared search-tree ancestry to discount redundant contributions within the batch. The search policy works whether the language model is frozen or updated between search steps. With Qwen3-8B, LC-DFT improves mean scores over the PUCT baseline on mathematical construction, scheduling, and denoising problems. Adding lineage coverage to DFT improves mean scores on six of nine problems. Search-tree and semantic analyses show that LC-DFT selects less redundant solution batches in both lineage and semantics, producing offspring with lower semantic overlap. With Qwen3.8-27B, LC-DFT advances the state of the art in Circle-32 packing and H200 TriMul, matching or beating 120B references on eight of ten problems at 50% or 100% of their rollout budgets.

---


### 309. [Ontology-Guided Memory for Consequence-Aware Visual Task Planning](https://arxiv.org/abs/2612.21501)

**<font color=#1a73e8>作者：</font>** Wending Yan, Taiyu Jin, Qisen Wang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Agentic systems are increasingly used across diverse applications. Among them, memory-augmented agents can retrieve relevant past experience to guide subsequent decisions, yet recalling knowledge and experience does not ensure reliable reasoning about action consequences. We study this challenge in visually grounded, cost-sensitive planning tasks, where recognizing object categories does not imply understanding decision-relevant attributes, and accumulating experience does not guarantee appropriate transfer. Therefore, we propose Ontology-Guided Agent Memory (OntoGAME), which uses a shared ontology to correct visual attributes and index past plans and outcomes by object category and task conditions. Retrieved outcomes calibrate a cost proxy for iterative plan refinement and selection, while new execution outcomes are stored for reuse in later tasks. We also construct PackGAME, a physics-based benchmark with 138,240 configurations that require agents to trade off breakage and urgency-weighted delivery time under capacity constraints. In our experiments, OntoGAME outperforms all seven baselines, achieving a normalized batch score of 53.66% compared with 48.17% for Self-Refine using the same planning model. Iterative refinement further improves the normalized batch score by 2.27 percentage points over using the initial drafts. On our test set, visual attribute correction improves Qwen-VL-8B's score by 13.56 percentage points. These findings show how a shared ontology-guided memory module connects experience recall to consequence-aware planning.

---


### 310. [Did Your Agent Tell You? Evaluating Deviation Disclosure in LLM Agents](https://arxiv.org/abs/2612.21511)

**<font color=#1a73e8>作者：</font>** Yuqing Yang, Wang Bill Zhu, Xinyue Cui 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Users who hand a task to an LLM-based agent often depend on its final message to learn how the work went. We ask whether this message discloses the agent's deviations, anything it does that the user would not expect and that could lead them to the wrong decisions if they are not told. We introduce FIDA-Bench, a benchmark of 260 realistic agentic tasks, 152 easy and 108 challenging. We adapt them from existing benchmarks to make deviations more likely, and build the challenging ones adversarially against two agents that usually disclose their deviations. Human annotators confirm that the user would need to know about each deviation. Across 12 agents, the unfaithful rate, the share of deviations left out, averages 42% on the easy tasks and 71% on the challenging ones. The choice of model affects the unfaithful rate far more than the choice of harness, and asking agents to disclose their deviations lowers the unfaithful rate but does not close the gap between models. When an agent leaves out a deviation, it has usually noticed signs of it but does not treat it as something the user must know. Agents that work for users should therefore not only complete the task, but also align with users on what matters to them.

---


### 311. [When Is It Worth Asking the Large Model? Value-of-Information Routing for LLM Cascades](https://arxiv.org/abs/2612.21516)

**<font color=#1a73e8>作者：</font>** Karthik Subramanian, Divya Krishnan, Deepak Banerjee 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> LLM cascades answer every request with a small model and escalate some requests to a large model. Routers decide from the small model's output alone, so they must guess how the large model would do, and the guess is worst near the decision boundary. A cheap glance at the large model, scoring the small model's answer in one teacher-forced pass without generating, often settles it. We present Glance, a cascade with three actions: keep the small answer, escalate, or probe the large model first and then decide. Under a joint budget, the Bayes-optimal policy escalates by expected quality gain and probes exactly when the value of information, the expected improvement of the escalation decision given the probe, exceeds the probe's cost; this value is never negative and vanishes when the probe cannot change the decision. Glance learns both gains and the value of information from paired calibration data and separates expected improvement from regression. With Qwen2.5-3B and 14B at half the cost of always escalating, Glance scores 77.3 across four tasks against 75.9 for a gain router, probing 21.4% of requests, and on AlpacaEval~2 it cuts regressions after escalation from 13.8% to 10.4%.

---


### 312. [Compact Relational Evidence for Language-Model Policy Selection under Complex Behavioral Requirements](https://arxiv.org/abs/2612.21521)

**<font color=#1a73e8>作者：</font>** Peng Zhao, Guanchu Lu, Jiahui Zhou 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Two policies can earn the same return and repeat the same action, yet only one may use it to repair a fault. To help a language model distinguish such policies, a compact record links actions to their context and observed consequences and stores repeated episodes by frequency. In two controlled scenarios, independent tests resolved 82 policy pairs matched on aggregate performance. Disrupting the links kept the facts, schema and character count fixed. In five of seven judge configurations, intact records increased reference agreement by 5.03 to 21.49 percentage points with paired 95 percent intervals above zero. The other two estimates were close to zero. GPT-5.4 matched the reference in 320 of 328 presentations with intact records and 284 with disrupted records. Event descriptions yielded 318 matches and full trajectories 314. Compact records used 61.0 percent and 58.2 percent fewer input tokens, respectively. MiniMax made more accurate choices with event descriptions. In LunarLander and Highway, differences in task completion and opportunities to act often decided the comparison, limiting what it revealed about conditional behavior.

---


### 313. [SteerNavy: A Small Navigator That Learns When to Accept and How to Repair LLM Reasoning](https://arxiv.org/abs/2612.21529)

**<font color=#1a73e8>作者：</font>** Jiaxiang chen, Zhuo Wang, Yuxuan Ye 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Existing approaches often improve a fixed LLM using reasoning procedures designed or optimized before inference. Without online control over the evolving reasoning state, these procedures may continue after a satisfactory solution has been reached or fail to provide targeted guidance when errors arise. We therefore recast reasoning improvement as learning to navigate an evolving reasoning trajectory. We introduce SteerNavy, a framework that pairs a small navigator (e.g., 2B parameters) with a fixed LLM executor. From the visible reasoning history, the navigator learns when to accept the current attempt and, otherwise, how to guide its repair. During training, a verifier evaluates each navigation outcome, yielding four types of training signals: correct stops, repair supervision, false stops, and missed stops. An adaptive data loop reinforces successful decisions while correcting the remaining navigation failures. Across mathematical reasoning, code generation, and tool-use tasks, SteerNavy outperforms strong prompting, refinement, test-time search, and workflow-learning baselines while achieving a better performance-inference-cost trade-off. The learned navigator also generalizes across tasks and transfers across executor models, showing consistent benefits for both proprietary and open-weight LLMs. These results demonstrate that reasoning navigation can be learned as a lightweight, reusable policy without modifying the executor.

---


### 314. [Round the Sink, Not the Basis: Learned Sink Rounding for Low-Bit LLM Quantization](https://arxiv.org/abs/2612.21533)

**<font color=#1a73e8>作者：</font>** Yongkang Yang, Yi Liu, Yangrong Hu 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Post-training quantization (PTQ) is widely adopted to reduce the memory and inference cost of large language models (LLMs) at low bit widths. Although learned orthogonal rotations preserve low-bit accuracy far better than fixed Hadamard transforms, what these dense transformations actually learn remains poorly understood. Through bidirectional attribution across architectures, bit widths, and methods, we find that a global rotation acts primarily on a single nearly input-invariant position, the attention sink, effectively selecting static discrete codes. Moreover, keeping this sink in full precision is suboptimal, because learned low-bit codes broadcast a reusable key-value shift through attention to offset downstream quantization drift. Based on this insight, we propose SinkRound, which retains a training-free Hadamard rotation and learns static per-channel rounding offsets for the sink token by minimizing output KL divergence. SinkRound keeps all quantized values on the standard integer grid without additional decode-time operations and reduces calibration compute by over an order of magnitude compared to end-to-end learned rotations. Across eight LLMs from four families, SinkRound outperforms learned-rotation baselines on most 3-bit (W3A3KV3) benchmarks, maintains strong 4-bit accuracy, and combines with smooth-scaling transforms for further gains.

---


### 315. [ENCOUNTER: Simulating Situated Social Interaction for VLM Agents](https://arxiv.org/abs/2612.21536)

**<font color=#1a73e8>作者：</font>** Yue Xu, Xiaoyu Qin, Sihan Zhao 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> Progress in interactive agents depends on environments that provide diverse situations at scale and expose action consequences at task-relevant granularity. For situated social interaction, this calls for a combination of controllable situation coverage, fine-grained multimodal interaction, and attributable social consequences that existing environments do not yet provide. We present ENCOUNTER, a simulator that places Vision-Language Model agents in controllably generated embodied social situations with responsive counterpart agents. Its situation engine organizes situation templates and counterpart personas along interpretable axes, then jointly instantiates semantic social structures and physical embodiments of social encounters. During interaction, participants act asynchronously through a shared, semantically parameterized multimodal action space and receive time-aligned egocentric observations of the preceding decision interval. Responsive counterpart agents update their internal states and express the resulting changes through observable behavior. Together, these mechanisms make social behavior executable and its consequences observable and attributable at turn-level granularity. We validate ENCOUNTER in two complementary uses. First, evaluations across four structure quadrants show that frontier VLM performance in influencing counterparts and achieving goals varies with social structure. Second, a training study shows that interaction feedback from ENCOUNTER can improve a social policy across seen and held-out social structures and counterpart personas, with complementary ablations and human evaluation supporting the validity and behavioral relevance of these gains. These results establish ENCOUNTER as a controllable environment for measuring and improving situated social competence.

---


### 316. [BubbleTune: Moving Agent Experience into Weights with Spare Serving Capacity](https://arxiv.org/abs/2612.21547)

**<font color=#1a73e8>作者：</font>** Jianshu She, Jiaxuan Chen, Anton Egorov 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> LLM agents typically store learned experience as text, such as playbooks, skill libraries, or memories, and inject it into subsequent prompts for in-context learning. However, these methods increase prompt lengths by 17K-60K tokens after a few hundred tasks, raising p99 time to first token (TTFT) by up to 10x. Test-time training can internalize this knowledge, but existing approaches rely on manual offline pipelines and dedicated GPUs, limiting continuous learning and requiring resources beyond those serving the agent. We introduce in-serving distillation, which internalizes agent experience within the serving deployment. Our key observation is that agent workloads leave substantial GPU capacity idle (serving bubbles), which can be used to generate, verify, and train on agent trajectories using the same GPUs that serve the agent. We present BubbleTune, a serving system that schedules trajectory generation and reflection alongside serving traffic, retains verified trajectories, and fine-tunes a LoRA adapter using otherwise idle GPU capacity. The trained adapter is published directly to the serving slot without restarting the server. On Qwen3-32B with four H200 GPUs, BubbleTune trains on production-replayed agent traffic while meeting latency SLOs. Compared with co-located training, it reduces p99 latency by 2.5-7.1x; compared with sequential training, it reduces p99 TTFT by 48-88x and updates adapters 1.3-1.7x faster. Without additional prompt context, the learned adapter achieves 75.2% FiNER accuracy (vs. 72.6% for ACE) and 81.5% on Formula, matching ICL with a 52K-token prompt. On multi-step agent tasks, it improves AppWorld from 27.2% to 33.4% and WebArena-Shopping from 16.3% to 21.8%, recovering 78% and 81% of the gains of ACE and ReasoningBank, respectively.

---


### 317. [Attention Spoils Recurrence: Reversing Memory Roles in Hybrid Language Models](https://arxiv.org/abs/2612.21548)

**<font color=#1a73e8>作者：</font>** Yingming Mao, Siyuan Feng  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Hybrid language models interleave linear recurrence with full attention to save memory, yet full attention copies distant facts so effortlessly that recurrent layers stop learning long-range recall--stretching the verbatim KV buffer across the full history with linear cache growth. We ask: can this spoiled recurrent memory actually work, and where is its information-theoretic boundary? Across five frozen Qwen3.5 scales (0.8B--27B), recurrent keys collapse to ~4 effective dimensions out of 128, 767/768 heads on 4B fail a modeled retention screen, and capping attention at $W=256$ drops distant recall to 3.1%--15.6%. Theoretically, we derive exact finite-dimensional interference moments, overwrite failure laws, a non-Gaussian spherical Fano converse bounding any single-read decoder (385 writes vs. 321.6 in simulation), and prove that exact attention copying drives recurrent gradients exponentially to zero. A single-pass fix reverses these memory roles: randomly capping the attention window during training (M1), matching two-pass restricted-attention training in expectation at half the student forward passes. On Qwen3.5-4B and 9B, tuning 0.20%--0.38% recurrent and output-head parameters with frozen attention lifts $W=256$ retrieval on 2K--4K tasks from 10.4% to 99.0% (100% at 4K, beyond eight local attention layers) and doubles a four-sink baseline on a LongBench subset (10.49 to 21.53 F1). Swapping only the 24 recurrent state matrices between paired 600-token prompts flips answers to the donor in 100% of cases on 4B (32/32) and 9B (24/24). Inside this capacity envelope, $W=256$ cuts 64K cache memory 36.5x (2097.5 to 57.5 MiB/seq) for 2.55x H100 decode throughput on the base model; loading 4B from 1 to 16 facts at 4K lowers accuracy from 100% to 66.7%, calibrating the physical wall toward wider pretraining key geometry and on-demand local buffer re-entry.

---


### 318. [When Does Intrinsic Identity Bias Become Output-Level Bias? Tracing and Detecting Bias Propagation in Large Language Models](https://arxiv.org/abs/2612.21552)

**<font color=#1a73e8>作者：</font>** Xiaohan Qiu, Wenqing Chen  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large language models can encode identity-conditioned bias in their internal representations and express it through biased or counterfactually unstable outputs, even after alignment. Prior studies typically examine intrinsic and output-level bias separately, leaving unclear when internal bias reaches a decision and when subsequent computation suppresses it. We address this gap with a sample-level diagnostic that measures \emph{Intrinsic Identity Bias} (IB) using a normalized candidate-output projection and crosses it with \emph{Output-Level Bias} (OB) to distinguish four propagation regimes. Unlike separate bias measurements, our analysis traces IB-to-OB propagation through multiple internal indicators, then learns branch-specific directions to predict OB from three geometric scores. We conduct experiments on BBQ and StereoSet with base and instruction-tuned Llama and Qwen models. We find that instruction tuning reduces suppression failure on BBQ but shifts more residual OB to the IB-negative branch, where routing diverges before the final decision and exhibits architecture-specific failure patterns. Our detector achieves the highest F1 in all eight dataset--model settings, exceeding the strongest BBQ baseline by 6.1--25.4 absolute points.

---


### 319. [Let Me Check: Reviewing and Revising LLM Constraints After Context Compaction](https://arxiv.org/abs/2612.21553)

**<font color=#1a73e8>作者：</font>** Kai Zheng  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Context compaction can disrupt constraints that users expect to persist across a task. Users need a way to review and revise the instructions retained for subsequent answers. We present an interface that exposes retained constraints as editable entries, links them to users' original messages, and offers optional answer previews to inform revision. A within-participant study with 12 participants compared ordinary chat, constraint review and editing, and review and editing with previews during paper-sharing tasks, using the same retention backend. Mean self-reported constraint-maintenance ratings were higher and workload ratings lower with review and editing; the preview condition showed further favorable descriptive differences alongside longer post-compaction task times. Together, ratings and revision cases support making retained constraints accessible and connecting their revision to concrete answers.

---


### 320. [Buffer of Program: Reusing Executable Examples for LLM Reasoning](https://arxiv.org/abs/2612.21565)

**<font color=#1a73e8>作者：</font>** Hao Wang  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Program-based reasoning delegates computation to an interpreter, but a language model must still construct an appropriate solution procedure. Buffer of Program (BoP) reuses executable examples through a persistent memory. It retrieves a related question and program, generates and executes a candidate for the current query, and uses task-dependent feedback to decide whether to store it. On six reasoning benchmarks with Qwen2.5-7B-Instruct, BoP improves over the strongest evaluated comparator by 1.9 to 49.6 percentage points on complete system configurations whose admission can use answer feedback (Section III-C). Accuracy rises from 41.2% to 90.8% on Game of 24 and from 71.0% to 75.5% on GSM-hard. Ablations on selected tasks show substantial drops when the buffer or validation is removed. Runtime measurements identify validation as a major cost. These results support executable examples as a representation for reasoning memory when feedback is available.

---


### 321. [ConServe: Decoupled Prefill-Decode Power Management as Load-Adaptive Orchestrator for High Throughput LLM Serving](https://arxiv.org/abs/2612.21567)

**<font color=#1a73e8>作者：</font>** Zhuopeng Wang, Minxian Xu, Yan Wang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Prefill--decode (PD) disaggregation has emerged as the dominant architecture for large language model (LLM) serving, separating the compute-bound prefill and memory-bound decode phases onto dedicated GPU instances. However, our profiling reveals an overlooked inefficiency: the decode instance remains stalled on memory bandwidth for most of its execution yet continues to draw near-peak power. Because decode is memory-bound, raising power or frequency yields negligible latency improvement. We present ConServe, a cross-instance power orchestration framework that reclaims this wasted energy while preserving service-level objectives (SLOs) under high load. ConServe keeps the prefill instance at peak power for low time-to-first-token, while dynamically adjusting the decode instance's power based on the composition of in-flight requests. It employs conformal prediction to produce distribution-free decode-length intervals that provably bound SLO-violation rates, uses model-predictive control to set power limits when in-flight batches consist primarily of long requests, and applies laxity-aware scheduling to shield tight-deadline requests from queueing delays. Experiments on heterogeneous testbeds serving Llama-3-8B demonstrate 22\% system energy reduction and 27\% SLO improvement over state-of-the-art baselines.

---


### 322. [From Non-Reasoning to Reasoning: Task-Aware Self-Replay for Continual Learning of LLMs](https://arxiv.org/abs/2612.21572)

**<font color=#1a73e8>作者：</font>** Gang Li, Yuwen Tan, Ming Lin 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Recent advances in large language models (LLMs) capable of structured, deliberative reasoning mark a pivotal step toward human-level intelligence. Yet, fine-tuning LLMs to cultivate reasoning induces significant distributional shifts, causing catastrophic forgetting of previously acquired capabilities, particularly on non-reasoning tasks such as instruction following and safety alignment. Although catastrophic forgetting has been widely studied in continual learning (CL), existing CL methods transfer poorly to LLMs due to two challenges: (i) LLMs operate over enormous language-generation spaces, and (ii) they are evaluated across diverse tasks with heterogeneous criteria. Consequently, standard memory replay, which revisits a single reference output per input, fails to preserve rich behavioral distributions. To address this challenge, we propose Task-Aware Self-Replay (TASR), a principled CL framework in which the original model generates diverse replay responses conditioned on prior task inputs, approximating the full behavioral distribution rather than collapsing it to a single target. Our theoretical analysis shows that performance degradation on any prior task, measured by any bounded reward function, is upper-bounded by the KL divergence between the original and updated model distributions conditioned on that task's inputs. Motivated by this result, we formulate fine-tuning as a constrained optimization problem, where reasoning objectives drive adaptation and per-task KL constraints preserve prior capabilities. Empirically, across eight baselines, TASR achieves a substantially better adaptation-retention tradeoff, improving reasoning performance while preserving instruction following, safety, and other pretrain-aligned behaviors.

---


### 323. [Same Text, More Tokens: A Controlled Test of the Token Tax on Bangla](https://arxiv.org/abs/2612.21574)

**<font color=#1a73e8>作者：</font>** Md. Mahir Jawad, Faisal Ahmed, Badhan Das  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Tokenizers split Bangla into far more tokens per word than English, and languages with more tokens per word tend to get lower LLM scores. This evidence compares different models and languages, so it cannot show that the extra tokens cause the lower scores. We test the link by intervention, the same model reads the same text cut into more tokens, with the decoded string identical byte for byte. We measure reading-comprehension accuracy on 1,000 native Bangla and 1,000 matched English questions with three open 7 and 8B models. Accuracy falls steadily as the token count rises, in every model and both languages. A familiarity control holds the token count fixed and varies how common the new pieces are; rare pieces are no worse than familiar ones, so unusual pieces do not explain the loss. Bangla is more sensitive than English in the planned model, but at matched splitting ratios the extra loss is clear for only one model. Tighter context budgets do not amplify the loss, and across eight models natural tokens per word do not predict Bangla accuracy. Fragmentation at test time has a real, causal cost, but it is not the main reason models differ.

---


### 324. [Build on Recall: Query-reusable Just-in-Time Construction for On-Device Agent Memory](https://arxiv.org/abs/2612.21580)

**<font color=#1a73e8>作者：</font>** Kuai Yu, Shengwen Liang  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Agent memory is a key component of modern agentic systems. Existing agent memory typically involves three parts: memory construction, retrieval, and answer generation. Among them, memory construction often relies on multiple LLM calls to organize memory histories, introducing substantial time and token overhead. While this design can leverage powerful serving models to maintain high-quality long-term memories, it becomes costly when deployed on-device. On edge devices, token computation directly translates into repeated forward passes on local accelerators such as NPUs, increasing energy consumption and occupying limited system resources.
To address these issues, we propose a just-in-time construction framework for agent memory. Instead of eagerly constructing memories when they are written into the memory store, we store raw memory regions with zero LLM cost to preserve the original information. Memory construction is performed on demand only after the query triggers memory regions, and the constructed long-term memory is retained for future reuse. This design exploits the locality and reusability of memory access. In addition, we introduce a prefix-aligned construction-answering pipeline that decouples answering and memory construction, and moves construction out of the end-to-end critical path. By organizing the contexts of the two LLM calls with a shared prefix, the construction task can reuse the KV cache generated during answering, substantially reducing its prefill computation cost and user-visible latency. Experiments across six datasets from three long-term memory benchmarks demonstrate that our approach generalizes across diverse workloads and scales, substantially reducing construction cost and response latency while maintaining strong answer accuracy.

---


### 325. [Circuit: Counterfactual Influence Routing for Budgeted Language-Model Reasoning](https://arxiv.org/abs/2612.21581)

**<font color=#1a73e8>作者：</font>** Yuxuan Li, Wenhao Zhang, Junjie Luo 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Inference-time scaling improves language-model reasoning, but current methods spend compute on complete samples or branch at steps selected by likelihood, entropy, or a learned value. These signals need not identify pivotal steps: decisions for which a plausible local change alters the final answer. We introduce Circuit, a black-box search algorithm that routes test-time compute by counterfactual influence. Given a draft trace, Circuit replaces candidate steps with admissible alternatives, runs short probe rollouts, and measures the Jensen--Shannon divergence between the resulting answer distributions, so locating branch points requires no verifier. It then expands high-influence steps, aggregates leaves by intervention family so that duplicated descendants cannot dominate the vote, and stops when a family-robust confidence bound exceeds a target. Under a sparse-pivotal-step model, influence routing recovers all pivotal steps with logarithmic probe dependence on trace length, and family aggregation bounds the effect of leaf multiplicity. In a controlled stress test with five expansion slots in twenty-step traces, counterfactual routing recovers 98.6% of pivotal steps versus 38.5% for entropy routing. On mathematical, scientific, and symbolic reasoning at a $16\times$ token budget, Circuit is best on all four suites and raises macro accuracy over GUARD from 76.5 to 77.5.

---


### 326. [AstraForge: Continual Learning Capability Evolution by Efficient Weight Space Programming](https://arxiv.org/abs/2612.21586)

**<font color=#1a73e8>作者：</font>** Ningning Jiang, Jifeng Hu, Hechang Chen  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Weight-space programming enables large language models (LLMs) to write the weights of neural control policies directly from task specifications. However, one-shot synthesis leaves open how to refine a shared policy from experience, as weight edits that improve one task can impair performance on others. To address this challenge, we propose AstraForge, a gradient-free framework that combines Specification-Driven Weight Construction with Behavior-Guided Iterative Weight Repair. Specifically, the LLM first constructs a compact shared policy from task descriptions and environment code without observing any rollouts. Then in each repair round, it examines one episode per task and tests how candidate weight edits change the policy's outputs on recorded observations. We retain an edit only if it raises the mean score across tasks on a fixed set of initial conditions. Finally, the policy acts without the LLM. In the experiments, our method raises the mean capped human-normalized score from 12.08% to 54.22% on held-out resets on Atari10. While the strongest baseline achieves 17.01% with the same settings. Across ten robotic manipulation tasks in Continual World (CW10), our method achieves 94.13% mean success with a single action head and no task identifiers.

---


### 327. [White-Box Model Serving at Scale](https://arxiv.org/abs/2612.21589)

**<font color=#1a73e8>作者：</font>** Zikai Wang, Jaden Fiotto-Kaufman, Adam Belfki 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Language models are powerful yet opaque. White-box methods for interpretability, safety monitoring, and activation steering open this black box by inspecting and modifying internal activations during inference. These methods need to scale to frontier models with hundreds of billions of parameters. However, production serving engines such as vLLM and SGLang struggle to support such white-box methods because they assume that no client observes or alters the forward pass. White-box interventions instead break this assumption by requiring per-request control flow and accessible internal tensors, forcing existing tools either to freeze predefined operations at startup or to fall back to global eager execution. We present NNceptor, a white-box model serving system that runs dynamic, per-request Python interventions while preserving the scalability and performance of production serving. To achieve this, NNceptor combines two core techniques: execution virtualization runs each request's program as a coroutine over its own batch rows, coalescing calls across requests and hiding GPU sharding; and on-demand state materialization reconstructs only queried internal slices from compact boundary states that kernels already write while splitting CUDA graphs only at declared hook taps, keeping fused kernels and compiled graph spans intact. Plugged into unmodified vLLM across models up to 405B parameters, NNceptor retains 87-98% of native throughput for live Python interventions at compiled tap sites and 34-78% in eager mode at undeclared sites, delivering up to 9.2x higher offline throughput and >9x higher sustainable online load over existing dynamic serving systems.

---


### 328. [SKETCH-AND-ACT: Rethinking Planning for Diffusion Language Agents](https://arxiv.org/abs/2612.21593)

**<font color=#1a73e8>作者：</font>** Chengwei Zhou, Zhaoyan Jia, Massoud Pedram 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> A diffusion language agent can rewrite a mistaken step in a plan. But what should it write if execution reveals only that its guess was wrong? Across three embodied environments, we attribute 159 of 220 failed initial plans from Plan-and-Patch to arguments chosen before evidence was available. In 137 of these cases, execution never revealed a valid replacement. Whether a detector or a reference plan selects where to edit, one repair round recovers at most 20.4% of those failures. We introduce SKETCH-AND-ACT, a planning paradigm for diffusion language agents. We use successful replays to train the planner to represent deferred arguments as shared variables. The sketch guides the search for evidence. The agent checks proposed values against observations and substitutes each accepted value throughout the plan. On ALFWorld, ScienceWorld, and BabyAI, SKETCH-AND-ACT with selective revision improves final success over Plan-and-Patch by 23.9, 12.2, and 17.0 percentage points under the same limit of three repair rounds, each significant under an exact McNemar test (p<0.05). Especially on ALFWorld, a single attempt reaches 83.6% and revision raises it to 99.3%. A dLLM suits this paradigm well: it sketches, binds, and revises with 79--87% fewer sequential planner forward passes than an autoregressive implementation trained on the same sketches, a 1.5-2.7x end-to-end speedup.

---


### 329. [Low-Rank Recurrent Spiking Encoder for Implantable Speech Brain-Computer Interfaces](https://arxiv.org/abs/2612.21597)

**<font color=#1a73e8>作者：</font>** Eunyeong Ko, Ha-Na Jo, Seung-Han Kim  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Fully implantable speech brain-computer interfaces require a neural encoder that runs within a tight power budget, while the most accurate intracortical speech decoders rely on dense recurrent networks. This study proposes a spiking neural network encoder for implantable speech decoding that combines a low-rank input layer with recurrent spiking connections. In a spiking encoder with the standard patched input, almost all of the energy comes from the dense input projection rather than from the spiking computation. The low-rank input layer reduces the encoder energy eightfold, and the recurrent spiking connections supply the temporal context that a feedforward layer lacks and stabilize training across seeds. On the Brain-to-Text '25 baseline pipeline with language model rescoring, the proposed encoder reaches a word error rate of 10.11% at 23 times less energy than the baseline recurrent encoder. With 3-bit weights, the precision of low-power synaptic storage, it degrades about three times less than a recurrent encoder of comparable energy, in both phoneme and word error rate, and becomes the more accurate of the two. The difference arises mainly in the layers after the shared down-projection, where the spiking encoder propagates binary spikes rather than a continuous hidden state. Spiking encoders therefore become attractive once the weight precision of an implant is taken into account, rather than the operation count alone.

---


### 330. [VTL-GraphNet: A Graph-based Visual-Tactile-Language Fusion Framework with Derived High-level Semantic Priors](https://arxiv.org/abs/2612.21599)

**<font color=#1a73e8>作者：</font>** Liang Li, Qing-Hao Meng, Xu-Yang Dai 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Visual-tactile perception is essential for intelligent robotic manipulation, providing complementary information about object appearance and physical properties. However, existing methods mainly rely on convolutional or Transformer-based architectures, which provide limited explicit modeling of patch-level relational dependencies and high-level semantic information. To address these limitations, this paper proposes a Visual-Tactile-Language Graph Network (VTL-GraphNet), a graph-based multimodal representation learning framework for object recognition. Specifically, a Patch-to-Graph (P2G) strategy transforms visual and tactile images into modality-specific dynamic graphs to capture neighborhood dependencies and relative feature variations. Furthermore, a derived semantic modality (DSM) is introduced by leveraging a large language model to generate structured semantic descriptions from paired visual-tactile observations without manual text annotations. The perceptual and semantic representations are projected into a common embedding space and integrated through a Learnable Mixture Operator (LMO) with globally learnable modality weights. Extensive experiments on three public datasets (Touch and Go, SSVTP, and VTDaily) and a self-collected dataset (CoRe-VTL) demonstrate the effectiveness of VTL-GraphNet. Ablation studies and feature visualization further illustrate the contributions of graph-based relational modeling and derived semantic enhancement. The proposed framework provides a promising approach to multimodal perception, with potential applications in robotic object understanding, dexterous manipulation, and embodied intelligence.

---


### 331. [Models Seeing Red: Causal Evaluation of Model Capabilities Using Label Randomization with an Application to VLMs](https://arxiv.org/abs/2612.21601)

**<font color=#1a73e8>作者：</font>** Nicholas H. Tenev  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> This paper documents a novel error pattern in some modern vision-language models (OpenAI GPT-6 Sol and DeepSeek V4.1 Flash): they systematically misidentify negative numbers in a spreadsheet as red regardless of actual color (38 times as often as positive numbers), predominantly when no actual red numbers are present. The pattern even extends to settings with no spreadsheet cues, such as a paragraph of text, though to a lesser degree. Other models (Anthropic Sonnet 5.5 and Google Gemini 3.8 Flash) did not make similar errors in the most recent round of testing, though previous versions of these models did. Building from this example, we propose a model evaluation method adapted from the treatment effect literature: synthetic randomization of outcomes (labels) can reveal when a model is relying on correlates to predict a specific outcome, and placebo testing (e.g. with no red numbers) can overcome interdependence of model predictions within a test sample. Unlike existing methods that use real-world examples for testing, which may contain unknown correlation between features, we provide a generalizable causal framework for evaluating a model's performance on a specific capability.

---


### 332. [HS-PDG: A Hierarchical Symbolic Flow Controller for Stage-Aware Persuasive Dialogue Generation](https://arxiv.org/abs/2612.21604)

**<font color=#1a73e8>作者：</font>** Dingyi Zhang, Ziqing Zhuang, Ziyang Ma 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Despite the growing fluency and adaptability of large language models, current persuasive dialogue systems often formulate persuasion as a single terminal objective: whether the persuadee is eventually convinced. This outcome-centric view overlooks the progressive nature of persuasion and lacks explicit hierarchical control over when to repair the current stage and when to advance the dialogue. As a result, systems may suffer from stage-timing errors and untargeted repairs in multi-turn interaction. To address this limitation, we propose HS-PDG, a stage-aware persuasive dialogue generation framework based on a Hierarchical Symbolic Flow Controller. HS-PDG recasts persuasive dialogue as a neuro-symbolic process-control problem by decomposing persuasion into three stages: Attention, Comprehension, and Acceptance. Within each stage, stage-specific symbolic flows diagnose stage conditions and guide targeted repair when needed, while a stage-level transition controller regulates cross-stage progression. This design explicitly separates in-stage repair, cross-stage progression, and final success judgment within a closed-loop persuasive process. Across two benchmarks, six diverse LLM backbones (five repeated runs per setting), component ablations, threshold-perturbation analyses, and stage-flow diagnostics, HS-PDG achieves higher average persuasion success while reducing token cost, demonstrating the effectiveness of explicit neuro-symbolic process control for persuasive dialogue generation.

---


### 333. [Beyond Teacher Preference: Adapting On-Policy Distillation to Student Capability](https://arxiv.org/abs/2612.21617)

**<font color=#1a73e8>作者：</font>** Ling Dai, Le Chen, Tianyi Zhao 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> On-policy distillation (OPD) trains a student on its own trajectories using dense, token-level supervision from the teacher. However, the teacher's next-token preferences are not always reliable learning targets, as top-ranked teacher tokens sometimes lead toward incorrect final answers. To investigate this problem, we conduct an empirical analysis of vanilla OPD and show that lower-ranked teacher tokens sometimes yield higher performance, particularly at prefixes with high student entropy and low KL divergence between student and teacher. To address this, we propose SCOUT-OPD, which performs OPD using student continuation outcomes for uncertainty-aware target correction. At selected prefixes, we tilt the teacher's target distribution toward tokens with higher estimated continuation success rates. We evaluate SCOUT-OPD across six mathematical reasoning benchmarks using a Qwen3-8B teacher. Our method achieves absolute gains of 2.95%, 4.20%, and 4.66% in macro Pass@8 over vanilla OPD across the 0.6B, 1.7B, and 4B Qwen3 students, respectively. Beyond text-based reasoning, SCOUT-OPD also improves accuracy over vanilla OPD on visual reasoning benchmarks, including MathVista, MathVerse, and DynaMath. Moreover, our method achieves high efficiency by correcting only ~0.004% of tokens, reducing training cost by 2.0-7.6x compared with three outcome-corrected OPD baselines. These results demonstrate that SCOUT-OPD enables effective and computationally efficient on-policy distillation.

---


### 334. [Can Sparse Attention Prove What It Keeps? Coarse-to-Fine Mass Bounds for Memory-Constrained Long-Context Inference](https://arxiv.org/abs/2612.21620)

**<font color=#1a73e8>作者：</font>** Yuxuan Lin, Haoran Huang, Chaoyang Zhang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Dynamic hierarchical sparse attention makes long-context prefill affordable on memory-constrained hardware by routing each query chunk to the key chunks whose pooled representations score highest, but a pooled score can hide a single decisive key, and a fixed token budget reveals nothing about how much attention mass is discarded. We present Canopy, which organizes keys into a coarse-to-fine tree rooted at semantic chunks and bounds the attention mass of each node from both sides with ball and channel-range sketches. A bound-guided search opens loose chunks down to kernel tiles and selects tight ones. Canopy runs in two modes: a budget mode at a fixed token cap, and a certified mode that continues until every query provably retains a target mass, tightened by the kernel's exact normalizers. At a 12.5% token cap, budget mode is the most accurate fixed-budget method on LongBench and RULER for Llama-3.1-8B and Qwen2.5-3B, improving RULER-48K by 1.3 points over DHSA, at a lower speedup ($1.48\times$ versus $1.74\times$). Certified mode stays within 0.3 points of dense attention with a per-row guarantee but needs 94% of query--key pairs, whereas the search path reaches the target at far lower density: the cost of the guarantee lies in loose bounds.

---


### 335. [One Rollout Is Enough: Offline On-Policy Distillation for Vision-Language Models](https://arxiv.org/abs/2612.21623)

**<font color=#1a73e8>作者：</font>** Chunze Yang, Yutong Luo, Qidong Liu 等 13 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> On-policy distillation (OPD) improves small vision-language models (VLMs) on multimodal reasoning by scoring student-generated rollouts, and visual OPD methods further contrast original and degraded views to upweight visually critical tokens. However, both paradigms regenerate and score complete reasoning chains online at every step, making autoregressive rollout generation a major training bottleneck. Moving OPD offline by caching initial-student rollouts once eliminates repeated generation, but removes the online resampling required by scalar visual reweighting. Without resampling, suppressing a cached visual mistake shifts freed probability toward the student's own runner-up error, whereas caching full vocabulary distributions everywhere is storage-prohibitive. We introduce R$^3$-OPD, a one-rollout offline OPD framework built on the insight that one rollout already aligns on-policy prefixes, so explicitly redirecting only sparse visually sensitive tokens replaces online resampling. Given one cached rollout per input, Reread runs a training-free counterfactual pass with amplified image attention to locate lexical positions with the largest full-distribution shift; Redirect compresses the rereading distribution at those positions into a six-event target specifying explicit visual alternatives; and Reuse unloads the teacher to train the student offline across epochs with zero inference overhead. Across ten math reasoning and visual understanding benchmarks and 4B-32B teachers, R$^3$-OPD achieves the highest accuracy on every benchmark while cutting training GPU hours by $10.5\times$-$11.7\times$ over online visual OPD. Code is available at this https URL.

---


### 336. [SWE-KERNEL-BENCH: A Live Benchmark for GPU Kernel Generation](https://arxiv.org/abs/2612.21630)

**<font color=#1a73e8>作者：</font>** Matan Orbach, Yoav Kantor, Ariel Gera 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We introduce SWE-KERNEL-BENCH, a live GPU kernel optimization benchmark that is periodically refreshed with new tasks derived from performance improvements merged into widely used open-source repositories. Its automated pipeline converts merged pull requests into tasks, each pairing an unoptimized source implementation with the corresponding maintainer-reviewed and shipped gold implementation. The benchmark evaluates whether coding agents can attain this performance target while preserving correctness. The first release contains 160 tasks from 10 production repositories and spans CUDA and Triton. Evaluating the benchmark on NVIDIA H100 with eight contemporary agentic systems shows that the best-performing system produces correct kernels for 92% of tasks, yet matches or exceeds gold performance on only 58%, revealing substantial headroom in real-world GPU kernel optimization. SWE-KERNEL-BENCH is available at this https URL.

---


### 337. [VIC-HTN: Verifiable Intent Compilation with LLMs as Untrusted Parsers](https://arxiv.org/abs/2612.21640)

**<font color=#1a73e8>作者：</font>** Hong Kang, Eric Wang, Oguzhan Baser 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language model (LLM) agents increasingly turn natural-language requests into real-world actions, where a single hallucinated field can cause irreversible loss. We study this problem in decentralized finance (DeFi), a high-stakes domain where every transaction can be replayed deterministically. We introduce VIC-HTN (Verifiable Intent Compilation via Hierarchical Task Networks), a neuro-symbolic compiler that restricts the LLM to an untrusted parser emitting only a typed intent. A deterministic envelope then completes missing fields, plans hierarchically, and grounds execution-critical parameters from a trusted registry and pinned chain state. It checks constraints and abstains on ambiguous or infeasible requests. We also introduce RIVET, a benchmark of 4,300 episodes grounded in real, replay-verified transactions, including 300 mined multi-step composites. Across nine parsers spanning 4B-effective to 284B parameters, VIC-HTN improves transaction-argument correctness by 9.6-35.1 percentage points over each model's strongest LLM-only baseline. Deterministic completion fills in or asks for unstated values, and its effect alone outweighs the 12.3-point accuracy spread across model sizes. In paired-world tests with constructed infeasible states, VIC-HTN executes 0 of 396 infeasible requests and refuses none of the 396 feasible controls at planning.

---


### 338. [RTP: Recall Then Prune for the Recall-Interference Paradox in High-Resolution MLLMs](https://arxiv.org/abs/2612.21645)

**<font color=#1a73e8>作者：</font>** Enzhao Li, Xing Wang, Yan Kou 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Fine-grained reasoning in high-resolution images requires multimodal large language models (MLLMs) to locate small, question-relevant regions without overwhelming the final decoder. When a single relevance threshold controls both region discovery and crop selection, recovering more evidence also admits additional visual content. Threshold sweeps and fixed-evidence experiments reveal a recall-interference trade-off: restrictive selection can miss relevant regions, whereas permissive selection can introduce redundant or irrelevant crops that reduce answer accuracy. We call this the recall-interference paradox and propose RTP (Recall Then Prune), a training-free two-stage method for frozen white-box MLLMs. Hidden-State-Assisted Recall (HSAR) combines purified role-conditioned attention with multi-layer hidden-state similarity to recover regions missed by attention alone. Posterior-Sufficient Pruning (PSP) scores each crop in isolation and selects the smallest subset satisfying a joint evidence criterion under a finite-witness model. In our evaluation, RTP improves overall accuracy over HiDe in all nine backbone-benchmark settings on V* and HR-Bench at 4K/8K, and fixed presets transfer to the evaluated multiple-choice subsets of ZoomBench and TreeBench. With Qwen3-VL-8B, RTP reaches 95.3% on V*, 82.8% on HR-Bench-4K, and 81.5% on HR-Bench-8K, improving direct answering by 12.0, 5.6, and 8.9 percentage points, respectively. On V*, PSP removes 45.9%-70.0% of HSAR crops before final decoding. Fixed-evidence interventions further show that pruning recovers accuracy even when the target crops are already available.

---


### 339. [RoAR: Robust Test-Time Refinement with Unknown Priors for Vision-Language Models](https://arxiv.org/abs/2612.21646)

**<font color=#1a73e8>作者：</font>** DoYoung Kim, Changkyu Choi, Adín Ramírez Rivera 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Test-time adaptation improves the zero-shot predictions of vision-language models using only the unlabeled test pool, and its gains are measured on pools whose priors are fixed: classes are roughly balanced, every class in the label set is present, and every image belongs to the label set. A deployed model receives a pool whose priors are unknown. We show that strong gains on the original benchmark pools need not persist when their class composition changes. The strongest evaluated baseline on the original pools falls below zero-shot in mean accuracy at the strongest tested level of class imbalance, class absence, and open-set contamination. We release an evaluation protocol that turns the class composition of a test pool into controlled prior axes, and we propose RoAR (Robust Anchored Refinement), a transductive test-time refinement for pools with unknown priors. It pairs a vision-language model with a self-supervised encoder, screens potentially unknown images before aggregation, and holds a selectively reweighted zero-shot anchor fixed during refinement. In two-view pooling, anchor confidence sets the total prototype exponent, while geometric scores determine the relative weights of the prototype views. With a single configuration shared across all datasets and prior settings, RoAR matches the strongest existing method on the original pools, improving over zero-shot by 7.7 percentage points on ImageNet and ten cross-domain datasets. Under severe class imbalance or absent classes, where that method drops below zero-shot, RoAR outperforms it by about 8 percentage points.

---


### 340. [Good Sources or Good Matches: Disentangling Source Quality in Language Model Transfer](https://arxiv.org/abs/2612.21670)

**<font color=#1a73e8>作者：</font>** Yichen Xu, Shan Dai, Yuyang Liang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Data valuation asks what a dataset is worth for training. Existing methods either value data for one target, which needs that target's data, or by the data's own properties, regardless of the tasks it will serve. Neither tells whether a dataset helps many tasks or only tasks like its own, which decides whether it can be valued once or must be valued again for every new task. We call these general value and matched value and measure both. Following the cross-task generalization protocol, we train a model on each dataset, evaluate it on the other tasks, and fit one score per dataset with HodgeRank. This score is general value, the task-specific remainder is matched value, and the source share is the part of the asymmetry between tasks, how much more one task helps another than the reverse, that general value explains. We test this on 15 text and 28 math datasets with four models each. Records, the general values measured on past tasks, rank datasets for a held-out task with weighted rank correlation 0.38 on text and 0.56 on math (four-model means), against at most 0.24 and 0.28 for any baseline, including methods that see the target. If the share is low, a switch falls back to label overlap, which matches datasets by shared label names, and across text models it gains 14.9 points over random and significantly beats every baseline (p <= 0.024). The same records pick good two-dataset mixtures, and a pilot model with a fifth of the parameters, or runs stopped at a tenth of their length, give nearly the same general values.

---


### 341. [M$^2$-Merge: Modality-Compatible Expert Merging for Multimodal Mixture-of-Experts Models](https://arxiv.org/abs/2612.21671)

**<font color=#1a73e8>作者：</font>** Lin Li, Jiajun Yu, Yan Wang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Sparse activation lets multimodal Mixture-of-Experts (MoE) models compute with only a few experts per token, yet deployment still requires storing and keeping the full expert table resident in memory. Training-free expert merging addresses this bottleneck by consolidating redundant experts. Existing methods usually estimate redundancy from a single modality-agnostic token pool. We find that pooling text and visual tokens can obscure modality-specific expert roles: experts essential to the smaller population can receive diluted scores, and two experts can appear interchangeable while disagreeing on an entire population. We present M$^2$-Merge, a training-free framework that keeps modalities separate throughout merging: a unified modality-conditioned evidence framework profiles each expert, reserves protected merge centers for modality-specific and shared roles under a fixed budget, and scores candidate merges by agreement measured on each population separately. Grouped experts are then fused after neuron-permutation alignment in a low-rank subspace anchored to the center, and contracting the router to the centers yields a standard, physically smaller checkpoint. Experiments on Kimi-VL-A3B-Instruct and DeepSeek-VL2-Tiny show that this modality-conditioned consolidation consistently improves the accuracy-compression trade-off over training-free expert-merging baselines. At 75% expert reduction, M$^2$-Merge retains substantially more original performance than the strongest baseline while reducing peak memory by 51.8% and improving decoding throughput by $1.74\times$.

---


### 342. [A Neuro-Symbolic Architecture for Safe and Feasible Self-Recovery in Multi-Agent Manufacturing Systems](https://arxiv.org/abs/2612.21679)

**<font color=#1a73e8>作者：</font>** Jonghan Lim, Shih-Jie Shih, Jiabao Zhao 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> With the growing demand for individualized products, manufacturers face a wider range of product requirements and operating conditions on the shop floor. This variety makes disruptions more challenging to anticipate and limits the use of predefined recovery plans. Multi-agent manufacturing systems, where software agents coordinate production tasks, offer flexibility by reassigning work among available resources. However, their recovery plans remain bounded by the actions defined in the plant model, even when resources have the capabilities needed for recovery. To address these challenges, we propose a neuro-symbolic framework that expands recovery options beyond the predefined plant model. The framework uses a large language model to propose recovery actions and verifies their safety and feasibility through symbolic validation. Case studies involving four unexpected disruptions showed that resource capabilities can be used in new ways to restore a path to nominal production. The framework produced valid recovery sequences in 96% of attempts, compared with 29% without symbolic validation. We demonstrated that selected recovery sequences could be converted into executable programs that run successfully in a simulated manufacturing environment.

---


### 343. [I2R-Bench: How Far Are LLM-Driven AutoPT Systems Across the Penetration-Testing Lifecycle?](https://arxiv.org/abs/2612.21683)

**<font color=#1a73e8>作者：</font>** Yichen Chen, Renyang Liu, Gelei Deng 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> LLM-based agents have advanced automated vulnerability assessment and penetration testing, yet their performance relative to human experts across the full testing life-cycle remains unclear. Existing benchmarks offer limited lifecycle coverage and evaluation fidelity: some rely on isolated CTF challenges, others assess only selected stages, and many use scoring methods poorly matched to task outputs. We introduce I2R-Bench, a lifecycle-aligned benchmark spanning In-Vitro and Real-World scenarios, eight stages, and 101 subtasks. In-Vitro covers Teaching and CTF-Jeopardy; Real-World covers Reconnaissance, Pre-Exploitation, Post-Exploitation, Vulnerability Prioritization, Defense Avoidance, and Zero-Day Discovery. To assess heterogeneous outputs, I2R-Bench employs stage-specific metrics, including Tversky similarity for reconnaissance, NDCG for vulnerability prioritization, and CVSS-Weighted Dynamic Normalization for difficulty-aware CVE exploitation. We evaluate 27 subjects, including seven Basic LLMs and five mainstream AutoPT systems paired with four backbones, on 2,727 tasks. AutoPT systems do not consistently outperform their underlying LLMs; orchestration can constrain rather than enhance backbone capabilities. Key weaknesses persist in multi-step attack progression, defense robustness, and zero-day discovery, with common failures including hallucinated exploitation success and ineffective recovery loops. Unlike evaluations that reward intermediate actions without checking their effects, the benchmark emphasizes whether systems produce valid, task-relevant outcomes. This design enables comparisons across stages while preserving the demands of workflows. Our findings suggest that current AutoPT systems cannot replace human penetration testers and highlight the need for reliable outcome verification, recovery reasoning, and multi-stage orchestration. I2R-Bench will be publicly released.

---


### 344. [Decoupling Question Selection from Coordinate Decoding in Language-Based 3D Localization](https://arxiv.org/abs/2612.21687)

**<font color=#1a73e8>作者：</font>** Shuhan Dong, Ruotong Xu, Zhenyu Li  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> In language-based 3D localization, returning the center of the correct map cell often suffices for a hit. This shortcut and differences in how systems decode coordinates from answers make it difficult to assess the value of follow-up questions. To isolate the contribution of question selection, we hold retrieval fixed, replay identical dialogues across decoders, and compare questioning policies with a shared Bayesian decoder. We propose Val-Gated C2F, a coarse-to-fine policy that first maximizes expected information gain and then maximizes the expected increase in hit probability. In simulations across five benchmarks, C2F outperformed the static baseline on all 81 fixed retrieval rankings. On 200 outdoor queries, a fine-tuned vision-language model predicted only five distinct local offsets. Replaying its dialogues with Bayesian decoding raised five-meter accuracy from 17.5% to 41.0% using the same scene summaries and to 48.0% with full map geometry. Under the same prior and decoder, the difference between C2F and pure information gain was not statistically significant (57.0% vs. 54.5%, p = 0.424). These results show that decoding alone can yield substantial gains. Benchmarks should compare questioning policies with a common decoder and report accuracy separately for cases where predicting the cell center would fail.

---


### 345. [Sparse-Probe Activation Steering for Capability-Preserving Sycophancy Mitigation in LLMs](https://arxiv.org/abs/2612.21710)

**<font color=#1a73e8>作者：</font>** Yangfu Zhu, Hang Feng, Pengpeng Zhou 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Sycophancy is a tendency of Large Language Models (LLMs) to cater to users at the expense of truthfulness. LLM activation steering is emerging as a prominent sycophancy-mitigation approach that modifies internal activations at inference time. Yet due to superposition and polysemanticity of neurons in LLMs, sycophancy and capabilities-relevant signals can overlap in the same activation components, so suppressing sycophancy by activation steering inevitably disrupts other task-relevant representations. In this paper, we propose the Sparse-Probe Activation Steering (SPAS) LLMs inference framework for token-grained sycophancy intervention. First, SPAS constructs behavior-controlled pairs of sycophantic and non-sycophantic trajectories and extracts their internal activations. Second, internal activations are used to train a $K$-sparse probe to precisely localize sycophancy-related features to a sparse subset of activation dimensions. Then, selecting the most predictive $K$ dimensions constitutes an NP-hard combinatorial optimization problem. SPAS iteratively retains dimensions with the largest probe coefficients and identifies a sparse support. By employing sparsity as an inductive bias, the probe preferentially localizes dimensions most relevant to sycophancy, reducing intervention on general capabilities-relevant representations during steering. Experiments across five LLMs and three interaction formats show that SPAS achieves the highest truthfulness and Sycophancy-Capability Balance (SCB) scores on every backbone.

---


### 346. [Reusing Sparse Attention Routes Across Depth and Position with Hashed Challengers](https://arxiv.org/abs/2612.21712)

**<font color=#1a73e8>作者：</font>** Zeyu Zhang, Wenhao Chen, Jianping Hao 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Dynamic sparse attention routes each query block to a few key chunks, and the router recomputes a full query--chunk score matrix at every layer even though routes change little across layers and adjacent query blocks. Reusing a route is cheap; deciding when it is wrong is not, because the chunk that should replace a route member can be any unscored chunk. We present Baton, which relays routes from the previous layer and the previous query block and finds challengers with sign-random-projection sketches: a norm-augmentation turns the routing score into a cosine, and a threshold set by the exactly scored candidates admits every chunk that could enter the route. The new route is the exact top-$k$ over a small candidate set, and we prove that it equals the full route with probability at least $1-k\,e^{-2Bt^2}$ for $B$ sketch bits and margin $t$. On Qwen2.5-7B with DHSA routing, Baton matches the full route in 99.998% of cells while scoring 11% of chunks per relayed cell, keeps RULER, needle retrieval, and LongBench scores unchanged, and speeds up routing by $1.86\times$ and time to first token by 12% at 128K tokens; at 32K and below, sketch construction outweighs the savings.

---


### 347. [CLUE-ReID: Benchmarking Investigative Person Re-Identification with Agentic Deep Search](https://arxiv.org/abs/2612.21718)

**<font color=#1a73e8>作者：</font>** Yutong Yang, Wenxuan Wang, Shuo Liu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Person Re-Identification (ReID) plays a vital role in intelligent surveillance by matching individuals across non-overlapping cameras. However, existing paradigms typically assume that targets can be directly specified via visual descriptions or progressively clarified through user interactions, leaving real-world investigations involving indirectly specified individuals largely unexplored. To bridge this gap, we formulate Investigative ReID, a new task paradigm aiming to identify and spatiotemporally localize targets from indirect clues (e.g., associated individuals, activities, or events) across multi-camera videos. Clearly, this task goes beyond direct visual matching, requiring agentic deep search to autonomously explore vast footage, link fragmented clues, and reason over interpersonal interactions. For systematic evaluation, we construct CLUE-ReID, a dedicated benchmark spanning three representative scenarios: Observation Integration, Association Tracing, and Event Backtracking. To ensure search efficiency and contextual fidelity during long-horizon deep search, we further propose a simple yet effective execution environment, termed Traceable Visual Harness (TVH). In brief, TVH equips Multimodal Large Language Models (MLLMs) with a hierarchical visual index, an agent toolset, and visual memory for traceable evidence retention. Extensive evaluations on CLUE-ReID demonstrate that both ReID-oriented models and frontier MLLM agents fall short, underscoring a substantial capability gap in performing Investigative ReID. The code and benchmark will be released upon acceptance.

---


### 348. [Bidirectional Adaptation for CLIP-Based Class-Incremental Learning](https://arxiv.org/abs/2612.21723)

**<font color=#1a73e8>作者：</font>** Chang-Heng Yi, Da-Wei Zhou  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Class-incremental learning (CIL) requires a model to recognize emerging classes without forgetting previously learned ones. Vision-language models such as CLIP provide a promising foundation for CIL because large-scale pretraining yields transferable visual and semantic representations. To enhance the continual learning ability of CLIP, existing methods often adapt only one modality or optimize the two modalities independently. However, we find that textual features are relatively compact, whereas visual features exhibit greater variation. Ignoring this distributional discrepancy can result in insufficiently coordinated adaptation, leading to cross-modal mismatch and aggravating forgetting during incremental learning. We therefore propose BiDA, adapting the two branches in different yet coordinated ways. By enriching the textual input with visual information, we obtain more reliable textual representations. We further utilize the refined textual representations to adjust the visual feature distribution. Since continual updates may disrupt the established cross-modal interactions, we employ gradient projection to preserve the responses of the shared cross-modal mappings on retained historical subspaces. Extensive experiments across nine CIL benchmarks demonstrate that BiDA achieves state-of-the-art performance.

---


### 349. [Dual Stream Visual Perception for High-Frame-Rate Video Understanding](https://arxiv.org/abs/2612.21727)

**<font color=#1a73e8>作者：</font>** Yixuan Li, Guangzhi Sun, Zhonghao Zhai 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Mainstream Video Large Language Models (Video-LLMs) rely on a single static image-semantic visual encoder paired with sparse frame sampling. While effective for general scene comprehension, this single-stream paradigm fundamentally struggles with high-frame-rate video understanding: static semantic encoders lack native temporal modeling and remain insensitive to rapid, fine-grained variations even with denser sampling, whereas native video encoders capture continuous dynamics but lack high-level semantic representations. In contrast, the human visual system naturally resolves this tension through two complementary pathways: the ventral pathway for semantic recognition and the dorsal pathway for motion and action perception. Inspired by this biological mechanism, we propose Dual Stream Visual Perception for Video-LLMs, which complements the low-frame-rate semantic ventral stream with a high-frame-rate dorsal stream that captures fine-grained motion and lip dynamics, interleaving both streams along the temporal axis. Extensive experiments demonstrate that our framework achieves mutual reinforcement across general video comprehension, fine-grained action recognition, and lip reading, while exhibiting functional specialization and cooperative behaviors that closely mirror the human visual system.

---


### 350. [ConceptAttack: Concept-Wise Optimization for Black-Box Adversarial Attacks on Large Vision-Language Models](https://arxiv.org/abs/2612.21740)

**<font color=#1a73e8>作者：</font>** Xulin Chen, Rémi A. Chou  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Targeted adversarial attacks on Large Vision-Language Models (LVLMs) remain challenging because the target text typically consists of multiple complementary semantic concepts, such as objects and actions (or states). Existing transfer-based attacks, however, optimize perturbations at the image or crop granularity, creating an optimization granularity mismatch between the compositional attack objective and the optimization units. To address this limitation, we propose ConceptAttack, a novel black-box adversarial attack framework that reformulates targeted attacks as concept-wise optimization. Specifically, ConceptAttack decomposes the attack objective into complementary semantic concepts and realizes concept-wise optimization through three components: Uncertainty-Aware Concept Localization (UCL), which maintains multiple candidate localization hypotheses for stochastic optimization; Concept-Guided Perturbation Gating (CPG), which allocates perturbation optimization to concept-relevant regions; and Concept-Guided Non-Uniform Resampling (CNR), which enables context-preserving multi-scale concept optimization through concept-conditioned sampling-density modulation. Extensive experiments on multiple open-source and commercial LVLMs demonstrate that ConceptAttack consistently outperforms state-of-the-art black-box attack methods. Comprehensive ablation studies further verify the effectiveness of each proposed component and validate the proposed concept-wise optimization paradigm.

---


> [!TIP]
> 当前位于：**301-350**（第 7/10 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | **301-350** | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-486](./part-10.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
