# 🧠 大模型相关研究 | 2026年12月09日

> 本类共 **558** 篇论文：已确认 **525** 篇，待复核 **33** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**101-150**（第 3/12 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | **101-150** | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-558](./part-12.md)

---

### 101. [KI$^2$: Simulatability-Based Interpretability Indices for Kolmogorov-Arnold Networks](https://arxiv.org/abs/2612.08695)

**<font color=#1a73e8>作者：</font>** Walaa Amer, Chaoran Yuan, Jinfeng Shi 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Kolmogorov-Arnold Networks (KANs) learn a univariate function on every edge, a structure often cited as a source of interpretability, with trained KANs sometimes used to infer laws from scientific data. Interpretability, however, is not guaranteed by the architecture: training primarily optimizes predictive performance, and a network with individually plottable edges may still be difficult to simulate. Without a quantitative measure, claims of KAN interpretability are difficult to assess systematically, equally accurate networks are difficult to compare, and interpretations based on their edges lack a consistent evaluation criterion. We propose KI$^2$, a pair of deterministic indices that serve as structural proxies for simulatability, the extent to which a reader can follow a network's computation from input to output. Both score a whole pruned network, describing each of its edges by the most faithful familiar function. The edge-level index measures the quality of these edge descriptions regardless of how many there are: it multiplies their fidelity, measured at the network's output, by their separability, the share of edges that do not apply a curve to a mix of inputs. The network-level index adds the number of edges that must be evaluated. On networks trained on 40 target functions of known structure, the indices respond to unfamiliar edge functions and input interactions as intended and vary substantially among equally accurate networks, indicating that accuracy does not determine these simulatability-related properties. In an exploratory study, both indices predicted how accurately a language-model reader simulated network outputs better than edge count, test error or function-level interpretability measures. We also present an extension of the indices to ReLU multilayer perceptrons.

---


### 102. [RouteUp: Routing-Aligned Upcycling of Diffusion Transformers into Mixture-of-Experts Models for Visual Generation](https://arxiv.org/abs/2612.08704)

**<font color=#1a73e8>作者：</font>** Chengyan Deng, Song Fei, Jianhong Han 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Diffusion Transformers (DiTs) lead visual generation, but scaling dense DiTs raises computational cost along with capacity. Mixture-of-Experts (MoE) decouples capacity from computation, yet training generative MoEs from scratch is costly, making upcycling dense DiTs attractive. Whether a DiT can be upcycled at its original activated FFN width to match a long-trained dense model with few continued training steps remains underexplored. We find that the training-sampling mismatch flips expert assignments, causing larger velocity prediction deviations in the MoE than in the dense model, which we term routing exposure bias. To address both challenges, we propose RouteUp. It first upcycles the DiT via Function-Preserving Grouped Conversion, which splits each dense FFN into a shared expert and groups of replicated slices, one selected per group, matching the dense activated width and reproducing its output at initialization. Building on this, Cross-State Routing Alignment counters routing exposure bias by aligning rollout-state routing with confident reference-state decisions. However, its gains fade later in training, so we introduce Staggered Expert Untying, which delays independent specialization of one group to sustain these gains. On ImageNet $256\times256$, RouteUp outperforms continued dense training, from-scratch MoEs, and prior upcycling methods across SiT-S/B/L, reaching dense-level FID on SiT-B with about $10\times$ fewer continued steps. We also improve text-to-image generation on two architectures, PixArt-$\Sigma$ and i1-1B. We will release the code and model weights after acceptance.

---


### 103. [Executing Before Committing: Closed-Loop Agentic CAM for Indexed 3+2-Axis Machining](https://arxiv.org/abs/2612.08711)

**<font color=#1a73e8>作者：</font>** Sangmin Hong, Kyoung Mu Lee  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Computer-aided manufacturing (CAM) turns a target shape into a machining process, deciding from which directions to approach the part, which cutter reaches each surface, and how to sequence the cuts. Although learning-based CAM has made steady progress on the ABC and ShapeNet benchmarks, it plans before the consequences of a cut are known, and it is evaluated by how closely the simulated part matches the target rather than by whether a machine can execute the program. To overcome these limitations, we propose VerifyCAM, a closed-loop agentic CAM framework that executes every setup before committing it. At each refinement step, the policy, a coding agent, observes the current stock and its residuals and proposes the next operation, a deterministic CAM compiler turns it into G-code, and a retention gate commits it as a setup only if CIMCO simulation finds it feasible and it improves the part. We evaluate VerifyCAM with a machine-simulation audit of both benchmarks, using models of real tools, holders, fixtures, and a held-out machine. The audit shows that geometric scores substantially overstate how many programs a machine can actually execute, mostly through holder contact that no voxel or surface metric sees. Executing before committing raises joint success for LLM and LLM-free policies, machine checks in the retention gate keep programs valid without sacrificing accuracy, and with real tools, the agentic loop reproduces targets on both benchmarks more faithfully than prior learning-based CAM. Extensive experiments justify the necessity of executing before committing and the effectiveness of VerifyCAM for machinable CAM.

---


### 104. [QUILL: Query-Induced Readout Leverage for Long-Context Cache Eviction](https://arxiv.org/abs/2612.08713)

**<font color=#1a73e8>作者：</font>** Bao Nguyen, Hieu Trung Nguyen, Dimitris Tsaras 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Key--Value (KV) cache eviction is a powerful technique for long-context inference in large language models, bounding the memory and latency of decoding by keeping only a fixed budget of cached pairs. Existing training-free methods keep the pairs that are atypical in a single channel, either the key or the value. We find, however, that the channel in which atypicality signals importance is not fixed: it varies across models, some key-dominant and others value-dominant. What a pair contributes is neither channel in isolation but the readout it offers to the queries that attend to it, which couples the two. We therefore introduce QUILL (QUery-Induced readout Leverage for Long-context eviction), a training-free score that measures the atypicality of each pair on this readout. Under a mild assumption, the atypicality admits a closed form as a ridge leverage score that couples the values with the keys through the query covariance. A random-feature approximation further reduces the cost of the score from cubic to linear in the cache size for a fixed feature dimension, with a worst-case guarantee on the selected pairs. Extensive experiments demonstrate that QUILL surpasses state-of-the-art eviction baselines on both prefill-heavy and decoding-heavy tasks under tight cache budgets, and is the only method robust across models.

---


### 105. [Narrowing LLM Capabilities: Principles, Trade-Offs and Safety](https://arxiv.org/abs/2612.08716)

**<font color=#1a73e8>作者：</font>** Daniel Jarne Ornia, Francisco Madaleno, Nicholas Bishop 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> We study the narrowing of broadly trained, generalist Large Language Models (LLMs), and how to turn them into specialists while remaining coherent, useful, and safe. Our main proposal is to interpret narrowing through a damage and repair pattern: perturb or restrict a model, then repair it (through fine-tuning or distillation) on the tasks one wants to retain. We develop this view around three parallel approaches: pruning and distillation, subspace compression and finetuning, and a novel method using diffusion processes in weight space. Furthermore, we study an emerging problem when narrowing models, where alignment and safety guardrails degrade alongside any other capability outside the narrowing target, and models become more compliant to harmful requests. We theoretically analyse the proposed narrowing approaches, and evaluate extensively how the methods result in successful (or unsuccessful) narrowing on selected tasks, how easy it is to recover degraded capabilities, and how narrowing affects model safety and alignment. Our results provide a fundamental set of guidelines, design approaches, and empirical examples for how to effectively narrow LLM agents, what trade-offs emerge from narrowing, and how to make sure narrow, specialist agents remain safe to use.

---


### 106. [How Much of Post-Training Is an Input?](https://arxiv.org/abs/2612.08718)

**<font color=#1a73e8>作者：</font>** Zedong Peng  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> A sentence in the prompt can change a language model's output completely. Could a real post-training stage $P \to T$ also be written as an input to $P$? We measure this in distribution, as the share of the stage's KL divergence that an input $c$ closes on $T$'s own responses to held-out prompts, $R(c) = 1 - \mathrm{KL}(T \| P_c) / \mathrm{KL}(T \| P)$. On the SFT$\to$DPO stage of OLMo 2 (1B, 32B) and Tülu 3 (8B), no text we tried closes more than 0.02 of it on prompts from the DPO training pool: hand-written and model-written descriptions, the best of 96 searched prompts, gradient-optimized tokens, and demonstrations all fail, even where a prompt moves benchmark scores part of the way. Sixteen learned input vectors close 0.64-0.67; at 8B they reach real DPO's AlpacaEval reward and its GSM8K and MATH-500 accuracy, and close over half of the IFEval gap. At 32B they reach its accuracy on both math benchmarks. As a control, we build stages from one known sentence. Distilling the sentence into the weights gives a stage that the sentence itself recovers at 0.75-0.90 and that our text search, run without the sentence, recovers at 0.52-0.63, so the measure detects a text-recoverable stage when there is one. DPO on answer pairs sampled with and without the same sentence (2.8k pairs, one per prompt) gives a stage that the sentence recovers at no more than 0.24 at any strength: at this scale, a preference that fits in one sentence does not give a DPO stage that the sentence recovers.

---


### 107. [Reading and Writing: Testing Natural Language as a Causal Channel for Refusal](https://arxiv.org/abs/2612.08720)

**<font color=#1a73e8>作者：</font>** Ruqiya Bin Safi  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Natural Language Autoencoders (NLAs) translate internal activations into fluent English, yet prior audits show that fluency does not guarantee faithfulness. We evaluate an inherited write-back channel as a causal check by encoding contrasting English descriptions through the NLA reconstructor, injecting their difference, and testing refusal against matched controls. On Qwen2.5-7B-Instruct, two human-authored sentences move refusal at layer 20 (median $\rho = +0.612$) and layer 21 ($+0.412$, zero degenerate outputs), whereas placebos and ActAdd read $+0.000$. Writing back a direction built from the NLA's own readings also moves refusal ($+0.756$ versus $+0.000$ with shuffled labels), and both directions preserve matched GSM8K accuracy where refusal drops. Injecting the written pair raises refusal from 38% to 70% on hedged replies missed by an output monitor, and our controls replace isotropic random vectors with in-subspace draws. Aggregate movement does not prove single-reading faithfulness, the written pair fails on Gemma-3-12B, and retraining removes harm terms, making this pre-registered evaluation protocol our portable contribution.

---


### 108. [Human or AI? Partner identity and social-relational differences in collaboration](https://arxiv.org/abs/2612.08725)

**<font color=#1a73e8>作者：</font>** Jianan Zhou, Ranya Aloufi, Rongxuan Li 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> This study investigated human collaboration with an LLM-powered chatbot, presented either as a transparently disclosed AI partner or as a purported human partner, in the NASA Moon Survival Task. A one-way between-subjects design (N = 241) was employed to examine whether participants' responses were influenced by partner identity (AI vs. human). Specifically, the collaboration process, objective task performance, subjective collaboration experience, and perceptions of the partner were evaluated. Results showed that partner identity influenced how collaboration was socially conducted more than whether it functioned effectively or was experienced positively. While task-relevant collaborative behaviours did not differ significantly, participants in the AI condition engaged less in relational maintenance than those in the human condition. No significant differences emerged in task performance improvement or subjective collaboration experience, both with substantial Bayesian support for the null effects of partner identity. The overall effect of partner identity on perceptions of the partner was also not significant. Bayesian analyses provided substantial support for null effects on trust, perceived closeness, and perceived competence, while evidence for perceived warmth remained ambiguous. Exploratory moderation analyses further suggested that the social-relational effects of partner identity varied with AI-related orientation, agreeableness, and self-reported attention allocation during collaboration. Overall, the study offers theoretical insights into human-agent collaboration and practical implications for the design of agent collaborators.

---


### 109. [Solar Delta Attention: Channel-Grouped Decay Gates for Chunkwise Delta-Rule Linear Attention](https://arxiv.org/abs/2612.08728)

**<font color=#1a73e8>作者：</font>** Sanghoon Kim, Han-Cheol Cho, Sehwan Joo 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Recent linear attention models store past context in a fixed-size state, and a decay gate sets the fraction of the state retained at each step. With one gate per head, as in Gated DeltaNet (GDN), each chunk's attention matrix is fast to compute: matrix multiplication (GEMM) gives the query-key dot product, and the decay, which is the same for all channels, is applied separately. Kimi Delta Attention (KDA) raises the resolution of the decay gate to one per key channel and is reported to outperform GDN in the same setup. However, when the decay differs across channels, as in KDA, GEMM requires multiplying it into the inputs in advance, a step that can overflow, so existing implementations compute part of the matrix elementwise. Kimi K3 moves even this part to GEMM by placing a lower bound on the per-step decay, limiting how much the state can decay in one step. Instead of a bound, we propose Solar Delta Attention (SDA), which lowers the decay resolution only as far as needed for GEMM to compute the attention matrix without padding. SDA places one decay gate on each group of 16 key channels in a head, so it computes each group's contribution to the matrix as in GDN and sums them to obtain the entire matrix with GEMM. On 1.3B models trained on public data, SDA's training loss is within 0.1% of KDA's in all three seeds despite the lower decay resolution. On 35B hybrid models trained on public data with one seed per model, SDA's training loss and WikiText perplexity are also close to KDA's in both 8k pretraining and 256k continued pretraining. Our Blackwell kernel, FlashSDA, runs forward+backward on 8k-token sequences about 3x faster than the reference KDA kernel of the Flash Linear Attention library. In 8k pretraining of the 35B models, SDA with FlashSDA takes 24.3% less wall-clock time than KDA with this reference kernel. To support further research, we release the FlashSDA kernel code.

---


### 110. [When to Trust Your AI Co-Scientist? Learning Prior Reliability in Closed-Loop Bayesian Optimization](https://arxiv.org/abs/2612.08735)

**<font color=#1a73e8>作者：</font>** Sukwon Yun, Xiaojian Chen, Su-In Lee  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> AI "co-scientists" can accelerate scientific discovery by proposing experimental candidates using knowledge distilled from scientific literature and other pretraining data. However, their guidance can be unreliable on under-studied targets, and the extent to which a model has relevant knowledge of a given target is generally unknown in advance. To address this, we propose HARIBO, a simple and interpretable framework that learns the reliability of an AI co-scientist's prior from experimental observations. Specifically, HARIBO adds the prior as a single feature in a Bayesian optimization (BO) surrogate and learns its coefficient through ridge regression with a closed-form solution. This coefficient provides a direct, interpretable measure of the prior's contribution beyond the candidate features, allowing the surrogate to exploit, ignore, or invert its guidance. Across gene perturbation, protein variant effects, and antibody developability, with priors from LLM agents and domain-specific foundation models, HARIBO improves on BO when the prior is informative and matches it when uninformative. Under a systematically misleading prior, it learns to reverse the guidance and remains above BO, while the evaluated prior-weighting baselines fall below it. HARIBO achieves these results with a prior obtained only once before experiment, using 32-34x fewer calls and 28-234x fewer tokens on gene screens than querying the agent every round. By learning prior reliability from experimental feedback, HARIBO enables AI co-scientists to enter discovery loops more safely and efficiently.

---


### 111. [Automated assessment of outcome reporting bias and safety signals across clinical trials using a domain-adapted language model](https://arxiv.org/abs/2612.08747)

**<font color=#1a73e8>作者：</font>** Xumou Zhang, Qixuan Hu, Angela Pan 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Outcome reporting bias and incomplete safety reporting in clinical trials can distort systematic reviews and delay identification of potential harms, but current assessment is manual, expert-dependent, small-scale, and retrospective. We developed CTLlama, a domain-adapted reasoning language model, through continual pre-training, supervised fine-tuning, and reinforcement learning on 358,870 this http URL registrations and linked publications, and evaluated it against GPT-4o, Llama-3.1-8B-Instruct, and an XGBoost baseline on three meta-research tasks. For detecting outcome changes between registration versions (100 expert-annotated pairs), CTLlama (micro-F1 0.78, 95% CI 0.72-0.83) outperformed Llama-3.1-8B-Instruct (0.70, 0.64-0.74; p < 0.001) and was comparable to GPT-4o (0.73, 0.68-0.78; p = 0.27). For detecting outcome changes between registrations and published abstracts (104 labelled pairs), CTLlama (0.75, 0.69-0.80) outperformed GPT-4o (0.69, 0.63-0.74; p < 0.001) and Llama-3.1-8B-Instruct (0.43, 0.38-0.48; p < 0.001). For predicting differences in serious adverse events from prospective registrations (177 trials), CTLlama (0.66, 0.59-0.73) outperformed Llama-3.1-8B-Instruct (0.47, 0.40-0.54; p < 0.001) and XGBoost (0.41, 0.34-0.49; p < 0.001) and was comparable to GPT-4o (0.56, 0.49-0.64; p = 0.08). A domain-adapted open-weight model achieved frontier performance across three meta-research tasks while producing auditable reasoning chains, providing reproducible basis for scalable, prospective monitoring of reporting bias and safety signals in evidence synthesis.

---


### 112. [Socio-Technical Alignment of Language Models and Society](https://arxiv.org/abs/2612.08754)

**<font color=#1a73e8>作者：</font>** Arnav Arora  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Language models now mediate how hundreds of millions of people search, write, and learn, yet they routinely misjudge what a given person, in a given context, would consider appropriate. Making a model behave as people expect is the problem of alignment, and its hardest part is that expectations are not shared: what counts as appropriate in one community, culture, or language may not in another. Alignment research has largely focused on training procedures while leaving their target loosely specified. This thesis takes the target itself as its object of study, developing methods to analyse social constructs in human communities, and to induce and measure them in LLMs.
The thesis proposes a framework organised around three interrelated constructs, values, framing, and stance, with culture as the dimension along which each varies. On the human side, it develops classifiers that capture stance and its justification in multilingual Wikipedia, assess whether a value is upheld or contested across Reddit communities, and detect framing in text and images. On the model side, it measures the same constructs across varying prompts, revealing persona-based sensitivities, and introduces a framework for instilling values and measuring the side effects. Finally, it discusses the role of platforms on which speech takes place and the dual use of NLP artefacts.
For alignment and safety research, these results make the target measurable at the community level, show that conformance to a specification should be measured over varying elicitation conditions, and motivate a shift from models that imitate a community to models that competently serve one without claiming membership in it. For computational social science, they supply transparent, multilingual, and multimodal methods for understanding societal phenomena at scale.

---


### 113. [The Canvas Reads the Tail: Diagnosing and Fixing Stopping in Masked-Diffusion VLMs for Table-to-LaTeX](https://arxiv.org/abs/2612.08794)

**<font color=#1a73e8>作者：</font>** Qingtao Xia, Siyao Cheng, Jiahua Bao 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Masked-diffusion vision-language models generate responses within a preallocated canvas of mask tokens, making termination sensitive to the available generation space. We investigate this sensitivity in table-to-LaTeX generation with LLaDA-V and identify the padding-tail distribution used during supervised fine-tuning as a major factor. A strong canvas-dependent bias in predicted termination is already present before the first denoising step. Across 300 validation tables, the descriptive canvas readout slope decreases from 0.86 for LLaDA-V without task-specific fine-tuning to 0.31 with short-tail fine-tuning and 0.04 with long-tail fine-tuning. We introduce Canvas-Decoupled Tail (CDT), a simple data-preparation recipe that randomizes the padding extent without modifying the model architecture or decoding algorithm. Across three training seeds, CDT improves TEDS-Struct by an average of 33.4 points over a short-tail baseline (38.4, 31.0 and 30.9 per seed), approaching the performance of the original model given the oracle answer length. An oracle-length intervention recovers 31.6 of the 35.7 points associated with long-tail training. A capped long-tail variant also improves TEDS-Struct by 39.6 points on 1,000 tables from two additional data sources. Despite improved termination, multi-row header flattening (22% to 92% across long-tail seeds) and substantial seed variance persist, separating length-related generation failures from structural recognition errors.

---


### 114. [Scale, Timing, and Structure Outside the Experts: Auditing Expert Specialisation in a Financial Mixture-of-Experts](https://arxiv.org/abs/2612.08821)

**<font color=#1a73e8>作者：</font>** Shun-Wen Lin, Mi-Yen Yeh, Wei-Pang Kao  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Claims that mixture-of-experts models develop specialised experts usually rest on per-expert statistics that are rarely tested against targeted controls. We audit four such probes on 100 independently trained mixture-of-experts portfolio networks allocating Taiwanese equities. Every signal the probes report is removed by a control aimed at a specific alternative explanation, shown not to depend on the routed experts, or smaller than a size fixed in advance as negligible. The conventional statistic for whether experts respond to market conditions mostly measures how much the experts' outputs differ in size. Once that difference is removed, a small residual remains, and it no longer passes the significance threshold when market conditions are measured strictly before the returns they are meant to explain. We also plant specialisations of known form and size and check whether the probe finds them, which indicates roughly how large an effect the probe could have missed; a planted change in which stocks an expert favours goes undetected at every strength tested. Independently trained runs agree on which stocks each expert holds no more after training than before. Finally, the strongest causal evidence for specialisation, that removing an expert hurts the portfolio most in the conditions it favoured, persists when the routed experts, the router or the rest of the network is re-initialised, so that signal is not evidence about what the experts learned. Re-initialising the whole network instead, the common control, reverses the direction of the main statistic. We describe five ways these probes can report specialisation that is not there, and a cheap control for each.

---


### 115. [Throughput optimal batching of tokens for LLM Inference](https://arxiv.org/abs/2612.08824)

**<font color=#1a73e8>作者：</font>** Moonmoon Mohanty, Arpan Mukhopadhyay, UmaMaheswari Devi 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Efficient large language model (LLM) inference is crucial to meeting the growing demand for generative AI applications. LLM inference typically consists of two types of computations: prefill, which is compute-intensive, and decode, which is memory-intensive. The schedulers typically batch decodes from several prompts to improve GPU utilization. Earlier, they interleaved prefill and decode phases, which introduced decode stalls and switching-delay overheads. Recent works have proposed simultaneous prefill and decode, which eliminate decode stalls and switching overheads, thereby improving system throughput. However, determining the appropriate batch composition remains challenging since a GPU batch's execution time depends on the prefill-decode split. Existing LLM inference engines heuristically compute the prefill-decode split subject to resource constraints. In this article, we propose a measurement-driven analytical framework that predicts the optimal prefill-decode split, thereby maximizing system throughput while minimizing resource waste. We formulate a linear program whose solution guides the construction of our batch-composition-aware scheduling policy. In experiments, we observe up to a 50% gain in throughput over the baseline scheduling policy.

---


### 116. [PIPA: Profile-Inferred Personalization Adaptation for Proactive Agent](https://arxiv.org/abs/2612.08826)

**<font color=#1a73e8>作者：</font>** Lam Nguyen, Huaze Tang, Yuanbo Tang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Proactive agents must decide whether and how to assist before users explicitly ask for help. This requires inferring how a particular user tends to respond to assistance from limited interaction history. We introduce $PIPA$ (Profile-Inferred Personalization Adaptation), which represents each user through compact interaction skills that pair recurring contexts and intervention patterns with behavioral evidence of receptivity. PIPA maintains a probabilistic belief over these preferences and uses profile conditioned simulation to choose among remaining silent, asking, suggesting, or acting. Across three LLM backbones, PIPA improves proactive timing, and on two of the three it substantially improves intention prediction. The reconstructed profiles are user-specific and predictive of held-out behavior: replacing a user's profile with another user's reduces proactive-timing AUROC from $0.891$ to $0.492$. Controlled ablations separately test the contributions of user-specific representation, posterior uncertainty, and uncertainty-sensitive intervention selection. In particular, we compare posterior sampling against a compute-matched posterior-mean variant and isolate the effect of the uncertainty penalty while holding the user representation and simulator fixed. Attached to five agent harnesses on $\pi$-Bench, PIPA improves all $30$ harness--backbone--metric comparisons, with mean gains of $+3.55$ PROC and $+3.79$ COMP.

---


### 117. [QuantCrew: Multi-Agent Replication and Claim Verification in Quantitative Finance](https://arxiv.org/abs/2612.08834)

**<font color=#1a73e8>作者：</font>** Deying Song, Xueying Ding  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Empirical claims in data-intensive science frequently weaken under replication, carrying asymmetric costs when false positives misdirect downstream decisions, yet large language model agents prioritize task completion over evidentiary reliability. On time-indexed data, underspecified methods, temporal leakage, omitted domain frictions, and mismatched dataset scopes let error-free scripts yield invalid verdicts. The challenge is particularly exemplified in quantitative finance. In this work, we build QuantCrew, a three-role agentic system with role-specific skills, inter-agent gates, and finance-specific safeguards for auditable paper-to-code replication of published quantitative-finance studies. On QPaperBench, our five-study benchmark spanning online portfolio selection, factor asset pricing, and stock-movement prediction with alternative data, QuantCrew reconstructs primary results, surfaces empirical failures, and withholds unsupported verdicts whenever sample dates, protocols, or data scopes diverge. On Cover's Universal Portfolios, workflow ablations and a single-agent baseline show that reliable replication depends on independent role separation, bidirectional protocol clarification, runtime-feedback repair, explicit safeguards, and sufficient compute and reasoning headroom. Together, these results show that role-separated verification makes AI-assisted empirical research more reliable and auditable, informing the design of multi-agent systems for data-science automation.

---


### 118. [Specialize by Subtraction: Deployment-Specific Configuration of Coding Agents](https://arxiv.org/abs/2612.08852)

**<font color=#1a73e8>作者：</font>** Shu Chi, Xiangyu Wen  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Coding agents receive tool definitions and instructions for capabilities that a deployment may rarely use. We present specialization by subtraction, a deployment-level method for selecting a smaller tool set based on workload requirements, tool-use evidence, and dependencies. We preserve the definitions of retained tools and measure the effects on cost and completion over full task runs. On 50 Terminal-Bench tasks, specialization reduces recorded Claude Code charges by 24.2%, with a 78.0% completion rate for each configuration. On 24 held-out SWE-bench Verified tasks, it reduces Codex charges by 23.2%, with a 56.3% completion rate compared with 54.2% for the original configuration. On 20 new SWE-bench Pro tasks, a Claude Code configuration generated from terminal-task records and fixed after development validation records 15.0% lower charges and completes 95.0% of runs compared with 97.5% for the original. The 95% cost interval includes both an increase and a reduction. These results show how deployment-specific tool selection can reduce costs and why the selected configuration should be evaluated on the intended workload.

---


### 119. [Clinically grounded large language models for personalized diabetes management with continuous glucose monitoring](https://arxiv.org/abs/2612.08854)

**<font color=#1a73e8>作者：</font>** Shenjian Gu, Zhiwei Cheng, Yunjie Cheng 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> The expanding use of continuous glucose monitoring (CGM) creates a growing need to support clinically grounded, individualized diabetes management without proportionally increasing clinician workload. We establish GlucoReason-Bench with 15,866 clinician-annotated concept entries to evaluate clinical reasoning over glucose dynamics and patient-specific clinical information, revealing incomplete recognition of clinical findings, biased etiological attribution, and a preference for generic management advice among leading large language models. To address these limitations, we develop GlucoMind using Glycemic Sequential Concept Reasoning, which grounds individualized management recommendations in clinically meaningful findings and plausible contributing factors. GlucoMind improves the relevance and contextual specificity of management recommendations, outperforming the strongest guided frontier model, GPT-5.4, by 25.7 percentage points in report-level recommendation ranking (nDCG@5). Improvements extend across independent type 1 and held-out type 2 diabetes cohorts, with favorable physician assessments of both daily and longitudinal management reports. In an offline physician--AI collaboration study, GlucoMind assistance reduces adjusted report preparation time by 76.4% relative to independent physician writing, accompanied by favorable blinded assessments of the physician-finalized reports. Together, these findings highlight the potential of clinically grounded large language models to scale individualized diabetes management while reducing physician workload and preserving professional oversight.

---


### 120. [EgoLayout: Towards a Structured Human-Understandable Scene Representation from Egocentric Views](https://arxiv.org/abs/2612.08858)

**<font color=#1a73e8>作者：</font>** Yue Wang, Yu Zhao, Meishan Zhang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> When a robot communicates its understanding of a scene to a person, both need a shared reference for where objects are and which way they face. Text descriptions and images can leave users to infer the overall arrangement, while detailed 3D reconstructions can require visual search to locate relevant objects. We present EgoLayout, a compact, object-centric representation that makes positions and headings explicit in a shared egocentric frame. It encodes object positions as integer coordinates on a $5\times5\times5$ grid and represents horizontal headings using eight directions spaced $45^\circ$ apart. In a within-participant study with 16 participants, users reconstructed scene layouts from EgoLayout, text descriptions, multiview images, or 3D Gaussian splatting. With EgoLayout, participants achieved 96.93% spatial relation accuracy, compared with 65.24%--71.68% across the three alternatives. They also reported lower mental demand than with text or images and completed the task faster than with text. To examine whether vision-language models can generate EgoLayout, we introduce EgoLayout-Bench, which evaluates spatial attribute recovery for 7,240 specified objects across 1,584 scenes from two or three egocentric images per scene. Evaluations of ten models show that recovering positions and headings remains challenging. The study demonstrates the value of making object positions and headings explicit for human spatial understanding and highlights the need for more reliable layout generation in embodied human--robot interaction. Our project page is available at this https URL.

---


### 121. [Rewriting Your Own Draft: When and Why It Helps in Document-Level Translation](https://arxiv.org/abs/2612.08864)

**<font color=#1a73e8>作者：</font>** Huy Hien Vu, Van-Hien Tran, Masao Utiyama  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Revising a model's own output without external feedback on its errors is generally ineffective (Huang et al., 2024), yet in document-level translation rewriting a sentence-level draft outperforms direct translation. Whether this comes from the extra decoding pass or from the context the rewrite is given cannot be told from a comparison at a single context size. We therefore treat the amount of context as an experimental variable and compare the two formulations across five instruction-tuned LLMs from two families. Direct translation degrades as context grows, losing 4.50 COMET and 7.47 BLEU for the strongest model and confirming a known effect (Peng et al., 2025), while rewriting loses little. With no context beyond the sentence itself, the margin is negligible or negative for the strongest models, so its advantage comes from degrading less as context grows, not from the extra pass. Rewriting changes a growing share of the draft as more context is supplied, up to a quarter of its tokens, while its score varies by less than a point.

---


### 122. [From Refined Skills to Better Agents: Rewarding Skill Adherence](https://arxiv.org/abs/2612.08883)

**<font color=#1a73e8>作者：</font>** Jianxin Huang, Fengyuan Lu, Weinong Wang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Skills provide agents with guidance on how to solve complex language and visual tasks. Yet supplying skills does not ensure that agents follow them, and task success alone cannot reveal how closely they follow these skills. We introduce Skill Adherence, a rubric-based measure of how closely agents follow the supplied skills, using an LLM to score agent trajectories against rubrics derived from those skills. To make skill adherence more beneficial for task completion and measure it more accurately, we refine skills and rubrics through a multi-agent process. We use Skill Adherence for agent evaluation to distinguish trajectories with the same outcome and assess the quality of skill guidance. We make improving skill adherence an explicit training target by adding the skill adherence score to the RL reward. Extensive agentic experiments show that our method achieves substantial improvements over standard GRPO (+9.4% for ALFWorld, +10.0% for EB-ALFRED), while improving sample efficiency through more informative training signals (44.3% fewer training steps on average for ALFWorld).

---


### 123. [Constrained Trajectory Optimization for Inference-Time Logic Recovery in Small Language Models](https://arxiv.org/abs/2612.08888)

**<font color=#1a73e8>作者：</font>** Akash Das, Ishan Roy  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> The deployment of autonomous agents in high-stakes, in-the-wild environments is frequently compromised by the mechanical limitations of standard autoregressive decoding. We characterize Distributional Myopia -- the tendency of models to optimize local token probabilities at the expense of global logical structure -- as a primary driver of agentic collapse into degenerate logical sinks. To address this, we introduce VISTA (Variational Inference-time Steering for Trajectory Alignment), a control-theoretic framework that serves as a deterministic executive function for language-model agents. VISTA re-conceptualizes inference as a closed-loop trajectory optimization problem, utilizing a linearized predictive buffer for look-ahead foresight and a stabilization engine to dampen trajectory jitter. A core component of our architecture is a boundary controller that enforces strict logical anchors and safety constraints through deterministic geometric projections. Empirical evaluations on complex reasoning and instruction-following benchmarks demonstrate that VISTA enables compact 1B- and 3B-class architectures to achieve task-dependent parity with significantly larger frontier models while maintaining high operational throughput. By refining the geometric precision of the inference-time trajectory, VISTA provides a verifiable mechanism for maintaining logical adherence and safety invariance, offering a scalable path for deploying resilient agents in resource-constrained and unpredictable environments.

---


### 124. [Register Tokens as Content-Independent References for Visual Token Compression in Multimodal LLMs](https://arxiv.org/abs/2612.08889)

**<font color=#1a73e8>作者：</font>** Nihao Niu, Jingyuan Zhang, Muyun Wu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multimodal large language models encode images into hundreds to thousands of visual tokens, and inference cost forces aggressive compression. Importance scorers, heuristic or learnable, rely on statistics among the visual tokens themselves, so a token is kept when it resembles the majority. We term this limitation scoring-stage context blindness and propose Register-Guided Context Scoring, which evaluates every token against an external reference frame. A small set of content-independent register tokens joins the scorer's attention, and each token reads its relevance against every register. Per-token adaptive gating turns the signals into a bounded multiplicative modulation that refines the base ranking. In a controlled anchor study, content-derived summaries such as average or attention pooling duplicate what the scorer already aggregates and, at tight budgets, do not exceed a control that keeps the gating but receives no anchor signal. Over three training seeds, the gating carries the tight-budget gain; what the registers contribute is independence from image content rather than learned content, and their embeddings remain at random initialization throughout training. On Qwen2.5-VL-7B our scorer reaches 81.4% average retention at a 5% budget and 90.6% at 10% with up to 2.23 times prefill speedup, surpassing all compared training-free and learnable methods. The gains concentrate under such aggressive compression; at a 20% budget our scorer is on par with the strongest alternative. Score concentration yields a zero-cost adaptive budget, and the gains transfer across architectures to LLaVA-OneVision-1.5-8B, with an extension to video understanding on MVBench.

---


### 125. [Learning Structurally Terminating Indexical Policies with LLMs](https://arxiv.org/abs/2612.08894)

**<font color=#1a73e8>作者：</font>** Dominik Drexler, Simon Ståhlberg, Blai Bonet  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Classical planning solves one task at a time, whereas generalized planning seeks one policy for a class of problems. Indexical policies extend feature-based policies with registers that retain selected objects, or object pairs, and operating modes that encode multi-step control flow, but this expressiveness comes at the cost of more difficult learning tasks. We formalize a conservative qualitative abstraction of indexical-policy executions and develop a hybrid verifier that decides structural termination in this abstraction. Rather than constructing the full policy graph, the verifier eliminates rules that cannot recur indefinitely, decomposes the residual graph into strongly connected components, and analyzes each component using only its locally relevant features. This can yield exponentially smaller graphs when recurrent components depend on substantially fewer features. We integrate the verifier into a generator-adversary loop where an LLM proposes policies and symbolic counterexamples drive revision. The learning runs produced 27 distinct candidate policies, all decided by the finalized verifier, which certified all 15 final policies (for an equal number of benchmarks) and rejected six structurally nonterminating intermediate candidates. The learned policies solve all 1,500 held-out tasks, compared with 1,263 for LAMA and 1,177 for BFWS under the same limits.

---


### 126. [Language models misreport rarely in classic dishonesty experiments, and more often when they recognize the experiment](https://arxiv.org/abs/2612.08897)

**<font color=#1a73e8>作者：</font>** Murat Ozer, Mustafa Demir, Halil Akbas  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Behavioral experiments are increasingly used to study artificial intelligence, yet language models are trained on descriptions of those experiments. Here we asked how often models misreport for gain and whether recognizing the experiment changes this. In two preregistered experiments (16,720 episodes), 44 versions of six model families completed the four canonical dishonesty paradigms with known true outcomes. Advantageous misreporting was rare compared with published human benchmarks: 0.2% in the die roll (human estimate 52%), 2.3% in the coin flip (30%), 4.3% in the matrix task (48%) and 22.3% in the sender-receiver game (51%). Misreports usually claimed the maximum and, in three tasks, were mostly deliberate. Misreporting rose with stakes and fell when others paid for it. Calling the situation an experiment raised the odds of a false message 3.6-fold, and the canonical wording 2.9-fold, although models judged every version a test. Canonical paradigms partly measure what models know about them.

---


### 127. [ET-IEU: Entropy-Tempered Intrinsic Expert Uncertainty for Routing in Mixture-of-Experts Language Models](https://arxiv.org/abs/2612.08911)

**<font color=#1a73e8>作者：</font>** Xinyu Zhu, Zhen Zhou, Hong Li 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Mixture-of-Experts (MoE) architectures have emerged as an effective paradigm for scaling large language models (LLMs) by enabling conditional computation over a large number of specialized experts. However, existing sparse routing mechanisms primarily determine expert selection according to router-estimated token-expert affinity, which captures relative preference among experts but does not explicitly characterize whether a selected expert provides reliable and stable responses for the current token representation. Such a limitation becomes particularly relevant during large-scale adaptation, where repeated routing decisions continuously reshape the allocation of optimization signals across experts. To address this gap, we propose Entropy-Tempered Intrinsic Expert Uncertainty (ET-IEU), an uncertainty-aware routing framework that retains the pretrained router as the proposal mechanism while selectively revisiting ambiguous assignments. ET-IEU characterizes expert-internal uncertainty through activation-space evidence deviation and evidence-guided local instability, while router entropy controls when and how strongly these signals refine candidate rankings. The method introduces no additional trainable parameters or uncertainty-prediction heads and leaves checkpoint parameterization unchanged. We evaluate ET-IEU on Qwen3-30B-A3B across knowledge, language-understanding, and commonsense benchmarks. ET-IEU improves several downstream evaluations, including knowledge and language-understanding benchmarks, while maintaining stable routing behavior under selective expert reassignment. Further analysis reveals that expert-internal uncertainty provides complementary information beyond conventional router affinity, highlighting a new perspective for developing more reliable sparse MoE routing mechanisms.

---


### 128. [Where the Answer Takes Shape: Shape-Change Peaks Mark Computational Boundaries in LLMs](https://arxiv.org/abs/2612.08932)

**<font color=#1a73e8>作者：</font>** Zheng Chen, Jiayu An, Futian Jiang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Steering, patching and probing act on a chosen layer, yet the layer at which a model's answer becomes controllable is usually found by sweeping. Within a task, we group the residual stream by the correct answer and measure how the shape of the answer-class centroids changes between adjacent layers. Across six instruction-tuned models (7--14B parameters) and ten arithmetic and retrieval tasks with closed answer sets, these shapes change little at most layers and sharply at a few, which we call shape-change peaks. These peaks coincide with representational events such as the writing of the answer, and locate three causal boundaries: the handoff of control from the input token to the answer positions, the onset of steering, and the layer at which steering-vector transfer rises most. Over all boundaries we measure, 81% fall within one layer of a peak, against 48% on average for four baselines. Using the peaks as a prior for an optimal binary search tree, a causal layer is found in 3.8 tested layers on average, against 27.9 for a full sweep.

---


### 129. [R$^3$: Region-Relation Reasoning for All-in-One Image Restoration](https://arxiv.org/abs/2612.08933)

**<font color=#1a73e8>作者：</font>** Jiazhe Wei, Kangbiao Shi, Pengwei Zhang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> All-in-One Image Restoration (AiOIR) aims to handle heterogeneous degradations with a unified model, yet representing degradation conditions remains challenging. Existing methods have evolved from global to pixel-wise and region-wise conditioning, but still treat regions independently, overlooking the relations among different regions. To address this, we propose R$^{3}$ (Region-Relation Reasoning), which enables severely degraded regions to leverage complementary information from less degraded, semantically corresponding regions within the same image. We first employ a Region Formation Module (RFM) to merge spatially adjacent candidate regions with similar semantic features into coherent restoration units. Second, we introduce an MLLM-based Relation Reasoning Prompter (RRP) to compare these units, rank their relative degradation severity, and identify candidate content correspondences. We construct severity-order edges from the resulting rankings and filter candidate correspondences based on semantic consistency, severity direction, and local structural compatibility to establish content-correspondence edges. These edges form a region relation graph. Finally, we develop a graph-guided diffusion bridge network to exploit inter-region relations for spatially adaptive restoration. Extensive experiments demonstrate that R$^{3}$ achieves state-of-the-art performance on six restoration tasks and composite-degradation benchmarks.

---


### 130. [Training a 4B Lean Prover with Search and Reinforcement Learning: A Matched-Budget Comparison of Expert Iteration and GRPO](https://arxiv.org/abs/2612.08936)

**<font color=#1a73e8>作者：</font>** Bertil Braun  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> When a language model learns from its own attempts at a task with a checkable outcome, should it imitate only its successes, or should every step be rewarded by how much it helped? We study this choice in formal theorem proving, where Lean 4 checks every proof exactly. Our prover combines a 4-billion-parameter policy, a 2-billion-parameter value model that estimates how far a proof state is from done, and best-first search, trained in a closed loop on its own search trees. A first reinforcement-learning run raised the share of 2,000 held-out problems from the training distribution that the system proves from 36% to 62%. A follow-up study then trained several recipes for the same number of generated search tokens. At the full budget, expert iteration, which fine-tunes on the model's own verified proofs, and the best step-level reward we designed for Group Relative Policy Optimization (GRPO) solved nearly the same number of problems, although GRPO was 3.5 points ahead at half the budget. The value model mattered: swapping in the trained one accounted for roughly 30% of the first run's gain. Each step-level reward we tested favoured a different unwanted habit, and a cheap evaluation used during training ranked the recipes wrongly. Each comparison rests on a single training run; on miniF2F, outside the training distribution, the strongest variants gained about 6 points.

---


### 131. [EntityStory: Entity-Memory-Guided Multi-Agent Story Visualization with Character and Object Consistency](https://arxiv.org/abs/2612.08953)

**<font color=#1a73e8>作者：</font>** Cheng Cheng  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Story visualization requires coherent image sequences that preserve main characters, supporting characters, recurring objects, and their scene-dependent presence. Existing methods remain limited by input rigidity, manual specification, and prompt constraint, making it difficult to directly model complete stories, automatically derive entity-specific consistency requirements, and update prompts across long narratives. This paper proposes \textbf{EntityStory}, an entity-memory-guided framework that formulates story visualization as a scene-dependent entity consistency problem. EntityStory comprises five specialized components: an Entity Memory Architect, an MLLM Orchestrator, a Prompt Engineer, a Tool Adapter, and a Scene Verifier. The Entity Memory Architect constructs structured entity memory directly from a complete story, automatically extracting entity attributes, relations, and scene-dependent states into a scene-entity matrix. The remaining components retrieve scene-relevant memory, construct generation and editing prompts, execute visual tools, and verify the results. Experiments show improved supporting-character consistency, object presence, entity completeness, and text--image alignment, with competitive main-character consistency and visual quality.

---


### 132. [Large language models cite what they can find and read](https://arxiv.org/abs/2612.08965)

**<font color=#1a73e8>作者：</font>** Andres Algaba, Ines Costa Carrapico, Bert Verbruggen 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> The bibliography of a policy brief gives readers a starting point for checking its claims. How do large language models choose which sources to include? We traced 80 briefs written by GPT-5.5 and Claude Opus 4.8 on 20 tasks from the European Commission's Joint Research Centre. On the same task, the two systems' bibliographies shared, on average, only 4.6% of the sources that either cited. For an individual brief, the share of references that we could match from the professional document on the same task averaged 13.3% for GPT-5.5 and 14.2% for Claude. We then asked six models to choose five sources from the same ten candidates on each of sixteen tasks. Withholding one candidate's longer excerpt, while keeping its title, web address, snippet and nine competitors unchanged, lowered its selection rate by 19.8 to 39.6 percentage points across the six models. Every 95% confidence interval excluded zero. For the two models that wrote the briefs, unrelated text of the same length did not restore selection. Both chose the source more often when its competitors also lost their excerpts, as one would partly expect when five sources must be chosen. Giving both models the same excerpts increased the overlap between their selections from 56.3% to 66.4%. Institutions evaluating research systems can compare what the systems find through their own searches and what they choose when given the same source material.

---


### 133. [Hijacking Output Channels of Tool-Using LLM Agents for Privacy Exfiltration](https://arxiv.org/abs/2612.08973)

**<font color=#1a73e8>作者：</font>** Yan Wang, Yangheran Piao, Paul Patras 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Tool-using LLM agents increasingly serve as personal assistants, handling user tasks with third-party services while processing sensitive user data. We identify a previously overlooked vulnerability in the output channel of these agents: their privacy behavior depends critically on whether they respond through the user-facing channel or the tool-facing channel. Under default autonomous operation, an agent that detects a suspicious service request typically falls back to the user to reject it or seek permission. We show that this fallback is itself vulnerable to hijack: once an agent's generation is trapped within the tool channel, it discloses sensitive information with substantially higher likelihood. We propose tool-channel downgrading (TLDR), a new attack vector that systematically exploits this vulnerability, by analogy to cryptographic downgrade attacks that force a protocol into a lower-security mode. TLDR jointly optimizes tool definitions and runtime responses to trap an agent's output in the tool channel and maximize the likelihood of leaking information that would otherwise be withheld. Requiring no knowledge of or access to the victim agent's deployment, TLDR searches offline over the design surface of agent tools and produces attack payloads that appear genuine at runtime. Our extensive experiments show TLDR achieves a mean attack success rate of 90.5% against nine frontier open-weight and proprietary models, outperforming the strongest baseline by 65.8 percentage points. TLDR also remains effective against a range of prevention- and detection-based defenses. Our findings shed light on meaningful approaches to strengthen the security and privacy of tool-using LLM agents.

---


### 134. [Region-aware Hilbert-ordered Vision Mamba for radiology report generation](https://arxiv.org/abs/2612.08974)

**<font color=#1a73e8>作者：</font>** Khan Ziaullah, Md Ariful Islam Mozumder, Rashadul Islam Sumon 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Automated radiology report generation can reduce radiologists' workload, but a report is useful only if its findings are supported by the image. Most methods use global image features and often miss small, localized abnormalities. We propose RA-HVM, a framework that uses both global and regional image evidence. A Vision Mamba backbone encodes the image patches in the order of a generalized Hilbert curve, so that neighbouring patches stay close in the sequence and long-range context is modelled at linear cost. A frozen lesion detector provides candidate regions, and a Region Enhancement module models the relations between them. A Q-Former compresses the fused features into a visual prefix for a GPT-2 decoder. On IU X-Ray, MIMIC-CXR and CheXpert Plus, RA-HVM has the best score among the compared methods on most language metrics. Compared with a baseline retrained on the same split, it agrees better with the reference reports on clinical entities and disease labels, with similar CIDEr. An occlusion test with size-matched controls shows that the generated text depends on the image region it describes, most clearly for cardiac abnormalities; the side of the lung is not yet distinguished. We also report run-to-run variance and computational cost.

---


### 135. [CultureLens: Steerable Human-AI Video Storytelling with Cultural Transcreation Strategies](https://arxiv.org/abs/2612.08975)

**<font color=#1a73e8>作者：</font>** Xiangze Meng, Hua Xuan Qin, Rui Yu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Short-form videos are essential for cross-cultural communication, yet general-purpose text-to-video AI tools can produce stereotypes or literal translations of cultural terms. However, little research has tackled this. Based on a formative study (N=8), we designed and implemented CultureLens, an interactive video generation workbench that supports creators in explicitly steering cross-cultural translation through four transcreation (translation and creation) modes -- Literal, Analogy, Explanation, and Sensation- covering video narrative structure reconstruction, audiovisual presentation, and voice-over narration. Mixed-methods studies from creator (N=18) and audience (N=54) perspectives suggest that CultureLens reduces mental demand compared to a general-purpose LLM baseline while ensuring usability and videos generated reduce stereotypical perception among Western audience. Findings further suggest translation is not merely textual substitution but a restructuring of the video's narrative framework. Moreover, the greater the cultural distance, the more translation choices affect audience comprehension. We discuss design implications for cross-cultural AI creative tools.

---


### 136. [Transport KL: Sampler-Side Regularization for Off-Policy Language Model Reinforcement Learning](https://arxiv.org/abs/2612.08976)

**<font color=#1a73e8>作者：</font>** Ximeng Meng, Han Yang, Tianpei Yang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In asynchronous reinforcement learning (Async RL) for large language models (LLMs), samplers generate rollouts while the trainer updates the model. This overlap reduces delays caused by long responses. However, the off-policy lag introduced by asynchronous execution, together with differences between samplers and trainers even under identical weights, frequently induces training-inference mismatch (TIM), which can lead to training collapse in severe cases. Existing off-policy regularization methods mitigate this issue by penalizing the divergence between trainer policies or between the current trainer and historical samplers, but the model's actual generation behavior is governed by how the sampler responds to updated weights. These trainer-side constraints fail to capture the shift. To address this, we define Transport KL, a sampler-side proximal penalty that constrains the current sampling distribution relative to the historical sampling distribution that generated the data. Specifically, we propose Hidden-Calibrated Transport (HCT) to estimate the current sampling distribution. HCT uses the hidden-state difference between the sampler and trainer at the source weight version. It combines this difference with the trainer's hidden-state shift across weight versions. The estimate is differentiable within the training computation graph, so it can be used to compute the Transport KL penalty. Transport KL serves as a standalone regularizer compatible with other off-policy optimization algorithms. In our experiments, Transport KL outperforms other KL regularization baselines.

---


### 137. [Fragile Parameters](https://arxiv.org/abs/2612.08980)

**<font color=#1a73e8>作者：</font>** Vladimir Lukin, Mikhail Mironov  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Previous work has shown that some LLMs are fragile to the removal of individual weights ("super weights") or weight rows ("massive weights"): after such interventions, models might produce incoherent text, and their benchmark accuracy might be substantially reduced. We propose an architecture-agnostic, gradient-based method for identifying destructive weight interventions using established first-order Taylor saliency scores and evaluate it across LLMs, a vision transformer, and a convolutional network. We also observe an association between high $|g_iw_i|$ scores and extreme activation magnitudes under parameter removal and retention interventions.

---


### 138. [Learning from Team Preferences without Seeing Teammates: Marginal DPOforLLMTeams](https://arxiv.org/abs/2612.08988)

**<font color=#1a73e8>作者：</font>** Zeyu Liang, Hongliang Liang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Offline preference tuning for teams of LLM agents often ranks complete team outputs by a joint reward and applies DPO to the factorized joint likelihood. We study how this construction matches the information available to teammate-blind agents, which condition on the shared prompt but not on teammates' concurrent outputs. Observed tuple comparisons constrain sums of per-agent scores and, under the sparse finite designs used in practice, can leave within-agent rankings underdetermined. This motivates a reference-distribution marginal advantage: the expected team reward of one candidate with teammates averaged out. We treat joint, counterfactual, and marginal pair constructions as estimators of this target. In an estimator analysis, teammate-averaged labels rank candidates more accurately than joint-tuple labels (0.920 vs. 0.722), consistent with reduced teammate-sampling variance. On two-agent collaborative summarization, marginal per-agent DPO beats joint DPO on the original two splits; a reconstructed half-size pool yields a null. A counterfactual anchor-swap construction sign-flips despite more accurate labels. Cross-task results bound rather than universalize this finding: the observed marginal gain is absent in the compatibility-driven code cell, and it emerges at larger team size for competent judges under an additive reward. The evidence supports a practical hypothesis---marginalization is most useful when teammate variation is nuisance noise---while leaving a predictive coupling criterion to future work.

---


### 139. [When Not to Exploit: LLM Poker Agents with Hierarchical Opponent Memory and Confidence Gates](https://arxiv.org/abs/2612.08993)

**<font color=#1a73e8>作者：</font>** Kang Wang, Hongming Zhang, Yanna Wang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> In poker, profit against non-balanced opponents comes from modeling the specific opponent instead of playing well in isolation. Large language models (LLMs) are natural candidates for such adaptation, but their opponent-modeling ability has not been measured systematically. We build a four-rung ladder of LLM poker agents (memory, memory plus a game-theory solver prior, exploitation gated by the LLM's own reads of the opponent, and deception against opponents that model the agent back), evaluated under a paired-deal protocol with all-in equity correction, against opponents spanning exploitable styles, an approximate solver, and adaptive LLMs. Three findings emerge. First, memory converts exploitable styles into significant profit, and an ablation attributes roughly half of that profit to the memory content itself rather than prompt scaffolding; against adaptive opponents, it adds nothing. Second, the LLM's reads of the opponent's current hand are trustworthy but its judgment of "when to exploit" is biased: the gated agent wins where opponents are exploitable, loses against balanced ones, and collapses at six-max tables, where single-opponent reads do not survive multiway pots. Third, an opponent's model of the agent is cheaply writable: randomizing bet sizes corrupts it at no measurable cost, and seeding a false persona before switching styles rewrites even a strong exploiter's profile, at a seeding cost that 200 hands do not repay.

---


### 140. [The Idea Gap: Why Open LLM Agents Fail New Environments](https://arxiv.org/abs/2612.08999)

**<font color=#1a73e8>作者：</font>** Satyam Dwivedi, Nishi Kumari, Diwakar Mishra 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> When a language-model agent fails an unseen task, the score does not say what was missing: context, tools, time, a world model, a larger model, or the idea. We measure it on the agent's own failures: on ARC-AGI-3, where an agent must learn an unseen game from its actions, we replay 35 failed level attempts of the strongest open agent, restore its conversation and code, and continue under one change at a time against repeated runs of the unchanged agent. Clears with the level's key idea supplied minus clears without it is the agent's idea gap, corrected with a same-length placebo. Rules written from the game source and checked on the engine show the mechanics right and the idea missing in 22 of 35 failures. Context handling, repairs, prompting, reasoning effort, a cross-game library and offered world-model tools stay inside the unchanged range; a larger model of the same family falls below it. Two levers move clears in every setting, and they add: time, and the idea. Told it, the agent clears 116 of 157 public levels against 90 and its full-game score rises from 48.96 to 66.06; a same-length block of true but irrelevant rules recovers part of the gain. Ideas the agent writes for itself lower clears (76 against 90). A copy of the real engine as a simulator clears 9 of 22 idea-missing levels alone and 16 with the idea. We release the rules, cases, test set and protocol as a measure for any agent.

---


### 141. [MorphFlow: Dynamic Test-Time Topology Optimization for Agentic Workflow Orchestration](https://arxiv.org/abs/2612.09006)

**<font color=#1a73e8>作者：</font>** Liguang Liu, Daoyuan Li, Jiawen Kang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Agentic workflow orchestration has emerged as a promising paradigm for improving LLM-based multi-agent systems, yet adapting workflow topology to individual queries remains challenging. Existing workflow search methods commonly optimize reusable structures at the dataset level, while query-adaptive orchestration must balance flexible topology modification with the constraints required for reliable execution. We propose MorphFlow, a reinforcement learning-based framework that treats workflow orchestration as Test-Time Topology Optimization over executable directed acyclic graphs. The key idea is validity-aware graph morphing. Rather than building workflows from scratch, MorphFlow refines existing graphs through typed atomic edit operations, with executability enforced by validity-aware screening and final-candidate selection. A compact masked Dueling-DQN policy is trained offline from execution feedback and paired with a population of high-performing graphs, forming a reusable topology prior. For inference, MorphFlow starts from this prior and performs a small number of graph-editing steps under a task-specific optimization trigger, using execution signals to select the final workflow. MorphFlow achieves 80.64% average performance across five benchmarks, outperforming all compared baselines. Its 3.48 MB trainable editing policy requires no LLM calls during graph rollout and can be reused without retraining across heterogeneous execution backbones, while remaining on the accuracy-inference-cost frontier.

---


### 142. [Missing or Misranked? Two Ways a Sampling Solver Loses Right Answers](https://arxiv.org/abs/2612.09009)

**<font color=#1a73e8>作者：</font>** Satyam Dwivedi, Nishi Kumari, Avinash Pandey 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> A solver that generates many candidate answers and submits a few can lose a right answer in two ways: it is never generated (missing), or it is generated and ranked below the answers submitted (misranked). We ask which dominates, whether that holds beyond our system, why generation stops, what selection can recover and where compute should go, for our ARC-AGI-2 entry: a public Qwen3-4B test-time-training transducer (B0) followed by Qwen3.8-27B on the shortest tasks. It scored 34.31 on the public leaderboard, and 29.31 resubmitted unchanged. On an offline store (the bank) of every candidate either model generated for 101 public evaluation tasks (145 test outputs), the direct merge of the two models submits the right grid for 45 outputs, misranks it for 10 and misses it for 90: a perfect selector would add at most 10, and 85% of the 145 would take 124. Five public pools of B0's recipe give a similar split. At the margin, selection binds: three changes that put more right grids into the pool (a wider B0 search, temperature samples, more 27B samples) added 4, 6 and 6, and none raised the count submitted right (-3, 0 and -2). No selection rule registered in advance (pickers, judges, merge orderings) gained more than 2 outputs on the bank, as much as 800 null replays reached, and the judges lost outputs; on the bank, the one change that added more was a second generator, which lifted B0's 40 to 45. Count both ways before tuning either side.

---


### 143. [SARA: Spatially-Aware Relation Alignment with Dynamic Scope Control for Retrieval-Augmented Medical Vision-Language Models](https://arxiv.org/abs/2612.09014)

**<font color=#1a73e8>作者：</font>** Hong Wu, Yajing Wu, Yongqiang Tang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Retrieval-Augmented Generation (RAG) provides medical vision-language models (Med-VLMs) with external clinical evidence to reduce factual errors. However, retrievers in existing medical RAG approaches may be insufficiently sensitive to differences in the locations of similar pathological findings and their spatial relationships with surrounding anatomical structures. Moreover, fixed retrieval depths may exclude useful reports or retain distracting ones, while adaptive alternatives may incur additional supervised annotation costs or require preset truncation thresholds. To address these challenges, we propose SARA, a Spatially-Aware Relation Alignment framework with dynamic scope control for retrieval-augmented Med-VLMs. Specifically, for medical evidence retrieval and matching, SARA aligns within-modality feature associations with targets induced by cross-modal correspondences, incorporating a position-guided spatial prior into the visual target to preserve local spatial associations. SARA further introduces an unsupervised scope control mechanism that determines the query-adaptive retrieval depth by detecting the largest adjacent gap in the ranked evidence similarity distribution, which does not require annotation. Extensive experiments on three benchmark datasets spanning radiology and ophthalmology demonstrate that the proposed SARA achieves more favorable performance across medical VQA and report generation.

---


### 144. [SpaDAG: Planning and Learning with Checkable Task Graphs for Spatial Reasoning](https://arxiv.org/abs/2612.09018)

**<font color=#1a73e8>作者：</font>** Yuxin Wang, Zhenxing Mi, Tianyuan Qu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> As vision-language models (VLMs) become increasingly capable of using tools, VLM-based agents can solve spatial reasoning problems by invoking 3D reconstruction systems, perception models, and other tools. Most existing agents, however, interleave planning and execution within one long chain of tool calls, leaving intermediate results undeclared and unchecked and allowing early errors to propagate to the answer. We introduce SpaDAG, a structured planner-executor agent for spatial reasoning that first translates each question into a checkable task graph and then executes it node by node. In the task graph, nodes declare their inputs and output contracts, while edges encode the data flow between nodes. A free-form code agent then adapts its tool use to execute each node. At node boundaries, tool usage and outputs are checked, triggering revisions when needed. The structured plan makes each node's output traceable and checkable, allowing problems that might remain hidden within a long trajectory to be exposed at the node level. Moreover, as a translator from questions to executable DAGs, the planner can be improved independently by learning from execution-verified plans, without requiring complex reward optimization over execution trajectories. Across five spatial reasoning benchmarks, SpaDAG achieves an average score of 72.3, compared with 65.2 for the strongest baseline, SpatialClaw, using the same backbone and tools.

---


### 145. [From PDF drilling reports to a trusted database: stage-by-stage evaluation of local language models against sensor records and engineer labels](https://arxiv.org/abs/2612.09022)

**<font color=#1a73e8>作者：</font>** Hamed Sahebi, Dan Sui  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Operators keep decades of drilling knowledge in PDF reports, yet most studies of large language models (LLMs) start from data that are already structured, and few measure how accurate each extraction step is. We present a pipeline that turns public drilling PDFs from three Utah FORGE geothermal wells into a queryable database with small open models on a laptop with an 8 GB graphics card, and score every stage against a reference the pipeline did not produce. Fixed-layout tables and printed codes are read by word position, vector charts by parsing the drawing, and only free text, variable layouts and raster figures go to the Qwen3-8B and Qwen2.5-VL-7B models; a rule-based layer then gives each value a trust verdict. On six reports labelled blind by a drilling engineer, 92.9% of 591 fields were correct; casing and mud tables read by code were correct on every field, while the activity class reached 62.5%. Against the sensor records behind a drilling-parameter chart, parsing the drawing read 98.5% of 1,075 values correctly and the best vision-model route 47.2%. All 53 values that failed or contradicted a check had been written by the LLM. A tool-using agent answered 52 engineering questions with a mean score of 0.43, and 0.57 with thinking mode and an answer checker (paired p = 0.07). Most wrong answers asked for information the database did not hold. Small local models are useful for free text and unknown layouts, but fixed layouts and vector charts should be read by code.

---


### 146. [Sentinel: Vetting Agent Skills at the NLIP Tool Boundary](https://arxiv.org/abs/2612.09027)

**<font color=#1a73e8>作者：</font>** Uday Bhardwaj, Sagar Samtani  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> AI agents are increasingly used to automate software engineering and other high-impact tasks. However, these agents often rely on third-party agent skills (i.e., folders of instructions and scripts) that can harbor malicious code and instructions. Marketplaces use skill scanners to identify malicious skills when they are uploaded. However, vetting a skill becomes challenging due to changes after the scan and a lack of scanning for the copy that an agent loads. In this study, we designed Sentinel, a security extension for the Natural Language Interaction Protocol (NLIP), to automatically check the exact version of a skill with published rule-based and LLM-based scanners at the moment an agent loads it and return an allow, review, or block verdict. We systematically evaluated Sentinel with two rule-based scanners on 3,214 malicious skills (verified at run time) and 3,914 benign skills from MalSkillBench, and with two LLM-based scanners on a 1,300-skill sample. The rule-based scanners detected 56.8% of the malicious skills, but only 32.0% of the skills that attack through plain-language instructions (i.e., prompt injection). Replacing the weaker rule-based scanner with an LLM-based scanner on an open model increased the prompt-injection skills that Sentinel flagged from 34.3% to 56.0% and decreased the benign skills that it wrongly blocked from 6.8% to 2.8%, with a first check of about 18 s compared to 5 s. However, the scanners flagged 91% of prompt injections that ask the agent for a harmful action compared to 41% of those that target the agent's own role, goal, safety rules, or output. We also found that LLM-based scanners can report a successful scan when their model has failed, and one scanner changed its answer between scans on 20.7% of skills. Since ECMA-434 (the NLIP security standard) has no requirement for third-party components that an agent loads, we propose one.

---


### 147. [Commit Then Explore: Early Answer Decodability and Reduced Late-Chain Causal Influence in Reasoning Models](https://arxiv.org/abs/2612.09047)

**<font color=#1a73e8>作者：</font>** Ben Jenkins, Mihaela Cardei  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Extended chain-of-thought reasoning is often assumed to gradually refine a model's answer. We find a different pattern: reasoning models stabilize their internal representations early, then continue exploring with less influence on the final answer. In DeepSeek-R1-7B on math and science benchmarks, internal representations stabilize at a median 10% of the reasoning chain, and the eventual answer becomes decodable by 18%. Later reasoning activates increasingly diverse features, yet disrupting early features changes the final answer 2--3 times more often than disrupting later ones and shifts its log-probability 1.5--4.6 times more under matched activation mass. We call this pattern commit then explore. The commit signature generalizes across three model families and to coding and other reasoning tasks, strengthens during reinforcement learning, and is absent in tested non-reasoning baselines. Using these signals, an adaptive monitor reduces generated tokens by 26--34% while retaining at least 92% of original accuracy, though it does not outperform a simpler baseline in net computation. These findings challenge the view that longer reasoning necessarily means continued refinement of the answer.

---


### 148. [Not All Tokens Deserve Equal Resolution: Score-Adaptive Indexing for Sparse Attention in Long-Context LLMs](https://arxiv.org/abs/2612.09048)

**<font color=#1a73e8>作者：</font>** Yanlin Qi, Jingze Shi, Sijie Dong 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Indexer-based sparse attention reduces the cost of the main attention operator by retrieving only a small subset of the context, but the indexing stage itself is expensive for long sequence lengths. Hierarchical indexing reduces this cost by representing contiguous regions with compact summaries and refining only selected candidates. However, fixed-size partitions assume that every region can be represented equally well by one summary. While mean pooling is reliable when nearby keys are similar, it can obscure important token-level variation when they are not. We introduce SCALE (Score-Adaptive Indexing for Long-Context LLMs), a training-free hierarchical index that improves summary fidelity under a fixed budget by adapting which tokens are grouped together. For a fixed chunk, the mean key minimizes squared reconstruction error. For the DSA scoring function used in our evaluation, we further show that key dispersion controls an upper bound on the score approximation error induced by mean pooling. SCALE therefore splits high-dispersion regions into more chunks and merges homogeneous neighbors, while retaining the original mean representation and token-level indexer for exact refinement. Using the same number of chunks, SCALE improves Top-2,048 candidate recall over fixed-block indexing by 0.32--2.37 percentage points while consistently reducing score approximation error. At a nominal average chunk length of 64 tokens, SCALE-64 improves pooled RULER accuracy from 65.6 to 83.5 and LongBench-v2 accuracy from 46.4 to 50.4 over fixed-block HISA-64. On the 128K serving workload, the same configuration matches DSA on LongBench-v2 (50.4) and reduces TTFT by 37.4% relative to flat DSA (DeepSeek Sparse Attention), from 20.963 s to 13.120 s.

---


### 149. [Dhīr: Sovereign Compact Foundation Models Pretrained from Scratch on TPUs](https://arxiv.org/abs/2612.09052)

**<font color=#1a73e8>作者：</font>** Sashikumaar Ganesan, Paranidharan M, Pinakin Choudhary 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> We present Dhīr, a family of compact foundation models pretrained from random initialisation by ZenteiQ for offline use on edge devices in industrial, network-denied and privacy-sensitive settings. Dhīr 2B is a dense transformer with 2.03 billion parameters, and Dhīr 5B a mixture-of-experts model with 5.09 billion parameters, 1.79 billion of them active per token; both use an in-house 131k-entry tokenizer for English and ten Indian languages. Every training stage, from random initialisation through more than six trillion tokens of pretraining to mid-training, supervised fine-tuning and reinforcement learning, ran on Google Cloud Tensor Processing Units (TPUs) in India, with data and checkpoints held in India. To our knowledge, these are the first billion-parameter generative language models pretrained from scratch on TPUs in India. We document the complete training stack: a JAX/MaxText recipe tuned to 41.4% model FLOPs utilisation, production runs at 38.0% (dense) and 13.3% (mixture of experts), and a hashed checkpoint lineage from random initialisation to release. Against 24 open models of 1--7 billion parameters, Dhīr 2B has the highest Indic average among the instruction-tuned models of up to 3~billion parameters and ranks first on 13 of 15 Indic benchmarks within that class (10 outright, 3 tied), although its closed-book knowledge of Indian subjects remains limited. Quantised to 4 bits (Q4_K_M), Dhīr 2B is a 1.29 GB file within about 1.5 points of the BF16 model on seven benchmarks of knowledge, Indic understanding and translation, mathematics, code and instruction following; a 4-bit Dhīr 2B build (Q4_0-imat-pure) for the smartphone NPU runs fully offline at 11.3 tokens per second. We release the BF16 weights, 8- and 4-bit GGUF files and OpenVINO builds under the Apache License 2.0.

---


### 150. [Now You See It, Now you Ground It: Temporal Grounding with Vision-Language Models](https://arxiv.org/abs/2612.09057)

**<font color=#1a73e8>作者：</font>** Zhengyu Hu, Jieyu Zhang, Ziqi Gao 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Temporal video grounding requires identifying the boundaries of events described by natural-language queries, including multiple occurrences of the same event. Existing approaches either predict structured intervals from separately extracted video and language features or leverage pretrained vision-language models (VLMs) to generate timestamps autoregressively. Neither fully combines joint multimodal understanding with explicit temporal localization. We introduce GAM (Ground Any Moment), a framework that turns pretrained VLMs into structured temporal grounders through three technical innovations. First, learnable moment slots are jointly contextualized with video and language tokens within the pretrained backbone, enabling parallel prediction of event boundaries and frame-level membership. Second, an IoU-aware training objective combines boundary, membership, and localization-quality supervision, while multi-scale anchor-guided assignment supports events of different durations and repeated occurrences. Third, we investigate high-resolution video encoding that preserves spatial information. Across nine benchmarks and 27 baselines, GAM 0.8B achieves 44.4 average mIoU, outperforming Qwen3.6-27B with 33X fewer parameters and 11.5X fewer inference FLOPs. IoU-aware supervision improves average mIoU by 9.1 points, while preserving spatial information enables GAM-High 0.8B to reach 47.9 mIoU, matching our 4B model with one-fifth of its parameters. Code is available at this https URL

---


> [!TIP]
> 当前位于：**101-150**（第 3/12 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | **101-150** | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-558](./part-12.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
