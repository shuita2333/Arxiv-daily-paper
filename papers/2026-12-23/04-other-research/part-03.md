# 📦 其他研究 | 2026年12月23日

> 本类共 **655** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**101-150**（第 3/14 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | **101-150** | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-600](./part-12.md) | [601-650](./part-13.md) | [651-655](./part-14.md)

---

### 101. [Perceptual Distributed Image Compression via Controlled Stochastic Reconstruction](https://arxiv.org/abs/2612.32005)

**<font color=#1a73e8>作者：</font>** Guojun Xu, Jianwen Xiang, Yaning Xie 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Distributed image compression (DIC) reduces transmission cost by exploiting correlated side information (SI) available only at the decoder. Existing perceptual DIC methods exploit SI to improve visual quality, at the cost of increased pixel distortion. However, these methods offer limited insight into how SI affects the perception-distortion (P-D) trade-off. We analyze this P-D behavior under a local Gaussian approximation, using reconstruction scale and source--reconstruction correlation in the DIC setting. Controlled stochastic refinement can restore local variance suppressed by compression, while better utilization of SI can increase source--reconstruction correlation and reduce the associated pixel-level distortion. Guided by the analysis, we propose SPDIC, a perceptual DIC framework based on controlled stochastic reconstruction that performs stochastic latent refinement under decoder-side SI guidance. Textual SI conditions a pretrained denoising network during stochastic refinement, while multiscale visual SI is introduced to enhance source--reconstruction correlation. Experiments on KITTI Stereo and Cityscapes show perceptual gains across multiple bitrates. Ablation studies further support the roles of stochastic refinement and decoder-side SI. The project page is available at this https URL.

---


### 102. [Beyond Agreement: Measuring Where AI Advice Moves Risky Decisions](https://arxiv.org/abs/2612.32006)

**<font color=#1a73e8>作者：</font>** Shikha Shrestha, Yiran Liu, Yevgeniy Vorobeychik  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> AI reliance is commonly measured by agreement. In preference-sensitive decisions, however, agreement may reflect existing preferences and thus obscure whether advice shifts choices. We address this using influence profiles that distinguish the magnitude of advice effects from their direction, and use them to study the impact of the nature of a recommendation on human decisions in a risky choice setting. Specifically, in a randomized experiment, 565 participants each made 12 incentivized choices between safer and riskier lotteries, without advice or with recommendations attributed to Standard AI, Rule-disclosed AI, a Human financial advisor, or a Random peer. We find that recommending the safer rather than riskier option increased safer choices by 17--21 percentage points under the AI and Human advisor framings, as compared to 4 under the peer framing. Additionally, while Rule-disclosed AI and the Human advisor had similar estimated effects, participants chose the safer option more often under Rule-disclosed AI.

---


### 103. [Student Anchoring for Few-Step Distillation of Unified Masked Diffusion Models](https://arxiv.org/abs/2612.32009)

**<font color=#1a73e8>作者：</font>** Chaoyang Wang, Boci Peng, Yun Zhu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Unified masked diffusion models support diverse multimodal tasks through a shared network, but their iterative sampling makes efficient inference challenging. Few-step distillation based on student-induced statistics commonly trains a separate full-parameter estimator, adding substantial optimization overhead. We propose Student Anchoring, which couples few-step generation with lightweight estimation of the student's own statistics. The auxiliary estimator uses the evolving student as its reference and learns a lightweight adaptation to track these statistics. This design avoids independently optimizing a second full-parameter network, reducing the trainable parameters, optimizer state, and memory required for statistics estimation. Experiments demonstrate the effectiveness of our Student Anchoring for few-step unified distillation while reducing training costs. We also observe asymmetric cross-task transfer between image generation and visual understanding during distillation. These results support student-based statistical estimation for efficient unified distillation and highlight the importance of evaluating capability transfer across shared tasks.

---


### 104. [MambaSEE: Event-Guided Broad-Range Brightness Restoration](https://arxiv.org/abs/2612.32010)

**<font color=#1a73e8>作者：</font>** Mingchao Xu, Yunfan Lu  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Broad-range brightness restoration maps RGB frames captured under low, normal, or high illumination to a target exposure. Events provide complementary measurements when the frames are noisy or saturated. Balancing global spatial context, temporal information, and reconstruction detail within a compact model remains challenging. To this end, we present MambaSEE, a compact spatiotemporal architecture that assigns these functions to different operators. First, fixed-width additive fusion and attentive state-space modules model each frame-event pair with global context. Next, a weight-and-activation 8-bit quantization-aware ConvGRU aggregates three first-in, first-out pairs through backward-then-forward propagation, without observations later than the prediction time. Finally, a prompt-conditioned depthwise decoder reconstructs fine image details. On the SDE and SEE-600K benchmarks, MambaSEE achieves the highest reported average PSNR with the lowest FP32-equivalent weight storage among the compared methods. On SEE-600K, its PSNR values are 2.01, 1.39, and 5.32 dB higher than the published SEENet results for low-, high-, and normal-light inputs, respectively. MambaSEE uses mixed-precision weight storage equivalent to 0.48M FP32 parameters, about one quarter of SEENet's. Code is available at this https URL

---


### 105. [Manifold Signatures: Detecting AI-Generated Images from Diffusion Inversion Geometry](https://arxiv.org/abs/2612.32017)

**<font color=#1a73e8>作者：</font>** Zelin Zhang, Qi Li, Xiaodong Wu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We propose Manifold Signatures, an AI-generated image detector that uses a frozen diffusion model as a diagnostic probe. Existing diffusion-based detectors typically reduce the probe response to endpoint reconstruction error, static residual maps, or coarse trajectory summaries. Manifold Signatures retains the full deterministic DDIM inversion path and extracts two complementary signatures. Trajectory posture decomposes each latent update into components aligned with and orthogonal to the probe's predicted denoising direction, capturing how the probe moves across inversion steps. Spatial drift preserves round-trip and stage-wise latent residuals across the spatial grid, revealing where localized inconsistencies remain after inversion and reconstruction. We combine the two streams by adding their log-odds without learned fusion weights or source-specific tuning. Our training and validation pool contains 25K real ImageNet images and 25K synthetic images from SD 1.4, SD 3.5, and Flux.1. Across eight held-out open-weight and commercial generators and the cross-dataset Chameleon benchmark, Manifold Signatures achieves a mean AUC of 92.0% and a mean TPR of 58.3% at 1% FPR, compared with 79.6% and 37.7%, respectively, for the strongest baseline, DTAD. Replacing the probe-defined reference axis with random directions degrades posture detection. Early inversion steps provide informative posture cues for several mismatched sources, while the tested probe-cognate sources benefit from late-step measurements. Adding intermediate snapshots improves aggregate AUC over round-trip-only features under the diagnostic protocol.

---


### 106. [A Fold Within a Fold: Protecting Sensitive Biomolecular Designs via Protein Steganography](https://arxiv.org/abs/2612.32021)

**<font color=#1a73e8>作者：</font>** Lixin Chen, Jiale Zhou, Xun Lin 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> AI-driven protein design increasingly relies on multi-stage workflows in which backbones and sequences pass among generative models, inverse-folding tools, structure predictors, shared infrastructure, and collaborators. These intermediate artifacts encode fold-level design intent and can seed candidate libraries, making them valuable biomolecular assets. Yet exchanging them in explicit backbone or sequence form exposes the underlying asset's identity and design intent. We introduce protein steganography, a protein-native representation layer that packages a structural or sequence payload inside a cover-like backbone. It carries a sensitive, reusable protein design asset through subtle geometric modulation while preserving the carrier's global appearance and the recovered payload's biological utility. We propose ProHider, which parameterizes this channel through an asymmetric retrieve--write--read mechanism. Geo-Fusion retrieves secret token semantics and structural pair relations; AP-Injector uses cover-derived atom features and typed geometric biases to write the fused payload as atom-specific coordinate codes; and modality-specific revealers recover a backbone or sequence from stego geometry. On CAMEO and CASP benchmarks, ProHider reduces average cover--stego RMSD and secret--recovery RMSD by 59.4% and 47.4%, respectively, relative to the strongest baseline. ProteinMPNN--AlphaFold3 refolding and downstream evaluations further show that recovered structures retain fold-level design intent and biological semantics. These results position protein steganography as a new representation primitive for low-visibility exchange in AI-driven protein design workflows.

---


### 107. [STAGE: Scaling Task-Specific LoRA Generation from Few-Shot Examples](https://arxiv.org/abs/2612.32024)

**<font color=#1a73e8>作者：</font>** Md Sajid Ahmed, Chenjia Li, Jiaqi Wang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Parameter-efficient fine-tuning reduces the cost of adapting pretrained models, but still requires a separate optimization process for every new task. We study whether previously optimized task adapters can serve as supervision for generating a new adapter from few-shot examples, and how generation changes as this supervision grows. We introduce STAGE, a conditional Flow Matching framework that generates LoRA adapters directly from support examples without gradient-based adapter fitting at deployment. For each training task, we pair a small labeled support set with an independently optimized adapter. We represent the adapter through SVD-based factors of its effective weight update to reduce ambiguity in the original LoRA factors. For image classification, we construct up to 100,000 fitted adapters per dataset-backbone pair, and compare bank sizes of 1K, 10K, and 100K. At a fixed generation budget, support-selected accuracy increases from the 1K to the 100K bank in all six dataset-backbone settings. With only a few support images, generated adapters improve official-split accuracy over the frozen classifier by up to approximately 13.4 and 9.9 percentage points on CIFAR-100 and Tiny-ImageNet, respectively. We also evaluate a text generator on 14 language-generation datasets, with accuracy gains of 31.7 and 21.9 percentage points on e-SNLI and WikiSQL, respectively. These results show that scaling task--adapter supervision can improve few-shot adaptation without gradient-based adapter fitting at deployment.

---


### 108. [ORBIT: On-Manifold Bayesian Rollout Inference and Planning for World Models](https://arxiv.org/abs/2612.32033)

**<font color=#1a73e8>作者：</font>** Swapnil Parekh  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Physical world models that adapt instantaneously when hidden physical parameters shift at deployment are essential for reliable simulation, model-based control, and future imagined reinforcement learning. Yet under unfamiliar friction, mass, joint damping, or restitution, standard test-time calibration breaks down: averaging physics embeddings and running test-time gradients both degrade accuracy and fail under mismatched clips. Across four 2D/3D domains and three world-model architectures, mechanistic diagnostics and manifold-projection tests uncover the practical consequences of two established squared-error bias-variance principles in frozen world models. First (Law 1), physics encoders concentrate representations along a curved, low-dimensional structure where curvature and mismatch distort latent averaging in some regimes, whereas behavior-space aggregation stays on valid clips and captures variance reduction ($-\mathrm{Var}_w$) and reliability weighting. Second (Law 2), averaging trajectories before scoring quadratic goal costs drops the variance penalty $\mathrm{Var}_w$, letting planners exploit disagreement instead of hedging against it. Guided by both principles, we introduce ORBIT (On-Manifold Bayesian Rollout Inference and Planning), a training-free, zero-backpropagation framework using scale-bounded, median-floored cross-clip consistency with generalized Gibbs weighting and two iterative reliability reweighting steps. Operating purely in trajectory space, ORBIT applies natively to token-conditioned, prefix-conditioned, and JEPA world models, outperforming representation averaging, aggregate tuned TTO, and compute-matched baselines across clean, contaminated, and OOD regimes while achieving competitive closed-loop control with a privileged oracle without simulator parameters.

---


### 109. [Rigorous State Evolution for General-Core Asymmetric Multilinear AMP](https://arxiv.org/abs/2612.32051)

**<font color=#1a73e8>作者：</font>** Bingyang Cheng, Zhongtao Chen, Wei Zuo 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> State evolution (SE) provides an asymptotically exact finite-dimensional characterization of approximate message passing (AMP) dynamics in many high-dimensional inference problems. For asymmetric multilinear AMP, however, reusing the same Gaussian tensor across mode contractions and iterations creates dependencies that complicate both the Onsager correction and rigorous SE analysis. Existing tensor-AMP results do not directly cover general-core rectangular models with empirical covariance inputs and Onsager reaction matrices. We derive matrix-valued maps from the core to describe the signal contribution and Gaussian covariance. Their derivatives factorize the Onsager reaction exactly at finite system size. We study fully observed Gaussian models of order at least three with a fixed known core and fixed channel dimensions that may differ across modes. For any fixed number of iterations, we prove SE for the joint empirical law of the planted rows and the histories of factor iterates and effective fields within each mode. The theorem allows initialization correlated with the planted factors but independent of the Gaussian disorder. The closed SE recursion tracks signal and iterate overlaps separately and does not require Bayes matching. The proof combines a symmetric multi-species embedding and scalar-query serialization with Gaussian conditioning supported by quantitative bounds on the stacked-response covariance in an auxiliary regularized model. The joint law yields limits for representation statistics and simultaneous convergence of order-two pseudo-Lipschitz losses over fixed finite families of admissible recursions and independently fitted, frozen terminal readouts. Numerical experiments assess SE predictions for non-diagonal cores and covariance-dependent updates with unequal channel dimensions, and illustrate estimation gains from SE-calibrated terminal history readouts.

---


### 110. [GaugeLift: Correcting Two Cancelling Errors in Training-Free 3D Object Localization](https://arxiv.org/abs/2612.32052)

**<font color=#1a73e8>作者：</font>** Fariha Binta Salim, Sammam Mahdi  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A promptable segmenter and a frozen metric depth model are enough to build a 3D object detector without training, but such a pipeline places objects far less precisely than the same pipeline with LiDAR. We show that the objects are misplaced along the line of sight, and that part of this error is the sum of two stable errors. Metric depth models read distance with a bias that changes with distance and with the camera rig, and a depth map sees only the near surface of an object. The two errors have opposite signs: they cancel for cars and add up for pedestrians, so fixing one alone can make results worse. We propose GaugeLift, a training-free correction of both errors for any frozen depth model. It reads the range bias as a curve over distance without labels, from the camera height above the road or from the vehicle's motion, takes the direction of a box from its mask, moves its centre from the visible surface inwards, and fuses static objects over time. On the nuScenes validation set, which played no part in any choice, GaugeLift raises the mAP of all five depth models we test by 0.05 to 0.10 over our run of the published pipeline (0.139 to 0.241 for its own depth model). Which step carries the gain depends on the model, as the analysis predicts: the range correction for the one strongly biased model, for which a single scale factor read from the road does slightly better than our curve, and the surface shift for the other four. On three further datasets where nothing was tuned, the per-frame steps give a clear gain in nine of twelve combinations of model and dataset and a clear loss in none. The best camera pipelines are then level with our run of the published LiDAR pipeline on the same masks.

---


### 111. [SwiftCam: Retaking Dynamic Videos from One Moving View to Another](https://arxiv.org/abs/2612.32054)

**<font color=#1a73e8>作者：</font>** Bin Han, Hanmo Zhang, Yeying Jin 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Camera-controlled video retaking synthesizes a synchronized view of a source video along a prescribed camera trajectory. Preserving the same evolving event becomes challenging when rapid subject motion coincides with independently moving source and target cameras. We present SwiftCam, a framework for synchronized retaking in such highly dynamic scenes. SwiftCam expresses each target camera relative to its synchronized source camera, separating instantaneous viewpoint changes from accumulated source-camera motion. Trainable frame-wise attention layers exchange information between synchronized views, while a frozen video diffusion backbone handles temporal modeling. We further introduce Patch-wise Projective Positional Encoding (P$^2$-RoPE), which incorporates patch-local projective geometry into attention matching and value aggregation. To support training and evaluation, we construct GTA-SyncMotion, a synchronized and calibrated multi-camera dataset covering pedestrian motion and high-speed driving with diverse moving viewpoints. Experiments on GTA-SyncMotion demonstrate improved visual quality and camera accuracy while preserving cross-view synchronization, with competitive performance on real-world videos.

---


### 112. [Constrained Policy Optimization with Boundary Approach Rate Control](https://arxiv.org/abs/2612.32060)

**<font color=#1a73e8>作者：</font>** Wenyuan Wang, Yuanhua Ni  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Balancing performance improvement and safety preservation is a fundamental challenge in constrained reinforcement learning. Many existing methods regulate this trade-off indirectly through penalties, dual variables, or adjustments to policy gradients. We approach this challenge by first determining how safe the next policy should be and then maximizing reward subject to this safety target. Our key observation is that a fixed cost limit may allow a safe policy to exhaust its remaining safety margin in a single update, while requiring an unsafe policy to achieve a cost reduction beyond what a local update can attain. Motivated by this observation, we propose Constrained Policy Optimization with Boundary Approach Rate Control (BAR-CPO), which dynamically adjusts the cost threshold according to the current policy's safety margin. BAR-CPO conservatively preserves safety margin against approximation errors when the policy is safe and encourages rapid, feasible recovery while retaining room for reward optimization when the policy is unsafe. We derive a lower bound on the updated policy's safety margin and characterize the feasibility of recovery targets within a trust region. Experiments on continuous-control benchmarks demonstrate that BAR-CPO achieves competitive rewards while reducing cumulative constraint violation across different cost limits. Ablation studies further show that preserving more safety margin and requiring faster recovery improve training safety as expected. Compared with gradually increasing the cost threshold according to training progress, adapting it to the current policy generally leads to faster reward improvement during early training.

---


### 113. [Safe Policy Selection: When to Stop and What It Costs](https://arxiv.org/abs/2612.32073)

**<font color=#1a73e8>作者：</font>** Xinyu Qiao, Yichen Lin, Xue Wang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Testing a trained policy can reveal whether it is safe, but the test itself can cause a safety violation. We study how to search a fixed policy library with predetermined preference scores under a per-episode risk limit. We combine candidate tests with known-safe fallback episodes, guided by risk bounds that remain valid throughout testing. Joint Anytime Certification and Exploration (JACE) certifies a safe recommendation with high probability. Its score is at least that of the fallback and every candidate whose risk lies below the limit by a prescribed margin. We separate the evidence needed for this decision from the extra episodes required to gather it safely. Upper and worst-case lower bounds from the same baseline-only start match up to logarithmic factors. A priority-specific analysis shows when evidence ordering reduces collection complexity. On PointGoal1, JACE completes in 37% fewer online episodes on average than matched safe round-robin allocation. Historical reuse and computable completion deadlines clarify deployment costs.

---


### 114. [The Agent Operating System (AOS): Layer Definitions and Control Plane Specification](https://arxiv.org/abs/2612.32076)

**<font color=#1a73e8>作者：</font>** Ankur Sharma, Deep Shah  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> The Agent Operating System (AOS) reference architecture requires stable boundaries between semantic control, runtime execution, system services, and infrastructure. Without those boundaries, agent frameworks are described as operating systems, workflow engines are confused with control planes, infrastructure schedulers are treated as agent runtimes, and governance is added as an after-the-fact filter rather than an operating responsibility. This specification defines a four-layer reference stack for distributed agentic systems: Layer 1, the Control Plane; Layer 2, the Runtime Plane; Layer 3, the System Services Plane; and Layer 4, the Infrastructure Plane. It preserves the AOS-0001 constitutional boundary: Layers 1 and 2 are internal AOS planes, while Layers 3 and 4 are external dependency planes that AOS consumes through explicit interfaces. The specification then defines the complete functional contract of Layer 1, including Intent Management, Capability Discovery, Policy and Trust Governance, Confidence Management, Orchestration Guidance, Auditability, and Observability. For each function it specifies inputs, outputs, data ownership, lifecycle, failure handling, and interaction with runtime execution. The Control Plane governs and coordinates; it does not execute workflows, host inference, manage processes, or own infrastructure. The resulting definitions provide shared terminology, a classification method for existing technologies, and conformance criteria for implementations that claim AOS compatibility.

---


### 115. [Learning How Classes Vary for Continual Generalized Category Discovery](https://arxiv.org/abs/2612.32078)

**<font color=#1a73e8>作者：</font>** Zijing Niu, Fanghui Sun, Yongzheng Lu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> In continual generalized category discovery, even a correctly identified group of novel examples may capture little of the variation that later instances will exhibit. Can a model anticipate this variation when it first stores the class in memory? We find that variation absent from the initial examples often recurs within other classes, but differences between classes can obscure it. We propose Within-Class Geometry Transfer (WCGT), which learns shared patterns of variation within labeled base classes and adapts their contribution to the evidence available for each novel class. We show that the transferred covariance determines the relative variances along directions unobserved at discovery, enabling the model to distinguish examples equally far from a class center by how well their directions match the expected variation. Across four benchmarks, WCGT improves novel-class recognition and progressively widens its lead in overall accuracy, outperforming the strongest baseline by 4.86 percentage points on average at the final stage.

---


### 116. [TAREEK: An Automated Traffic Simulation Framework for Any U.S. Metropolitan Area](https://arxiv.org/abs/2612.32080)

**<font color=#1a73e8>作者：</font>** Jalal Khalil, Arein Duaibes, Da Yan 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> Deploying agent-based traffic simulations to new regions typically requires weeks of manual data preparation, proprietary survey data, and specialized expertise, limiting adoption by planners and researchers. We present TAREEK (from Arabic tariq, meaning road or path), an open-source, configuration-driven system designed with two central goals: automation and accuracy. Given only a set of Federal Information Processing Standards (FIPS) county codes, TAREEK automatically downloads Census and employment data, discovers and integrates multimodal transit feeds, generates a synthetic population with activity-based travel plans, executes the simulation via MATSim, and validates outputs against national traffic count stations, using only open data and requiring no code changes. The calibrated baseline can then support what-if studies, such as estimating the effect of a road closure or a planned transit extension. We evaluate TAREEK on four U.S. metropolitan areas: Birmingham (AL), Twin Cities (MN), Chicago (IL), and New York (NY), spanning populations from 0.9 to 12.9 million and transit systems ranging from a single bus operator to multi-agency heavy-subway networks. Results show that the system produces realistic travel demand with simulated traffic volumes closely matching observed counts across the regions. Source code and documentation are available at this https URL.

---


### 117. [Conditional Residual Decomposition for Distributed Image Compression](https://arxiv.org/abs/2612.32081)

**<font color=#1a73e8>作者：</font>** Guojun Xu, Yaning Xie, Mingyang Zhang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> In distributed image compression (DIC), the compressed target representation and decoder-only side information (SI) jointly determine the reconstruction. However, existing DIC methods do not explicitly characterize the residual that remains after the compressed target representation and SI have both been used. As a result, they do not distinguish the content that can be inferred from SI from the remaining residual that cannot be determined by the available conditions, motivating generative modeling. To achieve this separation, we apply a conditional-expectation projection to the residual left by the compressed target representation, isolating the component predictable from SI from an orthogonal remainder after joint decoding. This orthogonal decomposition yields a variance partition in which the explained fraction defines SI reliability, while the remaining variance determines the minimum MSE of deterministic reconstruction. Building on this decomposition, we propose a DIC method with Conditional Residual Decomposition (CRDIC), which estimates how much the utilized SI reduces the residual left by the compressed target representation and converts this reduction into a spatial estimate of the residual remaining after joint decoding. The deterministic branch uses the SI-predictable residual component to refine the conditional reconstruction, while a stochastic branch models the remaining residual with an amplitude determined by its estimated scale. An antithetic odd projection further suppresses noise-independent corrections in the stochastic branch. Experiments on KITTI Stereo, Cityscapes, and InStereo2K demonstrate superior reconstruction fidelity and perceptual quality across multiple bitrates.

---


### 118. [GeoTexGS: Geometry-Anchored Textured Gaussian Splatting for Cinematic Medical Visualization](https://arxiv.org/abs/2612.32084)

**<font color=#1a73e8>作者：</font>** Difu Tan, Chengkun Li, Binzhu Xie 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> High-fidelity visualization of volumetric medical imaging is central to diagnosis and surgical planning, demanding renderings that preserve subtle anatomical cues and fine morphological patterns. However, existing 3D Gaussian Splatting (3DGS) methods for interactive medical visualization rely on low-capacity appearance parameterizations and struggle to preserve high-frequency details and sharp boundaries at clipping-induced cross-sections. In this paper, we propose GeoTexGS, a detail-preserving textured Gaussian splatting framework. Our approach explicitly models cross-sectional appearances and cut-boundary geometries using Tex-Primitives, i.e., 2D Gaussian disks equipped with learnable RGB and alpha-transparency maps. To refine high-frequency textures, we introduce a decoupled Geometric Anchoring strategy that transfers pretrained volumetric Gaussian geometry to planar Tex-Primitives, providing stable spatial support for texture learning. A Tex-Gaussian rasterizer samples the RGB and alpha maps in each primitive's local plane and combines the RGB residual with the spherical-harmonic base color. Plane-Aware Reconstruction with Selective Texture Adaptation further predicts clipping-conditioned geometric adjustments and updates only the textures of the most affected primitives, ensuring appearance consistency on newly exposed structures. Extensive experiments demonstrate consistent structural preservation across all five evaluated cinematic medical visualization scenes. Compared with the state-of-the-art method, it improves the PSNR from 36.63 to 38.10 dB and SSIM from 0.974 to 0.979, while reducing LPIPS from 0.063 to 0.048.

---


### 119. [Single-Scan Brain-Age Outpaces Two-Scan Pace Models](https://arxiv.org/abs/2612.32095)

**<font color=#1a73e8>作者：</font>** İlke Zülal İbicek, Ömer Faruk Durugöl, Bernhard Kainz  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Brain-age from a single MRI scan is a widely used marker of brain health, but estimating the pace of brain aging (years of brain aging per calendar year) requires repeated scans. Current measures either subtract two noisy brain-ages or use pair models that predict inter-scan intervals without giving a single-scan brain-age, and recent applications train only on healthy cohorts. We present AgePace, a single network that estimates both single-scan brain-age and pace of brain aging from longitudinal differences, trained on both healthy individuals and those with cognitive impairment. AgePace introduces four longitudinal training terms based on three assumptions: healthy brains age one year per calendar year (so brain-age differences match scan intervals); brains do not change measurably within 90 days (so repeat scans receive equal brain-ages); and over a few years, a person's brain changes at a roughly steady pace (so brain-ages lie on a straight line over time). The last two assumptions require neither a diagnosis nor a known pace, enabling training on series from impaired individuals usually excluded by other methods. On ADNI and OASIS-3, AgePace's pace separates stable healthy controls from MCI-to-Alzheimer's converters with AUROC 0.884, versus 0.751 for the best published pair model of Yin et al. re-implemented on the same pairs (+0.133 [0.106, 0.161]). On ADNI, AgePace outperforms the released single-scan model DunedinPACNI by 0.20 and the pair model LILAC by 0.24. The training terms also transfer across backbones: SFCN, PyMent, and BrainAgeNeXt reach AUROCs of ~0.88 when trained with them. On the external NACC test set, AgePace outperforms Yin et al. across all six diagnostic groups. Code will be released soon.

---


### 120. [Learning Composable Transition Representations for Visual Navigation](https://arxiv.org/abs/2612.32110)

**<font color=#1a73e8>作者：</font>** Changqing Zhou, Han Zhang, Shanzhi Gu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> What latent representation should an image-goal navigation policy use? Direct visual policies are efficient, but their representations are often learned primarily through action supervision and may fail to capture the transition structure underlying viewpoint changes. We propose NavCompose, a self-supervised pretraining paradigm that learns structured navigation latents from unlabeled visual trajectories. NavCompose encodes relative visual transitions and explicitly regularizes them to be composable across consecutive observations and continuous along local trajectories. The learned representation is renderable and supports interpolation between observed viewpoints as well as short-horizon extrapolation beyond them, providing a compact model of local visual transitions. For downstream image-goal navigation, we freeze the pre-trained backbone and train only a lightweight waypoint prediction head. Across multiple navigation datasets, NavCompose achieves state-of-the-art waypoint prediction performance while maintaining strong accuracy with substantially fewer labeled trajectories. Its lightweight downstream architecture further enables fast inference, outperforming existing navigation models in runtime efficiency. Code will be released at this https URL.

---


### 121. [From Collapse to Composition: Canonical Generators for Weight-Space Merging](https://arxiv.org/abs/2612.32113)

**<font color=#1a73e8>作者：</font>** Sawan Kumar, Souvik Chakraborty  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Independently trained generative models are difficult to combine in weight space: direct parameter averaging can collapse sample diversity even when every constituent model accurately represents the data distribution. We introduce Canonical Linear-Residual Generators (CLRGs), a parameterization that anchors independent models to a shared Gaussian optimal-transport reference and represents learned corrections in common functional coordinates. Because CLRG is affine in its trainable residual parameters, weight averaging is pointwise identical to function averaging, and we show that this affinity is also necessary. We identify the underlying failure of conventional generator merging as transport-map non-identifiability: marginal generative objectives determine the output distribution but not the coupling between latent noise and generated samples, so independent runs can learn equally valid yet poorly correlated maps. We prove that individually optimal generators can average to a degenerate distribution, and we derive an exact variance identity that links diversity preservation to pairwise map correlation. Combined with the gap between weight and function averages, this identity yields a lower bound on the diversity retained by weight averages of nonlinear models, which explains why fine-tunes of a shared 133M-parameter generator merge while independently trained networks do not. Across MNIST, CIFAR-10, and FFHQ latent generators, CLRG merges preserve both precision and recall, whereas conventional generators and post-hoc alignment baselines collapse. CLRG also supports one-round aggregation under structured heterogeneity and provides a data-free measure of functional disagreement for choosing between averaging and mixture composition.

---


### 122. [Uncertainty and Granularity: How Supervision Shapes Model Calibration](https://arxiv.org/abs/2612.32137)

**<font color=#1a73e8>作者：</font>** Leixin Zhang, Cagri Coltekin  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Model calibration measures how well model-predicted probabilities align with empirical correctness. Existing work has largely attributed miscalibration (the mismatch between predicted and empirical probabilities) to model architecture, optimization, and training dynamics, while the role of supervision signals has received less attention in calibration research. Standard machine learning pipelines typically discard information about multi-annotator uncertainty and label-space granularity, aggregating annotator judgments into a so-called ground truth label or collapsing fine-grained ordinal annotations into yes or no decisions to fit downstream applications. This obscures annotator disagreement, ambiguity, and the distinction between prototypical and borderline cases. In this study, we investigate how supervision target construction affects calibration along two dimensions: multi-annotator uncertainty and label-space granularity. Our experiments across six NLP datasets and eight models demonstrate that soft supervision, which captures empirical multi-annotator uncertainty, improves predictive performance and calibration. Furthermore, compared to binary soft supervision, full ordinal soft supervision provides additional calibration gains and improves prediction consistency across independent runs. Reliability diagrams and temperature-scaling analyses reveal that hard supervision produces overly concentrated predictive distributions. Although temperature scaling reduces this sharpness, it does not match the calibration achieved by ordinal soft supervision. Ultimately, these findings highlight that supervision representation is a foundational design choice that shapes the calibration of NLP systems, rather than a mere preprocessing step.

---


### 123. [EASSA: Environment-Adaptive Shared Subspace Alignment for Generalizable Deepfake Detection](https://arxiv.org/abs/2612.32159)

**<font color=#1a73e8>作者：</font>** Heng Li, Xiang Zhang, Wenliang Weng 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Deepfake detectors achieve strong in-domain performance but often suffer substantial degradation when confronted with unseen forgery methods, source distributions, or post-processing conditions. A major reason for this limitation is that existing methods typically aggregate forged samples from heterogeneous sources into a unified binary classification framework, making it difficult to learn highly generalizable forgery representations. To address this limitation, we propose Environment-Adaptive Shared Subspace Alignment (EASSA), which explicitly models environment-specific forgery characteristics to learn transferable representations. Specifically, EASSA comprises three complementary components. First, an environment-routed projection jointly learns a shared subspace and environment-specific local subspaces to capture common and source-dependent forgery characteristics. Second, geometric regularization enforces orthonormality and promotes alignment between local and shared subspaces, facilitating the extraction of transferable forgery cues. Third, a weak environment-wise invariant risk minimization penalty encourages consistent classification behavior across environments, further enhancing generalization. Extensive experiments under cross-dataset, cross-forgery, and degradation settings demonstrate its superior generalization performance, while ablation studies validate the effectiveness and complementarity of these components.

---


### 124. [TriNav-UAV: Benchmarking Task-Dependent Behavior in Aerial Vision-Language Navigation](https://arxiv.org/abs/2612.32189)

**<font color=#1a73e8>作者：</font>** Jie Qiu, Xun Huang, Linwei Dai 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Indoor aerial Vision-and-Language Navigation (Aerial VLN) is a fundamental capability for autonomous drones operating in complex 3D environments. It encompasses three distinct tasks: Category ObjectNav (CatON), Instance ObjectNav (InsON), and Route-following VLN (RfVLN). The same object may play different roles across these tasks, leading to different navigation decisions. However, existing benchmarks typically evaluate these tasks independently in different scenes, making it difficult to disentangle the effects of target semantics from those of scene variations on agent actions. To address this limitation, we introduce TriNav-UAV, a unified benchmark connecting the three tasks through paired trajectories. It provides synchronized front-view RGB-D and omnidirectional LiDAR observations with trajectory-aligned object-state associations. By matching scenes and initial poses across tasks, TriNav-UAV isolates how changing object semantics influence agent actions while physical conditions remain fixed. Behavioral evaluations reveal that agents can identify targets under different task requirements, yet struggle to translate target recognition into task-appropriate navigation decisions. To address this gap, we further introduce HOVER, a framework that leverages complementary RGB-D and LiDAR to derive task-conditioned spatial evidence priors that guide navigation policies. Extensive experiments on unseen scenes show that HOVER improves navigation performance across different architectures. The code and dataset will be publicly released.

---


### 125. [Flow-matching Augmentation for Class-imbalanced ECG Classification on PTB-XL](https://arxiv.org/abs/2612.32190)

**<font color=#1a73e8>作者：</font>** Vitalii Bondar, Vira Babenko, Artem Lavdanskyi 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> The present study evaluates whether synthetic 12-lead ECG signals produced by a flow-matching generator improve multi-label classification on PTB-XL when added to the real training records. Across three reference convolutional architectures and their soft-vote ensemble, augmentation with 20000 balanced synthetic samples raises ensemble macro-AUC from 0.9387 to 0.9502 on the diagnostic task and from 0.9317 to 0.9422 on the all-codes task, while the form and rhythm tasks remain unchanged. Two ablations are reported. An equal-volume empirical-distribution variant identifies inverse-frequency label sampling as the dominant contributor on the all-codes task. A minority-oversampling control, in which real PTB-XL records are duplicated under identical inverse-frequency weighting, reduces macro-AUC by 1.5 to 3.7 points on every task, whereas the flow-matching variant exceeds it by 0.018 to 0.036 macro-AUC (paired bootstrap, p $\le$ 0.001 on each task). This contrast indicates that the observed gain depends on the morphological variation of newly synthesized signals, not on label rebalancing alone.

---


### 126. [ParameterWord: A Word-like System for Parametric Documents](https://arxiv.org/abs/2612.32195)

**<font color=#1a73e8>作者：</font>** Fengxian Ji, Yuke Li, Jingpu Yang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> With advances in document parameterization, parametric knowledge offers new possibilities for knowledge-model interaction. Yet, maintaining parametric documents across revisions remains underexplored, raising an important and key question: can we organize, edit, and manage parameterized knowledge just as we would with Word documents? To this end, we propose Parametric Word (ParameterWord), an interactive word-like system for parametric documents comprising three core components: (i) PW-Document organizes documents into global and local text blocks and schedules their compiled parameter blocks through Adaptive Rank Block Scheduling (ARBS) for selective access and local updates, enabling Word-like operations on parametric documents. (ii) PW-Compiler compiles these text blocks and their revisions into parameter blocks, supporting different knowledge representations (LoRA and KV) and compilation methods (gradient optimization and hypernetwork generation). (iii) PW-Studio provides an interface for users to directly edit, query, and manage parametric documents. We construct a parametric document operation dataset comprising 190 documents, 1,195 edit events, and 8,365 probes. Across 380 sampled edit events, all locally optimized compiler variants achieve 100% supervised target write accuracy and 64.34%-90.26% lifecycle operations accuracy. Activating the correct knowledge blocks yields 95.83%-100% accuracy on unseen paraphrases, demonstrating the feasibility of ParameterWord and opening new possibilities for interacting with model-side knowledge as editable documents.

---


### 127. [A Unified Theoretical Framework for AI-Empowered Research: Unifying Ecosystems, Processes, Collaborations, and Thinking Paradigms](https://arxiv.org/abs/2612.32208)

**<font color=#1a73e8>作者：</font>** Feng Xiong, Xinguo Yu, Hon Wai Leong 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Despite the increasing application of Artificial Intelligence (AI) in scientific research, the field lacks a unified theoretical framework to systematically guide and understand this transformation, leading to a disconnect between practice and theory. To bridge this gap, this paper proposes a unified, multi-level framework for AI-empowered research. The framework first deconstructs the AI-driven research ecosystem into a three-stage process (pre-paper, corpus-centric, post-paper) and proposes the three evolving human-AI collaboration model (tool, assistant, and participant) that underpin these stages. Besides, this work introduces the AI-empowered research thinking paradigms, which elaborates how AI influences and empowers the core cognitive capacities of researchers (3C: critical, creative, and computational thinking). The framework's validity is substantiated through two ways: a theoretical validation of the full lifecycle via the AlphaFold case, and an empirical validation of the framework's core human-AI collaboration models through our Paper2Presentation case study. To operationalize the framework, we further establish specific implementation protocols and evaluative metrics. This work offers a comprehensive roadmap for understanding and building the next generation of human-AI collaborative research platforms.

---


### 128. [Fenchel Predictive Coding: Accelerating Inference through Pathway Separation](https://arxiv.org/abs/2612.32214)

**<font color=#1a73e8>作者：</font>** Guangjian Zhao, Zhuo Liu, Yibo Lu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Predictive coding (PC) is a biologically inspired approach to neural network learning driven by local prediction errors. Its iterative inference, however, converges slowly, which limits learning performance in deep networks. We identify the coupling of forward predictions and backward error feedback through a shared neural-state update pathway as a source of this slowdown. In this work, we introduce Fenchel predictive coding (Fenchel-PC). Its inference dynamics follow from an equivalent Fenchel saddle-point formulation of the PC free energy. These local dynamics separate the forward and backward pathways, which accelerates inference while retaining PC's structural simplicity and biological plausibility. Inference experiments demonstrate an approximately tenfold or greater reduction in iteration count relative to PC. With the same number of inference steps as PC, Fenchel-PC achieves higher classification accuracy across multiple datasets and deep network architectures.

---


### 129. [Cell-RSI: Recursive Self-Improvement Agents for Cell State Evolution in Embryo Development](https://arxiv.org/abs/2612.32220)

**<font color=#1a73e8>作者：</font>** Yang Liu, He Wang, Qianqian Xu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Virtual embryo modeling aims to predict how embryonic cells modulate gene expression, organize into 3D tissues, and respond to genetic perturbations. Because single-cell and spatial transcriptomic profiles capture only static snapshots of embryos, uncovering the biological principles that govern cellular evolution across unobserved stages and knockouts remains difficult. Recent autonomous agents can iteratively discover and test such developmental rules from data, yet optimizing a scalar validation score alone can erode cellular heterogeneity or deplete major lineages. To this end, we present Cell-RSI, a recursive self-improvement framework that models each developmental task as constrained cell-state evolution with explicit verification and decision control. Under a fixed policy, toolset, and evaluator, one agent alternates among three roles. The Executor proposes model edits, the Verifier runs matched-seed validation and post-refit biological checks, and the Monitor accepts or rejects updates and logs failures for the next round. Across T1, T2 Embryo, T2 Heart, and T3, Cell-RSI improved local accuracy over baselines while rejecting biologically invalid updates and recovering developmental patterns. On the Phase 3 Agent Track test-set leaderboard of the NeurIPS 2026 Virtual Embryo Challenge, our team, MR-CAS, ranked first with a weighted composite score of 238.34.

---


### 130. [Relay3R: Rethinking Frame Participation in Feed-Forward 3D Reconstruction](https://arxiv.org/abs/2612.32227)

**<font color=#1a73e8>作者：</font>** Lanbo Xu, Liang Guo, Caigui Jiang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Feed-forward 3D reconstruction models pass every video frame through an expensive backbone. Is this necessary? On NeuralRGBD, passing 101 of 200 frames through the backbone and recovering the rest geometrically is 3.00x faster and uses 33.1% less GPU memory, with a slight increase in Chamfer error. On 7Scenes, with points constructed identically, 69 backbone frames plus geometric recovery give a 4.25% lower mean Chamfer error than all 200 frames. We therefore propose Relay3R, a training-free accelerator that separates the frames a frozen backbone processes from the frames that contribute observations. The backbone reconstructs a few motion-balanced anchor frames; every other frame is matched to its two neighbouring anchors by optical flow, giving its camera by dual-anchor PnP and its dense geometry by reliability-aware fusion. Relay3R needs only the camera and geometry outputs of VGGT, {\pi}^3 and MapAnything, and supports LoGeR through an adapter. At 200 frames, Relay3R makes four backbones 2.96-5.0x faster with 31-46% less peak GPU memory, at the cost of a higher rotation error on some backbones. The gains grow with sequence length, reaching 5.9x and 53% for VGGT at 1,000 frames. It also combines with token-level accelerators, making them a further 2.75-3.26x faster.

---


### 131. [AMHSTrafficLab: An Industrial Benchmark for Routing and Regional Traffic Control in Large-Scale Resource-Competitive Transport Networks](https://arxiv.org/abs/2612.32236)

**<font color=#1a73e8>作者：</font>** Wenyu He, Qiusheng Zhao, Tiancheng Cai 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> In industrial transport networks, such as automated material handling systems (AMHS) in modern semiconductor manufacturing, large vehicle fleets must serve uneven, continuously arriving demand while sharing limited track space. In this joint-action Markov decision process (MDP), routing decisions interact with vehicle-following rules, right-of-way mechanisms, and regional admission control. These interactions affect the risk of congestion, deadlock, and throughput collapse. However, comparisons across industrial routing studies are difficult to reproduce when simulator implementations and accompanying control policies are incompletely documented. We introduce AMHSTrafficLab, an industrial benchmark for reproducibly evaluating routing and regional traffic control in large-scale AMHS. It provides industrially grounded vehicle dynamics, track layouts, workloads, and standardized interfaces for classical, heuristic, and learning-based policies. We evaluate 13 routing methods across 7 fleet-workload scenarios and 3 regional control settings. Without regional control, all 13 methods experience frequent deadlocks, while our regional-admission control baseline reduces the number of runs with throughput collapse from 265 of 910 to 9 of 910 and substantially suppresses local deadlocks. Under regional control, learning-based routing methods do not consistently outperform simple routing heuristics that use traversal history and share edge costs across the fleet. These findings highlight the importance and the benchmark's value for joint-evaluating routing and traffic control, as well as motivate machine learning methods in large-scale traffic MDPs to consider, exploit or improve traffic memory and scalable, structured value representations.

---


### 132. [Gentection: Generative Priors for Label-Free Multi-Sensor Detection](https://arxiv.org/abs/2612.32242)

**<font color=#1a73e8>作者：</font>** Alon Levy, Dov Danon, Lior Wayn 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Degraded images are a pain point for many practical detection scenarios. Typical approaches require training a detector or a restorer for each degradation, with dedicated losses, and large amounts of labeled data. The extensive knowledge of generative priors can be employed to circumvent training, but current literature using generative models strays away from the prior through training and hallucination-reducing restrictions. We present Gentection, a generative framework for improved detection under degradation with little training and no labels. A lightweight adapter trained on a small set of clean and synthetically degraded pairs suffices to restore various degradations, and naturally supports additional modalities through conditioning. Gentection further leverages the model's noise as a signal for confidence: we restore each image several times, and objects the restorations agree on are far more likely to be real. This raises accuracy and suppresses hallucination. Experiments across synthetic haze with an infrared or depth reference, super-resolution and real haze show that Gentection outperforms state-of-the-art restoration and fusion methods trained on the same data even when including labels. In the medical domain, Gentection is demonstrated to bridge the gap between non-invasive and accurate imaging in breast lesion detection. Our code and trained adapters are available at: this https URL

---


### 133. [Shared errors across segmentation architectures limit the accuracy of automated ejection fraction](https://arxiv.org/abs/2612.32263)

**<font color=#1a73e8>作者：</font>** Eshan Iyer, Joshua V. Stough  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We trained five segmentation architectures, among them attention and transformer variants of the U-Net, to measure leftventricular ejection fraction (EF) from outlines of the ventricle, as clinicians do. All five reach a mean absolute error (MAE) of 5.9 to 6.2 percentage points on EchoNet-Dynamic. We show that they are, in effect, a single model. Their perstudy errors correlate at 0.93 to 0.96, so an ensemble of them gains almost nothing, and test-time augmentation or dropout sampling changes a segmentation network's MAE by 0.11 points or less. Across EchoNet-Dynamic, CAMUS and ACDC cardiac MRI, networks of different architectures outline the ventricle more like one another than like the expert. We then changed one design factor at a time on EchoNet-Dynamic. Architecture, seed, loss, training data and pretraining all left the errors of two models correlated at 0.77 or more. Only a change of pipeline broke this pattern without costing accuracy. A 3D convolutional network that regresses EF directly from the video errs differently (error correlation about 0.3 with the segmentation models) and on its own beats all five, with an MAE of 4.7 from 16 frames and about 4.2 from 64. A weighted average of the two pipelines reaches 3.9, and cardiac MRI shows the same contrast between and within pipelines, with weaker correlations overall. Linear probes suggest why: given the same two frames, the video network's features predict EF better than the segmentation network's. These results place the accuracy limit in the segmentation pipeline rather than in its architecture, so a new segmentation architecture is unlikely to lower it.

---


### 134. [HO4RT: Entity-Aware 4D Reconstruction of Egocentric Hand-Object Interactions](https://arxiv.org/abs/2612.32264)

**<font color=#1a73e8>作者：</font>** Liang Guo, Lanbo Xu, Cheng Wang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Egocentric videos of hand-object interaction show how people manipulate objects, but recovering temporally consistent 3D trajectories of surface points from them is difficult: monocular depth is ambiguous, hands and objects repeatedly occlude each other, and a hand and the object it holds can move differently even where they touch. General-purpose 4D point trackers decode each query point independently from shared video features. They do not know whether a point lies on the hand or on the object, and they do not use the motion of nearby points when the point itself is hidden. We present HO4RT, a 4D reconstruction framework for egocentric hand-object interaction that addresses both limitations. First, an entity-aware decoder adds a learned hand/object/background embedding to each 3D query, so that a single decoder can predict different motions for adjacent points on different entities. Second, a two-step refinement corrects each predicted position, first with image evidence sampled at the target frame, and then with local SE(3) motion bases fitted to the trajectories of neighboring support points on the same entity. A learned gate controls how much of the motion-based correction is applied, and because the bases are local, no single rigid motion is imposed on an object. HO4RT achieves high-quality motion reconstruction across diverse hand-object interaction scenarios, reducing end-point error by over 10% compared to the baselines while maintaining clear semantic distinctions between hands and objects.

---


### 135. [Identifying Points Of Interest In Isfahan through Spatio-Temporal Hotspot Pattern Mining](https://arxiv.org/abs/2612.32265)

**<font color=#1a73e8>作者：</font>** Abbas Azari, Reza Goudarzi, Hamid R.Rabiee  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> This study presents a composite, multi-scale approach to urban point of interest identification through spatio-temporal hotspot pattern mining, based on a synthesis of hierarchical algorithm selection, spatiotemporal modeling, statistical hotspot identification, and topological data analysis (TDA) as a consistency check. Using anonymized cellular network usage data from Isfahan over 19 consecutive days encompassing the 12-day Nowruz holiday, we first construct a hybrid spatial weights matrix that balances sparsity and connectivity, and then apply Global Moran's I, LISA, and Getis-Ord Gi* statistics to identify local clusters. We divide activity patterns into seventeen classes to distinguish emerging, established, and disappearing activity areas. We further introduce a TDA-based cross-validation step by partitioning the study area into overlapping spatio-temporal cubes, computing stable homological features, and comparing the resulting topological clusters with the Gi* results. Agreement between the two approaches is reported descriptively. Finally, overlaying the resulting dynamic hotspot maps with traditional census-based maps reveals areas of activity that may remain undetected through conventional static analysis. These findings are limited to one city, 19 consecutive days, and a single holiday period. Within this scope, incorporating both spatial and temporal dimensions can provide useful insights for resource allocation, infrastructure planning, and urban policy development.

---


### 136. [ARCAE: Reproducible Authenticated Image Protection with Parallel Content-Keyed Scheduling on Multicore and GPU Systems](https://arxiv.org/abs/2612.32266)

**<font color=#1a73e8>作者：</font>** Mua'ad Alfarajat, Mustafa Ali Alzubi, Malik AL-Essa  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Secure image pipelines at the edge need authentication, reproducible content-aware processing, and parallel execution. ARCAE composes authenticated encryption with associated data (AEAD), using the Advanced Encryption Standard in Galois/Counter Mode or a lightweight Ascon profile, with a reversible image-domain shell. A standardized keyed derivation function (KMAC256) generates independent per-block schedules from a protected image digest, nonce, and block index, removing ciphertext-chain dependencies and enabling multicore and graphics processing unit execution. The encrypted payload carries the digest, the region-of-interest field, and the shell output, so the receiver verifies the tag before inverting anything. Across 2183 images from four datasets, processor and accelerator shell outputs matched byte for byte; 48 authenticated round trips recovered exactly and 48 tamper cases were rejected. At 2048x2048, eight cores reached 4.44x the single-core throughput. Accelerator measurements establish device-shell feasibility; host schedule derivation remains the bottleneck. Test vectors, code, and measured results are archived.

---


### 137. [Rethinking Normalization Placement in Time Series Forecasting Transformers](https://arxiv.org/abs/2612.32268)

**<font color=#1a73e8>作者：</font>** Chihiro Mihara  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Placing the normalization in an encoder layer before the sublayers, which is the mainstream choice for stabilizing training in Transformers for natural language, has not been examined sufficiently in time series forecasting Transformers. The supporting analysis in natural language assumes a final normalization of the encoding result, which is hardly necessary in time series forecasting. We therefore compare the conventional Post-N with Pre-N-FN and Pre-N-NoFN, which place the normalization before the sublayers with and without the final normalization, respectively. We analyze the Cauchy-Schwarz-based estimates of the gradients at initialization with respect to the weight of the second linear transformation of the FFN in the last encoder layer ($W_{L,F2}$) and the weight of the output head ($W_{\mathrm{out}}$), and experiment on 10 cases consisting of three datasets and four models with different tokenizations and attention ranges, all in shallow (two-layer), few-channel, single-horizon, single-learning-rate-schedule settings. As a result, for both Pre-N-FN and Pre-N-NoFN, the epochs required to minimize the validation MSE are reduced compared with Post-N in at least 8 of the 10 cases, by 28.8% in median including the patience epochs for the latter, while the decrease in the improvement rate of RMSE over the naive forecast stays within 1 percentage point in most cases, even on held-out test samples. Moreover, both analytically and experimentally, Pre-N-FN has a larger gradient at initialization with respect to $W_{L,F2}$ and Pre-N-NoFN a smaller one with respect to $W_{\mathrm{out}}$. However, neither of the two gradients alone explains the faster convergence. Therefore, at least in these settings, the pre-placement of the normalization, especially Pre-N-NoFN, is promising in time series forecasting Transformers as a means of accelerating convergence rather than stabilizing training.

---


### 138. [AquaStream: Feedforward Streaming 3D Reconstruction in Underwater Environments](https://arxiv.org/abs/2612.32275)

**<font color=#1a73e8>作者：</font>** Cunhao Zhu, Zhiheng Zhang, Dongliang Xu 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Streaming 3D reconstruction is essential for underwater robots to perceive scene geometry and estimate camera motion as they explore unfamiliar environments. However, compared with ground 3D reconstruction, underwater streaming 3D reconstruction remains challenging: 1) water turbidity makes it difficult to extract reliable visual features, 2) weak textures and poor visibility in underwater scenes make scale estimation unreliable and 3) open-water regions are often reconstructed as spurious 3D points. To address these challenges, in this paper, we present AquaStream, the first feedforward streaming model designed for 3D geometry reconstruction in underwater environments. Specifically, first, we add a lightweight module to restore underwater features to their appearance without turbidity, with a gate that controls the restoration based on water clarity. Second, we introduce a training-free method that checks scale reliability and aligns consecutive video chunks to maintain scale consistency. Third, we train the model to assign low confidence to open-water regions to filter them out during reconstruction. Combining these, AquaStream achieves state-of-the-art performance compared with existing ground reconstruction methods, achieving a sequence-level depth error of 17.1% on FLSea-VI bench. Furthermore, we show that AquaStream remains robust under increasingly severe underwater visual degradation.

---


### 139. [Compact Assumption-Robust Post-Quantum Signatures](https://arxiv.org/abs/2612.32281)

**<font color=#1a73e8>作者：</font>** Anis Bkakria  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Combining signatures based on different hardness assumptions reduces dependence on any one of them, but independent composition adds their signature lengths. We introduce quantized-target recovery (QTR), which embeds auxiliary signature material into a lattice signing target. The verifier recovers the embedded bytes and the first response polynomial without either being transmitted. With matching framing, salt/tag length and response encoding, full recovery adds no bytes to the lattice signature format. We develop a Gaussian preimage sampler with a common public normalization. In the refreshed-target experiment, both the accepted-response distribution and the trial success probability are publicly reproducible, enabling signing simulation without the trapdoor. Under explicit parameter and realization conditions, independent reductions establish existential unforgeability under chosen-message attacks if either the qualified ring inhomogeneous short integer solution problem is hard or the auxiliary scheme is unforgeable in the same model, even if the other component's secret key is disclosed. The lattice reduction in the quantum random oracle model uses one quadratic extraction factor and a separate disturbance term. With SQIsign, QTR recovers the entire 200-byte auxiliary signature in lattice-isogeny signatures of 535 and 557 bytes, with 979-byte public-key pairs. This instantiation inherits the either-assumption guarantee in the classical random oracle model and the lattice guarantee in the quantum model. Both profiles achieve sub-millisecond median lattice signing. The 557-byte profile is 34.9 percent smaller than the measured median for compressed Falcon composed with SQIsign, with median end-to-end signing and verification overheads of 7.8% and 3.9%, respectively. It is also smaller than our shared-parameter controls, with lower observed median signing and verification costs.

---


### 140. [An empirical analysis of what dimensionality reduction preserves as the intrinsic dimension increases](https://arxiv.org/abs/2612.32285)

**<font color=#1a73e8>作者：</font>** Fuyin Lai, Jefrey Lijffijt  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Dimensionality reduction methods are widely used to visualize high-dimensional data in two dimensions, and the clusters, distances, and overall layout seen in the resulting embedding are often interpreted as properties of the data. This reading is justified only as far as the embedding preserves these properties. What an embedding preserves is usually attributed to the method: neighbor embeddings (NE) such as t-SNE, UMAP and PaCMAP are regarded as preserving local neighborhoods relatively well, and PCA as preserving global structure relatively well. The role of the data itself, and in particular its intrinsic dimension (ID) -- the dimension of the manifold from which the data are sampled -- has rarely been examined systematically. We embed six manifolds of different shape (flat, curved or closed) whose ID can be set freely, with ID from 2 to 128, using three NE methods and PCA, and measure how much local and global structure each embedding preserves. All methods lose local and global structure as the ID increases. The ID and method determine what remains, more strongly than the shape of the data. The local structure preservation depends on the ID more than on the manifold shape. Global structure preservation is set by the shape of the manifold at low ID and by the method at high ID. At high ID, each method gives the same layout for every manifold, a disk for NE and a Gaussian blob for PCA, and this layout keeps at most one kind of global information: how central each point is for t-SNE and PaCMAP, two projection directions for PCA, and almost nothing for UMAP, which we trace to UMAP's negative sampling scheme. We conclude that the ID affects both what an embedding preserves and what it looks like, so that differences between the embeddings of different data sets may reflect differences in ID rather than in shape.

---


### 141. [Local Attention Learns From Registration For In-Context Medical Image Segmentation](https://arxiv.org/abs/2612.32294)

**<font color=#1a73e8>作者：</font>** Arthur Ndoko, Maxellende Julienne, Clément Rambour 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> In-Context Segmentation (ICS) uses a small set of annotated samples as a prompt and has proven to be a powerful paradigm for both domain and task generalization in medical image segmentation. However, current ICS models often assume that the query image and the provided context are spatially aligned---a condition frequently unmet in real-world clinical scenarios. This paper introduces OmniSeg, a novel ICS model that dynamically aligns context and query representations, with two core contributions: SpotBlock, a new module combining spatial and contextual dense attention, and a deep registration scheme that supervises this attention with a registration loss. Our method better leverages the context set, which is crucial for out-of-distribution scenarios, and thus achieves strong generalization. OmniSeg significantly outperforms state-of-the-art ICS methods, yielding an average gain of 9.8 Dice points against the best baseline across 10 held-out datasets. Our approach paves the way for a new generation of spatially-aware ICS models. Source code is available at this http URL model weights will be released soon.

---


### 142. [IndicSwipe-v2: A High-Performance, On-Device Gesture Typing Mobile Keyboard for 22 Indian Languages](https://arxiv.org/abs/2612.32308)

**<font color=#1a73e8>作者：</font>** Srihari Sriramula, Thanmay Jayakumar, Raj Dabre  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> We present IndicSwipe-v2, an open-source, on-device gesture keyboard for swipe-typing across all 22 scheduled languages of India. Unlike closed-source commercial keyboards such as GBoard, IndicSwipe-v2 is fully open, running two compact on-device Transformer models, one for gesture decoding over the familiar Roman QWERTY layout, and one for transliterating the result into native script, entirely offline via ONNX Runtime. The system is optimized for real-time mobile use, achieving an average inference latency of ~50ms per swipe on commodity Android hardware. We release the trained models, an expanded transliteration dataset covering languages that previously lacked resources, and a human-swiped evaluation benchmark spanning all 22 languages. We hope IndicSwipe-v2 makes native-script mobile typing accessible to underserved Indian-language speakers and lowers the barrier to further research on gesture typing for non-Latin, low-resource scripts.

---


### 143. [A Place to Think: The Reasoning Workspace of Video Generators](https://arxiv.org/abs/2612.32314)

**<font color=#1a73e8>作者：</font>** Sebastian Stapf, Pablo Acuaviva, Ahmad Rahimi 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video generators can solve mazes, fill in Sudoku grids and continue physical scenes, but nobody tells them where to think. Between the first frame, which presents the problem, and the last, which shows its answer, the network is free to compute whatever it needs. Our hypothesis is that a pretrained video generator grows a reasoning workspace: a band of blocks that works out what the first frame does not show, a route or a future, and passes the rest of the network a plan to draw. We track how well we can decode a plan across blocks, denoising steps and latent frames. We see it form in a band of middle blocks at the first denoising step. Utilizing a Jacobian lens, we find that the workspace decodes into textual concepts describing the dynamics of the scene. It infers what no frame shows, and the generator follows it: write another plan into the workspace, and another video comes out. We augment the workspace with more compute, by looping it or by giving it more tokens, and we distill an algorithm into it: looping increases task solving, more tokens help more modestly, and teaching every pass one stage of an algorithm helps further. Video generators carry a place to think, and it can be given more compute and a method.

---


### 144. [SpikeJev: A Unified Probabilistic Decision Framework for Neuropixels Recordings](https://arxiv.org/abs/2612.32315)

**<font color=#1a73e8>作者：</font>** Qihang Jin  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A neural decoder can answer correctly even when it has misunderstood a question. SpikeJev makes these errors measurable by representing each trial as a probability distribution over 20 behavioral states and each question as a complete answer table over those states. We developed the framework on 60 mouse Neuropixels sessions and evaluated it on a self-selected, animal-disjoint cohort of 29 sessions from 22 mice, with chronological within-session fitting and test periods. This was a post hoc corrected evaluation of previously exposed test results. Across animals, the structured decoder improved full 20-state NLL over independent heads by 0.120 nats after correcting zero-contrast indexing, and over empirical state frequencies by 0.090 nats. The parser recovered all nine novel event partitions with familiar wording. After rephrasing, complete-table accuracy was 42.6% on novel partitions and 64.8% on seen partitions. On novel rephrases, averaging candidate programs reduced query NLL from 1.465 to 0.586 with the original implementation. Renormalizing the retained top-16 program mass reduced NLL to 0.471 and decision cost to 0.189, compared with 0.200 for the selected parse. These results separate state prediction, semantic interpretation, and selective decision quality.

---


### 145. [MarketChartBench: Evaluating Complete Numerical Claim Extraction from Market Reports](https://arxiv.org/abs/2612.32316)

**<font color=#1a73e8>作者：</font>** Oravee Smithiphol, Tanwa Arpornthip  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Reliable reuse of numerical information from market reports requires keeping the reported value together with its context, such as its measure, unit and period. We introduce MarketChartBench, an open-ended numerical extraction benchmark of 40 pages from venture capital and institutional reports, with 523 human-reviewed reference records. Eight multimodal models extract complete records: value, scale, unit, period, qualifier and claim type. On average, the eight models find 98% of the reference values, but complete-record F1, which counts an answer only if every field is correct, averages 0.73 (range 0.67 to 0.78). Period errors are the main source of incorrect or incomplete matched answers: 77% of them have a wrong or missing period. Under the benchmark's scoring categories, unsupported answers are rare. A more detailed period instruction reduced the share of answers with no period for all eight models, but did not consistently improve complete-record recall. Higher API costs were not consistently associated with higher scores. Cloud OCR finds slightly more of the reference values, yet two models given its text returned fewer complete records than when they read the page image. These results separate locating a number from extracting a complete numerical claim, with implications for automated financial and market research workflows.

---


### 146. [Seeing Through in Order: Multi-Layer Depth Estimation with Explicit Layer Existence and Raw-Depth Supervision](https://arxiv.org/abs/2612.32322)

**<font color=#1a73e8>作者：</font>** Zihao Wang, Chuanyi Zhang, Wenxin Fang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multi-layer depth estimation predicts the depth of every layer along a camera ray, such as a glass surface and the scene behind it. Existing single-image methods for transparent surfaces predict a fixed number of depth maps, so the number of layers is not modeled. They are also trained on synthetic data alone, so the layers behind a transparent surface receive no supervision from real images. To address these limitations, we propose Ordered Depth (OrDepth), a formulation with explicit layer existence that assigns the k-th output to the k-th nearest layer. OrDepth sorts the predicted depths, matches them to the ground-truth layers by rank, and adds an existence head that predicts whether each layer exists. Because every output is either a specific layer or absent, the number of layers is given by the existence head and no longer by a fixed number of depth maps. Since the second output is the second layer, OrDepth adds raw-depth supervision on real images, where an RGB-D sensor measures the surface behind a transparent object without extra annotation. To the best of our knowledge, OrDepth is the first multi-layer depth estimation method that uses raw sensor depth to supervise the layer behind a transparent surface. OrDepth achieves higher overall accuracy than published methods on the LayeredDepth test set. Specifically, the gains reach 8.1 points on the layers behind a transparent surface. Furthermore, OrDepth predicts the correct number of layers at 91.6% of synthetic validation pixels, compared with 2.4% for a method that predicts a fixed number of depth maps. Ablation studies show that raw-depth supervision reduces the second-layer error on unseen real objects by 20%.

---


### 147. [GLDNet: Lightweight Thermal Image Super-Resolution via Efficient Global-Local Decoupled Modeling](https://arxiv.org/abs/2612.32323)

**<font color=#1a73e8>作者：</font>** Chongcong Jiang, Hong Wu  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Thermal image super-resolution (TISR) aims to recover spatial details from the inherently low-resolution outputs of thermal cameras. However, achieving high reconstruction quality under limited computational resources remains challenging, particularly for applications requiring efficient inference. To address this challenge, we propose the Global-Local Decoupled Network (GLDNet), a lightweight deep-learning architecture for TISR that explicitly decouples global and local feature modeling and assigns an efficient operator to each. Specifically, each GLD block consists of a Global-Local Modeling (GLM) module and a Multi-Kernel Gated Refinement (MKGR) module. The GLM module decomposes feature maps into low- and high-frequency components using the Discrete Cosine Transform (DCT). We introduce an Adaptive Cosine Neural Operator (ACNO), which adapts the Adaptive Fourier Neural Operator (AFNO) by replacing the Fourier transform with the DCT. ACNO performs spectral-domain global modeling on the low-frequency component, while lightweight depthwise convolution refines local details in the high-frequency component. The MKGR module employs multi-kernel gating to selectively enhance salient thermal features while suppressing less informative responses. By stacking multiple GLD blocks within a residual framework, GLDNet provides an effective and computationally efficient architecture for TISR. Extensive experiments on standard TISR benchmarks demonstrate that GLDNet achieves state-of-the-art reconstruction performance among representative lightweight methods, offering a favorable trade-off between reconstruction accuracy and computational cost. These results highlight its potential as an efficient super-resolution solution for resource-constrained thermal imaging applications. The source code is available at this https URL.

---


### 148. [ClearNet: Degradation-Aware Normalization for Efficient All-in-One Image Restoration](https://arxiv.org/abs/2612.32336)

**<font color=#1a73e8>作者：</font>** Abhinav Kumar, Aditya Chauhan, Laabhanvi Jain  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> All-in-one image restoration aims to handle multiple degradation types within a single model, but state-of-the-art methods often rely on large, externally pretrained models (e.g., CLIP, SAM) that inflate the parameter count and memory footprint. We propose ClearNet, a lightweight network that requires no externally pretrained components and achieves competitive performance. ClearNet introduces Degradation-Aware Normalization (DAN), which replaces standard layer normalization with a spatially adaptive scale, derived from a learnable task-conditioned scale bank and a self-estimated per-pixel, per-channel degradation map generated by a Degradation Estimation Module (DEM). Built on a Restormer backbone, ClearNet adds only ~1% more parameters (26.4M vs. 26.1M). On the five-task all-in-one benchmark (dehazing, deraining, denoising, deblurring, low-light enhancement), ClearNet achieves an average PSNR of 30.42 dB in the implicit setting (degradation type inferred from the input by a classifier), outperforming PromptIR by 1.27 dB, and 30.56 dB in the explicit setting (ground-truth degradation type supplied directly), closely matching the CLIP-driven explicit method DFPIR (30.64 dB) while using roughly 3.6x fewer total parameters and about half the peak inference memory (with CLIP). Our results show that conditioning the normalization layer on degradation type and region is an effective, low-overhead paradigm for multi-degradation restoration.

---


### 149. [Optimal Sample Complexity for Streaming Entropy Estimation](https://arxiv.org/abs/2612.32352)

**<font color=#1a73e8>作者：</font>** Zicheng Lyu, Zengfeng Huang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We study streaming estimation of Shannon entropy from independent samples on a known $k$-symbol alphabet. At fixed small error $\varepsilon$, previous estimators used $O_\varepsilon(k)$ samples and $O(\log(k/\varepsilon))$ bits (Acharya et al., 2019, and Aliakbarpour et al., 2022). With $S\ge C_0\log(k/\varepsilon)$ bits of working memory, the optimal sample complexity for additive error $\varepsilon$ and success probability at least $2/3$ is $\Theta(\frac{(1+\log k)^2+k/(S+1)}{\varepsilon^2}+\frac{k}{\varepsilon[1+\log\min\{S+1,k\}]})$. Here $k\ge2$, $0<\varepsilon\le1/48$, and the constants are absolute. At fixed small $\varepsilon$, the sharp rate with logarithmic memory is $\Theta_\varepsilon(k/\log\log k)$, disproving the linear lower bound conjectured by Aliakbarpour et al. (2022). Attaining the unrestricted rate $\Theta_\varepsilon(k/\log k)$ (Valiant and Valiant, 2011, and Wu and Yang, 2016) requires polynomially many bits, answering a question of Acharya et al. (2019). Our estimator extrapolates from counts of distinct symbols in short prefixes to estimate the contribution of rare symbols. For the rare-symbol lower bound, we match moments to make short streams identical in law and bound the information an $S$-bit state can retain over longer streams.

---


### 150. [CLV-ID: Cross-Lingual Verification for Detecting AI-Generated Text Forgeries in Multilingual Identity Documents](https://arxiv.org/abs/2612.32357)

**<font color=#1a73e8>作者：</font>** Gourab Das, Pavan Kumar C, Raghavendra Ramachandra  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> AI-generated text forgery in identity documents is increasingly difficult to detect because modern generative models can alter text while preserving visual appearance. As a result, pixel-level forensic methods often fail when manipulated text remains visually coherent. This paper presents CLV-ID, a training-free semantic verification framework for multilingual identity documents that checks whether identity fields printed in different scripts remain cross-lingually consistent. CLV-ID combines confidence-aware OCR, controlled phonetic transliteration of the local script, and full-string comparison with the printed English field. Experiments on the multilingual subset of the FantasyID dataset (923 samples) show that CLV-ID achieves 98.37% accuracy, 98.20% recall, and 1.49% HTER. It consistently outperforms representative pixel-based forensic baselines, including TruFor, MMFusion, and FatFormer, under diffusion-based text attacks. CLV-ID applies to documents with redundant cross-script name fields and does not detect symmetric manipulations that alter both scripts consistently. Within this scope, semantic consistency is an effective forensic signal, and CLV-ID serves as a complementary layer in a multi-factor document authentication pipeline rather than replacing pixel-level forensics.

---


> [!TIP]
> 当前位于：**101-150**（第 3/14 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | **101-150** | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-600](./part-12.md) | [601-650](./part-13.md) | [651-655](./part-14.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
