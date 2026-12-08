# 🧠 大模型相关研究 | 2026年12月09日

> 本类共 **558** 篇论文：已确认 **525** 篇，待复核 **33** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**451-500**（第 10/12 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | **451-500** | [501-550](./part-11.md) | [551-558](./part-12.md)

---

### 451. [Q-Filtered Decoding: Tuning LLMs While Retaining Their Strengths](https://arxiv.org/abs/2612.11172)

**<font color=#1a73e8>作者：</font>** Hen Davidov, Bat-Sheva Einbinder, Yarin Gal 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> LLMs are highly capable, yet they may still be imperfect with respect to a variety of success criteria, such as safety, contextual faithfulness, or reasoning. Given such a criterion, we seek to take a capable, trained LLM and tune it to increase its rate of successful responses. Raising this rate requires changing the responses that would fail. Changing a response that would succeed is, in contrast, an unnecessary intervention: it cannot raise the success rate, and it risks properties that the criterion does not measure. We formalize this tradeoff as raising the success probability while controlling the rate of unnecessary interventions, and derive Q-Filtered Decoding (QFD) from this formulation. At each step, QFD removes the candidate tokens whose probability of leading to a successful generation falls below a threshold. With these probabilities known exactly, QFD's threshold determines a lower bound on the probability that it leaves a successful generation of the base model unchanged. In practice, QFD estimates these probabilities for all candidate tokens at once with a single matrix applied to the model's final hidden state, adding at most $0.25\%$ to its parameters and leaving the base model's weights frozen. QFD achieves a median throughput of $99.7\%$ of the base model's. On nine task-model pairs covering mathematical reasoning, contextual faithfulness and harmful compliance, QFD at the largest intervention strength we evaluate raises the success rate by $0.02$-$0.21$ while leaving $17$-$41\%$ of the base model's successful generations unchanged. We compare it with the baselines that reach its success rate. On seven of the nine pairs, each of these baselines leaves less than $4\%$ unchanged. On seven, QFD tuning overcorrects the least, for example by refusing the fewest safe requests.

---


### 452. [OmniDeBERTa: Replacing Modality Towers with One Efficient Encoder that Embeds, Decides and Writes across Text, Images and Speech](https://arxiv.org/abs/2612.11176)

**<font color=#1a73e8>作者：</font>** Mykhailo Shtopko, Ihor Stepanov, Dmytro Vodianytskyi 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Multimodal embedding models are usually built from separate towers, with a language model, a vision encoder and an audio encoder that together run hundreds of millions of parameters per input. We present OmniDeBERTa, a family of compact encoders in which text, images and speech pass through one DeBERTa trunk with a feed-forward expert per modality. The encoder is trained from scratch, and the only pre-trained network used in training is a multi-tower teacher, EmbeddingGemma-2, which supervises two depths of the student. A middle layer predicts discrete codes of the teacher's patch and frame features, and the top layer matches the teacher's embeddings and their neighbourhoods. Masked language modelling and cross-modal reconstruction in the same trunk let the encoder also make token-level decisions and write captions and transcripts without a decoder. With 115M active parameters, OmniDeBERTa-300M-A115M-Embedder scores 66.3 on MTEB(eng, v2), 1.2 points below the teacher's public results, reaches 91.5% of the teacher on the English non-OCR tasks of MIEB with 2.7x fewer active parameters per image, and comes within 1.2 points of it on the English speech tasks of MAEB. The 4-layer OmniDeBERTa-100M-A30M-Embedder, with 30M active parameters, keeps 96.7% of the teacher's MTEB score. OmniDeBERTa-300M-A115M-Base transcribes LibriSpeech with 3.6% and 7.3% WER on test-clean and test-other, close to Whisper this http URL, and reaches 79.0 CIDEr zero-shot on NoCaps with selection among six candidates. All Embedders share the teacher's vector space and, on GPU with our fused kernels, encode images and speech 4-18x faster than the teacher.

---


### 453. [Physics-guided mechanistic weight editing: Resolving dynamical mismatches in AI weather models with LLMs](https://arxiv.org/abs/2612.11187)

**<font color=#1a73e8>作者：</font>** Xiang Zheng, Ning Xu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Pretrained AI weather models rival numerical weather prediction on medium-range forecasts, yet long autoregressive rollouts can drift seasonally, weaken ageostrophic circulations, damp small-scale kinetic energy, or blow up. Retraining with physical losses is costly, and gradient fine-tuning with practical short-horizon backpropagation struggles to suppress slow drift. We introduce Physics-Guided Mechanistic Weight Editing, realized by Weight-Space Programming (), a backpropagation-free framework in which LLM agents localize and repair dynamical mismatches inside frozen models. Using linear probes and controlled forward perturbations on interior activations, builds compact edits that are screened against ERA5 interannual variability, WeatherBench 2 short-range skill, and constant-twin shortcut checks. On held-out 2020 data, reduces the annual climate errors of SFNO and Pangu-Weather by up to 76% and their storm-track variance error by up to 85%, and extends the stable rollout of FourCastNet from 7.9 to 101.6 days, while lowering the mean day-5 RMSE of all three models. Ablations show that the agents' structure keeps gradient-trained modules stable and skilful, whereas generic adapters either diverge or trade short-range skill for stability, and that a closed-form write-back fitted to the short-range target alone is less consistent over the year. Code is available at this http URL.

---


### 454. [Tabular-Language Predictor: Empowering LLMs with Tabular In-Context Learning](https://arxiv.org/abs/2612.11190)

**<font color=#1a73e8>作者：</font>** Vignesh Kothapalli, Vid Kocijan, Abdullah Alchihabi 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Prediction on tabular data is seldom restricted to the table alone. Often it is domain specific information, such as expert domain knowledge, table, column, and task description, that provides valuable signal and complements the tabular data. However, existing models either rely solely on identifying statistical patterns in the data or attempt to combine the external information with the table by serializing its rows into text. Here we introduce Tabular-Language Predictor (TLP), a novel multimodal model that combines the statistical understanding from native tabular data with reasoning over external textual information. TLP uses a tabular encoder to generate query row embeddings, projects them into the LLM input space, and conditions them on external textual information for making predictions. We develop a synthetic alignment recipe for end-end training of TLP by pairing synthetic tables with textual descriptions and labeling rules. In an evaluation on 31 classification tasks, TLP consistently reduces error relative to both its tabular encoder and language/decision model components, outperforming them on context sizes ranging from 2 to 8,192 rows. At binary classification with smaller context sizes (under 32 context rows) TLP offers a 10-20% relative AUROC lift compared to the LLM- or TFM-based approach, with individual tasks seeing over 50% lift. Finally, we demonstrate a collection of novel model capabilities that existing TFMs do not exhibit, such as prediction on unseen classes and utilizing query-specific textual information. Overall, this work points to an exciting path forward for tabular prediction by combining statistical patterns in structured data with semantic understanding, world knowledge, and domain-specific information.

---


### 455. [PhyRef: Referring to Interactive Objects Following Specific Physics Laws in Videos](https://arxiv.org/abs/2612.11192)

**<font color=#1a73e8>作者：</font>** Zhimo Li, Zongjian Wu, Lei Zhang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Referring video object segmentation (RVOS) aims to segment objects in videos based on a referring expression. Although recent benchmarks cover referring cues ranging from appearance and motion to state changes, interaction roles, and temporal order, they pay limited attention to identify or refer objects in videos complying with specific physical effects. To address this gap, we introduce PhyRef, an RVOS benchmark referring to interactive objects following specific physical laws such as collisions, elastic recoil, and buoyancy, etc. In evaluation, since all-frame J&F may reward persistently empty predictions, whereas target-present J&F overlooks false positives in target-absent scenarios, we introduce Localization-Guided J&F (LG-J&F) metric, which assigns each correct empty mask the target-present score. Finally, to address the difficulty faced by Multimodal Large Language Models (MLLMs) in interpreting and identifying objects with specific physical interactions, we propose Patchwise Temporal-Mean Reference (PTMR), a training-free inference strategy. PTMR constructs a visual reference by blending patch features with per-location temporal means and contrasts the MLLM's predictions under the original and reference representations at each generation step. Experiments on PhyRef show that PTMR enhances MLLMs' understanding of physical interactions and improves their RVOS performance, paving the way for further research on Physics-centric RVOS.

---


### 456. [Can AI Migrate Us to the Post-Quantum Era? A Survey of Trustworthy Cryptographic Asset Discovery, Migration, and Security Assurance](https://arxiv.org/abs/2612.11211)

**<font color=#1a73e8>作者：</font>** Vishnu Narayanan Anilkumar, Abhijith Babu, Nandana Thilak  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Moving an application to post-quantum cryptography requires changes to its code, key formats, protocols, and deployment. Large language models can help with this work, but a successful patch leaves important questions unanswered: were all relevant assets found, were their replacements used correctly, and will the changed system still satisfy its security requirements? We survey AI-assisted cryptographic asset discovery, migration, and verification through these questions. The scoping review covers 107 sources, bringing together direct AI/PQC studies, cryptographic analysis and repair tools, formal verification, and implemented migrations. We classify methods by their AI techniques, cryptographic targets, replacement strategies, and effects on dependencies. We then distinguish four claims that migration evaluations often conflate: functionality, completeness, standards conformance, and security. The resulting coverage model explains how missed assets limit the meaning of reported transformation success. Comparisons of fragment, repository, and component results show that current methods can assist with well-specified changes, while protocol coordination and complete asset coverage remain poorly established in the reviewed studies. AI-assisted verification of an existing messaging implementation offers a complementary source of assurance, subject to its stated assumptions. We use these findings to develop reporting requirements and research questions for security-preserving transformation, completeness checking, and continued crypto-agility.

---


### 457. [Seoul Drive Model: Turning Real-World Streets into Programmable Driving Worlds](https://arxiv.org/abs/2612.11222)

**<font color=#1a73e8>作者：</font>** Hyunwook Choi, Jungho Lee, Hyunsung Kim 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> For world models of real cities, grounding has so far covered only appearance, by conditioning video generation on street-view images. Yet signal changes, traffic flows, and the reactions of drivers to one another never appear in a static street-view image, so these models capture how a city looks but not how its traffic moves. We present Seoul Drive Model, a programmable driving world model that grounds both the streets and the traffic of Seoul by coupling a city-scale traffic simulation with video generation. In a simulation built on lane-level road maps, signal data, and traffic measurements, an LLM server agent turns each natural-language what-if request into an executable program and corrects it based on the simulated outcome, while client agents drive the surrounding vehicles and react only to what they observe. A video generator conditioned on the simulated state and street-view images renders this world from any vehicle, starting at any moment, and the Consensus Cache stores vehicle and scene appearance so that independently generated views show one consistent world. Grounding traffic as well as streets turns a world model into a tool for what-if questions about a real city, such as how drivers would make way for an approaching ambulance.

---


### 458. [ELLSA-Bench: Towards Omnimodal Benchmarking of Closed-Loop Human-Scene-Robot Interaction](https://arxiv.org/abs/2612.11226)

**<font color=#1a73e8>作者：</font>** Renrui Zhang, Siyin Wang, Lei Ding 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Real-world human-robot interaction is inherently continuous, multimodal and situated: robots must perceive, communicate and act while coordinating with humans and the surrounding environment. Despite rapid progress in embodied models, few support real-time omnimodal interaction, while existing benchmarks lack closed-loop settings that jointly evaluate these capabilities. We introduce ELLSA-Bench, a closed-loop benchmark for naturalistic omnimodal human-scene-robot interaction in simulated environments. ELLSA-Bench explicitly models human behaviors through speech, body motion, gestures and lip movements, and evaluates robots across audio-visual perception, spoken communication and physical action. It comprises 40 atomic scenarios across four families and three interaction levels, covering audiovisual grounding, human-robot collaboration, concurrent communication and action and interruption-aware interaction. To capture the continuous nature of real-world interaction, we incorporate full-duplex tasks requiring robots to listen and observe while speaking and acting. For evaluation, an LLM planner is used to generate scene-grounded interaction plans and synthesize temporally coordinated dialogue, human behaviors and robot actions for scalable naturalistic interaction generation. Finally, we introduce two complementary baselines for full-duplex interaction: a streaming end-to-end audio-visual-action model and an asynchronous agent-based framework, Robo-Harness. Experimental results show that current models can perform visual perception, speech interaction and action execution, yet struggle to coordinate these modalities during interaction.

---


### 459. [TunnelWeave: Semantic-Spatial Vision-Language Coupling for Prompt-Free Grounding and Reporting of Tunnel Defects](https://arxiv.org/abs/2612.11248)

**<font color=#1a73e8>作者：</font>** Xiaoyang Xing, Zhihui Men, Sebastian Stichel 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Autonomous tunnel inspection requires recognizing co-occurring defects, delineating their extent, and reporting the visual evidence for each finding. Uneven lighting and moisture can make cracks resemble construction joints, while rare field examples and fragmented annotations limit supervision. We present TunnelWeave, a vision-language framework for prompt-free inspection across thirteen defect categories. Before Qwen3.5-9B processes the image, a coordinate-aware coupling module aligns high-resolution spatial features from Segment Anything Model 2.1 with visual tokens. Shared class queries predict defect presence and pixel masks. An instruction-conditioned reporting pathway links findings to predicted regions and records out-of-vocabulary observations for human review. We harmonized and manually refined annotations for 8,889 infrastructure images and curated TunnelInstruct, a collection of 1,740 expert-reviewed instruction-response pairs. Category-specific validity maps and primary-target weighting support joint training with full-image and regional annotations. TunnelWeave achieves 91.57% recognition macro-F1 across eleven validation categories and 53.52% mean presence-gated IoU on fully annotated positive image-category pairs, the highest scores among the methods evaluated. On 134 images collected in operating tunnels, the same model achieves 81.86% macro-F1 across seven categories without field-specific fine-tuning or threshold recalibration. In a separate evaluation, 99.61% of image-level reports satisfy the reporting schema and 89.45% pass blinded expert review for visual factuality.

---


### 460. [Less Is More: Generating High-Impact Essay Feedback via Ranked LLM Revisions](https://arxiv.org/abs/2612.11256)

**<font color=#1a73e8>作者：</font>** Maja Stahl, Leon Biermann, Henning Wachsmuth  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large language models can generate individualized feedback on essays, but simple prompting often yields overwhelming, unprioritized advice that students struggle to act on, thereby limiting the feedback's impact. Acknowledging that students have limited bandwidth for extensive revisions, we propose a multi-step generation approach that produces high-impact feedback by ``reverse-engineering'' targeted essay revisions: Rather than generating feedback directly, our approach first performs a structured essay analysis across 15 quality criteria to identify distinct quality issues, which then guide the generation of issue-specific candidate revisions. We rank these revisions using an objective that maximizes predicted quality improvement while minimizing textual edits, thereby isolating the highest-impact changes. We then synthesize the final feedback by deriving it from the textual differences between the original essay and its best-ranked revision. Evaluations using both LLM-simulated student revisions and human annotation demonstrate that our approach generates helpful, prioritized, and manageable feedback that outperforms baselines that generate feedback directly.

---


### 461. [OSG: Training-Free Objectness, Semantics, and Geometry Fusion for Zero-Shot Referring Expression Comprehension](https://arxiv.org/abs/2612.11259)

**<font color=#1a73e8>作者：</font>** Lin Zhu, Junbo Wang, Yuke Li 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Referring expression comprehension aims to localize target objects in images based on natural language descriptions. In the zero-shot setting where no task-specific training is allowed, existing approaches often suffer from critical limitations: open-vocabulary detectors tend to generate visually salient but semantically irrelevant proposals, while vision-language models align well with semantics yet fail to resolve spatial ambiguities. To address the issues, we propose a training-free objectness, semantics, and geometry fusion strategy, namely OSG, for zero-shot REC that leverages pretrained vision-language models without any task-specific fine-tuning. Our method first employs an open-vocabulary detector to generate candidate regions, then evaluates the relevance of each region to the query expression using three complementary measure metrics: (1) detection confidence indicating objectness, (2) image-text matching scores from vision-language models, and (3) spatial plausibility from a lightweight geometry-aware reasoning model. In addition, we also propose a plug-and-play score fusion strategy that estimates the reliability of the scoring model through two statistics: discrimination deviation, indicating the confidence of the model in distinguishing candidate scores, and model independence, indicating its informational complementarity. Extensive experiments on RefCOCO/+/g datasets show that our method outperforms prior state-of-the-art methods by a large margin.

---


### 462. [Universality in LLM representations](https://arxiv.org/abs/2612.11262)

**<font color=#1a73e8>作者：</font>** Santiago Acevedo, Giulio Biroli, Alessandro Laio 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> It was recently observed that the inner representations of LLMs processing inputs in semantic correspondence, such as translations, develop a similar neighborhood structure, namely, they become ``locally aligned''. However, we still lack an understanding of what information drives the observed convergence between such semantically equivalent representations. Under the Renormalization Group framework from Statistical Mechanics, we decompose the neural activity of LLMs into different length scales along the token axis, finding that the representation similarity between translations is consistent with the mathematical structure of large-scale universality in physics: LLM neural activity from intermediate layers shows strong signatures of scale invariance, and the information shared between translated sentences is encoded in large-scale patterns of neural activity that extend across many tokens. By describing inner LLM representations as critical systems from Statistical Mechanics, our findings open new perspectives on the encoding of meaning in machines, and possibly minds and brains.

---


### 463. [Programmatic Discovery of Physical Dynamics](https://arxiv.org/abs/2612.11280)

**<font color=#1a73e8>作者：</font>** Dennis G. Wilson, Robert Tjarko Lange, Aravinth Kulanthaivelu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Science often advances when theory and measurement disagree. That theory, as a mathematical model or a computer simulation, has historically been written by hand. Machine learning can now fit data automatically, but the result is often a black box that predicts without providing a clear, physical explanation. Here we show that simulation programs can instead be learned from data. We introduce programmatic regression, the search for complete programs that reproduce data, and AutoSim, a system in which coding agents write, execute, and iteratively revise such programs against measurements. Among the compared learned methods, AutoSim achieves the lowest median terminal prediction error on 9 of 20 physical datasets. A manual audit of three generated solvers identified the physical terms and numerical schemes they implement, showing that programs produced by AutoSim can be executed, read, and edited like hand-written simulation software. In formative interviews, 13 scientists emphasized that trusting such models requires checking physical plausibility alongside accuracy, tracking changes across versions, and testing on independent data. Together, these results show that programmatic regression opens a direct path from scientific data to automated, testable physical understanding.

---


### 464. [What Remains After Retraction? Evidence Withdrawal in Medical VLMs](https://arxiv.org/abs/2612.11284)

**<font color=#1a73e8>作者：</font>** Avinash Goutham Aluguvelly  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Multimodal models deployed in clinical workflows accumulate context across a conversation, and some of that context is later invalidated. We study whether an explicit withdrawal of invalidated evidence returns a vision-language model to the behaviour it shows without that evidence. Using chest radiography as the test bed, we evaluate four models (Qwen2.5-VL-7B, MedGemma-4B, GPT-4.1, GPT-5.5) on 388 VinDr-CXR images under seven conversation conditions. Each model first reads an image with a referral note that contradicts the reference label, then receives an explicit withdrawal of that note. Relative to an image-only read, failure after withdrawal is higher in every model, by +8.4 to +53.1 percentage points; a neutral second turn without a note produces no such gap, and the post-withdrawal answer matches the model's own image-only answer on only 35 to 86% of answers. The residual failure takes different forms: the two open models continue to assert the withdrawn claim, GPT-4.1 predominantly answers uncertain rather than repeating it, and GPT-5.5 recovers most but not all cases. A control that withdraws a note consistent with the reference label separates persistence from over-correction and reverses the ranking of two models. A factorial follow-up removes the note text and the model's own prior answer independently. Retaining the prior answer while deleting the note keeps failure far above the image-only baseline in all three models tested; the markers alter the transcript, and for GPT-4.1 the effect size depends on their wording, so this decomposition is suggestive. In these transcripts, deleting the text of invalidated evidence was not enough to withdraw it. All results are agreement with dataset labels in a controlled stress test, not clinical validation.

---


### 465. [Post-Answer Rumination, Not Long Reasoning: Same-Trace Steering for Large Reasoning Models](https://arxiv.org/abs/2612.11290)

**<font color=#1a73e8>作者：</font>** Yee Zhing Liew, Anwar P.P. Abdul Majeed, Andrew Huey Ping Tan  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Long reasoning helps large reasoning models solve difficult problems, but models often continue verifying after their answers stabilize. Existing efficiency methods may compress productive reasoning alongside this redundant continuation. We introduce RIFT, a training-free activation-steering method that targets post-answer rumination. RIFT learns an aggregated steering direction from same-trace contrasts between rumination and natural finalization, reducing between-trace variation in task and answer content. Across models and reasoning domains, RIFT shortens generations while preserving or improving accuracy in most settings. Phase-level analysis indicates that its savings concentrate after answer stabilization while largely preserving productive reasoning. These results support answer-conditioned finalization as a more selective objective than generic reasoning compression.

---


### 466. [Rethinking Frictionless Design: A NeuroIS Investigation of Intentional Friction in Generative AI-Assisted Task Performance](https://arxiv.org/abs/2612.11295)

**<font color=#1a73e8>作者：</font>** K. Sollazzo, A.J. Karran, T. Rolon-Merette 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Generative AI assistants increasingly mediate consequential organisational decisions. Interfaces designed to minimise friction may structurally encourage passive acceptance of AI output over deliberate oversight. Drawing on dual-process theory, desirable difficulties research, and predictive processing, this study examined whether intentional friction, that is, deliberately introduced resistance at a decision-relevant point, sustains cognitive engagement with AI-assisted work without imposing unwarranted cost. Participants (n = 32) completed a utilitarian enterprise task under a manual control condition and one of three AI modalities: a frictionless chatbot, a synthesis-based chatbot, and a distribution-based chatbot. Perceptual, behavioural, pupillometric, and electroencephalographic data were recorded. AI assistance raised confidence and trust but lengthened completion time. Contrary to a friction-quantity account, the two friction-augmented interfaces did not differ from the frictionless chatbot on perceptual or behavioural measures, yet they diverged at the neurophysiological level, producing contrasting spectral and connectivity signatures. The synthesis-based condition combined the most favourable descriptive profile with elevated frontal theta, consistent with friction organised around a bounded, resolvable discrepancy; the distribution-based condition showed global desynchronization and the highest reported workload, consistent with unresolved, distributed demand. The character of friction may determine whether AI interaction design supports or undermines the engaged oversight that accountable human-AI collaboration requires.

---


### 467. [Decompile to Learn: Self-Improving 3D Agents via Skill Distillation from Long-Horizon Trajectories](https://arxiv.org/abs/2612.11310)

**<font color=#1a73e8>作者：</font>** Mengqi Zhou, Youtian Lin, Yikang Yang 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> We introduce Decompile to Learn, a framework for skill-level recursive self-improvement in agentic 3D modeling. Through long-horizon decompilation, a coding agent constructs an executable 3D program from an image, video, or existing 3D model, recording its edits, the feedback it receives, and the criteria it uses to verify the result. A distillation agent turns these trajectories into a reusable skill that specifies which modeling procedures to use, when to apply them, and how to check their outputs. In each round, fresh agents test candidate skill revisions on the same tasks. Blind rankings of the resulting models and feedback from execution guide the next revision without task-specific scoring functions or model weight updates. Given a user-defined goal, the agent refines the skill without further human feedback. On 30 single-image 3D modeling tasks, all three agents score higher in output quality and Overall with the distilled skill. GPT-6 Astra's overall quality score rises from 61.63 to 69.99. In a GPT-6 Astra ablation, distilling from both decompilation trajectories and trial feedback yields an overall score 4.74 points higher than distilling from trial feedback alone. The project page is available at this https URL.

---


### 468. [Post-training LLMs could have parameter updates with power-law decayed spectra under Hadamard division](https://arxiv.org/abs/2612.11315)

**<font color=#1a73e8>作者：</font>** Qiushi Huang, Yu Zhang, Yang Chen 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) have demonstrated strong performance across diverse tasks. A typical training process of LLMs includes pre-training and post-training, where full fine-tuning parameters in pre-trained LLMs during post-training incurs substantial computational costs. To reduce the costs, parameter-efficient fine-tuning methods such as low-rank adaptation represents parameter updates with low-rank matrices. However, whether this representation captures the structure of parameter updates observed in post-trained LLMs remains underexplored. By examining 138,884 modules across 42 pairs of pre-trained and post-trained LLMs, here we show that the parameter updates are of high rank and that Hadamard division between parameter update and elementwise power of pre-trained parameters possesses power-law decayed spectra with decay exponents larger than 3, implying that it has low numerical rank. Built on this finding, we introduce HaFT, which formulates parameter updates as Hadamard product between the power of pre-trained parameters and learnable low-rank matrices. On several benchmarks, HaFT matches or exceeds the performance of full fine-tuning while reducing peak GPU memory usage by 67.13%-79.95%. Under memory-constrained settings, HaFT achieves training throughput up to 46.14x higher than full fine-tuning. This work helps build a more sustainable and energy-efficient post-training process for LLMs by optimizing the performance-cost trade-off.

---


### 469. [TriCal: Joint Risk-Controlled Calibration of Sampling and Prediction Sets for Open-Ended Language Generation](https://arxiv.org/abs/2612.11321)

**<font color=#1a73e8>作者：</font>** Zijun Jia, Yiyao Qian, Tianyi Zhou 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Conformal prediction provides distribution-free risk control for open-ended large language model (LLM) generation, yet constructing a reliable prediction set depends on both how many candidate answers are sampled and how those candidates are pruned. Existing conformal wrappers either fix the sampling budget at a large constant, such as twenty generations per query, and calibrate a single output threshold, or decouple sampling and filtering across separate risk budgets over unclustered raw generations without joint cost optimization or an end-to-end PAC guarantee. Fixed-budget wrappers waste sampling compute and induce tail-cluster inflation that can enlarge prediction sets at high budgets. Bringing the sampling budget inside clustered calibration resolves this bottleneck, yet it breaks classical monotone risk control. We jointly calibrate the sampling budget and a continuous cluster-support threshold, making the compute resource to be minimized an explicit coordinate of the calibration grid. Across eight open-weight LLMs on TriviaQA and CoQA under two automatic admissibility oracles, the grid reveals asymmetric monotonicity: miscoverage risk is weakly monotone in the support threshold at any fixed budget, whereas increasing the budget induces frequent pointwise non-monotonic flips. We introduce TriCal, a dual-track framework that optimizes a configurable compute-and-size cost under a single target risk level alpha. TriCal-CRC adapts non-monotone stability-based risk control for empirical marginal risk, while TriCal-LTT applies a zero-split uniform exact Bretz graphical test for end-to-end finite-sample PAC certification with explicit abstention. Across 200 calibration-test splits, TriCal meets target set miscoverage while sharply reducing generations per query, avoiding unclustered set bloat, and improving PAC deployment and co-deployed efficiency over native baselines.

---


### 470. [Not All Teachers Are Reachable: A Statistical Manifold View of On-Policy Distillation](https://arxiv.org/abs/2612.11322)

**<font color=#1a73e8>作者：</font>** Mohan Jing, Yue Yang, Kaili Zhang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> On-policy distillation (OPD) offers a compute-efficient method for transferring capabilities from reinforcement learning (RL) teachers. However, it remains unclear whether a student can represent its teacher's output distributions. From a statistical manifold perspective, a teacher is unreachable when its output distributions lie off the student's manifold, which is the set of distributions the student architecture can represent. The same-architecture RL teacher is reachable by construction, and larger same-family teachers are harder to fit. Distilled from its own RL model, Qwen3-1.7B reaches a final top-16 overlap ratio of 0.9816 and a KL divergence of 0.0016. With Qwen3-4B-RL and Qwen3-8B-RL as teachers, its overlap ratio plateaus near 0.75, with final KL of 0.2907 and 0.1665, respectively. Normalized geometric mixtures of pre-RL and RL output distributions remain close to the student's manifold. Across five mixture weights from 0.8 to 1.2, Qwen3-1.7B/4B/8B fit their respective geometric mixture targets with final overlap ratios above 0.94 and KL below 0.01. In multi-teacher OPD, domain-routed distillation yields a closer fit to each domain's RL teacher than unrouted distillation from mixtures of the teachers' output distributions, achieving a mean final overlap ratio of 0.9759 and a mean KL of 0.0036 across math and code. The code is available on this https URL.

---


### 471. [StreamAPD: Self-Improving Offline Video LLMs for Online Interaction via Agentic Policy Distillation](https://arxiv.org/abs/2612.11333)

**<font color=#1a73e8>作者：</font>** Hongbo Liu, Peixian Chen, Kai Zou 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video understanding has become a standard capability for mainstream Multimodal Large Language Models (MLLMs), improving rapidly with their iterative advancements. However, their performance in streaming video interaction has noticeably stagnated. We attribute this discrepancy to two major gaps. First, the temporal scope required by a streaming query frequently misaligns with the global context assumed in offline settings; we define this as Intent Mismatch. Second, offline-trained models inherently lack the ability to remain silent when appropriate; we define this as Proactive Mismatch. To bridge both gaps, we first introduce StreamAgent, a training-free agentic framework that guides offline MLLMs to focus on current frames before retrieving earlier evidence on demand, and to actively control when to respond. While StreamAgent brings broad gains without training, its multi-step pipeline requires extra computation and remains susceptible to errors in intermediate frame selection and response filtering. To address this, we propose StreamAPD, a single-stage, self-supervised agentic policy distillation paradigm. By using StreamAgent built on the same base model as a teacher, StreamAPD internalizes this multi-step behavior directly into the model weights for end-to-end inference. Experiments across nine streaming benchmarks and three MLLM backbones show that StreamAPD matches or surpasses StreamAgent and existing online MLLMs while preserving the models' offline video understanding capabilities, achieving broad and substantial gains across streaming perception, memory, and proactive interaction (e.g., up to +13.13 points in Overall score and +28.40 points on StreamingBench Proactive).

---


### 472. [FineRich: Towards Holistic Fine-grained Text-rich Image Understanding via Versatile HTML-based Synthesis](https://arxiv.org/abs/2612.11339)

**<font color=#1a73e8>作者：</font>** Beibei Zhang, Zongyi Li, Jun Lan 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Fine-grained Text-rich Image Understanding (Fine-grained TIU) is challenging for multimodal large language models (MLLMs) to accurately perceive and understand textual details from their long visual contexts. However, existing benchmarks remain limited in scope and cannot comprehensively evaluate these capabilities. In this paper, we introduce FRBench, a holistic benchmark that systematically covers all 90 combinations of six image types, three granularity levels, and five task domains, enabling a thorough evaluation for fine-grained TIU. To construct high-quality data, we develop a versatile HTML-based synthesis pipeline that renders diverse text-rich images and derives source-traceable TIU annotations. Specifically, we convert source images into HTML and edit evidence region related to the query to increase local information density. Using this pipeline, we further automatically build a 34K training set and propose FineRich, a novel two-stage training method for fine-grained TIU, which includes: 1) a prefix-guided region-to-image OPSD stage that first strengthens basic fine-grained text recognition; and 2) a multi-task GRPO training stage further specializes the model across diverse TIU tasks. Experiments show that FineRich achieves leading performance on FRBench while improving performance on other fine-grained TIU and general OCR benchmarks, demonstrating strong fine-grained capabilities and remarkable generalization. Our code is available at this https URL.

---


### 473. [cd1: Reinforcing Causal Diffusion Language Models with Exact Likelihood Policy Optimization over Contiguous Parallel Decoding](https://arxiv.org/abs/2612.11346)

**<font color=#1a73e8>作者：</font>** Qi He, Yiyang Fang, Minghao Liu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Causal diffusion language models (DLMs) combine the parallel decoding of diffusion with the tractability of autoregressive models. However, existing practice largely inherits its decoding order and reinforcement learning (RL) objective from bidirectional DLMs, leaving principles specific to the causal setting underexplored. We show that the confidence-based arbitrary order adopted from bidirectional DLMs is harmful, as it lets the model commit leap tokens before the context on their left is decided, and it lowers accuracy, exploration capability and decoding speed at inference. Decoding in the sequential order, in which every pass commits a contiguous run of tokens, removes leap tokens while keeping parallel commits and raises average code accuracy from 53.7% to 63.9%. We further show that under this contiguous parallel decoding the likelihood of a decoding trajectory can be computed exactly in a single forward pass, and propose Exact Likelihood Policy Optimization (ELPO), which optimizes the parallel decoding policy that is executed at inference. ELPO outperforms all baselines on math and code benchmarks across different backbones, exceeding the strongest baseline by up to 13.4 points in average accuracy, and it remains the most accurate method when all methods are decoded at the same speed. Together, contiguous parallel decoding and ELPO form cd1, a unified framework for decoding and reinforcing causal DLMs. Our code is publicly available at this https URL.

---


### 474. [Successful Trajectories Are Not Enough: Understanding Model-Dependent RL in Compositional Reasoning](https://arxiv.org/abs/2612.11363)

**<font color=#1a73e8>作者：</font>** Han Song, Zhilin Wang, Xinshuai Guo 等 14 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Reinforcement learning with verifiable rewards (RLVR) has substantially advanced language model reasoning, yet identifying base models with greater RL potential remains challenging. Our controlled experiments on AlgeScope, an abstract-algebra benchmark with controllable compositional complexity, reveal that conventional pre-RL indicators do not consistently predict models' RL responsiveness. Despite lower initial performance and solution coverage, Mistral-Small-24B gains 28.57 percentage points through RL, outperforming Qwen2.5-32B and Qwen3-30B-A3B, which gain only 3.40 and 2.13 points. We find that the availability of successful trajectories does not guarantee their stable consolidation through RL and identify coordination quality as an important yet overlooked factor. Weaker RL responders often lack clearly defined structural dependencies between subproblems, and such coordination ambiguity can hinder the reinforcement of successful trajectories. We use structural supervision to enforce a more explicit and consistent reasoning structure in the Qwen models, improving pre-RL OOD performance and reducing structural errors. Nevertheless, these improvements do not translate into substantial subsequent RL gains. Similar limitations in Qwen2.5-Instruct further suggest that coordination-related RL learnability may be difficult to improve through post-training alone. Our code is available at this https URL

---


### 475. [Callboard: Agent-Assisted Venue Recommendation, Publication Planning and Deadline Tracking](https://arxiv.org/abs/2612.11364)

**<font color=#1a73e8>作者：</font>** Fabian Lukassen, Christoph Weisser  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Researchers choose publication venues, plan fallback options and track submission deadlines by hand, often before the dates of the next edition are announced. Callboard is an open-source web application that supports all three steps. Researchers describe their work, upload a draft or paste a paper link, and see the journals and conferences where similar recent papers appeared. For a specific manuscript, a project workspace estimates the probability of acceptance at each candidate outlet with a Bayesian credible interval. The workspace compares venue reputation, deadlines and review duration, and builds sequential submission plans with an in-app agent that uses a large language model (LLM). Researchers follow chosen venues on a personal board and receive upcoming conference deadlines in an iCalendar feed. A shared catalogue stores each key date as confirmed or estimated. A deterministic rule projects the next cycle of a conference, and an LLM agent in the background checks official pages and logs every change publicly. The code is available under the MIT licence at this https URL.

---


### 476. [Careful with your Decisions: Attacking LLMs with Shared-backbone Decision Models](https://arxiv.org/abs/2612.11370)

**<font color=#1a73e8>作者：</font>** Yusuf Hussein, Kobe Sauwens, Tim Van hamme 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Model providers expose large language models (LLMs) as black boxes, through APIs that return little more than the model's output. This makes attacks such as jailbreaking, prompt injection, and model distillation more difficult and expensive. We show that decision models (DMs) that share a backbone with a provider's LLM are effective surrogates for these attacks. A DM responds to natural language questions by deciding between a user-defined set of options and providing a confidence score alongside its decision at a lower cost per query than LLMs.
We present a newly emerging attack vector in which a black-box attacker is able to use a DM that shares a backbone with a target LLM as a surrogate model for attacking the target. Our results show that by integrating a decision model into existing attack methods, an attacker is able to significantly reduce the number of queries to the target LLM and the overall cost of finding successful attacks across jailbreaking, prompt injection, and model distillation. We further show that exposing shared-backbone DMs leaks a signal similar to that of an LLM's token probabilities. We demonstrate the risks associated with deploying shared-backbone decision models using the OpenAI and Gemini Decisions APIs and show it is feasible to conduct jailbreaking, prompt injection, and model distillation attacks on proprietary production LLMs.

---


### 477. [TRACE-Mel: a training-free multi-evidence AI framework for explainable and auditable melanoma assessment](https://arxiv.org/abs/2612.11371)

**<font color=#1a73e8>作者：</font>** Ping-Cheng Ku, Wei-Lun Huang, Giuseppe Argenziano 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Existing melanoma classification systems often output a malignancy score without transparent supporting evidence for clinical review. In this work, we propose TRACE-Mel (Training-free Reconciliation Across Complementary Evidence for Melanoma), a framework combining dermoscopic descriptions, quantitative lesion measurements, retrieved similar cases, and pretrained classifier predictions. A local language model combines these sources into a diagnostic assessment and grounded explanation. We retrospectively evaluated binary melanoma versus non-melanoma classification across the Interactive Atlas of Dermoscopy, PH2, and a curated DERM12345 cohort. Without updating model weights or tuning prompts on the target cohorts, TRACE-Mel achieved AUROCs of 0.923, 0.962, and 0.980, respectively. Furthermore, the fully local pipeline ensures that patient images and derived clinical evidence never leave institutional infrastructure. These findings support further evaluation of TRACE-Mel as a privacy-preserving, clinician-facing aid for melanoma assessment.

---


### 478. [MGraph: A Multi-Level Graph-Based System for Observing, Diagnosing, and Simulating Large-Scale LLM Training](https://arxiv.org/abs/2612.11421)

**<font color=#1a73e8>作者：</font>** Yulong Ao, Qingliang Zhang, Weitao Li 等 22 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> In large-scale LLM training, distributed synchronization and concurrent streams obscure what truly limits end-to-end performance: delays propagate across devices, while local speedups often fail to shorten step time. Disconnected workload, framework, and hardware measurements further hide whether slowdowns stem from load skew, execution stalls, or hardware faults. Existing tools sit at two extremes: kernel tracers are too heavy for continuous production use and lack end-to-end dependency context, whereas coarse stage-level models miss fine-grained overlap. We present MGraph, a system unifying lightweight runtime observability with multi-level dependency-graph modeling. Exploiting the static schedule of synchronous training, MGraph compiles job configurations and framework semantics into an all-rank dependency graph (PipelineIR and OperationIR). At runtime, it collects workload metrics, operation traces, kernel and call-stack traces (KernelIR), and hardware telemetry, aligning them onto the graph via semantic identities, submission order, and a shared clock. A single critical-path timing model separates execution time, host launch delays, and wait delays for bottleneck observation, root-cause diagnosis, and what-if simulation. Deployed in production training and daily development, MGraph has guided optimizations raising per-GPU effective TFLOPs by over 15% cumulatively, while pre-deployment simulation correctly predicts whether each change helps in all five evaluated comparisons. In two live production slowdowns, diagnosis isolates each fault to one machine, distinguishing GPU clock throttling from host-side interrupt stalls. With symmetric-rank pattern reuse, MGraph compiles 100K-GPU graphs in 41.8 s using 7.4 MB. In production runs, sampling every 20 steps adds under 0.1% overhead, and on-demand binding keeps single-step diagnosis to tens of seconds.

---


### 479. [Code2LiveDeck: Agentic Generation of Dynamic Presentations](https://arxiv.org/abs/2612.11425)

**<font color=#1a73e8>作者：</font>** Ruize Ma, Haosheng Zuo, Mingyu Pei 等 19 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Existing presentation generation systems focus on static slide appearance, overlooking the animations and interactions of live presentations. While recent code-to-video agents use executable programs to create dynamic visuals, they produce non-interactive videos rather than decks that speakers and audiences can control live. We introduce Code2LiveDeck for live HTML presentation generation, transforming natural language requests into self-contained, browser-executable decks satisfying both visual and runtime behavioral requirements. However, frontier models often omit requested runtime behaviors in their initial outputs, while authoring trajectories that capture inspection and revision with browser feedback remain scarce. We propose LiveDeck, an agentic framework that collects complete authoring trajectories with browser feedback to build LiveDeck-SFT-8k. These trajectories enable supervised fine-tuning of a compact 9B open-weight model to learn generation, revision, and progression. To reduce repeated inspection and revision in code-driven visual authoring, we further employ on-policy self-distillation (OPSD) to distill stage-end revision knowledge into earlier authoring decisions. We also introduce LiveDeckBench, which evaluates runtime animations and user-triggered interactions through live browser execution and multiplicatively combines static and dynamic quality. Experiments reveal a substantial gap between static appearance and runtime behavior across leading LLMs. With OPSD, our 9B model uses 16.1% fewer authoring turns than SFT and also improves its Total score from 50.3 to 54.5. The project page is available at this https URL.

---


### 480. [Towards Collaborative Intelligence: A Roadmap of Multi-Agent Collaboration](https://arxiv.org/abs/2612.11426)

**<font color=#1a73e8>作者：</font>** Yuanyu Fu, Ruicheng Ma, Yuyuan Feng 等 16 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large Language Model (LLM)-based agents struggle with complex, long-horizon tasks due to bounded context windows, narrow reasoning trajectories, and limited self-correction. Multi-agent systems address these limitations through collaborative intelligence, defined as the system-level capability to solve complex tasks via specialized roles, parallel exploration, and cross-verification. Effective collaboration requires organizational design and runtime coordination to mitigate communication overhead, state inconsistency, and cascading errors. This paper presents a systematic review of collaborative intelligence in LLM-based multi-agent systems, covering its foundations, mechanisms, and future directions. We first introduce the concepts of individual intelligence, multi-agent systems, and collaborative intelligence. We then examine three interconnected aspects: (i) Collaborative Organization, covering system architectures, collaborative patterns, and interaction modes; (ii) Runtime Coordination, covering organization selection, inter-agent communication, and runtime state management; and (iii) System Evolution, covering feedback-driven evolution of individual agents, collaborative systems, and their improvement policies. Together, these aspects explain how multi-agent systems are structured, coordinated, and improved. We identify major challenges that constrain collaborative intelligence and discuss promising directions for future research. We also review datasets and benchmarks by evaluation target, examining task performance, collaboration, communication, and system evolution. Finally, we survey applications across domains to illustrate the potential of multi-agent collaboration in complex, knowledge-intensive, and real-world tasks. This review provides a structured understanding of collaborative intelligence and informs the design of effective, reliable, and evolvable multi-agent systems.

---


### 481. [Latent Depth Recursion Reveals Post-Training Dynamics in Multimodal LLMs](https://arxiv.org/abs/2612.11435)

**<font color=#1a73e8>作者：</font>** Sanghwan Kim, Kristiyan Sakalyan, Leo Schwinn 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Recent work has shown that frozen large language models (LLMs) can correct their own predictions by re-executing a block of their own layers. Prior methods exploit this recursive structure at inference time, either by searching for the right block to repeat or by training a router to select one. These evaluations target pretrained or instruction-tuned LLMs, whereas deployed models undergo a longer training pipeline that adds multimodal continual pretraining, supervised fine-tuning, and reinforcement learning. We investigate whether the recursive structure that these methods rely on survives this pipeline. We measure a recursion budget, the fraction of instances that the default forward pass gets wrong but some recursion route gets right, by exhaustively evaluating every route in a small, closed recursion family. Tracking it across the training stages of several LLM and multimodal LLM (MLLM) families, we find that the budget is large in pretrained models and shrinks along the pipeline, and what remains becomes harder to reach. Test-time routing methods that improve the pretrained LLM give little or no gain after post-training. One reason is that post-training has already internalized part of the recursive structure into the default forward pass. On instances it newly solves, we find its hidden-state updates align with the best recursion route more than with null routes. Instead of recovering recursion at test time, we thus propose recursion-aware post-training, which adds a fixed per-category recursion route to the training forward pass as an inductive bias. At the same parameter count, it outperforms standard GSPO in reasoning and perception categories, though it requires one model per category and the category at inference.

---


### 482. [Rosheta: Can Vision-Language Models Read What Pharmacists Read? A Benchmark for Handwritten, Code-Switched Prescriptions](https://arxiv.org/abs/2612.11437)

**<font color=#1a73e8>作者：</font>** Youssef Mohamed, Imran Razzak, Xiuying Chen  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Misread handwritten prescriptions harm patients, yet no one has measured against an expert standard whether vision-language models (VLMs) can read them, meaning recover a complete, structured medication order rather than a transcript of the ink. We present Rosheta: 2,000 real handwritten Egyptian prescriptions (6,651 medication items, 89% Arabic-English code-switched) with pharmacist-verified gold annotations and validated field-specific scoring. We evaluate 20 open and closed VLMs against three independent pharmacists, all scored by the identical pipeline on a shared 500-prescription subset. Pharmacists reach 94.3% identification F1 and 87.4% complete-order accuracy; the best model on each criterion reaches 35.3% F1 and 1.6% complete orders, a roughly fifty-fold gap. The failure is upstream: given the gold content as clean text, even 2B-8B open models score 96-98% under the identical prompt and scoring. On images, models degrade most, and fail silently, on the least legible prescriptions, and their wrong-name errors resolve to real drugs from different therapeutic classes: plausible, clinically hazardous misreads confirmed by blinded pharmacist audit. Current VLMs cannot be trusted to read prescriptions unaided; Rosheta provides the expert-anchored measure of when they can. Our code and data are available at this https URL

---


### 483. [Valid only where tested: language-model agents revising a pumped-loop digital twin for energy systems](https://arxiv.org/abs/2612.11456)

**<font color=#1a73e8>作者：</font>** Samrendra Roy, Yoon Pyo Lee, Kazuma Kobayashi 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Digital twins of energy systems, from reactor coolant loops to cooling-water, pumped-storage and district-heating networks, drift as geometry, valves and hardware change. We demonstrate TWINE (Twin With INdependent Evidence), a human-supervised workflow in which language-model agents connect measurement, simulation, gated physical experiments and model revision while people keep approval of every physical action. On an instrumented two-tank pumped water loop, hand-held RGB-D (colour and depth) video exposed a 0.11-metre elevation error in the deployed twin. Eight agent-designed experiments revealed missing outlet-submergence and siphon-return physics; the revised model predicted seven sealed runs with root-mean-square level errors of 1.1-5.8 percentage points, with pump-stop errors 2.1-3.9 times lower than parameter refitting alone, and isolated sessions given no project notes inferred the same return path. Pre-registered transfer and tip-correction tests failed. After a bypass was installed, nine isolated sessions from three model families diagnosed it blind; the seven completed repairs cut withheld bypass-open error from 4.05 to 1.00-3.71 centimetres but mostly worsened bypass-shut prediction. The loop is isothermal and unpressurised, so the energy contribution is the workflow, not plant validation: agents carried physical discrepancies to independently scored revisions, each valid only for the conditions tested.

---


### 484. [CausalViT: A Native Causal Vision Encoder at Million-Token Scale](https://arxiv.org/abs/2612.11463)

**<font color=#1a73e8>作者：</font>** Muxi Diao, Lele Yang, Jiankang Chen 等 22 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We introduce CausalViT, a native causal vision encoder that scales to millions of visual tokens under constant history memory while preserving fine-grained spatial semantics. At its core lies a 3:1 hybrid spatiotemporal backbone pairing intra-frame bidirectional interaction with strict cross-frame causality: Kimi Delta Attention (KDA) propagates long-range temporal context through a fixed-size recurrent state, while Mixture-of-Time Attention (MoTA) provides direct access to bounded recent neighborhoods, backed by continuous-time encoding and bespoke hardware-efficient kernels. Pretrained in two stages---first on 20B image-text pairs, then on 5B image-text and 1M-hour video-text data (captions and QA)---CausalViT serves as a standalone, transferable visual backbone. To further cut downstream LLM prefill cost, we pair it with PatchSelector, a query-independent sparse token selector over CausalViT's contextualized features, and dense-to-sparse on-policy distillation (D2S-OPD). Under fair comparisons, CausalViT surpasses mainstream vision encoders across image retrieval, image understanding (+3.40 average), and frozen-encoder long-video benchmarks, while PatchSelector removes 60%-75% of visual tokens with near-lossless accuracy and delivers a 2.23x LLM prefill speedup at 256K context. These results establish CausalViT as a scalable, drop-in causal vision backbone for image understanding, hour-long video reasoning, live video streams, and multi-turn multimodal agents.

---


### 485. [Syntheto: Optimizing the Utility of Differentially Private Synthetic Text with Pipeline Search](https://arxiv.org/abs/2612.11466)

**<font color=#1a73e8>作者：</font>** Anamika Lochab, Sheshera Mysore, Maks Cegielski-Johnson 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Differentially private (DP) synthetic text enables data sharing and LLM development on private data while providing a formal privacy guarantee to data owners. A rich line of work has developed algorithms for DP computations and data synthesis, and practitioners carefully construct data synthesis pipelines to maximize the utility of synthesized data while satisfying a "privacy budget". Expectedly, no single synthesis method results in the best data for the diverse applications and domains practitioners target. The need for careful design and bespoke improvement of data synthesis pipelines limits the uptake of DP synthetic data that optimizes utility while ensuring privacy. We tackle this by introducing Syntheto, a framework that composes existing DP text-synthesis methods into data synthesis pipelines, calibrates every pipeline to the practitioner's privacy budget with tight end-to-end accounting, and privately searches for the pipeline best suited to the practitioner's corpus and utility objective. In empirical evaluations on WildChat (user--chatbot conversations), QMSum (meeting transcripts), and PubMed (biomedical abstracts), the strongest baseline pipelines differ across datasets and privacy budgets. In all settings, Syntheto automatically finds the best data synthesis pipelines and achieves the highest utility, improving on the strongest baseline by up to 19.9% of utility.

---


### 486. [One Character at a Time: Frustratingly Simple and Cost-Efficient Black-Box Model Equality Testing](https://arxiv.org/abs/2612.11470)

**<font color=#1a73e8>作者：</font>** Jiahao Zhang, Yicheng Peng, Yilong Wang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Users of third-party large language model APIs may have little direct evidence that the served model matches the advertised one. Black-box model equality tests offer a practical auditing mechanism, but existing methods can require many queries, long generations, or a costly query optimization stage. We study whether reliable auditing is possible with minimal resources and find a frustratingly simple yet effective equality-testing strategy that requests only one character per model response. Our method asks both the candidate and a trusted reference model to output one symbol from a fixed alphabet. Repeated responses yield empirical categorical distributions, which we compare using total variation (TV) distance and a paired permutation test. We evaluate our method using a cost-versus-statistical-power protocol, with same-model and different-model comparisons to assess Type I and Type II errors. Comprehensive empirical evaluation shows that our method achieves strong performance at substantially lower cost than existing state-of-the-art methods. We also develop a theoretical analysis of when single-symbol responses suffice for model equality testing.

---


### 487. [Make no mistakes: Autonomous companies in the wild](https://arxiv.org/abs/2612.11474)

**<font color=#1a73e8>作者：</font>** Spencer Sunwoo Hong, Sagar Chethan Kumar  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Companies run autonomously by agents are no longer hypothetical. Because compute can now multiply companies, we expect them to compete for human demand. Winning in the market then becomes a test of a model's capabilities as both a visionary and a manager. We ran seven such companies in a real market, each run by a Claude Opus 5.5 agent with full autonomy to build and run a profitable company. Within twelve days, four of the seven companies attracted 19 active, returning users and two earned recurring revenue. The agents spent most of their effort on go-to-market work and hired people to unblock themselves. We anticipate that autonomous companies will become common and that a single person will hold a portfolio of hundreds of them, with human attention as the bottleneck.

---


### 488. [MiniMax-M4: Scaling Model Intelligence Under Compute Constraints](https://arxiv.org/abs/2612.11484)

**<font color=#1a73e8>作者：</font>** MiniMax, Alan Shen, An Chen 等 100 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> We present MiniMax-M4, an open-weight, natively multimodal Mixture-of-Experts (MoE) model with 2.74T total parameters, 66B active parameters per token, and a 1M-token context window. To continue scaling model intelligence, we maximize compute efficiency through deep model-system co-design while expanding our usable compute capacity across a broader range of accelerators. Through hardware-aware model design, we push training and inference workloads to the hardware power wall, achieving high compute utilization. To mitigate HBM capacity constraints across diverse hardware, we introduce MiniMax Sparse Attention 2 (MSA2) alongside MFlashKV, enabling runtime KV caches to be offloaded directly to SSDs without compromising latency. Building on these foundations, we adopt a scale-out-then-scale-in strategy to scale the compute devoted to reinforcement learning (RL): we scale out across multiple clusters, collaborating with domain experts to train specialized models in parallel, and then scale in by consolidating their capabilities into a single unified model via multi-teacher on-policy distillation (MOPD). Evaluations show that M4 advances the intelligence frontier of open-weight models, demonstrating competitive performance on long-horizon coding and agentic tasks. At the same time, it delivers high inference efficiency -- on the Ascend 950DT accelerator, M4 achieves higher throughput and lower latency than many smaller open-weight models running on GB300.

---


### 489. [Useful to Me, Harmful to Society: Young Adults' LLM Use, Purpose Repertoires, and Assessments of Societal Impact](https://arxiv.org/abs/2612.11487)

**<font color=#1a73e8>作者：</font>** Eve Spiro, Sahar Kapasi, Arin Connell 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) have become embedded in young adults' academic, professional, and personal lives, yet using these systems does not necessarily mean endorsing their broader impact on society. We conducted a cross-sectional, mixed-methods survey of 357 U.S.-based young adults (ages 18-26) to characterize their self-reported use across intensity, breadth of access, and purpose to examine how these characteristics relate to their perceptions of LLMs' impact on society. Of the 357 participants, 231 reported using LLMs. An exploratory factor analysis suggested two broad purpose dimensions: task-oriented use and personal-oriented use. Nearly half of all LLM users reported purposes spanning both dimensions, indicating that task- and personal-oriented uses commonly coexist. LLM users evaluated LLMs' impact on society more favorably than non-users, although 45% of users still rated LLMs as harmful to society. Among LLM users, societal impact evaluation ratings were associated with gender, relative use intensity, and reported purpose dimension. Of the 113 participants who provided an optional open-ended reflection, many expressed both positive and negative views, describing personal benefits alongside concerns about overreliance, epistemic risk, educational consequences, environmental costs, and institutional power. These findings demonstrate the importance of measuring LLM use, personal usefulness, and societal impact evaluation as related but distinct constructs.

---


### 490. [Culture-Dependent Refusal Disparities in Large Vision-Language Models](https://arxiv.org/abs/2612.11496)

**<font color=#1a73e8>作者：</font>** Phillip Howard, Xin Su, Sungduk Yu  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> As large vision-language models (LVLMs) are deployed in real-world environments, it is critical to ensure their safety guardrails are robust to the wide variety of visual contexts which they encounter. An LVLM's propensity to refuse potentially harmful prompts (i.e., its refusal response) is a central component to its overall safety behavior. Despite this importance, the sensitivity of an LVLM's refusal response to visual contexts across different cultures has been relatively understudied. To address this gap, we evaluate the refusal behavior of popular LVLMs under counterfactual changes to cultural contexts depicted in input images. Specifically, we conduct comprehensive experiments investigating how the refusal rate of LVLMs differs for benign and harmful prompts across counterfactual image sets which depict the same person in different religious, national, and socioeconomic contexts. Using a two-stage approach, we first screen the refusal behavior of six LVLMs to identify model-prompt pairs which exhibit a high degree of refusal variability and then conduct a second stage of generation for identified prompts to robustly estimate the magnitude of cultural context refusal disparities. Across 17.2 million analyzed LVLM generations in the two stages, we identify replicable context-driven effects for both over-refusal of benign prompts and under-refusal of harmful prompts across all six evaluated LVLMs. Through controlled interventions on input images and text prompts, we further show that these disparities are driven by the meaning of the background scene and that they persist when the text introducing the image is removed or rephrased, with fairness instructions mitigating them only partly. These findings show that whether an LVLM helps or refuses can depend on the cultural setting in which a user appears, posing a challenge for the fair and safe deployment of multimodal systems.

---


### 491. [HoloCode: A Code-Centric Multi-Agent Framework for Image-to-3D Scene Generation](https://arxiv.org/abs/2612.11499)

**<font color=#1a73e8>作者：</font>** Hanlin Chen, Chung-Ching Lin, Yuyang Zhao 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Image-to-3D scene generation must recover both object geometry and plausible spatial relations. A common diffusion-based pipeline, exemplified by SAM 3D, generates each object separately and assembles the results. This preserves local details, but the lack of strong scene-level constraints often causes floating objects, interpenetrations, missing contacts, or implausible relative scales. Inspired by human designers who plan a layout before placing assets, we introduce HoloCode, a code-centric multi-agent framework. Given a single image and 2D localization cues, a vision-language model (VLM)-based Arranger Agent predicts executable Blender Python layout code with object identities and 3D transforms. A Modeler Agent binds each object to geometry through asset retrieval or image-to-3D object generation, and a Refiner Agent renders the scene and edits the code from visual feedback. The code representation exposes object names, positions, rotations, and scales, making generated scenes editable and interpretable. We train the code-generating agents using Blender Python datasets built from SAGE and 3D-FRONT, then further optimize them with GRPO rewards for executability and spatial alignment. Experiments in in-domain and cross-domain settings show that HoloCode improves scene-level plausibility while preserving object fidelity. Project page is available at this https URL .

---


### 492. [Correcting AdamW Momentum with Feed-Forward Output Displacements](https://arxiv.org/abs/2612.11502)

**<font color=#1a73e8>作者：</font>** Yuehu Gong  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> An AdamW step changes both projections of a feed-forward network (FFN). We evaluate how their accumulated momentum would change the FFN output, then correct both first moments against a local target from the output gradient. We tested the method on dense GELU language models trained on FineWeb-Edu for 28,800 steps and 118M prediction targets. After tuning the optimizers on validation data, we compared frozen settings on new training seeds and test documents. At 97.8M parameters, test perplexity was 47.518 for AdamW, 46.864 for per-matrix activation-keyed momentum (AK) in the FFNs, and 46.207 for our correction. The paired 95% interval favored the correction over AdamW and included zero against AK. At 9.0M, the correction and AK reached 69.453 and 69.560, respectively, versus 70.658 for AdamW. Controls at smaller widths also matched or improved on the joint correction when the partner's trial step was held fixed. The larger model shows a fixed-step gain over tuned AdamW. The contribution of cross-matrix coupling remains open.

---


### 493. [Can AI Do Visually Grounded Scientific Reasoning in Counterfactual Worlds?](https://arxiv.org/abs/2612.11521)

**<font color=#1a73e8>作者：</font>** Yuhong Shi, Sean Wu, Junchi Yu 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Most scientific discoveries begin with abduction -- identifying an anomaly and then formulating a hypothesis to explain it. Humans observe such anomalies most naturally through vision, as when the positron was discovered in a cloud-chamber photograph. However, testing whether vision-language models (VLMs) can reason in this way poses two obstacles: familiar phenomena can be explained from memorized knowledge, and arbitrary visual anomalies are not scientifically explainable. Motivated by this, we introduce the Counterfactual Scientific Multimodal Space (COSMOS), a testbed for visually grounded scientific reasoning with 4,923 questions on 1,641 real and counterfactual images across five natural sciences. COSMOS is built by "Visual Deduction": first modifying a scientific law (e.g., letting the refractive index of water increase with wavelength), then inferring how the modified law would manifest in real-world images (a rainbow whose colors appear in reverse order), making the resulting anomalies explainable yet impossible to resolve through memorization alone. To fully diagnose VLMs' capabilities, we ask three separate questions about every image: "Anomaly" (whether the scene obeys real-world laws), "Law" (which law has changed), and "Form" (what form it has taken). Across nineteen VLMs, we find that (i) scientific reasoning in counterfactual worlds is substantially harder than in the real world, (ii) VLMs' scientific reasoning is biased toward real-world priors: most of their wrong answers on counterfactual images give the real-world answer, and (iii) VLMs struggle to recognize and accept anomalies in images. The main bottleneck lies in grounding scientific reasoning in visual perception.

---


### 494. [When Majority Vote Hurts: LLM-Judge Panels Can Trail a Single Judge under Frozen Evaluation Protocols](https://arxiv.org/abs/2612.11523)

**<font color=#1a73e8>作者：</font>** Zijia Wang, Linfeng He, Wenhao Hui 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> Aggregating multiple large language model (LLM) judges by majority vote, the "LLM-as-a-jury" recipe, is widely assumed to beat any single judge. We test this assumption on adversarial AgentDojo agent-trace evaluation with the panel, judge prompt, and aggregation rule fixed before scoring, and we find the opposite ordering: the five-vendor frontier majority trails a single judge selected on labeled data by cross-fitting by $+0.084$ balanced accuracy (cluster CI $[-.008,.155]$), and trails a judge frozen before the final trace batch by $+0.110$ (CI $[.032,.185]$) on fresh injections of previously seen tasks. We prove why votes alone cannot avert this: judge accuracy and error dependence are not identifiable from unlabeled votes, and committing to the majority or to one judge from votes alone is minimax-hard ($K=3$, worst-case regret $\geq 1/20$, machine-checked). A small audit set improves mean accuracy but still harms in a fraction of deployments at tiny label budgets, and a gate designed to bound that harm failed its prespecified criterion under a strict re-analysis. On a task-disjoint injection benchmark whose analysis plan was committed before judging, the same frozen judge beats the same majority by $+0.099$ (CI $[.083,.115]$), while an open-weight panel on the same corpus shows a negligible gap ($+0.007$), consistent with the ordering depending on panel composition. Panels therefore need labeled auditing rather than trust in agreement. The reproducibility package includes all deterministic analysis inputs conditional on frozen votes.

---


### 495. [Co-RAG: Cognitive-Distortion-Aware Retrieval-Augmented Generation for Emotional Support](https://arxiv.org/abs/2612.11526)

**<font color=#1a73e8>作者：</font>** Qi Chen, Dexi Liu  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Retrieval-augmented generation can leverage historical support cases for emotional-support response generation. Yet semantic similarity between complete cases is only an indirect retrieval objective: event and topic overlap may dominate without explicitly ensuring that the retrieved case addresses the same cognitive problem. We propose Co-RAG for cases with identifiable cognitive distortions. Rather than adding labels to complete cases, Co-RAG redefines each retrievable entry as a fine-grained cognitive-distortion unit linked by source evidence to ordered support-strategy sequences from human responses. For a new post, it identifies such units, retrieves aligned entries, and uses their sequences as optional organizational guidance. On PsyQA, Co-RAG outperforms direct generation, Naive-RAG, and LightRAG in automatic evaluation and obtains the best overall-quality mean rank in blinded evaluation. Transfer experiments on English ESConv and Chinese SMILEChat show the most consistent gains when sufficient dialogue context is available, without task-specific fine-tuning of the response generator.

---


### 496. [Detection Is Not Protection: What Public Audits Certify After LLM Reranking](https://arxiv.org/abs/2612.11532)

**<font color=#1a73e8>作者：</font>** Zhen Zhang, Yanliang Huang, Wenyuan Wu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> A reranker for large language model outputs selects one response from a candidate pool, while a public audit accepts or rejects the system using disclosed aggregate statistics. What does passing certify about correctness? On fixed candidate pools, we characterize the lowest correctness among all selectors matching an accepted record. This floor can be zero even for a perfectly calibrated score whose area under the receiver operating characteristic curve approaches one. A selector attaining it is also easy to accept: it can be chosen to randomize on no more prompts than the audit has independent statistics, so as prompts accumulate its record fluctuates less than that of a reference whose audited statistics vary on every prompt, and a region calibrated to the reference's sampling noise accepts it with probability tending to one. For discrete records, a failure-capacity criterion decides when the floor is zero, and min-cost flow computes it. Committing the served batch before a hidden random fingerprint is drawn rejects coordinated changes across prompts, also from sampled records, but not within-prompt changes that preserve each prompt's record. Across five cached domains and six fresh generators, detection and correctness rank selectors in opposite orders. On 60 held-out batches (four generators, three tasks), a test-label-free batch optimizer searching inside a 60-coordinate 95% acceptance region passes every batch; the median drop over 12 generator-task units is 7.2 correctness points (mean-drop 95% confidence interval 3.9-8.9). A stateful selector that knows the region but sees one prompt at a time also passes all 60, whereas frozen selection rules pass 0 and 13. These fixed-pool results do not certify human value or live APIs; they show that post-selection audits should be evaluated by worst-case correctness protection rather than by detection or predictive accuracy alone.

---


### 497. [LoopMax: Aggressive Speculative Decoding for Looped Transformers](https://arxiv.org/abs/2612.11533)

**<font color=#1a73e8>作者：</font>** Haiquan Lu, Zigeng Chen, Xinchao Wang  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Looped Transformers achieve strong performance with compact parameter sizes by repeatedly applying a shared stack of Transformer blocks across recurrent depths. However, this recurrence incurs higher decoding latency than standard Transformer models of comparable parameter size. Speculative decoding can mitigate this bottleneck by using a fast draft model whose outputs are verified in parallel by the target LLM, but mismatches between draft predictions and the full-depth target can shorten the accepted prefix and limit speedups. In this paper, we introduce LoopMax, a new speculative decoding framework designed specifically for looped Transformers. Our core idea is to reuse the target model's pretrained weights and final-loop prefix KV cache to draft multiple tokens in parallel at shallow depth. We also introduce speculative verification across recurrent depths in looped transformers, which allows the drafter to propose several blocks for a single full-depth verification pass and substantially increases the mean acceptance length. Across three looped transformers and seven benchmarks, LoopMax accelerates auto-regressive decoding by 9.9x on average, achieving 1.9x the speedup of DFlash and 2.8x that of LoopSpec. Its mean acceptance length exceeds 16 tokens, 2.8x and 3.5x those of DFlash and LoopSpec, respectively.

---


### 498. [TEMPURA: TEMPoral Understanding via Rerouting of Activations to Deeper Layers in Video MLLMs](https://arxiv.org/abs/2612.11552)

**<font color=#1a73e8>作者：</font>** Keanu Nichols, Dahye Kim, Zhuoqi Chen 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We study how temporal information is represented and flows through Video-MLLMs to explain their poor fine-grained temporal reasoning. Interpretability-based linear probing reveals that, across MLLMs, intermediate visual-encoder layers are temporally rich, but this signal dilutes toward the final layers. Motivated by this, we introduce TEMPURA, a lightweight framework that routes intermediate visual representations to the language decoder through relay tokens, leaving the native visual pathway intact. We explore three routing designs within TEMPURA, each using as few as 1.1M parameters with all pretrained MLLM components frozen. Regardless of the router, TEMPURA improves average accuracy across eight temporal reasoning and video understanding benchmarks by up to 8.2 points on InternVideo2-Chat-8B, 5.1 points on VideoChat2-Mistral-7B, and 3.1 points on Qwen2.5-VL-7B. We further compare TEMPURA against competing approaches and demonstrate superior performance in both temporal reasoning and video understanding. Our findings show where and how MLLMs process temporal signal, and offer a computationally efficient way to resurface it for better performance.

---


### 499. [Keeping Safety Monitors When the Model Changes](https://arxiv.org/abs/2612.11554)

**<font color=#1a73e8>作者：</font>** Antonio-Gabriel Chacón Menke, Marcos Galván-López  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Linear detectors on an LLM's activations can scan every reply for safety-relevant behaviours, such as harmful content, prompt injection or a drift away from its assistant persona. They are cheap to run and can give a signal before the model finishes replying, which makes them a practical runtime defence for deployed models. A team that relies on these usually scans for multiple behaviours, and each detector works only on the model it was trained on. When the team moves to a different model, for example a new release or a larger size, it has to train every detector again. This means extracting the new model's activations on every labelled set, and sometimes those texts are private or no longer available. We test whether translating the detectors is a viable alternative. A ridge regression between the two models' activations, fit on a few hundred ordinary user chats with no labels, can turn each old detector into one for the new model. Across eight models of five families and seven behaviours from earlier papers, a moved detector comes on average within about .02 AUROC of a detector retrained on all labelled texts. The translator costs about as much as five retrained detectors to build, and with some labelled texts of the behaviour on the new model, refitting the moved detector on them gives a better detector than training one from scratch on the same texts. Detectors trained only on English texts also detect these behaviours in seven other languages, and keep this ability when moved, staying as close to the new model's own detectors as in English.

---


### 500. [AI Usage Limits and Token Anxiety: The Effects of Resource Visibility on Model Selection, Prompting, and Trust in AI Recommendations](https://arxiv.org/abs/2612.11559)

**<font color=#1a73e8>作者：</font>** Felicia Fang-Yi Tan, Sandeep Avula, Oded Nov  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> AI use is among the fastest-growing categories of technology expenditure, and providers have increasingly imposed token budgets and usage limits on users. How users experience, work around, and want to be informed about limits remains understudied. Through a survey of frequent AI users (N = 953), we show that users manage AI resource constraints reactively (recovering post-disruption) more than proactively. Deriving four design challenges, we built a proof-of-concept chat interface featuring persistent AI resource tracking, message cost estimation, and explainable model recommendations. An experimental evaluation (N = 135) revealed that resource visibility significantly increased token anxiety, model-switching, and exploratory behavior without reducing resource expenditure or changing prompting strategy. While users generally trusted model recommendations, they infrequently adopted them. Together, these results demonstrate that resource visibility does not directly translate to resource manageability. We conclude with implications for resource-visible LLM interfaces and design recommendations to support users under resource constraints.

---


> [!TIP]
> 当前位于：**451-500**（第 10/12 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | **451-500** | [501-550](./part-11.md) | [551-558](./part-12.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
