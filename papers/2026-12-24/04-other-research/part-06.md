# 📦 其他研究 | 2026年12月24日

> 本类共 **287** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**251-287**（第 6/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | **251-287**

---

### 251. [The Serial Sampling Exponent under Functional Inequalities](https://arxiv.org/abs/2612.37448)

**<font color=#1a73e8>作者：</font>** Zhen Zou, Minze Wang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> At total variation error 1/10 and fixed conditioning, the minimax cost of sampling a smooth density is exp((log d)^{1/2+o(1)}) serial score queries under strong log-concavity, a log-Sobolev inequality, or a Poincare inequality with a warm start. The deterministic upper bound matches the exponent for expected budgets. The lower bound permits potential values and a superpolynomial batch of free draws from an unknown warm law. Below our query bound, the minimax error converges to the sharp worst-case error of returning one draw. The nonconvex examples have exponentially many local minima and negative curvature in a positive fraction of directions at typical points. A trace estimate for Gaussian derivative observations gives a spatial recursion even when queries coalesce. A joint Gaussian tilt accounts for all initial points. We also show that specifying a constant-warm Gaussian proposal permits dimension-independent sampling with potential values under strong log-concavity.

---


### 252. [Duality-Based Neural Warm Starts for TV-Minimization](https://arxiv.org/abs/2612.37449)

**<font color=#1a73e8>作者：</font>** Alex Kaltenbach, Tatjana Schreiber  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In this paper, we construct primal-dual neural warm starts for the nonsmooth total variation (TV) minimization problem. An edge-based primal-dual graph neural network predicts admissible primal-dual pairs in the Crouzeix--Raviart/Raviart--Thomas finite element spaces, where a feasibility map preserves normal continuity of the dual flux while ensuring that its element-wise averages have norm at most one. Using discrete strong duality, we show that the unregularized discrete primal-dual gap equals the sum of the primal and dual energy errors, both pointwise and in expectation. We train the edge-based primal-dual graph neural network without reference solutions by minimizing the empirical mean of the normalized gaps.
For the Huber-regularized problem, we bound the squared $L^2$-norm of the initial residual of a prox-based semi-smooth Newton (SSN) method by the unregularized primal-dual gap and the Huber parameter, with a mesh-independent constant for fixed proximity parameters. A two-triangle counterexample gives admissible primal-dual warm starts with arbitrarily small primal-dual gap and SSN residual for which the first SSN update direction does not exist.
In our experiments, the learned primal-dual warm starts accelerate the Armijo-SSN method primarily by shortening its globalization phase. With network inference time included, median paired speedups over a constant initialization range from 2.19 to 3.78 on instances for which both initializations yield convergence. For the Chambolle--Pock method, however, the same warm starts increase the median iteration count at all three tested resolutions.

---


### 253. [Visibility Patterns as a Source of Identifiability in Causal Representation Learning](https://arxiv.org/abs/2612.37461)

**<font color=#1a73e8>作者：</font>** Shang Gao, Bernhard Sick  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Partial observability can make a system's current state harder to estimate. Yet the pattern of partial observations can help identify the causal factors that make up that state. We show that changing which factors are measured together can make them individually identifiable even when each factor is measured just as often as before. We study a class of nonlinear systems in which each channel measures a known subset of factors. The channels sometimes cover the full state, and the noise terms are independent Gaussians given their scales. We characterize exactly which changes of coordinates preserve the distribution of two consecutive records. After normalization, factors can rotate freely within a group precisely when the same channels measure them and their noise variances agree at each step. Our method groups coordinates using paired observations, then uses one-step prediction errors to choose axes within each group. In Crossing-R, we use an instance mask to erase the cyclist from an image and train the decoder to reconstruct the result with the cyclist's coordinates masked. This concentrates speed information in the cyclist's group. We test speed edits separately in numerical simulations with linear dynamics. With either speed shocks or a speed-only sensor, axis selection reduces the median unintended change in other factors at the instant of the edit by about 85\%. Across five Voronoi systems, changing which factors two images share at a fixed measurement budget raises median single-coordinate $R^2$ from 0.868 to 0.984, with little change in full-code $R^2$.

---


### 254. [PACE: Probabilistic Atom Coding and Entropy-Aware Selection for Zero-Shot Codebook-Based Video Compression](https://arxiv.org/abs/2612.37478)

**<font color=#1a73e8>作者：</font>** Mattia Mondino, Gabriele Spadaro, Marco Grangetto 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Zero-shot codebook-based video codecs turn a pretrained diffusion model into a codec. At every denoising step, the encoder selects a few noise vectors, called atoms, from a codebook shared with the decoder. Their indices and signs form the bitstream and steer the denoising toward the input video. Existing codecs, such as GVCC, write these indices and signs with fixed-length codes, so every selection costs the same number of bits. They also select the atoms only by their alignment with the residual between the input and its current estimate, without considering their rate. We propose an adaptive entropy code for the atoms, which in turn enables a rate-aware selection. From the denoising process, which it shares with the encoder, the decoder predicts which atoms and signs are likely to be chosen. A binary arithmetic coder then writes the likely choices with fewer bits. Since every atom now has its own rate, the encoder can take it into account in the selection. As in rate-distortion optimization, a Lagrangian criterion trades the alignment of each atom with the residual against its rate. The method requires no training, no extra network evaluation, and no change to the generative model. On UVG and MCL-JCV, it saves 18% and 17% in BD-rate (PSNR) and 22% and 19% (LPIPS) over GVCC with the lexicographic code, and 48-51% over plain GVCC.

---


### 255. [Non-parametric diffusion models for proteins](https://arxiv.org/abs/2612.37480)

**<font color=#1a73e8>作者：</font>** Wujie Wang, Junhao Xiong, Liam Bai 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Most modern generative protein design methods rely on neural networks. Can new proteins instead be generated directly from data? Diffusion models offer a natural setting for non-parametric generation: recurring local geometry in proteins can guide denoising across scales without copying training structures. We introduce OracleDiff, a family of protein diffusion models that constructs an approximate denoiser from known structures. At each step, OracleDiff retrieves and averages fragments across unrelated proteins to assemble new structures. Without training, OracleDiff generates designable, novel, and diverse backbones competitive with trained models, while sampling a chain takes seconds on a CPU. The same framework extends without retraining to motif scaffolding, unseen topologies from sketches, and all-atom sequence and side-chain design. Explicit retrieval also yields approximate likelihoods and energies for ranking structures and sequences. Generating directly from data also provides an interpretable probe of protein space, showing where retrieval memorizes training structures and where it generalizes.

---


### 256. [Architecture-Driven Medical Device Threat Modeling Using the Ten-Layer Rubric](https://arxiv.org/abs/2612.37489)

**<font color=#1a73e8>作者：</font>** Jeffrey S. Chavis, Daniel P. Syed, Shelby A. Thomas 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> The Ten-Layer Rubric (10LR) provides a systems engineering methodology for decomposing complex information systems spanning multiple enterprise boundaries. This paper extends the 10LR to architecture-driven threat modeling for connected medical device ecosystems. Building upon published research, the proposed approach addresses all four fundamental threat-modeling questions while complementing established threat-modeling methodologies. A structured workflow links architectural decomposition, threat identification, dependency analysis, mitigation allocation, and verification planning. Two hypothetical physiological monitoring use cases illustrate the approach across wearable devices, personal area networks, edge computing, exercise equipment control, and cloud services. A directed dependency model quantifies the fraction of six modeled operational activities potentially affected by loss of selected components. Under the stated single-session assumptions, the worked example distinguishes shared dependencies affecting five or six activities from localized dependencies affecting two. Weighted dependency analysis further demonstrates how components with equivalent operational exposure can differ in modeled mission importance. A threat-to-mission traceability matrix connects selected threats and failures to proposed security requirements, responsible parties, and verification criteria. An artificial intelligence and machine learning (AI/ML) extension illustrates how the methodology can accommodate emerging architectures. The proposed approach provides a structured foundation for connecting cybersecurity analysis to operational capabilities and mission objectives across enterprise boundaries. The results demonstrate internal feasibility and traceability within the illustrative model; they are not evidence of clinical performance, measured risk, or superiority over alternative methods.

---


### 257. [Scaling Graph Neural Bandits to Million-Molecule Virtual Screening](https://arxiv.org/abs/2612.37496)

**<font color=#1a73e8>作者：</font>** Zakaria Shams Siam, Yongchan Hong, Vsevolod Katritch 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Molecules are naturally represented as graphs, making graph neural networks well suited for virtual screening. However, scaling graph-bandit methods to millions of molecules remains computationally challenging. Graph neural network phased elimination (GNN-PE) is theoretically grounded but repeatedly retrains its model and rescans the entire candidate pool for uncertainty-based exploration and confidence-based elimination. We introduce ScaleGNN-PE, which makes phased-elimination graph bandits practical at scale through two complementary compressions. Parameter-space compression reuses model parameters across episodes through warm-start fine-tuning, with optional parameter-efficient adaptation to reduce uncertainty-feature storage. Graph-domain compression replaces exhaustive pool scans with representatives selected via matrix-free pivoted Cholesky factorization. Together, they preserve GNN-PE's phased exploration--elimination structure while reducing redundant computation. We evaluate ScaleGNN-PE on QM9, ZINC, and million-scale screening tasks for a SARS-CoV-2 target (3CLPro) and two cancer targets (RTCB and 6T2W). On million-molecule libraries, ScaleGNN-PE reduces peak screening GPU memory by approximately $2\times$ with full fine-tuning and $330\times$ with last-layer tuning relative to Gaussian process (GP) baselines. Including preprocessing, 300 screening rounds take 6.9--9.2\,min, achieving $1.4$--$1.8\times$ speedups over GNN-SS and $2.6$--$3.5\times$ over GP baselines. Within 300\,s of screening on 3CLPro, full fine-tuning recovers 72.1 distinct top-5\% molecules on average, compared with 48.9 for GNN-SS and 4.5 for the best GP baseline using frozen GNN embeddings. ScaleGNN-PE remains feasible at scales where GNN-PE and GNN-UCB exhaust GPU memory, enabling phased-elimination graph bandits for million-molecule virtual screening.

---


### 258. [Square-Root Bounds for Strong Regret and Violation in Linear CMDPs without Strict Feasibility](https://arxiv.org/abs/2612.37497)

**<font color=#1a73e8>作者：</font>** Zihan Zhou  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We study online learning in linear constrained Markov decision processes when the utility target can equal the largest attainable utility. We bound strong regret and strong constraint violation, which count reward and utility shortfalls separately in each episode. With one observed trajectory per episode, our algorithm achieves $\widetilde{O}(d^{5/2}H^2\sqrt{K})$ for both criteria with high probability, simultaneously over all episode counts $K$, where $d$ is the feature dimension and $H$ the horizon. We use a price search to control both shortfalls before summation. For value estimation we construct local bases from observed features and prove that each stage needs only $\widetilde{O}(d^2)$ basis changes under adaptive sampling. This yields a polynomial-time algorithm under the signed-measure transition model without an additional operator norm assumption.

---


### 259. [Sequential Data Assimilation using Rolling Diffusion Models with Editable History](https://arxiv.org/abs/2612.37501)

**<font color=#1a73e8>作者：</font>** Weibin Chen, Taos Transue, Bohan Chen 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Data assimilation (DA) combines dynamical models with observations to estimate the hidden states of complex systems. Classical methods such as the ensemble Kalman filter struggle under highly non-Gaussian dynamics, while existing diffusion-based approaches are either fixed-window smoothers or bias-prone online filters. We introduce Rolling Diffusion Data Assimilation (RDA), which uses rolling diffusion models for forecasting, and assimilating data sequentially by guiding the denoising process with observations. Additionally, we propose a new rolling diffusion architecture with editable history blocks that can revise past frames as new observations arrive. For an idealized version with exact conditional denoising, our analysis identifies the limiting window posterior and bounds its discrepancy from the full filtering distribution under strong mixing. Across a range of nonlinear dynamical systems, from low-dimensional chaotic dynamics to high-dimensional geophysical settings, RDA matches or outperforms both classical and ML-based filtering methods, especially under sparse and nonlinear observations. Code is available at this https URL.

---


### 260. [Sparse Quantum Linear Bandits with Polylogarithmic Regret](https://arxiv.org/abs/2612.37509)

**<font color=#1a73e8>作者：</font>** Jiarui Hu, Wenzhi Chen, Lijun Chen  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We study sparse linear bandits with an unknown $s$-sparse parameter $\theta\in\mathbb{R}^d$ under quantum reward access, where the learner queries actions through oracles that encode reward distributions. For rewards with variance at most $\sigma^2$, quantum mean estimation (QME) estimates a reward mean to accuracy $\varepsilon$ using $\widetilde{O}(\sigma/\varepsilon)$ oracle queries, compared with $\widetilde{O}(\sigma^2/\varepsilon^2)$ samples for classical estimation. We study how this reduction in query complexity translates into regret bounds for sparse linear bandits. Our algorithms use QME-based group tests to locate nonzero coordinates over successive phases while continually refining the current action to keep regret small. This yields expected regret that grows polylogarithmically in the horizon $T$. On $[-1,1]^d$, the regret is $\widetilde{O}((s^2\sigma+s\|\theta\|_1)\log(2d) \mathrm{polylog} T)$, with polylogarithmic dependence on dimension at fixed sparsity and signal norm. On the Euclidean unit ball, the regret is $\widetilde{O}((s\sqrt{d} \sigma+s\|\theta\|_2\log(2d)) \mathrm{polylog} T)$, sublinear in dimension under the same convention. Our staged-oracle lower bounds establish near-optimal dimension dependence in the regimes considered. Numerical simulations on both action sets show regret trends consistent with our theoretical analysis.

---


### 261. [From Narrative to Scene: Translating Life Review Interviews into 3D Virtual Reality Design Specifications for VR Reminiscence Therapy for People with Dementia](https://arxiv.org/abs/2612.37514)

**<font color=#1a73e8>作者：</font>** Nicholas Quentin Smith, Christopher Bull, Vasilis Vlachokyriakos  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Background: VR-based reminiscence therapy (VR-RT) shows promise across cognitive, psychological and identity-related outcomes for people with dementia (PwD), but repeatable methods for translating life-review narratives into 'instantiable' (ready to implement) VR scene specifications are under-explored. Objective: To assess the feasibility of using the Life Review Experiencing Form (LREF) to propose VR scene design artefacts derived from narrative material recorded during life review. Methods: Semi-structured life-review interviews with 8 PwDs were coded using manifest content analysis, sensitised by Van Manen's lifeworld existentials, and mapped to an S-Level Abstraction Hierarchy: S0 scene context, S1 background, S2 contextual geometry, S3 fundamental geometry, and S4 interactive objects; methodological illustrations recorded mapping rationales. Results: Codes were mapped to all S-Levels, yielding VR scene design artefacts at every instantiable level (S1-S4), with prominence of S4 and S2 but fewer S3 artefacts, suggesting limited spatial affordance elicitation from a life review transcript. Child contextual codes were often aggregated under S4 anchors, increasing S4 child-code counts and indicating interactive talk can serve as an effective "source of truth" for derivation. Participants reported therapeutic value from the process. Conclusions: LREF interviews, coded and mapped with the S-Level Abstraction Hierarchy, give an evidence-traceable route from life-review narratives to prospective VR scene design artefacts; findings support its feasibility, and participants reported the process itself to be therapeutic.

---


### 262. [Matched, but Where? Query-Conditioned Point Prediction for 3DGS-based Visual Localization](https://arxiv.org/abs/2612.37525)

**<font color=#1a73e8>作者：</font>** Zizhuo Li, Yifan Lu, Jiajun Le 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> 3D Gaussian Splatting (3DGS) has emerged as a powerful scene representation for visual localization, enabling direct matching between 2D image keypoints and 3D Gaussian primitives as well as efficient rendering for pose refinement. Existing direct matching methods typically assign the center of a matched Gaussian to the query keypoint. However, a Gaussian represents a volumetric region, and its center generally differs from the observed scene point. That is to say, a correct Gaussian match can therefore yield an inaccurate 3D coordinate, compromising PnP-based pose estimation. To address this limitation, we propose ReCoLoc, a region-to-coordinate framework that explicitly separates region retrieval from point prediction by equipping Gaussian landmarks with query-conditioned coordinate functions. Specifically, contribution-weighted identity encoding aggregates multiview descriptors using Gaussian rendering contributions, yielding reliable regional identities for retrieval. Query-conditioned coordinate decoding then predicts the corresponding 3D position within the retrieved Gaussian region from the query descriptor, thereby reducing the geometric error introduced by center-based assignment. Considering that retrieval and coordinate prediction both determine correspondence quality, correspondence-aware landmark selection jointly evaluates their reliability when constructing the localization map. Also, we introduce shared-subspace map compression, which jointly encodes identity descriptors and coordinate functions in a common low-dimensional basis, reducing direct-matching map storage substantially with little loss of localization accuracy. Experiments on Cambridge Landmarks, 7-Scenes, and 12-Scenes demonstrate that ReCoLoc outperforms current state-of-the-arts in terms of localization accuracy and recall. The code is available at this https URL.

---


### 263. [Value Anchored Reinforcement Learning in Many-Agent Systems](https://arxiv.org/abs/2612.37546)

**<font color=#1a73e8>作者：</font>** Bikramjit Banerjee, Madan K. C  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> Mean-field RL and its variants have served as a foundation for scalable learning in many-agent systems. We note this approach has built-in assumptions of homogeneity (in the agents' knowledge of the joint action space) and that agents are able to observe the mean-field distribution. We propose a radically different approach--Value Anchored Master Equation-based modeling of joint actions (VAME)--that relaxes these assumptions. Instead of observing/estimating other agents' actions or the mean-fields directly, VAME agents estimate and track a latent representation of joint actions via particle filtering. To correct this estimation, VAME leverages the correlation between actions and rewards; agents observe the aggregate moments (mean and variance) of the MAS' rewards instead of joint actions, which does not require an assumption of homogeneity. We define a VAME-relevant solution concept--the moment matched Nash equilibrium (MMNE)--and prove its existence. We further prove that when restricted to mean-field games or decentralized mean-field games, MMNE coincides with the existing corresponding target concepts, viz., the classical mean-field Nash equilibrium (MFNE) and decentralized mean-field equilibrium (DMFE) respectively, under appropriate calibration assumptions. Experimental studies show VAME converging to similar-valued policies in self-play as the best-performing MFRL baseline methods. When the best learned policies are tested against other MFRL agents, we find statistically significant win-rate advantage for VAME in some cases but not others.

---


### 264. [Wasserstein-Barycenter Parts for Robust Visual Retrieval](https://arxiv.org/abs/2612.37547)

**<font color=#1a73e8>作者：</font>** Dao Sy Duy Minh, Tran Chi Nguyen, Trung-Kiet Huynh 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Visual retrieval has to work under severe nuisance more and more often, where changes in sensor, viewpoint or modality alter the pixels but not the identity of the target. Such changes wash out texture and colour, while the layout of recurring local parts often survives. Part-based methods already find these parts, but they usually summarise each part with a single mean vector, the slot mean. We argue that this is insufficient: after this averaging step only the part mean is retained, which is not enough for accurate retrieval. To address this issue, we propose WBPrior, a lightweight plug-and-play part representation that brings a layout prior into retrieval. Each patch predicts a mean vector and a positive variance, which together define a diagonal Gaussian; the square root of the variance is a learned scale vector. Each part then becomes the 2-Wasserstein barycenter of the Gaussians assigned to it: the single Gaussian closest on average to all of them in optimal-transport distance. For diagonal Gaussians this barycenter has an exact closed form, so every part carries a mean vector and a learned scale vector with negligible additional aggregation cost. In a controlled study that changes only this step, the slot mean breaks down on corrupted images and performs worse than the global image descriptor used alone. The barycenter repairs this failure, and it helps most where appearance is most degraded. The same head makes each of seven published cross-view retrievers more robust. It is also competitive with specialised systems on drone geo-localisation, sketch retrieval and aerial-ground person re-identification. Robust retrieval depends not only on how parts are found, but also on how each part is represented.

---


### 265. [When Do System One Models Pay Off? Diagnosing and Adapting Typed Decision Models for Code-Mixed Classification](https://arxiv.org/abs/2612.37559)

**<font color=#1a73e8>作者：</font>** BHVSP Subrahmanyam, Neeraj Choudhary, C Krishna Mohan  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Typed decision models, often called System One models, return a probability for each of several described options, so they need no training labels. With a few labels, practitioners could instead fine-tune a small encoder. We ask when the typed model pays off, using 13 code-mixed classification datasets in 8 language pairs. English versions of the messages fix only 12-37% of zero-shot errors. On multiclass tasks, most errors that persist repeat the same wrong label, suggesting the models misapply labels more often than they misread text. We therefore propose Translate and Refit, which keeps the model frozen: it re-centres the option scores on unlabelled text or refits them on a few labelled examples, and adds an English translation alongside the original message for reading errors. Under a pre-specified protocol on 11 target datasets, Kev-9B with Translate and Refit beats tuned XLM-R and SetFit by 13.9 and 11.6 macro-F1 points with 8 labels per class. With 32, it is non-inferior to both encoders at a one-point margin and about six times more stable across label draws. Encoders trained on full training sets still win on several hate and offence datasets, so typed models pay off most when labels are scarce.

---


### 266. [Ultra-Low-Latency Streaming Inference for Fusion and XFEL Control Systems](https://arxiv.org/abs/2612.37577)

**<font color=#1a73e8>作者：</font>** Benjamin Mencer, Gregory Morse, Barna Fulop Villam 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Real-time control of high-rate scientific instruments requires fast and deterministic machine-learning inference that is tightly integrated with data acquisition and communication hardware. We present an ultra-low-latency inference engine that combines statically scheduled Language Processing Unit execution, an FPGA-based interface, and optimized host networking that is together evaluated against demonstrative scientific models from magnetic confinement fusion-energy and x-ray free-electron laser domains. End-to-end measurements show that data movement can dominate the inference-accelerator execution time while kernel-bypass networking and low-precision I/O reduce overall latency as well as timing variability with negligible loss of numerical accuracy. Across fusion diagnostics and x-ray pulse-characterization workloads, the measured end-to-end latency span approximately 10--220 us. The resulting heterogeneous architecture provides a practical foundation for batch-size-one streaming inference and AI-enabled real-time control feedback in high-rate scientific instruments.

---


### 267. [A Security Monitoring and Analysis Architecture for IoT](https://arxiv.org/abs/2612.37590)

**<font color=#1a73e8>作者：</font>** Bernardo B. Zomer, Avelino F. Zorzo  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> This work proposes a software architecture for cybersecurity monitoring and analysis of Internet of Things (IoT) systems. Alongside the architectural design, we developed a Python reference implementation to validate the proposed model. Moniots, as it was named, enables greater visibility and control over security in IoT networks by facilitating vulnerability detection. The architecture aggregates alert sources; in this implementation, we used NVD, ExploitDB, ZAP, and two custom-built sources to detect insecure services and weak credential use. The program's development was guided by the OWASP IoT Top 10 2018.

---


### 268. [Inference Privacy Norms for Multi-Agent Coordination](https://arxiv.org/abs/2612.37600)

**<font color=#1a73e8>作者：</font>** Puspanjali Ghoshal, Rajdeep Niyogi  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> Multi-agent coordination requires information sharing that may expose private attributes beyond the intended purpose. Existing approaches either regulate disclosure through privacy mechanisms or specify purpose-based access policies, but generally do not integrate purpose-dependent disclosure norms with quantitative, channel-level inference control during coordination. We propose an inference-privacy framework that unifies these aspects by treating the coordination purpose as an explicit constraint on the message-release channel. The framework distinguishes three release norms: permitted, conditionally permitted, and forbidden; and realizes them through norm-specific mechanisms: truthful release, minimum-distortion leakage-constrained release, and uniform release, respectively. We establish theoretical guarantees for history level privacy leakage accumulation, sequential norm compliance and minimum distortion based enforcement of the norms. Further, experiments on synthetic and real-world electricity-consumption datasets have been conducted to evaluate leakage, adversarial attack accuracy, and coordination utility. Comparisons with representative baselines demonstrate enhanced coordination utility with comparable privacy protection while preserving the distinctions in disclosure across the norms.

---


### 269. [Jet Geometry and Ratchet Flow: A Scale-Native Analysis of Neural Networks](https://arxiv.org/abs/2612.37603)

**<font color=#1a73e8>作者：</font>** Takuo Hamaguchi  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> What geometry do neural networks natively inhabit? Smooth-manifold calculus breaks down across activation kinks and unit symmetries, splitting learning into three apparent paradoxes: how discrete updates extract features across depth from blind randomness, why overparameterized networks generalize, and why the same architecture memorizes random labels effortlessly yet generalizes on structured tasks. Continuum limits---infinite width, infinitesimal steps, and uniform hypothesis suprema---fragment these questions by projecting away the finite-scale terms that drive learning. This monograph develops a finite-scale theory without continuum limits across two books. Book I (Jet Geometry and Ratchet Flow) works directly at finite width, depth, step size, and sample size: discrete Jet Geometry shows how activation kinks and redundant neurons act as localized wavelets resolving multiscale data geometry, while Ratchet Flow shows how finite-step updates across layers and mini-batches lock signal subspaces irreversibly and self-quench once margins open. Coupling both proves that networks trained from data-blind random initialization extract shared structure and fold disconnected pockets before noise is memorized---yielding direct unseen-test error bounds along the learned trajectory without capacity suprema, escaping the curse of dimensionality on structured data, and reverting to memorization when structure is absent. Book II (Scale-Native Analysis) distills the pure algebra behind these proofs over commutative rings, log-tropical cones, and linear ordered fields---discrete cochain laws for kink-crossing and batch ordering, polyhedral operating windows for width, depth, and step size, and rational triangular invariants for irreversible cone compression---proved in full and machine-checked in Lean 4 (336 modules, 4,731 declarations, zero sorry).

---


### 270. [MORSE: Moving-Object Segmentation and Metric Localization via Radar-Visual Bundle Adjustment](https://arxiv.org/abs/2612.37628)

**<font color=#1a73e8>作者：</font>** Astik Srivastava, Avinash Sharma, Madhava Krishna  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> In this work we propose MORSE, a real-time pipeline for simultaneous moving object segmentation (MOS), ego motion estimation and mapping that utilizes radar, stereo images and an optional IMU. Radar Doppler measures metric ego velocity independently of vision, so ego motion and object velocities can be estimated in sequence. Doppler also makes the stereo scale observable, so a stereo calibration error is corrected online. This also enables robust localization in visually degenerate environments such as adverse weather conditions, low light situations or conditions with glare. On four datasets covering highway, urban and mountain driving by day, by night and in rain, MORSE reduces the localization error 3.7x relative to stereo ORB-SLAM3 on the highway and 17x relative to stereo-inertial ORB-SLAM3 at night, and on the highway estimates a correct velocity for 84% of moving objects at 120-200 m, where vision-based baselines estimate none beyond 60 m.

---


### 271. [Unified Adversarial Discovery of Discrete and Continuous Symmetries](https://arxiv.org/abs/2612.37641)

**<font color=#1a73e8>作者：</font>** Nikhil Khatri, Jules Desai, Vincent Wang-Maścianica 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Knowing the symmetries of data enables the creation of machine learning models with stronger inductive biases, better sample efficiency, and improved generalisation. But often, little is known about them a priori (their group structure and whether they are continuous or discrete). Such symmetries must, therefore, be discovered from data directly. Existing discovery methods, adversarial or generative, require the symmetry regime to be specified in advance, or require some user-provided hypothesis group. We introduce a single adversarial framework that discovers the Lie algebra generators of both discrete and continuous symmetries without any priors on the regime. Our method parameterises generator coefficients with a learned soft quantiser, where step size and sharpness can adapt smoothly between the discrete and continuous cases. We show that a purely adversarial objective cannot distinguish the true symmetry group from any of its subgroups. We resolve this with a discriminator-gated push term that moves training away from the identity, switching off once a symmetry is accepted. Our method recovers cyclic and continuous rotation groups and the Lorentz group, on point clouds, particle physics data and rotated images, and produces invariant classifiers on rotated MNIST that outperform existing symmetry discovery methods.

---


### 272. [Towards Lightweight Federated Distillation via Post-Hoc Out-of-Distribution Detection](https://arxiv.org/abs/2612.37660)

**<font color=#1a73e8>作者：</font>** Ahmed Mujtaba, Gleb Radchenko, March Masana 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Federated distillation enables collaborative learning across heterogeneous client models by exchanging soft labels on a shared proxy dataset. Advanced methods employ density-ratio estimators to learn each client's data distribution and filter out-of-distribution (OOD) proxy samples, adding a distribution-learning stage whose cost grows from linear to cubic with the number of samples, overloading resource-constrained edge platforms. We propose Fed-OOD, which applies post-hoc OOD detection to proxy data, removing the distribution-learning stage and reducing the filtering overhead by reusing each client's own outputs. Across model initialization regimes and extreme data and model heterogeneity, Fed-OOD achieves the highest performance in 14 of 20 settings compared to baseline methods, while on-device profiling on an NVIDIA Jetson AGX Orin shows Fed-OOD filtering consumes substantially fewer computational resources than density-ratio estimators. Overall, our results demonstrate that Fed-OOD is a lightweight framework suitable for edge platforms and maintains competitive distillation performance across heterogeneous edge environments.

---


### 273. [Arguing about Responsibility: Defeasible Responsibility Attribution in Probabilistic Multiagent Systems with Imperfect Information](https://arxiv.org/abs/2612.37674)

**<font color=#1a73e8>作者：</font>** Chunyan Mu, Muhammad Najib, Nir Oren  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Responsibility attribution in probabilistic multi-agent systems is not purely causal: two agents may contribute equally to an undesirable outcome, yet deserve different responsibility verdicts because they had different information. We study responsibility in concurrent stochastic games with imperfect information, augmented with records of agents' perceptions. We separate causal contribution, measured by a Shapley-style counterfactual measure applied to policies and to individual acts on a realised run, from blameworthiness, determined defeasibly by an external adjudicator. The adjudicator observes the run and the recovered records, but not the agents' sensors, and assesses causation, fault (whether a foreseeably safer act was available), and foreseeability at each decision point. Conflicting records induce alternative scenarios, and the verdict is responsible, contested, or not responsible. Under stated conditions on the records, the verdict is sound, optimal behaviour never incurs responsibility, and agents have an incentive to retain records. Computationally, fault assessment reduces to partially observable Markov decision processes (POMDPs), and contribution assessment to decentralised POMDPs. With unrestricted sensing claims, determining the verdict is coNP- or NP-complete already for one-step runs.

---


### 274. [Source-Relative Conditioning for Learning Solution Operators in Heterogeneous Media](https://arxiv.org/abs/2612.37678)

**<font color=#1a73e8>作者：</font>** Junheng Gao, Qi Xie, Jiangjun Peng  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A surrogate for a localized source must predict how the entire solution field changes when the source moves. We study how to communicate the source position to a convolutional network that also receives a heterogeneous coefficient field. At each of five resolutions, we map the signed displacement from the source to each feature location into channelwise multipliers. We compare this construction with broadcasting a learned source vector at the same five sites in a quarter-turn equivariant architecture. We train separate models for first-arrival traveltimes and steady heat conduction. When both the OpenFWI velocity family and source region change, relative conditioning reduces mean absolute traveltime error by 35.2% and 22.8% in the two transfer directions, averaged over three training seeds. For heat conduction, a single training seed gives mean relative $L^2$ errors of 6.560% versus 7.407% on familiar correlation lengths and 5.258% versus 5.785% on longer ones. Restricting heat sources to the central region during training leaves large peripheral errors. Moreover, conditioning at five resolutions increases mean heat imbalance relative to conditioning only at the coarsest resolution. These results distinguish the benefits of spatial source information from the effects of source coverage and discrete conservation.

---


### 275. [Learning Conditional and Joint Transmitter Placement from City Maps](https://arxiv.org/abs/2612.37681)

**<font color=#1a73e8>作者：</font>** Çağkan Yapar  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Transmitter placement is usually solved by search, from classical optimization to reinforcement learning, which evaluates a propagation model for many candidate deployments of every new map. We instead train networks to place interacting transmitters directly from the city map, so that a new map needs no search beyond ranking a shortlist of candidates. We study adding a transmitter next to an existing one whose radio map is known (conditional placement) and placing two transmitters jointly. For 60,000 urban maps, exhaustive search with a learned propagation model provides optimal reference deployments under coverage, signal-to-interference-plus-noise ratio (SINR) and capacity objectives. In conditional placement, predicting each site's objective value reaches 98.6% of the optimum. Joint placement has too many pairs for such a prediction, but each site has a value: the best objective of any pair containing it. Predicting these values and pairing the highest-ranked sites with partners proposed by the conditional models reaches 97.6% of the optimum with one propagation model evaluation and 99.1% with 86 on average; timed grid searches that do better on average take at least eight times as long. Interacting transmitters can thus be placed near-optimally from the city map with few propagation model evaluations.

---


### 276. [VoxWM: A Self-Evolving Voxel World Model](https://arxiv.org/abs/2612.37697)

**<font color=#1a73e8>作者：</font>** Xingjian Tian, Zhehan Tan, Hongyi Chen 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Interactive world models struggle to combine unbounded spatial persistence, faithful editing, autonomous dynamics, and drift-free observation because existing video and coupled 3D-state pipelines entangle memory, physics, and appearance inside bounded rollouts. We introduce VoxWM (Self-Evolving Voxel World Model), a decoupled paradigm centered on an unbounded, explicit Global Voxel Map as the sole cross-module and cross-frame state interface. Deterministic external storage handles spatial addressing and user interaction exactly, while independent neural operators--communicating strictly via discrete voxel reads and writes--perform neighbor-conditioned spatial expansion (VoxGen), autonomous off-screen physical evolution with static-preservation gating (VoxEvolve), and stateless single-frame rendering (Vox2Pix). On closed-loop end-to-end benchmarks, VoxWM cuts long-horizon revisit LPIPS by 76%-81%, retains 100% of live structural edits after extended excursions, and improves off-screen dynamic evolution IoU by 3.4x-4.4x, with component benchmarks confirming strong evolution stability, coherent 3D completion, and drift-free rendering. These results highlight explicit external 3D state paired with modular neural operators as an effective, promising design for persistent, self-evolving world models.

---


### 277. [Shape from Radar: Panoramic Point Splatting for 3D Geometry and Novel Views from Rotating mmWave Radar Apertures](https://arxiv.org/abs/2612.37699)

**<font color=#1a73e8>作者：</font>** Adnan Armouti, Rajalakshmi Nandakumar  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Millimeter-wave radar sees through adverse weather that breaks cameras and LiDAR, but forward-facing deployments view a scene from few angles, record sparse specular returns and cannot resolve geometry. Rotating radar apertures instead record hundreds of 360-degree views. Existing differentiable radar renderers synthesize novel views and geometry but render only real-valued power and ignore the rotating aperture's phase coherence and image formation. Signal processing methods recover geometry but cannot synthesize novel views. We present Panoramic Point Splatting (PPS), a differentiable renderer co-designed for the rotating aperture. We render the complex returns of oriented points through the radar's own image formation and fit their positions, normals and materials to every rotation. As the render follows the radar's acquisition, fitting moves points toward the scatterers that produce the returns, and the radar reconstruction and geometry improve together. To fit hundreds of rotations, PPS splats each point only into the azimuth beams and range bins where focusing makes it compact. On 428 held-out views, PPS reaches a range-azimuth correlation of 0.579, against at most 0.458 for differentiable renderers. On 42 sequences from two radars, its Chamfer distance is 29.0/24.7 cm, against 131.2/132.9 cm for prior renderers and 40.5/37.6 cm for back-projection. Project page: this https URL

---


### 278. [Out of View, Still in Motion: Dynamic Entity Re-entry in Video World Models](https://arxiv.org/abs/2612.37707)

**<font color=#1a73e8>作者：</font>** Yansong Zhu, Shaohao Rui, Xiaofeng Mao 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recent advances in video world models enable realistic and controllable simulation, yet long-horizon dynamic memory remains challenging when evolving entities leave the field of view and later return. Existing memory metrics can assign similar scores to distinct recovery failures. We introduce a phase-aware evaluation protocol that separately measures entity reappearance, identity consistency, and post-re-entry temporal stability. Using this protocol, we find that recovery failures persist even when the complete observation history remains accessible. Controlled experiments show that entity-region-weighted training strengthens identity recovery, while stochastic sampling correction improves temporal matching. Applying these interventions selectively requires entity localization during denoising, when intermediate predictions remain noisy latent representations. Obtaining regions through RGB-based segmentation would require intermediate decoding and additional segmentation calls. These findings motivate ReentryMem, a self-localized framework that identifies entity regions directly from noisy video latents through model-internal text cross-attention. The shared localization mechanism guides entity-weighted flow matching during training and localized overshooting with re-noising during inference, without additional memory modules or architectural modifications. Experiments on two video backbones demonstrate the effectiveness of this approach. On the main evaluation, ReentryMem improves subject consistency from 0.8204 to 0.8378 and temporal consistency match from 0.9154 to 0.9318 over the baseline. Under block-causal attention, temporal consistency match increases from 0.8506 to 0.9116. Qualitative results further illustrate applicability to multiple entities, scene interactions, and changing backgrounds.

---


### 279. [FuseSpec: Draft and Verify in Parallel with a Unified Model for Efficient Self-Speculative Decoding](https://arxiv.org/abs/2612.37709)

**<font color=#1a73e8>作者：</font>** Marianne Arriola, Yonggan Fu, Nicolai Oswald 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Standard speculative decoding methods typically rely on lightweight auxiliary drafters whose limited capacity can constrain proposal quality. We introduce FuseSpec, a speculative decoding framework that uses the target model itself to verify the current proposal and draft next-round proposals in a single forward pass. Our framework equips the frozen target model with a LoRA adapter that enables parallel token drafting. Our key insight is that features already produced during drafting, such as draft confidence, can predict likely acceptance lengths, enabling provisional next-round drafting to proceed in parallel with exact verification. A lightweight micro-verifier estimates token-level acceptance probabilities from these features, guiding prefix selection for *selective next-round drafting* within the same forward pass as exact verification. Exact target verification determines which tokens are committed, preserving the target distribution. Across 8B to 27B target models on SPEED-Bench, FuseSpec delivers 30-51% faster decoding on average than DSpark, with 46-79% faster decoding at 16K context, while using 34-64% fewer additional parameters.

---


### 280. [Camsistency: Consistent Multi-Trajectory Video Re-Rendering via Training-Free Attention Routing](https://arxiv.org/abs/2612.37715)

**<font color=#1a73e8>作者：</font>** Gal Fiebelman, Ishay Be'ery, Ianir Ideses 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Camera-controlled video diffusion models re-render a monocular video of a dynamic scene along a novel camera trajectory. Along multiple trajectories, however, they generate each view independently, and the views are inconsistent in the unobserved regions, those not visible in the input video. Existing approaches either train on scarce multi-view video data or warp the views with error-prone depth. We present Camsistency, a training-free framework that adds no geometry estimation to the backbone, and instead uses the geometric correspondences implicit in its attention. Our key insight is that the attention of a frozen camera-controlled model already separates unobserved from observed content, and locates the corresponding content in a previously generated view. Building on this, a grounding gate detects the unobserved tokens of each new view, and cross-view attention routing aligns only their content with a previously generated view, keeping the observed regions faithful to the input video. Across three backbones from two model families, Camsistency increases the ratio of matched pixels between views in unobserved regions by up to 2.8x, outperforms methods that enforce consistency through explicit geometry, and improves the held-out PSNR of 4D reconstruction in these regions by up to 4.2 dB.

---


### 281. [CompSteer: Controllable Video Compositing via Spatiotemporal Interaction Maps](https://arxiv.org/abs/2612.37723)

**<font color=#1a73e8>作者：</font>** Peiqing Yang, Yijun Li, Qing Liu 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video compositing aims to seamlessly integrate foreground (FG) and background (BG) footage captured under different conditions. Achieving realistic composites requires modeling bidirectional FG-BG photometric interactions: the BG lighting determines how different parts of the FG appear, while the FG induces effects such as shadows and reflections on the BG. Existing methods often focus on one direction or implicitly rely on generative priors, without explicitly modeling or controlling these interactions. We propose CompSteer, a unified framework for temporally coherent video compositing that learns and controls these interactions through a shared representation, the spatiotemporal interaction map (SIM). This continuous-valued map characterizes where and how much a rough composite should change, spanning both the FG and its effect regions. SIM serves two complementary roles: (i) it provides auxiliary supervision to guide interaction learning while preserving unrelated content, and (ii) enables fine-grained editing by allowing users to locally adjust interaction strengths after generation. We construct bidirectional training pairs from real videos and establish a real-world benchmark covering both directions, coupled with an evidence-based, ground-truth-free evaluation protocol. Extensive experiments show that CompSteer outperforms general-purpose video editing models and specialized compositing methods, while enabling fine-grained control over compositing results.

---


### 282. [Demographic Bias in Text-to-Image Generation: A Cross-Model Assessment of Occupational Stereotypes and Mitigation Strategies](https://arxiv.org/abs/2612.37735)

**<font color=#1a73e8>作者：</font>** Adnan Faisal, Shiti Chowdhury, Ajwad Abrar  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Text-to-image (T2I) generative models are increasingly used in education, advertising, and digital communication, raising concerns about demographic representation. These models can reproduce occupational stereotypes and reinforce traditional social roles through imbalanced representations of gender, age, and race. Although previous studies have examined demographic bias and mitigation, integrated evaluations across model architectures, demographic classifiers, and prompting contexts remain limited. This study presents a unified framework for demographic bias assessment and mitigation using 84,000 images generated from 420 occupational prompts across four T2I models. Gender, age, and racial representation are assessed using DeepFace, FairFace, and zero-shot CLIP, supported by human validation. Prompt-based and embedding-based approaches are evaluated for gender debiasing. Baseline results reveal substantial male overrepresentation, with female representation ranging from 6.9% to 15.7% across all prompting conditions. Under neutral occupational prompts, prompt-based mitigation increases female representation from 5.3-17.5% to 41.5-50.8%, reducing Mean Absolute Deviation (MAD) from gender parity by 81-98% across the four models. Religion-conditioned prompts show lower female representation than neutral prompts, highlighting the influence of contextual framing. These findings demonstrate that improved overall gender balance does not necessarily eliminate occupation-specific disparities, emphasizing the importance of culturally sensitive demographic auditing and responsible T2I evaluation.

---


### 283. [Close encounters: decentralized multi-agent policy learning for contact-rich embodied interaction](https://arxiv.org/abs/2612.37736)

**<font color=#1a73e8>作者：</font>** Robin Courant, Vicky Kalogeiton, Iasonas Kokkinos  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Contact-rich interaction is central to physical assistance and close cooperation, yet poses a challenging coordination problem: agents must make intentional contact, avoid interpenetration, and continually adapt to one another while using only partial, egocentric observations. We formulate this problem as a decentralized multi-agent control task involving two virtual human agents. Each agent has access to partial egocentric observations and fine-grained contact goals specified by body-surface marker pairs. Collaboration emerges through online multi-agent reinforcement learning (MARL) of a single policy that serves both agents across all tasks. We learn this coordination without captured two-person interaction data by introducing a shared latent action space for planning and control. Both agents operate in this space, which is learned from single-human motion data. The same representation enables us to generate synthetic interaction demonstrations through centralized trajectory optimization in the joint latent action space of the two agents, and use these demonstrations to bootstrap online RL. Across nine tasks with variation in body shape and initial pose, this combination increases success over online RL from 40% to 82% on two-contact tasks and from 20% to 69% on four-contact tasks.

---


### 284. [VOVR: Effective Vision-Only Video Restoration](https://arxiv.org/abs/2612.37737)

**<font color=#1a73e8>作者：</font>** Yujing Sun, Rongyuan Wu, Lingchen Sun 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Most existing generative video super-resolution (VSR) or video restoration (VR) methods are adapted from text-to-image (T2I) or text-to-video (T2V) diffusion models pretrained on large-scale text-visual data. However, these models often suffer from issues of temporal consistency (e.g., T2I-based methods) or detail synthesis (e.g., T2V-based methods). In addition, the synthesis-oriented nature of the T2I or T2V backbones, even finetuned on low-quality (LQ) and high-quality (HQ) paired data, can make it difficult to keep generated details faithfully constrained by the observed input. We investigate whether training a generative VR model purely on visual data offers an effective alternative to adapting these T2I/T2V backbones, and propose VOVR, a native Vision-Only Video Restoration model. We first train a bidirectional video autoencoder (AE) to capture temporal context, reducing latent ambiguity and improving fine-detail reconstruction. Then, we extract visual features and motion cues from LQ videos using pretrained vision encoders (e.g., DINOv2) and optical flow networks, and use them as visually grounded conditions to guide the diffusion transformer (DiT), anchoring the generation to the LQ input for detail-rich and temporally coherent restoration. Extensive experiments demonstrate that VOVR achieves strong video quality compared with state-of-the-art generative VSR/VR methods, restoring rich spatial details with temporal coherence, all with one-step inference. Code can be found at this https URL.

---


### 285. [CoWTracker2: Motion-Aware Sparse Point Tracking by Warping](https://arxiv.org/abs/2612.37752)

**<font color=#1a73e8>作者：</font>** Zihang Lai, Tom Monnier, Andrea Vedaldi  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Feature warping has emerged as an excellent alternative to correlation volumes for dense point tracking. Yet many applications need tracks for only a few points, which sparse trackers provide more efficiently, flexibly and precisely. We thus introduce CoWTracker2, which ports warping to sparse tracking. The key is to restore the local context that sparse tracking loses by co-tracking support points around the queries. We use the fact that warping preserves raw image features to predict whether each point moves in the world with a single additional linear layer. Fine-tuned only on synthetic data, CoWTracker2 outperforms the state of the art on TAP-Vid and RoboTAP, including dense trackers that process the whole image, improving over the strongest prior tracker by 2.0 AJ on average and 4.5 AJ on DAVIS. The gains carry over to downstream tasks: lifted to 3D with a reconstruction network, its tracks achieve state-of-the-art results on TAPVid-3D, and, used for bundle adjustment, its tracks and motion states raise the average AUC@3 on five dynamic benchmarks from 77.2 for MegaSaM to 86.8.

---


### 286. [EgoUniVerse: Unified Egocentric World Modeling via Video-Like Embodied Representations](https://arxiv.org/abs/2612.37754)

**<font color=#1a73e8>作者：</font>** Kyungwon Cho, Byungjun Kim, Shengze Wang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> In an egocentric video, the wearer's motion shapes both the camera trajectory and the visual observations, inherently coupling video, camera, and full-body motion. We present EgoUniVerse, a unified egocentric world model that jointly models video, metric head-camera trajectory, and gravity-aligned full-body motion. A single model handles three tasks: it generates all three signals from only a first frame and a text prompt, recovers camera and body motion from a video alone, and synthesizes video that follows a given camera and body motion. Our key idea is to represent camera and body pose as video-like 2D maps. We introduce a canonical body map that stores the full body, including the parts outside the view, and process the maps with an embodied tower coupled to a pretrained video transformer to leverage its strong priors. We further apply flow matching on the manifold of camera and body poses, tightly coupling the three signals through these maps. On NymeriaPlus and Ego-Exo4D, EgoUniVerse outperforms specialized estimators and video generators in reconstruction and simulation and generates consistent video, camera, and body motion.

---


### 287. [ConvNets Beat Transformers in Parameter-Matched Looped Vision Models](https://arxiv.org/abs/2612.37755)

**<font color=#1a73e8>作者：</font>** Chaohao Yang, Jin Hong Moon, Anand Bhattad  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Do looped vision models need self-attention? No. One of the longstanding limitations of convolution is its local receptive field. While global self-attention allows distant parts of an image to interact in a single layer, a conventional ConvNet typically requires many layers to do the same. Looping offers a simple solution. By repeatedly applying the same local filters, the receptive field grows with every pass, with no additional layers or parameters. We introduce Looped ConvNeXt, a ConvNeXt V2 backbone in which we choose, stage by stage, how many distinct blocks to learn and how often to apply them. At comparable parameter counts, Looped ConvNeXt outperforms the strongest ViT we evaluate on ImageNet-1K at every pass count from one to six. At roughly 10 GFLOPs per image, our 12M-parameter model achieves 81.53% top-1 accuracy, compared with 79.50% for the looped ViT. Under DINO self-supervision, our 3.39M-parameter backbone achieves higher $k$-NN accuracy (67.72% vs. 66.66%) with 38% fewer inference FLOPs. For class-conditional ImageNet generation at $256 \times 256$, our 104M-parameter ConvNeXt outperforms a parameter-matched looped SiT both without classifier-free guidance (18.93 vs. 24.97) and with guidance (3.80 vs. 4.67).

---


> [!TIP]
> 当前位于：**251-287**（第 6/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | **251-287**

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
