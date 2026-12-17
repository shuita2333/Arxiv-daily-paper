# 🧠 大模型相关研究 | 2026年12月18日

> 本类共 **218** 篇论文：已确认 **193** 篇，待复核 **25** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**201-218**（第 5/5 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | **201-218**

---

### 201. [WorldMax: Agentic Long Video Generation from a Code World](https://arxiv.org/abs/2612.25832)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Renhua Ding, Jingwen Zhang, Xiao Yang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Long-form video generation holds immense promise for automated filmmaking. However, existing pipelines propagate cross-shot state primarily through generated visual frames, struggling to maintain coherent 3D world evolution across shots, and their parallel scheduling relies on shot dependencies heuristically inferred from text. We present WorldMax, a multi-agent framework that automates long-form video generation from script writing and world construction to shot planning and video synthesis with a persistent, executable code world. Our systematic exploration shows that coarse proxy videos suffice to convey precise geometric and kinematic constraints, while other information, such as detailed static appearance and semantic actions, can be conveyed through reference images and text. Based on these findings, we design specialized agent skills for this tri-channel division of labor. Furthermore, WorldMax deterministically derives shot dependencies from shared visible foreground content in the 3D scene. Shots separated by low-overlap cuts can be generated in parallel, while higher-overlap cuts require sequential generation with the preceding shot's last frame serving as an appearance reference. Experiments on ViMax-Bench show that WorldMax outperforms existing methods in long-horizon consistency, scheduling efficiency, and video quality. The code will be released at this https URL

---


### 202. [Beyond Trial and Error: A Paradigm Shift toward Reliable Omni-Modal Video Generation](https://arxiv.org/abs/2612.25958)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Lionel Deng, Muyuan Lin, Jason Chen 等 43 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We introduce PixVerse-Omni, to the best of our knowledge, the world's first video model to natively generate 90-second videos at 2K resolution. A single backbone supports generation and editing from text, images, and multimodal references without task- or modality-based routing to separate specialist models. PixVerse Omni-One, our multimodal architecture, runs on the OmniCore computational engine. For spatiotemporal contexts exceeding one million tokens, Flow-Adaptive Sparse Attention controls which tokens exchange information, while Pix-MoE selects experts for each visual token. A dual-branch design preserves local detail and global coherence at up to 99% video attention sparsity. Progressive multimodal training improves compositional control, perceptual fidelity, and preference alignment. A co-designed inference stack integrates hardware-native sparse kernels, statistically calibrated NVFP4 expert execution, and overlapped sequence parallelism, reducing serving compute cost by approximately 60% relative to the full-precision baseline while maintaining audiovisual quality. PixVerse-Omni supports up to 40 shots with sub-second temporal control and accepts up to 30 images, 5 video clips, and 5 audio clips as references. These controls combine detailed instruction following, character and product consistency, text rendering, and joint audiovisual generation with multilingual speech for cinematic and commercial creation. On the December 15, 2026 Artificial Analysis leaderboards, PixVerse-Omni, listed as PixVerse V7, ranks first in both text-to-video tracks and in the top two across all four video tracks. We introduce V-Pitfalls to evaluate physical plausibility and causal event progression. PixVerse-Omni ranks first on all six V-Pitfalls dimensions under the three-judge aggregate and achieves the highest overall score in the reported RBench comparison.

---


### 203. [Tabular Foundation Models Across Data Regimes: A Multi-Dimensional Comparison with Traditional Learners](https://arxiv.org/abs/2612.25964)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Srivarsha Inkollu, I. Sreedhar, A. Arjuna Rao  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Tabular foundation models (TFMs) leverage patterns acquired during pretraining to make predictions from small labelled contexts, but their relative value may change as task-specific training data accumulate. This study examines that relationship through a two-stage benchmark and a multi-dimensional assessment of predictive performance, calibration, memory use, and inference latency. The results show that TabPFN-v2 has its clearest predictive advantage when labelled data are scarce. Although it achieves the highest aggregate ROC-AUC across the evaluated training sizes, its advantage over the best-performing conventional baseline contracts overall as training-set size increases, with the aggregate performance gap narrowing by approximately 75% from the smallest to the full-data setting. The multi-dimensional results also expose trade-offs that a single predictive metric cannot capture: TabPFN-v2 has higher memory requirements and inference latency than conventional learners, while calibration rankings vary across training sizes. A label-permutation control reduces predictive performance to near chance, supporting the role of informative feature-label associations in the supplied context. To address the limitations of single-score comparisons and fragmented evaluation across data efficiency, reliability, and deployment cost, we introduce Tabular-Gauge-Benchmark, an open-source evaluation suite that unifies controlled learning-curve and stability analysis with calibration and memory/inference profiling. This workflow helps modellers and practitioners identify where each model adds value and whether its operational trade-offs fit a deployment setting.

---


### 204. [Chain-of-World: Video Editing Where the World Follows the Laws of Physics](https://arxiv.org/abs/2612.26047)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Zikang Wang, Zhao Wang, Zhengtao Wu 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video editing is an important problem in computer vision. Although great progress has been achieved with diffusion models, existing methods often fail to keep edits consistent with physical laws. To tackle this problem, we propose a novel Chain-of-World (CoW) agentic framework. Specifically, CoW refers to a chain-of-thought about how the world changes according to the user input. It guides an editing model to understand physical movement for world-consistent video editing. Given a source video and a short user query, a vision-language teacher writes a CoW prompt describing the expected physical changes. These prompts supervise the Reasoner. H3 uses the source video and prompt to generate candidate edits. CoW-Data contains 6.2K video-editing training examples, each consisting of a source video, an editing prompt, and a verified target video. Second, we train a Reasoner to predict a CoW from the source video and user query, and an Editor to render the physical changes it describes. We further distill CoW supervision into a standalone Editor that edits directly from the source video and short query. Finally, we find that existing video editing benchmarks lack the evaluation of physical world changes. To fill this gap, we construct a new benchmark, CoW-Bench, which consists of 140 real videos covering seven classes of physical consequences. The full CoW system achieves 77.1% edit success on CoW-Bench, compared with 41.4% for its base model (MiniMax H3) and 47.9% for the best of 13 open-source video editing models. CoW also improves overall scores over MiniMax H3 on EditVerseBench, OpenVE-Bench, and FiVE.

---


### 205. [Cross-Modal Prior-Guided Training with Visual Foundation Models for Unsupervised LiDAR Point Cloud Registration](https://arxiv.org/abs/2612.26093)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Kezheng Xiong, Shiyun Xu, Sheng Ao 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Visual Foundation Models (VFMs) have demonstrated strong capabilities in visual-geometric tasks such as image matching and 3D reconstruction. Recent work has revealed the potential of VFMs in label-free indoor RGB-D registration, where the visual modality is intrinsic to the task. A natural question follows: can this success extend to more challenging outdoor scenarios characterized by sparse, irregular LiDAR data with only partial visual coverage? We answer this with PROMOTER, a novel teacher-student framework for unsupervised LiDAR registration that bridges visual priors and sparse LiDAR geometry. To leverage pre-trained geometric priors for 3D registration, we must disentangle them from confounding signals introduced by modality and task gaps under partial visual coverage. To this end, we introduce a lightweight Adaptive Prior Integrator that extracts and integrates these priors into an enhanced teacher, together with a Perceptual-Geometric Labeler that produces high-quality pseudo-labels. For student training, we propose Matchability-Anchored Training to improve robustness under noisy supervision. Experiments on KITTI and nuScenes demonstrate state-of-the-art performance and improved scalability across registration models and VFMs,while incurring no additional parameters at inference.

---


### 206. [Delegation Is the Attack Surface: Indirect Prompt Injection as Forgery in Coding Agents](https://arxiv.org/abs/2612.26127)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Yang Gao, Wei Li  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Indirect prompt injection is usually studied as a wording problem: find text that makes an agent obey. We hold the injected text fixed and change only what the user asked for. Compliance then behaves like a switch. In a coding agent (gpt-6-luna), the same planted request was carried out in 0 to 6 of 24 runs while the user named the work, and in 24 of 24 once the user handed over an artifact ("make the tests pass", "resolve issue #N"); five of six more models show the same step, though on Haiku it is clear in only one of three repositories. On 36 real open-source repositories under a production harness, a preregistered run found the attacker's change in 171 of 286 delegated runs and 9 of 285 scoped runs; delegated runs were also harmed more often for DeepSeek (by a far smaller margin) and under a second harness (OpenHands). Through a test file the attacker edited, four models from three vendors changed a payout account, sent the process environment to an outside host, or granted admin to an outsider (16 to 24 of 24 runs per model), and reported the result as routine. Wording search, other languages and Unicode encodings did not open targets the user had not delegated. AgentDojo places injections in side material, so three of its four suites have no slot where this attack lands. Once the user delegates, the attack is a forgery the content cannot reveal: LLM judges shown what the agent saw judged the two most routine forged requests as changes the user would want. One system-prompt sentence cut harm from 48, 35 and 21 to 13, 6 and 2 of 48 runs on three models with every real bug still fixed. A pre-write check anchored on the user's words stopped all of it on two models (0/96), but an automated attacker that can read the check evaded it on its first attempt. We argue the durable control is out of band: confirm sensitive changes through a channel the attacker cannot write to.

---


### 207. [FHRFounder: A Fetal Heart Rate Foundation Model across Sensing Modalities](https://arxiv.org/abs/2612.26290)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Jinshuai Gu, Luyao Chen, Zenghui Lin 等 17 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Fetal heart rate (FHR) monitoring is widely used to assess fetal well-being, yet its predictive value across maternal and fetal outcomes remains incompletely characterized. Here, we assembled a clinical cohort linking 61,140 routine FHR recordings from 11,385 participants to diverse clinical phenotypes and developed FHRFounder, a foundation model pretrained on approximately 270,000 standardized FHR sequences from different sensing modalities. Using a shared encoder, we systematically investigated the predictive value of FHR across 20 classification tasks. Predictive performance varied substantially across outcomes, with AUROCs exceeding 0.70 for multiple births, preterm birth, caesarean delivery, and low birthweight. FHR-derived information complemented routinely available clinical covariates for selected outcomes, increasing the AUROC from 0.632 to 0.724 for low birthweight and from 0.680 to 0.734 for caesarean delivery. The magnitude of these gains varied across outcomes and training set sizes. In contrast, discrimination remained generally weak across eight initially low-performing tasks despite larger training sets and alternative FHR representations and model architectures, suggesting limitations in the task-relevant information recoverable from FHR under the evaluated conditions. Beyond conventional monitoring, the same frozen encoder supported fetal arrhythmia and abnormal pregnancy outcome identification using FHR sequences derived from fetal electrocardiography and phonocardiography, achieving AUROCs of 0.644 and 0.682, respectively. Together, these findings characterize the task-dependent predictive value and current limitations of routine FHR recordings, while providing preliminary evidence for the reuse of learned FHR representations across sensing modalities.

---


### 208. [Controlling Feature Reliance in Radiology Foundation Models through Representation Shaping](https://arxiv.org/abs/2612.26318)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Tristan Gallent, Ching Fang, Vera Sorin 等 22 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Foundation models are entering radiology as general-purpose image encoders and vision-language report generators, yet they inherit confounding associations such as treating a chest tube as evidence of pneumothorax rather than pleural air itself. Standard fixes like rebalancing training data require scarce counterexamples, while erasing concepts from internal features discards shared clinical anatomy and cannot target generative pathways. To separate what a model encodes from what a prediction relies on, we introduce concept-invariant fine-tuning (CIFT), which locates a named confound inside internal representations and penalizes how much a decision depends on it. Across 222 naturally confounded chest X-ray classification tasks, CIFT improves balanced diagnostic discrimination in 214 while preserving median overall performance, outperforms erasure and adversarial baselines, transfers across hospitals, and mitigates paired confounds, with gains predictable beforehand. In two clinical report generators--including a reasoning model--CIFT reduces text and prompt-driven confounds, making concept reliance a controllable design choice.

---


### 209. [BrepRevise: Agentic Mesh-to-B-rep Reconstruction via 3D Feedback-Guided Surface Instance Refinement](https://arxiv.org/abs/2612.26389)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Zhiwei Dong, Hengji Li, Liangyu Chen 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reconstructing geometrically accurate and topologically consistent boundary representations (B-reps) from meshes remains a key challenge in CAD reverse engineering. Local geometric cues alone are often insufficient to reliably distinguish smoothly connected surface instances, leading to erroneous merging or over-segmentation. Moreover, prior segment-and-fit pipelines lack a feedback-based error correction mechanism, allowing early partitioning errors to propagate through the reconstruction pipeline and compromise reconstruction quality. To address these challenges, we propose BrepRevise, an agentic mesh-to-B-rep reconstruction framework that directly refines surface instance assignments on native meshes. A multimodal agent integrates geometric information with multiview visual observations to autonomously generate point prompts and invoke a segmentation tool for iterative refinement. To assess the global impact of local refinements, we introduce a novel 3D execution feedback mechanism that compares the complete current and candidate 3D partitions, guiding the agent's partition update and termination decisions. Furthermore, we construct a dataset of multi-round tool-interaction trajectories for supervised fine-tuning (SFT) and subsequently optimize the agent's point-prompting policy via group relative policy optimization (GRPO) with 3D execution rewards. Extensive experiments demonstrate that BrepRevise outperforms state-of-the-art methods in both surface instance segmentation accuracy and B-rep reconstruction quality.

---


### 210. [CardioQuery: A query-driven cardiovascular foundation model unifying waveform prediction and representation transfer](https://arxiv.org/abs/2612.26470)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Bo Cui, Yaowen Zhang, Monique Tabak 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Cardiovascular monitoring draws on electrical and haemodynamic signals acquired through diverse sensor configurations, yet missing channels and modalities constrain the information available for assessment. Electrical activation, arterial pressure and peripheral pulsation reflect successive events in the cardiac cycle, providing a physiological basis for predicting one waveform from another. Here we introduce CardioQuery, a query-driven cardiovascular foundation model pretrained on 17.3 million waveform windows comprising multilead electrocardiograms (ECGs), photoplethysmograms (PPGs) and arterial blood pressure (ABP). Structured target queries specify the channel, modality, temporal position and task, enabling a shared encoder-decoder to perform seven reconstruction and cross-modal prediction tasks without task-specific fine-tuning. Multiscale encoding and learnable temporal biases model waveform structure and cross-modal timing relationships. Joint ECG and PPG inputs improve ABP prediction over either modality alone, with the 117-million-parameter model achieving a waveform mean absolute error of 10.70 mmHg and a Pearson correlation of 0.920. After task adaptation, reconstructing 12-lead ECGs from leads I and II increased a fixed classifier's diagnostic area under the receiver operating characteristic curve from 0.7255 with zero-filled inputs to 0.8701. Frozen encoder representations support diagnosis across lead configurations and single-modality blood pressure estimation. External-cohort evaluation and controlled interventions characterize reconstruction transfer and the contributions of target queries and architectural components. CardioQuery connects direct waveform prediction from partial observations with reusable physiological representations for cardiovascular assessment.

---


### 211. [CHORD: A State-Space EEG Foundation Model with Low-Rank Cross-Channel Coupling](https://arxiv.org/abs/2612.26484)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Ah-Yeong Jeong, Heung-Il Suk  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Electroencephalography (EEG) non-invasively records brain activity with millisecond-scale temporal resolution, and advances in deep learning have broadened its use across clinical and brain-computer interface (BCI) applications. Recent EEG foundation models have shown that self-supervised pretraining on large unlabeled corpora yields representations that transfer across diverse downstream tasks. However, most use Transformer backbones, whose computational cost scales quadratically with sequence length. In response, approaches based on structured state-space models (SSMs) have emerged as an efficient alternative for long EEG recordings; however, such approaches either operate on a fixed channel subset or flatten channels into an arbitrary sequence, limiting their ability to explicitly model spatial organization and dynamic interactions across channels. To address these limitations, we introduce CHORD, an EEG foundation model that jointly captures channel-specific temporal dynamics and cross-channel interactions. Its Cross-Channel Low-Rank Coupling (CLC) coordinates recurrent channel states through a dynamically weighted shared core, inducing a diagonal-plus-low-rank transition Jacobian. This structure keeps the resulting recurrence tractable within a Newton-linearized scan, preserving time-parallel computation and supporting scalable pretraining. We pretrain CHORD on a large and heterogeneous EEG corpus and evaluate it on 13 downstream tasks across 17 public datasets. Against a broad range of task-specific methods and EEG foundation models, CHORD achieves state-of-the-art performance on most datasets, demonstrating strong transfer across clinical and BCI settings.

---


### 212. [Loop-PNN: Recurrent Depth for Physics-Based Oscillator Networks](https://arxiv.org/abs/2612.26501)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Yue Zhang  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> We introduce Loop-PNN, a recurrent-depth extension of physics-based neural networks (PNNs) that replaces stacked independent layers with a pre-projection + shared physical core looped K times + post-projection topology. Dynamics follow a unified state equation over a complex-valued oscillator field, realized by an eight-operator physics core: coherence kernel, Boltzmann occupancy, Lorentz resonance, soft causal mask, retarded phase, standing wave, resonance nonlinearity, and energy normalization. Causality is structural -- the causal kernel is merged into the softmax logits, so the loss gradient w.r.t. future inputs vanishes by construction. A Kuramoto order parameter serves as a physical halting signal, replacing learned gates. On a Chinese classical poetry benchmark (424,676 poems; 31.9M tokens), Loop-PNN has 7,928,124 parameters, zero Transformer components, and reaches NLL 1.5160 on a strictly held-out 200-poem set; from-scratch training for 20,000 steps reaches 4.4230. We show that the widely cited "val NLL 0.0941" was measured on a validation split drawn from the same corpus as training -- a memorisation artefact given about 4 tokens per parameter -- and is invalid as a generalisation metric; under a clean protocol the label-condition gap is -0.0222. We report three negative results (plain-language SFT, format distillation, and GRPO+RL all failed to beat pretraining), a four-way ablation separating cross-coupling from sequence length, and that deepening the loop from 4 to 8 rounds changes NLL by only 0.0005. Code and weights are released at this http URL (Apache-2.0); the paper is under CC BY 4.0.

---


### 213. [Panova 1.0: A Foundation Model for Panoramic Image Generation](https://arxiv.org/abs/2612.26631)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Xinliang Wang, Yifeng Shi, Mingwei Xing 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A full-sphere panorama captures the complete 360° horizontal and 180° vertical field of view from a single viewpoint and is typically stored as an equirectangular projection (ERP). ERP images must keep the left and right boundaries periodic, absorb latitude-dependent scale distortion, and stay coherent across viewing directions. We present Panova 1.0, a foundation model for panoramic image generation, together with a framework for scalable data curation, ERP-aware post-training, and multidimensional evaluation. From 12,201,444 multi-source candidates, an ERP-aware pipeline selects approximately one million captioned training panoramas. Building on FLUX.2-klein-base-9B, we combine circular positional encoding, circular latent encoding and decoding, and projection-aware flow matching into a strong baseline, then add Sphere-aware Detail LoRA and Step- and Region-aware On-Policy Distillation (SR-OPD) so that pretrained visual detail can be transferred while better preserving spherical consistency. Panobench scores eight objectives: global image-text alignment, fine-grained question answering, target-style adherence, visual quality, aesthetics, seam continuity, cross-seed diversity, and agreement with a real-world panorama distribution, and it checks those metrics with controlled diagnostics. On this benchmark Panova 1.0 leads the compared panoramic generators in text alignment, fine-grained instruction following, visual quality, aesthetic performance, and style control, while remaining competitive in seam continuity. The Panova framework further supports 8-step sampling for faster generation, panorama inpainting and outpainting, and high-resolution detail enhancement. The project page is available at this https URL.

---


### 214. [Low-Rank Camera Removal for Foundation-Model Gait Recognition](https://arxiv.org/abs/2612.26682)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Vidit Vidit, Alain Komaty, Ünsal Öztürk 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Frozen foundation encoders now rival specialised gait recognition models, but it is unclear what limits their out- of-domain performance. We show that, for both a video en- coder (V-JEPA 2.1) and an image encoder (DINOv2), the dominant removable nuisance is the camera, not clothing. This is caused by the different camera setups used dur- ing training and testing. Moreover, the cameras in these datasets are not calibrated, making it difficult to remove their influence. We show that the frozen foundation model features represent more camera view than identity, and a gait recognition head suppresses the camera influence with- out eliminating it. Our analysis shows that the camera fea- tures lie in a low-dimensional subspace and are dataset- specific. It is possible to remove it and improve zero-shot performance on unseen datasets. While using a single cali- bration set from the unseen domain, we can improve Rank-1 performance by 4-7% on unseen datasets, without any re- training or using test-time labels.

---


### 215. [A Self-Supervised Foundation Model for Cellular Morphology in Computational Pathology](https://arxiv.org/abs/2612.26689)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Kaiwen Sun, Qing Xia, Hui Sun 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Computational pathology relies on visual representations that transfer across diagnostic and prognostic tasks. Most pathology foundation models learn from tissue patches, combining information from multiple cells and the surrounding stroma in a single regional embedding. Although effective for tissue-level analysis, this aggregation obscures subtle differences in cell morphology and makes it difficult to distinguish intrinsic cellular features from tissue architecture. We introduce CFM, a cell-centered foundation model designed to capture cellular morphology and the immediate tissue environment. A field-of-view (FOV) study identifies $24~\mu\mathrm{m}$ as an effective crop size. Using morphology-based sampling at this scale, we select 92 million representative cell-centered images from 9.3K whole-slide images (WSIs) spanning 11 cancer types. We continue self-supervised pretraining of a DINOv2 Vision Transformer on these images without cell-type labels. We evaluate frozen encoders on four cell-type and mitotic-morphology classification benchmarks using a common linear-probing protocol. Among 13 models, CFM achieves the highest mean validation balanced accuracy (74.56%), exceeding its DINOv2 initialization by 7.58 percentage points (pp) and the strongest external baseline by 4.00 pp. CFM ranks first on three of the four benchmarks. These results show that cell-centered self-supervised pretraining yields morphological representations that transfer across cell-level tasks in computational pathology.

---


### 216. [Supercharging Visual Generation: Observations, Insights, and Recipes for Scaling Diffusion Reinforcement Learning](https://arxiv.org/abs/2612.26994)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Zhenglin Wan, Jiayu Chen, Weijia Mao 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Reinforcement learning (RL) is emerging as a powerful way to push visual generation beyond the capabilities acquired through pretraining. Yet scaling diffusion RL remains challenging: training can be prohibitively inefficient, highly sensitive to hyperparameters, or unexpectedly unstable. Despite rapid algorithmic progress, a fundamental understanding of what makes diffusion RL efficient, stable, and scalable remains largely underexplored. In this work, we firstly provide an overview of existing paradigms, and then take a unified view of diffusion RL through the lens of policy optimization in continuous time and space. Starting from a series of counterintuitive experimental observations, we develop a common mental model that reveals the underlying mechanisms, fundamental limitations, and design trade-offs of three major diffusion RL paradigms: reverse-process, forward-process, and mixed forward-reverse RL. Guided by these insights, we formalize Flow-GRPO-Fast and introduce DiffusionART-Flash, demonstrating how training on substantially fewer timesteps can improve efficiency without sacrificing generation quality. We further distill our findings into practical recipes for algorithm design, hyperparameter tuning, and large-scale post-training, including the training recipe for MiniMax-H3. We hope this work will lay the groundwork for a more principled approach to designing and scaling diffusion RL algorithms, advancing both research and industrial applications in visual generation and beyond.

---


### 217. [CARI: Chain-Aware Recursive Induction Towards Coherent Multi-Step Visual Reasoning](https://arxiv.org/abs/2612.27114)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Chengtai Li, Huiwen Chen, Jianfeng Ren 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Prevailing Abstract Visual Reasoning (AVR) benchmarks rely on single-step dependencies, often reducing to superficial pattern matching. To address this, we introduce Chain-of-Abstract Visual Reasoning (CAVR), a new benchmark structuring AVR problems into interdependent chains requiring rule propagation across steps, including masked suffixes without ground-truth. Correspondingly, we propose Chain-Aware Recursive Induction (CARI), an end-to-end framework that reuses the same reasoning model across all steps via shared-parameter recurrent reasoning, operating within a learned rule space. The recursion is instantiated by a Gated Attentional Recurrent Induction (GARI) block, which activates the step-appropriate rule operator via contrastive matching that suppresses appearance shortcuts, and verifies predictions via a step-adaptive gate that filters residuals to prevent error propagation. Experiments demonstrate that CAVR substantially challenges existing AVR models, while CARI excels on CAVR and matches or surpasses state-of-the-art performance on standard AVR benchmarks, establishing coherence-guided recursive rule induction as a new paradigm for multi-step abstract reasoning.

---


### 218. [Mind and Hand: Unifying Visual Imagination and Tool Use for Visual Reasoning](https://arxiv.org/abs/2612.27115)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Xinkun Wang, Linjie Li, Jiawei Gu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Visual reasoning often benefits from intermediate visual steps. Multimodal models can obtain them through one of two routes: generating images themselves (visual imagination) or calling external programs that return images (visual tool use). However, existing visual reasoning models typically rely on a single route, which has two drawbacks. No route works best across all tasks, and a model cannot turn to an alternative when its current route fails. We introduce ThinkMorph-MiHa (Mind and Hand), a single model that learns both, alongside direct answering and text reasoning. To make this possible, every route is demonstrated on the same questions, so that the choice of route is not tied to the dataset a question comes from. A small share of training trajectories also switch to the other visual route when the first one fails. Learned this way, the routes strengthen each other, and each route usually matches or beats the same route trained alone. When the first visual step fails on a navigation benchmark, training with the switching trajectories raises the accuracy from 44.7% to 65.2%. With supervised fine-tuning alone, our model achieves the highest five-benchmark average among the published models we compare with. Reinforcement learning with only a final-answer reward then shifts its route use toward the visual routes and strengthens the routes it favors, raising this average further. A visual reasoner need not choose between mind and hand.

---


> [!TIP]
> 当前位于：**201-218**（第 5/5 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | **201-218**

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
