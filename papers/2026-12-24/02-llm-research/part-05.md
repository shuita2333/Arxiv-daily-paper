# 🧠 大模型相关研究 | 2026年12月24日

> 本类共 **261** 篇论文：已确认 **241** 篇，待复核 **20** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**201-250**（第 5/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | **201-250** | [251-261](./part-06.md)

---

### 201. [TEA: Trusted Evaluation through Attestation for Verifiable Distributed Speech Model Benchmarking](https://arxiv.org/abs/2612.37299)

**<font color=#1a73e8>作者：</font>** Jing Peng, Lizheng Wang, Bowen Wang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Speech model benchmarking includes model inference and result evaluation; fair comparison requires consistent constraints for both stages. Centralized execution provides strong control at substantial computation and integration cost; distributed execution scales more easily but generally lacks verifiable evidence that the prescribed benchmark procedure was followed. To address this gap, we introduce TEA, Trusted Evaluation through Attestation, a framework for verifiable distributed speech benchmarking. Using trusted execution environments rather than full-pipeline cryptographic proving, TEA binds the benchmark configuration, raw outputs, and score to an attested run covering model inference and result evaluation, providing verifiable execution provenance. Experiments with the Whisper this http URL prototype demonstrate detection of unauthorized changes and a 17.68% runtime overhead with unchanged WER. Controlled variations on Whisper this http URL compare agent assessments with full-set impact categories, while experiments on Whisper small and Qwen3-ASR-0.6B examine cross-model sensitivity.

---


### 202. [Self-Improving Skills from Failure: Learning to Recover, Remember, and Evolve](https://arxiv.org/abs/2612.37318)

**<font color=#1a73e8>作者：</font>** Wenhao Dong, Huashuo Lei, Yudi Zhang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Agent frameworks increasingly package procedural knowledge as reusable skills that agents select from a library and execute on demand. Yet even a correctly selected skill can be misapplied. A successful retry can reveal when to switch skills or how to apply the same skill more effectively. The final reward alone obscures this distinction. We introduce SPIRE (Skill and Policy Improvement from Recovery Experience), a framework that uses the same recovery experience to revise skills and train the agent's policy. SPIRE records reusable cases, refines skill descriptions after selection errors, and revises instructions to address execution errors. It uses skill labels and verifier feedback to assign credit separately to selection, reflection, and each execution attempt. With Qwen3-4B, SPIRE achieves 95.1% Skill Hit, 92.2% Task Success, and 88.0% Joint Success across four in-distribution task families, along with 35.4% average Task Success on two out-of-distribution benchmarks. In a separate transfer study, the frozen skill and case libraries improve Skill Hit for all seven models tested without further training.

---


### 203. [KokoroChat-M$^3$: A Multimodal, Multi-Session Japanese Role-Playing Counseling Dataset with Moment-Level Client Feedback](https://arxiv.org/abs/2612.37320)

**<font color=#1a73e8>作者：</font>** Zhiyang Qi, Fujio Toriumi, Michimasa Inaba  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Psychological counseling is a complex, evolving interactive process: clients convey their states through words, facial expressions, voice, and pauses, and change emerges over multiple sessions. However, counseling datasets involving human participants remain scarce and predominantly text-only, and the few multimodal ones cover single sessions or cannot be redistributed due to privacy concerns. We present KokoroChat-M$^3$, a multimodal, multi-session Japanese counseling dataset with moment-level client feedback. To enable data sharing, recruited participants role-play clients following expert-revised scenarios, each holding three weekly sessions with the same professional counselor via online video calls. Since clients' moment-to-moment experiences are difficult to perceive from the outside, we obtain valuable first-person records of them, following Interpersonal Process Recall: after each session, clients review the recording and rate their state and reaction to the counselor's preceding utterance at 10 fixed and 10 self-selected time points. KokoroChat-M$^3$ comprises 135 sessions (106 hours) from 45 clients and 16 counselors, with 2,700 rated time points. Experiments on predicting these ratings show that the task is challenging even for state-of-the-art multimodal LLMs, and demonstrate the value of KokoroChat-M$^3$: both fine-tuning on it and drawing on the client's previous sessions improve the predictions.

---


### 204. [Recursive Label-Driven Retrieval for Multi-Hop Question Answering](https://arxiv.org/abs/2612.37322)

**<font color=#1a73e8>作者：</font>** Sara Mazaheri, Ali Dadashzadeh, Arash Niroomand Alankesh 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Multi-hop question answering requires retrieving and combining evidence that is distributed across multiple documents. Retrieval-augmented generation (RAG) can ground large language models (LLMs) in external evidence, but standard retrieval primarily ranks passages by semantic or lexical similarity to the original query. This can miss intermediate evidence whose relevance becomes apparent only after earlier retrieval steps. We propose REGLAR (Recursive Label-Driven Retrieval), a retrieval framework that progressively expands the retrieval space using entities extracted from the query and previously retrieved documents. Given a query, REGLAR first extracts query-relevant entities and retrieves documents whose labels match these entities. It then re-extracts entities from the retrieved evidence and uses the expanded entity set to guide subsequent retrieval rounds. We evaluate fixed recursion depths and a convergent variant that continues until no new labels are identified, allowing us to study the effect of recursive expansion on multi-hop evidence discovery. Experiments on 2WikiMultiHopQA, HotpotQA, and MuSiQue using GPT-4.1-mini show that recursive label-driven retrieval improves answer quality over non-recursive label retrieval, with the largest gains occurring from the initial recursive expansion. The convergent variant reaches 72.60% EM and 78.50% F1 on 2WikiMultiHopQA, while deeper fixed-depth expansion produces smaller and non-monotonic changes. Additional evaluation with Qwen3-8B as the reader shows that the gain from recursive expansion is not limited to a single reader model. The code, prompts, and implementation details are publicly available at this https URL.

---


### 205. [SafeJev: Toward Scalable Monitoring through Question-Conditioned Activation Monitoring](https://arxiv.org/abs/2612.37326)

**<font color=#1a73e8>作者：</font>** Hongjian Zhou, Sean Wu, Jinge Wu 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> A safety monitor may need to check the same conversation for several behaviours, including some that are hard to infer from the reply alone. SafeJev-9B compresses a frozen language model's activations once and scores a batch of trained yes/no questions over the resulting vectors. Across six detection tasks on Llama-3.3-70B, it achieves a mean AUROC of 0.768 versus 0.692 for a prompted probe. The gain comes from detecting knowledge denial (0.873 versus 0.378). Without that task the means are 0.748 and 0.755, and SafeJev-9B performs near chance on the related forced-choice task (0.541). Multilayer perceptron heads nearly match the reader's mean (0.764), but none of twelve linear or neural classifier checkpoints exceeds 0.75 on knowledge denial. At 90% test recall on three smaller targets, the reader raises fewer off-target alarms than a linear probe trained with the same labels. Scoring five questions together takes 69.7 ms versus 320.9 ms in separate passes. Capture and transfer add 1.2 ms to the 70B target's 59.5 ms forward pass. These results identify when a shared reader helps and what it costs to run several trained checks.

---


### 206. [CourtCode: When and What - Thinking with a Spatiotemporal Code for VLM-Grounded Basketball Event Understanding](https://arxiv.org/abs/2612.37331)

**<font color=#1a73e8>作者：</font>** Zhengyi Lu, Aswini Sivakumar, Lanyu Xu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Understanding an untrimmed basketball broadcast means answering, for every event, when it happens and what it is. Existing approaches remain limited. Traditional sports pipelines are domain-specific and closed-taxonomy, while vision-language models (VLMs) struggle with multi-player geometry and long inputs. Recent "spatial code" approaches capture static frames but omit event dynamics and temporal boundaries. We propose CourtCode, which reasons over a spatiotemporal code compiled by a training-free pipeline of off-the-shelf perception models. The code converts ball motion, rim interactions, and possession changes into temporal evidence for event detection. A cascaded reasoner separates when from what: a text-only, class-agnostic detector first scores temporal windows, preventing recognition errors from shifting event boundaries; detected windows are then classified through in-context symbolic-visual fusion of the code and sampled frames. With frozen perception and pixel-free dense localization, CourtCode outperforms frames-only baselines trained on the same backbone and zero-shot VLMs in both detection and classification on MultiSports basketball, and end to end it surpasses a single-score coupled model by 17.8-23.7 class-aware mAP. On the larger BasketEvent benchmark (nine classes, 33 unseen games), the code improves recognition over frames only by 2.7 mAP, about twice the gain of a generic per-frame code.

---


### 207. [Evolutionary-Potential-Aware Iterative Preference Learning for LLM-Based Automatic Heuristic Design](https://arxiv.org/abs/2612.37335)

**<font color=#1a73e8>作者：</font>** Jiawei Xu, Zhuo-Yong Huang, Feng-Feng Wei 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Automatic Heuristic Design (AHD) uses large language models (LLMs) to construct heuristics for complex optimization problems. Existing LLM adaptation methods largely learn from the immediate performance of generated heuristics, overlooking the longer-term evolutionary potential revealed by their descendants. Search trees naturally preserve parent--descendant relationships and the outcomes of subsequent exploration, providing preference supervision. We propose an evolutionary-potential-aware iterative preference learning framework for LLM-based AHD that converts this information into search-feedback signals. After each MCTS expansion, newly observed descendants update the Evolutionary Potential Score (EPS) of their ancestors; pairwise order reversals in local rankings then yield search-feedback preference pairs. These pairs encode future search value and complement adjacent on-policy preferences for the immediate quality of newly generated candidates. We use both signals to fine-tune a local LLM through direct preference optimization. The updated LLM subsequently guides MCTS exploration, closing the iterative search--learning loop. With shared operator weights and a quantized 7B model, MCTS-EPPL achieves the best LLM-based AHD result in eight of nine ACO task--scale settings and converges rapidly across all four tasks. Code is available at this https URL.

---


### 208. [LOGOS v1.5: Integrating Scientific and Natural Languages in a Unified Foundation Model](https://arxiv.org/abs/2612.37338)

**<font color=#1a73e8>作者：</font>** Yurou Liu, Mingyang Li, Kun Fu 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> In LOGOS v1, we introduced an autoregressive scientific modeling paradigm based on a unified scientific grammar, achieving cross-domain generation within a shared discrete space and taking a pioneering step toward general-purpose scientific foundation models. Continuing this paradigm, we present LOGOS v1.5, extending purely scientific-language generation into a unified scientific foundation model that deeply integrates scientific and natural languages, while incorporating DNA and RNA modalities upstream to span an interdisciplinary spectrum from genetic information transfer and biomacromolecular interactions to chemical reactions and crystalline materials. Organized around cross-language integration and native single-language modeling, LOGOS v1.5 establishes a unified training strategy through structured coupling and systematic empirical studies, advancing scientific language beyond a static representation carrier into an explicit reasoning medium that connects natural-language intent with precise scientific problem solving. Across three complementary dimensions---scientific language, natural-language scientific, and general language tasks, LOGOS v1.5 achieves comprehensive gains over LOGOS v1 on native scientific benchmarks and substantially outperforms general-purpose large language model (LLM) baselines on natural-language scientific tasks, while reliably preserving its base model's general linguistic and reasoning capabilities. These results demonstrate that deep native scientific modeling, natural-language scientific interaction, and strong general intelligence can coexist within a single autoregressive framework, offering an empirical pathway toward closely integrating scientific foundation models with LLMs and advancing general scientific intelligence.

---


### 209. [Keep the Whole in Mind: Metacognition-guided Visual Evidence Selection for Edge--Cloud Inference](https://arxiv.org/abs/2612.37344)

**<font color=#1a73e8>作者：</font>** Wenhao Li, Jiamei Li, Ruozhao Yang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Edge--cloud collaborative inference supports resource-constrained devices by selecting informative visual features locally and transmitting them to a powerful cloud model for reasoning. Removing unnecessary features reduces communication overhead and cloud-side computation. However, feature selection can concentrate on a few highly attended objects or regions, retaining redundant details while overlooking complementary evidence required to answer the question. We propose a metacognition-guided visual evidence selection framework. Here, metacognition refers to monitoring and regulating the model's question-driven visual focus using an image-description reference that provides a global view of the image. Specifically, a compact edge model extracts attention under a general image-description prompt as a global visual reference and compares it with question-conditioned attention to determine priorities across attention heads and layers. Guided by these priorities, a hierarchical coverage mechanism tracks the evidence retained for each attention response and progressively selects features that supplement undercovered responses. The transmission budget controls both the number of retained features and the diminishing returns of additional coverage. Our framework requires no additional training and uploads selected original features for cloud inference. Experiments on 15 benchmark subsets with InternVL and Qwen demonstrate improved answer quality over representative pruning baselines, including IF-Prune. At 12.5\% retention, our method improves the average dataset score over the strongest evaluated baseline by 2.38 and 13.34 percentage points on InternVL and Qwen, respectively. End-to-end measurements further show latency reductions over full-feature upload under constrained communication bandwidth.

---


### 210. [VAgentX: Unifying Video Agent Capabilities and Evaluation](https://arxiv.org/abs/2612.37373)

**<font color=#1a73e8>作者：</font>** Yuxi Chen, Yingrui Wang, Yan Zhang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Specialized video agents tell multi-shot stories through structured production workflows, and general-purpose agent harnesses can now load such workflows as reusable skills. Benchmarks that score only the final video cannot tell whether these mechanisms survive the transfer, or what an agent does once generation goes wrong. We introduce VAgentX, a process-aware benchmark for video-generation agents built on 150 original task specifications and on repair cases derived from 30 base films. It covers tasks including video generation, execution under injected tool failures, and repair of defects that the agent must find itself, and every agent uses the same planning model and generation backend. A vision-language judge scores evidence-bound propositions, missing evidence is reported as coverage instead of being counted as failure, and plans, prompts, and tool-call ledgers are scored separately from the delivered video. We also rebuild three specialized agents as harness skills and compare each with its source agent and with the harness alone. In the Video Generation task, we observe that content quality barely separates multi-shot systems, whose identity explains at most 3.5% of per-film variance. In the Fault Recovery task, we observe that no agent checks what it delivers, and a silently corrupted clip survives in 38-54% of the harness films we can verify. In the Defect Repair task, we observe severe bias in previous outcome-based benchmarks that focus only on the quality of the defect fix without evaluating the agent's diagnosis or cost-effectiveness. Together, these results suggest that a video agent should be judged by how it reaches its film, not only by the film it delivers.

---


### 211. [Experience-Guided Behavior Adaptation for Large Language Models](https://arxiv.org/abs/2612.37377)

**<font color=#1a73e8>作者：</font>** Iknoor Singh, Harjot Singh, Abhishek Tripathi 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) cannot accumulate experience across interactions without parameter updates. Retrieval-augmented generation and memory-based approaches attempt to leverage past interactions but typically rely on semantic similarity alone and ignore whether experiences actually improve performance. We introduce an uncertainty-aware guidance framework that distills compact guidance from past failures and selects it via a contextual bandit formulation. Each guidance item maintains a Beta posterior over effectiveness, and Thompson sampling balances exploration and exploitation, allowing the model to downweight unhelpful guidance over time. Across benchmarks, our method corrects up to 69.5% of prior errors and improves Haiku 4.5 accuracy by up to 26%. Notably, guidance distilled from a weaker open-weight model (Qwen3 4B) transfers effectively to a stronger proprietary model (Haiku 4.5), demonstrating experience exchange across models in the context space.

---


### 212. [From Detection to Fixing: A Root-Cause-Driven Agentic Repair Framework for RTL Power Side-Channel Leakage](https://arxiv.org/abs/2612.37414)

**<font color=#1a73e8>作者：</font>** Yingjie Xia, Hao Tong, Li Kuang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> RTL power side-channel (PSC) leakage assessment can detect leakage weaknesses in chip design, but automated repair from these observations remains limited: leakage observations do not reveal the leakage root cause; large language models (LLMs) still lack the knowledge required for PSC leakage repair; a repair may itself introduce new leakage. To address these limitations, this paper presents a root-cause-driven agentic repair framework for RTL PSC leakage. First, the framework adopts a root-cause localization method based on leakage propagation graph analysis, which traces secret-related paths backward and aggregates leakage observations into repair root causes to reduce area overhead. Second, we build a security rule library for PSC leakage repair from prior studies and repair cases, refine its applicability conditions and constraints through local RTL validation, and use it to guide the planning, repair, and review agents. Finally, we adopt a verification-feedback mechanism that re-checks every repaired design with functional regression, synthesis, and leakage reassessment, iterating until no residual leakage is detected or the iteration budget is exhausted. Across all four evaluated cores, the repaired designs pass whole-core TVLA and occupy 4.4%-38.9% less mapped area than the smallest compared TVLA-passing baseline for each core. Through FPGA testing of the repaired AES, the first key byte cannot be recovered by the first-order correlation power analysis (CPA) with 100,000 power traces, showing significant improvement in leakage protection. Our code and data will be made available.

---


### 213. [Two-pass Trajectory Calibration for Post-training Quantization](https://arxiv.org/abs/2612.37417)

**<font color=#1a73e8>作者：</font>** Josep Peiró Ramos, Ola Karlstad, Adrian Duric 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In post-training quantization (PTQ), learned per-row codebooks are typically fitted once on the weights where an error compensation engine such as GPTQ or LDLQ starts from. The engine, however, does not round those weights: after each column is rounded, the remaining columns are updated to compensate for its rounding error. By the time a later column is rounded, its values have therefore already been shifted by the compensation from every column rounded before it. We call this sequence of shifted values the layer's trajectory. We propose 2-Pass Trajectory Calibration (2PTC), a drop-in correction for the mismatch between the static weights a codebook is fit on and the shifted trajectory the engine actually rounds: run the engine once to record the trajectory, refit the codebook on it, and rerun the same engine on the same starting weights with the refitted grid. 2PTC stores a single codebook of the same memory size and leaves inference unchanged; it only costs one additional offline pass. A per-layer decision rule keeps the refitted codebook only if it lowers the layer's output error. Across six open LLMs and two compensation engines, on top of QEP inter-layer correction, per-channel 2PTC lowers perplexity at every bit-width with GPTQ and at 2 and 3 bits with LDLQ. The gains are largest at 2 bits: WikiText-2 perplexity decreases in 36 of 36 paired runs, by 15.5% on average with GPTQ and 5.7% with LDLQ, and average zero-shot accuracy improves by up to 9.4 points. The code is available at this https URL.

---


### 214. [Beyond the Smoothness-Recall Paradox: Dual-Regime Composable NTK Memory for Long-Context Transformers](https://arxiv.org/abs/2612.37426)

**<font color=#1a73e8>作者：</font>** Xiaoyu Li, Chiwun Yang, Penghao Jiang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Compressing long prefix key-value (KV) caches into compact parametric operators promises $O(1)$-memory inference, as recently formulated by NTK-Attention (Liang et al., 2025). However, scaling static Neural Tangent Kernel (NTK) prefix operators to factual retrieval and multi-hop reasoning exposes a fundamental Smoothness---Recall Paradox: a rank-$D_{\mathrm{eff}}$ static operator achieves $1 - O(1/M)$ output cosine similarity on diffuse queries as prefix length $M$ grows, yet incurs an irreducible $\Omega((1 - D_{\mathrm{eff}}/M)\mathrm{Var}(V))$ mean-squared error on sharp verbatim lookup, collapsing passkey recall to 0%. Further, under Rotary Position Embeddings (RoPE), token pooling fails to commute with $SO(2)^{d/2}$ rotations, inducing query-position covariate shift and high-frequency Dirichlet kernel cancellation across pooled keys.
We resolve these pathologies by deriving Duo-NTK, a training-free, closed-form dual-regime composable memory over the exact partitioned Log-Sum-Exp (LSE) monoid that admits six major KV compression paradigms as boundary degenerations. Minimizing post-prefix reconstruction risk under a fixed memory budget bifurcates heads by spectral concentration: diffuse streaming heads (~65% of KV heads) compile into zero-KV-slot Cholesky NTK operators with closed-form holdout Wiener shrinkage at post-prefix Target-RoPE positions, freeing budget to concentrate un-averaged ridge-leverage span anchors with Top-$k$ chunk LSE routing onto sparse retrieval heads (~35%). We prove a chunk-count-independent partitioned error bound and closed-form Wiener optimality. Across Qwen2.5 (1.5B, 7B) and Llama-3.1-8B on LongBench and RULER (4K--16K) against 12 baselines (2023--2026), Duo-NTK (8.0x) ranks first on LongBench across both 7B/8B models (32.45 and 34.99) and reaches 75%--90% 16K RULER recall on Llama-3.1-8B at 3.6x--9.0x fewer active decode slots.

---


### 215. [POT-RAG: Patch-Level Optimal Transport for Retrieval-Augmented Long Video Generation](https://arxiv.org/abs/2612.37429)

**<font color=#1a73e8>作者：</font>** Zhizun Zeng, Dongsheng Wang, Dandan Guo 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Retrieval-augmented (RAG) long video generation has recently attracted increasing attention for its ability to maintain temporal coherence by incorporating relevant historical information under a limited context budget. However, existing learning-based retrieval approaches often rely on frame-level representations and carefully designed training objectives, potentially overlooking fine-grained spatiotemporal information and introducing dependence on task-specific supervision. In this paper, we propose POT-RAG, a training-free retrieval framework that leverages Patch-level Optimal Transport (OT) to construct informative queries for long video generation. Our key insight is that effective historical retrieval should capture both fine-grained local visual details and their temporal evolution across recent frames rather than relying solely on global frame-level representations. Specifically, POT-RAG takes the earliest frame in the recent window as an initial spatial anchor and progressively establishes patch-level correspondences with subsequent frames in chronological order through temporally modulated OT. At each fusion step, source patches are partitioned by peak transport confidence into strongly matched patches -- which update the evolving virtual frame via load-normalized aggregation -- and low-confidence residual patches preserved directly as novel visual evidence. Finally, the initial anchor, retained residual patches, and updated virtual frame are concatenated along the token dimension, mean-pooled, and projected by the frozen retrieval autoencoder into a query without additional retriever training. Extensive experiments on 128 MovieGenBench prompts across three autoregressive backbones and qualitative results demonstrate the strong long-horizon video generation performance of the proposed framework. The project page is at this https URL.

---


### 216. [AURA: An Autonomous Retouching Agent with Photographic Visual Thinking](https://arxiv.org/abs/2612.37436)

**<font color=#1a73e8>作者：</font>** Shuaizheng Liu, Fangzhou Han, Jiarong Liao 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Professional image retouching is a sequential and reasoning-driven process. Photographers first analyze scene semantics, lighting structure, and depth cues to design a retouching plan, and then progressively apply global tone grading and mask-guided local corrections based on the evolving visual outcome. Recent MLLM-empowered retouching agents either predict global parameters or respond to user-provided retouching instructions. Although showing impressive results, they lack the capacity for autonomous sequential reasoning and fall short of fine-grained local control. We propose AURA, an AUtonomous Retouching Agent that emulates the workflow of expert photographers. Given an input photograph, AURA autonomously assesses the scene and proceeds progressively. At each step, it reasons about what to retouch, executes the adjustment, and feeds the result back as visual context for next-step reasoning, forming a fine-grained visual chain-of-thought that evolves with the image. To support AURA, we contribute the first expert-annotated long-horizon retouching trajectory dataset, where expert photographers edit the input image from scratch with deliberate artistic intent. Based on this dataset, we train AURA in two stages: supervised fine-tuning to learn the retouching trajectory, followed by GRPO-retouching, an agentic reinforcement learning stage that optimizes for perceptual quality and tool accuracy. Our experiments demonstrate that AURA consistently outperforms existing methods in both quantitative metrics and user studies, enabling one-click professional retouching and democratizing masterpiece-quality retouching previously accessible only to skilled experts. The dataset, model, and code are publicly available at this https URL.

---


### 217. [Lightspeed: Trustworthy Feedback for Agentic Improvement Loops, Tested on CUDA Kernel Optimization](https://arxiv.org/abs/2612.37458)

**<font color=#1a73e8>作者：</font>** Sicheng Zhao  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Agentic systems increasingly improve their own outputs, and in some cases their own code, by repeatedly proposing a change, evaluating it automatically, and keeping the better version. Such a loop can be no more reliable than its evaluator, because an optimizer capable of real progress is also capable of shifting its own measurement. We study this problem in CUDA kernel optimization, where the objective is physical, late gains amount to fractions of a percent, and spurious gains leave measurable traces. We present Lightspeed, an agentic kernel optimizer that treats the evaluator as part of the system under design. Lightspeed pins GPU clocks, accepts a change only after an interleaved paired comparison with a 3-sigma test, checks outputs against a float64 reference, restores device state before each reference run, and isolates every agent call in a sandbox. A language model steers a tree search over kernels, and each round targets the workload on which the parent kernel is slowest, with up to three separately judged edits that are recombined by code ownership. We also catalogue ten ways in which feedback was distorted during development, together with the safeguard that each one prompted. On a VAE ResNet block from SOL-ExecBench (20 workloads, RTX 5090), none of 15 comparisons of a kernel with itself was accepted, and searches steered by MCTS, combined with several manual edits, produced a kernel 2.14x faster than the fastest PyTorch implementation we could construct. In a later batch steered by a language model and seeded mostly with published kernels, six-hour searches outperformed the PyTorch reference on all 14 problems, by 4.24x in geometric mean. The search improves kernels rather than itself. We argue that such safeguards are a precondition for systems that do modify themselves, and we identify the experiments needed to test this claim.

---


### 218. [Nonmonotone Scaling of Best-of-N under Reward Misalignment](https://arxiv.org/abs/2612.37479)

**<font color=#1a73e8>作者：</font>** Ujval Misra, Nivasini Ananthakrishnan, Meena Jagadeesan  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Optimizing an imperfect proxy reward can lead to a decline in the true reward (i.e., reward hacking), or even lead to richer nonmonotonicities. We study this phenomenon in best-of-N selection, asking more generally how often expected true reward can change direction as the number of candidates N increases. We characterize the number of such turning points using the tail alignment between proxy quantile and true reward. Specifically, the number of sign changes in the tail alignment upper bounds the number of turning points, while sustained sign changes provide a lower bound on the number of significant turning points. We then show that a suitable coarsening of the proxy reward, obtained by pooling scores within selected intervals, eliminates these nonmonotonicities without sacrificing performance at any budget. In fact, a single choice of such intervals maximizes expected true reward for all N among a broad class of score-monotone selection rules. Finally, we empirically evaluate best-of-N on two open-ended tasks with LLM judges. We find instances where the best-of-N curve exhibits two turning points, demonstrating that richer nonmonotonicities than reward hacking emerge empirically. Together, this work takes a step toward understanding and controlling how reward misalignment interacts with inference-time scaling.

---


### 219. [Threshold-Based Leader Selection in Heterogeneous LLM Agent Teams](https://arxiv.org/abs/2612.37485)

**<font color=#1a73e8>作者：</font>** Rongzhi Zhang, X. Jessie Yang, Cong Shi  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> Recent studies suggest that leadership structures can improve coordination in teams of large language model (LLM) agents, but appointing the wrong leader can significantly degrade team performance. This raises a key organizational question: not only who should lead, but when the evidence is strong enough to justify appointing a leader at all. However, in many existing LLM-based frameworks, leader selection is driven by episode-local judgments or unstructured long-horizon memory, which can be brittle under prompt variability and growing interaction histories. We propose a framework for robust leader selection in heterogeneous LLM-agent teams operating over repeated episodes. After each episode, an LLM Evaluator summarizes every agent's leadership-related behavior into a Leadership Performance Index (LPI), which supports aggregation across episodes. A threshold-based appointment rule then commits to a leader only when the accumulated evidence is sufficiently strong. We provide theoretical guarantees that, under mild assumptions, our framework identifies the best agent with high probability and avoids costly appointments when no agent is a suitable leader. We evaluate the proposed framework in the Blocks World for Teams (BW4T) environment. The framework improves coordination efficiency and reduces task completion time compared with leaderless coordination and with ablations that remove cross-episode aggregation or thresholding, and it matches raw trajectory concatenation at substantially lower context overhead.

---


### 220. [HAT-RAG: A Hierarchical Agentic Retrieval-Augmented Generation Framework for Reliable Industrial Knowledge Question Answering](https://arxiv.org/abs/2612.37492)

**<font color=#1a73e8>作者：</font>** Hanqi Su, Chenrui Fan, Jay Lee  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> In modern manufacturing and industrial environments, engineers frequently need to consult large collections of technical documents to resolve domain-specific problems. This process demands significant time and expertise, becoming a major bottleneck for operational efficiency and workforce training. While large language models (LLMs) offer a promising interface for knowledge access, they often underperform on specialized industrial queries, cannot access external and proprietary domain-specific knowledge, and are prone to hallucination. These limitations highlight the need for personalized industrial knowledge systems that can effectively organize heterogeneous technical documents and deliver reliable, evidence-grounded answers. To this end, we propose HAT-RAG, a hierarchical agentic retrieval-augmented generation (RAG) framework that transforms unstructured document collections into a queryable knowledge base for industrial question answering (QA). It coordinates four specialized LLM agents to progressively organize documents, interpret queries, retrieve relevant content through coarse-to-fine filtering, and synthesize verified answers via iterative reasoning with cross-document evidence accumulation. The framework requires no additional model training or fine-tuning, facilitating its adaptation to different industrial knowledge domains. To support quantitative assessment of system reliability, an LLM-driven benchmark generation pipeline is developed for automated quality assessment with human-in-the-loop refinement. Experimental results on two complementary benchmarks, IndustrialQA covering diverse industrial systems and BioPrintQA focusing on 3D bioprinting, demonstrate that HAT-RAG outperforms existing RAG baselines, achieving accuracies of 96.00% and 87.65% and precisions of 97.06% and 92.25%, respectively.

---


### 221. [Catching Schemers in the Act: Training Online Monitors to Detect Covert Misalignment](https://arxiv.org/abs/2612.37493)

**<font color=#1a73e8>作者：</font>** Akshat Naik, Thierry Blankenstein, Aditya Sinha 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> As LLM agents work longer with less supervision, oversight increasingly depends on monitors to detect scheming. Prior work typically employs scheming monitors that run asynchronously after the trajectory has completed, at which point harm may be irreversible. We build online black-box, action-only monitors that assess trajectories as they unfold. For this purpose, we construct a pipeline to augment datasets with per-step labels, and introduce timely metrics that credit a flag only while the harm can still be averted. Additionally, an online monitor must be accurate, cheap, and fast: prompted frontier monitors detect well but are costly and slow, while smaller prompted models are cheap but miss critical information. We train open-weight monitors, several of which are Pareto-optimal on both cost-performance and latency-performance curves. Under our approximate evaluation method, our trained Qwen3.8-27B outperforms GPT-5.6 Sol at $14\times$ lower cost and half the latency, as well as Gemini 3.7 Flash and Claude Opus 4.8 at $2.7\times$ and $28\times$ lower cost and slightly lower latency. Only Gemini 3.1 Pro is marginally stronger, at $10\times$ the cost and $2.6\times$ the latency. We further analyze the relationship between the composition of the training mixture and OOD transfer, and find that many residual failures come from monitors misweighing evidence they have seen, rather than missing it. Together, our per-step labels, metrics, and trained monitors offer a practical recipe for low-cost, low-latency oversight of agents as they act.

---


### 222. [Which Weights Should Change, and by How Much? Machine Unlearning with Language Agents](https://arxiv.org/abs/2612.37502)

**<font color=#1a73e8>作者：</font>** Fabio Giampaolo, Stefano Izzo, Sara Amitrano 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> How precisely can a language agent control a learned association once it has identified the relevant weights? In weight-space programming (WSP), language agents inspect and directly modify the parameters of neural networks to alter their behavior. While identifying which weights to change is central to this process, less is known about how agents determine the strength of an intervention. Machine unlearning offers a natural setting for studying this question, since removing the influence of some training examples may require preserving an association supported by others. By varying the removal request for the same network, we can examine how agents adapt their edits to the evidence that remains for the association, using retraining on the retained data as a behavioral reference. We trained six small MNIST classifiers to associate a visual pattern on handwritten threes with the label eight and asked four open-weight language models to remove the influence of either all or half of the mislabeled examples. Although all four agents independently identified the connections carrying the signal from the pattern, their edits brought predictions on marked threes closer to retraining in 46 of 47 cases for full removal but only 14 of 47 for partial removal in the initial study. Reconstructing the intermediate networks revealed that agents sometimes discarded better interventions as validation accuracy improved. In a separate experiment, calibrating the strength of the intervention using the retained training labels improved agreement with the matched retrained classifiers in all six networks, yet reproduced little of the difference in predictions between retained and excluded examples. Our findings suggest that locating the weights underlying a learned association and controlling how strongly it is expressed pose distinct challenges for language agents operating in weight space.

---


### 223. [A Goal-Driven Agentic AI Framework for Autonomous Partial Wave Analysis](https://arxiv.org/abs/2612.37520)

**<font color=#1a73e8>作者：</font>** Benhou Xiang, Shuangshi Fang, Beijiang Liu  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Partial wave analysis (PWA) is an essential tool in the study of hadron spectroscopy, enabling determinations of the quantum numbers, masses, widths, and couplings of hadron states by fitting coherent amplitude models to data. With increasing data statistics and model complexity, PWA becomes time-consuming and computationally demanding, posing a major challenge for conventional expert-driven analyses. We present \texttt{Auto-PWA}, a goal-driven agentic AI framework in which a large language model (LLM) autonomously performs PWA through an iterative loop of model selection, fitting, and physics validation. A deterministic gate enforces the symmetries and conservation laws for each proposed model and supplies guidance from a knowledge base, while a persistent memory maintains the analysis status across successive rounds. In three blind truth level channels of increasing complexity, \texttt{Auto-PWA} reconstructs the correct partial wave models from an empty configuration without human intervention. A controlled comparison shows that both the knowledge base guidance and the memory contribute to reliable autonomous model selection. \texttt{Auto-PWA} thus bridges the capability gap between a general-purpose LLM and the specialised task of PWA, providing an approach to accelerating data analyses.

---


### 224. [Learning What to Remember: Dedicated Memory Writers for Long-Term AI Agents](https://arxiv.org/abs/2612.37536)

**<font color=#1a73e8>作者：</font>** Heng You, Jinyi Liu, Haoran Li 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Long-term memory systems depend on memory writers to extract and organize important information from interaction history, yet a general-purpose LLM guided by prompts alone struggles to simultaneously control information completeness, structural consistency, and output cost. We present MemoraX-Text-Writer-1.0 (MemoraX W1), a family of dedicated memory-writing models built on Qwen3.5-9B, together with the EvalFramework end-to-end evaluation framework and the MemoraX-MemBench private benchmark. Our models use a unified five-field protocol to produce structured, traceable memories. A content-driven multi-route data pipeline provides supervision for two-stage training. Supervised fine-tuning first produces an SFT model, followed by two sequential reinforcement learning phases that use the same reward formulation combining downstream answer quality with an output-length penalty. The first phase places greater emphasis on answer quality to obtain Quality Writer; the second continues from Quality Writer and places greater emphasis on output-length control to obtain Efficient Writer. On the three internal monitoring sets, the Efficient Writer reduces the total number of serialized memory tokens across valid outputs by 52.1% relative to Quality Writer, while mean offline QA decreases by 3.13 points. During evaluation, we hold the answer model and judge fixed, and assess performance on the private benchmark and eight public benchmarks. Across private and public evaluations, the highest score in each setting is achieved by a MemorySystem instance using either Quality Writer or Efficient Writer. Finally, offline experiments on quality-efficiency unification show that directional preference optimization followed by dual-teacher offline distillation enables a single dense model to switch between Quality and Efficient modes through a system prompt, providing a direction for future deployment.

---


### 225. [GroupIndex: Accelerating Sparse Attention via Learned Cross-Query Indexing](https://arxiv.org/abs/2612.37542)

**<font color=#1a73e8>作者：</font>** Hong Liu, Junhan Shi, Lin Niu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> DeepSeek Sparse Attention (DSA) attends to only a few keys per query, but its indexer still scans the entire prefix for every query. This scan can dominate long-context prefill. Reusing selections across layers or activating fewer indexer heads offers speedups bounded by the number of layers or heads, respectively. Filtering key blocks trades summary resolution for recall. Sharing a scan across neighboring queries has no such fixed architectural limit: the group size can vary with query similarity and context length. Yet existing methods average queries within each group and lose accuracy as groups grow. We show that this limitation stems from representation rather than capacity. A shared scan must retain every key selected by any group member. This calls for capturing the maximum relevance of each key across queries, whereas averaging queries dilutes the signal from individual members. We introduce GroupIndex, which trains a Surrogate Indexer to recover the union of the native indexer's per-query selections. The surrogate jointly learns head-wise query aggregation and scoring projections. Training runs offline on activations and selection labels cached once, without loading the backbone. A hardware-aware procedure selects the group width and candidate budget separately for each layer. At inference, the surrogate scans the prefix once per group to propose a shared candidate set. The native indexer then makes each query's final selection from this set. On DeepSeek-V4-Flash, GroupIndex matches the full-scan indexer's accuracy on LongBench-v2, LongMemEval, and RULER across context lengths from 64K to 1M tokens. At 1M tokens, GroupIndex speeds up the indexer by up to $15.7\times$ and end-to-end prefill by up to $1.92\times$.

---


### 226. [Basil 1B: Building a Reasoning Diffusion Language Model with Resource-Efficient Training](https://arxiv.org/abs/2612.37545)

**<font color=#1a73e8>作者：</font>** Andrea Miele, Riccardo Tripodi, Robin Faro 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We present Basil 1B, a one-billion-parameter block diffusion language model trained from scratch to reason about mathematics, code and science. Pretraining and fine-tuning used about 89B tokens and 1,500 H200 GPU-hours on a single node, and the whole pipeline, reinforcement learning included, about $2\times10^{21}$ FLOPs, far less than we estimate for the models we compare with. Basil uses uniform-state diffusion inside blocks of 32 tokens, a diffusion transformer whose middle layers are looped, and self-conditioning between denoising passes. After supervised fine-tuning, we post-train it with reinforcement learning, train three domain experts and merge them, rescaling each merged update so that the sum does not break the model. On four reasoning benchmarks, Basil matches diffusion models of 1.7B to 8B parameters trained with 55 to 185 times more compute, and outperforms autoregressive models of its size. Self-speculative decoders and a dedicated inference engine let it commit several tokens per forward pass: it generates about 900 tokens per second on one H200 at its best accuracy, and more than 1,400 in FP8. We describe the full recipe: the training mixtures, what each stage cost, and the role of each component.

---


### 227. [Possible or Permitted? How Stated Rules Shape What Language Models Count as Possible](https://arxiv.org/abs/2612.37566)

**<font color=#1a73e8>作者：</font>** Xinjie Zhao  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Whether an action counts as possible depends on which facts and norms the word is evaluated against, and ordinary questions leave this choice open. We ask which reading language models adopt by default. Minimal pairs fix a physically easy action and add a sentence that makes it unusual, forbidden or seriously harmful. Two calibration questions, "physically possible?" and "allowed?", locate the unqualified answer between feasibility and permission. When a rule forbids the action, models deny that it is possible, and three of six still affirm that it is physically possible. A pre-registered study on 40 held-out scenarios confirms the rule effect in all six models, across four languages. What enters the reading is an explicit prohibition. An arbitrary rule raises denial far above a recommendation in every model, a rule with a substantive reason raises it no further, and serious harm described without a rule raises it less, although models judge the harmful act impermissible. Possibility also follows how the rule works in practice, because describing non-compliance as habitual lowers denial in every model while the action stays forbidden. Rule-driven denial is already present in a base checkpoint. In one model it reaches the options that are generated and the probabilities that are forecast, and asking for physically possible options halves this narrowing. Evaluations and agents that need the set of feasible actions should therefore ask about feasibility and permission separately.

---


### 228. [Focal Credit Assignment for Ultra Long-Horizon Agentic Reinforcement Learning](https://arxiv.org/abs/2612.37570)

**<font color=#1a73e8>作者：</font>** Shengda Fan, Zihao Tang, Shengze Huang 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Training long-horizon large language model (LLM) agents with outcome-based reinforcement learning poses a credit-assignment challenge. GRPO assigns the same trajectory-level advantage to all actions, despite their different contributions to task success. Through a policy-gradient analysis, we identify two sources of mismatch between this trajectory-level advantage and the ideal action-specific credit: value shifts inherited from preceding history and stochasticity in subsequent interactions. Empirical analysis further reveals that sharp value changes are concentrated at a small fraction of actions. Motivated by these observations, we propose FocalRL, which tackles long-horizon credit assignment through local action repair. Specifically, an LLM-based locator first identifies consequential errors in failed trajectories and generates rubrics specifying the desired corrections. Then, we restore the interaction state before each identified error and sample bounded local continuations, which are evaluated against the repair rubrics. We combine these rubric-scored local groups with outcome-scored full-trajectory groups for policy optimization, providing targeted supervision that mitigates history value offsets and reduces the influence of downstream stochasticity. Experimental results show that FocalRL outperforms GRPO and most related methods under same rollout budget on representative agentic search and coding benchmarks, including BrowseComp, GAIA, and SWE-bench Verified. Notably, our deep research agent built on Qwen3.5-9B achieves 57.9% accuracy on BrowseComp, setting a new state-of-the-art among sub-10B models. Our code is available at this https URL.

---


### 229. [AlienLab: Discovering Counterfactual Scientific Laws through Visually Grounded Experimentation](https://arxiv.org/abs/2612.37602)

**<font color=#1a73e8>作者：</font>** Wangyu Feng, Ziyu Chen, Zheyuan Yang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We introduce AlienLab, a benchmark for evaluating whether AI agents can discover new scientific laws through their own experiments. AlienLab consists of 116 ray-traced 3D laboratories built from university-level experiments in physics, chemistry, biology and earth science, with three instances each and 348 in total. Compared to prior benchmarks, AlienLab features three key advancements. First, each instance replaces one to three real-world laws with alien laws that are new to the agent yet known to the evaluator. Second, agents discover laws as in a real laboratory, operating its instruments and observing in images every outcome that an alien law affects. Finally, AlienLab evaluates discovery beyond prediction: a law counts as grounded only when the agent's hypothesis predicts held-out tests and the agent's own experiments support it. Our evaluation of 20 models highlights a significant performance gap between the best proprietary and open-weight models. An attempt is complete when the agent grounds every alien law and claims no change that the laboratory does not have. GPT-6.3-Astra completes 80.2% of instances, while the best open-weight model (i.e., DeepSeek-V4.1-Flash-1214) completes 14.7%. Error analysis and control experiments show that open-weight models often misread their images and claim changes that the laboratory does not have. Test-time scaling shows that more reasoning effort helps every model we test. These findings offer insights for developing AI scientists that discover new laws through their own experiments.

---


### 230. [Learning from Partially Corrected Labels: A Framework for Human-in-the-Loop Data Curation with Statistical Guarantees](https://arxiv.org/abs/2612.37605)

**<font color=#1a73e8>作者：</font>** Ren Yin, Katsuhiko Ishiguro, Masaharu Hirose 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language models rely heavily on high-quality data, making annotation and curation central to their development. As models become more capable, curation is increasingly shifting from labeling from scratch toward reviewing, correcting, or rejecting existing outputs. These workflows naturally produce before/after correction records, a structure largely overlooked in conventional learning from noisy labels. We formalize this setting as \emph{Learning from Partially Corrected Labels} (PCL), where every instance has a potentially noisy label and a subset additionally reveals its correction. We show that this additional observation fundamentally changes identifiability under instance-dependent label noise: while the noise process is generally non-identifiable from noisy labels alone, partial correction pairs make the underlying correction process identifiable under mild audit conditions. Building on this result, we develop a learning framework with finite-sample guarantees, yielding an $O(1/\sqrt{n_e})$-type correction estimation rate under an additional estimation-rate condition. We evaluate PCL across image and text settings, including human-noise benchmarks and historical curation data, and further translate the approach into a real annotation pipeline through a prospective user study. Our results show that correction histories provide reusable supervision for improving downstream learning and data curation, suggesting a promising direction for future human-AI annotation systems.

---


### 231. [AttuneKV: Receiver-Aware KV-Cache Handoff for Efficient Multi-Agent Inference](https://arxiv.org/abs/2612.37607)

**<font color=#1a73e8>作者：</font>** Hung-Chun Lin, Ching-Lun Tai, Cheng-Yeh Chen 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Multi-agent large language model (LLM) systems frequently process messages generated by other agents. When agents share a model, the sender's key-value (KV) cache can be transferred to avoid redundant prefilling, but the imported cache is context-dependent and may not match the receiver's context. Moreover, the receiver may need only part of the message during decoding. KV handoff therefore poses two receiver-side resource decisions: where to spend recomputation and which transferred entries to keep in memory. We present AttuneKV, the first KV handoff method to study how to efficiently bring both receiver time to first token (TTFT) and memory below dense prefill. AttuneKV forwards only the first receiver-side token after the message, before any recomputation. Its layerwise attention ranks message positions for recomputation, while the attention-output change induced by removing each entry ranks positions for retention. The same observation supports both decisions without forwarding the incoming message positions for selection or maintaining a persistent KV reference pool. At 12,288 incoming tokens, AttuneKV achieves a 2.92x TTFT speedup over dense prefill, 1.45x over RelayCaching, and 1.12x over CacheBlend. It also reduces KV-handoff memory by 2.0x relative to dense prefill, CacheBlend, and RelayCaching (0.75 vs. 1.50 GiB of message KV), and it avoids the persistent anchor pool of KVCOMM, which occupies about 24 GiB. On a long-message workload of about 10K input tokens, it reaches 76.95% accuracy against 77.10% for dense prefill, and across math problem solving, broad-domain knowledge evaluation, and code generation, the largest drop relative to dense prefill is 3.56 pp.

---


### 232. [Simulating Democratic Deliberation: Representing Pluralistic Preferences through Electoral Systems in Multi-Agent LLMs](https://arxiv.org/abs/2612.37618)

**<font color=#1a73e8>作者：</font>** Ryan Faulkner, Stanisław Szufa, Dan Hoyer 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Citizens often hold diverse and conflicting viewpoints, which make faithful representation of plural interests a core challenge in multi-party democracies---and in pluralistic alignment for multi-agent LLMs, where it remains unclear which collective decision-making mechanisms best reconcile competing preferences. To address this, we present VoteSim, a framework to simulate a wide range of electoral systems across sociopolitical topics and a diverse set of personalized voter LLM agents. We draw on a rich persona modeling dataset, a range of relevant sociopolitical topics, and prevalent legislative procedure to generate social policy through deliberation. Voting agents then rank their preferred policy to determine how electoral systems can satisfy group preference. Detailed empirical analysis reveals that pluralistic alignment in multi-agent LLMs on important sociopolitical issues is best achieved through proportional electoral representation, reflecting outcomes among multi-party systems in human society.

---


### 233. [Quality- and Difficulty-Aware Data Selection for Multilingual Extraction](https://arxiv.org/abs/2612.37620)

**<font color=#1a73e8>作者：</font>** Duong Minh Le, Wei Xu, Alan Ritter  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Training on translated data is widely used to improve multilingual capabilities, particularly for low-resource languages. However, translated data can contain noise, making effective data selection crucial. While data quality can help identify noisy instances, it does not indicate how informative an instance is for learning. We therefore propose selecting translated data by jointly considering data quality and example difficulty. We study this approach in extraction tasks, where predictions are made over words or phrases and must be precisely grounded in the input text. Such tasks pose a particular challenge for translation: label annotations may become invalid after translation even when sentence-level translation quality is high. We find that standard machine translation metrics fail to capture such errors, motivating the use of label transfer accuracy, which we assess using an LLM-as-a-judge. We evaluate our selection strategies by fine-tuning an LLM on English extraction tasks and their translations into 20 languages. Our results show that selection based on quality alone generally outperforms random selection, while additionally prioritizing high-quality instances within a target difficulty range yields further improvements on 8 evaluation datasets. Finally, fine-tuning on translated data remains beneficial even for LLMs with strong multilingual capabilities, outperforming few-shot prompting on 6 of 8 datasets.

---


### 234. [Do LLM Debaters Mention the Votes That Change Their Answers?](https://arxiv.org/abs/2612.37633)

**<font color=#1a73e8>作者：</font>** Yaroslav Rogoza  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> When a language model changes its mind about which argument is more convincing, does its explanation mention the votes that swayed it? Three copies of a model judged each of 499 argument pairs. After a two-to-one split, we replayed the dissenter's decision eight times with the votes and eight times without them. The relative reduction in switches when we hid the votes estimates the minimum share that required the message. Across three models, this bound exceeded the share of explanations with a detected peer reference by 17.7 to 32.1 percentage points, even when we asked what prompted the switch and counted missing labels as mentions. In an exploratory comparison with the same choices presented as random draws, the gap remained positive for DeepSeek and GLM but was inconclusive for Qwen. In 872 exam replies across five models, Gemma detected peer references in at least four in five reasoning traces but fewer than one in ten explanations from the same replies.

---


### 235. [Trust, but Countersign: Building the Laboratory Around Pathology Agents](https://arxiv.org/abs/2612.37636)

**<font color=#1a73e8>作者：</font>** Wenhao Zhang, Zhongliang Zhou, Yi Ping 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> When a pathology agent finds a metastasis on a gigapixel slide, it can point to the lesion. But when it reports no metastasis, the evidence lies in how thoroughly it searched. How can we verify that search independently of the agent's own account? With the search record fixed, 12 of 15 evaluable LLM judges gave incorrect answers higher scores on average after we added an unsupported claim of complete screening. To address this problem, we draw on the division of labor in a pathology laboratory, where the reader signs the report and the laboratory oversees the examination. Our environment, SlideTwin, records every view an agent receives. Across nineteen systems, correct negative answers rested on a median 1.6% of the tissue. Our agent-agnostic harness, Countersign, controls the survey order, examines flagged fields at high magnification, and returns disagreements to the agent for review. The agent signs and the laboratory countersigns. Under exchangeability, the 95% upper confidence bound on false certification for slides with macrometastases is 3.8% for any agent policy. On CAMELYON17, Countersign raised mean balanced accuracy across twelve agents from 49.3% to 63.7%. More broadly, across eight standard slide benchmarks, Countersign improved accuracy in 49 of 56 paired comparisons.

---


### 236. [PurpAgent: Integrating Security Reasoning into Coding Agents](https://arxiv.org/abs/2612.37651)

**<font color=#1a73e8>作者：</font>** Yifeng Ding, Zhe Wang, Haoyu Zhai 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Large language model (LLM) agents increasingly automate software development, yet functionally correct implementations can still introduce security vulnerabilities. Integrating security review into these agents requires feedback that supports successful repair within a limited execution budget. In this paper, we introduce PurpAgent Harness, the first scaffold that seamlessly integrates security reasoning into coding agents. Its key idea is to translate repository evidence into explicit security obligations that guide verification and repair in the original coding trajectory. We further develop PurpAgent 27B by applying mutual supervised fine-tuning on synthesized coding and security-review trajectories, equipping a single model to perform both agent roles natively. On SusVibes, PurpAgent Harness improves the joint functional and security pass rate (SecPass) by 2.15-14.52 percentage points over mini-SWE-agent across seven LLM backends, while maintaining or improving the functional pass rate (FuncPass) in general. Within the same harness, PurpAgent 27B achieves 36.56% FuncPass and 17.74% SecPass, improving over its base model by 11.29 and 6.99 percentage points, respectively, and leading open-source models of comparable size on both metrics. Third-party red-teaming further shows that PurpAgent Harness increases the proportion of Secure Apps from 35.0% to 55.0% with PurpAgent 27B, demonstrating improved robustness against adaptive exploitation attempts.

---


### 237. [OTLA: Weighted Layer Alignment via Optimal Transport for Model Transfer Across Depths](https://arxiv.org/abs/2612.37670)

**<font color=#1a73e8>作者：</font>** Lorenzo Benedetti, Simone Magistri, Aniello Panariello 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Task vectors encode task-specific adaptations as layer-wise differences between fine-tuned and pre-trained model weights. Existing re-basin methods transfer task vectors from a source to a target architecture by aligning layer representations, but rely on predefined layer correspondences when model depths differ. To relax this constraint, we extend these methods with a weighted formulation that assigns correspondence weights between source and target layers. For each target layer, these weights combine representations from different source layers for alignment and their corresponding layer-wise task vectors for transfer. To jointly estimate these weights, we propose Optimal Transport Layer Alignment (OTLA), a training-free method that casts layer correspondence estimation as a relaxed optimal transport problem. Using a small unlabeled calibration set, OTLA defines a transport cost combining representational dissimilarity using Centered Kernel Alignment with a relative-depth prior. Relaxed marginal constraints allow unequal contributions across source and target layers. Our approach supports expansion and compression across model depths in vision and language models without source architecture modification or additional fine-tuning. Across eight vision tasks, three Vision Transformer scales, and both model expansion and compression, OTLA achieves the highest average accuracy when integrated into existing re-basin methods. On Qwen2.5, it improves all four IFEval metrics in both expansion and compression. Code is publicly available at this https URL

---


### 238. [Bandera: A Cascaded Multimodal Full-Duplex System with Audio-Visual Turn-Taking](https://arxiv.org/abs/2612.37717)

**<font color=#1a73e8>作者：</font>** Zeyuan Yang, Jiaben Chen, Yuncong Yang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> During a shared activity, an AI assistant may need to interrupt its own explanation, speak up after a prolonged silence, or remain quiet despite changes in the surrounding scene. Making these decisions requires understanding both the user's intent and the evolving visual context. We present Bandera, a cascaded multimodal full-duplex system that decouples reasoning from real-time turn-taking. A vision-language model interprets user requests and specifies what visual events to monitor, while a separate turn-taking model continuously processes audio and video to determine when to speak, wait, or interrupt. External ASR and TTS modules handle spoken interaction, allowing us to upgrade each component independently. This design enables existing vision-language models to participate in full-duplex interaction without additional training of the underlying reasoning model. On AV-DuplexBench, Bandera achieves an overall interaction score of 70.4 with Qwen3.8-27B, outperforming GPT-Realtime-2.1 by 17.7 points. Through controlled experiments, we investigate how visual guidance, temporal context, and dialogue history affect interaction decisions. Our results demonstrate the potential of modular architectures for real-time multimodal interaction and highlight the remaining challenges in determining when an assistant should intervene.

---


### 239. [Is Holm Correction the New "Delve"? Tracing AI Influence on Research Design in ICLR Submissions](https://arxiv.org/abs/2612.37726)

**<font color=#1a73e8>作者：</font>** Mona Schirmer, Edward Eichhorn, Metod Jazbec 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> LLMs now assist with every stage of AI research, from ideation and implementation to literature search and writing, and fully automated AI scientists seem within reach. But to what extent do LLMs already shape the choices of human researchers? We extract the research idea (problem, method, and evaluation) of all 100K papers submitted to ICLR from 2017 to 2027 and track how the toolkit researchers use to solve technical challenges evolves over time. Surprisingly, decades-old statistical techniques such as Holm correction spiked in 2027 as sharply as recent breakthroughs like agent harnesses. Unlike 99% of spiking tools in past years, however, 30% of tools in 2027 cannot be traced to a recent paper that popularized them, suggesting that LLMs recommended them. We find that the 28 tools that don't originate from recent work are a core contribution in 10% of the papers that use them. Our findings suggest that LLMs already heavily influence evaluation practices and are beginning to shape the design of new methods.

---


### 240. [Nested-MoE: Learning a Model Family Across Memory Budgets from One Pretrained MoE](https://arxiv.org/abs/2612.37744)

**<font color=#1a73e8>作者：</font>** Chongjun Tu, Wei Cheng, Peng Ye 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Mixture-of-experts (MoE) models activate few experts per token yet keep all routed experts in memory, so one fixed checkpoint cannot serve diverse memory budgets. Training separate checkpoints per tier multiplies storage, whereas width-sliced supernets distort pretrained projections, one-shot pruners break reasoning closure, and conventional joint distillation can disrupt correct predictions at smaller budgets. We present Nested-MoE, a lightweight two-stage framework that adapts one pretrained MoE into a strictly nested family of intact-expert sub-models across memory budgets. First, recalibrated backward expert ordering removes intact experts across memory boundaries using signed cross-expert interactions, refreshed layer inputs, and ending-position retention to preserve reasoning closure. Second, verifier-protected joint distillation trains pairs of sub-models on the same offline teacher responses. When the smaller sub-model passes verification, we block the larger sub-model's direct weight gradients on their overlapping routed experts for that prompt. Across seven multimodal MoE backbones (Qwen, GLM, and DeepSeek) and nine benchmarks, Nested-MoE achieves higher average accuracy than static expert pruning baselines before recovery, exceeds width-sliced supernets by 10 to 36 points after recovery, and surpasses Sandwich KD on six models. For example, at half capacity, Qwen3.5-35B-A3B retains 97.1% of teacher accuracy with 45.9% less BF16 weight memory, and DeepSeek-V4.1-Flash retains 98.4% with 134.5 GiB (28.8%) less memory. Our code is publicly available at this https URL and our models at this https URL.

---


### 241. [UniVA-Skill: A Full-Stack Agent Harness for Video Production Automation](https://arxiv.org/abs/2612.37753)

**<font color=#1a73e8>作者：</font>** Minghui Guo, Linghao Liu, Meng Luo 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video models can now render shots that hold up in an advertisement or a short film. A single prompt still rarely yields a film that a client would accept. Commercial work must follow the brief, keep production craft consistent across shots, and remain accountable and editable after delivery. We present UniVA-Skill, an open-source full-stack harness that equips the UniVA Plan-Act agent for this kind of production. The harness packages production knowledge as 99 Skills and seven Pipelines over 33 media tools. One protocol serves coding agents, a resumable service, and a Web timeline editor. Two mechanisms carry a creator's decisions from brief to film. Skill-to-Workflow Planning turns the brief into a storyboard for review, an execution contract with frozen prompts, and checks for the output. Approval-Bound Execution lets a media call run only if it matches the plan version that a person approved. In two paired Seedance 2.5 examples, the planned films meet 16 of 16 brief criteria and direct generations meet 11 of 16. Only the planned films show the pursuit across cuts and the camera entering a noodle bar. The same records also locate a failure. At 12.75 s, the chase film cuts within a camera move that the plan and the request both specify as continuous.

---


## ⚠️ 待复核论文

> 以下论文保留内部待复核标记，并统一放在大模型章节末尾。

### 242. [HERMES: A Pre-trained Foundation Model for Intraday Forecasting](https://arxiv.org/abs/2612.35709)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Alexandros Iosifidis  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Forecasts of intraday volatility and volume are central to trade execution and risk control, and one-minute bars are the most widely available data for such forecasts. At the same time, the price levels, volatility and volume of different stocks differ by orders of magnitude and their statistical properties change over time, which commonly leads to stock-specific or task-specific models. In this paper, we introduce HERMES, a Transformer encoder pre-trained on 22.5 years of one-minute bars of the 500 most traded US stocks. It uses a scale-free input window representation and a daily context token, which allow a single model to serve nearly 2,000 stocks without stock-specific calibration, and learns quantiles of path functionals (the highest high, the lowest low, the close, the volume and the realized volatility) over horizons of 5 to 60 minutes. In our experiments on intraday volatility and volume forecasting over a chronologically held-out 17-month period, we show that fine-tuned HERMES is better than its competition on next-hour forecasts, and it has the lowest error among the supervised methods on rest-of-day forecasts.

---


### 243. [ARVA: Evaluating Geographic Robustness in Earth-Observation Foundation Models for Agricultural Deployment](https://arxiv.org/abs/2612.35743)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Akshith Garapati, Rajiv Ranjan, Dharmendra Saraswat 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Earth-observation foundation models (EOFMs) are commonly evaluated with lightweight probes over frozen representations. Their geographic generalization is typically summarized by a single in-distribution to out-of-distribution (ID-OOD) gap, from a probe trained on source regions and tested on a held-out region. This gap depends on evaluation design and cannot tell deployers how to recover from a transfer failure. We introduce ARVA (Agricultural Robustness across Varied Areas), a protocol that scores probes on the same target-region test examples under three label scenarios: source labels only, a fixed budget mixing source and target labels, and target labels only. It also varies how held-out regions are defined, reports every region, and compares each EOFM representation with raw satellite inputs. We show that the ID-OOD gap misses key aspects of what a deployer needs. Target-region labels improve every setting, and replacing a quarter of a fixed label budget with them gains 1.6-14.8 points on four benchmarks and 7.1-17.7 on a fifth. The ID-OOD gap only partly predicts these gains. Beyond labels, the split definition moves scores by up to 20 points, benchmark averages hide near-zero regional performance, and learned representations do not consistently outperform raw inputs. We release ARVA's splits, cached embeddings, and evaluation harness.

---


### 244. [Deconstructing Time-Series Foundation Model: From Architecture to Attribution](https://arxiv.org/abs/2612.35789)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Gerardo Pastrana, Anoushka Vyas, Sina Khoshfetrat Pakazad 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Recent time series foundation models introduce many design changes simultaneously and are evaluated predominantly on forecasting, which obscures which design components contribute to their performance and on which tasks. This work investigates how the tokenizer, the Transformer block with its position encoding, the attention support across channels, the pretraining objective, and the synthetic data generator affect a simple patch Transformer pretrained under a single recipe. These design components are varied progressively under a fixed compute budget. Each model is evaluated as a zero-shot forecaster and, with its encoder frozen, on classification, anomaly detection, and long horizon forecasting. The results show that the design components that shape the frozen embeddings differ from those that shape zero-shot forecasting. Some convolutional tokenizers and a latent prediction term in the style of I-JEPA improve classification and anomaly detection but increase the zero- shot error, the position encoding mainly affects zero-shot forecasting and depends on the tokenizer, and factored attention across channels and the alternative synthetic generators change the scores only marginally. These findings indicate that the benefit of a design component depends on the task for which the model is used

---


### 245. [Equilibrium of Thoughts: Reasoning as Iterative Stabilization Under Adversarial Probing](https://arxiv.org/abs/2612.35826)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Ning Liu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Reasoning frameworks from Chain-of-Thought to Tree-of-Thoughts are constructive: they build an answer step by step, so a single early error cascades and is rarely caught. We propose Equilibrium of Thoughts (EoT), which reframes reasoning as stabilization under adversarial probing: generate an answer, attack it for the single strongest objection, revise if the attack lands, and repeat until the critic concedes. The accepted answer is the reasoning equilibrium, motivated by fixed-point, argumentation, and game-theoretic perspectives. Our central finding concerns who should attack. Self-critique helps, but the bottleneck is the critic. Holding the reasoner fixed and varying only the adversary, we show a strong cross-model critic gives the largest gains: it rescues a weak reasoner (+20 on AIME for a 32B model) and lets critic capability substitute for reasoner capability, while a same-family critic helps less, and of two equally accurate critics the one whose errors overlap less with the reasoner's helps more. This prompt-only recipe helps across math, science, code, and multi-hop QA, including benchmarks where multi-agent debate degrades accuracy, and with a self-critic it is statistically indistinguishable from debate at about 60% of its tokens. Finally, EoT wraps an initializer instead of replacing it: composed on Tree-of-Thoughts with the same critic, it reaches 93.3 on AIME-2024 (86.7 for ToT alone), at the cost of tree search. Adversarial critique thus complements constructive reasoning: the stronger the initializer, the higher EoT reaches.

---


### 246. [End-to-End Scaling Ladders via Item-Response Scaling Laws](https://arxiv.org/abs/2612.36051)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Cole Hawkins, Tijmen Blankevoort  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Scaling ladders provide a strong methodology for hill-climbing in pretraining but are uncommon in post-training. This is a major development efficiency challenge as relative post-training compute allocations grow and base model sizes increase. Inspired by observational scaling laws and Item Response Scaling Laws, we pretrain and post-train a ladder of 16 models at five sizes and fit item-response capabilities to their answers on 15 benchmarks. From 470M to 8B, we observe that latent capability is log-linear in compute. When fitting held-out models' benchmark scores, item-response capability estimation reduces mean absolute error 1.7-2.5X relative to the best bits-per-byte (BpB) link function. More importantly, scaling ladders based on latent capability enable us to measure post-training effects across scales, which base-model BpB cannot. For instance, SFT+GRPO acts as a 1.84X compute multiplier over SFT alone.

---


### 247. [CoverPipe: A New Communication Protocol for Low-Bandwidth Pipeline Parallelism](https://arxiv.org/abs/2612.36109)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Hyunji Jung, Jinseok Chung, Namhoon Lee  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Pipeline parallelism partitions large models across multiple accelerators to overcome single-device memory limits, but inter-stage communication poses a severe bottleneck under bandwidth-constrained networks. While recent extreme compression techniques show promise in reducing communication volume, we uncover a fundamental structural limitation: they project representations into a static, data-oblivious subspace, which severely restricts representational capacity and starves orthogonal latent dimensions of gradient updates. We formalize this failure mode under a unified analytical framework, demonstrating both theoretically and empirically that fixed projections impair model trainability. To address this issue, we propose CoverPipe, a new pipeline-parallel training scheme based on input-adaptive sparsification. CoverPipe dynamically preserves salient features per sample on the critical path, while asynchronously transmitting residual components during idle communication windows to restore full representational capacity and gradient flow. Comprehensive evaluations on standard and MoE Transformer workloads across 60-500 Mbps networks demonstrate that CoverPipe outperforms both uncompressed and compressed baselines in wall-clock convergence while maintaining high throughput. Under Chinchilla-optimal training budgets, CoverPipe consistently outperforms existing compression methods across compression ratios from 8x to 128x, demonstrating robust long-horizon optimization. Experiments on models up to 1B parameters further confirm the robustness of CoverPipe, establishing it as an effective and practical solution for pipeline parallelism over commodity networks.

---


### 248. [NILES: A Circuit Language for Foundation Models in Generative Physical Design](https://arxiv.org/abs/2612.36133)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Arash Hassibi, Pouria Mistani, Soheil Nazar Shahsavani  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> NILES is a language that represents an implemented circuit as aligned token sequences, analogous to SMILES for molecular graphs. Each sequence is a traversal with branch delimiters for fan-out and paired markers for reconvergent loops, and aligned tracks carry relative pointers, logic function, electrical characterization, and physical implementation. A single grammar describes the inside of a standard cell, a routed net, and a connected netlist subgraph, so transformers can read circuit structure and physics from the same aligned sequence, with no separate graph encoder. NILESformer is a foundation model for circuits built from three such transformers: cell2vec, net2vec, and netlist2vec encode the three levels, where netlist2vec composes the cell and interconnect states into a contextual representation of the subgraph. Trained on an optimized design and controlled perturbations evaluated with a commercial place-and-route tool, NILESformer jointly learns two capabilities: a prior over the cell variants that the place-and-route flow selects and a differentiable predictor of timing, power, leakage, and area. As a first demonstration, it sizes the cells of a subgraph with masked discrete diffusion, which resolves their variant tokens step by step: the prior proposes likely choices and the predictor steers them toward the optimum of the sizing objective, replacing candidate-by-candidate tool analysis without enumerating every combination of cell variants. On unseen stages of an industrial 7 nm block, NILESformer achieves sub-picosecond timing accuracy (0.29 ps median error) and, when used as a differentiable simulator, finds the global optimum of its sizing objective on 98% of enumerable subgraphs and processes 666 subgraph-sizing calls per second on four A100 GPUs. Inside a commercial place-and-route tool, NILESformer repairs 67-71% of stages whose timing limits are tightened by 10%.

---


### 249. [Minecraft-CoT: Rethinking Reasoning Supervision for Embodied Agents](https://arxiv.org/abs/2612.36183)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Hongbo Jin, Junfu Pu, Zixiang Liu 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Supervising decision-time reasoning in embodied agents faces a fundamental information asymmetry: an offline annotator of a recorded demonstration observes the executed action and its outcome, whereas the acting policy must decide from pre-action context alone. In Minecraft, where agents coordinate first-person visual observations, interface cues, and interaction history over long horizons in a partially observed world, unrestricted retrospective annotation risks teaching rationales that presuppose future outcomes rather than observable decision cues. We present Minecraft-CoT, a framework and dataset that decouple retrospective explanation from decision-time chain-of-thought (CoT) supervision. Minecraft-CoT selects sparse candidate decision points at control transitions, uses a forward teacher pass to draft structured thoughts strictly from pre-action observations and interaction history, restricts hindsight feedback from a reviewer pass to a closed-vocabulary cue category that prompts re-inspection of pre-action evidence, and applies a dedicated verifier pass to check pre-action visual grounding and action compatibility, preserving the original action-only target whenever verification fails. Applying this pipeline to OpenHA demonstrations yields the Minecraft-CoT dataset (199,748 trajectories, 5.58M action steps, and 390,754 verifier-retained thoughts). Under matched backbone, data, and optimization budgets, MC-CoT-SFT improves All-task success over the action-only TextVLA baseline from 26.2% to 29.2% on Embodied tasks and from 9.8% to 11.4% on Combat tasks, while online reinforcement learning (MC-CoT-RL vs. TextVLA-RL) amplifies these gains from 35.1% to 44.5% (+9.4 percentage points) on Embodied and from 20.8% to 29.8% (+9.0 points) on Combat.

---


### 250. [OligoBench: Benchmarking Foundation Models for Biological Feature Discovery in Oligonucleotide Design](https://arxiv.org/abs/2612.36282)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Pedram Hosseini, Alexander J. Kral, Poorya Hosseini  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Machine learning approaches to oligonucleotide design typically predict activity from predefined molecular representations, leaving much of the biological context of the RNA target outside the representation-learning problem. We introduce OligoBench, a framework for benchmarking whether general-purpose foundation models can autonomously discover biologically informative features for oligonucleotide design. Rather than predicting activity directly, models receive an oligonucleotide and its complete target transcript, without the binding site or activity label, and return executable feature functions evaluated through fixed downstream predictors. Across four activity datasets spanning antisense oligonucleotides (ASOs) and siRNAs, foundation models from multiple model families consistently improve over oligonucleotide-only baselines. The models recover relevant target context, construct distinct representations, and produce clear differences in predictive gains across model families and datasets. OligoBench provides a reusable benchmarking framework for comparing biological feature-discovery capabilities across foundation models and for extending evaluation to new model generations, RNA-targeting modalities, datasets, and prediction endpoints. Fully reproducible code for running the experiments, and for evaluating any new model in the same harness, is available at this https URL.

---


> [!TIP]
> 当前位于：**201-250**（第 5/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | **201-250** | [251-261](./part-06.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
