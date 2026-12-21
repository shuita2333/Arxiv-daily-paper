# 📦 其他研究 | 2026年12月22日

> 本类共 **288** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**101-150**（第 3/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | **101-150** | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-288](./part-06.md)

---

### 101. [Can Visual Prompts Inherit Full Fine-Tuning?](https://arxiv.org/abs/2612.30050)

**<font color=#1a73e8>作者：</font>** Chenzhi Zheng, Aokun Liang, Yingrui Ji 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Pretrained vision transformers have demonstrated strong transfer ability and are increasingly shared across many downstream tasks. This trend has driven growing interest in parameter-efficient adaptation, which aims to adapt one frozen backbone to each task with only a few task-specific parameters. Visual prompt tuning (VPT) is a representative approach that learns a small set of prompt tokens and a classifier for each task. However, existing VPT methods learn prompts only on the frozen pretrained backbone and therefore cannot use the task-specific adaptation that full fine-tuning (FT) provides. These limitations leave compact prompts well below the accuracy their architecture can reach. Therefore, this paper proposes \emph{gradual withdrawal}. Specifically, gradual withdrawal first fine-tunes a copy of the backbone on the target task, and then trains visual prompts while smoothly returning the backbone to its original pretrained weights. The deployed model is exactly that of direct VPT: the original backbone plus a prompt and a classifier per task. Crucially, this ordered return lets the prompt track a sequence of nearby solutions, as our local tracking analysis explains. On supervised ViT-B/16, gradual withdrawal raises mean accuracy from 69.4\% to 76.2\% across 19 VTAB-1k tasks and from 89.1\% to 92.3\% across five fine-grained classification tasks, although the FT model itself scores only 65.6\% and 88.5\%. Extensive experiments show that gradual withdrawal outperforms matched distillation, abrupt-return, and shuffled-path controls, with gains that hold across eight backbones spanning 86M to 1.1B parameters. More broadly, these results establish the training path as a complementary axis of parameter-efficient adaptation: a compact model can learn from far more than it deploys, so better training alone can make it stronger.

---


### 102. [Bayesian Physics-Informed Neural Networks in Fire Front Prediction](https://arxiv.org/abs/2612.30068)

**<font color=#1a73e8>作者：</font>** Joel Janek Dabrowski, Dan Pagendam  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Physics-Informed Neural Networks (PINNs) are powerful black-box models that can be used to learn the dynamics of complex physical processes such as the spread of wildfires. Once these models are trained as Bayesian statistical models, they are useful as fast, approximate surrogate models that provide ensembles of predictions that aid in quantifying predictive uncertainty. Bayesian Physics Informed Neural Networks (B-PINNs) extend the PINN by introducing uncertainty around the neural network parameters and training the model using methods such as Variational Inference (VI). This makes B-PINNs appealing as components of Bayesian hierarchical models (BHMs) for better understanding the dynamics of wildfires, and in real-time data-assimilation pipelines for rapid response planning. In this work, we explore: (i) how a B-PINN can be trained to mimic the behavior of a commonly used physical model for wildfire spread; (ii) some best practice principles that one should adopt when building a B-PINN; and (iii) two useful B-PINN architectures for wildfires.

---


### 103. [Attribution Without Action: Why Gradient-Based Data Curation Fails for Cross-Protein Fitness Prediction](https://arxiv.org/abs/2612.30071)

**<font color=#1a73e8>作者：</font>** Betty Xiong, Russ B Altman  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Data curation has improved model training in natural language processing and vision, and gradient-based data attribution offers a principled way to identify training examples that help or hurt a target prediction. We test one specific instance of this premise for cross-protein variant-effect prediction from deep mutational scanning (DMS) data: ranking source proteins by the sign of their aggregate TRAK output attribution and discarding the negatively attributed ones. We fine-tune ESM-2 to predict fitness effects for held-out proteins, reaching a cross-protein macro Spearman correlation of 0.470. Because computing TRAK attribution for the full-fine-tuned model is prohibitively expensive, we use a LoRA-fine-tuned ESM-2 model as an attribution surrogate and use its scores to construct global and target-specific curation recipes. The recipes do not help: the global recipe matches but does not exceed the full-data baseline (0.470 $\pm$ 0.005 across seeds), though it outperforms size-matched random removal (0.460 $\pm$ 0.003), while matched target-specific recipes change macro Spearman by -0.002 to -0.015.

---


### 104. [ACRL: Structured Multi-Context Reinforcement Learning for Complex Coverage Path Planning](https://arxiv.org/abs/2612.30074)

**<font color=#1a73e8>作者：</font>** Jingwen Li, Yizhou Liu, Yining Ma 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Reinforcement learning (RL) has shown promise for Coverage Path Planning (CPP), yet existing methods often rely on manually designed or unstructured task distributions, limiting efficient learning under structured, multi-dimensional task variation. This challenge is central to real-world CPP, where irregular workspace geometry and dynamic environmental influences jointly affect task difficulty and effective coverage behavior. We study Complex Coverage Path Planning (CCPP) as a structured task family and formulate it as a Contextual Markov Decision Process (CMDP). We introduce Topological Branching Complexity (TBC) and Spatiotemporal Heterogeneity Complexity (SHC) to organize geometry- and dynamics-induced variation into a two-dimensional context space. Based on this space, we propose Adaptive Curriculum Reinforcement Learning (ACRL), a structured multi-context RL framework that trains a unified policy via validation-gated curriculum progression. ACRL combines coverage- and environment-aware representations with Cluster-Routed Action Experts (CRAE) for adaptive behavior across contexts. Experiments show that ACRL outperforms strong heuristic and RL baselines across complexity regions. Further analyses reveal adaptive coverage behaviors across the context space. Our study suggests that task factors shaping learning difficulty and effective solution strategies can provide inductive biases for RL over complex tasks, guiding both curriculum design and policy adaptation.

---


### 105. [DriveDiffuse: Iterative Multi-Camera Diffusion Feedback for Structured Driving Scene Reconstruction](https://arxiv.org/abs/2612.30103)

**<font color=#1a73e8>作者：</font>** Jia Zhou, Yifei Wang, Hong Cai 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> High-quality novel-view reconstruction is essential for autonomous driving scene simulation. Yet existing methods often degrade under free-form or off-trajectory rendering, producing blurred textures, broken lane markings, floating artifacts, and inconsistent dynamic objects. To address these issues, we propose DriveDiffuse, an iterative multi-camera diffusion feedback framework for structured driving scene reconstruction. We first represent the scene with static background, dynamic objects, and structured road components. We then render degraded novelview images from target camera poses and restore them using a diffusion model. Different from methods that use restored images only as 2D post-processing results, DriveDiffuse feeds them back as pseudo supervision to iteratively optimize the underlying 3D representation. To improve cross-dataset applicability, we further introduce a camera-layout-adaptive multi-view packing strategy, which maps dataset-specific camera identifiers to unified azimuthbin embeddings, enabling the diffusion model to generalize across different camera configurations. Experiments on held-out views and free-form novel trajectories show that the proposed method improves perceptual quality, photorealism at the distribution level, and structural consistency in driving scenes compared with the reconstruction baseline. DriveDiffuse provides an effective way to integrate generative diffusion priors with explicit and structured 3D scene representations, paving the way for highfidelity closed-loop autonomous driving simulation.

---


### 106. [Online Graph Classification with One-Bit Feedback: A Graph Convolutional Bandit Approach](https://arxiv.org/abs/2612.30104)

**<font color=#1a73e8>作者：</font>** Shuang Wu, Arash A. Amini  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We study online graph classification with one-bit feedback, where the learner observes only whether its predicted class is correct. We train a graph convolutional classifier using the selected-class Bernoulli likelihood and explore through upper confidence bound (UCB) or Thompson sampling (TS). As the graph encoder changes, the head's accumulated uncertainty can become inconsistent with the current features. Moment transport (MT) updates the joint head mean and covariance to account for this change. We establish prediction and decision invariance under invertible feature transformations, give a counterexample for stale uncertainty, and bound decision perturbations under approximate transport. Experiments verify exact invariance and show improved decision quality over stale covariance during learned GCN updates. On four real datasets, \texttt{UCB-MT} ranks among the top four of nineteen methods in mean online mistake rate. Comparisons with stronger variance fitting give mixed results, showing that the benefit depends on the uncertainty model and exploration rule.

---


### 107. [PaperContract: Coordinated Paper-to-Video Generation and Localized Revision via a Persistent State](https://arxiv.org/abs/2612.30112)

**<font color=#1a73e8>作者：</font>** Jingqi Wu, Zheng Li, Xiang Li 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Converting research papers into presentation videos requires narration, slides, cursor motion, and talking-head composition to remain aligned both semantically and temporally. Existing pipelines decompose the task into loosely coupled stages, forcing each module to re-derive content from the paper or upstream outputs. We identify this semantic re-derivation problem as the root cause of two recurring failures: cross-modal drift during generation, and full-pipeline reruns for even localized edits. We present PaperContract, which maintains a persistent, machine-readable contract state throughout generation and revision. The contract organizes each paper into ordered presentation units with narration, on-slide text, visual references, and downstream dependencies. It is then extended with word-level timing records to synchronize subtitles, cursor motion, and talking-head composition. User instructions are translated into contract updates, and structural differencing identifies only the affected assets for regeneration. On the Paper2Video benchmark, PaperContract reaches a 43.0% PresentArena win rate against author-recorded videos and 72.5% IP Memory accuracy, while a localized revision round consumes roughly 29% of the tokens, 47% of the wall-clock time, and 21% of the API cost of a full regeneration.

---


### 108. [SHARP: Stealthy Adversarial Road Patch Attack on Monocular Depth Estimation](https://arxiv.org/abs/2612.30118)

**<font color=#1a73e8>作者：</font>** Jiyoon Kim, Sanghyeon Lee, Dayoung Noh 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Monocular depth estimation (MDE) predicts scene depth from a single RGB image and is widely used in autonomous driving systems. However, MDE models are vulnerable to adversarial perturbations that induce erroneous depth predictions. Existing adversarial patch attacks typically place a patch on the target vehicle or on the nearby road surface to drive the vehicle's estimated depth toward infinity. The resulting mismatch between the vehicle depth and the surrounding background creates an incongruous pattern in the predicted depth map, providing a visual cue that may reveal the presence of the attack. Recent methods can erase vehicles from depth maps but rely on 3D camouflage textures covering the entire target vehicle, making them vehicle-specific and impractical for physical deployment. To address these limitations, we propose SHARP, a stealthy adversarial road patch attack against MDE. SHARP manipulates the target vehicle's predicted depth to match the background, effectively erasing the vehicle from the depth map. Unlike infinity-push attacks that leave conspicuous vehicle-shaped residuals, SHARP eliminates these artifacts while disguising the optimized patch as a natural asphalt stain. Compared with the prior state-of-the-art (SOTA) patch attack, SHARP reduces the average relative difference between the target vehicle and background depths from 52.7% to 26.9% across three CNN-based and five ViT-based MDE models. SHARP also causes the downstream 3D object detector to miss 75.1% of target vehicles on average, compared with 50.3% for the SOTA attack.

---


### 109. [When Frozen Foundation Features Help Geometry: Learning Correspondence with No Extra Inference Cost](https://arxiv.org/abs/2612.30120)

**<font color=#1a73e8>作者：</font>** Sebastián Salazar-Colores, Pedro Alfonso Ramírez-Pedraza, E. Ulises Moya-Sánchez 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision systems need reliable geometry to navigate and measure within limited computational resources. Learning correspondence from image appearance is
difficult when lighting changes or texture is weak. Frozen visual features offer another training signal. We examine when this signal improves stereo,
optical flow, and monocular depth alongside existing supervision using Feature-Metric Correspondence (FM-Corr), an auxiliary loss that compares cached
features at locations selected by predicted geometry. Deployment keeps the same architecture, inputs, operations, and inference cost. In drive-disjoint
stereo adaptation with matched data exposure, the DINOv2 and VGG-16 extractors lower mean disparity error on the ETH3D dataset by 2.84% and 8.67%;
both paired confidence intervals include zero. Cached source disparities provide a stronger teacher, reducing error by 51.19% in the separate
5,000-update comparison. In optical flow, DINOv2 lowers zero-shot error on the KITTI dataset by 2.57% across five seeds. A 30-model depth study finds
essentially unchanged clean KITTI error and no gain from local weighting. A separate eight-seed study under an exposure-perturbed photometric objective
reduces depth error by 9.98% against the baseline and 8.34% against a random transformer with matched architecture, sampling, and initial loss
contribution. Both comparisons improve in every seed. Transfer gains on the Make3D dataset are smaller. Frozen representations can supervise
correspondence without increasing inference cost; their benefit depends on the training signal already available.

---


### 110. [An incremental tensor train decomposition for online extended dynamic mode decomposition](https://arxiv.org/abs/2612.30122)

**<font color=#1a73e8>作者：</font>** Tatsuya Kishimoto, Jun Ohkubo  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In recent years, there has been increasing attention to data-driven methods for analyzing dynamical systems in physics, such as extended dynamic mode decomposition (EDMD) and its online variants. However, for high-dimensional systems, conventional methods require memory that grows exponentially with the state dimension, because they store the Koopman matrix explicitly. We propose an incremental tensor train (TT) decomposition method for online EDMD with weighted and windowed updates. The method represents the Koopman matrix in TT format and updates it as new data arrive. Incremental singular value decomposition (SVD) updates the SVD factors of the coefficient matrices. For weighted updates, a compressed matrix avoids explicitly storing the growing matrices of right singular vectors. Numerical experiments on coupled van der Pol oscillators and a 10-dimensional Lorenz--96 system demonstrate that both variants of the method adapt their one-step state predictions to changes in system parameters. These results also demonstrate the effectiveness of the proposed method for a higher-dimensional system.

---


### 111. [FedQuota: Budgeted Private Selective Voting for Heterogeneous Federated Distillation](https://arxiv.org/abs/2612.30132)

**<font color=#1a73e8>作者：</font>** Daniel Commey  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Client-level differential privacy (DP) is hard to enforce in federated learning when clients run incompatible architectures on skewed data. Parameter averaging and prototype aggregation cannot combine mismatched backbones, while dense private voting over M unlabeled proxies incurs L2 sensitivity scaling as sqrt(M) and lets specialists cast noisy votes on unseen classes. We propose FedQuota, a single-round protocol for client-level (epsilon, delta)-DP federated distillation across arbitrary local architectures without labeled public data. Each client trains a local teacher, scores a fixed unlabeled proxy pool via feature proximity and augmentation stability, and casts at most s << M hard one-hot votes under a per-class cap enabling budgeted abstention. Fixed-length secure aggregation sums the masked M x C binary vote matrices with distributed Skellam noise, hiding chosen indices and bounding replace-one-client sensitivity at Delta_1 <= 2s and Delta_2 <= sqrt(2s). The server distills the noisy histogram into one student using bounded signal-to-noise weighting. Across CIFAR-10, CIFAR-100, EMNIST-Balanced, and Speech Commands v0.02 (1,000 speakers), one public rule is used with no private tuning (delta = 10^-6). On CIFAR-10 with four incompatible backbones and a Tiny-ImageNet proxy (N = 1,000, alpha = 0.1), FedQuota reaches 55.8% at epsilon = 1.0, beating a four-cohort DP prototype ensemble by 22.78 pp and capped confidence voting by 5.56 pp (10/10 partitions), uploading 21.9 KiB/client under SecAgg+. On Speech Commands with four self-supervised audio encoders and a disjoint-word proxy, FedQuota reaches 65.6% at epsilon = 4.0 (+40.95 pp over the prototype ensemble), while capped confidence voting leads by 2.01 pp. White-box transcript membership inference stays below the Kairouz-Oh-Viswanath bound, and student loss attacks remain near chance (0.517-0.565 AUC).

---


### 112. [OpenResearchFlow: Collecting Authentic Research Trajectories through Interactive Graph Annotation](https://arxiv.org/abs/2612.30133)

**<font color=#1a73e8>作者：</font>** Ruochen Li, Yanning Zhu, Zhiyu Yang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Scientific ideas evolve as researchers draw insights from results, revisit assumptions, and decide what to try next. The path they take, together with the evidence and reasoning behind each step, constitutes an authentic research trajectory. The Research Progress Graph (RPG) represents this trajectory as typed research states connected by cognitive transitions. However, collecting such trajectories remains challenging, because project records capture only part of the RPG and leave much of the reasoning and evidence behind each decision unrecorded. We present OpenResearchFlow, a platform that combines an AI Interview with an Interactive Canvas to collect these trajectories from the researchers who made the decisions, for past or ongoing projects. During the interview, they type or dictate their recollections and upload materials---papers, meeting notes, slides, or code revisions---to guide the conversation. Authors can inspect the resulting graph and revise proposed connections directly on the Interactive Canvas or through the Canvas Assistant. We recruited five researchers to annotate their own work, covering ten completed papers and three ongoing projects. We evaluate annotation efficiency and trajectory quality and examine how interactive refinement improves trajectory reconstruction. The results suggest that OpenResearchFlow can collect authentic research trajectories at scale to support the development and evaluation of research agents.

---


### 113. [A Unified Random-Utility View of Heterogeneity in Direct Preference Optimization](https://arxiv.org/abs/2612.30134)

**<font color=#1a73e8>作者：</font>** Bo Zhang, Junfeng Chen, Pengbo Zhang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Direct Preference Optimization (DPO) assumes a single comparison scale, although in practice some response pairs are easy to distinguish while others remain ambiguous at similar utility gaps. Recent DPO-like variants increasingly introduce pair-adaptive temperatures, margins, confidence signals, or latent structure to address heterogeneity, yet similar language is often used for methods that model different forms of heterogeneity at different stages of preference modeling. To disentangle these differences, we present a unified random-utility view of heterogeneity in DPO and use it to organize DPO-like methods into a branch-level taxonomy. This taxonomy isolates a statistically distinct DPO-side error-layer branch, comparison-specific observation-scale heterogeneity, in which homoscedastic DPO is semantically misspecified: to match correct preference probabilities, its score must absorb comparison-specific observation scale, converging to a scale-distorted target rather than the latent utility gap itself. Its minimal instantiation is Heteroscedastic Direct Preference Optimization (H-DPO), a heteroscedastic-logit generalization of DPO that preserves the standard utility-gap parameterization while introducing comparison-specific scale in the logit. Under restricted smooth families, the corresponding score-scale decomposition is locally identifiable up to global scaling from binary preference data. Synthetic experiments confirm the predicted score distortion, and real-world benchmarks support the comparison-scale formulation and its preference-discrimination benefits.

---


### 114. [Before the Target Is Made: Reducing Mask-Induced Target-Coordinate Mismatch in Time-Series Pretraining](https://arxiv.org/abs/2612.30136)

**<font color=#1a73e8>作者：</font>** Taihua Chen, Tailin Zhan, Wenhao Li 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Masked prediction provides scalable supervision for time-series foundation models by transforming observed sequences into reconstruction tasks. Yet in normalized masked pretraining, a mask changes more than what the model sees: it determines the visible-subset statistics that set the origin and scale of hidden-target coordinates, a phenomenon we call target-coordinate mismatch. Mean mismatch shifts target locations, whereas scale mismatch rescales the same raw residual and changes its effective training weight. These mask-dependent coordinate changes destabilize normalized supervision across pretraining instances and hinder optimization. We therefore introduce Mismatch-Guided Mask Sampling (MiMS). Before target construction, MiMS evaluates candidate masks against full-series statistics and softly reweights the underlying masking-protocol distribution toward candidates with smaller mean and scale mismatch. Afterward, the Calibrated Linear-Bulk Transform sets an unseen-length-adaptive threshold to retain a broad exact-linear target region. Under fixed parameter and training budgets, we evaluate MiMS on real-world time series using multiple masking protocols. Across TIME and GIFT-Eval, MiMS consistently improves the corresponding masking protocols in encoder-only models and transfers to representative protocols in other architectures; the gains persist throughout training and coincide with lower target-coordinate mismatch in the realized masks.

---


### 115. [DancingThings: Procedural Data Generation for Optical Flow with Spline-Based Deformation](https://arxiv.org/abs/2612.30142)

**<font color=#1a73e8>作者：</font>** Stamatis Alexandropoulos, Karhan Kayan, Jia Deng  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Existing optical flow methods do not perform well on non-rigid movement. We remedy this problem by introducing a procedural data generator focusing on non-rigid motion that can generate unlimited data for optical flow. Our generator takes a scene mesh as input and outputs an animated version of the scene where objects are deformed with a novel spline-based deformation method called SPD. SPD works by creating free-form deformation fields around the assets and animating them with 4D NURBS, where there is an extra time curve that controls how the control points move. We prove two theoretical results showing that our deformation method is expressive and general, making methods trained on our data robust to a wide range of real-world motion. We use our procedural generator to generate and render a sample-efficient optical flow dataset called DancingThings. To our knowledge, DancingThings is the first optical flow dataset that focuses on general non-rigid motion in contrast to previous works, which include only specific types of deformations such as human motion, cloth simulation, and soft-body dynamics. We show that optical flow methods trained on DancingThings achieve significantly higher accuracy on non-rigid motion compared to methods trained on standard datasets. In particular, DancingThings achieves higher accuracy on non-rigid benchmarks than FlyingThings3D, FlyingChairs and TartanAir combined while using approximately 50x fewer image pairs. Furthermore, DancingThings surprisingly improves performance on rigid-motion benchmarks as well, even outperforming rigid training datasets. Please visit this https URL for data and code.

---


### 116. [Scalable Search Heuristics for Inoculation Prompting](https://arxiv.org/abs/2612.30148)

**<font color=#1a73e8>作者：</font>** Avyukth R. Nilajagi, Xinyue Liu, Nikhil Maturi 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Inoculation prompting (IP) defends against undesired behavioral generalization by fine-tuning models with prompts that explicitly request the undesired behavior. However, selecting an effective IP requires a per-candidate fine-tuning run, making prompt search computationally expensive. Previous work proposes that the degree of undesired behavior induced by the prompt on the base model (behavioral elicitation rate; BER) is directly correlated to that prompt's effectiveness as an inoculator. We show this correlation does not always suffice to construct a meaningful ordering of candidate IPs with respect to effectiveness. We hypothesize that the model's latent space provides a more fine-grained distinction of an IP's effectiveness. To this end we introduce Latent Preference Shift (LaPS), a heuristic that predicts an IP's effectiveness from base-model log-probabilities. LaPS computes the difference in log-probabilities for pairs of undesired and desired behavior-expressing responses. LaPS matches BER where BER is informative and separates prompts where BER saturates, as in the reward-hacking and sycophancy settings. Pearson $r$ is 0.667 vs. 0.473 for sycophancy and 0.940 vs. 0.287 for reward hacking, while Spearman $\rho$ is 0.639 vs. 0.487 and 0.867 vs. 0.389, respectively (LaPS vs. BER). Here, correlations are computed between heuristic predictions and the post-finetuning effectiveness of candidate IPs. LaPS has a higher point-estimate correlation than BER in every setting we evaluate, though we do not formally test whether each gap is individually significant.

---


### 117. [Generative Routing Networks for Image Tokenization and Generation](https://arxiv.org/abs/2612.30152)

**<font color=#1a73e8>作者：</font>** Wei Zhang, Zhibin Zhang, Yunkang Tao 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Discrete visual tokenizers typically supply quantized features at the decoder input, leaving open how a fixed coding budget should guide reconstruction across depth. We propose Generative Routing Networks (GRNs), which represent images as discrete computational trajectories. Routing tokens select learned transformations across decoder layers, reconstructing images from a shared, image-independent state. This routing representation supports two settings. (i) GRNTok uses an encoder to infer fixed-rate trajectories for perceptual reconstruction and downstream generation; and (ii) likelihood-based GRNs use variational optimization to infer trajectories with image-dependent coding rates for density estimation. Scaling the coding budget and decoder capacity enables GRNTok to achieve a reconstruction FID of $0.62$ on ImageNet-1K at $256\times256$ resolution. Beyond reconstruction, GRNTok supports competitive class-conditional synthesis with both masked and autoregressive priors, while likelihood-based GRNs demonstrate promising density estimation performance across multiple benchmarks.

---


### 118. [Who Holds the Wallet? A Multivocal Review of Authorization and Recovery Disclosures in Transactional AI Agents](https://arxiv.org/abs/2612.30153)

**<font color=#1a73e8>作者：</font>** Apurba Bose, Sandip Nandi, Aishwarya Bose 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Context: AI agents now prepare purchases, initiate payments, issue refunds and change travel bookings. Because they hold delegated financial authority, how their actions are authorized and how failures are handled are central software-engineering questions. Objective: To identify what public sources disclose about the authorization boundaries, preventive checks and failure responses of deployed transactional agents in payments, commerce and travel, and how strong that evidence is. Method: A multivocal literature review of four bibliographic databases, arXiv and bounded grey-literature searches (January 2022 to 10 December 2026). Eligible workflows were coded into an open relational dataset that separates five evidence types, grades disclosure (D/P/NR/NA) with blind double coding, and records source independence at three levels. Results: We included 37 core sources (36 grey literature) covering 24 workflows of 23 organizations. Among these disclosures, pre-execution customer approval was the most frequently reported authorization mechanism (13 of 24 workflows), while checks on proposed actions (4 workflows) and input and output checks (1) were rarely reported. Token and spending restrictions appear mainly in payment-network and wallet layers. Failure response was mostly delegated to merchants and card networks; no workflow reported record reconciliation after an uncertain outcome. 27 of 38 claims describe capabilities only, 6 workflows have an independently corroborated graded claim, none has an independently verified transaction outcome, and no source reports a workflow-specific adversarial test rate. Conclusion: Public disclosures describe what organizations say their agents do, not how reliably the safeguards work. We release the dataset and a 10-item reporting checklist covering approval binding, externally enforced limits, reconciliation of uncertain outcomes and test conditions.

---


### 119. [An Information Bottleneck in Pairwise Neural Distance Estimation: From Simulation Success to Biological Data](https://arxiv.org/abs/2612.30157)

**<font color=#1a73e8>作者：</font>** Mahtab Alizadeh Vandchali, Ziyun Guang, Nicolae Sapoval 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Phylogenetic reconstruction infers evolutionary relationships among taxa. Distance-based methods build a tree from pairwise distances estimated from molecular sequences. Neural estimators can be highly accurate on simulated data, but their empirical generalization remains incompletely characterized. On $1.71$ million in-distribution simulated pairs, our column-wise Transformer reduces mean squared error by a factor of $2.6$ relative to IQ-TREE. Yet across $418$ mammalian and arthropod sub-alignments, Jukes--Cantor (JC) agrees more closely than Phyloformer, FIREFLY, and seven pair-encoder variants with per-MSA IQ-TREE GTR$+\Gamma_4$ distance estimates and yields more concordant tree topologies. These estimates are model-based references, not observable truth. We decompose the target mean squared error of the simulation-optimal predictor into two terms: an information ceiling (how much the pairwise input can reveal) and a shift between the simulated and empirical distributions. To evaluate generalization without model-based references, we add controlled tests with known distances: on codon-model simulations, encoders trained on GTR simulations still trail JC in correlation and tree accuracy, while on non-reversible simulations, training on the matching process reverses this comparison. A fixed MLP using eight pairwise features explains only part of the variance in true distances, and adding alignment-level context raises that share substantially. Two classical results explain why this is difficult: without an external rate calibration, the rate of evolution cannot be separated from elapsed time, while JC's mismatch fraction already ranks true distances correctly under any fixed time-reversible model. Together, these results point to two contributing causes: limited pairwise information and simulation-to-reality mismatch.

---


### 120. [GateTree: Gated Context Sharing for Adaptive Multi-Agent Collaboration](https://arxiv.org/abs/2612.30161)

**<font color=#1a73e8>作者：</font>** Chen Han, Xijin Tang, Wenxiang Jiao 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> Parallel multi-agent systems share intermediate findings to coordinate different solution paths. As these paths evolve, however, shared information can become outdated or inapplicable, propagating unsupported assumptions and causing redundant work. Effective collaboration requires selecting information that remains relevant to each branch and adapting its plan accordingly. We introduce GateTree, a multi-agent framework that couples shared-context management with adaptive planning. GateTree maintains two concurrent branches with complementary conservative and exploratory strategies. A GateAgent checks the provenance and scope of shared records and selects context for each branch. An adaptive planner then uses this context and execution feedback to revise branch objectives and verification targets, preserving useful progress while addressing unresolved requirements. Across SWE-bench Pro, text-only HLE, and GAIA2, GateTree achieves the highest average Pass@2 under both backbone models while reducing cost by an average of 30.17% relative to each setting's strongest Pass@2 baseline. Replacing active context management with passive sharing reduces Pass@2 by 11.67 points across three ablation runs. Further analysis shows that selective delivery is most beneficial for long contexts with sparse relevant evidence, whereas full-context delivery can be more effective when relevant evidence is dense.

---


### 121. [Not All Attention Weights Interfere Alike: A Role-Aware Analysis of LoRA Merging](https://arxiv.org/abs/2612.30167)

**<font color=#1a73e8>作者：</font>** Yuma Sano, Takashi Matsubara  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Merging LoRA adapters can degrade task performance when task-specific updates conflict. We study this merge degradation by separating attention weights according to their functional roles, rather than measuring weight updates homogeneously. Using public CLIP ViT-B/32 LoRA adapter merges for image classification, we compare role-aware deviations within attention with conventional measures that do not distinguish functional roles. We find that output-side attention deviations are more strongly associated with degradation than these conventional measures. Forward interventions that separately replace routing-side and output-side components further show that the output-side component is more directly tied to degradation. These results identify output-side attention perturbation as a concrete control target for future merge rules that account for attention roles.

---


### 122. [BeliefFlow: Continuous-Time BP-Structured Neural Decoding for LDPC Codes](https://arxiv.org/abs/2612.30168)

**<font color=#1a73e8>作者：</font>** Alan J.X. Guo, Wenjia Fan, Wufei Huang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Belief propagation (BP) decodes low-density parity-check (LDPC) codes through sparse local message passing. Recent Transformer-based decoders achieve strong performance using parity-aware attention without explicitly implementing BP's update rules. This raises the question of whether strong performance can be achieved while retaining BP's computational structure. We introduce BeliefFlow, which evolves vector-valued Tanner-edge states in continuous time using a shared neural vector field. Its local operators combine attention-based aggregation over destination-excluded neighborhoods with gated, element-wise box-plus operations. Training uses duration-aware loss reweighting to emphasize difficult examples, while randomized perturbations generate diverse retry trajectories at inference. Across six LDPC codes, the 0.34M-parameter decoder leads the comparison in 17 of 18 code/SNR settings, based on reported $-\ln(\mathrm{BER})$ scores or lower bounds. These results show that expressive local updates and perturbation-based retries can deliver strong performance within a BP-structured architecture.

---


### 123. [Dendritic gating and persistent activity enable effective local learning in model recurrent networks](https://arxiv.org/abs/2612.30184)

**<font color=#1a73e8>作者：</font>** Mattia Scardecchia, Riccardo Zecchina  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Understanding how a network's own dynamics can support effective local learning is a central challenge for modeling cortical learning and for energy-efficient learning in hardware. Here we introduce a rule that is local in space and time and teaches model recurrent networks to reach and hold task-informed states through their own dynamics. During training, a transient supervisory signal steers the network's activity, and each synapse then changes using only signals available to it at that time. Without approximating gradient descent, the rule can match backpropagation through time in image classification, yields networks that are tolerant to noise, and remains competitive when both neuronal states and synapses are binary. The effectiveness of this scheme depends on two key mechanisms. First, nonlinear dendritic branches gate recurrent signals and synaptic updates, so that the network's effective couplings and their changes both depend on its activity. The rule performs well with many such branches, while it is ineffective with linear ones. Second, persistent activity keeps teaching information available after supervision ends, so the rule remains effective when supervision windows and plasticity delays vary independently across neurons. Complementary statistical-mechanics analyses characterize the organization of stable activity patterns, the dynamics that reach them, and the capacity to store associations through recurrent trajectories. Together, these results elucidate how effective local learning can be achieved through the interplay of the plasticity rule, the neuronal structure, and the properties of the dynamics.

---


### 124. [VanishGS: Dual-Path Modeling of Primitive Disappearance for Pruning 3D Gaussian Splatting](https://arxiv.org/abs/2612.30187)

**<font color=#1a73e8>作者：</font>** Zhang Chen, Mengting Yu, Shuai Wan 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> While 3D Gaussian Splatting (3DGS) enables high-quality real-time novel view synthesis, its reliance on millions of Gaussian primitives leads to substantial storage and computational overhead. Existing post-pruning methods typically estimate primitive importance from rendering contribution, heuristic attributes, or generic parameter sensitivity, which do not directly measure the rendering distortion caused by removing a Gaussian, potentially leading to inaccurate importance estimation. In this paper, we propose VanishGS, a post-pruning framework that estimates Gaussian importance by the rendering distortion induced by its disappearance. To capture this effect, we model Gaussian disappearance through two paths, opacity dissolution and geometric collapse, characterizing its rendering impact from both appearance and geometric perspectives. We estimate the directional distortion along these pruning perturbations using the Gauss--Newton matrix and efficiently approximate the required diagonal entries through randomized projections. By measuring the cost of removing each Gaussian, VanishGS provides an importance criterion that is better aligned with the pruning objective. Extensive experiments across multiple benchmarks and pruning ratios demonstrate that VanishGS consistently preserves higher rendering quality. Moreover, VanishGS can be integrated into existing post compression pipelines, further demonstrating its generality as a plug-and-play pruning strategy.

---


### 125. [Bridges to Support: Understanding Practical Opportunities and Boundaries for AI during Mental Health Crisis](https://arxiv.org/abs/2612.30217)

**<font color=#1a73e8>作者：</font>** Keertana Namuduri, Teresa Rexin, Benjamin T. Kaveladze 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> As the use of AI chatbots for mental health support increases, AI systems remain constrained in their ability to deliver safe and meaningful crisis support. Emerging research positions AI not as a substitute for but as a bridge toward human support, yet offers little guidance on how that bridge should operate across diverse needs. We surveyed 180 mental health professionals and people with lived experience of suicidal desire/behaviors and self-harm, and used K-means clustering to identify four groups: Referral \& Escalation, Deep Clinical, Autonomy, and Non-Intervene. Respondents broadly agreed that responses should be empathetic and unscripted, but diverged on how far AI should go clinically and how strongly it should encourage human help. On human oversight and emergency escalation, cluster membership stopped predicting preferences which instead turned to consent, threshold, and who gets contacted. These findings underscore the need to adapt AI responses rather than assume one size fits all.

---


### 126. [FOCO: Test-Time Refinement for PDE Surrogates via Flow Corrector](https://arxiv.org/abs/2612.30221)

**<font color=#1a73e8>作者：</font>** Yaozhong Shi, Zichang Wang, Siavash Rahimi 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Neural PDE surrogates have emerged as powerful tools for accelerating scientific and engineering simulations, but are typically deployed as single-pass predictors with limited ability to refine their initial predictions. Inspired by flow-based learning and on-policy training, we introduce Flow Corrector (FOCO), a computationally-efficient general framework that improves frozen PDE surrogates through iterative test-time refinement. FOCO learns a shared corrector from self-generated on-policy states in solution space and stochastic detached rollouts, avoiding backpropagation through long correction trajectories while substantially reducing training computation and activation-memory requirements. Across global weather super-resolution and next-state prediction for 2D and 3D spatiotemporal PDE systems, FOCO consistently improves frozen surrogates and outperforms matched baselines, reducing normalized MSE by 78.6% on 3D magnetohydrodynamic turbulence and by 84.8% over a 20-step rollout on the Wave Layer benchmark. The learned corrector further transfers zero-shot across neural-operator architectures without retraining.

---


### 127. [OSFAL: Orthogonal Cross-Spectral Feature Alignment and Layer-Localized Cross-View Learning for Any-Scenario Person Re-Identification](https://arxiv.org/abs/2612.30227)

**<font color=#1a73e8>作者：</font>** Yujian Zhao, Haoxuan Xu, Hankun Liu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> In Any-Scenario Person Re-Identification (AS-ReID), a unified model must retrieve identities across spectral modalities and aerial--ground views. However, existing methods handle these variations through joint scenario alignment without explicitly accounting for their distinct characteristics, potentially limiting retrieval performance. To address this limitation, we propose OSFAL, which combines modality-specific orthogonal alignment with layer-localized cross-view learning to mitigate spectral and view discrepancies through distinct mechanisms. Specifically, Orthogonal Cross-Spectral Feature Alignment (OCSFA) combines orthogonal rotations with mean alignment to map features from different spectral modalities into a shared reference coordinate system while preserving within-modality Euclidean distances. We learn these transformations by encouraging the modality--view prototypes of each identity to agree with an identity consensus prototype. Layer-Localized Cross-View Learning (LLCVL) compares within-view and cross-view similarities across encoder blocks, together with cross-view identity matching accuracy, to locate a key supervision boundary. Bidirectional cross-view contrastive learning is then applied at the selected block output within each modality. Experiments on WHU-MARS show that OSFAL improves retrieval performance across different evaluation protocols, achieving +5.0\% gain in Rank-1 accuracy over the baseline on WHU-MARS-1000.

---


### 128. [TTT-360: Geometry-Guided Test-Time Training for Zero-Shot Panoramic Depth Estimation](https://arxiv.org/abs/2612.30232)

**<font color=#1a73e8>作者：</font>** Jiayi Yuan, De Wen Soh, Na Zhao  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Panoramic depth estimation is essential for 360° spatial perception, but its progress is constrained by the scarcity of large-scale panoramic depth annotations. A promising alternative is to exploit the strong geometric priors of perspective depth foundation models by projecting a panorama into perspective views, estimating their depths, and fusing them back into the panoramic domain. However, panorama-derived views deviate from the perspective training distribution in field of view, camera configuration, and spherical sampling, often causing cross-view misalignment after fusion. In this work, we revisit divide-then-fuse panoramic depth estimation through the lens of test-time training and propose TTT-360, a zero-shot framework that adapts pretrained depth models to each test panorama. Our key insight is that overlapping regions between perspective views are more than fusion boundaries; they expose cross-view discrepancies that can be transformed into self-supervised test-time geometric cues through consistency enforcement. To make this supervision reliable, we introduce gradient consensus-guided reliability routing, which identifies reliable views from their prediction-space gradient agreement and uses them as stop-gradient anchors for asymmetric cross-view supervision. For efficient adaptation, TTT-360 updates only lightweight norm-preserving directional adapters in attention layers, refining geometry-sensitive context aggregation while retaining pretrained depth priors. Extensive experiments on indoor and outdoor benchmarks show that TTT-360 consistently improves diverse depth backbones and produces more accurate, geometrically consistent panoramic depth.

---


### 129. [High-Probability Reproducibility of the Stochastic Subgradient Method](https://arxiv.org/abs/2612.30234)

**<font color=#1a73e8>作者：</font>** Markus Engelund Dahl, Andrea Paudice, Clement Svendsen  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In this paper, we establish high-probability reproducibility guarantees for the projected Stochastic subGradient Method for a broad class of convex optimization problems. Specifically, we bound the squared distance between the outputs of two independent runs under conditionally sub-Gaussian deviations of the subgradient estimates, with logarithmic dependence on the inverse failure probability. Our analysis unifies the smooth and Lipschitz settings, allows biased subgradient estimates, and applies to both the last iterate and arbitrary convex combinations of iterates. As applications, we derive joint optimization and reproducibility guarantees for the averaged clipped method under heavy-tailed noise and for the last iterate of the standard method with unbiased subgradient estimates under sub-Gaussian noise.

---


### 130. [A Minimal Action-Conditioned Energy-Based Predictive Model Learns a Filtering-Sufficient Latent State from a Single Scalar Observation](https://arxiv.org/abs/2612.30235)

**<font color=#1a73e8>作者：</font>** Selçuk Yazar  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Can a small learned model that receives one scalar light reading per step build a latent state good enough for multi-step prediction and planning when most locations produce the same reading? We study a minimal action-conditioned energy-based predictive model. It keeps a low-dimensional latent state, advances it with an action-gated transition, scores the next reading with an energy normalised exactly by one-dimensional quadrature, and corrects the state after each reading with a few analytic prediction-error steps. It is trained only to maximise the likelihood of future readings over a ten-step horizon. On an aliased ring of 24 positions, an exact Bayes filter gives the optimal predictive density and the filtering posterior over positions. With 514 parameters, the model is the smallest that meets pre-registered viability thresholds on all seeds, with planning success of 0.920. With 1,378 parameters, its ten-step predictive Kullback-Leibler divergence from the exact filter is 0.158 nats, against 0.587 or more for window, recurrent and persistence baselines, a probe recovers the filtering posterior from its latent state with a coefficient of determination of 0.914 and planning in the latent state succeeds in 0.882 of episodes, against 0.135 for a reactive hill-climbing controller. One prediction-error step, action conditioning and at least eight latent dimensions are each necessary. A twenty percent change of sensor gain collapses planning, but maximum-likelihood selection over a bank of 21 fixed-gain copies of the filter restores success to between 0.76 and 0.89 without retraining. Exact normalisation keeps the energy-based model cheap and testable.

---


### 131. [BBQ: Regularizing Binary Scalar Quantization via Batch Normalization](https://arxiv.org/abs/2612.30238)

**<font color=#1a73e8>作者：</font>** Takashi Morita  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Representing continuous-valued data with compact symbolic features is essential for discrete generative modeling. Binary scalar quantization offers a simple and highly interpretable feature representation with each latent channel encoded by a binary value ($\pm 1$). However, previous studies have found that it requires the aid of an auxiliary regularization loss, which introduces additional complexity compared to finer-grained quantization. This study introduces a simple yet effective framework, termed BBQ, that obviates the need for auxiliary loss functions in binary quantization. BBQ centers prequantized features channel-wise via batch normalization, encouraging more balanced sign frequencies. When combined with a probability-theoretic gradient estimator, the proposed method outperforms existing baselines on a representative image-autoencoding benchmark.

---


### 132. [Causal Subgraph Identification with Minimal Assumptions: A Unified Principle for Graph Generalization](https://arxiv.org/abs/2612.30253)

**<font color=#1a73e8>作者：</font>** Yang Qiu, Wei Liu, Yixiong Zou 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Graph Neural Networks have excelled in various web-related graph-based tasks, but their reliance on the i.i.d. assumption limits their robustness in real-world settings. Spurious correlations between non-causal features and labels often hinder their generalization to out-of-distribution environments. Existing approaches to mitigating spurious correlations typically rely on IRM (Invariant Risk Minimization), which requires additional environment partitioning, while alternative IRM-free methods typically depend on rigorous prior hypothesis and involve analyzing complex dependencies among different components. To overcome these limitations, we propose a novel approach for disentangling causal subgraphs without relying on strict assumptions. By revisiting three representative data-generating processes, we uncover a unified causal perspective that non-causal features and labels are \textit{d-separated} when conditioned on causal features. This insight establishes a criterion for disentangling causal and non-causal features under milder assumptions than existing approaches: \textbf{once all causal features are identified, the remaining features should be independent of the labels}. Building on this criterion, our approach disentangles causal and non-causal subgraphs by formulating an optimization objective that minimizes the dependence between unselected features and labels. Requiring only minimal assumptions, our method achieves superior generalization across diverse datasets and domains as demonstrated by extensive experiments.

---


### 133. [A re-identification layer for long-term camera tracking of group-housed farm animals: towards longitudinal analysis](https://arxiv.org/abs/2612.30284)

**<font color=#1a73e8>作者：</font>** Haiyu Yang, Sumit Sharma, Enhong Liu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video tracking can follow animals in a pen for days, and farms already keep a record of every animal in their management tools; aligning the two could support longitudinal analyses. Trackers, however, switch identities over long video, and one switch misaligns the rest of an animal's visual history. Instead of pursuing higher tracking scores, we developed a lightweight re-identification layer that assigns identities to anonymous tracker segments every 3 min using part-based DINOv3 embeddings matched against frozen, expert-verified exemplars and a temporal pool accumulated over the week. The layer can revise assignments, leave segments unlabelled or flag them for review. We evaluated it on four group-housed dairy calves under one overhead camera, including infrared nights and nightly recording stops of almost 6 h, using whole days for training, validation and testing. On the two validation days, used for ablations and tuning, 99.97% and 99.88% of labelled calf-time was correct. During expert review of the five test days, no exchange of two calves' labels was found, and the two wrong labels lasting more than 1 min were both flagged for review. The results demonstrate the feasibility of appearance-based identity recovery over a week in this setting, although evaluation across larger groups, pens and conditions remains necessary.

---


### 134. [How Informative Are Distribution-Based Decentralization Metrics? Certificates under Capping and Attribution Uncertainty](https://arxiv.org/abs/2612.30286)

**<font color=#1a73e8>作者：</font>** Sebastian Müller  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Blockchain decentralization is often assessed from the distribution of tokens or stake across addresses or validators. We call these recorded identifiers \emph{labels} and the entities controlling their resources \emph{controllers}. The records may omit small holdings, different labels may share a controller, and a single label may hold resources for multiple controllers. Which conclusions about decentralization remain valid despite these uncertainties? We report a \emph{certificate}: an interval containing all metric values compatible with the observations and natural models on the controllers. Our bounds combine uncertainty from observing only the largest holdings (\emph{capping}) with uncertainty about their controllers (\emph{attribution}). \emph{Merge} models labels with a common controller by combining their holdings. \emph{Shift} also permits partial reassignment; both models bound the fraction of resource reassigned. We derive sharp intervals and conservative bounds for distribution-based decentralization metrics and illustrate their sensitivity to the assumptions about omitted holdings and controller attribution. For power-sum metrics, including the Herfindahl--Hirschman index, uncertainty due to capping vanishes as the omitted mass decreases, while Gini and Shannon entropy can retain wide intervals even with a small omitted mass.
We illustrate the framework with Bitcoin and Ethereum data and revisit comparisons based on published blockchain measurements. These examples show how assumptions about omitted holdings and controller attribution determine which decentralization conclusions the data support.

---


### 135. [Real-time structural response reconstruction via window cached attention and structured state-space layer](https://arxiv.org/abs/2612.30291)

**<font color=#1a73e8>作者：</font>** Zian Deng, Xiangdong Liu, Xiaoyu Lang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Deep learning methods have markedly advanced structural response reconstruction. However, most existing approaches rely on the sliding window strategy to process streaming measurements, introducing computational redundancy and latency that are incompatible with real-time requirements. This study proposes WincaS4, a neural network that integrates a novel Window Cached Attention mechanism with the structured state-space (S4) model for real-time response reconstruction. The Window Cached Attention maintains an incrementally updated key-value cache, enabling stepwise processing and reducing redundant computation over historical measurements. Evaluation on simulated and experimental datasets shows that WincaS4 achieves superior reconstruction accuracy while reducing the average inference latency to 0.003 s, thereby meeting real-time constraints under sampling rates up to 90 Hz. These results demonstrate the potential of WincaS4 as an effective solution for real-time structural health monitoring and other latency-sensitive applications.

---


### 136. [Joint learning of observation weights and directional penalties in physics-guided few-shot regression](https://arxiv.org/abs/2612.30292)

**<font color=#1a73e8>作者：</font>** Peng Zhao, Guanchu Lu, Hao Yu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Two observations with the same prediction error can support different physical corrections. A neural calibration layer jointly learns how much each observation should influence a fit and how strongly to penalize each correction, with a fixed number of fitted coefficients. The same operation acts on measurements, predictions and candidate corrections. A regularized refit then reveals where evidence for each correction accumulates or cancels as other features adjust. Two subnetworks exchange information through these conditional responses to set observation weights and directional penalties. Prediction on withheld source curves trains both decisions. On two batches of magnetic transients from six target materials, joint calibration reduced mean relative ripple error by 1.73% with two calibration curves and 1.37% with six compared with learned residual weighting using the same candidates. Grouped cross-curve residuals gave comparable accuracy when allowed both decisions. On a third batch, training with one set of directional scales across budgets and frequencies raised error by 0.04050 and 0.03361 percentage points. After joint training, replacing the final scales by source means for each budget and frequency preserved accuracy, whereas replacing observation weights increased error. In a separate composite plate simulation, a correction for contact geometry reduced temperature error when included in training but increased it when introduced only at prediction. The findings support learning both allocation decisions together and testing separately which outputs need to vary on a new task.

---


### 137. [AICC Bench: Do Full-Duplex Assistants Search When Needed and Deliver Correct Answers in Time?](https://arxiv.org/abs/2612.30293)

**<font color=#1a73e8>作者：</font>** Sungguk Cha  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Two voice assistants can make opposite search decisions on the same follow-up and both be right. They can also start speaking at the same time and deliver the answer seconds apart. We introduce AICC Bench, a full-duplex dialogue benchmark that tracks the evidence available at each search decision and scores the answer heard by each deadline. Its 1,092 scripted English calls span web queries and six software products. For the same web follow-ups across different retrieval histories, one more search raises a text reader's accuracy by 36 percentage points when earlier results lack the required evidence and by less than one point when they contain it. Yet each of three full-duplex assistants skips retrieval on over a fifth of web questions with missing evidence. Pooling the three assistants' replies across both collections, we find that only half of the correct answers arrive within five seconds of question end, even though over three quarters of the late replies begin by two seconds. AICC Bench reveals when another search can help and when a prompt reply still leaves the caller waiting.

---


### 138. [Reveris: Adaptive Reference Conditioning for Few-Step Visual Effect Transfer](https://arxiv.org/abs/2612.30295)

**<font color=#1a73e8>作者：</font>** Jiayang Xu, Majun Zhang, Siyu Chen 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Advances in visual generative models have expanded digital content creation, where creators seek to reuse distinctive effects across subjects and scenes. Reference videos provide concrete demonstrations of transformations that are difficult to specify through text alone, but also entangle the intended effect with reference-specific content. Faithful visual effect transfer therefore requires capturing the relevant change evidence while adapting its influence to the target. We introduce Reveris, a four-stage training framework spanning reference adaptation, modulation calibration, multi-source guidance, and few-step distillation. Within a shared image-to-video backbone, we combine clean-reference temporal variation with caption-conditioned content matching and target-conditioned modulation to adapt reference evidence to new content. We further coordinate target and reference conditions through multi-source classifier-free guidance, and distill this guided behavior through distribution matching into a four-step generator. We also construct a curated dataset of 49,194 videos spanning 350 effect types in 13 families to support learning shared effect behavior across diverse subjects and scenes. Experiments demonstrate strong overall transfer performance, with consistent improvements in effect fidelity, source preservation, and visual quality. Our project demo is available at this https URL.

---


### 139. [Do 3D Molecular Samplers Need a Neural Network Output at Every Step?](https://arxiv.org/abs/2612.30296)

**<font color=#1a73e8>作者：</font>** Xudong Xu, Jiawen Zou, Jiaqi Wang 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Sampling from pretrained 3D molecular diffusion and flow-matching models typically requires a fresh neural network output at every sampling step. However, this couples relatively inexpensive state updates with costly fresh-output computations, forcing both to occur at the same frequency. Inspired by multirate integration, we investigate whether fresh-output computation and state updates can instead be scheduled at different rates. We present Fresh-or-Hold (FoH), a training-free inference method that decouples these two operations. Using trajectories generated by the unmodified sampler, FoH selects a fixed subset of sampling steps at which to compute fresh model outputs. During sampling, FoH computes a fresh model output only at the selected steps and reuses the most recent output at the remaining steps, while retaining every state update of the unmodified sampler. FoH requires neither retraining nor modifications to the model architecture or update rule. Across five molecular generators, FoH reduces fresh-output computations by 24.0-66.8% on QM9 and 22.6-60.0% on GEOM-Drugs, with a mean absolute change of 0.52 percentage points in the corresponding primary molecular-quality metrics. FoH also provides additional efficiency gains when combined with GAGA, indicating that FoH constitutes a complementary axis for accelerating 3D molecular generation.

---


### 140. [Revisiting Point Cloud Representations Across Heterogeneous Sensors](https://arxiv.org/abs/2612.30305)

**<font color=#1a73e8>作者：</font>** Laurenz Reichardt, Mario Speckert, Alexander Musiat 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> This work empirically investigates point cloud data representations and fundamental learned operators for deep learning based 3D object detection across four sensor types: stereo cameras, Time-of-Flight (ToF), LiDAR, and 3+1D radar. The objective is to determine which design choices perform best for each sensor modality and to provide actionable guidance for neural network architectural decisions that address the cross-sensor domain gap in point cloud perception. To achieve this, we construct a unified experimental meta architecture that standardizes model design, training settings, and model capacity. Experiments are performed on thirteen operator variants using indoor and outdoor point cloud data. The results show that the optimal representation and operator depend strongly on point cloud density and distribution. Sparse convolution on uniform cubic voxels performs best in dense indoor environments, whereas kNN based operators on unstructured point clouds achieve the strongest results in sparse outdoor settings. These findings provide the first controlled cross-sensor comparison of core point cloud representations and offer practical guidance for designing models that generalize across heterogeneous sensing modalities.

---


### 141. [Guiding ML Research Agents through Effect Prediction and Observation](https://arxiv.org/abs/2612.30312)

**<font color=#1a73e8>作者：</font>** Han Guo, Peijia Qin, Ruiyi Zhang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Autonomous machine-learning research agents optimize models through iterative code modifications, relying on scalar validation scores to guide exploration. A validation score reveals whether performance changed, but not whether the edit achieved its intended effect, leaving agents unable to separate flawed ideas from uncalibrated implementations. We introduce EffectPreconception, a framework that separates the predicted effect of an edit from its performance outcome. Before execution, the agent states an explicit, testable prediction about the observable behavior the edit should induce. When domain decompositions or accumulated observations support it, an outcome relation maps this predicted effect to an expected change in validation score. After execution, EffectPreconception checks the measured effect against the prediction and records the result in a persistent evidence ledger that informs every subsequent proposal, including evidence from discarded candidates. We evaluate EffectPreconception on Autoresearch, MLE-bench Lite, and PostTrainBench. On Autoresearch, it reduces mean best validation bits per byte from 0.9501 to 0.9404 across three runs with Sonnet 5. Applied to MLEvolve, it increases the mean gold-medal rate on MLE-bench Lite from 56.1\% to 65.2\% with Opus 5. These results demonstrate that evaluating targeted structural effects alongside validation performance provides substantially better guidance for autonomous research agents than score-only feedback or direct score prediction.

---


### 142. [Fast Normal Integration for Photometric Stereo Using Coarse-to-Fine Meshing](https://arxiv.org/abs/2612.30313)

**<font color=#1a73e8>作者：</font>** Moritz Heep, Florian Bernard  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Normal integration is a fundamental but computationally demanding step in photometric stereo. While recent mesh-based techniques have successfully mitigated the scaling issues of dense pixel grids by employing adaptive triangle meshes, they now suffer from a new bottleneck. By adopting a top-down strategy -- starting with a high-resolution grid and successively removing redundant vertices -- these methods spend a significant part of their total runtime on mesh generation rather than the integration step itself. In this paper, we propose a novel, coarse-to-fine adaptive meshing framework that resolves this overhead. Our method initially constructs a very low-resolution Conforming Delaunay Triangulation of the foreground contour and progressively refines the mesh from the bottom up, guided by quadric error metrics. Because the final mesh resolution is approached from below, our algorithm processes significantly fewer vertices during the intermediate stages. This structural shift drastically accelerates the mesh creation phase while preserving the state-of-the-art runtime benefits and geometric fidelity of mesh-based normal integration.

---


### 143. [xFract: An Agent-Driven Approach for Detecting Pathological Fractures in Paediatric Radiology Reports](https://arxiv.org/abs/2612.30330)

**<font color=#1a73e8>作者：</font>** Sebin Sabu, Ryan Howard, Nuwanthi Yapa Mahathanthila 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Continuous monitoring of rare patient-safety events, such as inpatient pathological fractures, is critical for healthcare Quality Improvement (QI) but severely constrained by the reliance on manual auditing of free-text radiology reports. At Great Ormond Street Hospital (GOSH), standard incident reporting historically under-captured true fracture incidence, while severe class imbalance (4% prevalence) rendered traditional supervised learning approaches ineffective. In this paper, we present xFract, an Agentic AI system deployed and piloted within the hospital setting to autonomously identify inpatient fractures from unstructured paediatric radiology reports. The system includes a clinician-facing user interface application that displays evidences, clinical reasoning, and potential fractures identified within reports. Clinicians and the QI team then review and approve these findings. The piloting phase demonstrates that the system reduced monthly clinician validation time from around three days to one hour while maintaining the level of data completeness required for statistical process control. We also provide an interactive demonstration application that showcases the full end-to-end pipeline using synthetic paediatric radiology reports within a replica clinician interface. This allows users to explore agent-driven reasoning chains, NLI-based safety guardrails, and human-in-the-loop verification, illustrating a highly generalisable approach for unlocking unstructured data in healthcare quality improvement.

---


### 144. [Towards Faithful Benchmarking for On-the-Fly Category Discovery: Semantic Preservation, Online Dynamics and Temporal Auditability](https://arxiv.org/abs/2612.30332)

**<font color=#1a73e8>作者：</font>** Bohan Zhang, Ceteng Fu, Weidong Tang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> On-the-Fly Category Discovery (OCD) requires models to recognize known classes while discovering novel categories from a continuously arriving test stream. However, existing protocols largely inherit Hungarian-style evaluation from NCD and GCD, treating pre-established known-class outputs and newly created novel clusters as equally permutation-invariant. Such post-hoc relabeling can reinterpret committed known-class decisions, weaken penalties for known-novel routing errors, and conceal failures at the discovery boundary. Moreover, endpoint-only scores overlook the sequential nature of OCD. We therefore propose an AAUC-based online evaluation protocol that preserves known-class output identities, restricts Hungarian matching to anonymous novel clusters, penalizes missed and false discoveries through union-based evaluation, and measures performance throughout the stream using AAUC-H. A paired re-evaluation of six representative methods on seven benchmarks substantially changes their rankings and exposes boundary collapse, category fragmentation, excessive merging, and online degradation overlooked by conventional metrics. To further mitigate concerns about test-category overlap with vision-language pretraining data, we construct BYD-NEV-OCD-2023, a fine-grained dataset comprising vehicle categories introduced after the release of widely used pretrained backbones and curated through automated filtering, deduplication, and multi-round manual verification. Together, our protocol and benchmark provide a more faithful and reliable foundation for evaluating OCD.

---


### 145. [Higher Order Gaussian Splatting](https://arxiv.org/abs/2612.30342)

**<font color=#1a73e8>作者：</font>** Finn M. Sherry, Bart M.N. Smets  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Gaussian splatting is a technique initially developed to reconstruct 3D scenes from 2D views and to allow real-time rendering of these scenes. Since its introduction in 2023, many extensions have been proposed. Recently, splatting has been used to generate sparse representations of dense data by directly fitting on that data, removing the multi-view reconstruction aspect. These representations can be used in manifold ways, including for compression and real-time rendering. Another interesting application of splatting is as representations that are more geometrically interpretable than a dense grid. The transformer architecture is a natural choice for processing splats, where splats can be treated as tokens. Since the cost of the attention mechanism scales quadratically in the number of tokens, it makes sense to increase the complexity of individual splats so that the same reconstruction quality can be achieved with fewer splats.
Taking inspiration from Gaussian-Hermite moments and the Hermite transform, we introduce higher order Gaussian splatting (HOGS). Gaussian splats are multiplied by stacks of Hermite polynomials, which can represent primitive shapes such as blobs, edges, and lines. We test HOGS on a 2D and a 3D super-resolution task; the addition of the higher order polynomials improves the reconstruction quality at equal splat count.

---


### 146. [Native Sparse DeltaNet: Scaling Recurrent State via Hardware-Aligned Paging](https://arxiv.org/abs/2612.30355)

**<font color=#1a73e8>作者：</font>** Lele Yang, Muxi Diao, Zhonghao Yan 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Linear attention compresses sequence history into a fixed-size recurrent state, enabling linear-time processing yet bounding long-context recall. Sparse recurrent memory expands state capacity without increasing per-token computation, but row-wise addressing introduces scattered memory accesses that limit hardware efficiency. We introduce Native Sparse DeltaNet (NSD), a purely recurrent, linear-time architecture that organizes recurrent memory into hardware-aligned 4 KiB matrix pages and shares a learned within-page update direction across selected pages. To mitigate associative interference, NSD separates read-only pretrained memory from zero-decay, copy-on-write session memory and gates session updates with local prediction residuals. We derive an exact block-sparse WY algorithm for parallel training. Our analysis predicts that doubling the number of memory rows or halving the write rate doubles the memory horizon at fixed mean write strength. At 0.13B and 0.4B, NSD achieves the highest mean zero-shot accuracy across ten benchmarks. At 64K, our 1.3B model pretrained on 4K-token sequences raises mean RULER answer-token accuracy from 20.9% to 53.0% and lowers PG19 perplexity from 44.99 to 40.52 relative to 3:1 KDA + Full GQA. In single-needle retrieval, peak GPU memory stays at 10.56 GiB as the sequence grows from 128K to 10M tokens. Finally, 4 KiB-aligned paging accelerates block-sparse WY training by 5.9x and enables host-resident session decoding, cutting GPU memory by up to 85% while retaining over 96% of GPU throughput.

---


### 147. [Disentangling Photometric Rendering from Domain Shift in Wireless Capsule Endoscopy Lesion Detection](https://arxiv.org/abs/2612.30358)

**<font color=#1a73e8>作者：</font>** Yihao Wen, Jun Zeng  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Color calibration and contrast enhancement are widely applied to wireless capsule endoscopy images to improve visual readability, yet their true impact on deep neural lesion detectors remains unclear because rendering changes are routinely confounded with train-test domain mismatch. We disentangle these factors through a controlled, multi-seed benchmark on the SEE-AI dataset across convolutional and Transformer detectors, systematically evaluating photometric renderings, local Laplacian enhancement, and augmentation strategies. Under matched training and testing, the tested photometric renderings have negligible impact on detection accuracy, remaining within random-seed variance; in contrast, cross-rendering mismatch triggers a 57-67% collapse in average precision. Frozen foundation-model probes clarify this dissociation: endoscopy-pretrained EndoViT remains nearly invariant across renderings, varying by only 0.005 in area under the receiver operating characteristic curve, whereas general-domain DINOv2 stays discriminative but less stable, consistent with detector-level distribution shift rather than lost patch-level lesion cues. At inference, retraining-free CIELAB quantile alignment outperforms feature-level test-time adaptation baselines, preserving in-domain accuracy within tolerance and recovering up to 0.25 average precision on invertible shifts, while failing on local nonlinear contrast enhancement. At training time, dynamic per-epoch calibration-manifold augmentation outperforms standard hue-saturation-value jitter by over 0.10 in cross-rendering average precision at 0.97 retention and avoids its bleeding-detection degradation. Finally, constrained local detail enhancement faces a tight trade-off against lesion color deviation, and matched-sensitivity evaluation shows that fixed confidence thresholds invert cross-architecture false-positive rankings by 4-6x.

---


### 148. [EAGLE: Scalable Privacy-Preserving Graph-based Anomaly Detection with Practical Cross-silo Partitioning](https://arxiv.org/abs/2612.30363)

**<font color=#1a73e8>作者：</font>** Chenang Li, Yu Zheng, Tianyi Liu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Graph-based anomaly detection (GAD) is critical for high-stake applications like financial fraud detection and network intrusion detection. However, the graph data involved often contains sensitive relational patterns (e.g., transaction networks, communication topologies) that risk exposing private interactions when processed by conventional detection systems. To address the privacy concerns in GAD applications, we introduce EAGLE, an end-to-end framework for privacy preserving GAD computations using secure multiparty computations (MPC). EAGLE provides a PyTorch-style user-friendly front-end to implement various GAD computations. Various MPC protocols are encapsulated under the front-end, with optimizations and generalizations based on data partitioning in GAD applications to reduce the overhead. GPU acceleration is further utilized to improve the performance of EAGLE.
Thorough experimental evaluations show that EAGLE can efficiently support multiple GAD tasks, including both the training and the inference of node classifications and edge classifications on different settings of partitioning. To train a graph convolutional network (GCN) for node classifications on a large graph with 12K nodes and 520K edges, EAGLE only takes more than one hundred seconds per epoch to execute over 10 parties. EAGLE demonstrates substantial efficiency improvements over prior work such as CoGNN, while providing stronger privacy guarantees and supporting more complicated GAD computations.

---


### 149. [Image2MUA: Generative Modeling of Trial-Level Macaque MUA with Area Structured Visual Expert Routing](https://arxiv.org/abs/2612.30364)

**<font color=#1a73e8>作者：</font>** Yifei Jiang, Mingliang Xu, Shaocheng Ma 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> We introduce Image2MUA, a conditional rectified flow model that generates joint multi-unit activity (MUA) in macaque primary visual cortex (V1), visual area V4, and inferior temporal (IT) cortex from one response per training image. Population self-attention models coordinated trial variability, while factorized visual expert routing combines channel preferences with image-dependent adjustments to mix visual representations for each channel. Across two macaques, generated responses capture marginal trial distributions, normalized cross-channel cofluctuation patterns, and both average and image-dependent covariance; their averages outperform the evaluated deterministic encoding baselines. Compared with deterministic regression, Gaussian outputs, and diffusion on the same visual and routing backbone, Image2MUA improves mean prediction, marginal distribution fidelity, and average covariance. Channel and image routing achieves the closest match to stimulus-specific covariance among the routing settings. Strikingly, Image2MUA discovers distinct and highly reproducible visual feature preferences across V1, V4, and IT, and this organization persists after explicit cortical area embeddings are removed. Together, these results establish Image2MUA as a unified generative model of mean neural responses and structured trial-to-trial variability, while revealing systematic organization in how visual representations align with cortical areas.

---


### 150. [Derivative-relaxed Generalized Linear Bandits](https://arxiv.org/abs/2612.30368)

**<font color=#1a73e8>作者：</font>** Tianshuo Zheng, Ting Wu, Zhi-Hua Zhou 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Generalized linear bandits (GLB) involve sequential decision-making with nonlinear reward responses. We study this problem under heavy-tailed reward noise, assuming only a bounded $(1+\varepsilon)$-th moment for some $\varepsilon\in(0,1]$. A common assumption in existing GLB analysis is that the link derivative has a known lower bound $\kappa>0$, which rules out responses that seem locally flat. Building on the extended Huber method, we propose a derivative-relaxed variant DR-EHM that calibrates its adaptive scaling through finite-difference increments rather than point-wise derivative bounds. We also eliminate the link's differentiability and present another definition of $\kappa$. When $\kappa$ exists, DR-EHM attains a near-optimal regret bound of order $\widetilde{\mathcal{O}}(d^{3/2}T^{1/(1+\varepsilon)})$; even when the derivative vanishes, it retains sublinear regret of order $\widetilde{\mathcal{O}}(d^{3/2}T^{1-\varepsilon/[C(1+\varepsilon)]})$ for some exponent $C>1$. Here $d$ is the feature dimension and $T$ is the time horizon. The algorithm preserves one-pass updates, and its total time complexity is $\mathcal{O}(d)$ per round, independent of $T$. Numerical results are consistent with our theoretical analyses.

---


> [!TIP]
> 当前位于：**101-150**（第 3/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | **101-150** | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-288](./part-06.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
