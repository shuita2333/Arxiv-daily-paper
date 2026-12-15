# 🧠 大模型相关研究 | 2026年12月16日

> 本类共 **486** 篇论文：已确认 **455** 篇，待复核 **31** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**451-486**（第 10/10 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | **451-486**

---

### 451. [BigRabbit: Concurrent Local MoE Serving with Dynamic Right-Sized Batching](https://arxiv.org/abs/2612.22935)

**<font color=#1a73e8>作者：</font>** Nengneng Yu, Peiqing Chen, Yuchen You 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Self-hosted mixture-of-experts (MoE) models on consumer GPUs increasingly serve concurrent users and parallel agents. Because their weights exceed GPU memory, local engines keep only an expert cache on the GPU, where it competes with request state for memory. Decode throughput therefore peaks at an interior batch size that shrinks as contexts grow, and existing engines miss it: serial execution forfeits up to 6.35x decode throughput, and datacenter-style continuous batching loses up to 1.86x. We present BigRabbit, an offloaded MoE serving engine that keeps the batch right-sized throughout serving. BigRabbit rests on three ideas: (1) a performance model that predicts expert misses from only two workload parameters and provably has a unique optimal batch size; (2) an online learner that tracks this optimum, which we prove approximates an offline clairvoyant schedule without knowing future arrivals or output lengths; and (3) a CUDA virtual-memory pool that moves GPU memory between request state and the expert cache without copying, with surplus requests paused to host memory instead of recomputed. Across three consumer GPUs and MoE models from 35B to 320B parameters, BigRabbit averages 1.4% more decode time than an offline schedule that knows request lengths in advance, delivers up to 1.75x the decode throughput of Strata, the fastest open-source baseline, and completes a multi-agent build 1.13x faster than tuned Strata and up to 6.58x faster than other local engines.

---


### 452. [The Metacognitive Anatomy of Multi-Turn Failures in LLMs](https://arxiv.org/abs/2612.22939)

**<font color=#1a73e8>作者：</font>** Gabrielle Kaili-May Liu, Ben Bogin, Shawn Xu 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Multi-turn (MT) interactions are central to real-world LLM deployment, yet leading models continue to exhibit MT failures such as loss of context, self-contradiction, and failure to adapt. Such failures are increasingly linked to _metacognitive_ deficiencies such as poor calibration or faulty self-assessment of reasoning efficacy. However, how well LLMs monitor their own behavior across turns, and how such monitoring relates to the occurrence of MT failures, remains poorly understood. Existing diagnoses primarily rely on anecdotal or text-based analyses, revealing little about when or why such issues emerge. We present the first systematic study of how behavioral and internal signatures of metacognition and MT failures manifest and co-evolve across conversational trajectories. Adapting from established paradigms in psychology, we elicit 8 types of metacognitive judgments from LLMs in MT contexts, and relate these to models' internal representations and to the onset of specific MT failure modes. Across several models and MT tasks spanning 10+ domains, we find that: (a) LLMs' metacognitive judgments are weak and domain-bound from the very first turn, although the outcomes they concern can be linearly decoded from pre-judgment hidden states. Only a small fraction of this signal lies along directions models verbalize, suggesting a bottleneck in expression rather than an absence of monitoring-relevant information. (b) MT failure modes are likewise linearly decodable within domains, and their verbalizable signatures accumulate across post-failure turns. (c) MT failures can be preceded by degradation of the verbalizable metacognitive signal, though such coupling is failure mode-specific. Together, our findings challenge the sufficiency of behavioral evaluation for understanding MT failures and LLM metacognition, and identify internal geometries that present promising targets for improving both.

---


### 453. [Track Action Model: Repurposing a 3D Point Tracker as a Generalizable Manipulation Policy](https://arxiv.org/abs/2612.22942)

**<font color=#1a73e8>作者：</font>** Jini Yang, Chenglin Cui, Seungryong Kim 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We present Track Action Model (TAM), which repurposes a pretrained video-diffusion 3D point tracker into a manipulation policy. From a single RGB-D observation and an instruction, TAM forecasts dense 3D scene motion anchored to the initial scene, and its action head reads these motion latents at task-relevant points to predict a complete sequence of robot poses and gripper commands. Trained only on synthetic data, TAM transfers zero-shot to real-world tasks with occlusion, distractors, and pouring, outperforming a video-generation pipeline and a simulation-trained VLM-based policy. With ten demonstrations, it learns new tasks and adapts to layouts where all baselines fail. Keeping dense track supervision during action learning improves both forecasting accuracy and task success.

---


### 454. [Just-in-Time Worlds: An Agentic World Model That Grows Where You Go](https://arxiv.org/abs/2612.22951)

**<font color=#1a73e8>作者：</font>** Canyu Zhao, Xunzhi Xiang, Zhu Yu 等 13 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We aim for a world that is not authored in advance but grows wherever the user goes. Such a just-in-time world must create new regions before the user arrives, respond to interactions, and keep evolving outside the current view. Video models generate realistic detail but keep no explicit world state to preserve such changes, whereas coding agents can build and update explicit worlds but cannot practically model every surface and motion in real time. Combining the two requires an interface that agents can construct fast enough to stay ahead of the user and video models can learn from, yet existing proxies such as coarse meshes are slow to build online and costly to pair with real videos for training. Our key insight is that agents only need to specify object-level spatial intent, leaving detailed geometry, appearance, and motion to video priors. Based on this insight, we propose JiT-World, an agentic world model that connects coding agents and a streaming video model through 2D boxes. Agents build 3D boxes and programs for NPCs on demand, and a world engine executes them and projects the boxes into 2D under the user's camera. The video model generates each clip from these 2D boxes together with past clips retrieved by camera pose. Because 2D boxes can be tracked from in-the-wild videos, the video model learns this without expensive 3D annotations or scene reconstruction. Experiments show that JiT-World brings on-demand world construction, persistent user and NPC interaction, and out-of-sight dynamics into one continuously explorable world, which neither video models nor coding agents achieve alone. By delegating world construction and behavior to coding agents and visual realization to video models, JiT-World can directly benefit from future progress in both, with stronger agents building richer and more interactive worlds and stronger video models rendering them more realistically.

---


### 455. [Silent Completion: What Language Models Do with Unstated Physical Premises](https://arxiv.org/abs/2612.22952)

**<font color=#1a73e8>作者：</font>** Arkan Kautsar, Shibo Jin  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Physics problems often leave standard idealisations unstated, such as a frictionless ramp or a uniform rod, and a solver can match the reference key simply by filling in the usual convention. Final-answer grading cannot see that choice. We study this silent completion across four frontier language models by pairing each physics problem with two single-edit versions: one that deletes a physical premise and one that injects a physical contradiction. Across all four models, solvers catch nearly every contradiction yet leave deleted premises largely unflagged, even on open gaps that textbook conventions do not settle. Asking solvers to compare two explicit readings restores gap flagging without raising false alarms, and flagging drops away when the alternative reading does not change the physical answer. Asking models to state their assumptions before solving has a different effect: it makes the adopted premise visible in worked solutions far more often, yet raises false alarms on intact problems and does not improve gap detection. Recording assumption disclosure and gap flags alongside accuracy lets physics benchmarks see which physical choices a model makes, instead of grading only whether it shares an unstated convention.

---


## ⚠️ 待复核论文

> 以下论文保留内部待复核标记，并统一放在大模型章节末尾。

### 456. [Surya 2.0: Beyond 3 Million Tokens - A Multimodal Foundation Model for Full Resolution Heliophysics](https://arxiv.org/abs/2612.19091)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Sujit Roy, Johannes Schmude, Ata Akbari Asanjan 等 16 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Context length remains a fundamental bottleneck for vision foundation models operating on high-resolution imagery. Current architectures rarely exceed 1M tokens, forcing practitioners to downsample inputs at the cost of fine-grained spatial information. This limitation is particularly acute in heliophysics, where satellite instruments record full-disk solar observations at native $4096 \times 4096$ resolution across $13$ channels, and downsampling discards the small-scale magnetic structures and localized dynamics critical to understanding solar phenomena. In this work, we present the first vision foundation model for heliophysics trained at native 4K resolution on approximately $15$ years of multimodal solar data ($257$ TB) spanning eight extreme ultraviolet channels and five magnetic field and velocity products from the Solar Dynamics Observatory (SDO). We adapt MultiMAE with a dual-view formulation: $25\%$ of tokens are observed directly, while the remaining $75\%$ are replaced with fixed Gaussian random Fourier projections that act as structured non-invertible frequency views of the masked content. Using two-way parallelism with FP8 mixed precision, we scale the attended sequence to $>3$ million tokens at $8 \times 8$ patch size, a $3\times$ advance over prior work, and demonstrate strong scaling efficiency up to $1024$ GPUs across five hardware configurations (pretraining itself uses $128$ GPUs), with an architecture capable of processing sequences exceeding $10$M tokens. The learned representations achieve strong zero-shot reconstruction across masking ratios up to $90\%$ and full missing-modality scenarios. On four SuryaBench downstream tasks (active region segmentation, flare forecasting, EVE irradiance, and solar wind) with a frozen encoder, one input channel and $10\%$ of the labels, we achieve the best mean on every metric against existing baselines.

---


### 457. [Same Glass, Different Risk: Scanner Shift Destabilises Foundation-Model Survival Risk Groups](https://arxiv.org/abs/2612.19138)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Sandeep Manandhar, Ajay Rajaraman Subramanian, Julia Liu 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A patient's prognostic risk group should not depend on which scanner digitised their slide. Scanner robustness of pathology foundation models (FMs) is gauged by discrimination or scanner predictability, not by whether a patient's risk group changes. We study HPV-associated oropharyngeal cancer slides digitised on three scanners (n=303) and an external cohort scanned on two (n=243). Agreement is Cohen's $\kappa$ between a patient's risk groups on two scans of the same slide, at a cutoff fixed on the training scanner. Across thirteen FMs, rescanning silently moves patients across the cutoff, dropping agreement to chance for some FMs with attention-based pooling ($\kappa$=0.00), while the median C-index changes by at most 0.01. An outcome-free, tile-level nearest-neighbour score of scanner bias separates stable from unstable FMs before survival training ($\rho$=-0.83). We fine-tune FMs with low-rank adaptation on TCGA slides under simulated scanner and stain variation, without paired scans or scanner labels. With attention-based pooling, agreement rises for three of five FMs ($\kappa$ from 0.26-0.35 to 0.74-0.80) with small median changes in discrimination. A concept-erasure baseline (LEACE) also raises agreement but needs scanner-labelled data. In the external validation cohort, the adapted Midnight-12k (Verista) raises its five-model ensemble's agreement from 0.41 to 0.83 (0.61-0.84 across training scanners) without retraining or re-thresholding, and its risk groups separate survival (unadjusted) in all six settings. An outcome-free indeterminate band around the cutoff flags 22-25% of patients, capturing about two-thirds (internal) and 71% (external) of risk-group changes. Risk-group stability can be measured and improved without outcome data, and should be reported alongside discrimination.

---


### 458. [A Generalizable Cell Segmentation Foundation Model Enables Cell-resolved Profiling across Microscopy Modalities](https://arxiv.org/abs/2612.19181)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Linshan Wu, Cheng Jin, Yihui Wang 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Characterizing cellular heterogeneity requires resolving the molecular phenotypes, morphology, and spatial organization of individual cells in diverse microscopy images. Precise cell segmentation is fundamental to these analyses, yet the scarcity and limited diversity of labeled microscopy datasets significantly constrain the generalizability of existing models. Here we introduce MicroAtlas, a generalizable cell segmentation foundation model that pioneers the use of large-scale unlabeled microscopy images to support cell-resolved profiling across diverse microscopy modalities. We first curate MicroAtlas-2B, a large-scale dataset comprising 5 million microscopy images from 45 diverse sources, encompassing heterogeneous types of cells, tissues, stains, and imaging modalities. By generating over 2 billion cell masks in the MicroAtlas-2B dataset, we transfer segmentation knowledge from limited labeled data to massive unlabeled data via a simple-yet-effective semi-supervised learning framework, thereby establishing a powerful and generalizable cell segmentation foundation model. Without any further manual annotation for task-specific training, MicroAtlas effectively improves transcript coverage and marker recovery in spatial transcriptomics analysis, supports cell phenotyping and tumor-immune spatial analysis in multiplexed protein imaging, and enhances morphological profiling of drug-perturbed cancer cells. MicroAtlas can further extend to joint nuclear segmentation and classification in histological images, yielding nuclear composition profiles across different cancer types. Overall, our study opens a promising avenue for advancing cell segmentation in microscopy images and establishes a powerful tool for cell-resolved profiling across microscopy modalities.

---


### 459. [NeuroWave: A Hybrid Foundation Model and Wavelet Framework for EEG-Based Parkinson's Disease Detection](https://arxiv.org/abs/2612.19523)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Sarina Heshmati, Yasamin Tafakor, Omid Saghatchian 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Electroencephalography (EEG) offers a non-invasive, low-cost approach to investigating neurophysiological changes associated with Parkinson's disease (PD). We propose NeuroWave, a hybrid framework that combines frozen EEG foundation-model representations with wavelet-based time-frequency features to distinguish diagnosed PD patients from healthy controls (HC) using resting-state EEG. NeuroGPT, CBraMod, and LEAD are evaluated independently as feature extractors without task-specific fine-tuning. In parallel, a four-level discrete wavelet transform using Symlet-4 extracts per-channel energy features. Each feature stream is transformed before fusion and binary classification. We evaluate wavelet-only, foundation-model-only, and hybrid representations on two datasets using both random chunk-based and subject-independent splits. Hybrid LEAD achieves the highest mean subject-disjoint accuracy on the University of New Mexico dataset (80.96%), while hybrid NeuroGPT achieves the highest on OpenNeuro ds004584 (68.82%). Chunk-based accuracy is substantially higher, but subject overlap can yield optimistic estimates of performance on unseen individuals. These results suggest that wavelet features can complement pretrained EEG representations, although the benefit varies across models and datasets. Small test cohorts limit conclusions about clinical utility, and the study does not establish early or prodromal PD detection.

---


### 460. [Nex N3-266B-Base Technical Report: Scaling Human Supervision to the Full Pre-training Corpus](https://arxiv.org/abs/2612.19608)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Kangjie Bao, Xiaojie Cai, Xintong Cai 等 59 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> We present N3-266B-Base, a pre-trained mixture-of-experts (MoE) model with 266B total and 13B active parameters, trained from scratch on 15.8T tokens in two months. Human supervision of pre-training data has so far been limited to filters and spot checks. We instead build it into the pipelines that produce the data: researchers define explicit quality standards for each family of pipelines, and agents test every pipeline against these standards and rebuild it wherever it fails. We apply these pipelines across all 4,000+ datasets in our corpus.
We systematically evaluate N3-266B-Base using prompted evaluation under both few-shot and zero-shot protocols, the same tiny-SFT applied to every base model, and log perplexity, alongside benchmark test-set contamination detection and anti-hacking evaluation. N3-266B-Base achieves an average score of 80.63 across 17 screened benchmarks, on par with Hy4-Flash-Base (80.47). After the same lightweight SFT, it leads across 18 general benchmarks (76.30 vs. 74.11) and on five of six agentic benchmarks.
We release two base checkpoints, before and after annealing, for organizations with and without abundant domain data. 514B tokens of verified pre-training data with processing traces; and the tiny-SFT data. Together with this report documenting the data mixture, processing pipelines, and training recipe, N3-266B-Base is a frontier-scale base model developed through pipeline-level supervision and agentic loops, with a data pipeline that is inspectable end to end.

---


### 461. [Registers Are More Valuable Than You Think: Out-of-Distribution Robustness in Pathology Foundation Models](https://arxiv.org/abs/2612.19635)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Timing Yang, Wenchao Han, Reyhan Kevser Keser 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Self-supervised foundation models have become the default starting point of computational pathology, yet their representations encode not only the tissue but also how the slide was stained and scanned, so that a downstream model trained on one source degrades on slides from another. Existing remedies either change only the colour of the image or require scanner labels, paired scans or costly retraining of the foundation model. Yet the foundation models themselves may offer an alternative. As Vision Transformer-based models, they output registers, extra tokens that absorb internal noise and are routinely discarded. We ask whether this output is useful under distribution shift. To this end, we analyse how the tokens of pathology foundation models respond to controlled changes in acquisition, and find that the registers are robust to distribution shift while retaining the tissue information. We further propose register attention, a lightweight module that learns the useful information from the registers. On five out-of-distribution tasks, the registers prove robust, and register attention improves over the standard output of six pathology foundation models in most cases. These results call for viewing registers in pathology foundation models not as a by-product to discard, but as a robust representation in their own right.

---


### 462. [Simulating Patient Trajectories at Health-System Scale with a Generative EHR Foundation Model](https://arxiv.org/abs/2612.19656)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Pawel Renc, Florent Pollet, Matthew McDermott 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Generative electronic health record (EHR) foundation models simulate time-ordered future clinical trajectories from which event probabilities can be estimated. Using EHR data from a source population of more than 6 million patients at Mass General Brigham (MGB), we pretrained one generative model, ETHOS, on eligible adult records from 2000 through 2024 and evaluated it without task-specific fine-tuning across 43 acute-care tasks spanning outpatient, emergency, inpatient and intensive care. For post-cutoff prediction times and outcome windows (2025-2026), ETHOS derived each risk as the share of resolved simulated trajectories containing the outcome across returning patients, held-out patients and patients at a community hospital whose records were excluded from training. Against a benchmark of 43 task-specific models selected with MEDS-TAB AutoML, ETHOS matched or exceeded discrimination on 40 tasks in returning patients and all 43 in each of the other two cohorts, sustaining 1-year office-visit discrimination as the benchmark declined (AUC 0.786 versus 0.687 for emergency visit or admission). Updating histories 24 hours after office visits improved discrimination across all 16 office-visit tasks, with ETHOS-ARES providing event-level interpretability by showing which newly recorded findings shifted predicted risk. Discrimination remained comparatively stable after the training cutoff, although long-horizon absolute risks were overestimated. Independent evaluations of the Epic risk prediction systems at MGB provided context, with different patient samples and outcome definitions precluding paired comparisons. These findings show that one pretrained model can unify acute-care prediction and dynamic post-visit updating by simulating structured future care trajectories, establishing a foundation for broader trajectory-based decision support warranting dedicated validation.

---


### 463. [SARA: Stepwise Advisory Agent with Counterfactual Repair Augmentation](https://arxiv.org/abs/2612.19718)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Sang-eun Han, Dae Woong Jo, Seung-won Hwang  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> We introduce SARA (Stepwise Advisory Agent with Counterfactual Repair Augmentation), a dual-agent framework where an advisory agent repairs a failed trajectory from the base agent. Given a failed trajectory, unlike existing work identifying a failed action, SARA identifies a failed hypothesis and experiments with a repaired hypothesis. Experiment with a counterfactual rollout is successful if task succeeds, and successful experiments are stored into memory. At inference time, an advisory agent retrieves these verified experiences and provides step-level verbal feedback, requiring neither model parameters nor additional rollouts during live execution. This structure allows online learning, which is critical for training from accumulating real-world user requests. Experiments on agentic coding (AppWorld) show that SARA consistently improves task performance, while its hypothesis-based reasoning framework also transfers to spatial decision making (ALFWorld).

---


### 464. [Towards Physical Self-Augmentation in Agentic Robots: Artifact Creation for Everyday Interaction](https://arxiv.org/abs/2612.19868)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Yate Ge, Yueran Qi, Weiwei Guo  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Agentic robots are beginning to improve their own behaviors and even their hardware for predefined tasks, but the bodies of robots deployed in everyday settings stay as shipped, limiting how they adapt to the situations and personal needs of daily life. We introduce physical self-augmentation via artifact creation, in which a deployed agentic robot works with users to create removable external physical artifacts tailored to situated needs and its own body. Because the robot designs each artifact against its own body model, the design process itself gives it a starting point for using the artifact. We articulate three principles for this concept: situated creation, co-creation with users, and create-to-use. We walk through an envisioned scenario and present an early proof-of-concept demonstration on a domestic service robot: a Creator Mode agent skill, with artifacts printed and mounted on the robot and further examples rendered on the robot model. We close with the limitations of this early work and our plans to study how real households take part in physical co-creation and how it shapes the way they live with and relate to robots in the home.

---


### 465. [Distance-Dependent Angular Resolution for Equivariant Interatomic Potentials](https://arxiv.org/abs/2612.19902)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Ansar Khangeldin, Gergo Ignacz, Bernard Ghanem  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Equivariant machine-learned interatomic potentials (MLIPs) typically use the same angular resolution on every edge, regardless of interatomic distance. We introduce radial gates with learnable cutoff radii that adapt angular resolution to interatomic distance within each message-passing block. We further introduce a band mixture-of-experts (Band-MoE) that uses these learned radial cutoffs to route edges deterministically to parameter-sharing experts with different maximum retained degrees. Separately, we also show that a reflection-symmetric simplification of the edge-frame operator can lead to 25.9% parameter reduction. We reach 2.10$\times$ batched inference speedup with 50% training memory reduction, while maintaining accuracy close to the noise thresholds for forces and energy at maximum angular degree of 4. We show that at higher angular degree ($L_{\max}=6$), our method outperforms the baseline model by 2.83% on forces while having the same inference throughput. We evaluate the method on the OMol25 and the OMat24 datasets. We show that Band-MoE and the learnable radial cutoff methodologies are also applicable to other MLIPs.

---


### 466. [Predictive Sparse Autoencoders: A JEPA Objective for Mechanistic Interpretability of Time-Series Foundation Models](https://arxiv.org/abs/2612.19921)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Mohamed Zaouidi, Amel Bouzeghoub, Sophie Chabridon  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Time-series foundation models (TSFMs) are powerful zero-shot forecasters, yet their internal mechanisms remain poorly understood. Sparse autoencoders (SAEs) are a promising method to decompose the internal activations of a large model into human-interpretable features. Existing SAEs, however, fail to uncover all TSFMs' representations as they reconstruct activations one position at a time, ignoring the temporal structure that a forecaster's internal state is designed to carry. We introduce JEPA-SAE (Joint-Embedding Predictive Sparse Autoencoder), which trains a sparse encoder jointly with a latent predictor so that learned features capture a structure that is temporally predictive. The resulting dictionary reveals time-series semantics a TSFM carries internally, from the local slopes, extrema, and spikes to the trend and seasonal regime of a whole series. We further adapt the sparse-autoencoder interpretability toolkit to time-series foundation models and evaluate JEPA-SAE across a range of forecasting datasets. Results show that joint-embedding prediction improves interpretability without compromising reconstruction fidelity. JEPA-SAE reveals temporal concepts that are more linearly decodable and more cleanly isolated in sparse latents than in reconstruction-only dictionaries.

---


### 467. [Do Foundation Models Converge to the Same Representation of Fetal Ultrasound?](https://arxiv.org/abs/2612.19954)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Tiago Cortinhal, César Díaz-Parga, Marta Nuñez-Garcia 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Foundation models enable high accuracy in data-scarce medical image analysis by providing rich image representations learned from large datasets, often outside the target imaging modality. Despite their rapid proliferation, evaluations focus on downstream accuracy and not on what the models represent or whether different models learn consistent representations. The Platonic Representation Hypothesis holds that models trained with different objectives and data converge towards a shared representation as they grow in scale and capability, but fetal ultrasound differs from natural images in its noise and fine anatomical structures, raising the question of whether this convergence holds in fetal ultrasound. We compare the frozen representations of 18 public foundation models, spanning diverse architectures, pretraining objectives and pretraining data, on four public fetal ultrasound cohorts, using global (centred kernel alignment, CKA) and local (CKNNA) measures of representational similarity. Although the models achieve comparable accuracy in plane classification and head segmentation, and the two models pretrained on fetal ultrasound are more accurate only on the finer brain sub-planes, their representations agree only partially, with a mean calibrated similarity of 0.41 globally and 0.17 locally, more associated with the pretraining data than with the objective. Convergence in task performance therefore does not imply convergence in representation, and the representation of a new model should be examined alongside its accuracy. Code and results are available at this http URL.

---


### 468. [ChiVI: Plug-and-Play Chirality Injection via Signed-Volume Features for Molecular Foundation Models](https://arxiv.org/abs/2612.19982)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Runhan Shi, Yi Jiang, Gufeng Yu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Molecular chirality plays a central role in chemical and biological systems. Capturing chirality in molecular foundation models remains challenging because many pretrained representations lack an explicit mechanism for encoding reflection-sensitive geometry. Existing chirality-aware approaches typically rely on specialized architectures, making their stereochemical mechanisms difficult to transfer across pretrained backbones. We present ChiVI, a plug-and-play framework that injects chirality-aware representations into molecular foundation models. Its chiral cross-product layer constructs reflection-sensitive signed-volume features that are invariant under translations and proper rotations, while providing information that distinguishes mirror-related structures. We establish a benchmark of seven prediction tasks spanning central and axial chirality, covering configuration classification, enantiomer ranking, optical-rotation sign prediction, and electronic circular dichroism (ECD) spectrum prediction. Across three representative molecular foundation models, ChiVI consistently improves each backbone on all seven tasks and achieves performance competitive with specialized chirality-aware architectures.

---


### 469. [Which User Preferences Survive an Agent Migration? A Small Calibration Controller Between the Harness and a Frozen Foundation Model](https://arxiv.org/abs/2612.19988)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Yaxiao Liu, Pengbo Liu, Jiaxing Song  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> An analyst asks an agent to lead a presentation with recommendations. Should the next presentation use the same ordering? The answer depends on the intended audience, the duration of the change and the permissions attached to its evidence. Even a correct answer can produce the wrong file if a replacement tool gives an old parameter a new meaning. We propose an external, compact policy that decides when a preference applies. A harness holds the evidence and enforces authority. A versioned adapter translates the policy's decision into instructions and tool calls for a frozen host. We define transfer by independently changing the host, the tool implementation and the user requirement. We measure the semantic decision, its realization in the trace and the delivered outcome separately. In an exhaustive eight-state construction, a policy with every decision correct delivers the expected response in only two states under a stale adapter. A different policy obtains four correct responses with only two fully correct traces. The construction exposes observational ambiguity and establishes no advantage over rules. We specify a paired evaluation that can reject the need for a learned controller when full-history replanning or rules achieve the same outcomes at lower cost.

---


### 470. [Visual Reasoning in Foundation Models: A Unified Decision-Theoretic Framework, Empirical Analysis, and Research Roadmap](https://arxiv.org/abs/2612.20089)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Xu Lin, Zhifeng Shen, Weifu Fu 等 15 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> When a model misreads a plot, should it inspect the legend at higher resolution or spend more time reasoning about the curves? The answer depends on which evidence the model has retained and how it uses that evidence. We survey visual reasoning as compute-constrained active perceptual inference, a sequence of decisions about what to observe, what to retain, and when to answer. This perspective connects five areas of research across multimodal training, latent reasoning, agentic vision, video understanding, and inference efficiency. We analyze how training signals can favor shortcuts, when latent states lose visual information, what bounded memory can preserve for future queries, and when another reasoning step can reduce accuracy. Our survey draws on 48 selected foundational works, 991 preprints indexed from May to November 2026, and 127 open-source repositories. Across 20 benchmarks, we distinguish tests of text-only performance from comparisons that change the visual evidence while keeping the question fixed. We propose measuring whether predictions respond correctly to changes in visual evidence and comparing methods under matched compute budgets. We close with six testable research questions for 2026-2028 and beyond, including when adaptive allocation of compute outperforms a tuned fixed policy. The corpus and analysis tools are available at this https URL.

---


### 471. [CoTAG: Post-Training Visual Autoregressive Models in Native Code Space](https://arxiv.org/abs/2612.20154)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Chao Tang, Ye Tian, Qingyu Shi 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Post-training an autoregressive (AR) image generator with reinforcement learning currently requires decoding every sampled rollout into pixels for evaluation by a pixel-space reward model. This rendering step dominates the training loop, requires dedicated serving infrastructure alongside the trainer, and evaluates a stochastic reconstruction rather than the policy's exact output. As post-training scales toward industrial deployment, this dependency becomes increasingly restrictive, underscoring the need for a render-free post-training paradigm. To overcome this bottleneck, we leverage the model's native generative interface: since the policy outputs a discrete sequence of visual codes, structurally identical to text tokens, rewards can be defined directly in this space, closing the training loop without pixel decoding. We term the resulting framework CoTAG (Code-space Training for Autoregressive Generation models). First, we introduce Code-Space GRPO, which replaces pixel-space evaluators with code-space reward models distilled once from rollout data. Our rank-fidelity analysis reveals three key properties that make code-space evaluation uniquely suited for group-relative optimization: rendering-noise elimination, feedback consistency, and a GRPO-complementary error structure. Building on the efficiency of code-space training, we further propose Code-Space MOPD, a multi-teacher on-policy distillation pipeline that fuses reward-specific specialists into a single student via per-token online policy distillation. Experiments on five benchmarks show that Code-Space GRPO matches or surpasses its pixel-space equivalent while fully removing the rendering bottleneck, and that Code-Space MOPD delivers balanced gains across all dimensions by distilling three different reward signals directly in the code space.

---


### 472. [Chinese NGCC Algorithms: The First Week of AI Cryptanalysis](https://arxiv.org/abs/2612.20473)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Markku-Juhani O. Saarinen  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> On September 20, 2026, the Chinese Institute of Commercial Cryptography Standards published the 119 first-round candidates of its Next-generation Commercial Cryptographic Algorithms (NGCC) program: 34 signature schemes, 41 key encapsulation mechanisms, 9 key exchange protocols, and 35 hash functions. The program follows the template of the open NIST competitions for AES, SHA-3, and post-quantum cryptography. It opened just after cryptographers' ``Lee Sedol moment'' in the summer of 2026, when AI analysis overtook humans in analyzing the HAWK signature scheme. During the first 7 days of the NGCC competition, according to our harvested sources, 191 active findings were published for 89 candidates, 78 of them rated Critical: universal forgeries, signing-key recovery, trivial hash collisions, broken implicit rejection, and seeds too short for the claimed security level. Our independent evaluation effort discovered, verified, and disclosed 110 of those issues (47 Critical) using the agentic workflow described in this work; outside researchers, some AI-assisted, found the rest. Early AI-assisted findings mostly concerned implementations; by the end of the week, reproduced AI-assisted attacks also included new design-level key recovery. We describe the workflow, review loop, classification ruleset, and observed failure modes. As part of the evaluation, we also benchmarked all algorithm candidates and found that NGCC hash selection may significantly affect final public-key performance, as candidate implementations spend a large share of their cycles on ``placeholder'' hashes.

---


### 473. [Chest X-Ray Counterfactual Generation via Linear Editing and Inversion of Foundation Model Embeddings](https://arxiv.org/abs/2612.20607)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Felix Nützel, Ömer Durugöl, Mischa Dombrowski 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> In medical imaging, counterfactual image generation is a useful tool for bias assessment, data augmentation, and classifier explainability. However, counterfactuals are mainly realised either by deep structural causal models, which require individually designed and trained mechanisms, or by diffusion models, which are expensive to train and often lack controllability. We demonstrate a simple alternative by fitting a joint ridge regression from findings and covariates to the embeddings of a pretrained foundation model (MedSigLIP). Its coefficients can be used to obtain the closed-form direction in which each finding moves the embedding, while all other findings and covariates are held fixed. To transfer these edits to image space, we introduce embedding pre-image decoding, which optimises the input tokens of a frozen embedding decoder trained for reconstruction until the re-encoded image reflects the desired embedding change. The resulting change is added to the original image, without needing to train a generator on labels or counterfactuals. When adding and removing findings on MIMIC-CXR, our method reaches the highest edit strengths on an independent classifier while leaking substantially less confounder information than diffusion-based editors such as RadEdit. These advantages transfer zero-shot to CheXpert. Code and model weights are available at this https URL

---


### 474. [TerraWorld: A Conditional Generative Foundation Model for Sparse-to-Continuous Earth Observation](https://arxiv.org/abs/2612.20684)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Yingyan Hou, Xianchi Dong, Fangjie Tan 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Earth observation imagery captures discrete measurements of a continuously evolving Earth system under specific acquisition conditions, leaving substantial gaps in its temporal coverage, spatial detail, and sensor observations. We propose TerraWorld, an observation-state-driven generative foundation model that approaches sparse-to-continuous Earth observation as conditional target observation estimation. TerraWorld formulates diverse EO generation tasks through real reference observations and a specified target observation state. Its Earth observation prior is established through two-stage continual pretraining on 3,002,337 image--text samples. The first stage emphasizes optical remote sensing imagery, while the second introduces SAR and NIR observations. Subsequent adaptation uses 698,582 conditional samples comprising 1,488,619 images to model observation transitions along the temporal, spatial, and sensor-modality axes. Global--local observation retrieval control (GLoR-Control) anchors generation to stable geographical evidence from the reference imagery. Observation-state transition modulation (OSTM) adapts this evidence to the requested target state. During sampling, reference-information residual guidance (RIRG) incorporates spatially weighted reference information to guide scene reconstruction.} \rev{We evaluate TerraWorld on six EO generation tasks. Compared with the strongest competing result on each task, TerraWorld reduces FID by 64.77% for SAR-to-optical generation and by 49.38% for temporal interpolation. Under $8\times$ super-resolution, it improves peak signal-to-noise ratio by 1.50 dB.

---


### 475. [Closed-Gate Activations Carry One Bit: Binary-Gated Static Biases, Downstream Cascades, and Zero-Cost Sparsity Compensation in Gated MLPs](https://arxiv.org/abs/2612.21007)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Ziyang Xu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In SwiGLU and GeGLU layers, smooth gate functions dip below zero on the negative half-line, so nominally closed gates emit small non-zero outputs. Across seven open-weight models from 2B to 35B parameters, we find that deep closed-gate activations carry essentially one bit: each neuron acts as a binary switch multiplying a fixed amplitude. Pure constant replacement recovers only 30.7%--71.8% of full-vocabulary KL divergence, whereas keeping just the 1-bit firing mask times a fixed per-neuron height recovers 76.0%--88.5% while discarding all amplitude variation, improves generation fidelity across four reasoning models, and raises non-math MMLU-Pro accuracy by +4.50 percentage points while cutting length drift by 69.2%. Tracing causal paths shows that very little of this signal reaches the final logits directly; its main role is to hold downstream MLP layers at their learned operating points to steer next-token preferences. This structure explains why magnitude-based activation pruning such as CATS degrades long chains of thought: most pruned units are closed gates, and zeroing them strips away a background bias accounting for nearly all compensable pruning error. By algebraically folding each pruned neuron's conditional mean into the layer bias, our method CATS+MaskedFold matches unmodified dense reasoning accuracy at zero extra matrix-multiplication cost, cuts response length by 4.0% over static FLAP and 18.3% over uncompensated pruning, and delivers 1.23x--1.45x real MLP-layer decode speedup over dense cuBLAS on 7B--31B models and 1.48x at 70B scale. Finally, in a 256-expert Mixture-of-Experts model, the always-active shared expert obeys the same static bias law, while routed experts resist static replacement because router probabilities continually remix their biases.

---


### 476. [Making Sense of Sleep at Home: Staging Sleep on Consumer-Grade Wearables from Physiological Foundation Models](https://arxiv.org/abs/2612.21455)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Kanami Fukuoka, Shuntaro Suzuki, Komei Sugiura  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Wearable sleep staging offers a practical alternative to polysomnography (PSG), yet reliable sleep assessment remains challenging. Physiological foundation models (FMs) offer a promising solution, but their diverse pretraining objectives and signal modalities leave their transferability to wearable sleep staging unclear. In this study, we systematically evaluated FMs across four taxonomies (PSG, EEG, PPG, and time-series) to assess their ability to decode clinically defined sleep stages from wearable signals. Our results showed that PSG and time-series FMs consistently achieved macro-F1 scores exceeding 45\%. Notably, PSG FMs demonstrated benefits beyond training from scratch, suggesting that large-scale pretraining captures sleep-relevant representations that are difficult to learn from limited wearable data alone, even without exact modality alignment. These findings highlight the potential of physiological FMs for advancing reliable and accessible wearable sleep assessment.

---


### 477. [LaVLA: Learning Latent Reasoning from Evidence-Action Links in Autonomous Driving](https://arxiv.org/abs/2612.21471)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Dongqian Guo, Yucheng Zhou, Xingtai Gui 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Explicit Chain-of-Thought (CoT) reasoning can improve trajectory planning in autonomous driving, but generating reasoning text before the trajectory adds decoding overhead. Latent CoT avoids this text generation, yet uniform reconstruction of full traces does not distinguish their content by planning relevance. We propose LaVLA, a method for learning latent reasoning through supervision construction, decoder capacity control, and evidence-oriented reconstruction. By sampling reasoning traces and trajectories for the same scenes, we find that a higher proportion of evidence-action links, which connect visual evidence to ego actions or driving constraints, is associated with better planning. We construct supervision traces centered on these links. A capacity-based analysis and controlled experiments motivate a lightweight decoder, as larger decoders in this comparison reduce reconstruction loss yet worsen planning. Token-level analysis further shows that uniform reconstruction can emphasize tokens receiving little benefit from the correct latent input. We therefore weight reconstruction toward tokens that are difficult to predict with mismatched latents but recoverable with the correct scene's latents. Experiments on NAVSIM, PAI-AV, and AlpaSim evaluate autoregressive and planner-based trajectory outputs, achieving competitive results. LaVLA requires neither future-frame visual supervision during training nor explicit reasoning-text generation at inference.

---


### 478. [OFM: A Foundation Model for Black-Box Optimization](https://arxiv.org/abs/2612.21514)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Yichen Li, Zhiyao Zhang, Jian Yao 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Black-box optimization often relies on handcrafted heuristics, while learning-based optimizers seek to reduce this dependence by transferring search experience across problems. However, these optimizers fail to generalize reliably across problem classes. Improving generalization calls for broader training experience and greater model capacity, yet existing architectures constrain efficient scaling. To address this limitation, we introduce the Optimization Foundation Model (OFM), a 0.5B-parameter optimizer. OFM combines population and temporal attention in a generation-causal architecture, enabling efficient parallel supervision across search steps. We pre-train OFM on 5M trajectories from 50K synthetic problems and refine it through reinforcement learning using objective feedback. OFM achieves the best average rank across synthetic benchmarks and real-world applications, with strong performance on high-dimensional benchmarks through coordinate grouping. Scaling experiments show consistent gains as model size and pre-training data increase. These findings suggest that jointly scaling training experience and model capacity offers a promising way to learn a general-purpose optimizer.

---


### 479. [SameAs Is Not Enough: Relational Role-Guided Message Passing for Entity Alignment Foundation Models](https://arxiv.org/abs/2612.21571)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Yuanning Cui, Zequn Sun, Wei Hu 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Entity alignment foundation models aim to align unseen knowledge graph (KG) pairs by using known seed alignments as anchors. However, existing anchor-conditioned models initialize active anchors uniformly, leaving their heterogeneous structural roles implicit in cross-KG reasoning. To make these roles explicit, we propose R2MP, a relational role-guided message-passing framework that uses query-conditioned role embeddings for anchor initialization and role-pair channels for cross-KG propagation. R2MP clusters all entities in each KG according to their relation-incidence patterns and summarizes each resulting role using a sparse role profile. Role guidance is incorporated at both the representation and propagation levels. At the representation level, a query-conditioned role instantiation module interprets each profile under the current relation context and produces role embeddings for anchor initialization. At the propagation level, a role-pair encoder transforms observed role correspondences into channels for cross-KG message passing. Extensive experiments on 29 EA datasets support the effectiveness and transferability of R2MP across diverse EA settings.

---


### 480. [MTSFM: A Manufacturing Time-Series Foundation Model from Heterogeneous Industrial Data](https://arxiv.org/abs/2612.21660)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Jongwon Kim, Minjun Son, Jaechan Lee 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Domain-specific foundation models are emerging in fields such as finance and healthcare to improve task performance by learning from specialized data. However, foundation models for manufacturing encounter difficulties due to heterogeneous data sources and restricted access to process information. We introduce the Manufacturing Time-Series Foundation Model (MTSFM), which supports both process forecasting and fault classification. The model is developed through continual pretraining on manufacturing and related industrial time series that we collected and preprocessed. We screen 105 candidate datasets and apply a unified 4-stage preprocessing pipeline to prepare heterogeneous records for pretraining, yielding 65 contributing datasets across 11 manufacturing domains. Statistical and embedding analyses of samples from these data reveal differences from general reference data, motivating the development of a manufacturing-specialized foundation model. We also organize manufacturing evaluation datasets into 3 public forecasting tasks and 4 fault-classification tasks. We measure forecasting errors only for variables relevant to each task, rather than all variables, and set forecast horizons to match the time scales of operational decisions. For fault classification, we design data splits considering operating conditions. Compared with the general pretrained backbone, MTSFM reduces MSE by 3.6% on average across the 3 public forecasting tasks and increases average macro-F1 from 74.1 to 77.8 across the 4 classification tasks. In the Liquid-Sugar case study, MTSFM reduces saturator feed-flow forecasting MSE from 48.88 with Multistage Net, the site's process-specific model, to 46.97.

---


### 481. [Hot-Swapping On-Screen Content in Streaming Video Generation](https://arxiv.org/abs/2612.21682)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Hengyuan Cao, Mingyu Qi, Mingxuan Liu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Streaming video generation promises interactive applications such as swapping a game character or changing the scene, which require abrupt prompt switches that replace on-screen content while the ongoing motion continues. Existing prompt-switching methods mainly target gradual transitions; under an abrupt switch, the cached visual history keeps reproducing the old content. The old content persists in two parts of the visual memory: a persistent sink that serves as the long-term anchor of the stream, and a local KV cache that carries recent frames. We present HotSwap, a training-free pipeline that updates the sink and the local cache together at each switch. First, Regional Anchor Reconstruction grounds the content named by the changed text and regenerates only these regions of the anchor with the frozen generator. Second, Selective History Masking hides the same content in recent frames from attention, so it no longer competes with the reconstructed anchor, while the rest of the history carries the motion forward. Third, Temporal Anchor Tethering keeps the anchor at a fixed temporal distance from the current frames, which would otherwise grow with the stream under native rotary encoding. Together, these operations realize the requested change while preserving unedited content and ongoing motion. On HotSwapBench, a prompt-switching benchmark that we construct, HotSwap nearly doubles the text-video directional alignment (CLIP-Dir) of the strongest prior method (0.21 vs. 0.11), while matching the best VBench quality among prior methods.

---


### 482. [Predict and Intervene: What Interventional Training Adds to a Tabular Foundation Model](https://arxiv.org/abs/2612.22012)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Andrija Petrović, Vasilije Todorović, Andreja Andrejić 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Tabular foundation models predict p(y|x), but questions about tables are often interventional. We ask what interventional training adds to such a model. We add 1.2M zero-initialised parameters for intervention state, experimental-row flags and column labels to TabPFN-3.5, and train all weights for one million steps on a prior over structural causal models with paired factual and intervened units. The same weights can thus be compared with their exact starting point, used as a plain S-learner, or queried with do(.); prediction-only controls probe the role of the prior. We compare with fourteen baselines and with simple estimators given the same side information, on synthetic, semi-synthetic and physical benchmarks, two built after the model was final. The trained model (IPFN) estimates effects markedly better than its starting point on six of eight Do-PFN benchmark families, more so where covariate overlap fails, and better than classical and most amortised estimators. Most of the gain sits in the weights: used as a plain S-learner, they match or beat the do-query on six families. But we designed our prior while inspecting this benchmark; on held-out studies from our own prior the gain is small. The query matters where conditioning and intervening differ. On a blind physical system it reports about half the spurious effect the baselines report, but for the same reason it shrinks real randomised effects; overall it does no better there than halving the S-learner estimate. On a second physical system it does tell causes from non-causes. With few treated units (Lalonde) it behaves like an S-learner and trails T-learners. Side information matters most: 150 flagged experimental rows cut the error under hidden confounding from 0.46 to 0.13, but simple estimators given the same flag do as well or better. Ordinary prediction costs about 4% in pinball loss. Code and weights are released.

---


### 483. [Probing the DistPFN methods for mitigating label shift](https://arxiv.org/abs/2612.22130)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Dirk Tasche  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In the ICML 2026 paper 'Mitigating Label Shift in Tabular In-Context Learning via Test-Time Posterior Adjustment', the methods DistPFN and DistPFN-T were proposed for mitigating the effect of label shift on the predictions of posterior class probabilities by tabular foundation and other models. Both methods combine the estimation of prior class probabilities for the test dataset with an application of the posterior correction formula for label shift to the estimates of the training posterior class probabilities. The ICML 2026 paper claimed that posterior estimates adjusted with DistPFN or DistPFN-T performed almost as well in terms of achieved accuracy on test datasets as an oracle adjustment method based on the true test prior class probabilities. In addition, DistPFN and DistPFN-T were claimed to perform better than adjustments based on estimates of test prior class probabilities with the EM (expectation maximisation) algorithm. In my note, I probe the validity of these claims. Keywords: Distribution shift, dataset shift, label shift, prior probability shift, replication study.

---


### 484. [BCA: Bidirectional Causal Attention](https://arxiv.org/abs/2612.22625)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Bailin Wang, Chong Wang  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Causal attention makes generation efficient by computing each key once, from its left context, and reusing it from a frozen KV cache. But causality constrains only the query at each step, not the cache it reads: an earlier key may absorb its right context, the tokens observed after it up to the current query. We call this capability bidirectional decoding. Existing approaches either lack it or realize it only by re-encoding the prefix at every step. We introduce Bidirectional Causal Attention (BCA), which realizes it natively with a self-updating cache. BCA encodes each key's right context with a segmental linear attention, and linearity lets every key draw on the prefix states of a single causal scan. Attention folding rewrites the right-context contribution as a dot product of query and key features, so BCA is standard attention with a few extra dimensions: training is one scan followed by one attention pass, and decoding keeps the cache append-only. With dedicated kernels, BCA trains at step times comparable to standard attention on the same local-global backbone. On a compute-optimal ladder from 3e18 to 1e21 FLOPs, full attention needs 15-26% more compute to match BCA's loss; BCA also improves long-context performance on RULER up to 128K and mitigates the accuracy drop of standard causal attention on value-before-key retrieval.

---


### 485. [Benchmarking hosted and local System One models on regulated and sensitive text](https://arxiv.org/abs/2612.22646)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Shaman Narayanasamy  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> System One models (SOMs) answer a question about a piece of text with a typed answer, such as yes or no, a class label and/or a probability, in a single call. Jev, a hosted SOM by TypeSafe, was released on 15 September 2026. Subsequently, open SOMs followed within weeks, as viable options for text from regulated domains, where data often may not leave the premises. The question is whether an open SOM run locally can replace Jev on regulated and sensitive text with equivalent accuracy and performance. I compared eight SOMs on identical items with frozen questions: Jev and seven open SOMs of 0.3 billion (B) to 27B parameters, on 13 core datasets (27,740 scored items) covering tax statutes, contracts, insurance policies, privacy policies, FDA recalls, pharmacovigilance, biomedical literature, central-bank communication and prompt injection. Two open 27B SOMs matched Jev on the pooled area under the ROC curve (AUROC), with a difference of +0.001 (95% CI -0.012 to +0.013) for Decider and -0.005 (-0.016 to +0.006) for InnerJev. The third open 27B SOM and the two open 9B SOMs trailed by 0.019 to 0.028, and the two SOMs under 1B parameters reached a mean AUROC of 0.63 and 0.69. On 323 peer-reviewed biomedical papers published after the release of every open SOM's base model, Jev and every open SOM of 9B or more reached an AUROC of 0.99 or higher, and on a further 66 papers published after the release of all eight SOMs, they ranked every yes/no pair correctly. Decision thresholds are unique from one dataset to another for any SOM. Jev was the least consistent across runs, with its yes/no labels switching on 314 of 29,738 identical repeat requests (1.06%), while every local SOM kept its labels. Open SOMs of 9B or more repeated 46 to 98% of the errors of Jev. Open SOMs of 9B to 27B parameters run locally are a feasible option for regulated and sensitive text, given the necessary GPU capacity.

---


### 486. [Does PROF Fix What It Claims? A Diagnostic Evaluation of Process Consistency Filtering in RLVR](https://arxiv.org/abs/2612.22800)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Mehreen Hossain Chowdhury, Sumaiya Ahmed Rani, Jannatul Fardus Rakhi 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We present an independent reimplementation of PROF-GRPO (Ye et al., 2025), a process-reward filtering method for RLVR in mathematical reasoning, and evaluate it with diagnostics beyond average accuracy: pass@k against a base-model anchor, paired bootstrap tests, and cross-family Reasoning-Answer Consistency (RAC) judging. On MATH-500, our baseline GRPO run does not measurably improve pass@1 over the base model (p=0.88; 95% CI [-1.4, +1.2] pp). PROF-filtered training reliably outperforms this baseline (+2.9 pp, p<0.001), but the comparison cannot show that PROF mitigates entropy collapse: the collapse signature is a pass@1 gain paid for with a pass@k loss, and our baseline has no gain to pay with. A 50-step bf16 pilot shows why the baseline does not learn: gradients flow and entropy moves, yet up to 70% of rollout groups have zero reward variance and contribute no gradient, which points to effective batch size rather than a broken pipeline. Two RAC judges from different model families disagree on the sign of the PROF-GRPO gap and are nearly uncorrelated (r=0.12), and one has a pronounced length bias. Average accuracy hides all of this. We argue that pass@k against a base-model anchor, paired significance tests, and multi-judge faithfulness scores should accompany accuracy claims for RLVR methods.

---


> [!TIP]
> 当前位于：**451-486**（第 10/10 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | **451-486**

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
