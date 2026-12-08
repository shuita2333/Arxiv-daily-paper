# 📦 其他研究 | 2026年12月09日

> 本类共 **679** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**501-550**（第 11/14 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | **501-550** | [551-600](./part-12.md) | [601-650](./part-13.md) | [651-679](./part-14.md)

---

### 501. [Reflact: Resilient Decentralized Federated Learning for Embedded Intelligence in Wireless Mesh Networks](https://arxiv.org/abs/2612.10705)

**<font color=#1a73e8>作者：</font>** Alexander Gräfe, Carsten Herrmann, Marco Zimmerling 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Federated Learning (FL) enables privacy-preserving collaborative machine learning, which is essential for many IoT and CPS applications like healthcare, wildlife monitoring, and disaster recovery. Unfortunately, existing FL methods fall short of addressing fault tolerance and compatibility with ultra-low-power devices in wireless mesh networks, both important properties for such applications. This paper presents Reflact, a solution that enables privacy-preserving and fault-tolerant FL in low-power wireless mesh networks. Its key idea is to transfer methods from centralized FL to decentralized FL settings to unleash the learning performance of advanced server-oriented techniques on ultra-low-power devices, while supporting server-less multi-hop networks with high redundancy and no single point of failure. As a co-design approach, Reflact combines a novel communication protocol tailored to the needs of such advanced decentralized FL with suitably adapted and enhanced FL methods addressing key constraints of low-power wireless systems. We validate this approach with the first hardware implementation of resilient embedded decentralized FL at scale, deploying Reflact across 48 ultra-low-power devices in an eight-hop network. Our results demonstrate that fault-tolerant, privacy-preserving decentralized FL via Reflact can successfully achieve server-level performance and integrity.

---


### 502. [Activation Functions and Normalization in Deep Continual Learning](https://arxiv.org/abs/2612.10707)

**<font color=#1a73e8>作者：</font>** Marc Höftmann, Jan Robine, Stefan Harmeling  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Deep learning models often struggle to remain adaptable in continual learning scenarios, where the data distribution changes over time. Beyond the well-known challenge of catastrophic forgetting, these models also face plasticity loss that is characterized as the gradual decline in their ability to learn from future data. We study plasticity loss through the lens of activation and normalization interactions. Through a large-scale empirical study, we evaluate 26 activation functions across three normalization strategies using ResNet-18 on the class-incremental CIFAR-100 benchmark. Our findings reveal that plasticity is not determined by any single design choice, but rather is influenced by the complex interaction between activation functions and normalization layers. We uncover a link between overfitting and plasticity loss, and show that simple yet effective training strategies, such as applying soft labels, learning rate warm-up and excluding affine normalization parameters from L2 regularization can significantly slow down the emergence of plasticity loss. Based on these findings, we offer additional recommendations for model design and training, we keep the networks inherently more performant and adaptable over a long time without any active component.

---


### 503. [IMALCast: Intensity-Aware Multimodal Alignment Learning for Heavy-Rainfall Nowcasting](https://arxiv.org/abs/2612.10714)

**<font color=#1a73e8>作者：</font>** Xue Jiang, Linxiao Yang, Jin Wang 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Accurate precipitation nowcasting, particularly for extreme rainfall events, plays a vital role in supporting decision-making across multiple sectors of society. However, pointwise regression objectives commonly used in deep learning models are not well aligned with threshold-sensitive operational verification, particularly for high-intensity precipitation regions. Geostationary satellite observations offer complementary cloud information for precipitation forecasting, but differences in spatial resolution, temporal sampling, and channel semantics complicate their integration. We propose IMALCast, an intensity-aware multimodal alignment learning framework for deterministic precipitation nowcasting. For objective alignment, IMALCast integrates weighted intensity regression with global and high-intensity structural losses motivated by threshold-based verification. For observation alignment, IMALCast uses dual-tower encoding and cross-modal fusion to preserve and integrate modality-specific radar and satellite information. Experiments on the nationwide China Radar--Satellite Dataset and the public SEVIR benchmark demonstrate strong forecasting performance. In particular, IMALCast achieves up to a 65.7\% relative improvement in the regional-scale critical success index for heavy rainfall over the strongest baseline in our comparison.

---


### 504. [Create, Duplicate, or Be Eaten: Random-Walk Learning vs. the Pac-Man Attack](https://arxiv.org/abs/2612.10715)

**<font color=#1a73e8>作者：</font>** Xingran Chen, Parimal Parag, Salim El Rouayheb  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Random-walk learning offers a communication-efficient approach to decentralized training, but it is vulnerable to the Pac-Man attack, in which a malicious node silently terminates visiting walks and can eventually halt learning \cite{AC,chen2026selfcreating}. The challenge is to replenish lost walks using only local information while controlling communication overhead. Recently, two algorithms were proposed to address this challenge through local visit timing. \textsc{Duplicate-if-Late} (\textsc{DIL}) \cite{AC} allows a node to duplicate an arriving walk when the time since its previous visit exceeds a threshold. By duplicating live walks, \textsc{DIL} preserves their accumulated learning progress, but it cannot recover once all walks disappear. \textsc{Create-if-Late} (\textsc{CIL}) \cite{chen2026selfcreating} addresses this limitation by allowing a node to launch a new walk from a locally saved model after prolonged inactivity. However, waiting for creation and restarting from a stale model can slow learning. These complementary strengths motivate \emph{Duplication and Creation} (\textsc{DuC}), a decentralized hybrid that uses \textsc{DIL} to sustain learning from active models and \textsc{CIL} to enable recovery after extinction. We study how the two thresholds trade off model staleness and communication overhead. Our numerical experiments show that \textsc{DuC} achieves comparable learning performance to small-threshold \textsc{DIL} and \textsc{CIL} in similar time, with less cumulative communication.

---


### 505. [Generative User Interfaces: A Definition and Design Space](https://arxiv.org/abs/2612.10732)

**<font color=#1a73e8>作者：</font>** Katja Pott, Eunhye Kim, Chenyang Wang 等 51 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Generative user interfaces (GenUI) move beyond predefined interfaces by generating interface elements and interaction flows at runtime in response to user input. Yet as GenUI research has emerged across disciplines, there is little agreement about what constitutes GenUI, making it difficult to compare systems and build a cumulative body of research. To address this, an interdisciplinary team of researchers and practitioners conducted a systematic literature review to develop a definition for GenUI and define how systems can be characterized. Across the dimensions of User, Task, Interaction, and Technology we characterize GenUI with 30 categories and 151 codes. We find current systems explore only a narrow portion of what GenUI makes possible: most optimize for efficiency, study tasks performed by individuals, and generate interfaces that change little after initial generation. Our definition and design space offers a practical tool to design and compare GenUI, and provides concrete directions for future research.

---


### 506. [What Does a Model Learn from a Changing World?](https://arxiv.org/abs/2612.10737)

**<font color=#1a73e8>作者：</font>** Gaurav R. Ghosal, Aditi Raghunathan  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Many of the facts that a model memorizes change over time, and how they change often has predictable regularities: some facts stay constant (persistence), some evolve in a fixed sequence (succession), and some change together (co-movement). We refer to the set of regularities a model preserves under future updates as its factual world model and study how observing facts change during training influences it. Through controlled experiments, we find that all models that observe facts change learn persistence, preserving more of their constant facts through an update than a model that sees no change. However, the order in which they observe changing facts determines which of the other regularities they learn. When facts are observed in chronological order, the model learns which answer comes next (succession), but an update to one fact spreads little to the facts that change with it. When the same facts are shuffled, as in standard pretraining, the model instead learns which facts change together (co-movement), so an update to one fact spreads to the others in its group. We show that these two factual world models reflect individual versus shared storage of facts. Our findings indicate that models can learn how facts change during pretraining, suggesting that pretraining-time interventions could make models easier to edit.

---


### 507. [Can't Be Done or Can't Do? Attributing Abstention in Decentralized Heterogeneous Multi-Agent Systems](https://arxiv.org/abs/2612.10746)

**<font color=#1a73e8>作者：</font>** Guojun Zhu, Zhi Zhang, Xinyou Chen 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> When an agent in multi-agent systems (MAS) abstains, other agents must judge whether the task cannot be done or the agent cannot do it. Blaming the task wrongly gives up an answerable task, and blaming the agent wrongly keeps the MAS asking until someone fabricates an answer. Existing MAS trust self-reported causes, which mostly blame the task, or count abstentions, so they cannot reduce one error without raising the other. In a heterogeneous MAS, however, who abstained reveals the cause, because agents differ in how often they abstain on answerable tasks. We propose WHOA (WHO Abstained), which profiles each agent on a few labeled tasks with a latent-class model of abstentions and answers. In deployment, each agent computes the posterior that a task is unanswerable from the profiles of the agents who abstained, and decides whether to deliver an answer, abstain or keep asking. We also give theoretical guarantees that using who abstained beats counting abstentions. On MuSiQue, WHOA lowers both errors and outperforms eight baselines in error rate, accuracy and paired accuracy. Code and data are available at this https URL.

---


### 508. [P2Lane: Perspective-Guided Adaptive Polar Modeling for Monocular 3D Lane Detection](https://arxiv.org/abs/2612.10750)

**<font color=#1a73e8>作者：</font>** Runshuai Ge, Zhihao Lai, Jian Wang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Monocular 3D lane detection aims to recover the three-dimensional geometry of lane lines from a single front-view image. Although polar bird's-eye-view (BEV) representations naturally accommodate perspective imaging, existing methods largely overlook the non-uniform distribution of visual information induced by perspective projection, leading to suboptimal spatial discretization and feature modeling across distances. To address this issue, we propose P2Lane, a perspective-aware adaptive polar-coordinate framework for monocular 3D lane detection. Specifically, we first introduce perspective-aware positional encoding to establish geometric correspondences between image features and polar BEV coordinates. We then develop an adaptive radial discretization strategy that initializes learnable radial bins based on perspective-induced information density and optimizes them with a distribution constraint, enabling spatial sampling to adapt to distance-dependent visual information. Furthermore, we integrate polar feature sampling, adaptive angular aggregation, and instance-level lane queries to effectively capture lane geometry. Experiments on OpenLane demonstrate that P2Lane achieves an F1 score of 67.2, outperforming the polar baseline by 5.0 percentage points, validating the effectiveness of perspective-aware adaptive polar modeling.

---


### 509. [Machine-Checked Single-Seed Procedural XOR and Complete Two-Input Boolean Expressivity in Lean 4](https://arxiv.org/abs/2612.10752)

**<font color=#1a73e8>作者：</font>** Volkan Dagli, Zerrin Dagli, Daghan Dagli  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Since Minsky and Papert (1969), the exclusive-OR (XOR) parity task has stood as the canonical mathematical obstruction demonstrating that a single affine linear threshold unit achieves at most 3/4 (75%) accuracy without parameterized hidden layers. Preserving that affine impossibility theorem intact, we prove--both formally in the Lean 4 kernel and empirically under continuous Gaussian perturbations--that a single procedural boundary neuron parameterized by one three-scalar coordinate seed $\Theta = (c_x, c_y, s)$ over a canonical Quadro ($2\times 2$) sampling aperture resolves XOR, XNOR, and all 16/16 two-input Boolean functions with zero parameterized hidden layers and zero stored synaptic weight matrices. Using exact dyadic rational arithmetic in $\mathbb{Q}[i]$ ($H=7$, $R=2$, denominator $64$), our zero-dependency Lean 4 artifact (this http URL, Lean 4.21.0) machine-checks 27 theorems with zero sorry, zero warnings, zero custom axioms, and zero trustCompiler reliance, certifying both the 1969 affine obstruction (over $\mathbb{Z}^4$ and $\mathbb{Q}^4$) and constructive 3-scalar witnesses for all 16/16 Boolean gates under one globally fixed boundedness predicate ($\psi_7 = 8$, 0 stored threshold bytes; 3 B int8, 12 B float32, 24 B float64). Across 30 Monte Carlo noise batches (12,000 samples/level), a genuine 8-byte SplitMix64 seed on raw float64 bits collapses to 49.50% at $\sigma=10^{-12}$ (49.87% at $\sigma=0.15$) and the optimal max-margin affine perceptron ($x_1+x_2>-1$) stays capped at 75.00% / 74.80% / 73.17%, whereas our smooth $R=256$ Quadro neuron (16 B float32 w/$\tau$) holds 95.49%, 91.61%, and 86.55% at $\sigma=0.15, 0.25, 0.35$ (30/30 paired wins, $p_{\mathrm{Bonf}} \le 1.03\times 10^{-5}$). Global scans of 100,000 seeds confirm positive-measure abundance (0.646% log-uniform; 0.209% linear-uniform).

---


### 510. [BiWA: Bi-Level Weight Adaptation for Federated Domain Generalization under Partial Class Coverage](https://arxiv.org/abs/2612.10753)

**<font color=#1a73e8>作者：</font>** Aditya Kumar Singh, Rini Smita Thakur, Vinod K. Kurmi  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Federated Domain Generalization (FedDG) aims to learn a privacy-preserving global model that generalizes well to unseen target domains. Existing FedDG methods commonly assume that each client corresponds to a distinct domain and contains samples from all classes, which is often unrealistic in practical federated scenarios. To overcome this limitation, we consider the more realistic setting: Partial Class Coverage FedDG (PCC-FedDG), in which each source client observes only a subset of the global class space, while the unseen target domain is evaluated over the complete label space. We propose Bi-Level Weight Adaptation (BiWA), a unified training framework that jointly adapts learning contributions at the domain and class levels. BiWA is designed to address the coupled challenges of inter-domain imbalance and intra-domain class difficulty arising in the PCC-FedDG setting. At the domain level, BiWA dynamically adjusts server-side aggregation weights according to domain-wise generalization gaps, increasing the contribution of domains that are adversely affected by global aggregation. At the class level, BiWA adaptively re-weights the local training objective using validation-driven class difficulty scores, assigning greater importance to harder observed classes. By coordinating these two levels of adaptation, BiWA promotes more balanced transfer of domain- and class-specific knowledge and improves generalization to unseen target domains under PCC-FedDG. Across PACS, OfficeHome, and TerraIncognita, BiWA consistently improves average target-domain performance over different baselines; on the PACS missing-class evaluation, it yields gains of 4.51 percentage points in domain accuracy and 4.37 points in C-Acc over FedAvg+GA.

---


### 511. [CADeau: Multimodal Generation of CAD Models from Text and Images](https://arxiv.org/abs/2612.10754)

**<font color=#1a73e8>作者：</font>** Husam Jubran, Jürg Alexander Schiffmann  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Computer-aided design (CAD) models provide editable geometry for inspection, modification, manufacturing and simulation, yet generating them from design intent remains time-consuming. We present CADeau, a multimodal method that generates executable CadQuery programs from natural-language descriptions and multiview RGB images. We extend existing text-and-code resources into a rendered dataset of 136,132 mechanical components with RGB views, depth maps, object masks and rendering metadata. The model requires only text and RGB images at inference, while depth prediction provides auxiliary geometric supervision during training. Across realistic renderings, CAD-style screenshots and photographs of 45 physical objects, CADeau achieves the strongest overall geometric fidelity. On realistic renderings, it reduces median Chamfer distance by $8.8\times$, increases median F-score@0.05 from 0.2026 to 0.8164, and raises median DINO similarity from 0.7763 to 0.9227 relative to the best external result for each metric. In human evaluation against five competing methods, CADeau was selected as the best reconstruction in 53.6% of cases.

---


### 512. [GeoPaRa: Closed-Form Optimal Merging of Projection Adapters on the Grassmannian](https://arxiv.org/abs/2612.10761)

**<font color=#1a73e8>作者：</font>** Shangyu Chen, Haoran Guo, Zimo Qiu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Parameter-efficient personalization of text-to-image diffusion models increasingly relies on adapters that restrict rather than augment the pretrained weights: PaRa, for instance, subtracts a learned r-dimensional subspace, W' = (I - QQ^T) W0. Such a projection adapter is, by construction, a point on the Grassmann manifold Gr(r,d): the loss depends on the learnable factor only through the column space it spans, so r^2 of its dr ambient parameters are a pure GL(r) redundancy. Standard multi-concept merging of such adapters concatenates bases and truncates them by an unprincipled rank cap. Our central contribution is that merging projection adapters is a weighted subspace-mean problem with a closed-form optimum -- the top-r' eigenprojection of the weighted sum of concept projectors (a flag mean, via Ky Fan) -- which coincides with PaRa's concatenate-and-QR at the no-truncation boundary and, under a budget, replaces its heuristic rank cap with an energy-optimal truncation and an explicit per-concept weight. The merge attains the global Ky-Fan optimum in 100% of compressive configurations and beats even the oracle-best concatenate-and-cap ordering in subspace terms. On images the effect is a redistribution, not a free lunch: at k=4 it raises the worst concept's identity by +0.15 while lowering the best by -0.16, leaving the mean unchanged; against tuned balanced in-family baselines the worst-concept gain is +0.043 (95% CI [+0.029,+0.056], 11/12 combinations). It reproduces on SDXL 1.0 and is comparable to additive-family merges (ZipLoRA, Orthogonal Adaptation) on the pairs tested, without per-pair tuning. The limits, honestly: the advantage holds on a bare majority of combinations, reverses at k=6 at rank 16, and is capped by the base model's generative floor. We do not claim that optimality causes balance; the measured balance is an empirical observation under the tested conditions.

---


### 513. [Production-Scale Explainable AI: An Empirical Study of Cost, Stability, and Explanation Policies](https://arxiv.org/abs/2612.10772)

**<font color=#1a73e8>作者：</font>** Öznur Alkan, Pierpaolo Dondio  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> As machine-learning predictions enter operational workflows, explanations must meet constraints on latency, computational cost, and reliability. However, explainers are often compared mainly by explanation quality, leaving practitioners uncertain about the trade-offs of serving them. In this paper, we evaluate three model families and three post-hoc explainers, examining runtime cost, repeated-run stability, selective explanation policies, and concurrent requests. The results show that the lowest-latency method is also the least repeatable in our stability experiment, while more stable methods require greater computational effort. Selective policies reduce explanation coverage and total demand, but do not make individual explanations intrinsically faster. Explainers and invocation policies should therefore be assessed together against operational and accountability requirements.

---


### 514. [RegGraft: Region-Aware Block Reuse in Diffusion Transformers](https://arxiv.org/abs/2612.10774)

**<font color=#1a73e8>作者：</font>** Donghao Song, Dongxiao Hu, Yaoxu Wang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Diffusion Transformers have become a core architecture for high-quality generative modeling, but training them from scratch remains computationally expensive. Prior representation analyses and our Centered Kernel Alignment (CKA) measurements show that pretrained Diffusion Transformers develop contiguous depth-wise regions with high within-region similarity. Motivated by this observation, we study whether pretrained blocks from these regions can be reused as parameter-level initialization units for a target generative model. We introduce RegGraft, a region-aware block reuse method that supports two transfer settings. When donor and target blocks have compatible parameter shapes, RegGraft directly copies the selected pretrained blocks and provides early-optimization gains on the target task. When their attention-head counts or dimensions differ, RegGraft applies deterministic tensor-subspace mapping, while unmatched parameter entries retain the target-native initialization. After grafting, all parameters are optimized end-to-end with the original generative objective, without auxiliary representation losses, frozen teachers, or inference-time modules. Experiments on image, robot action, and audio generation demonstrate that block-level parameter reuse can accelerate early training and that cross-model grafting with heuristic parameter mapping can retain useful initialization information.

---


### 515. [VidCADeau: Operation-Grounded Video-to-CAD Generation with Human-Derived Camera Motion](https://arxiv.org/abs/2612.10776)

**<font color=#1a73e8>作者：</font>** Husam Jubran, Jürg Alexander Schiffmann  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recovering editable parametric CAD models from video requires inferring not only object geometry but also the modeling operations supported by different viewpoints. We introduce VidCADeau, an operation-grounded framework that generates executable CadQuery programs from moving-camera observations. Our approach combines a pose-conditioned multiview encoder with causal operation-conditioned visual retrieval, enabling an autoregressive code model to access visual evidence relevant to the evolving CAD program. To further ground this process, we introduce counterfactual supervision derived from validated edits of source CAD programs, providing spatial evidence targets and operation-view observability supervision during training. We additionally construct a dataset of 9,796 synthetic 100-frame CAD videos using camera trajectories reconstructed from real human handheld inspections. On 1,088 independently verified-valid reference objects, our complete model achieves $95.08 \pm 1.88$% strict scoring validity and a ground-truth-frame F-score@0.05 of $0.2045 \pm 0.0169$ (mean $\pm$ sample standard deviation across two independent training seeds), the highest mean values among the four principal VidCADeau configurations and four external baselines. By evaluating geometry in its original coordinate frame, we explicitly account for discrepancies in object scale and placement, complementing conventional shape-normalized evaluation.

---


### 516. [TRACE: Explaining Multi-Objective Reinforcement Learning Policies through Trajectory Clustering](https://arxiv.org/abs/2612.10778)

**<font color=#1a73e8>作者：</font>** Aimilia Palaska, Eli Verwimp, Pieter J. K. Libin  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Multi-Objective Reinforcement Learning supports sequential decision-making under competing objectives, but its resulting policies often remain difficult to interpret. Existing explainability approaches typically focus on isolated state-action pairs or rely on black-box methods, offering limited insight into the behavioral strategies that produce different trade-offs on the Pareto front of optimal policies. This limitation is especially problematic in high-stakes domains, where decision makers must understand both a policy's outcomes and the sequence of decisions that leads to them. To address this challenge, we introduce TRACE (Trajectory Clustering for Explainability), a computationally efficient and context-adaptable method for interpreting policies through trajectory-level behavioral analysis. TRACE clusters trajectories by modeling and comparing their state-conditioned action distributions, grouping trajectories that exhibit similar action choices in the same state region. We use each cluster's medoid as its representative trajectory to summarize the identified pattern. We evaluate TRACE on trajectories collected by ground truth algorithms and a SoTA MORL method in the Deep Sea Treasure and MineCart environments. We also introduce MineTrain, a deterministic variant of MineCart that serves as a benchmark for explainability research by providing ground truth for evaluating explanations. We evaluate our method quantitatively using entropy-based metrics and qualitatively through analyses tailored to each environment. Our results show that TRACE effectively summarizes thousands of trajectories that make up the coverage set into a number of compact clusters, with representative trajectories that capture the clusters' characteristic behaviors. These findings highlight how trajectory-based analyses can help decision makers interpret complex trade-offs between conflicting objectives.

---


### 517. [Camera-Agnostic Robot Navigation via Cross-Embodiment Transfer](https://arxiv.org/abs/2612.10789)

**<font color=#1a73e8>作者：</font>** Chanuk Yang, Joochan Kim, Tackgeun You 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We propose a camera-agnostic robot navigation planner that leverages cross-embodiment transfer from vehicle navigation data. The dependence on camera rig and embodiment-specific navigation rules blocks data scaling by combining multiple navigation data collections into a single large-scale training dataset. We unify multi-view camera rigs into a single foundational camera model and devise embodiment-aware planner to tackle bottleneck on the data scaling. To unify camera rig, we augment off-the-shelf 3D foundation model with camera-ray embeddings within the navigation planner and train the resulting model using both pinhole and fisheye camera data. Furthermore, to training and evaluate cross-embodiment transfer on the robot domain, we adapt Predictive Driver Model (PDM) score for autonomous vehicle driving into robot navigation. We quantitatively demonstrate positive car-to-robot embodiment transfer by showing that training with heterogeneous embodiment data improves zero-shot navigation performance on the target robot. The proposed model is trained on publicly available heterogeneous embodied navigation datasets and evaluated on held-out public robot navigation datasets as well as in closed-loop simulations with unseen scenarios. We further validate the proposed navigation planner through long-range real-world experiments.

---


### 518. [UniScene: A Unified Generative Scene Model for Jointly Predicting Appearance, Geometry, and Semantics from Sparse Views](https://arxiv.org/abs/2612.10796)

**<font color=#1a73e8>作者：</font>** Tingjun Li, He Guan, Yuxi Wang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Jointly generating novel-view appearance, geometry, and semantic maps from sparse calibrated RGB observations remains underexplored. We present UniScene, a unified generative framework that models these properties as visual modalities in a shared latent canvas. We use the frozen encoder of a pretrained video generative model to independently map RGB images, color encoded relative depth maps, and palette encoded semantic maps into a common latent space. Their latents are spatially concatenated and jointly denoised by a LoRA adapted video diffusion Transformer. Dense DINOv3 features from observed views provide observation visual conditioning through a dedicated cross-attention pathway, while ground truth depth establishes cross view surface correspondences for multi-modal consistency during training. At inference, the pretrained generative model's decoder reconstructs all three modalities from the generated latents. RGB is recovered directly, while deterministic inverse color mappings recover relative depth values and semantic labels from the decoded geometry and semantic maps, without separate task specific prediction heads. On ScanNet, UniScene achieves 21.18\,dB target-view PSNR, 55.89\% target-view mIoU, and 0.061 target-view geometry AbsRel using per view ground truth median alignment, outperforming prior state-of-the-art methods on most metrics. Follow us at this https URL.

---


### 519. [SafeSG: Detect Late, Repair Early with Scene Graphs for Safer Next-Scale Autoregressive Image Generation](https://arxiv.org/abs/2612.10820)

**<font color=#1a73e8>作者：</font>** Samarth Raina, Renjith Prasad Kaippilly Mana, Aayush Ranjan 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Open-weight text-to-image models can be prompted to produce harmful images, such as graphic violence or nudity, and making them safer without degrading what they draw remains hard. Existing defenses erase unsafe concepts, steer sampling or fine-tune on safety data, but they often remove only part of the harm or alter the scene well beyond it. Even methods that localize their edits do not say which objects made an image harmful, so their repairs cannot be checked and training cannot focus on the content that caused the harm. We propose SafeSG, a two-part method for next-scale autoregressive models. Both parts use a scene graph read from the model's own intermediate previews, with each object scored for harm. Scene-Rewind repairs a generation while it runs. We find that in these models harm is decided early but revealed late: a vision-language judge detects it reliably only midway through generation, when rewinding a little no longer removes it. Scene-Rewind therefore checks for harm at that midway point, rewrites the scene description from the graph and regenerates from an early scale. Scene-Graph Repair Tuning (SGRT) then fine-tunes the model on these repairs inside the graph-flagged regions, so that it draws less harm and repairs succeed sooner. On held-out violent prompts, SafeSG cuts the harmful outputs of Infinity-8B from 98% to 8-14%, well below the best published methods, without harming benign prompts or image quality; on adult art-study prompts, it reduces detected nudity from 62% to 1%. Scene graphs thus make it possible to detect, repair and train against harm at the level of the objects that cause it, with every change open to inspection. Code and resources: this https URL

---


### 520. [PMVSplat: Pyramidal Multi-View Stereo-Based Generalizable 3D Gaussian Splatting](https://arxiv.org/abs/2612.10824)

**<font color=#1a73e8>作者：</font>** Shu Chen, Mengze Jia  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Generalizable 3D Gaussian splatting (3DGS) methods have demonstrated remarkable performance in novel view synthesis, achieving fast rendering speed and high image quality without requiring per-scene optimization. However, their performance degrades significantly when applied to scenes containing large textureless regions, due to ambiguities arising from similar color distributions. To address this limitation, we propose PMVSplat, a pyramidal multi-view stereo (MVS)-based generalizable 3D Gaussian splatting framework that synthesizes novel views in a coarse-to-fine manner. Specifically, multi-scale cost volumes are constructed to formulate multi-resolution 3DGS representations, which are used to render novel views at different scales. To effectively transfer prior knowledge from coarse to fine scales, an online knowledge distillation strategy is introduced to constrain the feature distribution at finer scales to be consistent with that at coarser scales. Furthermore, to enable scale-invariant feature matching, PMVSplat performs cross-scale feature matching during cost volume construction. Experimental results on six mainstream datasets demonstrate the superior generalization capability of the proposed method across diverse scenes. Code is available at this https URL.

---


### 521. [NFL-World: A Multimodal World Model for Understanding American Football Plays](https://arxiv.org/abs/2612.10827)

**<font color=#1a73e8>作者：</font>** Haisen Kang, Chen Xu, Michael J. Lopez 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We introduce NFL-World, a multimodal world model for American football that learns compact, predictive game-state representations from synchronized video and player tracking. NFL-World first learns modality-specific representations through temporal prediction and compresses them into latent tokens. It then interleaves these tokens in a causal transformer trained to predict successive modality representations, integrating player interactions and visual context into a shared predictive state. Experiments show that NFL-World achieves the best overall performance among the evaluated methods in play classification, similar-play retrieval, and player-motion forecasting. Further analyses show that video complements tracking to improve tactical understanding, retrieval, and long-horizon forecasting, and that compression substantially reduces fusion computation without sacrificing play-understanding performance.

---


### 522. [Frustrated Pseudorandomness: Fast Generation of Bit Sequences with Improved Statistical Properties Using Reversed-Output Galois LFSR Pairs and Sparse Stochastic Clock Perturbations](https://arxiv.org/abs/2612.10831)

**<font color=#1a73e8>作者：</font>** Mario Stipčević  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Random numbers are widely used in science and technology and have gained increasing importance in neural networks, AI training, and cybersecurity. Their fast, hardware-efficient, and reliable on-chip generation remains a challenge. We investigate whether sparse physical randomness can improve wide parallel pseudorandom outputs. Our architecture combines two Galois linear-feedback shift registers (LFSRs) through reversed-index XOR pairing, optionally supplemented by stochastic clock perturbations. We examine 107/109-stage and 809/811-stage pairs producing 104-bit and 800-bit output words respectively. Direct parallel readout from single LFSRs failed almost all NIST STS tests, deterministic reversed-XOR pairing reduced these failures to 25/180 and 12/180 for the short and long generators, respectively, with FFT and Maurer Universal remaining the most challenging tests. Random acceleration of one register further reduced them to 1/180 and 5/180, while for randomized clocking of both registers the two investigated generators passed all NIST tests. The investigated architecture offers hardware-efficient generation of wide pseudorandom words, with potential applications in stochastic computing. Results demonstrate improved finite-sample statistical properties without implying full-rate physical entropy generation or cryptographic security.

---


### 523. [HRFlowNet: Hierarchical Reaction-Driven GFlowNet for Million-Scale Building-Block Libraries](https://arxiv.org/abs/2612.10833)

**<font color=#1a73e8>作者：</font>** Kai Zhao, Haiyang Yu, Renjie Wang 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Deep generative models have shown considerable promise for molecular design, but the limited synthetic accessibility of generated molecules remains a major obstacle to practical application. Reaction-driven Generative Flow Networks (GFlowNets) incorporate synthesis constraints by constructing molecules through reaction templates and building blocks (BBs), yet million-scale BB libraries induce extremely large flat action spaces. We propose the Hierarchical Reaction-Driven GFlowNet (HRFlowNet), a framework for reaction-driven molecular generation over large BB libraries. HRFlowNet employs a reaction-aware hierarchical policy that factorizes action selection into reaction, role-specific cluster, and leaf decisions, enabling structured full-library BB selection without random BB subsampling during action selection. It further introduces a reaction-depth-aware reward designed to discourage unnecessarily long reaction trajectories and balance target-property optimization with retrosynthetic recoverability. HRFlowNet operates over approximately 1.5 million BBs and 71 reaction templates. Across five Uni-Dock-guided target optimization tasks under a common budget of 64,000 requested generation attempts per run, HRFlowNet achieves more favorable docking scores than RxnFlow while maintaining comparable AiZynthFinder planning success rates. These results show that hierarchical action-space factorization and reaction-depth-aware reward shaping together enable effective reaction-driven molecular generation over million-scale BB libraries.

---


### 524. [AffordArt: Generating Interaction-Ready Articulated 3D Assets for Robotic Manipulation](https://arxiv.org/abs/2612.10836)

**<font color=#1a73e8>作者：</font>** Yuhan Gao, Shuhan Jiang, Zhi Jing 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Interaction-ready articulated 3D assets require accurate geometry, kinematic structures, and localized affordances for robotic manipulation. Existing articulated asset generation methods primarily focus on geometry and kinematics, with only a few providing part-level affordances that offer limited guidance for identifying local contact regions. To address this limitation, we propose AffordArt, an affordance-aware framework that takes a single image, its 2D part masks, and the total number of parts as input to jointly generate geometry, part segmentation, joint parameters, and voxel-level prehensile and non-prehensile affordances. AffordArt combines pretrained 3D geometric priors with a part-aware articulation branch in a dual-branch architecture. A Part-Aware Module (PAM) aggregates voxel features and models inter-part relationships for kinematic prediction, while its output is fused with voxel features to predict fine-grained affordances. We also use part visual tokens to provide consistent part-level visual cues for variational autoencoder (VAE) encoding and latent generation. In addition, we augment PartNet-Mobility assets with fine-grained 3D affordance annotations aligned with geometry and part identities through a semi-automatic pipeline. Extensive experiments show that AffordArt outperforms existing methods in geometry and articulation generation, while its generated affordances facilitate robotic interaction data collection in simulation. Real-to-sim-to-real evaluations further demonstrate the feasibility of directly replaying complete simulation trajectories on real objects. The project page is available at this https URL .

---


### 525. [A2CFlow: Range-Aware Rectified Flow for Efficient Adverse-Weather LiDAR Restoration](https://arxiv.org/abs/2612.10841)

**<font color=#1a73e8>作者：</font>** Peiyang Ni, Xiaorui Sun, Lu Zhang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Adverse weather degrades LiDAR measurements nonuniformly, leaving distant regions and missing-return locations weakly constrained by the corrupted observation. Effective restoration must therefore suppress weather-induced clutter while reconstructing clean geometry that is poorly observed or absent. We introduce Adverse-to-Clear Flow (A2CFlow), a conditional rectified-flow framework that generates a clean range-and-reflectance scan from Gaussian noise conditioned on a single adverse-weather observation. To account for spatially varying restoration difficulty, we propose Range-Aware Flow Scheduling (RAFS), a physics-informed reparameterization derived from observed range and return validity. RAFS assigns location-dependent flow times, providing difficult regions with cleaner training states and greater early sampling progress without changing the transport endpoints or increasing network evaluations. We further compress the transport into an efficient few-step distilled model that retains the benefits of range-aware scheduling. Extensive experiments demonstrate improved restoration fidelity and downstream perception on Adverse-KITTI, as well as zero-shot transfer to real adverse-weather scans, while retaining efficient inference.

---


### 526. [From Push to Pull: Rethinking Explanation Delivery in Automated Driving](https://arxiv.org/abs/2612.10842)

**<font color=#1a73e8>作者：</font>** Jan Hilbert, Celine Conzen, Philipp Wintersberger 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Explanations in automated driving can increase user trust and system understanding. However, to be effective, rather than interrupting, explanations must be delivered at the right time. Accordingly, most research asks when to push explanations to the user. However, this leaves a more fundamental question open: Should the vehicle decide when to explain, or should users pull explanations when needed? To answer this question, we conduct a within-subjects study (N = 29) in a fully automated driving scenario, comparing no explanations to multimodal push explanations and pull explanations requested via the center-stack touchscreen.
Both strategies improve system understanding without increasing workload, but only pull explanations increase trust. These effects generalize across users, with moderation by openness and age. Participants further perceived pull explanations as less intrusive yet reassuring.
As automated vehicles are already being deployed, pull explanations are both the more effective and the more readily implementable design choice for real-world in-vehicle interfaces.

---


### 527. [AnySyn: Making Unimodal Generators Any-to-Any Multimodal from Partially Observed Modalities](https://arxiv.org/abs/2612.10851)

**<font color=#1a73e8>作者：</font>** Guangyuan Li, Hongze Song, Shengbo Gao 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Clinical data are rarely complete across modalities. Sites follow different protocols and acquire only the sequences a clinical question needs. Each sample therefore observes only some modalities, and different datasets observe different ones. Prior methods cannot learn a joint model from such data. They train one generator per modality, require complete samples, or fix which modalities serve as inputs. We present AnySyn, which learns one joint generative model of all modalities from such partially observed data. The model performs any-to-any synthesis: given any subset of modalities, including the empty one, it generates the rest. AnySyn trains the joint model through its projections onto the modalities each sample observes. With lightweight modality attention layers, AnySyn reuses an existing unimodal generator, both its architecture and its pretrained weights, and thereby turns it into a joint multimodal one. On volumetric brain MRI, AnySyn learns 5 modalities from 2 large-scale datasets, MR-RATE and BraTS, in which no sample has all 5. It improves generation quality over independent unimodal generators and joint-modeling baselines, and a blinded user study with clinicians supports its realism. More importantly, it synthesizes modalities that a dataset never contains, such as SWI for BraTS and T1ce for MR-RATE. Its synthetic data also train brain-tumor segmentation better than those of other generators. Experiments on natural images indicate that it applies beyond medical imaging. Code and model weights are available through this https URL.

---


### 528. [DERM-Clu: A Diffusion-based Explainable Representation Model using Clustering for Skin Lesion Classification](https://arxiv.org/abs/2612.10858)

**<font color=#1a73e8>作者：</font>** Suparshva Jain, Amit Sangroya, Lovekesh Vig  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Accurate and interpretable clinical decision support is critical in dermatology, particularly for melanoma classification. We propose an inherently explainable framework that combines generative modeling and clustering to produce clinically meaningful concept representations. Specifically, we employ a diffusion-based autoencoder to learn rich latent embeddings from dermoscopic images, capturing nuanced visual patterns associated with melanoma and benign lesions. These embeddings are subsequently clustered to generate concept vectors, each corresponding to a distinct clinical feature or phenotype. Physicians can interactively select relevant concept vectors from a small set of representative examples, enabling a transparent and human-understandable rationale for the final classification decision. Our approach bridges the gap between high-performance deep learning models and clinical interpretability, offering a novel paradigm for explainable melanoma diagnosis that aligns model outputs with expert reasoning. Experimental results demonstrate that the method not only achieves competitive classification accuracy but also provides intuitive explanations that can support informed clinical decision-making.

---


### 529. [Recovering Predictions without Regretting Decisions: A Cone-constrained Prediction Recovery for Decision-Focused Learning](https://arxiv.org/abs/2612.10859)

**<font color=#1a73e8>作者：</font>** Junhyeong Lee, Sangjin Jin, Yongjae Lee  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Decision-Focused Learning (DFL) often improves decision quality at the expense of prediction accuracy, a phenomenon commonly interpreted as an inherent trade-off. We challenge this interpretation. Exact regret depends on a prediction only through its induced decision, leaving the prediction unidentified within the corresponding decision-equivalence region. Consequently, poor prediction accuracy can reflect unclaimed degrees of freedom rather than a necessary cost of decision quality. Simply adding prediction error to the training objective does not isolate this freedom, because it can also change which decision region is selected. Motivated by this observation, we propose Cone-constrained Prediction Recovery (CPR), a post-hoc recovery method that refines a trained predictor within anchored convex subsets of the optimality cones of its base decisions. CPR jointly corrects the predictor's affine mapping through a convex quadratic program. The base predictor is always feasible, guaranteeing that prediction error cannot increase; for linear optimization with unique base solutions and strict anchoring, CPR preserves the returned decisions and regret on the correction instances. We further characterize the irreducible prediction error through projection onto the optimality cone and derive a regret-dependent lower bound. Across five DFL methods on standard DFL benchmarks and a real-world problem, CPR substantially reduces prediction error while leaving regret nearly unchanged, without retraining or access to the original training procedure.

---


### 530. [DMVA-GS: Depth-guided Generalizable 3D Gaussian Splatting with Multi-scale Voxel Attention Fusion](https://arxiv.org/abs/2612.10864)

**<font color=#1a73e8>作者：</font>** Shu Chen, Wanli He, Jianbiao Zhu  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Existing generalizable 3D Gaussian Splatting (3DGS) methods still face several critical challenges: 1) Inaccurate depth estimation often leads to geometric reconstruction errors. 2) The lack of explicit cross-view consistency introduces ambiguities during feature aggregation. 3) The number of Gaussians increases with the number of input views, resulting in overfitting and further limiting generalization performance. To address these limitations, we propose DMVA-GS, a novel multi-scale 3DGS feed-forward inference network. We first enhance the model's robustness in depth prediction by introducing external supervision and by designing a coarse-to-fine prediction network and an improved cost volume. Then, we incorporate geometric consistency constraints via reprojection to strengthen the geometric awareness of our network. In addition, we propose a voxelized representation and a novel voxel attention mechanism that aggregates Gaussians within each voxel, enabling strong control over Gaussian density and mitigating the over-growth problem. Experimental results on the RealEstate10K, ACID, DTU, Real Forward-Facing, NeRF Synthetic, and Tanks and Temples datasets demonstrate that DMVA-GS achieves state-of-the-art performance in cross-dataset generalization. Code is available at this https URL.

---


### 531. [Structure-from-Motion by Looping a Feedforward Transformer](https://arxiv.org/abs/2612.10865)

**<font color=#1a73e8>作者：</font>** Linfei Pan, Samuel Rota Bulò, Nikhil Keetha 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Feedforward 3D reconstruction models predict cameras and geometry in a single pass: unlike classical Structure-from-Motion, they cannot refine their estimates, and their accuracy drops on more difficult problems. We trace this degradation to their fixed depth: in a controlled study, trained transformers propagate pose information only locally through the graph of overlapping views, and the depth they need grows linearly with the view-graph radius. We propose a simple, architecture-agnostic recipe that loops a pretrained feedforward model, adding depth at test time by reusing its weights and letting the model correct its own estimate, with the image encodings re-injected at every iteration as an anchor. Trained at random depths with the memory of a single pass, it stays stable far beyond its training horizon and adapts its iterations to each input. Applied to VGGT-$\Omega$, the recipe yields LoopMap, which outperforms all feedforward and optimization-based baselines in camera and geometry accuracy across 23 datasets on average, with margins that grow on hard view graphs and long sequences. Iterating improves accuracy even on the easiest view graphs, and the same model also reconstructs scenes incrementally, hierarchically, or across sessions without being trained for it. We release model weights and code.

---


### 532. [BDRL: Budget-Aware Dual-Fidelity Reinforcement Learning for De Novo Drug Design](https://arxiv.org/abs/2612.10870)

**<font color=#1a73e8>作者：</font>** Guozheng Sun, Xiuyuan Hu, Guoqing Liu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> De novo drug design is a burgeoning frontier in AI for Science, where candidate molecules are typically optimized via computational predictions of protein--ligand binding affinities. A fundamental challenge in this domain is the inherent trade-off between the efficiency and accuracy of binding affinity scoring tools. While low-fidelity tools such as QuickVina-2 offer rapid but coarse estimates, high-fidelity tools like Boltz-2 provide superior precision at a substantially higher computational cost. Existing approaches usually employ single prediction fidelity, leading to either suboptimal optimization or inefficient resource usage. To address this, we propose BDRL, a Budget-Aware Dual-Fidelity Reinforcement Learning framework for efficient and accurate molecular optimization. BDRL employs a molecule generator optimized with enhanced Group Relative Policy Optimization and introduces two agents to manage scoring resources. The Pro-Filter Agent selects promising molecules for low-cost Vina evaluation, while the Fideli-Refiner Agent selectively applies Boltz-2 re-scoring to pivotal samples, thereby correcting inaccuracies in low-fidelity evaluations. Experiments show that BDRL achieves a superior balance between computational cost and scoring quality compared to single-fidelity baselines, enabling efficient and accurate drug design under budget constraints.

---


### 533. [Deblurring Is Solved: An Open Framework for Making Motion Deblurring Reproducible and Accessible](https://arxiv.org/abs/2612.10878)

**<font color=#1a73e8>作者：</font>** Nikita Alutis, Egor Chistov, Dmitriy Vatolin  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> More than a hundred motion deblurring methods have released code and weights, but their reported results are rarely comparable. The same NAFNet-64 weights, for example, score 33.08 or 33.71 dB on GoPro depending on a test-time option, and papers also differ in test frames, input variants, and GPUs. We present Deblurring Is Solved (dbis), a framework that puts these methods under one evaluation protocol and one interface. It includes a benchmark, a public leaderboard, and a model zoo with clean rewrites of the networks in plain PyTorch and optimized versions of these rewrites. The benchmark runs 105 methods with their released weights and original code on eight test sets, scores every output frame with 10 metrics and measures latency on one GPU. Using the benchmark, we find that rankings on GoPro, the dataset most papers report, are a poor guide to performance on other test sets. Across 118 GoPro-trained variants, the Spearman correlation between PSNR on GoPro and on the real-blur BSD dataset is -0.02, and the best method on GoPro scores below the unprocessed input on BSD. The leaderboard, all scores, the pip package and 374 models are available at this https URL

---


### 534. [Noise Forcing: Noise-Aware Teacher Supervision for Few-Step Visual Generation](https://arxiv.org/abs/2612.10879)

**<font color=#1a73e8>作者：</font>** Yijing Cui, Conglang Zhang, Zihao Yang 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Distribution Matching Distillation (DMD) enables efficient few-step visual generation by aligning student and target distributions. However, DMD suffers from a distribution mismatch between student-generated noisy states and the teacher's target noisy-state distribution. To address these issues, we first analyze the impact of distribution mismatch on DMD supervision and establish an upper bound on teacher prediction error that increases with the KL divergence between target and student noisy-state distributions. Motivated by this analysis, we propose Noise Forcing, a unified distillation framework that exploits the noise process for both teacher correction and supervision regulation. Specifically, Noise-Cycle Correction (NCC) performs local re-noising followed by teacher-guided recovery to reduce distribution mismatch while returning the teacher input to its original noise level. High-Noise Gating (HNG) selectively activates corrected DMD supervision in high-noise regions using an offline-calibrated threshold, while retaining adversarial supervision throughout the noise range. Extensive experiments on text-to-image and text-to-video generation demonstrate the effectiveness of Noise Forcing, achieving an FID of 15.83 (17.7% lower than DMD2) and a VBench total score of 85.25, with further improvements across different distillation frameworks.

---


### 535. [Beyond Voice Activity: Robust Turn-Taking Prediction for Full-Duplex Speech Interaction with Real User Conversations](https://arxiv.org/abs/2612.10891)

**<font color=#1a73e8>作者：</font>** Heyang Liu, Maomin Zhou, Ziyang Cheng 等 19 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Seamless speech interaction requires determining whether a model should listen or take over based on the user's dialogue content and speech clues. A plug-and-play streaming state prediction module enables full-duplex speech interaction while preserving the intelligent capabilities. However, our evaluation on real user recordings reveals an excessive reliance on acoustic cues and mismatch with conversational norms, resulting in severe deterioration in real-world applications. To address this limitation, we propose RoCS-Turn, a prediction model that integrates user dialogue context with current acoustic features to enable effective dialogue state prediction. Through careful data collection and causality-aware interaction-state annotation, we establish a pipeline for producing training data from real-world interactions. For accurate context, we further integrate staggered multi-stream adaptations to enable stable prediction at each 160ms step. By estimating the probability of substantive user speech resumption within multiple future horizons, RoCS-Turn enables adaptive waiting during pauses and outperforms open-source models in real-world evaluations.

---


### 536. [Joint Interpretability-Guided Pruning and Near-Optimal Weight Quantisation for Deep Vehicular Channel Estimators](https://arxiv.org/abs/2612.10893)

**<font color=#1a73e8>作者：</font>** Simbarashe A. Ngorima, Albert S. J. Helberg, Marelie H. Davel  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Deep learning based wireless channel estimators achieve strong performance but remain too large for deployment on resource constrained vehicular on-board units. Existing compression approaches for wireless estimators address structural pruning or weight quantisation in isolation, and the post-training quantisation (PTQ) methods used in this literature offer no theoretical guarantee on the resulting distortion. We present a joint compression pipeline combining interpretability-guided structured pruning with an adapted near-optimal vector quantiser (TurboQuant), demonstrated on the DPA-RDCNN IEEE 802.11p estimator. We show that the per-filter reconstruction error induced by vector quantisation satisfies a bound within a factor of 2.7 of the information-theoretic lower bound at any bit-width, and which applies by construction to any deep estimator using weight normalisation. Experiments across six vehicular channel models and five training seeds show that the joint pipeline preserves bit error rate at 4-bit over all pruning levels evaluated. At 2-bit, TurboQuant remains link-functional at compression ratios up to $86.2\times$, where both uniform PTQ baselines collapse to near-random output.

---


### 537. [WeaveFuse: Coordinate-Level Knowledge Fusion with Dual-Signal Knowledge-Integrity Screening for One-Shot Federated Learning](https://arxiv.org/abs/2612.10896)

**<font color=#1a73e8>作者：</font>** Bowen Li, Yu Lu, Nan Jiang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Some deployments let clients train independently and coordinate only once: periodically reconnected sensor fleets, for instance, or cross-institution collaborations. They must fuse their knowledge into a single artifact whose integrity cannot be repaired by later rounds. Existing fusion rules give each client a scalar or per-layer trust coefficient, and existing integrity screens compare a submission with its own history; neither represents localized expertise at the level of individual coordinates, nor verifies the fused knowledge itself. We propose WeaveFuse, which treats fusion and integrity as one calibrated procedure: a client-by-coordinate authority matrix calibrated once on trusted pooled data and frozen, an anchored displacement screen with CUSUM, and a functional watchdog that verifies whether the fused model still serves the task. Across three tabular benchmarks, three partitions and three seeds, WeaveFuse wins 199 of 216 evaluation settings against the strongest baseline. A passive per-coordinate Fisher rule of the same granularity stays far behind, which isolates task supervision as the source of the gain. On a CIFAR-10 CNN the fine-grained gain persists, although the useful unit shifts from the coordinate to the neuron, so the best granularity is architecture-dependent. The two signals expose disjoint failure modes. Label inversion evades the displacement threshold in every round and is caught by CUSUM alone in only 33%, yet the deployed two-signal monitor catches it in 96.7% of rounds. A constraint-optimized adversary that evades both public screens by construction is detected and rolled back in every attacked round.

---


### 538. [Beyond Class Balance: Concept-Aware Coreset Selection for Object Detection](https://arxiv.org/abs/2612.10905)

**<font color=#1a73e8>作者：</font>** Zhaoyang Wang, Haiyong Chen, Binyi Su 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Training object detectors on large-scale datasets incurs substantial computational and storage costs. Coreset selection reduces these costs by identifying compact subsets that retain most of the full dataset's utility. However, many existing methods emphasize image-level representativeness or class balance, providing limited control over intra-class variations in appearance, viewpoint, scale, context, frequency, and learning difficulty. We propose ConCore, a concept-aware coreset selection framework that preserves informative intra-class structure under limited image budgets. ConCore uses a frozen visual foundation model to extract object-level representations and discovers concepts independently within each class. A normalized participation ratio (NPR) captures class-specific intrinsic feature dimensionality to determine concept granularity, while frequency-normalized concept difficulty (FNCD) identifies concepts that are disproportionately difficult relative to their frequency. ConCore first selects a compact subset to maximize concept coverage, then allocates the remaining budget to images yielding the largest marginal reduction in difficulty-weighted residual concept risk. This diminishing-returns objective prioritizes difficult and underrepresented concepts while suppressing redundancy, without manually tuned trade-off weights. Experiments across datasets, budgets, and detector architectures show that ConCore consistently outperforms random sampling, class-balanced selection, and existing coreset methods, particularly under small budgets.

---


### 539. [Adapting Sinhala Moderation to New Writers: A Matched-Writing Benchmark at a Fixed Human-Review Budget](https://arxiv.org/abs/2612.10911)

**<font color=#1a73e8>作者：</font>** Umesh Tharuka Malaviarachchi  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Sinhala moderation systems must handle native script, Romanized Sinhala (Singlish), and Sinhala-English mixed writing. We study targeted personal harassment using three authored collections with 230 scenarios and 690 messages. Each scenario was submitted in three intended writing forms. A character n-gram classifier attained 73/75 correct decisions (97.3%) on a grouped pilot test. IndicGuard and MrGuard-3B attained 42/75 (56.0%) and 35/75 (46.7%) under a mapping from their broader safety policies to the local labels. The unchanged character classifier attained 94/150 (62.7%) on a separate collection from new writers. In the frozen four-writer evaluation, adding 72 labeled examples from earlier writers reduced harmful messages automatically allowed from 30/120 to 0/120 when each character classifier routed 24 of 240 messages to review. Safe messages automatically blocked fell from 9/120 to 5/120, with an exploratory interval that included zero. An XLM-R comparison added after the original evaluation produced 96/120 missed harms before adaptation and 66/120 afterward at the same budget. These results describe transfer and adaptation on one authored evaluation set.

---


### 540. [FedInteract: Shapley Interactions Shape Learning Coalitions in Federated Learning](https://arxiv.org/abs/2612.10914)

**<font color=#1a73e8>作者：</font>** Manuel Röder, Frank-Michael Schleif  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Existing Shapley value-based Federated Learning (FL) methods assign each client a single contribution score, yet a client with limited individual utility can become highly valuable when paired with a complementary partner. We propose FedInteract, to our knowledge the first FL method to form coalitions from Shapley Interaction Indices between clients. FedInteract approximates n-th order Shapley Interaction Indices to quantify synergies and redundancies among subsets of up to n clients, groups clients with strong positive interactions into learning coalitions, and aggregates updates hierarchically, first within coalitions to exploit complementarity, then across coalitions to preserve diversity. Because it operates solely on the server-side aggregation step, it wraps any communicate-then-aggregate FL method at no additional communication cost. Two server-side optimization routines, gradient pre-caching and client drift detection, reduce repeated interaction estimation to a fraction of its naive cost. We formulate coalition formation for arbitrary-order interactions and instantiate and evaluate it at the 2nd (pairwise) order. Experimental results across vision and language benchmarks under non-IID partitions show that FedInteract can accelerate model convergence and improve per-class performance balance, particularly under severe data heterogeneity, while reducing to the underlying server aggregation method when no positive interactions are found.

---


### 541. [Looped Conditioning for Generative Image Restoration](https://arxiv.org/abs/2612.10918)

**<font color=#1a73e8>作者：</font>** Tongtong Cheng, Xiaoxu Chen, Kai Li 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Strong multimodal generative models provide rich visual knowledge, but task adaptation requires turning that knowledge into effective task control. All-in-one image restoration makes this challenge concrete: diverse degradations must be removed while the underlying scene is preserved. We approach adaptation as learning a task interface to a frozen generator. Looped Conditioning repeatedly integrates vision-language evidence into a compact state through a shared block, then maps the refined state to residual features at native text-conditioning positions. This separates the computation used to construct a condition from the generator's sampling schedule. The resulting 11.60M-parameter interface is trained with dual-exit anchored flow supervision while the pretrained encoder, diffusion transformer, and autoencoder remain frozen. It retains the native sequence layout and image-token path and requires one eight-step sampling trajectory per image or tile. Evaluation on 3000 image pairs from three public benchmarks demonstrates effective restoration across diverse degradations, with strong reference-based perceptual results on FoundIR and GGT-100K. These results support recurrent condition processing as a practical task interface for frozen multimodal generators.

---


### 542. [ManyUp: Multi-View Any Feature Upsampling](https://arxiv.org/abs/2612.10935)

**<font color=#1a73e8>作者：</font>** Hyeonseo Yu, Hyunah Ko, Mungyeom Kim 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Lifting 2D features from pretrained visual foundation models (VFMs) onto reconstructed 3D geometry is a compelling paradigm for open-world 3D scene understanding, yet it faces two tightly coupled challenges: coarse patch resolution and cross-view inconsistency. Existing approaches address these issues in isolation. We introduce ManyUp (Multi-view Any Feature Upsampling), a feature-agnostic framework that jointly upsamples and aggregates multi-view features from any frozen VFM in a single feed-forward pass. Learning correspondences implicitly via all-to-all cross-view attention scales poorly to dense pixel queries and tends to overfit to a specific backbone. Instead, we use dense 3D pointmaps readily available from geometric foundation models as an explicit geometric bridge across views. Specifically, ManyUp extends the local 2D window attention to a multi-view 3D neighborhood, in which each high-resolution pixel query attends to its $K$ nearest 3D patches across all views. Trained once, ManyUp generalizes zero-shot to unseen VFMs while preserving their native feature spaces. Across 2D and 3D tasks including open-vocabulary segmentation, mask transfer, part segmentation, part-aware grasping, and robot manipulation policy learning, ManyUp consistently outperforms prior upsampling and lifting baselines, and matches or surpasses recent self-supervised 3D foundation models under 3D linear probing.

---


### 543. [VoLoDSplat: Voxel-based Hierarchical Feed-forward Gaussian Splatting](https://arxiv.org/abs/2612.10951)

**<font color=#1a73e8>作者：</font>** Yuru Xiao, Qiaowei Miao, Kui Jiang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Feed-forward Gaussian Splatting has significantly enhanced reconstruction efficiency by predicting Gaussian primitives in a single this http URL, deploying these models in unbounded, urban-scale environments exposes a critical depth-resolution dilemma: uniform spatial voxelization either causes severe sampling aliasing in distant views or incurs prohibitive memory overhead and rendering bottlenecks due to an overwhelming number of redundant primitives. To break this bottleneck, we present VoLoDSplat, the first voxel-based feed-forward framework that natively generates a hierarchical Level-of-Detail (LoD) representation without per-scene optimization. Our core insight is an information-theoretic densification strategy: rather than indiscriminately processing the entire volume, the network dynamically gates spatial densification by evaluating localized feature variance, allocating computational resources strictly to regions with intricate geometric structures. Coupled with a localized cross-level aggregation mechanism, VoLoDSplat intrinsically resolves cross-level spatial conflicts in a single pass. Extensive evaluations on indoor and large-scale outdoor datasets demonstrate that VoLoDSplat successfully transitions feed-forward reconstruction from bounded scenes to on-the-fly, industrial-grade urban simulations, achieving state-of-the-art photometric quality and supports high-fidelity real-time rendering. Code and data for this paper are at this https URL.

---


### 544. [3DE-Agent: Toward Universal Instruction-Driven Agentic 3D Editing](https://arxiv.org/abs/2612.10959)

**<font color=#1a73e8>作者：</font>** Liyi Chen, Guowen Zhang, Pengfei Wang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Most existing 3D editing methods rely on either dedicated task-specific workflows or learned editing mappings that suffer from scarce paired 3D assets, thereby limiting their ability to support diverse and complex editing instructions. Agents offer a promising route toward a unified 3D editing interface through autonomous planning and dynamic tool composition. However, the lack of functional tools tailored to 3D editing limits their ability to produce high-quality editing results. To address these challenges, we present 3DE-Agent, which uses its own editing experience to identify functional gaps and improve reusable tools for subsequent tasks. First, we propose Feedback-Driven Tool Evolution, which leverages the agent's reasoning capabilities to analyze execution issues and revise tool implementations through self-improvement, accumulating experience into reusable 3D editing functions. Second, to mitigate artifacts introduced by tool calls, we propose Data-Driven Refiner Learning to train a multi-view refinement model, named Refiner. The training data are constructed by 3DE-Agent itself from existing 3D scenes and used to supervise learning via hybrid-policy self-distillation. Experiments demonstrate that 3DE-Agent supports both simple and complex editing instructions through a unified interface, while producing significantly better editing results than previous methods, even when they are dedicated to specific editing tasks.

---


### 545. [CoSR: Memory-Efficient FP8 Training for Multitask Reinforcement Learning](https://arxiv.org/abs/2612.10972)

**<font color=#1a73e8>作者：</font>** Yuliang Cai, Qiyang Zhou, Yuanjian Wu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> FP8 reduces compute and memory costs in large-scale deep learning, but bootstrapping, nonstationary targets, and closed-loop feedback between policies and data distributions make deep reinforcement learning sensitive to low-precision perturbations. High-capacity multitask critics further increase training-state memory costs. We find that deterministic writeback in FP8-resident online actor--critic training can suppress updates smaller than the quantization step, degrading long-term performance. Independent stochastic rounding (SR) preserves these updates in expectation but ignores error interactions in forward and backward matrix operations and Adam state updates, allowing locally unbiased noise to accumulate into substantial optimization perturbations. We propose CoSR, an operator-aware joint SR framework. CoSR uses forward/backward channel correlations and the coupled effects of Adam's first and second moments on update directions to coordinate correlations among rounding errors while preserving elementwise rounding probabilities and unbiasedness. It requires no per-parameter compensation buffers, reducing persistent-state memory overhead; major weight matrices and Adam states reside in FP8. Across diverse reinforcement-learning benchmarks, including DeepMind Control Suite and Meta-World, CoSR achieves performance comparable to the high-precision baseline while reducing training-state memory and peak GPU memory by 73.69% and 62.84%, respectively. These savings enable wider critics, yielding substantial multitask performance gains under the same hardware budget.

---


### 546. [Evaluation of a Cross-Domain SSL-Pretrained Point-Cloud Encoder on Aerial LiDAR](https://arxiv.org/abs/2612.10974)

**<font color=#1a73e8>作者：</font>** Nischal Singh  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Each point-cloud domain still gets its own model, trained from scratch on its own labels. Point-cloud self-supervision has followed scaling \emph{within} domains rather than across them. Utonia is a step towards one encoder for all point clouds, pretrained jointly over five domains; remote sensing is one of them, but as aerial \emph{photogrammetry}: no aerial LiDAR is in its pretraining mixture, and neither benchmark used here appears in it. Is a domain-specific encoder still necessary? Keeping Utonia's 137\,M-parameter Point Transformer~v3 \emph{frozen} and training only a linear probe, decoder probe, or LoRA, we measure how well it segments two large-scale aerial LiDAR (ALS) benchmarks from different countries and sensors, DALES and FRACTAL, and what that saves in labels. On FRACTAL we reach \textbf{0.807 mIoU / 0.963 OA} on the full official test split using \textbf{3.6\,\% of the training area}, exceeding the published fully-supervised RandLA-Net baseline (0.772 mIoU/ 0.961 OA); on DALES, with the full training area, we match KPConv's published mIoU (0.815 vs 0.811).

---


### 547. [From Raw Text to Universal Dependencies Revisited: Monolingual Versus Mmultilingual Models Using Parameter-Efficient Training](https://arxiv.org/abs/2612.10975)

**<font color=#1a73e8>作者：</font>** Tiberiu Boros, Radu Chivereanu  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> This paper revisits raw text processing to Universal Dependencies (UD) by evaluating DeBERTa-v3-large combined with parameter-efficient fine-tuning (PEFT). We implement an end-to-end pipeline, featuring a custom tokenizer, POS tagger, lemmatizer, and a biaffine dependency parser-enhanced by adapter modules. We investigate two core questions: (1) how effectively DeBERTa-v3-large performs with adapters on monolingual UD treebanks, and (2) whether adapter-based tuning enables unconditioned, fully automated language identification and cross-lingual annotation. While frameworks like Trankit lack DeBERTa-v3 integration and systems like Udify rely on full parameter fine-tuning, our modular architecture isolates task- and language-specific representations within frozen base models. Empirical results on UD benchmarks show that adapter-tuned DeBERTa-v3-large yields strong monolingual accuracy across all processing stages while providing an efficient, scalable structure for multilingual transfer.

---


### 548. [PhysTune: Closed-Loop Physical Alignment of Autoregressive Motion Diffusion](https://arxiv.org/abs/2612.10992)

**<font color=#1a73e8>作者：</font>** Dohun Lim, Sungchan Kim  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Diffusion models generate expressive motion under diverse conditions and increasingly serve as planners for physics-based tracking controllers. When a plan exceeds the controller's capabilities or violates environmental constraints, tracking errors can accumulate over long sequences and disrupt the precise contacts required for human-object interaction. We introduce PhysTune, a reinforcement learning method that fine-tunes a pretrained autoregressive motion diffusion model using feedback from closed-loop execution in a physics simulator. We treat each motion chunk passed to the controller as a single action and the intermediate denoising states as latent variables. Using importance sampling over the latent denoising trajectory, we derive an unbiased estimator of the action likelihood ratio for chunk-level proximal policy optimization (PPO). Moving PPO clipping from individual denoising steps to the motion chunk ties the policy update to the action whose execution the simulator evaluates. We decompose the variance of the estimator into contributions from individual diffusion transitions and use this analysis to reduce variance by fixing the final denoising transition to that of the pretrained model. On long-term text-driven motion generation and human-object interaction tasks, PhysTune improves physical alignment between planned and executed motion and achieves higher execution success rate than existing methods. These gains hold across different motion planners and persist when PhysTune is combined with controller adaptation.

---


### 549. [One Model, Every Size: Training-Free Compression with Weight Tiles as Random Points](https://arxiv.org/abs/2612.10995)

**<font color=#1a73e8>作者：</font>** Haoyi Yang, Simon Kohaut, Devendra Singh Dhami 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Foundation models are released in only a few sizes per family, while deployment budgets vary continuously. We show that a single pretrained model can be compressed without any training to a continuum of sizes whose quality tracks the natively trained models of its family. TileWeaver cuts every linear layer into small weight tiles, keeps the most important ones and replaces each remaining tile with a pointer to its nearest neighbour in a large pool of candidates. The method rests on one observation: trained weight tiles behave like independent Gaussian points, so the replacement error depends only on the number of candidates. A sufficiently large pool of candidate tiles therefore makes every replacement cheap, and the fraction of kept tiles sets the model size continuously. The pool can be the kept tiles themselves or be generated from a seed; the generated pool is at least as good in perplexity, stores nothing, and lets one stored model serve every size. Across diverse model families, scales and architectures, varying the target size traces smooth curves over a wide range of sizes. At equal memory, the compressed models come close to or exceed the smaller natively trained models of the family and outperform training-free structured compression methods by a wide margin. With dedicated GPU kernels, they can be executed efficiently from the compact format.

---


### 550. [Erasing the Haunt: Explicit Effect Attribution for Object Removal](https://arxiv.org/abs/2612.10996)

**<font color=#1a73e8>作者：</font>** Waikit Xiu, Qiang Lu, Junbiao Chen 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Removing an object requires identifying its full visual footprint. Shadows and reflections can extend beyond its silhouette, while unrelated objects and their effects must remain intact. We introduce Explicit Effect Attribution (EEA), which models the selected instance's external effects separately from generative reconstruction. Given an image and an object mask, EEA uses object-conditioned relations over frozen multi-level DINOv3 features to associate scene evidence with the target. Scene-wide affinity complements these relations with distant appearance cues, while spatial refinement adjusts the predicted extent. Effect annotations and paired radiometric changes supervise the resulting external-effect field independently of image synthesis. The field, object mask, and a spatial margin define the editing region for a frozen generator; source compositing preserves content outside this region. On RemovalBench and RORD-Val, EEA with frozen FLUX.2 [klein] achieves PSNR scores of 27.66 dB and 26.24 dB, respectively. Controlled experiments on OBER-Test further show that accurate effect localization improves reconstruction quality while reducing background modification. To test reuse across generators, we transfer the same attribution checkpoint to frozen FLUX.1-Fill and improve reconstruction without retraining.

---


> [!TIP]
> 当前位于：**501-550**（第 11/14 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | **501-550** | [551-600](./part-12.md) | [601-650](./part-13.md) | [651-679](./part-14.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
