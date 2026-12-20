# 🔐 大模型安全相关研究 | 2026年12月21日

> 本类共 **6** 篇论文

> 仅聚焦 LLM / MLLM / Agent 自身的攻击、防御、安全、隐私与对齐问题。

> [!TIP]
> - [返回当日日报目录](../index.md)

---

### 1. [AdvCoT: Jailbreaking LLMs through Reasoning Trajectory Hijacking](https://arxiv.org/abs/2612.28030)

**<font color=#1a73e8>作者：</font>** Quanchen Zou, Guojun Li, Haowen Dai 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Modern Large Language Models (LLMs) undergo extensive safety alignment to refuse malicious requests, yet this process creates a fundamental tension between harmlessness and in-context instruction following. While contemporary alignment is highly effective against direct zero-shot queries, it remains vulnerable when harmful goals are embedded within structured reasoning patterns. Specifically, an LLM's autoregressive tendency to preserve in-context reasoning schemas can dominate its post-training refusal priors. To systematically expose and evaluate this vulnerability, we introduce Adversarial Chain-of-Thought (\tool{}), a single-query, zero-iteration black-box jailbreak framework that steers the target model's conditional generation through in-context reasoning trajectories. Because aligned models refuse to produce unsafe intermediate logic natively, \tool{} decouples trajectory synthesis from target execution by employing an unaligned open-weight auxiliary model offline to elicit explicit, causally coherent reasoning paths for semantically proximate proxy tasks. Structured as few-shot adversarial demonstrations, these trajectories bias the target model's conditional generation toward extending the demonstrated reasoning pattern and producing the prohibited output rather than triggering default refusals. Extensive evaluations across six frontier open-weight and proprietary LLMs on HarmBench and StrongREJECT demonstrate that \tool{} achieves an average Attack Success Rate (ASR) of 90.57\% on HarmBench and 89.56\% on StrongREJECT (90.06\% overall), substantially outperforming existing baselines and remaining resilient against token-, prompt-, classifier-, and demonstration-level defenses. Our findings reveal an alignment granularity mismatch between zero-shot refusal training and trajectory-based inference, underscoring the urgent need for reasoning-aware safety defenses.

---


### 2. [MetaGrail: An Agent Guardrail via Meta-Reasoning over Meta-Knowledge](https://arxiv.org/abs/2612.28644)

**<font color=#1a73e8>作者：</font>** Weidi Luo, Tianao Song, Hao Li 等 15 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) have evolved from passive content generators into autonomous agents capable of making tool calls, accessing diverse resources, and acting in real-world environments. Across agent harnesses, this expanded access creates risks such as sensitive data leakage, unauthorized access or actions, and data corruption. Protection requires safety decisions that depend on context, generalize to changing environments, and remain efficient to enforce. Existing approaches do not yet meet all three requirements. We therefore present Meta Agent Guardrail (MetaGrail), a training-free guardrail harness coupling meta-knowledge with meta-reasoning across agent harnesses without manually specified safety policies. MetaGrail automatically generates safety conditions, evidence dependencies, and meta-knowledge, organized in a structured Security Knowledge Base. Its foreground uses meta-reasoning to select conditions for assessment, coordinates auditing subagents, reuses valid evidence, and acquires missing evidence for intervention decisions. Background self-supervision reviews interventions and separately evaluates task completion and execution safety, refining the knowledge base at test time without external safety labels. We evaluate MetaGrail on AgentDojo, AgentDyn, and DecodingTrust-Agent Platform (DTAP) tasks across multiple victim models and agent harnesses. MetaGrail achieves state-of-the-art overall defense among evaluated baselines, with a sample-weighted attack success rate (ASR) of 2.01% and utility of 87.87%. Averaged across two guardrail backbones, auditing a proposed tool call on benign tasks takes 1.67 s with test-time adaptation. The security knowledge base generalizes across domains and execution contexts and remains useful with a different guardrail backbone, even when the victim model changes.

---


### 3. [Two-Stage Hidden-State Safety Monitoring for Masked Diffusion Language Models](https://arxiv.org/abs/2612.28745)

**<font color=#1a73e8>作者：</font>** Dat Nguyen, Thong Bach, Truyen Tran  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Masked diffusion language models such as LLaDA and Dream decode tokens in parallel under bidirectional attention, exposing even preference-aligned models to prefilled response anchors and masked prompt-slot attacks with 64-84% attack success rates. Existing inference-time defences either miss these attacks, degrade benign utility via prompt remasking, or monitor only final-layer states that weaken under anchor prefilling. We present a two-stage hidden-state monitor trained strictly on natural prompts without external classifiers or multi-step regeneration. Stage 1 probes initially masked positions at step 0 across three depth bands using shrinkage-LDA orthogonalized against the model's refusal subspace, blocking overt jailbreaks before denoising and routing borderline prompts to Stage 2. Because mask-fitted probes degrade once tokens unmask, Stage 2 fits an unmasked compliance probe on the intact model's mid-upper layers using offline refusal-direction ablation on natural prompts, scoring the completed canvas in a single extra forward pass (one pass on top of T=128 denoising passes; wall-clock overhead not measured). Across LLaDA-8B-Instruct, LLaDA-1.5, and Dream-7B, our defence reduces residual HarmBench attack success rates to 0.00-0.08 across diffusion-native and prompt-only jailbreaks while answering 0.86-0.93 of natural benign prompts (0.97-0.99 coherence). Its main cost is over-refusal of benign prompts on harmful-sounding topics, which we trace to a scope limit of jailbreak-free linear probing: at step 0, the harm read learnable from natural prompts coincides with the model's own refusal propensity. Under the adaptive attacks we evaluate, a 20-token output prompt injection lowers autoregressive self-check recall to 0.0-6.2%, whereas our probe retains 90.6-100% recall and cuts Best-of-12 search success 3-6x below self-checks on LLaDA.

---


### 4. [VLMVaccine: A Defense Against Jailbreak Attacks on Vision-Language Models Preserving Legitimate Functionality and Inference Efficiency](https://arxiv.org/abs/2612.28757)

**<font color=#1a73e8>作者：</font>** Hongyi Miao, Jun Jia, Wei Sun 等 14 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Compared with text-only large language models, vision-language models support visual perception through multimodal inputs, but this capability also expands the attack surface for jailbreak attacks. Existing jailbreak defenses for VLMs achieve defensive effectiveness at the expense of practical deployability. In this paper, we first redefine the objective of jailbreak defenses as a balanced triangular trade-off among strong defensive effectiveness against jailbreak, preservation of legitimate functionality for benign usage, and high inference efficiency. Guided by the triangular objectives, this paper proposes \textbf{VLMVaccine}, a LoRA-adapter-based model vaccine against jailbreak attacks on VLMs. To defend against diverse jailbreak attacks without compromising legitimate functionality, VLMVaccine adopts a divide-and-conquer strategy customized for distinct jailbreak categories. Dedicated model vaccines, each aligned with a specific jailbreak category, are fine-tuned on hybrid data to robustly protect vulnerable modules. During inference, the lightweight LoRA-based model vaccines incur negligible computational overhead. Experimental results across multiple benchmark datasets demonstrate that VLMVaccine outperforms existing jailbreak defense methods on defense effectiveness while preserving legitimate functionality and inference efficiency.

---


### 5. [ZK-Bind: Stealing-Resistant Zero-Knowledge Watermarking for Large Language Models](https://arxiv.org/abs/2612.28856)

**<font color=#1a73e8>作者：</font>** Xiaoyu Li, Zongzheng Zheng, Zheng Gao 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Verifying whether plain text originated from a specific large language model (LLM) faces a conflict between public auditability and key secrecy: publishing a symmetric key lets adversaries scrub or spoof watermarks, whereas private detection forces courts to trust unverified provider claims. Recent zero-knowledge watermark detectors prove execution against one committed static key, leaving a Stealing---Grinding---Repudiation Trilemma unresolved. Static keys leak token-frequency shifts across public traffic, letting multi-query watermark stealing forge text at 100.0% success under the provider's commitment. Rotating unbound per-response nonces blocks API stealing, but lets a dishonest provider grind nonces in milliseconds to falsely claim 99.995% of human texts while blowing up exoneration circuits exponentially. Moreover, deterministic thresholds enable 1-bit oracle scrubbing on 81.9% of texts within 256 queries. We introduce ZK-BIND, a zero-knowledge watermarking system built on self-extracting antithetic subspaces over BN254. Online decoding samples via a monotone Gaussian copula over 64 Poseidon2 antithetic streams with zero proof overhead, sustaining 99.6%--99.9% of native serving speed. At dispute time, one width-4 Poseidon2 call per context window squeezes 32 bytes and forms 32 antithetic twins in zero multiplicative gates, pinning a Huber-capped order statistic that stops grinding (0.0% inflation) and spoofing (0.0%), cuts oracle scrubbing via committed threshold dither, and proves attribution or exoneration in 0.25 s on GPU in pure 128-byte Groth16 (0.13 s with lookup, 1.82 ms verification). Across nine open-weight models (0.49B--32.8B), ZK-BIND reaches 94.4%--100.0% detection at 0.01% false positives above capacity, and a merged Frontier-DPO checkpoint lifts 32.8B detection from 30.0% to 89.7% at 95.0% GSM8K.

---


### 6. [Instruction Competition: Behavior-Guided Attention Signals for Hierarchy-Aware Prompt-Injection Detection](https://arxiv.org/abs/2612.29076)

**<font color=#1a73e8>作者：</font>** Wenxuan Li, Shuo Zhang, Jialei Fan 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language model assistants increasingly process system instructions alongside lower-trust requests and data. When instructions conflict, wording alone is unreliable: the same request can be authorized, quoted as data, or actively redirecting the task. The final response shows which behavior won but not whether the losing instruction was discarded. A small perturbation in decoding offered a clue: the response switched from the system-specified task to a lower-priority request, exposing both as behaviorally available. We call this phenomenon Instruction Competition and use controlled competitions to rank each model's attention routes by how well they preserve behavioral shifts. Routes selected from the frozen ranking are used downstream to assess two factors: whether a candidate can act and whether following it would conflict with the system contract. Combining these factors enables hierarchy-aware prompt-injection detection. Our factorized detector distinguishes actionable conflicts from benign inputs with 0.983 balanced accuracy and no false positives on the test set. Behavior-guided signals also yield 0.946-0.978 balanced accuracy in standard prompt-injection detection across nine backbones. System-clause grounding, semantic-witness localization, and targeted intervention show that the signal points to and can influence the relation controlling the response. Instruction Competition thus reframes prompt-injection detection as reading how models resolve competing authority.

---


> [!TIP]
> - [返回当日日报目录](../index.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
