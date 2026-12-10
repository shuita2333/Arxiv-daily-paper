# 📦 其他研究 | 2026年12月11日

> 本类共 **287** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**1-50**（第 1/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：**1-50** | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-287](./part-06.md)

---

### 1. [Supervised Machine Learning for Predicting Intimate Partner Violence from Population-Based Survey Data](https://arxiv.org/abs/2612.13757)

**<font color=#1a73e8>作者：</font>** Abiodun M. Ikotun, Faustin Habyarimana, Absalom E. Ezugwu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Intimate partner violence (IPV) is one of the most pervasive forms of gender-based violence, posing significant threats to women's health, safety, and well-being across societies, including Ghana. This study develops a robust and interpretable machine learning pipeline for predicting IPV using demographic, socioeconomic, and behavioural data. Data preprocessing involved Multiple Imputation by Chained Equations (MICE) to handle missing values and the Synthetic Minority Over-sampling Technique (SMOTE) to address class imbalance. Eight classification algorithms, namely Decision Tree, Random Forest, K-Nearest Neighbours (KNN), Logistic Regression, Artificial Neural Network (ANN), XGBoost, CatBoost, and LightGBM, were trained and optimized using GridSearchCV. Model performance was evaluated using standard metrics, receiver operating characteristic (ROC) curves, and confusion matrices. SHAP and LIME were employed to enhance model interpretability and identify influential IPV predictors. The results showed that ensemble models, particularly XGBoost, LightGBM, Random Forest, and CatBoost, achieved the strongest predictive performance, with accuracy reaching 73%. Previous IPV experiences, partners' drinking habits, and women's decision-making autonomy emerged as key predictors. These findings demonstrate the potential of combining machine learning and explainable AI to generate actionable insights for targeted interventions and evidence-based policymaking aimed at preventing IPV and improving women's well-being.

---


### 2. [PIKA: A Physics-Informed Koopman Autoencoder for Glacier Mass Balance Forecasting](https://arxiv.org/abs/2612.13758)

**<font color=#1a73e8>作者：</font>** Hardik Iyer, Hetansh Waghela, Akshat Bhalani 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Anthropogenic warming is driving sustained glacier mass loss worldwide, threatening seasonal meltwater supplies and contributing to sea-level rise. Yet multi-year glacier mass-balance forecasting remains difficult because in situ observations are sparse and geographically biased. We present PIKA, a compact Physics-Informed Koopman Autoencoder that predicts five years of annual glacier mass balance from historical observations, climate variables, and glacier attributes, without satellite imagery. Across a global benchmark of 121 glaciers, PIKA achieves performance comparable to a standard LSTM while using roughly one-ninth as many parameters. It also provides conformally calibrated prediction intervals and exposes a bounded latent memory with an interpretable timescale of about 3.5 years. Seed-paired ablations do not resolve an IID accuracy advantage for any individual component. Instead, we suggest that the model's compact, structured design provides stability and interpretability without requiring a large recurrent network, while sparse in situ observations remain the main limitation on multi-year forecasting. These findings show that lightweight models trained on standard observational and climate data can provide transparent forecasts with calibrated uncertainty, offering a practical foundation for long-term water and energy planning as observational records expand.

---


### 3. [Next-Generation ETA Prediction: Uncertainty-Aware Probabilistic Multi-Task Modeling for On-Demand Delivery](https://arxiv.org/abs/2612.13759)

**<font color=#1a73e8>作者：</font>** Chi Zhang, Pierre Counathe, Jaydeep Thik 等 15 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Accurate estimated time of arrival (ETA) prediction is central to on-demand delivery platforms, yet it must operate under rapid distribution shifts, heterogeneous geographies, merchant partners, and consumers, as well as long-tailed operational edge cases. At marketplace scale, ETAs represent a promise, where even small errors can compound into substantial impacts on consumer experience and operational efficiency.
We present DoorDash's next-generation ETA system, built on four contributions. First, a Feature-wise Linear Modulation (FiLM) based Base Model supporting point and probabilistic output heads. Second, a multi-task architecture that jointly produces consistent ETAs across surfaces and geographies. Third, we cast consumer-facing ETA window generation as a constrained optimization problem and decompose it into a two-layer architecture that separates accuracy-focused modeling from business-aware policy. Fourth, we pair probabilistic Base Models with an uncertainty-aware Decision Layer policy.
The system is deployed in production at DoorDash's global marketplace scale and validated through large-scale online A/B experiments. Against our historical tree-based baseline, the deployed Base Model iterations reduce prediction mean absolute error by 34.6%, improve on-time accuracy by 19.9%, and improve ETA consistency by 37.6%, accompanied by material annual improvements in Gross Order Value. Layering the uncertainty-aware Decision Layer policy on top raises the error reduction to 35.0% and the on-time-accuracy gain to 20.9% in shadow deployment; online A/B validation of that policy is the next step in its rollout.

---


### 4. [SHAPE: Shift-Aware Preference Alignment for Probabilistic Time Series Forecasting](https://arxiv.org/abs/2612.13760)

**<font color=#1a73e8>作者：</font>** Xiaoyang Li, Wei Zhang, Guodong Long 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Probabilistic time series forecasting (PTSF) is critical for risk-sensitive applications, as it aims to provide accurate predictions with reliable uncertainty estimates. However, real-world PTSF often faces distribution shift, where future temporal dynamics deviate from historical observations, making it difficult for predictive distributions to remain both accurate and calibrated. Recent conditional diffusion models address distribution shift by adapting conditioning mechanisms, denoising priors, or terminal distributions. Yet their standard supervised denoising objectives primarily specify what the model should fit and provide limited guidance on which shifted predictive modes to discourage. To address this issue, we rethink distribution shift in PTSF from a preference alignment perspective and propose SHAPE, a novel SHift-Aware PrEference alignment framework. By learning preference signals between ground-truth future time series and distribution-shifted alternatives, the framework optimizes a reference-anchored preference objective derived from direct preference optimization. It further decomposes the preference signal into patch-wise objectives to provide fine-grained guidance for mitigating temporally localized shifts. SHAPE requires only a pretrained conditional diffusion forecaster and introduces no additional candidate generation or pair construction at test time. Our extensive experiments on nine real-world multivariate forecasting benchmarks show that SHAPE achieves the best CRPS (continuous ranked probability score) on seven datasets, with particularly consistent gains under high-shift regimes.

---


### 5. [Darwinian Training: History-Dependent Soft Reweighting for Learning with Noisy Labels](https://arxiv.org/abs/2612.13761)

**<font color=#1a73e8>作者：</font>** Mahmoud Keshavarzi  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Deep neural networks can memorise corrupted training labels, compromising generalisation. Existing methods address label noise through sample selection, robust objectives, multi-network training, or meta-learning with clean validation data. We introduce Darwinian Training, a single-network method that estimates each sample's fitness from its training history and continuously adapts that sample's contribution to the loss. All samples remain in training with strictly positive weights, and the method requires neither clean validation data nor an additional network. We compare Darwinian Training with six baselines including standard training, an approximately mean-matched random-weight control, Co-teaching, Generalized Cross Entropy (GCE), Meta-Weight-Net (MW-Net), and tilted empirical risk minimisation (TERM). We evaluate these methods on CIFAR-10, CIFAR-100, and Fashion-MNIST under 20-60% symmetric label noise, using a common backbone, five random seeds per setting, and paired statistical tests. Darwinian Training achieves the best mean rank among the six single-network methods and the highest final-epoch accuracy among all seven methods at every tested noise level on CIFAR-100. Averaged across the nine dataset-noise settings, its accuracy is 0.31 percentage points below that of the two-network Co-teaching method. Across 45 paired comparisons with single-network baselines, Darwinian Training is significantly better in 35 and significantly worse in one after false-discovery-rate correction. The resulting adaptive weights distinguish clean from corrupted examples, with the mean weight for clean examples being 1.5-10 times that for corrupted examples, whereas the corresponding ratio remains close to one for the random control. Component ablations suggest that historical cross-entropy loss is the strongest contributor to weight separation under the evaluated conditions.

---


### 6. [Continuous Quantification of Intervertebral Disc Degeneration on T2-Weighted MRI Using Interpretable Additive Models](https://arxiv.org/abs/2612.13762)

**<font color=#1a73e8>作者：</font>** Shichen Shangguan, Junyi Hu, Fuan Zhi 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Pfirrmann grades summarize lumbar disc degeneration in five categories. We evaluated the interpretability of a continuous score derived from sagittal T2-weighted magnetic resonance imaging and its stability under image perturbation and across data sources. This retrospective study included 774 patients and 2,322 discs from a hospital cohort and two public datasets. An additive ordinal model combined clinical measurements, radiomic features, deep features and tensor descriptors from a single sequence. Feature contributions sum to a latent score that maps to an expected Pfirrmann grade. Across five repeated patient-grouped five-fold evaluations, mean quadratic-weighted kappa was 0.870 and mean absolute grade error was 0.240. In the original analysis, the original images and eight controlled perturbations yielded intraclass correlation coefficients of 0.949 for the continuous score and 0.902 for its decoded grade; mean absolute score drift was 0.232 grade units. Leaving one source out reduced pooled accuracy to 0.519. Refitting decision cutpoints using 20 labelled target patients increased accuracy on two sources but decreased it on the hospital cohort. In retrospective selective prediction, accuracy among retained discs was 0.839 at approximately 80\% coverage. The model linked grading to explicit feature contributions and produced a continuous score with greater perturbation stability than its decoded grade.

---


### 7. [SkewGuard: Lineage-Guided Localization of Silent Feature Inconsistencies in Forecasting Pipelines](https://arxiv.org/abs/2612.13786)

**<font color=#1a73e8>作者：</font>** Lu Yi, Kainan Zhou, Chuhong Xu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> An incorrect feature transformation can leave a forecasting service running while its error propagates through correct operators. SkewGuard ranks operators by the overlap between their declared dependencies and discrepant final feature columns. It then checks candidates against a trusted reference on their actual serving inputs. Unlogged values require replay of deployed code on its original snapshot and state; a check remains unverified when that evidence is unavailable. On one electricity-demand series, we test 150 controlled scenarios and assess forecasting effects with two fixed predictors; validation and testing share the graph and mutations. Four allowed checks verify all 120 single-fault roots, compared with 100 for both residual-ranked verification and lineage-topological scanning. At budget ten, mean total executions are 13.33 for SkewGuard, 15.29 for residual-ranked verification, and 11.00 for first-divergence verification with full logging. No two-fault case is completely localized within four checks. The ordering reduces work for the tested single faults under sparse logging, but offers no low-budget advantage for complete diagnosis of the tested fault pairs.

---


### 8. [PKET: A Transformer with Photonic Kernel Self-Attention for Rotating Machinery Fault Diagnosis](https://arxiv.org/abs/2612.13788)

**<font color=#1a73e8>作者：</font>** Ren-Xin Zhao  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Rotating-machinery fault diagnosis is challenged by interference and noise that mask weak fault signatures, speed-dependent changes that increase intra-class variability, and differing operating conditions between training and test data that can induce distribution shifts. To address this problem, a Photonic Kernel Self-Attention Mechanism (PKSAM) is proposed and incorporated into a Transformer encoder to construct a Photonic Kernel Enhanced Transformer (PKET). PKSAM uses a shared query/key projection and a trainable photonic feature map. The photonic kernel self-attention score is the photonic query-key inner product, with the return-event probability defining each scalar kernel value; the pairwise values form a kernel Gram matrix that is positive semidefinite under exact kernel probabilities. PKSAM row-normalizes the kernel Gram matrix to produce nonnegative attention weights and applies them to value vectors for aggregation. Five experiments on CWRU, JNU, MFPT, SEU, and UConn comprise a parameter-matched comparison, a held-out operating-condition evaluation, a noise-robustness evaluation under additive signal noise and photonic phase perturbation, different proportions of labeled training groups, and component ablations. In the parameter-matched comparison, PKET achieves the highest average macro-F1 of $0.9284\pm0.0689$, whereas the quantum self-attention baseline obtains a higher average macro-F1 in the held-out operating-condition evaluation, $0.6433\pm0.2728$ versus $0.6191\pm0.3198$ for PKET. PKET also achieves the highest macro-F1 at signal-to-noise ratios of 20 dB and 10 dB and across proportions of labeled training groups from 10\% to 100\%. These results demonstrate that PKSAM provides a new research and practical approach for fault diagnosis of rotating machinery.

---


### 9. [2D Gaussian Splatting for Semantic Segmentation via Discrete-to-Continuous Representation toward Boundary-Preserving Feature Upsampling](https://arxiv.org/abs/2612.13794)

**<font color=#1a73e8>作者：</font>** Gaocheng Zhang, Qi Li, Longxi Zheng 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> High-quality semantic segmentation requires not only rich semantic understanding but also precise delineation of object boundaries. While prevailing methods rely on discrete feature representations that often lead to boundary misalignment, jagged contours, and blurry edges along complex contours,we present GSSeg, a novel semantic segmentation paradigm based on Gaussian Splatting that has been successfully applied to 3D scene reconstruction. Specifically, GSSeg reformulates the discrete feature space as continuous Gaussian fields, thereby rendering spatial continuity modeling to produce high-quality segmentation results. However, directly adapting 2DGS to existing pipelines suffers from the structural granularity loss in low-resolution features and the inherent low-pass limitations of Gaussian rendering. To address the insufficient structural granularity available for discrete-to-continuous transformation, we propose the cross-layer neighborhood interaction scheme utilizing alternating global scanning, which establishes cross-scale contextual cues to enhance adaptive Gaussian kernel generation. Additionally, addressing the inherent low-pass limitations of Gaussian rendering, we introduce spatial uncertainty-aware resampling driven by resolution bias estimation, which selectively compensates for high-frequency details attenuated during Gaussian this http URL, we introduce an effective Gaussian kernel initialization strategy that approximates Gaussian radial basis function interpolation, ensuring model training stability. Comprehensive experiments on standard benchmarks, especially high-resolution matting-level dataset MaSS13K, demonstrate that GSSeg achieves state-of-the-art performance. The source code will be released at this https URL.

---


### 10. [A Controlled Benchmark of NeuralSound and Moises for Two-Stem Music Source Separation](https://arxiv.org/abs/2612.13797)

**<font color=#1a73e8>作者：</font>** Anik Ekka, Tashin Ahamed  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Commercial music source-separation services are widely used for vocal isolation and instrumental extraction, yet standardized evaluations of their performance remain limited. This study presents a developer-conducted comparison of NeuralSound and Moises using all 50 recordings from the MUSDB18-HQ test set in a two-stem vocals/accompaniment setting. Both services processed identical, unmodified mixtures, and their outputs were evaluated using SI-SDR, SI-SIR, SI-SAR, BSS Eval v4, global SDR, spectral distances, and CLAP-based Fréchet Audio Distance (FAD). Statistical comparisons employed paired Wilcoxon signed-rank tests with Holm correction and bootstrap confidence intervals. NeuralSound achieved higher scores on most objective metrics, with median paired SI-SDR improvements of 0.51 dB for vocals (95% CI: [0.31, 0.67]; 39/50 tracks) and 0.96 dB for accompaniment (95% CI: [0.70, 1.31]; 43/50 tracks). BSS Eval SDR and CLAP-FAD also favoured NeuralSound on both stems. However, A-weighted mel-spectral distance and residual levels during vocal-free passages showed no significant differences, while Moises performed better on individual tracks by up to 6.4 dB in vocal SI-SDR. Overall, NeuralSound demonstrated a modest but consistent objective advantage under the tested conditions, although perceptual superiority remains unverified. Disclosure: this comparison was conducted by NeuralSound, which has a commercial interest in the results; independent verification is encouraged.

---


### 11. [Human Understanding at Machine Speed: A Decision Model of Research Comprehension, with Conditional Bounds and Simulations](https://arxiv.org/abs/2612.13798)

**<font color=#1a73e8>作者：</font>** George Koomullil  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Research now arrives in greater volume and larger pieces, some produced and checked by machines, and understanding has not been shown to keep pace. We ask what limits a researcher's understanding of a research article, and study one part by computation: how much a short assessment of a reader can save when the system's model of that reader is wrong. We pose comprehension as a decision problem under uncertainty about what a reader knows, with the outcome fixed first: the active time needed to reach a stated quality, unaided, at a delay, on changed problems. Thirteen elementary propositions give conditional bounds. On eight published proof graphs with simulated readers, a system asks ten questions, then teaches or skips each unit. When its model of readers fits, it has about 70 percent of the saving of a tutor who knows the reader's state, 15 points of it from the prior alone. With readers of another kind, whom the model does not fit, it has about 15 percent. Choosing questions by expected saving and by reduction of uncertainty gives similar mean plan times. On small graphs solved exactly, with readers held fixed, a wrong model costs more than looking one step ahead. A scalar reader model trails the graph model at ten questions in every case and catches up with more questions when the graph or state model is wrong. A mixture is the most even in the cases tested. In a time model with assumed constants, five levers give a 2.23-fold paper throughput and a 1.46-fold index of new units retained if returns cost 0.04 of a reading. At the 0.13 we propose the figures are 1.81 and 1.18, and returns then lower throughput while raising the units held. None is an observed human learning gain. We propose a method that keeps unaided, assisted and independent evidence apart, and a protocol to test it with delayed, unaided tasks. The method is not implemented, and we report no experiment with readers.

---


### 12. [Into a Darker Forest: Unveiling and Quantifying Sandwich Attacks on Solana](https://arxiv.org/abs/2612.13805)

**<font color=#1a73e8>作者：</font>** Xuanming Liu, Yujing Chen, Zhiyuan Wan 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Among various Maximal Extractable Value (MEV) activities, sandwich attacks are widely regarded as particularly harmful, as attackers profit directly at the expense of their victims. Solana, a high-throughput and low-fee blockchain, presents a fundamentally different environment for sandwich attackers and their victims compared with Ethereum and other blockchains: it has no public transaction mempool, grants validators full control over transaction ordering, and follows a deterministic block leader schedule. However, the literature on sandwich attacks on Solana remains scarce, leaving this darker forest largely underexplored.
This work presents the first systematic study of sandwich attacks on Solana. Given the complexity of the Solana ecosystem, we first develop a methodology that captures multiple sandwich variants and distinguishes intentional sandwich attackers from high-frequency traders and other coincidental traders. Applying these techniques to 23.6 billion transactions from a recent three-month snapshot, we construct a high-confidence dataset of sandwich attacks on Solana. Our quantitative analysis reveals an active and evolving ecosystem that generated USD 2.8M in profits during the observation window. Finally, we propose, for the first time, two mechanisms through which attackers leverage validator privileges to gain an advantage in executing sandwich attacks, accounting for a substantial share of the total profits. These findings shed light on the actors lurking in Solana's darker forest.

---


### 13. [Adversarial Anti-Forensics Against ML-Enabled NSFW Detection in Digital Forensic Triage: Poisoning and Evasion Attacks on IPED](https://arxiv.org/abs/2612.13806)

**<font color=#1a73e8>作者：</font>** Matthew Ghaly, John Hastings  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Automated digital forensic triage helps examiners prioritize files for review when investigations involve large volumes of data. When an image classifier fails to flag a potentially relevant image, that image may be omitted from the prioritized review queue. This study evaluated training-time label poisoning and inference-time evasion against the ResNet-50 classifier used in IPED, a digital forensic triage platform developed by the Brazilian Federal Police. The classifier is derived from Yahoo's open_nsfw model. At the highest poisoning rate tested, recall for images labeled not safe for work (NSFW) fell from 99.9% to 81.7%. In the evasion experiment, the fast gradient sign method pushed 98.5% of initially flagged NSFW images below the review threshold while preserving high structural similarity to the originals. Projected gradient descent pushed all images in a 500-image subset below the threshold under every tested condition. These findings show how both attacks can keep potentially relevant images out of the prioritized review queue and underscore the need to evaluate classifier robustness before deployment.

---


### 14. [SDGYM Benchmarking generative relational models for synthetic data generation](https://arxiv.org/abs/2612.13814)

**<font color=#1a73e8>作者：</font>** Sarah Alnegheimish, Frances Hartwell, Felipe Hofmann 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> SDGym benchmarks generative relational models (GRMs) across datasets on two measures: synthetic data quality and runtime. It asks a practical question: How much better is the synthetic data when we spend more on compute? To win on a dataset, a technique must produce higher-quality synthetic data than GaussianCopula, a baseline with roots in the 1960s. It must also run faster or produce higher-quality data than each competing technique. These criteria help enterprises shortlist techniques worth evaluating. To our surprise, a GRM method based on GaussianCopula itself remains competitive on quality and runtime across many datasets.

---


### 15. [From Appearance to Motion: A Confound-Aware, Pose-Based Framework for Front-Foot No-Ball Detection in Grassroots Cricket](https://arxiv.org/abs/2612.13816)

**<font color=#1a73e8>作者：</font>** Muhammad Danial Ahmad Qureshi, Yasir Mahmood, Syed Farooq Ali 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Front-foot no-ball adjudication is routine in professional cricket, where multi-camera rigs and high frame rates make the call straightforward. Grassroots cricket has none of that, and the deliveries are recorded on a single phone from the side, at low resolution, against cluttered backgrounds. We study this setting across three stages that move from what a picture looks like toward what actually happens on the pitch. First, we build an explainable deep ensemble over region-of-interest crops, combining four convolutional backbones through a stacking meta-learner, and reach an area under the curve of 0.864 on a large augmented test. SHAP and LIME suggest the models lean on scene context as much as on the foot. We then test that suspicion directly. On a balanced set of 83 labelled still images, a pose-geometry classifier that uses only stride and foot placement reaches an area under the curve of 0.777, but a classifier built from nothing but colour histograms reaches 0.756 on the same images. The still frames are therefore separable by background alone, so single-frame accuracy on this data cannot be read as evidence that a model has learned the rule. This motivates a video pipeline that tracks the bowler at 60 frames per second, finds every delivery from the foot-separation signal, locates the front foot at the plant, and judges it against the popping crease. On six continuous clips the detector recovers all 38 deliveries with no false alarms, and the geometric decision separates clear no-balls from legal deliveries with per-clip area under the curve up to 1.00, routing marginal deliveries to human review. The work reframes a familiar classification task as a detection and geometry problem, and it is explicit about where single-frame appearance ends and motion has to begin.

---


### 16. [Cloning Atari Worlds: Learning Games in the Weights](https://arxiv.org/abs/2612.13841)

**<font color=#1a73e8>作者：</font>** Zaishuo Xia, Shawheen Naderi, Weyl Lu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Can a world model clone Atari games inside its weights faithfully enough to replace the original simulator? Such a clone would turn interaction data into a reusable environment for sustained play and policy learning. We introduce Cloning Atari Worlds (Claws), which learns neural game simulators from interaction data. Evaluation with agents unseen during world-model training covers 17,290 complete episodes across 26 Atari games, with episodes lasting up to 20,000 frames. Claws achieves 99.999% exact next-state prediction accuracy across 119 million frames, with 93.4% of complete episodes reproduced without a single incorrect state from the first frame to the last. Agents trained entirely within Claws transfer directly to the original games, matching the performance of agents trained in those games. The key is to commit predicted states to discrete values at every step. Correctly recovered states carry no residual approximation error into subsequent transitions, allowing models trained on single-step transitions to sustain exact rollouts for thousands of steps. These results demonstrate the feasibility of world cloning through learning and highlight its promise for building world models that can serve as simulators themselves.

---


### 17. [CHOP: Convex Hierarchies for Optimal Partitioning](https://arxiv.org/abs/2612.13862)

**<font color=#1a73e8>作者：</font>** Mehdi Safaee, Andrea Tagliasacchi, Leonid Sigal  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Convex decomposition approximates a shape by a set of convex parts. Every part costs simulation computation, so simulators require an optimized part budget. Existing methods either stop at a concavity threshold or split greedily to meet a part budget, but neither strategy jointly optimizes how parts are allocated across the shape. To address these shortcomings, we introduce CHOP. First, a visibility feature field guides a top-down break-up of the shape into a tractable number of convex atoms. Merging these few atoms bottom-up by the convexity of their union is affordable and yields a hierarchy of candidate parts at every resolution. Finally, a dynamic programming routine selects from this hierarchy the requested number of parts, placing parts where the shape needs them most. On the V-HACD and PartObjaverse-Tiny benchmarks, CHOP has a lower worst-part concavity than all compared methods at each part count, by 23-46% against the best prior learned method, with comparable or lower reconstruction error and without relying on annotated datasets. We train CHOPNet, the first network to decompose meshes directly into convex parts, on CHOP decompositions of over 86,000 shapes. It runs in a fraction of a second per shape, with performance approaching that of state-of-the-art methods.

---


### 18. [FourRestore: Exploring Lightweight Architectures for Composite Image Restoration](https://arxiv.org/abs/2612.13873)

**<font color=#1a73e8>作者：</font>** Aneesh Vyas, Judith Nkechinyere Njoku, Gregory Saul 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Composite image restoration must balance restoration quality and model complexity when recovering images affected by multiple degradations. We investigate lightweight architectural choices for scene-conditioned restoration through FourRestore, a resolution-aware encoder-decoder combining local channel processing, window attention, and shared frequency-domain processing. At its deepest stage, a gated frequency module separates low- and high-frequency features and uses scene-conditioned prototype routing to generate amplitude and phase corrections. We study two guidance configurations: FourRestore-S uses a frozen text encoder, while FourRestore-M fuses text and degraded-image representations. On CDD-11, FourRestore-S achieves 27.57 dB PSNR with 2.242M trainable parameters, while FourRestore-M reaches 27.64 dB with 2.574M parameters. They use 62.5% and 57.0% fewer trainable parameters than the reproduced OneRestore baseline, respectively. FourRestore-M also improves upon FourRestore-Swin by 0.77 dB while using approximately 45% fewer trainable parameters. These results characterize the trade-offs among spatial processing, frequency modelling, guidance modality, and model size. Code: this https URL.

---


### 19. [DeFormer: Deformation Transformers with Contact-Aware Local Corrections for Full-Vehicle Crash Simulation](https://arxiv.org/abs/2612.13879)

**<font color=#1a73e8>作者：</font>** Mohammad Amin Nabian, Albert Matveev, Mohammadmehdi Ataei 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Crashworthiness analysis relies on repeated finite-element impact simulations to evaluate how vehicle designs protect occupants, making fast AI surrogates valuable for design exploration. We study time-conditional prediction, which maps an undeformed mesh, its nodal features, and a query time directly to a deformed shape. Although GeoTransolver achieves state-of-the-art accuracy on industrial crash benchmarks, its time-conditional predictions exhibit local surface noise, temporally inconsistent motion, and shells passing through one another. DeFormer addresses these gaps with a predictor that wraps GeoTransolver's unchanged global stage in neighborhood attention, followed by an optional corrector operating on contacts detected on the predicted shape. Under a shared evaluation protocol on the fixed-mesh thickness dataset PX Yaris, the predictor lowers test position error relative to GeoTransolver by 20%. The predictor accounts for most of the accuracy gain, whereas a matched-corrector control shows that contact edges chiefly suppress spurious shell crossings.

---


### 20. [Who Killed the Refinement Model? Revisiting the Transformer-based Architecture for Sequence Labeling](https://arxiv.org/abs/2612.13892)

**<font color=#1a73e8>作者：</font>** Ayoub Hammal, Pierre Zweigenbaum, Caio Corro  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> We revisit iterative refinement for sequence labeling, where a model progressively revises its predictions. Our architecture conditions self-attention on embedded intermediate predictions (drift states), without directly adding them to the residual bypass. Such architectures suffer from a training-test mismatch where intermediate self-attention layers tend to overfit during training, leading to to a severe covariate shift at inference time. We identify this as a vertical exposure bias and address it by relaxing the intermediate supervision and skewing the training-time intermediate predictions toward plausible errors. Across joint segmentation and part-of-speech (POS) tagging, POS tagging and named-entity recognition in multiple languages, our refinement model consistently outperforms strong single-pass baselines even on early layers. We also provide a proof of concept of its pre-training and transfer learning capabilities through supervised POS-to-NER transfer.

---


### 21. [PartKey: Unlocking Part-Level 3D Generation in Structured-Latent Models via Attention Probing](https://arxiv.org/abs/2612.13905)

**<font color=#1a73e8>作者：</font>** Hubert Kompanowski, Binh-Son Hua, Raghudeep Gadde 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Structured-latent 3D generators synthesize detailed objects from a single image, yet produce a single monolithic mesh without part structure. Existing part-level methods rely on 3D part annotations, which are scarce, costly to scale, and lock models into fixed conventions for segmentation and connectivity. Rather than training on 3D part datasets, we ask: do pretrained object-level generators already understand parts? We find that they do: without part supervision, cross-attention naturally separates both visible and occluded regions of each part, routing visible cells to their image region and occluded cells to their part's contour. Building on this insight, we introduce PartKey, unlocking annotation-free 3D part generation from a frozen backbone in two stages: lightweight part probes (0.004% of backbone parameters, trained solely on procedural primitives) distill internal features into full-resolution 3D segments, and in-place part completion reuses the frozen generator to reconstruct missing interiors within the surrounding object's spatial context. Keeping the backbone unmodified allows 2D masks and image editing to control part granularity, setting a new state-of-the-art on part-level 3D benchmarks while preserving open-world generalization.

---


### 22. [AMISecOnto: An Ontology-Driven Framework for NIS2-Aligned Cybersecurity Analysis in Academic Management Information Systems](https://arxiv.org/abs/2612.13916)

**<font color=#1a73e8>作者：</font>** Bruno Lourenço, Cátia Vaz, Alexandre P. Francisco 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Academic management information systems (AMIS) hold critical institutional data and, since some European Member States have extended the NIS2 Directive to education, these systems are now subject to its cybersecurity risk-management and incident-reporting obligations. However, the evidence needed for compliance, such as logs, software inventories, and vulnerability records, is heterogeneous, source-specific, and semantically disconnected. This paper presents AMISecOnto, an ontology that provides the semantic schema of a cybersecurity knowledge graph for AMIS. Its core categories are aligned with DOLCE and PROV-O, while asset modelling reuses ITSMO and risk modelling reuses the ROSE risk-treatment pattern. Five modules, namely asset, log and event, vulnerability, risk analysis, and software supply chain, connect runtime evidence to vulnerability intelligence and to the risk-management obligations of NIS2 Article 21. This supports the perception and comprehension levels of Endsley's situation awareness model and provides the semantic basis for projection. The ontology defines 168 classes, 150 object properties, and 104 data properties. It was evaluated on a synthetic FénixEdu log corpus, combined with NVD vulnerability records, and validated against twelve SPARQL competency questions.

---


### 23. [3D INRs that Fit: Implicit Neural Representations for MRI Reconstruction on Various Datasets and Hardware](https://arxiv.org/abs/2612.13957)

**<font color=#1a73e8>作者：</font>** Daniel Marius Haselbeck, Natascha Niessen, Veronika Spieker 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Implicit neural representations (INRs) fitted to a single scan can recover high-quality images from strongly undersampled MRI data. However, as 3D data tensors are large, volumes are often reconstructed slice by slice, which ignores the correlation between neighboring slices and causes inconsistencies across them. We present a 3D INR reconstruction that exploits this correlation to improve image quality without further measurements, while staying efficient in memory and computation. On multi-contrast data, we compare slice-wise, block-wise, and fully 3D INRs, the latter trained with gradient accumulation, in terms of reconstruction quality and computation time. At similar reconstruction times, 3D INRs reach higher image quality and through-plane consistency and overtrain more slowly, and the fully 3D network needs the fewest parameters. Hyperparameters tuned on multi-contrast data also transfer well to standard T1-weighted data, where INRs reach similar quality as state-of-the-art methods. A demo of our code is available at this https URL.

---


### 24. [DTLPAC: Arithmetic Circuit for Scalable Decision-Theoretic Logic Programming](https://arxiv.org/abs/2612.13959)

**<font color=#1a73e8>作者：</font>** Zequan Huang, Damiano Azzolini, Fabrizio Riguzzi 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Decision-theoretic logic programs (DTLPs) provide a declarative framework for knowledge representation and decision-making under uncertainty. They combine the first-order, relational representation of logic programs with the probability, decision, and utility semantics of decision networks. To solve DTLPs, the leading technique is based on knowledge compilation. However, existing solutions scale poorly, as they either compile the full decision theory or enumerate decision strategies exhaustively. To address this, we present DTLPAC, an approximate solver for one-shot DTLPs that reformulates and compiles the expected utility objective into an arithmetic circuit amenable to efficient gradient-based optimization. Furthermore, we develop a $k$-best variant of DTLPAC based on partial compilation to handle large, probability-heavy DTLPs beyond the reach of exact compilation. The experimental evaluation across two benchmark DTLP families shows that DTLPAC outperforms the state of the art, often by several orders of magnitude in runtime and circuit size. Moreover, we find that DTLPAC computes an optimal strategy for all 102 benchmark DTLPs solved by at least an exact solver within 24 hours, nearly four times as many as the state-of-the-art approximate solver.

---


### 25. [When does federated intrusion detection help? Personalisation and robust aggregation under cross-testbed heterogeneity](https://arxiv.org/abs/2612.13972)

**<font color=#1a73e8>作者：</font>** Hassan N. Noura, Ola Salman  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Internet-of-Things (IoT) operators rarely share network traffic, so an intrusion detector must either transfer from other sites or be learned jointly without pooling records. This paper treats three public IoT testbeds, CICIoT2023 (consumer), CICIoMT2024 (medical) and CIC IIoT 2025 (industrial), rebuilt at packet level in IoT-PRISM, as federated clients of a multilayer perceptron, scored on the test side of a time-block split over three draws. A model trained on one testbed fails on the others (category macro F1 0.28--0.64), and each client's own model is strong on its own traffic. With six clients and eighteen aggregations, personalised federation (FedPer) and FedAvg with one epoch of local fine-tuning match the clients' own models on average (0.930 and 0.928 against 0.929), but not per testbed: the medical client loses 2--4 points and the industrial client gains 1.4--1.8. Without any attacker, Krum and Multi-Krum exclude the honest industrial client (0.43 and 0.49 on it); with two clients per testbed Multi-Krum keeps every testbed and resists a sign-flipping client, which points to under-representation as the cause. Sign flipping breaks FedAvg (0.909 to 0.538 on the honest clients), while norm clipping keeps the honest clients near their attack-free level in the unbalanced federation. A medical site with 5% of its records and a site that joins after training gain little: the first reaches its own model's level only with personalisation or fine-tuning, and the second gets no reliable head start. A per-client threshold cuts FedAvg's false alarms on the industrial client from 7.9% to 1.4%, with 0.22% of attacks missed.

---


### 26. [OmniHMR: Non-parametric Human Mesh Recovery across Ages and Anatomies](https://arxiv.org/abs/2612.13981)

**<font color=#1a73e8>作者：</font>** Agelos Kratimenos, Georgios Chatzichristodoulou, Yufu Wang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Human mesh recovery has matured, but the range of bodies it can represent has not grown with it: infants and toddlers come out at adult size, and people with limb loss are given limbs they do not have. These failures reflect the limitations of regressing a body model's parameters, which restricts predictions to a predefined family of body shapes typically learned from regular adult scans. We introduce OmniHMR, a single-image human mesh recovery network that predicts mesh vertices directly rather than body model parameters. A shared vertex representation allows annotations from infant, child and adult body models to supervise the same network without restricting its predictions to a single model's shape space. Missing limbs are represented by simply omitting the corresponding vertices. The network first localises vertices and identifies missing limbs in the image, and then combines these predictions with image features to estimate metric 3D geometry. We also construct additional training data to improve coverage of infants, young children and people with limb loss, who are underrepresented in existing datasets. On MINI-RGBD, OmniHMR recovers infants at the correct scale, while the baselines make them 1.8 to 2.7 times too large. For toddlers in CMU Panoptic, it achieves an MPJPE of 80.1 mm, compared with 101-206 mm for the baselines. The method also detects 98% of missing arms and 100% of missing legs on the LimbLoss benchmark. On adults, OmniHMR achieves lower MPJPE than SAM 3D Body on 3DPW and RICH. Recovering everyone begins with a representation that accommodates differences in age and anatomy.

---


### 27. [Learning to Route with Fuzzy Radial Sets for Text-Guided Segmentation](https://arxiv.org/abs/2612.13987)

**<font color=#1a73e8>作者：</font>** Srishti Kaushik, Aryan Das, Koushik Biswas 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Segmenting pulmonary infections from chest radiographs is challenging due to the graded and spatially heterogeneous nature of tissue involvement. We propose Radial Fuzzy (RaF) Network, a multimodal text-guided segmentation method that incorporates fuzzy reasoning to model uncertainty during cross-modal fusion. The architecture introduces a Deep State Space Token Mixer that adapts clinical text embeddings to each decoder resolution using stacked selective state space layers, enabling resolution-aware semantic alignment. To capture spatially varying infection patterns, we design Fuzzy Radial Routing Attention, which estimates token-level graded regional memberships via learnable radial basis functions and softly routes features between global linear attention and local depthwise convolution. These components are integrated within a Multimodal Fuzzy Fusion block to facilitate uncertainty-aware cross-modal interaction throughout decoding. Multiscale visual features are extracted using a self-supervised pretrained ConvNeXt backbone, and spatial resolution is progressively restored through transposed convolution and subpixel rearrangement. Extensive experiments on benchmark chest X-ray datasets demonstrate that RaF Network consistently outperforms competitive text-guided and deterministic baselines, achieving State-of-the-Art (SoTA) performance across standard segmentation metrics.

---


### 28. [CropCode: Inverse Procedural Modeling of Occluded Row Crop Geometry from Sparse Multimodal Field Observations](https://arxiv.org/abs/2612.13988)

**<font color=#1a73e8>作者：</font>** Alloy Das, Yongyun Song, Jorge Vazquez 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recovering thin, heavily occluded structures from sparse sensing remains an open problem in 3D vision, and row crops are an extreme case: leaves are millimeters thick and up to a meter long, neighboring plants occlude one another, and field campaigns capture only a single photograph, a noisy depth map, or a partial point cloud per plant. We introduce CropCode, which recovers the complete, interpretable procedural model of a plant (leaf count, insertion heights, leaf angles, and surface geometry) from any subset of RGB, depth, and point-cloud observations in a single forward pass. A realistic plant procedural generator serves as both the training data and the output space. We pretrain a masked autoencoder on all modalities of 15,000 generated plants per species (maize and sorghum), distill it into single-sensor students, and fine-tune it on simulated crop rows in which neighboring leaves deform on contact. Row fine-tuning removes 85% (sorghum) and 92% (maize) of the error introduced by occluding neighbors. On rows assembled from real plants, fine-tuning on real plants reduces the median height error on held-out maize to 1.6%, at milliseconds per plant. From a single image, CropCode predicts leaf count within one leaf on 91% (sorghum) and 97% (maize) of plants, versus 30% and 7% for a two-stage image-to-point-cloud-to-parameters variant. Training on all modalities improves single-sensor predictions, and distillation reduces cross-modal generation loss by 30% (sorghum) and 44% (maize). We also release FieldScan, a 30,000-plant, two-species benchmark pairing RGB, depth, and point-cloud captures under simulated row occlusion with exact procedural ground truth. CropCode is a step toward generating plant-level 3D digital assets at field scale for agriculture. Code and project page: this https URL

---


### 29. [ANIMACT: What Breaks When Characters Meet? A Capability Taxonomy for Multi-Reference Animated Video Generation](https://arxiv.org/abs/2612.13992)

**<font color=#1a73e8>作者：</font>** Shweta Bhardwaj, Ankit Khedia, Rachana Yalla 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reference-conditioned animated video generation requires models to preserve visually specified characters and props while executing a short story with the correct actions, interactions, and bindings. Animation makes this evaluation particularly challenging: stylized deformation and exaggerated motion may be intentional, while identity, contact, weight, and who-acted-on-whom must remain visually clear. Existing benchmarks capture parts of this problem, but do not jointly evaluate reference-grounded story execution within a single generated clip. We introduce ANIMACT, a human evaluation benchmark that combines 14 overall criteria with eight targeted capability probes, covering reference fidelity, action execution, role assignment, interaction, identity preservation, and temporal, spatial, and physical stability. The benchmark contains 317 human-verified stories spanning 64 characters and 13 props; 95% are multi-character, and each conditions on 1--4 reference assets together with evaluation-only visual and action annotations. Across 1,902 clips from six reference-to-video systems, Seedance-2.5 is the clear overall leader, yet substantial failures remain: 40% of scripted character-to-character interaction edges do not occur, appearance consistency degrades as reference load increases while entity presence remains stable, and only 6.4% of clips pass all applicable evaluation axes. Finally, we show that AI judges recover aggregate model trends much better than individual human judgments, making them useful for relative model comparisons but not yet a replacement for fine-grained human evaluation.

---


### 30. [MM-PET-AI: Unified Whole-Body Lesion Segmentation across FDG, DOTATATE, and PSMA PET/CT](https://arxiv.org/abs/2612.13994)

**<font color=#1a73e8>作者：</font>** Haoyue Zhang, Alesia Vazquez-Quiroga, Fahmida Haque 等 16 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Whole-body PET/CT interpretation is laborious because lesions are spatially dispersed and radiotracer biodistribution is heterogeneous, motivating generalizable automated segmentation. We developed MM-PET-AI, a shared model for 18F-fluorodeoxyglucose (FDG), 68Ga-dodecanetetraacetic acid-tyrosine-3-octreotate (DOTATATE), and 18F/68Ga-labeled prostate-specific membrane antigen (PSMA) ligands. The framework combines asymmetric PET and CT transformer encoders, bidirectional context exchange, a PET-local convolutional branch, and a shared decoder. Joint supervision combines structure-aware lesion segmentation, CT-derived organ pseudo-labels, scan-level lesion presence, and radiotracer classification. Training from scratch is followed by small-lesion fine-tuning using component-based patch sampling and an auxiliary PET-local head. We used 2,814 whole-body PET/CT scans from public and institutional cohorts spanning 12 tumor types, with 1,832 training, 450 validation, and 532 test scans, and compared against four convolutional or transformer baselines and nnU-Net. MM-PET-AI achieved a mean Dice similarity coefficient (DSC) of 0.602 and intersection over union of 0.510, versus DSCs of 0.537 for nnU-Net and 0.514 for 3D U-Net. Scan-level sensitivity, specificity, precision, and F1-score were 89.0%, 74.2%, 91.3%, and 90.1%. Per-tracer DSCs were 0.655 for FDG (n=315), 0.598 for DOTATATE (n=28), and 0.514 for PSMA (n=189). Tracer classification achieved 91.0% accuracy, 84.5% balanced accuracy, and 86.0% macro-F1. External DSCs were 0.642 on DEEP-PSMA and 0.564 on QIN-Breast, versus 0.630 and 0.522 for nnU-Net. One shared model supports tumor quantification across tracers without supplied tracer labels or organ masks at inference. Trained weights and a one-command inference tool are available at this https URL.

---


### 31. [Rare but Sufficient: Extremely Sparse Native Supports in Frozen Vision Representations](https://arxiv.org/abs/2612.14001)

**<font color=#1a73e8>作者：</font>** Anghong Du, Junkai Liu, Le Zhang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Frozen vision foundation models provide dense representations for downstream segmentation, yet these representations are typically used in full. Random-subset analyses reveal diffuse redundancy but leave open whether rare native supports can sustain strong performance at extreme sparsity. We define a support as a fixed dataset-level subset of the original spatial feature maps, physically remove all other channels, discard the discovery model, and train a fresh decoder from scratch. We use coarse-to-fine backward search with fresh-decoder acceptance to identify candidate supports. On ACDC with frozen DINOv3 features, four of 384 native channels achieve a development Dice of 0.787, compared with 0.807 for the full representation. None of 512 uniformly sampled four-channel supports reaches this score. On unseen patients, the fixed support retains 95.2% of full-decoder Dice. Across ten additional discovery runs, independently selected supports contain five to eight channels, each retaining at least 95% of its corresponding full-decoder test Dice. Excluding the four primary support coordinates, a separate search recovers a 13-channel support with comparable performance, demonstrating non-uniqueness. The same qualitative sparse-support phenomenon recurs on COCO, ADE20K, M&Ms, MSD Liver, and G1020, spanning distinct anatomical targets, imaging settings, and visual domains, although sparsity varies across tasks. With a freshly trained decoder, the ACDC support also transfers directly to M&Ms. These results indicate that redundancy in frozen dense representations is highly structured: broadly distributed task information can coexist with rare, non-unique, highly capable native supports. Code will be released on GitHub after the review process.

---


### 32. [RubricShift: How Observing Outputs Changes Visual Generation Evaluation](https://arxiv.org/abs/2612.14003)

**<font color=#1a73e8>作者：</font>** Shweta Bhardwaj, Ankit Khedia, Shikha Kumari 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Generation instructions describe what an image or video should depict, but often leave implicit how faithfully, consistently, or plausibly that content should be rendered. Rubrics constructed from instructions and source media may therefore overlook important visual failures, even when every specified criterion is correctly evaluated. Inspecting generated outputs can reveal missing requirements, but may also introduce criteria tailored to the observed generations. We introduce RubricShift, a paired human study examining how output exposure changes evaluation requirements and whether the discovered criteria improve visual generation evaluation. Across 259 tasks spanning five image and video generation settings, annotators first construct output-blind rubrics and then add criteria after inspecting outputs from three generators, yielding 860 additions and 23,034 criterion--output judgments. We identify a substantial specification--discovery gap: 69% of additions check previously unspecified properties, and 80.6% of their detected failures are unmatched by corresponding output-blind failures. These additions change the top-scoring output set in 20% of tasks, primarily by resolving ties.

---


### 33. [Improving the Improver: Does Recursive Harness Improvement Emerge in Web Search Agents?](https://arxiv.org/abs/2612.14010)

**<font color=#1a73e8>作者：</font>** Yi Lu, Jinglan Yang, Yuyi Ao  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Recent advances in automatic harness optimization have enabled agents to improve not only their task-solving harnesses but also the mechanisms that improve them. However, whether autonomous evolution can achieve Recursive Harness Improvement (RHI), where each generation becomes a better harness improver than its predecessor, remains unclear. We investigate this question in web search agents. We develop an autonomous creator-executor co-evolution framework in which both roles share a fixed base model, and introduce a generation-wise evaluation protocol that measures each creator's harness-improving capability under identical conditions. Experiments across three web search benchmarks and three base models show that evolved creators can surpass the initial creator, but their gains fluctuate across generations rather than accumulating, a difference that first-versus-last comparisons overlook. Co-evolution yields executors that retrieve evidence more precisely than fixed-creator optimization, yet whether continued creator evolution helps is task-dependent, and executor gains do not accelerate. Trajectory analysis further shows that effective creators build compact, measurement-centred harnesses but attribute edits only within individual rounds. These findings suggest that autonomous evolution of web search agents remains far from reliably achieving RHI.

---


### 34. [A Historical Evaluation of Main Memory Acquisition across Two Generations of Hardware and Software](https://arxiv.org/abs/2612.14015)

**<font color=#1a73e8>作者：</font>** Florian Ramming, Victor Völzow, Felix Freiling  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> The acquisition of volatile main memory on desktop or server systems is a standard procedure in the context of digital forensics and threat hunting. In 2016, Gruhn and Freiling evaluated popular acquisition methods (cold boot, virtualization, DMA, kernel-level acquisition software) with respect to the quality criteria of atomicity and integrity on hardware (DDR3 RAM) and software (Windows 7) that entered the market around 2010. We replicate the original study and compare the results with experiments performed on the generation of hardware (DDR4 RAM) and software (Windows 10) introduced five years later. While focusing on kernel-level acquisition software, we show that improved hardware seems to influence the criteria in a positive way, while the newer version of Windows seem to have a negative effect. We also show that some kernel-level tools were able to substantially improve their metrics while some showed considerably worse results. We discuss possible reasons for these developments and their relevance for memory acquisition with Windows 11 that uses virtualization-based security by default.

---


### 35. [Conditional Walk-Jump Sampling: Predictor-Free Guidance for Antibody Design](https://arxiv.org/abs/2612.14017)

**<font color=#1a73e8>作者：</font>** Taylor Joren, Sarah A. Robinson, Homa MohammadiPeyhani 等 14 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Controllable generation in discrete sequence spaces remains a significant challenge, particularly when navigating sparse, high-dimensional manifolds without the computational overhead of external classifiers. While continuous diffusion models successfully employ predictor-free guidance to steer generation, adapting this steering mechanism to discrete, non-autoregressive frameworks presents distinct modeling challenges. We introduce Conditional Walk-Jump Sampling (cWJS), a method that adapts predictor-free guidance to the discrete domain by incorporating context into both the Langevin "walk" and the denoising "jump" of discrete Walk-Jump Sampling. cWJS uses a joint conditional and unconditional score function, allowing it to steer the sampling trajectory toward user-specified contexts -- defined by categorical or numerical properties -- without relying on external predictors. We validate this approach on antibody design, conditioning on V-gene context classes and joint contexts defined by V-gene assignment, J-gene assignment, and CDR3 length. We demonstrate that cWJS can be trained on 86 million sequences and evaluate controllability on selected contexts from repertoires containing thousands of distinct context classes. Empirically, we find that in local data regimes, increasing the guidance weight $w$ can improve sample diversity and fidelity to the target class, with increases in nearest-training-sequence distance in selected experiments. When conditioned on SARS-CoV-2 binding-enriched V-gene pairs, cWJS generates more candidates within five sequence edits of known binders than when conditioned on binding-depleted pairs, demonstrating steerable exploration of discrete sequence landscapes.

---


### 36. [UnaWear: 3D Adversarial Clothes for Evading Aerial Person Detection](https://arxiv.org/abs/2612.14025)

**<font color=#1a73e8>作者：</font>** Jude Ramanan, Noah Apthorpe  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Patch attacks, physical printed patterns with the ability to evade computer vision systems, have received growing attention in recent years. Existing patch attacks against person detection systems have assumed horizontal camera angles, while attacks targeting overhead cameras have struggled to simultaneously account for varying viewing angles, distances, and physical conditions. We therefore present UnaWear, a pipeline for producing adversarial clothing that evades aerial person detection systems. UnaWear combines differentiable 3D rendering, a novel frequency-bottleneck augmentation, a physical printing process, and considerations for slicing-aided inference. Our core contribution is a new approach to generating training samples that involves rendering candidate textures onto clothing in real aerial footage, matched to each frame's recorded viewpoint. This allows us to preserve natural factors such as blur, illumination, and subject position. Testing on held-out frames shows effectiveness at distances up to 18 meters (the point at which person detection fails), with elevations between 50 and 90 degrees, and all 360 degrees of azimuth. Furthermore, we show that ensemble training allows for transferability to unknown and more advanced models while outperforming whitebox training optimized against a specific model. Finally, we argue for using pixels, rather than naive distances, as a primary metric of success for patch attacks in future work to allow for cleaner comparisons within the literature.

---


### 37. [FPGL: A Meta-Learned Implicit Neural Representation Framework for Medical Image Segmentation](https://arxiv.org/abs/2612.14041)

**<font color=#1a73e8>作者：</font>** Kushal Vyas, Daniel Kim, Tucker Netherton 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Image segmentation is a fundamental task in medical imaging, yet state-of-the-art deep learning models such as U-Nets are often heavily parameterized and resource-intensive. Implicit neural representations (INRs) offer a lightweight, continuous alternative, but are traditionally signal-specific and lack the semantic coherence needed for dataset-level predictive tasks. In this study, we introduce FPGL, a framework that adapts INRs for medical segmentation by meta-learning a shared initialization. By jointly fitting scans and segmentation maps across a training dataset, FPGL can segment novel subjects simply by fine-tuning on their raw test-time observations. We expand on our preliminary MICCAI study of this work in two key ways. First, we enable both first-order (Reptile) and second-order (MAML) meta-learning routines. Second, we introduce a generalized formulation that allows for segmentation from indirect measurements of a scan, such as tomographic projections. We evaluate FPGL on a well-aligned brain 2D/3D MRI dataset and a more heterogeneous abdominal 2D CT dataset. On the MRI data, FPGL matches U-Net baseline performance using 90\% fewer parameters. However, performance drops significantly on the CT dataset, revealing a sensitivity to spatial misalignments unexplored in our previous MRI-only study. Interestingly, performing CT segmentation directly from the scans and indirectly from sparse synthetic tomographic projections yields remarkably similar performance, suggesting that FPGL's current optimization design is not yet fully exploiting all details in a scan. By outlining both its promise and its current limitations, this study establishes a strong foundation for advancing the exciting new field of INR-based medical image segmentation.

---


### 38. [The Factorization Was the Circuit: Chinese Remainder Theorem in Transformers](https://arxiv.org/abs/2612.14046)

**<font color=#1a73e8>作者：</font>** Nguyen Huu Danh  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Emergent algorithms can arise in neural networks trained on simple tasks. Twenty-five small transformers (1-layer, no LayerNorm) trained to solve $a^{b} \bmod p$ over a range of primes $p$ exhibit perfect generalization after grokking. We reverse engineer the emergent mechanism and find that the model first rewrites the answer as $g^{\gamma}$, and $\gamma = \log_{g}(a) \cdot b \bmod q$, where $q = p-1$ and $g$ is a primitive root of $p$. It then splits that product using the Chinese Remainder Theorem (CRT): computing $\gamma \bmod m_i$ on independent streams, where $m_i$ are the prime-power factors of $q$; then recombining the residues in the unembedding. Similar to prior work, we learn that the model uses a set of "key" frequencies, which index the irreducible representations. Unlike prior work, this set is completely deterministic, as it is the union of disjoint bands of the Fourier spectrum at the multiples of $q/m_i$. We call these bands the CRT bands. Through causal tests, we show that each band controls its own corresponding stream independently. Inside the MLP, neurons are also grouped by these streams, and within each prime stream they form tori whose two circles carry the operands' residues. Rotating one operand's circle moves the answer as the CRT predicts. Furthermore, for prime-power streams $m_i = \ell^{e}$ (e.g., $\mathbb{Z}/16\mathbb{Z}$), the irreducible representations of these groups are filtered by order, dual to the quotient tower: $\mathbb{Z}/\ell^{e}\mathbb{Z} \twoheadrightarrow \cdots \twoheadrightarrow \mathbb{Z}/\ell\mathbb{Z}$. With the a priori knowledge of these irreducible representations and their frequencies, we are able to show the streams' independence causally, as well as isolate and observe the mechanism's circuitry formation over training.

---


### 39. [GroupMedSAM: Lightweight Text-Guided Medical Image Segmentation via Group Fusion](https://arxiv.org/abs/2612.14050)

**<font color=#1a73e8>作者：</font>** Anghong Du, Nay Aung, Theodoros N. Arvanitis 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Foundation models such as SAM and MedSAM have exhibited strong out-of-distribution generalization for medical image segmentation; however, their reliance on geometric prompts limits their ability to resolve nested anatomical ambiguities (e.g., discriminating the left ventricle from the surrounding myocardium). Recent text-guided models, including BiomedParse and SAM3, alleviate this limitation but require hundreds of millions of parameters and costly training. To address these challenges, we propose GroupMedSAM, a lightweight framework that enables class-specific text-driven segmentation while keeping the LiteMedSAM backbone frozen. It introduces a 4.8M-parameter Group Fusion Layer that aggregates encoder features into structure-aware tokens and integrates them with BiomedCLIP text embeddings. Instead of requiring explicit geometric prompts at inference, GroupMedSAM maps text-conditioned structural representations into the prompt-embedding space of the frozen LiteMedSAM decoder, allowing textual queries to guide segmentation analogously to box prompts. To the best of our knowledge, GroupMedSAM is the first MedSAM-based framework to support class-specific text-driven segmentation through prompt-embedding adaptation without backbone fine-tuning. By injecting semantic guidance into the frozen decoder, it provides a lightweight mechanism for effectively alleviating nested anatomical ambiguity caused by purely geometric prompting. With only 4.8M trainable parameters, GroupMedSAM outperforms MedSAM across five benchmarks (ACDC, MSD Liver, MSD Brain Tumor, G1020, and UK Biobank) and achieves performance comparable to large text-guided segmentation models, while using less than 1.1% of their trainable parameters. The code is released at this https URL.

---


### 40. [Local Block Instance Normalization](https://arxiv.org/abs/2612.14060)

**<font color=#1a73e8>作者：</font>** Arpit Rai  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Deep Convolutional Neural Networks (CNNs) often rely on non-robust style features, such as texture and contrast, which limit their generalization under non-uniform perturbations and distribution shifts. While Batch Normalization (BN) and Instance Normalization (IN) address covariate shifts, they suffer from statistical globality: while BN computes statistics across the entire batch, IN computes it across the whole image, coupling the normalization between images or image regions. Thus, they fail to account for spatially varying corruptions (e.g., localized shadows or blurs) or distribution shifts from style variations, while remaining highly sensitive to outliers. In this paper, we propose Local Block Instance Normalization (LBIN), a novel normalization scheme that computes statistics within localized sliding windows. This approach decouples normalization across regions, allowing CNNs to achieve invariance to non-uniform style variations. To further enhance robustness against noise and adversarial perturbations, we replace the outlier-sensitive standard deviation with Mean Absolute Deviation (MAD). Recognizing that some style features are task-relevant, we implement a learnable weighted combination of LBIN and BN. Our experiments on CIFAR-10/100, ImageNet, and Pascal VOC 2007 demonstrate superior robustness to diverse image corruptions and adversarial attacks; notably, LBIN achieves a 51.1% reduction in mean corruption error (mCE) compared to Batch Normalization, outperforms Group Normalization and Instance Normalization, and achieves a 0.73 improvement in mCE over Batch Instance Normalization on the CIFAR-10 dataset. LBIN also exhibits significant adversarial resilience, yielding a 29.45% lower error rate than BN under PGD attacks (\epsilon = 0.03)

---


### 41. [Learn from Color, Deploy without it: Open-Vocabulary LiDAR Segmentation across Sensors](https://arxiv.org/abs/2612.14063)

**<font color=#1a73e8>作者：</font>** Shenbagaraj Kannapiran, Junmin Liu, Ian Miller 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recent color LiDAR releases record appearance alongside 3D measurements, opening a path to automatic segmentation supervision that can benefit sensors without color capability. We use visual foundation models to generate semantic pseudo-labels, independent query masks, and language-aligned region features from these recordings, then distill both forms of supervision into a text-queryable LiDAR network. To accommodate differences in sensor sampling, a residual angular canonicalizer maps calibrated rays from native beam layouts to a shared grid. With color processing confined to supervision generation, the trained network predicts semantic labels and independent text-conditioned masks from LiDAR measurements and calibration alone, allowing related concepts such as "tree" and "tree trunk" to select overlapping regions. Frozen-model evaluation achieves 71.30%, 55.13%, and 59.09% mIoU on unseen PandaSet, GOOSE, and SemanticPOSS data under a shared five-class taxonomy of vehicle, ground, building, person, and vegetation. Complementary studies examine KITTI fine-tuning, indoor teacher agreement, and reduced beam density, connecting automatic pseudo-label generation to reusable segmentation for robotic perception. Code, the color LiDAR dataset, and an interactive demo are available at this https URL.

---


### 42. [Locking and Unlocking Modules: Contextual Inference From Motor Learning for Adaptive Agents](https://arxiv.org/abs/2612.14069)

**<font color=#1a73e8>作者：</font>** Tianyu Wang, Xi Vincent Wang, Lihui Wang  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Agents combining modules such as perception, dynamics and control must adapt without overwriting accurate ones, even when shared errors mix their effects. Motor learning credits errors to their source, recalls contexts and keeps accurate models locked. In factored contextual inference (FCI), each module keeps a sticky Chinese-restaurant-process context memory, and a joint posterior over changed modules unlocks them from a protected base for gated online correction (FCI-F). We characterise when shared channels separate module changes and show that composing exactly known stored contexts is identification, with cost independent of parameter dimension at fixed separation. In modular linear systems, gains from factoring and memory grow with module dimension. In 50 closed-loop LIBERO-spatial episodes, removing memory, factoring, lock, gate or tracker raises hand deviation where predicted (0.07 to 0.80 cm), and the joint posterior lowers it by 0.18 cm against bounded independent learners, mostly after a change. With FCI-F's tracker and a calibrated base prior, factorial switching with memory matches FCI-F within 0.10 cm (secondary). Whole-stream point estimates of success or accuracy lie within 0.05 of the best adaptive comparison. Around a frozen vision-language-action policy, FCI-F is non-inferior to a tuned always-on learner (margin 0.05), leads a learned adaptation module by 0.17 to 0.44 in success beyond its training range, and returns to base more slowly when a perception path lies outside its signature. Around a frozen classifier, FCI composes two shifts 4.0 percentage points better than a matched global posterior. Nineteen evaluations were pre-registered internally, fourteen with verifiable code hashes.

---


### 43. [CoINA: Bridging Privacy and Performance in Multi-Domain Service Function Chain Partitioning with Communication-Native Attention](https://arxiv.org/abs/2612.14070)

**<font color=#1a73e8>作者：</font>** Cyril Shih-Huan Hsu, Chrysa Papagianni  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Service function chain partitioning (SFCP) is a fundamental orchestration problem in multi-domain 6G networks. High-quality deployment strategies are easiest to find with full visibility into each domain's detailed information, including real-time resource utilization, topology, and local policies. However, domains are independently operated and, due to business confidentiality and administrative autonomy, do not disclose this information to external orchestrators. Orchestrators must therefore operate on coarse or aggregated information, which creates partial observability and often leads to suboptimal decisions. Existing multi-agent reinforcement learning approaches learn from limited observations, while Split Learning (SL) transforms private states into intermediate features. Nevertheless, a performance gap remains under limited information exchange, and split representations may still be vulnerable to reconstruction attacks. We propose Communication-Native Attention (CoINA), a privacy-preserving framework that distributes cross-attention computation between the orchestrator and participating domains. Each domain locally extracts request-conditioned information, while the orchestrator receives only the resulting attention logits for decision-making. By baking communication directly into the neural architecture, CoINA preserves decision-relevant information without exposing private domain states. Experiments on real-world topologies show that CoINA achieves performance close to the full-information reference while substantially improving resistance against private-information reconstruction attacks, effectively balancing orchestration accuracy and privacy in multi-domain 6G networks.

---


### 44. [Tartan*: Scaling Multimodal Perception with 100h of Radar, Thermal, and Event Data](https://arxiv.org/abs/2612.14077)

**<font color=#1a73e8>作者：</font>** Jui-Te Huang, Parv Maheshwari, Tianshu Huang 等 24 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Foundation models trained at scale on large datasets have revolutionized computer vision and perception. While this progress has centered on widely studied sensors such as cameras and lidar, underexplored modalities such as mmWave radar, thermal cameras, and event cameras stand to benefit just as much from data scaling. However, these sensors lack datasets of the size and diversity needed to train or develop such models. To address this gap, we present Tartan*: a 109-hour multimodal dataset which includes conventional lidar and stereo RGB cameras with raw time-domain mmWave radar, stereo thermal cameras, and stereo event cameras. Tartan* is collected using a compact and lightweight handheld system, enabling coverage across a diverse set of environments (indoor, outdoor, and off-road) in both day and night conditions, including spaces difficult for vehicles and robots to access. In addition to being the first dataset to combine these modalities, Tartan* provides stereo pairs in all three camera modalities, diverse coverage across environments and conditions, hardware time synchronization between sensors, accurate cross-modal calibrations, and high-fidelity large-scale SLAM reconstructions.

---


### 45. [Fused LiDAR-Altimeter Hazard Segmentation for Europa Landing Under Radiation-Degraded Sensing Conditions](https://arxiv.org/abs/2612.14082)

**<font color=#1a73e8>作者：</font>** Lachlan Downs, Mehala Balamurali  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A landed mission to Europa's chaos terrain must select a safe touchdown site autonomously, using sensors that degrade progressively under one of the most intense radiation environments in the solar system. This paper reports the design, implementation, and preliminary evaluation of a fused LiDAR altimeter hazard segmentation pipeline for this problem. We synthesize landing scale terrain detail on real NASA/USGS Europa Digital Terrain Models via calibrated fractional Brownian motion, simulate a flash-LiDAR and radar altimeter descent sensor rig in a Gazebo/ROS2 environment parameterized to the NASA ELSA instrument, and train two U-Net hazard segmentation models a LiDAR only baseline (Model A) and a LiDAR altimeter fusion model (Model B) on the resulting labelled dataset. We report three findings from building this pipeline: an absolute, physically derived slope/roughness hazard threshold gives a materially different and more physically honest labelling than a relative (rank-based) scheme; an unweighted training loss silently collapses to predicting the training set's class prior on this imbalanced task; and, at clean sensor conditions, Model A and Model B perform near identically (mIoU 0.239 vs. 0.238), consistent with the hypothesis that the altimeter's protective value emerges specifically under radiation degraded LiDAR, not clean conditions. Full scale data collection and the radiation degradation study proper are pending institutional GPU compute access; this paper reports the verified pipeline and preliminary small-scale results while that access is arranged.

---


### 46. [Creation Method of Komorebi Design Using Deep Learning and Evolutionary Algorithm](https://arxiv.org/abs/2612.14083)

**<font color=#1a73e8>作者：</font>** Keita Kado, Jun Toba, Jun Munakata  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> This study proposes an optimization method based on qualitative scores, specifically focusing on the similarity to nature-like features. The key to the proposed method is the utilization of a deep neural network trained for classifying depth images of objects, including natural objects. An evolutionary algorithm is employed to explore the parameters of a generative algorithm to minimize the loss. A test themed on "Komorebi-like-design" demonstrated a strong correlation between the losses and the results of a paired comparison method experiment using images generated by the proposed method.

---


### 47. [ReCAST: Long-Horizon Multi-Turn Image Editing via Sequential Resampling](https://arxiv.org/abs/2612.14085)

**<font color=#1a73e8>作者：</font>** Dahye Kim, Ding Liu, Yilin Wang 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multi-turn image editing requires each new edit to follow its instruction while preserving earlier modifications and unrelated image content. However, unintended changes can accumulate as models repeatedly edit their own outputs, leading to progressive visual drift over long editing sequences. We introduce ReCAST, which combines high-fidelity multi-turn editing trajectories with sequential resampling to address this challenge. We construct a dataset of up to 10-turn editing trajectories from real-world images, combining pixel-preserving local edits with quality-verified global transformations across general-purpose and goal-oriented tasks to provide reliable reference supervision. We then propose a supervised training strategy that sequentially resamples reference latents, conditioned on the original image, previously resampled state, and the corresponding editing instruction, exposing the model to accumulated generation imperfections while keeping training states anchored to verified references. On EdiVal-Bench, ReCAST achieves an Overall score of 76.8%, outperforming leading closed-source models, including Nano Banana 2 (75.6%). Over 20 editing turns, ReCAST improves instruction following from 46.8% to 79.4% while reducing background LPIPS by 47.3% compared with pretrained FLUX.3 Klein Base.

---


### 48. [Ultralytics Tracker: Online Multi-Object Tracking with Detector-Native Appearance and Motion Uncertainty](https://arxiv.org/abs/2612.14102)

**<font color=#1a73e8>作者：</font>** Glenn Jocher, Jing Qiu, Fatih Cagatay Akyon 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Ultralytics develops YOLO, its inference runtime, and Ultralytics Tracker as one system. The tracker samples four points per box from detector features, so re-identification needs no separate encoder or training. It estimates diagonal appearance covariance online, grows it during gaps, and compares returns with track and scene distributions. Finer per-point descriptors rank known candidates. A damped motion filter propagates box uncertainty. We compare seven presets on five datasets with YOLO26n and YOLO26x and all five sizes on MOT17. Ultralytics Tracker leads IDF1 and HOTA in all six development groups with YOLO26x and in four with YOLO26n. Its YOLO26x MOT17 lead depends on extra low-confidence candidates. On MOT20, it has the lowest median latency at every size. Code is at this https URL

---


### 49. [Exploring Within-Semester Course Workload Trends](https://arxiv.org/abs/2612.14108)

**<font color=#1a73e8>作者：</font>** Conrad Borchers, Zachary A. Pardos  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Course workload shapes students' learning experiences in college. Analytics typically summarize workload at the course or semester level, such as through credit units. These measures obscure week-level variations in workload and their longitudinal trends. We produce week-level course load analytics to examine whether temporal workload reflects stable differences between courses, institution-wide semester trends, subject-specific patterns, and students' weekly activity in the learning management system. We analyze 2,235 weekly ratings from 52 students across 122 undergraduate courses, including repeated measures of time load, mental effort, and psychological stress. Workload varied across weeks within courses, alongside substantial differences between courses. For combined workload, 54% of variation occurred between courses, 21% between weeks within the same course, and 25% among students experiencing the same course-week. We then make novel observations about each dimension's distinct trajectories. Mental effort showed an early local peak when time load was lowest, while time demands increased as the semester progressed. We then examine how well course characteristics, semester timing, subject context, and weekly LMS activity recover these patterns. A model using subject-family membership together with semester week, a quadratic week trend, and a spring-break indicator reduced error in estimating weekly workload for previously unseen courses by 22% relative to a mean baseline. Subject-family membership accounted for most of this improvement. Adding same-week Moodle activity provided no reliable improvement. Temporal course load analytics therefore require distinguishing stable course differences from shared and subject-specific semester patterns. Pairing institutional context with repeated workload measures could help advisors and students plan for demanding weeks.

---


### 50. [Separating Route Choice from Feasibility in Graph-Constrained Path Prediction](https://arxiv.org/abs/2612.14134)

**<font color=#1a73e8>作者：</font>** William Guan, Chen Zhang, Jürgen Hackl  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Graph-constrained path predictors often mask infeasible next nodes during training and decoding. This guarantees feasible predictions, but removes excluded nodes from softmax normalization and therefore leaves their logits without direct task supervision. We study how this design choice separates estimation of route choice conditional on a feasible set from learning the feasible set itself. Across three road networks and three architectures, masked and full-vocabulary objectives attain high accuracy when decoding is constrained. Without the mask, however, masked-trained models assign their highest scores predominantly to infeasible nodes, whereas full-vocabulary models preserve substantially greater feasibility and predictive accuracy. Graph-agnostic reference models and objective-level controls, including gradient diagnostics, structural pretraining, tied decoders, and soft masks, attribute this contrast to which logits enter the learning objective rather than to access to graph topology. Autoregressive rollouts expose the corresponding dependence on a decoding-time constraint. These results concern identification in the output scores, not all information encoded in hidden representations. Feasibility must therefore remain in the objective when deployment requires meaningful scores beyond a complete and current feasible set; constrained decoding can still enforce hard validity.

---


> [!TIP]
> 当前位于：**1-50**（第 1/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：**1-50** | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-287](./part-06.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
