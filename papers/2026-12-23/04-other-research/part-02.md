# 📦 其他研究 | 2026年12月23日

> 本类共 **655** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**51-100**（第 2/14 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | **51-100** | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-600](./part-12.md) | [601-650](./part-13.md) | [651-655](./part-14.md)

---

### 51. [Enhanced-Dynamic Evolving Neuro-Fuzzy Inference System (E-DENFIS) With Self-Adaptive Threshold for MPPT Control System](https://arxiv.org/abs/2612.31728)

**<font color=#1a73e8>作者：</font>** Floyd L. Mabiala, Atanda Raji, Mohamed T.E. Kahn 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> This paper presents an Enhanced Dynamic Evolving Neuro-Fuzzy Inference System (E-DENFIS) for maximum power point tracking (MPPT) in variable-speed permanent magnet synchronous generator (PMSG)-based wind energy conversion systems under deterministic, gust, and stochastic wind conditions. The proposed framework addresses key limitations of standard DENFIS through three structural enhancements: a self-adaptive thresholding mechanism to regulate fuzzy-rule evolution, a pre-initialized rule base to facilitate online adaptation, and an adaptive rule-merging strategy to minimize redundancy while preserving model compactness. The proposed controller was implemented and evaluated in MATLAB/Simulink against standard ANN, ANFIS, and Standard DENFIS controllers under identical simulation conditions. Transient-response analysis demonstrated a settling time of 0.072 s and an undershoot of 8.27%, indicating improved recovery dynamics, although this was accompanied by a higher initial overshoot of 44.18%. Furthermore, E-DENFIS achieved the lowest integral absolute error (IAE = 0.0463), integral time-weighted absolute error (ITAE = 0.00124), and steady-state root mean square error (RMSE = 0.0119) among the evaluated controllers. Relative to the Standard controller, the proposed method reduced ITAE by approximately 84%, while its computational cost per iteration was approximately 84% lower than that of ANFIS. Overall, the results demonstrate that the integration of adaptive rule evolution, prior rule initialization, and rule-base optimization enhances tracking accuracy and transient recovery while maintaining competitive computational efficiency. These findings establish the potential of E-DENFIS as an effective adaptive control strategy for MPPT in PMSG-based wind energy conversion systems.

---


### 52. [DENFIS-Informed Reanalysis-Based Wind Speed Forecasting for MPPT Control](https://arxiv.org/abs/2612.31739)

**<font color=#1a73e8>作者：</font>** Floyd L. Mabiala, Atanda Raji, Mohamed T.E. Kahn 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Maximum Power Point Tracking (MPPT) in variable-speed Wind Energy Conversion Systems (WECSs) remains challenging under stochastic wind conditions due to nonlinear system dynamics and the reactive nature of conventional controllers. This paper presents a historical wind data-informed and forecast-augmented Dynamic Evolving Neuro-Fuzzy Inference System based MPPT controller for a Permanent Magnet Synchronous Generator (PMSG)-based WECS. Historical wind-speed data from Cape Town are used to develop the DENFIS controller, while a Focused Time-Delay Neural Network (FTDNN) predicts wind-speed variations to support anticipatory control. The proposed approach is evaluated in MATLAB/Simulink under Regions II and III operating conditions. Results show that the controller maintains the optimal tip-speed ratio and power coefficient while ensuring stable power regulation under high wind speeds. Compared with the baseline DENFIS model using measured wind-speed inputs, the forecast-assisted controllers maintain comparable tracking performance and energy-conversion efficiency, while reducing peak, rise, and delay times by more than 98%. These results demonstrate that integrating wind-speed forecasting with DENFIS enhances transient response and reduces control lag, making the proposed framework a promising solution for intelligent MPPT control in PMSG-based WECSs.

---


### 53. [Orlando: One Video Generator for Sign Language Production and Understanding](https://arxiv.org/abs/2612.31740)

**<font color=#1a73e8>作者：</font>** Alexandru Buburuzan, Ryan Wong, Puneet K. Dokania 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Our objective in this paper is twofold: (A) a model that can generate (produce) British and American Sign Language video signing sequences, directly from a gloss (sign word as text) sequence; and (B) a model that can transcribe a video signing sequence into a gloss sequence. Previous methods for production have, in general, proceeded via an intermediate step of 3D mesh generation, but we eschew that and instead generate videos directly from the glosses.
We make the following four contributions: (i) we show that a text conditioned video generation model, pretrained on a huge amount of human data, can be adapted to produce signing video directly. The gloss can be specified as a text sequence or, for unseen signs, by in-context examples; (ii) we show that the same model can also be used for gloss transcription from an input signing video; (iii) we evaluate our video generation model using back-translation and retrieval metrics, and achieve superior performance to a prior two-stage 3D mesh based generative method. We also recognise signs more accurately than using a leading self-supervised video encoder; and (iv) we demonstrate that the model, named Orlando, has unexpected emergent properties. Videos, model code and weights are available from the project page, this https URL

---


### 54. [Block-matching registration on the sphere using polymöbius transformations](https://arxiv.org/abs/2612.31741)

**<font color=#1a73e8>作者：</font>** Antoine Legouhy, Katja Heuer, Kevin Martinez-Anhom 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> The highly folded cortex of gyrencephalic brains is hard to register in 3D, so spherical registration is commonly used to instead align feature maps such as sulcal depth on a sphere. Most existing methods rely on deformation models that only promote diffeomorphism through soft constraints, do not provide a direct inverse, and limit global alignment to rotations. They lack symmetric formulations, and some are slow or make energy functions hard to swap. Our contribution is twofold. First, we introduce a new deformation model on the sphere, polymöbius transformations, which are to Möbius transformations what polyaffine ones are to affine ones in Euclidean space. Möbius transformations are conformal diffeomorphisms of the sphere, and polymöbius transformations blend their generators into a stationary velocity field whose exponential is a diffeomorphism by construction, with a simple inverse and support for log-Euclidean operations. Second, we propose a spherical block-matching registration algorithm based on this model. Local matches are found independently on small blocks of the feature maps and used to estimate a Möbius or a polymöbius transformation. Our approach has a symmetric formulation and leverages differentiable programming, which makes it fast and modular. We evaluate our method on the alignment of manual annotations after registration, on the recovery of synthetic deformations, and on the regularity of the estimated transformations. It compares favourably with state-of-the-art methods, yielding accurate correspondences without topological folding, while offering a new perspective on spherical registration.

---


### 55. [AI-Enabled BMS Architecture with Security-by-Design and Systematic TARA per ISO/SAE 21434](https://arxiv.org/abs/2612.31744)

**<font color=#1a73e8>作者：</font>** Constantin-Laurentiu Paraschiv, Marius-Constantin Vochin  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> This paper presents a security-by-design Battery Management System (BMS) architecture derived from a systematic Threat Analysis and Risk Assessment (TARA) performed according to ISO/SAE 21434. The proposed platform is analyzed across 14 assets, including communication links, sensing components, control units, actuators, and backend interfaces. The assessment retains 47 high-severity threat scenarios, consisting of 28 Critical and 19 High risks. From these results, 11 cybersecurity goals are derived and mapped to an eight-layer software architecture covering Controller Area Network Flexible Data-rate (CAN-FD) authentication, replay protection, Hardware Security Module (HSM)-backed secure boot, authenticated diagnostics, Artificial Intelligence (AI)-supported anomaly detection, secure Over-the-Air (OTA) updates, and protected cloud telemetry. The proposed design provides design-time coverage for the retained threats through explicit mappings between threat scenarios, cybersecurity goals, and architectural countermeasures. The AI layer remains advisory and does not override the ISO 26262-oriented Safety Layer. The paper contributes a traceable BMS reference architecture and identifies the validation steps required before deployment.

---


### 56. [Foveated Radar-Camera Fusion for Long-Range Object Detection](https://arxiv.org/abs/2612.31747)

**<font color=#1a73e8>作者：</font>** David G. Shatwell, Shaojun Zhu, Mubarak Shah  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Detecting distant objects is essential for autonomous highway driving, yet perception degrades with range as objects shrink in the image and radar returns become sparse. Image foveation can be used to magnify distant regions and preserve small details, while radar supplies complementary geometric and motion cues; however, combining these two techniques requires associating sparse radar returns with non-uniformly warped image features. We propose Foveated Radar-Camera Fusion (FoRC), a framework for long- and ultra-long-range 2D object detection operating in perspective image space. FoRC first applies saliency-based warping to magnify distant objects. It then enriches radar returns with multi-scale visual context and renders them into a dense radar feature pyramid via feedforward Gaussian splatting. The Gaussian covariances are adapted using the local Jacobian of the foveation warp, keeping them aligned with the foveated image space, and deformable cross attention then allows image features to collect relevant radar evidence around the projected neighborhood. On the TruckDrive dataset, FoRC achieves 52.68% overall mAP and 28.38% ultra-long-range mAP, outperforming existing baselines by 7.27 and 6.01 points, respectively.

---


### 57. [Tabular TD Descends the Absolute Bellman Error](https://arxiv.org/abs/2612.31756)

**<font color=#1a73e8>作者：</font>** Arsalan Sharifnassab, Richard S. Sutton  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Temporal-difference (TD) learning is the standard method for policy evaluation in reinforcement learning, but its expected update is not, in general, the negative gradient of any global objective, even in the tabular setting. This has limited the use of optimization ideas to interpret TD and to streamline its analysis. Classical contraction arguments establish convergence without requiring a strict decrease in a global error measure after each one-state update. In this paper, we show that expected tabular TD descends the stationary-weighted absolute Bellman error. As our main contribution, we prove that an expected update of any single state strictly decreases this measure whenever the updated state's Bellman error is nonzero, for any step size in $(0,1]$. This monotonicity yields convergence under standard cumulative-step-size conditions. We then use the same descent property to derive a finite-sample bound on the expected absolute value error of sampled TD under independent sampling. We also give a local-optimization interpretation of this descent property: each expected tabular TD update can be written as the solution of a trust-region subproblem for a linear model of the absolute Bellman error. Although we focus on the tabular case, this perspective may offer a starting point for new algorithms, including ones that use function approximation.

---


### 58. [Browser-Based Evaluation Can Overstate Gains in Web App Generation](https://arxiv.org/abs/2612.31761)

**<font color=#1a73e8>作者：</font>** Shrey Shah, Justin Wagle  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Browser agents can overstate the gains from reinforcement learning for web app generation. We scored 1512 apps from a 0.5B code model before and after six independent training runs. Correcting three executor errors reduced the estimated gain on the same tests from 0.048 to 0.014 on a 0-1 scale (difference 0.034, 95% CI [0.008,0.061]). The reduction was 0.015 ([-0.022,0.056]) on 40 new prompts and 0.016 ([0.0004,0.032]) on 120 additional prompts. The training reward used the same executor. Mean reward rose from 0.140 to 0.266 on 12 held-out prompts. Across 36 tasks requiring JavaScript, the share of apps with a script block fell from 96.8% to 40.0%. An independent executor and deterministic tests found no significant gain. We show how to detect the bias before training by testing evaluators on apps with known defects. After we removed all scripts from 29 working apps, the original executor passed 28 at a threshold of 0.5, the patched executor passed one, and WebGen-Bench passed six. We release the validation apps, evaluation harnesses, and training code.

---


### 59. [What Persists Across Directions? Shared Temporal Modeling for Event-Based Tiny Object Detection](https://arxiv.org/abs/2612.31763)

**<font color=#1a73e8>作者：</font>** Wuzhou Quan, Mingqiang Wei  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A distant drone can cross several pixels without triggering the same pixel in consecutive time bins. Yet a small region can remain active throughout the crossing, whichever way the drone flies. This local persistence offers a common cue for detecting tiny objects across motion directions. On EV-UAV, we freeze an encoder trained on all four motion directions, then train a linear classifier on events from one direction and test it on the other three. Temporal context improves transfer at both intermediate encoder stages, where a cell can capture repeated target activity while limiting background clutter. We use this shared cue to build AnisoLine, a sparse detector that identifies the events generated by tiny objects. A spatial filter captures local shape, while a temporal filter reads activity at a fixed location. Each additional time step requires just one weight matrix per block. With 153K parameters, AnisoLine-Tiny achieves 92.21% event IoU and detects 95.85% of target instances in 50 ms windows. On four Raspberry Pi 4B cores, the quantized model processes recordings at twice real time.

---


### 60. [OMEN: An Order-Modular Approach to Meta-Learned Bayesian Causal Discovery](https://arxiv.org/abs/2612.31767)

**<font color=#1a73e8>作者：</font>** Shrenik Zinage, Rosen Ting-Ying Yu, Faez Ahmed  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Discovering a unique causal structure from observational data is challenging due to both identifiability limits and the effects of finite data. Consequently, posteriors over directed acyclic graphs (DAGs) are often needed to represent uncertainty. Most existing Bayesian methods approximate this posterior for each new dataset, whereas meta-learning approaches train a network on simulated datasets to generate approximate posterior samples for a new dataset without refitting. Current amortized approaches that guarantee acyclic posterior samples, however, sample a variable ordering using a relaxation with no tractable density and choose edges independently of that ordering, so their samples cannot be assigned exact probabilities. The simulators used for training already draw a variable ordering before the graph, and, given the ordering, the posterior under an order-modular prior and a likelihood that decomposes over nodes factorizes over node placements. We build on this observation with OMEN (order-modular exact-likelihood network), a meta-learned posterior that places one node at a time and selects its parents from among the nodes already placed, assigning every sampled DAG, together with its ordering, an exact log-probability. Since the simulator's ordering comes at no cost, OMEN is trained on the exact joint likelihood of ordering and graph. On a benchmark whose posterior can be computed exactly, the samples of OMEN are the closest to it, with a total variation distance of 0.336 against 0.568 for BCNP and 0.606 for AVICI trained on the same datasets. On nonlinear data with 25 variables, OMEN attains the lowest mean Brier score of eight methods at every sample size, while sampling more than 15 times faster than the methods that approximate the posterior for each new dataset.

---


### 61. [Diffusion Generative Retrieval of Ordered Slates](https://arxiv.org/abs/2612.31790)

**<font color=#1a73e8>作者：</font>** Saeid Allahdadian  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In generative retrieval, the model memorizes the index in its own parameters. In this setting, the recommender stores the catalog in its weights and emits each item directly as a tuple of semantic ID tokens, without an inference time candidate pool. Diffusion is a natural decoder when the entries of a list are chosen jointly. Most earlier diffusion approaches in generative retrieval operate along the identifier levels of a single item and assemble the slate from separate decodes. Diffusion Generative Retrieval of Ordered Slates (DiffROS) transposes this axis. It denoises a canvas that holds the full slate, with a slot for every position. At each identifier level, DiffROS predicts every slot in parallel, conditioned on the request and on the lower levels of all slots. The standard offline objectives, however, are modular in expectation. They score each item separately and add those scores across the slate. Ranking items by their marginals, or separate contributions, therefore already maximizes these objectives. On shared first-level codes, DiffROS orders the two halves of the target better than a next item decoder read out by beam search, which recovers more of the target items. With duplicate handling in both decoders and a slate of one hundred, DiffROS with three repair rounds recovers more targets than the autoregressive decoder with a no-repeat mask, the strongest of four autoregressive decodings, at twelve forward passes rather than three hundred, while that decoder leads in the top ten. At matched capacity and with a slate of one hundred, when neither decoder prevents duplicates, we found that DiffROS recovers close to three times as many targets as an autoregressive slate decoder while its decoding depth remains constant in slate size, with three forward passes rather than three hundred.

---


### 62. [Preserving Plasticity in Continual Robot Learning from Pixels with Stiefel-Constrained Optimization](https://arxiv.org/abs/2612.31800)

**<font color=#1a73e8>作者：</font>** Saket Tiwari, Yao Qin  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> A robotic agent that continually learns new tasks from pixel-based inputs must maintain the plasticity of deep neural networks that process high-dimensional observations. We show that existing methods based on regularizing neural network parameters to mitigate loss of plasticity remain insufficient in continual visual-control settings. We show that changing the optimizer from AdamW to Skewon (Solonko et al., 2026) mitigates the loss of plasticity. The Skewon optimizer constrains the parameter matrices of the deep neural network to the Stiefel manifold, meaning their columns are orthonormal. Prior work in continual reinforcement learning encourages this property through regularization, whereas Skewon enforces it as a hard constraint. We demonstrate continual learning from images for up to 100 million frames on locomotion tasks using the proximal policy optimization algorithm and Skewon. We further demonstrate its efficacy in simulated manipulation tasks. We introduce a new optimizer, Gram-Skewon, which preserves pretrained weight Gram matrices. We apply Gram-Skewon to continual behavior cloning for real-world manipulation tasks using the SO-101 robotic arm and demonstrate that it outperforms AdamW. Gram-Skewon achieves a 62% success rate versus 37% for AdamW in the real-world task chain.

---


### 63. [FlowGMAE: Physics-Constrained Virtual Sensing for Anomaly Detection Beyond Sensor Coverage](https://arxiv.org/abs/2612.31805)

**<font color=#1a73e8>作者：</font>** Delaram Pirhayatifard  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Real-world flow networks are only partially observed. Sensors are typically installed on only a subset of edges, leaving much of the network without direct measurements. As a result, the network state is only partially known, and anomalous events outside sensor coverage can easily go undetected. We introduce FlowGMAE, a physics-constrained graph learning framework for learning virtual sensors on partially observed networks. We make three main contributions: (1) a physics-guided graph masked autoencoder operating on the full physical network, with incidence-aware message passing and adaptive masking; (2) a decoder in which conservation directly parameterizes the reconstruction space, analytically determining the constrained component of missing flow while learning only the remaining degrees of freedom; and (3) transferable virtual sensing that combines a time-series foundation model (TSFM) with graph learning for zero-shot transfer and anomaly detection beyond sensor coverage.
Experiments on physical flow networks show that FlowGMAE substantially improves flow reconstruction over diverse baselines, with particularly strong gains as the distance from observed sensors increases. Moreover, anomalies on unobserved edges remain detectable from the reconstructed flows, demonstrating the potential of virtual sensing to extend monitoring beyond the physical sensor network.

---


### 64. [Spectral-View Multiscale Fusion for Open-Set ECG Classification Using Only Known Classes](https://arxiv.org/abs/2612.31807)

**<font color=#1a73e8>作者：</font>** Dongchen Wu, Xidong Wu, Mingji Chen 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> An electrocardiogram (ECG) classifier may assign a familiar label to a pattern absent from its training set. We study how to reject such inputs using only known classes for training, model selection and threshold calibration. Our network partitions each lead into a retained Fourier reconstruction and its residual. Separate encoders capture the two signals, and an outer product models their feature interactions. We evaluate the network on four public ECG datasets and separate the effects of training from those of rejection. On a deduplicated CPSC2018 split with three classes held out, the full model achieved a macro-F1 of 68.61 $\pm$ 3.37% over three seeds, compared with 68.48 $\pm$ 4.03% for continued cross-entropy training. On identical checkpoints, OpenMax increased unknown recall from 24.86% to 33.69% over maximum softmax probability, while the false rejection rate for known records rose from 10.43% to 10.64%. On PTB-XL, with disjoint patient identifiers, macro-F1 averaged 60.77 $\pm$ 0.83% over ten seeds. The model detected only 17.20 $\pm$ 2.45% of held-out hypertrophy records. These results highlight the value of measuring unknown recall alongside aggregate F1 when evaluating open-set ECG classifiers.

---


### 65. [Pivot: Pathology Vision Ontology Text Alignment](https://arxiv.org/abs/2612.31811)

**<font color=#1a73e8>作者：</font>** Hanlin Long, Zhao Chen, Caleb Chen Cao 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Pathology images contain richer ontological structure than captions typically express, creating a semantic gap in pathology vision-language (VL) pretraining. We propose Pivot (Pathology Vision Ontology Text Alignment), which discovers image-relevant pathology ontologies and uses them as auxiliary alignment targets beyond the original image-caption pairs. Pivot uses standardized ontology entries with curated narrations, applies ontology-wise Beta-CDF quantile normalization to similarities from multiple pretrained pathology VL encoders, and performs calibrated cross-encoder aggregation for assignment. During pretraining, it preserves original image-caption pairs while adding retrieved narrations as separate text targets, avoiding caption rewriting or knowledge concatenation. Image-Ontology Contrastive (IOC) learning aligns images with multiple narrations; Visual Ontology Consistency (VOC) regularizes non-self image pairs sharing ontologies. Across matched Quilt-Net and KEP recipes, Pivot improves average weighted F1 by 0.09--0.11 and balanced accuracy by 0.09--0.10 on three zero-shot tasks. Scaled to 2.9M public pairs, Pivot-H records the highest average point estimates among the compared models on nine patch-level zero-shot tasks, with 0.73 weighted F1 and 0.76 balanced accuracy. With 223,169 public pairs, PivotP reaches 0.67 on both metrics, matching or exceeding models trained on over five times more data.

---


### 66. [The Effect of Data Ordering on Encoder Pre-Training](https://arxiv.org/abs/2612.31812)

**<font color=#1a73e8>作者：</font>** Yinghao Li, Ganyu Teng, Wei Ding  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> A fixed pre-training corpus can be shuffled across domains or presented one domain at a time. We study how this choice affects what an encoder retains from each domain and its downstream performance. We train encoders with the ModernBERT architecture at three sizes for one epoch over one multi-domain corpus, varying only the chunk order, at a constant learning rate after warmup. At all three sizes, blocked runs forget the earlier domains, whereas shuffled runs end near their lowest held-out loss on every domain. Chunk order changes the final loss far more than domain rebalancing does. Downstream, ending on code lowers scores on several general-language tasks, with fine-tuning and a frozen encoder. Ending on a task's own source domain brings small gains on some tasks. We then extend code-ending runs with two short equal-length tails, one of more code and one of shuffled data. The shuffled tail removes most of the rise in held-out loss and brings mean scores on the affected tasks close to or above the shuffle baseline, whereas the code tail does not. These results suggest that briefly revisiting a mix of domains at the end of training limits the cost of blocked pre-training.

---


### 67. [GIRO: Robust Reinforcement Learning with Generative Model Induced Uncertainty Set](https://arxiv.org/abs/2612.31814)

**<font color=#1a73e8>作者：</font>** Zilong Deng, Alvaro Velasquez, Shaofeng Zou  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Offline model-based reinforcement learning uses learned transition dynamics to generate training experience, but policies optimized against an estimated model may exploit its errors and fail under distribution shift. We introduce GIRO, a distributionally robust RL method that defines an uncertainty set of generative transition models through a training-loss budget. Because shared model parameters couple transitions across state-action pairs, the resulting set is generally non-rectangular, making robust policy evaluation challenging. GIRO alternates adversarial model updates with robust policy improvement. For robust policy evaluation, it uses a primal-only update that decreases policy value when the loss constraint is satisfied and reduces constraint violation otherwise. Under stated assumptions, we bound robust evaluation suboptimality and constraint violation and establish a stationarity guarantee for policy improvement. Across nine D4RL task-dataset combinations and eight test perturbations, GIRO attains the highest aggregate worst-case return and lowest aggregate across-perturbation variance among the compared methods.

---


### 68. [Near-Optimal Robust Learning of Halfspaces over the Hypercube](https://arxiv.org/abs/2612.31815)

**<font color=#1a73e8>作者：</font>** Ilias Diakonikolas, Giannis Iakovidis, Mingchen Ma  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We study the problem of learning halfspaces under the uniform distribution on the Boolean hypercube $\{\pm1\}^d$ in the presence of adversarial noise. In the agnostic model, we give a $poly(d,1/\epsilon)$ time algorithm with misclassification error $\widetilde{O}(opt)+\epsilon$, where $opt$ is the minimum error achievable by any halfspace. In the stronger nasty noise model, where an adversary can arbitrarily corrupt an $\eta$-fraction of the examples, including both the points and their labels, we give a $poly(d,1/\eta)$ time algorithm that learns the target halfspace to error $\widetilde{O}(\eta)$. The best previously known error guarantees achievable in fully polynomial time were $O(opt^c)+\epsilon$ and $O(\eta^c)+\epsilon$, respectively, for $c\approx 1/25$(Chandrasekaran et al., STOC 2026). In both models, our algorithms achieve the information-theoretically optimal dependence on the noise rate, up to logarithmic factors.
Our main technical contribution is a new algorithm for learning halfspaces with adversarial label noise that succeeds under a broader family of distributions on the hypercube. This generality allows us to handle nasty noise using standard filtering techniques from robust statistics. Our algorithm proceeds in a sequence of rounds. In each round, we minimize the hinge loss over the unclassified examples and use the resulting halfspace to classify a subset of the remaining domain. The main challenge is to choose this subset so that each round makes sufficient progress and contributes little to the overall error. We show how to do so using the spectrum of the second-moment matrix of the examples misclassified by the current halfspace.

---


### 69. [Recursive Self-Deterioration: When Coupled Learning Mechanisms Undermine Self-Improvement](https://arxiv.org/abs/2612.31822)

**<font color=#1a73e8>作者：</font>** Xinyi Liu, Yutong Hu, Yingchuan Zhang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Self-improving AI systems increasingly learn from their own outputs through several feedback mechanisms at once, such as artifacts that later rounds reuse and tasks the learner selects for itself. These mechanisms are usually built and ablated one at a time, yet each may improve or deteriorate a protected objective, and all are coupled through the same learner. We show that whether such a system improves or undergoes recursive self-deterioration (RSD), a decline caused by the recursion itself, is a joint property of its mechanisms, and we show how to estimate it largely from runs of each mechanism alone. Modeling each round as the joint evolution of the learner, an inherited defect, and the environment, we show that single-mechanism recursions do not determine the regime of the coupled one; what they miss is the contribution of paths through both mechanisms, which path decomposition identifies exactly and leave-one-out ablations do not reveal. When every route closes through the learner, the mechanisms share its correction budget, so coupling moves the boundary between improvement and deterioration. In linear recursions with reinforcing routes and the stated protected-readout conditions, the boundary is exact; under quadratic protected readouts, mechanisms that each improve the objective alone may deteriorate it together, possibly while the system's own evaluation still reports progress. Simulations agree with the predicted boundaries. In a learned self-training loop, separately identified responses agree closely with the combined response in the base configuration; under stronger coupling, local amplification and protected decline coexist in selected settings. In RoTTA, a factorial experiment finds that its two feedback routes together add about 21 percentage points of error beyond their separate effects.

---


### 70. [Lower Bounds on Layerwise Calibration Error in Post-Training Neural-Network Weight Quantization](https://arxiv.org/abs/2612.31837)

**<font color=#1a73e8>作者：</font>** Rayan Saab, Haoyu Zhang, Shihao Zhang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Post-training quantization (PTQ) reduces the memory and computational costs of pretrained neural networks by representing their weights at low precision. Numerous PTQ methods have been developed, often involving auxiliary variables, or additional parameters, determining quantization scales with various structures, as well as low-rank corrections. These auxiliary variables induce approximation classes of functions from which a PTQ algorithm selects. While theoretical analyses have established upper bounds on the calibration error for some of the associated PTQ methods, the optimality of such guarantees cannot be quantified without accompanying lower bounds. Indeed, without lower bounds, it is also difficult to compare the approximation power associated with different approximation classes. Thus, having such lower bounds would help design engineers assess the tradeoffs associated with including auxiliary variables. In this paper, we consider group scaling with per-channel scaling as a special case, low-rank scaling, additive low-rank corrections, and combinations of different scaling choices with additive correction. Our lower bounds make explicit the dependence on quantization bit-width, the number and structure of the additional parameters, and the geometry of the calibration data.

---


### 71. [R2-PolGS: High-Fidelity Polarimetric Splatting via Roughness-Guided Illumination and Residual-Progressive Densification](https://arxiv.org/abs/2612.31838)

**<font color=#1a73e8>作者：</font>** Ruihao Chen, Jiahao Luo, Zhou Liu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> 3D Gaussian Splatting (3DGS) has emerged as a powerful paradigm for novel view synthesis. However, recovering accurate shape on reflective surfaces remains challenging due to intricate light-surface interactions and the lack of geometric constraints. While polarimetric imaging provides physical cues for surface normal estimation, existing polarimetric 3DGS methods still face limitations. Their specular illumination model relies on idealized assumptions that ignore surface roughness, and their densification strategy fails to capture high-frequency details effectively. To overcome these limitations, we propose R2-PolGS, a polarimetric Gaussian splatting framework for high-fidelity reflective surface reconstruction. Specifically, we develop a Roughness-Guided Level-of-Detail Illumination (R-LOD) model that leverages mipmap environment maps to dynamically sample different LOD based on learned per-surfel roughness, thereby achieving appearance factorization. Furthermore, we introduce a polarized RPM Surfel densification strategy that incorporates Residual-driven densification, Progressive gradient thresholding, and Multi-level polarimetric guidance, enabling adaptive recovery of micro-geometry details. Extensive experiments on synthetic and real-world datasets demonstrate that our method achieves state-of-the-art rendering quality and notably narrows the geometric gap to implicit polarization reconstruction methods on reflective surfaces, in about 10 minutes of training.

---


### 72. [One-Step Generalization in Continuous Flows for Categorical Data](https://arxiv.org/abs/2612.31842)

**<font color=#1a73e8>作者：</font>** Manan Agarwal, Jinwoo Kim  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Flow matching regresses a velocity field onto a finite training set, and the minimizer of that objective transports noise exactly onto the training points. Trained models nonetheless generalize, and prior work has attributed this gap to three sources: the stochastic training target, the sampling dynamics, and the model. These explanations were developed on images, which lie near a low-dimensional, locally connected manifold. Flow matching has only recently been shown to be effective on categorical data such as text and protein sequences, which under a one-hot embedding lies on a finite set of isolated points, and it is unclear whether and why it generalizes there. We study this question on discrete supports such as permutations and bracket languages, analyzing flow matching along several key axes. We derive the optimal denoiser in closed form and show that the flow map it induces is a lookup table, sending every noise sample to one of the training points. A network regressed onto this optimal flow map still produces novel, valid samples in a single step, without integrating an ODE, so neither the stochastic target nor the sampler accounts for its generalization. Finally, at matched architecture and compute, we show that flow matching stops memorizing at up to 10x less data than masked diffusion and 100x less than autoregression.

---


### 73. [HistoDelta: Forecasting Serial Histology by Learning Only What Changes](https://arxiv.org/abs/2612.31846)

**<font color=#1a73e8>作者：</font>** Yu-Fan Lin, Chia-Yen Lee, Yixiang Wang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Pathologists cut serial sections for extra stains and deeper levels, yet each costly section stays unknown until it is cut and stained. A world model that forecasts, from the current section, how the next one changes could preview it before cutting. However, registered serial sections are scarce, which limits the training of such a model. Directly training an image generator on these few pairs raises two problems: (a) Adjacent sections share most of their structure, so a forecast that predicts no change still scores high on image similarity. (b) Designed for realism, the generators we test predict changes that are too large and off the true direction. Their unscaled single samples thus lie farther from the true section in feature space than the current section does. To address these problems, we propose HistoDelta, a world model that forecasts the change between sections in frozen pathology features. To make up for the scarce pairs, HistoDelta is first pretrained on 3D prostate volumes and then fine-tuned on the target dataset. For (a), we score each forecast by how much of the error of reusing the current section it removes. For (b), HistoDelta keeps the tokens of the current section and adds a learned change to each, initialized at zero. Trained on only 1% of the skin training patients (four patients per draw), HistoDelta has the lowest average error among the forecasters we trained on the same data. On held-out prostate biopsy volumes, it also beats reusing the current section at deeper intervals of 100-300 micrometers. Our code will be made publicly available.

---


### 74. [Hierarchical Gradient-Informed Reinforcement Learning for Scalable and Partially Observable Dynamic Resource Allocation](https://arxiv.org/abs/2612.31847)

**<font color=#1a73e8>作者：</font>** Yanchen Zhu, Qiongyan Wang, Songxin Lei 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Dynamic resource allocation problems (DRAPs) arise in critical domains such as transportation and energy management, and pose significant challenges in scalability and partial observability when formulated as large-scale multi-agent decision-making tasks. We propose \textbf{Hierarchical Gradient-Informed Reinforcement Learning (HGRL)}, a unified framework that integrates hierarchical multi-agent reinforcement learning with a Global Demand Inference Network (GDI-Net). HGRL decomposes DRAPs into multi-scale subproblems to enable scalable coordination across large environments, while GDI-Net mitigates partial observability by inferring global demand patterns and gradient-informed decision signals from local observations. By jointly structuring both agent coordination and decision signals, HGRL achieves robust performance across different MARL backbones. Experiments on synthetic and real-world traffic and crowd flow datasets demonstrate that HGRL consistently outperforms strong baselines, with substantial improvements in demand coverage and transportation efficiency, and maintains stable performance as the number of agents and environment scale increase.

---


### 75. [Representation Learning for Security Alert Classification and Bidirectional Retrieval](https://arxiv.org/abs/2612.31849)

**<font color=#1a73e8>作者：</font>** Joseph Casale, Gloria Hwoang  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Security Operations Centers (SOCs) triage large volumes of alerts generated by endpoint detection and response (EDR) systems. These alerts contain low-level artifacts such as command lines and process lineage, while the tickets written during investigation capture the analyst's reasoning and eventual verdict. We use 97,306 SOC tickets to train models for both alert classification and bidirectional retrieval between alerts and tickets. By jointly optimizing classification and contrastive learning, our dual-path model achieves 23.3% Top-1 alert-to-ticket retrieval accuracy, compared to 3.7% for an encoder trained on classification alone. In the reverse direction, the model achieves 62.9% Top-1 accuracy. We also train a separate classifier that uses retrieved tickets as evidence, achieving a malicious-class F1 of 80.72% and a PR-AUC of 0.854. In a blind case study, three SOC analysts rated the retrieved tickets 4.77 out of 5 for relevance and 4.63 out of 5 for investigative usefulness.

---


### 76. [UAV-RVOS: A Benchmark and Representation-Centric Adaptation for Online Aerial Referring Video Object Segmentation](https://arxiv.org/abs/2612.31850)

**<font color=#1a73e8>作者：</font>** Kai Ye, Guangyue Meng, Jianghang Lin 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Online Referring Video Object Segmentation (Online RVOS) aims to segment language-specified targets as video frames arrive, using only current and past visual observations. However, existing RVOS benchmarks provide limited coverage of real-world low altitude UAV videos, where small targets, visually similar instances, and changing aerial viewpoints challenge language-guided segmentation. To investigate this setting, we introduce UAV-RVOS, a benchmark comprising 671 real-world UAV videos, 1,899 video-text-mask pairs, and 93,178 uniquely annotated sampled frames with human-written referring expressions. The same domain characteristics that make aerial RVOS challenging also complicate the adaptation of pretrained video segmentation models. In particular, substantial differences from conventional videos, coupled with limited domain-specific supervision, call for an effective and parameter-efficient adaptation strategy. To address this challenge, we propose AeroFuse, a representation-centric adaptation framework built upon frozen SAM3. Specifically, AeroFuse adapts the language-conditioned multi-scale visual representations in SAM3's detection pathway through spatial token-level language interaction and expression-level, scale-specific feature modulation, while retaining the pretrained segmentation and online tracking mechanisms. With approximately 1.25M additional parameters in the full video inference model, AeroFuse achieves the best overall performance among the evaluated methods on UAV-RVOS while maintaining competitive results on established RVOS benchmarks.

---


### 77. [RAD-V2: Is Task-Specific Training Necessary for Any-Shot Multimodal 2D/3D Anomaly Detection?](https://arxiv.org/abs/2612.31859)

**<font color=#1a73e8>作者：</font>** Zijun Long, Yixiao Liu, Xingwu Zhang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Can unsupervised anomaly detection and localization span 2D/3D inputs, products, and zero to many normal references without task-specific training? Mainstream detectors encode normality in trained weights, so new products or references require costly retraining that can degrade earlier products. We show that reconstruction-based training also faces an intrinsic fidelity-stability tension, which direct comparison with stored normal features avoids. Yet this training-free route has been limited by two factors, normal coverage and local correspondence. Extending Retrieval-based Anomaly Detection (RAD), RAD-V2 targets both and is, to our knowledge, the first training-free framework unifying multimodal 2D/3D inspection with cross-category any-shot adaptation. It pools cross-category references in a structured memory, selects compatible objects by context-guided retrieval, localizes defects via multi-layer nearest-patch scoring, and adds target references without weight updates. Surface-normal maps, derived from RGB-D or rendered from registered point clouds, naturally extend this frozen 2D core without 3D-specific backbones. RAD-V2 gains up to 10.9% absolute pixel average precision over Dinomaly in multi-class 2D inspection and 14.9% with one target reference, and exceeds CFM by 10.9% image AUROC on Eyecandies and MC3D-AD by 10.2% object AUROC on Anomaly-ShapeNet under unified evaluation. It thus replaces task-specific retraining with fast, forgetting-free memory updates across products and modalities.

---


### 78. [Separating Interception from Adaptation in Bayesian-Optimization Initialization Curves: An Exact Finite-Pool Baseline](https://arxiv.org/abs/2612.31860)

**<font color=#1a73e8>作者：</font>** Changsu Jeong  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Recent finite-grid experiments show that the total number of evaluations needed by Bayesian optimization can be U-shaped in the size of its random initial batch. Such a curve mixes two effects: the batch can directly contain the target or points that a later search would query, and it can change the fitted surrogate and hence the later path. We specialize a classical finite-population law into an exact order-preserving null that isolates the first effect. For a pool of N points, a unique target at rank r in an initial-batch-independent order, and a uniform size-n batch charged in full, the post-batch number of unselected predecessors is hypergeometric. The resulting expected total cost has constant nonnegative second difference 2(r-1)/[N(N-1)], so even a nonadaptive order can produce a U-shape. The family is nevertheless sharply constrained by a rank-equivalent consistency diagnostic and an early-minimum depth bound. Taking three approximate aggregates reported in recent work as point estimates, and throughout a declared nearest-display sensitivity envelope, the observed decrease exceeds the null's depth ceiling under its sampling and cost assumptions. This means at least one null assumption fails, without identifying why. We then pair frozen replay with refitted GP-UCB on deterministic finite grids and measure the adaptive residual under matched initial batches. On a matched-width two-dimensional centered objective, refitted mean total cost falls from 14.000 to 11.813 at batch size four while the exact frozen mean rises to 16.691; the paired residual is -4.753 evaluations. The result is a null model and diagnostic, not a universal initialization rule.

---


### 79. [A Universal Sweep-Ratio Ceiling for Activation Patching: Cache-Replay Restoration and Circuit Discovery in Persistent Computational Graphs](https://arxiv.org/abs/2612.31863)

**<font color=#1a73e8>作者：</font>** Abdallah Khemais  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Activation patching localizes which computations in a neural network cause its behaviour, but a real study sweeps $K$ sites, and tape-based frameworks pay a full forward pass per site. On NeuroDSL's persistent computational graph, a single patch already costs only its downstream subgraph; we eliminate a second, avoidable cost, restoring the corrupted baseline between sites, via cache replay instead of recomputation. Does patching become cheap enough with depth that an exhaustive sweep scales into a fast alternative to approximate methods such as AtP*? We answer with a theorem: the aggregate speedup of an exhaustive per-node sweep is sandwiched by exact bounds, holding at every finite depth for every cost-by-depth profile, converging to exactly $2\times$ whenever no layer asymptotically dominates the network's cost, strengthening a companion study's depth-uniform-only result; when that fails, the bounds converge to an exactly computable $8/3$. This ceiling rules out scale or architecture alone as a route to closing the ACDC/AtP* fidelity-cost gap.
We confirm both halves empirically: cache-replay restoration cuts sweep cost by $36.1\%$ on an 8-layer CPU model, rising to $37$--$39\%$ at GPU scale (up to $\sim$1.82B parameters) once two confounds are diagnosed and removed. Cross-validated against PyTorch on identical weights (parity $1.23\times10^{-6}$), the single-patch advantage is a depth-dependent crossover matching the theorem's prediction. Applied to a model trained on the induction task, the same search recovers attention heads reaching $99.94\%$ of the causal effect. Finally, a grafted layer reaches lower loss than an equal-budget control in a single run (an observation, not a seeded claim, since a three-seed test here shows such comparisons can invert sign), while three pre-registered criteria for causal-diagnosis-directed graft placement all fail.

---


### 80. [Finite-Time Hessian Sketching Below the Effective-Dimension Threshold](https://arxiv.org/abs/2612.31865)

**<font color=#1a73e8>作者：</font>** Nischal Subedi, Iryna Snahoshchenko, Peng Zhao  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Distributed Hessian sketching gives each worker only a small sketched matrix. Averaging the workers' Newton directions reduces random error, but not the bias that all small sketches share. Positive-shift debiasing requires the sketch size $m$ to exceed the effective dimension of the Hessian; we study memory-capped workers with smaller $m$. We show that no stable sketched inverse with a positive or negative shift recovers the mean Newton direction when $m$ is below a smaller threshold that we call the fold. This holds for any number of workers once the gradient has components on two distinct Hessian eigenvalues. We introduce finite-time Hessian sketching (FT): each worker runs a negatively shifted gradient flow on its sketched quadratic and stops it at a finite time, which keeps the worker operator positive semidefinite even when the shifted sketched Hessian is indefinite. Our main result assumes Gaussian sketches in the proportional limit, weak regularization and a Hessian with a few large eigenvalues above a tail of high effective rank. Let $\zeta$ be the ratio of the sketched-tail spread to the smallest large eigenvalue. When the large eigenvalues and the gradient's weights on them stay in fixed proportion, every stable shifted inverse keeps a mean-direction loss of at least order $\zeta^2$, whereas FT with explicit parameters reaches $O(\zeta^4\log^2(1/\zeta))$ under conditions on the tail spread. Below the fold, FT has a smaller mean-direction loss than every stable shifted inverse for any gradient with weight on two or more eigenvalues in the limit. Averaging $q$ workers of a fixed policy reduces the remaining variance at rate $1/q$, which gives contraction bounds on quadratics with no condition on the sketch size. Experiments confirm the predicted response matching and worker crossover and show fewer outer iterations on synthetic and real-data problems with small local sketches.

---


### 81. [Interpretable Phenotype Discovery Using Temporal Risk-Aware Clustering](https://arxiv.org/abs/2612.31875)

**<font color=#1a73e8>作者：</font>** Asal Roudbari, Pascal Van Hentenryck, Reza Zandehshahvar  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Longitudinal clinical cohorts contain heterogeneous progression patterns that are obscured by coarse diagnostic labels. Discovering these latent progression phenotypes requires models that distinguish patients not only by their outcomes, but also by how their clinical trajectories evolve. This paper proposes TRACE, an interpretable temporal phenotyping method that enables the learning of outcome-informed progression phenotypes from longitudinal trajectories. TRACE combines a trajectory- and outcome-aware contrastive objective with a probabilistic predictive phenotype layer, encouraging phenotypes to capture progression structure while remaining predictive of diagnostic state. A dual-attention mechanism further supports interpretation by identifying the visits and clinical variables most associated with each phenotype assignment. TRACE is evaluated on the Alzheimer's Disease Neuroimaging Initiative (ADNI) cohort for cognitive disease modeling, showing improved performance in both diagnostic prediction and phenotype discovery compared with other temporal phenotyping baselines. Finally, by allowing the number of phenotypes to exceed the diagnostic labels, TRACE enables discovering additional progression patterns that are not captured by labels defined a priori.

---


### 82. [Transferring Interpretable Arithmetic Skeletons Across Scientific Equations](https://arxiv.org/abs/2612.31876)

**<font color=#1a73e8>作者：</font>** Boyan Liu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Compact scientific approximators require architectures that capture how variables interact. We present a source-to-target framework that transfers interaction structures across scientific domains as a reusable finite bank of sparse neural architectures. Inspired by Kolmogorov-Arnold superposition, the framework represents multivariable interactions through sums and products connected by learnable unary functions. The architecture bank is constructed entirely from equations in other domains, without accessing the formula, samples or distribution of the target function. Its structures are then frozen, while unary functions are trained on target observations and validation selects an architecture. We introduce KS-inspired Interaction Envelope Synthesis (KS-IES), a clustering-and-merging constructor, and adapt three established structural methods as alternative constructors within the same framework. Experiments cover 80 equations across four held-out scientific domains and ten physics-informed partial differential equation problems. On the cross-domain benchmark, KS-IES achieves aggregate normalized test error of 9.949e9, compared with 2.157e-7 for the baseline, using mean selected trainable parameter counts of 205.01 and 28,013.80, respectively. On the differential equation benchmark, its aggregate error is 37.40 times lower and its mean parameter count is 139.18 times smaller than the same baseline. These results demonstrate that interaction structures learned from other scientific domains can support accurate, parameter-efficient approximation with an explicit arithmetic organization.

---


### 83. [ThermoShift: Cooling Prediction and One-Step Policy Evaluation under Distribution Shift](https://arxiv.org/abs/2612.31877)

**<font color=#1a73e8>作者：</font>** Soumyadip Sarkar  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Building-control logs couple imperfect observations to actions that alter subsequent temperatures. This dependence complicates both prediction under changing conditions and evaluation of alternative actions. We present ThermoShift, a synthetic benchmark that combines hourly single-zone cooling trajectories with recorded action probabilities and matched one-step outcomes for three cooling levels. A resistance--capacitance model supplies an exact constant-forcing transition, while separate weather and sensor scenarios create distribution shifts across disjoint building groups. The matched outcomes define an oracle for policy evaluation at states visited by the logger. We derive thermal contraction and action-ordering properties, finite-horizon fault rates, and the conditions for importance-weighted estimation of this target. Experiments use 30 datasets of one million decisions each spanning five seeds, three exploration levels, and two logging modes. Gradient boosting achieves ordinary-test temperature MAE of 0.271$^\circ$C, increasing to 1.766$^\circ$C under sensor shift. Ridge has lower heatwave MAE than gradient boosting, 0.355$^\circ$C versus 0.619$^\circ$C. At the default exploration level, mean absolute IPS errors are 0.0021, 0.0280, and 0.0122 reward units on the ordinary, heatwave, and sensor tests, respectively. Eighteen timing trials include ten-million-decision generation with a median of 16.46 seconds and 2.000 GB of output in the measured environment. These results establish a reproducible setting for examining prediction robustness and one-step evaluation with known simulator outcomes.

---


### 84. [Does Knowledge Distillation Preserve Explanation Faithfulness? A Capacity-Controlled Deletion-Based Audit on Two Intrusion-Detection Datasets](https://arxiv.org/abs/2612.31878)

**<font color=#1a73e8>作者：</font>** Hassan Farooq  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Knowledge distillation compresses a large teacher model into a small student, and a recent line of work claims the distilled student "retains the key feature attributions" of the teacher, usually shown only by SHAP ranking agreement rather than by whether the student's explanation is faithful to the student's own decisions. We test the stronger property with a deletion-based faithfulness test run independently on three models: a teacher, its distilled student, and a capacity-matched control of the student's exact size trained on hard labels with no distillation. The control separates the effect of distillation from the effect of the student simply being smaller. The test removes each model's own top-ranked features and measures its own log-odds drop, so a confident model is not mechanically pinned to zero. On two real intrusion-detection datasets (N-BaIoT, about 856k pooled rows; CIC-IDS2023, about 500k sampled rows), with 3,000 real attack instances each and paired Wilcoxon tests, the naive teacher-vs-student comparison is unreliable: the student is more faithful on N-BaIoT but the teacher is more faithful on CIC-IDS2023, a direct contradiction. The capacity-matched comparison is consistent: the distilled student is significantly more faithful than the equal-size non-distilled model on both datasets (1.44x higher mean logit drop, p about 1e-177; 3.08x higher, p = 1.3e-12), while the pure capacity effect flips direction between datasets. A naive teacher-vs-student faithfulness comparison is dataset-dependent and should not stand alone; once capacity is controlled, distillation has a real, replicating effect that makes the student's explanations more faithful. We also report that on CIC-IDS2023 both small models sit near the measurement floor, so that leg of the replication is significant but small in absolute terms.

---


### 85. [Watch this Space: Benchmarking Security Tools for AI Model Integration](https://arxiv.org/abs/2612.31881)

**<font color=#1a73e8>作者：</font>** Xiang Guo, Timothée Riom, Shawn Rasheed 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Integrating models distributed through platforms such as Hugging Face into AI applications is an important part of the AI software supply chain. Following Hugging Face terminology, we call such an application a space. A space combines application code, a model artifact, and the libraries that load and deserialize the model. Each component exposes its own attack surface, and interactions be- tween components create additional attack surfaces. The presence of a vulnerable component alone does not show that a vulnera- bility is exploitable. This paper evaluates how effectively existing security tools assess whether vulnerabilities are exploitable when these components interact. We evaluate 11 security tools and a baseline personal-data detector on spaces covering 96 CVEs, 40 loading libraries, and 13 model formats. We evaluate the tools on two complementary benchmarks. The exploitability benchmark contains spaces with exploitable vulnera- bilities, each accompanied by a proof-of-exploitability (PoE) witness test, and supports the measurement of recall. The non-exploitability benchmark contains corresponding negative instances that retain the vulnerable dependencies but do not exhibit the specified impact with their supplied inputs and application configurations. Each is accompanied by a proof-of-non-exploitability (PoNE) test. These tests assess fixed instances rather than establishing application safety for every possible input. Together, the benchmarks support the measurement of precision. The results reveal a trade-off: tools with high recall frequently flag negative instances, while tools with high precision miss many instances with demonstrated exploita- tion. Our evaluation provides a foundation for assessing how well security tools account for context-dependent exploitability in AI applications.

---


### 86. [GLIM: Towards Generalizable Learning Representation for MILP](https://arxiv.org/abs/2612.31906)

**<font color=#1a73e8>作者：</font>** Tianxing Yang, Bingzhang Yan, Hua Xu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Mixed-Integer Linear Programs (MILPs) underpin a wide range of combinatorial optimization applications, and there has been many works in the field of MILPs based on machine learning. However, existing learning-based approaches often struggle to generalize beyond narrow training distributions or specific tasks. In this paper, we introduce GLIM (Generalizable Learning Representation for MILPs), a general-purpose embedding model designed to unify learning across diverse MILP classes and downstream tasks. GLIM is trained on a large corpus of roughly 78,000 instances spanning 2,000 problem classes. Motivated by the observation that problem type and problem scale are orthogonal factors whose interaction drives empirical difficulty, GLIM learns a joint representation that disentangles type, scale, and solving complexity. Each instance is encoded as a bipartite graph and processed by a hybrid architecture that couples GNN modules with Perceiver-like blocks. We evaluate GLIM on two representative MILP tasks to probe representation quality: (i) MILP Instance Retrieval and (ii) MILP Solver Hyperparameter Prediction. Across in-distribution and distribution-shifted settings, including real-world MIPLIB benchmarks, GLIM outperforms strong baselines in most cases and exhibits robust transfer to new classes and sizes. These results indicate that a single, disentangled embedding can serve as a reusable backbone for MILP tasks, enabling broader generalization than task- or class-specific learned components.

---


### 87. [Spatial Heterogeneity That Matters: An Application-Oriented Benchmark for Mobile Traffic Modeling](https://arxiv.org/abs/2612.31914)

**<font color=#1a73e8>作者：</font>** Shiyuan Zhang, Can Rong, Hongyang Du  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Mobile traffic modeling is important for understanding spatial urban functions and corresponding human activity patterns, particularly the spatial heterogeneity. But it can be ignored by evaluations focusing on citywide error-based metrics aggregated across spatial and temporal dimensions, and capturing aggregate scale alone does not establish usefulness for region-level network management and planning within cities. To support these practical applications, we introduce NetSpace-Bench, an application-oriented benchmark that identifies modeling weaknesses of existing methods and guides the further direction by jointly evaluating modeling quality, especially the spatial context-related heterogeneity and decision utility. We achieve these through spatial reference and dispersion checks, five complementary evaluation perspectives, and five operational decision tasks. Specifically, our evaluation across 12 models and three cities reveals that 15 of 24 eligible main generation runs retain less than 5% of observed region-mean dispersion and 19 yield energy policies approximately no better than inaction. These findings motivate explicit evaluation of spatial heterogeneity for practical applications, and the operational value of controllability through spatial context remains an open question.

---


### 88. [Does One Model Rule Them All? Energy vs. Quality in Image Generation Models](https://arxiv.org/abs/2612.31924)

**<font color=#1a73e8>作者：</font>** Md. Masud Mazumder, Vahab Khoshdel, Shaiful Chowdhury  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Image generation models are usually chosen for their output quality, while their energy consumption is rarely reported and often approximated by proxies such as floating-point operations (FLOPs). Even measured values depend on how they are obtained. It therefore remains unclear whether such proxies reflect energy, how energy trades off against quality across models, and whether these comparisons hold under different measurement choices. In this paper, we conduct a controlled experiment on five image generation models from three families (AE, VAE, DCGAN, WGAN-GP, and DDPM), measuring training and inference energy with two tools under two training budgets (a fixed number of epochs and a quality target), and compare the models by quality per joule (QpJ). We find that energy differs most between networks, while the training paradigm adjusts it within a shared network. Parameter counts fail to rank the models by energy, and FLOPs rank them correctly but overstate the differences, whereas training time tracks energy on the same hardware. DCGAN achieves the highest QpJ in every setting, whereas DDPM, despite the best output quality, has up to 18$\times$ lower QpJ. The order of the others depends on the training budget and on which phases are counted. We recommend reporting energy with its measurement tool, the phases it covers, and the training budget, and choosing the least energy-intensive model that meets the required quality.

---


### 89. [GaussianTryOn: 2D Gaussian Splatting for Image-Based Virtual Try-On](https://arxiv.org/abs/2612.31930)

**<font color=#1a73e8>作者：</font>** Xiangyu Mu, Haijun Zhang, Dongliang Zhou 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Image-based virtual try-on (VTON) aims to synthesize a realistic image of a person wearing a target garment while faithfully preserving garment appearance and person identity. Existing methods mainly follow either warping-based or diffusion-based paradigms. Warping-based methods are highly sensitive to geometric misalignment, often producing artifacts around garment boundaries. In contrast, diffusion-based methods rely on computationally expensive iterative denoising and tend to lose fine-grained garment details due to latent-space generation. To address these limitations, we propose GaussianTryOn, a geometry-scaffolded render-and-refine framework that introduces 2D Gaussian splatting into image-based virtual try-on. Specifically, a coarse geometric scaffold first establishes explicit spatial correspondence, after which a progressive Gaussian rendering module accurately restores garment structures and textures. Subsequently, a lightweight region-gated refiner removes rendering artifacts and enhances local details, while multi-region supervision enables region-specific optimization. On VITON-HD and DressCode, GaussianTryOn is competitive with state-of-the-art methods and faster than diffusion-based approaches. Code is available at this https URL

---


### 90. [Prelude: AI Scaffolding for High-Stakes Workplace Conversations](https://arxiv.org/abs/2612.31931)

**<font color=#1a73e8>作者：</font>** Yuxin Li, Xian Li, Hang Jiang  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> High-stakes workplace conversations require both knowledge of communication strategies and practice applying them. We present Prelude, a system that guides learners through four preparation steps before they practice a workplace conversation by voice with an AI partner. At each step, the AI coach checks the learner's answer against criteria drawn from Crucial Conversations and asks for revisions when needed. In a between-subjects study (N = 24), we compared AI-guided preparation with a self-guided worksheet covering the same content. Both groups used the same learning materials, roleplay scenarios, and feedback procedures. Guided participants scored significantly higher on a new scenario completed without additional preparation (16.08 vs. 12.75 out of 20, p = .027). Analysis of 48 transcripts revealed three patterns. Guided participants often asked about a colleague's difficulties without explaining their own. On the prepared scenario, the groups differed most at the lower end of the score distribution. In the new scenario, ten of twelve guided participants used strategies they had practiced. Several combined an observation, a tentative interpretation, and a question in their first turn. These findings show how AI-guided preparation tasks shape what learners practice, where scaffolding raises the floor of conversational performance, and how learners transfer a practiced opening to a new situation.

---


### 91. [Interpretable Multi-Expert Ordinal Learning for Eggshell Translucency Assessment](https://arxiv.org/abs/2612.31935)

**<font color=#1a73e8>作者：</font>** Bishal Adhikari, Emma Lovell, Leticia Orellana 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Eggshell translucency is an important indicator of egg quality and highly translucent eggs have been associated with reduced hatchability, increased bacterial penetration, and lower consumer acceptance. In practice, translucency is evaluated using images or direct observation of candled eggs, where experts assign eggs to a small number of ordinal categories. However, translucency varies continuously across eggs, and different experts often apply grading boundaries differently, leading to inconsistent assessments. As a result, it remains unclear whether observed disagreement reflects true differences among eggs or differences in how experts interpret the grading scale. To improve the consistency and interpretability of eggshell translucency assessment, we propose an interpretable, multi-expert framework that combines self-supervised visual feature learning with ordinal classification. A BYOL-ConvNeXt encoder first learns visual representations without translucency labels, after which an ordinal model estimates the underlying translucency score and applies expert-specific thresholds to predict each expert's grade. The model was developed from images of 2,878 candled broiler eggs. Across 8,607 expert ratings, the proposed model achieved an out-of-fold accuracy of 77.8% and a negative loglikelihood of 0.580. The learned grading thresholds revealed that experts generally evaluated eggs along the same underlying translucency spectrum but differed in where they placed the boundaries between grading categories. The proposed framework achieved competitive predictive performance while preserving interpretability, providing a transparent approach for automated translucency assessment and supporting more consistent and standardized grading practices.

---


### 92. [Complementary Measurement Knowledge for Label-Efficient Cross-Hospital Adaptation of ECG Classifiers](https://arxiv.org/abs/2612.31938)

**<font color=#1a73e8>作者：</font>** Pengyao Xu, Guochao Sun, Chong Di 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Deployed 12-lead electrocardiogram classifiers often lose sensitivity at new hospitals, where local labels are scarce and alerts for each finding must stay within a false-alarm budget. Fine-tuning, semi-supervised learning, and active selection leave a large gap, especially for rare findings. Automatic physiological measurements, such as heart rate, beat prematurity, and QRS amplitude, require no labels and reflect clinical diagnostic criteria, but their mapping to findings must be learned from labels. A controlled comparison shows that where to learn this mapping depends on the finding and the hospital: source learning is better for findings with few local positives, and local learning where the measurement-label relationship differs across hospitals. We therefore propose complementary measurement adaptation, which averages two measurement-based scores: a locally learned score that combines network outputs with measurements, and a source-borrowed score from a source-trained measurement model, recalibrated with a few local coefficients. Experiments covered six electrocardiogram sources from Europe, China, and the United States and seven source models of three architectures. On three development hospitals, the method improved macro sensitivity by 9.0-11.0 percentage points over full fine-tuning (9.1-10.6 when every method met the same false-alarm budget) and 7.8-8.9 points over the strongest conventional baseline, with comparable actual false alarms. On two independent cohorts evaluated after method locking, gains over full fine-tuning were 12.1 and 3.4 points, and gains persisted under reverse transfer. Combining source and local measurement knowledge thus offers an inspectable route to label-efficient cross-hospital electrocardiogram adaptation.

---


### 93. [StrandLift: Real-Time Hair Simulation with Sparse Neural Prediction and Contact Correction](https://arxiv.org/abs/2612.31944)

**<font color=#1a73e8>作者：</font>** Mohamad Mohebifar  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A hair simulator can predict motion at a few sites along each strand, but the curve reconstructed between sites can pass through the body. We study where to correct these contacts in StrandLift, a recurrent model with 18,608 parameters that predicts displacement residuals at eight sites on each of 120,000 strands. On four development clips, one correction of the reconstructed output reduced the count of point samples more than 2 mm inside the body from 589,063 to 22,115. Correcting all 23 movable points during simulation left 1,529 such samples but reduced throughput from 1,091 to 619 updates/s. On two rapid motions applied to two characters, adding a facial contact surface to both the eight-site update and the output reduced crossings deeper than 4 mm in a head-relative front region from 116,443 to zero. A separate rotation-dependent adjustment reduced mean position error against a rod simulation from 30.69 to 26.71 mm. Combining the changes gave two such crossings and 26.80 mm error at 1,252 updates/s on an RTX 4090, including dense GPU output. Most of the improvement on high-acceleration frames occurred during running. Total hair travel fell from 87.0% to 83.3% of reference travel.

---


### 94. [Demystifying Cross-Domain Policy Adaptation with World Models](https://arxiv.org/abs/2612.31964)

**<font color=#1a73e8>作者：</font>** Chenyang Cao, Yifan Ruan, Ali Pesaranghader 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Cross-domain policy adaptation seeks to reuse source-domain knowledge under dynamics shifts with limited target-domain interaction. Model-based methods address this problem by adapting source-pretrained world models, but we find that their apparent sample-efficiency advantage partly arises from value transfer: model-based methods often retain source-trained value functions, while model-free baselines learn critics from scratch. When we give model-free baselines the same source-trained critic, they initially adapt faster than their Dyna-style model-based counterparts. Our further analysis shows that dynamics ensembles and prior-guided data collection jointly improve Dyna-style adaptation, allowing it to outperform the model-free baseline on average. Guided by these findings, we propose DomainADEPT, which improves model-based planning with two mechanisms: a dynamics ensemble that increases model accuracy, and ''tethered'' fine-tuning of the proposal policy that limits policy drift during data collection. Across four contact-rich manipulation tasks and one locomotion task, all requiring cross-domain transfer, DomainADEPT achieves the highest average final performance among the evaluated methods under matched target-domain interaction budgets, improving average success by 25 percentage points over the strongest baseline. In sim-to-real experiments on two manipulation tasks, DomainADEPT reaches 90-100% success after 50 real-world episodes, compared with 50-65% from the closest prior work.

---


### 95. [Organizational AGI: From Autonomous Agents to Self-Evolving Organizations](https://arxiv.org/abs/2612.31967)

**<font color=#1a73e8>作者：</font>** Cheng Yang, Youjin Wang, Kun Liu 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Human civilization achieves major breakthroughs in science, engineering, and global commerce not through isolated individuals, but through lasting organizations whose clear roles, shared memory, and operating rules outlive any single member. By contrast, modern AI research still concentrates capability inside standalone foundation models or wires prompted agents into temporary chat pipelines with fixed roles. While effective on short tasks, static pipelines break down over long horizons: context disappears across sessions, unchecked edits to shared files or databases trigger cascading errors, and replacing one agent erases unwritten teamwork habits. Bridging organization-centered multi-agent design with foundation models, this paper formulates Organizational AGI, shifting the target of general intelligence from a single model to a persistent, self-evolving agent organization that adapts its roles, communication structure, shared memory, and collaboration rules under strict safety controls. We formalize five organizational work levels, a two-axis maturity framework separating organizational autonomy from operational assurance, a four-module reference architecture covering collective cognition, environment execution, organization coordination, and safety governance, and a cost-benefit self-evolution objective ensuring structural updates earn back communication and human review costs. Quantitative analysis across 210 agent architectures and benchmarks shows that adapting communication structures, updating coordination code from past runs, and storing shared collaboration rules help teams outperform fixed pipelines and retain performance when agents are replaced. Even so, sharp accuracy drops on complex enterprise tasks and multi-year simulations show that building reliable long-lived agent organizations remains a major open challenge.

---


### 96. [Brawl Lab: From Imitation to Reinforcement Learning](https://arxiv.org/abs/2612.31968)

**<font color=#1a73e8>作者：</font>** Sagar Chethan Kumar, Rohith Kanathur  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> How far can a fighting-game agent get by imitating an expert? What does it gain by learning from its own games? We trained a neural network to copy Chosen, the strongest built-in bot in the platform fighting game Brawlhalla. After four hours of training on 32,417 games, it predicted Chosen's button presses correctly 91% of the time on unseen games, but only 48% when Chosen changed buttons. It won just 2 of 300 games against the three hardest bots. We then let the same network learn from 4,096 games with Proximal Policy Optimization (PPO). Against the three hardest bots it won 290 of 300 games, including 96 of 100 against Chosen. In those same games, the share of active time it spent in states Chosen rarely visited fell from 13.0% to 6.5%. To our knowledge, this is the first learned Brawlhalla agent to reliably beat Chosen. We continued training against earlier versions of the policy for 1,024 games of self-play. The final policy won 72 of 100 games against its own version from halfway through self-play, but showed no clear gain against the built-in bots. Imitation was enough to beat the easier bots, but high accuracy on the expert's games was a poor guide to how well the agent would play on its own.

---


### 97. [One-Shot Separation Theorems](https://arxiv.org/abs/2612.31976)

**<font color=#1a73e8>作者：</font>** Bogdan Grechuk, Alexander N. Gorban, Evgeny M. Mirkes 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Modern AI models are routinely tasked to classify inputs from just a handful of labeled examples or none at all. However, a theoretical justification of why a model could be expected to solve such tasks is not yet available. We argue that a possible mechanism explaining the phenomenon is that in appropriately high dimensions, many random points could in fact be linearly separable by hyperplanes that depend only on the point being separated from the rest. To formally assess the plausibility of this intuition we introduce a framework of one-shot separability and show that its exponential version is necessary and sufficient for linear separability of exponentially many i.i.d. samples. We establish it for arbitrary product distributions with non-negative components, for products of log-concave distributions with an explicit universal constant and an explicit distribution-agnostic formula for separating hyperplanes, and, via the recent resolution of Bourgain's hyperplane conjecture by Klartag and Lehec, for general log-concave distributions. We also show that one-shot separability is learnable by deep neural networks with explicit generalization bounds, yet, in the distribution-free setting, learning separation of exponentially many points requires exponentially many training points. If, however, one knows that the underlying data distribution is a product of isotropic log-concave distributions, a simple universal closed-form formula is given here that ensures separation of exponentially many points with high probability. The theory explains why and when zero-shot learning works and when it does not, and paves the way for better understanding of its capabilities and limitations.

---


### 98. [Beyond Magnitude: Interpretable Descriptors of Cybersickness-Related Visual Motion in VR](https://arxiv.org/abs/2612.31982)

**<font color=#1a73e8>作者：</font>** Mahfujur Rahman, Isayas Berhe Adhanom  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Cybersickness remains a persistent barrier to virtual reality (VR). Because it is driven largely by visual motion in the absence of corresponding vestibular motion, identifying which properties of visual motion relate to discomfort is central to addressing it. Existing computational approaches either offer limited interpretability about which motion structures drive discomfort, or rely on dataset-specific representations that may not transfer across applications. We introduce a physically interpretable framework based on Helmholtz-Hodge decomposition (HHD) of dense optical flow, complemented by a directional flow coherence descriptor, that characterizes translation and rotation-related motion structure directly from rendered VR video without head tracking, pose data, or added instrumentation. Dense optical flow for these analyses was estimated using a pretrained SEA-RAFT-M neural model. Applying the framework to continuous VR navigation from 17 participants with linear mixed-effects models, we find that magnitude energy and all three structure descriptors are positively associated with discomfort both separately and after adjusting for time in VR. Jointly, the descriptors improve model fit beyond a time-plus-magnitude baseline: gradient energy showed the clearest unique association with discomfort, whereas solenoidal energy and directional coherence provided limited independent evidence after accounting for overlapping predictors and multiple comparisons. These findings suggest that the spatial organization of visual motion provides complementary information about cybersickness beyond overall motion magnitude.

---


### 99. [Robust Federated Learning under Byzantine Attacks in Automotive Semantic Segmentation](https://arxiv.org/abs/2612.31991)

**<font color=#1a73e8>作者：</font>** Emmanouil Kritharakis, Antonios Makris, Alexandros Gkillas 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Federated Learning enables collaborative model training without centralizing raw private data. However, it remains vulnerable to Byzantine attacks that can corrupt local datasets or manipulate model updates. This work investigates the robustness of various defense mechanisms in the context of cooperative LiDAR semantic segmentation against a diverse suite of data- and model-poisoning attacks, including semantic label-flipping, sign-flipping, Gaussian noise, A Little Is Enough, and Inner Product Manipulation. To validate these defenses, we design a heterogeneous, Flower-based simulation environment utilizing the automotive-specific SemanticPOSS dataset. We partition distinct driving routes among the participating vehicles (acting as FL clients) as local training sets, while sensor-level heterogeneity is modeled by applying observational filters that restrict the sensor's field of view or obscure specific semantic object classes. Experimental results demonstrate that among the evaluated defense strategies, FedGreed mechanism exhibits superior robustness, consistently maintaining high centralized evaluation accuracy across all adversarial scenarios compared to alternative state-of-the-art defense mechanisms.

---


### 100. [Rethinking State-Control Dynamics for Unified and Efficient Transformer Adaptation](https://arxiv.org/abs/2612.31994)

**<font color=#1a73e8>作者：</font>** Duc-Anh Nguyen, Minh Phuc Truong, Truong Nguyen 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> State-based fine-tuning adapts pretrained models by injecting lightweight controls into model states, potentially reducing training memory. However, these controls generally cannot be merged into the pretrained weights and must be evaluated at every discretization step, limiting inference throughput and practical deployment. Existing approaches incur two avoidable overheads: (1) they employ fine-grained subblock-level discretization, which requires frequent control evaluation, and (2) they instantiate separate controls across layers, forcing multiple control features to share a single routing during communication, limiting adaptation flexibility. In this work, we introduce SURF (Similarity-Guided Unified Routing of Features), a unified state-based adaptation framework that integrates coarse-grained discretization with similarity-guided routing of shared control features. SURF composes consecutive residual subblocks into layer-wise transitions, reducing control evaluations without altering the pretrained transformations. It then groups layers with similar representations and applies sparse, token-dependent routing over a shared pool of rank-one control features, enabling feature reuse across depth while preserving input-specific adaptation. Experiments on 34 datasets and 10 pretrained models show that SURF substantially narrows the inference-efficiency gap with mergeable weight-based methods while matching or outperforming existing state-based approaches at comparable training cost. These results highlight discretization granularity and control sharing as two key design principles for efficient state-based adaptation.

---


> [!TIP]
> 当前位于：**51-100**（第 2/14 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | **51-100** | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-600](./part-12.md) | [601-650](./part-13.md) | [651-655](./part-14.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
