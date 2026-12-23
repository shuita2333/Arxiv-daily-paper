# 🧠 大模型相关研究 | 2026年12月24日

> 本类共 **261** 篇论文：已确认 **241** 篇，待复核 **20** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**251-261**（第 6/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | **251-261**

---

### 251. [Visual Memory as Evidence: Persistent Task-State Reasoning in World-Action Models](https://arxiv.org/abs/2612.36341)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Junjie Gao, Zixuan Zhang, Zhonghua Wu 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video-pretrained World-Action Models (WAMs) leverage learned visual dynamics for robotic control, while recent memory-augmented approaches extend their access to interaction history through visual memory. However, preserving historical observations does not explicitly ensure the persistent maintenance and updating of instruction-relevant task states. Historical observations provide evidence of what happened, but subsequent actions depend on what that evidence implies for the evolving task state. This motivates integrating new evidence with previously maintained task information across successive control requests. To this end, we propose State-WAM, which complements visual memory with a Recurrent State Reasoner (RSR) for persistent task-state reasoning. State-WAM retains a sampling-based visual KV cache while extracting instruction-grounded evidence from history-conditioned Video DiT features. Guided by structured task-state supervision, recurrent states integrate this evidence across interactions and modulate the Action DiT, complementing visual history with persistent task-state information for action generation. On RoboMME, State-WAM achieves 53.75% overall success, outperforming the strongest WAM baseline RTP (48.63%). Removing the recurrent task-state pathway reduces success to 41.58%, demonstrating its benefit beyond visual memory alone. It further achieves a mean success rate of 61.7% across four real-world tasks, demonstrating superior performance in practical robotic manipulation.

---


### 252. [CHIRP: Action-Stream Watermarking for Vision-Language-Action Policy Provenance](https://arxiv.org/abs/2612.36473)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Yudong Gao, Qingyue Wang, Yuanyuan Yuan 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> When a robot execution is disputed, an auditor may need to determine which endpoint or device issued its commands. Existing robot watermarks often require access to policy weights or a particular stochastic sampler. We present CHIRP, an action-stream watermark for deterministic and stochastic vision-language-action (VLA) policies. A trusted endpoint or device adds a low-amplitude chirp after action decoding. Closed-loop calibration identifies a frequency band in which embedding preserves task performance but sustained attenuation impairs control. A deployment key and a fresh episode nonce determine the chirp for each execution. An auditor can verify the claimed source from action logs, recorded end-effector motion, or fixed-view video. We evaluate CHIRP on seven policies spanning five action-generation families, with hardware tests on two physical robots. On each arm, the registered key ranked first among 201 candidates on the marked log. In our OpenVLA experiments, the tested causal removal settings that suppressed verification retained at most 4% task success.

---


### 253. [CMM-Adapter: Cross-Modal Mixture of Adapters for RGB-X Semantic Segmentation](https://arxiv.org/abs/2612.36613)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Jinpeng Chen, Lingfeng Wang, Weiqing Min 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> RGB-X semantic segmentation addresses the limitation of RGB-only methods under adverse conditions by incorporating complementary modalities. Adapter-based methods emerge as a compelling solution to RGB-X semantic segmentation. However, existing cross-modal interactive adapters, constrained by fixed interaction strategies, struggle to adaptively capture complementary features across modalities. In this paper, we propose Cross-Modal Mixture of Adapters (CMM-Adapter), a parameter-efficient adaptation framework for RGB-X segmentation. Inspired by Mixture of Experts, CMM-Adapter maintains a pool of lightweight adapters and employs modality-specific routing mechanisms that adaptively select experts to enable bidirectional cross-modal enhancement. Furthermore, recognizing that the relative advantages of different modalities vary spatially, we introduce a local routing network that performs region-specific expert selection, enabling fine-grained fusion with local dependencies. CMM-Adapter achieves state-of-the-art or competitive performance on a wide range of multimodal semantic segmentation datasets. Our code is available at this https URL

---


### 254. [UniColorEdit: Unified Image Color Editing with Task-Routed Experts and Color-Aware Policy Optimization](https://arxiv.org/abs/2612.36704)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Zhongyuan Zhang, Chenxi Xia, Zeyu Liu 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Photographic color grading plays a crucial role in visual aesthetics and stylistic expression, yet achieving professional-quality results requires substantial editing expertise. Recent diffusion models have made color editing more accessible through instruction-based color retouching and reference-based color transfer. However, these tasks are typically addressed separately, while naive joint training may introduce cross-task interference. To address these challenges, we propose UniColorEdit, a unified image editing framework built on a shared diffusion transformer (DiT) for both tasks. Specifically, we introduce Task-Routed Experts (TRE), combining shared expert to learn transferable color priors with task-specific experts to capture distinct editing behaviors, enabling cross-task knowledge sharing while mitigating interference during supervised fine-tuning (SFT). Furthermore, we propose a color-aware extension of Group Relative Policy Optimization (GRPO), termed Color-GRPO, which constructs controlled color contrasts in a calibrated latent color subspace and assigns separate advantage estimates to color-related and residual directions. This enables targeted color optimization, improving color fidelity and perceptual quality while enhancing alignment with human preferences. We also construct UniColor-300K, a large-scale training dataset, and introduce UniColorEval-2K, a benchmark covering both tasks. Extensive experiments demonstrate that UniColorEdit achieves state-of-the-art overall performance across instruction-based color retouching and reference-based color transfer. Both datasets will be publicly released to facilitate future research.

---


### 255. [GUST: Graph-Guided Continual Adaptation of Weather and Climate Foundation Models](https://arxiv.org/abs/2612.36999)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Qisheng Xu, Liyuan Wang, Kanglei Zhou 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Weather and climate foundation models must accommodate evolving prediction needs, yet existing adaptation typically assumes a static lifecycle in which each task is learned independently from the same pretrained checkpoint. We systematically investigate continual learning (CL) under sequential access to task data across three settings: variable CL expands atmospheric targets, regional CL extends geographical coverage, and climate-projection CL introduces new response objectives. We find that forgetting is strongly scenario-dependent. Direct sequential adaptation remains effective under compatible task shifts but severely degrades earlier capabilities when prediction objectives change. Cross-task transfer is also uneven and directional. Motivated by these findings, we propose Graph-guided Update Selection and Transfer (\textbf{GUST}), which stores acquired knowledge in frozen low-rank adapters and selectively composes their updates through a temporally ordered task graph guided by structured relations, learned task geometry, and online transfer feedback. GUST achieves the strongest overall acquisition-retention trade-off among CL methods. In variable CL, it obtains an average relative wRMSE of 1.10 and reduces relative forgetting from 39.55\% to 9.67\%. In regional CL, it achieves a relative wRMSE of 1.04 and a mean 6.03\% relative wRMSE increase across the five previously acquired regions. In climate-projection CL, it achieves the lowest oracle-normalized error among continual-learning methods on all four metrics. These results identify when dedicated CL is necessary and provide an effective avenue for long-term evolution of weather and climate foundation models.

---


### 256. [Efficient Adaptation of EEG Foundation Models: Exact Subspace Bayes and Calibrated Fusion](https://arxiv.org/abs/2612.37154)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Sergey Musienko  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Pretrained EEG foundation models (FMs) emit high-dimensional, multi-token features (d in [192, 107,008]), yet cross-session few-shot adaptation exposes three failures: unfloored covariance priors collapse on ill-conditioned spectra, global token averaging erases electrode topography, and fixed-penalty linear probes miscalibrate under session shift while dense covariance heads need 1-87 GB RAM. We resolve these for frozen embeddings and small budgets without backpropagation.
First, under isotropic zero-mean NIW priors, full d-dim Bayesian LDA (kappa_0 tuning, Student-t scoring, incremental updates, Bartlett sampling) reduces losslessly via reduced QR to O(rd) memory (r<=n). Parity holds to <=1.08e-12 up to d=2,048; d=107,008 fits in 181.6 ms and 49.04 MB vs 87.36 GB dense. Capped-rank streaming (r_max=64) approximates this, cutting basis memory 6.7x (37.12->5.50 MB) while lowering ECE.
Second, temporal averaging (patch_mean) lifts 40-shot MI on 34/34 subjects (+6.90-7.49 pp), beats flattened QR-LDA_cv and PCA, and outperforms untuned 10-epoch BaLoRA plus tuned LoRA/full fine-tuning with linear heads on BNCI2014-001 (n=9); a QR-LDA_cv head recovers +7.6-9.8 pp. Across 34 MI subjects, NimbusLDA beats CV+temp-scaled LogReg on NeuroRVQ (+1.90 pp, p=0.00030, 8.8x faster) and matches its calibration on CBraMod.
Third, across 53 subjects and 6 FM backbones (UBM, REVE, BIOT, LaBraM, NeuroRVQ, CBraMod; 8 checkpoints), 8-30 Hz TS/CSP still lead narrowband MI while FMs win Sleep-EDF. Posterior-level fusion beats both: triple scaled PoE (TS+NeuroRVQ+CBraMod) improves over TS on 4/4 corpora (0.7462->0.7727, +2.65 pp, p=0.00095). We add risk-controlled abstention (RCPS-UCB, not safety certification), OODGuard perturbation detection, and physical bad-channel removal (+4.71-6.25 pp).

---


### 257. [Mi:dm K 3.0 Pro: From Intelligence to Action - Efficient AI for Korean Enterprises](https://arxiv.org/abs/2612.37199)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** AX Future Technology Institute  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> KT develops Mi:dm K 3.0 Pro as a foundation model for solving complex problems and carrying out practical tasks in Korean. Building on Mi:dm K 2.5 Pro, released in March 2026, we revise the model architecture, training data, training methods, and inference stack. We focus on domain-specific knowledge in Korean, reasoning on difficult problems, long-context understanding, and agentic capabilities. With a context window of up to 256K tokens and access to a range of tools, the model substantially improves on its predecessor in tasks such as document analysis, document generation, and software development. A hybrid mixture of experts (MoE) architecture, adjustable reasoning effort, and serving optimizations help control operating costs while maintaining high performance. We also emphasize safety and reliability for enterprise use. Our goal is to help customers complete tasks that extend beyond question answering, improve productivity, and create new business value. Mi:dm K 3.0 Pro is available via API through KT Token Factory (this https URL) and OpenRouter (this https URL).

---


### 258. [LatentTrack: Structured Latent Reasoning for Embodied Visual Tracking](https://arxiv.org/abs/2612.37273)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Yuan Tang, Kaiwen Zhang, Chonglin Sun 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> In embodied visual tracking (EVT), robots reason over scenes, target history, and actions to follow a language-specified person amid occlusions and distractors. Textual chain-of-thought (CoT) supports such reasoning at a decoding cost; compact localization or target-selection outputs lack intermediate semantic supervision. We present LatentTrack, a structured latent CoT framework that represents scene analysis, history summary, tracking progress, and action reasoning with four role-specific latents. Given a target description and RGB observations, LatentTrack sequentially predicts and feeds back latents to generate trajectories without intermediate text. To train the model, we propose a two-stage strategy that learns a latent read/write interface before jointly optimizing role-wise semantic alignment and trajectory prediction with CoT supervision. We further introduce LaT-Bench, built from 3DGS reconstructions to evaluate tracking capabilities in real outdoor scenes. With monocular input, LatentTrack achieves SOTA tracking rates (TR) on indoor benchmark EVT-Bench and SOTA success rates (SR) and TR on outdoor benchmark LaT-Bench. Even with a 0.8B backbone, LatentTrack surpasses several 4B--8B baselines in SR and TR on both benchmarks.

---


### 259. [Foundation Models and Natural Benchmarks for Image Vertical Federated Learning: When Is One Upload Enough?](https://arxiv.org/abs/2612.37342)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Xavier Desprez, Oudom Kem  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Few public image datasets are naturally partitioned across parties, so image vertical federated learning (VFL) methods are mostly evaluated on synthetic splits of centralized datasets. Such splits can make parties strongly complementary: on CIFAR-100, four quadrants give 17 to 22 accuracy points more than one with frozen encoders. We curate three natural benchmarks from existing datasets, in which parties hold different observations of each entity (satellite revisits, two satellite sensors, and a clinical and a dermoscopic photograph of each skin lesion). Their parties are far less complementary. On these benchmarks, we compare the main VFL methods with FedOnce-FM, in which each party uploads frozen features of a public foundation model once. No tested method without a foundation encoder beats it on the primary metric; on VertiBench Satellite, it leads the reproduced split learning by 4.3 accuracy points. Adapting the foundation encoder by split learning, about a thousand messages with every party online, brought at most a small gain on the satellite benchmarks (under 2 points on VertiBench Satellite, uncertain on WorldStrat). On dermatology, where it helped, parties that adapted their encoders locally without labels before a single upload came within 1 point of it in an exploratory variant. Image VFL methods should therefore be judged on natural views, against one upload of frozen or locally adapted features.

---


### 260. [BioSerenity-H1: Pretraining EEG Foundation Models with Entropy-Based Deep Clustering](https://arxiv.org/abs/2612.37439)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Antoine Honoré, Mohamed Rahmouni, Samuel Graepler 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Foundation models pretrained without labels on large EEG corpora promise representations that transfer to clinical tasks, where labeled recordings are scarce. Most of them are pretrained by masked reconstruction, which gives no explicit control over the structure of their embedding space. We introduce BioSerenity-H1, a family of EEG foundation models that adds an entropy-based clustering regularizer of the embeddings to masked reconstruction. The clustering loss treats each embedding as cluster assignment logits. It lowers the entropy of each assignment and raises the entropy of their batch mean. We pretrain four model sizes, from 7.1M to 109.2M parameters, on up to 36k hours of clinical and sleep EEG. The clustering loss is compared with an effective-rank regularizer and with reconstruction alone. Both regularizers raise the effective rank for a few percent of the compute cost. The clustering loss reorganizes the embedding space into many small, tight groups. It keeps more of the spectral content of the patches than the effective-rank regularizer. Probing on 13 downstream tasks shows that a regularized backbone is the best at every size. The gain of the clustering loss over reconstruction alone grows with model size, up to +0.024 AUPRC for our largest model. On 20 tasks of the NeuralBench benchmark, with its leaderboard protocol, our largest model has the best average rank of 19 models (4.8, against 5.5 for LaBraM). On the 7 clinical tasks, it is second to BioSerenity-E1. It ranks first on sleep staging.

---


### 261. [Evidence Grounding Without the Global Caution Shortcut](https://arxiv.org/abs/2612.37616)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Leiyue Chen, Hailun Xu, Kun Xu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Teaching models to answer with evidence and abstain without it should be simple, yet supervised fine-tuning (SFT) on minimal pairs still leaves them refusing answerables while missing omissions. Across three 7B backbones, we trace this to a global caution shortcut in cross-entropy (CE) from shared-context gradients; within-pair ranking cancels it by scattering question baselines.
We introduce WITNESS, factoring step-0 likelihood to preserve answer learning while replacing the pointwise gate with counterfactual and cross-question pooling at $1\times$ memory. Across three seeds against calibrated CE (plus Seed-42 DPO, GRPO, probes, full-FT, and 14B), WITNESS cuts multi-hop refusals $5$--$9\times$ and lifts low-FPR recall (Daily-Unk TPR@5% $35.3\% \to 50.6\%$; 7:1 MuSiQue $+8.2$ pp), trading $0.7$--$1.2$ pp AUROC ($6.3$--$6.5$ pp TPR@10%) on 1:1 SQuAD 2.0 before tying at 15:1.

---


> [!TIP]
> 当前位于：**251-261**（第 6/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | **251-261**

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
