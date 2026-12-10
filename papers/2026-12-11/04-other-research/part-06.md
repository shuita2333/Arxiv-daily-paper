# 📦 其他研究 | 2026年12月11日

> 本类共 **287** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**251-287**（第 6/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | **251-287**

---

### 251. [FAIRER: False-Negative Mining with Representation-based Classifiers and Raw-signal Priors for Multi-sensor Time Series Contrastive Learning](https://arxiv.org/abs/2612.15171)

**<font color=#1a73e8>作者：</font>** Mengyu Huang, Selpi  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Due to high annotation costs, contrastive learning is widely used to learn representations from unlabelled multi-sensor time series data. However, temporal, intra-sensor, and inter-sensor contrastive methods often overlook the false-negative problem where the assigned "negatives" actually share similar semantic patterns with "anchors". Existing methods either rely on evolving representation similarities or on property-specific raw-signal priors, limiting reliable false-negative selection. Therefore, we propose a false-negative mining method using representation-based classifiers and raw-signal priors (FAIRER). FAIRER uses representation-based binary classifiers for each contrastive objective to identify potential false negatives, avoiding fixed similarity thresholds. A computationally lightweight raw-signal prior is also introduced to provide representation-independent evidence. By requiring agreement between the classifier and signal-level prior decisions, FAIRER enables lower-risk false-negative attraction. Experiments on public multi-sensor time series datasets show that FAIRER outperforms state-of-the-art false-negative handling approaches. Codes are available in this http URL.

---


### 252. [vMF-CLIP: Learning Hyperspherical Concentrations through Feature Norms](https://arxiv.org/abs/2612.15175)

**<font color=#1a73e8>作者：</font>** Shota Sato, Hajime Kiyama, Tosho Hirasawa 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Contrastive Language-Image Pre-training (CLIP) compares L2-normalized features, discarding their pre-normalized norms from cross-modal matching. These discarded norms, however, may still be informative; we observe that retrieval failures anchored by low-norm images tend to drift toward weakly related captions, whereas those anchored by high-norm images still describe similar scenes. As a modeling choice, we read this norm as a concentration and propose vMF-CLIP, which represents each embedding as a von Mises-Fisher distribution: its mean direction preserves the semantic content, and its norm is learned into a concentration channel that sets the distribution's sharpness. The two distributions of an image-text pair are then compared through a probability product kernel, which incorporates both direction and concentration into contrastive learning. Our closed-form analysis suggests a chain from the reused norms to retrieval behavior: the norms determine a pair-specific local score sensitivity that acts as an effective inverse temperature; a higher query-side sensitivity sharpens the retrieval distribution; and a sharper distribution is expected to retrieve more reliably. Experiments first show that, under its probability product kernel score, vMF-CLIP improves retrieval over standard CLIP. We then find that the behavior of trained models is consistent with each link of the theoretical chain. Finally, we show that the learned concentrations provide a low-cost signal for ranking retrieved pairs by reliability.

---


### 253. [Decomposition-Adaptive 2-FWL: Efficient Graph Representation Learning via Cut Vertices and Separation Pairs](https://arxiv.org/abs/2612.15180)

**<font color=#1a73e8>作者：</font>** Rongqin Chen, Lei Lu, Xuanyi Pan 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Higher-order graph neural networks based on 2-dimensional Folklore Weisfeiler--Leman refinement (2-FWL) match 3-WL in graph-distinguishing power and exceed standard message-passing networks, but evaluate $\Theta(n^3)$ pair--pivot interactions per round. Prior block--cut sparsification (Co-Sparsify) exploits one-vertex cut vertices yet leaves every biconnected block dense. We introduce \textbf{Decomposition-Adaptive 2-FWL} (\textbf{DA-2-FWL}), a canonical sparsification that extends structural boundaries to two-vertex separation pairs via the SPQR decomposition. It retains complete pair--pivot domains inside each cycle-like or triconnected piece, communicates across pieces through ordinary pair states indexed by shared separator vertices, and uses original edges for global connectivity. With $n$ vertices, $m$ edges, and largest piece $s_{\max}$, one round uses $O(\min\{n^2,s_{\max}(n+m)+m+n\})$ pairs and $O(\min\{n^3,s_{\max}^{2}(n+m)+m+n\})$ triples (cubic on long cycles or large triconnected pieces). We prove isomorphism invariance, within-piece completeness, global reachability, expressivity strictly beyond 1-WL, and Dense-2-FWL equivalence on $R$-free (including treewidth-$\leq 2$) graphs. Across evaluated benchmarks, stable DA-2-FWL matches Dense-2-FWL's binary decisions on smaller domains, and DA-PPGN cuts interactions, peak GPU memory, and dataset-dependent epoch time over CoSp-PPGN with comparable fidelity.

---


### 254. [Uncertainty and Explainability in Cross-Domain Few-Shot Breast Ultrasound Image Segmentation](https://arxiv.org/abs/2612.15184)

**<font color=#1a73e8>作者：</font>** Amin Golnari, Sahar Askari, Saeid Sanei  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Breast ultrasound segmentation models based on artificial intelligence systems degrade under scanner shift and can fail silently, producing confident but wrong boundaries. We show that accuracy and reliability are separable: the backbone governs the mean accuracy, while pixel-wise uncertainty from the probabilistic model makes errors reviewable without a detectable change in mean Dice. We developed a probabilistic few-shot framework for lesion segmentation, not malignancy classification, compared it with a deterministic head, and evaluated it in a retrospective, leave-one-domain-out study covering seven datasets, seven backbones, and three heads. The mean Dice depended on the backbone ($p<10^{-9}$); no head effect was detected (Friedman $p=0.65$; average block-level differences below 0.025 Dice). Deferring 21\% most uncertain pixels raised the retained-pixel Dice from 0.785 to 0.905 and lowered pixel error from 3.95\% to 0.83\%, while deferring about 60\% of lesion pixels, with the largest gains on the weakest datasets. Uncertainty concentrated on lesions, which were deferred 2.9 times faster than under proportional removal, and the lesion calibration error of the predicted-class probability (0.12) far exceeded its overall error (0.02). Therefore, uncertainty is best used to route lesion regions to expert review, with calibration reported separately for lesion pixels.

---


### 255. [SAGE-Net: Surrounding context Aware Gender and Age Estimation Network for Mobile Devices](https://arxiv.org/abs/2612.15203)

**<font color=#1a73e8>作者：</font>** Shwetank Choudhary, Dhruvil Megha, Dhairya Modi 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Estimating age and gender from face images in real-world conditions is inherently difficult, as performance is often affected by variations in lighting, facial orientation, and background clutter. While transformers excel at these tasks, their computational cost and size hinder edge deployment. We propose SAGE-Net, a lightweight network for joint age and gender estimation. The framework employs a MobileViT backbone with task-specific spatial attention to extract discriminative features for age and gender, which are subsequently fused through a cross-attention mechanism to enable selective information sharing while preserving task-specific feature separability. We also explore the role of surrounding context and show that contextual cues significantly improve both tasks. To address the noise introduced by additional context, we propose a blur-based training strategy that jointly leverages raw and blurred samples, leading to more robust feature learning. For age estimation, we further propose Normalized Ordinal Log Loss which ensures meaningful penalties for both nearby and distant errors. We conduct extensive ablation studies to analyze the impact of context scales and training strategies. Experimental results demonstrate that SAGE-Net achieves state-of-the-art gender classification on Adience and FairFace, with significant age estimation improvements on Adience and UTKFace, despite using 90\% fewer parameters.

---


### 256. [H2RBoxGeo: Weakly Supervised Rotated Box Learning for Cross-View Object Geo-Localization](https://arxiv.org/abs/2612.15206)

**<font color=#1a73e8>作者：</font>** Bo Lv, Le Wu, Xinwang Xiao 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Cross-View Object Geo-Localization (CVOGL) aims to localize a query-specified target by establishing object-level correspondence between the query target and its corresponding instance in a geo-referenced reference image. Existing methods usually represent object locations with horizontal bounding boxes (HBBs). However, many objects in remote sensing images exhibit diverse geometric layouts, for which HBBs provide limited geometric representations and often fail to accurately capture object locations and spatial extents, thereby restricting localization precision. Furthermore, due to the high annotation cost of oriented bounding boxes (OBBs) and segmentation masks, existing CVOGL datasets and methods remain predominantly focused on HBB-based localization. To address this gap, we formulate HBB-to-OBB CVOGL, a weakly supervised localization task that aims to learn OBB representations across views using only HBB annotations. To facilitate research on this problem and support standardized evaluation, we construct the CVROGL dataset and establish a corresponding benchmark. We further propose H2RBoxGeo, a weakly supervised framework for learning OBB localization from HBB-only supervision. Extensive experiments on CVROGL show that, despite using only HBB annotations, H2RBoxGeo learns effective OBB representations and achieves state-of-the-art performance across most OBB localization metrics, demonstrating that accurate localization can be achieved under low-cost HBB supervision.

---


### 257. [Rotation-Robust Aerial Person Detection with Merged Per-Angle Adapters](https://arxiv.org/abs/2612.15213)

**<font color=#1a73e8>作者：</font>** Aglind Reka, Benoit Lagadec, Matthieu Saumard 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> After a disaster, drones help search for survivors, and finding someone quickly can save their life. But state-of-the-art detectors are trained on upright people. Seen from above, a person can lie at any angle, and be missed. Running the detector on rotated copies multiplies inference time. Retraining on rotated images does not fix the problem: a rotated pixel grid never lines up with the original, and the description the network computes moves. We propose a training procedure instead. It takes a trained detector and returns one with the same architecture, size and speed; only its weights change. We leave the detector frozen and add six corrections, one for each orientation, twenty degrees apart. Slowly updated copies of the detector describe the rotated views, and the description of the original image is pulled towards theirs. We also estimate each annotated persons orientation, so every training image can be rotated to put that person exactly at the desired angle. Finally, we average the corrections and fold them into the detector, and nothing extra remains at inference. On CIFAR-10 and an aerial subset of DOTA the movement is cut by more than half. On NOMAD it gains 1.2 mAP@50 over the base detector.

---


### 258. [ManiDF: A Manifold Distortion Field for Irregular Multivariate Time Series Forecasting](https://arxiv.org/abs/2612.15218)

**<font color=#1a73e8>作者：</font>** Weijie Zhu, Bin Xu, Zezhi Shao 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Irregular Multivariate Time Series (IMTS) forecasting is critical yet challenging due to irregular missing patterns induced by extensive missing values. Such irregularity breaks the temporal uniformity of the manifold trajectory and distorts its underlying geometry, a phenomenon we formally define as Series-Level Manifold Distortion. Existing approaches predominantly rely on Temporal Representation Construction (TRC), including direct interpolation and alignment-based strategies, to force irregular observations onto a unified grid. However, our theoretical analysis proves that under large sampling gaps, finite-step TRC cannot preserve semantic consistency. To address this, we propose ManiDF (Manifold Distortion Field), a novel framework that shifts the paradigm from implicit masking to explicit distortion-aware restoration. Specifically, ManiDF estimates geometric disruption at two complementary granularities: Step-level Distortion (measuring global slice integrity) and Variable-level Distortion (capturing local channel reliability). We then design a distortion-aware mechanism that injects step-level distortion into temporal embeddings to guide manifold restoration and utilizes variable-level distortion to weight the aggregation across variables, thereby suppressing unreliable observations. Extensive experiments on real-world benchmarks demonstrate that ManiDF significantly outperforms state-of-the-art baselines, validating its effectiveness in recovering intrinsic semantics from highly distorted data. Our code is available at this https URL

---


### 259. [Motion Tubes: Spatiotemporal Control for Steering Speech-driven Human Video](https://arxiv.org/abs/2612.15258)

**<font color=#1a73e8>作者：</font>** Yifang Pan, Rishabh Dabral, Karan Singh 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Motion tubes are a novel input representation for controlling speech-driven video generated from a reference image. A motion tube defined by a 2D trajectory and radius, constrains the motion of a reference image pixel in generated video to remain within the tube. Increasing tube radius allows generated video to deviate from the tube trajectory, to produce richer, speech correlated motion detail. To train such a model, we synthesize motion tube inputs by fitting smooth curves with bounded error to detailed motion trajectories in a video corpus. We adapt a pretrained audio-video foundation model to a joint image+audio+tube driven motion generator, using lightweight training and in-context conditioning. To evaluate, we curate the Speak and Steer Bench dataset to measure control adherence and motion quality across real and synthetic (counterfactual) trajectories. Quantitative evaluation and a user study show motion tubes to achieve both natural motion and trajectory adherence. Motion tubes enable diverse applications, from reblocking, retargeting, to redubbing.

---


### 260. [Coherence Can Mislead: Lifting Evidence for Event-Based Tiny Object Segmentation](https://arxiv.org/abs/2612.15279)

**<font color=#1a73e8>作者：</font>** Yutong Yang, Ziheng Wang, Xiaohan Xu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Existing methods for event-based tiny object segmentation often rely on coherent event patterns in space and time to distinguish targets from background. However, due to the event generation mechanism, this cue alone can be unreliable when tiny objects trigger only sparse events or moving backgrounds generate dense and coherent responses. Such sparse target evidence can be further weakened during feature downsampling and aggregation. Motivated by these observations, we propose EviLift, which lifts per-event evidence for reliable event-wise segmentation. Specifically, EviLift introduces Scene-Shared Normalization (SSN) and Local Count Encoding (LCE) to account for varying observation conditions through scene-level references and local observation support. Its Paired Cross-Scale Transport (PCT) preserves fine-scale details and completes cross-scale connections to retain scarce discriminative evidence of tiny targets. During training, Reliability-Constrained Supervision (RCS) adjusts event-wise loss weights according to neighborhood reliability under class-wise weight budgets, mitigating the influence of unreliable neighborhoods. Experiments on EV-UAV and FRED demonstrate that EviLift achieves state-of-the-art performance, surpassing the best prior method on EV-UAV by 15.59 and 14.08 percentage points in IoU and ACC, respectively.

---


### 261. [Each Base Learner Should Have Unique Features: Interpretable Stacked Generalization in Audio-based Developmental Health Screening](https://arxiv.org/abs/2612.15285)

**<font color=#1a73e8>作者：</font>** Paulo Mario P. Medina, Lanz Railey Fermin, James Patrick Verdan 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Learning and communication disorders affect approximately 5% and 8-9% of children worldwide, respectively, yet many remain unidentified due to limited access to developmental and allied health specialists. In the Philippines, 61% of students with disabilities in the public education system lack formal diagnoses, two out of three teachers report insufficient training to screen students, and practical constraints limit specialist deployment. To address these challenges, in partnership with specialists, we co-developed SABAY (Screening using AI-Based Assistance for Young Children), an end-to-end AI-assisted screening system that collects children's speech through a specialist-validated gamified application, analyzes recordings using a novel interpretable stacked generalization framework, and visualizes screening results through an interactive dashboard for targeted specialist deployment. Unlike conventional stacking approaches, the proposed framework trains each base learner on a distinct speech feature group (vocal, prosody, articulation, and Mel-frequency cepstral coefficient (MFCC)), improving interpretability while maintaining predictive performance. Evaluated using a five-fold group stratified cross-validation on a dataset of 81 children (45 with learning disorders or difficulties and 46 with communication disorders or difficulties), SABAY achieved mean recalls of $0.85$ (F1 = $0.83$) for learning disorders and $0.97$ (F1 = $0.82$) for communication disorders. These quantitative results are complemented by a Likert-scale survey of 5 test administrators who rated the AI-assisted screening tool significantly higher on end goal alignment ($p=0.0625$), sense of fulfillment ($p=0.0625$), ease of administration ($p=0.0938$), and time-efficiency ($p=0.0938$) than existing screening tools.

---


### 262. [Robust Open Vocabulary Anomaly Segmentation Across Domain and Semantic Shifts](https://arxiv.org/abs/2612.15289)

**<font color=#1a73e8>作者：</font>** Klara Reichard, Nikolas Brasch, Nassir Navab 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> The ability to instantaneously adapt out-of-distribution segmentation models to entirely new domains at inference time remains a critical bottleneck for robust computer vision. Current state-of-the-art methods require extensive retraining when deployed in distinct settings and struggle significantly with domain generalization, particularly under class-specific subpopulation shifts (such as encountering dirt roads instead of paved highways). To overcome this, we propose an open-vocabulary anomaly segmentation framework designed explicitly for zero-shot domain adaptation. By preserving the broad CLIP~\cite{CLIP} semantic space during out-of-distribution (OOD) training, our unconstrained representation allows the model to perform zero-shot anomaly segmentation in radically different environments, including transitioning from autonomous driving to indoor scenes, simply by dynamically switching the target class vocabulary at inference time. Furthermore, because this approach prevents feature overfitting to the training region, it simultaneously guarantees strong domain generalization, maintaining high robustness to geographic distribution changes and localized per-class appearance shifts.

---


### 263. [MoLaW: Motion-Aligned Laplace-Pole Memory with Wavelet Refinement for All-in-One Video Restoration](https://arxiv.org/abs/2612.15315)

**<font color=#1a73e8>作者：</font>** Zhuodong Jiang, Zinuo You, Alin Achim 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> All-in-one video restoration must exploit complementary information across frames under unknown, compound, and time-varying degradations while limiting the propagation of corrupted or misaligned features. We propose MoLaW, a latent dynamical framework that couples motion-aligned latent states with a wavelet-domain reconstruction readout. These states accumulate input-derived information across frames and serve as temporal memory. A forced transport-reaction formulation motivates their input-driven local dynamics along motion trajectories. Globally learned stable complex Laplace poles parameterize the reaction dynamics, enabling closed-form state updates with distinct retention timescales and damped oscillatory responses. Content- and alignment-conditioned gates regulate state updates and readout. Frame- and subband-conditioned pole mixing aggregates representations of this memory. The resulting state readouts are fused with local wavelet features to predict spatially localized residual corrections across scales and orientations. Besides, we augment paired rain, snow, haze, and low-light videos with time-varying synthetic degradations. On this dataset, MoLaW improves low-light PSNR by 3.54 dB and reduces overall warping error by 26.9% over the strongest evaluated all-in-one video restoration baseline. It achieves competitive restoration quality on real-world videos from VideoLQ and OceanXplore. Ablations and controlled comparisons support the benefits of motion-aligned pole-based dynamics and wavelet refinement. The code is available at this https URL.

---


### 264. [LeanASP: An Executable and Cross-Checked Formalisation of the Stable-Model Semantics in Lean 4](https://arxiv.org/abs/2612.15324)

**<font color=#1a73e8>作者：</font>** Nelson Higuera Ruiz  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> We present LeanASP, a self-contained formalisation of the stable-model semantics of Answer Set Programming in Lean 4, using only standard library and containing no sorry. Every definition in the is executable, and every semantics in the chain -- reduct, completion, formulas, here-and-there, extensions -- is proved to agree with the Gelfond-Lifschitz in minimality form, Fages' tightness theorem, Lin-Zhao its proper loop form, Pearce's equilibrium characterisation, equivalence as here-and-there equivalence (Lifschitz-Pearce-Valverde), and Lifschitz-Turner splitting theorem. Because the definitions compute, development doubles as an ASP solver: it enumerates answer sets, exports clingo syntax, propagates through the well-founded window, and its output cross-checked element-by-element against clingo on a suite of worked and puzzles.

---


### 265. [Observing Trust Through Cognitive Distortion Patterns in Human-AI Debate: A Discourse Analytics Dashboard](https://arxiv.org/abs/2612.15326)

**<font color=#1a73e8>作者：</font>** Artin Tonekaboni, Xin Wang  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Understanding how trust evolves in human-AI interaction remains challenging, particularly in reasoning-intensive contexts. We propose a discourse observation dashboard that analyzes cognitive distortion patterns as observable signals related to user trust. Drawing from cognitive behavioral therapy (CBT), the system operationalizes 12 distortion categories (e.g., overgeneralization, mind reading, emotional reasoning) as linguistic features tracked across conversation turns. We use human-AI debate as an initial case study setting, as it makes reasoning structures explicit and observable. The dashboard visualizes distortion trends, highlights dominant thinking patterns, and provides interpretable indicators to support trust analysis.

---


### 266. [From Sensing to Action: 99 Percent Accurate, and Still the Wrong Decision?](https://arxiv.org/abs/2612.15331)

**<font color=#1a73e8>作者：</font>** Michael Beigl  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Wearable computers increasingly not only recognize what happens on and around the body, but act on it: they call for help, give health advice and intervene. In this paper I argue that sensing accuracy alone is not a sufficient criterion for such systems, because accuracy is a property of the sensor, while trust is a property of the decision. I propose an evidence ladder of five steps - signal fidelity, cross-X generaliza-tion, decision utility, intervention efficacy and outcome relevance - and show with examples from the literature and from our own work at TECO/KIT that passing one step does not imply readiness for the next. One example is our re-evaluation of five PPG-based glucose estimation methods on 4626 participants: tested on an independent dataset, all five methods reached R^2 < 0, while 100% of their estimates still fell into the clinically acceptable zones A and B of the Clarke error grid. I discuss typical evaluation pitfalls (data leakage, context-blind metrics, base rates and person-specific bias) and derive acceptance criteria from the intended use and the cost of errors instead of universal accuracy thresholds. In sum, a trustworthy closed loop needs uncertainty-aware decisions, light personalization, safety bounds and the explicit option not to act. The article is based on my keynote at the UbiSense Workshop at UbiComp/ISWC 2026 in Shanghai (October 12, 2026), both the slides and the transcript.

---


### 267. [Minute-Scale Forecasting of AI Data-Center Power and Cooling Load Using GPU-Level Telemetry](https://arxiv.org/abs/2612.15332)

**<font color=#1a73e8>作者：</font>** Kristian Dalland, Hannan Chen, Kyongmin Yeo 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Accurate minute-scale forecasting of AI data-center power demand is important for cooling-system operation and grid coordination. Using GPU-level telemetry from the MIT Supercloud dataset, we show that 88% of the squared five-minute changes in aggregate GPU power arise from fluctuations within running jobs, motivating a bottom-up forecasting approach. We propose a bottom-up predictor-corrector (BUPC) framework that combines a quantile PatchTST with an adaptive cross channel corrector to forecast individual GPU power trajectories and aggregate demand. Using 30 days of telemetry and six held out test days, BUPC achieves mean absolute errors of 1.3% and 2.1% of average GPU load at 5- and 30-minute horizons, respectively. Compared with a Long Short-Term Memory (LSTM) baseline, BUPC reduces mean absolute scaled error (MASE) by 9.5% and 3.9% at these horizons and improves upon a zero-shot foundation model by 5.5% at 30 minutes. The forecasts are also evaluated using a simulated cooling plant, where improvements in GPU-load forecasting do not consistently translate into better cooling-power predictions. Adaptive conformal prediction intervals achieve approximately 90% aggregate coverage, although reliability deteriorates during synchronized GPU-power drops. These results demonstrate the potential and limitations of GPU level probabilistic forecasting for data-center power management.

---


### 268. [Semigroup-Consistent Neural Operators for Long-Horizon Prediction](https://arxiv.org/abs/2612.15344)

**<font color=#1a73e8>作者：</font>** Muhammad Waasif Nadeem, Jephte Abijuru, Mayank Nagda 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Neural operators for time-dependent PDEs are commonly deployed through autoregressive rollout, repeatedly applying a learned one-step map to generate long trajectories. Although such models may achieve low one-step error, their predictions can drift over long rollouts, a failure that has been observed across architectures and datasets. We identify the source of this drift: the true solution operator of an autonomous evolution PDE obeys a semigroup law, so a prediction over a long interval must agree with the same prediction built by composing shorter steps. We show that this composition defect is provably independent of one-step error and compounds under rollout, even when one-step predictions are accurate. Penalizing this defect directly, however, admits trivial solutions, since the semigroup law can be enforced against the operator's own predictions. We therefore introduce anchored semigroup-consistency training, which grounds each composition in observed trajectories instead. The objective admits two instantiations selected by operator class: a data anchor for step-conditioned operators and a physics-augmented hybrid anchor for fixed-step operators, neither of which requires modification to the model architecture or data pipeline. Across six PDEBench tasks and a range of neural-operator backbones, our objective attains lower long-horizon rollout error than state-of-the-art rollout-stabilization methods such as the pushforward trick and PDE-Refiner.

---


### 269. [GASS: Graph-Aware Sensor Scheduling for Heterogeneous Sensor Networks](https://arxiv.org/abs/2612.15355)

**<font color=#1a73e8>作者：</font>** Pau Ferrer-Cid, Keivan Faghih Niresi, Olga Fink  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In energy-constrained sensor networks, the quality of monitoring depends on which sensors are activated as well as how many. When monitoring relies on reconstructing unobserved measurements, the value of sampling a sensor depends on its relationships with other sensors. Existing scheduling methods typically overlook the graph that represents these relationships in downstream tasks. We propose graph-aware sensor scheduling (GASS). The framework learns a graph from historical measurements using a smoothness criterion, clusters sensors based on features of their measurement histories, and scores energy-constrained sensors using a weighted combination of graph centrality measures. For each cluster, an integer linear program maximizes the total score of the scheduled sensors over the day while respecting individual energy budgets. At each sampling time, GASS activates one energy-constrained sensor per cluster and keeps all unconstrained sensors active. The objective can also account for differences in sensor precision and priorities that vary over the day. A variant designed for offline reconstruction encourages broader coverage across sensors and penalizes consecutive activations of the same sensor. We reconstruct unobserved measurements online at each sampling time using graph Tikhonov regularization and offline over a full day using Sobolev graph matrix completion. Experiments on ozone and temperature monitoring networks show that GASS supports accurate reconstruction in both settings, particularly when only a small fraction of sensors are sampled at each time.

---


### 270. [PRESAGE: Early Pathogen Detection via Interpretable Neural Sequence Modeling on Multi-Modal Agricultural IoT Data](https://arxiv.org/abs/2612.15360)

**<font color=#1a73e8>作者：</font>** Juan Esteban Vargas, Adam Piaseczny, Seohyun Lee 等 13 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Crop-disease early warning requires predicting infection before symptoms are definitive from asynchronous, heterogeneous agricultural Internet of Things (IoT) observations. Existing approaches often analyze sensing modalities separately, limiting their ability to capture persistent field conditions and uncertain infection timing. We present PRESAGE, a multimodal agricultural IoT framework that predicts the timing of future infection events and connects its warnings to interpretable crop health evidence. PRESAGE combines a hierarchical hidden semi Markov model (HDP-HSMM), that identifies recurring field conditions and their duration, with a long-context transformer backbone that learns how these conditions evolve alongside observations. We further introduce a trajectory matcher that identifies recurrent state and risk patterns, with separate language adapters translating matched signatures into evidence based scouting and confirmation recommendations. Evaluation on paired infection-enabled and disabled crop simulations shows improved prediction over structured-input and frozen-backbone baselines. Our adapted model achieves average precision (AP) of 0.698 and 0.894 at one- and ten-day prediction horizons, respectively, with 68.2% ten-day sensitivity under a 5% false-alert budget. These results show the potential of multimodal temporal modeling for crop-disease early warning, with interpretable evidence to guide targeted scouting and confirmation.

---


### 271. [CATCH: Counterfactual Assessment of Trajectory Context Handling for Long-Horizon Agents](https://arxiv.org/abs/2612.15367)

**<font color=#1a73e8>作者：</font>** Jinhao Chen, Xinyu Li, Qinyi Jiang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Long-horizon agents must decide what to retain before they know which parts of an evolving trajectory will matter. Existing long-context and memory evaluations often reveal the query during evidence selection or score only the final outcome, making it difficult to distinguish state unavailability, failed readout, and incorrect state-to-action execution. We introduce CATCH (Counterfactual Assessment of Trajectory Context Handling), an access-aware benchmark that tests whether a context-management route preserves the multi-event state needed for a later action. In its core suite, CATCH-Compose, each route commits what will remain accessible before a late-bound probe is revealed; every item is a length-matched counterfactual pair whose variants differ in one necessary event and therefore require different states and actions, and paired compositional success (PCS) credits a route only when both variants recover both. Evaluating fourteen routes across three access envelopes, eight relation families, and 32K-128K-token trajectories, CATCH exposes three bottlenecks. Availability: pre-probe active-context routes reach 0-26.3% PCS on the source-native split, whereas post-probe raw-history retrieval reaches 81.3-98.8%. Readout: on Fresh Semantic-Hard, lexical and dense retrieval falls to 13.8-21.3% while a single generated-query route reaches 86.3%; raw access alone does not guarantee semantic readout. Actionability: structured-memory routes recover far more state-correct pairs than state-and-action-correct pairs; actionable memory must also preserve the decision rule that maps state to action. CATCH reframes context management as preserving actionable, decision-relevant state under late-bound requests rather than reducing tokens or recalling isolated facts.

---


### 272. [Metric-Based Few-Shot Learning with Stochastic-Lyapunov Regularization](https://arxiv.org/abs/2612.15391)

**<font color=#1a73e8>作者：</font>** Mohammed Ayalew Belay, Amirshayan Haghipour  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Prototypical networks classify a query by its distance to class prototypes, the mean embeddings of a few support examples. Because the embedding is updated after every training episode, each prototype traces a trajectory through the embedding space, and we observe that these trajectories wander rather than settle: projected onto their principal components they form long, looping and jagged paths, so the class centers and the decision boundaries between them keep moving throughout training. We explain this behavior by modeling the prototype dynamics as a stochastic differential equation driven by the episodic gradient and by sampling noise, and we show that the episodic loss provides no restoring force along the directions in which prototypes drift. We then introduce two stability-inducing penalties on the prototype trajectory: a velocity term that damps the displacement between consecutive prototypes and a stochastic-Lyapunov term that pulls prototypes toward an exponential moving average of their own history. We show that the regularized recursion admits a Lyapunov function whose expectation is uniformly bounded, and we derive an identity showing that the regularizers attenuate the accumulated gradient impulse by an explicit factor, which shrinks drift linearly and diffusion quadratically in that factor. Trajectory statistics on four benchmarks, namely path length, temporal variance, inter-class spread and drift, confirm that the regularized prototypes are confined and smooth, and a sweep of the regularization weight exposes the trade-off between prototype stability and few-shot accuracy

---


### 273. [Bluetooth Low Energy in the Crosshairs: An Open Advertising-Layer Dataset and Lessons Learned from Spam Attack Analysis](https://arxiv.org/abs/2612.15408)

**<font color=#1a73e8>作者：</font>** Adalynn Martinez, Usman Rauf, Fadi Mohsen  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Bluetooth Low Energy (BLE) advertising enables billions of phones, wearable, and Internet of Things (IoT) devices to send out announcements without pairing, yet nothing in these advertisements is authenticated. Low-cost tools such as the Flipper Zero have turned this feature into a practical attack surface. Forged advertisements can flood the advertising channels and trigger unsolicited pairing pop-ups on nearby phones and laptops, consuming bandwidth for real advertisements and battery resources. Detecting such attacks requires data that preserve the advertising layer stats during/after capture, whereas the most public BLE datasets record only signal strength, aggregated statistics, or application-layer stats. This article first explains how BLE advertising works and how attackers can use the advertising feature to launch spam attacks. Second, it compares six public BLE datasets and highlights the gaps that need to be addressed. Third, it presents an open dataset of more than 5.7 million raw advertisement packets captured using a heterogeneous testbed under benign conditions and under spam attacks at various (20 \, ms and 100 \, ms intervals) settings. Finally, it discusses the lessons learned throughout the process and open challenges for advertising-layer intrusion detection; among them, a (100 \, ms) spammer adds no more traffic than a single laptop's beacons, yet betrays itself through address churn and payloads that no genuine device would send.

---


### 274. [Aion: Unified 4D Reconstruction, Tracking, and Forecasting in Continuous Time](https://arxiv.org/abs/2612.15409)

**<font color=#1a73e8>作者：</font>** Samuel Li, Jiezhi Yang, Pujith Kachana 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> The world evolves continuously, yet geometry foundation models reconstruct it only at the instants their input frames were captured, leaving the motion between and beyond them unmodeled. We present Aion, which encodes timestamped RGB frames into a global, continuous-time 4D scene representation. Queried at, between, or beyond the input frames, it locates any observed point at any time by modeling camera and object motion. Trained only on public data, it achieves state-of-the-art 3D tracking, video depth, and camera pose at the input frames, up to scale and in meters. Queried between frames, it learns directly from asynchronous sensor measurements such as LiDAR, and tracks sparsely encoded videos of thousands of frames more accurately and faster than dedicated long-video trackers. Queried beyond the last frame, it forecasts metric 3D tracks, outperforming the strongest baselines by about 30%.

---


### 275. [What Are Twenty Balanced Labels per Class Worth in Long-Tailed Recognition?](https://arxiv.org/abs/2612.15422)

**<font color=#1a73e8>作者：</font>** Thomas Gorges, Vincent Christlein  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> In long-tailed recognition, the benchmarks Places-LT and ImageNet-LT provide a class-balanced validation split of 20 images per class, 7,300 and 20,000 labels in total. The classifier-stage comparisons we audited use it to select hyperparameters or checkpoints, to estimate the class prior, or to meta-learn example weights or augmentation covariances. However, none reports fitting a classifier on it alone. We audit this label use and compare fourteen classifier-stage mechanisms under one retraining routine, each using the split only for selection (selection-only), and ten of them also in a split-fitting variant that fits the classifier on the split as well. On our checkpoints, classifier retraining (cRT), warm-started from the first-stage classifier, gains 3.67 and 1.40 points in balanced accuracy from fitting on the split. These gains exceed the 2.54 and 0.26 points by which the strongest selection-only mechanism, an oracle comparator selected on test, leads cRT. With the same balanced labels and learning-rate selection, a refit of the checkpoint's classifier on the split alone and cRT trained on the long-tailed set plus the split differ by at most 0.20 points, within class-bootstrap intervals that include zero, and by at most 0.17 points on six released checkpoints. When the same k labels per class must serve fitting and selection alike, both overtake tuned logit adjustment from five to ten labels per class onward, with class-bootstrap support. Comparisons that mix split-fitting and selection-only methods may therefore conflate classifier-stage mechanisms with their balanced-label use. For benchmarks that provide the balanced split, we recommend separate tracks for selection-only and split-fitting methods. In addition, each method should report how it uses the split and be compared with baselines that use the same labels.

---


### 276. [An Adaptive Multi-Agent Framework for Decentralized Bounding-Box Fusion in Object Detection](https://arxiv.org/abs/2612.15425)

**<font color=#1a73e8>作者：</font>** Alaa Daoud, Hiba Alqasir, Corentin Bunel 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Object detection is a fundamental task in computer vision, with applications in autonomous driving, surveillance, and other perception-based systems. Object detectors generate numerous bounding box proposals, necessitating filtering techniques to optimize classical metrics such as precision and recall. Traditional methods utilize Non-Maximum Suppression (NMS) to filter out the less accurate proposals, while others such as Weighted Boxes Fusion (WBF), employ static confidence-weighted averaging to fuse bounding boxes of certain similarity. This work introduces an adaptive multi-agent framework for bounding-box fusion that reformulates the fusion process as a decentralized coordination problem. Within the proposed framework, each bounding box is represented by an autonomous agent that interacts with neighbouring agents through configurable coordination mechanisms. The framework supports multiple interaction models, including decentralized weighted fusion, auction-based competition, adaptive multi-round negotiation, and incremental fusion, providing a unified environment for investigating different coordination behaviours. The framework is evaluated on the COCO validation benchmark using twenty-one heterogeneous object detector outputs and the standard COCO evaluation protocol. Experimental results show that the decentralized implementation reproduces the performance of the original WBF algorithm while enabling alternative coordination strategies with different precision-recall and computational trade-offs. Additional experiments analyse the influence of cooperation, negotiation parameters, execution time, and statistical stability through bootstrap evaluation. This work demonstrates the feasibility of applying Multi-Agent Systems to bounding-box fusion and provides a modular, reproducible experimental framework for studying decentralized coordination mechanisms in object detection.

---


### 277. [Conformal Uncertainty Calibration for 3D Gaussian Splatting](https://arxiv.org/abs/2612.15426)

**<font color=#1a73e8>作者：</font>** Melis Ocal, Alexander Timans, Putri A. van der Linden 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> 3D reconstruction from images is a fundamentally ambiguous task. Ground-truth 3D representations are rarely available, and reconstructions are vulnerable to errors and uncertainties arising from multiple sources, including sparse views, occlusions, and optimization effects. Existing uncertainty methods provide a variety of scores, but are often designed around particular sources of error or downstream applications. We instead propose conformal prediction as a flexible and unifying approach for calibrating such scores in the predictive image space, where ground-truth views are available. Our approach accommodates a wide range of uncertainty scores and yields pixel-wise prediction sets for novel views with finite-sample, distribution-free coverage guarantees. Applied to 3D Gaussian Splatting, we demonstrate its use through calibrated uncertainty maps and downstream tasks such as active view selection, free-space assertion, and risk-controlled pruning. Overall, our results position conformal prediction as a convenient framework for uncertainty-aware decision-making in 3D reconstruction.

---


### 278. [Sketch First, Details Later: Reliability-Guided Self-Supervised Cross-View Geo-Localization](https://arxiv.org/abs/2612.15437)

**<font color=#1a73e8>作者：</font>** Hongrui Yin, Hongyang Zhang, Ziyi Wang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Self-supervised cross-view geo-localization aims to learn cross-view representations without using paired training data. Existing synthesis-assisted methods leverage a synthetic view to initialize cross-view correspondence and further train on real images with self-supervised or semi-supervised approaches. However, the inconsistent reliability within synthetic views is overlooked. While the spatial layout of roads and buildings is relatively stable, local appearance is often distorted by synthesizer-induced artifacts. The direct use of synthetic views introduces noisy supervision, which biases the initial representation and reduces the quality of subsequent pair mining. To address this, we propose RSGeo, a reliability-guided self-supervised framework with two training stages. Firstly, Structure-Centric Training captures reliable coarse spatial structures in synthetic views, and discriminative and view-consistent regions in panoramas, providing structure-centric cross-view representations. Furthermore, Progressive Discriminant Learning gradually expands the panorama-satellite pair training set while alleviating noisy supervision from incorrect pairs, allowing the model to learn fine-grained discriminative features from real satellite images. Experiments on CVUSA and CVACT show that RSGeo outperforms existing self-supervised methods and demonstrates stronger generalization ability.

---


### 279. [Pretraining Generalizable Optimizers for Constrained Multi-Objective Optimization](https://arxiv.org/abs/2612.15448)

**<font color=#1a73e8>作者：</font>** Weibo Gao, Xingyu Wu, Kay Chen Tan  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Pretrained optimizers have shown promise in learning reusable search strategies across black-box optimization problems. However, existing pretrained optimizers primarily address unconstrained problems, while learning-based approaches to constrained multi-objective optimization problems (CMOPs) remain largely limited to specific search mechanisms. A key challenge in learning generalizable search strategies for CMOPs is that complex interactions between objectives and constraints require dynamically balancing feasibility, convergence, and diversity across different problems and search stages. To address this challenge, we propose \textbf{UniCMO}, a pretrained \textbf{Uni}fied \textbf{C}onstrained \textbf{M}ulti-Objective \textbf{O}ptimizer that learns to generate candidate populations conditioned on current and historical search states. UniCMO learns dimension-general, constraint-aware search representations to share search knowledge across problems and exploits problem-specific population structures to translate this knowledge into adaptive search behaviors. It first learns from the complementary optimization experience of multiple evolutionary algorithms and then refines its strategies through feedback from its own search. Experiments demonstrate the generalization and dimensional scalability of UniCMO, with a single model surpassing the strongest teacher in seven of eight hypervolume ratio comparisons and achieving the highest aggregate ratios across all evaluated dimensionalities in out-of-distribution settings.

---


### 280. [Performance Analysis of Deep Transfer Learning Model in Brain Tumor Classifications](https://arxiv.org/abs/2612.15460)

**<font color=#1a73e8>作者：</font>** Anannya Paul, Hajera Begum, Shafkat Kibria  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Brain tumors cause many serious diseases nowadays. While implementation with convolutional neural networks and deep learning frameworks is a feasible approach for accurately managing the classification of brain tumors from magnetic resonance imaging, it requires careful preprocessing steps and specialized architectural designs. The proposed work is based on tumor classification using deep learning algorithms. For deep learning, CNN and transfer learning approaches use most of the algorithms to achieve good classification performance from MRI images. So, we focused on a deep learning approach to create an efficient and effective transfer learning model using GoogLeNet, ResNet50, and EfficientNetB0. The objectives of the research are divided into several parts. We started with data preparation and then used the transfer learning approach model to show good accuracy in prediction. Since Transfer Learning approaches to image classification are commonly utilized, we aim to run experiments on our dataset using three pre-trained models to discover the best-performing model that fits our dataset. We will propose our best-performing model after assessing the experimental results of the Transfer Learning method.

---


### 281. [Beyond Motion Copying: Instruction-Guided Character Animation via Instruction Contrast](https://arxiv.org/abs/2612.15464)

**<font color=#1a73e8>作者：</font>** Luchao Qi, Ishan Rajendrakumar Dave, Jui-Hsien Wang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Character image animation aims to animate a character in a still image using the motion from a reference video, and existing methods are designed to reproduce this motion faithfully. However, creators often need to modify specific motion attributes in real-world videos, such as the direction of movement or the pose of a limb, while preserving the rest of the motion. We present EditAnimate, a method that follows the reference video while making edits specified by a text instruction. We find that naively fine-tuning video generative models on pairs of videos with and without the requested edits leads to a failure we call the reference shortcut: the model tends to copy the reference motion and ignore the instruction. It occurs because the image and the reference video determine most of the target video, allowing the model to achieve a low training loss without following the instruction. To address this problem, we propose the instruction contrast, an additional term in the flow-matching objective that encourages the model to focus on fine-grained motion differences induced by the text instruction. Although fine-tuned only on rendered videos, EditAnimate generalizes to real people and filmed motions, as well as to cartoon and animal characters. On in-the-wild videos, it makes the requested edits while preserving the remaining reference motion better than all compared methods, including commercial systems.

---


### 282. [CellUDA: Unsupervised Domain Adaptation for Cell Classification in Histopathology](https://arxiv.org/abs/2612.15465)

**<font color=#1a73e8>作者：</font>** Haipeng Zhao, Shahira Abousamra, Meilong Xu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Deep learning has enabled large-scale cell segmentation and classification in hematoxylin and eosin (H&E) images. However, these models, particularly their cell classification performance, often degrade under domain shift. While supervised fine-tuning can mitigate this issue, it requires costly pathologist annotations. To address this limitation, we propose a lightweight unsupervised domain adaptation (UDA) framework, CellUDA, to improve cross-dataset cell classification. Built upon the mean-teacher paradigm, our method operates directly on cell-instance embeddings, introducing embedding space augmentations and a pseudo-label filtering strategy for selective consistency-weighted learning. These ideas enable more robust domain adaptation with minimal computational overhead and no additional annotations in the new domain. We evaluate our approach on multiple public benchmarks, including CoNSeP, BRCA-M2C, and PanopTILs. Across diverse transfer settings, CellUDA improves macro-F1 score by up to 5.6% over the best baseline, while at the same time speeding up training by at least 5x and reducing peak GPU memory usage by 10-40 GB compared with other UDA baselines. Our code is available at this https URL.

---


### 283. [CLEER-Text: An Empirical Framework for Estimating Closed-Model Inference Energy from Pruned Proxies](https://arxiv.org/abs/2612.15475)

**<font color=#1a73e8>作者：</font>** Nidhal Jegham, Chan Young Koh, Boris Gamazaychikov 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> As the usage of artificial intelligence (AI) models grows, it becomes crucial to quantify and track their ensuing environmental impacts. The CLEER (Closed-model Latent Energy Estimation Range) methodology aims to estimate the energy consumption of closed AI models, expressed as a mean and standard deviation, for both prefill and output tokens. It is based on the following four-stage process: 1) Testing active-parameter pruned open-weight models to gather ground truth regarding power draw and latency; 2) Mapping closed- and open-weight models to find the closest proxy architectures; 3) Projecting based on benchmarked power, throughput, and performance characteristics; and 4) Distributing the weighted proxies to estimate the range of energy per input and output unit. The goal of this approach is to more accurately estimate the energy demands of the most widely used AI models, enabling users and developers to make more informed decisions in their personal and professional AI use.

---


### 284. [Quasipolynomial-size Private Simultaneous Messages, Improved PIR and LDC](https://arxiv.org/abs/2612.15483)

**<font color=#1a73e8>作者：</font>** Marshall Ball, Vladimir Podolskii, Morgan Prior  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> We prove that every function $f:\{0,1\}^n\to\{0,1\}$ admits a multiparty private simultaneous messages (PSM) protocol in which each party holds a single input bit, with communication and randomness $n^{O(\log n)}$. Such protocols are also known as decomposable randomized encodings (DRE) or information-theoretic garbling schemes (Ishai and Kushilevitz, 2002; Applebaum, 2017). The previous general bound for both resources was $O(n^3 2^{n/2})$ (Beimel, Kushilevitz, and Nissim, 2018).
The protocol splits evaluation into a function of a uniform prefix and a low-degree correction. This gives the following improved bounds for private information retrieval (PIR) and locally decodable codes (LDCs).
(1) Two-server PIR for an $N$-bit database uses $2^{O((\log\log N)^2)}$ bits of communication, improving the previous bound of $2^{O(\sqrt{\log N\log\log N})}$ (Dvir and Gopi, 2016).
(2) Three-query binary LDCs for $N$-bit messages have constant relative distance and block length $2^{2^{O((\log\log N)^2)}}$, improving the previous block-length bound of $2^{2^{O(\sqrt{\log N\log\log N})}}$ (Efremenko, 2012).
The same techniques yield improvements for symmetric PIR, distributed point functions, and conditional disclosure of secrets.

---


### 285. [DiFF3R: Distractor-Free Feed-Forward 3D Reconstruction via Cross-View Feature Completion](https://arxiv.org/abs/2612.15485)

**<font color=#1a73e8>作者：</font>** Yeji Choi, Paul Hyunbin Cho, Claire Kim 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Distractor-free 3D reconstruction aims to recover static scenes from casually captured images, where transient objects, or distractors, cause occlusions. Existing approaches filter out distractors, either as outliers during per-scene optimization, which requires dense captures, or as low-confidence regions in feed-forward 3D foundation models. Such filtering, however, only removes distractors without recovering the static content they occlude, leaving holes in the reconstruction. We present DiFF3R, a feed-forward framework that approaches distractor-free reconstruction as a completion task, performed directly in the representation space of a 3D foundation model. Our key insight is that this space inherently supports both identifying the distractor-corrupted tokens and retrieving the occluded content from other views. DiFF3R learns a flow-matching model that transports the features of each view toward their distractor-free counterparts, requiring no distractor masks at inference. A novel-view synthesis branch and distractor-aware supervised contrastive loss aid cross-view completion, while token-wise adaptive inference enables efficient sampling. We also construct Distract3D, a paired clean-distractor dataset where inserted objects act as transient distractors or as static objects, forcing the model to distinguish them by cross-view consistency. Experiments on real-world distractor benchmarks demonstrate the effectiveness of DiFF3R.

---


### 286. [CROSSBOW: Efficient Cross-gated 4D Representation Refinement Built On Frozen Weights for High-Resolution Reconstruction](https://arxiv.org/abs/2612.15486)

**<font color=#1a73e8>作者：</font>** Jisang Han, Pedro Vélez, Mehdi S. M. Sajjadi 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recovering fine geometric detail such as thin structures and sharp object boundaries from videos remains a key challenge for feed-forward 3D and 4D reconstruction models. Reconstruction quality is ultimately bounded by representation quality: No decoder can recover fine details that were never captured by the encoder, regardless of query density. We introduce CROSSBOW, an efficient, lightweight adapter that refines the representation of a frozen, pretrained reconstruction model and thereby enabling fine-grained high-resolution reconstruction. Our core innovation is to decouple high-resolution spatial detail from multi-frame reasoning, by injecting features from a frozen 2D foundation model into intermediate encoder blocks. This enables the frozen decoder to read out sharp, high-resolution geometry without costly retraining and bypassing the need for scarce and expensive high-resolution 3D and 4D data. Applied to D4RT and without additional high-resolution supervision, CROSSBOW improves video depth and point map accuracy, yielding remarkably sharp geometry that recovers thin structures, separates visually similar surfaces, and delineates clean object boundaries against the sky.

---


### 287. [Learning to Write Contextualized Visual Memories for Personal AI Agents](https://arxiv.org/abs/2612.15489)

**<font color=#1a73e8>作者：</font>** Thao Nguyen, Viet Nguyen, Krishna Kumar Singh 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Standard image captioning describes images in isolation, overlooking the personal context and connections across images that make them meaningful. We introduce pix2mem-agent, a memory-writing agent that learns to transform isolated image captions into contextualized visual memories. Our agent autonomously explores users' long-term photo histories, connects related observations across images and time, and enriches captions with personalized information. We train the agent using reinforcement learning with a dual reward that balances contextual informativeness and visual fidelity, without access to downstream questions. Experiments demonstrate a 12.3% improvement in downstream question-answering scores while reducing task-agent token usage. Our results highlight the importance of learning not just what to see, but what to remember for personal AI agents.

---


> [!TIP]
> 当前位于：**251-287**（第 6/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | **251-287**

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
