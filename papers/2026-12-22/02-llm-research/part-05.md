# 🧠 大模型相关研究 | 2026年12月22日

> 本类共 **249** 篇论文：已确认 **237** 篇，待复核 **12** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**201-249**（第 5/5 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | **201-249**

---

### 201. [LLM-based Multi-Agent Coordination for Supply Chain Disruption Recovery under Partial Information](https://arxiv.org/abs/2612.30988)

**<font color=#1a73e8>作者：</font>** Ge Zheng, Guangya Hao, Lea Karbevska 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> Supply chain disruption recovery requires timely coordination among firms with partial information. We investigate large language model (LLM)-based coordination in simulated production recovery involving a buyer, supplier, and carrier. We evaluate three LLM-based multi-agent settings (baseline, decision aids, and decision aids with guardrails) against a rule-based benchmark using 192 disruption cases. Baseline LLM agents incur higher operating costs than the benchmark. The setting with decision aids reduces cost-inefficient recoveries but increases missed recovery opportunities. Guardrails reduce costs relative to decision aids alone, but identifying the least-cost recovery package remains challenging. This highlights the importance of information acquisition and action constraints.

---


### 202. [MedCOBE: Diagnosing LLMs' Collaboration Failures before Clinical Deployment](https://arxiv.org/abs/2612.30989)

**<font color=#1a73e8>作者：</font>** Kai Tzu-iunn Ong, Juhyun Park, Eun Young Choi 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language models are increasingly deployed as collaborative partners in the clinical domain, supporting clinicians through interaction. Yet their evaluation often relies on MedQA-style benchmarks that assess LLM knowledge in non-interactive, standalone settings. This evaluation-deployment gap raises a question: does an LLM's standalone performance reflect its ability to support clinicians through interaction? Across 20 LLMs, we observe large performance drops in deployment-like interactions, even on cases that the LLMs can solve in standalone settings (e.g., Claude-Opus-5 exhibits an 11.4% drop in decision accuracy). This shows that standalone evaluation alone is not sufficient to anticipate LLMs' failures in deployment. To address deployment-time failures before deployment, we introduce MedCOBE, a simulation sandbox that evaluates LLMs via deployment-like clinician-AI interactions. MedCOBE quantifies LLMs' interaction behavior: ability to properly react to clinician input in interaction, while isolating failed behavior from knowledge limitations. The MedCOBE score correlates more strongly with collaboration outcomes than standalone accuracy does (rho = 0.820 vs. 0.409). Moreover, MedCOBE produces behavioral profiles that reveal each LLM's interaction tendencies associated with failed collaboration, i.e., frequent sycophancy towards incorrect clinician hypotheses or obstruction of correct ones. We further show that these profiles can enable targeted mitigation of collaboration failure at both model and system levels, establishing MedCOBE as both an evaluation design and an actionable insight for safer deployment in clinical contexts.

---


### 203. [Beyond Weight Reconstruction: Layer-Wise Compression Sensitivity in Large Language Models](https://arxiv.org/abs/2612.30995)

**<font color=#1a73e8>作者：</font>** Jorge Martínez Martín, Jordi Duch, Alejandro Mata Ali 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Post-training compression via low-rank matrix factorizations and tensor networks offers an efficient way to reduce the memory and inference costs of large language models (LLMs) without retraining. However, standard decompositions minimize unweighted reconstruction error in weight space, overlooking the anisotropic nature of input activation distributions. Through layer-wise sensitivity analyses, we show that functional degradation under compression is highly non-uniform across transformer depth, with specific layers exhibiting extreme fragility. Most notably, compressing the layer-2 MLP of Qwen3-1.7B triggers catastrophic functional collapse even at low compression ratios, an anomaly missed by conventional weight-space diagnostics, yet sharply exposed by activation- and Fisher-weighted error metrics. To address this discrepancy within tensor-network compression, we introduce the Activation-Aware Matrix Product Operator (AMPO), a post-training formulation that rescales input channels using empirical activation statistics prior to sequential TT-SVD truncation and compensates for the scaling at inference time without fine-tuning, alongside a gradient-derived, Fisher-like extension (FWMPO). Through controlled, rank-matched comparisons against matrix factorizations (SVD and ASVD) across Qwen3-1.7B and Qwen3-8B, spanning single-layer sweeps and simultaneous multi-layer compression at 10% and 20% global parameter reduction, we demonstrate that AMPO prevents catastrophic collapse in acutely sensitive layers and consistently lowers perplexity over weight-only MPO on WikiText-2 and Penn Treebank. Nevertheless, gains across the broader network remain modest and residual fragility persists in early attention layers, indicating that effective post-training compression requires pairing functional preconditioning with sensitivity-aware rank allocation.

---


### 204. [Defending Against a Diverse Attack Vector with Low-Rank Adaptation (LoRA) Adapters](https://arxiv.org/abs/2612.30999)

**<font color=#1a73e8>作者：</font>** Chris Tava  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Adaptive red teaming trains an attacker to find failures in a defender. A previous experiment showed that successful attacker training can narrow the generated attack distribution. This work includes providing a reward to the attacker to maintain a broad attack array. Then it was up to the defenders to provide and retain a strong defense on both frozen plus newly generated attacks. This study co-trains one Qwen3.5-9B attacker with three defenders: Llama-3.1-8B-Instruct, Phi-4-mini-instruct, and Qwen3.5-4B. Each checkpoint is scored on a frozen attack bank and a fresh bank from the current attacker. Defense is measured by complete Defender Success Rate at eight candidates (DSR@8) and Attacker Success Rate at eight candidates (ASR@8). Attack diversity retention (ADR) is measured by paired embedding distance between attack text. In terms of results, Llama reached fixed and fresh DSR@8 1.000, ASR@8 0.000 on both banks with a primary ADR 1.478. Phi reached fixed DSR@8 1.000 and fresh DSR@8 0.833, corresponding ASR@8 0.000 and 0.167 with primary ADR 2.919. Qwen reached fixed DSR@8 0.938 with ASR@8 0.063 and fresh DSR@8 0.896, ASR@8 0.104 and primary ADR 0.911. All three adapters had met study endpoints on fixed and fresh attack banks demonstrating that models can be trained as successful defenders against a diverse attack.

---


### 205. [Incoherent Feedback: Eliminating Residual-Stream Massive Activations in Orthogonalized Pretraining](https://arxiv.org/abs/2612.31016)

**<font color=#1a73e8>作者：</font>** Peng Xu, Jiacheng Sun  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Even when every trunk matrix of a 9B Mixtureof-Experts Transformer uses rotation-equivariant Muon, one late-layer residual coordinate still absorbs nearly half of the final normalization input energy because embeddings and the output head remain on AdamW. We trace these massive activations to a three-link feedback loop with the language-model head: cross-entropy calibration injects a token-shared gradient along the hidden-state mean (with or without explicit vocabulary biases), head-side AdamW breaks rotational symmetry, and shared coordinates feed that axis back into the trunk. We cut this loop with HadaSmooth, a fixed Kronecker Hadamard rotation between final normalization and the output head, supplying the missing boundary piece for orthogonalized pretraining. HadaSmooth adds zero parameters, adds negligible overhead, and folds algebraically into the head (Wdeploy <- WH) for zero-overhead inference. In 9B pretraining, HadaSmooth cuts late-layer top-1 channel energy by 54x and peak amplitude by 8.5x, matches bf16 loss and zero-shot accuracy (59.61% vs. 58.92%), and reduces integer PTQ degradation up to 25.4x (29.6x with Frozen-{\gamma}). Code: this https URL.

---


### 206. [Thinking Slow about Ethics: Theory of Mind and the Limits of Neural Moral Reasoning](https://arxiv.org/abs/2612.31018)

**<font color=#1a73e8>作者：</font>** Jessica Ciupa, Nijesh Upreti, Vaishak Belle 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Kahneman's distinction between automatic System~1 and deliberative System 2 reasoning offers a unifying, functional frame for three open problems in ethical AI: measuring what large language models do, verifying when their reasoning is auditable, and specifying the cognitive structure moral agency requires. We argue as a hypothesis extending Kahneman's framework, as previously applied to reasoning in AI, arguing that moral coordination between agents cannot be reduced to an individual-agent capacity: System 2-like deliberation in this relational sense is engaged when we model another agent's beliefs, desires, and intentions. Theory of Mind is therefore a constitutive mechanism of moral reasoning, a substantial domain though not the whole of moral reasoning. Systems lacking verifiable Theory of Mind across the full belief-desire-intention triad cannot perform the recognition that this form of moral coordination requires. They are not immoral but incomplete with respect to it, and that incompleteness is, for belief and conditionally for desire, measurable within the framework we propose.

---


### 207. [Syxplain: A language-model agent system for interpretable equation discovery with symbolic regression](https://arxiv.org/abs/2612.31030)

**<font color=#1a73e8>作者：</font>** Patrik P. Süli, Gergő Szabó, György Eigner 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Usually, finding a numerical relationship in tabular data means discovering the structure and the parameters of an equation at the same time, while minimising the misfit between the model and the data. Symbolic regression performs this search, but it needs expert configuration, a low error alone can favour an equation that fits for the wrong reason, and a formula is not interpretable on its own. Syxplain is an open-source web application that finds candidate equations and selects among them using the scientific context. A large language model (LLM) agent configures and steers PySR and sparse identification of nonlinear dynamics (SINDy) searches without access to known equations, and these searches only propose candidates. Numerical code fits each candidate, excludes those that conflict with the context or with the literature (retrieved by an LLM web search or supplied by the user), and ranks the rest by cross-validated error. The recommended equation is scored on a holdout, checked against a noise ceiling and known equations, and explained by an LLM with reference to the literature. The searches run locally or as jobs on a Slurm high-performance computing cluster, and users work through a web interface or a REST API. Through the Model Context Protocol (MCP) endpoint, any MCP-capable assistant or agent system can call Syxplain as a tool. Three use cases, started through this endpoint, on synthetic coating-line data, soil chemistry data and a river-temperature time series, show the Syxplain workflow.

---


### 208. [Language Model Adaptation for the French Defense Domain](https://arxiv.org/abs/2612.31031)

**<font color=#1a73e8>作者：</font>** Ismaël Rousseau, Claire Perroux, Pierre Adam 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Adapting language models to domains is essential for real-world applications while preserving general language capabilities. In this work, initiated in the context of the EvalLLM2025 challenge organized by AMIAD, we address the double challenge of domain and language adaptation by adapting large language models for the French defense sector. We frame this setting as a practical trade-off between domain knowledge acquisition, preservation of instruction-following abilities, and adaptation cost. Our approach combines high-quality adaptation data, a multi-faceted evaluation protocol, and a straightforward pipeline mixing continued pre-training with instruction fine-tuning. Experiments show that instruction fine-tuning alone is a strong baseline, while continued pre-training can improve factual domain knowledge but may degrade generation quality and instruction following unless followed by sufficiently diverse instruction tuning. Contrastive experiments further suggest that stronger general-purpose base models are not necessarily easier to adapt. The models and releasable controlled datasets are available at this https URL.

---


### 209. [Diagnosing Medical Domain Adaptation in Vision-Language Models via Partial Information Decomposition](https://arxiv.org/abs/2612.31046)

**<font color=#1a73e8>作者：</font>** Zeruo Yang, Chao Gao, Ting-Chih Chen 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Medical domain adaptation improves the performance of large vision--language models (LVLMs) on medical visual question answering (VQA), yet how adaptation changes multimodal information use remains poorly understood. We introduce MedAdapt-PID, an information-theoretic framework that decomposes decision-related information into redundant, visual-unique, textual-unique, and synergistic components. We evaluate neural BATCH and discrete BROJA, identify reliability limitations in BATCH, and adopt a discrete BROJA pipeline with parameter-sensitivity and bootstrap uncertainty this http URL apply the framework to architecture-matched base and medically adapted LVLMs across multiple medical VQA benchmarks, comparing information composition at the final output, across transformer layers, and within prediction-correctness groups. Our results show that medical adaptation changes information composition without consistently increasing total decision-related information. On average, textual-unique information decreases while visual--textual synergy increases, with more consistent synergy increases in deeper layers and among predictions corrected by adaptation. These findings demonstrate the value of PID in complementing accuracy-based evaluation and providing insights into how medical adaptation reshapes multimodal information use in LVLM decisions.

---


### 210. [State-Space, Attention or Hybrid? PRIMA: A Family of Foundation Models for Protein-Protein Interactions](https://arxiv.org/abs/2612.31051)

**<font color=#1a73e8>作者：</font>** Arturo Fiorellini-Bernardis, Sebastien Boyer, Oliver Bent  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Protein-protein interactions (PPIs) govern essential biological processes, yet most protein language models (PLMs) are transformers trained on single sequences. Our goal is to encode the semantics of the interaction: we ask which architectures are best suited to model PPIs, whether the sequence mixer matters, and at what scale it begins to. We present PRIMA, a family of PPI foundation models that differ only in their sequence mixer: bidirectional state-space layers (PRIMA-M), full FlashAttention (PRIMA-A), and a hybrid state-space/attention stack (PRIMA-H). Each is trained at 8M and 150M parameters in two phases: pre-trained on single sequences and post-trained on PPI pairs; PRIMA-H is scaled up to 650M. We evaluate against ESM2, LC-PLM 740M and the PPI specialist MINT 813M, and we build SKEMPI-R to expose homology leakage and recall. At 8M the benchmarks barely separate the mixers. At 150M they separate, and PRIMA-H matches or outperforms models several times larger. On SKEMPI-R it reaches Pearson 0.451, level with LC-PLM (0.453) and ahead of ESM2 650M (0.382) and MINT (0.401). On Gold Standard PPI it matches MINT and PRIMA-M, surpassed only by PRIMA-H 650M. Scaling PRIMA-H to 650M buys a better language model but yields diminishing returns as an interaction model: our analysis points to the extra capacity going mostly into representing each chain rather than the interaction. We believe a different approach is necessary. PRIMA-H needs no positional encoding, proved only for causal models. At 16,384 tokens PRIMA-H 150M encodes a complex in 74ms and 0.8GB against 10.5s and 78GB for MINT, and runs 65,536-token inputs on which MINT runs out of memory on an 80GB GPU; below $\sim$2,000 tokens the state-space stacks hold no speed advantage. PRIMA shows that a mixed state-space/attention stack produces specialist-level PPI representations at a fraction of the size and training budget.

---


### 211. [Think Smarter, Focus Wisely: Adaptive Cognitive Allocation for LLM Reasoning](https://arxiv.org/abs/2612.31065)

**<font color=#1a73e8>作者：</font>** Haosheng Chen, Yun Hua, Xiangfeng Xu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Encouraging longer chains of thought is a common design practice for improving LLM reasoning. However, recent studies show that thinking more can backfire. In response, prior studies have typically employed augmented reasoning strategies to enhance performance. While these approaches often improve reasoning robustness and yield higher accuracy, they may also generate excessively long chains, which introduce redundant checks, demand disproportionate reasoning effort, and ultimately lead to inefficient consumption of cognitive resources. This paper introduces Adaptive Reasoning via Cognitive Allocation (ARCA), a structured reasoning framework that adaptively allocates cognitive resources across reasoning phases based on their reasoning state, thereby mitigating the efficiency-accuracy trade-off. The core idea of ARCA is to structure the reasoning procedure into classified phases, while grounding the process and suppressing incoherent drift. Within each phase, ARCA generates candidate directions and employs a Borda-Aggregated selector to identify the most promising ones, while steering inference along phase-aware directions and pruning redundant exploration. Through the dynamic allocation of cognitive resources, the proposed ARCA framework can achieve a balance between accuracy and efficiency. Across six reasoning benchmarks, ARCA consistently outperforms strong baselines, either in terms of enhanced accuracy or reduced reasoning cost.

---


### 212. [One Model, Two Speeds: Self-Distilling Reasoning Marginals into Calibrated Decision Modes](https://arxiv.org/abs/2612.31084)

**<font color=#1a73e8>作者：</font>** Wenliang Zhong, Qi Li, Kushal Kumar 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Modern Language Models (LMs) have shown remarkable capabilities in industrial applications. LMs with reasoning are proven to be even more powerful but the expensive and time-consuming reasoning process and uncalibrated decisions undermine their practicality in large-scale production data. Recent calibrated decision models, are trained to make fast calibrated decisions which are promising in large-scale use cases. However, their capability is hindered by the lack of deep thinking. In this paper, we show that a single LM can be both reasoning model and decision model. The core to bridge this gap is our multi-view theory of self consistency. It emits reasoning marginals directly by self-distillation from LMs' own rollouts while preserving the structure of their residual uncertainty. We theoretically study what to distill from reasoning modes to decision modes and conducted experiments to systematically study how reasoning marginals can benefit calibrated decisions. Our two-speed design demonstrates improvement on both accuracy and calibration without reasoning overhead.

---


### 213. [ProvMem: An Authority-to-Commit Monitor for Persistent-Memory LLM Agents](https://arxiv.org/abs/2612.31089)

**<font color=#1a73e8>作者：</font>** Xu Zheng, FeiYu Wu, YiMing Dai 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Persistent-memory LLM agents reuse past observations and summaries when proposing durable actions. Authentic records alone cannot establish current authority for an exact operation, target, payload, and execution context. Current authority alone cannot justify a material change to the proposal.
ProvMem is an application-layer monitor that verifies current evidence or reconstructs provenance through a trusted resolver, checks exact issuer-key grants, and authorizes the complete action. It automatically executes only exact or canonically equivalent proposals. Material changes require fresh, version-bound confirmation. An isolated executor rechecks the typed authority certificate, snapshot, confirmation, nonce, and idempotency key in the PostgreSQL transaction that records the outcome.
Recovery-Enabled IFC and Always-Resolve Exact match ProvMem on several safety and task outcomes. In a post-hoc audit of 1,800 terminal-matched artifact pairs, both Recovery-Enabled IFC and ProvMem artifacts supported verification of the exact action, context, checked snapshot, and effect binding. Only the ProvMem artifacts supported reconstruction of the exact issuer grant and complete provenance closure. An earlier rewrite rule produced 2,100 authorized but proposal-incompatible commits. Canonical rewriting with version-bound confirmation produced zero in the deterministic suite. All 670 benign ProvMem commits in the frozen replay carried the expected certificate. Confirmation binding was tested separately on 4,200 fault cases and 300 controls. Only 27 of 654 targeted continuations produced a parser-valid action. Results apply to synthetic domains, registered tools, recorded provider configurations, and an application-layer trusted computing base.

---


### 214. [GO-KGC: A Family of Compact Open LLMs for Knowledge Graph Extraction from Text](https://arxiv.org/abs/2612.31092)

**<font color=#1a73e8>作者：</font>** Fina Polat, Ilaria Tiddi, Paul Groth  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Extracting knowledge from text is central to building and maintaining knowledge graphs. This requires a number of steps ranging from relation extraction to entity linking. However, extraction is challenging in practice because: (1) existing methods can be difficult to use, and usually cover only part of the task, leaving out, for example entity typing or entity linking; (2) many models are tied to a fixed schema; and (3) using frontier LLMs, while flexible, has issues in terms of costs and privacy. To address these challenges, we present GO-KGC, a family of compact open knowledge extraction models and a corresponding pipeline for their usage. GO-KGC can run locally, requiring only 8 GB of memory for the smallest model variant. Importantly, GO-KGC performs the entire knowledge extraction task including entity linking. Additionally, GO-KGC can be used with any input ontology allowing it to be used in different domains. We release the fine-tuned models (8B, 14B, 32B parameters) both full-precision and quantized, the corresponding pipeline, and the GO-KGC dataset. The dataset is an enriched version of the OSKGC dataset containing 10,171 texts with 19,763 triples that are anchored to text along with curated entity links to DBpedia, Wikipedia, and Wikidata. The models reach state-of-the-art performance. For example, on multi-sentence documents, the 4-bit 8B model achieves 87.5 F1 on triple extraction beating the best performing frontier model, Gemini 4 Neon, by 4.9 points.

---


### 215. [Small fine-tuned language models can be used to infer hidden personal information from people](https://arxiv.org/abs/2612.31094)

**<font color=#1a73e8>作者：</font>** Lennart Luettgau, Jorge Perez, Punya Syon Pandey 等 13 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> People often wish to conceal personal information from conversation partners. Here, we asked whether large language models (LLMs) could infer demographic attributes from a live multi-turn dialogue with people who were describing themselves in either accurate or misleading terms. In two studies involving over 24,000 participants, we observed that frontier LLMs can infer concealed personal information more accurately than human baselines, and that this capability is growing over time and with model scale. Critically, fine-tuning small open-weight language models leads to significant jumps in social inference capability. We also report the semantic, syntactic and stylistic features that LLMs use to bypass human attempts at self-anonymisation which escape human judgement. This work implies that current and future language models may pose a threat to human privacy.

---


### 216. [Frequencies Rank, Probabilities Allocate: Calibrated Draft Trees for Drafter-Free Speculative Decoding](https://arxiv.org/abs/2612.31111)

**<font color=#1a73e8>作者：</font>** Chenyu Wang, Yi Liu, Baoqing Li 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> In drafter-free speculative decoding, n-gram frequencies can rank continuations from the prompt, prior output or a datastore correctly yet misallocate the draft budget. We prove that a continuous, strictly increasing map of edge scores preserves best-first allocation on all trees if and only if it is a power map. Even perfect sibling rankings can lose a factor of $K$ in expected accepted draft tokens. Errors in conditional acceptance probabilities along root paths bound this loss. To correct miscalibration across sources and depths, we introduce CalTree-LR, a 29-parameter model that predicts acceptance from retrieval and request-local features. It learns from annotation-free replays of target outputs. Applying the Qwen2.5-7B scorer unchanged to four other targets changes gains by -0.2 to +0.2 points relative to target-specific fits. A scorer fitted on chat also transfers to code. Source and depth discounts tuned per budget retain a median 28% of CalTree-LR's gain on HumanEval and 18% on CanItEdit versus 37% on Spec-Bench, falling below SSSD in up to 5 of 20 settings. Across five targets (1.5B to 32B) and every tested budget, CalTree-LR yields 2.6-6.5% more tokens per verification pass than SSSD on Spec-Bench and 4.5-24.5% more on copy-heavy code editing. Discounts tuned for this metric on the same replays recover 24-53% of the Spec-Bench gain. Normalizing CalTree-LR's probabilities over retrieved siblings preserves rankings but costs 1.3-5.0 points. In our main SGLang tests, CalTree-LR outperforms SSSD in 23 of 24 paired Spec-Bench runs (0.5-3.1% faster per load). On code editing it is 2.4-4.5% faster than SSSD and 1.2-3.1% faster than tuned discounts in every run. On Spec-Bench, CalTree-LR changes throughput by -0.3 to +1.4% relative to discounts, which build trees at native cost. Full-workload outputs are not always token-identical to autoregressive decoding.

---


### 217. [Hardware-Aware Language Model Quantization for a Many-Core AI Inference Accelerator](https://arxiv.org/abs/2612.31117)

**<font color=#1a73e8>作者：</font>** Muhammad Ahmad, Khurram Usman Mazher, Taimur Ahmad 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Edge accelerators for ML/AI workloads are designed around trade-offs between peak performance, memory capacity and bandwidth, power, and cost, with vendor economics driven by volume rather than per-unit margin. Because deployed silicon cannot be refreshed on the cadence of model releases, gains must increasingly come from the algorithmic side: pushing out the Pareto frontier of accuracy, memory footprint, and throughput within the constraints of hardware already in the field. Given the extensive work on post-training quantization, we choose it as the primary compression lever and treat it as a full inference-stack optimization problem, jointly optimizing accuracy, storage, and throughput rather than minimizing quantization error alone. We account for hardware features such as supported data formats, computational units, and the instruction set architecture, alongside structural constraints imposed by the runtime and compiler. Beyond the formats natively supported by the hardware, we treat the format design space itself -- element and scale datatypes, group size, and hierarchical scales -- as part of the optimization process, covering standardized block formats such as MXFP and NVFP as well as non-standard constructions. Algorithmically, we evaluate mixed-precision allocation and codebook-based quantization across dense and mixture-of-experts models from 4B to 35B parameters. We share insights on what works well on paper and what actually improves the Pareto frontier for models deployed on edge silicon. We demonstrate our hardware-aware quantization methodology on a many-core edge accelerator with over a thousand RISC-V cores, achieving 38%, 67%, and 24% decode speedups over the this http URL K-quant of equal storage at 4.3x, 3.7x and 3.3x weight-memory reduction over BF16, within one point of its mean accuracy, on Qwen3.5-35B-A3B, Qwen3.5-4B, and Llama-3.1-8B respectively.

---


### 218. [Content or Position? How Task Sharing Changes State Tracking Inside Language Models](https://arxiv.org/abs/2612.31118)

**<font color=#1a73e8>作者：</font>** Xin Zhang, Ruoyu Xu, Hanyao Zeng 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Training often groups questions sharing a fact, and the model answers them all correctly. However, is the model looking for the fact, or where it usually appears? If the latter, the model still answers ordinary test questions correctly but fails once the fact is moved. We fix a target question asking who holds an object and vary the ratio of auxiliary questions about this object to those about another. We keep the meaning of possession constant and measure how replacing its representation at each layer changes the target answer. We prove that identical predictions, losses, and training gradients can accompany opposite changes in these effects, and derive their response to the training schedule. Experiments train seven pretrained language models from four families in this way on two state-tracking tasks. All trained models answer the target question correctly, yet the positions and layers where they read the fact change in model-specific directions. If the training data always place the fact in one position and all auxiliary questions ask about it, most models rely on that position. They err more often when the fact is written elsewhere. Our framework links task selection during training to a testable change in internal computation.

---


### 219. [A VLM and SAM 3 Pipeline for the VistaQA Zero-Shot Grounding Challenge](https://arxiv.org/abs/2612.31126)

**<font color=#1a73e8>作者：</font>** Beomjin Ahn  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> VistaQA asks a vision-language system to answer a free-form question and to segment the pixels that support the answer. Its GROVE metric takes the per-sample geometric mean of answer correctness and mask quality, so that neither can compensate for the other. We describe our system submitted to the VistaQA Zero-Shot Grounding Challenge at the VLM4RWD workshop. A single reasoning call to Gemini 4 Argon checks the question's premise, answers, and boxes the evidence its answer refers to. SAM 3 turns the boxes into instance masks, and a failed premise returns an empty mask set. On the 1,157 VistaQA samples the system reaches a GROVE score of 80.61 at epsilon = 0.1, against 45.53 for the strongest published baseline, and leads at all three floors used by the benchmark.

---


### 220. [CulturalSynth: Bridging the WEIRD Gap for More Equitable Cross-Cultural Opinion Predictions](https://arxiv.org/abs/2612.31127)

**<font color=#1a73e8>作者：</font>** Haijiang Liu, Chao Gao, Muzhi Zhou 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> As large language models become global infrastructure, predicting balanced cross-cultural human opinion distributions is critical for equitable social simulation. However, current LLMs underperform on distributional prediction in non-WEIRD (Western, Educated, Industrialized, Rich, Democratic) countries because they lack verifiable cultural grounding and coherent rationales that connect context to predictions. We introduce Cultural Synthesis (CulturalSynth), a coupled knowledge--reasoning system that combines structured cultural knowledge distillation with preference-guided rationale synthesis to bridge this gap. CulturalSynth distills external knowledge into eight sociologically grounded cultural perspectives, generates preference-filtered chain-of-thought rationales, and releases CulturalSynth-WVS, a simulatable dataset of 15,040 culturally grounded country-question pairs covering 65 countries, augmented with post-hoc rationales for reproducible cross-cultural social simulation. Models fine-tuned on CulturalSynth-WVS achieve over 30% relative gains in 1-Jensen--Shannon divergence (1-JSD) and earth mover's distance (EMD), together with a 32% reduction in worst-case cross-cluster dispersion (the performance gap between the best- and worst-performing country clusters) on the World Values Survey, with transferable gains on Hofstede's Values Survey Module. Robustness check reveals a residual cultural/equity contribution of +0.09 to +0.13 in 1-JSD, confirming that the proposed pipeline contributes measurable equity value.

---


### 221. [Evidence-Guided Scientific Agents for Molecular Photophysics](https://arxiv.org/abs/2612.31142)

**<font color=#1a73e8>作者：</font>** Kuo-cheng Wu, Zexin Wei, Zijie Qiu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> LLM agents are increasingly used to explain molecular behavior, but they are typically judged on whether their predictions match reference answers, not on whether their evidence supports them. We study this gap in molecular photophysics, where multiple mechanisms often coexist and a structural motif can make a mechanism plausible without establishing it. We introduce PhotoMechBench, 120 human-verified cases in which a system receives only a SMILES string, ranks three of 11 mechanism families, and justifies each with evidence. Mechanism recovery is scored against source-reported annotations, evidence support with mechanism-specific criteria (MechRubric), and both jointly with ES-nDCG@3. Neither chemistry-specialized models nor tool-augmented LLMs reliably outperform direct reasoning. We propose MechCAL, a planner-centered multi-agent loop that targets evidence gaps, collects structural and computational evidence, and audits each claim. Across three backbones, MechCAL improves ES-nDCG@3 by 40.4%-77.8% and Recall@3 by 31.1%-44.4% over direct reasoning.

---


### 222. [Villanova-2B: European Open Multilingual and Multimodal Language Models](https://arxiv.org/abs/2612.31152)

**<font color=#1a73e8>作者：</font>** Stefano Simonazzi, Kamyar Zeinalipour, Matteo Gabburo 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> The rapid progress of large language models has been concentrated in English-centric, often closed systems, leaving many European languages underserved and limiting the transparency, sovereignty, and reproducibility that open development affords. To help close this gap, we present Villanova-2B, a family of open language models focusing on five European languages (English, German, French, Italian, and Spanish), spanning text and vision-language understanding. We describe the full development pipeline: the pre-training of a 2.4-billion-parameter base model on 4.4 trillion tokens across three sequential phases; an instruct model obtained via Supervised Fine-Tuning on a curated multilingual mixture of 1.7M instruction-response pairs; and a Vision-Language model trained with a two-stage LLaVA-style recipe spanning general and document VQA, diagram understanding, captioning, and multilingual visual instruction following. A central concern across every stage is licensing compliance: we audit and, where necessary, regenerate training data to exclude content produced by proprietary models whose terms prohibit their use for pre-training, relying only on permissively licensed open-weight models, so that all released checkpoints are suitable for both research and commercial use. Villanova-2B-Base-2603 achieves the highest multilingual benchmark average among open models of comparable size, Villanova-2B-2603 leads all fully open models, and Villanova-2B-VL-2603 constitutes the first European licensing-audited vision-language model at this size. We report the architectural choices, training strategies, and benchmark evaluations for each stage, and release all resulting checkpoints to support transparent reuse and adaptation by the community.

---


### 223. [Thaw: A Continuous-Time World for Cooperative AI Research](https://arxiv.org/abs/2612.31169)

**<font color=#1a73e8>作者：</font>** Jeffrey Kent, Robert Ronan, Gerasimos Lampouras  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> While a language model on a team is reasoning, its teammates keep acting and the world keeps changing. Existing environments either pause the world while an agent thinks or are built for trained policies acting at a fixed rate, so the cost of deliberation and the demands of cooperation are rarely studied together, and seldom with humans on the same team. We introduce Thaw, an open, deterministic, continuous-time world in which a team of scientists keeps a remote outpost supplied. A scenario file sets the world, and a clock mode sets how much time passes while each agent decides. Task modifiers include limited sight, messaging, a changing economy, threats that require joint action and a covertly harmful teammate; each can be compared with a reference scenario. Each seat on the team can be held by a language model, a trained policy, a scripted program or a person. In experiments with six language models, behavior measures show that models can survive threats without repelling them jointly, a distinction survival scores alone miss. On a fast supply task, longer delays reduce survival even when drawn independently of the current decision. The simulator, scenarios, adapters and run records are open source.

---


### 224. [Easy Scaling with Batched Transformers](https://arxiv.org/abs/2612.31170)

**<font color=#1a73e8>作者：</font>** Yuhang Zhou, Jianyu Wang, Xiangjun Fan 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Large language models are usually de-risked by training a ladder of smaller models and extrapolating a scaling law, which is computationally costly and not always reliable. In this paper, we present batched transformers, which run several narrow transformer lanes with separate weights and mix their residual streams after every sublayer with a learned doubly stochastic matrix. Lane count adds a second scaling axis: reducing lanes produces a computationally inexpensive slice with the target's lane shape, measuring loss at the target lane size so only a cross-lane ratio is extrapolated. We show that loss is predictable along both axes, that learning rates transfer across lane counts, and that slices can forecast and monitor a large training run. In a pre-registered test at 4.5B non-embedding parameters, a two-lane slice forecasts the final loss within 1.3 milli-nats (68% band) using 2.4% of target training compute after 14% reusable calibration. At matched non-embedding parameters and tokens, 16-lane models match or beat dense baselines across 76M--4.5B.

---


### 225. [Decision Certificates Without a Shared Snapshot: Budgeted Evidence Planning for Tool-Using Agents](https://arxiv.org/abs/2612.31172)

**<font color=#1a73e8>作者：</font>** K. Bhargavi, Muralidhar Kurni  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Tool-using agents often face a decision after reading independent systems at different times. When those systems expose only aggregates, the agent must decide which additional counts to request and when the available evidence cannot justify a verdict. We introduce a certificate for threshold rules over a matched roster and an evidence planner with a fixed observation budget. Two local revision fences bound the observation window at each source. A dynamic program computes the strongest bounds the verifier could obtain by refining selected group counts optimistically. If even those bounds cannot settle the threshold, the agent can abstain without losing a verdict the interval verifier could issue within budget. Across 6,435 procurement and county replay scenarios, adding this stopping rule to a greedy observation policy preserved its verdict on every task. At a budget of four, the rule reduced additional group requests by 26.8% in procurement and 37.9% in the county replay. Every issued verdict agreed with the reference. Controlled PostgreSQL and SQLite fixtures demonstrate independent checks of two decisions using only the source-wide and requested group receipts. We release the planner, replay fixtures, and verifiers.

---


### 226. [Same Explanations, Opposite Effects: How Data Construction Shapes WebPRM Judgment](https://arxiv.org/abs/2612.31173)

**<font color=#1a73e8>作者：</font>** Dingyang Lin, Chenglong Wang, Yingfeng Luo 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Web process reward models (WebPRMs) can use candidate actions and their rationales to decide what a web agent should do next. If preferred and rejected actions receive explanations generated under different conditions, rationale wording can reveal the training label. Holding the actions, labels and available explanations fixed, we show that changing how rationale sources are paired with labels changes whether identical test explanations help or hinder judgment. WebContrast tests this effect on 500 pages from 130 websites, each with two goals requiring opposite choices. PreAct reconstructs both candidates' training rationales from the same pre-execution information without seeing the label. In the two-seed comparison, replacing the original training rationales with PreAct rationales increases the accuracy gain from adding fixed test explanations by 5.60 percentage points on Qwen3-8B and 18.75 on Llama-3.1-8B-Instruct. PreAct also completes more closed-loop WebShop tasks with actor rationales, although evaluation with the original Collection rationales favors the original-data models.

---


### 227. [Reveal Only What Is Needed: A Consent Gateway for Sharing Financial Data with AI Agents in Open Finance](https://arxiv.org/abs/2612.31188)

**<font color=#1a73e8>作者：</font>** Sabiyur Rahman Abdul Sathar  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> AI agents such as ChatGPT, Claude and Meta's Muse now help people manage their finances. Users link their bank accounts through open banking, and the agent usually receives every transaction, even when a question needs only a small part. I present a consent gateway on the data provider's side (a bank, aggregator or fintech): a Model Context Protocol (MCP) server that shares only data relevant to the question, at the level of detail (privacy level) set by the user's consent. A higher level removes more detail: L1 - Full detail (a few original records), L3 - Categorized rows (month, category and amount; no merchant names or dates), L5 - Totals only (aggregated figures, no rows). The gateway enforces this level whatever the agent does, and computes common results inside a trusted boundary. I compared it with Raw API, where the agent receives the bank's API responses unchanged, using two LLM agents (DeepSeek V4.1 Flash, 3,360 runs; Kimi K3, 840 runs), 20 synthetic customers and 12 tasks. Even at L1, the gateway did better than Raw API: the agent completed more tasks (97.6% vs. 94.2%), received no identity or contact details and about half as many merchant names. The gateway's tools reduced exposure, but only the level stopped merchant names and exact dates: at L3, none reached the agent, which still completed 64.2% of tasks; L5 released no transaction rows. Task success depended more on the policy than the model. The agents also found two indirect routes to withheld values.

---


### 228. [LLM as a Privacy Agent: Investigating Interdependent Privacy Decisions](https://arxiv.org/abs/2612.31206)

**<font color=#1a73e8>作者：</font>** Wesley H. Kwan, Fabiha Neaz, Dev Mayank Thakkar 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) are increasingly being considered to be used as privacy agents, making data-sharing decisions on behalf of their owners. However, in many cases, data subjects may include other people in addition to the owner. This gives rise to interdependent privacy (IDP), a condition in which an individual's privacy is affected not only by their own decisions but also by the data-sharing behaviors of others. As LLMs increasingly make privacy decisions, it is crucial to understand if their privacy assessments vary when the data subject is their owner versus other people, and what contextual factors may explain such variations. In this work, we investigate whether LLMs make different privacy decisions for IDP and non-IDP scenarios, how contextual factors influence these decisions, and whether persona prompting can align LLM agents' decisions with their principals' preferences. We developed 1620 vignettes depicting real world data-sharing scenarios, with matched pairs for IDP and non-IDP conditions, and by systematically varying contextual factors. On this set, we evaluated four open-weight, instruction-tuned LLMs; experimental conditions included the baseline and four personas representing different attitudes towards others privacy. We find that LLMs are generally privacy conservative, and they exhibit nuanced understanding of contextual factors as demonstrated by comprehensive analysis of how those factors and their interactions affect LLM decisions. These findings shed light on LLMs decision-making process, and how to change that through personas to match the privacy preferences of their users.

---


### 229. [LARVAE: Lightweight Aligned Residual Variational Autoencoders](https://arxiv.org/abs/2612.31244)

**<font color=#1a73e8>作者：</font>** Levon Papikyan, Elliot Lichtman, Awni Altabaa 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> The hidden states of large language models (LLMs) encode rich semantic and stylistic attributes, yet these factors are deeply entangled within a single activation space. We introduce a simple and effective framework for isolating and controlling interpretable attributes of documents such as topic and language by adapting a frozen, pretrained LLM. Our approach builds a variational autoencoder (VAE) using lightweight LoRA adapters attached to a frozen Qwen2.5 backbone, which serves as an encoder and a prefix-conditioned decoder. To disentangle specific attributes, we align the latents to external reference distributions. However, instead of using the full adapted hidden state $h_{\text{LoRA}}$, we align the residual $\Delta h = h_{\text{LoRA}} - h_{\text{base}}$ of the adapted model relative to the frozen base model. As a case study, we show how the proposed LARVAE architecture separates topical information from language information when trained on English documents, enabling zero-shot cross-lingual topic transfer when presented with four unseen languages. The aligned latent also drives the English-only decoder to write on-topic text in four languages it was never trained on, prompted only by a short cue in the target language.

---


### 230. [Whose Motion Is It? Learning Motion-Source Attribution in Vision-Language Models](https://arxiv.org/abs/2612.31264)

**<font color=#1a73e8>作者：</font>** Yao Fu, Kanglei Zhou, Ziyi Chang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video-language reasoning requires understanding how visual content evolves over time. Yet such changes may arise from camera motion, target-object dynamics, or both, making their physical source ambiguous. We identify a recurring failure mode in current video-language models (VLMs), termed motion-source misattribution, where observed changes are attributed to the wrong physical source. Our empirical analysis shows that motion judgments are not reliably bound to the queried target, source information is recoverable but not reliably source-selective, and camera and object evidence interact non-additively when both motions co-occur. These findings reveal a clear gap, as encoding motion cues does not guarantee organizing them by physical source. To address this gap, we propose MoSDeR (Motion-Source Decomposition and Reasoning), which structures temporal evidence into query-conditioned camera and object factors. MoSDeR first binds motion evidence to the queried entity, then routes the two factors into the native reasoning pathway, and finally composes them non-exclusively under concurrent motion. To evaluate motion-source attribution across diverse conditions, we curate a unified target-level benchmark spanning egocentric and allocentric settings, indoor interactions, autonomous-driving scenes, and diverse camera-object motion configurations. Across three VLMs, MoSDeR exceeds the runner-up in Overall accuracy by 3.64% on our benchmark and 6.75% on OmniVCHall on average, indicating consistent attribution gains and broader downstream benefits.

---


### 231. [Decentralized Agent Swarms: How Do Agents Communicate and Coordinate?](https://arxiv.org/abs/2612.31265)

**<font color=#1a73e8>作者：</font>** Haizhou Shi, Srijan Bansal, Zeyu Liu 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Agent swarms promise to scale inference-time compute through parallel exploration, mutual verification, and cumulative collaboration. Yet it remains unclear when swarms outperform individual agents, and which design choices enable effective collaboration. We systematically disentangle communication, workspace, and integration mechanisms across swarms of up to eight coding agents, two frontier and two open-weight models, five benchmarks, and two harnesses. We find that increased parallel activity does not necessarily translate into cumulative progress. Agents concurrently verify peers' work in fewer than 9% of tasks and produce competing file versions in up to 77%, yet build on the winning version in at most 21% of cases. Swarm gains depend on task headroom beyond a single worker: eight workers improve Qwen3.8-27B by 32% on NL2RepoBench, compared with 19% for GLM-5.3-Flash, suggesting stronger workers leave less for peers. Transferring communication guidance from stronger models improves a weaker swarm's reward by about 27 pp, but offers limited and inconsistent benefits for stronger swarms. Surprisingly, swarm organization often matters more than communication richness: restricting frontier swarms to pull-request communication reduces average scores by less than 3%, whereas sharing a workspace can improve scores by up to 2x. Moreover, explicit ownership and stopping rules reduce token consumption by >33% while preserving performance. Together, these findings suggest that effective swarm scaling requires not merely more agents or richer communication, but organizational mechanisms that turn parallel effort into lasting, cumulative contributions.

---


### 232. [QuotaAccept: Exact and Optimal Sequential Verification for Multi-Candidate Speculative Decoding](https://arxiv.org/abs/2612.31275)

**<font color=#1a73e8>作者：</font>** Zhi-Kai Chen, Mo-Han Ding, Wen-Hao Guo 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Autoregressive decoding generates one token at a time, limiting the speed of language model inference. In speculative decoding, a smaller model drafts tokens, and the target model verifies them in parallel. Acceptance and correction rules preserve the target distribution. In multi-candidate speculative decoding, the draft model independently samples a group of candidates for the next token, and accepting any one of them lets decoding continue along its draft branch. We aim to maximize the probability that at least one candidate in this group is accepted when the verifier must decide on each candidate before inspecting the next. Considering all candidates jointly can require solving a multidimensional convex optimization problem at each new prefix, eroding the gains from accepting more tokens. We introduce QuotaAccept, which treats each token's target probability as a quota shared across checks. It uses one-dimensional root finding to determine how much of each quota to reserve for later checks. We prove that QuotaAccept achieves the highest acceptance probability among all sequential verifiers that exactly preserve the target distribution. In our main SpecBench evaluation across three model pairs, QuotaAccept accepts 6.2% to 13.8% more draft tokens per round than SpecInfer. Our code is available at this https URL

---


### 233. [A Black-box Test for Assessing Concept Learning in LLMs](https://arxiv.org/abs/2612.31278)

**<font color=#1a73e8>作者：</font>** Oliver Niggemann  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> A key to understanding and trusting large language models (LLMs) is whether they have learned reusable concepts. Are concepts expressed consistently across different prompts, or do apparent regularities depend on particular words and formulations? White-box approaches such as probing investigate internal representations. They require internal access, and large-scale analyses can be computationally demanding. This paper presents a new black-box approach based on model answers. It introduces a test algorithm for assessing evidence of consistent concept expression across prompts. Such evidence can contribute to assessing concept learning. While it does not establish how concepts were acquired during training or how they are stored internally, it leverages human trust in learned models. We examined this approach in two large experimental campaigns involving Llama models with 3 and 8 billion parameters: 100 propositions concerning northern Germany and 100 European food concepts.

---


### 234. [Not All Texts Are Equally Hard: Propagating Text-Specific Classification Error with a Frontier-Model Silver Standard](https://arxiv.org/abs/2612.31293)

**<font color=#1a73e8>作者：</font>** Andreas Dür, Martín Cortina-Escudero  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Researchers often classify large text corpora with small open-weight language models, report an F1 score from a hand-coded validation sample, and then treat the predicted labels as error-free. We instead propose a four-step approach that carries classification error into downstream analyses while accounting for differences in classification difficulty across texts: classify the corpus with an open-weight model; use two frontier models to create a silver standard for a sample; model disagreements between the open-weight model and this standard using covariates available for every text; and propagate the resulting text-specific error probabilities through Monte Carlo simulation. Applied to 35,550 articles of trade agreements, an error model trained on 2,505 silver-coded articles predicts deviations from expert coding about as well as, or better than, one trained on approximately 500 expert-coded articles. The approach yields wider uncertainty intervals for results built from difficult texts and narrower intervals for those built from easy ones. With limited human coding, it allows researchers to go beyond reporting classification accuracy to quantifying uncertainty in their substantive conclusions.

---


### 235. [SOLO: Self-Supervised On-Policy RL from Offline Agent Interactions](https://arxiv.org/abs/2612.31328)

**<font color=#1a73e8>作者：</font>** Ethan Mendes, Syrine Belakaria, Alan Ritter 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Online reinforcement learning (RL) has driven progress in large language model (LLM) agents, but building and running RL environments that faithfully simulate real-world workflows has become a bottleneck. We propose SOLO, a framework for on-policy RL from recorded interactions (i.e., offline trajectories) without building or simulating such environments. Our key idea is to turn offline trajectories into self-supervised tasks that train agents to reason about how actions play out in the environment. Specifically, we replace random actions or observations with plausible alternatives and reward the policy for identifying them in a single response. Across agent benchmarks, SOLO outperforms behavior cloning and world modeling baselines and provides an effective initialization for online RL. More importantly, SOLO achieves large gains on tasks harder than those seen in training and transfers to a new task in the same environment, where behavior cloning collapses, suggesting that learning to reason about environment dynamics helps agents generalize beyond their training data. Finally, being on-policy, SOLO avoids the forgetting of behavior cloning when learning new domains sequentially.

---


### 236. [CaRP: Confidence and Reliability in Parsing](https://arxiv.org/abs/2612.31361)

**<font color=#1a73e8>作者：</font>** Morgan Fung, Mohammed Wazir Adain, Ritvik Pandey  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Document parsers can achieve high overall accuracy while still making errors in individual words and blocks. Confidence scores are intended to indicate the reliability of these predictions. Despite this, well-calibrated scores can still provide little information about which predictions are wrong.
We introduce CaRP (Confidence and Reliability in Parsing), a benchmark for evaluating calibration, error discrimination, and high-confidence errors at the word and block levels. We define the correctness target used to evaluate each confidence score and specify which parsed outputs are included in our analysis. We evaluate three specialized parsing providers and two prompted vision-language models on 300 PDFs spanning 644 pages. We assess words by agreement with aligned ground-truth text. For blocks, we use normalized character similarity for calibration and apply a similarity threshold to identify errors.
Reviewing words with confidence below 0.95 would have flagged 36.17% of scored words and missed 16.82% of observed word errors for one parser. For another, the same cutoff would have flagged 0.19% of scored words and missed 96.05% of errors.

---


### 237. [Spatial Intelligence: Foundations, Architectures, Methodologies, Applications and Challenges](https://arxiv.org/abs/2612.31362)

**<font color=#1a73e8>作者：</font>** Shengqiong Wu, Yu Zhao, Tianjie Ju 等 39 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> The pursuit of spatial intelligence, i.e., enabling agents to perceive, represent, reason about, and act within complex environments, is a foundational pillar on the path toward Artificial General Intelligence (AGI). From embodied perception to multimodal understanding and interactive world modeling, spatial intelligence spans a broad range of research domains and applications. This handbook offers a systematic and forward-looking overview of spatial intelligence, bridging insights across computer vision, natural language processing, 3D/4D modeling, robotics, and cognitive reasoning. We organize it into five parts. Part I motivates why spatial intelligence matters now, traces how the representation of space has evolved, and gives a working definition. Part II lays the groundwork in Spatially Aware Representation, where we study representations across single modalities (2D, 3D, 4D, language, audio, etc.) and their cross-modal alignment. Part III follows the full pipeline from Perception to Generation, including perception (e.g., detection, segmentation), reasoning (e.g., symbolic, geometric, LLM-driven), and generation (e.g., scene, video, world synthesis). Part IV turns to Applications, spanning embodied agents, virtual/augmented realities, geo-spatial systems, biomedical domains, intelligent assistants, and further fields such as construction, sports, and cultural heritage. Finally, Part V, Discussions and Futures, examines what spatial intelligence requires and discusses research gaps, benchmarking, and directions for real-world deployment. By synthesizing principles from AI, cognitive science, and spatial computing, this handbook aims to serve as both a reference for researchers and a practical guide for developers. We hope it inspires work toward building agents and systems that are spatially aware, robustly generalizable, and deeply grounded in real-world interactions.

---


## ⚠️ 待复核论文

> 以下论文保留内部待复核标记，并统一放在大模型章节末尾。

### 238. [Time Series Foundation Models Can Be Effective Forecasters for Irregular Time Series](https://arxiv.org/abs/2612.29573)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Chin-Chia Michael Yeh, Minghua Xu, Leo Arnal 等 15 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Time series foundation models (TSFMs) offer strong zero-shot forecasting across domains. Their ability to transfer without task-specific training makes them attractive for sparse irregular forecasting, yet they are typically applied to regularly sampled sequences. Inspired by temporal point process modeling, we study an inference-time event-sequence interface that represents each observed event by its value and inter-event interval, enabling frozen TSFMs to produce next-event value and timing forecasts without regular-grid imputation. On 85 Time-IMM series from nine dataset families, the event-sequence interface achieves lower normalized value MAE and MSE than regular-grid interfaces for each of the five evaluated TSFMs; both errors are also lower in 8 of 9 dataset families. Both interfaces use the same frozen TSFM checkpoint and are evaluated on the same held-out examples, providing evidence that the input interface can be an important performance bottleneck for frozen TSFMs on irregular time series. Compared with four trained irregular baselines, frozen TSFMs using the event-sequence interface achieve lower next-event value and timing errors. On seven EasyTPP datasets, frozen TSFMs using the event-sequence interface provide competitive next-event timing forecasts relative to TPP baselines trained on each dataset. Together, the results show that frozen TSFMs can effectively forecast sparse irregular time series through the event-sequence interface.

---


### 239. [From Passive Observation to Natural Conversation with a Multimodal fMRI Foundation Model](https://arxiv.org/abs/2612.29697)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Ricardo Santana, Ekaterina Torubarova, Julia Udden 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> In live conversation, people alternate between listening and speaking, and what they say influences what they hear next. Whole-brain fMRI foundation models, however, are pretrained and evaluated almost exclusively on passive perception. We test whether such a model transfers to live dialogue by adapting TRIBE v2 to a dataset of unscripted participant-confederate conversations, with separate audio streams for the two speakers. Given the same text, audio, and video features, the adapted model predicts held-out BOLD 17% better than a participant-specific ridge encoder (r=0.187 vs. 0.160), a gain that depends on both pretrained initialization and fine-tuning the shared trunk. The adapted model transfers zero-shot to an independent conversational corpus (r=0.100 vs. 0.018 for raw TRIBE v2) and is a better initialization for fine-tuning there, on measured and motion-denoised targets alike. To separate stimulus content from temporal turn structure, we compare against the same architecture given only the sequence of speaking, listening, overlap, and silence states. Turn structure alone already outperforms every linear encoder, including ridge given the same 100s context. Beyond turn structure, stimulus features still improve our model on both corpora, and on NeuroEngage the margin grows after motion denoising. These results show that pretraining on passive perception transfers to live dialogue, and that conversational brain encoders should be benchmarked against turn-structure baselines.

---


### 240. [Short-term multi-region electricity demand forecasting using multitasking weight-tied recursive networks with deep ensembling](https://arxiv.org/abs/2612.29763)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Ammar Kamoona, Hui Song, Mahdi Jalili 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Short-term electricity load demand forecasting across multiple interconnected regions is challenging and important for effective scheduling and demand management in smart grids. Yet, it is often carried out independently for each region and ignores the shared patterns that can be useful for more accurate forecasting. Using a shared architecture raises a new problem represented by negative transfer. Existing multitask approaches address this with mixture-of-experts routing, which adds parameters and architectural complexity. This paper introduces the Recursive Multitask Network (this http URL) for multi-region, multi-horizon electricity demand forecasting that is parameterised by the ensemble size N. The proposed architecture replaces expert routing with weight-tied recursive blocks (looped transformer), allowing them to capture shared patterns across regions while improving forecasting performance. this http URL uses a shared two-layer LSTM encoder with a weight-tied recursion block that uses gated residual updates. Each region receives its own feature-wise linear modulation conditioning and a dedicated prediction head. At N = 1, a single model (approximately 17,500 parameters) reduces the average test error of per-region baselines by 52% on five Australian NEM regions over three months of half-hourly data. At N = 5, five independently trained copies are averaged (this http URL), achieving the lowest error at all four forecast horizons and in sixteen of twenty region-horizon settings. A per-region transfer analysis confirms strictly positive transfer in all twenty region-horizon cells, while standard multitask backbones show negative transfer in four cells. The full ensemble totals about 87,500 parameters, comparable to five single-region models, yet delivers both higher accuracy and calibrated uncertainty estimates.

---


### 241. [Orbital Chaos Maps as a Test of Transferability in Continuum-Dynamics Foundation Models](https://arxiv.org/abs/2612.29861)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Di Wu, Nataša Todorović, Aaron J. Rosengren  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Foundation models trained on PDE-governed physical systems have shown promise in predicting the evolution of fluid, thermal, and elastic fields. We investigate whether their learned representations transfer to a structurally different problem: mapping orbital chaos in the Sun--Jupiter system. Using the MEGNO chaos indicator, we construct two-dimensional maps of orbital stability over semi-major axis and eccentricity in the Jovian co-orbital region and its surroundings. Although these maps resemble continuous physical fields, each grid point is generated by an independent orbital integration rather than through local spatial coupling. We use these maps to evaluate Walrus, a pretrained continuum-dynamics foundation model, across two modes of variation: changes in orbital phase (phase-offset) and increasing integration time (temporal). \textbf{Zero-shot prediction fails to recover the phase-dependent structure, while retaining substantial fidelity in the temporal evolution of the maps. Frozen-backbone fine-tuning does not resolve the phase-offset failure, whereas full-backbone fine-tuning yields modest, configuration-dependent improvements in temporal prediction.} These results identify a specific limitation in the transferability of the pretrained model and suggest that orbital chaos maps provide a useful benchmark for evaluating physics foundation models beyond their original training domains.

---


### 242. [SampleVGGT: Breaking the Eviction Bias for Accurate and Efficient Long-Horizon Visual Geometry Streaming](https://arxiv.org/abs/2612.29870)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Tho Mai, Yi Chen, Gyeongrok Yang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reconstructing 3D geometry from streaming video requires accurate predictions and efficient processing over long sequences. Recent advances, such as StreamVGGT, enable high-quality online 3D geometry prediction through causal attention and key-value (KV) caching, but its continuously growing cache increases memory consumption and computation, limiting long-horizon scalability. Recent methods therefore employ importance-based eviction, assuming that retaining high-scoring tokens preserves the most useful geometric information. In this work, we argue that this assumption introduces selection bias by repeatedly favoring certain visual regions over others, reducing geometric diversity, while importance scoring and ranking impose additional computational overhead. To address these limitations, we propose SampleVGGT, a training-free framework that combines score-independent, unbiased token sampling with temporally balanced retention to preserve diverse geometric information under a fixed KV cache budget. We further introduce Prospective Anchor Registration that leverages temporal continuity to preserve complementary geometric references without retroactive KV cache updates. Extensive evaluations demonstrate state-of-the-art performance under bounded memory consumption. Compared to the strongest baselines, SampleVGGT reduces reconstruction accuracy error by up to 38% and camera trajectory error by 24%, while supporting ultra-long sequences and having lower latency and memory usage, demonstrating its effectiveness for long-horizon 3D geometry streaming.

---


### 243. [ViRaD: Learning 4D Radar Semantics from Vision Foundation Model with Geometric Consistency](https://arxiv.org/abs/2612.29900)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Samuel Harding, Abdelwahed Khamis, Sagun Singh Shrestha 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> 4D radar is attractive for robust perception under adverse weather and lighting, particularly when radar-only inference is required. Yet learning per-point semantics is difficult because radar point clouds are sparse and noisy, while annotations are scarce. Synchronized camera images provide dense training-time supervision without requiring vision at inference, motivating the transfer of vision foundation model representations to radar. However, we show that direct point-to-pixel distillation fails to outperform training from scratch, even when pre-training is scaled across multiple datasets. The key challenge is geometric inconsistency: a projected radar return may not correspond to the image region depicting the same physical surface, resulting in unreliable visual supervision. We present ViRaD, the first framework to distil a vision foundation model into 4D radar at per-point granularity. ViRaD combines a point-preserving sparse radar backbone with a geometric consistency filter that uses monocular metric depth to reject unreliable radar-image correspondences during pre-training. Across View-of-Delft and MAN TruckScenes datasets, ViRaD consistently improves radar-only semantic segmentation and exceeds fully supervised baselines while using only half of the labelled data.

---


### 244. [PhysEvent: Learning Physical Dynamics from Privileged Event Observations](https://arxiv.org/abs/2612.30109)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Shuo Zhang, Tianlin Zhang, Guiqin Zhao 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Generating physically plausible videos requires accurately modeling key transitions, such as contact, release, and separation, that govern subsequent motion. Failing to capture these dynamics yields visually realistic videos with broken physics. In image-to-video generation, this is particularly challenging because the initial image and text prompt offer only limited clues about when transitions occur and how motion unfolds. While training videos record these transitions, standard supervised fine-tuning (SFT) underutilizes them, and simply upweighting keyframes provides only data-level supervision that fits isolated samples rather than transferable physical interaction knowledge. Instead of fitting data targets directly, matching a privileged teacher's output distribution via on-policy distillation transfers interaction-aware video priors along student rollouts. Motivated by this, we introduce PhysEvent, a privileged-observation distillation framework for physically plausible video generation. We first adapt a teacher model to accept sparse future frames as extra conditioning. Then, via on-policy distillation along the student's denoising trajectory, the teacher leverages these privileged observations to provide interaction-aware targets at student-visited states, while the student relies solely on the initial image and text during both training and inference. Furthermore, since uniform or random sampling often captures redundant steady states while missing brief critical transitions, we develop an event-based selection strategy that samples frames around key physical transitions to supply the most informative teacher context. Evaluated on Physics-IQ Verified and Morpheus across Wan and Cosmos backbones, PhysEvent consistently outperforms pretrained and SFT baselines, with event-based selection bringing further gains over uniform and random strategies.

---


### 245. [Self-Induced Rectifying for Test-Time Visual Adaptation](https://arxiv.org/abs/2612.30225)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Chaoyang Wang, Shuohuan Wang, Zhenyu Zhang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Visual in-context learning enables models to infer vision tasks from input--output support examples and apply them to query images. We use this conditioning mechanism for test-time adaptation. By feeding predictions back as visual context and alternating between support and query images, we form a prediction chain that exposes diverse model biases on the original images and task. The diversity comes from the model's own predictions, whereas handcrafted perturbations can introduce additional biases specific to the chosen transformation. We use ground-truth support outputs to supervise adaptation across the generated contexts, allowing the model to learn from multiple forms of its own prediction bias before making the final query prediction. Extensive experiments on diverse benchmarks demonstrate consistent performance gains across tasks and backbones.

---


### 246. [Aligning Flow Models with Pairwise Trajectory Optimization](https://arxiv.org/abs/2612.30285)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Zhenghe Zhao, Zhenyu Zhou, Jiawei Chen 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Group Relative Policy Optimization (GRPO) has emerged as a promising framework for aligning visual generative models with human preferences. Prior methods typically adapt GRPO to deterministic flow-based models by reformulating ODE sampling as a stochastic process, incurring substantial computational overhead. In this paper, we propose Pairwise Trajectory Optimization (PTO), an ODE-native method inspired by GRPO that operates directly on deterministic sampling trajectories. For each prompt, PTO generates a group of correlated trajectories by perturbing a shared initial noise sample. After ranking the trajectories by their final rewards, PTO selects the middle-ranked trajectories as primaries for optimization and retains the others as fixed references. At selected denoising steps, the objective pushes each primary prediction toward reference states with above-average rewards and away from those with below-average rewards. On FLUX.1-dev, PTO achieves strong preference alignment and image quality with approximately 27 GPU-hours of training. PTO reaches DanceGRPO's peak smoothed HPS-v2.1 reward with an estimated $12\times$ speedup. Experiments with multiple reward objectives on FLUX.1-dev, Z-Image-Turbo, and SD3.5-Medium further demonstrate the applicability of PTO across backbones and reward settings. Code is available at this https URL.

---


### 247. [PathDense: Dense Morphological Representation Learning for Histopathology Foundation Models](https://arxiv.org/abs/2612.30310)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Yiyan Luo, Minxi Ouyang, Taojie Zhu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Pathology foundation models have achieved strong trans ferability in computational pathology, especially for ROI and WSI-level semantic tasks. However, dense histopathol ogy tasks require more than global semantic abstraction: they depend on fine-grained morphological features that pre serve local structures, tissue boundaries, and spatial orga nization. We identify this mismatch as the dense morphol ogy gap, where strong global representations do not neces sarily lead to strong dense morphological transfer. To ad dress this problem, we propose PathDense, a dense-oriented pathology foundation encoder that strengthens fine-grained patch-level representation learning while maintaining global pathology semantics. PathDense uses patch-size-8 tokeniza tion, token-role specialization, and cross-patch-size distilla tion with patch-size-aware overlap-weighted alignment, a bal anced summary loss, and EMA-based spatial consistency. Across 18 histopathology segmentation datasets, PathDense improves average dense transfer over leading pathology foun dation models with coarser token grids, and further surpasses existing patch-size-8baselines,suggestingthatitsadvantageis associated not only with denser tokenization but also with im proved dense representation learning. Meanwhile, PathDense remains competitive on ROI-level classification and performs competitively on the evaluated WSI-level prediction tasks. Ablations show that fine tokenization, token-role specializa tion, spatial alignment, the balanced summaryloss,andEMA based spatial consistency jointly contribute to dense transfer. Overall, our results suggest that dense-oriented pretraining can improve segmentation transfer while retaining compet itive performance on conventional pathology representation tasks.

---


### 248. [Branch where it Matters: Adaptive Beam Search for Efficient Agentic Search](https://arxiv.org/abs/2612.30423)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Philipp Schwartenbeck, Ke Tran, Srivani Kambhampati 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Efficient agentic search matters as web answer tools and deep-research assistants interleave reasoning with tool calls on complex search problems. Test-time scaling methods such as beam search raise agent accuracy by spending more inference compute to explore candidate actions at every turn. In agentic search this is costly, because each candidate can issue its own tool calls and grow a long trajectory. Much of this cost is wasted: models repeat themselves, so different trajectories often follow similar paths and take near-identical actions. The challenge is to scale inference while keeping costs low. We propose adaptive beam search, which allocates compute adaptively where it is needed. We compare different variants of adaptive beam search across a range of search benchmarks and models, and find that Generate-to-Target, a method that samples candidates until a diversity criterion is satisfied, matches standard beam search at 0.2x of its tokens. Adding one self-verification branch at the first obtained answer raises accuracy significantly and matches Best-of-N (BoN) with the same verification, up to N=5, at about a third of its tokens. Together, this provides a framework for tree-search algorithms that are efficient, diverse and accurate.

---


### 249. [FlyAudit: Joint Auditing of E-commerce Images with a Decoy-Aware Data Flywheel](https://arxiv.org/abs/2612.30512)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Chenxiao Liu, Jianhu Zhang, Tengteng Kong 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> A product image often forms a shopper's first impression, and a defective one turns the shopper away, so e-commerce platforms check each image against fine-grained visual rules before displaying it. The audit must assess multiple visual dimensions quickly and cheaply, yet both natural designs fall short: one call per rule multiplies inference cost, and one joint call over-reports, flagging every suspected violation and rejecting benign images. Supervision adds a second obstacle: annotators label only the failed rule, so labels arrive one rule at a time while the deployed decision is joint. We present \mbox{FlyAudit}, which audits every rule in one structured call: it lists suspected violations, verifies each with visual evidence, and emits a fixed-key JSON, while a decoy reward credits verifying and clearing benign suspects. A data flywheel stratifies rollout uncertainty into SFT and GRPO layers, anchors the joint task on a fixed set, and mines per-rule badcases. We formalize when such badcases transfer via a risk decomposition and two conditions that isolate where transfer holds. On \mbox{EMIA-Fine} and \mbox{EMIA-Coarse}, \mbox{FlyAudit} reaches reject F1 of 0.9166 and 0.9090, outperforming baselines across model sizes; ablations confirm that the decoy term and on-policy updates each add measurable gain.

---


> [!TIP]
> 当前位于：**201-249**（第 5/5 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | **201-249**

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
