# 📦 其他研究 | 2026年12月22日

> 本类共 **288** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**1-50**（第 1/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：**1-50** | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-288](./part-06.md)

---

### 1. [Reinforcement Learning for Adaptive Dispatch Timing and Order Consolidation in Drone Delivery Fleets](https://arxiv.org/abs/2612.29461)

**<font color=#1a73e8>作者：</font>** Ibrahim Althamary, Yunes Alqudsi, Talal Alkharobi 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Immediate dispatch can shorten delivery times but limit opportunities to consolidate orders. We model dispatch as a partially observed, event-driven semi-Markov decision process. For each available drone, a hierarchical attention policy chooses whether to wait or dispatch and then selects a wait duration or a feasible trip. A safeguard disables waiting if a trip is feasible and either the backlog is large or deadline slack is low. During training, we replay all allowed actions at each sampled decision using identical future orders. We simulated 4 DJI Matrice 600 Pro drones in three districts of Dammam, Saudi Arabia. We calibrated the energy model to two published hover durations and derived 8 weather classes from airport observations. Episode cost combines energy use, delivery time, lateness, and unfinished orders. Across 300 paired test episodes per arrival rate and 5 training seeds, mean cost was 0.026 to 0.125 lower for the learned policy than for 5-minute batching and two tuned rules. All nine comparisons favored the learned policy under the Bonferroni-adjusted decision rule. All methods delivered every order in the core tests. At 0.5 orders/min, the learned policy used 5.2 Wh more per order than the threshold rule but reduced mean delivery time by 4.4 min. Removing the option to wait increased cost most at this rate. At 1.5 orders/min, we detected no cost difference when we removed that option. Rolling OR-Tools used less energy per order than the learned policy but had a higher mean episode cost at each core rate.

---


### 2. [When Earlier Updates Change Later Ones: Interactions Among Stored Targets in Test-Time Training](https://arxiv.org/abs/2612.29462)

**<font color=#1a73e8>作者：</font>** Haoran Xu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Test-Time Training (TTT) fits fast parameters to token targets. We ask when the fast state is additive in the targets and when earlier targets alter later writes. With keys, step sizes, and query held fixed, the state is additive at every step size when the fast model's output is linear in its parameters. Otherwise an earlier update can move the parameters to where the later write differs: the leading effect contracts the later output's parameter Hessian with the earlier write and the gradient of the queried output, so a nonzero Hessian permits an interaction without guaranteeing one. A nonlinear readout mixes targets even when every update is computed independently; mixed-target coefficients of the fast state exclude this readout mixing at every step size, and the forward-minus-reversed difference of the two-write mixed-target output coefficient cancels the readout term at leading order. An interaction among $r$ targets cannot appear before order $\eta^r$, although its leading coefficient may vanish; we give that coefficient for every ordering of $r$ near-identity writes. A two-factor fast model is solved exactly: interactions generically reach its function at every order, and their strength and visibility follow closed-form laws. Even-order coefficients depend on the initial factors only through the initial predictor; odd-order coefficients depend on them only through the initial tangent kernel, which the initial predictor does not determine. In the official pretrained 125M and 350M TTT-MLP checkpoints, controlled layer-level probes find mixed-target fast-state coefficients with small-step slopes close to the earliest orders the theory permits, absent under independent updates, and order sensitivity that reaches the layer output. Fast-state reset and transplant show that a fine-tuned checkpoint's two-step behavior depends on the state written during reading.

---


### 3. [DownViT: A CRPS-Based Alternative to Generative Models for Climate Precipitation Downscaling](https://arxiv.org/abs/2612.29482)

**<font color=#1a73e8>作者：</font>** Carlota García-Fernández, Jose González-Abad, Jorge Baño-Medina 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Generative deep learning methods have recently shown promising results in precipitation downscaling, particularly in their ability to reproduce extremes and fine-scale spatial structures. However, these methods typically require extensive hyperparameter optimization and substantial computational resources. We propose DownViT, a simple CRPS-based ensemble extension of a Vision Transformer that injects stochasticity by concatenating noise across different layers of the architecture, thereby transforming a deterministic downscaling architecture into an ensemble generator. Ensemble members are obtained from independent forward passes, avoiding the iterative inference required by methods such as diffusion models. To enhance spatial consistency, we adopt an augmented CRPS loss function combining grid-box and spectral terms through a weighting factor. Comparisons with state-of-the-art downscaling models from the CORDEX-ML-Bench show that DownViT reliably reproduces precipitation extremes, preserves spatial coherence across precipitation regimes, and achieves performance comparable to that of more complex generative approaches. Furthermore, the architecture scales naturally with model size and supports multivariable extensions, providing a computationally efficient and extensible framework for probabilistic precipitation downscaling.

---


### 4. [Validating Child Facial Valence in Classroom Video: Temporal Pooling and Interpretable Features](https://arxiv.org/abs/2612.29485)

**<font color=#1a73e8>作者：</font>** Tobias Hallmen, Jana Spear, Donna Bryce 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Automatic facial affect analysis could enable research on children's reactions to errors to scale from hand-coded samples to entire study programs. We process 10,402 tablet-webcam clips of children aged 8-10 receiving success and error feedback while learning in a digital environment, and validate frozen-backbone facial analysis against 5,243 clips from 518 children whose valence trained raters coded on a five-point scale. Our instrument, a compact fusion of an open-weight face model's expression probabilities and valence with 26 cues operationalizing the raters' own codebook, with its design chosen by nested cross-validation and rated under child-disjoint cross-validation, reaches Pearson's $r=.53$ (CCC $=.45$; concordance correlation coefficient). A baseline using feedback condition alone, which the instrument never sees, reaches $r=.36$; the fusion adds information beyond condition, study and clip duration ($\Delta r=+.167$), remains informative within error clips, and transfers between two studies in both directions ($r=.50$ with the design selected on the source study alone). Temporal pooling matters: a frozen embedding's within-clip standard deviation predicts the ratings better than its clip mean ($\Delta r=+.095$). The codebook cues alone reach $r=.45$, with contributions readable in the raters' own terms. All models are open-weight and run locally on one consumer GPU for privacy protection. Per-frame valence streams extend the human clip-level analysis to trajectories: in both studies and across read-outs, a negative dip marks error feedback, occurring 1.17-1.41 times more often after errors than after success. The pipeline thus approximates the program's human coding at scale and enables computing trajectory indices across the whole program, including studies without human coding.

---


### 5. [Web2LongTraj: Scaling Long-Horizon Agent Trajectories from Natural Web Corpora for Mid-Training](https://arxiv.org/abs/2612.29491)

**<font color=#1a73e8>作者：</font>** Weize Liu, Yunhao Wang, Zongxia Li 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Long-horizon agent trajectories are expensive to obtain because most existing pipelines synthesize them in manually engineered executable environments. We present Web2LongTraj, a corpus-first pipeline that mines natural web corpora for real multi-step problem-solving records and compiles them into source-grounded agent trajectories, with actions and outcomes constrained by the source and observations audited for machine-output form. Screening 317 million web records, Web2LongTraj first yields 1.15 million audited trajectories. We then propose two operators that expand short trajectories into long-horizon supervision along two axes: within-task dependency distance and multi-task composition. AnchorStretch extends dependency distances within a trajectory: it first identifies an early premise and a later step that depends on it, then inserts topically similar audited episodes between them. ArtifactStitch composes multi-task sessions by walking a graph that connects trajectories through shared artifacts and compatible working contexts. By expanding the 1.90B-token audited pool, the two operators generate 10.6B long-horizon trajectory tokens, more than a fivefold expansion without building new task environments. Mid-training Olmo-3-7B and Olmo-3-32B on Web2LongTraj yields consistent gains over equal-budget baselines on tool calling, multi-step interaction, long-horizon memory, and coding benchmarks under both Instruct and Think post-training recipes, while preserving general capabilities. On Olmo-3-7B, the full Web2LongTraj recipe improves all eight benchmarks by an average of 4.7 points under Instruct SFT and 9.9 points under Think SFT; its five-benchmark general-capability mean also increases by 0.4 and 3.3 points, respectively. These results establish corpus-first trajectory construction as a practical complement to environment-first synthesis for training long-horizon agents.

---


### 6. [FLiTo: Fast High-Fidelity 3D Generation via Image Supervision](https://arxiv.org/abs/2612.29504)

**<font color=#1a73e8>作者：</font>** Dorian Chan, Niki Nezakati, Muhammed Kocabas 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recent advances in latent 3D generative modeling have enabled high-quality 3D content generation from images. However, state-of-the-art models typically require many generation steps, resulting in substantial inference cost and limiting their use in interactive applications. While distillation can reduce the number of sampling steps, generation quality degrades significantly in the few-step regime, particularly for single-step generation. In this work, we study how 2D supervision can be effectively incorporated to improve single- and few-step latent 3D generation. We derive a variational objective that naturally unifies conditioning-image reconstruction with distribution matching against a teacher 3D generator. Building on this formulation, we incorporate complementary forms of 2D supervision, including feature-distribution matching, semantic consistency, and human preference. Through extensive ablations, we analyze the contribution of each supervision signal and show that 2D supervision is particularly effective in the challenging single-step regime. Our final single-step generator achieves state-of-the-art speed and generation quality among single-step 3D generators, reducing FID by 47% over the strongest baseline while running in 67.5 ms on an NVIDIA B200 GPU and 2.4 seconds on a MacBook Pro with M5 Max.

---


### 7. [InstantGS: Redesigning 3D Gaussian Splatting for Subsecond Training](https://arxiv.org/abs/2612.29510)

**<font color=#1a73e8>作者：</font>** Jongyoon Kim, Jungdam Won  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> 3D Gaussian Splatting (3DGS) renders photorealistic scenes in real time, yet per-scene training remains a bottleneck for interactive reconstruction. We present InstantGS, a system that enables subsecond training without pretrained reconstruction models through a coordinated redesign of 3DGS optimization and GPU execution. We introduce evidence-guided density control, which selectively creates and prunes Gaussians using statistics accumulated during training, reducing the number of Gaussians rendered and updated without additional rendering. Complementary systems optimizations reduce synchronization, memory traffic, and redundant computation throughout the training pipeline, while efficient multi-view rasterization enables larger batches and fewer optimization iterations. On a single RTX 5090 GPU, our method achieves average training times of 0.31-0.60 seconds across three standard benchmarks, providing a 960-2900$\times$ speedup over the original 3DGS and 49-66$\times$ over LiteGS at comparable rendering quality. InstantGS also accelerates online reconstruction of static scenes and enables real-time streaming 4D reconstruction of dynamic scenes.

---


### 8. [Post-training World Models for Control](https://arxiv.org/abs/2612.29520)

**<font color=#1a73e8>作者：</font>** Francesco Capuano, Tanish Baranwal, James Harvey 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> The premise of Joint Embedding Predictive Architecture World Models (JEPA WMs) is to enable planning by predicting dynamics in latent space. Yet JEPA WMs are never trained for planning itself, so prior works focusing on downstream performance rely on hand-engineered modifications deemed useful for control, such as using expert demonstrations, auxiliary loss terms, or more sophisticated planners. In contrast, we present a recipe to directly train WMs for planning: first, learn environmental dynamics from offline data via a standard JEPA objective; then, post-train for downstream performance using zeroth-order optimization. On new, challenging control tasks, post-training raises the average success rate across four simulated environments from 67\% to 88\% under the reference planning budget, and from 28\% to 55\% under \(30\times\) more restricted planning. In both settings, post-trained WMs outperform many methods that rely on hand-engineered heuristics: a Bitter Lesson for training world models for control.

---


### 9. [FlowState: Task-Specific Geometric State for Frugal Optical Flow](https://arxiv.org/abs/2612.29546)

**<font color=#1a73e8>作者：</font>** Naitri Rajyaguru, Joshua Au, Yiqian Li 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Accurate optical flow estimation remains challenging on resource-constrained devices, where memory and computation are limited. We introduce FlowState, a compact optical flow model in which the estimated motion itself serves as the memory that guides subsequent refinement. Rather than carrying large feature maps between updates, FlowState retains only the current displacement and uses it to dynamically retrieve correspondence information around the predicted motion. This enables accurate iterative refinement with far fewer computational resources. Across six decoder families, removing learned recurrent history reduces carried-state storage by 33--65$\times$, with little accuracy change in most cases. We further show that this compact refinement design transfers to five existing architectures, reducing parameters and computation by up to 67.8\% and 70.2\%, respectively. FlowState achieves competitive Sintel accuracy with only 0.369M parameters and reduces peak GPU memory by more than 7$\times$ at $1088\times1920$ relative to the compared baselines. We also evaluate it on embedded processors and neural accelerators. Together, these results show that task-specific geometric state can support compact, transferable optical flow.

---


### 10. [ActionMeshV2: Self-Supervised 3D Shape Factorization for Long 4D Generation](https://arxiv.org/abs/2612.29558)

**<font color=#1a73e8>作者：</font>** Remy Sabathier, David Novotny, Niloy J. Mitra 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Animating a 3D asset should change how it moves, not what it is. Yet recent feed-forward video-to-4D methods either regenerate the 3D latent of the asset at every frame, which is costly and lets its shape degrade, or only generate motion specific to mesh vertices or 3D Gaussians. We introduce ActionMeshV2, which animates a given 3D asset to follow the motion of a video, by building on generic VecSet latents of pretrained 3D generators. Our key insight is to factorize this 3D latent into a fixed identity, describing the shape of the asset, and a compact pose, given by a sparse set of explicit deformation nodes on its surface. Specifically, a learned decoupler extracts an identity from the latent, and, its counterpart, the coupler combines it with the nodes of any new pose to recover the latent of the animated asset. Animation thus reduces to generating pose sequences, with a motion diffusion model conditioned on the video and on the identity extracted once from the reference. This motion space is compact, with only 128 nodes per frame instead of thousands of latent tokens, and representation-agnostic, so that a single motion diffusion model animates both meshes and 3D Gaussians. Moreover, since the identity is never generated, it cannot drift, even on long sequences. On ActionBench, ActionMeshV2 outperforms prior work for both representations while being 11x faster than ActionMesh end to end, and improves over it by up to 23% on long sequences.

---


### 11. [SNARKUNSAT: Verifiable UNSAT at Scale](https://arxiv.org/abs/2612.29563)

**<font color=#1a73e8>作者：</font>** Ashwin Karthikeyan, Kuldeep S. Meel, Anwar Hithnawi  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> As AI-generated code enters production and safety-critical software grows increasingly complex, formal verification is becoming essential for establishing software correctness and security. A broad class of verification tasks reduces to Boolean unsatisfiability (UNSAT), for which solver-generated witnesses enable independent validation of solver verdicts. However, these witnesses can grow to tens of gigabytes within an hour of solving, and disclosing either the formula or the witness may expose sensitive implementation details of proprietary software. zk-SNARKs offer a promising approach to addressing both challenges simultaneously. However, existing approaches incur prohibitive computational and memory overhead due to their witness representations and shift the trust burden from the solver to an unverified implementation of a cryptographic proof system. We present SnarkUnsat, a SNARK for UNSAT, and its zero-knowledge counterpart, zk-SnarkUnsat. Our constraint system efficiently checks solver-produced witnesses by eliminating two major sources of overhead in prior approaches: padding every clause to the maximum clause width and materializing intermediate inference steps in the witness. As a result, the execution trace scales with the number of literal occurrences in the witness, rather than its padded and unfolded representation. To handle large witnesses within bounded memory, we partition the execution trace into shards, each provable within a configurable memory budget. The resulting shard certificates can either be recursively aggregated into a single succinct argument or verified directly by a Lean-implemented verifier with end-to-end machine-checked soundness, from parsing the formula to establishing UNSAT. On the SAT Competition 2025 benchmarks, SnarkUnsat and recursively aggregated zk-SnarkUnsat each certify all 148 solver-produced witnesses, whereas prior work certifies only 19.

---


### 12. [MultiProbe: A family-centric multi-role active probing approach for IoT C2 server detection](https://arxiv.org/abs/2612.29582)

**<font color=#1a73e8>作者：</font>** S M Maksudul Alam, Mohammad Jaminur Islam, Zhaowei Tan 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> C2 servers are the operational core of botnets, and detecting them is critical in safeguarding the IoT ecosystem, where resource limitations preclude robust defenses. The challenge is that botnet families exhibit wildly variable behaviors, and one size does not fit all. As a result, many families cannot be detected effectively by existing probing approaches, which rely solely on the communication between a C2 server and its bot (bot-to-C2 communication). Our key insight is that C2 servers exhibit other operational roles and functions, such as serving their administrators. Operationalizing this insight, we develop MultiProbe, an active probing approach that can detect C2 servers of a plurality of malware families effectively. Our key innovations are threefold. First, we introduce four novel C2 probing techniques that leverage four distinct operational roles, going beyond the widely-used bot-to-C2 communication function. Second, we develop a systematic method to combine our detection techniques to create a family-optimized MultiProbe approach. Third, we develop an end-to-end automated pipeline that collects malware binaries and extracts their probing information, which provides a continuous collection and finetuning capability for informing any active probing approach. We collect and use 10,190 recent IoT malware binaries across eight families, with 1,202 distinct C2 servers, and 10,500 benign servers. Our MultiProbe approach outperforms baseline methods substantially. First, our approach can identify at least 90% of the C2 servers of two families that prior methods miss completely. Second, our approach detects C2 servers with 88% recall (with 98% precision) compared to 31% recall of the closest baseline. Finally, we deploy MultiProbe in a case study on 4.2M IP:port pairs, and we detect 1,067 live C2 servers, including 175 not reported in popular threat intelligence feeds.

---


### 13. [Learning from Model Failures Distilled as Executable Visual Programs](https://arxiv.org/abs/2612.29583)

**<font color=#1a73e8>作者：</font>** Pulkit Bansal, Vivek Srivastava, Shirish Karande  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Text-to-image (T2I) models can often satisfy a generation requirement on some inputs while failing on closely related ones, suggesting that useful capabilities may already be present but are expressed inconsistently. Preference-based alignment provides a natural mechanism for reinforcing desired generations and discouraging undesirable ones. However, its effectiveness depends not only on how preferences are optimized, but also on the informativeness of the preferred--rejected contrast. We introduce Failure-Guided Preference Supervision (F-GPS), a framework that constructs preference supervision from failures observed in the target T2I model. Rather than treating failures only as diagnostic signals, F-GPS distills recurring failure patterns into reusable programs: it atomizes coarse failure instances into fine-grained visual factors, aggregates and filters them into reusable atomic visual cues, and operationalizes these cues as parameterized failure programs. Randomly sampled compositions of these programs are then applied to editable preferred examples to construct rejected examples with targeted deviations, yielding informative preference contrasts. We study F-GPS on image composition and visual text rendering, two settings exhibiting distinct forms and granularities of generation failure. Across multiple T2I backbones and preference-optimization objectives, F-GPS improves downstream alignment, with gains of up to 6.6 pp for image composition and 10.4 pp for visual text rendering over SFT. These results suggest that failure patterns observed in the target model can provide targeted supervision for preference-based T2I alignment.

---


### 14. [Generative Prompting with Diffusion for Recurring-Domain Continual Adaptation](https://arxiv.org/abs/2612.29596)

**<font color=#1a73e8>作者：</font>** Ziqiang Wang, Li Gu, Zhixiang Chi 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Continual Test-time Adaptation (TTA) addresses sequential out-of-distribution scenarios with unlabeled data but overlooks long-term and recurring in-distribution aspects of the real world. Therefore, we introduce Lifelong Continual Adaptation, which enables models to efficiently retrieve domain-specific knowledge when encountering in-distribution data streams with sequential and recurring domains. We found that optimization-based Continual TTA methods underperform on the proposed problem due to two major pitfalls: 1) these methods exhibit instability when adapting to long-term recurring domains due to error accumulation from unsupervised parameter updates; 2) updating the model's parameters is expensive and impractical for resource-constrained devices. To address these challenges, we propose a diffusion-based prompt generation method (DiffPrompt). Specifically, instead of continually optimizing the foundation model, we generate domain-specific prompts to adapt its frozen knowledge towards that domain. We use a conditional diffusion model to learn a prompt-space distribution for various domains. During testing, the diffusion model generates prompts for the current domain conditioned on the incoming batch of data, facilitating the continual adaptation of the foundation model. Our experiments demonstrate that DiffPrompt enables stable and efficient deployment in practical scenarios involving sequential and recurring domains.

---


### 15. [SliceGaussian: A Two-Phase Gaussian Optimisation Framework for Slice-Based Volumetric Reconstruction in Electron Microscopy](https://arxiv.org/abs/2612.29604)

**<font color=#1a73e8>作者：</font>** Armin Sheibanifard, Hongchuan Yu, Zongcai Ruan  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Gaussian representations can provide explicit, continuous models of volumetric data, but their reconstruction quality depends on where primitives are placed and how their capacity is oriented. We present SliceGaussian, a two-phase framework that estimates an initial anisotropic Gaussian population from multiscale volumetric frequency and 3D structure before optimisation. Directional scale-to-wavelength violations guide subdivision over each Gaussian's support; continuous parameters are then optimised with a fixed population within each cycle, with explicit re-estimation between cycles. On three serial-section electron-microscopy volumes from CREMI (Circuit Reconstruction from Electron Microscopy Images, a MICCAI 2016 challenge), SliceGaussian reaches 39.05, 37.29, and 39.64 dB PSNR using 0.47-0.67 million Gaussians. At matched counts, it exceeds the strongest competing Gaussian baseline by 1.53-3.23 dB. Component analyses show that structure-guided orientation and per-axis anisotropic subdivision account for most of the improvement, while frequency matching adds a further consistent gain. The complete method fits each CREMI volume in 145-147 s in our setup. Tests on noisier volumes reveal an important limitation: noise can be mistaken for fine structure, prompting excess subdivision and reducing fidelity to the underlying signal. SliceGaussian therefore offers a content-guided Gaussian representation rather than a general-purpose volume compressor, and noise-aware population estimation remains an important direction for future work.

---


### 16. [Action-coordinate world models for precise control from offline data](https://arxiv.org/abs/2612.29612)

**<font color=#1a73e8>作者：</font>** Tobias Schmähling, Edgar Wolf, Tobias Windisch  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> World models are trained to predict and then used to plan. Where the task demands precision, the two objectives come apart: a model that fits its observations can still leave the planner without a route to the target. We study tasks in which objects have to be placed precisely to maximize a signal, although their positions are never observed directly and a context both displaces them and distorts every movement. For them, we introduce action-coordinates, latent representations in which actions act linearly and the target sits at the origin, and build a world model architecture on top of them that moves structure from the planner into the representation. Our theory gives conditions under which action-coordinates exist, the structure they impose, and when they can be learned from high-dimensional observations, together with a closed-form policy and conditions under which it is optimal. On challenging benchmarks of high-fidelity, visually observed tasks, action-coordinate world models outperform planner-based and gradient-based world models and confirm the assumptions of our theory.

---


### 17. [Selecting Weight Decay Parameters in a Single Pass](https://arxiv.org/abs/2612.29615)

**<font color=#1a73e8>作者：</font>** Camille Castera, Yann Traonmilin, Jean-François Aujol  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We propose an algorithm that selects the parameter of Tikhonov regularization, or weight decay, in a single pass of gradient descent, instead of solving the regularized problem for many values. Taking inspiration from Morozov's discrepancy principle, we fix a threshold on the sub-optimality of the loss and look for the largest regularization parameter that satisfies it, alternately updating the model and the regularization parameters. We prove linear convergence to the optimal parameter for least squares, and show empirically that the method extends to general losses and mini-batch approximations. In machine learning, it efficiently matches a costly grid-searched weight decay and accelerates grokking without tuning.

---


### 18. [MOSAIC: Mode-Aware Prototypical NeuroSymbolic AI for Concept Learning](https://arxiv.org/abs/2612.29621)

**<font color=#1a73e8>作者：</font>** Luca Andolfi, Lolézio Viora Marquet, Eleonora Giunchiglia  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> NeuroSymbolic (NeSy) predictors need disentangled concepts to generalise robustly, yet under knowledge supervision alone they are prone to reasoning shortcuts (RSs): concept mappings that satisfy the knowledge with unintended semantics. Prototypical NeSy predictors mitigate RSs with minimal concept annotations, but ground each concept with a single prototype, which is limiting when a concept has several realisations, or modes, unknown a priori. We formalise a NeSy data-generation process with multiple latent modes per concept and propose Mode-Aware PrOtotypical NeuroSymbolic AI for Concept Learning (MOSAIC), which discovers anonymous modes from concept-level annotations alone using infinite mixtures and couples them with any NeSy reasoner. We derive its embedding update and prove that optimal mode-aware predictors ground the concepts and recover their modes up to a permutation, that query-to-prototype distances identify these predictors up to Euclidean transformations, and that mode-blind predictors instead remain mode-entangled even under full concept supervision. Empirically, MOSAIC improves concept grounding over existing RS mitigation strategies on the new Omniglot-EvenOdd benchmark and on the real-world, high-stakes autonomous driving BDD-OIA task.

---


### 19. [GMAtari: An Atari Benchmark With Standardized Interface and Evaluation](https://arxiv.org/abs/2612.29626)

**<font color=#1a73e8>作者：</font>** Shibhansh Dohare, Gloria Kennickell, Rex Asabor 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> The Arcade Learning Environment (ALE) is a canonical environment for reinforcement learning research, with substantial work centered on 400k- and 200M-frame regimes. However, published results are often not directly comparable due to differences in environment configuration, training protocols, and statistical analysis. We introduce GMAtari, a benchmark designed to accelerate the development and reliable evaluation of algorithms that learn from a single stream of experience. We invert the conventional agent-environment relationship by introducing a standardized interface where the benchmark harness calls the agent and drives environment interaction. The harness is implemented in a single file with minimal software dependencies and ensures consistent environment interaction, logging, and scoring across agent implementations. We define single-game performance as the average reward per minute during learning, without separate testing phases. We aggregate performance across 32 Atari games using the geometric mean (GM), which weights proportional improvements equally across games and makes human normalization unnecessary. We compare six open-source reinforcement learning agents at 400k and 2M frames. We also show that, in our experiments, statistically reliable confidence intervals can often be obtained with as few as four independent runs per game. The benchmark is available at this https URL .

---


### 20. [DyaGes: A Unified Model for Simultaneous Dyadic Gesture Generation](https://arxiv.org/abs/2612.29636)

**<font color=#1a73e8>作者：</font>** Lanmiao Liu, Esam Ghaleb, Aslı Özyürek 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Dyadic gesture generation requires jointly synthesizing the motions of two interlocutors while preserving individual motion characteristics and conversational coordination. Although existing speech-driven gesture synthesis methods have achieved realistic single-person motion, many dyadic approaches focus on predicting one participant's motion rather than generating both motion streams together. To address this limitation, we propose DyaGes, a unified two-stage framework that jointly generates coordinated gestures for both interlocutors from conversational audio and their respective style motion references. In the first stage, we independently train two residual vector quantized variational autoencoders (RVQ-VAEs) to learn separate representations of holistic hand-body motion for both interlocutors. In the second stage, a shared dyadic Transformer jointly predicts both motion streams within their respective latent spaces. An interaction-aware fusion module integrates complementary interlocutor-ordered acoustic contexts through successive cross-attention operations to model evolving conversational dependencies. Furthermore, a depth-wise autoregressive RVQ generation mechanism models dependencies across residual quantization levels to progressively refine fine-grained hand-body motion representations while predicting temporal positions within each level in parallel. Differentiable codebook expectations construct continuous motion latents, which are decoded into both interlocutors' motion streams through their corresponding frozen decoders. Extensive experiments and a user study demonstrate that DyaGes outperforms state-of-the-art methods on the Seamless Interaction dataset.

---


### 21. [Data Efficient Image Synthesis For InfraRed Target Recognition via PCA Back-Projection](https://arxiv.org/abs/2612.29642)

**<font color=#1a73e8>作者：</font>** Surendar Devasundaram, Thierry Fournel, Vijayakumar Bhagavatula 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Automatic detection and recognition of ground targets is needed in many geo-sensing applications for obtaining actionable information from geo-spatial data. Infra-red (IR) imagery is of particular interest for night time observations, but automatic target recognition (ATR) classifiers are often hampered by the scarcity of labeled IR data. Although recent methods have relied on visible-to-infrared translation or large pretrained generative priors, such approaches are not well suited for settings in which only a small set of observations is available for training. To address image synthesis in data-limited conditions, we demonstrate that realistic new images can be produced by mapping noise into images via iterative back-projections (IBP) in the principal component analysis (PCA) domain. PCA features provide a compact low dimensional representation, thereby eliminating the need for an encoder network. The IBP technique enables the decoder to learn a step-wise trajectory between the noise and image distributions along the PCA manifold. Specifically, noise is initialized as a Gaussian distribution using mean and covariance of the PCA features. At each step, the generated image is projected back into the same PCA space and is iteratively refined to form a realistic image. Our goal is to generate additional IR images that can be used along with the available real data to train the classifier. We evaluate the proposed approach using a publicly available dataset of medium-wave (MW) IR images of targets and compare the results against conventional data augmentation techniques and diffusion-based methods for image synthesis. We show that the synthetic images generated by the proposed method substantially improved classifier performance in all cases, while achieving approximately $260\times$ higher generation throughput using $2.45\times$ fewer parameters than the evaluated diffusion baselines.

---


### 22. [Latent Diffusion for Large-Scale 3D Neuro-Oncologic MRI Synthesis](https://arxiv.org/abs/2612.29647)

**<font color=#1a73e8>作者：</font>** Austin A. Barr, Anthony J. Winder, Brij S. Karmur 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Limited access to well-curated, large-scale brain magnetic resonance imaging (MRI) data remains a barrier to neuroimaging research. We present two synthetic 3D T1-weighted contrast-enhanced brain MRI datasets derived from publicly available brain metastasis and glioma cohorts. Source images were quality screened, partitioned at the patient level, and standardized to 192 x 192 x 192 voxels at 1-mm isotropic spacing. Independent, dataset-specific latent diffusion pipelines were trained, and full 1,000-step denoising diffusion probabilistic model sampling was used to generate 10,000 synthetic volumes per cohort. Privacy screening involved exact identity testing and pairwise real-synthetic image comparisons, with no evidence of exact or near-exact reproduction of individual training images. This work highlights the potential of synthetic generation to augment available neuro-oncologic imaging data and provides resources for machine-learning development and benchmarking.

---


### 23. [Agent-based transport model of Switzerland: A fully automated pipeline based on eqasim and MATSim](https://arxiv.org/abs/2612.29648)

**<font color=#1a73e8>作者：</font>** Abdelkader Dib, Aurore Sallard, Milos Balac  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> In this paper, we present a new open source adaptation of the eqasim pipeline for Switzerland, enabling the generation of a synthetic population and corresponding travel demand, its integration with MATSim, and subsequent calibration procedures to ensure a multi criteria goodness of fit. Building on an earlier implementation, we introduce several major improvements across all stages of the pipeline, including the incorporation of new data sources, enhanced modeling approaches, improved accuracy, forecasting capabilities, and automated calibration.
In subsequent steps, the developed methodology will be applied to build region specific agent based transport models for Switzerland in collaboration with cantonal authorities, public transport operators, and cities, thereby directly linking state of the art methods with practical planning needs.

---


### 24. [Characterizing Constructive Causal Abstraction via Intervention Composition](https://arxiv.org/abs/2612.29649)

**<font color=#1a73e8>作者：</font>** Shunxing Fan, Jiji Zhang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Causal abstraction relates causal models across levels of description. Constructive abstractions are widely used and provide useful structural properties. Beckers and Halpern conjectured that strong $\tau$-abstraction would imply constructivity under minor technical conditions. Existing positive results concern linear structural causal models under additional assumptions. We address the general case. First, a fixed edgeless low-level model admits strong abstractions with arbitrary high-level DAGs, even with analytic mechanisms, independent full-support noise, and a full-rank abstraction mapping. Second, for strong $\tau$-abstractions, preservation of intervention composition on the full canonical domain is sufficient for constructivity. This condition is stronger than constructivity of the mapping: natural aggregations admit canonical interventions that violate composition preservation. Such interventions also cause failures in published abstraction results. We restrict the low-level domain while preserving every realizable high-level intervention. For a surjective mapping with full high-level intervention coverage, composition preservation on either restricted domain is then equivalent to constructivity. Finally, a controlled nonlinear learning experiment uses composition constraints to improve prediction over unregularized learning when input correlations change.

---


### 25. [Division-Free Resultants, All-Density Modular Subset-Sum, and Algebraic Syzygies on Elliptic Curves](https://arxiv.org/abs/2612.29654)

**<font color=#1a73e8>作者：</font>** T.J. Barton  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Using invariant-gated multi-model discovery paired with bare-kernel Lean 4.37.0 verification (11 standalone zero-import modules, 2,032 machine-checked theorems), we establish six results across symbolic computation, subset-sum algorithms, elliptic-curve summation ideals, integer straight-line programs, and combinatorics on words: (1) Division-free resultant circuits over arbitrary commutative rings computing the monic cubic resultant $\mathrm{Res}_{3,3}$ in 12 generic multiplications (down from 15 via Bezoutian expansion and 65 via Sylvester determinants, with an $\mathbb{F}_2$-optimal 5-product bilinear stage), $\mathrm{Res}_{3,2}$ in 6, $\mathrm{Res}_{4,3}$ in 15, the symmetric $4 \times 4$ determinant in 22, and non-native elliptic-curve zero-knowledge witness tables in 219 columns ($3.73\times$ down from 817). (2) A depth-3 eight-arm cyclic-arc Voronoi join solving modular subset-sum in certified time $< 2^{0.339998 n} < 2^{0.3400 n}$ and space $< 2^{0.2500 n}$ across all densities $\rho = n / \log_2 p \in (0, \infty)$. (3) Syzygy structure for Semaev summation polynomials on $E_7 : y^2 = x^3 + 7$, including Kronecker rank $5 \cdot 3^{m-1}$, an 18-term self-isotropic quartic dropping $f_6(3 \mid 3)$ to rank $68 < 70$, right-way 3-SAT and modular subset-sum reductions into arbitrary-point zero-sum ideals, and $84.26\text{ KiB}$ evaluation of degree-$2^{35}$ doubling-orbit polynomials. (4) Torsion-layer Hilbert polynomials through depth 5 ($1024 d - 10260$ at $d_5^\star = 23$), central trinomial $\mathrm{SL}_3$ pullback spectra, and Cauchy separation rank $2 \cdot 4^m + 4k - 3$. (5) Hasse-binomial stencils proving minimum integer moment-annihilating norms $2 \gcd(M, H^k(2k)!/k!)$ on $H\mathbb{Z} \cup (H\mathbb{Z}+1)$. (6) Extremal endpoints $(W-1)^2$, $W(W-1)$ and step bound $c \ge 2^k - 1$ ($k \ge 4$) for monochromatic dyadic Thue-Morse progressions.

---


### 26. [Physics-Guided Neural Surrogates for Tree-Canopy Electromagnetic Responses in Sub-6 GHz Wireless Ray Tracing](https://arxiv.org/abs/2612.29656)

**<font color=#1a73e8>作者：</font>** Saif Ur Rahman, Rafid Umayer Murshed, Elahe Soltanaghai  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Accurately modeling radio propagation through vegetation is essential for wireless coverage prediction and network planning. However, conventional ray tracers often rely on simplified foliage representations that primarily account for attenuation, overlooking the directional scattering caused by electromagnetic interactions within tree canopies. Detailed electromagnetic simulations can capture these interactions but are computationally prohibitive for large-scale wireless scenes. We present FoliaRT, a reusable neural canopy representation that enables efficient, physics-informed vegetation modeling in site-specific ray tracing. FoliaRT first develops a tractable multiple-scattering model to generate electromagnetic responses across diverse canopy structures and incident wave conditions. Using these responses, we train a morphology-conditioned neural model, the learned canopy portal, that predicts transmission, absorption, and directional scattering without requiring detailed foliage reconstruction. Unlike scene-specific neural wireless models, FoliaRT can be integrated into different 3D environments through conventional ray-tracing frameworks such as SionnaRT. We evaluate FoliaRT against full-wave electromagnetic simulations, held-out canopy states, and real-world wireless measurements. FoliaRT computes a canopy response in a few milliseconds, up to 35,000 times faster than our electromagnetic scattering model. In an end-to-end evaluation using real-world AERPAW UAV measurements, FoliaRT reduces median received-power prediction error by 53%, from 4.2 dB with conventional ITU-R vegetation modeling to 2.0 dB.

---


### 27. [Optimum-Path Forest-Guided Initialization for Dynamic Sparse Restricted Boltzmann Machines](https://arxiv.org/abs/2612.29664)

**<font color=#1a73e8>作者：</font>** João Paulo Papa  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> The performance of sparse Restricted Boltzmann Machines (RBMs) depends not only on the number of active parameters, but also on how visible--hidden connections are initialized and subsequently adapted. We introduce OPF-RigL, which constructs an initial bipartite connectivity mask from regions identified by the Optimum-Path Forest (OPF) and then applies magnitude-based pruning with gradient-informed regrowth. We examine the contribution of this initialization through paired experiments on MNIST, Fashion-MNIST, and EMNIST Balanced, using ten random seeds, 2,000 training examples, and an initial density of 50%. Relative to an equally configured random-initialized RigL baseline, OPF-RigL reduces mean squared reconstruction error by 5.54%, 4.95%, and 4.26%, respectively. A degree-preserving shuffled-mask control isolates the effect of edge placement from that of node degrees: OPF-RigL achieves lower reconstruction mean squared error and binary cross-entropy, as well as higher pseudo-log-likelihood, in all 30 paired seed--dataset comparisons against this control. We further evaluate Network Connectivity Gradients (NCG), a recent sparse-RBM baseline. NCG produces lower reconstruction errors on all three datasets, whereas OPF-RigL attains higher pseudo-log-likelihood on Fashion-MNIST and EMNIST Balanced. In a single-seed MNIST clustering pilot, the OPF partition yields the highest pseudo-log-likelihood when feature relevance is computed on a common nearest-neighbor graph, ahead of DBSCAN, spectral clustering, and K-means. These results show that both the choice of partition and the arrangement of initial connections can affect the performance of sparse RBMs.

---


### 28. [Continuous Select-and-Prune Incremental Learning for Encrypted Traffic Classification in Distributed SDN Networks](https://arxiv.org/abs/2612.29678)

**<font color=#1a73e8>作者：</font>** Son Duong, Hai-Anh Tran, Truong Tran  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Traffic classification plays an indispensable role in Computer Networks and the Internet of Things. As the cybersecurity landscape evolves, a diverse array of encrypted protocols (e.g., HTTPS, GQUIC, and TLS) is becoming increasingly prevalent. Alongside this, the challenge of encrypted traffic classification has garnered renewed attention, fostered by the increasing adoption of Deep Learning (DL) methodologies. Nonetheless, the fast-paced release of new encrypted protocols necessitates frequent retraining of DL models on reformed datasets encompassing encrypted traffic from both known and unknown applications. This requirement can lead to the issues of catastrophic forgetting, particularly when classifying unknown applications. To address this shortcoming, we propose a novel two-stage Incremental Learning (IL) paradigm based on flow-exemplar selection strategy and model pruning, CoSP, to enable continuous model evolution with unknown applications. Extensive experiments on encrypted traffic datasets in a Software-defined networking environment illustrate that our method outperforms other IL approaches, achieving 1.07% and 0.94% improvements in last accuracy and forgetting, respectively.

---


### 29. [RYA: Doubly Oblivious Distributed Data Analytics](https://arxiv.org/abs/2612.29679)

**<font color=#1a73e8>作者：</font>** Xiaoqi Liu, Xiaoguang Wang, Anrin Chakraborti  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Distributed data analytics over large databases is often outsourced to cloud services for scalability. When the cloud provider is untrusted, data analytics tasks are typically executed within trusted execution environments (TEEs) to preserve confidentiality. However, TEEs do not eliminate side-channel leakage, and sensitive information can still be inferred from observable network communication, memory access patterns, and timing behavior.
We present RYA, a framework for oblivious distributed data analytics on TEE-enabled platforms. RYA is built on novel doubly oblivious algorithms that preserve confidentiality against an adversary observing memory access patterns, network communication, and timing behavior. These algorithms are asymptotically optimal, cache efficient, and support thread-level parallelism. We integrate RYA with Apache Spark and evaluate it on a standard TEE platform. RYA scales gracefully to large datasets containing up to 1 billion records and only incurs a 1.3-2.6x overhead compared to an insecure baseline that leaks information through memory access patterns and timing behavior. RYA outperforms the state-of-the-art designs with similar security guarantees with faster computation times and lower communication volumes, while also supporting a richer set of functionalities for non-associative workloads.

---


### 30. [Language Guided Triplet Learning for Personalized Radiation Therapy](https://arxiv.org/abs/2612.29684)

**<font color=#1a73e8>作者：</font>** Zihan Li, Yuhan Wang, Han Liu 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Radiotherapy planning traditionally relies on site-specific models that lack flexibility and require extensive resources for each clinical context. We present Language-Guided Triplet Learning (LGT), a unified framework for multi-site radiotherapy dose prediction and recurrent estimation that integrates user preferences through natural language conditioning. Our framework comprises three interconnected components: a Language Guided Encoder built on MedNext architecture for multimodal feature extraction, a Text Conditioning Decoder incorporating planning text embeddings for 3D dose prediction, and a Response Estimation Head for recurrence prediction after treatment. We introduce a novel training strategy combining symmetric triplet contrastive learning across imaging, dose, and text modalities, weighted reconstruction loss prioritizing high-dose regions, and variance consistency learning with Monte Carlo dropout for uncertainty quantification. To enable comprehensive evaluation, we curate RT-16K, a large-scale multimodal dataset comprising 16,000+ radiotherapy cases across seven cohorts and three cancer sites (head-and-neck, lung, prostate) with diverse treatment modalities. Integrated learning of dose prediction and recurrence estimation demonstrates predicting radiotherapy outcomes before treatment delivery. Extensive experiments demonstrate that LGT outperforms existing site-specific approaches while enabling flexible adaptation to varying user preferences.

---


### 31. [Classifying Protein Crystallization Trial Images Using Subordinate Color Channel](https://arxiv.org/abs/2612.29690)

**<font color=#1a73e8>作者：</font>** Truong X. Tran, Ramazan S. Aygun, Marc L. Pusey  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> This paper presents a new method of segmenting and classifying protein crystallization trial images that were collected using trace fluorescent labeling. Trace fluorescent labeling typically involves fluorescence dye that can re-emit the illumination light at other wavelengths around the principal wavelength. The captured image has a primary color channel with respect to illumination light and fluorescence dye. Crystals will have higher intensity than non-crystal areas. But there might be bright regions that may not be crystals, thereby making inaccurate and not robust trial images classification. In this paper, we utilize the subordinate color channel besides the primary color in the image of trace fluorescently labeled protein solution. This new method extracts proper features and successfully builds a high accuracy classifier with a low rate of misclassification of crystals as non-crystals. We also present a framework that could optimize both image segmentation and classification. In our experiments, we achieved around 94\% accuracy with 0.6\% misclassification of crystals as non-crystal.

---


### 32. [Encoding Move Recommendations using Hanabi Hints](https://arxiv.org/abs/2612.29698)

**<font color=#1a73e8>作者：</font>** Yongtai Wan  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Hanabi allows only rank and color hints. However, the choice among legitimate hints can carry a conventional message. We generalize Cox et al. (2015)'s Recommendation Strategy from 5-player only to 3-, 4-, and 5- player games without permitting non-official zero-card hints. Across 500 seeded simulations per setting, our Simple Recommendation strategy achieved mean scores of 23.55, 23.65, and 23.03. We also introduced a more complex and stateful 3-player Dynamic Recommendation strategy, which achieved mean score of 24.59 with 77.0% perfect games; compared with 24.94 for a heuristic full-information benchmark. Our results show that positional distinctions among legitimate hints can support simple, compact, high-performing recommendation conventions that are possible for human players to master.

---


### 33. [Semi-Implicit Belief Approximation with Learned Transport and Reweighting for POMDPs](https://arxiv.org/abs/2612.29701)

**<font color=#1a73e8>作者：</font>** Yunuo Zhang, Nathaniel S. Keplinger, Hongchao Zhang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Belief estimation in POMDPs requires approximating the posterior over latent states given a history of actions and observations. In many domains, however, the observations carry no information about the state for many consecutive timesteps, and the belief's errors accumulate. Keeping these errors small requires consistency in carrying the belief forward until the next informative observation and expressiveness in correcting it in a single update when that observation arrives. Existing belief representations assume that informative observations arrive regularly: they either rely on ground-truth states during training, or lose the hypothesis that the next informative observation supports. We propose Generative Belief Variational Inference (GBVI), built on the insight that any change in a belief decomposes into transport, which moves probability mass, and reweighting, which adjusts it in place. Semi-implicit variational inference splits the belief into components that form a density without a closed form, a memory-conditioned Hamiltonian flow transports them across timesteps, and a gated recurrent memory reweights them, with both operations learned from observations alone. On Symmetric Light-Dark, occluded Atari, and Area Search, GBVI outperforms recurrent, variational, particle-based, and state-supervised baselines, and on Area Search its belief error against the exact posterior stays low as the period without informative observations grows while the baselines' error rises.

---


### 34. [KAN Tables for Firmware: When to Replace Lookup Tables of Physics Models](https://arxiv.org/abs/2612.29703)

**<font color=#1a73e8>作者：</font>** Stanislav Yankovskiy  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Firmware often evaluates physics models through multidimensional lookup tables, whose size grows exponentially with the number of inputs. We study Kolmogorov-Arnold networks stored as int16 tables with linear interpolation (KAN tables) as a replacement, and compare them at equal memory with uniform and anisotropic grids, CP-decomposed tables, GA2M, sparse grids and MLPs. On 12 noise-free physics models from six domains and three splits of the data, KAN tables with five or more inputs, at the tested budgets of 32 and 128 KB, are 1.6-4.1x more accurate than the grids, CP and GA2M tables of the same size on at least 7 of 8 models. A fitted, dimension-adaptive sparse grid is more accurate still on 4-6 of the 8 at 128 KB, depending on the split, and on 3 at 32 KB, but slower: against the KAN tables chosen at 16 and 32 KB on one split, the fastest sparse grid with no larger error takes 11-24x as long on a Cortex-A53, 4.6-26x on a Cortex-A7, an ESP32 and a Cortex-M4, and 3.3-6.6x against KAN tables on a scalar Cortex-A53 kernel; on two models none reaches that error. Timed against MLPs on the faster of our and vendor kernels, KAN tables reach the error of the most accurate MLP 21-56x faster on a Cortex-A53, 33-105x faster on an ESP32 and 38-123x faster on a Cortex-M4. With four or fewer inputs, at 4 KB, or on noisy measured data we find no consistent advantage.

---


### 35. [SkipDreaming: Renderless Closed-Loop Training for End-to-End Driving](https://arxiv.org/abs/2612.29704)

**<font color=#1a73e8>作者：</font>** Edoardo Palladin, Parker Ewen, Dmitriy Rivkin 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> End-to-end (E2E) autonomous driving models map raw sensor observations directly to actions, reducing reliance on hand-designed interfaces between perception, prediction, and planning. Scaling their training in closed-loop (CL) simulation requires synthesizing these observations through video world models or neural rendering and re-encoding sensor information at every step, incurring in substantial computational costs, limiting training scale. We introduce SkipDreaming, a renderless CL simulation approach that skips pixel-level rendering with direct synthesis of the driving model's perceptual latents. We first train a perceptual encoder on open-loop data, then learn a state-conditioned feature model that predicts its latent representations from simulator states $s$. In a high-throughput vectorized physics simulator, we train a privileged state-based teacher policy $\pi_{\mathrm{exp}}$ with reinforcement learning (RL) for over 15 billion agent steps. We then distill this teacher into the E2E model's trajectory head $f_T$ with closed-loop DAgger: the student drives in the simulator, the feature model supplies its perceptual features $\phi'$, and the teacher provides target trajectories at the states the student visits. No image is rendered or encoded during training. On the NAVSIM v2 benchmark, SkipDreaming improves EPDMS from 48.3 to 52.3 for DrivoR and from 47.4 to 50.8 for DrivoR-BEV. On HUGSIM, it achieves a planned HD-Score of 0.395 and the highest realized HD-Score (0.426).

---


### 36. [ACS-Boot: Efficient Randomized Smoothing for Robustness Certification on Resource-Constrained Edge Devices](https://arxiv.org/abs/2612.29711)

**<font color=#1a73e8>作者：</font>** Miao Lin, Junrui Zhang, Jian Li 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Randomized smoothing (RS) is a widely adopted certified defense offering provable robustness against adversarial attacks. Its plug-and-play nature, which requires only black-box access to the model, makes it well suited for protecting compressed and compiled models deployed on on-device platforms. However, its computational expense due to extensive Monte Carlo (MC) sampling limits practical deployment on resource-constrained platforms. We address this limitation by introducing the Agresti-Coull Style Studentized Bootstrap (ACS-Boot) interval, a computationally efficient alternative to the conventional Clopper-Pearson interval used in RS. ACS-Boot significantly reduces the sample complexity required to achieve comparable robustness guarantees, enabling certification at substantially lower cost. Experiments on MNIST, CIFAR-10, and ImageNet demonstrate that ACS-Boot maintains robust certification accuracy while cutting sample numbers by up to 20 times, achieving inference speed-ups of 20-24 times. Notably, under equal sampling budgets, ACS-Boot certifies up to 34\% larger $\ell_2$ perturbations, especially in low-sample regimes. We also provide theoretical insights into how the certified radius scales with sample size. Moreover, we validate ACS-Boot on edge and mobile devices, including Raspberry Pi and Google Pixel smartphones, achieving comparable certification accuracy with 10 times fewer samples and up to 10-fold faster inference, highlighting its real-world deployability.

---


### 37. [Registration-Based Detection of Craniectomy Defects and Patient-Specific Cranioplasty Implant Design from Pre- and Post-operative CT](https://arxiv.org/abs/2612.29728)

**<font color=#1a73e8>作者：</font>** Mouhammed Soliman, Oguzhan Kürtül, Paul Vincent Naser 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> After a decompressive craniectomy the missing piece of skull must eventually be replaced, either by the patient's own stored bone flap or by a patient-specific implant. Both routes
need an accurate three-dimensional description of the defect. Many patients already have a CT scan from before surgery, in which the skull is intact. We present an automatic,
training-free pipeline that recovers the craniectomy defect from paired pre- and post-operative CT and converts it into a watertight implant model, with quantitative verification
on a phantom and a feasibility demonstration in one clinical case. The pipeline (i) corrects gantry tilt and removes the scanner headrest, (ii) aligns the two scans with a rigid
registration that is initialised by a global rotation search and refined with the defect masked out, (iii) extracts the defect by morphologically cleaned subtraction, and (iv)
applies implant design rules (edge clearance, single piece, minimum thickness) before exporting a watertight surface mesh in scanner coordinates. A symmetry-based reconstruction
that needs only the post-operative scan serves as a cross-check and fallback. On a synthetic head phantom with known ground truth and seven simulated head motions of 5-30 degrees,
the defect was recovered with a Dice coefficient of 0.991 in every case and a registration error of at most 0.2 mm; baselines without registration, or with a single rigid pass but
without head masking and component selection, reached 0.34 and 0.74. On a clinical pre-/post-operative CT pair with a 29.8 degree head rotation, intact-bone overlap after
registration was 0.966 (95th-percentile surface distance 0.5 mm). The pipeline produced a single 71.8 mL defect and a watertight 68.7 mL implant, whereas an earlier deformable
approach had produced a 130.8 mL defect contaminated by artefacts.

---


### 38. [Emergent Effects of Misleading Supplier Behaviour in Multi-Agent Systems](https://arxiv.org/abs/2612.29733)

**<font color=#1a73e8>作者：</font>** Guangya Hao, Ge Zheng, Lea Karbevska 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> Supply chain operations rely on information from suppliers that may not accurately reflect suppliers' actual operating conditions. This study investigates how misleading supplier behaviours generate emergent effects in supply chain systems. Using historical delivery records from an engineering company, we train agent profiles which are used to specify and simulate supplier profiles. Five supplier profiles are examined across different supply network topologies and demand shocks. Optimistic and conservative agents produce the largest service losses, while network topology influences backlog amplification and ordering variability. These findings highlight how individual misleading supplier behaviours can give rise to collective operational risks in supply chain networks.

---


### 39. [QC PRISM Atlas: Budgeted Active Mapping of Dynamical Regimes and Transition Boundaries](https://arxiv.org/abs/2612.29736)

**<font color=#1a73e8>作者：</font>** Harsh Milind Tirhekar, Chandrajit Bajaj  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Charting the phase map of a nonlinear dynamical system means finding its long-time behaviors across control parameters and locating the sharp boundaries between them. Unlike our companion paper (QC PRISM Search), which stops after one verified hit, mapping the full domain must certify broad interiors, narrow thin transitions, and bound unresolved regions. Doing so under a tight compute budget is difficult when each black-box trajectory is seen only through partial or noisy sensors. Short runs misclassify slow transients near bifurcations, longer confirmations are expensive, and splitting an adaptive grid separates opposite-regime points into different boxes. Here we introduce QC PRISM Atlas and the classical Budgeted Evidence Atlas algorithm. We prove that finding regime families, predicting interiors, and localizing boundaries are independent goals, so no single score can judge a map reliably. Each step prices three actions per measured second: screening a new point, checking an uncertain one over longer horizons, or bisecting a boundary bracket. An adaptive box tree maps interiors while a separate witness ledger keeps confirmed opposite-regime pairs together across every split. Once sampling stops, uniform holdout draws bound unresolved volume and prediction error on the frozen atlas. Across eight nonlinear oscillators and a ten-policy comparison, interior-filling and boundary-tracking methods trade places across objectives. Only our witness ledger keeps boundary brackets intact across splits. Continued bisection then narrows transition bands, so separate smooth branches avoid artificial spikes near sharp jumps.

---


### 40. [Generative World Chronology](https://arxiv.org/abs/2612.29737)

**<font color=#1a73e8>作者：</font>** Zhongtao Wang, Qingtian Zhu, Kaiwen Gao 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Modeling an evolving scene from sparse views is inherently under-constrained: differences across views may arise from changes in viewpoint, geometry, or appearance, while unobserved regions and temporal gaps admit many plausible worlds. The core difficulty is disentangling what changed over time from what changed because of viewpoint. We propose World Chronology, a world model that resolves this ambiguity through decomposition. We first build a world time-lapse by combining video generation priors with geometric reasoning, anchoring it at every input view so that each frame serves as a referenceable world state whose aggregated geometry reveals what stays invariant and what changes. We then re-render any world state from a new viewpoint, reducing generation to viewpoint control alone. We also introduce WorldChronicle, the first benchmark for free-viewpoint 4D exploration of evolving scenes. Experiments show that World Chronology achieves 3D consistency, coherent evolution, and preservation of observed content, outperforming existing baselines on nearly all metrics. The project page is available at this https URL.

---


### 41. [History-Conditioned Apple Firmness Prediction from Smart-Apple Sensor Records: A Comparison of Recurrent and Tabular Models](https://arxiv.org/abs/2612.29743)

**<font color=#1a73e8>作者：</font>** Pascal Nsunba Kanuayi, Jean Frederic Isingizwe Nturambirwe, Clement Nthambazale Nyirenda  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Linking environmental sensing to apple-quality prediction requires a reproducible connection between recorded sensor histories, specified future environmental conditions and independently measured quality responses. We present and evaluate a history-conditioned firmness-prediction workflow that combines an observed prefix of smart-apple sensor readings, a requested forecast horizon and declared future temperature and relative humidity. Seventeen laboratory assessment conditions, each comprising 180 firmness readings, are divided into twelve training and five test conditions. Four forward validation folds restrict scaling, candidate selection and forecast-error calibration to the training data. LSTM and GRU networks and eight tabular comparators predict condition-mean firmness in the unit reported by the laboratory (kg). Validation on training data alone selects ordinary least squares (OLS), which yields a test mean absolute error (MAE) of 0.1373 kg. Ridge regression gives the lowest observed test MAE (0.1166 kg); GRU and LSTM give 0.1430 and 0.1636 kg, respectively. For each of the ten models, the nominal 95% model-based prediction intervals cover all five test-condition means, with mean interval widths of 0.570 to 0.861 kg. Paired group comparisons and seeded simulations of future humidity extend the evaluation beyond aggregate error. The experiment uses two observed prefixes as shared room context, and the model comparison is retrospective and confined to this study. The contribution is an executable integration and condition-level evaluation of firmness prediction that explicitly separates measurements, simulated future conditions, interval confidence and acceptability probability.

---


### 42. [JEPath: a world model for first-person navigation](https://arxiv.org/abs/2612.29746)

**<font color=#1a73e8>作者：</font>** Lounes Meddahi, Elias Ramzi, Yuan Yin 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> JEPA world models combined with test-time trajectory optimization have recently achieved strong results on tasks conditioned on a single goal image. However, most of these results assume fully observable environments, and their adaptation to first-person navigation raises specific challenges. In this study, we introduce PADoom, a benchmark built on ViZDoom where the same environments and trajectories can be observed either from a fully observable top-down view or from a first-person view. We show that perceptual aliasing, where different locations produce nearly identical observations, requires combining visual and spatial information, and that the spatial signal must avoid absolute position encoding to generalize across maps. Based on these findings, we propose JEPath, a new JEPA world model that jointly predicts future visual features and ego-motion from observations and actions. Unlike models that predict absolute position, JEPath predicts motion and integrates it along candidate paths. The planner scores paths by distance to the goal rather than visual similarity, while still relying on vision to handle navigation-relevant scene structure such as obstacles. On PADoom, JEPath outperforms recent world models and goal-conditioned policies for first-person navigation. It also generalizes substantially better to unseen maps, where competing methods experience a pronounced performance drop. With the same recipe, JEPath also outperforms the world-model baselines in DMLab mazes and on long-horizon navigation in photorealistic ProcTHOR environments. Code, data, and checkpoints are available at this https URL

---


### 43. [Consensus via Generating Sets in Multi-Agent Opinion Dynamics under Changing Influence, Bias, and Partial Synchrony](https://arxiv.org/abs/2612.29749)

**<font color=#1a73e8>作者：</font>** Juan Paz, Sophia Knight, Carlos Ramírez 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> Consensus is a central property in multi-agent opinion dynamics, capturing whether a population converges to a common value through repeated interactions. We study consensus under time-varying influence using Graph-labeled Opinion Transition Systems (GOTS), whose runs are infinite sequences of transitions labelled with influence graphs. We focus on averaging-based GOTS (AGOTS), where agents update their opinions as weighted averages of their neighbours' opinions. Schedulers generate influence graphs, defining classical settings as classes of runs: synchronous DeGroot dynamics, gossip protocols, partially synchronous interaction, confirmation-bias dynamics, and their combinations. We introduce $\epsilon$-bounded influence to quantify whether indirect interactions retain uniformly positive cumulative strength over successive finite time intervals. Our main theorem reduces consensus of the population to that of a generating set: a set of agents, possibly influenced from outside, whose cumulative influence covers the network. All agents reach consensus if and only if the generators do, with geometric decay of the others' disagreement once the generators are close to agreement. This covers networks where no single agent reaches the whole population and influences alone do not force agreement. As a corollary, we extend the classical characterization of consensus via source strongly connected components to time-varying influence weights. The same notion gives a network-level form of weak ergodicity: persistent $\epsilon$-bounded influence from at least one, possibly changing, agent to every agent suffices for consensus. We recover classical consensus results for DeGroot dynamics, gossip protocols under $m$-bounded fairness, and confirmation-bias models via intermediate theorems that generalize their settings, and extend the last to fair partial synchrony.

---


### 44. [Thresholds, Not Normalization: A Homeostatic Spiking Layer at Parity Without the Overhead](https://arxiv.org/abs/2612.29758)

**<font color=#1a73e8>作者：</font>** Doo Seok Jeong  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Spiking neural networks processing long event streams frequently rely on normalization to match input currents to a fixed firing threshold. During training, this reliance introduces batch reductions, square roots, and divisions at every timestep; at inference, per-timestep normalization folds into $T$ stored scale-and-shift pairs per neuron, and per-sample normalization cannot be folded at all. We propose adapting the threshold itself instead of the incoming current. We introduce HomeoLayer, a leaky integrate-and-fire layer featuring $\ell_2$-normalized weights, a per-feature affine transform, closed-form spike-probability gradients, and an end-to-end learned threshold controller. Pooling this controller over the batch or layer recovers the classic BatchNorm/LayerNorm dichotomy. At inference, HomeoLayer utilizes only additions and multiplications, stores no running statistics, and remains completely batch-independent. Across two architectures and four datasets (SHD, SSC, GSC, and N-MNIST), HomeoLayer achieves parity with per-timestep batch normalization while maintaining a fraction of the per-neuron state. Furthermore, learning the firing rate target eliminates the need for manual threshold tuning. Transplanting the controller into existing adaptive models (C-SiLIF and RadLIF) successfully replaces native normalization with a marginal accuracy cost. This work is open-sourced at this https URL

---


### 45. [BOP-Active: Where to look and what to trust in active 6D pose estimation](https://arxiv.org/abs/2612.29769)

**<font color=#1a73e8>作者：</font>** Davide Allegro, Stefano Ghidoni, Fabio Poiesi 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Object occlusions are a major source of error in 6D pose estimation, yet pose estimators are typically evaluated on images acquired from predefined viewpoints. Active methods move the camera to more informative viewpoints, but each uses its own estimator, data, and robot, so it is unclear which selection strategy works best. We introduce BOP-Active, an interactive benchmark of 60 BOP-based scenes where methods can actively control the camera and are compared under the same initial occlusion and camera-travel budgets. Comparing five pose estimators and seven viewpoint selection strategies on BOP-Active, we find that additional views matter more than the choice of estimator, that simple geometric heuristics outperform re-implemented active methods, and that unreliable initial hypotheses mislead pose-guided selection. To address this, we propose PROVE, a training-free, estimator-agnostic method that verifies pose hypotheses against all acquired images and balances confirming well-supported poses with exploring unobserved regions. PROVE outperforms all competitors with every estimator, improving average recall by an average of 9.9 points. With the same verification for all, its viewpoints remain the best, and its verification slightly outperforms a trained pose scorer with no training. Benchmark and code are available at this https URL.

---


### 46. [DiPA-WM: Diffusion Policy Adaptation with Continual World Modeling](https://arxiv.org/abs/2612.29789)

**<font color=#1a73e8>作者：</font>** Imran Adham, Hang Wang, Boqi Zhao 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> World models enable sample-efficient policy learning by allowing agents to optimize action decisions through rollouts based on physical environment representation. In the offline-to-online reinforcement learning setting, the data distribution often shifts as the policy improves, requiring the world model to continuously adapt to on-policy data. In this work, we propose DiPA-WM (Diffusion Policy Adaptation with Continual World Modeling), which addresses this tension through a factorized two-stage design, outlined as follows. In Stage 1, the world model is pretrained on offline data and a 1-step Gaussian policy is learned over imagination; and the context encoder is frozen after Stage 1 training. In Stage 2, a diffusion policy is initialized via behavior cloning and then trained further over imagination while the adapter is updated on freshly collected on-policy data. The frozen context encoder provides stationary conditioning features, mitigating representation drift; the world model adapter enables continual adaptation of the world model dynamics to the evolving policy distribution. To address possible non-stationarity, we further develop a nested two-loop adaptation for the world model and diffusion policy, facilitated by periodic updates of context encoder on a larger timescale. DiPA-WM is modular and general: it consistently improves multiple diffusion policy optimization methods across continuous locomotion, robotic manipulation, and autonomous driving benchmarks, outperforming frozen-world-model and model-free baselines without modifying any core training objectives.

---


### 47. [Can a Callee Still Detect an AI Caller's Watermark? Speech Watermarks Through Telephony Codecs](https://arxiv.org/abs/2612.29798)

**<font color=#1a73e8>作者：</font>** Xuechun Luo, Ray Zhang, Haoyu Zhou 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> AI voice agents now place ordinary phone calls, and regulators want AI callers to be identifiable. Vendors embed inaudible watermarks in agent speech, so a callee could check for the provider's mark. Phone calls, however, rebuild the voice from a compact codec model, sometimes more than once. In this paper, we ask whether a callee can still detect such a mark. We build an offline channel suite from reference codecs checked against official test vectors and measure released watermarks under negligent, stripping and forging operators. Much of what looks like codec damage is a verifier problem: codec delay desynchronizes detectors, and clean-audio thresholds reject surviving marks. The tandem path through the landline codec, by contrast, removes most marks of acceptable quality. A stripping codec chain leaves only the lowest-quality mark detectable on most utterances. We also evaluate verifier-side repairs and passive deepfake detectors against pre-registered criteria. No configuration passes our detection, false-accept and quality budget on every mobile path. The repairs recover only part of the tandem loss, and passive detectors flag more human speech after the codecs.

---


### 48. [Shipped Cutoffs, Honest Writers: Auditing Released Text-Watermark Detectors on Student Essays and Code](https://arxiv.org/abs/2612.29805)

**<font color=#1a73e8>作者：</font>** Ye Ye, Weicheng Wang  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Schools may use a detector to flag writing as AI-generated. Text watermarks promise that honest writing is almost never flagged. We audit seven shipped decision rules from four public sources on text written before AI chatbots: U.S. school essays by English learners and their classmates, and accepted programming-contest submissions. We also generate watermarked text for the same tasks. Rules that count repeated token pairs flag honest text well above their own reference rates; the Transformers rule flags about one program in fifty and one essay in a hundred, against a nominal one in seven hundred. Except under SynthID, the excess rises with repetition. We find no excess for English learners relative to classmates. We find three release defects: an ineffective de-duplication switch that was later fixed but remains off by default, a seeding function that maps many 4-grams to one seed, and a cutoff that ignores length. At the nominal level, corrected tests remove most of the excess at little cost on clean essays. With our small generators, no rule catches more than half of clean watermarked programs.

---


### 49. [PIANO: Path-Integral Adaptive Neural ODEs on Graphs](https://arxiv.org/abs/2612.29808)

**<font color=#1a73e8>作者：</font>** Wei Duan, Junyu Xuan, En Yu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Many natural and engineered spatiotemporal processes evolve continuously over networks, with spatial interaction ranges that vary with the system state. Existing graph neural ODEs typically use a predetermined hop structure within each vector-field evaluation, limiting explicit adaptation of propagation mass across spatial orders to the evolving state. We introduce PIANO (Path-Integral Adaptive Neural ODE), whose instantaneous spatial operator is a state-adaptive path-integral propagator: an expected finite-step graph-walk propagator under a state-conditioned distribution over walk lengths. A lightweight topology-aware gate further enables node-wise modulation when structural roles are informative. The adaptive operator is implemented with sparse graph operations whose cost scales linearly with maximum propagation order, edge count, and feature dimension. We show that each realised spatial operator is non-expansive, establish well-posedness of the nonlinear flow, and, for a frozen linear surrogate, characterise how the maximum propagation order and integration horizon jointly determine a sufficient finite-hop approximation radius. Controlled experiments validate functional use and regime-dependent gating; matched Ocean controls show an additional benefit from evolving-state feedback. On ocean and severe-weather forecasting, PIANO achieves strong performance with a compact model and further extends effectively to large-scale sparse graph learning. Additional evaluations show competitive performance on PubMed and EngRAD, and on Peptides-func under established LRGB training rules.

---


### 50. [C4RT: Complete 4D Reconstruction and Tracking, No Surface Left Behind](https://arxiv.org/abs/2612.29812)

**<font color=#1a73e8>作者：</font>** Tuan Duc Ngo, Ahan Shabanov, Adam W. Harley 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recovering complete, pixel-aligned geometry and motion from images and videos is challenging. Existing methods address only part of this task: depth estimators and point trackers recover only the visible surface, while 3D and 4D generators are not pixel-aligned. We present C4RT, whose Generative encoder samples a camera-space 3D latent set per frame, encoding one plausible complete geometry that stays consistent across frames. Two lightweight query decoders read this shared representation. The Ray decoder predicts as many surface crossings as each pixel's ray has, from the visible surface to those hidden behind it. The Motion decoder tracks any reconstructed point, visible or hidden, between any two frames. C4RT achieves the lowest geometry and motion errors on Objaverse-Anim, ActionBench, and Motion80, and is competitive with dedicated 2D trackers without 2D supervision. This design generalizes to single-image 3D reconstruction, achieving strong results on object and scene reconstruction benchmarks.

---


> [!TIP]
> 当前位于：**1-50**（第 1/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：**1-50** | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-288](./part-06.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
