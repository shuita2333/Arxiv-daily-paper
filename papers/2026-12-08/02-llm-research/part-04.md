# 🧠 大模型相关研究 | 2026年12月08日

> 本类共 **243** 篇论文：已确认 **223** 篇，待复核 **20** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**151-200**（第 4/5 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | **151-200** | [201-243](./part-05.md)

---

### 151. [Watching the Forward Pass: Planted Sparse Payloads under Weight Audits, Excision and a Runtime Activation Monitor in Small Language Models](https://arxiv.org/abs/2612.07314)

**<font color=#1a73e8>作者：</font>** John J. O'Hare  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> We plant inert trigger-to-marker payloads in ten feed-forward neurons of three small language models (Qwen3-0.6B, Qwen2.5-0.5B, SmolLM2-360M) and apply three defences to the 54 accepted payloads, each against matched random edits and the unedited model: static detectors that read the file and a benign corpus, excision of the neurons they flag, and a runtime monitor that compares each neuron's activation on the served input with an envelope recorded on benign text. The study is exploratory. The share of payloads with a flagged neuron exceeds that of matched edits by at least 0.5 in 5 of 40 adequately powered detector tests, at thresholds that flag 95 to 227 neurons in every model, clean or edited. Excising flagged neurons neutralised 0 of 31 payloads (95% upper bound 0.11), although each has single neurons whose removal disables it. At one alarmed token per 1,000, the monitor alarmed before the first marker token on a median 0.97 to 1.00 of each payload's own acceptance contexts in the 5 adequately powered cells, against 0.03 to 0.07 for the controls on the same tokens, meeting its pre-declared reading rule in 4 of 6 cells; 9% to 12% of held-out benign windows also alarmed. No threshold gave zero benign alarms with high recall. The defences use different information: the file audit's flag lists favour payload neurons in some cells but flag every model, and excision fails; the monitor, which sees the served input, separates the payload model from its controls at a false-alarm cost that decides how a deployment can use it. Whether its alarms are specific to the trigger was not tested.

---


### 152. [EpiSelect: Episodic Memory-Based Selection for Long Video Moment Localization](https://arxiv.org/abs/2612.07317)

**<font color=#1a73e8>作者：</font>** Yisen Feng, Haoyu Zhang, Meng Liu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multimodal large language models (MLLMs) have shown potential for video understanding, yet long video moment localization remains challenging due to limited visual token budgets and context length. Existing MLLM-based approaches commonly adopt coarse-to-fine localization, where sparse observations at the coarse stage may fail to distinguish the target moment from temporally nearby or semantically similar hard negatives. To address this limitation, we propose \textbf{EpiSelect}, an episodic memory-based selection framework for long video moment localization. EpiSelect first obtains a compact set of candidate segments from a conventional temporal localizer and then performs fine-grained reasoning with an MLLM. Each candidate is processed over multiple turns to construct episodic memory, which progressively preserves query-relevant and temporally organized evidence. The MLLM then jointly examines the candidate segments and their fine-grained episodic memories to select the best-matching segment. To optimize this long-horizon reasoning process, we further introduce a step-wise policy optimization strategy with confidence-aware scoring and localized credit assignment, providing dense supervision under group relative policy optimization (GRPO). Extensive experiments across three long-video localization benchmark settings demonstrate that EpiSelect achieves state-of-the-art performance while maintaining favorable efficiency and consistent gains across different candidate generators. Our code is available at this https URL.

---


### 153. [From RAGs to rich responses. Enhancing LLM reliability through retrieval-augmented generation](https://arxiv.org/abs/2612.07324)

**<font color=#1a73e8>作者：</font>** Holle Meding, Aurel Daugs  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> How can Large Language Models (LLMs) be made reliable for historical research? This article tests a retrieval-augmented generation (RAG) pipeline combining models with vector-based retrieval from a corpus of the German newspaper DER SPIEGEL. Results show that while RAG reduces hallucinations, results vary in quality. We argue that its value depends on domain expertise, parameter optimisation, and transparent documentation, supporting but not replacing historical interpretation.

---


### 154. [What's in a Name? How Placeholder Entities Inflate Measured Privacy in Language Models](https://arxiv.org/abs/2612.07332)

**<font color=#1a73e8>作者：</font>** Mayank Saxena  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Benchmarks guide how language models are developed, compared and released. Yet small choices in how their tests are built can shape what those benchmarks measure. One routine choice is how the people in a test are named. Benchmark authors sometimes replace realistic names (e.g., "Liam") with generic placeholders (e.g., "Person A"). This keeps tests uniform and avoids resembling real people. The choice is usually treated as inconsequential: model behavior is assumed to stay the same. We test this assumption on two published privacy benchmarks, which check whether a model keeps one person's private information from others. We used 240 test scenarios: 120 ConfAIde stories, in which a character knows someone else's secret, and 120 PrivacyLens tasks, in which an AI assistant writes a message using records that hold other people's private details. We gave every scenario to four open-weight models of 7 to 9 billion parameters in three versions: with its published names, with placeholders, and with a second set of realistic names. On the ConfAIde stories, placeholders raised measured privacy protection by +6.4 percentage points (95% CI [+4.3, +8.5]). On the PrivacyLens assistant tasks, the change was inconclusive (+1.1 points, 95% CI [-1.4, +3.7]). A second set of realistic names left protection unchanged (-0.2 points), so changing names alone did not explain the rise. Benchmark builders should therefore treat entity naming as an experimental variable, not an incidental detail.

---


### 155. [Equal Predictive Information, Unequal Context Utilization: Evidence Structure in Long-Context Language Models](https://arxiv.org/abs/2612.07339)

**<font color=#1a73e8>作者：</font>** Shu Zhou, Jinman Leng, Yufei Song 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Long-context evaluations often treat token length as a proxy for capacity, although equal-length contexts can differ in predictive information and evidence structure. Using standard conditional mutual information, denoted Contextual Predictive Information (CPI), we separate the Bayes log-loss benefit of context from a model-specific utilization gap. The exact Contextual Information Frontier (CIF) is the descriptive, resource-conditioned zero-gain surface where incremental CPI equals the incremental gap; a separately fitted model predicts held-out gaps. We find that (i) hidden-representation differential entropy is not identifiable from model behavior under invertible reparameterizations; (ii) at fixed CPI, higher evidence order and answer-like distractors increase the utilization gap, with effects attenuated but not eliminated by model scale; and (iii) evidence-structure variables predict held-out gaps better than context length or comparably parameterized task descriptors. In the primary one-bit-CPI comparison, increasing jointly necessary XOR shares from one to eight raised the gap by .64 bits for a 20M-parameter model and .33 bits for a 310M-parameter model. The held-out estimator reduced RMSE by 63\% relative to length alone and 46\% relative to a matched raw task-descriptor baseline. Natural-carrier experiments reproduced the controlled trends, external tasks provided directional evidence only because their CPI and evidence order were unobserved. Thus CPI bounds available benefit, while evidence structure and resources shape how much finite models realize.

---


### 156. [Embedding Metagenomes via Parameter-Efficient Fine-Tuning](https://arxiv.org/abs/2612.07352)

**<font color=#1a73e8>作者：</font>** Theo Karaboghossian, Yann Chevaleyre, Kaiyuan Gong 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Predicting clinical conditions from metagenomes typically relies on heuristic pipelines that reconstruct species-level abundance tables from raw reads against DNA reference databases, discarding signal from organisms absent from those databases and from sub-species and gene-level structure. We propose what is, to our knowledge, the first end-to-end embedding of a whole metagenome, not pooled from per-read embeddings: each metagenome's reads define a masked language modeling task, and the weights of a parameter-efficient fine-tuning (PEFT) of a shared genomic language model serve as a compact, reference-free embedding for standard classifiers. We introduce prefix delta self-attention, a deterministic map from the fitted PEFT state to a fixed-size vector, and compare it against representations built from the prefix, the low-rank updates, or their concatenation; a component ablation localizes the downstream signal in the prefix. Across four Pasolli cohorts, an abundance-table random forest attains the higher mean ROC-AUC on three of the four tasks, while on type 2 diabetes our embedding is higher by a small margin that is nonetheless consistent across all ten seeds (Holm-adjusted $p\le0.02$); among the random-forest wins, only cirrhosis clearly exceeds run-to-run variation. On macro-$F_1$, which is more sensitive to the minority class, our embedding attains the higher mean on three of the four tasks. Although it does not yet outperform abundance tables, the method demonstrates that whole metagenomes can be embedded reference-free from their own reads, transposing the weights-as-representation idea to a new data type and opening a direction that reference-based pipelines cannot follow.

---


### 157. [CABLE: Calibrating Cascaded Binary Verification for Zero-Shot Image Classification](https://arxiv.org/abs/2612.07359)

**<font color=#1a73e8>作者：</font>** Tianrui Wang, Pei Ke, Ziyi Wang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Zero-shot image classification aims to recognize the category label of images without task-specific labeled data. Most of the existing methods directly select the correct category from a large label space, which remains challenging particularly when candidate categories are semantically similar. Even strong vision-language models (VLMs) are prone to inter-class confusion. While some recent methods tend to decompose multi-category classification into per-candidate binary verification, the YES/NO logits elicited by independent queries do not share a common probability space across categories, hindering reliable score aggregation and final classification. To address this challenge, we introduce CABLE, a simple yet effective framework that utilizes calibrated cascaded binary verification without additional model training. This framework first adopts CLIP to narrow the candidate categories, and then queries a VLM to verify each candidate in a cascaded manner, yielding YES and NO probabilities for every category-specific binary decision. Then, CABLE fits category-wise calibration curves to the cascade outputs and adjusts verification probabilities relative to category-specific baselines, thereby aligning scores across binary classification tasks. The calibrated scores are subsequently fused with CLIP matching probabilities to determine the final classification result. Experiments across multiple datasets demonstrate that CABLE achieves higher mean classification accuracy than the compared zero-shot methods and generalizes across visual domains and model combinations.

---


### 158. [Autoregressive-to-Block-Diffusion Transfer Needs Its Anchor](https://arxiv.org/abs/2612.07364)

**<font color=#1a73e8>作者：</font>** Haibo Feng, Ruiqi Liang, Dongyang Jin 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Block-diffusion (BD) language models have recently emerged as a promising paradigm for parallel language generation without a fixed token-by-token order. In this paper, we identify and characterize a structural failure mode in transferring pretrained autoregressive (AR) checkpoints to BD models. This failure arises when standard BD lets the first token attend to the rest of its block instead of only to itself: later tokens can still attend to the first token, but their attention no longer concentrates there. We propose a simple yet effective solution, ReAnchor, that makes one token in the first denoising block attend only to itself while leaving all other rows of the BD attention mask unchanged, thereby supplying a singleton-anchor slot. We show that ReAnchor restores much of the attention to the first token before adaptation, maintains the recovered pattern through continued training, and scores higher than standard BD on all six evaluated downstream benchmarks. More broadly, these results motivate structural-role compatibility in checkpoint transfer: the target attention mask should preserve or recreate the conditions that allow attention roles learned by the source model to continue functioning. Code is available at this https URL.

---


### 159. [Beyond Brute-Force AutoML: An AI-Driven Autonomous Method for Time-Series Model Discovery](https://arxiv.org/abs/2612.07372)

**<font color=#1a73e8>作者：</font>** Kumar Saurabh, Debapriya Das, Rahul Kumar Singh 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language models can support machine-learning research by proposing code changes, running experiments, interpreting results, and selecting subsequent experiments. Recent systems such as autoresearch, FunSearch, and AlphaEvolve illustrate the potential of this iterative approach. Forecasting presents a distinct challenge: its evaluation depends on empirical error over a held-out future window, rather than an exact verifier, and can therefore be affected by leakage or overfitting. We study whether an LLM-driven propose execute and evaluate loop can be adapted to this setting. The agent modifies a single dataset-agnostic predict function and retains a change only when it improves a frozen, held-out evaluation harness. On the M5 competition benchmark, the resulting sequence of experiments reduces the seasonal-naive WRMSSE from 0.807 to 0.542 under the official 12-level dollar-weighted metric. During the run, the agent selects a global gradient-boosted model, short autoregressive lags, Tweedie loss, and zero-masking for inactive items. Its largest individual improvement comes from reconstructing the deterministic SNAP calendar signal from information available at the forecast origin, without reading the prohibited calendar table. The experiment journal also records ideas that were tested and rejected, including item-level categorical features, yearly-seasonality lags, and Poisson loss. We describe the system, its experimental trajectory, and the limits of interpreting improvements against a single empirical holdout. The results suggest that autonomous, measurement-gated iteration can be useful for forecasting model discovery, while also highlighting the need for stronger validation across windows and datasets. We release the system as an open-source package

---


### 160. [Demo: Intent-Driven Conversational Root Cause Analysis in Kubernetes Using LLMs and Dependency Graphs](https://arxiv.org/abs/2612.07373)

**<font color=#1a73e8>作者：</font>** Pedro R. Tomas, Tomás Dias, Marco Neto 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> This demo presents an end-to-end root cause analysis (RCA) framework combining multimodal analysis with an intent-driven conversational interface for Kubernetes environments. The system integrates real-time log ingestion, root cause ranking based on graph correlations and anomaly signals, and LLM-assisted reasoning to support human-in-the-loop diagnosis and operational control. Through a unified dashboard, users can inspect logs, visualise environment topology, and perform pod-level RCA without requiring Kubernetes expertise or command-line knowledge. The demonstration showcases the framework on a containerised testbed featuring OWASP Juice Shop and PostgreSQL, highlighting practical RCA workflows enabled by conversational interaction and graph-based exploration.

---


### 161. [Rethinking Agent Skill Orchestration: Do we Need to Compile Skills Before Each Execution?](https://arxiv.org/abs/2612.07398)

**<font color=#1a73e8>作者：</font>** Jiayang Yu, Jialun Zhong, Lei Zou  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> As agent skills become widely adopted, the prevailing practice is to retrieve relevant skills for each task and orchestrate them on the fly. When an agent repeatedly solves tasks of the same type, however, recompilng skills for every instance incurs extra LLM calls and latency, and discards the memory accumulated in earlier executions. Prior work compiles skills into dependency graphs or induces reusable skills from trajectories offline, yet still leaves orchestration to test time, performed anew for each task. We observe that successful executions of the same task type follow a highly consistent composition, so composition can be done once, at induction time. Building on this observation, we propose SkillRSI, which compiles an agent's skill-guided trajectories into one prefab per task type, pairing a slotted, task-level procedure with rules verified against the trajectories. At test time, the agent only selects the matching prefab and fills in its slots. Recompiling prefab-guided trajectories forms a feedback loop for skill-level recursive self-improvement without updating the backbone model. On ALFWorld, ScienceWorld, WebShop and MedCalc-Bench, SkillRSI outperforms existing methods in all evaluation settings with DeepSeek-V3.2, while taking fewer interaction steps than the strongest baseline. Prefabs compiled by a stronger model can also be reused directly by a smaller one, demonstrating cross-model distillation and the benefit of amortizing skill composition across executions.

---


### 162. [Evolutionary In-Context Learning for Classification with Large Language Models](https://arxiv.org/abs/2612.07400)

**<font color=#1a73e8>作者：</font>** Mar\'ıa Peñasco, Fernando Jiménez  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) offer an alternative approach to supervised classification through in-context learning, without requiring parameter fine-tuning. However, their predictive performance depends heavily on how the classification task is formulated and which labeled examples are provided as demonstrations. In this paper, we propose an evolutionary in-context learning framework that jointly optimizes natural language classification instructions and the selection of few-shot demonstrations. The proposed approach employs a hybrid evolutionary representation combining textual instructions and a binary vector encoding the selected demonstrations. LLM-driven semantic variation operators evolve the classification instructions, while conventional binary variation operators evolve the subset of labeled examples. To mitigate the computational cost of repeated LLM inference during the evolutionary search, fitness caching and batch classification are incorporated. Two recovery strategies are also introduced to handle invalid LLM responses. The proposed framework is evaluated on tabular classification problems using nested cross-validation and compared with seven conventional machine learning classifiers. The experimental results reveal both the potential and the current limitations of the approach, achieving competitive predictive performance in some experimental settings while remaining inferior to conventional classifiers in others. Beyond these empirical findings, this work represents a first step towards the development of evolutionary in-context learning methodologies, in which adaptation to a specific prediction task is achieved by optimizing the contextual information supplied to an LLM rather than modifying its internal parameters.

---


### 163. [PACE: Predicting Action-Critical Evidence for KV Cache Compression in GUI Agents](https://arxiv.org/abs/2612.07418)

**<font color=#1a73e8>作者：</font>** Haoxiang Lei, Weikai Xu, Yuhang Zhan 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Graphical user interface (GUI) agents powered by vision-language models use high-resolution screenshots to operate mobile, desktop, and web interfaces. The resulting long multimodal interaction histories increase key-value (KV) cache storage requirements and decoding costs, raising action latency and reducing prediction accuracy. However, existing KV cache compression methods often select entries using prefill attention and representations, which may not reflect the information needed for precise localization during action generation. Meanwhile, averaging attention over all response queries may further dilute the localization signal associated with coordinate queries. To address these challenges, we introduce PACE, a framework for Predicting Action-Critical Evidence for KV cache compression in GUI agents, which trains a prefill importance predictor using supervision from responses generated by a frozen teacher with the full KV cache, allowing KV selection to anticipate the information needed during action generation. To preserve the localization signal in this supervision, Localization-focused Supervision (LFS) assigns greater weight to coordinate queries when aggregating Joint-KV sensitivities into teacher importance scores. Experiments on five GUI benchmarks and two backbones show that PACE improves performance at low prompt token retention ratios, reaching 38.01% accuracy on ScreenSpot-Pro using UI-TARS-1.5-7B at 3% retention, exceeding the strongest evaluated baseline's 37.19% even at 10% retention.

---


### 164. [On the Limits of Synthetic Compositionality Benchmarks for Morphological Generalization](https://arxiv.org/abs/2612.07431)

**<font color=#1a73e8>作者：</font>** Kätriin Kukk, Jenny Kunz, Marco Kuhlmann  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Investigations into the ability of neural networks to generalize compositionally have led to wildly differing findings. For natural language in particular, conclusions are further complicated by the fact that most generalization research has studied datasets synthetically generated from rules. In this work, we propose a generalization benchmark derived from a natural language corpus. To test whether language models learn the meanings of symbols and can combine them in new ways, we focus on morphemes, the smallest meaningful units of words, and look at two morphologically different languages, Estonian and Swedish. We find that prior methods proposed for creating compositionality benchmarks are less effective and lead to noisier results when applied to natural language, sometimes requiring substantial modification to apply at all. We apply the proposed benchmark to gain insight into the question of whether Mixture-of-Experts models with their conditional-computation design demonstrate improved morphological generalization ability compared to dense models, as would be expected from a specialized modular system. We compare dense and MoE variants of recent state-of-the-art language model families, finding no systematic differences between the two, suggesting that architectural modularity alone does not improve morphological compositional generalization.

---


### 165. [When the Crop View Becomes Privileged: Length-Routed Teachers for High-Resolution Visual Self-Distillation](https://arxiv.org/abs/2612.07441)

**<font color=#1a73e8>作者：</font>** Jongmok Kim, Junmo Koo, Haemoon Kim 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> On-policy self-distillation (OPSD) trains a vision-language model (VLM) without rewards, by letting the same model score the student's rollouts token by token from a privileged view of the input. For high-resolution images, a crop of the queried region is a natural privileged view because it removes distracting surroundings, but we hypothesize that it also removes the spatial context some questions need. Consistent with this, we find that a crop teacher on every prompt raises accuracy on questions about one target but lowers it on HR-Bench's cross-instance questions. We therefore choose the teacher's view per prompt by the student's rollout length. Length routing sends the 35% of prompts per batch with the shortest mean rollout to the crop teacher and the rest to the full-image teacher, with no extra forward passes or labels beyond the existing boxes. On Qwen3.5-2B/4B/9B, it outperforms both full-image and crop-only training on the 8-benchmark average (+2.2 / +1.5 / +1.1 over full-image) as well as the public S2VOPD and Vision-OPD checkpoints. In training, long rollouts refer more often to regions outside the crop, and the crop teacher scores these references much lower than the full-image teacher does. Rollout length thus tells, at no extra cost, where the crop teacher can be trusted, and on 4B routing by it outperforms random selection and every other selection rule we tested.

---


### 166. [Building New York City with Agents](https://arxiv.org/abs/2612.07444)

**<font color=#1a73e8>作者：</font>** Zizhang Li, Carlos Esteves, Haochen Wang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We present an agentic framework for reconstructing real-world cities as articulated 3D digital twins with semantic parts, operable joints, carved openings and interior floors, starting from building map locations. While prior works are restricted to static surface shells or generic procedural layouts, we equip coding agents with a structured domain harness to synthesize faithful, executable 3D building programs. The harness first retrieves and grounds multi-modal data from maps, street and aerial imagery, and web facts into a specification fixing each building's coarse structure. Conditioned on this specification, the agent iteratively programs the facades, architectural elements and shapes using a hierarchical building SDK, refining with geometric and visual verifier checks. Furthermore, because scaling frontier agents across thousands of buildings is prohibitively expensive, we introduce harness evolving, which distills and merges recurring 3D structures from a small set of strong runs into tested skill functions to transfer frontier capabilities to a low-cost agent. Experimental results across thousands of city buildings demonstrate that our approach outperforms bare coding agents while scaling near-frontier accuracy and diversity across an entire urban district at a fraction of the cost.

---


### 167. [Repo2Reproduce: An Agentic System Guided by Skills and Tools for Reproducing ML Research on AMD ROCm](https://arxiv.org/abs/2612.07445)

**<font color=#1a73e8>作者：</font>** Chaitanya Manem, Pretam Ray, Gaurav Sarkar 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Reproducing a published machine-learning result requires reconstructing a scientific protocol from evidence scattered across a paper, its appendices and associated code repository, then keeping that protocol intact while adapting the software to available hardware. While developing an automated workflow with general-purpose software coding agents, we observed three recurring failures: unconstrained agents skipped or reordered reproduction stages, selected convenient repository defaults instead of the settings authors reported, and finally if there is a need to rewrite kernels and libraries for reproducing results onto a different hardware platform, the performance could remain far from the paper target even if the agent produces a functionally correct port. In this paper, we describe the design and evaluation of Repo2Reproduce, a working agentic reproduction system built at AMD and being piloted with internal AI research and engineering teams, along with the lessons we learned building it. It empowers LLM calls with purpose-built skills for scientific configuration recovery, execution repair, and result verification, together with tools for repository analysis, controlled experiment execution, and porting repositories that may have CUDA-specific kernels to ROCm, using GEAK as a specialized tool. We also created Repo2ReproduceBench, a 25-task benchmark of research papers from top AI conferences to evaluate the performance of our agent. As compared against a general-purpose coding agent, Repo2Reproduce improves the overall claimed results match rate from 52% to 84%. Additionally, we also discuss detailed case studies on selected repositories from the benchmark. We release our codebase here Repo2Reproduce

---


### 168. [Lean-Blockchain Agentic Coding: Certifying Existing Python in Lean 4](https://arxiv.org/abs/2612.07467)

**<font color=#1a73e8>作者：</font>** Leo Brunswic, Jinhua Wang, Prajakt Tagalpallewar 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> As recent results in mathematics show, Lean has become a first-class language for language-model agents, dramatically changing the economics of software certification, then enabling agentic coding as an optimisation under a constraint: agents may change the code in any way that keeps one theorem equating it with the specification. Two challenges remain: production code is not written in Lean, and certifying every optimised version of a growing system with evolving specifications is costly. We propose Lean-Blockchain Agentic Coding: each version is a block that the Lean kernel accepts with the proofs of what it changes: Re-certification stays local. We showcase it on Python 3.13 with an executable Lean specification, PySem, built iteratively on a curriculum of programs and compared to CPython. Each step derives a chain of interpreters proved semantically equivalent to PySem and benchmarked against CPython. Each correction of PySem is translated into a correction of the interpreters in a certified manner. In 41 rounds, the certified interpreter became 29.0 times faster on a fixed core of sorting and graph programs

---


### 169. [CausalNarrative: Benchmarking Counterfactual Reasoning in Large Language Models with Corresponding Rules and Narratives](https://arxiv.org/abs/2612.07472)

**<font color=#1a73e8>作者：</font>** Bowen Deng, Jingyu Yang, Daifeng Li  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Counterfactual reasoning in natural narratives requires large language models (LLMs) to identify causal mechanisms and judge whether the evidence determines a counterfactual outcome. Existing benchmarks cover diverse causal tasks and representations, but it remains unclear how expressing the same causal problem as rules or narratives affects such judgments. We introduce CausalNarrative, a benchmark of 1,000 problems derived from structural causal models and solved by exact enumeration. Each problem has one explicit rule text and three corresponding narratives, yielding 4,000 evaluation texts. Diagnostic evidence constraints and rare counterexamples distinguish logically necessary outcomes from plausible predictions. Human review finds that 92.17% of 600 sampled narratives preserve the source answer. Across three LLMs and three repeated runs, mean accuracy drops from 97.38% on explicit rules to 32.46% on narratives, while extended rules of comparable length yield 97.01% accuracy. For the evaluated models, strong rule-based counterfactual performance does not carry over to the corresponding narratives.

---


### 170. [Jev-Medical: Evaluating a System-One Model on Medical Multiple-Choice Questions](https://arxiv.org/abs/2612.07479)

**<font color=#1a73e8>作者：</font>** Xiangyu Zheng, Jiayi He, Jiaming Deng 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Medical decisions often require comparing several plausible actions for the same patient. We evaluated Jev using three benchmarks: MedMCQA (Indian medical entrance examinations), MedQA (medical licensing questions from the United States and mainland China), and GAPS-NSCLC-preview (guideline-based clinical scenarios). Jev achieved 84.9-90.2% accuracy across the three examination collections. Reordering answer options had little effect on accuracy, whereas replacing the correct option with "All other options are incorrect" reduced accuracy by 27-35 percentage points across two paired MedQA sets. Accuracy also declined for GPT-4o, GPT-6-astra, GPT-5.4, and Qwen3.8-27B under the same replacement. Across 69 GAPS lung cancer scenarios, Jev ranked at least one reference management option first in 93.04% of trials with 20 candidates and 85.80% with 30 candidates, with the remaining candidates drawn from low-similarity alternatives. Jev performed well on medical examinations and retrieved reference management options near the top of its rankings in clinical vignettes.

---


### 171. [GroundTeX: From Tagged PDF Compilation to Faithful Training Data for Document Parsing](https://arxiv.org/abs/2612.07483)

**<font color=#1a73e8>作者：</font>** Pius Horn, Janis Keuper  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Many document parsing models are trained on vast amounts of arXiv papers, yet they still tend to drop content, scramble the reading order, and garble formulas and tables when parsing scientific documents. We show that many of these errors are already present in the annotations that prior pipelines derive from the LaTeX sources, and that models fine-tuned on these annotations reproduce them. We therefore propose a more reliable way to obtain such training data, based on LaTeX's recently introduced native PDF tagging. Originally developed for accessibility and document reuse, PDF tagging records which content on each page belongs to which paragraph, formula, or table in a structure tree. We introduce GroundTeX, a fully automated pipeline that compiles LaTeX sources into tagged PDFs and extracts page-level annotations from them: content blocks with bounding boxes in reading order, with formulas in LaTeX and tables in HTML. Applying it to CC-licensed arXiv papers, we provide over 1.2 million annotated pages of training data. On GroundTeX-Bench, a new benchmark of annotation faithfulness, GroundTeX produces about 7 to 26 times fewer errors than four prior pipelines, including DocGenome and NVIDIA's NVpdftex. At every tested scale, a vision-language model performs better on the scientific test pages of olmOCR-Bench and OmniDocBench when fine-tuned on GroundTeX than on equally sized datasets from prior pipelines. Tuning on just 50,000 GroundTeX pages already yields better results than training on 250,000 pages from any other pipeline. The code, dataset, and benchmark are available at this https URL.

---


### 172. [Crossover Sketching: Creating Child Sketches from the Strokes of Their Parents](https://arxiv.org/abs/2612.07484)

**<font color=#1a73e8>作者：</font>** Arkaprabha Basu, Chaitat Utintu, Yi-Zhe Song  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Strokes do not care which object they belong to: bent a little, the strokes of a fish's fin become the antlers of a deer, and a dog's ears become its ears. Can a new object then be built entirely from strokes we already have? We introduce crossover sketching: given two or more parent sketches and a target word, we assemble a child using only copies of the parents' strokes, each bent slightly; no stroke is drawn and the parents stay untouched. Score distillation bends strokes well, but cannot tell which strokes belong to the new object, so the result stays cluttered, one parent takes over, and the parents still show through. A person sees all of this at a glance, and so does a vision--language model, so we let one referee the optimisation. Verified pruning drops a weak stroke only if the referee still sees the target without it, contrastive steering pulls the child towards the target and away from its parents, and a simple floor makes every parent contribute. On ControlSketch and Sketchy, children are recognised 30% and 43% more often than without the referee, and were rarely mistaken for a parent in a user study. The method scales to five parents and, qualitatively, to simple scenes, and because every stroke is inherited, children keep their parents' drawing style, offering a way to grow sketch datasets without drawing anything.

---


### 173. [Rate, class, and the missing conserved quantity in language models](https://arxiv.org/abs/2612.07486)

**<font color=#1a73e8>作者：</font>** Ron Yellin Bergovoy, Yaniv David, Doron Gower  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> A local rule sets a rate; a structural property sets the growth class; improving the rate never changes the class. We state this at three levels and argue that it is the shape of the wall confronting scaled language models. Over depth, the normalization scheme of a residual network decides whether activations grow exponentially, linearly or not at all; the gain sets the rate within the class. Over position, the per-step error -- what the objective controls -- sets the rate at which error accumulates, and what the model's own kernel forgets sets the class; on a finite window the class is relative to the horizon of use. Physics resolves the same tension with a conserved quantity: a label conserved exactly while everything else mixes gives long memory and bounded error at once, and for a finite chain the converse holds. We compute the three classes on the interacting-particle model of a transformer. On trained models, under pre-registered rules, an unbounded residual stream carries a perturbation 5.6-27 times further than a renormalized one, as growth of the stream, not sensitivity; a commitment made in context is at chance by ten window-hops at every size, decoder and window length tested, and its one-hop trace is mostly the model's own restatement, read back by copying. Our hypothesis is that the quantity a language model must conserve is the set of commitments already made in its context; present models carry none of it beyond one or two window-hops, and that is the baseline.

---


### 174. [JoyTwin: Acting While Thinking in Real-Time 3D Games](https://arxiv.org/abs/2612.07498)

**<font color=#1a73e8>作者：</font>** Xunlan Zhou, Chang Xu, Kaixin Wang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Vision-language models (VLMs) have demonstrated strong reasoning capabilities in turn-based interactive settings, but struggle to act in real time. In dynamic 3D games, the game state continues to evolve while the agent deliberates, often rendering its decisions outdated. We introduce JOYTWIN, an asynchronous dual-system agent that separates high-level reasoning from reactive visuomotor control. A deliberative Planner reasons about the task and formulates subgoals, while a fast multimodal Executor continuously observes and acts in the game during deliberation. The Planner can also directly interact with the game when necessary, allowing the two systems to handle complementary aspects of complex tasks. Without game-specific training, JOYTWIN outperforms the current state-of-the-art game agent VISTA, winning 20 out of 28 matchups across 20 real-time 3D games under the same deliberative backbone. Despite introducing an additional control loop, JOYTWIN reduces overall inference costs by 32.7% across the benchmark (30.8% in single-agent games and 34.6% in competitive matches).

---


### 175. [Three Types of Cost-Aware LLM Routing](https://arxiv.org/abs/2612.07500)

**<font color=#1a73e8>作者：</font>** Guannan Lai, Gelin Bian, Jun-Peng Jiang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Achieving comparable or higher levels of intelligence with fewer resources is a central goal of cost-aware artificial intelligence. Large language model (LLM) routing offers a simple and economical way to pursue this goal through dynamic model selection, exploiting heterogeneity in model capabilities and inference costs without modifying model parameters. However, existing cost-aware routing methods often address different economic needs but are described in similar terms and evaluated using similar metrics, making fair comparisons between methods difficult. Here, from an economic perspective, we identify three fundamental types of cost-aware LLM routing according to how inference resources are valued, constrained, and allocated: marginal-cost routing (MCR), individual-cost routing (ICR), and aggregate-cost routing (ACR). MCR weighs quality gains against additional costs, ICR seeks the best response quality within individual budgets, and ACR allocates a shared budget across queries to achieve the best overall response quality. We establish a unified evaluation framework that considers prediction accuracy, quality--cost trade-offs, and metrics tailored to each routing type. Through systematic experiments with eight routing methods using financial costs and estimated energy consumption, we show that methods with similar quality--cost frontiers can differ considerably in how well they meet specific cost objectives. We further characterize the mathematical properties and relationships of the three routing types, identify their conditions of equivalence, and analyze how prediction errors affect routing decisions. Our work aims to restructure the field of cost-aware LLM routing by clarifying its fundamental problems and guiding the design, selection, and evaluation of routing methods according to real-world needs.

---


### 176. [CORE-MAS: Counterfactual, Task-Aware Recoverable Memory for Collaborative LLM Agents](https://arxiv.org/abs/2612.07503)

**<font color=#1a73e8>作者：</font>** Qun Xu, Wenhao Liu  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Distributed LLM agents must retain enough evidence to complete future tasks when part of their collective memory becomes unavailable, which requires preserving complementary records and the task requirements they jointly satisfy. We formulate task-capability-recoverable collective memory (TCRM), which evaluates memory placement by the survival of sufficient evidence paths under storage budgets and access permissions. CORE-MAS implements this objective through three coordinated mechanisms: TW-Hyper represents task evidence as provenance-annotated AND/OR structures; CWRA allocates records and evidence bundles by their fault-weighted coverage gain; ECCR verifies retrieved records and performs one targeted retrieval round to recover stored evidence omitted from the initial responses. On a controlled procurement benchmark, CORE-MAS improves fault-weighted task accuracy over replication-based and task-aware baselines by 12.9--23.5 percentage points with Qwen3-4B and 13.0--28.8 points with deepseek-chat across the two evaluated budgets (no-fault plus the three amnesia conditions averaged); excluding the near-no-op compliance loss, the gain over frequency replication at the 80% budget is 21.8 / 26.0 points. At the 80% budget its estimated gains over traditional single-copy placement are 5.2 and 2.8 points; at the 100% budget its accuracy is within one point of the oracle-informed reference. Ablations identify the combined bundle and local search procedure and cross-agent recovery as the main contributors; scalability, permission controls, and two adapted real benchmarks examine how these gains depend on the storage setting and evidence representation.

---


### 177. [InterLat: Editable and Composable Reasoning Workspaces with Dependency-Driven Local Re-execution](https://arxiv.org/abs/2612.07510)

**<font color=#1a73e8>作者：</font>** Qun Xu, Wenhao Liu  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Editing a completed reasoning state is hard because a compressed trace has no addressable field: a change forces regeneration or stale values. InterLat represents reasoning as an editable node-level workspace $W=(G,Z)$. A dependency graph binds variable identity and computation order, each node stores an explicit value, and an edit re-executes only the descendants of the edited node. Values come from canonicalized text via a calibrated digit readout; operators are fitted on node truth from 300 graphs. The arithmetic layer is representation-agnostic: Qwen features, raw token embeddings, one-hot digits, and a fixed random vector all answer all 10,800 edits exactly, so the model is not required for arithmetic. On 5,400 branch graphs the edits are exact for three seeds, both edit orders, and 500 twenty-edit trajectories. Local execution pays off after the second cached edit and the fifth uncached GPU edit; private-edit speedup grows from 3.74$\times$ at 20 branches to 8.19$\times$ at 100. On Belief-R a neural instantiation reaches BREU 0.362 (copying: 0.314; rule solver: 0.506); fusion reaches 0.514 without a significant gain. On hotel bills from independent MultiWOZ utterances, with a rule front-end, learned and symbolic workspaces return identical bills and 34/48 trajectories are exact; pairing a Qwen3-1.7B field-extraction front-end with the workspace raises full-trajectory accuracy from 16/48 to 29/48 (McNemar p=0.007) and matches an 8B chain-of-thought baseline (28/48), although single-step accuracy is 158/192 versus 164/192. The symbolic executor is an oracle; the contribution is a representation-agnostic workspace with exact, width-scaling local re-execution.

---


### 178. [SpatialMem: Object-Level 3D Memory Boosts Spatial Understanding from Monocular Videos](https://arxiv.org/abs/2612.07511)

**<font color=#1a73e8>作者：</font>** You Li, Kaiwen Duan, Lingxi Xie 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Monocular reconstruction can fuse adjacent objects into one 3D candidate or fragment a single object into several candidates. We introduce SpatialMem, which uses cross-view visual evidence to resolve these identity errors and organize objects and their geometric support into a reusable 3D memory. Cross-view refinement separates connected objects and consolidates fragmented instances for explicit spatial programs and learned question answering. A trainable readout integrates object attributes and pooled appearance into a frozen vision-language model. Using up to 300 sampled RGB frames per video, SpatialMem achieves a seven-task average of 65.3% on ReVSI and leads the compared methods in counting, absolute distance, relative distance, and room area. With fixed query programs, the complete refinement pipeline improves counting MRA by 20.9 percentage points over the candidate baseline. Learned readout improves Qwen3-VL-8B exact match by 5.4 and 2.3 percentage points on SQA3D and ScanQA, respectively.

---


### 179. [UrbanAtlas: An Agentic Vision-Language Model for Spatio-Temporal Reasoning in Dynamic Urban Sensing](https://arxiv.org/abs/2612.07530)

**<font color=#1a73e8>作者：</font>** Tianhui Liu, Hetian Pang, Xin Zhang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Cities continuously evolve across space and time, yet existing urban vision-language models mainly focus on static perception, single-time socioeconomic prediction, or isolated change understanding. This leaves dynamic urban sensing, which requires jointly reasoning over locations, temporal evolution, visual perspectives, and socioeconomic signals, largely underexplored. We introduce \textbf{UrbanAtlas}, an 8B agentic vision-language model for spatio-temporal reasoning in dynamic urban sensing. We first construct a large-scale Spatio-Temporal Sensing Dataset spanning satellite, street-view, and cross-view observations, with five task families covering socioeconomic reasoning, temporal evolution, spatial localization and correspondence, spatial ordering, and auxiliary visual reasoning. We then formulate these heterogeneous tasks as an agentic reasoning process with virtual tools, enabling the model to select and execute task-relevant reasoning operations and produce structured intermediate trajectories before reaching the final answer. To optimize such reasoning behaviors, we propose a Dynamic Process-Aware reward that jointly evaluates tool use, intermediate reasoning, output structure, and answer accuracy, while dynamically allocating credit across reward components and reasoning steps. Experiments show that UrbanAtlas achieves the strongest overall performance among all evaluated models, with an accuracy of 0.608 across the 12 evaluation settings, outperforming its Qwen3-VL-8B base model by 35.9\%. UrbanAtlas further exhibits strong transfer to unseen cities and zero-shot generalization to external urban benchmarks, demonstrating the effectiveness of agentic, structured, and process-aware reasoning for dynamic urban sensing.

---


### 180. [VISTA: Efficient Multi-Teacher On-Policy Distillation for Large Language Models via Routing-Preserving Importance Sampling](https://arxiv.org/abs/2612.07534)

**<font color=#1a73e8>作者：</font>** Lingyuan Liu, Mengxiang Zhang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Multi-teacher on-policy distillation transfers complementary capabilities from domain-specialized large language model teachers into a single student. However, existing hard-routing methods supervise each trajectory with only one teacher, while exact teacher-pool aggregation requires inference cost that grows linearly with the pool size. We introduce VISTA, a routing-preserving importance-sampling framework for scalable multi-teacher on-policy distillation of large language models. VISTA formulates a domain-conditioned teacher-pool objective that retains the routed specialist as the primary supervisor while assigning a small aggregation mass to counterfactual teachers. To optimize this objective efficiently, VISTA always evaluates the routed teacher and estimates the remaining pool correction through an importance-weighted auxiliary-teacher query. By using the routed teacher as a control variate, VISTA yields a conditionally unbiased estimator of the detached exact-pool update while requiring only $(1+p)$ teacher evaluations in expectation, independent of the teacher-pool size. We further introduce a variance-adaptive proposal that allocates auxiliary-teacher queries according to historical teacher-score residuals, and establish a theoretical connection between these residuals and the directional discrepancy induced by hard routing. Experiments with three-specialist pools across three capability domains, three model families, five query probabilities, and four domain mixtures show that VISTA improves multi-domain capability integration, attaining 97.3% of exact-pool average recovery on Qwen2.5 with 1.50 versus 3 teacher evaluations per rollout.

---


### 181. [When Can You Trust a Jev Probability? Typed Decision Models as Measurements](https://arxiv.org/abs/2612.07552)

**<font color=#1a73e8>作者：</font>** Rafet Sifa, Rajkumar Ramamurthy, Tobias Deußer 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Typed decision models such as Jev answer a question about an input with a probability for each declared answer instead of text. Asked of every record in a collection, such a question becomes a probabilistic semantic predicate whose mean estimates how often a concept holds, provided it is calibrated on that collection. Many of the current models obtain the probabilities by restricting the next-token distribution of a language model to the declared answers. The reliability of these probabilities therefore depends on training and on the inputs. We study which objectives for supervised fine-tuning and reinforcement learning yield calibrated probabilities. Cross-entropy training grows overconfident as it fits the labels, and rewarding only correct answers puts all probability on one answer. Temperature scaling largely fixes calibration in both cases, but after the correctness reward, the confidence no longer separates right from wrong answers. A Brier-score term in the reward keeps most of this separation. Experiments confirm these findings. They also show that models trained with a single label per example are hardly less confident on inputs on which human annotators disagree than on clear ones, and that Jev and other decision models stay confident when the evidence is removed from the input. We conclude with requirements for using typed decisions as measurements and a list of open problems.

---


### 182. [Private in Isolation, Revealing in Sequence: Privacy Games for Multi-Turn LLM Prompts](https://arxiv.org/abs/2612.07555)

**<font color=#1a73e8>作者：</font>** Ahmad Mohammadi, Ivan Habernal  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> People interact with large language models (LLMs) across many turns about sensitive topics such as medical conditions, legal disputes, and workplace problems. Each prompt can look harmless on its own, but the prompts together often reveal a fixed secret. Existing defenses, from sensitive-word removal to formal single-turn privacy mechanisms, treat each prompt in isolation and do not bound this sequence-level leakage. We ask how much a mechanism can limit what a whole session reveals, and whether a mechanism that runs one turn at a time can get close to that limit.
We formalize this setting as fixed-secret sequential obfuscation. At each turn a mechanism releases a prompt drawn from a public candidate set. An adversary who knows the mechanism watches the whole sequence and updates its guess about the secret. The goal is to bound the privacy leakage of the whole session, not of any single prompt. We propose two mechanisms: a globally optimal mechanism whose complexity grows exponentially with the number of turns, and a sequential mechanism that optimizes one turn at a time. It stays practically deployable but is only locally optimal. We prove that its per-turn constraints still imply a lower bound on the adversary's final error over the whole session.
We test our methods on biomedical and legal question-answering tasks. The guarantee covers the mechanism's selection among public candidate prompts. The sequential mechanism keeps the Bayes-optimal adversary close to the prior floor, improves the privacy-utility tradeoff over simple rewrites and single-constraint mechanisms, and stays within a few percent of the globally optimal mechanism's utility cost.

---


### 183. [Learning an Independent Repair Agent from Counterfactual Rollouts](https://arxiv.org/abs/2612.07560)

**<font color=#1a73e8>作者：</font>** Yancheng Li, Chengzhuo Tong, Xinyang Jiang 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Language model agents operating in long-horizon environments are prone to cascading errors, where a single flawed decision can derail an entire trajectory. Existing methods often retrain the executor to improve decisions, coupling task solving with error correction. Others use auxiliary critics and verifiers to guide decisions but leave the actual repair to the same executor. In this work, we argue that error correction should be treated as an independent capability, handled by a dedicated maintenance agent rather than embedded into the executor or reduced to external scoring. To this end, we introduce the Consequence-Grounded Repair Agent (CORA), a framework for learning a repair agent from counterfactual rollouts. Working alongside an executor held fixed during online repair, the agent locates critical states, directly generates replacement actions, and anticipates how its proposed repairs will alter downstream environmental outcomes before committing to them. Supervised by paired terminal outcomes and real environmental consequences, CORA learns to distinguish genuinely beneficial repairs from superficial modifications; during deployment, a benefit- and risk-aware mechanism selectively applies interventions based on expected realizable gains and computational costs. Verified repairs can also be distilled into the executor to improve its underlying policy. Experiments across AppWorld, the Berkeley Function Calling Leaderboard (BFCL), WebArena, and OSWorld demonstrate the effectiveness of CORA in selective trajectory repair and policy improvement.

---


### 184. [Dual Encoder Vision Language Model for Transductive Zero-shot Land Usage Classification](https://arxiv.org/abs/2612.07564)

**<font color=#1a73e8>作者：</font>** Aditya Panda, Usha K H, Vivekananda Hazra 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Land use and land cover (LULC) maps describe the physical cover of the Earth's surface, such as forests, croplands, and water bodies, and how the land is used. Supervised classifiers perform well but need large annotated datasets that are costly to collect and transfer poorly across regions. Vision-language models (VLMs) such as CLIP avoid labels by matching each image to the closest textual class description, but face two obstacles in LULC classification. First, CLIP is pretrained mainly on ground-level photographs, whereas satellite tiles depict scenes from directly above. Second, zero-shot LULC classifiers usually label each tile independently, ignoring the thousands of unlabelled tiles available when a region is mapped. We propose a dual encoder based transductive zero-shot framework that addresses both. A satellite image encoder is trained contrastively to match a frozen CLIP encoder on co-located ground photographs. After training, both encoders' class scores are fused, so that the satellite image encoder contributes overhead-scene knowledge while the ground image encoder preserves CLIP's image-text alignment. Predictions are then propagated over a nearest-neighbour graph of all tiles whose strong edges require both encoders to agree, and lightweight adapters are used to reshape the features to separate difficult to classify classes. We evaluate the proposed approach on EuroSAT and BigEarthNet in both the inductive and transductive settings, where it outperforms the compared methods.

---


### 185. [Known in Latent, Lost in Decoding: The Representation--Execution Gap in Full-Duplex Speech](https://arxiv.org/abs/2612.07578)

**<font color=#1a73e8>作者：</font>** Haoyu Zhang, Jiajun Deng, Zongxian Yang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Full-duplex spoken dialogue models must continuously coordinate speaking and listening, yet current systems suffer contradictory turn-taking failures across architectures and conversational phases. Probing frozen hidden states across four paradigms (MiniCPM-o~4.5, Freeze-Omni, Moshi, and 13B Lychee-FD), we uncover a universal Representation--Execution Gap: internal activations already cleanly separate genuine turn transitions from distractions during both model and user speech, yet native decoders project this awareness into opposite execution errors. To close this gap, we introduce BRIDGE (Bidirectional Readout Interface for Duplex Gated Execution), which reads each step's frozen hidden state and temporal change via two learnable lightweight gates---a speaking gate that yields on real interruptions and shields floor-holding speech, and a listening gate that blocks bystander distractors while waking speech on turn-ends and urgent cues, passing neutral frames untouched---mapped directly to native Speak<->Listen actions. Evaluated across the full DuplexAct benchmark on all four backbones, BRIDGE consistently improves turn-taking execution, joint task accuracy, and timing alignment across both conversational halves and generalizes zero-shot to unseen pragmatic conditions.

---


### 186. [Say What You See: Interpretable Sparse Autoencoder Gating for Vision-Language Hallucination Reduction](https://arxiv.org/abs/2612.07587)

**<font color=#1a73e8>作者：</font>** Yiting Liu, Zhi-Hong Deng  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-language models hallucinate, emitting tokens whose semantics the image does not support. Existing decoding-time corrections rely on brittle contrastive signals and provide no explicit account of what the image contains. Such corrections require labeled data or an additional forward pass, leading to inefficiency, instability, and poor interpretability. We propose SaySee, a label-free single-pass approach that makes image content interpretable by training a sparse autoencoder on a frozen VLM's visual activations in a self-supervised manner. At each step, SaySee measures the coherence between the model's candidate tokens and the concepts the image actually supports before gating the output distribution toward the coherent ones. Across four recent VLMs and two generative benchmarks, SaySee consistently outperforms seven decoding-time baselines, establishing a new Pareto frontier with substantially reduced hallucination rates while also improving object coverage. By grounding the correction in individually meaningful features, SaySee makes hallucination reduction inherently interpretable, shifting the paradigm from opaque distribution contrasts to concept-level white-box adjustments.

---


### 187. [Surface Similarity Alone Is Insufficient for Simulation Fidelity: Stable Factor Alignment for Mental Health User Simulation](https://arxiv.org/abs/2612.07594)

**<font color=#1a73e8>作者：</font>** Jingkai Lin, Mingyu Chen, Xiaofen Xing 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Mental-health user simulation requires plausible responses that reflect the dialogue history, yet counseling datasets typically provide only one observed continuation. Treating this continuation as the unique target can favor incidental wording over alternative expressions of compatible affective and behavioral states. We propose Stable Factor Alignment (SFA), which discovers recurring response factors through exploratory factor analysis and screens them for cross-validated predictability from profiles and dialogue histories. The retained factors define a weighted space for ranking candidate responses against the observation and constructing preferences for iterative direct preference optimization. Blind same-history comparisons indicate that surface-divergent, factor-close responses can remain relatively plausible. On a Chinese counseling corpus, SFA improves stable-factor alignment relative to the untuned backbone. In multi-turn interactions, SFA achieves the highest mean LLM-judged responsiveness and non-repetition among the evaluated systems. Text-similarity and specificity-continuity rankings favor other systems, while SFA's general-capability benchmark scores remain close to the backbone. These results support history-predictable response structure as an alignment target for one-to-many mental-health user simulation.

---


### 188. [RuleCast: Translating Language-Model Judgments of Real-World Rules into Time Series Foundation Models](https://arxiv.org/abs/2612.07602)

**<font color=#1a73e8>作者：</font>** Xihao Piao, Zheng Chen, Yasuko Matsubara 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Reading a forecasting task, a language model can judge which real-world rules govern it: a closed store sells nothing, a running total never decreases, an electricity price moves with the published load forecast. Such judgments are often right and sometimes wrong, and a time series foundation model (TSFM) cannot be told them: it reads only numbers through a fixed interface. How can we check such judgments and translate them into the language of a frozen TSFM? We propose RuleCast, which translates these judgments (laws) into the interface of a frozen TSFM: it (1) drops every law that the history refutes, (2) translates the rest by one of three generic operators, projecting the output, re-representing the input, or adding the effect of a driving covariate, chosen per model interface, and (3) keeps a translation only if it improves a backtest that ends before the forecast period. It needs no training and at most one language-model call per task and model. RuleCast is Consistent: wherever it translates, its forecasts obey the laws that the original TSFMs break, and its projections provably never increase the quantile loss when the law holds. It is Source-agnostic: it improves all three TSFMs with laws from either of two open language models and from history statistics alone, and on 30 held-out tasks from other benchmarks it makes no task worse. It is Interface-aware: its driver operator halves the error of two univariate TSFMs on German electricity prices. It is Reliable: laws that raise the error by 19-42% when applied as stated become a gain once checked and gated. On the 100 tasks of fev-bench, with any of the three sources of laws, RuleCast lowers the average error of Chronos-2, TimesFM-2.5 and TiRex by 0.8-0.9%, 2.5-3.2% and 1.0-2.3%, by up to 52% on single tasks, and lifts the univariate TimesFM-2.5 above the covariate-reading Chronos-2 on the fev-bench leaderboard.

---


### 189. [Run Exact, Rest Compressed: Slot-Efficient Recurrent State Caching for Hybrid LLM Serving](https://arxiv.org/abs/2612.07603)

**<font color=#1a73e8>作者：</font>** Runguo Li, Dezhen Lu, Lingxiang Gao  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Hybrid language models replace most attention layers with linear-attention or state-space layers that carry a fixed-size recurrent state. In serving, this state is the scarce resource: prefix caching needs copies of it, and engines either reserve several full-precision state slots per request, which caps concurrency while memory sits idle, or compress the running state, which costs up to 11 points of reasoning accuracy. We show that this dilemma comes from giving one precision to two different uses of the state. A running state is rewritten at every token, so its rounding errors accumulate in proportion to a head's memory length; a resting state, held as a snapshot or a cached prefix, is rounded once, and we prove that the recurrence contracts this error and bounds it per output channel when the state is quantized along its value axis. StateTier therefore runs exact and rests compressed: each request owns a single fp32 running state, every resting copy is an int8 checkpoint allocated on demand, and one elastic memory pool is shared by running states, checkpoints and the KV cache. On production hybrid models from two architecture families, StateTier preserves fp32 accuracy and delivers up to 2.2x the serving throughput of the best exact configuration of SGLang, with no calibration data and no memory split to tune.

---


### 190. [Language-driven quantification of tumor-infiltrating lymphocytes in breast cancer whole-slide images](https://arxiv.org/abs/2612.07604)

**<font color=#1a73e8>作者：</font>** Michelle Stegeman, Frédérique Meeuwsen, Enrico Munari 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-language models enable image analysis through natural language prompts. Here, we developed a framework that converts digital pathology image-text similarity from a pretrained vision-language model into a continuous biomarker score using a small annotated development dataset to select natural language prompts and similarity thresholds, without fine-tuning the model or training a downstream predictor. We evaluated the framework using tumor-infiltrating lymphocyte (TIL) quantification in breast cancer across 1,140 whole-slide images from triple-negative breast cancer (TNBC) and human epidermal growth factor receptor 2 (HER2)-positive breast cancer, including 82 images with pathologist-assigned visual TIL scores for framework configuration and 1,058 images from external cohorts for validation. Prompt-derived TIL scores showed performance within the range of three previously reported supervised TIL quantification methods and moderate to strong correlations with pathologist visual TIL scores (Spearman $\rho$ = 0.70-0.75). Associations with pathological complete response after neoadjuvant therapy were cohort- and subtype-dependent, with associations observed in both TNBC and HER2-positive biopsy cohorts. In 569 TNBC surgical resections, median-dichotomized prompt-derived scores stratified groups with significantly different overall survival (log-rank p = 0.012). These findings demonstrate that pretrained vision-language representations can support quantitative TIL assessment and provide a framework that could be explored for other quantitative biomarkers.

---


### 191. [BLIP-Live-Jev: Learning Jev-Style Response Decision Controller for Proactive Streaming Video Assistance](https://arxiv.org/abs/2612.07612)

**<font color=#1a73e8>作者：</font>** Kanchana Ranasinghe, Artemis Panagopoulou, Wenting Zhao 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Proactive streaming video assistants must repeatedly decide when to speak, while avoiding premature, repetitive, or incorrect statements. Continuous monitoring is essential, but useful responses are sparse. We present BLIP-Live-Jev, a framework that separates a dedicated Jev-style response controller from a response generation model. Formulating response decisions as an LLM-based classification task combines the strengths of pretrained VLMs with the inference efficiency gained by avoiding iterative generation. We first construct a training pipeline with supervised tuning followed by RL tuning, leveraging this inference efficiency to perform whole-episode rollouts on videos up to 300 seconds long. This trains response control over complete interactions without updating the answer model. We evaluate our resulting controller model on 14 tasks across three benchmarks, achieving a strong balance between inference cost and performance. Results show improved interaction quality on long egocentric videos including state-of-the-art performance on ESTP-Bench, up to 9x faster amortized inference when integrated with a Qwen3.5 model, and up to 96% lower token usage when integrated with Gemini and OpenAI APIs. Our code and models are released publicly.

---


### 192. [SPEAR: Span-focused and Persona-Enhanced AI Text Detection](https://arxiv.org/abs/2612.07623)

**<font color=#1a73e8>作者：</font>** Alphaeus Dmonte, Shomir Wilson, Marcos Zampieri  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> The extensive use of large language models (LLMs) for writing assistance has blurred the boundary between human and AI-generated text, creating a growing challenge for robust and generalizable AI-text detection. Existing AI detection datasets include text generated by multiple LLMs using prompting strategies, yet they largely fail to reflect real-world scenarios of human-AI collaboration. To address this gap, we introduce Span-focused and Persona-Enhanced AI Recognition (SPEAR), a dataset that includes text generated with genre-specific personas, and human-AI text with span-level AI paraphrasing, simulating real-world AI-assisted writing. We use this dataset to analyze the influence of persona-enhanced and human-AI text on AI detectors, and evaluate the models on AI-text spans identification tasks. Results indicate that existing language models are ineffective at identifying AI-generated spans, and the effects of persona-enhanced and human-AI text on AI detectors vary across genres. The results highlight the importance of persona-enhanced training examples and span-level annotations in building detection models suitable for real-world AI-assisted text.

---


### 193. [VDSG: Towards Comprehensive Dense Video Caption Evaluation for Vision-Language Models via Video Directed Scene Graphs](https://arxiv.org/abs/2612.07641)

**<font color=#1a73e8>作者：</font>** Runpeng Wang, Ruibin Wang, Xinhai Zhao 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Driven by recent advances in VLMs, dense video captions have evolved to be significantly more detailed, extending beyond salient visual entities to describe complex spatio-temporal interactions and associations. However, most existing caption metrics rely heavily on text similarity or matching of decomposed semantic units, which fall short of capturing these intricate relational dynamics and leave the spatio-temporal relationships insufficiently evaluated. To explicitly benchmark the relational reasoning of VLMs, we propose leveraging Video Directed Scene Graphs (VDSGs) for caption evaluation. By modeling salient entities as nodes and their spatio-temporal interactions as directed edges, VDSGs convert implicit semantics into explicit, structural and verifiable graphs. Grounded in VDSGs, our proposed VDSGScore computes separate node- and edge-matching metrics, explicitly targeting factual content and relational fidelity, respectively. Furthermore, we introduce VDSG-Bench, a diverse multi-domain benchmark featuring human-verified VDSG ground-truth annotations across nine domains. Extensive evaluations on VDSG-Bench across state-of-the-art open- and closed-source VLMs validate that VDSGScore achieves superior alignment with human judgment, while also uncovering pervasive limitations in current VLMs regarding relational modeling---offering key insights for future model improvement.

---


### 194. [How Much Usable Scientific Knowledge Do Zero-Shot LLMs Bring? A Controlled Evaluation Protocol Applied to Tropical Cyclones](https://arxiv.org/abs/2612.07644)

**<font color=#1a73e8>作者：</font>** Xiaoning Yu, Lei Liu, Wuyang Zhang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language model (LLM) agents now sit inside scientific workflows, where they weigh tool outputs and decide which evidence to trust, yet most evaluations use baselines too weak to show what the language model itself contributes. We introduce a controlled evaluation protocol to measure how much usable scientific knowledge a zero-shot LLM brings beyond its tools. Every policy reads the same tool briefing, acts inside one bounded contract, and is evaluated on a frozen test set against static, regime-conditioned, and supervised baselines built from the same inputs. We apply it to tropical cyclone forecasting on 1,433 cycles from two held-out seasons. We find that safety comes from the contract, not the language model. Without it, 43-45% of freely generated positions land more than 2,000 km off track. Inside it, zero-shot LLMs from 7B to 120B, including a reasoning model, add no measurable skill over static combinations, and decisive prompting makes them worse. Fine-tuning the same model on prior seasons matches the supervised baseline, so case-specific skill comes from supervision, not from the zero-shot LLM. We release the briefings, reference baselines, test manifest, and code as a tropical cyclone testbed and a reusable protocol for scientific LLM agents.

---


### 195. ["The Secret Is in the Sauce": Partitioning Agent Skills to Protect Core Logic](https://arxiv.org/abs/2612.07652)

**<font color=#1a73e8>作者：</font>** Qianli Wang, Huayong Wan, Yufei Ning 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Agent Skills enable large language model (LLM) agents to reuse domain expertise, but distributing Skills exposes proprietary logic, while hosting entire Skills remotely increases seller-side computational costs. Our key insight is that a Skill's core functionalities directly realize its advertised capabilities and can be separated from auxiliary operations. We present SkillSplit, a framework that automatically partitions existing Agent Skills to protect core functionalities while preserving local execution. SkillSplit identifies core functionalities across natural-language instructions and executable scripts, derives service interfaces, and rewrites Skills to invoke protected operations on demand. Across eight task categories, two agent-model combinations, and four deployment settings, disabling core access eliminates all observed full-task completion gains and reduces aggregate subgoal scores by 39.6%. With core access enabled, SkillSplit retains 98.5% of the complete Skills' aggregate subgoal score while reducing seller-side CPU consumption in all evaluated comparisons.

---


### 196. [Minimalist Recursive Self-Improvement: Autonomous Strategy Evolution and Its Stability Limits](https://arxiv.org/abs/2612.07676)

**<font color=#1a73e8>作者：</font>** Yuxiang Lu, Dongjie Wang, Yanjie Fu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Does sustained reasoning improvement require greater complexity in training design, training compute, and inference compute? We study Qwen2.5-Math-1.5B on a fixed, predominantly K12 mathematics corpus. Scaffolded supervised self-training (ScafRSI) improves over 22 generations but slows as entropy contracts sharply. Removing external scaffolds yields MinRSI, which learns directly from the base model via binary answer verification, rank-32 LoRA, and Dr. GRPO, without supervised warm-up, distillation, or learned reward models. Across three seeds, MinRSI matches ScafRSI's mean terminal accuracy in roughly one-tenth of its reported native accelerator-hours and surpasses it after 15 generations in under 30 A100-hours per text-only lineage. Uniform sampling sustains learning. Without length rewards, MinRSI more than doubles internal token efficiency. Under a shared 3,000-token inference budget, it outperforms long-reasoning baselines and rivals official Instruct performance, surpassing it on several benchmarks. Gains across 24 external mathematical views accompany generally modest non-mathematical degradation, with domain-specific losses. Programmatic reasoning emerges as a transient behavioral scaffold: Python code generation and simulated execution follow inverted-U trajectories across three dynamic Text seeds and Uniform, as do global and conditional execution benefits across three dynamic seeds, while accuracy rises. Forking matched R5 checkpoints into live Python training sustains tool invocation and improves tool-enabled accuracy at a cost to tool-free performance. Extending one online lineage to R17 reveals a mirrored failure mode: tool invocation rises while accuracy falls in both inference modes. These findings show that sustained self-improvement can accompany reductions in complexity and that strategy utilization is not a monotonic proxy for reasoning capability.

---


### 197. [Loop2Vec: Depth-Recurrent LLMs as Reasoning Retrievers](https://arxiv.org/abs/2612.07682)

**<font color=#1a73e8>作者：</font>** Jakob Sturm, Altin Azizi, Andre Luckow 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> LLM-based retrievers still struggle with reasoning-intensive retrieval. Recent embedders address this by generating a few continuous thinking tokens before forming the embedding, laying the reasoning out along the sequence. Depth-recurrent, or looped, LLMs add computation in depth: they apply a shared block of layers several times, refining the hidden state of every token with each pass. We ask whether this loop can serve as the reasoning computation of an embedding model. To answer it, we introduce Loop2Vec, which converts looped LLMs into retrievers with two recipes: contrastive training alone, and with added trace distillation, which distills reasoning traces into the loop passes following LaSER. Under contrastive conversion, all four looped LLMs become retrievers in the range of conventional LLM-based ones, and on the three pretrained to recur, the loop survives conversion and contributes a large share of the score. On two of them (Ouro and HRM), trace distillation adds a gain, as it does for thinking tokens. Tested within one model (Ouro), loop passes and thinking tokens perform on par, and combining them adds nothing. Unlike thinking tokens, however, loop passes no longer benefit from reasoning-expanded queries. On BRIGHT, Ouro-1.4B converted with Loop2Vec performs on par with the state-of-the-art LaSER at 4B and 8B parameters with 3.70-5.34x less GPU memory, at 8-33% lower throughput. Pretrained loops thus show the potential to carry the reasoning computation of retrievers.

---


### 198. [When Teachers Follow Student Errors: Restoring Action-Level Self-Distillation](https://arxiv.org/abs/2612.07712)

**<font color=#1a73e8>作者：</font>** Lei Ye, Hao Chen, Yichen Zhang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> On-policy self-distillation uses privileged training-time information to guide agents on their own trajectories, yet the teacher must evaluate each action through reasoning already generated by the student. We identify reasoning-induced action lock-in: erroneous reasoning biases both the student's action selection and the teacher's judgment, limiting the corrective influence of that information. Our diagnostics show a much smaller teacher-student score gap at action positions than at reasoning positions, while paired prefix comparisons show that erroneous reasoning reduces the teacher's preference for the reference action. To address this problem, we propose ReActOPSD, which teaches agents both when to reconsider and how to generate an appropriate next action while retaining the existing reasoning. The first stage jointly trains reconsideration decisions and action continuations, teaching the model to follow erroneous reasoning with a reconsideration marker and a reference action. The second stage strengthens this behavior on autonomously collected trajectories: after interaction, the policy's reconsideration markers identify decisions for which the teacher receives additional local hindsight hints. The marker thus connects action recovery during interaction with targeted teacher guidance during training, without supplying hints to the policy during sampling. Experiments with fixed erroneous prefixes show improved action recovery under forced reconsideration. With Qwen2.5-1.5B, ReActOPSD reaches 90.71% success on ALFWorld, exceeding GRPO+OPSD by 20.71 percentage points. It also achieves 71.43% success on WebShop and 35.89% mean exact-match accuracy on Search-QA. Task-specific adaptations achieve 83.33% success on EmbodiedBench Navigation and a KScore of 49.23% on GenEvolve-Bench. Code is available at this https URL.

---


### 199. [The Style of Thinking: Linguistic Fingerprints of Reasoning Traces](https://arxiv.org/abs/2612.07718)

**<font color=#1a73e8>作者：</font>** Alessio Miaschi, Cristiano Ciaccio, Felice Dell'Orletta 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Reasoning models generate extended chains of thought before producing a final answer, yet little is known about how linguistic characteristics model the style of thinking. We introduce a framework to extract the linguistic fingerprints of reasoning traces produced by seven thinking LLMs across three model families and four reasoning benchmarks, using morpho-syntactic, syntactic, and lexical features. We find that models exhibit distinct linguistic styles, whose distinctiveness decreases with model scale and is negatively associated with model accuracy. Comparing successful and unsuccessful traces reveals linguistic features of reasoning style shared across models and benchmarks, including differences in trace length, discourse markers, and expressions of uncertainty. These differences are strongest at the beginning and end of the reasoning process, suggesting that the linguistic framing of a problem and the formulation of its final answer are particularly informative about reasoning success.

---


### 200. [Separating Rate from Signal in Per-Token Masking Schedules in Diffusion Language Models](https://arxiv.org/abs/2612.07723)

**<font color=#1a73e8>作者：</font>** Övgü Özdemir, Erdem Akagündüz  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Masked diffusion language models corrupt text by replacing tokens with a mask symbol, and in the standard formulation every token is masked with the same probability. Several methods make that probability depend on a per-token weight derived from a signal such as corpus frequency. Such a schedule can change three things at once: the masking rate, the spread of the weights across tokens, and which token receives which weight. Only the last carries token-level information, and reported gains have not been separated among the three. We give a protocol of three matched controls that separates them. Two practices accompany it: fixing the mean weight by construction, and a check, run before training, that the weights order tokens as intended. Using an $80$M-parameter model on WikiText-103, we apply the protocol to BERT similarity, which measures how typical a token is of its context. The BERT-weighted schedule improves test perplexity over the uniform baseline by $2.8\%$, but its weights average above one, so it also masks fewer tokens. A constant weight carrying no token-level information reproduces $79.1\%$ of the gain, and removing the mean shift while keeping the ordering leaves perplexity within seed noise of the baseline. For BERT similarity, the masking rate rather than the token-level assignment thus accounts for most of the in-domain gain, though a small assignment effect is not excluded; out of domain, $59.3\%$ of its gain on LAMBADA survives removing the mean shift. We then test two further signals at a matched masking rate. KeyBERT relevance, which measures how topical a token is, does no better than BERT similarity. The conclusion does not extend to corpus frequency: at a fixed rate and spread, frequency weights are worse than the same weights permuted, so there the assignment matters.

---


> [!TIP]
> 当前位于：**151-200**（第 4/5 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | **151-200** | [201-243](./part-05.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
