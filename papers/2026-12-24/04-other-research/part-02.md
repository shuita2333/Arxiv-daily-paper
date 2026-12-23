# 📦 其他研究 | 2026年12月24日

> 本类共 **287** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**51-100**（第 2/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | **51-100** | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-287](./part-06.md)

---

### 51. [Noise-conditioned Q-Adjoint Anchoring](https://arxiv.org/abs/2612.35966)

**<font color=#1a73e8>作者：</font>** Sungyoung Lee, Dongsu Lee, Dongjun Kim 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We propose Noise-conditioned Q-Adjoint Anchoring (NQA), an inference-efficient technique that advances the state-of-the-art in offline-to-online reinforcement learning (RL). Expressive RL approaches combining generative policies, distributional critics, and action chunking achieve strong performance, yet incur substantial computational overhead. For efficient inference, multi-step integration in diffusion and flow policies can be replaced with straight flow sampling, but existing approaches encounter two expressivity limitations during training. Specifically, they struggle to (1) directly leverage critic guidance along straight flow trajectories and (2) capture distributional returns while reducing bootstrapping bias. To address these limitations, NQA introduces two algorithmic innovations. First, for policy learning, Q-Adjoint Anchoring applies Adjoint Matching to propagate critic gradients along straight flow trajectories while eliminating multi-step forward SDE integration. Second, for value learning, Noise-conditioned Q-Chunking estimates optimistic values within the return distribution while mitigating bias accumulation and maintaining a short policy execution horizon. In robotic locomotion and manipulation tasks, NQA achieves both high computational efficiency and strong task performance. To the best of our knowledge, NQA is the first method to achieve an average success rate above 90% on one of the most challenging tasks in OGBench, humanoidmaze-giant-navigate. Code: this https URL.

---


### 52. [Curvature-Regularized KANs Outperform Tuned MLPs on Raw Tabular Features](https://arxiv.org/abs/2612.35972)

**<font color=#1a73e8>作者：</font>** Ben S. Southworth, Daniel McBride, Annie Lu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Kolmogorov--Arnold networks (KANs) replace the linear maps and fixed activations of a multilayer perceptron (MLP) with learned univariate functions on every edge. This seems a natural fit for tabular data, but the evidence that they outperform a well-tuned MLP is mixed. We compare KANs with MLPs and XGBoost, each tuned over size, learning rate and regularization, on 18 tables of up to ten million rows. We regularize the KAN by the curvature penalty of penalized splines, applied to every B-spline edge function, and find that this penalty is what lets the KAN surpass the MLP. On HIGGS, the penalized KAN reaches a test accuracy of 0.7956 against 0.7887 for the best tuned MLP and 0.7801 for XGBoost, and without the penalty it falls below the MLP. More broadly, when the penalized KAN wins depends on the representation of the inputs. Five of our datasets come in matched versions that describe the same events either by raw measurements or by features derived from them, and in all five the lead of the KAN over the MLP is larger on the raw version, where it persists or grows, than on the derived one, where it vanishes or reverses; on HIGGS, the KAN reaches 0.7943 from the 21 raw features alone. On datasets with engineered features, counts or categorical codes, the KAN typically ties or loses. Training on a hierarchy of refined knot grids reduces sensitivity to the penalty weight and improves reliability across seeds in our comparisons. Where the KAN wins by the largest margins, it uses 5 to 23 times fewer parameters and reaches the MLP's validation score 3 to 12 times sooner.

---


### 53. [Skill Modulates Coaching Language in Embodied Motor Learning](https://arxiv.org/abs/2612.35977)

**<font color=#1a73e8>作者：</font>** Mariah Schrum, Srijan Srivatsa, Laporsha Dees 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Effective coaching requires instruction to be tailored to each student's skill level. While prior work has shown the importance of adaptive feedback, there is little quantitative evidence showing how coaching language itself changes as a function of skill level - particularly in real-time embodied domains. To address this gap, we collected a naturalistic dataset of an expert coach providing verbal instructions to students of varying skill in a high-performance driving simulation. Using linguistic and interaction measures, we show that, as skill improves, coaching language shifts from concrete, instructional feedback, towards evaluative and affective language. At the same time, while overall feedback amount decreases, language diversity increases, indicating a move toward denser, more expressive communication. Together, these findings provide us with a better understanding of how a human coach modulates language as a function of learner skill and provide empirical grounding for the design of adaptive and personalized AI coaching systems.

---


### 54. [Efficient Prover-Estimator Debate](https://arxiv.org/abs/2612.35987)

**<font color=#1a73e8>作者：</font>** Max Springer, Ernest van Wijland  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Prover--estimator debate replaces the search for a false step in a recursive argument with probabilistic forecasts that a prover can challenge. Existing soundness guarantees establish the existence of estimators through updates that require unavailable reference answers, with circuit-size bounds exponential in the branching width. We give an executable construction under separate semantic and computational assumptions. When a decomposition cannot change its parent's meaning in a direction that benefits the prover's complaint, construction reduces to approximate linear optimization over the gate-output class favorable to the estimator. Our randomized compiler uses resettable access to one fixed prover and simulated debate scores, never hidden reference answers. It returns a deterministic sound response with polynomial construction and evaluation costs and reports supported on at most $w+2$ outcomes for width $w$. Binary-encoded weighted thresholds admit the required optimization. Conversely, without the semantic restriction, a uniform compiler for a promised class of instances would yield randomized polynomial-time algorithms for every polynomial-time verifiable total search relation, even with projection or constant gates and a small zero-score estimator. Efficient local optimization therefore does not, by itself, make estimator construction tractable.

---


### 55. [Residual Stream Expansion in Practice: Costs, Trade-offs, and Embedding Skip Connections](https://arxiv.org/abs/2612.36000)

**<font color=#1a73e8>作者：</font>** Natalie Abreu, Artidoro Pagnoni, Maryam Fazel-Zarandi 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Recent methods such as Hyper-Connections, Attention Residuals, and Gated Residuals expand the transformer residual stream with additional capacity or explicit access to earlier layers and improve model quality. However, they add memory, memory-traffic, or compute overhead that grows with the added capacity, and keeping it low often requires substantial kernel and infrastructure engineering. We compare mHC, Block AttnRes, and Gated Residuals under a common setup, scaling models from 300M to 6B parameters, and discuss the practical trade-offs of each. In addition, we study Embedding Skip Connections (ESC), which add the normalized token embedding to every layer through one learned scalar per layer, motivated by the observation in each of the original papers that the learned connections make substantial use of the token embedding or early-layer outputs. ESC takes a few lines of code and adds negligible overhead, and on its own matches the baseline with about 11% fewer training FLOPs. It also lets residual stream expansion reach the same quality at lower computational cost: two-stream mHC with ESC matches four-stream mHC with about half the step-time overhead and 40% less memory overhead, and can similarly be composed with Gated and Attention Residuals respectively.

---


### 56. [Machine Unlearning via Decomposable LoRA Adaptation for Brain MRI Segmentation](https://arxiv.org/abs/2612.36013)

**<font color=#1a73e8>作者：</font>** Adhitya Kamakshidasan, Tyler Richards, Tolga Tasdizen  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A patient may initially share data for medical AI research but may later withdraw consent. By then, the data may have already shaped an AI model that took substantial time and computing resources to train. We investigate how to remove the contributions of such patients without retraining the model or losing what the model has learned from other patients, in the context of whole-tumor glioma segmentation on brain MRI. Building on low-rank adaptation (LoRA), we train a surrogate model to predict an update for each patient. Across 698 patients, adaptation improved segmentation performance for both Swin UNETR and nnFormer. Even after we withdrew 75% of patient contributions, average performance remained within 0.2 percentage points of the pre-withdrawal score for both models. Our method removes a stored patient contribution from the model in milliseconds, avoiding the cost of refitting standard LoRA adapters or repeating full fine-tuning.

---


### 57. [Homotopy-Class Enumeration with Multi-Solution Jump Point Search](https://arxiv.org/abs/2612.36028)

**<font color=#1a73e8>作者：</font>** Taiquan Sui  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> On 8-connected grids, the k shortest paths often follow the same route and differ only in move order. Homotopy classes group paths that can be deformed into one another without crossing an obstacle, so each class represents one route. Jump Point Search (JPS) prunes move-order variants while preserving a shortest path. We show that, under strict no-corner-cutting, its pruning rules retain exactly one walk in every homotopy class, and that this walk has minimum cost in its class. Building on this, Multi-Solution Jump Point Search (MS-JPS) enumerates homotopy classes in nondecreasing cost, each exactly once, by best-first search over JPS successors, without the topological signatures of homotopy-augmented search. On MovingAI benchmarks, it found the ten cheapest classes with median speedups of 23 to 49 over homotopy-augmented A* on room, street, and game maps.

---


### 58. [GP-JEPA: Learning Distributional World Models under Partial Observability with Gaussian Processes](https://arxiv.org/abs/2612.36031)

**<font color=#1a73e8>作者：</font>** Iain Rice, Finn Dudley  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Partial observability creates two distinct challenges for a world model: preserving information about the system and predicting a distribution over its future given uncertain measurements. We introduce GP-JEPA, an action-free joint-embedding predictive architecture that propagates uncertainty from causal Gaussian process (GP) observation filtering through a shared deep GP encoder to probabilistic latent dynamics. The predictive objective matches the encoded future distribution by Kullback-Leibler (KL) divergence; an auxiliary observation likelihood anchors the representation without prescribing a population embedding density. On development validation partitions of RAPID paediatric ward monitoring and VitalDB surgical monitoring, the jointly trained GP model reduces latent prediction error relative to its own persistence reference by 9.3% and 7.0%, respectively, and reduces observed heart-rate MSE by 9.9% and 24.2% relative to the neural-stack control, with mixed results on other channels. A 160-fit frozen-representation benchmark and an 18-fit deep GP extension separate transition capacity from encoder adaptation. A matched objective ablation reduces expected negative log likelihood from .6813 to .4175 whilst increasing mean prediction error, and high-path inference diagnostics show comparable distributional scores for larger deep GPs and probabilistic neural predictors. The results establish complementary rather than interchangeable criteria for evaluating probabilistic representations: information retention, dynamical skill, distributional fit and realised surprise. We report held-out development validation, not independent clinical or confirmatory performance.

---


### 59. [Multi-Dimensional Weighted Agreement](https://arxiv.org/abs/2612.36045)

**<font color=#1a73e8>作者：</font>** Jonathan Serrano-Pérez, L. Enrique Sucar, Carlos del Burgo  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Crowdsourcing typically consists of sourcing annotations from a pool of non-experts. Although effective for large datasets, this approach must deal with inconsistent labeling. Agreement measures quantify the extent to which multiple annotators assign the same labels to the same items and are essential for assessing annotation quality, inter-annotator reliability, validating models against non-expert judgments, and guiding decisions about label consolidation. In this work, Multi-Dimensional Weighted Agreement (MDWA) is proposed to score the agreement of annotators per instance when the labels are arranged in a hierarchy, which enables to either select high confident instances or discard low confident ones. MDWA is able to capture the agreement and disagreement in internal nodes, common situations in hierarchies of tree and directed acyclic graph type respectively. MDWA is compared in two real world datasets against an agreement function focused only in the leaf nodes, showing that MDWA is superior in capturing the agreement of annotators.

---


### 60. [Beyond the Trust Boundary: A Large-Scale Security Measurement of gRPC Deployments in the Wild](https://arxiv.org/abs/2612.36058)

**<font color=#1a73e8>作者：</font>** Simge Tekin, Stijn Pletinckx, Yonghwi Kwon 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> gRPC has become a core communication framework for cloud applications, including orchestration systems, databases, AI inference services, and network-management software. Many of these systems expose backend gRPC APIs intended only for trusted services or administrators, relying on trusted-network deployment assumptions or optional authentication mechanisms. When these trust assumptions fail, Internet-reachable deployments expose sensitive functionality and data to arbitrary clients.
In this paper, we present the first Internet-scale measurement study of the security posture of gRPC endpoints. We develop a non-intrusive measurement pipeline that identifies exposed functionality and assesses the authentication mechanisms protecting gRPC services. By scanning the full public IPv4 address space, we identify over 1.16 million Internet-reachable gRPC endpoints. Of the 14,050 endpoints whose APIs we enumerate, we match at least one service on 8,344 to a known application or API. We further assess 3,953 of these endpoints across 14 private-intended applications using application-specific authentication probes. Despite exposing critical functionality, including database operations, network configuration, and credential management, 83.8% of these endpoints are reachable over plaintext, and 1,171 (29.6%) accept the selected probe without credentials.
Our findings reveal a critical gap between the documented security assumptions of backend gRPC applications and their real-world deployment. Although application documentation commonly recommends or requires authentication and encryption, we find that both are frequently disabled by default, leaving security dependent on system administrators' proactive actions. We responsibly disclosed our findings to all affected parties and helped secure them.

---


### 61. [What Happens to Achievement Rates When Games Join PlayStation Plus or Xbox Game Pass?](https://arxiv.org/abs/2612.36059)

**<font color=#1a73e8>作者：</font>** Haewoon Kwak  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Achievement completion rates are often read as stable game properties, but they describe whichever accounts the platform has counted so far. Using over 19,100 Wayback Machine captures, we compare games entering two subscription services, PlayStation Plus and Xbox Game Pass, with matched controls. Archives and matching retain 131 of 570 linked paid PlayStation entries. For 52 games at first subscription exposure, a frame defined after initial exploratory analysis, completion changes by -7.10 pp (-35% of baseline), and -3.36 pp across all 131. The decline appears within 90 days, persists after exit, and is smaller for a game's most commonly earned achievements. A smaller Xbox replication agrees in direction. As achievements cannot be un-earned, a falling rate signals accounts new to the game with below-average attainment. As quasi-experimental associations, they mean that studies using completion rates as difficulty or engagement measures should report each rate's population, observation date, and catalog history.

---


### 62. [Graph Diffusion Generates Biological Pathways Supported by Independent Transcriptomic Evidence](https://arxiv.org/abs/2612.36060)

**<font color=#1a73e8>作者：</font>** Lennart Benedikt Otte, Christer Hogstrand, Adil Mardinoglu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Curated metabolic reconstructions encode established biochemical knowledge but remain incomplete. We develop a graph diffusion framework that generates biological pathway candidates by jointly modeling genes, enzymes and metabolites as well as their interaction connectivity. Using human and Escherichia coli metabolic reconstructions, we test the capability of 3 competing diffusion models as well as a VAE baseline to construct pathways consistent with transcriptomic co-expression and perturbation evidence. The generated pathways recover biologically coherent entity groups: subsystem purity and gene co-expression are comparable to held-out subgraphs, while proposed links exhibit 1.6 to 2.3 fold enrichment for propagated co-expression relative to matched random non-edges. Read in context, the same denoiser recovers hidden reactions beyond a degree-based baseline (AUC 0.76) and proposes ranked repairs, mostly missing transport or localisation steps, for 42 dead-end metabolites of Human-GEM. These results establish a computational route to prioritising pathway hypotheses while identifying biochemical wiring.

---


### 63. [Moran-Guided Pyramid Spatio-Temporal Graph Network for Multilevel Virtual Activity Forecasting on Web Map](https://arxiv.org/abs/2612.36061)

**<font color=#1a73e8>作者：</font>** Guangsheng Dong, Wenqing Hu, Xinglei Wang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Web-map interactions such as panning, zooming, and searching generate large volumes of tile requests that reflect collective spatial attention. Forecasting these requests across multiple zoom levels is useful for both virtual-activity analysis and map-service optimization, yet existing spatio-temporal models rarely exploit the deterministic hierarchy of web-map tiles or explicitly represent time-varying spatial autocorrelation. We propose MP-STGNet, a Moran-guided Pyramid Spatio-Temporal Graph Network for multilevel OpenStreetMap tile-access forecasting. The model uses global and local Moran's I to characterise spatial clustering within each historical window and to condition both node representations and graph propagation. It also incorporates the native quadtree parent-child relationships between adjacent zoom levels through gated cross-scale feature fusion, while avoiding any assumption that tile-access volumes are conserved across levels. Temporal dynamics are represented using raw, trend, periodic, and residual components and modelled with dilated causal convolution and multi-order graph propagation. Experiments on 329 daily observations from Rome, Milan, Vienna, San Francisco, and Seoul, covering zoom levels 14-17, show that MP-STGNet achieves the lowest RMSE in all five cities and the lowest MAE in four. Relative to the strongest baselines, MAE and RMSE decrease by an average of 3.20% and 5.20%, respectively. Ablation results indicate that Moran guidance provides more consistent cross-city benefit, while pyramid fusion is more city- and scale-dependent.

---


### 64. [Within-Day Movement of Wildfire Ignition Risk: A Forecast-Driven Detection and Intensity Framework](https://arxiv.org/abs/2612.36067)

**<font color=#1a73e8>作者：</font>** Miguel Esparza, Ali Mostafavi  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Wildfire ignitions are not spread evenly across the day, yet the forecasts used to prepare for them are issued as a single daily map. This creates a temporal mismatch as response resources are staged hour by hour, while ignition risk is reported as one value per day. Furthermore, ignition forecasts are typically read in isolation from the intensity a fire would reach once it starts. This research addresses these gaps by establishing a forecast-driven sub-daily framework that resolves ignition risk into four 6-hour windows and pairs it with a static ignition intensity surface. The framework integrates two predictive components. The detection component is an XGBoost model that uses day-ahead High-Resolution Rapid Refresh (HRRR) weather forecasts with terrain, fuel, human access and calendar features to rank cells by the likelihood of a first satellite fire detection in each window. The intensity component estimates the fire radiative power a cell would produce if ignited. A bivariate local spatial association analysis then links the two surfaces. The framework was applied to Texas using GOES first detections from 2022 to 2026. The results demonstrate that the sub-daily model catches more fires than a daily model at every flagged budget on the full Texas population, and that its risk surface moves within the day, with over half of the hexagons changing cluster class in at least one window. Mechanism analysis shows that landscape and human access carry the model's skill, while an hour-of-day prior carries its movement, and that the fires it misses most fall overnight and on forecast-lightning days. By separating where fires start from how hard they would burn and when, the framework supports decision-makers in pre-positioning crews, timing patrols and identifying where the forecast should be trusted or supplemented.

---


### 65. [Goal Recognition in Incomplete Domain Models: Rationality as Model Evidence](https://arxiv.org/abs/2612.36082)

**<font color=#1a73e8>作者：</font>** Chenyuan Zhang  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Goal recognition aims to infer an actor's intended goal from a sequence of observed actions. Existing approaches commonly assume a complete domain model, whereas in many real-world scenarios an observer has only partial knowledge of the environment and action dynamics. We address this setting by using the observations to reason jointly about the actor's goal and the possible completions of the incomplete domain model. They impose hard constraints that rule out inconsistent completions, and they favor completions under which the observed behavior is rational and goal-directed. Following this view, we develop an efficient landmark-based recognizer that samples completions and needs no planner, and Posterior-Guided Completion Search (PGCS), a planning-based recognizer that weights completions with a plan-cost likelihood and searches for those that best explain the observations. Experiments on the incomplete-domain benchmark from prior work show that both recognizers improve on the established landmark-based method by a margin that is larger for more incomplete domain models. The landmark-based recognizer is the efficient choice, whereas PGCS achieves the highest F1 when the time budget allows. Ablations show that completion sampling, the hard constraints, the plan-cost likelihood and the posterior-guided search all contribute to the performance improvement.

---


### 66. [Multiscale Local Extended Nearest Neighbors via Bidirectional Evidence](https://arxiv.org/abs/2612.36087)

**<font color=#1a73e8>作者：</font>** Weiwei Xie, Bo Tang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Extended nearest neighbor (ENN) classification improves on ordinary k-nearest neighbors (KNN) by considering both the neighbors of a query and training samples for which the query becomes a neighbor. Its global coherence objective, however, uses one neighborhood scale and can be influenced by graph regions unaffected by a query. We introduce Multiscale Local Extended Nearest Neighbors (ML-ENN), which fuses locally radius-normalized forward and reverse class evidence over several neighborhood sizes. The resulting score is invariant to global distance scaling, contains weighted KNN and reverse-directed classification with a forward fallback as limiting cases, and admits an explicit label-perturbation bound. Repeated evaluation on 16 public datasets gives ML-ENN the best mean rank. It significantly improves balanced accuracy and macro-F1 over tuned KNN, and also improves macro-F1 over tuned ENN. Component ablations show that the advantage comes from combining forward and reverse graph directions; learning scale weights does not reliably improve uniform multiscale averaging. Exploratory analysis further associates the gain with heterogeneous class coherence, consistent with the method's local-density motivation. ML-ENN therefore provides a compact local extension of the bidirectional principle behind ENN.

---


### 67. [CoRePo: Co-optimized Refinement Poisoning Attacks on Sequential Recommenders](https://arxiv.org/abs/2612.36097)

**<font color=#1a73e8>作者：</font>** Tao Jin, Guohao Wang, Zhengwei Gu 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Poisoning attacks threaten sequential recommender systems by injecting malicious user profiles into training data to promote target items. Existing autoregressive methods train surrogate generators and construct poisoning sequences using target-oriented next-item predictions. However, their attack-oriented design introduces two limitations: (1) during generator training, overly restrictive formulations of target-oriented objectives may distort the generator's learned preference structure, leading to unrealistic poisoning sequences; (2) during sequence generation, repeatedly selecting similar high-scoring items leads to homogeneous poisoning profiles. Together, these limitations reduce profile realism and diversity, thereby compromising both attack stealthiness and effectiveness. To address these challenges, we propose Co-optimized Refinement Poisoning (CoRePo), consisting of two components: Preference-Constrained Target Generation Optimization jointly trains the generator with the recommendation objective and a relaxed band-constrained attack objective that supports plausible next-item selection while limiting disruption to learned preferences. Controlled Candidate Refinement combines inter-sequence frequency penalization, representation-distance reranking, and target-aware validity filtering to reduce profile homogenization and promote target items across broader user preference groups. Experiments on three real-world datasets show that, with only 10% of user interaction sequences observable, CoRePo achieves a 48.81% average relative improvement in target-item HR@10 over the strongest baseline, with only a marginal impact on recommendation performance for genuine users.

---


### 68. [Low-light Image Enhancement Using Chain-consistent Adversarial Networks](https://arxiv.org/abs/2612.36108)

**<font color=#1a73e8>作者：</font>** Minghao Liu, Jiahao Luo, Xiaohan Zhang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> The capability to generate clear and bright images in low light situations is crucial for photographers, engineers, and researchers. When it is not possible to modify the imaging conditions, an algorithm to enhance images is needed. Traditional methods require manually adjusting parameters to tune the image. Supervised learning methods need to collect a large amount of paired data for training. In this paper, we demonstrate an semi-supervised method for low light image enhancement, using a chain of cycle consistent generators. We show the effectiveness of our method by comparing it to existing image enhancement methods, both using standard image quality metrics and by using human perceptual judgements. We include an ablation study for features in our model. Our proposed method is computationally efficient and does not require paired training data.

---


### 69. [CHIME: Camera-Controllable Egocentric Interaction Generation via Dynamic Positional Warping](https://arxiv.org/abs/2612.36132)

**<font color=#1a73e8>作者：</font>** Zhufeng Xu, Henglei Lv, Bailin Deng 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> When an egocentric camera moves as a hand manipulates an object, both motions change where the object appears in the frame. CHIME generates egocentric video from an initial image, 3D hand trajectories, and a target camera path. It expresses hand motion in a common reference frame and predicts how points visible in the initial image move during the interaction. CHIME projects those points into the target view and updates the positional encodings of the reference tokens. This lets the video generator use the initial appearance at locations that account for both scene motion and camera motion. We train the scene predictor and video generator jointly with reconstruction, temporal correspondence, and geometric losses. On EgoVid and EgoDex, CHIME achieves the best paired reconstruction scores, the lowest aligned joint error, and the lowest camera errors among the evaluated methods. In cross-scene transfer, CHIME achieves the lowest hand and rotation errors and ranks second on perceptual video quality. In free-camera generation, it follows new camera paths while retaining high agreement with the requested hand motion.

---


### 70. [Learning the Logical Construction of Concepts: Autonomous, Completely Reducible and Intervenable Hierarchies](https://arxiv.org/abs/2612.36155)

**<font color=#1a73e8>作者：</font>** Xiang Zhang, Chunning Hou  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Concept bottleneck models (CBMs) make intermediate concept values explicit, but predicting which concepts hold does not explain how they are constructed or organised. We introduce the Completely Reducible Concept Bottleneck Model (CR-CBM), an architecture that learns which intermediate concepts to construct and how to organise them under a single minimum description length (MDL) objective. At every depth, it separates individuation from predication, so one concept can define the individuals that another describes. Every concept and task readout unfolds into an executable program over a frozen measurement base $L_0$, with cut-faithful execution and strictly local, retraining-free interventions. In a geometric benchmark, the reference rules define segments from endpoints. Without level assignments, CR-CBM constructs segments from measured points and uses them to define endpoints. When link supervision is withheld, autonomous level insertion raises five-seed mean test $F_1$ for endpoints from 58.29% to 79.35%. In an eight-level hierarchy, two tasks share an unlabelled predicate and independent execution reproduces all judgements across 29 learned definitions. Across five visual benchmarks under frozen perception, CR-CBM scales to 50-class AwA2 (2.1 conditions per rule; 98.26% full-intervention accuracy) and attains the lowest distractor probability shift on CELEBA-INCOMPLETE (0.1184; 0.48% median flip rate). Without retraining, deleting one spurious condition on CLEVR-HANS3 raises five-seed mean OOD accuracy from 67.04% to 74.09% (versus 71.79% for class-local colour masking), and four object-scoped edits on CLEVR-HANS7 raise it from 67.94% to 85.91% (+17.97 points).

---


### 71. [Matching Subsequence Counts Does Not Determine Whether a Network Learns](https://arxiv.org/abs/2612.36159)

**<font color=#1a73e8>作者：</font>** Jiaxuan Guo, Jingxin Yang, Youran Sun 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> When a model trains on several data sources, an order with lower prediction risk (expected squared error) at a checkpoint can lose its lead later. Once two runs switch to the same data mixture and continue forever, how much of their earlier order determines the limiting risk? We count all subsequences of source labels up to a fixed length, adjacent or not. We prove that for any such length the counts can agree while the limiting risks differ. Two Gaussian sources and one hidden unit suffice, and the result extends to any fixed width. Both runs follow periodic orders under population gradient flow, starting from the same arbitrarily small weights. Small weights grow or shrink exponentially, at a rate that depends on the order. The rates of the two orders differ by at most a constant times a power of the time per visit to a source. The exponent is the matched length rounded up to an even integer, and our examples attain it. We set weight decay so that small weights grow under the faster order but shrink under the slower order and on the mixture. After any sufficiently late switch to the mixture, the slower run's weights tend to zero. The faster run keeps its risk below that of always predicting zero by at least a fixed amount. In an explicit example we guarantee both outcomes for 70% of initial directions. With another target function the growth rates stay the same, yet both runs end up predicting zero, so the lead is lost.

---


### 72. [Inductive Biases in Natural Systems](https://arxiv.org/abs/2612.36167)

**<font color=#1a73e8>作者：</font>** Michael J. Tarr  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Contemporary AI has achieved remarkable progress through scale and empirical trial and error, yet this paradigm leaves models to learn computational solutions from scratch for problems that evolution has already solved. Natural intelligence takes a different path, distilling evolutionary adaptations into genetically encoded inductive biases that shape neural architecture and guide experience-dependent learning. Here, I examine four biological forms of inductive bias and their implications for artificial systems: (1) modular organization that partitions computation into specialized subsystems; (2) sensory pathways that compress and encode behaviorally relevant signals; (3) local and long-range connectivity that organizes spatial maps and routes information to downstream task-specific systems; and (4) developmental trajectories that progressively sequence inputs and learning objectives. While scale remains central to contemporary AI, diminishing returns, data-limited domains, and pressures for efficiency and generalization are pushing the field toward biologically aligned designs. Accelerating this convergence with theory-driven inductive biases grounded in neuroscience, cognitive science, and classical AI offers a way to shortcut evolution, providing a stronger foundation on which learning and scale can build.

---


### 73. [Fisherprint: Exploring the Structure behind Controllable Image Generation](https://arxiv.org/abs/2612.36179)

**<font color=#1a73e8>作者：</font>** Rangel Daroya, Oindrila Saha, Kevin Blackburn-Matzen 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Text prompts often lack the precision a user needs, so a growing ecosystem of adapters now steers image generation with depth maps, edges, reference images, styles, and more. Yet, we know little about how these control tasks relate to one another. We introduce Fisherprint, a training-free representation of generative control tasks based on the empirical Fisher information of a frozen diffusion transformer. Fisherprint provides a common space for comparing diverse controls, from spatial conditioning and reference-image personalization to text-only styles. Across 75 controls, it groups related tasks across datasets and reveals structure in the space of control tasks. With only 20 labeled examples, selecting an expert adapter to finetune using Fisherprint similarity gives a mean normalized gain of 0.47, versus 0.36 for the strongest baseline. Training one multitask model on four tasks chosen by Fisherprint gives 0.40 zero-shot gain on 11 held-out controls, versus 0.02 for random choices. Together, these results show that Fisherprint offers a practical way to navigate the space of image-generation adapters.

---


### 74. [Beyond Semantic Relevance: Constraint-Aware Reranking for Industrial Product Matching](https://arxiv.org/abs/2612.36186)

**<font color=#1a73e8>作者：</font>** Jiayi He, Yuanfang Ren, Zhenhao Li 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Industrial procurement often hinges on a single character in a model code. A semantic ranker may overlook that character, while an extraction error can lead a rule to reject a suitable product. We study how to reduce specification conflicts while retaining eligible offers in business-to-business product search. Our deployed system pairs a MacBERT ranker with a rule engine built on Google's Common Expression Language. In the reward-based refinement of MacBERT, only 129 of 13,351 groups yielded different rewards across sampled orderings. We examine the complementary evidence supplied by typed attribute comparisons. We weight each conflict by its estimated probability of confirmation and derive a decision margin that accounts for shared uncertainty across candidates. In a paired replay, two extraction configurations agreed on only eight of 35 distinct reversals in rule decisions. Among 1,180 lists with a unique semantic leader, a hypothetical score penalty of 0.01 on that leader changed the winner in 39.3% of cases. These findings motivate a ranking policy that weighs the reliability of a conflict against the score gap between competing offers.

---


### 75. [SynUrbanSAT: Controllable Satellite Data Synthesis for Urban Semantic 3D Reconstruction](https://arxiv.org/abs/2612.36188)

**<font color=#1a73e8>作者：</font>** Jun Jiang, Yixuan Ma, Weizhou Zhang 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Urban semantic 3D reconstruction from monocular satellite imagery, i.e., predicting per-pixel semantics and above-ground heights, requires geographically diverse data with aligned semantic and height supervision, yet acquiring precise annotations at scale remains costly. Existing synthesis methods struggle to jointly provide real-world urban layouts, realistic appearance, and spatially aligned supervision. To address this gap, we propose SynUrbanSAT, a scalable and controllable data-synthesis pipeline that combines OpenStreetMap (OSM)-based 3D scene construction with diffusion-based satellite image synthesis. A heterogeneous dual-condition adapter (HDCA) integrates categorical semantics and continuous metric heights to guide the generation of realistic satellite imagery. The pipeline supports controllable data augmentation by varying building-height distributions, vegetation configurations, viewpoints, and appearance. It enables scalable synthesis of geographically diverse data across cities with a single trained generator, while offering the option to train a dedicated generator on limited target-city imagery for local data augmentation. To support a broad range of downstream urban perception and reconstruction tasks, we construct SynUrbanSAT-20, comprising 20,097 samples across 20 cities with synthetic RGB images and aligned semantic labels, height maps, polygon maps, point clouds, and 3D meshes. Experiments demonstrate that our image generation method improves visual fidelity and the utility of synthetic data for downstream learning. Specifically, the generated images closely follow input conditions, surpassing open-source models and matching a commercial model in semantic adherence while achieving the most accurate height control via HDCA. Furthermore, the complete pipeline outperforms existing synthetic training sources in urban semantic 3D reconstruction.

---


### 76. [LITHE: Lattice-Indexed Twin Hadamard Encoding for Diffusion Personalization](https://arxiv.org/abs/2612.36193)

**<font color=#1a73e8>作者：</font>** Jian Jiang, Oya Celiktutan, Yaohui Wang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Diffusion personalization services maintain growing catalogues of LoRA adapters, but GPU memory limits how many can stay resident (about 150 rank-16 adapters on an A100 80 GB GPU running FLUX.1-dev). We introduce LITHE, a LoRA-compatible deployment representation that stores each adapter as an integer-index stream over a deterministic Hadamard codebook. Bit packing lets us keep 10,000 adapter slots in under 80 GB. A warm decode takes 4.56 ms per adapter. The same on-disk indices support two serving modes. In index-resident mode, each image in a batch can use a different adapter. The decoded compiled mode runs within 1% of an optimized LoRA+compile baseline at $1024^2$ and 1.07-1.42x faster at lower resolutions. On disk, each rank-16 adapter averages 3.23 MB. Dense bf16 LoRA files are 47x and 190x as large at r=16 and r=64, respectively.

---


### 77. [Systematic Discovery and Exploitation of Implicit Execution Paths in Real-Time 3D Engines](https://arxiv.org/abs/2612.36194)

**<font color=#1a73e8>作者：</font>** Argha Dhar, Sudipa Roy, Peicong Wu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Real-Time 3D Engines (RT3DES), such as Unity and Un- real Engine (UE), support interactive software across gaming, simulation, and AR/VR applications. They increasingly rely on third-party pre-built packages, which RT3DES process during import and build workflows. This processing can invoke package-controlled logic in the development environment, exposing execution paths through which third-party code can run during routine development operations.
In this paper, we systematically analyze RT3DE import and build workflows to understand where third-party package code can enter engine-controlled processing. We recover engine-invoked callbacks and construct an Import-Build Pipeline Model (IBM). This analysis reveals a recurring class of callbacks that are (1) automatically invoked during import or build, (2) overridable by third-party packages, and (3) executed in a privileged editor context. We define such callbacks as Implicit Overridable Callbacks (IMPS). Building on them, we develop Automated Malicious Package Generation (AMG), which identifies specific IMPS and constructs packages to execute malicious logic.
We apply our IMP identification and AMG pipeline to Unity, UE, and Godot. Our IMP identification recovers 85/88 ground-truth IMPS with 100% precision and 96.59% recall. We evaluate the malicious packages against four classes of detection tools and find that they do not detect IMP-based execution semantics. Lastly, we propose IMPGUARD, which reports security-sensitive capabilities reachable through IMP overrides. Applied to 2,906 open-source packages, IMPGUARD identifies such capabilities in 60 packages, including two find- ings confirmed through maintainer disclosures.

---


### 78. [uDDS: Universal Distributed Data Sealing for TEE](https://arxiv.org/abs/2612.36196)

**<font color=#1a73e8>作者：</font>** Ivan Tsz Fung Wong, Sam Ng, Jason Lau  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Trusted Execution Environments (TEEs) provide hardware-rooted confidentiality, yet their native sealing mechanisms remain platform-specific---each platform requires distinct APIs, libraries, and trust assumptions. Intel SGX binds sealed data to individual CPUs, AWS Nitro Enclaves require trusting AWS KMS, and developers must write separate sealing logic for each platform. We present uDDS, a Universal Distributed Data Sealing framework that provides a single, unified sealing interface across heterogeneous TEEs while preserving data confidentiality even from the sealing service operator. uDDS uses blind decryption: clients blind their ciphertext before submission, enabling uDDS to decrypt under its private key without learning the plaintext. A Raft-based consensus layer replicates cryptographic secrets exclusively in TEE memory, achieving crash fault tolerance and rollback resistance without persistent storage. uDDS provides distributed monotonic counters for replay protection and cryptographic audit logs for operator accountability. Our 9-node AWS Nitro Enclave deployment across 5 regions achieves 315ms unsealing latency with full attestation and audit logging, 7.9-second cluster initialization, and tolerates complete failure of any 2 regions, demonstrating that vendor-agnostic TEE sealing with strong security guarantees is practical for production workloads.

---


### 79. [Does deterministic inversion of diffusion models reproduce human brightness illusions?](https://arxiv.org/abs/2612.36202)

**<font color=#1a73e8>作者：</font>** Naoyuki Awano  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Many brightness illusions have been explained by difference-of-Gaussians (DoG) models, which predict their direction, size dependence and spatial form. Diffusion models have been reported to change images in the direction of these illusions during deterministic inversion. Stimuli of six illusions were inverted with ten diffusion models (diffusion and flow-matching formulations, in latent and pixel space), and decoded luminance changes were evaluated against five criteria: human direction, magnitude above chance, sign invariance under stimulus shifts, and agreement with DoG models in size dependence and form. At equal image and noise coefficients, the models in the human direction varied by illusion and could not be grouped by formulation or space. Most combinations in that direction failed at least one other criterion; treating agreement in direction as a reproduction of the illusions is therefore not supported by these measurements. Three of 60 met all five criteria: the Chevreul illusion in DeepFloyd IF Stage I and the ablated diffusion model (ADM), and Mach bands in ADM. Both models, trained without perceptual data, produced DoG-like changes confined to luminance edges.

---


### 80. [Local Constraint-Based Causal Discovery in the Presence of Cycles and Latent Variables](https://arxiv.org/abs/2612.36205)

**<font color=#1a73e8>作者：</font>** Zheng Li, Feng Xie, Haocheng Zhang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Local causal discovery is of practical importance because many practical needs call only for identifying the causal structure surrounding a single target variable, making recovery of the entire global structure unnecessary. However, existing local methods typically assume acyclicity or the absence of latent variables. We study local causal discovery when cycles and latent variables are both present. We first characterize a local region sufficient for target-specific structure learning and establish which locally learned causal information is consistent with that obtained from global discovery. Building on these results, we propose a local constraint-based algorithm and prove that, under standard assumptions, it is sound and complete, recovering the same identifiable structure around the target as global causal discovery. Extensive experiments on random and real-world structures demonstrate the effectiveness and efficiency of our method.

---


### 81. [LaPTone: Think in Latent, Paint in Pixels for Decoupled Tone Transfer](https://arxiv.org/abs/2612.36229)

**<font color=#1a73e8>作者：</font>** Xue Wu, Xinlin Xie, Wei Deng 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Photorealistic tone transfer aims to transfer the tonal and color characteristics of a reference image to a content image while preserving its structure and texture. Existing methods struggle to balance semantic-aware color grading, inference efficiency, and content fidelity. We observe that tone transfer admits a decomposition into a resolution-independent semantic decision stage, which determines where and how to adjust colors, and a semantic-agnostic pixel mapping stage, which performs precise per-pixel coloring. Building on this insight, we propose LaPTone, a decoupled framework following the principle ''Think in Latent, Paint in Pixels''. In a low-resolution latent space, a semantic tone-distribution modeling module predicts tone residuals in one step using a generative semantic prior and assigns region-aware grading strategies. A tone decoder maps these residuals to parameters to enable high-fidelity pixel-domain tone transfer. Experiments demonstrate that LaPTone achieves an improved content-style balance over state-of-the-art methods while maintaining efficient inference. Project page: this https URL.

---


### 82. [Identifying Semantic Changes Across Arbitrary Resolutions](https://arxiv.org/abs/2612.36230)

**<font color=#1a73e8>作者：</font>** Yuan Luo, Shutao Li, Bin Sun 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Remote sensing semantic change detection (SCD) aims to simultaneously identify changed regions and recognize their semantic transitions from bi-temporal images. Existing SCD methods typically assume that the two observations share identical spatial resolutions, which limits their applicability in practical scenarios involving different sensors, platforms, or imaging conditions. Resolution variations may alter object appearances and spatial details across temporal observations, leading to inconsistent semantic representations, distorted change responses, and unreliable semantic transition predictions. This paper introduces the task of identifying semantic changes across arbitrary resolutions, where bi-temporal remote sensing images may exhibit arbitrary resolution variations. To address this problem, a unified framework is proposed by exploiting the complementary characteristics of foundation-model priors and task-specific representations. Specifically, the Semantic Fusion Module (SFM) integrates task-specific representations with resolution-consistent semantic priors to alleviate semantic representation discrepancy. The Change Enhancement Module (CEM) incorporates complementary change information to refine change representations by suppressing resolution-induced distortions while preserving genuine temporal variations. Furthermore, the Semantic-Change Calibration Module (SCCM) establishes bidirectional interactions between semantic and change representations to improve their consistency for reliable semantic change identification. Extensive experiments on three semantic change detection benchmarks under both seen and unseen resolution variations demonstrate that the proposed framework consistently outperforms existing approaches, validating its effectiveness in identifying semantic changes across arbitrary resolutions.

---


### 83. [What Does a Fitted Temperature Measure?](https://arxiv.org/abs/2612.36237)

**<font color=#1a73e8>作者：</font>** Noriaki Abe, Gendo Kumoi  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Temperature scaling calibrates a classifier with a single scalar $T$ that minimizes the negative log-likelihood on a validation set. Under an additive Gaussian noise model in logit space, $T$ is often read as the noise level. We show that this interpretation fails, and we characterize what the fitted temperature $T_{\mathrm{eff}}$, the reciprocal of the Platt scaling slope, measures. First, when the true logit has a finite variance, $T_{\mathrm{eff}}$ measures the product of smoothing by the noise and shrinkage toward the prior. Second, if the classifier logit has the same scale as the true logit, the observable logit variance separates the two factors, and the logit-error variance can be estimated without knowing the true logit. Third, once a scale mismatch is allowed, the logit-error variance is not point identified. Under Gaussianity and the probit approximation, the identified set, given in closed form, implies only an upper bound $\alpha\le T_{\mathrm{eff}}$ on the scale coefficient $\alpha$ of the classifier logit and a lower bound on the logit-error variance; $\alpha=1$ can be refuted but not confirmed. The routes to point identification either require unrealistically large samples or break down under assumption violations of the size observed in our semi-synthetic setting. In a semi-synthetic setting where the true logit is known (CIFAR-10/100, 52,200 column-epoch observations), the upper bound holds in 99.9% of the observations, and the estimator underestimates the logit-error variance in every observation with $\alpha\le0.95$. Our contribution is the interpretation of the fitted temperature, not calibration performance.

---


### 84. [PanelPatch: Editing Manga Layouts through Dialogue](https://arxiv.org/abs/2612.36238)

**<font color=#1a73e8>作者：</font>** Jiaming Liu, Yuze Sun, Xuhui Li 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> A manga letterer may quote a line to widen its speech balloon, then ask to move it clear of a neighbor. The quotation still identifies the same balloon, but the required move depends on its new width. When transcription fails, PanelPatch scores the quoted characters directly against candidate crops. It solves the spatial constraints and stores the new box coordinates under the same balloon ID. On 540 feasible Manga109 requests with annotated boxes, PanelPatch completed 83.33% of edits exactly, compared with 50.74% for greedy transcription. With Manga OCR on the same boxes, exact edit rates reached 98.52% for PanelPatch and 97.04% for nearest matching. On scans, the full system completed 20.00% of edits exactly. For a move to contact, equal errors in the facing edges cancel in the displacement but persist in the returned coordinates.

---


### 85. [PiPCount: Density-Point Feature Coupling for Open-World Counting](https://arxiv.org/abs/2612.36241)

**<font color=#1a73e8>作者：</font>** Shun Peng, Guangyi Xiao, Hao Chen 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Methods in object counting adopt various supervised forms (points, boxes, density maps, and so on). Each with its own merits and limitations, motivating the search for complementary approaches. Among these, point-based method is promising, offering advantages in dense scenes and yielding reliable instance-level predictions. However, methods based on local features and point supervision provide no explicit object-extent or scale information, making large or sparse objects difficult to distinguish from the background. Density maps, in contrast, represent the scene as a continuous spatial distribution that inherently captures scale-related spacing, thereby supplying the context these methods lack. Therefore we proposed Pixel-level Point Counter (PiPCount), which couple density features for point head, yielding a 19.48% validation MAE improvement for point counting. Building on this, we further introduce a spacing-aware matcher that keeps point prediction robust in sparse scenes, and a density feature enhancer that refines density features for point head. On the text-guided benchmarks, PiPCount surpasses point-based methods, attaining state-of-the-art performance across nearly all metrics. Code is available at this https URL.

---


### 86. [DSCE-Net: Dual Spatial Contrast Encoding for Camera-LiDAR Off-Road Segmentation](https://arxiv.org/abs/2612.36250)

**<font color=#1a73e8>作者：</font>** Yi Liu, Delin Qu, Taofei Jiang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> When unpaved roads resemble their shoulders, terrain cues from light detection and ranging (LiDAR) help locate road boundaries. Yet opposing changes in visual and geometric responses can weaken boundary contrast during fusion. Our Dual Spatial Contrast Encoding Network (DSCE-Net) pairs channels by subregion and measures spatial variation in both the fused response and the signed difference between streams. Adaptive paired projection preserves the fused contrast in the sum of two components and learns how much modality contrast to retain in their difference. Projecting before group normalization allows the spatial alignment of the contrasts to influence the relative scales of the components. On ORAD-3D, DSCE-Net surpassed Evi-RoadSeg and CSFNet-2 by 4.57 and 5.24 percentage points in boundary intersection over union (B-IoU), respectively. On Finnish winter roads, DSCE-Net improved road IoU and B-IoU by 1.39 and 2.01 points over a baseline that normalized the same two contrasts separately.

---


### 87. [Geo-Omni: Global Context-Awareness for Geometrically Consistent Omnidirectional Stereo Matching](https://arxiv.org/abs/2612.36254)

**<font color=#1a73e8>作者：</font>** Yuzhou Wang, Junda Cheng, Teng Chen 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Omnidirectional stereo matching provides full-surround 360-degree depth perception, which is essential for autonomous driving, robotics, and drone navigation. Existing methods mainly rely on spherical sweeping followed by local cost aggregation with 3D CNNs or convolutional GRUs. However, wide-baseline omnidirectional systems suffer from severe occlusions and ambiguities caused by multiple candidate matches, making reliable depth estimation difficult through local geometric modeling alone. In this paper, we propose Geo-Omni, which introduces a Multi-Level Global Context-Awareness (MGC) module to aggregate long-range, geometrically consistent context across spherical views, yielding globally contextualized representations. Building upon this representation, a dual-evidence recurrent refinement mechanism jointly leverages multi-view consistency evidence derived from geometry-enhanced features and complementary global and local contextual cues for progressive depth estimation. This unified design improves depth coherence in occluded and ambiguous regions. Experiments on five benchmarks demonstrate state-of-the-art accuracy and strong zero-shot generalization.

---


### 88. [Trajectory-aware Differentiable Blur Augmentation for Image Deblurring](https://arxiv.org/abs/2612.36257)

**<font color=#1a73e8>作者：</font>** Juhyun Bae, Sejin Park, Seung-Won Jung  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Image deblurring aims to recover sharp images degraded by motion blur caused by camera shake and object motion. Since collecting blur--sharp pairs covering diverse motion patterns is costly, blur augmentation provides an effective way to expand the training distribution, particularly under limited training data. However, existing methods primarily diversify blur patterns through random perturbations of blur magnitude and orientation, resulting in limited exploration of diverse motion trajectories underlying real-world blur formation. To overcome this limitation, we propose a differentiable trajectory-aware blur augmentation framework that explicitly expands motion-space coverage through trajectory modeling. Specifically, we introduce a Global Trajectory-aware Augmentation (GTA) module that parameterizes camera motion using motion dynamics and trajectory primitives to synthesize diverse motion trajectories. Furthermore, we propose a Local Trajectory-aware Augmentation (LTA) module to model spatially varying local motion, thereby capturing diverse local blur variations and enriching blur diversity. The differentiable formulation enables trajectory augmentation to be optimized through the deblurring objective. Experimental results demonstrate improved blur diversity and deblurring performance across both standard and limited-data training settings.

---


### 89. [Correspondence, Not Similarity: What Transfers in Relational Distillation](https://arxiv.org/abs/2612.36258)

**<font color=#1a73e8>作者：</font>** Fariborz Taherkhani, Rohola Zandie, Farhan Khodaee  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Relational distillation trains a student to reproduce a teacher's pairwise similarities. Gains are usually measured against supervision alone, conflating three ingredients: a relational penalty, a specific teacher-student correspondence, and a teacher worth distilling. We separate them with a fixed readout: frozen MiniMol similarities distilled into a supervised CheMeleon encoder, every arm scored identically by TabPFN. A conditional local risk decomposition ranks donor assignments only by teacher mismatch projected through supervised curvature; where that projection annihilates same-molecule mismatch, identity is optimal. Three controls test this on 58 benchmark tasks and nine ExpansionRx transfer endpoints, five paired repetitions. Against validation-selected ordinary adaptation, real correspondence improves 42-45/58 task means and cuts primary-scale transfer error by 1.2-1.3%. Cycle-matched random guidance improves 26/58, last of seven transfer arms: the gain needs the correspondence, not the penalty. No cohort or scale resolves structural reassignment ahead of same-molecule guidance, as predicted. Both guided arms close only 18-39% of the primary-cohort gap to the frozen teacher, the strongest arm. The question is whether the correspondence is real, not the molecule.

---


### 90. [SyncTAP: Tracking Any Point from Unsynchronized Multi-View Videos](https://arxiv.org/abs/2612.36259)

**<font color=#1a73e8>作者：</font>** Semyeong Yu, Jaeho Moon, Munchurl Kim  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multi-view 3D point tracking is an important prior to understand dynamic 3D scenes, but typically assumes temporally aligned input videos. Even small time offsets collapse the underlying epipolar geometry, disrupting cross-view feature aggregation and severely degrading tracking performance. We propose SyncTAP, the first unified tracking framework that jointly estimates sub-frame per-view time offsets and high-fidelity one-to-one correspondent 2D/3D trajectories from unsynchronized multi-view videos. First, our Epipolar-based Time Offset Initialization (EpiInit) analytically finds initial time offsets using an epipolar constraint and a 2nd-order Taylor approximation. Then, a transformer-based refinement stage alternates two operations: (i) an Epipolar-based Time Offset Refinement (EpiRef) module updates time offsets via Sampson error landscapes; (ii) a Spatio-Temporal-Cross-View (STCV) attention module refines 2D/3D trajectories by introducing novel attention layers for robust feature aggregation under temporal misalignment. This joint optimization yields a mutually beneficial cycle between synchronization accuracy and tracking accuracy. Extensive experiments demonstrate that our SyncTAP achieves sub-frame synchronization accuracy, significantly outperforming SOTA visual-based synchronization method and establishing a robust new baseline for multi-view tracking under unsynchronized conditions.

---


### 91. [Same Advisory, Different Answer: Encoding Equivalence Failures in OSV Vulnerability Consumers](https://arxiv.org/abs/2612.36260)

**<font color=#1a73e8>作者：</font>** Chaitanya Vilas Garware  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Two layouts of one vulnerability advisory can describe the same affected releases yet lead a dependency auditor to propose different upgrades. This paper studies the effect on a frozen export of 26,952 Python Package Index (PyPI) advisories in the Open Source Vulnerabilities (OSV) format. It derives seven layout rewrites from the OSV schema, executes five of them against three pinned tools, and keeps three outputs apart: advisory membership, extracted fixed versions and upgrade decisions. In OSV-Scanner 2.5.1's offline mode, reordering ranges changed the advisory set for 87 of 41,117 releases from 325 packages, adding 98 release-advisory pairs. pip-audit 2.10.1's optional OSV backend omitted declared fixed versions for 1,907 of 13,685 eligible advisory-package pairs, and regrouping intervals changed nine of 15 controlled decisions from four selected advisories. On the five records tested, uv 0.13.7 kept every declared fixed version; only display order and repetition varied. A separate replay started from the advisory-package pairs with omitted fixes and took one release from each interval with an eligible release. Restoring the omitted versions in every returned advisory changed 1,741 of 5,647 decisions, and restoring them only in the selected advisory gave a different decision from restoring them everywhere in 1,555 of the 5,647. Outside TensorFlow, 385 of 816 skips became proposals for listed, non-yanked final releases. In a control sample whose selected advisory pip-audit parses completely, the full restoration still changed 69 of 511 decisions. The replay measures proposals under a fixed configuration and does not estimate effects on installations.

---


### 92. [ManiOOV: Dual-Sided Manifold Learning for Few-Shot Out-of-Vocabulary Object Detection](https://arxiv.org/abs/2612.36264)

**<font color=#1a73e8>作者：</font>** Chenghao Huang, Binyi Su, Shuai Hao 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Few-shot out-of-vocabulary object detection (FOOV) aims to recognize in-vocabulary (IV) objects with limited annotations while rejecting objects beyond a predefined vocabulary. However, the lack of textual and visual priors for OOV concepts leads to ambiguous IV-OOV boundaries, hindering reliable OOV rejection. To address this challenge, we propose ManiOOV, a dual-sided manifold learning framework, leveraging textual semantic instability and visual finite-time stretching for OOV modeling. Specifically, on the textual side, we develop Hairy-Ball Semantic Mining (HSM), which explores unstable regions of the semantic manifold formed by IV prompt embeddings, synthesizing pseudo-OOV prompts to provide textual representations for concepts beyond the predefined vocabulary. On the visual side, we propose the Finite-Time Stretching (FTS) for OOV Proposal Mining, which constructs attribution-induced gradient-flow fields, quantifies local stretching using the finite-time Lyapunov exponent (FTLE), and selects high-scoring proposals as pseudo-OOV samples. Furthermore, the IV-OOV decision boundary is constructed by the proposed Language-Inspired Manifold Loss (LIM), characterizing a manifold-aware separation within the text prompt distribution. Experiments on the new FOOV benchmark show improved OOV rejection and strong IV recognition across different few-shot settings. Code will be available.

---


### 93. [RwR: Reconstructing High-Resolution Features without Reconstruction Loss](https://arxiv.org/abs/2612.36271)

**<font color=#1a73e8>作者：</font>** MinKyu Lee, Eunseo Koh, Kangmin Seo 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Universal feature upsamplers recover high-resolution (HR) features from arbitrary vision foundation models (VFMs), which is done by aggregating low-resolution (LR) features with a predicted kernel. Here, the kernel alone determines how LR features are aggregated, making it a key component in universal feature upsampling. However, existing methods supervise the kernel only by proxy through an output-level reconstruction. This leaves room for shortcuts such as RGB appearance or spatial proximity. In constrast, we find that a desirable kernel that aggregates LR features by semantic coherence is already available: a kernel directly built from the HR-LR feature affinity. We refer to this as the oracle kernel and show that, oracle kernels already outperform recent state-of-the-art learned feature upsamplers, even without any training. Inspired by this, we propose Reconstruction without Reconstruction loss (RwR), which directly supervises the predicted kernel with oracle kernels. As a result, RwR learns kernels that transfers across VFMs, significantly outperforming prior universal upsamplers; and also favor semantically coherent regions rather than low-level shortcuts.

---


### 94. [Caught, Missed, or Mislabeled? An Audit of Dynamic Chrome Extension Analysis](https://arxiv.org/abs/2612.36273)

**<font color=#1a73e8>作者：</font>** Duong-Tien Tran, Phat T. Tran-Truong, Xuan-Bach Le 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Malicious browser extensions are removed from the Chrome Web Store monthly, and public lists of their identifiers are widely used as ground truth in security research. Because static inspection is hindered by obfuscation and dynamically loaded payloads, executing extensions to observe runtime behaviour can directly expose hidden threats. Yet its empirical boundaries remain unclear; we investigate what dynamic analysis can and cannot detect in removed extensions, and why. We build XtLens, an open dynamic-analysis system for Manifest V3 extensions that runs each sample in an isolated container, stimulates it with targeted sites, authenticated bait pages, and its own UI, attributes network requests and page modifications to their origins, and scores behaviour for review. Evaluating XtLens on 632 real-world extensions (229 labelled malicious from public archives; 403 from the Chrome Web Store) reveals three findings. First, public aggregator lists are noisy ground truth: XtLens flags ~3% of aggregator-labelled extensions, and a two-rater audit shows 19 of 20 sampled misses contain no malicious logic in the analysed version, while no flagged aggregator sample was actual malware. Second, runtime analysis uncovers undisclosed privacy violations in active store extensions, including one (~300,000 users) exfiltrating every visited URL with a persistent identifier beyond its privacy policy, whereas benign flags largely reflect disclosed features such as URL reputation checks. Third, misses stem from coverage blind spots rather than sandbox evasion: closing these gaps raised detection on a fresh sealed set from 9 to 12 of 33 extensions, and from 6 to 9 of 12 with visible malicious code. Collectively, these results indicate [MISSING TEXT] removal rationale, and that behavioural scores are best used to prioritise human review.

---


### 95. [BTS-Flow:Modeling Multimodal Sequences as Heterogeneous Observations of Continuous Latent Dynamics](https://arxiv.org/abs/2612.36274)

**<font color=#1a73e8>作者：</font>** Chunlei Meng, Yiyong Xiao, Pengbin Feng 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Multimodal sequences involve two temporal structures that are often treated as one: the evolution of task-relevant information over time and the modality-dependent grids on which that information is observed. We study a formulation in which temporally evolving multimodal evidence is represented as heterogeneous observations of a shared latent process indexed by chronological time. We instantiate this formulation with Behavioral-Time Semantic Flow (BTS-Flow), a continuous time state estimation model that propagates a latent state between observation events and revises its estimate when new multimodal evidence becomes available. Modality specific observation functions connect the shared latent state to distinct representation spaces, while a decomposition into state related and private components allows modality dependent residual information to remain outside the common dynamics. For acoustic and visual streams, timestamp based local derivatives provide an additional constraint that relates observed representation changes to the pushforward of the latent velocity through the corresponding observation functions. Language remains event valued and enters the latent state only through observation updates. Across CMU-MOSI, CMU-MOSEI, and CH-SIMS-v2, BTS-Flow improves standard predictive metrics over the strongest reported baselines. More importantly, controlled changes to observation schedules and test time temporal sparsification show lower sensitivity to the sampling grid, while held out observation inference and velocity consistency analyses support the temporal behavior implied by the formulation. These results provide empirical evidence that modeling multimodal sequences as heterogeneous observations of continuous latent dynamics is a useful inductive principle for temporally heterogeneous multimodal learning.

---


### 96. [einsum++: An Optimizing Generalized Einsum Compiler](https://arxiv.org/abs/2612.36277)

**<font color=#1a73e8>作者：</font>** Risi Kondor  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> The "einsum" operator, inspired by the Einstein summation convention for tensor contractions, is widely used in machine learning software to express complicated tensor expressions in a compact way. In this paper we describe a generalization of this operator to encompass three more operations that are critical for equivariant neural networks in particular: convolution, sparse gathers and the Clebsch-Gordan product. Combining multiple operations in a single einsum expression permits backend optimizations that can greatly increase performance. We present an einsum compiler called einsum++ that translates such generalized einsum expressions to C++ and CUDA in a large number of alternative ways and selects the fastest variant for the given hardware. einsum++ can be called directly from PyTorch, in which case it functions as a JIT compiler for generalized einsum expressions.

---


### 97. [Rate-Optimal All-Time Wasserstein Generation by Fixed ReLU Recurrences](https://arxiv.org/abs/2612.36284)

**<font color=#1a73e8>作者：</font>** Lei Huang, Lingyou Pang, Tianyu Wang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We determine the worst-case Wasserstein error for a generator that repeatedly applies one fixed ReLU layer to a state initialized from a scalar uniform input. For any Borel law on $[0,1]^k$, a single real bias programs a rational layer of width $4k+29$ to attain $W_p$ error $O_{k,p}((1+t)^{-1/k})$ at every integer time $t\geq 0$ for all finite $p\geq 1$. A matching lower bound holds for the generated laws even if a fixed-width competitor chooses all parameters and a common stopping time anew for each target and budget. At a prescribed order $p$, the optimal worst-case growth exponent of the input Lipschitz constant is $\max\{p,k-1\}/k$. For one program serving all finite orders, a prescribed eventual bound is attainable precisely when it outgrows every polynomial. Through $T$ updates, the construction uses $O_k(T+1)$ bits per register and $O_k(\log^2(2+T))$ fair bits.

---


### 98. [How to Reuse a Representation](https://arxiv.org/abs/2612.36293)

**<font color=#1a73e8>作者：</font>** Bingjun Guo  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We study how a learner can reuse a representation across levels of abstraction. A learner might, for instance, use a summary of its training history to make predictions. But what suffices for prediction may no longer suffice when the learner wants to learn from a new example. Two histories can give the same scores on every query and lead to opposite decisions after the same new example.
To reuse the summary for further learning, the learner needs a way to update it directly. The result should be the same as if it had added the new example to the history and computed the summary again. More generally, we study when an operation at one level of abstraction induces a well-defined operation at another.
For regularized least squares with updates in a fixed subspace, arbitrary real targets and unrestricted queries, scores before and after all possible single updates determine the coarsest partition of histories that preserves every score after every finite sequence of allowed updates. We then fix a simpler state and construct operations on it. A sequence can induce such an operation even when its individual steps cannot. For the normalized eigenvalue gap of a positive definite matrix in dimension at least two, a fixed batch of rank-one updates scaled by the initial trace acts on the gap alone for all such matrices exactly when the total increment is isotropic. In a study of neural features, we show when the order of detector scores suffices for selection and calibration. A change of units can reverse that order while preserving every logit of the original classifier.
We present the ideas through concrete examples and reserve a fuller formulation in the language of category theory for a separate treatment.

---


### 99. [Aligning Rule-Governed Agents and Their Evaluation](https://arxiv.org/abs/2612.36294)

**<font color=#1a73e8>作者：</font>** Pankaj Malhotra, Sankalp Arora, Abhijeet Anand 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> We study rule-governed agents, whose valid behavior depends on domain rules but whose responses may be judged against the wrong standard. An agent may follow the current rule yet fail because its evaluation case, automated evaluator, or human reviewer uses a different version; conversely, an evaluator may accept an invalid response because its criterion omits a required condition. We propose a verification framework that links shared, versioned governing rules to the guidance used across four roles: the agent, evaluation-case author, automated evaluator, and human reviewer. For each response to be evaluated, we record what the agent did and establish what should have governed. We then compare the two from request through response before attributing any resulting finding and deciding what should be revised. For evaluations done across two real-world applications from healthcare and finance domains, we observe that changing only the evaluator expression flipped 24-26% of decisions, while independent recheck redirected 37-43% of automated findings away from the agent. Changing the agent expression also altered generated responses; an unchanged outcome did not establish alignment, and the ordered checks identified where a confirmed agent error first appeared. Together, these observations suggest that valid attribution requires aligned role-specific expressions, an inspectable execution, and recheck of the standard used to judge it.

---


### 100. [FLEX: Online Polygon Exploration on Grids via Flow Matching](https://arxiv.org/abs/2612.36295)

**<font color=#1a73e8>作者：</font>** Piyush Kumar, Volkan Isler  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> The Watchman Route Problem (WRP) asks for the shortest path from which an agent can observe every location in a given environment. In the online version of the problem, the map is unknown in advance. The agent must explore while deciding where to move next from what it has seen so far. It is a fundamental problem in computational geometry and robotics with applications to surveillance and search-and-rescue. A practical heuristic for WRP is frontier-based exploration, which repeatedly steers the agent toward the nearest boundary between seen and unseen parts of the workspace. In recent years, research efforts focused on deep reinforcement learning to improve exploration. In this work, we introduce Flow-based Exploration (FLEX), a generative approach that casts next-move selection as image-space path prediction. Conditioned on the agent's current partial observations, including the known obstacles, the agent's position, and the unexplored region, the rectified flow model (a straight line instance of flow matching) generates a heatmap representing probable exploration paths. FLEX is trained purely by flow matching against near-optimal offline coverage paths. Its supervision target is a discounted trajectory heatmap (comet-tail) that encodes several future steps of the route and direction, rather than only the next cell. Across grid environments with varying sizes and vision ranges, FLEX consistently outperforms both classical heuristics and reinforcement learning baselines. It achieves a mean competitive ratio between 1.12 and 1.30 relative to near-optimal offline coverage paths, compared with 1.25 to 1.40 for the strongest learned baselines.

---


> [!TIP]
> 当前位于：**51-100**（第 2/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | **51-100** | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-287](./part-06.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
