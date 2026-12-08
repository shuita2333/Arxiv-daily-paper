# 📦 其他研究 | 2026年12月09日

> 本类共 **679** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**251-300**（第 6/14 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | **251-300** | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-600](./part-12.md) | [601-650](./part-13.md) | [651-679](./part-14.md)

---

### 251. [ClimaSignal: A Multi-Platform Corpus and Multi-Task Framework for Climate and Extreme-Event Discourse](https://arxiv.org/abs/2612.09233)

**<font color=#1a73e8>作者：</font>** Pouya Shaeri, Yasaman Mohammadpour, Ariane Middel  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Online discourse surrounding climate and other extreme events evolves rapidly across platforms, creating a heterogeneous data environment in which models trained on static benchmarks may not retain their apparent performance. We introduce ClimaSignal, a multi-task transformer framework that jointly models sentiment, emotion, misinformation, and stance using a shared ClimateBERT encoder with PCGrad gradient surgery. We first integrate six public benchmark sources into a unified 189,821-record corpus and obtain a mean macro-F1 of 0.783, including 0.961 for stance and 0.841 for misinformation. We then construct a contemporary multi-platform corpus containing 108,579 raw social-media posts from X/Twitter, Mastodon, and Bluesky (30,000/34,683/43,896), organized around five named 2026 extreme events and a general-discourse pool, together with an independent 8,957-document web/news retrieval corpus. After cleaning, deduplication, and temporal alignment, 62,592 contemporary posts are integrated with the static corpus, yielding a 252,413-record extended corpus. The static-only model drops to 0.214 mean macro-F1 on contemporary 2026 data and exhibits majority-class prediction collapse, including negative Cohen's kappa on two tasks. Incorporating the contemporary multi-platform data raises mean macro-F1 on the 2026 evaluation subset to 0.724 while preserving performance on the original static benchmarks (0.779 vs. 0.783). These results show that robust extreme-event discourse analysis is not only a modeling problem but also a data-centric Big Data problem involving multi-source acquisition, heterogeneous schema integration, evolving distributions, and annotation veracity.

---


### 252. [Stability-Guided Multi-Agent Deep Reinforcement Learning for Communication-Efficient and Safety-Constrained Consensus](https://arxiv.org/abs/2612.09235)

**<font color=#1a73e8>作者：</font>** Muhammad Ibrahim, Atefeh Termehchi, Ekram Hossain  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Two key challenges in multi-agent deep reinforcement learning (MADRL) are achieving consensus and ensuring safe behavior, such as collision avoidance, throughout system operation. Consensus requires repeated local information exchange among neighboring agents, which can impose substantial communication overhead and implementation cost. This paper introduces DHiDRL, a distributed hierarchical MADRL framework for safe and communication-efficient region consensus, in which each agent independently implements a two-level decision-making architecture using only local observations. The upper-level policy selects sparse, time-varying communication links subject to a windowed algebraic-connectivity constraint, while the lower-level policy controls agent motion subject to a collision-avoidance constraint. We further prove that satisfaction of each agent's local connectivity condition implies the corresponding global connectivity bound. Robotarium and quadrotor experiments show that DHiDRL cuts total communication per successful consensus task by 22-37% relative to full communication, while maintaining and restoring windowed connectivity and lowering the safety-violation rate for larger teams.

---


### 253. [Learning Before the Question: How Rewording Disrupts Latent Transfer](https://arxiv.org/abs/2612.09238)

**<font color=#1a73e8>作者：</font>** Omar Ramadan  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Can models use what they learned earlier when a task is described in new words? We test this by changing a single connection in a device and rewording descriptions of both versions. In separate device and maze experiments, we reword questions after the models have observed each world and their states are frozen. Across 160 held-out rewiring pairs, the six frozen models trained with faded reasoning traces scored 100% in familiar wording and averaged 1.68% across eight rewording families, with a pair counted as correct only when both device outputs were correct. In the late-query tests, giving the models verified fields such as the maze goal restored accuracy, and deterministic replay solved both tasks from the informative logs and those fields. A model can have enough information to answer a question and still fail when it is phrased differently.

---


### 254. [A Minimax Theory for Strictly Feasible Reinforcement Learning in Factored CMDPs](https://arxiv.org/abs/2612.09261)

**<font color=#1a73e8>作者：</font>** Chenbei Lu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Strict feasibility in constrained reinforcement learning requires the learned policy to satisfy the original constraints in the true environment. In a factored constrained Markov decision process (CMDP), a straightforward approach estimates every local transition factor at the high accuracy needed to certify this guarantee, which is wasteful when some factors affect reward but cannot affect any constraint. We show that the additional sample cost of strict feasibility can be localized to the constraint-relevant dynamics. Given the known factorization and a prescribed local policy class, we trace how each constraint is influenced through the dynamics and the policy, separating constraint-relevant transition rows from reward-only rows. Our algorithm, Slater-Cone Tightened Learning, estimates constraint-relevant rows at the stricter accuracy required for feasibility and reward-only rows at the standard accuracy sufficient for reward optimization, then plans in a tightened empirical CMDP. Under a Slater condition, it returns a policy that is feasible in the true CMDP and $\epsilon$-optimal within the prescribed class, and matching upper and lower bounds show that the extra cost of strict feasibility scales with the number of constraint-relevant rows rather than the full factored model. In IEEE-14 storage control, the localized schedule meets a joint feasibility and reward target at budgets where uniform sampling with the same planner does not.

---


### 255. [SoK: The Practical Robustness Frontier: Cost-Aware Vulnerability Analysis for Deepfake Detectors](https://arxiv.org/abs/2612.09263)

**<font color=#1a73e8>作者：</font>** Shaikh Akib Shahriyar, Ben Brown, Armon Barton 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Deepfake detection is a natural target for adversarial examples: digital data that are meant to fool both humans and detection algorithms alike. Yet adversarial robustness studies for visual face-forgery detection remain fragmented across isolated attacks, detector families, and defenses. In this Systematization of Knowledge (SoK), we evaluate 15 detectors across four families (Naive CNNs, Spatial, Frequency, and Video) and nine representative defenses on FaceForensics++ (FF++) and a modified DF40 benchmark spanning 23 modern face-swapping and face-reenactment pipelines. We introduce the \emph{Practical Robustness Frontier (PRF)}, which tracks Attack Success Rate (ASR) as a function of query budget (zero-query transfer, low-query score-based probing, high-query hard-label estimation, and adaptive white-box attacks) and uses thresholds to quantify when detectors become operationally vulnerable. Across both datasets, zero-query transfer already threatens closed-API deployments (reaching 90.0\% median ASR within Frequency detectors on modified DF40 and exposing CLIP--Effort backbone leakage). Under low-query attacks, frequency-aware detectors break earliest, while tightly coupled video architectures (I3D, TimeSformer, and TALL) delay black-box convergence by more than 3.6x on FF++ and more than 4.4x on modified DF40 relative to Naive CNNs (remaining right-censored beyond 25,000 queries). Representative defenses provide bounded early-query protection on tightly coupled video models, but none preserves reliable robustness across sustained querying, modified DF40, or adaptive attacks. Future evaluations should therefore report cost-aware attack frontiers under realistic deployment constraints.

---


### 256. [CondScat: Orientation-Conditioned Wavelet Scattering for Ultra-Lightweight Crack Segmentation](https://arxiv.org/abs/2612.09271)

**<font color=#1a73e8>作者：</font>** Dariush Amirkhani  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Modern crack segmentation networks learn every spatial filter from data. CNN, Transformer, and Mamba backbones with millions of parameters spend much of their capacity rediscovering properties of thin structures that signal processing already describes in closed form: local symmetry, polarity, orientation, and continuity along a curve. We propose a different way to build a segmentation network, which we call measurement-first: the spatial analysis is computed by fixed operators whose behavior can be proved, and learning is restricted to a small trunk that mixes these measurements and adds context. Our instance of this design, CondScat, combines two weight-free paths. A Monogenic Measurement Path computes phase symmetry, phase congruency, and a dark-line index that separates a dark line from a step edge such as a shadow border. Orientation-Conditioned Scattering filters each oriented first-order response only along and across its own orientation, which measures whether a structure continues or ends. We prove that both paths are invariant to global exposure, that the parity separates lines from edges independently of contrast and orientation, and that the scattering cascade is non-expansive. The smallest model has 15,280 learnable parameters (61 kB), requires 0.45 GFLOPs at 512x512, and processes an image in about 4 ms. On a public four-dataset benchmark it surpasses all eight published methods, including the state-space models SCSegamba and MixerCSeg, in all 16 metric columns while being 166 to 4,177 times smaller; a 162K-parameter version is best in every column. Under controlled retraining with identical recipes it matches both state-space models. We report the full ablation, a study of cast shadows, pretraining and transfer experiments, and the proofs, and we discuss how the same design applies to other thin, oriented structures.

---


### 257. [CONSENSUS: Secure Cooperative Positioning for Autonomous Systems](https://arxiv.org/abs/2612.09281)

**<font color=#1a73e8>作者：</font>** Arslan Mumtaz, Mridula Singh  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Large fleets of autonomous devices require frequent and secure position updates. Existing secure-positioning approaches rely on dedicated bidirectional ranging between each UE and multiple trusted infrastructure anchors, causing infrastructure resource use to grow with the number of UEs and the update rate. Sidelink TWR between nearby UEs offers a lower-cost alternative because cooperating UEs are within direct communication range and can use shorter, lower-power links without additional infrastructure exchanges. One-way anchor broadcasts provide another scalable option because a single transmission can serve many UEs. However, neither measurement is sufficient for secure positioning on its own. Sidelink TWR measures distance between mobile UEs whose positions may be manipulated jointly, while one-way broadcast ranging can be manipulated to make the apparent distance either smaller or larger than the true distance.
We present CONSENSUS, a cooperative secure-positioning framework that combines scalable sidelink and broadcast measurements with fewer authenticated anchor--UE TWRs and verifies UE positions jointly. We characterize when sidelink TWR can securely replace anchor--UE ranging and prove that when further sidelink-only replacement is impossible under joint UE manipulation. We overcome this limit using broadcast-assisted verification, and introduce region containment to support changing UE geometries. We prove the main position-integrity results geometrically and machine-check them in Lean~4. A robotic prototype using UWB hardware chips validates the schemes under mobility, ranging noise, link conditions, and controlled delay attacks, while 5G-LENA evaluation under realistic resource allocation, propagation, interference, retransmissions, and sidelink reuse shows reduced infrastructure ranging and improved scalability of secure position updates.

---


### 258. [Beyond People and Vehicles: Generalizable Video Re-Identification of Everyday Objects](https://arxiv.org/abs/2612.09282)

**<font color=#1a73e8>作者：</font>** Susim Roy, Nikhil Kumar Jangamreddy, Vishal M. Patel  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Re-identification (ReID) has advanced substantially for predefined classes such as persons and vehicles, yet open-world video analysis demands generic object ReID without prior knowledge of object category. This is exemplified by everyday objects carried by people, where the same object instance may reappear with a different carrier and at a different range. Existing object ReID benchmarks and generalizable methods are limited to still images, while video ReID methods typically target a single predefined class, such as person or vehicle. We introduce PAIReD, a synthetic video benchmark that pairs each object identity with different human carriers, spanning 300 identities, 21 object categories, and 1,200 video tracklets. We further propose HyperReID, which performs category-agnostic feature adaptation while preserving a shared embedding space across all objects, allowing it to generalize to unseen object categories. Specifically, it uses shared adapters to represent an unseen category as a mixture of features from known categories. Operating on localized tracklets without category labels or support examples, HyperReID achieves 42.5% Rank-1 accuracy and 37.0% mAP on PAIReD, relative improvements of 15.4% and 11.4% respectively. Moreover, when trained solely on our synthetic dataset PAIReD, HyperReID achieves the best results on real-world object ReID datasets, demonstrating strong synthetic-to-real generalization. this https URL

---


### 259. [Where Is the Bird? A Benchmark for Camouflaged Bird Detection in Ecological Conservation](https://arxiv.org/abs/2612.09283)

**<font color=#1a73e8>作者：</font>** Henry O. Velesaca, Luigi Miranda, Angel D. Sappa  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Camouflaged Object Detection (COD) aims to segment objects that blend into their surroundings. Birdfocused benchmarks complement general-purpose COD datasets by enabling a closer examination of segmentation errors in structures such as tails, legs, and beaks. We introduce Camo-Birds, a benchmark for camouflaged bird detection derived from the Caltech-UCSD Birds-200-2011 (CUB-200-2011) dataset. Images are selected automatically using the perceptually validated camouflage score proposed by Lamdouar et al. This score combines reconstruction fidelity, which assesses how well the bird can be reconstructed from its surrounding background, with boundary visibility, which assesses how detectable its contour is. Applying a combined-score threshold of 0.75 yields 1,062 images with pixel-level masks. We evaluate fourteen segmentation methods using seven standard metrics to characterise their performance on this bird-focused benchmark. Camo-Birds is publicly available on GitHub: this https URL.

---


### 260. [Eikonal Splines: Efficient Inverse Rendering of Time-Varying Refractive Media](https://arxiv.org/abs/2612.09289)

**<font color=#1a73e8>作者：</font>** Omkar Vengurlekar, Hiroyuki Kubo, Suren Jayasuriya  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Inverse rendering in time-varying refractive media requires repeatedly tracing and differentiating curved light paths through a field that is itself unknown. Neural fields provide useful priors for inverse rendering but are costly to evaluate and differentiate for a large number of rays, while directly optimized trilinear grids have gradients that jump between cells and overfit when views are few. We present Eikonal Splines, a differentiable inverse rendering framework combining neural priors with efficient, physically based curved-ray light transport. Our key insight is to leverage a spatiotemporal feature-plane neural network to generate a smooth cubic B-spline field, which allows efficient querying of the refractive index and its gradient in forward ray tracing while utilizing the spline's differentiability for efficient adjoint optimization in backward ray tracing. Our framework matches or improves the reconstruction accuracy and unseen-view generalization of both grid-based and neural baselines, and trains faster than the neural ones. We demonstrate its versatility on simulated and real data through background-oriented schlieren tomography in air and water, dynamic gradient-index optimization, and joint reconstruction of water surfaces and of objects under moving water.

---


### 261. [All Strong Chess AIs Are Alike: Evidence for the Platonic Representation Hypothesis](https://arxiv.org/abs/2612.09309)

**<font color=#1a73e8>作者：</font>** David Litman, Terrence J. Sejnowski  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> The Platonic Representation Hypothesis posits that as neural networks become more capable, their internal representations converge toward a shared model of the world that generated their data, regardless of architectures, objectives, or modalities. Chess is a natural testbed: positions have ground truth value, and public models differ widely in training data, training objective (human imitation, self-play, distillation), architecture (square-token transformers, a convolutional network, a transformer that reads the position as text), and size. We began with the hypothesis that outcome-trained networks would build better machinery to recognize tempting blunders than imitation-trained ones. This prediction failed. The decodability of blunders from a model's activations follows playing strength, not training regime. We then directly tested the convergence of representations: (i) In middle layers, nearest neighbors are shared by each pair of models. (ii) A single learned linear map stitches the early layers of one model into the late layers of another, including a convolutional neural network stitched with a transformer, and the stitched models remain strong. (iii) Highly similar attention heads are learned independently across square-token transformers. (iv) Two networks with different architectures and data grow increasingly aligned with each other as they train. Together, these results indicate that strong chess models, however built, converge on a shared internal representation of the board, evidence for the Platonic Hypothesis in a controlled domain. Whether expert human brains converge on the same representations is an important open question, with early brain imaging evidence suggesting they do.

---


### 262. [ECOS: Exploration-Calibrated On-Policy Self-Distillation](https://arxiv.org/abs/2612.09310)

**<font color=#1a73e8>作者：</font>** Chengxiang Huang, Haopeng Zhang, Rui Dai 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> On-policy self-distillation (OPSD) provides dense token-level supervision on a student's own trajectories. Reward extrapolation strengthens this supervision by amplifying teacher--student log-probability gaps, producing more discriminative targets that can improve student learning. However, we observe that training with extrapolated targets can be highly unstable across random seeds, with some runs collapsing within only a few training steps. Further analysis reveals a consistent signature of these failures: the entropy of the student's generation drops abruptly, sampling becomes nearly deterministic, and the model produces short, degenerate outputs. To mitigate this instability, we introduce \textbf{E}xploration-\textbf{C}alibrated \textbf{O}n-policy \textbf{S}elf-distillation (ECOS). ECOS estimates each extrapolated target's effect on generation entropy, preserves targets whose entropy reduction remains consistent with the teacher, and recalibrates those that would reduce entropy too aggressively. Experiments across fifteen task--scale settings show that ECOS achieves superior task performance with improved cross-seed stability.

---


### 263. [Global Identifiability of Shallow Kolmogorov-Arnold Networks](https://arxiv.org/abs/2612.09318)

**<font color=#1a73e8>作者：</font>** Marco Fronzi  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We prove a global identifiability theorem for scalar-output, real-analytic Kolmogorov-Arnold networks with one hidden layer. Suppose a representation with $m\ge 2$ hidden nodes and $n\ge 2m+2$ inputs satisfies a rank condition on three disjoint input blocks, and no outer function is a polynomial of degree at most two. Any analytic one-hidden-layer representation of the same function on the same input box with at most $m$ hidden nodes then has exactly $m$ nodes. The two representations agree up to hidden-node permutations, affine changes of hidden coordinates, and compensating additive constants. The outer functions are identified on the attained hidden ranges. Mixed third derivatives identify the hidden-node profiles through a tensor decomposition; mixed second derivatives reconcile the scalings across the input blocks. Examples with affine and quadratic outer functions exhibit additional symmetries outside the hypotheses. The main theorem is formalised in Lean 4.

---


### 264. [LURIA: Cognition-Aware Anatomy-Guided JEPA for Neurodegenerative Representation Learning](https://arxiv.org/abs/2612.09329)

**<font color=#1a73e8>作者：</font>** Ayantika Das, Azad Singh, Ankit Kumar 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Alzheimer's disease (AD) is diagnosed through cognitive assessments of memory, orientation, executive function, language and visuospatial ability, yet structural brain changes begin years before these tests detect decline. MRI models can capture this early atrophy, but they typically learn general structural representations without identifying which changes matter for cognition. Cognitive domains depend on distinct brain regions, such as the medial temporal lobe for memory and the frontal cortex for executive function, so regional atrophy reflects domain-specific decline. We present LURIA, a joint-embedding predictive architecture (JEPA) that learns anatomical and cognitive representations from structural MRI. Alongside anatomical tokens for early-affected regions, LURIA adds one cognitive token per domain. These tokens learn from cognitive assessments during pretraining, yet LURIA requires only MRI at inference. Trained on ADNI and evaluated without refitting on held-out ADNI and external AIBL subjects, LURIA improves AUROC over the strongest MRI foundation model by 5.5% and 6.1% for cognitively normal (CN) versus mild cognitive impairment (MCI), and by 14.2% and 20.3% for MCI versus AD. It also has the lowest MMSE and CDR-global error on AIBL. Token analysis reveals a clear division of roles: anatomical tokens contribute most to distinguishing CN from MCI, whereas cognitive tokens contribute most to distinguishing MCI from AD. By linking brain structure to cognition, LURIA moves MRI-based AD assessment toward earlier detection and more accurate staging.

---


### 265. [Bootstrap Methods: Algorithmic Stability and Risk Bounds](https://arxiv.org/abs/2612.09341)

**<font color=#1a73e8>作者：</font>** Aoli Yang, Yunwen Lei, Andreas Christmann  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Bootstrap learning trains base learners on resampled datasets and aggregates their outputs, but existing stability and risk analyses have largely been developed for a single base algorithm. This paper gives a common argument-stability and optimization analysis for several base learners. Each branch is trained on a bootstrap sample, and replacing one observation affects a branch through its random multiplicity in that sample. We bound the $\ell_1$- and $\ell_2$-argument stability of the averaged model from the exact binomial moments of this multiplicity, and separate the within-branch and cross-branch contributions. These bounds control the generalization gap. The optimization error of the bootstrap method is controlled by the optimization error of the base learner on each bootstrap sample, together with a bootstrap discrepancy. The discrepancy is a generalization gap with respect to the bootstrap indices and is controlled by argument stability in those indices. Combining the two estimates yields excess risk bounds for bootstrap SGD, bootstrap local SGD, and bootstrap ERM. For convex smooth losses, bootstrap SGD and bootstrap local SGD attain rates of order $1/\sqrt{n}$, where $n$ is the sample size. Under regularized strong convexity, bootstrap SGD and bootstrap ERM attain rates of order $1/n$, while bootstrap local SGD attains a rate of order $1/n$ (up to a log factor), with a linear computational speedup in the number of machines under suitable conditions.

---


### 266. [PSyncNet-2D: Parameter-Conditioned FNO Experts with Self-Attention Fusion for Two-Dimensional Reservoir Flow Prediction](https://arxiv.org/abs/2612.09346)

**<font color=#1a73e8>作者：</font>** Átila Ambrósio Luna, Mateus Martins de Lima, Eduardo Gildin 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We present PSyncNet-2D, a modular surrogate framework for predicting two-phase flow in two-dimensional reservoirs across multiple physical parameters. It extends the ParameterMelody/Expert-Attention paradigm from one-dimensional scalar fields to full spatial grids. We train three Fourier Neural Operator (FNO2d) experts, each on a sweep of one parameter: permeability ($K$), the water Corey exponent ($n_w$), or the mobility ratio ($M = \mu_o/\mu_w$). A Transformer-based fusion network combines expert predictions by treating each grid cell as a token, enabling global spatial interactions across the reservoir. Each expert also receives a structural well-geometry channel (WELL_MAP) that encodes injector and producer locations as a spatial prior. On 50 Latin hypercube sampling (LHS) test cases, including 26 cases with $n_w > 3$ (outside the training range), PSyncNet-2D achieves a mean relative $L^2$ error of 0.41% on saturation fields and a median R2 of 0.918 for recovery-factor predictions. It reduces mean $L^2$ error tenfold compared with the expert-mean baseline. The model also generalizes to unseen Corey exponent values, indicating its ability to predict beyond the single-parameter training distributions.

---


### 267. [Learning to Inherit: Distillation-Resilient Watermarking for Text-to-Image Diffusion Models](https://arxiv.org/abs/2612.09348)

**<font color=#1a73e8>作者：</font>** Yaopeng Wang, Huiyu Xu, Zhibo Wang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Text-to-image (T2I) diffusion models are increasingly accelerated through knowledge distillation, which transfers the generative capability of a multi-step teacher model to an efficient student with substantially fewer sampling steps. However, this capability transfer also enables adversaries to derive unauthorized models from protected checkpoints, posing a growing intellectual property risk. While model watermarking provides a practical means of tracing such unauthorized derivatives, existing approaches typically encode ownership evidence as trigger-dependent behaviors or signals attached to individual generations. Such ownership evidence can be substantially weakened after diffusion distillation because these designs do not explicitly account for which watermark properties are preserved during teacher--student transfer. We analyze diffusion distillation from a distributional perspective and identify that watermark properties consistently manifested in the teacher's regular generation behavior repeatedly participate in teacher--student alignment and are therefore more likely to be inherited by the student. Based on this insight, we propose Hereditary Distributional Watermarking (HDW), which embeds a weak frequency-domain statistical property into regular generation for inheritance and amplifies the same property under a private trigger for ownership verification. HDW further aggregates the inherited statistical evidence across multiple generations to enable reliable verification despite post-distillation signal attenuation and sampling variability. Extensive experiments across representative diffusion distillation methods demonstrate that HDW enables reliable post-distillation ownership verification, achieving AUCs of 0.95 and 0.94 on DMD2 and PD, respectively, while preserving generation quality and remaining robust to common image perturbations.

---


### 268. [Learning Transferable Channels for Exact-Budget Domain Generalization in Cross-Subject EEG Emotion Recognition](https://arxiv.org/abs/2612.09349)

**<font color=#1a73e8>作者：</font>** Qiang Wang, Liying Yang, Jiayun Song  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Cross-subject electroencephalography (EEG) emotion recognition aims to generalize models trained on source subjects to unseen target subjects without target-domain calibration. Existing domain generalization methods address inter-subject shifts through representation learning while retaining full-channel inputs, which may preserve redundant or subject-specific signals and increase acquisition costs. To address these limitations, we propose TACL-DG, a transferability-aware channel learning framework that learns a fixed subset of $K$ channels from source data to achieve exact-budget domain generalization. Specifically, TACL-DG constructs source-to-source meta-transfer tasks in which the predictor is adapted on one source subject and evaluated on the remaining subjects, thereby learning channel utility based on cross-subject transferability. To enforce an exact channel budget, a straight-through estimator enables end-to-end optimization of a discrete hard Top-$K$ mask, allowing channel transferability to be evaluated under the resulting $K$-channel input structure. Furthermore, we introduce a Pareto gradient aggregation strategy to coordinate the transfer optimization directions induced by diverse source subjects. Once trained, the learned channel subset is used to prune the input space and corresponding model parameters, yielding a sparse predictor without target subject adaptation. Experiments on three benchmark EEG datasets demonstrate that TACL-DG achieves competitive performance using only 12 fixed channels, substantially reducing EEG acquisition requirements while lowering FLOPs by approximately 56\% on 62-channel datasets.

---


### 269. [Learning Multi-Turn Search with Sibling Action Values in Partial Trees](https://arxiv.org/abs/2612.09357)

**<font color=#1a73e8>作者：</font>** Yutong Li, Yiqun Zhang, Peidong Wang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> In multi-turn question answering, a search agent uses retrieved text to decide what to search for next and when to answer. When training gives only reference answers, final correctness gives little guidance on which searches to reinforce. Information Gain-based Policy Optimization (IGPO) compares confidence gains across trajectories for the same question, where later turns often start from different evidence. We move credit to the local decision point: at each visited history, we sample five actions and assign credit relative to their siblings. We expand only part of the tree: answers use exact match (EM), expanded searches take their children's mean value, and pruned searches before the final turn use a calibrated confidence proxy. Frozen-model tests show that confidence measures the answerability of the full decision state (thought, query, and passages) rather than document fact coverage alone: within a parent group, it reliably ranks higher-accuracy branches even with identical audited facts or a fixed thought, revealing the limits of document-only state modeling. Across seven test sets (51,713 questions), our step-500 policies reach 46.78 macro EM (53.23 micro EM) at 3B and 51.50 macro EM (57.19 micro EM) at 7B, outperforming all four baselines.

---


### 270. [Precision-Weighted Visual-Language Reranking for Visual Place Recognition: A Controlled Evaluation](https://arxiv.org/abs/2612.09360)

**<font color=#1a73e8>作者：</font>** Azwad Raza Chowdhury  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Visual-language fusion can improve visual place recognition (VPR), but its benefit depends on the reliability of the visual and language signals. We evaluate Precision-Weighted Fusion (PWF), a source-calibrated reranking method that derives query-specific visual-language weights from visual Statistical Uncertainty (SU) and an analogous language uncertainty (LU) within the visual candidate set, without learning a separate fusion network. Parameters are calibrated only on MSLS-val and then frozen for evaluation on MSLS held-out, AmsterTime, and Nordland-aligned using EigenPlaces and CosPlace backbones. PWF improves retrieval in selected settings but does not consistently outperform source-tuned constant fusion or a tuned sigmoid-gated baseline. A post-hoc target-oracle constant-weight envelope further shows that most adaptive results can be matched or closely approached by a dataset-specific constant weight. LU predicts language-ranking error on AmsterTime and MSLS, whereas no corresponding association remains on Nordland after candidate-set positive count is accounted for. Overall, the results do not establish a consistent advantage for uncertainty-based adaptive weighting or the proposed LU statistic across the evaluated configurations.

---


### 271. [CamPrompt: Camera-Controlled Video-to-Video Generation from Text Prompt](https://arxiv.org/abs/2612.09374)

**<font color=#1a73e8>作者：</font>** Xinhao Liu, Kan Chen, Yuan Zhong 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Controlling camera motion is essential for video generation, as it offers creators a powerful cinematic tool for shaping visual narratives. However, existing camera-controlled video generation models rely on complex and opaque control formats that are inaccessible to everyday users. In this work, we introduce CamPrompt, a video-to-video generation model that enables natural camera control through a single text prompt. Given a source video, its caption, and a simple text instruction describing the desired camera motion (e.g., "Turn the camera to the right."), CamPrompt re-shoots the video from a novel camera trajectory specified by the instruction. We annotate a high quality multi-camera video dataset with natural language descriptions of camera movement for training, and design a novel dense prompt conditioning strategy and a text-camera alignment module for effective control. Extensive experiments show that CamPrompt attains strong visual quality and accurate camera control, with a 6.7% decrease in FVD compared to the state-of-the-art approach while generalizing robustly across complex instructions. CamPrompt represents a step toward more user-accessible and intuitive controlled video generation.

---


### 272. [Closing the Replay-Policy Loop: Adaptive Replay Curriculum and Future-Guided Policy Optimization for Online Goal-Conditioned Reinforcement Learning](https://arxiv.org/abs/2612.09383)

**<font color=#1a73e8>作者：</font>** Xuerui Wang, Haodong Lu, Jintao Rong 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In long-horizon sparse-reward tasks, online goal-conditioned reinforcement learning (GCRL) agents may struggle to escape a prolonged cold-start regime, even as newly collected trajectories continue to accumulate in the replay buffer. This challenge raises two coupled questions: which trajectories in the replay buffer are more informative at the agent's current learning stage, and how should actions be evaluated when rewards are sparse and delayed? We present ARCPO, an online feedback framework in which Adaptive Replay Curriculum and Future-Guided Policy Optimization operate within a unified replay-policy loop. The replay curriculum first prioritizes trajectories with broader achieved-goal coverage to encourage exploration. As training proceeds, the curriculum shifts its emphasis toward trajectories with higher goal-related progress. The pace of this shift adapts to the agent's recent success rate from rollout history. Future-guided policy optimization combines dense supervision from future outcomes with reward-grounded value estimation, allowing reachable-future information and task rewards to jointly inform the evaluation of current actions and steer the policy towards higher-value actions despite sparse and delayed reward feedback. Across 16 navigation, manipulation, and locomotion tasks from Gymnasium-Robotics and JaxGCRL, ARCPO improves learning efficiency and final success rates over existing baselines, with the largest gains on long-horizon mazes and challenging manipulation tasks.

---


### 273. [EgoMax3D: Evidence-Guided Correction of High-Uncertainty Joints for Egocentric Full-Body 3D Reconstruction](https://arxiv.org/abs/2612.09386)

**<font color=#1a73e8>作者：</font>** Lu Dong, Junwen Wang, Ling Bao 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Egocentric full-body 3D reconstruction from head-mounted multi-view fisheye cameras is key to scalable robot learning from human demonstrations, yet remains challenging due to severe self-occlusion, strong foreshortening, and existing datasets dominated by standing and walking, which leave rare postures under-represented. Prior methods either regress the pose and never revisit its errors, or release uncertain joints to a motion prior that makes them plausible but not necessarily correct. We propose EgoMax3D, a coarse-to-fine framework that repairs a regressed pose with independent evidence, concentrating the correction on the joints the regressor is uncertain about. The first stage regresses the full-body pose, a posture class, and per-joint uncertainty from native fisheye images, with posture-aware resampling so that rare postures are learned. The second stage inverts this estimate to a shallow noise level with a flow-matching prior and re-samples it under the guidance of 2D joint detections and a SLAM gravity-aligned floor, while a keep term protects what was already accurate, followed by a short temporal optimization. We also contribute MaxFullBody, a real-world egocentric dataset of 2.89M frames from two types of head-mounted rigs, covering diverse daily postures such as sitting, with ten-class posture labels, motion-capture SMPL-X body ground truth, and zero-floor SLAM. On MaxFullBody, EgoMax3D consistently outperforms existing methods across multiple metrics, and experiments on EMHI further validate the effectiveness of this design.

---


### 274. [Hilbert Watermarking: Balancing Generative Fidelity and Robustness via Structured Frequency Perturbation](https://arxiv.org/abs/2612.09392)

**<font color=#1a73e8>作者：</font>** Xin Guo, Yunqi Xue, Huajie Chen 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Injecting watermarks into the initial latent noise before the diffusion process has emerged as a promising solution for protecting intellectual property (IP) in AI-generated images. Meanwhile, watermarks can also be viewed as a distributional constraint imposed on the initial latent noise, where stricter constraints on the initial noise can compromise the generative fidelity and complicate the recovery of the watermark's bit messages. Also, they are vulnerable to corruption when the quality of images is degraded during propagation. To address these two problems, we introduce \textbf{Hilbert Watermarking}. First, in the Fourier domain of the initial noise, our method follows a Hilbert curve through a selected mid-to-high frequency region and pairs adjacent Fourier coefficients along the curve. Each bit is encoded in the phase difference of a selected pair using the minimum required rotation, and the coefficient magnitudes are unchanged. This induces a slight perturbation to the initial noise and preserves high visual fidelity. Second, our method encodes each bit multiple times at different positions along the Hilbert curve and searches over rotations to restore their positions during decoding. This enables robust multi-bit recovery after image transformations or quality degradation. We prove that pairing adjacent coefficients along the Hilbert curve allows the encoded bit to be recovered when DDIM inversion changes both phases similarly. This behavior is further demonstrated experimentally among adjacent Fourier coefficients during DDIM inversion. Extensive experiments across diverse stable diffusion models show that Hilbert Watermarking preserves high visual fidelity and outperforms existing methods in watermark verification, multi-bit recovery, and robustness under diverse attacks.

---


### 275. [Self-Correcting Extraction from Handwritten Forms via External Verifiers](https://arxiv.org/abs/2612.09404)

**<font color=#1a73e8>作者：</font>** Costas Mavromatis, Vassilis N. Ioannidis, Nathaniel Weir 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> In production intelligent document processing (IDP), extraction determines whether a downstream business process can proceed. In insurance servicing, handwritten identity fields must reconcile with a carrier's system of record (SoR) before a transaction can auto-advance rather than enter human review, so a single misread character can turn a processable document into a manual-review case. We present Self-Correcting IDP, a verifier-guided extraction loop for documents whose critical fields must satisfy a downstream business check. After an initial read, the model revisits the fields that fail validation, re-reads them on the page image, proposes a bounded set of plausible alternate reads, and tests them against a verifier that returns match/no-match verdicts without revealing stored values. In a controlled production pilot on 172 low-confidence documents, where the verifier is a carrier SoR with more than two million records, the loop increased auto-advance by 29 percentage points (88% relative) and mean anchor exact match by 28%, relative to the same single-shot reader and business gate. Offline, across five model backends, it reaches 93.2-97.6% field exact match, versus at most 76.2% for single-pass extraction. On 100 synthetic two-million-record databases, it raises correct-record acceptance from 69% to 95% with wrong-record acceptance below 1%.

---


### 276. [MUSS: Multi-Attribute Unlearning for Safe and Scalable Drug Recommendation](https://arxiv.org/abs/2612.09419)

**<font color=#1a73e8>作者：</font>** Qingxiong Yi, Yuyuan Li, Xiaohua Feng 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Modern drug recommendation systems provide essential clinical support, but their reliance on sensitive Electronic Health Records (EHRs) introduces privacy risks that necessitate attribute unlearning. Unlike traditional domains, medical applications require attribute unlearning to maintain exceptionally high recommendation performance, as any degradation in accuracy potentially leads to fatal clinical accidents. This performance requirement is further complicated by the nature of EHR data, which contains multiple sensitive attributes that must be efficiently unlearned to ensure privacy. Therefore, two fundamental challenges arise: i) CH1: how to maintain the high recommendation performance, thereby preventing medical accidents and ensuring patient safety, and ii) CH2: how to achieve efficient multi-attribute unlearning, thereby scalably eliminating the privacy risks in EHR this http URL address these challenges, we propose MUSS, a Multi-attribute Unlearning framework for Safe and Scalable drug recommendation, consisting of two stages. Stage I (Representation Decomposition) applies a score-aligned decomposition to patient embeddings, restricting updates to an orthogonal residual component while bounding score perturbations to provide theoretical control over recommendation utility. Stage II (Joint Defense) constructs a multi-attribute-aware HSIC metric that captures the joint dependence between multiple attributes and patient embeddings, allowing us to reduce their collective inferability from patient embeddings in a single step, thereby achieving efficient multi-attribute unlearning. Extensive experiments on two real-world datasets under this shared adapter protocol demonstrate the effectiveness of our framework.

---


### 277. [Beyond Encoder Tokens: Learning Query Prefixes for Autoregressive Editing](https://arxiv.org/abs/2612.09421)

**<font color=#1a73e8>作者：</font>** Shawn Chen, Dongyang Jin\textsuperscript, Yancheng Bai 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Autoregressive (AR) models have shown strong scalability and promise for unified multimodal generation, yet extending them to image editing remains challenging. Existing methods typically prepend discrete VQ tokens or visual foundation model (VFM) features as conditioning prefixes. Both choices inherit the bidirectional dependency structure of an encoder, while the AR backbone decodes under a fixed causal order. Whether the prefix would also benefit from a causal dependency has rarely been tested directly. Through a controlled comparison under the same token budget, we find that causally ordered learnable queries outperform both an encoder prefix and bidirectional queries in fidelity and consistency. Building on this finding, we propose LePA, a Learnable query Prefix method for Autoregressive image editing. LePA uses learnable queries that read source-image and instruction features under a causal order among themselves, yielding a compact semantic prefix. It then refines the prefix by repeatedly passing it through shared Transformer blocks and aggregates the intermediate query states with adaptive exit weights. LePA can be applied to both next-token and next-set AR paradigms without modifying backbone architectures. Extensive experiments across controllable generation and instruction editing benchmarks show that LePA consistently improves conditional consistency over prior prefilling methods in both paradigms, demonstrating the benefit of our learned query prefixes for autoregressive decoding. All the code will be released.

---


### 278. [Pseudo-depth-assisted medical image segmentation via branch-specific and shared expert adaptation](https://arxiv.org/abs/2612.09427)

**<font color=#1a73e8>作者：</font>** Xuanyu Hu  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Variations in lesion size and shape, together with poorly defined boundaries, complicate medical image segmentation. We propose a framework that processes each original image and its offline-generated pseudo-depth map in separate branches with a shared, frozen DINOv2 encoder. Image-level sparse routing selects from branch-specific multilayer perceptron experts and shared spatial experts with parallel paths for residual feature adaptation. At each scale, spectral correlations determine the channel weights for bidirectional feature fusion. A U-shaped decoder generates the segmentation output. We conducted comparative and ablation experiments on the ISIC 2018 skin lesion segmentation dataset. Supplementary evaluations covered breast lesion segmentation in ultrasound images and endoscopic polyp segmentation. Binary foreground segmentation on a compiled CT dataset was evaluated as an exploratory task. For each task, we report the mean and sample standard deviation across three independent training runs with fixed data splits. On the fixed ISIC 2018 evaluation set, the method achieved a Dice similarity coefficient of $(89.74 \pm 0.32)$% and a 95th-percentile Hausdorff distance (HD95) of $(20.39 \pm 0.75)$ pixels. Compared with the 2D nnU-Net configuration evaluated in this study, the mean Dice score was 1.19 percentage points higher and the mean HD95 was 3.71 pixels lower. These results support the use of image-derived pseudo-depth as an auxiliary representation for skin lesion segmentation without acquiring separate depth measurements.

---


### 279. [NanoFold: Designing Reproducible Protein Structure Benchmarks through Principled Sampling](https://arxiv.org/abs/2612.09436)

**<font color=#1a73e8>作者：</font>** Chris Hayduk, Krithik Ramesh  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Protein structure prediction has advanced rapidly, supported by a flourishing ecosystem of open-source AlphaFold (AF)-style systems. Isolating which architectural and training choices drive these gains, however, remains difficult. Production-scale training is computationally prohibitive and not reproducible outside well-resourced labs, and the public training corpora carry structural biases that compound in parameter- and compute-constrained regimes. To address these gaps, we introduce NanoFold, a compact, fixed-data benchmark for AF-style training studies, paired with a training codebase designed for controlled head-to-head comparison. NanoFold defines three tracks with held-out test labels, each targeting a distinct question: a limited track for sample efficiency, a research large track for whether early gains persist under additional optimization, and an unlimited track for best achievable performance under the fixed data budget. The train, validation, and test partition keeps MMseqs2 sequence clusters and PDB entries disjoint across splits to prevent leakage, and stratifies on structural metadata to keep distributions comparable, yielding 10,000 training, 1,000 public-validation, and 1,000 sealed-hidden chains. We verify the construction along multiple axes, including structural feature distributions, sequence-family coverage, and protein foundation model embeddings, alongside a randomization study over 1,000 alternative valid splits. Using NanoFold, we run experiments across training regimes and model scales up to 94M-parameter AF2-style and 368M-parameter AF3-style architectures, and find that the benchmark is learnable but unsaturated, scales predictably with budget, and separates training primitives. NanoFold makes architectural and training research in protein structure prediction more transparent, comparable, and reproducible at a compute-accessible scale.

---


### 280. [TRACE-FRL: Utility-Guided and Privacy-Aware Coordinated Exploration in Heterogeneous Personalised Federated Reinforcement Learning](https://arxiv.org/abs/2612.09439)

**<font color=#1a73e8>作者：</font>** Rafsan Jany, Muntasir Hossain, Maisha Rahman  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Objective: Federated offline reinforcement learning must learn from heterogeneous, decentralised logs without letting behaviour-support constraints push decisions towards actions with higher learned risk. We introduce TRACE-FRL, a risk-dominant federated conservative offline reinforcement learning framework, and evaluate it in a glucose-management case study.
Methods: Patients acted as federated clients. FedProx-based conservative Q-learning produced a risk-penalised reference policy (TRACE-Reference). Separate behaviour-support and one-step risk models fed a pointwise rule (TRACE-Safe) that accepts a supported alternative only if its frozen-model predicted risk does not exceed that of the reference action. Models were developed on 60 training, 15 checkpoint and 10 selection MetaboNet patients and confirmed once on 231 held-out patients (184,800 transitions) with five matched fitted Q evaluation (FQE) seeds and a patient-paired hierarchical bootstrap.
Results: TRACE-Safe exceeded the Behaviour policy by 1.27 FQE units (95% CI 0.24 to 2.28) and FedProx-CQL by 1.82 (1.63 to 2.04), and was non-inferior to TRACE-Reference. Mean predicted unsafe probability fell from 0.102 (Behaviour) to 0.073, a paired difference of -0.028 (-0.029 to -0.028). The rule raised support alerts in 1.27% of transitions, held the reference action in 1.26% and replaced it in 0.0092%; the maximum pointwise risk excess was zero, whereas forced support would have raised predicted risk in 1.26%. In pre-test stress scenarios it prevented 3986 of 3986 risk-raising forced replacements. All 13 integrity gates and 8 scientific signals passed.
Conclusions: Separating behaviour support from learned risk improved offline estimated value without increasing frozen-model predicted risk. Clinical, external and cross-domain validation remain necessary.

---


### 281. [Recover, Then Reinforce: Post-Training Distilled World Models for Long-Horizon Interaction](https://arxiv.org/abs/2612.09450)

**<font color=#1a73e8>作者：</font>** Chuyang Ke, Nikhil Vemuri, Kuangxiao Gu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> World models enable interactive generation by evolving virtual environments in response to user actions. While traditionally driven by discrete controls, real-time video-to-video world models support richer interactions by continuously responding to visual inputs. Such interactions can span long horizons, requiring the generated world to remain consistent with the input. However, these behaviors are often sparsely represented in training data and fragile in aggressively distilled autoregressive generators. Mode-seeking distillation can suppress rare interaction trajectories, leaving successful behaviors inaccessible to reinforcement learning; supervised fine-tuning on the few-step model can degrade generation quality. We introduce Recover, Then Reinforce (RTR), a two-stage post-training framework for enhancing long-horizon interactions in distilled autoregressive models. The recovery stage fine-tunes the non-distilled teacher on interaction data and transfers the resulting task vector to the distilled generator, making successful interactions reachable without redistillation. The reinforcement stage optimizes the recovered generator using its own rollouts through Dual-horizon Autoregressive Video Policy Optimization (DAVPO), which estimates each chunk's advantage at two horizons: short-horizon credit captures its immediate consequences, while long-horizon credit captures its impact over the remainder of the episode. We evaluate RTR on Lucy, a real-time video world model, across three interaction scenarios: ball interaction, cat following, and punching bag interaction. RTR reduces trajectory error by 73.6%, 67.8%, and 21.3% over the baseline. Live deployments demonstrate that these improvements persist during real-time interaction.

---


### 282. [Entropy-Guided Transformer for Non-Uniform Image Deblurring](https://arxiv.org/abs/2612.09459)

**<font color=#1a73e8>作者：</font>** Cap Dang Xuan Kiet, Tat-Jen Cham  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Many prior-related solutions to blind image deblurring rely on their estimated blur priors to precisely eliminate image blur. However, these methods tend to oversimplify the problem by ignoring spatial variability and the diversity of blur kernels, leading to significant performance drops in real-world scenarios. Recently, some methods have attempted to estimate an independent non-uniform blur kernel distribution by flow-based models at the pixel level, but they overlook the importance of global dependency. More specifically, some parts of images that are texturally rich are more informative than the flat patches, making the information used for the inverse problem not spatially consistent. In this paper, we propose to learn the conditional distribution of a kernel at a position given the distribution of kernels at densely textured patches. We accomplish that by exploiting a transformer-based model to estimate the kernels in an easy-to-hard order. Such order allows our model to prioritize patches that can provide the greatest constraint for possible kernels and achieve the greatest confidence in prediction (e.g., densely-textured regions). To accomplish this, we introduce an entropy score, which can reflect the uncertainty of kernel estimation at each pixel. Extensive experiments on standard benchmarks show that our method achieves state-of-the-art performance in both quantitative and qualitative evaluations, with excellent generalization to non-uniform deblurring tasks.

---


### 283. [BPRL: A Behavioral State Representation for Reinforcement Learning](https://arxiv.org/abs/2612.09473)

**<font color=#1a73e8>作者：</font>** Ron Tohar, Gilad Katz, Achiya Elyasaf  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Building a reinforcement-learning (RL) system typically begins with implementing the environment as an object-oriented simulator, from which the programmer manually derives the agent's observation by deciding which variable values to expose. This raises two issues. First, the manual derivation is error-prone and must be redone for every new environment. Second, the result is a static snapshot of what is currently true, not of where the system is in its behavioral progression: a door may be open, but the agent cannot tell whether it was closed before or required a key to unlock it. We present BPRL (Behavioral-Programming Reinforcement Learning), a model-driven approach that addresses both issues. We specify the environment in Behavioral Programming (BP), a scenario-based modeling paradigm, as a set of behavioral threads (b-threads), each implementing one behavioral aspect, e.g., door locking or key possession. The same model is dual-used: executing the b-threads drives the environment dynamics, and reading off each b-thread's current synchronization point automatically yields the agent's observation, with no manual derivation and a single source of truth that cannot drift out of sync. Moreover, this observation is dynamic rather than static: each dimension records where a behavior is in its lifecycle (e.g., locked -> unlocked -> open), exposing temporal structure that a flat variable snapshot cannot. Environments are built by composing a small set of reusable behaviors, and the observation scales automatically with the model. Across six MiniGrid environments of increasing difficulty and two RL algorithms (PPO and A2C), the auto-derived representation consistently matches or substantially outperforms the conventional hand-built grid input without any manual feature engineering, and often learns tasks that the grid baseline fails to solve.

---


### 284. [Online Inventory Optimization via Data-driven Offline Simulation](https://arxiv.org/abs/2612.09479)

**<font color=#1a73e8>作者：</font>** Yuchen Hao, Feng Xu, Jianqiang Hu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Inventory managers often tune parameterized replenishment policies online as operational data accumulate. Each update requires evaluating candidate policies, yet the data record only the costs of the policy in use. Evaluating a candidate by running it in the real system takes up operating periods and incurs real costs whenever the candidate is suboptimal. The challenge is thus to optimize the policy along a single trajectory of the real system while keeping these experimentation costs low. We embed a data-driven offline simulator in the evaluation step of online policy optimization. The simulator computes the costs a candidate would have incurred under the observed realizations of uncertainties. It requires no distributional estimation, and accommodates temporally correlated demand and random lead times. For a fully backlogged (s,S) system, we show that the evaluation error decays uniformly over the policy domain as data accumulate, so the guarantee also covers candidates chosen adaptively from the same data. Under the same gradient-based update rule, evaluating candidates with the simulator yields a faster convergence rate than evaluating them by deployment. Numerical experiments further show smaller final optimality gaps and lower variability across runs. In operational systems with known dynamics and exogenous uncertainty, managers can build a simulator from operational data to evaluate alternative policies. Embedded in online optimization, the simulator allows the policy to be updated every period without deploying candidates for evaluation. Managers thus reach better policies faster and at lower experimentation cost.

---


### 285. [Domain-Knowledge-Guided Hybrid Framework for Children's Gait Visual Analysis](https://arxiv.org/abs/2612.09489)

**<font color=#1a73e8>作者：</font>** Yu Sun, Zixuan Wang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> This report presents our solution to the CVPR 2026 AI for Children Challenge (CV4CHL), which focuses on children's gait visual analysis from 2D keypoint sequences. The challenge comprises two tracks: Edinburgh Visual Gait Score (EVGS) prediction (Track~1) and gait pattern classification of Bilateral Spastic Cerebral Palsy (Track~2). We propose a domain-knowledge-guided hybrid framework that bridges clinical biomechanical expertise with data-driven machine learning. Our approach features five key components: (1)~a hierarchical data cleaning pipeline with double-pass temporal smoothing and per-joint outlier detection to handle inherently noisy pediatric keypoint data; (2)~clinically-informed feature engineering that maps keypoint sequences to biomechanically meaningful joint angles; (3)~a hybrid prediction strategy that fuses machine learning with rule-based clinical heuristics at the decision layer; (4)~cross-track knowledge transfer that leverages EVGS predictions as discriminative features for gait classification; and (5)~a cross-version ensemble mechanism that exploits prediction diversity from heterogeneous feature engineering pipelines. Through systematic experimentation across 14 solution versions, we derive 12 empirical laws governing small-sample clinical machine learning, revealing that data cleaning quality and domain knowledge integration are the primary drivers of generalization, while cross-validation and competition feedback can rank model variants differently under possible distribution shift. Our best recorded competition submission received a combined feedback score of 0.6664 under the then-used evaluation protocol; we distinguish this from the organizers' later standardized re-evaluation.

---


### 286. [Bridging Geometry and Parameters: Asymmetric Prior Distillation for Aerodynamic Operator Learning](https://arxiv.org/abs/2612.09491)

**<font color=#1a73e8>作者：</font>** Han Xiao, Zhenzhong Wang, Yujiao Yang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Predicting high-fidelity physical fields over complex 3D geometries is critical for engineering design. Existing methods mainly rely on point clouds or meshes, leaving parameters such as dimensions and angles underused. Geometry describes what an object looks like, while these parameters directly indicate how its design changes. Processing the two sources in the same way can obscure the small but important signal carried by the parameters. We propose a framework that processes geometry and parameters asymmetrically, allowing each to contribute according to what it describes. Parameters first help the model identify geometric regions related to the current design change, connecting global changes with local physical responses. In the reverse direction, the overall shape helps the model understand how these parameters should affect the current object. This directed interaction preserves geometric detail while making parameter information more useful for field prediction. Our method achieves strong performance on DrivAerNet++ and competitive results on AirfRANS, with robust generalization and physical consistency.

---


### 287. [Unlocking the High-Noise Regime for Faithful Real-Image Recoloring](https://arxiv.org/abs/2612.09492)

**<font color=#1a73e8>作者：</font>** Yuntong Li, Hengxing Liu, Hainuo Wang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recoloring real images requires effective color changes while preserving object structure, texture, and material appearance. Training-free differential editing methods like FlowEdit can achieve more complete color changes in high-noise regime, but struggle to preserve consistency with the source image. To address this challenge, we reinterpret differential editing methods as target generation with an implicit source correction, revealing its role in preserving source image details. Building on this finding, we propose RecolorFlow, the first training-free and inversion-free method for real image recoloring. RecolorFlow retains the source correction and shares spatial attention from the source branch with the target branch to preserve attributes that should remain unchanged. This enables effective and fidelity recoloring in the high-noise regime. In addition, we use intermediate features to obtain a coarse object mask, restricting edits to the target region. We also construct Recolor-Bench, which covers diverse objects and scenes, to evaluate recoloring effectiveness and content preservation. Experiments demonstrate that RecolorFlow achieves effective recoloring while maintaining content consistency. The code and benchmark will be released at this https URL.

---


### 288. [From Unified Scene Tokens to Adaptive Gaussians for Compact 3D Reconstruction and Understanding](https://arxiv.org/abs/2612.09495)

**<font color=#1a73e8>作者：</font>** Renhe Zhang, Jiabao Xu, Jie Sun 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Existing feed-forward methods for joint 3D reconstruction and scene understanding face a fundamental trade-off between representation compactness and reconstruction accuracy: pixel-wise predictions produce substantial cross-view Gaussian redundancy, while a small set of global queries imposes a fixed-capacity bottleneck that limits local detail and geometric fidelity. To address this trade-off, we propose USTAG, a feed-forward framework that maps Unified Scene Tokens to Adaptive Gaussians for joint 3D reconstruction and scene understanding. We first construct local scene tokens and establish many-to-one associations from these tokens to instance queries, enabling each token to jointly encode local appearance, 3D geometry, and instance semantics. We then introduce token consolidation under joint geometric and instance constraints, which identifies and merges spatially proximate cross-view tokens with consistent instance identities into compact unified scene tokens. Finally, we propose complexity-aware adaptive Gaussian decoding, which generates Gaussians with adaptive numbers and scale ranges for each unified scene token according to regional complexity. This design reduces primitive redundancy in simple regions while preserving sufficient representational capacity in complex regions, yielding an adaptively compact 3D Gaussian representation that jointly supports novel-view synthesis, depth estimation, and instance-level scene understanding. Extensive experiments show that, using only approximately 7% as many Gaussians as pixel-wise joint methods (9K vs. 131K), USTAG achieves comparable or superior overall performance on joint 3D reconstruction and scene understanding. Under equal or lower Gaussian budgets, USTAG also significantly outperforms existing query-based joint methods.

---


### 289. [EXPO2: Performant Expressive Policy RL That Works Out of the Box](https://arxiv.org/abs/2612.09497)

**<font color=#1a73e8>作者：</font>** Perry Dong, Kevin On, Junik Bae 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> For reinforcement learning (RL) with expressive policies, such as diffusion and flow-matching policies, to be practical, it must be both performant, reaching high success with few environment samples, and easy to use, working out of the box without per-task tuning. EXPO made progress toward both by training the expressive policy only with a stable supervised objective, while a lightweight edit policy and Q-based selection improve on its samples. We view EXPO as alternating between an improvement step, which searches for better actions, and an amortization step, which distills them into the expressive policy. Because amortization can only be as good as the actions it imitates, performance is determined by the improvement step. That step, however, relies on the critic's value estimates, which are prone to errors such as overestimation bias, and a stronger improvement step is more likely to exploit the errors in critic learning. We propose EXPO2, which trains several edit policies, each with its own critic ensemble. Each set nominates its best action, and the nominees are scored by the critics of all sets. Because each executed action must also be valued highly by critics that did not propose it, selection is less able to exploit any single critic's errors, enabling a stronger improvement step. Across 10 challenging sparse-reward tasks, EXPO2 is 1.9x more sample efficient than EXPO and 2.9x more sample efficient than the next strongest prior method.

---


### 290. [Efficient Inference-Time Scaling for Text-to-Image Flow Models](https://arxiv.org/abs/2612.09505)

**<font color=#1a73e8>作者：</font>** Shivank Saxena, Dhruv Srivastava, Aishwarya Agarwal 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Inference-time scaling (ITS) improves text-to-image (T2I) diffusion models by generating several candidates from different noise seeds and selecting the one that best matches the prompt. However, ITS is expensive because each candidate must be fully denoised and decoded by the VAE before it can be scored. ITS is also limited by its verifier, common verifiers do not reliably score complex compositional prompts, which are the prompts where ITS is needed most. We propose Fortuna, an efficient ITS framework that addresses both problems. Fortuna estimates the clean latent at an early denoising step and scores candidates directly in the latent space, using a lightweight mapper that adapts an image verifier to latents. Only the selected candidate is fully denoised and decoded. To improve scoring, we fine-tune a CLIP-based verifier with preference-based training on synthetic data with hard negatives. Fortuna has two variants: Fortuna-P scores all candidates in parallel, and Fortuna-S scores them one by one and stops at the first candidate above a score threshold. Experiments on GenEval and DrawBench show that Fortuna improves compositional generation at a fraction of the computational cost. With FLUX.1-dev, our lightweight verifier outperforms an 8.8B vision-language verifier by 6.8%, and Fortuna-P and Fortuna-S reduce inference time by 71% and 90% compared with standard ITS.

---


### 291. [What Makes a Changing Robot Stay the Same? Identity Anchors in Modular Reconfiguration](https://arxiv.org/abs/2612.09509)

**<font color=#1a73e8>作者：</font>** Lingyun Chen, Qing Xiao, Zhennan Yi 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> A modular robot may keep changing without being fully replaced. This flexibility raises a design question: what makes a changing robot remain the same robot? To explore this, we conducted hands-on co-design workshops using prototyping materials. Thirty-four participants designed and reconfigured robot concepts across study/work, chores, and social/leisure scenarios. We found the same parts could be reorganized into what participants considered different robots, while substantial bodily changes could remain within one robot's continuity. Based on participant feedback, we identified three kinds of "identity anchors": bodily anchors in recognizable physical features, functional anchors in imagined purposes and characteristic ways of acting, and relational anchors in anticipated personality and shared history. Participants drew identity boundaries by prioritizing, combining, and navigating tensions among these anchors. We characterize how participants conceptualize identity continuity under modular reconfiguration, and propose design directions for identity-preserving modularity.

---


### 292. [SPoC: Training-Free Selective Positional Control for High-Resolution Remote-Sensing Diffusion](https://arxiv.org/abs/2612.09512)

**<font color=#1a73e8>作者：</font>** Yiheng Wang, Qing Zhou, Zhiyuan Zhao 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> High-resolution remote-sensing synthesis is important for jointly depicting wide-area layouts and fine-grained infrastructure, but directly training diffusion transformers at such resolutions is prohibitively expensive because self-attention scales quadratically with image tokens. Training-free resolution promotion through RoPE extrapolation alleviates this cost. RoPE divides Q and K channels into pairs associated with different spatial frequencies, yet existing methods correct the full pair set regardless of Q/K activity and leave image-token K/V undifferentiated across regions. This overlooks unequal RoPE-pair activity, directional geometry, and regional variation in structural complexity. To address these limitations, we propose SPoC, a training-free method that selectively adjusts positional encoding and attention during inference. SPoC identifies consistently active RoPE pairs in Q/K interactions and selects a compact active-pair bank. Within the bank, SPoC calibrates RoPE phases through frequency blending and uses local structural cues to guide separate height and width responses. Finally, SPoC increases the K/V contribution of informative regions through blockwise relevance-uncertainty routing. Across six high-resolution generation settings spanning $1536 \times 1536$ to $2560 \times 2560$ (2.4--6.6 megapixels), SPoC achieves state-of-the-art performance, with increasingly pronounced gains at higher resolutions.

---


### 293. [On Approximating Universal Representations with Local Orthogonal Atlases](https://arxiv.org/abs/2612.09518)

**<font color=#1a73e8>作者：</font>** Alex Junho Lee  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Independently trained vision, 3D, event, and handcrafted encoders often capture compatible semantics of the same physical world, yet aligning their frozen descriptors via one global metric-preserving map routinely fails. We show that across curved manifolds, post-hoc metric alignment is generally local under two obstructions. First, scalar mismatch ($\Delta S \neq 0$) forbids smooth global state-preserving isometry, while 2-slice curvature mismatch ($\Delta\kappa \neq 0$) scales relative-holonomy radius as $|\Delta\kappa|^{-1/2}$. We separate this curvature mismatch from linear stretch via tangent-subspace Relative Polar Holonomy. Second, physical observation null-spaces collapse distinct states onto indistinguishable measurements, imposing an encoder-invariant information ceiling. Within these bounds, we construct coordinate-free spherical atlases pairing local rotations (Latent-SO) with a parameter-free polar midpoint (Latent-PG) that preserves non-collapsing null-space conditioning and single-dot-product retrieval. Curvature-guided layer selection, split-conformal sizing, and Sinkhorn-EM bootstrapping further address curved layers, chart budgets, and unpaired scenes. Experiments across analytic manifolds, 11 foundation models, indoor 6-DoF ScanNet++, and multi-sensor outdoor and 2D city-grid benchmarks verify the curvature scaling laws and demonstrate accurate cross-modal retrieval, stable hub inversion, and effective off-route outlier suppression without target coordinates.

---


### 294. [ParS3R: Feed-Forward Part-Aware Hierarchical Semantic 3D Scene Reconstruction](https://arxiv.org/abs/2612.09524)

**<font color=#1a73e8>作者：</font>** Tianchi Luan, Yuze Wang, Yue Qi  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Part-aware hierarchical semantic 3D reconstruction seeks to recover scene geometry together with nested semantic regions across object-to-part granularities. However, existing methods either require per-scene optimization or assume access to pre-existing 3D models. To bridge feed-forward reconstruction and scene-level object-to-part understanding, we propose ParS3R, a framework for multi-granularity semantic 3D reconstruction. Because geometry-oriented features provide insufficient appearance cues for distinguishing fine-grained parts, we introduce a geometry-appearance dual-stream representation that grounds semantic prediction in stable 3D structures while incorporating complementary appearance cues. Furthermore, to address view-inconsistent segmentation masks and maintain coarse-to-fine semantic consistency, we develop a hierarchical contrastive training scheme that aligns multi-view and multi-level supervision within a shared 3D space. We also introduce PartScene, a scene-level benchmark with variable-depth object-to-part annotations and a granularity-aligned evaluation protocol for indoor and outdoor scenes. Extensive experiments show that ParS3R substantially improves 3D region recovery across coarse, medium, and fine semantic granularities, with particularly pronounced gains at fine-grained part levels. The project page is at this https URL.

---


### 295. [Dual-Space Discrepancy Sampling for Explainable Federated Active Learning](https://arxiv.org/abs/2612.09536)

**<font color=#1a73e8>作者：</font>** Ying-Peng Tang, Chao Ren, Xiaoli Tang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Rule-based explainable federated learning exposes a collaborative model's decision process through two complementary channels: the latent representation from which explanations are constructed and the predictive distribution that determines classification. Its reliance on costly, decentralized annotations, however, limits deployment. Federated active learning reduces label demand, but existing criteria typically emphasize predictive uncertainty and overlook the semantic representation underlying rule construction. These channels capture distinct deficiencies: predictive uncertainty can miss explanation-relevant discrepancies, whereas latent discrepancy can miss disagreement in final decisions. We therefore introduce Federated Model-Aware Discrepancy Sampling (FedMADS), which jointly compares local and global models in both channels to identify unresolved client-federation discrepancies. An information-bottleneck decomposition motivates an acquisition score combining latent Kullback-Leibler divergence with predictive cross-entropy. We prove that the observable top-$b$ batch achieves a conditional-score value within an explicit gap of the oracle and matches the oracle batch under a score-margin condition. Experiments on six explainable federated learning benchmarks show that FedMADS improves model accuracy with fewer queries, achieves the highest checkpoint mean in 11 of 12 rule-oriented IID comparisons, and improves rule-level performance under Dirichlet label skew.

---


### 296. [Self-Cleaning Diffusion Models](https://arxiv.org/abs/2612.09537)

**<font color=#1a73e8>作者：</font>** Adrian Rodriguez-Munoz, Adam Klivans, Antonio Torralba 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We present Self-Cleaning Diffusion, a principled and effective framework for training diffusion models from heterogeneous data. In many domains, high-quality data is scarce or expensive to collect, while low-quality and out-of-distribution (OOD) data is abundant. Leveraging these ubiquitous samples is critical for scaling generative models. Still, principled techniques remain elusive, leaving practitioners to rely on simple heuristics such as high-quality finetuning or explicit quality conditioning. Self-Cleaning Diffusion bridges this gap by decoupling data correction from prior learning. We first train a transport map between the abundant OOD and the limited in-distribution samples. We then train an unconditional generative prior on a mixture of the few in-distribution samples and noisy versions of the transported points. Crucially, this noise injection prevents learning errors in the transport map from propagating to the generative prior. Theoretically, we demonstrate that transporting OOD samples towards the empirical proxy reduces the distance to the underlying distribution under mild assumptions. Empirically, we achieve state-of-the-art results across a diverse range of settings, from mitigating synthetic corruptions to increasing diversity and transcending dataset quality.

---


### 297. [A Crop Is a Camera Change: Auditing Preprocessing-Induced Geometry Drift in Feed-Forward 3D Reconstruction](https://arxiv.org/abs/2612.09540)

**<font color=#1a73e8>作者：</font>** Tingshuo Zhang, Yibo Liu, Shukai Zhang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> AI systems can now take a handful of photos of a scene and work out where each photo was taken from and what the scene looks like in 3D. Before the photos reach such a system, they are routinely cropped or resized to fit its input. This seems harmless, but it is not: cropping a photo changes its geometry, as if it had been taken with a different camera. We test whether two leading systems account for this. They handle centered crops well, but when each photo is cropped off-center at a different position, their estimate of which way each camera is pointing becomes 3-5 degrees less accurate. The cause is where the picture sits in the frame, not the content that was cut away: keeping every pixel and only shifting the picture makes the errors even larger. To measure this fairly, we build a simple procedure that records every crop and compares the results in the original photo's coordinates. The fix is equally simple: undoing the recorded crop before the photos go into the system recovers most of the lost camera accuracy, without retraining. Comparing the system's answers under different crops also reveals when it has gone wrong, without knowing the correct answer. In short, a crop is a camera change and should be treated as one.

---


### 298. [Visara: Lesion-Aware Ordinal Learning for Diabetic Retinopathy under Heterogeneous Supervision](https://arxiv.org/abs/2612.09542)

**<font color=#1a73e8>作者：</font>** Shubham Mishra, Saumya Agarwal, Pabitra Biswas 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Visara is a model for grading diabetic retinopathy and segmenting retinal lesions from color fundus photographs. Training these tasks jointly is difficult because pixel-level lesion annotations are scarce and disease grades are unevenly represented. We use a retinal foundation model for severity estimation and a second vision encoder for spatial features. The model learns from images with different annotation types through masked losses, auxiliary lesion supervision and an objective that penalizes errors around moderate disease. We train on FGADR and MMRDR and evaluate a fixed checkpoint across six datasets. The model reaches a quadratic weighted kappa of 0.853 on FGADR validation. On APTOS2019 and DDR, the area under the receiver operating characteristic curve for referral remains approximately 0.91, although agreement on the five severity grades declines. These results expose a difference between detecting referable disease and assigning its severity under dataset shift.

---


### 299. [When Does Task Alignment Survive Distribution Shift? A Controlled Low-Rank Feature Synthesis Benchmark](https://arxiv.org/abs/2612.09556)

**<font color=#1a73e8>作者：</font>** David Yang, Lucas Tierney, Nathan Madden 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Auxiliary prediction tasks can support feature synthesis, but their usefulness may depend on representation capacity and the reliability of paired supervision. Motivated by generation-aligned understanding in multimodal medical synthesis, we isolate these factors in an eight-dimensional linear Gaussian benchmark with four content factors and four nuisance factors. A frozen rank-constrained encoder is estimated from auxiliary supervision and a linear decoder is subsequently fitted on a disjoint, small labelled set. Across 20 independent seeds, clean content-aligned supervision at rank four yields target RMSE 0.2938 under the training correlation and 0.4088 under reversed content-nuisance correlation, compared with 0.5443 and 1.1361 for nuisance supervision. Replacing 90% of auxiliary content labels with randomly reassigned rows increases the reversed-correlation error to 0.7045. The advantage is not universal: at rank two a direct target-trained representation outperforms aligned supervision, while at full rank the methods yield nearly identical errors. These results illustrate the interaction of objective alignment, pairing quality, and capacity in a transparent feature-level experiment, rather than establish a medical image generation system or a new learning architecture.

---


### 300. [Time-Aware Wasserstein Autoencoders via the Noise Outsourcing Lemma](https://arxiv.org/abs/2612.09563)

**<font color=#1a73e8>作者：</font>** Zhizheng Liang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Wasserstein autoencoders (WAEs) combine reconstruction with aggregate-prior matching to learn latent representations. We propose a time-aware Wasserstein autoencoder (TAWAE) that uses auxiliary noise to parameterize the encoder and reconstructs clean data along a Gaussian perturbation path. The reconstruction combines a branch without explicit time conditioning and a time-conditioned branch; an MMD penalty regularizes the latter's latent code. A multi-step sampler starts from Gaussian noise and repeatedly applies the reconstruction map. We analyze its continuous limit and distributional error, including the bias that can remain when the initial noise is held fixed. The model supports general nonnegative reconstruction costs and conditioning on labels or metadata. A conditional version classifies inputs by comparing label-dependent reconstruction costs. TAWAE achieves FIDs of 3.56 on CIFAR-10, 4.26 on CelebA-64 and 2.94 on MNIST. The classifier improves on the compared generative classifier on all three distribution shift benchmarks.

---


> [!TIP]
> 当前位于：**251-300**（第 6/14 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | **251-300** | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-600](./part-12.md) | [601-650](./part-13.md) | [651-679](./part-14.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
