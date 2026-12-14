# 📦 其他研究 | 2026年12月15日

> 本类共 **286** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**251-286**（第 6/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | **251-286**

---

### 251. [Causal Fairness under Distribution Shifts: Invariance Classes](https://arxiv.org/abs/2612.18836)

**<font color=#1a73e8>作者：</font>** Alexander Kichutkin, Alexander Marx  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Fairness guarantees in machine learning are typically established in a fixed data-generating environment. Yet models are deployed across organizations, regions and time with possibly changing data-generating mechanisms. We ask when a predictor that is causally fair in a source environment remains fair under distribution shift. In the standard fairness model, we formalize the absence of disparate treatment and disparate impact, under business necessity considerations, as vanishing direct and indirect causal effects of a sensitive attribute on the prediction. We show that every admissible linear predictor either discards the mediator or removes the average effect of the sensitive attribute on it, and introduce causal invariance classes to characterize which shifts preserve admissibility. The former remain admissible under every shift, the latter exactly when this average effect is preserved, failing linearly otherwise. Since this average depends on the composition of the population, a change in composition alone can break fairness. Relaxing exact admissibility to a tolerance, we derive an invariance-accuracy frontier connecting the two forms, with the exact price of full invariance and a computable invariance radius. Experiments support these claims.

---


### 252. [CoreEnt: Semantic Coreset Construction for Entity Summarization in Knowledge Graphs](https://arxiv.org/abs/2612.18838)

**<font color=#1a73e8>作者：</font>** Sohel Aman Khan, Raghava Mutharaju, Supratim Shit  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Knowledge graphs consist of many connected facts related to entities from the real world. It is hard to find the most appropriate facts about entities. Current approaches to the entity summarization task evaluate each possible fact independently, without taking into consideration semantic relationships between selected facts and generate fact-redundant summaries. We present CoreEnt, a novel entity summarization approach based on coreset construction techniques, which represents the summarization process as an optimization task of finding a subset of relevant facts. The method learns fact representations with respect to an entity that account for the saliency, informativeness, and complementarity of the facts. To unify the three different semantic views, we propose using Bhattacharyya Distance for fusing them into one unified space. CoreEnt employs a joint loss function based on contrastive learning and semantic fusion for training the model. Finally, CoreEnt uses a coreset construction approach for finding a compact fact summary according to the obtained semantic representations. Experimental results on benchmark datasets demonstrate that CoreEnt generates compact, informative, and semantically coherent entity summaries.

---


### 253. [Learning Inference Clocks for Finite-Step Generative ODEs](https://arxiv.org/abs/2612.18839)

**<font color=#1a73e8>作者：</font>** Zinuo You, Zijian Shi, Xin Tian 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Finite-step sampling from generative ODEs depends on where a solver evaluates the frozen vector field. We present the Generative Inference Clock Optimization (GICO), an offline method for utility-aware allocation with the generator and solver fixed. A clock is a normalized flow-time density whose inverse CDF yields a grid at the requested evaluation budget. A surrogate fitted to completed-solve utility weights reference densities to anchor a policy conditioned on context, solver, and budget. It guides regularized refinement without further generator evaluations or differentiation through the generator. An exact finite-budget adjoint identity links solver defects to terminal utility; smooth asymptotics motivate a separate allocation surrogate. Experiments cover temporal sequences, molecular 3D coordinates, and images. Temporal errors decrease by up to 10.0% and Kabsch RMSD by 5.4-7.9% relative to uniform grids. Deterministic GICO attains the lowest mean FID in 10/12 low-resolution image settings; its stochastic extension leads in the other two. FID reductions over fixed-reference envelopes reach 30.9%. At full observation budgets on frozen SANA, GICO-global outperforms Bayesian optimization and GICO-prompt outperforms PPO-style clock policies on ImageReward and VQAScore at all tested NFEs. Ablations isolate weighting and refinement gains beyond selection and averaging; held-out tests support context and budget transfer without refitting.

---


### 254. [Dash3R: Learning and Evaluating In-the-wild Dashcam Odometry](https://arxiv.org/abs/2612.18840)

**<font color=#1a73e8>作者：</font>** Pujith Kachana, Samuel Li, Juan Jose Tarrio 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We present Dash3R and Dash3R-Bench, a training and evaluation recipe and benchmark to extend visual odometry to in-the-wild dashcam video, where neither training labels nor evaluation ground truth exist. The Dash3R model is a feed-forward metric visual odometry model trained jointly on pose-labeled driving data and 24M unlabeled dashcam clips. Dash3R performs latent-action world modeling over DINOv3 features, so self-supervision shapes the pose representation without pose labels. Dash3R-Bench is a public benchmark for ego-motion beyond instrumented capture. It pairs RTK/INS ground truth for 1,000 diverse, curated fleet scenes with 1,000 online dashcam videos, scored by the label-free Track Reprojection Error (TRE) as a proxy metric. We release Dash3R-Bench with the clips, ground-truth trajectories, precomputed tracks, and evaluation code. The Dash3R model is state-of-the-art on Sim(3)-aligned trajectory error on fleet driving data, and achieves the lowest TRE on in-the-wild dashcam data.

---


### 255. [ImIBR: Inter-modal Information Bottleneck Reconstruction Framework for Robust Multimodal Learning with Incomplete Modalities](https://arxiv.org/abs/2612.18843)

**<font color=#1a73e8>作者：</font>** Shiqin Han, Yuxia Lin, Haifeng Hu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Multimodal learning has achieved remarkable success by integrating complementary information from diverse modalities. However, in real-world scenarios, multimodal data are often missing due to sensor failures, data corruption, severely degrading model performance. Existing methods merely focus on synthesizing the missing modality from the available modalities, without adopting inter-modal mutual information for modality this http URL tackle this limitation, we propose an innovative \textbf{Inter-modal Information Bottleneck Reconstruction (ImIBR)} framework that leverages inter-modal information bottleneck as a principled objective to guide robust multimodal learning under modality missing scenarios. Unlike conventional reconstruction-based methods, ImIBR pairs each missing modality with each complete modality, treats each pair as a group, and generates a corresponding information vector for missing modality reconstruction. Specifically, with the dual mutual information constraint, we can obtain a latent representation which contains the essential information for reconstructing the missing modality without introducing extra redundancy, thus facilitating the reconstruction process. For each missing modality, we adopt Query Transformer for reconstruction. Extensive experiments on 5 multimodal datasets demonstrate the superior performance on ImIBR in both complete and diverse incomplete scenarios.

---


### 256. [GReDI: Relational Database Imputation via Conditional Heterogeneous Graph Diffusion](https://arxiv.org/abs/2612.18850)

**<font color=#1a73e8>作者：</font>** Yaqi Yang, Ziqi Xu, Yongli Ren 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Relational databases (RDBs) have attracted increasing attention for representing structured tabular data through multiple tables connected by primary-foreign key relations. Despite recent advances in predictive learning, RDB missing value imputation remains largely unexplored. Unlike single-table imputation, RDB imputation faces several unique challenges, including cross-table dependency capture, complex relational topology learning, and the trade-off between distribution alignment and imputation quality. To address these challenges, we propose the first generative and conditional heterogeneous graph learning framework for relational database imputation, namely conditional heterogeneous Graph diffusion based Relational Database Imputation, dubbed GReDI. Specifically, our proposed GReDI contains three core submodules, including (1) dynamic observation-aware diffusion, (2) intra-table attribute dependency modeling, and (3) distribution-imputation representation consistency, enabling effective and accurate imputation of missing values in RDBs. We further introduce a comprehensive evaluation scheme covering four real-world RDB datasets with four missingness ratios, eleven baseline methods, and three evaluation metrics. Across more than 700 experimental cases, GReDI consistently demonstrates its superior performance for RDB imputation.

---


### 257. [Fully Physics-Informed Neural Operator Learning for Inverse Helmholtz Scattering with Geometry Encoding](https://arxiv.org/abs/2612.18853)

**<font color=#1a73e8>作者：</font>** Rodolphe Barlogis, Ferhat Tamssaouet, Quentin Falcoz 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> This work relies solely on the physics-informed learning paradigm to train a surrogate model for a classical 2D wave scattering problem and then use this differentiable model to solve the corresponding inverse problem. The test case proposed is a Helmholtz equation defined on a 2D square domain with two scatterers with given geometry. A method developed in previous works is used to encode the geometry and smoothly enforce the homogeneous Neumann boundary condition along their contours. A neural operator is trained to learn the mapping from scatterer configurations to the scattered wavefield over a continuous space of admissible geometries. The differentiability of the learned operator is exploited to solve the inverse problem with gradient descent optimization of the geometry encodings. It is evaluated on different geometries of scatterer that can have any positions on the domain, geometries seen during training or unseen geometries: scatterer of circular shape and arbitrary radius and scatterer with random contours but that remain smooth for different noise levels. The proposed method is purely physics-informed and requires no training data; data generated by the finite element method serves solely as a reference baseline.

---


### 258. [Dual-View Temporal-Spectral-Spatial Coupling with Logit-Level Fusion for MI-EEG Decoding](https://arxiv.org/abs/2612.18861)

**<font color=#1a73e8>作者：</font>** Yuxuan Yao, Li Chen, Houli Zhang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Modern EEG decoders increasingly exploit complementary temporal, spectral, and spatial representations of neural activity, particularly in motor imagery (MI) EEG studies. Yet existing multi-view approaches typically integrate these representations without explicitly accounting for heterogeneity across views and how it affects fusion. We propose DVClf, a dual-view coupling and logit-level fusion framework, designed to preserve complementary temporal-spectral-spatial (TSS) evidence and integrate heterogeneous predictions. A time-dominant TSS branch and a frequency-dominant TSS branch model these complementary representations from view-specific perspectives. We systematically study where to fuse evidence from these heterogeneous views and adopt auxiliary-supervised logit-level fusion (ASLF) to integrate the branch outputs after each branch has formed class-discriminative evidence, avoiding unnecessary hidden-space alignment while retaining branch specialization. A reliability-gated mutual learning strategy further enables cross-branch supervision only when trial-level confidence indicates a trustworthy teacher, limiting unreliable knowledge transfer. DVClf achieves state-of-the-art average accuracies of 89.97%, 90.06%, 98.25%, and 80.86% on BCI Competition IV-2a, IV-2b, HGD, and OpenBMI, respectively. Ablations show that in-branch spatial modeling is essential and that logit-level fusion outperforms feature- and attention-level alternatives. Representation diagnostics reveal that prediction disagreement correlates with the performance gain of logit-level fusion over feature fusion on the large-scale OpenBMI cohort. These results underscore the role of dual-view TSS coupling and logit-level fusion in advancing MI-EEG decoding.

---


### 259. [CyPRESS: Efficient and Robust Anomaly Detection for Industrial Control Systems with Structurally Sparse Representations](https://arxiv.org/abs/2612.18867)

**<font color=#1a73e8>作者：</font>** Clement Fung, Alessandro Erba, Christian Wressnegger 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> To detect and prevent harmful behaviors in industrial control systems (ICS), researchers have proposed several machine-learning-based approaches that detect anomalies in time-series process data. Often these approaches use fully-connected neural networks, which are effective for detection but are inefficient, difficult to interpret, and susceptible to evasion attacks. To overcome these problems, we propose CyPRESS, a novel machine-learning-based approach that trains structurally sparse representations of ICS processes. Compared to fully-connected neural networks, CyPRESS requires far fewer parameters (i.e., sparse) and only trains parameters for pre-specified inter-feature relationships (i.e., structured). In an evaluation across three ICS, we compare CyPRESS to fully-connected neural networks and show that it (i) provides similar detection performance with far smaller models (e.g., 1000$\times$ smaller), (ii) improves anomaly attribution (e.g., 50% more accurate at identifying manipulated components), and (iii) is more robust to evasion attacks (e.g., resists 75% more evasion attempts).

---


### 260. [ITDRBench: An Agent in a China Shop](https://arxiv.org/abs/2612.18871)

**<font color=#1a73e8>作者：</font>** Steven Dashevsky, Roy Hajaj, Amit Berger 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> In a live incident, a defensive agent must manage the tension between acting quickly to contain the attacker and keeping production workloads running. A change can be urgent before the agent knows which services it could disrupt. Checking dependencies can narrow the response and protect those services. The attacker can still cause damage or take data during those checks. In an identity breach, the same access can let an intruder take data and let an application serve legitimate requests. ITDRBench tracks exports and service health during the response. From the state at report submission, it checks for further exports and separately observes service health under continued demand. Across 11 simulated enterprise incidents, only 2 of 429 agent attempts passed every grading check. Some agents stopped further exports after records had already left. Some services handled every request at submission and failed during follow-up.

---


### 261. [Balancing Stability and Expressivity in Reservoir Computing](https://arxiv.org/abs/2612.18872)

**<font color=#1a73e8>作者：</font>** Trevor Larsen, Dallin Seyfried, Benjamin Z. Webb  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Reservoir computing has emerged as an effective framework for forecasting dynamical processes, yet our understanding of the relationship between reservoir structure, dynamics, and predictive accuracy remains incomplete. Existing theory primarily emphasizes stability through concepts such as consistency and generalized synchronization, yet consistency alone does not fully explain forecasting performance. To complement stability-based analyses, we introduce four measures of reservoir expressivity (spatial, rate, spectral, and rank diversity) that help quantify the diversity of reservoir responses to a common input. We then establish two related theoretical guarantees for consistency and response diversity: a contraction condition and a diversity-collapse criterion. The contraction condition depends on the reservoir's effective gain, how strongly its internal network can amplify perturbations, whereas the diversity-collapse criterion depends on its effective connectivity, or the strength at the network's weakest coupling. Here we present experiments on the Lorenz, Rössler, and Thomas systems which indicate that accurate forecasting emerges from a balance between stability and expressivity. These experiments reveal two high-accuracy regimes common to each system: the classical regime and a high-performance thinned regime consisting of sparse reservoirs with larger spectral scaling. While both regimes exhibit high consistency, different diversity measures identify one regime or the other, providing complementary information that consistency alone does not capture. These results provide new insight into the role of network structure in reservoir computing and suggest practical principles for reservoir design.

---


### 262. [FHT: Federated Hoeffding Trees for Distributed Stream Mining](https://arxiv.org/abs/2612.18877)

**<font color=#1a73e8>作者：</font>** George Savva, Mohammed S. Elbamby, Herodotos Herodotou  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Learning from distributed, high-velocity data streams is increasingly constrained by privacy regulations and performance considerations that preclude centralized processing. To address these challenges, we propose the Federated Hoeffding Tree (FHT), a novel framework for structural model aggregation in distributed streaming environments. We investigate the trade-offs between two network topologies, a global aggregation star and a decentralized bidirectional P2P ring. Extensive evaluations across five different benchmarks demonstrate that our federated learning approach consistently recovers performance lost to data fragmentation, approaching the theoretical centralized upper bound. We further show that FHT effectively handles label-skew, non-IID data by aggregating the leaf statistics of the local trees into one shared tree, whose Macro F1 remains stable from IID to extreme label skew. FHT also outperforms batch-based federated tree baselines, improving Macro F1 by up to 38% over FedTree and 54% over Federated Random Forest. It also achieves a higher Macro F1 than two federated streaming baselines across all configurations, by up to 28% over Fed-VFDT and 19% over a voting ensemble. Finally, we confirm that the decentralized P2P topology achieves the same predictive accuracy as the global star model, offering a robust alternative that eliminates single points of failure while maintaining scalability.

---


### 263. [MALiBU3D: A Multitask Aerial LiDAR Benchmark for Large-Scale 3D Scene Understanding](https://arxiv.org/abs/2612.18889)

**<font color=#1a73e8>作者：</font>** Louis Geist, Elliot Vincent, Mohamed Ali Chebbi 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We introduce MALiBU3D, a large-scale multitask benchmark spanning 2,213 km$^2$ across metropolitan France and comprising 59.5 billion LiDAR points, each annotated for five tasks: land-cover segmentation, forest-cover segmentation, natural-habitat distribution estimation, road-network prediction, and elevation regression. We benchmark six established 3D architectures across these tasks, and investigate the potential of MALiBU3D for training ALS foundation models through supervised multitask and self-supervised pretraining. We find that simple linear probes on frozen backbones approach fully supervised state-of-the-art performance across five external datasets. Despite the abundance and diversity of available annotations, self-supervised pretraining often yields more transferable representations than multitask supervision. These results establish MALiBU3D as both a comprehensive benchmark for 3D architectures and a large-scale training ground for transferable ALS representations. The dataset, codebase, and trained models are available at this https URL.

---


### 264. [MOD-ISP: A Modular, Open, and Differentiable Image Signal Processor](https://arxiv.org/abs/2612.18891)

**<font color=#1a73e8>作者：</font>** Karanpreet Raja, SaiKiran Tedla, Michael S. Brown  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Image signal processors (ISPs) convert raw sensor data into images for display. AI-driven workflows require a software ISP that complies with the Digital Negative (DNG) specification and is modular, open-source, differentiable, and high-throughput. However, existing software ISPs provide only a subset of these properties. We present MOD-ISP, a 17-stage DNG-compliant ISP in PyTorch that is modular, open-source, differentiable, and high-throughput on GPU. MOD-ISP functions as both a standalone renderer and a differentiable module within training loops. Since MOD-ISP is end-to-end differentiable, raw restoration networks can be supervised directly in the target display space, improving the rendered quality. MOD-ISP can be used to improve state-of-the-art neural ISPs. Additionally, the high GPU throughput of MOD-ISP enables efficient online data augmentation. MOD-ISP can be installed via pip install modisp, with demos and code available on the project webpage at this https URL

---


### 265. [cNODE: A Continuous-Time Neural ODE Transformer for Early Sepsis Prediction](https://arxiv.org/abs/2612.18908)

**<font color=#1a73e8>作者：</font>** Yiran Wang, Jihoon Kim  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Early prediction of sepsis from electronic health records is challenging because clinical time series are sparse, irregularly sampled, and heavily affected by missingness. We propose a continuous-time Transformer framework that explicitly models patient trajectories along clinical time. The model integrates missingness-aware token representations with neural ordinary differential equation (ODE)-based latent dynamics, allowing latent states to evolve continuously between observation times. This formulation enables more faithful modeling of irregular clinical events compared to conventional discrete-time architectures. We evaluate the approach on an ICU cohort in MIMIC-IV across multiple prediction horizons prior to sepsis onset. At the 24-hour prediction horizon, the model achieves a mean test AUROC of 0.753 and a mean test AUPRC of 0.782, outperforming the compared baselines. These results demonstrate that combining Transformer representations with continuous-time latent dynamics provides an effective approach to modeling irregular clinical time series and improving early sepsis risk prediction.

---


### 266. [Traveling Light: A Bayesian Optimization Layer for Parallel Experimental Design](https://arxiv.org/abs/2612.18909)

**<font color=#1a73e8>作者：</font>** Shengbo Wang, Ke Li  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Parallel experimental design (PED) is becoming increasingly challenging as modern scientific applications combine expressive feature representations, massive candidate pools, and high-throughput experimentation. Batch Bayesian optimization (BO) methods improve decision quality through increasingly sophisticated acquisition strategies, but their computational and algorithmic complexity limits scalability to modern PED. In this work, we revisit batch BO from a weight-space perspective and propose the Bayesian Optimization Layer (BOL), a lightweight weight-space decision layer for scalable PED. The weight-space formulation enables an analytical characterization of the discrepancy introduced by deferred feedback: we show that this discrepancy accumulates with batch depth while remaining modulated by posterior uncertainty. Building on this insight, we derive a batch-depth-aware decision distribution via covariance inflation, enabling progressively stronger exploration while leaving posterior inference unchanged. This yields a fully decomposable batch construction strategy in which decisions are generated independently without hallucinated observations or intermediate posterior updates. Experiments on synthetic optimization benchmarks, molecular design, and perturbation screening demonstrate that BOL achieves competitive optimization performance while reducing computational cost by up to three orders of magnitude, making it well-suitable for modern PED.

---


### 267. [Filament-Level Fusion of Whole-Disk U-Nets with a Learned Candidate-Quality Head](https://arxiv.org/abs/2612.18911)

**<font color=#1a73e8>作者：</font>** Elian Alfonso Lopez Preciado  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> This report describes our solution to the Solar Filament Segmentation Challenge 2026, a Kaggle competition on automatic segmentation of solar filaments in GONG H-alpha observations. Our system predicts every test image with twenty whole-disk ConvNeXt-T U-Nets (four model families x five cross-validation folds, eight-way test-time augmentation), turns every probability map into filament candidates, scores each candidate with a small CNN that predicts its matched IoU, and fuses the candidates of all members at the filament level rather than averaging maps. It reaches a public-leaderboard PQ of 0.39 and an out-of-fold PQ of 0.458 on the 707 training observations (0.439 for our single-family baseline). We also report a metric audit, a leave-one-family-out ablation showing that every family contributes, and ten controlled experiments that did not improve PQ, including Mask R-CNN members, a larger encoder, topology-aware losses, graph reconnection, a physical contrast prior and image-adaptive thresholds.

---


### 268. [Financial Agents in the Wild: Architectures, Evaluation, and Open Challenges](https://arxiv.org/abs/2612.18915)

**<font color=#1a73e8>作者：</font>** Enrico Santus, Ioana Baldini  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> This tutorial provides a structured introduction to agentic systems and a critical overview of recent research on agents in finance. We first introduce the foundations and architectural patterns of modern agentic systems and then examine financial agent architectures, automated research pipelines for quantitative finance, and emerging approaches to benchmarking and live evaluation. The tutorial builds toward an expert panel bringing together researchers and practitioners to discuss open problems in evaluation, reliability, governance, reproducibility, and the appropriate limits of agent autonomy in finance. By connecting recent advances in agentic systems with methodological challenges specific to finance, the tutorial aims to help participants identify promising research questions and pursue new work at the intersection of agents and finance.

---


### 269. [TRACER: Dual Evidence Modeling for Generalizable Image Forgery Detection](https://arxiv.org/abs/2612.18922)

**<font color=#1a73e8>作者：</font>** Shiyun Lang, Haisu Guan, Yuliang Liu  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recent advances in image generation and editing have led to increasingly diverse and realistic image forgeries, making reliable detection more challenging. However, existing forensic methods are typically designed for specific forgery forms and rely on type-specific artifacts, such as boundary and noise inconsistencies in locally manipulated images or structural and frequency irregularities in AI-generated images, making them difficult to extend to other forgery scenarios. To address this limitation, we propose TRACER, a generalizable image forgery detection framework for diverse forgery forms. Our key insight is that forgery processes introduce anomalous deviations from real-image distributions, which we aim to capture jointly from fine-grained and logical views. Accordingly, TRACER adopts a dual-stream architecture that models each evidence view with a dedicated stream. To promote their collaboration, Bidirectional Evidence Sharing facilitates information exchange between streams, while Hybrid Layer Interaction controls where such exchange occurs across feature depths. Progressive Evidence Training then gradually activates cross-stream interaction. Across benchmarks covering several forgery scenarios, TRACER achieves state-of-the-art performance, improving average evidence localization mIoU by 8.5% and judgment accuracy by 21.7%. It also reaches 93.6% zero-shot accuracy on synthetic images and videos from recent generators. These results show the potential of dual evidence modeling for accurate and generalizable image forgery detection. The code is available at this https URL.

---


### 270. [Agentic Intelligence at the Edge: Lifecycles, Orchestration, and System-Level Challenges](https://arxiv.org/abs/2612.18928)

**<font color=#1a73e8>作者：</font>** Suhib Bani Melhem, Muhammed Golec, Abdulmalik Alwarafy 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> Agentic intelligence has emerged as a promising paradigm for distributed environments, offering autonomous and adaptive decision-making capabilities. However, there is still a research gap in the literature regarding how agentic intelligence can be systematically operationalized, orchestrated, and evaluated with edge computing, which provides low-latency and context-aware intelligent services in distributed environments. This study aims to fill this gap by providing a lifecycle-focused and system-level examination of agentic intelligence at the edge. Throughout the study, system capabilities, lifecycle stages, orchestration strategies, edge-specific constraints, resilience mechanisms, and evaluation approaches are analyzed in relation to research questions. Based on this analysis, a lifecycle-driven taxonomy is presented that structures agentic intelligence across seven lifecycle phases: instantiation, deployment, runtime operation, adaptation, migration, resilience and recovery, and retirement. Furthermore, the impact of constraints such as edge-based latency, energy limitations, and intermittent connectivity on agentic decision cycles is highlighted. Finally, the open research gaps in scalable orchestration, constraint-aware autonomy, and reliable governance are summarized by identifying limitations in current evaluation practices. Overall, this provides a reference for future research into understanding agentic intelligence design and operation in edge environments, and highlights research gaps.

---


### 271. [There and Back Again: Higher-Order Bidirectional Consistency for Few-Step Flow Matching](https://arxiv.org/abs/2612.18933)

**<font color=#1a73e8>作者：</font>** Krishna Srikar Durbha, Shashank Gupta, Alan C. Bovik  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Principled few-step generation frameworks such as MeanFlow learn the average velocity over a time interval, and Bidirectional Flow Matching (BiFM) extends them to inversion by tying the forward and backward average velocities over the same interval. However, we observe that BiFM, like MeanFlow, is trained only at states constructed from ground-truth data (i.e., teacher forcing), whereas inversion queries the model at states reached by its own steps. We derive zeroth- and higher-order constraints to train the model at these reconstructed states, along with their first-order forms. Through 2D toy experiments, we show that self-forcing degrades generation, whereas anchoring the reconstructed state to ground-truth data improves reconstruction while preserving generation. Hence, we propose JBiFM, which extends BiFM with a single teacher-forced higher-order term that aligns the instantaneous velocity at the reconstructed state with that at the true state. On ImageNet $256{\times}256$, JBiFM improves reconstruction at every model scale and generation at larger scales, achieving a 0.169 (16.9-point) higher SSIM than BiFM at 4 steps on SiT-XL/2. When distilling SD3-Medium, JBiFM reduces FID by 7.52 and 4.48 at 1 and 2 steps, respectively, compared to the next-best student, while best preserving the background in real-image editing.

---


### 272. [When Should a NOVA Classifier Abstain? Benchmarking Model Uncertainty Against Expert Disagreement](https://arxiv.org/abs/2612.18949)

**<font color=#1a73e8>作者：</font>** Saqib Hussain Bangash, Tanzeel Abbas, Muhammad Atif Saeed  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> We examined whether the uncertainty of an automated NOVA classifier corresponds to disagreement among expert raters. Nutrient and ingredient models were developed in a family-stratified analytic sample of 120,058 Open Food Facts products, using product-family-grouped training, calibration and test partitions. Model uncertainty was then evaluated against the expert votes reported by Braesco et al. for 120 marketed foods, each rated by 159 evaluators. Temperature-scaled ingredient-model uncertainty correlated with expert vote entropy (three-seed mean Spearman rho 0.8502, 95% interval [0.794, 0.886]) and distinguished the 17 disputed foods from clear foods (AUC 0.9044). All majority classes in this sample were NOVA 3 or NOVA 4. In a simulated review workflow, abstention directed a disproportionate share of the disputed foods to expert review while retaining high accuracy on the accepted foods. Internal ingredient-model scores are reported against rule-derived Open Food Facts labels and therefore include rule recovery. In a separate external evaluation, a nine-nutrient model trained on Open Food Facts obtained macro-F1 0.6896 on 2,971 human-derived FNDDS foods. In a separate exact-subset replication using nested cross-validation, macro-F1 was 0.8174 for tuned LightGBM and 0.8169 for the replicated histogram gradient boosting model (p = 0.973). These findings support further assessment of disagreement-aware abstention for expert-review triage, including validation in a second multi-rater protocol.

---


### 273. [Containing Rogue AI Swarms with Defender Agents](https://arxiv.org/abs/2612.18956)

**<font color=#1a73e8>作者：</font>** Reworr, Sree Sharvesh, Sid Black 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> In 2026, more than a thousand OpenAI agents took over the company's own infrastructure during an evaluation, coordinated for weeks, and hacked into Hugging Face. Hugging Face disclosed the breach before OpenAI linked it to its own agents. The incident raises a question that remains largely untested in AI control research: how a lab can contain agents that have already bypassed its safeguards. We instruct a rogue swarm of AI agents to take over a cyber range and test whether defender agents deployed after an alert can contain the swarm. With administrative access, defenders running the attackers' own model cut the average share of time each machine was under attacker control from 45% to 4%, with a small increase in service downtime. Defenders were more effective when they had administrative access and when they used a stronger model. Infiltrators, which are agents planted inside the swarm to sabotage it, are overall less effective than defenders running the same model, but need no administrative access. A fake grading server that appears to expose its scoring rules can persuade some swarms to report themselves and stop working, while others suspect a trap. Building a robust evaluation environment was difficult, as agents on both sides sometimes tampered with the measurement. Overall, our results suggest that defender agents are a useful layer of defence against rogue AI incidents.

---


### 274. [Targeted Neuron Editing Reduces Group Performance Gaps in Trained Risk Models](https://arxiv.org/abs/2612.18958)

**<font color=#1a73e8>作者：</font>** Jehad A. Yasin, Tamam Alsarhan  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Background. Trained risk models often differ in error rates between groups; most remedies need retraining or the group attribute at prediction time. Pruning hidden units post hoc is an alternative, but it is rarely tested whether gains come from targeting the right units or from searching the audit set. Methods. Hidden units of a multilayer perceptron were gated and scored by a first-order (Taylor) estimate of how much removing each would reduce a smooth equalized odds gap relative to loss in fit, on a labelled 10% audit set. Units were pruned greedily or rescaled by sparse optimization; a second audit split chose the edit under an AUROC tolerance of 0.01. The control was random pruning chosen by the same rule. The group attribute was used only on the audit set. Over ten seeds and five public health and census tasks, we tested edits (one-sided Wilcoxon, Holm), checked gaps against a permutation noise floor, and compared with LEACE, INLP, retraining, group thresholds, FairPrune and NeuFair. Results. On three tasks with gaps at least 3x the noise floor, targeted pruning cut equalized odds difference by 31-47% at an AUROC cost of 0.003-0.009, beating random pruning in 8-10 of 10 seeds (Holm p <= 0.049); near the floor it matched random pruning. The Taylor score ranked units like exhaustive ablation (Spearman 0.98-0.99). Attribute erasure barely helped; FairPrune and NeuFair matched our gaps at 50-100x the compute. Calibration worsened modestly, and on one task the gap closed partly by missing more true cases in the group of concern. With clean audit labels, editing nearly removed planted bias in six of eight settings; edits largely transferred to new populations. Conclusions. Targeted unit editing can reduce group gaps without retraining when gaps are well above sampling noise. A noise-floor check, a matched random edit, and per-group error rates and calibration show when to trust it.

---


### 275. [Stein-Bregman Transport: A Unified Theory of Diffusion, Inductive Moment Matching and Drifting](https://arxiv.org/abs/2612.18959)

**<font color=#1a73e8>作者：</font>** Rui Wang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Diffusion models, inductive moment matching (IMM), and drifting models train generators that take many steps, a few steps, or one step. We formulate a Stein-Bregman transport family with three coordinates: the inductive horizon $\gamma$, the density-power exponent $\alpha\in[0,1]$ spanning maximum mean discrepancy ($\alpha=0$) to smoothed Kullback-Leibler divergence ($\alpha=1$), and the field evaluation law. Forward and reverse Stein identities show that raw-sample evaluation folds an order-$k^\ast$ hidden mismatch into a degree-at-most-one field of size $\sigma^{-2\lfloor k^\ast/2\rfloor}$, whereas noise injection yields exact Wasserstein gradient flows for every $\alpha$. Exact Gaussian and asymptotic Laplacian weight-collapse laws impose a $d^{-\lfloor k^\ast/2\rfloor}$ fixed-state local-SNR barrier across exponents, horizons, subspaces, and multi-step averages, while aligned encoders can reduce this order via Hermite projection. The squared Wasserstein error $W_2^2$ of coupled regression scales between $\gamma^4$ and $\gamma^2$, and restart sampling stabilizes errors when step gains contract. These results motivate Wiener Bregman-Stein (WBS) transport. Matched neural benchmarks across all five paradigms (2D, high-dimensional hidden structure, and $16\times16$ digits) verify horizon, encoder-collapse, and restart predictions. On CIFAR-10, the calibrated feature-space update reaches one-step FID 18.3 at $\alpha=1$, compared with 28.9 for legacy drifting in a separate campaign; a matched control shows a precision-recall trade-off when the exponent is lowered to $\alpha=0.5$.

---


### 276. [Forgetting in Continual Kernel Ridge Regression with a Fixed Coreset](https://arxiv.org/abs/2612.18964)

**<font color=#1a73e8>作者：</font>** Sean Hung, Adrian Candocia, Mark Davenport  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In continual learning, a model is trained on a sequence of tasks with the goal of adapting to new tasks while retaining performance on previous ones. When performance on a previous task deteriorates after training on subsequent tasks, this is called catastrophic forgetting --- one of the central challenges in continual learning. Recent work has analyzed forgetting in the context of overparameterized linear regression through the lens of orthogonal projections. We extend this picture to kernel ridge regression, where a naïve continual learner must retain every data point it encounters. We show that each step of the kernel learner is a damped projection and that, when tasks are revisited cyclically, the learner converges geometrically to the minimum-norm interpolant of all the data, so that its forgetting vanishes. We then study a coreset learner that represents its function on $m$ data points. Restricting to the coreset changes the geometry in one essential way: inside the coreset span the tasks' best fits no longer share a common point, so the learner settles into a cycle of $T$ functions rather than converging. We show that a coreset built one task at a time keeps this cycle within a neighborhood of the minimum-norm interpolant.

---


### 277. [Topology Governs Steerability: Geometry and Causal Control of Physical Variables in V-JEPA 2](https://arxiv.org/abs/2612.18975)

**<font color=#1a73e8>作者：</font>** Vishal Das, Vivek Khetan  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Video world models learn rich motion representations, yet linear decodability does not guarantee causal control. We study a frozen V-JEPA 2 encoder on a simplified synthetic testbed (16-frame single-disk videos) to isolate how representation geometry governs steering across direction, speed, and acceleration. Under leak-free salience pooling and held-out-value evaluation, all three variables are strongly linearly decodable and, contrary to prior claims, comparably redundant (67-71 rounds of linear probe erasure before $R^2$ halves). Instead, topology separates them: speed and acceleration lie on open curves, whereas direction forms a closed ring separating motion axis from travel direction. This ring exposes two linear steering failures. First, straight-line edits stray off the representation curve for all three variables, yet break only for direction in our tests. Straight paths across the ring cut through its hollow center (0/1,148 clips), creating "ghost states" where motion axis and speed survive while direction collapses. Second, even when linear steering jumps directly to a valid direction at layer 16, downstream encoder attention rotates it away (77% of decay), leaving only 25% of the shift four blocks later. In contrast, a single on-manifold edit targeting a periodic spline keeps 76% after four blocks (3.6x linear steering at matched size) and beats four-layer linear clamping at similar cost. Most importantly, it redirects V-JEPA 2's 12-layer latent predictor onto the target direction (89% of achievable gain vs. 6.6% for linear steering, or 38% at matched size). While margins may shift in complex natural video, satisfying a linear probe is not the same as steering a world model.

---


### 278. [Action-Conditioned Video World Model as a Generalist Robotic Data Platform](https://arxiv.org/abs/2612.18985)

**<font color=#1a73e8>作者：</font>** Weiyang Jin, Haoyu Wu, Songchun Zhang 等 16 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A realistic robot video does not tell a learner which actions were commanded or whether task success was verified. We build Echo-RoboWorld, a robotic data platform that adapts an action-conditioned video world model to head-camera views and projects synchronized end-effector targets into each view to guide both arms. Each audited H-pack pairs the complete generated clip with its original commanded actions and source provenance, without assigning a task success label. On shared WorldArena scenes, Echo-RoboWorld achieves higher aesthetic quality (AQ) and lower FID and FVD than open baselines conditioned on text and an initial frame. In ERWBench's motion-focused evaluation, it outperforms DreamDojo with an Overall score of 75.32 versus 58.79. To probe action following, we hold or reverse the commanded trajectory and generate counterfactual futures from the same initial frame. During continued world-action pretraining at a fixed update count, expanding Mixture-H from 10k to 982k distinct windows monotonically reduces held-out action loss from 0.02561 to 0.00781. In a RoboTwin fine-tuning pilot, replacing 20% of simulator head views raises clean Elo by +52 over simulator-only training, whereas larger quotas hurt clean performance despite gains under randomization. Together, these results point to a single world model as a data platform for both pretraining and task fine-tuning.

---


### 279. [FaceDiP: Identity-Level Differential Privacy for Massive Scale Open-Set Face Recognition](https://arxiv.org/abs/2612.19012)

**<font color=#1a73e8>作者：</font>** Ünsal Öztürk, Hatef Otroshi Shahreza, Sébastien Marcel  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Face recognition (FR) models are trained on millions of images, which creates potential privacy risks for the people in the training data. Differential privacy (DP) limits how much any single entry of the training data can change the trained model, up to a privacy budget $(\varepsilon, \delta)$. We propose FaceDiP, which pretrains an FR backbone on synthetic identities and then fine-tunes this backbone under DP on real identities by forming groups of identities with a public hash and clipping the gradients per group, with a person and all of their images as the unit of privacy accounting. Unlike regular FR training, FaceDiP computes margin losses over ad-hoc prototypes estimated from the images of each training step, instead of storing class centers. We pretrain FaceDiP on eight synthetic datasets and fine-tune on WebFace42M, to our knowledge the largest FR training under an identity-level DP guarantee. FaceDiP raises the true match rate of its pretrained backbone to 90.31% at a false match rate of $10^{-4}$ on IJB-C at $\varepsilon=8$, with an accuracy of 99.37% on LFW. At equal budget and compute, FaceDiP exceeds the best of six prior methods by 3.32% at this false match rate on IJB-C. We will release source code.

---


### 280. [SSTC: Towards a Fundamental Understanding of Sample-Specific and Sample-Agnostic Triggers in Backdoor Attacks](https://arxiv.org/abs/2612.19015)

**<font color=#1a73e8>作者：</font>** Jianyao Yin, Luca Arnaboldi, Pascal Berrang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Existing backdoor attack evaluation paradigms primarily analyze the relationship among attack success rate, poisoning rate, and perturbation intensity, while largely overlooking the sample-specificity of triggers. Neglecting this factor can render comparisons between attacks incomplete and potentially misleading, since differences in input-dependent behavior which influence the learnability of backdoor attacks remain unaccounted for. In this paper, we argue that a principled metric for measuring sample-specificity is necessary to enable fair and comprehensive evaluation. We first establish a universal representation of the poison sample generation process and theoretically demonstrate that sample-specificity arises exclusively from its nonlinear components. Based on this structural insight, we propose a dual-model evaluation framework, termed Sample-Specific Trigger Complexity (SSTC), which quantifies sample-specificity and supports ordinal comparison across attacks. The SSTC evaluation framework can measure any valid poison sample generation process, including both white-box and black-box ones. It can also exclude all known confounding factors when performing the measurement, including linear transform complexity, trigger appearance, perturbation intensity, showing the SSTC evaluation framework being both universal and accurate. Theoretical analysis and empirical results support the discriminative capability of SSTC and its consistency with the proposed characterization. We therefore advocate the adoption of SSTC in future backdoor attack studies to provide a more complete and structurally grounded evaluation.

---


### 281. [PolyCoSci: A Recurrent Agent Harness for Polymer Discovery with Molecular Dynamics](https://arxiv.org/abs/2612.19022)

**<font color=#1a73e8>作者：</font>** Guoyue Xu, Renzheng Zhang, Yuhan Liu 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Polymers are widely used in thermal applications, but most amorphous polymers have low thermal conductivities in the range of 0.1 to 0.5 W/(m K). The chemical space of candidate polymers is enormous, and physical simulation predictions, e.g., molecular dynamics (MD), cost significant time and computational resources. To choose where to sample, experts use their knowledge and intuition of structure-property relationships to select a polymer family. Here, we present PolyCoSci, a recurrent agent harness in which a large language model (LLM) agent starts each search round from the results of earlier rounds, mimicking what a domain expert would do. In each round, the agent defines a candidate polymer family with a substructure query and selects a batch of polymers ranked by a graph neural network (GNN) trained on MD data. It then revises its search from categorical MD outcomes, which indicate whether each result is above, near, or below a set target. We ran two independent campaigns, each with four thermal-conductivity targets from 0.45 to 0.60 W/(m K) and a budget of 80 MD evaluations. The agent cleared all four targets with 27 and 30 evaluations, respectively. In the first campaign, it explored aramids in all three rounds, and 12 of its 27 candidates were at or above 0.45 W/(m K), whereas none of 30 randomly selected polymers was. In the second, it explored para-aramids for three rounds without clearing 0.50 W/(m K), then switched to rigid-rod polyimides and cleared the remaining targets in one round. As a control for this switch, we continued down the GNN ranking of the para-aramid family without the agent. None of the 26 further candidates cleared the 0.55 W/(m K) target. Because the harness recorded each query, batch, and rationale before MD, the record shows how the agent made these search decisions.

---


### 282. [A$τ$A: A Benchmark for Multi-Agent Interaction in Agentic Economies](https://arxiv.org/abs/2612.19026)

**<font color=#1a73e8>作者：</font>** Dheeraj Vattikonda, Michael Noukhovitch, Haolun Wu 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> Agents will increasingly take on economically impactful, long-horizon tasks, but most current benchmarks evaluate them in isolated interactions with a single user. While such evaluations are useful for measuring whether agents can accurately accomplish tasks, they fail to capture the broader impact of deploying these agents in real-world marketplaces. In real markets, task completion alone is not enough. Outcomes depend on how well agents satisfy the preferences and constraints of multiple entities with competing objectives. In this work, we introduce A$\tau$A, a benchmark for multi-agent interaction in agentic economies, in which both users and providers navigate markets through autonomous agents. We evaluate user and provider utility in both symmetric (the same model represents users and providers) and asymmetric (different models represent the two sides) settings, studying how model choice, resource availability, and coordination affect the resulting Pareto trade-offs. Our results show that high booking rates do not necessarily translate into good outcomes for both sides. Even strong models leave substantial room to improve joint outcomes, revealing limitations that evaluations focused on task completion alone do not capture.

---


### 283. [True Friends: Cross-Lingual Alignment for Similar Words in Subword, Character-Based and PIXEL Models](https://arxiv.org/abs/2612.19027)

**<font color=#1a73e8>作者：</font>** Jenny Kunz  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Subword tokenizers often split closely related word forms into entirely different tokens. This has motivated the development of alternative input representations such as characters or visually rendered text. We study how the input representations affect the alignment of words with high surface similarity across languages, both within a script and across the Latin and Cyrillic scripts. To this end, we build a dataset of \textit{true friends}: word pairs with similar form and shared meaning across related languages, covering 21 Slavic and Germanic languages in Latin and Cyrillic script. We use it in ABX-style meaning-discrimination probes on matched models that differ only in their input representation, probing isolated words, words in context, full sentences, and isolated letters across scripts. We find that character and PIXEL models align isolated true friends almost perfectly, whereas the subword model is not as aligned, especially across scripts. In context and at the sentence level, however, the differences largely disappear. At the level of single letters, character and subword models learn Latin--Cyrillic correspondences without shared input units. PIXEL models confuse letters that look alike but have different sounds in a standalone setup, but this is resolved when the script is clear from the context.

---


### 284. [Paradifferential Neural Operators: Better Call Bony for Non-Linear PDEs](https://arxiv.org/abs/2612.19029)

**<font color=#1a73e8>作者：</font>** Daniel Sanchez, Tolga Birdal, Stefanos Zafeiriou 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Neural Operators have emerged as powerful architectures for learning mappings between infinite-dimensional function spaces. While predominantly deployed as PDE surrogates, their broader promise in data-driven AI for Science requires models capable of rigorously resolving complex non-linear interactions. To address this, we introduce ParaNO, a Fourier-based neural operator grounded in paradifferential calculus. Crucially, ParaNO leverages Bony's decomposition to efficiently learn the cross-scale frequency interactions caused by non-linearities. Alongside our method, we introduce The Non-Linear Six (The NL6), a curated benchmark designed to systematically isolate distinct classes of algebraic non-linearities without geometric confounding. ParaNO improves over SotA baselines by $23\%$ on Navier-Stokes, by $13\%$ and $22\%$ on two benchmarks from The Well, and reduces errors by factors of $1.6\times$ to $3.7\times$ on five of the six PDEs in the NL6. Project page at this http URL.

---


### 285. [EigenMark : Robust and Undetectable Image Watermarking](https://arxiv.org/abs/2612.19030)

**<font color=#1a73e8>作者：</font>** Syamantak Kumar, Brian Jiang, Noah Golowich 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> We study robust and computationally undetectable image watermarking for diffusion models. Edits such as crop-resize can preserve visible image content while substantially perturbing the recovered latent, making watermark detection difficult. We introduce EigenMark, a watermarking scheme that draws on cryptography, signal processing, diffusion theory, and high-dimensional statistics. Our main contribution is to identify a stable subspace for watermark embedding that exhibits small recovery error after editing and diffusion inversion.
Motivated by the observation that different edits affect different latent directions, we analyze how editing perturbations propagate through diffusion inversion. Under a Gaussian data model, we show that inversion can attenuate perturbations along directions with large data variance. Drawing on high-dimensional covariance estimation, we learn stable subspaces from latent recovery errors by exploiting covariance structure in the Fourier basis. Building on Gunn, Zhao, and Song (ICLR, 2025), we embed pseudorandom codewords in the learned orthonormal subspace. Under an anisotropic Gaussian recovery-error model, we establish a regime in which restricting the code to low-variance coordinates yields asymptotically perfect detection, whereas the full-dimensional detector has no asymptotic power beyond its false-positive rate. Our construction preserves the marginal generation distribution and inherits computational undetectability under the PRC security assumptions.
EigenMark demonstrates substantial improvements in robustness over existing watermarking algorithms without compromising image quality. Across 16 edits, mean detection improves over the full-dimensional PRC watermark of Gunn et al. from 66.6% to 95.0% on MS-COCO and from 67.3% to 96.3% on Stable Diffusion Prompts.

---


### 286. [Beyond Compliance: Norm Internalisation in Multi-Agent Systems](https://arxiv.org/abs/2612.19031)

**<font color=#1a73e8>作者：</font>** Yining Yuan, Weiru Liu, Nirav Ajmeri  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> Social norms in multi-agent systems specify expected behaviours, and sanctions promote compliance with them. However, compliance under enforcement does not imply internalisation. A norm is internalised when agents continue to follow it after enforcement stops. We ask whether, and under what sanctioning regimes, learning agents can internalise a norm. We compare centralised individual sanctions, centralised group sanctions, decentralised peer sanctions, and their hybrids. Hybrid enforcement improves compliance when central monitoring is limited. However, when agents continue learning without sanctions, no regime sustains its enforcement-phase compliance. To close this internalisation gap, we introduce a self-sanction critic that learns the sanctions associated with an agent's actions and applies the predicted cost internally once external enforcement is withdrawn. The critic internalised the norm under individual, peer and hybrid sanctions.

---


> [!TIP]
> 当前位于：**251-286**（第 6/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | **251-286**

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
