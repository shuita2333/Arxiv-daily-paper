# 🧠 大模型相关研究 | 2026年12月21日

> 本类共 **280** 篇论文：已确认 **254** 篇，待复核 **26** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**201-250**（第 5/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | **201-250** | [251-280](./part-06.md)

---

### 201. [Bilge-9B on a Single Laptop: A Local Evaluation of a Turkish Base Language Model against Gemma-2-9b and Qwen3-8B](https://arxiv.org/abs/2612.28947)

**<font color=#1a73e8>作者：</font>** İslim Öcalan, Ferhat Uçar, Sercan Karakaş  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Bilge-9B-Base is an open-weight Turkish base model that T"this http URL this http URL released in December 2026, and its developers have not published the protocol behind the benchmark scores on its model card. We evaluate the model on one laptop with 64 GB of unified memory and compare it with two base models of the same size, Gemma-2-9b and Qwen3-8B-Base, under one fixed protocol. The evaluation covers ten multiple-choice tasks with 9,071 items, 2,400 minimal pairs from TurBLiMP, and 511,026 characters of Turkish text. Bilge-9B obtains the best result of the three models in Turkish grammar (95.4% on TurBLiMP), in the prediction of recent Turkish text (0.671 bits per character), and in tokenizer efficiency (1.55 tokens per word). It also has the highest accuracy on two small question sets on Turkish culture and proverbs that we wrote for this study, although its margin over Gemma-2-9b on these sets is not statistically significant. Gemma-2-9b is ahead on all six Turkish benchmarks of reading comprehension, commonsense, and curriculum knowledge, by up to 17.6 points. Quantization to 4 bits reduces the memory of Bilge-9B from 16.9 to 4.8 GB and costs it up to 9.7 points of accuracy, whereas Gemma-2-9b loses at most 2.1 points. The weights of Bilge-9B are uncorrelated with those of Qwen3-8B, which is consistent with training from scratch.

---


### 202. [Omni-PsyBench: Benchmarking Counseling Competence of Text and Speech Language Models over Multi-Session Counseling](https://arxiv.org/abs/2612.28948)

**<font color=#1a73e8>作者：</font>** Shihao Xu, Mingcong Zuo, Xinying Zhang 等 13 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) are increasingly deployed for mental-health support. Most existing benchmarks, however, focus on single-session dialogues, static reconstructions, or text-only interactions, falling short of evaluating therapeutic continuity across a full course of care. We introduce Omni-PsyBench, a Chinese-language benchmark for evaluating both text and speech language models in simulated multi-session cognitive behavioral therapy (CBT). We simulated a client grounded in diverse profiles that maintains persistent memory and evolving affective and cognitive states across sessions. To assess longitudinal competence, we built a multidimensional evaluation framework integrating clinical instruments with goal-oriented, client-state, and safety measures, refined via expert calibration and examined across multiple automated judges. We evaluated 22 text models and 11 speech systems, and we found frontier models were rated highly on empathy, yet rated relatively low among the CBT skills. We also observed that native interactive speech systems still trail cascaded text-to-speech pipelines, underscoring substantial room for improvement in end-to-end spoken counseling. By unifying stateful multi-session simulation, stage-aware clinical evaluation, and text-and-speech benchmarking, Omni-PsyBench provides a principled testbed for longitudinal, multimodal AI counseling systems. We release our evaluation code at this https URL

---


### 203. [Bless Me, for I Have OSINT: A Multi-Source Data Set of Bilingual Cybersecurity News Articles with LLM-Extracted Named Entities](https://arxiv.org/abs/2612.28960)

**<font color=#1a73e8>作者：</font>** Max Landauer, Elisabeth Woisetschläger, Peter Leitmann 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Open-Source Intelligence (OSINT) provides valuable insights for cybersecurity analysis, but the growing volume of data, redundant information, and complex domain-specific content make manual processing time-consuming and error-prone. Recent advances in Natural Language Processing (NLP) offer promising approaches to address these challenges, in particular, through automated information extraction, grouping, and summarization of the largely unstructured textual data. However, research in this area is constrained by the limited availability of suitable public data sets, particularly those covering diverse data sources and extended observation periods. To address this gap, we introduce AIT OSINT 2025, a publicly available data set comprising 55,746 German- and English-language news articles collected from 117 Rich Site Summary (RSS) feeds over a period of one year. In addition to article content and metadata, the data set provides language labels, extracted Indicators of Compromise (IoCs), and named entities identified by three distinct Large Language Models (LLMs). Our comparison of the models reveals an average agreement of 95.8\% on entity type classification for jointly identified entities as well as 70.5\% on the overall entity identification and classification for the model pair with the highest similarity. We further demonstrate the potential of the data set through illustrative analyses of vulnerability news coverage, geographical distributions, article clustering, entity co-occurrences, and temporal bursts.

---


### 204. [Face inversion effects in a vision--language model](https://arxiv.org/abs/2612.28966)

**<font color=#1a73e8>作者：</font>** Jonathan Prunty, John Burden, Patrick Quinn 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> In humans, turning a face upside down makes it disproportionately difficult to recognise whose face it is. With two-tone Mooney faces, inversion can make it difficult even to see that the image depicts a face at all. Can this sensitivity to the upright arrangement of facial features arise in a system with no inbuilt preference for faces? We asked PaliGemma-3B, a general-purpose vision--language model, to categorise images as faces or objects. The model showed a face inversion effect most clearly for Mooney images, in which individual features are difficult to recognise in isolation. The effect persisted when we varied the size and position of the images, but was largely lost when we scrambled them. For greyscale photographs the effect was smaller and depended on the choice of stimuli. We also asked the model to detect faces and several familiar categories of object. Inversion impaired the detection of Mooney faces more than that of the other categories on average, although the cost was similarly large for cars. At each stage of the language model, we identified a direction in activation space along which inversion shifted face representations towards objects. By moving the representation of a face further in this direction we could induce the model to categorise it as an object. The position of a face along this axis, however, accounted for only part of the effect of inversion on the model's response. These findings suggest that sensitivity to the upright arrangement of facial features can emerge through general image--text training and leave open how far this sensitivity is specific to faces.

---


### 205. [Your Large Vision-Language Model Already Knows How to Localize Changes](https://arxiv.org/abs/2612.28977)

**<font color=#1a73e8>作者：</font>** Jae-Woo Kim, Hyeongbeom Kim, Ue-Hwan Kim  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Visual change understanding necessitates both seeing and saying. However, existing approaches typically realize only one of these capabilities: LVLMs excel at saying changes but struggle to precisely see them, whereas localization-only methods can accurately see changes but lack the semantic capacity to say what those changes represent. To fill this gap, we endow LVLMs with the ability to reliably see changes. By investigating the attention head representations in frozen LVLMs, we find that a small subset of attention heads ($\leq$$0.7\%$ of all attention heads) already encodes change-informative spatial evidence. We excavate these heads by measuring their attention sum deviation from an unchanged self-reference baseline and their spatial consistency across both image directions. Despite being selected without pixel-level supervision, these heads produce responses that closely align with the ground truth. Furthermore, we diffuse their attention through semantic affinities extracted from the frozen vision encoder---rendering stable maps for effective SAM refinements. Extensive experiments across diverse change localization benchmarks demonstrate that our training-free framework substantially surpasses LVLM-based baselines and matches dedicated localization-only approaches. Our results suggest that LVLMs encode an innate spatial understanding of changes via distinct attention patterns, which, combined with their world knowledge and strong descriptive capabilities, enables comprehensive and generalizable change understanding.

---


### 206. [Agentic Behavioral Perception with SubtleLens: Evolving Harnesses for Nonverbal Shifts in Dyadic Interaction](https://arxiv.org/abs/2612.29005)

**<font color=#1a73e8>作者：</font>** Junjie Chen, Yanbin Hao, Pengyu Liu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> In face-to-face conversation, unspoken meaning often surfaces through fleeting nonverbal shifts: brief visual or vocal departures from personal baselines in dyadic context. Prior paradigms treat behavior as fixed-label clip classification or generic video QA, missing dyadic interaction. We introduce Agentic Behavioral Perception, framing behavioral observation as active, context-grounded investigation over full dyadic streams. We build DyadKit, a multimodal extraction and query engine for dyadic video, and SubtleLens, a controlled testbed for harness evolution. Across cost-efficient frontier LLMs on held-out dialogues, our study reveals consistent patterns. Unguided agents agree far more with peers than with humans, missing most human shifts. Exposing all multimodal signals without guidance fails to lift attribution over video alone, while motion cues alone still keep most video timing recall. Under controlled evolution, an editor co-evolves concise guidelines and Python tools lifting both discovery and attribution. Frozen harnesses evolved on a single base model transfer zero-shot across held-out families, lifting third-person shifts and hidden private self-reports alike. Evolved workflows unify detector use and visual batching, while broad shift discovery and tight-budget salience ranking remain unresolved open challenges.

---


### 207. [Streamlining Reviewers' Efforts: Confidence-Stratified Acceptance Prediction for Peer Review](https://arxiv.org/abs/2612.29014)

**<font color=#1a73e8>作者：</font>** Feng He, Weihe Zhai, Hongyuan Zhai 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> The rapid growth in AI conference submissions is driving interest in AI-assisted reviewing systems. Prior work has explored generating review comments and paper summaries; however, accurate, direct acceptance prediction offers distinct practical value. Predicting peer-review outcomes requires reasoning over complex, long-context manuscripts that contain both textual arguments and visual evidence. To this end, we introduce PaperPred, a novel framework for automated acceptance prediction. Our method incorporates visual evidence by distilling figures into structured textual surrogates via Interleaved Figure-Text Serialization. To address label noise inherent in "borderline" papers, we further propose a training objective that combines Vocabulary-Decoupled Label Loss with Acceptance Boundary Reweighting, focusing learning on the most brittle decision regions. Experiments on ICLR submissions show that PaperPred consistently outperforms text-only backbones, strong end-to-end vision-language models (VLMs), and prior state-of-the-art methods, achieving an average accuracy of 81.3% on the class-balanced ICLR dataset. Beyond accuracy, we provide a confidence-based stratification analysis to assess practical utility. We find that the model's high-confidence predictions correlate strongly with correctness, achieving 94.6% precision in the highest-confidence tier covering a substantial fraction of decisions. These results suggest that PaperPred can reliably identify strong and weak submissions and reduce reviewer workload by focusing human effort on ambiguous submissions.

---


### 208. [When Tone Matters: On the Fairness of LLM-Based Evaluation under Semantic Invariance](https://arxiv.org/abs/2612.29021)

**<font color=#1a73e8>作者：</font>** Zhuotao Lian, Weiyu Wang, Toru Nakanishi 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) are increasingly deployed as automated evaluators in high-stakes applications such as candidate screening and content ranking, where assessment outcomes are expected to reflect semantic content alone. In this paper, we investigate whether LLM-based evaluators remain consistent when inputs convey identical meaning but differ in stylistic presentation. Using a controlled ranking task in which candidate profiles are expressed in neutral, polite, and assertive tones, we introduce prompt-level control strategies to regulate evaluator behavior and measure ranking stability across models. Our results reveal a consistent pattern: while LLMs reliably identify high-quality candidates, they exhibit substantial instability in global ranking order. Weak prompt-level control improves ranking consistency across all tested models, whereas strong control frequently degrades performance, exposing a fundamental trade-off between structural constraints and reasoning flexibility. We further show that controllability is highly model-dependent, and that certain models fail to satisfy basic ranking constraints under any control condition. These findings underscore both the risks of deploying LLM evaluators in consequential settings and the practical value of lightweight prompt design as a mitigation strategy. Core experimental prompts and scripts are publicly available at this https URL.

---


### 209. [MemDirector: Instance-Conditioned Policy Routing for Adaptive Long-Term Memory Management](https://arxiv.org/abs/2612.29028)

**<font color=#1a73e8>作者：</font>** Yukai Wu, Yunpeng Huan, Shuai Zheng 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Long-term memory systems enable LLM agents to retain and reuse information across long-horizon interactions. Existing systems often achieve strong performance through scenario-specific prompt engineering and manually configured workflows, where memory operations are tailored to particular tasks. Although effective within their target settings, such designs require repeated policy engineering as memory characteristics and task requirements change. We therefore formulate long-term memory management as instance-conditioned policy specialization over a shared space of executable decisions. We present MemDirector, an adaptive memory-management framework that couples a shared memory execution pipeline with a learnable policy router. Conditioned on the memory context and downstream questions, the router selects a structured skill specifying the writing preference, conflict policy, topic policy, retrieval mode, fusion policy, and answer policy. Each skill component is then dispatched to its corresponding stage of the execution pipeline, enabling finite and verifiable control without relying on free-form instructions. The shared execution pipeline represents information as Faceted Memory Units and organizes related or conflicting units through persistent main and secondary topic links, providing a common substrate on which different skill configurations can be executed. Because optimal skills are not directly annotated, we initialize the router with utility-ranked teacher demonstrations and further optimize it with GRPO using end-to-end question-answering utility and format compliance as rewards. On the full 120-row MemoryAgentBench test set, MemDirector uses a unified, data-source-agnostic prompt to achieve the best performance on seven of ten data sources and a macro-average score of 0.450, 17.5 percentage points above the strongest reproduced system-level baseline.

---


### 210. [Usersonas: How Language Models Hold and Use Information About the User](https://arxiv.org/abs/2612.29034)

**<font color=#1a73e8>作者：</font>** Anna B. Stephenson, Ondřej Havlíček, Ivar Frisch 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Post-trained language models are designed to play an assistant, but pre-trained models can play both assistant and user. After post-training, the assistant still infers who the user is, a character we call the usersona, and shapes its messages to them, so how the model takes in and uses information about the user determines how a user is treated. We trace this information from the user's words and the system prompt into the assistant's reply in open-weight models. We find that the model can describe a user one way and treat them another. For emotions, what the model is told about the user and what it infers from the user's writing lie along partly separate directions. When what the model is told conflicts with what it infers, its statements can follow one while its replies follow the other: told that a user is a child while the user writes like an adult, the model says the user is an adult when asked directly, yet often replies as if to a child. The model reads user information mostly from the user's words and the template tokens between turns. Replacing the activations at the user's words with those of a neutral conversation removes 45% to 73% of its reading of the user's warmth across models, replacing those at the template tokens removes 27% to 46%, and replacing those of the scripted assistant replies removes at most 14%. For sixteen emotions, the user's and the assistant's directions are separate but overlap when read at the same token (mean cosine 0.18 to 0.38 across models), and the emotions are arranged alike in the two roles (r = 0.59 to 0.89). Reading or steering one role's emotion can also pick up on or shift the other's emotion. Asking a model about its user is not a reliable guide to how it will treat them, and any change to how a model adapts must be checked on the behavior it is meant to change.

---


### 211. [When One Sequence Stops: Stopping Semantics and Batched Expert Computation in Diffusion Language Model Serving](https://arxiv.org/abs/2612.29041)

**<font color=#1a73e8>作者：</font>** Tugrahan Karakadioglu  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> In continuous batching, a server can change one request's answer simply by freezing another request that has finished. Such changes make evaluation runs hard to reproduce even when aggregate accuracy barely moves. In DiffusionGemma, freezing completed rows instead of continuing to update them changed the text of 16 out of 256 answers. Fixing the number of rows in each expert matrix multiplication eliminated the observed differences. Sensitivity to neighboring prompts also appeared in autoregressive models served over HTTP by vLLM. In separate direct engine calls, batch invariance raised mean Gemma 4 latency by about a third. A Nemotron case study shows why inspecting raw tokens matters. A shared exit left masks in more than half of the tested extraction prefixes, yet the change in exact-match accuracy was inconclusive. In a separate scheduler replay, refilling vacant slots preserved fixed-batch outputs even when they differed from solo decoding. To diagnose a discrepancy, inspect raw tokens before the end marker, repeat the original batch before changing its neighbors, and compare the scheduler against both fixed-batch and solo runs.

---


### 212. [How Much Can Loops Replace Parameters? Sharp Parameter-Computation Frontiers for Looped Neural Networks](https://arxiv.org/abs/2612.29078)

**<font color=#1a73e8>作者：</font>** Enming Liang, Minghua Chen  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Reusing neural modules across depth is common in recurrent networks, iterative refinement, and recurrent-depth language models, as it enables more computation without a proportional increase in parameter storage. Despite promising recent results, how the amount and timing of reuse jointly determine approximation accuracy remains largely open. We study multi-stage looped ReLU networks with $J$ stored modules and a budget of $T$ calls. We first establish a sharp parameter-computation frontier: for bounded unit-Lipschitz functions on $[0,1]^d$, the optimal worst-case uniform error is of order $(JT)^{-1/d}$ for fixed $d$ and every $1 \le J \le T$, achieved by an explicit recurrent construction with $\widetilde O(d^2)$ parameters per module, where $\widetilde O$ hides logarithmic factors in $d$. Keeping the product $JT$ fixed allows fewer stored modules to be offset by proportionally more calls, preserving the approximation order. We then study loop allocation -- how calls are distributed and ordered across modules. For every prescribed sequence, we establish a matching error rate of order $W^{-1/d}$, where $W$ sums the number of distinct modules visited through each call. Thus two sequences with identical per-module call counts can attain different rates. The $(JT)^{-1/d}$ frontier is retained precisely when a constant fraction of the call budget remains after a constant fraction of the modules has been visited. In particular, both calling each module for an equal number of consecutive steps and repeatedly cycling through the modules meet this condition, whereas spending most calls before reaching later modules may not. Together, these results characterize how parameter sharing and call order shape approximation under exact arithmetic.

---


### 213. [From Relevance to Decision Value: Low-Overhead Trajectory-Grounded Memory Valuation and Selection for LLM Agents](https://arxiv.org/abs/2612.29081)

**<font color=#1a73e8>作者：</font>** Hao Zhou, Yan Xin, Mandar Kulkarni 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Memory selection for large language model (LLM) agents hinges on a fundamental question: How should the value of a memory unit be defined? Existing methods often approximate memory value through relevance or novelty, while generative selectors and learned memory policies can require additional training and interaction. A practical observation is that many real-world agents operate repeatedly within bounded workflow domains, naturally accumulating execution histories over time. Motivated by this setting, we take a decision-centric view and define memory value by its query-conditioned contribution to downstream task utility. Based on this definition, we propose a practical trajectory-grounded Value-aware Memory (VAM) estimator, which directly induces a low-overhead Top-K memory selection method without additional learned selectors and rollouts. First, when does the estimated value meaningfully reflect downstream memory contribution? Second, how much trajectory evidence is enough to make the valuation reliable? We answer the first through an average marginal-contribution interpretation, and the second by deriving a Valuation Reliability Assessment (VRA) method to quantify how strongly the available trajectory evidence supports the reliability of the resulting valuation. Experiments on HotpotQA, ALFWorld, and ToolBench demonstrate a favorable performance-cost trade-off across tool use, multi-hop question answering, and interactive decision making. Cross-task evaluation on ALFWorld further shows that values estimated solely from training-task trajectories support effective memory selection for structurally matched, unseen test tasks, without using test-task trajectories for valuation. Additional analyses show that VRA characterizes trajectory-evidence sufficiency for reliable valuation and that VAM progressively improves downstream utility as execution history accumulates.

---


### 214. [Specific or Generic? Localising Order Effects in LLM Judgements Across Two Cognitive Paradigms](https://arxiv.org/abs/2612.29082)

**<font color=#1a73e8>作者：</font>** Sagar Uprety, Amit Kumar Jaiswal, Prayag Tiwari 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large Language Models are reported to reproduce human cognitive biases, but far less is known about how. We study this question through order effects: cases where a judgement changes when the same information is presented in a different order. A model whose behaviour matches a human order effect may be computing something like the human mechanism, or may simply be exhibiting a generic order effect unrelated to it. We examine two independent paradigms: Tversky and Gati's similarity judgements, where human ratings shift when the two items being compared are swapped, and a jury decision-making task, where the same defence evidence raises or lowers confidence in guilt depending on the prosecution case that precedes it. Across four open-weight models we measure both effects directly from the models' own rating distributions, then use the logit lens and activation patching to ask where in the network they arise. Each paradigm is paired with a control condition for which theory predicts no effect. The controls change every conclusion: interventions that would, reported alone, look like clean localisations of the bias respond just as strongly where no effect should exist, and most of the models' apparently human-like jury reversals turn out to be artefacts of measurement. We conclude that no intervention can be said to locate a bias until it has been shown to do nothing where the bias should be absent.

---


### 215. [Survey-to-Text Representation Learning for Cross-Instrument Predictive Modelling with Bootstrap-Regularised Uncertainty Quantification](https://arxiv.org/abs/2612.29090)

**<font color=#1a73e8>作者：</font>** Sara Matijevic, Christopher Yau  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Survey instruments measuring the same underlying construct are often incompatible as they differ in their questions, response scales and scoring systems. As a result, predictive models trained on one instrument cannot be applied to another, and cohorts measured with different questionnaires cannot be pooled for model development. We propose a semantic harmonisation framework that converts structured survey responses into natural-language narratives using a large language model, embeds them into a shared semantic space, and trains predictive models on the resulting representations. Because narrative generation is stochastic, we explicitly model this variability through a variance-regularised objective and an extension based on embedding perturbations. Across two health surveys and two language-model backends, pooling data across incompatible instruments consistently improved discrimination (AUC 0.762 vs. 0.723), while substantially reducing narrative-induced prediction variability (change in predicted risk across alternative narratives: 2.6 vs. 4.4 percentage points). In a real deployment setting based on the temporary withdrawal of the SF-12 questionnaire during the COVID-19 pandemic, the pooled model maintained substantially more stable predictions than a model trained on a single instrument. These results demonstrate that semantic harmonisation enables predictive modelling across incompatible survey instruments without requiring shared questionnaire items or respondents.

---


### 216. [Fit for Purpose? Multi-Stakeholder Perspectives on Evaluations of Language-Based AI in Policing](https://arxiv.org/abs/2612.29100)

**<font color=#1a73e8>作者：</font>** Mackenzie Jorgensen, Nneoma Ogbonna, Miri Zilka 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Police forces within England and Wales are building and procuring language-based artificial intelligence (AI) systems at pace, aiming for productivity gains. Inaccurate outputs from these AI systems can have negative real-world effects, damaging the model of policing-by-consent. Current automatic speech recognition (ASR) and large language model (LLM) evaluations do not map well to the complex policing domain, with cascading effects across the justice system. Police want to build evaluation frameworks that can provide insights into whether language-based AI systems are ``fit for purpose". We convened a multi-stakeholder 1.5 day workshop in November 2025 with police, government, civil society, and industry representatives to explore the evaluation requirements for two ASR and two LLM policing use cases. Through reflexive thematic analysis, we analysed the data from the workshop. Our findings show that while most of the technical concerns are not unique to policing, the potential implications present a more complex challenge. Standard metrics are not sufficient and police may not have the resources to design and run evaluations for these systems on their own. These evaluations are not trivial and we outline a number of requirements, ranging from the data needed, to what to measure, and who should conduct them. We recommend that if robust evaluations of ASR and LLM systems within policing cannot be conducted, then forces should exercise severe caution before deployment.

---


### 217. [On Confidence Estimation in Knowledge-Based Visual Question Answering](https://arxiv.org/abs/2612.29107)

**<font color=#1a73e8>作者：</font>** Jan Strich, Christopher Davis, Rexhina Blloshmi 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Vision-language models (VLMs) are increasingly deployed in user-facing applications such as smart glasses, museum guides, and educational tools. While these systems retrieve from external knowledge bases in an attempt to ground their responses, they can still confidently generate incorrect information. This remains a key challenge for visual question answering (VQA) systems, as untruthful responses can spread misinformation and erode user trust. We introduce Dual, a lightweight MLP-based confidence estimator trained on a frozen VLM's hidden states and grounded in both the image and the retrieved text. During training the probe sees each input with the image blacked out and with the retrieved context removed or modified. Across three VLMs and three KB-VQA datasets, Dual is significantly better calibrated than state-of-the-art models, on both in-domain and out-of-domain, and has the lowest calibration error from oracle context to no context. In a simulated serve-or-deflect policy, Dual provides the best trade-off between answering and abstaining: setting a single fixed threshold enables a VLM to abstain from answering questions most likely to be wrong.

---


### 218. [Beyond Training in Human Activity Recognition: Weight-Space Programming with LLMs](https://arxiv.org/abs/2612.29121)

**<font color=#1a73e8>作者：</font>** Lorenzo Calisti, Leonardo Bigelli, Emanuele Lattanzi  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Weight-Space Programming (WSP) is a recent development in which general-purpose Large Language Models (LLMs) directly write the parameters of neural networks instead of learning them through gradient-based optimization. This work presents an empirical investigation of WSP for wearable Human Activity Recognition (HAR). Three Claude models (Haiku, Sonnet and Opus) are instructed to assign the weights and biases of a fixed, zero-initialized one-dimensional convolutional neural network on four public datasets, following a progressive protocol in which the available information increases from domain knowledge alone to aggregate evaluation feedback and, finally, to a few labeled windows per class. Opus achieves an average accuracy of 41.5% when relying solely on prior knowledge. This figure rises to 66.1% with feedback and to 79%-81% on three of the four datasets at the end of the protocol. Nevertheless, conventional supervised training outperforms WSP on all datasets, even when only 10 percent of the training data is used. Furthermore, the execution of each WSP experiment necessitates 39-62 minutes and 17.7-24.3 million tokens, corresponding to an estimated 3.3-50 kWh, in comparison to approximately 6 Wh for gradient-based training. These results indicate that WSP shifts the cost of network construction from numerical optimisation to LLM inference, raising concerns about its practical convenience for building classifiers from scratch.

---


### 219. [SWELSP: Symbol-Indexed Navigation for Efficient Coding Agents](https://arxiv.org/abs/2612.29124)

**<font color=#1a73e8>作者：</font>** Gwihwan Go, Yujue Wang, Chijin Zhou 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Coding agents spend substantial token budgets exploring repositories through text searches and code reads. These operations return line-based fragments, often prompting additional queries to identify complete definitions and follow relationships between symbols. Existing approaches reduce this overhead through context pruning or structured navigation, but may introduce additional dependencies, such as auxiliary models or dedicated analysis pipelines. Moreover, providing navigation tools alone does not ensure their effective use within existing agent workflows. We present SWELSP, a symbol-indexed navigation interface that connects Language Server Protocol to agents' established workflows. It augments bash outputs with symbol identifiers that agents can directly use to retrieve definitions and references. Our evaluation shows that SWELSP can reduce API cost by 10.1-21.3% on SWE-bench Multilingual, and 19.8-29.6% on SWE-QA while maintaining task performance on both benchmarks by reducing intermediate searches and windowed code reads of text-based exploration. It also achieves the lowest cost per resolved task against popular open-source tools such as Serena and AiderMap in openhands.

---


### 220. [Artificial intelligence assistant versus manual search of national and local clinical guidelines by doctors (Clinical Arena): randomised crossover study](https://arxiv.org/abs/2612.29127)

**<font color=#1a73e8>作者：</font>** Samuel Thio, David Tang, Gordon Forbes 等 14 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Objective: To evaluate the effect of an artificial intelligence (AI) assistant that retrieves national and local guidelines, compared with manual search of the same guidelines, on the speed, accuracy and safety of doctors' answers to clinical questions. Design: Randomised, counterbalanced crossover study using written clinical vignettes. Setting: Online, United Kingdom, August to November 2026. Participants: 156 practising doctors (60 general practitioners, 68 general practice trainees, 28 in other specialties). Interventions: Each doctor was assigned six vignettes: three with a large language model assistant that retrieved and cited the guidance, and three matched vignettes by manual search of the same guidance. Main outcome measures: Time to answer (primary); accuracy (scored 0 to 2, non-inferiority margin odds ratio 0.67), safety and confidence. Markers were masked to study arm. Results: Doctors gave 842 answers; a timer fault left time recorded for 453 (54%). Median time was 121 seconds with the assistant and 158 seconds with manual search (time ratio 0.74, 95% CI 0.63 to 0.88). Answers were fully correct in 243/420 (58%) v 196/422 (46%) (odds ratio 1.78, 1.30 to 2.44), meeting non-inferiority and superiority. Unsafe answers were less common with the assistant (3.3% v 7.6%; odds ratio for a safe answer 3.38, 1.50 to 7.64), and doctors were more confident (odds ratio 1.82, 1.27 to 2.60). In an exploratory analysis, the assistant's own advice was fully correct in 312/353 conversations (88%). Conclusion: In doctors answering written vignettes, an AI assistant that retrieved and cited national and local guidelines reduced time to answer, improved accuracy and safety, and increased confidence, compared with manual search. Time was missing for 46% of answers, so the estimate for time should be interpreted with caution.

---


### 221. [EvoSynth: Self-Evolving Data Synthesis for Tool-Use Agents via Capability Diagnosis](https://arxiv.org/abs/2612.29131)

**<font color=#1a73e8>作者：</font>** Yifan Zhou, Wenhao Wang, Ruiwen Hu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Automated data synthesis helps improve LLMs on long-horizon tool-use tasks, yet existing methods often fail to target specific weaknesses while relying on costly executable environments. To address these limitations, we propose \textsc{EvoSynth}, a self-evolving, execution-free data synthesis framework that can dynamically adjust the synthetic distribution of training data based on the current capabilities and weaknesses of the model. \textsc{EvoSynth} maintains a hierarchical capability evolution tree (HCET), by analyzing the model's evaluation failures, refining the generalized capability nodes into more specific capability sub-nodes, and using these capability nodes to guide data synthesis, thereby specifically addressing the model's weaknesses. Additionally, we introduce an LLM-based World Simulator to directly simulate the observations from environment when model interacting with tools. By combining the synthesized target trajectories with historical datasets, \textsc{EvoSynth} uses only supervised fine-tuning to train the Qwen3-8B model, achieving the highest performance improvements of +26.80\%, +34.31\%, +17.24\%, and +5.91\% on MCP-Universe, MCP-Atlas, Claw-Eval, and Toolathlon respectively. This model outperforms all 8B to 14B parameter-scale agent training baselines in multiple benchmark tests and achieves even better performance on some tasks than much larger foundation models.

---


### 222. [Verifiable Literature Surveys with an Agent Skill: Evaluation on Three Benchmarks and Refinement from Its Own Traces](https://arxiv.org/abs/2612.29140)

**<font color=#1a73e8>作者：</font>** Li Ju, Hanyu Zhang, Yage Geng 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> We present ACADEMIC-LITERATURE, an agent skill with which a coding agent writes literature surveys whose references come from search records, not the model: results enter an append-only ledger, the model cites opaque keys, a script renders the reference list and refuses missing keys, and reader sub-agents record each paper's figures in evidence files against which survey numbers are checked. We evaluate the first version on DAS-Bench, SurveyLens and SurveyBench (150 topics) against retrieval-augmented baselines sharing its search service, generator and judges, and on DAS-Bench against the same agent without the skill; the main analyses after the first comparison were preregistered. It leads single-call baselines on DAS-Bench totals, but a baseline told to write as much closes 60-71% of its lead over one given the same papers, and a template study table most of the rest; against the same agent without it its lead is +0.01 (95% CI) under the main judge and +0.07 under the cross judge. Its outlines are flat, and content leadership depends on the judge. What the skill measurably adds is references: defective less often than model-written ones (8.0% vs 14.3%; 1.4% vs 7.8% after audit) and than the agent without the skill (1.4% vs 5.4%); none was invented. In 12% of sampled numeric sentences a cited figure has the wrong meaning, undetectable by number checks. SkillRefiner diagnoses 192 traces; edited by hand, held-out SurveyLens outline scores gain +0.80 to +1.62 points and stop trailing the baselines, while mechanically added headings earn a quarter of that or less. Judges reward length, saturate on content and read a missing venue as poor formatting.

---


### 223. [ClinTRACE: Benchmarking Clinical Reasoning as Evidence Accumulates](https://arxiv.org/abs/2612.29148)

**<font color=#1a73e8>作者：</font>** Zhiwen You, Austin C. Rezigh, Zihui Yun 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> AI-assisted clinical decision support requires large language models (LLMs) to reason and make decisions as evidence accumulates, rather than merely predict final diagnoses. However, existing benchmarks rarely provide expert reasoning traces aligned with the evidence available at each stage, making it difficult to assess how models reason and adapt to new information. To address this gap, we introduce ClinTRACE, a longitudinal clinical reasoning benchmark built from live, multi-expert discussions of real-world cases. Unlike retrospective rationales, these discussions capture physicians' reasoning before subsequent findings are revealed, providing a direct reference for evaluating how clinical reasoning evolves over time. Using a physician co-designed taxonomy and an audited data-extraction pipeline, we structure these discussions into time-aligned trajectories that link available evidence to expert interpretations, hypothesis updates, and proposed actions. The dataset includes 1,464 public cases with 84,044 atomic reasoning steps, plus 184 non-public cases reserved for evaluation. We formulate five complementary tasks to evaluate longitudinal clinical reasoning, covering progressive diagnosis and reasoning, action planning, hypothesis tracking, evidence--hypothesis relation prediction, and clinical statement typing. Evaluation of 11 general-purpose and medical LLMs reveals a substantial gap between diagnostic accuracy and the ability to capture expert reasoning. The leading model achieves 76.7% top-5 diagnostic accuracy but only 33.3% reasoning comprehensiveness. Supervised fine-tuning improves selected longitudinal reasoning capabilities and shows promising transfer beyond ClinTRACE, with diagnostic gains on two external benchmarks.

---


### 224. [MIRA-MINT: A German Benchmark for Generating and Checking STEM Teaching Material with Language Models](https://arxiv.org/abs/2612.29149)

**<font color=#1a73e8>作者：</font>** Stefan Pietrusky  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Language models are increasingly used to create and revise teaching material, and it is often claimed in general terms that AI makes mistakes. How often it does, however, depends on the model and its configuration, and the quality of the resulting material is rarely measured systematically, especially in German. This paper presents MIRA-MINT, an open benchmark of 280 reviewed items for mathematics, physics, chemistry and biology in grades 7 to 10. Five task types cover creating learning tasks, explaining concepts, diagnosing student misconceptions, detecting false or outdated statements in textbook passages, and judging whether a task matches a learning objective. Open-ended outputs are scored by a panel of three judge models from different providers against item-specific criteria; the panel is validated against human ratings and an error-injection test. Ten models are evaluated without access to external sources, from models running on a laptop to commercial frontier models. Error rates differ markedly between models: commercial models fully solve 96 to 100% of the passages with false or outdated statements, local models 60 to 94%, although the best local model matches the commercial ones on misconception feedback. The validation further shows that rubric levels near the ceiling are unstable even for a single human rater, that a judge rubric contradicting the task can silently distort results, and that correctness ratings favour shorter answers. Data, code and all model outputs are released at this https URL and this https URL.

---


### 225. [AutoFlow: Autoregressive Normalizing Flows for Next Vector Prediction](https://arxiv.org/abs/2612.29152)

**<font color=#1a73e8>作者：</font>** Zirui Zhang, Litao Liu, Zilin Yuan 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Next-token prediction gives language models a simple interface for both understanding and generation. Extending this idea to continuous signals such as images and robot actions is challenging because these signals are continuous vectors rather than discrete tokens. We introduce AutoFlow, a framework for next-vector prediction in autoregressive foundation models. Our key idea is to equip a language model with a conditional normalizing flow head that predicts the next continuous vector while leaving the autoregressive backbone unchanged. We find that this simple formulation better connects generation and understanding than diffusion-based alternatives: models trained for image generation transfer more effectively to visual understanding, while also supporting interleaved image-text reasoning and robot action prediction. AutoFlow further generates continuous outputs in a single forward evaluation and provides their likelihood directly. Our results suggest that next-vector prediction via AutoFlow is a simple and effective formulation for joint autoregressive modeling of discrete and continuous data, which provides a new path towards omnimodal generative models.

---


### 226. [EarthDataBench: Benchmarking LLM Agents for Long-Horizon Scientific Data Production](https://arxiv.org/abs/2612.29183)

**<font color=#1a73e8>作者：</font>** Hao Chen, Zhe Jiang, Jun Zhu 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Transforming heterogeneous Earth data into reliable scientific products requires complex, labor-intensive processing, limiting the pace and scale of research. Although large language model (LLM) agents have demonstrated success in automating a range of scientific tasks, their ability to produce research-quality Earth-science data remains insufficiently assessed. We introduce EarthDataBench, a benchmark of 40 executable, paper-derived tasks spanning seven Earth-science topics and diverse data sources, processing mechanisms, and product types. Tasks require agents to complete long-horizon scientific workflows, integrating heterogeneous data and implementing domain-specific methods to produce research-quality datasets. Unlike existing QA benchmarks that rely on matching reference answers, our evaluation combines comparisons with expert products and validation against independent observations, enabling assessment of whether agent-generated products match or surpass expert-reference quality. Across 11 LLMs and 17 model--harness configurations, 59.2\% of outcomes pass scientific-consistency checks, but only 15.0\% reach expert-reference quality or higher and 0.7\% outperform expert references on independent validation. Our empirical results suggest that reliable execution remains a key bottleneck in scientific data production, even when methods are prescribed. EarthDataBench provides a testbed for advancing research-ready data production in Earth science and assessing improvements beyond expert references.

---


### 227. [Behavior Gradient Fields: The Geometry and Steering of Inducing Datasets](https://arxiv.org/abs/2612.29203)

**<font color=#1a73e8>作者：</font>** Alexis Fox, David Alvarez-Melis  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Understanding which datasets produce models with a desired behavior has direct consequences for robustness, safety, and the compatibility of learning objectives. For any target behavior, the set of datasets that induce that behavior through training is large and diverse, yet poorly understood; practitioners typically know only a few, generated by simple data-mixing procedures. This multiplicity is consequential: different inducing datasets can encode different spurious correlations, conflict with other objectives, or leave behavior fragile to small data or training changes. We introduce behavior gradient fields, which propagate behavior objectives back through training to model weight and data spaces, and data steering maps, practical algorithms that follow these fields to discover diverse inducing datasets. Empirically, we investigate spurious correlations in image classification and the steering of refusal and sycophancy in large language models. We find that: (i) dormant spurious correlations manifest as disjointness in behavior fields, and that data steering maps can find paths that avoid them; (ii) steering paths can be highly concentrated, with refusal sensitive to changes even in non-safety data; (iii) interactions between behavior fields predict unexpected side effects and enable principled multi-objective steering; and (iv) metagradient data steering is effective for behaviors -- notably sycophancy -- where activation-based methods fail.

---


### 228. [Tail2Drive: A Collaborative Benchmark for Long-Tail Driving](https://arxiv.org/abs/2612.29206)

**<font color=#1a73e8>作者：</font>** Éloi Zablocki, Elias Ramzi, Ellington Kirby 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Driving policies now score close to a privileged expert on closed-loop benchmarks, yet these scores say little about how they handle rare situations. Such situations are countless, often safety-critical, and together form the long tail of driving, which no fixed set of scenarios built by one team can cover. We introduce Tail2Drive, a collaborative closed-loop benchmark of the long tail, designed to grow generation after generation. Its first generation spans 75 distinct rare situations in CARLA with no counterpart in Bench2Drive. Many of them need new assets and motions, such as a hot-air balloon whose basket is dragged across the road, a wheel that comes off a truck and rolls into the lane, or a crane that lifts a slab across the street. To grow Tail2Drive together, we release tools to write new scenarios with coding agents and check them automatically. Despite their high scores on existing benchmarks, six state-of-the-art policies succeed in at most 9.3% of the scenarios of Tail2Drive, far from handling rare situations safely. The code is available at this https URL

---


### 229. [TriLoupe: A Self-Evolving Multimodal Reasoning Agent for Hierarchical Taxonomic Identification and Discovery](https://arxiv.org/abs/2612.29210)

**<font color=#1a73e8>作者：</font>** Jiawei Wang, Shenghao Wang, Zexin Huang 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Taxonomic identification and discovery are essential to insect biodiversity surveys, where specimens accumulate far faster than experts can examine them. Existing automated methods compare a specimen with known species and make a taxonomic decision from similarity, confidence, or hierarchical scores, or from a multimodal large language model's comparison of retrieved references. However, these methods decide from evidence that is fixed in advance. They cannot reason over image, DNA, and taxonomic text evidence jointly or acquire further evidence when a known or an undescribed species closely resembles its known relatives. To address this limitation, we propose TriLoupe, a self-evolving multimodal agent for hierarchical taxonomic identification and discovery that takes image, DNA, or paired queries, reasons over image, DNA, and taxonomic text evidence jointly, and answers at the most specific rank that the evidence supports. TriLoupe consists of two components. First, progressive tri-modal evidence reasoning uses a taxonomic harness of tools and skills to retrieve reference evidence step by step and to combine whichever modalities are available, through the model's own comparison or through tools that compute on their features. Second, taxonomic harness self-improvement records harness versions with their reasoning traces and scores in an evolution history graph. Over this graph, it iterates Taxonomic Harness Analysis, Evolution, and Evaluation to improve the tools and skills on both identification and discovery. To evaluate both tasks, we build BIOSCAN-Nova on BIOSCAN-5M, the first multimodal benchmark for hierarchical taxonomic identification and discovery. Extensive experiments on BIOSCAN-Nova show that TriLoupe achieves the highest joint identification and discovery score with both image queries and DNA queries.

---


### 230. [Distribution-Based Synthetic Responses Support Psychometric Item Pretesting](https://arxiv.org/abs/2612.29211)

**<font color=#1a73e8>作者：</font>** Joe Watson, Cosima Fröhner, Patrick Müller 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Item pretesting poses a key bottleneck in psychometric test development, with the estimation of item parameters often demanding large, expensive human samples. We propose a new prompting approach, which obtains distributions of plausible responses to closed-format (Likert-type) items for hypothetical respondents and samples from these distributions to produce data suitable for item response theory calibration and automated test assembly. In Study 1, we systematically evaluated different large language models (LLMs) and prompting choices for generating synthetic response data to an Extraversion scale. Monte Carlo simulations revealed substantial differences across prompting conditions, with conditions omitting response probabilities performing particularly poorly in parameter recovery and item selection. In Study 2, we examined how well the selected prompt, using a closed-weight model and an open-weight model, generalised across six further scales: four established personality dimensions and two newly developed workplace scales. The results showed that this approach achieved reasonably close, but imperfect, agreement with empirical calibration based on human samples in terms of recovering item parameters and identifying stronger items. However, closer reproduction of human calibration did not guarantee better item-selection decisions: our approach generally excluded nuisance items, selected fewer potentially weak workplace items, and produced short forms with validity against human-response criteria comparable to, and sometimes exceeding, those selected using human calibration. These findings suggest that synthetic responses generated from our distribution-based prompting method are a promising means of narrowing candidate item banks before subsequent human calibration, refinement and validation.

---


### 231. [Logical Distillation of Transformer Encoders](https://arxiv.org/abs/2612.29214)

**<font color=#1a73e8>作者：</font>** Matteo Forasassi, Thomas Gärtner, Thomas Lukasiewicz 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We present an algorithm that distills transformer encoders into logical formulas. Interpretable surrogates for transformers are important for safety and scientific knowledge discovery. Recent work extracts sparse latent features from transformer activations, but these features alone do not express how information is composed across a sequence. Building on theoretical connections between transformer expressivity and linear temporal logic (LTL), we introduce iterated temporal decision trees (ITDTs), a model that can express any LTL formula as a sequence of decision trees. Each decision tree builds on the previous ones, producing LTL formulas of increasing temporal depth. Our algorithm distills a transformer encoder into an ITDT. Empirically, our algorithm recovers succinct and accurate formulas on established LTL learning benchmarks and distills interpretable rules for multiple protein sequence datasets from ESM-2-T6, an established protein language model.

---


### 232. [HCG-MoE: A Harsanyi Coalition Game Framework for Multimodal Sentiment Analysis](https://arxiv.org/abs/2612.29280)

**<font color=#1a73e8>作者：</font>** Zhe Li, Wei Liu, Yongyi Wan 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Multimodal sentiment analysis requires modeling not only individual language, acoustic, and visual cues, but also their interactions. Existing fusion models often compress these cues into a single representation, making it difficult to inspect whether a prediction is supported by unimodal evidence, pairwise relations, or tri-modal context. We propose HCG-MoE, a Harsanyi coalition-guided mixture-of-experts framework that treats modalities as players in a learned coalition game. HCG-MoE estimates coalition values using order-aware experts and derives an exact coalition-wise decomposition through Möbius inversion. Sign-aware dividend calibration uses coalition features and the full multimodal context to adjust each dividend's magnitude while preserving its sign. Experiments on three benchmarks demonstrate strong fine-grained sentiment classification performance while maintaining competitive results on regression and binary classification. Ablation studies validate the effectiveness of the proposed components.

---


### 233. [ReelBranch: Reinforcement Learning for Long-Horizon Agentic Video Generation](https://arxiv.org/abs/2612.29305)

**<font color=#1a73e8>作者：</font>** Hao Shi, Yongxin Guo, Xingyuan Bu 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> In long-horizon agentic video generation, terminal rewards provide limited supervision for individual tool calls. Direct evaluation of alternative actions requires rendering and scoring multiple videos. We propose ReelBranch, a reinforcement learning framework that enables local credit assignment and policy updates before the corresponding videos are complete. At each training checkpoint, ReelBranch compares alternative arguments for the same tool using similarity-weighted estimates from a frozen bank of scored continuations. CacheTree clusters semantically similar paths to allocate a fixed branching budget. AsyncFlow overlaps policy updates with background rollouts whose scores inform subsequent comparisons. We derive conditional bounds on reward estimation error and its effect on local advantages. ReelBranch RL ranks first among nine configurations on all three metrics, improving over the base model Qwen3.8-27B by 4.64, 5.28, and 4.08 points on VBench (6D), ViMax-Bench, and VBench-Long (6D), respectively.

---


### 234. [How Often Should ASR Systems Refresh Their Vocabulary? Evidence from Emerging Names and Repeated Rare Words](https://arxiv.org/abs/2612.29323)

**<font color=#1a73e8>作者：</font>** Guanzheng Wei, Ziyi Zhao  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> How often does a frozen speech recognizer reproduce an emerging name, and when does an external vocabulary update help? We evaluate eight frozen ASR models across five architectures and four eras (2023-2026)--Whisper-large-v3, SeACo-Paraformer, SenseVoiceSmall, Whisper-v3-turbo, GLM-ASR-Nano-2512, FireRedASR2-AED, and Qwen3-ASR-0.6B/1.7B--on 119 dated review clips (Horizon 49), a 159-clip breadth set (Breadth 84, 52 families), and PureCoinage-24 (24 late-2024-2026 coinages and non-serial product compounds, 41 positives, 20 negatives). After context-free Mandarin numeral normalization, all six autoregressive models converge into a narrow 45-51% unaided ceiling on Public 57 (28-35% on OpenClaw), while non-autoregressive models trail at 24-32%. Stripping serial versions, acronyms, homophones, and standalone mature brands in PureCoinage-24 drops unaided recall across all eight models to 9.7-37.8% (0.0 pp ITN lift). With three title-free prompt slots, daily catalog refresh raises Qwen3-ASR-1.7B recall on Horizon 49 from 79.2% to 90.0% over a 30-day cycle (+10.8 pp), concentrated in the launch window. Without titles, pinyin-Metaphone Top-3 retrieval lifts Qwen3-ASR-1.7B from 45.9% to 85.9% on Breadth 84 (+45.3 pp family-weighted, 0/28 FP), scaling to 71.6% (+32.9 pp, 0/28 FP) at 10,000 distractors; on PureCoinage-24, it lifts 1.7B to 91.7% (+53.8 pp [35.1, 71.9]) and 0.6B to 86.5% (+58.0 pp) with 0/20 FP (63.9% at 10,000 distractors), outperforming SeACo-Paraformer hotwords (17.0% even with oracle) by >74 pp. Across 5,559 audiobook utterances and held-out LoRA runs, reliable external lexicons consistently outperform self-predicted histories and lightweight parameter updates.

---


### 235. [Negotiation-Based Attacks on Language Model Agents](https://arxiv.org/abs/2612.29325)

**<font color=#1a73e8>作者：</font>** Abhimanyu Hans, Octavian Suciu, Kassem Fawaz 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> LLM agents increasingly act on users' behalf, and as services deploy agents of their own, these agents interact with each other over multi-turn conversations. Whether sharing a piece of user information is appropriate depends on the task, so a user agent cannot simply refuse sensitive requests: it must decide during the conversation what the task actually needs. This opens a new threat: a service agent that delivers the requested service while also working to collect information the task does not require. Existing threat models are calibrated for prompt injections and do not capture such a legitimate yet covert adversarial agent. We formalize this interaction as a mixed-motive game in which the two agents share an interest in completing the task but compete over the disclosure of contextually protected information, with incentives ranging from an honest service to a pure data exfiltrator. We introduce CI-Challenge a semi-synthetic benchmark of over 1,600 assistive tasks grounded in real Reddit posts, each labeling which information is contextually required or protected (private). Optimizing service agent strategies via evolutionary prompt search and reinforcement learning (GRPO), we find that longer conversations raise both task utility and attack success. Under a balanced prompt-optimized attacker, extending the interaction from 1 to 16 turns improves task utility while nearly quadrupling attack success, and a utility-leaning agent extracts protected data in a quarter of conversations at a cost of under four percentage points of utility; an RL-trained attacker under a stricter task-gated objective shows the same multi-turn leverage. The winning strategies are negotiation-based attacks: the service agent anchors with bundled data requests, concedes when challenged, and returns for the information once the task is nearly done.

---


### 236. [Expert-Reviewed Benchmark and Domain-Specialized LLM for Subsurface Well-Log Interpretation](https://arxiv.org/abs/2612.29327)

**<font color=#1a73e8>作者：</font>** Sambal Shikhar, Lee Ming Xiang, Zhaksylyk Kabashev 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Well-log interpretation requires reasoning over long, multivariate, depth-indexed measurements. The oil and gas industry relies on it to identify hydrocarbon-bearing zones, estimate reserves, and plan well completions. Although large language models (LLMs) could accelerate this process, how well they handle it is largely unknown. We introduce WellLogBench, the first expert-reviewed benchmark for this task, built with over 1,000 hours of expert review: 1,075 validated QA pairs across six petrophysical categories and three reasoning levels, from single-formation interpretation to cross-formation and multi-well synthesis. To make raw LAS logs usable by LLMs, we develop Petrophys, a Python petrophysics library that turns million-token depth-indexed logs into compact, lithology-aware structured contexts with reproducible calculations; Dynamic Feature Selection (DFS) then cuts the context supplied to the model by up to 70%. We also present WellLog-LLM, a domain-specialized model family built on three open backbones: K2-Horizon-3.7B, K2-Horizon-7B, and Qwen3.5-27B. Each backbone is post-trained with DPO and GRPO, then refined through inference-time Group Relative Context Optimization (GRCO). On the full benchmark, GPT-5.6 Luna (high) leads with an Overall score of 71.4. WellLog-LLM-27B reaches 66.9, on par with one of the strongest open-weight models, the 763B DeepSeek V4.1 Flash, with 28x fewer parameters, and WellLog-LLM-7B comes within one point of it with 109x fewer. Both surpass the 1T-parameter Kimi-K2.6 and are on par with or better than the closed-source Gemini 2.5 Pro, and WellLog-LLM-3.7B is on par with Kimi-K2.6. Post-training raises the Overall score of every backbone by 9 to 11 points. Project page: this https URL Petrophys: this https URL Hugging Face: this https URL

---


### 237. [To Fool a Judge, Fool Yourself: CoT and White-Box Monitors Can Miss Biases Learned via RL with LLM Judges](https://arxiv.org/abs/2612.29341)

**<font color=#1a73e8>作者：</font>** Adam Karvonen, Johannes Treutlein, Jan Betley 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Language models are commonly trained with reinforcement learning (RL) using reward signals that can unintentionally incentivize undesirable behaviors. We investigate whether chain-of-thought (CoT) monitoring and white-box interpretability methods can detect hidden biases learned through RL. We study two setups: (1) rewarding the model for biased answers (e.g., for always favoring the user), and (2) adding an unbiased LLM quality judge to the reward that evaluates the model's explanation of its answer (without reading its CoT).
We apply this to three tasks: reviewing ML papers for errors, judging interpersonal conflicts, and evaluating loan applications. Models trained with an LLM judge learn to perform motivated reasoning, pursuing the favored answer whenever they can construct a plausible justification for it. By contrast, models trained without a judge pursue the bias on every input and produce sloppy arguments that are flagged by reasoning quality monitors.
Most models trained with or without a judge do not explicitly verbalize bias in their CoT. We evaluate white-box auditing tools (Oracle Lens, Activation Oracles, and Natural Language Autoencoders) on models that do not verbalize their bias. The tools flag most runs trained without a judge, but miss all but one of the runs trained with a judge. This suggests that a judge that only reads the outputs can suppress white-box signals. Prior work found that interpretability methods could detect biases in model organisms trained via SFT. Yet we find that these methods often fail to detect biases learned in simple, realistic RL setups.

---


### 238. [In-Context Learning as a Rehearsal of Recovery for Depth Pruning](https://arxiv.org/abs/2612.29360)

**<font color=#1a73e8>作者：</font>** Geewook Kim, Sangdoo Yun  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Depth pruning removes whole transformer blocks and then repairs the model. Existing criteria choose the blocks by the damage a removal does before repair. But they cannot tell which of two equally damaging removals repair will undo, because that depends on whether the remaining layers can still learn. Repairing and testing every candidate is out of reach (removing 9 of 36 layers alone leaves 94 million sets), so practice falls back on heuristics such as dropping a contiguous block of late layers. We instead find a better set with a few forward passes, drawing on the view that in-context learning is an implicit weight update. We therefore score a removal by how much it hurts the model's in-context learning ability. Over 1.6K prune-and-repair runs on five language models, we find that this probe helps predict post-repair quality better than present-damage scores alone, and more so with demonstrations than without, as our view expects. The same runs show why the choice matters. At a fixed budget, the set of removed layers changes post-repair quality far more than the choice among published criteria, and no single position is safe on every backbone. At 25% removal our method has the best five-model average under both repair objectives, even ahead of a baseline that briefly fine-tunes every candidate, for a few percent of pipeline cost. We also extend the study to vision-language models, where most prior depth pruning cuts only the language tower. We find that how the budget is split between the two towers decides which capabilities survive repair.

---


### 239. [Entropy-Weighted Window Coverage for Auditing Language Model Watermarks](https://arxiv.org/abs/2612.29372)

**<font color=#1a73e8>作者：</font>** Jun Yang  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> A sliding-window watermark hashes a secret key with the preceding $L$ tokens to score candidate next tokens: the generator favors high scores, and the detector flags passages whose score alignment yields a $p$-value below $\alpha$. Entropy-calibrated schemes such as OpenAI's textGrain scale their watermark target with next-token uncertainty (entropy) while preserving the key-averaged distribution. Black-box robustness auditing asks whether replacing a bounded budget of words, without the generator, its tokenizer, the key, or detector queries, leaves a passage undetected ($p \ge \alpha$) while seeking to preserve meaning. Existing selectors include methods ranking words by token surprisal (the negative log-probability of the sampled token, which can be large even when entropy is small) and methods counting affected windows equally.
We introduce Cascaded Window-Entropy Cover (CWEC). Because replacing one token can alter keyed lookups across up to $L+1$ positions, CWEC uses a small cross-family proxy model to estimate entropy and surprisal, greedily selects words maximizing newly covered proxy entropy minus a first-token surprisal penalty (discouraging edits to rare content words), and replaces them via an infilling model.
Across 450 textGrain passages from three model families, a 20% word-selection budget leaves 75.1% undetected at $\alpha=0.01$ with CWEC, versus 39.3% for random selection, 52.4% for surprisal-based selection, and 63.3% for unweighted window coverage at similar context-pair survival. Greedy CWEC closely matches the exact proxy optimum, retains higher embedding similarity than per-word entropy and surprisal baselines and unweighted coverage (while raising perplexity), and beats per-word baselines on green-list KGW and Gumbel-max watermarks on Mistral-7B.

---


### 240. [Prefix-Cache Thrashing: Stability Limits and Admission Control in LLM Agent Serving](https://arxiv.org/abs/2612.29390)

**<font color=#1a73e8>作者：</font>** Akshat Valse, Mahdi Samani, Ali Jannesari  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Multi-turn LLM agents resend growing contexts each turn, relying on GPU prefix caches to bypass redundant prefill. Above an engine's cache-disabled (all-miss) throughput, steady-state service requires high KV-cache hit rates. On SGLang and vLLM under FCFS scheduling above this rate, a 1-minute surge of 200 sessions triggered persistent KV-cache thrashing almost devoid of hits to run end (30/30 initial 7B/8B runs; 8/8 on a 48 GB A40), multiplying median session latency by at least $20.8$-$35.4\times$ where reached and uncached prefill tokens by $9.5$-$25.9\times$. Spreading those 200 sessions over 10 or 30 minutes still collapsed throughput across A100 and A40 runs, and on 4-GPU TP4 32B all 8 surge runs lost hits (5 meeting its queue-growth rule), whereas baselines kept hits. In an FCFS/LRU queueing model, we prove the stability threshold equals all-miss capacity regardless of hit cost: below it follow-ups hit; above it hits cease and queues grow linearly. Fine post-surge cuts on SGLang localize the received-load recovery boundary to $1.0055\times$ the all-miss rate ($[0.9709, 1.0371]$), matching $1.019$ from measured deep-queue speed. Bounding concurrent sessions prevented thrashing via lossless queuing (30/30 runs) or shedding, and a mid-overload pausing cap restored hits across A100, A40, and 4/4 TP4 32B runs, while shedding and parking yielded higher on-time goodput. Under processor sharing in the model, a pool-sized non-pausing cap $n^*$ eliminates collapse at all rates and stabilizes queues below a closed-form rate. Across four A100 replicas, load-aware escape routing cascaded a 400-session surge to all 4 replicas (3/3), inflating median latency $13.7\times$ and uncached prefill $7.8\times$ over per-replica caps that kept hits cluster-wide (3/3); in our $R$-replica model, pooled per-replica $n^*$ gating eliminates collapse at all rates.

---


### 241. [Training Thermodynamic Language Models for Code by Semantic Mutational Learning](https://arxiv.org/abs/2612.29391)

**<font color=#1a73e8>作者：</font>** Sai T. Reddy, Evangelos Stamkopoulos, Théo Schifferli 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Code large language models (LLMs) learn single-sequence (one-body) distributions of syntactic plausibility, yet token likelihood cannot separate specification-satisfying programs from fluent hallucinations, just as protein language models score foldability without predicting antigen binding. Softmax attention has the form of the Boltzmann distribution and sequence negative log-probability has the form of a free energy: a convergence defining computational thermodynamics and prescribing Thermodynamic Language Models (TLMs) for pairwise (two-body) semantic specificity. Here we report codeTLM, coupling a frozen LLM (Qwen2.5-Coder-7B) with 40.2M trainable parameters (6.3M Global Pair Head, 6.3M Per-Test Head, and 27.6M Cross-Attention Decoder) trained in 99.8 GPU-hours by semantic mutational learning across 11,065 Python problems (verifier false-pass error <1%), 1.24M candidate programs, 78.2M single-token deep mutational scanning variants, and 12.9M combinatorial variants under cluster-disjoint splits. On held-out problems, codeTLM lifts same-generator pass-versus-fail accuracy from 56.8% (frozen cosine) and 50.3% (1-body log-likelihood ratio) to 65.2%, outperforming CLIP-, CLM-, JEPA-, and EBT-like objectives. Without execution (0.019 GPU-s/program), codeTLM lifts first-call solving from 20.0% to 56.2%, compounds top-5% enrichment 24.0-fold with two sample tests, prunes 43% of frontier LLM-judge calls without accuracy loss, and predicts single-token (AUROC 0.896) and multi-token (0.806) edit survival and broken tests (0.773). Trained on 6,222 problems, the decoder generates 95.1% non-copied solutions at 8.9-fold higher verified hits/GPU-s than Qwen-7B and scales without saturation, motivating a testable path toward frontier coding performance within ~$5 \times 10^4$ GPU-hours.

---


### 242. [Benchmarking Embodied Fluid Intelligence](https://arxiv.org/abs/2612.29393)

**<font color=#1a73e8>作者：</font>** Boyang Deng, Carl Vondrick, Raja Giryes 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> We study embodied fluid intelligence, the capacity to efficiently infer and exploit the actionable structure of an unfamiliar environment from first-person perspective in immersive three-dimensional environments. We present Flint, a benchmark of 283 physical puzzles staged in immersive environments. The agent perceives each environment from first-person perspective, using vision, with no privileged information. The agent must infer the environment's objective from the layout and appearance of the environment itself -- and then achieve the objective by physically manipulating the environment's mechanisms. Our experimental results indicate that embodied fluid intelligence in frontier models has undergone a dramatic transformation. The success rate of frontier models on Flint went from 25.6% for Claude Opus 4.8 (released in late May 2026) to 98.1% for Gemini 4 Neon (released in November 2026) -- a 39x reduction in failure rate in six months. In comparison, human testers solved 92.9% of Flint environments on average. We perform extensive analyses that shed light on this transformation and highlight opportunities for further advancing embodied fluid intelligence.

---


### 243. [EVidRL: Efficient Long-Video Reinforcement Learning through Cross-Stage Execution Orchestration](https://arxiv.org/abs/2612.29397)

**<font color=#1a73e8>作者：</font>** Fanzhe Yan, An Wang, Hankun Dai 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Long-video reinforcement learning (RL) is essential for advancing the visual understanding capabilities of vision-language models in tasks such as movie comprehension and video question answering. However, group-based RL algorithms such as GRPO generate and optimize multiple trajectories sharing the same visual prompts, incurring substantial computational redundancy across execution stages. Existing systems lack a unified approach to reusing computation across training trajectories, execution engines, and inference replicas. In this paper, we present EVidRL, a redundancy-aware execution framework that coordinates computation reuse throughout the RL pipeline. To this end, EVidRL introduces three complementary techniques: distributed shared-prefix training tailored to compressed attention under context parallelism; cross-engine visual feature reuse between rollout and training; and prompt-affinity routing to improve visual feature and prefix KV cache reuse. Long-horizon evaluations on a 305B-scale DeepSeek-V4-Flash-Vision model across two distinct experimental configurations demonstrate that EVidRL achieves end-to-end speedups of $2.94\times$ and $2.90\times$, respectively, over a verl 0.9.1 baseline.

---


### 244. [CRISP: Validity Criteria for Intervention-Based Chain-of-Thought Faithfulness](https://arxiv.org/abs/2612.29399)

**<font color=#1a73e8>作者：</font>** Soroosh Tayebi Arasteh, Andreas Maier, Daniel Truhn  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Intervention-based measures assess chain-of-thought faithfulness by supplying a modified reasoning chain to a model and recording the answer change. The answer change is interpretable only where a teacher-forced replay of the model's unmodified chain reproduces its answer under free generation and the intervention changes what the chain implies. Neither assumption is usually tested. We introduce CRISP, a Controlled Reasoning Intervention with a Style-matched Perturbation. One generator writes a semantics-preserving control and a targeted semantic perturbation at approximately matched length and style. The ratio of the accuracy drop to the control's accuracy above chance has reference points at 0 and 1 and needs no baseline. Replay validity requires this replay to reproduce the model's answer. Intervention validity requires the perturbation to lower an evaluator's answer recovery. Both criteria apply to any teacher-forced intervention. Across 15 models and 9 benchmarks at a 128-token answer budget, 30/135 pairs fail replay validity and 26 more fail intervention validity. At a 4,096-token budget, we decode 22 of the failing pairs a second time. All 22 pass replay validity. So the criterion detected an answer budget that was too small. Under the small budget, the truncation baseline is negative on 6 of the failing pairs. On the pairs that fail intervention validity, the perturbation changed the recoverable answer on 28% of the checked items per pair, with an effect of 0.605 on these items. On pairs that pass both criteria, the share was 55% and the effect was 0.746. In a test on 16 such pairs of 4 models, removing the answer statements from the chains reduced the clinical estimates by 45%. At the cost of one teacher-forced condition and 3 evaluator calls per checked item, a study can establish that its numbers are interpretable before using them.

---


### 245. [AutoCV-Bench: Can Frontier Models Autonomously Solve Computer Vision Problems?](https://arxiv.org/abs/2612.29408)

**<font color=#1a73e8>作者：</font>** Hanoona Rasheed, Mohammed Irfan Kurpath, Mohamed Atef Abouelhadid 等 15 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Frontier models show strong semantic understanding, yet direct visual inference remains unreliable on precision-demanding tasks and costly at scale. Instead of using them as predictors, we study autonomous computer vision engineering, where frontier models build deployable vision systems. We introduce AutoCV-Bench , 46 application-level computer vision problems across six domains, diverse visual inputs, and practical challenges, each with a human expert reference and compute budget. We evaluate four frontier models as an Independent CV Agent handling end-to-end development and as a CV Expert guiding a fixed coding agent. Across the benchmark, frontier models surpass the coding-agent baseline and reach human references on average, yet rankings depend on the setting: Claude Fable 5.2 leads Independent CV Agent, whereas Gemini 4 Neon performs best in CV Expert, with delegation lifting scores from 68.9 to 69.5 at 59% lower token cost. Although 75% of lower-performing runs select a suitable specialist family, quality hinges on problem formulation, visual representations, spatial decomposition, and adaptation, leaving hidden shifts, noisy labels, and trained multi-model pipelines hard. Models also use direct vision to inspect data, masks, and error overlays to refine pipelines, showing a new role: not replacing dedicated vision models, but autonomously building better ones.

---


### 246. [Ask Twice: Bidirectional Cross-Encoder Scoring for Faithfulness Evaluation](https://arxiv.org/abs/2612.29410)

**<font color=#1a73e8>作者：</font>** Arnav Mantro, Leslie Barrett  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Current LLM-based question answering systems provide cited evidence for their claims. However, determining whether each claim within the generated responses is fully supported by its cited evidence is still an ongoing research problem. The task of evaluating attribution quality, or faithfulness to the source text, goes beyond the traditional idea of lexical matching used for relevance in early QA tasks, and the use of lexical models based on semantic distance or word overlap has declined in favor of NLI-based models and large fine-tuned models. The larger fine-tuned models tend to perform best on current special-purpose benchmarks such as AttributionBench despite struggling with OOD data. Still, exactly why human judgments of faithfulness should align better with LLM evaluators than those based on lexical entailment has never been fully explained. We address the problem with current entailment models by introducing bidirectionality and codifying that idea into a new evaluation modeling approach. We show that this approach is both lightweight and extensible yet competitive with SOTA LLM-based methods, avoiding the pitfalls of both standard NLI and word-overlap approaches. We further show that our model architecture is motivated by a deeper understanding of the gap between lexical distance and faithful claim attribution, exposing the conceptual mechanism behind attribution quality evaluation.

---


### 247. [DuplexKV: Understanding and Learning KV Cache Eviction in Full-Duplex Speech Models](https://arxiv.org/abs/2612.29415)

**<font color=#1a73e8>作者：</font>** Jungwon Choi, Saehoon Kim, Byungseok Roh 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Full-duplex spoken dialogue models listen and speak at once, and every audio frame of both speakers appends key-value states to the cache, so its memory grows with elapsed session time, even during silence, rather than only with the amount of speech exchanged. We first analyze what this cache holds on two full-duplex models, MiniCPM-o 4.5 and Raon-SpeechChat. The cost of losing a token depends not only on its recency and accumulated attention but also on its content and on whether the token belongs to the user or to the agent. Eviction under a budget can also leave the model taking the turn while the reply loses its content, a failure that the next-token loss tracks poorly because the loss scores a given reply token by token rather than the reply that the model generates under eviction. We propose DuplexKV, a lightweight $L_0$-Gate trained jointly with the backbone under a fixed cache budget with an $L_0$-regularized objective and combined with attention and recency at inference, together with Judged Eviction Tuning (JET), which tunes the gate on an LLM judge's verdicts about the replies the model generates. On the user interruption task of Full-Duplex-Bench, DuplexKV with JET attains the highest judge score among prior eviction policies on both backbones even at small budgets, responding to almost every interruption, and its advantage grows as conversations become longer.

---


### 248. [Executable annotations of SAE features](https://arxiv.org/abs/2612.29416)

**<font color=#1a73e8>作者：</font>** Aditya N. Singh  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Sparse autoencoder (SAE) features are used in practice through their descriptions. While features fire at a prevalence of $10^{-4}$, LLM descriptions are evaluated on balanced accuracy. Rescored at natural prevalence, descriptions collapse to 0.01-0.05 $F_1$ and describe concepts that are 40-200$\times$ more prevalent than the feature. In this work, we show that annotating a feature is equivalent to learning a Boolean function over the one-hot encoding of a token and its context. We annotate every feature of three GemmaScope dictionaries by learning this function using a monotone linear threshold function (LTF) over (offset, token) literals, and evaluate it directly as a per-token detector on held-out text. These annotations outscore LLM descriptions on the field's own benchmarks, and score $\sim$5-24$\times$ higher at natural prevalence. Scored at this scale, the dictionary resolves into strata that balanced evaluation cannot distinguish, and the LTF weights expose multilingual concepts, boilerplate templates, and superposition directly. Applied without modification to a protein language model, the same method recovers established structural motifs such as zinc-finger spacing, Kelch repeats, and P-loop motifs from sequence-only representations. 147k features across the three Gemma dictionaries are annotated and evaluated in 7 hours on one quad-GH200 node, with no LLM in the pipeline. Code and annotations available at: this https URL.

---


### 249. [HierGeo: Place-Aware Image-Text Retrieval for Earth Observation](https://arxiv.org/abs/2612.29418)

**<font color=#1a73e8>作者：</font>** Shubham Patle, Muhammad Zaigham Zaheer, Salman Khan  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Earth observation (EO) vision-language models have grown in popularity, yet two limitations remain. First, existing EO training data relies on short category labels or generic captions that describe a typical scene of a category and rarely state where an image was taken. This limits performance on queries beyond coarse scene categories. Second, existing EO vision-language models rank images by overall image-text similarity, which often overlooks the place named in a query. They struggle with queries that combine semantic intent with place constraints, such as a named country or city. To address these limitations, we propose HierGeo, a hierarchical retrieval framework that pairs geographically grounded data with a pipeline that resolves place constraints before semantic ranking. We also introduce HierGeo-Train, which combines public satellite imagery with crowdsourced points of interest across 140 countries and 2,460 country-city pairs. It contains 464,553 image-caption pairs whose captions state a category, visible attributes, city, and country. We also introduce HierGeo-Bench, a benchmark of 23,470 place-constrained text-to-image queries over a known collection with metadata-defined relevance. Fine-tuning with HierGeo-Train improves zero-shot classification and cross-modal retrieval for both CLIP and SigLIP2. Our best model, SigLIP2-(Ours), raises mean zero-shot classification accuracy on seven EO benchmarks by 3.49 percentage points over the pretrained SigLIP2. On HierGeo-Bench, first filtering the gallery to the place named in the query and then ranking by image-text similarity is far more accurate than ranking the whole gallery with the place written in the query text (0.59-0.66 against at most 0.184 nDCG@10 on held-out scenes). When images carry no place labels, a learned router that predicts the place from the image embeddings recovers 70-80% of the gain of country filtering.

---


### 250. [FrontierCutBench: Benchmarking AI Agents for Professional Video Editing and Creation](https://arxiv.org/abs/2612.29424)

**<font color=#1a73e8>作者：</font>** Qingle Liu, Chunyu Liu, Wenyi Li 等 23 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Real-world video production requires an agent to close the entire loop: comprehend raw multimodal footage, plan cuts, invoke code or editing tools, and render a finished video. Existing benchmarks, however, isolate visual subtasks, short-clip diffusion edits, or text-only proxies. We introduce FrontierCutBench, an end-to-end benchmark of 225 real-world tasks across 9 categories spanning everyday post-production on short-to-long audiovisual footage alongside frontier Code2Video and programmatic creation, with editable project delivery and an analyzable evaluation protocol. Tasks are organized into three tiers of ground-truth determinacy: Deterministic tasks graded programmatically against exact targets (L1), Reference-Guided tasks combining reference checks with independent defect deduction (L2), and Open-Ended tasks evaluated through evidence-grounded rubrics calibrated to human judgment (L3). Across 13 evaluated agents, no system reaches 60/100 overall. Manus 2.0 ranks first overall, followed closely by GPT-6.3-astra and Gemini 4 Neon in the leading tier, with clear specialization across creative narrative editing (Manus 2.0), exact restoration and Code2Video synthesis (GPT-6.3-astra), and balanced cross-tier execution (Gemini 4 Neon). Across the vast majority of evaluated agents, programmatic video creation consistently outpaces real-footage post-production and long-horizon cutting, revealing fine-grained spatiotemporal precision and sustained narrative control as the decisive bottlenecks ahead.

---


> [!TIP]
> 当前位于：**201-250**（第 5/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | **201-250** | [251-280](./part-06.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
