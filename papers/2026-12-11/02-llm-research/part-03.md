# 🧠 大模型相关研究 | 2026年12月11日

> 本类共 **235** 篇论文：已确认 **211** 篇，待复核 **24** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**101-150**（第 3/5 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | **101-150** | [151-200](./part-04.md) | [201-235](./part-05.md)

---

### 101. [Scaling Trajectory Evolution for Long-Horizon Search Agents](https://arxiv.org/abs/2612.14636)

**<font color=#1a73e8>作者：</font>** Jiajie Jin, Shihong Yi, Zhuohui Sheng 等 14 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large language models increasingly act as long-horizon search agents that gather evidence and coordinate tool use over many interaction turns. Training these agents relies on high-quality interaction trajectories, commonly synthesized through rejection sampling fine-tuning (RFT). Standard RFT generates and filters complete rollouts independently, repeatedly acquiring overlapping information without reusing intermediate progress to explore alternative decisions. We propose Graph-based Rejection Sampling Fine-Tuning (G-RFT), a framework that uses cross-trajectory experience to guide selective continuation. G-RFT extracts facts from tool observations and aligns semantically equivalent information in a cross-trajectory information graph while preserving each trajectory's complete interaction history. It then uses advantage-weighted action entropy to prioritize continuation points where subsequent actions differ in both semantics and observed returns. These returns account for answer correctness and the acquisition of relevant information beyond the retained prefix. From each selected point, G-RFT retains the parent prefix, generates a new suffix, and updates the graph to guide further exploration. Even trajectories with incorrect final answers contribute evidence for later selection. Synthesis uses a frozen generator without access to token probabilities, and filtered demonstrations are used for supervised fine-tuning. Across five search benchmarks, G-RFT raises average scores over RFT from 25.38 to 27.42 on Qwen3-8B and from 36.06 to 38.65 on Qwen3-14B, also outperforming RFT+ with LLM-based trajectory selection. At comparable synthesis cost, G-RFT produces approximately 1.9 times as many correct new trajectories as independent sampling. Further scaling analyses show continued gains in downstream performance and trajectory quality as the synthesis budget increases.

---


### 102. [Measured Intervention Value Depends on the Evaluation Setting: Attribution in Discriminative VLM Hallucination Benchmarks](https://arxiv.org/abs/2612.14640)

**<font color=#1a73e8>作者：</font>** MinSeong Kang, YoungJoon Yoo  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Inference-time interventions improve VLM accuracy on discriminative hallucination benchmarks, but an accuracy gain does not show that the intervention adds sample-specific information about the ground-truth answer. We measure this information as Residual Intervention Value (RIV): the held-out log-loss reduction when a label predictor also receives the intervention response (the change in the Yes-No margin). Measured RIV depends on three choices: retained baseline information, source-image grouping, and predictor family. A compressed baseline creates apparent value even when the response is fully determined by the baseline state, because the response restores what was omitted. Our matched-predictor evaluation declares all three choices, matches folds, preprocessing, and selection between the two predictors, and allows selection to return the response-free predictor. On POPE, XGBoost NLL-RIV ($10^{-3}$) for LLaVA-1.5/VGA falls from $+57.5$ in a compressed, question-level setting to $-0.9$ once the baseline margin is retained and images are grouped. PAI, M3ID, and VGA on a 13B backbone show the same drop. The gap repeats across partitions and is not reproduced by logistic, spline-logistic, or MLP predictors. The evaluation does not return zero by construction: on AMBER, three of four backbone-intervention pairs keep positive NLL-RIV across alternative references and repeated grouped partitions, including LLaVA-1.5/VAF, which lowers accuracy. RIV therefore complements accuracy rather than ranking interventions, and an attribution claim holds only under the retained baseline information, transfer unit, and predictor family it declares.

---


### 103. [RoboEscape: A Physical Escape-Room Benchmark for Diagnosing Dual-System VLAs](https://arxiv.org/abs/2612.14646)

**<font color=#1a73e8>作者：</font>** Sungwoong Kim, Donghoon Kang, Jaemin Lee 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> A dual-system robot can fail because its planner chose the wrong subgoal or because its policy could not execute the right one, and end-to-end success does not tell the two apart. We present RoboEscape, a benchmark of chained escape-room puzzles in Isaac Sim in which a mobile manipulator must discover clues and prerequisites and then physically act on them. RoboEscape diagnoses failures in two ways: it replaces the planner (System 2) or the executor (System 1) with a privileged reference at the subgoal handoff, and it reports success along six difficulty axes rated by humans rather than derived from model success. With execution supplied by the reference, the best of eight VLM planners escape one scenario, but none solves more than one of five puzzles in another; learned VLA executors succeed on 43% to 73% of puzzle trials. RoboEscape Dojo (RED), the accompanying platform, drives the simulated and real FFW-SG2 through one LeRobot and ROS 2 interface.

---


### 104. [SeeChem: A Diagnostic Benchmark for 3D Chemical Reasoning in Vision-Language Models](https://arxiv.org/abs/2612.14655)

**<font color=#1a73e8>作者：</font>** Mingxian Li, Kun Xiang, Xiao Dong 等 13 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-language models (VLMs) have shown promising performance on chemistry tasks involving molecular understanding and scientific reasoning. However, existing chemistry benchmarks mainly focus on molecular graphs, 2D structures, spectroscopy, and experimental procedures, leaving 3D molecular reasoning underexplored. 3D molecular structures encode essential spatial relationships for stereochemistry and reaction geometry, providing a stringent test of whether VLMs can integrate visual perception with chemical knowledge. We introduce SeeChem, a diagnostic benchmark for evaluating 3D molecular reasoning in VLMs. Using shared molecular instances across tasks, SeeChem organizes evaluation into three stages: spatial relation identification, chemical rule application, and integrated chemical reasoning. The benchmark covers two categories: stereochemical reasoning, including CIP priority and Re/Si face assignment, and conformational and reaction-geometry reasoning, including torsional preferences, E2 antiperiplanar geometry, and Bürgi--Dunitz attack geometry. We evaluate 13 VLMs, including two closed-source and 11 open-source models, and find fragmented 3D molecular reasoning. Among open-source models, Qwen3-VL-32B achieves the highest overall accuracy of 25.60%. Our stage-wise analysis reveals a hierarchical failure pattern: most reasoning chains fail first during spatial-relation identification, indicating that recovering task-relevant 3D information remains a primary challenge. Furthermore, even after correctly identifying spatial relationships and applying chemical rules, integrated reasoning remains substantially more difficult, showing that intermediate judgments do not reliably translate into final conclusions. By distinguishing these failure modes, SeeChem moves beyond model ranking to reveal where 3D molecular reasoning breaks down.

---


### 105. [VEC-TTA: Visual-Evidence-Calibrated Test-Time Adaptation for Compact Multimodal Language Models](https://arxiv.org/abs/2612.14657)

**<font color=#1a73e8>作者：</font>** Chen He, Ping Hu, Lei Wang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Test-time computation provides an opportunity to improve multimodal large language models (MLLMs) beyond their pretrained capabilities. However, reinforcing model predictions does not ensure that the resulting answers are driven by query-relevant visual evidence. Models can favor answers elicited without visual evidence even when the original image is present, and retain original answers after critical visual evidence is altered. To address these limitations, we propose Visual Evidence Calibrated Test-Time Adaptation (VEC-TTA), an instance-specific adaptation framework for compact MLLMs that performs temporary low-rank updates while keeping the backbone frozen. Specifically, VEC-TTA comprises three complementary modules: (1) Query-Conditioned Evidence Elicitation (QEE), which constructs pseudo-supervision from the current image--query instance; (2) Invariant Evidence Consolidation (IEC), which supplements answer fitting with visual consistency, jointly fitting pseudo-targets and aligning predictions across online content-preserving views; and (3) Counterfactual Evidence Calibration (CEC),which constrains persistent answer support by encouraging stronger support for the same pseudo-target when visual content is present than when it is removed. Experiments on two compact MLLMs across multiple benchmarks show consistent improvements over representative test-time methods.

---


### 106. [EpisodicBench: Do Multimodal Embedding Models Really Understand Videos?](https://arxiv.org/abs/2612.14662)

**<font color=#1a73e8>作者：</font>** Yu Huang, Yibo Yan, Jiejian Zhang 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Existing video retrieval benchmarks primarily evaluate whether models can match textual descriptions with visual content. However, in real-world, people rarely search for videos by recalling literal descriptions. Instead, they retrieve videos by remembering meaningful and abstractive episodes. Since multimodal embedding models has become the dominant component in modern retrieval system, the discrepancy raises a fundamental question: \textit{Do they truly understand videos like human beings?} To answer this question, we introduce \textbf{EpisodicBench}, the \textit{first} benchmark to systematically evaluate the capability of MLLM-based embedding models to represent complex video semantics under the \textbf{Partially Relevant Video Retrieval} (PRVR) setting. EpisodicBench contains diverse untrimmed videos spanning multiple domains and pairs them with episodic queries derived from temporally grounded dense captions. Unlike conventional description level queries, episodic queries evaluate whether the embedded representation can capture implicit intentions, causal relations, and high level semantics beyond explicit visual observations. Experimental results demonstrate that current state-of-the-art multimodal embedding models still struggle to retrieve videos from such episodic queries, since \textbf{none of them achieves an R@1 above 50\%}. Further analyses examine the impact of the audio modality and different query characteristics and video properties, revealing key challenges for video retrieval beyond description matching.

---


### 107. [From AI-ready to Agent-ready: Towards New Paradigm of Scientific Data Sharing in Agentic AI Era](https://arxiv.org/abs/2612.14701)

**<font color=#1a73e8>作者：</font>** Yuanchun Zhou, Hengshu Zhu, Hao Wang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Next-generation artificial intelligence (AI) is evolving from LLM-based applications toward agentic AI systems with autonomous perception, planning, decision-making, and execution capabilities. Meanwhile, the service of scientific data sharing is shifting from "whether scientists can find and access data" to "whether they can use those data effectively to make new scientific discoveries". Based on this background, the concept of AI-ready scientific data has emerged, aiming to address the key question of how AI models can use scientific data. In the agentic AI era, AI for Science (AI4S) applications further require scientific data to be autonomously discovered, understood, evaluated and traced by AI agents. This paper proposes the new concept of agent-ready scientific data and develops the PACT principles as its basic requirements. It further puts forward a new agent-ready scientific data sharing service design based on scientific data skills. Finally, this paper suggests that China should promote the formulation of standards for scientific data skills and the development of a corresponding global sharing platform, so as to build the scientific data infrastructure and governance system for open science in the agentic AI era.

---


### 108. [Constrained Integration of LLMs into Interactive Decision-Support Systems: A Case Study on African Sleeping Sickness](https://arxiv.org/abs/2612.14702)

**<font color=#1a73e8>作者：</font>** Kevin Allain, Chansy Dieudonné Shampa, Erick Mwamba Miaka 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Integrating large language models (LLMs) into visual analytics (VA) for high-stakes decision support raises a question of how much freedom to grant, and where. Our framework places each functionality of an LLM-aided VA system on two axes, the impact of a mistake and the epistemic novelty it can add, characterises candidate implementations on a four-level scale from deterministic response to free generation, and distinguishes functionalities that drive interaction from those that produce knowledge. Designers can evaluate candidate implementations for each part of their system, weighing the benefit of granting the LLM more freedom against the negative impact of the errors that freedom permits. We apply the framework to a VA prototype for African sleeping sickness elimination in the DRC, developed through participatory workshops with programme staff. In this public health context, the LLM must be held at the constrained end of the scale, and we demonstrate how certain LLM generation can be appropriate for certain tasks.

---


### 109. [Vectaix C1: Compact Bilingual Chemistry Reasoning, Calibrated Verification, and Budget-Optimal Multi-Model Fusion](https://arxiv.org/abs/2612.14710)

**<font color=#1a73e8>作者：</font>** Shuai Wu, Zhijun Wang  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> We introduce Vectaix C1, an open-weight family of compact English and Chinese chemistry reasoning models and calibrated verifiers spanning 0.75B to 8.95B parameters: Vectaix C1 Pro (8.95B), Vectaix C1 (4.21B), Vectaix C1 Lite (0.75B), the calibrated verifier Vectaix C1 Decision (4.21B), and the 1.01B from-scratch Dense Llama control Vectaix C1 Exp. Guarded by bilingual Aho-Corasick contamination auditing, Vectaix C1 executes a four-stage full-parameter pipeline: 337.98M-token Chemistry Continued Pretraining with 12% bilingual STEM replay, ChatML Hybrid-Thinking SFT on 18,008 bilingual chemistry and olympiad problems, hard-mined verifiable GRPO across 21 deterministic quantitative chemistry generators, and post-hoc temperature-calibrated verification reaching T* = 3.4327, ECE = 0.0251, AUROC = 0.9531, and ABSTAIN F1 = 1.0000.
Specialization compresses reasoning traces by 4.3x to 4.7x down to 324-352 mean tokens with under 0.5% truncation, enabling a five-member local committee on OpenMined ScreamingFace 0.1.19 to run in 1.47x the token budget of a single verbose 9B base call with zero extra VRAM via virtual route aliases. Across all 2,785 items of official inspect-chembench with zero failures, Vectaix C1 Fusion Adjudicator reaches 0.5867 (+10.88 pp over Qwen3.5-9B nothink, p = 1.79e-28; +48.80 pp over ChemDFM-v1.5-8B) and 69.14% on open-ended numeric items (+13.99 pp, p = 2.04e-6; oracle 0.7350). On external out-of-distribution MMLU-Pro Chemistry (1,132 ten-option items), Vectaix C1 Fusion Vote achieves 0.7420 (+7.07 pp over Pro-Solo, p = 1.66e-13; +8.30 pp over Qwen3.5-9B nothink, p = 6.00e-10; oracle 0.8772). Formulating test-time orchestration as a strictly causal two-stage MILP solved with Gurobi 14.0.0 under five-fold out-of-fold validation yields up to 2.9x compute speedup, -38.7% training-free OOD compute reduction, and 94.88% selective accuracy at 50% coverage (AURC = 0.0874).

---


### 110. [Direct Mixture Optimization: Your Looped Language Model is Secretly a Finite Mixture Model](https://arxiv.org/abs/2612.14712)

**<font color=#1a73e8>作者：</font>** Ziqi Wei, Kexin Huang, Leheng Sheng 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Looped language models offer a natural way to allocate computation across tokens: one token can exit after a few recurrent steps while another continues looping. A learned exit head implicitly defines a distribution over depths, and each depth provides its own next-token distribution; together, they define the model's next-token distribution as a finite mixture. However, the commonly used expected-CE objectives under the exit distribution can be misaligned with this mixture's negative log-likelihood. We introduce Direct Mixture Optimization (DMO), which directly minimizes this mixture's negative log-likelihood. Across 80M-parameter models trained on WikiText-103 and 135M-parameter models trained on FineWeb-Edu, DMO alone improves language-modeling and downstream benchmark performance over expected-CE training with and without exit-distribution entropy regularization. DMO-trained models also exhibit more adaptive depth allocation and sometimes look ahead: after a correct next-token prediction at exit, additional loops can shift their top prediction to the second future token. Finally, we accelerate adaptive decoding through asynchronous exact KV cache completion, preserving the sampling distribution. With exit-depth KV cache reuse, models trained with DMO retain high fidelity to their generations with exact KV caches across both architectures, whereas this robustness is not consistently observed under entropy-regularized expected CE.

---


### 111. [Visitor Acceptance of a Hybrid Human-AI Walking Tour](https://arxiv.org/abs/2612.14714)

**<font color=#1a73e8>作者：</font>** Mark Bugeja, Matthew Kenely, Matthew Mangion 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Conversational technologies are reshaping heritage interpretation, yet field evidence from live guided tours remains scarce. This paper presents an exploratory pilot study of a hybrid human-AI walking tour in Valletta, Malta, in which visitors conversed with large language model (LLM) personas of historical figures alongside a licensed human guide. Post-tour questionnaires (n = 34) measured omnichannel seamlessness, parasocial interaction, narrative transportation, and perceived informational value, all showing strong internal consistency (alpha = .85-.88). Results reveal a satisfaction-preference paradox. Nearly all visitors (97%) rated the experience positively, yet a majority (53%) still preferred purely human-guided tours and only 18% preferred the hybrid format. Parasocial interaction with the historical persona, not technical seamlessness, was associated with both satisfaction and format preference. The setting constitutes a most likely case. Respondents were predominantly frequent AI users drawn from one of the EU's most AI-adopting populations, suggesting the relational barrier identified here generalises a fortiori to less AI-primed markets. Implications for persona-centred design and for the guiding profession are discussed.

---


### 112. [See Together, Understand Better, Drive Smarter: A Vision-Language Reasoning and Planning Benchmark for Cooperative Autonomous Driving](https://arxiv.org/abs/2612.14725)

**<font color=#1a73e8>作者：</font>** Ying Yuan, Wenze Zhang, Chunmian Lin 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Multimodal Large Language Models (MLLMs) have opened a new frontier for individual-vehicle intelligence, yet their potential in vehicle-infrastructure cooperation remains conspicuously untapped. At the core of this gap lies the absence of a rigorous benchmark tailored for the coupled demand of cross-view understanding and trajectory generation. To this end, we introduce CoVL-Bench, the first vision-language reasoning and planning benchmark for cooperative driving. Specifically, a human-in-the-loop pipeline is developed for heterogeneous-view alignment, enrichment, annotation and verification, resulting in CoVL-QA dataset with more than 10K viewpoint-specific scene description and 164K Q&A pairs. On the top of it, we propose CoVL-Drive, an open-ended scene comprehension and end-to-end motion planning framework that incorporates cross-view grounding (CVG) for spatially-valid correspondence with adaptive interaction modeling (AIM) for jointly spatial-temporal association across multimodal tokens. Empirical studies demonstrate that CoVL-Drive achieves the state-of-the-art reasoning and planning performance against all counterparts, with particularly substantial relative reductions in average L2 error and collision rate by 35.8% and 95.0%, respectively.

---


### 113. [SeeWorld: From Solving Physics to Seeing Physics](https://arxiv.org/abs/2612.14728)

**<font color=#1a73e8>作者：</font>** Kun Xiang, Yina Zhuang, Terry Jingchen Zhang 等 13 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We introduce SeeWorld, a benchmark for assessing how physical reasoning transfer across problem on-paper, simulated and real-world videos using 551 physically aligned problem triplets, each comprising a physics question on paper, a video of generated 3D simulation, and a real-world video recorded in our laboratory. Within each triplet, these 3 questions are based on exactly the same physical scenario. Our evaluation of frontier VLMs reveals that their strong performance on paper does not carry over to video, particularly when relevant physical states need to be inferred from real-world dynamics. For example, GPT-6.1-Sol achieves 96.4\% accuracy on paper but only 25.6\% on corresponding real-world video questions, even with a 10\% error tolerance. We further find that visual measurement is a major challenge for reasoning with simulated videos, while real-world failures more often involve selecting the wrong event or motion stage and applying inappropriate physical models that do not match the observed dynamics. We highlight that for models it's often much easier to solve a physics problem on paper than understanding the same law of physics in the real world, calling for more thorough investigation into the transfer dynamic of their physical reasoning capability.

---


### 114. [Verification of Thoughts: Leveraging Intermediate Thoughts for Unsupervised LLM Output Verification](https://arxiv.org/abs/2612.14731)

**<font color=#1a73e8>作者：</font>** Aniya Aggarwal, Shivangi Bithel, Ankush Gupta 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Verifying the factual accuracy of LLM-generated answers, particularly for complex questions involving multistep reasoning over structured data with implicit assumptions, remains challenging. Existing methods often rely on ground truth answers or do not scale to large tables. We propose an unsupervised, scalable, and automated evaluation framework that assesses factual correctness by using LLM's own reasoning steps, e.g., Chain of Thought, which consists of intermediate steps the model follows to reach its final answer. These steps guide the evaluation of whether the answer is logically derived and grounded in the data. Our approach outperforms existing baselines, offering a scalable, interpretable, and unsupervised solution to validate LLM outputs in data-rich tasks.

---


### 115. [Governing AI Agent Swarms via Cost-Aware Multi-Task Peer Prediction](https://arxiv.org/abs/2612.14735)

**<font color=#1a73e8>作者：</font>** Leon Witt, Lucy Klinger  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Governing large AI swarms requires rewarding useful computation without verifying every answer. Multi-task peer prediction offers a route by paying agents from relationships among answers across tasks. To our knowledge, we provide the first empirical study of controllers choosing provider-supplied LLM reasoning settings under these payments. We model a game where utility is reward times peer score minus token cost and evaluate six models. A five-run online comparison finds no clear accuracy advantage over raw-agreement or flat payments. In a symmetric signal model, large rewards sustain maximum-effort equilibria in which agents systematically merge distinct answers.

---


### 116. [A2SI: Designing Agent-to-Software Interfaces](https://arxiv.org/abs/2612.14773)

**<font color=#1a73e8>作者：</font>** FeiYu Wu, Xu Zheng, YiMing Dai 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Tool protocols standardize invocation syntax, yet safe execution requires application semantics absent from ordinary replies, including whether a timed-out write is in flight, breaches a risk tier, or misses unsaved desktop edits and selections. Only the application defines authoritative commit evidence, canonical resource identity, and live-session semantics, while a shared runtime preserves intent identity and enforces admission across turns. We present A2SI, deployed across six applications without upstream edits. Each Provider supplies four obligations (typed operations, canonical targets with attributed readback, risk tiers, and live-session bindings), and a unified Contract Runtime (A2SI_UNIFIED) enforces a SQLite WAL ledger, tiered TaskGrant, and Projection Handles.
On TheAgentCompany, bare A2SI outperforms raw scripting (excl. 7 cookie-affected Plane tasks: 3-rep +0.101, 5-rep +0.088, zero-cap +0.091--+0.116; local BF16 Qwen3.8-27B +0.107) and shows no significant score gap vs. LibreOffice GUI agents or raw scripting on DeepSeek-v4-pro and GLM-5.3. Full A2SI_UNIFIED (v2) averages -0.040 vs. bare A2SI (-0.025 vs. raw). Observed loss concentrates in 7 denied tasks (-0.357), while the 51 non-denied tasks average +0.004 (-0.0002 across both runs; +14% wall time; 0.83 s CPU p50). Under faults, Clean-765 WAL trials achieve 0/465 duplicates (315/315 PERSISTED, 150/150 escalated), and standalone attributed readback (no WAL lock) achieves 0/75 (2/75 false successes). TaskGrant cuts 7x amplification to 0/19 service compromises, and staged discovery cuts unauthorized calls 3.2x at 19,261 entries. Projection Handles cut visible bytes 98.0%, while live bindings double active-selection retention to 14/15 (vs. 7/15 raw/GUI). Shell isolation, unnormalized aliases, zero autonomous new_intent_after calls, concurrent edits, and vendor adoption remain open.

---


### 117. [Locating and Editing Factual Associations in Graph Transformers](https://arxiv.org/abs/2612.14774)

**<font color=#1a73e8>作者：</font>** Bingqing Liu, Wei Liu, Yuhua Li  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Graph Transformers have achieved state-of-the-art performance in complex graph learning, yet the factual knowledge encoded within their parameters remains static post-training. Updating this knowledge to correct errors or incorporate new data is essential, but conventional solution--full retraining and naive fine-tuning--are either computationally prohibitive or prone to severe catastrophic forgetting. Although knowledge editing has enabled surgical, low-cost updates in large language models, its adaptation to graph-structured data remains unexplored due to the non-Euclidean topology and complex relational dependencies inherent to graphs. In this work, we bridge this gap by introducing the first knowledge editing framework tailored for Graph Transformers. We begin with a causal mediation analysis that identifies the specific modules and layers causally responsible for retrieving factual associations. Guided by these mechanistic insights, we restrict parameter updates to localized components and formulate a targeted editing objective based on key-value remapping, which simultaneously injects new knowledge and preserves unrelated facts. We evaluate our method on eight benchmark datasets spanning three graph learning tasks: graph classification, node classification, and link prediction. The experiments systematically cover three practical scenarios: single-fact editing, multi-fact batch editing, and multi-fact sequential editing. Across all settings, our approach consistently and significantly outperforms existing adaptation strategies for knowledge updates, achieving high editing accuracy while incurring substantially lower forgetting rates on pre-trained knowledge. Code is available at this https URL.

---


### 118. [The Shelf Life of LLM Findings](https://arxiv.org/abs/2612.14811)

**<font color=#1a73e8>作者：</font>** Owen Queen, James Zou  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Published findings about large language models (LLMs) shape research, deployment decisions, and public perception about LLM capabilities. Empirical LLM research has often focused on characterizing specific failure modes to track capabilities, risks, and biases, but these studies rarely follow up on such claims as new model generations are released. In this work, we present a longitudinal re-evaluation of 50 findings across 20 models from eight developers, released between July 2024 and September 2026. We implement paper-specific tests, check reproduction against original results, and measure how much of each reference effect remains across model releases. We standardize the re-evaluation of empirical claims about LLMs across a variety of claim types, allowing us to map their persistence over successive model releases. Of the 50 findings, 22 (44%) have expired, 17 (34%) have weakened, eight (16%) persist, and three (6%) have strengthened. All nine reasoning findings have expired or weakened, whereas persistent and strengthened findings predominantly concern preferences and judgment, including sycophancy, evaluator self-preference, and nonuniform sampling. Among the 22 expired findings, we estimate that the time from publication to expiration is about 14.7 months. This work provides a framework for revisiting empirical LLM findings and updating expectations about which behaviors carry over to newer models. Through this retrospective study, we call attention to the fragility of empirical findings about LLMs, motivating new ways to dynamically test LLM failure modes.

---


### 119. [Exposing the Provenance-as-Falsity Shortcut in Fake News Video Detection via Claim-Preserving T2V Regeneration](https://arxiv.org/abs/2612.14816)

**<font color=#1a73e8>作者：</font>** Yifeng Luo, Dacheng Wen, Yingnan Cong 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reliable benchmarks are essential for developing and evaluating fake news video detection (FNVD) methods, especially as short-video platforms become major news channels and generative AI is increasingly used in both misinformation and legitimate journalism. However, existing FNVD benchmarks include AI-generated videos only as fake-news examples. Methods trained on these benchmarks may therefore learn a provenance-as-falsity shortcut, treating AI-generated content as evidence of misinformation. Consequently, they may misclassify factual AI-generated news and even penalize the transparent disclosure of AI use. Rigorously investigating this possibility requires paired authentic and AI-generated videos with the same claim and truth label. Yet, our pilot study shows that directly generating factual news videos with text-to-video models is challenging, as the models often distort news details and reduce complex events to generic footage. To overcome it, we propose ANCHOR, a role-specialized multi-agent framework that separates factual constraint extraction, shot planning, and claim-faithfulness auditing, for claim-preserving regeneration of factual news videos. Using ANCHOR, we construct FactSynth, a plug-in benchmark of 1,068 claim-matched authentic-synthetic video triplets built on FakeSV and WildFakeBench. Experiments on 11 state-of-the-art detectors show that replacing authentic videos with synthetic realizations increases false positives on verified news in 21 of 22 model-benchmark settings and flips up to 90.85\% of previously accepted real claims when provenance is disclosed. Moreover, holding visual content fixed, visible AI-generation disclosure amplifies rather than mitigates this effect. These results provide empirical evidence that current FNVD detectors are vulnerable to a provenance-as-falsity shortcut.

---


### 120. [Towards Training Compact Encoders on Large Language Model Annotated Labels to Check Disclosures in Financial Reports](https://arxiv.org/abs/2612.14819)

**<font color=#1a73e8>作者：</font>** Max Hahnbück, Tobias Deußer, Cong Zhao 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> When auditors review the notes to a German annual financial statement, they check each statutory disclosure duty of the Commercial Code (HGB) against the text of the report. We describe a pipeline that uses large language models (LLMs) offline, to write the list of duties and to label which report elements satisfy which duty, and then trains a compact sentence encoder that does the matching at inference time without any LLM calls. From the third book of the HGB we derive a 646-item checklist through LLM generation, validation and cross-model review. GPT-4.1 then labels 23,225 elements from 65,221 parsed Bundesanzeiger paragraphs and tables against the 101 notes-related duties, separating complete (strong) from partial (weak) matches. On this data we compare ten multilingual encoders under a common protocol. Untuned encoders do worse than a constant prediction of the five most frequent duties. TSDAE pretraining with a GPT-2 decoder raises every encoder above that baseline, and supervised contrastive training with two or three retrieved hard negatives brings Sensitivity@5 to 0.98--0.99. Synthetic paragraphs generated from the duty combinations seen in real data trail real data by 0.053 on average when weak labels are included, but by only 0.015 when training and evaluation use strong labels

---


### 121. [LoRA Scope: Semantic Change Probing for LoRA Search and Evaluation](https://arxiv.org/abs/2612.14821)

**<font color=#1a73e8>作者：</font>** Yuanhe Guo, Yunkai Ji, Ninghao Lu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> The rapid growth of LoRA adapters for text-to-image diffusion models has made them difficult to understand, evaluate, and search beyond thumbnails and accompanying documentation. We introduce LoRA Scope, a framework that represents each LoRA by what it changes: the CLIP-space difference between matched base and LoRA-adapted generations. It connects three complementary components via diagnostic prompts and generated images. LoUPE (LoRA Understanding through Prompt Exploration) constructs adapter-specific diagnostic prompts using LLM-guided exploration and VLM-guided refinement; the LoUPE Score measures the stability, precision, and strength of the induced changes and correlates with human judgments; and LoCAL (LoRA CLIP Aligner) aligns LoRA weight representations with CLIP embeddings of these prompts and LoRA-generated images through learned query adapters, enabling both text- and image-to-LoRA retrieval without query-time diffusion generation. On a large corpus of real-world LoRAs, LoRA Scope provides interpretable adapter characterization, human-aligned quality assessment, and scalable, metadata-free retrieval directly from LoRA weights.

---


### 122. [AgentApp: Bridging Personalized and Collective Patterns for Mobile App Usage Prediction via Collaborative LLM Agents](https://arxiv.org/abs/2612.14827)

**<font color=#1a73e8>作者：</font>** Bo Liu, Tong Li, Miao Xiao 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Mobile applications serve as essential gateways to daily services, making accurate usage prediction critical for enhancing service quality and responsiveness. In this paper, we propose AgentApp, a center-user multi-agent framework that bridges personalized and collective patterns via adaptive collaboration. Specifically, AgentApp employs a collective pattern builder on the cloud center-side to construct a behavioral knowledge base and retrieve shared usage patterns. On the local user-side, a personalized pattern profiler maintains long- and short-term memories of individual habits and intent, an app usage predictor performs context-aware reasoning by adaptively integrating collective and personalized insights, and an adaptive collaboration reflector refines the knowledge base and personalized memories while optimizing agent coordination. Evaluated on two real-world datasets, AgentApp consistently outperforms state-of-the-art baselines, with an average ACC@1 improvement of over 11\%. Further analyses demonstrate robustness and transferability, confirming that the collective knowledge base is both scalable and reusable.

---


### 123. [Linguistic Competence as Knowledge of Paradigms: Pattern-Structured Evaluation of LLMs](https://arxiv.org/abs/2612.14835)

**<font color=#1a73e8>作者：</font>** Chunyang Jiang, Paola Merlo  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Evaluation of linguistic competence in large language models often relies on binary acceptability judgments over minimal pairs, a single-bit piece of information that compresses behaviour and hides structure. We extend intrinsic evaluation with paradigm-based, pattern-structured tasks. Across 67 phenomena, pattern-based tasks separate models in 88% of cases, where minimal-pair accuracy saturates. An analysis of the error profiles shows multi-facetted, phenomenon-specific mixtures of failures and distinguishes models by how they fail, not only by how often. Also, few-shot learning produces uneven improvements across pattern categories and evaluation protocol. Our findings indicate that assessing linguistic competence in large language models cannot be summarised by a single judgment, even if referring to a single linguistic phenomenon, but is more richly described by a profile across pattern structure, error type, and task-solving protocols.

---


### 124. [Monitorability Is Not Portability: Directed Evidence for Runtime Monitor Reuse](https://arxiv.org/abs/2612.14846)

**<font color=#1a73e8>作者：</font>** Zhuang Qiang Bok, Zhongtian Sun  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> AI safety monitors cannot be assumed to remain reliable when the underlying agent changes, even when upgrading to a more capable model. Across multiple language models and agent environments, we show that previously reliable monitors can perform no better than random guessing or even mistake safe behavior for harmful behavior and vice versa. Neither greater model capability nor similarity between environments reliably predicts successful monitor reuse.
In our experiments, directly evaluating monitors on up to 20 labeled examples outperforms more sophisticated statistical prediction methods. We introduce SELECT TRUST, a framework for determining when sufficient evidence exists to reuse a monitor while controlling the risk of misplaced trust under stated assumptions. We further show that detecting harmful behavior and detecting it early enough to enable intervention are distinct challenges.
For researchers, these findings call for separating detectability, transferability and actionability in safety evaluations. For AI practitioners, they highlight the need to revalidate safeguards whenever an agent's model, tools, permissions or operating environment materially changes.

---


### 125. [Information-Extraction Enhanced Retrieval-Augmented Generation for Input-Query Determination of Surgical Risk Calculation Tools](https://arxiv.org/abs/2612.14857)

**<font color=#1a73e8>作者：</font>** Bo Yang, Konosuke Temmei, Shinji Takamune 等 17 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> It is inefficient and expensive to have clinicians manually pull information from electronic medical records (EMRs) and decide the inputs for systems like surgical risk calculators, such as extracting relevant information from multiple EMR notes for deciding whether to input "yes" or "no" for "hypertension history" or "smoking history". Recent advances in large language models (LLMs) enable context aware extraction of relevant information from EMRs, but performance is suboptimal without task-specific fine-tuning. We propose a novel pipeline with retrieval-augmented generation (RAG) enhanced by related information extracted on the basis of named entity recognition (NER) and LLMs, for determining the input queries of surgical risk calculators automatically. The proposed methodology consists of two stages with a simple idea: the first stage identifies the scope of relevant information from a certain text, while the second stage makes decisions based on the information extracted in the first stage. Using anonymized real-world hospital data, we demonstrated the effectiveness of an information-extraction-based RAG approach that identifies input values by retrieving similar information together with examples of input values achieved precision, recall, and f1-score of 0.8258, 0.8356, and 0.8073, respectively, outperforming the best baseline that uses LLMs directly, which achieved 0.6404, 0.7009, and 0.6067.

---


### 126. [MoSMaVL: Moving Object Segmentation via Motion-Aware Vision-Language Localization](https://arxiv.org/abs/2612.14860)

**<font color=#1a73e8>作者：</font>** Yifan Luo, Takafumi Matsumaru, Vibekananda Dutta 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Moving object segmentation (MOS) aims to segment objects that exhibit observable physical motion in video sequences captured by camera sensors. Existing motion- or geometry-based methods can capture temporal changes but often lack object-level semantic constraints, causing false responses to shadows, reflections, water flow, and other dynamic non-object patterns. Although semantic cues can mitigate these errors, conventional semantic filtering typically relies on predefined category sets. This paper presents MoSMaVL (moving object segmentation via motion-aware vision-language localization), a framework that decomposes MOS into instruction-conditioned moving-object localization on sparse key-frames and dense mask propagation over the full video. A task-adapted vision-language model receives selected key-frames and predicts structured localizations of moving objects, including object identifiers, category labels, and normalized bounding boxes. These predictions are converted into prompts for the Segment Anything Model 2 (SAM2), which propagates instance masks bidirectionally across the full video. To support this formulation, we constructed MOS-Instruct, an instruction dataset built from synthetic, rendered, and real-world video sources that provides annotations of moving objects. Experiments on five MOS benchmarks demonstrated that MoSMaVL was effective for both grouped and object-distinguished evaluation. The mean of region similarity and boundary F-measure (J&F) reached 83.6% for grouped MOS on YouTubeVOS-moving and 83.3% for object-distinguished MOS on DAVIS2017-moving.

---


### 127. [Recursive Self-Improvement of Large Language Models: A Meta-Analysis](https://arxiv.org/abs/2612.14864)

**<font color=#1a73e8>作者：</font>** Eduardo C. Garrido-Merchan  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language models are increasingly trained on their own outputs: a model samples solutions, a scoring rule selects among them, and the model is trained on the selection, often over several rounds. Studies of such loops report gains on their own models, benchmarks and numbers of rounds, so the size, variability and correlates of the change remain unknown. We present a systematic review and meta-analysis of weight-updating recursive self-improvement on verifiable mathematical and programming benchmarks. We define recursion as a composition of rounds and show, in an idealised model, that one round of filtering shifts the log odds of a correct answer by a constant, which yields reference shapes for trajectories across rounds. Each change is measured as a log odds ratio between the model before and after the loop on the same items, with an asymptotic variance derived under item-level pairing. From 3,452 unique search records, a frame of 134 records whose abstracts name a verifiable benchmark was screened in duplicate (k = 0.81). Full-text extraction with a blind duplicate check yielded 720 outcome series from 55 studies. Multi-round loops raise the log odds of a correct answer by 0.35 (95% CI 0.24 to 0.45), single rounds by 0.18 and online reinforcement-learning loops by 0.63, and every prediction interval includes losses. Only the type of loop survives correction for multiple testing, as an exploratory moderator. At equal round count single-round and multi-round loops do not differ, so the difference reflects additional rounds. On series reporting three rounds the increments shrink, consistent with recursion limited by the coverage of the base model, and the mean trajectory shows no acceleration. Few studies report compute-matched controls, so how much of the measured gain is new capability remains open.

---


### 128. [What and How: A Content-Style Dual-View Framework for Machine-Revised Text Detection](https://arxiv.org/abs/2612.14875)

**<font color=#1a73e8>作者：</font>** Zhe Luo, Di Wu, Xuezheng Liu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> The widespread adoption of large language models (LLM) has led to a proliferation of machine-revised text-such as polished, expanded, or rewritten text-across diverse domains, posing serious threats to information integrity and credibility. In response, a variety of detection methods have been developed to differentiate between human-written text (HWT) and machine-revised text (MRT). However, most existing methods predominantly rely on likelihood- or distribution-based statistical features to capture LLM fingerprints, resulting in detectors that are overly sensitive to surface vocabulary preferences and fluency patterns. Consequently, these models often degrade substantially under distribution shifts, particularly when transferred to new domains or tasks. To address this issue, we design a novel Content-Style Dual-view Framework (CSDF) that jointly leverages Content ("what is written") and Style ("how it is written"), enabling more accurate detection across diverse domains and tasks. The two views are naturally complementary: the content view extracts semantic features from the representation space, while the style view captures generation preferences from the distribution space. Specifically, (1) in the content view, we propose Hierarchical Content Modeling (HCM) and Content Preference Perception (CPP) to capture multi-granularity content features and characterize differences between HWT and MRT; (2) in the style view, we introduce Style Preference Learning (SPL) to capture style patterns from both HWT and MRT, which are then combined with content features to enable robust detection. We conduct experiments across four domains, eight model families, and four types of machine-operated texts. Using only 500 sample pairs and less than 10 minutes of training, CSDF achieves an average absolute improvement of 17.93 percentage points on texts modified by mainstream closed-source models.

---


### 129. [Alfa 1: Efficient Pretraining of a Small Bilingual Spanish/English Model](https://arxiv.org/abs/2612.14880)

**<font color=#1a73e8>作者：</font>** Álvar-Ginés Legaz-Aparicio  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> We present Alfa 1, a ~520M-parameter language model trained from scratch (own tokenizer, corpus and recipe, no pre-existing weights) with Spanish as the main language of the corpus and a Llama/Qwen-style architecture (RoPE, RMSNorm, SwiGLU, GQA). To the best of our knowledge, it is the first general-purpose model below one billion parameters, with a modern architecture and an Instruct variant, trained from scratch with Spanish as its main language. The report is written for readers who want to train their own model: each design decision (size, tokenizer, corpus mixture, progressive context window, WSD schedule) is justified by its principle and supporting data, and the defects found are documented. Training follows three stages: warmup, a WSD stable phase, and a final annealing phase in which the learning rate decays while the mixture is enriched with higher-quality sources, code, mathematical reasoning and general knowledge. The budget is 80B tokens (65B main pretraining, 15B annealing) with a final context of 8,192 tokens. The evaluation combines standard benchmarks, an in-house Spanish benchmark and an analysis of free-form generation, where Alfa 1 obtains the highest Spanish score among the evaluated models of its scale (6/10 versus 5 for Qwen2.5-0.5B and 3 for Qwen3-0.6B), second only to Salamandra-2B, a model four times larger. Alfa 1 Instruct is also evaluated on IFEval-es, MT-Bench and Spanish Bench against a control: the Qwen2.5-0.5B base fine-tuned with the same corpus and recipe. Instruction following barely changes with the base model, while reading comprehension improves with the larger pretraining budget; with a single control, this separation is indicative only. Training ran on a single consumer GPU; the model fits on embedded boards such as the Raspberry Pi and is meant as a base for autonomous systems and collaborative robotics that interpret instructions in Spanish.

---


### 130. [One More Step Makes a Difference: Trajectory Shaping via In-Context Self-Guidance for LLM Reinforcement Learning](https://arxiv.org/abs/2612.14890)

**<font color=#1a73e8>作者：</font>** Dongmin Li, Hao Ma, Weihao Zhang 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> We propose a simple and effective method. When all rollouts for a prompt fail and receive the same reward, Group Relative Policy Optimization (GRPO) assigns each trajectory zero relative advantage. On selected training trajectories, the policy uses its own drafts to refine its actions, so TRACE needs no teacher or reference solution. GRPO uses the reward from the completed trajectory to train the policy only on the actions it took. In one FrozenLake run, about 25% of prompts yielded only failed trajectories near step 150 under TRACE, compared with 40% under GRPO. Even accounting for the time spent drafting, TRACE scored 9.2 percentage points higher on FrozenLake validation after one hour of training, averaged over five seeds. At evaluation, the agent acts directly in a single pass. Under this protocol, TRACE improved final success rates over GRPO by 12.8 percentage points on FrozenLake, 7.5-12.5 across the four BFCL v4 splits, and 12.5-15.0 across the three $\tau^2$-Bench domains.

---


### 131. [DiscoAgent: LLM-Based Agents That Discover Context to Operationalize Theory in Trace-Based Learning Analytics](https://arxiv.org/abs/2612.14896)

**<font color=#1a73e8>作者：</font>** Dominik Glandorf, Seyed Parsa Neshaei, Fares Fawzi 等 13 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Trace-based learning analytics relies on indicators that operationalize theoretical constructs within a specific learning context. Developing such context-sensitive operationalizations requires substantial expert effort, limiting their scalability. We introduce DiscoAgent, an LLM-based agentic framework for contextualizing and operationalizing theoretical constructs from trace data. DiscoAgent first builds an understanding of a learning environment by interacting with its user interface and analyzing learner traces, then specifies and implements trace-based indicators for the theoretical constructs. We evaluate DiscoAgent across six diverse learning contexts, assessing context understanding and indicator variability, predictive value, construct relevance, and evidence fidelity. We also interview ten experts about their perceptions of DiscoAgent and preferences for human--AI collaboration. We find that DiscoAgent answers 92.6% of questions about learning contexts correctly. Experts judge 86% of generated indicators as related to their intended constructs, while also identifying substantial evidence-fidelity concerns. They particularly value DiscoAgent for indicator implementation and ideation, while preferring high-level, evidence-linked transparency and iterative control. Overall, our findings demonstrate the potential of agentic AI to support context-sensitive operationalization of theory from trace data while retaining expert involvement in establishing high-quality indicators.

---


### 132. [UNTRACE: Visual Analytics of Uncertainty Dynamics in LLM Reasoning Traces](https://arxiv.org/abs/2612.14917)

**<font color=#1a73e8>作者：</font>** Bahar İlgen  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) increasingly support decision-making in domains where transparency and reliability are critical. Existing approaches primarily characterise uncertainty at the output level or within individual traces, offering limited insight into how uncertainty evolves within and across multiple reasoning chains. This paper presents UNTRACE, a visual analytics framework for investigating uncertainty dynamics in generated reasoning traces. For each question, UNTRACE samples multiple reasoning chains, segments them into steps, and aligns semantically related steps across chains, combining token entropy and cross-chain semantic divergence to characterise step-level predictive uncertainty and semantic variability. It introduces a conceptual model of seven dynamics (emergence, accumulation, amplification, divergence, propagation, collapse, and resolution) and operationalises them as detectable patterns. Coordinated overview, trajectory, and flow views enable analysts to identify questions with unusual uncertainty dynamics, locate divergence, and relate elevated uncertainty to final-answer agreement and correctness. We evaluate UNTRACE through quantitative analysis of 500 biomedical questions across three open-weight reasoning models from two model families, including tests of pre-specified hypotheses and complementary case studies. In two of the three models, incorrect consensus was associated with a higher proportion of elevated-uncertainty positions along aligned reasoning trajectories than correct consensus. UNTRACE enables analysts to investigate uncertainty dynamics that may remain obscured by output-level assessments, even when reasoning chains agree on a final answer.

---


### 133. [Automated Arabic Employment Contract Compliance Review under the Saudi Labor Law: The AraEmpCont Dataset and a Comparison of Fine-Tuning, RAG, and Hybrid LLM Approaches](https://arxiv.org/abs/2612.14920)

**<font color=#1a73e8>作者：</font>** Lulwah Al-Harigy, Hana Al-Nuaim  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Many organizations lack affordable legal expertise to review employment contracts for compliance, and manual review is slow and error-prone. To our knowledge, no prior work has addressed automated compliance checking of Arabic employment contracts under the Saudi Labor Law, and no dataset exists for this purpose. We introduce AraEmpCont, the first publicly released LLM-generated (GPT-4.1) dataset for clause-level compliance checking of Arabic employment contracts, comprising 627 clauses for fine-tuning and 227 expert-validated clauses for evaluation (93.6% reviewer agreement on 250 candidate clauses). The proposed system combines Large Language Models (LLMs) with Retrieval-Augmented Generation (RAG) over a FAISS index of the Saudi Labor Law, grounding each verdict in cited articles. Four approaches (Baseline, Fine-tuned, RAG, and Hybrid) were evaluated across eighteen model configurations using six metrics: Factual Correctness, Answer Accuracy, Semantic Similarity, Exact Match, Answer Relevancy, and BLEU. The Hybrid approach, combining a fine-tuned GPT-4.1 or GPT-4.1-mini model with RAG and self-critique validation, performed best, reaching 98.4% semantic similarity, 78.7% factual correctness, and 72.6% answer accuracy, and reviewing a contract in 40-45 seconds at $0.12-$0.22, compared with 0.5-2 hours at $266-$533 per hour for senior lawyers. RAG improved answer accuracy by 9.4-85.6% and factual correctness by 11.3-74.3% across configurations. These results demonstrate the feasibility of AI-assisted Arabic legal compliance review as a scalable, cost-effective decision-support tool.

---


### 134. [SG-GRPO: Spatially Guided Group-Relative Policy Optimization for GUI Agents](https://arxiv.org/abs/2612.14921)

**<font color=#1a73e8>作者：</font>** Chenxu Zhao, Zijun Wang, Yu Liu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Group-based reinforcement learning is attractive for graphical user interface (GUI) agents because it optimizes verifiable action rewards without a separately learned critic. However, on difficult GUI states, conventional full-response sampling often produces groups with insufficient reward variation, yielding vanishing relative advantages despite substantial generation cost. We introduce SG-GRPO, or \textbf{S}patially \textbf{G}uided \textbf{G}roup-\textbf{R}elative \textbf{P}olicy \textbf{O}ptimization, which exploits target bounding boxes as short, verifiable spatial prefixes. Its core Spatial Prefix Selection mechanism oversamples candidate prefixes, stratifies them by spatial utility, and allocates the full-completion budget to a quality-diverse subset. A complementary Redundancy-Aware Advantage Shaping mechanism penalizes unsuccessful samples that repeatedly occupy the same spatial modes. A spatial prefix interface and data pipeline enable reliable prefix construction and target-region validation. We evaluate SG-GRPO on AndroidControl and GUI-Odyssey, where it achieves the highest exact-match scores among compared methods on AndroidControl-High (79.2\%) and GUI-Odyssey (76.2\%). Ablation studies confirm the complementary contributions of SPS and RAA. Code will be released after publication.

---


### 135. [OpenFrogNano: Training 4B Coding Agents via Loop RL](https://arxiv.org/abs/2612.14924)

**<font color=#1a73e8>作者：</font>** Shuhuai Zhang, Jeremy Song, Miles Mi  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We present OpenFrogNano, an open-source 4B coding agent trained through three rounds of reinforcement learning (RL) from the post-trained Qwen/Qwen3.5-4B checkpoint, without additional supervised fine-tuning or teacher trajectory distillation. The release includes three successive model checkpoints, 794 repository-grounded Python tasks, the TaskPilot task synthesis pipeline, and our adaptations to the open-source Molt-RL training framework. Training alternates online difficulty-calibrated task synthesis with asynchronous partial-rollout Binary-TV DPPO over 370 optimizer steps. Under a network-isolated Hermes-based harness, OpenFrogNano-4B achieves 51.61% avg@3 on SWE-bench Pro V2 (+19.68 pp over initialization) and 61.33% on SWE-bench Verified (+20.60 pp).

---


### 136. [ChartEvidence: When a Chart No Longer Determines the Answer](https://arxiv.org/abs/2612.14930)

**<font color=#1a73e8>作者：</font>** Jiacheng Zheng, Penghao Liu, Wenlong Zhu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Reading a number from a chart does not establish that it belongs to the named series. On 12 published grouped bar charts, Qwen3.8-27B abstains on all 12 when the queried bar and number disappear, but gives a number on all 12 when only the identifying legend keys disappear. Moving the legend entries before erasing the keys changes the answer as predicted by bar position on 9 of 12 charts for Qwen and 8 of 12 for InternVL3.5-8B. On seven further two-series charts from CDC reports, we tested whether the order of bars outside the queried group matters. Qwen read every complete layout correctly. With the keys erased, its answers followed bar position across all four layouts on six charts when the groups shared a series order, but on none when the other groups were reversed. It still supplied numbers on 27 of 28 views in the latter condition. Separately, on generated charts, Qwen passed three reading checks on 789 of 960 element-intervention scenes, yet gave a specific answer after necessary deletion on 667 of those 789 (84.5%). These tests distinguish the tendency to guess from the visual cues that predict which value a reader selects.

---


### 137. [CIRCA: Learning Scene-Grounded Motion Agents for Long-Horizon Human-Object-Scene Interaction](https://arxiv.org/abs/2612.14932)

**<font color=#1a73e8>作者：</font>** Zipeng Li, Yifan Wu, Huaijin Pi 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Generating human motion for a high-level request such as "stay home and enjoy a relaxing weekend" requires a virtual human to choose and carry out activities in a 3D scene. The agent determines activities and interaction targets as execution progresses. A planner can determine what to do and where, but its motion model must interpret local 3D geometry and continue from self-generated states that drift from recorded training motion. We present CIRCA, a hierarchical system with closed-loop subtask planning and motion execution. A vision-language agent maintains a coarse activity plan and uses current observations and execution history to select the next subtask with spatial goals and routes. Within each subtask, the motion executor repeatedly generates motion from updated body and scene states; the subtask outcome then guides the agent's next decision. A motion language model, initialized from a pretrained point-cloud language model, reads the subtask, the local scene point cloud and its own recent motion, and predicts discrete codes that a conditioned tokenizer decodes into full-body motion. To continue from its own drifted states, the motion language model is trained with rollout correction. We evaluate all methods on long-horizon tasks in unseen scenes under a unified protocol. CIRCA completes more subtasks and full episodes than the strongest baseline, with less scene penetration.

---


### 138. [EchoPed-Agent: A Traceable Multi-Agent Framework for Pediatric Echocardiography Diagnosis](https://arxiv.org/abs/2612.14933)

**<font color=#1a73e8>作者：</font>** Bo Xu, Quanhao Zhu, Rui Lin 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Pediatric cardiovascular diseases drive high childhood mortality, which can be significantly mitigated through early echocardiography screening, with Left Ventricular Ejection Fraction (LVEF) as the key indicator. However, due to the vast differences in data characteristics and diagnostic pipeline between pediatric and adult echocardiography, existing mainly adult-specific methods cannot be directly transferred. Current end-to-end deep learning regression and vision-language foundation models function as an opaque "black box". They suffer from the "regression to the mean" phenomenon, limiting their sensitivity to severe systolic dysfunction and reducing clinical traceability. To address these challenges, we propose EchoPed-Agent, a traceable multi-agent framework tailored for pediatric echocardiography. EchoPed-Agent constructs an automated diagnostic pipeline driven by Large Language Models. It utilizes a domain-adapted Segment Anything Model 3 to extract high-precision left ventricular masks from dual-view (A4C and PSAX) videos. The system then rigorously applies the clinical gold-standard $5/6$ Area-Length method for LVEF calculation, complemented by a data-driven linear calibration to correct systematic 2D imaging biases. Finally, specialized AI agents collaboratively analyze the quantitative data and cardiac cycle curves to generate an evidence-based diagnostic report. Evaluated on the EchoNet-Pediatric dataset, EchoPed-Agent achieves state-of-the-art performance. By seamlessly integrating precise physical computation with multi-agent reasoning, this framework overcomes the regression to the mean trap, ensuring both robust diagnostic accuracy and clinical traceability.

---


### 139. [From Diagnosis to Repair: An Empirical Study of Weight-Space Programming](https://arxiv.org/abs/2612.14947)

**<font color=#1a73e8>作者：</font>** Fabian Schmeisser, Nauman Riaz, Khola Naseem 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Weight-space programming (WSP) involves the direct manipulation of neural network parameters, with large language models (LLMs) offering new possibilities for automating this process. In this work, we investigate the capabilities of current LLMs to repair neural networks without gradient-based training. We evaluate GPT-6 Astra and three open-weight LLMs on MNIST and Fashion-MNIST classifiers with deliberately introduced parameter faults and training-induced deficiencies, varying the information available to the LLMs and the parameters they are permitted to modify. Our results demonstrate that LLMs can reverse parameter faults and construct effective repair strategies even without explicitly identifying the underlying cause of a deficiency. Astra achieves the largest average performance gains on class-imbalanced classifiers when all parameters are editable. When bias adjustments are prohibited, targeted fine-tuning achieves comparable results, with both approaches improving test balanced accuracy by approximately 3.6 percentage points across nine severely undersampled classifiers. Output-layer modifications dominate among evaluated candidates and account for 146 of 147 accepted repairs. These findings highlight the potential of WSP for autonomous repair strategy discovery and motivate further research into the deliberate modification of learned representations.

---


### 140. [LoViS: Low-Resolution Adversarial Views with Full-Resolution Semantics for Robust CLIP](https://arxiv.org/abs/2612.14953)

**<font color=#1a73e8>作者：</font>** Wenxuan Wang, Chenglei Wang, Hanjie Wang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-language models such as CLIP recognize unseen categories zero-shot, yet small adversarial perturbations of the input image can break the image-text match and alter their predictions. Adversarial fine-tuning improves CLIP's robustness by training its image encoder on perturbed images, but often compromises clean accuracy and zero-shot generalization. We find that resolution plays two distinct roles in adversarial fine-tuning: low-resolution views benefit robustness learning, whereas full-resolution images provide more reliable semantic targets. However, most existing methods use a single resolution for both the training inputs and the semantic targets. We therefore propose LoViS, which separates the resolutions used for adversarial view construction and semantic supervision. LoViS randomly down-samples training images with probability 0.5, generates adversarial examples on the resulting views, and aligns the student's class- and word-level predictions with those of a frozen CLIP teacher on the original full-resolution images. Experiments on 14 datasets show that LoViS achieves state-of-the-art clean accuracy and robust accuracy under PGD, CW, and AutoAttack.

---


### 141. [Steering by Osmosis: Implicit LLM Behavior Steering through Context](https://arxiv.org/abs/2612.14954)

**<font color=#1a73e8>作者：</font>** Zhanzhi Lou, Xijia Lou, Yilei Jiang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Recent work shows that training data can affect the behavior of a large language model (LLM) beyond their explicit content. We study whether seemingly unrelated in-context examples from general-purpose data can similarly steer an LLM toward a target behavioral trait. To test this, we build contexts by greedily adding request-response examples that shift model activations along a trait's persona vector, accounting for interactions with those already chosen. Across four models and four traits (hallucination, evil, sycophancy, and humor), these contexts, typically 5-10 examples each, induce strong behavioral shifts. Our contexts outperform random, semantic-retrieval, and per-example scoring baselines in 15 of 16 settings, exceeding the strongest baseline by 25.5 points on average (0-100). Yet they show low semantic similarity to the trait and are not flagged as behavior steering instructions by an LLM judge. Analysis suggests that their effect arises from non-additive interactions that amplify subtle cues across examples. Moreover, these contexts can transfer across model families and to models up to 235B parameters. Our findings suggest that reading a context alone may not reveal how it affects a model, and that the gap between what data say and what models learn extends beyond training. Code is available at this https URL.

---


### 142. [Whose Efficiency Counts? Human References and Time Criteria in Comparing Computer-Use Agents](https://arxiv.org/abs/2612.14957)

**<font color=#1a73e8>作者：</font>** Rana Muhammad Ahmed, Yusra Sheikh, Farman Ali  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> How efficient is an agent compared with people? The answer depends on which people, and on when the clock is read. We re-analysed fixed default-condition runs of Claude and Qwen on 47 tasks from a public accessibility benchmark, using successful-session durations from eight sighted and eight blind or low-vision participants as alternative references. Switching from the sighted to the blind and low-vision reference increased Claude's human-normalised margin by 67.6% but reduced its scale-independent margin by 26.6%: the increase in overall reference duration outweighed the opposing effect of task weighting. The conditional participant-resampling interval for this profile contrast included zero. The scale-independent margin integrates differences in weighted shares of recorded successful sessions ended by retrospective deadlines, emphasising earlier deadlines. On the primary task set, Qwen led early and Claude eventually led under every fixed positive task weighting. Post hoc, the observed references yielded three leader changes (sighted) and one (blind and low-vision), but disagreed on the leader for only 11.5 seconds. Under equal weights, the terminal winner's largest earlier shortfall was 10.6 percentage points. We propose a decision-first reporting workflow and reusable instrument for justifying reference choices and completion criteria and reporting the magnitude of criterion-dependent differences.

---


### 143. [CoPE: Correcting Propagated and Coupled Compression Errors for Post-Training LLM Pruning](https://arxiv.org/abs/2612.14972)

**<font color=#1a73e8>作者：</font>** Heming Lu, Chao Zhang, Hang Zou 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Post-training pruning reduces the inference cost of large language models without retraining. Most existing methods prune each linear layer in isolation,overlooking errors propagated from previously pruned layers and errors introduced when projections involved in the same attention operation are pruned this http URL present CoPE, which formulates post-training pruning as a sequence of dependent sparse projections. Each projection is defined by a corrected target and two curvature matrices constructed from the model pruned so far, allowing propagated and coupled errors to be expressed within the same sparse reconstruction objective. For propagated errors, CoPE estimates the inherited output residual from paired dense and progressively pruned streams and uses it to shift the projection target before mask selection. For coupled errors, CoPE first prunes one projection. It then uses the pruned projection to set the target and curvature for pruning its partner against the dense output of the complete attention this http URL OPT and LLaMA models, integrating CoPE into Wanda, SparseGPT, and OBR improves performance under both unstructured and semi-structured sparsity, reducing perplexity by up to 46% while retaining practical post-training efficiency. These results extend layer-wise pruning beyond isolated weight reconstruction by correcting errors across sequential pruning steps and interdependent attention operations.

---


### 144. [OPSDM: On-policy self-distillation for personalized agent memory via dual-perspective supervision](https://arxiv.org/abs/2612.14993)

**<font color=#1a73e8>作者：</font>** Shuochen Liu, Na Luo, Yuhao Chen 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Personalized agents are designed to support users over extended horizons by maintaining coherent memories of user preferences and behaviors that align with users' evolving goals. Existing learning-based approaches predominantly cast memory management as a long-horizon reinforcement learning (RL) problem driven by sparse terminal rewards. However, trajectory-level feedback suffers from severe temporal credit assignment across dozens of dialogue chunks, provides insufficient fine-grained operational guidance on whether to create or update entries, and incurs prohibitive query-time latency or off-policy state drift. We propose OPSDM, a framework that reformulates long-horizon personalized memory construction into chunk-wise on-policy self-distillation with dense, token-level supervision. Since intermediate memory operations lack ground-truth labels, we design a dual-perspective privileged information constructor: forward consistency analysis audits semantic overlaps against retrieved historical memories to arbitrate between targeted updates and new creations, while backward utility forecasting anticipates future user queries to retain downstream-critical details. Synthesized via closed-loop draft verification, this guidance conditions a frozen privileged teacher to supervise the student's on-policy rollouts at the token level. Furthermore, to eliminate prefix covariate shift induced by evolving memory states, we introduce online student replay, which dynamically reconstructs causal prefix memory banks under the current student policy. Experiments on the personalized memory benchmarks show that OPSDM outperforms retrieval-based methods and existing memory systems, thereby validating the effectiveness of on-policy self-distillation for agent memory.

---


### 145. [CompassRAG: Navigating Multi-Turn GraphRAG with Dynamic Evidence Memory and Retrieval](https://arxiv.org/abs/2612.14996)

**<font color=#1a73e8>作者：</font>** Yucan Guo, Saiping Guan, Miao Su 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Graph Retrieval-Augmented Generation (GraphRAG) facilitates multi-hop reasoning by exploiting relational structures among entities and passages. Recent advances in agentic RAG highlight the benefits of iterative retrieval and reasoning, motivating the extension of GraphRAG to multi-turn settings. However, existing multi-turn GraphRAG methods face two limitations: evidence from earlier turns is often left implicit in the reasoning context, and graph retrieval adapts weakly to evolving evidence needs across turns. To address these limitations, we introduce CompassRAG, a multi-turn GraphRAG framework with dynamic evidence memory and retrieval. CompassRAG maintains a Dynamic Evidence Graph (DEG) that records answer-relevant facts as source-linked triples, providing an explicit and traceable working memory across turns. For retrieval, it constructs a query-aware relation graph over the corpus, conditioning edge weights on the current query and leveraging the DEG to guide subsequent evidence acquisition. Experiments on three multi-hop question answering benchmarks demonstrate that CompassRAG consistently outperforms existing baselines. Further analysis shows that dynamic evidence memory compresses retrieval history without compromising reasoning, while dynamic retrieval improves evidence acquisition.

---


### 146. [LoopDAS: Delta-Guided Activation Sparsity for Efficient Inference in Looped Language Models](https://arxiv.org/abs/2612.15005)

**<font color=#1a73e8>作者：</font>** Zhaoxu Ding, Yuan Hua, Zhijie Jian 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Looped language models increase their effective computational depth by repeatedly applying a shared Transformer block. Increasing recurrent depth requires multiple passes through the same linear projections for each token, which increases decoding latency. By selecting a subset of input channels for each projection, activation sparsity offers a promising way to improve inference efficiency in looped language models. However, existing training-free methods select channels independently at each step and do not fully exploit the projection weights shared across adjacent steps. To address this limitation, we propose LoopDAS, a training-free, delta-guided activation sparsity method for looped language models. LoopDAS achieves cross-step reuse through two mechanisms: Delta-Guided Cross-Loop Updates (DCU) and Cross-Loop Difference Calibration and Rotation (CDCR). DCU selects channels to update based on the difference between the current projection input and the cached effective input, which enables efficient sparse computation. CDCR fits orthogonal rotations using cross-step activation differences from dense calibration trajectories and projection weight statistics. This allows the same number of channel updates to approximate the full projection increment more accurately. On Ouro-1.4B, Ouro-2.6B, and Huginn, LoopDAS achieves lower perplexity than existing sparse baselines on both WikiText-2 and C4 at 40%, 50%, and 60% activation sparsity. At 60% sparsity, Huginn achieves 62.77% average accuracy across eight zero-shot tasks, close to the dense model's 62.80% and 1.32 percentage points above the strongest sparse baseline. On an NVIDIA A100 GPU, custom kernels deliver 1.228x to 1.457x decoding speedups over dense execution on Huginn.

---


### 147. [Multi-LoRA Training: Synchronization Is All Devices Don't Need](https://arxiv.org/abs/2612.15016)

**<font color=#1a73e8>作者：</font>** Nemo Lv, Rio Yang, Nolan Ho 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Concurrent LoRA fine-tuning multiplexes independent tenant sessions over a shared model, yet existing multi-LoRA systems across GPUs stall on online workloads. Pipeline parallelism leaves bubbles from heavy vocabulary projection on the final stage and varying sequence lengths, while sharded data parallelism blocks fast GPUs at layer barriers. However, because the shared backbone stays frozen and tenant adapters are independent, each GPU can run batches without synchronizing with peers.
We present MintZero, an asynchronous multi-LoRA system that eliminates collective communication across GPUs. Each GPU reads base shards from peers without peer participation during compute and offloads compact adapter gradients to host shared memory after each microbatch. Any idle GPU can run any ready session's next microbatch while the host CPU runs optimizer updates asynchronously. While preserving step order per session, MintZero packs requests of varying lengths into multi-LoRA batches for bounded GPU queues and steals tail batches for idle GPUs. Across Qwen3.5-9B and Qwen3.8-27B, MintZero reaches 1.00x-1.06x FSDP2 throughput when running one session. In concurrent training, MintZero outperforms FSDP2 by up to 1.90x when requests have one sample per GPU and by up to 5.58x with fewer samples than GPUs. Across both regimes, it reaches 1.04x-1.45x the throughput of FSDP2 equipped with multi-LoRA batching and asynchronous host optimization. Removing the step barrier yields 1.08x-1.39x the concurrent throughput of ODC adapted to LoRA with overlapped host optimization. MintZero reaches 1.19x-1.29x the throughput of LoRAFusion (offline MILP) under online arrivals. Under bursty arrivals, it outperforms static GPU binding by 1.63x-1.67x and sustains 98.2% active GPU utilization.

---


### 148. [One Point of View: Evaluative Homogenization of Pictorial Space in Vision-Language Models](https://arxiv.org/abs/2612.15029)

**<font color=#1a73e8>作者：</font>** Qianpu Chen, Derya Soydaner  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Cultural homogenization in AI concerns not only what models generate, but also the standards by which they evaluate cultural expressions. We present, to our knowledge, the first controlled study of this problem in pictorial space, where traditions have developed distinct conventions for representing depth. We introduce PictoSpace, the first dataset to label artworks by projection independently of cultural tradition (308 works), which allows matched pairs, rendering interventions and geometric controls to disentangle projection, rendering and cultural origin. Across nine open-weight and proprietary vision-language models (VLMs), Western works are judged more spatially accurate in 85% of responses even when both use linear perspective. The preference follows rendering rather than geometry: removing rendering reverses it for Japanese linear prints (89% -> 45%), and East Asian works painted in a European realist manner are preferred far more often than uki-e with the same projection. Two layers underlie this. At the perceptual layer, models recognize projection through stylistic cues; at the evaluative layer, they treat linear perspective as the standard of accuracy, even after rendering is removed and recognition no longer differs by tradition. Prompt-based interventions leave the preference intact. This reveals evaluative homogenization: plural pictorial traditions are judged against a single realist norm.

---


### 149. [Latent Geometry Compression for Spatially Intelligent Multimodal LLMs](https://arxiv.org/abs/2612.15037)

**<font color=#1a73e8>作者：</font>** Davide Caffagni, Adrian Bulat, Alberto Baldrati 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Spatial intelligence remains a key weakness of Multimodal Large Language Models (MLLMs). Current solutions either couple the MLLM with a heavy 3D foundation model at inference, or supervise its visual tokens with frame-level geometric signals, such as camera poses or latent features. However, spatial questions typically require a holistic understanding of the scene that local supervision does not enforce. We introduce GeoZip, a framework that compresses the latent geometry of a 3D foundation model into a compact set of tokens that summarize the scene. These geometry tokens are read by a lightweight predictor trained to reconstruct cross-view features that a frozen 3D teacher extracts from all frames. Since both the teacher and the predictor are discarded after training, GeoZip needs neither 3D annotations nor a 3D encoder at inference. Applied to different MLLMs, GeoZip yields a family of state-of-the-art spatial understanding models: measured on the challenging VSI-Bench, GeoZip at the 2B parameter scale already outperforms all competing methods at comparable size and backbone, and surpasses or competes against models up to $4\times$ larger requiring heavy 3D encoders at inference time.

---


### 150. [ROPE: Relational Orchestration of Parallel Evidence for Multi-Hop RAG](https://arxiv.org/abs/2612.15038)

**<font color=#1a73e8>作者：</font>** Hangqi Ren, Zhaobo Zhang, Guowei Li 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Knowledge-graph-augmented RAG (KG-RAG) connects information across documents through entity--relation graphs, providing a natural mechanism for recovering evidence chains in multi-hop QA. However, existing KG-RAG methods tend to use relations at individual stages rather than throughout the retrieval process. During ranking, relation signals are often reduced to node or document scores and no longer guide evidence assembly across hops. Without such guidance, evidence can be highly relevant or graph-connected but still fail to follow the question's relation structure, producing an incomplete or incorrect chain. To address this, we present Relation-Driven Throughout, a design principle that makes relations the organizing structure of multi-hop retrieval, and implement it as ROPE. ROPE preserves and anchors corpus relations in a sentence-level implicit graph. It compiles the question into dependency-aware relation queries, retrieves candidate sentences for them in parallel, and uses controlled assembly to form compact evidence groups. Across HotpotQA, 2WikiMultihopQA, and MuSiQue, ROPE achieves 4.7% higher average accuracy than the strongest baseline under a common encoder and answer model. It also improves evidence density and complete-chain coverage under a fixed budget while maintaining low online latency and token consumption. Ablations confirm the contribution of relation-driven design at each evaluated stage.

---


> [!TIP]
> 当前位于：**101-150**（第 3/5 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | **101-150** | [151-200](./part-04.md) | [201-235](./part-05.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
