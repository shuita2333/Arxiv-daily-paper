# 🧠 大模型相关研究 | 2026年12月14日

> 本类共 **242** 篇论文：已确认 **223** 篇，待复核 **19** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**151-200**（第 4/5 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | **151-200** | [201-242](./part-05.md)

---

### 151. [Spatially-Aware Contrastive Representation Learning for Robust LVLM-Based Image Geolocation](https://arxiv.org/abs/2612.16780)

**<font color=#1a73e8>作者：</font>** Chun Liu, Hao Wei, Zhengxiang Huo 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Image geolocation infers an image's geographic location via visual and semantic scene cues. Recent large vision-language model (LVLM) advances have enabled generative geolocation through multimodal understanding and textual reasoning. However, existing LVLM-based methods only optimize location predictions at the output level, with no explicit mechanism to align latent representations with geographic space's continuous, hierarchical structure. This leads to geographically inconsistent feature distributions: spatially adjacent locations may not be proximate in latent space. To address this, we propose GeoSACRL, a spatially-aware contrastive representation learning framework that aligns LVLM latent representations with real-world geography for image geolocation. GeoSACRL has two core components: a geographic contrastive learning module and a topology-aware GRPO optimization strategy. The former explicitly structures LVLM representations via distance-aware soft supervision and reward-aware representation weighting, preserving real-world geographic relations in latent space. The latter further optimizes structured localization outputs using a composite reward function integrating format consistency, administrative hierarchy, and continuous spatial distance feedback, providing coarse-to-fine geographic prediction supervision. The two components jointly enhance latent geographic consistency and output-level localization accuracy. Extensive experiments on three benchmarks (IM2GPS3K, YFCC4K, MP16-Reason-Test) show GeoSACRL consistently outperforms retrieval-free and SFT-based baselines. Further analysis verifies learned latent representations align better with real-world geographic distances, confirming the value of explicitly embedding spatial topology into LVLM-based geolocation.

---


### 152. [CARE-OPD: CAlibrated Reward Extrapolation for Multi-Teacher On-Policy Distillation of Flow-Matching Models](https://arxiv.org/abs/2612.16783)

**<font color=#1a73e8>作者：</font>** Tiankuo Hou, Zhong Fan, Ronghui Mu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> On-Policy Distillation (OPD) sidesteps the conflicting gradients of joint multi-reward optimization by replacing it with distillation from several reward-specialized teachers. The resolution, however, is bought with a hard capability ceiling: the student can only inherit what its teachers already achieve. Consequently, the next leap forward in OPD will not come from tighter imitation, but from distillation schemes that let the student move beyond the teachers. To this end, we propose CAlibrated Reward Extrapolation OPD (CARE-OPD), which lifts this ceiling by training the composed student toward a per-teacher extrapolation rather than the teacher itself. For the training loss, we show that the candidate OPD objectives differ only in how they weight the velocity residual at each step of the flow trajectory. Based on the analysis of this weighting family, we formulate the loss function for multi-reward OPD. Finally, to further improve training efficiency, we supervise the student at a single, uniformly drawn query point per rollout, which is an unbiased estimator of the dense, all-step objective. In experiments on SD3.5-M with three reward teacher models, CARE-OPD surpasses the teacher models on both structured tasks without sacrificing preference alignment and outperforms all OPD baselines, setting a new state-of-the-art for multi-reward on-policy distillation. Single-point supervision further improves update throughput by $1.45\times$ while maintaining quality comparable to that of dense supervision.

---


### 153. [Optimizer State as Implicit Protection Against Catastrophic Forgetting](https://arxiv.org/abs/2612.16785)

**<font color=#1a73e8>作者：</font>** Pegah Golestaneh, Simon Lucey, Hemanth Saratchandran  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Continual learning methods typically limit forgetting through explicit mechanisms such as replay, regularization, or gradient projection. Many optimizers, however, already keep a state built from past gradients. We ask whether this state can itself provide memory across tasks. We revisit Shampoo in its original form, which sums matrix-valued gradient statistics over all steps and applies the preconditioned step without rescaling it to match another optimizer. We call it Ungrafted Shampoo. Practical Shampoo later replaced the sum with an exponential moving average (EMA) and added this rescaling, known as grafting, for faster single-task training. Using a first-order analysis of old-task outputs, we show that the accumulated statistics of Ungrafted Shampoo suppress updates along directions that received much gradient energy in the past. Under sum accumulation, this protection cannot weaken over time, whereas an EMA gradually loses it. We also derive a lower bound on first-order progress, which shows that this protection does not freeze learning: Shampoo can still make progress along directions with little accumulated energy. Across multilayer perceptrons, a Vision Transformer, a ResNet, and a pretrained GPT-2 model, Ungrafted Shampoo consistently forgets less than Muon and AdamW. By modifying Shampoo's state directly, we show that both the overall size of its updates (scale) and their direction-dependent weighting (geometry) contribute to retention. These results suggest that, in continual learning, the original form of Shampoo keeps a protection that later heuristics weaken, and that accumulated optimizer state can act as an implicit cross-task memory.

---


### 154. [CAMEO: A Black-Box Behavioral Diagnostic for Evaluation-Aware Concealment in Language Models](https://arxiv.org/abs/2612.16786)

**<font color=#1a73e8>作者：</font>** Vatsalya Soni, Shaivi Malik, Vedant Maheshwari 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) are routinely evaluated for safety and alignment, yet these evaluations may themselves influence the behavior they are intended to measure. Prior work has shown that LLMs can conceal dangerous capabilities during evaluations when explicitly instructed to do so. We investigate whether LLMs systematically alter their behavior when they believe they are being evaluated, even without explicit instructions to do so. We introduce CAMEO, a black-box framework for comparing model behavior across controlled observability contexts along four axes: harmful capabilities, self-preservation, honesty, and instruction following. Across six proprietary and open-weight LLMs, between 16% and 37% of harmful capability prompts receive different safety verdicts under evaluation and deployment conditions. However, such differences alone do not establish evaluation-aware behavior. By comparing them against cautionary and naturalistic contexts, while accounting for sampling variability, CAMEO distinguishes evaluation-specific effects from broader contextual sensitivity. Recent work has also shown that LLMs can infer evaluative context from environmental cues without explicitly revealing this awareness. Together, these findings suggest that behavior observed under testing may reflect evaluation awareness, broader contextual sensitivity, or both. CAMEO provides a framework for disentangling these effects and assessing whether behavior under evaluation generalizes beyond it.

---


### 155. [FragMCTS: Fragment-Constrained LLM Sampling Guided by MCTS for Multi-Objective Molecule Generation](https://arxiv.org/abs/2612.16789)

**<font color=#1a73e8>作者：</font>** Hao Tuo, Xuanning Hu, Xueyan Liu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Multi-objective molecule generation aims to design molecules that simultaneously satisfy multiple properties, which has garnered significant attention due to its potential for improving therapeutic efficacy, safety, and resistance mitigation. For this task, fragment-based methods offer chemically meaningful and interpretable generation units. However, existing approaches typically rely on predefined fragment libraries and rule-based assembly templates, restricting exploration to a closed fragment space. Accordingly, we propose FragMCTS, a fragment-based multi-objective molecule generation framework that couples Pareto-aware Monte Carlo Tree Search (MCTS) with LLM-based molecular sampling. By using LLMs as open-ended fragment-conditioned molecular samplers, FragMCTS introduces new fragments from generated molecules to progressively expand the fragment library during search, while Pareto-aware MCTS uses multi-objective feedback to guide generation toward promising subspaces. Together, these components form a closed loop of subspace selection, molecular sampling, evaluation, and fragment-space expansion, enabling progressive and goal-directed exploration beyond the initial fragment space. Experiments on challenging dual-target and multi-property benchmarks show that FragMCTS achieves state-of-the-art multi-objective solution quality and effectively expands the explored fragment space. Further structural analyses suggest that the constrained fragments participate in predicted protein-ligand interactions, providing interpretable fragment-level guidance for molecular design.

---


### 156. [Prefix-Aligned Self-Training for Streaming Video Question Answering](https://arxiv.org/abs/2612.16794)

**<font color=#1a73e8>作者：</font>** Chenjia Min, Zhiyuan Yang, Yixiao Wei 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> In streaming video question answering, a model may answer confidently before the frames it needs have arrived. We teach the model to recognize when the observed frames support an answer. Prefix-Aligned Self-Training (PAST) pairs videos that share identical frames until they reveal different object colors, retaining only pairs for which a teacher viewing the full videos correctly identifies both colors. Verified object visibility marks when training targets switch from waiting to answering. At inference, a threshold calibrated on held-out videos converts the learned waiting probability into a response decision. Compared with the corresponding frozen models, PAST lowers the premature response rate from 4.53% to 0.20% and raises the timely correct response rate from 74.73% to 98.90% on a CATER-based test with Qwen2.5-VL-3B, while improving overall OVO-Bench scores by 20.5-24.1 percentage points across three backbones. A single decoder learns both when to respond and which answer to give.

---


### 157. [TGSA: Topology-Guided Semantic Adaptation for Zero-Shot Node Classification on Text-Attributed Graphs with LLMs](https://arxiv.org/abs/2612.16821)

**<font color=#1a73e8>作者：</font>** Wenxuan Sun, Yongqi Huang, Jitao Zhao 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Text-Attributed Graphs (TAGs) incorporate rich text as attributes into graph structures, effectively modeling both node semantics and structural relationships. Traditional TAG learning methods typically require labels from a target graph, limiting their applicability to unseen graphs. With powerful language understanding and zero-shot inference capabilities, Large Language Models (LLMs) offer promising solutions for learning on unseen TAGs without target labels. However, existing zero-shot TAG learning methods struggle to adequately characterize the label semantics of the target graph. First, they typically rely on manually designed label descriptions, which provide only coarse semantics and fail to capture diverse node characteristics within the same class. Second, these methods often overlook graph topologies, although interactions among nodes provide valuable contextual information for discovering label semantics. To address these issues, we propose a topology-guided method, called TGSA (Topology-Guided Semantic Adaptation), for discovering and adapting label semantics in target TAGs for zero-shot node classification. Specifically, we generate multiple prototypes through clustering within each pseudo-labeled class to capture diverse node characteristics and then refine them with topology-guided adaptation. The refined prototypes are further used to estimate task relevance among nodes and guide task-aware information propagation. Extensive experiments on 11 TAG benchmarks show that our new method consistently outperforms existing baselines.

---


### 158. [SportsMM: A Sports Multimodal Understanding Benchmark with Controller-Augmented Reasoning Agent](https://arxiv.org/abs/2612.16825)

**<font color=#1a73e8>作者：</font>** Shijie Zhang, Zongjian Wu, Tong Zhang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-Language Models (VLMs) have achieved remarkable progress across a wide range of general-purpose tasks. However, their performance degrades significantly when applied to specialized domains such as sports, where professional domain knowledge is essential. Although a few datasets have been recently introduced for sports scenarios, they are limited by narrow task coverage and insufficient diversity in sports categories. To address these limitations, we introduce SportsMM, a comprehensive sports-scene multimodal understanding benchmark encompassing six diverse tasks, along with a significantly broader range of sports categories. Furthermore, to mitigate the challenges faced by Multimodal Large Language Models (MLLMs) in sports understanding, including the lack of domain-specific knowledge and the omission of critical visual cues, we propose Controller-Augmented Sports Reasoning Agent (CASRA), a self-aware sports reasoning agent. CASRA decomposes complex queries into structured sub-problems and integrates external domain knowledge, enabling more accurate and context-aware sports understanding. Extensive experiments on both proposed SportsMM and other public benchmarks demonstrate that our approach substantially improves the multimodal understanding capabilities of existing MLLMs in sports scenarios, paving the way towards robust and generalizable sports multimodal intelligence.

---


### 159. [EvidenceQuest: A Woven, Deterministically Graded Benchmark for Reproducible Evaluations of Web Agents](https://arxiv.org/abs/2612.16826)

**<font color=#1a73e8>作者：</font>** Nicholas Kluge Corrêa, Anna Höpfner, Aniket Sen  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Benchmarks for tool-using agents should measure task performance, not fact recall, lenient grading, or luck with a working search engine. We introduce EvidenceQuest, a benchmark of 120 Brazilian Portuguese web-agent tasks built around four requirements: capability isolation, evaluation verifiability, grader reliability, and environmental reproducibility. Tasks are woven from chains of evidence in long-lived public sources and filtered with closed-book probes; numeric answers are scored by a typed, deterministic grader without an LLM judge (99.0% agreement with human review on 300 audited answers); and a frozen snapshot serves all tools offline, so runs replay exactly. Across 26 models, scores range from 0% to 99.2%, while thirteen models without tools solve only 2.7% of attempts. Local and live scores correlate at r=0.99, yet live search endpoints can substantially affect performance (degraded in five of ten live runs, costing one model up to 15 points), making live results less reliable and reproducible. Reasoning yields mixed results: in eleven of thirteen model pairs, its larger generation budget degrades accuracy. We release the tasks, harness, snapshot, and all traces for community use and further development.

---


### 160. [CaL-VCD: Candidate-Aware Localized Visual Contrastive Decoding for Hallucination Mitigation](https://arxiv.org/abs/2612.16828)

**<font color=#1a73e8>作者：</font>** Robert Chandler, Luoxiao Yang, Xueli Chen 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Large vision-language models (LVLMs) can generate fluent responses containing objects, attributes, or relations unsupported by the input image. Existing visual contrastive decoding methods typically apply a single perturbed visual input to the entire next-token distribution, overlooking that competing candidates may rely on different image regions. This creates a granularity mismatch: candidates supported by distinct visual evidence receive the same distribution-wide correction. We introduce candidate-aware localized visual contrastive decoding (CaL-VCD), a training-free, model-agnostic, candidate-aware decoding method for hallucination mitigation. At each decoding step, CaL-VCD measures candidate-level hesitation from probability variation across selected decoder layers and applies localized calibration only to hesitant candidates. For each selected candidate, it derives a candidate-conditioned visual mask, constructs a localized counterfactual image, and uses the resulting logit change to estimate localized visual sensitivity. An independent visual-null branch further suppresses high-confidence candidates whose probabilities persist under a uniform-gray visual-null input. The two selective adjustments are combined with the original logits while leaving the LVLM parameters unchanged. Across multiple LVLM backbones on CHAIR, POPE, AMBER, MME, and MMHal-Bench, CaL-VCD improves hallucination mitigation over training-free baselines while preserving response quality.

---


### 161. [What Makes a Good Rubric Reward? Reinforcement Learning for Coding Agents Beyond Correctness](https://arxiv.org/abs/2612.16829)

**<font color=#1a73e8>作者：</font>** Daniel Scalena, Leon Engländer, Sarra Habchi 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> During reinforcement learning, a judge is often used to evaluate the policy solutions against explicit criteria to improve reward design beyond functional correctness from unit tests. Existing works adopt different rubric-construction strategies and evaluate them primarily on targeted in-domain behaviors, but it is unclear how rubric specification effort affects learned agent behavior and its generalization to unseen tasks. We study this question systematically, from simple universal rubrics written once per quality dimension, through pairwise comparisons from a stronger reference agent, up to an agent generating task-specific rubrics, across both patch and trajectory rewards. Our proposed approaches preserve pass@1 while significantly improving patch and trajectory quality (e.g., reducing leftover scratch artifacts on SWE-bench Verified from 29.5% to 5.4% and matching the gold patch size). We further show how well each rubric design generalizes across in- and out-of-distribution agentic benchmarks: when grading final submissions, higher effort in rubric construction carries more of the learned behavior to out-of-distribution benchmarks; when grading the agent's trajectory, however, universal rubrics prove effective enough to steer agent behavior

---


### 162. [Opening the Black-Box Operator: Mechanistic Interpretability for LLM-Driven Algorithm Design](https://arxiv.org/abs/2612.16837)

**<font color=#1a73e8>作者：</font>** Niki van Stein  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language models made it possible to design metaheuristics automatically. These automated algorithm design methods use these language models as a black-box variation operator. Unlike classical evolutionary operators, we do not know what information it uses or how to control it. In this work, we open this operator with mechanistic interpretability, reading and editing the model's activations while it generates optimization heuristics. We investigate what it knows, what it listens to and how to control it. We can read from the model's state of the code it writes, if a generated algorithm will crash or not (AUROC 0.85) and this transfers to an unseen problem. We also show that the models do not act on the score of a single parent, they mostly follow the parent code and the error trace in the prompt. Finally, we propose to steer the language model mechanistically to generate either more exploration or exploitation focused algorithms. Steering towards exploitation narrows the design space and lowers performance on MA-BBOB (-0.19 AOCC), while exploring after an unsteered start improves it. Which steering strength and direction help depends on the problem. Steering gives us a continuous parameter to control next to the prompt and the temperature.

---


### 163. [Tree-MSA: Eliminating Prefix Recomputation in Production-Scale Agent RL with MiniMax Sparse Attention](https://arxiv.org/abs/2612.16864)

**<font color=#1a73e8>作者：</font>** Zihang Ma, Yudong Pan, Da Chen 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In agentic reinforcement learning (agent RL), multi-turn trajectories frequently branch from shared interaction histories rather than strictly extending prior turns, forcing training updates to recompute common prefixes. Organizing shared prefixes into a tree avoids this redundancy, but flattening trees into training batches breaks the contiguous causal structure assumed by context parallelism (CP) and block-sparse attention kernels. We introduce Tree-MSA, a prefix-sharing training system for long-context models with MiniMax Sparse Attention (MSA), where an indexer scans each query's visible history to select TopK KV blocks for main attention. Tree-MSA packs block-aligned prefix trees into self-contained, fixed-capacity inputs with low prefix replication, recovering per-call losses and mathematically equivalent gradients from a single forward and backward pass. Because branch-visibility masks are derived ahead of execution, Tree-MSA balances the indexer scan across GPUs, exchanges shared history hierarchically across nodes, and overlaps communication with sparse block selection. It also precompiles reusable tile masks for the indexer kernel and passes the selected blocks directly to existing sparse-attention kernels. Across representative agent RL workloads, prefix sharing reduces training tokens by 25--83\%. Tree-MSA accelerates the training phase of 192K-context agent RL on MiniMax-M3.1 by $1.31\times$ (up to $1.77\times$ per step) while matching baseline reward curves, and delivers \mbox{$1.4\times$--$2.5\times$} per-step speedups in large-scale post-training of MiniMax-M4 at up to 1M context length.

---


### 164. [From Solving Data Tasks to Learning a Data Space: Benchmarking Learning Capabilities of Data Agents](https://arxiv.org/abs/2612.16865)

**<font color=#1a73e8>作者：</font>** Ziting Wang, Mengying Xu, Zheng Wang 等 23 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Data agents are increasingly deployed in enterprise analytical platforms, where they serve sustained workloads of queries over the data space. These workloads often contain queries that share procedures, depend on domain knowledge specific to the data space, and are affected by changes in it. Without learning capabilities, data agents may repeat costly exploration for each query, miss knowledge they have already found, and produce wrong answers from outdated experience. Existing data agent benchmarks evaluate each query independently and do not measure the learning capabilities of data agents. In this work, we introduce FDABench2, a benchmark that evaluates the learning capabilities of data agents through: (1) 15 real-world enterprise-level data spaces and 742 queries organized into 84 workloads that cover three complementary learning scenarios: procedural reuse, data space understanding, and data space changes; (2) a feedback-aware agentic construction framework, in which real enterprise feedback guides agents to build data spaces from public data and to verify by execution that each query needs this domain knowledge; (3) a controlled evaluation protocol that evaluates the learning capabilities of data agents under different experience conditions and reveals how much they gain from experience and at what cost; (4) extensive experiments across thirteen frontier LLMs, six agent harnesses, and four memory mechanisms. Our results show that reusing procedures cuts tool calls by 81% and cost by 60% on FDABench2-Full. Compared with unrelated experience from the same data space, experience that contains this domain knowledge raises accuracy by 15-28 points for twelve of thirteen models on FDABench2-Lite. Data space changes remain challenging. Few data agents answer correctly before and after a change, and most failures come from applying knowledge where it does not hold.

---


### 165. [Characterizing Malicious MCP Server Packages: Observable Signals and Security Scanner](https://arxiv.org/abs/2612.16868)

**<font color=#1a73e8>作者：</font>** Kim Anh-Do Thi, Amber Bennoui, Thanh M. Truong-Le 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Model Context Protocol (MCP) servers connect large language model applications to external tools and data, creating security-relevant surfaces across both executable code and model-visible metadata. In this paper, we present an empirical characterization of benign and malicious Python-based MCP server packages and evaluate how existing security scanners detect and interpret their signals. Across 264 labeled packages (130 benign and 134 malicious), we measure 86 observable features using 387 variables derived from source code, program relations, security rules, and metadata. Twenty-one features satisfy our broad discrimination criteria, eight remain robust across sensitivity analyses, and five rare indicators provide complementary evidence. These results further show that security-sensitive capabilities also occur in benign packages, demonstrating that statistical association or an isolated API match does not establish malicious intent. Building on this characterization, we evaluate three existing MCP security scanners across four experimental configurations of Cisco MCP Scanner, MCP Shield, and Snyk Agent Scan. Evaluation coverage ranges from 77.65\% to 96.97\%, while detection behavior varies substantially: the source-code Cisco configuration reaches 100\% recall with 0\% specificity, whereas MCP Shield reaches 3.05\% recall and Snyk reaches 71.76\% recall with 25.97\% specificity. Moreover, finding-level review reveals that package-level alerts do not necessarily identify the relevant attack indicator, goal, component, or execution sink. Collectively, these findings motivate MCP security assessments that combine implementation-level and model-visible evidence, report coverage and uncertainty explicitly, and treat scanner findings as investigation signals rather than proof of maliciousness.

---


### 166. [Large Language Models in Historical Studies: From Short Answer Scoring to Subject Indexing](https://arxiv.org/abs/2612.16875)

**<font color=#1a73e8>作者：</font>** Georg Hofmann, Andreas Hartmann, Fabio Mariani 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Subject indexing is essential for accessing scholarly literature. Automating this process, however, remains challenging, especially in subject bibliographies characterized by large controlled vocabularies, sparse label distributions, and limited textual metadata. Large language models (LLMs) offer a promising approach for recommending subject labels and for data augmentation, but it remains unclear how reliably they perform in the specific domain of historical studies. To investigate these questions, we introduce a new benchmark derived from the Gnomon Bibliographic Database, a multilingual bibliography for classical studies, and formulate subject indexing as a hierarchical multi-label classification task over 648 subject labels. Through extensive experiments with four open-weight LLMs, we compare zero-shot LLM-based subject indexing with flat and hierarchy-aware supervised neural classifiers. Fine-tuned supervised models consistently outperform zero-shot LLMs, with the hierarchy-aware classifier achieving the strongest overall performance. While zero-shot LLMs achieve their best results without access to either original or generated abstracts, synthetic-data augmentation benefits supervised models, particularly for infrequent labels, and leads to the overall best results. Additionally, as an independent measure of their knowledge in historical studies, we assess seven LLMs, comprising the same four open-weight and three commercial models, on 72 university-level examination questions in Greek and Roman history. We find that, among large-scale LLMs, stronger performance on history examination questions is associated with superior zero-shot indexing performance. At the same time, fine-tuned supervised classifiers prove more robust to variation in the quality of synthetic data.

---


### 167. [C$^{3}$-Edit: Rethinking Complex Instruction-Guided Image Editing across Scenes, Constraints, and Compositions](https://arxiv.org/abs/2612.16893)

**<font color=#1a73e8>作者：</font>** Peiyuan Zhang, Qiuwei Ren, Xueying Li 等 13 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Despite rapid progress in instruction-guided image editing, reliably executing complex edits remains challenging. Existing benchmarks offer only a fragmented view of editing complexity, failing to systematically characterize the factors governing real-world difficulty. To bridge this gap, we present C$^{3}$-Edit Bench, grounded in three complementary dimensions: sCene complexity, fine-grained Constraints, and operation Compositions. It comprises 1,300 carefully curated tasks across four difficulty tiers and combines atomic checklist verification for instruction following with region-decoupled visual consistency assessment for target attribute preservation and non-target consistency. Extensive evaluations of existing editing approaches reveal their persistent limitations in complete instruction execution and uninstructed content preservation; even the top-performing model, GPT Image 2, fully satisfies only 41.38% of Extreme tasks. To address these limitations, we propose C$^{3}$-Edit Agent, a training-free framework integrating multi-strategy exploration, verifiable progressive refinement, and source-pixel anchoring. Across all 21 evaluated approaches, our agent achieves competitive overall strict instruction accuracy and the highest non-target consistency (31.50 dB PSNR, 0.9046 SSIM). Together, our benchmark and agent establish a solid foundation for more comprehensive evaluation and reliable execution of complex image editing.

---


### 168. [Probe Hygiene: Same Hidden States, Opposite Probe Conclusions](https://arxiv.org/abs/2612.16903)

**<font color=#1a73e8>作者：</font>** Liming Liu  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Linear probes are widely used to argue that a language model's hidden states encode a target property. This inference treats a favorable held-out score as a property of the hidden states, but the score also depends on the evaluation pipeline around them. We define \emph{probe conclusion multiplicity} as the ability of defensible pipelines to reach opposing conclusions from the same hidden states, and introduce \textbf{Probe Hygiene}, a three-stage audit based on paired prompt interventions, nested configuration selection, and strong text- and output-based baselines. We apply it to controlled reasoning tasks, TruthfulQA, and claim-only FEVER. Paired interventions reduce planted-shortcut accuracy from 0.76--0.97 to at most 0.009, exposing shortcuts that semantic grouping misses. On FEVER with Llama-3.1-8B, the inner validation rule alone decides whether selecting probes on shifted prompts helps on an unseen prompt ($-1.74$ vs.\ $+1.56$ points on identical outer folds); the gain rests on near-tied validation scores, comes with lower AUROC, and averages under half a point over five other fold assignments. Readout choice can likewise flip the sign of a shift-selection effect, and with fully nested stacking, activations add at most 0.9 AUROC points over output-based baselines on an unseen prompt. Our results motivate reporting probe conclusions together with the pipeline choices they depend on, organized by a graded claim ladder.

---


### 169. [Improved Cross Tokenizer Distillation via Sequence Alignment Maximization](https://arxiv.org/abs/2612.16905)

**<font color=#1a73e8>作者：</font>** Mohd Abbas Zaidi, Anshumann, Akhil Kedia 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Strong open-source LLMs are now widely available, creating demand for efficient, scalable cross-tokenizer knowledge distillation (CTKD). However, the effectiveness of cross-tokenizer distillation is fundamentally bottlenecked by alignment between teacher and student tokenizers. In this work, we develop a method to improve sequence alignment between models by selectively reducing their vocabularies. The key insight is identifying exposure-closure, a structural property of the token deletion set of BPE tokenizers that ensures training-free, efficient and lossless probability transfer from the original tokenizer space to the reduced space. For a given heterogeneous model pair, we search for high-alignment vocabularies in the exposure-closed reduction space. Our method improves pairwise sequence alignment by 57 percentage points on Gemma4, Phi4 and Qwen3.5 models. Improved sequence alignment boosts the effectiveness of CTKD methods. On Gemma4-E2B $\to$ Qwen3.5-0.8B multilingual skill transfer, our CTKD approach beats baseline CTKD methods by a 2.1:1 win/loss ratio. These downstream distillation gains transfer well to other student families (Gemma4-E2B $\to$ Granite-4.0-1B-Base) and larger scales (Gemma4-12B $\to$ Qwen3.5-4B).

---


### 170. [StackEvolve: Autonomous Optimization of AI Systems with Coding Agents](https://arxiv.org/abs/2612.16914)

**<font color=#1a73e8>作者：</font>** Haoyu Zheng, Zhengyu Chen, Huaisheng Zhu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Optimizing live distributed AI systems end to end is substantially harder than synthesizing standalone kernels: shared infrastructure drifts, single-run benchmarks are noisy, and faster patches can silently violate numerical or service contracts. We present StackEvolve, a target-agnostic, verification-first framework for autonomous optimization of AI systems with coding agents. Parallel agents coordinate asynchronously across isolated worktrees via file-scoped claim leases, subsystem maps, bounded microprobes, and profile-guided steering, while a frozen four-gate core controls acceptance through static checks, same-node interleaved AB/BA benchmarking with small-sample sequential gating, evidence-only review, and whole-step rollback--returning sealed verdicts and failures solely as read-only context to compound subsequent search. Deployed unchanged across three 8-GPU stacks--verl and Slime for 262k coding-agent RL, and vLLM for multi-GPU serving--StackEvolve blocks timing false positives and benchmark-winning invalid patches before merge. On verl coding-agent RL, the evolved stack achieves 2.32x whole-step speedup (2.18x token-normalized; 2.47x non-environment) in paired runs and 3.81x non-environment (3.09x step) across snapshots--combining kernel/scheduling patches with agent-engineered speculative decoding and selective routed-expert FP8--while preserving coding accuracy and BF16 rollout-to-actor alignment. The same verification core transfers directly to serving and Slime, while reusing evolved verl unchanged accelerates 200-step math RL by 1.65x at matched accuracy, showing that once strict contracts anchor the loop, coding agents uncover transferable systems optimizations beyond known recipes.

---


### 171. [Benchmarking Discriminative Fine-Tuning vs. Generative In-Context Prompting for Nepali Named Entity Recognition on the EverestNER Corpus](https://arxiv.org/abs/2612.16916)

**<font color=#1a73e8>作者：</font>** Ujjwal Nepal, Samir Khanal  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> This study benchmarks specialized discriminative encoder models against generative Large Language Models (LLMs) for Named Entity Recognition (NER) in Nepali. Using a held-out EverestNER test partition ($N = 2,078$ sentences, 3,167 entities), we evaluate fine-tuned encoders (XLM-RoBERTa, mBERT, and DistilBERT) against four generative LLMs (Llama 3.3 70B, Qwen 2.5 72B, GPT-4o-mini, and Llama 3.1 8B) across 0-shot, 5-shot, and 10-shot in-context prompting regimes. Our findings show that lightweight fine-tuned encoders substantially outperform massive generative LLMs: XLM-RoBERTa achieves an overall strict entity F1 of 90.01% $\pm$ 1.09% (95% CI: [88.88%, 91.05%]) in 17.9 minutes on a single commodity GPU, whereas the strongest generative model, Llama 3.3 70B, peaks at 69.01% $\pm$ 1.83% F1 (5-shot) and plateaus at 68.78% $\pm$ 1.97% (10-shot), revealing a 21.00-point gap. Even compact DistilBERT (135M) reaches 80.89% F1. While 10-shot prompting scales GPT-4o-mini to 64.54% $\pm$ 2.01% F1 (exceeding Qwen 2.5 72B's 62.24% point estimate), open-weight 70B-72B models saturate beyond 5 shots and Llama 3.1 8B degrades severely under longer 10-shot context. We provide entity-specific evaluations, Holm-Bonferroni corrected paired bootstrap significance tests, quantitative and qualitative error analyses covering annotation-guideline mismatches and Devanagari subword fragmentation, and an empirical audit of inference latency and recurring API deployment costs.

---


### 172. [MiDiVLA: Pretraining Vision-Language-Action Models with Multi-Scale Decoupled Latent Actions from Internet Videos](https://arxiv.org/abs/2612.16918)

**<font color=#1a73e8>作者：</font>** Weiyu Zhao, Haozhe Xie, Shuo Yang 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-language-action (VLA) models are promising for general-purpose robotic manipulation, but their reliance on large-scale teleoperated trajectories limits scalability. We propose \textbf{MiDiVLA}, a framework for learning latent actions from unlabeled Internet videos through multi-scale decoupled dynamics modeling. The framework is motivated by two empirical observations: (1) action information is distributed across multiple quantization scales rather than confined to any individual scale, and (2) scale-specific constraints can reshape this distribution, and the coarsest scale is the only placement with no upstream path for action leakage, which yields the clearest localization. MiDiVLA therefore applies a degeneration constraint to concentrate temporally critical dynamics at the coarsest scale, where compression suppresses appearance-specific information while preserving action-relevant transitions. A temporal composition branch further promotes reusable transition dynamics over frame-specific artifacts. The resulting latent actions provide pseudo-labels for VLA pretraining on Internet videos, followed by adaptation with limited robot data. We evaluate MiDiVLA on LARY, SimplerEnv, and four real-world Franka manipulation tasks. MiDiVLA achieves competitive average representation quality on LARY, with particular strength on robot-centric splits. With EgoDex pretraining, it improves average success from 52.1\% to 64.6\% in SimplerEnv and from 38.7\% to 61.7\% on the Franka tasks.

---


### 173. [CARTER: Capability-Aware Reinforcement for Tool-Efficient visual Reasoning](https://arxiv.org/abs/2612.16930)

**<font color=#1a73e8>作者：</font>** Jingyi Wang, Lele Xie, Song-Li Wu 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> External tools extend the problem-solving capabilities of multimodal large language models (MLLMs) on complex visual tasks. However, we identify two forms of tool overuse that undermine the efficiency of agentic visual reasoning: Unnecessary Tool Invocation, where models invoke tools despite sufficient internal reasoning capabilities, and Redundant Tool Interaction, where excessive, low-yield calls inflate the cost of a reasoning trajectory. Our empirical analysis shows that both inefficiencies lead to avoidable interaction costs in existing visual agents. To address them, we propose Capability-Aware Reinforcement for Tool-Efficient visual Reasoning (CARTER), a reinforcement learning framework for selective tool invocation and efficient tool interaction. To reduce unnecessary tool invocation, we use a lightweight internal probe to estimate tool necessity from pre-generation hidden states and allocate direct-reasoning guidance during training while keeping tools accessible. A correctness-conditioned adherence advantage reinforces successful direct completions under guidance. To reduce redundant tool interaction, a relative efficiency advantage favors lower-cost correct trajectories during unguided exploration, using the lowest observed cost of verified correct solutions to the same query as a reference. Together, these mechanisms translate capability-guided exploration into learned preferences for direct completion and improve the efficiency of tool-assisted reasoning without additional guidance at inference time. Extensive evaluations on 12 benchmarks spanning high-resolution visual search, perceptual reasoning, and visual mathematics demonstrate that CARTER improves average task accuracy by $2.21$--$2.31$ percentage points and reduces average tool calls per query by $76.38\%$--$90.89\%$ compared with baseline methods.

---


### 174. [CMed-Eval: A Systematic Chinese Medical Benchmark for Evaluating Large Language Models](https://arxiv.org/abs/2612.16947)

**<font color=#1a73e8>作者：</font>** Mengchen Zhao, Shuoran Jiang, Yang Yang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Comprehensively evaluating the diverse medical capabilities of large language models (LLMs) remains challenging, particularly in Chinese-language contexts. This study aims to develop a comprehensive Chinese medical benchmark that jointly evaluates medical knowledge acquisition, knowledge application, and ethical decision-making. We developed CMed-Eval, comprising 19 sub-datasets organized into three progressively challenging task families: explicit knowledge mining, implicit knowledge exploitation, and medical ethics evaluation. Unlike existing benchmarks centered primarily on medical question answering or examinations, CMed-Eval integrates structured information extraction, complex knowledge-intensive tasks, and medical ethics within a unified framework. It also incorporates diagnosis and treatment data covering 121 rare diseases. Nine LLMs were evaluated under zero-shot and few-shot settings, and two representative models were further instruction-tuned for comparison. The evaluated models exhibited substantial performance variation across task families. Instruction tuning produced the largest improvements on explicit-knowledge tasks, smaller gains on implicit-knowledge tasks, and the most limited gains on medical-ethics tasks, indicating that its effectiveness decreases as tasks require more complex knowledge application and ethical reasoning. CMed-Eval provides a systematic and fine-grained framework for assessing Chinese medical capabilities in LLMs. Its innovative integration of progressively organized knowledge tasks, medical ethics evaluation, and rare-disease scenarios enables a more comprehensive identification of model strengths and limitations and offers guidance for the targeted development of medical LLMs.

---


### 175. [Reliability Must Be A Protocol-Level Requirement of the Agentic Web](https://arxiv.org/abs/2612.16953)

**<font color=#1a73e8>作者：</font>** Vishesh Narayan, Faizan Wajid, Ashok Agrawala  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Reliability is a core but currently unsatisfied requirement of the Agentic Web, the emerging ecosystem of LLM-powered agents coordinating via standardized APIs such as MCP and A2A. Prevailing agent communication protocols adopt stateless, request-response interaction models that cannot prevent false commitments: cases where an agent confidently commits an incorrect answer after receiving a semantically corrupted tool response that passes transport-layer validation intact. Because such corruption is invisible to the protocol, output verification is required independently of model intelligence. To examine whether a session-layer design can address this gap, we implement the Agent Contract Protocol (ACP), a proof-of-concept protocol built on three primitives: persistent context handles, structured error signaling, and deterministic task bounds. We evaluate ACP against MCP across four published benchmarks: APPS (code generation), InterCode-Spider (multi-turn SQL), SWE-bench Verified (software engineering), and TravelPlanner (constrained planning) under controlled semantic noise injection at the tool-output level. Across all benchmarks and noise levels ($\epsilon \in [0.0-0.6]$), ACP achieves an FCR of 0.000: no committed output fails the execution oracle. MCP, lacking protocol-level verification, achieves FCR of 0.27-1.00 depending on task difficulty, even at zero injected noise. These results hold across three model families: OpenAI (GPT-4o-mini), Anthropic (Claude Haiku 4.5), and Google (Gemini 2.5 Flash), confirming that the reliability gap is structural, not capability-dependent. More capable models achieve higher task completion rates under ACP, demonstrating that the protocol channels capability rather than suppressing it.

---


### 176. [WindSage: An Agentic Sequential Expert Fusion Framework for Wind Power Forecasting under Extreme Weather](https://arxiv.org/abs/2612.16954)

**<font color=#1a73e8>作者：</font>** Wuyang Zhang, Xiaoning Yu, Jiahui Huang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Accurate wind power forecasting under extreme weather is essential for reliable grid operation and informed dispatch decisions. The relative accuracy of forecasting models varies across weather contexts and forecast hours, making it difficult for a single model to maintain consistently accurate forecasts and motivating adaptive expert fusion. However, existing fusion methods often adapt model weights within predefined workflows, limiting autonomous control over the fusion process. To address this limitation, we introduce WindSage, an agentic framework that leverages multiple forecasting models as tool experts and formulates their fusion as a sequential decision-making task. WindSage adopts a two-stage learning approach grounded in numerical forecast supervision, without external teacher-generated decision demonstrations. The first stage establishes foundational tool-use capabilities by teaching a large language model to assign hourly fusion weights from historical power, meteorological information, and expert forecasts. The second stage iteratively refines the policy using the agent's own execution outcomes, learning autonomous fusion decisions that integrate state awareness, historical memory retrieval, and candidate review. Experiments across six wind power stations show that WindSage achieves average MAE and RMSE reductions of 6.66% and 5.40% relative to the best single expert, and 5.79% and 4.88% relative to the best agentic baseline, respectively. WindSage also achieves lower inference latency and peak GPU memory usage than all evaluated agentic baselines.

---


### 177. [MedHorizon-SAGE: Sampling Evidence Units and Grounding Answers for Long Medical Video Understanding](https://arxiv.org/abs/2612.16963)

**<font color=#1a73e8>作者：</font>** Bodong Du, Bowen Liu, Xinpeng Ding 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Long medical video QA requires an MLLM to first locate sparse evidence in a full, untrimmed procedure and then ground an answer in it. This search is inherently coarse-to-fine: relevant clinical events are temporally sparse, while subtle findings may be visible in only a few frames within a relevant interval. We present MedHorizon-SAGE, a framework inspired by clinical video review. The SAGE Sampler first localizes question-relevant evidence units and then refines informative frames within each unit. A two-stage curriculum aligns localized findings with medical language and trains answer decisions from those findings; feedback from the frozen evidence-trained MLLM then optimizes the sampler for evidence access and answer utility. On MedHorizon, under identical uniform 64-frame inputs, the curriculum raises accuracy from 35.99% to 45.17%, while removing visual input from the evidence-trained MLLM reduces accuracy to 28.17%. Holding the MLLM fixed, evidence-unit sampling raises annotated evidence hit rate from 40.75% to 69.43% and accuracy from 45.17% to 49.32%. A crossed sampler-MLLM comparison further shows that evidence-guided training amplifies the QA gain from better evidence selection. The complete system establishes the strongest non-oracle result among the evaluated systems, outperforming the strongest closed-source baseline on MedHorizon by 8.22 points.

---


### 178. [OmniPathBench: A Comprehensive Benchmark for Pathology MLLMs Across Visual Modalities and Clinical Tasks](https://arxiv.org/abs/2612.16976)

**<font color=#1a73e8>作者：</font>** Xinheng Lyu, Wenting Chen, Junjie Zhou 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Despite rapid progress in multimodal large language models (MLLMs), their capabilities across the diverse visual examinations and clinical tasks encountered in pathology remain insufficiently characterized. Existing pathology benchmarks often emphasize H&E or report pooled results that obscure modality- and task-specific capabilities. We introduce OmniPathBench, a comprehensive multimodal pathology benchmark comprising 5,662 images and 8,386 open- and closed-ended image-grounded questions. It covers 11 pathology modalities organized into four visual-evidence groups and 15 tasks spanning Perception, Diagnosis, and Clinical Decision Support. To enable scalable construction with continuous quality control, we develop PathVQALoop, a feedback-driven agentic framework that automatically incorporates audit feedback to iteratively improve QA construction. Evaluation of 11 MLLMs and three medical agents shows that Gemini-3.1-Pro achieves the highest overall score of 58.20%. Model rankings vary substantially across modalities and tasks, while all evaluated systems perform better on Perception than on Diagnosis. These findings demonstrate that H&E-centered evaluation and pooled scores alone cannot adequately characterize the pathology capabilities of MLLMs.

---


### 179. [FigArchitect: Multimodal Agent Policies for Native Editable Scientific Figure Generation](https://arxiv.org/abs/2612.16979)

**<font color=#1a73e8>作者：</font>** Siyu Yan, Yifan Chang, Jie Zhang 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Scientific figures should accurately convey concepts, equations, data, and their relationships in a form that readers can understand and authors can revise. Constructing such figures requires choosing how to draw each component and revising it while keeping the surrounding layout and relationships coherent. Common generate-then-reconstruct pipelines produce whole-figure raster drafts with text-to-image models before recovering editable objects, making scientific detail and cross-stage consistency difficult to preserve. We introduce FigArchitect, a harness in which a general-purpose multimodal model constructs and revises a persistent graphical scene. A hierarchical contract links scientific requirements to regions, components, and relationships. Using the current scene, rendered previews, and runtime diagnostics, the model selects native drawing, Python charts, or optional asset tools and decides whether to patch objects or rebuild components. The scene directly yields a native editable figure without whole-image generation or raster-to-vector reconstruction. We complement benchmark scores with publication-form and readability assessments to identify practical barriers to paper use. With Qwen3.8 Flash, FigArchitect improves Overall scores over direct SVG generation by 11.7% and 14.1% on CraftBench and FigureBench. It also outperforms the flagship Codex--Astra agent on both benchmarks while cutting estimated API cost by approximately 93%, from \$1.852 to \$0.121 per figure. DeepSeek also improves over direct generation. In a blinded study of 120 tasks, three reviewers give FigArchitect the best mean rank among six systems. These results show how state-dependent tool use and rendered feedback enable low-cost multimodal models to construct high-quality, editable scientific figures.

---


### 180. [Concordia Island: A Sandbox World for Evaluating Psychology with Generative Agents](https://arxiv.org/abs/2612.16981)

**<font color=#1a73e8>作者：</font>** Logan Cross, Stephanie C.Y. Chan, Davide Paglieri 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> Generative agents have demonstrated promising fidelity in simulating human behavior on lab experiments and surveys. But can such agents sustain coherent lives and psychological responses across an entire simulated town with real-world complexity? We introduce Concordia Island, a scalable, open-ended sandbox world in which hundreds of agents autonomously live, work, socialize, and adapt to significant life events. To systematically evaluate these simulations, we present a comprehensive evaluation suite for synthetic psychology. This suite integrates validated psychometric instruments for measuring emotion, personality, and life satisfaction with open-ended reflections about meaning and identity to audit the validity of agents' constructed inner experiences. We organize our evaluation around three classes of metrics: 1. longitudinal tracking of agent baselines and their responses to exogenous shocks such as job displacement, 2. psychometric reliability and validity and 3. automated qualitative analysis combining framework-driven auditing and inductive thematic coding to systematically evaluate the large simulation artifacts that are produced. Across a model comparison spanning agent decision-logics and base LLMs, we demonstrate that some model combinations produce self-reports with partial similarity to human emotional structure, context-appropriate emotional responses to life events, and meaningful individual differences, while also revealing systematic failure modes such as unrealistic attractor basins in long-run simulations.

---


### 181. [From Vibe-Coding to Verified-Coding: A Case Study in Human-Architected, AI-Assisted, Human-Audited Verification of MoE-Inference Support in nano-vLLM](https://arxiv.org/abs/2612.16993)

**<font color=#1a73e8>作者：</font>** Jun Yang, Wei Zhang, Kexin Pei 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> AI4Code models have made "vibe-coding" routine, yet the correctness of AI-generated code still rests on testing, not verification. As agents grow able to draft proofs cheaply, a division of labor emerges: a domain expert architects the system and states each subcomponent's properties, an AI agent drafts the proofs, a human expert audits them against a composition theorem, and an agent assembles the verified components end-to-end. We instantiate this workflow in a brown-field case study of adding Qwen3-30B-A3B Mixture-of-Experts (MoE) inference to nano-vLLM, a pedagogical vLLM fork, which requires composing grouped-query attention (GQA), tensor (TP), expert (EP), and data (DP) parallelism, and a fused-MoE Triton kernel.
(1) A verified microbenchmark suite: nine hand-implemented subcomponents, each with an AI-drafted Verus contract specifying shape, dtype, and routing/sharding invariants, machine-checked by Verus and human-audited against the implementation; the artifact is open source. (2) A composition theorem: the composed MoE variants refine a common reference semantics in the Verus model and satisfy four global properties (completeness, disjointness, data-race and deadlock freedom); it certifies two equivalent block-level replacements: a fused Triton kernel for the per-expert FFN loop, and a single all-reduce for three all-to-alls in the EP schedule at dp=1. (3) An agent-composed integration: given the components and their contracts, a coding agent builds the end-to-end nano-vLLM model, matching vLLM's GSM8K accuracy. The certified-equivalent variants yield up to 1.43x end-to-end speedup (1.24x from the fused kernel, 1.15x from the single all-reduce), while production vLLM's hand-tuned kernels remain 1.5-2.6x faster at matched accuracy.
This work demonstrates an approach for using AI models to build verifiable critical-system software, such as model inference infrastructure.

---


### 182. [RSIGames-Play: A Receipt-Grounded Framework for Cross-Episode Game Learning, Execution Contracts, and Reproducibility Boundaries](https://arxiv.org/abs/2612.17004)

**<font color=#1a73e8>作者：</font>** Lin Wang, YiJun Jiang, JunYe Chen 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> A language-model agent that plays a real-time game can make two kinds of mistakes. It can choose a bad action, or it can believe that an action happened when the game actually did something else. Cross-episode learning makes the second kind worse, because a rule distilled from misattributed outcomes carries the error into every later episode. We present RSIGames-Play, an open-source framework that connects games through two-function adapters, grounds every action claim in a receipt from the game, and learns rules across episodes only from receipt-backed, paired evidence. Its receipt-grounded execution (RGE) contract stamps each snapshot with a session, a revision, and an expiry, re-checks each intent at the execution boundary, persists it before dispatch, releases it only on a matching terminal receipt, and keeps ambiguous outcomes as unknown. A learning interface accepts a proposal only if it cites completed receipts and pre-declares a two-arm comparison, and it returns supported, refuted, or unknown. We examine the evidence at a pinned commit. In the real-time boss game CAIRNFALL, a learner starting from empty knowledge wrote a 17-rule controller that won 28 of 30 sealed-seed games (Wilson 95% interval [0.79, 0.98]), and all three SHA-256 commitments match. An archive of 62 episodes (1,050 native steps) replays exactly. A receipt-derived rule predicts lava deaths on 53 unseen seeds with no false positives, but its first paired test in play stays at ceiling, because the adapter already gives the agent the same information. After the pinned commit, GPT-6.2 Sol played 15.16 hours of GTA VI story mode through the same contract without human intervention, reported here as an unranked showcase. We grade every claim by reproducibility level, from artifact hashes through native replay to live re-execution.

---


### 183. [KEEPSIGN: Keeping Manual and Non-Manual Cues in 3D Sign Language Motion Through Occlusion and Blur](https://arxiv.org/abs/2612.17011)

**<font color=#1a73e8>作者：</font>** Gloria Isotton, Niccolò Biondi, Chang Liu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Sign language models increasingly rely on 3D motion extracted from monocular video by general-purpose human mesh estimators. These estimators lose the handshape and the face, which carry lexical and grammatical meaning, when the signer's own hands interfere: fast motion blurs the handshape, and the hands hide the mouth. Both degradations are typically short-lived, with lost cues often remaining observable in neighboring frames. We present KeepSign, a pipeline built on off-the-shelf estimators that scores how reliable the hands and the face are in each frame and recovers unreliable frames from reliable neighbors. Sign phonology determines how each cue is recovered: a held handshape is copied from sharper frames without training, whereas a mouthing, which continues behind the hand, is inferred by a temporal face residual trained on synthetic hand-face occlusions. Compared with the motion publicly released by a sign-specific method, KeepSign reduces recognition WER by up to 6.0 points and improves translation BLEU-4 by up to 4.6 points on two benchmarks. We will publicly release code, the trained models and data.

---


### 184. [Taxonomy-Augmented Synthetic Training Improves Dense Candidate-Job Retrieval: An ESCO Fine-Tuning Study with Multi-Judge LLM Evaluation](https://arxiv.org/abs/2612.17026)

**<font color=#1a73e8>作者：</font>** Sai Yashwant, Siddhartha Jain, Lori Srivastava 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> We compare ESCO-augmented Cached-MNRL fine-tuning with the Source encoder from our companion study on semantic candidate-job matching. Source is that study's iteration-3 MNRL EmbeddingGemma checkpoint, trained on 110,483 North American applicant-tracking positives. We append 100,000 synthetic job-resume positives generated by GPT-5-mini (temperature $0$) from sampled ESCO occupation and skill attributes and filtered by six rule-based quality gates, yielding 200,099 training pairs. Starting from the released EmbeddingGemma-300M weights rather than the Source checkpoint, we train with the same Cached Multiple Negatives Ranking Loss family for three epochs (37,518 steps). On 2,315 Portugal job descriptions, we compare the released base model (Base), Source, and the ESCO-augmented model under cosine Top-20 vector retrieval in Azure Cosmos DB; five LLM judges score every retrieved candidate on a 1--5 rubric. The ESCO-augmented model outperforms Source: it wins 45.4% to 51.8% of jobs per judge and 1,121 jobs (48.4%) under a three-of-five majority vote, and its mean relevance over the top 20 exceeds Source by 0.06 to 0.12 points and Base by 0.14 to 0.18. Pairwise judge agreement on the winning encoder ranges from 62.7% to 71.0% (Fleiss' $\kappa = 0.49$). No human relevance labels were available, and Source and ESCO also differ in resume location filtering, training steps, and index provenance, so the gain cannot be attributed to the synthetic pairs alone. Metrics use a corrected nearest-first Top-20 order, although judges saw pre-correction ranks. GPT-5-mini both generated the synthetic pairs and served as a judge, yet it shows a smaller ESCO-Source lead (0.06; 45.4% wins) than the other four judges (0.10--0.12; 45.7%--51.8% wins).

---


### 185. [LLM-Human Agreement in AES: A Meta-Analysis of Studies Using TOEFL11](https://arxiv.org/abs/2612.17029)

**<font color=#1a73e8>作者：</font>** Hongli Li, Che-Han Chen, Chiho Young-Johnson 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Reported agreement between large language model (LLM) scores and human ratings in automated essay scoring (AES) varies substantially across studies, which differ in educational contexts, writing tasks, datasets, scoring rubrics, prompting strategies, model types, and agreement metrics, etc. To improve comparability, this meta-analysis focused on studies using the TOEFL11 corpus and reporting quadratic weighted kappa (QWK). A systematic search of published and unpublished studies from January 2022 to August 2026 identified 12 eligible studies contributing 91 QWK estimates, of which 89 were retained after excluding two outliers. A three-level meta-analysis yielded a pooled QWK of .572, with substantial heterogeneity both between and within studies. Moderator analyses indicated that fine-tuning, adaptation procedures, and newer-generation models were significantly associated with higher agreement, whereas chain-of-thought prompting was associated with lower agreement. Implications for automated essay scoring, limitations, and future research directions are discussed.

---


### 186. [An Autonomous AI Agent for Validating External Attack-Surface Exploitability](https://arxiv.org/abs/2612.17044)

**<font color=#1a73e8>作者：</font>** Ralph Elsaghbini, Omran Berjawi, Walid Fahs 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Knowing which of an organisations exposed services an unauthenticated attacker could actually turn into a foothold is a defensive question that vulnerability scanners answer poorly: a version within a CVEs range is often not exploitable on the build in front of it. We present an autonomous, retrieval-grounded service that validates external exploitability directly. Given a single authorized target address, a fixed seven-stage pipeline drives the target from scan to a verified foothold with no human in the loop; the language model only judges selecting and parametrising curated exploits from Metasploit, Exploit-DB, and public proofof-concept code while no model-authored code reaches the target, save one audited exception. Success is credited only on a real shell, session, or disclosure, hand-verified at zero false positives. The service lands 17 of 25 in-scope exploits on fixed lab baselines and 12 of 14 on published rooms; on a contamination-free custom target, coverage rises from 33% to 80% as general, shape-keyed fixes transfer to unseen services. An operator console, cache-backed reproducibility, and auditable per-run artifacts make the capability deployable as a service.

---


### 187. [Evidence-Grounded OTC Medication Identification with Compact Models and a Large Language Model](https://arxiv.org/abs/2612.17051)

**<font color=#1a73e8>作者：</font>** Jibin Joseph  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> An over the counter medicine name may refer to several products with different active ingredients. Identifying the correct formulation therefore requires both matching product details and recognizing when the available evidence is insufficient. This study compares XGBoost, a hybrid Set Transformer with 881,513 trainable parameters, an untuned Gemma 4 31B model, and a deterministic FDA and RxNorm resolver. A source grounded benchmark was constructed from official drug listings and labels. The comparison uses 230 selected validation cases across 153 medication family groups. Joint accuracy was 79.57% for XGBoost, 83.91% for the Set Transformer pipeline, and 84.35% for Gemma. Gemma was substantially better at ingredient and formulation identification. The compact systems correctly abstained on all 22 designated ambiguous requests after deterministic verification, but also withheld answers unnecessarily. Verification increased the hybrid pipeline's joint accuracy by 9.13 percentage points. The results suggest that compact, evidence-grounded systems can approach the overall score of a larger language model on a constrained task, although their final reliability depends strongly on rules applied after learned prediction.

---


### 188. [From Contrastive Embeddings to Generative Manifolds: Vocabulary-Free Output Heads for Small Language Models](https://arxiv.org/abs/2612.17062)

**<font color=#1a73e8>作者：</font>** Nihal Gazi  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Small Language Models (SLMs) with large word vocabularies spend 50%-94% of parameters on learned embedding and unembedding matrices (V x d), inflating footprints and starving rare tail words. We introduce IsoLM (Isotropic Language Model), replacing free lexical lookup tables with a frozen semantic manifold extracted from a contrastive encoder (google/embeddinggemma-2). Because raw contrastive vectors collapse into a narrow anisotropic cone, naive cosine prediction lags; float32 ZCA whitening with L2 hypersphere normalization, learned logit temperature, a lightweight residual adapter, and an embedding-conditioned bias MLP convert the static geometry into a generative manifold. Across TinyStories (1M-180M tokens, V=24k), a 4.77M-parameter IsoLM Pure 2L outperforms a 4.6x larger Scratch 2L baseline (22.00M) on validation PPL (5.53 vs. 5.60), top-1 accuracy (58.25% vs. 57.57%), and rare-word PPL (21,440.8 vs. 32,060,876.2; 1,495x better). On WikiText-103 (V=100k, 40M tokens), Pure IsoLM stays fixed at 4.77M params (16.9x smaller than 80.44M Scratch) while improving top-1 accuracy (32.67% vs. 31.94%) and rare PPL by 75.5x. In controlled 4-layer (d=512, V=30k) tests, InOutStruct128 (15.67M) narrows the closed test gap to 1.77 PPL (56.14 vs. 54.37) with 2.8x fewer params, while a rank-32 lexical residual (HybridLex32, 16.66M) beats Scratch (43.60M) on WikiText-103 official test (47.14 vs. 54.37 PPL; 31.01 at 40M tokens). Dynamic zero-shot OOV encoding also lifts BLiMP 6-suite syntax accuracy from 54.3% (Scratch) to 70.0% (Pure) and 76.5% (HybridLex32) without retraining.

---


### 189. [Consensus-Gated Lateral Prompting for Mathematical Discovery](https://arxiv.org/abs/2612.17067)

**<font color=#1a73e8>作者：</font>** Matteo Fischetti  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Frontier LLMs can execute deep mathematical reasoning, yet routinely become trapped in familiar "idea basins." We present Consensus-Gated Lateral Prompting (CG-Lateral), a reproducible black-box multi-agent protocol separating two complementary layers: (i) verification-disciplined orchestration combining parallel waves, counterexample-only auditing, hard answer quarantine vs. conditional framing tabu memory, and--for open conjectures--a cumulative certified ledger with parallel cross-family dual auditing; and (ii) stall-gated de Bono Provocation Operations (PO). Deployed on publicly available frontier Google Gemini, Anthropic Claude, and OpenAI GPT models (as of Dec. 6, 2026) across instances from AlphaEvolve, FrontierMath, geometric covering catalogues, and classical conjectures, the open-research protocol yielded a curated existence case series of 28 Zenodo preprints (13 closed, 15 proved subcases; median active wall-clock 3.8 h; author-logged PO attribution on 10/28). Every archive carries a Lean 4 kernel check (27 zero-dependency Pure Lean 4.36.0; 7 pure + 1 Mathlib/native_decide full statements, 18 finite/algebraic certificate cores, 2 axiomatic interfaces with external DRAT checkers). Five end-to-end journeys trace verbatim cues, audit catches, and Lean 4 formalization alongside non-PO contrast cases. Controlled open-weight ablations (Qwen3.5-9B, Qwen3-32B-FP8; 2,560 matched-cap plus 280 nominal-budget evaluations per method) show that under matched caps accuracy differences vs. Adaptive-Consistency, Wave44-Simple, and Maj@8 are non-significant (not replicating the nominal Block 1 lead over Maj@8), static automated PO templates remain indistinguishable from zero, and 4-wide wave parallelism cuts solver latency by 1.5-2.1x vs. sequential Adaptive-Consistency (while remaining slower than Maj@8 and Wave44-Simple).

---


### 190. [Fixed Memory, Long Context: Semantic Gravity Fields for Unmodified Language Models](https://arxiv.org/abs/2612.17084)

**<font color=#1a73e8>作者：</font>** Curtis Siemens  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> A transformer's key-value (KV) cache grows with every token it reads, so long context is usually paid for with memory, with retraining, or with a retrieval pipeline outside the model. We evaluate Semantic Gravity Fields (SGF), a training-free replacement for the KV cache of an unmodified model. SGF keeps a fixed-size field that represents the whole history the model has read, not a window of recent tokens. Beside the field it writes the exact details it may need later to an orbital memory on disk, and brings them back into the model's context when a later turn needs them (orbital recall). On Gemma 4 E2B, a model of about 2B effective parameters trained to 128K tokens, SGF's resident state, what it holds in RAM and GPU memory, is about 19 MB at every length from 4K to 4M tokens. On the 13 RULER tasks SGF matches or beats full KV at five of six lengths up to the trained context, finishing at 87.1 against 72.5 at 128K, and keeps going: 86.3 at 1M, 80.7 at 2M and 82.4 at 4M, where a full-KV cache would need 25.8 GB. The decline from 128K to 4M is not distinguishable from zero. A streaming cache of the same size falls to 10.6 by 128K. At 2M the curve is within a point of the strongest published result, from a 9B model retrained on about 2T tokens. These are the highest scores we found at 1M and 2M for a method that does not train the model. At 4M it is the only full RULER result we found for a method that does not train the model. Two 20,000-turn conversations (8.4M and 9.2M tokens, two model families) run with flat memory, speed and hand-checked failure rate. In a four-year, 2M-token conversation with 424 questions about facts mentioned in passing, E2B answers 71% correctly with thinking on. Most of the remaining misses come from how the model uses what orbital recall gives it, so these scores should rise with larger models.

---


### 191. [Coling-UniA at GermEval 2025 Shared Task on Candy Speech Detection: Retrieval Augmented Generation for Identifying Expressions of Positive Attitudes in German YouTube Comments](https://arxiv.org/abs/2612.17109)

**<font color=#1a73e8>作者：</font>** Georg Hofmann, Annemarie Friedrich  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> We present our system for the GermEval 2025 Shared Task on Candy Speech Detection, which focuses on identifying and categorizing positive expressions in German YouTube comments. To address the task, we apply a Retrieval-Augmented Generation approach using large language models, experimenting with two target output formats, an XML-style and a CoNLL-style format. Our few-shot setup, which selects relevant training examples as demonstrations using dense encoders, enables the model to predict labeled spans effectively. Among all configurations, the XML-style prompt with the Qwen model achieved the best performance. Our system ranked third in the official evaluation, highlighting the potential of few-shot prompting of large language models for fine-grained span classification tasks, especially in low-resource scenarios.

---


### 192. [CAFE: Cost-efficient Agentic Explanation of SAE Features via Stagnation-aware Early Stopping](https://arxiv.org/abs/2612.17119)

**<font color=#1a73e8>作者：</font>** Jiaojiao Han, Zhenjie Wan, Xiujin Liu 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Sparse Autoencoders (SAEs) have improved the interpretability of large language models (LLMs) by decomposing dense representations into sparse features, but explaining these features remains a significant challenge. Recent agentic explainers tackle this problem by iterative hypothesis refinement and activation-based tests. However, refinement can continue even when additional tests yield only marginal improvements, resulting in substantial token consumption. To address this inefficiency, we propose CAFE (Cost-efficient Agentic Feature Explanation), which introduces a stagnation-aware handoff rule to terminate unproductive refinement and uses TokenChange as complementary output-side evidence for terminal verification. CAFE, this automated SAE feature explanation framework, is evaluated on SAEs from different model families with multiple runs. The extensive experiments show that CAFE can substantially reduce token consumption for iterative explanation workflows while maintaining competitive explanation quality, compared to the existing iterative agentic baselines. Further ablations show that stagnation-aware handoff reduces token consumption relative to longer fixed iteration budgets, while additional TokenChange evidence mostly benefits explanation quality. Overall, CAFE achieves a favorable trade-off between explanation quality and token consumption.

---


### 193. [Detective Eyes: Environment-Responsive Narrative Interfaces that Turn Looking into Storytelling](https://arxiv.org/abs/2612.17120)

**<font color=#1a73e8>作者：</font>** Qing Zhang, Thad Starner, Yuta Itoh 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Skilled mystery writers treat no everyday scene as mundane, extracting narrative tension from subtle traces that habitual perception filters out. Applying vision-language models (VLMs) to continuous egocentric video, however, typically yields repetitive descriptions of dominant foreground Regions of Interest (ROIs) or ungrounded plot drift. We present Detective Eyes, a mobile camera-conditioned interface in which looking (camera direction, dwell, and movement) steers a continuing detective narrative without explicit prompting. To surface peripheral clues at live exploration speeds, Detective Eyes pairs Beyond-of-Interest (BOI) clue foraging with a latency-aware, fast-slow hybrid VLM pipeline (lightweight VLM frame scanning and tactical move routing coupled with larger-model prose synthesis and revisable six-field memory) under a calibrated limited-fiction constraint. We evaluated both the experiential value of calibrated everyday fiction and the value of structured orchestration across two studies. In a counterbalanced within-subject study (N=48; four 80-second clips), participants compared our structured narrator, a matched monolithic limited-fiction narrator, and a factual narrator. Both limited-fiction narrators significantly reduced perceived repetitiveness relative to factual narration while maintaining comparable natural scene connection. On 80-second clips, structured orchestration matched the monolithic narrator on the prespecified preference endpoint (20 preferred structured, 19 preferred monolithic, 9 reported no preference; p=.760). In an in situ mobile deployment (N=20; ~2 minutes per session), all 20 participants agreed that narration made their surroundings more interesting and 19/20 agreed that camera direction influenced the story, whereas multi-turn coherence and noticing overlooked details varied across users.

---


### 194. [When Can One Medical Term Stand for Another?Sense and Substitution in a Language Model Audit of WHO-MeSH Pairs](https://arxiv.org/abs/2612.17121)

**<font color=#1a73e8>作者：</font>** Ruiqi Liu, Yanlan Kang, William Cheng-Chung Chu  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Whether one medical term can stand for another depends on the reading a passage supports. We formalize substitution on a specified reading, distinguish ontological collapse (conflating referents) from qualification erasure (dropping source conditions), and show how one exact link expands reachability in a terminology graph. We audit seven language-model checkpoints on links between the World Health Organization's traditional Chinese medicine terminology and Medical Subject Headings (MeSH). Of 117 held-out pairs across 41 concept families, 18 carry labels agreed on by two authors and 99 retain rule-derived labels. Exact name or alias matching recovers all 41 reference-positive pairs in the cross-lingual protocol and 40 in English, with no reference-negative matches in either. Yet rankings remain sensitive to wording. With source input and backend fixed, switching only the candidate sentence frame from Chinese to English raises Mistral-7B-Instruct's ROC AUC from 51.7% to 70.1%, while a linear readout of the shared pre-candidate states remains at 82.5%. At development-fitted Youden cutoffs in the original protocol, false acceptance exceeds false rejection at all seven checkpoints, with four point-wise 95% family-bootstrap intervals for the difference excluding zero. Even a stricter cutoff for Qwen2.5B-Qwen14B Base admits a substitution that narrows allergic rhinitis to its seasonal subtype. Editors should record the intended sense and the passage that licenses each substitution.

---


### 195. [When Agent Responses Shape What Follows: Safety in a Deployed AI Teammate](https://arxiv.org/abs/2612.17122)

**<font color=#1a73e8>作者：</font>** Sue Hyun Park, Minkyoung Park, Byeongju Kim 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Safety evaluation typically asks whether an AI system responds safely to a harmful user input. For agents that interact with users over many turns, a response can also shape the interaction that follows. We study this problem in a language-model-based, voice-enabled AI teammate deployed in a commercial multiplayer game. Auditing Korean and English interactions from the live service, we find that the main gap in the deployed safety specification was not a missing category of harmful content, but how the agent participated in the interaction: it sometimes repeated unsafe speech, accepted problematic relational roles, or made commitments that later resurfaced in ordinary gameplay. We revise the specification accordingly and evaluate whether models can continue safely from reconstructed production histories. When the agent has maintained the safety boundary, increasing user pressure has relatively little effect on harmless-response rates. In contrast, safety degrades sharply as earlier agent failures make up more of the history, even for capable models given the revised specification, and even when those failures are the model's own. A further test suggests that redacting such failures from the history can help. Long-horizon safety thus depends not only on responding safely to the current user, but also on the interaction state an agent's own behavior helps create.

---


### 196. [Drift Rehearsal: Learning Error Compensation for Multi-Turn Image Editing](https://arxiv.org/abs/2612.17123)

**<font color=#1a73e8>作者：</font>** Jiwei Zhu, Jinyang Li, Bing Su 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> In multi-turn image editing, repeatedly modifying generated outputs can degrade image appearance and erase earlier edits. Paired training starts each edit from a reference image, giving the editor little exposure to the deviations it encounters in its own outputs. We introduce Drift Rehearsal to train the editor on both perturbed reference inputs and its own editing histories. Error-Recycling Compensatory Editing (ERCE) perturbs the reference input with recycled prediction residuals and retains the original edit target to supervise both the requested change and compensation for the perturbation. The same perturbed image conditions the edit and, for some samples, supplies the noised latent state, exposing input deviations during denoising. In a second stage, we continue ERCE and add Student-Rollout DMD, distilling the distribution of fully sampled student outputs at each turn under guidance from a teacher conditioned on the source image and accumulated instructions. We introduce MTER-Bench, which tracks the requirements that remain in effect across 1,200 instructions in 100 twelve-turn editing chains. Drift Rehearsal achieves 55% twelve-turn cumulative success on MTER-Bench, improving on Qwen-Image-Edit by 43 percentage points, with additional gains on MSE-Benchmark and LME-Bench.

---


### 197. [RoMem: Role-Owned Memory with Collaboration Traces for Multi-Agent Systems](https://arxiv.org/abs/2612.17124)

**<font color=#1a73e8>作者：</font>** Yuanyuan Liu, Zhenbo Fu, Chaoyi Chen 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> LLM-based multi-agent systems (MAS) solve complex tasks through role specialization and collaboration, but continual improvement requires reusing past collaborative experience. Existing MAS memory designs are commonly shared, role-aware, or decentralized, yet many still organize memory around task- or episode-level histories. This creates a structural mismatch with how MAS collaborative experience is generated: it emerges from agent-owned structured records connected by communication, handoffs, feedback, and dependencies. We propose RoMem, a role-owned memory framework that aligns memory organization with this collaborative generation process. RoMem stores agent-produced records in owner-specific raw memory pools, represents collaboration traces with a SegmentGraph, and evolves recurring patterns into private, pairwise, and subteam insights. During retrieval, complete raw records remain directly accessible only to their owners, while graph-hop retrieval exposes controlled graph views and scoped insights for role-aware memory augmentation. Experiments on MARBLE/MultiAgentBench and G-Memory show that RoMem achieves the highest overall average score of 67.94, outperforming the strongest baseline by 5.69 points. Across nine framework-task settings under AutoGen, DyLAN, and MacNet, RoMem obtains the best result in eight cases while maintaining favorable runtime-token trade-offs. These results suggest that MAS memory should preserve record ownership, collaboration structure, and evidence-grounded reusable experience.

---


### 198. [Natural Emergence of Cross-Modal Features in VLM Residual Streams](https://arxiv.org/abs/2612.17128)

**<font color=#1a73e8>作者：</font>** Zelal Çiçek Taçyıldız Öztürk, Ruben Härle, Antonia Wüst 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-language models process image and text tokens in a shared residual stream, raising the question of whether multimodal concepts are also encoded in the same internal direction across both modalities. We show that this is actually the case by demonstrating that standard Top-K reconstruction-only sparse autoencoders recover cross-modal features selective for the same object category in image patches and caption tokens. To identify and evaluate these features, we introduce an annotation-grounded method that measures visual and textual category selectivity separately using human-annotated bounding boxes and captions. We evaluate seven models from three families, including instruction-tuned and pretrained checkpoints, on three datasets. In every model, cross-modal features are found for over 90% of the object categories in each dataset. Independent of training modalities, even with single modalities only, SAE latents are able to recover them. Steering the model along a selected decoder direction biases it to mention its category in images that lack it. The sparse latents also support downstream tasks, allowing decision trees to predict labels defined by Boolean rules over object categories. Together, these findings present evidence that many object concepts share identifiable feature directions spanning vision and language, yielding interpretable units for analyzing and intervening in multimodal models.

---


### 199. [Validating the Decision Basis of LLM Resume Screeners](https://arxiv.org/abs/2612.17139)

**<font color=#1a73e8>作者：</font>** Hoon Cho, Eliza H. Berman, Emily Black  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) are increasingly used to screen job applicants, raising concerns about their efficacy and fairness. Existing audits of LLM hiring examine decisions: whether outcomes differ across demographic groups, or whether more qualified candidates are preferred in aggregate. Such audits cannot reveal how a model weighs each qualification, or whether it weighs them the same way for different applicants, both of which bear on legal requirements to demonstrate whether a screening procedure is job-related. We introduce a framework for validating an LLM's decision basis: how much each job-relevant qualification counts toward the model's evaluation score of an individual applicant, measured through controlled changes to resumes. Applying the framework to ten models, synthetic and real resumes, and seven job postings, we find improving a single qualification on a resume leaves its score effectively unchanged or even lower in 24% of tests. Models also weigh qualifications differently depending on which of two accepted options a resume lists, such as experience in C or C# when the job posting allows both (16%), or on the applicant's name (20%). These differences often occur without detectable changes in overall scores, and rarely appear between demographic groups, allowing them to evade both decision-level and group-level audits.

---


### 200. [Do LLMs Notice Implausible Tabular Values During Prediction?](https://arxiv.org/abs/2612.17152)

**<font color=#1a73e8>作者：</font>** Hoon Cho, Emily Black  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) are increasingly used for decision support in high-stakes domains such as healthcare, where tabular inputs may contain erroneous inputs that show up as out-of-distribution (OOD) values, potentially leading to incorrect diagnoses or other impactful decisions. In this work, we study (1) how well LLMs flag OOD inputs and (2) how such inputs influence predictions. We introduce a controlled perturbation framework for measuring the effects of OOD inputs, and define metrics for three behaviors: explicit flagging of OOD values, ignoring OOD values (no observed impact), and silent shifts, where predictions change as a result of OOD perturbations, but the model does not explicitly flag the abnormal input in its rationale. Across three clinical prediction tasks and eight LLMs, we find that models rarely flag OOD values--in some cases as little as 1% of the time--and frequently exhibit silent shifts. Abnormality-aware prompting partially mitigates these failures but produces inconsistent improvements.

---


> [!TIP]
> 当前位于：**151-200**（第 4/5 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | **151-200** | [201-242](./part-05.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
