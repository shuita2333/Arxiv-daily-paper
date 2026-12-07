# 🧠 大模型相关研究 | 2026年12月07日

> 本类共 **274** 篇论文：已确认 **254** 篇，待复核 **20** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**151-200**（第 4/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | **151-200** | [201-250](./part-05.md) | [251-274](./part-06.md)

---

### 151. [GAPMem: Boundary-First Graph-Constrained Preference Memory Formation for Personalized LLM Agents](https://arxiv.org/abs/2612.05422)

**<font color=#1a73e8>作者：</font>** Tao Yu, Deliang Wen, Ke Sun 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Personalized large language model (LLM) agents must decide which user preferences to retain and when those preferences apply. GAPMem is a boundary-first, graph-constrained framework for preference memory formation and retrieval. It distinguishes explicit preferences extracted from dialogue from implicit preferences consolidated from existing memories, links preferences to source evidence and observed context, and encodes applicability, exclusions, conflicts, and updates through typed graph relations. Boundary constraints filter preferences before activation and ranking. We report an exploratory retrieval study on three CUPID cases, comparing a full-history LLM with raw-memory, raw-plus-scenario, evidence-based preference, and scenario-aware preference retrieval. Scenario-aware preference retrieval achieved an F1 of 0.8235. Evidence-based retrieval achieved strict checklist coverage of 1.0000 across three cases and an F1 of 0.6667 on two scored cases. Adding scenario-aware retrieval to raw memory increased F1 from 0.3333 to 0.4667. These descriptive results are limited to a small case set with model-based judgments and incomplete reproducibility records. They do not independently validate graph constraints, boundary-first admission, or end-to-end personalization.

---


### 152. [AnoPrune: Training-Free Normality-Guided Token Pruning for Industrial Anomaly QA](https://arxiv.org/abs/2612.05432)

**<font color=#1a73e8>作者：</font>** Soohwan So, Hongyeob Kim, Inpyo Song 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multimodal large language models (MLLMs) enable flexible industrial anomaly question answering through their general reasoning. However, subtle defects challenge their performance. Existing approaches therefore either fine-tune MLLMs on anomaly-specific data or augment frozen models with detector-generated evidence. Retraining is costly as products change, while additional evidence further lengthens inputs already dominated by thousands of visual tokens. We take the opposite direction: rather than adding to the input, we remove what is merely normal. We propose AnoPrune, a training-free token pruning method that keeps the query-image tokens deviating most from a memory of normal features. The memory decides which tokens remain but is never added to the input. Generic token compression methods judge tokens only from the input itself and often discard small defects. Our method instead rests on the intuition that a defect is defined not by how much it stands out, but by how far it departs from normal appearance. On MMAD with Qwen2.5-VL-7B, AnoPrune keeps only 13.4% of the visual tokens and runs 1.64x faster. It still outperforms the full input and the evaluated evidence-augmented systems. These gains are consistent across four frozen MLLMs, raising average accuracy by 2.4 to 4.8 points.

---


### 153. [Weights2Fix: Training-free maintenance of infrastructure segmentation networks by an LLM agent that edits their weights](https://arxiv.org/abs/2612.05434)

**<font color=#1a73e8>作者：</font>** Aisha Ajmal, Elyas Asadi Shamsabadi, Luming Shen 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Segmentation networks deployed to inspect civil infrastructure lose accuracy when their weights are corrupted, compressed for edge devices or exposed to new imaging conditions, and retraining is often impractical on site. This paper proposes Weights2Fix, a unified and auditable framework for maintaining such networks, in which a large language model (LLM) agent edits their weights without gradients, in a sandbox that logs and replays every edit. Weights2Fix was assessed on five tasks across eleven infrastructure, disaster and land-cover datasets. The agent restored 73% of 131 damaged networks, against 14% for a rule-based repair, retained more accuracy than training-free quantisation and pruning in most cases and, given normalisation recalibration as a tool, was the best adaptation method in 19 of 30 cases, using a small set of labelled images of the new condition. It outperformed an equal-budget random search in 181 of 225 cases, but barely improved healthy, well-trained networks.

---


### 154. [Source-Free Cross-Domain Continual Learning via Orthogonal Sharpness-Aware Vision Language Models](https://arxiv.org/abs/2612.05443)

**<font color=#1a73e8>作者：</font>** Amri Muhaimin, Mahardhika Pratama, Rizal Hamdan Arigusti 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> The goal of source-free cross-domain continual learning is to transfer knowledge of a source continual learner across to a target continual learner without any labels while protecting the privacy and integrity of the source continual learner and its corresponding data. A recent work in this domain suffers from poor plasticity where both models are fixed and rely only on prototypes and covariance matrices using random Fourier features. Another gap lies in the rigid structure where the classification decision is drawn from two decoupled branches. This paper proposes orthogonal sharpness-aware vision-language model (OSA-VLM) which learns a task-specific differential LoRA expert per task on top of a frozen CLIP backbone, such that the update of a new task is fully isolated from previous tasks using the sharpness-aware optimization strategy toward flat minima, thus avoiding the catastrophic interference problem. To remedy the domain shift, OSA-VLM applies the dataset distillation technique where source knowledge is transformed into a compact set of synthetic anchors. Since no task identifier is available at test time, a non-parametric router selects an expert of every test sample through the Mahalanobis distance with a shared covariance matrix. Our rigorous experiments confirms the advantage of OSA-VLM where it outperforms prior arts with up to 20% margins. The code of our algorithm is open-sourced in this https URL.

---


### 155. [Generation of Cryptography Algorithms Using AI Agents](https://arxiv.org/abs/2612.05468)

**<font color=#1a73e8>作者：</font>** Ashish Kundu, Ramana Kompella  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Designing a new cryptographic algorithm for a stated security requirement, such as resistance to a cryptanalytically relevant quantum computer (CRQC), is today an expert-driven and slow process. This paper introduces \emph{generative cryptography}: the automatic, or semi-automatic, generation of candidate cryptographic algorithms from a stated goal, the hardness assumptions the goal needs, and the hard mathematical problems that support those assumptions. In the semi-automatic mode, AI models act as a \emph{crypto copilot} that assists a human team. We define the elements of a cryptography artifact and describe a discovery pipeline in which assumptions, problems and algorithms are determined or generated and then validated using agentic frameworks, retrieval-augmented generation, fine-tuned models, automated testing, automated theorem proving, adversarial AI agents and human experts. We describe the generation as nineteen steps, from the interpretation of a request to the packaging and documentation of the algorithm, carried out by three cooperating multi-agent systems for generation, for testing and validation, and for patching. Each generated algorithm is represented according to a model of cryptography artifacts, with goals, assumptions and hard problems as graphs. We describe two methods of generative mathematics for finding hard problems, the second based on a problem graph and a partially ordered lattice of problems. We treat quantum-safe cryptography and AI-safe cryptography as separate requirements that depend on the threat model, and we survey machine-learning-based cryptanalysis from 1991 to November 2026. We discuss hallucination and bias as risks at every step. The paper is conceptual: it presents the idea, its structure and its open issues, and does not report an implementation.

---


### 156. [Similar yet Better Apart: Learning Routable and Specialized CLIP Experts for General Continual Learning](https://arxiv.org/abs/2612.05488)

**<font color=#1a73e8>作者：</font>** Qi Cheng, Kanglei Zhou, Hongwei Yan 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Pretrained vision-language models have shown strong continual adaptation under well-defined task sessions, yet real-world data often arrive as evolving online streams. In general continual learning, blurry task boundaries and unavailable task identities make the organization and routing of specialized experts particularly challenging. Existing methods commonly organize experts around temporal sessions, even though when a class appears does not necessarily indicate where it belongs. A natural alternative is to group similar classes together, but our empirical study reveals a counterintuitive dilemma: similar classes make an expert easy to route but hard to specialize, whereas diverse classes make it easy to specialize but hard to route. This exposes an intrinsic routability-specialization trade-off. In this work, we propose MOSAIC, an innovative approach for the Mapping and Organization of Specialized experts via Affinity and Inter-class Competition. MOSAIC preserves visual-semantic affinity for reliable routing while dispersing strongly competing classes to facilitate within-expert discrimination. It further combines an early-frozen shared basis with paired vision-language experts and routes each input by mapping its class posterior through a fixed class-to-expert assignment. Extensive experiments under the Si-Blurry protocol demonstrate that MOSAIC effectively balances routing and specialization, achieving strong general continual learning performance without replaying historical raw images, while an offline ensemble of its learned experts improves zero-shot transfer over frozen CLIP without any target-domain training.

---


### 157. [Learning to Understand In-Group Language through Simulation](https://arxiv.org/abs/2612.05492)

**<font color=#1a73e8>作者：</font>** Ne Luo, Lea Frermann, Feng Liu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Community-specific (or in-group) language remains challenging for large language models (LLMs) to understand, as annotated data is scarce and such expressions are underrepresented in both models' training data and the broader population of language. This narrows the utility of LLMs, particularly in the fragmented and dynamic world of online communication. In this work, we explore whether training on simulated lexical innovations can improve LLMs' understanding of in-group language. We investigate two simulation methods, namely, instruction-based simulation and language game-based simulation, to synthesise community-specific lexical innovations with LLMs, and use the simulated data for fine-tuning. Using data from a real-world in-group language glossary, we evaluate the models in two meaning inference tasks: explanation generation and word sense disambiguation. Experimental results suggest that fine-tuning LLMs on simulated data improves model performance in these tasks. Our findings indicate that simulation-based learning serves as a promising approach in a domain where data is scarce and expensive.

---


### 158. [VeilGRPO: Observation-Masked GRPO for Robust Multi-Turn LLM Agents](https://arxiv.org/abs/2612.05497)

**<font color=#1a73e8>作者：</font>** Jianwei Sun, Jiaxuan Xie, Shichen Yang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Omission, truncation, and compression of historical tool results alter the decision basis of LLM agents in multi-turn interaction tasks, whereas GRPO training under full observation does not optimize for these conditions. We propose VeilGRPO, which samples full-context trajectories and, at the update stage, randomly masks input tool observations and excludes the immediately following response from the loss---without extra environment interaction. A gradient decomposition of the masked-view update explains the complementarity of observation masking and next-response filtering, and ablations confirm that only their combination is best or tied-best under every condition. On WebShop, ALFWorld, ScienceWorld, and DeepSearch multi-hop QA, VeilGRPO outperforms the baseline under full observation in most cases and substantially improves robustness under missing history: retaining only the latest tool observation, WebShop's 3-seed mean success rate rises from 4.60% to 43.87%; retaining only the latest interaction step, ALFWorld rises from 16.42% to 63.43%. The gains also generalize to perturbation unseen during training---summary compression and missing newly-arrived feedback. In all 40 conditions where the baseline drops $\geq 10$ percentage points, VeilGRPO drops less.

---


### 159. [Language Model Circuits Use Fewer Neurons at Higher Learning Rates](https://arxiv.org/abs/2612.05505)

**<font color=#1a73e8>作者：</font>** Marcos Hernanz  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Circuit sizes are often compared across models of different scales and families. These models also differ in how they were trained, and it is not known how much the training recipe alone changes a circuit's measured size. We train 35 Llama-style models at three sizes, from 90M to 371M parameters, which differ within a size only in the peak learning rate and the seed. For three grammatical rules, we count the fewest attribution-ranked MLP neurons at the deciding token that are both necessary and sufficient for half of the behavior. This neuron count falls roughly in inverse proportion to the learning rate, and faster in our largest models than in our smallest. At 153M parameters, a 16-fold rise in the learning rate cuts it 25-fold, from an average of 154 neurons per rule to 6. There, two learning rates reach the same loss, and the higher one gives a count 2.7 times smaller. When a learned mask ranks the neurons instead, the count still falls 14-fold. Yet at every learning rate, the rules at 153M need about three of the directions that the MLPs write to the residual stream. This suggests that a higher learning rate does not simplify a rule but writes it in fewer neurons. A comparison between sizes can even reverse, since on average, our largest models need more neurons than our smallest at a low learning rate and fewer at a high one. In public models, the count also varies with training length and, in an OLMo-2 grid, with weight decay, whose effect reverses as the learning rate rises. A neuron count compared across models reflects the recipe as well as the behavior, so recipes should be matched or at least reported.

---


### 160. [VAI-1.3: Sovereign Vietnamese LLMs through Frontier-Scale Post-Training](https://arxiv.org/abs/2612.05507)

**<font color=#1a73e8>作者：</font>** Manh Quy Nguyen, Ngoc Dung Nguyen, Dinh Hoan Trinh 等 30 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Developing sovereign large language models for low-resource languages requires strengthening language-specific knowledge without eroding the reasoning, coding, multilingual, and agentic abilities of frontier-scale pretrained models. We present VAI-1.3, a sovereign Vietnamese LLM built from the pretrained Nemotron 3 Super 120B-A12B Base model. Rather than adapting an already aligned model, VAI-1.3 rebuilds an end-to-end adaptation and post-training pipeline: continual pretraining (CPT), two-stage supervised fine-tuning (SFT-8K and SFT-128K), multi-environment reinforcement learning with verifiable rewards (RLVR), and on-policy distillation (OPD) with GRPO-based alignment, drawing on a Vietnamese data ecosystem providing more than 80B Vietnamese token exposures across the training stages. CPT builds Vietnamese knowledge while limiting catastrophic forgetting; SFT develops instruction following, long-context, and tool-use skills; RLVR improves reasoning and task completion; and OPD transfers behaviors from stronger teachers while aligning the model to Vietnamese deployment. We subsequently recalibrate the multi-token prediction head to speed up speculative decoding. Compared with the Nemotron 3 Super instruction-tuned model, VAI-1.3 improves VMLU from 76.56 to 85.47 and Vi-Safety from 81.54 to 97.99 while retaining strong general performance, including 93.33 on AIME and 78.00 on Tau2-Airline. On our Vietnamese Legal Harness Benchmark, the final checkpoint reaches 88.78 document recall, beating the larger DeepSeek-V4-Flash (87.19) and the RLVR checkpoint (80.15), while the RLVR checkpoint achieves the best Combined F1 (66.25). These results show a practical path to frontier-scale sovereign LLMs through capability-preserving language adaptation.

---


### 161. [StreamViT-Prune: Causal Token Reduction Inside Vision Transformers for Efficient Streaming Video-LLMs](https://arxiv.org/abs/2612.05508)

**<font color=#1a73e8>作者：</font>** Jialong Xue, Junhao Du, Xuan Huang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Streaming video large language models (Video-LLMs) encode every arriving frame through all ViT layers, making visual encoding a bottleneck in online inference. Recent methods reduce this cost inside the ViT by reusing features from earlier frames, but a reused feature may no longer match the current frame. We introduce StreamViT-Prune (SVP), a training-free framework that performs causal token pruning inside the ViT. Since visual information from previous frames is already maintained in the streaming context, only tokens that are important within the current frame or novel relative to recent frames require further encoding. At selected ViT layers, SVP therefore scores tokens by attention importance and temporal novelty, retaining the top-scoring ones and progressively shortening the sequence processed by later layers. After the multimodal projector, spatial-aware weighted pooling reduces the retained candidates to the final LLM token budget while preserving spatial coverage. Across five benchmarks and two Video-LLM backbones, SVP achieves state-of-the-art average accuracy among training-free token compression methods at every tested budget. At a 10% token budget on LLaVA-OneVision-7B, it reduces visual GFLOPs by 23.5% and ViT encoding latency by 18.4%.

---


### 162. [PharmkGPT A KG Enhanced RAG Framework for Reliable Biomedical Question Answering in Alzheimer's and Delirium](https://arxiv.org/abs/2612.05509)

**<font color=#1a73e8>作者：</font>** Zhangming Niu, Li Fu, Xianglu Xiao 等 18 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) show promise for biomedical discovery but can generate plausible yet factually incorrect outputs, limiting their use in evidence-intensive biomedical research. Here, we develop PharmkGPT, a knowledge graph (KG)-enhanced retrieval-augmented generation (RAG) framework for complex disease research. We validate PharmkGPT using Alzheimer's disease and delirium, conditions with overlapping clinical presentations but distinct pathological mechanisms that require synthesis of fragmented biomedical literature. We constructed domain-specific KGs from 284,698 PubMed abstracts, comprising 61,356 entities and 1,424,760 relationships, and an expert-reviewed benchmark of 1,045 questions spanning five biological domains. On a curated retrieval corpus of 5,059 abstracts, PharmkGPT achieved 95.62% accuracy, exceeding the strongest evaluated RAG baseline, HippoRAG2 (88.38%), by 7.23 percentage points and the best locally deployed LLM, Gemma3-27B (81.91%), by 13.70 percentage points. Exact-source Recall@10 reached 97.13%. On the independently developed PubMedQA PQA-L subset, PharmkGPT-retrieved evidence increased accuracy from 14.4% under closed-book generation to 54.0% using the same generator, with exact-source Recall@10 of 88.2%. A candidate-gene case study illustrated literature-supported evidence synthesis from proteomics-derived gene lists. These results support PharmkGPT as an evidence-grounded framework for biomedical literature exploration and question answering.

---


### 163. [SpikeRSI: Recursive Self-Improvement for Spiking Neural Network Design](https://arxiv.org/abs/2612.05516)

**<font color=#1a73e8>作者：</font>** Wangcheng Tao, Zhanglu Yan, Kaiwen Tang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> In recursive self-improvement (RSI), AI systems design better AI systems and improve how they design them. Spiking neural networks (SNNs) are ideal targets for RSI, because they respond quickly, serve diverse scenarios, offer a large design space, and train at low cost. Architecture, neuron dynamics, and temporal processing jointly define a spiking model, which is judged by both accuracy and synaptic operations (SynOps). Current neural architecture search for SNNs explores a predefined space, and program search with large language models (LLMs) uses an LLM as a variation operator inside a fixed evolutionary procedure. We present SpikeRSI, which brings RSI to SNN design. An agent improves complete spiking models together with the procedure that produces them. In a sighted search, the agent derives each change from spike-level reasoning about the trained models, for instance about the input spike rate and SynOps of each layer. The procedure includes screening runs, design rules, and plans, and later iterations inherit and refine it. Resource-aware objectives weigh accuracy against SynOps. A soft constraint trades one against the other, and a hard constraint caps SynOps. With the same initial model, LLM, and budget of 100 trained candidates, SpikeRSI outperforms EoH, FunSearch, and OpenArchEvo on four datasets under both constraints. Under the hard constraint, it improves the accuracy of the initial model by 6.5 to 19.7 points. Under the soft constraint, its selected models need 6% to 13% of the SynOps of the initial model. On CIFAR10-DVS, SpikeRSI also improves larger initial models with residual and transformer architectures.

---


### 164. [SteelYourHeart: Catching LLMs Taking Shortcuts in Vulnerability Detection](https://arxiv.org/abs/2612.05531)

**<font color=#1a73e8>作者：</font>** Run Hao, Zhuoran Tan  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) are used to detect vulnerabilities and review security patches. In both tasks, a model may judge code safe because it contains a security check, or guard, without examining whether the check can be bypassed. Many vulnerability detection benchmarks primarily evaluate the correctness of model verdicts, without assessing whether their explanations correctly characterize the effectiveness of the guard. To address this gap, we introduce SteelYourHeart, a benchmark of 195 incomplete security fixes from 136 repositories. Each case provides code after an initial fix and uses a documented bypass closed by a follow-up patch as a reference for scoring model explanations. We evaluate four LLMs on the same cases in two settings. Both provide the vulnerability class and the relevant code, while patch review also presents the changes made by the initial patch as a proposed fix. Our evaluation shows that current LLMs do not reliably verify that a guard is complete. In detection, 36.4-71.3% of responses correctly identify the code as exploitable and explain a reference bypass. Verdict-only scoring raises these rates by 7.7-23.6 percentage points. In patch review, reference-matched rates rise to 65.6-77.9%. Yet in 22 of the 421 model-case pairs answered correctly in detection, the same model approves the incomplete patch in review. These results establish SteelYourHeart as a testbed for the final step of vulnerability detection, and show that verdicts can overstate detection performance and that gains in aggregate patch-review scores can conceal regressions on individual fixes.

---


### 165. [Detecting Student Misalignment through the Analysis of Interactions with an Educational Chatbot](https://arxiv.org/abs/2612.05532)

**<font color=#1a73e8>作者：</font>** Maria-Teresa Segarra, Gr{é}gory Smits  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> As students increasingly rely on AI chatbots to support their learning, teachers lose visibility over classroom activities and struggle to detect when a student's questions drift from the ongoing activity. This paper proposes a transparent method to detect such misalignment between the topics of students' question and the current learning activity. A Knowledge Graph (KG) models the learning materials, their objectives as linked Knowledge Components (KCs), and prerequisite relations; misalignment is then identified by extracting the KCs of a student query and comparing them to those expected by the current activity. While LLM-based methods have become the de facto standard for analyzing educational text, our experiments show that a formal KG-based approach reaches comparable accuracy at significantly lower computational cost, while providing explainable insight into the nature and origin of each misalignment. Acting as a structured bridge between student understanding and instructional intent, the KG supports teacher-in-the-loop supervision and targeted interventions, helping educators retain agency in AI-augmented classrooms.

---


### 166. [MarketingSynth: Grounding and Calibrating Synthetic Audiences for Marketing Research](https://arxiv.org/abs/2612.05544)

**<font color=#1a73e8>作者：</font>** Jinyi Ye, Sunav Choudhary, Ishita Dasgupta 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Synthetic audiences built on large language models (LLMs) can complement human research in marketing, yet it remains unclear what kinds of human data and how much are needed for faithful simulation. We study this question by building MarketingSynth, a matched human-synthetic framework that systematically tests the role of human data in persona grounding, response process elicitation, and population calibration. Using 1,051 human survey records across 39 software marketing creatives and synthetic responses from two multimodal LLMs, we identify distinct roles for human data across three levels of fidelity: context-relevant behavioral attributes improve individual fidelity (from r = .067 with demographics alone to r = .489); intermediate constructs support the diagnosis of process fidelity through construct-outcome relationships; and small human samples (25-200 respondents) calibrate compression and distortion in population estimates. We discuss these results and provide a practical guide for grounding and calibrating synthetic audiences with human data.

---


### 167. [Constrained Search Spaces for Cost-Efficient Video Understanding Harnesses](https://arxiv.org/abs/2612.05546)

**<font color=#1a73e8>作者：</font>** Donghyeon Choi, Hyunmin Cho, Byeonghun Lee 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Under a fixed visual budget, video harnesses have to decide what to observe, retain, and revisit. We introduce VideoHarness-SPACE, a search space of executable skill graphs around a frozen vision-language model (VLM). Human-specified skill implementations, input categories, and resource limits define the space; a proposer edits graph connections, activation conditions, and skill parameters. Typed outputs support reuse, while static and runtime checks enforce budgets for every input. With Qwen3.6-27B and a visual budget equivalent to 64 standard-resolution frames, the selected harness achieves 76.14% on 15,072 questions across four benchmarks, exceeding Uniform-64 by 0.96 points at nearly unchanged estimated base model computation. The same graph improves Qwen3-VL-8B-Instruct over Uniform-64 by 1.52 points without further search. Constrained program search improves video understanding while enforcing fixed visual budgets, without updating model weights.

---


### 168. [DP-Bits: Bounding the Influence of Untrusted Data on AI Agent Planners with Priced Guidance](https://arxiv.org/abs/2612.05556)

**<font color=#1a73e8>作者：</font>** Nils Lukas, Tameem Bakr  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Prompt injection can turn AI agents against their users through instructions hidden in untrusted data. Methods for secure-by-design agentic control therefore adopt a pattern where a planner agent is isolated from untrusted data and writes code that an interpreter runs, at the cost of substantially reduced utility. Recent methods recover utility by giving the planner agent limited hints about the data, but without a provable bound on their influence, they cannot rule out adaptive attacks. We propose DP-Bits, which provably bounds the influence of hints by giving each source of untrusted data a budget in bits, measured through a priced guidance protocol. The planner agent asks a reader model multiple-choice questions and predicts each answer, and DP-Bits lets the answer deviate from this prediction only by a bounded factor, charging the source more bits the less the planner expected the answer. Our evaluation on AgentDojo and AgentDyn shows that (i) DP-Bits with Qwen3.8-27B keeps much of the utility of an agent without a defense, (ii) adaptive attacks undermine methods that give hints without a provable bound, (iii) DP-Bits bounds the influence of every answer by construction, whereas the influence of a free-text hint is hard to measure after the fact, and (iv) stronger models solve more tasks at the same budget, so DP-Bits scales with model capability. Pricing untrusted data in bits thus gives users of agentic systems fine-grained control over the security-utility trade-off, with a provable guarantee.

---


### 169. [Spectral Components Require Distinct Coefficients](https://arxiv.org/abs/2612.05565)

**<font color=#1a73e8>作者：</font>** Sunho Lee, Pureum Kim, Hae Beom Lee 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Model merging combines task-specific experts into a single multi-task model without joint retraining. Cross-task orthogonalization eliminates overlap between the retained task subspaces in weight space, yet the merged model's predictions still differ from those of the task experts. We show that reweighting retained spectral components reduces this expert discrepancy while keeping their directions fixed. We find that spectral components from the same task and layer affect expert discrepancy differently and therefore require distinct coefficients. Accordingly, we jointly learn component-wise spectral coefficients in this fixed orthogonal basis by matching expert predictions on a small set of calibration inputs, without labels or test-time data. Across three CLIP backbones and benchmarks of 8, 14, and 20 tasks, our method achieves the highest accuracy among the evaluated methods in all nine settings. On ViT-B/32, it improves normalized accuracy over the strongest baseline by 3.2, 4.0, and 6.3 percentage points with 8, 14, and 20 tasks, respectively. Experiments on MergeBench further show improvements over the evaluated merging baselines for both base and instruction-tuned Llama-3.2-3B models.

---


### 170. [Selecting Meaningful Images: The Importance of Global and Local Visual Cues in EQA](https://arxiv.org/abs/2612.05580)

**<font color=#1a73e8>作者：</font>** Bart Verhoef, Gertjan Burghouts, Ronald Poppe  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Embodied Question Answering (EQA) challenges agents to explore an environment and select relevant visual information to answer questions posed in natural language. Current EQA systems predominantly use Vision-Language Models (VLMs) to handle perception, language understanding, and action, making it difficult to assess their capabilities in each individual dimension. In this work, we present a novel preprocessing step that focuses specifically on the vision-language integration problem, independent of action or navigation. Our method leverages global scene embeddings and grounded object centric features to identify relevant frames. To improve object-level grounding, we use a large language model (LLM) to extract explicitly stated and contextually implied objects. Evaluated on the OpenEQA EM-EQA benchmark, using both global and local visual cues achieves an average LLM-Match score of 70.8%, improving the state of the art by 15.5 percentage points. By reducing the number of frames processed, our approach increases correctness, reduces computational cost and improves explainability of decisions. Code and prompt template are available here: this https URL.

---


### 171. [PRProducer: Automated Video Creation with a Human-Like Creative Workflow](https://arxiv.org/abs/2612.05608)

**<font color=#1a73e8>作者：</font>** Tingshu Mou, Jiayu Li, Xincheng Shuai 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video creation is a creative process central to applications such as advertising, marketing, and digital storytelling. However, building an automated system that faithfully translates user intentions into editable video projects remains challenging. Although recent approaches employ video generation models and multimodal large language models to assist video creation, they often simplify professional editing workflows, limiting control over composition and subsequent editing. To address these limitations, we introduce PRProducer, an automated video creation system that follows the creative workflow of professional editors. Through four specialized components, PRProducer collects assets based on user instructions, organizes them into a nested sequence hierarchy, and formulates editing guidance for each asset according to the available content and editing goals. Conditioned on this guidance and the current composition, it predicts and executes tool calls to progressively compose an editable video project. To equip the system with tool-use capabilities, we construct CreativePR, a dataset of 10,504 video projects with annotated operation traces spanning diverse creation tasks and visual styles, enabling the model to learn professional editing procedures. Extensive experiments demonstrate that PRProducer outperforms existing methods across diverse video creation and composition tasks, enabling non-specialists to create high-quality, editable videos.

---


### 172. [The Binary Speaks: Fine-Tuning a Vision-Language Model to Identify and Describe Malware from its Bytes](https://arxiv.org/abs/2612.05620)

**<font color=#1a73e8>作者：</font>** Saraga Sakthidharan, Naveen P J, Nandakrishna Giri 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Malware volumes demand analysis tools that scale beyond manual triage. We present an agentic pipeline in which two LLM agents analyse VirusTotal and FLARE CAPA data and a gemini-3.1-flash-lite based judge agent merges their outputs into a forensic report. The resulting 4000 reports over ten malware families, each paired with a grayscale byte image, are used to fine-tune OpenFlamingo-3B with LoRA to identify the family of a sample and describe its behaviour from the image alone. On 800 held-out samples, the model identifies the family in $91.3 \pm 0.6\%$ of cases, is well calibrated (ECE 0.019) and writes a report for each sample, whereas current VLMs without fine-tuning are at chance level. Image-ablation and occlusion analyses show that its outputs are grounded in the image, mostly in PE headers, read-only data and resources. Image-only CNNs classify slightly better (93.0\%) but provide no report, and template and retrieval baselines score higher on text metrics because they copy stored expert reports of other files; these conclusions hold on test samples without near-duplicates in the training data. Appending random bytes amounting to 1\% of the file size reduces the VLM's accuracy by 11 points, revealing where it needs robustness before deployment.

---


### 173. [DriveSink: Visual Token Compression with Attention-Sink Compensation for Driving MLLMs](https://arxiv.org/abs/2612.05634)

**<font color=#1a73e8>作者：</font>** Qianlong Yang, Xiaozhen Qiao, Ziheng Jiao 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Autonomous-driving MLLMs take long videos from multiple high-resolution cameras as visual input. These inputs are encoded into extensive visual-token sequences that substantially increase computational cost and inference latency. Existing methods reduce this overhead by retaining only highly ranked tokens and discarding the remainder. Yet the discarded tokens may collectively encode complementary scene context that remains valuable for driving-related reasoning. Motivated by this observation, we propose DriveSink, a visual token compression framework that separates token selection from information compensation. DriveSink first derives a unified relevance score from token utility and view-wise scene importance. Guided by this score, the compression branch retains diverse and task-relevant visual evidence, while the attention-sink branch summarizes the remaining information into the BOS attention sink. This independent design preserves broader scene information under aggressive token reduction. Experiments on four driving benchmarks show that DriveSink maintains robust performance with only 10\%--25\% of visual tokens and achieves up to a $3.19\times$ prefill speedup with negligible additional overhead. The code is available at this https URL

---


### 174. [ReferClearly - Enabling Referring Segmentation on Specialized Domains with Expressions from Reinforcement Learning Enhanced VLMs](https://arxiv.org/abs/2612.05643)

**<font color=#1a73e8>作者：</font>** Tristan Piater, Björn Barz, Alexander Freytag 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Although referring image segmentation made recently remarkable progress on natural images, it is still far from being solved for specialized domains where reliable referring expressions are missing. A popular approach for overcoming this lack of textual data consists in leveraging Vision Language Models (VLMs) to generate synthetic training expressions. However, VLMs are known for generating imprecise referring expressions and finetuning referring segmentation models with these off-the-shelf expressions leads to insufficient segmentation accuracies. To address this issue without requiring expensive human written expressions, we propose ReferClearly. Our method adapts the VLM with reinforcement learning to obtain more precise referring expressions. As a reward signal, ReferClearly uses the segmentation accuracy of the to-be-trained segmentation model. We then utilize these enhanced training expressions to finetune the downstream referring segmentation model on new domains. In extensive experiments, we demonstrate the effectiveness of our method on various specialized image domains. We find that aligning the VLM leads to enhanced synthetic expressions and, hence, accuracy improvements in the referring segmentation model. In comparison to segmentation models pretrained on natural images only, ReferClearly improves segmentation accuracy by 20 percentage points on average. Compared against finetuning with off-the-shelf expressions, we observe an average increase of 11 percentage points.

---


### 175. [E2Mem: Learning to Evolve Agentic Memory Efficiently via Reasoning within Semantic Boundaries](https://arxiv.org/abs/2612.05645)

**<font color=#1a73e8>作者：</font>** Haoyue Zhang, Zeyu Liu, Jinghe Zhao 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Memory-augmented LLM agents leverage historical experiences and contextual knowledge to support robust long-horizon reasoning and interactions. However, existing RL-based memory agents face critical bottlenecks: memory construction often operates on pre-defined structures and isolated sentences or fixed-length chunks, ignoring cross-turn semantic dependencies and leading to severe redundancy and fragmentation. To address these issues, we propose \textbf{E2Mem}, an efficient evolution paradigm for agentic memory via \textit{Reasoning within Semantic Boundaries}. E2Mem redefines the basic memory unit from isolated chunks to segments partitioned by semantic boundaries, ensuring semantic continuity and preserving information integrity during memory construction. Building upon these semantic boundaries, we introduce a reasoning-driven memory construction mechanism that empowers agents to autonomously explore optimal memory construction strategies, replacing rigid pre-defined constraints. Finally, reinforcement learning (RL) is integrated to enhance the agent's memory refinement capabilities. Experimental results on the LongMemEval benchmark demonstrate that E2Mem achieves a 2.7$\times$ context compression ratio, substantially reducing memory cost while still outperforming strong baselines in accuracy (i.e., 4.1\%$\sim$47.0\% gains).

---


### 176. [Seg-RSI: Harness-Tool Co-Evolution for Reasoning Segmentation](https://arxiv.org/abs/2612.05647)

**<font color=#1a73e8>作者：</font>** Xingyu Qian, Jiayang Xu, Yuelin Zhang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Agentic reasoning segmentation enables vision-language models (VLMs) to interact with segmentation tools through spatial prompts and iterative feedback. In such systems, segmentation failures can arise at multiple stages, including target localization, prompt generation, mask prediction, and candidate selection. However, existing approaches often optimize agent tool-use strategies or segmentation models in isolation, overlooking how changes in one component affect the other. The agent determines the prompts received by the tool, while the tool's outputs influence the agent's subsequent decisions. We propose Seg-RSI, a recursive Harness-Tool Co-Evolution framework that jointly improves an executable agent harness and a trainable segmentation tool while keeping the underlying VLM frozen. Specifically, Experience-Guided Harness Evolution diagnoses interaction failures from execution trajectories and revises the executable harness to improve the agent's tool-use behavior, while Agent-Conditioned Tool Evolution optimizes the segmentation tool using prompts generated by the evolved agent and ground-truth supervision. The updated system then generates new execution experience to guide the next round of evolution. Evolved on ReasonSeg, Seg-RSI achieves average gains of 4.77 percentage points in cIoU and 2.19 in gIoU across four reasoning segmentation benchmarks, improving both metrics on all four. Further evaluations show promising generalization to medical out-of-distribution benchmarks.

---


### 177. [When Does a Small VLA Pay Off? A Controlled Study of SmolVLA and Diffusion Policy on PushT](https://arxiv.org/abs/2612.05650)

**<font color=#1a73e8>作者：</font>** Aniello Raffaele Patrone  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-language-action (VLA) models promise general robot policies built on pretrained vision-language models, but most results come from large GPUs, large datasets and multi-task benchmarks. We ask what a small pretrained VLA is worth on a single narrow task with a consumer GPU. We compare SmolVLA (450M parameters) with Diffusion Policy trained from scratch on PushT, using 100 evaluation episodes on fixed start positions, three training seeds for every headline configuration and paired significance tests. The answer depends on what is held equal and on how each method is configured. At equal training steps SmolVLA wins clearly (42% vs. 10% success) and needs fewer demonstrations. Its default recipe, however, keeps the vision encoder frozen: it collapses under pixel noise and without its training instruction, and at equal training compute Diffusion Policy matches it. Adapting only the vision encoder makes SmolVLA the most accurate and most robust policy in our study (68% success, 54-61% under perturbations) and at least as good as Diffusion Policy at equal compute. Conversely, Diffusion Policy's apparent inference cost disappears with a 10-step DDIM sampler (212 ms per action chunk on a laptop GPU). We release code, configurations and per-episode results.

---


### 178. [HarnessTax: How Much Does the Harness Matter for Coding Agents?](https://arxiv.org/abs/2612.05657)

**<font color=#1a73e8>作者：</font>** Melissa Z. Pan, Shuo Yang, Negar Arabzadeh 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Every coding agent runs a model inside a $\mathit{harness}$, yet we lack a principled understanding of what the harness adds and which of its components matter. We present the first systematic study of how production coding-agent harnesses and their individual components affect cost and success rate, and examine where the harness adds cost and when it changes what a model can solve. We evaluate eight models in three production harnesses (Claude Code, Codex, Pi) on four benchmarks: SWE-bench Lite, Terminal-Bench 2.0 and 4.0, and Terminal-Bench Science 0.1. For a fixed model, the harness has little effect on success rate but a much larger effect on cost, which we call the harness tax. With Claude Fable 5 on Terminal-Bench 4.0, for example, Claude Code costs $2.1\times$ as much as Pi, with no statistically detectable gap in success rate. Pi, with only four tools, is on the cost-success Pareto frontier on every benchmark. Models also perform competitively outside their provider's harness, often at a lower cost. Much of the extra cost comes from the system prompt, tool definitions, and accumulated context that the harness re-sends with every model call, including definitions of tools the model never calls. Success rates rarely differ significantly across harnesses. When they do, part of the gap comes from system-level features such as handling large image inputs. We also modify five components one at a time to isolate the effects of harness design choices. Enabling subagents in Codex, for instance, increases the cost by $3.0\times$ on Terminal-Bench 2.0 without improving the success rate. HarnessTax is a step toward understanding how each harness component affects cost and success rate, and we hope it guides future research on what matters in a coding-agent harness.

---


### 179. [Trace-Aligned Diagnostics for Agentic AI Pipelines](https://arxiv.org/abs/2612.05659)

**<font color=#1a73e8>作者：</font>** Anastasios Koukas, Laura Maruster, Shaina Raza 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Agentic AI systems are increasingly deployed within complex pipelines, where failures often arise from interactions across reasoning steps, tool calls, and external environments. In such settings, understanding system behavior requires diagnostics grounded in execution traces rather than post-hoc, high-level explanations. To assess this requirement, we study trace-aligned diagnostics for monitoring and debugging agentic AI pipelines. Using the TRAIL benchmark, we implement a lightweight span-level model that identifies and localizes failures, and compare its performance to LLM-based baselines. Our results show that trace-aligned methods outperform LLM-based approaches (0.48 vs. 0.39 category F1 and 0.61 vs. 0.55 localization accuracy on GAIA) without suffering from context-length issues, highlighting the importance of execution-grounded analysis for trustworthy AI systems.

---


### 180. [A Legion of Unruly Robots! A Honeypot Audit of Generative AI Chatbot Services' Compliance with robots.txt](https://arxiv.org/abs/2612.05667)

**<font color=#1a73e8>作者：</font>** David Hartmann, Hadi Asghari, Bettina Berendt 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Generative AI chatbot services increasingly answer user prompts by retrieving and synthesising web content, intensifying tensions over the bots that scour the open web. In the absence of other low-barrier technical solutions, the Robots Exclusion Protocol (this http URL) remains the primary way for web publishers to grant or deny bots access to their content. This voluntary consent system is in crisis, yet prior evidence is largely observational, and to our knowledge no controlled audit of GenAI chatbot services' compliance exists. Moreover, providers now run separate pipelines for training data collection, search indexing, and prompt-time retrieval, so honouring a consent signal in one pipeline need not carry over to another. We ran a controlled honeypot audit of six chatbot services: we published 24 synthetic researcher profiles, each under one of four consent-signal settings, probed them daily through provider APIs for 120 days, and compared the responses with our server logs. Chatbot services do not all behave alike. Four of six providers largely honour consent signals present at publication, and when a restriction is lifted, several resume retrieval within days. One provider kept returning restricted content regardless. When consent is withdrawn, however, a case prior research has left unexplored, retrieval of already indexed content changes very little. Our server logs explain why: the agents that read the directive are often not the ones that fetch content to answer prompts. Consent can thus be given but not effectively withdrawn. We argue that this asymmetry matters for fairness and AI governance, as it places the burden of consent on content producers, who have the least technical leverage. We contribute a reusable honeypot method for auditing inference-time compliance.

---


### 181. [Heard but Not Spoken: Locating and Mitigating the Paralinguistic Bottleneck in Spoken Language Models with Warning-Elicited Preference Training](https://arxiv.org/abs/2612.05670)

**<font color=#1a73e8>作者：</font>** Hsiao-Ying Huang, Abdelrahman Mohamed, Hung-yi Lee  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Spoken language models (SLMs) struggle to produce paralinguistically appropriate responses in speech-to-speech interaction, but the source of these failures remains unclear. We examine three functional requirements in response generation --- perception, decision, and realization --- and find that paralinguistic attributes are linearly decodable from hidden states, but do not consistently guide appropriate response decisions. The Behavior-Warning prompting improves response content more than delivery, while attribute-related separation regarding speech realization diminishes toward the final speech-generation layers and is not reliably strengthened by prompting. We therefore propose Warning-Elicited Direct Preference Optimization, which uses the SLM's own guideline-elicited responses as preference supervision, enabling paralinguistic-aware single-pass generation without extra guidance. Our best variant improves overall win-rates against a fixed reference from 37.0% to 58.1% on SpeechParaling-Bench and from 33.2% to 53.6% on EchoMind, also surpassing its source two-pass prompting condition. Training further improves paralinguistic alignment and late-layer speech-channel separation while preserving general capability on VoiceBench.

---


### 182. [Beyond the Drafting Boundary: Bi-Grained Self-Speculative Decoding via Verifier-Aligned Draft Subnets](https://arxiv.org/abs/2612.05672)

**<font color=#1a73e8>作者：</font>** Xinxin Zhang, Pu Zhao, Cheng Ji 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> With the widespread deployment of large language models (LLMs) in long-sequence generation, the core optimization objective is shifting from solely improving model quality to balancing generation performance with autoregressive decoding efficiency. Existing self-speculative decoding methods address this challenge by reusing the target model as its own drafter; however, most designs rely on coarse-grained depth or module shortcuts, leaving substantial fine-grained computational redundancy on the draft side underutilized. To this end, we propose training-free bi-grained self-speculative decoding(Bi-SSD), a framework that achieves fine-grained optimization of draft-side computation by searching for verifier-aligned draft subnets within the unchanged target model. Specifically, we first perform analysis at both the block level and the MLP channel level to evaluate their impact on verifier acceptance rate and actual inference latency, based on which we construct draft subnets. Bi-SSD then jointly searches and materializes candidate draft subnets, determines whether to enable compensation based on validation set performance, and selects effective subnets according to the actual acceptance rate and inference speed observed during draft-verification processes. Finally, we introduce probe aware dynamic routing (PADR), which adaptively selects among candidate dynamic draft subnets, and integrates it with exact batched verification to improve inference throughput while preserving the output distribution of the target model. Experimental results demonstrate that Bi-SSD effectively reduces redundant computation on the draft side and improves practical inference throughput, achieving exact verification with the full target model without requiring additional training or introducing an independent draft model.

---


### 183. [Dream-Folding-Bench: Can Coding Agents Fold Proteins on Their Own?](https://arxiv.org/abs/2612.05675)

**<font color=#1a73e8>作者：</font>** Tong Zheng, Yanshuo Chen, Xidong Wu 等 16 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Over the past week, frontier AI labs and independent researchers have reported a series of results suggesting that general-purpose AI agents can draw on knowledge of proteins to perform tasks ranging from sequence understanding to protein design. These demonstrations leave a basic question open: how reliably can coding agents predict three-dimensional protein structures from amino acid sequences across a standardized set of targets? To answer this question, we introduce \textbf{Dream-Folding-Bench}, a benchmark that asks coding agents to predict all-atom structures under fixed time budgets without using auxiliary neural networks. We evaluate 12 frontier coding agents from Google, OpenAI, and Anthropic on CASP16 targets, with access to sequence and structure databases in the \emph{open-book} setting and without access to those databases in the \emph{closed-book} setting. The best agents, Fable 5.2, achieve a mean GDT\_TS of 56.9 in the open-book setting and 24.1 in the closed-book setting. With database access, agents approach AlphaFold~3 on targets with close structural templates, while their mean GDT\_TS falls below half of AlphaFold~3's on targets for which template search finds no match. We also find that the feedback from \textit{Rosetta} and the traditional force field barely outperforms random guessing when selecting the better of two attempts by the same agent during a session. Together, these results show that we have totally underestimated the power of coding agents on protein folding.

---


### 184. [Guará 0.8B: A Small Language Model for Brazilian Contexts](https://arxiv.org/abs/2612.05680)

**<font color=#1a73e8>作者：</font>** Wandemberg Gibaut, Pedro Augusto Luiz  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> We present Guará 0.8B, a small language model for Brazilian contexts obtained through continued pretraining and instruction tuning of Qwen3.5 0.8B Base. Its recipe combines a configured 50-million-token Aurora-PT adaptation stage with one billion serialized instruction tokens, balancing general assistance, reasoning, code, tool-oriented interaction, retrieval, structured output, and Brazilian examination contexts. The resulting text model contains 752 million parameters. We compare it with five compact instruction models using nine Portuguese-harness tasks and 44 tasks from a modified PoETa V2 execution, auditing 318 model-task artifacts. Guará achieves the highest observed ENEM and OAB accuracy and HateBR macro-F1 in the Portuguese harness among these comparators; documented examination-source overlap prevents interpreting the ENEM and OAB results as evidence of generalization to unseen questions. Modified-PoETa results extend the profile to code descriptions, reasoning, and proverbs. We document completed task coverage, dataset substitutions, output-scoring sensitivity, and corrected similarity scoring rather than treating the execution as an official leaderboard result. All six models use the modified PoETa protocol. The study presents a reproducible compact-model recipe and a task-dependent evaluation profile; documented examination-source overlap, absent ablations, and protocol differences limit causal and generalization claims.

---


### 185. [Safety-Critical Parameters in LLMs and MLLMs: Identification, Characterization, and Intervention](https://arxiv.org/abs/2612.05693)

**<font color=#1a73e8>作者：</font>** Zefeng Wu, Weiwei Qi, Wei Gu 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Recent studies have started to investigate internal safety-relevant components, such as safety-critical parameters and neurons, in large language models (LLMs) by gradient-based importance attribution to guide safety interventions. However, existing gradient-based methods have four limitations. First, they rely on gradients of generic training objectives, which measure discrepancies between model outputs and specific response patterns rather than directly measuring output safety. Second, they overlook parameter variations across layers and modules. Third, safety-critical parameters in multimodal large language models (MLLMs) remain underexplored. Furthermore, a single gradient is insufficient to reflect local parameter geometry. To address the first three limitations, we propose Multimodal Safety Index (MSI), which quantifies output safety using the expected safety value and develops estimators for its gradient and parameter variation magnitudes for importance attribution. To address the fourth limitation, we extend MSI to Neighborhood-Consensus Multimodal Safety Index (NC-MSI) by aggregating gradients across locally perturbed model states. Using NC-MSI, we identify distinct safety-critical parameter distributions in LLMs and MLLMs and propose two targeted intervention strategies: Safety Enhancement Tuning (SET) aligns unsafe models by updating only a few safety-critical parameters, preserving general capabilities. Safety-Preserving Adaptation (SPA) freezes critical parameters and adopts our optimizer, SafeAdamW, enabling aligned models to acquire new capabilities without significant safety degradation. Experiments across LLMs and MLLMs demonstrate that SET reduces the attack success rate of under-aligned models by over 70% in only 100 steps using 1% of parameters, whereas SPA limits safety degradation of aligned models to within 0.5% on average after 1,000 steps of fine-tuning.

---


### 186. [SVIPE: Sequentially Verified Prior Elicitation for Guaranteed Knowledge-Driven Bayesian Inference](https://arxiv.org/abs/2612.05696)

**<font color=#1a73e8>作者：</font>** Giulia Foroni, Olivier Humbert, Marco Lorenzi  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Prior elicitation from large language models offers a scalable alternative to expert driven Bayesian workflow, but no existing framework offers formal guarantees that elicited knowledge will not degrade downstream Bayesian inference. We introduce Sequentially Verified Prior Elicitation (SVIPE), an agentic framework in which a Querying Agent, an Expert Agent, and a Verifier Agent interact in a closed loop: each knowledge claim generated by the Expert Agent must pass a calibrated evidence threshold enforced by the Verifier before it can update the prior distribution. We prove that SVIPE terminates in finite steps, monotonically improves the elicitation objective, and yields a prior that provably reduces labeled sample complexity relative to an uninformative baseline, while ensuring robustness to erroneous inputs. Experiments on real-world survival analysis benchmarks in oncology and cardiovascular disease confirm these theoretical properties and demonstrate consistent gains over unverified elicitation baselines, particularly in the low-data regime where prior quality most directly governs posterior behavior. SVIPE provides the first formal framework for knowledge-driven Bayesian inference with reliability guarantees.

---


### 187. [A Survey for LLM Agent Trajectory Analysis: From Failure Attribution to Enhancement](https://arxiv.org/abs/2612.05702)

**<font color=#1a73e8>作者：</font>** Junjie Wang, Yawen Wang, Mengzhuo Chen 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language model (LLM) agents execute tasks autonomously through natural language reasoning, multi-agent collaboration, and tool integration. Their nondeterministic decisions and complex interactions can obscure the causes of failures in long execution trajectories, complicating diagnosis and repair. This survey reviews trajectory analysis for failure attribution and system enhancement in LLM agents. We examine 55 papers published between early 2025 and April 2026 across software engineering, artificial intelligence, and human-computer interaction. We organize the literature around five dimensions: failure taxonomy, failure attribution, system enhancement and optimization, trajectory monitoring and analysis tools, and datasets and benchmarks. The field has progressed from simple LLM prompting to causal inference, fine-tuned tracer models, and dynamic intervention, but step-level attribution accuracy remains limited and benchmarks still lack diversity. We identify four complementary taxonomic perspectives, four methodological paradigms for attribution, and three families of enhancement strategies. Our assessment of existing benchmarks highlights a shift toward full observability and annotation of unrecoverable failures. We outline how fault localization, program repair, and empirical methods from software engineering can help diagnose failures and improve LLM agents. We maintain a regularly updated collection of papers on LLM agent trajectory analysis at this https URL.

---


### 188. [A Measure of Cross-Modal Deviation: Quantifying Adherence to Cross-Modal Patterns in the Comparison of Multimodal Datasets](https://arxiv.org/abs/2612.05705)

**<font color=#1a73e8>作者：</font>** Mads Benjamin Nielsen, Daniel Skovgaard Rasmussen, Francesco De Luca 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Data science and statistics are increasingly shifting toward multimodal data, challenging fundamental procedures that rely on similarity or proximity measures. Quantifying how similar two multimodal datasets or subgroups are matters throughout information fusion, for example, in deciding whether sources can be pooled, monitoring multi-sensor streams for drift or degradation, and validating synthetic data. Existing approaches either treat modalities independently or depend on task-specific heuristics, and, to our knowledge, no general measure of inter-dataset cross-modal similarity exists. We introduce Cross-Modal Deviation (XMD), a measure based on Canonical Correlation Analysis (CCA). Features from off-the-shelf, modality-specific extractors are projected onto correlated components fitted on a reference dataset. Comparing the correlation structure of the reference with that of a query dataset under the same projections yields a measure of deviation from established cross-modal patterns, applicable to virtually any paired-modality datasets. We study the key properties of XMD and demonstrate it on tabular, image, text, video and time-series data by providing four example applications: (i) evaluating realistic multimodal synthetic data, (ii) detecting cross-modal drifts, (iii) assessing the consistency of LLM-generated free-text descriptions, and (iv) detecting lip-sync discrepancies, audio de-synchronisation and fabricated footage in speech recordings. XMD fills a gap in the literature where no suitable measure exists and offers complementary insight where tailored measures do, providing a principled and general tool for assessing cross-modal consistency between datasets.

---


### 189. [Remove, Compensate, Fold or Factorize? Benchmarking FFN Neuron Pruning in LLMs](https://arxiv.org/abs/2612.05711)

**<font color=#1a73e8>作者：</font>** Jose I. Mestre, Alberto Fernández-Hernández, Cristian Pérez-Corral 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Pruning feed-forward neurons yields smaller dense LLMs, but published results confound methods with models, budgets, calibration and recovery. We classify methods by neuron operation and benchmark 28 with public code, plus four controls, on six models, with authors' recipes and shared defaults. At equal feed-forward width, a least-squares refit of most selectors' kept neurons halves their mean zero-shot spread (15.1 to 7.8) and raises magnitude selection from below random to above refitted random, which still trails the best by 2.7-8.3 points on 7-8B models. For the best methods, MMLU degrades faster than zero-shot accuracy. Width pruning reduces batch-1 decode latency only with CUDA graphs.

---


### 190. [ARISE: Understanding Failure Modes and Improving the Performance of RLT in Practice](https://arxiv.org/abs/2612.05720)

**<font color=#1a73e8>作者：</font>** Junyu Lu, Jinwei Liu, Shichao Weng 等 15 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Online reinforcement learning (RL) can improve the diverse manipulation capabilities of pretrained vision-language-action (VLA) models, especially in millimeter-level precision alignment, but directly fine-tuning the full model online is expensive and can erode pretrained competence. RL Token (RLT) sidesteps this cost: it keeps the VLA frozen and learns a small actor-critic over a compact token readout of its features, raising success rates and execution speed after only a few hours of online practice. However, these improvements do not always materialize in practice: in our experiments, the public RLInf implementation of RLT can fail to learn at all, exhibiting failure modes such as Critic hacking and failed capability inheritance. We analyze how each failure arises in controlled experiments and propose Anchored Residual Improvement from Successful Experience (ARISE), a training recipe that prevents these failures and improves beyond RLInf-RLT. ARISE comprises five techniques---Split-Path Clipping, Critic LayerNorm, a Residual Actor, Success Anchors, and Chunk-Level gSDE. Across three precision-manipulation benchmarks, ARISE consistently outperforms RLInf-RLT---on Letter Ensemble it reaches 78% test success with 560 online episodes, fewer than half the 1,200 RLInf-RLT needs even with Critic LayerNorm (collapsing to 0% without it), and on RoboDojo Build Tower it reaches 74% success while RLInf-RLT's Actor remains at 0% despite a 60% frozen-VLA baseline.

---


### 191. [SensiDiff: Distilling Structured Text Comparison into Encoder Models](https://arxiv.org/abs/2612.05725)

**<font color=#1a73e8>作者：</font>** Jannis Vamvas, Michelle Wastl, Rico Sennrich  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Recent LLMs can compare and annotate different language versions of a text with high accuracy -- our evaluation shows that they can predict a diff-like data structure that visualizes differences between cross-lingual text versions. However, this process is too slow for real-time applications, which motivates distillation into a more efficient architecture. This paper presents a family of encoder models trained on LLM-annotated sentence pairs between English and 42 other languages. We first distill these annotations into the encoder, then fine-tune on in-domain labels. Experiments on two text domains show that this two-stage training improves downstream accuracy and enables cross-lingual transfer. Overall, the best encoder model reaches 86%-96% of the LLM teacher's accuracy. However, transfer between domains remains a challenge for encoder models.

---


### 192. [Second Opinions or Echoes? Measuring Shared Errors Across LLM Peer Review Stages](https://arxiv.org/abs/2612.05742)

**<font color=#1a73e8>作者：</font>** Yuxiang Wei, Sherry Ruan, Liwei Jiang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Peer review committees rely on independent reviewers to catch different weaknesses and correct one another. We test whether this holds for panels of up to eight LLM reviewers from different model families. Across 1,404 submissions to six machine learning conferences (2021-2025), we compare against recorded human judgments from four stages: independent review, rebuttal, discussion, and area chair decision. Individual LLM scores agree with human reviewers as well as other humans, with Kimi K3 the strongest. Surprisingly, eight LLMs score papers only as well as 2.4-3.0 human reviewers: even pooled, they miss 33-47% of human-raised weaknesses, and their scoring errors are two to four times as correlated as human reviewers'. Through rebuttal, discussion, and the area chair's decision, the reviewers move together and their shared errors persist. We test six remedies, such as diversifying models, highlighting missed weaknesses, and discouraging conformity. None restores independent judgment while improving panel scoring. While current AI paper reviews are useful for surfacing concerns, we caution against relying on full-cycle LLM panel review to score papers without a human in the loop. We release our review traces, code, and human annotations of the weaknesses LLM reviews miss.

---


### 193. [Deciding before AI advice: Greater perceived ownership, no later advantage in health-claim verification](https://arxiv.org/abs/2612.05758)

**<font color=#1a73e8>作者：</font>** Christoph Trattner, Tobias Jovial Wessel, Yelyzaveta Lysova 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Asking people to judge for themselves before they see an AI answer is a common proposal for keeping users in control of AI-assisted decisions. We tested whether this sequence also leaves people better able to judge without the AI afterwards. In a two-session online experiment on health-claim verification, 552 participants practised ten claims with one of three interfaces: an AI answer shown before their judgement (answer-first), the same answer shown only after they had examined the evidence and committed to a judgement (evidence-first), or the same task without AI (source practice). About eight days later, 474 of them judged sixteen new claims from evidence cards without an AI answer. Evidence-first participants agreed more strongly that they had formed their own judgement, and also that they had gone along with the assistant when unsure. They were not more accurate a week later: 67.2\% of their judgements were correct, against 70.0\% after answer-first and 68.4\% after the source practice baseline (evidence-first versus answer-first: OR=0.791, 95\%-CI [0.624, 1.002], $p=.052). The data do not support a delayed advantage of evidence-first. The assistant was scripted and always correct and practice was brief, so the result concerns the interaction sequence, not fallible LLM advice or long-term use. We conclude that agency-preserving interfaces need to be evaluated on three separate outcomes: what the interface makes users do, what users report, and what they can do afterwards.

---


### 194. [VALAA: Learning When to Trust Annotations in LLM-based Active Learning for Information Extraction](https://arxiv.org/abs/2612.05780)

**<font color=#1a73e8>作者：</font>** Salim Abdou Daoura, Sondes Bannour Souihi, Romaric Besançon 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Collecting high-quality labeled data remains a major bottleneck in training supervised NLP models. LLM-based Active Learning (AL) offers a promising approach to this problem by reducing the need for human annotation. However, noisy labels generated by LLMs often limit performance gains, particularly on challenging tasks such as sequence labeling. To address this issue, we introduce VALAA, a novel framework that helps select informative and reliable annotations and mitigate label noise. We further propose an in-depth analysis of the noise introduced by LLM annotations and show that VALAA effectively reduces the different types of noise. We demonstrate that our framework outperforms previous LLM-based AL frameworks with a large-scale evaluation across two information extraction tasks, Named Entity Recognition and Event Detection, on four datasets and for three open-weight LLMs.

---


### 195. [The True Teacher Is Data: Matching Diffusion Rollouts to Data Distributions](https://arxiv.org/abs/2612.05783)

**<font color=#1a73e8>作者：</font>** Zeyu Jiang, Lai Man Po, Yuying Hao 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Diffusion post-training typically relies on teacher scores or intermediate predictions, which are inaccessible for black-box generators and constrain the student to the teacher's distribution. Direct fine-tuning supervises forward-noised data, leaving the model's sampling states unsupervised. We propose Data-aligned Rollout Distribution Matching (DaRo), with supervision signals derived solely from target images. DaRo constructs a distribution corridor by matching rollout-state distributions at each step to those of target images noised to the same level. It measures energy distance between token feature distributions from a frozen visual encoder to encourage mode coverage. Each loss updates only the step that produced the corresponding state, avoiding backpropagation through the full rollout. Across Qwen-Image, Z-Image and HunyuanImage-3.0, DaRo consistently improves image quality over teacher-based and reward-based post-training baselines, shifts the output distribution toward the target data, and preserves substantially more sample diversity than existing few-step models. The code and project page are available at: this https URL

---


### 196. [Learning Task Completion: Unified Training for VLA and Egocentric Video](https://arxiv.org/abs/2612.05789)

**<font color=#1a73e8>作者：</font>** Binjie Zhang, Mike Zheng Shou  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-language-action (VLA) policies and streaming egocentric video models must track task progress when recurring visual scenes correspond to different stages of completion. Under this visual-progress aliasing, robotic policies often grasp again after finishing every subgoal (over-acting) or halt one step short (premature stopping), while online video models miss sequential order errors. To address both failure modes, we propose CREST (Completion-Guided Representation and Event Supervision for Training), a unified training framework built on two core designs. First, Completion-Aligned Action Supervision (Action Alignment) turns verified training completions into explicit stopping targets and shorter goal-conditioned prefixes. Second, Event-Progress Memory Supervision (Event Supervision) trains causal memory on cumulative completed event counts via a lightweight training-only Event Probe alongside failed-attempt counterexamples and our Event-Segmented Memory (ESM). Removing the Event Probe after training adds zero inference parameters and zero floating-point operations (FLOPs) to the deployed backbone and task head. Across four robotic memory backbones, three rounds of pretrained VLA adaptation, and two egocentric mistake-detection benchmarks spanning CaptainCook4D and HoloAssist, CREST improves manipulation success, long-horizon video ranking, probability calibration, and non-counting spatial tasks.

---


### 197. [Words or Contexts? What Word-Level Labels Built from Surprisal Trajectories Measure](https://arxiv.org/abs/2612.05791)

**<font color=#1a73e8>作者：</font>** Nazanin Shafiabadi, Guillaume Wisniewski  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Studies of how language models learn words often follow the surprisal of individual words across training and summarise each trajectory by a slope, a final level or a category. We show that such summaries often reflect the contexts sampled for a word more than the word itself. Most words are rare, so their means rest on few contexts and separate words poorly; once surprisal is split into a word-specific and a context-specific term, its measured trend owes little to the first; and in a published set of word categories, nearly all the words placed in atypical categories rest on fewer than five contexts, and they change when the mask positions are drawn again. We recommend reporting, before interpreting differences between words, the between-word reliability of a summary, its word-specific and context-specific terms separately and, for categorical labels, their agreement across independent draws of contexts.

---


### 198. [Beyond Joint Angles: Exploring Structured Kinematic Representations for LLM-Based Motion Understanding](https://arxiv.org/abs/2612.05802)

**<font color=#1a73e8>作者：</font>** Xiangxin Cheng, Yue Wang, Hongyu Zhou 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Effective human motion understanding with large language models (LLMs) requires representations that capture meaningful kinematic information in textual form. Existing Structured Motion Descriptions (SMD) primarily describe individual joint-angle changes and global movement, leaving open how multi-joint relationships and temporal organization contribute to motion understanding. Inspired by biomechanics, we investigate three complementary kinematic representations: inter-joint coordination, shared motion phases with regional activity, and proximal-distal chain relations. Under a common LoRA adaptation protocol using Qwen2.5-7B-Instruct, we evaluate eight representation configurations that vary information content, token budget, and record organization across 926 test questions covering 321 motions from BABEL-QA and HuMMan-QA.
In an exploratory analysis of 230 body-part questions, all seven variants outperform the Compact SMD baseline. Joint Phases achieves the largest improvement, increasing accuracy from 66.09% to 75.22% (unadjusted 95% motion-cluster bootstrap CI for the difference: 4.37-14.09 percentage points), with gains on both datasets. Notably, 16 of the 21 net additional correct answers concern body-part involvement before or after a reference event. Action and direction accuracy show no consistent improvement across representations. These findings highlight the importance of aligning kinematic representation design with the semantic and temporal information requirements of motion understanding tasks.

---


### 199. [Lens-MoRE: Unified Image Generation and Editing with Sparse-to-Dense Post-Training](https://arxiv.org/abs/2612.05807)

**<font color=#1a73e8>作者：</font>** Qinhong Yang, Yanchen Dong, Xiuyu Wu 等 16 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We present Lens-MoRE, a 4B model for unified text-to-image (T2I) generation and instruction-based editing within a single model. Building upon the pretrained Lens T2I model, we construct Lens-Edit-200M with 203M editing pairs and develop Lens-1.5-Base through continual pretraining and supervised fine-tuning. To further enhance both generation and editing, we investigate unified post-training, which remains challenging due to conflicting optimization objectives within shared parameters. Existing post-training approaches struggle to balance these relationships: joint multi-task reinforcement learning (RL) may suffer from optimization interference, whereas independently trained experts followed by on-policy distillation (OPD) overlook cross-task synergies during specialization and may introduce conflicting supervision during consolidation. To address these limitations, we propose a unified post-training framework combining mixture-of-experts negative-aware fine-tuning (MoE-NFT) and MoE-guided on-policy distillation (MoRE-OPD). MoE-NFT jointly optimizes an always-active shared expert and sparsely activated private experts under unified multi-dimensional rewards. Its learned condition-aware gates compose expert updates within one teacher, providing input-dependent velocity supervision. MoRE-OPD queries this frozen routed teacher on student-generated states and consolidates its capabilities into a single dense model through velocity matching, with base-referenced extrapolation refining the target. Experiments across six T2I and editing benchmarks demonstrate the effectiveness of the complete framework while retaining single-model inference without expert routing.

---


### 200. [Vocabulary Adaptation for Modeling Cross-Lingual Transfer in Second Language Models](https://arxiv.org/abs/2612.05816)

**<font color=#1a73e8>作者：</font>** Zhuojing Huang, Miyu Oba, Lisa Beinborn  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> A central phenomenon in second language acquisition is cross-lingual transfer: knowledge from a learner's first language (L1) influences their acquisition and online processing of a second language (L2). Transfer effects are particularly noticeable on the lexical level. However, current approaches to modeling second language acquisition typically treat vocabulary construction as a default design rather than a factor that actively shapes cross-lingual transfer. In this work, we compare different conditions for introducing L2 vocabulary into the existing L1 representation space. We evaluate their impact on both the morphosyntactic proficiency of L2 models and the extent to which model surprisal predicts eye-tracking measures from human L2 readers. While previous work commonly adopts a shared bilingual vocabulary before L1 training, we show that introducing the bilingual vocabulary after L1 acquisition is crucial for capturing cross-lingual transfer and provides a better account of variation in human L2 reading behavior.

---


> [!TIP]
> 当前位于：**151-200**（第 4/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | **151-200** | [201-250](./part-05.md) | [251-274](./part-06.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
