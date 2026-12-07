# 📦 其他研究 | 2026年12月07日

> 本类共 **323** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**101-150**（第 3/7 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | **101-150** | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-323](./part-07.md)

---

### 101. [Can Graph Neural Networks Learn Colorful $k$-Path?](https://arxiv.org/abs/2612.05095)

**<font color=#1a73e8>作者：</font>** Xingzhi Dai, Yaqiao Li, Bingkai Lin 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Many graph dynamic-programming algorithms update the state of each vertex from the states of its neighbors, in the same local form as message passing in graph neural networks. We ask whether this shared local update structure is sufficient for a GNN to learn a dynamic-programming task from final labels alone, without supervision of intermediate DP states. We study this question for the colorful k-path problem. Given a k-colored graph and a vertex v, the goal is to decide whether there is a colorful path on k vertices ending at v. We analyze a Max-GNN initialized with random Gaussian weights, followed by a fixed random ReLU feature map and a trainable linear readout.
Our first result shows that, for a sufficiently large hidden dimension, the random Max-GNN assigns different vectors to vertices with different local patterns. We formalize these patterns as Max neighborhood-unfolding types. Our second result shows that, after the random ReLU map, the corresponding vectors of these types become linearly separable under arbitrary binary labels. Consequently, for any $L\ge 1$ and any binary target function on the supported depth-L types, a training sample containing every supported type is sufficient for gradient descent on the final linear readout to eventually attain zero training classification error and correctly classify every input whose depth-L type is supported. The colorful k-path task is the special case $L=k-1$. We also construct an explicit type-level target for which a tower dependence of the hidden width is unavoidable, even with trained intermediate layers and arbitrary real parameters. This width lower bound is unconditional.

---


### 102. [Non-Equilibrium Steady State Flow Model](https://arxiv.org/abs/2612.05097)

**<font color=#1a73e8>作者：</font>** Zhihao Qian, Huan Wang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We propose the Non-Equilibrium Steady State Flow Model (NessFlow), a novel generative paradigm motivated by non-equilibrium steady-state thermodynamics. Unlike diffusion-based models, which learn a time-dependent transport between distributions, NessFlow learns a field that preserves a stationary distribution while sustaining a nonzero probability flow. Our method enables generative world modeling without nesting multi-step diffusion sampling within long-horizon autoregressive rollouts. To enable tractable training, we introduce NessFlow Matching, an asymptotic matching criterion for learning NessFlow dynamics from discrete data trajectories. Extensive experiments show that our method achieves state-of-the-art efficiency with competitive trajectory fidelity and visual quality in generative world modeling.

---


### 103. [Localized Hebbian Learning Stability of Large-Scale On-line Active Learning Systems](https://arxiv.org/abs/2612.05101)

**<font color=#1a73e8>作者：</font>** Shuiwen Shen, Xiaodong Zhu, Honglei Zhang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Localising prediction error transforms the stability analysis of deep online learning from a globally coupled problem into one defined at the level of individual layers. This matters for deployed systems such as autonomous vehicles and robots, where sensory conditions change continuously and labelled targets are unavailable at run time. In conventional adaptation driven by error signals, an output residual must travel through many nonlinear layers before internal parameters can be updated, making convergence difficult to certify. This paper develops a local stability theory for online active learning systems in which each layer is corrected by its own mismatch. The local mismatch decouples the hierarchy, assigns each layer a Lyapunov energy that cannot increase, and extends stability from one representative layer to the entire system. A network based on predictive coding provides a concrete realisation: states in higher layers generate descending predictions for lower layers, where local errors are evaluated against ascending feedforward estimates. Through variational free energy minimisation, the same construction separates rapid representation inference from slower parameter learning and links prior protection to the Fisher metric. With strictly monotonic activations in hidden layers and sensing that evolves continuously in time, the resulting stability certificate remains independent of network depth and parameter count.

---


### 104. [MMSearchArt: Training Unified Multimodal Deep Research Agents with Scalable Synthetic Task Mixtures](https://arxiv.org/abs/2612.05121)

**<font color=#1a73e8>作者：</font>** Xiaohan Yu, Liyan Liu, Xiangnan Chen 等 21 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Multimodal deep research agents extend internal knowledge with diverse external information sources. Their effectiveness depends on three core capabilities: visual grounding, cross-modal evidence seeking, and evidence organization and presentation. These capabilities underpin a broad spectrum of tasks, from targeted visual question answering to open-ended research. However, existing systems predominantly focus on task-specific optimization and predefined workflows, limiting their adaptability across tasks and environments. We present MMSearchArt, a unified multimodal deep research agent that develops these generalizable research capabilities to address heterogeneous information needs and satisfy task-specific requirements. To this end, we develop a vision-in-the-loop data synthesis framework that generates both visually objective answering and open-ended research tasks spanning diverse cross-modal reasoning patterns. We synthesize long-horizon tasks through dependency-aware compositional visual reasoning and employ environment-first synthesis to generate research tasks and rubrics from topic-specific workspaces. We further develop an effective post-training recipe integrating trajectory synthesis and quality assessment, mixed-task supervised fine-tuning, and mixed-task reinforcement learning across multiple harnesses. The reinforcement learning stages incorporate both rubrics based pointwise and pairwise reward signals to provide complementary feedback for policy optimization. Extensive evaluation on multimodal question-answering and open-ended research benchmarks demonstrates that MMSearchArt achieves state-of-the-art performance among frontier post-trained models and outperforms closed-source baselines.

---


### 105. [Fixed-Point Smoothing for Group-Wise Quantization](https://arxiv.org/abs/2612.05140)

**<font color=#1a73e8>作者：</font>** Ba-Thinh Lam, Tam Ngoc-Bang Nguyen, Jingyi Xu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Smoothing enables low-bit quantization of diffusion transformers by scaling down each input activation channel while scaling up its corresponding weights. Existing methods determine the smoothing scale of each channel independently, using only that channel's statistics. Under group-wise quantization, however, multiple channels share a quantization scale, so rescaling one channel can change the quantization error of others in the same group. To account for this dependency, we formulate the minimization of the expected squared output quantization error as a fixed-point problem over the smoothing scales of all channels within each group. We then develop a training-free iterative algorithm that refines these scales jointly. The resulting scales consistently reduce output quantization error relative to existing heuristics across layers with different functions and at different block depths. This also translates to improved generation quality over existing methods across multiple model architectures and benchmarks for both image and video generation.

---


### 106. [Rethinking the Final Update: Recovering Quality in Few-Step Diffusion with Distilled Students](https://arxiv.org/abs/2612.05142)

**<font color=#1a73e8>作者：</font>** Jing Wang, Dehui Lin, Chen Liu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> In few-step text-to-image diffusion, DDIM, DPM-Solver++ and flow-matching Euler end with an update that returns the denoiser's posterior-mean estimate, averaging out the detail the last noisy latent leaves undecided. Keeping the preceding trajectory fixed and replacing only this update by the ODE solution from the same latent closes 14-48% of the four-step HPSv2.1 gap to a long run on SD1.5, SDXL, SD3 and FLUX.1-dev, yet removes only 2-8% of the squared distance to the long run's image: the last update mainly decides how well the image is rendered. A distilled student approximates this solution in one evaluation. Our Student Finish (S-Finish) keeps the teacher's first N-1 updates and computes the last with the model's public distilled student, without training or added network evaluations. Blind human raters preferred S-Finish over the teacher's own last update on held-out prompts in 85% and 87% of non-tie judgements on SD1.5 (Hyper-SD, LCM) and in 64% on SD3, and it raises HPSv2.1 by 0.008-0.038 on all four models. At equal cost, the student alone scores higher on learned preference, but on SD1.5 S-Finish stays closer to real photographs: on held-out COCO prompts, seven evaluations with the Hyper-SD finish reach the KID of the 50-evaluation teacher.

---


### 107. [Rank as a memory dial: structure and limits of low-rank echo state networks](https://arxiv.org/abs/2612.05144)

**<font color=#1a73e8>作者：</font>** Jongha Jeon, Jinhyung Kim  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We study echo state networks whose recurrent matrix is a fixed random matrix of rank $r$ much smaller than the number of neurons $N$, $W=UV^\top$, with only the linear readout trained. The $r$-dimensional latent state $z=V^\top x$ obeys a closed recursion, as is known for low-rank recurrent networks; we work out what this implies for reservoir computing. The echo state property of the reservoir is equivalent to that of the latent recursion. For every trajectory, $N-r$ conditional Lyapunov exponents equal $\log(1-a)$, where $a$ is the leak rate, and the remaining ones are those of the latent recursion. In closed loop the network is an autonomous map of dimension at most $r+d$, with $d$ the output dimension, so the signals it generates have delay-reconstruction dimension at most $r+d$ for any $N$. The linear memory capacity is at most $r+d_{\mathrm{in}}$. In a benchmark on eight tasks, with hyperparameters selected on validation data and performance measured on thirty fresh seeds, low rank has lower one-step error than full-rank reservoirs on two tasks, higher on three, and is indistinguishable on the rest. The wins occur where the task needs no memory: a network without recurrence performs as well or better there, and fails on the tasks where low rank loses. With scalar observation of the Lorenz and Rössler flows, free-running networks below the rank required by the dimension bound collapse to fixed points or periodic orbits. On memory tasks, delay-line models without recurrence outperform every reservoir we tested. The rank therefore acts as a control of memory, not as a general improvement.

---


### 108. [Forecasting Seismic Wavefields with Latent Flow Matching for Earthquake Early Warning](https://arxiv.org/abs/2612.05146)

**<font color=#1a73e8>作者：</font>** Yang Wang, Dongwei Lyu, Soon Hoe Lim 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Earthquake early warning requires accurate forecasts of ground shaking from seismic observations collected shortly after rupture onset. Forecasting large earthquakes is particularly challenging because the rupture may still be evolving and representative training data are scarce. We introduce GenWaveCastNet, a generative model based on latent flow matching that learns a conditional distribution of future seismic wavefields. To reduce computational cost, we learn a compact spatiotemporal representation of wavefield blocks using an autoencoder with a flow-matching decoder. A second flow-matching model generates successive blocks autoregressively in latent space, allowing us to sample long wavefield sequences. Trained only on small point-source earthquakes, GenWaveCastNet generates 100 s forecasts from 15.6 s of observations. Our model achieves lower wavefield prediction errors than the baselines on both held-out point-source earthquakes and larger finite-fault earthquakes spanning M4.5-M7.0. We also obtain more accurate estimates of peak ground velocity and its timing across most tested scenarios.

---


### 109. [MindPrism: Faithful fMRI-to-Image Reconstruction through Structured Conditioning and Initialization](https://arxiv.org/abs/2612.05150)

**<font color=#1a73e8>作者：</font>** Yoohwan Hwang, Sangmin Jo, Wootaek Jeong 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> While recent generative models have enabled highly realistic image reconstruction from functional magnetic resonance imaging (fMRI), these models frequently generate plausible hallucinations that miss the precise objects and regional content of the original stimulus. To bridge the gap between realism and faithful stimulus recovery, we propose MindPrism. Our framework addresses this challenge through two key innovations: structured visual conditioning and frequency-aware generation. First, MindPrism decomposes the semantic condition into overall scene semantics, decoded through readable and correctable coarse-to-fine categories, and spatially specific token residuals, capturing both what objects are present and where they are located. Second, we introduce Frequency Split Initialization, which selectively attenuates low-frequency noise applied to the decoded low-level latent. This preserves recovered composition and color cues without sacrificing the generative prior's ability to refine high-frequency details. Extensive experiments on the Natural Scenes Dataset demonstrate that MindPrism achieves state-of-the-art performance across all ten quantitative metrics. Furthermore, test-time interventions validate that our token residuals explicitly govern spatial object placement, confirming MindPrism's highly interpretable and structurally faithful decoding capabilities.

---


### 110. [Hyan: State-Adaptive Hidden Perturbations for Efficient Ensemble Weather Forecasting](https://arxiv.org/abs/2612.05152)

**<font color=#1a73e8>作者：</font>** Tengyuan Liu, Lei Liu, Hongwei Zhao 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Reliable weather forecasting requires both accurate predictions and calibrated uncertainty estimates, yet diffusion-based ensemble methods often incur high inference costs due to iterative sampling. We propose Hyan, an efficient ensemble weather forecasting model that generates stochastic forecasts through state-adaptive perturbations of intermediate representations, and Hyan DE, its deep-ensemble variant. At each injection layer, a lightweight bottleneck network predicts mixing coefficients from local latent features, producing spatially varying perturbations conditioned on the atmospheric state. Hyan requires only one forward pass per ensemble member at each forecast step. On WeatherBench2 at $1.5^\circ$ resolution, Hyan DE reduces CRPS by an average of 8.22% relative to IFS ENS over the first five forecast days and achieves performance competitive with ArchesWeatherGen at only 10.51\% of its inference cost. Ablation experiments support the benefits of state conditioning, while visualizations show that perturbation intensity exhibits distinct spatial patterns across initialization times, with some correspondence to the underlying atmospheric state. Typhoon track experiments further demonstrate Hyan's generalization to extreme weather conditions.

---


### 111. [Semantic Token Ordering for Faithful Video Diffusion Acceleration](https://arxiv.org/abs/2612.05158)

**<font color=#1a73e8>作者：</font>** Qinfeng Xiao, Chenhan Jiang, Hui Liu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Training-free sparse attention accelerates video diffusion, but position-based blocks ignore visual content, while feature clusters either fit GPU tiles poorly or split coherent regions. We introduce SemCurve, which decouples semantic grouping from execution by ordering post-RoPE queries and keys along 1D semantic curves. Minimum-spanning-tree traversal and within-cluster seriation keep fixed-size blocks and pages coherent across cluster boundaries for unmodified paged attention kernels. A key-variance correction improves skipped-page compensation, and error-aware routing reserves budget for poorly compensated pages. Under classifier-free guidance (CFG), our coherent routing strategy shares pass-averaged semantic curves and unites per-pass page selections. This mitigates error amplification without dropping pass-specific pages. On 720p HunyuanVideo and Wan2.2, SemCurve improves PSNR against the dense video by 0.48--1.76dB over the strongest baseline, at equal or higher speed than clustering baselines, and reaches 36.90dB at a 1.69x speedup on HunyuanVideo.

---


### 112. [Quantum Best Arm Identification with Limited Round of Adaptivity: Lower Bounds and Algorithms](https://arxiv.org/abs/2612.05168)

**<font color=#1a73e8>作者：</font>** Haoran Li, Chen Wang, Xuchuang Wang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Best arm identification, also known as pure exploration, is a fundamental problem in the multi-armed bandit (MAB) model. The problem has received attention from the quantum computing perspective, and recent quantum algorithms have achieved $O(n/\Delta_{[2]})$ query complexity for identifying the best arm with high constant probability. Here, and throughout, we use $\Delta_{[2]}$ to denote the mean reward gap between the best and second-best arms. Despite the quadratic speed-up in query complexity, all of these algorithms require $\Omega(\log(1/\Delta_{[2]}))$ or $\Omega(\log n)$ adaptive rounds that switch between quantum and classical computation. Motivated by the practical cost of adaptivity on quantum hardware, where each round incurs substantial resource overhead, we study quantum best arm identification with no or very limited adaptivity. On the lower bound side, we prove that any non-adaptive quantum algorithm must make $\Omega(n\log n)$ queries when $\Delta_{[2]}=O(1)$, establishing a separation between adaptive and non-adaptive algorithms. To complement this lower bound, we present an algorithm that identifies the best arm with high constant probability using $O(n/\Delta_{[2]})$ queries and only $\ceil{\logstar(n)}+1$ adaptive rounds. En route to the lower bound, we show that the instances and techniques used to prove adaptivity lower bounds for classical bandits, such as those of Agarwal et al. [COLT'17], do not extend to the quantum setting. As such, we adopt the polynomial method to prove our adaptivity lower bounds. To the best of our knowledge, this represents the first application of the polynomial method in this context, which may be of independent interest.

---


### 113. [A Geometric Analysis of Density and Amplitude Coupling in Classifier-Free Guidance](https://arxiv.org/abs/2612.05170)

**<font color=#1a73e8>作者：</font>** Nicolas Zilberstetin, Kuldeep Purohit, Mojtaba Sahraee-Ardakan 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Classifier-Free Guidance (CFG) is an essential tool for conditional generation with diffusion and flow-matching models, but at the high guidance scales where prompt alignment is strongest, it has two side effects. First, it changes the density of the samples, i.e., their likelihood under the model, and with it their level of detail, so that density controls can no longer set the detail independently of guidance. Second, it oversaturates the image. We show that guidance directly changes the density only through its component along the conditional score and, as previously observed, oversaturates the image through its component along the clean-image estimate, which increases the amplitude of that estimate. Existing methods correct at most one of these components, and since the two directions are not orthogonal, correcting one after the other partly undoes the first. We therefore project the update orthogonally to both at once, which yields Density-Decoupled CFG ($\text{D}^2$-CFG), in which the guidance scale controls prompt alignment without directly changing the density, and a separate quantile parameter controls the sample density. We prove that the decoupling is exact for Gaussian data and verify it with exact likelihoods in linear diffusion models of ImageNet. At high guidance scales on SDXL and SD3.5, $\text{D}^2$-CFG reduces oversaturation while matching or slightly improving prompt alignment, and improves FID at the highest scales, with no additional network evaluations. On SD3.5, the projection must be paired with a spherical retraction that controls norm growth; the retraction accounts for most of the improvement, and the projection adds a smaller gain on top.

---


### 114. [Online Planning for Continuous Robust POMDPs with Formal Guarantees](https://arxiv.org/abs/2612.05173)

**<font color=#1a73e8>作者：</font>** Elad Caduri Kalif, Vadim Indelman  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Partially Observable Markov Decision Processes (POMDPs) traditionally assume perfectly known transition and observation models, an assumption frequently violated in real-world applications. While Robust POMDPs mitigate this by optimizing against worst-case models, current solvers are strictly limited to offline, finite, and discrete domains. In this work, we present the first practical online planner for continuous-space Robust POMDPs with theoretical guarantees. Our framework systematically reduces the intractable continuous Robust POMDP into a computationally solvable problem through three bounded transitions. First, we formalize the Robust Belief MDP to establish equivalence with the original Robust POMDP. Second, we replace intractable belief transition uncertainties with a dual-optimizable, ball-based uncertainty set. Third, we introduce the Robust Particle-Belief MDP, utilizing a nominal particle belief transition model to bypass the theoretical Bayesian update. We provide rigorous suboptimality bounds at every stage of this reduction. By combining these theoretical bounds with an online Robust MDP algorithm we develop, we deliver the first online Robust POMDP planner for continuous state and observation spaces with formal guarantees.

---


### 115. [AwakenWM: Scaling Video World Models by Eliciting Broad Visual Dynamics](https://arxiv.org/abs/2612.05175)

**<font color=#1a73e8>作者：</font>** Shuyu Wang, Bin Chen, Jiahao Zhan 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video world models predict future video frames conditioned on current visual state and input actions. Many approaches adapt pretrained video models into interactive video world models by fine-tuning them on some carefully curated action-labeled videos. However, acquiring such data often requires costly scene construction, data collection, and annotation, limiting scene diversity and generalization to unseen new environments. To address this challenge, we propose AwakenWM, which combines the Broad-to-Precise (B2P) training framework with a World-Oriented Agentic Data Engine (W-ADE) to scale up video world model training by awakening and transferring the broad visual dynamics knowledge from general-purpose models. To exploit this knowledge for training, W-ADE uses coverage-guided exploration to identify underexplored combinations of scenes and intended actions, then directs general-purpose models to generate videos for them. Within B2P training, a Broad Dynamics Learning (BDL) stage first learns broad visual dynamics priors from these videos, and Precise Action Alignment (PAA) subsequently aligns these priors with input actions using limited precise action supervision. Experiments exhibit that scaling W-ADE-generated BDL data consistently improves continuous control in unseen scenes under fixed precise action supervision, establishing an effective scaling axis beyond costly action-labeled data. With only 780 hours of training videos, our AwakenWM achieves competitive performance on WBench, while delivering 2.8 times data efficiency of representative previous method SolarWM. Project page: this https URL.

---


### 116. [Can Representation Diagnostics Guide Further Training?](https://arxiv.org/abs/2612.05179)

**<font color=#1a73e8>作者：</font>** Ji Dai, Jiayi Li, Zihan Zhou 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Improving a trained model involves choosing which components to update and whether to change the training objective. Probes can estimate task variables from learned representations, but whether such diagnostics can inform these choices remains unclear. We compare alternative training procedures from the same checkpoints under specified budgets. In physical prediction, models with similar initial prediction errors and linear probe scores for the drag coefficient respond differently to an additional loss that encourages representations of histories from the same system to agree. At matched update counts, this loss reduces mean prediction error by 65.4% relative to continuation without it in models pretrained to align incorrectly paired histories from different systems. Models pretrained to align histories within a single rollout gain little from the loss. The large gain is absent under another training configuration despite low initial linear probe scores. During encoder updates in mismatched models, drag becomes easier to decode while prediction error temporarily rises. In within-rollout models, training the predictor alone improves prediction with the representation fixed. In offline control, decoded task directions support higher returns through separately trained reference policies, while adaptation gains for the original policies vary across training procedures and budgets. In physical prediction and in-context regression, adding diagnostic features to selectors using task performance, reference information and training progress does not reliably improve procedure selection. Diagnostics for further training should be judged by the outcomes they predict and the decisions they improve.

---


### 117. [Placement Matters: Retention-Aware Frequency-Support Windows for Fourier-Domain Parameter-Efficient Fine-Tuning](https://arxiv.org/abs/2612.05180)

**<font color=#1a73e8>作者：</font>** Likhith Gopisetty  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Parameter-efficient fine-tuning adapts a pretrained model to a new task while keeping its weights frozen, but the adapted model can still lose behavior it had on its pretraining distribution. Fourier-domain adapters such as FourierFT learn a small set of discrete Fourier transform (DFT) coefficients and reconstruct the weight update with an inverse 2-D DFT. They usually choose the learnable frequency locations uniformly at random over the whole frequency grid, or bias them using downstream accuracy alone. We ask a narrower question: at a fixed coefficient budget, does where the learnable coefficients are allowed to live affect how much pretrained behavior is degraded? We restrict the learnable coefficients to a frequency-support window, defined as a Cartesian product of circularly wrapped intervals around a configurable center frequency, and sample a fixed number of coordinates from it with a stored per-layer seed. On RoBERTa-base adapted to SST-2 (294,912 adapter parameters, five paired seeds), each of four windows centered away from zero frequency lowered the increase in pseudo-negative-log-likelihood on a fixed WikiText-2 probe by 12.4-14.7% relative to the zero-centered window. All five seeds favored the shifted window in every comparison (paired t = 4.07-11.03, df = 4; each comparison statistically significant). SST-2 accuracy stayed between 93.26% and 93.90%. The effect was a step-down followed by a plateau rather than a monotonic trend, and a RoBERTa-large run showed no statistically significant placement effect under the tested settings. We also describe a retention-aware procedure for selecting a placement, an optional load-time check that can reject adapters whose stored frequency coordinates do not match, and extensions that move the window during training.

---


### 118. [AreaCatcher: Microgesture-Based Quasi-mode Parallel Multi-selection for Gaze+Pinch](https://arxiv.org/abs/2612.05181)

**<font color=#1a73e8>作者：</font>** Jinwook Kim, Chaeeun Lee, Hemant Bhaskar Surale 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Multi-target interaction is essential to better support productivity in XR, yet the standard Gaze+Pinch model lacks seamless support for parallel multi-selection. Furthermore, while microgestures expand input expressivity, their practical integration with the primary Gaze+Pinch paradigm remains a critical gap in current research. To address this gap, we propose AreaCatcher, a set of techniques for entering quasi-modes and specifying a target area using eyes and hands alone. In a systematic user evaluation, we investigated the design space of three quasi-modes (semi-pinch, microgesture tap, and middle-finger pinch) paired with two area-selection approaches (hand-, gaze-pointing). The results revealed a clear speed-accuracy trade-off: the semi-pinch was the fastest but prone to false activations, and users strongly preferred pairing it with gaze-driven area definition, which maximized usability and significantly reduced hand movement, errors, and physical effort. We demonstrate its utility in rapid file management and object control scenarios. Overall, AreaCatcher advances XR productivity through efficient multi-target manipulation.

---


### 119. [Lip Readers Are Good Teachers but Blind Critics: Lip-Reading-Supervised Latent Diffusion for a Photoreal Digital Human](https://arxiv.org/abs/2612.05183)

**<font color=#1a73e8>作者：</font>** Kaloyan Chernev  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We make the mouth of a photoreal game-engine character (a MetaHuman) readable by fine-tuning a latent-diffusion lip-sync model, LatentSync 1.6, with the loss of an automatic lip reader. The lip reader scores a one-step estimate of the clean frames. Alongside it are a regulariser towards the stock model, a temporal term and a mouth reconstruction term. Two readers score the muted video: the optimisation reader (auto_avsr) and a judge from another model family (AV-HuBERT). Comparisons are paired per clip in reader likelihood, on test sets that are each read once and then retired. On 60 Harvard sentences, written by others and unseen during development, the plain render has 75%/78% word error (auto_avsr/AV-HuBERT), stock LatentSync 54%/67%, and the final system 22%/32%. A control trained identically but without the lip-reading term reads 68%/77%, against 21%/31% with it. The gain comes from the lip reader, not from adapting to the character. The readers are good teachers but blind critics. A person watching the outputs reported flicker, a twitch, a lack of expression and a smudged mouth interior. At the size first noticed, calibrated versions of these defects move the readers by at most 0.03 nats, against a fine-tuning gain of over 1 nat, and blurring the plain render's mouth makes it more readable. We trace the twitch to LatentSync's per-frame face alignment and fix it with temporal smoothing. Seams, stutter and the mouth interior are fixed with temporal co-denoising, native-rate rendering and a reconstruction term on renders lit to show the teeth, with no net loss of readability. The study covers one character, one voice and one non-blind viewer, with no human study. We document the full protocol and recipe, which used 73 US dollars of rented GPU time.

---


### 120. [CORE: Counterfactual Robust Expert Learning for Backdoor-Resilient Continual Learning](https://arxiv.org/abs/2612.05185)

**<font color=#1a73e8>作者：</font>** Keyu Lin, Qihe Liu, Fei Ye 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Continual learning enables models to acquire knowledge from sequential tasks while mitigating catastrophic forgetting, yet untrusted training streams expose such systems to persistent backdoor poisoning. Existing offline defenses do not jointly address poisoned-sample isolation, label recovery, knowledge retention, and task-agnostic inference. We propose Counterfactual Robust Expert Learning (CORE), a unified framework for backdoor-resilient class-incremental learning that operates without a trusted clean calibration set. CORE combines a frozen pretrained backbone with task-specific low-rank adaptation experts to isolate parameter updates across tasks. A Complementary Counterfactual Consistency Detection (CCCD) mechanism quantifies prediction and representation stability under spatial and structural perturbations, integrating both signals through an epoch-dependent schedule. A feedback-driven partitioning strategy adapts the detection boundary using the observed acceptance yield of pseudo-label updates, while a counterfactual voter reuses existing perturbed predictions to propose replacement labels with confidence-aware soft weights. Task-agnostic routing enables inference without supplied task identities under both post-hoc and online data-access protocols. Experiments on Split CIFAR-10, Split CIFAR-100, and Split Tiny-ImageNet across four attack protocols demonstrate that CORE preserves high clean accuracy while substantially reducing attack success rates. Architectural controls, offline-to-continual comparisons, and component audits further substantiate the role of sample purification while characterizing boundary behavior under clean and low-contamination regimes.

---


### 121. [Why Reconstruction Hurts Driving: Minimal Sufficient World-Action Models via Action-Sensitive Bisimulation Flow Matching](https://arxiv.org/abs/2612.05187)

**<font color=#1a73e8>作者：</font>** Jianxun Cui, Ping Wu, Tianhao Yang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> World-Action Models (WAMs) unify predictive world modeling with closed-loop policy generation for autonomous driving, yet prevailing pixel-level and unconstrained latent reconstruction objectives suffer from a severe objective mismatch in complex urban scenes. We propose MinSu-WAM, a decoder-free Minimal Sufficient World-Action Model replacing generative observation reconstruction with Action-Sensitive Bisimulation Metric (ASBM) contraction, deterministic information bottleneck regularization, decoupled residual rectified-flow latent dynamics, and zero-initialized residual world guidance. Modeling driving as an Exogenous-Endogenous Block MDP, we prove that observation reconstruction induces exogenous mutual information that strictly inflates Conditional Flow Matching (CFM) action velocity variance (Theorem 1), whereas an ASBM-contracted latent flow WAM admits a closed-loop suboptimality bound independent of exogenous dimension and entropy (Theorem 2). Auditing 850 real-world Occ3D-nuScenes scenes shows that 73.8% of temporal 3D dynamics stem from exogenous background; across real-world probing and 1,800 closed-loop MetaDrive evaluations, MinSu-WAM cuts CFM velocity variance by 2.82x and achieves the highest route completion (61.0%) and success rate (29.0%) at 248 Hz. By substituting generative observation fidelity with provably exogenous-invariant, control-sufficient latent geometry, this work establishes a principled foundation for safe, lightweight, and shift-resilient driving world models.

---


### 122. [Test-Time Backdoor Detection for GUI Agents by Visual Evidence Persistence](https://arxiv.org/abs/2612.05190)

**<font color=#1a73e8>作者：</font>** Zhifang Zhang, Weitong Chen, Olaf Maennel 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Graphical user interface (GUI) agents act directly on users' devices, making backdoor attacks that induce adversary-specified actions through visual triggers particularly harmful. Conventional defenses rely on costly post-training that can degrade agent performance, while existing test-time detectors struggle on GUI screens: clean and triggered steps can exhibit similarly stable outputs under perturbations and similarly concentrated attention. We find that these steps instead differ in their dependence on visual information: a backdoored GUI agent acts on a mere glimpse of the screen, with evidence for a triggered action persisting under strong suppression of screenshot attention, whereas evidence for a legitimate action fades. To quantify this finding, we introduce visual evidence persistence (VEP), defined as the expected log-likelihood gain of an action under suppressed visual attention relative to a screenshot-free baseline. Building on VEP, we propose Afterglow, a test-time detector that requires neither retraining nor access to poisoned data. It computes VEP for the predicted action type and click across several suppression factors, then uses a small set of unlabeled clean steps to bound the reference likelihood, standardize scores, and calibrate a detection threshold. Steps with abnormally high VEP are flagged for user review before execution. By measuring visual evidence that persists under suppression, Afterglow distinguishes backdoor activation from the concentrated attention needed for legitimate GUI actions. Extensive experiments across multiple GUI benchmarks, backdoor attacks, and model architectures and sizes demonstrate that Afterglow detects triggered steps more reliably than existing detectors.

---


### 123. [DLL: Deep Latent Learning via Layer-Wise Latent Supervision](https://arxiv.org/abs/2612.05195)

**<font color=#1a73e8>作者：</font>** Hengda Bao, Jingfei Fang, Qianyu Chen 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Traditional autoregressive predictive learning paradigms rely primarily on surface-level observable objectives, such as next discrete tokens or future continuous values. This paper argues that observable samples induce additional targets in the deep latent space, namely the contextualized representations embedded in deep layers. We propose Deep Latent Learning (DLL). DLL trains the model to simultaneously predict what the next observable target is and how that target should be represented in the deep latent space. We emphasize the necessity of supervising deep layer-wise representations, as deep layers leverage sequence-wide context through attention mechanisms far more effectively than shallow layers. To complement deep latent supervision, DLL introduces a self-purification module that anchors latent targets to the observables to prevent representation collapse. DLL yields robust improvements on established benchmarks across three domains, such as ImageNet-1K in computer vision, TableBench in natural language processing, and GIFT-Eval in time series forecasting.

---


### 124. [SARe++: Appearance-Aware 3D Fragment Reassembly with Online Diffusion Reinforcement](https://arxiv.org/abs/2612.05199)

**<font color=#1a73e8>作者：</font>** Hanze Jia, Chunshi Wang, Ziao Liu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Real-world fragment reassembly often requires both surface appearance and assembly-level structural feedback. However, existing generative methods remain largely geometry-centric, leaving texture cues under-exploited. They also suffer from a mismatch between training and evaluation, as local denoising or flow-matching objectives only indirectly reflect the quality of the final assembled object. We present SARe++, an appearance-aware and reward-optimized framework for 3D fragment reassembly. To address the lack of large-scale textured fragment data, we construct a geometry-preserving texture augmentation pipeline that adds surface appearance while preserving the original geometry, poses, and structural annotations. We further introduce SARe-Tex, a query-aligned geometry-texture conditioning mechanism that extracts and fuses geometric and texture tokens at the same surface query locations, allowing appearance cues to directly condition a query-point rectified-flow generator. To align generation with final reassembly quality, we propose Reassembly Reinforcement Fine-Tuning (RRF), a forward-process reinforcement strategy that scores complete candidate assemblies and uses assembly-level rewards to update flow-based reassembly generators. Experiments show that SARe-Tex improves over geometry-only and multimodal baselines on augmented and native-texture datasets. RRF further improves multiple flow-based reassembly backbones, and the full model achieves the best overall performance across diverse fragment reassembly settings. These results demonstrate the complementary benefits of input-side appearance cues and output-side assembly feedback for robust 3D fragment reassembly.

---


### 125. [Similarity Is Not Recurrence: Self-Normalized Occupancy Routing for Continual Offline Navigation](https://arxiv.org/abs/2612.05201)

**<font color=#1a73e8>作者：</font>** Chaofan Pan, Jiafen Liu, Xiangyu Jiang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Continual offline reinforcement learning needs to address whether an incoming dataset should reuse protected policy capacity or receive a new allocation, without online interaction or trajectory replay. Behavioral affinity can guide this decision, but a shared similarity scale often conflates transferable behavior with task recurrence. In this paper, we introduce self-normalized Occupancy Routing (OccRoute), a parameter-free boundary rule that compares where demonstrations travel against their task-internal coverage variation. The router keeps only compact spatial statistics and retains no trajectories, yet it recovers exact maze partitions across three standard full-batch navigation streams while allocating fewer policy copies than per-task expansion and outperforming adapted behavioral affinity criteria on partition recovery. Allocation and matched-copy controls separate the protection provided by copy diversity from the gain of recurrence-aware routing on occurrence-disjoint data, while a 25-task stream separates policy-copy scaling from per-occurrence mask growth in the protected backend. Together, these results establish occupancy routing as a lightweight recurrence statistic and clarify the coverage and backend conditions required for reliable long-horizon reuse.

---


### 126. [A General-Purpose Policy and Enforcement Layer for Secure Agent Tool Calls](https://arxiv.org/abs/2612.05202)

**<font color=#1a73e8>作者：</font>** Shincheol Lee, Chansu Han, Takeshi Takahashi  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> An agent acts by a tool call that can change the environment. For a secure tool call, a deployment needs a decision on that call before the environment changes. This paper proposes a general-purpose policy and an enforcement layer, placed on the path from the agent to the environment. The policy groups tools by effect, and a rule is written for each tool under its effect. The policy states whether the call is rejected, approved, or redacted, using the call, the user task, and the conversation, and enforcement applies that decision before the call can change the environment. The layer is not tied to a model, a benchmark, or a deployment. An organization or a benchmark can adopt it as a baseline and specialize it for its environment and the risk accepted there. The case study applies that policy and its enforcement to two existing benchmarks, AgentDojo and AgentThreatBench, and compares their utility and security under enforcement off, the baseline, with those under enforcement on. Each benchmark has its own tools and its own environment, and the case study evaluates one policy on both. Security rises on both benchmarks, and the rise is large where enforcement off was low, while utility remains, rises, or falls with the model and the task. On AgentDojo, the layer additionally measures the false allow rate (FAR) and the false deny rate (FDR), its own metrics for the tool call, beside utility and security.

---


### 127. [GraphDDR: Divide-Distill-Route Framework for Large-Scale Graphs](https://arxiv.org/abs/2612.05204)

**<font color=#1a73e8>作者：</font>** Mohit Meena, Yash Punjabi, Mahesh Chandran  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Training graph neural networks (GNNs) on web-scale graphs remains challenging due to both the computational demands of message passing and the structural heterogeneity of large graphs. Existing scalable approaches primarily address computational constraints through neighborhood sampling, propagation precomputation, graph partitioning, or distributed training, while typically optimizing a single model uniformly across structurally diverse regions. To address this limitation, we propose GraphDDR, a modular Divide-Distill-Route framework that integrates structure-aware partitioning, knowledge distillation, and sparse routing for scalable graph learning. In the Divide stage, GraphDDR introduces Structure-Regime Partitioning (SRP), which groups regions with similar connectivity patterns into balanced, locality-preserving partitions for parallel GNN teacher training. In the Distill stage, teachers within each structural regime are consolidated into a student expert through Upper Confidence Bound (UCB)-guided multi-teacher distillation, which adaptively selects informative supervision at low computational cost. Finally, the Route stage uses a lightweight sparse router to select relevant experts based on node features and connectivity information from a compact inter-partition graph, capturing cross-partition context without full-graph message passing. This decoupled design supports evolving real-world graphs by incorporating new experts while updating only the router and task head. Experiments on large-scale node classification and link prediction benchmarks demonstrate that GraphDDR achieves competitive or superior performance while reducing computational cost and memory consumption.

---


### 128. [PLSS-UDA: Pseudo-Label Self-Selection for Unsupervised Domain Adaptive Image Deblurring](https://arxiv.org/abs/2612.05207)

**<font color=#1a73e8>作者：</font>** Jie Zhang, Sishi Zhu, Xiao Luo 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Deep learning has driven significant advances in image deblurring, yet mainstream supervised methods heavily rely on labeled paired data and suffer from severe domain shift, leading to poor generalization on unseen target domains. To address these challenges, we propose PLSS-UDA, a Mean Teacher-based framework for unsupervised domain-adaptive blind image deblurring. To the best of our knowledge, this is the first work to systematically apply Mean Teacher-based pseudo-labeling to cross-domain deblurring. Specifically, we adopt a Mean-Teacher architecture to generate reliable pseudo-labels for unlabeled target domain data, enabling progressive and robust refinement of deblurring outputs across different domains. We present two core technical innovations to facilitate effective cross-domain learning: First, the Pseudo-Label Self-Selection (PLSS) mechanism leverages no-reference image quality assessment to adaptively filter high-quality pseudo-labels for target domain. This mechanism effectively suppresses noisy pseudo-labels, stabilizes cross-domain training, and alleviates the ineffective learning problem caused by domain distribution discrepancies. Second, we propose an efficient luminance loss term to constrain the luminance consistency of restored images, which eliminates color distortion artifacts and guarantees visual quality stability for cross-domain deblurring results. Extensive experiments demonstrate that our proposed method (PLSS-UDA) achieves state-of-the-art quantitative and qualitative performance on multiple cross-domain benchmark settings.

---


### 129. [SpecWAM: Unlocking Real-Time World Action Models in One GPU-Hour with Draft-and-Correct Decoding](https://arxiv.org/abs/2612.05210)

**<font color=#1a73e8>作者：</font>** Yuye Li, Liulei Li, Ruoyu Qi 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In world action models (WAMs) with cached video features, an action expert still generates each action chunk with ten sequential denoising steps, which dominate the inference time. Speculative decoding reduces this cost by letting a cheap draft propose the chunk and the original model, i.e., the teacher, verify it. However, it treats the draft and the teacher as alternatives, ignoring that an accepted draft can still be improved and that a rejected one still carries useful information. To tackle this, we present SpecWAM, a draft-and-correct framework in which the draft and the frozen teacher produce every executed chunk together. A cache-aware draft student reads the teacher's cache and drafts the whole chunk in one pass. An in-batch check-and-redraw then noises the draft to a low and a high level and takes one teacher step on each in a single batched call: the low-noise copy corrects an accepted draft, and the high-noise copy redraws a rejected one. Only 3.3M LoRA parameters are trained, and training takes less than one GPU-hour, over 180$\times$ less than reported for one-step students. With the same draft, SpecWAM outperforms speculative decoding by 18.84\% on RoboTwin 2.0, while using one teacher call instead of 2.70. Built upon two cached-video WAMs, it performs on par with its ten-step teachers on RoboTwin 2.0 and LIBERO, and zero-shot on LIBERO-Plus. With a bit-invariant execution engine, it further runs up to 23.7$\times$ faster than the official teacher.

---


### 130. [Global Patterns of English: Accent Variation and Language Relationships in Self-Supervised Speech Representations](https://arxiv.org/abs/2612.05214)

**<font color=#1a73e8>作者：</font>** Tuukka Törö, Antti Suni, Juraj Šimko  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Self-supervised speech models (S3Ms) have become useful tools for analyzing speech variation, yet their potential for studying global patterns in accented speech remains underexplored. We investigate the structure of second-language (L2) English accents across various first-language (L1) backgrounds as encoded in the latent spaces of S3Ms. Using a controlled dataset of read English speech, we extract and compare layer-wise representations from a pretrained and language identification fine-tuned models. We find that middle transformer layers yield accent representations whose pairwise distances correlate significantly with geographical, human genetic, and lexical distances among the speakers' background languages. Comparison with L1 speech data reveals substantial correspondence between language and accent distance structures. However, the accent representations form more cohesive clusters, potentially because controlling for linguistic content allows shared phonetic characteristics to emerge more clearly. These clusters primarily reflect areal and contact-based relationships, with their cohesion appearing to vary according to the degree to which English is institutionally established in the corresponding regions. The resulting groupings also appear to reflect geographical proximity and historical population relationships more strongly than linguistic relatedness. Phoneme-level analysis further reveals that individual segments contribute differentially to the emergent groupings, with some segments showing linguistically interpretable patterns of L1 transfer. Our results demonstrate that S3M representations capture meaningful global structure in L2 English accents, opening new avenues for large-scale speech-based studies of accent variation.

---


### 131. [PerturbationCity: Privacy-Preserving Synthetic Video](https://arxiv.org/abs/2612.05222)

**<font color=#1a73e8>作者：</font>** Mebae Ushida, Yoshihiro Matsuyama, Hiroaki Kikuchi  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> For privacy, videos used for person tracking should be deleted after use, yet there is demand to retain parts of them for secondary purposes such as behavior analysis. However, the privacy provided by blurring or skeletonization is hard to quantify, and gait recognition can identify individuals even from skeletons. We introduce Video-Indistinguishability, a video-specific instance of differential privacy, and propose a method that, with a fixed probability, replaces each person skeleton in a released video segment with that of a person sampled uniformly at random from the entire video. Thus, even if an individual is identified from a skeleton, they can plausibly deny having been at the location at the time of recording, while the motion of each skeleton is preserved. We implement the method in \textsc{PerturbationCity}, a synthetic video generation system, and prove that it satisfies $\epsilon$-Video-Indistinguishability. Experiments on the PRW dataset show that the relative errors in person counts decrease from about 22--65\% at $\epsilon = 1$ to below 8\% at $\epsilon = 8$. Compared with releasing counts by the Laplace mechanism under the same guarantee, the synthetic video is less accurate for a few pre-specified aggregates but more accurate for per-frame counts, and it also supports behavior analysis.

---


### 132. [GMPP: Geometry-Aware Multi-Prototype Prompting for Training-Free Cross-Domain One-Shot Medical Image Segmentation](https://arxiv.org/abs/2612.05237)

**<font color=#1a73e8>作者：</font>** Chuang Jia, Jian Xue, Xiuyuan Zhu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Cross-domain one-shot medical image segmentation aims to delineate anatomical structures in unseen target domains using one annotated support example. Existing methods commonly require medical source-domain training, whereas training-free approaches must overcome the natural-to-medical gap of foundation models, which can impair support representations and prompt selection. We propose Geometry-Aware Multi-Prototype Prompting (GMPP), integrating frozen DINOv2 and Segment Anything Model (SAM). GMPP fuses intermediate DINOv2 layers for transferable structural features. Adaptive regional prototypes are constructed by clustering support foreground tokens in a graph-diffused space and averaging the original features within each cluster. The resulting query prior guides two independent SAM prompts: a top-1 point for localization and a support-area-guided box for extent estimation. The smallest-area multimask candidate is retained for each prompt, and inside--outside DINO contrast selects the final mask without additional learned modules. Experiments on three public benchmarks demonstrate state-of-the-art performance without training, fine-tuning, or target-specific parameter selection. The source code is available at this https URL

---


### 133. [Localizing Temporal Errors in AI-Generated Videos via JEPA Predictive Inconsistency](https://arxiv.org/abs/2612.05238)

**<font color=#1a73e8>作者：</font>** Zhaoyuan Zhang, Minshan Xie, Tien-Tsin Wong  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Current video generation models produce various localized spatiotemporal defects, from low-level visual artifacts to high-level physically invalid motion. Existing evaluation metrics only measure global visual quality but fail to locate frame/segment-level errors, hindering fine-grained quality analysis and post-processing refinement. To resolve this gap, we define a binary temporal error localization task to identify localized generation flaws. We present JEPA-Loc, a lightweight reference-free framework utilizing V-JEPA/I-JEPA prediction surprises for temporal error localization. Instead of treating JEPA merely as a frozen encoder, we take its latent prediction discrepancies as core error cues and enhance them with multi-scale temporal aggregation and graph-based structural modeling for hierarchical fine-grained reasoning. Extensive experiments validate the effectiveness of our predictor-driven signals for temporal error localization. Our method establishes a robust lightweight baseline and provides practical insights for fine-grained quality assessment of synthetic videos.

---


### 134. [Belay That Token: Free Spatial Priors for Semi-Supervised Hierarchical Multi-Label Classification](https://arxiv.org/abs/2612.05239)

**<font color=#1a73e8>作者：</font>** Dubravko Ćulibrk, Nikola Marić, Filip Josifljević 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multi-label classifiers typically assign each class its own token or query that attends over image patches, a design meant to let each class look at its own evidence. We show that in semi-supervised training scenario, typical in hierarchical multi-label classification this does not happen: without spatial supervision, the class tokens of a vision transformer collapse onto one attention map. This collapse is not caused by the classifier head, attention sinks or token initialisation. To address this deficiency we propose to ground the tokens. A training-free open-vocabulary segmenter marks, offline and without annotation, roughly where each class appears in every training image, labeled or not, and each class token's attention is trained to follow that map. The prior is used only during training, so inference costs nothing extra, and a constraint layer keeps predictions consistent with the label hierarchy. With 10% of images labeled and on representative data sets covering both remote sensing and general-purpose imagery (UC Merced, Potsdam, FLAIR #1 and COCO-Stuff), grounding raises AUPRC over the same model without it by 1.8 to 11.2 points, recovers 67-93% of the gain of grounding on true masks, outperforms state-of-the-art approaches on every dataset and generalises to methods relying on label queries. Our ablation study shows that the gain clearly comes from the models attending to where the prior points.

---


### 135. [Trustworthy and Efficient Map-Free LiDAR Localization via Scan-Pose Alignment and Flow-Matching](https://arxiv.org/abs/2612.05240)

**<font color=#1a73e8>作者：</font>** Haoze Chang, Dunqiang Liu, Minghang Zhu 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reliable map-free LiDAR relocalization requires not only accurate and efficient pose estimation but also trustworthy confidence estimation for detecting localization failures. However, estimating reliability to ensure trustworthy LiDAR relocalization remains largely unexplored. Also, existing LiDAR pose regression methods suffer from accuracy and efficiency trade-off. To address these limitations, we propose \textbf{SPAR } for confidence estimation and \textbf{VeLoc} for efficient pose regression. \textbf{SPAR} is a localization-method agnostic confidence estimator that reformulates localization reliability as scan-pose alignment. Given a query scan and a predicted pose, SPAR measures their compatibility in a learned embedding space and explicitly optimizes confidence scores to correlate scan with pose. \textbf{VeLoc} is proposed as an efficient and accurate pose regressor based on flow-matching for efficient pose refinement. Experiments on the Oxford and NCLT datasets demonstrate that the proposed framework achieves a favorable balance between efficiency and accuracy for LiDAR relocalization while enabling reliable localization failure detection across different localization backbones. The code is available at this https URL

---


### 136. [Zero-Shot and Few-Shot Detection of Parkinson's Disease from Hand-Drawn Wave and Spiral Patterns Using CLIP](https://arxiv.org/abs/2612.05241)

**<font color=#1a73e8>作者：</font>** Md Ismiel Hossen Abir, Nayeema Ferdous, AKM Bahalul Haque 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Parkinson's disease (PD) is a progressive neurodegenerative disorder that presents significant diagnostic challenges. Hand-drawn spiral and wave patterns can provide useful information about motor problems related to PD. However, many existing automated methods require large labeled datasets for training. This study explores the use of the Contrastive Language-Image Pre-training (CLIP) model for zero-shot and few-shot PD detection using hand-drawn wave and spiral patterns. For zero-shot classification, we used three prompt strategies: Visual Description, Clinical Assessment, and Expert Neurologist. We also evaluated a few-shot setting using 1, 3, 5, 10, and 15 reference images per class. The zero-shot model achieved 74\% accuracy on wave drawings with Visual Description prompts and 67\% on spiral drawings with Clinical Assessment prompts. Few-shot learning improved the results, with the 10-shot setting achieving the best accuracy of 73\% for wave drawings and 79\% for spiral drawings. The few-shot models also showed better F1-score, specificity, and AUC-ROC than the zero-shot models. Overall, this approach is useful in low-resource settings where collecting large labeled datasets is difficult.

---


### 137. [TraceScope: Tracing Failures from Evidence to Decision in Upper-GI Endoscopy](https://arxiv.org/abs/2612.05242)

**<font color=#1a73e8>作者：</font>** Zhenyu Yi, Jianwei Xu, Yue Hu 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Upper-gastrointestinal (upper-GI) endoscopy spans local visual assessment, examination-level interpretation, and guideline-guided decision making. These tasks require different scopes of visual evidence, from compact, target-relevant views to distributed and often redundant examination-level context. Recent endoscopic benchmarks broaden clinical task coverage, yet task definition and evidence scope are commonly evaluated without systematic alignment. We introduce TraceScope, a report-grounded multimodal benchmark that aligns clinical tasks with their evidence requirements. Its main board contains 9,106 task-specific items from 4,893 examinations and 70,386 item--frame references. A shared clinical specification organizes six task families: site recognition, abnormal findings, finding attributes, report generation, diagnostic impression, and guideline reasoning. Across 22 multimodal models, the main board reveals a stage-selective capability profile: performance on local readouts does not extend uniformly to clinical composition, while reference-consistent reasoning remains separable from exact guideline decisions. Two complementary within-case analyses show that selected multi-image presentation consistently outperforms equal-count uniformly sampled video input, while making guideline-sign polarity explicit yields the largest positive fleet-level change along the clinical-state cascade. TraceScope enables interpretable assessment of clinical capabilities across the upper-GI workflow and controlled analysis of downstream decision sensitivity to visual and clinical information.

---


### 138. [StreamOcc: 4D Gaussian Splatting for Stream Occupancy Forecasting](https://arxiv.org/abs/2612.05243)

**<font color=#1a73e8>作者：</font>** Ye Wu, Ruiqi Song, Nanxin Zeng 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-based 4D occupancy forecasting provides future scene states for autonomous-driving planning. Existing methods typically predict discrete future frames through latent transition or motion propagation, making them sensitive to accumulated errors and fixed output timestamps. We propose StreamOcc, a direct 4D field modeling framework that represents the forecasting interval using structured 4D Gaussian primitives. Historical multi-view image features and the current ego state are used to iteratively refine Gaussian queries and anchors, forming a unified spatio-temporal field. Semantic occupancy at multiple target timestamps can then be sampled independently and in parallel without autoregressive rollout. The refined ego-state representation also supports future trajectory prediction. Experiments on Occ3D-nuScenes show that StreamOcc achieves the best average semantic mIoU among the compared methods, strong motion planning performance, and an inference speed of 8.0 FPS.

---


### 139. [Adaptive Synchronous Text Stream Refinement via Monotonic Latency-Aware Training](https://arxiv.org/abs/2612.05245)

**<font color=#1a73e8>作者：</font>** Khanh Le, Kiet Anh Hoang, Bao Nguyen 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Incremental text streams from real-time applications such as streaming automatic speech recognition (ASR), translation, and live writing assistants frequently suffer from compounding corruptions, including formatting omissions, casing errors, and diverse typographical or acoustic noise. Prior streaming post-processing methods remain fragmented, relying on rule-based tagger-transducer cascades that scale poorly and cannot execute complex, multi-word structural rewrites. Meanwhile, simultaneous sequence generation models are optimized for cross-lingual reordering. When applied to monotonic intra-lingual refinement, their fixed positional schedules (e.g., wait-$k$) suffer from tokenization asymmetry, resulting in severe decoder misalignment and hallucinations. In this work, we present an end-to-end seq2seq framework for synchronous text stream refinement, introducing (1) adaptive phrase-aligned mixup training with stochastic cross-attention masking to mitigate misalignment hallucinations; (2) a forced latency penalty loss regularizing the decoder toward monotonic alignment; and (3) a dynamic emission policy leveraging weak cross-attention to newly arrived frontier tokens. Evaluated on Vietnamese, our model narrows the gap to offline quality while dominating all simultaneous generation baselines across all latency budgets, achieving $1.58\times$ inference throughput via fully cached, batched execution. Additional experiments with an alternative backbone and an English benchmark confirm this robust quality-latency behavior, while evaluation on real ASR transcripts yields a 12.1\% relative reduction in word error rate. Our code is available at this https URL

---


### 140. [SensiTeX: Sensitivity-Guided Recovery of Temperature, Emissivity, and Texture from Thermal Hyperspectral Images](https://arxiv.org/abs/2612.05254)

**<font color=#1a73e8>作者：</font>** Jiale Lin, Jiashuo Chen, Bingxuan Song 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Thermal imaging enables passive perception day and night, yet observed radiance entangles temperature-emissivity-texture (TeX) fields, obscuring the rich physical information it carries. Existing model-based TeX recovery methods rely on manual spectral priors and auxiliary environmental measurements, while learning-based methods fail to fully exploit the underlying physics, limiting their recovery to indirect emissivity estimates under constrained spectral sampling. To address these challenges, we introduce SensiTeX, a sensitivity-guided, three-stage framework that integrates analytic estimation with learned priors. By using the thermal rendering model to estimate the scene-shared environmental source spectra and conditioning learned refinement on the radiative quantities governing TeX sensitivities, SensiTeX enables the first recovery of absolute TeX fields from a single thermal hyperspectral image (HSI). Motivated by local band interaction physics and emissivity smoothness, we introduce the Spectral Neighborhood Encoder (SNE), which aggregates neighboring spectral features using measured wavelength positions, enabling the same model to process varying band counts and wavelength grids. Experiments on real and simulated datasets demonstrate state-of-the-art joint TeX recovery, robustness to varying spectral sampling, and efficient inference. Additional qualitative results illustrate direct transfer across imaging systems to unseen objects.

---


### 141. [ETHOS-flex: Autoregressive Generation of Irregular, Mixed-Type Clinical Event Sequences](https://arxiv.org/abs/2612.05255)

**<font color=#1a73e8>作者：</font>** Patrick Tirler, Paul Elbers, Patrick Rockenschaub  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Autoregressive models of electronic health records (EHRs) often represent event codes, times, and numerical measurements as separate discrete tokens, increasing sequence length and losing information through discretization. We introduce ETHOS-flex, which reads and generates event times and numerical measurements as continuous values in their original units and fuses the code, time, and value of each event into a single sequence position. On MIMIC-IV, ETHOS-flex improves over ETHOS across zero-shot outcome prediction and laboratory tasks while requiring approximately two-fifths of the inference compute. Controlled experiments show that continuous value outputs improve laboratory prediction and the fused event representation benefits outcome prediction, whereas continuous time has only small effects relative to discrete intervals.

---


### 142. [HieraJEPA: Hierarchical Joint-Embedding Predictive Architecture for Domain-Adaptive Object Detection](https://arxiv.org/abs/2612.05262)

**<font color=#1a73e8>作者：</font>** Shuchen Du, Vlad Hosu, Jiacheng Li 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Domain-adaptive object detection (DAOD) transfers knowledge from labeled source images to an unlabeled target domain. Pseudo-labels and masked task consistency constrain a detector's outputs without explicitly requiring it to predict latent features throughout its feature hierarchy. To complement these constraints, we introduce HieraJEPA, a hierarchical masked latent prediction approach for DAOD. Separate predictors estimate unmasked exponential moving average (EMA) teacher representations from masked target views at four backbone stages with different spatial resolutions. We then complement fixed-labeler supervision with a teacher-guided sparse detection consistency term, jointly supervising context representations at object and feature levels. Across three benchmarks covering six adaptation settings, HieraJEPA achieves a mean average precision (mAP) of 59.8% on Cityscapes to Foggy Cityscapes and 52.4% on BDD100K Day to Night, and matches or exceeds the strongest compared result in five settings, including three of the four ACDC conditions. Ablations with and without sparse consistency show gains from JEPA. Under matched detection supervision, hierarchical prediction achieves 0.5 to 1.2 points higher mAP than final-stage prediction across all settings.

---


### 143. [Understanding Gradient Dynamics of Restricted Boltzmann Machines for Variational Inference](https://arxiv.org/abs/2612.05267)

**<font color=#1a73e8>作者：</font>** Yuehaw Khoo, Jingbin Pan  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Restricted Boltzmann Machines (RBMs) are among the most celebrated neural-network probabilistic models for inference, yet their training dynamics are still not as well understood as those of standard feedforward networks. We analyze gradient-type dynamics of RBMs in variational inference tasks for spin distributions. Our first result shows that for a natural class of spin models that includes the Ising model with homogeneous all-to-all interactions (i.e. the Curie-Weiss model), one step of gradient descent on the RBM learns the distribution. To go beyond these models, we further analyze the dynamics of natural gradient descent and show that it can fit more general high-temperature distributions. Numerical experiments are conducted to validate our theory.

---


### 144. [Continual Concept Erasure and Restoration of Diffusion Models](https://arxiv.org/abs/2612.05275)

**<font color=#1a73e8>作者：</font>** Shrikrishna Lolla, Vemuluri Karthikeya, Korada Sri Vardhana 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> As text-to-image generative models are deployed at scale, ensuring they cannot produce restricted, harmful, or legally protected content has become a critical safety requirement. Most concept-erasing techniques implicitly assume a static set of forbidden concepts. In real-world deployments, however, restrictions evolve due to changing policies, licensing agreements, and safety requirements, making continual erasing a practical necessity. While a few recent works have explored sequential concept removal, no standardized protocol exists for comparing continual erasure methods under consistent concept sequences, prompt sets, and evaluation metrics, leaving it unclear which methods degrade gracefully over repeated erasures and which do not. Moreover, restoration, the selective re-enabling of a previously erased concept without undoing other erasures, has never been formally defined or evaluated, despite being essential for long-term model governance. To close both gaps, we (i) introduce CORE-Bench, a standardized benchmark for jointly evaluating continual concept erasure and restoration across multiple domains; (ii) formally define the restoration task and propose a general constrained counter-edit formulation that instantiates selective restoration for both training-based and closed-form erasers; and (iii) demonstrate, through systematic benchmarking, the clear advantage of attention-based closed-form editors for selective restoration with minimal leakage over training-based alternatives on open-source diffusion models.

---


### 145. [SoK: Who Guarantees Uniqueness? Provenance and Trust Placement in Biometric Deduplication](https://arxiv.org/abs/2612.05276)

**<font color=#1a73e8>作者：</font>** Zibin Lin, Taotao Wang, Shengli Zhang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Biometric identity systems compare new enrolments against existing records to support the claim that each person holds at most one credential or entitlement. This process, called deduplication, depends on both the matching method and the set of people represented in the database being searched, or gallery. Evaluating the resulting uniqueness claim also requires knowing how biometric inputs are captured and how credentials are subsequently accepted. We identify six requirements, which we call obligations, from enrolment capture to credential acceptance. For each applicable obligation with sufficient public evidence, we determine whether correctness is publicly verifiable or depends on a committee, attested hardware, or an operator, which we call its guarantor type. We examine 23 documented systems and mechanisms: eight biometric deduplication systems and 15 related designs included for comparison. Even systems that rely on the same types of guarantor for query correctness and gallery maintenance can differ in who supplies the records for a query, who authorizes updates, and who carries them out. Public verification can show that a directory preserves its committed history as new entries are added, without establishing that those additions were authorized. Whether verification covers authorization depends on the evidence included in the check. At credential use, the actual acceptance conditions determine whether a fresh biometric check is required and which status changes are enforced. We use these distinctions to compare design choices by the obligations they cover, the trust they retain, and the information they reveal. The resulting guidance helps designers and relying parties specify a uniqueness claim and identify the evidence needed to support it across system interfaces.

---


### 146. [FlowForce: Hand Contact Force Estimation from Surface Electromyography via Conditional Flow Matching](https://arxiv.org/abs/2612.05279)

**<font color=#1a73e8>作者：</font>** Han Xu, Yu Zhu  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Hand contact force is fundamental to grasping and manipulation, and its estimation supports prosthetic control, immersive interaction, and robot learning. Forearm surface electromyography (sEMG) offers a non-invasive alternative to instrumented gloves and force plates. However, surface electrodes record mixed motor-unit activity and only partially observe the physiological state that generates force. Thus, an sEMG observation can be compatible with multiple per-region force outcomes, whereas existing deterministic regressors return only a single estimate. To address this, we present \textbf{FlowForce}, a conditional flow-matching framework that jointly trains an sEMG encoder and a velocity field for stochastic force estimation. A locally consistent mean-velocity head retains stochastic sampling while reducing each prediction to a single forward pass. Across three public benchmarks spanning 8 to 64 sEMG channels, FlowForce outperforms all evaluated sEMG-only baselines in both point accuracy and probabilistic scoring. The improvement extends to cross-subject and cross-task transfer. On the PiMForce benchmark, FlowForce also surpasses the camera-assisted baseline under the standard evaluation protocol. Per-region analysis further shows that gains concentrate at palm regions, where forearm muscle activation is especially spatially mixed in surface recordings. Overall, learning force distributions better accommodates the variability of sEMG-to-force mapping while maintaining point accuracy and inference speed. Code is available at this https URL

---


### 147. [Learning a Unified Policy for Flexible Job-Shop Scheduling With Composable Timing Rules](https://arxiv.org/abs/2612.05285)

**<font color=#1a73e8>作者：</font>** Ziheng Zhang, Wei Zhang, Xin Lou 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Deep reinforcement learning (DRL) policies for flexible job-shop scheduling are typically trained under fixed timing constraints, limiting their reuse when industrial requirements change. This paper proposes Policy Across Composable Timing Rules (PACT), a unified framework accommodating four timing constraints: minimum time lags, attached sequence-dependent setup times, machine unavailability windows, and job release dates. By exploiting their shared property of delaying operation starts, PACT uses a constraint descriptor to configure a common state transition, action mask, and makespan estimator across all 16 combinations. The estimator is proven to lower-bound the makespan of every feasible completion of a partial schedule and to be exact at termination, supporting an aligned undiscounted stepwise reward with action-independent initialization. In a simulated modular construction factory, a single policy trained on 12 combinations achieves makespan equivalence to combination-specific specialists within a 1% margin on 14 of the 16 combinations, including all four unseen during training. For 80-module production batches, its makespans are on average 3.18% and 4.01% lower than those of the specialists and the best of four dispatching rules, respectively. A separately trained PACT policy achieves equivalence or non-inferiority to its specialists in pooled analyses of six public test sets. These findings demonstrate the potential of a single reusable policy to accommodate changing industrial timing constraints within the studied rule types and parameter ranges.

---


### 148. [DistillCast: On-Policy Preference Optimization via Self-Distillation for Precipitation Nowcasting](https://arxiv.org/abs/2612.05292)

**<font color=#1a73e8>作者：</font>** Kaiyi Xu, Junchao Gong, Wenxiao Zhao 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Probabilistic precipitation nowcasting mitigates over-smoothing by modeling rainfall distributions, but still struggles to accurately predict the location and intensity of extreme precipitation, which motivates preference optimization to explicitly align forecasts with skill-based objectives. However, existing methods remain closed and off-policy: they cannot move beyond behaviors already present in the pretrained model, and their fixed preference data also become increasingly misaligned as the policy evolves. To overcome these limitations, we propose DistillCast, the first framework to introduce self-distillation into preference optimization for precipitation nowcasting. By deriving teacher feedback jointly from privileged future radar observations and predictions from the evolving student, DistillCast naturally constructs on-policy corrected candidates beyond the student's native candidate space. Considering the multiscale nature of precipitation, we further introduce a progressive variance adaptive diagnostic reward to evaluate these candidates. It progressively shifts the diagnostic focus from global precipitation organization to local rainfall cores throughout denoising and adaptively weights the two diagnostics based on candidate discriminability. Preference optimization then distills the best corrections validated by the diagnostic reward into the student, preserving the learned corrective capabilities at inference without privileged future observations. Experiments on three radar precipitation datasets show that DistillCast consistently improves four probabilistic models and outperforms the corresponding baselines by up to 183% in regional extreme precipitation nowcasting.

---


### 149. [Non-small cell lung cancer segmentation in computational pathology based on rule-based synthetic training data](https://arxiv.org/abs/2612.05295)

**<font color=#1a73e8>作者：</font>** Leonid Mill, Mathias Öttl, Jan Trubač 等 13 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Deep learning in digital pathology is constrained by the acquisition, annotation and sharing of patient images. Here, we show that rule-based, parameterized synthetic data generation, which is fundamentally different from generative models, can represent normal lung architecture and complex tumor morphology without learned image generation. We implement it as the MIRA non-small cell lung cancer (NSCLC) simulation, in which expert-defined rules incorporate pathology knowledge to yield photo-realistic histopathology images with automatic pixel-level labels. A multiclass segmentation model trained exclusively on 15,000 synthetic NSCLC images transferred without fine-tuning to two real lung histopathology datasets (global Dice, 0.68 and 0.73; real-data baselines, 0.77 and 0.83). Its frozen encoder supported lung cancer subtyping through multiple-instance learning (AUROC, 0.93). Applied without adaptation to 30 post-neoadjuvant NSCLC specimens, the model enabled automated residual viable tumor quantification that correlated with median assessments from 30 thoracic pathologists (Pearson $r$, 0.85). These findings support parameterized synthetic data generation as a scalable source of supervised training data for real lung cancer histopathology without learned generative image models or target-domain fine-tuning.

---


### 150. [Deep Newton Unfolding Guided Low-Rank Representation for Subspace Clustering](https://arxiv.org/abs/2612.05296)

**<font color=#1a73e8>作者：</font>** Hui Chen, Rui Yu, Xinjie Wang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Low-rank representation (LRR) has been widely recognized as a powerful tool for image processing and machine learning tasks. Nevertheless, conventional LRR solvers suffer from tedious manual parameter tuning and enormous iterative optimization, while existing data-driven LRR networks are predominantly deep unfolding architectures guided by first-order methods. To address these limitations, this paper develops two efficient semismooth Newton-based deep unfolding networks for solving LRR. Technically, we first derive an efficient semismooth Newton algorithm within the augmented Lagrangian framework, which is subsequently unfolded into an end-to-end trainable deep network, dubbed LRRDNN, to enable automatic parameter learning. On this basis, we further present an enhanced variant called LRRDNN+, where iterative Newton-direction solvers with proximal mappings are replaced by lightweight learnable modules. Extensive experiments demonstrate that the proposed LRRDNN and LRRDNN+ achieve competitive performance in subspace clustering. The source code is publicly available at this https URL

---


> [!TIP]
> 当前位于：**101-150**（第 3/7 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | **101-150** | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-323](./part-07.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
