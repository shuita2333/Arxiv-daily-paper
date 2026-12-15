# 🧠 大模型相关研究 | 2026年12月16日

> 本类共 **486** 篇论文：已确认 **455** 篇，待复核 **31** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**51-100**（第 2/10 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | **51-100** | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-486](./part-10.md)

---

### 51. [OpenOCRv2 Technical Report: Towards the 2.0 Era of Open-Source General OCR Systems](https://arxiv.org/abs/2612.19433)

**<font color=#1a73e8>作者：</font>** Xingsong Ye, Yongkun Du, Yuchen Su 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Practical optical character recognition (OCR) should return both the text in an image and its location accurately and efficiently across scenes, documents, and languages. General vision-language models (VLMs) can hallucinate text, struggle with text localization, and are difficult to deploy on edge devices. Dedicated OCR systems such as the first-generation OpenOCR read text more efficiently but remain limited by their model capabilities. General OCR should support multiple recognition paradigms, cover more languages, and maintain high accuracy and fast inference. Achieving these goals requires scalable data construction and efficient task-specific models to advance together. We develop OpenOCRv2, which combines advances in text detection and recognition with a large-scale automated data engine based on heterogeneous model predictions. The data engine aligns the predictions of three heterogeneous annotators at the text-instance level, selects consensus transcriptions while retaining valid text regions, and turns 12M+ diverse images into 60M+ recognition crops and 8M+ detection images. Adding existing open-source data brings the totals to 9M+ detection images and 90M+ recognition crops. OpenOCRv2 pairs a compact 9M-parameter low-rank contour detector with a 37M-parameter autoregressive (AR) recognizer or a 22M-parameter connectionist temporal classification (CTC) recognizer, both based on a strong visual encoder. We compare OpenOCRv2 with eight dedicated OCR systems and seven VLMs on 35 tasks covering end-to-end text spotting, multilingual text reading, short-text and full-page OCR, text grounding, and counting. The AR pipeline ranks among the top three on 29 tasks in the dedicated OCR comparison. With fewer than 50M parameters per pipeline, OpenOCRv2 achieves state-of-the-art general OCR performance while maintaining inference speed comparable to leading systems.

---


### 52. [One Model, Two Verdicts: When GRPO Sharpens and When It Expands, Measured Against Exact Luck Baselines](https://arxiv.org/abs/2612.19439)

**<font color=#1a73e8>作者：</font>** Zhenhao Zhang, Hancen Fan, Xinyi Yang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Reinforcement learning with verifiable rewards raises a model's pass@1; whether it also raises pass@k at large k, and so expands what the model can solve, is disputed. We test this question where the alternatives can be made exact. On Countdown, with one model (Qwen3-0.6B), one split, one GRPO recipe and two output formats, we compute exact target-blind chance curves, pair every trained model against the identically decoded base with simultaneous bands over k at n = 2048 samples per problem, and treat training seeds as replicates. Two verdicts result. With answer-only outputs, GRPO collapses onto one answer per problem: pass@1 rises from 0.025 to 0.117 and the base is certified ahead from k = 18 on, in every seed and checkpoint. With a reasoning prompt, the same recipe lifts the whole curve (pass@1 from 0.166 to 0.422; pass@1024 from 0.743 to 0.862), certified ahead at every k up to 1024 against the base at either decoding temperature. In both formats, what changes is how a sample is spent: the reasoning policy tries more candidates and answers only after a verified hit; the answer-only policy keeps one better-informed guess. A sampler that never reads the target overtakes both models from k = 512 at the default decoding, so a large-k gain counts as capability only against such a curve. Each verdict is bounded by the base's decoding, the token budget and training time.

---


### 53. [The Anatomy of AI-Assisted Mathematical Discovery: What Works, What Fails, and Why](https://arxiv.org/abs/2612.19445)

**<font color=#1a73e8>作者：</font>** Tuyen Tran, Raffay Hamid  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> AI systems now produce proofs of celebrated conjectures, yet such results come from the strongest systems, some unreleased, on prominent problems. They do not show how often publicly available agents improve a field's open problems, which ones will yield, or why the rest resist. We address this gap with a prospective audit in which two publicly available frontier coding agents, Claude Code with Opus 5.5 and Codex with GPT-6.1 Sol, tried to improve entries sampled at random from thirteen public tables of best-known constructions in nine areas of mathematics. Every result was checked exactly by programs and compared with the newest public records. First, the agents set 388 new records. With one 90-minute session on each of 1,796 entries, they improved 34% of the least-studied entries and 10% of the most-studied ones, but none of 50 classic benchmarks chosen in advance, and sessions of 12 to 24 hours improved only one well-studied entry. Second, success was predictable. Predictions fixed before the runs ranked two batches of 240 random open entries from the code tables with AUC 0.83 and 0.84, driven mainly by how far a record is from its proven bound and from the trend of its neighbouring entries. Third, runs that succeeded chose a known algebraic structure early, checked candidates exactly from the start and repaired the result locally. Runs that failed stalled at records that may already be optimal, stayed close to standard constructions, or lacked a needed tool or idea. Finally, in longer runs the agents broke long-standing records: a 73-vertex graph of maximum degree 5 and diameter 3 that beats a record from 1998, and ways to multiply seven shapes of small matrices with fewer multiplications than previously known. These results show predictable progress where records leave room for improvement, and a frontier on well-studied entries that resists more effort.

---


### 54. [The Commitment Tail: Do In-Flight LLM Requests Need Rescue When an Edge Digital Twin Goes Stale?](https://arxiv.org/abs/2612.19471)

**<font color=#1a73e8>作者：</font>** Tharun Kumar Korine Palli, Shilpa Golla  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Roadside and edge GPUs can serve large language model (LLM) queries for vehicles and IoT devices, with a cloud GPU for overflow. A digital twin of the edge can decide which requests the edge admits. An admitted request holds the edge GPU for its whole decode, so when another job slows the GPU, rebuilding the twin repairs only later decisions. The requests already committed to the edge form what this paper calls the commitment tail. This paper (1) splits the extra service-level objective (SLO) misses after a slowdown into in-flight, detection-delay and recovery cohorts against a paired run without the slowdown, (2) adds a rescue that moves running edge requests to the cloud at each slowdown alarm, chosen by expected SLO gain per cloud dollar within a budget, and (3) evaluates both on three days of the Azure LLM inference trace with latency profiles measured on a laptop GPU, a server GPU slice and a cloud GPU. On the server edge, no request in flight at the slowdown gained an extra SLO miss in any of 18 runs, although up to 38 were in flight. At load 1, requests admitted before the slowdown alarm gained 18.8 extra misses per run, and edge requests still running at the alarm held only 3.4 of them, so the twin rescue moved no request at any budget. The twin rebuilt on alarms came within 0.8 points of cloud-only attainment at 9.8% lower cost and beat greedy admission by 3.7 points in all eight seeds. On the laptop edge greedy matched it at 5% lower cost.

---


### 55. [Just Redefine the Portal: Freeing Agent Context Management from Prefix-Cache Awareness](https://arxiv.org/abs/2612.19499)

**<font color=#1a73e8>作者：</font>** Ruoling Qi, Yirui Liu, Xuaner Wu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Multi-turn LLM agents rely on context management for concise prompts and prefix caching for KV-cache reuse. However, editing historical prompts breaks prefix matching and triggers recomputation, forcing prefix-aware heuristics that retain irrelevant context---hurting quality and inflating memory.
We present \portal, a serving protocol and prefix-caching system built around a stateless, token-level \textit{visibility control} primitive: the harness sends the unchanged prompt with a binary visibility sequence, while the engine preserves prefix reuse and attends only over visible tokens. \portal co-designs this interface with a shared two-color radix tree for compatibility with existing primitives, introduces a pool-scoped \texttt{view\_req\_to\_token} table for FlashAttention-3 and CUDA-Graph execution over paged KV caches, and decouples GPU HBM eviction from radix-tree deletion for visibility-aware cache management. Evaluated in SGLang under existing context policies across four models and real traces, \portal sustains $\sim$98\% cache hit rates with comparable or higher pass rates, cuts uncached prefill by 63.3\%--86.0\%, and speeds up serving by 1.60$\times$--2.45$\times$ over re-prefill (1.62$\times$--18.12$\times$ over AKV) with $<$0.6\% TPOT overhead.

---


### 56. [Understanding Complementarity Among Process Reward Models](https://arxiv.org/abs/2612.19505)

**<font color=#1a73e8>作者：</font>** Xungang Gu, Ming Liu, Gang Li 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Process reward models (PRMs) score intermediate steps of LLM reasoning, yet different designs are usually studied separately, leaving their relationships and potential gains from fusion unclear. We present a unified study of PRM complementarity and fusion: we organize the design space along four dimensions, instantiate nine representative PRMs on one frozen policy, and evaluate them on shared candidate pools for medical multiple-choice reasoning. The PRMs reach similar selection accuracy but behave differently in how they rank candidates, where they place their signal, and which aggregator they favor; they are complementary, erring on substantially different questions and each recovering many of the others' failures. To guide the design of complementary PRMs, we relate this error overlap to differences in supervision and scoring objectives, and find that it follows how the PRMs are constructed. We systematically compare learned and training-free fusion at the step and trajectory levels across different PRM combinations. On MedQA, learned step-level fusion of the Correctness and Progress PRMs performs best, reaching 0.730 accuracy, 2.3 points above the stronger member. With the MedQA PRMs frozen, adapting only the fuser reaches 0.670 on PubMedQA, versus 0.590 for the stronger member and 0.601 without adaptation; on MATH-500, fusing two public math PRMs reaches 0.817 versus 0.804 for the stronger one. Code: this https URL

---


### 57. [Patch-Shuffle Counterfactual Distillation for Visual Reasoning](https://arxiv.org/abs/2612.19506)

**<font color=#1a73e8>作者：</font>** Yihao Quan, Jiang Liu, Ximeng Sun 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multimodal on-policy distillation (OPD) provides fine-grained, token-level teacher guidance on student-generated reasoning responses. To target guidance that explicitly depends on visual evidence, previous methods contrast teacher predictions on original inputs against negative views created by masking or downsampling. However, these negatives mainly probe evidence availability and can miss signals for spatial relations and visual composition. We introduce Patch-Shuffle Counterfactual Distillation (PSCD), which constructs a negative visual view by shuffling patches within the teacher's evidence crop. This preserves local visual content within each patch while disrupting overall spatial and structural arrangement. At each student-generated prefix, PSCD compares the frozen teacher's predictions on the intact and shuffled crops. It applies the patch-shuffle tilt only where it aligns with the intact teacher's correction, forming a student-anchored distillation target. Experiments on two Qwen3.5 model scales show gains in spatial and compositional reasoning alongside improved fine-grained visual understanding. Among the evaluated Qwen3.5-4B-based methods, PSCD leads on almost all six spatial benchmarks and outperforms the strongest baseline on compositional understanding benchmarks.

---


### 58. [Mind and Moral Status Attribution in Large Language Models](https://arxiv.org/abs/2612.19509)

**<font color=#1a73e8>作者：</font>** Rachel C. Metzgar, Geoff Keeling, Winnie Street  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Mind attribution--ascribing capacities such as consciousness, emotion, and agency to an entity--shapes human moral judgment. As LLMs increasingly mediate consequential decisions, their "folk psychology" of mind matters if, as in humans, it informs their moral judgments. Across four experiments with 34 instruction-tuned LLMs, we investigate the structure of mind attribution, its representational basis, and its causal relationship to moral-status judgment. In Experiment 1, adapting Gray, Gray, and Wegner's (2007) mind-perception survey, we show that LLMs inherit the relational map of human mind perception, with a bias toward Agency over Experience. In Experiment 2, representational similarity analysis of hidden states elicited by the non-evaluative prompt "Think about {entity}" shows that this map is spontaneously evoked when an entity appears in a prompt. In Experiment 3, using Gray et al.'s moral judgment survey, we find that the degree of mind a model attributes to an entity predicts its moral judgments, with Gray's human dissociation appearing as a directional tendency. Experiment 4 establishes a causal link by ablating the subspace encoding mind perception and measuring disruption to mind and moral judgments of novel entities relative to unrelated judgments. At each model's best-fitting subspace, 10 of 34 models show high mind selectivity (mind judgments disrupted more than control judgments in at least 6 of 8 comparisons), and across models, the mind selectivity of the intervention predicts its disruption of moral judgment (r = 0.40 among the most mind-selective models; r = 0.51 for a single subspace fit on an expanded set of 120 entities). Taken together, LLMs inherit the relational geometry of human mind perception, deploy it spontaneously when thinking about an entity, and use it when deciding who deserves protection or blame.

---


### 59. [From Scenes to Semantics: PersianClevr for Bilingual 3D Visual Reasoning](https://arxiv.org/abs/2612.19511)

**<font color=#1a73e8>作者：</font>** Kianoosh Vadaei, Melika Shirian, Arshia Hemmat 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision--language models (VLMs) have made rapid progress on 2D visual reasoning, yet robust three-dimensional (3D) understanding and multilingual generalisation (particularly in Persian) remain underexplored. To address this gap, we introduce PersianClevr, a bilingual (English--Persian) benchmark targeting 3D scene understanding across five reasoning skills: attribute identification, counting, comparison, spatial relationships, and logical operations. PersianClevr is constructed by unifying CLEVR, Super-CLEVR, and ClevrTex; we synthesize missing question--answer pairs for ClevrTex with an instruction-tuned vision LLM and categorise items using an automated pipeline, then translate and balance the full set to yield parallel English--Persian splits. We outline evaluation protocols that test instructed VLMs in zero-shot and in-context learning settings, and include standard text metrics (BLEU, METEOR, ROUGE) for assessing translation quality alongside task accuracy. Together, these components provide a controlled, multilingual testbed for diagnosing compositional and spatial reasoning in 3D. We present baseline experiments and analyses to chart current strengths and failure modes, explicitly positioning PersianClevr as an evaluation resource for 3D-aware, multilingual VLMs rather than a new modeling technique.
Dataset: this https URL

---


### 60. [Auditable vision language model consensus for citywide property condition monitoring](https://arxiv.org/abs/2612.19513)

**<font color=#1a73e8>作者：</font>** Hossein ZareMehrjerdi, Aditya Balu, Anuprit Minhas 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Property-condition surveys guide urban inspection and investment but are costly to repeat. With the City of Des Moines, we develop an auditable workflow in which three vision-language models independently apply the municipal rubric to street-level images. Each model returns a score, visible evidence and a rationale, which staff can audit against the image. We accept consensus assessments for monitoring and route disagreements to human review. In over 1,200 benchmark images, unanimous decisions covered 70.0% of properties experts rated healthy or unhealthy with 96.3% accuracy. We deployed the workflow on 66,701 residential properties citywide. The models agreed on 64.2%, and the remaining 23,902 form a staff review queue with an audit log. Aggregated to 181 block groups, model scores correlated with the City's 2022 survey ($r = 0.73$; 99% within one condition band). We envision cities worldwide using this workflow to track neighborhood change and evaluate investments.

---


### 61. [Martelo-1: A Small Decision Model for Brazilian Portuguese](https://arxiv.org/abs/2612.19516)

**<font color=#1a73e8>作者：</font>** Fabrício Carraro, Hugo Abonizio, Rodolfo Joel Zevallos  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Decision models provide an alternative to generative language models for tasks whose answers come from a fixed set of options. Their ability to perform new tasks without task-specific fine-tuning makes them particularly appealing for languages such as Brazilian Portuguese, where labelled resources are less abundant than in English. However, their zero-shot performance and competitiveness against task-specific classifiers remain underexplored in these settings. We introduce Martelo-1, an open 4.2B-parameter decision model for Brazilian Portuguese that scores options directly from next-token probabilities. We fine-tune S5-nano on 214,778 examples using programmatic labels, teacher model predictions, and human annotations. Across 11 Portuguese test sets, Martelo-1 achieves 75.6% mean accuracy, 4.0 percentage points ahead of the best other decision model of its size. It ranks second among 28 models, behind only a 27B dense model. Its lead within its size class persists on official acts published after its training-data cutoff. On four of nine tasks, task-specific classifiers need about 45 to 2,400 labelled examples to surpass Martelo-1. On the other five, none does so even with all available labels. Ablations show little gain from human-labelled data alone, with most gains coming from the programmatic and teacher labels, averaging across training seeds, and interpolation with the base model. We release Martelo-1 and its inference server under Apache 2.0 at this https URL.

---


### 62. [Specializing Language Models for Cyber Threat Intelligence Synthesis via AI-Driven Preference Optimization](https://arxiv.org/abs/2612.19522)

**<font color=#1a73e8>作者：</font>** Bai Chien Kao, Amin Hass, Benjamin Glen McCarty  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> This paper introduces a novel CTI-Agent designed for private and expert-aligned intelligence synthesis. We propose a multi-scale Direct Preference Optimization (DPO) framework that integrates privacy-preserving techniques with AI-driven preference learning to enhance the synthesis of specialized intelligence data. Our approach addresses the challenges of maintaining data confidentiality while ensuring that the generated outputs align closely with domain expertise. We evaluated a three-stage pipeline (DAPT, SFT, DPO) across 8B (Llama3), 20B (GPT-OSS), and 70B (Primus) scales, with full DAPT+SFT+DPO applied to the 8B and 20B models, while Primus-70B served as an SFT-only high-parameter baseline, to construct an expert-aligned intelligence synthesis model. Experiments employed GPT-5.1 as the AI Judge to evaluate output quality across multiple dimensions. Results demonstrate that a DPO-aligned mid-sized private model (20B) can approach the performance of frontier models such as GPT-5.4, achieving expert-level CTI synthesis while maintaining full data sovereignty.

---


### 63. [Symbolic Harness: A Topology-Agnostic Derive-and-Reason Framework for Analog Design](https://arxiv.org/abs/2612.19545)

**<font color=#1a73e8>作者：</font>** Mingzhen Li, Yao Lai, Bo Li 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Analog circuit design is a reasoning-intensive process that requires designers to analyze circuit behavior. Large language models (LLMs) have advanced analog design automation, but existing methods face a fundamental trade-off: simulation-driven approaches can be applied across topologies but lack analytical reasoning, whereas knowledge-retrieval approaches support analytical reasoning but rely on manually constructed rules or previously documented knowledge. A general reasoning framework must instead derive analytical knowledge directly from the circuit. This paper presents Symbolic Harness, a topology-agnostic framework for analog design reasoning. It uses a symbolic engine to derive analytical equations from netlists and compiles them into a reasoning-oriented intermediate representation (IR) that explicitly exposes behavioral roles and controllable parameter dependencies. LLMs reason over this structured IR to generate verifiable design actions. Across eight LLMs and 30 operational amplifier topologies, Symbolic Harness achieves a 92.5% design success rate under deterministic validation, versus 50.4% with numerical feedback, and 65.4% with retrieval. Beyond pass rate, it yields higher-quality designs and explanations that better match verified circuit behavior, with repeated runs confirming strong robustness across diverse LLMs.

---


### 64. [Towards Empathetic AI: MITI-Guided Evaluation of Large Language Models for Motivational Interviewing](https://arxiv.org/abs/2612.19552)

**<font color=#1a73e8>作者：</font>** Vivek Kumar, Amlan Basu, Pushpraj Singh Rajawat 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Motivational Interviewing (MI) is an evidence-based counseling approach in which client response patterns through Change Talk (CT), Sustain Talk (ST) and Neutral Talk (NT) reflect the important indicators of the therapeutic session. While prior work has largely focused on utterance-level behavioral coding, session-level CT/ST/NT identification remains underexplored due to the complexity in interpreting ambivalence, therapist influence and behavioral shifts across full MI sessions. This paper introduces \textbf{AnnoMI-STaR}, a session-level expert-annotated MI dataset derived from AnnoMI, containing original MI sessions and corresponding LLM-generated MI sessions, all annotated for CT/ST/NT using a Motivational Interviewing Treatment Integrity (MITI)-informed, Motivational Interviewing Skills Code (MISC)-aligned protocol. Inter-annotator agreement (IAA) on a shared pool of 15 sessions yielded Fleiss's kappa = 0.58$, confirming the task is difficult but reliably annotatable. Using this resource, we address two questions: whether LLM-generated MI sessions preserve the motivational orientation of their source MI sessions, and whether contemporary LLMs can approximate expert session-level annotations under session-only and quality-grounded (cues) prompting conditions. Preservation analysis across 97 training sessions shows that Gemini preserves orientation in 82.5% of cases while ChatGPT preserves only 54.6\%, revealing model-specific motivational drift. In annotation experiments on a test set comprised of 34 sessions, the best LLM F1-score reaches 49.80 (Grok-3), and providing MI quality as contextual grounding does not consistently improve performance. In several models, cues as a source of domain knowledge degrade agreement, pointing to shortcut reasoning rather than deeper motivational understanding.

---


### 65. [A Multi-Agent Prover-Verifier Framework for Root Cause Analysis in Semiconductor Manufacturing](https://arxiv.org/abs/2612.19555)

**<font color=#1a73e8>作者：</font>** Koushik Ghosh, Avishek Arora, Crispin Velez 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Root Cause Analysis (RCA) in semiconductor manufacturing is a time-critical process: engineers must trace a downstream yield or metrology excursion back to the upstream tool and sensor that caused it, across many process steps and large volumes of equipment telemetry. Single-pass Large Language Models (LLMs) can reason over such data, but they are prone to logical hallucinations during multi-step reasoning, degrade when long telemetry fills their context, and cannot verify their own conclusions.
This paper introduces a Multi-Agent Prover-Verifier Framework for automated RCA, inspired by interactive proof systems and built with the Google Agent Development Kit (ADK). A Prover agent formulates a root-cause hypothesis from equipment telemetry and checks it with code it generates and executes. An independent Verifier agent re-tests the hypothesis against the raw telemetry with deterministic statistical tools (ANOVA, control charts, correlation analysis and chi-square tests) and classifies it as Accept, Reject or Challenge, returning challenged hypotheses to the Prover for refinement. We evaluate the framework on a synthetic benchmark of 1,000 lots (182 with an injected root cause) across seven process steps and 55 equipment sensors. With Gemini 3.1 Pro as both Prover and Verifier, the framework is correct on 99.2% of the 1,000 cases for the tool and 98.9% for the sensor, with no false alarms on the 818 nominal lots. In the 182 cases with an injected root cause, it identifies the faulty tool in 95.6% and the faulty sensor in 94.0%, compared with 94.5% and 87.9% for the same model as a single-pass baseline. Gemini 3.5 Flash reaches 94.0% and 70.9% (single-pass: 91.8% and 56.6%), and Gemma 4 reaches 61.5% and 51.6% (single-pass: 41.8% and 38.5%). Every conclusion is recorded with the Verifier's test outputs, giving process engineers an auditable trail to review before acting.

---


### 66. [AIMS-Matter: An AI Agent for First-Principles Calculations in Materials Science](https://arxiv.org/abs/2612.19557)

**<font color=#1a73e8>作者：</font>** Bin Shao, Xinyue Zhang, Huan Li 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> We present AIMS-Matter, an AI agent that lets researchers use natural language to set up and run first-principles calculations. A large language model interprets user requests and plans workflows. AIMS-Matter then calls specialized tools to build atomic structures, prepare and check input files, manage cluster jobs, and analyze results. Researchers can use these tools individually or combine them in an end-to-end workflow. Currently, AIMS-Matter supports foundational electronic-structure calculations alongside three active research domains---catalysis, defects, and lattice dynamics. We illustrate these workflows with three examples: band-structure calculations for bulk silicon, hydrogen adsorption on Pt(111), and calculations of silicon phonons and lattice thermal conductivity. AIMS-Matter automates routine setup, execution, and analysis while allowing researchers to specify the physical model and trace reported results back to the underlying calculations. By connecting reusable tools for first-principles calculations, AIMS-Matter aims to serve as computational infrastructure for materials research.

---


### 67. [RACE: Reliability-Aware Clinical Evidence Collaboration for Longitudinal Radiology Report Generation](https://arxiv.org/abs/2612.19564)

**<font color=#1a73e8>作者：</font>** Qingqing Gao, Yijian Fan, Tengfei Liu 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Radiology report generation (RRG) aims to produce clinically accurate diagnostic descriptions from medical images. In longitudinal RRG, a key challenge is not only to model current abnormalities and their temporal evolution, but also to reliably transfer multimodal clinical evidence to a large language model (LLM). Existing methods mainly focus on longitudinal evidence extraction and fusion, while overlooking the heterogeneous reliability of disease-specific evidence. Moreover, discrete disease predictions used for explicit clinical guidance may compress fine-grained pathological and temporal information and propagate uncertain predictions into unsupported statements. To address these limitations, we propose RACE, a reliability-aware representation-level interface for longitudinal RRG. RACE extracts complementary disease-state and disease-progression evidence, independently estimates the predictive reliability of the two evidence streams, and constructs a structured clinical prefix that attenuates low-reliability content while preserving fine-grained clinical semantics. A reliability-weighted evidence-report consistency objective further aligns report-side semantics with trustworthy evidence, providing complementary control over evidence injection and semantic preservation. Experiments demonstrate that RACE achieves superior clinical efficacy while maintaining competitive language generation performance.

---


### 68. [Evidence-Gated Lifecycle Decision Framework for LoRA Adapter Ecosystems](https://arxiv.org/abs/2612.19570)

**<font color=#1a73e8>作者：</font>** Joyita Chakraborty, Arpita Kundu, Ashutosh Kumar 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Enterprise deployments of large language models accumulate LoRA adapters across domains, tasks, and clients. Without lifecycle management, these ecosystems become redundant, costly to serve and evaluate, and mismatched to changing workloads. We propose an Evidence-Gated Lifecycle Decision Framework that recommends CREATE, MERGE, RETIRE, SPLIT, or KEEP. Usage, capability overlap, and drift nominate actions; changes are authorized only if the counterfactual configuration passes per-capability quality-retention gates. Operational cost is considered afterward. Overlap is measured by evaluating every adapter on every capability. Drift is separated into input, output, and quality signals and calibrated against resampling variability. We evaluate four LoRA adapters on Qwen3.5-0.8B across seven capabilities, using a 1,640-example reference workload and an independently curated 500-example comparison workload (8,560 predictions). Cross-evaluation reveals complementary specialists in math (accuracy 0.5160), SynQA (F1 0.6948), and tool calling (AST accuracy 0.8040); three capabilities fall below the quality floors for every adapter. Input and output shifts in paraphrase QA and output shifts in SynQA exceed resampling variability (p = 0.0002). A fixed-threshold SQL alert is driven by one sparse bin (p = 0.035), and no quality score declines significantly. Low usage nominates one adapter for retirement, but it fails replacement gates; the framework returns KEEP despite retirement's lower modeled cost. Cosine similarity of effective weight updates identifies the pair sharing training data but does not reflect functional closeness or replaceability. Results demonstrate an auditable decision layer that blocks cost-attractive, quality-harmful changes. Usage and timing are simulated; production logs, drift attribution, SPLIT candidates, and automated execution with rollback remain future work.

---


### 69. [A Constraint-Aware Decision Framework for Resource-Efficient SLM Fine-Tuning](https://arxiv.org/abs/2612.19580)

**<font color=#1a73e8>作者：</font>** Arpita Kundu, Joyita Chakraborty, Ashutosh Kumar 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Organisations increasingly specialise small language models (SLMs) for domain tasks, but before any training they must decide whether to fine-tune at all, which adaptation method to use, which base model to adapt and which hyperparameters to train with. Existing work answers these questions separately, often needs to train or evaluate every candidate, and checks GPU memory only after the choices are made, so infeasible recommendations surface as out-of-memory failures. We formulate SLM specialisation as one constrained decision and solve it with a knowledge-based procedure in four stages that follow the order of the decisions. A need analysis derives a task profile from the task description and the data and decides whether fine-tuning is warranted; ordered rules over the label signal, data volume, number of tasks and infrastructure choose the method; a recommender over an automatically built model catalogue removes infeasible bases with hard constraints and a method-conditioned memory check, and ranks the rest with an interpretable fitness score; and a memory-aware procedure checks a rule-based configuration against a per-term memory model and repairs it in order of increasing effect on learning, backtracking when nothing fits. The procedure trains no candidate and runs on a CPU in seconds. On an enterprise question-answering task with a 38-model catalogue and a 10~GB GPU, our base-model ranking reaches a Spearman correlation of 0.929 and an NDCG@7 of 0.976 with an oracle obtained by fine-tuning, ahead of a public leaderboard index, model size and pre-fine-tuning loss, and its first choice is within 0.5\% of the best model.

---


### 70. [SYNERGY: Post-Hoc LLM-Generated Text Detection via Syntactic Embedding and Relational Geometry](https://arxiv.org/abs/2612.19586)

**<font color=#1a73e8>作者：</font>** Md Tawheedul Islam Bhuian, Md Farhan Shadiq, Kyoung-Don Kang  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> As large language models (LLMs) generate increasingly fluent and human-like text, LLM-generated text detection has become essential for preserving academic integrity, combating misinformation, and ensuring content provenance. Existing detectors face fundamental limitations: many rely on computationally expensive rewriting, require costly model training, or summarize entire documents into coarse representations that overlook fine-grained linguistic structure. We argue that the key distinction between human and machine writing lies not only in \emph{what} is written but also in \emph{how} grammatical relationships are internally represented by language models. Based on this, we propose {\sc Synergy}, a post-hoc LLM-generated text detection framework that characterizes the geometric organization of hidden representations associated with syntactic dependencies. Without backbone fine-tuning, gradient-based optimization, or rewriting, {\sc Synergy} captures localized structural patterns that distinguish human-written and LLM-generated text. Extensive experiments across diverse domains, LLMs, and adversarial edit scenarios demonstrate that {\sc Synergy} consistently achieves competitive performance. This indicate that geometry modeling of syntactic dependency representation provides a robust foundation for post-hoc LLM text detection by approaching the accuracy of fine-tuned methods while substantially reducing the computational costs.

---


### 71. [Beyond Task Completion: Measuring AI's Ability to Anticipate Human Work](https://arxiv.org/abs/2612.19590)

**<font color=#1a73e8>作者：</font>** Yanguang Liu, Hekun Huang, Mengnan Du  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Predicting remaining human work is essential for planning and resource allocation, yet remains underexplored in AI evaluation. Existing benchmarks primarily assess task execution or prediction accuracy, without distinguishing numerical estimates from task-specific forecasting skill and evidence use. We introduce EFFORT-Bench, a benchmark for information-conditional human-effort forecasting, built from 39,522 legal matters, 2.58 million timecard entries, and 3.11 million recorded team person-hours. Combining longitudinal records and narratives with six information states and controlled evidence perturbations, EFFORT-Bench evaluates forecasting accuracy, instance-specific discrimination, evidence grounding, and uncertainty reliability. Evaluating 12 LLMs and 10 non-LLM baselines, we find that (1) conventional supervised methods remain competitive with frontier LLMs, while 19 of 20 eligible baselines demonstrate significant instance-specific ranking skill beyond task-category priors; (2) additional information does not consistently improve predictions, and similarly accurate models exhibit different evidence-grounding patterns; and (3) strong forecasting performance does not guarantee calibrated uncertainty or effective uncertainty-based selective prediction. These findings reveal distinct forecasting capabilities beyond aggregate prediction accuracy. EFFORT-Bench provides a multidimensional framework for evaluating AI's ability to anticipate human work, use task-specific evidence, and quantify uncertainty reliably. Code and benchmark resources are available at this https URL

---


### 72. [Measuring Contextual Privacy in Post-Trained LLM Agents: From Probabilistic Decisions to Tool Actions](https://arxiv.org/abs/2612.19624)

**<font color=#1a73e8>作者：</font>** Siyang Liu, Yanni Han, Bo Li 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> As large language model (LLM) agents increasingly access and transmit information through external tools, ensuring that their actions comply with context-specific privacy norms has become a critical challenge. Given a task, an agent retrieves task-relevant information and determines whether requested information transmission is permitted. It then either invokes an external tool or rejects the request. This work examines three components of this post-retrieval stage: the model's probabilistic decision to allow or deny a tool transmission, the subsequent tool action, and the corresponding action inputs. Existing privacy research grounded in contextual integrity (CI) examines either generated messages or executed tool actions. However, evaluating actions alone cannot distinguish incorrect privacy decisions from failures in actions or argument generation after a correct decision. Evaluating decisions alone may overestimate adherence to privacy norms during tool execution. To distinguish these failure modes, we construct counterfactual information flows by varying one contextual field at a time: the information attribute, recipient, transmission principle, or task intent. We then measure whether decision probabilities distinguish permitted from prohibited flows, whether subsequent tool actions comply with these decisions, and whether action inputs expose information prohibited from transmission. We also evaluate whether decision-probability-based ranking can prioritize flows that result in privacy violations. Our results show that these dimensions of privacy adherence are related but not interchangeable. Privacy evaluation of post-trained LLM agents must therefore cover the entire decision-to-execution chain. Our code is available at this https URL

---


### 73. [Debate, Distill, Deploy: LLM-Generated Product Titles in Web-Scale E-Commerce Advertising](https://arxiv.org/abs/2612.19625)

**<font color=#1a73e8>作者：</font>** Pradyumna Narayana, Raghav Lagisetty, Nathakorn Nophakunvijai 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) can tailor Product Listing Ad (PLA) titles to surface catalog attributes relevant to a shopper's query, yet running an LLM inside a live ad auction violates strict latency and compute budgets. We present AI Retail Ads (AIRA), a deployed system that generates candidate titles offline, validates factual and brand integrity, indexes compact query-cohort shortlists via PLA Asset-Centric Storage and Selection (PASS), and selects the final title online against the exact query. The original merchant title competes directly in final selection so a generated title is served only when it outscores the catalog baseline. Across five English-speaking markets, millions of products, and billions of impressions, AIRA wins over half of eligible competitions with statistically significant gains in clicks and long clicks (exact magnitudes and traffic shares withheld).
Scaling AIRA required solving four coupled problems. Multi-Agent Debate (MAD) optimizes one static prompt on a smaller generator, reaching 2.00x the offline predicted click-through-rate (pCTR) lift of a four-path larger-model baseline with 97.5% fewer accelerator-hours. Oracle distillation compresses a multi-call Teacher into an autorater achieving 95% overall in-distribution recall and 100% observed severe-error recall (in- and out-of-distribution) at 146x the initial judge's throughput. PASS clusters historical queries into intent cohorts offline and resolves shortlists for 93.5% of eligible traffic within latency limits. Finally, live serving exposes an Optimizer's Curse: maximizing pCTR over generated titles concentrates overprediction in winners (2.9x observational; 2.0x under randomized inventory expansion) and raises short clicks, which AIRA mitigates by pairing pCTR with predicted Landing Page Experience (pLPE) in a pool-relative selector validated in a randomized online experiment.

---


### 74. [Anchor-Segment Consolidation for Token-Efficient Omni-Model Video Understanding](https://arxiv.org/abs/2612.19628)

**<font color=#1a73e8>作者：</font>** Han Wang, Hao Wu, Yajie Chai 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video content is highly redundant over time, yet existing Omni models encode frames uniformly, causing visual and audio token sequences to grow linearly with video length. This burdens the language-model context window and, in long-video inference, incurs substantial ViT latency that can even exceed LLM latency, a cost that post-encoding token compression cannot reduce. Inspired by the neurobiological mechanism of event segmentation in the human brain, we propose Anchor-Segment Consolidation (ASC), a multimodal token compression framework built on anchor identification, structured segmentation, and within-segment consolidation. For video, we instantiate ASC as ASC-ViT, which moves patch-level pruning before the ViT forward pass: non-anchor frames are pruned by our proposed Integrate-and-Trigger Pruning (ITP), and their retained tokens share segment-wide bidirectional attention with fully preserved anchors to access global context. The resulting ViT is trained separately through distillation. For audio, ASC retains salient tokens as anchors and consolidates the remaining tokens within each audio segment. We further introduce Cross-Modal Anchor Binding, which injects audio saliency into visual anchor detection so that audio and visual cues jointly determine segment boundaries. The resulting acceleration pipeline is streamlined and compatible with standard inference acceleration frameworks. Experiments on five audio-visual understanding benchmarks show that ASC reduces ViT latency by 55% and accelerates GPU-only time to first token by 2.17x without degrading average performance.

---


### 75. [Hard Cases Need More Experts: Boundary-Aware MoE for Action Quality Assessment](https://arxiv.org/abs/2612.19629)

**<font color=#1a73e8>作者：</font>** Guoqing Yu, Xianbing Zhao, Buzhou Tang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Action Quality Assessment (AQA) aims to automatically evaluate the quality of human actions and is widely used in competitive sports, medical rehabilitation, and skill training, where relative quality relationships among samples are crucial. However, existing methods typically devote the same inference and training effort to all samples, without prioritizing samples with high ranking uncertainty. Given empirical evidence that samples in dense regions of the quality space exhibit more frequent pairwise ranking errors, we define these regions as ranking uncertainty boundaries and these samples as boundary samples. Although regression error may seem an intuitive measure of sample difficulty, it is unreliable for identifying boundary samples, highlighting the need for explicit identification and prioritization. Accordingly, we propose Boundary-Aware Mixture of Experts (BAMoE), which allocates more modeling capacity to boundary samples through a Boundary Difficulty Estimator (BDE) and a Difficulty-Conditioned Router (DCR). Specifically, BDE predicts the boundary difficulty from coarse-grained temporal features, while DCR adaptively adjusts the number of effective experts through a temperature mechanism. This design assigns more effective experts to hard cases with high ranking uncertainty, transforming expert collapse in mixture of experts training into controllable modeling capacity allocation. Furthermore, we introduce Boundary-Prioritized Training (BPT), which combines boundary difficulty with regression error to increase the training frequency of high-priority samples. Experiments on three benchmarks demonstrate that BAMoE outperforms or matches state-of-the-art methods.

---


### 76. [Beyond Loop Escape: Recurrent Horizon Truncation and the Limits of Feature Hijacking in LLM Weight-Space Editing](https://arxiv.org/abs/2612.19633)

**<font color=#1a73e8>作者：</font>** Seungki Hong, Taekwang Jang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Language-model agents can now edit the weights of another network directly, without an optimizer. On a small reasoning model, such edits end or prevent many of the repetition loops that run its thinking to the token limit, and they raise its benchmark accuracy. A benchmark gain, however, does not show what an edit changed: forcing runs that reach the token limit to answer raises accuracy by itself, so an edit that merely ends loops can score well. We therefore ask what each edit changes, and whether its gain survives forced termination and transfers to other models. To answer, we run tests whose predictions we registered in advance: random and matched control edits, a verbatim-copying probe, forced termination of each edit and its base, and evaluation on held-out problems and other models. The edits fall into two classes. Escape edits hijack a late MLP neuron that detects repetition, and random writes to it also end loops. Because the neuron cannot tell a loop from legitimate copying, an escape edit halves verbatim copying; its benefit also did not transfer to the other models we tested. A prevention edit instead changes four scalars: it truncates the decay horizon of four recurrent Gated DeltaNet heads. A rule that selects such heads from the base model alone raises MATH-500 accuracy by about 14 points in 2B-, 4B- and 9B-parameter models of the same family, more than matched or random heads, and also gains on held-out OlympiadBench, without reducing copying. Under forced termination, however, this gain stays detectable in only one of the four settings we tested. A theoretical account bounds what any edit that acts only on loops can gain. Edits that fix the same symptom can thus differ in mechanism, cost and transfer; telling them apart requires interventions, not scores. Code, analysis outputs and proofs: this https URL

---


### 77. [Keep in mind: Can LLMs imagine object relations without speaking?](https://arxiv.org/abs/2612.19642)

**<font color=#1a73e8>作者：</font>** Zhenru Lin, Jingyang Chen, Yifan Luo 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Humans can imagine relations among objects without verbalizing them, our working memory can hold three to four objects without verbal support. It remains poorly understood whether large language models (LLMs) possess this ability and what their limits are. The question matters for downstream applications: reliable spatial reasoning about object layouts is essential for embodied AI, and whether a model can reason in its hidden space affects the effectiveness of chain-of-thought (CoT) monitoring in AI safety. To characterize this capability, we introduce a simple evaluation setting that separates three requirements: thought-privacy, self-consistency, and cross-order agreement. We evaluate 15 models spanning a wide size range (1B to 744B parameters), from standard transformers to looped transformers, with and without CoT. Our experiments show that, for current open-source reasoning models, thought-privacy is hard to achieve for reasoning models regardless of size or architecture. When thought-privacy is achieved, self-consistency and cross-order agreement are hard to attain as the object count increases. These results indicate that explicit text continues to play an important role in sustaining relational consistency. To examine the internal activity accompanying these answers, we extend the Jacobian lens (J-lens) to measure how hidden states align with groups of object names and direction words in Qwen3.8-27B. Together with the relation-readout and reasoning-text replay results, these findings suggest that relational consistency across questions relies on explicit records of prior reasoning in the context rather than on a stable, unspoken private state. Overall, models struggle to maintain a fixed arrangement of object relations without verbalizing it.

---


### 78. [Convergence Dynamics of LLM-Augmented Reinforcement Learning](https://arxiv.org/abs/2612.19654)

**<font color=#1a73e8>作者：</font>** Christophe D. Hounwanou, John Emeka Eze, Yaé U. Gaba  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Hybrid agents that pair a large language model (LLM) planner with a reinforcement learning (RL) controller can be formalized as a Goal-Augmented MDP (GA-MDP). In companion work we showed that using the LLM's per-state progress score as a bounded potential preserves the set of optimal policies, whatever the LLM's scoring errors. We study the dynamics of training that this fixed-point result leaves open. First, a generic perturbation argument shows that shaped Q-iteration with $L_\infty$ scoring error $B$ converges at rate $\gamma^N$ to within $(1+\gamma)B/(1-\gamma)$ of the oracle-shaped optimum. Second, a Q-space form of the Ng-Harada-Russell shaping identity on the augmented state space shows that the true asymptotic bias is exactly $\|\varepsilon\|_\infty \le B$, so the generic constant is pessimistic by $(1+\gamma)/(1-\gamma)$; the same identity shows that shaped value iteration is unshaped value iteration from a shifted initialization, so the error affects greedy decisions only through a transient that vanishes at rate $\gamma^N$. Third, under a sub-Gaussian error model with parameter $\sigma$, the bias is at most $\sigma\sqrt{2\log(2|\mathcal{X}|)}$ in expectation and with high probability, which improves on the worst case exactly when $\sigma < B/\sqrt{2\log(2|\mathcal{X}|)}$. For policy-gradient methods, potential-based LLM shaping shifts the objective by a policy-independent constant and leaves advantages and temporal-difference residuals unchanged, so its only effect passes through the critic. Exact computations on toy GA-MDPs and a structural DoorKey-6x6 model confirm every bound and the predicted crossover between the worst-case and distributional regimes.

---


### 79. [Delay-Aware Online Distillation Scheduling for Continual Adaptation of Edge LLMs](https://arxiv.org/abs/2612.19665)

**<font color=#1a73e8>作者：</font>** Wenhao Yuan, Chenchen Lin, Jian Chen 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) are deployed on resource-constrained edge devices that adapt to evolving tasks with only limited, delayed supervision from powerful cloud models. Existing cloud-edge LLM systems rely on direct cloud inference or treat adaptation as offline, leaving continuous online adaptation under such constraints unexplored. To enable long-horizon adaptation of edge LLMs, we formulate cloud-edge collaborative reasoning as an online on-policy distillation (OPD) problem, where the edge model learns from cloud supervision and determines distillation triggering and burst duration under exogenous delay, limited budgets, and evolving tasks. We analyze consecutive distillation steps and show that the net benefit is non-monotone, arising from diminishing gains from optimization saturation, delay-induced staleness that scales down each step's effective gain, and continual forgetting. We prove that this yields a minimum-cost finite optimal distillation horizon per burst, characterize it in closed form as a decreasing function of the cloud response delay, and establish a delay-dependent critical per-burst budget below which the horizon scales with the budget and above which it saturates. We develop an online distillation scheduler with hard budget feasibility on every sample path. Experiments on real LLM reasoning tasks validate our theoretical findings and demonstrate improved long-term performance.

---


### 80. [Narratives as Guidance Paths: Interest Elicitation for Proactive Recommendation](https://arxiv.org/abs/2612.19667)

**<font color=#1a73e8>作者：</font>** Denghui Geng, Hongru Hou, Tiehua Mei 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Proactive recommendation aims to guide users beyond their existing preferences and cultivate interest in target items. Existing approaches typically achieve this goal through sequences of intermediate item recommendations that progressively bridge users' current preferences to target items. However, such item-centric guidance requires repeated interactions and offers limited flexibility in shaping personalized guidance. We therefore introduce a new paradigm for proactive recommendation that guides users toward target items through a single personalized narrative, termed Narrative-Guided Interest Elicitation (NGIE). However, direct LLM generation often produces repetitive preference justifications or static item descriptions, failing to effectively stimulate further exploration. To address this challenge, NGIE introduces a narrative-guidance harness that enhances LLMs' persuasive effectiveness along three complementary dimensions. Preference-grounded content selection establishes connections between user preferences and target items. Interest-oriented narrative planning orchestrates a progressive persuasion process. Conversational style realization transforms the planned content into natural and engaging narratives. Moreover, we develop an evaluation framework to assess the quality and guiding effectiveness of the narratives. Extensive experiments across three datasets demonstrate that NGIE improves both content quality and guidance effectiveness. Our anonymized code repository is available at this https URL.

---


### 81. [Puget: A Spatiotemporal-Relevance Patch Pruner for High-Throughput Video LLMs](https://arxiv.org/abs/2612.19674)

**<font color=#1a73e8>作者：</font>** Chanwut Kittivorawong, Litao Hu, Zhaoning Yu 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video LLMs answer questions about a video by encoding patches from its frames into visual tokens, but a video produces so many patches that serving these models at high throughput is expensive. Prior pruners reduce the number of patches by removing redundancy without considering the question, or by selecting frames and patches separately. In video question answering, background regions and events unrelated to the question are unnecessary, so their patches can be pruned. A patch is needed only when it shows a relevant region during a relevant event, so its spatial and temporal relevance should be decided together. We present Puget, an efficient patch pruner that considers both the spatial and the temporal relevance of each patch to the question. Spatially, Puget discards patches that are visually irrelevant to the question. Temporally, it discards patches from events unrelated to the question, e.g., the end of the video when the question asks about its beginning. Instead of relying only on heuristics or proxy objectives, Puget learns its pruning preference from the video LLM it prunes for. We train Puget in three steps, with spatial pretraining on image segmentation datasets turned into questions by prompt templates, temporal pretraining on video QA datasets with temporal labels distilled from a large reasoning model, and preference fine-tuning on spatial and temporal labels verified by the target video LLM. On 4 video QA benchmarks with Qwen3.5-9B, Puget matches the accuracy of prior pruners with up to 7.3x lower post-upload time to first token, and it improves accuracy by up to 9.7 points over Vista-LLM at matched time to first token. this https URL

---


### 82. [Align-TAILOR: Aligning VLMs through Audio-Guided Test-Time Personalization for Fine-Grained Emotion Recognition](https://arxiv.org/abs/2612.19677)

**<font color=#1a73e8>作者：</font>** Muhammad Osama Zeeshan, Masoumeh Sharafi, Alessandro Lameiras Koerich 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video-based emotion recognition (ER) is inherently multimodal, as subtle affective states are expressed through subject-specific combinations of facial, vocal, and language cues. Test-time adaptation (TTA) methods have been successfully employed to personalize vision--language models (VLMs) during inference for facial ER. However, state-of-the-art VLMs mainly rely on visual--textual alignment and often overlook complementary information from other modalities. To address this limitation, we propose Align- TAILOR-FT, an efficient multimodal approach that augments visual semantics based on action units (AUs) with an acoustic cluster dictionary. Audio is incorporated as an additional modality, providing complementary acoustic cues for ER. Specifically, source-domain acoustic representations are clustered into an audio dictionary, and a Similarity-to-Probability Dictionary (SPD) module maps cluster similarities directly to class probabilities without requiring a trainable audio classifier. These probabilities are fused with AU-guided visual predictions during source pretraining. A generic model is often insufficient for target subjects because expressive behavior and modality reliability vary across individuals. To address this, we introduce Align-TAILOR-TTA, a test-time personalization method that selects the visual window whose prediction is both confident and consistent with the audio probabilities. The synchronized audio segment is then employed with the selected visual window to adapt AU prompts and a lightweight subject-specific correction parameter. Experiments on StressID and BAH datasets show that Align-TAILOR achieves state-of-the-art performance CLIP-based and TTA methods for ER. Results further show stronger subject-wise personalization across target subjects.

---


### 83. [Matched Activations, Matched Scores, Different Clamp Effects](https://arxiv.org/abs/2612.19679)

**<font color=#1a73e8>作者：</font>** Alireza Bagheri  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Matching a neuron's activation and an output score need not preserve the effect of intervening on that neuron. A neural clamp replaces a neuron's activation with a prescribed value. In frozen language models, we optimize continuous prompt embeddings to match the edited prompt's unclamped neuron activation and answer-versus-foil score to those of the target-clamped original prompt. We evaluate both prompts under shared clamps at the original prompt's native activation and the target activation. These evaluations reveal that baseline score offsets can cancel changes in clamp effect. Among held-out joint matches from activation-and-score optimization, target-clamped scores agreed within tolerance despite clamp-effect discrepancies exceeding 20% of the reference effect magnitude in 18 of 29 Qwen3-4B and 44 of 59 SmolLM3-3B conditions. We introduce causal fidelity-aware steering (CFAS), a predictor-corrector approach combining activation-matching updates with corrections to baseline score and clamp-effect discrepancies. Under a shared model-call ceiling, its offset-and-interaction variant increased the fraction of qualified conditions satisfying activation matching, unclamped-score matching, and controlled fidelity over tuned weighted-loss optimization by approximately 35 percentage points in Qwen3-4B and 17 in SmolLM3-3B. Evidence for the SmolLM3 gain weakened under sentiment-topic clustering. In both models, this variant achieved the lowest median centered root mean square response error among the evaluated methods at additional clamp values excluded from optimization. Yet close scalar response agreement could coexist with substantial next-token distribution discrepancies.

---


### 84. [CapKV: Caption-Indexed Sparse Visual KV Memory for Streaming Video Understanding](https://arxiv.org/abs/2612.19683)

**<font color=#1a73e8>作者：</font>** Chaohong Guo, Chuming Li  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Streaming video models must archive past observations before seeing future questions. Single-modality memories struggle to satisfy event localization, visual fidelity, and query-time reuse simultaneously: text memory locates events yet omits fine-grained visual attributes not anticipated during captioning, whereas visual key-value (KV) caches support prefix reuse yet lack high-level event boundaries. Hybrid designs pairing text with raw frames still require visual re-encoding and language-model prefill upon retrieval. We present CapKV, a training-free framework linking periodic timestamped captions with layer-wise sparse visual KV states in a single frozen vision-language model. During ingestion, CapKV maintains a sliding recent buffer while archiving timestamped captions alongside sparse decoder K/V states selected via pre-rotary position embedding (pre-RoPE) key clustering. At query arrival, an on-demand router checks the question's temporal scope and recent buffer, answering directly from recent frames when sufficient. When lookback is required, CapKV matches question terms against captions to isolate candidate intervals, then ranks frames via caption-conditioned pre-RoPE query-key similarity. Selected sparse KV states retain their original streaming multimodal RoPE coordinates as a cache prefix ahead of recent frames, captions, and the question, reaching 67.2% on OVO-Bench and 84.0% on StreamingBench RTVU with 5.9x KV compression.

---


### 85. [Beyond Graph Vocabulary: Embedded Token Flow for Graph Foundation Models](https://arxiv.org/abs/2612.19690)

**<font color=#1a73e8>作者：</font>** Haonan Yuan, Qingyun Sun, Jingsheng Zhang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Graph Foundation Models seek to transfer knowledge across diverse graph domains and tasks, yet their generalization and scaling abilities remain largely limited by the absence of a unified and extensible token interface. Although the great success of Large Language Models suggests tokenization as a simple but powerful scaling principle, graph tokens differ fundamentally from language tokens: they lack explicit supervision, emerge at multiple structural scales, and vary with target contexts, which makes the finite and discrete graph vocabulary set insufficient for modeling the open and continuous space of transferable graph semantics. To address these challenges, we propose FlowGFM, a token-flow framework that conditionally generates context-aware graph tokens in a continuous embedding space for few-shot GFM adaptation. To learn a transferable token interface without explicit token-level supervision, we propose a self-supervised pre-training mechanism to construct a multi-scale token memory. To extrapolate from the finite graph vocabulary set to an open token space, we establish the conditional continuous flow over token embeddings for contextual token generation. To selectively inject generated tokens without introducing negative transfer, we introduce sparse-attentive token prompting for contextual fine-tuning. Extensive experiments on extreme few-shot node and graph classification tasks demonstrate that FlowGFM outperforms 16 state-of-the-art baselines on seven benchmarks in terms of effectiveness, robustness, and efficiency.

---


### 86. [CKKStream: Memory-Efficient Fully Homomorphic LLM Inference via Quantized Plaintext Streaming](https://arxiv.org/abs/2612.19702)

**<font color=#1a73e8>作者：</font>** Yongwoo Oh, Hyoungshick Kim  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Fully homomorphic encryption (FHE) can protect user inputs during large language model (LLM) inference, but existing systems do not scale to modern checkpoints. CKKS encoding expands public model weights to hundreds of gigabytes, and a single polynomial approximation per nonlinear operator must span the widest range the whole network produces, spending multiplicative depth and forcing the bootstrapping that dominates latency. We present CKKStream, a checkpoint-compiled FHE inference system for the public-model setting, where model weights are public but user inputs and intermediate activations stay encrypted. Its quantized plaintext streaming stores CKKS weight plaintexts as narrow pre-RNS coefficients and materializes the level-specific residue-number-system representation only when each weight is used. Its softmax, SiLU, and RMSNorm operators take a separate compiled domain per layer and head, so each operator spans only its own range, cutting normalization depth to 14 and softmax normalization to two bootstraps. Against the closest baseline's reported 694-GB expanded-plaintext footprint, CKKStream reduces encoded-weight storage to 12.1--85.9 GB, an 8.1x--57.5x reduction, and runs the complete 32-layer LLaMA-3.1-8B decoder stack on a 32-GB NVIDIA RTX 5090, where a one-layer online-decoding microbenchmark cuts cold host weight-I/O time by up to 4.9x. Averaged over all 32 layers on an A100-80GB, per-layer decoder latency is 25% above that of the fastest prior GPU system. Across four storage-precision tiers, CKKStream reproduces every PyTorch decision on MRPC and selects the plaintext next token on 98--99% of WikiText-2 windows, at a word-level perplexity cost of 1.5--2.5 points.

---


### 87. [Your KV Cache Quantizer Forgot to Subtract the Mean: Pre-RoPE Offset Removal with PRO-KV](https://arxiv.org/abs/2612.19709)

**<font color=#1a73e8>作者：</font>** Riyas Mohamed Wazir Mohamed, Yutong Gou, Jifan Shi 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> KV cache quantization in inference engines can break a model entirely: with every layer quantized, vLLM's TurboQuant (k3v4) and int4 and this http URL's q4_0 all drop Qwen2.5-7B from 80% to 0% on GSM8K. We trace these collapses to one cause: every key carries a large offset shared by all tokens, and the quantizer spends its range on it. To this end, we propose PRO-KV, which estimates one mean from each request's prompt, subtracts it before the rotary position embedding (RoPE) and adds it back exactly, with no training, calibration or change to the cache format. Across six model families and contexts up to 256K tokens, PRO-KV restores accuracy wherever these formats collapse a model, raising Qwen3-4B under TurboQuant from 1 to 38 of 60 AIME problems, and it matches or beats vLLM's TurboQuant workaround of keeping four layers in 16-bit precision on multi-key retrieval. Notably, we find that subtracting a mean after RoPE can lower accuracy below the format alone, whereas PRO-KV's prompt mean matches or outperforms a mean calibrated offline on 131K tokens.

---


### 88. [Beyond Correctness: Benchmarking and Improving API-Level Efficiency in LLM-Generated Code](https://arxiv.org/abs/2612.19722)

**<font color=#1a73e8>作者：</font>** Weifeng Sun, Siyao Yu, Jieke Shi 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) have made substantial progress in code generation, yet functionally correct programs may still incur considerable runtime and memory overhead. Existing studies primarily examine inefficiencies arising from algorithmic and data-structure choices, leaving API selection underexplored as a distinct performance factor. Moreover, the relative efficiency of functionally equivalent APIs may vary with input characteristics, requiring evaluation under controlled, task-specific workloads. We introduce EffiAPI, an executable benchmark for evaluating API efficiency in LLM-generated code. Constructed from real-world performance discussions on Stack Overflow, EffiAPI contains 2,436 tasks in which the surrounding execution context is fixed and performance differences primarily arise from localized API choices. Across 17 proprietary, open-weight, general-purpose, and code-specialized LLMs, our study reveals that, among functionally correct solutions, 25.8% are significantly slower and 29.2% consume significantly more peak traced Python memory than their human-written references. To mitigate this inefficiency, we propose DOVE-API, an execution-guided framework that explores alternative API implementations and distills validated transformations, applicability conditions, and failure modes into an evolving natural-language skill. Across five backbone LLMs and six baselines, DOVE-API outperforms every baseline on average across backbones, with relative gains of at least 17.4% in runtime OverallEff and 14.7% in memory OverallEff.

---


### 89. [Dynamic Model Placement for Edge LLM Inference: Benefits and Operating Limits](https://arxiv.org/abs/2612.19725)

**<font color=#1a73e8>作者：</font>** Jiaming Cheng, Duong Tung Nguyen  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Dynamic model placement enables capacity-constrained edge large language model (LLM) services to reuse GPUs across models with asynchronous demand peaks, potentially reducing hardware requirements and cloud offloading costs. However, loading new model instances consumes network bandwidth, temporarily reduces inference capacity, and incurs costs that may outweigh the benefits of adaptation. We characterize the economic value of dynamic placement and identify the operating conditions governing its effectiveness. We formulate a joint optimization problem for dynamic model placement, request routing, cloud offloading, and energy management that explicitly captures instance-level loading costs and inference capacity losses. Through theoretical analysis of pooled GPU resources, We derive capacity thresholds characterizing when dynamic placement can accommodate model-demand peaks with fewer GPUs than static placement and establish sufficient economic conditions under which cloud offloading savings outweigh loading fees and the cost of lost inference capacity. We develop a rolling-horizon algorithm to coordinate placement and resource allocation over time. H100-calibrated, trace-driven experiments with identical period-wise aggregate GPU demand and initial states demonstrate that temporal variation in model demand increases median hindsight cost savings over static placement from below 6\% to over 26\%. Under observed-period demand, previous-day static placement requires 20--50\% more GPUs at the smallest tested fleet sizes achieving 95\% mean edge-served compute. The results further reveal that geographical resource pooling can diminish placement value, while loading overhead and delayed demand observations limit achievable savings, making simpler autoscaling policies preferable in certain operating regimes.

---


### 90. [The Epistemological Ladder: descent for scale, ascent for understanding in AI-enabled biomedical research](https://arxiv.org/abs/2612.19727)

**<font color=#1a73e8>作者：</font>** Ernesto Damiani, Mariapia Abbracchio  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language models are rapidly entering biomedical research ahead of established evaluative standards. We show that life-science inference is stratified by epistemic value and formalize this as a three-rung Epistemological Ladder: theory-driven reasoning, interpretable machine learning, and opaque foundation models. Moving down the ladder for scale is often necessary; preserving scientific rigor requires retaining the instruments to climb back up. We define seven criteria for epistemic ascent and apply them to a published re-analysis of the terminated AMARANTH trial alongside a calibrated synthetic trial simulation. Both studies achieve only partial ascent and fail in complementary ways: simulation provides calibration unavailable in single trials, while clinical re-analysis supplies real-world cohort provenance. Finally, we propose concrete governance updates to reporting guidelines, emphasizing that declaring where machine inference stops is essential for trustworthy AI-assisted clinical science.

---


### 91. [A Calibrated Canary: Per-Input Verification for Sub-8-Bit KV Compression in On-Device Agents](https://arxiv.org/abs/2612.19731)

**<font color=#1a73e8>作者：</font>** Dev Patel, Shis Maheta, Krrish Bhagat 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> An on-device agent's standing memory cost is its key-value (KV) cache, and compressing it below 8 bits is free on one model and catastrophic on another. Per-model schemes are indexed by model and cannot adapt to the input; with weights fixed, tool-call traces are the safest input for two Llama models and the most damaging for Qwen2.5-3B. We run one probe forward that applies INT4 to the live input and calibrate it: damage tracks the reading by a measured ratio $\kappa$, so a declared quality budget $q$ sets the threshold $\kappa q$. On 75 cells the gate holds 74/75 inside a 1.2% budget against 57/75 for a fixed fuse, at 1.94x compression. This is in-sample (refitting $\kappa$ with a model held out gives 67-72/75), and it matches rather than beats a hindsight-tuned threshold or a static per-model policy. A probe that stops early costs 54% of a full one. Two results are negative: a graded ladder adds at most 0.02x, and the gate declines compression it had measured as safe.

---


### 92. [Yimao: Goal-Centered Agents for Long-Horizon Tasks in Open Environments](https://arxiv.org/abs/2612.19732)

**<font color=#1a73e8>作者：</font>** Chengshuo Zhai, Haoyun Deng, Liye Feng 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Autonomous LLM agents working over hours or days in open environments remain prone to goal drift and false completion. Inspired by how humans keep complex work anchored to active goals, we introduce Yimao, a goal-centered agent framework that separates persistent goal control from local execution. Yimao pairs an external dynamic goal tree with a two-way Goal-Action loop: Action isolates noisy tool execution and returns structured environment feedback, while Goal keeps the root goal unchanged, fixes failed paths, and handles side tasks with clear return points to automatically resume paused tasks. To prevent early stopping, finishing a subgoal requires verified tool receipts and a Goal-level review, while finishing the root goal runs an extra read-only check on the live environment. Across five interactive benchmarks -- AppWorld, Terminal-Bench 2.0, BALROG, Vending-Bench, and MUD -- Yimao consistently outperforms strong single-context and multi-agent baselines, lifting strict AppWorld scenario completion to 85.6%, reaching 56.2% on Terminal-Bench 2.0, and sustaining 88.9 net active hours in MUD with zero human rescues. Controlled ablations confirm that the Goal layer drives these gains across horizons. Our code is publicly available at this https URL.

---


### 93. [Light the Corners: Slot-Memories Control Information Highways over Loops](https://arxiv.org/abs/2612.19736)

**<font color=#1a73e8>作者：</font>** Shan Zhang, Stephen Gould, Anton van den Hengel  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Standard Transformers process every input through a fixed-depth stack, but harder problems or complex physical dynamics may require multiple iterations to reach a solution. Looped Transformers enable this by repeatedly applying shared layers to hidden states before making a final prediction. However, plain loops lack explicit control over what information to retain or update across iterations, leading to residual-state explosion. Moreover, they lack memory to preserve information and pointers to selectively access hidden representations. In theoretical computer science, memory, pointers, and control states form the fundamental components of a Turing machine's computational configuration. Recursive computation therefore needs not simply more depth but a new model configuration. We thus propose Spinner, a looped Transformer with (1) slot-based memory, updated through a GRU to selectively retain past information and incorporate new observations; (2) pointers, which use masked cross-attention to direct memory slots toward distinct representations; and (3) controllers, which learn layer-wise residual gates to regulate information flow across loops. We instantiate Spinner in LeWorldModel (LeWM) and evaluate it on 2D and 3D control tasks (+1.5%-4.3% SR). Our method remains stable as the planning horizon increases (5-20) or the visual conditions shift (noise, brightness, object colors, and backgrounds), while the baseline LeWM degrades substantially. We further extend Spinner to large language models (LLMs), freezing the pretrained LLMs and learning only the memory updates and control states. Our method consistently improves performance across three QA benchmarks, whereas plain looping degrades performance.

---


### 94. [CAESR-Bench: Benchmarking Coding Agents for Executable Scene Replication](https://arxiv.org/abs/2612.19738)

**<font color=#1a73e8>作者：</font>** Lin Zhang, Zhuoming Liu, Zhuoran Yu 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Executable digital scene replicas for a target scene provide scalable environments for data generation, model training, and interactive experimentation. Coding agents offer a promising route to building these scene replicas by combining visual observation, code generation, and tool use. A useful scene replica requires not only 3D/4D visual fidelity, but also faithful responses to new inputs and reliable support for planning and control. This motivates our question: How far are \textbf{C}oding \textbf{A}gents from building faithful, \textbf{E}xecutable \textbf{S}cene \textbf{R}eplicas (CAESR) of target scenes? We introduce \textbf{\benchmark{}} (pronounced as ``Caesar Bench''), which independently assesses four complementary capabilities: \textbf{Reconstruction}, \textbf{Simulation}, \textbf{Control}, and \textbf{Diagnosis}, through twelve task families and sixty tasks across fifteen primary domains. Evaluation combines executable testing with quantitative measurements of geometry, appearance, motion, physical responses, and task outcomes under task-specific conditions, including novel inputs, without relying on subjective preferences or LLM judges. We evaluate eleven coding-agent systems over 1,320 runs, each with a one-hour development budget. GPT 6 Astra achieves the highest average score in each category, scoring 76.36/57.52/65.90/72.05 out of 100. The lowest scores are 39.16/14.99/2.89/17.81, revealing substantial gaps across agents. We further provide trace analysis to characterize tool use and development bottlenecks across capability categories. Our benchmark provides a comprehensive and systematic framework for assessing executable scene replication and inspiring future directions. Project webpage: this https URL

---


### 95. [TutorStress: Stress-Testing LLM Teachers' Instructional Competence, Emotional Support, and Professional Boundaries with Dynamic At-Risk Students](https://arxiv.org/abs/2612.19753)

**<font color=#1a73e8>作者：</font>** Mingzi Zhang, Xiaolong Wang, Chaoli Zhang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) are increasingly used as interactive teachers that provide feedback, explanations, and personalized tutoring. Evaluating such systems requires more than assessing answer quality, because teachers must adapt instruction, respond to student distress, and maintain professional boundaries across evolving dialogue. Current evaluations, however, mainly test typical learners or summarize multi-turn interaction with aggregate session scores, leaving unclear how LLM teachers behave when academic difficulty co-occurs with mental-health risk and whether appropriate behavior persists after key opportunities arise. We introduce TutorStress, a closed-loop benchmark comprising a Dynamic LLM Teacher Evaluation Environment and a Capability-Event Teacher Evaluation Protocol. The environment constructs 45 knowledge-behavior student prototypes across 5 educational scenarios and uses teacher-response-driven state updates, stress gating, and pressure routing to generate dynamic at-risk interactions. The evaluation protocol combines SEM-based capability scoring for session-level instructional, emotional-support, and boundary capabilities with opportunity-conditioned event evaluation of appropriate immediate responses and sustained follow-up behavior. We validate the simulator and evaluate eight LLM teachers over 5,400 sessions, with complete semantic scoring of a fixed 1,800-session replication. Results show that session-level capability only partially predicts behavior at genuine adaptation, emotional-support, and boundary opportunities, supporting opportunity-conditioned event evaluation as a necessary complement to session-level scoring.

---


### 96. [When Step-Level Gains Vanish: Serving Limits of Self-Speculative Decoding and Conditional Recurrence in a Hybrid Block-Diffusion MoE](https://arxiv.org/abs/2612.19754)

**<font color=#1a73e8>作者：</font>** Fanzhe Wei, Tong Li, Xing Fang  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> In overlap-scheduled, shared-cache relaxed self-speculative serving ($\delta=0.60$), step-level microbenchmark and teacher-forced local gains fail to transfer to free-running trajectory outcomes. We study this gap using TRIDENT on Clover-35B-A3B-Preview, a hybrid block-diffusion Gated Delta Network and GQA MoE model in Official Clover SGLang. First, because the 17-token causal verifier evaluates 100% of candidate blocks, drafter-only adaptation cannot shift target marginals beyond $\delta=0.60$, while standard length-normalized preference optimization co-inflates shared-prefix loops. Merging Speculation-Consistent Alignment into the verifier and contracting a co-distilled 16-token drafter (TRIDENT-2G, $\gamma=0.25$) lifts forced steady decode by 19.7%, yet real-trace accepted length (~6.4) is invariant: a 4.2% five-boot holdout wall-time cut (-7.6% $2\times\text{H200}$ DP dev wall) tracks trajectory conciseness, with no statistically detectable holdout accuracy change (68.9% to 71.1% micro, $N=318$, McNemar $p=0.36$). Second, zero-writeback recurrence (TRIDENT-3G) lowers teacher-forced 32-token block NLL (+0.0275 nats), yet 1-token boundary deployment incurs host-sync stalls and $1-(1-\hat{p}_B)^B$ batch escalation (mitigated at $B=32$ via sub-batch compaction), while early <think> divergence, execution-path drift, and budget-exhaustion losses leave holdout accuracy unchanged.

---


### 97. [Towards Traceable Reasoning for MLLM-based Segmentation via Sparse Circuit Attribution](https://arxiv.org/abs/2612.19760)

**<font color=#1a73e8>作者：</font>** Zhenyu Lu, Liupeng Li, Haoqian Kang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> While Multimodal Large Language Models (MLLMs) demonstrate strong reasoning through explicit chains of thought, their textual rationales remain weakly connected to dense perception, making it difficult to determine how reasoning contributes to spatial localization. Existing reasoning segmentation methods either rely on opaque latent alignment or generate CoT rationales without an explicit link to mask prediction. We propose Spark-Seg, a traceable reasoning framework that discovers task-aware sparse circuits across selected MLLM layers. Sparse autoencoders decompose hidden states into high-dimensional sparse features, while activation-gradient attribution and gradient-weighted attention identify pathways associated with reasoning and reference-token grounding. Spark-Seg further uses circuit-tracing reinforcement learning to encourage task-relevant internal pathways beyond CoT-format supervision, jointly with segmentation losses for mask prediction. Across five benchmarks, Spark-Seg consistently matches or surpasses established methods with comparable inference cost. Controlled ablations, circuit interventions, and feature-activation and sparsification analyses, together with qualitative and efficiency analyses, support its robust performance and the functional relevance of the discovered circuits. Code is at this https URL

---


### 98. [Whose Rule Is It Anyway? Shared Labels Mix and Names Separate Source-Specific Rules in In-Context Learning](https://arxiv.org/abs/2612.19762)

**<font color=#1a73e8>作者：</font>** Xiang Ding, Tiancheng Xing  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Prompts often pool demonstrations from several sources, such as annotators who apply different rules with the same labels, and a model asked to label an input for one source should apply that source's rule. Mechanistic accounts of in-context learning locate task information at the label positions of demonstrations, which suggests that letting the query read only the requested source's demonstrations isolates its rule. We show that it does not. While the prompt is processed, a source's label positions attend to the earlier answers of the other source, and when the sources share label words this path writes the other source's input-label association into the states that the query later reads. In eight models from four families, the other source's rule shifts the requested source's predictions by 0.14 to 1.50 nats even when the query cannot attend to it, and the shift vanishes when the sources use separate label words. Patching only the keys of these answer messages predicts how shared words change the requested source's label states without any fitted parameter, and removing the edges in the ordinary forward pass reduces the cross-source effect in every model. The same cross-source interaction also lets the model tell the rules apart: without it, predictions under conflicting rules fall to chance, and attention to the other source's name positions, which have read that source's demonstrations, restores most of the distinction. Blocking only the answer-to-label path improves source-conditioned accuracy in every model. Restricting the query also fails to isolate the requested source with real annotators whose rules only partly differ, with three label classes and with three sources.

---


### 99. [Kerf: Paired Evaluation of Early Stopping and Trajectory-Specific Timing in Reasoning Models](https://arxiv.org/abs/2612.19764)

**<font color=#1a73e8>作者：</font>** Yian Wang  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Kerf forks the decoding state at a detector trigger to measure the effect of early stopping, then exchanges the proposed stops between two traces of the same question to measure the effect of their assignment. On 128 held-out questions, early stopping with DeepSeek-R1-Distill-Qwen-7B turned ten wrong answers into right ones and two right answers into wrong ones, raising the correct count from 68 to 76. Mean policy latency fell from 41.90 seconds under monitored continuation to 32.74 seconds under early stopping, excluding snapshot copying from both timings. On 128 development questions, accuracy was 0.78 percentage points lower with each trace's own stop than with the swapped assignment (95% confidence interval from paired resampling of questions: [-3.91, 2.34]). One question needed different stops for both traces to answer correctly. Across 256 recorded traces, separate choices yielded one more correct answer than the best shared assignment at the observed total reasoning budget, and eight more under the original per-question budgets. On 288 external traces, the better of the two proposals on each trace yielded 23 correct answers, compared with 24 under continuation. The answer limit was reached in 1,042 of 1,055 scored records. These comparisons quantify the gains from reassigning the available stops and the losses that call for additional candidates.

---


### 100. [Smart Laziness Makes Efficient Spatial Intelligence: Exploring View Compensation for Spatial MLLMs](https://arxiv.org/abs/2612.19776)

**<font color=#1a73e8>作者：</font>** Zhenyu Lu, Liupeng Li, Haoqian Kang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recent multimodal large language models (MLLMs) can acquire spatial cues from ordinary RGB videos, but effective spatial understanding requires sufficient evidence across viewpoints. Existing methods either rely on external 3D or 2.5D inputs or sample only a limited number of complete RGB frames under the MLLM visual-token budget, omitting intermediate observations that may reveal new objects, surfaces, and geometric relations. We propose Spatial-VCD, a visual-token-efficient framework that introduces View-Compensated Delta for denser video observation. Spatial-VCD applies full 2D visual encoding only to uniformly sampled keyframes and represents intermediate-frame geometry with compact delta tokens. It predicts structured affine parameters from adjacent-frame pose representations, conditions reference geometry tokens, and retains high-scoring target tokens with one residual token. The resulting keyframe and delta representations reduce the visual context passed to the MLLM while incorporating more observations. Across standard 3D spatial benchmarks, Spatial-VCD achieves the highest reported VSI-Bench average and strong or leading results across the remaining benchmarks. End-to-end profiling shows fewer visual tokens, lower latency, and higher scene throughput than 16-frame sampling baselines. Matched SFT and GRPO comparisons indicate a contribution from delta modeling beyond reinforcement learning, while component analyses support view compensation and score-based delta selection. Code is available at this https URL

---


> [!TIP]
> 当前位于：**51-100**（第 2/10 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | **51-100** | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-486](./part-10.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
