# 📦 其他研究 | 2026年12月07日

> 本类共 **323** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**151-200**（第 4/7 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | **151-200** | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-323](./part-07.md)

---

### 151. [Text-Infused Attention and Foreground-Aware Modeling for Zero-Shot Temporal Action Detection](https://arxiv.org/abs/2612.05297)

**<font color=#1a73e8>作者：</font>** Yearang Lee, Ho-Joong Kim, Seong-Whan Lee  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Zero-Shot Temporal Action Detection (ZSTAD) aims to classify and localize action segments in untrimmed videos for unseen action categories. Most existing ZSTAD methods utilize a foreground-based approach, limiting the integration of text and visual features due to their reliance on pre-extracted proposals. In this paper, we introduce a cross-modal ZSTAD baseline with mutual cross-attention, integrating both text and visual information throughout the detection process. Our simple approach results in superior performance compared to previous methods. Despite this improvement, we further identify a common-action bias issue that the cross-modal baseline over-focus on common sub-actions due to a lack of ability to discriminate text-related visual parts. To address this issue, we propose Text-infused attention and Foreground-aware Action Detection (Ti-FAD), which enhances the ability to focus on text-related sub-actions and distinguish relevant action segments from the background. Our extensive experiments demonstrate that Ti-FAD outperforms the state-of-the-art methods on ZSTAD benchmarks by a large margin: 41.2% (+ 11.0%) on THUMOS14 and 32.0% (+ 5.4%) on ActivityNet v1.3. Code is available at: this https URL.

---


### 152. [Frozen Task Modules as Router Views for Rehearsal-Free Class-Incremental Learning](https://arxiv.org/abs/2612.05306)

**<font color=#1a73e8>作者：</font>** Haeyong Kang  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Rehearsal-free class-incremental learners often adapt a frozen Transformer with one module per task. Per-task adaptation faces two problems. (1) Routing bound. A wrong task assignment excludes the true class. In an analytic learner, per-task low-rank adaptation improves accuracy by up to 10.33 percentage points with true task labels, whereas the improvement under predicted routing does not exceed 1.61 points. (2) Incomparable heads. Task-specific heads score disjoint class sets, which precludes direct comparison of head scores. Consequently, direct score comparison cannot exploit the adapted features of the task modules for task assignment. To exploit the adapted features for routing and thereby address both problems, this paper proposes Router Views, which turn frozen task modules into routers. Trained task modules remain frozen and continue to accumulate ridge-regression statistics as later tasks arrive. Sequential routing then combines heads that score the same remaining classes, making head scores comparable. Router Views offer three advantages: no stored images, no separately trained router or score calibration, and extra computation only for uncertain images through a task-margin gate. Extensive experiments on five benchmarks demonstrate that Router Views significantly improve the accuracy of the analytic learner by up to 2.16 points, with lower forgetting and less than twice the original inference cost. Applied to a prompt-based learner without retraining, Router Views also improve accuracy by up to 1.48 points.

---


### 153. [Amortized Mesh Adaptation on Surfaces using Graph Neural Diffusion](https://arxiv.org/abs/2612.05316)

**<font color=#1a73e8>作者：</font>** Erik Jansson, James Rowbottom, Chris Budd 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Many important challenges in modern scientific computing involve simulations on surfaces, including atmospheric fluid dynamics on a sphere in weather forecasting and membrane simulations in computational biology. Surface finite element methods (SFEM) are widely used to solve partial differential equations in these settings. However, balancing computational cost and accuracy remains challenging, with the choice of computational mesh playing a central role in this trade-off. Classical surface mesh relocation methods are restricted by their cost and by the surfaces they apply to. We provide an amortized mesh relocation algorithm for level set surfaces that adapts the computational mesh based on a graph neural network moving the nodes via attention-weighted diffusion, combined with a projection-retraction scheme to guarantee that the nodes remain on the surface. It is trained on the FEM error itself via adjoint calculations. The network is trained on simple constructed elliptic problems only. We supplement our methodology with a condition that guarantees that a diffusion step cannot tangle the mesh, and numerical experiments demonstrating performance, including transfer and generalisation across mesh sizes, geometries, topologies, and problem types, including learned surfaces and time-evolving surfaces.

---


### 154. [When Visual Adaptation Erodes Text Anchors: Cross-Model Anchor Sharing for Zero-Shot Anomaly Detection](https://arxiv.org/abs/2612.05319)

**<font color=#1a73e8>作者：</font>** Wenyang Liu, Yuanming Zhang, Tianyi Liu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Zero-shot anomaly detection (ZSAD) aims to detect anomalies in unseen categories without target-domain training. CLIP-based methods learn normal and abnormal text anchors, while recent approaches also adapt visual features. We find that visual adaptation changes how these anchors evolve: they continue to move, but their separation barely grows, unlike in prompt-only learning. We call this phenomenon anchor erosion. We propose CoMAS, a Cross-Model Anchor Sharing framework in which two complementary decoders share one pair of text anchors. In Shared-Anchor Co-Reading, a lightweight structural decoder on frozen DINO features reads the same anchors as the adapted CLIP decoder, so that both decoders score patches against a common normal-abnormal reference and both pixel-level losses train the anchors, which keep separating despite visual adaptation. On the CLIP branch, a DINO-Guided Adapter injects structural context into the adapted features, while Cross-Model Residual Generation corrects their normal bias through a bounded, patch-specific visual residual. The two maps are fused into the final anomaly map. Across 15 industrial and medical datasets, CoMAS achieves the best image-level AUROC on all nine detection benchmarks and the best PRO on 11 of 12 localization benchmarks among the compared CLIP-based methods. Controlled comparisons with the same encoders show that shared-anchor learning improves cross-domain transfer beyond simply adding a second encoder or increasing anchor separation. The code will be available at this https URL.

---


### 155. [Cross-Annotation Bootstrapping for Weakly Supervised Oriented Object Detection](https://arxiv.org/abs/2612.05327)

**<font color=#1a73e8>作者：</font>** Junyong Jang, Jeonggeun Kim, Hyun-Ho Kim 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reducing annotation effort is central to weakly supervised oriented object detection. Horizontal boxes (HBoxes) provide object extents, while points offer a lower-cost alternative lacking spatial extent. Under partial weak supervision, however, point-only learning achieves lower detection accuracy than HBox-supervised learning. To bridge this gap without costly relabeling, we propose Cross-Annotation Bootstrapping for Oriented Object Detection (CAB-OOD), where HBox- and point-supervised learners mutually complement each other across disjointly annotated image sets. An HBox learner and a Point learner share a backbone and are trained jointly on HBox-labeled, point-labeled, and unlabeled images. Each receives complementary supervision: annotated HBox extents provide geometry targets for the Point learner, while point-labeled images extend classification supervision for the HBox learner. A Unified RBox head learns from both learners' pseudo-RBox targets and feeds its predictions back to the Point learner on unlabeled images, forming a bootstrapping loop. On the DOTA-v1.0 validation set, replacing HBoxes with points on half of the labeled images retains accuracy comparable to a recent partial weak-supervision method using only HBoxes at 10%, 20%, and 30% labeled-image coverage. With HBoxes on 30% of the images and points on a separate 30%, CAB-OOD reaches 69.67 AP50, exceeding a recent full-HBox weakly supervised method at 69.26. Under the same HBox annotation budget, CAB-OOD further gains 1.53-2.63 AP50 without additional point annotations.

---


### 156. [Graph2Road: Remote Sensing Image Generation in Overpass Scenes Guided by Road Graphs](https://arxiv.org/abs/2612.05330)

**<font color=#1a73e8>作者：</font>** Pan Yin, Haotong Cai, Shuai Yang 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Overpasses are among the most complex structures in road networks, yet paired satellite imagery and road graphs of overpass scenes remain scarce, as multilevel occlusion makes road graph annotation costly. Generating satellite imagery from road graphs offers a scalable alternative, but existing remote sensing generators rely on two dimensional conditions such as masks and edge contours, which cannot distinguish a crossroad from an overpass sharing the same footprint. In this paper, we propose Graph2Road, a framework that generates remote sensing imagery of overpass scenes guided by road graphs, whose explicit connectivity resolves this topological ambiguity. First, we construct RoadGen, a dedicated dataset centered on overpasses that pairs satellite images with road masks, local road graphs, and captions. Second, we design the Graph Spatial Encoder (GSE), which encodes local road trajectories and crossing connectivity into edge and relation tokens that participate in the joint attention of a diffusion transformer. Third, since road graphs do not specify which road passes above, we propose Overpass Structure Optimization (OSO), a crossing weighted preference optimization method that steers the generator toward physically plausible overpass structures. Experiments show that Graph2Road generates more realistic overpass-scene imagery and preserves road-network topology more faithfully than state-of-the-art methods.

---


### 157. [Redefining Emergency Spinal Imaging Pathways: A Feasibility Study using Synthetic MRI from CT in the Diagnosis of Cauda Equina Syndrome](https://arxiv.org/abs/2612.05332)

**<font color=#1a73e8>作者：</font>** Paul Banahan, Prateek Mathur, Jane Burns 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Suspected Cauda Equina Syndrome (CES) is a time-critical emergency in which delayed diagnosis and intervention can result in severe neurological harm. MRI is the reference standard for assessment, but access may be limited by scanner availability, acquisition time, cost, and patient-specific constraints. CT is more widely available in emergency settings, but the soft-tissue information required to support diagnostic and surgical decision-making in suspected CES may not be reliably available from CT alone. This creates an unmet clinical need for approaches that bridge accessible CT imaging and MRI-level anatomical information. We present a pilot feasibility study of synthetic MRI generation from CT using a real-world emergency spine imaging dataset. Our contributions are threefold: first, we evaluate representative off-the-shelf generative paradigms, including paired GAN-based translation, diffusion-based synthesis, unpaired translation, and bridge-diffusion approaches; second, we assess outputs using quantitative metrics spanning pixel fidelity, structural similarity, perceptual similarity, and distributional similarity; and third, we conduct a blinded, randomised comparative reader study evaluating overall quality, anatomical plausibility, pathological clarity, and model preference. Our findings demonstrate the technical feasibility of CT-to-MRI synthesis in this constrained clinical setting, while highlighting discrepancies between quantitative metrics and expert judgement. These results support further investigation of synthetic MRI as a feasible adjunct for addressing the unmet need for MRI-like information in emergency spine imaging pathways.

---


### 158. [Context discovery for digital service chain with OpenC2](https://arxiv.org/abs/2612.05353)

**<font color=#1a73e8>作者：</font>** Silvio Tanzarella, Matteo Repetto  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Recent management paradigms for software-defined infrastructures bring more agility in the creation and operation of digital services, but also introduce new cyber-security issues due to fast-changing environments and dynamic topologies. Rigid and statically-configured architectures are no more suitable for managing cyber-security functions in mixed cloud/6G/IoT environments, since the number, capabilities, and providers of such functions are expected to change at run-time.
In this paper, we propose a context discovery protocol based on the OpenC2 language. It recursively queries Context Providers that describe services, relationships, and cyber-security functions, in order to build the whole service context graph, also encompassing multiple networks and domains. We provide a working implementation that covers OpenStack and Kubernetes environments, and we validate it in a software-defined 5G testbed. Our approach provides a more general context and uniform interface than existing service discovery protocols; furthermore, the domain-specific language enables seamless integration in cyber-security frameworks.

---


### 159. [Mean-Reverting Neural Controlled Stochastic Differential Equations for Financial Volatility Forecasting](https://arxiv.org/abs/2612.05357)

**<font color=#1a73e8>作者：</font>** Sayan Dhan, Aryan Bhambu, Selvaraju Natarajan  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Financial volatility forecasting remains challenging due to volatility persistence, nonstationarity, and abrupt market fluctuations. Existing structured neural stochastic differential equations (SDEs) incorporate observations through learned transformations rather than directly using changes in the observed path to drive latent dynamics. We propose a mean-reverting neural controlled stochastic differential equation (ReC-SDE) that decomposes the latent drift into learnable coordinate wise mean reversion and an observation path controlled neural term, while retaining multiplicative latent diffusion. This decomposition enables direct responses to observed fluctuations while counteracting excessive latent state growth. We further introduce a heteroskedastic extension (HReC-SDE) with a novel variance augmented diffusion mechanism that decouples the overall magnitude of stochastic variation from its coordinate-wise modulation. The mechanism combines a positive stochastic variance process motivated by continuous time GARCH diffusion limits with bounded state-dependent diffusion. Under stated assumptions, we establish finite horizon well-posedness, variance positivity, dissipativity, and initial-state perturbation bounds, together with almost sure exponential stability of ReC-SDE under stronger conditions. The proposed models achieve the two lowest mean squared errors across all evaluated financial volatility series and the best average performance ranks. HReC-SDE achieves the lowest QLIKE on most series. Ablation experiments demonstrate the effectiveness of the architectural components, while additional evaluations show the point-forecasting advantages of ReC-SDE across varying forecast horizons and missing observation settings.

---


### 160. [Hierarchical Text-mapped Visual Outlier Exposure for Open-Set Generative Model Attribution](https://arxiv.org/abs/2612.05358)

**<font color=#1a73e8>作者：</font>** Shuai Tang, Leyao Zhu, Peisong He 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> With the rapid advancement of generative artificial intelligence (AI) technologies, attributing AI-generated images to their source models has become increasingly essential for forensic analysis. However, existing open-set attribution methods still struggle to generalize effectively to samples generated by unseen generative models with diverse architectures and generation mechanisms. In this work, we propose a novel open-set model attribution framework based on Hierarchical Text-mapped Visual Outlier Exposure (HTVOE), where the key idea is to construct diverse outliers via cross-modal mapping, guided by hierarchical dependencies between generative model families and their architecture. Specifically, we first design a Unified Text-image Hierarchical Structure (UTHS) for attribution feature extraction, which explores multi-scaled generation artifacts with their textual prompt tuning from the architecture level to the model level. Then, to allow a more discriminative decision boundary to identify unknown models, we develop a Text-mapped Visual Outlier Generation (TVOG) module to generate visual outliers by introducing ''unknown'' text prompts as textual outliers and mapping outliers to the visual feature space with the mixup operation. Finally, a Cross-level and Cross-modality Alignment module is proposed to facilitate alignment of attribution clues across different levels and modalities. Experiments are conducted on plenty of generative models of five architectures, and the results verify the superiority of HTVOE compared to state-of-the-art attribution methods and the efficiency of our outlier generation strategy to boost the open-set recognition ability.

---


### 161. [UADT: Uplift-Aware Decision Transformer for Budget-Constrained Sequential Marketing Incentive Allocation](https://arxiv.org/abs/2612.05359)

**<font color=#1a73e8>作者：</font>** Zixing Shi, Yilei Zhao, Hua Wei 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Budget-constrained marketing incentive allocation on financial platforms requires repeated decisions under limited resources while accurately distinguishing users' inherent value from intervention-induced incremental gains. Existing causal marketing methods typically treat each marketing opportunity independently and cannot capture the long-term effects of historical interactions. Sequence-based methods often rely on observed returns as policy-learning signals, which may conflate inherent value with intervention-induced gains. To address these limitations, we propose an innovative framework, Uplift-Aware Decision Transformer (UADT), which is designed for budget-constrained sequential marketing incentive allocation. UADT first constructs a Sequential Causal Uplift model to estimate action-specific potential revenues and historical action propensities. It then computes incremental revenues relative to no intervention and accumulates them into uplift-to-go as a long-term incremental-value conditioning signal. UADT employs Decision Transformer as the policy backbone and uses multiple training objectives to learn an uplift-aware sequential policy from observational logs subject to selection bias while balancing long-term incremental value against intervention costs. UADT further introduces long-term value guidance to improve multi-round decision quality. During inference, budget-constrained policy search selects a high-revenue policy satisfying the given budget. Experiments on public, synthetic, and real-world industrial datasets demonstrate that UADT achieves higher average revenue than state-of-the-art baselines across different budget levels.

---


### 162. [GPCRproc: Predicting ligand-dependent activation transition-state structures of G-Protein-Coupled-Receptors](https://arxiv.org/abs/2612.05361)

**<font color=#1a73e8>作者：</font>** Jianyu Yang, Yuzhe Zhou, Rujuan Ti 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Biomolecular function depends on how rapidly they interconvert among the stable states during their interactions with other molecules, whose underlying mechanism is encoded in transition-state (TS) structures of the molecular complexes. Yet due to the intrinsic instability, scarce population and therefore little supply of TS structures for training, structure prediction has been forced to focus only on the stable states. Here we introduce GPCRproc, which combines small-scale transition-state references with pre-trained generative models to generate and prioritize candidate transition-state complexes for ligand-dependent activation of G-Protein-Coupled-Receptors - the largest drug target superfamily. Pre-trained models are first used to generate an ensemble of transition-state-like backbone conformation. These backbones are then classified by tens of reference transition-state structures obtained from automated path searching and atomistic molecular dynamics simulations. Based on the same reference training data, ligand-conditioned selection is further performed to identify transition-state candidates using a reference-defined pocket setting and all-atom reconstruction. We show that, for the S1PR1 receptor, the best among top 5 candidate from our ranker trained on a small set with 22 path simulation data reached reasonable agreement with reference data: heavy atom RMSD to ground truth transition-state structures are 3.985 $\mathring{\mathrm{A}}$ and 4.028 $\mathring{\mathrm{A}}$ respectively for the training set and an independent testing set. Given the steady advancements in hardware and algorithms that will keep boosting the supply throughput of kinetic simulation data, this proof-of-concept warrants a promising path towards accurate and efficient predictions of transition-state structures for industrial applications.

---


### 163. [Biometric Authentication Mechanisms](https://arxiv.org/abs/2612.05365)

**<font color=#1a73e8>作者：</font>** Dor Malka, Ittay Eyal  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Modern authentication commonly uses biometric credentials such as fingerprints and faces: a sensor evaluates each scan and accepts if its score exceeds a match threshold. A large body of work improves sensor accuracy but sets this threshold heuristically. Recent work studies authentication mechanisms that combine credentials to maximize the probability of accepting the user and rejecting the attacker. But it treats every credential as atomic: presented correctly or not, like a password.
We model authentication mechanisms with both biometric and atomic credentials. For a single-attempt mechanism that uses a biometric credential alone, threshold optimization yields only marginal improvements. However, when biometrics are combined with other credentials or used across multiple attempts, threshold optimization becomes consequential. We prove that a mechanism combining an atomic credential with an optimal-threshold biometric one is better than a mechanism using only the atomic credential; this holds even if the biometric credential is extremely inaccurate. Next, we consider mechanisms allowing multiple attempts, as fingerprint readers commonly do. We find that each attempt's threshold should be different. Using public biometric datasets, we find that optimal thresholds can increase the success probability of multiple-attempt mechanisms by~72 percentage points compared to the heuristic threshold.
Yet our survey of commercial sensors finds that almost none allow setting a specific threshold. Based on our results, manufacturers should change their interfaces so integrators can deploy optimal authentication mechanisms.

---


### 164. [Don't Roll the DiCE: Diffusion Certificates for Error Detection in Single-Shot Fringe Projection Profilometry](https://arxiv.org/abs/2612.05368)

**<font color=#1a73e8>作者：</font>** Rhys G. Evans, Siddhartha Mishra, Sam Van der Jeught  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Single-shot fringe projection profilometry recovers a 3D shape from a single camera image, making it attractive for inspecting moving parts, but a single image leaves the fringe order ambiguous. Algorithmic single-shot methods resolve this ambiguity robustly but lose accuracy. Hybrid pipelines resolve it with a deep network and also return a label-free trust mask marking pixels considered reliable. We audit this mask for a single-shot system in which a fine-tuned Depth Anything V2 network predicts a coarse depth and the wrapped phases of four superimposed fringe carriers, and a ray-wise matcher combines both into the final depth. On real scans of unseen objects, 7.4% of the trusted pixels are more than 5 mm off, and three quarters of these lie in coherent patches that the neighbour-consistency test behind the trust mask cannot detect. We show that these errors are wrong minima of the four-carrier phase cost, typically 10-35 mm from the true depth, and that starting the matcher from the network's triangulated projector coordinates, rather than its coarse depth, removes about a third of them without retraining. We then compare detectors for the remaining errors: fringe-quality maps, matcher statistics, regressor uncertainty, supervised error predictors, and DiCE, a label-free diffusion certificate: a conditional diffusion model of depth given the fringe image, trained only on correct pairs. Error predictors are the most accurate detectors in distribution (AUROC 0.98 vs 0.96 on unseen objects). DiCE, however, needs no error labels and ranks error severity best. It also catches error types no error model anticipated, and it meets a conformal risk target when the calibration object changes, at 1.6 times the coverage of the ensembles, the only other detectors that do. On a second scanner, where the pipeline fails, it flags three times as many wrong pixels as the best label-free predictor.

---


### 165. [Move and Reweight: Robust Accuracy under Joint Distribution Shifts Reduces to Margins](https://arxiv.org/abs/2612.05369)

**<font color=#1a73e8>作者：</font>** Hon Ming Yam, Chun Pong Lau  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Distribution shifts in vision often perturb every image a little and also change how often each kind of image occurs. Robustness evaluations measure one effect at a time: pointwise and Wasserstein attacks perturb images but keep their weights, and divergence balls only reweight. We evaluate image classifiers over two sets of distributions that do both: the Hellinger--Kantorovich (HK) ball and the Kullback--Leibler-regularised optimal transport (KL-OT) ball. We prove that the worst-case error over either set depends only on the per-sample margins, the distances from the test images to the decision boundary, through a one-dimensional convex problem. No surrogate loss and no separation assumption are needed. Margins from attacks then bound robust accuracy from above, certified radii bound it from below, and one set of margins serves every budget and both sets. For a smooth loss, by contrast, both sets share a closed-form first-order sensitivity built from the variance and the gradient of the loss, which is why loss-based scores misrank models. Our method, Move-and-Reweight Evaluation (MR-Eval), combines per-sample attacks with this exact problem. On 14 RobustBench networks and the full CIFAR-10 test set, its Wasserstein bound is below the official numbers of the Wasserstein distributional attack (WDA) on every defended model, by 0.9--12.5 points, and reweighting lowers the bound by a further 0.7--1.5 points at a matched budget. Moving and reweighting together leave 7.6--50.6% robust accuracy where AutoAttack reports 43.2--83.7%.

---


### 166. [FashionDraft: Resolving Structural Ambiguity in Text-To-Image Fashion Generation](https://arxiv.org/abs/2612.05373)

**<font color=#1a73e8>作者：</font>** Santhosh V, Arushi Jain, Shubham Paliwal 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Text prompts effectively specify semantic garment attributes such as category, fabric and style, yet remain inherently ambiguous with respect to spatial structure, silhouette and human pose which are key factors for photo realistic fashion image synthesis. In professional fashion design, such ambiguities are resolved through hand drawn sketches that explicitly encode structural intent prior to visual refinement. In contrast, existing text to image models fail to produce reliable sketch representations, often yielding colored illustrations, distorted anatomy or inconsistent silhouettes which limits their applicability in design workflows. We propose FashionDraft, a fully generative two stage framework that reinstates sketching as an explicit intermediate representation between text and photorealistic imagery. Given a textual description, FashionDraft first generates a structure consistent grayscale fashion sketch and subsequently synthesizes a photo realistic garment image conditioned jointly on the text and the generated sketch. To this end, we introduce a diffusion based sketch generator finetuned on a sketch specific dataset FDSketch and trained with structure aware losses that enforce anatomical coherence and garment contour consistency. The generated sketches provide a strong structural prior that resolves text induced ambiguities and effectively guides downstream image synthesis. Extensive experiments demonstrate that FashionDraft significantly improves structural fidelity, anatomical correctness and visual realism compared to direct text to image baselines.

---


### 167. [Whose Taste Is It Anyway? How Visual Preference Models Represent Individuals](https://arxiv.org/abs/2612.05377)

**<font color=#1a73e8>作者：</font>** Selin Dursun, Mian Irtiza Aftab, Safi Ullah 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Personalized visual systems must account for differences in taste while learning from limited judgments. We examine how the construction of taste profiles shapes their ability to represent individuals through secondary analyses of PAMELA aesthetic ratings, complemented by TASTE designer rankings. Personal models improve pairwise prediction over task-specific population references by 5.2 percentage points on PAMELA and 2.3 on TASTE, with benefits varying across people. Profile repeatability relates to these gains retrospectively but does not establish useful prediction of individual benefit from a short history. Regrouping identical recorded judgments into tighter comparison sets reduces both repeatability and accuracy on an unchanged test set. An exploratory evaluation with 58 PAMELA participants finds person-specific predictive information in written profiles, without detectable gains from intermediate image descriptions or explicit domain organization. We contribute an empirical account of how preference representations and evidence organization shape personalization, informing the evaluation of visual systems that act on individual taste.

---


### 168. [EchoMem: Evaluating Implicit Associations in Long-Term Conversational Assistants](https://arxiv.org/abs/2612.05380)

**<font color=#1a73e8>作者：</font>** Ruofan Hu, Weijie Chen, Rongsheng Zhang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Memory systems help conversational assistants personalize responses using past interactions. However, the connection between a past memory and the current request is often unstated. This unstated connection is known as an implicit association. Existing benchmarks cover a limited range of implicit association types. They also provide limited evaluation across the memory pipeline. To address these gaps, we introduce EchoMem, a benchmark of 1,309 instances with conversation histories up to 193K tokens. Drawing on regulatory focus theory, EchoMem organizes implicit associations into constraint-oriented (C) and optimization-oriented (O) categories across nine subtypes. Each instance pairs a current request with a target memory and a bridging relation that explains why the memory should inform the response. For evaluation, instance-specific rubrics score end-to-end responses, while stage-wise metrics assess memory retention, delivery, and utilization. We evaluate 11 systems spanning four memory architecture families. On average, systems retain 98.1% of eligible target memories in the store but achieve an effective delivery rate of only 52.4%. Even after full delivery, memories are not always effectively utilized, with C associations achieving higher utilization than O associations. Our code and benchmark are available at this https URL.

---


### 169. [CLoSe-WAM: Closed-Loop Self-Correction for World-Action Driving Models](https://arxiv.org/abs/2612.05381)

**<font color=#1a73e8>作者：</font>** Fengcheng Yu, Dhruv Parikh, Thang Vu 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Driving world-action models (WAMs) jointly generate future video and vehicle trajectories. A WAM trained on human driving logs sees the outcomes of the driver's actions but receives no feedback on its own plans. We introduce CLoSe-WAM, which uses closed-loop self-correction to improve both the plans it generates and how closely the vehicle follows them. During training, the WAM drives in scenes reconstructed from real logs until a privileged teacher takes over. This slow loop trains the WAM on both the teacher's recovery trajectory and the video rendered along it. In a second round, we train on counterfactual pairs of drives through the same scene. For example, the teacher demonstrates how to respond both when a lead vehicle brakes and when it keeps moving. At deployment, the fast loop compares requested turns with measured heading changes and increases the lateral displacement of the next plan when the vehicle consistently turns less than requested. This calibration requires neither retraining nor a controller model. On the NavSafe closed-loop benchmark, our 16B model achieves a mean driving score of 75.8 across three evaluation seeds, setting a new state of the art for both world-action models and end-to-end planners.

---


### 170. [HGAT: Addressing Node Integration Skewness in Graph Neural Networks Using Hop-Wise Attention](https://arxiv.org/abs/2612.05389)

**<font color=#1a73e8>作者：</font>** Abdullah Al Thaki, Syed Mumtahin Mahmud, Md Mahmudur Rahman 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Graph neural networks (GNNs) often suffer performance degradation as their layer count grows, typically due to the well-known problems of over-smoothing and over-squashing. In this work, we identify an additional factor contributing to this degradation, termed the K-skewed-traversal problem: certain hop distances are disproportionately emphasized during aggregation, with this emphasis intensifying as the number of layers grows. To address this, we introduce an algorithm called Hop-wise Graph Attention Network (HGAT) that ensures uniform aggregation across hops to eliminate the K-skewed-traversal problem, and employs a hop-wise attention mechanism to adaptively prioritize specific hop distances. We theoretically prove that HGAT removes this skewness by balancing contributions from different hop distances before applying hop-wise attention. Moreover, in our extensive empirical evaluation (the implementation is available at this https URL ), we observe notable improvement in terms of solution quality compared to the state-of-the-art GNN models, particularly with the increase of the number of layers.

---


### 171. [CellFluent: Unifying Cell Image Understanding and Generation](https://arxiv.org/abs/2612.05394)

**<font color=#1a73e8>作者：</font>** Mingyu Li, Dongxia Wu, Yuhui Zhang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Understanding observed cellular phenotypes and generating morphological responses to perturbations are intrinsically linked tasks in microscopy, yet existing models that generate cell images under perturbation map the perturbation identity directly to pixels. This leaves morphological changes entangled in model weights and limits generalization to unseen perturbations. We introduce CellFluent, a unified mixture-of-transformers model that integrates microscopy visual question answering (VQA), localization, and perturbation-conditioned generation, enabling understanding to guide generation both implicitly and explicitly. Implicitly, a two-stage adaptation strategy that learns VQA and localization before generation empirically improves generation quality. Explicitly, we route generation through a text phenotype---an interpretable description of expected morphological changes. This decouples unseen perturbation prediction into reasoning and rendering: simply retrieving descriptions from similar seen compounds improves unseen generation without retraining. Across benchmarks, CellFluent rivals a dedicated understanding specialist (+11.3 GRIT in localization) while setting a new state of the art in generation, cutting FID by 62% (seen) and 30% (unseen) and raising unseen mechanism-of-action (MoA) macro-F1 by 8.7 points over prior methods.

---


### 172. [WBench-Long: Benchmarking Interactive World Models from Minute to Hour](https://arxiv.org/abs/2612.05396)

**<font color=#1a73e8>作者：</font>** Kaining Ying, Hengrui Hu, Siyu Ren 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Interactive world models must follow navigation commands and preserve spatial memory over long interactions. Existing benchmarks rarely evaluate interactions beyond several minutes. We introduce WBench-Long, a benchmark of 840 first-person navigation sessions across 120 environments, with durations from one minute to one hour. Our evaluation uses shared equal-duration inverse-action scripts, local motion estimation to limit accumulated pose estimation drift, and gated revisit verification to exclude stationary or collapsed rollouts. We validate the metrics through controlled failure tests and human studies. Evaluation of 17 open-weight models reveals three failure modes missed by short-session benchmarks. Nearly half reach their native generation limits within minutes and rarely recover earlier places after restarts. Of the 9 models that generate continuously for an hour, 6 show a statistically significant rise in rotation error on identical commands. Optical flow confirms a loss of turn direction in 3 of these models. Revisit success also declines with the interval between visits across all architectures. Even the strongest model passes 82.52% of revisits within 2 minutes but only 19.39% beyond 10 minutes. Sustained control and spatial memory remain open challenges for hour-long interactive world modeling.

---


### 173. [Native Evasion Is Not Removal: Recovery-Aware Evaluation and Pathway-Restricted Regeneration for Latent Watermarks](https://arxiv.org/abs/2612.05397)

**<font color=#1a73e8>作者：</font>** Hon Ming Yam, Chun Pong Lau  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Diffusion models can hide a watermark in the random noise from which an image is generated. Attacks that try to remove it are usually judged by one question: does the provider's standard detector still find it? We show that this overstates removal. A verifier can re-run its test in a few cheap ways: invert the image with another number of steps, test the sign-flipped noise, recompress the image, or, in a reference-assisted setting that still holds the original image, align the two first. On 128 Stable Diffusion XL images, these tests find the watermark again in 41 of the 127 images that Imprint appeared to clean, using the attacked image alone, and alignment finds it in 106 of the 128 images cleaned by the Next Frame Prediction Attack (NFPA). To see what lets an attack evade these tests, we trace each route by which information from the original reaches the attacked image, and limit how much each route can carry. If the noisy starting image keeps almost nothing, the image-only tests miss the watermark in 99.8\% of outputs, but the subject survives in only 7.6\%. Our pathway-restricted regeneration (PRR) therefore splits the two jobs: it starts from fresh noise, which carries no watermark, and passes content only through DINOv2 features, which describe what the image shows. A data-processing bound limits what an image-only verifier can find to what those features carry. At detection thresholds set on clean images, PRR keeps the main subject and passes every test on 98.6\% of 1,024 outputs across four Gaussian Shading and Tree-Ring settings, more than every compared attack.

---


### 174. [Homogeneous control of security functions via cross-domain delegation](https://arxiv.org/abs/2612.05409)

**<font color=#1a73e8>作者：</font>** Nicola Poidomani, Daniele Canavese, Daniele Bringhenti 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Open Command and Control (OpenC2) was designed to facilitate the orchestration of heterogeneous cyber-defense technologies through a vendor-agnostic language. However, while the standard integrates secure transfer protocols, it lacks a common prescriptive mechanism for IAM. This choice leaves a significant architectural gap, jeopardizing the applicability of Managed Security Service (MSS), where cross-domain delegation is a critical issue.
This paper addresses this gap by proposing a robust IAM framework based on the OAuth2 mechanism. Our work addresses the "impedance mismatch" between the browser-centric approach of OAuth2 and automated, non-interactive OpenC2 controllers. To this end, we introduce a novel Headless User Agent component that manages user credentials without requiring human interaction via a browser or other tools. Additionally, we integrate fine-grained access control for the execution of OpenC2 commands, which implements the basic security principle of least privileges.
The overall solution is implemented as a modular extension of the otupy OpenC2 library, and supports both HTTP and MQTT transfer bindings. Experimental validation demonstrates the functional correctness of the identity management and access control layers. At the same time, performance analysis quantifies the overhead introduced by per-request token introspection at approximately 14.5 ms, confirming the approach's viability for real-time operational environments.

---


### 175. [Iterative Pose Computation from Line Correspondences](https://arxiv.org/abs/2612.05421)

**<font color=#1a73e8>作者：</font>** Stéphane Christy, Radu Horaud  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> This paper presents a method for estimating the position and orientation of a camera with respect to a known 3-D object from line correspondences. The main idea of the method is to estimate a pose with either a weak perspective or a paraperspective camera model and to improve this pose iteratively. At convergence the result is compatible with a perspective camera model. This iterative improvement of a linear (affine) camera model has already been used for points but has never been extended to lines. Known methods which compute pose from line correspondences deal with a set of nonlinear equations which are solved either in closed-form or using minimization techniques. These methods have to deal with multiple solutions. In contrast our method starts with a solution which is very close to the true solution and converges in very few iterations (typically three to five iterations). The rank analysis of the linear system to be solved at each iteration allows us to characterize geometric configurations which defeat the algorithm.

---


### 176. [UnitFL: Low-Latency Heterogeneous Federated Learning across the Edge-Cloud Continuum](https://arxiv.org/abs/2612.05426)

**<font color=#1a73e8>作者：</font>** Vid Rebol, Dragi Kimovski  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Federated Learning across the computing continuum faces severe challenges from device heterogeneity, data non-IIDness, and uneven global parameter training, which often lead to client drift, high orchestration overhead, and biased global updates. While existing strategies like layer freezing and dynamic dropout adapt to constrained devices, they frequently rely on computationally heavy greedy heuristics or suffer from uneven parameter training. To bridge this gap, this paper introduces UnitFL, a novel algorithm for neural network partitioning and resource-aware, in-advance task distribution. UnitFL replaces heavy greedy matching with a rolling-window unit distribution heuristic to guarantee structural training evenness while significantly reducing runtime overhead. Comprehensive evaluations across DenseNet-40 and ResNet-18 architectures under Gaussian and Uniform device capacity profiles demonstrate that UnitFL eliminates per-round computation overhead and achieves faster wall-clock execution times compared to state-of-the-art frameworks. Although trade-offs exist regarding low-power device utilization, UnitFL successfully establishes that structural training evenness and lower runtime overhead are highly achievable in heterogeneous FL environments.

---


### 177. [A Secure, End-to-End Encrypted Protocol for Item Tracking via BLE Beacons](https://arxiv.org/abs/2612.05430)

**<font color=#1a73e8>作者：</font>** Avinatan Hassidim, David Lazarov, Yossi Matias 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Crowdsourced Bluetooth Low Energy (BLE) beacon networks allow lost or stolen items to be located by leveraging nearby observer devices, such as smartphones and smart home appliances, to relay location reports through a cloud service. Operating such networks safely at scale requires protecting beacon owners as well as reporting observers against unauthorized tracking and ensuring that sensitive location telemetry remains confidential, even from the cloud service provider. We present here Eddystone-E2EE-EID, a cryptographic extension of Eddystone-EID which uses public-key mechanisms for arbitrary, unpaired observers to encrypt location reports end-to-end without trusting a central intermediary, while preventing persistent tracking of static identifiers via symmetric key rotation. During provisioning, the beacon and owner device establish a shared Ephemeral Identity Key (EIK), from which the beacon derives rotating elliptic curve public keys broadcast as compact Ephemeral Identifiers (EIDs). Discovering observers encrypt location reports using an ECIES-style hybrid scheme combining Elliptic Curve Diffie-Hellman (ECDH) key agreement and authenticated symmetric encryption, while the cloud service indexes only truncated EID hashes and ephemeral ciphertexts. Eddystone-E2EE-EID forms the foundation of Google's Find Hub network protocol. This design guarantees end-to-end confidentiality, mutual anonymity between owners and observers, and strict cloud data minimization within a lightweight computational and storage budget of a few thousand arithmetic operations per rotation and a compact daily index footprint per beacon.

---


### 178. [Breaking the Feedback Loop: Counterfactual Dual Reallocation for Multimodal Imbalanced Learning](https://arxiv.org/abs/2612.05437)

**<font color=#1a73e8>作者：</font>** Siqi Lu, Yongbin Zheng, Jianhang Yao 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multimodal imbalanced learning aims to prevent multimodal models from over-relying on a subset of modalities and under-exploiting complementary evidence. Existing methods primarily mitigate modality competition by regulating encoder optimization, overlooking the role of the decision layer in allocating classwise evidence and returning supervision to modality encoders. In this paper, we identify an imbalance-reinforcing feedback loop: unequal modality learning biases classwise decision allocation, which in turn determines the supervision returned to each modality, reinforcing the imbalance. Encoder-side modulation can rebalance encoder optimization, yet it cannot directly intervene in the decision layer that determines the supervision returned to each modality. To interrupt this feedback loop, we propose Counterfactual Dual Reallocation (CDR), a dual-sided optimization framework. On the encoder side, CDR preserves modality-specific supervision through counterfactual residual transport. On the decision side, CDR reallocates classwise decision updates according to counterfactual modality evidence, with detached evidence accumulated over each epoch to provide reliable guidance despite sparse class observations within individual mini-batches. CDR introduces no additional trainable parameters or inference overhead while consistently improving both multimodal performance and robustness across multiple benchmarks, fusion architectures, and controlled settings.

---


### 179. [AirViewCars: Aerial Views for Active Fine-Grained Vehicle Recognition](https://arxiv.org/abs/2612.05439)

**<font color=#1a73e8>作者：</font>** Lan Luo, Haojia Wei, Jue Chen 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Fine-grained vehicle recognition has largely been studied from ground-level views, while vision systems for future three-dimensional traffic will need to recognize vehicles from a wider range of viewpoints. From the air, the visible parts, projected shape, and scale of fine details change, so cues that distinguish models on the ground may no longer be reliable. To study this shift, we introduce \datasetname, a multi-view dataset of parked ground vehicles photographed by a drone at varying elevation angles and flight altitudes. It provides vehicle crops with brand and model labels and links views of the same car to vehicle-relative camera positions. Spatial maps of recognition accuracy show that informative viewing regions can differ even between models of the same brand. This motivates a reinforcement learning framework for active recognition on recorded views. In replay, a shared recognizer combines the acquired images, and a policy uses its predictions and the supplied camera positions to select a viewpoint before its image is revealed. We evaluate accuracy as a function of view count and estimated acquisition time, including travel and capture. Learned selection improves accuracy over random acquisition, especially when only a few views are available. Brand-specific adaptation further improves recognition as observations accumulate. The dataset, analysis, and framework provide a basis for studying how drones can gather discriminative aerial evidence within a limited observation budget.

---


### 180. [G2GTS: Role-Aware Multimodal Time-Series Forecasting via Sequential Factual Grounding and Predictive Guidance](https://arxiv.org/abs/2612.05442)

**<font color=#1a73e8>作者：</font>** Yumi Lee, Seungyeon Rhee, Gyuri Byun 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Recent multimodal approaches have incorporated textual information into time-series forecasting. However, most existing methods either use text as prompts or simply fuse it with time-series representations, implicitly assuming that all textual information is equally informative. We hypothesize that the usefulness of textual information depends on its semantic role and that different narratives should therefore be modeled differently during the forecasting process. Text may be redundant when historical observations are already sufficient, while noisy textual information may even degrade forecasting performance. To address this issue, we propose G2GTS (Grounding-to-Guidance Time-Series forecasting). G2GTS separates textual information into factual (grounding) and predictive (guidance) narratives, and introduces a two-stage sequential fusion framework together with a novel Dual-Narrative Integration (DNI) loss to jointly learn cross-modal alignment and role-conditioned disentanglement. Furthermore, a noise-aware gating mechanism adaptively regulates the predictive guidance signal through contrastive learning with perturbed textual representations. Collectively, these components provide a principled framework for addressing when, what, and how textual information should be incorporated into forecasting. Extensive experiments on the Time-MMD benchmark demonstrate the effectiveness of G2GTS across nine domains and eight forecasting backbones. Code is provided in the supplementary material.

---


### 181. [CrossDID: Privacy-preserving and Accountable Cross-chain Decentralized Identity Management with Proactive Committees](https://arxiv.org/abs/2612.05445)

**<font color=#1a73e8>作者：</font>** Jie Yin, Fuyi Wang, Yang Xiao 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Decentralized identity (DID) deployments remain fragmented across heterogeneous blockchains, so a verifier in one domain cannot readily validate identity and credential states maintained in another. Existing cross-chain protocols mainly support asset transfer or generic state relaying, and long-lived committees remain vulnerable to mobile adversaries that accumulate signing shares across epochs. We propose CrossDID, a privacy-preserving and accountable framework for cross-chain DID and verifiable credential (VC) state certification under proactive committee evolution. At its core, proactive predicate blind threshold signatures (PPBTS) allow a committee to jointly endorse a typed identity-state object only when its hidden witness satisfies an object-specific predicate. PPBTS protects witness privacy, provides publicly verifiable evidence for malformed authenticated responses, and refreshes shares across epochs under a stable verification key. Built on PPBTS, CrossDID certifies DID registrations, issuer-authorized credential-state roots, and revocation states for independent target-domain verification while rejecting stale revocation states. We formally prove the security of PPBTS and establish authenticity, privacy, accountable auditing, proactive security, and rollback resistance for CrossDID. Under a standardized verifier-side workload, CrossDID demonstrates at least a 12.6$\times$ improvement in verification efficiency over three state-of-the-art cross-chain DID schemes, at a combined target-chain verification cost of 167,375 gas.

---


### 182. [Observable-Aligned Learning: Estimation Under Distributional and Dynamical Constraints](https://arxiv.org/abs/2612.05448)

**<font color=#1a73e8>作者：</font>** Fu Li  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> A surrogate can assign high frequencies to the wrong elastic chains and still reproduce the fraction above a threshold. A relaxation curve depends on the order of fluctuations. Our estimator evaluates either observable under a surrogate state or process law. Observable-Aligned Learning (OAL) constructs this law from a given descriptor. Generalized OAL compares candidate descriptors using environment-aligned target samples supplied without instance links, holding each map fixed across validation environments. We give conditions for certifying improvement over a historical target-only estimate even when several representations remain plausible. Descriptor selection improved on both sign selection and target history for red wine quality. Target history gave smaller distribution errors on rolling bike-rental data. In simulated chains, screening for threshold probability gave smaller threshold errors than screening for the full distribution. Cost savings at the required full-distribution accuracy remain unproven. In a switching process with a matching relaxation mode, screening on covariance reduced held-out covariance error relative to marginal screening, while its advantage over target history was inconclusive. At the shifted coordinate, the fixed descriptor beat covariance selection in every replicate.

---


### 183. [NASReplayLab: An Experimental Analysis of Downlink NAS Replay Protection in the srsRAN 4G UE](https://arxiv.org/abs/2612.05449)

**<font color=#1a73e8>作者：</font>** Saad Kabir Uddin, Raihan Islam Arnob  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Once NAS security is active, LTE signalling between a device (UE) and the Mobility Management Entity (MME) is integrity protected, and the receiver should accept each NAS COUNT value only once. We tested whether srsUE, the UE in the open-source srsRAN 4G stack, enforces this for downlink messages. We ran srsUE, srsENB and srsEPC over ZeroMQ loopback on one host, added logging to the UE's NAS receive path that records delivery, integrity verification, dispatch and drops, and modified the EPC to resend recorded NAS messages. We compared four cases: a normal attach, a repeated plaintext Authentication Request before security, a repeated integrity-protected EMM Information in the same session, and an EMM Information from one session sent into another. The UE rejected the message from the other session but accepted the repeated protected message: both copies passed the integrity check, the handler ran twice, and the stored receive COUNT went from 3 back to 2. The cause is in nas_base::integrity_check, which builds the COUNT from the received sequence number and stores it after any MAC match without checking that it is newer than COUNT values already accepted. The same root cause was reported for srsUE's 5G NAS in a public srsRAN issue; because the 4G and 5G NAS classes share this function, our results independently confirm it on the 4G EPS path, with packet-level evidence and a cross-context control. Source inspection shows the same code on the current master branch. Each case was run once with null ciphering, and EMM Information does not change registration state.

---


### 184. [Photo2Pano: Calibration-Free Cross-Modal Camera Orientation and Field-of-View Estimation by Matching Photographs to Synthetic Panoramas](https://arxiv.org/abs/2612.05452)

**<font color=#1a73e8>作者：</font>** Martin Kubicka, Martin Cadik, Tomas Polasek  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Many outdoor photos carry a location tag, yet almost none record camera orientation. Naming mountain peaks, anchoring outdoor augmented reality, verifying images, and navigating drones or autonomous vehicles all require the missing 3-DoF orientation. Existing methods match skylines, edges, or semantic segments to a panorama rendered from a digital elevation model (DEM). However, they require a known field-of-view (FoV) and fail when clouds, snow, or foreground objects hide those cues. We present Photo2Pano, a cross-modal transformer that predicts the 3-DoF orientation of an uncalibrated photo from a rendered DEM panorama. Operating without a known FoV, it remains accurate even under partial occlusion, weather, and seasonal changes. Further, we introduce the Photo2Pano dataset, pairing over 20,000 mountain photos with rendered panoramas, ground-truth poses, and FoVs for training and evaluation. Compared with baselines given a known FoV on an established benchmark, Photo2Pano reduces the best mean error almost threefold and the best median by a quarter. Moreover, an auxiliary head estimates the FoV comparably to single-image methods fine-tuned on the Photo2Pano dataset. Code, models and the dataset are available at this https URL.

---


### 185. [DIDBridge: Dynamic and Verifiable Cross-Chain Identity Governance](https://arxiv.org/abs/2612.05454)

**<font color=#1a73e8>作者：</font>** Jie Yin, Fuyi Wang, Yang Xiao 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Web3 has evolved into a multi-chain ecosystem, yet identity and trust remain fragmented: verified users and reputable entities cannot carry their credibility across chains. Existing frameworks based on Decentralized Identifiers (DIDs) support reusable credentials but lack protocol-level lifecycle governance, so identity states are difficult to authenticate and accept across chains. To address this gap, we present DIDBridge, a dynamic and verifiable framework for cross-chain identity governance that enables target domains to accept source-authorized identity and credential states under evolving committee policies. At its core, a Predicate-Weighted Threshold Signature (PWTS) scheme encodes weighted, predicate-constrained authorization as a succinct certificate in which the same signer subset both produces the aggregate signature and satisfies the required weight and policy predicate, preventing semantic splicing and enabling compact verification. An incentive mechanism based on a Verifiable Trust Index (VTI) governs committee evolution: publicly verifiable VTI states determine governance authority, while penalties and lost future benefits deter attributable misconduct and rational collusion. Authenticated committee responses further yield publicly verifiable attribution evidence without a single trusted auditor. We prove certificate unforgeability, context and same-subset binding, selection-witness privacy relative to public inputs, and publicly verifiable audit opening. Experiments show that DIDBridge reduces cross-chain authentication latency by 81% compared with the state-of-the-art Zecchini scheme, with $O(1)$ core certificate verification.

---


### 186. [Evaluating Enterprise Agents From the Traces They Leave](https://arxiv.org/abs/2612.05459)

**<font color=#1a73e8>作者：</font>** Lorenzo Antonelli, Negar Arabzadeh, Mert Cemri 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> The adoption of AI agents in enterprise environments is hindered by unreliability, motivating researchers to benchmark the behavior of agents and test their capabilities. Amid a fast-growing body of evaluation frameworks, enterprise practitioners face two gaps. On the one hand, they lack a structured view on the available evaluation frameworks that match their practical constraints; on the other, enterprise agents may be poorly served by general-purpose frameworks, which often rely on invasive instrumentation, may not extract business-focused metrics out of the box, and may not provide deep auditability. In this paper, we address both gaps. First, we organize 93 publicly available evaluation frameworks into a taxonomy around three levels of questions that directly reflect adoption requirements. The result is a map that connects the main constraints of the evaluators with the appropriate corresponding tools. Second, we introduce Syllo-Eval, a novel post hoc evaluation framework that collects agent traces from the existing observability platform without additional instrumentation; offers both traditional and business-oriented metrics; and provides fine-grained auditability via metadata associated to each computed score. We use Syllo-Eval on 4 open-source agents across 3 public benchmarks, finding that it agrees with human judgments; that it matches reference labels on document relevance more closely than the best established frameworks; and that, on retrieved contexts of 800k tokens, it recovers more gold documents than the strongest baseline (counting its unscored lists as zero).

---


### 187. [Solving One Problem with Another: Linear-Cost Diffusion for Long-Context Language Modeling](https://arxiv.org/abs/2612.05460)

**<font color=#1a73e8>作者：</font>** Jiaquan Zhang, Yunbo Long, Pengze Li 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Long-context generation must integrate distant evidence while controlling the cost of repeated token prediction. We present LaLanD (Linear Attention Language Diffusion), which combines absorbing-mask diffusion with bidirectional RWKV-7 recurrence. Each round predicts unresolved tokens from the observed context and previously revealed answer tokens. Independently parameterized forward and reverse RWKV-7 streams are combined by a token- and feature-dependent gate. Noise-level modulation conditions the fused representation on the denoising stage. This design integrates visible evidence from both directions within each pass, while the evolving answer canvas supplies updated conditioning across rounds. LaLanD 1.3B, trained from scratch on 120B DCLM tokens, achieves lower masked-diffusion perplexity estimates on five of seven test corpora than published full-attention MDLM and DiffuMamba results at the same DCLM token budget. Its six-task zero-shot accuracy reaches 40.11%, competitive with the 7.2B RWKV-pretrained B$^3$D-RWKV and above DiffuMamba. LaLanD also leads DiffuMamba on 14 of 16 LongBench-derived tasks, including all seven reading tasks, and preserves a 64K-to-1K relative perplexity of 0.901 versus 21.720. With fixed-size recurrent states, its $K$ full-canvas denoising rounds require $O(K(H+N))$ sequence-mixing operations.

---


### 188. [A Ground-Truth Lab Dataset for Testing How TLS Scanners Report ML-KEM Key Exchange](https://arxiv.org/abs/2612.05462)

**<font color=#1a73e8>作者：</font>** Georgios Feretzakis, Alexandros Papaspyridis  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Organisations migrating to post-quantum cryptography use TLS scanners to check whether their servers negotiate hybrid or post-quantum key exchange, but the scanners are rarely tested against servers whose behaviour is known. We present a small regression dataset: twelve lab endpoints (nginx with OpenSSL 3.5) whose behaviour labels were confirmed by two capture parsers and, where possible, two client implementations across six recorded runs (1,764 handshakes). We scored four open-source scanners in default invocation (sslscan 2.2.3, this http URL 3.2.5, SSLyze 6.1.0, pqaudit 0.2.0). After a disclosed scored pilot, the primary output mappings were frozen before the primary scored output was read, and all 27,387 TCP port 443 connections the scanners made in this primary experiment were captured; in a separate comparison, SSLyze 6.3.1 gave the same mapped answers as 6.1.0. On the capability and version questions, sslscan and this http URL gave no wrong scored answer; SSLyze 6.x does not test for ML-KEM groups, as its 7.0.0 release notes indicate; no scanner gave a false-positive answer on hybrid or pure ML-KEM support; pqaudit 0.2.0 could not complete certificate validation against the lab's private certificate authority. The captured traffic exposed malformed ClientHellos in sslscan and this http URL, both since fixed upstream. Rerunning the lab on sslscan 2.2.4 and pinned development snapshots of this http URL and SSLyze confirmed both fixes, and the tested SSLyze snapshot correctly answered the nine strict-policy cells on which SSLyze 6.1.0 and 6.3.1 had omitted ML-KEM groups; pqaudit 0.3.0, with and without its new CA option, gave 18 correct, 2 wrong and 16 abstained answers on the four accuracy questions, plus 12 descriptive-only cells. Data, code and evidence are released for byte-for-byte replay. The dataset is narrower than existing benchmarks and claims no priority.

---


### 189. [MDGS: Leveraging Temporal Consistency through Motion Dictionary Learning for Dynamic Gaussian Splatting](https://arxiv.org/abs/2612.05465)

**<font color=#1a73e8>作者：</font>** Hiep Nguyen, Thanh Trieu Le Vo, Minh Phuc Nguyen 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Dynamic Gaussian Splatting has recently emerged as a high-performance paradigm for the real-time reconstruction and rendering of non-rigid scenes. Despite its potential, existing methodologies for autonomous driving often necessitate costly manual 3D annotations, such as bounding box priors and object tracks, to supervise motion decomposition. Conversely, contemporary self-supervised alternatives frequently rely on redundant motion parameterizations and uniform temporal modeling, which fail to prioritize capacity for highly dynamic frames. To address these limitations, we introduce MDGS, a self-supervised framework that represents object motion through a learnable shared dictionary of piecewise cubic Bézier motion primitives. Within this architecture, each Gaussian adaptively selects a sparse combination of primitives via a lightweight routing network. We further introduce learnable temporal knot reparameterization to adaptively allocate temporal modeling capacity to difficult time intervals during optimization. Finally, we propose a geometry-aware pseudo-view augmentation strategy that synthesizes intermediate supervisory views via depth warping and pose interpolation, improving training robustness under sparse viewpoint and temporal coverage.

---


### 190. [Reading Point Tracks from Frozen Video Diffusion Transformers](https://arxiv.org/abs/2612.05472)

**<font color=#1a73e8>作者：</font>** Luca Scharr, Paolo Favaro  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We show that readout design substantially improves point tracking from frozen video diffusion transformers, without training a tracking network. Our readout combines confidence-weighted attention heads, bilinear source sampling, local position decoding and visibility estimation from one transformer block. All settings are selected on 20 labelled synthetic clips and transferred unchanged to real videos. CogVideoX-2B reaches 45.21 average Jaccard (AJ) on TAP-Vid DAVIS and 44.00 on Kinetics. Evaluating released HeFT on the same videos, queries and checkpoints with the official TAP-Vid first-query metric establishes gains on both benchmarks for CogVideoX and Wan, including +18.62 and +12.77 AJ on Kinetics. Controlled ablations on both backbones show why localisation improves: bilinear source sampling and local decoding reinforce each other, and most of the local-decoding gain comes from predicting positions between token centres. On CogVideoX, confidence weighting further improves head aggregation, whereas tested block combinations give no clear gain on the synthetic selection set. Across six checkpoints from three generator families, larger models do not consistently improve tracking under this readout. Our readout improves zero-shot correspondence estimation while keeping the video generator frozen.

---


### 191. [Leave Traces Wherever It Goes: Localized Watermark Recovery for Image-to-Video Generation](https://arxiv.org/abs/2612.05475)

**<font color=#1a73e8>作者：</font>** Yu-Feng Chen, Wei-Han Chen, Chun-Shien Lu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Although existing image watermarking methods are robust to standard distortions, image-to-video (I2V) generation introduces object motion, viewpoint changes, and scene transitions that can progressively weaken watermark evidence across frames. This allows an adversary to exploit this degradation by discarding early frames with stronger watermark evidence and sharing only a later clip. Moreover, usable watermark signals may persist only in parts of the retained frames when the scene changes. These challenges motivate a training framework that models I2V-induced transformations for localized watermark recovery. We propose Temporal Resiliency and Adaptive Instance Localization (TRAIL), a localized watermarking framework trained with an I2V-simulated noise layer for I2V provenance tracing. The layer uses instruction-based image editing with source-preserving prompts to synthesize camera-view variations guided by an empirical I2V transformation prior and to replace backgrounds. We pair the edited images with masks reconstructed using image correspondences to provide adaptive supervision for localized watermark recovery without sampling full I2V sequences during training. Across five I2V generators, TRAIL outperforms WAM by 2.5% and 4.1% in bit accuracy under shot-transition and motion prompts, respectively.

---


### 192. [The Price of a Vocabulary: Finite-Sample Laws for Time-Series Tokenization](https://arxiv.org/abs/2612.05476)

**<font color=#1a73e8>作者：</font>** Lining Hu, Ting Liu, Yuzhuo Fu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Tokenized time-series foundation models quantize continuous values into a finite vocabulary before sequence modeling. We develop a finite-sample theory of how large that vocabulary should be, separating input resolution (how finely history is read) from output resolution (how finely forecasts are stated). The central difficulty is that the vocabulary also partitions the training sample across discrete contexts: a worst-case analysis charges for every representable context, yet real series occupy only a small, nonuniform fraction. Our Wasserstein risk bound charges instead for occupancy -- how often each context actually occurs -- with rate-matching lower bounds, and balancing estimation against distortion yields, for fixed-range scalar grids, the vocabulary scaling law $B^* \asymp n^{1/(d+2)}$, where $d$ is the occupancy dimension of the context stream. A second theorem prices the output side: estimators that reserve a fixed prior mass on every output cell regardless of the data admit a finite optimal output vocabulary growing as the square root of the label count. Whether trained softmax heads obey the output-side law is a hypothesis we test, not a consequence of the theorems. Occupancy-based selection recovers the oracle vocabulary in 30 of 30 synthetic runs where nominal context counting incurs up to 72% median regret. Across eight datasets and two architectures trained from scratch, coarse input vocabularies match or improve CRPS on seven of eight datasets (by up to 21%), the finest output vocabulary is best on only one, and nine pretrained forecasters tolerate inputs discretized to 512-1024 bins. Supervising every position rather than only the last lowers the fine-output penalty on six of eight datasets by point estimate (three nominally significant, one significantly reversed) and moves the best tested output vocabulary up on three datasets and down on none.

---


### 193. [Gaussian Mixture Models on SE(2): A Method for Sparsifying Position-Orientation Data](https://arxiv.org/abs/2612.05485)

**<font color=#1a73e8>作者：</font>** Remco Duits, Finn Sherry, Leanne Vis 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We introduce multi-scale roto-translational total variation (MS-RT-TV) flow, a translation, rotation, and scaling equivariant multi- scale crossing-preserving flow on images via total variation flows on continuous wavelet transform (CWT) coefficients. We prove SIM(2)- equivariance of the effective operators in the image domain, and we show how the flows move locally along specific geodesics that can be approx- imated with specific exponential curves in SIM(2). For this we prove an approximation theorem, and show that for reasonable settings of the left-invariant metric parameters the approximations are good. We include experimental denoising experiments. Our proposed MS-RT- TV achieves higher PSNR than roto-translational total variation (RT- TV) flow, which uses total variation flows on SE(2), revealing the perfor- mance benefit of the multi-scale decomposition in SIM(2). MS-RT-TV also attains higher PSNR than non-PDE based methods, such as soft- thresholding of CWT coefficients and BM3D.

---


### 194. [RNDP-MAE: Multi-scale Contrastive 3D Representation Learning from Point Clouds and RGB-D Images with Masked Autoencoders](https://arxiv.org/abs/2612.05486)

**<font color=#1a73e8>作者：</font>** Shihab Aaqil Ahamed, Akthas Absar, Shanaka Liyanaarachchi 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Existing point cloud-based Masked Autoencoders (MAEs) often focus either on RGB images or depth data in isolation, failing to fully leverage the rich, complementary information present in corresponding rendered RGB-D (RGB and depth) images. These RGB-D images capture both colour and geometric features that are crucial for distinguishing semantically similar objects. To address this limitation, we propose RNDP-MAE, a self-supervised MAE pre-training framework that integrates multi-scale point clouds with RGB-D images to maximize mutual multi-scale 3D-2D feature correspondence. Our approach adopts two strategies: first, 2D semantic-guided masking with 2D-semantic reconstruction to distil learned 2D semantic knowledge from depth data into 3D point clouds. Second, multi-scale contrastive learning to enforce 3D-2D correspondence by maximizing agreement between visible token embeddings learned from point clouds and RGB images in a shared multi-scale feature space. This joint learning objective extracts geometric and colour features by combining the 3D-2D feature correspondence across modalities crucial for acquiring rich label-free learning supervisory signals from point clouds and images in a self-supervised fashion. Extensive experiments demonstrate that the proposed method surpasses the state-of-the-art approaches. Furthermore, ablation studies highlight the significance of using RGB-D images in conjunction and validate the potency of RNDP-MAE in capturing 3D-2D feature correspondences for transferable 3D representation learning.

---


### 195. [Padding Picks a Corner: Understanding and Mitigating the Corner Sink in Hierarchical Vision Transformers](https://arxiv.org/abs/2612.05489)

**<font color=#1a73e8>作者：</font>** Ziang Fu, Yanbin Liu, Xiaolin Zhang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> High-norm outliers and attention sinks in plain ViTs have been well studied and motivated register-based approaches. Hierarchical ViTs (HViTs) improve efficiency through progressive spatial reduction and convolutional operators, but how these architectural choices shape sink behavior remains less understood. In this paper, we uncover a distinct phenomenon, the Corner Sink: HViTs with padded downsampling consistently develop a high-norm token at the top-left corner across inputs and architectures. To understand this behavior, we conduct a controlled study of PVTv2 and trace its lifecycle from corner-feature formation to attention-sink selection. We find that asymmetric padding exposure induces padding-sensitive convolutional responses that progressively form and amplify a shared corner component. A learned query bias then selects this component as a persistent attention sink. We further show that corner-feature formation and sink selection are distinct but connected. Based on this insight, we introduce two complementary training-free interventions. Dual-Padding Register (DPR) separates the sink from spatial features, while Informative Value Readout (IVR) makes its readout image-dependent. DPR suppresses corner dominance across diverse HViTs and yields cleaner spatial representations. Combined with IVR, it improves frozen-backbone segmentation and depth estimation while largely preserving classification accuracy.

---


### 196. [REPR: Representation Reconstruction for End-to-End Tuning with Latent Diffusion Models](https://arxiv.org/abs/2612.05496)

**<font color=#1a73e8>作者：</font>** Haowen Cui, Ge Wu, Shuo Chen 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Representation alignment has emerged as an effective approach for end-to-end training of latent diffusion models. However, semantic supervision from pretrained visual representations in existing end-to-end methods is confined to specific components of latent diffusion models. In this paper, we introduce REPresentation Reconstruction (REPR), a new framework for end-to-end training that extends pretrained semantic supervision throughout the entire latent diffusion pipeline. REPR augments input images with learnable tokens and jointly encodes them using an VAE. The VAE is trained to reconstruct not only the image but also its pretrained visual representations, encouraging the latent space to retain semantic information alongside visual details. During denoising, REPR further aligns features of the clean latent estimated from the predicted velocity with the pretrained visual representations. These objectives together promote semantic consistency across autoencoding and denoising. On ImageNet at 256$\times$256 resolution, REPR achieves a gFID of 2.76 without classifier-free guidance after only 80 end-to-end training epochs. Moreover, REPR demonstrates remarkable convergence acceleration, achieving 80$\times$ and 35$\times$ faster training than SiT and REPA, respectively.

---


### 197. [Understanding the Role of Dropout in Deep Echo State Networks](https://arxiv.org/abs/2612.05500)

**<font color=#1a73e8>作者：</font>** Mario Mallea, Àngela Nebot, Francisco Mugica  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Deep Echo State Networks (Deep ESNs) leverage hierarchical representations to capture multiple temporal scales efficiently. However, we show that the sequential application of randomized nonlinear mappings accumulates collinear features, deteriorates the condition number of the readout, and amplifies estimator variance. The standard closed form solution of Deep ESNs based on ridge regression fails to address these depth induced correlations. To address this, we formalize the first dropout framework for Deep ESNs. We derive a closed-form readout solution that acts as both a feature preconditioner and an adaptive variance penalty. We explore various dropout strategies, ranging from conventional fixed rates to dynamically calibrated rates based on linear and mutual information redundancy metrics at both intra layer and inter layer levels. Extensive evaluations on controlled benchmarks reveal that increasing the dropout rate in deeper layers acts as a powerful structural bias, dominating generalization improvements under noise. Furthermore, real-world energy forecasting experiments confirm the accuracy and computational efficiency of the proposed Deep ESN Dropout framework.

---


### 198. [RadGB: Joint Radar-RGB Driving Video Generation, Rain or Shine](https://arxiv.org/abs/2612.05501)

**<font color=#1a73e8>作者：</font>** Merav Keidar, Tzofi Klinghoffer, Tomer Borreda 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Generative simulators for driving produce mostly camera video, leaving out radar, which measures range and radial velocity directly, even in darkness and glare, where cameras degrade. Existing radar generators derive radar from camera or LiDAR data, so a radar scenario can be specified only through that sensor. In poor visibility, the camera carries too little of the scene to specify a safety-critical event such as a truck braking 50 m ahead, and so does the radar derived from it. We present RadGB, to our knowledge the first generative model of joint camera and radar sequences. The user describes a scene with any combination of 3D object boxes over time, ego trajectory, text, and camera frames, and RadGB generates both sensors from it, keeping the radar tied to the scene even when the camera sees little. Building on a pretrained video diffusion model, we find, strikingly, that video pretraining transfers to radar, which the model never saw, halving the Doppler error compared with random initialization. On MAN TruckScenes, a camera-radar detector trained on real data keeps 70% of its real-data mAP on our scenes in poor visibility, versus 29% on scenes from a cascade of existing video and camera-to-radar generators retrained with the same inputs. On nuScenes, with a different vehicle and radar, a camera-radar detector keeps 84% on our scenes, versus 52%. Added to limited real data, our scenes improve fusion detection by 3.6 mAP, and editing the scene description changes both sensors. Together, these results make it practical to train and test radar perception across scenarios and visibilities, specified directly rather than through a camera.

---


### 199. [MayDay, Workplace Companion AI](https://arxiv.org/abs/2612.05502)

**<font color=#1a73e8>作者：</font>** Azarang Etemadi, Pavankumar Chandankar, Gururaj Shetty  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> MayDay is an AI-driven workplace companion designed to enhance productivity by effectively managing interruptions, reducing cognitive load, and promoting overall well-being in the workplace. This AI system prioritizes critical notifications, filters non-essential distractions, and facilitates smooth resumption of tasks after interruptions. Additionally, MayDay promotes physical and mental well-being by integrating stress-reduction techniques, personalized breaks, and social connection reminders. By automating routine tasks, encouraging self-care, and fostering enjoyment, MayDay aims to create a healthier, more focused work environment. This report explores the development process, design methodology, and user-centered research behind MayDay, which aims to transform how users approach work, reduce distractions, and maintain a balance between productivity and well-being.

---


### 200. [ContiStyle3D: Continuous Reference-Guided 3D Stylization with Texture-Color Control](https://arxiv.org/abs/2612.05511)

**<font color=#1a73e8>作者：</font>** Kangneng Zhou, Tao Wu, Linxuan Li 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Disentangling texture and color in 3D stylization remains challenging, as both attributes interact through a shared nonlinear decoder, making independent control difficult. We propose \textbf{\ourmethod}, a novel framework for continuous and disentangled texture-color stylization in TRELLIS structured latent space. Our approach first constructs a texture-enhanced carrier while preserving the source geometry, then independently fits color transformations to the original and textured carriers. The resulting four latent endpoints define an interaction-aware bilinear surface, enabling smooth, continuous control over texture and color while exactly preserving all four endpoint states. Unlike conventional additive interpolation, our formulation explicitly models the interaction between texture and color transformations, allowing the color direction to adapt to varying texture strengths. Extensive experiments across TRELLIS.1, TRELLIS.2, and Hunyuan3D 2.1 demonstrate the generalizability of our approach across different 3D generation backbones, while preserving content structure and enabling flexible two-attribute stylization.

---


> [!TIP]
> 当前位于：**151-200**（第 4/7 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | **151-200** | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-323](./part-07.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
