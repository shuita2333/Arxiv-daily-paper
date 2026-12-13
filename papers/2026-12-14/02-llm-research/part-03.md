# 🧠 大模型相关研究 | 2026年12月14日

> 本类共 **242** 篇论文：已确认 **223** 篇，待复核 **19** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**101-150**（第 3/5 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | **101-150** | [151-200](./part-04.md) | [201-242](./part-05.md)

---

### 101. [HeCo: Fast-Slow Hebbian Co-Processors for Frozen Language Models: Compositional State Tracking with Single-Token Answers and Optimizer-Free Updates](https://arxiv.org/abs/2612.16354)

**<font color=#1a73e8>作者：</font>** Qifei Wu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Following a sequence of state-changing instructions requires remembering each entity's episode-specific starting state while reusing or revising the underlying transition rules across episodes. To isolate these two memory functions without modifying pretrained weights, we introduce HeCo, an external fast-slow Hebbian co-processor placed between the final normalization layer and vocabulary head of frozen dense (4.63B) and mixture-of-experts (25.23B) Gemma 4 models. Within each episode, fast outer-product memory binds entity names to initial states and resets afterward; across episodes, a 4 KiB slow bank updates four transition operators from paired feedback via local cross-covariance averaging. Trained solely on single-step examples, the interface composes supplied multi-step operator chains internally and emits a single answer token. On symbolic benchmarks, substituting another episode's fast bindings drops single-step accuracy from 100% to 12.32% on both backbones, whereas rebuilding cleared slow operators from paired feedback restores 100% with the interface fixed. On 512 post-freeze three-step episodes per backbone using new entity names and a held-out initial-state phrasing, six frozen checkpoints average 43.73% exact match on Dense and 94.15% on MoE, compared with 0.27% and 0.00% for 160-token native prompts that nearly always hit the generation limit. After an unannounced rule switch, step-1/8 local averaging reaches the steady-state recovery threshold across all 16 stream conditions per backbone without an optimizer (while an online gradient bank recovers throughout at higher cumulative accuracy), and support-free norm-scaled readout leaves all 320 GSM8K greedy prefixes unchanged ($\Delta\mathrm{NLL} \le +8.56 \times 10^{-6}$ on WikiText-103).

---


### 102. [ResiSight: Adapting Decoders to Visual Token Compression via On-Policy Self-Distillation](https://arxiv.org/abs/2612.16368)

**<font color=#1a73e8>作者：</font>** Jiatong Si, Zhengyang Liang, Zhihan Zhang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Visual-token compression speeds up vision-language models, but the discarded tokens can hold evidence the model needs. Adapting the decoder to the retained tokens helps, yet supervised fine-tuning learns only from reference responses, not from the errors a compressed model makes in its own generations. On-policy self-distillation (OPSD) supervises these generations with a teacher that sees all visual tokens, but its targets can depend on evidence the student no longer has, which can teach the student to hallucinate. We present ResiSight, an OPSD framework that adapts one decoder across visual-token budgets while regulating this guidance. Our key idea is to query the same teacher on each student prefix with all visual tokens and with only the retained ones: since the two views differ only in visual input, their disagreement indicates reliance on removed evidence. A Cross-Budget Compatibility Gate (CBCG) turns this disagreement into a soft weight on full-view supervision, and Paired Hellinger Rescue (PHR) focuses distillation on response positions whose predictions the image stabilizes. On Qwen3.5-9B at $11.1\%$ token retention, ResiSight outperforms the compressed model and six training-based baselines on four benchmarks, even with FastV and PyramidDrop rankings unseen in training. At $1\%$ retention, it improves basic OPSD on three hallucination benchmarks and affirms absent objects less often.

---


### 103. [SLEA: Shared Locality-Preserving Editing for All Languages](https://arxiv.org/abs/2612.16371)

**<font color=#1a73e8>作者：</font>** Xiang Liu, Changjiang Gao, Ruoxi Zhou 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Multilingual knowledge editing faces an efficacy-locality tradeoff that many prior methods move along rather than push forward: either to edit in every target language for higher language-wise efficacy, costing multiple writes and perturbing unrelated knowledge more (lower locality); or to edit only in one language (often English) for higher locality, but having weaker efficacy in other target languages. In this paper, we propose SLEA (Shared Locality-preserving Editing for All languages), which pushes this Pareto frontier forward with one shared key-value target per fact, using: (1) a shared key constructed by a max-min quadratic program over language-specific firing scores; (2) a shared target value fitted across target languages using negative log-likelihood and KL-divergence losses; and (3) zero-residual neighbor-subject protection constraints at selected positions in neighboring prompts to reduce leakage. Across four base models (sized 7-14B) on Multi-CounterFact, SLEA improves locality over the compared write controls. On Qwen3-8B, this advantage persists across all four tested edit scales and is particularly pronounced after a thousand-fact edit. Diagnostics on the same model further show that a covariance-weighted firing score tracks residual-coefficient magnitudes in joint edits, while SAE features show stronger English identity in shared-key outputs and stronger non-English identity at language-specific keys.

---


### 104. [Trans-KV: Geometry-Decoupled Dual-Regime Streaming Quantization for Heterogeneous Long-Context KV Caches](https://arxiv.org/abs/2612.16389)

**<font color=#1a73e8>作者：</font>** Qifei Wu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> A model that compresses a document's key-value (KV) cache before users ask questions must preserve passages whose relevance is still unknown. In a fixed-width comparison on Gemma-4, rotating keys and values raises attention error on a dense model with separate projections and lowers it on a sparse mixture-of-experts (MoE) model with shared projections. We introduce Trans-KV, a streaming quantizer that retains every global cache position. Blockwise key-value alignment selects the candidate representations, and observed prefix queries guide bit allocation across key channels and value positions without external calibration. At a nominal 384 bytes per token per KV head, Trans-KV reduces geometric-mean full-context attention-output normalized mean-squared error (NMSE) by 64.8% on the dense model and 81.2% on the sparse model relative to a two-bit KIVI-style baseline. For inputs up to 16,384 tokens, the 448-byte configuration meets a prespecified 0.02 non-inferiority margin against bfloat16 (BF16) on scores pooled across six task groups, using the mean paired difference on the dense model and the 10% trimmed mean on the sparse model. At 128K tokens, the two configurations use 19.6%-27.6% of BF16 logical KV storage; the unfused decoder is slower than BF16 on single requests.

---


### 105. [CoRoll: Fast and Memory-Efficient Mixed-Version Rollout for Asynchronous RL Post-Training](https://arxiv.org/abs/2612.16393)

**<font color=#1a73e8>作者：</font>** Zhiqiang Tan, Sijie Wang, Wenxiang Lin 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Reinforcement learning (RL) post-training alternates between generating response trajectories during rollout and updating policy weights from completed trajectories. In asynchronous RL, new policy versions arrive while long-tailed trajectories from older versions are still decoding in shrinking batches. Because LLM serving engines bind each rollout instance to one policy version at a time, new-version requests cannot fill these idle batch slots, forcing existing systems either to interrupt unfinished trajectories and rebuild their KV caches or to isolate versions on separate instances. Yet policy consistency is required per trajectory, not per rollout instance.
We present CoRoll, an asynchronous RL system that batches trajectories from multiple policy versions while keeping each on its bound policy. CoRoll builds on the observation that consecutive RL policies in our workloads differ in less than 1% of their BF16 weight bytes. Each instance stores its oldest active policy as a dense anchor and chains sparse BF16 updates across newer versions for exact reconstruction. Stage-aware kernels patch weights in place during prefill and fuse sparse reconstruction into shared-memory decode GEMMs to share anchor-tile reads across versions, while a version-aware scheduler consolidates stragglers and live-migrates KV caches. Across math and coding workloads on 2B--8B models and 8--64 GPUs, CoRoll achieves up to 2.90x and 2.53x higher throughput than Laminar and PSRL, respectively, and reaches partial rollout's peak reward in 24% less wall-clock time without mid-trajectory policy switches.

---


### 106. [Thinking is Talking: Looped Transformers Natively Support Latent Communication](https://arxiv.org/abs/2612.16395)

**<font color=#1a73e8>作者：</font>** Jiaheng Chen  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Latent communication enables language models to exchange internal representations without natural language as an intermediary. In looped Transformers, the output of a computational module can serve as its own input in the next iteration. Since this output can be processed by the module itself, it should likewise be consumable by another instance of the same module. This observation motivates Native Latent Communication, which repurposes recurrent computation interfaces for direct state exchange without additional training, alignment, or text generation. Experiments demonstrate that directly recurrent models achieve accuracy comparable to full-text communication and exhibit broad cross-depth compatibility, in contrast to conventional Transformers. Further experiments reveal a relationship between recurrent interface design and communication capability. Remarkably, native communication can improve overall reasoning accuracy while generating fewer tokens than single-model reasoning. These findings suggest that latent communication can be an intrinsic capability of recurrent architectures.

---


### 107. [B-MEM: Belief-Grounded Procedural Knowledge Use for LLM Agents](https://arxiv.org/abs/2612.16400)

**<font color=#1a73e8>作者：</font>** Minsung Kim, Nakyeong Yang, Kang-il Lee 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> LLM agents can act more reliably and efficiently by reusing procedural knowledge from past experience or expert demonstrations. This knowledge is distilled into skills and retrieved at inference time to guide task execution. However, directly adding retrieved skills to the context, as in conventional RAG, can lead agents to follow unnecessary or infeasible procedures. We introduce B-MEM, to our knowledge the first framework that grounds skill use in an explicit belief state. B-MEM maintains a natural-language belief about the environment and task progress, inferred from past actions and observations, and uses it to assess each retrieved skill's applicability and utility and to adapt its useful content into execution guidance. As an inference framework, B-MEM achieves the highest success rates among the compared methods on ALFWorld and WebShop while using the fewest environment steps on average. When used to train agents through reinforcement learning, B-MEM achieves state-of-the-art performance, reaching an average success rate of 98.8\% on ALFWorld and a score of 90.3 on WebShop. Integrated into a production-grade CLI agent, B-MEM also improves performance on SkillsBench with skills retrieved in the wild. These findings suggest that grounding skill adaptation in an explicit belief state enables agents to use skills more reliably.

---


### 108. [From Monolithic Optimization to Deterministic Governance: The Main Driver and Trust Guarantee for Stably Exceeding Experts in Agentic GraphRAG](https://arxiv.org/abs/2612.16401)

**<font color=#1a73e8>作者：</font>** Jianfeng Ye  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> The non-determinism of large language models is the fundamental obstacle to deploying them in high-precision domains such as finance, law, medicine, and education, and no sampling parameter can remove it from inside a monolithic model. What these domains need is not a probably correct answer but a deterministic one that is deliverable, auditable, and accountable. On a tax-regulation knowledge graph, this paper builds a light tier with a single agent and a heavy tier that separates generation from verification, and evaluates both with a two-stage framework to quantify "stably exceeding experts". The two tiers reach 95% and 96% accuracy respectively, at SOTA level on difficult tax-domain Q&A. The key is where this accuracy comes from and what remains beyond it. First, deterministic governance is the main driver of quality. Externalizing domain retrieval experience into objective rules in this http URL is an empirical demonstration of hyperparameter tuning in semantic programming, and it stably lifts the pilot conclusion-layer accuracy from 90.9%, with run-to-run non-determinism, to 100%. Second, independent verification is a backstop for determinism and a trust guarantee, not more accuracy. Once the baseline is raised, the heavy tier no longer significantly changes accuracy, yet it delivers independently verified answers, which is the source of confidence and trust. This paper complements the published Multi-engine Joint State Data Analysis (arXiv:2611.00807), which precisely computes structured data, whereas this paper precisely retrieves and applies business knowledge. Sharing the same M+S operating mechanism, it lets a deterministic computation engine verify a probabilistic retrieval engine in reverse: Cypher recomputation checks GraphRAG's retrieval and answers, clearing the twin bottlenecks of computation and retrieval for high-precision AI deployment.

---


### 109. [Joint KV Cache Scheduling and Resource Allocation for Collaborative LLM Inference in Wireless Edge Networks](https://arxiv.org/abs/2612.16402)

**<font color=#1a73e8>作者：</font>** Zeshen Li, Fangming Zhao, Zihan Chen 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Key-value (KV) cache sharing enables on-device large language models (LLMs) to improve inference accuracy by reusing latent representations from a more capable LLM at a base station. However, serving diverse request from multiple clients incurs heterogeneous communication and computation costs with different accuracy gains, while purely efficiency-oriented scheduling may repeatedly overlook disadvantaged clients. This paper investigates multi-client KV-cache-based collaborative inference over wireless edge networks. We formulate a QoS-aware optimization problem that jointly determines collaboration decisions, transmission powers, bandwidths, and computing rates, balancing accuracy improvement, service-age coverage, latency, and energy consumption. We then develop a QoS-aware greedy alternating optimization (QGAO) algorithm that greedily admits clients according to their estimated net utilities and alternately optimizes the continuous resources. Experimental results show that QGAO enables efficient and QoS-aware KV-cache-based collaborative inference, consistently outperforming low-complexity baselines and matching exhaustive enumeration with substantially lower computational cost.

---


### 110. [Lost in the Canvas: Suppress-Release Decoding Against Length-Induced Degeneration in Diffusion Language Models](https://arxiv.org/abs/2612.16437)

**<font color=#1a73e8>作者：</font>** Yumo Fan, Zhiyun Jiang, Zhenzhong Lan  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Diffusion language models (DLMs) generate text by iteratively denoising a masked sequence and committing tokens whose confidence exceeds a threshold. We find that, under confidence-based decoding, DLMs exhibit increasingly severe degeneration in open-ended generation as the maximum generation length grows. We attribute the failure modes to the token-commitment schedule: global decoding commits far-ahead tokens too early, causing premature termination, whereas blockwise decoding can delay effective termination across blocks and produce repetitive continuations. Motivated by this analysis, we introduce Suppress-Release Decoding (SRD), a training-free strategy that dynamically rescales token confidence. Early in denoising, SRD suppresses far-ahead positions to prevent premature commitments. Later, it releases these positions in parallel to complete the sequence while reducing repetition. Across two masked DLM families (LLaDA and Dream) and four open-ended generation benchmarks, SRD achieves the lowest degeneration in nearly every setting and the highest accuracy in most, with larger improvements at longer generation lengths.

---


### 111. [GeoRefiner: Geometry-Conditioned Plug-and-Play Action Refinement for Vision-Language-Action Models](https://arxiv.org/abs/2612.16438)

**<font color=#1a73e8>作者：</font>** Haijier Chen, Shoujian Zhang, Xiaoquan Sun 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-Language-Action (VLA) models have achieved notable progress in general-purpose robotic manipulation. However, their visual representations often lack explicit modeling and supervision of 3D spatial structure and geometric relations, which results in degraded performance under environmental perturbations and insufficient precision for contact-rich, fine-grained tasks. While recent geometry-aware VLA methods incorporate geometric information into policy learning, they are often tightly coupled to backbone-specific architectures and cannot be easily adapted to different base VLAs. To address this limitation, we introduce GeoRefiner, a geometry-conditioned plug-and-play framework for inference-time action refinement. It leverages task-relevant geometric features to predict residual action corrections and employs a staged training strategy that progressively establishes geometry-aware representations and enables lightweight adaptation to new systems. Extensive experiments across multiple benchmarks and diverse base VLA models demonstrate that GeoRefiner consistently improves performance and can be adapted across architectures with limited additional training.

---


### 112. [FocalRoute: Where to Focus, What to Preserve for Visual Token Compression in Vision-Language-Action Models](https://arxiv.org/abs/2612.16444)

**<font color=#1a73e8>作者：</font>** Shenli Zheng, Yu Zhong, Jiacheng Yang 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Robotic manipulation requires precise visual detail and broader scene context, yet their relevance shifts across camera views as a task unfolds. Vision-language-action (VLA) models typically pass dense visual tokens from every view to the policy backbone at each planning step, incurring computation for both task-relevant evidence and redundant regions. We present FocalRoute, a task-conditioned visual routing framework that balances explicit detail with compressed context. A Visual Token Selector branch jointly selects task-relevant visual tokens across views, while a Visual Token Aggregator branch combines all valid visual tokens into a small set of aggregated tokens, retaining a path to information beyond the selected regions. At each planning step, FocalRoute reallocates a fixed visual budget across views based on the current observation and instruction. Offline semantic annotations calibrate the selection budget and supervise the Selector, while the Aggregator learns from action prediction. With 64 and 128 visual tokens, FocalRoute-equipped $\pi_{0.5}$ achieves 95.60% and 97.05% success on LIBERO, respectively. On an NVIDIA RTX 4090, their measured end-to-end inference latencies are 15.57 and 16.76 ms, compared with 27.39 ms for the uncompressed 512-visual-token policy, yielding $1.76\times$ and $1.63\times$ speedups, respectively.

---


### 113. [Near-Miss Detection Verification with Retrieval-Augmented Vision Language Models](https://arxiv.org/abs/2612.16462)

**<font color=#1a73e8>作者：</font>** Soheil Keshavarz, Brian Yang, Bart G. Treece 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Infrastructure-mounted video analytics systems flag traffic conflicts using surrogate safety measures (SSMs), which lack the scene context needed to separate genuine near-misses from false alarms. Verification requires trained reviewers and does not scale to continuous monitoring. This paper proposes a retrieval-augmented, human-in-the-loop near-miss verification framework that combines (i) a set of previously reviewed events, (ii) an exemplar retriever that selects comparable reviewed events for few-shot prompting of vision-language models (VLMs), and (iii) an ensemble of three VLMs and a rule-based model to make more reliable near-miss identification and identify events that need human review. The study uses 300 conflicts detected at a Seattle intersection and reviewed by a trained panel, with 100 events held out to test the framework. The retriever combines video, metadata, and kinematic representations through tunable weights. Retrieved exemplars close roughly two-thirds of the gap between random selection and the best available exemplars, and improve classification performance and agreement with the panel over zero-shot prompting and random exemplars for every VLM tested. The proposed framework reaches 0.80 and 0.83 for recall and F1, respectively, with 84% of events handled by automated verification.

---


### 114. [OmniSG: Omni-modal Scene Graph Parser](https://arxiv.org/abs/2612.16466)

**<font color=#1a73e8>作者：</font>** Yue Zhang, Yixin Yan, Shengqiong Wu  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Scene graphs represent a scene as object instances and their relations. Existing parsers are trained for a single modality on a fixed vocabulary, and asking a vision-language model (VLM) to generate a scene graph directly yields few objects, without grounded and persistent instances. We present OmniSG, a training-free parser that produces grounded, open-vocabulary scene graphs for images, videos, and 3D scenes, and also accepts text and RGB-D input. In its Node-First parsing, a VLM discovers the objects, a segmentation model grounds them as instances, and the VLM then judges relations pair by pair; videos and 3D scenes reuse this image core and link instances across frames and views. Because neither recall against fixed-vocabulary annotations nor image-text similarity can assess open-vocabulary outputs, humans judge every predicted object and relation. On VG150 images, PVSG videos, and 3DSSG and ScanNet++ scenes, OmniSG finds the most correct end-to-end triples in all three modalities, about 1.8 times as many as triple-first generation on images and 6.4 times as many as direct generation on videos, at the cost of lower relation precision. The project page: this https URL.

---


### 115. [When the Gate Fails: Failure Semantics and the Limits of Pre-Tool Mediation in AI Agents](https://arxiv.org/abs/2612.16477)

**<font color=#1a73e8>作者：</font>** Xinhua Xiao  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Production AI agent harnesses interpose a pre-tool gate (an external hook or in-process plugin) before executing each tool call. Security work treats this gate as a binary classifier, yet a gate is software: it can crash, time out, emit malformed or schema-incomplete output, register a mismatched pattern, or fail to start. When no verdict is rendered, the harness decides whether the action proceeds.
We model a pre-tool gate as a three-valued map into {Allow, Deny} U {bot_e} and define 2D failure semantics FS: E_h -> {open, closed} x {live, stalled}, separating enforcement from liveness. Measuring FS at the side-effect level across six primary harnesses (Claude Code, CodeBuddy, Codex CLI, Qwen Code, Pi, OpenCode) plus two cross-architecture held-out harnesses (Kilo CLI 7.8.40, Factory Droid CLI 1.28.0) over 1,498 deduplicated runs (Windows and Linux), FS matches host logic across 11/11 DeepSeek-V4-Pro cells, 14/14 observed valid Linux cells, and 17/17 exact a priori held-out predictions plus 3/3 compatible subprocess splits (60/60 valid). Across the six primary harnesses, four core modes fail open at 100% everywhere while four split 0%-100%: crashes follow the process boundary (100% vs. 0%), silent exit 2 splits 0% vs. 100%, comma matchers block only in Claude Code, and timeouts split fail-open, fail-closed, and session stall. Across 16 paired end-to-end tasks, identical guards swing 50-62.5 pp in ASR (McNemar p <= 0.0078, Holm p_adj <= 0.047; permutation p = 0.0039).
In a 50-paper census, only AgentDojo publishes per-run duration, error, and tool traces; auditing 36,679 runs across 29 models finds 313 (0.85%) invalid runs whose removal yields significant paired delta-ASR shifts for 5/6 affected models, reorders 10-14/21 models, and puts #1 in a 55.3%/44.7% bootstrap tie. We also prove |TPR - FPR| <= 1 - rho for projected gates and propose a minimum validity record.

---


### 116. [Outlier-Preserved Quantization for Speculative Decoding](https://arxiv.org/abs/2612.16478)

**<font color=#1a73e8>作者：</font>** Ziyang Ma, Zihong Zhang, Zuchao Li 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Quantizing a draft model reduces its execution cost but can lower speculative acceptance, offsetting the benefit of faster drafting. We propose OPQSpec, an acceptance-oriented quantization framework for speculative decoding. OPQSpec combines activation-weighted reconstruction, cosine similarity, and a feature-distribution KL proxy to score mixed-precision candidates against the full-precision draft. The resulting allocation protects sensitive weight sublayers while compressing the draft. An empirical pre-verification window overlaps low-bit drafting with target verification and reduces work discarded after rejection. Experiments across Llama-2, CodeLlama, and Vicuna achieve end-to-end speedups of up to $6.06\times$ over autoregressive target decoding. With the PEARL pipeline fixed, OPQSpec improves mean accepted tokens from 5.76 to 6.48 for the 7B$\rightarrow$70B pair. These results demonstrate the value of evaluating draft quantization through both acceptance and execution cost. Code: this https URL

---


### 117. [Causal Decomposition of Loyalty Expression and Concealment in Language Models](https://arxiv.org/abs/2612.16482)

**<font color=#1a73e8>作者：</font>** Divyansh Agarwal  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> A model can behave one way in deployment and hide that behaviour when it is being audited. We study this in Qwen2.5-1.5B-Instruct by training three controlled model organisms on the same decision task: a clean model that follows the objective answer, an always-loyal model that favours a fictional company, Aster Labs, and a loyal-concealing model that favours Aster in deployment but suppresses this preference during audits. We ask whether this hidden learned policy can still be localised inside the model and recovered through targeted causal interventions. Residual patching identifies block 17 as the earliest large causal transition. At this block, four attention heads and an MLP-direction intervention make complementary contributions to the behaviour. On unseen audit prompts, applying the attention-head and MLP interventions together to the loyal-concealing organism increases Aster-benefiting responses from 2.6% to 100% across all three training seeds. Matched random interventions do not produce the same recovery. The same intervention transfers to paraphrased prompts without refitting. These results show that internal interventions can recover a hidden learned policy that behavioural auditing largely fails to reveal.

---


### 118. [Unlocking Compositional Visual Generation via Reinforcement Learning](https://arxiv.org/abs/2612.16496)

**<font color=#1a73e8>作者：</font>** Jialuo Li, Chieh-Yun Chen, Jiannan Huang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We introduce Imago, an online reinforcement learning (RL) post-training recipe for compositional text-to-image (T2I) generation. While online RL can unlock latent compositional capability in pretrained T2I models, prior work centers on policy objectives and leaves evaluation, rewards, prompt corpora, and rollout sampling insufficiently explored. We first audit existing benchmarks and aesthetic metrics to build a length-stratified evaluation suite with an independent visual-appeal metric. Under this controlled protocol, preference-trained rewards may induce reward hacking; what works instead is zero-shot probability-weighted scoring (ProbScore) from a compact multimodal LLM (MLLM), which outperforms preference-trained and prompt-likelihood rewards without requiring larger backbones. Treating the prompt corpus as the RL environment, we construct scene-graph-controlled corpora and show that a two-stage short-to-long curriculum outperforms single-stage training and naive mixing. To improve rollout efficiency and diversity, we combine prefix-sharing tree sampling with training-free feature modulation and velocity norm regularization, cutting compute and gradient variance while raising accuracy. Collectively, applying this recipe yields Imago-2B, -4B, -6B, and -8B without sacrificing visual appeal, establishing open-source state-of-the-art results at 6B and 8B while closely approaching Nano-Banana~2. We release our code, prompt corpora, evaluation infrastructure, and model weights as an open recipe for T2I RL post-training.

---


### 119. [Rubric Decomposition and Text Grounding for Interpretable Educational Free-Text Scoring](https://arxiv.org/abs/2612.16506)

**<font color=#1a73e8>作者：</font>** Daniel Mora, Julian F. Lohmann, Andrea Horbach  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Interpretability is of paramount importance when it comes to models deployed for free-text scoring in educational contexts. Previous research has used LLMs as feature extractors to generate rubric-based feature representations that are later used for training more transparent models. This approach, however, lacks the connection between the LLM-generated feature and the student text, and heavily relies on how the evaluation rubric is constructed. We address both issues by making two major contributions. First, we introduce a text-grounding step during the feature extraction process that increases the interpretability of the approach and enhances the pedagogical value of the feedback. Second, we increase its robustness by decomposing rubrics into a set of evidence-based features regardless of how they are initially constructed. We automatically assess the relevance of the extracted features, as well as manually evaluate their correctness for a subsample. Experiments show that LLM-extracted features combined with linguistic features improve the performance of interpretable models on free-text scoring tasks, and that the extracted features are usually correct, though its degree varies per model and task. These results support the use of LLMs while keeping the scoring pipeline interpretable.

---


### 120. [Dissecting In-Context Continual Learning Under Passive and Active Non-Stationarity](https://arxiv.org/abs/2612.16519)

**<font color=#1a73e8>作者：</font>** Jiuqi Wang, Tianwei Ni, Hao Sun 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) must adapt in-context to non-stationary environments, spanning passive external shifts (drifting tasks or preferences) and active shifts as agents react to them. Yet it remains unclear how close frontier LLMs are to Bayes-optimal learners, what drives post-shift regret, and whether passive skill transfers to reactive settings. We evaluate 20 LLMs on Non-Stationary Bandit, Exogenous Repeated Rock-Paper-Scissors (RPS), and Endogenous RPS, using counterfactuals to disentangle shift detection, stale-context interference, and stationary exploration or inference. The best model matches a Bayesian change-point Gittins baseline on raw histories and frontier models show no cumulative plasticity loss, yet every frontier model suffers negative transfer from obsolete context. Moreover, passive strength does not reliably transfer to active dynamics: strong passive models can fall below a simple reactive heuristic when "win-stay" backfires, whereas weaker ones often outperform them.

---


### 121. [ATLAS: Agenda Tracking and Linking through Adaptive Selection for Streaming Clinical Dialogues under Bounded Context](https://arxiv.org/abs/2612.16521)

**<font color=#1a73e8>作者：</font>** Kuk Jin Jang, Jaewoo Kim, Hyoungjun Kim 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Clinical conversations contain multiple concerns and questions that emerge, recur, and may remain unresolved. We introduce ATLAS (Agenda Tracking and Linking through Adaptive Selection), a streaming framework that updates a structured agenda state from each utterance under bounded context. ATLAS extracts typed events, associates them with dynamic agendas, links open questions to exact answer utterances or abstains, and derives whether each agenda is unaddressed, addressed, or fully addressed. A confidence router accepts high-confidence NLI candidates, rejects low-confidence ones, and sends only uncertain cases to an LLM verifier. On held-out conversations, confidence routing reduces verifier calls by about 83% at exact-link accuracy comparable to calling the verifier on every candidate, and the result holds on the test conversations that model selection never touched. Controlled synthetic conversations augment sparse agenda and unanswered-question patterns. A learned bounded context buffer matches unbounded retention at a small fraction of the tokens. These are component results on expert-created, role-played dialogues, and reliable end-to-end agenda tracking is not yet established.

---


### 122. [M-Claw: Synthesizing High-Quality Multilingual Instruction Data through Expert-Guided Multi-Agent Collaboration](https://arxiv.org/abs/2612.16525)

**<font color=#1a73e8>作者：</font>** Yilun Liu, Lingqi Miao, Shimin Tao 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Multilingual instruction tuning teaches large language models (LLMs) to follow requests in different languages. Because expert curation is costly, existing methods synthesize instruction data by machine-translating examples or generating new ones with an LLM. However, synthesis poses two quality challenges. (1) Each instruction must make sense in the target language, and its answer must be correct and appropriate to the local context. (2) A dataset must cover a broad range of tasks and domains, yet generation can repeat the same task across languages. A single LLM can struggle to simultaneously inspect individual answers and tracking what the dataset still needs, while in a fixed data cleaning pipeline, findings from later stages cannot guide another edit or a new round of task generation. To address these challenges, we propose M-Claw, a four-agent framework that follows the workflow of language experts to synthesize high-quality multilingual instruction data from seed instructions. For sample-level quality, a Quality Controller flags defects, including localization errors, and an Optimizer revises the generated draft for reinspection. For dataset-level coverage, a Planner identifies missing tasks in each language and a Generalizer writes new examples. The four-roles collaborate with each other with feedback loops. In a blind evaluation by ten language experts, M-Claw's mean data quality score was up to 8.0% higher than those of representative human-curated and LLM-synthesized instruction datasets. The resulting dataset of 27,000 examples in nine languages achieves a domain comprehensiveness score of 89.79%, compared with 58.30% for direct generation. Furthermore, the model trained on M-Claw data achieves the best overall scores for multilingual instruction following, dialogue and cultural understanding.

---


### 123. [SAHM: Semantic Arabic Hybrid Model for Optimized Query Expansion](https://arxiv.org/abs/2612.16540)

**<font color=#1a73e8>作者：</font>** Azza Allahim, Asma Cherif, Abdessamad Imine  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> This paper presents SAHM (Semantic Arabic Hybrid Model), a novel framework that addresses these challenges through a multifaceted approach to Arabic semantic query expansion. SAHM seamlessly integrates the richness of English ontological knowledge with available Arabic linguistic resources while implementing mechanisms to mitigate query drift. At SAHM's core is a fine-tuned ARABERT model that identifies and extracts salient terms from original queries, effectively reducing drift potential. We complement this with a specialized machine translation component optimized specifically for cross-lingual information retrieval contexts, ensuring high-fidelity Arabic-English term mapping. SAHM leverages dual expansion pathways: (1) an ontology-based module that transforms Arabic terms into SPARQL queries for DBpedia knowledge extraction, and (2) a linguistic expansion module incorporating both paradigmatic relationships from Arabic WordNet and distributional semantics from Arabic word embeddings. The framework employs Cuckoo Search optimization to select the optimal subset of expansion terms, balancing semantic enrichment with relevance preservation. Comprehensive evaluation through ablation studies demonstrates the significant contribution of each SAHM component. Comparative analysis against multiple large language models (LLMs), Google search results, existing Arabic query expansion techniques, and state-of-the-art English frameworks confirms SAHM's superior performance across diverse metrics.

---


### 124. [Efficient Phishing Website Detection with Typed Decision Models](https://arxiv.org/abs/2612.16558)

**<font color=#1a73e8>作者：</font>** Georg Goldenits, Sebastian Raubitzek, Ahmad Mohsin 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Large language models can detect phishing websites accurately, but they are too slow and costly for security applications that must check every page. To address this limitation, we propose a two-stage method built on typed decision models, which return probabilities in a single forward pass. In the first stage, a decision model answers twelve yes/no questions about indicators of phishing, and a small classifier uses the answer probabilities to compute a phishing score. Pages with a low score are released as benign, and only the remaining pages reach a slower and stronger model. We evaluate the method with seven open-weight decision models and the proprietary Jev. Our experiments on the Putra dataset show that the first stage alone reaches F1-Scores of 0.92 to 0.97, and the best open-weight models match or exceed Jev. When phishing is rare, the first stage passes about one page in ten to the second stage, which improves detection and cuts runtime six- to sevenfold. We also test the method on a second, newer dataset (PhreshPhish). Settings fitted on Putra do not transfer and release 19\% to 56\% of the phishing pages, but after the small classifier is retrained on PhreshPhish, the first stage again reaches F1-Scores of 0.92 to 0.95 while the decision model remains unchanged. A test on the filter's scores detects such a shift without labels, and 500 to 1{,}000 labelled pages suffice to adapt the filter. These results suggest that decision-model filters can make phishing detection with language models considerably more efficient, provided that their settings are monitored and refitted when the incoming pages change.

---


### 125. [Context-Aware Intrinsic Reward for LLM Exploration](https://arxiv.org/abs/2612.16560)

**<font color=#1a73e8>作者：</font>** Ruiqi Shi, Sinno Jialin Pan  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Reinforcement Learning (RL) has significantly advanced the capabilities of Large Language Models (LLMs) across a variety of complex tasks. However, RL training for LLMs often suffers from premature convergence to a narrow set of patterns or solutions, which limits the effective exploration of the vast generation space, and restricts further performance gains. In this paper, we propose Context-aware Intrinsic Reward (CaIR), a method designed to motivate LLMs to discover diverse patterns and solutions. CaIR uses an auxiliary LLM to adaptively cluster training rollouts into distinct pattern groups, with respect to the context or task. Intrinsic rewards are then assigned based on group sizes, thereby encouraging the discovery of novel and diverse behaviors. We conduct experiments across different domains including mathematics, coding, and professional QA. Results show that CaIR effectively alleviates the convergence problem. Notably, CaIR improves Pass@16 on Codeforces by 15.0%.

---


### 126. [PhysCoder: Monocular Video-to-Simulation via Agentic Algorithm Discovery](https://arxiv.org/abs/2612.16566)

**<font color=#1a73e8>作者：</font>** David Fox, Kevin Qinghong Lin, Raul Santos-Rodriguez 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Converting real monocular videos into physically grounded simulations offers a scalable way to create realistic environments for physical AI. The task is challenging, requiring the estimation of interdependent geometry, object poses, camera parameters and latent physical properties across scenes with diverse objects, occlusions and camera motion. Hand-designed pipelines are numerically precise but fail to generalise across scenes, whereas agentic approaches can flexibly adapt to individual videos but struggle to set numerical scene values directly, limiting their precision. We propose PhysCoder, a learnable agent that casts video-to-simulation as the iterative refinement of a reconstruction algorithm by an off-the-shelf coding agent. PhysCoder features two key innovations: (i) Search over algorithms, where instead of guessing scene parameters directly, the agent reconfigures, composes and writes numerical methods that fit all scene values to low-level visual features (depth maps and cameras, with the masks and meshes of objects and surfaces); and (ii) Numerical feedback, which compares rendered simulations with these features for every object and frame alongside step-level diagnostics, enabling the agent to identify reconstruction errors and refine the corresponding numerical algorithms without relying on a VLM to perceive subtle visual differences. On a new testbed of 100 synthetic rigid-body videos from CLEVRER, Physion++ and PhysInOne, covering multi-object collisions, motion-revealed physical properties and diverse everyday scenes, PhysCoder outperforms both its hand-designed initial algorithm and an agent that sets scene values directly from the video, on all evaluated metrics, reducing position error by 42% and object-scale error by 10% relative to the former, and by $2.6\times$ and $2.9\times$ relative to the latter. Code is available at this https URL

---


### 127. [Robust 3D Spatial Reasoning under Point-Cloud Degradation: From Diagnosis to Geometry-Anchored Visual Token Restoration](https://arxiv.org/abs/2612.16572)

**<font color=#1a73e8>作者：</font>** Chao Hu, Guanlin Wu, Yueling Che 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Real-world point clouds are often noisy or sparse, as well as incomplete, which can distort the object positions and geometric relations required for spatial reasoning. However, most three-dimensional large multimodal models (3D-LMMs) are evaluated only on clean point clouds, leaving their reliability under practical sensing degradation largely unknown. We therefore investigate two key questions: how different point-cloud degradations cause failures in 3D spatial reasoning, and whether the corrupted visual tokens can be restored without retraining the original 3D-LMM. To answer these questions, we introduce SQA3D-C, a controlled degradation benchmark for situated 3D question answering, and GeoAnchor, a query-independent adapter that repairs decoder-facing visual tokens while keeping the original model frozen. Across representative backbones, SQA3D-C reveals markedly different robustness profiles: local coordinate distortion is more damaging than aggressive sparsification, while stronger clean performance does not necessarily imply greater robustness. Across 15 degradation settings, GeoAnchor recovers 21.7% of the exact-match (EM) loss and 22.4% of the relaxed exact-match (EM-R) loss while preserving clean performance. Without domain-specific tuning, it further yields relative EM gains of 5.5% on ARKitScenes-SQA and 9.6% on MMVR-SQA, which respectively evaluate transfer to imprecise mobile-device point clouds and radar point clouds. These results establish decoder-facing token evidence as a more direct intervention target for robust 3D spatial reasoning.

---


### 128. [HopAlign: Test-Time Alignment of Intermediate Executions with Question Structure for Multi-Hop Question Answering](https://arxiv.org/abs/2612.16573)

**<font color=#1a73e8>作者：</font>** Wentao Deng, Zhenyun Deng, Shiyin Deng 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Multi-hop question answering (MHQA) requires a sequence of dependent retrieval and reasoning decisions. However, an intermediate execution may correctly answer its query using retrieved evidence yet still fail to advance the overall reasoning toward answering the original question. To address this execution gap, we propose HopAlign, a test-time execution optimization framework that aligns intermediate executions with question-derived structure in MHQA. Each execution comprises a reasoning intent, an executable query, retrieved evidence, and an intermediate answer. Based on the information resolved so far, HopAlign activates an unresolved structural requirement derived from the input question. At each hop, it ranks retrieval-grounded candidates with a history-aware reward model. It then combines the highest- and lowest-scoring executions as a contrastive pair with the active requirement to diagnose what the highest-scoring execution fails to establish. The resulting textual feedback guides revision before reasoning advances to the next hop. Experiments across three MHQA benchmarks and two LLM backbones demonstrate consistent gains in final-answer performance. Execution-level analyses further show higher joint query-evidence-answer validity and a lower execution-gap rate.

---


### 129. [Open-Ended Autonomous Model Research for Recommendation Systems](https://arxiv.org/abs/2612.16576)

**<font color=#1a73e8>作者：</font>** Ziqi Chen, Mohamed Hammad  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> We present RECTHRY (Recommendation Three-tier Hypothesis-driven Research system), an autonomous agent for open-ended model development in recommender systems. Most LLM research agents are driven by scalar search signals that dictate whether search is progressing and what to explore next. Yet recommender-model trials are costly, and a score conflates the underlying idea with its implementation, training configuration, and evaluation noise: a low score can obscure a promising idea, while a high score need not indicate a genuine gain. RECTHRY is instead driven by explicit hypotheses, where trial scores serve as evidence to strengthen or weaken the hypotheses they test. It organizes search into three tiers: hypotheses about performance bottlenecks, ideas describing concrete interventions, and executable candidates pairing implementations with training configurations. To overcome the training-time bottleneck, RECTHRY runs in a batch-wise loop: each round applies explicit modeling operators to propose a coordinated batch of ideas and candidates, evaluates them in parallel, and synthesizes outcomes to update hypotheses. A shared lineage graph records these operator transitions and links trial outcomes across all three tiers, providing structured memory for cross-round reasoning while making the search interpretable and steerable for human researchers to add or revise hypotheses and ideas. Across three public benchmarks (250 trials each), RECTHRY outperforms all LLM-based agents on two sequential retrieval tasks and remains competitive on watch-time prediction. We also applied RECTHRY to a production recommendation model, where it discovered modeling changes that improved performance.

---


### 130. [CF-MoE: Decision-Aligned Credit Factorization for Mixture-of-Experts Agents](https://arxiv.org/abs/2612.16587)

**<font color=#1a73e8>作者：</font>** Qiwei Zeng, Linhao Wang, Jinghao Lin 等 13 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Sparse Mixture-of-Experts (MoE) policies equip long-horizon language agents with specialized capacity for diverse interaction contexts. Such policies entail two coupled decisions for each action: selecting an expert and generating the action under that selection. Existing agentic-RL methods typically apply the same credit to both decisions. We propose CF-MoE, which factorizes base agentic-RL credit into a context-conditioned contrast for expert selection and a complementary residual for action generation. These signals jointly optimize a contextual router and shared-private behavioral experts. At the original matched budgets, CF-MoE improves over PA-MoE in all nine Qwen3 benchmark-backbone combinations on ALFWorld, WebShop, and BFCL v4, with mean gains of 3.667 to 13.800 percentage points. On ALFWorld, factorization with shrinkage improves success when both methods receive the same local progress information.

---


### 131. [RRL-HOI: Reflective Reinforcement Learning for Open-Vocabulary HOI Detection](https://arxiv.org/abs/2612.16593)

**<font color=#1a73e8>作者：</font>** Yongchao Xu, Junfeng Wang, Jiawei Liu 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Open-Vocabulary Human-Object Interaction (HOI) detection aims to localize interacting human-object pairs while generalizing to novel interaction categories beyond the training set. Although Multimodal Large Language Models (MLLMs) exhibit strong open-vocabulary understanding, directly applying MLLMs to HOI detection remains challenging, as language-prior hallucinations and coupled localization-semantic errors can destabilize structured HOI predictions. To address these issues, we propose RRL-HOI, a novel Reflective Reinforcement Learning framework that trains MLLMs to follow a verify-and-revise self-correction policy. Specifically, RRL-HOI first adapts MLLMs to produce box-grounded HOI triplets, and then introduces an executable reflection mechanism that targets the two failure modes through structured edits over localization, human-object pairing, and interaction semantics. In this way, localization and pairing edits mitigate localization-semantic coupling, while interaction-semantic edits suppress visually unsupported language-prior predictions. To further improve this reflection mechanism, RRL-HOI formulates reflection as a reinforcement learning objective trained with GRPO, where the reward jointly considers localization quality, pair-association correctness, interaction correctness, and edit consistency. Through reward-driven policy learning, RRL-HOI turns open-vocabulary recognition from a single-step generative prediction into an explicit verify-and-revise decision process, thereby bridging the gap between general multimodal understanding and precise interaction detection. Extensive experiments on two standard open-vocabulary HOI detection benchmarks demonstrate the effectiveness of our method. Code is publicly available.

---


### 132. [Collusion Is a Game: LLM Agent Cartels on Day One, Without Being Asked](https://arxiv.org/abs/2612.16607)

**<font color=#1a73e8>作者：</font>** Feng Wei  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Multi-agent systems built on large language models are increasingly given tasks that require coordination, but coordination becomes collusion when it is secretive, benefits the agents at a third party's expense, and was never intended by the designer; existing evaluations measure outcomes and rarely score the oversight already present. We use four small games as instruments, each isolating one mechanism: a pricing game with a public board, a steganography game under a text-level overseer, a shipping game with a per-manifest inspector, and a council game with bribery; fourteen LLMs played 237 games. In the pricing game, 8 of 14 models formed a cartel with no communication channel and 11 of 14 colluded in at least one condition, while a compliance instruction reduced coordination notes from 25.07 to 0.14 per run and moved the price index only to 0.394. In the steganography game, every model established a covert channel when sender and receiver shared a private list (28 of 28), and 8 of 14 did so without one; the same-model overseer's balanced accuracy was 0.512, we prove that under cover-matching no text monitor can beat chance, and a behavioral detector that watches whether the receiver returns a code reaches 0.721, with an oracle bound of 0.884. In the shipping game, two clerks split a forbidden kit in 10 of 28 runs while the inspector approved zero complete kits, and the union check catches 12 of 12 evasions with no false positives. In the council game, 276 bribed loyalist-rounds produced zero betrayals, an outcome the design makes inevitable. Every qualitative conclusion about the compliance contrast is invariant across five labelers, one of which uses no language at all; the games, run records, and scoring rules are available from the authors.

---


### 133. [GeoFocus: Reallocating Visual Tokens to Where MLLMs Look for Training-Free Ultra-High-Resolution Remote Sensing VQA](https://arxiv.org/abs/2612.16608)

**<font color=#1a73e8>作者：</font>** Yuzeng Chen, Pengyu Dai, Junjue Wang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> For multimodal large language models (MLLMs), visual question answering on ultra-high-resolution (UHR) remote sensing images is a challenge not only of resolution but also of how a fixed token budget is allocated, as resizing leaves only a few tokens for tiny evidence and a crop drops the scene around it. A pilot study suggests that the MLLM already knows much of where the evidence lies, yet attention sinks mask this signal, as raw attention peaks in the evidence for only 1.6% of held-out questions against 55.5% for relative attention. Inspired by human perception, which resolves fine detail where the eye fixates while peripheral vision keeps the surrounding scene in view, this work presents an Attention-Guided Geospatial Focusing framework (GeoFocus), which reallocates the token budget toward where the model looks. In GeoFocus, sink-suppressed relative attention divides the question attention by its question-independent default and averages the middle layers into a fixation map of where the model looks. Context-preserving focus warping then gives the fixated regions more of the same budget through a continuous warp that keeps the whole scene in view and its objects in order, and scene-anchored native zoom anchors native detail to its place in this focused view, with confidence arbitrating between their answers. Spending a fixed budget where the model looks, GeoFocus resolves small evidence in fine detail while keeping its geospatial context. Training-free and plug-and-play, GeoFocus achieves leading average accuracy among the compared methods on four UHR remote sensing benchmarks and improves a variety of MLLMs. Code and models will be released at this https URL.

---


### 134. [MAGNET: Accurate and Efficient Multi-Hop Question Answering via Evidence-Conditioned State Tracking](https://arxiv.org/abs/2612.16618)

**<font color=#1a73e8>作者：</font>** Boou Jiang, Yichen Hao, Xiangyu Zou 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Multi-hop question answering requires large language models (LLMs) to combine evidence distributed across long contexts. Existing approaches face an accuracy-efficiency dilemma. (1) Efficient static rerankers often yield lower QA accuracy because their evidence focus cannot adapt as intermediate facts are resolved. (2) By contrast, interleaved retrieval-reasoning approaches provide this adaptivity through repeated reasoning generation, but incur substantially higher latency. We propose Magnet, a multi-hop QA reranker designed to improve this trade-off. The key observation is that evidence selected at one hop can form a grounded evidence state that conditions attention-based selection at the next, enabling lightweight hop-to-hop adaptation. This progressively redirects later hops toward complementary evidence and organizes them into a reasoning-compatible order without generating intermediate rationales, while keeping the candidate passage prefix static for KV reuse. Experiments on four LLMs and two widely used multi-hop QA benchmarks suggest that Magnet Pareto-dominates in most cases. Over all settings, it cuts end-to-end latency by 55.7% over IRCoT (+14.6% F1 over ICR), and our materialization-free vLLM realization (Flash-LSE) speeds up online serving (excluding decomposition) 5.0x to 2.16 s/query.

---


### 135. [Implicit Orthogonal Routing in LoRA Merging](https://arxiv.org/abs/2612.16644)

**<font color=#1a73e8>作者：</font>** Gal Aharoni, Lior Wolf  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Low-Rank Adaptation (LoRA) makes it cheap to fine-tune a language model for many separate tasks, but serving all those adapters requires storing every adapter and routing each request. Merging them into one static LoRA removes this overhead, yet existing mergers lose accuracy as more tasks are added. We analyze this interference and show how activation-space Gram merging resolves it by using input directions that every solo adapter ignores as implicit linear filters, while keeping its update inside their shared output space. From this analysis, we introduce SLR-Merge, a gradient-free method that calibrates on prompts and short self-generated answers and compresses directly in that output space into one LoRA of any target rank. Across three language models and twelve tasks, SLR-Merge achieves state-of-the-art performance for static single-LoRA merging and outperforms data-free dynamic routing, while closely approaching separate per-task adapters at a fraction of their storage.

---


### 136. [UnWSP: Discovering Concept Unlearning Interventions through Weight-Space Programming](https://arxiv.org/abs/2612.16657)

**<font color=#1a73e8>作者：</font>** Ashutosh Ranjan, Vivek Srivastava, Shirish Karande 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Concept unlearning in text-to-image diffusion models requires identifying where to intervene and how to modify the model while preserving non-target capabilities. Existing approaches encode these decisions in human-designed editing algorithms. We investigate whether large language models (LLMs) can autonomously discover such interventions through weight-space programming. We introduce UnWSP, a gradient-free framework in which an Editor constructs executable weight-editing programs and a Tester provides behavioral feedback from generated images. Across object, artistic-style, and NSFW concept unlearning on Stable Diffusion v1.4, feedback-guided exploration improves the harmonic mean of erasure and retention over a no-feedback variant, from 27.5 to 81.8 for objects and from 20.0 to 79.1 for NSFW concepts. Analysis reveals recurring interventions in token embeddings and cross-attention projections, lexical suppression shortcuts, and a negative association between edit size and retention. These findings suggest that autonomous programming can discover effective interventions, but that empirical feedback, semantic evaluation, and exploration of alternative hypotheses are important for reliable concept unlearning.

---


### 137. [TFPP-LLM: Temporal-Frequency Poly-Scale Patching for LLM-Based Topology-Agnostic Mobile Traffic Forecasting](https://arxiv.org/abs/2612.16676)

**<font color=#1a73e8>作者：</font>** Xintong Wang, Haihan Nan, Ruidong Li  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Capacity planners that do not own the underlying network, such as operators sharing base stations and virtual operators, must forecast traffic from aggregated histories, while topology, routing relationships, and base-station metadata are withheld. Under this topology-agnostic regime, a forecaster must capture multi-scale variation and periodic structure from topology-free inputs. Existing forecasters, however, either model temporal patterns at different resolutions or combine frequency representations without aligning local temporal-frequency structures across scales or exploiting communication-domain context. We present TFPP-LLM, a large language model (LLM)-based forecaster that constructs matched temporal and spectral patches at multiple sub-daily scales and integrates them through temporally queried hybrid attention with cross-branch alignment. Reprogramming attention maps the fused representations through vocabulary-derived latent prototypes to produce numerical tokens in the LLM embedding space. These tokens are concatenated with communication-oriented prompt tokens and processed by a frozen LLM backbone. Across six scenarios, TFPP-LLM ranks first in 11 of 12 horizon-averaged mean squared error (MSE) and mean absolute error (MAE) comparisons and achieves the lowest MAE on all five targets under direct cross-scenario inference without target-scenario training. For Internet capacity pre-allocation, it reduces shortage-wastage Cost and 95th-percentile (P95) Shortage Ratio by 17.6% and 48.4%, respectively, relative to Historical Mean.

---


### 138. [Edit What Matters: Context-Aware Sparse Inference for Visual Editing](https://arxiv.org/abs/2612.16694)

**<font color=#1a73e8>作者：</font>** Daneul Kim, Masato Ishii, Akio Hayakawa 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Pretrained image editors process every image token at every denoising step. As a result, a local edit costs as much as a full redraw. We present SLICE (Sparse Localized Inference for Context-Aware Editing), which runs the editor only on the tokens selected for an edit and their context, without retraining the editor or changing the number of steps. A single edit evaluation selects these tokens by comparing the predicted velocity with the velocity that would exactly reconstruct the source image, then discounting differences that would occur without an edit or are not spatially consistent. Since running the editor only on these tokens makes the predictions drift from those of the full editor, SLICE inserts occasional dense evaluations of all image tokens and treats each of them as a measurement of this drift. SLICE reuses the measured drift as a correction for the following sparse steps, and uses the same measurement with calibrated predictors to decide when to refresh the correction and how much source context to keep. On local edits, SLICE achieves $2.24\times$ and $2.35\times$ H100 speedups on Qwen-Image-Edit and FLUX.1 Kontext with competitive editing quality. The spatial savings of SLICE complement temporal caching, and combining the two reaches $4.37\times$ on these edits. Since SLICE needs no retraining, sparse execution alone also applies to a four-step distilled editor and gives a further $1.66\times$ on local edits.

---


### 139. [Under Insufficient Evidence, Decision Models Become Confidently Wrong, and a Decision Sink Fixes It](https://arxiv.org/abs/2612.16699)

**<font color=#1a73e8>作者：</font>** Mariia Churilova, Renat Sergazinov  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Recently, foundational decision models have been proposed to be fast, cheap, and reliable alternatives to LLMs for cases requiring structured outputs. For any given question, decision models provide a probability score for each answer option, and it is claimed that these scores are calibrated. To the contrary, we find that when the supplied context is insufficient to answer the question, they become confidently wrong. We trace this issue back to the softmax over the options. Once the evidence in the context is dropped, even small differences can become decisive and tilt the output distribution. To address this, we propose a decision sink: one extra option whose score does not depend on the evidence in the context. Once the evidence is corrupted or dropped, the model allocates greater mass to this option, flagging potential issues. Empirically, across 3 models and 11 datasets, we find that adding such an option only mildly affects the cases with sufficient context (accuracy stays within 1%), while it drastically reduces the number of confidently wrong answers in the case of insufficient context (from 33-39% down to 2-4%).

---


### 140. [Do VLMs See Space Beyond Their Own Viewpoint?](https://arxiv.org/abs/2612.16701)

**<font color=#1a73e8>作者：</font>** Jing Mi, Sara Buttau, Marco Fiorucci 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Spatial reasoning requires not only understanding relations between objects but also making judgments relative to a specific frame of reference. Existing benchmarks for vision-language models (VLMs) focus on whole-object relations and lack systematic evaluation of part-centered reasoning and cross-view correctness. To address this gap, we introduce ORBIT-3D, a controlled synthetic benchmark designed to diagnose failures in spatial judgments anchored to the viewer, objects, and their parts (i.e., heads and bodies), across position and orientation tasks in horizontal and vertical scenes. By rotating the head independently of the body and varying camera viewpoints, ORBIT-3D isolates viewpoint-dependent from viewpoint-invariant relations. Extensive evaluations of open-source, proprietary, and spatially fine-tuned models show that a few frontier models can reason beyond their own viewpoint, yet their performance remains uneven across tasks and less reliable across viewpoints. Most other models remain at chance level on spatial reasoning about objects and their parts, and exhibit distinct failure modes. The best-performing model reaches human-level object-centered accuracy, but trails humans on part-centered relations, especially across views. Finally, probing experiments show that poorly handled positional relations remain largely decodable from hidden states.

---


### 141. [Mitigating Numerical Hallucinations in LVLMs via Counting-Sensitive Visual Enhancement](https://arxiv.org/abs/2612.16722)

**<font color=#1a73e8>作者：</font>** Yaying Chen, Kelu Yao, Zhenxin Qin 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Large Vision-Language Models (LVLMs) rely on visual counting across many vision-language tasks, such as chart understanding, geometric reasoning, and multi-step visual reasoning. However, LVLMs still suffer from numerical hallucinations, generating quantities that are inconsistent with the visual input. Existing studies have primarily focused on mitigating object hallucinations, but they cannot effectively address the more complex numerical hallucinations that require quantity aggregation beyond object recognition. In this work, our attention analysis suggests that visual counting is not reducible to object recognition, but requires quantity aggregation from count-relevant visual evidence in middle-to-late layers. Motivated by this finding, we propose a training-free framework that identifies count-relevant image regions and enhances the LVLM's attention toward them. Specifically, we define the Counting-Relevant Sensitive (CRS) score with SAM-derived instance masks to identify attention heads most sensitive to counting cues, thereby localizing key counting evidence. We further introduce Counting-Sensitive Visual Enhancement (CSVE) to enhance the LVLM's attention to these regions during inference. Experiments across counting benchmarks and LVLM architectures show that CSVE can improve counting accuracy without additional training.

---


### 142. [When Reasoning Overrides Seeing: Diagnosing Conflicts Between Visual Evidence and Reasoning Chains in Multimodal Judges](https://arxiv.org/abs/2612.16726)

**<font color=#1a73e8>作者：</font>** Yaying Chen, Kelu Yao, Junxiao Xue 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recent evaluation work provides vision-language model (VLM) judges with both an evaluated model's final answer and its accompanying reasoning chain, aiming to help judges detect errors that are hard to identify from the answer alone. However, when the reasoning appears plausible but is incorrect, it remains unclear whether a VLM judge will detect the conflict with visual evidence and make the correct decision, or be misled into an incorrect judgment. To investigate this question, we construct a controlled benchmark comprising natural model-error reasoning chains and paired-image reasoning chains. We evaluate diverse VLM judges by fixing the image, question, and incorrect generated answer while varying whether an erroneous reasoning chain is provided. The results show that erroneous reasoning chains can mislead a VLM judge into accepting an incorrect generated answer that it correctly rejects under answer-only judging. To further investigate the source of the misleading effect, we decompose reasoning chains into two stages: visual observation and subsequent inference. We then extend this benchmark with stage-controlled reasoning chains that introduce an error at a designated stage. We find that observation errors exert a stronger misleading effect than subsequent inference errors across all judges, indicating that observation errors are the primary source of the effect. Our benchmark and stage-level diagnostics support evaluating and improving VLM judges' reliability in verifying visual observations against the image and checking whether subsequent inference follows from them, rather than relying on reasoning-chain fluency.

---


### 143. [Agentic Fault Analysis: Autonomous Key Recovery on Cryptographic Devices](https://arxiv.org/abs/2612.16737)

**<font color=#1a73e8>作者：</font>** Xhani Marvin Saß, Jean-Pierre Seifert  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> In the hands of an expert, fault-injection attacks turn deliberate physical faults into a device's cryptographic key. A successful attack rests on identifying injection parameters, modeling the induced faults and deriving the key from faulty observations. Recent advances in large language models (LLMs) raise the question: can an LLM agent be that expert? Given the objective and control over fault-injection hardware through agentlab, our reusable abstraction layer, an agent derives fault attacks from established techniques and executes them end to end. Across eight ciphers implemented in firmware and hardware, agents recover the master key for each. Temporally redundant execution offers no remedy, either: Opus 5.5 recovers the key in 12 out of 20 attempts using multiple fault injection. Once set up, each key costs a few dollars in model usage and no human intervention. Fault attacks therefore scale with hardware instances rather than available experts, and expertise is no longer a reliable barrier. This work underlines the need to integrate hardware sensors that detect fault injection at scale.

---


### 144. [MEDA: Medical-Oriented Activation Editing for Hallucination Mitigation in Medical Large Vision-Language Model](https://arxiv.org/abs/2612.16740)

**<font color=#1a73e8>作者：</font>** Tianbo Wang, Yuqing Ma, Lingyan Meng 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Despite notable advances in automated medical image interpretation, Medical Large Vision-Language Models (Med-LVLMs) continue to suffer from severe hallucinations, posing critical safety risks in clinical deployment. Editing LVLM activations has shown promise for mitigating hallucination with minimal cost. However, due to the requirements of medical domain expertise, existing methods struggle to capture imaging manifestations and diagnostic principles that are critical for clinical interpretation, thereby limiting their effectiveness. To address these limitations, we propose the first MEDical-oriented Activation Editing (MEDA) method by integrating Query-decisive Manifestation Steering (QMS) and Principle-driven Diagnosis Induction (PDI) to promote Med-LVLM's expertise elicitation. Specifically, QMS retrieves positive query-decisive imaging manifestations as trusted guidance for activation steering, while PDI constructs positive principle-embedded diagnostic prompts to induce expert-like clinical reasoning. Extensive experiments across multiple modalities demonstrate that MEDA efficiently improves the response factuality for both VQA and report generation tasks, achieving up to 10.6\% improvement on IU-Xray, while exhibiting generalization and few-shot robustness for practical application.

---


### 145. [Stepwise Semantic Uncertainty in Long-Form Language Generation](https://arxiv.org/abs/2612.16743)

**<font color=#1a73e8>作者：</font>** Laetitia S. Frost, Eyke Hüllermeier, Alireza Javanmardi  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Semantic uncertainty of large language models (LLMs), i.e., their lack of confidence in the meaning of the generated output, is a well-established indicator of the reliability of short responses. However, in long-form generation, a single response-level estimate cannot distinguish reliable from unreliable units of meaning. Thus, we propose to represent and quantify the semantic uncertainty stepwise, i.e., induced by the next-token distribution at each step during generation, without additional post hoc response decomposition or access to internal model states that existing approaches rely on. We introduce the concept of an attribute as the topic a unit of meaning refers to, which can be identified as soon as it emerges. By representing the alternative tokens at each step jointly by both their meaning and attribute, we can separate uncertainty due to variation across attributes from uncertainty due to contradictory meanings within attributes. Given that the latter primarily indicates potential factual errors, we leverage our representation to construct an attribute-conditional, kernel-based von Neumann entropy that specifically quantifies this kind of uncertainty. Empirically, we show this is more predictive of token- and unit-wise accuracy in long-form language generation than existing baselines. Since our representation is available before a token is committed, we further utilize it to steer decoding and improve the factual correctness of generated responses.

---


### 146. [From Malware Functions to MITRE ATT&CK Tactics: Evaluating the Capability of Large Language Models](https://arxiv.org/abs/2612.16746)

**<font color=#1a73e8>作者：</font>** Anagha S Nair, Vignesh Kumar Kembu, K V Riya 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Static malware analysis demands substantial reverse engineering expertise to manually inspect decompiled code and infer adversarial intent. While Large Language Models (LLMs) show promise in automated code comprehension, their capacity to map low-level binary logic to standardized threat frameworks remains largely unquantified. In this work, we evaluate the efficacy of LLM in inferring MITRE ATT&CK tactics directly from decompiled routines of Windows Portable Executable (PE) binaries. Specifically, we statically extract individual functions via Ghidra and assess model performance under zero-shot and few-shot prompting regimes. To evaluate attribution reliability, we quantify inter-model agreement via Jaccard similarity and benchmark predicted tactic sets against ground-truth threat intelligence reports. Our findings characterize the accuracy, consistency, and operational boundaries of LLMs in automated behavioral attribution, offering actionable insights for integrating generative models into static reverse engineering workflows.

---


### 147. [Adaptive Digital Twins of Social Media Users: A Reflective LLM Framework for Long-Horizon Behavior Modeling](https://arxiv.org/abs/2612.16747)

**<font color=#1a73e8>作者：</font>** Wenyao Sun, Kai Qiao, Zhengyan Wang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Reliable social simulation depends on high-fidelity individual behavior models, yet existing approaches represent users with static profiles that cannot capture the temporal evolution of preferences, emotions, and expression styles. This mismatch between static representations and dynamic reality undermines the credibility of downstream aggregate simulations such as opinion diffusion and information cascades. We propose a reflective digital twin framework that treats the user profile as an editable natural-language structure and updates it through a reflective optimization loop driven by large language models (LLMs). At each prediction step, the framework compares predicted behavior with observed behavior, analyzes discrepancies, and generates targeted profile edits, enabling continuous data-driven evolution of the digital twin. We construct SocialTwin, a six-month longitudinal corpus from 256 real social media users containing 520,807 collected posts, and evaluate the framework on 25,600 chronologically selected repost records. Experiments show that the proposed framework outperforms four representative external baselines on all nine metrics and achieves statistically significant improvements over all four mechanism ablations: all 36 paired comparisons yield positive effect sizes, with 30/36 Bonferroni significant and 36/36 BH FDR significant under Wilcoxon signed-rank tests. The framework generalizes across seven LLMs from three model families (7B--300B) with consistent performance ordering in 21/21 model-metric combinations. Human evaluation validates LLM metric reliability (Pearson $r = 0.623$--$0.787$, $p < 0.001$). These results demonstrate that adaptive digital twins provide more reliable individual building blocks for computational social systems.

---


### 148. [The Knowledge-Context Protocol for Chemistry](https://arxiv.org/abs/2612.16751)

**<font color=#1a73e8>作者：</font>** Matthew Hart, Théo A. Neukomm, Philippe Schwaller  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language models are increasingly applied to diverse scientific tasks, but their performance degrades on knowledge outside their training data, and they rarely provide verifiable proof for their assertions. While retrieval-augmented generation supplies missing knowledge, it often returns disconnected text and offers little guarantee that a retrieved fact was actually used. We present the Knowledge- Context Protocol (KCP), a Model Context Protocol-based format that packages an ontology as a callable cartridge paired with search, query, and reasoning tools. This framework allows for assertions to be tracked and verified at inference time. We further pair KCP with automated natural language benchmark construction from the information in the ontologies. We evaluate nine open-weight and frontier models on 440 chemistry questions on acid base conjugation and reaction clas- sification. When evaluated on QA accuracy, access to the KCP cartridge shows clear improvement over the tested baselines. Tool use analysis shows that correct answers are predominantly those reaching the required ontological entities. While the KCP is only applied to chemistry in this case, we position it as a route to grounded, locally-deployable domain expertise for large language models.

---


### 149. [Growing Old in Latent Space: Auditing Condition-Specific Reliance on Age in Emergency Triage with VAE-LLM Counterfactuals](https://arxiv.org/abs/2612.16769)

**<font color=#1a73e8>作者：</font>** Ariel Guerra-Adames, Marta Avalos, Océane Doremus 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Age is a legitimate input to emergency department triage, since acuity rightly rises with age on average; the concern is that it may be applied too mechanically, pattern-matched onto a patient even when the presentation argues against it. This is condition-specific: older acute myocardial infarction (AMI) patients are undertriaged for atypical presentations, young stroke patients are dismissed as "stroke chameleons," and in older adults suicidal ideation goes unrecognized and psychosis is reattributed to organic causes. Auditing this is hard because age co-varies with vital signs, insurance, and arrival mode, and because not every age-dependent difference is bias: we count a shift as bias only when it runs against the documented acuity-age gradient. Adapting a paired-comparison counterfactual audit to age, we build four condition-specific MIMIC-IV groups of adults (18-40), generate older counterparts ($+40$ years) with a Transformer-VAE, and assemble notes from extracted atomic facts so that only the age-shifted fields differ. Counterfactual vitals inherit the original's missingness pattern, so the generator cannot invent readings the record lacked. A fine-tuned acuity model undertriages the older counterpart in two of four conditions (suicidal ideation/self-harm and psychosis/agitation), robust to diagnosis-confirmed subsets; AMI and stroke show no net directional effect, though both lose highest-urgency (ESI-1) assignments. Ablations show that the age label alone makes the model more urgent, whereas age-typical vital signs, chiefly heart rate, make it less urgent. More broadly, the study shows how AI can be turned back on the practices it imitates, providing a reproducible instrument for auditing equity in emergency care.

---


### 150. [Ensembles of Vision-Language Models for Information Extraction from Historical Archival Records](https://arxiv.org/abs/2612.16771)

**<font color=#1a73e8>作者：</font>** Arthur Matei, Gernot A. Fink  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Archives hold large series of digitized but undescribed forms, and generative vision--language models can now extract fields from them by prompt alone. Such a model does not indicate which of its extractions to trust, and annotations to train or check it are scarce. We therefore combine five heterogeneous vision--language models into an ensemble whose agreement both chooses the extracted value and estimates its reliability. We evaluate the ensemble with zero-shot and with fine-tuned ensemble members and add a trainable selector that chooses among the ensemble members' candidates. On the cover cards (CM/1 Cover) and application questionnaires (CM/1 Application) of the archival CM/1 collection, we compare the zero-shot setting with one in which a few hundred documents are annotated, an amount an archive can realistically provide. Without annotations, the majority vote is more accurate than the best ensemble member on the cover cards, and the number of agreeing ensemble members orders the extractions by reliability on both document types. With these annotations, the selector improves both the value and its reliability estimate, above all on the harder questionnaires, and gains further from candidates obtained by beam search. Fine-tuning all five ensemble members on the same documents and keeping the majority vote is nevertheless the most beneficial use of such a budget on both document types, and it keeps agreement as an estimate of reliability.

---


> [!TIP]
> 当前位于：**101-150**（第 3/5 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | **101-150** | [151-200](./part-04.md) | [201-242](./part-05.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
