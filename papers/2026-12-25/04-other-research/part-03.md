# 📦 其他研究 | 2026年12月25日

> 本类共 **287** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**101-150**（第 3/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | **101-150** | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-287](./part-06.md)

---

### 101. [The Tell in the Ring: Rethinking Monero's Ring Privacy via Mining Rewards](https://arxiv.org/abs/2612.38402)

**<font color=#1a73e8>作者：</font>** Qishuang Fu, Hang Zheng, Yuexin Xiang 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Monero hides the true spend of each input among ring members (16 by default). Yet mining rewards expose extra public information: (i) Coinbase reward amounts are public, and (ii) P2Pool payout records reveal the recipient addresses of reward outputs. We empirically track those reward outputs in regular transaction rings using Monero main-chain data and public P2Pool records from Aug. 2022 to Jun. 2026, covering 36.9M transactions and 78.2M input rings. Surprisingly, P2Pool outputs account for only 4.65% of ring members but appear in 55.92% of regular transactions. We further identify two privacy leakages from this public reward metadata. First, public reward amounts deterministically exclude 730,753 candidates across 608,458 single-input transactions, shrinking four 16-member rings to eight candidates each (half!). Second, public payout addresses reveal cross-ring linkage: in 52.09% of eligible multi-input transactions, same-address candidates exactly match that address's latest mature reward batch, compared with 1.89% expected under random selection. Our results show that mining rewards leave a persistent tell in Monero rings, greatly weakening claimed ring privacy.

---


### 102. [Lensless Live: Real-Time Imaging with an Off-the-Shelf Camera](https://arxiv.org/abs/2612.38406)

**<font color=#1a73e8>作者：</font>** Hodaka Kawachi, Jose Reinaldo Cunha Santos A. V. Silva Neto, Tomoya Nakamura  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Mask-based lensless cameras replace the imaging lens with a thin coded mask and reconstruct the scene computationally. Many prototypes are built on bare image sensors and evaluated on recorded data, and the configuration and performance of a lensless camera that operates live have rarely been documented. Here, we report a live lensless imaging system built on an off-the-shelf interchangeable-lens camera. A coded amplitude mask is attached to the lens mount in place of the lens, and the camera body and sensor are used without modification. Each frame is reconstructed by Wiener filtering with a calibrated point spread function (PSF) and refined in a single forward pass by a pretrained null-space diffusion distillation (NSDD) model. With a Sony $\alpha$7S~III, the system produced 1.8 new reconstructions per second; Wiener filtering and NSDD inference together took only 73~ms per frame, and the longest stage was the capture and transfer of a still image. The finest resolved stripe period was approximately 61~arcmin per line pair, and a horizontal field of view of $40^\circ$ was verified in the Wiener reconstruction. The NSDD model, although trained with a different sensor and mask, could be used for physical objects without retraining once the PSF was calibrated for our system.

---


### 103. [Predicting a Tennis Player's Skill Level Without Seeing the Player](https://arxiv.org/abs/2612.38414)

**<font color=#1a73e8>作者：</font>** Mochamad Rizal Fauzan, Purit Hongjirakul, Doan Pham Thao Nhu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> THETIS is a public tennis dataset with 31 amateurs and 24 experienced players, and its two groups invite experiments on recognising skill from video. We audit this use with five-fold cross-validation on unseen players. A logistic regression that sees only two narrow strips at the left and right edges of one frame, downscaled to 64 by 48 pixels, predicts the group with 89.9% accuracy (majority class 56.4%) and gets 50 of the 55 players right. A graph convolutional network on the player's skeleton reaches 79.7%, and the best of nine skeleton models 84.4%. The strips still give 92.8% when fitted and tested on the clips in which no detected person reaches them, and 86.9% within the main recording hall. They give 19.8% on six stroke classes, below the majority level of 25.0%. The group label is therefore entangled with the recording conditions, and accuracy on it does not show that a model judges skill. On stroke recognition the graph network reaches 79.4% and falls to 55.7% on a single frame, while a graph-free temporal network of similar size reaches 85.9%. Occlusion shows that the arms in the middle of the swing carry the decision. Finally, we report 12 pairs of video files with duplicated frames, one of them filed under both an amateur and an experienced player. The study covers one dataset and, of its modalities, only the RGB videos.

---


### 104. [Temporal Rules and Model Explanations for Threat Hunting: A Comparative Study](https://arxiv.org/abs/2612.38429)

**<font color=#1a73e8>作者：</font>** Nikolaos Kekatos, Priyanka Sinha, Antonio Anastasio Bruto da Costa 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> A threat hunt starts from a hypothesis that an analyst can read, run and refute. In this paper, we study whether rules learned from labelled network traffic can serve as such hypotheses. We compare a temporal rule miner (PSI-Miner), a rule-list learner (RIPPER), a shallow decision tree, gradient boosting explained by SHAP, Anchors, and an exhaustive search over two-step rules. Each rule is compiled to SQL and scored as a hunt query on hosts not used for training. On synthetic traffic in which only the order of two events separates attacking from benign hosts, every method that sees event order recovers it, and no method on per-host summaries does. A host-level score can still hide missed events. When the delay between the two events varies, the mined rule finds almost every attacking host but misses every attack instance with a long delay. On a labelled backbone trace from the MAWI archive, gradient boosting on per-host summaries gives the best model, and a shallow tree on the same summaries gives the best executable query. Most labelled hosts are servers that answer flagged clients, and the temporal rules there capture how close two events are in time and ignore their order. The mined rules are short enough to read in full and run over a backbone-sized table in seconds.

---


### 105. [A two-stage MCTS framework for multi-vibrator routing and activation-time scheduling under TD rule constraints](https://arxiv.org/abs/2612.38432)

**<font color=#1a73e8>作者：</font>** Li Long, Chunxia Zhang, Shangyi Gao 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Efficient vibrator routing and activation-time scheduling are central to improving the productivity of vibroseis acquisition. In this problem, the required temporal separation between activations depends on the spatial distance between source points, leading to tightly coupled routing and scheduling decisions. The resulting problem can be viewed as a variant of the multi-depot open vehicle routing problem with additional disjunctive constraints on activation start times. This paper investigates the multi-vibrator routing and activation-time scheduling problem in vibroseis acquisition and formulates a mixed-integer linear programming model to minimize the makespan. To address the computational complexity arising in large-scale scenarios, we develop a two-stage optimization framework. In the first stage, a constrained deterministic annealing (CDA) algorithm is used to decompose the original problem into depot-oriented and workloadbalanced clusters. In the second stage, Monte Carlo tree search (MCTS) is employed to construct localized vibrator routes. To evaluate candidate routes, a TD-aware activation-time scheduling subproblem is solved, and the resulting makespan is incorporated into the MCTS reward function to guide route exploration. Experimental results on field vibroseis acquisition datasets show that the proposed framework significantly reduces both route length and completion time compared with expert-designed routes, demonstrating its effectiveness for large-scale vibroseis acquisition operations.

---


### 106. [Sampling by Target-Neighborhood Sensitivity for Accelerated Implicit Neural Representations](https://arxiv.org/abs/2612.38443)

**<font color=#1a73e8>作者：</font>** Wei Zuo, Bingyang Cheng, Chen Zhang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Implicit Neural Representations (INRs) learn underlying continuous target functions from discrete observations, but full-coordinate training is typically time-intensive. To this end, we introduce Sampling by Target-Neighborhood Sensitivity (STaNS), a lightweight strategy that dynamically samples an informative coordinate subset for accelerated INR training. Our key insight is simple: we view each observed coordinate as a target-neighborhood (TaN) representative of the underlying continuous target function. To characterize the local informativeness of a representative, we define TaN mismatch as the discrepancy between the current INR prediction anchored at that coordinate and target values at locally offset coordinates. We then define TaN sensitivity as the worst first-order growth of this mismatch as the offset becomes infinitesimal, capturing how rapidly the anchored prediction loses consistency with the local target behavior. During INR training, STaNS dynamically updates coordinate-wise \emph{TaN scores} derived from the closed-form TaN sensitivity for probabilistic sampling, prioritizing informative coordinates to accelerate training. Validated across audio, image, shape, and neural radiance field (NeRF) reconstruction tasks, STaNS establishes state-of-the-art INR acceleration, reducing time-to-quality by up to $23.41\%$ over existing samplers and delivering up to $3.74\times$ speedup over full-coordinate training.

---


### 107. [Anomaly Detection in Industrial Settings: Are Autoencoders Still Enough?](https://arxiv.org/abs/2612.38447)

**<font color=#1a73e8>作者：</font>** Dennis Rotondi, Leonardo Lavalle  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Anomaly detection is a rapidly growing field, and Autoencoders have become a widely adopted method for identifying anomalous samples through the use of a threshold on the reconstruction error. In this study, we introduce a novel extension of Convolutional Autoencoders to address the challenge of handling datasets with multiple categories, such as the MVTec AD dataset containing industrial products. Previous solutions for this benchmark have utilized separate models for different sub-categories, like objects and textures. Our approach instead utilizes a single model, trained on all classes simultaneously, with the incorporation of denoising and contractive strategies to improve anomaly detection performance. Additionally, a classification module is integrated on the latent space to determine the optimal threshold for each class, resulting in a significant improvement of over 1.5 times compared to the baseline model.

---


### 108. [ZPressor++: Adaptive Bottleneck-Aware Compression for Scalable Feed-Forward NVS](https://arxiv.org/abs/2612.38455)

**<font color=#1a73e8>作者：</font>** Weijie Wang, Donny Y. Chen, Zeyu Zhang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Feed-forward novel view synthesis (NVS) generally follows two paradigms: explicit 3D Gaussian Splatting (3DGS) and latent NVS transformers. Although effective under sparse inputs, both degrade sharply as view density grows. Pixel-aligned 3DGS predicts redundant per-pixel primitives that amplify minor cross-view depth errors into double surfaces, floaters, and out-of-memory failures, whereas dense self-attention in latent NVS suffers quadratic slowdown and attention dilution. Existing compression strategies either rely on fixed anchor budgets and clean camera poses or rebuild target-aware merge trees for each query camera, limiting adaptability to varying scene coverage and pose noise while preventing reusable global 3DGS construction. To address these limitations, we present ZPressor++, a pose-free and query-agnostic view compression framework applicable to both explicit 3DGS and latent NVS. Operating solely on encoded visual features, ZPressor++ constructs a multi-scale spherical RBF similarity matrix and determines the required anchor count from its exponential spectral entropy. Using the same kernel, it selects anchors via deterministic maximum coverage and links each anchor to a bounded overlapping neighborhood of visually similar support views. Cross-view features are then fused with log-affinity attention bias through compression-ratio-conditioned AdaLN-Zero blocks and a zero-initialized residual gate. Across six explicit 3DGS and latent NVS backbones on DL3DV-10K, RealEstate10K, and zero-shot ACID up to 120 input views, a single checkpoint per backbone eliminates memory exhaustion and adapts anchor capacity automatically without retuning. It also substantially accelerates dense latent NVS rendering while consistently improving reconstruction fidelity. Video results, code, and pretrained checkpoints are available at this https URL.

---


### 109. [VCSplat: Learning Geometry through View-Consistent Color Estimation for Feed-Forward 3D Gaussian Splatting](https://arxiv.org/abs/2612.38456)

**<font color=#1a73e8>作者：</font>** Joonsik Nam, Suwoong Yeom, Seunggyu Choi 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Feed-forward 3D Gaussian Splatting (FF-3DGS) reconstructs 3D scenes from sparse images in a single forward pass. Despite recent advances, pose-free FF-3DGS methods exhibit a counterintuitive behavior in which reconstructed scenes often reproduce their input context views no better than unseen target views. We propose VCSplat, an FF-3DGS framework that predicts cameras and geometry while recovering colors through a parameter-free differentiable solver layer. Exploiting the linearity of Gaussian rendering with respect to color, this layer jointly solves for Gaussian colors from multiple context views through regularized least squares. Moreover, differentiating through this solver enables VCSplat to learn geometry while accounting for its effect on the colors that best fit the context observations. Experiments across three datasets show improved results in most evaluated settings. Our color solver also improves novel-view PSNR of existing FF-3DGS models without retraining, while learning geometry through the solver yields further gains over applying the solver to regression-trained geometry. VCSplat additionally achieves substantially improved context-view reconstruction fidelity.

---


### 110. [DRIFT: Supporting Progressive Integration of Social Media Discoveries into Evolving Travel Plans](https://arxiv.org/abs/2612.38459)

**<font color=#1a73e8>作者：</font>** Xinfang Tian, Zheng Ju, Yi Shan 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Travel itineraries continue to evolve as travelers discover new places and activities through social media and other online sources. Existing tools support place extraction and itinerary generation, but offer limited support for assessing and integrating new discoveries into evolving plans. A formative study identified three challenges: preserving source context and reasons for interest, assessing consequences for the current itinerary, and coordinating changes across interdependent itinerary elements. We present DRIFT, a prototype system that supports progressive integration by transforming selected content into editable, source-linked planning candidates, projecting their prospective effects on the current itinerary, and separating proposed revisions from accepted changes. A within-subjects study (N=12) found higher itinerary satisfaction and lower perceived workload with DRIFT. These findings highlight the value of progressive discovery integration and consequence-aware itinerary revision during continued browsing.

---


### 111. [Padong: Continuous-Time Wave Sequence Architecture for Asynchronous Trajectories and Oscillatory Systems](https://arxiv.org/abs/2612.38462)

**<font color=#1a73e8>作者：</font>** Byunggu Yu, Justin Kim  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Real-world continuous trajectories and oscillatory signals unfold over asynchronous physical time, yet prevailing sequence architectures either assume a rigid discrete clock or incur heavy sequential latency from iterative numerical differential equation solvers. To attack these conceptual limitations, we introduce Padong (pronounced pah-dohng), a solver-free continuous-time wave sequence architecture for asynchronous trajectories and oscillatory systems. Within each layer, non-local damped wave interference (PadongInterference) propagates phase-resonant signals across arbitrary elapsed gaps $\Delta\tau_{ij} = \tau_i - \tau_j$, while consecutive associative wave integration (DAWINLinear) advances local quadrature states in $\mathcal{O}(\log L)$ parallel depth. Theoretically, we prove that standard rotary position embedding (RoPE) attention logits emerge identically as the frictionless, uniform-grid boundary limit ($\gamma_h \to 0^+$, $\tau_i = i$) of Stage 1 damped wave interference, and we establish strict continuous-time causality and bounded wave-state stability under positive minimum sampling intervals. Across 12 parameter-matched benchmark tasks (10 seeds) against nine comparators and ablations---Padong-Linear, Padong-Undamped, DAWIN-Transformer, Time-Transformer, RoPE-Transformer, ContiFormer, GRU-D, Mamba, and S5---Padong achieves the lowest error on real-world pedestrian motion forecasting (0.1710 ADE, 10/10 seed wins over all 7 external comparators, $p < 0.001$) and out-of-range damped oscillator extrapolation (0.4028 NRMSE), preserves long-horizon ($L = 512$) wave recall (0.1378--0.1525 NRMSE), exhibits strong $\Delta t$-intervention sensitivity (+529.98% error shift vs. +0.13% on a $\Delta t$-irrelevant control), and accelerates $L = 4,096$ forward inference by 2.98x over ContiFormer (with 66.6% lower peak VRAM) and 9.43x--30.04x over reference PyTorch recurrences.

---


### 112. [A Memory-Efficient Convolutional Backbone for Operator Learning on Structured Grids](https://arxiv.org/abs/2612.38464)

**<font color=#1a73e8>作者：</font>** Kyoungjin Jung, Dongwook Shin  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We introduce a new convolutional backbone for memory-efficient operator learning on structured grids. Each block maintains a fixed hidden width through repeated cycles of standard, depthwise, and pointwise convolutions. A linear pointwise projection at the end of each block reduces its output to a single scalar field for the next block. With blockwise activation recomputation, the proposed backbone uses 96\% less peak memory than U-Net in the training benchmark on the finest two-dimensional grid tested. On a fixed two-dimensional grid, we show that a single local convolutional block can approximate a sparse layer with finite element connectivity uniformly on compact input sets and that the network satisfies a conditional stability bound. Ablation studies examine the convolution types, block count, hidden width, and number of cycles per block. In two-dimensional Poisson experiments, DeepONet with the proposed branch achieves the lowest relative $H^1$ error with the fewest parameters among the three models tested. As a coefficient predictor in NeuFENet and FE-CON, the backbone attains errors close to the finite element discretization error with substantially fewer parameters than U-Net. For a three-dimensional Poisson problem, the proposed model's error also closely follows the FE discretization error. A single coarse-grid Poisson model provides the initial parameters for deeper fine-grid models across four target problems, including the nonlinear Ginzburg--Landau equation. Parameter transfer reduces the estimated target training time to the baseline loss threshold by 26--70\% with comparable test errors.

---


### 113. [OASIS: An Open-dimension Assessment System for Image Scoring via Definition-Driven Visual Evidence Learning](https://arxiv.org/abs/2612.38465)

**<font color=#1a73e8>作者：</font>** Chenghao Li, Liangjiang Chen, Yasong Wang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Image filtering and vision-system monitoring require application-specific criteria that may change after an assessment model has been trained. However, models trained for predefined assessment objectives offer limited flexibility when new criteria are introduced. To address this limitation, we study open-dimension image scoring, in which a model predicts a continuous score from an image and a natural-language evaluation definition. The focus is on criteria not used as scoring targets during task-specific training, with model parameters fixed at inference. To this end, we propose OASIS (Open-dimension Assessment System for Image Scoring), a two-stage framework that connects evaluation definitions, criterion-relevant visual evidence and continuous scores. Specifically, definition-conditioned descriptive supervision is first used to guide the model toward visual evidence relevant to the specified criterion. The model is then trained for scoring with semantics-preserving definition augmentation and ordinal distribution learning, which encourage reliance on definition content and account for the ordering and distance between score levels. To support training and evaluation, we construct MD61, comprising 40 base dimensions with scores and evidence descriptions curated through a Score-and-Rank Verification Process, and 21 held-out dimensions annotated by five computer vision experts. Experimental results on the held-out dimensions show that OASIS outperforms evaluated baselines, such as conventional and language-driven image quality assessment (IQA) methods, and achieves an overall PLCC/SRCC of 0.829/0.823. Further experiments demonstrate that its scores correlate with downstream vision performance under controlled image degradations and that multidimensional supervision improves cross-dataset transfer on conventional IQA benchmarks.

---


### 114. [ProtoCIL: Class-Incremental Learning for Protein Representations with Adaptive Prototypes](https://arxiv.org/abs/2612.38469)

**<font color=#1a73e8>作者：</font>** Ziyuan Gao  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Protein function annotations continually expand as new enzyme classes are discovered, requiring models to incorporate new classes without retraining from scratch. Yet class-incremental learning for protein function prediction remains underexplored, especially under frozen protein encoders with highly heterogeneous embedding geometries. We present the first systematic benchmark for protein class-incremental learning, covering two enzyme datasets, five frozen protein encoders, and thirteen representative CIL baselines. Our benchmark reveals that no fixed-granularity approach, whether shared covariance, random projection, or learned subspace, scales reliably across encoders and class counts. We propose ProtoCIL, a training-free prototype method that adaptively decides how many covariance groups to share over frozen protein embeddings for Mahalanobis classification. ProtoCIL derives its target group count from intrinsic rank and sample size, then refines groups incrementally through validation-based splits as new classes arrive. ProtoCIL achieves the highest average accuracy on both datasets, 74.9% on Enzyme Reaction and 72.9% on EC Number. These results demonstrate that adapting the number of shared covariance groups to each encoder provides an effective principle for protein class-incremental learning.

---


### 115. [RoboGeo: Benchmarking Camera-Geometry Robustness in Multi-Camera BEV Perception](https://arxiv.org/abs/2612.38470)

**<font color=#1a73e8>作者：</font>** Jeongtae Kim, Giyong Moon, Chanyoung Lee 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multi-camera bird's-eye-view (BEV) perception models are commonly trained and evaluated on a fixed camera rig. However, real deployment may involve camera-mounting changes on the same vehicle or transfer to different vehicle platforms. Existing evaluations rely on proxies rather than reproducing such camera-geometry changes. Extrinsic-only perturbation leaves the input images unchanged, whereas cross-domain generalization entangles camera geometry with domain shift. We introduce RoboGeo, a CARLA-based benchmark for camera-geometry robustness in multi-camera BEV perception. RoboGeo re-renders the same scenes under changed camera geometry, producing geometrically consistent image-extrinsic pairs. We define three diagnostic conditions that separate extrinsic-only perturbation, viewpoint change with base extrinsics, and viewpoint change with the corresponding extrinsics. RoboGeo provides two protocols, viewpoint perturbation and cross-platform transfer to the SUV and Bus layouts. Robustness under each is quantified by the mean Viewpoint Robustness Score (mVRS) and the Cross-Platform Transfer Score (CTS), respectively. We benchmark representative BEV segmentation and 3D object detection models, providing insights into the relationship between view transformation and camera-geometry robustness. Project page: this https URL

---


### 116. [Safety-Aware Multi-Objective GIT-BO for High-Dimensional Treatment-Protocol Optimization](https://arxiv.org/abs/2612.38472)

**<font color=#1a73e8>作者：</font>** Aidos Taiyr, Ramazan Nabidolla, Hari Mohan Rai  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Insulin-pump settings for type 1 diabetes are tuned by slow trial and error, and a wrong setting can cause hypoglycaemia. We treat the tuning of 32 pump settings as a constrained two-objective black-box problem: maximise time in range, minimise glycaemic variability, and keep time below range at or under 4%. Our method, SAMO-GIT-BO, extends GIT-BO, a high-dimensional Bayesian optimiser built on the tabular foundation model TabPFN v2, with Chebyshev scalarisation, a subspace from both objectives, and a TabPFN safety classifier that weights and filters candidates. In the simglucose simulator (three virtual adults, five seeds each), SAMO-GIT-BO makes $4.5 \pm 1.4$ unsafe evaluations per 100-step run against $16.0 \pm 5.1$ for unconstrained GIT-BO, a 3.6-fold reduction ($p_{\mathrm{Holm}} < 0.001$) at the same hypervolume. The GP baselines qNEHVI and qParEGO remain stronger at this dimension. As a classifier, the TabPFN safety model reaches ROC-AUC $0.941 \pm 0.036$ on unseen patients and is the best of five models with 20-100 training points, but at a 0.5 threshold it still misses 42% of unsafe protocols (mean over the three held-out patients). All results come from simulation.

---


### 117. [Right Feature, Right Place: Residual-Driven Construction of Cauchy-Adaptive Physics-Informed Neural Networks](https://arxiv.org/abs/2612.38473)

**<font color=#1a73e8>作者：</font>** Xin Li, Yunyang Li, Zhihong Jeff Xia  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> At finite network size, physics-informed neural networks must represent distinct spatial structures that coexist and evolve. We introduce Cauchy-Adaptive Physics-Informed Neural Networks (CAPINN), which use PDE residuals to jointly select feature families, locations, and scales from a supplied Cauchy, tanh-derived, and Gaussian dictionary. Selected geometry is frozen, coefficients are jointly refitted, and bases are reconstructed across time intervals without interior solution labels. Candidate evaluation is parallelized on GPUs. Experiments span one- and two-dimensional PDEs and structured 5D-100D radial benchmarks. CAPINN reaches relative $L^2$ errors below $10^{-6}$ on Benjamin-Ono and Peregrine rational waves, and 0.023% vector-velocity error on two-dimensional sine-lid cavity flow versus 0.152% for parameter-matched Physics-Informed Gaussians. Controlled ablations distinguish dictionary access from effective construction: removing Cauchy features raises rational-wave errors by over three orders of magnitude, while fixed or random construction from the full dictionary leaves errors of 0.47-1.01 on Benjamin-Ono and wide Peregrine at budgets where residual-guided construction reaches below $10^{-3}$. Smooth heat controls select no Cauchy features, while dominant Cauchy components on rational waves align with analytic pole trajectories withheld from training. Together, these results support compact representations built through joint adaptation of feature family and geometry to spatial structure and temporal evolution.

---


### 118. [Adaptive Extraction Window Length for Quantum Random Number Generators under Non-Stationary Min-Entropy](https://arxiv.org/abs/2612.38484)

**<font color=#1a73e8>作者：</font>** Ki-soon Yu, Chang Nyoung Song, Minseop Choi  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> In a quantum random number generator, a fixed-window method keeps the observation and extraction window sizes constant even when the entropy source's statistical properties change. If the source's min-entropy per bit decreases, the observation-window estimate can exceed the true value for the current extraction window, potentially leading to an excessive output length. This study aims to increase the total number of output bits while suppressing excessive output lengths. To this end, we compute a between-block heterogeneity index from blocks preceding the current extraction window by comparing differences among their min-entropy estimates with estimation error. Based on this index, we propose a window-switching method that selects the next observation and extraction window sizes, and an output-length correction term that adjusts the current extraction window's output length. We compare the proposed and fixed-window methods using eight types of simulated data in which the source's statistical properties remain constant or vary over time. The evaluation metrics are the total output length over accepted windows and the fraction of windows flagged for over-extraction. For all eight types, the proposed method's total accepted output exceeded that of the fixed-window method by 7.2% to 12.1%, but its fraction of flagged windows was higher for two. When we compared the same extraction windows before and after applying the proposed method's correction term, the largest absolute percentage change in the total accepted output across types was approximately 1.1%, and the total number of windows flagged for over-extraction decreased from 282 to 130.

---


### 119. [PASTree: Pairwise-Scored Tree-Based Speculative Decoding for Block-Parallel Drafters](https://arxiv.org/abs/2612.38485)

**<font color=#1a73e8>作者：</font>** Soohyun Cha, Joonseok Oh, Jungwon Lee 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Block diffusion drafters have emerged as the state of the art for speculative decoding due to their low drafting overhead, but extending them to tree-structured candidates is non-trivial. Unlike autoregressive drafters, they predict a block of tokens in parallel rather than conditioning each token on the preceding one. Existing work thus builds trees using marginal probabilities, which we find suboptimal, since the ranking of candidates at each position remains the same regardless of the preceding token. We observe that recent block diffusion drafters include modules that score adjacent token pairs, and these scores can serve as a first-order approximate conditional probability that ranks candidates more accurately. Based on this observation, we propose PASTree, a training-free, pairwise-scored tree-based speculative decoding framework that scores tree nodes with this approximate probability. On the system side, we find that higher acceptance lengths do not directly translate into speedup in production serving frameworks due to non-negligible tree verification overhead. PASTree therefore also optimizes the two key verification operations, attention and gated delta net, by exploiting the tree topology. We implement PASTree in SGLang and evaluate it across various models, datasets, and hardware platforms. In our main evaluation, it achieves 1.17x and 1.14x average speedup over the state-of-the-art chain- and tree-based baselines, respectively, by both improving acceptance length and reducing verification overhead with tree-aware kernels.

---


### 120. [Model and Harness: Execution Repairs and Policy Adaptation in Pac-M](https://arxiv.org/abs/2612.38505)

**<font color=#1a73e8>作者：</font>** Edward Wang, Xinglu Wang, Zhenan Fan 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> When an agent's policy and execution harness both change, how can researchers tell which change improved its behavior? We study this question in a 13-level Pac-Man game where the policy chooses objectives and the harness plans and executes moves. We used threat profiling to estimate how often play from a saved board failed within 20 moves. To train the later checkpoint on difficult states with an immediate policy choice, we applied choice-aware filtering, retaining states that offered at least two candidate objectives. To diagnose harness failures, we used counterfactual replay to test alternative movement sequences from earlier saved positions. In 17 of 24 lost games, replay confirmed that a move rejected by the harness began a route that kept Pac-Man alive for ten moves. Separate traces showed Pac-Man circling safely while pellets remained, motivating a stall-recovery repair. We evaluated an early and a later checkpoint from one training lineage on the same 25 development seeds. The repair raised full-game clears from 16 to 23 at both checkpoints. With either harness held fixed, the later checkpoint earned more points at the same clear count. Under the repaired harness, ghost captures accounted for 83.5% of its mean score advantage. These findings motivate model-harness co-evolution guided by failure analysis. Future work could equip a master agent with both harness-editing and RL-training tools, allowing it to diagnose failures, choose and evaluate an intervention, and use the resulting behavior to guide subsequent rounds of recursive self-improvement.

---


### 121. [How Models Memorize vs. Generalize: Intervening via Features and Labels](https://arxiv.org/abs/2612.38506)

**<font color=#1a73e8>作者：</font>** Rishi Singhal, Jung-Eun Kim  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Although deep learning is widely adopted for its capability to fit training data effectively, it often memorizes outliers and/or mislabeled instances, a phenomenon known as label memorization. Despite this, there has been no clear distinction between memorization and generalization at the feature level, and how they interact with label memorization. Hence, in this paper, first, we precisely distinguish feature memorization from feature generalization and define the conditions under which they occur. Second, we investigate the interactions among feature memorization, feature generalization, and label memorization, revealing that label memorization suppresses feature memorization while causing feature generalization. These findings offer a systematic understanding of memorization and generalization in deep neural networks.

---


### 122. [FedSALTO: Two-Sided Filtering for Label-Skewed Federated Learning Under Byzantine Attacks](https://arxiv.org/abs/2612.38512)

**<font color=#1a73e8>作者：</font>** Kamran Ullah Afaq  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Under severe label skew in federated learning, honest minority-class updates naturally diverge from the population consensus, whereas coordinated Byzantine attackers submitting a shared perturbation of the honest mean can appear unusually well aligned. We investigate how local objective design interacts with two-sided alignment filtering at the server. We introduce FedSALTO, which pairs a support-aware classification loss and entropy-adaptive non-target distillation with a proxy-data-free server that scores each update against backbone and full-model references, attenuates both low and excessively high alignment, and bounds update norms. Theoretically, we contrast the exact cross-entropy classifier-gradient inner product with restricted-softmax orthogonality on disjoint supports and derive an exact selective-attenuation identity characterizing when upper-tail filtering reduces any subset's normalized weight. Across five paired CIFAR-100 partitions, switching to support-aware training under sign reversal reduces macro recall by 7.58 percentage points (pp) under ordinary averaging but improves it by 7.50 pp under the proposed server--a 15.08 pp co-design interaction present in every seed. Under coordinated ALIE mean-shift attacks, two-sided filtering improves over a fixed lower gate in all five seeds, lifting overall three-condition macro recall to 18.42% versus 12.25% for FedAvg (with a simpler MAD-only bandwidth reaching 18.62%). Two-seed transfer studies further show a 19.65 pp gain under amplified sign reversal on 50-client CIFAR-10 alongside a clean-data trade-off on PathMNIST, demonstrating why client objectives and robust aggregators must be co-designed and evaluated jointly across clean and attacked regimes.

---


### 123. [Rolling the Dice in Parameter Space: Backpropagation-Free Alignment of Flow Models](https://arxiv.org/abs/2612.38514)

**<font color=#1a73e8>作者：</font>** Ruoyu Wang, Hao Zhong, Yanming Yang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Reward-based fine-tuning of text-to-image flow models typically relies on backpropagation through the generator. We introduce FlowDice, a method for aligning billion-parameter generators using forward passes alone. Holding the prompt and initial noise fixed, FlowDice perturbs the weights in opposite directions and uses the reward difference between the two resulting images to estimate an update. To find useful updates with just a few dozen probes, we restrict the search to the leading singular subspaces of the pretrained weight matrices. We calibrate the perturbation scale for each tensor by measuring its effect on the predicted flow velocity. In our main DrawBench comparison, FlowDice achieves the highest aggregate reward on SD3.5-Medium at both four and 40 sampling steps. In the four-step setting, FlowDice uses 44% of the H200 GPU-hours required to train RTDMD. On 5.6B-parameter FLUX.3, optimizing HPSv3++ alone also improves seven of the eight held-out metrics.

---


### 124. [Few-Shot Sign Language Recognition via Dynamic Text and Sequential Label Pairing](https://arxiv.org/abs/2612.38530)

**<font color=#1a73e8>作者：</font>** Trong Tran Van, Hoai Nam Vu, Duc Cuong Pham 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Current multimodal contrastive learning frameworks for Sign Language Recognition (SLR) might often face on challenges such as complex, semantically imbalanced, and high-dimensional video kinematics that are supervised by sparse and static text glosses. Those might limit the learning of fine-grained physical movements, degrading representation quality in low-resource scenarios. To address these challenges, we propose DPSign-FL, a novel few-shot framework that incorporates dense semantic grounding with sequential context modeling. During pre-training, DPSign-FL replaces conventional isolated glosses with detailed textual descriptions of physical actions, injecting fine-grained supervision into the multimodal latent space. For the few-shot fine-tuning phase, we introduce a Label Pairing strategy combined with Cosine-based Prototypical Networks. By synthesizing pseudo-continuous context from isolated signs, this approach enforces sequential boundary awareness and effectively disentangles visually similar kinematic sequences (homophenes). Furthermore, to empirically evaluate our framework on a genuinely low-resource language, we introduce the Text-Based Vietnamese Sign Language (TB-VSL) dataset, the first SLR benchmark featuring explicit physical action descriptions. Extensive experiments demonstrate that DPSign-FL establishes a new state-of-the-art across multiple benchmarks. Notably, the proposed method outperforms the leading baseline on WLASL by an absolute margin of 14.85% (achieving 88.11% in the 5-way 5-shot setting) and yields highly competitive accuracy on the LSA64 and TB-VSL datasets. To facilitate reproducibility, our source code and dataset will be made publicly available upon acceptance.

---


### 125. [Right Paper, Wrong Answer: Evidence Use and Computational Intelligence in Scientific Question Answering](https://arxiv.org/abs/2612.38531)

**<font color=#1a73e8>作者：</font>** Vanessander De Matos Muinge, Ufuk Tanrıverdi, Maula Ahmad Syakur  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Retrieval-augmented systems often find the right scientific paper and still answer wrongly. The IEEE CIS Technical Challenge requires every team to use the same model, Olmo-3.1-32B-Instruct. In our entry, the needed fact was already in the prompt for most wrong answers, so we treated the task as a problem of evidence use, not evidence search. Our submitted system fuses keyword and semantic search, trusts a named paper only when the search results confirm it, keeps passages in page order and uses the challenge's short starter prompt. It scored 64.76 on the public test and reached the top 20 in the final ranking. We also tested computational intelligence (CI) methods on the same problem: fuzzy aggregation, selection by self-certainty and a Choquet integral, a genetic algorithm, and low-rank adaptation (LoRA). None gave a confirmed gain, and each failed on an assumption that we could measure. The council's decider changed its choice when the answers were reordered, confidence rewarded fluent copying of wrong evidence, retrieval had little room to improve, and the adapters copied the form of their training answers. For each method, we report its assumption and how we checked it.

---


### 126. [PhyMem: Retrieved Predictive Memories for Physically Plausible Video Generation](https://arxiv.org/abs/2612.38532)

**<font color=#1a73e8>作者：</font>** Tianyi Li, Zhengyu Fang, Xiaoge Zhang 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Text-to-video diffusion models can produce visually convincing scenes in which objects move or interact implausibly. A prompt may specify that two objects collide without describing how they move after impact. We introduce PhyMem, a plug-in interface that guides a frozen video diffusion Transformer with predictive representations of retrieved real videos. PhyMem matches prompts to video captions and compresses features from a frozen V-JEPA2 encoder into memory tokens. The interface refines each clip's tokens separately and supplies them as additional keys and values in self-attention. On Wan2.1, we train only the 33.9M parameters of the interface using approximately 0.8K training videos. Under matched inference settings, PhyMem improves the PhyGenBench Final score by 12.9% relative to native Wan2.1. On a balanced 120-prompt subset of VideoPhy2, the physical commonsense pass rate rises from 51.7% to 61.7% (+10.0 percentage points), with little change in semantic adherence. In PhyGenBench ablations, V-JEPA2 memory outperforms Wan VAE memory on the category macro score. Prompt-matched references outperform shuffled ones, and the score peaks at three references. In a human study, videos generated with references matching the target dynamics receive higher physical plausibility ratings than those generated with mismatched or repeated-frame references. Code and project materials are available at this https URL.

---


### 127. [Zero Total Correlation Is Not Enough: Input Routing Complexity, Projected Prefix Learnability, and Blind MI-Block Decomposition for Few-Step Discrete Alignment](https://arxiv.org/abs/2612.38539)

**<font color=#1a73e8>作者：</font>** Yunxiao Liang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Few-step discrete generators must align with black-box rewards while preserving a diverse posterior. We show that any fixed coordinate order on a finite reward-tilted support can attain near-zero conditional total correlation (TC) when the source rank grid is sufficiently fine. One-step validity nevertheless differs by 94.1 percentage points on DNA32. On QM9, changing which input coordinates supply the rank digits increases one-step property total variation (TV) in all nine matched comparisons. For the Greedy-CMI target ordering, mean TV rises from 0.504 to 0.850 while the original prefix score stays at 0.757. Projecting prefix marginals onto fixed input coordinates raises Pearson correlation with observed TV from 0.448 to 0.969 across 36 models. On 12 prespecified new runs it ranks all 18 within-seed pairs correctly. We use conditional mutual information for fixed-order coupling and hierarchical mutual information for blind block partitioning. On QM9, one-step Greedy-CMI reaches a 40.38% strict hit rate. The first tested PairFlow-Native sampler to meet both its hit and TV targets takes 15.5 times as long on the same H200, although only 3.54% of Greedy-CMI hits are novel. On Graph64 and a 68-nucleotide xpt target, Rev-MI-Block wins 120 of 120 Holm-adjusted comparisons with five parallel or distilled flows at four and eight evaluations. The preferred sampler depends on topology and budget. Block-AR leads on nested xpt, and PairFlow-Native leads on QM9 at eight and sixteen evaluations.

---


### 128. [Control Delayed, Not Denied: Low-Latency Video World Models with Speculative Camera Conditioning and Late-Arrival Correction](https://arxiv.org/abs/2612.38546)

**<font color=#1a73e8>作者：</font>** Haolin Lu, Yanni Zhang, Jinxu Xiang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recent video world models can generate realistic videos at real-time frame rates. However, high throughput does not necessarily mean low response latency. We reveal that existing generation pipelines introduce substantial input-waiting latency beyond the cost of denoising itself. To address this, we propose a latency-hiding approach that begins denoising with predicted camera controls and corrects intermediate latents as actual inputs arrive. Specifically, we combine infinite-homography warping with modified DMD post-training to enable joint camera correction and denoising. Our method integrates with both Self-Forcing and Rolling-Forcing, achieving $1.65\times$ and $6.01\times$ input-to-latent latency speedups on an single GPU, respectively, with only $5.6\%$ and $4.9\%$ lower FPS while maintaining comparable camera accuracy and visual quality.

---


### 129. [Optimal Spend Perturbation for Campaign Budget Allocation](https://arxiv.org/abs/2612.38547)

**<font color=#1a73e8>作者：</font>** Eunseok Yang, Gibeom Kwon, Kyung-Min Kim  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> An advertising budget allocator must learn how each campaign's value responds to spend as these responses drift over time. This learning requires exploration, which improves estimates of marginal returns but reduces short-term value. Existing bandit allocators set how much to explore through confidence widths or posterior spreads, which are not tied to what exploration costs or gains. We propose Optimal Spend Perturbation (OSP), which perturbs spend by zero-sum random amounts whose variances balance the immediate cost of exploration against the estimation error it reduces. Under a local loss approximation, we characterize these variances for a shared budget and show that Thompson sampling can overexplore when its prior is informative. In simulations with drifting click-response curves, OSP explores close to the amount prescribed by this analysis and consistently achieves lower regret than Thompson sampling, upper confidence bounds, and controlled variance pricing.

---


### 130. [When Evaluation Controls Overturn a Registered Result: Cross-Crisis Transfer in Japanese Economic Text](https://arxiv.org/abs/2612.38548)

**<font color=#1a73e8>作者：</font>** Masahiro Suzuki  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Whether training data from a past crisis helps classify text from a new one depends on the evaluation design. We study this on Japan's Economy Watchers Survey (26.5 years, 347K instances), inferring each respondent's own five-level judgment of current conditions. Our registered crisis-coverage hypothesis passed under an instance holdout, where training shared the target event and sizes were unequal. That advantage does not survive established controls. At matched sizes and label distributions, it no longer clears the registered bar; with the target event also held out, crisis-era data clears it in no comparison we ran, for two encoders, in both directions between the global financial crisis and COVID-19, under primary fixed or 2019-selected recipes. Whether the ranking reverses is recipe-conditional: recent data leads under the primary recipes, but under the selected ones its advantage is not established after multiplicity adjustment, nor with pre-2020 training alone. Similarly, small label budgets can look insufficient because they receive fewer optimizer steps. Updating with newly arriving labels helps in the acute phase of the shock, but the evidence does not extend to a general update schedule. A prespecified check on the survey's outlook task does not confirm the pattern: there, the instance-holdout advantage itself does not clear the bar.

---


### 131. [DDPM Inpainting and Segmentation Filtering for 18F-FDG PET/CT Imaging](https://arxiv.org/abs/2612.38550)

**<font color=#1a73e8>作者：</font>** Arnaud Bougaham, Maxence Bomo, Tom Paunet 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Objective: Evaluate a dual-output PET/CT pipeline for hypermetabolic lesion detection: a refined lesion mask plus a synthetic normal-reconstructed image, for practitioner-in-the-loop review. Methods: On an AutoPET IV challenge subset (144 patients diagnosed with lymphoma), we trained a U-Net to segment gold-standard lesions and a diffusion model to reconstruct them with its normal estimated version. At inference, a first pass segmentation (pass1) flags suspicious regions, a diffusion model inpaints them with a normal reconstruction, and a second pass (pass2) highlights differences of this reconstruction compared to pass1. Shared patch features (SSIM/PSNR/RMSE and the soft masks) then follow two independent rules: slice screening (flag a slice) and lesion cleaning (voxel mask refinement). On the test set, we report: (i) slice screening before/after filtering, (ii) lesion Dice on GT>0 for pass1 vs pass1 cleaned, (iii) a recall-matched pass1 baseline. Results: Slice-screening F1 rises from 0.547 to 0.571 and false-positive slices are reduced by 16.7% relative to unfiltered pass1, with recall falling from 0.908 to 0.870. For lesion capture, relative to the same permissive pass1, Dice falls from 0.930 to 0.899 while FP voxels drop by 62% and recall from 0.868 to 0.817. At matched recall, a single-threshold pass1 baseline reaches Dice 0.895 with fewer FP than the cleaned pipeline. Conclusions: The pipeline is a dual-output generator (filtered mask + normal reconstructed). It reduces FP compared to a very sensitive segmentation, but does not outperform a carefully chosen pass1 threshold at matched recall.

---


### 132. [Trust Region Q-Adjoint Matching on Product Manifolds for Genarative Reinforcement Learning](https://arxiv.org/abs/2612.38580)

**<font color=#1a73e8>作者：</font>** Wuhao Wang, Aoxiang Liu, Zhiyong Chen  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> With Riemannian flow matching, a vision-language-action policy can learn end-effector rotations directly on the rotation group. Improving such a policy through reinforcement learning requires a way to use its rotational flow as the reference for critic-guided updates. Direct application of Euclidean Q-adjoint matching poses two difficulties. Its Gaussian sampling rule depends on the probability path used during training, and its backward equation omits the rotation of the frame in which angular velocities are expressed. In this article, we extend trust-region Q-adjoint matching to products of Euclidean spaces and three-dimensional rotation groups. We construct a joint Gaussian and heat-kernel path and derive a lean adjoint that accounts for frame motion through a Lie bracket. Under regularity and support assumptions, we prove that the entropy-regularized optimal drift is the unique stationary drift of the continuous lean update in function space. For finite-step sampling, we derive the control derivative and a computable upper bound on path relative entropy.

---


### 133. [The Augsburger Zechzettel Dataset: Evaluating Handwritten Text Recognition Beyond Error Rates](https://arxiv.org/abs/2612.38585)

**<font color=#1a73e8>作者：</font>** Fabio Mariani, Helmut Graser, B. Ann Tlusty 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Purpose. Handwritten text recognition (HTR) enables large-scale access to historical manuscripts, but recognition performance can deteriorate when models encounter handwriting styles and linguistic patterns that differ from those seen during training. Aggregate error rates quantify recognition performance but provide limited insight into how errors vary across such characteristics or whether model confidence reliably reflects these differences. Methods. We introduce the Augsburger Zechzettel ("drinking slips") Dataset, comprising 471 manually reviewed sixteenth-century document images and 3,259 aligned text lines. Constructed through a human-in-the-loop workflow, the dataset combines expert transcriptions with a taxonomy of handwriting styles and linguistic characteristics. Using our new resource, we test TrOCR, a transformer-based HTR model, fine-tuned on existing transcribed historical German manuscripts, performing an in-depth evaluation of character error rate (CER) and model confidence. Results. Our new heterogeneous dataset is highly challenging: corpus-level CER increases from 0.0669 on the in-domain reference test set to 0.2711 on the Zechzettel data. Line-level confidence shows relatively close aggregate agreement with observed character accuracy, yet CER and confidence vary across characteristics captured in the dataset's metadata. Lines described as difficult to read exhibit higher error and lower confidence, whereas nonstandard linguistic forms and spans associated with person and location names show lower confidence despite similar or lower observed mean error. Conclusion. These findings show that confidence scores extracted from TrOCR do not uniformly reflect recognition difficulty and highlight the importance of considering historically meaningful characteristics such as writing practices and linguistic variation when interpreting HTR confidence scores.

---


### 134. [RISE: Reconstructing Interactive 3D Scene from a Single Image](https://arxiv.org/abs/2612.38588)

**<font color=#1a73e8>作者：</font>** Xiaocong Zeng, Zehuan Huang, Yiran Qin 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Interactive 3D scenes serve as the foundational infrastructure for embodied AI, digital twins, and immersive metaverses. Existing methods still fail to directly reconstruct interactive scenes with part-level articulated structures for fine-grained physical interactions. The primary challenges lie in integrating fine-grained, interactable object modeling with holistic scene layouts, and in recovering detailed interactive properties from limited supervision. To bridge this gap, we introduce the task of Single-Image 3D Interactive Scene Reconstruction. By unifying fine-grained object articulation with holistic scene synthesis, this task enables the efficient derivation of simulation-ready environments from real-world observations, representing a pivotal step toward the scalable creation of interactive digital worlds. To solve the task, we propose RISE, a unified framework that extends the coarse-to-fine 3D reconstruction pipeline into an interactive paradigm. The coarse stage reconstructs rough object geometry and scene layout, while the fine stage refines object geometry and appearance. To infer interactive properties, we introduce a Generative Articulation Estimation (GAE) module between the coarse and fine stages. By extracting articulation parameters directly from compact coarse-stage representations, GAE efficiently recovers interactive properties while decoupling joint reasoning from entangled geometry. Furthermore, by reformulating articulation estimation as a 4D generative task, GAE leverages 3D priors to ensure geometric- and motion-aware predictions. To evaluate reconstructed interactive scenes, we further introduce three sets of metrics that assess scene reconstruction and interactive property recovery. Experiments on both holistic interactive scene and single articulated object reconstruction demonstrate that our method generates high-quality interactable assets.

---


### 135. [Repair Inference after Representation-Alignment Failure](https://arxiv.org/abs/2612.38591)

**<font color=#1a73e8>作者：</font>** Qunjie Huang, Weina Zhu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> When an alignment map reduces retrieval accuracy, which component should we replace, and can rescaling its output restore the original accuracy? We compare radius and direction swaps between ridge and Procrustes maps for electroencephalography (EEG) to image retrieval. On THINGS-EEG2, direction explains more of the change in the accuracy gap between maps across participants included in versus excluded from encoder training. Replacing the radius helps both groups, so its gains largely cancel in this contrast. For excluded participants, radius replacement recovers 3.46 percentage points more than direction replacement in the initial TSconv experiment and 3.04 points on average across three additional training seeds. The ordering does not recur in a second cohort. We then compute exact accuracy bounds using evaluation labels to choose positive scales for fixed, centered outputs before restoring the mean. For a second EEG encoder, a shared scale per map and panel falls 0.76 points short of the centered reference, even at its optimum. A separate scale for each query can exceed the reference by 7.96 points. On OfficeHome, even this querywise optimum remains 9.43 points below the unmodified image-text reference. The bounds distinguish cases where scale selection alone cannot suffice from those where a label-free selection rule remains an open question.

---


### 136. [Security Reference Architecture of a Quantum-Centric Supercomputing System](https://arxiv.org/abs/2612.38593)

**<font color=#1a73e8>作者：</font>** Frederico Araujo, Jonathan Bootle, Beat Buesser 等 14 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Quantum-centric supercomputing (QCSC) combines classical and quantum compute resources in scientific workflows in- creasingly shaped by autonomous agents and cross-organizational collaboration. Securing these workflows requires governing agent authority, preserving stakeholder restrictions on shared assets and assuring execution across computational and physical-control boundaries. We present a security reference architecture grounded in a representative quantum workload simulation. We develop a threat model and derive security requirements guided by estab- lished protection principles. The architecture combines negotiated stakeholder policies, attestation-gated asset release, and auditable provenance with controls for agent governance and hybrid execu- tion assurance. We outline a research agenda for realizing these protections and examine their applicability to federated scientific infrastructure such as the DOE Genesis Mission.

---


### 137. [CCBA: Controllable Composite Backdoor Attack Against Face Recognition Systems](https://arxiv.org/abs/2612.38595)

**<font color=#1a73e8>作者：</font>** Chenghao Wang, Zhifei Yang, Xiuping Liu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Backdoor attacks pose significant security threats to face recognition systems, highlighting the importance of understanding their behavior. However, existing attacks often rely on individual triggers that may resemble naturally occurring facial attributes or accessories, potentially causing unintended activation (UA) and increasing the risk of backdoor exposure. Motivated by these observations, we first propose the Hair Color Backdoor Attack (HCBA) to explore semantic triggers in face recognition models. Building on HCBA, we further propose the Controllable Composite Backdoor Attack (CCBA), aiming to improve the controllability of backdoor activation. We also introduce the Unintended Activation Rate (UAR) to quantify unintended backdoor activation under incomplete triggering conditions. Experiments on two face recognition datasets using three victim models demonstrate that both HCBA and CCBA achieve high attack success rates while largely preserving normal recognition performance. The UAR of CCBA ranges from 0.57% to 4.58%, indicating good controllability of backdoor activation. Defense and physical experiments further demonstrate the limitations of representative backdoor defenses against CCBA and provide evidence of its feasibility in practice.

---


### 138. [What Does Comparing Supervision Targets Identify? Separating Supervised Vectors from Candidate Weighting](https://arxiv.org/abs/2612.38601)

**<font color=#1a73e8>作者：</font>** Qunjie Huang, Weina Zhu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In symmetric contrastive training, target vectors specify what to match and influence the weight of each candidate in the update. Can a target that performs poorly under ordinary training still help if we change only how those weights are computed? We trained separate electroencephalography (EEG) models for 20 participants. For each participant, we combined scores across three seeds and ranked 166 concepts using model-specific neural templates. These concepts had been used in model development. Rescaling the coordinates of a reference target worsened the mean rank of the correct concept by 1.09 positions. Keeping the rescaled vectors but computing the weights from the reference instead improved mean rank by 0.40 positions relative to the same baseline. Matching the lengths of the AdamW updates alone did not recover this gain. The reversal occurred for a constructed target. For two targets derived from unblurred or cropped images, the evidence did not establish a loss under ordinary training. This counterexample shows why attributing a target's disadvantage to its vectors requires testing the weighting rule as well.

---


### 139. [Conformal Prediction for Multivariate Time Series Forecasting Under Heterogeneous Distribution Shifts](https://arxiv.org/abs/2612.38617)

**<font color=#1a73e8>作者：</font>** Songlin Du, Zhijian Zhou, Xinyu Su 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> $\textit{Conformal prediction on multivariate time series forecasting}$ provides intervals that cover true values with high probability, supporting reliable decision-making under uncertainty. Existing conformal methods typically target marginal coverage across all components and rely on the assumption that calibration and future forecast data have a joint distribution invariant under reordering. However, distribution shifts are common in time series, violating this invariance assumption, and can furthermore be heterogeneous across components in multivariate settings, leading to component-specific coverage failures. In this paper, we propose $\textit{Boundary-aware Conformal Recalibration}$ (BaCR), which combines two complementary mechanisms: $\textit{a unified recalibrator}$ that periodically adapts the quantile estimates used to construct prediction intervals, and $\textit{component-wise trackers}$ that provide immediate online interval correction within the finite range supported by these quantile estimates and report a signal when additional expansion is needed. Theoretically, we derive an exact decomposition of component-wise empirical coverage error that characterizes tracker correction and the boundary limitations from the conditional quantile estimates. Experiments on a synthetic benchmark and four real-world datasets show that BaCR substantially reduces component-wise undercoverage, especially on large-shift components, and produces more efficient intervals compared to baselines. Here is the github link: this https URL.

---


### 140. [Where learning can meet the new: a formal adjacent possible, tested on chaotic dynamics](https://arxiv.org/abs/2612.38619)

**<font color=#1a73e8>作者：</font>** Alessandro Londei, Matteo Benati, Denise Lanzieri 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Kauffman's adjacent possible has so far mostly described how novelties arise. We define the adjacent possible of a learning system as the situations one step beyond its experience where imposing knowledge drawn from its own data makes it predict new data better than unaided, and test it on networks learning chaotic flows. The reach of that knowledge narrows where the flow stretches strongly over the prediction horizon. In the nearly linear regime of short-step maps, imposing the data's slopes just beyond the data lowers the loss in a nearby unseen region 4 to 12 times; on the data or far from them they give less, and wrong slopes harm. A ratio computed before any new data, from the visited region and the learner's state, orders the benefit on 181 conditions in four tests, three new; where measured, deciding by it obtained about 90% of an oracle's benefit. When the law itself changes, the error is in the values, not the slopes, and preparation cannot remove that error. On a real double pendulum the estimated slopes beat those of persistence in every condition, though preparation gains little over the unaided learner; on real forecasting series a flat extension does as well.

---


### 141. [MODO: Moment-Optimized Distribution Learning for Pre-Trained Model-Based Class-Incremental Learning](https://arxiv.org/abs/2612.38620)

**<font color=#1a73e8>作者：</font>** Qianding Huang, Yang Liu, Shuaibo Feng 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Exemplar-free pre-trained model-based class-incremental learning (PTM-CIL) requires learning classes that arrive sequentially without retaining previous samples. Existing methods typically freeze the pre-trained visual encoder and preserve historical knowledge through compact class-distribution moments. While freezing prevents representation drift, class distributions may still overlap locally in the feature space. Classifier adaptation can alter the decision boundaries but does not directly reshape the underlying distribution geometry. Moreover, existing methods mainly use retained moments for classifier construction or pseudo-feature generation, leaving old-class distributions fixed after their samples are discarded. We propose Moment-Optimized Distribution Learning (MODO), which directly reshapes the distributions of all seen classes in moment space. MODO learns a shared linear Distribution Optimization Layer whose effects on class means and covariances can be computed exactly, enabling distribution optimization without replaying old samples or sampling pseudo-features. We further introduce a hard-pair-aware objective that contrasts inter-class mean displacement with covariance-induced directional dispersion while emphasizing locally confusable pairs. The optimized moments are then used to construct a regularized shared-covariance Gaussian discriminant classifier in closed form. Extensive experiments on standard benchmarks show that MODO achieves competitive or superior accuracy with substantially lower training time than recent PTM-CIL methods.

---


### 142. [Explanation Drift Under Adversarial Perturbation: Evaluating the Stability of Local Explainability in Ensemble Text Classifiers for Extremist Content Detection](https://arxiv.org/abs/2612.38626)

**<font color=#1a73e8>作者：</font>** Mohammad Abdul Rehman, Abbas Anwar  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Ensemble machine learning classifiers are increasingly deployed in defence and security applications, including the detection of extremist content on social media, where post-hoc explainability methods such as LIME and SHAP are used to justify decisions to human analysts. While prior work has examined the robustness of predictions to adversarial perturbation, comparatively little attention has been paid to the robustness of the explanations themselves, particularly in text-based extremism-detection settings. This paper presents an empirical investigation of explanation drift in a voting ensemble (RF, SVM, XGBoost) trained on a corpus of pro-ISIS and neutral social media text. We apply part-of-speech-aware, meaning-preserving synonym substitution to generate adversarial perturbations and measure the resulting change in both model predictions and local explanations, using top-k feature overlap between original and perturbed explanations as a stability metric. Across 85 perturbed samples, we find that while prediction-level accuracy is largely preserved (only 7% of predictions flipped), average explanation overlap is only 44-47%, indicating that explanations shift substantially even when the underlying verdict does not change. We further show that explanation stability is significantly correlated with confidence drop (r=-0.30, p=0.005 for LIME; r=-0.28, p=0.008 for SHAP), and that text length, rather than predicted class, is the dominant statistically significant predictor of stability ($\beta$=0.011, p=0.007) once confounds are controlled for. These findings reveal a previously under-examined vulnerability in explainable AI pipelines for text-based security applications: analysts may be shown materially different justifications for the same classification outcome after trivial adversarial rewording, undermining the auditability and operational trust that explainability is meant to provide.

---


### 143. [A Pruned Multi-Scale Large-Kernel CNN for Data-Limited Brain Tumor MRI Classification](https://arxiv.org/abs/2612.38628)

**<font color=#1a73e8>作者：</font>** Do-Gyeom Kim, Sung Hoon Jung  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Medical image classification often requires capturing both fine-grained lesion characteristics and long-range contextual information from limited labeled data. However, conventional CNN architectures primarily expand the receptive field through deeper networks and repeated downsampling, which limits effective multi-scale context modeling while increasing model complexity and the risk of overfitting. To address these challenges, we propose PMSLK-Net, a shallow pruned multi-scale large-kernel CNN specifically designed for data-limited medical image classification. PMSLK-Net employs parallel $3\times3$, $9\times9$, and $15\times15$ convolutional branches to capture complementary local-to-regional features at early high-resolution stages. To improve parameter efficiency and reduce overfitting, magnitude-based unstructured pruning is applied to the large-kernel branches, followed by retraining. Experimental results on the cleaned BRISC2025 brain tumor MRI dataset demonstrate that PMSLK-Net achieves the highest mean performance among the evaluated CNN, Transformer, and hybrid models trained from scratch, reaching $97.90 \pm 0.22$% accuracy and $97.94 \pm 0.25$% macro-F1 score. Ablation and reduced-data studies confirm that our multi-scale design and pruning strategy maintain robust performance even under severe data scarcity. Furthermore, consistent improvements on the independent PMRAM brain MRI dataset, the Barcelona peripheral blood cell (PBC) dataset, and ImageNet subsets (Imagenette-4 and Imagewoof-4) demonstrate that PMSLK-Net learns highly generalizable local-to-regional representations that easily transfer across diverse visual domains.

---


### 144. [Quantum Search-Assisted Sampled Attention: Paid Classical Access, Batched Coherent Evaluation, and Complexity Bounds](https://arxiv.org/abs/2612.38629)

**<font color=#1a73e8>作者：</font>** Xin Li  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Causal self-attention over a sequence of length $n$ with head dimension $h$ involves $n(n+1)/2$ admissible query--key pairs, requiring $\Theta(n^2 h)$ scalar multiply-adds for exact pairwise evaluation. We present a quantum search-assisted algorithm under a paid classical-access model (without free QRAM) that approximates both the full classical forward output and the three classical local backward gradient arrays $(dQ, dK, dV)$ of a single causal attention head. We construct forward and local backward randomized estimators that avoid cross-query bias accumulation on shared keys, together with a complete quantum reporting protocol that charges all data loading, reversible routing, uncomputation, normalization, and classical aggregation. Across up to $\nu$ invocations with joint failure budget $\delta$, we prove explicit accuracy and work--space bounds: for fixed head dimensions, input norm scales, and tolerances, when the block width $t$ satisfies that $n/t$, the working word length $\beta_{\rm w}$, and $\log(2\nu/\delta)$ are at most polylogarithmic in $n$, single-head logical work is $\widetilde O(n^{3/2})$, logical quantum depth is $\widetilde O(\sqrt{n})$, and peak logical quantum space is $\widetilde O(t)$.

---


### 145. [ConvT3: Structured State Kernels for Convolutional State Space Models](https://arxiv.org/abs/2612.38631)

**<font color=#1a73e8>作者：</font>** Jaeyoung Hong, Yun Young Choi, Joohwan Ko 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Modeling long spatiotemporal sequences requires capturing both complex spatial correlations and temporal dependencies. Convolutional State Space Models (ConvSSMs) have been proposed to incorporate spatial modeling in State Space Models (SSMs) using the convolution of tensor-valued states and kernels. Yet, existing implementations remain limited to 1x1 state kernels for computational feasibility, which limits the modeling capacity of ConvSSMs. We introduce a novel spatiotemporal model, ConvT3 (ConvSSM using Tridiagonal Toeplitz Tensors, designed to equivalently realize ConvSSMs with extended 3x3 state kernels. ConvT3 structures a state kernel for its corresponding tensor to be composed as a structured SSM matrix on hidden state dimensions and a constrained tridiagonal Toeplitz tensor on spatial dimensions. We show that the structured tensor can be diagonalized, which enables efficient parallel training while leveraging 3x3 state convolutions. We demonstrate that ConvT3 effectively embeds rich spatial and temporal information into the dynamics of tensor-valued states, achieving state-of-the-art performance on most metrics in long-range video generation and physical system modeling.

---


### 146. [Memor: Scaling Flexible Memory Decoding for Spatial Intelligence](https://arxiv.org/abs/2612.38632)

**<font color=#1a73e8>作者：</font>** Nikhil Keetha, Yuchen Zhang, Johannes Schönberger 等 24 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Models for spatial intelligence are largely built per task, yet they share one computation: they encode images into a latent scene memory and read it out. Since many of these tasks depend on camera motion and metric 3D structure, we ask: can pose and geometry pretraining alone produce one memory that serves them all? We answer with Memor, in which any task can read the same memory with its own queries, ranging from 3D points and camera rays to language and noisy tokens for generation. The same weights build the memory offline over all views or online as views arrive. Memor keeps improving with model and data scale: at 6B parameters it is the most accurate feed-forward reconstruction model offline and online and, without bundle adjustment, matches or outperforms SfM on up to 2,048 views. We freeze the backbone and train only the task decoders, using a small fraction of the pretraining GPU-hours. They rival or outperform specialized methods in 4D tracking, 3D language grounding, robot navigation, and static plus dynamic novel view synthesis. All four tasks improve as the backbone sees more images during pretraining. We will release the model, benchmarks, and training recipe.

---


### 147. [Tau2Braak: MRI-Free Tau-PET Braak Staging via Discrete Flow Matching for Alzheimer's Disease](https://arxiv.org/abs/2612.38638)

**<font color=#1a73e8>作者：</font>** Saurav Dosi, Wanbin Tan, Hassan Rivaz 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Most positron emission tomography (PET) studies of Alzheimer's disease report amyloid positivity, whereas Tau-PET Braak staging shows how far neurofibrillary tangles have spread. Automated Braak staging needs a structural MRI, a second scan that adds cost and is often unavailable, or replaces the subject's anatomy with a population template. We hypothesize that Tau-PET alone suffices and present Tau2Braak, which stages a single [18F]MK-6240 Tau-PET scan from Braak 0 to VI, with three novel contributions: (1) MRI-Free Braak Staging, (2) Generative Anatomy with Rule Rollouts and (3) Labeled Synthetic Tau-PET Generation (SynTauGen). Discrete flow matching samples plausible Braak anatomies from PET alone, and one ordinal network averages its prediction over them. Reading the expert rule on every sample certifies the stage when these rule rollouts agree and flags the rest for MRI, and synthetic scans balance and expand the training set. Against expert labels for 167 scans from two sites, in 5-fold cross-validation, Tau2Braak reaches 84.9% 7-stage and 89.6% 4-class accuracy in seconds per scan, on par with the MRI approach. Without retraining, it reaches 77.1% and 80.5% on ADNI4 and 69.8% and 72.8% on NACC.

---


### 148. [Will the Ships Come Back? Hedging the Recovery Assumption at Contested Maritime Chokepoints](https://arxiv.org/abs/2612.38648)

**<font color=#1a73e8>作者：</font>** Jayabrata Bhaduri, Emre Yusuf  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> When traffic through a maritime chokepoint falls sharply, planners who depend on the passage must decide within days whether to plan for a return to normal. We ask how often that assumption is right and what it costs when it is wrong. Using daily satellite-derived transit counts for 28 chokepoints from January 2019 to September 2026, we identify 334 sharp first-week falls at 26 passages and follow each for a further 60 days. The median fall keeps 24% of its first-week depth, but 28% of falls keep at least half (95% interval 21-36%), against 6% in a noise-only placebo. We then compare day-seven scenario forecasts. Assuming recovery is accurate for most falls and very wrong for a few. An equal-weight pool of a recovery scenario and a hold scenario has no significantly different average score from recovery, but large errors fall from 5.4% to 0.6% of falls, and losses are significantly lower for planners who need dependable throughput. We prove that equal weights minimise a bound on worst-case regret between the two scenarios. A case study of the July 2026 Red Sea attacks shows a jump-diffusion and two versions of a time-series foundation model centred near pre-event traffic while observed traffic stayed 25% below it. There, a simple hold scenario and PHINN-2, a topology-conditioned generative forecasting model, both did better than the pool. The pool is therefore insurance and not a best forecast. For sustainment planning in contested waters, the recovery assumption should be stated, priced and hedged.

---


### 149. [KiMamba-FS: Kinematic Keyframe Selection and Text-Guided Mamba for Few-Shot Sign Language Recognition](https://arxiv.org/abs/2612.38650)

**<font color=#1a73e8>作者：</font>** Trong Tran, Duc Cuong Pham, Dat Tran-Anh 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Few-Shot Sign Language Recognition (FSLR) aims to recognize unseen sign categories from only a few labeled examples, reducing the dependence on large annotated corpora. This task remains challenging because sign videos contain fine-grained spatiotemporal dynamics, while supervision is highly limited. Although Transformer-based models can capture long-range temporal dependencies, their quadratic complexity with respect to sequence length limits their efficiency for video modeling. In contrast, Mamba provides linear-time sequence modeling, making it suitable for efficient temporal representation learning. We present KiMamba-FS, a text-guided Mamba framework for FSLR. The framework consists of three main components. First, Kinematic Keyframe Selection uses hand, mouth, and facial motion to select informative frames, reducing redundant or weakly discriminative temporal content. Second, a Fragment-Temporal Mamba branch models local sign-motion patterns within multi-scale temporal fragments and aggregates long-range dependencies over the reconstructed sequence. Third, a text-video contrastive objective aligns video representations with sign gloss embeddings, encouraging a semantically structured feature space for few-shot recognition. Experiments on WLASL, ASL Citizen, and VSL show that KiMamba-FS achieves strong performance over representative few-shot baselines across multiple N-way 1-shot settings while maintaining favorable efficiency for temporal modeling. The source code is publicly available at this https URL.

---


### 150. [Query-Free Adversarial Face Generation via Reference-Conditioned Composition](https://arxiv.org/abs/2612.38662)

**<font color=#1a73e8>作者：</font>** Chanwoo Hwang, Seunghun Paik, Changjin Kim 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Face recognition is widely deployed for identity verification in security-sensitive applications. Verification accepts faces whose representations lie sufficiently close to a reference, defining an acceptance region in a space learned to discriminate identities. Attribute information remains encoded alongside identity even though this objective neither specifies it nor explicitly constrains its variation within the accepted region. Motivated by this coexistence, we study query-free adversarial face generation using a public gallery and accessible recognition models as surrogates for an unseen target model. The goal is to find a representation that yields a face with a chosen race or gender different from the reference, while the target model accepts it as the reference identity. A global approximation of the chosen attribute class produces a candidate representation by projecting the reference representation onto it, but fitting the approximation without the reference obscures the class representations nearest to that reference. We instead form a new representation through reference-conditioned composition, ranking the chosen-class gallery by similarity to the reference and composing the nearest representations. Across independently trained models, gallery representations ranked near the reference tend to remain near it, as do their compositions; aggregating surrogate rankings further improves transfer. Our attack reaches success rates up to 94.3% on AWS Rekognition and 95.0% on Tencent Cloud at default thresholds; at the stricter settings recommended by AWS for law-enforcement use and documented by Tencent at a false match rate of $10^{-5}$, it retains rates up to 55.0% and 80.0%, respectively.

---


> [!TIP]
> 当前位于：**101-150**（第 3/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | **101-150** | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-287](./part-06.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
