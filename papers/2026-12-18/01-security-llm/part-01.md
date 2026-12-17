# 🔐 大模型安全相关研究 | 2026年12月18日

> 本类共 **4** 篇论文

> 仅聚焦 LLM / MLLM / Agent 自身的攻击、防御、安全、隐私与对齐问题。

> [!TIP]
> - [返回当日日报目录](../index.md)

---

### 1. [Who Holds the Guardrails? Measuring Safety-Control Provenance in Publicly Exposed Generative AI](https://arxiv.org/abs/2612.25447)

**<font color=#1a73e8>作者：</font>** Constantinos Patsakis, Genny Dimitrakopoulou  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Most child-safety evaluations focus on provider-managed AI services. We instead study publicly reachable, unauthenticated self-hosted deployments, where model weights, system instructions, moderation, and administrative control may have different provenance. From search-index data, we identify 1,305 endpoints across 5,868 service fingerprints without submitting prompts or invoking models. For 11,506 endpoints with visible inventories, we attribute system instructions to the publisher, operator, or a third party. 55.9\% have none, 25.9\% retain the publisher default, only 6.8\% are operator-authored, and 11.5\% contain instructions from two injection campaigns that exploit unauthenticated model-creation interfaces. We further identify 1,590 deployments of refusal-removed weights and show that the model image-generation stack ships no active safety component by default. Our results show that child-safety-relevant controls belong to deployments and may have different provenance from the upstream model.

---


### 2. [Dual-Null LoRA: Decoupling Fine-Tuning Updates from Safety Alignment](https://arxiv.org/abs/2612.25563)

**<font color=#1a73e8>作者：</font>** Markus Hisch, Yi Ren, Yarin Gal 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> The safety alignment of large language models, typically established as part of post-training pipelines, is known to degrade under subsequent fine-tuning. This phenomenon occurs not only when fine-tuning on harmful examples but also when using harmless, domain-specific utility data. We use recent developments in the theory of deep learning training dynamics to understand this phenomenon and derive a mitigation for the special case of LoRA fine-tuning. In a first-order approximation of fine-tuning dynamics, gradient steps on potentially harmful training examples change the probability of obtaining an aligned response to any other prompt. This change is mediated by the empirical neural tangent kernel (eNTK), which couples each training example to each observed prompt. We introduce dual-null LoRA, a standard LoRA adapter built to eliminate this coupling: Our adapter is initialized in approximate null spaces of both model activations and gradients, and every update during training is projected back into these null spaces. Evaluated on two base models and three fine-tuning datasets (SST-2, AG News, GSM8K), dual-null LoRA effectively keeps harmfulness (HS) and attack-success (ASR) at the levels of the pre-fine-tuning baselines without negatively impacting task learning or general capability, even at 20% harmful training examples.

---


### 3. [SafeServe: Securing LLM Agents via Introspective Serving](https://arxiv.org/abs/2612.25579)

**<font color=#1a73e8>作者：</font>** Yibo Zhao, Yunze Zhao, Nengneng Yu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> LLM agents execute privileged actions over untrusted external inputs, where text-only guardrails struggle to stop attacks such as indirect prompt injection reliably and efficiently. Inside the model, however, activations already carry signs of suspicious instructions and early resistance before long contexts and multi-turn reasoning override that resistance and reframe an injection into a routine action. Exposing these internal signals online is difficult because modern engines rely on static CUDA graphs and fused attention kernels that discard intermediate states as tokens are emitted. We present SafeServe, an introspective serving runtime that exposes hidden states and page-level attention as first-class signals and lets operators program guardrails through signals, user-defined functions, and actions. SafeServe runs role-scoped probes inside static CUDA graphs, captures page-level attention inside fused dense and sparse kernels with bitwise-identical outputs, and caches both alongside KV prefix blocks across turns.
On these primitives, we build an indirect prompt injection firewall. It flags suspicious tool inputs at prefill, links each pending action back to earlier flagged pages through decode-time attention, filters out model refusals with a decode probe, has the same model re-verify those pages in isolation, and replays from the longest clean prefix on rejection. We implement SafeServe on vLLM and BigRabbit, a sparse-attention serving engine, and evaluate it on 27B and 125B reasoning models. SafeServe reduces Agent Security Bench attack success rate from 82.5% and 43.1% undefended (and 15.0% to 18.1% under full-history judging) to 6.3% and 5.0%, holds false blocks on authorized tasks within 1.4%, keeps sequential benign latency within 1.05x, reuses 86% of KV blocks for 3.7x faster recovery at 32K context, and retains 94% to 98% of peak throughput under load.

---


### 4. [Conformal Prediction Under Calibration Data Leakage in Language Models](https://arxiv.org/abs/2612.27189)

**<font color=#1a73e8>作者：</font>** Renjitha Kulavil, Hari Prasad  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Conformal prediction is increasingly used to quantify uncertainty in language models. Its reliability, however, can be compromised when examples used for calibration have already been encountered during fine-tuning. The extent to which such exposure affects prediction coverage remains poorly understood. We investigate this problem through controlled experiments across 48 fine-tuned checkpoints spanning eight model-benchmark settings. By varying the calibration pool while holding the trained model and test questions fixed, we isolate the effect of calibration exposure on empirical coverage. Across three MMLU splits with Qwen2.5-1.5B, two epochs of answer-letter supervision reduce coverage from 90.0% with reserved calibration examples to 59.1% with exposed examples at a nominal 90% target. Mean prediction set size decreases from 2.28 to 0.98 options, with 8.2% of prediction sets empty under exposed calibration. Even when only half of the calibration examples are exposed, coverage averages 81.1%. The magnitude of coverage degradation varies across models, supervision strategies, nonconformity scores, and random seeds. In a retrospective comparison, a cumulative score improves exposed coverage to 85.3% on the reference task while increasing mean prediction set size to 2.54. We further examine which examples lose coverage, why text-based membership scores can fail to detect these effects, and whether pre-exposure checkpoints can help estimate replacement calibration thresholds. An observational analysis of DBpedia-14 illustrates the difficulty of attributing undercoverage to historical training exposure. Our findings highlight the importance of calibration data provenance for reliable uncertainty quantification in language models, while leaving the prevalence and magnitude of incidental exposure unresolved.

---


> [!TIP]
> - [返回当日日报目录](../index.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
