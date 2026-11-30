# 📦 其他研究 | 2026年12月01日

> 本类共 **485** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**51-100**（第 2/10 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | **51-100** | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-485](./part-10.md)

---

### 51. [UltraEdit: Text-Guided Editing with Adaptive Coupling](https://arxiv.org/abs/2611.35262)

**<font color=#1a73e8>作者：</font>** Xinru Jiang, Armand Comas, Lei Lu 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Making substantial structural changes while preserving subject identity and surrounding content remains challenging in text-guided editing. We analyze this trade-off through two aspects of flow-based editing: the editing start time, and the source reference path with its associated target update. Through theoretical analysis and controlled experiments, we examine how these choices affect structural editing and source preservation, and how their effects differ across regions. These findings motivate UltraEdit, a training-free, inversion-free editor combining spatially adaptive coupling with source anchoring. Inside an attention-selected region, we initialize the source and target inputs as pure noise and use an SDE reference path with a matching posterior update. Outside, we start later and use fresh reference noise with Euler updates. On SPRITE, our benchmark of 491 mostly structural edits, UltraEdit achieves 78.0% edit success, compared with 50.1% for FlowEdit. It also achieves 53.05% video editing accuracy on FiVE-Bench, exceeding the results reported by the benchmark for other editors. Beyond images and video, we present that the same update rule enables audio, speech, and 3D editing without retraining.

---


### 52. [From Confidence Scores to Decision Consequences: A Decision-Theoretic Approach to Communicating Uncertainty for Atrial-Fibrillation Detection](https://arxiv.org/abs/2611.35265)

**<font color=#1a73e8>作者：</font>** Ciaran Bench  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> While deep learning models have significant potential to improve treatment outcomes, the risk of poor performance on previously unseen data hinders their deployment in practical settings. Uncertainty quantification (UQ) in deep learning may provide an indication of the trustworthiness of model predictions. However, the practical utility of uncertainties for detecting outputs that may negatively impact clinical workflows is often unclear given common UQ evaluation frameworks do not convey the consequences of acting on a model prediction. We investigate decision-theoretic uncertainty as a mechanism for communicating the consequences of using a model's atrial fibrillation classification prediction. Rather than treating confidence scores as an indicator of accuracy, we express Venn-Abers recalibrated confidence scores as expected costs under a toy decision-cost model inspired by screening pathways for wearable devices. We then evaluate when this decision-theoretic representation supports prediction filtering, how its utility changes with asymmetric error costs, and whether its relationship with realised decision-cost remains reliable under synthetic noise-induced domain shift. Cost-aware filtering generally achieved lower realised decision cost at higher retain fractions when the costs of false-positive and false-negative decisions were highly asymmetric; however, its benefit varies with shift severity. This work supports a distinction between communicating predictive doubt from decision consequences.

---


### 53. [Hierarchy in Motion: Continuous Control of Discrete Autoregressive Video](https://arxiv.org/abs/2611.35268)

**<font color=#1a73e8>作者：</font>** Tharindu Wickremasinghe, Zeeshan Nadir, Harshana Weligampola 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Discrete autoregressive video models generate fast, streamable clips, and their coarse tokens can anchor a compact memory. Yet it is unclear which tokens continuous controls such as camera geometry should steer. Existing methods discretize controls, or condition every token without asking where the control acts. We find that the structure of the token hierarchy is both the source of the control challenge and the key to solving it. The discrete tokens span a feature pyramid, abstracting features of scene identity at the top, all the way down to pixel-level detail. Isolating which band of levels decides or renders a property gives a recipe for continuous control: make sure the control signal reaches the band that decides it, and retain the coarse levels as reusable scene conditioning. We demonstrate how this recipe can guide different forms of efficient control from the same autoregressive model. First, we steer continuous camera motion, beating comparable diffusion models across user commanded motion types and real camera paths, in less time. Secondly, we move a subject along a path while a camera moves, beating its continuous diffusion counterpart in median path accuracy while generating 15x faster. Finally, we generate long videos efficiently with a coarse-token cache 11.6x smaller than the full token pyramid, while revisiting scenes as accurately as models trained for memory. All data and code will be made public at this https URL.

---


### 54. [Where Call Graphs Fall Short: How Reliably Do Static Analysis Tools Capture Security-Sensitive Behavior in Android Applications?](https://arxiv.org/abs/2611.35272)

**<font color=#1a73e8>作者：</font>** Islam Md Shafiqul, Guan Yong  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Static call graph generation supports Android security analyses, including app vetting, privacy assessment, and malware analysis, yet its reliability on modern applications remains uncertain. We evaluate five well-established Android static-analysis tools using DroidBench, a benchmark suite of Android applications, and a corpus of 1,055 real-world applications. We examine graph-generation success, resource consumption, and failure modes, and compare the resulting static graphs with available execution-derived graphs. To assess how effectively these tools preserve security-sensitive behavior, we use SuSi source-and-sink definitions and a separate rule-based tagger developed for this study to capture broader security-related categories and framework and SDK context. Our results show that successful graph generation does not guarantee coverage of recorded security-sensitive methods. Across tool-specific application sets with static graphs and recorded SuSi methods, median per-application coverage of SuSi-listed signatures ranged from 40.8% to 95.6%; FlowDroid, a widely used Android taint-analysis tool, was near the lower end at 41.1%. In a separate corpus-wide comparison, the union of FlowDroid's static methods contained 33.5% of the distinct dynamically recorded method signatures identified by our broader rule-based tagger. Of the 1,055 applications in the real-world corpus, Gator generated call graphs for 733 (69.5%), while FlowDroid's recorded graph-generation success rate was 94.6%. Recorded failure causes include timeouts, memory exhaustion, and framework incompatibilities. These omissions and failures may limit the information available to graph-dependent Android security analyses.

---


### 55. [Flat oceans: vast convex invariance at the end of training](https://arxiv.org/abs/2611.35280)

**<font color=#1a73e8>作者：</font>** Giulia Lanzillotta, Thomas Hofmann  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Flatness plays a central role in neural network optimization, Bayesian inference and generalization, yet commonly used characterizations are numerically delicate and limited to local approximations. We discover and characterize flat oceans: large, high-dimensional convex regions in parameter space within which a network's outputs on a given dataset remain exactly or approximately constant. Our analysis starts from an exact decomposition of the non-linear terms in the network response into a polynomial capturing cross-layer interactions and an activation-dependent residual. Differently from prior work, we approach the question of functional invariance constructively. We design procedures to describe flat oceans around any parameter which run in polynomial-time and use simple linear algebra. Our construction is precise and works across several architectures and activation functions. Experiments show that large invariant spaces emerge and persist during training, with sampled directions remaining approximately invariant far beyond generic parameter directions.

---


### 56. [FACET: Ray-Traceable Local Implicit Neural Representations for Editable Images](https://arxiv.org/abs/2611.35284)

**<font color=#1a73e8>作者：</font>** Rafał Tobiasz, Grzegorz Wilczyński, Mikołaj Zieliński 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Implicit neural representations (INRs) encode images compactly as continuous functions, but they expose no surfaces that could be moved, lifted to 3D, or lit. Gaussian-based representations expose such surfaces. Some fix appearance to each primitive, so detail costs many primitives or memory. Others compute it from neighboring primitives, so edits change the appearance. Existing image representations cannot at once be deformed by hand or by physics simulation, be lifted into 3D, and be placed in a scene with added lights, mirrors, and glass, while keeping their fitted appearance. We introduce FACET, an editable representation that brings 3D scene interactions to a single image. FACET couples oriented planar components with continuous local neural appearance. A shared decoder predicts color and opacity from local coordinates and compact component descriptors, allowing fitted detail to follow geometry without per-component texture maps. Planar editing, mesh-driven simulation, depth-guided lifting, and ray tracing with reflection and refraction reuse the fitted appearance without retraining. Experiments on Kodak-24 and DIV2K-100 demonstrate higher reconstruction quality and smaller inference models than the evaluated editing-oriented baselines. Controlled editing and lifting experiments further demonstrate improved appearance preservation.

---


### 57. [Geometrically Accurate Feed-Forward Gaussian Splatting for Unbounded Scenes](https://arxiv.org/abs/2611.35287)

**<font color=#1a73e8>作者：</font>** César Díaz Blanco, Zehao Yu, Haofei Xu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> While current feed-forward Gaussian splatting models achieve great visual quality given sparse-view images, their ability to accurately represent the scene's underlying geometry is underexplored, especially for unbounded outdoor scenes. To enable feed-forward Gaussian splatting models to achieve geometric accuracy, we introduce an edge-aware normal consistency loss that successfully supervises our encoder to predict Gaussians aligned to the scene's surfaces. For efficient training, we propose a fine-tuning strategy that leverages an encoder trained for photometric losses to work with new decoders specialized for geometric accuracy via a 3D smoothing filter. Moreover, our filter has ties to signal processing and projective camera models, ensuring greater visual quality when rendering at higher sampling rates. Our evaluation across several outdoor-scene datasets and ground-truth point clouds demonstrates that our method achieves state-of-the-art geometric accuracy by training solely on color images with direct photometric supervision and geometric self-supervision. Code is available at this https URL

---


### 58. [BrainSG: Beyond Object to Relation Understanding via Multimodal Vision-Brain Scene Graph Generation](https://arxiv.org/abs/2611.35289)

**<font color=#1a73e8>作者：</font>** Hoang-Quan Nguyen, Quyen-Nang Bui, Suhyun Kim 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Decoding scene structure from brain activity requires recovering not only which objects are present, but also how they relate. Existing brain-decoding benchmarks mainly evaluate reconstructed images or videos, predicted object categories, captions, or global image-text embeddings. These evaluations can show that a decoder recovers the objects and general meaning of a scene, but they do not explicitly evaluate whether two objects are connected by the correct predicate, whether the relation is reversed, or whether its roles are assigned to the correct object instances. To address this gap, we first introduce BrainSG-Bench, a new structured vision-brain scene-graph dataset and evaluation benchmark. It provides two forms of structured relational supervision that prior brain-decoding benchmarks lack: human-audited directed scene graphs and neuroscience-expert annotations of hypothesized cognitive functions and regional involvement. BrainSG-Bench supports three complementary tasks: graph retrieval, relation decoding with known objects, and complete scene-graph generation. In addition, to address limited paired supervision and variable signal reliability, we propose BrainSG, a brain-to-graph model with noise-adaptive prior attention. The model represents fMRI signals as ROI tokens and estimates ROI-token reliability directly from the input brain signals during inference, adapting predicate-conditioned attention guided by a fixed predicate-to-ROI prior. On BrainSG-Bench, BrainSG achieves 45.6% Recall@5 for graph retrieval and triplet F1 scores of 57.4% for relation decoding with known objects and 31.1% for scene-graph generation. Together, BrainSG-Bench and BrainSG establish a new framework for studying how structured supervision of brain signals can support relational decoding.

---


### 59. [Learning Sparse Finite Element Operators on Graphs](https://arxiv.org/abs/2611.35298)

**<font color=#1a73e8>作者：</font>** Stefanos Bakirtzis  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Finite element methods (FEM) inherently induce graph structures that provide a natural interface to message passing. We show that the principal operations of FEM admit a common graph interpretation: local element interactions define messages, assembly becomes routing and aggregation, and sparse operator application and iterative solution can be realized through message passing on a mesh-induced graph. Building on this observation, we introduce GranFEM, a graph-native framework that supports both classical numerical FEM simulations and physics-consistent neural operator learning within the same representation. For static PDEs, we demonstrate that GranFEM is numerically equivalent to conventional FEM while reducing parts of the solution pipeline cost. More importantly, this graph-native representation enables a hybrid operator-learning formulation for time-dependent problems, in which FEM-derived discrete operators define the graph connectivity and physics-consistent baseline dynamics, while learning is restricted to local corrections of their edge interactions. In these settings, GranFEM achieves accurate long-horizon rollouts and strong in- and out-of-distribution accuracy across three time-dependent PDE benchmarks, whilst, as shown for the wave equation, the learned operator transfers without fine-tuning across fine mesh resolutions and domain transformations, attaining substantial inference speedups over numerical simulation at large scale.

---


### 60. [SynthHair: Leveraging MetaHumans for a High-Quality 4K Hair Matting Dataset](https://arxiv.org/abs/2611.35303)

**<font color=#1a73e8>作者：</font>** Markus Karmann, Shile Li, Qi Zhang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recent progress in computer vision enables dense alpha matte predictions at resolutions of 4K and higher. While portrait matting has benefited from large-scale, high-resolution datasets, progress in hair matting remains limited due to the difficulty of annotating sub-pixel fine hair details. In this work, we analyze critical limitations in image resolution and annotation quality of such existing datasets and introduce our own synthetic hair matting dataset, SynthHair, which consists of 16k RGBA portrait images in 4096 x 4096 image resolution, containing labels for hair matting, as well as hair categorization, growth direction, and depth estimation. We create this dataset using MetaHuman Creator and Unreal Engine to obtain highly detailed and realistic renders of human faces with complex hair structures. We adapt a generalized version of the isoperimetric inequality quotient (IPQ) that we call the soft isoperimetric inequality quotient (SIPQ), as a scale-invariant label complexity metric that enables comparison of both segmentation and matte labels. Using this metric, we demonstrate that hair matting complexity increases significantly with resolution, reaching an SIPQ of 734.75 at 4K, in contrast with portrait matting datasets at similar resolutions, which reach an SIPQ of ~10. To validate our data, we train separate matting models on SynthHair and existing real-world datasets. Our results demonstrate strong domain generalization and show clear improvements in high-resolution images. A/B testing further confirms this, as our mattes are preferred in at least 85% of comparisons on high-resolution images. Code and data: this https URL

---


### 61. [Reward-Guided Survival Data Generation](https://arxiv.org/abs/2611.35304)

**<font color=#1a73e8>作者：</font>** Dang Nguyen, Tu Anh Hoang Nguyen, Thuc Duy Le 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> The sharing of tabular survival data is restricted by privacy regulations. While synthetic data generation offers a promising alternative, existing methods frequently fail to simultaneously preserve long-term survival dynamics and patient privacy. We introduce SurvTabGen, a novel generative framework tailored specifically for survival data synthesis. Unlike prior multi-stage approaches, SurvTabGen jointly models covariates, event indicators, and survival time within a unified structurally aware generator. We first extract causal relationships among covariates via causal discovery. The generation then follows a dependency-aware sequence: event outcomes are conditioned on covariates, and survival times are conditioned on both covariates and events. Crucially, the generator is trained with a reinforcement learning-based survival-aware objective. By using the Integrated Absolute Difference (IAD) between real and synthetic survival curves as a reward signal, the model directly optimizes for macroscopic temporal fidelity. Extensive evaluations against 10 SOTA baselines across seven diverse real-world datasets demonstrate the superiority of SurvTabGen. Our results demonstrate that SurvTabGen provides a highly effective solution for generating high-fidelity, privacy-preserving synthetic cohorts that excel in survival preservation and data quality.

---


### 62. [StrikeTwice: Reusable Graph Representations for Path Prediction](https://arxiv.org/abs/2611.35308)

**<font color=#1a73e8>作者：</font>** Gwenn Guichaoua, Elodie Laine  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Graph-path learning predicts properties of ordered paths in shared graphs, with applications in network routing and biology. We advocate caching graph representations to amortize encoding costs across path queries. We introduce the Edge-Vertex Transformer (EVT), a graph encoder coupling vertex and pair states through configurable interactions, with direction-aware triangular attention to compose pairwise relations. For graph-path learning, we introduce StrikeTwice, which connects reusable graph encodings to path processors by ordered selection of vertex and pair states, preserving path order and repeated visits. Our main theoretical contribution is relative universality for EVT and for StrikeTwice with EVT at both stages. On compact domains, EVT uniformly approximates exactly the continuous vertex- and pair-level predictions determined by stable bidirectional two-dimensional folklore Weisfeiler-Leman (2-FWL) colors, and StrikeTwice exactly those for path occurrences and their ordered pairs determined by graph size, path length and the ordered table of pair colors along the path. For each target and accuracy, one parameter set serves all admissible graph and path sizes. For stable 2-FWL profiles, jointly reading each vertex's relations to all path positions strictly increases distinguishability over ordered selection, and marking path positions before graph encoding strictly increases it further. We then build a benchmarking suite combining controlled synthetic tasks, ThorAxe-Combo, a curated splicing benchmark, and temporal routing measurements from RIPE Atlas. Through ablations and real-data comparisons, we examine how the graph encoder, path processor and query interface affect predictive performance at finite capacity and training budget. We also measure computational costs and the savings from cache reuse, including the initial encoding cost.

---


### 63. [GUIDE: Guided Unbiased Image Diffusion for Endoscopy](https://arxiv.org/abs/2611.35317)

**<font color=#1a73e8>作者：</font>** Siddhartha Kapuria, Naruhiko Ikoma, Joga Ivatury 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Deep learning has shown strong promise in gastrointestinal (GI) imaging, but progress is often limited by scarce and imbalanced datasets, leading to poor generalization and potential diagnostic errors. To address these challenges, we propose GUIDE: Guided Unbiased Image Diffusion for Endoscopy, a targeted data augmentation framework that combines uncertainty-based sample selection with class- and image-conditioned diffusion-based generation to improve downstream classification using only sparse class labels. GUIDE is built on a class-conditioned latent diffusion model with class conditioning and a guided sampling strategy that injects a reference image at a tunable denoising extent to control the fidelity-diversity trade-off. An uncertainty-guided augmentation strategy identifies training samples where a baseline classifier is most uncertain, and generates multiple synthetic variations of these hard examples. We validate GUIDE on two datasets across complementary modalities: a public RGB colonoscopy dataset of colorectal polyps and a vision-tactile dataset of gastric cancer lesion phantoms. Three classifier architectures were evaluated under low-data regimes. Across both domains, GUIDE achieves high generative quality, preserves clinically relevant structures under limited data, and provides controllable diversity for augmentation. Uncertainty-guided augmentation yielded statistically significant improvements (p < 0.05) across multiple architectures, with gains of up to 9.8% in accuracy and 0.086 in F1-score, consistently outperforming real-only training, non-generative augmentation, and class-only guided synthetic data augmentation. GUIDE thus establishes a data-efficient and broadly applicable framework for generating diagnostically useful synthetic images, mitigating class imbalance and hard-example scarcity, and enhancing generalization in GI imaging.

---


### 64. [From Signs to Sequences: Compositional Synthesis for Cuneiform Recognition Across Periods and Collections](https://arxiv.org/abs/2611.35319)

**<font color=#1a73e8>作者：</font>** Tiantong Lu, Jerry Cheng, Adam G. Anderson  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Training data that pair cuneiform line images with sign sequences are scarce, even though isolated sign images and machine-readable texts are available separately. We introduce a compositional supervision method that combines these independently available resources. Given a normalized sign sequence from a text corpus, we sample corresponding real sign crops from a tablet-disjoint visual dictionary (augmented for rare signs) and compose them into a synthetic line image. These image-sequence pairs pre-train three recognition architectures (a CRNN, an SVTRv2-inspired CTC model, and PaddleOCR-VL) before adaptation on a limited number of annotated tablets. In the principal evaluation, sign locations come from ground-truth annotations. With a fixed sign inventory, adaptation on 100 Ur III tablets yields sign error rates (SER) of 18-25% on in-period data. Removing compositional pre-training increases error by 24-52 percentage points across architectures and evaluation domains. On natural line images cut from the tablet without stitching, compositional pre-training lowers the SVTRv2-inspired model's in-period SER from 89.2% to 52.8%. Controlled experiments further show that multi-sign sequence training provides substantially greater benefits than isolated-sign training, whereas preserving attested sign order and co-occurrence produces smaller, domain-dependent gains. Adaptation primarily improves recognition within the target period, while cross-period and cross-collection transfer remains difficult. A modular pipeline with predicted sign locations and reading order reaches 38.05% whole-side SER on reused in-period tablets, versus 68.92% for its strongest original geometric baseline; its compositionally pre-trained sequence verifier also lowers SER on source-disjoint tablets. These results show how existing Assyriological image and text collections can serve as sequence-level supervision.

---


### 65. [Dynamic Duos for Reliable Test-Time Adaptation: Two Models are Better than One](https://arxiv.org/abs/2611.35347)

**<font color=#1a73e8>作者：</font>** Alexandre St-Aubin, Evan Shelhamer  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Test-time adaptation (TTA) updates a model on unlabeled test data to improve accuracy under distribution shift. However, a major obstacle to deploying TTA is that it can also reduce accuracy, and most TTA methods give no signal of failure. We show how to adapt Asymmetric Duos, which pair a larger model with a smaller model, for more reliable adaptation with minimal overhead. We find that a Duo is already more robust than its members even without adaptation. Adapting both members of the Duo can raise accuracy further, but one model can collapse while the other stays accurate, and the Duo's fixed combination keeps trusting both. We propose Dynamic Duos, which replace the Duo's fixed combination with a gate that re-weights the members on every batch using a label-free reliability estimate. We extend gating to resetting by using the same estimate to restore a collapsed member to its source weights while its partner keeps adapting. Dynamic Duos are compatible with any TTA update rule. On ImageNet-C with Tent, Dynamic Duos help most where adaptation fails: they gain $5.5$ points over a fixed combination for a Duo whose small member collapses. Where adaptation succeeds, Independent Dynamic Duos stay within $0.2$ points of the fixed combination on every corruption. On continual ImageNet-C, Dynamic Duos that Reset outperform or match scheduled resets and other baselines on all settings we evaluate.

---


### 66. [GeArt: Global Explanation-Based Articulated Object Reconstruction](https://arxiv.org/abs/2611.35352)

**<font color=#1a73e8>作者：</font>** Haiyan Sun, Dan Wang, Xinrui Cui  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Interactive digital twins of articulated objects are essential for robots to understand and manipulate everyday environments, yet reconstructing them requires recovering geometry, part segmentation, and joint parameters. Existing methods rely on non-convex optimization with unreliable motion initialization, where errors in geometry, segmentation, and motion can compensate for each other, leading to local minima, especially for complex multi-part objects. We present GeArt, a global explanation-based framework that infers the articulation structure through competition among motion hypotheses, providing a reliable initialization that explains both observed states for subsequent rendering-based refinement. To obtain reliable motion evidence, surface-aware dynamic detection leverages observed surfaces and cross-state free-space evidence to identify moving Gaussians. GeArt then generates revolute and prismatic joint hypotheses from local fragments of the detected dynamic Gaussians and selects a consistent motion set by minimizing a global energy over geometric agreement, appearance agreement, and kinematic plausibility. Using the inferred articulation, a mid-state canonical model is constructed and further refined through rendering-based optimization under multi-view RGB-D supervision. Experiments on synthetic and real-world datasets show that GeArt markedly outperforms existing methods in joint estimation and part-level geometry on complex multi-part and challenging real-world objects.

---


### 67. [Data-Augmented State-Space Modelling for Fertiliser-Aware Decision Support in Precision Agricultural Automation](https://arxiv.org/abs/2611.35357)

**<font color=#1a73e8>作者：</font>** Gaoshan Bi, Tong Liu, Yu Zhang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Accurate prediction of fertiliser-induced nitrous oxide (N2O) emissions is crucial for optimising sustainable fertiliser strategies that reduce greenhouse gas (GHG) emissions while maintaining crop yields. However, most existing studies struggle to effectively capture long-range temporal dependencies with limited agricultural data, and lack integration with agricultural management systems that combine N2O prediction with data management and precision fertilisation. In this work, we present DA-Mamba, a data augmentation-enhanced state space framework for single- and multi-step prediction of fertiliser-induced N2O emissions. The framework captures long-range temporal dynamics and high-order interactions among multivariate agro-environmental variables. On public fertiliser-induced N2O datasets, DA-Mamba achieves state-of-the-art results, improving single-step prediction accuracy by up to 12.0% (RMSE) and 25.8% (MAE) over six baselines, and multi-step forecasting by 2.0% (RMSE) and 4.8% (MAE) over three baselines. We further deploy DA-Mamba as a containerised microservice within ParallelFarm, a precision fertilisation and farm management system, which ingests weather, soil, and management data in real-time to generate optimised fertiliser plans and field-level N2O forecasts. Predictions are continuously refined through ongoing on-farm trials and automated retraining in a closed-loop workflow, with chamber-based measurements from field sites in the United Kingdom supporting external validation and dataset expansion.

---


### 68. [VideoDispatch: Global Planning and Local Searching for Long Video Understanding](https://arxiv.org/abs/2611.35368)

**<font color=#1a73e8>作者：</font>** Chenwei Xu, Rahul Ghosh, Han Liu  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We present VideoDispatch, a multi-agent pipeline for agentic long video understanding. VideoDispatch contains two parts: a Root agent and Subagents. The Root agent first takes a glance at the whole video by seeing low-resolution frames and writes notes about those seen frames. The Root agent also decides which frames to keep for supporting the final answer. It then dispatches several Subagents with different subtasks. Each subtask is a natural-language instruction that tells the Subagent what to find. The Subagent first uses CLIP embedding similarity to find the frames that best match its instruction. It views these frames and decides whether to search again, view more frames, or answer the subtask. Once it answers, it returns the answer to the Root agent together with the supporting frames. Finally, the Root agent answers the question using its own notes and kept frames from the glance, together with the Subagents' answers and supporting frames. On three long-video benchmarks with the same backbone for all methods, VideoDispatch matches the strongest video agents while using fewer tokens. At an equal token budget, it also outperforms uniform frame sampling on LVBench and LongVideoBench long.

---


### 69. [Customer Segmentation and Purchase Prediction Using Explainable AI](https://arxiv.org/abs/2611.35373)

**<font color=#1a73e8>作者：</font>** Tsion Melkamu Abay, Melkamu Abay Mersha  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Customer segmentation can reveal differences in observed purchasing behavior without necessarily improving individual-level prediction. We investigate this distinction using a single simulated cohort of 10,000 customer records generated from fitted class-conditional Gaussian mixtures. Four classifiers are evaluated with original predictors, cluster memberships, centroid distances and matched random-anchor distances. Five stratified folds each contain 8,000 training and 2,000 test observations; nested training subsets assess sample-size sensitivity without changing the test partition. Random forest achieves mean AUROC of 0.8500 with original predictors, 0.8528 with centroid distances and 0.8530 with random-anchor distances. Its original-feature AUROC increases from 0.8264 to 0.8500 across the training-size sweep. Three-means yields the highest sampled silhouette (0.5034), while DBSCAN exhibits pronounced sensitivity to neighborhood parameters. Exact finite-background SHAP and a weighted mask-based local surrogate reveal model-specific reliance on spending and purchase history. These findings distinguish descriptive cluster quality from predictive utility and demonstrate the importance of matched nonlinear controls. Conclusions are conditional on the fitted synthetic distribution and do not establish effectiveness in independently observed customers.

---


### 70. [VideoCoS: When Do Executable World States Help Video Reasoning and Generation?](https://arxiv.org/abs/2611.35375)

**<font color=#1a73e8>作者：</font>** Shoubin Yu, Daeun Lee, Zun Wang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video reasoning and generation often depend on the underlying world state, e.g., scene entities, their spatial layouts, and object and camera motion. We investigate whether and when representing this state as an executable program improves video reasoning, generation, and embodied planning. We introduce a unified read-write formulation that casts reasoning as state queries and generation as state edits, alongside Video Reasoning and Generation via Code States (VideoCoS), a decoupled agentic framework operating via Blender code. A perception-grounded codification agent first reconstructs a reusable scene program from raw video. A separate reasoning agent then works from this program alone, isolating the effect of the state, and reads it to answer questions or writes to it via edits, simulation, and rendering. Across seven read and write task families, three findings emerge. (1) Executable states help when a task reduces to explicit geometric operations on 3D structure, such as imagined-viewpoint reasoning, novel-view rendering, and rigid object placement. (2) They fall short when answers combine several noisy state estimates (e.g., object order) or depend on physical realism, such as hand interaction, fluids, and photorealism. (3) Executable states outperform raw perception inputs, and their effectiveness in reasoning depends on the accuracy of task-relevant information rather than visual fidelity. Different tasks tolerate different levels of reconstruction error. We hope our study motivates hybrid world models that combine the complementary strengths of executable code and diffusion models, where code maintains persistent scene structure and supports planning, and diffusion models handle photorealistic and non-rigid rendering.

---


### 71. [SSF-GS: Steady-State Filtered Densification for Efficient 3D Gaussian Splatting](https://arxiv.org/abs/2611.35382)

**<font color=#1a73e8>作者：</font>** Yongjae Lee, Abhay Kumar Yadav, Rama Chellappa 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Adaptive density control in 3D Gaussian Splatting (3DGS) allocates scene capacity by splitting or cloning Gaussians whose recent gradients exceed a threshold. However, a gradient signal that temporarily exceeds the densification threshold does not necessarily indicate a persistent need for additional capacity, and acting on such signals can create unnecessary Gaussians and increase training cost. We introduce SSF-GS, a plug-and-play steady-state filter (SSF) that withholds the backbone's density-control decisions while signals remain unsettled. SSF combines signal smoothing with normalized consecutive-window validation, allowing Gaussian parameters to be further optimized so that high gradient signals more reliably indicate a persistent rather than temporary need for additional capacity. This suppresses unnecessary intermediate Gaussian generation, reducing the final Gaussian count and memory pressure. Results across MipNeRF360, Tanks&Temples, and Deep Blending show that SSF reduces the final Gaussian count by 17.9%-30.6%, peak GPU memory by 8.5%-11.8%, and training time by 6.2%-14.3% relative to vanilla 3DGS, with comparable or higher PSNR. SSF also complements existing efficient training methods, providing additional training-time reduction with modest rendering quality change on accelerated backbones, e.g., enabling FastGS+AdpSplit+SSF to train on MipNeRF360 in 250 seconds (-82.1% relative to vanilla 3DGS's 1,400 seconds). Extensions to dynamic and sparse-view reconstruction demonstrate its applicability to methods that employ signal-based densification across diverse training settings.

---


### 72. [Generalization of Sharpness-Aware Minimization with Interpolating Neural Networks](https://arxiv.org/abs/2611.35400)

**<font color=#1a73e8>作者：</font>** Tan Sun, Junhong Lin  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Neural networks often generalize remarkably well even when highly over-parameterized and perfectly interpolating the training data. Sharpness-Aware Minimization (SAM) improves generalization by seeking flat minima via a min-max optimization that minimizes loss in a local neighborhood. Despite empirical results, a rigorous theoretical understanding of SAM in interpolating neural networks remains limited. In this work, we study SAM for binary classification with shallow networks under a self-bounded loss and a neural network realizability assumption, which capture the ability of over-parameterized networks to interpolate while staying close to this http URL an algorithmic stability framework, we derive generalization error bounds that avoid the dimension-dependent factors typical of PAC-Bayesian analyses. For the full-batch SAM, we prove that when the network width is sufficiently large, the expected generalization gap is bounded by $O\left(g(1/T)^2/n+1/T\right)$, where $g(\varepsilon)$ is the parameter deviation from the initialization needed to reach training loss $\varepsilon$, which implies the realizability, $n$ is the sample size, and $T$ the number of iterations. Under the additional NTK-separability condition and setting $T=\Theta(n)$, this bound simplifies to $\tilde{O}(1/n)$, hiding polylogarithmic factors. We further apply the analysis to non-interpolating settings, where the bound involves the distance from initialization and the empirical risk of a reference point, and we discuss the analogous results for stochastic SAM and the expected average population this http URL results provide a stability-based theoretical perspective on SAM's generalization in over-parameterized regimes and show that, with sufficient width, SAM achieves favorable sample-efficient rates while circumventing explicit dependence on the parameter count.

---


### 73. [Limits of Per-Group Privacy Gates for Synthetic Tables: Sample-Size Floors, Pooled Masking, and Three Failed Specifications](https://arxiv.org/abs/2611.35410)

**<font color=#1a73e8>作者：</font>** Aniket Tapre  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> A release gate is an automatic pass or fail decision on a synthetic table before it leaves the data owner. We specified one with attack-based privacy scores, per-group scoring and planted controls with known answers, and tested it on Bank Marketing (45,211 rows) and Diabetes 130-US Hospitals (101,766 rows). Three findings stand. (1) Per-group privacy testing has hard sample-size floors: at a 1% false-positive rate and a 5% leak tolerance, a group needs 49 members before a boundary leak yields at least one attack hit with 95% probability, and a clean group needs 152 members to pass 95% of the time. We give the exact binomial construction. (2) A pooled privacy score hides a fully exposed rare class: when every record of a group holding share g of the data is exposed, the pooled leak equals g, so a pooled check with tolerance t fires only when g > t. A planted control exposing every record of a 3% class was recovered in full by a distance attack on both tables, yet passed the pooled check. The rule held on five untouched splits and in an independent reimplementation. Partial leaks are masked too: a SMOTE-rebalanced release exposed 16% of rare-class members and passed at every tolerance. Gaussian copula, CTGAN, TVAE and an MST-style differentially private generator showed no leak above tolerance. (3) Per-group gating, as we specified it, rejects clean data: three successive specifications failed, the last passing 0 of 5 untouched splits when run prospectively. Findings 1 and 2 are not new in kind. Our contribution is worked numbers for the gate setting, a one-line masking rule, and a complete record of three failures, offered as a negative result.

---


### 74. [Bayesian Language Decision: Looking Back and Planning Ahead](https://arxiv.org/abs/2611.35411)

**<font color=#1a73e8>作者：</font>** Haicheng Huang, Lang Lin, Xinyang Liu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> System I decision models select among candidate actions directly, whereas System II models allocate additional inference-time computation to deliberative planning. Pairing the two lets a fast actor pursue long-horizon plans without invoking the planner at every step. Between planner calls, however, each decision must weigh what recent interactions reveal against where the plan points. We treat this trade-off as Bayesian inference over actions, with the past forming a prior and the planned future serving as evidence. Scoring this evidence directly would require knowing where each action leads. Under a simple factorization, Bayes' rule instead recasts it as how much the planned future raises or lowers each action's probability under the actor itself. We introduce Bayesian Language Decision (BLaDe), a training-free framework that queries one frozen actor under three contexts (the observation alone, with recent history, and with the planner's target) and combines the answers through a single weight $w$ that sets how far the plan may override the past. Across three System I models and four interactive benchmarks, BLaDe improves success over the actor alone in every actor-environment pair, raising average success from 14.76% to 40.38% at w=2 and cutting environment actions on ALFWorld household tasks by up to 52.5%, all without updating the actor.

---


### 75. [Explaining Deep EEG Emotion Classifiers with Central Counterfactuals](https://arxiv.org/abs/2611.35421)

**<font color=#1a73e8>作者：</font>** Vitor Inserra, Amit Chalmeti, Pranav Mucharla 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Counterfactual explanations of electroencephalography (EEG) deep learning models may provide actionable insights for downstream applications. However, they can be incompatible with target-class distributions and may produce unrealistic EEG patterns. We propose a framework for generating counterfactual explanations under distributional and physiological constraints. A joint variational classifier-decoder combines affect prediction and EEG reconstruction with adversarial regularization to reduce subject-specific information. The counterfactual objective combines target-class prediction loss, class-conditional density regularization, proximity penalties in latent and reconstructed feature spaces, and physiological constraints on decoded EEG. Typicality optimization aims to generate counterfactual explanations central to the learned target-class distribution in latent space and express the corresponding changes in interpretable EEG frequency-band features. On DREAMER, we averaged ten window probabilities per trial. In leave-one-subject-out evaluation, EEG reconstruction achieved $R^2\simeq0.47$ and trial-level recognition of self-reported emotion was above chance. For eligible, correctly classified trials, we decoded counterfactuals and re-encoded the resulting EEG windows. Full counterfactual optimization (CFO) combined typicality regularization with additional refinement and achieved decoded target-class validity of 67.3% for arousal and 88.8% for valence, versus 24.4% and 48.6% for base CFO. At the 10th-percentile Gaussian discrepancy cutoff for source target-class recordings, full CFO achieved acceptance rates of 40.1% for arousal and 58.4% for valence. Our counterfactual explanations revealed that both models were sensitive to EEG window edges. Edits confined to the first and last 250 ms of each six-second window preserved all 202 tested prediction flips across valence and arousal.

---


### 76. [Iterative Collaborative Source-free Adaptation for Unseen Face Forgery Detection](https://arxiv.org/abs/2611.35425)

**<font color=#1a73e8>作者：</font>** Hanqing Huang, Junlin Lai, Keji Song 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> This paper investigates a practical problem: adapting multiple source-trained face forgery detection models to detect unseen face forgeries without access to source data. Since forgery traces are far less salient than semantic cues, existing adaptation methods are highly limited. To address this, we propose Iterative Collaborative Source-free Adaptation (ICSA), a multi-source adaptation framework comprising three key components: 1) a Source Model Reliability Estimation strategy that assesses the reliability of each source model, 2) a Collaborative Distillation strategy that distills knowledge based on itself and other models, and 3) an Iterative Adaptation scheme that repeats the above process to progressively refine source models. Comprehensive experiments on the DF40 dataset against seven baseline methods demonstrate the effectiveness of the proposed method in unseen face forgery detection. Code is available at this https URL.

---


### 77. [TACO-Zero: Zero-Shot Multi-Reference Compositional Video Editing](https://arxiv.org/abs/2611.35430)

**<font color=#1a73e8>作者：</font>** Samuel Teodoro, Soo Ye Kim, Jihyong Oh 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Instruction-based video editing changes a clip with words, and reference images show what words cannot describe. Moreover, users often ask for several edits at once, some with references. Existing editors drop or entangle instructions and their references, and training them to compose edits means rebuilding compositional data for every new task. We instead compose edits zero-shot with a frozen single-instruction editor. Our cross-attention analysis shows: (i) each instruction alone finds its target and lands its edit, (ii) a joint prompt locates every target but entangles the instructions, and (iii) separate contexts keep the edits apart but weaken them, since each region splits its attention over all contexts. Building on these, we propose TACO-Zero (Token Assignment for COmpositional video editing), which encodes each instruction separately and finds its target region from cross-attention over a few denoising steps. It then renders all edits at once, assigning each region's video tokens to attend only to its own instruction and reference. TACO-Zero plugs into cross-attention DiTs and MMDiTs without any additional training. Since existing benchmarks lack references or thin out as the number of instructions grows, we build TACO-Bench, a benchmark with 500 records balanced over two to five instructions and one to five references, and each instruction scored on its own. TACO-Zero lifts the share of landed edits from 24.51% to 37.20% on Kiwi-Edit and from 54.11% to 57.37% on JoyAI-Video-Edit.

---


### 78. [Statistical Guarantees for Probabilistic Circuit Parameter Learning](https://arxiv.org/abs/2611.35434)

**<font color=#1a73e8>作者：</font>** John Leland, YooJung Choi  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Probabilistic circuits (PCs) are a powerful class of models that balance both expressivity and tractable inference. The expressive efficiency of PC classes has been studied extensively in the exact case and, although to a lesser degree, the approximate case. However, these results are mainly concerned with the theoretical ability of circuits to compactly represent functions. Statistical guarantees, such as sample complexity, for learning PCs has remained largely unexplored. In this paper, we first prove a lower bound, linear in the size of the PC, on the number of samples needed for any learning algorithm to guarantee bounded statistical distance (Hellinger, reverse Kullback-Leibler, or total variation) with high probability. Next, for learning the parameters of deterministic and decomposable PCs under known structure, we also show a matching upper bound on the number of samples in the case of the Hellinger distance and reverse KL divergence. Dropping determinism, we use a tournament-based approach to provide an upper bound, proving that decomposable PCs are PAC learnable. Lastly, removing the known-structure assumption, we provide an instance-specific statistical upper bound on the total variation distance using the empirical estimator.

---


### 79. [Noise-Enabled Event-Domain Computing for Memristive Neural Hardware](https://arxiv.org/abs/2611.35442)

**<font color=#1a73e8>作者：</font>** Hongming Mou, Ziang Chen, Yang Li 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Memristive crossbars perform vector-matrix multiplication efficiently in analog form, but the circuits surrounding the array offset much of this advantage. Here we use device noise to generate neuronal responses directly as stochastic binary events. Noisy comparison of array readout branches produces probabilistic firing events whose firing probability defines a smooth nonlinear response, and noisy competition among channels produces mutually exclusive selection events whose frequencies follow a Softmax-like distribution. Because the response curves are set by noise statistics and thresholds, no explicit activation-function evaluation is required. Finite-observation gradient gates and two-sample selection estimators connect both event types to backpropagation. On CIFAR-10 with PreActResNet-18, a network trained and inferred entirely with these events reaches 92.67% accuracy under 50-vote inference, within 0.20 percentage points of the 92.87% high-precision reference. With a numerical memristor model, device-aware training remains effective under bounded, discrete, nonlinear conductance updates, and limited endurances. Competitive selection events support base training and supervised fine-tuning of a 12-layer Transformer. These results establish device noise as a resource for neural computation and learning, removing reliance on multibit conversion and explicit activation-function evaluation at the array interface.

---


### 80. [SplatTether: Tightly Coupled Visual-Inertial Localization with 3D Gaussian Splatting Maps via Learned Correspondence Uncertainty](https://arxiv.org/abs/2611.35452)

**<font color=#1a73e8>作者：</font>** Taisei Ando, Kenji Koide, Taku Okawara 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Map-based camera localization provides accurate pose estimates but is vulnerable to erroneous or insufficient correspondences caused by map inaccuracies or motion beyond the mapped area. To address this problem, we propose SplatTether, which tightly couples localization in a prebuilt 3D Gaussian Splatting (3DGS) map with local motion estimation using visual-inertial odometry (VIO). Our method jointly optimizes sliding-window states using a factor graph that combines 2D-3D reprojection factors derived from the 3DGS map with visual and inertial factors. This tight coupling maintains pose estimation using VIO when map correspondences are insufficient and suppresses drift using map constraints when they are available. To account for varying uncertainty across map correspondences, we train a model to predict positional covariances for keypoints in rendered images. We propagate these covariances to weight each reprojection factor according to the uncertainty of the corresponding map observation. Experiments demonstrate that integrating 3DGS map observations with VIO reduces drift, while tight coupling and learned correspondence uncertainty improve accuracy.

---


### 81. [TASTE: Time-Aware Sequential Evidence Selection with Adaptive Stopping for Time-Sensitive Question Answering](https://arxiv.org/abs/2611.35454)

**<font color=#1a73e8>作者：</font>** Lulu Chen, Yiliu Yang, Yue Sun 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Time-sensitive question answering needs evidence that supports a complete answer under temporal constraints. Temporally relevant candidates may repeat the same information while missing other answer parts, and fixed top-k selection cannot adapt to evidence sufficiency. We propose TASTE (Time-Aware Sequential Evidence Selection), which jointly learns what evidence to select next and when to stop. Its policy uses semantic and temporal features together with the selected evidence to favor complementary support, stop when support is sufficient, or return an empty set when no supporting evidence is available. Supervised warm-start and reinforcement learning encourage sufficient, temporally matched, compact evidence sets. Experiments on two fixed-pool datasets show higher sufficiency and useful rates than ranking baselines at matched evidence counts, lower temporal conflict rates, and cross-dataset transfer. TASTE returns empty sets for 80.9% of unanswerable test questions in TempPool-TimeQA.

---


### 82. [Game408: Deep Reasoning from Clues to Actions in Long-Horizon Narrative Game Worlds](https://arxiv.org/abs/2611.35460)

**<font color=#1a73e8>作者：</font>** Jing Wang, Modi Jin, Shichao Chen  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Long-horizon narrative reasoning games require agents to integrate clues, retrieve memories, acquire evidence and advance the story through concrete actions. Reasoning and execution are interdependent during interaction, while a shared outcome signal makes it difficult to distinguish errors in intent from failures in execution. To address this problem, we construct Game408, a dataset for game reasoning that provides fine-grained supervision across 54 games, 408 checkpoints, and over 24K human reasoning and action records. Building on Game408, we introduce GameHunter. Supervised fine-tuning establishes reasoning and action generation, followed by stage-wise decoupling through action bootstrapping to focus on execution. Local distillation on autonomous trajectories then jointly trains reasoning and actions for sustained coordination. Experiments show that GameHunter outperforms general-purpose models and existing game agents in both task completion rate and action selection accuracy on long-horizon reasoning games. Ablations validate the effectiveness of stage-wise decoupling and local distillation for autonomous trajectory generation.

---


### 83. [VideoNPC: Agentic Navigation with Multimodal Memory and Predictive Control for Long-Video Understanding](https://arxiv.org/abs/2611.35465)

**<font color=#1a73e8>作者：</font>** Wei-Yao Wang, Kazuya Tateishi, Takashi Shibuya 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Agentic long-video understanding requires an agent to locate sparse, temporally distributed evidence to answer complex questions. Despite advances, existing video agents commonly rely on text-centric, flat memories and select actions myopically, without evaluating whether an action can reduce uncertainty in subsequent retrieval steps before executing it. In this paper, we propose VideoNPC, an agentic Navigation framework that includes a multimodal navigational memory with Predictive Control for long-video understanding. To organize long videos for relational navigation, the memory consists of a multimodal index that encodes visual streams and text captions into a unified space and a locator-concept-evidence graph that retrieves multifaceted and grounded relations. In parallel, we introduce model predictive retrieval control (MPRC), which asks the agent to plan candidate proposals and tool-execution actions and then selects one for execution using a verifier that evaluates the expected utility gain estimated by a dynamics model. Unlike conventional direct reason-then-act pipelines, MPRC anticipates downstream information consequences through receding-horizon planning. Experiments on EgoSchema, LVBench, VideoMME, and LongVideoBench demonstrate that VideoNPC achieves relative improvements of 5.4% over agentic baselines and 7.8% over its strongest base model, highlighting the benefits of combining multimodal navigational memory with uncertainty-aware receding-horizon planning.

---


### 84. [Interpretable Compound Flood Forecasting with Evidence-Graded Explanations](https://arxiv.org/abs/2611.35471)

**<font color=#1a73e8>作者：</font>** Xu Zheng, Zhuomin Chen, Al Lim 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Learning-based compound flood models achieve high predictive accuracy, yet neither accuracy nor model-faithful explanations guarantee physical validity. Validating explanations against field observations is also difficult because extreme floods cannot be reproduced under controlled interventions. We introduce \emph{evidence grading}, a framework that assesses forecast explanations through model checks, observational diagnostics, and paired simulator runs sharing identical histories alongside untrained model controls, recording an explicit evidence class for each explanation type. We apply this framework to an interpretable forecasting system that predicts water levels from explicit future drivers across four architectures. Through one scenario interface, the system explains each forecast peak via three queries: driver attribution, scenario change, and minimum crossing rainfall (the least added rainfall needed to reach a high-water threshold). Across six flood regions on two continents, explicit scenario inputs largely preserve forecast skill. On a simulated coastal network, evidence grading shows that all four architectures learn the node ranking of rainfall impacts and recover 70\% to 97\% of the simulated rainfall response, a property accuracy alone cannot verify, while missing the inland propagation of coastal surge and control operations. Where observational checks cannot resolve driver responses in real systems, grading classifies explanations as \emph{not checkable}. Graded evidence thus systematically separates partially supported, contradicted, and uncheckable explanations for each architecture.

---


### 85. [EmbroMaster: Controllable Multi-Stitch Embroidery Synthesis with Craft-Aware Planning](https://arxiv.org/abs/2611.35475)

**<font color=#1a73e8>作者：</font>** Zhanlin Chen, Zheng Gu, Hao Liang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Generating embroidery takes more than imitating thread texture: a model must decide which stitch suits each region and render several distinct stitches together in one image. However, current generative models lack the embroidery knowledge to plan which stitch a region should use. Even when specific rules are given, they still struggle to render multiple stitches in one image. In this paper, we present EmbroMaster to address these problems. We first construct StitchAtlas, a multi-stitch embroidery dataset. We collect real embroidery samples and train models on them to expand the dataset with high-quality synthetic images, along with stitch craft knowledge collected from embroidery experts. We then introduce a craft-aware planning agent. It takes a flat design and user constraints as input and produces a structured stitch plan, called an embroidery blueprint, that assigns a stitch to each region. Finally, we develop a multi-stitch synthesis pipeline that follows the blueprint to generate embroidery images and supports interactive, region-level stitch editing. Experiments on six stitch types demonstrate that our method achieves better generation quality than existing methods. Embroidery experts also rate our results higher on stitch assignment appropriateness and visual realism, suggesting the potential of our method for various application scenarios. Our project page is available at this https URL.

---


### 86. [PI-MOT: Prior-Informed Interaction Regularization for Multi-Object Tracking](https://arxiv.org/abs/2611.35479)

**<font color=#1a73e8>作者：</font>** Shukun Jia, Shiyu Hu, Yipei Wang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Tracking-by-query (TBQ) has emerged as an important end-to-end paradigm for multi-object tracking (MOT), unifying object localization and identity association through learnable query interaction. However, conventional affinity-driven interaction leaves task-specific regularities largely implicit, placing a greater burden on data-driven learning and increasing the risk of unreliable association under ambiguous observations. To address this issue, we reformulate query interaction as prior-informed information routing and propose PI-MOT, which encodes tracking regularities as soft, differentiable biases within the interaction process. PI-MOT derives reciprocal support between track and detection queries from spatially modulated affinity and uses this support to regulate both observation aggregation and reliability-aware temporal state updates. Extensive experiments demonstrate strong performance on three challenging benchmarks, with HOTA scores of 70.7 on DanceTrack, 77.0 on SportsMOT, and 62.5 on MOT20. Further analyses on DanceTrack show that PI-MOT achieves a favorable balance between tracking performance and learning efficiency, converging faster while retaining strong performance with substantially less training data.

---


### 87. [Gap2Co: Learning Residual Collaboration Demand for Temporal 3D Semantic Occupancy Prediction](https://arxiv.org/abs/2611.35484)

**<font color=#1a73e8>作者：</font>** Zhiguo Zhao, Peitong Wu, Siyi Yan 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Collaborative 3D semantic occupancy prediction benefits from complementary viewpoints but faces several key limitations. Existing methods often underutilize historical ego and neighbor observations for temporal scene completion, while conventional communication criteria do not explicitly capture the remaining benefit of new evidence after temporal completion. Moreover, evidence acquisition and fusion lack unified demand guidance. To address these challenges, we propose Gap2Co, a history-conditioned, demand-driven collaborative occupancy framework. First, temporal completion integrates historical ego features and previously received neighbor evidence to recover missing scene information. Residual Demand Learning (RDL) then estimates what collaboration is still needed, supervised by regional occupancy-loss improvements from a full-information teacher. Finally, the Residual Demand-Guided Landmarks (RDG-Landmarks) module uses the predicted demand to prioritize byte-budgeted requests and organize received evidence into shared summaries and fine-grained supports. Shared-support Joint Attention (SJA) enables query-specific fusion of the organized evidence. Experiments on SemanticOPV2V demonstrate that Gap2Co achieves 45.74% mean intersection over union (mIoU) and 80.95% occupancy IoU, outperforming VQSOP by 4.56 mIoU points while averaging 54.24 KiB/frame. Extensive ablations and robustness evaluations further validate the effectiveness of the proposed framework.

---


### 88. [TIDIER: Text-to-Image Alignment via Knowledge- Guided Hate Detection, InterprEtation, and Repair](https://arxiv.org/abs/2611.35485)

**<font color=#1a73e8>作者：</font>** Renjith Prasad Kaippilly Mana, Anushka Prashant Pawar, Chathurangi Shyalika 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Text-to-Image diffusion models are widely deployed but remain unsafe, generating hateful stereotypes, demographic bias, and dehumanizingcompositions under both adversarial and benign prompts. Existing safety methods rely on endpoint filtering or global trajectory steering overunstructured signals, leading to over-censorship, poor generalization, and failure on compositional harms. We instead introduce the Semantic Safety Margin (SSM), a structured similarity constraint over a Multimodal Knowledge Graph (MMKG) encoding harmful concepts, benign counterparts, and contextual relations. Building on this, we propose TIDIER, atraining-free framework with dual-space alignment: prompt-space repair and trajectory-space intervention. Open-World Concept Inference (OWCI) detects novel harmful semantics and proposes them for human-reviewed graphexpansion. Across four benchmarks (Detonate, I2P, T2I-Safety,T2I-RiskyPrompt), TIDIER reduces prompt-level toxicity by 65% and image toxicity by up to 64% while achieving a 9-10% relative gain in CLIP score.

---


### 89. [Graph Representation Learning and Its Applications to Integer-valued Parameter Estimation in Linear Models](https://arxiv.org/abs/2611.35486)

**<font color=#1a73e8>作者：</font>** Qincheng Lu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Graph representation learning models complex relational structures by encoding graph data into vector representations. It also enables approximate solutions to computationally expensive optimization problems with inherent graph structures. Existing graph message passing methods rely on local aggregation operators determined by the Laplacian matrix and often fail to capture information from distant nodes. This thesis proposes a new class of graph Laplacians for adaptive message passing across different levels of graph homophily. The proposed methods outperform state-of-the-art baselines on six of seven benchmark datasets. This thesis then develops learning to optimize methods for integer-valued parameter estimation in linear models, with applications in MIMO communication systems, GPS positioning, and utilization control. The first study extends the Babai estimator to $L_2$-norm regularized estimators and proposes a learning-based method to maximize their success probabilities. The second study shows that the linear model admits a spectral graph convolutional form and proposes GCEPNet, an efficient graph-based estimator that reduces the computational bottleneck of an existing state-of-the-art estimator while matching or outperforming it. The final study proposes GDIM, a graph-based denoising diffusion estimator that addresses high latency and performance degradation in underdetermined linear models. GDIM achieves a more favorable accuracy-runtime trade-off and is effective in both overdetermined and underdetermined settings.

---


### 90. [Sequential Cross Mapping for Dynamical Causal Inference and Critical Early Warning](https://arxiv.org/abs/2611.35498)

**<font color=#1a73e8>作者：</font>** Jinling Yan, Shao-Wu Zhang, Luonan Chen  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Detecting critical transitions in complex biological systems is essential for understanding cell-fate decisions and anticipating disease deterioration. However, conventional early-warning methods primarily rely on molecular fluctuations and statistical correlations, and indirect causal dependencies and nonlinear interactions further complicate the reconstruction of underlying causal networks. To address these challenges, We propose sequential cross mapping (SCM), a framework that integrates delay-coordinate reconstruction, sequential locally weighted linear mapping, and partial correlation to infer direct causal interactions while eliminating indirect associations. Based on the reconstructed causal networks, we develop CDE to quantify dynamical fluctuations of causal networks, thereby identifying potential early-warning signals and dynamic causal biomarkers. Applications to simulated dynamical systems and real biological datasets demonstrate that this method effectively reconstruct direct causal networks and detect critical states. Furthermore, CDE enables the identification of candidate dynamic causal biomarkers associated with key biological processes, including cell differentiation, proliferation, and PI3K-Akt signaling. Overall, our approach provides a promising strategy for characterizing the dynamic evolution of molecular causal networks and identifying critical transitions in complex biological systems.

---


### 91. [DuoEdit: A Unified Local Video Editing Model Learning Only Two Primitive Operators](https://arxiv.org/abs/2611.35509)

**<font color=#1a73e8>作者：</font>** Jiayi Wu, Haoming Cai, Cornelia Fermuller 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Local video editing requires fine-grained subject control while harmonizing associated scene effects. These demands become more challenging when different edits involve multiple interacting subjects, yet high-quality paired training videos for such compositional edits are difficult to obtain. We show that compositional editing does not require compositional training data: it can emerge from learning only two primitive operators, removal and insertion, on simple paired videos. Based on this philosophy, we present DuoEdit, a unified local video editing model in which the two primitives are controlled by independent conditions. Because these conditions are independent, they can be activated together, so replacement and mixed multi-subject edits are performed zero-shot in a single inference run. Additionally, to accept unaligned appearance references as persistent context throughout diffusion, DuoEdit decouples appearance from spatial guidance and learns to route each reference to its target box trajectory using shared subject IDs, enabling precise spatial control over each subject. Experimental results demonstrate that DuoEdit matches or surpasses state-of-the-art performance on removal and insertion, while producing more reliable zero-shot compositional edits than mainstream unified video editing models and sequential editing baselines.

---


### 92. [Pessimistic-Behavior / Greedy-Target Q-Learning against Adversarial State Perturbations](https://arxiv.org/abs/2611.35520)

**<font color=#1a73e8>作者：</font>** Adithya Venkatesh, Xiaolin Sun, Zizhan Zheng  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Reinforcement learning agents can fail when an attacker perturbs their observations, even if the environment itself is unchanged. Belief-enriched pessimistic Q-learning defends against such attacks by tracking the set of states consistent with the agent's history and choosing the action whose worst-case value over that set is highest. It applies this worst-case reasoning in two places: in the Bellman target used to learn the Q-function, and in the rule used to choose actions at test time. Because both change at once, it is unclear which one provides the robustness, and the test-time search adds computation to every decision. We separate the two. We introduce PB-GT (pessimistic-behavior, greedy-target) Q-learning, which collects data with the pessimistic rule but learns and acts greedily, and we evaluate each learned Q-function under both test rules. On a tabular GridWorld, a continuous GridWorld, and CartPole, most of the robustness comes from the worst-case rule at test time. The pessimistic Bellman target adds a smaller gain on the tabular GridWorld, and training on adversarial data with a greedy target performs about like standard Q-learning. We also find that the worst-case rule can be overly cautious when no attacker is present, and we discuss when its extra computation is worth paying.

---


### 93. [Seeing a Watermark through Insects: Cavity Splatting in 3D Gaussian Scenes](https://arxiv.org/abs/2611.35523)

**<font color=#1a73e8>作者：</font>** Yang Chen, Qinrui Zhang, Jiamin Yao 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> What if seeing a watermark is a matter of where you stand? In nature, pigment cells in insect compound eyes optically isolate neighboring visual units, limiting light leakage. Inspired by the pigment sheath surrounding each visual unit, we introduce Cavity Splatting, a post-watermarking method constructing a tapered cavity aligned with target viewing rays. The cavity is a set of arranged Gaussians comprising an internal watermark and external sidewalls, from which we first develop boundary-aware placement of the cavity and design Perceptual Contrast Learning (PCL) to leave the watermark significantly visible through its aperture. Yet, applying this principle to a Gaussian scene introduces a challenge: the sidewalls that conceal the watermark can themselves become visible. To address this, we propose blending optimization (BO) to adaptively adjust the appearance of the sidewalls to blend with the surrounding backgrounds. Our method operates directly on scenes produced by feed-forward and optimization-based 3D Gaussian Splatting. Experiments on NeRF Synthetic, Mip-NeRF 360, RealEstate10K, and ACID show that our method controls view-selective visibility, preserving legibility in the target view and suppressing exposed artifacts in other views.

---


### 94. [Interventional Analysis of Evidence Faithfulness in Generative Cloud Removal](https://arxiv.org/abs/2611.35527)

**<font color=#1a73e8>作者：</font>** Yuxi Lu, Kunqi Li, Zhidong Li 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Cloud-free reconstruction from heavily obscured satellite imagery is inherently ambiguous. Task-specific restoration models may produce conservative or incom- plete outputs, whereas a strong pretrained generative prior enables sharper and more coherent completion but can also introduce visually plausible structures that are inconsistent with the observed scene. We present UniCR, a generative cloud- removal framework that constrains a pretrained BAGEL backbone using explicit, source-specific optical, spectral, SAR, and temporal condition-token blocks. After establishing strong performance across multichannel, multimodal, and multitempo- ral benchmarks, we analyze how the model uses this heterogeneous evidence. A structural audit shows that strong-prior restoration changes the failure profile: it reduces missing structures relative to specialist baselines, but may introduce more prediction-only structures. Scene-correspondence interventions further show that UniCR functionally depends on matched NIR, spectral, SAR, and temporal obser- vations rather than merely the presence of additional tokens. At the spatial level, intervention-derived patch attribution identifies spatial evidence groups whose replacement causes substantially greater degradation than random replacement, validating the faithfulness of the attribution ranking. Increasing heterogeneous evidence also consistently reduces prediction-only and missing structures. Nev- ertheless, residual reference-inconsistent content remains possible under severe ambiguity. These results show that explicit heterogeneous evidence can constrain, but cannot fully eliminate, unreliable completion by a strong generative prior.

---


### 95. [Family-Constrained Metamers Reveal Symmetric and Antisymmetric Organization of Visual Encoding Models](https://arxiv.org/abs/2611.35531)

**<font color=#1a73e8>作者：</font>** Hayato Ono, Ayumu Yamashita, Masataka Sawayama 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Visual encoding models are typically compared by their neural-response prediction accuracy, which does not reveal whether image changes preserving one model's predicted responses also preserve another's. We examine this directional correspondence using family-constrained metamers jointly optimized to preserve the predicted responses of encoding models within each architecture family. Using the Natural Scenes Dataset, we fit 1,280 voxel-wise encoding models spanning 80 pretrained backbones, 15 architecture families, eight subjects, and V1 and hV4. We synthesize 9,000 metamers from models fitted to three subjects and evaluate transfer with models from all eight subjects. Cross-family transfer profiles are highly reliable across target subsets (mean Spearman-Brown-corrected split-half reliability 0.977) and show strong correspondence when the evaluating subject changes (mean Pearson correlation 0.872). Family-wide transfer levels and generator-evaluator roles account for most symmetric and antisymmetric transfer structure, respectively, while pair-specific residuals remain reproducible. In within-subject evaluations, these residuals reduce held-out-target prediction MSE by 6.4% relative to family-wide effects alone. These findings reveal stable family-wide tendencies and pair-specific response-preserving relationships in fitted visual encoding models.

---


### 96. [Gaussian-Reference Flow Guidance for Object Detection Dataset Distillation](https://arxiv.org/abs/2611.35544)

**<font color=#1a73e8>作者：</font>** Kaixin Deng, Guang Li, Takahiro Ogawa 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Dataset distillation for object detection compresses a large training set into a few annotated synthetic images. Recomposition methods reuse real instances with their exact annotations and achieve strong performance without pixel optimization. However, they limit the distilled appearance to the small fraction of instances selected under the budget. Introducing the appearance of the remaining instances through a generative model raises a second problem, which we call reference sharing. Reliable appearance statistics require large clusters, so many instances share each reference. A shared point target such as a cluster prototype or mode then homogenizes their appearance. To address these issues, we propose a two-stage framework that freezes the geometry of real instance blocks and re-renders their appearance with a frozen mask-conditioned flow model under Gaussian-Reference Flow Guidance (GFG). GFG estimates a diagonal Gaussian from each appearance cluster and applies it within the region of every aligned instance. In the guidance target, the cluster variance determines the weights of the cluster mean and the current state of the instance coordinate by coordinate. Instances that share a reference therefore receive different targets, point-reference guidance is the zero-variance limit, and the guidance stays bounded at the clean endpoint without a stop time. Experiments on COCO and PASCAL VOC show that our method achieves the highest AP at all evaluated budgets and transfers across four detector families.

---


### 97. [EnzDecomp: Disentangling background reactivity from active-site selectivity in enzyme screens](https://arxiv.org/abs/2611.35545)

**<font color=#1a73e8>作者：</font>** Maohua Xu, Xukun Qin  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Ethyl hexanoate and hexyl acetate differ in which side of the ester carries the longer chain. Of 146 esterases, 28 cleaved ethyl hexanoate and 29 cleaved hexyl acetate. Both look similar if any catalyst suffices. Selective linkers instead rely on the ten enzymes specific to ethyl hexanoate and the eleven specific to hexyl acetate. We asked if both sorts of entries could be predicted for enzymes and substrates held out of training. The same issue arises with epimers and enantiomers, where a reversal of enzymatic preference may accompany a change in configuration without any change in connectivity. For each of six enzyme families we had a matrix of compounds against related enzymes, with every entry from the same assay, including inactive pairs.
An additive fit to these matrices already ranked substrates nearly as well as the best external model (within-enzyme average precision (AP) 0.468 versus 0.477 over 176 splits). Yet four SMILES-based predictors tied on 70.5-100% of unseen epimer or enantiomer cases. EnzDecomp fits substrate reactivity and then enzyme breadth, freezing each in turn. No docking is needed. We fit the residual using a fixed 3D pocket per enzyme, local 2D chiral bond patterns and quantum-chemical descriptors at candidate reaction sites, then center it on the training matrix. On 4,355 reversals this yielded the best native balanced accuracy (61.6%, rising to 80.1% on esterases). Accuracy on 780 unseen isomer cases was 66.3% (epimers 58.3%, enantiomers 61.6%, no ties). The full score led within-enzyme ranking on 152 non-random and 74 double-holdout splits (0.475 and 0.436 AP) and whole-library ranking on the HAD panel with <40%-identity enzyme clusters (0.302 pooled AP). Downstream training took 10.4 minutes per esterase split, 25-44 times faster than the docking and multimodal Transformer baselines.

---


### 98. [Private, Outsourced Client Input Validation for Web Services Using Zero-Knowledge Proofs](https://arxiv.org/abs/2611.35549)

**<font color=#1a73e8>作者：</font>** Sabrina Tabassum, Hassan Jameel Asghar  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Input validation is a fundamental component of the security of web services to ensure that the system remains protected against malformed inputs. Many real-world web service providers lack the technical resources to implement such security checks, and therefore outsource security enforcement to a third party. In this paper, we focus on the scenario when the client inputs to be validated by the outsourced third party are potentially sensitive. Handing over inputs in the clear to the third party is thus undesirable from a privacy point-of-view. We develop a protocol using zero-knowledge proofs and polynomial commitment schemes which allows the third party to check the inputs for both conformity to public formatting rules and whether they satisfy system constraints, such as membership in a private database, without revealing their content. A key innovation in our protocol is to combine the two disparate checks in one protocol which requires a single message from the user to the third party, and the service provider itself has minimal involvement. We implement a proof-of-concept of our protocol and show that proof generation and verification can be done in around 2 seconds, thus incurring only slight overhead compared to the non-private setting.

---


### 99. [Incentive-Driven Access Control Framework with Smart Contracts for Secure P2P Networks](https://arxiv.org/abs/2611.35553)

**<font color=#1a73e8>作者：</font>** Saurav Ghosh, Batuhan Tanrikulu, Reshmi Mitra 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Access control in P2P networks is extremely challenging due to decentralization, anonymous connectivity, high churn, resource constraints, and a large attack surface. The number of attributes to be tracked grows exponentially as P2P networks scale, exacerbating issues in traditional approaches such as RBAC, ABAC, and RuBAC. This paper presents a blockchain-based access control framework for P2P networks using Ethereum smart contracts to offer an adaptable, decentralized, and scalable solution. Our token economy framework incentivizes nodes that demonstrate consistent compliance and penalizes malicious actions using fungible ERC-20 tokens. A hierarchical static role-based structure forms the foundation of role management. Dynamic state management through a finite state machine classifies peers as benign, suspicious, or malicious, mapping their behavior to the STRIDE threat model. We use a standard blockchain tool stack consisting of OpenZeppelin, Mocha, and this http URL. Our framework is tested with eight test cases, including privilege escalation and denial-of-service scenarios, and is built using three types of Ethereum smart contracts. We collect four metrics: gas cost, latency, execution time, and simultaneous requests, to characterize network activity. The study demonstrates the mapping between resources, peer roles, and standard threats in a P2P network. Experimental results show gas costs of up to 1.4 million gas and execution times of 80-550 ms. The framework handles up to five concurrent requests with minimal performance impact across roles and threat conditions. This framework enables scalable, behavior-driven governance in P2P networks, enhancing IoT and Web3 security.

---


### 100. [A Graph Learning Approach for Network-Wide Real-Time Traffic Flow Prediction During Wildfire Evacuations](https://arxiv.org/abs/2611.35566)

**<font color=#1a73e8>作者：</font>** Md Nafees Fuad Rafi, Samiul Hasan  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Wildfire evacuations can cause abrupt network-wide traffic conditions, leading to congestion and safety risks for evacuees. Knowing the traffic conditions in advance can improve overall evacuation traffic management. However, limited availability of wildfire evacuation traffic data poses a challenge for training reliable traffic prediction models. It is therefore important to evaluate whether models trained on regular traffic data can generalize to unseen wildfire evacuations. This study develops a graph learning-based model using routinely available traffic data for network-wide real-time traffic flow prediction during wildfire evacuations. The framework integrates Graph Transformer (GT) and Long Short-Term Memory (LSTM) networks into a unified GT-LSTM framework. After constructing a detector network graph, a spatial fusion gate was introduced to combine local and upstream detector features. Additionally, a learnable detector embedding representation was integrated to capture location-specific traffic patterns. The model was trained using regular period traffic data from October-December 2024 and evaluated during the peak evacuation period of the Palisades and Eaton wildfires in Los Angeles on January 7-8, 2025. The model achieved RMSE of 292 and an R2 of 0.98 for next 1-hour prediction. Across the 1- to 6-hour prediction horizons, it achieved an overall RMSE of 435 and R2 of 0.96. The proposed model outperformed all state-of-the-art baseline models. Furthermore, ablation experiments confirmed that each major model component contributed to improving the prediction performance. The framework can help transportation agencies anticipate traffic congestion, identify potential bottlenecks, and implement proactive traffic management strategies to improve evacuation safety and efficiency.

---


> [!TIP]
> 当前位于：**51-100**（第 2/10 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | **51-100** | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-485](./part-10.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
