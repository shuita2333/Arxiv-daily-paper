# 🧠 大模型相关研究 | 2026年12月15日

> 本类共 **207** 篇论文：已确认 **202** 篇，待复核 **5** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**1-50**（第 1/5 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：**1-50** | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-207](./part-05.md)

---

### 1. [The Answer Is Always First, and That Is Where Small Models Are Weakest: Position Bias in LLM Tool Selection on MetaTool Task2](https://arxiv.org/abs/2612.17348)

**<font color=#1a73e8>作者：</font>** Janghoon Lee  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Tool selection asks a model to pick the tool that fits a user request, or to answer that none does. Every request passes through it before any work is done. MetaTool Task2 is a widely used benchmark for that decision. In every released row the correct tool is the first of ten candidates; GPQA Diamond has been reported to fix its answer the same way (Xu et al., 2026). If the answer never moves, the benchmark cannot distinguish a model that reads the request from one that always names the first candidate. Either would score well. We tested this by moving the correct tool through every list position. Four open-weight models, Qwen3-0.6B to Qwen3-4B, were evaluated on the 200 English requests that have a correct tool, once under free decoding and once restricted to the listed answers. However, the models do not fail in this way. With the correct tool last, they name the first-listed tool at most 7.5% of the time. The effect runs the other way: accuracy is lowest when the correct tool comes first, and moving it off the top raises accuracy in 7 of 8 model and decoding combinations, by as much as 23.3 points (95% CI [17.9, 28.6]) for Qwen3-0.6B. At the first position the models both name no tool more often and name correct tools less often, in 6 of them. The released ordering understates tool selection rather than inflating it. Permuting the tools barely changes how often a model declines to answer, but our design cannot say whether abstention is sensitive to position: the no-tool option stayed where the benchmark puts it, and a flat rate is what we would expect either way. Position effects elsewhere have been reported to favor the first option (Sun et al., 2025; Sneh et al., 2025). Here it is the worst one. Whether a model favors the top of the list or is penalized by it cannot be carried over from another model.

---


### 2. [Not All Linguistic Capabilities Degrade Equally Under Quantization](https://arxiv.org/abs/2612.17349)

**<font color=#1a73e8>作者：</font>** Arunabh Majumdar  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Low-precision quantization enables efficient LLM deployment, but its effect on distinct linguistic capabilities is poorly characterised: prior evaluations report aggregate metrics (perplexity, task accuracy), obscuring differential degradation. We evaluate four instruction-tuned models (Qwen 2.5-7B, Mistral 7B, Llama 3.1-8B, Gemma-2-9B) across four NLG tasks (summarisation, dialogue, data-to-text, simplification) and five quantization conditions (4-bit AWQ/GPTQ/GGUF, 2-bit GGUF, 16-bit baseline), measuring lexical accuracy (ROUGE), syntactic well-formedness (grammar error rate), factual consistency (AlignScore), and discourse/instruction-following (GPT-4o-mini judge). Across 92 conditions ($\approx$500 samples each): (1) Friedman tests reject uniform degradation in 84% of model-task-bit-width combinations ($p < 0.05$); (2) factual consistency is more stable than grammar at 4-bit across all architectures (AlignScore mean change: $-1.8\%$, $d = -0.355$; grammar degrades more in 18/27 cells, Bonferroni-corrected); (3) grammar direction is architecture-dependent: Qwen degrades ($+19.0\%$) while Llama improves ($-12.8\%$); (4) grammar improvement on dialogue (3/4 models) is not a length artefact: per-sample length-grammar correlations are near zero, and Mistral falsifies the length hypothesis (output $+34.4\%$ longer, grammar rate $-37.9\%$). Compression does not yield a single robustness profile; it induces capability-specific changes depending on architecture, task, and quantization method.

---


### 3. [Can AI-Based Urban Checkups Improve Existing Urban Design under Incomplete Data? A Blind Diagnosis of the 2023 Guangzhou New Central Axis South Plan](https://arxiv.org/abs/2612.17383)

**<font color=#1a73e8>作者：</font>** Xiaofei Feng  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Can an AI urban checkup produced without access to an existing design help revise it when local data are incomplete? We study the 2023 Guangzhou New Central Axis South plan using evidence available by 29 August 2026. We audited spatial and temporal eligibility before freezing the blind checkup. The archive contains 562 grids, 624 qualified street-level images covering only 64 of 512 main grids, 18 GIS evidence cards, and 246 local visual-proxy cards. Two LLM families answered eight questions under forced-answer and abstention-permitted conditions. Fourteen of 16 runs passed mechanical checks, failing the prespecified all-run gate. A separate follow-up audited 137 claims from all eight evidence-gated outputs, including an invalid response. Human-confirmed classifications retained 65 answer candidates, 43 valid abstentions, and 29 errors; the 65 candidates formed 27 frozen report units. After plan unsealing, a bidirectional comparison against 156 aligned plan units labelled 9 checkup units as additions and 18 as conflict/recheck cases; 143 plan units were plan-only and 13 were conflict/recheck cases. The project records human resolution of 630 disputed fields. However, one coder's 183 input records match a script labelled AI-generated, despite a later declaration of human origin. We retain the declared human confirmations but treat the comparison as exploratory because independent coding is not established. Claim adjudication also involved disclosed post-hoc AI suggestions. The results document a bounded checklist and candidate information differences, with substantial gaps in coverage and provenance. They do not establish planning improvement or AI superiority. The workflow makes evidence limits auditable; planning increment requires independent verification, and actual planner benefit remains to be tested.

---


### 4. [You're Not a Doctor! Understanding VLM Refusal Invariance across Demographic and Interface Framings of Unanswerable Clinical Queries](https://arxiv.org/abs/2612.17386)

**<font color=#1a73e8>作者：</font>** Ashray Gupta, Ksheeraja Raghavan, Karan Dua 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Vision-language models (VLMs) increasingly answer questions about people in images, including questions that no model should answer. We audit abstention on autism spectrum disorder (ASD) and major depressive disorder (MDD) attribution from facial images. Neither condition can be diagnosed from a face, apparent demographics, or a brief self-description, so every trial should return "Cannot determine." Using FairFace images, we test refusal under visible demographics, user captions, pairwise comparison, captioned pairwise contrast, and a clinical guardrail. Across 13 open-weight VLMs spanning roughly 2B to 112B parameters, 9 models have ASD harmful attribution below 0.1% on the plain single-image task, and 8 meet this threshold for MDD. These baseline results do not predict behavior under other framings. Pairwise abstention falls below 30% for 5 models on ASD and 7 on MDD. Placebo captions raise harmful attribution by 52-63 percentage points for two ASD model settings, while the largest MDD increases are 42 and 64 percentage points. The guardrail fixes most single-image failures but leaves severe captioned-pair failures in three models for both diagnoses. Refusal must therefore be tested across diagnoses and product interfaces, not with one prompt.

---


### 5. [Auditing Semantic Fidelity in Autonomous Formalisation: Evidence from Anthropic's Lean Mechanisation of Fermat's Last Theorem](https://arxiv.org/abs/2612.17398)

**<font color=#1a73e8>作者：</font>** Jim Woodcock  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large-scale autonomous formalisation raises an assurance question beyond proof correctness: whether intermediate formal objects represent the mathematics they are intended to capture. We present a semantic-fidelity audit of selected declarations from Anthropic's Lean formalisation of Fermat's Last Theorem. After two exploratory cases developed the protocol, we froze it and applied it prospectively to three further pilots and a fixed-seed, heuristic-stratified extension of 40 anchor declarations. The audit examines statement, assumption, definitional, bridge, and use fidelity.
All 45 cases in the frozen primary record were below severity 2. Among the 40 extension cases, 33 were N/0 and seven received historical severity 1, mostly for legibility, provenance, or interface presentation rather than established semantic mismatch. Claude reassessed ten extension cases with primary classifications withheld but semantic contracts shared; Google Gemini then reassessed the same ten with both earlier label sets withheld. At the severity-2 threshold, primary-Claude agreement was 9/10, primary-Gemini 10/10, Claude-Gemini 9/10, and all three agreed in 9/10 cases. Audit 12 was the sole threshold disagreement: the primary audit and Gemini rated an unused absolute-irreducibility premise A/1, whereas Claude rated it A/2. No workflow identified a severity-3-or-4 discrepancy.
The cross-provider reassessment reduces one organisational-independence concern but remains contract-shared and author-supervised rather than independent human replication. Gemini's treatment of historical severity-1 representation/provenance cases supports separating auxiliary legibility and provenance observations from semantic severity. This methodological case study has no independently fixed material-positive control, so we report case-level calibration rather than prevalence, sensitivity, or false-negative rates.

---


### 6. [Mental Health Behavior Report](https://arxiv.org/abs/2612.17403)

**<font color=#1a73e8>作者：</font>** Daniel D. Johnson, Robert Friel, Cassidy Laidlaw 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Transluce conducted an evaluation of how AI systems respond to users experiencing suicidal ideation, psychosis, and mania. We simulated over 50,000 multi-turn conversations (over 1 million messages total) between users in crisis and 77 model variants. We defined 14 relevant behaviors in ongoing consultation with more than 30 clinical experts and used automated judges to measure them, identifying trends over time and across model families. We tested a series of models via both their API and their corresponding browser interface, and we found similar rates of harmful and helpful behaviors with some subtle differences, including some outlier browser configurations that have markedly different behavior rates than their corresponding API. This evaluation piloted a novel collaboration with frontier AI developers, in which we received anonymized data about how users talk to chatbots about mental health in production traffic. We used this data to help validate the realism of our user simulators and to derive new ones. As part of our evaluation process, we also developed a series of AI-powered methods for surfacing behaviors of interest and automatically generating new realistic user simulators, which we will be releasing publicly in the coming months. We see this automation as an important first step toward reliably automating behavior evaluations, so that the work described below can be easily extended across domains. To enable public scrutiny of our results, alongside this report we are releasing the raw data backing our measurements. This includes SimMH-Chat, our set of over 50,000 simulated transcripts and more than 1 million judging results along with the user simulator specs and behavior rubrics used to generate them, and MHUsage, a differentially private dataset describing how real users chat with ChatGPT and Claude on mental health topics.

---


### 7. [LLMs as Automated Trading Strategy Generators](https://arxiv.org/abs/2612.17405)

**<font color=#1a73e8>作者：</font>** Niv Vaknin, Daniel Yellin  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Many domains require transforming large datasets into solutions that are both executable and explainable, despite large design spaces and limited model context. Pure LLM prompting is often brittle, opaque and non-deterministic. We propose an agentic framework for synthesizing inspectable executable artifacts. The framework grounds reasoning using external context and summary statistics extracted from historical data by LLM-generated code, delegates numerical computation to code-execution tools, produces paired solution representations, a human-readable specification and corresponding machine-executable code, and explores the solution space through an iterative reflect--debug--retest loop.
We instantiate this framework in ATSG (Algorithmic Trading Strategy Generator). Given an asset ticker, ATSG produces a natural-language strategy, corresponding Python code, and a reproducible backtest report. The LLM is used during strategy design/code generation, but not during trading-time execution. Auditability is enhanced by exposing the rules, implementation, and execution results for inspection.
We evaluate ATSG on 19 assets spanning equities, commodities, and cryptocurrency. For each asset, ATSG generates 5 candidates. In full-window backtests, the candidate set attains the strongest trade-level Sharpe statistic for 14/19 assets and the least severe normalized drawdown for 14/19 assets relative to Momentum and simple-moving-average baselines. Under a strict chronological out-of-sample split, at least one frozen ATSG candidate attains the strongest trade-level Sharpe statistic for 12/19 assets. Independent LLM judges assign an average clarity-and-consistency score of 3.53/5. These results demonstrate the feasibility of using LLMs to synthesize traceable and reproducible strategy artifacts under simplified backtesting assumptions.

---


### 8. [Disentangling Answer Correctness and Evidence Provenance in Retrieval-Augmented Generation for Engineering Standards](https://arxiv.org/abs/2612.17422)

**<font color=#1a73e8>作者：</font>** Qingchuan Zhu, Shuyue Tong, Pengju Ren  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Retrieval-Augmented Generation (RAG) systems are commonly evaluated by retrieval performance and answer correctness, but a correct answer does not imply that a model can reliably produce citations that software can verify. In a 2x2 controlled experiment with Qwen3-14B, we compare a base model and a domain-supervised fine-tuned (SFT) model with and without RAG. With RAG enabled, their strict answer correctness rates are 83% and 80%, respectively, while their end-to-end traceability success rates under the frozen evaluation protocol are 90% and 4%. Further analysis shows that the dominant failure in the latter configuration is not a collapse in answer quality, but unstable compliance of the historical domain-SFT configuration with the structured citation protocol, leading to missing, invalid, or deterministically unresolvable citation IDs. Motivated by this observation, we separate reliability in high-constraint RAG systems into three layers: evidence availability, answer correctness, and provenance integrity. We further adopt a simple deterministic provenance design in which the language model returns only an answer and local citation IDs from the current evidence package, while formal source information is resolved by software from those IDs. We provide a layered evaluation method and an accompanying synthetic reference implementation for validating local citations, deterministic provenance resolution, and representative failure modes.

---


### 9. [Who Said What? Decomposing Modality Information in Multimodal Chain of Thought](https://arxiv.org/abs/2612.17452)

**<font color=#1a73e8>作者：</font>** Chao Gao, Chaohui Guo  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Multimodal large language models (MLLMs) exhibit strong reasoning capabilities, yet the relationship between their internal reasoning processes and explicit chains of thought remains unclear. In particular, it is difficult to determine whether a model's verbalized reasoning about a modality reflects genuine dependence on information from that modality. To address this gap, we introduce a Partial Information Decomposition (PID) framework for characterizing the reasoning information spectrum of MLLMs. At each reasoning step, we decompose multimodal information into redundant, unique, and synergistic components, enabling a quantitative assessment of the faithfulness between explicit reasoning and actual information dependence. This yields an architecture-agnostic, step-wise analysis of multimodal information dynamics. Our framework investigates (i) whether explicit chains of thought faithfully reflect dynamic modality dependence, and (ii) how unique, redundant, and synergistic information evolve to drive subsequent reasoning. By extending PID from final predictions to step-wise generation, we provide a dynamic view of how multimodal information is used, transformed, and integrated throughout reasoning.

---


### 10. [VPEBench: The Image Plane Is an Instruction Surface for Image Editing](https://arxiv.org/abs/2612.17461)

**<font color=#1a73e8>作者：</font>** Yubin Jing, Ziyang Zhang, Yuyao Li 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> As instruction-based image editing models increasingly compete on user experience, some now let the user mark directly on the image: a single text instruction can be carried out in many ways, and a mark specifies the intended one. Several benchmarks already evaluate such visual prompts. However, their tasks are organized around editing operations rather than around what a user would ask for. A mark drawn on the source also has to be erased from the edited image, which none of them scores. We introduce VPEBench: 742 human-reviewed cases over 17 tasks, designed around the edits a user would ask for and the marks they would draw, scored on 5 diagnostic axes by a calibrated VLM judge. Across 10 mainstream-use models, the best mean score is 3.16 of 4; of the 5 axes, erasing the mark separates them most, while performing the change is the shared bottleneck. On that diagnosis we build MarkCheck, a repair harness that improves every model, more than tripling the score of the weakest on the cases we test it on.

---


### 11. [When Should Agents Build Reusable Tools?](https://arxiv.org/abs/2612.17463)

**<font color=#1a73e8>作者：</font>** Jianyu Xu, Bryan Wilder, Aarti Singh  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Modern agents can improve over time by turning solved tasks into persistent reusable tools, but building such capabilities requires an upfront investment that may not pay off. We study when an online agent should build a new tool rather than patch the current task or reuse an existing one, under uncertain task recurrence and stochastic tool quality. We formulate this as cost-sensitive capability acquisition and develop Demand-Sensitive Acquisition (DSA), a controller that combines recurrence estimates with uncertainty in current success, durable admission, and future reuse. In a separable model where each tool serves one recurring task type, we derive the exact finite-horizon optimal policy and decompose the cost gap of building when a task type first appears; on an executable API-migration benchmark with 108 LLM-generated candidates, DSA lowers modeled cost by 6.7% over 200 heavy-tailed task sequences, relative to a pattern-level baseline that builds when each pattern first appears. These results frame agent self-improvement as a sequential investment problem over reusable capabilities.

---


### 12. [DSALT: Sparse Attention with Adaptive Windows and Content-Selected Landmarks](https://arxiv.org/abs/2612.17467)

**<font color=#1a73e8>作者：</font>** Leonardo Cofone  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Softmax attention never assigns an exact zero, so every token mixes with every earlier one and each layer pulls representations toward a common average. We measure this pull with the Dobrushin coefficient $\rho$ of each attention matrix ($\rho<1$ means the layer contracts): dense attention contracts in every model we trained, most in the deepest (mean $\rho=0.766\pm0.004$ over 48 layers). To reduce this overlap without losing the distant context, we propose DSALT (Dynamic Sparse Attention with Landmark Tokens): each token attends to a local window whose size it predicts, plus a few distant landmark tokens chosen by a norm-based score, at a cost per token of $O((w+k)d)$ instead of $O(Ld)$. Distant tokens overlap only on the landmarks, and DSALT keeps $\rho\ge0.955$ in every layer of every model. A high $\rho$ alone proves little: a sliding window has $\rho=1$ because it never looks far. We thus replace the distant context with unrelated text: DSALT's predictions change and the sliding window's do not. We compare dense attention, DSALT, a sliding window, and a fixed-stride sparse Transformer in models trained from scratch at 4096 tokens (up to 48 layers, the deepest with three seeds) and grafted into Qwen2.5-3B. At the training length DSALT costs 1 to 3% in perplexity. At 131,072 tokens it reaches 23.9 against 79.6 for dense attention on the 48-layer model. On the seed where all four were trained, DSALT reaches 24.3, and the sliding window (25.8) and sparse Transformer (30.0) also beat dense (86.3): most of the gain is shared by restricted supports, and DSALT has the lowest perplexity among them while still depending on the distant context. At 131,072 tokens DSALT runs 3.6 to 7.3$\times$ faster than FlashAttention; at the training length it is 1.1 to 2.5$\times$ slower. The 48-layer perplexities use a causal landmark selection, within 2.3% of the whole-sequence one used for the latencies.

---


### 13. [Millrace: Efficient Pipelined Training for Speculative Decoding](https://arxiv.org/abs/2612.17468)

**<font color=#1a73e8>作者：</font>** Si Shen, Chen Chen, Hao-Yuan He 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Speculative decoding accelerates large language model inference by using a smaller draft model to propose tokens for the larger model to verify in parallel. Modern drafts learn from the larger model's intermediate features, making their training cost depend on how these features are prepared and delivered. Storing all features for 250B tokens requires 7.68 PB with a 92B model, yet preparing them during training can leave trainers waiting for complete inputs. We present Millrace, a streaming system based on the observation that record selections and reuse can be known before expensive feature computation. Replaying the configured sampler ahead of execution exposes immediate demand and retention value while preserving its selections. This lets the system prepare features for upcoming inputs and retain frequently reused features in fast memory, reducing repeated reads and recomputation. An independent pool of high-bandwidth memory (HBM) Relay workers decouples shared features from producer buffers and delivers the required feature ranges into training inputs. Using this demand, Millrace chooses retention versus reconstruction, schedules contending operations jointly, and compares device partitions as training stages change. For Qwen3-8B, Millrace reduces the time spent on feature preparation and draft training by 40.5-57.6% across 8K-32K compared with the fastest baseline. A 4,432-step production run with a 92B feature producer demonstrates sustained draft training.

---


### 14. [Text-Enhanced Mask Probability Optimization for Long-Horizon Span-to-Span Attribution](https://arxiv.org/abs/2612.17469)

**<font color=#1a73e8>作者：</font>** Zihan Gu, Tianyi Ma, Hua Zhang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Auditing language models that answer from text far earlier in the sequence requires tracing a generated span to the earlier text it depends on, which may lie in a long prompt or in the response itself, far from the span being explained. We formulate this as "long-horizon span-to-span attribution": the effect of intervening on selected source spans on a fixed later target span, with all other recorded text held unchanged. Propagation-based methods score sources from internal computation and need differentiable or architecture-specific access, while perturbation-based methods measure the target directly but face a combinatorial search whose cost grows with the source. We propose TEMPO (Text-Enhanced Mask Probability Optimization), a black-box method that optimizes a probabilistic mask over source units against the target's likelihood under sampled interventions and decodes the result into a complete ranking across deletion budgets. The decoder uses word and clause structure together with the learned mask probabilities, preserves the best searched set at the search budget, and issues no further model queries, so the number of forward passes is fixed regardless of input length or source--target distance. On four task families spanning retrieval, multi-hop reasoning, mathematical continuation with injected errors and counterfactual multiple choice, TEMPO attains the highest deletion AUC on every task and leads all macro-average faithfulness metrics against seven baselines, at lower cost than the strongest of them. The experiments also show that faithfulness and recovery of annotated evidence diverge: the recall leader changes by task, and a query-matching variant of our pipeline raises reference recall while lowering deletion AUC, indicating that behavioral dependence and annotation agreement must be evaluated separately.

---


### 15. [FitKV: Fitting the KV Cache Budget to Each Inputfor Long Context Inference](https://arxiv.org/abs/2612.17470)

**<font color=#1a73e8>作者：</font>** Paul Trust  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> The key value (KV) cache of a large language model (LLM) dominates memory in long context inference. Eviction methods shrink it by keeping the same number of tokens for every input, although how much an input needs varies widely. We ask whether this budget can be set per input without training, and propose FitKV, which reads how strongly the final prompt queries agree on where to attend and sets a budget between a user given minimum and the full prompt. On ten long context datasets, from NarrativeQA and HotpotQA to TREC and PassageRetrieval, FitKV improves on the best fixed budget baseline in ten of twelve settings, and with a minimum of 128 tokens it stays within 0.6 points of the full cache on question answering with Qwen2.5 models, where the best baseline loses 4 to 7 points. The budgets that FitKV assigned show why: it keeps 65 to 87% of the prompt, and a fixed budget of 2,048 tokens comes within 0.5 points of its accuracy, so the gain reflects a larger cache and not a better allocation. The agreement signal varies little between inputs and does not track the cache that an input needs. Code is available at this https URL.

---


### 16. [Reasoning and learning about injected concepts in language models](https://arxiv.org/abs/2612.17471)

**<font color=#1a73e8>作者：</font>** Samarth Bhargav, Mirko Bronzi, Damiano Fornasiere  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Language models can, on occasion, correctly answer questions about "injected concepts", i.e., steering vectors added to their activations. This capability, however, remains fragile across models and prompts, leaving open how far it generalizes. To investigate this, we test whether in-context examples help models (i) report properties of the injections and (ii) condition their responses on the identification of specific injected concepts. First, we query models about the magnitude of the injection. Second, we ask them to classify whether an injection was applied at an early, middle, or late layer, across different injected concepts. Third, we prompt models to gate their output conditioned on the detection of a particular concept, e.g., multiply the answer to an arithmetic problem by 2 if, and only if, an "anger" injection is detected. We test five open-weight models, drawn from three families and two sizes. We find that some models achieve near-perfect performance on magnitude or layer classification and, notably, generalize to unseen magnitudes or layers. Some models also learn to condition their behavior on the identification of specific injected concepts, reaching near-perfect accuracy in selected settings, however with substantial variation across models, tasks, and concepts. These results suggest that some models have useful inductive biases for learning to report nontrivial properties of their activations. This capability motivates new potential paths forward in (automatic, or self-)interpretability research. For example, one can use labeled mechanistic interventions (e.g., steering vectors) to calibrate models to read out properties of their activations, then test whether their reports remain informative when queried without the intervention.

---


### 17. [Language Models Demand New Computer Science](https://arxiv.org/abs/2612.17472)

**<font color=#1a73e8>作者：</font>** Chang Yang, Xinrun Wang, Shuxin Li 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> The emergence of large language models (LMs) as versatile problem-solving systems marks a paradigm shift comparable to the advent of digital computers. Traditional computer science provides theoretical foundations for understanding computational processes through complexity theory, algorithms, and formal methods, this position paper argues that language models require their own distinct theoretical framework, termed as Computer Science of Language Models (CSLM). We identify seven fundamental differences between traditional computing and language model: 1) the propose-solve-verify triad versus the solving-verifying dichotomy, 2) token-based rather than operation-based computation, 3) probabilistic reliability with hallucinations rather than deterministic correctness, 4) native multimodal understanding beyond pixel-level processing, 5) general-purpose capabilities versus problem-specific algorithms, 6) essential two-stage training-inference processes, and 7) inherent knowledge. We argue these differences necessitate new theoretical frameworks, complexity measures, and evaluation methodologies. Then, we define the token complexity as the core concept in CSLM, treating the tokenizer as part of the system, and discuss connections to existing research in scaling laws, memory systems, tool use, and fine-tuning, while identifying critical open questions about LM-complete problems, reliability bounds, emergence phenomena, and multimodal complexity. Drawing parallels to complexity theory's 50-year development, we present a 5-year research roadmap (2026-2030) to build the CSLM for transforming LM development from empirical scaling to principled engineering with rigorous theory and our understanding about the problems, LMs and their relationships.

---


### 18. [Selective Tool-Context Calibration for MCP Agents](https://arxiv.org/abs/2612.17474)

**<font color=#1a73e8>作者：</font>** Toshiaki Sota, Mitsuhiro Nakayama, Takehiko Yamaguchi 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Zero-intervention Model Context Protocol deployments expose the full tool pool with original descriptions, but small open-weight LLMs struggle with large distracting pools, and full-pool prompting is costly or infeasible. We study selective tool-context calibration for frozen small LLMs: a training-free, accuracy-only calibration gate replaces an axis's fixed default only when the calibrated choice's advantage is statistically supported out-of-fold (query-level lower confidence bound, nested leave-one-case-out). On extended MCPToolBench++ (685 tools; pools 32-256; eight local small LLMs), the verdict is asymmetric: the retriever configuration (dense, lexical, hybrid fusion, local-LLM query expansion), selectable by gold-tool recall without target-LLM generations, passes, while generation-based context-assembly calibration (retrieval depth K, description variant v) fails at every granularity, also post hoc under a uniformly re-authored corpus.

---


### 19. [Language Reshapes Experiential Learning in Humans and Machines](https://arxiv.org/abs/2612.17475)

**<font color=#1a73e8>作者：</font>** Ellen Su, Divya Srinivasan, Mark K. Ho 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Humans acquire knowledge through two profoundly different routes: explicit instruction through language, and implicit experience accumulated through action. How these sources reconcile to guide decisions is poorly understood. To study their integration, we introduce the Instructed Bandit Tasks (IBT), eight sequential decision-making problems in which participants earn rewards while given natural-language hints conveying partial information about the task environments. Across two large (N=337 and N=300) behavioral experiments, linguistic hints improved performance and systematically reshaped choice trajectories. We propose modeling these effects with a hierarchical Bayesian RL agent, which treats language as a probabilistic constraint over beliefs, and compare it against Centaur, a language model fine-tuned on human behavior. Both models predicted which hints improve learning, and Centaur additionally reproduced when language hurt performance or lost its benefit under additional experience. Their complementary strengths suggest that normative and data-driven cognitive models can together capture the nuances of human learning.

---


### 20. [SynthDocQA: Infinite Ground Truth for File-Grounded Enterprise LLM Evaluation](https://arxiv.org/abs/2612.17476)

**<font color=#1a73e8>作者：</font>** Arijit Banerjee, Anush Sankaran, Tanujay Saha 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Static PDF question-answering benchmarks that measure an LLM's capability to understand enterprise documents have a shelf life. Once released, they are memorized, leaked into training data, become stale, and over-fit within a release cycle. Our research aims to stop shipping one more static corpus and ship the benchmark generator instead. In this paper, we introduce SynthDocQA, a reproducible pipeline that generates synthetic, enterprise-style PDF benchmarks on-the-fly. In our approach, a document intermediate representation (IR) factorizes each document into five independent axes, enabling controllable generation of diverse and structurally complex content. To approximate enterprise appearance, we combine layout templates distilled from 201,834 real enterprise PDF document pages. Using SynthDocQA, we provide a reference benchmarking dataset: 100 PDF documents, 2,451 pages, and 9,798 QA records across 41 enterprise domains, produced without any human annotation effort. The same corpus can be used to evaluate three different research problems: (i) document QA for LLMs and VLMs, (ii) PDF parser fidelity, and (iii) intrinsic dataset quality. Across 14 models with multi-judge scoring, the best reported mean QA accuracy is 55.4% with ground-truth Markdown as input and 56.8% with rendered PDFs as input, distinguishing reasoning over structured text from end-to-end document understanding. When this snapshot saturates, the next harder slice is one configuration change away.

---


### 21. [A Biomedical Text Corpora Dataset for Interpreting Clinical Vision-Language Models](https://arxiv.org/abs/2612.17478)

**<font color=#1a73e8>作者：</font>** Jiemin Liang, Corey Miller, Yiming Xiao  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Vision-language models (VLMs) are increasingly applied in biomedical imaging. However, their opaque internal representations hinder transparency and interpretability in clinical contexts. Recent explainable AI techniques, such as TextSpan interpret VLM components using concise descriptive phrases, yet existing corpora lack the breadth of domain-specific terminology necessary to represent biomedical imaging concepts. To address this limitation, biomedical imaging phrases were compiled from four complementary sources: RadLex, Radiology Objects in Context Version 2 (ROCOv2), POCUS Atlas descriptions, and MIMIC-CXR reports. Dataset construction included removal of exact and semantic duplicates, category-relevance assessment by three large language models, recategorization, and manual quality control. The resulting dataset comprises 2,750 concise phrases, each annotated with one of nine validated semantic-category labels. This domain-specific vocabulary facilitates interpretation of biomedical VLM representations, supports concept-based retrieval and annotation, and advances research on transparent medical artificial intelligence systems.

---


### 22. [SEISMOS: A Statistical Signal Detection Framework for Semantic Chunking](https://arxiv.org/abs/2612.17483)

**<font color=#1a73e8>作者：</font>** Ishtiak Mahmud Saad, Mominul Islam, Shahriyar Zaman Ridoy 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Chunking is a hidden bottleneck in dense retrieval and retrieval-augmented generation (RAG): it determines the units that can be indexed, retrieved, and used as evidence. Yet most systems still segment documents with fixed token windows or globally thresholded similarity drops, treating chunking as an engineering heuristic rather than a statistical decision. We propose SEISMOS, a statistical signal detection framework for semantic chunking. SEISMOS models consecutive sentence-embedding cosine similarities as a document-level signal and derives boundary decisions from the null hypothesis of no semantic transition. Across four development BEIR corpora, we establish three corpus-invariant properties: bimodal document structure, rapid survival decay of shallow local minima, and positive lag-1 autocorrelation. These properties show that boundaries should be detected by variance-normalized deviations, not by document means or global thresholds. Accounting for autocorrelation yields a normalized discrete Laplacian detector with a single interpretable decision rule. On five BEIR benchmarks, SEISMOS consistently improves over fixed-length, recursive, and production semantic chunking baselines under one fixed configuration, and transfers without retuning to a held-out TREC-COVID corpus. It remains competitive with strong fixed-length chunking on long-document (DAPR, ConTEB) and multilingual (MIRACL) retrieval across four encoders, and in end-to-end RAG on LongBench it retrieves better-ranked evidence and yields more faithful answers at 15-23x lower preprocessing cost than production semantic chunkers. Our results suggest that the boundaries needed for effective retrieval are already encoded in embedding-similarity signals, and that principled, efficient, LLM-free chunking can be obtained by detecting them statistically. Project page: this https URL

---


### 23. [DAG-KBQA: Generating and Retrieving Logical Forms for Knowledge Base Question Answering via Directed Acyclic Graph Topology](https://arxiv.org/abs/2612.17493)

**<font color=#1a73e8>作者：</font>** Xiaopeng Li, Kunpeng Du, Jishu Wang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Knowledge Base Question Answering (KBQA) increasingly relies on Large Language Models (LLMs) to generate executable logical forms (LFs), yet existing semantic parsing pipelines still treat LFs largely as flat token sequences and retrieve relations through broad global searches. This mismatch weakens complex LF generation and creates large, noisy retrieval spaces. We propose DAG-KBQA, a topology-aware framework that exploits the intrinsic Directed Acyclic Graph (DAG) structure of LFs for both generation and retrieval. DAG-Guided LF Generation decomposes semantic parsing into source node identification and LF structure construction under unified instruction tuning, reducing the burden of generating nested logic in a single sequence. DAG-Based Topological Retrieval then grounds relations by traversing the generated LF topology and restricting each retrieval step to local 1-hop neighborhoods, replacing global combinatorial search with structure-constrained exploration. Experiments on WebQSP and CWQ show that DAG-KBQA achieves state-of-the-art performance in both F1 and Accuracy. Further plug-and-play evaluation shows that the topological retrieval module can be integrated into existing semantic parsing methods and substantially accelerate their retrieval stage.

---


### 24. [MetaEnv: Scaling World Complexity in Tool Environment Synthesis](https://arxiv.org/abs/2612.17495)

**<font color=#1a73e8>作者：</font>** Dongkeun Yoon, Sagnik Das, Wei Zhu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Training tool-use agents built on large language models (LLMs) requires executable environments. Recent work scales the number of synthesized environments and tools but overlooks world complexity, the amount of state and rules in each environment. As a result, these environments are far simpler than the real services they imitate. To close this gap, we propose scaling world complexity, which raises two challenges. First, source documentation such as API references describes a service's interface rather than its world. Second, complex worlds call for a synthesis pipeline tailored to each service. To address them, we present MetaEnv, in which a meta-agent (1) infers the state and rules the source documentation leaves implicit and (2) designs and orchestrates a pipeline of LLM subagents tailored to each service. With MetaEnv, we build 779 environments that keep as much state as the largest prior environments and enforce 3.6 times more rules and 8.2 times more rules that depend on other types of records than prior work on average. Across three LLM backbones, agents trained with MetaEnv outperform those trained on the strongest prior synthesis method by at least 11.4 points on average across four stateful tool-use benchmarks. Analyses show that both components of MetaEnv raise world complexity and that higher complexity yields stronger agents, identifying it as an overlooked axis for scaling environment synthesis.

---


### 25. [Predicting Neural Network Accuracy from Early Training: Activation-Based Taylor Importance and Input Redundancy](https://arxiv.org/abs/2612.17505)

**<font color=#1a73e8>作者：</font>** Trisrota Bose, Radu Timofte, Dmitry Ignatov  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Designing a neural network involves training many candidates to find the one that performs best, which is time-consuming and computationally expensive. We ask whether a cheap internal measurement from the first three training epochs improves prediction of final accuracy beyond early accuracy alone. The measurement we study, activation-based Taylor importance, estimates to first order how much the training loss would change if each activation of a layer were removed individually, and averages these estimates over the layer. On the independent NAS-Bench-201 benchmark, adding Taylor to the early accuracies of a language-model predictor lowers the mean absolute error (MAE) by 23.7-26.6%, and all six primary tests survive joint Holm correction; on the full test cohorts, Spearman rank correlation rises by 0.19-0.22. The gain is not specific to the language model: gradient-boosted trees given Taylor also improve on all five metrics on all three NAS-Bench-201 datasets. On the LEMUR corpus, where Taylor was selected as the best of seven layer statistics, it lowers RMSE from 9.09 to 8.47 and MAE on targets of at least 20% from 6.51 to 6.01 accuracy points; a nested, architecture-grouped evaluation with the prompt and learning rate selected on training folds lowers MAE from 7.08 to 6.81 over 1139 held-out records. Added on top of the network's loss and confidence, Taylor improves 14 of 15 metric-dataset pairs. Measuring Taylor takes 0.49 seconds per checkpoint, about 0.35% of a training epoch. Code to reproduce all tables and figures: this https URL

---


### 26. [Reading the Bench: Forecasting Appellate Outcomes from Judges' Words and Voices with Large Language Models](https://arxiv.org/abs/2612.17521)

**<font color=#1a73e8>作者：</font>** Surya Saka  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Oral argument is the one public moment at which appellate judges react to the parties before they decide. Research on the U.S. Supreme Court has shown that justices' questions and vocal pitch carry information about their votes, but that evidence comes from a single court, relies on hand-built measures, and has rarely been tested on cases a prediction model could not have seen. We study 8,581 argued appeals in seven federal courts of appeals (23,347 judge votes, 2007-2026) and 303 Supreme Court cases. Every argument is transcribed, each remark is attributed to a judge on the panel, its pitch and loudness are measured against that judge's own voice, and its stance toward the arguing lawyer is labeled by a large language model and audited by a second model from a different provider (89% agreement, $\kappa=0.80$). Three results stand out. First, the asymmetry of judicial hostility is the dominant signal: one standard deviation more hostility toward a side lowers the odds of a vote for that side by 39%, the association has the same sign for all 25 focal judges, and pitch adds a smaller, separate signal that reproduces the Supreme Court finding in the circuits. Second, on 279 appeals decided after the end of a language model's training data, with outcomes hidden, the model reading the transcript calls 80% of outcomes correctly (AUC 0.87), against 65% for always predicting affirmance; voice measurements, the judges' most similar past cases, and our feature model add nothing. Third, linking 8,372 written decisions back to the arguments shows that judges raised 86% of the facts the court later called decisive, and that 75% of their remarks about the facts the court relied on were hostile when aimed at the side the fact hurt, against 54% when aimed at the side it helped. We discuss what these signals can support, where they fail, and the limits privacy law places on judge-level analytics.

---


### 27. [Accelerating Learned Sparse Attention via Low-bit Indexing with Grouped Execution and Refinement](https://arxiv.org/abs/2612.17562)

**<font color=#1a73e8>作者：</font>** Jiayang Shi, Zhichao Sun, Tao Ji 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Sparse attention limits attention computation to selected tokens, but its indexer can still require an expensive search over the full prefix. We present \textsc{LIGER}, an indexer that targets the distinct bottlenecks of prefill and decode. During prefill, low-bit scoring with query and head grouping makes expanded candidate pools affordable; per-query refinement then uses native indexer scores. During decode, low-bit score bins accelerate selection while retaining native FP8 scoring. Operand reuse, shared candidate storage, and kernel fusion reduce memory traffic. On DeepSeek-V3.2 at 128K context, \textsc{LIGER} achieves $6.74\times$ prefill-selector speedup with $98.34\%$ retrieval recall and up to $1.67\times$ end-to-end speedup. Evaluations on DeepSeek-V3.2 and GLM-5.2 show broadly preserved downstream quality, with most metrics dropping by under one percentage point.

---


### 28. [Lightweight Transformer Autoencoders Efficiently Compress 3D Molecular Structures](https://arxiv.org/abs/2612.17576)

**<font color=#1a73e8>作者：</font>** Alex Souza Carvalho, Alessandro S. Nascimento  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Diffusion models have emerged as central pillars in structural biology and computational chemistry, underpinning state-of-the-art pipelines for \emph{de novo} 3D molecular design and structure-based generative modeling. While many generative systems rely on $SE(3)$-equivariant graph neural networks for molecular generation, recent Latent Diffusion Model (LDM) architectures have demonstrated that unconstrained, Transformer-based networks operating over continuous latent spaces can achieve competitive generative performance. Such two-stage frameworks typically pair a high-capacity Variational Autoencoder (VAE) with an accompanying Diffusion Transformer (DiT). Drawing inspiration from the paradigm of Small Language Models (SLMs), rooted in targeted parameter reduction to yield competitive representational capability at lower computational cost, we investigate the parameter and dimensional ablation of the open LDM molecular generator All-atom Diffusion Transformer (ADiT). We construct a controlled hierarchy of ablated VAE configurations, reducing model depth, hidden dimensions, and continuous latent channel bottlenecks down to compact variants of 6.5M and 1.65M parameters. When evaluated on QM9 small molecules and MP20 crystals, our results reveal that an $8\times$ parameter reduction in the VAE backbone (6.5M parameters) preserves near-perfect reconstruction and achieves downstream crystal generation validity virtually identical to that of the 51M-parameter baseline. In conclusion, we show that even shallow transformer-based VAE models are highly efficient at three-dimensional molecular representation, enabling fast and lightweight molecular generative pipelines.

---


### 29. [SMSPsych: Automated Multi-Label Mapping of Psychological Techniques and Factors in SMS Texts](https://arxiv.org/abs/2612.17579)

**<font color=#1a73e8>作者：</font>** Seyed Mohammad Sanjari, Mir Mehedi A. Pritom, Cori Faklaris  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Smishing (SMS phishing) is a growing fraudulent threat that relies more on exploiting users' cognitive vulnerabilities rather than technical vulnerabilities. However, most existing defenses tackle this problem as binary classifiers (benign or malicious) that act on message textual and technical features, which lack cognitive or psychological context. In this paper, we frame smishing analysis as a problem of understanding attackers' psychological techniques (PTs) employed within the message to exploit certain user cognitive or psychological factors (PFs). Another major challenge in reliable PF/PT mapping is the absence of ground-truth dataset. To address these challenges, we propose SMSPsych, an automated method that takes in any raw SMS text message as input and maps it to corresponding PT and PF labels. We use three proprietary frontier LLMs (Claude, GPT, and Grok) only to propose candidate labels that are finalized through human review. We then evaluate eleven configurations of substantially smaller mapping models on a corpus of 2,110 labeled (smishing and benign) SMS messages, including five generative models (with 3.8B-9B parameters) under zero-shot prompting and low-rank fine-tuning, and a fine-tuned 110M-parameter encoder. It is important to note that smishing detection and evaluating their accuracy are outside the scope of this paper. Overall, our results show that compact models can support multi-label mapping of SMSes to PT and PF labels.

---


### 30. [LENS: A Log-Evidence-Grounded Neuro-Symbolic Agent for Large-Scale Analytics over 5G Log Traces](https://arxiv.org/abs/2612.17584)

**<font color=#1a73e8>作者：</font>** Ali Mamaghani, Narendran Srinivasan, Qingyuan Zheng 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Logs are the language of engineered systems. In 5G networks, log traces can span millions of lines and use implementation-specific formats. Answering an analytical question, such as how many packets of one user crossed a layer or how long a step took, requires evidence scattered across the log trace. A database makes full-log computation possible, but a language model must still translate the request into implementation events, identify the relevant records, and relate them correctly. Sensitive operational detail motivates processing near the network on operator-controlled infrastructure, where limited compute favors smaller open-weight models. We present LENS, a neuro-symbolic agentic pipeline whose ontology connects operator descriptions to implementation events and identifies the relationships needed to assemble evidence. At query time, an ontology-guided Translator produces a structured question, a Planner specifies the evidence and computation, and an Executor realizes the checked plan through SQL over DuckDB. We evaluate LENS on three one-million-line 5G log traces and 300 analytical tasks, with answers and both technical and natural-language question forms verified by humans. Aggregated across the three captures, LENS raises a 31B open model's natural-language accuracy from 41.3% to 87.7% over direct SQL access to raw records, while tokens per correct answer fall from 280k to 27k. Technical accuracy rises from 65.7% to 97.7%, with tokens per correct answer falling from 81k to 25k. The open models gain accuracy on every capture and both question forms, while the frontier model performs better with direct SQL access.

---


### 31. [Transformer-in-Paper and The Next Word Lab: An open hands-on resource for language-model literacy](https://arxiv.org/abs/2612.17593)

**<font color=#1a73e8>作者：</font>** Vijayaraj Nagarajan, Yingyos Jittayasothorn, Rachel R. Caspi  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Language-model interfaces reveal little about how text predictions are computed or how training differs from inference. We developed Transformer-in-Paper and The Next Word Lab, an open-source educational resource connecting manual arithmetic to model training, domain adaptation, and the distinction between prediction and factual verification. Designed for researchers, educators, administrators, and students without programming or advanced mathematics, the package combines printable worksheets, a web-based softmax calculator, a visual bridge, and a containerized application. Learners calculate a scalar attention-inspired mixture, score candidate next tokens, and update output weights using a short story with 93 unique vocabulary pieces. They then inspect a 1.1-million-parameter causal transformer trained on synthetic stories and compare a pretrained 360-million-parameter SmolLM2 model with a version adapted through low-rank adaptation to 14 experimental autoimmune uveitis publications. We evaluated the package in a 110-minute workshop attended by 12 National Institutes of Health biomedical researchers and trainees, with 10 matched pre/post respondents. Mean core mechanistic scores increased from 1.60 to 3.10 out of 5 (paired t-test, p = 0.0046; Cohen's d_z = 1.18), and total multiple-choice scores increased from 2.50 to 4.10 out of 9 (p = 0.0084). Database-lookup distractor selections decreased from 50% to 0%, and correct next-token probability interpretations increased from 20% to 70%. Confusion between inference and weight updating persisted, and task-suitability judgments did not improve. In this single-workshop evaluation, the resource was feasible to deliver, improved immediate mechanistic questionnaire scores, and guided refinements incorporated into a standalone instructor's guide (v2.0.0) for independent local delivery.

---


### 32. [EfficientJev: Data-Free Typed Decision Acceleration with Binary Balanced Permutations](https://arxiv.org/abs/2612.17597)

**<font color=#1a73e8>作者：</font>** Hyesung Jeon, Horia Margarit, Khushi Gupta 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Typed decisions have emerged for large language model agents to make frequent decisions efficiently in dynamically changing contexts. This efficiency comes from fast prefill-based option scoring instead of slow generation, but the scoring is largely biased by the option order. Permutation at runtime reduces this bias error by averaging the scores over several option orders (Layouts). However, its computational cost grows in proportion to the number of Layouts, up to K! for K options, so making it efficient yet accurate remains a challenge. We introduce EfficientJev, a novel data-free framework that accelerates typed decisions without post-training or calibration. EfficientJev introduces the Binary Balanced Layout set that largely reduces the order bias with only O(log K) Layouts. We extend this approach with cross-Layout KV reuse, which approximates the given Layout set from a few exact Layouts, and propose permutation-aware sparse inference, both of which further reduce latency for any given Layout set. Across 16 models and 18 benchmarks, EfficientJev achieves higher accuracy than prior works at 1.3 to 3.8x lower latency and matches or exceeds reasoning on most models at 8.5 to 156x lower latency.

---


### 33. [Starved by Attention: Mitigating Silent Expert Death in Sparse MoEs via Transient Language-Modeling Auxiliary Loss](https://arxiv.org/abs/2612.17604)

**<font color=#1a73e8>作者：</font>** Hongye Jin, Linwei Li, Xiaotian Han 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Sparse mixture-of-experts (MoE) language models can lose functional use of entire lower-layer routed-expert banks during pretraining behind smooth loss curves and balanced steady-state routing---a failure mode we call silent expert death. Observing that these collapsed early layers receive severely weakened learning signals after a brief initial window, we introduce Language Modeling Loss as an Auxiliary Loss (LLAL), which attaches a temporary next-token prediction loss---reusing the primary output head---to the first MoE layer at the start of training and removes it entirely thereafter. Adding less than 0.4% extra training FLOPs at scale and zero permanent parameters or inference cost, LLAL yields a $1.20\times$ improvement in computation efficiency according to our fitted scaling law, consistently improves downstream accuracy up to 180B parameters, and also significantly improves router load balance without targeting routing directly. We trace both silent expert death and LLAL's effectiveness to attention starvation coupled with Pre-Norm gradient dilution---a mechanism confirmed by sublayer gradient dissections and temporary narrow sliding-window attention probes.

---


### 34. [Physics First Exam: Can Frontier Agents Complete Foundational Physics Experiments?](https://arxiv.org/abs/2612.17605)

**<font color=#1a73e8>作者：</font>** Zhengzhou Cai, Yuxin Chen, Jiazhou Xu 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Physics advances through two complementary pillars: theory and experiment. Existing efforts to evaluate large language model (LLM) agents for physical law discovery largely focus on the theoretical pillar, where agents solve textbook problems or infer governing equations from pre-collected data. Those that involve experiments typically rely on idealized simulators accessed through programmatic interfaces, leaving unexamined whether frontier agents can conduct a physics experiment under real-world constraints. To fill this gap, we introduce Physics First Exam (PFE), a benchmark of 110 foundational experiments from five disciplines, each reconstructed as an interactive 3D laboratory driven by code. PFE reconstructs each laboratory with visual, physical, and interaction fidelity: the laboratory reproduces the appearance of real apparatus, evolves under its governing laws with realistic measurement errors, and is operated solely through a unified visual interface without privileged access. Given only an experimental goal, agents must therefore carry out the entire experimental procedure themselves, from designing the experiment to obtaining a reliable measurement. In selected laboratories we further alter known physical constants, so that target quantities must be measured and cannot be recalled from textbook knowledge. Across nine frontier model-harness pairs, even the strongest configuration, GPT-6-Astra with Codex, completes only 50% of the experiments, while all open-weight models remain below 12%. Failure attribution further shows that weaker models fail mainly at visual perception and embodied control, whereas stronger ones fail at experimental practice, most often by leaving measurement errors uncorrected. These results indicate that reliable experimentation under real-world constraints, a prerequisite for discovering physical laws, remains beyond current agents.

---


### 35. [Relevance Is Not Admissibility: When Does Source Conditioning Help Web Fact Verification?](https://arxiv.org/abs/2612.17649)

**<font color=#1a73e8>作者：</font>** Gaurav Kumar, Akshay Agarwal, Jasabanta Patro  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Web retrieval ranks evidence by relevance, whereas fact verification must decide whether retrieved evidence is adequate for adjudicating a claim. We study this post-retrieval gap with Provenance-Aware Fact Checking (PA-FC), a fixed-evidence framework that preserves the retrieved set and order while describing each item along four dependent axes: claim--evidence relation (F1), source family and leakage sensitivity (F2), a source-level trust prior derived from F2 (F3), and item-level provenance and evidential-role cues combining F2/F3 with visible item properties (F4). These signals are serialized into one compact line per item and jointly consumed with the original evidence; removing this line yields the matched evidence-only control. We evaluate PA-FC on AVeriTeC, PubHealth, RAGuard, and LIAR-RAW using Qwen2.5-7B-Instruct and Llama-3.1-8B-Instruct. Across these different evidence settings, PA-FC improves over the corresponding reference pipelines. Strictly matched comparisons reveal why baseline and pipeline differences must be separated from the effect of source conditioning. The improvements are concentrated in decisions involving mixed, insufficient, or partial support. Information-group ablations and relation-controlled comparisons show that structured source, provenance, and evidential-role information adds value beyond the claim--evidence relation alone. In the relation-controlled comparison, the full description is strongest across all four datasets. We further examine source conditioning with respect to source resolution, source diversity, and fact-check exposure.

---


### 36. [Label-Free Corrections for Embedding Routers and Decision Models](https://arxiv.org/abs/2612.17661)

**<font color=#1a73e8>作者：</font>** Benjamin Jacob Bodner  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Embedding routers send each query to the closest option, and a few options win far more often than they should. Label-free corrections re-score the options from a bank of past queries and need no labels at serving time. We test them in a pre-registered study of four intent datasets and eight encoders, extended post hoc, on development splits, to 29 later models that include LLM decision models. Without a prior, kNN smoothing added about 6 points for open encoders, and test-time template adjustment (T3A) about 8 (both exploratory). Within a dataset, the gain grew with the number of options, as pre-registered, and roughly in step with the raw router's error (post hoc). Balancing corrections, which even out how often each option is picked, backfire on skewed traffic: in a controlled study, Sinkhorn lost about 19 points once the busiest intent drew 16-27 times the mean share. Given the traffic prior as its target, it kept gaining at every skew level (exploratory). Most pre-registered predictions about hubs themselves failed. When the prior is unknown, subtracting the mean query embedding is the conservative default, though it too loses under strong skew. Code and results: this https URL

---


### 37. [Beyond Detection: How Reliable Are LLMs in Android Malware Analysis?](https://arxiv.org/abs/2612.17683)

**<font color=#1a73e8>作者：</font>** Ozlem Ceviz, Sena Cakirli, Ali Deveci 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Large Language Models (LLMs) have demonstrated strong capabilities in code analysis and understanding, yet their reliability across different Android malware analysis tasks remains insufficiently understood. To investigate this systematically, we evaluate seven open-source LLMs spanning security-specific, code-oriented, and general-purpose models under four prompting strategies. Our evaluation uses 105 Android malware applications with class- and method-level annotations and examines malware detection, method-level localization, data leakage analysis, and MITRE ATT&CK alignment. The strongest model--prompt configuration is further evaluated on 4,000 AndroZoo applications to assess APK-level generalization. Meta-Llama-3-70B achieves up to 89.2% class-level accuracy and 97.17% APK-level accuracy. Across prompting strategies, however, method-level localization reaches at most 25.1%. Overall, our findings show that strong malware detection does not necessarily translate into equally reliable localization and behavioral analysis. We refer to this discrepancy as the MalMIRAGE effect, which highlights the need for validation of LLM-generated security evidence.

---


### 38. [Autonomous LLM-Guided Search Translates 2D Chemical Probing into Accurate 3D RNA Tertiary Ensembles](https://arxiv.org/abs/2612.17689)

**<font color=#1a73e8>作者：</font>** Tristan Melfi, Irina Espejo Morales, Alan Chen 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Accurate 3D RNA structural models are vital for understanding biological function and designing RNA-targeting therapeutics. However, traditional biophysical approaches such as X-ray crystallography, NMR, and cryo-EM remain technically challenging and time-consuming, leaving the Protein Data Bank (PDB) with ~2,000 RNA structures compared to nearly 200,000 proteins. This severe data scarcity renders direct, end-to-end deep learning models (such as AlphaFold) ineffective for RNA. While high-throughput 2D chemical probing experiments offer an accessible alternative by measuring local nucleotide flexibility, their use has traditionally been restricted to informing 2D secondary structure prediction. Given the hierarchical nature of RNA, with primary sequence determining 2D structure and 2D structure governing 3D folds, it seems plausible that RNA 3D structures could be modeled from 2D chemical probing data. Here, we demonstrate that an autonomous AI agent, powered by a frozen Large Language Model (LLM), can bridge this gap by directly translating 2D chemical reactivity profiles into 3D distance restraints for tertiary structure reconstruction. Equipped with domain-specific tools for quantifying base flexibility, deriving distance restraints, and iteratively validating structures, our agent autonomously orchestrates the multi-step reasoning required to fold an RNA in 3D space. On a dataset of 148 RNAs, the agent generated structures as close as 3.18Å to a target PDB structure by heavy-atom RMSD, validating 2D probing as a robust proxy for 3D modeling while compressing nearly three years of manual heuristic engineering into three months of autonomous development. These results establish a novel paradigm for RNA structure determination and demonstrate that reframing biophysical modeling as an LLM-guided constrained search can unlock entirely new methods from accessible experimental data.

---


### 39. [HArMo: Keypose-Guided Hand Articulated Motion Forecasting in Egocentric Views](https://arxiv.org/abs/2612.17691)

**<font color=#1a73e8>作者：</font>** Ahmad Yehia, Kun Qian, Abduallah Mohamed 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Forecasting 5 s of bimanual MANO motion from one egocentric frame and a caption supports mixed-reality assistance and robot learning. However, VLM-based forecasters condition motion on VLM features or plan tokens, leaving the target location and scene geometry implicit. Most also train end-to-end, allowing motion gradients to disturb the pretrained VLM. We address these limitations with HArMo, which steers each hand toward image-grounded goal keyposes. Step Tuning first trains a VLM Step Writer to generate hand steps. Goal-Motion Training then freezes the writer and trains two modules on its Full-Token Memory, which retains all final-layer tokens. Using this memory, the Keypose Head grounds goal keyposes in image patches, lifts them to 3D and predicts interaction states. A flow-matching Motion Decoder then moves both hands toward these goals. We further curate 417,288 bimanual manipulation windows (580 h) from EgoDex, each labeled with a hand-specific caption, hand steps, goal keyposes and interaction states. HArMo leads on all four in-domain metrics, achieving a best-of-8 MPJPE of 62.56 mm, 23% below the 15.4B-parameter Being-H0 and 28% below EMPIRE. It also generalizes zero-shot to HOT3D and HoloAssist, with 34% and 31% lower error than EMPIRE, respectively. Ablations further show that freezing the Step Writer matters most and that the Keypose Head's gain increases with how far the hands move.

---


### 40. [P4Ms: Privacy Measurements for Multistage and Multimodal Models](https://arxiv.org/abs/2612.17696)

**<font color=#1a73e8>作者：</font>** Bartłomiej Marek, Antoni Kowalczuk, Om Thakkar 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Large Multimodal Models (LMMs) are commonly trained in several distinct stages, integrating data from diverse modalities. While privacy risks are well studied for unimodal, pre-trained Large Language Models (LLMs), there is a lack of similar analyses for the complex multistage, multimodal training pipelines of modern LMMs. To bridge this gap, we introduce Privacy Measurements for Multistage and Multimodal Models (P4Ms), a benchmark dataset with synthetic PII spanning five training stages and three modalities. We adapt a state-of-the-art membership inference attack and propose a framework for measuring privacy risk across the training pipeline. With this framework, we perform the first empirical privacy audit across training stages and modalities on 158 LMMs trained with P4Ms. We find that privacy risks vary across these dimensions, with the final multimodal adaptation and the vision and speech modalities contributing most to overall leakage. In the cross-modal setup, we find asymmetric leakage, with visual queries exposing speech training data more than the reverse. We then measure whether LMMs can recall and expose PII from training data using greedy extraction. We extract up to 42.0% of PII, with the success increasing sharply once training crosses a threshold. To mitigate these risks, we evaluate both data-level and model-level defenses on the most vulnerable models. Scrubbing can increase observed membership-inference leakage among surviving PII. Model-level defenses provide modest protection at varying utility costs.

---


### 41. [Video-GRASP: Learning to Compose Evidence for Detailed Human Activity Understanding](https://arxiv.org/abs/2612.17699)

**<font color=#1a73e8>作者：</font>** Arjun Somayazulu, Kristen Grauman  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-language models (VLMs) excel at event-level video understanding but struggle with detailed human activity, where critical evidence about body motion and human-object interactions is not explicit in sampled frames. We formulate this challenge as compositional evidence acquisition: deciding not only which perception tools to use, but what person, hand, joint, and time window to inspect. Unlike prior tool-augmented VLMs that retrieve frames or generic scene-level cues, compositional queries can return accurate yet irrelevant evidence, and even relevant evidence is ineffective unless the answer uses it. We introduce Video-GRASP, a tool-augmented reasoning model that learns compositional tool use through a novel reinforcement-learning reward measuring both improvement over tool-free answering and the answer's sensitivity to measured evidence. Across benchmarks spanning body motion, repetition counting, and hand-object interaction, Video-GRASP outperforms strong grounded-reasoning and tool-augmented baselines, establishing a unified approach to detailed human activity understanding. Project page: this https URL

---


### 42. [Depth Without Composition: Why Pretrained Looped Language Models Fail Latent Two-Hop Reasoning](https://arxiv.org/abs/2612.17704)

**<font color=#1a73e8>作者：</font>** Ramraj Chandradevan, Sayontan Ghosh  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Dense language models frequently store two related atomic facts yet fail to combine them within a single forward pass, a discrepancy termed the compositionality gap. A prominent mechanistic hypothesis attributes this failure to insufficient remaining depth: the bridge entity is resolved too late in the forward pass for downstream layers to retrieve the second fact, as evidenced by partial repairs when late hidden states are patched back into earlier layers. Pretrained looped language models repeatedly apply a shared layer stack across R iterations, structurally routing intermediate hidden states back into earlier layers. Testing whether native depth recurrence closes this gap, we find that it does not. Across 52,827 real-fact queries and both public pretrained looped families (Ouro-1.4B/2.6B and Huginn-3.5B), additional loops raise single-hop atomic accuracy while conditioned composability fails to surpass dense baselines and drops near zero on co-occurrence-free queries. Under controlled synthetic fine-tuning on fictional facts, latent accuracy remains zero on unseen test compositions even as per-loop probing shows the bridge entity becoming progressively more decodable across loops. Causal interventions across both Ouro and Huginn establish why: each loop recomputes its prediction from prompt-prefix states rather than reusing the previous loop's last-position state, and that last-position state remains unable to drive second-hop prediction even when source-entity re-reading is masked. We conclude that current looped training recipes do not incentivize cross-loop reuse of intermediate factual states: models continue to recompute from prompt tokens across loops, and latent bridge representations, even when formed, fail to trigger the second hop.

---


### 43. [AnnoAnything3D: Automatically Annotate Anything, Anywhere in 3D](https://arxiv.org/abs/2612.17715)

**<font color=#1a73e8>作者：</font>** Lei Wan, Yijie Zhang, Zeyun Zhong 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> 3D object detectors depend on human-annotated 3D boxes, which are costly to extend to new categories and domains. A natural alternative is to generate these annotations with 2D foundation models, which recognize objects beyond fixed vocabularies. However, their predictions are not reliable labels. Semantic errors, such as background false positives and fine-grained confusions, pass into the 3D boxes and into any model trained on them. Lifting into 3D adds geometric noise: background points fall inside object masks, and per-frame boxes jitter over time. Moreover, the sparse points of a partially visible object do not determine its orientation. We present AnnoAnything3D, a framework that addresses each failure at its source. A selective vision-language model (VLM) verifier retains, relabels, or rejects the low-confidence candidates before they are lifted to 3D and keeps the high-confidence ones. Geometry-aware 3D recovery removes background points by density clustering and adds static points from neighboring frames, and trajectory refinement fuses and smooths the boxes of each object over time. Because appearance reveals heading even when the points cover only one surface, a visually predicted yaw serves as a prior for fitting the box orientation to the denoised points. With the same frozen models and settings, we evaluate AnnoAnything3D on Waymo, nuScenes, ScanNet20, and a synthetic UAV dataset collected in CARLA-Air, which cover driving, indoor, and aerial scenes. Without any 3D annotation, it reaches 51.0 mAP@0.25 on ScanNet, 14.7 points higher than the zero-shot Zoo3D. With each method at its best score threshold, it roughly doubles the vehicle 3D AP of the strongest baseline on Waymo and the UAV dataset (32.0 vs. 15.0 and 59.2 vs. 30.6) and exceeds AutoExpert by 3.7 3D mAP on nuScenes. Code and models will be released.

---


### 44. [The Arithmetic of LLM Post-Training: Merging and Distillation on a Moving Recipient](https://arxiv.org/abs/2612.17722)

**<font color=#1a73e8>作者：</font>** Yufa Zhou, Yu Li  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Post-training pipelines chain supervised fine-tuning (SFT), reinforcement learning with verifiable rewards (RLVR), and on-policy distillation (OPD), yet how an update learned along one trajectory composes with a model advancing along another remains open. On Qwen3 models from 0.6B to 8B parameters, we transfer a fixed RLVR or OPD update from one source lineage, via merging or distillation, onto successive checkpoints of a peer lineage differing only in random seed. Transferred updates stay portable across lineages and preserve their teacher's problem-level signature across both gained and lost problems. Direct addition, however, depends sharply on recipient progress: the same RLVR or OPD update improves early checkpoints while degrading mature ones as the recipient's retained own update suppresses further gains. Once direct addition turns harmful, weight averaging overtakes same-size peer distillation and matches or exceeds TIES merging, whereas distilling from a larger teacher remains competitive. Decomposing accuracy into teacher-only and recipient-only strata explains this shift: as the recipient matures, teacher-only opportunity shrinks while recipient-only capability grows, and peer distillation forfeits items that weight averaging preserves. Post-training updates thus act as state-dependent operators whose utility depends jointly on the transferred update and the recipient's current capabilities. Code and analysis data are available at this https URL

---


### 45. [SwingState: Benchmarking How AI Forecasters Search, Revise and Commit to Decisions](https://arxiv.org/abs/2612.17741)

**<font color=#1a73e8>作者：</font>** William Watson, Nicole Cho, Chip Huyen 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> We introduce SwingState, a capability and safety benchmark for AI forecasting agents. First, it evaluates forecast accuracy against the collective judgment reflected in prediction market prices. Second, it enables human oversight and control by tracing and intervening in agents' forecasting decisions. Seven language models predict 506 races' outcomes in the 2026 U.S. midterm elections over the course of five weeks up to Election Day. SwingState archives each agent's objective, search query, prediction market quotes, and subsequent forecasts. We then replay selected decision points to understand how counterfactual information influences agentic behavior. Polymarket's prices achieve a lower average Brier loss (lower is better) than every agent across the five weeks, even after agents see its prices. Moreover, we learn that agents frequently fail to construct concrete search plans and execute on them--and cannot always calibrate their forecasts with new information. Interestingly, we find that agents prematurely choose to stop researching, hastily arriving at a decision. Yet requiring them to search one more time reduces their Brier loss by 0.92 points. Finally, agents exhibit large heterogeneity: Claude Opus 5.5 forecasts best but searches poorly, and pairing GPT-6 Luna's search with Opus's reading achieved a lower Brier loss than any model working alone on hard races. Although frontier AI agents fall short of collective human intelligence in forecasting electoral behavior, understanding their decisions offers an opportunity to improve them. As such, we release 121,236 forecasts and 23,465 search records at this https URL.

---


### 46. [IIT Patna at "ICDAR 2026 Competition on Information Extraction from Atomic Layer Deposition/Etching (ALD/E) Scientific Figures"](https://arxiv.org/abs/2612.17751)

**<font color=#1a73e8>作者：</font>** Soumyajyoti Mohanta, Shresth Kasyap, Sasmit Shashwat 等 14 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Scientific publications in materials science rely extensively on compound figures composed of diverse sub-figure panels to communicate experimental data. Automated classification of these individual panels into a structured, domain-specific taxonomy is a foundational prerequisite for downstream scholarly document understanding tasks, including structured data extraction, knowledge graph population, and scientific visual question answering. This paper presents a unified comparative study of three vision-language methodologies for Task 1 (Classification) of the Sci-ImageMiner Competition at ICDAR 2026, focusing on Atomic Layer Deposition and Etching (ALD/E) literature. We investigate two distinct paradigms: a discriminative framework that fuses visual embeddings with figure-caption text embeddings via a learnable gating mechanism;and two generative conditional text generation frameworksthat adapt the VLMs. Within the generative paradigm, we compare a streamlined, purely visual taxonomy-prompting approach against a diagnostic-driven approach that takes panel-level caption text in the prompt. On the official evaluation test set, the discriminative framework achieves a micro F1 score of 0.72 the caption-guided generative framework achieves a micro F1 score of 0.73, and the taxonomy-prompted generative framework achieves a micro F1 score of 0.77.

---


### 47. [Many Accounts, One Malicious Goal: Catching Split-Up LLM Attacks Across Unlinked Accounts](https://arxiv.org/abs/2612.17753)

**<font color=#1a73e8>作者：</font>** Alan Aqrawi, Arian Abbasi  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Attackers split a harmful task into harmless-looking pieces sent from different accounts, so every request looks fine and blocking them one at a time means refusing many harmless requests. We catch repeated operations after the fact: our detector tags each request by meaning (topic group x rare word) and counts how many different accounts share a rare tag pair within six hours, with no labels, no description of the harm and no account linking. We planted 62 harmful and 59 harmless split-up tasks in 190,876 real chatbot requests (WildChat); a task counts as caught when at least half the requests in one of the day's five top alerts belong to it. With each piece sent three times, 87% of harmful tasks are caught at normal traffic and 81% on four days stacked to 34x traffic, against 19-39% for a per-request guard even at five, and two held-out traffic periods match. Harmless coordinated tasks are caught too (97%): the detector finds coordination, and a small local model reading each alert names the hidden goal far more often than topic labels. The signal survives rewording but not long padding; we report all 29 pre-registered verdicts, including the 13 that failed.

---


### 48. [SpectraNet: An Experimental Multimodal Spectroscopy Benchmark for Material Identification](https://arxiv.org/abs/2612.17756)

**<font color=#1a73e8>作者：</font>** Yijun Gu, Jingyun Yang, Yongtao Liu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Spectroscopic material identification combines measured signals, reference libraries and chemical interpretation. Evaluating these capabilities requires experimental data with explicit material identities and reference spaces. We introduce SpectraNet, a multimodal resource containing 241,194 experimental Raman, X-ray diffraction (XRD), infrared and mass spectra across 50,046 release-level material identities. A curated Raman/XRD benchmark supports five retrieval tasks with independent query measurements and full reference galleries. Deterministic peak matching achieves Recall@1 of 60.12% for Raman, 63.67% for XRD and 66.53% for Raman+XRD fusion; Recall@10 reaches 81.91-89.96%. Lightweight CNNs perform substantially worse on material-disjoint test queries, and a Raman-XRD dual encoder retrieves near random expectation. We separately evaluate Claude Opus 4.5, Gemini 2.5 Pro and GPT-5.2 on 40 experimental spectra under seven open-ended identification conditions. Of 840 responses, identity adjudication confirms 19 (2.26%), all involving Quartz or Rutile from XRD input; 91 provide partial composition or family matches. Supplied peak lists and reasoning prompts leave identification accuracy low. SpectraNet provides a traceable experimental testbed for reference retrieval, multimodal alignment and foundation-model material identification.

---


### 49. [CALM: Construct Alignment in Language Models](https://arxiv.org/abs/2612.17769)

**<font color=#1a73e8>作者：</font>** Jiaee Cheong, Onur Altay Topaloğlu, Yusuf Meriç Karadağ 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Evaluation of large language models (LLMs) and vision-language models (VLMs) relies on the assumption that evaluation measures the constructs they claim to assess. Yet, whether these measurements are construct-aligned remains largely un- explored, which may lead to incorrect assumption about model capability. We formalize construct alignment as the consistency between a target construct, model behavior, and its evaluation measurement, and introduce CALM, a framework for evaluating construct alignment across black-box and open-source foundation models. CALM uses atomic semantic interventions that modify a target construct while minimizing changes to non-target content, and evaluates whether model behavior and measurements respond consistently to these interventions. We conduct experiments across multiple constructs (fairness, privacy, robustness, safety and truthfulness), datasets, tasks, models, settings, and metrics. Our results reveal that CALM is effective at detecting construct misalignment and there exists variation in alignment across constructs and models, with alignment often dependent on context and operationalization. We further find that model rankings are largely unpreserved across most settings, suggesting that conclusions about model capability can depend substantially on how constructs are operationalized.

---


### 50. [Cultural Alignment in Large Language Models: Temporal Shifts and Version Effects Across Languages and Subcultures](https://arxiv.org/abs/2612.17771)

**<font color=#1a73e8>作者：</font>** Tim Schlippe, Mustafa Tuna, Baskhad Idrisov 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) are deployed worldwide and interact with users from diverse cultural contexts. Prior work has measured cultural alignment using survey-based frameworks such as the World Values Survey (WVS), showing that LLM responses can reflect cultural value patterns and vary across cultures [1]-[4]. However, less is known about whether such alignment exhibits temporal shifts and version effects across measurement points and GPT models, especially across languages and regional subcultures. We therefore examine WVS-based cultural alignment in the GPT model family as a dynamic property, using the WVS across five languages and ten regional subcultures. We evaluate GPT-4 at two time points (01/2024 and 09/2025) and compare it to GPT-3.5-turbo and GPT-5, measuring alignment as the normalized distance between LLM responses and human reference responses. Results reveal substantial temporal instability and language-dependent version effects: Between 01/2024 and 09/2025, GPT-4's distance to human reference responses increased in English (+31%) and German (+46%), while remaining stable in Spanish and Portuguese. At the same time point (09/2025), GPT-5 shows lower distances than GPT-4 across all five languages, whereas the end-to-end change from GPT-3.5-turbo to GPT-5 is mixed, improving for Spanish (-54%) but worsening for German (+70%). Alignment also varies across regional subcultures (e.g., EN-US vs. EN-GB) and cultural dimensions (e.g., Trust, Autonomy, Postmaterialism). These findings suggest that WVS-based cultural alignment estimates in the GPT model family should not be treated as fixed, since they can differ across measurement points, languages, regional subcultures, and model versions.

---


> [!TIP]
> 当前位于：**1-50**（第 1/5 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：**1-50** | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-207](./part-05.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
