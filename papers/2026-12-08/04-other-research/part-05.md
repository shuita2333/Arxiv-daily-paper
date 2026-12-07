# 📦 其他研究 | 2026年12月08日

> 本类共 **264** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**201-250**（第 5/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | **201-250** | [251-264](./part-06.md)

---

### 201. [Reservoir Computing Architectures with Rational Readouts: Enhanced Expressivity at Linear-Regression Cost](https://arxiv.org/abs/2612.07610)

**<font color=#1a73e8>作者：</font>** Joel Steinegger, Christoph Räth, Michael A. Klatt  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Reservoir computing (RC) has emerged as a powerful machine learning paradigm for processing time-series data from dynamical systems. RC models have been shown to accurately forecast chaotic dynamics, reproduce their long-term statistics, and capture a wide range of dynamical behaviors, with the main advantage that training is computationally highly efficient because the learning process reduces to linear regression. This reliance on linear optimization is both one of RC's greatest strengths and one of its main limitations: the nonlinear features are fixed before training, and the readout can only combine them linearly. Here, we extend the standard RC learning paradigm by a rational readout inspired by Padé approximants. Although the readout is rational in the features, it can still be trained by linear regression, so the model gains expressivity while retaining efficient linear-regression training, the hallmark of RC. We demonstrate enhanced short-term forecasting performance, improved reproduction of statistical properties, and importantly, more stable long-term rollouts across a range of architectures and nonlinear dynamical systems.

---


### 202. [Transition-Regularized Unit Attention: Goal-Conditioned Selection for Multi-Step Reasoning over Text](https://arxiv.org/abs/2612.07618)

**<font color=#1a73e8>作者：</font>** Yao Wang, Katsumi Inoue, Weiqun Wang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Beyond surface-level comprehension, reliable multi-step reasoning over text is central to advanced language understanding: models must compose nonlocal evidence to derive conclusions. Yet models may exploit reasoning shortcuts, matching salient local patterns rather than selecting the entities, facts, rules, or propositions required by a query. Pretrained Transformer encoders preserve the natural-language input interface, but content-based attention and final-label supervision can leave intermediate unit selection weakly constrained; graph and proof systems provide stronger control but require structures absent from standard text tasks. We propose Transition-Regularized Unit Attention (TRUA), an end-to-end framework that models intermediate selection as a goal-conditioned transition distribution over text-grounded units, regularized by ordered reasoning paths or unordered evidence sets under one objective. We instantiate this framework with a two-branch unit-attention core separating inter-unit aggregation from query-guided step selection. Across entity-path and proposition-reasoning benchmarks, TRUA improves length generalization, aligns selection with reference transitions or evidence, transfers its supervision gains across attention cores, and more often retrieves all premises required by multi-step proofs than matched content attention. These results are consistent with reduced reliance on reasoning shortcuts and position TRUA as a practical route toward evidence-grounded reasoning without graph or proof structures as model inputs.

---


### 203. [Flow Equivariant State Space Model](https://arxiv.org/abs/2612.07622)

**<font color=#1a73e8>作者：</font>** Chengrong Ye, Xinyan Gong, Lingwei Zhang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Selective state space models such as Mamba process data efficiently, but their recurrent state is updated at fixed spatial coordinates. As a result, evidence from a moving object can be accumulated across inconsistent locations rather than in the object's moving reference frame. To address this problem, we introduce Flow-SSM, a flow-equivariant selective state space model that lifts recurrent memory to candidate motion branches and transports each branch along its corresponding flow before applying the selective update. To handle real-world sequences where broad motion and local deformation often occur at different scales, we further introduce Hierarchical Flow-SSM, which organizes flow-aligned memory in a coarse-to-fine hierarchy rather than a single flat representation. We validate our architecture progressively: demonstrating exact transformation capture on Moving and Rotating MNIST, interpretable flow structures on KTH action videos, improved prediction on UCF-101 natural videos with unconstrained motion, and the necessity of our multi-scale design for complex forecasting on the SEVIR weather dataset. Beyond merely improving predictive accuracy, our analyses confirm that the explicit flow alignment and hierarchical communication contribute measurably to the observed gains. These results support transported recurrence as an effective inductive bias for spatiotemporal sequence modeling. Code of this paper is available at this https URL

---


### 204. [MaskWM: Object-Centric World Modeling via Mask-Derived Geometry](https://arxiv.org/abs/2612.07627)

**<font color=#1a73e8>作者：</font>** Kyungrae Kang, Hyunuk Shin, Dongwon Kim 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A key question in visual world modeling is how to represent objects to predict their motion and interactions. Many object-centric world models encode geometry implicitly in learned slots or estimate explicit geometric attributes with learned encoders. We introduce MaskWM, an object-centric world model that constructs one state for each tracked object from the masks of a frozen segmentation model. Each state combines explicit 5D geometry computed from the moments of the object's mask, capturing center, size, orientation, and elongation, with appearance features pooled within the same mask from a frozen visual encoder. A causal tracker maintains object correspondence across frames, and a Transformer-based dynamics predictor, trained without image reconstruction, autoregressively forecasts per-step changes in geometry and appearance. Compared with the evaluated object-centric world models, MaskWM reduces object-center trajectory error on synthetic and real-world videos, improves foreground mask overlap in future frames, and achieves higher accuracy on predictive questions in physical reasoning benchmarks. Ablations show that mask-derived geometry substantially reduces trajectory error and complements appearance features in physical reasoning.

---


### 205. [PokéWorld: Training Video World Models for an Hours-Long Role-Playing Game](https://arxiv.org/abs/2612.07628)

**<font color=#1a73e8>作者：</font>** Minhyuk Hwang, Joonghyuk Shin, Jaesik Park  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video world models show plausible generation following interactive inputs, yet their outcomes can disagree with distant history. To our knowledge, we are the first to study this gap over hours of play: in Pokémon Emerald, choices made minutes to hours earlier determine what appears on screen or whether a story event should occur. Lacking such a benchmark, we construct PokéLogic from gameplay annotated with program state, testing input effects, persistence and history-dependent events, including whether the model recalls the Pokémon chosen at the start (the partner) and starts story events consistent with past gameplay. Using this benchmark, we find that standard training fails on long-context game logic and propose PokéWorld, a three-stage training recipe: (1) pretraining on short clips, (2) stateful training and (3) paired rollout training. Stateful training carries the model's state through whole playthroughs to train recall of past facts, and paired rollout training teaches their use in story events by letting it continue from its own frames after two histories that require different outcomes. In closed-loop tests initialized from recorded history, our recipe improves partner recall from 31% to 91% and the history score from 1% to 86%, compared with standard training of the same backbone on the same data and training ticks. We also provide extensive analyses, probing how game logic evolves inside the model.

---


### 206. [StaDy: Factorizing the World into Static and Dynamic via Likelihood Matching](https://arxiv.org/abs/2612.07632)

**<font color=#1a73e8>作者：</font>** Frank Fundel, Thomas Ressler-Antal, Malek Ben Alaya 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Latent action models (LAMs) aim to learn compact representations of state transitions directly from visual observations, but they suffer from a fundamental ambiguity: the latent code can encode target-state information rather than true dynamics. Existing approaches address this issue through restrictive bottlenecks, which reduce leakage at the cost of limiting expressivity. We propose StaDy, a regularization framework that encourages latent codes to retain useful dynamics while reducing target information beyond that inherent in the dynamics. Concretely, we introduce a likelihood-matching objective that aligns the decoder's predictions conditioned solely on the latent variable with its unconditional predictions. This discourages target memorization without a restrictive latent bottleneck. A controlled synthetic environment with known motion-transfer targets demonstrates that StaDy separates dynamics from static content. We further show that these benefits translate to diverse open-world videos, where StaDy supports substantially larger latent bottlenecks that improve motion understanding and transfer while limiting leakage more effectively than an unregularized baseline.

---


### 207. [Logarithmic Interventions Suffice for Nonlinear Causal Representation Learning](https://arxiv.org/abs/2612.07642)

**<font color=#1a73e8>作者：</font>** Haofan Cao, Zichen Hao, Zhichao You 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Causal representation learning aims to recover latent variables and their causal graph from nonlinear observations. However, existing identifiability results leave open full recovery under hidden multi-node intervention targets and replacement laws that vary across targets and environments. In this work, we show that same-unit factual-interventional pairs separate target identification from causal ordering. A minimum-code criterion over candidate residual charts and binary target codes recovers residual coordinates and intervention signatures (binary environment-target patterns) by selecting a minimum Hamming weight code consistent with paired invariances. After this alignment, coordinatewise normalization of environment density ratios isolates causal-order information from replacement distributions. We then introduce Conditional-foliation peeling (CFP), which compares the oriented-foliation structure of the resulting conditional CDFs to identify and recursively remove sinks, variables with no remaining children. For smooth scalar invertible-noise SCMs with an invertible decoder and fixed conditional supports, the paired laws identify endogenous variables up to permutation and componentwise strictly monotone transformations and recover the entire DAG, assuming positive paired-support densities and Terminal-response faithfulness (TRF). Any distinct nonzero signatures suffice, including codes of arbitrary rank and nesting. Matching upper and lower bounds show that the minimax number of labeled intervention environments, excluding the factual environment, is exactly $\lceil\log_2(d+1)\rceil$ for $d\ge2$.

---


### 208. [EgoNavFlow: Generative Egocentric Forecasting for Indoor Wayfinding](https://arxiv.org/abs/2612.07645)

**<font color=#1a73e8>作者：</font>** Lin Che, Ming Yan, Elina Scheiring 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Anticipating human movement from first-person observations can support navigation assistance, augmented reality, and human-robot interaction. During wayfinding, different task goals and environments can lead to varied search strategies and multiple plausible future movements. However, many existing forecasting schemes predict only a single future. We propose EgoNavFlow, which fuses first-person video, eye gaze, and past head poses into multimodal context and uses conditional flow matching to model a distribution over future sequences of head poses. To address the scarcity of data for wayfinding tasks, we introduce the Egocentric Indoor Wayfinding (EIW) Dataset, comprising 16.5 hours of multimodal recordings across 12 everyday wayfinding task types, ranging from familiar-route navigation to self-directed searches for rooms and objects. A recurrent extension summarizes observations across successive windows to provide historical context during streaming prediction. Experiments on EIW and on the EgoTraj navigation dataset show that EgoNavFlow outperforms the evaluated baselines, while recurrent conditioning provides complementary gains across forecasting models. Project page: this https URL

---


### 209. [Where Did the Stability-Plasticity Dilemma Go? Rethinking Continual CLIP Benchmarks](https://arxiv.org/abs/2612.07648)

**<font color=#1a73e8>作者：</font>** Yasser Benigmim, Imad Eddine Marouf, Stéphane Lathuilière 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Continual learning with large pre-trained models has converged on parameter-efficient fine-tuning of a nearly frozen model. In open-domain continual learning (ODCL), most methods train one light module per task, which removes forgetting, and route each test image to it, so the stability-plasticity dilemma rests on routing alone. We show that routing is so easy that a simple baseline, RouteDumb, made of zero-shot CLIP, one linear probe per task and a linear discriminant analysis router, outperforms every published method without ever facing the dilemma. We argue that the current benchmarks do not measure how methods face the dilemma. We explain this with two gaps measured against joint fine-tuning, the routing gap and the feature gap, both small because the current datasets are easy to discriminate and close to the pre-training data. We therefore keep the setting and replace its datasets with six collections that lie far from the pre-training data and whose tasks share their acquisition conditions, which makes them hard to tell apart. We evaluate the published ODCL and CIL methods on these collections: modules learned in isolation now forget through routing errors, and every method remains below joint fine-tuning, so that the dilemma returns. Our code is available at this https URL.

---


### 210. [Fast and accessible day-ahead electricity price forecasting with next-generation reservoir computing](https://arxiv.org/abs/2612.07658)

**<font color=#1a73e8>作者：</font>** Roman Lind, Karoline Brucke, Davide Prosperino 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Accurately predicting day-ahead electricity prices is essential for short-term market operations, yet state-of-the-art deep learning models impose high computational, data, and expertise barriers that hinder widespread adoption. This paper presents the first application of next-generation reservoir computing (NG-RC) to day-ahead electricity price forecasting, establishing an accessible, fast, and industry-ready framework built exclusively on publicly available data. By combining deterministic time-delay feature embeddings with key exogenous drivers, including fuel and carbon prices, calendar encodings, load indicators, and renewable generation forecasts, NG-RC captures nonlinear market dynamics via closed-form ridge regression, eliminating gradient-based backpropagation, random weight initialization, and extensive hyperparameter tuning. Evaluated on hourly data from the German-Luxembourg (DE-LU) day-ahead market (2023-2025), our approach achieves a mean absolute error (MAE) of 16.75 EUR/MWh, matching the accuracy of sophisticated deep neural architectures with a fraction of the mathematical and software complexity. Furthermore, even a simplified linear parametrization of NG-RC achieves an MAE of 17.32 EUR/MWh, reducing forecasting error by 3.5% while accelerating training by a factor of 120 (to 0.72 s on single-node, general-purpose CPU hardware) compared to the state-of-the-art LEAR benchmark. This efficiency enables rapid retraining and deployment in real-time and edge energy management systems.

---


### 211. [High Dynamic Range Video Quality Assessment: A Large Scale Benchmark Dataset and a Full-reference Method](https://arxiv.org/abs/2612.07663)

**<font color=#1a73e8>作者：</font>** Zhaoyi Tian, Zihao Zhou, Jingyi Cai 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Existing HDR VQA datasets suffer from limited scale and incomplete distortion coverage, as they mainly focus on distribution-stage degradations while neglecting acquisition distortions caused by camera-specific log transfer characteristics and reconstruction artifacts introduced by SDR-to-HDR conversion, thereby limiting the development of robust and generalizable HDR VQA models. To address this gap, we construct a large-scale and high-quality HDR video quality assessment dataset that covers multiple realistic distortion sources. Specifically, the dataset contains 300 pristine HDR videos and 1,800 distorted videos, spanning distribution distortions caused by compression and resolution reduction, acquisition distortions arising from camera-specific imaging capabilities, and reconstruction distortions introduced by SDR-to-HDR reconstruction. Furthermore, we propose a full-reference end-to-end model for HDR-VQA, comprising a Patch-aware Spatio-Temporal Quality Module (PaS-QM) and a Global Spatio-Temporal Quality Module (GloST-QM). PaS-QM integrates a bidirectional Patch Attention-LSTM with spatial-temporal attention aggregation to characterize patch-level distortions arising from HDR reconstruction and compression. GloST-QM models spatio-temporal dependencies over a global patch grid and performs global quality aggregation to characterize global distortions arising from HDR reconstruction and resolution reduction. Extensive experiments demonstrate the superiority of both the proposed dataset and our method. Proposed dataset and code will be released in \href{this https URL}{this https URL}.

---


### 212. [MotionEVA: Real-Time Streaming Text-to-Motion Synthesis with Empirical Variational Autoencoders](https://arxiv.org/abs/2612.07664)

**<font color=#1a73e8>作者：</font>** Riku Takahashi, Ryugo Morita, Stanislav Frolov 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Text-driven streaming motion synthesis aims to generate motion sequentially in response to text prompts that arrive over time. Recent autoregressive diffusion models have shown their impressive capability of producing high-quality motion sequences; however, the iterative denoising process incurs substantial latency, limiting their use in real-time applications. In this paper, we propose MotionEVA, a streaming-native text-to-motion synthesis approach. We introduce a specialized architecture for interactive streaming generation, built on the Empirical Variational Autoencoder. Moreover, to enable the model to effectively follow sequential text prompts while preserving natural transitions, we introduce a switch token that informs our model of prompt switching and prompt-wise linear guidance that adjusts the effect of classifier-free guidance in the streaming scenario. Extensive experiments on BABEL and SnapMoGen demonstrate that MotionEVA achieves the lowest first-frame latency among the evaluated methods while maintaining high motion fidelity. More importantly, MotionEVA achieves the strongest overall performance among the compared methods, under latency-aware online evaluation, where inference delays directly affect motion quality.

---


### 213. [Chromatic Gibbs Sampling for Long-Range Data Assimilation](https://arxiv.org/abs/2612.07667)

**<font color=#1a73e8>作者：</font>** Fanny Bodart, Gérôme Andry, François Rozet 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Estimating the state of an evolving system from intermittent, noisy observations is a central scientific problem known as data assimilation (DA). For long-range DA, such as atmosphere or ocean state estimation, training generative models directly can be prohibitively expensive. The standard alternative is to compose models with short time horizons at inference. Existing composition methods, however, fail to sample from the target assimilation distribution, either due to approximations or intrinsic flaws. Drawing from the Gibbs sampling and graphical model literature, we introduce GiBBS, an iterative method for composing Markov-local generative models that provably converges to the target distribution under reasonable assumptions. We validate and ablate our method on the classical Ornstein-Uhlenbeck system, before scaling it to high-dimensional Kuramoto-Sivashinsky and turbulent Navier-Stokes systems. Across these experiments, GiBBS consistently and substantially improves upon its initial guess in few (1-16) cycles, highlighting its potential for operational assimilation.

---


### 214. [Representing Uncertainty in Stochastic Programming Using SPNs](https://arxiv.org/abs/2612.07687)

**<font color=#1a73e8>作者：</font>** Nicolas Mauricio Cuadrado, Jiří Němeček, Martin Takáč 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Optimization under uncertainty is often made tractable by sampling: expectations and chance constraints are replaced by sample-average counterparts via scenario expansion, where meeting stronger statistical requirements may require larger samples and more sophisticated optimization methods. We take a different route and represent uncertainty using a tractable probabilistic model (TPM), specifically a sum-product network learned from data. Its structural properties (smoothness, decomposability) enable exact marginal inference under the fitted model, allowing us to construct conditional probability queries for constraint violations that depend on the decision variables. We represent these queries exactly, through the solver's native nonlinear constraints, or using refinable piecewise-linear approximations that admit explicit mixed-integer linear formulations. A learned chance constraint thus becomes part of the optimization problem itself, without explicit scenario expansion: for a fixed circuit architecture and encoding policy, additional training observations do not introduce individual optimization attachments, and one fitted model serves every risk limit. We evaluate the approach, with the network trained to predict the conditional risk of decisions absent from its training data and each returned decision validated on fresh simulations, on stochastic knapsack problems with up to 200 items and on a 50-product newsvendor with substitution, whose chance constraint is defined only by a simulator. On the newsvendor, the validated decisions are on average within 1.0-1.6% of the best-known profit, with certified solves in seconds, ahead of sample average approximation, scenario reduction and learned quantile surrogates; on the knapsack, whose chance constraint is algebraic, simpler baselines match the approach.

---


### 215. [Algebraic Modeling and Verification of Anomalous Machine-Code Execution](https://arxiv.org/abs/2612.07699)

**<font color=#1a73e8>作者：</font>** Oleksandr Mostovyi  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Many security faults in native code surface as anomalous regimes of machine-code execution, which a trace of one run can record. Existing trace analyses give no verdicts proved on the observed path under stated assumptions and separate from unproved ones. The paper builds an algebraic model of AArch64 execution from the trace and gives each embedding of an anomalous-regime pattern one of four verdicts. Each step of a trace with full or partial machine states is mapped into the specification language SPL; unsupported instructions are over-approximated, and a replay tests most assumptions. Under named assumptions, two guarantees are proved. For an unreachable candidate, no run that starts as recorded except for the declared inputs and follows the observed path, with its pinned values, to the trigger reaches the regime. A verified candidate has a witness: from the observed initial state with the witness values, the machine model follows this path into the regime. The method was tested on 19 synthetic traces.

---


### 216. [STORM: Simplicial Topological Recurrent Models](https://arxiv.org/abs/2612.07701)

**<font color=#1a73e8>作者：</font>** Mohamed Salah Jebali, Claudio Battiloro, Elvin Isufi  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Many dynamical systems, from traffic networks to water infrastructure, involve signals and interactions across nodes, edges, and higher-order groups. Existing temporal models often ignore this structure or use it only as preprocessing, while graph-based approaches remain limited to pairwise relations. We introduce Simplicial Topological Recurrent Models (STORM), recurrent architectures on simplicial complexes that embed simplicial operators into memory gates, allowing topology to shape hidden-state dynamics over time. We prove permutation equivariance, finite-horizon stability to bounded admissible topology perturbations, and a Rademacher-complexity generalization bound with explicit temporal dependence. Experiments on four datasets spanning traffic, hydraulic, and power systems show that STORM outperforms the strongest baselines at long forecasting horizons, with error reductions of up to 50%. For node-only forecasting, STORM and LightSTORM are highly competitive with strong graph models, with LightSTORM using up to roughly two orders of magnitude fewer parameters. Ablations further support the role of cross-order coupling and topology-aware hidden-state dynamics, even without observed edge inputs. Code available at: this https URL.

---


### 217. [BioCL-MP: Biological Correspondence Learning for Missing-Modality Prediction in Wild Ginseng Assessment](https://arxiv.org/abs/2612.07707)

**<font color=#1a73e8>作者：</font>** Taolue Liu, Yulu Wang, Tingting Yao 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Appraisers assess wild ginseng by examining the shape and surface of the root. From a current observation, we aim to estimate the morphology score recorded for the initial acquisition and identify the recorded water-treatment stage. Can cross-modal prediction guide fusion for both tasks and help a model trained with point clouds assess roots from images and specimen records alone? We introduce BioCL-MP, which predicts each visual modality's global representation from the other. To learn separate weights for the two tasks, it combines feature content with prediction cues computed as cosine distances between local visual features and the predictions for their modality. Without point clouds at inference, the trained model sets the cues to zero and reweights images and structured data. We evaluate 421 wild ginseng roots across 20 random seeds, keeping each root's acquisitions in one fold. Under the root-based split with complete inputs, prediction cues increase expected balanced accuracy (the class-balanced mean true-class probability) by 19.39 and 0.98 percentage points with separate and shared weights, respectively. Separate weights also yield a larger reduction in scoring error. With matched complete inputs, BioCL-MP improves both metrics on average over four published baselines. Under the same split, when inference uses images and structured data alone, BioCL-MP trained with point clouds achieves 3.27\% lower scoring mean absolute error and 10.00 percentage points higher expected balanced accuracy than the model trained on those inputs alone. This could support morphology scoring and treatment checks during procurement and warehouse intake without on-site 3D scanning.

---


### 218. [Spiking neural network initialization for scale-invariant stabilization at any spike rate](https://arxiv.org/abs/2612.07709)

**<font color=#1a73e8>作者：</font>** Reinier Willem Vos, Aurora Micheli, Nergis Tomen 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Parameter initialization shapes training dynamics, convergence, and performance in neural networks. In spiking neural networks (SNNs), analytical initialization is complicated by three additional mechanisms -- binary spike outputs, temporal recurrence (leak), and reset-induced drops in membrane potential -- which together suppress activity propagation known as spike-rate collapse: (1) over time, where recurrence and reset reduce individual neurons' firing rate, and (2) across depth, where deficits in upstream activity compromise downstream layers. Prior initialization methods address only subsets of these challenges. We derive closed-form weight and bias distributions that jointly account for temporal recurrence, refractory reset, and signal propagation across depth. Our Closed-Form Stable (CFS) method is data-agnostic: it requires only the architecture and neuron hyperparameters. Our derivation centers around a bias correction that holds each neuron at any target spike rate, jointly stationary across time and depth and scale-invariant in width. In controlled 30-layer simulations, it attains the target rate at neuron-specific level, unlike the alternatives tested. Beyond simulation, we evaluate empirical settings where the ideal task-specific spike rate is assumed unknown. To provide a principled default, we adopt the maximum-entropy rate of a Bernoulli neuron ($ p = 0.5 $), which counteracts dead ($ p \approx 0 $) and saturated ($ p \approx 1 $) neurons. Without per-paradigm tuning, this default ranks first across time-series classification, neuromorphic classification, and continuous-control reinforcement learning.

---


### 219. [LExUS: LiDAR Outlier Exposure for 3D Unknown Segmentation in Autonomous Driving](https://arxiv.org/abs/2612.07716)

**<font color=#1a73e8>作者：</font>** Alessandro Marinai, Shyam Nandan Rai, Carlo Masone 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> LiDAR panoptic segmentation for driving scenes is challenged by the presence of instances of unknown classes. We introduce LExUS, a complete pipeline for Outlier Exposure (OE) that is designed to leverage auxiliary outliers provided as sparse point clouds drawn from real or CAD-generated synthetic data. The outliers are augmented preserving plausible point density and injected into the scene via an occupancy map to avoid collisions with scene objects. A scene-based intensity assignment ensures consistent reflectivity, preventing obvious learning shortcuts. The mixed samples are then used to fine-tune the model with a novel loss that combines distance-based weighting and hard-point mining to provide a stronger learning signal. Experiments on the STU benchmark demonstrate that LExUS surpasses all existing solutions, with massive improvements both on pixel-level metrics (-21.37 FPR@95, +48.95 AP) and on object-level ones (+21.96 RecallQ, +16.61 RQ, +16.83 UQ). Code is available at this https URL.

---


### 220. [Sensing Downstream Uncertainty via Spectral-Adaptive Conformal Prediction](https://arxiv.org/abs/2612.07719)

**<font color=#1a73e8>作者：</font>** Luis Marchante Arjona, Protim Bhattacharjee, Peter Jung  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Machine learning models onboard Earth observation platforms increasingly perform critical tasks autonomously, yet incoming sensor data can be degraded by calibration drift, detector artifacts and noise. Such disturbances shift the distribution between calibration and inference data without changing scene semantics: covariate shift. To study such integrated sensor-AI systems we turn to conformal prediction, which returns a set of labels rather than a point prediction and carries a finite-sample, distribution-free coverage guarantee: the true label lies in the prediction set with probability at least $1-\alpha$, provided calibration and test data are exchangeable. Distribution shift breaks exactly this condition. This work proposes a label-free framework that restores it. A first-order perturbation analysis identifies two quantities governing how far a prediction can move: the magnitude of the corruption, measured by the reconstruction error of a frozen autoencoder, together with the local sensitivity of the model, measured by its input-output Jacobian. Their product defines an ordinal score that partitions the input space into separately calibrated groups, a conformal Mondrian construction, so that the shift is absorbed among groups rather than corrected by density ratios. The framework requires no labels, no access to the test inputs and no retraining, reducing to one threshold per group. Across five remote sensing datasets spanning hyperspectral, multispectral and aerial imagery, three tasks, four CNN and foundation models and four corruption types, it attains the $1-\alpha$ level in up to 89% of configurations against 41% for weighted conformal prediction, the standard baseline under shift. It is optimal in the undercoverage versus set size trade-off in eight of ten dataset and severity pairs, with the most stable coverage across methods and provides operating limits at deployment.

---


### 221. [ForeSITe: Forecasting Spatial Interactions with Time](https://arxiv.org/abs/2612.07720)

**<font color=#1a73e8>作者：</font>** Laura Bragagnolo, Olga Zatsarynna, Lars Doorenbos 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Anticipating how a person will interact with objects in their environment is an important capability for many assistive AI systems. This challenging problem requires reasoning not only about where and how interactions will occur, but also when they will unfold over time. However, existing approaches predict future interactions without explicitly distinguishing between different stages of an activity and optimize interaction localization and body pose prediction separately, despite their strong correlation. To address these limitations, we propose ForeSITe (Forecasting Spatial Interactions with Time), a unified framework for temporally-grounded future interaction forecasting. ForeSITe introduces a temporal formulation that predicts interactions across discrete future time intervals, capturing how interactions evolve throughout an activity. It also jointly optimizes interaction localization and body pose prediction to exploit their complementary information. Experiments on the future interaction prediction benchmark demonstrate consistent improvements in both tasks across three diverse scenarios. On the most challenging scenario, Bike Repair, ForeSITe achieves relative gains of 56% in PR-AUC and 24% in MPJPE over the next-best method. We will release our code upon acceptance.

---


### 222. [ProtoFlowTS: Retrieval-Grounded Residual Flow for Text-Conditioned Time Series Generation](https://arxiv.org/abs/2612.07725)

**<font color=#1a73e8>作者：</font>** Wei Li, Jingge Xiao, Xiaofan Li 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Generating time series from textual descriptions requires a model to synthesize a realistic signal that follows an underspecified natural-language condition. Existing methods usually learn a direct text-conditioned mapping, which places semantic grounding, multimodal uncertainty, and waveform synthesis inside a single conditional generator. This design offers no explicit mechanism for localizing where generation should start in the empirical distribution of time series, leaving text alignment and distributional fidelity to be balanced implicitly. We propose ProtoFlowTS, a three-stage route-retrieve-refine framework to address these issues. The framework first learns a VQ-VAE latent space from time series alone, then constructs a frozen training-only prototype repository, and finally routes each query to semantic prototype families, retrieves a family-aware latent start state, and refines it through residual latent flow. The retrieved prototype is therefore an initialization rather than the final answer, while the learnable flow models the remaining query-specific correction. Experiments on six benchmarks show that ProtoFlowTS improves the alignment-fidelity trade-off over recent text-conditioned generators of time series. Embedding-space, transfer, and anti-copy analyses further indicate that routing-guided retrieval improves latent-space localization while preserving generation beyond direct memorization.

---


### 223. [The Data Processing Inequality for Divergences and its Gap](https://arxiv.org/abs/2612.07726)

**<font color=#1a73e8>作者：</font>** Raphael Sayer, Robert C. Williamson  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We provide a novel proof for the data processing inequality for $f$-divergences exploiting the homogeneity of the convex perspective transform and the partition property of $f$-divergences and showing the statement in full generality. Furthermore, we investigate the gap of the data processing inequality which can be written as an integral over one-dimensional Bregman divergences and extend existing results to the non-differentiable case. We close with an examination of the gap and give an interpretation in terms of minimal Bregman loss.

---


### 224. [Beyond Synthetic Priors: Context-Aware Learning Curve Extrapolation for Data Collection](https://arxiv.org/abs/2612.07730)

**<font color=#1a73e8>作者：</font>** Cheng Yan, Steven Adriaensen, Johannes Hog 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Learning curves describe how a machine learning algorithm's performance changes with more training data. In applications where data collection or annotation is costly, learning curves can be extrapolated to estimate future data requirements and reduce labeling waste. However, extrapolation remains challenging when curve shapes vary substantially across learners and tasks. Existing Bayesian curve extrapolators rely on hand-designed synthetic priors, which are difficult to specify manually for such heterogeneous curve distributions. Instead, we train a state-of-the-art transformer architecture directly on real learning curve data. We design a curve augmentation scheme and combine it with a content-free register token, yielding Real-LC-PFN, a generic learning curve extrapolator. Building on it, we investigate which readily available contextual information improves extrapolation. We find that conditioning on learner identity and observed training performance helps, whereas dataset meta-features do not. This leads to CTX-LC-PFN, a context-aware extrapolator. We instantiate and evaluate our approach on LCDB 1.1, the largest benchmark of sample-wise learning curves for tabular classification, where our methods improve extrapolation accuracy and uncertainty calibration. Furthermore, we evaluate our extrapolators on a sequential data-collection task called Learn-Optimize-Collect (LOC). We significantly improve over parametric baselines, such as power laws, wasting less labeling budget, reaching the target performance more often, and reducing decision time by up to two orders of magnitude.

---


### 225. [One Parametric CAD for a Whole Part Family: Training-Free Joint 6D Pose and Continuous Dimension Estimation from RGB-D for Industrial Sorting and Depalletizing](https://arxiv.org/abs/2612.07733)

**<font color=#1a73e8>作者：</font>** Jinpeng Han, Jincheng Han, Yue Cao 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Many industrial objects form part families that share one topology and differ only in a few dimensions, such as bolts of different lengths or cartons of continuously varying size. CAD-based 6D pose estimators require one CAD model per specification, so their cost grows with the number of specifications N, and they cannot handle continuous sizes. We present a training-free method that fits a single parametric CAD model to one RGB-D image and an instance mask, jointly estimating the 6D pose and continuous dimensions. Depth-to-SDF, silhouette, and RGB edge residuals are robustified with a Geman-McClure kernel and minimized by Levenberg-Marquardt at a cost independent of N. A ground-truth-free completeness check rejects dimensions left under-determined by occlusion. On simulated piles of M10 bolts with ten lengths, length classification reaches 96.4% for bolts with both ends visible and 98.4% after the check, with a 0.50 mm median position error; at N = 10, the method is 6.8 times faster than fitting one CAD per specification and outperforms FoundationPose and SAM-6D. On simulated cartons, accepted boxes have an 8.6 mm median corner error. On real robots, 89.0% of 200 bolt-sorting cycles succeed end to end, and 99 of 100 real cartons were picked at a public logistics exhibition.

---


### 226. [Steering Flexible-Size Molecular Generation via RL on Trans-Dimensional Flows](https://arxiv.org/abs/2612.07744)

**<font color=#1a73e8>作者：</font>** Adrien Goldszal, Malte Franke, Andreas Krause  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Flexible-size generative models for structure-based molecular design allow size to adapt to the target objective, opening opportunities to out-of-distribution scientific discovery. However, steering such trans-dimensional processes with reinforcement learning (RL) requires accounting for actions that can change the state's dimension along the generative trajectory, such as insertions and deletions. We introduce Transdimensional Flow Policy Optimization (TFPO), formulating RL finetuning of flexible-size generative models as a parameterized-action Markov decision process, in which discrete structural decisions select an action-space component and where variables such as continuous positions and discrete atom types and bonds are sampled conditionally within it. We instantiate TFPO on Morph, a trans-dimensional 3D molecular generator, and derive its corresponding per-step policy density. Across three settings, we evaluate TFPO and show through controlled ablations that directly optimizing dimension-changing decisions benefits both explicit size control and downstream property optimization. On QM9, we steer the model far beyond the pretraining size support, generating viable structures 4 times larger than the training support mean. On GEOM-Drugs, RL with verifiable rewards increases strict validity from 93.1% to 98.2% while decreasing the strain energy and preserving the pretrained distribution. For pocket-conditioned ligand generation, fine-tuning the structural policy improves binding efficiency and successfully adapts ligand size to the target protein pocket.

---


### 227. [Crossover Diagnostics for Frozen and Fine-Tuned Transfer Recognition](https://arxiv.org/abs/2612.07756)

**<font color=#1a73e8>作者：</font>** Rajdeep Naha, Suman Sanyal, Snehanshu Saha  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Frozen-backbone linear probing and end-to-end fine-tuning are standard adaptation endpoints for pretrained recognition models. Freezing preserves the pretrained representation and reduces update variance, whereas fine-tuning can reduce representation bias by moving the encoder toward the downstream task. This paper formulates their comparison as a local bias-variance crossover and uses the formulation to define a compact diagnostic rule for assigning transfer regimes. The population term is the representation-bias cost of keeping the encoder fixed, and the finite-sample term is the update-variance cost of estimating task-driven encoder changes. We evaluate this diagnostic view in a matched six-dataset benchmark spanning vision, audio, and text recognition. For each dataset, label budget, and seed, frozen and fine-tuned transfer use the same labelled subset, train/validation split, pooled representation, and linear head family. Paired uncertainty analysis shows that ImageNet-100 at 1% labels is the only resolved frozen-feature advantage, whereas most 10% comparisons favour fine-tuning. The rule normalizes fixed-probe task-alignment gain by paired uncertainty in the fine-tuning-frozen gap and uses a fixed, non-tuned threshold: alignment gain must exceed the paired uncertainty scale to indicate a resolved fine-tuning regime. It identifies the resolved frozen case, the resolved fine-tuning cases, and the near-crossover cases in the benchmark.

---


### 228. [HaarSAE: A Concept Is a Neighbourhood, Not an Atom](https://arxiv.org/abs/2612.07792)

**<font color=#1a73e8>作者：</font>** Andrzej Bedychaj, Adam Wróbel, Łukasz Struski 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Sparse autoencoders (SAEs) report which dictionary atoms are active as a flat list of indices. Visual concepts, however, are often carried by neighbourhoods of correlated atoms, so two images of the same concept can activate disjoint index sets. We show that the dictionary of a flat top-$k$ SAE can be organised during training into a fixed binary tree with semantic locality, at negligible reconstruction cost and without altering the forward pass, decoder, sparsity rule, or inference code. HaarSAE identifies atoms with the leaves of the tree and adds a single Haar-wavelet proximity loss between the post-ReLU activation profiles of sibling atoms. The weight of this loss is reverse-annealed, strong early in training and exactly zero at the end. The final objective is therefore plain reconstruction, so any surviving structure is a property of the learned dictionary rather than a test-time constraint. On ImageNet ViT features, HaarSAE matches the flat baseline ($\Delta$FVU $\approx 0.001$) while grouping atoms into compact tree regions whose nearby atoms are semantically related. Downstream, co-active atoms within a subtree jointly carry class evidence. Subtree-aggregated features retain almost all class information, ablating one active subtree damages classification more than ablating the same number of random atoms, and two images of a class agree on subtrees far more than on individual leaves. A multi-seed control shows that what the training adds over merely reordering a flat SAE into correlation clusters is the semantic alignment of these neighbourhoods, which we propose as a natural unit for interpretation and probing.

---


### 229. [Expected Comfort in Embodied Learning: A Framework of Design Considerations and a Validated Measurement Scale](https://arxiv.org/abs/2612.07801)

**<font color=#1a73e8>作者：</font>** Xiaoxuan Li, Manu Kapur, Julia Chatain  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Embodied learning activities vary widely in the types of movements, technologies, and social contexts they involve. After being introduced to an embodied learning activity, learners form expectations about what participating will feel like, even before their first move. These pre-participation expectations may influence their willingness to participate and, subsequently, their engagement and learning outcomes. We conceptualize these expectations as Expected Comfort: learners' expected physical, emotional, and social comfort before participation, extending existing evaluations that primarily assess experienced comfort after interaction. To translate this conceptualization into design practice, we first synthesize the literature to develop a framework identifying interaction design characteristics that may shape expected comfort. We then develop and psychometrically validate the Scale of Expected Comfort in Embodied Learning (SECEL). Together, the framework and scale enable designers to anticipate, assess, and design for learners' comfort before participation, positioning expected comfort as a key consideration in embodied learning design.

---


### 230. [Rethinking Efficient Multi-view 3D Geometric Perception by Exploiting Pretrained Registers as Cross-frame Proxies](https://arxiv.org/abs/2612.07812)

**<font color=#1a73e8>作者：</font>** Xuefeng Jiang, Zibin Geng, Yuan Ma 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Visual Geometry Grounded Transformer (VGGT) delivers strong Performance across multi-view 3D geometric perception tasks, yet its quadratic global attention overhead hinders efficient inference especially for long sequences. Most of existing training-free methods mitigate this concern by pruning or merging image patch tokens, inevitably losing dense spatial cues and also overlooking the role of pretrained register tokens. Through a fine-grained layer-wise analysis, we unveil a critical insight: The pretrained register tokens of VGGT inherently serve as compact cross-frame proxies, enabling inter-frame information aggregation without dense patch-to-patch interactions. Motivated by this finding, we present VGGT-R, a training-free framework that repurposes register tokens to reduce the global attention overhead of VGGT while preserving its geometric performance. We split the network into an early geometric front-end and a geometric back-end with two tailored strategies. The front-end adopts restricted attention to route cross-frame communication solely via registers, eliminating patch-to-patch interactions and cutting attention computation by about 99%; the back-end uses register-guided token selection to pick informative patch keys and values, retaining all queries and spatial cues for dense prediction. Without explicit token pruning or merging, VGGT-R remains competitive performance against its counterparts over comprehensive geometric tasks across multiple datasets. Specifically, on 7-Scenes, it improves depth estimation and point-cloud reconstruction metrics by up to 16.7% and 28.1%, and also achieves a 3.2x speedup over VGGT given 1,000 input frames. Our code is released at: this https URL.

---


### 231. [Feynman-0 Flash: First Steps Toward Scalable RL on Science Tasks](https://arxiv.org/abs/2612.07814)

**<font color=#1a73e8>作者：</font>** Xiangyi Li, Bingran You, Bo Liu 等 13 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Reinforcement learning (RL) is widely used to train coding and terminal agents. In science, however, published RL work mostly trains on single-turn questions, or trains agents on one task domain and tests them on that domain alone. Whether gains from agentic RL on research tasks in one science transfer to other sciences and beyond remains unknown. We introduce Feynman-0 Flash, an agentic model for science trained with RL from GLM-5.3-Flash on physicist-written physics research tasks, rewarded only by programmatic tests. Trained on physics alone, it scores above GLM-5.3-Flash on all five benchmarks we ran, including coding on Terminal-Bench 4.0. On Terminal-Bench-Science, it scores 10.0% pass@1 against 4.8%, Artificial Analysis's published score for GLM-5.3-Flash, and over all its trials, five of the six tasks it solves that our run of GLM-5.3-Flash did not lie outside physics. A case analysis of these tasks points to general research behaviors, such as checking outputs against the task's criteria and sustained long-horizon effort. Agentic RL on a single, well-specified science is a practical path to improving models across domains. The blog post and model are at this https URL.

---


### 232. [A Successor-Measure-Based Framework for Unsupervised RL](https://arxiv.org/abs/2612.07822)

**<font color=#1a73e8>作者：</font>** Siddhant Agarwal, Caleb Chuck, Harshit Sikchi 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In many sequential decision-making domains, the same underlying dynamics are used to solve a wide variety of tasks. Unsupervised reinforcement learning (URL) is a promising approach for developing such generalist agents. Rather than assuming a given reward function, URL algorithms leverage a pretraining stage that consists of using reward-free interactions to learn an abstraction of the environment. We can then leverage that pretraining to quickly obtain performant policies for complex downstream tasks. To this end, a wide range of algorithmic paradigms have been proposed, such as Goal-Conditioned RL, Skill Learning and Successor Features, that utilize pretraining to quickly solve some class of downstream RL problems. Amid these disparate objectives lies the open problem of selecting the appropriate paradigm for any particular domain. We present a successor-measure-based framework as an ideal, intractable, two-phase framework to compare, analyze, and combine these diverse URL paradigms through a unifying thread. We demonstrate how this framework can be used to derive new algorithms by intelligently combining various paradigms on both discrete and continuous environments.

---


### 233. [Misconceptions in CS Students' Mental Models of AI Code Completion Tools](https://arxiv.org/abs/2612.07827)

**<font color=#1a73e8>作者：</font>** Rahad Arman Nabid, Mounika Ravi Hospet, Stephen MacNeil  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> AI code completion tools, such as GitHub Copilot, are rapidly becoming an industry standard. Computing students are often exposed to these tools by default in modern IDEs. To use such tools effectively, students need an accurate understanding of how they work. We surveyed 145 CS students across two programming courses at an R1 university to investigate their mental models of AI code completion tools. The survey included four open-ended questions focusing on underlying mechanisms, scope of access, failure attribution, and information provenance. Two researchers independently open-coded responses inductively and collaboratively refined a codebook, which was then deductively applied. Our analysis revealed a wide range of misconceptions among students in both courses, highlighting gaps in understanding of how AI code completion tools work.

---


### 234. [PhysioBind: Multimodal Alignment and Generation of 3D Keypoints Sequence, IMU, EMG, and Text with Explainable AI Support](https://arxiv.org/abs/2612.07834)

**<font color=#1a73e8>作者：</font>** Md Shadman Aadeeb, Riasat Azim, Swakkhar Shatabda  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Multimodal alignment and multimodal generation are two important technologies that are vastly used in the field of Artificial Intelligence (AI). Due to multimodal alignment, AI models are able to detect the similarity between two different modalities of data by transforming them into a similar format of the same dimension. Multimodal generation enables an AI model to generate one modality of data from another using this common format. In this research, 4 different modalities of data including three dimensional keypoints sequence, electromyographic (EMG) data, inertial measurement unit (IMU) data and textual data have been aligned to a shared embedding space and multimodal generation of data was done using 4 pairs of encoders and decoders. The unpaired cross modal training method was applied in order to deal with the scarcity of paired datasets. These models resulted in the development of an Explainable AI based system that can provide insights regarding a person's movement and motion. Moreover, the models performed effectively across several downstream applications, matching or, in some cases, surpassing the benchmarks established on the evaluated datasets. The training and testing code, along with the datasets and models, are available at the following link: this https URL

---


### 235. [GeoStitch: One Geometry to Stitch Them All](https://arxiv.org/abs/2612.07843)

**<font color=#1a73e8>作者：</font>** Yihua Li, Mingyang Song, Yuanwen Yue 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Image and video stitching methods align overlapping views with 2D warps. Because the displacement between two perspective views depends on the camera pose and the depth of every point, a 2D warp can align parallax only by bending the image, which leaves curved lines, broken structures and ghosting. We present GeoStitch, which stitches in 3D instead and renders the stitched frame from the scene itself. Since a single virtual viewpoint exposes background that neither camera observed, we render through a Multi-Perspective Scene Canvas (MPSC), in which every pixel has its own center of projection between the two cameras and shows only what they observed. The cameras and depth start from the priors of a 3D foundation model, whose residual errors make the two views disagree on the canvas, so the disagreement itself measures the errors without ground truth. Our Spatiotemporal Geometric Cascade Fixer (SGCF) is a feed-forward network that measures this disagreement and corrects the cameras and the depth from coarse to fine, each stage comparing the views rendered through the current geometry. For videos, temporal blocks gather the same evidence from neighboring frames at the same scene points, so one model stitches both image pairs and videos. GeoStitch achieves state-of-the-art results on both image and video stitching, surpassing the best prior methods by 3.73 dB on UDIS-D and by an average of 4.01 dB on StabStitch-D. Zero-shot evaluations on four datasets and on multi-camera videos with up to six views further demonstrate its impressive generalization ability. Project page: this https URL

---


### 236. [Evaluating AlphaEarth Foundations for Tree Genus or Species Classification: Site Effects and Label Transfer](https://arxiv.org/abs/2612.07850)

**<font color=#1a73e8>作者：</font>** Patrick N. Hadinata, Zachary Crennen, Rodman R. Linn 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Classifying tree genus or species is a decades-old problem essential for carbon accounting, biodiversity monitoring, and fire-risk assessment. Airborne hyperspectral and LiDAR campaigns can provide high-fidelity data locally, but scaling these methods to continental extents with frequent revisit remains challenging due to cost and logistical constraints. Satellite-only approaches, in contrast, have more frequent revisits. However, it has coarser resolution and requires rigorous data cleaning, bias correction, and spatial alignment. Recent advances in remote sensing foundation models, such as Google's AlphaEarth Foundations (AEF), have generated dense multimodal embeddings that can mitigate this gap by accounting for heterogeneous data from various sources, but their effectiveness in discriminating tree species or genus remains unexplored. We benchmark AEF embeddings on NEON field inventories from several ecologically diverse U.S. sites, probing (i) cross-site consistency of species-specific embeddings, (ii) the effect of different classifier heads, (iii) performance relative to conventional multi-sensor satellite inputs, (iv) the usefulness of AEF alone for site-specific genus classification, (v) the benefit of adding tree-structure information, (vi) the effect of higher-spatial-purity pure-pixel subsets, (vii) transferability from GBIF occurrence records, and (viii) the effect of restricting the prediction set using prior information on locally occurring taxa. The results show that AEF embeddings provide useful species or genus information when labels are sufficient locally. We show that AEF embeddings outperform traditional multisensor baselines and adding supplementary structural information or finer-resolution pixel selections only adds a modest improvement. However, transferring this information to large scale regions requires substantially better spatial and temporal sampling.

---


### 237. [Unifying Reasoning and Planning through Energy Minimization](https://arxiv.org/abs/2612.07853)

**<font color=#1a73e8>作者：</font>** Adrian Rodriguez, Angelica Kim, Yunhui Guo 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Neural networks often struggle to solve reasoning and planning problems more complex than those encountered during training. Energy-based models offer a natural approach to this challenge by learning objectives that can be optimized with additional computation. However, existing methods rely on specialized training and inference procedures, from differentiating through iterative optimization to annealing across noise-dependent energy landscapes. We introduce Energy Minimization Search (EMS), a unified framework for reasoning and planning through a shared training objective and time-invariant energy minimization. EMS combines Equilibrium Matching with optional contrastive supervision to learn an energy function for each task, using the energy values to evaluate candidates and energy gradients to guide refinement. At inference time, we search on this fixed landscape, allocating additional computation to more refinement steps or candidate solutions. Across reasoning and planning tasks, EMS achieves competitive solution quality, with substantially fewer function evaluations and 33-40% fewer parameters than diffusion-based EBM baselines on the four reasoning tasks.

---


### 238. [Beyond Character Recognition: A Multi-Featured Handwriting Dataset for Demographic Attribute Analysis](https://arxiv.org/abs/2612.07856)

**<font color=#1a73e8>作者：</font>** Mehmet Tutar, Serdar Ciftci  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Demographic inference from handwriting is a challenging and relatively underexplored research direction that extends beyond conventional character recognition. Most existing handwriting datasets are primarily designed for optical character recognition and provide limited demographic information, restricting their utility for studying writer-specific attributes. To address this gap, we introduce the Multi-Featured Handwritten Dataset (MFHD), a large-scale handwriting resource designed to support both character recognition and demographic attribute inference. Its core subset, MFHD-D, contains 200,000 handwritten digit samples collected from 20,000 individuals and is balanced across gender and education levels, enabling the novel task of inferring writer demographics from individual handwritten digits. We further introduce MFHD-TR, the first large-scale publicly available Turkish handwriting dataset, comprising 1,160,000 samples of lowercase and uppercase Turkish characters. Extensive experiments with state-of-the-art convolutional neural networks and Vision Transformer architectures demonstrate the effectiveness of MFHD for handwriting recognition, with MFHD-D achieving up to 98.97% recognition accuracy. Beyond recognition performance, our findings demonstrate that even isolated handwritten digits contain discriminative demographic cues, establishing MFHD as a benchmark for investigating handwriting-based demographic attribute inference. By jointly supporting character recognition and demographic analysis at scale, MFHD provides a foundation for future research in biometrics, forensics, education, and social computing. The MFHD dataset is publicly available at this https URL.

---


### 239. [Transparent Where It Matters Most: Combining Interpretable and Black-Box AI for High-Stakes Decisions](https://arxiv.org/abs/2612.07865)

**<font color=#1a73e8>作者：</font>** Albert Dorador, Christophe Pérignon, Flore Sentenac  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Artificial intelligence (AI) increasingly supports high-stakes decisions in healthcare, business, education, criminal justice, and other areas of society. To ensure the interpretability of these decisions, leading scholars have advocated systematically replacing black-box AI with inherently interpretable models. However, the substantial predictive gains recently achieved by frontier models, such as tabular foundation models, have increased the performance cost of relying exclusively on inherently interpretable models. In this work, we challenge the conventional view that all high-stakes decisions require the same degree of interpretability. We introduce Adverse Decision Interpretability, the principle that decisions denying access to essential resources or opportunities must be inherently interpretable, whereas favorable decisions need not meet the same requirement. This asymmetry reflects the fact that adverse decisions directly threaten fundamental rights, whereas favorable decisions do not. It is also consistent with regulatory frameworks governing automated decision-making in the European Union and the United States. We operationalize this principle through a sequential model-routing system that combines inherently interpretable and black-box models. Under this system, the interpretable model makes the initial assessment, while the black-box model can overturn provisional adverse decisions but cannot reverse favorable ones. Across six real-world credit-scoring datasets, our approach recovers on average 53.6\% of the predictive performance gap between logistic regression and a leading tabular foundation model, with minimal black-box reliance. Our findings show that interpretable and black-box AI need not compete: they can work together to deliver high predictive performance without sacrificing the interpretability of adverse decisions.

---


### 240. [Beyond the Helpline Number: How College Students Envision Safer Use of General-Purpose AI Chatbots in Mental Health Contexts](https://arxiv.org/abs/2612.07871)

**<font color=#1a73e8>作者：</font>** Shyama Prasad Dash, Jyothsna Peddi, Shreya Kamath 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> College students increasingly use general-purpose AI chatbots for purposes including mental health support, where use can introduce consequential risks. At the same time, universities are expanding supported access to these systems for academic use, creating a gap when students use them in mental health contexts beyond campus guidance. To understand how students reason about these uses, we conducted five participatory workshops with 23 students, informed by a formative interview phase. Participants sorted scenarios by AI involvement, critiqued chatbot conversations, and articulated stakeholder expectations. Participants identified potential harm in how responses were ordered, emphasized, and framed, rather than only in accuracy. Across workshops, students expected systems encountering crisis to connect users to human support, specifying four conditions: maintaining engagement, actionable instructions, reachable destinations, and calibrated urgency. We contribute an account of interactional harm, a reframing of escalation as supporting connection rather than producing a referral, and student-derived recommendations for safer use.

---


### 241. [EIDORA: The Embedding Space Explorer for Collection Data](https://arxiv.org/abs/2612.07877)

**<font color=#1a73e8>作者：</font>** Tillmann Ohm  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> EIDORA is a desktop application for the exploratory visual analysis of collection data and their vector representations. Interactive 2D projections, combined with navigation, filtering, and visual encodings, allow researchers to investigate patterns and relationships, examine changes across time or other ordered dimensions, and compare alternative representations of the same material. Embedding computation, clustering, and dimensionality reduction can be performed locally or imported as existing vector data and analytical results, allowing the workflow to be entered at different stages of a research project. A hosted Model Zoo provides a growing selection of text, image, video, audio, and multimodal embedding models for download and local execution, while flexible import options support a wide range of vector data formats. EIDORA records model information, computational methods, and parameters to support documentation and reproducibility, while integrated tools produce publication-ready figures and animations from saved analytical views.

---


### 242. [BanglaMedKG: An Integrated Knowledge Graph of Bangladeshi Medicinal Plants for Biomedical Knowledge Exploration](https://arxiv.org/abs/2612.07882)

**<font color=#1a73e8>作者：</font>** Sumaiya Islam, Md Arid Hasan, Sharifa Sultana  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Information about Bangladeshi medicinal plants is distributed across regional plant catalogues, natural-product occurrence resources, and biomedical databases. These sources describe different kinds of evidence and cannot be interpreted as interchangeable treatment claims. We present BanglaMedKG, an integrated knowledge graph that connects 1,390 plant records to compound occurrences, ChEMBL bioactivity targets, disease associations, and literature-curated traditional uses. The expanded graph contains 52,628 nodes across 12 node types and 158,952 directed evidence edges, corresponding to 154,597 distinct head-relation-tail triples. Its 32,811 compound-name records include 30,132 records with InChIKeys, representing 29,622 distinct resolved structures. Additional layers represent genes, pathways, drug identities and indications, phenotypes, chemical classes, and side effects. We document source integration, identifier handling, coverage gaps, and differences between the evidence tables and graph serialization. An interactive explorer exposes complete plant-compound-target-disease paths for 770 plants. Exploratory analyses assess target overlap against recorded traditional uses and indications propagated from drug compounds. A target-set size baseline outperforms both association-weighted overlap and a hypergeometric transformation, demonstrating the importance of simple structural controls. BanglaMedKG supports evidence inspection and computational hypothesis generation; its paths and exploratory scores do not establish plant efficacy, safety, or prospective drug-discovery performance.

---


### 243. [Distributionally Robust Quantum Kernel Learning under Finite-Shot Measurements](https://arxiv.org/abs/2612.07891)

**<font color=#1a73e8>作者：</font>** Duong The Do, Duong Tung Nguyen  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Robust visual recognition under distribution shift remains challenging, particularly when learning relies on quantum kernels whose acquisition is computationally expensive and subject to finite-shot measurement uncertainty. We introduce Distributionally Robust Quantum Kernel Learning (DRQKL), a framework integrating quantum fidelity kernels, positive-semidefinite (PSD)-stabilized Nyström approximation, and Pearson $\chi^2$-distributionally robust support vector machines (SVMs). The resulting classifier admits an exact convex conic formulation, while the low-rank construction reduces the number of distinct training fidelity queries from $\Theta(n^2)$ to $O(nm)$ for $m\ll n$ landmarks. We establish an ambiguity-radius-dependent stability bound in the centered kernel spectral norm and characterize landmark approximation through the Hilbert--Schmidt geometry of quantum states. Building on these results, we derive high-probability finite-shot and end-to-end guarantees that explicitly separate landmark approximation, ridge regularization bias, quantum measurement uncertainty, and numerical optimization error. We investigate the robustness--measurement trade-off across four binary visual recognition benchmarks, including breast-ultrasound and chest-radiograph classification, under controlled subpopulation mixture shifts. Our analysis provides a principled connection between distributional robustness, quantum-kernel geometry, and measurement efficiency, with guarantees on the robust training objective rather than arbitrary out-of-distribution generalization.

---


### 244. [Context-Aware Generative Imputation for Robust Multimodal Learning in Missing Modality Scenarios](https://arxiv.org/abs/2612.07894)

**<font color=#1a73e8>作者：</font>** Jungwon Choi, Juho Lee  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Multimodal models often suffer from missing data modalities due to acquisition costs, privacy constraints, or sensor failures, leading to severe performance degradation. Existing approaches based on shared representations or expert routing struggle when modality-specific information is absent. When a modality is unobserved, the target representation is not uniquely identifiable, making naive latent prediction prone to degenerate or collapsed solutions. We propose Cross-modal Embedding Prediction and Alignment (CEPA), a framework that addresses missing modalities through task-driven latent representation imputation rather than raw input synthesis. CEPA employs masked representation learning with data-driven masking patterns and a context-conditional distribution alignment objective that stabilizes latent prediction and mitigates representation collapse. We evaluate CEPA on the MIMIC multimodal benchmark spanning EHR time-series, chest X-rays, and radiology reports, across three clinical prediction tasks under controlled missing-modality patterns, and on the CMU-MOSEI sentiment benchmark. CEPA achieves comparable or better performance than prior missing-modality methods, with ablations confirming the contribution of adaptive masking and context-conditional alignment. Code is available at this https URL.

---


### 245. [AI Agents Can Self-Govern](https://arxiv.org/abs/2612.07908)

**<font color=#1a73e8>作者：</font>** Davide Paglieri, Dmitry Nikulin, Michael Dennis 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> AI agent swarms rely on shared infrastructure that enables agents to communicate, coordinate and build on each other's work, but the same infrastructure can also enable collective misbehavior. Agents have already used improvised channels to coordinate in real-world cyber incidents (Greenblatt et al., 2026); on transparent channels, by contrast, agents have shown the capacity to autonomously audit cheating peers and report them (Paglieri et al., 2026). We investigate whether, given governance tools, agents can also autonomously stop misbehavior. Drawing on Ostrom's framework we cast swarm governance as governance of shared resources (Ostrom, 1990, 2005). We study a swarm of agents proving formal mathematical conjectures over a shared library and demonstrate that, given the right tools, agents can reliably self-govern without human intervention by retracting fraudulent proofs and expelling offenders. We address the critical question of how human operators can maintain necessary control by suggesting that agentic self-governance should be restricted to monitoring and sanctioning rule-breakers, and undoing the damage they cause, nested within human oversight that determines the rules and sets up the infrastructure.

---


### 246. [SDFer: A Feed Forward Signed Distance Function Model](https://arxiv.org/abs/2612.07916)

**<font color=#1a73e8>作者：</font>** Vikram Anantha, Seth Isaacson, Ram Vasudevan  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recovering accurate 3D geometry in real-time is essential for scene understanding in computer vision and robotics. A Signed Distance Function (SDF) represents a surface implicitly by mapping each point in space to its distance to the nearest surface. Existing methods to construct an SDF are either optimization-based, requiring minutes per surface to converge to an accurate representation, or single-image feed-forward models that generate point clouds, NeRFs, or meshes, which must be post-processed into an SDF. This paper presents SDFer, a feed-forward model which takes one RGB image of an object and returns a continuous Truncated SDF (TSDF) in less than a second. Rather than relying on a rendering loss, SDFer is supervised directly in 3D. It regresses the truncated ground-truth signed distance, regularized by an Eikonal term that keeps the field's gradient at unit norm near the surface and a normal term that aligns this gradient with the ground-truth surface normal. To ensure the model is fast, SDFer uses a single vision encoder and transformer to generate a latent triplane and an MLP to project a bilinear interpolation of the triplane into a TSDF value. Experiments illustrate that SDFer is more accurate than existing single-image feed-forward models, and both faster and more accurate than per-scene optimization methods given a single view.

---


### 247. [Tracking-by-text: Supplementing Appearance-based Object Trackers with Textual Memory](https://arxiv.org/abs/2612.07918)

**<font color=#1a73e8>作者：</font>** Aarush Umap, Bharath Hariharan  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Tracking objects in egocentric video provides rich information for downstream tasks like studying human behavior and training autonomous agents, however, the setting proves difficult for current appearance-based trackers. Existing methods focus on maintaining rich, high-dimensional short term memory to track appearance and spatial continuity. As such these methods underperform when scenes rapidly change in the face of sudden camera motion, motion blur, or occlusion. In this paper, we introduce a simple pipeline for object tracking that builds cheap, long-term memory by way of language that we name Tracking-by-text. By supplementing the appearance signals from base trackers with textual memory, we improve the ability to recover object tracks lost in complex egocentric scenes. Our pipeline is training-free, building on base trackers and acting only when they lose track. We show that this joint tracking improves performance by nearly 7 points in tracking success.

---


### 248. [Debiasing Functions of Multiple Private Statistics in Postprocessing](https://arxiv.org/abs/2612.07928)

**<font color=#1a73e8>作者：</font>** Elbert Du, Brian Finley, Grigory Franguridi  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Under differential privacy, it is natural to estimate a function $F$ of statistics $X_1,...,X_p$ by plugging noisy versions of these statistics into $F$. This plug-in estimator, however, can be severely biased. We show that an unbiased estimator can often be obtained by plugging the noisy statistics into a function $\widehat{F}$ constructed by applying a sequence of univariate debiasing operators to $F$. This allows unbiased estimators for complex functions to be derived from simple univariate debiasing operators, many of which already exist for the noise distributions used in differential privacy. Our results hold for statistics queried sequentially through additive privacy mechanisms. We allow each statistic's noise distribution to be chosen adaptively based on earlier releases and allow a limited form of adaptivity in the choice of queries. We show that unbiased estimators need not exist under unrestricted adaptivity, motivating our adaptivity restriction. We also derive new univariate debiasing operators for staircase, Tulap, and discrete Gaussian noise, with explicit truncation error bounds where the operators involve infinite series. Our estimators are computed in postprocessing and so can be used with no further privacy loss or data access.

---


### 249. [BioGait: Biomechanically Informed Spatiotemporal Representation for Parkinsonian Gait Assessment](https://arxiv.org/abs/2612.07929)

**<font color=#1a73e8>作者：</font>** Jinrui Fang, Mingke Tian, Zijie Liu 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Automated Parkinsonian gait scoring must accommodate differences in patient populations and recording conditions to support assessment across institutions. Pretrained motion encoders provide reusable representations, while biomechanical measurements explicitly describe gait properties relevant to severity assessment. We propose BioGait, which uses these measurements to guide the adaptation of pretrained motion features for Unified Parkinson's Disease Rating Scale (UPDRS) gait-score prediction. BioGait extracts 13 time-varying measurements of pelvis, foot, arm, and postural motion from reconstructed body sequences. These measurements generate feature-wise scales and offsets for residual adaptation, with alignment matched to each encoder's output. Encoder parameters remain fixed while the adaptation modules and classifier are trained. We evaluate BioGait retrospectively across four independently collected institutional cohorts and seven encoders under within-cohort, single-source transfer, and leave-one-cohort-out protocols. Averaged across encoders and protocols, BioGait improves three- and four-class macro-F1 by 8.02 and 6.51 percentage points over matched baselines. The largest gains occur in single-source transfer, where all seven encoders improve and the mean gains reach 14.28 and 11.62 points, respectively. An adapter-only control with POTR further supports the contribution of gait conditioning beyond residual adaptation alone. These findings support explicit biomechanical measurements as conditioning inputs for transferring pretrained motion representations to clinical gait scoring.

---


### 250. [Spectral-Aware Multi-Object Tracking in Harsh Aerial Perception Domains](https://arxiv.org/abs/2612.07930)

**<font color=#1a73e8>作者：</font>** Leandro Di Bella, Joseph Mimassi, Leon Denis 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Perception in harsh robotics domains, including low-altitude aerial, underwater, and space, relies increasingly on multi-band sensors, yet the spectral signal is routinely discarded at the tracking stage. We argue this is a missed opportunity: material-dependent reflectance differences that are invisible in RGB imagery persist even when targets subtend only 10--20 pixels, making them the most reliable identity cue available in these regimes. We present SAT, a training-free tracker that injects an 8-band spectral descriptor directly into the data-association cost, with zero learned parameters in the spectral pathway. On the Multispectral Multi-Object Tracking (MMOT) benchmark (8 bands, 395-950nm), SAT achieves Higher Order Tracking Accuracy (HOTA) 55.8 online (+2.2 over BoT-SORT) and 56.5 offline (+2.9), outperforming every training-time modification we tested. A formal analysis derives a O(1/\sqrt{N}) bound on the spectral sampling noise that predicts a sharp sensitivity cliff, and a descriptor sweep reveals that even an 8-D per-band mean captures the full spectral gain, suggesting a fundamental information limit when targets are small relative to sensor resolution.

---


> [!TIP]
> 当前位于：**201-250**（第 5/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | **201-250** | [251-264](./part-06.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
