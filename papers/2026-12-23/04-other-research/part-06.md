# 📦 其他研究 | 2026年12月23日

> 本类共 **655** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**251-300**（第 6/14 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | **251-300** | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-600](./part-12.md) | [601-650](./part-13.md) | [651-655](./part-14.md)

---

### 251. [Spatially-Localized Implicit Manifold for Manufacturable Shape Optimization](https://arxiv.org/abs/2612.32801)

**<font color=#1a73e8>作者：</font>** Yongmin Kwon, Namwoo Kang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Design for manufacturability requires manufacturing constraints early in design, but most generative design methods control a shape through a single global latent vector, which couples all regions. This study presents a spatially-localized implicit manifold for manufacturable shape optimization. Latent vectors on a spatial grid are interpolated so that each region of the decoded signed distance field has its own design variables; the grid adds design freedom to a pretrained decoder without retraining, and the optimization changes the regions that require it. Manufacturing rules, which are detected by non-differentiable geometric checks, are converted into interchangeable, differentiable penalty modules that act on the field directly or, through the implicit function theorem, on the extracted mesh, so that manufacturability and structural performance are optimized together by gradient descent. The shape model is learned from jet-engine brackets generated without regard to manufacturing, few of which are machinable as they are. Explicit manufacturing guidance nevertheless steers this prior toward designs that are manufacturable by three-axis machining and keep their assembly interfaces, a form of semantic extrapolation beyond the training data; on 150 brackets, the latent grid raised the fraction of such designs from 50.0% to 62.7%. Because the modules are independent of the shape prior, replacing them extends the framework to additive manufacturing, where the latent grid likewise increased the fraction of feasible designs with a largely reduced geometric support measure. Finite element analysis and a tool-path simulation verified the designs, and a slicer confirmed the reduction of the support volume.

---


### 252. [ISL-Connect: A Large-Scale Real-World Indian Sign Language Dataset Collected from Deaf Signers](https://arxiv.org/abs/2612.32802)

**<font color=#1a73e8>作者：</font>** Sudhamsu Mouli, Nithin Raj K, Ananay Gupta 等 17 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Large-scale video datasets that capture real-world variability across users and environments are essential for building robust sign language recognition systems, particularly for mobile applications used on the move. However, large-scale datasets for Indian Sign Language (ISL) remain limited, especially in free-living conditions. To address this gap, we introduce ISL-Connect, a large-scale video dataset of isolated ISL words collected from 15 Deaf signers using commodity tablets in unconstrained environments. It comprises over 86,000 videos spanning 500 concepts (approximately 174 repetitions per concept), capturing variability in backgrounds, lighting conditions, and signing styles. We benchmark three recognition pipelines, PopSign ASL v1.0, MASA and an I3D-based model, under signer-dependent and leave-one-signer-out settings across 489 classes, obtained by merging synonyms and homonyms within the 500-concept vocabulary. Under leave-one-signer-out evaluation, they reach Top-1 accuracies of 90.53%, 86.63%, and 88.02%, respectively. We also analyze signer count, vocabulary size, frame rate, error sources, and transfer to other ISL datasets. Trained on ISL-Connect, a model achieves 62.89% and 72.87% Top-1 accuracy on INCLUDE and FDMSE-ISL datasets for signs with matching forms across datasets. ISL-Connect provides a sign language recognition benchmark for ubiquitous computing and accessibility applications and is released under a CC-BY 4.0 license.

---


### 253. [GEMS: Geometry-Enhanced Modeling and Sampling for HOI Video Generation](https://arxiv.org/abs/2612.32805)

**<font color=#1a73e8>作者：</font>** Zhongyi Cai, Zhanbo Huang, Yu Kong  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Generating physically plausible hand-object interaction (HOI) videos is important for embodied applications, yet remains challenging when hands and objects undergo sustained contact, motion, and occlusion. Such interactions call for a holistic understanding of the physical world, with persistent entities whose shape, articulation, and motion remain coherent through contact and occlusion. However, the RGB latent-space prediction objectives used in existing methods do not explicitly enforce the physical validity of entity shapes and their changes over time. We bridge this gap with Geometry-Enhanced Modeling and Sampling (GEMS), a method that incorporates explicit geometric constraints into video denoising. Specifically, we learn an instance-conditioned mapping from video latents to paired masks and structured 3D meshes, enabling explicit geometric assessment during denoising. The mapping provides geometric supervision during model training and guides early trajectory selection during generation. This promotes coherent 3D structure in RGB generation and enables geometric assessment of intermediate predictions before RGB decoding. Extensive experiments on four datasets, covering both seen and unseen domains, validate that GEMS improves physical plausibility in geometry and motion. A separately trained variant demonstrates our approach's extensibility to allocentric full-body human-object interactions.

---


### 254. [VIOLIN: Variational Perturbation Exploration with Latent Diffusion for Graph Out-of-Distribution Detection](https://arxiv.org/abs/2612.32815)

**<font color=#1a73e8>作者：</font>** Chenyu Wang, Xuanting Fan, Qi Zhang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In this work, we study graph out-of-distribution (OOD) detection, which aims to detect test graphs that differ from the training distribution. Previous approaches typically learn graph representations via graph neural networks (GNNs) for producing OOD scores. Despite the progress, the performance of existing approaches remains unsatisfactory due to data scarcity of in-distribution (ID) graphs and information loss during compact representation learning. Towards this end, we propose a novel approach named Variational Perturbation Exploration with Latent Diffusion (VIOLIN) for graph OOD detection. The core of our VIOLIN is to jointly utilize latent diffusion and variational modeling to expand graph samples and explore their properties for more informative OOD detection. In particular, our VIOLIN first introduces a structure-aware latent diffusion model that incorporates multi-scale neighborhood information into denoising for richer data expansion. In addition, we enhance cross-scale consistency in graph representations to ensure smooth data expansion against high-frequency noise. More importantly, we introduce a variational perturbation model to characterize stochasticity of graph semantics in embedding space, semantically complementing compact representations. Combining statistics and representations then yields informative OOD scores reflecting intrinsic semantics. Extensive experiments on benchmark datasets demonstrate the effectiveness of VIOLIN against diverse baseline methods.

---


### 255. [When Is Interaction Order Identifiable?](https://arxiv.org/abs/2612.32822)

**<font color=#1a73e8>作者：</font>** Valentina V. Kuskova, Dmitry Zaytsev, Michael Coppedge  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Modern data-mining methods increasingly discover higher-order interactions, yet whether the order of a discovered interaction (two-way, three-way, or higher) is actually determined by the data remains an open identifiability question. Existing theory resolves this question only under idealized independence assumptions, whereas real predictors are almost always correlated. We formalize interaction order through the projection geometry of bounded-order function spaces and characterize its identifiability under correlated Gaussian predictors. For a canonical third-order interaction whose predictors have correlation rho, we derive an exact degradation law: the fraction of interaction variance that remains identifiable as third-order equals (1 - rho^2)^2 / ((1 + rho^2)(1 + 2 rho^2)). Identifiable third-order structure therefore degrades smoothly, vanishes quadratically with support deficiency, and collapses only under exact functional dependence. We extend the law in closed form to a family of three-way targets indexed by their Hermite spectrum. We further prove that interaction order remains identifiable throughout the nondegenerate regime (rho < 1), even though both known sufficient conditions for interaction decomposition under dependence fail: the density lower-bound condition for every nonzero rho, and the recently proposed subspace-angle criterion for all rho at or above 1/2. Experiments closely match the predicted law across random seeds, predict the degradation curve of a non-polynomial target out of sample, and reveal a practical diagnostic: insufficiently expressive function classes systematically overestimate interaction order, whereas neural interaction detectors remain largely invariant to predictor correlation. Reliable interaction discovery under dependence therefore requires agreement across sufficiently expressive function classes rather than reliance on any single detector.

---


### 256. [AutoNN-DIC: A Unified Neural Field for Temporal Tracking and Stereo Matching in Digital Image Correlation](https://arxiv.org/abs/2612.32831)

**<font color=#1a73e8>作者：</font>** Xianglong Guo  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Digital image correlation (DIC) estimates motion from the changing appearance of a speckled surface. In stereo DIC, the same texture must also establish correspondences between cameras, where the admissible motion is restricted by calibration. We present AutoNN-DIC, a pair-specific neural field formulation that treats these tasks as vector and scalar instances of the same optimization problem. Promptable segmentation selects the specimen. Sparse image features initialize a global coordinate network, and a continuous residual field represents local variations in motion or disparity. As the image fit progresses, the feature constraint decays to zero. The residual distribution then determines whether to introduce finer spatial coefficients or to increase the number of observations on the existing grid. On simulated spherical and cylindrical surfaces, depth root-mean-square errors were 1.41 and 1.14 $\mu$m, respectively, compared with 5.05 and 5.58 $\mu$m for G-RAFT. When all three correspondence fields were fitted independently, the out-of-plane displacement error was 0.94 $\mu$m in bending and 0.85 $\mu$m in axial translation. A separate planar test combining rotation and nonuniform deformation gave a mean endpoint error of 0.00485 pixels. Experiments on four objects illuminated by projected speckles show that a low reprojection residual can coexist with weak local image agreement. Absolute displacement accuracy is assessed in simulation only.

---


### 257. [Efficient-Coding-Inspired Regularization Improves Domain-Incremental Learning in Small Networks](https://arxiv.org/abs/2612.32833)

**<font color=#1a73e8>作者：</font>** Romina Aalishah, Arman Hatami, Gaia Tavoni 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Humans and animals continually learn new tasks and stimuli, but artificial neural networks often struggle to do so without disrupting prior knowledge. A successful continual learning (CL) approach must preserve what has already been learned while using its representational capacity efficiently enough to support future learning. Inspired by efficient coding in information theory and sensory neuroscience, which proposes that neural systems balance response diversity against metabolic cost, we introduce the Efficient Coding Regularizer (ECR), which penalizes response energy while encouraging diverse, high-effective-rank representations. We study ECR in increasingly complex CL problems. We consider domain-incremental learning, where labels remain fixed as the input distribution changes. On permuted MNIST, ECR improves both acquisition of new tasks and retention of previous ones, reduces the rate of task-learning collapse by up to 19.3 percentage points, requires approximately 26% fewer epochs per task, and maintains up to 4.5x the representation diversity (effective rank) of standard training. On CIFAR-100, ECR continues to preserve representational diversity in the corrupted setting but yields smaller and less consistent accuracy gains, and in class-incremental learning, it alone does not prevent forgetting. We therefore develop a nullspace-based approach that protects previous classifiers from destructive updates, providing a foundation on which ECR can act. Here, applying ECR to the task heads constrains their response scale and reduces global forgetting while keeping accuracy comparable. These results show that efficient-coding principles can preserve representational capacity and regulate network responses, with the clearest benefits in smaller networks and simpler tasks. In larger networks and more complex tasks, efficient coding works best when paired with explicit constraints.

---


### 258. [GLARE-Face: Global-to-Local DINO-Guided Visual Autoregressive Blind Face Restoration](https://arxiv.org/abs/2612.32835)

**<font color=#1a73e8>作者：</font>** Tingfeng Hu, Feixiang He, Wenzhe Zhen 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Blind Face Restoration (BFR) is inherently ill-posed, requiring effective auxiliary guidance to recover faithful high-frequency details. Although Visual Autoregressive (VAR) models excel at coarse-to-fine image generation, their potential for BFR remains largely unexplored. Directly adapting VAR to BFR faces two critical issues: (1) prediction errors propagate and accumulate across scales, making restoration prone to collapse under severe degradations; and (2) parallel token prediction within each scale overlooks local spatial dependencies, resulting in structural inconsistencies. To address these issues, we propose GLARE-Face, a global-to-local DINO-guided VAR framework with a context-aware masked autoregressive refiner at each scale. Specifically, global DINO features guide coarse-to-fine inter-scale generation, while local DINO features provide context-aware initialization for masked tokens, enabling the refiner to better capture intra-scale spatial dependencies and reduce prediction ambiguity. Extensive experiments on synthetic and real-world datasets verify the effectiveness of our method.

---


### 259. [Finite Energy and Unbounded Cumulative Reward in Sequential Decision-Making with Paid Observations](https://arxiv.org/abs/2612.32837)

**<font color=#1a73e8>作者：</font>** Koffka Khan  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> When can a decision maker earn unbounded cumulative reward on a finite budget? Even a fixed policy with constant accuracy can do so. We study independent binary tasks with known observation laws, paid sampling and free waiting. We characterise divergence to positive infinity for three cumulative scores, based on expected, conditional and realised rewards. With an exogenous random environment, the maximum probability of pathwise success under any positive hard budget equals the probability that the corresponding series test holds. For a restricted Boltzmann sensor with an independent start and stakes bounded away from zero, almost-sure divergence of the realised score to positive infinity is feasible if and only if $a_i+c_i/(\gamma_i d_i^2)$ approaches zero along a subsequence for almost every profile. Here $a_i$ is the activation price, $c_i$ the sweep price, $\gamma_i$ the spectral gap and $d_i$ the equilibrium alignment. Under our local reset accounting, a positive temperature floor and uniformly imperfect alignment preclude even divergent expected reward for bounded stakes. Eight computational studies distinguish model predictions, simulations and measured processing time.

---


### 260. [A prevention-repair framework for individual chicken tracking using adaptive detection selection and dynamic identity reconnection](https://arxiv.org/abs/2612.32840)

**<font color=#1a73e8>作者：</font>** Taiping Liu, Guolong Zhang, Guiping Hu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Missed and surplus detections can fragment trajectories and interrupt individual chicken monitoring. We developed a prevention-repair framework with two independently switchable modules. Adaptive detection selection (ADS) learns a count target from stable detector outputs and removes surplus candidates through distance-confidence assignments before native associations. Dynamic identity reconnection (DIR) retains persistent identities in an expiring pool and reconnects eligible fragments after association. Neither module requires a prescribed flock size, a fixed numerical identity range, appearance features, or detector retraining. Native association rules remain unchanged. We evaluated the modules separately and jointly using DeepSORT with horizontal-bounding-box (HBB; image-axis-aligned) and oriented-bounding-box (OBB; rotated with body orientation) detections, ByteTrack, and BoT-SORT. Six leave-one-video-out folds contained different groups of 15 unmarked chickens, with 61 annotated frames per 10-min video. ADS and DIR increased mean identity F1 score (IDF1) by 0.0737-0.1456 and 0.0597-0.2616, respectively. Combined use increased IDF1 by 0.1192-0.2815, improved multiple-object tracking accuracy by 0.0162-0.0557 and reduced mean identity switches by 14.50-48.67. IDF1 improved in all 24 paired tracker-video comparisons. One-sided Dunnett multiple comparisons with the best included all four combined-module pipelines in a nine-configuration simultaneous 95% best set. Processing speed effects depended on the tracker. These results support count-guided prevention and persistence-guided repair under the tested fixed-group conditions. Adaptation to population changes and downstream behavioral accuracy remain untested.

---


### 261. [How Much Source Data Does Distribution Matching Need?](https://arxiv.org/abs/2612.32843)

**<font color=#1a73e8>作者：</font>** Guang Li, Takahiro Ogawa, Miki Haseyama  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Most studies of dataset distillation vary the number of synthetic images while using the full source dataset. We ask how many source images distribution matching (DM) needs for a given number of synthetic images per class, and what determines this amount. In our main CIFAR-10 configuration, the fitted test accuracy comes within 0.5 percentage points of its ceiling at about 10% of the training set for 10 synthetic images per class and at about 25% for 50. From 5 to 50 synthetic images per class, this amount increases, although a small synthetic set does not average out the sampling noise of its source and inherits nearly all of it. On the theoretical side, for n synthetic and N randomly sampled source images per class, we show under local regularity conditions that the expected squared kernel discrepancy between an optimal distilled set and the population is E_n^2 + c_n/N + o(1/N). Here E_n^2 is the smallest squared discrepancy that n synthetic images can reach, and the sampling coefficient c_n is the feature variance along the tangent directions of the set of reachable embeddings, weighted by the curvature of that set. For second-moment matching, we derive c_n in closed form, in agreement with simulation on Gaussian data and with measurements on CIFAR-10 features. On the empirical side, the estimated sampling coefficient of DM stays between 92% and 98% of the total feature variance from 1 to 50 synthetic images per class, and with five or more, the distilled embedding follows the shift of its own source subset almost one to one. What changes with the size of the synthetic set is the fitted loss of accuracy per unit of squared discrepancy, which rises ninefold from 5 to 50 images per class.

---


### 262. [Cross-View Prototype Calibration via Reciprocal Cyclic Transitions for Incomplete and Noisy Multi-View Clustering](https://arxiv.org/abs/2612.32852)

**<font color=#1a73e8>作者：</font>** Yuchen Lin, Kunpeng Xu, Lifei Chen  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Multi-view clustering aims to uncover a consensus cluster structure from heterogeneous views of the same objects. Prototype-based methods summarize the clusters of each view with semantic prototypes and align them across views. However, missing views and feature noise distort local neighborhood structures and shift view-specific prototypes, rendering cross-view correspondences ambiguous and prone to many-to-one matches. Establishing reliable and reciprocal prototype correspondences under such degradation therefore remains challenging. We propose ReCAP, an imputation-free framework for Reciprocal Cyclic cAlibration of cross-view Prototypes under incomplete and noisy settings. ReCAP first applies mutual k-nearest-neighbor graph contrastive learning to preserve reliable local neighborhoods and stabilize prototype estimation. It then constructs sample-mediated cyclic transitions that propagate probability mass from each source prototype through the samples and prototypes of another view and back to the source view. Maximizing the probability of returning to the source prototype couples forward and backward transitions; we prove that, in the zero-loss limit, the two directional transitions reduce to a permutation and its inverse, i.e., a reciprocal one-to-one correspondence. A visitation regularizer further prevents the returned mass from collapsing onto a few prototypes. Experiments on six benchmark datasets demonstrate competitive or superior clustering performance under incomplete, noisy, and compound degradation settings, while further analyses support the effectiveness of cyclic prototype calibration. Our code is available at this https URL.

---


### 263. [AMGF3D: Adaptive Multi-scale Gated Fusion for Robust Indoor RGB-D 3D Object Detection](https://arxiv.org/abs/2612.32854)

**<font color=#1a73e8>作者：</font>** Faisal Ahmed, John Quarles, Kevin Desai  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Fully convolutional sparse-voxel detectors are efficient for indoor 3D object detection, but RGB-D detection pipelines can degrade when geometry, appearance, or camera-depth alignment is imperfect. Projection-based 2D-3D fusion can help, yet simple fusion baselines often assume that projected correspondences are reliable and that one fixed image-feature scale is suitable for all object sizes. These assumptions do not hold for indoor scenes with depth discontinuities, occlusion, and large scale variation. We propose Adaptive Multi-scale Gated Fusion (AMGF3D), a selective RGB-D fusion framework for sparse-voxel detectors. AMGF3D aggregates features from a 2D Feature Pyramid Network (P2-P5) using per-voxel scale weights conditioned on local 3D context, and uses a lightweight feature-conditioned gate to modulate projected image evidence before injecting it into the 3D stream. Fusion is applied at two backbone stages to combine lower-level appearance detail with higher-level semantic cues while retaining single-pass inference. Beyond clean accuracy, we evaluate robustness under controlled, multi-seed perturbations. On SUN RGB-D and ARKitScenes, AMGF3D is significantly more robust than additive fusion under the two pre-specified primary perturbations, RGB patch dropout and calibration rotation (six matched seeds, with Wilcoxon and 95% CI support), with gains that persist at mAP@0.50. Across all three benchmarks we observe no statistically significant underperformance within the tested suite. In a SUN RGB-D cross-method comparison, it is best or tied-best on the perturbations that meaningfully degrade accuracy. AMGF3D remains competitive on clean ScanNet, SUN RGB-D, and ARKitScenes evaluation, improves most clearly on small objects, and adds +0.6% parameters and a modest runtime cost of approximately 9% over additive fusion.

---


### 264. [Linear-Time Generative Inference in Neural Probabilistic Circuits](https://arxiv.org/abs/2612.32857)

**<font color=#1a73e8>作者：</font>** Ashutosh Sharma, Tianbai Yu, Weixin Chen 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Neural Probabilistic Circuits (NPCs) combine a neural attribute recognizer with a probabilistic circuit that models attributes and class labels jointly. The original NPC predictor averages the circuit's class conditional probabilities under the recognizer's attribute distribution. Evaluating this average by enumeration takes time exponential in the number of attributes. We propose generative inference, which averages the circuit's joint scores under the same attribute distribution and normalizes across classes. This approximates the original NPC predictor. We identify the resulting computation as a factorized soft-evidence query, which smooth and decomposable circuits can evaluate exactly in time linear in circuit size. One forward and one backward pass recover all class probabilities. The same differentiable computation supports training both the recognizer and circuit. We evaluate on six image benchmarks with 2 to 112 attribute groups, training and testing each method with its corresponding inference rule. On the four benchmarks where enumeration is feasible, our accuracy differs from enumerated NPC inference by at most 2.29 percentage points. On datasets with large attribute sets, such as CUB-200 and SUN, our method supports classification without enumeration and uses less circuit inference time than sampled discriminative inference.

---


### 265. [Non-Player Track Removal Using Group-Level Spatial and Motion Features for Multi-Object Tracking in Sports Videos](https://arxiv.org/abs/2612.32863)

**<font color=#1a73e8>作者：</font>** Shota Shinjo, Akinori Hidaka  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Player tracking is important for analyzing individual movements and team behavior in sports. However, tracking-by-detection systems may also track referees, spectators, and other non-players. Fine-tuning a detector for one recording environment can reduce these false positives, but domain shift may degrade performance in others. Some track filters rely on manually delineated playing areas and hand-crafted rules, complicating deployment in new settings. We propose a learning-based post-processing method that exploits individual track behavior and collective motion patterns characteristic of team sports to identify and remove non-player tracks. The Track Observation Ratio measures how often a track appears, while the In-Area Observation Ratio measures the fraction of its observations within the player activity area. We infer this area from the tracks' spatial distribution without manual annotation. To distinguish players from others sharing this area, our Relative Motion Histogram (RM-Hist) captures each individual's movement direction and magnitude relative to the group. Using these features, an XGBoost classifier learns which tracks to retain, replacing hand-crafted exclusion rules. The method requires no modifications to existing detectors or trackers. We evaluated the method on TeamTrack and TrackID3x3 basketball videos under four recording conditions. Using the two ratios increased mean Higher Order Tracking Accuracy (HOTA) from 44.41 for unfiltered tracking to 54.87. This configuration improved HOTA in all four cross-condition transfers without retraining the classifier on target data, raising the mean from 45.73 to 55.64. In both TrackID3x3 transfer directions, adding RM-Hist increased mean HOTA and reduced its standard deviation across four source-side training and validation splits.

---


### 266. [TVTS: Learning Time-Varying Dynamics and Directed Cross-Variable Dependencies for Multivariate Time Series Forecasting](https://arxiv.org/abs/2612.32872)

**<font color=#1a73e8>作者：</font>** Peng He, Yanglei Gan, Yao Liu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Multivariate Time Series Forecasting (MTSF) requires jointly modeling both temporally heterogeneous patterns and cross-variable dependencies. However, many recent designs rely on time-invariant temporal filters and symmetric similarity for variable interactions, which limits the faithful representation of position-dependent temporal dynamics and directional information propagation. To address these challenges, we propose the \textbf{T}ime-\textbf{V}arying Directed Geometry framework for Multivariate \textbf{T}ime \textbf{S}eries Forecasting (\textbf{TVTS}). For temporal modeling, we introduce a Time-Varying Convolutional Filter that learns distinct spectral responses across relative temporal positions through a structured basis expansion, thereby relaxing the shift-invariance assumption of conventional filters. For cross-variable modeling, we propose Directed Geometric Clustering, which constructs a sparse anisotropic topology to represent non-reciprocal predictive dependencies beyond symmetric similarity. Extensive experiments on diverse and challenging real-world benchmarks demonstrate that TVTS consistently achieves state-of-the-art forecasting performance with high computational efficiency across forecasting horizons. Code is available at this https URL

---


### 267. [FedCoCA: Modeling Label Co-occurrence with Conditional Probabilities for Federated Multi-Label Active Learning](https://arxiv.org/abs/2612.32877)

**<font color=#1a73e8>作者：</font>** Kaibo Xiang, Yang Feng, Qingfeng Liu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We develop FedCoCA, a federated active learning method that improves multi-label prediction at a fixed annotation budget when clients have small, heterogeneous labeled pools. To model label co-occurrence, FedCoCA pools statistics from clients' predicted label probabilities to construct a shared label conditional probability matrix (LCPM). Each entry estimates the probability of one label given another. The reverse probability can differ substantially. During training, each client aligns its local LCPM, estimated from its own model's predictions, with the shared LCPM to improve predictions using label relationships learned across clients. When selecting examples for annotation (acquisition), FedCoCA uses asymmetries in the shared LCPM to help balance the influence of frequent and rare labels, reducing duplicate draws when frequent labels tend to accompany rarer ones. At matched annotation budgets, FedCoCA improves round-averaged micro-F1 (pooling decisions across labels) by 1.5-4.7 percentage points over the strongest baseline on each of three text benchmarks. With FedCoCA training held fixed, its acquisition rule achieves the highest round-averaged mean average precision (mAP) among the tested rules on all three. On the RCV1 news benchmark, FedCoCA training improves round-averaged mAP over federated averaging under the same acquisition rule even without extra weight on positive labels.

---


### 268. [Splat in Place: Point-Pinned Gaussians for 3D Point Cloud Segmentation](https://arxiv.org/abs/2612.32879)

**<font color=#1a73e8>作者：</font>** RenJie Shen, Weiming Wang, Yunfeng Fan 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> 3D Gaussian Splatting (3DGS) provides rich geometric and appearance cues for point cloud segmentation. However, existing Gaussian-based methods rely on rendering-oriented primitives and establish point-Gaussian correspondence only after reconstruction, causing misaligned semantic evidence and limiting the use of Gaussian anisotropic support for neighborhood reasoning. To address these limitations, we introduce Splat In Place (SIP), a segmentation-oriented reconstruction framework that establishes point-Gaussian correspondence during reconstruction. SIP proposes Point Pinned Reconstruction, which initializes one Gaussian per point and preserves its identity, enabling direct access to point-aligned Gaussian attributes. Based on this representation, Joint Support Aggregation (JSA) exploits Gaussian support as a structural metric for adaptive neighbor aggregation, while Addressable Gaussian Recurrent Field (AGRF) further refines point features with Gaussian-aware relations. Experiments on ScanNet, S3DIS, and KITTI-360 demonstrate that SIP improves segmentation performance over existing methods, especially under sparse input conditions, validating the effectiveness of point-indexed Gaussian representations for 3D semantic understanding.

---


### 269. [One-Pass Certified and Adaptive Network Intrusion Detection under Cost-Weighted Threat Models](https://arxiv.org/abs/2612.32884)

**<font color=#1a73e8>作者：</font>** Md Mehedi Hasan, Rafiqul Islam, Quazi Mamun 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Deep-learning intrusion detectors can be evaded by perturbed flows, degrade as traffic and attack families drift, and must run on edge gateways with little compute. Few detectors address all three problems with a guarantee that can be checked for each decision. This paper presents a one-pass certified and adaptive detector under a cost-weighted threat model. Each flow feature has a mobility cost: free features cost one unit, soft protected features cost a multiple \r{ho}, and hard-protected features, such as the destination port, cannot be moved. The detector is a Bjorck-orthonormalized network with sorting activations, trained with a margin term. Its certified radius is computed in closed form from one forward pass, without sampling. Only the final layer adapts online, within a bounded ball, so the radius is recomputed in closed form after each update. We prove that the certificate is sound and monotone in \r{ho}, quantify its looseness, bound the certified training error, and give regret and stability guarantees. On CIC-IDS2017, UNSW-NB15, and Edge-IIoTset, the model certifies 87.3%, 95.4%, and 95.2% of test flows at budget {\epsilon} = 2, with no violation in 43,943 audited tests. A certified decision takes 0.11ms on a Raspberry Pi 5. The certificate is within 0 to 3.7 points of randomized smoothing, which needs 100 to 300 forward passes. The cost-weighted threat model adds 27 to 41 points of certified accuracy over an all-features-free model. At {\epsilon} =4 the certificate lags smoothing, and F1 is 1 to 4 points below adversarial training. Head-only adaptation recovers new attack families but erodes the certificate unless a margin-aware update is used, which costs recall.

---


### 270. [Appearance and Structure-aligned Image Generation For Domain Adaptive Object Detection](https://arxiv.org/abs/2612.32887)

**<font color=#1a73e8>作者：</font>** Zhu Xu, Zijing Zhao, Qingchao Chen 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Domain Adaptive Object Detection (DAOD) aims to transfer a detector from a labeled source domain to an unlabeled target domain. While existing approaches predominantly tackle this problem from algorithmic perspectives, the potential of data generation remains largely unexplored. In this paper, we identify two critical requirements for effective data generation in DAOD: (1) closing the appearance gap with the target domain while preserving detection label accuracy, and (2) aligning the scene structure, i.e., object scales and spatial distributions, with the target domain. To address these challenges, we propose Appearance and Structure-Aligned Image Generation(ASA), a flexible data generation pipeline that seamlessly integrates with DAOD methods. Our approach comprises two complementary modules: an appearance alignment module that accurately transfers each foreground instance into target-domain style while preserving the precise location control, and a structure alignment module that learns to adapt source layouts to target-like distributions, resembling target domain features from layout structure perspective. ASA supports two flexible configurations: a fully training-free mode using original source layouts for appearance alignment, and an adapted-layout mode equipped with the lightweight structure alignment module for further structure alignment. Extensive experiments on four DAOD benchmarks upon three baseline DAOD methods demonstrate that integrating ASA achieves consistent improvements and establishes state-of-the-art performance. Our code is available at this https URL.

---


### 271. [ViT4CD: A Simple Baseline for Change Detection with Frozen Vision Transformers](https://arxiv.org/abs/2612.32889)

**<font color=#1a73e8>作者：</font>** Tingfeng Xian, Wenlve Zhou, Zhiheng Zhou  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Bi-temporal change detection (CD) localizes changes between two images of the same scene acquired at different times. Applications include urban growth monitoring and robotic navigation. Many supervised CD methods jointly train image encoders and specialized modules for cross-temporal interaction. We find that a strong pretrained vision transformer (ViT) can simplify both task-specific feature learning and cross-temporal modeling while maintaining high accuracy. Building on this finding, we propose ViT4CD, a simple yet effective CD baseline. For task-specific feature learning, ViT4CD freezes a shared plain ViT and adapts its features through image-conditioned modulation learned from change annotations. Features from different depths form a multiscale pyramid for each image. A lightweight condition encoder extracts image-specific cues. At each scale, a residual head refines these cues to generate gains and biases that rescale and shift the ViT features. For cross-temporal modeling, ViT4CD concatenates the two modulated feature maps with their absolute difference and applies just two convolutional layers. A compact feature pyramid decoder combines multiscale responses to predict a binary change mask. With only 3.47 million trainable parameters, ViT4CD-B achieves F1 scores of 92.33\%, 84.64\%, 95.28\%, 83.82\%, and 79.50\% on LEVIR-CD, SYSU-CD, WHU-CD, VL-CMU-CD, and PSCD, respectively. The code is available at this https URL.

---


### 272. [Rethinking Data Generation for Long-Horizon Tool Calling](https://arxiv.org/abs/2612.32892)

**<font color=#1a73e8>作者：</font>** Inderjeet Nair, Lu Wang, Mark Dredze 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Real-world tasks routinely require long sequences of tightly interdependent tool calls, yet existing benchmarks for evaluating agentic systems rarely reflect this complexity. While current benchmarks capture realistic multi-turn interactions and underspecified inputs, they focus on shallow execution trajectories with limited inter-function dependencies. We examine current data generation approaches for tool-calling benchmarks and argue that they inherently bias datasets toward low-complexity examples. We propose BRIT (Back translating and Refining Iteratively for Trajectory generation), which makes two systematic modifications compatible with existing pipelines: (1) generating trajectories before queries to optimize complexity explicitly, and (2) applying iterative refinement instead of filtering to preserve complex instances. We provide theoretical analysis showing two complementary results. First, filtering during post-processing inevitably produces a light-tailed complexity distribution, regardless of the initial complexity distribution. Second, when the generator already produces a heavy-tailed complexity distribution, per-node refinement budgets that grow logarithmically with trajectory complexity are sufficient to preserve that heavy tail after post-processing. Empirically, BRIT substantially increases the complexity of generated datapoints. Our work advocates for including high-complexity instances in tool-calling evaluation and provides practical, scalable methods for achieving this goal.

---


### 273. [IF-Merge: Model Merging with Iterative Function-Space Feedback](https://arxiv.org/abs/2612.32898)

**<font color=#1a73e8>作者：</font>** Yifu Guo, Hongjin Lin, Haoxiang Zhu 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Model merging combines multiple task experts into a single merged model. Existing methods mostly match the experts in weight or activation space, whereas the ultimate criterion lies in function space: the experts' predictions. Expanding the teacher-student KL divergence around the merged model shows that the prediction loss of a weight deviation depends jointly on activation statistics and output curvature, both of which change as the model is updated. We propose IF-Merge, an iterative method that fits the experts in function space. Starting from any merged model, IF-Merge re-estimates both on unlabeled samples in every round and solves all layers in parallel, without gradient training. IF-Merge improves over WA, TA, and Iso-CTS by an average of 13.04% on CLIP with 8, 14, and 20 tasks and 5.23 points on Flan-T5-base. Ablations show that function-space fitting and re-estimation both contribute. We further analyze the endpoints reached from different initializations: their predictions become closer while their weight differences persist, and low-loss linear paths connect them.

---


### 274. [HADDS-Net: Hybrid Attention-based Dual-Branch Dynamically Self-distilled Network for Knee-OsteoArthritis Grading](https://arxiv.org/abs/2612.32908)

**<font color=#1a73e8>作者：</font>** Azka Rehman, Muhammad Umar Farooq, Abd Ur Rehman 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Knee osteoarthritis (KOA) is a common form of arthritis and a leading cause of mobility impairment in the elderly. Despite advancements, the visual assessment of KOA remains subjective, leading to diagnostic variability. Deep learning-based methods have shown promise in improving diagnostic precision; however, they fail to integrate critical radiological workflow information, limiting their clinical applicability. To address this limitation, we propose the Hybrid Attention-Based Dual-Branch Dynamically Self-Distilled Network (HADDS-Net) for automated KOA grading. HADDS-Net extracts knee edge maps from the knee joint region and processes them through a dual-branch encoder that captures both coarse and refined features. These extracted features are then fused and processed by a bottleneck network composed of multiple hierarchical branches, including both deep and shallow layers. To optimize the Kellgren and Lawrence (KL)-grade classification, the Dynamic Self-Distillation (DSD) framework is employed, enabling knowledge transfer from the most effective branch, regardless of its depth. During inference, a self-ensemble scheme aggregates outputs from multiple branches, further enhancing classification robustness. Extensive experiments on the Osteoarthritis Initiative (OAI) dataset demonstrate that HADDS-Net significantly outperforms state-of-the-art methods, achieving superior accuracy and robustness.

---


### 275. [eTransUNet: Enhancing Encoder-Decoder Segmentation with Progressive Transformers and Adaptive Attention Mechanism](https://arxiv.org/abs/2612.32910)

**<font color=#1a73e8>作者：</font>** Azka Rehman, Muhammad Umar Farooq, Abd Ur Rehman 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Medical image segmentation remains challenging when target structures exhibit large variability in shape, size, and texture. Pure convolutional architectures struggle to model long-range spatial dependencies, while Transformer-based methods incur substantial computational overhead and often discard fine local detail. Existing hybrid designs such as TransUNet confine self-attention to a single bottleneck stage, limiting global context integration throughout the network. We propose eTransUNet, a hybrid CNN-Transformer encoder-decoder architecture that progressively integrates Transformer layers at deeper encoder stages where spatial resolution is reduced, while preserving efficient convolutional processing at early high-resolution stages. In the encoder, we introduce the enhanced inverted residual (e-iRes) block, which employs multi-kernel depthwise convolution with a novel Content-Adaptive Kernel Selection (CAKS) mechanism that dynamically weights different receptive-field branches based on input content. In the decoder, we propose the Content-Adaptive Residual Attention (CARA) block, combining efficient linear attention with channel-spatial recalibration on learned e-iRes features, complemented by Residual Attention Gates for selective skip-connection gating. Experiments on six public datasets show that eTransUNet consistently outperforms the selected baselines under a unified evaluation setting.

---


### 276. [Frequency and Structure Analysis of Black-Box Adversarial Perturbations for Object Detection](https://arxiv.org/abs/2612.32919)

**<font color=#1a73e8>作者：</font>** Gang Min Kim, Jeonghyun Sim, Min Geun Song 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Adversarial perturbations against object detectors are commonly described as high-frequency noise, yet this claim is rarely quantified, and prior analyses measure the adversarial image rather than the perturbation. We analyze five black-box attacks on object detection: two score-based query attacks (Square Attack and Parallel Rectangle Flip Attack (PRFA)), two transfer-based attacks (TOG and procedural noise), and one decision-based attack (HopSkipJump). Each attack is evaluated at two distortion levels, with three white-box attacks as a reference, totaling 12,500 clean and adversarial image pairs from COCO val2017. We compute all statistics on {\delta} = x_adv - x, which cancels the 1/f spectral statistics of natural images, and describe each perturbation along radial, angular, spatial, and phase axes, using a JPEG re-encoding noise floor and synthetic perturbations as controls. First, radial statistics such as spectral centroid and high-frequency energy ratio discriminate poorly, whereas orientation anisotropy and high-frequency phase preservation separate the attacks far better. Second, for every attack, the lower-distortion setting contains more high-frequency content. Third, decomposing {\delta} into a shared template and an image-specific residual groups the conditions by template reuse, not by the transfer-based versus query-based taxonomy. Strong Square, a per-image query attack, has the largest template share (41%), whereas procedural noise, a nominally universal family, has 4 to 5%. For PRFA and procedural noise, the per-image cosine between the two settings shows that the higher-distortion setting replaces the perturbation pattern rather than scaling it.

---


### 277. [Survey of AI and Security in FPGA-Enabled Systems: Instrument, Hosted Asset, and Guardian](https://arxiv.org/abs/2612.32922)

**<font color=#1a73e8>作者：</font>** Zuxiong Tan, Avesta Sasan  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> AI acts as an instrument, a hosted asset and a guardian in FPGA security. Holding FPGA context fixed while varying AI's relation, this survey examines research from 2018--2026. Three findings emerge: evidence foundations and generalization conditions are uneven; implementation choices and threat assumptions jointly limit direct comparison and transfer; and interacting security roles create protection obligations for guardians themselves. Evidence profiles distinguish board execution, classifier location and decision-path integration, while separating overlapping unseen-sample, structural-evasion and optimized-evasion evaluations. Within the 15 studies assigned by role priority to Guardian--Admission or Guardian--Fabric, none reports budgeted, feedback-guided optimization of evasion against a deployed security detector. The resulting agenda proposes adaptive guardian evaluation and hardening, checks of model-to-implementation correspondence, and measurement of reconfiguration as a security response, with explicit prerequisites, observable criteria and deployment responsibilities.

---


### 278. [A Dataset for Surface Defect Segmentation in Optical Communication Devices](https://arxiv.org/abs/2612.32935)

**<font color=#1a73e8>作者：</font>** Tongzhi Niu, Qingshi Chen, Biao Chen 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We present a dataset for segmenting surface defects in optical communication devices. It contains 688 image sets, each comprising two inspection images of the same device region, two corresponding reference images for visual comparison, and a pixel-level defect mask. Each region is imaged under coaxial and low-angle ring illumination. In the test set, 18 inspection image pairs showing defects each have three reference pairs. Across these three combinations, the inspection images and defect mask are identical, and only the reference images change. In a baseline experiment with a 12-channel U-Net, the median within-pair range in foreground intersection over union (IoU) across the three reference pairs was 0.056 (interquartile range, 0.011-0.164). The choice of reference thus had an appreciable effect on the segmentation score for some defects. The experiment demonstrates how the dataset can be used to assess sensitivity to reference selection by holding both the inspection images and the ground-truth mask fixed across repeated comparisons.

---


### 279. [Quantize Dynamics, Not States: Tangent-Preserving Quantization for Video Diffusion Transformers](https://arxiv.org/abs/2612.32942)

**<font color=#1a73e8>作者：</font>** Bo-Wen Zhang, Yifan Cui, Xiaobin Zhu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Post-training quantization for video diffusion Transformers remains largely state-centric, calibrating low-bit models to match full-precision weights, activations, or denoising outputs at sampled states. Yet state fidelity does not guarantee dynamic fidelity: small pointwise errors may fluctuate across frames, corrupting denoising-response evolution and causing flicker, motion drift, and scene inconsistency. This mismatch is structural, because sampling updates propagate frame-wise response differences into subsequent latent dynamics. We propose TangentQuant, a two-stage framework built on a simple principle: quantize dynamics, not states alone. It preserves discrete temporal tangents, defined as adjacent-frame differences in full-model denoising responses. Tangent Lattice Construction calibrates scales with a joint state-and-tangent objective, making motion-sensitive variations representable before rounding. Denoising-Guided Projection then fixes the grid and applies AdaRound-style weight rounding with full-DiT output reconstruction. Across Open-Sora 1.0 and 2.0, TangentQuant consistently improves generation quality, temporal consistency, and FP16 fidelity. Under W4A4 on Open-Sora 1.0, it lowers FVD-to-FP16 by 6.6% and raises VBench Overall Consistency by 15.5% over the strongest baseline, while retaining FP16-like motion and low-bit efficiency. These results establish temporal response preservation as a key objective beyond isolated-state reconstruction.

---


### 280. [Do age effects in child language replicate across CHILDES corpora? Replicated versus pooled training data for a neural MLU norm](https://arxiv.org/abs/2612.32944)

**<font color=#1a73e8>作者：</font>** Emma Al Kubaisi  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Age norms for child language are often built by pooling transcripts from many CHILDES corpora, and some AI models of child language are trained the same way. Pooling assumes that a measure changes with age in the same way in every corpus. This study tests that assumption, and then tests whether pooling changes the age norm that a neural network learns. Ten measures (mean length of utterance [MLU], number of different words, and the rates of eight grammatical forms) were computed from 1,033 samples of 158 typically developing children aged 1;05-5;07 in five English corpora. In RQ1, 29 of 50 tests of age effects within each corpus (Spearman correlation in the cross-sectional corpora, repeated-measures correlation in the longitudinal corpora) were significant after Benjamini-Hochberg correction. In RQ2, three pairs of corpora were compared at their shared ages with mixed models and equivalence tests. At the planned margin of +/-0.2 SD, no measure replicated in any pair (6 not replicated, 15 inconclusive, 9 with no age effect). MLU replicated between Manchester and Champaign by a +/-6-month band test. In RQ3, the same neural network was trained twice to predict the expected MLU and its SD from age: once on the replicated-MLU pair and once on the pooled database of the CHILDES program KIDEVAL. On 656 synthetic children, the first network gave the same level as two rules based on Miller and Chapman (1981) to 69% (Brown's stages) and 87% (Miller and Chapman's norm) of them; the pooled network did so for only 25% and 40%. On 422 real samples, the two networks put 67 (15.9%) in different groups. Age effects were seldom shown to replicate across the five tested corpora. A norm learned from pooled corpora changed with the corpora that happened to be in its training data at each age, not only with age. Corpora should be checked for replication before they are pooled into norms or AI training data.

---


### 281. [Multiplayer Lotteries Without Advanced Cryptography](https://arxiv.org/abs/2612.32948)

**<font color=#1a73e8>作者：</font>** Jonas Lindstrøm, Kostas Kryptos Chalkias, Lam-Anh Phan  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Tournament lotteries select winners on chain using players' secrets: two players settle a duel by commit-reveal, and winners advance through a bracket with aggregate weight. We study fairness with multiple prizes, weighted stakes, adaptive pairings, and players who join, top up, or exit.
For multiple prizes, fairness in expectation leaves a coalition's winnings distribution unconstrained. We define coalition dominance: for every coalition and threshold, its probability of collecting at least that amount is no greater than in the ideal lottery. We show that natural multi-winner designs (single tournaments or networks with several survivors, and parallel tournaments) violate this property. Sequential rounds, in which a win removes one ticket rather than the whole player, satisfy it when tickets are fixed before round one. With joins, top-ups, exits, or trades, we obtain fairness in expectation only.
A composition theorem shows that a duel fair up to error e yields an n-player lottery fair up to about (n-1)e per prize, under adaptive pairing, late joins, top-ups, and early exits, with stake shares measured against a total-stake cap. We instantiate it with a hash-only duel whose commitments bind each secret to its lottery, duel, and role. We prove fairness in the random-oracle and quantum random-oracle models, assuming bounded transaction-inclusion delay. For an ideal oracle, 512-bit secrets and commitments, and up to 2^64 queries, e < 2^-186. A reverse hash chain lets each player commit once.
The composition theorem (apart from its local-to-global lemma), multi-winner analysis, and classical random-oracle proofs are machine-checked in Lean 4, with stated exceptions. Quantum proofs are by hand; extraction and one-way-to-hiding lemmas are formalization hypotheses. We implement and test the smart contract on the Sui blockchain and report its execution costs.

---


### 282. [JERA: Judgment-Guided Evidence Routing and Arbitration for Streaming Video Understanding](https://arxiv.org/abs/2612.32950)

**<font color=#1a73e8>作者：</font>** Yansong Bai, Sitong Gong, Lu Zhang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We propose JERA, a training-free framework for judgment-guided evidence routing and arbitration in streaming video understanding. Streaming reasoning requires evidence across temporal contexts, yet relevant observations can remain incomplete, accumulated history can introduce interference, and current and historical evidence can support conflicting answers. JERA coordinates relevance, sufficiency, and answer-support judgments to control evidence acquisition, retention, and prediction selection. Specifically, (i) Event-aware Relevance Gating organizes observations into event-level memories and routes inference toward current evidence, historical evidence, or cross-source arbitration according to query relevance. (ii) Progressive Evidence Refinement retrieves history when evidence is insufficient and retains the highest-sufficiency evidence combination, decoupling historical exploration from evidence use. (iii) Conflicting Evidence Arbitration independently generates current and historical candidates when source selection is ambiguous, resolving disagreements through joint sufficiency and candidate-specific answer-support assessment. JERA improves OVO-Bench overall and Backward Tracing accuracy by 5.01 and 10.57 percentage points over SimpleStream with the same backbone, and achieves 83.72% accuracy on StreamingBench's RTVU subset. These results demonstrate stronger historical reasoning with competitive real-time perception through coordinated evidence judgments.

---


### 283. [PBFL-OP: Personalized Behavioral Federated Learning for Outcome Prediction in ABA Therapy](https://arxiv.org/abs/2612.32957)

**<font color=#1a73e8>作者：</font>** Ali Ataeemh Allami, Mustafa N. Mnati, Nawar S. Alseelawi 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Applied behavior analysis (ABA) is an established treatment for neurodevelopmental conditions. Two barriers block data-driven clinical decision support in ABA: single-institution cohorts are too small to capture treatment heterogeneity, and privacy regulations restrict the pooling of behavioral records. We introduce PBFL-OP (Personalized Behavioral Federated Learning for Outcome Prediction), a federated learning system that predicts skill acquisition rate and classifies Discrete Trial Training (DTT) versus Natural Environment Training (NET) protocols without centralizing session logs. Each site keeps its temporal encoder on site and shares only its prediction heads. The heads are trained by first-order meta-learning with proximal personalization, and every transmitted update is clipped and perturbed with Gaussian noise. We evaluated 13 methods and references on a synthetic five-site cohort of 710 clients calibrated to published ABA norms, over three seeds. PBFL-OP classified protocols with Cohen's kappa = 1.000 on every seed and site, a score the synthetic labels allow by construction, against 0.958 pooled (0.907 site mean) for FedAvg with a standard server step. For acquisition rate, PBFL-OP reached a mean squared error (MSE) of 3.112 +/- 0.290, above FedAvg with a standard server step (2.494 +/- 0.026) and a constant-mean predictor (2.502). Noise multipliers of 1 and 100 gave MSE of 3.112 and 3.246, so the shared heads contribute little to acquisition-rate accuracy in this cohort. The nominal budget epsilon = 1.435 corresponds to epsilon = 2.34 under exact accounting, which assumes per-record clipping that the implementation does not enforce.

---


### 284. [Zero-Shot Cross-Lingual Face-Voice Association from Few Training Identities](https://arxiv.org/abs/2612.32964)

**<font color=#1a73e8>作者：</font>** Kapardi Mallampalli, Vardhini Padmanabhan, Raghu Sesha Iyengar  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Face-voice association decides whether a face image and a voice recording belong to the same person. We study this task with 70 English training identities and a test language, Bangla, that is never heard in training. Our system keeps 28 pretrained face and voice encoders frozen and learns only linear two-tower maps on top of them. Encoders that retain attributes shared by faces and voices outperform identity encoders, and the number of distinct training identities is the main source of gain from external data. On the Face-voice Association across LAnguages and Gender (FLAG) 2027 benchmark, the system reaches a mean equal error rate of 19.69%, compared with 35.32% for the official baseline.

---


### 285. [DiTCloak: Protecting Facial Privacy Against Personalized Text-to-Image Diffusion Transformers via Unlearnable Examples](https://arxiv.org/abs/2612.32968)

**<font color=#1a73e8>作者：</font>** Xianlong Wang, Shijia Zhou, Zeyu Ye 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Diffusion Transformers (DiTs) increasingly serve as denoising backbones for modern text-to-image (T2I) models. Their adoption in subject personalization, however, enables publicly shared portraits to be learned and reproduced without permission. Unlearnable examples (UEs) seek to mitigate this by applying concealed perturbations before image release. Yet prior approaches largely inherit objectives developed for U-Net architectures, leaving Transformer block designs in DiTs largely unexplored. Accordingly, we present DiTCloak, which optimizes perturbations at both the latent diffusion and DiT structural levels. At the latent diffusion level, we study how guidance interacts across VAE encoding and diffusion prediction, revealing that guiding both toward a shared target pattern is more effective, thereby motivating our target-guided dual alignment objective. At the DiT structural level, token relation anchoring reshapes inter-token dependencies according to the target pattern, limiting the learning of subject-specific local structure. Meanwhile, we disrupt multi-head attention within Transformer blocks to impair visual information aggregation in DiTs, forming the multi-head attention reorientation objective. Together, these objectives are optimized by alternating surrogate adaptation with projected gradient descent (PGD). Experiments on CelebA-HQ and VGGFace2 across diverse personalization schemes and DiT architectures demonstrate that DiTCloak outperforms nine state-of-the-art defenses in protection performance.

---


### 286. [Stress testing clinical time-series prediction models under missing data: retained discrimination does not ensure reliable risk probabilities](https://arxiv.org/abs/2612.32973)

**<font color=#1a73e8>作者：</font>** Md Saiful Arefin, S M Asiful Islam Saky, Mohammad Saiful Islam  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> After deployment, deep learning risk models using electronic health record (EHR) time series may stop receiving laboratory panels, periods of monitoring or entire variables. Clean test performance does not show whether a frozen pipeline still ranks patients well or gives reliable risk probabilities. We present a pipeline-agnostic stress-testing protocol for such missingness shifts. Five removal-only operators delete recorded measurements over prespecified severity grids, the realized removal fraction is recorded, and models, calibrators and scenarios remain fixed. We evaluated ten pipelines on two intensive care tasks, future sepsis (PhysioNet 2019 Challenge) and in-hospital mortality (eICU Collaborative Research Database), with five retraining replicates. At similar removal fractions, losing whole variables reduced the area under the precision-recall curve (AUPRC) more than losing individual entries for every pipeline on both tasks. Training with simulated measurement loss increased the mean-stress AUPRC of the missingness-aware GRU-D network by 0.0097 for sepsis and 0.0398 for mortality, in all five replicates. Without post-hoc calibration, every pipeline had worse log loss than a prevalence-only reference even on clean data, consistent with class-weighted training. Platt scaling fitted on clean data improved probability quality, yet at 90% variable removal the replicate-mean log loss of all ten pipelines exceeded the reference on both tasks, in one case marginally, while AUPRC remained above the prevalence. We recommend that robustness evaluations report severity profiles by loss mechanism, realized removal, worst-case conditions and probability metrics against a reference. All perturbations were synthetic; real-world shifts and clinical utility require separate validation.

---


### 287. [Measuring the Influence of Additional Data: Asymptotics of Posterior Loss Covariance and Variance in Singular Models](https://arxiv.org/abs/2612.32978)

**<font color=#1a73e8>作者：</font>** Fumito Nakamura, Shohei Matsugu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Continual fine-tuning of large models on data from a different environment can cause catastrophic forgetting of previously learned tasks. Quantifying the influence of additional data before training could inform decisions about how much past data to mix in and how strongly to weight the additional data. As a first-order, local measure of this influence, we study the covariance between the losses on the original and additional data, and the variance of the loss on the additional data, under the Bayesian posterior distribution given the original data. For regular models, their asymptotic behavior can be computed with a Gaussian approximation to the posterior, but it is not yet well understood for singular models, including hierarchical models. We consider the case where the expected loss on the additional data is dominated by a constant multiple of that on the original data. Under absolute continuity and analyticity conditions, we prove that the two expected losses can be written in a common form after resolution of singularities, and we prove identities for this covariance and variance that hold exactly under the renormalized posterior, a limiting form of the posterior. Under additional convergence assumptions, we derive asymptotic formulas for the covariance and variance averaged over the data and identify their leading coefficients. We do not verify these assumptions for any singular model in this version. In these formulas, the part of the averaged variance that is quadratic in the sample-size ratio is not determined by the average ratio of the two expected losses alone. We also give a design for numerical comparisons in small-scale reduced-rank regression.

---


### 288. [ALWM: Accessible Latent World Modeling for Video Event Prediction](https://arxiv.org/abs/2612.32982)

**<font color=#1a73e8>作者：</font>** Daiqing Wu, Junqiao Wang, Yuman Wang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video event prediction requires models to infer future events from observed video contexts, demanding internal world representations that support anticipation beyond basic perception. Existing approaches express these representations through textual descriptions or synthesized visual futures, but the former may omit predictive visual cues, while the latter incurs the cost of reconstructing incidental appearance details. Latent-space reasoning offers a compact alternative, yet accompanying textual context can overshadow latent states, risking a functional collapse back into language-space reasoning. To address this limitation, we develop a three-stage training framework comprising future latent alignment, latent-to-language decoding, and joint latent prediction and decoding. This framework yields ALWM (Accessible Latent World Modeling), a model that both encodes predictive event semantics in latent states and effectively uses these representations in downstream reasoning. Extensive experiments on FutureBench and TwiFF-Bench, complemented by analyses of latent representations and model behavior, demonstrate improved latent encoding and utilization, with performance gains extending from training-aligned extrapolation to interpolation and open-ended question answering. We hope these findings inform more effective internal world modeling for visual understanding and reasoning. Code: this https URL.

---


### 289. [Structure-aware Compression Diffusion Models](https://arxiv.org/abs/2612.32987)

**<font color=#1a73e8>作者：</font>** Bohui An, Sinno Jialin Pan, Zhongqi Lu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> The conventional reverse diffusion process focuses on the log-likelihoods based denoising, which may neglect the intrinsic laws in the natural world. In this work, we propose the Structure-aware Compression Diffusion Models (SCDM), with a novel reverse diffusion process that enforces the lifting and compression operation towards learning the low-dimensional structures of the original data. Our SCDM outperforms the conventional diffusion models on both physical datasets and image datasets. Besides, the experiments demonstrate that the low-dimensional structures learned by SCDM align well with scientific theories in several physical data generation tasks.

---


### 290. [From Black-Box Power Laws to Geometric First Principles: Deriving Neural Scaling Laws via Dynamic Extremum Mapping and Null-Space Capacity](https://arxiv.org/abs/2612.32998)

**<font color=#1a73e8>作者：</font>** Shengjian Chen  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Empirical scaling laws reveal that deep neural network test loss decays predictably as a power law in parameter count $N$, dataset size $D$, and compute $C \approx 6ND$. However, existing theoretical accounts rely largely on infinite-width limits or linearized kernel spectra, leaving open how finite parameter budgets and response-surface geometry govern scaling transitions. Building upon the Homogeneous Extremum Solver (HES) framework, we derive neural scaling laws from geometric first principles. By combining Riemannian manifold covering bounds with second-order local flatness ($\nabla_x h = 0$), we prove that stationary extremum alignment doubles the data scaling exponent from $\alpha_D^{\mathrm{std}} = 1/d_{\mathrm{int}}$ to $\alpha_D^{\mathrm{HES}} = 2/d_{\mathrm{int}}$, while minimum-norm null-space selection drives excess spatial Hessian curvature down toward an intrinsic manifold floor $\kappa_\infty$. Furthermore, rank-nullity conservation identifies an exact phase boundary $P_{\mathrm{eff}}(N) = d_{\mathrm{int}} M_{\mathrm{anc}}(D)$ separating over-parameterized alignment from capacity saturation, yielding quantitative compute-optimal allocation rules. Controlled manifold experiments verify our double-exponent scaling, curvature decay, and $(N,D)$ phase transitions.

---


### 291. [360FST: Fusing Spherical and Style LoRAs for Stylized 360-Degree Panoramic Image Generation](https://arxiv.org/abs/2612.33018)

**<font color=#1a73e8>作者：</font>** Hai Wang, Mingzhi Dong, Stanislav Frolov 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> LoRA facilitates efficient customization of large text-to-image diffusion models and has inspired extensive research on composing multiple LoRA modules for content-style fusion in the perspective image domain. However, when these composition methods are applied to fusing a style LoRA with a spherical LoRA, which enforces global geometric structure required for 360-degree panoramic image synthesis, they often fail to faithfully transfer the target style due to the mismatch between perspective-trained style representations and the geometry-constrained panoramic generation domain. To address this, we propose \emph{360FST}, a simple yet effective spherical-style LoRA composition method leveraging prompt rearrangement and feature injection via a dual-branch diffusion architecture. By injecting style-relevant features into a geometry-enforcing spherical branch, \emph{360FST} enables high-fidelity stylized 360-degree panoramic image generation. Experiments show that \emph{360FST} outperforms existing LoRA composition strategies in balancing geometric fidelity and stylistic expressiveness. Code is available at this https URL.

---


### 292. [Towards Foundation Search Models for Routing Problems: A Constraint-Handling Perspective](https://arxiv.org/abs/2612.33022)

**<font color=#1a73e8>作者：</font>** Jiayuan Ding, Jieyi Bi, Yining Ma 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Recent advances toward foundation models for Vehicle Routing Problems (VRPs) predominantly focus on constructive methods, often overlooking the superior optimality of iterative search backed by decades of heuristic wisdom. While Learning-to-Search (L2S) offers a powerful alternative, its extension to multi-task routing is severely impeded by an inability to handle complex, heterogeneous constraints. To overcome this limitation, we propose a constraint-handling framework that systematically enhances the L2S paradigm across three perspectives. First, to restructure the search space, we introduce an adaptive dimensionless near-feasible region to safely guide exploration across an unmasked landscape. Second, to ensure search operator controllability, we introduce a granular remove-and-reinsert operator to prevent cascading constraint violations. Finally, to advance representation, we shift the policy from reactive to foresighted by equipping it with active constraint-impact awareness, utilizing analytic lookahead features to proactively anticipate the outcomes of candidate moves before execution. Together, these designs enhance the constraint handling of single-task L2S, unlocking its potential as a unified multi-task solver. We validate our framework on the highly complex OVRPBLTW (Open-route VRP with capacity, backhaul, duration, time-window constraints) before scaling it to MT-L2S, the first L2S-based multi-task solver. Evaluated across 16 diverse VRP variants, MT-L2S consistently outperforms state-of-the-art classical and neural baselines in solution quality. Our work establishes a concrete step toward foundational search models for Neural Combinatorial Optimization. The source code is publicly available at this https URL.

---


### 293. [EvoVAD: Data-Centric Recursive Self-Improvement for Video Anomaly Detection](https://arxiv.org/abs/2612.33025)

**<font color=#1a73e8>作者：</font>** Zihao Liu, Yulin Li, Li Jiang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Real-world Video Anomaly Detection (VAD) requires detectors to adapt to dynamic environments, yet conventional models remain static during deployment. While recursive self-improvement (RSI) offers a promising solution, existing attempts face critical limitations: 1) relying on ground-truth supervision that is unavailable during deployment; 2) optimizing textual prompts, which is ineffective or impossible for lightweight detectors that remain irreplaceable in VAD; and 3) optimizing solely within training datasets, failing to adapt to unseen scenes. To overcome these limitations, we propose the first model-agnostic, data-centric RSI framework for VAD, EvoVAD, which shifts the optimizing target from prompts or memories to data. Guided by training-free uncertainty estimation, the proposed framework selects videos with high prediction uncertainty during deployment, and an Evolver Agent analyzes the scene and frame-level uncertainty to diagnose potential causes of misjudgment and synthesizes videos with different activities in the same scene. The synthesized videos form a dedicated dataset targeting the model's weaknesses, which is used to fine-tune the detector and initiate the next round of self-improvement. Extensive experiments on four mainstream VAD architectures across cross-domain, open-vocabulary, and open-world paradigms demonstrate that EvoVAD consistently achieves substantial performance gains. Code and models will be released to the public.

---


### 294. [A Radical Is Where It Sits: Slot-Bound Visual-Structural Modeling for Zero-Shot Chinese Character Recognition](https://arxiv.org/abs/2612.33026)

**<font color=#1a73e8>作者：</font>** Jiayu Wang, Haoyang Fan, Jin Qian 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Zero-shot Chinese character recognition faces two long-standing difficulties: the candidate space is enormous, and most characters are rare, leaving little or no training data. Both motivate decomposing characters into shared radicals, so that unseen characters can be recognized from radicals learned in common ones. Existing methods, however, do not bind a candidate's structural slots to image regions, ignoring that a radical's visual form is tightly coupled with the slot it occupies: the radical "tian" (U+7530) fills the entire right side of "dian" (U+94BF) but only the right-bottom slot of "zi" (U+9531), and its appearance changes accordingly. Without this binding, neither difficulty is fully resolved: radical representations are imprecise, and whole-character matching drifts toward visually similar candidates when a local region degrades. We propose IDS-guided Align, Aggregate, and Disambiguate (IDS-AAD), which restores this coupling. Align binds each IDS slot to its own image region, recovering the form and position link. Since radicals recur across characters, Aggregate merges each radical into one shared prototype while typed edges preserve slot information in message passing, so unseen characters inherit trained prototypes. Disambiguate then turns these slot-wise similarities into label-free probabilities and, under a structural prior from the character's composition, rescores candidates on the few positions where look-alike characters actually differ. IDS-AAD raises average handwritten zero-shot accuracy from 61.62% (re-implemented GRSTR) to 67.73%, retains its gains under localized corruption, and improves practical rare-character and line-OCR recognition. We release our code, models, and extended version at this https URL.

---


### 295. [ShiftBench: Why the Type of Shift Matters in Continual Reinforcement Learning](https://arxiv.org/abs/2612.33029)

**<font color=#1a73e8>作者：</font>** Haosen Shi, Changnan Xiao, Sinno Jialin Pan  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Continual reinforcement learning agents face distinct forms of non-stationarity, from changing reward objectives to shifting environment dynamics and cross-game transitions. Existing benchmarks often conflate what changes across tasks with the task information provided to the agent, leaving it unclear which factor accounts for observed performance differences. We introduce ShiftBench, a diagnostic benchmark that isolates these two dimensions on a shared recurrent Q-learning backbone. ShiftBench pairs four fixed task streams (the cumulative-reward, disjoint-reward, and environment-shift Craftax streams and a recurring MinAtar stream) with three task-information protocols (task-aware, task-unaware, and task-agnostic). Across this grid, we evaluate replay-based, parameter-based, and option- and skill-guided methods under a unified training and evaluation pipeline. Diagnostic comparisons indicate that method rankings do not transfer reliably across shift types, and that providing task identifiers can improve final performance under one shift while degrading it under another. Rankings also depend on evaluation design, reversing between immediate phase-end performance and final return as well as under different weightings of repeated tasks. ShiftBench provides a controlled foundation for diagnosing how continual reinforcement learning methods respond to distinct shifts, information regimes, and evaluation choices.

---


### 296. [BVHMesh: Face-First Mesh Generation on a Bounding Volume Hierarchy](https://arxiv.org/abs/2612.33031)

**<font color=#1a73e8>作者：</font>** Si-Tong Wei, Ran Dan, Enyu Luo 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Artist-style meshes are compact and editable, but generating their continuous geometry and irregular connectivity efficiently remains challenging. Field-based methods extract dense tessellations, whereas autoregressive methods directly generate compact meshes but decode sequentially. Recent flow-based methods generate vertices in parallel and then recover faces from predicted connectivity, where edge errors can propagate into invalid surfaces. We introduce BVHMesh as a face-first flow-based framework that decodes triangles in parallel and stitches them into a mesh. To make triangle prediction tractable, we organize triangles in an octree-aligned bounding volume hierarchy (OctBVH). Its nested boxes provide local coordinate frames for coarse-to-fine geometry prediction, while octree alignment allows sparse convolutions to process the hierarchy. A hierarchical VAE and conditional flow matching generate triangle soups from point clouds or images. EdgeMatch then recovers connectivity through learned half-edge matching with explicit checks against non-manifold edges, duplicate faces, and collapsed triangles. On Toys4K, BVHMesh achieves state-of-the-art VAE reconstruction and artist-mesh generation under both point-cloud and image conditioning. In point-cloud generation, its non-manifold edge ratio is zero versus 11.50% for MeshFlow, while inference takes about 15 seconds per mesh even beyond 10,000 faces. The code and trained models are available at this https URL.

---


### 297. [Proactive Machine Unlearning](https://arxiv.org/abs/2612.33032)

**<font color=#1a73e8>作者：</font>** Siddhartha Datta, Naman Goel, Reuben Binns 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We introduce Proactive Unlearning, a framework for anticipatory unlearning in personalised language models. Unlike reactive approaches, our method integrates unlearning intent prediction into inference- and training-time pipelines. An auxiliary model flags interactions likely to require future exclusion. At inference-time, this enables selective context filtering and in-context forgetting. At training-time, we isolate high-risk data using LoRA adapters, allowing targeted removal without affecting core model behavior. We also release the Proactive Unlearning Benchmark (PUB) to evaluate unlearning intent prediction. Our approach shows strong intent prediction and unlearning performance for both inference- and train-time unlearning, with minimal impact on base performance.

---


### 298. [Sader at FinReason Cup 2026: Exact Financial Computation and Audit Verification from Structured Evidence](https://arxiv.org/abs/2612.33034)

**<font color=#1a73e8>作者：</font>** Tao Yan, Wentao Song  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> When can a financial answer change even though its underlying facts stay fixed? We study two sources of variation in Sader, our submission to FinReason Cup 2026. For Task 1, reviewed programs separate exact rational calculations from rounded checkpoints. After adapting the programs to publicly visible Test questions, the system answers 927 of 928 correctly. Feeding displayed checkpoints back into the programs changes two final answers in 3,190 publicly labeled questions. Both are risk classifications that cross a decision threshold. For Task 3, we reconstruct financial facts from XBRL documents and rank eligible sign repairs. The system achieves 93.97% Test accuracy (639/680), with 23 of 41 errors in dimensional verification. Among 46 queries with multiple candidate values, reordering facts changes the prediction for ten. Fixing the rank among eligible values reduces this count to two. Fixing only the position among all target facts leaves eleven sensitive queries. All 13 candidate pairs in the public ranking subset tie in label frequency. These findings show why measuring order sensitivity adds information that accuracy on ambiguous labels cannot provide.

---


### 299. [MSS-Trans-Net: Multitask semi-supervised learning with transformer-based network for breast cancer diagnosis in ultrasound scans](https://arxiv.org/abs/2612.33036)

**<font color=#1a73e8>作者：</font>** Mehreen Kanwal, Yunsik Son  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Breast ultrasound lesion analysis is complicated by speckle, low contrast, and variable lesion morphology, and most deep learning methods treat lesion segmentation and diagnostic classification as separate problems. We propose MSS-Trans-Net, a segmentation-prioritized multitask framework that couples label-free appearance learning with lesion-level and image-level supervision. A shared hybrid CNN-transformer encoder feeds four branches: masked-image reconstruction, lesion segmentation, diagnostic classification, and auxiliary relative-area regression. Self-supervised learning (SSL) first adapts ImageNet-initialized features by reconstructing masked patches of training images with annotations withheld, including normal images. Semi-supervised multitask learning (SML) then optimizes all four branches jointly, with segmentation as the primary objective and reconstruction retained as an auxiliary signal. The framework is compared with 15 locally trained segmentation baselines and an adapted SSMT-Net on the Breast Ultrasound Images (BUSI) dataset under five-fold evaluation with shared test partitions, supported by component ablation and an unmasked-reconstruction control. Cross-dataset behavior is examined on a patient-disjoint BUS-BRA test set under direct transfer, limited-target fine-tuning, and full target training. MSS-Trans-Net achieves the highest mean overlap among the compared methods on BUSI and under full BUS-BRA training, reaching 86.42% and 92.59% Dice similarity coefficient, respectively, alongside 97.44% three-class accuracy on BUSI. Each ablation step improves segmentation, masked reconstruction outperforms its unmasked control, and BUSI-trained models achieve the strongest overlap without target training. These results suggest that coordinating appearance, extent, and diagnostic learning can improve breast ultrasound lesion delineation and cross-dataset generalization.

---


### 300. [From Undersampled to Diagnostic: Flow-Translated Embeddings for Knee Pathology Classification in Accelerated MRI](https://arxiv.org/abs/2612.33037)

**<font color=#1a73e8>作者：</font>** Noa Cahan, Liron Ashlag, Hayit Greenspan  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Accelerated magnetic resonance imaging (MRI) reduces acquisition time but can degrade clinically relevant image information, potentially affecting downstream diagnosis. In this work, we study knee pathology classification from highly undersampled MRI, focusing on multiple clinically relevant findings including meniscus tear, cartilage pathology, and anterior cruciate ligament (ACL) abnormality. Rather than reconstructing fully sampled images or training task-specific classifiers directly on degraded inputs, we propose KNEE: Knowledge-guided Neural Embedding Enhancement, a latent-space framework for recovering diagnostic representations from undersampled MRI. KNEE learns a flow-based transformation that maps undersampled embeddings into the diagnostic embedding space of fully sampled MRI, enabling downstream classification using representations that better preserve pathology-relevant information. We evaluate KNEE on accelerated knee MRI across multiple pathology classification tasks and compare it with classifiers operating directly on undersampled representations as well as alternative embedding translation methods. Our results demonstrate that KNEE provides an effective alternative to image reconstruction, preserving diagnostic performance under aggressive undersampling while avoiding the computational cost of reconstructing high-quality images.

---


> [!TIP]
> 当前位于：**251-300**（第 6/14 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | **251-300** | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-600](./part-12.md) | [601-650](./part-13.md) | [651-655](./part-14.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
