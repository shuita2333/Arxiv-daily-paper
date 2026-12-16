# 📦 其他研究 | 2026年12月17日

> 本类共 **288** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**201-250**（第 5/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | **201-250** | [251-288](./part-06.md)

---

### 201. [SSP-DINO-Net: Spatial-Spectral and Polar-Frequency Enhanced DINOv3 Network for UAV-to-Satellite Cross-View Geo-Localization](https://arxiv.org/abs/2612.24413)

**<font color=#1a73e8>作者：</font>** Weidong Huang, Zhou Yang, Pu Wang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> UAV-to-satellite cross-view geo-localization provides an alternative for autonomous UAV positioning in Global Navigation Satellite System (GNSS)-denied environments. However, disparities in imaging scale and field of view induce shifts in local spatial structures and frequency statistics, while UAV heading variations alter the spatial organization of visual features, degrading cross-view matching accuracy. Moreover, conventional task-specific models often require extensive annotated data and prolonged training. To address these challenges, this paper proposes the Spatial-Spectral and Polar-Frequency Enhanced DINOv3 Network (SSP-DINO-Net). A remote-sensing-pretrained DINOv3 backbone is employed, with parameter updates restricted to its final two Transformer blocks. A Zero-Init Spatial-Spectral Adapter (ZSSA) refines patch-level representations through local spatial interactions and frequency modulation, with zero-initialized residual scaling limiting perturbations to pretrained features during initial adaptation. A Polar-Frequency Aggregator (PFA) organizes local features in radial-angular coordinates and extracts angular Fourier magnitude responses to improve descriptor stability under heading variations. Experiments on UAV-VisLoc and SUES-200 demonstrate that SSP-DINO-Net outperforms most representative state-of-the-art methods across diverse cross-view imaging conditions. Further evaluations demonstrate high retrieval accuracy under limited training samples and reduced training budgets, highlighting its data efficiency and training effectiveness.

---


### 202. [Align What Matters: Selective Source-Oriented Audio-Visual Alignment for Sound Source Localization](https://arxiv.org/abs/2612.24416)

**<font color=#1a73e8>作者：</font>** Wongyu Lee, YoungBin Kim, KunHo Heo 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Sound Source Localization (SSL) aims to identify sound-emitting regions in an image given an audio-image pair. Most existing approaches encode the entire audio signal into a single global representation and align it with local visual features via contrastive learning. However, real-world audio signals contain semantically heterogeneous components, such as background noise and ambient sounds, which are often not visually grounded in the scene and are indiscriminately treated as alignment signals in conventional frameworks. This results in alignment ambiguity, leading to unstable audio-visual correspondence and degraded localization performance. To address this, a two-component learning framework is introduced to selectively regulate the contribution of audio components to audio-visual alignment. Visual-Guided Selective Perception (VGSP) performs selective feature reweighting conditioned on visual cues, preserving scene-consistent audio candidates within the global audio representation while suppressing scene-irrelevant components. Building on these candidate representations, Coarse-to-Fine Semantic Alignment (CFSA) introduces a dedicated alignment objective that progressively enforces alignment consistency, encouraging audio components of the true sound source to form strong audio-visual correspondences. By explicitly controlling which audio components participate in alignment, the proposed framework enables stable and fine-grained audio-visual correspondence under heterogeneous acoustic conditions. Extensive experiments on six benchmarks (Flickr-SoundNet-Test, VGG-SS, Extended Flickr, Extended VGG-SS, AVSBench, and VPO) demonstrate strong and stable localization performance across diverse acoustic conditions, with consistent improvements over state-of-the-art methods in most settings. Project page: this https URL.

---


### 203. [Spectral and Directional Approximation in Sparse Variational Gaussian Processes](https://arxiv.org/abs/2612.24419)

**<font color=#1a73e8>作者：</font>** Huaiqi Xun  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> How many inducing variables does it take to approximate a Gaussian process posterior once the data are known? Under Gaussian noise, a single inducing subspace must capture a spectrum and approximate a vector. Let $L$ be the spectral mass missed by this subspace when each eigenvalue $\lambda$ of the noise-scaled covariance is weighted by $\lambda-\log(1+\lambda)$. Let $d$ be the distance of the posterior mean to the subspace in the posterior precision norm. We show that twice the optimal reverse Kullback--Leibler divergence lies between $L+d^2$ and $2L+d^2$, with both constants sharp. For noiseless inducing variables, $d$ is the largest error in a predictive mean over all linear queries of unit exact posterior variance. If the inducing variables can be arbitrary linear functionals chosen after observing the data, one real scalar beyond the covariance budget always suffices. With point evaluations, even a mean of tensor rank one can require as many inducing sites as there are observation sites. In a two-output Szegő process, varying the response alone gives exact separations at fixed covariance and tolerance. For integrated prior variance on a narrow band, sampling the outputs together can nearly double the cost. On six interconnect models, using the response in greedy point selection reduces posterior divergence in every case despite a larger covariance loss.

---


### 204. [CoFa-Plan: Compact Factorized World Models for Generative Visual Planning](https://arxiv.org/abs/2612.24422)

**<font color=#1a73e8>作者：</font>** Yilun Wu, Yunjian Zhang, Aobo Li 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Visual goal-conditioned planning depends on the state used for subsequent prediction and action construction. We present CoFa-Plan, a factorized world model and generative planner that carries physical corrections and predicted action consequences into subsequent computation. Training uses physical labels for configuration, dynamics, and relations. At deployment,the planner uses RGB observations, a goal image, and executed actions. Correction writeback retains jointly adjusted configuration, relations, and dynamics offsets in the recurrent state. Predicted-state decoding constructs each action chunk from the preceding chunk's predicted arrival state toward the next generated waypoint. We derive a weighted error decomposition for physical projection and test writeback under both training and rollout interventions. On shared Reacher paths, decoding each action chunk from its predicted arrival state raised selected-candidate success from 70% to 96% across two additional planner initializations. The compact system achieves 98.43% mean success across four environments and three independent training runs with approximately 6.6 million deployed parameters. On 250 long-horizon Cube-double tasks, the Large configuration achieves 81.2% success with a 53.22ms median end-to-end latency of a warmed first planning call.

---


### 205. [FlowQmap: Flow Matching with Training-Free Physics Consistency for Fast Multi-Parametric Quantitative MRI](https://arxiv.org/abs/2612.24425)

**<font color=#1a73e8>作者：</font>** Shiran Yu, Alin Achim, Mohammad Golbabaee  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Magnetic Resonance Fingerprinting (MRF) enables fast multi-parametric tissue mapping from a single, highly undersampled acquisition. However, its aggressive undersampling introduces severe aliasing artefacts into the reconstructed images. While learned image priors suppress this aliasing more effectively than classical methods, task-specific learning frameworks entangle the forward operator with the image prior within their network weights, requiring costly retraining for different acquisition settings. To address this, we present FlowQmap, a generative framework based on a flow-matching network trained to model patch-wise 3D MRF image priors decoupled from the downstream reconstruction task. Reconstruction is formulated via an operator-splitting scheme that allows training-free adaptation to different acceleration factors within one trajectory design. During inference, this task agnostic prior is integrated with nonlinear Bloch constraints and subject-specific k-space data consistency. Evaluated on in-vivo 3D MRF healthy brain scans with different acceleration factors, FlowQmap outperforms established MRF baselines in quantitative mapping accuracy. Furthermore, it demonstrates significant improvements over generic flow-based solvers in both reconstruction fidelity and runtime efficiency, underscoring the benefit of tailoring generative models to specialised MRF physics.

---


### 206. [How Reliable Are SHAP and LIME Explanations for Network Intrusion Detection? Stability, Faithfulness and Manipulability](https://arxiv.org/abs/2612.24426)

**<font color=#1a73e8>作者：</font>** Clement Amisi Fataki, Pierre Kasengedia Motumbe  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Security analysts increasingly receive SHAP or LIME explanations next to each intrusion alert, yet whether those explanations can be trusted is rarely checked. We present a reliability audit of post-hoc explanations for flow-based network intrusion detection systems (NIDS) along three axes: stability (to explainer randomness, small input jitter and model retraining), faithfulness (whether the highlighted features actually drive the detector) and manipulability (whether an adversary can make explanations lie). We evaluate TreeSHAP, KernelSHAP and LIME on Random Forest, XGBoost and MLP detectors trained on CIC-IDS2017, CSE-CIC-IDS2018 and UNSW-NB15. We introduce two NIDS-specific manipulation experiments: a scaffolding attack in which a dishonest detector hides the features it truly relies on from auditors, and an explanation-shifting attack in which an attacker applies bounded, increase-only changes to its own traffic so that the alert is still raised but its explanation points the analyst elsewhere. LIME's top-5 features changed between two runs with different seeds on 87-100% of alerts, and SHAP-LIME top-5 agreement was only J = 0.12-0.47. A scaffolded detector kept exactly the original macro-F1 while its hidden features appeared in the top-3 of at most 1% of LIME and 64% of KernelSHAP explanations (nine detector-dataset pairs), and increase-only traffic changes shifted the TreeSHAP explanation of up to 47% of still-detected XGBoost alerts. We release code and a reporting protocol (seed repeats, random-order faithfulness baselines and manipulation checks) that any NIDS study using SHAP or LIME can adopt.

---


### 207. [Social but Not Too Social: What Robots Reveal About the Gating of Human Social Behavior](https://arxiv.org/abs/2612.24428)

**<font color=#1a73e8>作者：</font>** Rebecca Ramnauth, Brian Scassellati  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Humans readily extend familiar social behaviors to technological systems. However, three decades of research in human-robot interaction suggest that robots may be particularly effective at eliciting these behaviors precisely because they are "social but not too social." Robots can elicit social behaviors less readily expressed with human partners, including behaviors they neither demonstrate nor explicitly teach, behaviors directed toward other people, and behaviors whose expression outlasts the robot's presence. These effects are not consistently reproduced by other technological modalities. We propose an interactional gating hypothesis whereby robots selectively recruit processes underlying human social behavior while modulating the conditions that regulate their expression. This account distinguishes the possession of social capacities from their behavioral expression. We outline four testable propositions and an interdisciplinary research agenda, with implications for understanding the mechanisms underlying human social behavior, assessing social capacities, and designing robots and supports that facilitate their expression.

---


### 208. [Multivariate Functional Approximation Neural Networks](https://arxiv.org/abs/2612.24439)

**<font color=#1a73e8>作者：</font>** Daniel Grzenda, David Lenz, Kyle Chard 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We present the Multivariate Functional Approximation Neural Network (MFANN), an architecture that combines the principles of multivariate functional approximation (MFA) with iterative optimization techniques from the neural network literature. MFA is a data modeling, compression, and visualization tool that uses the tensor product of B-spline functions to build continuous and differentiable representations of input data. We extend MFA to a stochastic, mini-batch optimization setting, periodically updating spline-based models rather than numerically solving for the representation. MFANN maintains the sparsity and finite support of MFA while enabling the stochastic mini-batch training used for neural networks. Our analyses show that MFANN models can competitively fit complex analytical functions and real-world scientific data, while exhibiting a distinctive spectral bias and locality induced by the underlying splines. We further show that MFANN is less prone to overfitting and to forgetting under shifts in its training data, both problems common to implicit neural representations.

---


### 209. [EgoAhead: Egocentric Human Motion Understanding with Joint Video-Motion Prediction](https://arxiv.org/abs/2612.24441)

**<font color=#1a73e8>作者：</font>** Jingyang Ke, You Zhang, Weihan Li 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Understanding and anticipating human motion from egocentric observations is a key task for proactive AR/XR and embodied assistants. Existing egocentric behavior understanding models are typically trained only to describe the current motion, while methods that narrate the wearer's future motion rely on precomputed 3D environment scene features, limiting their applicability in real-world settings. To address this gap, we introduce EgoAhead, a unified multimodal model trained jointly for motion narration and future video and pose prediction. EgoAhead extends a unified multimodal backbone with wearable pose and inertial inputs and a future-pose generation pathway, so that predicting future video frames and poses co-supervises a shared representation alongside language-based motion narration during training. At inference, the model can output language descriptions without generating video or pose tokens, preserving inference efficiency. EgoAhead outperforms baseline models on both current- and next-motion narration on the Nymeria benchmark and in zero-shot evaluation on Ego-Exo4D. Our findings demonstrate that multimodal generation supervision provides an effective way to strengthen egocentric behavior anticipation for wearable AI assistants.

---


### 210. [Coupled Weight Decay Inflates Forgetting in Continual Learning](https://arxiv.org/abs/2612.24452)

**<font color=#1a73e8>作者：</font>** Motaz Sabri  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In PyTorch, Adam(weight_decay=$\lambda$) adds $\lambda w$ to the gradient before Adam's per-parameter normalisation (coupled decay), whereas AdamW applies the decay after it. We show that in continual learning this one-argument difference changes measured forgetting by more than the gap between many methods. On 20-task Split CIFAR-100 with ResNet-18, coupled decay at $\lambda = 10^{-4}$ lowers final accuracy relative to AdamW by -4.2 points for experience replay and -15.9 for LwF over ten seeds. The gap survives per-optimiser learning-rate tuning, is larger in class-incremental learning, and persists when Adam's state is kept across tasks. We derive and test the main mechanism: parameters that receive a zero gradient, such as the output rows of past and future tasks in a shared head, are driven to zero at a rate set by the learning rate rather than by $\lambda$. With a frozen pretrained ViT, whose features cannot change, this alone lowers task-incremental accuracy from 95.4\% to 17.0\%, and restoring the rows recovers it. When the optimiser state is kept, erasure is delayed by a number of steps that we derive and confirm (median measured over predicted half-life 1.00). Decay on gradient-silent backbone parameters may explain part of the extra feature loss, and only at the largest $\lambda$. In the CGLB graph benchmark, its default coupled decay costs -32.2 points for the unprotected baseline, mostly through parameters that do receive gradients. We recommend decoupled decay, None gradients for inactive parameters, and reporting linear-probe accuracy alongside head accuracy.

---


### 211. [Geometry-Gated Selective Curation at the Edge: A Deployed Multi-Camera Pipeline for Smart Road-Infrastructure Surveys](https://arxiv.org/abs/2612.24454)

**<font color=#1a73e8>作者：</font>** G. Ramkumar, M. Karnekar  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Smart-city road-infrastructure monitoring depends on imagery gathered by survey vehicles, yet a rig that records continuously yields terabytes per day of which almost nothing is useful. A conventional NVIDIA DeepStream pipeline compounds this: it batches every sensor through continuous inference, writes every detection to disk, and reads frames only after the on-screen display has burned bounding boxes into the buffer. We instead move selection into the acquisition loop at the edge. A foveated cross-camera trigger uses a wide field-of-view detector to fire a co-mounted narrow-view 4K camera only when a target is fully framed and large enough, decoding it on 1.2 percent of frames rather than saturating the GPU. A four-stage curation cascade stores 35.5 percent fewer images than per-detection saving. A dual-branch graph tapped before the overlay yields clean, geotagged pixels. Deployed on a Jetson AGX Orin, the system curated 2,714 anomaly records into 1,750 images at 43- 58 W.

---


### 212. [ConFD: Concept-Driven Deepfake Detection](https://arxiv.org/abs/2612.24462)

**<font color=#1a73e8>作者：</font>** Yueying Gao, Dongliang Chang, Bosen Xie 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Deepfake detection is commonly formulated as a binary classification problem, where models produce real or fake predictions without exposing the underlying reasoning process. While effective, this formulation fundamentally limits interpretability and trust in high-stakes scenarios. Concept Bottleneck Models (CBMs) provide a natural formulation for model interpretability by introducing the concept layer. However, CBMs fundamentally break down in deepfake detection: the concept bottleneck collapses into a trivial proxy of the prediction under binary supervision, progressively suppressing instance-level forensic evidence and overlooking concept dependencies. We term this failure mode Concept Collapse. To address this issue, we propose ConFD, a concept-driven deepfake detection framework that enables structured reasoning with instance-level forensic evidence. We construct FF-Concept, a large-scale forensic concept library with 5,271 concepts organized into 507 evidence groups, and design a task-oriented pipeline with polarity-aware concept activation and concept relation modeling. Experiments demonstrate the proposed ConFD achieves state-of-the-art detection performance while providing trustworthy and intervenable explanations.

---


### 213. [Complete Causal Structure Identification with Background Knowledge is NP-hard in the Presence of Latent Variables](https://arxiv.org/abs/2612.24476)

**<font color=#1a73e8>作者：</font>** Tian-Zuo Wang, Zhi-Hua Zhou  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Maximal ancestral graphs (MAGs) characterize causal relations in the presence of latent and selection variables, and a partial ancestral graph (PAG) represents a Markov equivalence class of MAGs identifiable from observational data. Background knowledge (BK) can further resolve causal uncertainty by fixing additional marks (tails or arrowheads) in a PAG. Whether all invariant marks determined by a PAG and BK can be identified in polynomial time has remained a long-standing open problem, despite many orientation rules proposed towards it. We resolve this problem by proving that complete identification is NP-hard even for one BK arrowhead. Thus, unless $\mathrm P=\mathrm{NP}$, no sound and complete polynomial-time orientation rules exist for general BK. We also introduce two polynomial-time orientation rules that, together with existing rules, provide identification guarantees on partial mixed graphs compatible with local transformations, a class that includes all PAGs. With tail-only BK at any number of vertices, we can identify every invariant mark. With BK at one vertex, we can identify every invariant arrowhead in the graph and every invariant mark on edges containing that vertex. However, once BK specifies two arrowheads at two vertices (one at each vertex), deciding whether a circle at a BK vertex must be an arrowhead is coNP-hard. In computational experiments, the new rules recover additional arrowheads and tails on constructed examples, yet both rule sets still leave a remote invariant tail unresolved on the PAG constructed from the Fano hypergraph.

---


### 214. [Product-Level RPC Refinement from Sparse Local Bundle Adjustment for High-Resolution Remote Sensing Imagery](https://arxiv.org/abs/2612.24485)

**<font color=#1a73e8>作者：</font>** Xavier Bou, Roger Marí, Gabriele Facciolo 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Bundle adjustment is commonly used to refine Rational Polynomial Coefficients (RPCs) in optical satellite imagery. However, the large size of modern satellite products makes exhaustive correspondence extraction across the full image footprint computationally expensive, particularly when using modern learned matchers. Processing products as a dense collection of smaller crops makes individual matching problems tractable, but still requires correspondence extraction throughout the image footprint. Moreover, inaccurate initial RPCs and challenging viewing geometries can result in poor overlap between corresponding crops, further complicating local matching. In this work, we propose a spatially sparse RPC refinement framework that recovers a single corrected RPC model for each satellite product without requiring exhaustive correspondence extraction. We first estimate a global shift-and-scale correction to improve cross-product alignment and ensure sufficient overlap between local regions. Bundle adjustment is then performed independently at a sparse set of spatial locations. We reconcile the gauge ambiguity between the resulting local solutions to obtain spatially consistent geometric corrections, providing a single refined RPC model for each product. Experiments demonstrate that our method handles inaccurate initial RPCs and challenging viewing geometries while achieving accuracy comparable to dense crop-based refinement with a $2.5\times$ reduction in runtime. Our code is available at \textcolor{blue}{\hyperlink{this https URL} {this https URL}}.

---


### 215. [Film World Model: Films as Observations of Executable Worlds](https://arxiv.org/abs/2612.24488)

**<font color=#1a73e8>作者：</font>** Jialong Zuo, Haotong Zuo, Yongtai Deng 等 16 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Existing novel-to-film generation methods coordinate per-shot synthesis via descriptions and references. Lacking an explicit shared world, they reconstruct rather than inherit scene states across cuts. We instead reformulate this task as coupled world execution and observation, evolving a persistent story world and deriving every shot as a camera observation. To realize this paradigm, we propose Film World Model, which grounds film generation in explicit world simulation. From the input novel, our model constructs a dynamic world graph of evolving entity states and relations, and compiles it into global visual designs and scene-level execution-observation schedules. A 3D world simulator then executes these scheduled events along a unified timeline to render camera-specific proxy observations. These proxies govern spatial geometry, motion, and state outcomes, while reference images and text prompts supply appearance and performance cues, anchoring every synthesized shot in the persistent world. To systematically evaluate this capability, we further construct SceneWorldBench, a diagnostic benchmark probing world persistence across six dimensions in continuous multi-shot scenes. Extensive experiments demonstrate that our model substantially outperforms existing methods in maintaining spatiotemporal coherence from single-scene to full-novel adaptation.

---


### 216. [Hypergraph Few-Shot Learning with Vertex-Hyperedge Incidence Diagnosis and Risk-Conditioned Propagation](https://arxiv.org/abs/2612.24493)

**<font color=#1a73e8>作者：</font>** Renchu Guan, Kai Zhang, Yongrui Huang 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Hypergraph few-shot learning has attracted increasing attention for its ability to exploit higher-order relational structures under limited labeled data. Despite recent advances in hypergraph neural networks, several challenges remain. Existing approaches often rely on message passing in two stages without explicitly modeling propagation risks at the vertex--hyperedge incidence level. With scarce vertex labels, it is therefore difficult to determine how individual incidences should contribute to reliable predictions. Moreover, because incidences contribute to shared hyperedge representations, a locally adverse interaction can affect multiple connected vertices, while directly suppressing or removing suspicious incidences may inadvertently discard informative higher-order dependencies. Our counterfactual analysis with frozen models reveals substantial heterogeneity in the local effects of individual incidences, while removing a single incidence does not, on average, reduce local prediction loss. To address these challenges, we propose VISTA, a hypergraph few-shot learning framework with Vertex-Hyperedge Incidence DiagnoSis and Risk-CondiTioned PropAgation. Without altering the observed topology, VISTA explicitly models propagation risks at the incidence level. It leverages complementary contextual information within and across hyperedges to assess these risks, jointly constrains bidirectional propagation, and adaptively integrates the vanilla propagation path with a risk-conditioned corrective path. Extensive experiments demonstrate that VISTA achieves the best average rank across benchmarks and exhibits improved robustness to both random and adversarial incidence rewiring.

---


### 217. [Modular Counting in Fast-Weight Memories with Frozen Gradients](https://arxiv.org/abs/2612.24498)

**<font color=#1a73e8>作者：</font>** Yunhe Li, Haoyu Zhang, Tao Jiang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Mini-batch test-time training evaluates every gradient in a block at the same incoming weights. We ask how closely a memory can track one prototype per residue modulo $m$ and how many states it needs for exact prediction. We assume unit retention and a fixed write coefficient per symbol for counting. For fixed incoming weights, the next states for successive increment counts form an arithmetic progression, even with a nonlinear predictor. For two-token blocks and $m\geq 3$, we prove that the minimum worst-case tracking error is $\frac{1}{2}\sin(\pi/m)$ times the minimum prototype separation. We achieve this minimum with a two-dimensional memory whose prototypes form a regular polygon. At any fixed relative tolerance in $(0,1/2)$, the largest feasible block size grows as $\sqrt{m}$. With smooth convex losses and positive step sizes, exact counting requires at least $C+m$ reachable states for block size $C\geq 2$ and modulus $m\geq 2$. Our counter uses one scalar weight that takes exactly $C+m$ values. General smooth losses save one state only for parity with odd $C$. In a six-token test for linear memories, we relate the separation of intermediate states to the error in returning to the initial weights. Freezing gradients breaks a learned three-cycle even when we match the write coefficients. At modulus 13, both our two-dimensional construction and memories trained with random Fourier features counted correctly on test sequences of up to 4096 tokens. Only the construction met the one-step error target of one eighth of the minimum separation.

---


### 218. [Less Is More: Modern General Agent Paradigm](https://arxiv.org/abs/2612.24511)

**<font color=#1a73e8>作者：</font>** Zhai Wenjia  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Less is more. A modern general agent, we argue, owes its reliability not to a stronger model but to \emph{stronger constraint mechanisms and more restrained design}: one model loop, one tool-dispatch path, default-deny permissions, explicit budgets, durable state, and the discipline to defer---or delete---everything that cannot yet be kept correct. We ground that thesis in a retrospective over the full development history of two real repositories: a multi-user agent runtime (3{,}242 commits, 386 pull requests, $\approx$174k lines of Python) and a model gateway it depends on (187 commits, 45 pull requests, $\approx$48k lines of Go), with pull-request activity from 2026-10-15 to 2026-12-15. Mining commits, pull-request motivations, specification documents, and an engineering-requirements ledger, we (i)~define the \emph{minimal agent} as an agent loop plus tool-calling capability, layering the rest of the runtime by when it must arrive (before the first real user vs.\ deferrable) with the cost of each deferral; (ii)~extract an ordering methodology grounded in \emph{irreversibility~$\times$~recovery cost~$\times$~dependency} and validate it phase-by-phase against the actual timeline; (iii)~recast two dozen documented defects as twelve \emph{invariants} with symptoms, fixes, and transferable prevention mechanisms; and (iv)~publish the final capability set with an honest implemented/planned/not-built partition. We further distill the project's quality process---numbered requirement ledger, contract-guard tests, mutation-based self-verification, and multi-round independent review ---into a replicable methodology with its measured cost. Throughout the record, model-facing work is a thin minority: the changes that mattered were constraints added and surface removed. All claims are traced to commits, PRs, or file:line evidence.

---


### 219. [Comparing Neural Network Representations with Bayesian Prior Predictive Distributions](https://arxiv.org/abs/2612.24517)

**<font color=#1a73e8>作者：</font>** Sezan Oral, Heiko H. Schütt  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> How best to compare internal representations of neural networks remains a highly relevant unresolved question, even though numerous similarity measures have been proposed. Here, we extend and extensively evaluate a new measure based on a Bayesian perspective on linear readouts called BayesCompare. BayesCompare compares the prior predictive distributions of linear readouts from the representations using metrics or divergences for probability distributions. We evaluated BayesCompare with a suite of experiments using 6 popular architectures trained on ImageNet-1k, comparing BayesCompare against a wide range of existing methods, including Representational Similarity Analysis (RSA) and Centered Kernel Alignment (CKA). First, we quantify each method's ability to retrieve the corresponding layer from five instances of the same architecture. All methods can retrieve layers to some extent, but some metrics within BayesCompare improve layer retrieval over all existing methods. Second, we confirm that BayesCompare preserves the gradual change between representations throughout the network resulting from incremental operations of layers, to a similar extent as the existing methods. Third, we measure the methods' consistency under different random image sets and set sizes. All BayesCompare metrics provide highly reliable results even with only 50 input images, whereas RSA shows the lowest consistency. Fourth, we measure the correspondence between representational and functional similarity, measured by the similarity of linear probe predictions. Here, BayesCompare performs similarly to existing methods, but Jaccard distance and unbiased CKA perform noticeably better. We also analyze the effects of rank transformation and assess agreement across metrics. BayesCompare metrics are closely aligned with each other, but distinct from existing methods, suggesting that BayesCompare captures a different ...

---


### 220. [GaMEnhancer: Efficient Diffusion-Based Continuous Space-Time Video Super-Resolution with Content-Adaptive Gaussian Modeling](https://arxiv.org/abs/2612.24557)

**<font color=#1a73e8>作者：</font>** Shuoyan Wei, Feng Li, Man Liu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Diffusion models excel at plausible video generation and restoration, offering a promising approach for space-time video super-resolution (STVSR). However, extending these methods to arbitrary spatiotemporal resolutions remains challenging, as larger upscaling factors require denser target sampling grids, substantially increasing diffusion inference costs. This paper presents GaMEnhancer, a novel diffusion framework for efficient continuous STVSR with content-adaptive Gaussian modeling. Our key insight is to decode dense diffusion latents into a temporally continuous 2D Gaussian representation, enabling rendering at arbitrary spatiotemporal resolutions from shared latents with a fixed diffusion inference cost for a given canonical grid. Specifically, we propose a four-quadrant Gaussian construction mechanism that selects directional slots on a canonical spatiotemporal grid to adapt representation capacity to local content. Within this mechanism, directional offsets enable the adaptive placement of Gaussian centers, while a log-symmetric parameterization regularizes the covariance space for stable Gaussian modeling. To this end, we devise a specialized Gaussian decoder with a time-conditioned motion module that aligns neighboring features according to the relative query time, alongside lightweight branches for Gaussian slot activation and attribute prediction, supporting continuous STVSR. Extensive experiments across diverse benchmarks demonstrate the superiority of GaMEnhancer over state-of-the-art methods, with an inference speedup of over $47\times$ compared with VEnhancer.

---


### 221. [When Is Rank One Worst for Randomized Gradient Clipping?](https://arxiv.org/abs/2612.24559)

**<font color=#1a73e8>作者：</font>** Ruochong Zhang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We prove that a rank-one gradient spectrum simultaneously maximizes all tagged Gaussian privacy tests for randomized clipping in an explicit noise regime. The test changes curvature as the squared norm estimate varies, so convex order alone cannot identify the worst spectrum. By bounding the mean curvature under a tilted Gamma law, we establish the full majorization order for $k>4$ Gaussian probes and noise multiplier $\sigma$ satisfying $1/(12\sigma^2)\le 1-4/k$. In dimension at least three, a necessary bound for this order matches through first order in $1/k$. For Gaussian Hutch++, a residual spectral bound reduces the calibrated multiplier by a median of 6.07\% across 27 settings relative to a previous envelope and by 0.23\% relative to a plain sketch with matched leading matrix products. At one fixed setting, changing only the noise scale improves BBC News accuracy by 0.505 percentage points across twelve paired training seeds.

---


### 222. [On-the-Fly S3D: Online Open-Vocabulary Semantic 3D Reconstruction from UAV Imagery](https://arxiv.org/abs/2612.24560)

**<font color=#1a73e8>作者：</font>** Chunyu Dou, Yifei Yu, Tengfei Wang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Online semantic 3D reconstruction from UAV imagery is vital for time-critical applications, yet existing methods struggle to balance geometric precision, 3D semantic accuracy, and computational efficiency for large-scale UAV images. In this paper, we present On-the-Fly S3D, an online, near real-time framework for open-vocabulary semantic 3D reconstruction from UAV RGB images. Our approach first employs online SfM constraints to align monocular depth predictions into a global unified scale, enabling incremental TSDF fusion for online dense reconstruction. Concurrently, each newly incoming image's 2D semantic score maps derived from an open-vocabulary segmentation model are projected onto the reconstructed 3D geometry. By enforcing depth consistency and local visibility constraints during multi-view semantic fusion, we effectively suppress noise from depth errors and occlusions. Evaluated on three large-scale STPLS3D scenes, our On-the-Fly S3D achieves significantly superior semantic accuracy and higher processing speeds compared to existing online baselines. Project page: this https URL.

---


### 223. [CEDA: Cross-Exit Disentanglement and Prototype Anchoring for Unsupervised Cross-Domain Euphemism Detection](https://arxiv.org/abs/2612.24561)

**<font color=#1a73e8>作者：</font>** Mengxuan Li, Jie Sun, Qiyi He 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Euphemism detection aims to determine whether an expression is used euphemistically in context and is fundamental to content moderation. However, euphemisms evolve rapidly across topics and communities, making annotation for new domains costly and causing supervised models to degrade significantly under cross-domain transfer. Unsupervised cross-domain euphemism detection thus becomes essential, yet faces two key challenges. First, source-domain lexical shortcuts are entangled with transferable contextual-pragmatic cues; holistic alignment can thus preserve spurious correlations or discard euphemism-discriminative information. Second, without target-domain labels, class-level alignment relies on noisy pseudo-labels, which can distort the target semantic structure. To this end, we propose CEDA, an unsupervised cross-domain euphemism detection framework comprising two core modules. The cross-exit consensus residual decoupling module separates transferable semantics from domain-specific lexical information, suppressing erroneous transfer of source lexical shortcuts. The cross-exit prototype class anchoring module aligns target samples using source-domain class prototypes and reliability-weighted cross-exit soft consensus, thereby reducing pseudo-label noise and preserving class structures. Experiments on 56 directed transfer tasks across eight domains show that CEDA achieves 69.73\% average accuracy, outperforming the strongest baseline by 5.08 percentage points. Ablation studies and representation analyses further validate the effectiveness of CEDA.

---


### 224. [IwaPE: Symplectic Positional Encoding via the Iwasawa Decomposition](https://arxiv.org/abs/2612.24572)

**<font color=#1a73e8>作者：</font>** Zhongping Ji  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Rotary positional embeddings (RoPE) encode relative positions through rotations, while additive methods such as ALiBi and FoX explicitly control how attention decays with distance. Can we unify both mechanisms through a single transformation on the original head space, without extra dimensions or explicit bias matrices? We introduce \textbf{\IwaPE{}}, a positional encoding method based on the Iwasawa decomposition of the symplectic group $\Sp(2,\R)$. \IwaPE{} uses rotations to encode relative positions and shears to produce content-dependent distance penalties. Its contextual variant, \textbf{\IwaPE{}-Ctx}, further allows the model to adjust the effective distance between tokens based on the intervening context. We show that intermediate elliptic transformations reduce to rotations under unconstrained linear projections, while even small deviations from a pure shear can reverse the distance penalty at long contexts. Together, these results motivate a simple design that assigns each two-dimensional block to either a rotation or a shear. We also develop a fused Triton attention kernel that avoids numerical cancellation in BF16 without materializing quadratic bias matrices. On $124\text{M}$-parameter models trained on $1\text{B}$ FineWeb-Edu tokens, \IwaPE{} and \IwaPE{}-Ctx outperform RoPE, FoX, and GRAPE-AP in validation perplexity and average zero-shot accuracy. When extending the context from $2\text{K}$ to $16\text{K}$, \IwaPE{}-Ctx improves from $26.37$ to $24.94$ perplexity, while RoPE degrades from $28.10$ to $36.66$ and explicit-bias GRAPE-AP runs out of memory on a $24\text{ GB}$ GPU. During training, \IwaPE{} runs nearly twice as fast as GRAPE-AP with $46.9\%$ less peak memory.

---


### 225. [World Models for Visual Fusion: Persistent Scene Estimation under Sensor Degradation](https://arxiv.org/abs/2612.24587)

**<font color=#1a73e8>作者：</font>** Xilai Li, Lei Zhu  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Visual fusion seeks to recover a coherent physical scene from complementary sensors for dependable open-world perception. Existing methods fuse raw observations directly, causing dynamic degradations and multi-frame blackouts to entangle transient sensor faults with scene structure. Because physical scenes evolve under continuous causal dynamics while corruptions fluctuate locally, modeling the underlying world state offers a natural way to decouple reliability from scene representation. From this perspective, we present OmniSpec-World, a visual fusion world model that reframes registered image and video fusion as persistent causal scene estimation. A 2.54B-parameter 3D block-causal world model pairs Continuous Noise-Bridged Diffusion Forcing (CN-BDF) with six-block latent memory, mapping per-sensor reliability into adaptive noise phases to track scene dynamics across videos and stills while predicting missing modalities across blind outages without future frames. Guided by this world state, a modality-asymmetric zero-phase cascade passes clean streams through an exact bypass and restores degraded streams by clearing local interference before global scattering and illumination recovery, followed by signed band-bounded detail readout within source envelopes. Across clean stills, compound corruptions, full-length videos, sensor blackouts, and downstream perception, one unified checkpoint delivers strong fidelity, outage recovery, and semantic utility, while its frozen world encoder with lightweight readouts transfers across multi-focus, multi-exposure, and medical imaging.

---


### 226. [Spanning Capacity and the Quasipolynomial Cost of Proper Online Policy Learning](https://arxiv.org/abs/2612.24588)

**<font color=#1a73e8>作者：</font>** Gaoyuan Li, Yunsen Liang, Hongqi Shan 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We study the number of complete episodes needed to learn a policy whose value is within $\varepsilon$ of the best in a finite class with probability at least $1-\delta$. Spanning capacity $C$ measures how many state-action pairs the class can reach in one layer under common deterministic dynamics. For binary actions and horizon $H$, we prove that the minimax episode complexity over classes with $C\le H$ and at most $2^H$ policies is $H^{\Theta(\log H/\log\log H)}$ for fixed $\varepsilon\in(0,1/4]$ and $\delta\in(0,1/3]$. The lower bound holds even when one policy has value one, all other class members have value zero, and the learner may output any policy. We also determine the logarithm of the minimax complexity up to universal constants as the class size, accuracy, and confidence vary. Our algorithm learns which trajectory segments can be reused across policies. For finite classes of deterministic Markov policies with any finite action set, it uses a quasipolynomial number of episodes in $H$, $C$, and $1/\varepsilon$, with logarithmic dependence on class size and $1/\delta$.

---


### 227. [Securing Private 5G: Subscriber-Attributed Threat Detection and Response in Public Network Integrated Non-Public Networks](https://arxiv.org/abs/2612.24592)

**<font color=#1a73e8>作者：</font>** Rahul, Ayush Kant, Chandan Mishra 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Security in private 5G networks is a challenge, as enterprises may lack the tools that public network operators use to monitor and respond to attacks. In 5G networks, user traffic is GTP-U-tunneled and a UE's address identifies a subscriber only for a single PDU session, and payloads are encrypted. This makes it hard to associate a UE with any attack. We present KAVACH, that acts as a plug and play in the 5G core. It meters flows inside the UPF's network namespace after decapsulation, attributes every flow to an IMSI by querying the operator's NEF and BSF as an authenticated application function. Four metadata-only detectors are fused into a single alert, and a ReAct agent proposes throttles and blocks that a policy, held outside the model, must approve before they are applied and verified on the UPF. We evaluate KAVACH on a core operated by another team, with an srsRAN gNB and commercial Android handsets, over seven weeks of operation. Over 10.6 days of the final configuration, 96.4\% of the probe's 120,248 flows were attributed to an IMSI. Replaying 298,751 logged flows through the deployed build, the pipeline flagged 96.4\% of the flows in eight real port scans launched from handsets, alerting within the first 25 probes of each scan, with a false-positive rate of 0.92\% on 104,257 benign handset flows. In a virtual-interface benchmark on the same host, the native meter lost no packets up to 511\,kpps, a rate at which a tshark-based probe lost 97\%.

---


### 228. [ZK-HMC: Certifying Sequential Circuit Safety in Zero Knowledge](https://arxiv.org/abs/2612.24596)

**<font color=#1a73e8>作者：</font>** Sirui Shen, Emily Yu, Chenglu Jin  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Sequential model checking provides unbounded safety guarantees for stateful hardware, yet existing privacy-preserving hardware verification frameworks do not support such guarantees for gate-level design. In this paper, we present ZK-HMC, a privacy-preserving framework for certifying the unbounded safety of sequential circuits without revealing their proprietary transition logic. Building on secret-formula property checking, our framework extends zero-knowledge hardware verification from combinational equivalence checking to sequential model checking. ZK-HMC establishes safety by verifying public invariants against the committed private transition relation. Specifically, the protocol validates the invariant certificate by checking three UNSAT obligations corresponding to initialization, inductiveness, and safety. Turning this formulation into a complete privacy-preserving verification framework requires addressing three key challenges: binding witness circuits to the committed design, providing additional functional assurance, and reducing the cost of zero-knowledge refutation checking. We first propose a hierarchical zero-knowledge read-only memory (ZK-ROM) that binds refutations over reduced witness circuits to the complete committed design. For additional functional assurance, we develop ZK-Sim, a zero-knowledge satisfiability-checking protocol that supports simulation of the same committed circuit under multiple verifier-selected inputs. Finally, to improve efficiency, we optimize the VOLE-based zero-knowledge refutation proof by reducing private ZK-ROM reads from three to two per resolution step, lowering the commitment and memory-consistency checking overhead. We implement ZK-HMC and evaluate it on selected HWMCC'25 benchmarks. The results demonstrate the feasibility of ZK-HMC on sequential hardware designs, including circuits with up to 43,270 AND gates.

---


### 229. [Let It Beat with EchoCVDiff: Cross-View Generation of Full-Cycle Echocardiographic Videos from an Arbitrary Frame](https://arxiv.org/abs/2612.24597)

**<font color=#1a73e8>作者：</font>** Ruoyu Wang, Wenqi Ren, Yuning Cui 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Echocardiography captures complex, nonlinear cardiac motion, and acquiring and registering images from complementary views is costly and difficult. Generating a physiologically plausible video in another view from a single frame requires inferring both the target anatomy and its motion throughout the cardiac cycle. Existing cross-view generation methods typically rely on a video from the source view, whereas methods that synthesize a cardiac cycle from a single frame generally operate within the same view. We introduce EchoCVDiff, which unifies cross-view structure inference and full-cycle video synthesis. To our knowledge, EchoCVDiff is the first framework to generate a complete cardiac cycle in the apical two-chamber (A2C) view from a single apical four-chamber (A4C) frame acquired at an arbitrary phase. EchoCVDiff uses the estimated phase of the input frame to infer an end-diastolic left ventricular contour in the target view and samples a continuous sequence of contours over the cardiac cycle. The framewise contours and source image features then guide video diffusion, providing explicit control over ventricular geometry and motion during synthesis. Experiments on EchoXFlow and CAMUS show that EchoCVDiff outperforms leading baselines in video quality and produces left ventricular contours that closely match the reference contours. The source code and pretrained models will be publicly released upon acceptance.

---


### 230. [Diffeomorphic Neural Maps with Rational Quadratic Spline Couplings](https://arxiv.org/abs/2612.24616)

**<font color=#1a73e8>作者：</font>** Lok Ming Lui, Zhehao Xu, Daoping Zhang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Diffeomorphic maps are central to image registration, geometric modeling, and scientific computing. We develop diffeomorphic neural maps on the unit square by composing alternating monotone rational quadratic spline (RQS) couplings. Each layer predicts spline knots and positive slopes from the passive coordinate, and transforms the active coordinate through a rational quadratic spline. This construction guarantees global side-preserving bijectivity and analytical inversion. We prove that finite compositions approximate every orientation-preserving, side-preserving $C^2$ diffeomorphism of the square arbitrarily well in the $C^1$ norm, with a uniform depth bound over controlled classes. Our analysis covers passive-dependent moving knots and establishes $C^1$ approximation guarantees for neural coefficient predictors in both instance optimization and data-driven models. For a class of localized deformations of width $O(\ell)$, moving knots reduce the single-layer bin count needed for a fixed first-order accuracy from $\Theta(\ell^{-1})$ for static input knots to $O(1)$. Building on this framework, we introduce hyperRQS, an image-conditioned registration model combining multiscale feature pyramids, modulated coordinate predictors, and successive registration updates. Experiments on synthetic approximation tasks and cardiac cine-MRI registration demonstrate the approximation accuracy of the proposed framework and state-of-the-art registration performance with analytically invertible maps.

---


### 231. [An ECG-based Biometric Authentication System using Deep Learning](https://arxiv.org/abs/2612.24620)

**<font color=#1a73e8>作者：</font>** Peter Paul Oketta, Michael Ssengendo, Sudi Murindanyi 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Biometric authentication systems are critical for safeguarding sensitive user data and securing access to applications. However, widely used modalities such as fingerprints and facial recognition are highly vulnerable to spoofing because these traits can be easily replicated, and they often lack robust liveness detection. Electrocardiogram (ECG) biometrics are a promising alternative, offering inherent liveness detection, resistance to spoofing, universality, collectability, uniqueness, and permanence. Although previous research has achieved high accuracies on public datasets and wearable data, a gap remains in practical deployment in everyday biometric scenarios. This study bridges this gap with an end-to-end ECG-based biometric authentication system for mobile applications, using a wearable ECG device and deep learning. A Hierarchical Long Short-Term Memory (HLSTM) model trained on 3-minute ECG recordings from 60 individuals achieved an accuracy of 97% on our training dataset. On volunteer data, the system had a false acceptance rate (FAR) and false rejection rate (FRR) of 18% each for single-segment predictions at our best-performing threshold. To enhance reliability, we implemented a confidence system in our mobile application that votes across multiple segments, resulting in an improved FRR of 4.167% (1 in 24) and FAR of 6.667% (1 in 15) during real-world testing. Our findings validate the feasibility and reliability of wearable ECG-based biometric authentication and pave the way for its adoption as a secure and robust solution.

---


### 232. [SCILINEAGE, a Structural Framework for Survey Timing Audit, White Space Prediction, and Living Domain Genealogies](https://arxiv.org/abs/2612.24627)

**<font color=#1a73e8>作者：</font>** Haoyang Su  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Research in artificial intelligence now moves faster than static surveys can capture. As tens of thousands of preprints appear each year, the bottleneck is no longer writing prose for a known topic. Instead, two upstream problems must be solved. It must first be decided when and where a new survey is warranted. It must then be tracked how a domain evolves without erasing its history. Existing automated tools operate within a single static review. A fixed topic is assumed in advance, and flat outlines are rebuilt from scratch on each run. As a result, emerging areas are missed during early citation lag, and taxonomy continuity is lost across updates. To address both problems, SCILINEAGE is introduced as a structural framework operating above individual reviews. At the macro level, emerging domains are discovered and named from open scholarly structure without predefined categories. This discovery combines bibliographic coupling, researcher migration, survey coverage, and public ecosystem activity. Once a new area is detected, a living domain genealogy is maintained at the micro level. Epistemic triples are extracted from full manuscripts, leaves are refined by gated local splitting, and shared principles are linked across branches by retroactive lifting. Synchronized survey views are then compiled incrementally with verbatim verification. Across historical backtests, contemporary streams, and recent benchmarks, nascent domains are detected months ahead of survey waves. Meanwhile, taxonomic stability and verifiable attribution are preserved where static or full regeneration pipelines fail.

---


### 233. [SCProtoNet: Spatial and Channel Reconstruction Prototype Network for Real Time instance Segmentation](https://arxiv.org/abs/2612.24633)

**<font color=#1a73e8>作者：</font>** Zhou Fang, Hai Huang, Hong Chen 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Instance segmentation is a critical computer vision task for applications ranging from autonomous driving to medical imaging, but existing methods struggle to balance high-quality segmentation with real-time performance. While transformer-based approaches achieve state-of-the-art accuracy, they are computationally prohibitive for real-time applications, and lightweight alternatives often sacrifice precision on complex scenes. We propose SCProtoNet, a novel instance segmentation framework that achieves both high accuracy and real-time inference speed. Our key innovations are: (1) a Spatial and Channel Reconstruction Prototype Generation module that dynamically refines feature representations by integrating spatial and channel attention mechanisms, significantly improving boundary precision; and (2) a Simplified Bi-directional Feature Fusion module that adaptively balances semantic information with spatial details, enhancing multi-scale representation with minimal computational overhead. SCProtoNet leverages a Swin Transformer Tiny backbone with shifted window attention to efficiently capture hierarchical features without the quadratic complexity of standard transformers. Extensive experiments demonstrate that SCProtoNet achieves 32.3 Mask AP on COCO at 35.2 FPS, outperforming existing real-time methods by 2.5% in accuracy while maintaining higher inference speed. Further evaluations on Cityscapes, LVIS, and ADE20K confirm our method's strong generalization capabilities across diverse domains, establishing a new efficiency-accuracy paradigm for real-time instance segmentation.

---


### 234. [Which neural network layers have stable representations?](https://arxiv.org/abs/2612.24650)

**<font color=#1a73e8>作者：</font>** Sezan Oral, Juan Jesús Torre Tresols, Heiko H. Schütt  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Many applications that rely on deep neural network (DNN) representations, such as encoding models or transfer learning, require choosing which intermediate layers to use. For such applications, we would like to get similar results for different instances of a model, i.e. stable results. Here, we aim to find out which DNN layers fulfill this criterion. We analyze five instances each of six ImageNet-trained architectures, comparing representations from each layer with their counterparts in other instances. Later network stages tend to be less self-similar, while certain layer types maintain higher stability throughout the network. We identify three criteria that characterize these most stable layers: (i) they are not bypassed by a skip connection, (ii) they are normalized, and (iii) they are placed after the non-linear activation function. Based on these criteria, we modify ConvNext to yield an additional stable layer type, confirming the validity of our criteria. Furthermore, we predict a large-scale fMRI dataset from each layer's representation, finding that stable layers yield more consistent and improved results for these encoding models. Finally, we tested transfer learning for a fine grained classification task, again observing more stable and better performance for stable layers. To confirm that our observations are not caused by the specific comparison methods, we perform each analysis with two different sets of methods. Based on our results, it seems advisable to focus on stable layers for all analyses that are based on internal representations of DNNs.

---


### 235. [Stronger Together, Robust Apart? Rethinking Modality Robustness in Multimodal Object Detection](https://arxiv.org/abs/2612.24651)

**<font color=#1a73e8>作者：</font>** Maoxun Yuan, Qihao Xu, Tianyi Zhao 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> RGB-infrared object detection exploits complementary visual and thermal information, yet multimodal joint training may compromise the robustness of individual modalities. In this paper, we observe that RGB and infrared representations learned jointly exhibit greater performance degradation under noise environments than their unimodal counterparts. Although Sharpness-Aware Minimization (SAM) offers a promising route to improved modality robustness, its global and fixed perturbation allocation overlooks modality-specific optimization sensitivity. Therefore, we propose Modality-Sensitive Sharpness-Aware Minimization (MS-SAM), a plug-in optimization strategy for robust RGB-infrared detection. Specifically, Modality-specific Sensitivity Estimation (MSE) uses symmetric parameter probes to quantify the local directional curvature of each modality branch. Sensitivity-guided Perturbation Allocation (SPA) then selectively perturbs the more sensitive modality and adapts the perturbation radius using historical sensitivity estimates, while retaining joint optimization of the entire detector. Experiments on FLIR, LLVIP, and KAIST datasets show consistent gains across diverse fusion architectures, improving detection accuracy and robustness without modifying network architectures.

---


### 236. [IntervalSup-PB: Reliability-Aware Learning from Coarse Temporal Annotations for Online Colonoscopy Inspection Assessment](https://arxiv.org/abs/2612.24677)

**<font color=#1a73e8>作者：</font>** Chi Kit Ng, Xinxin Liu, Zhengcheng Wu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Colonoscopy withdrawal time is an important quality indicator, yet elapsed time alone does not distinguish effective mucosal inspection from visual degradation and procedural interruptions. Estimating inspection opportunity from clinical videos presents three interconnected challenges: uncertain temporal supervision, heterogeneous visual and temporal evidence, and the accumulation of local prediction errors into procedure-level measurements. We propose IntervalSup-PB, a causal framework that addresses these challenges through reliability-aware interval learning, context-adaptive multi-expert prediction, and prototype-guided bounded decoding. Evaluation on 96 clinical colonoscopy procedures, with auxiliary supervision from 100 InfoColon procedures, showed consistent mean improvements in temporal segmentation, edit, and reason-ranking scores across four temporal architectures. On 24 patient-disjoint test procedures, IntervalSup-PB achieved a segmental F1@50 of 61.13% and a reason mean average precision of 62.3%. The full framework achieved a lower point estimate of inspection-valid-time mean absolute error than IntervalSup-GRU (10.34 versus 13.01 s). Under matched calibration protocols, fused predictions retained lower near-endpoint negative log likelihood in descriptive comparisons. With identical fused inputs, bounded decoding recovered 78 of 134 short events compared with 74 for the reference decoder, while limiting cumulative deviation from the reference trajectory to 1.8 s at every prefix. The incremental decoder benefits remained statistically uncertain. Software replay supported causal assessment at 5 Hz. These findings highlight the importance of annotation-aware learning and explicit cumulative-time constraints for temporal clinical measurement.

---


### 237. [A Blockchain-Based Confidentiality-Preserving Electronic Voting System, with Negligible-Knowledge Verification](https://arxiv.org/abs/2612.24681)

**<font color=#1a73e8>作者：</font>** Brian Yim Tam, Talgar Bayan, Richard Banach  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Electronic voting systems face critical security challenges, including ballot privacy, coercion resistance, and trust centralisation. Existing blockchain-based voting approaches typically sacrifice privacy for transparency or suffer from scalability limitations that prevent practical deployment. This paper presents a blockchain-based electronic voting system that combines homomorphic encryption with a negligible- knowledge verification technique to address these limitations. The system uses the Paillier cryptosystem for privacy-preserving vote tallying and smart contracts to eliminate centralised authorities. Voters authenticate using electronic ID credentials and can submit multiple votes to prevent coercion, with only the final vote counted. Universal verification of election results without revealing individual ballot contents is achieved using a negligible-knowledge verification technique. We implemented a working prototype on the Ethereum blockchain and evaluated its performance. Vote encryption requires 35 milliseconds per ballot, while homomorphic tallying scales linearly with vote count, processing 100,000 votes in under one second. The system satisfies core e-voting requirements: voter authentication, ballot privacy, individual and universal verifiability, and trustless operation. The approach represents a significant improvement over existing blockchain voting systems by maintaining both privacy and verifiability while providing practical performance for large-scale elections.

---


### 238. [PNFSurf: Gaussian Surface Reconstruction Guided by Projective Normal Fields](https://arxiv.org/abs/2612.24706)

**<font color=#1a73e8>作者：</font>** Jianan Zou, Haihong Xiao, Jiayi Kong 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recovering coherent surfaces from 3D Gaussian representations remains challenging when weak texture, occlusion, and uneven camera coverage leave local geometry ambiguous. We introduce PNFSurf, a projective normal field framework for multi-view surface reconstruction. A visibility- and appearance-guided graph aggregates normal-axis evidence across compatible Gaussians, while Gaussian-aware anchors combine covariance-derived axes with neighborhood geometry. A rendering term aligns alpha-composited field tensors with normal projectors derived from the current rendered depth, incorporating image-space geometric consistency into field inference. With geometry and rendering evidence fixed and positive anchoring weights, the field objective is strongly convex and admits a unique global minimizer. We alternate field inference with Gaussian optimization, using the inferred field to guide orientations and positions while enforcing depth-normal and cross-view consistency. Experiments span object benchmarks (DTU and NeRF-Synthetic), indoor benchmarks (Replica, ScanNet++, and MuSHRoom), and mixed indoor/outdoor benchmarks (Tanks and Temples and Mip-NeRF 360). Integrations with PGSR and AmbiSuR improve surface reconstruction quality over their respective backbones, while rendering evaluations show competitive performance. These results demonstrate the benefits of normal-field guidance across different Gaussian reconstruction pipelines. Our project page is available at this https URL.

---


### 239. [LadderTox: Selective Context Acquisition for Data-Minimizing Inference in AI-Assisted Moderation](https://arxiv.org/abs/2612.24710)

**<font color=#1a73e8>作者：</font>** Yining Wang, Luwei Xiao, Stephan Linzbach 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Moderating comments on video-sharing platforms is challenging because their meaning may depend on the parent video. Providing additional context for every decision increases the amount of user-generated content processed without consistently improving agreement with human judgments. We formulate context-dependent moderation as a selective context acquisition problem over three nested evidence levels: comment text, text with parent-video metadata, and text with metadata and a thumbnail. We introduce LadderTox, a benchmark of 2,600 YouTube comments with 15,900 human judgments and 39,000 responses from five open-weight multimodal models. We develop two routing methods: a Value Router that learns from individual human annotations when additional context can improve agreement, and a Peer Disagreement Gate that uses a second model to guide evidence acquisition without determining the final label. Our results show that (1) parent-video context changes human judgments in both directions and can reverse earlier interpretations; (2) metadata improves agreement with human judgments across all five models, whereas thumbnails help some models and hurt others; and (3) on held-out samples, the Value Router improves agreement over a learned baseline router by 0.78 percentage points while reducing metadata acquisition and the average number of model calls. The Peer Disagreement Gate improves agreement by 3.60 percentage points over a baseline that acquires context when the moderating model reports ambiguity, but requires more contextual information and model calls. These findings establish selective context acquisition as a basis for evidence-aware, data-minimizing, and auditable AI-assisted moderation.

---


### 240. [Navigating Experts, Merging Online: LoRA Retrieval and Fusion for Continual Adaptation in Semantic Segmentation](https://arxiv.org/abs/2612.24711)

**<font color=#1a73e8>作者：</font>** Michele Antonazzi, Alejandra C. Hernandez, Waqas Ali 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Open-Vocabulary Semantic Segmentation (OVSS) is a key perception capability for autonomous mobile robots, yet its accuracy degrades under domain shift, especially indoors, where a robot moves frequently between heterogeneous rooms and scenes. Standard continual test-time adaptation methods require costly online fine-tuning and risk overfitting to the current domain. In contrast, model merging methods adapt once before deployment or select experts independently per frame, neglecting the temporal correlation in the robot's data stream. To bridge the gap between them, we propose NEMO (Navigating Experts, Merging Online), a training-free framework for continual test-time adaptation of OVSS models. From a library of domain-specific LoRA experts, NEMO retrieves the most relevant adapters at each frame via multi-descriptor indexing and introduces a continual merging strategy to fuse adapters over time. On ScanNet and ScanNet++, and with two OVSS architectures, NEMO consistently outperforms state-of-the-art model merging baselines. We further validate it on a scene graph generated with data from a real robot-mounted RGB-D camera, demonstrating its effectiveness for real-world deployments of autonomous robots.

---


### 241. [Ancient stone inscription character recognition using machine learning](https://arxiv.org/abs/2612.24718)

**<font color=#1a73e8>作者：</font>** Miguel Arana-Catania, Simona Stoyanova, Jonathan R.W. Prag  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> This work evaluates a wide selection of recent machine learning models for character recognition in ancient stone inscriptions. Our comparison includes 27 different machine learning models, including convolutional neural networks and transformer-based models. The study was carried out on a highly challenging real-world dataset comprising images with a wide range of quality and conditions (lighting, perspective, scale, etc.) and with partial annotations. The inscriptions are from ancient stones on the island of Sicily and include Greek and Latin characters. The machine learning models trained in this project achieve F1 scores of 0.73 and 0.76 for the tasks of character detection and classification, respectively.

---


### 242. [T$^2$-Cache: Selective Procedural Memory Intervention for Search Agents](https://arxiv.org/abs/2612.24730)

**<font color=#1a73e8>作者：</font>** Yuming Zhuang, Chuyu Fang, Yiqi Tong 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Retrieving a relevant procedural memory does not guarantee that adding it will help a search agent. On the wrong question, a strategy that worked elsewhere can mislead the agent and hurt accuracy. We present T$^2$-Cache (Twin-Trajectory Cache), a selective memory framework that estimates both expected gain and downside risk before inserting a memory. For each query, it scores the top-five retrieved procedures and either inserts at most one safe procedure or skips memory altogether (abstains). Offline, T$^2$-Cache trains a small two-head selector for each frozen search agent using 90,000 matched with-card and without-card rollouts. At deployment, both the acting model and the memory bank stay frozen, with no reinforcement learning and no extra test-time rollouts. Across four multi-hop benchmarks, T$^2$-Cache raises Macro EM over no-memory Search-R1 from 25.1% to 32.0% on 3B and from 32.5% to 38.1% on 7B. Compared with coverage-matched Contextual Risk, it adds +1.26 and +1.99 Macro EM while lowering union harm from 3.0% to 2.4% on 3B and from 2.8% to 2.1% on 7B. These results show that deciding when to use a retrieved procedure is just as important as finding it.

---


### 243. [Leveraging Lifelong Learning for Automated Vehicles with Biological Intelligence: Paradigm and Validation in Motion Forecasting](https://arxiv.org/abs/2612.24736)

**<font color=#1a73e8>作者：</font>** Zirui Li, Yunlong Lin, Haohan Yang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Deep neural networks (DNNs) have been widely adopted in automated vehicles (AVs) due to the strong capability in modeling complex and multi-modal information. Because traffic environments evolve continuously, DNNs deployed in AVs typically need to be fine-tuned on newly collected data to maintain and improve performance. However, such continual updates often cause the model to progressively overwrite previously learned knowledge, a phenomenon known as catastrophic forgetting. This challenge induces a fundamental trade-off between memory stability, to retain past knowledge, and learning plasticity, to efficiently adapt to new information. To address the stability-plasticity dilemma, this paper proposes a new paradigm for leveraging lifelong learning in AVs with biological intelligence, termed BioMeM. It is inspired by the hippocampal circuit in neuroscience, where pattern separation encourages diverse, non-overlapping memory representations, and pattern completion retrieves task-relevant memories to enable rapid adaptation through complementary learning. BioMeM is validated on motion forecasting using the INTERACTION dataset spanning three countries. Experimental results demonstrate that BioMeM achieves a better trade-off between stability and plasticity, significantly mitigating forgetting in past tasks while improving forecasting performance in newly encountered ones. These findings offer a practical direction for improving post-deployment performance of DNN-based intelligent transportation systems.

---


### 244. [FAVOR: Robust Audio-Visual 4D Face Reconstruction Under Occlusion](https://arxiv.org/abs/2612.24746)

**<font color=#1a73e8>作者：</font>** Angeliki Tsinouka, George Retsinas, Petros Maragos 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> 3D face reconstruction from monocular videos remains challenging in real-world scenarios where facial regions are frequently occluded by hands, microphones, or other objects. Vision-only methods degrade under such conditions, while audio-driven approaches capture articulation but lack geometric fidelity. To address these challenges, we propose FAVOR, an audio-visual framework for robust monocular 4D face reconstruction under occlusion. FAVOR integrates cross-modal attention that aggregates nearby acoustic features using visual cues, together with a Soft-DTW loss that reduces sensitivity to small local temporal shifts between predictions and targets. Modality dropout and synthetic occlusion augmentation further improve robustness during training. We also introduce two occlusion-focused benchmarks: FAVOR-bench, which, to the best of our knowledge, is the first benchmark of talking-face videos with real physical occlusions and corresponding per-frame 3D reference meshes, and VOCASET-occl, which augments the VOCASET dataset with realistic synthetic occlusions. Experiments show that FAVOR outperforms state-of-the-art audio-visual and visual-only methods in both quantitative metrics and perceptual preference.

---


### 245. [Hogwild Hartigan k-means Clustering](https://arxiv.org/abs/2612.24756)

**<font color=#1a73e8>作者：</font>** Adar Pfeffer, David Silva-Sánchezm, Ziling Chen 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Clustering is a fundamental operation in statistics and data science. It has recently been shown that in high-dimensional, high-noise regimes, Lloyd's widely used algorithm cannot improve on its initial partition with high probability. Hartigan's algorithm is a greedy alternative that does not suffer from the same pathology but, unlike Lloyd's algorithm, has to iterate sample-by-sample. To exploit the parallelism of Lloyd-style batch updates, we investigate whether Hartigan's reassignment criterion can be applied to multiple samples at once. Such iterations do not inherit the monotonicity of Lloyd's and Hartigan's algorithms; empirically, applying Hartigan's reassignment criterion to all samples at once is prone to several types of failures.
We propose Hogwild Hartigan, which applies Hartigan's reassignment criterion to mini-batches. In our synthetic experiments, a GPU-parallelized Hogwild Hartigan achieves normalized mutual information comparable to that of a Hartigan's algorithm CPU baseline, with runtime speedups on the order of 100-fold in computationally intensive regimes.

---


### 246. [Revisiting Optimal Selfish Mining: Revenue Bounds and Optimal Stationary Policies](https://arxiv.org/abs/2612.24760)

**<font color=#1a73e8>作者：</font>** Suhyeon Lee  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Selfish mining showed that Bitcoin's proof-of-work protocol is not incentive-compatible. Sapirshtein et al. then moved from one profitable attack to the problem of finding a revenue-maximizing policy. This optimal selfish mining problem has an infinite state space, which they approximated with finite truncations. Their two finite models differ only in the reward paid at the truncation boundary. We give counterexamples showing that the upper model can underestimate future rewards. Their proof assumes a finite mean time until the attacker adopts the public chain and starts a new cycle, a condition their model does not impose. We correct the boundary reward and show that every policy in their class with infinite mean cycle length earns zero relative revenue. We bound the gap between the models' optimal average rewards. For each candidate revenue level, both values converge to the infinite-state value as the truncation level increases. The reported upper bounds on optimal revenue remain valid in all cases we reexamine. We certify tighter bounds. We also prove that a deterministic stationary policy attains the optimum. A comparison with classical random-walk stopping problems helps explain why a simple formula for that policy remains difficult to find.

---


### 247. [ToMATOS: Tokens Meaningfully Aligned to Object Semantics](https://arxiv.org/abs/2612.24770)

**<font color=#1a73e8>作者：</font>** Shubham Dokania, Nhi Pham, Philipp Slusallek 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Fixed-grid tokenization in vision transformers partitions images independent of their visual structure and disregard visual boundaries. This mismatch to actual image semantics limits their representation ability, with information of different object and background features bleeding into a single token. We introduce ToMATOS, an efficient, differentiable tokenization framework that represents images using content-adaptive region tokens with granular control. ToMATOS combines a lightweight feature extractor with a GPU-efficient feature clustering, resulting in a flexible and semantically meaningful tokenizer. We evaluate ToMATOS on supervised image classification and distilled vision foundation models of DINO variants over zero-shot segmentation tasks. In experiments ToMATOS demonstrates improved boundary alignment and attribution faithfulness, while retaining classification accuracy. Notably, distilled region-token models outperform their foundation-model teachers, e.g. DINOv3, and their corresponding patch-student on sematic tasks highlighting the benefits of region-based tokens. Code will be available at this https URL

---


### 248. [From Task Taxonomies to Questions with Ground Truth](https://arxiv.org/abs/2612.24802)

**<font color=#1a73e8>作者：</font>** Roxana Bujack, Huyen N. Nguyen, Li-Ta Lo 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> How can we tell whether an automatically generated visualization shows what we need to understand? One approach is to ask a person or vision model to solve tasks from the image and check the answers against the data. To make this approach scalable, we need to automate the generation of the questions, their stimuli, parameters, and correct answers together. To this end, we have collected task families from visualization taxonomies and identified a recurring structure. Many tasks can be written as a combination of four stages: operation, selection, aggregation, and action. We formalize these stages as mathematically precisely defined operators and combine them when their inputs and outputs fit. The individual operators are tied to executable functions that allow deterministic computation of the ground truth answer for any combination. As a proof of concept, we build Scalar Task Studio for two-dimensional scalar colormapping. It supports 462 compatible stage combinations and exports images, prompts, parameters, and computed reference answers. For twelve inputs and thirteen colormaps, the nominal parameter space contains up to $9.13\times10^{18}$ fully discrete settings and additional families with continuous thresholds.

---


### 249. [Organizing an Educational Space Hackathon with an Analog Astronaut Crew](https://arxiv.org/abs/2612.24823)

**<font color=#1a73e8>作者：</font>** Wieslaw Kopec, Maciej Grzeszczuk, Kinga Skorupska 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> In this paper we present the case study of organizing a space-themed hackathon with experts, who shared their experiences as analog astronauts. We focused on the transdisciplinary nature of crews, looking for opportunities to select interested talents from among students who would not participate in a quick competition, but initiate projects that could translate into long-term development opportunities and a potential future career in the dynamically developing space sector. The results of the work define some basic problems faced by habitat crews and indicate the direction potential solutions could take. We also share recommendations on how to organize research-themed hackathons with experts.

---


### 250. [Coefficient-Specific Communication Trees for Consensus ADMM in Decentralized Imaging](https://arxiv.org/abs/2612.24824)

**<font color=#1a73e8>作者：</font>** Priyanka Sinha, Eric de Sturler  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> In distributed aperture imaging, spatially separated sensors observe a shared scene \(x\in\C^n\) through linear measurements \(y_i=P_iFG_ix+\eta_i\) combining spatial frequency sampling \(P_i\) and spatial sensitivity gains \(G_i\), and collaborate via neighbor-only consensus ADMM while keeping raw measurements local. Conventional implementations exchange all image coefficients over one shared spanning tree, forcing coefficients measured by sensors near omitted physical links to traverse multi-hop detours. Assigning a separate shortest-path tree to each coefficient eliminates these detours without increasing the per-iteration payload of \(4n(N-1)\) real scalars. When the reconstruction decouples across scalar coefficients and each coefficient is measured by a single sensor, we derive the exact node-wise error trajectory of over-relaxed ADMM on trees under a subtree-curvature penalty rule, proving that shortest-path trees with Peaceman--Rachford relaxation (\(\omega=2\)) attain the exact minimum scalar communication budget over all supports, penalties, and relaxations. For overlapping and coupled sensing operators, we construct coefficient-specific trees in polynomial time from local sensing profiles while retaining exact operators in node updates. Across 300 simulated distributed-radar configurations, the proposed trees reduce scalar communication by approximately \(50\%\) on average against tuned scalar-penalty common graphs and outperform common graphs with per-edge, per-coefficient optimized penalties in 85 percent of comparisons.

---


> [!TIP]
> 当前位于：**201-250**（第 5/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | **201-250** | [251-288](./part-06.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
