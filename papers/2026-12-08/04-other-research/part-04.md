# 📦 其他研究 | 2026年12月08日

> 本类共 **264** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**151-200**（第 4/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | **151-200** | [201-250](./part-05.md) | [251-264](./part-06.md)

---

### 151. [The Robustness of Persistent Homology Under Imputation-Induced Perturbations](https://arxiv.org/abs/2612.07257)

**<font color=#1a73e8>作者：</font>** Marcel Nöhre, Tom Hanika  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Topological Data Analysis is regularly applied to real-world data, which is often incomplete and requires missing-data handling, such as imputation. Although topological summaries are theoretically stable under small perturbations, the effects of imputation remain largely unexplored. We evaluate imputation methods across missingness mechanisms and rates, filtrations, distances, and homological dimensions H$_0$-H$_2$ on synthetic manifolds and real-world OpenML datasets, comparing the topological error with reference perturbations of known type and size. On real-world data, we find a stability-sensitivity trade-off. For $k$NN imputation under a MAR mask, the bottleneck and $L^2$ landscape distances in H$_1$ and H$_2$ grow more slowly than the root-mean-square imputation error, consistent with the growth of the largest point displacement. However, the bottleneck distance barely separates good from naive imputation, whereas the Wasserstein distance grows faster and separates them clearly. Feature redundancy correlates with topological preservation, as a controlled synthetic experiment confirms. Moreover, $k$NN imputation alters the topology less than unstructured noise of equal size, and, for the masks studied, the topological error does not track the imputation error across mechanisms. Finally, with smoothing parameters fixed a priori, the topological error grows significantly more slowly under distance-to-a-measure and kernel-distance filtrations than under Vietoris-Rips on real-world data, but not on synthetic manifolds, likely at the cost of reduced sensitivity to imputation quality.

---


### 152. [Confidently Wrong: Auditing Plausibility Bias in GUI Grounding Verifiers](https://arxiv.org/abs/2612.07265)

**<font color=#1a73e8>作者：</font>** Muhammad Rashid, Ilkin Masimov, Bin Kang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> GUI grounding models map instructions to on-screen coordinates, letting agents operate software directly from pixels. Because an incorrect click can be irreversible, a learned verifier that screens a predicted location before the agent acts has become a common safeguard. We audit this safeguard and find it rests on a flawed assumption: existing grounding verifiers judge plausibility, not correctness. On ScreenSpot-Pro an off-the-shelf verifier accepts 64.7% of plausible-but-incorrect predictions, and for four of five grounders it rejects fewer than half of all wrong clicks. A probe that holds correctness fixed while varying visual plausibility localizes the failure: the verifier separates a correct target from the grounder's own second choice by 15.2 points on text elements but by only 0.9 points on icons. The safeguard fails wherever the right and wrong elements look alike, which is the defining condition of professional software. The defect is installed by supervision, and we remove it: training the same 2B model against plausible-yet-wrong negatives raises held-out AUROC from 0.770 to 0.801 on GUI-AIMA and from 0.870 to 0.904 pooled over five grounders under a leakage-free protocol, recovers the confident errors self-referential signals miss (0.765 against 0.567), and yields +1.83 points through a correctness-gated correction layer. We release code, per-fold splits, and probing protocols at this https URL.

---


### 153. [When Does Cascade Forgery Work? Exploitability Conditions for Engagement-Injection Attacks on Propagation-Based Misinformation Detectors](https://arxiv.org/abs/2612.07266)

**<font color=#1a73e8>作者：</font>** Abdulhady Abas Abdulla, Hussein Mohammed Ali, Fatemeh Daneshfar 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Propagation-based misinformation detectors use cascade structure, although engagement is easier to manufacture than persuasive text. We formalize cascade forgery, a budgeted, insertion-only attack that adds accounts and engagements to a false claim's cascade without changing its text. Success requires relevance (the victim depends on an attacker-controllable channel) and reachability (the perturbation crosses its decision boundary). We operationalize these as clean-data C1 and reference-suite C2; the five-point C1 cutoff is an empirical screen, while strict necessity applies only to relevance as $\delta \to 0$. Mean readout bounds pooled displacement via $(B+q)/(1+B)$, unlike max readout, motivating a defender-side audit. Structure-only attacks achieve at most 1% success against Bi-GCN on Twitter15/16 and 0.6-2.8% against the signature detector on UPFD/GossipCop, where tested budgets do not cross its decision boundary. With benchmark account pools, cross-architecture feature-aware transfer achieves 76.3% success against UPFD-SAGE at $B=0.1$, often inducing confident errors that bypass review; evasion of independent bot detectors remains unestablished. Fitted on two corpora, relevance predicts held-out attack success better than budget (area under the receiver operating characteristic curve, 0.74 versus 0.45). Directional reachability adds no reliable attack-independent gain: its PolitiFact advantage disappears under leave-one-attack-out. Bounded readouts resist on PolitiFact by ignoring the user channel, but help only partly on GossipCop.

---


### 154. [Compatible Constraint Pools Direct Unseen Capability Formation](https://arxiv.org/abs/2612.07274)

**<font color=#1a73e8>作者：</font>** Mian Wang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Training on known targets changes functional readouts on targets absent from the batch. We study when these cross-target responses accumulate into unseen capability. In modular multiplication, two disjoint training pools each leave all 2,304 novel targets at zero accuracy in five seeds. Joint training on the same pools gives 100% novel accuracy in every seed and final signed margins from +7.54 to +12.27. A matched schedule presents exactly the same number of examples and updates from both pools in separate phases. All six sequential runs remain at zero novel accuracy, with final margins from -16.28 to -26.92. One 107,328-parameter Transformer reaches 16/16 direct endpoint accuracy across complete chains of 1, 4, 8, 16, and 32 relations in every seed. Cutting a length-32 chain gives 0/16; changing one middle relation redirects all endpoint predictions. Gradient descent is also unnecessary: a two-layer Transformer trained entirely by scalar-loss population search reaches 16/16 in all three seeds, while cut and incompatible controls remain at 0--1/16 and counterfactual relations redirect every answer. In a Transformer trained on opaque alien words without a dictionary, coherent semantic constraints give 99.73%--99.98% held-out accuracy; blocked constraints give 22.88%--28.05%, and a counterfactual lexicon redirects accuracy to 99.17%--99.93%. These experiments extend finite functional-response dynamics from gradient updates to general training operators. Compatible constraints select a common functional solution, the training operator writes those constraints into a shared state, and the training pool determines whether their responses accumulate together until unseen margins cross the capability boundary.

---


### 155. [Rethinking Drone-View Geo-Localization under Long-Term Temporal Drift](https://arxiv.org/abs/2612.07281)

**<font color=#1a73e8>作者：</font>** Tao Liu, Youwei Pang, Jiaming Zuo 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Existing drone-view localization methods and benchmarks are primarily developed under single-temporal settings, implicitly assuming that each location is represented by a single contemporary satellite observation. In practice, however, satellite imagery may span years or decades, introducing substantial appearance changes that weaken cross-view correspondences. Motivated by this limitation, we rethink drone-view localization from a long-term temporal perspective. To study this problem systematically, we construct a multi-temporal extension of University-1652, termed \textbf{\ourdataset}, by collecting historical satellite imagery from 1995 to 2025, yielding 53,637 images across 1,649 locations. The benchmark preserves the location-level retrieval formulation and split assignments of retained locations, supporting evaluation with both multi-temporal galleries and individual historical references. Based on this benchmark, we propose \textbf{AGKD}, an \textbf{A}symmetric \textbf{G}eometric \textbf{K}nowledge \textbf{D}istillation framework for long-term multi-temporal cross-view localization. AGKD distills geometric correspondence cues obtained offline to guide drone-to-satellite ranking, while employing complementary identity-based supervision to enhance satellite-to-drone retrieval. Without bells and whistles, AGKD substantially outperforms representative baselines on \ourdataset. Moreover, training with multi-temporal imagery consistently enhances cross-domain generalization on real-world evaluation datasets. Our code and dataset will be publicly released at this https URL.

---


### 156. [Sparse-View Localization via Online Neural 3D Regression](https://arxiv.org/abs/2612.07286)

**<font color=#1a73e8>作者：</font>** Ludvig Dillén, Magnus Oskarsson, Viktor Larsson  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We present ON3R, an online-trained neural regressor addressing sparse-view structureless localization, where database images have limited visual overlap and no prebuilt 3D map. Given any sparse matches between a query and a $K$-tuple of posed database views, ON3R predicts 3D coordinates for matched query keypoints, supervised by database reprojection residuals and a monocular depth prior. Afterwards, the absolute pose of the query is estimated via P3P-RANSAC and refined with lightweight bundle adjustment. Across MegaDepth, Cambridge Landmarks, and a sparsified version of Aachen Day-Night, ON3R outperforms existing methods. ON3R is particularly effective when the data is extremely sparse - we focus on $K \leq 10$ database images.

---


### 157. [Reanalysis-trainedpost-processing of AIweatherforecasts for heavy-rainfall warning incentral Viet Nam: validity horizon and hybrid strategies](https://arxiv.org/abs/2612.07289)

**<font color=#1a73e8>作者：</font>** Dat Huu Nguyen, Ngoan Thi Dang, Tuan Anh Bui 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Data-driven weather models provide no calibrated probability of station heavy rainfall, and a newly adopted model has a short forecast archive for training post-processing. In central Viet Nam (10.5-20.4 deg N), where September-December rains on the windward side of the Truong Son range generate floods on short, steep rivers, we evaluated probabilistic post-processing across 44 coastal, lowland, mountain, and island synoptic stations. For daily rainfall above the station 95th percentile, we quantified how long perfect-prognosis post-processing (PP) trained on 21 seasons of ERA5 remains competitive with model output statistics (MOS) trained on N seasons of GraphCast_small forecasts, and compared four ways of combining the two on seven held-out seasons and two further forecast systems (Pangu-Weather and IFS HRES). PP matched or outperformed two-season MOS up to a validity horizon of 5.5 days (90% interval: 4.1-7.2 days), and MOS did not significantly outperform PP at leads 1-5 days even with eight training seasons. Spatially, PP was not outperformed within nine days at ten stations, seven of them on the windward slopes or at the foot of the Truong Son range, whereas MOS overtook PP within 1-2.5 days at several coastal and island stations. Among hybrid strategies, lead-dependent blending of PP and MOS was never significantly worse than either component across all three forecast systems. During the severe October-November 2020 floods, both PP and the lead-dependent blend retained greater warning value than two-season MOS at lead times of 8-9 days.

---


### 158. [FrugalCube: Compute-Efficient Learned Search from the Rubik's Cube to CNOT Synthesis](https://arxiv.org/abs/2612.07292)

**<font color=#1a73e8>作者：</font>** Romain Goldenchtein  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Existing learned solvers for the Rubik's cube often require about ten seconds or more per cube to find optimal solutions for most random scrambles. This work introduces FrugalCube, a compute-efficient deep learning method for solving the Rubik's cube. We demonstrate that a 3.9-million-parameter network trained using self-supervised learning on random scrambles from the goal can guide a wide beam with one network evaluation per expanded state. The beam also stops at an exact table of the states within eight moves of the goal. When tested on the 1000 cubes of the DeepCubeA benchmark, FrugalCube found optimal solutions for 84.1% of the cubes in an average of 0.89 s per cube on one GPU, and for 92.5% in 4.5 s. On 200 of these cubes, FrugalCube found more optimal solutions than the state-of-the-art method CayleyPy, whose released network was run on the same GPU (84.5 against 77.5%), in about one eighteenth of the time. Using the same method, FrugalCube synthesized circuits with fewer CNOT gates than IBM's reinforcement-learning models and AlphaCNOT at comparable runtimes, starting at about one third of a second per circuit on a single CPU core. Furthermore, we analyze performance by exact distance to the goal, which suggests why increasing beam width helps more than increasing model size or training time.

---


### 159. [EventGate: Event-Triggered Refresh Scheduling for Live Counter-Strike Round-Win Probability Displays](https://arxiv.org/abs/2612.07298)

**<font color=#1a73e8>作者：</font>** Zhilei Qu, Yunchang Jiang, Beichen Ming 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Live esports overlays hold round-win probabilities under a last-observation-carried-forward (LOCF) rule between model calls. Fixed-period polling either wastes compute with noisy quiet-play updates or leaves stale odds after kills and bomb plants. We present EventGate, a causal refresh scheduler for live Counter-Strike overlays that keeps the predictor fixed and triggers updates when a scoreboard change is observed. Pairing event gating with a uniform quiet-period timeout and a cumulative team-health trigger reaches the empirical cost-accuracy Pareto frontier without a secondary cascade model. We derive the latency budget ($\Delta \lesssim T/2$) where event gating beats period-$T$ polling, show that coalescing and fixed trailing deferral beat cooldowns during multi-kill bursts, and score policies continuously on the LOCF clock to avoid refresh-tick selection bias. Across over 2.3 million live Counter-Strike 2 and CS:GO states, EventGate cuts model calls by 43.4% versus 10-second polling and improves displayed log loss by 0.00893 nats (nearly $5\times$ the architecture-upgrade gain; up to 80.5% less timer staleness error with timeout and health triggers). On 2 Hz feeds, it cuts 95.3% of always-fresh calls ($21.4\times$ serving capacity) within +0.0032 nats while lowering micro-jitter from 88.8% to 10.4%.

---


### 160. [Lethe: A Physics-Initialized State-Space Policy for Closed-Loop Propofol Anesthesia](https://arxiv.org/abs/2612.07308)

**<font color=#1a73e8>作者：</font>** Ranan Venancio, Luís Conde Bento, Lio Gonçalves 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Learned controllers for closed-loop anesthesia are often compared with model-based baselines that lack information the learned policy exploits implicitly, such as a model of the monitor delay. We ask where learning still adds value once that information is supplied. A recurrent policy is trained through a differentiable simulation of BIS-guided propofol infusion over a randomized patient population and compared on the same simulated patients with a ladder of model-based controllers given progressively more information, from a delay model and nonlinear MPC to the patient's covariates. The learned policy has the lowest overall cost; its relative gain is largest in maintenance, where its tracking error is 19% lower than that of a delay-aware multiple-model unscented Kalman filter. The patient's covariates remove about half of its advantage; the rest lies in tracking potency changes and combined model errors. An ablation shows that starting the policy from the classical Kalman-filter-plus-LQR design is not the source of the gain: a network trained without it does as well, if less reliably. Explicit delay models remain better under long monitor delays.

---


### 161. [Infer, Don't Negotiate: Unilateral ML-Based Cipher Selection for DNSSEC](https://arxiv.org/abs/2612.07315)

**<font color=#1a73e8>作者：</font>** Stefan Schmid, Haya Schulmann, Juan Vanerio 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Cryptographic agility, migrating to stronger algorithms, is a prerequisite for DNSSEC's long-term security, yet it is stuck: almost all signed domains use a single algorithm. Ciphersuite negotiation needs changes at both ends and hence has still not been deployed. We reframe the deadlock as inference rather than negotiation: the capabilities of a resolver can be inferred from its query. Our key observation is that a nameserver can predict the strongest algorithm the resolver accepts from queries and serve that unilaterally, with no resolver-side change. The prediction is performed by a capability oracle, which can be instantiated with any method that predicts which algorithms a resolver validates, e.g., a learned classifier. We implement the oracle using an off-the-shelf random forest, and show experimentally that it predicts per-algorithm support at Matthews Correlation Coefficient (MCC) >= 0.88. On queries the forest has not previously seen, serving Ed448 fails for 1% of queries from validating resolvers instead of 54.5% with a naive baseline, i.e., serving Ed448 to every validating resolver, with no oracle.
Inference matches a plain dual-signed zone's availability while shrinking responses and reducing the attack surface and opening a migration path. Our proposal is downgrade-resilient independent of predictor accuracy. The ideas in this research extend to other migrations that lack negotiation.

---


### 162. [Information Principle Guided Structure Refinement for Robust Signed Graph Learning](https://arxiv.org/abs/2612.07320)

**<font color=#1a73e8>作者：</font>** Junran Wu, Shangzhe Li, Yue Hou 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Signed Graph Neural Networks (SGNNs) are widely used for learning on graphs with both positive and negative links, yet their performance degrades severely in the presence of noisy connections. Existing structure learning approaches implicitly improve robustness but rarely address explicit denoising tailored to signed graphs. Drawing inspiration from graph information principle (i.e., structural entropy), we introduce RobSign, a structure refinement framework for robust signed graph learning. Specifically, to fully elucidate node correlations, we first seek to enhance the input graph via exploring potential links beyond the message passing scope from both positive and negative angles. To explicitly cleanse the underlying noise, an optimization algorithm is adopted to decode the essential structure of the enhanced graph into the scheme of the encoding tree with the guidance of structural entropy minimization. Finally, an uncertainty-aware strategy is further given to restore the graph structure based on the distribution of node structural entropy, ensuring clear link polarities in the optimized topology. We have extensively validated our method on four widely used signed graph datasets, demonstrating that RobSign significantly improves the robustness of popular SGNNs in the presence of noise.

---


### 163. [PairFlow: Joint Distribution-Guided Dataset Distillation for Image Restoration](https://arxiv.org/abs/2612.07327)

**<font color=#1a73e8>作者：</font>** Hwalmin Lee, Minkyung Kim, Jae-Young Yim 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Dataset distillation compresses a large training dataset into a compact synthetic set to reduce the computational cost of training deep networks. While this paradigm has been widely studied for image classification, it has rarely been explored for image restoration because degraded and clean image pairs must be synthesized jointly while preserving pixel-wise spatial correspondence. In this paper, we propose PairFlow, the first dataset distillation framework for general image restoration tasks. PairFlow performs joint distribution-guided pair generation using a rectified flow trained on channel-wise concatenated degraded-clean image pairs, enabling both sides to be generated simultaneously as a single sample while preserving their spatial correspondence. During sampling, a joint maximum mean discrepancy objective with a product kernel over the degraded and clean feature spaces provides energy guidance, reducing the discrepancy between the joint distributions of the synthetic and original datasets. Experiments on raindrop removal, low-light enhancement, and dehazing demonstrate that PairFlow consistently outperforms existing dataset distillation and coreset selection methods across a wide range of condensation ratios.

---


### 164. [GaitDiffusion: Diffusion-based Gait Generation Conditioned on Parkinson's Severity](https://arxiv.org/abs/2612.07329)

**<font color=#1a73e8>作者：</font>** Damián Benasco, Abián Torres, David Rodriguez-Cianca 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Generating full-body gait that reflects Parkinson's disease severity is challenging due to its heterogeneity and the complex underlying causes. Moreover, clinical motion datasets are small and imbalanced. We present GaitDiffusion, a generative model for synthesizing full-body pathological gait conditioned on an ambulatory medical scale, i.e., the Unified Parkinson's Disease Rating Scale. GaitDiffusion is a two-stage latent diffusion framework, where i) a convolutional variational autoencoder compresses motion into a compact latent space with embedded clinical structure, and ii) a Diffusion Transformer denoises the resulting latents with classifier-free guidance towards the right severity level. A range-of-motion (ROM) loss supervises sagittal joint amplitudes in the decoded motion, endorsing realistic gait patterns. We evaluated the model under the multi-site CARE-PD dataset and compared against other methods in the literature. Results show that GaitDiffusion achieves a mean sagittal lower-limb ROM that decreases monotonically with severity, with a mean absolute relative ROM error of 5.3\% and yields 84.4\% correct severity classification with a classifier trained on real gait and tested on generated synthetic gaits. GaitDiffusion performs competitively with state-of-the-art non-diffusion approaches while providing a more parsimonious, easy-to-train, and extendable model, as its continuous latent representation enables differentiable biomechanical supervision, such as ROM.

---


### 165. [Efficient Software Security Evaluation: A Human-in-the-Loop Approach](https://arxiv.org/abs/2612.07335)

**<font color=#1a73e8>作者：</font>** Christian Banse, Immanuel Kunz, Alexander Küchler 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> The security of complex software projects is influenced by many factors, such as code quality, system configurations, and their supply chain ecosystem, including review processes and CI/CD security. This paper addresses the challenges associated with evaluating the security posture of such projects, particularly in regulated evaluation processes, such as Common Criteria. We highlight the necessity of effectively integrating automated tooling with manual preparation and interpretation of results and therefore consider our methodology to follow a human-in-the-loop approach. Our methodology makes requirements, security assumptions, and residual risks explicit, and thus enables a precise and well-informed assessment of large-scale software projects. To that end, we integrate static code analysis with supply chain ecosystem indicators, facilitating a comprehensive assessment. We present a novel evaluation workflow designed to streamline this integration, alongside a tool that leverages a code property graph library to assess security properties while allowing human auditors to verify assumptions explicitly. Through a sample analysis of OpenStack, a large-scale open-source software system, we demonstrate the capability of our approach, creating a more precise and efficient security evaluation.

---


### 166. [FieldProbe: Evidence-Grounded Composition of Hidden Force Fields in World Models](https://arxiv.org/abs/2612.07343)

**<font color=#1a73e8>作者：</font>** Ruiqi Wang, Jingtong Hu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Video and world models observe moving objects but not the invisible fields, such as gravity or electric fields, that move them at a distance. We introduce FieldProbe, which makes such fields readable to a world model. A reader turns a short probe video, in which a few probes move through the field, into acceleration maps. We compose these maps with the known physical law for each object's coupling, the strength and sign with which it responds to the field. The reader learns only from the probes' own measurements, separately from any predictor, so one reader serves several world models; true field maps are the oracle reference (perfectly read maps). The hard case is a coupling that no probe shares: in $a=g+\eta E$, the two probe species (neutral and unit-charge) reveal $g$ and $g+E$, and every other coupling needs a combination of the two. We score predictions with the twin difference score (TDS): 1 when the change in motion caused by changing only the field or only the coupling is predicted exactly, 0 when it is ignored. In a latent world model on frozen V-JEPA 2.1 features, a pre-registered evaluation on 805 new groups passed all three primary tests: the fixed law beat learned composition by 0.42 TDS at couplings $\pm 1.5$, outside the training range (0.32 at the training couplings); the reader beat interpolation by 0.37 with six probes per species on new fields from the training families; and the predictor responded to true maps (0.53). In a separate development experiment, the same probe-video fields, measured at every probe site and given to two object-centric world models, extend the method to several objects (TDS of the object whose coupling changes: 0.77 for a model given object masks and 0.27 for one that must find the objects; 0.03 and -0.05 without the field); with six probes per species, the unchanged reader adds 0.15 and an unresolved 0.03 TDS over interpolation.

---


### 167. [OCAP: Online Collaborative Adapter Personalization for Mental-Health Monitoring](https://arxiv.org/abs/2612.07357)

**<font color=#1a73e8>作者：</font>** Zhuoxuan Huang, Huigui Yan, Yingpeng Du 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Mental-health monitoring uses sensor behavioral data to infer users' mental-health states and support timely intervention. As these data arrive continuously and their links to mental-health states may change, online learning is better suited to timely personalization than conventional fixed offline methods. However, online personalized mental-health monitoring faces a low-evidence personalization dilemma: new users have only limited personal data, making reliable personalization difficult. To alleviate it, we propose Online Collaborative Adapter Personalization (OCAP). First, we build it on a backbone-adapter architecture with a shared backbone and one lightweight personalized adapter for each user. The backbone learns common associations between sensed behaviors and mental-health states, while each adapter learns user-specific associations. Then, since gradient directions directly capture individual learning needs and provide a reliable signal for measuring user similarity, we propose a gradient-based grouping approach. Adapters in each group are merged into a group adapter, allowing users to learn from similar users throughout the online stream instead of relying only on personal data. Moreover, given that data streams arrive asynchronously and continuously affect users' mental-health states, we introduce a dynamic user reassignment strategy to prevent prior groupings from becoming outdated. Finally, extensive experiments on two real-world datasets verify the effectiveness of OCAP. Our code is available on this https URL.

---


### 168. [ExAbs-JEPA: Learning Execution-Aware Abstractions for Hierarchical World Models](https://arxiv.org/abs/2612.07358)

**<font color=#1a73e8>作者：</font>** Junhao Chen, Zhen Tian, Ling Chen 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Hierarchical world models extend planning horizons by letting a high-level model propose waypoints for a short-horizon controller to reach. Their temporal abstractions, however, are typically learned from offline trajectories without regard to the controller that must realize them: a transition that is easy to predict may be infeasible for the controller within its budget, and similarity between full latent states can overlook the specific change a waypoint requests. In execution-aware abstraction learning (ExAbs), the controller shapes both what the hierarchy learns to request and how each request is pursued. Trained on closed-loop outcomes, an Achievability Model (AM) estimates the probability that the controller reaches a waypoint within budget. AM uses these estimates to select segment boundaries for high-level training and to score candidate waypoints during planning. Planner-Executor Transition Abstraction Learning (PETAL) distills the decisions of a frozen planner into compact, source-relative effect representations, so that local search can compare requested and predicted changes while retaining the waypoint anchor. Collecting AM labels with the PETAL-enabled controller ties the learned temporal units to the executor that carries them out. Across seven primary simulated tasks on four world-model backbones and three physical-robot tasks, ExAbs improves success over the hierarchical baseline without lengthening the local planning horizon. Success rises from 77.5% to 90.0% on hard Maze queries and from 0% to 21.7% on sequential Button-Window trials. In separate ablations, learned effects improve on the waypoint anchor alone, and training AM on the deployed controller's own outcomes improves success across all four settings tested.

---


### 169. [MT-HOI: An Egocentric Motion-Tactile Benchmark for Hand-Object Interaction](https://arxiv.org/abs/2612.07365)

**<font color=#1a73e8>作者：</font>** Weijin Lv, Chaozheng Guo, Guodong Wang 等 19 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reliable hand-object contact labels are essential for understanding contact-rich interactions, yet individual modalities are limited by visibility, sensor coverage, and geometric errors. We introduce MT-HOI, a benchmark jointly collecting time-aligned egocentric visual, bimanual tactile, and optical motion capture (mocap) data. MT-HOI comprises approximately 100 hours and 43 million frames across 1,800 episodes, 454 tasks, and 219 objects. Human annotators integrate multimodal evidence to provide frame-level contact ground truth per hand-object pair. The dataset associates annotations with object names and interaction types, covers successful manipulation and simulated failures, and provides event-level semantic annotations. The synchronized observations and annotations support applications including hand-pose estimation and evaluation against mocap-based references, hand-object contact detection, visual-tactile learning and pressure prediction, and manipulation-failure analysis. Data collection is ongoing, and the dataset continues to expand.

---


### 170. [ONE-MS-1: A Micro-Services Based Network Traffic Dataset](https://arxiv.org/abs/2612.07368)

**<font color=#1a73e8>作者：</font>** Pedro R. Tomas, Jorge Proença, Tomás Dias 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> The shift towards cloud-native applications has been accelerating in recent years, constituting a paradigm shift that is heavily distributed by nature, taking advantage of features such as scalability, flexibility, and high availability. However, this evolution also introduces various security challenges. From a networking perspective, the large number of interconnected components and their intricate communication patterns make detecting and mitigating traffic anomalies a complex task. Beyond identifying network traffic anomalies, it is also important to identify their source, as well as to be able to trust the outputs of the selected AI/ML techniques and models, which should also be resilient to attacks coming from other AI/ML models (which is common in adversarial scenarios). Nevertheless, to be able to develop such models, suitable cloud-native datasets are required, ideally accompanied by a known and comparable feature vector, which is often insufficient or nonexistent at all. To tackle this issue, this paper presents the ONE-MS-1 dataset.

---


### 171. [Coverage as a Constraint: Learning Dual-Ascent Calibration for Conformal Quantile Forecasting](https://arxiv.org/abs/2612.07369)

**<font color=#1a73e8>作者：</font>** Zhijin Wang, Senzhen Wu, Jing Cao 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Probabilistic time-series forecasting needs prediction intervals with distribution-free coverage guarantees. Split conformal prediction provides them through a frozen calibration constant that cannot adapt to forecast horizons, variables, or drift, while Adaptive Conformal Inference (ACI) adapts a single symmetric scale online. We introduce LaCQF (Lagrangian Conformal Quantile Forecaster), which casts the two one-sided coverage requirements as explicit constraints of a stochastic program whose exact penalties are per-side pinball objectives. From this one program LaCQF derives three components: a calibration-aware Lagrangian training loss for the quantile backbone, asymmetric margins warm-started per (horizon, variable) cell by split conformal on the validation set, and an online update that shifts each side's margin tensor by a pooled, multiplier-type step, so that an over-covered side can tighten on its own. We prove (i) that the training loss is minimized exactly at the nominal per-side quantiles and that its miss weight $2/\alpha$ is the unique weight with this property; (ii) that the online margin update coincides exactly with gradient descent on that loss after an explicit step-size rescaling; and (iii) an ACI-type coverage-tracking bound of order $O(1/(\gamma T))$ under arbitrary shift, which for the deployed projected update guards against under-coverage. Across eight benchmarks, and in a backbone-controlled comparison over three seeds, LaCQF reaches near-nominal coverage (0.897 vs. 0.855-0.879 for no calibration, split conformal and ACI on identical weights) with the best Winkler score. Its intervals are not narrower at unequal coverage, but they are narrower at matched coverage, and the Winkler advantage grows with the horizon and the number of variables.

---


### 172. [Towards Scalable XR Haptics: Measuring, Generating, and Rendering Rich Physical Properties Across Diverse Objects](https://arxiv.org/abs/2612.07380)

**<font color=#1a73e8>作者：</font>** Arata Jingu  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Extended Reality (XR) aims to create digital environments that can be experienced visually, auditorily, and physically through touch. Although prior haptics research has demonstrated techniques for reproducing individual physical properties, current approaches remain difficult to scale to large XR scenes containing many objects with diverse physical characteristics. Capturing real-world haptic properties typically requires specialized instruments, assigning feedback to many virtual objects involves substantial manual effort, and rendering diverse sensations often relies on bulky or limited-purpose hardware. Consequently, XR haptics is often restricted to isolated objects and a narrow range of sensations.
In this dissertation, I identify the challenges of scaling XR haptics to support scene-wide, haptically rich experiences and investigate a unified approach to measuring physical properties, generating haptic content, and rendering tactile sensations. I develop techniques that capture object compliance, a fundamental physical property that is difficult to measure in everyday environments, through natural interactions using lightweight wearable sensing, automatically generate scene-wide vibrotactile feedback by combining semantic reasoning with physics-inspired simulation, and expand the capabilities of thin, unobtrusive electrotactile interfaces to support high-resolution compliance and grasping cues. User studies and system evaluations demonstrate the feasibility of these approaches for capturing real-world physical properties, automatically generating contextually and physically appropriate feedback, and rendering high-resolution tactile cues.
Overall, this dissertation establishes a foundational pipeline for scalable XR haptics and advances haptics from a niche modality toward a scalable, pervasive layer of the XR ecosystem.

---


### 173. [CycleDrift: One-Step Unpaired Image Translation with Drifting Models](https://arxiv.org/abs/2612.07383)

**<font color=#1a73e8>作者：</font>** Diego Hernández Antón, Serkan Sulun, Yuanzhi Zhu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Cycle consistency unlocked unpaired image translation; however, diffusion models cannot leverage it directly due to the prohibitive cost of backpropagating through iterative denoising steps. In contrast, recent drifting models generate images in a single function evaluation without adversarial losses, making end-to-end cycle constraints computationally practical. We therefore introduce CycleDrift, combining diffusion-grade visual quality with efficient one-step generation for unpaired translation. We realize CycleDrift by coupling two single-step generators under cycle consistency and a non-adversarial distribution-matching objective. As this results in deterministic mappings, we further propose CycleDrift-Z to enable multimodality by conditioning on discrete latent codes, interpolable for intermediate styles. Lightweight encoders recover these latents during training, eliminating the discriminators and regularization terms continuous approaches use for latent codes. Across six translation tasks on AFHQ and CelebA-HQ, CycleDrift matches the realism of the state-of-the-art diffusion translator in both metrics and user preference while running $296\times$ faster. Furthermore, CycleDrift-Z achieves diverse, code-consistent translations without sacrificing quality or speed. The code is available at this https URL.

---


### 174. [Gaining Trust in Automatic Face Recognition through Visualization](https://arxiv.org/abs/2612.07396)

**<font color=#1a73e8>作者：</font>** Xinyi Zhang, Agnar Pétursson, Manuel Günther  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Deep learning has revolutionized automatic Face Recognition (FR), and modern FR systems are already employed for different areas of application. Understanding which input regions are exploited by FR models to compute the similarity between two facial images is crucial for improving model explainability and user trust. In this work, we investigate Class Activation Mapping (CAM) techniques in face verification, and extend them to cosine-based similarity measures. We analyze the behavior of five pre-trained FR networks under various challenging conditions, including occlusions, pose variations, and resolution differences. We demonstrate that FR networks consistently focus on the same facial regions in both gallery and probe images, even under occlusions or large pose changes. Additionally, we extend our visualization to face templates, which allows investigating the contribution of different types of images in them. Particularly, we investigate combining frontal and profile faces, as well as faces of various resolutions into probe templates. We show that the contribution of profile and low-resolution faces increase with the complexity of the pre-trained network. Especially, we provide evidence that for the largest face recognition model, profile faces are more important than frontal faces, and the contribution of very-low resolution faces is on par with high-resolution faces.

---


### 175. [DeltaSR: Spiking Video Upscaling with Online Alertness Tuning](https://arxiv.org/abs/2612.07397)

**<font color=#1a73e8>作者：</font>** Tarun Tomar  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Fixed-camera streams often have static backgrounds. Dense live video super-resolution (VSR) networks still process every pixel of every frame. We present DeltaSR, a 1.8 M-parameter causal spiking recurrent x4 upscaler (180 x 320 to 720 x 1280) built for event-driven execution. Learned per-channel thresholds control when quantised charge neurons transmit activation changes. A run-time alertness setting tau controls when 4 x 4 tiles reuse their previous output. Varying tau at inference trades quality for compute with no retraining: on clean video calls, event compute scales from 49.5 G/frame at 34.23 dB (tau=1) down to 17.0 G/frame at 33.40 dB (tau=8). To handle real-world compressed streams, we introduce DeltaSR-C, which replaces optical flow with H.264 decoder motion vectors and injects residual-magnitude, block-validity, and I-frame priors through zero-initialised 1 x 1 adapters. On five fixed-camera benchmarks with H.264 at constant rate factor 23, DeltaSR-C improves luma peak signal-to-noise ratio over CDA-VSR while using 11-33% of its event compute (78.7 billion multiply-adds per frame): 31.89 vs. 31.62 dB on calls (18.5 G/frame), 37.29 vs. 36.70 dB on doorbells (17.3 G/frame), 38.34 vs. 37.77 dB on webcams (25.9 G/frame), 27.62 vs. 27.40 dB on 40 MEVA security clips (8.4 G/frame), and 36.56 vs. 36.15 dB on 50 VCD2 webcam clips (24.2 G/frame). On a single RTX 2080 Ti, spiking DeltaSR runs at 21.5-23.2 ms mean latency. Dense or frame-reusing baselines retain an advantage on some high-motion and very low-budget inputs.

---


### 176. [REVE: Region-Aware Velocity Extrapolation for Accelerated Image Editing](https://arxiv.org/abs/2612.07412)

**<font color=#1a73e8>作者：</font>** Jingxuan He, Siyu Xu, Yunke Wang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Instruction-based image editing models produce high-quality edits but often incur substantial inference latency due to repeated evaluations of diffusion transformers. Existing training-free acceleration methods reduce this inference cost by reusing cached velocities or rescaling their magnitudes at skipped timesteps, but these approximations often compromise fine detail. We observe that velocity extrapolation improves fine detail in edit regions but introduces artifacts in non-edit regions, while velocity reuse helps preserve non-edit content. Building on this insight, we propose REgion-aware Velocity Extrapolation (REVE), a training-free framework that approximates velocities at skipped timesteps in a region-aware and temporally adaptive manner. REVE distinguishes edit from non-edit regions by measuring agreement between predicted velocities and reference velocities that reconstruct the reference image. At skipped timesteps, REVE reuses velocities in non-edit regions and extrapolates velocities in edit regions, with a time-dependent weight that progressively strengthens extrapolation as denoising advances from structure formation to detail refinement. Experiments with Step1X-Edit, Boogu-Image-0.1-Edit, and LongCat-Image-Edit on GEdit-Bench and GIE-Bench show that REVE achieves $2.54$--$2.73\times$ speedups, matching or exceeding those of the compared training-free acceleration methods. Among these methods, REVE achieves the best semantic consistency, perceptual quality, and detail fidelity, together with the highest pixel-level and perceptual similarity to the unaccelerated results.

---


### 177. [Does a Learned Divider Pay? An Audit of Neural Divide-and-Conquer for Large-Scale Combinatorial Optimisation](https://arxiv.org/abs/2612.07425)

**<font color=#1a73e8>作者：</font>** Viktor Mihaylov, Alex Schutz, Nick Hawes 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Divide-and-conquer paradigms have become increasingly popular for combinatorial optimisation (CO), offering an effective mechanism to scale neural approaches to large problems. Recent frameworks such as Unified Divide-and-Conquer (UDC) use a neural divider and aim for compatibility with any downstream conqueror. However, prior works evaluate performance solely end-to-end without isolating the divider's contribution, leaving its impact poorly understood. To bridge this gap, we systematically evaluate the performance of UDC when paired with neural and heuristic dividers on large-scale CO benchmarks with up to $10^4$ nodes. Simple heuristic initialisation, such as random insertion for routing and greedy-by-degree for MIS, is found to match or outperform the UDC learned divider, with the largest gaps at the largest scale. Furthermore, our analysis reveals that, while local repair loops dominate at small scales, the headroom that can be exploited by a better divider increases with problem size. These findings stress the importance of evaluating individual components in neural CO and the competitiveness of simple heuristics relative to learned dividers on common benchmarks.

---


### 178. [Rank-Adaptive Bayesian Tensor Decomposition via Row-Wise Approximate Message Passing](https://arxiv.org/abs/2612.07427)

**<font color=#1a73e8>作者：</font>** Bingyang Cheng, Zhongtao Chen, Chen Zhang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Canonical polyadic decomposition (CPD) is a fundamental model for multiway data analysis, with applications in signal processing, machine learning, and neuroscience. Bayesian CPD supports uncertainty quantification, hyperparameter tuning, and missing-data handling, but efficient posterior inference remains challenging. To bridge this gap, we propose canonical polyadic decomposition via row-wise approximate message passing (CP-RAMP), a Bayesian completion algorithm whose local fields are formed from each factor row's observed neighborhood. Expectation-maximization learns the noise variance and automatic relevance determination precisions, while component pruning adapts the effective rank. For the fixed-rank model with known, Bayes-matched hyperparameters, we derive a formal state evolution (SE) whose fixed points satisfy the stationarity equations of a replica-symmetric (RS) potential. The adaptive algorithm achieves competitive reconstruction accuracy and runtime against variational Bayesian and message-passing baselines on synthetic and real data. Separate fixed-parameter experiments assess the SE predictions.

---


### 179. [Hessian-Dependent Sample Complexity in Zeroth-Order Stochastic Optimization: Suboptimality of Convex-Support Sampling and Optimal Sample Complexity](https://arxiv.org/abs/2612.07429)

**<font color=#1a73e8>作者：</font>** Mengtian Hong, Jason D. Lee, Qian Yu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Zeroth-order stochastic optimization is a fundamental formulation that arises in real-world design problems where gradients are inaccessible. A central challenge in this pursuit is to design gradient estimators and optimization algorithms under noisy, function-only feedback that exploit local Hessian geometry to achieve optimal sample efficiency. We introduce the Spectrally Grouped Estimator (SGE), a novel gradient estimator that samples over a non-convex union of sphere sections, and utilize it to build an algorithm that achieves order-wise improved Hessian-dependent simple regrets over second-order smooth, strongly convex functions compared to conventional convex-sets sampling baseline methods. We complement these results with the first tight analyses of the baseline schemes, revealing a shared performance bottleneck and thus emphasizing the necessity of non-convex sampling for optimality. We further establish matching converse bounds that tightly characterize the optimal sample complexities within general subclasses of functions sharing the same Hessian at the global minimum, thereby proving the universal optimality of SGE with respect to the Hessian-dependent rates. This fully resolves an open conjecture from the preliminary version of this work.

---


### 180. [ECSD: Edge-Constrained Shape Diffusion for Cross-Domain Plant Disease Diagnosis](https://arxiv.org/abs/2612.07432)

**<font color=#1a73e8>作者：</font>** Li-Yang Hsiao, Yuji Arima, Hitoshi Iyatomi  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Plant disease classifiers often perform poorly in unseen fields because training data do not adequately capture the diversity encountered in unseen fields, and leaf morphology is one aspect of this diversity. We introduce Edge-Constrained Shape Diffusion (ECSD), a synthetic data augmentation method that increases leaf-shape diversity by deforming leaf edge maps using a thin-plate spline transformation and guiding image generation with ControlNet. Since ECSD only adds synthetic images to the training set, the classifier and its inference cost on mobile devices remain unchanged. On a six-class cross-domain eggplant disease dataset, adding ECSD images of Bacterial Wilt, a class with low baseline recall, improved the macro-F1 of ResNet18 from 73.0% to 75.2% and that of ConvNeXt-Base from 76.3% to 80.6%, outperforming conventional diffusion augmentation. For Bacterial Wilt itself, ECSD improved the F1-score of ConvNeXt-Base from 64.5% to 74.9%. These results show that shape-controlled synthetic data can improve cross-domain plant disease classification.

---


### 181. [CM-FTL: Federated Transfer Learning for Cross-Metric Trajectory Similarity Computation in Road Networks](https://arxiv.org/abs/2612.07453)

**<font color=#1a73e8>作者：</font>** Zhehao Dai, Peilun Yang, Hanchen Wang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Trajectory similarity learning is fundamental to trajectory data mining and is increasingly important as edge devices and unmanned aerial systems generate massive trajectory data. Real-world trajectory applications generally require support for multiple similarity metrics. Meeting this requirement in distributed real-world settings presents two key challenges. First, existing approaches typically train a separate model from scratch for each metric, limiting knowledge reuse and increasing costs, while joint learning across metrics remains difficult because their supervision signals can be inconsistent or conflicting. Second, trajectory data are distributed across regions with heterogeneous distributions, leaving data-sparse regions with insufficient trajectories and labeled pairs for reliable metric-specific learning. To address these challenges, we propose CM-FTL, a federated transfer learning framework for cross-metric trajectory similarity computation. CM-FTL separates a shared trajectory encoder from metric-specific heads, enabling collaborative learning of metric-agnostic representations. For data-sparse target regions, it initializes the target model with the federatively learned encoder and uses source-region metric heads as teachers to provide soft similarity distributions, thereby transferring ranking knowledge across metrics while mitigating negative transfer. Experiments on two real-world trajectory datasets with multiple similarity metrics demonstrate the superiority of CM-FTL in knowledge transfer across metrics and regions.

---


### 182. [Robot morphology bridges task intent and robot-native action for embodied intelligence](https://arxiv.org/abs/2612.07456)

**<font color=#1a73e8>作者：</font>** Yunpeng Wang, Yichao Cao, Zhongze Wu 等 13 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> A policy trained on one robot often needs new demonstrations when the arm or gripper changes. We introduce EmbodiX, to our knowledge the first framework enabling zero-shot control of unseen robot embodiments through large-scale morphology-representation pretraining. We also develop EmbodiVerse-110K, the first large-scale robot-morphology dataset purpose-built for cross-embodiment generalization, comprising 110,602 traceable configurations. EmbodiX converts standard robot descriptions into reusable representations, translating shared task intent into body-feasible, robot-native actions without target-body demonstrations or parameter updates. Across 16 backbone-action-head combinations, performance improves across data regimes, with larger gains when target-body data are scarce or absent. Zero-shot success rises from 8.1% to 44.8% in six-to-seven-degree-of-freedom end-effector-space transfer and from 11.6% to 38.5% across 36 unseen arm-gripper combinations. These results show that a policy can use a description of the target robot to adapt its actions to a different arm or gripper.

---


### 183. [Robust LSTM Forecasting through Iterative Outlier Cleaning](https://arxiv.org/abs/2612.07475)

**<font color=#1a73e8>作者：</font>** Mika Sipilä, Christophe Croux, Klaus Nordhausen 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Long short-term memory (LSTM) networks are widely used for time series forecasting, but outliers can severely degrade their performance by distorting data standardization, influencing parameter estimation, and propagating through the input windows used for prediction. We propose a robust LSTM (robLSTM) that combines median-based standardization, the Huber loss, and iterative cleaning of the observed series using one-step-ahead predictions. The cleaning relies on a redescending Hampel function and is alternated with model training. Extensive simulations with stationary and nonstationary series show that robLSTM substantially improves forecast accuracy under additive contamination, especially when outliers occur close to the forecast origin, while matching a standard LSTM on uncontaminated data. An application to electricity load data confirms these findings and shows that the same robustification applies to gated recurrent units and temporal convolutional networks. We also study robLSTM for outlier detection, obtaining strong results for point outliers but less favorable results for persistent pattern outliers. Both the simulations and the real-data application reveal limitations under heavy-tailed innovations and sudden level shifts, where cleaning may remove genuine information. Overall, the approach offers a simple, computationally feasible way to make neural time series forecasts resistant to additive outliers.

---


### 184. [FlexPT: Learning Flexible Poin Transformers with FlexBuckets](https://arxiv.org/abs/2612.07476)

**<font color=#1a73e8>作者：</font>** Qinghe Liu, Shuai Zhang, Peiqi Tian 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Local point-cloud attention must preserve meaningful geometric context across varying densities. Fixed-cardinality patches regularize computation, but cover less space in dense regions and reach farther in sparse ones. We propose FlexPT, a point transformer whose FlexBuckets fix stage-local spatial extents while allowing group lengths to follow occupancy. Axis-selective half shifts reconnect boundary neighbors, and complementary cubic and anisotropic partitions provide directional context. Exact routing packs intact buckets for variable-length softmax attention without global sorting or padding. LiteCPE encodes local geometry through a low-rank path, reducing total model parameters by 66.0% relative to PTv3's xCPE-based backbone. FlexPT matches or outperforms PTv3 on seven semantic segmentation benchmarks and two additional 3D tasks. At 2.1M points, FlexBucket construction is 31.6x faster than PTv3-style serialization; on the fixed-density, batch-size-one benchmark, full-backbone latency and peak memory fall by 25.3% and 24.2%. Speed depends on workload: FlexPT has 14.7% lower latency than LitePT-S* on normal batch-size-four inputs, but higher latency on the 2.1M-point, batch-size-one input. Density and point-cap studies quantify accuracy--cost trade-offs.

---


### 185. [Fine-Grained Detection of Apparel Components and Accessories for Intelligent Digital Fashion Systems](https://arxiv.org/abs/2612.07487)

**<font color=#1a73e8>作者：</font>** Ngoc Hong Tran, Minh-Khang Luu, Ngoc-Son Le 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> This study proposes a deep learning approach for fine-grained apparel and accessory detection to support digital fashion design processes. We investigate and compare two models, YOLOv8 and RT-DETR, to detect multiple categories of clothing parts and wearable items, including shirts, pants, hats, glasses, and shoes, using bounding box localization and class labeling. Moreover, we also applied Feature Pyramid Network (FPN) to improve multi-scale feature representation. We found that RT-DETR consumes 8 times computing time cost by YOLOv8, but provides competitive accuracy with robust contextual modeling. Whereas, YOLOv8 has a stronger realtime detection capability, while RT-DETR. The result findings present that AI-driven apparel detection can serve as an effective foundational layer for the current intelligent digital fashion systems.

---


### 186. [Cumulant Neural Networks](https://arxiv.org/abs/2612.07490)

**<font color=#1a73e8>作者：</font>** Andrea Cavallo, Elvin Isufi  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Relational inductive biases encode known structure among data variables into neural networks, improving parameter efficiency and generalization. If these relations are unknown, statistical moments can provide a proxy for them. For example, CoVariance Neural Networks (VNNs) use the sample covariance as a graph inductive bias. This draws analogies with Principal Component Analysis (PCA), and improves expressivity and stability to finite-sample errors. Yet, the covariance captures only pairwise relations, thus neglecting multi-way interactions and non-Gaussian behaviors. To fill this gap, we introduce CUmulant NEural networks (CUNEs), graph neural networks that use fourth-order cumulants, contracted into a bank of graphs, as relational inductive biases. Via graph-spectral analysis, we show that CUNEs are the counterpart of algebraic Independent Component Analysis in the same way VNNs are of PCA. We prove that CUNEs are stable to finite-sample estimation errors of covariances and cumulants, with a perturbation that depends on the sharpness of the learned filters instead of the separation or absolute kurtosis of the sources in the data, as for algebraic ICA. On synthetic and real electrocardiography data, CUNEs outperform algebraic and neural baselines, with the largest gains when labels are scarce.

---


### 187. [Vision2Radio: Generalizable Radio Propagation Prediction from Multi-View Images](https://arxiv.org/abs/2612.07512)

**<font color=#1a73e8>作者：</font>** Chaozheng Wen, Chenghong Bian, Hongze Chen 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Predicting radio propagation in a new indoor environment typically requires extensive RF measurements or a detailed scene model with electromagnetic material properties. Multi-view photographs are more accessible, but provide only an approximate description of the geometry and do not fully specify how surfaces interact with radio waves. We introduce Vision2Radio, which learns to predict radio responses from posed multi-view RGB images without explicitly estimating electromagnetic material parameters. Our central idea is to connect scene-wide propagation modeling with receiver-centered directional reasoning. Photo-derived geometry and visual features form a reusable representation conditioned on a transmitter (TX). Receiver (RX) queries combine this global context with geometric support organized by direction and distance to predict path gain (PG) and normalized power angular spectra (PAS). Cross-scene training enables prediction in held-out indoor scenes without target-scene RF measurements or parameter updates. Reusing the representation across RX locations supports dense three-dimensional radio mapping without explicit propagation-path tracing at inference. On held-out simulated scenes, Vision2Radio reduces PG MAE by approximately 42% relative to ray tracing operating on the same visual reconstruction. Experiments with real-world RF measurements further evaluate scene-specific adaptation of the pretrained propagation model.

---


### 188. [DYNAMITE: An Audio-Driven Talking Head Dataset with Natural Head Pose and Gaze](https://arxiv.org/abs/2612.07516)

**<font color=#1a73e8>作者：</font>** Xiangwei Shi, Jan van Gemert  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Audio-driven talking head generation has achieved strong lip synchronization and visual fidelity, yet generated faces often lack the spontaneous head pose and gaze behavior observed in natural conversation. While recent studio datasets offer rich geometric supervision, they commonly rely on script-reading protocols that artificially constrain head motion and fixate gaze on screens. We introduce the Dynamic Talking Head (DYNAMITE) dataset, a calibrated multi-view dataset recorded during unscripted face-to-face conversations, providing synchronized high-resolution video and audio together with 3D facial landmarks, head pose, and gaze direction annotations, capturing broader head pose and gaze distributions than scripted datasets. We establish an initial person specific benchmark using representative 2D and 3D Gaussian Splatting (3DGS) paradigms, demonstrating the utility of our multi-modal supervision annotations. Furthermore, because head pose generation is inherently one-to-many, conventional Landmark Distance severely penalizes plausible head movements by forcing a deterministic match to a single ground-truth pose. We therefore introduce Pose-Invariant Landmark Distance (PI-LMD), which isolates non-rigid facial deformation by factoring out global rigid alignment. Controlled experiments demonstrate its pose invariance and sensitivity to non-rigid deformation.

---


### 189. [Secret-Key and Public-Key SHE with Unlimited Ciphertexts from Random Ideal Rank Metric Codes](https://arxiv.org/abs/2612.07535)

**<font color=#1a73e8>作者：</font>** Victor Dyseryn, Philippe Gaborit  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> The secret-key somewhat homomorphic encryption (SHE) scheme of Aguilar Melchor, Dyseryn and Gaborit (DCC 2025) evaluates low-degree polynomials on ciphertexts built from random ideal codes in the rank metric. Its decryption is a fixed linear map, so all noise vectors share a support chosen at key generation: the scheme falls under Brakerski's barrier for linear decryption, and only a handful of ciphertexts can be published under one key. We remove this limitation by encrypting every message with a fresh noise support and recovering the support at decryption time. Plaintexts are taken in the tensor product of two subspaces of the two fields that make up the ciphertext ring; in suitable bases they occupy a block of a matrix whose other blocks only contain noise, and the message is recovered by a Schur complement computation inspired by erasure decoding, without any knowledge of the support. Arbitrary subspaces let the payload fill almost the whole ciphertext for affine circuits, and subfields provide a packing that is compatible with multiplication. We prove explicit decryption-failure bounds for degree-two circuits and show that the secret-key scheme is IND-CPA for any polynomial number of ciphertexts under a decisional ideal blockwise rank decoding assumption. The same decoder turns the RQC public-key encryption scheme into a public-key SHE by changing only the message encoding. A key made of several syndromes sharing one support gives several plaintext slots per ciphertext, whose joint decoding needs less redundancy, and a sender may reuse one support for a small batch of ciphertexts, which reduces the noise; both rely on rank support learning assumptions. The public-key scheme is perfectly circuit-private for affine circuits.

---


### 190. [Cryptanalytic Extraction of Deeper Quantized Neural Networks Beyond float64](https://arxiv.org/abs/2612.07540)

**<font color=#1a73e8>作者：</font>** Mathis Ayma, Damian Vizár, Giulio Masinelli  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Cryptanalytic model extraction recovers the parameters of a neural network, up to its symmetries, from black-box queries alone. Since the paper of Carlini, Jagielski and Mironov at CRYPTO 2020, a line of work has made these attacks faster and able to reach deeper networks. This progress raises a practical question: can they be applied to models that are actually deployed? Two limitations stand in the way. The attacks have only been demonstrated on small networks, and end-to-end black-box extraction assumes a target evaluated in high precision, typically 64-bit floating point. The first limitation still leaves real targets: small networks with quantized weights are exactly what runs on Edge devices. The second limitation has so far kept these targets out of reach of such attacks, because models on the Edge compute their activations in lower precision: either 32-bit floating point (float32), or 16-bit integers (int16). It is tempting to hope that this low precision, adopted for efficiency, also protects the model. We show that it does not. We present, to our knowledge, the first end-to-end cryptanalytic extraction of fully connected ReLU networks with weights quantized to 4 or 8 bits under float32 activations, and to 4 bits under int16 activations. For example, we extract a 256-64-64-64-1 network with 8-bit weights and float32 activations, and a 128-64-64-16-1 network with 4-bit weights and int16 activations. Weight quantization also lets an offline search recover weights that previous attacks cannot reach, and giving up a known part of the input space extends the extraction to 8 hidden layers.

---


### 191. [Exploring The Industry Transition To Post-Quantum Cryptography](https://arxiv.org/abs/2612.07544)

**<font color=#1a73e8>作者：</font>** Ivana Singr Trummová, Kay Friedrich, Juliane Schmüser 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Millions of digital systems must transition from traditional public-key cryptography to post-quantum cryptography (PQC). Driven by the threat that data encrypted with traditional cryptography today can be harvested and decrypted once sufficiently powerful quantum computers exist, governments and standardization bodies have set hard deadlines for this shift, putting time pressure on the transition: NIST in the U.S. finalized the first PQC standards in 2024 and the NSA's CNSA 2.0 timeline requires exclusive use of PQC by 2033. Yet it remains unclear how organizations actually experience and navigate this transition in practice. The security community lacks an understanding of what drives organizations' timelines, which obstacles slow them down, and how they decide between conflicting approaches. To address this critical gap in the security literature, we conducted 20 semi-structured interviews with IT security professionals and managers from eight countries in Europe and North America, working in private and public organizations from small startups to large corporations. We analyzed the interviews using thematic analysis. We report in-depth qualitative insights into motivations, decision-making processes, and sentiments. While some organizations are already finished or close to finishing, others are just starting with internal discussions. Our participants mentioned a comprehensive cryptographic inventory as the main technical facilitator for a swift transition. Other enabling factors include management buy-in, clear regulations, and support for PQC in third-party dependencies. We found that the migration brings benefits regardless of the quantum threat, including a clear cryptographic overview and an opportunity to clear technical debt. However, our participants described their PQC transition as more complex than any prior cryptographic migration they had been part of.

---


### 192. [Exact test-trial copies in motor-imagery EEG benchmarks: controlled effects on scores and decoder rankings, and a separate-run test of model selection](https://arxiv.org/abs/2612.07565)

**<font color=#1a73e8>作者：</font>** Ali Amini, Ali Beikmohammadi, Ali Motie Nasrabadi 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Exact copies of test trials in training data can inflate electroencephalography (EEG) decoding accuracy, distort decoder rankings and alter model selection. We investigated these consequences using four public motor-imagery datasets and five decoder architectures. Fixed-support identity swaps showed that, relative to a matched partner-trial copy, a trial's own copy increased its mean correct-class probability in every participant at the final-epoch or deterministic linear read-out, with mean effects ranging from 1.18 to 34.20 probability points on the respective pipelines' scales. On matched Lee2019 training sets, own-copy exposure changed 17.9-29.6% of scored-trial decisions between correct and incorrect, compared with 1.1-4.0% under placebo swaps. In HS-Stroke, natural duplicates inflated balanced accuracy (BA) by 2.25, 9.40 and 19.25 percentage points for tangent-space logistic regression, EEGNet and ShallowConvNet, respectively, reversing the ranking of the two convolutional decoders (distortion: 9.85 BA points; 95% CI [8.28, 11.43]). Direct exposure accounted for 12.18 of EEGNet's 14.15 BA points of inflation on exposed trials along a half-density decomposition path. Single-copy effects only partially predicted sliding-window inflation and did not reliably predict ranking distortion. In a separate-run evaluation involving 83 participants, contamination changed the early-stopped model selection but not the final-epoch selection. The estimated cost of the early-stopped selection change was 9.01 BA points (95% re-selection interval [0.00, 11.16]), leaving its statistical significance inconclusive. These findings highlight the need to assess performance inflation, decoder rankings and model-selection changes separately, and to evaluate the cost of model selection on uncontaminated data.

---


### 193. [Theory of Adaptation and Retention](https://arxiv.org/abs/2612.07568)

**<font color=#1a73e8>作者：</font>** Ali Zindari, Rotem Mulayoff, Bruno Loureiro 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Fine-tuning (FT) should help a model learn new tasks without losing capabili- ties acquired during pre-training (PT). We develop a theoretical framework for understanding when these two goals can be achieved together. Using a linear prediction model, we first consider the favorable setting where both PT and FT data are available. Even in this setting, linear updates, including full FT and low- rank adaptation (LORA), can face an unavoidable tradeoff between adaptation and retention. We then ask what the best possible correction can achieve. We characterize the minimum mean-square error (MMSE) predictor and derive upper and lower bounds on its loss that match up to a universal constant factor for arbi- trary population densities. These bounds explain how population overlap and the required correction determine the minimum loss achievable by any method. We next turn to a setting closer to practice where only FT data are available. We study a practical input-dependent FT method motivated by the MMSE predictor, whose default behavior favors preserving pre-trained knowledge. With the correction held fixed, we prove that suitable separation and training conditions in a Gaussian model allow this method to achieve small FT loss while keeping forgetting small throughout training. These results explain how learning when to apply a correction can support adaptation and retention without access to PT examples.

---


### 194. [Contradictions Live in Cohomology](https://arxiv.org/abs/2612.07574)

**<font color=#1a73e8>作者：</font>** Marcus Armstrong  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Autoregressive Transformers and message-passing graph networks reason by unrolling a fixed number of layers and projecting terminal states onto a probability simplex via softmax. This suffers from path-length decay on out-of-distribution (OOD) horizons and forces confident predictions even when premises contain cyclic contradictions. We introduce the \textbf{Harmonic Sheaf Reasoner (HSR)}, which reformulates relational inference as boundary-value harmonic equilibrium on an induced 2-cell cellular sheaf. HSR maps relational clauses to skew-symmetric generators in $\mathfrak{so}(d)$, lifts them onto $SO(d)$ via $R_e = \exp(A_e)$, and solves the discrete Dirichlet problem $L_0 X^* = 0$ with Newton-Schulz polar retraction onto $O(d)$. Combining $H^1$ harmonic holonomy projection ($\ker(\Delta_1)$) with 2-cell cocycle curvature, HSR isolates unfilled cycle conflicts and filled triangle contradictions to trigger selective abstention. We prove that harmonic equilibrium guarantees exact path-invariant composition independent of reasoning length when holonomy on $\pi_1(K^{(2)})$ vanishes, and establish unconditional global lower bounds on the 2-complex obstruction functional for contradictory cycles. A $184\text{K}$-parameter HSR trained on short cycles ($k \le 6$) achieves $1.0000$ accuracy up to $k=20$, $0.9826$ contradiction AUROC across variable-topology complexes, and $1.0000$ belief-revision accuracy on non-abelian $\text{CRRC-}S_4$ composition, outperforming $4.78\text{M}$-parameter CoT Transformers, $24$-iteration Looped Transformers, and $6$-layer Graph R-GCNs that reach $1.0000$ in-distribution but collapse OOD. Across all $12$ standard GraIL inductive KG benchmarks, HSR achieves the highest macro-average $\text{MRR}$ ($0.4546$ vs.\ $0.4159$ for Connection-GNN, $0.4110$ for R-GCN) with zero-shot cycle verification up to $0.6321$ AUROC.

---


### 195. [PRISM: Rethinking the Imputation Pipeline for Irregular Multivariate Time Series Forecasting](https://arxiv.org/abs/2612.07577)

**<font color=#1a73e8>作者：</font>** Longjun Qian, Yulong Wang, Danda Pani Paudel 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Irregular multivariate time series are characterized by observations at non-uniform intervals and pervasive variable-wise missingness, limiting the direct application of standard models that assume regularly sampled and fully observed inputs. Many imputation models are trained with heuristic masking strategies, often adopting random masks consistent with Missing Completely At Random (MCAR), which may inadequately capture structured real-world missingness. Moreover, they operate in value space, imposing a decode-then-re-encode pipeline on downstream models, which introduces a potential information bottleneck. To address these issues, we propose PRISM, a two-stage framework that combines learned observation-process modeling with direct latent state inference. First, a Temporal Point Process (TPP)-based Missingness Sampler treats each irregular observation as an event governed by learnable conditional intensity functions with cross-variable interactions, thereby generating structured training views that better match real-world observation patterns. Second, a Multi-Scale Latent-State Imputer aggregates irregular evidence at multiple temporal scales through locality-aware cross-attention with adaptive gating. Crucially, rather than decoding imputed values that downstream models must re-encode, PRISM directly outputs regular-grid latent states, bypassing the potential \(d{\to}V{\to}d\) information bottleneck. Dual-view consistency and temporal coherence constraints further regularize these latent representations to enhance robustness. Extensive experiments on four real-world datasets demonstrate that PRISM consistently improves downstream forecasting performance over the evaluated imputation methods.

---


### 196. [Detection Is Free, Diagnosis Is Not:Externally Validated Failure Characterization for Latent World Models](https://arxiv.org/abs/2612.07580)

**<font color=#1a73e8>作者：</font>** Pablo Wasinger, Belén Götz, Gastón Castro  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> A world model that plans in a learned latent space relies on two representations: the latent its encoder produces from a frame (encoded) and the latent its predictor produces for a candidate plan (predicted). When the world changes and planning fails, task success alone does not say which of the two stopped serving the planner. We propose a five-step procedure for JEPA world models that take images as input and learn a dynamics: (1)~apply a controlled shift of appearance, of dynamics or of both; (2)~execute a fixed set of plans in the simulator and ask how well the planner's cost ranks them on encoded and on predicted latents, compared with the same test on the model in its training world; (3)~describe what changed with a frozen state probe; (4)~test whether that change causes the failure by intervening on what the planner sees, without retraining; (5)~adapt one module at a time, as a check that could refute the verdict. We test it on one LeWM-style model that we train, under three controlled shifts of a pushing task. Under a recolor of the agent, the cost on encoded latents ranks plans at Spearman 0.27, against 0.45 in the training world, and adapting the encoder alone recovers no less than full fine-tuning at any number of target episodes, and more at 100. Under a larger, slower agent (appearance and dynamics together), it ranks them at 0.77 on encoded latents and -0.09 on predicted ones; the predictor moves the agent about four times too far, and scaling the actions it sees by one quarter, the designed speed ratio, raises success from 0.00 to 0.28. Adapting the encoder alone still recovers about half of full fine-tuning there, so repair alone does not locate a failure. Under a displaced center of mass, which lowers success mildly (0.44 against 0.57, overlapping intervals), step 2 flags neither representation.

---


### 197. [Self-Adaptive Online Continual Learning with Certified Timeliness on Embedded GPUs](https://arxiv.org/abs/2612.07583)

**<font color=#1a73e8>作者：</font>** Zexin Li, Nikil Dutt, Jun Sheng 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Online continual learning (OCL) lets safety-critical autonomous embedded systems adapt to environments that shift faster than fleet-trained models or cloud round-trips can follow. Perception must meet hard sub-second deadlines on one embedded GPU shared with training, yet existing runtimes serialize or coarsely alternate the two, underusing the GPU with no inference-timing guarantee. We present AOCL, a self-adaptive runtime co-running OCL training and inference that is timing-scoped, practical, and generalizable. Its Unified Adaptation Metric (UAM) couples streaming-accuracy drift to training-batch granularity; a lightweight feedback controller co-schedules both. Analysis bounds state recurrence, constant-sign sweeps, and per-window execution demand. Arrival-curve analysis gives inference-delay certificates under an explicit service contract; board measurements assess that contract under bursts and deadline changes. On Jetson Orin Nano and AGX Orin, AOCL achieves up to 11.6$\times$ and on average 5.15$\times$ higher training throughput than the strongest serialized and alternating baselines, with the lowest or tied-lowest deadline-miss rate in 13 of 15 measurements. Case studies on a high-fidelity driving simulator and a physical soft robot confirm practicality.

---


### 198. [UniGaussianGPT: Unified Autoregressive Understanding and Generation of Composable 3D Gaussian Scenes](https://arxiv.org/abs/2612.07585)

**<font color=#1a73e8>作者：</font>** Yuchen Xie, Weijie Wang, Zihui Gao 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recent 3D generative models mostly refine whole scenes through diffusion. Autoregressive models offer a complementary paradigm that builds Gaussian scenes step by step from what already exists. Yet the resulting scenes are neither recognizable nor complete, as they carry no semantics and rendering-driven fitting leaves occluded surfaces hollow. We introduce UniGaussianGPT, a unified autoregressive framework that recognizes content as it builds composable 3D Gaussian scenes. Because each cell holds an object fragment, naming it requires the same object-level context that decides what comes next. A per-cell readout therefore predicts categories after each feature token in the shared causal state, adding no tokens. To prevent hollow objects, complete targets and 3D attribute supervision preserve surfaces rendering rarely sees. On 3D-FRONT, UniGaussianGPT achieves state-of-the-art semantic segmentation, visual fidelity, and layout coherence, surpassing dedicated 3D and multi-view segmenters. Ablations further confirm that semantic supervision improves generated layouts.

---


### 199. [MOST: Model Merging via Orthogonal Space Transformation](https://arxiv.org/abs/2612.07596)

**<font color=#1a73e8>作者：</font>** Hongbo Chen, Zhekai Du, Zhifei Liao 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> The proliferation of parameter-efficient fine-tuning (PEFT) methods has made it practical to maintain large collections of task-specific adapters built on a shared backbone. Model merging offers a training-free approach to combining these adapters into a unified model, but is frequently hindered by task interference among weight updates. Existing methods operate on task updates in a task-agnostic space without questioning whether it is well-suited for merging. We argue that the choice of merging space is itself a critical but overlooked factor in merging quality. To this end, we introduce Merging via Orthogonal Space Transformation (MOST), which optimizes the merging space by minimizing a novel element-wise overlap objective over orthogonal transformations, encouraging each position in the transformed space to be dominated by at most one task. We solve this objective via Riemannian gradient descent on the orthogonal group. This procedure applies to weight updates produced by any PEFT method without modification. Sparsification and merging are then performed in this optimized space before inverting the transformation. Extensive experiments demonstrate that MOST outperforms existing model merging methods in aggregate performance across multiple benchmarks and tasks.

---


### 200. [Out of Book: Predicting Human Chess Moves When Opening Theory Disappears](https://arxiv.org/abs/2612.07598)

**<font color=#1a73e8>作者：</font>** Maria Rigaki, Sebastian Garcia  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Models trained on millions of online chess games can predict which move a human player of a given rating will choose. Standard chess, however, rewards memorization of opening theory, making it unclear how well these models generalize beyond familiar openings. We study this question in Chess960, a variant that randomizes the starting position of the pieces behind the pawns, reducing the usefulness of memorized opening lines. This setting allows us to examine whether better in-distribution prediction translates into better zero-shot transfer and adaptation. Comparing the same Lichess players in both variants, we find that Maia-3 predicts Chess960 moves markedly worse, with perplexity 1.6 to 1.9 times as high. Larger versions of the model predict standard chess better but Chess960 worse. This reversal is concentrated in the first 10 plies (five moves by each player), which standard evaluations exclude. Despite poorer zero-shot transfer, larger models adapt better: the largest model, fine-tuned on 256 Chess960 training games, outperforms the smallest model, fine-tuned on 65,536 games. Improvements extend to new players and previously unseen starting positions, with little loss in standard chess prediction. We introduce held-out test sets as a benchmark for human-move prediction beyond familiar openings.

---


> [!TIP]
> 当前位于：**151-200**（第 4/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | **151-200** | [201-250](./part-05.md) | [251-264](./part-06.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
