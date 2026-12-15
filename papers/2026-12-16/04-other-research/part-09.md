# 📦 其他研究 | 2026年12月16日

> 本类共 **595** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**401-450**（第 9/12 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | **401-450** | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-595](./part-12.md)

---

### 401. [PanoOVM: Open-Vocabulary Object-Centric 3D Mapping from Sparse 360$^\circ$ RGB-D Observations](https://arxiv.org/abs/2612.21651)

**<font color=#1a73e8>作者：</font>** Jiaqi Yao, Zhongmiao Yan, Jingyi Xu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Open-vocabulary object-centric 3D mapping is essential for constructing flexible and queryable scene representations for robotic perception and interaction in open-world environments. Existing approaches are predominantly developed for dense pinhole RGB-D streams, in which stable object maps are obtained by aggregating highly overlapping observations. This reliance becomes problematic under sparse 360$^\circ$ RGB-D acquisition, where individual equirectangular frames provide broad scene coverage but limited inter-frame overlap. We propose PanoOVM, an open-vocabulary object-centric 3D mapping framework for sparse 360$^\circ$ RGB-D perception. The framework first generates object proposals from equirectangular RGB-D observations and subsequently incorporates them into an object-level map through a two-stage association and update strategy guided by geometric compatibility and multimodal semantic evidence. By reducing dependence on dense temporal redundancy, it maintains object-level consistency across sparsely sampled panoramic views. Experiments on public datasets demonstrate competitive mapping performance with substantially fewer observations, while improving semantic ranking quality in large-scale scenes. These results highlight the potential of sparse 360$^\circ$ RGB-D perception for efficient open-vocabulary object-centric 3D mapping.

---


### 402. [WAMU: Understanding How World Action Models Use Video Representations to Generalize](https://arxiv.org/abs/2612.21654)

**<font color=#1a73e8>作者：</font>** Lishan Yang, Ruibiao Zhu, King Hang Wong 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> World Action Models (WAMs) build on pretrained video generators to support robot control under visual distribution shifts. Yet WAMs with similar in-distribution success can differ substantially out of distribution (OOD), raising the question of whether this gap stems from the information encoded in the video stream or from how the action stream uses it. We present WAMU, a controlled study of nine WAM variants that vary in video-action coupling and pretraining while sharing the same post-trained data and training protocol. The variants span cross-attention and self-attention couplings and include models with and without robot and human video pretraining. Across variants, geometry, motion, and task semantics are similarly decodable from the video stream despite substantial differences in OOD success. Coupling ablations reveal that self-attention is sensitive to detaching action gradients from the video keys and values, while combining a shared softmax with reuse of the video expert's key and value projections raises cross-attention OOD success from 4.84% to 12.8%, approaching the 14.1% of Self-Attention. Analyses of action-to-video attention further show that models with stronger OOD performance attend more to the robot and other moving objects. These findings motivate Action Attention Dispersion (AAD), a metric computed from a single forward pass that tracks OOD success within each coupling family without requiring policy rollouts. We further validate our hypothesis through real-world experiments conducted at the conclusion of our study.

---


### 403. [Learning Which Geometric Freedoms to Release: Observation-Conditioned Parsimony for Few-Shot Homography and RPC Estimation](https://arxiv.org/abs/2612.21657)

**<font color=#1a73e8>作者：</font>** Haolong Huang, Qiyan Luo, Yingdong Pi 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> How much geometry can a few correspondences reliably constrain? We use source scenes to learn which model orders predict well beyond the observed region and how much individual coefficients typically vary. In a controlled six-point HPatches experiment, layout-conditioned selection reduces query RMSE by 0.477 normalized pixels over BIC at equal mean complexity. On unseen MegaDepth-X facades with four matches in a 15% window, selecting among similarity, affine, and projective maps cuts RMSE from 56.239 to 24.494 normalized pixels relative to a fixed projective fit. For satellite rational polynomial cameras (RPCs), we transfer one prior per direction across cities, rescaling coefficient penalties by observed spans. Sparse updates achieve 0.404 and 0.378 pixels across eight scales in Jacksonville and Omaha. Grouping high-order penalties increases RMSE by 0.055 and 0.107 pixels even after retuning. The key is to learn what a new scene cannot easily reveal from a few points: the extrapolation risk of each model or the relative cost of changing each coefficient. The observations then determine which freedoms to use.

---


### 404. [VCEBench: A Large-Scale Video-Centric Benchmark for Video Capsule Endoscopy Analysis](https://arxiv.org/abs/2612.21658)

**<font color=#1a73e8>作者：</font>** Shiyi Luo, Mingshuo Liu, Weining Shen 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> As the least invasive modality for visualizing the gastrointestinal tract, video capsule endoscopy (VCE) presents a distinctive long-video analysis problem. Clinically relevant findings are sparse and embedded within tens of thousands of frames. The scale of these examinations has kept much of VCE artificial intelligence focused on isolated-frame classification, leaving a clinically important gap between recognizing selected images and locating abnormalities throughout a complete examination. Progress is further hindered by the lack of standardized benchmarks. Existing studies often use inconsistent data partitioning, task definitions, and evaluation protocols, which limit reproducibility and meaningful comparison across methods. We introduce VCEBench, a large-scale video-centric benchmark for video capsule endoscopy analysis. VCEBench standardizes two VCE tasks: anomaly recognition and anatomical section classification. We instantiate VCEBench with 18 representative visual models spanning spatial, hybrid temporal, and spatiotemporal model families. VCEBench builds on Galar, released in 2025 and, to our knowledge, the only public full-examination VCE dataset with dense pathological annotations. However, its storage footprint of approximately 580 GB and frame-based structure impose substantial storage and I/O costs, limiting its broader adoption. We therefore develop GalarPack, an efficient storage format that reduces Galar's storage footprint to 91.13 GB and accelerates data access by 1.83-3.26x. We introduce an anomaly-distribution-aware development split and a multi-level evaluation protocol to support standardized model comparisons and clinically relevant analyses. Comprehensive experiments provide reference baselines, highlight the task-dependent effects of temporal modeling in VCE, and position VCEBench as a bridge from image-level classification to full-examination video analysis.

---


### 405. [The Dynamics of Channel Dominance in Looped Transformers](https://arxiv.org/abs/2612.21667)

**<font color=#1a73e8>作者：</font>** Tianyi Wang, Shengjie Xu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Which hidden channel holds the largest absolute activation in a sequence, and what does that peak tell us about future computation? We track channel dominance across six looped Transformer checkpoints and two feedforward controls. In Huginn, the same block reduces a channel's median peak magnitude by at least 74% on three successive passes, yet the channel loses its majority only on the first. In Parcae, blocking two contributions from the runner-up reverses all 72 wins by its competitor among 128 inputs, and restoring either contribution recovers all 72. In Ouro, we construct pairs of perturbed states that agree on the global peak and every entry in a recurrently dominant channel. Editing a single direction in the remaining coordinates lowers prediction loss relative to matched random edits in all 64 pairs four loops later, even producing opposite signs at the original target coordinate in 13 pairs.

---


### 406. [Feature Space Decoupling and Calibration Re-weighting for Cold-Start Exemplar-Free Class-Incremental Learning](https://arxiv.org/abs/2612.21668)

**<font color=#1a73e8>作者：</font>** Jeevan Thapa, Rui Li  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Exemplar-free class-incremental learning (EFCIL) must preserve previously learned classes without retaining past examples. Recent methods based on Gaussian class prototypes show promising performance. However, they face two fundamental challenges as the feature extractor evolves. One major obstacle is that new-class features tend to interfere with old-class representations. Although contrastive learning alleviates this issue in warm-start settings, applying it directly in cold-start EFCIL disrupts both old- and new-class representations. Moreover, stored old-class prototypes drift away as the feature space is updated using new-class data. To resolve these problems, we propose a unified two-stage EFCIL framework. In the first stage, we mitigate the representation disruption by decoupling the contrastive-learning space from the classification space. Specifically, we propose to apply contrastive learning in a separate embedding space while leveraging features from the old feature extractor as anchors. We further propose an old-class repulsion mechanism that enhances separation between old- and new-class features to complement the contrastive learning objective in the classification space. In the second stage, we propose a generic calibration method that derives class-specific calibrators based on estimated prototype-feature similarities. The closed-form weighted least-squares solutions effectively mitigate prototype drift without iterative optimization. In addition, we show that existing calibrators are special cases of ours. Extensive experiments across multiple benchmarks show that our proposed framework achieves state-of-the-art performance.

---


### 407. [Pencil-DEQ: Learning Equilibrium Equations for Neural Operators](https://arxiv.org/abs/2612.21686)

**<font color=#1a73e8>作者：</font>** Yongseok Kwon, Jeongwhan Choi, Jaehyeon Park 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> High-fidelity partial differential equation (PDE) simulations are often too expensive to run repeatedly, motivating neural operators as surrogate models. FNO-DEQ replaces an explicit stack of operator blocks with an equilibrium $z^\star=G_\theta(z^\star; h(x))$ computed by a nonlinear solver. FNO-DEQ learns the nonlinear transition $G_\theta$ but fixes the outer equilibrium equation at $z-G_\theta(z; h(x))=0$, coupling state retention, transition scaling, and lifted-input injection within a single FNO block. To address this, we propose Pencil-DEQ, which replaces this fixed outer equation with $Mz-SG_\theta(z;h(x))-Bh(x)=0$. The learnable channel operators $M$, $S$, and $B$ add less than $0.3\%$ to the FNO-DEQ parameter count. Across several steady-state PDE benchmarks, Pencil-DEQ achieves lower mean relative $L^2$ error than FNO-DEQ. We show how the effective coefficients determine the equilibrium equation and how residual factorization can affect finite forward and backward iterations. Matched controls test whether added transition capacity alone explains the gains. On Navier--Stokes at $\nu=0.01$, Pencil-DEQ achieves lower test error at every evaluated forward budget from 8 to 64 solver steps. Exact reduced-grid calculations validate the matrix-free local amplification estimator. At fixed weights, we observe different predictions for two residuals with the same roots under a finite solver budget.

---


### 408. [UE-Edit: Engine-Rendered High-Consistency Pairs for Instruction-Based Video Editing](https://arxiv.org/abs/2612.21694)

**<font color=#1a73e8>作者：</font>** Yangyi Cao, Yuanhang Li, Lan Chen 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Training-based instruction-guided video editing relies on paired supervision to learn the desired transformations while preserving unrelated content. However, existing data construction pipelines based on generative models may introduce unintended changes and limit the range of supported editing operations. To address these limitations, we introduce UE-Edit, a controllable data construction pipeline based on Unreal Engine. By explicitly modifying only the attributes targeted by each instruction while keeping other configurations unchanged, UE-Edit produces editing pairs with accurate visual correspondence and consistent non-target content. Its automated pipeline further enables scalable construction of UE-Edit-410K, comprising 410,445 triplets of source, instructions, and target videos across 41 UE scenes and 42 fine-grained editing types. Compared with VACE-1.3B, a representative generative model to construct paired data, UE-Edit achieves a 44.8* speedup while consuming less peak GPU memory. To bridge the appearance gap between rendered scenes and real-world videos, we propose Scene-Editing Decoupled Adaptation, which separates scene appearance modeling from shared editing capability learning. Extensive experiments demonstrate the effectiveness of our dataset and method in diverse editing tasks and their generalization to real-world videos.

---


### 409. [PhaseFormer+: A Unified Phase-Aligned View of Periodicity and Trend for Efficient Time-Series Forecasting](https://arxiv.org/abs/2612.21699)

**<font color=#1a73e8>作者：</font>** Yiming Niu, Jinliang Deng, Jingcai Guo 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Recent advances in efficient time series forecasting have largely relied on exploiting the low-dimensional structure of periodicity, with considerably less attention paid to that of trend evolution. While periodic pattern estimation and trend extrapolation pose distinct predictive problems, we show that phase alignment provides a common representation for exploiting their respective low-dimensional structures. Building on this insight, we propose PhaseFormer+, which organizes a time series along the cycle and phase dimensions, yielding phase tokens that expose periodic redundancy and a level token that captures cycle-level evolution. This representation enables a lightweight phase pathway for estimating recurring patterns and an anchored low-rank trend pathway for extrapolating evolving levels, with their complementary forecasts integrated through a learnable gate. Our theoretical analysis establishes the statistical advantages of cross-phase aggregation, characterizes the structural effects of period folding, and explains the benefits of low-rank trend estimation and the interplay between level and shape prediction in gated fusion. Evaluated against twelve baselines on nine benchmarks, PhaseFormer+ achieves the lowest average mean squared error (MSE) on all nine, using only 1/417 of the parameters and 99.9% fewer FLOPs than PatchTST on Traffic at horizon 96. Relative to PhaseFormer, PhaseFormer+ reduces MSE by 3.2% across 36 forecasting settings, with reductions of 3.6% and 3.3% in trend and periodic errors, respectively.

---


### 410. [Connecting the Dots: Turning Video Collections into Illustrated Learning Reports](https://arxiv.org/abs/2612.21700)

**<font color=#1a73e8>作者：</font>** Zhengyang Liang, Ming Li, Kun Zhu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video understanding systems answer questions about individual videos and retrieve evidence across large collections. Learning from educational collections requires coherent, illustrated resources that connect dispersed knowledge. Generating such reports presents two challenges: organizing this dispersed knowledge and recovering fine-grained visual evidence, such as boardwork and example explanations. To address these challenges, we introduce Educational Video Agent (EVA), a multimodal deep research framework with two complementary agents. The Memorizer dynamically synthesizes concepts, derivations, and examples scattered across videos into a source-linked hierarchy that serves as both a knowledge memory and an evolving report outline. Guided by this memory, the Researcher generates the report while selectively revisiting original video segments and frames to recover fine-grained visual evidence missing from the memory. To evaluate this task, we introduce Video2ReportBench, comprising 240 educational video collections with independently constructed, source-localized knowledge references and exam questions. On Video2ReportBench, EVA achieves 100.0%, 90.9%, and 73.1% overall preference over adapted STORM, AutoSurvey, and WebWeaver, respectively. Shared memory boosts knowledge coverage by +6.18 percentage points, and up to +10.36 pp on highly complementary collections, while transferring across writer models. Just-intime source inspection and visual presentation earn 64.6% and 93.9% preference over their respective ablations. Across 14 model readers, reports generated with memory improve average exam accuracy by 7.14 percentage points over reports generated without memory.

---


### 411. [Functional Evidence Routing for Retrieval-Augmented Open-Vocabulary Segmentation](https://arxiv.org/abs/2612.21705)

**<font color=#1a73e8>作者：</font>** Shoulong Liu, Weiqing Min, Guorui Sheng 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Open-vocabulary segmentation (OVS) assigns semantic labels to pixels beyond categories fixed during training. Although retrieval-based OVS improves query-specific adaptation with pixel-annotated examples, treating retrieved support as complete supervision can suppress classes visible in the query yet absent from support. Our analysis shows that query regions, retrieved examples, and pretrained text embeddings provide distinct, complementary evidence for class-level prediction. We propose Functional Evidence Routing for Segmentation (FER-Seg), which separates evidence contribution from class-level decision authority. Within this framework, regional consensus identifies support-missing classes for recovery, query-support agreement calibrates retrieved evidence, and text anchoring constrains posterior changes to preserve class identity. Based on these routed roles, FER-Seg performs a provenance-constrained posterior recomposition that transfers candidate-specific corrections while preserving noncandidate pairwise posterior ratios relative to the adapted preservation estimator before mask projection. Across five matched benchmarks, FER-Seg improves the retrieval-based baseline by 1.28-3.42 mIoU and 3.32-7.15 mAcc points; controlled analyses confirm these gains stem from provenance routing rather than added capacity or generic confidence rules.

---


### 412. [CEDAR: CUDA-Enabled Decision-Tree Algorithm for Regression](https://arxiv.org/abs/2612.21706)

**<font color=#1a73e8>作者：</font>** Cristobal Heredia Galleguillos, Yifan Li, Pedro Chumpitaz-Flores 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Mixed-integer programming (MIP) has become a powerful framework for learning optimal decision trees, yet existing MIP and branch-and-bound (B&B) formulations for regression either restrict features to binary encodings or scale poorly once continuous, large-scale data are introduced. Binarizing the features can sacrifice global optimality, whereas the one-hot encoding, which preserves it, inflates the problem size. Moreover, recent continuous-feature B&B methods remain CPU-bound and underutilize the parallel structure of subtree evaluation. We recast optimal regression-tree training as a branch-and-bound search over continuous features and propose CEDAR (CUDA-Enabled Decision-tree Algorithm for Regression), a GPU-native regression tree solver that evaluates thousands of candidate subtrees in parallel within each branch-and-bound iteration. We extend an interval bound to penalized regression and derive a relaxed MIQP lower bound for further tightening. Combined with massive parallelization across thousands of concurrent CUDA threads, these bounds prune most of the search space before any subtree is enumerated, and the GPU evaluates the survivors at a throughput unattainable by CPU-based MIP or B&B solvers. On continuous-feature benchmarks with up to 7.1 million samples, CEDAR delivers provably optimal depth-2, depth-3, and depth-4 regression trees with order-of-magnitude speedups over state-of-the-art CPU B&B baselines.

---


### 413. [Data Selection for Continual Learning: A Theoretical Analysis of Sample Scoring under Task Similarity](https://arxiv.org/abs/2612.21719)

**<font color=#1a73e8>作者：</font>** CiCi Xingyu Zheng, Zihan Zhang, Ziyan Li 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Data selection is a promising method for data-efficient learning. Previous theory of data selection has revealed algorithms and their efficiency under a stationary learning objective, yet it remains unclear how systems select data in the presence of distributional shift. We analytically study the learning performance of score-based data selection methods in a structured linear teacher-student model with a two-task continual learning setting. By analyzing the latent covariance under sample reweighting and hard sample selection, we relate each score's performance relative to uniform sampling to feature and readout similarity between tasks. We examine two representative scoring rules based on feature novelty and residual error. Selection based on feature novelty consistently improves the trade-off between learning the new task and retaining the old one, whereas the performance of residual-based selection depends on the relationship between the tasks: high-error samples help when the old and the new tasks are sufficiently aligned but increase forgetting when the outputs are not aligned between the tasks. Experiments on CIFAR-100, CUB-200, and AwA2 qualitatively support the predicted dependence on task similarity and show that hard selection can produce larger retention effects than reweighting, and nonlinear CIFAR-100 experiments show a similar score ordering. Together, these findings suggest that task relationships can guide the selection of training examples in sequential learning.

---


### 414. [What a Machine Learning Pipeline Does Not See: An Audit of the MESSENGER MDIS Image Archive and Its Specification](https://arxiv.org/abs/2612.21725)

**<font color=#1a73e8>作者：</font>** Christian Sanchez-Leon, Dongming Chen  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Machine learning studies train on scientific image archives whose values take their meaning from context held elsewhere: labels, index tables and specifications in prose. We audit the MESSENGER Mercury Dual Imaging System (MDIS) image archive as input to machine learning. The audit registers every rule-stating sentence of its two interface specifications, runs the testable ones as predicates on index rows, labels and products, and compares them with validation built automatically from its declared constraints with Great Expectations. It then measures, as a Bayes error per image and pooled across images, how much of a pixel's state only its context carries, and compares these bounds with models trained on held-out images. Of 61 predicates run, 47 hold and 14 are violated; the declared-constraint validation flags 1 of them and passes calibrated products that store subframe fill as valid data. Inside one image, the 8-bit value gives a pixel's state with a mean Bayes error of 0.35 %; pooled across images it is 6.20 %, or 2.32 % on the 148 images left after common filters. On the whole sample, trained tables and trees come within about one point of the pooled bound. A min-max 8-bit stretch that leaves the special values unmasked puts every valid pixel on one grey level in 1,127 of 1,127 calibrated products. A sample rebuilt with masks and a per-pixel context layer keeps every valid value of its sources, and we list what studies of the archive should report.

---


### 415. [On Learning Rates and Convergence of Muon via Integral Quadratic Constraints](https://arxiv.org/abs/2612.21726)

**<font color=#1a73e8>作者：</font>** Mohit Sinha  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> How large a step can Muon take when training a neural network? We study two variants with Nesterov momentum ($0 < \beta < 1$) and five Newton-Schulz iterations per update. For losses bounded below with $L$-Lipschitz gradients, we bound the largest interval of constant learning rates for which the gradient tends to zero from every starting point with zero initial momentum. Accounting for the normalization before the Newton-Schulz iterations strictly enlarges the interval guaranteed by a sector bound. Yet for $\beta$ close to one, the iterates can approach a regular polygonal orbit even at rates below the threshold for local exponential stability on a quadratic of curvature $L$. At that threshold, we use an integral quadratic constraint (IQC) on successive gradients to prove local convergence for convex losses in this class that attain their minimum and satisfy the Polyak-Lojasiewicz inequality. After $k$ Muon updates, the loss gap is $O(k^{-2})$, and a scalar example attains this order.
In a transformer, rescaling the query and key matrices can rule out a global Lipschitz bound on the gradient. How then should we choose the learning rate? Our line search uses the loss and gradient at both ends of a trial step to enforce an IQC that tracks how the gradient change affects the error in the moving average. If the loss is bounded below and its gradient is locally Lipschitz, the smallest gradient norm seen so far tends to zero and every finite accumulation point is stationary, even if the iterates are unbounded. For one bilinear classifier, every sufficiently small constant rate admits initial weights from which the gradient stays away from zero. From the same weights, however, the line search drives the loss to its infimum when each step is tested separately. To assess the cost of the search, we count the extra gradient evaluations in full-batch training of a small transformer.

---


### 416. [RefSift-GS: Reference Sifting in 3D Gaussian Splatting for Novel View Synthesis Under Challenging Illumination](https://arxiv.org/abs/2612.21736)

**<font color=#1a73e8>作者：</font>** Qinghua Zhang, Bing Li, Tong Jin 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Novel view synthesis under challenging illumination faces conflicting supervision: challenging-light observations provide incomplete or inconsistent appearance cues, whereas separately captured, pose-aligned, normally exposed references offer complementary appearance information but may contain mismatched content. Dense reference supervision can therefore imprint reference-only content, such as occluders, transient objects, or local scene changes, into the shared Gaussian representation. We formulate this problem through a latent clean-reference risk that accounts for the unknown spatial validity of reference supervision and propose RefSift-GS, which sifts reference supervision in both image and Gaussian spaces. RefSift-GS consists of two components: (1) RefGuard combines a quantile-adaptive RGB residual, semantic consistency from frozen DINOv2 features, and reference-level calibration to estimate pixel reliability; and (2) PG-Trust uses high- and low-reliability pixels identified by RefGuard as supervision seeds for per-Gaussian trust values, which are rendered into a cross-view trust field to consolidate evidence and conservatively attenuate supervision only where RefGuard remains uncertain. We use the resulting reliability to weight the pixelwise reconstruction term and construct a stop-gradient replacement target without modifying the base renderer. Experiments on LOM, Mip-NeRF360-varying, and our real-world handheld dataset RealRef-15 show that RefSift-GS outperforms input-matched dense-reference baselines under controlled and physical contamination while remaining comparable to dense supervision on clean references.

---


### 417. [Horizon-free tabular reinforcement learning is harder than contextual bandits](https://arxiv.org/abs/2612.21737)

**<font color=#1a73e8>作者：</font>** Yuanlong Chen  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We study episodic tabular reinforcement learning with $S$ states, $A$ actions, time-homogeneous transitions and returns in $[0,1]$. In this horizon-free setting the minimax regret over $K$ episodes is now known to be of order $\sqrt{SAK}$ up to logarithmic factors, and in Zhang, Ji and Du (2022) it is asked whether $O(\sqrt{SAK})$ regret is achievable, as it is for stochastic contextual bandits with $S$ contexts and $A$ arms. We answer this question in the negative. For every $C$ there are $S$ and a horizon $H$ such that, for every $A\ge2$ and all sufficiently large $K$, every learner incurs regret above $C\sqrt{SAK}$ on some instance, both in expectation and with probability at least $0.9$. An additive term depending on $(S,A,H)$ does not help either, since $K$ can be arbitrarily large. With one extra state, the same construction gives both conclusions for conditional value at risk at every fixed level $\tau$, with $C\sqrt{SAK/\tau}$ in place of $C\sqrt{SAK}$. Our instances encode a context in the time remaining in the episode, so many contexts share the same states and every observation carries feedback for all of them. The separation grows only like $\sqrt{\ln\ln\ln S}$, and the exact order of the minimax regret remains open.

---


### 418. [OS-Omni: Optimal Selection of Geometric Features for Unsupervised Omnidirectional Stereo Matching](https://arxiv.org/abs/2612.21741)

**<font color=#1a73e8>作者：</font>** Jaemyeong Lee, Eunjin Son, Nuri Kim 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> For accurate 360-degree depth estimation, omnidirectional stereo matching (OSM) with multiple fisheye cameras is widely used in applications such as robot vision and 3D reconstruction. The wide field of view of fisheye cameras provides extensive visual coverage, but also creates regions observed by multiple cameras. In these multi-view overlapping regions, a scene point visible in one camera may be occluded or poorly observed in another due to viewpoint differences, making some camera pairs unreliable for correspondence estimation. Such unreliable views not only introduce ambiguous matching cues during feature aggregation, but also produce erroneous photometric supervision in unsupervised learning. We propose OS-Omni, an unsupervised OSM framework that addresses these two issues through optimal selection of camera views. For stereo matching, OS-Omni selects geometrically favorable views and adaptively aggregates their features to suppress unreliable correspondences. For unsupervised training, it further selects reliable target views for photometric reprojection, reducing the influence of occluded or inconsistent observations. Experiments on public omnidirectional stereo benchmarks demonstrate that OS-Omni consistently outperforms existing methods, with particularly strong improvements in multi-view overlapping and occluded regions. The code is available at [URL].

---


### 419. [ChronosDet: Toward Early-Stage Rug Pull Detection via Historical Lineage Tracing](https://arxiv.org/abs/2612.21747)

**<font color=#1a73e8>作者：</font>** Yating Liu, Hao Wu, Yixin Xu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Deployment-time rug pull detection is challenging because newly deployed tokens have not yet exhibited observable on-chain behavior, leaving target-side risk evidence sparse and largely unavailable. The key challenge is therefore not training a more complex classifier, but acquiring predictive evidence before such behavior emerges. Existing code-based methods rely primarily on expert-defined rules and struggle with previously unseen rug pull patterns, while transaction-based methods require post-deployment activity and may miss the short intervention window of rapidly executed attacks. Our key insight is that predictive evidence can be recovered from historical lineages before target behavior appears, where funding relationships provide economic evidence and code reuse provides artifact evidence. We therefore formulate this task as historical lineage tracing and propose ChronosDet. Under a strict deployment-time evidence cutoff, ChronosDet uses a Historical Economic Behavior Graph (HEBG) to recover funding-side evidence and a Historical Token Fingerprint Graph (HTFG) to recover code-side evidence. A lightweight fusion module then integrates the two branches for final prediction. In experiments, ChronosDet achieves an F1-score of 93.72%, exceeding the mean F1-score of the five deployment-time baselines by 32.54 percentage points. On a challenging dataset of rug pull tokens without explicit code-level risk patterns, ChronosDet achieves an F1-score of 96.72%, compared with an average F1-score of 34.89% for competing methods. These results demonstrate the value of historical evidence recovery for deployment-time detection before target behavior becomes observable.

---


### 420. [Finite-Patch CVO for Sampling-Aware Local Point Cloud Registration](https://arxiv.org/abs/2612.21749)

**<font color=#1a73e8>作者：</font>** Qinghe Liu, Shuai Zhang, Yuhang Yan 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Point cloud registration estimates the relative pose between scans. Kernel-based methods score alignment through pairwise matching responses. Different viewpoints sample the same surface at different locations and densities, which can weaken these responses even at correct alignment. Our key insight is that the matching kernel should accommodate sampling offsets through geometry-dependent displacements of both observations. We introduce Finite-Patch CVO, representing each observation as a finite patch with locally constrained, adjustable representatives. Its displacement costs decouple normal tolerance from tangential sampling variation, while neighborhood constraints guide these shifts to reduce the influence of sampling imbalance on pose estimation. These costs define matching kernels, aggregated in a normalized bidirectional objective to balance asymmetric support between scans. A displacement-based trust-region solver optimizes this objective, controlling pose updates as support changes. Experiments on five benchmarks show 20.6% lower mean translational error on KITTI and 70.5% lower mean absolute pose error on ETH3D than the respective runners-up. Controlled tests further show reduced sensitivity to resampling and regional density changes. Our solver reduces mean objective evaluations by 38.2% relative to Gauss--Newton in the ablation study. In a KITTI 04 timing sweep, FP-CVO also achieves substantially faster pose optimization than second-order G-CVO.

---


### 421. [CLOVER: Verifying Recursive Self-Improvement in Open-Ended Question Answering](https://arxiv.org/abs/2612.21750)

**<font color=#1a73e8>作者：</font>** Zhijian Wei, Guoyi Li, Xiaoliang Shi 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Recursive self-improvement (RSI) has advanced most rapidly in settings where answers are automatically verifiable. Open-ended question answering lacks such answer keys, so evaluation cannot reliably tell whether a change genuinely repairs an error or merely redistributes it across contexts. Medical question answering makes the difficulty concrete: a model that answers correctly may abandon its answer once a user cites a senior physician, yet relayed advice is often right, so lowering deference merely trades wrongly adopted advice for wrongly rejected advice. We present CLOVER (CLOsure-VErified Recursion), a framework for making open-ended self-improvement verifiable, cumulative, and deployable without additional serving cost. In each recursive round, an autonomous research agent identifies a behavioral defect by contrasting input conditions and proposes updates from interchangeable intervention families, including weight-space edits, post-training methods, and inference-time control. Only updates that outperform the parent model are admitted, merged into the model weights, and used to seed the next round. On AuthQA, we evaluate every case under neutral, misleading, and reliable authority guidance. A single accepted edit raises held-out misleading-guidance scores by +3.79 points with zero serving overhead, while recursive composition lifts development performance from 31.57 (Guard) to 38.54 -- improving all three conditions simultaneously without sacrificing general capabilities. Beyond higher scores, these gains stem from replacing generic hedging with concrete, verifiable criteria, demonstrating clear superiority of our method.

---


### 422. [BloomField: Benchmarking Whole-Lake Chlorophyll-a Field Reconstruction from Trusted Stations and Biased Satellites](https://arxiv.org/abs/2612.21754)

**<font color=#1a73e8>作者：</font>** Ke Yu, Yu Shen, Yuwei Huang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Algal blooms degrade freshwater ecosystems and threaten drinking-water supply worldwide. Monitoring acts on chlorophyll-a (CHL), and because a bloom is a patch of water, it needs CHL resolved across the whole lake. In-situ stations carry the CHL level yet see little of the surface, while ocean-colour satellites offer clues to its shape at absolute values unreliable over turbid inland water. We introduce BloomField, a benchmark for whole-lake CHL field reconstruction in this trusted-sparse $\times$ biased-dense regime: three eutrophic lakes, two satellite products, $2.1\times10^5$ scene-station records, and about twenty methods. With no dense truth, the protocol separates station skill from agreement with satellite gradients. The second satellite is held out in the single-satellite setting and is an input in the two-satellite setting. Per-location fusion reaches dual-satellite proxy agreement up to $+0.29$. In six matched U-Net comparisons, the mean gain in GOCI gradient agreement above its permutation baseline was $+0.79$, with little change in raw Sentinel-3 correlation. The deliverable is a reconstructed field with a station-anchored risk map. In retrospective station tests, the fixed alarm met its nominal miss target on two lakes at high false-alarm rates and missed the target on the third. The protocol can help evaluate spatial reconstruction in other monitoring settings that combine sparse direct measurements with dense, biased observations.

---


### 423. [Multi-Resolution Satellite Data Processing for Contextually Relevant Land Use-Land Cover Mapping](https://arxiv.org/abs/2612.21756)

**<font color=#1a73e8>作者：</font>** Raman Kumar, Aatif Nisar Dar, Aaditeshwar Seth  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Scrub-shrub areas and rain-fed farmlands form a major share of India's semi-arid and dryland landscapes but are difficult to distinguish reliably in global land-use products derived from satellite data, such as Google's Dynamic World, because these classes have highly similar spectral signatures. The absence of large, geographically distributed, high-quality training datasets prevents current state-of-the-art global land-cover models from accurately capturing the differences and restricts their usefulness for restoration planning, agroforestry, and ecological monitoring. To address this challenge, we present a scalable pipeline that automatically identifies a diverse sample of high-resolution (1.19 m) RGB satellite map tiles from across India, applies computer-vision methods to these tiles to accurately delineate the two classes, and then uses the delineated areas to automatically create training datasets that can be used on medium-resolution (10 m) spectral satellite data to produce wall-to-wall maps. The sampling is done using a greedy information-theoretic algorithm that can be applied on a less accurate land-use product, to eventually build improved classifiers that can transform it into a more accurate end product. This strategy keeps monetary and compute costs low by acquiring and processing high-resolution imagery for only 3% of the geographic area. The methodology is fairly generic and can be adapted to improving the classification of other land-use classes too. In addition to successfully improving the accuracy of scrub-shrub and farm classes, we also show that a new class of agro-horticultural plantations can be introduced in a similar manner. Finally, we use this method to produce annual pan-India land-use maps from 2017 to 2025, used by organizations for drought monitoring and farm-stress estimation.

---


### 424. [Bridging Generation and Ranking in Graph-Edit Retrosynthesis](https://arxiv.org/abs/2612.21760)

**<font color=#1a73e8>作者：</font>** Shuyang Jiao, Xiaoyu Xing, Chengcheng Xu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Single-step retrosynthesis predicts the reactants of a target product, and these predictions guide the expansion of candidate routes in computer-aided synthesis planning. Under limited search budgets, higher-ranked predictions are typically explored earlier, making top-1 accuracy particularly relevant. Graph-edit models, an important class of retrosynthesis methods, may generate the ground-truth reactants within the beam without ranking them first, revealing a generation-ranking gap. On USPTO-50K, a reproduced Graph2Edits baseline places the ground-truth reactants within its top-10 candidates for 90.4% of reactions, but ranks them first for only 55.1%. To investigate this gap, we examine three aspects of candidate ranking: trajectory scoring, prediction stability, and the mismatch between stepwise training and beam-level decoding. Based on these analyses, we propose FoRD, a ranking-aware training-and-decoding framework for graph-edit retrosynthesis. FoRD combines length-normalized decoding with a two-view training objective built on label-smoothed supervision and Focused R-Drop. Length normalization mitigates trajectory-length bias, while label smoothing regularizes per-step action prediction. Focused R-Drop focuses cross-view consistency on high-probability actions and the ground-truth edit, reinforces the ground-truth action, applies a local margin against its strongest alternative, and aligns gold-path scores across stochastic views. Experiments on USPTO-50K demonstrate top-1 improvements across multiple retrosynthesis backbones and competitive performance in both reaction-class-unknown and reaction-class-known settings, without relying on external chemical knowledge.

---


### 425. [Diagnose Before Reporting: Anatomy-Guided Diagnostic Priors for 3D Chest CT Report Generation](https://arxiv.org/abs/2612.21761)

**<font color=#1a73e8>作者：</font>** Jiawei Chen, Yiming Shi, Pengcheng Shi 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Generated CT reports often omit clinically important findings or describe them vaguely. We address this problem with a diagnose-before-reporting pipeline that uses diagnostic priors to guide report generation. We first train an anatomy-aware 3D classifier on the CT-RATE training split, aligning anatomical regions of interest with target clinical findings to capture localized diagnostic context. The report generator is trained separately using CT volumes and reference reports. During SFT, reference diagnostic labels are converted into positive and negative diagnostic prompts, making the target clinical content explicit while the model learns to compose the report. This diagnostic-prior conditioning directs generation toward key clinical findings, with CT visual features supplying the imaging context for their description. At inference, the trained classifier predicts diagnostic categories directly from the CT volume; these predicted diagnostic priors replace the reference labels in the same prompt format and are combined with CT visual features to generate the report. For report generation on the public test set, our method achieves a Macro F1 of 0.5876, a CRG score of 0.5202, and a BLEU-Mean of 0.2791; for abnormality classification, it achieves Macro F1 scores of 0.6032 on the public test set. (Our method ranked first in the report-generation track and third in the classification track of the MICCAI 2025 Workshop VLM3D Challenge. Code and model weights are available at this https URL).

---


### 426. [Degradation-Aware HRSI-Guided DSM Super-Resolution with Bidirectional Cross-Scale Interaction and Anisotropic Diffusion](https://arxiv.org/abs/2612.21763)

**<font color=#1a73e8>作者：</font>** Zhihua Hu, Shihao Zhao, Kao Zhang 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Digital surface models (DSMs) are widely used for urban 3D reconstruction, but low-resolution DSMs (LRDSMs) often lack fine geometric details. High-resolution remote sensing imagery (HRSI) can help recover these details. However, spatially varying blur, elevation errors, and geometric information loss make HRSI-DSM fusion, cross-scale interaction, and boundary preservation difficult. To address these problems, we propose DA-GDAD, a degradation-aware HRSI-guided DSM super-resolution framework. Specifically, the Multi-Scale Geometry-Aware Degradation Estimator (MGDE) predicts scale-specific degradation maps to guide adaptive HRSI feature injection. Bidirectional Degradation-Aware Cross-Scale Interaction (BDCSI) uses adjacent-scale feature differences and degradation estimates to exchange complementary information across scales. Finally, HRSI-Calibrated Anisotropic Diffusion (HCAD) combines learned HRSI-DSM structural guidance with calibrated HRSI feature gradients to suppress local surface fluctuations while preserving elevation boundaries. Experiments on SWISS, Potsdam, and Vaihingen show RMSE reductions of 10.1%-32.0%, 5.6%-35.4%, and 10.4%-36.8%, respectively, compared with other learning-based methods. DA-GDAD also reduces building-boundary position error by 11.0% and improves elevation-profile SSIM by 10.6%. It consistently achieves the lowest RMSE under different degradation conditions.

---


### 427. [Aligning Box Coordinates with Geometry for Generative Oriented Object Detection](https://arxiv.org/abs/2612.21767)

**<font color=#1a73e8>作者：</font>** Chengfeng Liu, Haoran Zhu, Fang Xu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recent studies have explored new generative formulations of object detection based on diffusion or Flow Matching (FM), offering notable flexibility during inference. However, when extended to oriented object detection, diffusion- and FM-based detectors exhibit limited performance. We identify two issues arising from the extension. (1) During inference, iterative refinement can reduce coordinate distance yet worsen geometric alignment; (2) During training, coordinate-based losses can produce gradients that conflict with those of IoU-based or Gaussian-based losses. Both issues reflect an inconsistency between box coordinates and geometry, which we term coordinate-geometry inconsistency. In this paper, we introduce the Matrix-Log (MaLo) representation, which encodes the covariance matrices of oriented bounding boxes in log-Euclidean space to mitigate this inconsistency. By incorporating MaLo into an FM-based oriented detector, we propose MaLoFlowDet, with a Gaussian-mixture proposal prior for improved initialization. Experiments on four datasets show that MaLoFlowDet achieves competitive performance against established detectors and outperforms the evaluated diffusion- and FM-based baselines. MaLo also enables the adaptation of existing detectors for oriented object detection, demonstrating its transferability.

---


### 428. [Pull-Push Vector Quantization: Learning Every Code without Auxiliary Losses](https://arxiv.org/abs/2612.21769)

**<font color=#1a73e8>作者：</font>** Joowon Kim, Jung Hyun Lee, Joonsuk Park 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Autoregressive (AR) image generators represent images as sequences of discrete tokens produced by a vector-quantized (VQ) tokenizer. Its nearest-code assignment passes no gradient to the codebook, so training requires auxiliary codebook and commitment losses that pull codes and encoder features toward each other. However, these losses minimize a distance in the encoder space, not the reconstruction loss. We find that the codebook loss gradient is poorly aligned with its reconstruction gradient, while the commitment loss gradient opposes it for most encoder features. We propose Pull-Push Vector Quantization (PPVQ), which passes the reconstruction gradient to every code through a Gaussian kernel on its distance to the encoder feature. The gradient pulls a code toward the encoder feature when selecting that code would lower the loss and pushes it away otherwise. This pull-push gradient replaces the auxiliary losses, so PPVQ trains the whole tokenizer with the reconstruction loss alone and keeps every code in use. On ImageNet $256\times256$, replacing only the quantizer of FVQ and IBQ with PPVQ lowers rFID at every codebook size we test, and class-conditional AR models trained on PPVQ tokens reach lower gFID. When the tokenizer and the generator are trained jointly with GEAR, PPVQ lowers gFID by 18-30% relative to IBQ. Overall, PPVQ offers a way to train VQ tokenizers in which the reconstruction loss is the only training signal for every code.

---


### 429. [ADEPT: Robust Generative Depth Estimation from Any Depth Prompt](https://arxiv.org/abs/2612.21774)

**<font color=#1a73e8>作者：</font>** Kun Wang, Na Zhao  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We present Any-prompt DEPth generaTor, a pixel-space diffusion model that generates sharp metric depth from any depth prompt. Real-world applications demand robust, high-fidelity, and low-latency depth estimation from sensor-derived prompts, which vary widely in density and layout and often contain errors. Existing methods struggle to meet these demands. They either entangle the prompt with image features, leaving erroneous readings without an independent check, or enforce it as a hard constraint that propagates them into the output. Generative approaches recover finer detail, yet remain bounded by latent compression and often require iterative inference. We meet all three demands with a single conditional generator. Its conditioning path encodes the raw readings in each patch with a point-set tokenizer and verifies the resulting tokens against an image branch that never sees the prompt. With the prompt reduced to verified evidence, we generate depth rather than complete it, using a pretrained pixel-space image generator that queries an evidence memory of prompt and image features. A lightweight pixel-level refiner then restores detail lost to patchification. Single-step inference without prompt pre-filling keeps latency low. Trained solely on synthetic data, ADEPT achieves state-of-the-art zero-shot accuracy on six real-sensor benchmarks, with markedly sharper boundaries and lower latency than existing methods.

---


### 430. [Reshaping RoPE Phase of Sink Frames for Consistent Autoregressive Video Generation](https://arxiv.org/abs/2612.21777)

**<font color=#1a73e8>作者：</font>** Shuai Ma, Lei Tu, Nanxing Hu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Sink frames are introduced in autoregressive video generation models to mitigate quality degradation and maintain long-horizon consistency. However, it can also induce sink collapse, where the generated content abruptly reverts to the sink frames at certain times. Previous investigation reveals that this phenomenon is caused by multiple attention heads simultaneously assigning excessive attention to sink frames as temporal RoPE phases evolve. They apply heuristic rules to RoPE encoding to disturb head-wise attention alignment or simply fix the relative distance. However, these methods fail to solve sink collapse in a principled way, leading to incomplete collapse mitigation or worse generation quality/consistency. In this paper, we first formulate the sink-collapse mitigation as a minimax optimization problem, i.e., minimizing the maximum head-aggregated query-sink attention across time. We further have two observations which make optimization solving feasible: within each temporal component, without applying RoPE, 1) the angle between Query and Key of sink frame remains largely consistent, whether across attention heads or across time, and 2) the norms of Query vary little across time. Moreover, we find that a small set of high-frequency temporal RoPE components dominates sink collapse and repeating the lowest temporal frequency within the remaining temporal RoPE components helps improve consistency. Thus, we propose "RePhase RoPE", which consists of two operations to RoPE: 1) for high-frequency components, we construct head-wise offsets to reshape RoPE phase of Keys from each head to realize the optimum of the constructed minimax objective; 2) for low-frequency components, we apply frequency repetition. Extensive experiments show that our method eliminates sink collapse while improving generation quality/consistency, outperforming previous state-of-the-art methods.

---


### 431. [Optuna GPSampler: Fast yet High-Performing Gaussian Process-Based Bayesian Optimization](https://arxiv.org/abs/2612.21793)

**<font color=#1a73e8>作者：</font>** Shuhei Watanabe, Kaito Baba, Eri Sawada 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Gaussian process-based Bayesian optimization (GPBO) is a widely used approach to expensive black-box optimization (BBO). Although Optuna is broadly adopted for BBO, its native BO functionality has historically centered on the tree-structured Parzen estimator. We introduce GPSampler, a GPBO sampler stable since Optuna 5.0 that supports single- and multi-objective optimization, outcome constraints, and batch suggestion. GPSampler follows a convention-over-configuration (CoC) design where Optuna provides a fixed GPBO pipeline while OptunaHub offers configurable alternatives. This design eliminates dependencies on GP and GPBO frameworks, enabling implementation-level optimization tailored to the fixed pipeline and keeping Optuna's maintenance surface small. Experiments on representative problems show 10--100x speedups over a conventional GPBO pipeline while retaining competitive performance under their respective default configurations.

---


### 432. [Scaling Inverse Design with Graph Energy Minimization](https://arxiv.org/abs/2612.21795)

**<font color=#1a73e8>作者：</font>** Yu Yao, Yilun Du  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Inverse design, where input variables are optimized to achieve a desired objective, is a fundamental problem across science and engineering. Modern approaches increasingly rely on learned surrogate models to enable efficient optimization, yet their performance can degrade when optimization drives candidate designs beyond the training distribution, particularly as the size and complexity of the design problem increase. We introduce Graph Energy Minimization (GEM), a framework for generalizable inverse design based on learning reusable energy representations rather than a monolithic forward mapping from problem instances to solutions. During training, GEM learns energy functions representing reusable relations from smaller, tractable structures. At inference time, these learned relations are composed according to the structure of a new problem, constructing an energy landscape over problems that contain more entities and unseen topology without retraining. New design objectives can be incorporated directly into this landscape, and solutions are obtained by minimizing the composed energy landscape. This formulation turns generalization from extrapolating a learned surrogate to recomposing learned knowledge over new structures. Through extensive experiments with out-of-distribution topology, scale, and constitution, we demonstrate the efficacy of GEM across various structural generalization scenarios.

---


### 433. [SpyroCloud: SE(3) Object Pose Distribution Estimation in Point Clouds](https://arxiv.org/abs/2612.21799)

**<font color=#1a73e8>作者：</font>** Frederik Hagelskjær, Dirk Kraft, Thorbjørn Mosekjær Iversen  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> In this paper, we present, to the best of our knowledge, the first learning-based method for hierarchical grid-based estimation of full SE(3) pose distributions directly from point clouds. Pose distributions are very important for reliable robotics, as they ensure predictable behavior in object handling. This method complements existing methods that use RGB data by extending the modality to point clouds. Specifically, we use the framework of the RGB-based method SpyroPose, but adapt it to point cloud data by introducing a transformer-based backbone, a voxel lookup table, and an adapted MLP head structure. Our method is compared with SpyroPose, and, interestingly, the two methods show different strong points. This demonstrates the importance of different modalities. Source code is available at this https URL

---


### 434. [Revise, Replan, Remember: An Agentic Harness for Self-Improving Long-Form Audiovisual Storytelling](https://arxiv.org/abs/2612.21802)

**<font color=#1a73e8>作者：</font>** Chen Zhao, Yahui Zhao, Hongyu Li 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Long-form audiovisual storytelling requires generated shots to convey the actions and dialogue that later events depend on. When a shot omits such information, the agent must decide how to revise the current shot and whether to adapt the remaining story plan. We present \method, an agentic harness that coordinates these decisions through \emph{Revise, Replan, and Remember}. \revise uses audiovisual feedback to revise and regenerate the current shot within a bounded budget. \replan uses the selected audiovisual sequence and its feedback to update the remaining screenplay, shot sequence, timing, and assets while preserving committed shots and respecting the source story's causal structure and creative intent. A shared hierarchical critique interface separates observation of generated media from assessment against production requirements, combining visual evidence, speech verification, and audiovisual consistency checks. \remember records production context, feedback, interventions, and observed outcomes, and retrieves relevant records to guide later revision and replanning within the same story. Together, these operations enable self-improvement during production with fixed generation models. We evaluate \method on our newly constructed LAVStoryBench, demonstrating its effectiveness in improving narrative coherence, audiovisual consistency, and story fidelity in long-form audiovisual storytelling.

---


### 435. [A Literature-Derived, Process-Resolved Dataset of Steel Mechanical Properties with per-Value Provenance](https://arxiv.org/abs/2612.21805)

**<font color=#1a73e8>作者：</font>** Daria Taniushkina, Alexander Kozhukhov, Sofya Savelyeva 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Data-driven design of steels depends on the link between chemical composition, processing and the resulting mechanical properties, yet openly reusable data resolving this link for individual material states are scarce. We present a dataset of 7,341 steel material states compiled from 945 open-access (CC~BY~4.0) articles published in Metals between 2015 and 2026. The dataset contains 18,663 printed values of nine mechanical properties. Every value is linked to its source DOI, its location in the article and a verbatim text fragment, and is classified by provenance (measured in the source study, cited from prior work, supplier certificate or specification requirement). Each state carries its reported composition, the type of composition information and its heat-treatment history. Values were extracted with a schema-constrained, agent-based pipeline and validated by independent re-checking against the source PDFs (3.7% error, 95% CI 3.0--4.5%, n=2,414), by a blind re-extraction with a different model (93.8% of production values reproduced) and by physical-consistency checks.

---


### 436. [Countering Unauthorized Inpainting: Generating Unlearnable Examples Against Personalized Diffusion Inpainting](https://arxiv.org/abs/2612.21817)

**<font color=#1a73e8>作者：</font>** Xianlong Wang, Zeyu Ye, Shijia Zhou 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Diffusion inpainting enables localized image reconstruction, while personalized fine-tuning allows binding a specific subject from a few reference images. Their combination introduces a new privacy risk, where an adversary exploits public personal images to synthesize content within malicious local scenes. Despite existing defenses add imperceptible perturbations to benign images, they are limited because inference-stage defenses mainly disrupt individual editing outputs, while global text-to-image (T2I) protection overlooks the localized mask learning. To address this, we propose DIAMOND, an unlearnable example (UE) generation framework, which misaligns latent encoding, dual-denoising anchors, and attention grounding in personalized diffusion inpainting. Furthermore, we design a curriculum stochastic mask adaptation strategy that enhances the performance of UEs in varied masks. Extensive experiments verify that DIAMOND outperforms 10 SOTA baselines, improving the overall score by 54.0% to 82.7%.

---


### 437. [Terminal and Periodic Extrapolation in Gradient Descent](https://arxiv.org/abs/2612.21818)

**<font color=#1a73e8>作者：</font>** Kang Liu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Gradient evaluations often dominate the computational cost of first-order optimization. A simple way to make further progress without additional evaluations is to extrapolate along the displacement accumulated over several gradient descent (GD) steps. We study how much this free step is worth and how its value depends on when it is taken. For smooth convex objectives, we measure the gain by the number of additional steps ordinary GD would need to match the worst-case gradient norm guarantee. We show that the optimal gain from extrapolating once along the full displacement vanishes in two or more dimensions as the gradient budget grows. Even deterministic postprocessing of the entire GD trajectory can guarantee only a bounded gain. Extrapolating during the run, however, changes where subsequent gradients are evaluated. We establish conditions under which the gains from successive extrapolations add exactly, eventually surpassing the limits of postprocessing. This leads to a periodic extrapolation algorithm that provably improves upon GD at the same step size without prior knowledge of the gradient budget.

---


### 438. [Continuous-Time Reinforcement Learning for Delayed Dynamical Systems](https://arxiv.org/abs/2612.21823)

**<font color=#1a73e8>作者：</font>** R{é}my Hosseinkhan-Boucher, Joachim Jobard, Lionel Mathelin 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Time delays are common in many fields, such as epidemiology, physiology, and population dynamics, where they make the system evolution non-Markovian. The optimal control of this type of dynamics no longer depends on the instantaneous state alone, but rather on the state's history over a finite interval. This study develops a well-founded approach to continuous-time reinforcement learning for non-Markovian control. The central result is a theorem characterising the greedy control from a learned value function for any history encoding, recovering a classical Markovian rule as a special case. This applies to both path-signature and raw-window encodings. Because this characterisation is independent of the representation, three continuous-time algorithms (value-gradient, actor-critic, and policy-gradient) approximate this control by different mechanisms. On the two delay systems, the signature encoding lowers the control cost relative to the instantaneous state under all three algorithms. The signature representation further benefits from a dimension that is independent of the history length.

---


### 439. [Diagonal State Space Models Are Rational Dictionaries: Closed-Form Orthogonalization Removes Kernel-Bank Collapse](https://arxiv.org/abs/2612.21828)

**<font color=#1a73e8>作者：</font>** Xiao Liu, Jiaxiang Liu, Junbin Gao 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> A diagonal state space model (SSM) builds its convolution kernel from damped complex exponentials. Under the generating-function isometry, we show each normalized mode is exactly a Szegő reproducing kernel of the Hardy space $H^2(\mathbb D)$, so the kernel bank is a rational dictionary. This exposes \emph{kernel-bank collapse}: under an entropy-based effective rank, a ring-initialized $64$-mode bank has Gram effective rank about five, and the effective-rank fraction decreases as the state size grows. Training does not reliably repair this geometry, and the instantaneous pole banks of released Mamba-1 checkpoints have only $9$--$12\%$ effective rank under this diagnostic. The Gram spectrum, together with the target projection, predicts finite-budget error for fixed-pole linear readouts. We propose TM-SSM, which constructs the Takenaka--Malmquist (TM) orthonormal system from the same ordered poles and their multiplicities. For distinct poles it is an exact basis change within the raw Szegő span; at repeated poles it gives the canonical generalized-kernel continuation. TM-SSM adds no learned parameters, is differentiable in the poles, is exactly orthonormal in the infinite-horizon $H^2(\mathbb D)$ sense, and admits a stable $O(N)$ recurrence. On controlled identification it reduces normalized root-mean-square error from $0.763$ to about $0.001$. Across image, speech, text, and time-series benchmarks, TM-SSM reduces initialization sensitivity and complements optimizer preconditioning, though the repair is regime-dependent and can remove useful regularization on data-limited tasks. A two-run screening heuristic matches six non-abstaining cases used during its development, but only one of two subsequently tested tasks.

---


### 440. [Learning Sample-Specific View Reliability for Multi-View Clustering under View Imbalance](https://arxiv.org/abs/2612.21832)

**<font color=#1a73e8>作者：</font>** Zhihan Peng, Honglin Liu, Mouxing Yang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Multi-view clustering commonly assumes that each view provides consistent evidence across all samples. However, even when all views are complete and correctly aligned, the reliability of a view may vary substantially from one sample to another, leading to sample-specific view imbalance. To address this problem, we propose LSVR, a deep multi-view clustering framework that estimates sample-specific view reliability from local neighborhood structures. A neighborhood inconsistent with the other views may reflect either unreliable structure or useful view-specific information. To distinguish these two cases, LSVR evaluates each sample-view neighborhood through i) inter-view verifiability, which measures its support from the remaining views, and ii) intra-view specificity, which characterizes information in the current view that is not captured by the others. These complementary measures jointly determine sample-specific view weights for constructing a fused graph, whose high-confidence neighbors provide structural supervision for refining view-specific representations. Experiments on four synthetically corrupted and three real-world multi-view datasets demonstrate the superior performance of LSVR against eight competing methods. The code is available at this https URL.

---


### 441. [Many Views, but When? Fusing Echocardiography Views During or After Pretraining](https://arxiv.org/abs/2612.21841)

**<font color=#1a73e8>作者：</font>** Simon Böhi, Andrea Agostini, Max Krähenmann 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Cardiovascular diseases are the leading cause of death worldwide, and echocardiography is a cornerstone of their diagnosis. An echocardiography study consists of many videos that show the same heart from different views. In clinical practice, many diagnoses rely on the combined information of multiple views. Foundation models are now the state of the art for analysing these videos. However, they are pretrained on single images or videos. The views of a study are combined only later, when the model is adapted to a downstream task. Whether the views should be fused already during pretraining remains largely unexplored. To answer this, we propose $\textbf{LA}$VideoMAE, a masked video autoencoder that fuses the videos of a study already during pretraining. As a single-view counterpart, we pretrain VideoMAE$^+$, which differs only in the cross-view fusion. We compare fusion during pretraining with two common alternatives: fusing the views in a prediction head, and averaging per-video predictions at test time. We evaluate both models on MIMIC-IV-Echo, EchoNet-Pediatric and CAMUS. Pretrained only on public data, both outperform existing echocardiography foundation models when the prediction head can use all patch-level embeddings of all videos. In this setting, $\textbf{LA}$VideoMAE performs on par with or better than VideoMAE$^+$. Its main benefit lies in the single summary embedding (CLS token) that the encoder outputs per video, which becomes study-aware. For future echocardiography foundation models, we therefore recommend pretraining across the views of a study. At the same pretraining budget, it costs no accuracy and yields compact, study-aware embeddings that can be reused across tasks.

---


### 442. [Benchmarking Hybrid Signatures: Resource Costs, Security Applicability, and Deployment Trade-offs](https://arxiv.org/abs/2612.21855)

**<font color=#1a73e8>作者：</font>** Mengqi Feng, Runze Zhao, Fanqi Kong 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> A sufficiently powerful quantum computer would undermine the assumptions behind widely deployed RSA and elliptic-curve signatures, motivating a transition to post-quantum authentication. Hybrid signatures support this transition by com?bining traditional and post-quantum components. The way they are combined affects both the security guarantees and the cost of signing and verification. We benchmark 19 configurations of concatenation, nesting, and fusion across six component pairings and five message lengths. We measure CPU time and encoded lengths and compare the requirements of five deployment cases with the guarantees of the tested constructions. Averaged over the five message lengths, strong nesting had a higher combined CPU cost than concatenation in all six pairings, with the same encoded key and signature lengths. Fusion shortened signatures by 32 bytes in four pairings, and its timing depended on how the components were bound and what input each processed. The case analysis shows how the security requirements change when a deployment authorizes a distinct signed object, shares a component key, or retains a legacy verification path.

---


### 443. [Dual-Coordinate Temporal Evidence Calibration for Multivariate Time-Series Anomaly Detection](https://arxiv.org/abs/2612.21861)

**<font color=#1a73e8>作者：</font>** Keyu Shen, Ying Fu, Ziliang Wang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Forecasting-based methods for multivariate time-series anomaly detection commonly use prediction errors as anomaly evidence, relying on anomalous segments to produce large prediction errors. However, when the overall adjacent variation of a time series is weak or some local segments exhibit weak adjacent variation, the model may still produce small prediction errors even when these segments are anomalous, causing them to be misclassified as normal. To address these limitations, we propose DTEC, a Dual-Coordinate Temporal Evidence Calibration framework. To account for variations in the effectiveness of prediction errors as anomaly evidence under different levels of overall adjacent variation, DTEC maps prediction error deviations from the training error distribution to a predictive coordinate and calibrates it according to the overall adjacent variation, reducing the influence of prediction error evidence when this variation is weak. Beyond calibrating prediction error evidence using the overall adjacent variation of the training data, DTEC further compares local adjacent variation with the corresponding training distributions at multiple temporal scales, maps the extent of its downward deviation to a motion coordinate, and combines this coordinate with the predictive coordinate to form a dual-coordinate representation. Based on this dual-coordinate representation, DTEC models each window as an empirical distribution of patch-level dual-coordinate points to preserve within-window heterogeneity of localized deviations and the joint pattern of the two evidence types, and uses the transport cost from this distribution to a Wasserstein barycenter learned from the training windows as the anomaly score. Extensive experiments on TSB-AD-M show that DTEC achieves the best overall performance, improving VUS-PR by 18.6% over the strongest baseline while remaining lightweight.

---


### 444. [RACE: Refresh-Anchored Cache for Diffusion Acceleration](https://arxiv.org/abs/2612.21869)

**<font color=#1a73e8>作者：</font>** Yu He, Haoyang Tong, Fang Li 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Flow matching methods have made advanced progress in image and video generation, yet their iterative sampling remains computationally expensive. Cache-based acceleration explores computational redundancy and approximates velocity in certain skipped steps. However, velocity approximation errors accumulate through sampler updates, resulting in the perturbed state for velocity prediction in cache refresh. To improve velocity prediction in cache refresh, the state displacement in the preceding updates should be adjusted. Moreover, we propose that the distribution of state and velocity updates is related along local generation trajectory. This distribution constraint can be easily applied on the estimation of velocity at reuse steps. Building on these insights, we propose RACE(Refresh-Anchored Cache), a training-free framework that combines state-guided velocity extrapolation with refresh-anchored integral correction. RACE uses the evolving state to guide velocity prediction and refresh-endpoint errors to compensate for state deviations accumulated during reuse steps. Each refresh step thus serves as an anchor both for subsequent velocity approximation and preceding state correction. RACE is compatible with existing cache schedulers and requires no additional network computation or hyper-parameters tuning. Extensive experiments on FLUX.1-dev, Wan 2.1, HunyuanVideo, and MiniMax-H3 demonstrate that RACE achieves state-of-the-art latency-fidelity trade-offs. Code is available at this https URL .

---


### 445. [Beyond Concatenation: Cross-Modal Attention with Gated Fusion and Transformer Encoders for Urdu Multimodal Hate Speech Detection](https://arxiv.org/abs/2612.21877)

**<font color=#1a73e8>作者：</font>** Saqib Hussain Bangash, Tila Muhammad, Muhammad Haris Imran 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Hate speech in low resource languages often hides inside memes, where a short text and an image only turn abusive together. Saddozai et al. built a detector for Urdu tweets on MMHS11K using BiLSTMs for the tweet and image text and EfficientNetB1 for the image, joined by concatenation, and reported 81.5% accuracy for Urdu and 75.3% for English. We study that system along three lines. First, we replace concatenation with cross-modal attention and gated fusion, which weights the three sources for each sample and switches off the image text source when it is missing, as it is in 72.7% of the data. Second, following the authors' future work, we replace the encoders with XLM-RoBERTa for both text sources and a Vision Transformer for the image. Third, we compare early, intermediate, and late fusion on the same encoders, split, and seeds. On the original encoders, our fusion and concatenation are tied within noise over three seeds (80.20% and 80.32%). With Transformer encoders, early fusion reaches 87.73% +/- 0.44, intermediate fusion drops to 81.86% +/- 3.84, and late fusion reaches 87.95% averaged over three training seeds, 6.45 points above the baseline paper. The same late fusion system on the English translation columns reaches 87.30% +/- 0.39, 12.00 points above the baseline English result. The gains come mainly from the encoders and decision level fusion, not from the early fusion rule alone. We report all comparisons, including significance tests and the negative intermediate fusion result.

---


### 446. [Importance is not influence: separating what matters from what is favourable in explainable AI](https://arxiv.org/abs/2612.21883)

**<font color=#1a73e8>作者：</font>** Kary Främling  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Explainable AI (XAI) methods are increasingly required for ensuring that AI systems are considered trustworthy. Yet the dominant XAI paradigm -additive feature attribution (AFA) - conflates two distinct notions: how much a feature matters in a given context, and whether its current value is favourable or unfavourable. SHAP, the leading AFA method, assigns near-zero attributions to critically important features whenever their values are close to the implicit reference against which SHAP measures them. This happens frequently, as shown on credit-scoring and house-price benchmarks. Contextual Importance and Utility (CIU), a framework grounded in Multi-Attribute Utility Theory, keeps importance and utility apart as bounded, interpretable quantities. SHAP values are influence values, from which neither can be recovered. From a single definition, CIU addresses five central explanation questions identified in human-centred XAI research: why, why not, what if, how to and why A rather than B.

---


### 447. [What Repeats Is Heritable: Finding Latent Phenotypes in Image Embeddings of Replicated Field Trials](https://arxiv.org/abs/2612.21888)

**<font color=#1a73e8>作者：</font>** Mike Boss, Michele Volpi, Lukas Roth  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Phenotyping platforms image crop genotypes every few days, but only a few predefined traits reach breeding. Image embeddings could serve as label-free latent phenotypes, but weather, light and growth stage dominate their variance. Our key insight is that in multi-environment trials, embedding directions along which genotypes correlate across seasons or sites isolate a heritable subspace. Their correlation on unseen genotypes and a held-out year ranks encoders without trait labels or genetic markers, in line with how well withheld markers predict genotype scores. A genome-wide association study of the directions over seasonal windows recovers planted effects and dates the genomic regions it finds. Across 34 frozen encoders on wheat, DINOv2 and DINOv3 lead most other families, and all but one detect a region near a gene for spikelet number, a trait the phenotyping platform never measures. In-domain training does not beat DINO encoders overall but captures wax-associated regions better and the spikelet-number region worse.

---


### 448. [CORVOLUTION: Neural Cortical Surface Evolution](https://arxiv.org/abs/2612.21889)

**<font color=#1a73e8>作者：</font>** Aakash Saboo, Diana Aldana Moreno, Kaili Liang 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Modeling subject-specific growth and folding of human cortical surfaces is both clinically vital and computationally challenging. The mechanics of brain folding reflect underlying cellular and molecular processes that lay the foundation for complex cognition; when these processes go wrong, they manifest at the macroscale as shape perturbations, where the severity of malformation strongly predicts later cognitive impairment. Predicting the early signs of cortical malformation from fetal and neonatal brain scans is difficult due to high natural variability in human folding, combined with the cost and logistical challenges of acquiring repeated high-resolution images to map individualized trajectories. To address this, we propose a physics-informed Neural ODE framework for reconstructing normal subject-specific cortical folding trajectories using only two anchor samples. To ensure the model learns mechanically plausible trajectories, we regularize solutions using physics-informed losses and population data-based priors. Results show that our method is able to recover intermediate points in the trajectory while following known cortical folding trends.

---


### 449. [GeoShape: Remote Sensing Image Generation with Target Shape and Shadow Consistency](https://arxiv.org/abs/2612.21923)

**<font color=#1a73e8>作者：</font>** Xiao Ling, Yuxin Zhu, Qinghong Sheng 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Layout-conditioned remote sensing image generation synthesizes scenes with specified object categories, locations, and orientations, requiring consistency in both object shape and surrounding shadows. Geometry determines object form, whereas shadows connect objects to their backgrounds and provide visual cues for recognition and spatial structure perception. However, existing methods primarily rely on bounding boxes, which lack category-specific contour details and can lead to distorted shapes and blurred boundaries. Boxes also inadequately describe cast shadows governed by illumination and three-dimensional structure, limiting spatial consistency between objects and shadows. We propose GeoShape, a shape- and shadow-conditioned diffusion framework that converts object geometry and shadow attenuation into layout-driven generation conditions. The geometric branch learns shape knowledge from training pseudo masks through a shape codebook to construct fine-grained shape priors. The shadow branch predicts soft shadow and illumination attenuation maps through teacher decomposition and distillation without shadow annotations, constraining local light--dark relationships around objects. The two conditions are fused to guide diffusion generation at multiple scales. Inference requires only rotated boxes and category labels. Across DIOR-R, DOTA, and HRSC, GeoShape reduces FID by an average of 6.60 relative to the best external baseline on each dataset. Augmentation with generated samples improves downstream mAP$_{50:95}$ by an average of 3.05 percentage points.

---


### 450. [Explainability-Guided Diversity for Unsupervised Anomaly Detection Ensembles](https://arxiv.org/abs/2612.21927)

**<font color=#1a73e8>作者：</font>** Jordan Levy, Paul Saves, Moncef Garouani 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Diversity in ensembles of Unsupervised Anomaly Detection (UAD) remains challenging due to the absence of ground-truth labels. While combining complementary detectors improves ensemble performance, maximizing diversity blindly fails when weak detectors are present. In this work, we conduct an analytical study of explanation-based ensemble diversity in UAD, shifting diversity evaluation from 1-dimensional anomaly scores to internal feature attributions and marginal effects. Across a benchmark of 80 selected datasets (23 real-world and 57 synthetic variants spanning 4 anomaly types, between 3 and 166 dimensions) and 14 diverse UAD models, we evaluate 8 diversity metrics derived from local (KernelSHAP, LIME) and global (ALE, PD) explainers against conventional output-based baselines. Comparing purely unsupervised raw correlations with performance-controlled partial correlations yields three core findings. First, when individual performance is unknown, accurate detectors converge while failing detectors diverge arbitrarily, creating a minority-error trap that causes output baselines to fail on nearly 75% of datasets, whereas explainability metrics remain far more resilient. Second, once individual performance is controlled via partial correlation, all metrics achieve significant positive complementarity; whereas output baselines remain unstable across datasets, global ALE and local SHAP provide far greater regularity (exceeding 80% positive datasets for ALE with nearly half the standard deviation), with D ALE Pearson ranking in the top statistical clique. Third, ALE outperforms PD and SHAP outperforms LIME, while rank-based NDCG metrics better resist high-dimensional dilution (d > 10). Together, these findings identify global ALE and rank-based SHAP as reliable complementarity signals for future ensemble selectors pairing XAI diversity with unsupervised performance estimation.

---


> [!TIP]
> 当前位于：**401-450**（第 9/12 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | **401-450** | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-595](./part-12.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
