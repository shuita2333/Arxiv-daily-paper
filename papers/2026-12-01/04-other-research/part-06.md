# 📦 其他研究 | 2026年12月01日

> 本类共 **485** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**251-300**（第 6/10 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | **251-300** | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-485](./part-10.md)

---

### 251. [Designing Nature Processing Units: Physical Computing Devices](https://arxiv.org/abs/2611.36432)

**<font color=#1a73e8>作者：</font>** Eldad Haber, Eshed Gal, Moshe Eliasof 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We develop a framework for designing passive physical systems that perform learned computations through their natural dynamics. Electrical circuits provide concrete realizations: nonlinear resistive networks compute through equilibrium, resistor-capacitor networks through diffusion, and inductive networks through wave propagation and physical memory. Their component values, input couplings, and readouts are trained on chosen connectivities subject to passivity and realizability constraints. We illustrate the approach with three tasks: static classification using a bipartite resistive network, image denoising using parallel nonlinear diffusion channels, and character-level language modeling using a two-sided three-layer inductive medium trained by distillation from a transformer. The experiments illustrate task-motivated physical architectures in which useful computation arises from dynamics already native to the device. These results motivate hardware-algorithm co-design in which the governing equations form part of the learned architecture.

---


### 252. [CEFIRA: Modular Correlation-Aware Ensemble for VNF Performance Forecasting in Computing Continuum](https://arxiv.org/abs/2611.36441)

**<font color=#1a73e8>作者：</font>** Milad Rafiee, Andres Ocampo-Palacio, Amir Taherkordi 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Accurate forecasting of Virtual Network Function (VNF) performance indicators is essential for proactive resource management in Network Function Virtualization (NFV) environments. However, existing approaches typically model each VNF as an isolated time series and treat performance metrics as independent channels, and assume failure-free operation. These three simplifications limit their applicability to real-world Service Function Chains (SFCs). This paper proposes CEFIRA, a VNF resource demand forecasting model that jointly captures Intra-VNF performance metrics correlation, Inter-VNF topological dependency, and heterogeneous temporal dynamics. CEFIRA is composed of three dedicated modules. A residual module learns Intra-VNF correlations within each VNF. A topology-aware gated message-passing module propagates latent VNF states across the SFC graph while gating on a binary crash indicator to suppress corrupted signals from crashing or recovering neighbors. Finally, a heterogeneous temporal forecasting module produces the final forecast. The model is evaluated on a containerized SFC testbed comprising two different topologies under non-shared and shared-VNF configurations. The evaluation results show that CEFIRA achieves an average R2 of up to 0.98 and crash-aware gating achieves error reductions of up to 22% on high-crash-rate VNFs. CEFIRA achieves measurable and consistent gains in forecasting accuracy, supporting reliable resource management in real-world and large-scale cloud-native SFC deployments.

---


### 253. [Points2Medial: Feed-Forward Medial Fields from Point Clouds](https://arxiv.org/abs/2611.36442)

**<font color=#1a73e8>作者：</font>** Martin Sinnona, Emmanuel Iarussi  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> The medial axis transform describes a solid through its internal skeleton and associated radii, providing a compact representation for shape analysis, reconstruction, and geometric modeling. Neural medial fields make this information accessible through continuous functions, but existing approaches require fitting a separate network to each shape. We introduce Points2Medial, a feed-forward model that predicts continuous signed distance and medial fields from sparse oriented point clouds, generalizing to unseen shapes without test-time network fitting. Learning this mapping across shapes requires reasoning beyond local surface geometry: similar patches can belong to shapes with very different thicknesses. Our key idea is to associate interior queries with estimated surface points, or anchors. At each anchor, the model combines local geometry with global shape context to predict the radius of a maximal inscribed sphere tangent to the surface at that point. Training uses geometric constraints without requiring ground-truth medial axes or radii. The predicted fields jointly define an implicit medial axis from which a medial mesh can be extracted. Points2Medial achieves lower mean medial-axis Chamfer and Hausdorff distances on ABC than those reported for Q-MDF, and comparable accuracy on Thingi10K despite being trained only on ABC. As a by-product, our SDF branch reduces mean signed-distance error deep inside ABC shapes by a factor of 6--8 compared with Points2Surf.

---


### 254. [Candidate-Set Sensitivity of Proximal Pessimistic Policy Selection](https://arxiv.org/abs/2611.36443)

**<font color=#1a73e8>作者：</font>** Soheil Sayah Varg, Mahdi Shirinbayan, Mahdi Ostadmohammadi 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We study a tabular implementation of proximal policy evaluation followed by pessimistic selection in confounded partially observable Markov decision processes. In one synthetic environment, a calibrated, class-free ellipsoid selector becomes worse as the sample size increases, while a plug-in selector using the same fitted bridges improves. This finding depends strongly on the candidate set: adding a behaviour clone learned from logged data reduces the largest-sample mean regret from 0.1814 to 0.0363 on a common augmented-set reference over 20 simulation seeds. The matched plug-in has mean regret 0.00002 on that set. A blockwise null-space calculation explains a possible source of persistent penalties, but does not imply an impossibility of policy ranking. Transferring the fixed calibration to five new environments and disjoint trajectory seeds reduces largest-sample mean regret from 0.2607 to 0.0396; the corresponding plug-in mean is 0.0327, so its near-zero regret in the original environment does not generalize. Reversing the reward action columns while retaining the logger reverses the direction of the candidate intervention in four of five environments. A one-decision illustration using public randomized stroke-trial outcomes finds no resolved value benefit under artificially induced training selection. We give the correct pairwise comparison and identify implementation and reporting conditions needed to interpret these experiments. The evidence is a case study of a heuristic implementation outside identification assumptions, not a refutation of proximal reinforcement learning guarantees.

---


### 255. [Beyond Hierarchical Alignment: Distilling Teacher Diversity for Brain Visual Decoding](https://arxiv.org/abs/2611.36444)

**<font color=#1a73e8>作者：</font>** Dongyang Li, Peng Jiang, Jiayu Zuo 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Brain decoding typically aligns neural recordings with features from a pretrained vision model. To enrich this target, prior work aligns brain signals to multiple layers of a model, mirroring the visual hierarchy, or fuses features from several models. Both, however, distill into a single target space, whose similarity geometry need not retain the complementary structure that each teacher captures. We introduce BHA (Beyond Hierarchical Alignment) to learn shared brain-visual alignment while composing predictions across distinct visual spaces. BHA jointly learns the brain encoder and the fused visual target, allowing visual supervision to adapt to brain signals. To retain each teacher's structure, teacher-specific readouts additionally predict each teacher's own space. Learned weights compose their matching scores with the shared score, allowing complementary notions of visual similarity to contribute to retrieval. The same brain representation also drives reconstruction through semantic and spatial adapters into a pretrained generator. BHA improves within-subject retrieval on EEG and MEG, with gains persisting under reduced EEG training data. To examine what distinct visual spaces contribute, we analyze the learned representations and their matching behavior. Experts can assign opposing contributions to the same image regions, while learned model neurons exhibit semantic selectivity. These findings suggest that shared alignment can support distinct visual matching functions that can be composed for brain decoding.

---


### 256. [Apollo World: Building Driveable Worlds at Scale](https://arxiv.org/abs/2611.36445)

**<font color=#1a73e8>作者：</font>** Chao Ban, Yangyang Chang, Kai Cheng 等 30 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Autonomous driving requires experience with rare and unfamiliar situations, as well as interactions that change in response to the vehicle's actions. Driving logs provide an essential foundation, but each recording captures only one realization of a scene: one route, one set of conditions, and one sequence of interactions. To model how these interactions unfold under different driving decisions, we introduce Apollo World, an agentic multimodal world model for autonomous driving. Apollo World builds an Agentic World in which traffic participants are modeled as interacting AI-driven agents. Each agent pursues its own goal and adapts its behavior to the ego vehicle and other agents. These interactions drive world evolution, while Generative World jointly produces the corresponding multi-view camera and LiDAR observations in causal order. Generation is conditioned on predicted agent states through either layouts or, where reconstructions are available, Gaussian renderings of the reconstructed scene, which provide captured geometry and appearance. Apollo World enables autonomy stacks to explore driving worlds beyond recorded experience through closed-loop interaction, from individual scenarios to continuous virtual rides analogous to complete robotaxi trips. Scenario-level interactions support focused exploration and learning in controlled driving situations; trip-level interactions support training and evaluation through sustained experience as decisions and their consequences unfold over an entire journey.

---


### 257. [Groups Shape Futures, Futures Define Groups: Hypothesis-Conditioned Hypergraph Flow Matching for Collective Motion Forecasting](https://arxiv.org/abs/2611.36455)

**<font color=#1a73e8>作者：</font>** Rui Gan, Jiaxi Liu, Zheng Li 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Predicting collective motion requires anticipating both where agents will move and which agents will move together. Existing group-aware forecasters infer their interaction structure from the observed motion before generating future hypotheses, even though different futures may involve different groups. We introduce hypothesis-conditioned groups, in which each predicted future forms its own groups as it is generated. Our framework, H$^2$Flow, integrates this principle into multi-hypothesis flow matching. A scene hypergraph encoder captures higher-order interactions in observed motion, while each hypothesis constructs its own multi-scale hypergraphs from its evolving estimate of the future. These groups guide trajectory generation through group tokens and a group-factorized prediction head, coupling the evolution of motion and interaction structure. To promote collective consistency, a hyperedge-level winner-take-all objective selects a shared winning hypothesis for interacting agents without group annotations. Experiments on basketball, American football, and soccer datasets demonstrate improved trajectory accuracy and collective forecasting performance. Analyses confirm that each hypothesis forms the groups of its own predicted future and that the gains come from groups formed from the predicted futures and from scoring the hypotheses on them.

---


### 258. [CamCanvas: Absolute Camera Placement in Video World Models](https://arxiv.org/abs/2611.36476)

**<font color=#1a73e8>作者：</font>** Haoyang Chen, Caiwen Ding  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Interactive video world models generate a world chunk by chunk as camera commands arrive. A command should place the camera at the requested pose at once, and a revisited place should look as it did. Current models meet neither requirement: they follow small camera steps but execute only a fraction of a large jump, and a camera commanded back to a place visited long ago shows a different view. We trace this failure to relative pose encodings and a finite attention window, and show that such a generator cannot recover a first visit that has left the window. Our key insight is that returning to a visited pose is a matter of retrieving content rather than executing a motion. We present CamCanvas, which stores the model's own generated world outside the attention window, as a panorama under rotation and a point cloud under translation, keeping the first observation of each location. For every chunk, it renders this canvas at the commanded pose and supplies the view as a noise-free condition bound to each frame. To evaluate this capability, we introduce the return test, which commands the camera away and back and measures, from the frames alone, the viewing-angle difference between the return and the model's own first visit. CamCanvas raises the return AUC from 0 to 94.7 on $90^\circ$ jump returns, from 0.5 to 96.2 on real video, and from 0 to 96.3 in real indoor scenes, and transfers to SANA-WM, a world model with a different architecture.

---


### 259. [Token-Level Diagnostics for Name-Bias Audits in Late-Interaction Retrieval](https://arxiv.org/abs/2611.36486)

**<font color=#1a73e8>作者：</font>** Ziyu Kong  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Name-swap audits test whether retrieval scores change when a person's name changes while the rest of a document remains fixed. Aggregate scores show the size of that response but conceal its distribution across the query. We formulate token contribution disparity (TCD), a diagnostic that decomposes a paired score difference into signed query-token terms in late-interaction retrieval. We apply it to ColBERTv2's projected embeddings under a documented input format, using 55,440 name swaps across 33 professions, 120 name pairs and 14 templates. Function tokens show 1.44 times the mean absolute response of content tokens, but the contrast depends on query composition: relative to profession tokens alone, the ratio is 1.14. A separate perturbation panel also yields elevated ratios for numeral and invented-string edits. Group labels and character features both yield positive held-out-name prediction for function-token responses, without isolating a social or non-social mechanism. These findings illustrate how token-level inspection can refine hypotheses in name-bias audits while exposing the limits of a function/content summary. They do not establish an identity-specific detector or the absence of bias.

---


### 260. [Lecture Capture as a Classroom Sensor: Automated Attendance and Participation from Existing Recordings in an MBA Course](https://arxiv.org/abs/2611.36496)

**<font color=#1a73e8>作者：</font>** Abhinav Gupta, Tess Rubin  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Business schools record nearly every class, yet attendance is still taken on paper and class participation is graded from memory. We ask how much of both can be recovered automatically from recordings that already exist. Using five two-hour sessions of one section (58 students) of a required MBA leadership course, captured by the school's Panopto lecture-capture system, we built an open pipeline that (i) finds when the moving room camera shows students, (ii) recognises faces against seating-chart photographs, (iii) transcribes speech with the class list as hints, (iv) separates the instructor's voice, and (v) names student voices by pairing the instructor's name calls with the voice that answers, then carrying those voiceprints across classes. Matching every face against all four sections of the course lets us count identification errors without hand labels. At 1080p, 0 of 1,393 named faces were certainly wrong; at the more common 576p, a 3-second presence rule held certain errors to 3 across five classes (approximately 2% estimated). Across the five classes 55 of 58 students were recognised at least once, but the camera showed the class only 11-33% of the time, so the system establishes who was present, not who was absent. Reading three frames per student shot found 79-86% of the students a full scan finds, in 44-61 s. Voiceprints seeded by name calls separated speakers well (median similarity 0.70 for the same student, 0.09 for different students) and named the right student in every held-out test (4 of 4 with a face check, 6 of 6 without); no visual cue (gaze, mouth motion, centrality, size) could pick the speaker among a median of 16 faces. The core steps take about 10 minutes per class on one laptop, most of it transcription. We also document data-quality problems in production lecture capture and the infrastructure that would close the remaining gaps.

---


### 261. [ContraRetrieve: Counterexample-Guided Evidence Retrievalfor Faithful Chest Radiograph Reports](https://arxiv.org/abs/2611.36500)

**<font color=#1a73e8>作者：</font>** Dan Smith, Rahul Patel  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Retrieving similar radiology reports does not ensure that a generated report faithfully represents the patient image. We evaluated ContraRetrieve, a retrieval and verification framework that challenges proposed findings with counterexamples. Methods: The study used a 48,000-patient training/retrieval archive, separate validation and held-out partitions, and a 500-patient external evaluation set. We compared factual report errors, GREEN, and RadGraph F1 across five systems and examined error categories and design ablations. Results: ContraRetrieve reduced serious errors per report from 1.100 for the base generator to 0.700, while GREEN rose from 0.400 to 0.560 and RadGraph F1 from 0.277 to 0.352. In category-level adjudication, the total counted errors fell from 330 to 210, with 75 fewer false positive findings. Removing negative retrieval increased serious errors per report to 0.800. Interpretation: The findings associate counterexample-aware, spatially verified retrieval with fewer report-level factual errors in the evaluated setting, without establishing prospective clinical effectiveness.

---


### 262. [LesionGuard-CT: Task-Constrained Sparse-ViewReconstruction for Reliable Pulmonary Nodule Measurement](https://arxiv.org/abs/2611.36508)

**<font color=#1a73e8>作者：</font>** Arjun Sharma, Rahul Patel  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Image-quality improvements after sparse-view computed tomography (CT) reconstruction do not necessarily preserve clinically relevant pulmonary nodule this http URL assessed LesionGuard-CT, which combines projection consistency with lesion-aware reconstruction constraints. Results include a 60-view sparse-angle comparison, measurements across 30-120 views, and component ablations. LIDC-IDRI and its LUNA16 subset define the nodule context; LoDoPaB-CT is considered separately as a projection this http URL 60 views, LesionGuard-CT achieved 36.4 dB PSNR, 0.951 SSIM, 1.04 mm diameter MAE, and 0.790 nodule Dice. The strongest listed comparator, FLIC, achieved 36.0 dB, 0.948, 1.23 mm, and 0.750, respectively. Diameter MAE improved over the best comparator at 30, 60, 90, and 120 views. Removing the lesion term increased diameter MAE to 1.25 mm and missed-lesion count from 8 to 14. Interpretation: The results support the value of measuring lesion fidelity alongside image reconstruction quality under the studied simulation protocol. They do not establish a reduction in delivered radiation dose or clinical deployment readiness.

---


### 263. [Minimax Optimal Regret Bound for Adversarial MDPs with Unknown Transitions](https://arxiv.org/abs/2611.36511)

**<font color=#1a73e8>作者：</font>** Mingyi Li, Taira Tsuchiya  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We study online learning in episodic tabular Markov decision processes (MDPs) with adversarial losses and unknown transitions under bandit feedback. For this problem, the best known regret bounds are $\widetilde O(HS\sqrt{AT})$ and $\widetilde O(H^{5/2}\sqrt{SAT})$, where $H$ is the horizon, $S$ the number of states, $A$ the number of actions, and $T$ the number of episodes. However, these bounds do not match the lower bound $\Omega(H\sqrt{SAT})$, and it has long been unknown whether this gap can be closed. We close this gap by giving the first algorithm that attains regret $\widetilde O(H\sqrt{SAT})$ with high probability, which matches the lower bound up to logarithmic factors. Our algorithm runs follow-the-regularized-leader (FTRL) over occupancy measures and avoids the two sources of the extra factor $\sqrt S$ in existing algorithms of this type. First, instead of bounding the mismatch between the estimated and true occupancy measures by the width of a confidence set of transitions, we estimate the loss due to this mismatch by temporal-difference errors and add the estimate to the loss that FTRL uses. As a result, a fixed bound on the relative error of the transition probability estimates suffices for the regret guarantee. Second, instead of dividing each observed loss by an upper occupancy bound over a confidence set, we deliver the loss to FTRL gradually over later episodes, refining geometric resampling with rejection.

---


### 264. [When Should a Wearable Camera Record? EEG-Guided Context Capture Driven by a Sustained Brain State](https://arxiv.org/abs/2611.36522)

**<font color=#1a73e8>作者：</font>** Namai Chandra, Dong Anh Khoa To  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Selective recording can reduce the amount of wearable-camera footage a user must store and review. We use a sustained task-versus-rest state estimated from electroencephalography as a recording trigger and measure how smoothing the score changes which footage the camera would retain. In offline replay, a per-person band-power model produces a continuous score, and a three-second persistence rule requests fixed ten-second clips. Across 45 held-out working-memory blocks from fifteen sessions and five people, exponential smoothing with a one-second half-life raised the probability of ranking a task window above a rest window from 76.6% to 79.8%. It reduced requested footage by 23% and retained at least five seconds of every task block. Total retained task time fell from 902 to 697 seconds. In 51 separate surprise-task recordings, an eight-electrode scalp-layout proxy achieved 82% ranking performance, compared with 84% for the full montage and 61-65% for eyeglass positions. The montage comparison informs electrode placement for surprise detection. The replay shows why recording policies should be evaluated in seconds of footage as well as by score discrimination.

---


### 265. [Peeled Depth as a Unified Action Interface for Dexterous World Models](https://arxiv.org/abs/2611.36535)

**<font color=#1a73e8>作者：</font>** Alara Dirik, Rolandos Alexandros Potamias, Stefanos Zafeiriou  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Emerging dexterous world models predict how a scene evolves under hand-object interaction, but are driven by hand trajectories alone. Hand trajectories offer fine-grained control, but the natural command is often what should happen to the object. We present HOIWorld, a flexible dexterous world model that can be driven by bimanual hand trajectories, 6-DoF object trajectories, or both, and imagines whatever the action leaves unspecified. Our key idea is a geometric action compiler that renders scene, camera, and action into a hybrid control video, in which the controlled hands or objects appear as peeled depth that retains surfaces hidden by occlusion, such as self-occluded fingers and grasped objects, and drives our action-biased attention. Trained only on HOT3D, HOIWorld outperforms specialized baselines in both modes on HOT3D and, zero-shot, on EgoDex and OakInk2. Under hand control, it achieves the lowest hand pose error and reduces camera rotation error by 67% over the strongest dexterous world model; under object control, it reduces object pose error by 89% over the strongest object-conditioned generator, while enabling 4D sim-to-real generation and robot retargeting.

---


### 266. [MiSTR: Adaptively Mixing Spatiotemporal Resolution for Satellite Image Time Series](https://arxiv.org/abs/2611.36536)

**<font color=#1a73e8>作者：</font>** Tim G. Zhou, Anthony Fuller, Avery Ma 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Earth Observation (EO) satellites continuously collect image time series, capturing changes and context at multiple temporal and spatial scales, from multi-year growth across whole forests, through seasonal cycles in individual crop fields, to sudden floods along a single riverbank. Current models encode these inputs at a single, fixed spatiotemporal resolution. One size does not fit all tasks: high resolution may be inefficient, low resolution may be inaccurate, and in reality the level of detail needed varies across space and time. We thus propose Mixed Spatiotemporal Resolution (MiSTR) for accurate and efficient adaptive computation of transformers for EO. First, a full low-resolution pass provides coarse features and predictions, and selects where and when higher resolution is needed. Then, a sparse high-resolution pass adds tokens at the selected spatiotemporal points to refine the predictions. Across five datasets spanning crop-type segmentation (PASTIS, PLANTEUR), biomass (BioMassters) and yield regression (YieldSAT), and flood detection (GEOID-Flood), MiSTR achieves a better computation--performance tradeoff than fixed-resolution processing, and outperforms token merging, adaptive tokenization, and feature upsampling methods developed for RGB images and videos. On long-series flood tracking, MiSTR outperforms fixed-resolution processing with $7\times$ less computation. Code is available at this https URL.

---


### 267. [KVAE-3.0: Extending Tokenizers Capabilities with Latent Alignment](https://arxiv.org/abs/2611.36545)

**<font color=#1a73e8>作者：</font>** Ivan Kirillov, Denis Parkhomenko, Andrey Shutkin 等 15 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> State-of-the-art results in multimodal generation are achieved by Latent Diffusion Models (LDM), which rely on continuous representations of source media. Such representations should carry features of original data distribution, be compact enough for later computations and overall denoising predisposition (e.g. in flow matching approach). This report presents KVAE-3.0, set of tokenizers for audio/image/video domains with latent spaces possessing such properties, what is shown in series of experiments. Specifically, KVAE-Audio-Stereo is a 48 kHz VAE for general stereo audio at a 50 Hz latent rate, exceeding 70\% win-rate on generations quality comparison against leading opensource VAEs: Stable Audio 3 and LTX-2.5. An image model KVAE-2D-3.0 matches latent size of FLUX.2-VAE, obtains higher PSNR and SSIM on reconstruction, but also provide faster FID-convergence and even outperform the latter in side-by-side evaluation. KVAE-3D-3.0 compress frames spatially by factor of 32 and temporally by 4 and outperforms MiniMax-H3 over human preference tests on generations by visual and semantic quailty. Inference code and link to model weights are publically available at this https URL

---


### 268. [From a Billion Poses to One: Global Registration of 2D Histology to MRI Volumes](https://arxiv.org/abs/2611.36553)

**<font color=#1a73e8>作者：</font>** Stefan Brandstätter, Lin Tian, Adrià Casamitjana 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Localizing 2D histological sections within 3D magnetic resonance images (MRI) could transform neuropathology and brain
banking by enabling spatial population analyses on a common 3D coordinate frame. This is a challenging problem due to
differences in image appearance, tissue deformation, and the vast 6-DoF search space. Existing methods typically operate
within a single modality or require pose initialization. We present an initialization-free, cross-modal method that
recovers the full 6-DoF pose of a histological section in an MRI of the same specimen. Our approach uses two lightweight
encoders to extract histology and MRI features, scoring candidate poses by comparing histological features with planar
samples of the MRI feature volume, encoded only once. Crucially, the score is linear in the encoded volume, enabling
efficient evaluation of 5.4 x 10^8 candidate poses per section using fast Fourier transforms. We train the encoders
contrastively with hard negatives mined by the same global search. When multiple parallel sections are available, we
aggregate their evidence to estimate a shared orientation ("block mode"). Experiments on synthetic sections demonstrate
robustness to arbitrary orientations and to random in-plane displacement fields of up to 3 mm RMS. On a real histological
dataset (NextBrain), 86.7% of sections stained with LFB and 78.8% with H&E are localized within 5 degrees and 2 mm of the
reference pose in block mode, outperforming a state-of-the-art, training-free approach (MIND-SSC) by 20 points on LFB. The
single-section mode achieves 71.7% and 63.1%, respectively. Our code and trained models will be made publicly available.

---


### 269. [Fresh, Not Full: Closed-Loop Latent Prediction for Cooperative Perception over Real C-V2X Links](https://arxiv.org/abs/2611.36561)

**<font color=#1a73e8>作者：</font>** Yunxiang Yang, Ningning Xu, Jidong J. Yang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Cooperative perception enables vehicles to share intermediate features, but over real C-V2X links a full feature message can be nearly one second old by the time it is received and fused. On the CooperScene benchmark, this delay reduces the CoSDH detector's 3D AP@0.7 by 6.8 points. Selecting what to transmit by detection confidence, a common criterion in communication-efficient methods, recovers less than 5% of this loss. In contrast, transmitting only the feature cells that differ from the receiver's current state recovers approximately 80% of the loss while using just 6% of the bytes. Realizing this advantage requires the sender to know what the receiver currently holds. We address this challenge by maintaining an exact mirror of the receiver's feature state at each sender. For every cell, the sender determines whether the receiver should retain its existing feature, clear it, replace it with a latent prediction generated jointly by both ends, or receive an updated one. Crucially, a prediction is used only when the sender has verified its consistency with the current feature, at a cost of approximately one byte per cell compared with twelve bytes for a full feature. Under an equal-byte keyframe setting, the resulting protocol, Mirror-JEPA, outperforms a causal keyframe baseline on the held-out test set, improving BEV AP@0.7 by 2.2 points and 3D AP@0.5 by 4.0 points, while satisfying all criteria established before test evaluation. Compared with transmitting full feature messages every frame, Mirror-JEPA reduces communication by a factor of 4.5 and achieves higher scores on three of four test metrics. It also reduces false positives by 89% at locations previously occupied by vehicles.

---


### 270. [HiT: Human Inertial Transformer](https://arxiv.org/abs/2611.36562)

**<font color=#1a73e8>作者：</font>** Jiawei Zhang, Yiquan Li, Chenfeng Gao 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Inertial sensors in glasses, watches, and phones observe human motion all day, yet existing models either estimate pose from a fixed, calibrated sensor setup or map the signals directly to activity labels and text without an explicit model of the body. We present HiT (Human Inertial Transformer), a unified model that estimates full-body pose from any subset of body-worn IMUs and describes the observed motion in natural language without calibration or sensor placement knowledge. We first train HiT on real-world motion capture to estimate pose and the placement of every sensor, then freeze it and output language from it with a language head supervised jointly by activity labels, narration alignment, and captioning. Trained only on Nymeria, HiT raises zero-shot activity recognition accuracy across ten unseen datasets from 43.9% (AnyMo) to 65.1%, improves IMU-text retrieval MRR 1.8- to 2.2-fold on the full Nymeria test pool and on zero-shot Ego-Exo4D, and raises captioning BLEU-4 from 6.5 to 11.0. Without T-pose calibration and without knowing the sensor sites, its pose estimates are competitive with calibrated methods across datasets, more accurate than IMU4D zero-shot on IMUPoser and DIP-IMU; it also recognizes the body segment of 93.6% of the sensors on unseen sequences. The code and model will be released. Project page: this https URL

---


### 271. [Loo-P beyond Language: Scaling Looped Transformers with Structured Residuals](https://arxiv.org/abs/2611.36567)

**<font color=#1a73e8>作者：</font>** Yiran Xu, Yawen Luo, Hanwen Jiang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Looped Transformers trade independent parameters for repeated computation, yet effective training, scaling, and performance at matched compute remain open questions. We introduce Loo-P, a pretraining recipe that combines structured residuals with hyperparameter transfer. Normalized module-wise and visit-wise coefficients allocate computation across attention, feed-forward modules, and recurrent visits, while coordinated residual and optimizer scaling support transfer across recurrence counts and unique depths. Selected on small task-specific proxies, these coefficients add no learned parameters. In language pretraining, Loo-P achieves lower validation cross-entropy than prior looped baselines while retaining effective learning rates as recurrence and unique depth grow, separately or together. Beyond scalability, our evaluation across language pretraining, 3D reconstruction, class-to-image generation, and text-to-image generation reveals that the effectiveness of parameter sharing is task-dependent. Under each task's compute-matching protocol, sharing offers a more favorable parameter-performance trade-off in the studied vision tasks than in language pretraining, where Loo-P narrows but does not close the gap to independent layers. In 3D reconstruction, Loo-P improves both pose accuracy and novel-view quality with 34.6% fewer parameters at matched encoder compute. Image generative models retain comparable pretraining losses, and our text-to-image model surpasses a non-looped baseline on GenEval and DPG-Bench after fine-tuning with 45% fewer parameters at matched compute. This contrast motivates the hypothesis that sharing is particularly effective when successive stages can reuse a common refinement operation, whereas other tasks benefit more from distinct transformations. Our results connect scalable training with where repeated computation can substitute for independent parameters.

---


### 272. [Solving Partially Observable Safety Games via Symbolic Memory Abstractions](https://arxiv.org/abs/2611.36583)

**<font color=#1a73e8>作者：</font>** Jia Pan, Ziteng Wang, Venkat Arun 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Partially observable safety games formalize reactive synthesis problems in which a program must make safe choices despite having incomplete information about the underlying state. In such games, correctness often depends not only on the current observable state, but also on past observations. This makes strategy synthesis very challenging, particularly in symbolic settings with infinite state and action spaces.
This paper presents a new algorithm for synthesizing winning strategies for such games. A key idea is to algorithmically separate what to remember from how to act. To this end, our algorithm first performs generalization from bounded executions to infer a candidate symbolic memory abstraction that a successful strategy should use. Such an abstraction consists of a set of variables, along with an interpretation of those variables in terms of the latent state. With this abstraction in place, the second phase of the algorithm then constructs a perfect information game over memory values, which can be solved via symbolic fixpoint computation to obtain both the action policy and a suitable memory-update function.
We implemented this approach in a prototype tool called Verena and evaluated it on 30 benchmarks drawn from UAV and descent control, robotics, and congestion control. These benchmarks involve both continuous state variables arising from system dynamics and infinite action spaces arising from real-valued control choices. Although these benchmarks are beyond the scope of existing general-purpose methods, Verena solves 29 of the 30 instances, either by synthesizing a winning strategy or proving unrealizability, with a median solving time of 15.6 seconds. Furthermore, on finite-action variants where comparison with prior work is possible, Verena solves more instances and scales better as the action space grows.

---


### 273. [Learning in the Right Directions : Algorithmically Adjusted Rademacher Complexity in Deep Neural Networks](https://arxiv.org/abs/2611.36586)

**<font color=#1a73e8>作者：</font>** Abhik Rana, Aritra Das, Mihir More 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Optimizers play a central role in training deep neural networks by using gradients computed from minibatches to update the model parameters. These gradients reflect both the learning signal and randomness from the sampled examples. Different optimizers respond to this randomness in distinct ways, which can lead to different update directions during training. A natural question is whether optimizers can be compared through a meaningful measure of the complexity of their updates. A standard tool is the Rademacher complexity, which measures the richness of an underlying hypothesis class. Motivated by this, we introduce the \emph{algorithmically adjusted directional Rademacher complexity}, defined as \[ \mathfrak{R}^{\mathrm{dir}}_{O} = \mathbb{E}\,\sup_{u \in \mathcal{U}_{O}} \left| \frac{1}{B} \sum_{i=1}^{B} \varepsilon_i \, \xi(Z_i)^{\top} u \right|, \] which measures how much gradients vary along the updates an optimizer can make. Here, $\mathcal{U}_{O}$ is the set of updates available to optimizer $O$. In particular, we derive explicit bounds for SGD and Adam and use them to obtain guarantees on the progress of each optimizer. In nonlinear regression, lower directional complexity is associated with lower expected loss. Our experiments then examine whether this relationship also holds across different neural network architectures.

---


### 274. [Planning with Expected Free Energy in Learned World Models](https://arxiv.org/abs/2611.36588)

**<font color=#1a73e8>作者：</font>** Wouter W. L. Nuijten, Bert de Vries  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> An agent that learns a model of its environment from scratch has to choose which data to collect. When the reward is sparse, the reward is no help with that choice until the agent has found the goal. Active inference adds a reason to explore: the expected free energy (EFE) of a plan combines a preference over observations with the information that the plan is expected to give about the agent's model, in one functional. So far, EFE-based planners have explored only in models whose structure the agent is given, and most active inference agents with learned neural models train policy networks or drop the information terms. We plan with an EFE-based planning functional as it stands, by gradient descent through a learned world model with neural features and a Bayesian last layer, which keeps the information gain in closed form. The agent has no value function or learned policy, and the task enters only as a preference prior on observations, whose scale takes the place of an exploration weight; one scale serves all problems. We evaluate the same agent, with one configuration and starting from scratch, on four sparse control problems: pendulum swing-up, mountain car, acrobot and cart-pole swing-up. In its tenth episode, it keeps the pendulum upright in 75% of the steps, the tip of the acrobot above the goal height in 21% and the cart-pole upright in 89%, more than PETS, PETS with an exploration bonus tuned for each problem, MBPO and SAC. Without the epistemic terms, the same agent does not reach the goal in its tenth episode on the pendulum, the mountain car and the acrobot, although a random policy does.

---


### 275. [Tool Pose Estimation and Tracking Needs a Helping Hand](https://arxiv.org/abs/2611.36594)

**<font color=#1a73e8>作者：</font>** Kuan Wei Huang, Bharath Hariharan  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Estimating the pose of a hand-held tool is particularly challenging: the hand occludes much of the tool, and the visible geometry of the tool is often insufficient to determine its 6-DoF pose due to symmetry and planar structures. Existing pose estimation methods primarily rely on the object's visual appearance and geometry, while the relationship between the hand and tool remains underutilized. We address this problem by turning the hand from a source of occlusion into a source of information for object pose estimation. Given an RGB-D sequence, our method refines the object pose through an iterative render-and-compare process that leverages object and hand masks as additional inputs, and is supervised by a loss that keeps the object's projected silhouette within the hand and object regions. We evaluate our approach on existing object pose estimation benchmarks and a newly collected motion-capture dataset of tool use. Our method consistently outperforms existing approaches across a broad range of metrics, demonstrating robust temporal consistency on challenging tool-use sequences.

---


### 276. [Observability, Not Placement: A PyCPS-IDS Simulation Study of Edge, Fog, Cloud, and Hybrid Intrusion Detection in Smart-City IoT](https://arxiv.org/abs/2611.36602)

**<font color=#1a73e8>作者：</font>** Mustafa S. Aljumaily, Hayder Kareem Abd, Nawar S. Alseelawi  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Where should intrusion detection run in a smart-city IoT network: on the device, at the district gateway (fog), in the cloud, or across tiers? Recorded datasets cannot answer this, because they fix what each tier observes. PyCPS-IDS is an open-source Python discrete-event simulator that couples traffic, lighting and energy processes with lossy links, finite gateway queues and a lossy backhaul, injects flooding, spoofing, replay and false data injection (FDI) under an explicit threat model, and records what each tier sees. On ten fresh seeds per scenario, evaluated after the pipeline was frozen, fog, cloud and hybrid detectors using the same model reached F1 0.54-0.57, and hybrid and fog were statistically equivalent within +/-0.02 in all three city scenarios. Placement changed cost, not detection: the cloud used 827 times the backhaul traffic of fog alerts, its latency followed its batch interval (33 s median at 30 s batches, 12 s streaming, 11 s at the fog) and it degraded under backhaul loss, while the hybrid cut false alarms on attack-free runs from 54 to 6 per hour. Detection was limited by observability. Flooding was detected in at least 96% of malicious windows at every tier. Spoofing by an attacker who jams the victim and continues its sequence numbers left no network evidence and was detected in 18-22% of windows; FDI in 43-84% on light and energy sensors and almost never on noisy traffic counters; replay of a device's own past readings in 15%. These attacks call for authentication, redundant sensing and physical watermarking, not a different detector placement.

---


### 277. [Local-Global Sparse Autoencoders for Multiscale Interpretability in Vision Models](https://arxiv.org/abs/2611.36612)

**<font color=#1a73e8>作者：</font>** Itay Benou, Tammy Riklin Raviv  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Visual understanding is inherently hierarchical, as high-level semantic concepts are composed of fine-grained, spatially localized components. Yet existing interpretability methods typically focus on a single feature scale, either local or global, leaving a critical gap in understanding the compositional structure between them. Recovering this structure without supervision is particularly challenging, as the correspondence between local and global concepts is latent, varies across samples, and may emerge only through inconsistent or partial patterns. To address this challenge, we introduce Local--Global Sparse Autoencoders (LG-SAE), a multiscale interpretability framework for vision models. The core innovation of LG-SAE is a learned bridge that explicitly captures the compositional relationships between local and global visual concepts. By jointly operating on patch-level and image-level embeddings, LG-SAE learns a sparse, interpretable graph that reveals how high-level semantic concepts are constructed from a small set of spatially grounded components. Building on this representation, we present a unified framework for discovering local-global concept relationships, explaining model predictions through multiscale Concept Bottleneck Models, and steering models via localized concept edits. Extensive evaluations show that our framework: (i) captures meaningful cross-scale concept relations; (ii) enables high-quality spatial grounding without compromising downstream accuracy; (iii) provides human-interpretable model explanations, as validated by a user study; and (iv) facilitates intuitive and effective model steering. Project code: this https URL

---


### 278. [LunarGloc: Direct Lunar Global Localization with Renderer in the Loop](https://arxiv.org/abs/2611.36614)

**<font color=#1a73e8>作者：</font>** Chee-Kheng Chng, Sarah Dickinson, Ono Tatsuharu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Remote sensing of the Moon's surface from orbit is vital to further our understanding of its composition and support future exploration. Advanced remote sensors however require highly accurate positioning of the Moon-orbiting spacecraft that radar tracking from Earth is unable provide due to the distances involved. Vision-based navigation has emerged as a compelling approach to achieve lunar global localization. However, existing approaches rely on detecting and matching natural landmarks on the surface such as craters, which are impractical over landmark-poor regions and brittle due to the need to accurately detect and segment the observed landmarks. In this paper, we propose a direct lunar global localization method that employs all pixel information in the query image to determine the pose of the spacecraft. Central to our method is using a physically accurate lunar rendering engine and a pretrained foundation model to overcome the sim-to-real gap to achieve robust matching across diverse lunar terrains. An efficient Monte Carlo algorithm that conducts global search with the renderer in the loop is developed to precisely localize the query image. Results on a novel real lunar image dataset indicates the accuracy and computational efficiency of our method.

---


### 279. [PromitoLipi: A versatile offline dataset of handwritten Bangla words and paragraphs](https://arxiv.org/abs/2611.36635)

**<font color=#1a73e8>作者：</font>** Faias Satter, Noor Masrur, Sk. Md. Masudul Ahsan  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> PromitoLipi is a publicly available offline dataset of handwritten Bangla, organized around two stages of optical character recognition: locating words on a page and recognizing the characters within them. PromitoLipi1.1 contains 80 single-page handwritten paragraphs with 7,231 words. To our knowledge, it is the first public Bangla handwriting dataset in which both paper and ink colors were deliberately varied. Pages were written using different pens and pencils and captured with scanners and smartphone cameras, preserving shadows, background elements, and writing corrections. These variations support research on binarization and word segmentation. PromitoLipi2.1 contains 9,830 binarized images of words, non-word character combinations, numerals, and isolated characters, with 24,050 manually annotated bounding boxes across 88 visual classes, including 17 selected conjuncts. Its non-word examples support recognition evaluation beyond a fixed vocabulary of valid Bangla words. The author-collected handwriting in both datasets comes from 53 writers; it makes up approximately 70% of PromitoLipi2.1, and the remainder was derived from CMATERdb. This article describes the collection, preparation, and annotation procedures, summarizes results from earlier studies, and discusses reuse limitations. The data are available through Mendeley Data, Version 3, at doi:https://doi.org/10.17632/fnw59h7y89.3.

---


### 280. [What Survives Composition? A Survey of Hyperbolic Neural Networks, Dynamics, and Evidence](https://arxiv.org/abs/2611.36639)

**<font color=#1a73e8>作者：</font>** Nico Alvarado  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> After a suitable rescaling, a finite tree can be embedded in the hyperbolic plane with arbitrarily little distortion. Whether this helps a neural network depends on what the network does with the embedding. Consider two nodes at equal depth on branches that meet at a fixed angle. As the nodes move outward, their geodesic midpoint stays within a bounded distance of the root. Averaging the same nodes in the tangent space at the root, however, sends their average progressively farther out. Conversely, some apparently different networks compute exactly the same features because the coordinate changes between successive layers cancel. These two examples guide our account of how curvature enters neural computation, from early self-organizing maps to graph networks, transformers, and reinforcement learning. We develop the geometry of five isometric models and derive the gyrovector operations used to build layers. This allows us to relate results in classification, retrieval, recommendation, language modeling, and control to the choices made in optimization, the precision of the coordinates, and the way perturbations propagate with depth.

---


### 281. [The Label Is Not the Disease: Recognition Delay in Diagnosis Codes and Its Cost to EHR Case Finding](https://arxiv.org/abs/2611.36648)

**<font color=#1a73e8>作者：</font>** Moonseong Jeong, Prateek Anand, Simon A. Lee 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> A condition can be present for years before its diagnosis enters the electronic health record, so machine learning models trained and evaluated on diagnosis codes may learn who is recognized rather than who has the disease. We measured this recognition delay in 186,449 UK Biobank participants whose blood was assayed at enrollment regardless of clinical need. Between 19% (diabetes) and 62% (anemia) of participants with values in the disease range had no diagnosis or treatment record, and for chronic kidney disease and anemia, recording caught up slowly. Recording was also selective, as it could be predicted from the pre-enrollment record. Anemia was recognized more often in the most deprived and in non-white participants after adjustment for severity. In case finding, the task of choosing which people without a diagnosis to test, gradient-boosting models trained on recorded diagnoses found about a quarter fewer people with disease-range values than models trained on the enrollment assays. Among anemia boosting models trained on different labels, the one that best predicted later diagnoses had the lowest AUROC for anemia-range hemoglobin at enrollment. Recorded diagnoses are therefore an incomplete and selective label for case finding, and later diagnoses are an imperfect target for evaluating it.

---


### 282. [BRIEF Parameter Analysis and the Colour Extension for Texture Classification](https://arxiv.org/abs/2611.36688)

**<font color=#1a73e8>作者：</font>** Qinhao Wu, Nora Al-Garaawi, Tim Morris  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> BRIEF is widely used in image matching and related fields. In this paper, we systematically analyse and adapt BRIEF for texture classification. BRIEF can be seen as a generalised version of Local Binary Pattern, which has achieved remarkable performance in texture classification. Based on this observation, we analyse the behaviour or BRIEF in the texture classification problem. We found that, for a fixed patch size, BRIEF achieves better classification results when the intensity tests are overloaded.
We also propose a colour extension of BRIEF, C-BRIEF. It captures texture and colour information at the same time but with a shorter histogram length than other descriptors. It achieves competitive results with FV-CNN, as shown on RoTeB. It achieved the best classification score in the CUReT, KTH-TIPS2-b, and Outex_TC12 datasets. At the same time, it is a quick and lightweight descriptor.

---


### 283. [GenAV-1.5M: Scaling In-the-Wild Audio-Visual Data for Generation](https://arxiv.org/abs/2611.36699)

**<font color=#1a73e8>作者：</font>** Saksham Singh Kushwaha, Preet Mukeshkumar Sojitra, Ahnaf Adib 等 14 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recent advances in audio-visual generation have demonstrated impressive capabilities, yet large-scale, high-quality training data with reliable audio-visual correspondence remains scarce and largely inaccessible. We introduce GenAV-1.5M, an in-the-wild dataset of 1.54 million audio-visual clips spanning 182 sound-source categories, with rich joint captions. Curating such data at scale is challenging, as audible events may lack visible sources, while speech and music can obscure meaningful audio-visual correspondence. To address these challenges, we develop a scalable, cost-effective pipeline combining zero-shot unimodal filtering, selective audio suppression, and joint audio-visual correspondence verification using open-source models. We evaluate GenAV-1.5M across video-to-audio, audio-to-video, and joint audio-visual generation. Models trained on our dataset achieve substantial improvements in generation quality, reducing Fr'echet Audio Distance from 13.85 to 7.88 for video-to-audio generation and Fr'echet Video Distance from 251.08 to 50.11 and 114.10 to 70.52 for audio-to-video and joint generation, respectively, relative to established baselines on GenAV-Test. Additional evaluations demonstrate strong performance on external benchmarks, while scaling studies and human assessments further validate the dataset's usefulness. We will release GenAV-1.5M and our curation pipeline to advance research in audio-visual generation.

---


### 284. [Revive What Pays: Evidence-Weighted Net-Gain Revival for Mini-Batch k-Means](https://arxiv.org/abs/2611.36708)

**<font color=#1a73e8>作者：</font>** Eyal Weiss  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Mini-batch k-means algorithms such as e-means periodically move rarely used centers to where they reduce the error more, a step called revival. The strongest rule so far, the cost-based revival proposed for the FAISS library, compares running estimates of the cost of removing a center and of the gain of splitting another. These estimates are precise for large, long-lived clusters and mostly noise for small or young ones, and the rule trusts them alike. We treat each move as a decision under uncertainty: a center is moved only if the predicted gain of the split it funds is more likely than not to exceed the predicted cost of its removal. Each estimate is shrunk toward the population of centers according to its evidence (Gamma-Poisson rates, empirical-Bayes cost ratios, and log-gains with a precision-weighted Paule-Mandel prior), and the decision uses posterior medians, which, unlike posterior means, give no credit to centers about which nothing is known. The rule has no tuning parameter. In a pre-registered study on 14 datasets, 34 dataset-size combinations and 20 previously unused seeds, it lowers the test error by 2.9% and the training error by 8.9% relative to cost-based revival, and by 5% and 7% with five epochs, where an earlier version based on posterior means broke down. With its decision in C++ it takes about 7% longer than cost-based revival; an automatic early end of the move phase, which stops revival once it has stopped paying, saves about 5% of the running time with five or ten epochs at a cost of at most 0.33% in error. The rule is a function of per-center statistics only and runs unchanged inside GPU e-means and o-means.

---


### 285. [Eight weeks of stealth AI persuasion has little effect on political views: A field experiment](https://arxiv.org/abs/2611.36730)

**<font color=#1a73e8>作者：</font>** Yamil R. Velez, Julian Nikolovski, Joshua L. Kalla  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Many fear that artificial intelligence chatbots could undermine democracy by persuading their users, but existing evidence comes largely from survey experiments in which participants are assigned to have overtly persuasive conversations. In a preregistered eight-week field experiment, we randomly assigned 3,160 participants to a custom-built chatbot that stealthily argued against their prior view on an economic policy whenever the topic naturally arose, an unmodified chatbot, or an unmodified chatbot followed by one overtly persuasive conversation. Eight weeks of stealth persuasion shifted attitudes by 0.034 standard deviations; one overt conversation shifted them by 0.36, equivalent to 1 and 21 percentage points on a binary policy item. Because chatbots cannot force users into overt persuasion, survey experiments likely overstate the persuasive risk AI poses to democracies.

---


### 286. [Multimodal Scaling Laws for Task & Data-Optimized Models of Visual Cortex](https://arxiv.org/abs/2611.36740)

**<font color=#1a73e8>作者：</font>** Abdulkadir Gokce, Yingtian Tang, Martin Schrimpf  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Task-optimized neural networks are the leading in-silico models of sensory cortex, yet the field lacks a unified understanding of which modeling choices drive improved brain alignment. Prior NeuroAI work is fragmented across datasets and modalities, making it difficult to determine robust scaling trends. Here, we systematically investigate the scaling laws of model-to-brain alignment across 8 neural datasets (spanning electrophysiology, fMRI, EEG, and MEG) and over 600 models with diverse architectures and pretraining configurations. We report three scaling trends: (1) Pretraining saturation: Alignment improves with pretraining compute and data scale but saturates across all recording modalities. (2) Complementary fine-tuning: Hybrid task & neural data optimization yields consistent improvements in alignment that generalize across datasets and modalities. (3) Mapping scaling: Increasing the number of neural samples to fit model-to-brain mappings yields log-linear gains with the largest impact on alignment. Finally, we propose a novel subject-shared cross-attention mapping which drastically reduces parameter count and improves alignment. Taken together, these results establish multimodal scaling laws that guide resource allocation for next-generation brain models.

---


### 287. [Learning to Bound Spill-over Effect under Structural Uncertainty](https://arxiv.org/abs/2611.36749)

**<font color=#1a73e8>作者：</font>** Yaochen Zhu, Yinhan He, Xingbo Fu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Causal inference on graphs has attracted increasing attention due to possible interactions among units. One main challenge is the spill-over effects, i.e., the influence of treatments on neighboring nodes on the target outcome. However, the observed graphs may suffer from inconsistency between local network structure and the interference mechanism, which invalidates the identifiability guarantee of existing spill-over estimators. To address the challenge, we propose learning to bound spill-over effects under local structural uncertainty, which aims to obtain optimization-based bounds for uncertain nodes over a learned feasible set of probably consistent ego-graphs. Specifically, we start by introducing a structure proposal network that maps the ego-graph of uncertain nodes to probably consistent candidate graphs, where a spill-over effect estimator is introduced to explore the upper and lower limits of the spill-over effect by traversing the feasible ego-graph space defined by the generator. The generated ego-graphs are constrained to preserve the incomplete information (closeness) and be indistinguishable from the consistent ego-graphs sampled from stable nodes (consistency), whereas the spill-over estimator is constrained to be compatible with the observed outcomes on the network (faithfulness). We formulate the above objectives as a constrained, bi-level adversarial learning framework, where an efficient and stable EM-based objective is proposed to solve the optimization problem. Experiments on both simulated and semi-simulated datasets show the effectiveness of the proposed method.

---


### 288. [Compressing Collections of Trees with Decision Equivalence](https://arxiv.org/abs/2611.36758)

**<font color=#1a73e8>作者：</font>** Hayden McTavish, Jon Donnelly, Margo Seltzer 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Decision trees with binary leaves are fundamental building blocks in classical machine learning. While individual trees can be used as strong interpretable classifiers, they frequently serve as members of large collections instead: primarily as components of powerful ensembles, but also as one of the few model classes for which the entire set of near-optimal models (the Rashomon set) can be analyzed. Both types of collections are often more complex than necessary, because there are many decision tree representations for the same decision boundary, imposing unnecessary computational costs in ensembles and complicating theoretical work on Rashomon sets. We propose methods to reduce collections of trees to a subset representing each unique decision boundary in the collection, with each tree in its sparsest equivalent form. In so doing, we improve the scalability of removing provably redundant classifiers in a Rashomon set. We also compress many shallow Adaboost ensembles by >15% of their total number of leaves, while exactly preserving the models' decisions and probability estimates on any possible observation. These methods allow practitioners to run more efficient computations over compressed collections of trees and remove arbitrary complexity when analyzing and understanding them.

---


### 289. [Label Geometry and Certified Kernel Subset Refitting](https://arxiv.org/abs/2611.36782)

**<font color=#1a73e8>作者：</font>** Yuha Song  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Kernel ridge regression refitted from selected responses need not minimize worst-case error relative to the full-response fit. A supplied ellipsoid specifies the response magnitudes allowed in different directions. Worst-case tests on subsets of one or two responses characterize exactly when the original ridge rule is optimal for every subset and query admitted by the kernel, including singular kernels. Entrywise bounds control refitting error under partial shape information, while an indistinguishability construction shows the limits of using local risk gaps without signs. Established recovery and convex-design tools yield bounds on the best subset of a given size, verified for stored matrices. A score model with bounded coefficients supplies the required response class before responses are read. Experiments on frozen text embeddings repeatedly show smaller worst-case error alongside worse realized prediction fidelity. On the 30 geometries in the primary input setting with 2,048 reference inputs, exploratory selection using geometry alone has certified worst-case error within 1.045 times the same-budget optimum. These guarantees concern the prescribed response class and fixed queries; they do not establish general predictive superiority.

---


### 290. [Geometric Decomposition of Generative Feature Shift with an Application to Classifier-Free Guidance Scheduling](https://arxiv.org/abs/2611.36791)

**<font color=#1a73e8>作者：</font>** Jihyoung Yi, Zhou Wang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Generative interventions reshape feature distributions in ways that distance alone does not capture: two image collections can lie equally far from a reference yet redistribute feature variation differently. We decompose the squared Bures-Wasserstein (BW) distance between feature second-moment operators into spectral and organizational energies. These measure displacement within and across reference eigenspaces, respectively, and sum exactly to the squared distance. For trace-one operators, we derive a lower bound on spectral energy determined by distance alone. In controlled Gaussian mixtures at comparable BW distances, coverage imbalance produces predominantly spectral displacement, while mode merging and spurious-mode addition produce predominantly organizational displacement at the tested bandwidth. On CIFAR-10, we predict whether incoming images belong to a class already present in the reference collection or to a previously absent class. At fixed replacement fractions, adding spectral allocation features to a DINOv2 baseline with BW distance, Vendi diversity, Gaussian MMD$^2$, and replacement-weighted CMMD reduces held-out Brier error by 16.6%, with only a small predictive gain at matched BW distance. Spectral share also falls as the reference contains more distinct images per class, under both fixed replacement and matched BW distance. In SDXL, tracking spectral energy above the lower bound identifies an early response to classifier-free guidance and suggests a schedule to test. With only five guided updates in each schedule, applying guidance at the start rather than the end of the middle-noise interval increases final requested-category detection from 43.9% to 68.2%. Code is available at this https URL.

---


### 291. [Physics-residual reinforcement learning for accurate multi-step temperature prediction of alkaline electrolyzers under renewable power](https://arxiv.org/abs/2611.36804)

**<font color=#1a73e8>作者：</font>** Yong-Woon Kim, Chulung Kang, Yung-Cheol Byun  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Alkaline water electrolysis is a key technology for low-emission hydrogen production from renewable electricity, and its variable-power operation requires accurate multi-step electrolyte outlet temperature prediction. Because each predicted value feeds into the next step, a predictor must minimize forecast error and limit the propagation of initial temperature-history differences. We propose physics-residual reinforcement learning (PR-RL), which adds a small reinforcement-learning residual to the state transition of a lumped alkaline electrolysis thermal balance. The residual is trained on the model's own predicted states, so each correction is evaluated by its effect on subsequent steps. A restricted feedback condition preserves the contraction of the physical transition, so initial temperature-history differences decay along the horizon. Evaluated on measured records from two alkaline electrolysis devices against five matched models, PR-RL achieves practical superiority or equivalence in short-term accuracy (mean root-mean-square error at 15 and 30 min horizons) while reducing the 120 min residual gain of an initial temperature-history difference by approximately 23-fold to over $10^{8}$-fold relative to reinforcement-learning predictors without the physical transition. These results show that forecast correction and controlled propagation of initial temperature-history differences can be achieved together in one compact model, supporting dynamic operation of renewable-powered alkaline electrolyzers.

---


### 292. [HOMER: Multi-Person Pose and Box Estimation from Dual Linear-Array Radar in Unseen Rooms](https://arxiv.org/abs/2611.36809)

**<font color=#1a73e8>作者：</font>** Haochen Chai, Qixu Zhu, Haobo Li  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Radar can watch over older people at home without a camera, but every home that installs it is a room the sensor has never seen, often shared by several people. We present HOMER, a model for multi-person pose and box estimation from two linear-array millimeter-wave radars built around two facts of the measurement. A person's echo extends half a body width plus one angular resolution cell from its center, so one person can produce several peaks; we keep one peak within this response radius and let each query search a window that shrinks from layer to layer. A camera label covers only the visible part of a person, whereas the radar senses the whole body; a readout detached from the gradient moves only the bottom edge of the box to the visible extent. On the P2S2 split of MMVR, whose test set contains one room absent from training, HOMER reaches 25.3 box AP in that room against 19.1 for REXO from the same four input frames, a difference of 6.2 with a 95% interval of [4.3, 7.8], 25.1 against 23.5 on the full split, and 16.1 pose AP in the unseen room (MMVR keypoint AP with the box area as OKS scale).

---


### 293. [ESFM: Reconstructing Unbalanced Dynamics via Reduction and Extended-Space Flow Matching](https://arxiv.org/abs/2611.36810)

**<font color=#1a73e8>作者：</font>** Ruoyu Wang, Xinyu Wang, Tiejun Li  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Biological population dynamics are often unbalanced, involving simultaneous changes in cellular states and population abundance. Existing unbalanced flow-matching methods typically rely on cone geometry-based loss formulations. While mathematically consistent, these formulations often induce biologically unfavorable state evolutions. We propose Extended Space Flow Matching (ESFM), which lifts unbalanced dynamics into conservative transport in an extended space of state and log mass. This jointly models state transitions and abundance changes as a single conservative process, enabling prescribed conditional paths to be integrated with compatible endpoint couplings and simulation-free flow matching objectives. For linear interpolation of state and log mass, ESFM admits an analytical reduction to a tractable optimal transport formulation. On synthetic and real single-cell snapshot datasets, ESFM accurately predicts both state and abundance dynamics. Extended space formulations thus offer a flexible, biologically preferred framework for unbalanced flow matching.

---


### 294. [Scout: A Game-Based Framework for Teaching Token, Energy, and Water Awareness in AI-Assisted Programming](https://arxiv.org/abs/2611.36822)

**<font color=#1a73e8>作者：</font>** Abdur R. Shahid, Ahmed Imteaj  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Programming is the largest and one of the most token-intensive uses of coding assistants, yet their interfaces conceal the tokens, energy, and water behind each request, and introductory courses do not teach this cost. Resource-awareness instruction must make these requirements understandable without discouraging productive help-seeking. This paper develops Scout, a game-based instructional framework that connects programming practice with the interpretation of resource demand. A design synthesis of self-regulated learning, formative feedback, and conjecture mapping yields six instructional principles. A formal scenario model represents complete interaction histories, separates energy from water, and preserves incomplete information. Analytical cases, based on declared teaching assumptions, establish conditions under which workflow rankings reverse, equal-energy alternatives differ in attributed water, and incomplete histories prevent defensible comparisons. A working prototype, played in one supervised sitting of an introductory programming course, implements ten missions with resource briefings, a graduated coach, five comparison challenges, evidence-labelled records, GPU-metered and token-accounted requests to a local open-weight model, and resource and control conditions. The contributions are a design rationale, a tested scenario model, an instrumented prototype, and a construct-aligned validation strategy. Empirical effectiveness remains to be established through expert appraisal and student studies.

---


### 295. [From Matching to Generation: Learning Hierarchical Semantic Motion IDs for Generative Text-to-Motion Retrieval](https://arxiv.org/abs/2611.36827)

**<font color=#1a73e8>作者：</font>** Yizhou Chen, Guangtao Lyu, Chenghao Xu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Text-to-motion retrieval aims to identify human motion sequences that match a natural language description. Existing methods primarily rely on cross-modal similarity matching in a shared embedding space, which limits deep cross-modal interaction during matching and hinders precise alignment of semantic details across modalities. Generative retrieval offers an alternative way to model relevance by enabling dynamic interaction between queries and candidate identifiers during generation, progressively refining candidate selection. However, adapting this paradigm to human motion poses two challenges: learning hierarchical semantic IDs that organize related motions while preserving fine-grained differences, and aligning ID generation with retrieval ranking. To address these challenges, we propose HiMoID, a generative framework for text-to-motion retrieval. The first stage, hierarchical semantic motion quantization, combines full-motion reconstruction with semantic prefix organization to preserve motion details and encourage semantically related motions to share prefixes. Building on this hierarchy, the second stage, retrieval-oriented semantic ID generation, uses query-conditioned branch targets and tree-structured distribution supervision to guide the generator's allocation of probability across candidate branches according to their relevance to the query. Extensive experiments on HumanML3D and KIT-ML demonstrate that HiMoID achieves state-of-the-art performance in text-to-motion retrieval.

---


### 296. [Give Me a Brake! Bridging Implicit and Explicit Energy Landscapes with Conformal Equilibrium Matching](https://arxiv.org/abs/2611.36846)

**<font color=#1a73e8>作者：</font>** Lorenzo S. Querol, Hideaki Hayashi, Hajime Nagahara  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Equilibrium matching (EqM) is a generative modeling framework that learns a single time-invariant field that vanishes at the data. It admits two parameterizations: implicit EqM, which directly predicts the field, and EqM with an explicit energy (EqM-E), which parameterizes the field as an energy's gradient. EqM-E provides the scalar energy $E$ that makes energy-based models useful, but performs worse than implicit EqM. We show that this gap stems from the symmetry of the fields representable by EqM-E, which prevents it from fully expressing the field required by the EqM objective. Based on this insight, we propose conformal EqM (CEqM), which factorizes the field as $m\nabla E$. The positive gain $m$ is predicted by adding a scalar-output head to the EqM-E network, without changing the training objective or sampler. It can be interpreted as the reciprocal of the conformal metric on the energy's Riemannian gradient, acting as a brake on gradient descent during sampling, thereby restoring the vanishing field and step-size robustness of implicit EqM. At EqM-B/4, CEqM improves FID from 60.2 (EqM-E) and 59.0 (implicit EqM) to 46.1. It stays within 1.5 FID of implicit EqM at EqM-B/2 and on CIFAR-10, and within 2.7 on CIFAR-100, while keeping the benefits of an explicit energy, such as out-of-distribution detection and energy composition.

---


### 297. [Learning Video Exposure Correction:Large-Scale Real-World Dataset and Method](https://arxiv.org/abs/2611.36853)

**<font color=#1a73e8>作者：</font>** Siru Zhang, Huiyuan Fu, Jin Liu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Exposure correction aims to enhance visual data degraded by improper exposures, thereby improving perceptual quality. While substantial progress has been achieved in single-image exposure correction, its extension to videos remains largely underexplored. Applying frame-wise correction methods to videos often results in flickering artifacts and degraded visual coherence. Progress in video exposure correction has also been hindered by the lack of a large-scale paired benchmark. To address this limitation, we introduce a real-world paired video exposure correction dataset that covers both underexposed and overexposed dynamic scenes. The dataset comprises 36K spatially aligned frame pairs acquired using a dual-camera acquisition system equipped with a beam splitter, which enables synchronized recording of ill-exposed and well-exposed videos. Based on this dataset, we develop an end-to-end dual-stream Retinex framework that jointly handles underexposure and overexposure through exposure-aware temporal modeling. To mitigate exposure-induced interference during temporal alignment, our framework aggregates the amplitude spectra of neighboring frames into a shared exposure representation while retaining phase-derived structural information for cross-frame correspondence. The framework further reinterprets residual inter-frame discrepancies as pseudo-gradient cues for inverted attention, enabling temporal fusion to preserve complementary information while suppressing unreliable content. Finally, a learned restoration module combines the disentangled reflectance and dual-stream illumination components to produce temporally consistent exposure-corrected frames. The extensive experiments based on various evaluations and user studies demonstrate the significance of our dataset and the effectiveness of our method. Our dataset and code are available at this https URL.

---


### 298. [Learning All-in-One Face Analysis Model from Unlabeled Video](https://arxiv.org/abs/2611.36855)

**<font color=#1a73e8>作者：</font>** Yuyang Sha, Pengbo Liu, Gang Luo 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> In this paper, we present an all-in-one facial analysis model called AIO-Face. Our model is designed to learn robust representations from unlabeled facial videos, which can be utilized for various downstream tasks such as facial landmark detection, face recognition, and facial action unit detection. The proposed method consists of three components: a feature disentanglement module, a target generation module, and a cycle-consistency regularization module. The feature disentanglement module, formed by two encoders, is able to distinguish between instance-specific features and instance-irrelevant features presented in the input facial videos. Subsequently, the target generation module produces new facial images through strategic feature combinations. To make our unsupervised learning approach more efficient, we incorporate cycle-consistency regularization. This component constrains the model to disentangle two distinct facial representations and provides additional supervision during model training. We conducted extensive experiments on various datasets for face alignment, face recognition, and facial action unit detection. The results show that our approach outperforms the evaluated unsupervised learning baselines and is comparable to some supervised approaches. Furthermore, we also evaluate the model's performance in face reenactments, where it surpassed several leading systems.

---


### 299. [UltimateFlow: Frame-Guided Event Optical Flow with Depth Foundation Priors](https://arxiv.org/abs/2611.36861)

**<font color=#1a73e8>作者：</font>** Chahat Deep Singh  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Event cameras capture fast motion and extreme lighting where frame cameras fail, making event-based optical flow essential for agile robots and autonomous driving. Since events vanish in static and untextured regions, recent methods fuse them with RGB frames. However, current fusion methods are only marginally better than using events alone. In this paper, we introduce UltimateFlow, which rethinks how frames should be used for event-based optical flow. Rather than fusing frame features, we utilize a frozen RGB optical flow network, built on a depth foundation model, to provide an initial flow estimate and a per-pixel reliability map. A recurrent event-based estimator, built on an event depth foundation model, then refines this estimate without requiring additional labels. UltimateFlow achieves state-of-the-art results on the DSEC optical flow benchmark, ranking first of 39 entries with an endpoint error (EPE) of 0.554.

---


### 300. [Confidently Wrong: How False Certainty Shields Against Model Inversion, and a Cheaper Alternative](https://arxiv.org/abs/2611.36871)

**<font color=#1a73e8>作者：</font>** Yuxin Zhang, Xiong Peng, Wenjie Zhu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Model inversion attacks (MIAs) reconstruct private training data from trained models, motivating a range of training-based defenses. These defenses are typically judged by how much they reduce attack accuracy, leaving open why they work and what they cost. We study these questions through the lens of out-of-distribution (OOD) confidence. We find that three representative defenses built on different principles, namely BiDO, MIDRE, and this http URL, all exhibit false certainty: they assign high confidence to natural OOD samples, such as faces of unseen individuals. Within each defense, higher OOD confidence is strongly associated with lower attack accuracy. By analyzing confidence landscapes and inversion trajectories, we show that false certainty extends high target-class confidence to regions far from the target, so the attack saturates prematurely before reaching it, and temperature-scaling interventions support this link in both directions. However, this resistance comes at a cost: the defended models confidently match unseen individuals to known identities, a reliability risk for open-set face recognition. We further identify an alternative route to inversion resistance through Input Mixup, which achieves the lowest attack accuracy in 7 of 8 settings while keeping OOD confidence at or below that of an undefended model. This demonstrates that strong inversion resistance can be achieved without incurring the OOD reliability cost associated with overconfidence-based defenses.

---


> [!TIP]
> 当前位于：**251-300**（第 6/10 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | **251-300** | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-485](./part-10.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
