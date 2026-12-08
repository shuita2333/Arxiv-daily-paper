# 📦 其他研究 | 2026年12月09日

> 本类共 **679** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**451-500**（第 10/14 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | **451-500** | [501-550](./part-11.md) | [551-600](./part-12.md) | [601-650](./part-13.md) | [651-679](./part-14.md)

---

### 451. [Symmetry Reasoning for Lazy Conflict-Based Search in Multi-Agent Path Finding](https://arxiv.org/abs/2612.10429)

**<font color=#1a73e8>作者：</font>** Elijah Lewis, Andy Li, Yue Zhang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Lazy-CBS is a well-known algorithm for optimal MAPF that replaces conventional constraint-tree search with constraint programming and nogood learning -- strategies which can exponentially reduce the time required to find a solution. In this paper we consider improvements to Lazy-CBS through the addition of symmetry breaking constraints, so as to avoid repeated resolutions of conflicts that involve families of equivalent and incompatible paths. A main challenge is that existing symmetry reasoning formulations rely on the subtree semantics of CBS; i.e., the reasoning is only valid along a given branch of a constraint-tree. By contrast, Lazy-CBS constraints must be globally valid which requires a new approach. In this paper we show how to encode rectangle, target, and corridor symmetries in a constraint programming solver (GEAS) whose validity is independent of the current search branch. We give a theoretical analysis of the new constraints and we evaluate them empirically against a range of optimal MAPF solvers on a set of 53,000 standard problem instances. Results show that our new approach (Lazy-CBS-RTC) solves 790 fewer instances than the strongest reported CBS variant from the literature, while solving 26,101 more problems than baseline Lazy-CBS and achieving a new state-of-the-art for optimal solving on three of the most popular and challenging MAPF domains: empty, random and warehouse.

---


### 452. [A Mahalanobis Margin Bound on Task Confusion in Pretrained Class-Incremental Learning: From Infeasibility to Exponential Attenuation](https://arxiv.org/abs/2612.10430)

**<font color=#1a73e8>作者：</font>** Milad Khademi Nori, Guanghui Wang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Class-incremental learning (class-IL) faces a structural obstacle: discriminative sequential training optimises only the diagonal blocks of a pairwise loss matrix, leaving the inter-task blocks, task confusion (TC), unminimised. A recent Infeasibility Theorem proves that no discriminative class-IL learner can attain the joint-training optimum even when catastrophic forgetting (CF) is perfectly addressed. We show that pretraining exponentially attenuates this obstacle. In the negligible-spread regime, the TC gap of any CF-optimal prototype-based learner on a pretrained backbone is bounded by $\exp(-\gamma_{\min}/8)$. Here $\gamma_{\min}$ is the worst-case Mahalanobis margin between task centroids, a scalar computable in one forward pass. The bound yields a diagnostic decomposition of class-IL excess risk into $E_{\mathrm{CF}} + E_{\mathrm{TC}}$ with disjoint dependencies on optimisation budget and backbone quality. Within the formal scope, direct LDA verification on 12 (backbone, dataset) configurations spanning ViT-IN21K, DINOv2 and CLIP yields a TC gap below $10^{-10}$, attaining the feasibility limit. Outside it, on softmax cross-entropy heads at their regularised minimisers, the pooled slope of $\log$ TC gap against $\widehat\gamma_{\min}$ is $-0.012$ (95% CI $[-0.019, -0.004]$) against the operational $-1/8$; the within-task spread condition (S$'$) does not hold on these configurations (measured spread ratios 2.1 to 4.7 against the required $1/2$), so the bound is reported with its measured exponent. The convergence exponent is reported as measured under a fully specified protocol, every number regenerated from the released caches. A training schedule derived from $\gamma_{\min}$ and from heavy-tail indices estimated from gradient noise is competitive with strong pretrained class-IL baselines on four standard benchmarks.

---


### 453. [Reading Between the Lines: Enriching Transcripts with Audiovisual Cues for Think-Aloud Analysis](https://arxiv.org/abs/2612.10431)

**<font color=#1a73e8>作者：</font>** Run Huang, Anna Katherine Zhao, Sujay Maladi 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Think-aloud recordings capture rich audiovisual context but are inefficient to analyze; transcripts streamline analysis yet strip away much of that context. To combine their complementary strengths, we explore encoding audiovisual information visually within the transcript. Interviews with eight experts in qualitative analysis and a survey of 36 researchers informed which audiovisual signals to encode and how. Building on these findings, we developed Qayak, a usability analysis tool that conveys vocal delivery and pacing through inline typography and summarizes onscreen activity in a synchronized user journey. A within-subjects usability study (N=14) found that Qayak helped researchers recognize noteworthy moments during initial analysis, retrieve relevant evidence when revisiting recordings, and reconstruct context across time and modalities. The cues guided researchers' attention without dictating their judgment. Our findings illustrate how computational tools can support qualitative analysis by making audiovisual evidence easier to notice, examine, and revisit while leaving interpretation to researchers.

---


### 454. [TCSC: Time-Consistent Synchronization and Completion for Bridging the Temporal Sim-to-Real Gap in Embodied Intelligence](https://arxiv.org/abs/2612.10438)

**<font color=#1a73e8>作者：</font>** Yizhe Chen, Zhibo Pang, Jia Wang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Temporal misalignment arising from heterogeneous hardware sampling rates and network jitter poses a critical challenge in embodied intelligence, especially for consumer-grade domestic robots, creating a fundamental mismatch between the policy's perceived state and the physical world. Standard approaches typically rely on implicit alignment or rigid synchronization, which fail to balance temporal fidelity with information completeness. In this work, we introduce Time-Consistent Synchronization and Completion (TCSC), a unified protocol designed to mitigate this mismatch without altering policy architectures. We first formalize temporal inconsistency using a Wasserstein-based metric and analyze its impact on joint information structure. Our analysis reveals a non-monotonic trade-off: while tightening history windows improves temporal consistency, excessive strictness degrades performance due to modality dropout. TCSC resolves this by enforcing strict causal synchronization constraints during inference while leveraging offline interpolation-based completion during training to align data distributions end-to-end. Extensive evaluations across simulated and real-world domestic tasks (e.g., smart home object tidy-up on Cobot Magic) demonstrate that TCSC significantly improves policy robustness against asynchronous perturbations, outperforming baselines that neglect the temporal structure of multimodal data.

---


### 455. [DressFlow: Unifying Geometry and Motion for Dynamic Garment Reconstruction](https://arxiv.org/abs/2612.10442)

**<font color=#1a73e8>作者：</font>** Haoran Wei, Wencheng Han, Zhongying Qiu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Real-world garment motion data is essential for dynamics modeling, physical parameter estimation, and surface tracking evaluation, yet existing capture datasets mainly provide per-frame textures without accurate geometry and dense cross-frame motion annotations. Jointly recovering detailed geometry and temporally coherent 3D motion remains challenging, as complex deformations and changing visibility hinder surface reconstruction and obscure material correspondence. We present DressFlow, which views geometry and motion as two descriptions of the same deforming surface. It jointly recovers both from multi-view videos by alternating surface reconstruction and motion estimation under transport-consistency constraints. To support this process, our detail- and identity-augmented temporal representation, DIA-SLAT, combines latent geometry priors, observation-driven detail features, and surface material coordinates. Within this representation, historical geometry is propagated along the estimated motion and updated by current observations, while material identity is carried over to the surface re-decoded each frame to maintain a long-range identity reference. Identity-guided 2D-3D co-refinement, in turn, uses observation-based identity predictions to filter 2D correspondences and this reference to constrain 3D motion. Extensive evaluations demonstrate SOTA performance in geometry reconstruction and motion estimation. Using DressFlow, we are building a large real-world garment geometry-motion dataset with detailed surfaces and dense cross-frame motion annotations at about 3 min/frame for garment dynamics modeling.
Project page: this https URL

---


### 456. [Anydev-Auto: A Self-Improving System, from Human-in-the-Loop to Fully Automatic. Recursive Self-Improvement for AI Inference Infrastructure](https://arxiv.org/abs/2612.10445)

**<font color=#1a73e8>作者：</font>** Liang Su, David Chen, Jason Li 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Recursive self-improvement (RSI) for AI infrastructure asks whether AI agents can improve the software that AI models run on. We present Anydev-Auto, a self-improving system for Physical AI inference infrastructure built from a coding worker agent, a Verified Harness and an RSI loop. Within each optimization run, the worker searches and measures runtime changes on the open-source FlashRT engine. A stateful Verifier checks evidence, restores experimental context after compaction and controls task exit. Across runs, a cognitive RSI agent diagnoses guidance gaps, writes general Verifier rules and tests revisions in offline paired replay before human approval. On LingBot-VA and NVIDIA Jetson AGX Thor, the worker alone reaches a 3.37x speedup over BF16, adding the Verified Harness reaches 4.86x, and the full system with RSI reaches 10.1x (920.9 ms) with 100% native CUDA Graph execution. In controlled tests from a fixed runtime snapshot, the RSI-evolved Verifier yields an engine 1.97x faster than an early Verifier and 2.27x faster than the same frontier agent without guidance. Other deployments achieve 5.29x over BF16 on FLUX 3 Action (RTX 5090), 6.49x over PyTorch and 2.45x over TensorRT on pi_0.5 (Thor), and 26.07x over OpenPI on pi_0.5 (RTX 5090). Reusing RSI experience on Deformable DETR reduces input tokens by 94.5%; one optimization run costs roughly $110-$125 in API fees. The cognitive RSI agent's adopted revision corrects two previously missed checks while preserving six earlier decisions. Human approval remains before deployment of harness revisions. These results demonstrate RSI across inference optimization and the harness that guides it.

---


### 457. [Coarse-to-Sparse Diffusion for Efficient Image and Video Generation](https://arxiv.org/abs/2612.10446)

**<font color=#1a73e8>作者：</font>** Howard Xiao, Weiwei Wu, Gordon Wetzstein  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Diffusion models have been widely used for visual content generation, but self-attention in diffusion transformers scales quadratically with the number of generated tokens, making it substantially more costly to scale to higher resolutions and longer videos. The power-law spectra of images and videos suggest that diffusion models resolve coarse low-frequency structure early in denoising, with attention increasingly localized as high-frequency details emerge. We propose Coarse-to-Sparse (C2S) Diffusion, a principled framework that accelerates diffusion models by progressively increasing resolution and localizing attention during denoising. To this end, we use the model's power spectrum to determine spatiotemporal coarse and sparse schedules with only two hyperparameters. C2S accelerates pre-trained diffusion models training-free by up to 12.8x on images, 7.6x on videos, and 86.6x with few-step distillation, generating faster than one base-model denoising step while maintaining high generation quality. It also accelerates world-action models while maintaining success rate, improves quality and efficiency with post-training, and supports pre-training with an order of magnitude less compute.

---


### 458. [Toward Semantically-Consistent Tuning-Free Customization for Rectified Flow Transformers](https://arxiv.org/abs/2612.10450)

**<font color=#1a73e8>作者：</font>** Jian Jin, Kai Zhang, Zhenyong Fu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Tuning-free customized generation has gained popularity for its efficiency, particularly with the rise of rectified flow transformers. However, it often suffers from semantic inconsistency, degrading both concept fidelity and prompt alignment. We attribute this failure to their tendency for inference-time superficial feature fusion, which is intrinsic to the tuning-free paradigm. In this paper, we propose SemanticFlow for semantically consistent tuning-free customization, introducing explicit semantic control to jointly enhance concept fidelity and prompt alignment. SemanticFlow operates through a cohesive "perceive-and-manipulate" mechanism for aligned fusion of visual and textual features at the early denoising stage. Specifically, we first devise lightweight semantic token streams as run-time probes to accurately perceive the spatial responses of the target semantics. We then formulate semantic manipulation as an energy-guided rectification of these semantic responses within the rectified flow framework, steering the generation process toward the desired outcome. Experiments demonstrate that SemanticFlow improves the trade-off between concept fidelity and prompt alignment in previously challenging scenarios, effectively enabling semantically-consistent customization.

---


### 459. [The Structural Bias of $\ell_2$-Regularized Cross-Entropy Heads in Class-Incremental Learning: Characterization, Limits, and a Gauge-Anchoring Fix](https://arxiv.org/abs/2612.10452)

**<font color=#1a73e8>作者：</font>** Milad Khademi Nori, Guanghui Wang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Class-incremental learners that train an $\ell_2$-regularized softmax head separately on each task inherit a structural cross-task bias that no data or tuning removes. Assuming Gaussian features with shared covariance, we characterize the bias in closed form. Each task's head anchors at its centroid, so all cross-task decisions shift by one fixed offset, identical for all class pairs. The offset survives vanishing weight decay and is invariant to sample size and task order. We construct geometries where cross-task error stays bounded away from zero at any margin, and geometries where it tends to one. Under a testable separation condition, confusion decays exponentially. Post-hoc de-centering adds the offset to each task's weights and one scalar to its thresholds, matching the Bayes-optimal cross-task discriminator in the population limit. We identify it as the per-task affine correction that eliminates the structural bias, supported by an empirical diagnostic on five published methods and a finite-sample analysis. On the benchmarks the released protocol regenerates, the correction's effect is mixed and is reported as measured: the ordering WT $<$ FIX $<$ J holds on the two DomainNet configurations (DINOv2 $50.6 < 53.1 < 68.3$; CLIP $53.8 < 62.9 < 71.5$), with the scale-matched correction recovering the gap on one of the three DomainNet backbones (DINOv2, $93\%$) and over-correcting on the other two, while on CIFAR-100 the unscaled correction lands $24$ to $40$ points below the accepted values and below the within-task baseline. The accepted recovery range of $82$--$94\%$ of the joint--sequential gap (mean $90.5\%$) is not reproduced under the released protocol and is withdrawn; the benchmark rows the released code cannot regenerate are withdrawn to the provenance ledger, and every remaining empirical number is regenerated from the released caches.

---


### 460. [PRISM: Towards Efficient and Powerful Multivariate Time Series Modeling via Frequency-Aware Partial Mixing](https://arxiv.org/abs/2612.10454)

**<font color=#1a73e8>作者：</font>** Yining Wang, Fujun Han, Ke Li 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Multivariate Time Series (MTS) analysis is fundamental to a wide range of applications, e.g., human health monitoring and industrial time series forecasting. Most existing methods mainly focus on Transformer- and GNN-based architectures, yet they still ignore two key limitations, i.e., high computational costs and limited adaptability across diverse tasks. To address these issues, we propose PRISM, a partial-mixing and frequency-aware spectral modeling framework for MTS analysis. Specifically, PRISM incorporates a Bottleneck Adaptive Spectral Block (BASB) that leverages Fourier analysis to selectively refine low-frequency components while processing high-frequency components in a lightweight manner, enabling effective modeling of both long-range and short-range temporal dependencies with improved efficiency. Then, an Asymmetric Partial-Mixing Block (APMB) is introduced to capture local patterns and facilitate cross-channel information fusion through depthwise separable convolutions and channel shuffle operations with minimal computational overhead. Finally, comprehensive experiments on classification and forecasting benchmarks demonstrate that PRISM consistently outperforms competitive works, e.g., achieving gains of 1.80% on ISRUC-S3 and 1.25% on UCI-HAR. At the same time, PRISM maintains low computational complexity, requiring substantially fewer FLOPs and enabling faster inference.

---


### 461. [Redundancy as insurance: pattern-wise evidence fusion for doubly incomplete multi-view multi-label feature selection](https://arxiv.org/abs/2612.10475)

**<font color=#1a73e8>作者：</font>** Zhenzhi Tang, Yixiao Shan, Ruilin Gao  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Multi-view multi-label data are often doubly incomplete: whole views are missing for many samples and many labels are unknown. In feature selection, redundancy has long been regarded as a cost. However, we find that with missing views it becomes an asset: a feature duplicating a selected feature of another view insures against that view's absence. We prove rigorously that the value of this insurance decreases linearly in how often the two views co-occur, quantify what ignoring it costs, and build on it MOSAIC, to our knowledge the first supervised feature selection method for such data; existing supervised selectors require complete views; those for incomplete views cannot use labels. MOSAIC fuses evidence across view-availability patterns: a pattern-wise witness rule charges redundancy only where both features are present, every contingency table pools all samples observing its variables, and a support calibration makes tables of different support comparable. We prove that the deployment information decomposes over these patterns, quantify how imputation and unknown-as-negative labels distort information-theoretic criteria, and show that, under random missingness, the sample size for recovering its population selection is set by how often pairs of views co-occur, not by the share of complete samples. On 13 benchmarks under two missing-view mechanisms with half the training labels missing, MOSAIC attains the best average rank in all four scenarios against nine competitors from 2023 to 2026, also when missingness depends on the data, and is significantly better than each throughout (Wilcoxon test, Holm-corrected).

---


### 462. [Single-Image Avatars as Neural Dynamical Systems](https://arxiv.org/abs/2612.10476)

**<font color=#1a73e8>作者：</font>** Haoran Wei, Wencheng Han, Wenlei Liu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Creating believable 3D avatars from a single image requires not only faithful appearance but also clothing that moves naturally and responds to its surroundings. Even under identical body motion, clothing can evolve differently depending on its current state and external forces, making motion-conditioned prediction alone insufficient. We propose NeuAvatar, which reformulates avatar dynamics from motion regression as neural dynamical simulation. Specifically, we recast feed-forward avatars as neural dynamical systems with evolving states. This state representation enables cross-identity appearance generation and shared dynamics learning, supporting continuous rollout of personalized avatars without per-subject optimization. Crucially, this learned dynamical system accommodates new external forces by learning only their incremental effect on the state, without relearning base dynamics or appearance generation. Experiments demonstrate natural responses to body motion and to external forces such as wind introduced after base dynamics training, supporting neural dynamical simulation as a paradigm that unifies feed-forward avatar creation with extensibility to new external forces.
Project page: this https URL

---


### 463. [GAL: Global-Anchored Learning for Memory-Free Continual Domain Shift Learning](https://arxiv.org/abs/2612.10480)

**<font color=#1a73e8>作者：</font>** Shenghao Lyu, Xiaofeng Lin, Hisashi Kashima  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Deep learning models deployed in dynamic environments often face a challenge of acquiring knowledge from data in continually shifting unlabeled target domains, which is known as Unsupervised Continual Domain Shift Learning. Existing methods typically require a replay buffer that stores past domain data to assist learning of the current target domain. However, this makes their models risky and unsuitable for privacy-sensitive and scalable this http URL this paper, we consider a more practical setting where data from target domains cannot be retained or shared. To address this challenge, we propose a simple yet effective framework named Global-Anchored Learning (GAL). GAL consists of a core module named Anchored Pre-Learning (APL), and a downstream module named Clean Sample Mining (CSM). APL introduces a pre-learning mechanism that captures target-specific knowledge while staying consistent with existing global knowledge. The acquired knowledge is then aggregated to benefit global optimum. CSM further boosts local adaptation through confident sample selection guided by the knowledge from this http URL results on multiple benchmark datasets demonstrate that GAL achieves state-of-the-art (SOTA) or highly competitive performance compared to replay-based methods.

---


### 464. [MolREA: Reaction-Effect Augmented Molecular Representation Learning for Property Prediction](https://arxiv.org/abs/2612.10485)

**<font color=#1a73e8>作者：</font>** Xiaobo Jin, Bach Hoai Nguyen, Binh P. Nguyen  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Molecular property predictors typically encode the final structure of a molecule. MolREA adds reaction context to this representation at prediction time. During pretraining, its reaction branch learns to predict descriptor differences in recorded reactant-product pairs. For each target molecule, one-step retrosynthesis provides candidate precursors. The final predictor combines their features and task-adapted reaction signals with the product embedding. On QM9, MolREA reduces RMSE in 58 of 60 encoder-property pairs, with a mean relative reduction of 28.8%. It ranks first by mean performance among the compared models on four of seven MoleculeNet tasks. Across all five evaluated MoleculeACE datasets, MolREA yields lower RMSE on activity-cliff molecules than the three reaction-aware baselines.

---


### 465. [Language or Corpus? A Controlled Benchmark of Handcrafted and Pretrained Speech Representations for Cross-Lingual Emotion Recognition](https://arxiv.org/abs/2612.10494)

**<font color=#1a73e8>作者：</font>** M Azeem ud din Babar, Syeda Qanitah Naqvi, Haider Javed 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Speech emotion recognition (SER) systems lose much of their accuracy when they meet a corpus or language that was absent from training, yet the cause of this loss remains disputed. This study benchmarks eight emotional speech corpora in five languages (11,282 clips, four emotion classes) using handcrafted eGeMAPS descriptors, frozen WavLM-base+, XLS-R 300M, Whisper-small and emotion2vec-base representations, fine-tuned variants of two encoders, and a late-fusion ensemble under within-corpus, cross-corpus and leave-one-language-out (LOLO) protocols. Every result is reported under a strict protocol that uses no target information and after label-free per-corpus standardisation. Same-language source-target pairs are no easier than cross-language pairs (Holm-corrected p = 0.81-0.89), so corpus effects, not language mismatch, dominate the loss. Under an identical probe, Whisper-small reaches 70.05% unweighted average recall (UAR) in strict LOLO evaluation and outperforms WavLM-base+ (62.30%) on all eight corpora (Holm-corrected p = 0.023), whereas its lead over XLS-R (66.42%) is not statistically reliable. The emotion-specific encoder emotion2vec-base reaches only 59.38%. Fine-tuning needs 50 to 150 times more training time without improving on frozen probes, and a domain-adversarial head has no measurable effect. Label-free standardisation adds 4.8 to 10.3 points to every frozen backbone, and late fusion of Whisper and XLS-R reaches 77.3% UAR under it. SHAP cue rankings of handcrafted descriptors agree poorly across corpora (Spearman p = 0.03-0.13). Code, metadata and results are released for reproducibility.

---


### 466. [Fused Geospatial Embeddings for Compact Neural Representations: A Winning Solution to the Embed2Scale Challenge](https://arxiv.org/abs/2612.10495)

**<font color=#1a73e8>作者：</font>** Dávid Kerekes, Eric Brune, Ritu Yadav 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We present the neural compression approach to fusing foundation model (FM) embeddings that won the Embed2Scale challenge. Our method compresses multiseasonal, multimodal Sentinel-1 (radar) and Sentinel-2 (optical) data cubes into a 1024-dimensional vector, a compression ratio of 7351:1, using a simple autoencoder with a two-layer encoder over the concatenated embeddings of five pretrained geospatial FMs: CROMA, DOFA, Scale-MAE, Copernicus-FM, and Prithvi-EO-2.0. On NeuCo-Bench, fusing five FM embeddings outperforms each individual FM, and fusing all embeddings performs at least as well as other combinations. Fusion is therefore a robust strategy when neither the downstream tasks nor the relative performance of the FMs is known a priori. Our attribution analysis shows that the benchmark's linear probes rely on different FMs for different tasks. We also uncover a disconnect between reconstruction error and performance on the NeuCo-Bench benchmark caused by a combination of low sample sizes and using weakly regularized linear probes for prediction.

---


### 467. [Ensemble Detectors with Domain-Adaptive Post-Processing for Sim2Real Roadside LiDAR Object Detection](https://arxiv.org/abs/2612.10497)

**<font color=#1a73e8>作者：</font>** Nithisha Venkatesh, Ajayaditya Lokchandra  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We describe our third-place solution to the UrbanTwin Sim2Real LiDAR Challenge (LUMPI track) of the ECCV 2026 DriveX Grand Challenge. The task is to generate realistic synthetic roadside LiDAR point clouds and to train a 3D object detector exclusively on synthetic data that generalizes to real frames. Our detection pipeline combines (i) synthetic training data whose object geometry is rescaled to real-world class statistics, (ii) a four-model ensemble of PointPillars and SECOND detectors fused with per-class weighted box fusion, and (iii) domain-adaptive post-processing consisting of per-class box calibration and point-count filtering, both fitted on the public real training split. The system reaches 0.1183 3D mAP@0.5 on the held-out real test frames. We release code, configurations and checkpoints.

---


### 468. [Certified Adversarial Patch Robustness under Model Compression: A Controlled Study of Quantization, Pruning and Knowledge Distillation](https://arxiv.org/abs/2612.10506)

**<font color=#1a73e8>作者：</font>** Muhammad Abdullah Haroon, Abdul Rehman Antall, Muhammad Ali Hadi 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Classifiers on cameras, drones and other edge devices are almost always compressed before deployment, and the most practical physical attack on them is an adversarial patch. Certified defenses such as PatchCleanser can guarantee that no patch of a given size changes a prediction, but no study has checked whether that guarantee survives compression of the classifier underneath it. We answer this with a controlled study of 148 trained models. We train a certifiable ResNet-18 on CIFAR-10 and compress it at 2x, 4x and 8x with quantization (FP16, post-training INT8, quantization-aware INT4), unstructured magnitude pruning and knowledge distillation. A dense network of the same size trained from scratch serves as a capacity control. Every configuration is trained with three seeds and compared with paired confidence intervals, and the 4x configurations are repeated on GTSRB, MobileNetV2 and ImageNette (ResNet-50). Compression that keeps the trained weights keeps the certificate: every quantized and pruned model stays within 1.5 pp of the baseline's 71.6% certified accuracy against a patch covering 2.4% of the image, even at 8x. Retraining a smaller network does not: the matched dense model loses 10.4 pp at 8x, about six points of certified accuracy for every point of clean accuracy, while a pruned model with the same number of non-zero weights certifies 9.0 pp more. The loss comes from capacity, not sparsity. Weight-preserving compression also keeps the full model's attack surface, so quantization offers no protection against patches made on the public full-precision model. Finally, accuracy under a single random occluder predicts certified accuracy far better than clean accuracy (Spearman $\rho$ = +0.84 vs. +0.50), an attack-free check before deployment. ImageNette, where the full ResNet-50 is over-parameterized for its data, is the one setting in which smaller models certify more.

---


### 469. [Finance Last Exam: Can Frontier Agents Survive Senior Review on Practitioner-Built Financial Work?](https://arxiv.org/abs/2612.10511)

**<font color=#1a73e8>作者：</font>** Han Wu, Lu Zhang, Jihao Gu 等 30 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> As frontier AI agents advance on financial QA and structured workbook tasks, maintaining benchmark headroom while staying grounded in real-world economic work remains a central challenge; we show that forward, first-principles construction -- faithfully reproducing core institutional assignments -- naturally yields deeply unsaturated evaluations. We introduce Finance Last Exam, a benchmark of 28 long-horizon tasks (1,346 atomic checks, including 89 hard red-line gates) across five verticals -- PE & Fundamental Research (7), Investment Banking (3), Asset Management & Risk (6), Strategy Consulting & Commercial Due Diligence (6), and Insurance & Actuarial (6) -- spanning seven global and China markets. Co-created via value-chain decomposition and ~40 Task-World-Rubric interviews with senior practitioners from leading buy-side mega-funds, bulge-bracket banks, top-tier strategy consultancies, asset managers, and global insurers, each task pairs a terse Brief dispatch with a Detailed playbook over realistic offline data rooms (1-587 files), tagging checks across five capability dimensions and Mechanical vs. Judgment mode. Across eight frontier models graded by a blind three-family sandbox jury (< 0.5 pp net bias; zero false kills across 3 gold packages / 14 gates), hard gates cut Brief scores by 19.8-24.8 points (49.8 to 27.6; 0/8 >= 40/100), Detailed playbooks add +12.2 to +23.8 points, and full 28-task attribution exposes a +10.5 pp Brief scissors gap separating Mechanical (59.3%) from Judgment (48.8%) execution. We welcome contributions and collaboration from financial practitioners to expand the benchmark to additional verticals and core workflows; project overview and live leaderboard: this https URL.

---


### 470. [HiMat: Hierarchical Informativeness for Materials Discovery under Distribution Shift](https://arxiv.org/abs/2612.10520)

**<font color=#1a73e8>作者：</font>** Xiean Wang, Pin Chen  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Discovering new materials requires identifying candidates that expand the known material space beyond existing observations. In this work, we propose HiMat, a model-agnostic informativeness scoring method that quantifies hierarchical material novelty through composition, prototype, and geometry signals computed directly from unlabeled structures. We evaluate HiMat through multi-round discovery simulations on four materials datasets under explicit distribution shift, including two realistic discovery scenarios. First, we treat a materials database as a temporal sequence and evaluate how effectively informativeness signals extend exploration from historical materials to newly emerging materials. Second, we investigate high-temperature superconductor discovery, where the initial labeled set contains only low-Tc materials and the goal is to identify candidates with much higher Tc values. Across datasets and baselines, HiMat achieves the lowest test error at every round. On mp-20, it maintains the smallest temporal generalization gap across all rounds, reducing the gap to roughly half that of the strongest baseline in several rounds. On supercon3d, it recovers 87.5% of held-out high-temperature superconductors after a single round, compared with 15% to 51% for baseline methods. These results demonstrate that hierarchical novelty provides more effective guidance for discovering materials beyond the current labeled distribution than acquisition strategies based on limited novelty criteria.

---


### 471. [CoordAE: Representing Images as Coordinates for $E^4$fficient Reconstruction and Generation](https://arxiv.org/abs/2612.10521)

**<font color=#1a73e8>作者：</font>** Weichen Yang, Sifan Zhou, Yiwei Gao 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Diffusion transformers have advanced image generation through scalable architectures, improved learning objectives, and representation alignment. However, preserving more image detail in higher-dimensional latents can make their distributions harder to learn, while compensating with larger generators and longer training increases computational cost. This trade-off motivates image representations that support expressive decoding with compact generative variables. We introduce CoordAE, an image autoencoder that represents images as continuous sampling coordinates in shared learned feature grids. A flow-based Diffusion Transformer generates the coordinates, after which local bilinear interpolation constructs features for image decoding. This design places grid-based feature construction outside the iterative generative process and allows decoding features to expand without increasing the coordinate dimension. Multiple grid reads provide feature capacity at a fixed coordinate budget, while Gaussian coordinate perturbation trains reconstruction around encoded sampling locations. We examine the resulting quality--resource trade-offs through an $E^4$ perspective covering representation size, generator parameter count, training budget, and sampling cost. Reconstruction and generation ablations support the proposed design, complemented by visualizations of sample evolution during training. On ImageNet at $256^2$ resolution, CoordAE achieves a gFID of 1.67 with a 130M generative model and gFID of 1.45 with only 10 steps of sampling.

---


### 472. [Preferential dynamic modeling with forward-backward smoothing](https://arxiv.org/abs/2612.10526)

**<font color=#1a73e8>作者：</font>** Omid G. Sani, Mohammad Hosseini, Trisha Jha 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Estimating a secondary signal (e.g., behavior) from neural activity is central to both causal online decoding and non-causal offline inference. These involve three distinct estimation problems (one-step-ahead prediction, filtering, and smoothing) that differ in which observations are available for the estimation of each time step. However, existing two-signal latent state-space models typically target only a subset; e.g., Preferential Subspace Identification (PSID) targets one-step-ahead prediction. Here, we analytically extend PSID beyond causal prediction to support optimal filtering and smoothing of the secondary signal. We show that the presence of a secondary signal in PSID increases identifiability, allowing us to uniquely learn the quantities needed for the optimal Kalman update via reduced-rank regression, yielding our first contribution, PSID with filtering. We next design a forward-backward construction for smoothing, yielding our second contribution, PSID with smoothing. In simulations, we validate that both PSID with filtering and smoothing reach ideal performance. In non-human primate motor cortex data, PSID with smoothing consistently improves over PSID with filtering, which improves over one-step-ahead prediction with standard PSID. Finally, we show that the connection between PSID and its RNN-based nonlinear counterpart DPAD extends naturally to smoothing: applying our forward-backward formulation to DPAD yields DPAD with smoothing, which achieves competitive performance with leading methods on the Neural Latents Benchmark (NLB) in behavior decoding, held-out neural prediction, and forecasting across three datasets. Overall, this work provides a family of methods for prediction, filtering, and smoothing in the two-signal setting, spanning causal online decoding to offline inference, with theoretical grounding in linear and empirical validation in nonlinear settings.

---


### 473. [PatchLocks: Strand-Based Animal Fur Reconstruction with a Geometry-Conditioned Patch Diffusion Prior](https://arxiv.org/abs/2612.10527)

**<font color=#1a73e8>作者：</font>** Ziyue Zeng, Weijing Xie, Yiyan Wang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Learned strand priors drive human hair reconstruction, but they live on a shared scalp map. Animal bodies vary too much for one low-distortion map, and no captured strand data of fur exist, so existing multi-view methods optimize each animal for hours under human-hair priors. PatchLocks instead trains its own fur prior: a patch diffusion model conditioned on multi-view image features and the local skin geometry, trained on a synthetic fur dataset that we generate. Patches fit a furless mesh of any topology, and the prior, sampled at every location, supplies the strand shape and predicts the length inside the silhouette. A lightweight multi-view fit only has to set what the images observe: the flow, the rise of the visible fur, and the length at the silhouette. A groom of 1.2M strands takes 6.6-10.5 min on one GPU, without per-animal training. On held-out synthetic animals with ground-truth strands, skin-geometry conditioning and per-location sampling each lower the strand lift and shape errors, and the full pipeline roughly halves the Chamfer distance relative to growing a single fur swatch over the whole body. On the five NeuralFur animals, our grooms are on par with NeuralFur's in silhouette IoU and, rooted over the whole mesh, leave 14% of the visible paw skin uncovered, against 32%.

---


### 474. [Decide Motion Before Pixels: Planning Object Motion for Image-to-Video Generation](https://arxiv.org/abs/2612.10531)

**<font color=#1a73e8>作者：</font>** Ruoliu Yang, Baiang Li, Xin Lin 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Image-to-video (I2V) generation predicts how a scene evolves from an image and a text prompt. Current I2V models often generate incorrect motion despite realistic frames. On PisaBench, objects generated by Wan2.2-I2V-A14B take a median of 1.60,s to fall half of the real drop, against 0.23,s in the real videos. Five open-source models show three further failures: Inertia, ignoring opposite prompts; Confabulation, inventing hands or objects; and Entanglement, coupling camera and object motion. We attribute all four to one missing decision: no component explicitly decides which object moves and where it goes. MoPlan makes this decision before generating pixels. Stage 1 predicts a motion plan: the displacement of every first-frame object over four seconds in first-frame coordinates without camera motion. It learns from measured real motion, simulated motion and counterfactual pairs in which only the text decides which object moves. Stage 2 fine-tunes a video generator to follow measured plans, and Stage 3 adapts it to predicted plans with a trajectory reward. Under the same generation protocol, MoPlan cuts the half-fall time of Wan2.2-I2V-A14B from 1.60,s to 0.28,s and raises its Physics-IQ Verified score from 31.8 to 41.4, the highest among the methods we compare. It also improves \wanA on RigidBench and leads Morpheus in physical invariance (0.781).

---


### 475. [Infrared Anti-Submarine Detection for Underwater Vehicles: A Realistic Benchmark and Methodology](https://arxiv.org/abs/2612.10532)

**<font color=#1a73e8>作者：</font>** Guoyi Zhang, Yanjin Du, Zhengyao Zhao 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Small uncrewed underwater vehicles increasingly challenge conventional underwater surveillance due to low acoustic and magnetic signatures. Infrared anti-submarine detection uses thermal-wake imaging as complementary sensing: hydrodynamic displacement disturbs the cool-skin layer and creates detectable surface thermal signatures even without cooling-water discharge. Progress is hindered by lacking pixel-wise annotated real-world datasets and dedicated segmentation methods. Weak thermal responses and spatially discontinuous wake structures impede local vortex perception, while wind-driven vortices and thermal fronts can look locally similar, requiring large-scale contextual reasoning. We establish AVP-IR-Wake-Seg, a large-scale real-world benchmark of 59,607 pixel-wise annotated infrared images collected over three years, covering diverse vehicle types, locations, and environmental conditions, with an environment-aware protocol: calm, windless training and wind-wave testing. We propose LRNet, a human-vision-inspired network progressively integrating fine-grained local vortex perception with global feature-correlation reasoning. Label-decoupled supervision and detail-body feature fusion aid faint vortex localization; LG-Adapter injects local representations into a pretrained Transformer for global wake recognition and background discrimination. LRNet outperforms 31 state-of-the-art methods across all 11 evaluation metrics. Camouflaged object detection and infrared small target detection benchmarks further validate the semantic interaction mechanism. Upon acceptance, the benchmark will be available at this https URL.

---


### 476. [PGSeg: Color-Prompted Generative Segmentation with Palette-Guided Refinement](https://arxiv.org/abs/2612.10535)

**<font color=#1a73e8>作者：</font>** Xiangtian Guo, Zhenyuan Chen, Xiang Li 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Image generation models are capable of producing segmentation masks directly from color prompts. This paradigm allows a single frozen model to support arbitrary class vocabularies and encode multiple classes in one generation, as categories are specified by prompts rather than network weights. Nonetheless, it is difficult to balance segmentation accuracy and computational cost: multi-step sampling incurs heavy overhead with limited accuracy gains, while reducing sampling steps leads to large regions with weak color responses. We present Palette-Guided Generative Segmentation (PGSeg), trained with mixed long-tailed timestep sampling and a finite RGB palette. The palette not only packs multiple classes into a single generation request but also makes predictions verifiable by matching decoded masks against target colors. In our palette-guided few-step inference, corrective signals obtained from verification are fed back to the latent state before the second prediction to recover region coverage. PGSeg achieves state-of-the-art accuracy among diffusion-based methods on COCO-Object (66.36 mIoU), COCO-Stuff (54.41 mIoU), and ADE20K (64.41 mIoU). Across five open-vocabulary benchmarks, it reaches an average mIoU of 42.63, surpassing DiGSeg by 2.79 points on average and up to 6.23 points on PC-459, while running $1.26\times$, $8.16\times$, and $11.82\times$ faster than DiGSeg, SenseNova-Vision, and full sampling, respectively. Code is available at this https URL.

---


### 477. [S$^2$TA: Semantic-Structural Topology Alignment for Backdoor Detection in Text-to-Image Diffusion Models](https://arxiv.org/abs/2612.10542)

**<font color=#1a73e8>作者：</font>** Wancheng Zhang, Juan Wen, Wanli Peng  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recent studies have shown that text-to-image diffusion models are highly vulnerable to backdoor attacks that implant stealthy triggers to manipulate model outputs. Previous detection methods primarily rely on macroscopic output consistency or global activation and attention statistics. However, these global metrics easily dilute highly localized backdoor signatures, failing against advanced attacks with localized weight edits or multimodal poisoning. To address this issue, we introduce a backdoor detection framework named Semantic-Structural Topology Alignment (S$^2$TA), based on the insight that backdoor prompts typically disrupt localized semantic faithfulness and structural layout topology. Specifically, we intercept cross-attention maps during denoising to audit token-local semantic alignment via Hierarchical Latent Attentional Alignment (HLAA) and evaluate structural topology consistency against linguistic dependency graphs via Graph Consistency Token Alignment (GCTA). The token-level anomaly scores are then aggregated using a max-over-token pooling mechanism to capture the peak backdoor signature. Extensive experiments across five representative backdoor attack scenarios demonstrate that S$^2$TA significantly outperforms existing detection methods.

---


### 478. [ProgStyle: Image Style Transfer via Progressive Filtering Attention](https://arxiv.org/abs/2612.10546)

**<font color=#1a73e8>作者：</font>** Hongda Liu, Xianke Qiang, Yang Yong 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Attention mechanisms have achieved remarkable results in image style transfer due to their ability to model long-range dependencies. However, this feature-intensive modeling paradigm suffers from two limitations. (1) It computes attention between content tokens and all style tokens, including irrelevant ones, leading to suboptimal stylization results. (2) Global attention introduces significant computational overhead due to its quadratic complexity. Therefore, accurately selecting style tokens relevant to the current content query while avoiding redundant similarity computations remains a key challenge. However, directly identifying the most relevant style tokens in a single step is difficult due to the complex content-style correspondence. To address this issue, we propose a Progressive Filtering Transformer (PFT), instantiated as ProgStyle, which progressively filters out irrelevant style tokens across stylization rounds via Progressive Filtering Attention (PFA). PFA links attention maps across adjacent rounds to improve the consistency of content-style matching, enabling the model to focus on more informative style tokens while suppressing irrelevant ones. As a result, ProgStyle reduces computational cost while improving stylization quality. Extensive qualitative and quantitative experiments demonstrate that ProgStyle outperforms state-of-the-art methods in both effectiveness and efficiency.

---


### 479. [Capturing the Informativeness of Spoken Code-Switched Conversations: A Case Study of Mandarin-English Discourse Styles](https://arxiv.org/abs/2612.10569)

**<font color=#1a73e8>作者：</font>** Ziyuan Chen, Julia Hirschberg  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Understanding how multilingual speakers manage conversational information flow requires moving beyond individual utterances to capture broader discourse dynamics. We introduce a novel framework for interpreting the informativeness of code-switched speech, and apply it to the Mandarin-English SEAME corpus. We combine acoustic-prosodic and discourse features, including dialogue acts, discourse topics, and code-switching (CSW) style metrics, through temporal transition modeling and graph embeddings, to identify four interpretable discourse states defined primarily by multilingual style, discourse content, and function. Transitions between these states suggest that informativeness fluctuates in structured, recurring patterns, implying that CSW is not a form of random stylistic variation, but rather a potential mechanism for managing information flow in multilingual speech. Such macro-level conversational dynamics could have implications for modeling multilingual speech in other language pairs and conversational settings.

---


### 480. [Factor Forcing: Distillation Beyond Teacher Matching for Streaming Talking Avatars](https://arxiv.org/abs/2612.10571)

**<font color=#1a73e8>作者：</font>** Zhizhuo Yin, Yuyang Wang, Pan Hui  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Current video distillation methods match the generation behavior of a large diffusion teacher with a few-step student. For streaming talking avatars, however, teacher matching alone does not explicitly enforce the task properties required at deployment: the student may produce speech-inconsistent lip motion or lose the identity specified by the reference image during autoregressive rollout. To address the issue, we introduce Factor Forcing, a distillation framework that augments teacher matching with explicit target-factor supervision for lip synchronization and identity preservation. However, directly applying pretrained pixel-space models such as SyncNet and ArcFace would require decoding predicted videos through a heavyweight VAE during optimization, which is computationally expensive and memory-intensive. We therefore introduce Latent Factor Proxies (LFPs), lightweight vision transformers trained to approximate these task-specific representations directly from video latents. The frozen proxies provide differentiable factor supervision while avoiding pixel-space decoding in the generator training loop, thus provide high fidelity while being efficient. Experiments show that, at the 1.3B scale, Factor Forcing improves the reported task-fidelity metrics over the same-scale state-of-the-art baselines and the 14B generative teacher, while improving frame-level perceptual quality over the same-scale baseline. Compared with larger 14B avatar models, it achieves competitive task fidelity with less than 1/10 of their per-frame inference latency. Ablations further indicate that ODE warmup is an important stage for acquiring audio-conditioned lip dynamics, whereas DMD-side lip supervision mainly preserves them during self-forced adaptation.

---


### 481. [Scaling Event-Based Deblurring Supervision via Event-Guided Reblurring](https://arxiv.org/abs/2612.10575)

**<font color=#1a73e8>作者：</font>** Yuhwan Jeong, Hoonhee Cho, Kuk-Jin Yoon  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Event-based motion deblurring datasets, particularly those containing real motion blur, remain limited in scale and difficult to expand due to the need for dedicated, synchronized data acquisition. Pooling existing datasets is a straightforward way to increase supervision, but source-specific event statistics and blur formation may limit the effectiveness of their blurry observations for a fixed target-domain task. We propose ReBlurED, a target-trained event-conditioned diffusion framework that learns the target-domain conditional blur distribution from real target triplets. Given external sharp-event pairs, ReBlurED preserves their scene and motion content while replacing the corresponding source blurry observations with target-calibrated samples. Blur Kernel Guidance incorporates spatially varying event cues into the diffusion process. Once trained, a single ReBlurED model can reblur pairs from multiple external datasets without source blurry observations or per-source retraining, while event-window variation produces multiple blur extents from each sharp image. ReBlurED consistently improves performance across four deblurring backbones, demonstrating the effectiveness of target-calibrated blurry-observation replacement for reusing external sharp-event data.

---


### 482. [Translating Editorial Requirements into Traceable Architecture: Toward a Structurally Robust and Verification-Aware Agentic News Pipeline](https://arxiv.org/abs/2612.10600)

**<font color=#1a73e8>作者：</font>** Ziyuan Chen  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Writing an AI news agent sounds trivial---one of those applications generated from a single prompt---until editorial promises such as ``fresh,'' ``important,'' and ``verified'' call for operational meanings. We describe how we iteratively developed and operated an agentic news pipeline over the past three months, transforming a monolithic weekly-digest prompt into multi-stage workflows with explicit curation, evidence assessment, copywriting, validation, and rendering stages. We trace four episodes in which failures in coverage, candidate preservation, status semantics, and prose quality led to new data fields, handoff rules, and authoritative sources of instruction. This history involves two agentic roles: a production agent that operates the news workflow, and a development agent that translates review of its outputs into changes to instructions, contracts, and code under human direction. The case shows how recurring editorial failures became explicit pipeline structure through agent-assisted software engineering, while design authority and publication responsibility remained human.

---


### 483. [Compact CSG Abstraction of 3D Shapes with Differentiable Half-Space Primitives](https://arxiv.org/abs/2612.10607)

**<font color=#1a73e8>作者：</font>** Jiyeop Kim, Byeonggyeol Choi, Jongwoo Lim  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Shape abstraction methods face a trade-off between compactness and accuracy. Primitive-based abstraction methods use a few hundred parameters, but their accuracy is limited by the expressiveness of each primitive. Convex decomposition methods achieve high accuracy but require tens of thousands of parameters because concave regions must be approximated by many convex pieces. Moreover, both families represent a shape as a union of primitives or convex pieces, which limits their structural expressiveness. To overcome these limitations, we present DASH (Differentiable Assembly of Smooth Half-spaces), a Constructive Solid Geometry (CSG) representation that combines convex bodies of learnable half-spaces with smooth Boolean operators. Unlike conventional parametric primitives, each convex body is not restricted to a fixed number of parameters, and concave regions are represented by subtracting a few convex bodies. The resulting tree defines a single closed-form signed distance field (SDF) and can therefore be fitted to a target shape by gradient-based optimization. We initialize the tree by convex decomposition-based Alternating Sum of Volumes (CD-ASV), which recursively decomposes the target shape into convex bodies combined by alternating difference and union operations. After fitting, a coarse-to-fine pruning procedure removes redundant hyperplanes through a differentiable parsimony loss, greedy removal, and shared-hyperplane factorization. On four benchmarks, our method achieves the highest accuracy among the compared methods, with a parameter count of the same order of magnitude as that of primitive-based abstraction methods.

---


### 484. [PointSimAD: Training-free Zero-shot 3D Anomaly Detection via Intrinsic Self-similarity](https://arxiv.org/abs/2612.10611)

**<font color=#1a73e8>作者：</font>** Kaiqiang Li, Jin Wan, Mingle Zhou 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Zero-shot 3D anomaly detection (ZS-3DAD) aims to detect and localize anomalies in unseen object categories without requiring target-category training samples, making it particularly attractive for data-scarce industrial inspection. However, existing ZS-3DAD methods often rely on external auxiliary data to adapt pretrained models to the industrial domain, making their performance sensitive to the distribution of such data. In this paper, we propose PointSimAD, a training-free framework for ZS-3DAD that requires no fine-tuning with external industrial data and directly exploits the intrinsic structure of target point clouds. Specifically, we introduce a structural fingerprint that encodes local geometry, global shape, and spatial distribution into a sample-level descriptor. Based on this structural fingerprint, a structure-aware point grouping module adaptively determines the local structural granularity and partitions the point cloud into local point sets. A frozen 3D encoder then encodes the resulting local point sets into patch-level feature representations. By comparing each patch feature with similar features within the same object, we assess intra-object structural consistency and detect and localize anomalies based on the resulting local inconsistency. Extensive experiments on three 3D anomaly detection benchmarks demonstrate the effectiveness of PointSimAD.

---


### 485. [MemWin: Training-Free Online Inference for Feed-Forward 4D Models on Long Videos, and What Benchmarks Miss](https://arxiv.org/abs/2612.10626)

**<font color=#1a73e8>作者：</font>** Runguo Li, Xuhan Sheng, Ruoyu Wang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Feed-forward 4D models reconstruct dynamic scenes by answering point queries, but they are trained on clips of tens of frames, while real videos run to thousands. Encoding a long video whole exhausts GPU memory, and the official long-video modes split it into chunks that each predict at their own scale or hand tracks from chunk to chunk, so their accuracy drops sharply as videos grow. Each mode breaks one of two requirements of point tracking: every track keeps its identity from the query frame, and all predictions share one scale. We propose MemWin, a training-free online inference scheme that restores both: every window keeps the query frame and a memory of keyframes spread over the entire past, and is registered to one scale through the query frame. MemWin runs at constant GPU memory, plugs into four 4D models without retraining, and improves both official modes on nearly every test set, raising 3D tracking accuracy (APD) by up to 0.64 at 2000 frames. A controlled study, confirmed by predictions fixed in advance on unseen data, also exposes a blind spot of current benchmarks: offline, one encoding of a few evenly spread frames with interpolated tracks matches dense inference up to 1000 frames at a fraction of its cost, because even ground truth interpolated from 32 frames scores 0.92 APD or higher. We therefore build HOT3D-Long, real hand-object videos whose short bursts of motion defeat interpolation; there, as on 2000-frame synthetic videos, dense inference such as MemWin pays off. We recommend MemWin for online use, sparse uniform encoding as the offline baseline, and benchmarks that test the motion interpolation misses.

---


### 486. [StudentProbe: What Survives Distillation in Training-Free Video Diffusion Acceleration](https://arxiv.org/abs/2612.10628)

**<font color=#1a73e8>作者：</font>** Runguo Li, Zhixuan Liang, Xuhan Sheng 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video generation is increasingly served by distilled students---few-step and autoregressive models that produce a clip in a handful of network calls---yet the training-free accelerators deployed on them, from feature caches to sparse attention, were designed and calibrated on 30--50-step teachers. Whether these accelerators survive distillation has so far been assumed rather than measured. We introduce StudentProbe, to our knowledge the first protocol that measures each student against its own teacher under controlled conditions: at matched noise level, on the states the student actually visits and on one GPU type, with predictions registered before held-out tests on a new family, scale, prompt set and GPU. Recent work concludes that distillation leaves little redundancy or sparsity to exploit; StudentProbe shows the opposite at the level of the network: students keep their teachers' attention concentration and features. What changes is the sampling grid, whose few wide steps remove step-to-step redundancy and amplify early errors, and the system, where the decoder and the attention kernel now cap the gain. This single picture explains why cache signals calibrated on teachers mis-rank the steps a student can skip, and why block-sparse attention over position blocks, even with oracle selection or compensation, drifts further than running one step fewer at equal latency. StudentProbe replaces teacher-side calibration with a few minutes of measurement on the student that predicts the speedup and the lowest-drift skip positions; guided by it, released components set a reference point of 2.5--3.5$\times$ end to end on four students, at a measured cost in motion (all four) and aesthetics (three) on untouched prompts. We will release StudentProbe and its full registration record.

---


### 487. [DNMPL: Dual-Negative Multimodal Prompt Learning for Few-Shot Out-of-Distribution Detection](https://arxiv.org/abs/2612.10632)

**<font color=#1a73e8>作者：</font>** Jiahuang Yang, Chun Zhou, Yuhao Wang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Out-of-distribution (OOD) detection aims to recognize in-distribution (ID) samples while rejecting inputs that do not belong to any known category. CLIP provides rich transferable visual-semantic knowledge for few-shot OOD detection, where only a small number of labeled ID samples are available. However, existing CLIP-based methods introduce negative evidence mainly through textual semantics, while both positive and negative concepts are evaluated using a single visual representation optimized for ID recognition. This lack of complementary visual-side evidence makes it difficult to distinguish ID samples from near-OOD samples that resemble known categories in appearance or context. We propose Dual-Negative Multimodal Prompt Learning (DNMPL), which models negative evidence in both the visual and semantic spaces. DNMPL learns a positive visual branch that preserves ID alignment and a gradient-reversed negative branch that provides a controlled complementary visual state. It further constructs confusion-guided negative semantics from ID prediction statistics. The positive and negative visual states are jointly evaluated against ID and negative semantic references to form a unified OOD score. Without auxiliary OOD data or external semantic resources, DNMPL achieves state-of-the-art performance among the compared few-shot methods. Compared with the strongest few-shot baseline for each metric, DNMPL improves FPR95/AUROC by 2.01/0.41 points on the standard benchmark and by 4.81/3.39 points in the more challenging near-OOD setting.

---


### 488. [FusedSpaceFed: Enhanced Federated Learning Through Dual-Space Data Fusion](https://arxiv.org/abs/2612.10635)

**<font color=#1a73e8>作者：</font>** Antonio Di Cecco, Carlo Metta, Luigi Amedeo Bianchi 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> FusedSpaceFed addresses heterogeneous client data in federated image classification. Each client retains a private multiscale encoder and uses a shared decoder to add a learned correction to the original input. Local training alternates an encoder-only reconstruction warm-up with end-to-end classification. At a fixed model state, we express the change in classifier-gradient dispersion as the sum of an added variance and a covariance term. We test the method on twelve MedMNIST datasets, natural writer-level FEMNIST, and five-domain Digits. FusedSpaceFed achieves its clearest accuracy gains under severe label skew and improves over a FedAvg variant matched for active parameters and counted training FLOPs on Digits. Gradient probes show that absolute dispersion can decrease with little change in normalized dispersion or directional agreement.

---


### 489. [SparCity: Grounding 3D Generative Priors with Sparse Satellite Observations for Training-Free City-Scale Gaussian Splatting](https://arxiv.org/abs/2612.10655)

**<font color=#1a73e8>作者：</font>** Yixiao Wang, Xuejun Huang, Yi Wan 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reconstructing navigable 3D urban scenes from satellite imagery is pivotal for digital twins yet hindered by the extreme perspective extrapolation of near-nadir orbital views, which capture horizontal layouts but leave vertical facades heavily foreshortened or occluded. While per-scene optimization collapses without dense multi-view sequences for initialization, feed-forward 3D generative models lack metric physical grounding, causing elevation drift and distorted building footprints. To resolve this tension, we propose SparCity, a training-free framework that steers a frozen 3D generative prior with sparse satellite observations to reconstruct metric-accurate, city-scale 3D Gaussian Splatting (3DGS) scenes. SparCity first lifts stereo digital surface models (DSMs) into an observation-anchored surfel scaffold, establishing a stratified prior that anchors observed surface geometry while delineating free space and unobserved regions. To complete unobserved regions, we design a unified satellite-anchored local routing cross-attention mechanism that projects 3D spatial queries to image coordinates across structural geometry and appearance latent generation, strictly anchoring observed rooftops to physical satellite pixels while routing auxiliary oblique views to guide generative facade completion. Finally, an observation-guided residual color calibration step aligns decoded Gaussians with source satellite views, eliminating generative color drift and restoring authentic radiometric appearance. Extensive evaluations on US3D and IARPA benchmarks confirm that SparCity outperforms existing satellite reconstruction and 3D generation baselines in geometric accuracy and walkthrough realism. Notably, with as few as two satellite images, SparCity scales seamlessly to expansive, 5 km^2 navigable urban blocks on a single consumer-grade GPU without task-specific training.

---


### 490. [Asymmetric Temporal Modulation Distillation for Streaming Multi-Frame Infrared Small Target Detection](https://arxiv.org/abs/2612.10663)

**<font color=#1a73e8>作者：</font>** Xiang Zhou, Ruojing Li, Yingqian Wang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multi-frame infrared small target (MIRST) detection requires both effective use of temporal evidence to distinguish dim targets from dynamic clutter and efficient frame-wise inference for practical deployment. Temporal-window methods preserve fine-grained evidence but require multi-frame buffering and redundant computation over overlapping windows, whereas streaming detectors support efficient long-horizon modeling through one-pass processing and cached states but may attenuate weak target cues through recurrent compression. To bridge this accuracy--efficiency gap, we propose Asymmetric Temporal Modulation Distillation (ATMD), which transfers temporal discrimination from Temporal Guided Spatial Mamba Network (TGSMNet), a temporal-window teacher that converts window-level temporal evidence into spatial modulation, to TGSMNet-S, a lightweight streaming student that preserves the same spatial-recalibration mechanism through recurrent state updates. Despite their different temporal mechanisms, both models expose temporally generated scale--shift coefficients that form a functionally aligned distillation interface without architecture-specific feature matching. Through this interface, ATMD imposes teacher-relative directional constraints that penalize student coefficient deficits in target regions and excesses in background regions. Across three public MIRST benchmarks, TGSMNet achieves favorable target-recovery and false-alarm trade-offs, while TGSMNet-S retains competitive detection using 73.4\% fewer parameters and 75.7\% fewer GFLOPs, with up to 5.1$\times$ higher throughput and 4.4$\times$--8.3$\times$ lower peak memory than its teacher.

---


### 491. [The more the better? Multisensory redundant mappings to convey information in abstract visualizations](https://arxiv.org/abs/2612.10668)

**<font color=#1a73e8>作者：</font>** Alejandro Rey, Andrea Bellucci, Paloma Díaz 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Immersive technology like Virtual Reality enables the integration of multisensory stimuli in data visualizations, enhancing comprehension and decision-making, especially when the visual channel is overloaded or ambiguous. While most Immersive Analytics (IA) applications rely on visual-centric approaches, multisensory feedback remains rare, and few studies have explored non-visual senses as conventional channels for data representation. Existing work often focuses on sensory substitution rather than leveraging the potential of redundant multisensory codification. This study addresses this gap by investigating the combined use of visual, auditory, and haptic stimuli for encoding data in a simple abstract visualization. We conducted a within-subjects study (n = 52) using a 3D point-cloud visualization to evaluate how redundant codifications (node radius, pitch, and vibration intensity) influence task efficiency, accuracy, and user workload. We also studied behaviour and user experience when presented with the different combinations of stimuli. Our findings show that redundant mappings positively affect performance metrics in situations where the visual modality might be compromised. The user experiences varied, underscoring the need for tailored training and adaptation to artificial sensory codifications such as vibration. While limited to simple visualizations, this study provides insights into designing effective multisensory redundant codifications.

---


### 492. [ACuRe: Adaptive Curvature-Aware Rewiring for Heterophilic Node Classification](https://arxiv.org/abs/2612.10670)

**<font color=#1a73e8>作者：</font>** Truong Viet Vu, Ngo Hoang Tu, Tran Thien Thanh 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Message-passing graph neural networks often struggle on heterophilic graphs because adjacent nodes can provide incompatible evidence and structural bottlenecks can restrict information flow. We propose ACuRe, an adaptive curvature-aware rewiring framework that combines structural and semantic edge evidence and infers latent edge roles from a Gaussian mixture whose size is selected by the Bayesian information criterion. ACuRe learns edge reliability together with node-wise fusion of three views: the original graph, the rewired graph, and a hop-separated expert that receives a node-level curvature profile. Iterative pseudo-label refinement updates the semantic evidence and partition during training. We evaluate ACuRe on five heterophilic benchmarks and the homophilic Cora control, using 15 runs for each heterophilic dataset and three runs for Cora. With GCN, GATv2, FAGCN, and GraphSAGE backbones, ACuRe improves on its matched vanilla backbone in all 20 heterophilic comparisons, by 0.97 to 31.07 points, and every improvement remains significant after Holm adjustment. Across all evaluated methods, ACuRe variants achieve the highest and second-highest means on all five heterophilic datasets. On Roman-Empire, component ablations of ACuRe-GCN attribute most of its gain to the curvature-profiled expert view, whereas random edits with a matched budget or candidate domain lower its accuracy by at most 0.44 points.

---


### 493. [LE-Filter: Reimagining 3D Point Cloud Denoising through Bijective Latent Evolution](https://arxiv.org/abs/2612.10681)

**<font color=#1a73e8>作者：</font>** Yang Meng, Shihao Qi, Yushi Li 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Serving as the indispensable cornerstone of spatial perception, 3D point clouds are central to spatial perception, yet raw measurements are inevitably corrupted by noise that degrades geometric structure. Recent point-cloud denoising methods based on Invertible Neural Networks (INNs) perform filtering in latent space and provide an alternative to direct coordinate regression. However, their geometric guidance can become unreliable when local graph connectivity is distorted by severe noise, and commonly used point-set objectives such as Chamfer Distance may still permit uneven point distributions. To address these limitations, we propose LE-Filter, a dual-stream denoising framework that combines an invertible latent transformation engine with complementary geometric conditioning and Earth Mover's Distance supervision. Specifically, a graph-free Local Geometric Encoder, stabilized by Geometric Affine Modules, captures local geometric cues, while a Relational Topology Aggregator models neighborhood relations. Their fused features condition the latent transformation, after which designated noise components are suppressed before inverse reconstruction. EMD is used as a one-to-one point-set matching objective for the reconstructed cloud. Experiments on the PUNet benchmark show that LE-Filter achieves competitive geometric accuracy while maintaining favorable point-distribution uniformity across different noise levels. Experiments on the PUNet benchmark show that LE-Filter achieves competitive geometric accuracy while maintaining favorable point-distribution uniformity across different noise levels.

---


### 494. [Extracting Parameters from Deep Transformers](https://arxiv.org/abs/2612.10685)

**<font color=#1a73e8>作者：</font>** Xiaoen Lin, Ruijie Ma, Jiaming Liu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We recover the attention and feed-forward projection matrices of a deep causal Transformer, up to the transformations that leave its function unchanged, from chosen post-embedding inputs and final residual vectors. Previous work recovered one block and shallow stacks, the deepest with six layers. We separate attention heads from short sequences by exploiting the low rank of their value-output maps, and identify SwiGLU neurons from the first- or second-order variation of the leading response. The components are then fitted together, and the layer order follows from head-neuron interactions with one unknown per pair, which permits a matrix-free solve. Several steps are nonlinear searches whose success we verify numerically rather than prove. Under the separation conditions stated in the paper, binary64 forward evaluations recovered every projection in every layer and assigned every head and neuron to its layer, for randomly initialized pre-RMSNorm Transformers with rotary position encoding from 12 to 24 layers at hidden width 32 and from 8 to 12 layers at hidden width 128, the largest with 1.97 million weights. The largest errors were 8.10e-6 in the aligned weights and 1.04e-6 in held-out outputs.

---


### 495. [Local Causal Discovery from Multiple Interventional Datasets with Latent Variables](https://arxiv.org/abs/2612.10686)

**<font color=#1a73e8>作者：</font>** Xingyu Liu, Zheng Li, Feng Xie 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Local causal discovery aims to identify the direct causes and effects of a target variable without reconstructing the entire causal graph. Most existing local methods focus on a single observational dataset, whereas methods for multiple interventional datasets with latent variables primarily seek global graph recovery. We study local causal discovery from multiple hard-intervention datasets with unknown intervention targets and latent variables, allowing interventions on the target itself. We propose Multi-Intervention Local Causal Structure Learning (MILCS), a recursive two-stage method that learns local structures within dataset-specific Markov blankets and integrates them across datasets. By exploiting intervention-induced differences among these structures, MILCS prunes spurious adjacencies and refines endpoint marks to obtain a partially oriented local structure around the target. We establish its correctness under standard causal discovery assumptions and a conservative intervention family. Synthetic experiments demonstrate accurate local discovery with substantially fewer conditional independence tests than global baselines, while applications to protein-signaling and single-cell perturbation data demonstrate its practical effectiveness.

---


### 496. [PRESS: Pooled Regional Gene Expression for Nuclear Instance Segmentation and Subtyping in H&E Images](https://arxiv.org/abs/2612.10692)

**<font color=#1a73e8>作者：</font>** Yi Tian, Ruiyang Yan, Ruochen Liu 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> In digital pathology, hematoxylin and eosin (H&E) images reveal the shapes and positions of individual nuclei, yet nuclei from different cell subtypes can look alike. Spatial transcriptomics helps distinguish these subtypes by measuring gene expression at spots, each covering a small group of cells at a known location. However, dense spot profiling is costly, so some studies collect a single pooled RNA profile per region of interest (ROI). This profile can indicate which subtypes are present but cannot locate their nuclei. Using RNA only to label existing masks leaves segmentation dependent on visual morphology. A subtype that dominates an individual ROI may still be omitted from the prompt list if it rarely dominates during training. We present Pooled Regional Gene Expression for Nuclear Instance Segmentation and Subtyping in H&E Images (PRESS). PRESS uses each ROI's pooled RNA profile and a labeled single-cell reference to select subtype prompts that guide the segmentation and labeling of individual nuclei in the paired H&E image. Its minority-aware adapter gives the dominant subtype in a training ROI extra weight when that subtype seldom dominates other ROIs. We evaluate PRESS by pooling Xenium RNA counts per ROI while retaining individual nuclear annotations. Across five inference runs, PRESS achieves mean subtype macro-F1 scores of 31.51% in breast, 29.60% in ovary, and 23.84% in pancreas. With visual weights and candidate boxes fixed, regional guidance improves macro-F1 over image-only inference in all three organs. For the three ovarian subtypes with the fewest annotated training nuclei, minority-aware training and checkpoint selection raise macro-F1 from 9.48% with composition-only training to 21.15%.

---


### 497. [When Patch Grids Agree on the Wrong Point](https://arxiv.org/abs/2612.10693)

**<font color=#1a73e8>作者：</font>** Chengzhu Zhang, Zixin Jia, Qianyi Zhou 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Two queries of a posed indoor RGB-D map can retrieve the same wrong 3D point because they share a draw of the descriptor gallery. We measure excess wrong agreement by comparing shared-draw risk with the risk under independent pairing of gallery indices, preserving each query's winner frequencies within a finite bank. On 57 packets from 11 TUM recordings, we reconstruct high- and low-coherence support schedules with identical per-view offset frequencies and score both banks by standard cosine. At 3 cm the high-minus-low excess is +8.32 percentage points (pp) [3.38, 14.07] for ResNet-50 and +0.90 pp [-0.30, 2.01] for DINOv2-S/14 (marginal 95% recording-bootstrap intervals). The ResNet-50 interval clears the 1 pp practical margin while its either-query error change remains unresolved. For DINOv2-S/14 the excess interval spans zero and 1 pp, while either-query error increases by +4.69 pp [2.74, 6.58]. In a separate cosine replay on two other checkpoints, a raw-mean gallery lowers same-wrong-point risk against uniform-offset risk and raises it against fixed zero offset. For ConvNeXtV2-B, either-query error also rises by 16.52 pp against zero offset and oracle-projected pose success falls from 79 to 47 of 114 attempts. Shared agreement and geometric quality can move in different directions under the same gallery intervention.

---


### 498. [ProstCam: Interpretable Prostate Cancer Detection in Micro-Ultrasound under Weak Concept Supervision](https://arxiv.org/abs/2612.10694)

**<font color=#1a73e8>作者：</font>** Obed Dzikunu, Mohamed Harmanani, Zhuoxin Guo 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Purpose: Micro-ultrasound (muUS) is a high-resolution, accessible alternative to MRI for guiding prostate biopsies, but its interpretation requires specialized expertise and relies on subjective clinical risk scoring (PRI-MUS). Existing deep learning models for clinically significant prostate cancer (csPCa) detection offer limited interpretability. We propose ProstCam, an interpretable model that predicts csPCa through clinician-defined visual patterns and generates spatial risk maps without manual concept annotations or pathology-based spatial supervision.
Methods: ProstCam predicts 11 PRI-MUS visual patterns from each muUS frame, which feed into separate branches for risk scoring and cancer detection. These concepts are learned weakly from routine operator-assigned risk scores. To account for grading uncertainty between adjacent scores, biopsy tumor percentage is used to soften borderline targets. Spatial evidence maps are generated via signed Grad-CAM. ProstCam was evaluated on 2,161 biopsy cores (155 patients) across three medical centers using leave-one-center-out validation.
Results: Using images alone, ProstCam matched black-box models and outperformed the strongest interpretable baseline (72.0% vs. 62.9% AUROC, p < 0.001). Incorporating age and PSA yielded the best performance at both core and patient levels. Predicted concepts showed greater clinical agreement than the leading baseline (64.6% vs. 52.7% AUROC, p < 0.01). ProstCam distinguished cancer within identically scored intermediate-risk cores (68.7% AUROC), while target softening improved high-risk core AUROC by 4.5 percentage points.

---


### 499. [TanField: Local Geometric Reference Fields for Training-Free 3D Anomaly Detection](https://arxiv.org/abs/2612.10699)

**<font color=#1a73e8>作者：</font>** Ning Zhu  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Detecting subtle 3D surface defects requires distinguishing geometric deviations from variations in sampling, visibility, and normal shape. We present TanField, a training-free 3D anomaly detector that operates directly on normal reference scans, without neural networks, external pretraining, or synthetic anomaly supervision. Given an aligned query and reference, TanField measures local geometric deviations through spatial displacement, tangent-plane deflection, and surface-normal tilt, with scales estimated from the observed geometry. A geometry-derived boundary confidence reduces unreliable normal responses near open scan boundaries. To accommodate normal shape variation, TanField evaluates reference templates independently and combines their anomaly fields through a pointwise minimum. Robust score calibration and multi-scale neighborhood aggregation yield point-level and object-level anomaly scores. Using four normal references per category, TanField achieves object-level and point-level AUROC of 91.60% and 97.20% on Real3D-AD, and 94.05% and 98.42% on Anomaly-ShapeNet, respectively. These results demonstrate the effectiveness of explicit surface geometry for rigid 3D anomaly detection.

---


### 500. [Don't Put New Wine in Old Bottles: Goal-Conditioned Redesign for Creative Ads via Design Knowledge Transfer](https://arxiv.org/abs/2612.10704)

**<font color=#1a73e8>作者：</font>** Minyan Luo, Fan Tang, Meng Zhao 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Existing reference-based creative transfer tends to remain close to the scene and composition of the reference. Even when an advertising goal is supplied, the reference image remains the stronger condition and the goal does not decide what is redesigned. To bridge this gap, we propose goal-conditioned redesign by Concept-Knowledge Design Encoding, recording the creative role to keep and the elements to redesign; this design knowledge, rather than the reference image, is transferred to the new product. Goal-Conditioned Design Transfer redesigns the scene, objects and slogan from the design knowledge, the product and the goal. Furthermore, to test that the knowledge records the role rather than one picture, multi-level verification reconstructs the reference, checks each output and compares outputs across products. On 232 reference-product pairs, our method achieves better idea consistency and goal communication compared with existing methods. Besides, we set up a new evaluation protocol for delayed recall of the advertising goal, showing that our method outperforms state-of-the-art methods and commercial models both immediately and one day later.

---


> [!TIP]
> 当前位于：**451-500**（第 10/14 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | **451-500** | [501-550](./part-11.md) | [551-600](./part-12.md) | [601-650](./part-13.md) | [651-679](./part-14.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
