# 📦 其他研究 | 2026年12月01日

> 本类共 **485** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**301-350**（第 7/10 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | **301-350** | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-485](./part-10.md)

---

### 301. [Leveraging Event Cameras for Robust Exposure Correction: A New Real-world Dataset and Method](https://arxiv.org/abs/2611.36875)

**<font color=#1a73e8>作者：</font>** Siru Zhang, Huiyuan Fu, Qinghua Yang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Existing exposure correction datasets, typically captured using conventional low dynamic range sensors, often suffer from irreversible information loss in severely under- or over-exposed regions. This limitation hinders the accuracy and robustness of image reconstruction, particularly in complex real-world scenarios. To address this challenge, we leverage the high dynamic range sensing capability of event cameras to better capture illumination variations under extreme exposure conditions. We introduce REEC, a large-scale, real-world dataset containing 11,100 spatially and temporally aligned event-image pairs, collected using a precisely calibrated, high-resolution hybrid-camera system. The dataset covers a wide range of exposure levels, scene types, and lighting conditions, serving as a resource for event-driven low-level vision research and applications. Building upon this dataset, we propose EvENet, an event-guided exposure correction network that employs exposure-aware cross-modal masks and a similarity-driven fusion strategy with information-theoretic motivation to integrate image and event modalities. Extensive experiments across diverse datasets demonstrate that our method significantly improves detail restoration under challenging lighting conditions, advancing the state of the art in event-guided exposure correction. Our project is available at this https URL.

---


### 302. [TAVO: Target-Aware Source Curation for Budgeted Cross-Center Tumor Segmentation](https://arxiv.org/abs/2611.36876)

**<font color=#1a73e8>作者：</font>** Xiwen Chen, Tong Miao, Yueqi Dong 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Tumor segmentation at a new clinical center often relies on a small labeled target set and a heterogeneous pool of annotated external cases. Because tumor labels are costly and imaging protocols, patient populations, and tumor appearances vary across centers, using all external cases can increase training cost and induce negative transfer. We introduce Target-Aware Valuation Optimization (TAVO), a model-external source-curation framework for budgeted cross-center tumor segmentation. Given a source-case budget \(B\), TAVO adaptively combines target similarity, gradient compatibility, source coverage, and diversity by normalizing heterogeneous criterion scores into a common rank space and learning target- and budget-specific simplex weights from held-out target validation utility. The selected top-\(B\) cases enter standard segmentation training without changing the architecture, loss, or inference. We evaluate TAVO on BraTS 2021 and MAMA-MIA, two multicenter MRI tumor-segmentation benchmarks covering eight held-out target centers or domains, with OfficeHome as a compact cross-task control. At a 150-case source budget, TAVO improves target-averaged Dice over the strongest fixed selector by 1.0 points on BraTS and 1.9 points on MAMA-MIA, and over the strongest budget-matched adaptation baseline by 1.0 and 2.2 points, respectively. These results show that target- and budget-adaptive source curation can be more reliable than fixed selection rules and can outperform Target + Full Source while using substantially fewer external cases during final training. Code is available at this https URL.

---


### 303. [WorldOcc: A Real-Time Occupancy Simulator Towards Closed-Loop Evaluation with Diverse and Learnable Traffic Behaviors](https://arxiv.org/abs/2611.36881)

**<font color=#1a73e8>作者：</font>** Cong Feng, Jiakai Wang, Haozheng Wang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Closed-loop simulation for autonomous driving has garnered widespread attention in recent years, yet, to our knowledge, no occupancy simulator is at once real-time, high-fidelity, long-horizon, and able to exercise diverse, learnable traffic. This shortfall stems largely from the prevailing practice of building occupancy simulators on a learned world model, which entangles scene evolution with the decision making of traffic participants (i.e., actors). We therefore rethink whether an occupancy simulator must rely on a learned world model, and propose WorldOcc, an occupancy simulator that is fast, faithful, and sustained over long rollouts, without a learned world model. At its core is a policy-scene disentangled architecture that models the scene transition and the actor policy independently, so each serves its own end, the transition for fidelity and the policy for diversity and flexibility. For high fidelity over a long horizon, we design an error-bounded rigid-operator transition, Ego Warp-Recenter and Actor Erase-Print, that reconstructs each occupancy state from its same-time recorded reference rather than recursively forecasting voxel labels. For diverse traffic behaviors, we tailor a plug-and-play actor policy network that learns and deploys behaviors, from normal to adversarial, effectively inside the simulator. WorldOcc's ego transition runs at about 1270 FPS on an RTX 4090 GPU with pooled IoU 75.6% over 16 s (the log-replay ceiling is 100%). Beyond simulation, we introduce WorldOcc-Bench, to our knowledge the first closed-loop benchmark for occupancy planners with diverse traffic, benchmarking six recent planner families. WorldOcc not only reveals the vulnerability of occupancy planners under closed-loop conditions with diverse traffic, but also shows potential as an effective post-training environment.

---


### 304. [HINT-AD: Hierarchical and Interpretable Transformer for Speech-Based Alzheimer's Disease Staging and Marker Discovery](https://arxiv.org/abs/2611.36884)

**<font color=#1a73e8>作者：</font>** Yang Han, Jacqueline CK Lam, Victor OK Li 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Speech-based studies of cognitive impairment often distinguish patients from cognitively normal controls. We study cross-sectional staging within mild cognitive impairment (MCI): can a picture description distinguish an early MCI (eMCI) label from a late MCI (lMCI) label at the same assessment? HINT-AD uses marker-specific queries to retrieve acoustic evidence and transcript spans. Four successive stages carry phonological, syntactic, semantic, and cognitive-linguistic evidence forward, so a discourse marker can be interpreted alongside the words and pauses that precede it. We studied 420 English and Mandarin recordings from 218 participants. Because the speech cohorts lack independently adjudicated substages, we transferred labels from the Alzheimer's Disease Neuroimaging Initiative (ADNI) using age, sex, and Mini-Mental State Examination scores. HINT-AD classifies the transferred stage from speech alone. Spanish readings and synthetic Mandarin recordings were used only for training. On real, participant-disjoint holdouts, mean ROC-AUC was 0.77 in each language, compared with 0.67 in English and 0.73 in Mandarin for the strongest speech baselines. For eMCI, average precision was 0.65 and 0.67, respectively, and macro F1 was 0.62 in both. Participant-bootstrap 95% intervals for ROC-AUC were 0.65-0.87 in English and 0.53-0.97 in Mandarin. Masking phonology produced the largest ROC-AUC loss in English, while masking semantics did so in Mandarin. Semantic markers had the strongest positive SHAP attributions in both languages. These findings identify candidate markers of current stage. Their prognostic value requires longitudinal testing against subsequent clinical progression.

---


### 305. [On the Dissociation of Order and Identity in Number Manifold Representations](https://arxiv.org/abs/2611.36889)

**<font color=#1a73e8>作者：</font>** Sai Sumedh R. Hindupur, Thomas Fel, Demba Ba  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Low-dimensional manifolds have been widely observed in neural network representations, even for ordered concepts such as numbers, whose values admit a natural linear ordering. Recent findings on the efficacy of manifold steering and geometric transformations in computation motivate a crystal-like perspective, wherein the manifold constitutes a coherent computational object whose geometry must be respected. However, established findings on the causal efficacy of linear representations challenge this perspective: why are interventions that disregard manifold geometry effective in certain cases? To reconcile these observations, we propose a clay-like perspective on manifold geometry, wherein distinct geometric components of a manifold serve different computational roles: a projection onto a line may support one operation, while the orthogonal component supports another. We demonstrate this in a minimal attention model trained to compute running maxima, a task comprising comparison and identity readout. We show that the norm-minimizing representation for comparison under prescribed margins is a positive rank-one ray, from which a bias-free linear decoder cannot recover multiple identities. We derive sufficient conditions for a functional decomposition into an ordered linear component (the order component) supporting comparison and its orthogonal complement (the readout component) supporting identity readout. The trained model consistently realizes this decomposition, and interventions on the two components selectively steer the corresponding operations. Our findings reconcile the computational utility of linear representations with nonlinear manifold geometry for ordered concepts. More broadly, understanding how models compute with manifolds requires more than characterizing their geometry: it requires identifying the computational roles of their geometric components.

---


### 306. [Optimal recovery from moments and polynomial-time density estimation for Gaussian location mixtures](https://arxiv.org/abs/2611.36890)

**<font color=#1a73e8>作者：</font>** Do Ngoc Tuan, Dao Quang Hiep  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> We study Gaussian location mixtures with a common spherical covariance from two sides: how accurately a Gaussian convolution can be recovered from finitely many moments of its mixing law, and at what cost the mixture can be learned from samples. Under an exponential tail budget of scale $s$, Hermite truncation diverges uniformly for $s>1$. We show that the minimax total variation error of recovery from moments through degree $N$ has exponential base $\sqrt{s/(s+2)}$ whenever the dimension is $o(N)$, and we determine its exact order on the line. For mixtures of $k$ components with arbitrary means and weights, we give an improper learner with sample and arithmetic cost polynomial in the dimension, $k$ and the inverse accuracy, in the real-number model and in the bit model. The best previous bound without separation was quasi-polynomial. The learner combines a cover whose radius depends on the component weight, which gives every cell a leakage profile of constant variance, with a conformal summation of the local Hermite series from low-rank moment estimates.

---


### 307. [Implicit Relation Linking for Question Answering over Knowledge Graph](https://arxiv.org/abs/2611.36897)

**<font color=#1a73e8>作者：</font>** Yao Zhao, Jiacheng Huang, Wei Hu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Relation linking (RL) is a vital module in knowledge-based question answering (KBQA) systems. It aims to link the relations expressed in natural language (NL) to the corresponding ones in knowledge graph (KG). Existing methods mainly rely on the textual similarities between NL and KG to build relation links. Due to the ambiguity of NL and the incompleteness of KG, many relations in NL are implicitly expressed, and may not link to a single relation in KG, which challenges the current methods. In this paper, we propose an implicit RL method called ImRL, which links relation phrases in NL to relation paths in KG. To find proper relation paths, we propose a novel path ranking model that aligns not only textual information in the word embedding space but also structural information in the KG embedding space between relation phrases in NL and relation paths in KG. Besides, we leverage a gated mechanism with attention to inject prior knowledge from external paraphrase dictionaries to address the relation phrases with vague meaning. Our experiments on two benchmark and a newly-created datasets show that ImRL significantly outperforms several state-of-the-art methods, especially for implicit RL.

---


### 308. [JANUS: Permission-Guided Intrusion Detection in Kubernetes via Cross-Modal Association](https://arxiv.org/abs/2611.36899)

**<font color=#1a73e8>作者：</font>** Yongqiang Li, Tao Luo, Guohua Xin 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Kubernetes has become a widely adopted platform for deploying and orchestrating cloud-native applications that support critical services. Workload permissions govern access to Kubernetes resources, but their abuse can expose sensitive information and enable privilege escalation. Static analysis of role-based access control (RBAC) configurations can identify workloads' effective permissions and potential privilege-escalation paths, but cannot establish whether these permissions are exercised at runtime. In contrast, runtime intrusion detection based on system calls or provenance graphs can identify anomalous behavior, but lacks the authorization context needed to interpret such behavior in terms of Kubernetes permissions.
To address these limitations, we propose JANUS, a permission-guided intrusion detection method for Kubernetes that integrates static authorization semantics with runtime behavioral evidence. JANUS first identifies high-risk effective permissions and extracts their authorization subgraphs from Kubernetes configurations, then constructs permission-event training pairs through controlled execution and offline Audit verification. Using these pairs, a cross-modal model learns associations between permission semantics and runtime behavior. The resulting historical permission evidence is incorporated into provenance-graph representations through gated residual fusion, enabling permission-conditioned node-level anomaly detection.
Experimental results show that JANUS achieves an F1 score of 0.3697 and a Matthews correlation coefficient (MCC) of 0.3247 in node-level detection, the latter accounting for all four outcomes of binary classification and complementing F1 under class imbalance. Compared with detection without permission conditioning, JANUS reduces false-positive nodes by approximately 14.3% while maintaining comparable recall.

---


### 309. [AutoPersona: Continuous Personalization Injection for Long-Horizon Tasks](https://arxiv.org/abs/2611.36908)

**<font color=#1a73e8>作者：</font>** Qijia Zhuang, Zihan Shen, Rui Liu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Personal assistant agents increasingly perform long-horizon tasks that require planning and tool use across multiple stages. Personalization is essential for understanding user needs and providing continued assistance. Existing memory systems primarily support the storage, retrieval, and updating of historical information. However, supplying historical context alone does not ensure that relevant preferences remain effective throughout a task chain, while processing memory sequentially before each subtask adds latency. We introduce AutoPersona, a continuous personalization injection framework for long-horizon tasks. AutoPersona organizes task state and user preferences into Workspace Memory and Persona Memory, and separates personalized memory use from general task execution. A main agent plans and executes an ordered task chain, while a dedicated PersonaAgent retrieves relevant memories and converts them into personalized conditions and guidance injected before each subtask. Supervised fine-tuning and reinforcement learning train PersonaAgent to select and summarize task-relevant information. An asynchronous collaboration mechanism prepares guidance for subsequent subtasks while the main agent executes the current one, overlapping memory processing with task execution. Experiments on VitaBench 2.0, Pi-Bench, and Persona2Web show improvements in personalized task accuracy and execution speed.

---


### 310. [Symmetry Slippage in Equivariant ML: Creation, Computation, and Corrections](https://arxiv.org/abs/2611.36912)

**<font color=#1a73e8>作者：</font>** Jacob Hume, Jacob Bamberger, Michael Bronstein  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Symmetry-based inductive biases are prevalent throughout machine learning for science and beyond. Often, the symmetries realized by an architecture differ from those prescribed. This mismatch can occur in two ways: when prescribed symmetries are not realized (under-equivariance) and when non-prescribed symmetries are realized; we call this symmetry slippage. Although famous examples of symmetry slippage abound, a systematic study of its origin, estimation, and corrections has yet to exist. This work aims to initiate such a study. We formulate symmetry slippage in terms of subarchitectural decompositions, and use this framing to identify three common mechanisms by which contemporary techniques can unintentionally create it. These creation mechanisms recover the familiar examples, theoretically ground popular heuristics, and identify symmetry slippage across nine active research areas. While we find that guaranteeing an absence of symmetry slippage is hard in general, we prove conditions under which our decomposition framing is exact. We use this result to exactly compute, for the first time, the realized symmetries of a classical family subsuming e.g. convolutional architectures. Finally, we study grippage encodings (GEs), simple symmetry-correcting features that restore expressivity. We find that GEs improve empirical performance across our nine case studies.

---


### 311. [Aligning Physical Reasoning and Video Generation via Coupled Reinforcement Learning](https://arxiv.org/abs/2611.36916)

**<font color=#1a73e8>作者：</font>** Yanzhe Hu, Xiang Li, Yuzheng Zhang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Image-to-video models can produce visually realistic videos, which, yet, often violate the physical constraints of motion and interactions. This is harmful for the downstream embodied prediction and planning. Recent remedies focus on reasoning-based prompt refinement or post-training of the video generator, which are, arguably, sub-optimal. This paper proposes to jointly optimizing the reasoning and generation parts of the image-to-video models to exhaustively infer physical dynamics and realize them in the generated videos. The resultant CoDance framework accomplish the joint optimization in a unified reinforcement learning procedure, dubbed CoDanceRL. Concretely, CoDanceRL couples the updates of a vision-language reasoner and a flow-based video generator through shared physical feedback, combining Coupled Policy Optimization, Physics-Aware Feedback, and Hierarchical Reward Normalization. As a result, CoDance achieves an IQ-Score of 48.3 on Physics-IQ Verified. On RBench, it achieves an average embodied video generation score of 67.9. For closed-loop action planning with the video model frozen, CoDance achieves an average success rate of 41.5% across two WorldArena tasks. CoDance outperforms all compared models across these evaluations, demonstrating improved physical consistency and the utility for downstream action planning.

---


### 312. [Which State Should Prediction Read? A Mechanistic Analysis of State-Prediction Separation](https://arxiv.org/abs/2611.36917)

**<font color=#1a73e8>作者：</font>** Ryan Kim  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Each hidden state in a decoder-only Transformer does two jobs: it stores context for later tokens and predicts the next token. To trace each job on its own, we give the two jobs separate towers with separate weights. In attention patterns, we find that state heads record the previous token at each position and prediction heads match against that record. Ablating these state heads, we observe that prediction's retrieval weakens more than its other predictions, and restoring one of them after the context is corrupted recovers part of it. Our probes show that state keeps previous-token information through all its layers, while prediction loses it in its later layers. Restricting prediction's reads and lesioning layers, we find that it depends most on later state layers and distant positions. We therefore design Sequential, in which every prediction layer reads the final state. At equal non-embedding parameters and floating-point operations (FLOPs), we show that Sequential beats the Transformer at all four sizes we compare, up to 327M non-embedding parameters: validation loss is lower by 0.042-0.079 nats/token and zero-shot accuracy is higher. Sequential also leads on out-of-domain text at 92M and 327M and, at 92M, keeps its lead across 32K-token documents. Against State-Prediction Separation (SPS), which spends nearly twice the FLOPs per token, Sequential matches or beats it per token at small sizes and beats it at equal training FLOPs.

---


### 313. [Direction-Adaptive Haar Framelets on Graphs](https://arxiv.org/abs/2611.36924)

**<font color=#1a73e8>作者：</font>** Zehua Fang, Xiaosheng Zhuang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Haar framelets on graphs extract local differences at different scales by comparing signals from children of the same parent, but building a tree from edge connectivity alone can assign adjacent nodes with markedly different features to different parents, making these differences hard to capture in the finest-scale high-pass responses. Inspired by how classical directional wavelets analyze local variation in rotated coordinates, we propose direction-adaptive Haar framelets on graphs (DAHF), a framework that changes what Haar compares at each scale by adapting the partition tree. DAHF learns candidate directions from feature differences between adjacent nodes and builds the partition tree level by level, favoring structurally admissible groupings in which feature variation within the parent is concentrated along one direction. Following PEGFAN's Haar construction, the complete transform preserves the input signal's energy and supports exact reconstruction, and its node responses are permutation equivariant when the nodes and partition tree are relabeled together. For two stripe signals on a periodic grid, the fraction of energy entering the finest-scale high-pass band rises from about 43%-47% with PEGFAN using the Paris clustering method built into the authors' example code (Paris-PEGFAN) to 85%-86% with DAHF. Across nine node classification datasets, DAHF achieves an average accuracy of 69.09%, ranking first among the methods compared and exceeding preset Paris-PEGFAN by 0.75 percentage points.

---


### 314. [When 3DGS Meets Narrow Baselines](https://arxiv.org/abs/2611.36925)

**<font color=#1a73e8>作者：</font>** Xiao Zhang, Yulun Guo, Junze Zhu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> 3D Gaussian Splatting (3DGS) achieves high-quality, real-time novel-view synthesis, but narrow baselines cannot satisfy the conditions of standard 3DGS. Even when poses and sparse depth can be recovered from such captures, weak parallax leaves the geometry highly uncertain. Previous depth-regularized methods may treat uncertain estimates as exact targets and guide Gaussians to erroneous geometry. More critically, the camera extents, which can be 1%-0.1% of the scene scale, are used to prune the scenes and collapse reconstructions. Beyond this scale mismatch, absolute near cutoffs ignoring reconstruction scale will blur or alias rendering results. To address these challenges, we propose the Narrow-Baseline 3DGS (NBGS). We first represent the scene scale by the depths instead of camera extents to stop the collapse. Then we model each sparse inverse-depth estimate as a normal distribution, and these distributions guide ray supervision. Finally, the near-side bounds of these distributions determine each camera's near plane to remove blurring and aliasing. Across small motion clips, our framework reaches 32.01 dB PSNR, exceeding the SOTA Mip-Splating by 1.38 dB. On narrow-baseline iPhone clips with LiDAR references, it also attains the highest $\delta_{1.25}$ accuracy (72.5%), exceeding the SOTA Mip-Splating by 1.1%.

---


### 315. [Pick, Don't Push: Emotion-Preserving Face Augmentation via Pre-Generation Noise Selection](https://arxiv.org/abs/2611.36943)

**<font color=#1a73e8>作者：</font>** Haonan Zhang, Hao Yan, Yue Xia 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Rare emotions and subtle expression variations are difficult to collect at scale. Emotion-preserving face augmentation generates multiple emotion-consistent, high-quality, and visually distinct faces from one source image. We find that a frozen conditional generator already produces candidates highly similar to the source emotion representation, and that the effectiveness of a noise vector depends mainly on its interaction with the source. These interactions concentrate in a few directions and are predictable from source representations. We propose Source-Aware Face Augmentation (SAFA), which supervises a noise selector with a complete response matrix to determine source-specific noise sets before generation. Under cross-encoder evaluation, SAFA matches the representation similarity of exhaustive selection with about 6\% of its generations and yields more usable emotion-preserving samples under the same online generation budget. Its samples also improve facial expression recognition with scarce labels by 16.8\% in relative accuracy.

---


### 316. [Evolving Pixel-Based Game Agent: Generalizable Strategy Learning from Open-World Exploration](https://arxiv.org/abs/2611.36945)

**<font color=#1a73e8>作者：</font>** Xinyu Liu, Chenwei Tang, Zizhou Wang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Enabling agents to autonomously master complex, open-ended environments with minimal human preparation is a critical step toward general-purpose agents. However, existing approaches often rely on labor-intensive task-specific priors, e.g., manually annotating interactive elements, predefining action spaces, or engineering rewards and workflows, which become brittle as game rules, units, or UI evolve over time, especially in strategy games with large, dynamic state spaces. To eliminate this dependency, we propose the Evolving Pixel-Based Game Agent (EPGA), a framework that enables autonomous learning in complex, open-ended strategy games directly from raw pixels. EPGA continuously builds and updates its understanding of the game by discovering interactive elements, maintaining contextual and experiential memory, tracking long-horizon game progress, and adaptively refining its action strategy. These capabilities are realized through four synergistic components: structured memory for contextual recall and experience generalization, con- tinual object discovery for identifying novel interactive elements, confidence-guided action updating for balancing exploration and exploitation, and game-process tracking for phase-aware planning over extended horizons. Experiments on two challenging strategy games, i.e., Slay the Spire and Civilization V, demonstrate that EPGA consistently outperforms strong baselines that rely on manually curated task-specific priors, achieving a top in-game score of 109 in Slay the Spire, while maintaining an execution- responsive rate above 98.73%. Moreover, EPGA exhibits robust adaptation to unseen games and sustained learning in non- stationary environments, demonstrating its potential as a scalable paradigm for long-horizon autonomous agents.

---


### 317. [FReSH: Feed-Forward Joint Reconstruction of Scene-Hand from Uncalibrated Sparse Videos](https://arxiv.org/abs/2611.36957)

**<font color=#1a73e8>作者：</font>** Yumeng Liu, Xiao-Xiao Long, Marc Habermann 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reconstructing hand motion and scene geometry from video in a shared world frame provides valuable information about how people perform manipulation tasks in their surroundings. Collecting such 3D data has often relied on dense arrays of calibrated cameras, restricting where recordings can be made and making capture difficult to scale. Sparse-view video from one or a few uncalibrated RGB cameras simplifies capture, but occlusion, depth ambiguity, and unknown camera poses complicate reconstruction in a shared world frame. To address these limitations, we present FReSH, a feed-forward framework that jointly reconstructs hand motion, scene geometry, and camera trajectories from videos captured by a sparse set of uncalibrated cameras. FReSH makes scene geometry and hand articulation mutually informative: bidirectional feature exchange lets global context guide hand reconstruction and fine hand details inform scene estimation. Hand joints serve as anatomical correspondences for fusing evidence across views, supporting hand and camera estimation. In temporal space, a bounded causal memory preserves hand and scene context over time, while learned registration anchors successive reconstructions to a fixed world frame. Extensive experiments on established benchmarks demonstrate that FReSH achieves high-quality reconstruction of both hands and scenes. With uncalibrated multi-view images as input, FReSH even surpasses calibrated methods in hand vertex reconstruction accuracy, while also achieving competitive joint hand--scene reconstruction from sparse, uncalibrated videos.

---


### 318. [What Should EEG Be Aligned To? Brain-Grounded Visual Targets for EEG-to-Image Retrieval](https://arxiv.org/abs/2611.36960)

**<font color=#1a73e8>作者：</font>** Jiahui Chai, Zhenyao Cui, Dongrui Wu  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Decoding images from EEG provides a window into human visual perception. Existing approaches commonly align EEG with features from pretrained vision models. However, these models are optimized for machine-oriented objectives, and their representations may not be optimal targets for EEG decoding. A comparison across eight vision models shows that decodability declines toward the final layers, where the machine-oriented objective acts most directly. Moreover, handcrafted descriptors, including Gabor filters, HOG, and color histograms, surprisingly achieve 76.4% top-1 accuracy in 200-way within-subject retrieval, showing that simple visual properties can support strong EEG decoding. Building on these observations, we propose ReTarget, a dual-branch framework that combines explicit visual priors with EEG-guided visual adaptation. The explicit branch aligns EEG with handcrafted descriptors, while the adaptation branch uses fixed EEG representations as anchors to adapt a deep vision encoder. On THINGS-EEG, ReTarget achieves 94.77% within-subject top-1 accuracy. Further analyses show that the gains from combining the two branches arise from complementary visual targets rather than more models, highlighting the importance of selecting and adapting visual representations for EEG decoding.

---


### 319. [Stitching Well-being: Negotiating Embodied Engagement with an Embroidery Toolkit among Female STEM Students](https://arxiv.org/abs/2611.36961)

**<font color=#1a73e8>作者：</font>** Xinglin Sun, Yifan Yan, Yifan B. Feng 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Embodied interaction and soma-oriented design foreground bodily experience as a source of knowledge and reflection, yet tend to treat engagement as something a design elicits, leaving open how people themselves develop and sustain it. We present an exploratory design study of an Embodied Embroidery Toolkit with 11 female STEM students across two five-day use phases, combining interviews, journals, artifact making, and physiological measures. Participants developed diverse and personally meaningful ways of engaging: negotiating the structure the toolkit offered, using repetitive stitching to steady attention and open space for reflection, materializing bodily experience through somatic anchors, and adapting materials and optional e-textiles to their bodies, identities, and everyday routines. We contribute an account of embodied engagement as situated negotiation, in which people continually configure relationships among attention, bodily experience, materials, and context, and articulate design sensibilities for scaffolding rather than prescribing engagement, supporting diverse attentional possibilities, and enabling appropriation.

---


### 320. [Fingerprints Run in the Family: Open-World Lineage Attribution of Generative Models](https://arxiv.org/abs/2611.36977)

**<font color=#1a73e8>作者：</font>** Tianle Chen, Yuwen Tan, Wenqi Wang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Many new image generators are fine-tuned from a small number of base models. While most image forensics methods focus on whether an image is real or generated, they do not tell us which generator produced it or how it relates to other models. Here we study this problem in an open-world setting: given a set of outputs, can we identify the registered generator or model family that produced them, or detect that they came from an unseen generator? We introduce LineagePrint, which projects frozen forensic features onto a subspace that separates registered generators and averages them into one fingerprint per set. We use outputs processed in the same way as the test set to center the fingerprint and calibrate the threshold for flagging unseen generators. On sets of 8 images, LineagePrint separates 29 unseen models from 12 registered generators with an AUROC of 0.89 across ten processing pipelines. The strongest out-of-distribution baseline reaches 0.82 with the same set averaging and centering. LineagePrint also outperforms the baselines on a second image dataset and on speech across codecs, and the false-alarm rate stays close to the target. Light descendants and weight merges are often attributed to their base model, while heavy style fine-tunes rarely are. Using the distance to a base model's fingerprint, we verify family membership for 25 documented relatives with an AUROC of 0.92. Models with the same architecture can have different fingerprints: Playground v2, trained from scratch on the SDXL architecture, is as far from SDXL as from SD1 and SD2. Changing only the decoder switches the attribution from SD1 to SD2. By contrast, SDXL, FLUX.1, and SD3.5 are still attributed to their original families when they use another family's autoencoder.

---


### 321. [Agree to Disagree: Multimodal Autonomous Negotiation and Calibration for Entity Representation Learning](https://arxiv.org/abs/2611.36986)

**<font color=#1a73e8>作者：</font>** Chenyi Xiong, Yan Zhang, Yueluan Huang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Learning high-quality multimodal entity representations is essential for advancing reasoning tasks such as multimodal knowledge graph completion (MMKGC). However, rigid alignment in existing fusion strategies can bias representations toward a dominant anchor modality, weakening fine-grained complementary cues and propagating noisy signals into relational reasoning. To address these limitations, we propose MANoR, a Multimodal Autonomous Negotiation framework for calibrated Representation learning. MANoR treats modalities as autonomous semantic agents that negotiate before fusion. Specifically, MANoR preserves modality-specific semantics through centroid-guided subspace contraction, which reduces unstable centroid-relative dispersion while retaining entity-level residual semantics. On this stabilized basis, negotiated attention enables selective cross-modal interaction without collapsing modality boundaries. As modalities can still differ in reliability after interaction, uncertainty calibrated fusion estimates dimension-level aleatoric uncertainty and modality-level reliability to compute relation-aware fusion weights. In this way, MANoR couples modality autonomy, selective interaction, and calibrated integration within a unified representation learning framework. Experiments on MKG-W, MKG-Y, TIVA, and KVC16K show that MANoR consistently outperforms strong MMKGC baselines, achieving a relative Hits@1 gain of up to 17.72% on KVC16K. Our code can be found at this https URL.

---


### 322. [Object-Flow Machine Learning: Operation-Level Surrogate Modeling for Self-Driving Laboratories](https://arxiv.org/abs/2611.36987)

**<font color=#1a73e8>作者：</font>** Yusuke Ozaki, Kazunari Kaizu, Koichi Takahashi  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Self-driving laboratories change their experimental protocols as research progresses. A surrogate model must then predict the outcomes of a new protocol from the measurements of earlier protocols. Experimental protocols usually share common operations, and many experiments yield only terminal measurements. Conventional surrogate models treat each protocol as a separate function, so they cannot reuse knowledge at the operation level. In addition, existing surrogate models that use the structure of a process rely on observations of intermediate outputs. We propose Object-Flow Machine Learning (OFML), a framework for operation-level surrogate models that share modules across protocols. OFML represents each protocol as a typed directed acyclic graph whose nodes are operations. OFML composes the modules along the graph to predict the outcomes of a protocol. Each operation type has one module, so protocols that contain the same operation type reuse the same module. OFML learns these shared modules only from terminal measurements. The learned modules enable zero-shot transfer to new protocols and adaptation. Under the assumptions that the surrogate model is correctly specified and that regularity conditions hold, we prove that the posterior mean converges uniformly to the true responses of the target protocols when integrated variance reduction (IVR) selects the observations. In numerical experiments, OFML reduces the zero-shot error and speeds up adaptation compared with a surrogate model that does not share parameters across protocols. Furthermore, with a correctly specified OFML surrogate model, the maximum posterior variance and the maximum error of the posterior mean decrease as IVR adds observations. These results suggest that operations are a useful unit for reusing knowledge across protocols.

---


### 323. [Rattan: Growing Meshes with Structured Discrete Flows](https://arxiv.org/abs/2611.36991)

**<font color=#1a73e8>作者：</font>** Dehao Hao, Kaiyi Zhang, Haohan Weng 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Generative modeling of unstructured meshes requires learning a distribution over vertex sets of varying cardinality and their combinatorial connectivity. Existing approaches typically transform meshes into alternative representations: autoregressive models serialize meshes into sequences, imposing an artificial ordering, while latent diffusion models rely on specialized autoencoders to map discrete mesh structures into continuous latent spaces. In contrast, we introduce \textbf{Rattan}: a unified continuous-time Markov chain (CTMC) framework that generates meshes from scratch through progressive discrete structural transitions. This supports native, parallelizable mesh generation without serialization or learned latents. Specifically, \textbf{Octree Flow} expands an octree across depths to adaptively resolve variable-cardinality vertices, while \textbf{Edge Flow} progressively inserts edges via vertex-centered proposals to establish sparse connectivity. On point-cloud-conditioned benchmarks, Octree Flow and Edge Flow each surpass prior state-of-the-art counterparts, and together Rattan outperforms existing methods by a large margin, including when converting generated dense meshes into compact artistic meshes, while converging up to an order of magnitude faster in training across vertex and connectivity generation. Rattan further generalizes to single-image-to-mesh generation with better geometric and topological quality. More broadly, our formulation offers a general recipe for variable-cardinality structures grown through discrete transitions.

---


### 324. [World-R0: A Unified Representation for World Modeling](https://arxiv.org/abs/2611.37003)

**<font color=#1a73e8>作者：</font>** Yifeng Shi, Mingwei Xing, Xinliang Wang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> World models support video generation, action generation, and 3D scene generation, but these tasks often rely on different visual representations. Existing methods adapt foundation representations separately for each task, hindering a unified, reusable interface and potentially discarding information. We propose World-R0, a general-purpose world representation that supports causal updates and serves as a unified interface across world-modeling tasks. We compare representation adaptation strategies and develop a simple yet effective post-training approach based on asymmetric distillation. A causal encoder is supervised by a bidirectional video teacher with full spatiotemporal context and an image teacher that processes frames independently. It captures temporal dynamics and fine-grained semantics while accessing only current and past frames. Across five frozen-encoder probing tasks, World-R0 achieves performance broadly comparable to bidirectional V-JEPA2.1-L, while supporting causal updates and temporal compression. We also find that generation quality depends on the alignment between the noise schedule and the representation's energy distribution. Based on feature covariance spectra and feature recoverability after noise addition, we propose feature-energy-aware shift modulation to adapt the noise schedule to each representation. Finally, we evaluate World-R0 on three types of world-modeling tasks. For video generation, it obtains gFVD scores of 114.96, 66.07, and 51.51 on UCF101, Diving48, and K600, outperforming V-RAE under matched DiT settings on all three datasets. For action generation, it achieves a 97.75% average success rate on LIBERO. For 3D Gaussian scene generation, it achieves a gFVD of 93.21 on RE10K without explicit camera-pose inputs. These results show that World-R0 supports video, action, and 3D scene generation while retaining its understanding capabilities.

---


### 325. [TOPFlow: Tree-Structured Occupancy Posterior Flow for Mesh Vertex Generation](https://arxiv.org/abs/2611.37005)

**<font color=#1a73e8>作者：</font>** Kaiyi Zhang, Dehao Hao, Haohan Weng 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Accurate mesh vertex generation requires capturing spatial dependencies to preserve geometric detail and coherent local structure. We propose TOPFlow, a Tree-Structured Occupancy Posterior Flow framework for low-poly mesh vertex generation. TOPFlow represents vertex sets as sparse octree occupancy and learns a joint posterior over valid child-cell occupancy patterns. A shared spatial conditional tree uses global shape context and the complete preceding decision history to model dependencies across spatial subregions. Maximizing complete-pattern likelihood provides discrete supervision, while exact computation of the posterior mean drives coarse-to-fine continuous generation. The same posterior supports independent temperature control over occupied-child count and spatial layout at coarse and fine scales. Experiments on Objaverse, Toys4K, and DenseMesh demonstrate improved vertex layouts and final-mesh geometric fidelity. Against an octree flow baseline, TOPFlow reduces density-aware Chamfer distance by 14.2-17.4% and final-mesh Hausdorff distance by 26.0-35.7% on Objaverse and Toys4K, with only a 0.034% increase in vertex-generator parameters. It achieves the best final-mesh Chamfer distance and normal consistency among the evaluated autoregressive and diffusion-based methods across all three datasets.

---


### 326. [Attribute-Aware Crowd Generation](https://arxiv.org/abs/2611.37014)

**<font color=#1a73e8>作者：</font>** JunGyu Lee, Chaemin Hwang, Jisu Shin 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Crowds differ from place to place, and behavior differs from person to person. For example, children often walk with their parents around schools, while phone users tend to pay less attention to their surroundings. Capturing this diversity is essential for realistic crowd simulation. However, since datasets that provide both scene maps and pedestrian attribute annotations remain limited, existing crowd generation models do not explicitly learn attribute-dependent patterns. In this paper, we introduce an attribute-aware crowd generation pipeline. To do this, we first construct a crowd trajectory dataset with world-coordinate trajectories, scene semantic maps, and annotations for pedestrian attributes selected based on social studies. Building on this dataset, we propose a framework that models how attribute distributions vary across scenes and how these attributes form agents' motion patterns. Here, we incorporate two attention mechanisms: a scene cross-attention for predicting attributes from agent origins and scene maps, and an attribute-aware social attention for capturing the relative influence of each neighbor based on both agents' attributes and their relative positions. Extensive experiments demonstrate that our model outperforms baselines on public datasets as well as our attribute-annotated dataset. As an application, robot navigation policies trained on our generated crowds achieve lower collision rates while maintaining comparable success rates. To the best of our knowledge, our pipeline is the first attempt to enable attribute-aware crowd generation.

---


### 327. [A Mutual Information Perspective on Combining Sample-Wise and Feature-Wise Contrastive Learning](https://arxiv.org/abs/2611.37018)

**<font color=#1a73e8>作者：</font>** Mahdi Beitollahi, Mehdi Setayesh, Mohammad Hossein Moslemi 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Contrastive representation learning typically contrasts corresponding samples across two views, as in InfoNCE. However, the mutual information bound of sample-wise InfoNCE is limited by the number of negative samples and does not explicitly discourage redundancy across features. To address these issues, we study sample-wise and feature-wise contrastive learning through a common mutual information formulation to understand how to combine them. Our analysis of the feature axis reveals an additional penalty arising from the dependence and non-exchangeability of feature channels and motivates feature standardization before contrastive matching. The two objectives are complementary: the sample-wise objective distinguishes inputs, while the feature-wise objective promotes informative, non-redundant features. We prove that the mutual information captured along either axis lower-bounds the mutual information between the full embedding matrices, providing a principled basis for combining the two objectives. Our extensive experiments across image representation learning and cross-modal retrieval demonstrate that the combined objective improves over either objective alone and outperforms existing self-supervised learning methods in frozen-representation evaluations.

---


### 328. [AI Disclosure Penalizes Source Authenticity More Than Intended Use](https://arxiv.org/abs/2611.37021)

**<font color=#1a73e8>作者：</font>** Minsu Park, Hyunwoo Kim, Yoonseo Choi 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> AI disclosure policies aim to make the use of AI transparent to users. Research on AI aversion suggests that people often judge AI-labeled content, and especially its author, more negatively on dimensions such as authenticity, but whether this makes them less willing to use the content is unclear. We tested this in two randomized online experiments on advice (N = 1,732). Labeling an answer as AI-generated rather than human-written substantially reduced perceived author authenticity, as in previous work, while perceived information quality and willingness to use the advice changed much less. Intended use was most closely associated with perceived information quality and least with perceived authenticity, so the evaluation most affected by disclosure was the one least associated with use. This pattern held across questions independently rated as more suitable for human or AI advice. These results suggest that negative reactions to AI disclosure do not necessarily lead people to reject AI-generated advice: disclosure mainly changed how people viewed who produced the advice, while intended use was more closely related to the advice's perceived quality.

---


### 329. [Revisit with Evidence: Agentic Video Generation with Spatial Memory](https://arxiv.org/abs/2611.37026)

**<font color=#1a73e8>作者：</font>** Qirui Zhong, Juncheng Wang, Shujun Wang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Camera-controlled video generation should preserve scenes across revisits despite incomplete historical evidence. We introduce Revisit-with-Evidence, an agentic framework that learns to coordinate visual Memory and Geometry tools around a frozen video backbone. An evidence-conditioned planner selects historical references, conditioning strengths, and tool calls using observation support and tool feedback. After imitation initialization, trajectory-level reinforcement learning on real generation rollouts optimizes video quality, task completion, and execution cost; checkpoints enable continued training from additional real interactions. Immutable observations remain distinct from scene estimates and generated hypotheses. A fixed verifier checks revisions against current and fixed initial references, returning feedback for replanning and rollback. Across 160 DL3DV development captures, the trained RL agent reduces LPIPS from 0.3403 to 0.3336 and improves the VBench six-dimension quality subscore by 2.84 points over Fixed-tool Top4 using the same conditioning modules.

---


### 330. [SAGA: A Surgical Agentic Generation Architecture for Perception-in-the-Loop Controllable Video Generation](https://arxiv.org/abs/2611.37029)

**<font color=#1a73e8>作者：</font>** Qirui Zhong, Juncheng Wang, Shujun Wang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recent advances in video generation provide new opportunities for surgical video synthesis, yet controllable surgical video generation remains challenging due to the stochastic nature of generative models and the strict requirements on instrument manipulation and surgical consistency. Existing approaches typically follow an open-loop paradigm, assuming that generated videos faithfully execute the given motion commands, which may lead to visually plausible but uncontrollable surgical motions. In this work, we propose SAGA, a Surgical Agentic Generation Architecture for perception-in-the-loop controllable video generation. SAGA decouples frozen video synthesis from perception-driven control through an agent that coordinates state estimation, verification, refinement, and cross-segment feedback. Goal gating separates motion requirements from structural ranking, while observed outcomes guide subsequent commands without generator training. We further introduce SurgControl-Bench, a benchmark that jointly evaluates responsiveness to trajectory inputs, image-space geometric consistency, and instrument appearance consistency. Experiments across four frozen generator families characterize the effects and trade-offs of search, verification, refinement and feedback. Independent TAPIR evaluation shows lower endpoint error with best-of-six selection across all four hosts, while DINOv2 measurements and geometric diagnostics characterize verification trade-offs and refinement gains on the shared evaluation set.

---


### 331. [CMPF:Cross-modal Progressive Filtering for Referring Remote Sensing Image Segmentation](https://arxiv.org/abs/2611.37033)

**<font color=#1a73e8>作者：</font>** Yan Zhang, LiangKe Gao, RunFeng Luo 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Referring Remote Sensing Image Segmentation (RRSIS) aims to segment specific regions in remote sensing images guided by natural-language referring expressions. Although substantial progress has been made in improving vision-language alignment, multimodal information propagation across scales remains underexplored. Most existing methods independently construct language-aware visual representations at each scale and propagate them in a coarse-to-fine manner, but they do not explicitly distinguish which information should be transferred; consequently, expression-relevant responses and irrelevant activations are transmitted together and progressively accumulated across scales, impairing target localization in cluttered remote sensing scenes. To address this issue, we propose a cross-modality progressive filtering network (CMPF). At each scale, the CMA block aligns the referring expression with the current visual feature; the RF block then produces a referential response map that suppresses the regions inconsistent with the expression, and the filtered feature is injected into the next scale through a complementary gate, where it is aligned and filtered again. As a result, the cross-scale propagation is transformed from a one-off fusion into a progressive align-filter-transfer process. Extensive experiments on three RRSIS benchmarks demonstrate that CMPF achieves state-of-the-art performance. Code is available at this https URL.

---


### 332. [Robust vessel trajectory prediction under long missing gaps](https://arxiv.org/abs/2611.37036)

**<font color=#1a73e8>作者：</font>** Sanha Chang, Heeyoung Kim  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Automatic Identification System (AIS) streams often contain long consecutive missing gaps that break trajectory continuity and complicate vessel trajectory prediction. Existing missing-aware models leave these gaps unfilled, using techniques such as padding or attention masking, but their performance deteriorates as observations become sparse. In contrast, imputation-aware models fill missing gaps and incorporate imputation indicators, alleviating data scarcity but risking error propagation when imputed observations attend to one another across extended gaps. To address these challenges, this study proposes the Dynamic Imputation-Discounting Attention Mask Network (DIDAM-Net) for AIS trajectory prediction. DIDAM-Net learns a soft attention mask from missing-value patterns and contextual information to adaptively down-weight unreliable imputed observations, allowing them to provide auxiliary information without dominating prediction. By preserving trajectory continuity while limiting the influence of imputation errors, DIDAM-Net improves prediction accuracy under consecutive missing gaps. Experiments on real-world AIS data demonstrate that DIDAM-Net consistently reduces prediction errors and maintains robust performance under severe data sparsity and across different imputation schemes.

---


### 333. [ScopeBind: Attributing Edited Images to Registered Watermarked Releases](https://arxiv.org/abs/2611.37040)

**<font color=#1a73e8>作者：</font>** Hailong Wang, Wuzheng Tan, Zixin Zhang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Attributing an edited image to a registered watermarked release faces a central tension: visual retrieval can match an edited image to its archived original even when it never descended from a watermarked release, whereas generative reconstruction often preserves scene content while erasing readable watermark codes. We present ScopeBind, a registered-release attribution framework that recovers exact release identifiers without a candidate claim at inference. ScopeBind combines global and local watermark hypotheses with a conditional original-gallery proposal, then verifies each candidate via a release-specific orthogonal latent decomposition derived from the registered original-release pair. Projecting the query displacement onto the issuance direction measures alignment with the watermarked release, while the orthogonal remainder retains content-consistency evidence that cancels out of endpoint distances. Using the same representation, a constrained manifold-aligned fusion rule strengthens watermark survivability before registration without retraining the codecs. Across natural and generated domains, ScopeBind reaches up to 97.50% and 89.38% exact attribution under strong generative reconstruction, outperforming the strongest public baseline by over 34 percentage points on COCO while keeping transfer and unmarked false acceptances near zero. Cross-editor tests on Stable Diffusion XL and InstructPix2Pix, writer-transfer studies, and gallery scaling to 10,000 originals confirm its robustness and scalability.

---


### 334. [Sudoku: Understanding Spatial Organization of Tissue by Learning to Generate](https://arxiv.org/abs/2611.37044)

**<font color=#1a73e8>作者：</font>** Mo Chen, Junjie Pang, Adi Lin 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Tissue function emerges from the spatial organization of cells across multiple scales. Local interactions shape the state of each cell, and their collective effects give rise to multicellular structures. Spatial transcriptomics (ST) now profiles millions of cells at known coordinates, making it possible to learn this organization from data. Most existing pre-training methods, however, focus on masked reconstruction at fixed masking rates to learn representations. Others generate cells autoregressively along an order that tissue does not have. Here we present SUDOKU, a spatial foundation model that learns tissue organization through spatial discrete denoising. SUDOKU represents cell states with a hierarchical vocabulary, and learns the distribution of hidden cell states given spatial context across a full masking range. This conditional formulation captures dependencies from local cellular interactions to coherent multicellular configurations without imposing a predefined order, and naturally unifies representation and generation as two inference regimes under full and partial observation. Pre-trained on a rigorously quality-controlled corpus of 49 million cells from 12 organs across human and mouse, SUDOKU outperforms existing pre-trained models and specialized methods on niche retrieval, multi-scale clustering, spatial generation and immune-recruitment prediction, taking a step toward a virtual tissue model built from ST data.

---


### 335. [EmbodiedMonitor: Can Embodied Agents Reliably Assess Their Own Performance?](https://arxiv.org/abs/2611.37053)

**<font color=#1a73e8>作者：</font>** Xueyuan Yang, Yuxi Wang, Ruizhe Chen 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Appropriate trust in human-robot collaboration depends on embodied agents' ability to assess their own performance accurately and communicate uncertainty reliably. The dynamic nature of embodied tasks and the uncertainty of execution outcomes require self-assessment throughout the entire execution process: agents must continually judge current progress, recognize the effects of individual actions, and update their expectations of the final outcome accordingly. We introduce EmbodiedMonitor, a benchmark for self-monitoring before, during, and after task execution. The benchmark spans 39 high-fidelity indoor scenes, 152 object categories, and 41,321 task instances across four levels, incorporating controlled perturbations such as action failures and state disruptions. Along the same execution trajectory, the benchmark precisely aligns four core types of self-assessment across the pre-execution, online, and post-execution stages (current-progress judgments, process-change judgments, final-outcome forecasts, and post-execution retrospective assessments) with the underlying environmental ground truth, jointly evaluating judgment accuracy and confidence calibration. Closed-loop evaluation of eight widely used multimodal models reveals that, while current frontier models exhibit some self-assessment capabilities, progress overestimation, overconfidence, false progress reports, and missed regressions remain widespread. These findings indicate that current models cannot yet support reliable trust calibration in human-robot collaboration. EmbodiedMonitor provides a standardized benchmark and empirical evidence for systematically diagnosing the reliability limits of embodied self-assessment and advancing reliable self-monitoring methods.

---


### 336. [CLEAR: A Causal, Lightweight, and Explainable Artifact Removal Framework for Wearable ECG Monitoring](https://arxiv.org/abs/2611.37055)

**<font color=#1a73e8>作者：</font>** Bowen Li, Yu Lu, Qingrui Deng 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Wearable electrocardiogram (ECG) monitoring requires artifact removal that preserves morphology, avoids future samples, and exposes model intervention. We propose CLEAR, a causal 28,330-parameter framework combining four dilated temporal convolutions with a unidirectional gated recurrent unit. It jointly estimates residual noise, pointwise masks, three-state quality, noise context, and global artifacts, supporting waveform recovery and quality-guided pass, denoise, or discard decisions. Evaluation enforces patient-disjoint partitions and temporal noise separation, uses fixed test inputs across three seeds, and examines zero-fine-tuning transfer to three external databases. CLEAR achieved root-mean-square error of 0.3799 +/- 0.0008, signal-to-noise-ratio improvement of 8.46 +/- 0.03 dB, R-peak F1 of 0.9636 +/- 0.0006, and pointwise mask F1 of 0.8573 +/- 0.0056 on the fixed test, with external R-peak F1 ranging from 0.9565 to 0.9852 across three databases. Adapting only the 291-parameter quality head to human annotations raised quality macro F1 from 0.2444 to 0.8176 without changing denoising weights. A larger bidirectional comparator and a similarly compact U-Net achieved lower reconstruction error, while a power-line stress test exposed a failure mode. CLEAR provides an auditable balance among reconstruction, explanation, quality control, and resource constraints rather than claiming universally superior denoising accuracy.

---


### 337. [An Account of Guardrail Validation via Conformal Prediction: What Works, What Does Not](https://arxiv.org/abs/2611.37059)

**<font color=#1a73e8>作者：</font>** Sherwin Varghese, Alessio Lomuscio  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> A guardrail classifier can be certified against a threat model measured from an attacker one can run, using a split-conformal radius, and scored by certified harmful coverage (CHC): of the harmful prompts the guard already fires on, the fraction it also certifies, at a fixed $5\%$ benign false-positive rate. On a public toxicity guard this reaches $0.374$, and we ask what the missing $0.626$ consists of. With an oracle difficulty estimate inside the radius, the certified set is exactly the set of prompts no sampled edit evades, so every fired prompt is certified, lost to the attacker, or lost to a loose difficulty estimate; a few certified prompts ($2.4\%$ at most) are evaded anyway, which is the conformal error budget. On two BERT-family toxicity guards the loose share is $1.4$ to $3.4$ times the attacker's. Measuring the difficulty with $8$ of the attacker's $32$ sampled edits raises CHC from $0.372$ to $0.455$ on the same $24$ remaining edits (paired difference $0.083$, $95\%$ CI $[0.019, 0.146]$, positive on all four seeds), recovering about a fifth of the loose share. When the guard changes, a certificate shared by every head in a feature space is valid and vacuous, since its radius equals the worst head's score. A certificate for a neighbourhood of the current head survives a change of loss and keeps little after retraining on resampled data. Certifying the maximum of several guards needs no union bound; it matches the depth a deployer would pick and adds nothing across re-fits of one head.

---


### 338. [AETHER: An Autonomous-driving Evaluation Testbed with High-fidelity Environment Reconstruction](https://arxiv.org/abs/2611.37062)

**<font color=#1a73e8>作者：</font>** Siying Li, Yujia Zhao, Yuanbiao Cao 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Closed-loop evaluation of end-to-end driving requires sensor observations that remain faithful once the policy departs from the recorded trajectory, and road users that respond to the ego rather than replay the log. We present AETHER, a testbed that turns real driving logs into interactive Gaussian environments for camera-LiDAR closed-loop evaluation of off-the-shelf end-to-end planners. AETHER renders both sensors from shared Gaussian geometry, restores novel views with a learned restorer, and flags each step by whether perception fidelity is preserved at the current deviation from the log. Vehicles move on a route-anchored ground with consistent attitude, while pedestrians and riders are driven by an online model that couples crossing intent, root motion, full-body pose, and ground contact. Across nuScenes and PandaSet with four representative planners, AETHER sustains high-fidelity camera and LiDAR observations under policy-induced viewpoint shifts, outperforming existing view restoration and matching dedicated LiDAR reconstruction at a fraction of its training cost, while its pedestrians and riders are behaviorally realistic and physically consistent. Our closed-loop study further reveals that replaying logged traffic inflates collision rates while under-counting collisions caused by the ego itself. Code is available at this https URL.

---


### 339. [MFilter: Pair-Conditioned Keypoint Matchability for Lightweight Sparse Matching](https://arxiv.org/abs/2611.37076)

**<font color=#1a73e8>作者：</font>** Xinpeng Zhu, Zhixiong Zhang, Wentao Cheng  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Lightweight sparse matching produces compact correspondences for geometric estimation, but descriptor similarity and per-image detector confidence do not fully capture reliability for a particular image pair. We introduce MFilter, a pair-conditioned keypoint matchability filter for a fixed sparse candidate set. A shared head predicts keypoint-side scores and symmetrically fuses them with descriptor similarity before ranking and selection, leaving feature extraction, MNN matching, and geometric estimation unchanged. Controlled XFeat experiments show a modest aggregate pose-AUC gain over similarity filtering at the same retention ratio. Additional experiments retrain the same formulation on SuperPoint, ALIKED, and DISK: retained-set inlier ratios improve, while pose gains depend on the backbone and strong handcrafted controls remain competitive. Sequence-disjoint HPatches retraining improves correspondence statistics, while homography-AUC changes remain small and mixed. The small scoring head adds modest measured latency, while the full pairwise-similarity workspace remains a memory limitation. These results support a compact reliability module while highlighting a distinction between correspondence quality and downstream geometric utility.

---


### 340. [Mining Natural Language Internet Data for Causality](https://arxiv.org/abs/2611.37077)

**<font color=#1a73e8>作者：</font>** Tim Hagen, Liesbeth Allein, Martin Potthast  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Observational data alone often cannot distinguish between competing causal structures. Background knowledge can help constrain causal discovery and inform the formulation and evaluation of causal hypotheses. Much of this knowledge, however, is expressed in natural language, where causal relationships are reported as claims rather than established facts. Such claims may be incomplete, conflicting, and expressed at different levels of specificity. We introduce a large-scale hierarchical graph of causal claims that makes this information accessible without imposing a single causal model. We propose a modular pipeline for constructing the graph from 807335 submission titles from Reddit's r/science community. The pipeline extracts causal claims and counterclaims, canonicalizes event descriptions into self-contained representations, and organizes related events hierarchically at different levels of abstraction. Each claim retains its textual provenance, allowing assertions to be traced to their sources. The resulting graph contains 198641 causal and countercausal relationships across scientific domains. We evaluate the quality of extraction, canonicalization, and hierarchical organization. By making reported causal relationships retrievable and comparable while preserving disagreement and provenance, the graph provides a basis for acquiring candidate background knowledge, investigating competing causal hypotheses, and developing methods for reasoning over incomplete or conflicting causal information.

---


### 341. [Explainable AI for Olympic Medal Prediction: A Two-Level Framework for Temporal Generalization and Sport-Specific Advantage](https://arxiv.org/abs/2611.37081)

**<font color=#1a73e8>作者：</font>** Yawen Lai, Jing Wei, Yong Zhou  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Olympic medal prediction requires not only accurate forecasting but also an understanding of how national capacity is translated into sport-specific success. We propose a temporally validated and explainable two-level framework linking national medal capacity with sport-specific advantage. Module A models national medal attainment and conditional medal accumulation, while Module B extends the analysis to NOC--Games--Sport outcomes using sport-specific participation, resource allocation, and competitive history. Models are selected under expanding-window validation and evaluated on the withheld Paris 2024 Games. The national classifier achieves AP=0.9464, and the complete two-stage system attains an end-to-end RMSE of 2.659 medals, reducing RMSE by 18.3% relative to previous-Games persistence. At the sport level, AP improves from 0.5172 to 0.7809 relative to previous-Games persistence. SHAP analysis shows that delegation characteristics are particularly informative for medal attainment, historical competitive capacity for medal accumulation, and sport-specific allocation and history for sport-level success. Nonlinear responses further reveal multi-level capacity thresholds in GDP, delegation size, and sport-specific participation. $k$-means country profiling combined with profile-centered SHAP analysis shows that higher- and intermediate-capacity profiles exhibit distinct relative advantages across sports. The framework provides an interpretable basis for benchmarking national sporting capacity and understanding how resources are converted into competitive advantage.

---


### 342. [UniFoS: Unifying 3D Foundation Priors with Stereo Geometry for Real-Time Human Gaussian Splatting](https://arxiv.org/abs/2611.37087)

**<font color=#1a73e8>作者：</font>** Shunyuan Zheng, Boyao Zhou, Chenyang Wang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Human novel view synthesis places coupled demands on geometric fidelity, cross-view consistency, and rendering efficiency. Feed-forward Gaussian Splatting has shown strong potential for this task by avoiding per-scene optimization, yet existing stereo-based methods rely heavily on accurate camera calibration and often degrade in occluded or weakly textured regions. As a recent breakthrough, 3D foundation models provide strong global geometric priors and support pose-free reconstruction. However, the predicted depths typically lack fine details and cross-view consistency, while the predicted cameras violate strict epipolar alignment. In this paper, we propose UniFoS, a feed-forward framework that unifies 3D foundation priors with stereo geometry for real-time human Gaussian Splatting at 2K resolution under both calibrated and uncalibrated settings. UniFoS first leverages a frozen 3D foundation model to obtain coarse depths and camera predictions, optionally conditioned on input camera poses. A lightweight iterative depth refinement module then complements the foundation initialization with explicit stereo constraints, converting globally plausible but overly smooth predictions into detail-preserving and view-consistent geometry. For the uncalibrated setting, we further propose a camera self-correction strategy to improve epipolar consistency without ground-truth camera supervision. Finally, a lightweight high-resolution Gaussian rendering module predicts pixel-aligned Gaussian maps for photorealistic rendering. Extensive experiments on synthetic and real-world upper-body human data demonstrate the leading performance of UniFoS on both camera settings. We develop an immersive display system to further validate the potential of UniFoS in human novel view synthesis applications, achieving 30 FPS and 15 FPS rendering at 2K resolution in calibrated and uncalibrated settings, respectively.

---


### 343. [FantasyEvo: Self-Evolving Harnesses for Physically Faithful Video Generation](https://arxiv.org/abs/2611.37090)

**<font color=#1a73e8>作者：</font>** Mingju Gao, Zhaoxu Sun, Fan Jiang 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video diffusion models (VDMs) generate visually convincing footage but routinely violate physical laws. Pairing them with reasoning agents that rewrite the prompt seems a natural fix, but existing physics-aware agents gain little: across three VDMs and two benchmarks, the best of them exceeds a hand-written rewriting template by at most 4.6 points and falls below it in three of six settings. We argue that what is missing is not more test-time reasoning but better communication with the VDM: the same agent produces markedly different videos depending on how it writes the prompt, and what works for one VDM need not work for another. Therefore, we propose FantasyEvo, which learns a model-specific communication policy through iterative self-improvement: a judge agent scores generated videos against physical criteria, an evolution agent revises the policy based on which criteria failed and how the prompt conveyed them, and only revisions that improve held-out performance are kept. At test time, the frozen policy adds a single prompt-writing step per task, with one VDM call and no feedback loop. On Physics-IQ and StEvo across three VDMs, FantasyEvo outperforms raw prompting by 8.5 and 24.7 points on average, surpassing prior agent-based methods by 3.4 and 13.3 points.

---


### 344. [IRadiDINO: Radiometric Variation-Aware Domain Generalization for Aerial Thermal Infrared Vehicle Detection](https://arxiv.org/abs/2611.37092)

**<font color=#1a73e8>作者：</font>** Mengjie Cao, Bingwei Hui, Zhongzhen Sun 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Cross-dataset UAV-borne thermal infrared vehicle detection suffers from radiometric shifts and complex background interference, which alter vehicle responses and create false local features, degrading detection. While vision foundation models offer transferable semantic representations, source-domain adaptation often still relies on specific radiometric appearances. We propose IRadiDINO, a DINOv3-based single-source domain generalization framework. First, Radiometric Intervention for Low-Rank Semantic Adaptation (RI-LoRA) constructs multiple radiometric states via symmetric attenuation/amplification of low-frequency amplitudes, exposing shared low-rank parameters to varying conditions to reduce reliance on source-specific statistics. Second, the Semantic-Anchored Ordinal Relation Spatial Prior (SAOR) encodes signed radiometric ordinal relations, feature differences, and semantic anchors to distinguish vehicles from complex backgrounds. Experiments on four public datasets (DroneVehicle, ESCVehicle, M3OT, HIT-UAV) and our VIVID dataset (2,000 images) demonstrate effectiveness. In bidirectional cross-domain detection with DroneVehicle and ESCVehicle as sources, it achieves mean OOD AP50/F1 scores of 59.00%/66.21% and 72.35%/78.94%, respectively. Using DroneVehicle as the source, it achieves 59.89% Point-AP on ESCVehicle, surpassing the strongest baseline by 25.59 percentage points. With a DINOv2-L/14 backbone, it outperforms Bridge in mean OOD AP50 and F1, proving gains exceed mere backbone upgrades. Results show IRadiDINO effectively accommodates radiometric variations and background interference, providing a robust solution for cross-dataset thermal infrared vehicle detection.

---


### 345. [Simple Flow Gradient: Fine-Tuning Flow Policies with the Direct Q-Gradient](https://arxiv.org/abs/2611.37096)

**<font color=#1a73e8>作者：</font>** Jiahong Tang, Jiaju He, Zhiyuan Yang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Generative policies trained by imitation rarely reach the reliability that deployment demands, and reinforcement learning (RL) offers a way to improve them through feedback from their own interactions. Off-policy methods reuse past experience for sample efficiency, but applying them to a generative policy raises two concerns identified by prior work: backpropagating the critic's gradient through the sampling chain may be unstable, and an update without an anchor to the data may exploit errors in the critic's value estimates. This work examines whether the direct Q-gradient, the most elementary such update, can fine-tune a pretrained generative policy without an anchor. Analyzing direct Q-gradient updates on a one-step flow policy, we find that a single sufficiently large update can erase pretrained competence. This motivates bounding the action space change of each episode's update while allowing continued adaptation beyond the pretrained policy. Simple Flow Gradient (SFG) applies this bound by projection to a pretrained flow policy updated with the direct Q-gradient; the bound is its only addition to the actor-critic recipe, which keeps no anchor term, distillation stage, or auxiliary network. Starting from converged behavior cloning policies under matched interaction budgets, SFG reaches a mean task completion score of 0.98 on seven manipulation tasks from Robomimic and Franka-Kitchen, and a score of 0.8 more than twice as fast as the fastest baseline. Additional experiments show that SFG also applies to multi-step flow policies. Code is available at this https URL.

---


### 346. [FedRCA: Rank-Conjugate Adaptation for Heterogeneous-Rank Federated LoRA](https://arxiv.org/abs/2611.37101)

**<font color=#1a73e8>作者：</font>** Yiming Chen, Zheng Jiang, Lifeng Sun  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Federated low-rank adaptation enables practical fine-tuning of large models without sharing private data or communicating full model updates. In real deployments, clients may be assigned different LoRA ranks, but existing heterogeneous-rank methods largely treat this variation as a tensor-shape problem. Their rank-specific projections or reconstructions can quietly break a premise of federated averaging: clients should begin each round from the same effective function. Different ranks may instead induce different starting functions and incomparable adaptation coordinates, entangling rank artifacts and leading to uncontrolled parameter updates. We therefore propose FedRCA, a rank-conjugate adaptation protocol that restores a common function-space origin while preserving each client's assigned rank. A fixed spectral atom bank provides deterministic nested coordinates for heterogeneous clients. {For each client, we initialize the rank-specific LoRA adapter from its spectral anchor and subtract the same anchor from the frozen base, so their sum preserves the shared effective model before local training. After training, the server averages the clients' effective-weight displacements from this common origin and broadcasts a compressed low-rank update for merging.} The method requires no additional local training pass, leaves client ranks and uplink shapes unchanged, {and controls the downlink payload through low-rank compression}. Experiments across multiple models and datasets, data partitions, and heterogeneous-rank profiles demonstrate that FedRCA yields consistent gains over strong federated LoRA baselines.

---


### 347. [Events as Roots: Error-Controlled Continuous-Time Event Simulation in Gaussian Driving Scenes](https://arxiv.org/abs/2611.37103)

**<font color=#1a73e8>作者：</font>** Siying Li, Yuhang Chen, An Xie 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Compared with frame cameras, event cameras offer higher temporal resolution and a wider dynamic range for autonomous driving, yet acquiring and annotating real event data remains costly. Existing simulators typically estimate event times from discrete brightness samples, tying timing accuracy to sampling density while incurring substantial rendering costs and errors at occlusion boundaries. We present EvRoot, a continuous-time event simulator for driving scenes represented by 3D Gaussians that formulates event generation as root finding for the brightness-threshold equation under explicit error control. An analytic tangent renderer computes log brightness and its temporal derivative in a single pass. An embedded Hermite controller adaptively refines time intervals until coarse and refined interpolants agree on the number, polarity, and timing of threshold crossings within a prescribed time tolerance. Visibility-aware bracketing localizes events at occlusion boundaries, while sparse tile scheduling restricts rendering to regions requiring refinement. On synthetic driving benchmarks, EvRoot achieves timing accuracy comparable to 64 kHz frame-driven simulation using approximately 1/100 of the rendering cost and running 5x faster. Evaluations on real recordings demonstrate improved event fidelity, while optical-flow networks trained on our simulated events perform comparably to those trained on real events. Code is available at this https URL.

---


### 348. [KwaiSQL: Preference-Optimized Selection for Enhanced Text-to-SQL Generation](https://arxiv.org/abs/2611.37106)

**<font color=#1a73e8>作者：</font>** Danyang Zhao, Wenbo Zhang, Yan Li 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Text-to-SQL systems increasingly combine candidate generation with query selection. When these two roles share a model, can learning to select better queries also improve generation? Both tasks require judging how faithfully SQL operations express a natural-language question, making candidate comparison a potential source of supervision for generation. We investigate this connection by training a shared model for SQL generation and selection. Starting from a tool-using generator trained with execution rewards, we apply preference learning to candidate selection and use the resulting checkpoint for both roles. We analyze how selection updates can benefit generation through shared parameters and evaluate the generated candidate pools before selection, using the same tools and sampling settings. On BIRD Dev, selection preference training raises generation-only pass@16 from 81.79% to 82.83%, increasing the coverage of questions with at least one correct candidate. The resulting model achieves 74.67% execution accuracy when used for both generation and selection. These findings show that learning to compare SQL candidates provides a training signal that improves candidate generation and raises the ceiling for final query this http URL model is publicly available at this https URL.

---


### 349. [Bottleneck strata for bounds on probabilities of causation from combined experimental and observational data](https://arxiv.org/abs/2611.37116)

**<font color=#1a73e8>作者：</font>** Marek Deja  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Probabilities of causation, such as the probability that a treatment was necessary and sufficient for an outcome, are partially identified when experimental and observational data are combined, and pre-treatment covariates narrow the bounds when every stratum holds enough units of every design arm. The method learns a few strata with the information bottleneck, whose relevance variable is the outcome augmented with the design arm and the received treatment in a two-stage randomized preference design. Every stratifier that depends on pre-treatment covariates gives valid bounds, and a coarser stratifier gives bounds at least as wide. The width lost by a stratifier equals an expected gap between binding terms, the narrowest bounds of K strata follow from a finite search over pairs of terms, and the width lost is at most a constant times the square root of the conditional mutual information that the bottleneck minimizes. Binding terms selected on one fold and evaluated on the other give intervals without the drift of estimated maxima and minima. In a simulation study the population bounds contain the true probabilities in all 120,000 stratifier-replicate combinations. With three latent profiles the bottleneck strata attain 80% to 85% of the narrowing available from the full covariates at 1,500 units, also under a covariate structure that defeats outcome-blind clustering, and Euclidean clustering of the same fitted distributions gives the same widths. Intervals with selected terms cover each end of the identified set in 93.0% to 100% of the replicates, against 78.5% to 100% for plug-in intervals.

---


### 350. [HABI-12K: A Synthetic Indoor World Dataset](https://arxiv.org/abs/2611.37118)

**<font color=#1a73e8>作者：</font>** Sibo Wu, Xiaoqian Liang, Zidu Wang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We introduce HABI-12K, a large-scale synthetic dataset for scene-level 3D learning, comprising 12,081 indoor scenes across 15 major categories and 75 minor categories. The collection covers residential, commercial, and public spaces drawn from professionally authored interiors. To consolidate these environments, we convert scenes from heterogeneous sources, including 3ds Max and Unity, into a common Blender format, enabling consistent scene processing, rendering, and geometric annotation. An agent-in-the-loop pipeline supports scene-specific repairs, camera trajectory planning, and deterministic quality checks. Along continuous camera trajectories, we render 2.16 million path-traced panoramas paired with metric ray depth, world-space shading normals, and exact camera poses. Full-sphere observations allow perspective views with different orientations and fields of view to be sampled at the same camera positions without additional rendering, supporting flexible input configurations across tasks. We further introduce HABI-BENCH, which evaluates geometry models and view synthesis models on 117 test scenes, measuring camera estimation, depth prediction, and novel view synthesis across scene groups and input-view budgets. The dataset is available in this https URL.

---


> [!TIP]
> 当前位于：**301-350**（第 7/10 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | **301-350** | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-485](./part-10.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
