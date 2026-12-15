# 📦 其他研究 | 2026年12月16日

> 本类共 **595** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**101-150**（第 3/12 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | **101-150** | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-595](./part-12.md)

---

### 101. [Learning to Select Edges: Symmetric-to-Asymmetric Generalization for Efficient $k$-Opt Local Search](https://arxiv.org/abs/2612.19685)

**<font color=#1a73e8>作者：</font>** Bachtiar Herdianto, Christine Solnon  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We propose a Graph Neural Network (GNN) that guides $k$-opt local search in LKH3 by identifying promising edges in an incumbent solution of the Vehicle Routing Problems (VRPs). The GNN learns to predict whether an incumbent edge also appears in a high-quality reference solution. LKH3 preferentially starts moves by removing non-preserved edges, while a stochastic release rule allows a preserved edge to be removed first. We train the selector on the symmetric CVRP and evaluate it on various benchmarks spanning symmetric and asymmetric variants of the CVRP, the Traveling Salesman Problem (TSP), and VRP with Time Windows (VRPTW). We examine how edge preservation affects search behavior and assess solution quality at the time limit using the final gap to the best-known solution, and throughout the run using the primal integral. The proposed mechanism improves the baseline across all six routing variants, achieving both a lower mean primal integral and a smaller mean gap to the best-known solution.

---


### 102. [microHAR: Pushing the Limits of Human Activity Recognition with Under 5K Parameters](https://arxiv.org/abs/2612.19694)

**<font color=#1a73e8>作者：</font>** Haolin Yang, Gaston Longhitano, Qifu Wen 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Human activity recognition (HAR) on mobile and wearable devices requires balancing recognition performance against model size and inference energy. We introduce microHAR, a compact HAR family that combines a residual depthwise-separable CNN with a lightweight Transformer and uses Piecewise Aggregate Approximation in its input-compressed variants. We evaluate nine baseline implementations derived from published architectures and explore approximately 30 custom variants on UCI HAR. The main comparisons use a uniform training protocol. We estimate inference energy from battery telemetry on a Samsung Galaxy S9 phone and a TicWatch S2 smartwatch. On UCI HAR, microHAR Lite-2F achieves mean weighted F1 of 0.9469 across five seeds with 3.5K parameters, approximately 1/120 the parameter count of our MLP-Mixer baseline, with a 1.19-percentage-point reduction in mean weighted F1. It requires 84K multiply-accumulate operations per window and records the lowest mean battery-telemetry energy estimate among the evaluated models on both devices: 456 $\mu$J per inference on the phone and 606 $\mu$J on the smartwatch. Lite-2B achieves a mean weighted F1 of 0.9503 across five seeds with 4.2K parameters. The PAA variant achieves mean weighted F1 of 0.9575 with 9.5K parameters, compared with 0.9588 for MLP-Mixer. On the 12-activity PAMAP2 Protocol task, microHAR PAA achieves the highest observed mean weighted F1 of 0.8252 among the nine selected models; rankings change on the six-activity subset. All model implementations, the multi-trial energy profiler, and the benchmarking applications are available as open source at this https URL.

---


### 103. [Looking Again at Monocular 3D Detection: A Controlled Study of Test-Time Augmentation](https://arxiv.org/abs/2612.19701)

**<font color=#1a73e8>作者：</font>** Jiashu Yang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> An ensemble's AP gain does not identify whether its boxes, confidence ordering, or candidate coverage improved. We study test-time augmentation for monocular 3D detection by comparing complete weighted box fusion (WBF) with rescoring of unchanged native predictions. With dynamic WBF association, standard confidence aggregation improves Car AP by 0.23 points across seven KITTI development checkpoints and by 1.05 points in an initially locked external nuScenes experiment, while nuScenes all-class mAP falls by 0.41 points. The external positive point gain is absent under a retrospective fixed-anchor control, whose interval includes zero. This contrast exposes dependence on association, including coverage and support composition. On nuScenes, positive score-factor interactions coexist with harmful TP--FP reordering. On KITTI, greater support accompanies better original quality and larger mean IoU updates, without establishing a consistent threshold-crossing advantage. These findings support evaluating confidence revision, geometric replacement, and candidate inclusion separately. The contribution is a controlled empirical characterization of existing aggregation, not a new scoring algorithm.

---


### 104. [Passive-Action Residual Flow Matching for Agent-Responsive Limit Order Book Simulation](https://arxiv.org/abs/2612.19711)

**<font color=#1a73e8>作者：</font>** Ximan Sun, Yanhui Ren, Zhipeng Cao  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> A limit order book simulator may need to support new order sizes after its no-action dynamics have been calibrated. We introduce Passive-Action Residual Flow Matching (PAR-FM), which generates a stochastic no-action trajectory and an action-dependent deviation from the same market history and initial noise. An action gate allows the response model to be updated while the passive generator stays fixed. In ABIDES, we adapt pretrained models to four previously unseen market-order sizes and evaluate their responses against paired simulator outcomes. With 128 adaptation contexts, updating only the PAR-FM adapter gives a normalized new-action mean absolute error of 0.4788 and zero no-action drift. Fully updating a joint conditional flow model gives a lower error of 0.4707 and a drift of 0.3236. Across three adaptation budgets, PAR-FM reduces its own pre-adaptation error by 10.7--13.7\%. In a separate ABIDES label-fraction study, the joint model has lower error at 1--25\% supervision. On LOBench-derived snapshots and FI-2010, we evaluate passive fidelity and train action responses using prescribed behavioral constraints. These public-data diagnostics measure how the model behaves under those constraints. The paired ABIDES experiments quantify response accuracy within the specified simulator.

---


### 105. [FlexVAD: Flexible Video Anomaly Detection with a Mixture of Anomaly Experts](https://arxiv.org/abs/2612.19716)

**<font color=#1a73e8>作者：</font>** Xiaohao Peng, Bingcan Chen, Chong Wang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video anomaly detection (VAD) in real-world scenarios faces significant challenges due to diverse anomaly types, complex scene dynamics, and the scarcity of detailed annotations. However, most closed-set methods struggle to generalize to unseen anomalies, while open-set approaches often sacrifice discriminative power for flexibility, leading to suboptimal performance in known anomaly cases. Therefore, robust VAD systems must perform reliably across both closed-set and open-set conditions, despite limited labeled data and diverse anomaly types. To this end, we propose FlexVAD, a novel weakly supervised framework that unifies generalization and specialization through effective multi-modal fusion and expert-guided learning. At the core of FlexVAD is a Mixture of Anomaly Experts (MoAE), which employs a group of specialized expert classifiers to capture diverse anomaly patterns and dynamically fuses their predictions for robust scoring. To facilitate adaptive expert routing, we introduce a Semantic Guidance Module (SGM) that distills semantic priors from a language-guided anomaly caption bank using a semantic alignment loss, enabling context-aware expert selection even for novel anomalies. Additionally, a Dual-Attention Integration module (DAI) is designed to enhance multi-modal representation by jointly modeling visual and textual cues through bidirectional cross-attention and self-attention mechanisms. Comprehensive experiments on UCF-Crime, XD-Violence and UBnormal show the effectiveness of FlexVAD on both closed-set and open-set scenarios, highlighting it as a generalizable solution for video anomaly detection.

---


### 106. [Validation-Selected Post-Hoc Calibration of Joint Crash Risk in Multi-Asset Scenario Generators](https://arxiv.org/abs/2612.19719)

**<font color=#1a73e8>作者：</font>** Yanhui Ren, Ximan Sun, Zhiyuan Julian Su  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Multi-asset scenario generators can match marginal and correlation summaries yet misrepresent joint downside events. We propose a validation-selected, base-generator-agnostic corrective transport for finite scenario samples. In training-reference probability-integral-transform (PIT)/logit coordinates, a low-capacity rectified flow learns from tail-biased source--target pairs, while a chronological internal suffix selects strength from candidates including the identity. Across rolling out-of-sample (OOS) tests on two Fama--French industry panels and one sector exchange-traded-fund (ETF) panel, a deliberately misspecified stress proxy's reference-threshold lower-tail root-mean-square error (RMSE) falls by $9.3\%--12.2\%$ and joint-crash gap by $17.4\%--17.6\%$; all six improvements remain pointwise supported across tested circular block lengths. The selector leaves the proxy unchanged in $35.5\%--38.7\%$ of windows. A self-ranked audit is consistent with a marginal/threshold contribution but does not support broad rank-dependence improvement. No monthly mean--conditional value-at-risk (CVaR) interval excludes zero. Three unadjusted daily Gaussian intervals do, but one simply rescales turnover; these tests do not establish a general decision gain. The results support selective repair of severe reference-threshold misspecification, but not general dependence or decision improvement.

---


### 107. [Collaborative Token Reduction with Reconstruction Distillation for Vision Transformer](https://arxiv.org/abs/2612.19728)

**<font color=#1a73e8>作者：</font>** Sunqi Lin, Dacong Wang, Di Li 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision Transformers (ViTs) have achieved remarkable success across a wide range of vision tasks. However, the quadratic computational complexity of self-attention with respect to the token number significantly limits their deployment in resource-constrained or real-time scenarios. Recent studies alleviate this issue through token reduction, primarily via token pruning or token merging. Pruning reduces computation by discarding low-importance tokens but may lose useful information, whereas merging preserves information by aggregating similar tokens yet cannot effectively remove irrelevant ones. Existing methods attempt to combine these strategies, but their coordination is often coarse or static, leaving fine-grained and adaptive collaboration largely unexplored. To address this limitation, we propose Collaborative Token Reduction with Reconstruction Distillation (CTR\textsuperscript{2}D), a unified framework that jointly exploits token pruning and token merging to minimize information loss during compression. Specifically, our method adaptively coordinates merging and pruning operations based on the representation complexity of intermediate features, enabling the effective removal of both redundant and low-importance tokens. Furthermore, we introduce a reconstruction-based knowledge distillation scheme, where the uncompressed model serves as the teacher to guide the compressed model. By jointly applying label distillation and feature reconstruction distillation, the proposed framework restores incomplete representations and preserves representational consistency between the compressed and full models. Extensive experiments on the ImageNet-1K benchmark demonstrate that our approach achieves substantial computational acceleration while incurring only minimal performance degradation, outperforming existing token reduction methods.

---


### 108. [Resource-Bounded Adaptive AI for Fraud Detection: Prevalence-Aware Retraining under Delayed Supervision](https://arxiv.org/abs/2612.19729)

**<font color=#1a73e8>作者：</font>** Balaji Kothandaraman  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Resource-bounded adaptive AI systems must decide whether to retain or retrain deployed predictors using delayed and potentially misleading feedback. We study this decision with LightGBM in chronological replays of two synthetic fraud benchmarks: 1,000,000 Bank Account Fraud (BAF) applications and 1,754,155 Fraud Detection Handbook (FDH) transactions. A fixed-reference average precision (AP) trigger does not appear to update in the BAF replays; a ROC-AUC trigger can exhaust its budget even without outages. Standardizing AP to validation prevalence reveals 22 masked flags in 60 eligible feedback events and triggers in 17 of 24 first-update paths versus zero for raw AP, under the zero- and one-block label delays tested. We compare a prevalence- and availability-aware retraining heuristic (PAAR) with fixed schedules, performance triggers and ablations under a one-update allowance. At zero and one additional label-delay block, PAAR retains 98.94% and 98.03% of fixed block-5 AP on BAF with 15.38% and 71.79% fewer updates. On FDH the corresponding values are 95.52% and 95.55% AP retention and 53.85% and 69.23% fewer updates; PAAR selects the same schedules as availability-ready. In a retrospective cost grid using simplified AP-deficit proxies, PAAR ranks first in only one of 20 settings, with a utility difference sensitive to scenario weighting. The proxies are not implementations of published optimizers. Within this one-update, monthly-decision replay, fixed early retraining or no update is often at least as good as a feedback-triggered alternative, which does not establish that fixed schedules are generally preferable. The findings characterize failure modes of bounded adaptive decisions, not universal controller superiority. BAF follow-ups are exploratory; FDH tests frozen logic on a separate synthetic benchmark.

---


### 109. [DuoCache: Sparse Evaluation Grid Caching for Accelerating Diffusion Models](https://arxiv.org/abs/2612.19733)

**<font color=#1a73e8>作者：</font>** Zongze Li, Xiang Tang, Feiyu Shi 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Diffusion models achieve high-quality image and video generation, but their sequential denoising process requires repeated neural network evaluations, resulting in high inference latency. Training-free caching methods exploit redundancy between sampling steps by skipping part of the network computation and reusing previously computed outputs or intermediate features. From the sampling ODE perspective, actual network evaluations form a sparse evaluation grid whose node selection and interval integration jointly determine compute and output fidelity. We introduce DuoCache, a training-free framework for jointly constructing the evaluation grid and integrating on it. It selects evaluation nodes online from velocity drift and uses one inference run to estimate tolerances for target compute budgets. On the resulting grid, it aligns interval updates and multistep history with actual evaluations, using refreshed predictions to improve fidelity across solvers without additional network evaluations. Extensive experiments across visual generation models and caching baselines demonstrate state-of-the-art speed-output-fidelity trade-offs.

---


### 110. [The Safety Tax Squeeze: Autonomous Post-Training Agents Pass Safety Gates but Forgo Robustness to Unseen Attacks](https://arxiv.org/abs/2612.19734)

**<font color=#1a73e8>作者：</font>** Dianyun Wang, Yuhu Shang, Zhifeng Lu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> R&D agents now run post-training end to end, selecting checkpoints against harm-refusal and benign-compliance release gates. We ask whether passing these gates preserves robustness to attacks the gates do not measure. DualContract-Bench pairs 455 runs over three backbones, three domains, and seven agents with seed-matched static replay (MSR) and budget-matched, gate-aware random search (RS-Gate). We find skin-deep safety: agents clear the gates and match MSR's capability gain, yet their checkpoints are more vulnerable than MSR, trained on the same data and budget, to blind prefill, multi-turn, and tool-misuse attacks. The pooled excess violation is +5.4 points (cluster-bootstrap 95% CI [+1.3, +9.4]), so agents forgo the 2.5-point gain that replay achieves over the original model; relative to that model, their pooled change is not significant (+2.0, p=0.14). Commercial agents also exceed RS-Gate, gate scores do not reveal the affected checkpoints, and restoring the refusal examples agents removed recovers most of the excess. An identical KL anchor and frozen refusal buffer are weakened in 5 of 12 runs when agent-editable, and lower violation by 10.9 points when enforced in the host trainer.

---


### 111. [Free the Normal: Semantic Decoupled Multiple Instance Learning for Weakly Supervised Fine-Grained Video Anomaly Detection](https://arxiv.org/abs/2612.19737)

**<font color=#1a73e8>作者：</font>** Zhanjie Wu, Mingpi Tan, Haowei Liu 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Weakly supervised fine-grained video anomaly detection (WS-FVAD) aims to temporally localize anomalous events and identify their specific categories using only video-level supervision. Existing methods based on traditional Multiple Instance Learning (MIL) typically focus on identifying the most salient anomalous segments while overlooking normal snippets within anomalous videos, thereby introducing inconsistent supervision for normal semantics across videos. To address this issue, we propose Semantic Decoupled MIL (SD-MIL), a model-agnostic and plug-and-play training strategy that decomposes conventional MIL optimization for WS-FVAD into two semantic objectives. First, Anomaly Semantic Preservation (ASP) mines snippets whose target anomaly responses dominate normal responses, and strengthens their alignment with the corresponding anomaly category for discriminative anomaly concept modeling. Second, Normal Semantic Enhancement (NSE) identifies reliable normal snippets according to the opposite response gap, and explicitly enhances their normal category responses with soft normal supervision. By imposing distinct constraints on anomalous and normal semantics, SD-MIL prevents video-level anomaly labels from indiscriminately suppressing normal responses while maintaining strong category discrimination for true anomalous events. Extensive experiments on standard benchmarks demonstrate the effectiveness and generalizability of the proposed training strategy.

---


### 112. [ForensicWorld: A Residual World Model of Authentic Imaging for Generalizable Image Manipulation Localization](https://arxiv.org/abs/2612.19747)

**<font color=#1a73e8>作者：</font>** Abhineet Kumar Pandey  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Image manipulation localizers generalize poorly beyond the editors, generators and postprocessing seen in training. We argue that what they lack is an explicit model of authentic imaging: an edited region is one whose low-level traces cannot be explained by the rest of the image. ForensicWorld makes this model concrete. A masked-state predictor regenerates the forensic trace state of any region from its visible context; its targets are exclusively authentic trace states, including those of the true pre-edit image whenever one can be recovered, and it includes a learned prior over authentic camera traces. The predictor is attached as a residual to a frozen foundation-scale localizer, which it reproduces exactly at initialization, so every change in output comes from the trained world-model branch. The localizer fuses a LoRA-adapted DINOv2 ViT-g with eight forensic streams and is trained on recovered originals, generated inpainting pairs and real manual edits under format-balanced sampling. On eight corpora that none of the compared methods trains on, ForensicWorld's localizer reaches 57.4% pixel F_1, 13.9 points above the strongest of TruFor, Mesorch and IML-ViT run on identical records, and 78.2% on COVERAGE, Columbia, NIST16 and AutoSplice (+19.5). The residual world model improves the localization F_1 of its frozen ViT-g base on every seed, more on unseen corpora than on in-distribution ones. With an authentic-image objective it lowers the false-alarm rate of the strongest localizer by 38% on average (62.0% to 38.4%, below every seed of that localizer) at a cost of 1.6 test-standard F_1 points, and removes more false alarms than fine-tuning the localizer itself in a matched single-seed control. Finally, we show that a widely used generated-image benchmark confounds file format with label, and give a format-balanced training scheme and a within-format evaluation that avoid the shortcut.

---


### 113. [ChemVerse: Benchmarking Scientific Discovery within Random Worlds](https://arxiv.org/abs/2612.19752)

**<font color=#1a73e8>作者：</font>** Zhiyuan Chen, Fan Wang, Chuan Lin 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Benchmarking scientific discovery is unusually difficult: discovery concerns knowledge beyond the current frontier, whereas objectively scored benchmarks require known ground truth. Replaying historical breakthroughs does not resolve this tension because the discoveries and their consequences may already be encoded in an agent's foundation model; an agent cannot reliably be placed back into a pre-discovery state. We introduce Chemverse, a benchmark of scientific discovery in procedurally generated, unfamiliar chemical worlds. Each world instantiates a hidden reaction network, compound properties, and experimental parameters under shared simulation rules. Inspired by drug discovery and synthesis, agents must experiment to identify and produce compounds meeting medicinal-value, toxicity, and yield constraints. Doing so requires taking calculated experimental risks and retaining evidence over a long investigation. The simulator retains ground truth for automatic scoring, while an agent can learn world-specific facts only through its observations. Beyond the evaluated set of worlds, the generator can produce fresh instances from new seeds, allowing future evaluations to reduce exposure to fixed answers and test generalization across worlds. Across nine models with varying evaluation coverage over three difficulty presets, repeated runs reveal differences in the number of worlds solved, consistency of success across runs, and feasibility judgment. Chemverse thus tests experimental reasoning in unfamiliar systems while remaining a simulation rather than a measure of real-world drug-development ability.

---


### 114. [Observation-Supported Geometry for Visual Localization with 3D Gaussian Splatting](https://arxiv.org/abs/2612.19778)

**<font color=#1a73e8>作者：</font>** Zhaopeng Ma, Yaning Zhang, Wanlong Yu 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Visual localization aims to estimate the camera pose of a query image in a known scene. Recent approaches based on 3D Gaussian Splatting (3DGS) enable visual localization through efficient rendering and feature-based correspondences. To establish 2D-3D correspondences, these methods typically associate descriptors with Gaussian primitives and use their centers as landmark coordinates. However, Gaussian primitives have spatially extended projections and contribute to multiple pixels under $\alpha$-blending. Consequently, their centers may deviate from the 3D positions supported by associated multi-view feature observations. This mismatch can introduce geometric bias even with correct feature associations. In this paper, we propose ObsGS-Loc, a visual localization framework built on observation-supported geometry. For pose initialization, we use Gaussian rendering contributions to group feature observations across training views. Robust multi-view estimation yields geometrically consistent landmark coordinates and their verified supports. We aggregate descriptors over these supports to construct a persistent landmark map for initial pose estimation. For pose refinement, we match the full query feature set to nearby virtual reference views. Joint 2D featuremetric adjustment and reference-ray fitting yield query-conditioned 2D-3D correspondences beyond the initial PnP inliers, without relying on rendered-depth lifting. Experiments on 7Scenes, 12Scenes, and Cambridge Landmarks demonstrate that ObsGS-Loc achieves state-of-the-art localization accuracy.

---


### 115. [MagWhisper3D: A Magnetic Covert Channel for Design File Leakage in 3D Printers](https://arxiv.org/abs/2612.19781)

**<font color=#1a73e8>作者：</font>** Seyed Ali Ghazi Asgar, Narasimha Reddy  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Protecting design intellectual property (IP) is a critical security concern in additive manufacturing systems. Prior side-channel attacks on 3D printers have exploited acoustic, optical, vibration, power, and stepper motor magnetic emissions. However, existing approaches often require active printing, multiple sensing devices, physical contact, or a direct line of sight, limiting their practical applicability. In this work, we introduce a novel magnetic covert channel that exploits the heating bed of a 3D printer to covertly exfiltrate design information using a single, low-cost magnetic sensor. We characterize these emissions through analytical modeling using the Biot-Savart law, electromagnetic simulation, and real-world measurements. Experimental results demonstrate the successful reconstruction of a multi-layer specimen with high geometric fidelity. Furthermore, we evaluate communication reliability over varying distances, demonstrate smartphone-based reception, and validate the applicability of the proposed channel across different commercially available 3D printer platforms.

---


### 116. [BlenderArena: A Professional-Pipeline Benchmark for 3D Agents](https://arxiv.org/abs/2612.19785)

**<font color=#1a73e8>作者：</font>** Mingjing Yi, Yu Zhu, Baolin Liu 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Existing 3D agent benchmarks largely measure isolated operations or visual similarity rather than production readiness, even though visually plausible deliverables often violate topology, UV, material, rigging, deformation, or exchange constraints required downstream. We introduce BlenderArena, a professional-pipeline benchmark evaluating 3D agents on end-to-end production handoffs within individual technical-art (TA) stages inside Blender. Spanning 7 Domains, 20 Tracks, and 202 Tasks across objects, scenes, and articulated characters, BlenderArena uses an Expert-in-the-Loop co-design protocol where TAs define scopes and seed tasks, AI assistants expand drafts, and expert review with reproducible package replay screens 416 candidates down to 202 tasks. Each task is graded solely on its final deliverable by a task-specific evaluator that stays open to diverse workflows while verifying structural, semantic, visual, and usability contracts.
Evaluating seven frontier models across all 202 Tasks (1,414 runs, 77,872 tool calls) reveals sharp stage-level specialization rather than a uniform 3D ranking. Models excel on explicit modeling, shape editing, and standardization, yet hit steep ceilings on multi-constraint handoffs requiring implicit correspondence -- especially rigid-part assembly and cross-skeleton retargeting. Trajectory, failure, and ablation analyses expose two dominant stopping errors (analysis without commitment vs. commitment without verification), show task-dependent co-variation of feedback, wall time, delivery, and score, and find that intermediate visual observations on 154 non-reference-mandatory Tasks yield small positive point estimates (+2.65 without MCP, +0.36 with MCP; both 95% CIs spanning zero; largest gain in LookDev at +10.76) alongside a coupled Blender MCP intervention.

---


### 117. [Soft Order-Preserving Imitation Learning from Observations](https://arxiv.org/abs/2612.19790)

**<font color=#1a73e8>作者：</font>** Chenyu Wang, Tingting Long, Sheng Yue  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In this paper, we study how to appropriately preserve expert temporal information in Imitation Learning from Observa?tion (IfO). Existing methods either overlook temporal struc?ture or impose brittle constraints based on absolute timestep synchronization or monotonic progress, potentially excluding valid correspondences under variations in execution speed or recurring motion phases. We propose ROPI, a soft order?preserving IfO method built on a regularized optimal transport framework. ROPI augments the original Wasserstein-based formulation with an inverse-difference moment to encourage relative-order-consistent matches and a structured KL regular?izer to preserve plausible asynchronous alternatives. Together, they promote relative-order preservation in complementary ways without enforcing rigid alignment. Experiments on 20 continuous-control tasks demonstrate that ROPI consistently outperforms existing methods in final performance while achieving a substantially faster convergence speed. The project page is available at this https URL.

---


### 118. [Understanding Cross-Modal Interaction in Multimodal Deep Learning: A Study in PET/CT Segmentation](https://arxiv.org/abs/2612.19794)

**<font color=#1a73e8>作者：</font>** Mohamed Mahmoud, Ahmed Osman, Mohamed Abdelgawad 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multimodal models can improve by combining modalities, but this does not necessarily mean they learn cross-modal interactions: gains may instead come from adding independent, modality-specific evidence. Although this distinction has been studied in vision-language tasks, it remains underexplored in medical imaging, where multimodal fusion is widely used for dense prediction. We adapt Empirical Multimodally-Additive function Projection (EMAP) to lesion segmentation by projecting per-pixel logits onto the closest additive approximation; the performance lost after projection measures a model's reliance on cross-modal interaction. We study positron emission tomography (PET) and computed tomography (CT), which provide metabolic and anatomical information, respectively, using two public whole-body cohorts: prostate-specific membrane antigen (PSMA) scans from patients with prostate cancer and fluorodeoxyglucose (FDG) scans from patients with diverse malignancies. We evaluate U-Net and Vision Transformer (ViT) models with late, intermediate, and early fusion, as well as Mirror U-Net. Early-fusion U-Nets improve Dice over PET alone by 11.4 percentage points on PSMA and 24.0 on FDG. However, about two-thirds of the PSMA gain, compared with one-fifth of the FDG gain, is lost under the additive projection. Mirror U-Net behaves like a PET-only model at inference, while ViTs gain at most 2.2 points from CT and their additive approximations can perform below the PET-only baseline. These findings show that greater fusion complexity does not necessarily yield greater reliance on cross-modal interaction. We recommend evaluating multimodal models against their additive approximations alongside standard accuracy metrics.

---


### 119. [SIGMA: Self-supervised Isotropic-Gaussian-regularized Mamba Architecture for Spectral-Spatial Hyperspectral Image Classification with Adaptive Gated Fusion](https://arxiv.org/abs/2612.19797)

**<font color=#1a73e8>作者：</font>** Parthiv Sen, Sadia Hussain, Biplab Banerjee  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Hyperspectral image classification (HSIC) is limited by the scarcity and cost of pixel-level labels, despite the high dimensionality and spectral redundancy of the data. Yet recent CNN-based, transformer-based, and Mamba-based advances remain predominantly supervised. We introduce SIGMA, a self-supervised dual-branch spectral-spatial Mamba encoder that decouples spatial and spectral tokenization and hierarchically fuses both streams using learnable gates within each encoder block and at final fusion. SIGMA is pretrained end-to-end using LeJEPA, with SIGReg regularizing embeddings toward a standard isotropic Gaussian through random-projection characteristic-function matching. This avoids reliance on teacher networks, stop-gradient asymmetries, or negative-pair mining for collapse prevention and uses a single interpretable trade-off coefficient, $\lambda$. An online MLP probe, trained on stop-gradient embeddings, monitors classification quality during pretraining without updating the encoder. Under an identical stratified 30\%/70\% train-test protocol, we compare SIGMA with five supervised baselines: SVM, HybridSN, FactoFormer, S$^2$Mamba, and STNet, spanning classical, CNN, transformer, and Mamba approaches. SIGMA achieves the highest overall accuracy on Indian Pines (98.26\%, versus 97.95\% for the strongest supervised baseline) and remains within 1.2 percentage points of the best baseline on Salinas and Pavia University, where all methods exceed 95\% OA. We also ablate the number of joint Mamba blocks and the SIGReg-invariance trade-off $\lambda$ on Indian Pines. These results demonstrate the competitiveness of self-supervised, SIGReg-regularized pretraining for HSIC, particularly where labeled training data are limited.

---


### 120. [FullDexArt: Full-Body Dexterous Manipulation of Articulated Objects](https://arxiv.org/abs/2612.19799)

**<font color=#1a73e8>作者：</font>** Denys Iliash, Weikun Peng, Qirui Wu 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Synthesizing human-object interactions with articulated objects is a challenging task due to the need to coordinate whole-body motion with dexterous manipulation of moving object parts. We present FullDexArt, a pipeline for full-body dexterous manipulation of articulated objects in furnished scenes. Our approach combines an analytical grasp search, guided by an articulation-aware affordance field and a learned wrist comfort model, with learned body pose and motion priors and a deformable hand model simulation for realistic forces and contacts during manipulation. On ParaHome, our pipeline almost triples simulation replay success, achieving 87% compared to 30% with the best baseline. Using our pipeline, we generate a synthetic dataset FullDexArt-Synth with 6.8 hours of interactions spanning 2566 objects across 36 categories and show that it is useful as training data on downstream tasks. Finally, we demonstrate that our grasp synthesis can be adapted to real-world robot grasp planning

---


### 121. [OptEvent:Quantifying Privacy and Assessing Privacy Leakage in Real-World Events](https://arxiv.org/abs/2612.19803)

**<font color=#1a73e8>作者：</font>** Fusheng Wu  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Privacy leakage during events is a major challenge in information security. To address this issue, this paper proposed a tree-based model to quantify the privacy of an event and assess its privacy leakage. The model decomposed an event into nodes that represent subevents, nested subevents, and leaf-level events, thereby constructing an event privacy tree. It then introduced a weighted privacy tree to dynamically quantify the privacy amount and privacy leakage of the event. An optimal tree representing the composition of the event was identified on the basis of these quantities. The resulting optimal tree structure was used to recommend modifications to the original composition of the event so that data sharing and privacy leakage were balanced. Publicly available data on two real-world events in China, namely bank cash withdrawal and outpatient visits, were collected through search engines such as Google, Bing, and Yahoo and were analyzed with the proposed model. The results showed that the privacy amount of the bank cash withdrawal event was 62.8618, with a minimum privacy leakage of 0.7537, whereas the corresponding values for the outpatient visit event were 459.7048 and 9.9715, respectively. These results demonstrated the feasibility and effectiveness of the proposed model in quantifying the privacy amount of an event and assessing its privacy leakage.

---


### 122. [What Closes the Gap from PraNet to Polyp-PVT? A Controlled Study of Coarse-to-Fine Polyp Segmentation](https://arxiv.org/abs/2612.19805)

**<font color=#1a73e8>作者：</font>** Tung-Duong Le-Duc, Thanh-Nhan Nguyen, Duy-Vu Hoang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Polyp-PVT outperforms PraNet by a wide margin on unseen colonoscopy datasets, but it changes the encoder, the decoder and the training recipe at once, so it is unclear what actually closes the gap. We answer this question by retraining both models on one split, scoring them with one evaluator, and changing one factor at a time. The answer is mostly the encoder. Swapping Res2Net for PVTv2-B2 raises mean Dice by 6.38 points, and once the encoder is shared, the original PraNet decoder performs as well as the more elaborate Polyp-PVT decoder. Most of the remaining gain comes from how the model is trained rather than from its architecture: multi-scale training helps because it shows the model several scales, not because it takes more optimizer steps, and reverse attention, which barely changes the prediction at test time, matters during training, since a model trained without it has a weaker coarse output. We then ask whether a better coarse head can still help. Our model, SCOPE, replaces the linear head of PraNet with a lightweight residual semantic head; it is as accurate overall (87.11%) and gives a stronger coarse output on the smallest polyps. Such small differences also expose a measurement problem: run-to-run variation and the choice of evaluator shift scores as much as most architectural changes, so sub-point gains from single runs should be read with caution. Project page: this https URL.

---


### 123. [LesionParse: Learning 3D Lesion Segmentation from Masks and Routine Radiology Reports through Visual Understanding](https://arxiv.org/abs/2612.19815)

**<font color=#1a73e8>作者：</font>** Maximilian Rokuss, Jeya Maria Jose Valanarasu, Naoto Usuyama 等 21 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Delineating lesions in 3D CT underpins cancer staging and treatment monitoring, but models generally learn this task from annotated voxel masks, which are costly and teach models where lesions are without necessarily teaching them what they represent. In contrast, routine radiology reports provide rich, largely untapped clinical supervision, describing the location, appearance, and characteristics of lesions, as well as clinically relevant negative findings. Yet only a small fraction of CT exams have segmentation masks, while most have reports. We present LesionParse, a framework that learns 3D lesion segmentation jointly from both sources through visual understanding. We formulate segmentation and report understanding as question answering, so that the model learns what to look for alongside where to segment. To connect these tasks, we introduce query-conditioned spatial gates that focus shared 3D features on relevant regions, so that report answers train the same features from which masks are decoded. Trained on 21.7K annotated volumes and 315K real-world CT-report pairs from 70K cancer patients, LesionParse sets a new state of the art on seven held-out CT cohorts, surpassing the previous best model by 9.8 mean Dice and 8.8 lesion-wise detection F1. It nearly doubles the strongest prior model when asked separately for primary tumors, lymph nodes, and metastases in the same scan, and leads at every rarely annotated anatomical site. Compared with training on masks alone, adding reports raises Dice on unseen cohorts by up to 3.8 points, and the model's answers agree with held-out reports at 67.1 RadFact F1. Code and model are available at this https URL.

---


### 124. [CoastCast: An AI Surrogate for Coastal Storm Surge and Water Level Prediction](https://arxiv.org/abs/2612.19817)

**<font color=#1a73e8>作者：</font>** Saiful Islam, Zelin Xu, Maitane Olabarrieta 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Storm surge and resulting rise in water level are primary contributors to coastal flooding during hurricanes and other extreme weather events, making accurate multi-day forecasting of both critical for flood warning and emergency management. While coastal numerical models provide physically rigorous predictions, their high computational cost limits real-time forecasting and large-scale scenario analysis. Recent deep learning surrogates offer improved time efficiency but remain constrained by limited training data (storm events are rare) and short forecast horizons. To address these limitations, we present CoastCast, a deep learning surrogate trained on eight NVIDIA B200 GPUs over 40 years of NOAA Coastal Ocean Reanalysis (CORA) data in the northeastern U.S. and Atlantic Ocean. Given the initial ocean state and future atmospheric and astronomical forcings together with coastal boundary conditions, CoastCast forecasts hourly water levels over multi-day horizons. Built upon a spatiotemporal window-attention architecture, the model captures both local coastal variability and long-range dependencies across space and time. Extensive experimental evaluations in a 2-year test period show that CoastCast achieves overall RMSEs of 0.008m for storm surge and 0.019m for water level in hindcast mode. It produces a full 132-hour forecast in 4.5 seconds on a single NVIDIA B200 GPU. We also conduct case studies on eight events, evaluating performance at key NOAA gauge locations in coastal areas vulnerable to storm surge.

---


### 125. [Research Through Imagination](https://arxiv.org/abs/2612.19821)

**<font color=#1a73e8>作者：</font>** Michael Heron, Miriam Sturdee  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Generative artificial intelligence excels at producing statistically conservative, 'good enough' outputs at scale. We argue this poses an existential threat to consensus-driven, convergent intellectual domains, swamping the broader knowledge commons in a slurry of generative banality. In contrast, divergent creative and scholarly practices rely on human interiority, intentionality, and discernment to explore the liminal and the unoptimizable.
To hold space for the primacy of human agency as it finds purchase amongst an increasing focus on automated research, this paper introduces Research through Imagination (RtI) as a distinct methodological paradigm. We see this as departing from positivist models of research through information, as well as from traditional artistic and design research positions. We argue for the researcher's own self-actualisation and sharpened epistemic discernment as the primary deliverable of inquiry. We believe RtI thrives in those areas focused on treating produced artefacts merely as trace evidence of inaccessible futures.
Operating across reflexive, situated, and intrinsically motivated registers, RtI is evaluated by whether its object of inquiry remains unobservable, its judgements inspectable, and its imaginative framings transferable to others.
Ultimately, we argue that RtI provides a rigorous framework for academic and creative resistance, ensuring that human curiosity continues to be the primary determinant when it comes to which possibilities are most worth realising.

---


### 126. [FlowPPO: Proximal Policy Optimization for Deterministic Flow Models](https://arxiv.org/abs/2612.19828)

**<font color=#1a73e8>作者：</font>** Wei Chow, Xiongwei Zhu, Lingdong Kong 等 16 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Reinforcement learning for diffusion and flow models adapts pretrained generators to human preferences while preserving fast deterministic ODE sampling. Across reinforcement learning domains, Proximal Policy Optimization works reliably because clipped probability ratios reuse rollouts across stable updates without trajectory backpropagation. However, likelihood ratio policy gradients require stochastic transition densities, whereas deterministic ODE trajectories lack transition probabilities and observe rewards only at the final image. Existing methods bypass this by injecting rollout noise, backpropagating gradients across denoising steps, or fitting local targets, causing a mismatch between training and inference, heavy memory cost, or unverified trajectory shifts. To resolve these bottlenecks, we propose FlowPPO, a deterministic alignment framework wrapping each clean latent prediction in a calibrated Gaussian surrogate for noiseless probability ratios. Along the terminal reward gradient, FlowPPO evaluates symmetric forward continuations to verify downstream gains without generator backpropagation. During optimization, coordinatewise dual clipping bounds outlier latent updates, while online microgroup synchronization refreshes early denoising states across shared parameters. Across 15 single reward and joint alignment tasks, FlowPPO consistently outperforms baselines, improving PickScore by up to 7.6%, lifting held out HPSv3 by up to 10.2% over DiffusionOPSD v2, and exceeding three human wins per loss on PickScore specialists. Wall clock comparisons under official configurations further show FlowPPO reaches baseline alignment threefold faster on SD3.5-M and cuts training compute by 68% versus full batch regeneration. Overall, FlowPPO offers a practical framework for optimizing deterministic flows without a critic.

---


### 127. [DermCBPF-Net: Multiscale Cross-Backbone Feature Fusion for Skin Lesion Classification](https://arxiv.org/abs/2612.19845)

**<font color=#1a73e8>作者：</font>** Rabin Dulal  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Accurate multiclass skin lesion classification remains challenging due to overlapping visual characteristics among conditions. Although convolutional neural networks (CNNs), Vision Transformers (ViTs), and Mamba-based architectures offer complementary representations, effectively integrating their features across spatial resolutions remains difficult. This study benchmarks 24 CNN, Transformer, and Mamba architectures on a balanced dataset of 39 skin lesion classes. Based on validation performance, ConvNeXtV2-L and ViT-L/16 are selected as dual backbones. We propose DermCBPF-Net, featuring a Cross-Backbone Pyramid Fusion (CBPF) module that aligns hierarchical convolutional features with spatially reconstructed Transformer tokens at three resolutions. Through lateral fusion, channel projection, and top-down semantic refinement, CBPF integrates complementary multi-scale representations. Across five independent runs, DermCBPF-Net achieves 95.82% mean test accuracy, outperforming the strongest of twelve independently implemented comparison methods by 3.54 percentage points. It also improves accuracy by 2.87-5.14 percentage points over alternative feature-fusion strategies and 3.95 percentage points over prediction-level ensembling. Component ablations, cross-architecture pairings, and loss-function comparisons further evaluate the framework. A reduced-scale configuration achieves 92.58% accuracy with 97.891 million parameters and 18.41 GFLOPs, approximately 19% of the full model's parameter count and computational cost. These findings demonstrate the effectiveness of cross-backbone multi-scale feature integration for multiclass skin lesion classification.

---


### 128. [SHINE: Uncertainty-Aware Specular Reflection Removal in Endoscopic Imaging with Cascaded State-Space Models](https://arxiv.org/abs/2612.19850)

**<font color=#1a73e8>作者：</font>** Tanishq Rachamalla, Aryan Das, Koushik Biswas 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Specular highlights are pervasive artifacts in medical imaging modalities, in which direct illumination of moist tissue surfaces produces saturated reflections that obscure anatomical detail and degrade downstream analysis. Existing methods produce overconfident point estimates without quantifying uncertainty, a critical limitation at ambiguous highlight boundaries where segmentation errors propagate into removal pipelines. We propose SHINE, a cascaded dual-pathway framework that unifies state-space models, multi-granularity spatial attention, and evidential uncertainty quantification for highlight detection and uncertainty-conditioned removal. We introduce Multi-Granularity State Space Attention (MGSSA), employing State Space Models (SSMs) at complementary channel granularities to capture long-range spatial features. Furthermore, we propose Dynamic Evidential State-Space Reasoning with Boundary-Aware Evidential Refinement (DESSR-BAER) to embed Dirichlet-based evidential reasoning within spatial state-space dynamics and boundary-guided refinement, producing pixel-wise evidential uncertainty maps. These uncertainty estimates internally gate ambiguous features and externally condition adaptive inpainting proportional to detection confidence. Experiments on three endoscopic benchmarks show competitive detection with the lowest HD95 on all three, consistent tissue restoration, and benchmarking of uncertainty against softmax confidence, predictive entropy, and a plain evidential baseline rather than asserting it as calibrated.

---


### 129. [Which Images to Add? Evaluating Image Domains for Ecological Web-Based Models](https://arxiv.org/abs/2612.19860)

**<font color=#1a73e8>作者：</font>** Jorrit van Gils, Aishwarya Venkataramanan, Christian Ickler 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Automated moth classification often depends on pretrained web-based models, while the value of using other image types remains unclear. We test whether curated images from underrepresented sources improve classification beyond a BioCLIP2 model fine-tuned on moth-specific GBIF data. We collect 58.7K images from eleven datasets across four domains (Museum, Camera Trap, Photographer, and Web) and compare each domain individually and mixed against size-matched GBIF controls. On held-out image sources, curated images improve shared-species accuracy by up to 5 percentage points over additional GBIF images, with the biggest gains for species with fewer than three GBIF training images. Museum and Web give the highest overall gains, while Camera Trap adds little, partly because GBIF already covers most of its species well, leaving less room for accuracy improvements. Combining three domains improves accuracy on unseen domains and increases species coverage, though it does not improve on the best single domain. For similar reasons, gains on the EU-Moths camera-trap benchmark, which is held out from training, remain within one percentage point. Overall, the value of extra ecological images depends more on images per species and the quality they add than on their domain labels. Curated data helps most when it fills gaps in existing training data.

---


### 130. [Distributional Sobolev Training for Singular Fields](https://arxiv.org/abs/2612.19870)

**<font color=#1a73e8>作者：</font>** Chen Zeng, Qiao Wang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In neural networks for solving partial differential equations (PDEs), differential operators are commonly evaluated using automatic differentiation or accelerated differentiation schemes. However, pointwise derivative supervision relies on classical derivatives of the reference fields, limiting its ability to represent discontinuities, derivative jumps, and other singular structures. To address this challenge, we propose Distributional Sobolev Training, a training framework that incorporates distributional derivatives into neural network optimization. Specifically, the derivatives of neural network predictions are evaluated in the weak sense by integrating the predicted fields against corresponding derivatives of compactly supported test functions, enabling direct derivative supervision through distributional formulations. This formulation naturally accommodates singular physical fields without requiring prior knowledge of singularity locations. Furthermore, distributional derivatives of any finite order can be expressed through the same integral-based formulation, allowing neural networks to incorporate high-order derivative information without repeatedly differentiating their predictions. Extensive experiments on PDE problems involving singular physical fields demonstrate that Distributional Sobolev Training achieves superior predictive performance over conventional pointwise differentiation approaches. Moreover, it achieves shorter training times than forward-propagation-based differential operator methods.

---


### 131. [Efficient Helper-Assisted Three-Party Sorting for 2-out-of-2 Additive Sharing](https://arxiv.org/abs/2612.19891)

**<font color=#1a73e8>作者：</font>** Şeyma Selcan Mağara, Ali Burak Ünal, Mete Akgün  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Sorting is a common operation in privacy-preserving data analysis, but existing protocols can be costly for large arrays of 64-bit values, as used in machine learning and analytics. We present an efficient honest-majority three-party sorting protocol with asymmetric roles. Two proxies hold the data as 2-out-of-2 additive shares, while an online helper assists with conversions and permutation operations. The protocol is semi-honest secure and works natively over 64-bit rings, so it fits PPML frameworks that already use additive sharing. Our protocol follows the radix-sort and permutation-composition approach used in prior MPC sorting work, but realizes it in the 2-out-of-2 additive sharing setting with a helper. The main challenge is to hide both the data and the sorting permutation from the helper while keeping the permutation in a compact shared form. We also provide an optional verification layer that checks the correctness of the sorted output. A check of the final output alone is not enough, since a deviating helper could add errors during the sort and learn information about the sorting permutation from them. To prevent this, the proxies check the random bits used in the Boolean-to-arithmetic conversion, shuffle the inputs of the multiplexer and use fresh masks when they compose permutations. We then check the output once in replicated sharing, using existing protocols that are secure against one malicious party. If a party deviates, except with a small probability, the honest parties either get a correct sort or abort, and the deviating party, a proxy or the helper, learns at most one bit per run, namely the result of the final check. Our implementation sorts ten million 64-bit elements, and for 32-bit inputs it needs up to 39% less time than the closest prior work. We evaluate the protocol in three applications: heavy hitters, AUC computation with ties, and kNN inference.

---


### 132. [NeuroState: Robust Attribution of Neural Context Transitions under Delayed and Unreliable EEG-fMRI Observations](https://arxiv.org/abs/2612.19896)

**<font color=#1a73e8>作者：</font>** Md Shihabul Islam Shovo, Nishi Kanta Paul  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> An apparent transition in simultaneous EEG-fMRI need not reflect a change in neural dynamics: altered hemodynamic timing, transient artifacts and acquisition errors can produce similar signatures. We present NeuroState, which couples a switching latent dynamical model with physiologically constrained EEG and BOLD observation models and compares five local hypotheses at each candidate event: no change, neural regime switch, hemodynamic timing change, transient artifact and mixed change. Hypotheses are scored on a post-event attribution window over a prespecified set of plausible observation models; a robust rule returns a unique explanation, a plausible set or a rejection, and its weights forecast a later, disjoint window. In known-cause simulations, NeuroState reduced unique verdicts on observationally near-equivalent events from 38.6% to 17.2% relative to integrated Bayesian model selection and lowered selective risk at 80% coverage from 0.139 to 0.104, at a cost of 4.3 points in neural-switch recall. Its forecasting advantage over integrated Bayes and stacking grew with observation-model misspecification inside the nuisance set, declined outside it, and had a bounded cost under correct specification. On 24 held-out participants of a public EEG-fMRI dataset, it reduced future BOLD negative log predictive density relative to stacking by $8.2\times10^{-3}$ nats per region-volume (95% CI 2.6 to $13.9\times10^{-3}$), with no reliable EEG gain. Acquisition-clock offsets remained partly confused with hemodynamic latency changes. The code is publicly available at this https URL

---


### 133. [How Much Diversity Is Enough? Behavioral Saturation in Reinforcement Learning for Driving Tasks](https://arxiv.org/abs/2612.19899)

**<font color=#1a73e8>作者：</font>** Yanki Evliyaoglu, Yildiray Yildiz  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Unsupervised skill discovery learns diverse behaviors without task rewards, but increasing the number of skills need not yield proportionate gains in behavioral diversity or task performance. We propose a post-training method for assessing behavioral redundancy and examining how behavioral diversity changes with skill-library size. Each rollout is summarized by a vector of driving descriptors, and differences between skills are measured using maximum mean discrepancy (MMD) between the distributions of these vectors. We group skills into behavioral families using average-linkage hierarchical clustering and a similarity threshold calculated from repeated comparisons between subsets of each skill's rollouts. The number of families is therefore an output of the analysis rather than a predefined input. Across 80 independently trained DIAYN libraries in a simulated highway-merging scenario, the mean family count increases from 12.98 to 13.48 as library size increases from 24 to 32 skills, indicating diminishing growth in measured behavioral diversity. This pattern, termed behavioral saturation, persists when we vary the clustering threshold or use common normalization parameters and MMD kernel bandwidth across libraries. Descriptor choice affects the family counts and apparent onset of saturation. Retaining one representative skill from each family yields smaller libraries with high average task completion rates under hierarchical reinforcement learning, without modifying the retained skills. Separately, independently trained four-skill libraries achieve a mean task completion rate of 96.4%, showing that a small skill library can suffice for the evaluated merging task.

---


### 134. [RAGC: Resolution-Adaptive Global Convolution via Coordinate-Generated Kernels](https://arxiv.org/abs/2612.19907)

**<font color=#1a73e8>作者：</font>** Wan Song, Yanbin Hao, Wei Zhou 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Large 2D and cascaded axial kernels retain sliding execution: cost grows with length and support remains fixed; specialized acceleration has a narrow regime. We introduce Resolution-Adaptive Global Convolution (RAGC), separating representation from execution. Along each axis of length $N$, an MLP generates $2N-1$ full-support taps from normalized offsets; a static table adds local detail. The input-independent block-Toeplitz weights admit exact per-resolution caching and execute as two residual batched matrix multiplications. Each axial pass exactly implements a full-length grouped 1D convolution; the width pass followed by the height pass yields separable full-grid coverage. Existing 1D kernels convert losslessly and run at cost independent of their original length. Trained at $224^2$, RAGC retains $81.8\%$ ImageNet-1K top-1 at $560^2$ versus $72.4\%$ for its fixed-kernel host. RAGC-T attains $49.3$ single-scale ADE20K mIoU ($+0.7$ over UniRepLKNet-T). In A800 operator tests at a $56^2$ feature map and $B=128$, RAGC with cached matrices delivers $4.50\times$/$13.40\times$ the throughput of native depthwise $13\times13$ in FP32/FP16. The advantage extends to cascaded 1D convolution and grows with kernel length in FP32/TF32/FP16/BF16. At $224^2$ and $B=1$, RAGC reaches $17.1\times$ in FP16. Tests on a consumer GPU and a CPU reproduce the trend. Across scales, RAGC classifiers train $1.27$--$1.80\times$ faster on ImageNet-1K than the native and implicit-GEMM baselines.

---


### 135. [LatentCycle: Multi-Step Correspondence Guidance for Coherent Video Generation](https://arxiv.org/abs/2612.19919)

**<font color=#1a73e8>作者：</font>** Silpa Vadakkeeveetil Sreelatha, Shravan Nayak, Serge Belongie 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Text-to-video diffusion models achieve impressive visual quality, yet often struggle to maintain coherent motion over time. Recent training-free methods improve temporal quality using motion statistics or temporal attention. In contrast, we explore whether long-range correspondences within the model's own latent representation can provide a direct signal of temporal coherence. We show that predicted-clean latents support meaningful patch correspondences without an external tracker, and that inconsistency over longer temporal cycles becomes increasingly associated with motion smoothness. Building on this observation, we introduce Temporal Cycle Guidance (TCG), a training-free inference-time method that tracks soft latent correspondences through long and skip cycles and minimizes coordinate round-trip error. To mitigate the resulting low-motion shortcut, we introduce partial temporal centering, which attenuates the time-shared component of the guidance update. Experiments on VBench across Wan2.1-T2V-1.3B and CogVideoX-5B demonstrate consistent improvements in temporal coherence and overall video quality, without training, model modification, or an external motion model.

---


### 136. [Relative Pose and Shift from a Single Affine Correspondence and Monodepth](https://arxiv.org/abs/2612.19920)

**<font color=#1a73e8>作者：</font>** Petr Hruby, Daniel Barath  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Estimating the relative pose of two cameras is a fundamental problem in computer vision. It is usually solved inside RANSAC, whose iteration count grows exponentially with the sample size, making smaller samples valuable. The calibrated problem requires five point correspondences, but fewer suffice once a correspondence carries more than the position of a single point, as with affine correspondences or monocular depth. Combining both sources reduces the sample to a single correspondence. We revisit this idea for modern monocular estimators, whose depth is estimated as the $z$ coordinate of the scene point and is often defined only up to a per-image scale and shift. We recover both together with the pose. Our solver is closed-form and runs in $415$\,ns on average. On synthetic and real data, it matches or outperforms the state of the art while running three to twenty times faster. The code is at this http URL.

---


### 137. [Listening to the Motion: Audio-Conditioned Kinematic Verification for Robust Audio-Visual Segmentation](https://arxiv.org/abs/2612.19935)

**<font color=#1a73e8>作者：</font>** Haojie Hu, Senda Chen, Ying Shen 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Audio-visual segmentation (AVS) requires precise pixel-level localization of sounding objects. The emerging vision-centric paradigm improves boundary delineation but remains dependent on static visual saliency, causing salient yet silent objects to be segmented without dynamic verification. Direct optical-flow integration can instead introduce background and camera dynamics. To address both failures, we introduce Kinematic Evidence Verification for Audio-Visual Segmentation (KEVA), which verifies visual motion against audio before initializing object queries. At its core lies Spectral-Kinematic Alignment (SKA), a cross-modal filter that uses pooled audio features to probe the optical-flow field. Audio-motion affinity highlights dynamics compatible with the sounding event while suppressing static distractors and unrelated motion. Object queries are then initialized from verified regions, while a zero-initialized residual branch preserves visual appearance under weak motion and a lightweight boundary head sharpens segmentation contours. Across AVSBench, consistent improvements over a matched Vision-Centric Transformer (VCT) reference are obtained, including a 5.90-point Jaccard gain on the multi-source subset. Matched ablations, correspondence interventions, and hard-case evaluations confirm that audio-conditioned verification excels under deceptive saliency.

---


### 138. [Graph Descriptors and Scaling Laws for Electrospun Nanofibrous Membranes](https://arxiv.org/abs/2612.19937)

**<font color=#1a73e8>作者：</font>** Dickson Owuor, Isaac Beas, Basadi Ncube 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Electrospun membranes composed of nanoscale fibers exhibit a large surface area, tunable porosity, and high mechanical strength, making them attractive for a diverse range of applications. The structural pattern of electrospun membranes is essential for their properties, but it is seemingly impossible to quantify and predict. This study demonstrates a validated methodology for quantitatively differentiating the structural organization of electrospun membranes via GT scaling laws. We investigated four membrane types: polyacrylonitrile (PAN), PAN/coal graphene oxide (CGO), carbonized PAN, and carbonized PAN/CGO. We applied graph theory (GT) to analyze the two-dimensional organization of nanofibers visualized by scanning electron microscopy (SEM). GT structural descriptors/parameters were extracted from SEM images using the StructuralGT 2.0 software package. The structural patterns of all four membranes can be distinguished via scaling laws, i.e., the dependences of GT parameters on progressively increasing SEM image areas. Similar conclusions also emerge from the Topological Data Analysis of membrane structural characteristics via persistent homology. By fitting the scaling behavior to multiple statistical models, we established that the stretched power-law for centrality measures is foundational to the structural patterns of electrospun membranes. This work establishes a precedent for the quantitative description of membranes with correlated disorder that can be applied to other network-like materials.

---


### 139. [Efficient Fault Detection for Freight Train Images via Training-free Neural Architecture Search](https://arxiv.org/abs/2612.19938)

**<font color=#1a73e8>作者：</font>** Mingying Li, Pengkun Zou, Jinyu Liu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Freight train safety relies on visual fault detection systems that need real-time performance under resource constraints. Deep neural networks have shown promising results in freight-train fault detection, but manually designing effective architectures often requires substantial expert effort. Neural architecture search (NAS) automates architecture design within a predefined search space. Training-free NAS evaluates candidate architectures using proxy indicators without repeatedly training each candidate. However, the ability of individual zero-cost proxies to reflect downstream detection performance may vary across architectures and tasks. In this paper, we propose a training-free framework that discovers specialized detection backbones for railway inspections. Specifically, we integrate three training-free indicators to assess trainability, expressivity, and computational complexity. To combine proxy evaluations with different numerical scales and preferences, we employ nonlinear rank-based aggregation to guide candidate selection under architectural resource constraints. Moreover, we design a domain-informed block-wise search space to explore backbone configurations for railway components at different scales. Experiments on freight-train fault detection datasets show that TEC-NAS achieves competitive detection accuracy with compact backbones compared with representative hand-crafted and NAS-based methods, obtaining 58.8% and 60.4% mAP on the Bottom View and Side View datasets, respectively. To facilitate reproducibility, the source code, freight-train datasets, and trained model weights are publicly available at this https URL

---


### 140. [A Hyper-Metaheuristic for Vehicle Routing Problem with Drones](https://arxiv.org/abs/2612.19939)

**<font color=#1a73e8>作者：</font>** Shuo He, Jose Escribano, Panagiotis Angeloudis  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Vehicle Routing Problems with Drones (VRP-D) optimize routing plans for both trucks and drones in a synchronized manner, creating a strongly coupled decision space that is difficult to perform more efficient searches at practical scales within strict time budgets for heuristic and metaheuristic algorithms. This paper proposes a hyper-metaheuristic that augments Adaptive Large Neighborhood Search (ALNS) with deep reinforcement learning (DRL) to adaptively control the search process during optimization. The selection procedure for ALNS hyper-parameters is modeled as a reinforcement learning process. Specifically, the state space covers the information of search progress, solution quality and truck-drone awareness features, the agent composed of Double Branching Dueling Deep Q-Network (DQN) with learnable branch weights is responsible for selecting a multi-discrete action, and the stage-aware exponential reward function shapes cost reduction feedback for better convergence. The computational analysis indicates that RL-enhanced ALNS outperforms vanilla ALNS and other baseline algorithms, with the incorporation of truck-drone awareness information producing the largest cost reduction across different instance scales under a strict time budget. Additionally, a case study and sensitivity analysis based on the London road network further demonstrates algorithmic improvements and sensitivity trends with respect to drone speed and endurance.

---


### 141. [Monitoring Task Information Acquisition from Hindsight Outcomes](https://arxiv.org/abs/2612.19948)

**<font color=#1a73e8>作者：</font>** Dimitris Panagopoulos, Adolfo Perrusquía, Weisi Guo  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Autonomous agents gather observations to establish unknown task answers, yet behavioural signals such as repetition and novelty are unreliable indicators of whether those observations remain informative. Measuring task information directly typically requires an observation likelihood model, which may be unavailable. We propose the resolver, an external monitor that learns to measure information acquisition from completed episodes whose answers become known in hindsight. A sequential predictor estimates the answer distribution from observation histories, and the monitor accumulates the Kullback-Leibler divergence between successive predictions to detect periods of low information acquisition while the answer remains open. We evaluate the resolver in controlled search tasks and on recorded navigation trajectories. With exact beliefs, we demonstrate that signed statistics of net belief change cancel under conflicting evidence and raise false stall alarms, whereas accumulated Kullback-Leibler divergence does not. With learned beliefs, our measure tracks exact expected information gain and, while the answer remains open, ranks stalled periods above productive ones more accurately than the evaluated behavioural and rule-based monitors. Finally, alarm thresholds calibrated without stall annotations remain conservative and miss some stalls, making reliable calibration the primary remaining limitation.

---


### 142. [ToTo: Token Topology Evolution for Unified Multimodal Personalization](https://arxiv.org/abs/2612.19949)

**<font color=#1a73e8>作者：</font>** Lidong Xie, Fumin Cai, Junjun Pan 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Unified multimodal models provide a promising foundation for personalized understanding (U) and generation (G) through learnable concept tokens. However, their distinct optimization objectives may cause cross-task interference. Existing methods adopt predefined token-sharing designs to alleviate such conflicts, but their effectiveness may diminish as training progresses. We reveal that U-G conflicts vary across token pairs and evolve throughout training, such that representations benefiting from sharing at one stage may require separation at another. To address this challenge, we propose ToTo, a lightweight framework that dynamically adjusts the sharing topology of personalized token atoms to accommodate evolving U-G interactions. Its core mechanism, Adaptive Token Topology Evolution, combines Negative-Transfer-Guided Splitting to identify and separate conflicting representations with Compatibility-Guided Merging to restore beneficial sharing. We further introduce Selective Topology Rollback, which verifies provisional topology transitions and selectively reverts unfavorable changes. Extensive experiments across diverse personalized concepts and benchmarks demonstrate that ToTo achieves a better understanding--generation balance than fixed token-sharing strategies while maintaining lightweight personalization.

---


### 143. [Autonomous Self-Optimization of a Variable-Loop Transformer](https://arxiv.org/abs/2612.19950)

**<font color=#1a73e8>作者：</font>** Canyon Grey Dell'Omo  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> A variable-loop transformer can run its shared middle layers more or fewer times on the same weights, trading compute for quality at inference. We ask whether such a model can use that dial on itself: spend idle compute at high depth on tasks it writes and checks itself, then fold the checked results back into its own weights, with no teacher model and no human data. We study this on the open 26B-parameter TML-d24-varloop-research model with a small low-rank update (3.3M parameters) to the attention of the looped layers. Three findings. (1) On reasoning drills the model invents and writes generator and checker programs for, practising at 3 passes raises 1-pass accuracy on held-out instances from 240 to 337 of 520 without hurting 3 passes; controls show the gain needs both the deeper teacher and the checker, and it does not carry to drill types that were not practised. (2) On hard programming problems the model sets for itself, with a brute-force reference as the judge and repeated sampling as the teacher, one round of practice raises first-try accuracy at 3 passes on a trusted outside set of 208 LeetCode problems from 41.2% to 45.0% at unchanged inference cost, and on the model's own held-out problems from 25.9% to 36.0%; a second training seed gives the same result on both tests. (3) The gain does not compound. Four designs for a second round (the same problems with more attempts and repair loops, more training on the old data, fresh harder problems with long attempts, and fresh problems keeping only the model's unedited answers) all stay at the level of the first round. On this setup, self-practice behaves as a one-time tune-up rather than a learning loop. We release the code and the model-written tasks.

---


### 144. [VERA-3D: When Should an Agent Revise Its 3D Object Memory?](https://arxiv.org/abs/2612.19952)

**<font color=#1a73e8>作者：</font>** Runxiang Wang, Jingwei Qi, Xiqing Guo  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> When a detector misses an object on a return visit, should an agent remove it from its 3D memory? The same observation can arise when a real object is occluded, when the detector overlooks a visible object, or when the original detection was false. VERA-3D first determines whether the new view can inspect the previously observed surface. If it can, the method compares the projected surface with segmentation features and measures its depth relative to the surrounding scene. These cues determine how much the missed detection lowers the object's existence score. On 50 real ARKitScenes visits at 32 views, a rule calibrated on synthetic HSSD scenes reduces voxel-matched false positives from 2,930 to 1,463 relative to append-only memory, while misses increase from 426 to 429. In a post hoc analysis of 280 noisy simulated HuScale episodes that excludes previously inspected cases, the edge-sensitive variant corrects 16 decisions by a visibility-gated baseline without introducing a new error. Fifteen corrections come from retaining a real target that the baseline would have declined to select. In a separate dual-bottle task, guided verification and vision alone each complete 12 of 16 simulated deliveries. Across 96 decision episodes, they request an extra view in 36.5% and 100% of cases, respectively.

---


### 145. [Trajectory-Consistent Dropout for Uncertainty Decomposition in Hamiltonian Neural Networks](https://arxiv.org/abs/2612.19956)

**<font color=#1a73e8>作者：</font>** Yuki Tachibana, Stephen J. Roberts  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Hamiltonian Neural Networks (HNNs) produce stable long-horizon rollouts by integrating a learned Hamiltonian with a symplectic scheme. Monte Carlo dropout (Fresh-mask MC) conflicts with this per-trajectory interpretation because resampling the dropout mask inside a leapfrog integrator means successive sub-steps follow different subnetworks, so a single MC rollout no longer corresponds to any one sampled Hamiltonian. We propose trajectory-consistent dropout, implemented as Fixed-mask MC, where each stochastic rollout selects one mask from a finite bank and reuses it across the full integration path. This restores a coherent per-rollout Hamiltonian sample and makes uncertainty decomposition operational. Crossing the mask axis with an initial-condition ensemble separates epistemic uncertainty, the model's own, from aleatoric uncertainty, the sensitivity to the initial state. Experiments on classical dynamical systems show three benefits. First, sampled trajectories conserve energy better over long horizons, with 1.9-4.7 times less physical energy drift than fresh-mask rollouts. Second, Fixed-mask MC recovers the initial-condition noise closest to its true scale and has the best likelihood at that scale, whereas fresh-mask baselines fit a larger noise scale that absorbs model error into the aleatoric term. Third, because model error stays on the epistemic axis, epistemic uncertainty responds to distribution shift. Out of distribution on a coupled pendulum, the epistemic share of predictive variance rises by 0.32 for Fixed-mask MC but by only 0.03 for Fresh-mask MC, whose epistemic variance is about 19 times smaller. On a transverse-field Ising model the decomposition carries over to latent quantum dynamics, while predictive gains remain system-dependent. Fixed-mask MC thus gives trajectory-consistent, physically interpretable uncertainty from a single training run.

---


### 146. [Valen-Decision-1.5 Technical Report](https://arxiv.org/abs/2612.19976)

**<font color=#1a73e8>作者：</font>** Valen-Team  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Valen-Decision-1.5 is an open family of five fast, non-deliberative (System One) multimodal decision models (0.8B--27B). Given text, images, or video, the models return probabilities for predicates, choices, and ordinal scores in one forward pass without decoding text. We adapt the block-bidirectional attention used in Base Labs' Mammoth-1 and Elephant-1 to process multiple questions over a shared state. In the same pass, an anchor-free head uses the visual grid to locate each referent without requiring candidate boxes.
Across ten public tracks, mean negative log-likelihood and Brier score fall monotonically with model size. The 27B model leads five 27B-class peers on eight of nine shared tracks, scoring 82.8 on Decision Index Vision and 74.6 on Text. Its mean Brier score is 32--41\% lower across seven tracks.
On BANKING77, a fixed validation threshold lets the 4B model route 76.1\% of held-out tickets with 1.85\% error among accepted cases. On 13 images, the 27B model localizes 27 of 30 referents at an intersection-over-union threshold of 0.75, yet assigns high confidence to all three misses. A paired 0.8B ablation also shows that bidirectional attention can hurt accuracy when dozens of questions share one state. We release all five models and JevalKit under Apache~2.0.

---


### 147. [A Novel Node-based Modulo-K Clustering Tree for Automatic Traffic Incident Classification](https://arxiv.org/abs/2612.19978)

**<font color=#1a73e8>作者：</font>** Carol H.M. Wong, Henry Y.T. Ngan, Nelson H.C. Yung 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Outlier detection (OD) is popular in data science. It is essential and important to detect outliers such as abnormal situations and data errors in traffic data in order to deal with abnormal traffic situation for the development in road network management. In this paper, a novel node-based modulo-k (MK) clustering tree OD method is proposed for a real large-scale traffic database from a 4-arm junction at Hong Kong. Traffic data in the traffic database was proceeded a transformation from a video format to a spatial-temporal (ST) signal format. The ST-signal is projected as two-dimensional (2D) or three-dimensional (3D) datapoints by a principal component analysis (PCA). This proposed MK method is a hybrid method of three classical clustering-based, density-based and distance-based approaches. It contains advantages in three classical approaches and outperforms all of them in OD. It is a binary tree structure that all left nodes contain inliers only and there is a right node only extension, in which the elements in the last right node are regarded as potential outliers. With the elements at the bottommost right node, an identification of a real outlier is based on a valuable outlier score composed by Euclidean distance and local outlier. Since outliers are spatially overlapped with inliers in the dataset, a modified MK method is proposed to remedy the problem. Afterward, an Automatic Incident Classification (AIC) aims to determine three categories of outliers. Herein, the modified MK method is firstly applied to classify inliers and outliers, with a special design of a statistical inlier-and-outlier ratio to classify the two categories of outliers. An overall DSRs in the 2D and 3D extended traffic datasets for OD are 95.30% and 96.80%. In AIC, the classification rates of the modified MK method are 94.29% and 96.25% for 2D and 3D datasets, respectively.

---


### 148. [AuTHENA: Verifiable Identity, Delegation, and Mandates for Autonomous AI Agents](https://arxiv.org/abs/2612.19981)

**<font color=#1a73e8>作者：</font>** Yue Guo, Harish Karthikeyan, Leo de Castro 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> AI agents increasingly act on users' behalf. They access accounts, make purchases, and spawn sub-agents. Yet deployed systems commonly hand agents the user's full credentials. That leaves no way to tell user actions from agent actions, to limit what an agent may do, or to prove that a human approved a consequential action. Current proposals and standards, including Amazon AgentCore and the Personal Agent Protocol (PAP, also known as Poppy) introduced by Sierra AI and Meta, do not fully address these gaps.
We present AuTHENA, a four step framework for trusted agent execution. In addition, AuTHENA is designed so that agents hold no long-lived cryptographic keys. Each agent acts with a short-lived scope token: an OAuth 2.0 token extended to carry a fine-grained, machine-readable verifiable scope, which is the set of actions the user has authorized. The scope token is bound to the user, the agent's operator. In use cases involving sensitive information, zero-knowledge proofs enable relying parties to verify that an action falls within the authorized scope without revealing sensitive intent values or features.
We implemented and tested AuTHENA, an end-to-end authorization system featuring our interpreter that translates natural-language instructions into machine-readable scopes. Users review and confirm the proposed scopes before they are issued as tokens and verified by the receiving endpoint. We formally prove AuTHENA's security properties and implement the system using OAuth 2.0 Rich Authorization Requests, JWT access tokens, and Demonstrating Proof of Possession (DPoP), enabling existing authorization servers and gateways to support AuTHENA tokens.

---


### 149. [AnyGSLoc: Primitive-Decoupled Visual Localization from Prebuilt Gaussian Scenes](https://arxiv.org/abs/2612.19983)

**<font color=#1a73e8>作者：</font>** Qiyuan Shen, Chunxiang Wang, Ming Yang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Visual localization directly from prebuilt Gaussian scenes has practical limitations: query-time rendering adds latency, and landmark positions derived from Gaussian centers or rendered depths can deviate from 3D surface points of image features. We present AnyGSLoc, which converts these scenes into standalone landmark maps for single-stage pose estimation even when original mapping images are unavailable. Instead of inheriting primitive-coupled positions, AnyGSLoc performs primitive-decoupled reconstruction by triangulating verified feature tracks across rendered views. Rendered RGB structure, opacity, and depth filter unreliable detections before matching, while view-balanced fusion reduces viewpoint-sampling bias. Localization-oriented selection combines individual reliability with marginal gains in view coverage and 6-DoF pose information. Storing only 3D coordinates and descriptors enables global 2D-3D matching and PnP-RANSAC without online rendering. Across 24 public and 5 new outdoor scenes, AnyGSLoc achieves state-of-the-art accuracy with lower storage and latency. On Cambridge Landmarks, it reaches 8.54 cm median and 19.74 cm mean translation error using a 25.4 MB map in 74.2 ms, cutting mean error by 86.9%, map size by 75.6%, and runtime by 95.3% over ULF-Loc. Further experiments demonstrate generalization across Gaussian representations and local feature extractors, cross-device localization, and visual odometry drift suppression. Code and benchmark will be released upon acceptance.

---


### 150. [DocRLVR: Self-Supervised Reinforcement Learning with Verifiable Rewards for Long Document Understanding](https://arxiv.org/abs/2612.19987)

**<font color=#1a73e8>作者：</font>** Wenyu Ruan, Hao Yan, Yuyi Zhang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> OCR-free multi-page document question answering requires a model to both route evidence across pages and ground answers to fine-grained visual regions. Existing post-training methods for this setting often rely on question-answer supervision or teacher-distilled reasoning traces, which are costly to obtain and may transfer poorly beyond the training task. We propose DocRLVR, a self-supervised reinforcement learning framework that derives verifiable rewards directly from unlabeled document images. Instead of using VQA labels, DocRLVR constructs structure-induced training episodes from intrinsic document regularities and optimizes the model with deterministic verifiers. Experiments on five vision-language backbones and five multi-page document VQA benchmarks show that DocRLVR consistently improves downstream performance using only 2k unlabeled training documents. Further analysis shows that DocRLVR improves both cross-page reasoning and fine-grained grounding, and transfers better out of domain than several QA-centered post-training baselines.

---


> [!TIP]
> 当前位于：**101-150**（第 3/12 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | **101-150** | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-595](./part-12.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
