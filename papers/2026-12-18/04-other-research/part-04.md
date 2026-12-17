# 📦 其他研究 | 2026年12月18日

> 本类共 **261** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**151-200**（第 4/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | **151-200** | [201-250](./part-05.md) | [251-261](./part-06.md)

---

### 151. [RayLift: Beyond Rank-One Lifting for 3D Occupancy Prediction](https://arxiv.org/abs/2612.26376)

**<font color=#1a73e8>作者：</font>** Hongjung Lee, Jaewon Lee, Jihong Park 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Camera-based 3D semantic occupancy prediction requires inferring geometry and semantics behind visible surfaces, where foreground and occluded objects may belong to different classes along the same camera ray. Standard Lift-Splat-Shoot lifts 2D image features into 3D by assigning scalar-weighted copies along each ray, yielding a per-ray representation of rank at most one. Our analysis shows that, if scalar weighting alone provides insufficient feature separation across depths, the model requires additional variation from surrounding rays to confidently distinguish different semantic classes. We introduce RayLift, which relaxes the rank-one restriction by learning multiple feature heads per ray and using geometry-conditioned optimal transport routing to form depth-dependent feature mixtures before voxel aggregation. Near-to-far spatial propagation and visibility-conditioned temporal fusion additionally support occupancy inference in occluded regions. Experiments on Occ3D-nuScenes, SurroundOcc, and Occ3D-Waymo demonstrate consistent improvements. Notably, RayLift achieves 45.4 RayIoU on Occ3D-nuScenes and 36.6 mIoU on Occ3D-Waymo, exceeding ALOcc by 1.7 and 6.5 points, respectively.

---


### 152. [Estimating Operator Fatigue During Manual Assembly with a State-Space Model of Wearable Eye-Tracking Signals](https://arxiv.org/abs/2612.26384)

**<font color=#1a73e8>作者：</font>** Margaret Bowen, Shengbo Kang, Leonardo Venturoso 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Wearable eye tracking may help monitor operator fatigue during repetitive manual work, but estimates must generalize to people not seen during model training. Twenty-two adults completed a morning and a post-lunch assembly session while wearing an eye tracker and rated their sleepiness approximately every five minutes on the Stanford Sleepiness Scale (SSS), used as the fatigue measure. We propose a state-space model (SSM) that estimates an SSS-scaled fatigue state from relative eyelid closure and seven ocular geometry measures, each summarized over the 150 s preceding an assessment, and converts it into a probability of elevated sleepiness (SSS $\geq 4$) using the session and the elapsed time on task. Given only an SSS reference and an eye recording at the start of each session, the model achieved a pooled F1 of 0.713 and a ROC-AUC of 0.787 on participants excluded from training. This exceeded a classifier using only session and time on task (F1 0.660) and a control that started from the same SSS reference without eye data (F1 0.659), although with 22 participants these margins could not be confirmed with sufficient precision. Eyelid aperture was the main ocular contributor. In a secondary offline analysis, revealing one SSS rating approximately every 20 minutes to update the model raised F1 to 0.817, comparable to carrying forward the last revealed rating (F1 0.819). Together with the accompanying dataset of processed eye-tracking features, these results provide a basis for larger studies that combine ocular measurements with occasional self-reports and test fatigue-aware robotic assistance.

---


### 153. [CoFields: Learning Continuous Co-Membership Fields for 3D Instance Segmentation](https://arxiv.org/abs/2612.26390)

**<font color=#1a73e8>作者：</font>** Hongjung Lee, Jaewon Lee, Jinah Kim 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We introduce CoFields, a new representation that reformulates 3D instance segmentation as learning a continuous co-membership field. Our central idea is to model object relations over a continuous edge space, directly predicting whether any two 3D locations belong to the same object. We learn this field from multiview masks using Gaussian basis functions, each jointly modeling relations between two spatial neighborhoods. Their endpoint centers are learned independently of the Gaussians used for scene reconstruction, allowing the bases to adapt to instance structure and connect spatially separated object parts. Experiments on ScanNet++ and Replica demonstrate that CoFields outperforms prior methods in category-agnostic 3D instance segmentation. We further show that the recovered instances, coupled with language features, improve open-vocabulary semantic segmentation on both datasets.

---


### 154. [Draft the Gap: Faster Diffusion Sampling by Predicting the Response to Noise](https://arxiv.org/abs/2612.26392)

**<font color=#1a73e8>作者：</font>** Bowen Xiong, Chunyu Wu, Yujie Liu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In a pixel DDPM, reusing the last clean estimate for three calls nearly halves the mean RGB distance between images generated from the same state, even though the sampler still injects every scheduled perturbation. We compute each draw's direct effect exactly and train a Draft Head to predict the missing denoiser response as a weighted sum of clean estimates. On DDPM, giving the head the sampler's own draws reduces conditional energy distance by 42.9% relative to independent draws. On DiT-XL/2, Draft achieves a lower distance than a head retrained without the draws on 122 of 128 unseen class prefixes. Paired errors alone cannot establish these gains. We construct two samplers with identical output distributions and different paired errors. The sampler update determines when a correction can take effect. MiniMax-H3 builds each state from a clean estimate and fresh noise. A 2,304-coefficient video head corrects the input before the backbone resumes. At six calls it improves frame MUSIQ over matched reuse on 28 of 32 held-out scenes. Compared with eight calls, Draft cuts mean generation time by 22.7% across four timed conditions. Three four-person panels viewed the same 25 video pairs with method labels hidden. The first panel reported 91.7% visual ties among judged pairs (22/24) and the two panels without project members reported 90.5% (38/42).

---


### 155. [Leakage Containment by Typing](https://arxiv.org/abs/2612.26404)

**<font color=#1a73e8>作者：</font>** Hamed Nemati  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Microarchitectural leakage analyses are typically developed channel by channel: each new attack motivates a new operational semantics and a new type discipline. Leakage containment models (LCMs) offer a cleaner decomposition. They are axiomatic hardware-software contracts, expressed as execution-graph predicates, that describe which target executions and observer-visible leakage patterns are admissible on a given microarchitecture. What such models do not provide is a reusable account of what confidential information those graph patterns carry.
We present a type system formulated over axiomatic (LCM-style) semantics: the confidentiality assigned to an observation depends on the values that flow along the graph's value-carrying relations, not merely on instruction syntax. A source-to-graph front-end eliminates registers via def-use analysis, producing event-event edges over the same graphs the LCM-style contract manipulates. A two-layer typing discipline then operates on those graphs: event-typing rules propagate confidentiality along value-carrying edges (architectural reads-from rf and data dependence data, and the target-only microarchitectural reads-from rfx), while observation-typing rules lift event types to the quantities an observer can actually distinguish, e.g., effective addresses, branch predicates, control contexts, and exported witnesses. Channel-specific modeling is confined to the axiomatic layer and observer interface, i.e., the typing calculus is invariant. A modular refinement interface allows soundly lowering target observation types without touching the event rules. We prove a conditional-noninterference theorem over execution-graph families and showcase the framework on Spectre-v1 (with SLH), -v4, -RSB, and a data-dependent latency leak. We additionally mechanize the calculus and its soundness proof in Isabelle/HOL and implement the analysis as an LLVM pass.

---


### 156. [Optimal Boolean Rule Sets via Cover-Based Branch-and-Price](https://arxiv.org/abs/2612.26409)

**<font color=#1a73e8>作者：</font>** Quoc-Khang Tran, Samir Loudni  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Boolean rule sets are interpretable classifiers expressed as disjunctions of conjunctions. Column generation learns them over an exponential rule space, but integer-programming pricing limits scalability. We exploit the weighted-cover structure of reduced costs to develop two exact pricing approaches: generator search with reduced-cost bounds for Boolean data, and a constraint programming model based on \textsc{DNFCover}, a new global constraint on the weighted cover of a disjunction of conjunctions, for parameterized thresholds and relations between attributes. Both approaches are embedded in Boolean Rules via Branch-and-Price (BRBP), with two structure-preserving branching rules to certify optimal rule sets without full enumeration. On 16 CP4IM benchmarks, generator pricing achieves a median $173\times$ speedup over integer programming, and BRBP certifies 14 optima versus 7 for enumeration. On 56 numerical instances, hybrid pricing certifies 47 optima versus 31 for generator search alone. Across 21 datasets, BRBP achieves the best average accuracy rank among interpretable learners, while decision trees expressed as rule sets use $2.9$--$4.0$ times as many literals.

---


### 157. [AstralCache: Semantic Caching via Answer Selection and Trusted Reuse with Adaptive Learning](https://arxiv.org/abs/2612.26411)

**<font color=#1a73e8>作者：</font>** Hongyue Wang, Hanfang Yang, Yuheng Ma  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Semantic caching reduces inference costs by reusing previously generated responses for semantically similar requests. However, in existing approaches, myopic selection overlooks agreement and conflict among closely matched candidates, while conservative admission limits reuse by relying solely on the verification history of individual entries. In both cases, the evidence needed to make better decisions may already exist elsewhere in the cache. Motivated by this observation, we introduce AstralCache, a semantic caching framework that shares evidence across entries at both stages. For selection, AstralCache uses Shapley values to capture how candidates support or contradict one another, allowing collective evidence to overturn a narrow advantage in matching score. For admission, it learns from verification feedback across entries to recognize reliable reuse opportunities even for newly cached responses. We derive an exact linear-time algorithm for computing all Shapley values given the matching scores and establish asymptotic Bayes optimality under mild conditions. We further prove that AstralCache controls the error rate with high probability. Extensive experiments on seven text benchmarks show that AstralCache outperforms state-of-the-art semantic caches with both single- and multi-vector retrieval. Under matched error budgets, its correct reuse rate exceeds that of the strongest baseline by up to 24.47 percentage points.

---


### 158. [Information at the Boundary of Stochastic \texorpdfstring{$α$}{alpha}-Cascades](https://arxiv.org/abs/2612.26413)

**<font color=#1a73e8>作者：</font>** Jaeyoung Choi  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In a stochastic cascade, a node may remain inactive even when enough parents are active, making its activation threshold hard to infer. We study recovery of the full vector of integer thresholds from targeted interventions or shared passive observations. With known parents, we identify the counts that distinguish threshold candidates, characterize exact passive MAP accuracy, and derive graph-wide budget bounds. We develop BoundaryQuery (BQ) to allocate interventions across uncertain targets and characterize when reallocating the final trial improves joint recovery. With unknown parents, interventions on a known input pool can recover a target's threshold, while full-state passive observations can leave it unidentified. On graphs with 16 independent star targets, at a budget of 192 trials or episodes, adaptive BQ achieved $89.01\%$ graph-wide recovery, compared with $53.00\%$ for equal-allocation BQ and $82.22\%$ for passive MAP. Matched-prefix experiments supported the predicted final-trial gain.

---


### 159. [Mean-teacher-guided iterative data refinement for self-supervised distributed acoustic sensing data denoising](https://arxiv.org/abs/2612.26420)

**<font color=#1a73e8>作者：</font>** Huanhuan Tang, Shijun Cheng, Xiangfang Zeng 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Distributed acoustic sensing (DAS) records are often contaminated by strong random and coupling noise, and clean labels for supervised denoising are rarely available. Self-supervised methods based on Noisier2Noise and iterative data refinement (IDR) avoid this requirement by progressively refining pseudo-labels produced by the network itself. In IDR, however, the teacher network that generates the pseudo-labels is a hard copy of the student from the previous epoch. The training target therefore changes abruptly between epochs, and errors in the copied weights can accumulate during refinement. To address this issue, a Mean Teacher-based IDR (MTIDR) method was proposed for robust self-supervised denoising of DAS data. MTIDR inherits the two-stage warm-up and refinement structure of IDR but replaces the hard copy with a teacher whose weights are an exponential moving average (EMA) of the student weights and are updated at every iteration. An adaptive decay schedule lets the teacher follow the student closely during warm-up and become more stable during refinement, and a consistency loss between the student and teacher outputs provides additional supervision. The method requires no clean labels and adds no trainable parameters. Synthetic experiments demonstrated that MTIDR suppresses coupling noise more completely than IDR, causes less damage to the effective signal, and remains stable throughout training, whereas the performance of IDR fluctuates and degrades in the late stage. Applications to a DAS vertical seismic profile record and two Utah FORGE records with strong and weak signals showed that MTIDR reduces signal leakage and removes strong coherent noise more completely than IDR.

---


### 160. [Formally Verifying Signal's Security at the Machine-Code Level](https://arxiv.org/abs/2612.26424)

**<font color=#1a73e8>作者：</font>** Swarat Chaudhuri, Andrew Ferraiuolo, Anton Kovsharov 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Formal verification is an approach to software correctness in which one mathematically proves that a program satisfies a logical specification. While the method provides rigorous guarantees, it has historically been difficult to scale to real-world software. Here we show that advances in AI-based mathematical reasoning can help overcome this barrier. We introduce AlphaProof Code, a framework in which humans and AI agents collaborate on writing mathematical specifications in the Lean proof assistant, and autonomous agents write machine-checked proofs. We used AlphaProof Code to verify key security properties of the compiled machine code of libsignal, the reference implementation of the Signal messaging protocol. The proofs comprise about 4.0 million lines of Lean and rest on about 15,000 lines of human-vetted, Signal-specific specifications, alongside a reusable 15,000-line formalization of Arm machine-code semantics. These are the first security proofs for the unmodified compiled code of a widely deployed cryptographic implementation, and show that contemporary AI agents can verify real-world software down to machine code.

---


### 161. [FedCAE: Curvature-Aware Evidence for Federated Multi-Label Recognition](https://arxiv.org/abs/2612.26450)

**<font color=#1a73e8>作者：</font>** Junkai Hou, Zhu Meng, Fei Su 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Identifying co-occurring categories across clients with heterogeneous label distributions remains a key challenge in federated multi-label recognition. Current prompt-based approaches often underutilize frozen visual features, and their optimization is further hindered by strong feature correlations. This paper addressed these limitations by introducing FedCAE, a Curvature-Aware Evidence framework. FedCAE augments prompt-based prediction with an independently supervised evidence branch to establish a direct label-predictive decision boundary. To ensure efficient optimization under fixed communication budgets, we design a shared curvature preconditioner with client-specific spectral step sizes. Furthermore, a decoupled training paradigm and validation-driven probability fusion are proposed to optimally combine the evidence and prompt predictors without compromising their individual objectives. Experimental results show that FedCAE yields state-of-the-art results across standard three benchmarks including VOC2007, COCO2014 and NUS-WIDE. Our code will be released soon.

---


### 162. [The Duty to Remember Memory: the DORY Unified SKOS Thesaurus of Memory Definitions](https://arxiv.org/abs/2612.26458)

**<font color=#1a73e8>作者：</font>** Krysto Dagues de la Hellerie, Mokhtar Boumedyen Billami, Catherine Faron 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Memory systems have been studied across multiple domains. Psychology and cognitive neurosciences studied human memory, knowledge management surveyed and designed corporate memories for decades, and artificial intelligence research developed many types of memories including the latest agentic memory architectures. As a result, the term ''memory'' and its derivatives are now used across many domains with different, sometimes incompatible meanings, which produces confusion and misalignment in the claims, methods and results. Recent memory frameworks for AI agents either draw definitions from other fields, or provide their own interpretation of what memory is, making it difficult to compare proposals. This motivates our work on a unified thesaurus of the different forms of memory. In this paper, we bootstrap a SKOS thesaurus unifying definitions of the human, corporate and agentic memories grounded in a literature review. Such a thesaurus aims to serve as a reliable and reusable design tool to facilitate scientific communication and memory characterization of current and future memory systems.

---


### 163. [Legendre Flow Matching: Compact Generative Modeling of Irregular Time Series](https://arxiv.org/abs/2612.26460)

**<font color=#1a73e8>作者：</font>** Michail Spitieris, Massimiliano Ruocco  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Diffusion- and flow-based generative models for time series operate on the raw sequence, requiring expensive sequence architectures and a fully observed, regular grid. We propose Legendre Flow Matching (LFM), which models the distribution of time-series windows in the coefficient space of a truncated Legendre expansion. The projection is a fixed least-squares map -- no autoencoder -- so the only trained component is a small MLP velocity field on the coefficients; the coordinates are interpretable, and the continuous-time basis lets partially observed contexts enter through the projection alone, with a light training augmentation making forecasts robust to 30-50% missing context. One recipe serves both forecasting and generation, scoped by the truncation error to relatively smooth series. Across a standard forecasting benchmark spanning the smooth regime to the scoping boundary, LFM delivers competitive-to-best probabilistic accuracy and generates samples whose downstream predictive value matches that of real data; under substantial missing context it overtakes the strongest baselines even where it trails them when fully observed.

---


### 164. [Inertial-JEPA: Efficient Object-Centric World Modeling Based on Inertial Residuals](https://arxiv.org/abs/2612.26477)

**<font color=#1a73e8>作者：</font>** Tianchi Xu, Yuanxin Zhong, Wenbo Zhao 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Object-centric world models learn object-state transitions, but most do not explicitly model how interactions alter them. Routine motion dilutes rare interactions, making learning inefficient. To overcome these challenges, we introduce Inertial-JEPA (In-JEPA), a physics-informed, interaction-aware joint-embedding predictive architecture (JEPA) with an inertial prior and a single future-state objective. Inspired by Newton's law of inertia, In-JEPA linearly extrapolates each latest object representation from earlier history and calculates the deviation from this counterfactual continuation, denoted as "inertial residual". An attention-based residual mixer further relates these residuals across objects to capture interactions. This mechanism enables efficient learning: interaction-aware data sampling focuses training on samples in which motion changes, while stochastic residual-token concatenation provides a random subset of additional cues without altering observed history. With approximately 2% of CLEVRER training samples, In-JEPA matches or exceeds object-centric state of the art on CLEVRER reasoning and Push-T planning. On the more complex MOVi-C benchmark, its final-step rollout error is approximately 20% lower than a comparable object-centric model, alongside consistent gains in scale-independent latent error and decoded foreground mIoU. These results show that inertial residuals provide an explicit inductive bias for efficiently learning object interactions.

---


### 165. [RASplat: Reliability-Aware Gaussian Splatting for Generalizable Human Novel View Synthesis](https://arxiv.org/abs/2612.26485)

**<font color=#1a73e8>作者：</font>** Tao Wang, He Wang, Liting Ma 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Generalizable human novel-view synthesis aims to generate RGB images of unseen humans from novel viewpoints using RGB observations captured from known views. Existing depth-driven human Gaussian Splatting methods typically convert predicted depths directly into Gaussian centers, implicitly assuming reliable geometry. However, depth estimation is inherently uncertain, especially in ambiguous regions such as human boundaries and occlusions, causing unreliable geometry to propagate into Gaussian representations and produce floaters, surface misalignment, and duplicated structures. To address this issue, we propose \textbf{RASplat}, a reliability-aware human Gaussian Splatting framework that establishes an explicit reliability propagation pathway from geometric estimation to Gaussian attribute prediction. RASplat characterizes geometric reliability from multi-candidate responses and cross-view consistency, and incorporates this information with primary geometry in a unified 3D space to construct reliability-aware features for Gaussian prediction. Experiments on THuman2.0 and THumanSit demonstrate improved novel-view rendering quality, with fewer floating and ghosting artifacts and cleaner human boundaries. Evaluations on real-world captures further validate its robustness, particularly around human boundaries and occluded regions.

---


### 166. [Q-MORBO-Mix: A Hybrid Quantum-Classical, GPU-Accelerated Framework for High-Dimensional, Low-Data, Mixed-Variable Multi-Objective Bayesian Optimization](https://arxiv.org/abs/2612.26494)

**<font color=#1a73e8>作者：</font>** Shang-Chih Lin, Ray-Bing Chen, Chih-Yung Wu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Expensive engineering simulations in aerospace, turbomachinery, and computer experiments frequently combine heterogeneous mixed variables (continuous, ordinal integer, unordered categorical, and binary), non-convex multi-objective Pareto fronts, dimensionalities D = 2-200+, and tight budgets (N = 10-100). Existing Bayesian optimization (BO) and QUBO methods fail when all six demands coexist due to high-dimensional distance concentration, bit explosion from binary-expanding continuous coordinates, O(2^n) statevector QAOA memory walls, and non-convex Pareto omission under linear scalarization. We introduce Q-MORBO-Mix, a unified PyTorch CUDA framework integrating: (i) a four-type variable space with a Mercer-PSD three-scale mixed kernel under dimension-scaled LogNormal priors (DSP-MixedGP) and an automatic Bayesian Factorization Machine (BFM-QUBO) branch for D_disc >= 100; (ii) parallel dual-space (Euclidean + Hamming) trust regions; (iii) two-stage decoupled acquisition pairing normalized Augmented Tchebycheff batch QUBO solving with GPU projected Adam continuous refinement, feasibility repair, and exact qLogNEHVI/qLogNParEGO screening with Phase-I recovery; and (iv) a ComputeRouter spanning CPU small-sample GP fitting (N <= 128), GPU Exact Enumeration (n <= 16), CUDA Simulated Bifurcation (16 < n <= 4096), and VRAM-guarded QAOA/Sub-QUBO plugins. Across a B1-B9 suite (14 benchmarks, 8 seeds) on an NVIDIA GeForce RTX 3090, Q-MORBO-Mix passes 9/9 gates (0 crashes, 0% duplicates), outperforms BoTorch on 4D ZDT1/ZDT2 (+5.0%/+9.1%) and ctGP on 5D mixed design (+3.7%), boosts HV by +46.1% (200D) and +21.3% (80D 4M mixed), cuts evaluations by 61.9% vs random search (ratio 0.381), and delivers up to 21.3x GPU-SB speedup (0.00% median gap to exact/best-found; up to 2.13% over CPU-SA) within 24.0 MB default B1-B9 peak VRAM (1316 MB / 1.29 GiB under 8192-cand. stress).

---


### 167. [FlexTrack: Adaptive Frame Rate Control for Efficient Multi-Object Tracking on Edge Devices](https://arxiv.org/abs/2612.26504)

**<font color=#1a73e8>作者：</font>** Xujiang Tang, Yutao Tang, Lingying Zhao 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multi-camera edge multi-object tracking (MOT) incurs growing encoding, transmission, and inference costs as the number of concurrent streams increases. Frame rate determines both input workload and temporal evidence for motion prediction and cross-frame association, coupling resource control with tracking requirements. Our key observation is that the sampling density needed to maintain tracking quality varies across scenes and over time. We present FlexTrack, a closed-loop edge MOT system that treats source-side frame rate as a per-stream online control variable driven by tracking states. FlexTrack integrates a sampling-aware tracker and a window-level Mamba controller that reuses intermediate tracking outputs. Sources use controller feedback to select frames before encoding. On three public MOT benchmarks, FlexTrack reduces detector calls by 17.9-57.1% across sequences. It saves the least on sequences whose tracking accuracy is most sensitive to reduced frame rates and adjusts the rate over time within a sequence. In a four-stream RTSP/H.264 edge deployment, FlexTrack reduces the average network traffic rate by 24.87% and the number of processed frames by 35.35%. Average MOTA remains within 0.1 percentage points of Native when evaluated at each policy's processed timestamps. These results demonstrate that tracking-state feedback can guide source-side sampling to reduce detector calls and network traffic while maintaining tracking accuracy in deployment.

---


### 168. [Problem2Graph: A Dataset Pairing Problem Descriptions Grounded in Real-World Scenarios with Graph Formulations](https://arxiv.org/abs/2612.26508)

**<font color=#1a73e8>作者：</font>** Fanchen Bu, Soo Yong Lee, Kijung Shin  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Many real-world problems can be formulated on graphs by identifying the relevant entities, their relationships, and the desired outcomes. Such a formulation helps decision makers understand how the connections among entities affect their desired outcomes. Pairs of problem descriptions and reference graph formulations are useful in several settings. For example, instructors can use these pairs to create graph-modeling exercises with reference answers, and researchers can use them as training data for models that extract graph objectives from text. Yet few collections offer such description-formulation pairs. To this end, we present Problem2Graph, a dataset of 324 synthetic problem descriptions grounded in 54 real-world application scenarios. The descriptions are written in three genres (operational emails, team conversations, and meeting notes). Each description comes with a reference graph formulation that specifies what the nodes and edges represent and which graph objectives the decision calls for. We also provide the generation pipeline so users can extend the dataset with new scenarios and new problems. To make the descriptions realistic and faithful to their formulations, we ground each scenario in published references and specify the reference graph formulation before drafting each description. Our generation pipeline assigns writing, rephrasing, and refinement to different models, two of which also independently review each problem description. As a final quality-control criterion, we require two models not involved in generation to independently recover the intended objectives from every problem description.

---


### 169. [GlyphTune: Controlling Stroke Deformation for Chinese Semantic Typography](https://arxiv.org/abs/2612.26518)

**<font color=#1a73e8>作者：</font>** Kunchong Shi, Jing Zhang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Scene-level Chinese semantic typography requires strokes to depict objects while retaining the structural cues for character recognition. We present GlyphTune, a vector optimization framework that couples reference-based geometric regularization with diffusion-based semantic guidance on shared editable Bezier paths. Structure-Preserving Deformation Regularization (SPDR) combines point-, skeleton-, and region-level geometric regularization to regulate control-point placement, stroke-core coverage, and regional foreground occupancy, respectively. Path-Selective Score Distillation (PSSD) uses supplied role--stroke associations to select and independently render path subsets for role-conditioned masked distillation, restricting each local branch's direct gradients to its selected paths. Joint optimization with scene-level diffusion guidance produces editable SVG components. Ablations support complementary roles for core coverage and occupancy control and show an incremental role-level alignment gain from PSSD. GlyphTune achieves the highest mean scene- and role-level image--text alignment scores among the evaluated methods and improves OCR accuracy over ScDiff by 7.40 percentage points. The code of GlyphTune is available at the following address: this https URL.

---


### 170. [Anchored Graph Reinforcement Learning with Optimization Guidance for Real-Time Airport Ground Service Vehicle Dispatching under Flight-Time Uncertainty](https://arxiv.org/abs/2612.26519)

**<font color=#1a73e8>作者：</font>** Xinyun Lao, Baichuan Mo, Zhuojian Zhang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Uncertain flight timing and evolving fleet availability complicate online coordination of heterogeneous airport ground service vehicles. We develop a reinforcement learning framework that refines vehicle selection while preserving learned flight-choice probabilities. A frozen pretrained multilayer perceptron supplies these probabilities, and a bipartite graph attention network ranks feasible vehicles conditional on each candidate flight. During proximal policy optimization, bounded rolling-horizon mixed-integer optimization supplies assignment recommendations, and a reward based on schedule scenarios accounts for delay risk through a finite-scenario upper-tail mean. The deployed policy acts without the optimization expert. Simulations using data from Shanghai Pudong International Airport compare eight PPO configurations trained with four seeds and evaluated on 100 common randomized flight scenarios, together with deep Q-learning, three dispatching heuristics, and adapted GA-Improve and Neural-AGH benchmarks. All evaluated methods complete all required flight services on the tested scenarios. With a 15-min guidance horizon, the fully guided anchored policy reduces the vehicle task-count coefficient of variation (CV) by 34.5% relative to its guided pretrained anchor, with a mean change in daily schedule margin of +0.24 min. Its mean daily schedule margin is 1972.15 min, exceeding GA-Improve by 3.75% and Neural-AGH trained on this study's objective by 9.05%. The unanchored guided graph policy increases mean daily schedule margin by 4.86% and reduces vehicle task-count CV by 57.2% relative to deep Q-learning. These results support refining conditional vehicle selection to balance task allocation while retaining the timing buffer of a learned flight-choice policy.

---


### 171. [DELTA: Dense Long-Term Action Anticipation from Procedural Transcripts](https://arxiv.org/abs/2612.26522)

**<font color=#1a73e8>作者：</font>** Elena Bueno-Benito, Nicola Galliera, Mariella Dimiccoli  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Dense long-term action anticipation (DLTA) aims to predict future action sequences and their durations over long horizons. Existing approaches rely on costly frame-level temporal annotations for supervision. We investigate whether DLTA can instead be learned from video transcripts alone: ordered action sequences without temporal boundaries or duration labels. To this end, we introduce DELTA, the first framework for DLTA trained using only video transcripts. DELTA unifies temporal alignment, segmentation, and anticipation within a single encoder-decoder architecture, exploiting transcript supervision through three complementary objectives: weak temporal alignment, sequence-level consistency, and semantic grounding. Together, these objectives enable robust learning despite the absence of frame-level supervision. Experiments on three benchmark datasets establish the first weakly supervised baseline for DLTA. Despite relying on substantially weaker annotations, DELTA clearly outperforms the only prior weakly supervised method and narrows the gap to fully supervised methods, reaching comparable accuracy on Breakfast. Our analysis further shows that transcript-level supervision statistics reduce frequency bias and, combined with training-time video context, improve the anticipation of rare actions.

---


### 172. [Forget the Flames: Machine Unlearning for Fire Detection](https://arxiv.org/abs/2612.26524)

**<font color=#1a73e8>作者：</font>** Diana Magalhães, Eva Maia, João Vitorino 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> The use of Artificial Intelligence (AI) in aerial fire detection systems has become increasingly important for early warning against wildfires. However, the datasets used to train these systems may contain outdated or low-quality samples that degrade model performance over time. Removing the influence of such data typically requires retraining the entire model, which can be computationally expensive. To address this problem, Machine Unlearning (MU) has emerged as an alternative, allowing models to forget specific training data while maintaining good performance. This work explores the application of Projected-Gradient Unlearning (PGU) to sample and class unlearning scenarios for fire detection, using the FLAME2 dataset and comparing with a CIFAR-10 baseline. Results show that after unlearning, PGU achieves promising results on the FLAME2 dataset across model utility, unlearning efficiency, and forgetting quality metrics. This demonstrates the potential of unlearning approaches applied to fire detection systems.

---


### 173. [A Controlled Dialect-Aware Benchmark for Sri Lankan Tamil Low-Resource ASR](https://arxiv.org/abs/2612.26525)

**<font color=#1a73e8>作者：</font>** Bhaveenthan Kajanikanth, Uthayasanker Thayasivam  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> This paper presents a controlled dialect-aware wordlevel benchmark for evaluating automatic speech recognition (ASR) systems on Sri Lankan Tamil speech. The benchmark comprises 2,800 isolated-word recordings from 140 native speakers representing four target dialect groups: Colombo, Jaffna, Upcountry, and Muslim Tamil. Each speaker recorded 20 words selected from a linguistically informed vocabulary covering diverse lexical and phonological patterns. Five multilingual ASR models, including Whisper, XLSR-53, and MMS-based systems, were fully fine-tuned and evaluated using Character Error Rate (CER). Under the controlled fine-tuning protocol, Whisper- Medium achieved the lowest overall CER, while dialect-wise evaluation showed larger descriptive variation than gender-wise evaluation. Although modest in scale and limited to isolated-word speech, the resource is intended as a controlled pronunciation-sensitive benchmark rather than a substitute for sentence-level or conversational ASR corpora. It provides an initial resource for studying dialect-sensitive multilingual ASR behaviour in Sri Lankan Tamil.

---


### 174. [Long-Horizon Security, Short-Horizon Benchmarks: A Critical Review of AI Agent Guardrail Evaluation](https://arxiv.org/abs/2612.26529)

**<font color=#1a73e8>作者：</font>** Vadim Liventsev, Arseny Kravchenko, Joey Orlando 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Well over a hundred benchmarks now claim to evaluate safety, security, or guardrails for AI agents, yet system rankings across them show essentially no agreement (Kendall's $W=0.10$, $p=0.94$) and nearly every new defense paper still invents its own suite. We argue that these symptoms share a single structural root: agentic security is fundamentally contextual and long-horizon, whereas the evaluation ecosystem inherited a short-horizon, decontextualized snapshot paradigm from stateless NLP moderation. An agent's safety cannot be judged from an isolated tool call, surface trace, or brief interaction; it depends jointly on organizational context (authority, explicit policy, provenance, and tool semantics) and trajectory horizon (prior reads, committed prerequisites, post-intervention recovery, and cumulative human cost). Cataloguing 150 benchmarks across ten families and eight operational axes, we find that 0/150 occupy the deployment-evidence corner. We trace recurring evaluation failures to context blindness, horizon compression, and measurement confounding, explaining why guardrail developers build bespoke suites (41/150), and outline how to use existing suites today, a four-part reporting floor, and decoupled shared environments for deployment evidence.

---


### 175. [EgoReal: Scaling Egocentric 3D Human Pose Estimation in the Wild](https://arxiv.org/abs/2612.26540)

**<font color=#1a73e8>作者：</font>** Hairong Qu, Hongyu Ma, Shiqi Zhao 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recovering the wearer's 3D body from everyday egocentric video requires supervision that is difficult to acquire outside capture studios. Short stereo baselines and severe occlusion make 2D observations incomplete and unstable. We present EgoReal, combining a supervision pipeline, a dataset and a model for 3D human pose recovery from one fisheye stereo pair. The pipeline starts with approximately 30k manually annotated images to initialise a 2D extractor. Joint multiview SMPL fitting and human review of continuous clips produce accepted coordinates and 3D pseudo-labels, which iteratively improve the extractor and expand the labelled pool. The resulting corpus contains 2.0 million synchronised samples from 127 subjects and 18 activities, with four fisheye images per sample. EgoRealMesh uses this supervision to recover the body from one stereo pair. It combines shared 2D observations without calibration input with calibrated rays in joint tokens, explicitly accounting for each camera setup during 3D lifting. On the UnrealegoRW benchmark, using target calibration but no benchmark images or pose labels for training, the pipeline trained with optical motion capture (MoCap) data and EgoReal achieves 121.3 mm hip-relative MPJPE, compared with 144.3 mm for training on MoCap alone. MoCap validation accuracy remains comparable, supporting transfer across capture setups. Data, labels and code are planned for release.

---


### 176. [ProSeek-Bench: Do Mobile Agents Know What to Seek and When to Proact?](https://arxiv.org/abs/2612.26541)

**<font color=#1a73e8>作者：</font>** Jie Yin, Mu Qiao, Sitong Gong 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> We propose ProSeek-Bench, a benchmark for online need commitment that jointly evaluates implicit-need recognition, evidence acquisition, and intervention timing in proactive mobile assistance. To examine whether plausible need predictions translate into timely, evidence-supported assistance, we construct 373 replayable episodes across GUI-Only, Active, and Long-Term settings, pairing GUI streams with evolving, queryable user-specific phone worlds. This design distinguishes available facts from evidence the agent actually acquires. Without explicit requests, agents Search through read-only queries, Wait, or Commit proposals. Human-adjudicated references support nested Need-Time-Evidence scoring that checks whether proposals match a need, fall within option-specific intervention windows, and resolve decisive requirements with factual premises supported by evidence acquired before commitment. Across 13 multimodal models under a shared harness, the strongest achieves 61.0 Need F1 but only 42.6 Evidence F1, revealing failures beyond need recognition. Ablations show that Search particularly benefits Active episodes, while removing persistent state reduces Long-Term Evidence F1 by 63.9-78.2% across four models. Models nevertheless continue to miss warranted opportunities and make unnecessary commitments. By connecting each proposal to its timing and acquired evidence, ProSeek-Bench provides a diagnostic testbed for developing reliable proactive mobile agents.

---


### 177. [Conditioning Placement and Inter-Agent Propagation in Joint Diffusion Models](https://arxiv.org/abs/2612.26556)

**<font color=#1a73e8>作者：</font>** Annajoyce Mariani, Kira Maag, Hanno Gottschalk  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In a generative model for multi-agent behavior, conditioning one agent can affect the behavior of other generated agents. In iterative generators such as diffusion models, the extent of this propagation may depend on where the condition is introduced, and subsequent denoising steps can provide an indirect propagation path even when the input is introduced after all inter-agent attention operations in the current step. We investigate this effect in a transformer-based diffusion model for multi-agent trajectory generation, injecting the condition at different points relative to inter-agent attention. Using matched-noise intervention pairs, we quantify the magnitude and selectivity of intervention-induced changes across agents and track their evolution throughout denoising. We show that conditioning after all inter-agent attention operations produces no detectable changes in other agents' trajectories in early denoising steps, but its influence grows in later iterations. The sharpest difference in propagation strength occurs across the inter-agent-attention boundary, indicating that access to within-step inter-agent communication is a key determinant of intervention propagation.

---


### 178. [Spot, Spell, Score: Rule-Aligned Fine-Grained Figure Skating Assessment](https://arxiv.org/abs/2612.26562)

**<font color=#1a73e8>作者：</font>** Han Hu, Dongheng Lin, Jianbo Jiao  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Automatic figure skating assessment is dominated by end-to-end regression, where a model watches an entire program and predicts its final score in a single step. Official judging works differently: the technical element score (TES) is assembled element by element, the exact identity of each element determines a base value fixed by the rulebook, and only execution quality is left to judgment. Direct regression therefore entangles a value that should be looked up with a quality that should be assessed. We present a rule-aligned framework that restores this structure: it spots each element, spells its exact name among 205 rule-defined categories, retrieves the corresponding base value from the official table rather than predicting it, and scores execution separately. Naming each element exactly poses two challenges, one temporal and one structural: the decisive evidence, such as a single rotation, can be briefer than the temporal resolution of program-level features, and the 205 names form a long-tailed vocabulary whose members share components and ordinal relations. We address them with Temporal Foveation, which re-examines localised jumps and spins at sub-second density, and the Atom Patch, which injects compositional and ordinal structure into name prototypes. A separate audio-visual branch with an explicit rhythm representation predicts the program component score (PCS). On the figure skating benchmark FineFS, our method achieves state-of-the-art performance on all TES metrics and most PCS metrics, and produces an auditable score sheet of segments, exact names, base values, and execution grades. The project page is at: this https URL.

---


### 179. [MoEP+: Enhancing Modular Expert Paths for Data-Efficient Language Modeling](https://arxiv.org/abs/2612.26566)

**<font color=#1a73e8>作者：</font>** Noor E. Mustafa, Valdemar Melkersson, Pierre Nugues  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> We present MoEP+, an enhanced version of the Modular Expert Paths (MoEP) decoder. MoEP+ retains MoEP's top-$k$ routing over parallel expert paths, simplifies its dimensional mapping layers, and modernizes the backbone with RoPE, RMS normalization, and SwiGLU. It also introduces a projection-specialized routing scheme in which different experts apply nonlinear residual transformations to distinct attention projections. We evaluate MoEP+ on the BabyLM 2026 strict-small track, which is limited to 10 million words, and present it as a combined architectural recipe rather than attributing the observed gains to any single component.
Under a matched training budget, MoEP+ outperforms the unmodified MoEP baseline on all eight zero-shot benchmarks. On five of these benchmarks, the advantage persists even when the baseline is trained for five times as many epochs. Most notably, MoEP+ is substantially more data-efficient: after only two epochs, it surpasses the unmodified MoEP's ten-epoch BLiMP score. Despite its smaller size, it also remains competitive with the official BabyLM 2026 baselines, with its advantages concentrated in the reading-based measures.

---


### 180. [Cameras Inside My Heads: In-Head Ray Encoding for Video Diffusion Transformers](https://arxiv.org/abs/2612.26568)

**<font color=#1a73e8>作者：</font>** Samuel Rota Bulò, Lorenzo Bertoni, Denis Rozumny 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Camera control is commonly added to a pretrained video diffusion transformer by fine-tuning it to follow a prescribed camera trajectory. Existing fine-tuning methods add relative camera encodings through a separate attention branch, which must learn its own attention from scratch, or absolute rays to the pretrained queries and keys, which ties attention to an arbitrary world frame. Pretrained heads, however, already attend along cross-frame correspondences, so we let them carry the camera. InHeRE (In-Head Ray Encoding) gives a few of these heads extra value channels expressed in per-token ray cameras, so that their attention delivers the relative camera transform of every match. The camera never enters the attention logits, the model is unchanged at initialization, and its output is invariant to the world frame. Across experiments on text-to-video, image-to-video and multi-image-to-video generation with three video backbones, InHeRE consistently follows the requested camera trajectories more closely than state-of-the-art camera encodings and adapts faster, without degrading video quality.

---


### 181. [An Absorbing Problem: Second-Order Key Recovery from the Masked Keccak Absorption of a Unified ML-KEM/ML-DSA FPGA Implementation](https://arxiv.org/abs/2612.26575)

**<font color=#1a73e8>作者：</font>** Peio Urrutibeaskoa, Diego Munuera, Patrik Dobias 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> The transition to post-quantum cryptography has moved from standardization to deployment, and hardware accelerators for the NIST standards FIPS 203 (ML-KEM) and FIPS 204 (ML-DSA) are now becoming available. To resist side-channel analysis, these designs usually adopt the masking countermeasure, which splits every sensitive value into shares so that no single share depends on the secret. In hardware, however, a first-order masked implementation may update both shares of a value in the same clock cycle. When it does, a second-order dependency can collapse into a single univariate sample, so a design that is secure at first order may still admit a far cheaper attack than its masking order suggests. We study this effect on a recently proposed unified first-order masked ML-DSA/ML-KEM FPGA architecture. We find no exploitable first-order leakage, but identify a second-order leakage in the masked Keccak absorption during the Fujisaki-Okamoto re-encryption of ML-KEM decapsulation, where this same-cycle share update exposes the Hamming weight of the unmasked message in the variance of the leakage. Using chosen ciphertexts that reduce each message bit to a single secret coefficient, a univariate second-order CPA recovers the full ML-KEM-768 secret key from 9M traces and key enumeration. We further propose a low-cost countermeasure that randomises the pre-absorption state without modifying the masking scheme and we validate it experimentally and observe no exploitable second-order leakage. Our findings indicate that, for masked post-quantum hardware, first-order masking is necessary but not sufficient, and motivate second-order evaluation in order to know the actual security level of an implementation.

---


### 182. [Spectral Distributional Reinforcement Learning: A Statistical Analysis](https://arxiv.org/abs/2612.26577)

**<font color=#1a73e8>作者：</font>** Zhongze Cai, Ziyi Wei, Huaiyang Zhong  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Spectral distributional reinforcement learning represents the distribution of discounted cumulative rewards (i.e., returns) at each state through its characteristic function. This representation simplifies the distributional Bellman equation. Despite its advantages, the statistical properties of spectral distributional reinforcement learning remain largely unexplored. This paper provides one of the first comprehensive statistical analyses of spectral distributional reinforcement learning. We establish the contraction properties of the Bellman operator under a class of weighted distances between characteristic functions. By representing return distributions as finite mixtures of reference distributions, we study how the choice of mixture components affects the approximation accuracy. For offline estimation, we derive finite-sample bounds that account for the errors due to distribution approximation, estimation of the underlying Markov decision process, and the use of a finite set of frequencies in place of integration over the entire frequency domain. For online estimation, we analyze spectral temporal-difference learning and show that the stochastic error decreases at a rate of $O(T^{-1/2})$ under both independent and trajectory sampling. Numerical experiments illustrate our theoretical findings and demonstrate the benefits of learning return distributions in the spectral domain.

---


### 183. [Generalised Deep Null Space Networks with Variational Selection Operators](https://arxiv.org/abs/2612.26611)

**<font color=#1a73e8>作者：</font>** Zihan Lin, Serban Cristian Tudosie, Simon Arridge 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Deep null space networks enforce exact data consistency in linear inverse problems by combining a baseline reconstruction with a learned null-space correction. Classical formulations rely on the linear Moore-Penrose pseudoinverse, whose minimum-norm baseline induces strong operator-dependent artefacts for piecewise-smooth images, such as incoherent speckle in compressed single-pixel imaging and aliasing streaks in undersampled MRI, degrading performance under heavy compression and operator shifts. We generalise deep null space networks to a Banach space setting using set-valued, non-linear variational selection operators, including total variation and learned convex ridge regularisers. The resulting estimator guarantees unconditional data consistency for noise-free measurements and supports offline residual training without differentiating through an iterative solver. On 90% compressed single-pixel imaging and 4x accelerated MRI, variational selection operators outperform Moore-Penrose baselines both in-distribution and under zero-shot forward operator shifts while confining learned updates to the null space.

---


### 184. [NeuroMDD: Frontal EEG Biomarker Discovery and Cross-Dataset Replication for Major Depressive Disorder](https://arxiv.org/abs/2612.26612)

**<font color=#1a73e8>作者：</font>** Rashmi Thimmaraju, Abla Bedoui  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Major depressive disorder (MDD) is a prevalent psychiatric condition for which reliable and reproducible neurophysiological biomarkers remain difficult to establish. Electroencephalography (EEG) provides a noninvasive approach to investigating depression-related neural activity, yet variability across datasets, recording protocols, and analytical methods complicates biomarker identification and clinical translation. We present NeuroMDD, a frontal EEG biomarker discovery and cross-dataset replication study that integrates statistical association testing, temporal stability assessment, independent external replication, and permutation-validated machine learning. To assess cross-dataset reproducibility, we examine an independent NEMAR cohort of 56 participants (29 with MDD and 27 healthy controls), where frontal beta-power associations at Fp1 and Fp2 replicate in direction and remain significant after multiple-comparison correction. We further evaluate individual-level predictive performance using logistic regression with all 58 EEG features under repeated nested cross-validation and 1,000 participant-label permutations. The classifier achieves a mean balanced accuracy of 58.2\% ($p=0.0949$), which does not reach statistical significance, while the secondary mean ROC AUC reaches 0.6272 ($p=0.0490$). These findings demonstrate that reproducible frontal EEG associations can be identified across independent depression cohorts, while highlighting the distinction between statistically replicated biomarkers and reliable individual-level diagnostic prediction. NeuroMDD provides an evidence-driven framework for evaluating EEG biomarkers through independent replication and rigorous statistical validation

---


### 185. [Federated Learning Beyond Training: From Keeping Data Local to Keeping Decisions Private](https://arxiv.org/abs/2612.26614)

**<font color=#1a73e8>作者：</font>** Yan Sun, Dacheng Tao  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Federated learning began with a practical question. How much can participants learn together when they cannot pool their examples? We review how this constraint shaped optimization, communication, generalization, and privacy in federated training. Foundation models bring two further questions into focus. When data owners and compute providers differ, a scheduler can change which sources contribute to training. When a deployed model serves a user, its responses can elicit private information even if its parameters remain frozen. We argue that federated systems should specify whose data contribute to training and who can observe the final decision at inference. For training, we formulate a time-to-quality objective subject to data placement and source coverage constraints. For inference, we distinguish the information revealed by the decision from the additional information revealed by the interaction. In a binary selection task, a provider that observes an accurate decision must learn something about the private choice. Returning both alternatives allows exact local selection without this disclosure under explicit conditions. A separate random-access example shows how the cost of a common response can grow with the number of independent alternatives.

---


### 186. [BlueprintAgent v2: Relation-Level Agent Control for Constructing Structural Digital Assets from Technical Drawings](https://arxiv.org/abs/2612.26617)

**<font color=#1a73e8>作者：</font>** Zhouyuan Xu, Chen Yang, Haoyang Zhao 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Computable structural digital assets of existing buildings provide a physical substrate for embodied-agent environments, physics-grounded world modeling, and lifecycle digital twins. Constructing these assets from scanned drawings remains largely manual because structural relations are distributed across high-resolution, information-dense sheets and jointly encoded by graphics, text, tables, and cross-view conventions. Whole-sheet downsampling obscures fine-grained structural cues, while exhaustive high-detail reading exceeds finite visual-context and reasoning budgets and fragments cross-sheet interpretation. We introduce BlueprintAgent v2, which combines tool-augmented local reading with heterogeneous drawing interpretation to construct a project-level 3D asset with explicit topology and physical properties. It compiles an asset specification into relation requirements whose stable identities direct selective inspection, delimit authorized revisions, and trigger revalidation of affected relations, closing the loop from drawing perception to verifiable asset completion. Across 50 civil-engineering projects under matched conditions, BlueprintAgent v2 achieves 0.926 project-level relation F1, an absolute improvement of 0.165 over a v1-style reactive agent. The resulting structural digital assets retain traceable source links and compile deterministically into OpenSees models.

---


### 187. [Fundamentals of Topological Deep Learning: Domains, Operators, and Architectures](https://arxiv.org/abs/2612.26624)

**<font color=#1a73e8>作者：</font>** Mustafa Hajij, Vincent P. Grande, Theodore Papamarkou 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Topological deep learning (TDL) is the mathematical and computational framework that studies representation learning on domains equipped with higher-order relational and topological structure. In this book, we establish its foundations as a learning model specified by three coupled mathematical components: the computational domain that encodes the entities and their multi-level relations, the signals (or cochains) defined as functions on the cells of that domain, and the operators or computation that transform and propagate those signals along the domain's structural incidences.

---


### 188. [Severe Sepsis Mortality Prediction with Relevance Vector Machines](https://arxiv.org/abs/2612.26640)

**<font color=#1a73e8>作者：</font>** Vicent J. Ribas, Juan Carlos Ruiz-Rodríguez, Anna Wojdel 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Sepsis is a transversal pathology and one of the main causes of death at the Intensive Care Unit (ICU). It has in fact become the tenth most common cause of death in western societies. Its mortality rates can reach up to 45.7\% for septic shock, its most acute manifestation. For these reasons, the prediction of the mortality caused by sepsis is an open and relevant medical research challenge. This problem requires prediction methods that are robust and accurate, but also readily interpretable. This is paramount if they are to be used in the demanding context of real-time decision making at the ICU. In this brief paper, such a method is presented. It is based on a variant of the well-known support vector machine (SVM) model and provides an automated ranking of relevance of the mortality predictors. The reported results show that it outperforms in terms of accuracy alternative techniques currently in use, while simultaneously assessing the relative impact of individual pathology indicators.

---


### 189. [Time Is a Rotation: JEPA with Unitary Spectral Dynamics for Multivariate Time Series](https://arxiv.org/abs/2612.26644)

**<font color=#1a73e8>作者：</font>** Gary Simethy, Daniel Ortiz-Arroyo, Petar Durdevic  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Joint-embedding predictive architectures (JEPAs) learn representations by predicting one latent view from another, but existing time-series JEPAs use black-box predictors that cannot compose across horizons, are undefined between samples, and fail opaquely on stochastic data. We propose PhaseJEPA, a spectral JEPA that replaces the learned predictor with a closed-form unitary phase rotation $z \mapsto e^{i\omega\tau} z$ (optionally damped) on complex, frequency-indexed latents. Staying on the unit circle drives extrapolation: at 5x the training range, PhaseJEPA beats a matched damped diagonal state-space control by 2.6x and a dense linear generator by 6.1x. PhaseJEPA predicts at any continuous horizon, supports irregular sampling through a nonuniform discrete Fourier transform (NUDFT) set encoder, and recovers frequencies and lead-lag delays with no model order supplied. In the noiseless realizable setting, per-mode phase codes minimize prediction loss, and we observe an empirical rank law: effective rank (active latent dimensions) tracks the predictable components a window can resolve. Across nine training recipes on stochastic real data, regularizers shift effective rank ninetyfold without turning higher rank into downstream gains, graded against a randomly initialized encoder. Across 18 real and simulated systems, effective rank also serves as a method-specific diagnostic against linear baselines ($r = -0.68$): ambient data yield low-rank representations where linear baselines win, whereas on high-rank deterministic dynamics (Lorenz-96) PhaseJEPA achieves 2x lower error.

---


### 190. [Reassessing the value of explainable AI (XAI) in medicine: Current and future perspective](https://arxiv.org/abs/2612.26658)

**<font color=#1a73e8>作者：</font>** Hugues Turbé, Mina Bjelogrlic, Peter L. Elkin 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> The rapid integration of artificial intelligence (AI) into healthcare has intensified debate over the role of explainable AI (XAI). In this Perspective, we connect the technical capabilities and validation requirements of XAI methods with the clinical and socio-technical contexts in which explanations are interpreted and used. This integrative view frames XAI utility as inherently context-dependent and examines how XAI may contribute to clinical safety, human-centered and calibrated AI adoption, and scientific understanding in medicine.

---


### 191. [How Much Do Human Body Priors Inform 3D Gaze?](https://arxiv.org/abs/2612.26668)

**<font color=#1a73e8>作者：</font>** Chuhan Jiao, Xiaofu Jin, Yao Wang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reconstructing both how a person moves and where they look from everyday monocular video is essential for virtual reality, character animation, and embodied robotics. While 3D human mesh recovery (HMR) models now predict accurate 3D pose and shape from a single image, 3D gaze estimation still relies on visible frontal faces, large-scale head-crop weak supervision, or complex multi-modal pipelines. We revisit 3D gaze estimation from a body-centric perspective: can a pretrained 3D HMR model also serve as a foundation for gaze estimation? Our key insight is that its reconstructed body geometry provides a structural prior for gaze even when facial cues are unavailable, while its visual features supply complementary appearance cues, especially when the face is visible. We introduce 3D Body Gaze (3BG), a lightweight, backbone-agnostic dual-stream gaze decoder that extends frozen HMR models to jointly recover 3D body meshes and gaze from a single person crop in one forward pass. In the backbone's native 3D head frame, 3BG pairs a pixel-free 3D skeleton stream with a visual stream, supervises each solely with a von Mises-Fisher (vMF) negative log-likelihood, and combines their estimates via closed-form concentration-weighted spherical fusion. Using only standard single-dataset supervision, 3BG with SAM 3D Body achieves errors of 11.4, 16.6, and 18.5 degrees on GFIE, zero-shot CAD-120, and GAFA, outperforming every compared baseline, including multi-modal pipelines and head-crop models pre-trained on millions of pseudo-labelled web heads; with CameraHMR, it achieves 12.2, 15.5, and 19.3 degrees. By accurately recovering 3D gaze across frontal, occluded, and back-facing views while leaving the 3D body mesh untouched, 3BG provides a plug-and-play interface for digital human capture and for learning from third-person human videos in robotics.

---


### 192. [Context as Action: Composable Language Interventions for Time-Series World Models](https://arxiv.org/abs/2612.26681)

**<font color=#1a73e8>作者：</font>** Gary Simethy, Daniel Ortiz-Arroyo, Petar Durdevic  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Multimodal time-series forecasters typically fuse text context into a series representation as an input feature. When text describes an intervention (such as a scheduled outage, price cap, or policy shock), we argue it should instead act on a latent world model, just as actions do in model-based control. We build a two-stage JEPA world model whose predictor receives text events with externally provided onset timestamps on a causal timeline, affecting predictions only from each event's onset onward. At matched parameters, data, and training budget, we compare this actuation interface against one-shot cross-attention and concatenation fusion on our synthetic causal benchmark (SynthCW) and RealCW, a new semi-synthetic benchmark injecting language interventions with exact ground-truth effects into real series. Our main finding is a composition law: the advantage is small for a single event, but grows with the number of composed interventions $K$. Theory and a timing knockout (closing 36-42% of the gap) trace this to onset timing: onset-blind summaries incur error growing linearly in $K$. Adding numeric onsets to one-shot fusion suffices for ranking additive effects on RealCW, whereas our causal interface retains the lead on dynamical effects (SynthCW) and timed ranking. Across a 4x capacity increase, tested fusion controls gain no average CRPS from text while actuation preserves its gain, and supports goal-conditioned intervention selection over discrete schedules as well as energy demand-response ranking.

---


### 193. [Vibe-Anime: Making 2D Performances Programmable through a Unified Object Model and Synchronized Spatial Computation](https://arxiv.org/abs/2612.26712)

**<font color=#1a73e8>作者：</font>** Qin Sun  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Vibe-Anime Engine organizes characters, parts, actions, and constraints as performance objects that can be saved and revised. Authors first stage whole-body motion, then specify local control for a part during a named phase of the action. Synchronized spatial computation means that rendering and spatial queries read one evaluated snapshot of pose, contact, support, ownership, and draw order: a question about who holds a cup and a question about how much of it is visible refer to the state that produced the image. We replay individual controls and remove foreground layers to distinguish ineffective edits from motion hidden in the composite. Four rounds of agent-driven motion-comic production yielded 11 retained shorts totaling 484 seconds. An index-finger press followed the second step of all five character models. In a separate canvas test, all 224 frames outside that step matched their baselines pixel for pixel. Of 272 control and view combinations, 26 hid the target by design. The other 246 changed the isolated part. Of these, 232 changed the composite and 14 became visible only after foreground removal. The representation also covers a non-humanoid assembly and fixed-position handoffs between independently controlled instances. After recasting, adjusting an action, or reframing a shot, the performance can be reused, with its control targets and results still traceable.

---


### 194. [Hierarchical Cross-Modal Distillation for Cancer Survival Prediction from Whole Slide Images](https://arxiv.org/abs/2612.26724)

**<font color=#1a73e8>作者：</font>** Kaiwen Sun, Qing Xia, Hui Sun 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Integrating whole slide images (WSIs) with genomic profiles improves cancer survival prediction, yet the high cost and limited availability of genomic sequencing hinder multimodal clinical deployment. Existing approaches for missing genomics either rely on memory-bank retrieval and generative completion, or confine training-time transfer to genomics reconstruction and aggregated representations, leaving fine-grained, position-matched patch supervision underexplored. To address this limitation, we propose Hierarchical Cross-modal Distillation (HCD), a teacher-student framework leveraging paired pathology-genomics data to transfer multimodal prognostic knowledge from a frozen teacher to a pathology-only student at complementary slide and patch levels. Specifically, Slide Prognostic Distillation (SPD) aligns global representations via centered, temperature-scaled distribution matching to transfer holistic prognostic cues. Meanwhile, Masked Patch Representation Distillation (MPRD) masks a random subset of patches and reconstructs the corresponding genomics-informed teacher representations from visible tissue context to capture fine-grained morphology-molecular interactions. After joint optimization with survival supervision, the teacher and auxiliary distillation modules are discarded, leaving a lightweight WSI-only model free of external memory banks or genomics reconstruction at inference. Across five TCGA datasets, HCD achieves the highest overall C-index (0.6781) among WSI-only inference methods, surpassing the undistilled TransMIL baseline (0.6573) and ablation variants using SPD or MPRD alone on every dataset. Kaplan-Meier and attention analyses further confirm clearer risk stratification and sharper focus on discriminative cellular and architectural patterns.

---


### 195. [Compress the Observation, Not the Representation: Context-Level Information Bottleneck for JEPA](https://arxiv.org/abs/2612.26729)

**<font color=#1a73e8>作者：</font>** S. Kawa Atapour, Maryam Hosseini, Arash Mohammadi  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Joint-Embedding Predictive Architectures (JEPAs) learn representations by predicting one view from another in representation space, without reconstructing the input. Although their predictive objectives encourage representations to preserve information shared across views, they fail to explicitly suppress view-specific information, allowing nuisance factors to remain encoded in the learned embeddings. Applying the Information Bottleneck (IB) principle directly to the context representation is an intuitively appealing approach. However, its direct application can weaken the predictive signal by indirectly affecting the target representation through the exponential moving average (EMA) update. To address this limitation, we propose Context-IB JEPA (CIB-JEPA), a framework that applies the bottleneck to the context observation prior to the representation learning stage. We formulate a context-level IB objective and provide an information-theoretic interpretation of how context compression, combined with cross-view prediction, can encourage preservation of shared predictive information while suppressing view-specific information. Experimental results on STL-10 and Tiny-ImageNet demonstrate that CIB-JEPA improves representation quality, retains its accuracy advantage under view-specific perturbations, and learns sparse, predictive context observations.

---


### 196. [One Rule for Every Scale: Recovering Fine Detail with Self-Similarity](https://arxiv.org/abs/2612.26730)

**<font color=#1a73e8>作者：</font>** Miguel Liu-Schiaffini, Nikola Kovachki, Stefano Ermon  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Neural networks used for modeling natural signals often correctly learn coarse spatial scales but struggle to resolve fine scales, leading to blur, missing detail, or rollout drift. This attenuation of fine detail has been observed independently across many domains, from image reconstruction to neural PDE solvers. We observe that many of these natural signals exhibit approximate self-similarity, meaning that their fine scales are largely predictable from their coarse scales. In this work, we propose to embed self-similarity as an architectural inductive bias to better resolve fine scales. We formalize this inductive bias as a recurrence with a shared operator across scales and prove when this operator can be parameterized efficiently with parameter count independent of the number of fine scales predicted, allowing it to be appended to existing models as a small module. Using this result, we introduce self-similar cascade decoders, a family of such modules that admit domain-specific realizations. Our Fourier basis instantiation, called the self-similar spectral cascade (S3C), improves performance on turbulent Navier-Stokes forecasting by up to 54% across backbones, resolutions, and time horizons-while contributing 0.1% of total parameters. Our wavelet instantiation, S2WC, achieves competitive performance against strong baselines for image super-resolution.

---


### 197. [Learning to forecast time series independently of the observer](https://arxiv.org/abs/2612.26736)

**<font color=#1a73e8>作者：</font>** Divyansh Gupta, Robert L. Peach, Adam Gosztolai  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Complex spatiotemporal patterns in nature often settle onto attractors, leaving an imprint on many system variables. To forecast unseen patterns, current dynamical systems and machine learning models are trained on large, diverse datasets, fine-tuned or given large contexts during inference. Here we introduce observation equivariance, a novel generalisation principle for forecasting models. Observation-equivariant models are symmetric with respect to changes to the observed variables of an underlying attractor and whose predictions, in turn, transform consistently under changes to unseen variables. We implement this principle in DMDFormer, a transformer architecture that generalises dynamical mode decomposition through learning coordinate-free parameters from a single time-series observable and using a short context during inference to adapt to other nonlinearly related observables. Through extensive experiments across broad classes of synthetic and real-world systems with fixed points, limit cycles and chaotic dynamics, DMDFormer accurately forecasts zero-shot unseen system variables, measurement modalities and entirely different system instances with the same underlying dynamics. On neural recordings, it forecasts activity in unseen neurons and animals performing the same task, and a second model trained on a physiological marker or arousal state in mice forecasts widefield brain activity and brain blood oxygenation in other animals, all without retraining. These results establish attractor dynamics as a basis for training forecasting models, and observation equivariance as a principle for generalising them across observables and systems.

---


### 198. [ANuC: An Annotated Dataset of Historical Nuclear Test Imagery for Explosion Cloud Detection and Analysis](https://arxiv.org/abs/2612.26751)

**<font color=#1a73e8>作者：</font>** Darien Booth, Joel Khristy, Abhilasha Saroj 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Film records of nuclear tests can be a useful source of data to inform vision models regarding the existence and analysis of such rare events. Computer vision techniques have the potential to expedite the analysis of those records, yet there is a scarcity of properly annotated imagery sets. This paper presents the Annotated Nuclear Cloud (ANuC) dataset, a collection of 896 nuclear cloud annotated images from 113 films of 40 atmospheric nuclear detonations. The dataset provides labels for key observable features found in the evolution of an above-ground explosion cloud, namely its components (the cap, stem, and pedestal), as well as the overall cloud structure. In addition to serving as a benchmark, the dataset may support the training and fine-tuning of object detectors in a domain where labeled data is scarce. To showcase the practicality of this, we fine-tune several object detectors on the dataset, with RF-DETR-L achieving the highest mAP50:95 score of 0.761. Furthermore, these results indicate that the annotations are suitable for semi-automated pre-annotation of similar cloud imagery to expand the dataset, and for subsequently tuning explosion cloud detection models with significantly less effort.

---


### 199. [DuplexGUI: Benchmarking Full-Duplex Interaction for GUI Agents](https://arxiv.org/abs/2612.26760)

**<font color=#1a73e8>作者：</font>** Haowen Hu, Liuxin Zhang, Hui Li 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Despite advances in visual grounding and multi-step task execution, GUI agents are commonly evaluated under pre-specified task requirements that remain fixed throughout execution. In practice, user intent and interface states continue to evolve during execution, requiring bidirectional interaction in which new user feedback guides subsequent actions and GUI observations inform clarification or intervention. We introduce DuplexGUI, a benchmark for full-duplex GUI interaction, where bidirectional communication proceeds concurrently with task execution. DuplexGUI evaluates responsiveness, proactivity, and task coordination across web, mobile, and desktop environments through five tasks. It comprises 2,831 fixed interaction instances, supplemented by model-specific coordination episodes. The benchmark separates interaction decisions from execution outcomes, assesses the need for intervention in paired contexts, and checks whether agents preserve task requirements and progress when adapting or switching tasks. We evaluate eight systems spanning framework-based, collaborative, and native-duplex configurations. Results reveal a substantial gap between understanding user input and acting on it. Among updates correctly understood by collaborative frontends, only 18.18-34.48% are successfully executed. Paired evaluations expose both missed interventions and redundant questions, while coordination episodes reveal failures to follow priorities and complete resumed work. These findings highlight the need to evaluate how communication shapes ongoing execution and identify state-grounded intervention, effective task redirection, and context retention as key challenges for full-duplex GUI agents.

---


### 200. [HSFL: Efficient and Privacy-Preserving Offloading for Split and Federated Learning in IoT Services](https://arxiv.org/abs/2612.26761)

**<font color=#1a73e8>作者：</font>** Ruijun Deng, Xin Du, Zhihui Lu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Distributed machine learning methods like Federated Learning (FL) and Split Learning (SL) meet the growing demands of processing large-scale datasets under privacy restrictions. Recently, FL and SL are combined in hybrid SL-FL (SFL) frameworks to exploit both methods' advantages to facilitate ubiquitous intelligence in the Internet of Things (IoT), for example, smart finance. Despite its significant impact on the performance and costs of SFL, model decomposition that splits an ML model into the client-server pair has not been sufficiently studied, especially for SFL in a large-scale dynamic IoT environment. In this paper, we propose a new SFL framework HSFL with lightweight model decomposition method to offload a part of model training to the edge server. Specifically, we develop a method for estimating the training latency of HSFL and design a metric for measuring privacy leakage in HSFL, based on which we formulate model decomposition in HSFL as an optimization problem with privacy protection as a constraint. Then, we transform the formulated problem into a contextual bandit problem and design an efficient algorithm to solve it. We have conducted thorough evaluations of the proposed HSFL framework through extensive experiments on a prototype testbed and a simulation platform. The experimental results validate the superiority of HSFL over the state-of-the-art benchmarks in terms of training latency, efficiency, scalability, and privacy protection.

---


> [!TIP]
> 当前位于：**151-200**（第 4/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | **151-200** | [201-250](./part-05.md) | [251-261](./part-06.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
