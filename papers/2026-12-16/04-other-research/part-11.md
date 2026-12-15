# 📦 其他研究 | 2026年12月16日

> 本类共 **595** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**501-550**（第 11/12 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | **501-550** | [551-595](./part-12.md)

---

### 501. [PoseSpecGS: Pose-Aligned Multimodal Gaussian Splatting with Spectrum-Response Rendering](https://arxiv.org/abs/2612.22300)

**<font color=#1a73e8>作者：</font>** Tao Cheng, Xingxuan Li, Yuanhang Lei 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multimodal novel-view synthesis aims to reconstruct a unified scene representation from images acquired by sensors with distinct image-formation characteristics. However, modality-dependent appearance and inaccurate camera poses hinder learning a compact, reusable representation. We present PoseSpecGS, a pose-aligned Gaussian splatting method with spectrum-response rendering for multimodal novel-view synthesis. Inspired by sensor spectral responses, we first introduce Spectrum-Response Rendering, which synthesizes modality-specific images from alpha-composited shared Gaussian spectral features using compact modality-channel response operators. To address pose inaccuracies, we further introduce Cross-Modal Alignment, which registers auxiliary-modality cameras to an RGB structure-from-motion backbone and jointly refines their poses and scene parameters using RGB-guided reprojection consistency, without known rig extrinsics or synchronized frame correspondences. The representation supports static and time-conditioned multimodal reconstruction. Moreover, shared response operators pretrained across scenes enable zero-shot one-to-multimodal transfer under RGB-only supervision. Experiments demonstrate state-of-the-art reconstruction quality on the evaluated benchmarks, with reduced model storage and fewer training iterations.

---


### 502. [Graph Neural Network-based Quantification of the Reserve Capacity of Steel Beams](https://arxiv.org/abs/2612.22307)

**<font color=#1a73e8>作者：</font>** Sergei Garmaev, Yasser El Kouhen, Tianyu Gu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Steel structures are prone to inelastic local instabilities that cause deterioration in their strength and stiffness. To inform decisions on whether deformed steel members can remain in service in the aftermath of extreme events, this work develops a deep learning-based framework that quantifies the reserve capacity of hot-rolled wide-flange steel beams directly from point cloud data capturing their deformed shapes due to local buckling. A dataset of wide-flange steel beams under monotonic and cyclic loading is generated via physics-based continuum finite element simulations, comprising 14,921 point cloud samples with reserve capacity annotations. The primary failure mode of the steel beams is inelastic local buckling. Geometric feature engineering, including curvature-based descriptors sensitive to local buckling, is used to enhance the structural representation. Several graph neural network architectures are evaluated on the task of predicting the reserve capacity, demonstrating reliable estimates of the reserve capacity with a mean prediction error of only 0.6\% for beams with reserve capacities above 40\% relative to their peak resistance. To enable reliable decisions regarding structural repairs, the predictive uncertainty is quantified by modeling both aleatoric and epistemic components: aleatoric uncertainty is learned through an auxiliary variance prediction, and epistemic uncertainty is captured using an ensemble of independently trained models. Overall, the presented work demonstrates that the reserve capacity of steel beams can be accurately inferred from geometric data alone, paving the way for automated, data-driven assessment methods that facilitate the inspection of steel structures.

---


### 503. [First-Order Convergence to Local Minimax Points](https://arxiv.org/abs/2612.22308)

**<font color=#1a73e8>作者：</font>** Yixuan Chen, Kangning Cui, Jeonseong Kim 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We study the first-order convergence problem for local minimax points posed by Chae, Kim, and Kim (2023). For payoffs with locally Lipschitz gradients, we construct a deterministic gradient method that needs no Lipschitz bound. Whenever its reported sequence converges, the limit is a local minimax point, and every local minimax point is attained by starting there. A solution isolated among stationary points attracts an open neighborhood, even with a singular Hessian and no linear bound on the response radius. For every uniform Borel method, deterministic or randomized, there is a bounded $C^\infty$ game in three variables whose unique local minimax point has a basin of measure zero, even if the method may converge to incorrect points on other runs. Under strict second-order conditions, a second method achieves local geometric convergence with $d+2$ gradient queries and $O(d^3)$ arithmetic operations per round.

---


### 504. [Med-SeNaTra: Content-Adaptive Grouping for Generalizable Medical Image Segmentation](https://arxiv.org/abs/2612.22310)

**<font color=#1a73e8>作者：</font>** Luca Drole, Emin Sadikhov, Ender Konukoglu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Accurate delineation of anatomical boundaries is critical in medical image segmentation, yet most segmentation architectures progressively downsample features on a fixed spatial grid and rely on a decoder to recover fine spatial detail. Native Segmentation Vision Transformers (SeNaTra) replace fixed grid-based downsampling with content-adaptive grouping, whose token assignments can be composed to propagate predictions through the feature hierarchy. We investigate this paradigm for medical image segmentation, finding that SeNaTra achieves strong segmentation performance and generalizes effectively across domain shifts, and introduce Med-SeNaTra, a lightweight adaptation that fuses predictions across the grouping hierarchy and replaces fixed patch-to-image interpolation with image-conditioned learned refinement. On brain and abdominal MRI and CT datasets from multiple acquisition domains, evaluated in-domain and zero-shot across sites and modalities, Med-SeNaTra is competitive with or outperforms established convolutional and transformer-based architectures. Code is available at this https URL

---


### 505. [Zero-Shot Logical Reasoning for Arbitrarily Structured Queries on Knowledge Graphs](https://arxiv.org/abs/2612.22311)

**<font color=#1a73e8>作者：</font>** Seheon Kim, Jaejun Lee, Joyce Jiyoung Whang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Real-world complex logical query answering (CLQA) requires reasoning over arbitrarily structured existential first-order (EFO) queries on unseen knowledge graphs (KGs). However, existing methods are often restricted to tree-shaped queries or fixed KGs. Moreover, they often rely on link predictors designed to predict a missing entity for a single triplet, making them suboptimal for queries involving multiple atoms that form complex structures. We propose VASIL, the first foundation model for CLQA designed to directly answer EFO queries with arbitrary structures in a zero-shot manner. Given an EFO query on a KG, VASIL autoregressively infers probability distributions of the variables while jointly predicting mutually dependent variables. At each step, it labels the entities and relations in the KG based on the atoms involving the variables being resolved and performs message passing over the labeled KG. The resulting representations are used to resolve the variables, yielding predictions conditioned on both the KG and the query. To train VASIL across diverse query structures, we construct queries by merging multiple random walks, a procedure that theoretically covers all conjunctive EFO query structures. Because variables are predicted based solely on the structures of the query and the labeled KG, VASIL can perform CLQA on KGs containing unseen entities and relations. Experiments on 37 benchmarks show that VASIL outperforms baselines in answering queries requiring reasoning beyond simple link prediction, including non-tree-shaped or multi-free-variable queries.

---


### 506. [Learning Event Perturbation Field for Continuous Event Stream-Based Object Tracking](https://arxiv.org/abs/2612.22313)

**<font color=#1a73e8>作者：</font>** Fuling Lin, Junjie Ye, Zhiqiang Chen 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Event-based cameras offer promising potential for object tracking due to their high temporal resolution and low latency. However, the sparse and asynchronous nature of event streams makes it nontrivial to construct effective representations for event-only tracking. Existing methods predominantly rely on handcrafted event encodings, which are agnostic to downstream tracking objectives and often fail to fully exploit the temporal structure of events. In this work, we show that variations in tracking objectives fundamentally affect how event information should be represented, motivating the need for a task-adaptive event representation. We propose a novel Event Perturbation Field (EPF), a learnable and stackable event representation that enables end-to-end optimization of event features for object tracking. EPF models raw events as a learnable event vector field, capturing temporal perturbations in a flexible and objective-aware manner. To demonstrate the effectiveness of EPF for continuous event stream-based object tracking, we develop a transformer-based tracking framework that directly bridges raw event streams and target state prediction. Comprehensive experiments validate the advantages of EPF, and our tracker achieves state-of-the-art performance on multiple challenging event-based benchmarks. Video demos and code are available at: this https URL

---


### 507. [DAMN-GS: Decoupled Appearance and Motion for Non-rigid Gaussian Splatting](https://arxiv.org/abs/2612.22321)

**<font color=#1a73e8>作者：</font>** Mahtab Dahaghin, David Svitov, Alessio Del Bue 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Dynamic Gaussian splatting captures fine appearance detail with dense Gaussians, but querying a deformation field for each Gaussian per frame makes motion computation scale with appearance density. Organizing motion around scene structure allows many detail primitives to share a compact deformation model. We introduce DAMN-GS, a dynamic scene representation built from Quads, each comprising a deformable rectangular parent and nested Gaussians. We first reconstruct coarse geometry with the parents, then initialize Gaussians in their local frames. Each parent receives one deformation-field query per frame for rigid motion, while four learned corner controls define a spatially varying local warp that the Gaussians follow analytically. The same warp mechanism makes a trained scene editable without retraining. When a part is re-posed, the surrounding Quads follow, and each Quad absorbs residual non-rigid motion by warping its corners, allowing surfaces to stretch and bend, with fewer artifacts on average than prior editable methods. DAMN-GS outperforms state-of-the-art methods in average PSNR on D-NeRF with 13.5x fewer deformation queries than Grid4D, and at a matched number of Gaussians renders faster on every scene and is more accurate on average. For compact deployment, fitted cubic B-splines can replace the deformation field after training. The fitted global trajectories occupy 2.5x less storage than the deformation field they replace, with an average PSNR decrease of 0.36 dB on D-NeRF. Project page: this https URL.

---


### 508. [Planning from Imitation: Slow Features and On-Policy Data for JEPA World Models](https://arxiv.org/abs/2612.22322)

**<font color=#1a73e8>作者：</font>** Zihao Ren, Shuyuan Zhu, Feiyu Chen 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Joint-embedding predictive architecture (JEPA) world models learn latent dynamics from offline trajectories without reconstruction, and reach a goal by searching for actions whose predicted embedding approaches the goal embedding. However, the same trajectories can also train a goal-conditioned imitation policy without search, and the standard protocol does not show in which cases planning outperforms such a policy. In experiments with LeWM on four tasks, we observe that imitation can outperform the planner by a wide margin under this protocol, in which the start and the goal lie on one training trajectory; on PushT, both fail on most episodes once the goal is taken from another trajectory, where planning is expected to help. We attribute these failures to two problems: the latent $L_2$ distance saturates beyond a short range and provides no search direction toward distant goals, and the learned predictor is optimistic about the plans that the search selects. To address both problems, we propose Planning from Imitation, a planner that initializes its search from the imitation policy, scores plans with a closed-form slow-feature distance on the frozen latent, and refines its predictor and policy on its own trajectories. At the planning cost of LeWM, it solves 84.6% of official and 59.4% of cross-trajectory goals on PushT, against 69.8% and 8.2% for imitation trained on the same data; it outperforms imitation in every PushT setting and is the best planner in every PushT and Cube setting. Code is available at this https URL.

---


### 509. [CrackConcord: Evidence-Negotiated Semi-Supervised Vision-RWKV for Lightweight Multimodal Crack Segmentation](https://arxiv.org/abs/2612.22325)

**<font color=#1a73e8>作者：</font>** Hanxu Zhang, Chen Jia, Hui Liu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Achieving robust pixel-level crack segmentation with limited annotated multimodal data and low computational cost remains challenging in structural inspection. Existing semi-supervised methods propagate pseudo labels from a single fused prediction, making them vulnerable to cross-modal noise, unreliable auxiliary responses, and confirmation bias in sparse crack regions. To address these limitations, we propose CrackConcord, a lightweight semi-supervised Vision-RWKV framework for multimodal crack segmentation. It comprises a two-stage encoder built upon the Conservation-Guided Topology Navigator (CGTN) backbone, a Reliability-Guided Cross-Modal Purification (RGCP) decoder, and an Evidence-Negotiated Pseudo-Label Consensus (ENPC) strategy. The CGTN backbone embeds Flow-Consistent Topology Regularization (FCTR) into Vision-RWKV, where flow-aware directional diffusion and recovery encourage long-range crack continuity while preserving thin structural details. RGCP uses RGB features as the anchor and employs Reliability-Gated Wavelet Dynamic Convolution (RGWDConv) to verify, refine, and selectively inject auxiliary responses, suppressing unreliable cross-modal evidence before prediction. For unlabeled data, ENPC reconciles fused, RGB, and representative auxiliary predictions, allowing reliable modality-specific evidence to correct uncertain fused pseudo labels and reduce confirmation bias. Experiments on three multimodal crack datasets demonstrate state-of-the-art (SOTA) label-efficient segmentation. On the light-field depth benchmark using only 25\% labeled data, CrackConcord achieves an F1 score of 0.8225 and an mIoU of 0.8481 with only 0.80M parameters. The code is available at this https URL.

---


### 510. [Resolving Ambiguity in Unmarked Urdu Text: A Compact Convolutional Tagger with Lexical Priors for Offline Diacritic Restoration](https://arxiv.org/abs/2612.22337)

**<font color=#1a73e8>作者：</font>** Muhammad Mahwiz khalil  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Urdu is ordinarily written without short vowel marks, which leaves pronunciation and meaning ambiguous for learners and for speech systems. This research presents Zabar Mini, abbreviated as ZM, a compact diacritic restoration system that joins a character level convolutional tagger of 159,824 parameters with word level pronunciation evidence while preserving every base letter of the input. The neural component is trained from scratch on densely annotated text, a pronunciation lexicon and naturally marked editorial writing. Experiments are conducted on a dense test set of 34,441 letters and on 6,120 short vowels supplied in editorial text. The full decoding style achieves 93.48% letter accuracy and 87.58% exact word accuracy, and lexical evidence adds 4.11 points over the neural tagger alone, while the prose style recovers 80.44% of editorial short vowels. In conclusion, the findings indicate that a small tagger supported by lexical priors can restore Urdu diacritics offline with 93.48% letter accuracy, although unfamiliar words remain difficult and an independent blind evaluation is still required.

---


### 511. [Lifted Geometry-Aligned GNNs for Max-k-Cut](https://arxiv.org/abs/2612.22340)

**<font color=#1a73e8>作者：</font>** Yeqing Qiu, Ye Xue, Akang Wang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Max-$k$-Cut is a fundamental NP-hard combinatorial optimization problem. Although learning methods have shown promise, generic architectures often overlook the underlying problem geometry, potentially limiting generalization, while some approaches require costly instance-specific adaptation at inference. In this paper, we introduce a family of KL divergences with node-specific weights for probability simplex relaxation, capturing node heterogeneity in the objective while respecting the simplex constraints. Under a unit-mean constraint on the weights, normalized node degrees uniquely minimize the exact relative smoothness constant, yielding the Geometry-Aligned KL (GA-KL) divergence. The resulting GA-KL mirror descent (GA-KL MD) provides an analytical solver tailored to the relaxed Max-$k$-Cut problem. We develop Lifted Geometry-Aligned Graph Neural Networks (LGA-GNNs) by lifting these updates into higher-dimensional latent spaces and incorporating trainable transformations to enhance representation ability. Recurrent application of the learned operator enables further refinement at inference without increasing model size. Experiments on random geometric graphs (RGGs) with up to $10^6$ nodes, Gset instances, and diverse real-world networks demonstrate strong solution quality and practical scalability under matched runtime budgets for $k\in\{2, 3, 4, 5\}$. Moreover, LGA-GNN generalizes effectively to graphs that are $100\times$ larger and to heterogeneous real-world structures.

---


### 512. [Decentralized Coordination and Physics-Based Accountability of Grid-Forming Inverters through AI Agent Representations](https://arxiv.org/abs/2612.22353)

**<font color=#1a73e8>作者：</font>** Dan Mitrea, Tudor Cioara, Liana Toderean  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> The coordination of distributed grid-forming inverters is challenging because independently owned resources must achieve system-level stability and power-sharing objectives using decentralized and potentially malicious information about local capabilities and operating conditions. In this paper, we address this problem by introducing a decentralized coordination mechanism that combines AI agents, blockchain-based smart contracts, and physics-informed validation. Each AI agent, representing a specific grid-forming inverter, declares the inverter's expected power contribution for each coordination epoch, while smart contracts enforce the coordination rules and maintain an immutable record of declared and observed behaviour. A physics-based detection mechanism, combining cumulative-sum change detection with feeder-level physical constraints, identifies deviations between the agent's declarations and the associated inverter's physical behaviour without interfering with real-time stability dynamics. The AI agents are linked to their corresponding physical inverters through an ERC-8004-based identity and reputation layer offering a verifiable on-chain identity and enabling accountability and adaptive reduction of the inverter's contribution when misbehaviour is detected. Evaluation results using the PTProsumer dataset show that coordination reduces the mean absolute frequency deviation from 133 to 47 mHz under honest operation. When two of four malicious agents collaborate, detection reduces the deviation from 223 to 80 mHz, while incorporating declared uncertainty reduces false penalties from 18 to 6 per day. Experiments with up to 100 inverters demonstrate manageable computational and blockchain overhead.

---


### 513. [Resting-State NMF Suppression for Unsupervised Eigenvector-based MI Onset Detection in EEG](https://arxiv.org/abs/2612.22359)

**<font color=#1a73e8>作者：</font>** Aadhar Gupta, Jyoti Maheshwari, Tapan K. Gandhi  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Asynchronous brain-controlled prostheses require continuous detection of motor-intention onset rather than retrospective trial-wise classification. Invariant-subspace principal angle (PA) tracking detects such EEG transitions but is masked by persistent resting-state activity. A subject-specific Non-Negative Matrix Factorization (NMF) basis learned from resting EEG estimates this background. Subtracting it from event-related epochs before PA analysis highlights subtle task-relevant patterns. Across nine subjects and 144 trials per subject, NMF rank produced a non-monotonic response, with K = 2 giving the strongest enhancement in both mu and beta bands. Mu-band PA signal-to-noise ratio (PA-SNR) reached 9.23 times baseline (19.3 dB), a 49% gain; beta-band PA-SNR increased by 63%. Temporal alignment between PA peaks and mu-band ERD improved from 53.0% to 64.9%. Mu-band local prominence and Hoyer sparsity increased by 151% and 39%, respectively, indicating sharper peak isolation and reduced background clutter. Gains held across all nine subjects (Wilcoxon p = 0.002), suggesting that background suppression improves transition saliency while retaining physiological grounding. The enhancement-optimal rank agreed with resting-state spectral dimensionality in 7 of 9 subjects (effective rank in mu; variance rule in beta), suggesting that rank may be estimated from resting data when labelled calibration is impractical. The label-free, lightweight and interpretable framework is a promising candidate for BCI and prosthetic onset detection, pending online validation. This NMF principle may also benefit other EEG applications where background suppression can accentuate task-relevant neural dynamics.

---


### 514. [PeptSol: An Open Benchmark for Organic-Solvent Solubility of Protected Peptide Intermediates](https://arxiv.org/abs/2612.22369)

**<font color=#1a73e8>作者：</font>** Alexander Arjun Lobo, Marc Saouda, Urvi Awasthi 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Liquid-phase peptide synthesis (LPPS) offers a scalable route to peptide manufacturing, but route development still depends on empirical solvent screens because each protected intermediate must be soluble for reaction and recoverable for purification. Protecting groups, terminal modifications, and noncanonical residues that govern this behaviour are poorly represented in existing peptide property benchmarks. We introduce PeptSol, an open benchmark of 1388 hand-curated protected-peptide solubility observations with chemistry-aware splits and strong fingerprint baselines. The corpus is narrowly sampled: 92.5% of observations come from one historical research programme. Across seven frozen molecular encoders, PeptideCLM-2 reaches binary macro-F1 of 0.843 on the historical subset and 0.824 on the augmented corpus under parent-peptide-held-out evaluation. Under the shared XGBoost head, no encoder establishes an improvement over fingerprints with explicit molecular descriptors; rankings vary across tasks and splits. The dataset, reproducible evaluation protocol, and baseline study establish a shared benchmark for evaluating molecular representations for protected-peptide chemistry.

---


### 515. [HyMFU-Net: Fuzzy Uncertainty-Aware Hybrid Feature Fusion for Multispectral Classification](https://arxiv.org/abs/2612.22376)

**<font color=#1a73e8>作者：</font>** Kamalesh Panda, Adyasa Patnaik, Soumya Ranjan Nayak  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Accurate land-use and land-cover classification from satellite imagery supports a range of environmental monitoring tasks. Models that rely on a single feature representation may struggle to capture the diverse spatial and spectral patterns present in multispectral data. We propose a hybrid, multi-branch architecture that addresses this limitation. A ResNet-50 convolutional network and a Swin-Tiny transformer jointly extract global features, which are fused into a joint representation. Three specialized branches process the input in parallel: a morphological branch captures structural patterns, a graph attention network models relationships among SLIC superpixels, and a learnable wavelet branch extracts frequency information. Each specialized branch output is modulated by an independent learned sigmoid gate before being combined with the global representation. Monte Carlo Dropout provides predictive uncertainty estimates, which are passed along with the combined features to a fuzzy classification layer with 32 rules and Gaussian, Sigmoid, and Triangular membership functions. Evaluated on the 13-band EuroSAT multispectral dataset, the proposed model achieves an overall accuracy of 98.42%. These results indicate the potential of combining complementary feature representations with uncertainty-aware classification for satellite image classification.

---


### 516. [Wrist2HR-Twin: A Physiology-Centred Inference Pipeline from Wrist Inertial Sensing to Interpretable Personalized Heart-Rate Trajectories](https://arxiv.org/abs/2612.22377)

**<font color=#1a73e8>作者：</font>** Yaowen Zhang, Libera Fresiello, Ying Wang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Smartwatches measure daily heart rate (HR) but do not indicate whether it matches activity-induced metabolic demand. We present Wrist2HR-Twin, a three-stage, physiology-centered pipeline that estimates personalized HR trajectories from wrist motion data through metabolic-proxy (Module 1) and oxygen-uptake (VO2; Module 2) estimation to HR estimation with interpretable physiological outputs (Module 3). The pipeline was internally validated on an 8-participant daily-life simulation dataset and externally validated on 33 healthy adults. We assessed accuracy, physiological interpretability and plausibility, and error localization, benchmarking against eight data-driven models. Compared to the pipeline's core deep learning component (multilayer perceptron; MLP), ours achieves identical median HR estimation error internally (MAE: 7.0 vs. 7.0 bpm) but significantly higher error externally (13.8 vs. 8.4 bpm). For plausibility, all HR estimates from Wrist2HR-Twin and benchmark models were physiologically plausible within 40-220 bpm and hold strong positive median Spearman correlation between estimated HR and measured VO2 (rho>0.705). For interpretability, our pipeline additionally outputs VO2, intermediate gas-exchange states and metabolic-hemodynamic parameters, mostly physiologically consistent with prior studies. For error localization, replacing Module 1 outputs with metabolic equivalent of task references reduced externally-validated HR MAE from 13.8 to 5.1 bpm. Its MAE was significantly lower than or competitive with the MET-driven benchmark models except the CNN-LSTM. The current bottleneck highlights the limitations of translating wrist motion-derived mechanical energy into a physiologically meaningful metabolic demand proxy, motivating future development of a dedicated biomechanical-to-metabolic coupling module to bridge these two behavioral and physiological layers.

---


### 517. [Target-Sensitive Interpersonal Animation Generation](https://arxiv.org/abs/2612.22384)

**<font color=#1a73e8>作者：</font>** Sinan Sonlu, Uğur Güdükbay  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Expressing personality is crucial in human animation to achieve realism and enhance communication. We focus on interpersonal animations depicting target-sensitive actions, such as handshakes, to build a data-driven model for personality-based dyadic motion synthesis. However, since datasets with personality annotations are rare, we first introduce personality labels to a subset of animations from well-known datasets with high style variance. To this end, we conduct a user study in which participants rate the animation samples based on their perceived personality. We define a set of motion parameters based on distances, angles, and volumes calculated across different combinations of body joints. Then, we identify the motion parameters that influence personality expression through an in-depth correlation analysis. These motion parameters influence the expression of personality in our generative model. We build a transformer-based generative autoencoder that takes as input the previous and current poses of a secondary agent, along with the previous pose and the desired personality of the main agent, and outputs the main agent's current pose that expresses those traits. We train this system using dyadic motion samples to learn semantic actions, and we also use a randomly selected personality sample to learn to replicate different personality styles based on their motion parameters. We evaluate the generative model by synthesizing motions in which the main agent exhibits different personality traits. The results suggest that our approach can have a significant effect on perceived extraversion and agreeableness; its influence on the remaining factors is limited, likely due to the secondary agent's motion. Consequently, the resulting model can effectively generate personality-specific poses over time but shows less variety at different motion speeds.

---


### 518. [From Structural Distances to Metric Learning: A Conceptual Review of Architectural Floor Plan Retrieval Methods](https://arxiv.org/abs/2612.22387)

**<font color=#1a73e8>作者：</font>** Dmitrii Galimzianov, Guy Austern  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Floor plan similarity supports an important architectural task: finding relevant precedents that can inform emerging, AI-assisted workflows for design, comparison, and adaptation. Yet architectural similarity is difficult to define computationally, because plans may resemble one another in shape, spatial organization, function, or other design qualities. This paper reviews recent approaches to floor plan retrieval and examines how these different notions of similarity are represented, learned, and evaluated. Based on 15 studies published since 2021, we distinguish four methodological groups: structural distances, engineered similarity, reconstruction-based learning, and metric learning. We further examine how retrieval quality is assessed across these approaches. The review shows that while recent methods learn similarity functions from data, they are commonly supervised by predefined geometric measures rather than architectural judgement. We therefore argue that future retrieval systems should be grounded more directly in human assessments of architectural similarity and evaluated through shared, ranking-based benchmarks.

---


### 519. [Physics-Guided Spatiotemporal Dynamics and Representation Alignment for Interpretable Airport Delay Prediction in Open Aviation Networks](https://arxiv.org/abs/2612.22395)

**<font color=#1a73e8>作者：</font>** Chi Li, Ziying Cai, Xuhe Zhang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Network state forecasting can inform network optimization by anticipating congestion and disruption propagation. Airport delay prediction involves flight activity, local conditions, and influences beyond the observed network. Hybrid forecasting still faces challenges in representation alignment, information fusion, and predictive contribution analysis. We propose PODRA (Physics-Guided Open-System Dynamics and Representation Alignment), a dual-branch framework for multi-step arrival and departure delay forecasting from joint historical flow-delay observations. Its structured branch couples flows and delays in an open-system reaction-diffusion-advection model incorporating geographic exchange, bidirectional route-topology transport, local change, and external influences. A patch-based spatiotemporal Transformer learns temporal and airport-level dependencies from the same history. A timestep-wise objective promotes within-branch continuity and aligns latent states and first differences across branches before dynamic gated fusion. We characterize exact temporal scale coherence under non-collinearity and bound adjacent-step scale variation under approximate alignment. On China and U.S. arrival and departure delay tasks, PODRA reduces mean absolute error relative to each task's strongest baseline by 3.0%-6.7% at three steps and 3.4%-5.9% at twelve steps. Multilevel interpretability analyses connect component effects, representation agreement and stability, fusion weights, and cooperative game-theoretic Shapley contributions. Sensitivity, missing-observation, and efficiency experiments assess resilience and the accuracy-cost balance. The framework links network forecasts to interpretable system evolution, providing delay profiles that can support network operations and recovery decisions.

---


### 520. [GDGFE: Joint Spatial Channel Feature Enhancement for Point Clouds via Geometry Guided Cross Group Interaction](https://arxiv.org/abs/2612.22416)

**<font color=#1a73e8>作者：</font>** Ge Zhang, Chunyang Wang, Bin Liu  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Advances in deep learning have led to the development of numerous point cloud networks for visual analysis. However, the sparsity and irregularity of point clouds leave considerable room for further improvement in network performance. To enhance the feature extraction and representation capabilities of point cloud networks, we propose Geometry-Guided Dual-Domain Grouped Feature Enhancement (GDGFE). In the spatial domain, each channel group aggregates neighboring patch features based on inter-patch geometric relationships and within-group feature differences. In the channel domain, GDGFE combines local geometric information with global context to dynamically adjust cross-group interaction weights within each patch. Finally, weighted residual connections fuse the feature updates from both domains. In ablation experiments on PointMamba, incorporating GDGFE adds 0.526 million parameters and improves overall accuracy from 93.6% to 94.8% on ModelNet40 and from 89.31% to 90.35% on the PB_T50_RS split of ScanObjectNN. On S3DIS Area 5, GDGFE improves mean intersection over union (mIoU) across all four semantic segmentation backbones, with gains ranging from 1.1 to 1.7 percentage points.

---


### 521. [DiscVLN: Discriminative Multi-Trajectory Joint Decision-Making for Continuous Vision-and-Language Navigation](https://arxiv.org/abs/2612.22428)

**<font color=#1a73e8>作者：</font>** Liang Su, Zining Wang, Xinhua Lai 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Most continuous vision-and-language navigation (VLN-CE) methods cast control as autoregressive text generation, decoding a single action sequence token by token. This single-path paradigm not only incurs sequential decoding latency, but also discards directional consensus and backup continuations across closely related candidate trajectories. However, distinct candidate action sequences often share the same initial moves before diverging in later steps; retaining only one sequence ignores the support of other candidates for the current move and limits the agent's ability to adapt when locally obstructed. Motivated by this observation, we propose DiscVLN, a discriminative multi-trajectory joint decision-making framework built on a multimodal decision model. Instantiated on the 2.21B-parameter d3-nano backbone, DiscVLN takes a single-turn instruction, a fixed budget of uniformly sampled historical RGB views, and the current observation, and reuses the native option readout to score all 121 valid action chunks in a single forward pass, summing shared-prefix probabilities to unify training supervision and execution-time switching. After supervised imitation (SFT) and online DAgger fine-tuning on R2R-CE and RxR-CE, we further introduce Cache-Portfolio Policy Optimization (CPPO), an online reinforcement learning algorithm that optimizes ordered trajectory portfolios in closed loop. On the R2R-CE and English RxR-CE unseen validation splits, DiscVLN achieves 55.8% and 52.6% success rate, respectively. Holding model weights fixed, expanding cache capacity from 1 to 4 improves success rate by +1.0 and +0.5 percentage points on the two benchmarks, confirming the direct benefit of multi-trajectory joint decision-making over single-path execution.

---


### 522. [FreeRoll: An Overlooked Free Lunch for Accelerating Flow Matching Reinforcement Learning](https://arxiv.org/abs/2612.22433)

**<font color=#1a73e8>作者：</font>** Renye Yan, Jikang Cheng, Yi Gao  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Prior work improves Reinforcement Learning (RL) efficiency for generative models mainly through training strategies. Less attention goes to rollout costs. Rollouts provide samples and rewards for policy updates across RL methods, yet most existing methods adopt a fixed number of sampling steps. Optimizing dynamic sampling budgets could offer a shared, adaptable component without changing existing methods learning objectives or policy update rules. Redesigning rollouts requires checking whether current paradigms conflate sample quality with learning signal quality. Rollouts should provide effective optimization signals, not high quality sampling images. Longer rollouts may improve sampling quality, but this is not RL's ultimate goal. % Better sampling images do not necessarily yield more accurate relative rewards among candidates. So rollout compute should thus be allocated based on learning signal quality, not image quality. We propose \ourmethod, a Free Lunch approach that improves training efficiency through adaptive rollout optimization. We train \Budget~(ABA) using latents, prompts, and preceding denoising trends to allocate sampling budgets. Model performance under a standard inference protocol, in turn, provides feedback for optimizing ABA. This enables recursive joint evolution of generation capabilities and compute allocation. \ourmethod reduces average training costs by 49.2\% while improving average performance by 3.1\% without \textbf{\textit{any}} compromise.

---


### 523. [FAKAN: Feature-Adaptive KAN with Conflict-Driven Spline Refinement for Domain-Incremental Learning](https://arxiv.org/abs/2612.22438)

**<font color=#1a73e8>作者：</font>** Shivam Zample, Ashutosh Shrikant Zample, Deepti R Bathula  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Domain-incremental learning requires a model to acquire knowledge from a sequence of domains while retaining performance on previously observed domains. Parameter-efficient prompt-learning methods reduce the cost of adapting large pretrained vision transformers, but their classifier components can still face a stability-plasticity trade-off. We study this problem through the lens of additive spline classifiers and introduce FAKAN, a feature-adaptive Kolmogorov-Arnold network that allocates additional spline resolution to feature regions exhibiting evidence of domain-induced functional conflict. FAKAN compares the current classifier with a temporary probe adapted to the incoming domain, measures their per-feature functional disagreement, and weights this disagreement by the overlap between old and new-domain feature distributions. A fixed refinement budget is then allocated to high-conflict dimensions and intervals. Knot insertion is initialized to preserve the represented function, while an anchoring penalty discourages unnecessary movement of coefficients outside the refined regions. We evaluate FAKAN with frozen ViT-B/16 features in domain-incremental settings, integrating it into L2P, DualPrompt, and CODA-Prompt. Relative to the second-best method, FAKAN reduces forgetting by an average of 11.6 on DomainNet and 2.6 on CDDB-LONG, while maintaining comparable average accuracy.

---


### 524. [Beyond Observed Surfaces: Grounding Complete Object Geometry in 4D Scene Reconstruction](https://arxiv.org/abs/2612.22443)

**<font color=#1a73e8>作者：</font>** Lei Yang, Yingchen Tian, Li Wang 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Embodied systems require dynamic scene representations in which objects retain complete geometry, scene-relative size, and temporal state, rather than only the surfaces visible in each frame. Existing 4D reconstruction recovers increasingly coherent geometry and motion, but its completeness remains bounded by input-supported surfaces. We present COG4D, an object-complete 4D reconstruction framework that represents a scene as an observation-supported environment and persistent object entities, each with one prior-completed canonical geometry, one scene-relative scale, and time-varying poses. Given only RGB video and object queries, Object-Aware Scene Decomposition recovers the environment and track-indexed partial observations, Track-Level Object Completion instantiates one canonical geometry per track, and Correspondence-Guided Object Grounding anchors these objects in the scene using frozen, off-the-shelf models. A completed object is scale-ambiguous and canonical, whereas its observations are already registered to the scene; our framework bridges them by lifting render-indexed matches into object-to-scene 3D correspondences, and Track-Level Joint Grounding jointly estimates one shared scale and a temporally regularized pose sequence. Across tabletop, robot manipulation, and outdoor driving (Multi-Object, RH20T, and V2X-Real), our method achieves the highest F-score under both object-aligned and scene-grounded evaluation, improving scene-grounded F-score by up to 22% relative over the strongest baselines. Controlled analysis further shows that object completion more than doubles object-aligned recall (0.3707 to 0.8946) and raises F-score to 0.9174, while Track-Level Joint Grounding raises scene-grounded F-score from 0.6770 to 0.8939.

---


### 525. [MambaSplat-4D: Rotation-Invariant 4D Classification of Gaussian Splatting Sequences](https://arxiv.org/abs/2612.22444)

**<font color=#1a73e8>作者：</font>** Alessandro Verdiesen, H. Peter Hofstee, Zaid Al-Ars  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> While 3D Gaussian Splatting (3DGS) has revolutionized real-time rendering, its potential for spatial-temporal understanding remains underexplored. Feed-forward 3DGS now enables near-real-time per-frame reconstruction from multi-view images, making temporal sequences of Gaussian Splats a practical representation for dynamic scene modeling, yet existing methods either use point clouds, lack guaranteed rotation invariance, or cannot handle temporal sequences. We present MambaSplat-4D, a rotation-invariant architecture operating directly on the full 14-parameter feed-forward 3DGS representation (position, quaternion, scale, opacity, and DC color) in three stages: a Gaussian Lifting procedure maps all coefficients into an equivariant feature space, where a Vector Neuron transformer captures inter-Gaussian relationships; the VN-In bridge, a learned equivariant-frame projection at the spatial-temporal boundary, converts these features into rotation-invariant scalars, recovering up to the $3C-3$ independent $\mathrm{SO}(3)$ invariants when the pooled feature is full-rank; and a Mamba state-space model encodes temporal dynamics in linear time, enabling efficient classification of dynamic Gaussian Splat sequences. The projection is invariant for any learned frame, so predictions are invariant by construction under arbitrary (per-frame) $\mathrm{SO}(3)$ rotations. On static 3DGS benchmarks VN-In is level with the VNStdFeature bridge at a matched ~27k bridge budget, and on temporal 4D benchmarks it reaches VNStdFeature's accuracy with 75x fewer bridge parameters. To enable evaluation of temporal 3DGS classification, we release AeroSplat-4D, a synthetic dataset pairing temporal 4DGS sequences with aerial object classes, with its generation pipeline, the MambaSplat-4D architecture, and evaluations.

---


### 526. [Not All Prompt Tokens Should Paint: Tracing and Routing Auxiliary Tokens in Text-to-Image Diffusion](https://arxiv.org/abs/2612.22461)

**<font color=#1a73e8>作者：</font>** Ziyi Dong, Guojun Ma, Shu-Tao Xia 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Text-to-image prompts contain scene descriptions and auxiliary instructions, including style terms and artist names, specifying scene appearance. Models can confuse these roles: an artist name intended to control style may introduce an unrequested person. We study how auxiliary text changes scene content and whether its influence can be controlled while preserving appearance. We introduce AuxBench, a GenEval extension measuring unrequested content (leakage) and reduced adherence to the scene (neglect) across six models. Artist suffixes increase the unrequested-person rate by 6-52 percentage points, with leakage for single names and real prompts (2-10 points). Interventions show that the leakage channel follows the text encoder (in SDXL, SD3.5 and FLUX, mainly the end-of-text summary or pooled vector rather than the artist tokens) and also carries the desired style, but leakage is established earlier than style in five of six models. We therefore restrict auxiliary access to content formation by replacing summary conditioning, delaying auxiliary text, and passing it through learned register tokens. On DreamShaper, temporal and register routing remove 84% and 94% of artist-induced leakage while retaining 34% and 25% of the measured style. Matched adapter controls isolate the benefit of restricting the conditioning path, and training-free temporal routing reduces leakage across six models. These findings connect auxiliary-induced prompt-following failures to conditioning pathways and show that routing improves the trade-off between leakage and style.

---


### 527. [Opposites Attract: Deep Graph Anticlustering for Fair Student Group Formation](https://arxiv.org/abs/2612.22471)

**<font color=#1a73e8>作者：</font>** Elif Hucumenoglu, Ching-En Chiu, Emma Rainbow 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Collaborative group work is central to university education, and evidence favours groups that mix skill levels, where students learn by explaining and by encountering alternative perspectives. Forming such groups creates a recurring allocation challenge for universities, where each cohort is partitioned into groups, from tutorials to project teams, that are internally diverse, comparable to one another in strength, and demographically fair. Satisfying all three requirements simultaneously is a combinatorially hard optimisation problem, beyond what manual allocation can reliably deliver. To address this challenge, we present deep graph anticlustering, the joint learning paradigm of a student skill representation and a diverse, fair partition. This is achieved through a graph attention encoder, trained with a joint-embedding objective, and a differentiable group assignment, optimised together under a prescribed diversity level, group size bounds, and fairness constraints, and integrated directly into the deployed pipeline. Evaluation of the proposed grouping on two undergraduate cohorts at Imperial College London shows that the learned groups are more skill-diverse than the manual allocations and reduce demographic imbalance relative to the operational manual allocations by 64% and 76% in the two retrospective cohorts. The Department of Electrical and Electronic Engineering has adopted the framework to form the 2026/27 tutorial groups, with learning outcomes to be assessed at the end of the year.

---


### 528. [Attribute-Based Zero Trust Authorization With Per-Message Policies for MQTT-Based Aircraft Cabin IoT](https://arxiv.org/abs/2612.22477)

**<font color=#1a73e8>作者：</font>** Niklas Kuse, Gustavo de Carvalho Bertoli, Nilesh Vyas 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> The ARINC 853 standard introduces Cabin Secure Media-Independent Messaging (CSMIM), an MQTT-based protocol that connects previously unconnected aircraft cabin IoT devices to a shared communication channel. This shared channel makes access control essential, yet existing Zero Trust approaches for MQTT neither address CSMIM nor evaluate scalability across publishers, subscribers, and attributes. This paper presents an attribute-based access control (ABAC) solution that meets the requirements of CSMIM and of long-lived, multi-vendor cabin deployments without modifying brokers, the protocol, or clients that do not use message policies. We further introduce message policies, publisher-provided access policies for individual messages that require neither prior policy registration nor key exchange. We evaluated the solution in a load test with broker, enforcement point, and decision point sharing a single core of a single-board computer, using 250 runs per scenario and a baseline without policy enforcement. Scaling each dimension while holding the others at 50 publishers, 50 subscribers, and 10 attributes, we bracket the capacity boundaries at 50-100 attributes, 100-200 subscribers, and 100-200 publishers. The observations are consistent with two saturation mechanisms: a throughput limit in the enforcement-decision request path (highest stable throughput 333 packets/s) for publishers and subscribers, and growing policy-evaluation cost for attributes. No unauthorized message was delivered in any of 3,247 runs, and in stable scenarios enforcement added 10-21 ms to the median end-to-end latency. The solution is thus feasible for CSMIM cabin deployments that stay below about 333 packets/s and 50 attributes per decision on such hardware.

---


### 529. [RxMAS: An Evidence-Driven Multi-Agent System for Traceable Medication Recommendation](https://arxiv.org/abs/2612.22478)

**<font color=#1a73e8>作者：</font>** Yue He, Huangwei Chen, Zuyi Long 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Medication recommendation is an important task in clinical decision support, aiming to identify a safe medication set for the target visit. Existing methods have improved predictive performance and medical reasoning. However, most methods still provide limited traceable evidence for specific medication choices and make little distinction among different medication needs. To address these limitations, we propose RxMAS, an evidence-driven multi-agent system for traceable medication recommendation. RxMAS treats the complete medication set as the decision unit in a hierarchical candidate space that distinguishes the continuation of current medications from the selection of additional medications. A dual-source evidence mechanism integrates empirical prescribing evidence with medical knowledge evidence. The resulting evidence is used to assess candidate medication combinations in terms of therapeutic goal coverage, support from prescribing priors, and patient-specific safety risks. The system links medication inclusion or exclusion decisions to supporting evidence, establishing a traceable evidence trail for an auditable recommendation report. Experiments on MIMIC-III and MIMIC-IV show that RxMAS improves medication recommendation performance and effectively controls drug-drug interaction risk.

---


### 530. [CLASP: Lightly Annotated Support Collages for Insulator Segmentation](https://arxiv.org/abs/2612.22481)

**<font color=#1a73e8>作者：</font>** Hughes Perreault, Guillaume Houle, Mohamed Gaha 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Power utility inspection campaigns generate large volumes of imagery, placing a substantial workload on experts responsible for defect assessment and maintenance prioritization. This motivates AI-assisted inspection methods that can support defect recognition while reducing the need for costly task-specific annotations. This paper introduces CLASP (Collage-based Lightly Annotated Support Prompting), a sparse-support segmentation approach that arranges a few annotated support images and an unlabeled query on a shared canvas to guide a frozen SAM~3 model through support boxes, rendered point cues, and text. CLASP requires neither task-specific support pixel masks nor segmentation fine-tuning. On 252 public query images, CLASP improves mean foreground IoU from 0.351 with query-only prompting to 0.859, including empty predictions. The resulting masks are further evaluated for downstream utility inspection tasks. For unsupervised grouping of single- and double-shed pin insulators, CLASP improves the adjusted Rand index over the no-collage pathway. For three-class defect-severity classification on internal images, CLASP also improves macro-F1 and major-defect recall over the no-collage pathway. These results demonstrate that reusable sparse-support prompting can substantially improve foreground isolation while producing representations useful for object-type grouping and defect-severity assessment, without task-specific segmentation training.

---


### 531. [SmearLens: Cell-Guided Region Selection for Bone Marrow Smears](https://arxiv.org/abs/2612.22482)

**<font color=#1a73e8>作者：</font>** Afshin Bozorgpour, Edgar Jost, Dorit Merhof  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A bone marrow differential can be biased when the fields selected for counting underrepresent a cell lineage. Experts mark only a subset of usable fields, so annotation agreement alone cannot establish whether a sample is representative. We present SmearLens, a field selector that learns from expert choices and cellular measurements. Two frozen encoders rank fields relative to their slide and surrounding tissue. Agreement between their rankings determines the weight of expert guidance. A cell-scale atlas supervises a complementary regional predictor and inspects only shortlisted fields at inference. Trained on Cohort A, SmearLens achieves an AUC of .802 for expert counting fields at B and .815 for a cell-derived reference at C. Mean external AUC rises from .759 for the strongest baseline to .809. On 36 slides from A, we sample 2% of unmarked tissue and compare cell-type proportions from an independent probe with expert counts. Mean total variation distance falls from .294 for the best ranking-only baseline to .245. With identical refinement, SmearLens yields lower distances in 17 of 18 comparisons across training cohorts, baselines and budgets. Selecting four fields requires cell-scale inspection of about 1% of candidates at A. Code and trained models are available at this https URL.

---


### 532. [Divergence of Learning Dynamics and Compactification on Quiver Moduli](https://arxiv.org/abs/2612.22491)

**<font color=#1a73e8>作者：</font>** Siu-Cheong Lau  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> When must the weight norm tend to infinity during Euclidean training, and how can learning continue? Our Divergence Theorem gives criteria for gradient flow and full-batch gradient descent. Consider a class of smooth regression networks of arbitrary width with a shared scalar affine bottleneck. For almost all datasets with $p\geq 1$ features and at least $p+2$ observations, there is an open set of initial conditions from which each output weight grows in magnitude on the order of $t^{1/3}$ under gradient flow. The limiting model still admits strict descent. Using framed quiver moduli (Jeffreys and Lau, arXiv:2101.11487 and arXiv:2201.05900), we define a smooth reconstruction loss on a compact space of networks. From one selected model trained on BoolQ features, Euclidean gradient flow approaches a chart boundary asymptotically while gradient flow for a metric defined by quiver paths crosses it in finite time. Our Convergence Theorem gives conditions under which stochastic gradient descent approaches the critical set almost surely and converges to one critical point if the set is finite. In next-byte prediction, normalized frames reduced test loss relative to fixed coordinates in all 48 paired comparisons across six frozen predictors.

---


### 533. [Mamba-TADL: Long-Term Temporal Audio Description Localization](https://arxiv.org/abs/2612.22496)

**<font color=#1a73e8>作者：</font>** Adrienne Deganutti, Simon Hadfield, Andrew Gilbert  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Audio description is the short narration a broadcaster inserts within a movie or TV program so that blind and visually impaired viewers can follow the story. It must convey important visual information without interrupting dialogue or other essential sounds. Determining when to insert a description is challenging, as the suitability of a dialogue gap depends not only on its duration but also on the visual events and narrative context extending through the program. We introduce Mamba-TADL, a multimodal framework that directly localizes AD intervals within full-length programs rather than short, preselected clips. Our approach combines audio, visual, and speech-gap features through CueAlign, a cue-guided modulation mechanism that conditions audiovisual representations on dialogue structure. A multiscale bidirectional Mamba detector learns narrative dependencies across description intervals throughout the entire program in a single forward pass. To support this task, we introduce BBC-AD, a dataset containing 333 full-length television programs, spanning 251 hours and 25,559 professionally produced human AD labels.

---


### 534. [CSAF: Machine Learning for Survival Analysis in Colon Cancer](https://arxiv.org/abs/2612.22498)

**<font color=#1a73e8>作者：</font>** Lorenzo Caglioti, Franco Rugolon, Daniele Maria Papetti 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Stage II-III colon cancer patients with similar pathological stages may experience substantially different recurrence and survival outcomes, highlighting the need for improved prognostic stratification. Machine learning (ML) models may support this task by combining clinical, pathological, and biomarker information, but their evaluation should reflect the data realistically available at the clinical decision point. We present CSAF, a survival analysis framework evaluated on a curated cohort of 519 stage II-III colon cancer patients. Overall Survival and Disease-free survival are modeled as time-to-event outcomes using Cox Proportional Hazard, Random Survival Forest, Survival Support Vector Machine, and XGBoost Accelerated Failure Time models, evaluated against a clinician-defined score under a nested grouped cross-validation scheme designed to prevent information leakage. We also introduce CSAF-2S, a two-stage variant in which classifier-predicted recurrence probabilities are incorporated as an additional prognostic feature. Models trained with the observed follow-up-derived recurrence variable achieved high apparent performance, inflated by temporal leakage since this variable is not available at the time of surgery. When restricted to perioperative clinical and biomarker-derived variables, performance decreased to clinically realistic estimates comparable to the clinician-defined score. The two-stage variant provided only limited additional improvement in this cohort. These findings highlight the importance of temporal consistency in predictor selection, careful validation of prognostic models, and benchmarking ML models against simple clinical scores in structured oncology cohorts.

---


### 535. [From Probabilistic Argumentation to Three-Valued Weighted Gradual Semantics](https://arxiv.org/abs/2612.22509)

**<font color=#1a73e8>作者：</font>** Alessio Zaninotto, Nir Oren, Bruno Yun 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Acceptance-only approaches to argumentation fail to distinguish between an argument being rejected and merely undecided. We combine probabilistic argumentation frameworks (PrAFs) and weighted gradual semantics by interpreting an argument's weight as its probability of being present. We show how to replace uncertain attacks by uncertain arguments while preserving the label probabilities of all original arguments. On this basis, we define PrAF-based weighted gradual semantics for grounded, preferred and stable labellings under both sceptical and credulous inference. Our central contribution is a three-valued semantics that assigns to each argument a triple of degrees, corresponding to being accepted, rejected, and undecided. We study the resulting semantics axiomatically. We recall the standard single-valued principles, introduce new principles tailored to the three-valued setting, and characterise which principles each variant satisfies.

---


### 536. [Semi-Bandit Learning for $k$-of-$n$ Sequential Testing](https://arxiv.org/abs/2612.22510)

**<font color=#1a73e8>作者：</font>** Anupam Gupta, Viswanath Nagarajan, Rayen Tan 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> The $k$-of-$n$ testing problem is a fundamental stochastic optimization problem, where one performs costly tests sequentially in order to determine whether at least $k$ out of $n$ tests pass. The outcome (pass/fail) of each test is initially unknown, but the pass probabilities $\{p_i\}_{i=1}^n$ are known. There is an elegant exact algorithm for this problem that minimizes expected testing cost. However, an important drawback of this model (and stochastic optimization more generally) is that it requires precise knowledge of the probabilities. We address this issue through the lens of online learning, where an algorithm interacts repeatedly with a $k$-of-$n$ instance with unknown probabilities. The goal is to simultaneously learn the probabilities and converge to an optimal $k$-of-$n$ policy. In each round, the online algorithm implements a $k$-of-$n$ policy and only observes the outcomes of the tests which were performed (i.e., semi-bandit feedback). While a recent line of work addresses semi-bandit learning in stochastic optimization, they are restricted to problems satisfying a "monotonicity" property, which does not hold for $k$-of-$n$. Our main result is a polynomial-time learning algorithm for $k$-of-$n$ testing that achieves $\widetilde\Theta(C\sqrt{nT})$ regret, where $T$ is the number of rounds and $C$ is the total cost of all tests.

---


### 537. [Diagnosing Silent Depth Failures on Transparent Objects](https://arxiv.org/abs/2612.22514)

**<font color=#1a73e8>作者：</font>** Yajan Adhikari  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Depth cameras that return nothing on glass are easier to deal with than cameras that return a plausible-but-wrong depth. To what degree commodity depth cameras fall into the latter category on transparent objects, we introduce GlassBench, a scoring system that identifies correct, missing and confidently wrong pixels, and quantifies and contextualizes confidently wrong depth values. In our GlassBench experiment, 4,510 real images from 3 RealSense cameras (datasets ClearGrasp and TransCG) have a non-trivial fraction of glass pixels marked "confidently wrong", and at least 99.8% of these are in the wrong direction: too far, a result the same as when the camera is instead focused on the far surface. This is exactly the behaviour an optician would expect a depth sensor to have on glass - we only provide the frequency of this happening, and a metric that distinguishes the two from "missing depth". For example, in the time-of-flight L515, 68.6% of the depth values returned on glass turn out to be wrong. A depth-completion network cuts the fraction of wrong values on its own test scenes. The baseline results remove around 14.6% of the wrong pixels from ClearGrasp D435 images and 28.6% from the 52-scene TransCG test split: we also provide some motivation here for why depth alone cannot possibly yield significantly higher performance. Using RGB as an input for depth proposal was able to remove more erroneous pixels, though our baseline implementation failed to clear the bar we set for it in the first place; we document this failure in detail with a formal specification of evaluation protocol.

---


### 538. [A Soft Hashing Algorithm for Computational Materials Science](https://arxiv.org/abs/2612.22518)

**<font color=#1a73e8>作者：</font>** Julian Holland, Juan Manuel Lombardi, Chiara Panosetti 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In the increasingly data-rich landscape of computational materials science research, new bottlenecks in material property elucidation have emerged stemming from data processing. Duplicate detection is often an essential data processing step for active learning, global optimization, and general PES exploration algorithms to ensure efficiency and functionality. Such duplication checks typically scale unfavorably with the number of structures, potentially taking longer to perform than data generation. Hashing-based methods, which have decoupled scaling from dataset size, circumvent this but are conventionally too rigid to reliably find duplicates. In this work, we present a multi hashing duplicate detection algorithm that can detect duplicate structures with arbitrarily similar, but distinct, global descriptors nearly instantly on datasets of practically any size. The uniqueness of the structure can be determined by an ensemble of hash functions associated with a set of Gaussian-perturbed global descriptors. We compare our duplicate detection algorithm against conventional distance matrix-based methods using new duplicate-detection benchmarks. Our algorithm is fast and reliable enough to provide meaningful insights into datasets previously inaccessible to regular techniques.

---


### 539. [EgoWrist: Reconstructing World-Space Hand Interaction from Head and Wrist Videos](https://arxiv.org/abs/2612.22525)

**<font color=#1a73e8>作者：</font>** Naru Suzuki, Takehiko Ohkawa, Satoshi Ikehata 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reconstructing hand motion and contact from egocentric video is important for AR/VR and robot learning. Egocentric hand reconstruction has largely focused on head-mounted video, while human demonstrations for robotics are increasingly recorded with head and wrist cameras. Head views alone often miss fingers and contact regions due to occlusion or a limited field of view; wrist views provide complementary observations. We present EgoWrist, a framework for reconstructing world-space hand motion and estimating dense hand-object contact from synchronized head and dual-wrist RGB videos. EgoWristSynth provides motion-capture-based synthetic supervision for training, while EgoWristReal provides bare-hand recordings with multiview-fitted annotations for evaluation. Our Multi-View Hand Transformer (MVHT) adapts a pretrained single-view prior to fuse information from a variable number of head, wrist, or external views for framewise pose estimation. A contact head predicts dense contact from these features. We initialize camera trajectories with a feed-forward 3D transformer and use image observations and wrist-camera attachment constraints to refine world-space hand motion. On EgoWristReal, our full pipeline achieves the lowest hand-motion errors among the evaluated pipelines and the highest contact F1 and AP under the reported protocols. In conventional multiview settings, MVHT outperforms baselines on ARCTIC, HO3D, and OakInk.

---


### 540. [I-HWM: Identifiable Phase Space for Hamiltonian World Models](https://arxiv.org/abs/2612.22529)

**<font color=#1a73e8>作者：</font>** Boyao Yang, Jin Li, Sen Cui 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> World models learn latent coordinates for prediction and control, whereas canonical Hamiltonian dynamics require position and momentum coordinates. Rotations, mixtures, and rescalings can preserve predictions while changing the Hamiltonian operator in the learned coordinates. Chart contraction and unobserved dynamics can also lower geometric losses without improving the physical vector field. We introduce an identifiable Hamiltonian world model (I-HWM) that anchors an exact-dimensional phase chart to observed configuration and velocity. It defines momentum through a positive-definite metric, fits a one-step port-Hamiltonian transition, and calibrates predicted velocity during training. Experiments on linear and nonlinear systems recover the physical vector field after coordinate identification. Across DreamSAC, TD-MPC2, and GIT-STORM, I-HWM improves return or motion prediction while using the native world-model representations. These architectures span latent imagination, model-predictive control, and Transformer-based visual dynamics, showing that the approach transfers across world models. Our code is available at this https URL.

---


### 541. [Deriving Probabilistic Argumentation: Semantics as Equilibria of One Canonical Game](https://arxiv.org/abs/2612.22535)

**<font color=#1a73e8>作者：</font>** Maxime Brouat  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Where probabilistic argumentation posits a distribution over extensions as a primitive, we derive one from a single game, for stable and grounded semantics on irreflexive frameworks. To every abstract argumentation framework $AF$ we associate a canonical game $G_{stab}(AF)$ whose players are the arguments themselves: asserting is worth $+1$ when no attacker is asserted, $-1$ otherwise, withdrawing $0$. The stable extensions are exactly the pure Nash equilibria, and grounded arguments are accepted with probability one at every equilibrium. Measured against the postulates of Hunter and Thimm, independent randomisation satisfies foundedness and a tight multiplicative bound yet violates coherence and optimism; passing to correlated equilibria, the distributions over stable extensions of Thimm, Baroni, Giacomin and Vicig reappear as the ex post correlated equilibria, a face of the correlated-equilibrium polytope, all of them justifiable. Independence breaks coherence; correlation over the stable extensions restores it. Every finite claim is verified in exact rational arithmetic.

---


### 542. [Optimal Authentication Against Budgeted Attacks](https://arxiv.org/abs/2612.22537)

**<font color=#1a73e8>作者：</font>** Marwa Mouallem, Ittai Abraham, Ittay Eyal  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Authentication is the basis for securing access to systems and resources. It prevents attackers from gaining access as legitimate users (impersonation) without denying those users access (lockout). Systems use credentials such as passwords and hardware keys to authenticate users. Because any single credential can be lost or leaked, an authentication mechanism specifies which combinations of credentials grant access. Prior work models credential loss and leakage as independent events with fixed probabilities and chooses mechanisms that minimize the probability of impersonation or lockout. But attackers are strategic: Within a budget, they choose which credential faults to cause, for example by phishing or stealing hardware keys.
We introduce a framework for optimizing resistance to impersonation and lockout given attack costs. A mechanism's security level is the minimum cost of an attack that causes impersonation or lockout. For $n$ credentials with given loss and leak costs, we derive an exact expression for the highest security level any mechanism achieves. We discover a surprising computational separation: computing this cost is NP-hard, yet we construct an optimal mechanism in $O(n)$ time. We provide a pseudo-polynomial exact algorithm and a polynomial-time approximation scheme for this mechanism's security level.
In practice, attack costs are not known exactly, so we also analyze mechanisms constructed based on cost estimates. When each estimate is accurate within a factor of $\rho$, any mechanism optimal for the estimates achieves at least $1/\rho^2$ of the optimal security under the true costs; the bound is tight. Thus, with only estimates and no knowledge of the attacker's budget, designers can construct approximately optimal mechanisms.

---


### 543. [HOIster: Subject-conditioned Transferable Embedding Reasoning for Open-Vocabulary HOI Detection](https://arxiv.org/abs/2612.22541)

**<font color=#1a73e8>作者：</font>** Lea Zancani, Astrid Sabourin, Bertrand Luvison  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Open-vocabulary Human-Object Interaction (OV-HOI) detection localises people and interaction targets while recognising interactions beyond those seen during training. Existing approaches are typically evaluated within one dataset and model complete verb-object couples as atomic classes, limiting compositional and cross-dataset generalisation. To address these limitations, we introduce HOIster, Subject-conditioned Transferable Embedding Reasoning for Open-Vocabulary HOI Detection, a modular person-centric framework that decouples person localisation from interaction reasoning. For each detected person, interaction queries localise targets through class-agnostic masks over DINOv3 features, while verb and object semantics are predicted separately in a CLIP-aligned embedding space and composed only at inference. This factorisation shares semantic knowledge across interactions and supports novel verb-object compositions. HOIster establishes a new state of the art among open-vocabulary methods on SWIG-HOI, particularly on rare and unseen interactions. Transferred from SWIG-HOI without HOI fine-tuning, it also outperforms previous methods when evaluated on HICO-DET under standard evaluation, CrossHOI-Bench, and V-COCO, demonstrating strong cross-dataset generalisation. Code is available at this https URL.

---


### 544. [On the Limitations of Client-Side Backdoor Defenses in Federated Learning](https://arxiv.org/abs/2612.22543)

**<font color=#1a73e8>作者：</font>** Simon Lachnit, Tim Niklas Gruel, Ghassan Karame  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Backdoor attacks in federated learning (FL) have attracted extensive research, yielding an ever-growing landscape of attacks and defenses. The dominant defensive paradigm is server-side aggregation, where the server distinguishes benign from malicious updates via clustering or anomaly detection on submitted updates or model behavior. A less explored but equally powerful class of defenses, client-side defenses, instead has honest clients actively harden the global model they receive and train on.
Supported by theory and extensive experiments, we revisit client-side backdoor defenses in FL to establish a principled understanding of how they differ from server-side defenses in terms of robustness to backdoor attacks. Surprisingly, we find that client-side defenses cannot, and should not, be used standalone: simple model-replacement strategies readily overcome them, since such defenses merely push the global model away from regions containing backdoor optima, which is an effect that model-replacement attacks evade by construction, provided the replacement magnitude is sufficiently high. On the other hand, we find that client-side and server-side defenses are, to some degree, complementary when combined, since server-side defenses can reject the large update deviations required to circumvent client-side defenses. We nonetheless demonstrate, for the first time, that well-chosen backdoor attack strategies exist that strike a favorable trade-off, improving attack accuracy against the composition of client-side and server-side defenses by up to $65.4\%pt.$ compared to state-of-the-art backdoor attacks in FL.

---


### 545. [VSGuard: Catching Malicious IDE Extensions via Causal Provenance and Virtual-Time Detonation](https://arxiv.org/abs/2612.22547)

**<font color=#1a73e8>作者：</font>** Minh-Tien Truong, Ngoc-Trung Ho, Minh-Khanh Vu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Integrated Development Environment (IDE) extension marketplaces, such as the Visual Studio Code (VS Code) Marketplace, have become a critical software supply-chain attack surface. Unlike browser extensions, VS Code extensions execute in an unsandboxed this http URL Extension Host with the developer's full operating-system privileges. Because legitimate tools and malware frequently invoke the same APIs, static analysis alone struggles to separate them without excessive false positives, while short dynamic runs miss dormant logic bombs; moreover, package-name dataset splitting leaks malware families across training and test sets. To address these gaps, this paper aims to enable accurate, low-latency detection of obfuscated and evasive VS Code malware under a leakage-free evaluation methodology. We present VSGuard, a two-stage detector pairing static abstract syntax tree (AST) call-shape analysis with an instrumented this http URL sandbox featuring a 366-day virtual clock and closed-loop, value-level taint tracking. We evaluate VSGuard on two leakage-audited benchmarks (group-disjoint and temporal) across 4,957 extensions: 123 malicious DataDog samples, 1,044 benign marketplace controls, and 3,790 extensions removed by Microsoft (VSMEx). On the held-out DataDog test split, Stage 1 Primary cuts false positives by 88.46% and raises precision 5.7x over Datadog GuardDog Critical (59.46% versus 10.34%, at a 2.84% versus 24.57% false-positive rate), with a 0.13 s versus 0.51 s median scan time. On the group-disjoint test set, VSGuard outperforms Trail of Bits' vsix-audit at matched flag rates (98.44% versus 78.79% precision), while the Union fusion policy raises recall from 12.63% to 29.96% (Matthews correlation coefficient from +0.21 to +0.32) at a 2.58% false-positive rate.

---


### 546. [Beyond Subject Independence: Counterbalanced Evaluation Reveals Stimulus Dependence in EEG Emotion Recognition](https://arxiv.org/abs/2612.22562)

**<font color=#1a73e8>作者：</font>** Hao Chen, Jingcong Li  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Cross-subject electroencephalography (EEG) emotion recognition evaluates transfer to new subjects but often reuses the training stimuli, leaving stimulus dependence unexamined. Direct seen-unseen comparisons conflate training exposure with stimulus difficulty. We introduce counterbalanced stimulus exposure evaluation (CSEE), in which two matched models train on stimulus sets differing by a within-class swap and score identical held-out EEG trials, isolating the exposure advantage (exposed minus unexposed accuracy). On FACED, this advantage persists across diverse supervised encoders spanning spectral differential entropy (DE) features and raw waveforms (+10.45 to +14.64 percentage points, pp) and more than doubles under inter-subject contrastive alignment (+26.62 pp, with unexposed accuracy near chance), illustrating that aligning subjects over shared stimuli can amplify stimulus dependence. Cross-dataset evaluations on SEED-VII and SEED-IV, together with controlled label diagnostics, further show that exposure dependence varies with stimulus structure and inductive bias and is not confined to self-report concordant trials. Generalization to new subjects and new stimuli should therefore be evaluated separately.

---


### 547. [SUSTAIN-ATT&CK: Multimodal Technique Attribution under Restricted Log Access](https://arxiv.org/abs/2612.22565)

**<font color=#1a73e8>作者：</font>** Yang Chen, Rasheed Hussain, Dimitra Simeonidou  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Privacy policies can restrict access to logs needed to identify adversarial techniques in large-scale edge-cloud systems that enable future networks, including 6G. This paper presents SUSTAIN-ATT&CK, a novel framework that integrates multimodal temporal graph modeling with cyber threat intelligence (CTI) for ATT&CK technique attribution. The graph represents a limited amount of logs, metrics, and security alerts to capture relationships across modalities and time series. CTI supplies threat knowledge about techniques and their relationships to guide prediction refinement. The proposed framework is evaluated separately on the CAM-LDS benchmark dataset and on a real-world national-scale experimentation testbed at Smart Internet Lab. The results show that SUSTAIN-ATT&CK achieves combined precision and recall scores of 54.88% on CAM-LDS and 56.94% on testbed experimentation even when approximately 75% of private log records are withheld.

---


### 548. [360°-JEPA: Latent Prediction Is All You Need](https://arxiv.org/abs/2612.22573)

**<font color=#1a73e8>作者：</font>** Yao Zhang, Shijie Lian, Bin Yu 等 13 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Can plain pretrained visual encoders master $360^\circ$ panoramic geometry through latent prediction alone? On a sphere, 3D camera rotation neither occludes surfaces nor depends on scene depth: every viewing direction retains its physical identity while undergoing nonlinear deformation on the 2D equirectangular grid. Exploiting this exact ray correspondence, $360^\circ$-JEPA adapts unmodified visual encoders to unlabeled panoramas via a remarkably simple objective---predicting momentum-teacher representations along aligned physical rays, instantiated as either continuous embeddings or learned prototype distributions. One pass over 85k panoramas takes just 1.5 GPU-hours, leaves deployment inference cost unchanged, and more than doubles polar semantic retention while boosting depth accuracy by over 10 points on DINOv3-L. Disentangling target form from coordinate transport reveals that predicting already visible rays across rotated frames drives most of the gain by directly suppressing projection-induced feature drift. Without task priors or architectural customization, the same recipe improves rotated segmentation across 15 of 16 diverse pretrained backbones---and even upgrades task-distilled panoramic encoders---while scaling monotonically across six DINOv3 capacities from 21M to 6.7B parameters to reach 54.98 upright and 54.49 rotated mIoU, virtually closing the orientation gap. Finally, we introduce 360RepBench, evaluating frozen representations across 14 perception, geometric, and restoration tracks powered by our 30,000-pair PanoEnhance-10K dataset.

---


### 549. [UTRMAR: Bridging Continuous Guidance and Local Control for 5'UTR Design](https://arxiv.org/abs/2612.22580)

**<font color=#1a73e8>作者：</font>** Pinfeng Huang, Xuchen Li, Kaixiong Zhou  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> De novo 5'UTR design aims to optimize properties such as mean ribosome load (MRL) and translation efficiency (TE) while preserving the naturalness of biological sequences. Existing generative approaches, however, face limitations in controllable sequence design. Conventional autoregressive models generate in a fixed left-to-right order, limiting their ability to exploit bidirectional context or support infilling and motif-constrained generation. Discrete diffusion models enable iterative bidirectional refinement, but their categorical sampling process makes gradient-based guidance difficult, whereas continuous diffusion models are easier to guide but do not naturally produce valid discrete tokens. Here, we propose the UTR Masked AutoRegressive model (UTRMAR), which combines masked autoregressive generation with local continuous denoising. UTRMAR progressively fills masked positions using bidirectional context and refines each selected nucleotide through a short continuous trajectory before mapping it back to a categorical distribution. To enable efficient training-free guidance during partial generation, UTRMAR further constructs soft estimates for unresolved positions, allowing frozen sequence-level predictors to directly guide local token selection without repeated sequence completion. Experiments on MRL and TE optimization across Human25-100 and FiveSpecies datasets show that UTRMAR consistently improves functional rewards while preserving sequence naturalness, diversity, novelty, and structural stability, and substantially mitigates the mode collapse observed in guided discrete baselines. Code and pretrained models are available at this https URL.

---


### 550. [RuleReveal: Deployment-Aware Diagnostic Benchmarks for Decision Agents](https://arxiv.org/abs/2612.22586)

**<font color=#1a73e8>作者：</font>** Wichinpong Park Sinchaisri, Nicholas Chen, Jiaming Guan  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Identical losses on individual tests can conceal differences in how agents make decisions. Two schedulers can meet every deadline by doing jobs in different orders, yet only one may still do so when deadlines tighten. We study how to select a small, fixed benchmark that reveals such differences. RuleReveal weights pairs of reference agents by how often their actions differ on the intended workload. A suite is $\epsilon$-diagnostic precisely when it distinguishes every pair whose disagreement rate exceeds $\epsilon$. Greedy selection covers at least $1-1/e$ of the pair weight an optimal suite of the same size could distinguish. In subset selection and scheduling, eight of 500 test menus separated pairs accounting for over 99.9% of the sampled disagreement weight among 122 reference agents per domain. For held-out linear and threshold variants, choices on those menus predicted average loss relative to the best feasible action with baseline mean absolute error below 0.003 in both domains. For these agents, weighting modestly reduced prediction error under shift relative to unweighted coverage, with no clear gain at baseline. Including outside-family agents favored unweighted coverage under the primary tie rule. For familiar agents at baseline, per-menu regrets predicted about as well as actions on the same tests. Observing choices reveals which tests distinguish agents even when their losses agree.

---


> [!TIP]
> 当前位于：**501-550**（第 11/12 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | **501-550** | [551-595](./part-12.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
