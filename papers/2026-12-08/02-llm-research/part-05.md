# 🧠 大模型相关研究 | 2026年12月08日

> 本类共 **243** 篇论文：已确认 **223** 篇，待复核 **20** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**201-243**（第 5/5 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | **201-243**

---

### 201. [Distillation Without Completion: Decoupling On-Policy Distillation from Full Vocabularies and Full Rollouts](https://arxiv.org/abs/2612.07748)

**<font color=#1a73e8>作者：</font>** Yuyang Zhang, Yuxin Li  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> On-policy distillation (OPD) trains a student language model on its own rollouts with teacher supervision, mitigating train-inference mismatch. Standard OPD evaluates full-vocabulary KL at every token and, inheriting the episode loop of reinforcement learning, waits for every rollout to finish before updating. Yet neither constraint is inherent to OPD: a small set of sampled candidates suffices for teacher supervision, and causal teacher feedback depends only on the current prefix, allowing updates without waiting for completion. We introduce Distillation Without Completion (DWC), which decouples OPD updates from both full vocabularies and full rollouts to improve token training efficiency without degrading quality. On the vocabulary side, DWC computes restricted forward KL over a student-sampled candidate subset, eliminating dense output projections for both teacher and student. On the rollout side, DWC submits fixed-length windows early, trims long tails via stochastic boundary stopping, and reuses recomputed prefixes for cheap extra supervision. Across multi-update windows, lagged synchronization with sync-boundary termination avoids cross-version KV-cache rebuilds. On a single H100, DWC raises supervised token throughput by 29.1% over Full OPD (3,634 vs. 2,814 obs/GPU-s), completes math reasoning distillation 1.61x faster (3.32 vs. 5.36 h), and lifts six-benchmark macro-average accuracy from 53.41% to 55.02%. Code is available at this https URL.

---


### 202. [Vision-Language Identity Reranking for Text-to-Image Person Retrieval](https://arxiv.org/abs/2612.07762)

**<font color=#1a73e8>作者：</font>** Jiayi Ni, Zac Wang, Cheng-Yen Yang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Text-to-image person retrieval (TIPR) searches a gallery for every image of a person described in natural language. A description is written from a single image, so other views of the person may hide some described attributes. Most rerankers, including recent ones built on vision-language models (VLMs), score each candidate independently and can rank such views below look-alikes. Even for a fine-tuned VLM reranker, an oracle that gives every view of the described person its best-matching view's score raises mAP by 10.7-16.1 points. To address this problem, we propose Vision-Language Identity Reranking (VLIR), which jointly learns cross-modal matching and intra-modal identity association within a single VLM. From the same visual tokens, the VLM produces a query-dependent match score and, through a linear head, a query-independent identity embedding. Identity-conditioned pooling then uses these embeddings to propagate the score of the best-matching view to candidates that likely show the same person, while preserving the top-ranked candidate. Since these embeddings are computed offline, we further propose an efficient variant that lets the VLM score only the top candidates and the pooling rank the rest. Experiments on CUHK-PEDES, ICFG-PEDES and RSTPReid show that VLIR surpasses existing methods in R@1 and mAP, including those with ReID-domain pre-training, and its efficient variant can outperform the fine-tuned VLM reranker on all 100 candidates in both metrics at a fraction of its GPU time.

---


### 203. [Which Facts Deserve a Second Look? Certificate-Guided Evidence Reinspection for Neuro-Symbolic LLM Reasoning](https://arxiv.org/abs/2612.07766)

**<font color=#1a73e8>作者：</font>** Nghia Quang Nguyen, Hoang-Loc Cao, Truong Thanh Hung Nguyen 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> A symbolic engine can apply a rule exactly and still reach the wrong decision if a language model misreads the evidence. We introduce AGER, a certificate-guided framework for evidence reinspection. Its certification engine, AskCert, evaluates Boolean rules over all completions of partial evidence. It returns a subset-minimal certificate for a decided outcome, or the decision-relevant unknowns for an undecided one. AGER reinspects these facts against the original text, distinguishes quoted assignments from assumptions, and certifies the updated decision under the same rule. Across five legal and regulatory tasks and two open-weight 8-9B models, AGER achieves the highest accuracy in all ten task-model settings and the highest macro-F1 in nine, with accuracy gains of 1.1-12.8 percentage points over the strongest baseline in each setting. On two ablation tasks, combining both reinspection modes improves accuracy by 6.0-6.4 percentage points over no reinspection. Certificate-guided selection matches or exceeds exhaustive reinspection in accuracy while revisiting 24-31% fewer atoms and using 6-8% fewer tokens.

---


### 204. [Agent One Technical Report](https://arxiv.org/abs/2612.07771)

**<font color=#1a73e8>作者：</font>** Trinidad Monreal, Paula Riba, Hernán Chaves 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Agent One is an AI-native imaging platform that integrates a picture archiving and communication system (PACS), a radiology information system (RIS), and a DICOM viewer with embedded artificial intelligence (AI) tools. This technical report describes its three AI modules: Agent Mammo for digital screening mammography, Agent X-Ray for chest radiography, and Agent Neuro for volumetric brain MRI. Each module separates image analysis from report drafting. Deep learning models first detect, localize, segment, or quantify findings, and a second stage then drafts a structured report for the radiologist. In Agent X-Ray and Agent Neuro, this report is built from fixed templates by deterministic rules. In Agent Mammo, a vision-language model describes the study and deterministic safety rules decide whether that description is used: a report is drafted only for studies classified as negative or benign, and every other study receives a fixed report that defers interpretation to the radiologist. We evaluated the malignancy and breast density outputs of Agent Mammo on five cohorts that differ in geography, acquisition equipment, disease prevalence, and reference standard; Agent X-Ray in a multi-reader observer study of COVID-19 pneumonia and against three radiologists on 200 CheXpert studies; and Agent Neuro in studies of volumetric concordance, scanner robustness, lesion segmentation, atrophy prevalence, and clinical decision impact. Agent One is an assistive tool: every AI output and draft report must be reviewed, edited, and signed by a qualified physician. We describe the operating boundaries and limitations of each module.

---


### 205. [When AI Agents Fall Short: Evaluating Computer-Use Agents for Nonvisual Interaction](https://arxiv.org/abs/2612.07780)

**<font color=#1a73e8>作者：</font>** Satwik Ram Kodandaram, Monalika Padma Reddy, Xiaojun Bi 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Existing evaluations of computer-use agents (CUAs) largely rely on predefined benchmark tasks and end-to-end success metrics, offering limited insight into everyday use. They seldom consider accessibility, leaving it unclear how effectively CUAs support blind screen-reader users navigating visually complex applications. We present a human-centered evaluation grounded in real-world interaction data from a three-week diary study with 8 blind screen-reader users. Using OLLA, a screen-reader-accessible CUA prototype, participants issued 1,258 commands across 12 desktop applications. We evaluated five CUAs on these participant-generated commands using task outcomes, step-level progress, and execution traces, complemented by interviews. The best-performing agent completed 52.5% of commands, while its partially completed attempts achieved 68.3% of required steps on average. Failures involved interface grounding, constraint tracking, and task termination; participants also emphasized contextual explanations, situated assistance, and control over agent actions. These findings motivate human-centered, accessibility-aware evaluations that assess not only task completion but also the reliability and usefulness of agents in blind users' everyday computer interaction.

---


### 206. [EMG: Towards Expressive and Open-World Multimodal Scene Graph Generation](https://arxiv.org/abs/2612.07782)

**<font color=#1a73e8>作者：</font>** Xuanming Cui, Chionh Wei Peng, Adriel Kuek 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Traditional video scene graphs remain largely constrained to single visual modality with close-world, low-level visual primitives, simplifying dynamic scenes into a flattened set of trivial triplets that fail to capture the rich information of real-world multimodal media. To overcome these limitations, we introduce the Expressive Multimodal Graph (EMG) generation task. EMG extracts structured, high-order knowledge such as named entities, conversations, claims, and events across real-world videos of various length. To allow for better expressiveness beyond flattened scene graphs, we build EMG as an expressive hierarchical graph, where nodes store entity attributes and encapsulate nested subgraphs for complex structures such as conversations and events. To benchmark this task, we curate EMG-5K, comprising 5K videos annotated with fine-grained EMGs via an agentic pipeline under automated quality verification, alongside EMG-score, a new metric that evaluates underlying semantic fidelity rather than recall-based metrics. Finally, we present StreamEMG, a Multimodal Large Language Model (MLLM)-based streaming architecture that scales to arbitrary video durations by iteratively updating an external graph memory, optimized via multi-turn reinforcement learning with dense per-step rewards. Built on this framework, our 2B StreamEMG achieves 23.6 EMG-score, outperforming zero-shot Qwen3.5-27B (5.3) by more than 4x, establishing a strong baseline towards realistic scene graph generation.

---


### 207. [Beyond Query Resampling: Reference-Pool Intervals for System Differences under LLM Relevance Judgments](https://arxiv.org/abs/2612.07802)

**<font color=#1a73e8>作者：</font>** Tengfei Shao  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Retrieval evaluations compare systems with one or a few LLM relevance judges, yet intervals that resample only queries hold the judges fixed and measure within-panel precision alone. We construct a reference-pool interval that resamples queries and draws its judge layer from a reference pool that can be kept apart from the test panel. Its target is the system difference under a stated judge pool, here the 33 LLMJudge runs (seven teams) of TREC DL 2023. In pre-specified tests within this pool, with one judge and 10 to 25 queries, the query interval covers the pool difference at 0.84--0.89 and the reference-pool interval at 0.98--0.99. In post hoc analyses with reference judges from other teams or, in TREC DL 2020 and 2019, from other model families, the reference-pool interval covers each collection's pool difference at 0.92--0.97 on average across partitions, with 10 queries drawn without replacement. On those post hoc draws, it covers more often than the query interval at every panel size tested, trading half-width for coverage. Where per-judge labels exist, evaluations should name the judge pool and report a reference-pool interval; per-judge labels released with a collection let later comparisons on the same items draw the judge layer.

---


### 208. [Operon-aware graph models for bacterial stress dynamics, epistasis, and cross-species benchmarking](https://arxiv.org/abs/2612.07818)

**<font color=#1a73e8>作者：</font>** Asmidisha Ghosh, Aditya Sharma  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Forecasting how bacteria remodel gene expression across unseen environments and newly se- quenced genomes remains difficult because prokaryotic regulation couples local promoter se- quence with polycistronic operon organization. Existing perturbation benchmarks often overstate progress by rewarding models that memorize species-invariant basal shifts or exploit transcription- factor names hidden inside condition prompts. Here we introduce a zero-leakage multi-species benchmark spanning 29 bacterial strains and four harmonized external species, and compare parameter-matched supervised operon graph attention networks (OperonGAT) against self- supervised joint-embedding predictive world models (Op-JEPA). Under strict phylogenetic, project, and stress holdouts, supervised OperonGAT eliminates pervasive basal-expression short- cuts, leads direct gene-level forecasting, retains nearly three-quarters of its predictive correlation when unstressed baseline RNA-seq is withheld, and yields consistent cross-species gains when stacked on top of a frozen bacterial promoter language model. Conversely, self-supervised Op-JEPA excels wherever structured latent geometry is required: it prevents silent representation collapse, separates epistatic genetic-by-environment interactions from additive shifts, localizes disrupted transcription-factor regulons across Gram-negative and Gram-positive clades without knockout training data, and improves cross-species adaptation under severe data scarcity. Finally, controlled transfer audits reveal three persistent boundaries: cross-compendium negative transfer, additive dominance on unseen media-treatment combinations, and failure to transfer across RNA-seq and microarray platforms.

---


### 209. [Harnessing MLLMs through Stateful Active Perception for 3D Fine-Grained Embodied Reasoning](https://arxiv.org/abs/2612.07823)

**<font color=#1a73e8>作者：</font>** Xianbin Yang, Shan Zhang, Yifan Xu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Embodied agents need to locate the fine-grained functional elements that an interaction actually acts on. Given a 3D scene and a natural-language instruction, the model must predict the target affordance region together with its manipulation motion. Existing methods formulate this task as a single-pass (perception-reasoning-answer) problem, where all predictions are made from a fixed global observation. When critical fine-grained evidence is distant or visually ambiguous, no amount of additional reasoning can recover information that was never perceived, leading to incorrect affordance localization and manipulation prediction. However, current 3D fine-grained affordance reasoners are stateless, and they cannot actively decide when and where to acquire the informative visual evidence required for fine-grained embodied reasoning. We propose AffordHarness, a training-free harness that equips a frozen MLLM with the infrastructure for iterative active perception. AffordHarness identifies ambiguous affordance regions, actively acquires informative fine-grained observations, maintains the accumulated observations in working memory, and iteratively updates the belief distribution over affordance regions to determine what to observe next until a reliable prediction is reached. On SceneFun3D, AffordHarness reaches 29.33 mAP and 23.72 mIoU, outperforming the previous best published results by 6.13 and 4.02 points. Code will be released soon.

---


### 210. [Archaeo-NER-Greek: A Dataset and Benchmark for Entity Extraction in Archaeological Texts](https://arxiv.org/abs/2612.07830)

**<font color=#1a73e8>作者：</font>** Stavroula Alexandropoulou, Prokopis Prokopidis  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> We present Archaeo-NER-Greek, the first manually annotated Named Entity Recognition (NER) dataset and benchmark for archaeological texts in Modern Greek, intended to support information extraction and search over archaeological literature. The corpus comprises 1,464 sentences (5,126 entities) from 99 publications, reports, and catalogue descriptions, annotated with eight domain-specific categories (e.g., Artefact, Context, Period); double annotation of 195 sentences yields 0.89 micro-F1 agreement. We benchmark eight open-weight Large Language Models (LLMs) under zero- and few-shot prompting against four supervised architectures: GreekBERT, SpanMarker, GLiNER2, and LoRA-adapted Qwen 3 8B. Under mention-level exact match, the supervised models reach 0.75--0.78 micro-F1 (SpanMarker 0.78, GLiNER2 0.77), outperforming all evaluated LLMs (<= 0.66). The dataset and code for reproducibility are released as open resources.

---


### 211. [Beyond Pixels: Grounding Video World Models with State-Centric Information](https://arxiv.org/abs/2612.07837)

**<font color=#1a73e8>作者：</font>** Alyx Liao, Vaclav Volhejn, Amelie Royer  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video world models are trained to predict future video frames from a stream of input actions, with the hope of unlocking fast, interactive and physics-accurate simulation environments from video data only. Many state-of-the-art world models rely on off-the-shelf VAE encoders of text-to-video generative models, thus inheriting from their ad-hoc latent space, which is also hard to interpret or control, and is not built with the task of world modeling in mind. In contrast, in settings where hard-coded physics simulations are standard (e.g., autonomous driving or robotics), world models often rely on explicit 3D, sensor information or dedicated logic engines. In this work, we study how explicit state information can be used alongside video data to unlock new properties of video world models: We first show that a modular training recipe enables improved efficiency. We also exploit the structure of the state space to infuse LLM priors during training as a form of data augmentation to correct policy bias or introduce novel actions. Second, we propose a dual-stream model where states and frames are noised separately, such that the model can also train on unpaired data: With only 10% of the clips paired and the rest video-only, it comes within 0.4 gFID of the fully paired model with the same state error. We show that modeling both the states and video streams jointly also induces a natural measure of uncertainty of the full world state, which may only be partially observable in the video. Finally, we design state-based metrics for the Rocket Science dataset to evaluate the world model's in-game physics understanding, and confirm our main findings on a second game, ViZDoom.

---


### 212. [Learned Behavior as Ambient Authority: Confining Cross-Context Disclosure Drift in Self-Evolving LLM Agents](https://arxiv.org/abs/2612.07857)

**<font color=#1a73e8>作者：</font>** Faouzi El Yagoubi, Alejandro Quintero, Ranwa Al Mallah  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Self-evolving LLM agents write procedures and memory notes from their own interactions and reuse them on later requests. Nothing restricts a lesson learned while serving one authorization context to that context, so learned behavior acts as ambient authority. We measured what this costs when nobody attacks the agent. Feedback rewarded task completion and nothing else, no data was poisoned, and yet agents that learned came to release more policy-denied data to requesters whose authorization context they had never learned from. On six open models from 7B to 32B parameters, six generations of learning multiplied these releases by 1.7 to 3.2, and 59% to 79% of the final increase was already there after the first consolidation into memory notes.
We trace the increase to the missing scope. Each learned artifact can be bound to the policy key of the episode it came from (authenticated role, declared purpose, consent state); a derived artifact inherits the intersection of its parents' labels, and the selector filters by label before it ranks. At any key the agent never learned at, its prompt is then the pre-learning prompt by construction: confined agents matched the pre-learning agent in all 3,672 comparisons outside the learned keys. Switching the filter off with the learned libraries unchanged brought the increase back, and writing each artifact's scope into the prompt without enforcing it removed only 30% and 64% of it. Two preregistered studies (1,280 learning lineages) establish these results on two primary models; follow-up runs extend them to larger models and to real records from MIMIC-IV and the PKDD'99 bank data.
Confinement gives up transfer of lessons across contexts: raw task completion was two to eight points lower than with unconfined learning. Counting only tasks completed without a denied release, confined learning did as well or better on both primary models.

---


### 213. [Evaluating AI Large Language Models for Multimodal Sentiment Analysis: A Brief Inter-Rater Reliability Study of Political Expressions in X](https://arxiv.org/abs/2612.07862)

**<font color=#1a73e8>作者：</font>** José-María Gutiérrez-Martínez, Luis de-Marcos, Manuel Goyanes  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> The emergence of large language models (LLMs) and their application to content analysis in the context of natural language processing (NLP) has opened new avenues for research. One promising area is the use of artificial intelligence for sentiment analysis, an increasingly popular empirical approach to understanding people's emotions, attitudes, and opinions. In this study, we conduct an exploratory assessment of the sentiment inference capabilities of several leading large language models: ChatGPT, DeepSeek, Llama, Gemini, and Claude. Specifically, we analyze 195 political posts in the social media platform X related to the U.S. elections to compare model performance in sentiment classification tasks, benchmarking their judgments against human-coded ground truth. Results of the study reveal that the LLM majority decision of all LLMs outperformed individual models with an accuracy of 0.831 and Cohen's Kappa of 0.662, compared to individual models, with Claude achieving the highest individual performance (accuracy 0.826, F1-score 0.823). Strong interrater agreement was observed among LLMs (Krippendorff's Alpha 0.739), though alignment with human ground truth was lower (Alpha 0.660), with discrepancies often due to sarcasm and multimedia misinterpretation. Overall, the study contributes to current applications of artificial intelligence in the analysis of textual and visual data, suggesting that large language models can serve as reliable tools for automated sentiment classification when benchmarked against human coding, especially when their combined inference power is computed, as the collective judgment of LLMs outperform those of individual models.

---


### 214. [LLMs for Reliable and Robust Emotion Annotations in Financial Corpora](https://arxiv.org/abs/2612.07863)

**<font color=#1a73e8>作者：</font>** Jamshed Kaikaus, Robert J. Brunner  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) have emerged as promising data annotators, yet their reliability and robustness for (i) subjective tasks such as emotion annotation, which often lack a gold standard because multiple reasonable interpretations exist for the underlying data, and (ii) high-stakes, domain-specific settings remain underexplored. Leveraging GPT-4o, this work develops and evaluates an explanation-driven framework for emotion annotation in financial earnings calls, using a two-stage prompt that first summarizes prepared remarks and then conditions on this summary to label each utterance while generating a natural-language explanation. Across ten system configurations, acoustic features are incorporated into prompts and the temperature parameter is varied to characterize the trade-off between model determinism and output diversity. Annotations are characterized by reliability, measured as internal consistency across repeated responses, together with explanation consistency and grounding, treating model-generated explanations as observable diagnostic signals. Findings indicate that low-temperature systems yield stable, grounded outputs and that, within fixed configurations, explanation consistency co-varies weakly but consistently with label agreement. In a crowdsourced preference study, graduate students with domain expertise showed a small, order-confounded preference for the low-temperature system and no reliable preference between prompts with and without acoustic features. Directional patterns are examined in two additional models, Llama 3.3 and Claude Sonnet 4.6, at a low temperature and the highest supported under the deployments used. These results characterize how prompt design and temperature shape the reliability and explanation consistency of LLM annotations in a subjective, domain-specific task, offering an evaluation protocol for settings without a gold standard.

---


### 215. [gender-predict: An open, offline tool for inferring gender from full names, with documented error across 40 countries](https://arxiv.org/abs/2612.07866)

**<font color=#1a73e8>作者：</font>** Guglielmo Pescatore, Greta Iapalucci  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Research on gender inequality often relies on data that record names but not gender, which must then be inferred. The tools available are commercial services, open dictionaries of given names and large language models; each has limitations of cost, coverage, confidentiality or reproducibility, and their error is seldom documented in the detail that an analysis needs. We present gender-predict, an open tool that infers a binary gender label from a person's full name with a small character-level neural network, runs offline on a personal computer and is distributed with a fixed, versioned model. We evaluated it on a gold standard of 97,273 persons from 40 countries built from Wikidata and validated by hand on a sample, on public registers of Italy, France and Brazil, and on published benchmarks, alongside two dictionaries, a commercial service and five language models. On the gold standard the error is 2.8% (1.3% in 25 Western countries, 5.7% in the other 15), and 0.6% on Italian municipal administrators. This is in the range of a leading commercial service and of the best local language model, and below the dictionaries. Two hosted language models are more accurate, by 0.5 and 1.2 points, but not significantly so for persons without a Wikipedia page, which is consistent with their partly recognising known persons. The family name reduces the error by about 30%, mainly because it indicates the language in which to read the given name. Errors concentrate on rare and ambiguous names and on East Asian names, and on the gold standard women are classified as men about twice as often as the reverse; we show how this biases an estimated share of women and when a correction by error rates helps. The tool, the gold standard and the answers of the systems compared on it are openly available.

---


### 216. [PathoVERA: Learning and Using Visual Evidence for Generalizable Pathology Reasoning](https://arxiv.org/abs/2612.07869)

**<font color=#1a73e8>作者：</font>** Sameer Ambekar, Gexin Huang, Myeongkyun Kang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Pathology vision-language models (VLMs) can answer diagnostic questions accurately while failing to recognize the visual evidence needed to support their predictions. We study this gap through two complementary tasks: localizing tissue regions described in text and recognizing fine-grained morphology in visual question answering. We find that existing models often mislocalize relevant regions and retain substantial question-answering performance even without the image. Increasing decoder capacity offers limited improvement, suggesting that visual learning remains an important bottleneck. To address both failures, we propose PathoVERA, a perception-centered approach to learning and using visual evidence in pathology. First, we adapt the vision encoder with region-level supervised fine-tuning, so that its representations capture both the morphology and the location of the evidence a query refers to. Second, we introduce perception-based reinforcement learning with pathology-specific rewards that also shape how the model reasons about the evidence before answering. Finally, at inference, PathoVERA selects a consensus box across rotated and reflected views for grounding and reasons before answering for VQA, with no labels or parameter updates. Across public pathology grounding and question-answering benchmarks, PathoVERA improves grounding over baselines and shows greater performance gains from the presence of the image in our image-dependence comparisons. Extensive comparisons show that strengthening visual learning improves grounding more than increasing the decoder's capacity. The improvements also transfer to out-of-distribution datasets, supporting the value of learning visual evidence for generalizable pathology reasoning.

---


### 217. [General-purpose language models predict variant effects across molecular systems](https://arxiv.org/abs/2612.07874)

**<font color=#1a73e8>作者：</font>** Yanjie Huang, Mengyan Chen, Yunpeng Xia 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> General-purpose language models are emerging as promising tools for predicting mutational effects. Here, we benchmarked their performance across diverse molecular systems under zero-shot and few-shot settings, as well as multi-round feedback-guided candidate selection. These models matched or outperformed specialized biological models, and further analyses indicate that general biological knowledge and reasoning underpin this performance.

---


### 218. [No Silver Bullets for Top-Ranked ARC-AGI-2 & 3 Agents](https://arxiv.org/abs/2612.07885)

**<font color=#1a73e8>作者：</font>** Yi-Chia Chen, Simon Frieder  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> We present a coding-agent system for the ARC-AGI-2 and ARC-AGI-3 Kaggle tracks of ARC Prize 2026, built on the open-source LLM Qwen3.8-Flash-Next and run without internet access on limited hardware and time. For ARC-AGI-2, independent agents construct and test transformation programs in separate workspaces, and a refiner inspects their solutions and revises candidate outputs. For ARC-AGI-3, test-time learning happens only through the context and the agent's own files: each agent tests hypotheses about a game's rules with short action batches and records confirmed rules, ruled-out hypotheses and reusable scripts in files that persist across context windows. No weights are trained on the test games, and there is no learned exploration policy. Both pipelines run on the Codex agent runtime. To deploy the 176B-parameter LLM alongside concurrent agent sessions, we combine expert pruning, three-bit expert quantization and quantization-aware distillation. We adapt SGLang to keep sparse-attention history in host memory and preserve session state across tool calls, reducing memory pressure and repeated prefill, and a speculative drafter trained on agent trajectories improves decoding throughput. A server-side trajectory recorder preserves exact token sequences and behavior probabilities, supporting distillation and offline reinforcement learning (RL) on trajectories from the deployed runtime. One selected submission per track uses RL-trained weights, loaded at start-up on ARC-AGI-2 and swapped in after six hours on ARC-AGI-3. Our highest-scoring submissions scored 87.22 on ARC-AGI-2 (four L4 GPUs, twelve hours) and 75.56 on ARC-AGI-3 (one RTX PRO 6000, nine hours) on the public leaderboards. Taken together, our results show that there is no silver bullet: top-ranked performance comes from many complementary design, inference and training choices, not from any single component.

---


### 219. [CodeV: Taming Video Generation via Agentic Coding](https://arxiv.org/abs/2612.07890)

**<font color=#1a73e8>作者：</font>** Longbin Ji, Wenxue Li, Kaifei Wang 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recent advances in video generation are shifting the paradigm from coarse-grained synthesis toward fine-grained directorial control. However, existing models still struggle to satisfy complex, compositional constraints, particularly in achieving fine-grained intent alignment, accurate and expressive motion dynamics, and persistent scene--state consistency across shots and viewpoints. To address these challenges, we propose CodeV, a framework that couples code-driven spatiotemporal proxy generation with diffusion-based photorealistic video synthesis. To construct accurate proxies under intricate constraints, we develop Hierarchical Agent Orchestration for coordinated constraint interpretation, spatiotemporal planning, adaptive motion modeling, and code generation, together with Constraint-Aware Adaptive Refinement for execution-based verification and targeted iterative correction. We further introduce a Generalized Proxy Renderer that combines Cross-Granularity Proxy Training with proxy-prompt alignment, enabling precise spatiotemporal control and robust generalization across proxies of varying geometric complexity. Its versatility extends beyond agentic coding to broader 3D content creation and animation workflows. Furthermore, we introduce CodeVid-Bench, a comprehensive benchmark featuring intertwined action, camera, and scene-state constraints. Extensive experiments on CodeVid-Bench and a public benchmark demonstrate that CodeV substantially outperforms state-of-the-art open-source video generation models and achieves performance comparable to leading closed-source models in constraint satisfaction, motion quality, and scene-state consistency.

---


### 220. [Sparse Autoencoder Features Causally Influence Active-Site Token Predictions](https://arxiv.org/abs/2612.07896)

**<font color=#1a73e8>作者：</font>** Amartya Hatua, Ashley Nicole Babjac, Adrienne Hoarfrost  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Protein language models (PLMs) encode rich functional information, yet how this information is organized internally and whether specific features causally drive predictions remain unclear. We study enzyme-function representations in ESM-2 using layer-wise probing, sparse autoencoders (SAEs), and causal intervention. Functional information peaks at an intermediate layer rather than the final layer, suggesting that layer selection matters for downstream function prediction. A TopK SAE trained on this layer recovers EC-specific features that strongly localize to annotated active sites, with active-site residues ranking in the top 5\% of feature activations in 97.1\% of cases. Ablating these features selectively degrades active-site predictions, whereas matched random controls show no comparable effect. These results identify both where functional information is most accessible in ESM-2 and which sparse features are causally involved in its predictions.

---


### 221. [Hit or Miss? Synthetic In-Context Demonstrations for Spatial Reasoning in Vision-Language Models](https://arxiv.org/abs/2612.07901)

**<font color=#1a73e8>作者：</font>** Davide Fiorentini, Saptarshi Neil Sinha, Subhankar Roy  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-language models (VLMs) recognize objects well but remain unreliable at spatial reasoning, and whether synthetic exemplars improve reasoning on real images remains unclear. We introduce SCoRE (Spatial Consensus-based Rationale Extraction), a training-free framework that transforms synthetic tasks into worked examples by selecting the best-grounded rationale from $K$ VLM-generated trajectories following spatial grounding, spatial projection, and deduction, using ground-truth agreement or majority consensus. Across four 4-7B VLMs on EmbSpatial-Bench and SpatialMQA, the best configuration achieves the highest accuracy in seven of eight model-benchmark pairs, with a 13.1-point gain for the weakest zero-shot model, although improvements elsewhere remain within statistical uncertainty and require calibration. Beyond accuracy, SCoRE improves answer stability, recovers otherwise unusable responses, and reduces answer-letter bias. Ablations show that a single demonstration, a small sampling budget, label-free consensus, and even the simplest synthetic source can suffice, suggesting that demonstration structure matters more than content. We will open source the code and datasets at: this https URL.

---


### 222. [Formatting Instructions For Workshop on Neural Network Artifacts as a New Data Modality](https://arxiv.org/abs/2612.07921)

**<font color=#1a73e8>作者：</font>** Amartya Hatua  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Recent work suggests that some language-model representations are especially accessible for verbal report, raising the possibility that models could be trained to faithfully describe their own internal states. We test whether such verbalization reflects genuine internal access or merely reconstruction from correlated input cues. Across GPT-2 (124M), Qwen2-0.5B-Instruct, and Llama-3.1-8B-Instruct, we causally edit concept directions at intermediate layers and train lightweight LoRA adapters to report the edited concept. Under standard correlated training, all three models achieve near-perfect reporting accuracy and generalize across unseen layers, positions, and intervention strengths. However, this apparent success collapses under a \emph{decorrelation} test in which prompt content conflicts with the edited direction: direction-following accuracy falls to 0\%, input-following reaches 100\%, and the direction-following index is $-1.0$ for all three models. Ablation experiments further show that removing the edited direction does not affect reporting accuracy, indicating that the learned verbalization channel is non-causal. Llama-3.1-8B additionally collapses held-out concepts onto nearby trained concepts, suggesting generalization through representational similarity rather than semantic content. In contrast, a safety-oriented prompt-injection experiment with semantically varied training examples produces direction-following behavior on held-out phrasings, with particularly strong causal evidence in Llama-3.1-8B. These results show that high verbalization accuracy alone is insufficient evidence of introspection. We argue that \emph{decorrelated interventions and causal ablations are necessary tests for faithful internal-state verbalization}.

---


### 223. [UnderPar: A Budget-Capped LLM Agent Harness for Lean Proof Optimization](https://arxiv.org/abs/2612.07926)

**<font color=#1a73e8>作者：</font>** Xinyu Guo, Zelin Zhao, Cassie S. Mitchell 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> We present UnderPar, our entry to the closed-source track of the Lean Refactor Arena. It shortens Lean 4 proofs and reduces their elaboration cost while preserving their statements, under a model budget of USD 3 per problem at OpenRouter list prices. Three agents using Claude Opus 5.5 propose patches. A patch must compile on every listed toolchain and improve the local score. The harness rests on three ideas. First, the delta conversation: within a cached conversation, later turns append only new information. Across two successive runs on the same 47 problems, the run with delta conversations used 24% more input tokens per call at about 10% lower mean input cost. Uncached input billed at the standard rate fell from 5,793 to 175 tokens per call. Second, a rule-based search that calls no model: eight families of text edits, each kept only if Lean accepts it and the score rises, lift the mean score of 47 problems from 33.2 to 39.8 before the first model call. Third, we use category-specialized agents across six corpora (Strata, PhysLib, CSLib, ArkLib, LeanPool and PutnamBench). On 18 benchmark problems, four recipe variants differed by at most 1.7 points in overall mean score and by up to 10.8 points in the three-problem category means. Our final submission includes 47 proofs from the reported run and 13 from earlier runs. Each was generated from its original benchmark proof under a USD 3 model budget. Together they achieved a combined leaderboard score of 84.71% (length reduction 74.04%, heartbeat reduction 80.08%, zero-shot 100%). Code: this https URL.

---


## ⚠️ 待复核论文

> 以下论文保留内部待复核标记，并统一放在大模型章节末尾。

### 224. [Flux Learns to Write](https://arxiv.org/abs/2612.06439)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Onkar Susladkar, Tushar Prakash, Kiet A. Nguyen 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multimodal Diffusion Transformers (MM-DiTs) jointly attend to image and text tokens, introducing image-to-text feedback and implicit visually grounded semantics, making them promising for unified understanding and generation. However, existing approaches largely expose this capability only through pixel-level grounding and editing, while their reliance on full-sequence text denoising limits coherent long-range reasoning over jointly grounded visual and textual information. Moreover, weak cross-modal coupling limits visual feedback to textual reasoning, leading to semantic misalignment. We propose UniFlux, which adapts a pretrained MM-DiT for multimodal understanding using block-wise discrete flow matching, for long and coherent multimodal reasoning while preserving its generation prior. We further introduce X-GRPO, a cross-modal reinforcement-learning objective that couples separately normalized text- and image-side advantages through positive-gated multiplicative credit, assigning positive rollout credit only when both reasoning quality and image-regeneration fidelity exceed their respective group baselines. Across eleven understanding and generation benchmarks, UniFlux achieves strong performance, with leading results on multiple benchmarks among the evaluated unified models.

---


### 225. [Judging chains of thought before they end](https://arxiv.org/abs/2612.06454)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Akshay Balsubramani  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> A reasoning model works through a chain of thought before it answers, and every step it writes costs computation. Serving or training one means deciding when a chain's answer is settled enough to stop, how to split a budget across problems, and how to reward steps. A process reward model, a second model that grades each step, turns a chain into a running tally of evidence on whether its final answer will be right. When the grades are calibrated and, given whether the chain is correct, independent and equally informative, a correct chain needs on average about $\log((1-\delta)/\delta)/K$ steps to call its outcome with confidence $1-\delta$, where $K$ is the evidence one grade adds. So more confidence costs only logarithmically more steps, while a scorer half as sharp doubles them. The paper proves this law, extends it to grades whose sharpness drifts along the chain, and uses it to build a stopping rule, a recalibration fitted on held-out labels, a meter that ranks problems by difficulty from their first steps, and a rule for splitting one budget. It also builds a per-step training reward whose total over a chain is the outcome reward plus a bonus on the scorer's final confidence. A chain's length is the time its evidence takes to become decisive, so a scorer twice as sharp roughly halves the reasoning needed for a confident verdict.

---


### 226. [Beyond Translation: Testing When Culturally Adapted Bias and Toxicity Benchmarks Remain Comparable](https://arxiv.org/abs/2612.06498)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Klaudia-Doris Thellmann, Bernhard Stadler, Dan Saattrup Smart 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Bias and toxicity benchmarks are often adapted to new languages and cultures, and researchers compare scores from the original and adapted benchmarks. Such comparisons assume that both versions measure comparably, yet this assumption is rarely tested. To examine this assumption, we introduce the Adaptation Validity Protocol (AVP), a behavioral screening test based on differential item functioning (DIF). We apply AVP to 32 original-adaptation comparisons of BBQ, RTP-LX, and HolisticBias with 84 LLMs. Comparability cannot be taken for granted: we detect DIF in 63.1% of tested BBQ units and 78.6% of tested HolisticBias units, while almost half of the matched RTP-LX pairs (47.1%) show too little variation in model responses to be tested. The overall detection patterns remain largely stable across our robustness checks, and we detect DIF even in pairs that passed our human audit. A careful adaptation therefore does not guarantee that models respond to both versions in the same way. AVP makes this comparability testable and shows which conclusions depend on pairs whose comparability is in doubt, without requiring the causes of the differences to be known.

---


### 227. [SpatialCell-JEPA: do pathology foundation-model cell embeddings already encode neighborhood context?](https://arxiv.org/abs/2612.06501)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Sunho Park, Max Van Belkum, Minji Kim 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> A cell in tissue is best understood in its spatial context. We set out to use that context to improve cell typing in hematoxylin and eosin (H&E) images. Borrowing the prediction objective of joint-embedding predictive architectures (JEPA), we train a predictor to estimate a cell's frozen foundation-model embedding, with a heteroscedastic noise term, from its spatial neighbor cells, and evaluate on patient-held-out cell typing across twelve Visium HD slides. It did not improve typing: the neighbor-derived estimate types cells as well as the cell's own embedding (macro-F1 0.619 vs. 0.616, logistic probe, 56 $\mu$m crop); in all eight probe and crop settings their difference stays within $\pm$0.011 at 90% confidence, and a predictor trained on a second foundation model differs by -0.0022. Two measurements on the main foundation model point to why. The predictor's attention is local: it uses about seven of its 36 context cells, at a weighted mean distance within the half-width of the crop the embedding was computed from. A cell-only embedding, with the encoder allowed to see only the patches on and around the cell, types worse and knows little more about its neighbors' types than its own type implies; adding back the neighborhood estimate, computed with the target masked out of its neighbors' crops, restores the typing score. Local differences remain. Grouping cells by how many of their eight nearest neighbors share their reference type (a diagnostic, as it uses reference labels), the estimate types worse than the cell's own embedding where no neighbor shares the type, and better, under a nonlinear probe, where all do. The estimate is thus a reading of the neighborhood, not a copy of the cell. As far as cell types can show, the main foundation model's cell embedding already carries its neighborhood context; a separate reading of the neighbors changes typing locally rather than globally.

---


### 228. [When We Don't See the Same Picture: Aligning Agents with Divergent Visual Spaces](https://arxiv.org/abs/2612.06603)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Muhammad Gul Zain Ali Khan, Stephan Alaniz, Eric Schulz 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> An estimated 2.2 billion people worldwide live with some form of vision impairment. However, while modern models perform well for the general public, they often struggle to communicate effectively with agents under divergent visual perceptions. In this work, we seek to study how we can aligns under divergent visual space using Reinforcement Learning. Because simulating such interactions in the real world is costly, we adopt image reference games as a controlled testbed and design experiments with five distinct perceptual distortions inspired by real human visual impairments (e.g., cataract, color blindness). We evaluate in two settings, online and offline, with four post-training algorithms: SFT, DPO (offline) and KTO, GRPO (online), providing the first systematic study of alignment under divergent visual perceptions. Our results reveal that (i) offline adaptation can provide strong improvements, with DPO consistently outperforming other methods when supported by high-quality preference data; (ii) Online methods can provide a robust alternative in absence of preference dataset and among online adaptation methods, GRPO shows more consistent gains, and (iii) qualitative analysis shows that adapted agents align their descriptions toward perceptual features accessible to their conversation partners. We release our code and dataset.

---


### 229. [Unifying Expert Distillation for Multimodal Understanding and Generation](https://arxiv.org/abs/2612.06875)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Quanfeng Lu, Yike Wang, Yuheng Lei 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Can a model that already understands, generates, and edits images improve all three capabilities together? We introduce \emph{IRIS-OPD}, a joint on-policy distillation method that consolidates task-specific teacher knowledge in one unified multimodal student. Each task is routed to its corresponding teacher, which predicts at states sampled by the current student. The student matches next-token distributions at autoregressive answer prefixes for understanding and flow velocities along diffusion trajectories for image generation and editing. These objectives jointly update the student without requiring dataset-provided reference answers or target images as training targets. The updated student supplies the states for the next iteration. Across 22 benchmarks, IRIS-OPD improves BAGEL on average in both general and reasoning evaluations across all three tasks. Controlled state-source comparisons show stronger performance than three off-policy controls on representative reasoning benchmarks across the three tasks. Compared with understanding-only and generation-and-editing distillation on their respective tasks, IRIS-OPD approaches their mean relative gains over BAGEL on general evaluations and exceeds them on reasoning evaluations in all three tasks.

---


### 230. [What Makes a Wrong Click? An Empirical Analysis of Decision Reliability and Failure Detection in GUI Agents](https://arxiv.org/abs/2612.06972)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Bin Zeng, Ruoyu Chen, Xianghao Jiao 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Graphical user interface (GUI) agents interact with applications to complete user tasks, but incorrect clicks can propagate errors through subsequent decisions. We study click-decision reliability before execution through three model-internal signals: reasoning uncertainty, coordinate uncertainty, and reasoning-action representation coupling. We measure reasoning uncertainty using chain-of-thought entropy, develop a structure-aware coordinate uncertainty measure that accounts for digit position and coordinate length, and quantify coupling using cosine similarity between reasoning and coordinate-generation hidden representations. Higher reasoning entropy is associated with erroneous clicks, while accounting for the unequal spatial effects of coordinate digits and uncertainty in coordinate length improves error detection. Erroneous clicks often exhibit stronger representation-level coupling, indicating that greater reasoning-action similarity does not necessarily imply more reliable decisions. We combine these signals through fixed-weight and supervised logistic-regression fusion for click-error detection. Scores use token distributions and hidden representations from standard decoding, without reference annotations for the current decision, additional sampling, or external verifier calls at inference time. Offline experiments on individual click predictions from three GUI agents across four mobile benchmarks show improved macro-average detection performance over individual signals. Under five-fold episode-grouped cross-validation, supervised fusion achieves a macro-average AUROC of up to 0.7353.

---


### 231. [How Far Can We Compress? On the Limits of KV Caching for Vision-and-Language Navigation](https://arxiv.org/abs/2612.06975)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Wenhan Jiang, Jiabao Wu, Linrui Xu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Compressing the visual key-value (KV) cache of vision-and-language navigation (VLN) agents involves two decisions: which entries to retain and at what precision to store them. Hybrid methods typically derive both decisions from a single attention-based importance ranking, which assumes that entries worth retaining also deserve higher precision. We find that an entry can be costly to delete yet tolerate low-precision storage. A local analysis explains this mismatch: attention measures how strongly an entry is used, but deletion and quantization alter the entry in different ways. In controlled offline experiments on NaVILA, NaVid, and StreamVLN, matching measured rankings to operations lowers reference-action NLL by 2%-11% compared with reusing the measured deletion ranking, at the same operation counts and bytes. Used as an oracle, these rankings lower NLL by 16%-38% compared with the strongest of five adapted scoring rules, leaving headroom for operation-aware signals. Building on this finding, we introduce OpKV, a training-free method in which attention scores guide deletion and an attention-output reconstruction loss, computed with queries the model has already produced, guides precision allocation. Across 18,372 closed-loop episode executions on R2R-CE and RxR-CE, OpKV retains 95.67%-101.97% of the uncompressed agents' navigation success rate on all three frameworks at a nominal visual-KV compression of approximately 18x. These results identify operation-specific signals, beyond a shared attention ranking, as a complementary axis for KV-cache compression.

---


### 232. [CED-Loop: Depth Looping for Memory-Bound Decoder Inference](https://arxiv.org/abs/2612.07005)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Xinyu Nan, Zinan Wang, He Huang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Long-context agentic inference increasingly relies on prefill-decode (PD) disaggregation to separate compute-bound prefill from memory-bound decode. While the Causal Encoder-Decoder (CED) architecture halves prefill computation by splitting the model into an encoder and a decoder that reuses the encoder's global KV cache, it introduces a bandwidth-bound prefill tail where full model weights are read for very few tokens. Conversely, Looped Transformers compress parameter storage by a factor of r via in-place weight reuse without changing logical FLOPs, shrinking the resident weight footprint and easing memory-movement bottlenecks. Together, looping and CED naturally complement each other to boost overall serving throughput.
To overcome this memory-movement bottleneck, we propose CED-Loop, a hybrid architecture that trades decoder parameters for recurrent iterations. Specifically, CED-Loop consolidates independent decoder layers into fewer physical blocks executed r times in place, cutting distinct decoder parameters by roughly r-fold while preserving logical depth and per-token FLOPs. To prevent iterative collapse into uniform repetition, each step integrates dedicated normalizations, residual scalers, and a shared loop embedding. Furthermore, a single global KV projection computed at the encoder-decoder boundary is reused across all blocks and iterations. This collapses the KV cache from a dense, layer-proportional state into a single global cache plus bounded local windows, rendering KV memory invariant to r.
Despite achieving significant reductions in KV cache and memory footprint compared to non-looped and dense models, CED-Loop maintains on-par training behavior and evaluation results, exhibiting no noticeable degradation in either model quality or convergence.

---


### 233. [One Model Does Not Fit All Attacks: Sparse Expert Specialization for IEEE 802.11 Intrusion Detection](https://arxiv.org/abs/2612.07101)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Salem Titouni, Massinissa Belazzoug, Boualem Hammache 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Wireless Intrusion Detection Systems (WIDS) for IEEE 802.11 enterprise networks face two coupled challenges: severe class imbalance across attack families, and structural heterogeneity of the class-conditional feature distributions, in which volumetric, protocol-exploitation and application-layer attacks occupy distinct discriminative subspaces. Existing methods use a single shared model for all attack types, inducing inter-class gradient interference that degrades detection of low-prevalence families. We propose AS-MoE (Attack-Specialized Mixture-of-Experts), which instantiates conditional computation through (i) streaming preprocessing with dual-criterion feature selection combining gradient-boosted importance and mutual-information relevance; (ii) a Group-Aware Cross-Feature Attention encoder that structures the latent space along four protocol-stack boundaries; (iii) a sparse Mixture-of-Experts layer whose noisy router activates attack-specialized experts alongside a permanently active shared expert; and (iv) a composite objective combining class-balanced cross-entropy with load-balance and orthogonality regularization. On the AWID3 benchmark (36.9 M IEEE 802.11 frames, 14 classes) AS-MoE attains a Macro-F1 of 0.9963 with 1.8 M parameters, exceeding the strongest published baseline by +0.0022, with the largest gains on the four rarest attack families, and its router self-organizes into semantically coherent attack-family roles at a mean routing entropy of 0.61 bits, a 69.5% reduction from the uniform baseline.

---


### 234. [Are Time Series Foundation Models Ready for Real-World Deployment? A Benchmark of Real-World Laws, Paths and Events](https://arxiv.org/abs/2612.07139)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Xihao Piao, Zheng Chen, Yasuko Matsubara 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Time series foundation models (TSFMs) halve the per-step error of seasonal naive, measured by the weighted quantile loss (WQL), on today's leaderboards. Are their forecasts more usable? We present UseCast, a zero-shot benchmark that asks each forecast three kinds of question, fixed in advance. Does it keep the laws the data's publisher documents, such as "a rain total never falls"? Are its sample paths as realistic as the series? Does it get events right, such as "will demand exceed its recent peak"? A forecast succeeds on a window only if every answer is right and its error is not much worse than that of seasonal naive. UseCast has 55 tasks from public data whose evaluation windows all lie in 2026, after the release of every model we test, plus the 100 fev-bench tasks and 32 synthetic tasks. On the 2026 tasks, five quantile-only TSFMs have about half the WQL of seasonal naive, yet as delivered they succeed on 15-21% of windows, against 21% for seasonal naive. Three gaps explain the difference. Laws: a broken documented law is the first failure in 54% of windows; a law fix that only rounds, clips and reconciles the delivered values doubles success to 33-41%. Paths: TSFMs that output their own sample paths pass the realism check on only 13-31% of tasks. Events: even after the fix, a wrong threshold decision is the most common first failure. WQL and deployment success pick different winners on a third of system pairs. Finally, pricing ten actions taken from the forecasts (post hoc) shows that the value of TSFMs is real, but which measure ranks systems by cost depends on the use: WQL for amounts, the threshold call for alarms, and the realism check for the largest jump.

---


### 235. [Fused Multi-Latent Reasoning: Unified Multimodal Reasoning in Latent Space](https://arxiv.org/abs/2612.07173)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Tianrun Xu, Qixun Wang, Yue Sun 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-language reasoning often unfolds through intermediate steps that mix textual reasoning, visual evidence, and cross-modal grounding. Existing latent reasoning methods attempt to move such processes into latent space, but they typically rely on unimodal or weakly coupled supervision, leaving latent units poorly aligned with the multimodal reasoning steps they replace and prone to losing task-relevant visual evidence or semantic intent during compression. Our key insight is that high-dimensional vision-language embeddings can compress interleaved textual-visual reasoning sequences into dense representations that, after adaptation, serve as informative latent units for multimodal reasoning. In this work, we propose Fused Multi-Latent Reasoning (FMLR), a latent-space reasoning framework that learns latent units supervised by fused textual-visual step representations. By distilling step-level multimodal embeddings into latent units, FMLR enables the model to reason over implicit multimodal states. To further improve latent reasoning and control its length, we introduce Minimum-Sufficient Latent GRPO (MSL-GRPO), which combines answer correctness, threshold-based early sufficiency, and a per-unit latent cost to learn concise reasoning and explicit stopping decisions. Experiments on challenging vision-language reasoning benchmarks show that FMLR improves accuracy while producing substantially fewer output tokens than explicit-reasoning baselines. Code, standalone model weights, and full training corpora are publicly released to facilitate future research.

---


### 236. [SwiftCrafter: Convergence-Aware Token Routing for Efficient LiDAR-Guided Driving Scene Reconstruction](https://arxiv.org/abs/2612.07278)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Zheng Fang, Hongyang He, Daizong Liu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> High-fidelity driving scene reconstruction relies on photorealistic novel-view supervision, yet existing diffusion-based methods incur substantial computational costs due to uniform denoising across spatial regions, ignoring the heterogeneous convergence behavior of visual tokens during denoising. We propose SwiftCrafter, a convergence-aware token routing framework for efficient LiDAR-guided driving scene reconstruction. We observe that visual tokens exhibit highly non-uniform convergence patterns along flow-matching trajectories: structurally simple or mildly corrupted regions often converge rapidly, whereas severely degraded regions require sustained refinement. Building on this insight, we introduce a lightweight router that dynamically identifies temporarily converged tokens and allows them to bypass expensive Diffusion Transformer (DiT) inference, while reactivating them when further refinement is needed. This adaptive routing reduces redundant computation while mitigating geometric degradation caused by spatially uniform denoising. To preserve geometric consistency, we further propose Modal-Decoupled Attention (MDA), which injects pixel-aligned LiDAR priors into artifact latents without corrupting geometric features. Combined with KV-cache to avoid repeated LiDAR features computation, SwiftCrafter efficiently synthesizes high-quality novel views for additional reconstruction supervision. Extensive experiments on driving datasets demonstrate that SwiftCrafter substantially reduces latency and memory footprints while preserving or enhancing geometric fidelity.

---


### 237. [Scaling Enables Generalist Brain MRI Foundation Models](https://arxiv.org/abs/2612.07385)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Asbjørn Munk, Stefano Cerri, Jakob Ambsdorf 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Foundation models have emerged as generalists in vision and language, yet brain MRI foundation models typically excel at either classification or segmentation, but not both. Here we show that scale overcomes this trade-off. We introduce BIG-FOMO, a family of 3D vision transformers with up to 1B parameters, pretrained on 2.8M scans from 981 public sources at native resolution. Across 30 tasks, BIG-FOMO outperforms 15 existing methods in overall rank and achieves state-of-the-art performance on both classification and segmentation. Controlled experiments show that transformers benefit substantially more from increased model size and pretraining duration than convolutional encoders, particularly for segmentation. Even with a frozen encoder, BIG-FOMO achieves state-of-the-art classification and retains 94-98% of fine-tuned segmentation performance at a fraction of the compute. Its advantage over existing methods is largest when limited supervision and domain shift coincide, conditions typical of clinical deployment. All pretrained models are publicly available on Hugging Face.

---


### 238. [MiniMax Sparse Attention 2: Hardware-Efficient Long-Context Modeling at Frontier Scale](https://arxiv.org/abs/2612.07395)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Xunhao Lai, Vito Zhang, Yufeng Yang 等 23 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Sparse attention bounds the number of tokens each query attends to, yet reducing theoretical FLOPs does not automatically translate into end-to-end speedups. On modern GPUs, realized efficiency is governed by matrix-units arithmetic intensity, special-function hardware throughput, and the orchestration of computation, communication, and memory access. We present MiniMax Sparse Attention 2 (MSA2), which is co-designed with these hardware constraints. The Main Branch introduces a shared-KV MQA with expanded query heads and larger head dimensions, which elevates arithmetic intensity, amortizes softmax exponential costs, and enables fine-grained block selection. The Index Branch scores blocks by a simple maximum over multi-head logits using only low-precision matrix multiplications and max reductions, and compresses its keys with a learned softmax pooling. A 2-layer lookahead further feeds each indexer from earlier hidden states, moving index scoring and KV loading off the critical path and enabling full KV-cache offloading during decoding. On the systems side, we develop highly efficient kernels for sparse attention, Top-k selection, and the KL loss that achieve high hardware utilization. For training, our context-parallel system, MagiSparse, balances causal workloads and overlaps mask-aware, hierarchical KV communication with computation at low compute-unit cost. Deployed in every attention layer of MiniMax-M4, MSA2 reduces the per-token, per-layer KV cache by 4 times over MiniMax-M3 and achieves 4.48 times and 8.00 times the sparse attention TFLOP/s of MSA in FP8 prefill and decoding.

---


### 239. [Spatially Adaptive Convolutions via Attention-Routed Expert Mixtures](https://arxiv.org/abs/2612.07446)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Saeshwaran Arul Murugan, Amsaprabhaa Mathivaanan  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Convolutional autoencoders have been widely used for image reconstruction due to the local receptive fields and inductive biases of convolutional operators. However, conventional convolution applies the same learned transformation across spatial locations, limiting the ability of a single operator to adapt to heterogeneous local structures. We investigate whether this limitation can be addressed by learning a spatially varying composition of distinct convolutional transformations. We propose a mixture-of-experts (MoE) based adaptive convolutional autoencoder in which a fixed bank of structurally heterogeneous three-dimensional convolutional experts provides distinct transformations, while a spatial routing mechanism determines their contributions at different locations. In the encoder, localized window representations are processed by an attention module to produce spatially varying expert weights, which are interpolated to form a dense routing field. The resulting formulation retains the parameters of the individual experts while allowing their effective composition to vary spatially. We evaluate the framework on three-dimensional magnetic resonance imaging (MRI) reconstruction using the IXI-T1 dataset, focusing on the behavior of the learned experts and their spatial routing. The individual experts exhibit systematically different responses to image structure and spatial frequency, while routing redistributes their contributions across the feature map and retains a soft, non-uniform mixture rather than hard expert assignment. These observations are consistent with functional specialization emerging among heterogeneous convolutional operators through spatial routing.

---


### 240. [Just-in-Time Physics Adaptation: Regime-Adaptive PINNs](https://arxiv.org/abs/2612.07495)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Lefei Zhang, Jian Cheng Wong, Chin Chun Ooi 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Physics-informed learning enforces governing equations as inductive biases in neural models, enabling data-efficient solution of differential equations. Many applications involve parameterized families of partial differential equations (PDEs) that share a common form yet span heterogeneous parameter regimes, requiring models to rapidly adapt and generalize to unseen parameter settings. We study physics-informed meta-learning with just-in-time physics adaptation, where a task-specific linear output head is solved by ridge least squares, yielding a stable and differentiable closed-form adaptation. A central challenge arises under multi-regime task distributions: widely separated regimes induce distinct solution structures and adaptation geometries, such that naive pooling can cause severe negative transfer. We show that (i) training on a single regime fails to transfer across regimes, and (ii) a shared meta-learner trained on multiple regimes can degrade on all regimes. While mixture-of-experts is a natural regime-adaptive strategy, it requires explicit expert selection and tends to be brittle when regime boundaries are ambiguous or continuous. To overcome these challenges, we propose a regime-adaptive physics-informed meta-learning framework that avoids expert selection and explicit regime clustering by conditioning the representation on a learned task embedding through a nonlinear fusion network, followed by just-in-time physics adaptation. We introduce two geometry-aware measures: PDE-constraint compatibility characterizes within-task PDE-constraint interaction, and adaptation-geometry divergence captures cross-task adaptation mismatch through the task-specific least-squares geometry. Our evaluations on benchmark datasets demonstrate improved cross-regime generalization of our framework and provide interpretable regime separation analyses and ablation studies.

---


### 241. [Simple Training Data Modifications Improve AI Backdoor Persistence](https://arxiv.org/abs/2612.07614)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Will Knottenbelt, Felix Tudose, Divya Agarwal  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> AI backdoors could soon pose a significant threat to national security. If a cyber attacker plants hidden backdoors into models developed by a company like Anthropic or OpenAI, they could be used to compromise any organization those companies serve, such as government and military organizations. Fortunately, recent work suggests planting harmful backdoors like helpful-only backdoors (which override the model's safety guardrails) might be difficult, since backdoors introduced before post-training are often removed by later training stages. However, we show that there are simple data-design techniques that improve how well backdoors persist through clean training. Two such techniques are (1) training a model to use its chain-of-thought to justify its harmful behavior by claiming it is part of a safety evaluation ("CoT justification") and (2) mixing the malicious data with data resembling the later post-training data ("distributional inoculation"). On OLMo-3, after 1B tokens of clean post-training (Think-SFT), CoT justification increases the backdoor's attack success rate from 0.12 to 0.77, and adding distributional inoculation increases it to 0.96. These techniques also improve persistence in other training settings and on other model families. Our work suggests that AI backdoor attacks might be more viable than previously thought. However, whether a backdoor would persist through a full frontier training run remains uncertain, so we recommend that AI companies further investigate this threat at larger scales of training.

---


### 242. [HyFF: Atomic Foundation Models on the Speed-Accuracy Frontier](https://arxiv.org/abs/2612.07616)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Zihan Wang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> HyFF is a family of atomic foundation models for molecular and materials simulations, developed and trained using the Hyra 2.0 research agent. HyFF V1.5 adds sub-millisecond Flash models and 24.4-million-parameter Pro models for molecules and inorganic materials. Flash uses Cartesian equivariant blocks with block-specific cutoffs. Pro uses narrow edge messages and spherical-grid updates. On the full OMol25 validation set of 2,762,021 structures and a 2,586-atom molecular dynamics benchmark on one NVIDIA H20, HyFF models form the force and energy speed-accuracy Pareto frontiers among 23 evaluated models. Mol-Pro-V1.5 achieves force and energy mean absolute errors of 4.57 meV/angstrom and 0.357 meV/atom at 15 times the speed of DPA4-Pro. As of 3 December 2026, Mat-Pro-V1.5 ranks first overall on Matbench Discovery with a combined performance score of 0.938, and Mat-Flash-V1.5 has the shortest DynaMat runtime. HyFF also runs a 100 ns simulation of a 58,560-atom membrane protein system and follows bond rearrangement in an enzyme. Code and model weights are available at this https URL.

---


### 243. [An Ontology-Guided Chest CT Foundation Model with Large-Scale Radiology Report Supervision](https://arxiv.org/abs/2612.07933)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Han Liu, Bogdan Georgescu, Pranjal Sahu 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Routine radiology reports offer abundant supervision for medical foundation models (FMs). However, free-text reports vary in wording and structure, while alignment between images and full reports leaves finer clinical detail implicit. We propose a compositional clinical ontology that organizes varied report descriptions into structured clinical knowledge at multiple levels of granularity. The ontology defines shared clinical categories that provide consistent targets for vision-language pretraining. We introduce an ontology agent that constructs this ontology from bottom-up report observations and top-down clinical knowledge and guidelines. Report observations establish the range of clinical properties covered by the reports, while clinical knowledge guides their definitions and category boundaries. The ontology then guides joint alignment of image features with reports, anatomy, findings and attributes to learn a unified image representation. We present a chest CT FM pretrained on about 250K CT images with supervision from 1.7M findings, 1.8M attributes and 12.7M anatomical structures. We evaluate the model on three in-house benchmarks comprising about 41K CT images from lung cancer screening and diagnostic cohorts at multiple institutions, with radiologist annotations and report-derived labels. Our model substantially outperforms existing CT FMs in finding detection and clinical characterization. It also leads the public CT-RATE benchmark under frozen-encoder probing. These results highlight the value of principled ontology design for learning from routine reports and its potential to build medical FMs at scale.

---


> [!TIP]
> 当前位于：**201-243**（第 5/5 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | **201-243**

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
