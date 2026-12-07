# 📦 其他研究 | 2026年12月08日

> 本类共 **264** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**101-150**（第 3/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | **101-150** | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-264](./part-06.md)

---

### 101. [NovaRank: A Cross-Attention Model for Zero-Shot Disease-Gene Prioritization](https://arxiv.org/abs/2612.06905)

**<font color=#1a73e8>作者：</font>** Chathura J. Gamage, Asela Hevapathige, Yu Xia 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Prioritizing candidate genes is an important step in identifying disease-causing genes. While existing machine learning methods effectively learn disease-specific patterns, they require known disease genes and are trained per disease. Consequently, such methods fail on new or under-investigated diseases that lack this data. We therefore study zero-shot disease-gene prioritization, ranking genes for diseases the trained model has never encountered. NovaRank uses a disease-conditioned cross-attention model trained with a set-level contrastive objective on positive-unlabeled data. During training on well-studied diseases, the model learns to map a disease's clinical nature to the general mechanisms of genes. At inference, given only a short clinical description of a new disease, the model performs disease-specific prioritization. Evaluated over ten repeated holdouts, our model leads all methods whose zero-shot status is verifiable on whole-list AUPRC and on the Recall@100 shortlist, and the top $1\%$ of its ranking is $16.7\times$ enriched for known disease-associated genes on diseases the model has never seen, and $24.5\times$ on diseases it has. Permutation and cross-disease specificity controls confirm the shortlists are disease-specific, and Gene Ontology enrichment shows they are aligned with disease-appropriate biology.

---


### 102. [Revisiting the Dimension Dependence of Zeroth-Order Optimization under Hessian Trace-Norm Conditions](https://arxiv.org/abs/2612.06907)

**<font color=#1a73e8>作者：</font>** Shunta Akiyama  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Zeroth-order (ZO) optimization is broadly applied to high-dimensional problems where gradients are unavailable or costly, yet classical theory predicts rates that scale with the ambient dimension. Recent work replaces the dimension with a spectral quantity of the Hessian but assumes a fixed Hessian or a curvature envelope on a neighborhood or on the whole space. We show that, for the standard two-point Gaussian estimator, a pointwise Hessian trace-norm condition suffices: the sum of the absolute Hessian eigenvalues is bounded by a constant $H$ at every point. Under this condition, we prove convergence to first-order stationary points at rate $\mathcal{O}(H/T)$ for general non-convex objectives and, under the Polyak--Łojasiewicz (PL) condition with constant $\mu$, linear convergence with contraction factor $1-\Theta(\mu/H)$. Both guarantees hold up to explicit error terms for finite-difference bias and oracle noise. A ``Twisted Valley'' function whose principal curvature direction tilts toward each of $d-2$ coordinate axes in turn satisfies the condition with constants independent of the dimension, whereas the envelope analyses of prior work pay a factor of the dimension on it, in the trace of the envelope or in the step size. On the Twisted Valley, the Gaussian estimator reduces the optimality gap at similar rates across dimensions. In forward-only adaptation of a CNN and a Vision Transformer, its training loss after $4000$ queries varies little with the trainable dimension.

---


### 103. [Surrogate Loss Gradient Descent in Variational Inequalities with Linear Approximation](https://arxiv.org/abs/2612.06909)

**<font color=#1a73e8>作者：</font>** Ryan D'Orazio, Sadhana Anand, Ioannis Mitliagkas 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Surrogate losses to approximate principled updates in prediction space have been instrumental to the success of scaling function approximation in reinforcement learning. These methods approximate prediction space updates with an optimization inner-loop that takes a fixed number of gradient steps on a surrogate loss. Despite their prevalence, existing theory and practice are disconnected with respect to the number of gradient steps. In this paper, we focus on the linear approximation case to derive sharp guarantees with a finite number of gradient steps on a surrogate loss. It provides a new unified approach that naturally connects the mean-path analysis of TD and LSPE, which correspond to both extremes from one step to an infinite number of inner steps, and have been previously analysed with different techniques. Our analysis, however, gives precise insight into the compute-optimal number of gradient steps $k^\star$, which in practice is often larger than 1 but far from $k=+\infty$. We formally show how $k^\star$ depends on problem-specific parameters such as condition numbers in prediction and feature spaces, as well as the constant cost of setting up the surrogate loss, and show that choosing such $k^\star$ improves overall complexity.

---


### 104. [What Are We Actually Measuring? A Harness Sensitivity Audit (HSA) for Agent Benchmarks](https://arxiv.org/abs/2612.06911)

**<font color=#1a73e8>作者：</font>** Rohith Nama, Sai Muralidhar Jayanti, Mohammad Rostami 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Agents are judged by one task success rate (TSR) under one harness, the scaffold that sits around a model in an agent. Harnesses differ across deployments, and some choices decide whether answers rest on observed data and whether failed calls are retried. We propose the Harness Sensitivity Audit (HSA), a reusable protocol that changes one harness setting at a time (19 changes in seven categories) and reads the TSR alongside four behaviours: the tools the agent calls (route), whether its values come from data it saw (grounding), whether it re-checks failures (verification) and whether it gets missing data back (recovery). A change counts only if it moves the TSR beyond reruns of the unchanged harness. We run HSA on SOP-Bench across 11 models from five families and find that effect sizes differ by model. Listed after the real tools, thirty look-alike tools lower the TSR by up to 9pp (24pp when shuffled in), yet one model calls them in 40% of runs without TSR loss. Agents fill fields they cannot know in 94-100% of runs. Agents say an empty tool result lacks data yet answer; an explicit error makes every model on SOP-Bench re-query more often. A short re-query rule recovers 57-70% of success lost to transient empty results, beyond noise in two of three models; an abstain option cuts confident wrong answers when results stay empty, at a clean-run cost. On four more benchmarks and $\tau^2$-bench, effects depend on task and model. HSA-powered benchmarking exposes aspects of agent reliability that final-answer accuracy alone cannot capture.

---


### 105. [Lie Generation and Optimal-Depth Representation for Unnormalized Linear Attention](https://arxiv.org/abs/2612.06913)

**<font color=#1a73e8>作者：</font>** Kuo Gai, Xiayang Li, Shihua Zhang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> A single unnormalized linear-attention head defines a cubic polynomial map of the input. This raises two questions: which higher-order Gram-polynomial interactions can be generated by compositions of such elementary updates, and what is the minimum attention depth required to represent them exactly? We establish three results addressing these questions. First, for real or complex features of dimension $d\geq 2$, we prove that the formal real Lie algebra generated by unnormalized attention heads consists of all positive-degree Gram-polynomial coefficients. This characterization holds even when both flanking matrices of every generator are restricted to rank one. Second, we develop an explicit construction that converts finite radial Lie decompositions into exact multi-head residual networks. Using auxiliary feature blocks and a linear readout, the construction represents every map $X\mapsto XP(X^\dagger X)$, where $X$ is the token-by-feature input matrix and $P$ is a matrix-valued polynomial in the real coordinates of the Gram matrix $X^\dagger X$. Here $\dagger$ denotes transpose for real features and conjugate transpose for complex features. The maximum Lie-word length controls the depth, and the decomposition determines explicit width and head-count bounds. The network parameters are independent of the token count. Third, we prove a matching depth lower bound from polynomial-degree growth. Consequently, for a target of Gram degree $R$ whose highest-degree homogeneous component induces a nonzero vector field, the minimum attention depth is $\lceil\log_3(2R+1)\rceil$. Together, these results provide an algebraic characterization, an exact constructive representation, and an optimal-depth theory for unnormalized linear attention.

---


### 106. [Frugal-GS: Democratizing Large-Scale 3DGS Training via Locality-Diversity Aware Image Reordering and Attribute-wise Sparse Adam](https://arxiv.org/abs/2612.06914)

**<font color=#1a73e8>作者：</font>** Dawoon Jeong, Donghyun Lee, Soonho Kim 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Although 3D Gaussian Splatting (3DGS) has achieved remarkable success in novel view synthesis, training on large-scale scenes remains challenging due to high GPU memory demands that often exceed single consumer-grade GPU memory. While CPU offloading mitigates this limit, existing systems suffer from severe training slowdowns driven by CPU-GPU communication and CPU optimizer updates. To eliminate these bottlenecks, we present Frugal-GS, a framework built on a frugal design principle: directly reducing redundant CPU-GPU communication and unnecessary CPU optimizer work rather than merely hiding overheads via execution overlap. This makes Frugal-GS orthogonal and complementary to existing overlap-based offloading systems. Specifically, Frugal-GS introduces: (1) Locality-Diversity-Aware Image Reordering, which maximizes Gaussian reuse across views to cut the CPU-GPU communication costs, and (2) Attribute-wise Sparse Adam, which selectively applies sparse updates for opacity and spherical harmonics coefficients to reduce the CPU optimizer computations. Across six large-scale scenes, Frugal-GS achieves geometric mean speedups of 1.57$\times$ over CLM and 1.26$\times$ over GS-Scale while preserving rendering quality.

---


### 107. [SMORE: Scene Modeling Regularization for Zero-Shot Video Restoration](https://arxiv.org/abs/2612.06916)

**<font color=#1a73e8>作者：</font>** Yujin Ham, Abhinau K. Venkataramanan, Hamid R. Sheikh 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> The success of image generative models in restoring degraded images has led to heightened interest in the use of generative priors for video restoration. However, video generative models demand a significantly larger scale of data and compute than image models, and applying an image model to each frame independently causes temporal inconsistency in restored videos. We propose SMORE, a zero-shot image-to-video restoration framework, requiring no training on paired videos or target datasets, that restores the scene rather than the frames. We reconstruct the captured scene using a novel view synthesis model and restore a sparse set of keyframes with a pretrained image generative model. A one-step reference-guided network then propagates their appearance into the scene. Finally, we render the restored video from the optimized scene. Hence, temporal consistency is implicitly enforced by shared scene geometry, enabling the use of strong image models without expensive per-frame generation. SMORE offers a modular framework that generalizes across degradation classes, which we demonstrate by performing both low-light video enhancement and video super-resolution. SMORE achieves the best perceptual video quality among zero-shot methods across all benchmarks, and even outperforms supervised methods in low-light enhancement.

---


### 108. [EventGS-SLAM: Event-Guided RGB-D Gaussian Splatting SLAM under Motion Blur and Low Illumination](https://arxiv.org/abs/2612.06921)

**<font color=#1a73e8>作者：</font>** Tianchen Deng, Zihao Tang, Xinbu Zhou 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Motion blur and low illumination degrade tracking and mapping. Neuromorphic event cameras encode brightness changes as asynchronous events. We present EventGS-SLAM, an event-guided RGB-D Gaussian SLAM system coupling luminance reconstruction, learned tracking, and multi-submap optimization. An adapted event--image reconstruction network estimates latent luminance as a shared structural observation. Gaussian mapping decouples luminance and chrominance supervision: reconstructed luminance supervises rendered luminance, RGB observations provide chrominance, and depth constrains geometry. For tracking, we adapt a foundation model-based tracking network through event-guided training on event-camera sequences containing motion-blurred image observations. Its learned cross-view predictions provide a camera-motion estimate, which is refined against the active Gaussian submap using pixel-level luminance, chrominance, and depth residuals. For global consistency, an incremental frame-level pose graph combines sequential odometry, multi-baseline constraints, and loop closures across submaps. Loop candidates are re-searched and re-validated after trajectory correction to recover additional long-range constraints. Corrected frame poses then guide internal Gaussian re-optimization within each submap, propagating trajectory corrections into local map structure rather than only rigid submap placement. Experiments on motion-blurred and low-light sequences demonstrate improved trajectory accuracy and dense reconstruction quality relative to the evaluated baselines.

---


### 109. [OmniStage: Directable Video Generation by Routing Unaligned Appearance References to Coarse 3D Geometry](https://arxiv.org/abs/2612.06925)

**<font color=#1a73e8>作者：</font>** Jiayi Wu, Zhimin Chen, Rui Zhao 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Directable video generation requires models to natively incorporate independently supplied, unaligned appearance references for each foreground subject and the background while supporting precise scene and camera control. Existing multistage workflows pre-align references through intermediate keyframes, restricting this flexibility and risking information loss, inconsistencies between keyframes, and cascading errors. We introduce OmniStage, based on the idea that instance identity links frame-level geometric controls with persistent global appearance references. A single video diffusion model jointly learns appearance routing and video synthesis under 3D scene and camera control. Foreground appearance references are routed to designated instances in the geometric controls, while background references supply global context. All remain directly accessible throughout denoising. Since such paired training data are not naturally available, we develop an automated pipeline to derive geometric controls, instance correspondences, appearance references, and text from ordinary videos, providing supervision for this joint learning at scale. Reference augmentation simulates misalignment encountered during authoring, while the original videos remain as targets, requiring neither ground-truth 3D annotations nor synthetic target videos. Users can thus arrange and animate coarse 3D human and object models, specify camera trajectories, and independently assign appearance references. Experiments demonstrate performance competitive with or superior to state-of-the-art baselines across camera, human-motion, and object control, with high visual quality.

---


### 110. [Towards a Procedural Gastrointestinal Tract Simulator for Surgical Autonomy](https://arxiv.org/abs/2612.06937)

**<font color=#1a73e8>作者：</font>** Anmol Gupta, Prabin Kumar Rath, Morteza Ghiyasi Varzaghan 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Developing autonomous medical systems requires realistic data, yet collecting diverse, well-annotated in vivo data is challenging because human anatomy varies widely across patients and physiological conditions. To address this gap, we present a realistic gastrointestinal (GI) tract simulator that reproduces key visual and geometric properties of endoscopic environments. Our current simulation models the GI tract with tumor-like lesions and supports the controlled generation of scenes to evaluate perception algorithms. As an initial demonstration, we use the simulator to study monocular depth estimation in clinically relevant settings. We evaluate both zero-shot depth prediction and fine-tuned models trained on simulated data, highlighting how simulation can provide scalable supervision and controlled experimental variation. This work aims to support the safer development and validation of medical autonomy by providing a reproducible platform to test perception methods before deployment in real-world clinical environments.

---


### 111. [Fair Multi-Dimensional Classification](https://arxiv.org/abs/2612.06947)

**<font color=#1a73e8>作者：</font>** Teng Huang, Min-Ling Zhang, Jing Li 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Multi-dimensional classification (MDC) deals with predicting multiple class variables across heterogeneous class spaces simultaneously. While existing MDC research primarily focuses on improving average predictive accuracy, the performance disparity across different dimensions and classes remains unexplored. Such disparities are critical in high-stakes applications: in clinical decision support, high average accuracy can still conceal systematic failure on a high-risk class, leading to incorrect triage for affected patients. In this paper, we study Fair Multi-Dimensional Classification as a new learning paradigm, focusing on two-fold fairness using worst-case criteria at both the class and dimension levels. We propose FARM, a novel approach that leverages structural semantic knowledge to enhance worst-case fairness. Specifically, FARM represents each class as a prototype and refines it through cross-dimension dependencies, where the refinement strength is adaptively controlled by the reliability of local observations. This mechanism provides stable representations for underrepresented classes by incorporating knowledge from related dimensions. Experiments on real-world datasets demonstrate that FARM generally improves worst-case fairness at both levels while maintaining competitive predictive accuracy relative to state-of-the-art baselines.

---


### 112. [Criterion-guided Evidence Chain Composition and Symbolic Reasoning for Parent-Child Interaction Video Assessment](https://arxiv.org/abs/2612.06956)

**<font color=#1a73e8>作者：</font>** Yutao Sun, Yuxuan Yang, Mengxue Xu 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Parent-child interaction (PCI) video assessment requires linking behavioral observations across time and modalities to verify standardized criteria. Existing long-video methods improve access to relevant observations via compression, retrieval, or adaptive inspection, yet relevance alone verifies neither joint criterion satisfaction nor evidence sufficiency. We introduce EviChain, a framework that combines criterion-guided relational evidence composition with sufficiency-aware three-valued reasoning. To assemble jointly verifiable evidence, EviChain compiles each criterion into a Question Logic Program (QLP) that guides constrained composition of complementary multimodal interaction chains, optimizing required-role coverage while penalizing relational conflicts. To separate behavioral refutation from incomplete observation, EviChain executes the bound QLP under three-valued semantics governed by criterion-specific sufficiency gates, accepting determinate symbolic conclusions while routing only unresolved cases and their predicate-level failure traces to an evidence-conditioned video-language verifier. We construct PCI-Bench (243 sessions; 17,739 expert-verified assessments; 73 criteria) and evaluate cross-instrument generalization on an external set with IT-HOME criteria. EviChain resolves 86.21% of PCI-Bench assessments symbolically and outperforms all evaluated baselines in accuracy and Macro-F1 (69.90%/63.75% on PCI-Bench and 79.76%/67.34% on the IT-HOME set).

---


### 113. [Traffic Light Detection using Ensemble Learning by Boosting with Color-Based Data Augmentation](https://arxiv.org/abs/2612.06961)

**<font color=#1a73e8>作者：</font>** Huei-Yung Lin, Yong-Ci Chen  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recent advancements in deep neural networks have significantly improved the detection and recognition of traffic lights for advanced driver assistance systems (ADAS). Traditional methods often rely on identifying traffic light boxes and then recognizing individual signal lights, which can be problematic due to variations in bulb arrangements across different regions. To address this limitation, we propose a novel traffic light detection method that directly recognizes individual signal lights. Our two-stage approach combines data augmentation and ensemble learning to achieve high detection rates. By learning color characteristics from validation sets, we can effectively identify signal light candidates with a 97.26% accuracy rate. Subsequent classification results in a recognition accuracy of 98.6%, surpassing the performance of existing state-of-the-art traffic light detection algorithms. Code and dataset are available at this https URL

---


### 114. [MoDE: An Interpretable Multimodal Dynamic Emulator for Hashimoto Thyroiditis Diagnosis](https://arxiv.org/abs/2612.06984)

**<font color=#1a73e8>作者：</font>** YanXiang Chen, Jinyu Wang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Hashimoto Thyroiditis (HT), a prevalent and heterogeneous autoimmune disorder, presents significant challenges in the clinic due to its high sparsity and irregular visits. Existing models predominantly rely on imputation that ignores the uncertainty of filling data and are constrained to discrete point-wise predictions, failing to capture continuous, interpretable disease dynamics. In this paper, we propose MoDE, an interpretable framework that unifies diagnosis with continuous dynamic reconstruction to predict current disease status from irregular longitudinal histories. Distinctively, we designed a 'Dynamic Emulator' that leverages the ODE decoder to derive clinically intepretable risk curves and modality feature attributions. In an internal HT dataset, MoDE achieved an AUC of 0.947 in disease classification and an MAE of 0.202 in reconstruction, outperforming state-of-the-art baselines. Extensive validation on external ADNI datasets demonstrates the robust generalization capability across multiple diseases. This study presents a novel clinical model for dynamic and interpretable prediction, revealing its potential towards chronic diseases.

---


### 115. [PreFeR: Preservation-aware Feature Refinement for Partially Relevant Video Retrieval](https://arxiv.org/abs/2612.06996)

**<font color=#1a73e8>作者：</font>** Qihao Lv, Mingyang Gao, Zhi Gao 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Partially relevant video retrieval (PRVR) aims to retrieve untrimmed videos that contain a moment matching a text query. Existing methods built on CLIP frame features face a granularity mismatch: CLIP aligns one image with one caption, whereas a PRVR query describes a moment that unfolds across frames. However, conventional temporal modeling matches queries solely against adapted features, causing video-level supervision to distort original frame-level semantics and weaken cross-domain generalization versus frozen CLIP. To bridge this mismatch, we propose PreFeR, which injects temporal context into pretrained frame features while retaining them for final similarity scoring. Specifically, a detail-preserving branch refines frame features with local temporal context via a bounded residual update to align with token-pooled content queries. Meanwhile, complementary temporal branches learn residual updates at frame and clip scales for sentence-level query matching. We further introduce a balanced contrastive objective to decouple multiple positive queries and equalize negative video weights. Experiments on four benchmarks demonstrate competitive in-domain retrieval performance and strong cross-domain transfer, with substantial gains over baseline methods in limited-data settings.

---


### 116. [Neuro-Simulator: first principle modeling for city crowds](https://arxiv.org/abs/2612.07028)

**<font color=#1a73e8>作者：</font>** Xu Geng, Yan Xia, Hao Wang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Neuro-Simulator is an agent-level, mechanism-grounded modeling paradigm for city crowd flows. It learns probabilistic agent decisions and social corrections within an executable environment, so collective flow emerges through repeated individual state transitions. Its first-principles basis lies in explicit agent states, admissible movement, population change, and facility constraints, while behavioral decision laws are learned from data. Neuro-Simulator bridges the learning gap between probabilistic individual actions and aggregate crowd measurements by building predictions of collective behavior from models of individual actions. It aims to provide accurate, generalizable, and interpretable simulations. Neuro-Simulator has the potential to establish a new paradigm for studying urban crowd behavior.

---


### 117. [Metric Shift: Predicting Expensive Scientific Measurements from Cheap Ones](https://arxiv.org/abs/2612.07043)

**<font color=#1a73e8>作者：</font>** Yangze Liu, Zhongyi Han  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In scientific discovery, a single entity is often characterized by multiple related metrics. These metrics differ sharply in measurement burden: monetary cost, specialized instrumentation, technical expertise, or experimental turnaround. The cheap source metric is abundantly measured on every entity, while the expensive target metric is observed only on a small subset. Practitioners therefore want to use the small set of target-metric labels together with the always-available source metric to predict the target on new entities. Yet this setting has no standardized machine-learning formulation and no cross-field benchmark, so each scientific community reinvents its own ad-hoc remedies. We name this regime Metric Shift and build the first cross-field benchmark for it. The benchmark contains 134 ordered metric pairs across six scientific fields and over 730K samples, with a uniform pair-validity filter and a fixed evaluation protocol. On this benchmark we evaluate ten methods, spanning simple baselines, auxiliary-signal methods that exploit the unlabeled source pool, classical regressors, and a reference baseline. We report three findings. (i) Plain concatenation of the source metric is a surprisingly strong baseline, stable across MLP, XGBoost, and GPR estimators, and generic auxiliary-signal methods fail to reliably beat it across the benchmark. (ii) The single systematic exception, where pretraining on the source metric helps on one dataset, suggests a candidate condition we call shared-substrate Metric Shift. Two preregistered external tests did not confirm it, so we state shared substrate as a necessary but not sufficient condition for source pretraining to help. (iii) A reference baseline assembled from known components narrows the gap between concatenation and a fully supervised oracle, yet substantial headroom remains.

---


### 118. [Tracing AI-Assisted Codes to Multimodal Interview Evidence: A Usability Study of ChromaScribe](https://arxiv.org/abs/2612.07051)

**<font color=#1a73e8>作者：</font>** Ester Chen, Nikita Bhyri, Vidhi Rathod 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Qualitative data analysis (QDA) requires researchers to interpret multimodal evidence and connect emerging interpretations to their sources. Opaque AI suggestions and weak source links can make this work harder to evaluate and control. We present ChromaScribe, a proof-of-concept interface for AI-assisted analysis of multimodal interviews. Its color-coded visualization summarizes coded segments across interviews and links them to synchronized transcripts and audio. In an exploratory mixed-methods study with 21 qualitative researchers, participants identified potential uses for exploration, goal-directed navigation, cross-case comparison, pattern recognition, collaboration, and communication. The source links let researchers inspect AI-applied codes in context. Participants raised concerns about visual complexity and initial learnability. Participants wanted explanations of uncertainty and system mechanisms, plus disclosures about data storage, reuse, model training, and bias. In an exploratory comparison, eight of 12 participants in the non-tech group and one of nine in the tech-related group selected the highest rating for desired explanation detail. The mean System Usability Scale score was 79.9. The findings motivate design priorities for AI-assisted QDA: connect AI outputs to source evidence, guard against misleading quantification, disclose uncertainty and data practices, and offer layered explanations that preserve researchers' interpretive responsibility.

---


### 119. [O-JARA: O-RAN-centric Joint Admission Control and Resource Allocation for Service-level Guarantee](https://arxiv.org/abs/2612.07056)

**<font color=#1a73e8>作者：</font>** Minkwon Lee, Byeongjin Kim, Seokwoo Choi 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> The emerging 6G network is expected to support strict per-user Quality-of-Service guarantee according to the service-level agreement (SLA). For this, it seems promising to exploit the AI-native O-RAN architecture, due to its ability to jointly allocate radio and computational resources to User Equipments (UE). Without careful per-UE control, however, it is not trivial to realize the goal of achieving the service-level guarantee. For instance, aggressively admitting UEs could violate SLA due to the constrained resource, whereas conservative admission may diminish the network operator's revenue, implying that UE admission control (AC) and resource allocation (RA) should be coupled. To address such a joint optimization problem, we propose O-JARA, a novel hierarchical reinforcement learning (HRL) framework deployable as an xApp in O-RAN. O-JARA is a two-level HRL, where the high-level AC agent determines per-class admission ratios thus avoiding the curse of dimensionality, while the low-level RA agent dynamically allocates per-user joint resources utilizing its neural network parameter sharing. Our extensive evaluations demonstrate that O-JARA can significantly enhance the total service revenue while meeting a satisfactory level of SLA guarantees against four baselines and two ablation-based O-JARA's variants.

---


### 120. [Taxonomic and Spatial Geometry in Phytoplankton Monitoring Data](https://arxiv.org/abs/2612.07058)

**<font color=#1a73e8>作者：</font>** Ane Cathrine Holst Merrild, Serkan Ayvaz  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> This early-stage study, investigates how geometry-aware metrics and models can support the analysis of phytoplankton monitoring data. We study subsets of 169,015 records from the German Marine Environmental Database. The data naturally exhibit two structures guiding modelling choice: a hierarchical taxonomy over plankton observations and a spatial graph induced by the monitoring stations. We show that Tree-Wasserstein is more robust to variation in taxonomic resolution than a well-established metric for plankton community comparison, Bray-Curtis. We further identify spatial distance-decay in the data and show that graph-based forecasting improves over a local baselines at most stations.

---


### 121. [MINT: Modality-Interaction Transition Matching for Multimodal Dataset Distillation](https://arxiv.org/abs/2612.07069)

**<font color=#1a73e8>作者：</font>** Anqi Zhao, Xin Zhang, Wen Li 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multimodal Dataset Distillation (MDD) compresses a large image-text corpus into a few synthetic pairs that retain its training utility for cross-modal learning. Leading trajectory-based MDD methods reproduce real-data training dynamics by matching the image and text projectors through separate parameter distances. However, we observe that students with comparable parameter-matching errors can induce markedly different changes in image-text relations. We term this a parameter-relation mismatch: parameter error alone does not reliably indicate how well teacher-induced relation changes are preserved. This mismatch arises because image-text similarity depends jointly on both projectors, whereas separate parameter distances do not explicitly account for the combined effects of their errors. To address this mismatch, we propose Modality-INTeraction transition matching (MINT), which retains full-head parameter matching while aligning the directions of teacher and student changes in a cross-modal interaction proxy. This complementary supervision encourages synthetic pairs to better preserve the relation changes induced by real-data training. We further average stage-aligned expert checkpoints to improve target reliability and introduce Synchronous Hyperspherical Mixup to enrich student training signals. Experiments on Flickr30K and MS-COCO demonstrate improved relation alignment and retrieval performance across distillation budgets. With only 100 synthetic pairs on MS-COCO, MINT surpasses the strongest baseline by 6.4 and 5.1 percentage points on IR@10 and TR@10, respectively.

---


### 122. [Uncertainty-Aware Heterogeneous Graph Learning for Spatial Transcriptomics Prediction from Histology](https://arxiv.org/abs/2612.07070)

**<font color=#1a73e8>作者：</font>** Bai Sun, Jingkun Yu, Haoyang Li  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Spatial transcriptomics (ST) provides profound insights into the tissue microenvironment by profiling gene expression with spatial context. Predicting ST from routine H&E-stained images offers a highly scalable and cost-effective alternative. However, current slide-based prediction models face critical bottlenecks: they predominantly rely on homogeneous graphs that capture local physical proximity only, failing to model the multi-faceted interactions within tissue microenvironments (e.g., morphologically similar but spatially distant regions). Furthermore, without explicit regularization to preserve gene co-expression dependencies, their predictions are susceptible to spatial noise, and the lack of predictive uncertainty quantification limits their reliability for clinical this http URL address these challenges, we propose HeteroST, a unified heterogeneous graph framework for spatial omics prediction. HeteroST constructs a heterogeneous graph that integrates spatial adjacency with long-range morphological similarity, explicitly modeling structural and functional dependencies across the tissue. We further introduce Masked Gene Modeling (MGM) as a self-supervised regularizer that preserves spatial co-expression dependencies, and optimize a Gaussian likelihood objective, enabling accurate molecular predictions alongside interpretable aleatoric uncertainty maps. Extensive experiments show that HeteroST achieves state-of-the-art performance, outperforming the strongest competing methods by 12.8% and 5.3% in average PCC on the high resolution Visium HD and cell-level Xenium benchmarks, respectively (up to 18.8% on individual datasets), while also generalizing to spatial metabolomics and proteomics. The resulting uncertainty maps highlight chaotic biological microenvironments such as tumor edges, offering a practical confidence signal for downstream interpretation.

---


### 123. [MDFNet: Multi-Dimension Fusion of EEG Features for Auditory Spatial Attention Decoding](https://arxiv.org/abs/2612.07083)

**<font color=#1a73e8>作者：</font>** Xiran Xu, Yujie Yan, Songyi Li 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Auditory spatial attention decoding (ASAD) aims to identify the attended direction in multi-speaker environments using EEG signals. Although several ASAD algorithms report high decoding accuracy with within-trial evaluation strategies on specific EEG datasets, their performance typically declines significantly when the evaluation strategy deviates from predefined settings, revealing limited generalizability for practical applications. We propose MDFNet, a novel model that performs multi-dimension fusion of EEG signals across spatial, frequency-band, and temporal dimensions to extract key neural features associated with auditory spatial attention. Experiments on two ASAD datasets demonstrate that MDFNet consistently outperforms the compared baselines across various decoding window lengths, while reducing model complexity. Furthermore, analyses of region-restricted and single-band inputs reveal decoding patterns consistent with previous findings on auditory spatial attention, providing evidence that MDFNet captures task-relevant EEG information and supporting its design rationale. Code is available at this https URL.

---


### 124. [Forecasting Global Ocean Eddies with Physics-Informed Deep Learning](https://arxiv.org/abs/2612.07085)

**<font color=#1a73e8>作者：</font>** Chengqing Yu, Mingfang Miao, Zeyu Ding 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Mesoscale eddies, spanning tens to hundreds of kilometers, transport ocean heat, nutrients, and energy on daily to weekly timescales, dominating and influencing marine ecosystems, species distribution, and ocean-atmosphere interactions. Therefore, accurate forecasting of global ocean eddies is crucial for marine ecosystem management and understanding Earth system evolution. Deep learning resolves the trade-off between accuracy and efficiency in numerical models, but it struggles to address the spatial-temporal heterogeneity among eddies caused by Earth system evolution, presenting scientific challenges for global forecasting. To this end, we propose GC-EdCastX, a physics-informed deep learning model trained on 27-year datasets. It introduces general physical formulas and geographic factors to construct physical knowledge, while incorporating reversible adaptive normalization and multi-scale modeling as physical constraints, solving challenges posed by heterogeneity. GC-EdCastX reduces errors by up to 57% compared to state-of-the-art models. The incorporation of physical information leads to improvements of up to 43% in GC-EdCastX. The physical information can be transferred to other models, reducing their errors by up to 45%. The physics-informed paradigm further ensures the physical consistency and practical value of GC-EdCastX forecasting results. Our results highlight that using Physics-Informed Deep Learning to address heterogeneity is a promising research paradigm for global forecasting.

---


### 125. [Beyond Generative Modeling: Harnessing Visual Latent Dynamics for Action Learning](https://arxiv.org/abs/2612.07087)

**<font color=#1a73e8>作者：</font>** Jiangyong Huang, Yubin Hu, Mengya Liu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> World-action models (WAMs) seek to improve robot policies by generating future observations, but visual generative modeling is computationally costly and targets flow velocities along denoising trajectories rather than environmental changes relevant to robot actions. We therefore argue for directly learning visual latent dynamics (VLD), defined as feature differences across video frames in visual latent space. In this work, we propose VLD-WAM, featuring a feedforward visual stream that predicts VLD without denoising and guides robot action learning. A frozen visual teacher supplies the visual stream with current-frame features as inputs and cross-frame feature differences as prediction targets. VLD-WAM achieves strong performance across four manipulation benchmarks, including 82.2% success on RoboCasa-GR1 and 85.7% on LIBERO-Plus. Our analyses show that VLD outperforms current or future features as a prediction target, while feedforward prediction outperforms visual denoising as a modeling strategy. We also find that non-generative visual teachers rival generative VAEs and that, using the same VAE latents, our policy outperforms a large pretrained generative backbone. These results highlight VLD as a promising alternative to visual generative modeling for robot action learning.

---


### 126. [Machine learning aided material design, A deterministic and bayesian algorithm fusion](https://arxiv.org/abs/2612.07096)

**<font color=#1a73e8>作者：</font>** Ioannis Kouroudis  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> This thesis is a publication-based dissertation. It represents a concise summary of the cumulative scientific outcome from articles which have already been published in international peer-reviewed journals. The introduction outlines the motivation and broader context of the work regarding previous scientific contributions on the ways machine learning can aid the discovery and under- standing of novel materials, as well as their adoption in large scale operational conditions. The emphasis is given on uncertainty aware machine learning to operate as a surrogate, and robust optimization approaches to expedite the achievement of the desired goal. The methods section provides a summary of the developed concepts, methodologies and models for the surrogation of synthesis, molecular and real world properties. The article summaries and the correspond- ing cross-article discussion demonstrate the contribution of the cumulative scientific results to progress in the associated research field. Concluding, the perspectives section discusses how the presented methods and models could be extended

---


### 127. [Isaac 0.5: Percepts Scale Control](https://arxiv.org/abs/2612.07098)

**<font color=#1a73e8>作者：</font>** Perceptron Team  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We introduce Isaac 0.5, a 36B-parameter open-weight embodied foundation model that unifies video perception, embodied visual reasoning, and robot control in one sparse backbone. Every output reads from one shared representation. The model emits language and grounding outputs, discrete FAST action tokens, and continuous actions through a dedicated Flow expert conditioned on backbone states. We also introduce null-expert routing, which lets each token use 0 to 8 of the model's 256 routed experts as needed. Teleoperation provides direct control supervision. Video is cheaper and more abundant but lacks robot actions and proprioception. Isaac 0.5 uses a proprietary self-supervised video objective that predicts the semantic content of future observations from preceding frames. We call the predicted task-relevant visible states and changes percepts. We construct targets automatically from video, without human annotation or action labels. The target construction and loss implementation remain proprietary. Video and autoregressive action supervision update the shared representation, while continuous actions train a Flow expert conditioned on its states. To our knowledge, this is the first study to scale general action-free video to one million hours alongside egocentric, handheld-gripper (UMI), and robot data. Increasing general video from 1,000 to one million hours at a fixed 80:30:30 ratio of general, egocentric, and UMI video moves the within-grid teleoperation crossing for a well-calibrated offline action-loss threshold from 5,884 hours to 28, a 210.3-fold reduction. The adjacent measured teleoperation rungs bound this ratio at 83 to 300. Additional video reduces action loss more when paired with more teleoperation data. We release the weights, inference and adaptation code, evaluation settings, and robot-specific deployment configurations for more than 35 embodiments represented in training.

---


### 128. [Human Motion Tracking with a Kinematic Parameterization of Extremal Contours](https://arxiv.org/abs/2612.07108)

**<font color=#1a73e8>作者：</font>** David Knossow, Rémi Ronfard, Radu Horaud  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Human motion tracking from multiple image sequences is addressed. Human body is described by five articulated mechanical chains and human body-parts are described by volumetric primitives with curved surfaces. If such a surface is observed with a camera, an extremal contour appears in the image whenever the surface turns smoothly away from the viewer. We describe a method that recovers human motion through a kinematic parameterization of these extremal contours. The method exploits the fact that the observed image motion of these contours depends on both the rigid displacement of the surface and on the relative position and orientation between the viewer and the curved surface. First, we describe a parameterization of an extremal-contour-point velocity for the case of developable surfaces. Second, we use a zero-reference kinematic model and we derive an explicit formula that links extremal-contour velocities to angular-velocities associated with the kinematic joints. Third, we show how the chamfer-distance may be used to measure the discrepancy between predicted extremal contours and observed image contours; more over we show how the chamfer distance can be used as a differentiable multi-valued function and how the tracker based on this distance can be cast into a continuous non-linear optimization framework. Fourth, we describe implementation issues associated with a practical human-body tracker that may use an arbitrary number of cameras. One great methodological and practical advantage of our method is that it relies neither on model-to-image, nor on image-to-image point matches. In practice we model people with 5 kinematic chains, 19 volumetric primitives, and 54 degrees of freedom. We observe silhouettes in images gathered with several synchronized and calibrated cameras. The tracker has been successfully applied to several complex motions gathered at 30 frames/second.

---


### 129. [LAMP: Learning Agentic Multidimensional Planning for Image Editing](https://arxiv.org/abs/2612.07127)

**<font color=#1a73e8>作者：</font>** Yuheng Wang, Zhuohan Bao, Runde Yang 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Iterative image editing must correct defects without damaging satisfactory content. Advertising images make this challenging: readability and visual appeal must coexist with product fidelity and brand consistency. Diagnosing a defect does not identify the edit with the fewest side effects. We introduce LAMP, Learning Agentic Multidimensional Planning, for selective refinement with fixed black-box image models. LAMP converts evaluator feedback into structured problems and candidate actions. A lightweight action-conditioned predictor estimates cross-dimensional quality changes before execution, enabling comparison of gains and preservation risks. Observed outcomes determine image retention, with rollback for protected-score violations and memory guiding revisions. This separates which edit to attempt from which image to retain, without modifying the image model. In a separate offline study of 120 edits from fifteen held-out tasks, the predictor reaches mean per-dimension Spearman 0.271, with only a small MAE advantage over zero-change prediction. Online results show less mean degradation than tested iterative baselines on available advertising cohorts and task-dependent accuracy-preservation trade-offs, without isolating prediction from retention. These findings motivate predictive planning as a complement to reactive feedback.

---


### 130. [LiV3R: Unified Feed-Forward Transformer for Universal Registration Across LiDAR and Vision](https://arxiv.org/abs/2612.07129)

**<font color=#1a73e8>作者：</font>** Toyozo Shimada, Kenji Koide, Aoki Takanose 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> This paper presents LiV3R, a unified feed-forward registration model that supports both RGB camera and LiDAR inputs. LiV3R builds upon MapAnything, a feed-forward transformer-based 3D reconstruction model, and adapts its strong geometric reasoning capability to LiDAR observations. To enable LiDAR adaptation without requiring large-scale image-LiDAR pair datasets, we introduce a cost-efficient training strategy that first pretrains the model using pseudo-LiDAR data generated from existing RGB-D datasets and then fine-tunes it on a relatively small amount of real LiDAR data. We further introduce a dedicated LiDAR encoder that jointly encodes intensity, geometric cues, and sparsity information into the shared feature space. Through extensive ablation studies, we show that early injection of LiDAR sparsity, combined with joint encoding of intensity and geometric cues, yields effective LiDAR representations for registration. LiV3R directly estimates relative sensor poses in a single forward pass without explicit cross-modal correspondence search or pose estimation, and supports arbitrary pairs of image and point cloud inputs within a single model. Experiments on the R$^3$LIVE dataset demonstrate registration accuracy competitive with task-specific methods.

---


### 131. [Unpaired Video-to-Point-Cloud Action Recognition via Topology-Guided Relational Alignment](https://arxiv.org/abs/2612.07132)

**<font color=#1a73e8>作者：</font>** Zhongcheng Hong, Tong Wu, Yanbin Liu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> RGB videos provide useful auxiliary semantics for point-cloud action recognition, yet most cross-modal transfer methods require synchronized RGB-point-cloud pairs. We formulate unpaired video-point-cloud action recognition, where RGB videos are available only as label-shared auxiliary data during training and inference remains point-cloud-only. Shared labels identify corresponding action classes, but do not specify the relations among them across the video and point-cloud feature spaces. We propose Topo-RA, a topology-guided relational alignment framework that transfers video semantics by aligning action-class relations instead of individual samples. Topo-RA constructs a stable video class topology from shared video prototypes and matches it with a differentiable batch-induced point-cloud topology using Pearson correlation between their vectors of pairwise class similarities. To make this topology action-discriminative, an asymmetric shared-private video decomposition separates the projected representation into a discriminative shared component and a classifier-uninformative complementary residual. Experiments on three multimodal action datasets show consistent improvements over point-cloud-only and unpaired-transfer methods, while approaching representative paired-transfer methods.

---


### 132. [PRG-GDRNet: Physics- and Reliability-Guided Monocular Spacecraft 6D Pose Estimation across Hardware-in-the-Loop Domain Gaps](https://arxiv.org/abs/2612.07141)

**<font color=#1a73e8>作者：</font>** Zongwu Xie, Yonglong Zhang, Yifan Yang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Monocular 6D pose estimation of non-cooperative spacecraft is vital for autonomous rendezvous and on-orbit servicing, yet synthetic-trained estimators degrade severely on real cameras under harsh illumination, glare, self-shadowing, and truncation. Generic attention modules often overfit synthetic appearance statistics and impair cross-domain transfer. We propose PRG-GDRNet, a physics- and reliability-guided geometry-driven pose network trained strictly on synthetic data without target images or test-time adaptation, adding only 0.99M parameters (+2.4%) to a convolutional baseline. First, an illumination-invariant structural geometry refinement module fuses affine-illumination-invariant contrast and normalized gradients with instance-normalized anisotropic strip context to preserve silhouettes and elongated appendages across radiometric shifts. Second, a heteroscedastic uncertainty head learns calibrated dense geometric reliability without extra labels and injects a log-reliability key bias into multi-head patch self-attention to suppress shadowed or specular patches. Third, a differentiable perspective reprojection self-consistency loop couples dense 3D coordinates with the regressed pose during training at zero inference overhead, reusing its residual with predicted reliability at test time for ground-truth-free GNC fault gating. Evaluated end-to-end with a real 2D detector on two hardware-in-the-loop benchmarks and an orbital stress benchmark, it reduces mean pose error on SPEED+ lightbox and sunlamp from 0.6013 to 0.5052 and 0.5622 to 0.5064, reduces SHIRT approach error from 0.4828 to 0.3909, and reaches 0.903-0.964 fault-detection AUROC at 74.6 FPS (28.6 end-to-end) on a single GPU. Limitations include reliance on a known 3D target model, single-frame inference, and long-range rotational symmetry ambiguity.

---


### 133. [RIM-Hash: Retrievable Information Maximization Based Multiresolution Hash Encoding for Efficient Signal Fitting](https://arxiv.org/abs/2612.07147)

**<font color=#1a73e8>作者：</font>** Linfeng Ye, Zhixiang Chi, Wenbo Yang 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multiresolution hash encodings, popularized by Instant-NGP, provide fast and compact implicit neural representations. However, their layout is data-agnostic, level resolutions follow a fixed geometric schedule, and every spatial location accesses the hash tables identically. This uniform capacity allocation is mismatched to natural signals, whose information varies sharply across space and frequency. Consequently, it wastes capacity on low-information regions while inducing hash collisions in information-dense ones. To improve the efficiency of the multiresolution hash encoding, we recast its layout design as a Retrievable Information Maximization (RIM) problem. Specifically, for a given hash-table size, RIM selects the layout that maximizes the information that remains retrievable after hash collisions. The resulting encoder, RIM-Hash, routes low-information blocks to lightweight fallback features and concentrates hash capacity where information is both present and recoverable. Across benchmarks involving 2D images and 3D signed-distance fields, RIM-Hash consistently achieves a better parameter-fidelity trade-off than strong hash-grid baselines. On Tokyo, RIM-Hash achieves fidelity comparable to the prior state-of-the-art method using only 11.43% of its parameters, while on Girl it improves PSNR by 12.43 dB at a comparable parameter scale.

---


### 134. [Machine learning applications in breast cancer prediction using mammography](https://arxiv.org/abs/2612.07152)

**<font color=#1a73e8>作者：</font>** Harshvardhan GM, Kei Mori, Sarika Verma 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Breast cancer is the second leading cause of cancer-related deaths among women. Early detection of lumps and subsequent risk assessment significantly improves prognosis. In screening mammography, radiologist interpretation of mammograms is prone to high error rates and requires extensive manual effort. To this end, several computer-aided diagnosis methods using machine learning have been proposed for automatic detection of breast cancer in mammography. In this paper, we provide a comprehensive review and analysis of these methods and discuss practical issues associated with their reproducibility. We aim to aid the readers in choosing the appropriate method to implement and we guide them towards this purpose. Moreover, an effort is made to re-implement a sample of the presented methods in order to highlight the importance of providing technical details associated with those methods. Advancing the domain of breast cancer pathology classification using machine learning involves the availability of public databases and development of innovative methods. Although there is significant progress in both areas, more transparency in the latter would boost the domain progress.

---


### 135. [Large DRT Model: Brute-Force Deconvolution of Impedance Spectra](https://arxiv.org/abs/2612.07162)

**<font color=#1a73e8>作者：</font>** Pavle Boškoski, Žan Gorenc, Žiga Gradišar 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Electrochemical impedance spectroscopy (EIS) is the primary technique for the characterisation and condition monitoring of electrochemical systems. Its interpretation relies on representations such as equivalent circuit models (ECMs) or the distribution of relaxation times (DRT), which require a circuit topology or a regularisation parameter chosen by the analyst. This work presents a physics-informed transformer encoder-decoder that estimates the DRT from an EIS spectrum of any length and on any frequency grid, with no parameter to tune per spectrum. A scale-agnostic normalisation by the ohmic and the polarisation resistance lets one pretrained model apply across technologies. The model is trained on about 17 million synthetic spectra from mixing five element families, with analytical DRT targets and realistic noise. Applied without fine-tuning to 2,050 measured spectra from five datasets of solid-oxide fuel cell (SOFC), solid-oxide electrolyser cell (SOEC), proton exchange membrane (PEM) and battery systems, it reconstructs the spectra with a range-normalised error of 0.16 to 0.56 %. On the three datasets with a published result, this is lower than the error of convolutional networks fitted to each dataset. The encoder output is a vector of fixed size for any frequency grid, and it summarises the shape of the normalised spectrum. Its distance to a reference spectrum changes at the operational events and phase changes of long-term campaigns, and the predicted DRT over time shows at which frequencies a change arises. Peaks of the predicted DRT can guide the choice of an ECM where the noise of the spectrum allows them to be resolved

---


### 136. [3D gaussian splatting in construction - fundamentals and applications](https://arxiv.org/abs/2612.07166)

**<font color=#1a73e8>作者：</font>** Niels Bartels, Urs Riedlinger, Georgios Toubekis 等 13 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> 3D Gaussian Splatting (3DGS) has rapidly emerged as a volumetric rendering technique that reconstructs photorealistic, real-time-navigable scenes from ordinary images or video, offering a low-cost and accessible alternative to established reality-capture methods such as terrestrial laser scanning, LiDAR, and photogrammetry. Its potential for the Architecture, Engineering, Construction and Operations (AECO) sector, however, remains underexplored. This paper combines a systematic literature review following the PRISMA 2020 guidelines with a multiple-case study to clarify the fundamentals of 3DGS and to assess its applications across the building lifecycle. Screening 4,326 unique records yielded 74 studies, which were grouped into ten application themes; cultural heritage, building reconstruction, and infrastructure currently dominate, whereas facility management, building-energy modelling, and BIM integration remain sparsely addressed. Eight complementary use cases - synthetic training-data generation for damage segmentation, construction-site documentation in virtual reality, cultural-heritage digitisation, concrete condition assessment for circular reuse, and the digitisation of a historical observatory facade - together with a dedicated 3DGS-to-IFC conversion pipeline, were analysed within a unified cross-case framework. The results indicate that 3DGS is not a replacement for geometry-centric surveying where millimetre accuracy is required, but a complementary, perception-centric representation layer that excels at photorealistic visualisation, reflective and transparent surfaces, rapid low-cost acquisition, and stakeholder communication. Beyond visualisation, 3DGS shows particular promise as an integration layer linking reality capture, BIM, and artificial intelligence, thereby supporting the next generation of potentially continuously updated, intelligent digital twins.

---


### 137. [Optimal Information Rates for Polynomial Modular Secret Sharing](https://arxiv.org/abs/2612.07175)

**<font color=#1a73e8>作者：</font>** Uladzislau Matulis  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Secret sharing supports collective control over sensitive information in applications such as distributed storage, threshold cryptography, and secure multiparty computation. A standard measure of its efficiency is the information rate, defined as the ratio of the secret size to the largest share size. We study the choice of participant moduli that maximizes the information rate of perfect polynomial modular secret sharing for a prescribed access structure. We represent the degrees of coalition least common multiples as linear functions of nonnegative weights indexed by subsets of participants. This representation applies to every family of participant moduli. After normalization, the maximum information rate is the optimal value of a linear program in these weights. A rational optimal solution yields moduli attaining this value over any prescribed finite field after a common scaling of degrees. Thus the optimal information rate depends only on the access structure. For multipartite access structures on $n$ participants with $k$ participant classes, symmetrization reduces the numbers of variables and constraints from $O(2^n)$ to $O(n^k)$ for fixed $k$. To the best of our knowledge, this is the first algorithm that generates participant moduli with optimal information rate for arbitrary access structures.

---


### 138. [Not Your Average Agent: Play-style Conditioned Decision Transformers](https://arxiv.org/abs/2612.07179)

**<font color=#1a73e8>作者：</font>** Sara Karimi, Sahar Asadi, Amir H. Payberah  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Automated playtesting agents can help game designers evaluate balance, difficulty, and player experience by simulating diverse player behaviors. However, many existing reinforcement learning approaches collapse these behaviors into a single policy, limiting their ability to expose how different playstyles interact with game mechanics and level design. In this work, we introduce StyleDT, a style-conditioned Decision Transformer designed to generate controllable, diverse gameplay behaviors. StyleDT models player strategies as a continuous latent style representation learned from full gameplay trajectories. A conditional prior maps designer-specified behavioral controls to distributions over latent styles, which are injected as prompt tokens into a Decision Transformer policy. This architecture enables inference-time control over agent behavior without requiring reference trajectories. We evaluate StyleDT in two MiniGrid-based playtesting environments of increasing complexity featuring multiple viable strategies, including combat, stealth, adventure, and avoidance behaviors. Experimental results show that StyleDT accurately reproduces different strategic behaviors and achieves strong style adherence, matching or exceeding specialized single-style policies while operating as a single unified model. Furthermore, the learned latent style representation enables reliable behavioral steering and generalizes to interpolated control configurations not present during training.

---


### 139. [VLPolypSeg: Video-Level Weakly Supervised Polyp Segmentation in Colonoscopy Videos](https://arxiv.org/abs/2612.07183)

**<font color=#1a73e8>作者：</font>** Minjae Jo, Giseong Hwang, Yeonghyeon Park 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Learning polyp segmentation from recording-level labels involves temporal ambiguity regarding lesion presence and spatial ambiguity regarding lesion location and extent. We propose VLPolypSeg, a weakly supervised framework that learns spatiotemporal lesion evidence from frozen MedSAM2 features through top-$k$ multiple-instance learning. Class-agnostic object proposals and polyp-free recordings provide auxiliary spatial supervision, while proposal-derived teacher masks guide mask decoder adaptation. During inference, evidence-guided seed selection, bidirectional temporal propagation, and evidence gating generate segmentation masks. Task-specific spatial annotations are excluded from parameter optimization but are used for checkpoint selection and evaluation, with some design choices informed by evaluation results. VLPolypSeg achieves Dice scores of 78.76\% on the combined SUN-SEG validation and test sets, 68.68\% on the test partition alone, and 83.03\% on CVC-ClinicDB. Ablation studies examine component contributions and the trade-off introduced by evidence gating. These results support the feasibility of video polyp segmentation using recording-level supervision during training.

---


### 140. [Zero-Shot Brain-to-Image Retrieval](https://arxiv.org/abs/2612.07192)

**<font color=#1a73e8>作者：</font>** Ester Riccardi, Benedetta Liberatori, Nicola Dall'Asen 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Brain-to-image decoding seeks to reconstruct or retrieve visual stimuli from neural activity, providing insight into how the brain encodes visual information and enabling advances in brain-computer interfaces. Most existing brain-to-image retrieval methods either train a separate model for each subject or train across subjects before fine-tuning on new individuals, which limits scalability. Few-shot methods relax this constraint, reducing the amount of data needed, but still rely on samples from each unseen subject. While recent zero-shot approaches primarily target image reconstruction, zero-shot retrieval remains challenging, with prior work requiring large-scale training data to generalize across subjects. We tackle zero-shot brain-to-image retrieval on new, unseen subjects, for which no stimulus-fMRI response pairs are required, and we present Brain-to-Image Retrieval through Distillation (BIRD). Our approach uses functional localizer (fLoc) maps as privileged information available only during training. These maps identify category-selective regions in the visual cortex, providing information about its functional organization. Knowledge is distilled from a teacher that receives these maps into a student that sees only fMRI responses, requiring neither fLoc nor subject-specific adaptation at inference. BIRD achieves state-of-the-art zero-shot retrieval both in-domain and out-of-domain. It also surpasses few-shot methods, even when using less data than they require.

---


### 141. [IRMA: Irregular Multivariate Time Series Forecasting and Classification with Transformers](https://arxiv.org/abs/2612.07212)

**<font color=#1a73e8>作者：</font>** Clément Targe, Sophie de Seigneux, Christian Lovis 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Irregular multivariate time series contain unevenly sampled channels and are often handled through imputation or specialized architectures. We ask whether a standard decoder-only Transformer, without irregularity-specific architectural modules, can instead handle irregularity through its input sequence. We introduce IRMA (Irregular Records Modeled with Attention), which handles forecasting and classification directly from observations. IRMA processes observation tokens encoding times, values, and channels, with forecast request tokens in the same sequence specifying target channels and future times. Both tasks jointly reconstruct masked observation values through self-supervised learning (SSL). Compared with 23 forecasting baselines, IRMA achieves mean squared error (MSE) 0.9% lower and mean absolute error (MAE) 7.0% lower than the strongest respective baselines, using means across four datasets spanning healthcare, climate, and human activity, while training 1.9$\times$ and 3.0$\times$ faster, respectively. Across three clinical classification tasks and 16 baselines, mean area under the receiver operating characteristic curve (AUROC) and mean normalized area under the precision-recall curve (nAUPRC) are 0.2 and 0.7 percentage points below the strongest baseline, respectively, with 3.4$\times$ times faster training. Code available at this https URL.

---


### 142. [Harness-AD: A Plug-and-Play Evidence Verification Framework for Frozen Anomaly Detectors under Continual Appearance Drift](https://arxiv.org/abs/2612.07216)

**<font color=#1a73e8>作者：</font>** Chengcheng Xing, Zhenwen Ji, Yibowen Zhao 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Industrial anomaly detection on production lines faces continual appearance drift: illumination, imaging conditions, and material batches change, while genuine defects remain rare and often subtle. A frozen detector may mistake benign changes for defects or miss local faults, and additional observations do not necessarily resolve the ambiguity. We introduce Harness-AD, a plug-and-play framework that verifies and selectively corrects predictions from frozen industrial anomaly detectors. It calibrates heterogeneous detector outputs and screens their reliability under mild appearance perturbations. Claims requiring further examination are supported by local visual cues that undergo review before being admitted as evidence. For unresolved defect and benign explanations, Harness-AD prespecifies a repair intervention and a matched control, validates both edits, and compares their responses from the same detector. A bounded verification policy then accepts a supported label, requests targeted evidence, or abstains. Across 30 tasks in the MTD continuous-drift benchmark, Harness-AD improves image-level accuracy by 12.13--27.46 percentage points and recall by 20.27--58.07 points over four corresponding frozen detectors, while maintaining 97.99--99.70% decision coverage. The code will be made public once the work has been accepted.

---


### 143. [GSteeR: Steering Feed-Forward Gaussian Splatting with Ray-Space Gradient Feedback](https://arxiv.org/abs/2612.07225)

**<font color=#1a73e8>作者：</font>** Minh-Quan Viet Bui, Jaeho Moon, Jeonghwan Yun 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Feed-forward 3D Gaussian Splatting enables fast reconstruction but often produces inaccurate geometry and blurred details. Learned refinement improves these predictions, yet backbone-specific features and world-coordinate representations hinder transfer across reconstruction models. We propose GSteeR, a recurrent Gaussian refiner that transfers to unseen feed-forward backbones without retraining. We introduce an anchor-view ray-space representation that expresses Gaussian states, rendering-gradient feedback, and predicted corrections in a geometrically consistent manner, reducing sensitivity to coordinate conventions and scene scales. A shared recurrent network combines this feedback with Gaussian states and recurrent memory to predict corrections without backbone-specific latent features. Gradient-disagreement-guided splitting further separates Gaussians with opposing pixel-wise gradients into independently refined children, enabling finer-grained corrections and improving reconstruction fidelity. Experiments on DL3DV and RealEstate10K demonstrate that GSteeR outperforms the evaluated Gaussian refinement baselines with effective zero-shot transfer across backbones. Building on this backbone-independent design, GSteeR-X further improves reconstruction quality through joint training across diverse backbones and datasets.

---


### 144. [Approximate Bayesian inference with exchangeable distributions for neurosymbolic AI](https://arxiv.org/abs/2612.07231)

**<font color=#1a73e8>作者：</font>** Lennert De Smet  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Approximate Bayesian inference has driven significant advances in probabilistic machine learning at the basis of modern generative modelling. However, many successful Bayesian methods, such as variational inference or sequential Monte Carlo, often struggle in discrete domains with complex structure. In particular, their application to the challenges of neurosymbolic AI, i.e. learning and reasoning under uncertainty, is largely unexplored. Exploring the potential and opportunities of approximate Bayesian inference for neurosymbolic AI forms our three main contributions. First, the introduction of FiNS, a principled and general-purpose approach to learning and reasoning at scale that maintains statistical guarantees at test time. Second, a theoretical understanding of what properties a reasonable approximation to a neurosymbolic problem should have and how to practically enforce these properties in FiNS. Third, an empirical evaluation showing that FiNS reaches state-of-the-art performance on large neurosymbolic benchmarks at a favourable computational cost. The validation confirms FiNS provides approximations with symbolic properties such as consistency with background knowledge and generalisation from smaller to larger domains.

---


### 145. [SCI: Style Confounder Intervention for Cross-Domain Few-Shot Medical Image Segmentation](https://arxiv.org/abs/2612.07234)

**<font color=#1a73e8>作者：</font>** Chao Fan, Xibin Jia, Shaowu Xu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Despite recent advances in cross-domain few-shot medical image segmentation, existing methods primarily rely on statistical correlations while overlooking the causal mechanisms underlying segmentation predictions. Consequently, models tend to exploit domain-specific style cues as shortcuts, leading to poor generalization to unseen domains. In this paper, we propose Style Confounder Intervention (SCI), a causal framework that models domain styles as confounding factors and approximates backdoor adjustment to mitigate their spurious effects on segmentation. SCI comprises three tightly coupled components: a Style Confounder Bank (SCB), Feature-level Style Intervention (FSI), and Causal Representation Alignment (CRA). SCB approximates the latent distribution of style confounders and provides diverse intervention candidates. Based on these candidates, FSI adaptively intervenes on support and query features to produce style-intervened representations while preserving anatomical semantics. CRA further reinforces the intervention by enforcing consistency between the original and intervened branches at both the prototype and prediction levels. Together, these components promote anatomy-driven segmentation and reduce reliance on domain-specific shortcuts. Extensive experiments on three widely used benchmarks demonstrate the effectiveness of our method.

---


### 146. [Chebyshev Differential Flows for Shape Matching and Interpolation with Endpoint Guidance](https://arxiv.org/abs/2612.07245)

**<font color=#1a73e8>作者：</font>** Jiin Im, Sisung Liu, Je Hyeong Hong  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> When only endpoint shapes are observed, dense correspondence specifies where source points should arrive but leaves the intermediate trajectory underconstrained. Temporal rigidity can guide this trajectory but can also interfere with endpoint fitting when reaching the target requires local stretch or shear. To guide the trajectory while allowing the deformation required at the endpoint, we propose Chebyshev Differential Flows (CheF), an unsupervised framework for joint shape matching and interpolation. Guided by a spectral correspondence estimate, CheF represents per-face Jacobian trajectories with low-order shifted Chebyshev polynomials. The endpoint deformation depends only on the sum of the odd-order coefficients, so coefficient changes that preserve this sum can yield different interior paths. To guide the choice among these paths, we introduce an endpoint-conditioned metric trend that regularizes how local stretch and shear evolve toward their predicted endpoint values. Alternatively, for temporal as-rigid-as-possible (ARAP) regularization, we project the energy gradient onto the subspace of coefficient changes that preserve the odd-order sum. CheF achieves competitive correspondence accuracy on near-isometric and non-isometric benchmarks and improves interpolation accuracy on sequences with ground-truth intermediate shapes. Our ablation study shows that projecting the temporal ARAP gradient reduces endpoint drift under an isolated update and improves correspondence accuracy over unprojected ARAP. CheF is publicly available at this https URL.

---


### 147. [PLID: Pixel-Latent Integration for High-Fidelity Image Motion Deblurring with One-Step Diffusion](https://arxiv.org/abs/2612.07246)

**<font color=#1a73e8>作者：</font>** Tianchen Wang, Xiaoyang Liu, Zheng Chen 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Large-scale pretrained generative models offer rich image priors for motion deblurring, yet faithfully reconstructing the underlying sharp image remains challenging. Coarse semantic conditioning can leave local structures under-constrained, while latent compression can weaken the spatial information required for accurate pixel reconstruction. We propose PLID, a one-step deblurring framework that combines structurally guided latent restoration with pixel-level residual refinement. Built upon a pretrained multimodal diffusion transformer, PLID introduces DINO-based Structural Guidance (DSG), which predicts sharp-image DINO features from blurry observations to provide target-aligned semantic and structural guidance for latent restoration. Conditioned on the restored latent, our Latent-Conditioned Patch-to-Pixel Refinement (LPPR) module takes the original blurry image as input and predicts an RGB residual to refine the decoded reconstruction. Its patch-to-pixel refinement combines regional blur context with spatially aligned pixel-wise corrections, enabling efficient fine-detail recovery at the original image resolution. Experiments show that PLID outperforms all evaluated pretrained diffusion baselines on full-reference metrics, while matching or surpassing other state-of-the-art restoration methods in perceptual quality and maintaining low inference latency.

---


### 148. [Likelihood Is Not Sample Quality: Correcting Generative Model Scores for Local Entropy across Text, Images, and Proteins](https://arxiv.org/abs/2612.07252)

**<font color=#1a73e8>作者：</font>** Francesco Calvanese, Jorge Fernandez-de-Cossio-Diaz, Lorenzo Rosset 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Generative-model likelihood is often implicitly interpreted as a global measure of sample quality. Yet, a puzzling observation is that equally valid samples from different regions of a data distribution often have systematically different likelihoods, breaking the correspondence between likelihood and quality. We show that this is generally expected whenever data-space regions carrying comparable probability mass have different accessible volumes. Raw likelihood therefore conflates sample quality with local multiplicity of plausible states. Framing this phenomenon in a statistical physics perspective, we propose an entropy-corrected likelihood score, which is naturally interpretable as a local, pointwise free-energy. We show that this score improves the selection of high-quality samples, in energy-based, autoregressive, and diffusion models, across images, text and protein datasets, whereas likelihood-based ranking prefers samples in low-entropy regions, regardless of their quality. In all cases, valid samples fall along an approximately linear energy-entropy band. Our work thus provides a simple, broadly applicable and interpretable approach to the difference between sample quality and likelihood in generative models.

---


### 149. [Characterizing the Aesthetic Defaults of Generative Image Models](https://arxiv.org/abs/2612.07254)

**<font color=#1a73e8>作者：</font>** Maty Bohacek, Raina Panda, Daniel Fein 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Contemporary text-to-image (T2I) models are widely observed to exhibit a recognizable, model-specific look even when prompted without stylistic instruction (e.g., the so-called ``Midjourney look''). However, this default aesthetic has not been explicitly characterized; existing T2I evaluations measure realism, prompt adherence, or pairwise preference, but do not describe what that look actually consists of. We address this with LouvreSAE, a sparse autoencoder over CLIP image embeddings with a vocabulary of ~800 interpretable aesthetic concepts (e.g., brushwork, lighting, and texture), and LatentAesthetic, an evaluation methodology that uses it to estimate each generator's default aesthetic as a profile over these concepts under content-controlled, style-neutral prompts. This default aesthetic can be used to compare each model to reference image distributions (from painterly art to photorealistic imagery) and to other models, as well as to track it across version releases. We apply LatentAesthetic to 26 generators released over four years and show that each has a stable, distinctive profile, that all of them are closer to lifestyle and editorial photography than to art-historical imagery, and that model families are converging on a shared aesthetic. Code, weights, and data are available at this https URL for the evaluation of future models.

---


### 150. [SpoTTA: Precise Event Spotting Through Practical Test-Time Adaptation](https://arxiv.org/abs/2612.07256)

**<font color=#1a73e8>作者：</font>** Ahmad Sait, Shyma Alhuwaider, Merey Ramazanova 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> The task of precise event spotting consists in locating the exact frames at which events occur in a long, untrimmed video. Across a realistic dataset of historical football footage, visual shifts caused by new camera viewpoints, environmental conditions, athlete genders and broadcast technology can hinder spotting performance. Moreover, when events are sparse throughout the game, self-training can reinforce biased predictions toward the dominant background class. To address these limitations, we propose SpoTTA, a practical test-time adaptation framework for precise event spotting that addresses continuous visual drift and extreme event sparsity. SpoTTA introduces (1) a confidence-gated action-clip memory bank that concentrates the self-training signal on the sparse event clips, (2) an adaptive source-free batch-normalization tether that pulls the running normalization statistics near their frozen source values, and (3) a drift-adaptive teacher update scheduler. We evaluate SpoTTA on an historical World Cup dataset HistWC that covers three decades of naturally shifting football broadcast, with frame-level header annotations. Our results show that SpoTTA robustly handles a long stream of era transitions and distribution shifts without collapsing, raising average tight mAP from the unadapted source model's performance of $48.03$ to $52.02$, enabling consistent automated analysis of historical football footage.

---


> [!TIP]
> 当前位于：**101-150**（第 3/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | **101-150** | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-264](./part-06.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
