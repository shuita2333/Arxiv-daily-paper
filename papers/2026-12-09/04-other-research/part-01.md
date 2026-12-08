# 📦 其他研究 | 2026年12月09日

> 本类共 **679** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**1-50**（第 1/14 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：**1-50** | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-600](./part-12.md) | [601-650](./part-13.md) | [651-679](./part-14.md)

---

### 1. [Context-Enriched Graph Neural Networks for EV Charging Station Energy Demand Forecasting](https://arxiv.org/abs/2612.07986)

**<font color=#1a73e8>作者：</font>** Lydia Douaidi, Latifa Aya Zekri, Sidi-Mohammed Senouci 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Efficient management of electric vehicle charging station (EVCS) networks is essential to ensure grid stability and sustainable urban mobility. Accurate load forecasting supports operators in balancing energy consumption, handling variable demand, and planning infrastructure expansion. However, existing forecasting methods often neglect spatial dependencies among stations, or insufficiently exploit heterogeneous urban data, limiting prediction accuracy. This paper proposes a spatio-temporal graph neural network (STGNN) framework that integrates heterogeneous features, historical load profiles, points-of-interest distributions, and population density into static spatial graphs for EVCS forecasting. Four advanced STGNN architectures, Multivariate Time Graph Neural Network (MTGNN), Attention-Based Spatio-Temporal Graph Convolutional Network (ASTGCN), Spatio-Temporal Convolution (STConv), and Attention Temporal Graph Convolutional Network (A3TGCN), are systematically benchmarked against temporal baselines, Long Short-Term Memory (LSTM) and Gated Recurrent Unit (GRU). Experiments on two geographically diverse datasets, Palo Alto, USA (urban), and Yonne, France (semi-rural), demonstrate that the best STGNN reduces test root mean squared error to 8.32 and 15.16, compared with 10.65/18.24 for LSTM and 11.31/20.36 for GRU, with $R^{2}$ up to 0.86. Graph-based spatio-temporal modeling enables accurate, efficient, and generalizable EVCS forecasting across diverse urban settings.

---


### 2. [Robust Interpretable Learning via a Single Optimal Classification Tree Trained Across Bagged Samples](https://arxiv.org/abs/2612.07988)

**<font color=#1a73e8>作者：</font>** Nolan Alexander, Henning Mortveit  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Decision trees are among the most interpretable classifiers, offering transparent reasoning that practitioners can explain. Classical methods such as CART construct trees by greedily selecting splits one node at a time without considering how each split affects further splits down the tree. Optimal Classification Trees (OCT) address this by formulating tree construction as a mixed-integer optimization (MIO) problem that jointly optimizes all splits simultaneously. Despite achieving global optimality over the training sample, OCT is trained on a single realization of the data and minimizes loss on that sample alone, which may not reflect the loss on out-of-sample data. This paper introduces the Optimal Classification Tree with Bagging (OCT-B), a MIO formulation that incorporates bootstrap aggregation directly into the training objective of a single, interpretable decision tree. Rather than minimizing misclassification on one training sample, OCT-B's training objective averages a single tree's normalized misclassification loss over $B$ bootstrap samples, yielding a Monte Carlo approximation to the bootstrap expected deployed loss. This paper shows that the OCT is a feasible point of OCT-B, so the OCT-B optimum achieves an OCT-B objective value no worse than that of the OCT optimum. This paper further argues that the OCT-B objective is a closer approximation to the population expected loss than the OCT objective, and shows that the loss term of the OCT-B objective converges to the bootstrap expected deployed loss as~$B \to \infty$. To keep OCT-B tractable as $B$ grows, this paper provides a Benders decomposition that removes the per-bag routing variables from the master problem and evaluates the per-bag losses analytically in a subproblem. Empirical results are forthcoming.

---


### 3. [Adaptive Randomized Smoothing with Certified Robustness for Mitigating Tabular Adversarial Attacks](https://arxiv.org/abs/2612.07991)

**<font color=#1a73e8>作者：</font>** Nour Alhussien, Bradley Boswell, Gagan Agrawa 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Deep learning models for tabular classification remain susceptible to adversarial perturbations: small, structured changes to input features that can induce incorrect predictions. While various defenses have been proposed, randomized smoothing has emerged as a certifiable and theoretically grounded technique for building robust classifiers. However, standard randomized smoothing can increase false positives and degrade accuracy on clean, nonperturbed inputs, limiting practical utility in realworld applications. To address this limitation, we introduce a novel methodology that integrates entropy scaled smoothing during training and margin-confidence proxy-based resampling during certification. This enhanced framework produces a certifiably robust classifier that retains resilience to adversarial perturbations while substantially lowering false positive rates. We empirically evaluate our adaptive randomized smoothing method on eight attacks, two classifiers (a deep neural network and TabNet) and across three benchmark datasets. We validate the effectiveness of our approach in both binary and multi-class classification settings, demonstrating its applicability across different task complexities. In addition to standard adversarial settings, we rigorously test our defense against constrained, realistic attack scenarios to ensure practical robustness. Our results demonstrate improved resilience and reduced false positives, while maintaining reasonable operational efficiency with a controllable efficiency accuracy tradeoff; fewer samples accelerate certification but may slightly reduce accuracy.

---


### 4. [ZIGAT-MAE: A Context-Conditioned Zero-Inflated Graph Attention Network with Masked Autoencoders for Spatio-Temporal Urban Crime-Risk Forecasting](https://arxiv.org/abs/2612.07993)

**<font color=#1a73e8>作者：</font>** Diego Saldaña-Ulloa  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Predicting urban crime struggles with zero-inflated sparsity, rigid spatial grids, and heterogeneous data reliability. We introduce ZIGAT-MAE, a context-conditioned graph attention network forecasting short-term risk on H3 hexagonal grids. Without explicit temporal modules, it fuses dynamic history, static attributes, and environmental context via edge-weighted graph attention, modulated by feature-wise linear modulation (FiLM). The model estimates Zero-Inflated Poisson (ZIP) parameters using dual heads for localized high-reliability and broad high-volume data streams, optimized jointly with dynamic loss balancing. A self-supervised masked autoencoder (MAE) pretraining reconstructs static vertex features across cities, combined with a ``ghost-imputation'' strategy that stochastically down-weights unreliable history. Evaluated on nine Mexican cities using a strict temporal split, ZIGAT-MAE achieves a 0.942 ROC-AUC and an average precision 194X baseline prevalence, maintaining strict calibration. Flagging the top 5% of risky cells per shift captures 72% of incidents, greatly exceeding fixed historical baselines. Ablations prove MAE pretraining and supervised zero-inflated tuning are synergistic. Finally, a Gini of 0.96 confirms extreme spatial crime concentration, underscoring the model's value for targeted resource deployment.

---


### 5. [Taming the Long Tail in Federated Crop Disease Diagnosis: Adaptive-Threshold Semi-Supervised Learning Under Extreme Non-IID Heterogeneity](https://arxiv.org/abs/2612.07996)

**<font color=#1a73e8>作者：</font>** Shahriar Hossain Mahir  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Federated learning (FL) offers a privacy-preserving pathway to collaborative crop disease diagnosis across geographically distributed farms, yet real agricultural deployments face a compounding trio of obstacles: severe class imbalance in disease prevalence, extreme non-IID data distributions arising from regional crop specialization, and acute scarcity of expert-annotated labels. We show that state-of-the-art federated semi-supervised learning (FSSL) methods relying on a fixed pseudo-labeling confidence threshold fail catastrophically under these joint conditions. On a 38-class crop disease benchmark partitioned pathologically across ten clients with only 5% labeled data and a 10:1 class-imbalance ratio, a representative fixed-threshold baseline (RSCFed) attains an F1-score of exactly zero on six disease classes.
We introduce AgriSSFL, a federated semi-supervised framework built on three interlocking components: (i) an adaptive disease-prevalence threshold that scales each class's pseudo-label acceptance criterion inversely to its locally estimated confidence, requiring no extra communication; (ii) a dual-path consistency objective with a Gaussian ramp-up schedule that suppresses early-round pseudo-label noise; and (iii) a cosine-similarity-weighted aggregation rule that down-weights client updates diverging from the empirical consensus direction. AgriSSFL recovers all six previously failed classes, improves macro-F1 by +19.79 percentage points over RSCFed (0.8297 vs. 0.6318), and wins on 33 of 38 classes overall with zero additional communication cost.

---


### 6. [AI Disclosure without Accountability: Paper Compliance and the Governance Limits of Transparency in Scientific Research](https://arxiv.org/abs/2612.07998)

**<font color=#1a73e8>作者：</font>** Victor Frimpong  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> This paper argues that institutionalising artificial intelligence (AI) disclosure in scientific research has led to a form of compliance that prioritises symbolic transparency over genuine accountability. Although journals and publishers are progressively mandating that authors disclose their use of AI, these policies remain fragmented, non standardised, and largely unverifiable. Drawing on an exploratory review of 80 recent academic articles, the study identifies patterns suggesting that explicit AI disclo sure remains limited and, when present, is primarily symbolic or narrative rather than verifiable. The paper explains these patterns by introducing the concept of paper compliance and the AI Disclosure Integrity Gap (AIDG), defined as the discrepancy betwe en reported AI use and the actual epistemic influence of AI on research outputs. The analysis argues that this gap emerges from a misalignment between disclosure oriented governance frameworks and the iterative, opaque, and often irreproducible characteris tics of AI assisted knowledge production. The study develops testable propositions and introduces the AI Use Traceability Framework (AUTF), a process oriented governance model that emphasises traceability, auditability, and transparency. While recognising the practical, technical, and institutional constraints associated with implementing traceability mechanisms, the framework outlines proportionate pathways for strengthening accountability in AI assisted research. The paper contributes to AI governance and research integrity by positioning disclosure as a necessary but insufficient mechanism and by highlighting the risk that current practices may create a false sense of transparency.

---


### 7. [Semantic Relatedness measurement from Wikipedia & WordNet using modified Normalized Google Distance](https://arxiv.org/abs/2612.08000)

**<font color=#1a73e8>作者：</font>** Saket Karve, Vasisht Shende, Swaroop Hople  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Many applications in natural language processing require semantic relatedness between words to be quantified. Existing WordNet based approaches fail in case of non-dictionary words, jargons or some proper nouns. Meaning of terms evolve over years which have not been reflected in WordNet. However, WordNet cannot be ignored as it considers the semantics of the language along with its contextual meaning. Hence, we propose a method which uses data from Wikipedia and WordNet's Brown corpus to calculate semantic relatedness using modified form of Normalized Google Distance (NGD). NGD incorporates word sense derived from WordNet and occurrence over the data from Wikipedia. Through experiments we performed on a set of selected word pairs, we found that the proposed method calculates relatedness that significantly correlates human intuition.

---


### 8. [TraceGate: Cross-Runtime Trace Normalization and Layered Quality Gates for Local Agents](https://arxiv.org/abs/2612.08011)

**<font color=#1a73e8>作者：</font>** Hui Li  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> An agent can return a plausible answer after a tool failure, a mismatched result, or an incomplete execution path. Outcome-only evaluation hides these cases, while runtime-specific logs make process checks difficult to reuse. We present TraceGate, a local-first trace substrate and evaluation protocol for heterogeneous agent runtimes. A small bridge normalizes native hook or workspace events, a host persists append-only task traces, and a layered gate moves from task status to flat event checks and then to a typed trace graph. We study a working Rust and Tauri prototype using 235 local traces containing 15,153 events from three source formats. The corpus exposes practical problems that benchmark-ready datasets often omit: legacy source labels, lifecycle events inferred from metadata, unmatched tool calls, and completed tasks containing internal failure signals. On 192 structurally clean traces, we generate 1,242 deterministic fault cases while retaining each trace's non-target context. Outcome-only gating reaches 50.6% recall; flat sequence checks reach 75.0%; graph-integrity checks reach 93.7% and an F1 of 0.968 (95% grouped-bootstrap interval, 0.962--0.972). The remaining misses are all silent tool-output corruptions whose structure and success flags remain valid. This negative result matters: trace structure closes a large operational blind spot, but it cannot establish semantic correctness. We therefore formulate quality gating as an evidence hierarchy in which semantic or effect claims require an independent verifier or an explicit abstention, and we describe how provenance-preserving failures can become replayable regression cases without silently rewriting release policy.

---


### 9. [State Tokens for Learning Agents: Steering Values After Training](https://arxiv.org/abs/2612.08012)

**<font color=#1a73e8>作者：</font>** Baris Kanber  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> State tokens are special tokens whose semantics are propositions about the model's relation to the task - epistemic (ABSTAIN: unanswerable-for-me), evaluative (CARE: another party's welfare is at stake), or parametric (a value dial k) - fixed by constructed supervision: the truth condition is experimenter-controlled, not estimated from text. In a toy environment where every hidden quantity is known, we show sparse preference tuning (pairs on the ~20% of games where experts disagree) is unanchored: badly off in level (k*=4.7 where 0.5 was specified; r=0.50) and improved by label corruption. In nonlinear worlds it is safe but broken: most harm-avoidant, matching the intended expert on only 36% of decisions (explicit: 97%). The same objective with dense supervision calibrates like cloning (r=0.96): in this controlled setting, supervision coverage, rather than the objective's form, separates calibrated values from unanchored ones - and sparse tuning silently destroys an audit readout on the same pipeline (97% to 50%, reporting stakes everywhere). What coverage cannot buy is control after training: one state-conditioned model tracks its dial at inference (r=0.96), steering harm from 77% to 2-9% without retraining, retaining a partial steering lever under optimization pressure, and reporting a stake readout verifiable against ground truth (99.7% in distribution; 31% on out-of-distribution stakes). A DistilBERT bridge on the same text-rendered games replicates the core mechanisms: a learned dial token steers at inference (r=0.92), more precisely than a matched text instruction (r=0.71); the coverage law replicates; and a naive audit reads its own conditioning token until the report channel is separated from the control channel. We claim nothing about phenomenal experience, transfer beyond this bridge, or solved safety problems. Code and results: this https URL

---


### 10. [Beyond the Visible: Learning Dense 4D Motion in Contact-Rich Deformable Worlds](https://arxiv.org/abs/2612.08018)

**<font color=#1a73e8>作者：</font>** Li-Xuan Peng, Po Yi Wu, Yu-Tsen Tsai 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Predicting 4D dynamics of deformable objects from vision is limited by datasets lacking dense volumetric motion labels and by point-based methods that cannot predict beyond sensor-observed surfaces. We introduce A rena of D eformable dY namics in Temporal Object N exus (ADYTON), a large-scale physics-simulated benchmark with ground-truth material-point trajectories throughout the full 3D volume across ten categories of contact-rich deformable interactions, with systematic generalization tests. We propose D eformable dynamics Evolution Learned via vision-conditioned Predictive H igh-fidelity Implicit fields (DELPHI), a vision-conditioned implicit displacement field that decouples spatial queries from input geometry, enabling amodal prediction from monocular RGB-D. On ADYTON, DELPHI matches the strongest baselines on visible surfaces while extending to unobserved regions with negligible degradation, whereas baselines collapse once denied the privileged correspondence that real sensors cannot provide. These results suggest continuous field representations are a more principled foundation for learned 4D dynamics.

---


### 11. [Decoupled Semantic Transport and Canonical Evidence Consensus for Training-Free Open-Vocabulary Segmentation](https://arxiv.org/abs/2612.08022)

**<font color=#1a73e8>作者：</font>** Wuqi Su, Wenjian Wang, Yuliang Wu  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Open-vocabulary semantic segmentation requires a model to assign dense labels from a vocabulary that can be specified after pretraining. Although CLIP supplies a transferable image--text embedding space, its token-level evidence is not explicitly optimized for dense, boundary-sensitive recognition. We revisit this mismatch under a strict training-free constraint and formulate TG-CLIP as a semantic--geometry decoupled inference procedure with two deliberately separated operators. The first, text-bank barycentric refinement, projects each local visual token onto a soft barycentric mixture of the available class descriptors and uses that mixture as a norm-preserving residual correction. The second, canonical evidence consensus, evaluates the frozen encoder at a small set of patch-grid-compatible resolutions and mirrored views, maps all logits back to one coordinate system, and averages the aligned evidence before decoding. The resulting construction is deliberately external to the CLIP computation graph: it neither rewrites self-attention nor imports a second visual backbone, and every transformation is deterministic once the text vocabulary is fixed. We do not claim novelty for soft assignments, residual normalization, or test-time augmentation in isolation; the methodological contribution is their semantic--geometric factorization and canonical ordering. Under the evaluation protocol reported in the source study, TG-CLIP reaches 45.5 average mIoU over eight benchmarks, versus 40.1 for ProxyCLIP. The improvement is supported by the reported ablations, in which consensus inference raises the mean score from 43.9 to 45.1 and barycentric refinement further increases it to 45.5.

---


### 12. [Fast, Data-driven Congestion Management using Phase-shifting Transformers](https://arxiv.org/abs/2612.08029)

**<font color=#1a73e8>作者：</font>** Christoffel Doorman, Luis Piloto, Kyri Baker 等 17 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Congestion is a growing challenge in modern transmission power grids. Phase-shifting transformers (PSTs) offer a cost-effective means to redirect power flows and mitigate overloads, but determining their optimal, discrete settings requires solving a mixed-integer nonlinear program. Most existing approaches rely on either linearized approximations for time-sensitive operations or more accurate but slower metaheuristic methods for longer-term planning. In this paper, we propose CANOS-PST, a graph neural network for fast, AC-accurate congestion management via PST tap optimization. The model incorporates a differentiable power flow solver that enforces AC power balance by construction. On realistic synthetic grids, we demonstrate that CANOS-PST produces near-optimal solutions in milliseconds on a range of different grid sizes and operating scenarios. This makes our model well-suited for both time-sensitive operational decisions and large-scale planning studies requiring evaluation of many scenarios.

---


### 13. [GazeSync: Reproducible Synchronization of Screen Interaction and Multi-Source Eye Tracking](https://arxiv.org/abs/2612.08033)

**<font color=#1a73e8>作者：</font>** Yaxiong Lei, Shijing He, Xinya Gong 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Moving, zooming and rotating visual content change the relationship between screen gaze and the underlying stimulus. Delayed gaze samples must therefore be associated with the content transform at capture. We extend GazeSync into a standalone Python and TypeScript framework for reconstructing content-relative gaze during desktop and mobile manipulation of images, fixed-layout text and grouped content. It supports 2D points of gaze, 3D eye-origin rays, and independent monocular or binocular streams. Mouse, keyboard and touch controls combine translation, scaling and rotation within a common content coordinate system. The framework separates capture, input, presentation and receipt time, records the applied transform, and retains eye identity, geometry, uncertainty and missing data for replay. SDK-independent adapters preserve source cadence and confidence semantics. A reproducible synthetic matrix comprises 78 rate/context configurations and eight combined-motion configurations, totaling 113,586 observations across 30--240\,Hz displays, 30--2,000\,Hz gaze and nine initial viewport sizes. Both implementations select the reference capture frame in every case; maximum cross-language viewport disagreement is $4.55\times10^{-13}$ logical pixels. The implementation, structured diagnostics and replay tools are distributed through GitHub for instrumenting research applications.

---


### 14. [Universal Differential Equations for aquatic sciences: application to forecasting lake thermal stratification](https://arxiv.org/abs/2612.08069)

**<font color=#1a73e8>作者：</font>** David Métivier, Ali Elhishi, Mathieu Le Séac'h 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Predicting lake thermal dynamics is crucial for lake management, particularly under increasing anthropogenic pressures and climate change. Current methods rely either on physics-based models, which are often complex and difficult to calibrate, or on purely data-driven approaches, which may lack interpretability and physical consistency while offering only short-term predictions. We show how Universal Differential Equations (UDEs), hybrid models that add neural networks to existing, even approximate, physics-based equations, can enhance forecasting. On Lake Cr{é}teil (Paris region, France), we build a UDE from minimal physics to predict water temperature at five depths and benchmark it against physics-based and data-driven models. For 7-day forecasting, the UDE is the most accurate, and for long-term prediction it is on par with the physics-based model while best reproducing stratification---all with $\sim 90\times$ fewer parameters than a purely data-driven model. We also provide guidelines on UDE architecture and training, transferable to other aquatic variables and systems.

---


### 15. [KOFIM: Kronecker-Outer Equivalence for Fisher Information Matrix Optimization and Redundancy Elimination](https://arxiv.org/abs/2612.08076)

**<font color=#1a73e8>作者：</font>** Maryam Arshad, Muhammad Khuram Shahzad  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Second-order optimizers such as K-FAC, EKFAC, and AdaFisher use Fisher Information Matrix (FIM) curvature but incur overhead from repeated Kronecker-based operations. We present Kronecker-Outer Equivalence, an implementation-level reformulation based on the standard vec-Kronecker identity. For diagonal Kronecker-factored FIM blocks under row-major vectorization, an outer product replaces the unsqueeze-Kronecker-transpose-flatten pipeline while preserving the exact mathematical result. The substitution requires a one-line local change without altering optimizer hyperparameters or training schedules. We evaluate it using CPU/GPU microbenchmarks, 27 paired AdaFisher configurations, three paired diagonal K-FAC training runs, and an exploratory Tiny Vision Transformer experiment. Mean operation-level speedups reach 5.50x on CPU and 1.70x on GPU. K-FAC FIM-block construction improves by 1.343x-1.558x (mean 1.41x), reaching 2.54x in the Tiny ViT experiment. Paired comparisons detect no statistically significant accuracy differences, although CIFAR-100/ResNet-50 shows a descriptive mean shift of -0.64 percentage points; with three seeds, equivalence remains inconclusive for that setting. These results show that algebraically equivalent implementations can reduce second-order optimizer overhead without changing the optimizer formulation.

---


### 16. [SplatSound: Synchronized Audio-Visual Scenes with 3D Gaussian Splatting](https://arxiv.org/abs/2612.08116)

**<font color=#1a73e8>作者：</font>** Ellie L. Zhang, Callie C. Liao, Duoduo Liao  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> 3D Gaussian Splatting (3DGS) reconstructs photorealistic scenes from ordinary video but does not provide spatial audio. Rendering moving sound sources in reconstructed environments requires synchronized audio-visual motion, Doppler shifts, spatial cues, and geometry-dependent sound propagation. Existing methods have relied on methods such as learned acoustic representations, mesh-based approaches, and spatial audio generation in Gaussian scenes, but have not directly used reconstructed Gaussian splats as acoustic geometry for path-based sound propagation to a freely-positioned listener. We present SplatSound, an automated video-to-audio-visual pipeline that transforms a single video captured by a phone, drone, or camera into synchronized first-person and observer-view videos with binaural audio of moving sound sources. The system derives acoustic geometry directly from Gaussian splats without requiring scene-specific audio recordings or manual acoustic modeling. A pilot evaluation on a synthetic scene and a phone-captured park scene assesses analytical accuracy, acoustic occlusion, audio-visual consistency, and computational performance. Rendered Doppler shifts closely match analytical predictions, with a median error of at most 0.1 cents. A visually opaque canopy produces 0.5-1.4 dB of attenuation, compared with approximately 20 dB behind a solid wall. Visual and acoustic occlusion agree in 92 of 98 frames, and new source trajectories render in seconds on a laptop CPU. These results demonstrate the feasibility of directly reusing video-reconstructed Gaussian splats as acoustic geometry for the automated generation of immersive audio-visual content.

---


### 17. [GeoSem4D: Enhancing Spatiotemporal Collaborative Multi-Agent Perception via Geometry-Semantic Evidence](https://arxiv.org/abs/2612.08119)

**<font color=#1a73e8>作者：</font>** Jirong Zha, Pengyang Su, Jiarui Zhang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Collaborative multi-agent perception integrates complementary observations for 3D detection and tracking, yet incomplete spatial grounding and unreliable historical motion predictions limit object recovery and temporal consistency. We propose GeoSem4D, an evidence-guided framework that leverages geometry-semantic priors to determine where to recover missed objects and when to trust historical motion. Specifically, Geometry-Semantic Grounding (GSG) aligns calibrated geometric priors and semantic features in a shared BEV space, enabling targeted missed-object recovery with utility-aware supervision. Evidence-Gated Temporal Refinement (EGTR) leverages geometry-semantic evidence to assess the reliability of historical motion estimates and guide bounded state corrections. Experiments demonstrate that GeoSem4D consistently improves collaborative detection and tracking across multi-drone, multi-vehicle, and aerial--ground scenarios.

---


### 18. [BRAID: Band-Gate Routed Attention with Interleaved Detail for Affordable Video Diffusion Transformers](https://arxiv.org/abs/2612.08121)

**<font color=#1a73e8>作者：</font>** Bujiao Chen, Wenyuan Yu, Xiao Zheng 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Exact self-attention is the computational bottleneck of video diffusion transformers: its cost grows quadratically with the spatiotemporal token sequence while every other block scales linearly. This cost concentrates video generation in well-resourced labs: a single 480p, 81-frame clip already requires a 32,760-token attention over the whole latent. We present BRAID (Band-Gate Routed Attention with Interleaved Detail), a sparse-linear attention module that replaces dense self-attention with two complementary paths: a query-adaptive block-sparse branch that evaluates exact softmax on selected key blocks under a fixed budget, and a subband-gated linear complement that carries global context across Haar wavelet subbands through learned per-head gains. A structural sink reservation stabilizes the sparse normalizer, and a denoise-progress-aware schedule reallocates one average block budget across the sampling trajectory. On the full evaluation set (800 prompts, 5 seeds), BRAID improves prompt following over its direct sparse predecessor SLA (+0.0177 VQAScore) while remaining within a narrow margin of the exact-attention reference, and on a single H20 GPU its average per-step wall-clock time is 47.1% lower than the exact-attention step of the same network. An ablation retrained with the subband gains fixed at one drops prompt following by 0.0905, identifying the band gate as the mechanism carrying the improvement. For settings where compute is scarce: roughly half the inference cost of a video diffusion transformer at a quality operating point that moves toward, not away from, the dense reference.

---


### 19. [You Only Look Focused: Detector-Guided Region Allocation and Geometry-Driven Global Suppression](https://arxiv.org/abs/2612.08125)

**<font color=#1a73e8>作者：</font>** Priyangshu Mukherjee, Rao Kumar Shrinidhi Reddy, Ankitha Hathwar T N 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> In high-resolution object detection, downsampling erases small targets, while high native resolutions strain memory and degrade large-object accuracy under scale shift. Learned sparse-query and adaptive cropping require domain-specific training and often architectural coupling, whereas uniform slicers waste passes on empty background and split objects across tile borders. Dynamic slicers rely on confidence-ranked merging, and dense fusion needs pre-NMS tensors unavailable in query transformers and black-box APIs. Inside a crop, a detector can be locally accurate on a severed object yet blind to whether it extends past the border: local detection belongs to the model, whereas cross-view aggregation is a problem of geometric observability. We present YOLF (You Only Look Focused), a training-free inference framework coordinating region allocation and global suppression from decoded boxes and crop coordinates alone, keeping weights and per-pass decoding untouched. YOLF allocates computation coarse-to-fine via a global pass, a boundary-shifted coverage grid, and uncertainty-guided zoom crops, then reconciles candidates via interior-border filtering (Stage 4), Geometric NMS (GNMS), and a full-frame scale rule (Base Trust). With defaults fixed on a disjoint 500-image VisDrone-dev split, YOLF outperforms SAHI-NMS by +2.7 to +5.1 AP and SCAHI by +2.3 to +5.2 AP across five architectures on VisDrone-val. On domain-trained aerial weights, it keeps +12.0 and +8.5 AP_l above SAHI-NMS at 1.8x-1.9x lower latency, and on COCO val2017 avoids tiled drops (50.6 vs. 50.3 AP single-pass). On identical external SAHI proposals, our suppression cuts Fragment Survival Rate by 2.6x (24.2% to 9.3%) and adds +1.9 AP@500 over SAHI-NMS (+1.2 over DAHI CMA-NMS, +11.4 on MOT17Det), while halving near-seam fragments vs. Ultralytics-Cut (5.8% vs. 11.8% within 32 px).

---


### 20. [Natural-Image Stereograms for Feed-Forward 3D Models](https://arxiv.org/abs/2612.08126)

**<font color=#1a73e8>作者：</font>** Elias T.-H. Shieh  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A feed-forward 3D model can estimate depth from two pictures, but its accuracy on ordinary scenes tells us little about how it responds when the pictures suggest a different shape from their disparity. We build natural-image stereograms by painting a photograph onto a hidden relief. The first view stays fixed as the relief changes, while the second view shifts according to the generated disparity. From images alone, seven models have median parallax gains between 0.01 and 0.16 across 200 test entries at the largest disparity setting. The range is unchanged on the 192 photographs left after removing repeats and exact matches to adapter training photographs. Classical matching and a trained stereo network give gains close to 1, the value for inverse depth proportional to the disparity. On the same stimuli, matches found from MASt3R's descriptors have a median horizontal error below half a pixel. Low-rank adaptation on synthetic pairs, half of them stereograms, raises the gain to about 1 in MASt3R, DUSt3R and VGGT. When we exchange which right image is paired with each left image, using the same set of images, the adapted MASt3R's gain drops from 0.98 to nearly zero. On 83 real scenes with pictures of depth printed or displayed on flat surfaces, the MASt3R and DUSt3R adapters bring the large-error counts from 10 and 6 to zero under one scale alignment. With the scale set outside the pictures, the first runs bring those counts from 20 and 15 to 7 and 9. The effect depends on the camera side seen in training, and adaptation increases depth error for all three adapted models in a two-view test on Robust MVD's ETH3D split.

---


### 21. [Distributional Fidelity Matters: Recovering Low-Bit Diffusion Generators](https://arxiv.org/abs/2612.08127)

**<font color=#1a73e8>作者：</font>** Ningyuan Liu, Jusheng Zhang, Qinglin Zeng 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Post-training quantization and quantization-aware recovery are critical for deploying distilled one-step and few-step diffusion generators on resource-constrained devices, yet output-regression objectives require quantized models to reproduce full-precision predictions sample by sample. In this work, we show that such regression can lead to severe quality degradation in low-bit generators. We formulate low-bit recovery as a distribution-matching problem. We introduce DMQuant, a recovery framework that replaces rigid sample-to-sample alignment with score-based distribution matching, allowing the low-bit generator to learn its own noise-to-image mapping while preserving output statistics. Experiments on PixArt-OneStep, SDXL-OneStep, and four-step SenseFlow-SD3.5-Medium demonstrate effective recovery under aggressive quantization, such as reducing COCO-2k FID from 84.64 to 52.28 at W2A4 on PixArt-OneStep, establishing distribution matching as an effective objective for low-bit generative models.

---


### 22. [Lost in Rotation: Video World Models Cannot Track SO(3) State](https://arxiv.org/abs/2612.08128)

**<font color=#1a73e8>作者：</font>** Rajit Rajpal, Cameron Barker, Benedict Leimkuhler 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Video world models have recently gained wide attention as interactive simulators of the physical world. To serve as simulators, they must be capable of modelling the underlying physical state dynamics. We study whether their attention mechanisms can track rotations in SO(3), a state relevant to camera motion and robot orientation. Sliding-window softmax attention discards earlier frames, while linear attention updates a fixed-size memory. We show that linear attention composes rotations exactly only when its transitions are both non-commuting and norm-preserving. Diagonal transitions commute, and delta-rule transitions shrink the state unless their gates saturate. We introduce a sphere benchmark with known rotations and also test real 360-degree panoramas with camera motion. On the sphere, linear-attention models and sliding-window softmax attention track rotations within their training horizon but drift beyond it, full-window softmax attention fails abruptly, and models given the composed rotation remain accurate. In panoramas, models follow individual rotations yet lose their absolute pose and fail to reproduce earlier views when the camera returns to them. These results highlight the need for memory transitions that preserve rotation composition.

---


### 23. [LSLoRA: Leakage Suppression SVD-Based Low-Rank Adaptation for Reduced Forgetting](https://arxiv.org/abs/2612.08130)

**<font color=#1a73e8>作者：</font>** Alessio Quercia, Luca Scharr, Qin Wang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Pre-training on general data and adapting to specific tasks is central to machine learning, but fine-tuning all parameters becomes increasingly costly as models grow. This motivates low-rank adaptation methods such as LoRA, which fine-tune a low-dimensional subspace of each weight matrix. Although SVD-based initialization of these subspaces has been widely studied, existing strategies are inconsistent, and forgetting can follow a U-shaped pattern when adapting from leading to minor singular vectors due to noise spilling into frozen components. In this work, we formally characterize this forgetting behavior as spectral leakage: unintended updates to components outside the selected adaptation subspace. We propose LSLoRA, a plug-and-play method for SVD-based LoRA that suppresses spectral leakage by constraining updates to a subspace constructed from orthonormal bases of the weight matrix. LSLoRA includes two suppression strategies: Zero Suppression (ZS) and Expected Forgetting Suppression (EFS). In a comprehensive empirical evaluation on a variety of Computer Vision tasks, LSLoRA maintains competitive target-task performance while substantially reducing forgetting on the original task, often by more than 60%, with only minor computational and memory overhead. Compared to competitors, it achieves superior performance-forgetting trade-offs.

---


### 24. [Consistency-Aware Text-Driven Representation Learning for Multimodal Vehicle Re-Identification](https://arxiv.org/abs/2612.08131)

**<font color=#1a73e8>作者：</font>** Tong Ding, Yuan Sun, Xu Wang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multimodal vehicle re-Identification (ReID) aims to retrieve the same vehicle by utilizing complementary information across heterogeneous modalities. Recent studies generate vehicle descriptions for images in each modality, using them as semantic references to guide models to focus on corresponding visual cues or using them to supply identity information. However, existing generation pipelines often emphasize descriptive completeness while overlooking the requirements for using text as a semantic reference and for identity supplementation. Moreover, prior methods provide limited control over how textual semantics guide visual feature formation during encoding, and lack selective supplementation for each modality based on complementary identity cues retained by other modalities. To address these issues, we propose CTRL, a Consistency-Aware Text-Driven Representation Learning framework. Its text generation pipeline unifies attribute values and models modality-specific visibility to generate descriptions supported by the corresponding images and consistent in attribute values across modalities. Intra-modal Text-guided Feature Refinement (ITFR) uses text to assess the identity relevance of image regions and thereby constrains the scope of information propagation during visual encoding, suppressing interference from weak-identity information. Cross-modal Text-guided Semantic Completion (CTSC) assesses textual identity semantics based on the degree of source-modality support and the strength of target-modality responses, selecting reliable complementary cues for cross-modal identity supplementation. Experiments on three multimodal vehicle ReID datasets show the method's superior effectiveness.

---


### 25. [Beyond Vision-Language Pretraining: Distilling Longitudinal ECGs into Chest X-Ray Models](https://arxiv.org/abs/2612.08132)

**<font color=#1a73e8>作者：</font>** Yu-Chao Huang, Nicholas Konz, Tianlong Chen  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Image-report pretraining has advanced chest X-ray (CXR) models, but offers limited supervision for heart rate, rhythm, and conduction timing, which electrocardiograms (ECGs) measure directly. We propose LEAD-CXR, which adapts a CXR encoder by distilling a frozen ECG teacher using repeated recordings within 30 days before or after imaging. Marginal alignment captures shared CXR-ECG information, while conditional alignment selects ECG negatives by CXR-BERT report similarity, age, and sex. To learn from irregularly timed ECGs, both objectives use prediction heads that combine a time-invariant term with a second term whose weight decays exponentially at a learned rate as the absolute time offset from imaging increases. On state-of-the-art CXR vision transformers, LEAD-CXR improves mean performance over frozen features in all eight downstream task groups, raising AUROC by up to 5.6 points for radiographic finding classification. Using labels from only 1% of CheXchoNet training patients, it raises AUROC by 3.0 points on average for detecting echo-confirmed severe left ventricular hypertrophy or dilation. Additionally, temporal probes show better prediction of persistent ECG measurements, and heart occlusion demonstrates greater reliance on the cardiac region for ECG identification. These results altogether show that longitudinal ECG supervision improves CXR representations for clinical prediction, while requiring only a chest X-ray at inference.

---


### 26. [PointLink: Where Should Height Enter a BEV Detector?](https://arxiv.org/abs/2612.08133)

**<font color=#1a73e8>作者：</font>** Haichuan Li  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Bird's-eye-view (BEV) LiDAR detectors are efficient, but they collapse the height axis that separates thin, articulated objects such as pedestrians and cyclists from clutter with a similar footprint. We present a detector that injects height through the points themselves: per-cell height statistics, a height-aware descriptor for every point, a sparse 3D branch at 5\,cm horizontal resolution, and side and front projections of the scan are all linked through the points they share, and the fused point tokens are scattered back onto the BEV grid before detection. A point-level verifier then refines every candidate box and re-scores it by its predicted IoU. On the official KITTI test leaderboard, the detector sets the state of the art in moderate BEV AP among LiDAR-only methods for pedestrians (52.77\%) and cyclists (74.59\%), surpassing camera--LiDAR fusion methods as well, and achieves the best hard BEV AP for cars (87.67\%). On the official JRDB leaderboards, the same architecture ranks first on all official metrics of JRDB~2022 and on all AP metrics of JRDB~2019, improving 3D AP$_{0.5}$ by more than 10 points on both and AP$_{0.7}$ by 75\% and 58\% relative to the previous best. KITTI is captured by a 64-beam LiDAR on a car driving through road scenes, JRDB by two 16-beam LiDARs on a mobile robot navigating mainly indoor environments; leading both official leaderboards demonstrates that the design generalises across sensors, platforms and scenes. We further trace the remaining car error to the length ambiguity of distant, partially observed cars.

---


### 27. [Waypoint-2: A Separable Causal Video World Model for Real-Time Streaming on Consumer Devices](https://arxiv.org/abs/2612.08135)

**<font color=#1a73e8>作者：</font>** Jerry Xiong, Rajit Rajpal, Andrew Lapp 等 16 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We present Waypoint-2: a real-time interactive video world model trained on gameplay and egocentric real-world footage that generates 720p video on consumer GPUs from text, keyboard, and mouse input. Waypoint-2 uses Separable Causal Diffusion (SCD), which factorizes a causal video diffusion transformer (DiT) into an encoder and a lightweight decoder. The encoder summarizes the context once per frame, while the decoder attends only to the current frame and runs at every denoising step. This factorization places most of the model's capacity in the encoder, whose computation is performed only once per frame. As a result, a larger model can fit within a fixed frame-rate budget. The factorization also supports a staged training procedure: We first pretrain the decoder on text-to-image (T2I) data, then train the encoder and decoder jointly on bidirectional video, before converting the model to causal generation. On an RTX 5090, Waypoint-2 generates 720p video at 75 FPS, including decoding. Under the same benchmark, Waypoint-2 runs faster than Waypoint-1.5 on every GPU tested, despite having more parameters and generating higher-resolution video.

---


### 28. [One million annotated historical Manchu word images from the Staatsbibliothek zu Berlin](https://arxiv.org/abs/2612.08137)

**<font color=#1a73e8>作者：</font>** Yan Hon Michael Chung, Hanlin Wang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Manchu was a principal language of the Qing dynasty (1636-1912), yet optical character recognition for its script has been held back by the absence of large annotated corpora. We present Tanggv Tumen, a dataset of 1,016,135 word images with romanized transcriptions, gathered from 15 Manchu titles digitized by the Staatsbibliothek zu Berlin, comprising woodblock prints from the mid-seventeenth to the nineteenth century and one manuscript. The images were labeled by the unanimous agreement of three recognizers of different architectures; a random audit places image-level label accuracy at 99.2%. The images represent 30,091 word forms and are released with source page, detector confidence and raw recognizer outputs, together with a fixed data split. Tanggv-CRNN, a convolutional recurrent network trained from scratch on the training partition, reaches 97.9% word accuracy on Tanggv-OOD, an external validation set of 3,123 images from Qing palace memorials, manuscripts, and printed materials; both are released with the dataset.

---


### 29. [OccCopy: History-Anchored Token Copying for Occupancy World Models](https://arxiv.org/abs/2612.08146)

**<font color=#1a73e8>作者：</font>** Han Huang, Dingkang Yang, Peng Sun 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Occupancy world models forecast how road users and infrastructure will occupy the space around an automated vehicle, so that candidate trajectories can be checked for collisions. Because most occupied space is static, much of the future is the observed past seen from a new viewpoint. We exploit and examine this property on Occ3D-nuScenes. We propose OccCopy, a copy head with 23,522 parameters for autoregressive token-based world models. At every step, our head warps the last observed frame into the ego frame predicted by the base model, lets each cell point to aligned tokens nearby, and mixes the copied and the base token distributions through a learned spatial gate. Attached to a frozen base model that predicts its own ego motion, our head raises the mean intersection over union from 17.49 to 18.20 percent, mainly on vehicles and small objects. We further show that pasting the static voxels of the aligned last frame reaches 18.47 percent without training and 18.90 percent together with our head, and that our feature-level variant raises the continuous-latent I2-World from 39.69 to 41.21 percent under ground-truth ego motion. We then translate the last observed frame with the ground-truth future ego pose and obtain 39.20 percent with the full pose and 33.66 percent with a planar pose, comparable to methods receiving the same pose information, but only 17.56 percent with a predicted pose. Finally, we identify a discretization artifact in a common collision metric and recommend the predicted-ego setting as the primary benchmark.

---


### 30. [From Carrot to Soup: Tracing Ingredients Across Long Procedural Videos](https://arxiv.org/abs/2612.08147)

**<font color=#1a73e8>作者：</font>** Qiuyu Kong, Zanxi Ruan, Marco Cristani 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Cooking is a long procedure that progressively transforms ingredients. Knowing where an ingredient is and in what state at any moment is essential for procedural understanding and food safety, e.g., determining whether an allergen has ended up in a dish. This requires tracing its presence and state through visual evidence, even when it becomes part of a mixture or loses its recognizable appearance. We formalize ingredient tracing as Video Object Segmentation and Tracing (VOSTRA). Given a long, untrimmed video and a target ingredient (e.g., carrot), a model must segment all regions containing it in every frame and recognize their states, e.g., intact, pieces, mixture or soup. VOSTRA poses two vision challenges: sparse visibility, as the ingredient may be absent from many frames, and insufficient visual cues, as it may become unrecognizable once blended or dissolved. To study VOSTRA, we introduce EPIC-VOSTRA, the first benchmark for this task, re-annotating an existing short-clip segmentation dataset into state-annotated ingredient tracks across 158 full-length videos. We also propose MemTrace, a baseline for state-aware ingredient segmentation in long videos, with two dedicated components, each addressing a vision challenge. State-aware sampling balances target-present and target-absent frames while covering all ingredient states, while state-guided memory retains reliable regions from earlier states to localize the ingredient under appearance changes. Experiments on EPIC-VOSTRA show that existing methods struggle with VOSTRA, while MemTrace achieves better target-present and state-level segmentation. Nevertheless, its absolute performance highlights that VOSTRA remains far from solved. Project page: this https URL.

---


### 31. [The Shape of Speculation: Efficient Draft Topology for Speculative Jacobi Decoding in Autoregressive Image Generation](https://arxiv.org/abs/2612.08149)

**<font color=#1a73e8>作者：</font>** Yuhai Li, Qianqian Xu, Shilong Bao 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Speculative Jacobi Decoding (SJD) has recently emerged as an efficient way to accelerate autoregressive image generation by refining multiple tokens in parallel. Recent multi-candidate extensions further improve SJD by introducing alternative continuations, yet their efficiency depends critically on how auxiliary candidates are organized. We argue that existing multi-candidate SJD strategies treat additional speculation as uniformly beneficial, overlooking that the contribution of candidate expansions varies substantially along the Jacobi trajectory. To address this issue, we propose FlexJacobi, a training-free framework that rethinks draft topology construction from the perspective of speculative candidate efficiency. Instead of treating all candidate expansions equally, FlexJacobi devises Verification-aware Topology Shaping (VTS), which derives candidate priorities from current draft distributions and distributes a fixed auxiliary-node budget across the Jacobi trajectory to favor more promising continuation slots. To further improve the effectiveness of these continuations, Context-guided Hybrid Drafting (CHD) is further proposed, which exploits predictive-context consistency with previously generated visual tokens to select continuation entry tokens, while reusing cached draft distributions for the continuation tails. Comprehensive experiments show that FlexJacobi consistently improves decoding efficiency while maintaining competitive generation quality, matching or surpassing SJD-PAC with only 22% of its auxiliary nodes.

---


### 32. [Drones are lines: a training-free geometric prior for real-time tiny UAV segmentation in event streams](https://arxiv.org/abs/2612.08150)

**<font color=#1a73e8>作者：</font>** Ahmed Tabia  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Event cameras are attractive for anti-UAV surveillance thanks to their microsecond latency and high dynamic range, but drones that cover only a few pixels remain hard to segment: their events are rare and mixed with background activity and sensor noise. We observe that, in the spatio-temporal (x, y, t) space, the events generated by a tiny moving drone are organised along a one-dimensional curve, whereas non-target events are scattered or spread over surfaces. We turn this observation into a training-free geometric prior: for every event, the eigenvalues of its local neighbourhood covariance give linearity, planarity and scattering scores. On the EV-UAV benchmark, linearity alone separates target from non-target events with an AUC of 0.966, and simply thresholding it, without any learning, reaches 56.0% IoU. Injected as three extra input channels into a plain PointNet of 0.23M parameters, the prior raises event-level IoU from 51.3% to 78.6% (+/-1.7, three seeds) at an unchanged network cost of about 1 ms per 4096 events. The complete pipeline processes the event stream about five times faster than it is produced on a single CPU core and a mid-range GPU.

---


### 33. [Closing Equivariance Shortcuts: Per-Channel Normalized Regularization, Cross-Architecture Symmetry Transfer, and Modular Equivariance Buffering](https://arxiv.org/abs/2612.08152)

**<font color=#1a73e8>作者：</font>** Anas Hajbi  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Soft equivariance regularization adds a feature-map symmetry penalty to standard backbones without weight tying or inference overhead. We ask when such penalties enforce genuine equivariance, where they belong, and when they help or harm pretrained fine-tuning. First, variance-normalized spatial equivariance losses admit three normalizer exploits: spatial flattening and channel dominance under pooled normalization, a static symmetric carrier under split normalization (understating per-channel flip defect up to $23.5\times$), and stop-gradient collapse. Our per-channel live-variance loss, with participation and static-carrier diagnostics, closes all three without projectors or negatives. Second, controlled $32 \times 32$ experiments show that late-stage soft regularization beats trivially mirror-symmetric kernels (a regular-representation G-CNN still wins for CNNs from scratch) and that, in a decoupled parallel CNN-ViT hybrid, the CNN branch restores spatial structure to a positional-embedding-free ViT stream while keeping exact shift equivariance. Third, across 720 ImageNet-pretrained runs under true and misspecified $D_4$ symmetry, the loss cuts feature defect far more than augmentation (94% vs. 19% median), improves 1%-label histopathology accuracy across all seeds on MaxViT-T and CoAtNet-0, and exposes a 1%-label failure mode in monolithic backbones, persisting under true flip symmetry, that modular bridge buffering substantially mitigates.

---


### 34. [SwiftEvGS: Efficient Event-Based Pose-Free Gaussian Splatting](https://arxiv.org/abs/2612.08153)

**<font color=#1a73e8>作者：</font>** Xin Dong, Wenhao Xu, Yiqing Huang 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Event cameras offer high temporal resolution and dynamic range for 3D Gaussian splatting (3DGS)-based novel view synthesis. Recently, pose-free event-based 3DGS methods have achieved high-fidelity reconstruction and accurate pose estimation. However, these methods rely on a time-consuming incremental reconstruction pipeline and suffer from redundant scene representations with high storage overhead. To address these issues, we propose SwiftEvGS, an efficient pose-free event-based 3DGS framework. To accelerate training, we introduce event-to-geometry initialization that bypasses incremental reconstruction. Specifically, we adapt VGGT to event data to directly predict dense 3D points and camera poses. Guided by edge cues from events, a coarse sampling then removes redundant points while preserving fine structures. To compact scene representations, we propose a multi-stage restoration and rollback pruning method. Specifically, to mitigate structure loss during pruning, we use edge information extracted from events to restore pruned Gaussians that support details. We further perform an adaptive rollback-based pruning method to determine the suitable number of Gaussians for different scenes. Experiments demonstrate state-of-the-art performance among the evaluated methods. Compared with the strongest baseline, our method reduces average training time and average model size by factors of 37 and 4, respectively, on the TUM-VIE.

---


### 35. [Explainable Image and Weather Fusion with a Calibrated Agentic Verifier for Field Plant Disease Diagnosis](https://arxiv.org/abs/2612.08154)

**<font color=#1a73e8>作者：</font>** P. W. D. M. K. Thushari, M. A. Fathima Azka, M. S. Suhail Razeeth 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Deep learning models identify plant diseases accurately on laboratory images, but their accuracy falls on field photographs and their explanations are rarely tested. This study presents an explainable framework that fuses leaf images with weather context and verifies each diagnosis. PlantVillage and PlantDoc images were paired with real NASA POWER weather records under a controlled coupling strength. A sensor-guided gated multimodal fusion network (SG-GMF) was trained, and Grad-CAM, LayerCAM and SHAP explanations were scored with quantitative faithfulness metrics. A LangGraph agent used calibrated confidence and retrieved disease knowledge to accept or abstain. Laboratory accuracy reached 99.0% to 99.5%, but field accuracy after laboratory training was 27.1% to 42.4%. SG-GMF raised ConvNeXt field accuracy from 36.4% to 41.0%. Field calibration reduced calibration error from 0.35 to 0.07. Accepted diagnoses were 93% correct against 60% for abstained cases. Saliency leaf focus did not predict correctness, so reliable field diagnosis depends on calibrated abstention.

---


### 36. [Solar Filament Instance Segmentation with Native Maps and Detector Evidence](https://arxiv.org/abs/2612.08156)

**<font color=#1a73e8>作者：</font>** Donato Riccio  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We describe the first-place solution to the Solar Filament Segmentation Challenge 2026, an IEEE BigData Cup competition. Solar filament annotations differ in both object presence and boundary extent. Our solution combines two U-Nets that predict the mean annotation mask at native 2048-pixel resolution with two Mask R-CNN models that supply instance evidence. A component tree offers alternative outlines and separations; a learned utility model selects a non-overlapping set. On all 707 training observations, excluding each queried annotation group from neural and utility fitting gives panoptic quality (PQ) 0.458, with a conditional 90% group-bootstrap interval of 0.446-0.474. Removing both detectors lowers PQ by 0.0096; the best fixed threshold scores 0.399. On 296 multiply annotated observations with identical target weights, mean overlapping-pair IoU is 0.605 for the model and 0.517 between annotators. Misses and fine structures remain limitations. The four-network package contains 546 MB of weights. Its complete CPU notebook reproduces a submission scored 0.41 on the public leaderboard. Code, weights and notebook: this https URL. These evaluations measure agreement with annotations; physical completeness and magnetic chirality remain unmeasured.

---


### 37. [Kinematics-Enhanced Global Human Motion Capture with a Moving Monocular Camera and Sparse Inertial Sensors](https://arxiv.org/abs/2612.08160)

**<font color=#1a73e8>作者：</font>** Xueyuan Yang, Jieya Xue, Chao Yao 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Capturing world-grounded 3D human motion with a moving monocular camera and sparse body-worn inertial measurement units (IMUs) combines the complementary strengths of both modalities: visual observations resolve inertial pose ambiguity and drift, whereas inertial measurements constrain body posture under occlusion. However, existing monocular visual-inertial methods either rely on costly offline optimization or remain restricted to camera-frame estimation, leaving them unable to recover global trajectories under free camera motion. We present a visual-inertial framework for joint 3D pose and global trajectory estimation using six IMUs. To bridge these heterogeneous modalities, a kinematics-enhanced graph network incorporates skeletal structure and sensor placement to fuse 2D keypoints with IMU orientations, supplemented by dense image features. For global motion recovery, a trajectory branch integrates camera angular velocity to disentangle camera egomotion from subject motion and enforces foot-ground contact constraints to reconstruct coherent global trajectories. Evaluated on TotalCapture, 3DPW, and EMDB, our framework outperforms representative vision-only, inertial-only, and prior visual-inertial baselines in both camera-frame pose accuracy and world-frame trajectory recovery.

---


### 38. [DAH-GS: Degradation-Aware Hyperspectral Gaussian Splatting from Compressive Spectral Measurements](https://arxiv.org/abs/2612.08164)

**<font color=#1a73e8>作者：</font>** Yuqiao He, Xiaoyan Liu, Jianxu Mao 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Hyperspectral novel-view synthesis (HNVS) learns 3D scene representations with wavelength-dependent appearance from multi-view hyperspectral images (HSIs), which are often time-consuming to acquire. Coded aperture snapshot spectral imaging (CASSI) enables rapid HSI acquisition through compressive measurements. However, independent per-view HSI reconstruction is inherently ill-posed and sensitive to imaging model mismatch. For multi-view CASSI, a shared 3D representation can exploit cross-view consistency to jointly constrain scene reconstruction and degradation estimation. Motivated by this, we present Degradation-Aware Hyperspectral Gaussian Splatting (DAH-GS), which directly learns a hyperspectral 3D Gaussian representation from multi-view CASSI measurements. Specifically, DAH-GS incorporates the CASSI forward model to optimize the shared 3D representation without per-view HSI reconstruction. Additionally, DAH-GS jointly estimates global imaging parameters and frame-wise geometric corrections to account for calibration errors and perturbations during acquisition. We build a real CASSI system and evaluate DAH-GS on synthetic and real data. Experiments demonstrate that our method achieves high-quality HNVS even under time-varying geometric perturbations. The estimated imaging parameters can also be plugged into existing CASSI reconstruction methods to improve reconstruction quality. The code and dataset will be released upon publication.

---


### 39. [Stably Wrong: Temporal Filtering Stabilises Hallucination in Generative Video Super-Resolution](https://arxiv.org/abs/2612.08166)

**<font color=#1a73e8>作者：</font>** Guofu Tang, Jiaxing Lai  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Generative super-resolution synthesises convincing fine texture, but applied frame by frame to video it flickers. A common, training-free remedy is a flow-guided recursive filter that warps the previous output and blends it with the new frame, and its success is judged by frame-difference metrics, which implicitly equate temporal stability with faithful restoration. We question this assumption and show that the filtered video is often stably wrong: beyond the input's resolution limit, the generated texture is largely unrelated to the true texture, and the filter averages away the part that flickers while keeping the part that persists. Unlike prior work, which designs alignment modules or treats stabilisation as purely beneficial, we provide a diagnostic framework for this setting: a per-band measure of how much generated texture is true and how persistent the rest is, a motion-compensated Fourier model that separates interpolation dissipation from correlated averaging, a sharper transport used as a controlled probe, and a lower bound that locates where no filter that sees only the video can separate true texture from stable hallucination.

---


### 40. [Unsupervised Deep LSTM-Autoencoder for Anomaly Detection in GOOSE-Based Digital Substation](https://arxiv.org/abs/2612.08172)

**<font color=#1a73e8>作者：</font>** Hong Nhung Nguyen, Lilia Tightiz, Sunwoo Kim  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Modern digital substations increasingly integrate information and communication technologies (ICT) and cyber-physical systems (CPS) to enhance monitoring and control capabilities. However, this integration also exposes substations to a growing risk of cyber attacks, making cybersecurity a critical concern. Intrusion Detection Systems (IDS) offer a promising solution for identifying abnormal behaviors and detecting potential threats. Due to the limited availability of labeled attack data, this paper proposes an unsupervised learning approach using a long short-term memory autoencoder (LSTM-Autoencoder) to detect anomalies in Generic Object-Oriented Substation Event (GOOSE) messages transmitted over process and station bus networks. The method relies on analyzing reconstruction errors to identify deviations from normal communication patterns. Both normal and attack network traffic data are captured to train and evaluate the model. Experimental results demonstrate that the proposed approach achieves an intrusion detection of high accuracy, highlighting its effectivenesgs in enhancing substation cybersecurity.

---


### 41. [Learning LiDAR-Derived Tree Geometry From RGB-D Toward Leaf Area Estimation](https://arxiv.org/abs/2612.08176)

**<font color=#1a73e8>作者：</font>** Freddy Sikouonmeu, Manuela Zude-Sasse, Dominique Courault 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Leaf area (LA) is a key canopy trait related to plant growth and physiological activity, making its estimation important for robotics and automation in agriculture and forestry. Acquiring reference tree-level LA requires defoliation and manual measurement, constraining ground-truth to a small number of plants. LiDAR enables non-destructive extraction of geometric canopy descriptors that serve as effective LA proxies for trees, yet their acquisition demands complex 3D reconstruction pipelines and costly specialized hardware, constraining practical field deployment. Image and RGB-D sensors provide low-cost alternatives, but direct canopy descriptor extraction is challenging due to occlusion and incomplete depth. We bridge this gap through cross-modal supervision: LiDAR-derived descriptors serve as training targets, shifting LiDAR from an inference-time sensor to a training-time supervisor, while retaining the interpretable geometric link to LA. We propose MVDesc-Net, a multi-view cross-modal framework predicting LiDAR-derived descriptors from RGB-D, and introduce Irriwell, a multimodal apple-orchard dataset collected over three years under real orchard conditions. At 905 nm, MVDesc-Net predicts LiDAR-derived descriptors with Spearman rank correlations of $\rho = 0.721$, $0.923$, and $0.958$ for canopy height (H), projected canopy area (PA), and voxel canopy volume (VCV), respectively. Downstream LA estimation yields $\rho$ of 0.891, 0.624, and 0.867 for H, PA, and VCV, respectively, with absolute errors competitive with the LiDAR-derived baseline, providing within-orchard evidence of LiDAR-to-RGB-D structural transfer.

---


### 42. [AVANT: Agentic Audio-Video Editing with Attention Control](https://arxiv.org/abs/2612.08199)

**<font color=#1a73e8>作者：</font>** Wen Zhang, Jiacong Xu, Dingqiang Ye 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Visual and auditory information are closely intertwined in videos, making joint audio-video editing essential for coherent multimodal content manipulation. However, existing research has largely focused on video-only editing, while joint editing methods often require costly training on large-scale paired data. Pretrained audio-video generation models offer a promising foundation, but adapting them to precise, content-preserving editing remains challenging. In this work, we propose AVANT, a training-free agentic framework for instruction-guided joint audio-video editing. AVANT translates complex instructions into executable editing plans and adaptively orchestrates specialized perception and editing tools. At its core, task-adaptive attention control selectively modulates the self-attention of the pretrained audio-video generator across task-specific denoising stages, enabling precise modifications while preserving non-target content. We further introduce AVANT-Bench, a benchmark covering diverse editing tasks with an emphasis on joint editing, together with a unified multi-dimensional evaluation protocol. Extensive experiments demonstrate that AVANT consistently outperforms prior methods in editing accuracy, content preservation, and perceptual quality while maintaining strong cross-modal consistency, highlighting the potential of pretrained generative models for flexible, controllable, and training-free joint editing.

---


### 43. [AtlasField: Learning Textured 3D Assets as Continuous Atlases](https://arxiv.org/abs/2612.08203)

**<font color=#1a73e8>作者：</font>** Slava Elizarov, Alexey Bokhovkin, Konstantinos Tertikas 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> AI-generated 3D assets look right, but are built poorly for graphics pipelines. Leading generators define geometry in 3D space, where nearby surfaces merge (a jacket fuses to the torso, a hand to the pocket) and unwrapped UV maps shatter into hundreds of fragments. A surface defined over its UV atlas avoids both: no unwrapping is needed, and points that are neighbors within a chart are neighbors on the surface by construction. Earlier atlas-based generators, however, store this surface on a pixel grid, losing detail and leaving chart boundaries unjoined. We introduce AtlasField, combining the visual fidelity and continuity of 3D-space generators with the editability of atlas-based ones. AtlasField represents geometry, appearance, and chart support as continuous fields over a UV atlas, with a boundary transition map that joins atlas cuts. Metric-guided meshing converts it into a mesh that keeps the native UVs. Because Chamfer distance compares only point positions and misses wrongly joined or split surfaces, we propose surface-structure metrics: false-connection and false-disconnection rates, and paired geodesic distortion. In reconstruction experiments, our autoencoder, AtlasField-VAE, joins less than 1% of point pairs that should stay apart, where 3D-space models join over 80%, and splits less than 1% of pairs that should stay joined, where raster-atlas methods split over half. AtlasField-VAE keeps Chamfer distance close to the best 3D-space autoencoders and reconstructs texture most faithfully in our comparison. We also train an AtlasField-based generator that is competitive with leading 3D generators in rendered appearance, and goes from an input image to a textured mesh 1.5-5x faster than the baselines. Its assets come with native atlases and separable parts, so they can be retextured and taken apart without unwrapping or segmentation.

---


### 44. [Be Precise: Enriching Pretrained Generators with Structured Attribute Control](https://arxiv.org/abs/2612.08204)

**<font color=#1a73e8>作者：</font>** Hao Phung, Fengbei Liu, Ilan Richter 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Modern generative models increasingly emphasize open-ended control through natural language. Yet, many real-world applications demand a different capability: the ability to precisely generate content according to a well-defined set of domain-specific attributes. Achieving such control requires learning how numerical measurements and categorical labels manifest visually, as well as how their interdependencies shape the generated content. To this end, we propose a lightweight conditioning framework that enriches pretrained generators with domain-specific attribute control. Our unified attribute encoder guides a generative backbone through complementary pathways of global feature modulation and fine-grained attribute-level cross-attention. Extensive experiments across diverse domains, including 3D chest CT synthesis and satellite image generation, demonstrate substantial improvements in generation quality and attribute adherence over text-only conditioning. Moreover, we demonstrate the downstream utility of our approach by using attribute-controlled synthetic CT volumes to augment training data and improve clinical screening performance.

---


### 45. [Answer Set Programs with Intensional Functions and Aggregates](https://arxiv.org/abs/2612.08207)

**<font color=#1a73e8>作者：</font>** Pedro Cabalar, Jorge Fandinno, Joshua Gryzen 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> We introduce a new framework for Answer Set Programming (ASP) with intensional functions and aggregates that generalizes several existing approaches. We use this framework to define an extension of ASP where users can define their own functions, implement a new system called funasp that extends clingo to support this new language, and show that this more convenient function-based representation does not incur a performance penalty on our benchmarks.

---


### 46. [WireDiT: A Vertex-Slot Diffusion Transformer for 3D Wireframe Reconstruction](https://arxiv.org/abs/2612.08223)

**<font color=#1a73e8>作者：</font>** Jan Skvrna, Miroslav Purkrabek, Lukas Neumann  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We present WireDiT, a diffusion-transformer method for structured 3D building wireframe reconstruction from sparse ground-level observations: a noisy SfM point cloud, scale-fitted monocular depth, camera poses, and semantic segmentations. Unlike approaches that depend on explicit corner candidates or edge proposals, WireDiT formulates reconstruction as conditional vertex-set generation. A Perceiver-style scene encoder pools the input scene into conditioning tokens anchored to real 3D points, preserving both semantic evidence and metric location. A flow-matching DiT then denoises vertex slots, predicts valid vertices, and pairwise edge logits. At inference, a global pass estimates the coarse roof structure, a hull-cropped second pass refines the same slots using denser local evidence, and medoid consensus stabilizes the stochastic sampler. By applying diffusion only to 64 vertex slots, WireDiT keeps two-stage consensus inference practical, running in seconds. We primarily evaluate on HoHo and additionally on Building3D. On HoHo, WireDiT sets a new state of the art on unseen houses, achieving $\text{HSS}=0.654$ and the highest vertex $F_1=0.791$. Ablations show that point-anchored scene tokens and roof-specific Gestalt semantics are central to the model's accuracy. The code is available on this https URL.

---


### 47. [SlipWM: A Transmission-Aware World Model for Robotic Colonoscopy](https://arxiv.org/abs/2612.08226)

**<font color=#1a73e8>作者：</font>** Tuan-Anh Le, Anh Mai Vu, Son Thai Ly 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A world model can follow a command faithfully and still be wrong about a flexible robot: between the motor that pushes the insertion tube of an endoscope and the camera at its tip lies a hidden transmission state, such as roller slip, shaft buckling or tip contact, that decides whether a push moves the tip at all. We study this problem on a public robotic colonoscopy dataset that records commands, motor encoders, endoscopic video and an electromagnetically (EM) tracked tip, and use the tracker as physical ground truth for what each command did. In 21% of the seconds in which the robot pushes at full command, the tip moves less than 2 mm while the motor turns at its usual speed. We propose SlipWM, a world model that infers the hidden state from a few seconds of optical flow, encoders and commands, and samples the future in two stages with diffusion: first the image motion the camera will see, then the tip trajectory given it. Because its first stage needs no tracker, it adapts to a new acquisition set from episodes without EM; when stalls are rare in training and no such episodes exist, slip augmentation, counterfactual stalls made from recorded pushes, supplies the missing regime. Used as a virtual sensor that needs no tip tracker at deployment, it predicts stalls one second ahead on held-out episodes with an AUC of 0.93 (0.88 for new stalls), ahead of a classifier with the same encoder and of optical-flow and privileged EM baselines. Models trained on acquisition sets in which stalls are rare predict tip advance for most stalls in other sets; a fine-tuned 4B-parameter video world model does so for 76% of them with the EM history as input and 86% without it. With episodes of the new sets without EM, SlipWM predicts advance for 29% of the stalls, against 43% for the video model, and raises the stall AUC on held-out episodes of these sets from 0.82 to 0.92.

---


### 48. [CondGaze: Field-Mediated Gaze Forecasting and Generation in Video](https://arxiv.org/abs/2612.08229)

**<font color=#1a73e8>作者：</font>** Tuan-Anh Le, Anh Mai Vu, Son Thai Ly 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video saliency models predict where people tend to look; many applications need where a particular viewer will look next, and how that would change if the video did. We forecast a viewer's next two seconds of gaze from one second of it, as a distribution over trajectories. In CondGaze, a diffusion prior of eye movements trained on gaze alone learns, through zero-initialized cross-attention, to read a where-field predicted from the video. Under the energy score, a strictly proper score of whole trajectories, CondGaze is clearly better than the baselines, the recent Infinite Gaze included, in 22 of 24 comparisons on four test sets (by 3 to 35%). Learning to read the field beats steering the same prior with it by 7 to 11% on three of four datasets, and a mixture head instead of diffusion is clearly worse on three. As the video enters only through this field, the field is the single interface to the video: an edit needs only a field that has seen it, other viewers' gaze can sharpen it, and a forecast of it lets CondGaze run live, at a cost of 0.6 to 9.2%. In an application to colonoscopy, endoscopists read videos with and without a detector's boxes: reading the boxed video's field, CondGaze forecasts the boxed sessions far better (energy score 0.950 against 1.211) and predicts the boxes' average pull on gaze, even if only its field saw one, whereas the same model reading fixed video features predicts almost none; as a six-parameter layer of the field, the box is learned from one reader. Chained from a point of the field, its forecasts also generate gaze for whole videos with none observed, clearly better than Infinite Gaze, which also generates gaze for whole videos, in every time band of four test sets.

---


### 49. [Seeking the Human in Responsible AI](https://arxiv.org/abs/2612.08230)

**<font color=#1a73e8>作者：</font>** Teresa Scantamburlo  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Responsible AI is committed to translating ethical principles into practice through technical methods, measurements and governance mechanisms. Yet these efforts share a common blind spot: the moral development of those who design, deploy and use AI systems. In this paper, I contend that Responsible AI ultimately depends not only on external ethical procedures, but also on fostering the moral agency of human actors. I support this position by examining how prevailing approaches, both principled and engineering-based, overlook the human capacities that underpin ethical judgment, and propose theoretical and practical directions for recentring Responsible AI around human moral development.

---


### 50. [Q-PACE: Quorum-Controlled Private Aggregate Release for Decentralized IoT Data Processing](https://arxiv.org/abs/2612.08231)

**<font color=#1a73e8>作者：</font>** Nicholas Milikich, Adam Saros  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Distributed Internet of Things (IoT) deployments increasingly require cross-domain analytics without transferring sensitive streams to a common administrative authority. Existing privacy-preserving aggregation mechanisms protect individual inputs, but deployment under intermittent connectivity introduces a second challenge: the same logical query may be retried across different aggregation committees, creating opportunities for unintended additional disclosures. This paper proposes Q-PACE, a quorum-controlled private aggregate release framework that couples bounded local feature extraction, additive secret sharing, distributed noise injection, and a replicated privacy expenditure ledger. Rather than treating retry and privacy accounting as independent functions, Q-PACE binds each attempted release to a unique query identifier, a predetermined participant roster, and an explicit privacy reservation. A conservative Gaussian-based accounting analysis is developed for fixed-roster device-level replacement adjacency, including integer-valued contributions and modular reconstruction. The design separates confidentiality of intermediate contributions from privacy of released statistics and defines failure semantics that prevent a retry from silently reusing an exhausted budget. The evaluation framework combines wearable activity statistics, synthetic deployment configurations, analytical privacy-utility curves, and numerical performance scenarios. Together, these characterize the interplay among release availability, communication overhead, and cumulative disclosure in decentralized IoT analytics.

---


> [!TIP]
> 当前位于：**1-50**（第 1/14 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：**1-50** | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-600](./part-12.md) | [601-650](./part-13.md) | [651-679](./part-14.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
