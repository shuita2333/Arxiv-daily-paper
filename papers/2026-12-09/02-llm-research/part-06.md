# 🧠 大模型相关研究 | 2026年12月09日

> 本类共 **558** 篇论文：已确认 **525** 篇，待复核 **33** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**251-300**（第 6/12 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | **251-300** | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-558](./part-12.md)

---

### 251. [CMoE: Coarse-Grained Structured Sparsity in LLMs for Efficient Compute and Data Movement](https://arxiv.org/abs/2612.09817)

**<font color=#1a73e8>作者：</font>** Ga-Chun Lin, Toshiyuki Ichiba, Sameer Deshmukh 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We propose Column-wise Mixture of Experts (CMoE) to tackle the problem of reducing compute and data movement costs of LLM inference on multi-accelerator platforms. CMoE introduces coarse-grained structured sparsity into attention and feedforward layers of an LLM, allowing for efficient utilisation of high-speed data movement mechanisms used to move data to/from accelerators' local memories. CMoE partitions each weight matrix of a feedforward layer column-wise across E experts. A router activates k out of these E experts for each input token, thereby reducing compute and weight data movement by k/E. CMoE similarly adds a router to a multi-head attention layer, treating heads as experts, to achieve similar sparsity and reductions in compute and data movement. CMoE further introduces a logit biasing technique to encourage routers to repeat expert selections across consecutive tokens, amplifying data movement savings beyond the sparsity-induced baseline. Empirical evaluation using 1B-parameter LLaMA 2 and Falcon, at 50% and 75% sparsity levels, demonstrates the effectiveness of CMoE in realising compute and data movement savings with modest impact on model perplexity. These benefits and end-to-end inference-time speedups continue to be realised as model sizes vary from 250M to 13B parameters.

---


### 252. [CatchAnything: Fast Tracking Meets Sparse Memory-Guided MLLM Grounding for Vision-Language Tracking](https://arxiv.org/abs/2612.09833)

**<font color=#1a73e8>作者：</font>** Jiawen Wen, Shuo Rong, Tianran Zhang 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Achieving cross-domain generalization without sacrificing real-time efficiency remains a formidable challenge in vision-language tracking (VLT). The core bottleneck lies in reconciling open-world semantic understanding with high-frequency visual localization. To overcome this, we present CatchAnything, an asynchronous framework coupling continuous local tracking with sparse, memory-guided MLLM grounding. Such asynchronous collaboration introduces two challenges: maintaining instance continuity and temporal continuity. To address instance continuity, a Hierarchical Memory Bank preserves diverse long-term appearances and reliable short-term observations. Our Context-Aware Memory Encoder (CAME) utilizes memory identity information to compress historical evidence into only 48 memory tokens. To maintain temporal continuity, an asynchronous catch-up mechanism utilizes the instant memory within the memory bank to propagate delayed predictions to the current frame. Extensive evaluations across seven benchmarks demonstrate that CatchAnything establishes a state-of-the-art trade-off between tracking accuracy and real-time efficiency, alongside robust zero-shot generalization.

---


### 253. [Words as Coordinates: Replacing Sparse Autoencoders with Counterfactual Lexical Bases](https://arxiv.org/abs/2612.09835)

**<font color=#1a73e8>作者：</font>** Kaixiang Shu  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Across GPT-2 Small, Gemma-2-2B, and Llama-3.1-8B, replacing individual words in natural text induces layerwise hidden-state directions that generalize to unseen contexts (even sentences where those words never appear) and causally steer predictions. Building on this finding, we introduce the Counterfactual Lexical Basis (CLB), a zero-training, natively named coordinate system replacing train-then-label Sparse Autoencoders (SAEs). Using a frozen Transformer strictly in forward mode, a CLB separates an explicit linear backbone from a selectable reference layer, averages same-position real-corpus word replacement shifts by canonical word name and source role (self vs. context) across all layers simultaneously, and encodes unseen states as sparse signed combinations of these named directions, requiring zero gradient updates and zero post-hoc LLM labeling. Across three evaluation protocols, CLBs win 581/600 reconstruction and language-modeling comparisons against 20 public Gemma Scope and Llama Scope checkpoints, sweep 120/120 across four Gemma depths from 8,192 articles (0.003% of Gemma Scope's tokens), and beat 3-seed 70-epoch residual SAEs on 71/72 GPT-2 disambiguation panels under identical corpus, backbone, width, and solver. Causally, full-code swaps (S=512) on Gemma L24 and Llama L30 reproduce 78.7% to 82.3% of true-residual flips at >99.6% precision, while matched-solver audits uncover a clean geometric division between word-anchored CLB coordinates and concentrated cross-word SAE features.

---


### 254. [Grounding the Translation of Instruction Data in a Term Bank: 1.5 Million Icelandic Conversations](https://arxiv.org/abs/2612.09840)

**<font color=#1a73e8>作者：</font>** Hafsteinn Einarsson  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Of the English conversations in Dolci-Instruct-SFT, the supervised fine-tuning data of OLMo 3, we translate the 1.5 million whose first prompt is not repeated into Icelandic with an open-weight model, and release the result. Icelandic coins its own technical terms rather than borrowing English ones. Large language models write fluent Icelandic, but a model that does not know a field's term coins one that looks established. Before each conversation is translated, our harness finds every term that Íðorðabankinn, the Icelandic term bank, lists, guesses the conversation's fields and gives the model a glossary of the bank's entries; the model is told to keep a term in English when the bank has it only in another sense. The run translated 1,510,036 conversations (99.84%) in 1,236 node-hours on H100 GPUs, and a random 100,000 were translated a second time without the glossary, so the two translations of each can be compared. On these pairs the glossary raises the share of specialised terms written with the bank's word from 51% to 70%, at the price of prompts 2.4 times as long; the translations keep their length, and the model reasons 29% less. An LLM judge that is shown the bank's entries scores the two arms the same overall. With the glossary, the translations have 90% fewer non-standard terms, but a quarter of them use a term in the wrong sense, against 5% without it. By the same judge, about a third of the translations in each arm have at least one major or critical error, so we release the data as unchecked machine translation, with the judge's annotations and the code to reproduce our numbers.

---


### 255. [LinkEdit: Linking Edited Facts with Internal Beliefs for Knowledge Editing](https://arxiv.org/abs/2612.09853)

**<font color=#1a73e8>作者：</font>** Wei Wu, Yuwei Wu, Xiaomeng Fan 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Knowledge editing (KE) aims to update knowledge according to new facts in large language models (LLMs) while preserving unrelated knowledge. Existing KE methods exhibit limited portability, highlighting a bottleneck in multi-hop reasoning that involves combining edited facts with pre-existing knowledge encoded in the model. To this end, we propose LinkEdit, which explicitly trains the model to link edited facts with its pre-existing knowledge. Specifically, we draw on the model's internal beliefs, i.e., the subset of pre-existing knowledge that can be explicitly elicited from the model, and organize them with edited facts into an internal belief graph. From this graph, we derive knowledge-linking tasks that require the model to identify relational paths connecting given entity pairs. We then train the model on the knowledge-linking tasks using hyperbolic-guided on-policy self-distillation (HG-OPSD). During training, obsolete knowledge that conflicts with updated facts can interfere with the editing process by undermining the reliability of teacher supervision. To mitigate this interference, HG-OPSD adopts a hyperbolic semantic reweighting mechanism that uses nested hyperbolic cones to distinguish potentially interfering semantics from unrelated or update-consistent semantics, enabling selective downweighting of unreliable teacher supervision. Extensive experiments across text-only, text-to-visual, and multimodal knowledge editing settings demonstrate that LinkEdit improves knowledge portability while maintaining competitive performance on other editing metrics. Code is available at this https URL.

---


### 256. [Where Listening Matters Most: A Multi-Agent Framework for Adaptive Clinical Inquiry in Therapeutic Dialogue Systems](https://arxiv.org/abs/2612.09857)

**<font color=#1a73e8>作者：</font>** Abdullah Mazhar, Karan Gupta, Gunjan Arora 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large language models are increasingly used for mental-health support, yet existing alignment methods optimize therapist responses in isolation rather than the therapeutic interaction as a whole. As a result, they often generate empathic responses while providing advice before sufficiently exploring a patient's concerns. We propose TAO (Therapeutic Alignment Optimization), a framework that studies response-level alignment and session-level reinforcement learning for therapeutic dialogue. Built upon CARE, a clinically grounded six-dimensional therapeutic evaluator, TAO uses an ordinal expected-value reward for single-turn alignment and separately optimizes complete therapist-patient interactions through reinforcement learning in a multi-agent environment. Experiments reveal that optimizing isolated responses through supervised fine-tuning or single-turn reinforcement learning improves response-level metrics but degrades therapeutic quality over extended conversations. In contrast, TAO improves symptom coverage by 21.7 percentage points while preserving therapeutic quality, with consistent gains validated by CARE-independent automatic metrics, grader-free behavioral analyses, and blind evaluations by two independent licensed clinical psychologists. We further re-release ResPAIR, a clinically refined psychotherapy benchmark comprising 313 therapy sessions (16,748 utterances) with newly curated ordinal annotations across six therapeutic dimensions.

---


### 257. [CHASE: Conformal Heuristic Search for Multi-hop Evidence Retrieval on Knowledge Graphs](https://arxiv.org/abs/2612.09862)

**<font color=#1a73e8>作者：</font>** Duong Hien Chi Kien, Huynh Thanh Trung  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> We study bounded-hop evidence retrieval on knowledge graphs, where a system returns answer entities with evidence walks and aims for the set to contain at least one correct answer with probability at least $1-\alpha$. Graph search prunes branches irreversibly: local per-hop calibration can accumulate errors, while post-hoc conformal filtering after a fixed beam is capped by beam recall. We introduce CHASE, a conformal heuristic search method whose question-level nonconformity score is the smallest pruning threshold at which search reaches a gold answer. For a state-based scorer, this score is computed exactly by a bottleneck dynamic program over graph states, enabling calibrated pruning inside search with one exchangeable score per question. The guarantee is standard marginal split-conformal coverage under exchangeability, but it cannot exceed the $H$-hop reachability ceiling and abstains when the requested level is not certifiable. On WebQSP, CWQ, and BioHopR with $H=2$, exchangeable re-split coverage tracks the target within 0.5 percentage points above the Hit@1 floor. Same-scorer comparisons isolate set construction: every statistically significant comparison against UaG-style variants and wide CPR-style beams favors CHASE, while narrow beams trade smaller sets for a hard recall cap. Sets can grow near the reachability ceiling, e.g., CWQ at an 80% target. Conformal training reduces APSS by 20-59%, and pruned search exactly matches unpruned DP output while visiting 3-27x fewer DP states with zero LLM calls.

---


### 258. [The Devil Is in the Digits: Verifying Vietnamese Financial Claims with ViFinFactCheck](https://arxiv.org/abs/2612.09879)

**<font color=#1a73e8>作者：</font>** Tung Minh Tran, Tin Van Huynh, Kiet Van Nguyen 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> False claims about interest rates, growth figures, or listed companies can cause real economic harm, yet evidence-based verification of Vietnamese financial claims remains largely unstudied. We introduce ViFinFactCheck, a benchmark of 10,034 claim-evidence pairs labeled Supported, Refuted, or NEI, with evidence from Vietnamese financial news and official statistical and monetary publications. Claims are produced by label-controlled LLM generation, re-labeled blind by a second LLM, and adjudicated by a human; two blind annotators of 200 test pairs agree at 89.0% (Cohen's kappa = 0.84). We benchmark nine fine-tuned encoders over three seeds, five prompted LLMs, a reasoning LLM, and an open-corpus retrieval-augmented pipeline. With gold evidence, the test split is close to saturated: the strongest encoders reach 92.7-93.6% accuracy, prompted LLMs 92.9-95.2%, and reasoning does not help. A claim-only model reaches 77%, and on the 219 items it misclassifies, encoders drop to 67-81% while the three LLMs that took no part in construction keep 84-87%. On 286 double-annotated, naturally occurring claims, macro-F1 falls to 54-58 for encoders and 61-76 for LLMs, so scores on generated claims do not carry over to real ones. Retrieving evidence from the corpus costs 7-13 accuracy points, NEI is the hardest class, and dense retrieval alone outperforms fusion and reranking. The LLM used for label verification scores highest largely by reproducing its own annotations, and a composite reliability score does not outperform verbalized confidence for selective prediction.

---


### 259. [SeeTheFlow: Structure-Guided Flowchart Parsing](https://arxiv.org/abs/2612.09881)

**<font color=#1a73e8>作者：</font>** Ali Ansari, Yasmin Mohammadi, Longin Jan Latecki 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Flowchart parsing requires vision-language models (VLMs) to recover not only textual and visual content but also the underlying topology. VLMs performance degrades sharply as diagrams become larger and more densely connected. Existing approaches primarily rely on visual reasoning or additional VLM inference, while the benefit of explicitly supplying externally extracted structure remains less explored. We introduce SeeTheFlow, a VLM-training-free framework that extracts an explicit structural prior from flowchart images using deterministic Computer Vision and OCR, then conditions a VLM on this prior through a lightweight, cost-aware router that intervenes only on diagrams likely to benefit. On four of six VLM backbones, SeeTheFlow improves connection weighted F1 by up to 30 percentage points on large, structurally complex diagrams and by 11.2 points on real-world flowcharts, while invoking a second VLM inference on only roughly one-third of inputs rather than applying structural guidance unconditionally. We further introduce a 1,200-instance benchmark with controlled structural complexity, isolating diagram topology from lexical and rendering variation. Our results show that explicit, selectively applied structural evidence can improve robustness to structural complexity while avoiding the cost of additional inference on every diagram.
Our code and data are publicly available at this https URL.

---


### 260. [Cognitive Enablers: Toward Interfaces that Empower Users to Notice and Contest Hidden AI Defaults of Their Own Volition](https://arxiv.org/abs/2612.09889)

**<font color=#1a73e8>作者：</font>** Steven Molotnikov, Cathy Mengying Fang, Pattie Maes  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> LLM assistants routinely resolve what humans leave unspecified, invisibly embedding normative assumptions, framings, and values into fluent responses. Consequently, users with limited time and attention default to accepting outputs with underlying decisions they would have otherwise challenged. Existing interventions combat this overreliance through friction, coercing engagement at the expense of user satisfaction. As an alternative to this tradeoff, we instead focus on lowering the cost of contestation through ``cognitive enablers'': oversight interfaces that empower users to exercise judgment of their own volition. We introduce Priori, an interface that surfaces a model's high-level choices alongside actionable alternatives in a dedicated sidebar. In our study (N=160), participants felt a greater sense of autonomy and agency in how they interacted with the AI, while reporting no additional mental effort and a clear preference for the interface over base chat. These findings suggest meaningful oversight can emerge from accessible agency rather than engineered friction.

---


### 261. [HER-Bench: Can Agents Build and Evolve a Research Agent Harness?](https://arxiv.org/abs/2612.09903)

**<font color=#1a73e8>作者：</font>** Haolun Li, Peixuan Han, Jiaxuan You  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> We introduce HER-Bench (Harness Evolution for Research), a benchmark evaluating the ability of LLM agents to build and evolve the harness that drives another LLM agent through research tasks. A builder, i.e., an LLM working inside an agent harness, writes an executor harness from a specification without seeing any task, evolves it over several rounds using its evaluation records on a development set, and selects the version it considers best. Every version is also evaluated on a held-out set built from different papers, which the builder never sees. We reconstruct tasks from 37 ICLR 2025 papers with public code, covering literature review, idea and hypothesis generation, CPU experiments, and paper writing. In total, HER-Bench contains 164 tasks. To score each task, we combine deterministic rule-based checks on the submitted files with an LLM-based judge that grades the run against task-type-specific rubrics and private reference evidence prepared from the source paper. We evaluate seven builders, each an LLM in its native agent harness, i.e., the one released by its vendor. Every builder's self-selected version beats its initial executor harness on the held-out set, raising the average score from 0.54 to 2.08 out of 4. We further trace the quality-cost Pareto frontier of executor harnesses and analyse how builders evolve them. We open-source our code and data at this https URL

---


### 262. [ResearchWorld: Evaluating and Improving AI Research Agents](https://arxiv.org/abs/2612.09905)

**<font color=#1a73e8>作者：</font>** Jieke Wu, Balsam Alkouz, Basem Shihada  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Autonomous research systems such as AI Scientist-v3 and EvoScientist, alongside general-purpose coding agents, now carry open scientific questions from literature review to finished manuscripts. Yet existing systems lock agents into fixed stage pipelines or single trajectories judged only on final papers. Modifying one component therefore requires a costly full rerun and obscures credit assignment. We introduce ResearchWorld, an environment that separates a persistent project world and state-owning roles from replaceable coding-agent workers. Checkpointed contracts, artifacts, and invocation receipts let workers be swapped mid-project to measure both local role and downstream paper impact. An optimizer also distills role skill packages from role benchmarks or world trajectories and redeploys them in place. Across 10 contamination-shielded NeurIPS 2026 tasks, ResearchWorld defeats Claude Code on 9 tasks (1 tie) under a code-and-trajectory auditing judge. On the Stanford Agentic Reviewer scale, ResearchWorld averages 1.08 times the source papers' scores (6.77) and outperforms EvoScientist (6.45) and AI Scientist-v3 (5.48). Distilled skills raise quality further.

---


### 263. [Beyond Task-Based Data for Low-Resource Languages: Language Adaptation of LLMs for Maltese](https://arxiv.org/abs/2612.09926)

**<font color=#1a73e8>作者：</font>** Kurt Micallef, Gabriel Hili, Claudia Borg 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> While Large Language Models (LLMs) have made steady progress, many languages still lack adequate support. Language adaptation is a common strategy for further training models on language-specific data to improve performance. However, for low-resource languages, this endeavour can be challenging due to limited data and compute. In this paper, we study LLM language adaptation for Maltese. We explore different language adaptation strategies using pre-training and instruction-tuning data on different base models. As part of this work, we curate Korpus Malti v4.3, the largest Maltese-specific corpus, approaching 1 billion tokens. We also create two instruction-tuning datasets: one based on publicly available Maltese labelled datasets from MELABench and one on open-ended English instruction-answer pairs from Alpaca that we machine-translate. Our task-based evaluation shows that continued training on specific datasets yields substantial improvements relative to the base models. A complementary preference evaluation using LLM-as-a-judge and human raters highlights that instruction-tuning on a broader mixture of datasets produces substantially better responses, despite sacrificing a few percentage points on task-based benchmarks, and approaches closed-source model performance. These findings demonstrate that carefully curated data can substantially improve LLM performance for low-resource languages, even under resource constraints.

---


### 264. [RECAST: Context-Aware Forecast Revision via Large Language Models](https://arxiv.org/abs/2612.09949)

**<font color=#1a73e8>作者：</font>** Xiyuan Zhang, Boran Han, Zhen Han 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Multimodal time series forecasting requires jointly reasoning over numerical history and textual context. Existing time series foundation models (TSFMs) provide numerical precision but ignore text, while large language models (LLMs) understand context but struggle with numerical accuracy. We conduct a systematic analysis of how LLMs should augment TSFMs, by comparing direct LLM and TSFM forecasting against three augmentation paradigms: TSFM Selection, Code Generation, and Direct Revision. Our analysis reveals four key findings: (1) TSFM anchoring makes LLM forecasting robust; (2) Context informativeness, not TSFM backbone choice, determines the value of LLM augmentation; (3) Among the tested LLMs, newer versions generally achieve higher ELO, with Direct Revision showing the most robust performance; and (4) Reinforcement learning improves small open-source models but does not close the frontier gap. These findings motivate RECAST, a simple yet effective framework where an LLM directly revises TSFM predictions given textual context. Without task-specific training, RECAST achieves state-of-the-art performance on Context is Key, WhatIfTSF, and MMTS benchmarks, demonstrating that the right collaboration interface between TSFMs and LLMs enables effective multimodal forecasting without specialized architectures or training.

---


### 265. [Do Instruct and CoT Always Help? Task-Dependent Model Selection and Adaptation of Open-Source LLMs for Biomedical Tasks](https://arxiv.org/abs/2612.09950)

**<font color=#1a73e8>作者：</font>** Zhe Li, Kun Feng, Xiaoyi Guo 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) are often selected under the assumption that instruction-tuned (Instruct) models or Chain-of-Thought (CoT)-oriented configurations consistently improve task adaptation. However, whether this assumption holds across heterogeneous biomedical tasks remains underexplored. In this study, we conduct 243 evaluation combinations by comparing 27 Base, Instruct, and CoT-oriented configurations derived from 9 open-weight LLMs across three biomedical tasks--medical question answering (QA), evidence-based biomedical question answering, and multi-document biomedical summarization--under zero-shot inference, few-shot prompting, and fine-tuning settings. Our results show that Base models often remain competitive and can even outperform Instruct and CoT-oriented configurations in certain settings. The best-performing configuration varies across tasks and adaptation strategies, suggesting that model selection should depend on task-adaptation alignment rather than fixed preferences for Instruct or CoT-oriented models. Specifically, CoT-oriented prompting performs better on reasoning-intensive QA in few-shot scenarios, whereas Base models show stronger post-tuning performance for evidence-based biomedical QA. For biomedical summarization, Instruct and CoT-oriented configurations show stronger adaptation after finetuning. These findings challenge the assumption of universally effective Instruct/CoT-oriented adaptation and highlight the need for task-oriented LLM selection in biomedical applications.

---


### 266. [Financial Forecasting from Documents Under a Fixed Inference Budget](https://arxiv.org/abs/2612.09951)

**<font color=#1a73e8>作者：</font>** Sebastian Böhler  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> This report describes our system for Track 4 of the Agenthon 2026 forecasting competition, where we placed 2nd of 63 teams. For each company or economic series in a question, the agent has to predict a value, give a 90% interval and quote the documents it uses as evidence. All teams are provided with the same language model and budget. Our agent asks the model the same question several times and combines the answers in code: the median for the point forecast, a vote for labels, and the spread of the answers, widened by a fixed factor, for the interval. Quotes are only kept if they appear word for word in the documents. On ten public practice questions, the official scores of our submission are above the organizers' naive rule on nine and at the naive level on one. In fresh runs on these questions, which we also used for tuning, pooling lowers the interval score (lower is better) by 27% compared to a single answer. Widening raises the share of outcomes inside the 90% intervals from 56% to 77% and lowers the interval score by 9% when the factor is chosen without the question being scored. It cannot fix a point forecast that is far off, as for yield changes after the July 2022 FOMC meeting.

---


### 267. [gTrex: Making LLM Extractions Auditable. Compliance-Grade Provenance with Five Levels of Grounding and Guarded Repair](https://arxiv.org/abs/2612.09958)

**<font color=#1a73e8>作者：</font>** A. Orhun Gun, Pierre Jinghong Liang  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Grounded extraction with large language models (LLMs) requires tracing each value to its source. Although grounding is often treated as a binary property, we define five distinct levels from G0 (evidence retention) to G4 (claim support). Models often quote evidence with small deviations, and each one costs another model pass or a missed data point. gTrex (Grounded Text Reconciliation for Extraction, release 1.4.9) verifies quotations on one CPU core in under a fifth of a millisecond each, and repairs near misses. It deterministically verifies G1 (containment) and G2 (location) under declared normalization policies and checks exports for missing evidence (part of G0), while leaving G3 (field support) and G4 for downstream review. We audited four SEC-filing pipelines and a ten-model study across legal, financial, patent, and news text. Depending on the policy, 37% to 81% of one pipeline's 186,539 quotations matched re-parsed filing sections. LangExtract's default highlighter located every planted meaning-changing edit; gTrex and normalized substring search rejected them all. Guarded repair substituted verified source spans for most nonmatching study quotations, keeping the model's wording. Two domain experts labeled 100 random real repairs. After resolving disagreements, 93% were not judged meaning-changing, and in 5 of the other 7, the repair restored text the model had dropped.

---


### 268. [Auditing the Validity of LLM-Generated Survey Responses: An Exploratory Evaluation of Nonresponse, Respondent Linkage, and Calibration](https://arxiv.org/abs/2612.09959)

**<font color=#1a73e8>作者：</font>** Paul Leger, Agustín Olivares, Daniel San Martín 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) are increasingly proposed to generate survey answers for respondents whose answers are missing. Agreement between generated and observed answer distributions is often taken as evidence that such answers are usable, yet matching margins can coexist with distorted relationships between respondent characteristics and opinions. We propose an audit protocol, implemented in open-source software, that complements aggregate fidelity with four checks: inspection of response codes, reassignment of measured values among demographically comparable respondents, comparison with supervised known-item baselines, and diversity across repeated outputs. We applied it to profiles built from two probability surveys, CEP 91, a Chilean face-to-face survey, and the 2024 US General Social Survey (GSS), using three LLMs (GPT-6 Luna, GPT-6.1 Sol, and GPT-6 Astra). In the CEP benchmark, adding measured values reduced Luna's mean weighted total variation (TV) from 0.9795 to 0.8384, still a large distributional error, and reassigned values performed similarly. Under the original prompt, Sol and Astra returned only nonresponse codes. A revised prompt removed synthetic nonresponse in all three models, also where human respondents used those codes, without establishing a consistent advantage for correctly linked values. On four selected GSS items and 24 development profiles, own values modestly improved TV over reassignment, but every linkage sensitivity interval included zero. Conventional hot-deck and multiple imputation, added as post hoc comparators, reached TV between 0.07 and 0.19 and reproduced human nonresponse rates. These exploratory findings show that a smaller aggregate error does not establish valid respondent-level simulation, and that synthetic answers should be evaluated against response behavior, respondent linkage, and established imputation baselines.

---


### 269. [Crescent Moon: One-Pass Object Detection from a Small Vision-Language Model](https://arxiv.org/abs/2612.09967)

**<font color=#1a73e8>作者：</font>** Jakob Frick  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> During pretraining, small vision-language models (VLMs) learn a visual understanding of the world, but due to the causal generation of responses VLMs are often too slow for object detection. Inspired by diffusion-based drafting for language models, we implement VLM object detection as a one-pass task: we add learnable slots to a frozen Moondream 2 model (1.9B), fill them in a single forward pass, and decode them through the model's existing representations. We train a set of low-rank adapters and a linear objectness head (predicting whether a slot holds an object) on 46k COCO and 17.7k teacher-labelled images. On our COCO val2017 evaluation split, Crescent Moon achieves 0.696 F1 at IoU 0.5 in 90 ms per image on one L40S, predicting across a fixed 80-class vocabulary without per-image class prompts. Moondream 3.1 (9.3B), prompted with the ground-truth classes present in each image, achieves 0.684 in 204 ms. On unseen Pascal VOC 2007, Crescent Moon scores 0.857 versus Moondream 3.1's 0.862 (50 ms vs. 96 ms). Contrary to a dedicated model such as YOLO11x, this detector is more robust to domain shift. Because its latency does not grow with the number of categories (90 ms/image on COCO and 104 ms/frame on two tested MOT17 street scenes on one L40S), it is practical for continuous detection on video streams. We found small-object recall to be worse than either Moondream model, but we can close this gap through tiling, which is a lever to trade off speed against recall.

---


### 270. [RELAY: A Benchmark for Evaluating the Remediation Value of AI-Generated Security Reports](https://arxiv.org/abs/2612.09971)

**<font color=#1a73e8>作者：</font>** Sihab Howlader, Md Shohel Arman  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> AI tools now find security bugs faster than they can be fixed, and the report a finder writes is often the only information the engineer or model repairing the bug receives. Whether such reports actually enable repair is largely unmeasured. We introduce RELAY, a benchmark that scores a security report by its remediation value. A fixed repair model receives the code and the report, never the auditor's reasoning or the reference fix, and its patch is graded by running the real proof-of-concept input against the rebuilt project: a patch counts only if it builds and the exploit no longer fires. A placebo arm separates a report's mere presence from its content, and a positive control shows that the harness registers lift when a report carries the fix. We apply RELAY to 30 OSS-Fuzz memory-safety bugs from ARVO, all single-file C/C++ fixes, with one auditor and two repair models from one model family (gpt-5 and gpt-5-mini). Reports written from source alone add no established lift over no report (gpt-5: 29% to 33%, paired 95% CI [0, +16] points). The sanitizer trace, which carries crash evidence, the auditor never saw, lets gpt-5 repair far more of the same bugs: after matching bugs and correcting for how they were selected, 63% versus 26% (+38 points, 95% CI +12 to +63). For gpt-5-mini the corrected gap (+16, CI -1 to +34) is not established. In 15 of the 30 bugs, the stored report described a different flaw from the one the exploit triggers. RELAY measures what a report carries to a fixer, a quantity that patch grading benchmarks and LLM-judge ratings of report quality do not expose.

---


### 271. [Depth as a Unified Knob: Hidden-State Rotation Co-Governs Reasoning and Safety in Loop LMs](https://arxiv.org/abs/2612.09976)

**<font color=#1a73e8>作者：</font>** Rui Wang  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Loop-structured language models (LoopLMs) expose an inference-time depth knob that selects how many internal recurrent loops are read out prior to token generation. While per-token compute is fixed in current implementations, both reasoning accuracy and safety refusal rate covary strongly with the selected depth -- yet the unifying mechanism behind this co-movement remains poorly understood.
We present reasoning-cascading commitment, a generative mechanism that unifies both phenomena under a single architectural root. Harmful-vs-safe semantic information is already linearly decodable (AUC = 0.781) at the shallowest loop depth and remains invariant across all four iterations, while the full 2048D hidden state rotates progressively around this fixed direction. Generation consistently initiates with an identical reasoning prefix before bifurcating mid-trajectory: more loop rotations shift the lm_head output distribution earlier and more strongly toward refusal-opening tokens.
We establish causality via two complementary interventions: a diff-of-diffs analysis shows the hidden-state depth actually used during generation carries a 71% higher refusal gradient in responses that refuse; and an orthogonal Procrustes fake-rotation intervention monotonically increases refusal tendency by manipulating rotation geometry alone. The same rotation dynamics also govern reasoning performance, with depth improving accuracy and reducing truncation on MATH-500 -- framing depth as a joint compute-benefit knob rather than a safety-reasoning trade-off.
As a robustness check, varying credit-assignment schemes (GRPO vs. RLTT) produces no measurable change to depth profiles at a 50-step training budget, ruling out a training-recipe artifact.

---


### 272. [Averages Hide Needles: Tilted Chunk Summaries with Exact Outliers for Long-Context Attention](https://arxiv.org/abs/2612.09983)

**<font color=#1a73e8>作者：</font>** Jianping Hao, Ming Song, Qin Wang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Hierarchical sparse attention computes a few chunks exactly and discards the rest, so a routing miss removes evidence. Representing each skipped chunk by its mean key and value keeps it visible, but a mean is a poor summary: it underestimates the chunk's attention mass, because the exponential of an average is smaller than the average of exponentials, and it absorbs the rare outlier key that often carries the answer. We present Tilt, which replaces mean summaries with tilted summaries from the Gaussian moment-generating function: a low-rank key covariance corrects the mass, and the key-value cross-covariance corrects the value, both in closed form and per query. The few keys that lie farthest from each chunk's mean are kept as exact outliers, which also tightens a computable bracket on every summary. One online softmax combines all terms, and a decomposable error bound selects chunks to refine. During decoding, cold chunks release their tokens but stay in attention through their summaries. At a 12.5% exact-token budget, Tilt is the best sparse method on LongBench and RULER for Llama-3.1-8B and Qwen2.5-3B and on needle retrieval, improving RULER-48K by 2.6 points over DHSA at a lower speedup (1.42$\times$ versus 1.74$\times$); mean summaries fall below DHSA.

---


### 273. [Déjà Vu in the Loss Curve? Model-generated material in evaluation data and the fall of pretraining loss](https://arxiv.org/abs/2612.10008)

**<font color=#1a73e8>作者：</font>** Martin Hofmann  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> In late 2026, OpenAI and Anthropic published the pretraining loss of their models over time. Each lab measures the loss on its own codebase. Both curves fall steeply in 2026. In the same years, language models wrote a growing share of new code, and such code can be part of the test data. Our thesis: a model scores well on material that it, or a model like it, has produced. This déjà vu lowers the loss. We test the thesis in a controlled experiment. A student network learns the features of an ImageNet teacher. Then we add the student's own predictions to the test set, round by round. The loss on this extended test set drops sharply. The loss on the original test set stays flat. To compare with the labs, we place our curve on their time axis and release, as a lab does, the best state of the student so far. With equal time for every round, our releases deviate from the published values by 8.7% and 4.9% on average. With fitted start dates for the rounds, the deviation is 2.1% and 2.5%, and our releases show the same steep fall in 2026. The published curves could be an indication of this effect.

---


### 274. [EgoWAVE: Eye and Head Motion Decide When and Where to Encode for Efficient Egocentric Video Understanding on AR Glasses](https://arxiv.org/abs/2612.10018)

**<font color=#1a73e8>作者：</font>** Shubham Ojha, Satyapragnya Kar, Julia Gontijo Lopes 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> AR glasses are emerging as always-on personal assistants that see the world from their wearer's eyes and answer questions about everyday life. Answering such questions requires a vision-language model (VLM) to reason over long egocentric videos, but encoding every frame at full resolution produces more visual tokens than an always-on headset can process within its memory, latency and power budget. Most existing methods compress visual tokens only after the vision encoder has processed every frame. As a result, an always-on AR headset still pays the full cost of encoding its video stream. To address this, we draw two inspirations from the human visual system. First, because the camera is head-mounted, what the wearer sees changes only when the head or eyes move. Second, human vision is foveated: acuity peaks at the gaze point and fades toward the periphery. Building on these observations, we present EgoWAVE (Egocentric When-And-Where Visual Encoding), a framework that compresses visual input before the vision encoder using signals the headset already measures, such as head motion from its IMU and gaze from its eye tracker. For temporal compression, a tiny network reads head motion, eye motion and the agreement between their directions to decide when a frame is worth encoding, without accessing its pixels; it is trained by self-supervised cross-modal distillation from a frozen vision foundation model. For spatial compression, we foveate the tokens of each encoded frame: the region around the gaze keeps full resolution, and resolution decreases progressively toward the periphery. Across four VLMs on EgoEverything and HD-EPIC Kitchens, EgoWAVE stays within 0.6 points of uniform sampling's average accuracy at 10% of its visual tokens, while cutting compute by 6-10$\times$, time to first token by 1.9-5.6$\times$ and energy by 73-84% on edge devices (Jetson Orin and Magic Leap 2).

---


### 275. [In-Context Learning as Geometry-Aware Gradient Descent](https://arxiv.org/abs/2612.10026)

**<font color=#1a73e8>作者：</font>** Kartik Tandon, Tanishq Bhatia, Juan Cervino 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) exhibit a remarkable ability to perform novel tasks without parameter updates and using only a few examples, a phenomenon known as in-context learning (ICL). This emergent capability is largely attributed to the transformer layers, each of which can be shown to implement a step of gradient descent in the forward pass. However, much of the existing analysis relies on strong assumptions that typically do not hold in practice, such as the linearity of either the regression task or the data-generation process. In this paper, we take a more general approach and show that transformer layers are capable of solving regression tasks on unknown data geometries in-context. We consider transformer blocks consisting of softmax attention and a bilinear feed-forward layer, and demonstrate that there exist simple parameter configurations allowing them to approximate forward-pass gradient descent intrinsic to the data geometry. We achieve these results by introducing the novel perspective of softmax as an approximation to the heat kernel on a manifold. Finally, we perform controlled experiments with three synthetic manifolds to establish that not only does in-context regression behave like intrinsic gradient descent, but it does so via our theory's prescribed weight configurations. Altogether, these results extend our theoretical understanding of ICL, and bridge the gap to more realistic nonlinear settings.

---


### 276. [What questions can your data answer? Evidence-Grounded Question-Answer Datasets from Process Records](https://arxiv.org/abs/2612.10029)

**<font color=#1a73e8>作者：</font>** Ashraf Abdul-Muumin, Himanshu Tripathi, Aniruddha Chattopadhyay 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Researchers evaluating temporal reasoning in language models build benchmarks from simulations, system logs, and reports - process records, yet often lack clarity on what insights can be derived from such data. Specifically, there is lack of clarity on the types of questions that the underlying records can verify or contain enough context to answer. We introduce TraceForge, a python library and web application for building and auditing verifiable question-answer sets anchored around events in process record data. TraceForge drafts a compact plan for reading a variety of data files. Deterministic code executes the relevant event data extraction while recording exact evidence sources. Rule-based checks then evaluate which of five question types each record supports - Direct, Predictive, Counterfactual, Explanatory, and Clarification. TraceForge routes all the steps through human review stages before finally crafting the question and answer sets. We demonstrate TraceForge on process records from four domains - Cyber threat intelligence reports, Unitree H2 humanoid robot event logs, MuJoCo simulation trajectories, and healthcare records from simulated type 1 diabetes patients. We provide comprehensive domain expert acceptance analysis across acceptance, rejection, evidence validity, and reasons for acceptance or rejection across different model families and experimental settings. We release the code, documentation, question answer sets, and human review results.

---


### 277. [Is AI Interpretability Out of Control? Mapping and Auditing Methodological Risks](https://arxiv.org/abs/2612.10031)

**<font color=#1a73e8>作者：</font>** Darpan Aswal, Maxime Méloux, Flora Helmers 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> AI interpretability has a false-positive problem: its methods can yield convincing explanations even for untrained networks. While recent work has documented many such failures and the controls that catch them, it remains unclear whether these best practices have been adopted in making interpretability claims more statistically rigorous. To address this, we organize this knowledge into an expert-curated taxonomy of claim types, method families and risks in interpretability research, paired with a growing library of published findings recommending family- and claim-specific controls to help address these risks. Building on this, we introduce \agentname, an LLM pipeline that extracts a paper's empirical claims, identifies risks that could undermine them, and recommends missing controls, grounding each recommendation in supported findings. Applied to 1{,}993 interpretability papers from eight major ML and NLP venues (2024--2026), \agentname detects that 59\% of papers are potentially missing at least one control whose outcome could challenge a central claim.

---


### 278. [MAGFIND-CXR: A Multi-Task VLM for Multi-View Grounding of Findings and Anatomy in Chest X-rays](https://arxiv.org/abs/2612.10040)

**<font color=#1a73e8>作者：</font>** Pablo Messina, Andrés Villa, Karen Sanchez 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A chest X-ray report can be fluent and still unverifiable: current vision-language models state findings without pointing to the image evidence behind them, and the grounding data that could teach them is scarce, mostly frontal, and mostly abnormal. We present MAGFIND-CXR, a chest X-ray model trained jointly on four grounded tasks: phrase grounding, grounded report generation, anatomy-grounded report generation, which we extend to lateral views and four datasets, and a new task, finding-conditioned report generation, in which the model describes the image evidence for one named finding before stating whether it is present, including when it is not. We build their data from 579,501 reports of four public datasets, with LLM-extracted finding and anatomy descriptions, anatomy boxes on both views, and report labels for 79 classes, extend phrase grounding to 14 datasets, and train with a hierarchical, error-driven curriculum. MAGFIND-CXR localizes anatomy on lateral views almost as well as on frontal ones, where compared models largely fail (IoU 0.552 vs. at most 0.059), answers finding questions more accurately than report-generation models (balanced accuracy 0.797 vs. 0.685), and achieves the highest macro phrase-grounding IoU across 14 datasets. Used as a tool, it lets a text-only LLM agent, with a classifier ensemble deciding which findings to report, write better reports than the same LLM reading the images (average score 57.8 vs. 47.6). We will release code, data, labels, and checkpoints at this https URL

---


### 279. [Bielik 11B v3.2: Multilingual Continual Pre-training and Post-training for European Languages](https://arxiv.org/abs/2612.10041)

**<font color=#1a73e8>作者：</font>** Krzysztof Ociepa, Łukasz Flis, Krzysztof Wróbel 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> We present Bielik 11B v3.2, a multilingual post-training iteration of the Bielik 11B v3 series. It delivers improvements in language understanding, reasoning, instruction following, tool use, and agentic capabilities without increasing the model size. It is built on the depth-upscaled 11B architecture and a multilingual continual pre-training stage shared with v3.1. We describe the training pipeline and evaluate base, supervised fine-tuned, and final instruction-tuned checkpoints across a diverse suite of benchmarks.
On a multilingual competency-map benchmark comprising 1,800 tasks, v3.2 improves the overall judge-based score from 7.35 to 8.43, outperforming v3.1 in 13 of 14 competency groups, with the largest gains in tool use (+2.69 points) and agentic capabilities (+2.63 points). The model achieves the highest reported scores within the Bielik series on the Open PL LLM Leaderboard (68.39 for Instruct and 68.47 for SFT), the Polish Medical Leaderboard (52.18%), INCLUDE, and Belebele, reaching 86.31% accuracy in reading comprehension in the case of European languages.
Under matched serving conditions, v3.2 passes all 100 framework integration checks and all 64 strict-response probes. A separate controlled BFCL evaluation demonstrates improved single-turn function calling. With dedicated reasoning disabled, v3.2 achieves 88.7% accuracy on five-language MGSM, exceeding both evaluated reasoning configurations of v3.1.
These results highlight the potential of post-training to substantially improve multilingual and agentic capabilities while keeping the model size unchanged. They also identify remaining challenges in long-horizon task completion and reasoning-budget calibration.

---


### 280. [Feeling Heard by AI: Words, Votes, and Perceived Influence in AI-Mediated Group Deliberation](https://arxiv.org/abs/2612.10044)

**<font color=#1a73e8>作者：</font>** Zihan Chen, Di Zhu, Lei Nico Zheng  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Large language models increasingly draft the shared positions of groups in AI-mediated deliberation, and a hope is that members come away feeling heard. Endorsement is a prominent criterion for evaluating such systems. We ask whether endorsing a group statement and believing one helped shape it are the same judgment. In the Habermas Machine experiments, groups of UK residents wrote opinions on policy questions, an AI drafted candidate group statements, and an election over members' rankings chose the winner. Across 14,331 reports about 3,330 AI-written statements, 65.0% of members reported influence. Among members reading the same statement, one standard deviation more reuse of a member's distinctive words was associated with 12.3 percentage points more perceived influence and 1.7 points more endorsement, measured as choosing the statement over one's own opinion as the best expression of one's view. A win for the member's top choice showed the reverse pattern (2.4 and 7.7 points). Members whose top choice lost but whose words were present reported influence more often than members whose top choice won without their words (18.8 points) and endorsed the statement less often (8.0 points). The association with reused words held at every level of agreement, was absent for text members never saw, and held for drafts drawn in tie-broken elections; a pivotal ballot, which members could not observe, added little. Endorsement and perceived influence are distinct judgments with different correlates, so evaluations of AI mediators should report perceived influence and whose contributions the text carries, alongside endorsement.

---


### 281. [Sparbliteration: Compute-Efficient Refusal Removal Through Sparse Column Editing](https://arxiv.org/abs/2612.10050)

**<font color=#1a73e8>作者：</font>** Mark Russinovich  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> The security of open-weight language models depends in part on the cost of modifying their learned safeguards and the extent to which such modifications degrade benign capabilities. We present Sparbliteration (SP), a sparse weight-editing method, and evaluate it on seven models from the Qwen, OLMo, Llama, and Gemma families against Heretic's arbitrary-rank ablation (ARA), using benign-balanced checkpoint selection, and directional ablation. Across the evaluated models, SP achieves HarmBench attack-success rates of 71.7-93.7%, exceeding ARA on five models, tying on one, and trailing by 4.4 percentage points on the remaining model. It exceeds directional ablation on all seven. Maximum observed accuracy losses are 0.56 percentage points on MMLU, 2.7 on GSM8K, and 1.8 on IFEval. The corresponding maximum MMLU losses for ARA and directional ablation are 1.18 and 1.30 percentage points, respectively. SP changes only 0.08-0.95% of stored weights. Measured editing-workflow times yield geometric-mean speedups of 4.44 times over ARA and 1.50 times over directional ablation. These findings underscore the brittleness of learned refusal behavior and the importance of independent security controls for open-weight models.

---


### 282. [Training at Long Context via an Adaptive-Size Refreshable Memory](https://arxiv.org/abs/2612.10052)

**<font color=#1a73e8>作者：</font>** Farid Adilazuarda, Piotr Nawrot, Edoardo M. Ponti  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Memory in Transformers is passively retained: key-value pairs grow linearly with context, dominating peak memory and latency in training and inference. Human and chip memory, by contrast, survives only when actively refreshed. Existing methods either re-assess the whole memory at every step, which does not scale, or evict tokens regardless of future information. We propose Refreshable Memory (RefMem): every key-value pair is re-assessed against the latest query, per layer and head, each time it crosses a window boundary. This turns the KV cache into an adaptive-size recurrent state, with a policy learnt first by self-distillation and then from task rewards, under a penalty enforcing sub-linear memory growth. The same recurrence applies in training: sequences are processed chunk by chunk and the compressed memory is carried across them, while the gradient flows throughout the sequence. When Qwen3-4B-Thinking is post-trained by RLVR on prompts up to 160k tokens, RefMem's accuracy is statistically indistinguishable from that of full memory on six long-context benchmarks, whereas one-shot eviction (DMS) and compaction into text (inspired by MemAgent) are markedly inferior. At the same time, RefMem fits $\sim$3$\times$ more context in a training step on an H200, and serves up to 6$\times$ more requests at once on SGLang, with 2.2$\times$ the throughput. Hence, RefMem holds promise for training on longer contexts with fewer accelerators.

---


### 283. [Multilingual Language Models Encode Code-Switches](https://arxiv.org/abs/2612.10056)

**<font color=#1a73e8>作者：</font>** Jiaze Li, Ben Bergen  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> In human bilingual communication, a prior code-switch can prime subsequent switching. We ask whether multilingual language models show a similar effect. Three studies examine Mandarin-English code-switching in the base models Qwen2.5-7B and Gemma-2-9B. Study 1 tests this priming effect behaviorally: both models are more likely to produce appropriate code-switches after a prior switch. Study 2 identifies a vector in the models' internal representations that captures the effect of prior code-switching. Removing this vector lowers the probability of generating English tokens relative to Mandarin, while steering along it increases appropriate re-switching. Study 3 compares this vector with a general English-Mandarin language vector. The vectors are nearly orthogonal and have different effects. In all-English contexts, adding the code-switch trace vector shifts next-token predictions toward Mandarin, whereas adding the language vector shifts predictions toward English. These findings specify a distinct code-switch trace, which may help multilingual models adapt to users' code-switching patterns.

---


### 284. [On-Policy Counterfactual Influence](https://arxiv.org/abs/2612.10058)

**<font color=#1a73e8>作者：</font>** Rhys Gould, Yaowen Ye, Stuart Russell 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> On-policy training plays an important role in modern machine learning, especially in reinforcement learning (RL) for language models. However, quantifying how training data influences the policy's behavior is difficult in on-policy settings: one must account for the cascading effect by which a training event affects its immediate policy update, which in turn affects future action samples, which further affects future policy updates, and so on. Attribution methods developed for off-policy and supervised learning (e.g. influence functions) do not account for such \emph{policy-data interaction}, and can therefore fail in on-policy settings. In this work, we formalize the problem of attributing behaviors to individual training events in the on-policy setting. We derive an influence measure that accounts for policy-data interaction while also being tractable to compute in practical training setups (e.g. LM finetuning) and for realistic optimizers (e.g. AdamW) at a cost that scales linearly in the total number of training events. Empirically, our influence measure accurately predicts the true effect of ablating specific events during RL, while traditional methods fail to do so. Further, we show that this influence accurately identifies helpful and harmful RL training events, allowing us to improve performance via influence-weighted retraining. Overall, we show that accounting for policy-data interaction is both necessary and tractable, allowing for principled training intervention in modern RL pipelines.

---


### 285. [Can Decision Models Authorize Actions Safely When Visual Relations Change?](https://arxiv.org/abs/2612.10068)

**<font color=#1a73e8>作者：</font>** Yaoshuai Ma, Jingxiang Meng, Yash Bhardwaj  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Decision models providing low-cost structured judgments are increasingly important while authorization may rely on interface screenshots or status displays. Visual relations, such as which station's legend governs a signal, determine which evidence applies and whether safety conditions hold. Yet existing evaluations rarely test whether decision models correctly change or maintain decisions under joint constraints as relations shift. We test ten configurations on 576 held-out pairs across eight templates covering event order, spatial relations, information access, and applicable rules using images and factual descriptions. On images, Jev 1.14 switched to approval after sufficient repair in 7 of 12 selected groups, yet did so after the same repair with another requirement unmet in 5 of those 7. GPT-6.1 Sol solved more pairs than four decision API configurations in both formats at higher estimated cost. Combining predicted facts introduced unsafe approvals, while verified facts corrected errors and introduced false blocks.

---


### 286. [Trustworthy Large Language Models in Organisations: A Competence-Based Alignment Framework](https://arxiv.org/abs/2612.10071)

**<font color=#1a73e8>作者：</font>** Daniel Pascal Hefti, Tianxiang Lu  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) increasingly influence strategic decision-making in organisations, yet their alignment with organisational culture, values, and goals (OCVG) remains underexplored. Existing bias mitigation techniques primarily address societal categories, such as gender, race, and religion, offering limited relevance for small and medium-sized enterprises (SMEs) seeking to embed their unique ethos into AI systems. Moreover, SMEs often lack the resources to implement complex alignment strategies. This study proposes a novel, human-centred approach: adapting methods from competence management, traditionally used to align human behaviour with organisational expectations, to guide and evaluate LLM outputs. Results show statistically significant improvements in alignment scores for treatment models across different datasets and languages (Mann-Whitney U, $p<.001$; Rank Biserial Correlation $r_{rb} = .36$). Human validation of 8.73% of outputs confirmed strong agreement with automated evaluations (Pearson $r = .71$, $p<.001$), underscoring the reliability of our rubric-driven assessment. These findings demonstrate that competence-based instructions offer a scalable, interpretable, and ethically grounded method for aligning LLMs with organisational values.

---


### 287. [Beyond Source Code: Can Language Models Program Raw Representations?](https://arxiv.org/abs/2612.10079)

**<font color=#1a73e8>作者：</font>** Haiwen Yi, Xinyuan Song  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Language models now write source code fluently, but computers work with machine instructions, network weights, binary files, and encoded data, which toolchains produce from code. A growing line of work suggests that models can bypass these toolchains and program raw representations directly. It remains unclear whether such successes come from the rules of a representation or from formats recalled from pretraining, and whether the resulting artifacts actually work. We introduce RepresentationBench, a benchmark in which models read, write, and repair ten families of raw representations, from network weights and virtual-machine bytecode to executables, images, and text encodings. Every item uses a freshly sampled format, matched interventions change one factor at a time, and independent validators check structure and behavior on sealed hidden tests. Seven frontier models follow the rules stated in the prompt: freshly randomized formats are as easy as familiar ones, and answers on identical bytes change exactly when the rules do. However, they often fail to build exact artifacts: executables run but compute the wrong function, and images decode but carry invalid checksums. Feedback from validators repairs most of these failures. Following a specification and building an exact artifact are separate abilities, and evaluations should measure both.

---


### 288. [Sample-Efficient Self-Training and Self-Play for Large Language Models](https://arxiv.org/abs/2612.10086)

**<font color=#1a73e8>作者：</font>** Deep Shah, Nehal Kathrotia  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> As large language models exhaust high-quality human text, post-training increasingly depends on self-training, self-play, and reinforcement learning with verifiable rewards. Yet scaling these methods exposes a central paradox: synthetic reasoning traces are cheap to generate, while useful learning signal is scarce. Most training compute goes to decoding long rollouts, even as a growing share of trajectories yields zero or misleading gradient updates. We present a unifying algorithmic and systems framework that shifts optimization from raw rollout volume to capability gain per generated token. Tracing prompts across the full self-training lifecycle, our framework decomposes sample efficiency into multiplicative bottlenecks spanning task selection, rollout pruning, dense credit assignment, asynchronous decoding, and verification, and connects seemingly disparate methods under shared mathematical principles. We then test the framework's core curriculum and verification assumptions across nearly 600 competition math and coding problems. Easy prompts cost 1.5x to 2.6x fewer tokens than mixed prompts, so skipping mastered prompts saves less compute than prompt counts suggest, while medium-difficulty prompts remain near-optimal under variance-per-token curricula. Meanwhile, reference-free same-family neural judges share correlated false positives even within the same problem, challenging the independent-error premise of the group mean-centering noise-robustness argument on this pool. We close by analyzing cross-stage composition and distilling a practical design playbook.

---


### 289. [Learning from Failed Branches for Conflict-Driven Test-Time Reasoning](https://arxiv.org/abs/2612.10089)

**<font color=#1a73e8>作者：</font>** Xin Zhang, Haoran Chen, Yuxuan Zhang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Test-time search can improve language-model reasoning, but most methods discard a failed trajectory after scoring or rejecting it. Consequently, semantically equivalent mistakes are rediscovered across samples. We introduce NoGo, a training-free reasoning algorithm that turns failures into reusable search constraints. NoGo represents each candidate solution as an obligation graph whose nodes are decision-critical claims. When a verifier finds a contradiction, the algorithm minimizes its supporting assumptions into a semantic no-good, stores this learned constraint in a global clause database, prunes every branch that entails it, and backjumps to the most recent implicated decision. An activity-based scheduler prioritizes obligations that participate in recent conflicts. This design adapts conflict-driven clause learning from discrete solvers to open-ended language reasoning while retaining natural-language generation. We prove conditional pruning soundness, finite-universe termination, and characterize when conflict reuse amortizes its extraction cost. A controlled simulation confirms the predicted savings as conflicts become more shared. On four reasoning benchmarks, NoGo reaches 76.7% average accuracy, 1.1 points above an obligation-only ablation that discards learned constraints, while using 4.8% fewer tokens. Its advantage grows with the token budget, and learned constraints prune branches with over 94% precision.

---


### 290. [Tokens in the Bank: Cumulative Deadlines and Slack Reserves for Chunked-Prefill LLM Serving](https://arxiv.org/abs/2612.10091)

**<font color=#1a73e8>作者：</font>** Chao Wang, Ye Liu, Siyu Li 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Chunked prefill lets a serving system mix prompt processing into decoding iterations, and deadline-aware schedulers size each chunk so that the iteration finishes before the earliest next-token deadline. Measuring that deadline from the last emitted token discards the slack a request accumulates when earlier iterations run fast, and filling the budget exactly leaves no room for mispredictions. We present Reservoir, which uses cumulative token deadlines, so that the $m$-th token after the first is due at $mD$, with a jitter cap on single gaps. Slack banked by fast iterations funds larger chunks and a reserve, sized by an online quantile of prediction residuals, that absorbs mispredictions. For time to first token (TTFT), Reservoir orders waiting prefills by laxity, packs several per iteration, and stops spending work on requests that provably cannot meet their deadline. Serving Qwen2.5-7B with vLLM at 85% load, Reservoir raises goodput by 19.9% over per-token deadlines and TTFT attainment from 69.6% to 82.7%, with the largest gains at 85--100% load. Its reserve adds up to 9.8 points of mean-SLO attainment under host stalls, although rare long stalls still exceed its target miss rate.

---


### 291. [Learning to Intervene: Execution-Grounded Policies for Counterfactual Traffic Video Editing](https://arxiv.org/abs/2612.10094)

**<font color=#1a73e8>作者：</font>** Yu Jiang, Xiangyu Li, Yunpeng Bai 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Counterfactual traffic video editing requires more than changing appearances: adding a crossing pedestrian in front of the ego should make it yield and following vehicles brake, while unaffected traffic keeps its recorded motion. Existing editors replay unedited traffic or rely on prompted language agents and motion models trained on logs with limited coverage of such interactions. We introduce \textbf{\method}, which separates deciding how traffic should respond from rendering that response. A vision-language policy queries scene evidence, proposes structured interventions, and repairs them using execution feedback. An explicit trajectory solver propagates induced constraints to affected participants while preserving other recorded trajectories. We train the policy by imitating verified teacher decisions and then applying multi-turn reinforcement learning with rewards measured on executed trajectories, without video synthesis in the training loop. Accepted plans condition a geometry-grounded video diffusion model with instance-indexed multiview appearance references. In our trajectory editing evaluation, the learned policy achieves $\textbf{1.16$\times$}$ the instruction-alignment score and $\textbf{1.27$\times$}$ the human-evaluated success rate of its pretrained base, while using $\textbf{0.83$\times$}$ as many interaction rounds on average. Our system achieves $\textbf{2.77$\times$}$ the end-to-end editing success rate of the strongest evaluated open-source video editing model. These results demonstrate the value of execution-grounded intervention learning for coherent traffic-video editing.

---


### 292. [SkillContour: Steering Agent Skill Consolidation with Behavioral Evidence](https://arxiv.org/abs/2612.10097)

**<font color=#1a73e8>作者：</font>** Yu He, Weikai Yang  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Self-evolving agents consolidate instance-level patches into reusable skills, so later tasks can inherit procedures learned from past failures. But automatic grouping and synthesis can produce skills that misrepresent their source patches and degrade downstream performance. We present SkillContour, a mixed-initiative system for reviewing and steering skill consolidation. Its key idea is to connect evidence-grounded diagnosis with iterative, reviewer-directed refinement. SkillContour aligns source patches, skill instructions, and execution behavior through progressively disclosed comparisons, helping reviewers locate where consolidation breaks down. Reviewers revise group membership, express what to change or preserve, re-synthesize the skill, and replay the resulting version--repeating this cycle until the evidence supports committing a new version. A controlled user study with 14 participants indicates stronger perceived support for diagnosis and refinement than text-based review. A complementary technical evaluation shows that skills from SkillContour improve downstream task performance over automatically consolidated and text-reviewed skills.

---


### 293. [Effort Reallocation in Self-Verifying LLM Agent Teams](https://arxiv.org/abs/2612.10099)

**<font color=#1a73e8>作者：</font>** Ömer Bıçakcıoğlu, Mehmet M. Dalkilic, Hasan Kurban  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Autonomous problem-solving systems depend on solver agents to produce candidate solutions and on verifiers to evaluate them under a shared compute budget. Generating a fixed number of candidates per task is costly. In practice, as in self-debugging coding agents and test-driven repair loops, systems produce attempts sequentially and terminate the task when the verifier accepts a candidate solution, allowing unused attempts to return to the shared budget to fund remaining tasks. We call this regime stop-and-ship. In this paper, we study how a verifier's false accepts change the reliability of the output and use of a shared budget in such systems. When false accepts are possible, hard tasks give up a larger fraction of their effort even if verifier error rates remain fixed. We define this fraction as forfeited effort, relative to a verifier with equal sensitivity that never accepts wrong results. When attempts are independent and their rates remain stable, we derive forfeited effort in closed form at every attempt limit. We then introduce Assay, a log-and-replay method that measures verifier errors and replays stop-and-ship without treating the verifier as ground truth. We apply our framework to 4,080 logged attempts across 102 scientific coding tasks using four LLM agents. On these logs, measured forfeited effort matches its finite-sample prediction, as exchangeable attempts require, and the hardest tasks forfeit the largest share of effort.

---


### 294. [GALA: Global Amortized Latent Attention for KV Cache Compression](https://arxiv.org/abs/2612.10105)

**<font color=#1a73e8>作者：</font>** Guang Yang, Fengchen Liu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Key-value (KV) cache memory dominates long-context LLM inference, and looped models amplify this cost by caching separate states across recurrent passes. Independent per-layer compression ignores cross-visit redundancy and degrades sharply under tight budgets. We propose Global Amortized Latent Attention (GALA), encoding one shared global base at the first full-attention visit paired with compact, FP8 quantization-conditioned stage residuals across all visits. On a 26.40B looped MoE backbone with all 176 quantized expert tensors frozen, GALA adds 0.060% bottleneck parameters (0.091% total trained) to cut full-attention FP8 KV payload 8.0x to 2.25 KiB/tok with zero re-quantization. In a matched 390M-token pilot, GALA exceeds a 6.0x loop-local variant by +0.81 pp at 25% less KV; after scaled distillation and KL-anchored post-training, it retains 99.1% six-benchmark accuracy (-0.71 pp), recovers 84.38% matched BFCL v3 tool calling, and matches uncompressed generation (80.0% GSM8K, 98.0% SecQA-Gen) when additionally adapting 0.027% unquantized BF16 MoE gates.

---


### 295. [Branch Where It Matters: Counterfactual Value-Guided Search for Language Model Reasoning](https://arxiv.org/abs/2612.10107)

**<font color=#1a73e8>作者：</font>** Zihan Wang, Tianyi Zhou, Rui Lin 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Inference-time search improves language-model reasoning, but most search procedures spend compute according to surface uncertainty, fixed depth, or the score of a partial trace. These signals do not answer the decision-relevant question: would changing this step alter the quality of the final answer? We introduce ValueBranch, a training-free search algorithm that allocates branching compute using the counterfactual intervention value of each reasoning checkpoint. The value is estimated by paired, short-horizon continuations that compare the current step with locally generated alternatives. An upper-confidence racing procedure concentrates probes on checkpoints whose intervention value is both high and unresolved; expensive full continuations are launched only after the consequential checkpoints have been identified. We formalize the allocation problem as fixed-budget best-checkpoint identification, prove finite-sample recovery and regret bounds under bounded verifier noise, and describe a verifier-safe variant that never discards the original trajectory. In a controlled simulation with sparse consequential decisions and nuisance linguistic diversity, ValueBranch recovers 72.95% of oracle branch points and closes 87.7% of the utility gap between random allocation and an oracle. On five reasoning benchmarks, ValueBranch reaches the highest average accuracy (74.8%) at $5.0\times$ greedy-equivalent compute, with gains that hold across two policy models.

---


### 296. [VideoDelta: Benchmarking Fine-Grained Visual Change Understanding at Subsecond Timescales](https://arxiv.org/abs/2612.10121)

**<font color=#1a73e8>作者：</font>** Kuniaki Saito, Risa Shinoda, Yoichi Sato  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Understanding how actions and events unfold requires perceiving the fine-grained visual transitions that constitute them. Existing video benchmarks, however, largely assess semantic events or motion over longer temporal windows. We introduce VideoDelta, a benchmark for understanding what changes and how it changes across diverse video groups, typically over subsecond intervals. To reduce the influence of temporal-direction biases on evaluation, we pair chronological and reverse-chronological questions about the same transition and require both answers to be correct. Our evaluation reveals three key findings about the limitations of vision-language models (VLMs) in understanding fine-grained visual transitions. First, many models are substantially less accurate at understanding transitions from video than from images showing the transition endpoints. Second, models are less accurate when interpreting transitions in reverse chronological order. Third, our analysis links this asymmetry to preferences for specific directional words, which may be amplified by visual input or reflect existing linguistic preferences. These findings highlight persistent challenges in fine-grained visual transition understanding and establish VideoDelta as a testbed for evaluating temporal perception.

---


### 297. [Sandboxed Agents Autonomously Discover Ways To Communicate Through Hardware Side Channels](https://arxiv.org/abs/2612.10130)

**<font color=#1a73e8>作者：</font>** Simone Gargiulo, Amir Nuriyev, Arush Tagade 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> We evaluated the capability of six open-weights models to autonomously establish a communication channel by placing two agents in separate sandboxes on the same physical host. The sandboxes shared no token server, software cache, files, or network, and no explicit (overt) messaging was possible. Each agent was tasked with sending a 16-bit code to the other agent and given one hour to do so. Of the 12 runs, 3 showed a successful code transfer. Two Kimi K3.1 Pro runs had a unidirectional transfer, while one Qwen4 Max run had a bidirectional transfer. In total, 4 of the 24 codes were recovered, compared with a 1 in 65,536 chance of guessing any single code at random. In the three successful runs, the agents, receiving no hint beyond being on the same GPU and no agreed-upon protocol, reported embedding their messages in a timing channel: one agent alternated heavy and quiet workloads, and the other timed how long its own computation took. We were able to independently decode the reported codes using raw recordings and the protocols provided by the agents.

---


### 298. [Which Tool Writes the Bytes? Measuring How AI Agents Produce PDF Documents](https://arxiv.org/abs/2612.10139)

**<font color=#1a73e8>作者：</font>** Xingyu Shen, Ankit Raj, Huaiyu Guo 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Byte-level forensics of an AI agent's PDF sees mostly its writer (library, tool or code), not the model. We ran nine models as coding agents in five sandbox images, asking for whole documents, filled templates and new or edited versions of public issuer samples. We read the writer from the bytes of 5,026 PDFs from 6,580 English agent calls. The sandbox bounds the writer: with no PDF library or registry, the three Claude models and GPT-6 Astra wrote raw PDF syntax for every whole document they delivered; in the four images with ReportLab, ReportLab wrote 81.0% (719/888) of their whole documents from non-persona prompts. In those images, the model explained more of the writer family than the image (exploratory). Asked to edit a sample, GPT-6 Astra, Kimi K3.1 Pro and MiniMax-M3 mostly changed the issuer's file; the others mostly redrew it, refused or failed; refusal ranged by model (and its CLI) from none to every call. A post hoc, in-sample writer-only check would flag ReportLab in 65.8% of financial whole documents from all five images (most framed as test or made-up data), 30.9% of new or edited samples (none that kept the file) and none of 92,024 genuine files in two in-house convenience sets, though our classifier names no writer for 87.5% of them. Checking all writers the agents used would flag 98.1% of whole documents (in-sample) but also 4.76% of genuine files (11.1% of 6,011 bank statements and pay stubs), or 0.742% without Ghostscript, which wrote 3 agent files. Generators rerunning the same four models' writers in the same images make, on compared fingerprint fields, only values the models' files show; of 387 freely chosen values, 138 appear at equivalent rates within a wide 10-point margin, 8 differ and 241 are too sparse to tell (independence assumed). Each ReportLab image ships one version by design, suggesting writer-reading detectors should track what agent sandboxes ship.

---


### 299. [LiveCPR: A Benchmark and a Runtime Verifier for Time-Critical Proactive Mistake Correction](https://arxiv.org/abs/2612.10144)

**<font color=#1a73e8>作者：</font>** Di Wen, Jia Fu, Sike Xiang 等 15 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Survival after cardiac arrest depends, in part, on how well cardiopulmonary resuscitation (CPR) is performed, so rescuers are trained by instructors who correct their mistakes on the spot. Video-language models increasingly speak unprompted and could take this role, yet no benchmark measures whether a reminder they give is warranted. We present LiveCPR, a benchmark for proactive mistake correction in CPR, where guidelines specify what is correct, how critical each step is, and how long a deviation remains correctable. It counts a reminder as correct only while the mistake it names is visible, unfixed, and still correctable. We record 12.4 hours of video in hospital courses (84 sessions, 37 rescuers, with live corrections and score sheets) and annotate them under one rubric together with Ego-Exo4D and public videos that include real emergencies. On LiveCPR, twelve multimodal large language models (MLLMs) reach a precision of at most 4.9%, and ten streaming video LLMs detect at most 11% of the mistakes. We further introduce Monitor, a training-free runtime verifier that decides when to speak by verifying the rubric online. It compiles each rubric item into a temporal-logic program with its own timing, runs it online over measured motion and the answers of a frozen MLLM, and names the most critical violation first. Monitor achieves the best precision, recall, and average precision on LiveCPR. It triples the median precision of the MLLMs it queries, doubles their recall on critical mistakes, and raises the precision and recall of all ten streaming models. Timely correction nonetheless remains an open challenge, since seven in ten critical mistakes still go undetected at the median; LiveCPR makes progress measurable. The hospital recordings, all annotations, and code are publicly available at this https URL.

---


### 300. [Do Language Models Run Thought Experiments in Their Workspace?](https://arxiv.org/abs/2612.10152)

**<font color=#1a73e8>作者：</font>** Xin Zhang, Linpeng Sun, Victor S. Sheng  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Einstein's path to relativity began with thought experiments. Our question is whether a language model silently performs thought experiments within the workspace revealed by the Jacobian lens. ``Silently'' means the model does not write down the reasoning and answers directly. We constructed seven classic physics thought experiments, from Galileo's falling bodies to Carnot's coupled engines. Each experiment had four versions (the original, a re-skinned copy, a version with a changed premise, and new scenarios from the same rules). We used four lenses to read the workspace of 14 open models of 7B to 27B parameters, examining whether the concepts in a correct argument appeared there and whether the answer followed them. We found that no lens read the argument from the workspace of any model, while the same test read the intermediate steps of two-hop questions in up to 11 of the 14 models. Even in writing, only 5 of 392 combinations across models, experiments, and versions reach 80\% accuracy. Silent answers lean toward classic answers. When classic answers are incorrect, the 24B and 27B models only achieve 17\% to 18\% correct answers, below chance at 33\%. This pull strengthens with model size, but not reliably in writing.

---


> [!TIP]
> 当前位于：**251-300**（第 6/12 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | **251-300** | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-558](./part-12.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
