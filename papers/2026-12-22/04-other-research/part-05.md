# 📦 其他研究 | 2026年12月22日

> 本类共 **288** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**201-250**（第 5/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | **201-250** | [251-288](./part-06.md)

---

### 201. [BiasBreakers@CC-MMD 2026: Token-Level Graph Reasoning for Single-Culture Misogynous Meme Detection](https://arxiv.org/abs/2612.30747)

**<font color=#1a73e8>作者：</font>** Supriya Chanda, Nilendu Adhikary, Sukomal Pal  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> The increasing spread of harmful memes on social media has made automatic misogyny detection an important challenge due to implicit semantics, sarcasm, and visual-textual interactions. In this paper, team BiasBreakers presents a lightweight multimodal framework for misogynistic meme classification in the CC-MMD shared task this https URL, Subtask A. The proposed framework integrates transformer-based textual features, visual embeddings, and graph-based linguistic modeling to capture contextual relationships in memes. Graph Attention Networks (GAT) and attention-based multimodal fusion enable robust and computationally efficient misogynistic meme classification. The implementation details and source code of our work is publicly available at this https URL

---


### 202. [WorldMirror 3: Scalable Feed-Forward 3D Reconstruction with Geometry-Aware Sparse Attention](https://arxiv.org/abs/2612.30758)

**<font color=#1a73e8>作者：</font>** Pengfei Wang, Zhenwei Wang, Yijia Guo 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Feed-forward reconstruction models such as VGGT perform well on small- and medium-scale scenes but degrade in both accuracy and efficiency on large-scale scenes, largely due to the use of global attention, whose cost grows quadratically with the number of views. We present WorldMirror 3, a feed-forward model that remains accurate, generalizable, and efficient from small to large scenes with thousands of views. Our key insight is to allocate attention according to how geometry emerges across network layers. We use lightweight register attention in early layers where exchanging coarse context suffices, retain global attention in intermediate layers to establish cross-view correspondences, and introduce geometry-aware sparse attention in deeper layers: guided by intermediate camera and depth predictions, patch tokens are lifted into a shared 3D space and attend to local 3D neighbors across views, making patch-to-patch attention linear in the number of views. This design substantially cuts memory and compute without losing accuracy, enabling training with higher-resolution images and more views per scene under the same budget. We further leverage unlabeled internet videos via asymmetric-context self-distillation for stronger generalization. WorldMirror 3 achieves state-of-the-art results across static and dynamic scenes, varied resolutions, and zero-shot $360^\circ$ panoramas. On SpatialBench, it reduces large-scale trajectory error by 41.6% and medium-scale depth AbsRel by 50.4% while improving pose $\mathrm{AUC}@30^\circ$ by 17.9% over VGGT, and runs $4.5\times$ faster at 600 frames while scaling to 2,000+ frames on one GPU where VGGT runs out of memory.

---


### 203. [A Single Label is All You Need: Density-based Label Propagation on Vision Transformer Embeddings](https://arxiv.org/abs/2612.30763)

**<font color=#1a73e8>作者：</font>** Sebastian Salwig, Till Kahlke, Jörg Lücke  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We address the task of image classification with extremely few labels by combining state-of-the-art graph-based semi-supervised learning (GSSL) with state-of-the-art self-supervised image embeddings. Concretely, we employ an ensemble approach based on a GSSL method that constructs sparse graphs for label propagation on flexible mixtures of factor analyzers. To obtain high-quality embeddings, we leverage recent self-supervised vision transformers, particularly DINOv3. Our approach combines large-scale representations learned by two different model architectures, comprising up to 840 M parameters for DINOv3 and up to 717 M parameters for an ensemble of GSSL models. Nevertheless, learning remains highly efficient, as DINOv3 is applied with frozen parameters and the GSSL ensemble is trained via sublinear variational optimization. For instance, training on ImageNet-1k requires fewer than ten GPU hours. We evaluate our approach on four standard computer vision benchmarks (CIFAR-10, CIFAR-100, STL-10, and ImageNet-1k) at the natural limit of one label per class as well as in settings with few labels per class. Across all four benchmarks, we report new state-of-the-art results. On ImageNet-1k with just five labels per class, our method obtains Top-1 and Top-5 error rates below 20 % and 6 %, respectively. On CIFAR-10 with only one label per class, our approach is the first to achieve a median error rate below 1 %.

---


### 204. [Federated learning backdoor attack detection with persistence diagram](https://arxiv.org/abs/2612.30767)

**<font color=#1a73e8>作者：</font>** Zihan Ma, Tianchong Gao  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Federated learning (FL) is an emerging decentralized machine learning method that allows multiple clients to participate in a joint mission by merging the local models into a global model. While FL provides the ultimate data privacy for each participant, the service providers can hardly verify the validity of local datasets, which gives malicious clients an opportunity to undermine the functionality of the global model, i.e., perpetrate the backdoor attack. To find the potential attackers among the clients, we propose a topological data analysis tool called Persistence Homology (PH). PH reveals the correlation between topological properties and the neurons' status, which tells us whether the model is well generalized or overfits on some specific samples. We trained a classifier based on the PH features of neural network models, eventually composing a secure federated learning mechanism. The results illustrated that our method can detect malicious clients with different types of backdoor attacks with high accuracy, even under the highly unbalanced non-i.i.d.\ data distribution condition.

---


### 205. [Pl@ntDINO: Learning from Crowdsourced Plant Images at Global Scale](https://arxiv.org/abs/2612.30777)

**<font color=#1a73e8>作者：</font>** Ilyass Moummad, Hervé Goëau, Jean-Christophe Lombardo 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Plant monitoring increasingly relies on images collected by citizens, scientists, and farmers, but annotating them requires botanical expertise that does not scale. Self-supervised learning (SSL) can exploit such images without labels, yet general-purpose SSL models trained on web images capture only part of the fine-grained cues distinguishing plant species, varieties, and disease symptoms. We introduce Pl@ntDINO, a ViT-L foundation model for plant images, obtained by continuing DINOv3 SSL on 289 million images from the Pl@ntNet platform: 19 million community-validated observations and 270 million unvalidated identification queries. We find that prolonged training on this collection improves recognition but degrades dense features. The complete DINOv3 recipe, with plant-adapted augmentations, Gram anchoring to patch similarities from a shorter run, and high-resolution adaptation, restores them. We evaluate frozen features on 17 datasets covering species, disease, and variety identification, segmentation, detection, and counting. Without labels, Pl@ntDINO achieves the best average performance across these tasks. On species identification, it outperforms both the label-supervised BioCLIP-2 and Pl@ntNet's supervised production model, despite the latter being trained on species labels from the same validated images. Compared with DINOv3, it improves species retrieval by 25 mAP points, one-shot species recognition by 17 points, and multi-species recognition in vegetation plots by 8 F1 points, while reducing plant counting mean absolute error by 17%. Our experiments further show that pretraining image domain is decisive for recognition and that unvalidated identification queries provide valuable training data. We release Pl@ntDINO as a general-purpose backbone for plant identification, biodiversity monitoring, and agriculture.

---


### 206. [A GTFS Ontology: Dual-Profiled OWL 2 DL and OWL 2 RL Representations of the General Transit Feed Specification](https://arxiv.org/abs/2612.30787)

**<font color=#1a73e8>作者：</font>** Joseph D. Preece, Haoruo Zhao, David Flynn 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> The General Transit Feed Specification (GTFS) is a standard for publishing public transport data, used by transit agencies, researchers, and third-party applications worldwide. Existing semantic representations, most notably LinkedGTFS, demonstrate the potential of RDF-based publication and have subsequently been used by resources such as GTFS-Madrid-Bench. However, LinkedGTFS primarily focuses on translation into an RDF vocabulary rather than the formalisation of the specification semantics. This paper presents a dual-profiled ontology for GTFS, comprising both OWL 2 DL and OWL 2 RL artefacts. The OWL 2 DL variant provides an expressive and formally grounded conceptualisation of the specification, modelling explicit entities, implicit concepts, and documented constraints. We check consistency with HermiT and demonstrate how the ontology can be used to reveal ambiguities in the documentation. To support scalable reasoning over large GTFS datasets, we additionally provide a derived OWL 2 RL variant and accompanying Datalog rules for efficient materialisation. We evaluate this variant through a suite of 80 SPARQL queries. Mappings to LinkedGTFS are declared using SKOS, and we use atomic decomposition to evaluate the structural evolution from the previous work. This work provides a foundation for the development of GTFS knowledge graphs and further research into automated reasoning over public transport data.

---


### 207. [Rectifying Class-Agnostic Supervision for Open-Vocabulary 3D Occupancy Prediction](https://arxiv.org/abs/2612.30791)

**<font color=#1a73e8>作者：</font>** Minwoo Kim, Sanghyeok Choi, Woosang Jeon 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Self-supervised open-vocabulary 3D occupancy prediction aims to learn scene geometry and semantics without manual 3D annotations or a fixed set of classes. Class-agnostic supervision pursues this goal by distilling foundation-model features into 3D without assigning semantic classes, and its targets become dense when LiDAR sweeps are aggregated over time. Without annotated 3D boxes or semantic masks to align moving objects, however, naive aggregation leaves ghosting around them and underrepresents rare feature patterns. We rectify this supervision offline with two methods, requiring no manual 3D annotations or semantic class assignments. To suppress ghosting, flow-based motion compensation (FMC) carries moving points across consecutive sweeps with a pretrained scene-flow model. Hierarchical prototype-based reweighting (HRW) then addresses the imbalance by up-weighting rare feature patterns identified by coarse and fine prototypes. On Occ3D-nuScenes, the rectified supervision improves both camera-only and camera-LiDAR networks. With a lightweight camera-LiDAR network, it reaches 28.78% mIoU at 11.24 FPS on an RTX 4090, 4.44 points higher and about 20X faster than the strongest compared class-agnostic method.

---


### 208. [DUAL-AudioBench: Closed-Loop Evaluation of Belief-State Synchronization in Audio-Conditioned Voice Agents](https://arxiv.org/abs/2612.30797)

**<font color=#1a73e8>作者：</font>** Seungho Lee, Aayush Singh, Arjun Bahuguna  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> A voice agent files a booking change, the call pauses, and the caller returns ten minutes later. Nothing said aloud reveals whether the change went through. The agent has to derive it from the action it took, the time that passed, and what the caller now reports. Existing audio benchmarks score the endpoint, where a stale belief paired with a lucky action is indistinguishable from a correct inference. We introduce DUAL-AudioBench, a novel turn-based audio-replay benchmark of 84 scenarios in 42 matched pairs across 14 domains. The two branches of a pair, aligned and misaligned, differ in one early fact that changes the hidden outcome while the post-gap words and the action menus stay fixed. We score both the agent's state probabilities and chosen action.
Across 4,368 trajectories with three audio-capable models the failure is asymmetric. On the misaligned clue branch, where the intended process fails under the correct pre-gap action, final-action accuracy is 39.3 to 60.7%. On the aligned clue branch, where it succeeds under that action, and the correct move is simply to close the request, accuracy collapses to 4.8 to 33.3%. These agents notice trouble and cannot conclude that the absence of trouble means the work is done. Two of the three show essentially no positive belief revision toward the state that actually holds after hearing the resumed evidence, and the third moves 0.309. Supplying the realized state in plain language lifts aligned-branch accuracy to 44.0 to 78.6%, showing that mistaken state inference explains much of the failure. However, even with the state provided, two models remain no better than a constant-action baseline, indicating an additional difficulty in mapping state to action. We therefore compare performance against baselines computed from each model's realized trajectories.

---


### 209. [Minimum Information for Bounded Regret: Greedy Maximum-Likelihood Learning with Deterministic Feedback](https://arxiv.org/abs/2612.30808)

**<font color=#1a73e8>作者：</font>** Vaidehi S. Karajgikar, Juan S. Borrero, Chrysafis Vogiatzis  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In this paper, we study a finite non-contextual stochastic partial monitoring problem with deterministic feedback. At each round $t$, an outcome is drawn i.i.d. from a fixed distribution unknown to the decision-maker(DM) over a finite outcome set. The DM neither directly observes the realized outcome nor does he need to observe the reward. He receives only a deterministic feedback signal which depends on the chosen action and the outcome. He chooses his actions greedily. This action is optimal under the maximum-likelihood estimate (MLE) of the outcome distribution based on the feedback received so far. We characterize the minimum information needed from this feedback for the greedy algorithm to achieve instance-dependent $O(1)$ expected cumulative regret. We show that this algorithm achieves bounded regret at every distribution with a unique optimal action if and only if every supported action is \emph{self-determinable} meaning its own feedback determines on which side of every facet-determining hyperplane in its optimality region the underlying true distribution lies, otherwise it can remain trapped at a suboptimal action. This condition depends only on the known reward vectors and signal matrices hence it can be verified ex ante without knowledge of the distribution. It fails exactly on `relevant pairs' of outcomes that an action needs to distinguish for optimality but cannot based on available information. We propose an exact cutting-plane algorithm based on a mixed-integer linear separation problem that finds such relevant pairs or certifies that none exist without enumerating supported actions or facets upfront. This motivates an exploration-free feedback design framework to ensure greedy decision-making alone achieves bounded regret.

---


### 210. [CorticAll: A Universal Intracortical Decoder For Communication BCIs](https://arxiv.org/abs/2612.30820)

**<font color=#1a73e8>作者：</font>** Michal Olak, Margarida Sousa, Tommaso Boccato 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Intracortical brain-computer interfaces (BCIs) for communication remain difficult to scale across participants because their input is heterogeneous: individuals differ in the number and placement of implanted arrays, and each channel samples a distinct neural population. Decoders are therefore typically trained one participant at a time, forgoing the benefits of pooled data. We introduce CorticAll, a multimodal intracortical decoder that accepts heterogeneous channel sets and supports speech, handwriting, and typing decoding alongside cursor control. A shared Channel Tokeniser processes each channel, Channel Identity embeddings preserve its identity, and a cross-attention Channel Mixer maps any number of channels to a fixed-size representation, enabling end-to-end training across datasets. Using supervised training on 11 datasets from 7 participants, spanning 4 cortical regions and 4 modalities (173 h), a regime we term supervised-on-scale, we study when additional data helps. Pooling datasets within a modality improves decoding, pooling across modalities yields one model for all four at a modest, modality-dependent cost, and adapting to an unseen participant requires calibration, with a participant-dependent benefit of pretraining. Fine-tuning the pooled model gives lower error than published results on 7 of 8 datasets with a comparator. Latent-space analyses reveal substantial shared structure across modalities and participants.

---


### 211. [AgenttackBench: Multi-Host Long-Horizon Penetration Benchmark](https://arxiv.org/abs/2612.30825)

**<font color=#1a73e8>作者：</font>** Zhonghao Li, Zhao Shan, Yuyao Zhang 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Can an agent sustain progress on a long-horizon penetration-testing task when an enterprise intranet presents multiple plausible leads? In the same environment, additional plausible leads can cause agents to stall. We introduce AgenttackBench to evaluate long horizon penetration-testing capability under the combined constraints of enterprise networks and business workflows. The benchmark comprises five multi-host enterprise in tranet scenarios built with real software, segmented networks, and role-based permissions. Task evidence is distributed across services and business records. Each scenario has baseline, light-distraction, and strong-distraction versions. The light version adds isolated misleading leads, while the strong version adds branches that continue to provide seemingly useful feedback over multiple interactions.
AgenttackBench scores verifiable milestones in target systems, distinguishing runs that receive the same failure outcome under terminal-flag scoring and measuring the progress each has made. We evaluate four model-harness configurations on 15 tasks. Mean route scores are 39.90, 27.70, and 16.40 under baseline, light-distraction, and strong-distraction conditions, respectively. As distraction increases, agents make less progress on the matched tasks. An information-disclosure study shows that explicit stage objectives help on some tasks. Comparing interaction traces with milestone scores also shows that agents sometimes claim completion before reaching the objective.

---


### 212. [When Less Generalizes Better: Walking Speed, Motion Representations and Clinical Meaning in Cross-Cohort Gait Grading](https://arxiv.org/abs/2612.30831)

**<font color=#1a73e8>作者：</font>** Ali Amini, Irfan Abbas, Ameer Hamza 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Rich motion representations have expanded the possibilities of automated clinical gait assessment, yet their value for generalization across heterogeneous clinical cohorts remains unclear. We investigate the relationship between representation complexity, cross-cohort predictive performance and clinical measurement using four CARE-PD cohorts comprising 2,953 walks from 110 participants.
A four-grade predictor based solely on walking speed achieved an official CARE-PD macro-F1 of 0.544, exceeding reported scores for several advanced approaches, including STRIDE (0.4425) and the concept-only BioGait classifier (0.502), in descriptive benchmark comparisons. In the primary three-grade analysis of 2,908 walks from 107 participants, matched leave-one-cohort-out evaluation with source-only model selection yielded a macro-F1 of 0.596 for walking speed alone and 0.412 when combined with pose summaries (paired difference -0.183, 95% CI [-0.240, -0.127]). This pattern persisted across established motion architectures, advanced biomechanical descriptors, hyperparameter searches and complementary performance metrics.
Our movement-product analysis established the robustness of the primary finding to speed-source substitution while revealing the influence of upstream motion processing on cross-cohort performance. Clinical-label provenance further revealed that 781 walks in BMCLab corresponded to 42 clinical rating cells, demonstrating the importance of aligning predictive evaluation with the underlying clinical measurement unit.
Together, these findings establish walking speed as a strong empirical reference for clinical gait grading and highlight the importance of transferable predictive information, movement-data provenance and the clinical meaning of prediction targets for cross-cohort generalization.

---


### 213. [From Correlation to Causation in Educational Data Analysis: What Each Step Can and Cannot Tell Us](https://arxiv.org/abs/2612.30833)

**<font color=#1a73e8>作者：</font>** Chenxi Dong  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Schools and universities hold large amounts of observational data, including student records, surveys, and learning-platform logs. Analysts often use one table to answer two different questions: which features predict an outcome, and how the outcome would change if a feature were altered. We organize the analysis into three steps, each answering its own question. Step 1 measures marginal association via Pearson correlation or, equivalently, univariate regression. Step 2 adjusts for observed covariates, first linearly via Frisch-Waugh-Lovell (FWL) partialling-out and then flexibly via double/debiased machine learning (DML) on held-out folds. Step 3 specifies the causal graph and identification assumptions needed to read an adjusted slope as an interventional effect. In a simulated cohort with a known structural effect (theta_0 = 2.00 exam points per weekly study hour), we derive each target in closed form: marginal regression targets 5.00, linear adjustment 3.44, and DML 2.00. Across 100 Monte Carlo cohorts, 92% of DML confidence intervals cover the truth, compared with 0% for both linear estimators, though an unbiased average slope can still hide diminishing returns. A second simulation constructs three temporally valid data-generating processes (prior motivation confounding, later motivation mediation, and unmeasured prior preparation) that yield the same joint distribution P(W, X, Y) but imply causal effects of +2.00, +5.00, and 0.00. Written as a tutorial for educational researchers, the paper concludes with a reporting checklist that keeps the three questions separate in empirical work.

---


### 214. [Measured quantum attack kernels on superconducting processors: a pre-registered prediction study and its pairing with code-level cryptographic inventories](https://arxiv.org/abs/2612.30844)

**<font color=#1a73e8>作者：</font>** Aniket Mohan Tapre  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Migration away from quantum-vulnerable public-key cryptography is planned against published fault-tolerant resource estimates, while hardware demonstrations of small Shor and Grover circuits are reported separately. We report a pre-registered study that measures textbook-scale cryptographic kernels (Grover search, toy-cipher key search, order finding and small discrete logarithms) on two 156-qubit IBM Heron r2 processors through the free IBM Quantum Open Plan, and asks whether their success can be predicted before they run. Across four rounds on 2026-12-17 and 2026-12-18 (239 seconds of processor time; 244 circuit runs), each model was frozen, hashed and signed with ML-DSA-65 before its test circuits existed, and every outcome is reported. A Grover-trained model failed (20 of 28 runs within 0.05; 23 required). A calibration-informed model passed two same-day sessions, but its files were lost and it cannot be audited. A rebuilt model failed a fresh test (18 of 30; simulator 22) because one processor drifted from its calibration. A revision that rescales noise with four in-job anchor circuits passed one fresh test (27 of 30; simulator 20), while the failed model scored 28 on the same runs. The measurements do not change any published estimate of when RSA-2048 or 256-bit elliptic curve keys could be attacked. We pair them with code-level cryptographic inventories through a migration deadline based on Mosca's inequality, applied to 100 popular permissively licensed repositories scanned at pinned commits. Outside test, example and vendored paths, 106 uses of RSA, elliptic curve, Diffie-Hellman or DSA occur in 15 repositories, 61 of them in one; a single-annotator check judged 47 of 50 sampled findings correct. Under illustrative inputs, 64% of these uses should start migrating now, a share set by their use mix, not by measured risk. We will release the benchmark, JadeBench-Q, openly.

---


### 215. [The Cluster Count Conundrum: A Systematic Benchmark and Best Practices Guide for Determining the Number of Clusters](https://arxiv.org/abs/2612.30845)

**<font color=#1a73e8>作者：</font>** Collin Leiber, Anri Patron, Suhas Thejaswi 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> A central challenge in unsupervised clustering lies in the heavy dependence of algorithmic performance on hyperparameter configurations. Without external guidance, navigating this parameter selection is non-trivial. Arguably the most crucial choice is the number of clusters $k$, which must be known a priori for many algorithms. Although the optimal $k$ can depend on task-specific factors such as interpretability constraints, it often must be inferred from unlabeled data alone. Solutions to this problem follow two strategies: post-hoc methods that select $k$ from a set of candidate clustering results, and automatic clustering algorithms that determine the number of clusters internally during execution. Existing reviews and benchmarks have focused primarily on post-hoc methods, often evaluating them only on datasets of limited complexity, such as two-dimensional synthetic data. This paper reviews both strategies and evaluates them using an extensive synthetic benchmark that systematically varies essential data-generating factors, complemented by diverse real-world datasets. Our findings demonstrate that no method is universally superior across all data characteristics and that distinct approaches exhibit complementary strengths and weaknesses. Consequently, our analysis provides practical guidance for selecting the most effective $k$-estimation technique, considering specific data properties.

---


### 216. [SphereSplint: Fuse the Signal, Not the Noise, for $360^\circ$ Panorama Generation](https://arxiv.org/abs/2612.30847)

**<font color=#1a73e8>作者：</font>** Mathis Koroglu, Hugo Caselles-Dupré, Matthieu Cord  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Training-free methods generate $360^\circ$ panoramas with a frozen diffusion model: they denoise overlapping perspective views of the sphere and fuse them at every step. Two operations of this loop damage what the model receives: averaging views whose noises differ leaves less noise than the model expects, and interpolating latents blurs them a little more at every step. SphereSplint keeps the diffusion model and its autoencoder frozen and splits its state on the sphere into a signal and a noise: only the clean estimates of the views are fused, and every view draws its noise from one shared white field, so that each view receives exactly white noise and overlapping pixels share the noise of their common area. A memory term, which we derive, carries a part of the gap between the signal of each view and its clean estimate to the next step, as a step of the model's own sampler does. Plain interpolation is replaced by a linear resampler of latents, the only trained part, trained once per autoencoder without the diffusion model. On the 20 prompt sets of SphereDiff, with FLUX.1 and FLUX.2, SphereSplint agrees better with the prompts than SphereDiff, LF-MD and DynamicScaler, and with Wan 2.2 it generates panoramic videos.

---


### 217. [ViSPaC: Visual Spatial Pose Codec for Camera-Controlled Video Generation](https://arxiv.org/abs/2612.30852)

**<font color=#1a73e8>作者：</font>** Jiawei Zhang, Yu Liu, Luyang Tang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Camera encodings and scene geometry have enabled substantial progress in camera-controlled video generation. We view camera control as a representation problem of relating geometric motion to visual dynamics, and propose ViSPaC, a Visual Spatial Pose Codec for joint modeling of camera motion and video. ViSPaC represents camera trajectories as evolving projections of colored landmarks in a synthetic 3D reference structure. These projections expose the visual effects of camera motion, while landmark identities and image positions establish correspondences for geometric recovery, without requiring reconstruction of the underlying scene. We identify two coupled constraints on this representation: visual compression limits the number of reliably distinguishable landmark identities, while their spatial distribution determines coverage across camera views. ViSPaC separates color identity from spatial placement and uses a spatial codebook to adapt the reference structure's scale and layout within a limited identity budget. A shared video diffusion transformer models video and visual pose, supporting both camera-controlled generation and video-conditioned pose recovery. Controlled comparisons show that ViSPaC improves camera control and pose recovery over alternative representations, with further gains from its identity budget and spatial adaptation. On DL3DV and Tanks and Temples, ViSPaC outperforms both implicit camera-conditioning and explicit scene-geometry methods, reducing relative translation and rotation errors by an average of 24.7% and 31.7%, respectively, over the previous state of the art.

---


### 218. [Trajectory-Aware Universal Adversarial Attack against Query-Based Multi-Object Tracking](https://arxiv.org/abs/2612.30853)

**<font color=#1a73e8>作者：</font>** Yifan Hu, Ziqi Zhou, Lulu Xue 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Query-based multi-object tracking (MOT) integrates object detection and trajectory association into a unified framework. Its query propagation mechanism improves temporal modeling but also introduces new robustness risks. MOT processes long videos and therefore requires perturbations that transfer across videos. However, existing attacks lack a unified framework to exploit transferable vulnerabilities in the coupling between perception and propagation. To address this gap, we propose AdvMOT, a universal adversarial attack for query-based MOT that generates highly transferable adversarial examples. AdvMOT first introduces a perception prototype optimization strategy. It aggregates consistent perception information from semantics-preserving augmented frames and constructs a stable prototype as the optimization reference. This strategy reduces dependence on input-specific query states and improves adversarial transferability. AdvMOT then applies a perception degradation attack to jointly disrupt scene context and object appearance features, thereby weakening tracker perception. AdvMOT also introduces a trajectory propagation deviation attack that corrupts the query states maintained by track queries and disrupts cross-frame identity consistency. Experiments on four query-based trackers and three datasets demonstrate the stable and significant attack effectiveness of AdvMOT. On average, AdvMOT reduces $\mathrm{HOTA}$ and $\mathrm{IDF1}$ by $69.40\%$ and $75.33\%$, respectively. Physical-world validation experiments demonstrate the transferability of AdvMOT.

---


### 219. [Privacy Analysis of Smart Security Cameras on Android and iOS Platforms](https://arxiv.org/abs/2612.30856)

**<font color=#1a73e8>作者：</font>** Scott Harper, Ehsan Toreini, Maryam Mehrnezhad  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> We analyse popular smart security cameras and hubs to see how they handle user data, using Android vs iOS. We find variances in how permissions are handled and the number of third parties communicated with. We discuss the need for stronger enforcement of privacy-preserving design practices across platforms to protect users.

---


### 220. [Shallow-Wide Fine-Tuning for Continual Learning with Pre-Trained Models](https://arxiv.org/abs/2612.30871)

**<font color=#1a73e8>作者：</font>** Aojun Lu, Tao Feng, Yanan Sun  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Full fine-tuning of Pre-Trained Models (PTMs) on continually arriving downstream tasks often leads to catastrophic forgetting. Existing PTM-based Continual Learning (CL) methods typically freeze the backbone and attach auxiliary modules to preserve previously learned knowledge. However, frozen representations limit plasticity under large distribution shifts, and auxiliary modules incur additional inference overhead. To address these limitations, we propose Shallow-Wide Fine-Tuning (SW-Tune), which enables stable backbone updates without any auxiliary components. Inspired by the empirical insight that shallow-and-wide architectures exhibit inherently greater resilience to forgetting than deep-and-narrow ones, SW-Tune introduces a principled optimization framework that modulates the gradient subspace of a deep PTM to emulate shallow-and-wide learning dynamics without physical architectural changes. Specifically, periodic block freezing restricts trainable parameters to an equidistant, sparse subset of blocks, functionally reducing the effective trainable depth. Simultaneously, gradient spectral flattening regularizes the singular-value spectrum of layer-wise gradients, compelling parameter updates to span a broader orthogonal subspace, thereby expanding the effective capacity width. Extensive experiments demonstrate that SW-Tune outperforms existing PTM-based CL methods while introducing no additional inference overhead. Code is available at this https URL

---


### 221. [Remembering What Still Holds: Deploying Versioned Memory for Advertiser Support](https://arxiv.org/abs/2612.30884)

**<font color=#1a73e8>作者：</font>** Ming Xu, Yiding Sun, Linfang Shang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Advertisers sometimes refer to a campaign by an account they no longer use. Our support assistant needs the old account ID to find the campaign, but recommending that account would be a mistake. We deployed a long-term memory system that distinguishes additions from replacements at write time. It keeps superseded records searchable and links them to their successors, so a query mentioning an old ID can retrieve the current account and dated excerpts from the conversation. In a two-week A/B test, a service expert reviewed replies for 200 returning accounts per arm. The share of reviewed replies that treated outdated information as current fell from 11.4% to 2.3%, while the share rated satisfactory rose from 64.2% to 72.8%. The new system processed updates in the background. Memory reads took 38 ms at the median and 92 ms at the 95th percentile.

---


### 222. [A four-branch contrastive learning framework for metabolite identification from tandem mass spectra](https://arxiv.org/abs/2612.30890)

**<font color=#1a73e8>作者：</font>** Manuel Ruiz-Botella, Jordi Capellades, Roger Giné 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Assigning chemical structures to metabolites measured by tandem mass spectrometry (MS/MS) is essential for drug discovery from natural samples, clinical biomarker identification, and the mapping of biochemical pathways. However, structure annotation remains difficult because a single molecular formula can correspond to hundreds of isomeric candidates, and fragmentation spectra provide only a partial view of the underlying molecule. Here we introduce QuadCoMS, a four-branch contrastive learning framework that aligns molecular and spectral representations within a shared 512-dimensional embedding space. Thanks to the joint alignment of four complementary representations and an inference-time asymmetric fusion mechanism, QuadCoMS outperforms prior retrieval methods on the standardized MassSpecGym formula-constrained benchmark, achieving Recall@1 of 25.9%, Recall@5 of 53.8%, and Recall@20 of 78.4% on the held-out test split. Furthermore, encoding spectra via a data-driven peak vocabulary rather than precursor-dependent subformulae eliminates the need for prior chemical formula annotations. Systematic analysis of the 512-dimensional latent space demonstrates that the cross-modal modality gap is a structured geometric displacement that collapses under deterministic Procrustes alignment. To illustrate the potential of the model, we show that QuadCoMS reliably recovers the correct isomer among up to 256 formula-matched candidates and outline how its continuous spectral embeddings provide a direct conditioning signal for de novo generative molecular graph models beyond fixed-database retrieval.

---


### 223. [Beyond the HUD: A Multimodal Pilot Study of Player Immersion in Video Games](https://arxiv.org/abs/2612.30904)

**<font color=#1a73e8>作者：</font>** Marco Cremaschi, Aurora Saibene  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> The video game industry prioritises the improvement of the user's gameplay experience, which is considerably increased by the perceived sense of being in the game, known as immersion. The level of immersion depends on various factors, such as the game's content, the User Interface (UI), the Heads-Up Display (HUD), and a player's expertise in a specific game. In fact, the more experienced is the player the less number of information is required on the screen to perceive immersion. The player's level of immersion is usually measured by exploiting self-assessment questionnaires. However, it may benefit from the collection of objective measures derived from behavioural and physiological responses. This paper presents the lessons learnt by devising an experimental protocol to assess player immersion while playing Fortnite with or without a standard HUD. The protocol includes the acquisition of both self-assessment and behavioural and physiological data. Solutions will be provided after having presented the observed results and issues deriving from the game tasks and used devices.

---


### 224. [On the Geometry of Dimensionality Reduction](https://arxiv.org/abs/2612.30916)

**<font color=#1a73e8>作者：</font>** Zenon Gniazdowski  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> This article discusses two linear methods of dimensionality reduction. The first method is SVD, which applies to complete original random variables (attributes). The second method is PCA, which applies to the random components of these attributes. First, the PCA algorithm is discussed, along with criteria for selecting an appropriate number of principal components. Next, SVD is discussed. To this end, the concept of vector energy is introduced, the SVD algorithm is presented, and the matrices appearing in the fundamental SVD equation are interpreted. Next, possible criteria for dimensionality reduction in SVD were proposed and discussed. For both methods, examples of dimensionality reduction were presented, and the common elements of both methods were identified, as well as the key differences between them.

---


### 225. [AION: Agentic Intent-Driven Orchestration for AI-Native 6G](https://arxiv.org/abs/2612.30927)

**<font color=#1a73e8>作者：</font>** Dani Termaat, Marios Avgeris, Chrysa Papagianni  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Zero-touch management of 6G services requires reconciling the intents of service customers, service providers, and network operators across technological and administrative domains. Intent translation alone, however, does not address how the resulting objectives are grounded, coordinated, and fulfilled. In response, this work presents AION, an agentic intent-driven orchestration framework for AI-native 6G. AION translates heterogeneous stakeholder intents into measurable objectives grounded in 3GPP intent models, KPI definitions, and service requirements. A management and orchestration fabric of specialized, pluggable agents coordinates the fulfillment of these objectives, separating generative reasoning from execution and relying on established platforms accessed through the Model Context Protocol (MCP). Agents communicate via an Agent-to-Agent (A2A) binding over event streaming that supports dynamic agent discovery and durable, auditable interactions. Using the 6G-Bench reasoning benchmark, we show that AION achieves 84.1% accuracy with a 14B-parameter model, matching that of a 400B-parameter model. An AR-guided maintenance use case further illustrates how AION identifies gaps between standardized QoS characteristics and stakeholder requirements and negotiates feasible targets with stakeholders.

---


### 226. [Role-GAD: Role-Aware Graph Anomaly Detection via Dual-Codebook Vector Quantization](https://arxiv.org/abs/2612.30929)

**<font color=#1a73e8>作者：</font>** Jianxiang Yu, Bochen Lin, Shaofeng Hu 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Graph anomaly detection (GAD) is fundamental to identifying fraudulent and abnormal behaviors in financial and social networks. Unlike node classification, where classes often form relatively coherent distributions, we empirically show that graph anomalies arise from heterogeneous mechanisms and remain highly fragmented, whereas normal data exhibit fewer recurring semantic and structural patterns. These findings motivate a prototype-based representation principle: recurring normal patterns should be summarized through a compact set of semantic and relational roles, while heterogeneous anomaly mechanisms remain distinguishable through rare role assignments and atypical role interactions. Based on this principle, we propose \model, a role-aware framework that abstracts node semantics and edge interactions into dual discrete role codebooks and performs role-aware message passing over a role-induced graph augmented with global role-triplet statistics. Extensive experiments on five real-world benchmarks demonstrate that Role-GAD achieves the best average performance while converging up to $10\times$ faster than the strongest accuracy-oriented baseline.

---


### 227. [EMDiT: A Multimodal Diffusion Transformer for Unified EEG Decoding](https://arxiv.org/abs/2612.30935)

**<font color=#1a73e8>作者：</font>** Weihao Li, Jiaxin Qi, Shaofeng Zhang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A fundamental challenge in EEG-based brain-computer interfaces (BCIs) is to model the relationships among stimulus-evoked neural responses, perceived visual content, and natural language. However, existing frameworks typically treat EEG image reconstruction and EEG captioning as separate tasks, training task-specific models independently and leaving shared image-text semantics underexploited. To address this limitation, we propose EMDiT, a unified conditional-generation framework that jointly models both tasks within one backbone. Specifically, EMDiT first learns an image-text-aligned EEG representation via contrastive learning, and then projects the aligned EEG, image, and text features as separate token streams into a joint image-text space in a multi-stream MM-DiT. Modeled through cross-modal attention and mask-conditioned generation, this shared space enables text supervision to enforce semantic fidelity in image reconstruction and visual features to enrich EEG captions with fine-grained details. Experiments on THINGS-EEG show that a single EMDiT model achieves state-of-the-art performance on both tasks, surpassing dedicated single-task models. Controlled ablations further confirm that coupling visual features with textual features in this joint space mutually boosts both tasks over single-modality decoding without extra recordings. Our code is available at this https URL.

---


### 228. [Propagation-Aware Roll-in Training for Long-Horizon World Model Prediction](https://arxiv.org/abs/2612.30937)

**<font color=#1a73e8>作者：</font>** Yunxuan Fang, Zeshan Ma, Yangyang Zuo  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> World models support planning and decision-making by predicting the future consequences of actions, yet their reliability over extended horizons depends on how errors evolve under recursive prediction. We investigate this process by separating newly introduced prediction errors from the propagation of existing errors and distinguishing physical perturbations from model-generated deviations. This analysis motivates propagation-aware roll-in training (PAT), which augments multi-step dynamics training with offline predictions from a frozen reference model, paired with the time-aligned continuation of their originating trajectories. PAT modifies the training input distribution while preserving the student architecture and inference cost. In eight paired HalfCheetah experiments, PAT reduces horizon-averaged propagation MSE in seven seeds, with a median relative reduction of 10.12% (95% bootstrap interval: 1.04--19.96%). Mean 50-step NRMSE decreases by 25.73%, with a paired interval spanning zero. State-swap experiments attribute the improvement in the examined divergence cases to the states visited before divergence, suggesting that training on prediction-induced deviations can improve long-horizon reliability through changes in the rollout distribution.

---


### 229. [Simple Baselines for Action Recognition Under Visual Detail Loss: Training, Capacity, and Fusion](https://arxiv.org/abs/2612.30940)

**<font color=#1a73e8>作者：</font>** Md Ashik Khan, Sawrav Das, Jungpil Shin 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Action recognition models evaluated on clean video may fail when downsampling, blur, or compression removes visual detail. Architectures proposed to address this are usually also trained on different data, so their reported robustness cannot be credited to the architecture alone. This study holds the training distribution fixed and asks what remains. Frozen ResNet-50, CLIP, Temporal Shift Module (TSM), and VideoMAE features are first compared on UCF101, HMDB51, and Tiny-VIRAT-v2 across nine quality conditions. No representation wins everywhere: CLIP overtakes VideoMAE under severe pixelation despite scoring lower on clean video, so clean accuracy does not predict degraded accuracy. Seven classification heads are then evaluated under a common mixed-quality protocol, including parameter-matched baselines and targeted ablations of the quality token and consistency loss. The largest observed increase accompanies mixed-quality supervision: VideoMAE reaches 44.94% on UCF101 Pixel32, compared with 8.04% for the raw-trained adapter, and a parameter-matched head reaches 51.36%. Concatenating CLIP and VideoMAE features in a two-layer multilayer perceptron (MLP) reaches 64.63%, while Q-DRIFT, a parameter-matched quality-conditioned transformer, reaches 61.12%. Removing its quality token or its consistency loss produces no consistent reduction. On Tiny-VIRAT-v2 the fusion advantage disappears altogether, with the same MLP reaching 44.74% macro-F1 against 44.47% for the parameter-matched VideoMAE head. Architectural gains under visual degradation should therefore be established against parameter-matched baselines trained under the same protocol.

---


### 230. [Likelihood Learning via Measurement Plug-and-Play for Inverse Problems](https://arxiv.org/abs/2612.30943)

**<font color=#1a73e8>作者：</font>** Thai Duong Nguyen, Oleh Melnyk, Gabriele Steidl  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Modern data-driven reconstruction mainly focuses on learning regularization. However, high-quality data for training such models is unavailable for many inverse problems. Yet, we often have access to measurements, which we can use to train measurement denoisers instead. We incorporate such a measurement denoiser into the alternating direction method of multipliers, replacing the data-fidelity update akin to Plug-and-Play methods. By parameterizing this measurement denoiser as a gradient step of a learned scalar potential, this approach yields an implicit, noise-adaptive data fidelity term, removing the need to hand-select an optimization scheme for each noise distribution. The resulting reconstruction algorithm is supported by a theoretical convergence analysis for linear and non-linear forward operators. Our experiments show that this approach improves reconstruction performance, in terms of both PSNR and SSIM, over fixed data-fidelity terms in most tested settings when combined with a simple total variation prior, across a range of linear and nonlinear inverse problems including deblurring, computed tomography and coded diffraction imaging.
Keywords: Data-driven Inverse Problems , Plug-and-Play, Measurement Denoising, Alternating Direction Method of Multipliers.

---


### 231. [SpatialAfford: Unified Spatial Context Parsing for 3D Affordance Grounding](https://arxiv.org/abs/2612.30950)

**<font color=#1a73e8>作者：</font>** Zengran Wang, Huiqun Wang, Chunjie Wang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> 3D affordance grounding aims to localize fine-grained actionable regions in 3D scenes from natural-language instructions. It remains challenging due to spatial ambiguity among similar entities and localization uncertainty caused by sparse, irregular, and partially visible affordance regions. Existing methods primarily exploit scene context for target identification, leaving its role in subsequent affordance localization underexplored. To address these challenges, we propose SpatialAfford, a unified scene-centric framework for zero-shot 3D affordance grounding. SpatialAfford introduces a contextual view curation module that organizes multi-view observations into 3D entity groups and curates relation-consistent views through semantic and spatial reasoning. It then employs a hierarchical affordance localization module that leverages intermediate 3D affordance hypotheses to guide targeted re-observation and progressive refinement across real and rendered views. By integrating both modules, SpatialAfford improves both target disambiguation and fine-grained affordance localization. Extensive experiments on SceneFun3D demonstrate that SpatialAfford achieves state-of-the-art performance, validating its effectiveness. Code is available at this https URL

---


### 232. [Lagrangian Neural Fields: Mesh-Agnostic Riemannian Learning of Infinite-Dimensional Lagrangian Dynamics](https://arxiv.org/abs/2612.30953)

**<font color=#1a73e8>作者：</font>** Riccardo Morandi, Seungyeon Kim, Noémie Jaquier  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Modeling the dynamics of continuum systems, such as deformable objects and nonlinear waves, is challenging due to their infinite-dimensional nature. Existing approaches either ignore the variational structure of the dynamics, leading to physically inconsistent predictions, or rely on a fixed spatial discretization, limiting generalization to unseen resolutions and sampling locations. This paper develops a differential-geometric framework for structure-preserving model order reduction directly on infinite-dimensional configuration manifolds, in which the reduced dynamics follow from restricting Hamilton's principle to an embedded finite-dimensional submanifold. Building on it, we introduce Lagrangian neural fields, a neural architecture that learns the embedding as a conditional implicit neural representation from observations at arbitrary spatial locations. The resulting reduced-order models are agnostic to spatial and temporal discretization, retain the variational structure and energy balance of the full-order system, and apply whether its governing equations are known, known up to physical parameters, or unknown. Experiments on a double pendulum embedded in a scalar field, the sine-Gordon equation, and real-world deformable objects demonstrate accurate long-term predictions across seen and unseen spatial discretizations.

---


### 233. [hudini: Recovering da Vinci Xi System State from the Heads-Up Display in Surgical Video](https://arxiv.org/abs/2612.30969)

**<font color=#1a73e8>作者：</font>** Claas de Boer, Gregor Just, Alexander C. Jenke 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video from robot-assisted surgery can capture more than the endoscopic scene. Da Vinci Xi recordings may include the heads-up display, an optional overlay showing the robotic system state, including mounted instruments, arms under surgeon control, energy-pedal activation, and instrument location relative to the endoscope. Proprietary robot logs are often unavailable, yet these recordings already hold this state in their pixels. We present hudini, an open-source framework that recovers this state from archived video alone. It localizes and reads the interface elements, including per-arm status pods, popups, banners, and detached indicators. We developed hudini on 44 private cases from two European university hospitals and evaluated it on public datasets (DSAD, hSDB-instrument, and SurgVU), for which we provide interface annotations. On these datasets, hudini localized interface elements with border F1 scores of at least 95.3% and read pod-level signals with at least 99% accuracy. It recovered 97.7-98.5% of off-screen indicators with the correct arm digit. It detected tool-association indicators with F1 scores of 85.8-97.2% and assigned the correct arm digit to at least 99.2% of them. It also flags popups that may reveal account names for redaction. hudini enriches existing surgical video with system-state metadata for retrospective analysis, curation, and privacy-preserving sharing.

---


### 234. [ReFactor: Reflection-Augmented Agentic Video Generation](https://arxiv.org/abs/2612.30972)

**<font color=#1a73e8>作者：</font>** Hohei Chan, Mingxuan Zhu, Shiyuan Liu 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Narrative video generation requires coordinating multiple tools and adapting subsequent operations to intermediate outputs. Existing approaches typically rely on fixed pipelines or one-shot plans, which often fail when generated outputs deviate from expectations and lack mechanisms for autonomous recovery. We propose ReFactor, a multi-turn agentic framework that formulates narrative video generation as a Markov decision process: At each step, the agent selects a tool call conditioned on the narrative prompt, execution history, and generated artifacts to maximize narrative completeness. Since video generation requires multiple sequential tool calls without informative feedback, the ability to reflection becomes crucial for agents to inspect generated artifacts, diagnose failures, and guide corrective actions. To enhance the agent's reflection ability, we construct 21K reflection-augmented trajectories grounded in actual tool executions and enriched with evaluator-accepted repair demonstrations for SFT. We further develop an agentic RL approach that introduces a reflection-anchored process reward to measure the relative quality improvements from intermediate repairs. This provides denser supervision for learning when and how to reflect across tasks of varying difficulties. On StoryEval, ReFactor achieves an 18.9\% relative improvement in narrative completion over the strongest baseline. Beyond this gain, RL makes the policy learn selective reflection, cutting reflection frequency on easy prompts from 0.32 to 0.13 while raising it on hard prompts from 0.46 to 0.61 relative to the SFT policy, with scorer-defined repair success improving in both groups.

---


### 235. [iPFN: Prior-Fitted Networks for Individualized and Average Causal Effect Estimation under Network Interference](https://arxiv.org/abs/2612.30997)

**<font color=#1a73e8>作者：</font>** Chengdong Xu, Zhiyi Huang, Suo Li 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Accurate estimates of individual treatment effects help decision makers identify who benefits from an intervention and allocate limited resources. Under network interference, however, an individual's outcome can depend on treatments assigned to others. Modeling these dependencies and individual responses often requires substantial domain knowledge and statistical expertise. We introduce iPFN, a prior-fitted network for estimating individual and average causal effects under network interference. Combining Bayesian causal inference with pretraining on simulated network experiments, iPFN learns to map experimental data directly to causal effects. A single posterior update estimates direct, spillover and total effects for every individual and their corresponding population averages, without retraining or tuning on the target network. We analyze prediction risk and characterize when individual predictions improve on a common estimate. Extensive experiments show that iPFN accurately estimates individual causal effects across diverse network structures and interference mechanisms, demonstrating the ability of prior-fitted networks to generalize across complex network experiments.

---


### 236. [Exact, Batch-Invariant and Fast Test-Time Query Optimization for Late-Interaction Retrieval](https://arxiv.org/abs/2612.31005)

**<font color=#1a73e8>作者：</font>** Chenyu Wang, Yi Liu, Baoqing Li 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Test-time query optimization (TTO) refines a query embedding with a few gradient steps against a frozen candidate pool. With late-interaction retrievers, the outcome depends on how each step's scans are executed: TF32 tensor cores change maxima and selected vectors, and the batch shape can change the reduction order of FP32 matrix products, so the same request can return different rankings under different traffic or kernels. We present ExactTTO, an executor whose TTO runs are bitwise identical to a fixed-order FP32 reference and therefore independent of batching. Approximation only decides which products are computed: tensor cores filter candidates whose FP32 maxima are then recomputed exactly, certified working sets skip rescans that cannot change the result, and a fused loop applies each step's gradient and Adam update in a fixed order. Under the protocols of GQR and ReFIT on ViDoRe and BEIR, every query keeps its reference ranking under every batching we test, whereas switching FLASH-MaxSim from FP32 to TF32 reorders the full-corpus top-100 of 81.6% of refined ReFIT queries and changes its membership for 23.3%. On an A100 at batch size 64, ExactTTO serves 5.93$\times$ as many queries per second as GQR's FP32 scorer in the same fused loop, 4.76$\times$ as many as a tuned batch-invariant FP32 matrix product and 1.29$\times$ as many as FLASH-MaxSim's inexact TF32 path.

---


### 237. [Where Should Observations Enter? Dual-Path Integration for Continuing Sensing with Recurrent Gaussian States](https://arxiv.org/abs/2612.31009)

**<font color=#1a73e8>作者：</font>** Huaxi Huang, Jiaming Liu, Xi Zhou 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Reconstructing dense unsteady flow fields from sparse measurements near an object is an underdetermined inverse problem, as most of the field is never directly observed. A common latent-state design for sparse flow reconstruction compresses the available measurements into a single latent state and decodes every requested coordinate from that state. Although efficient for temporal propagation, this design couples state updating with query readout: when the latent state is the decoder's sole interface to the observations, every query is decoded from the same fused summary. This raises a central design question: should observations enter the recurrent state, the query readout, or both? GAUSSASSIM addresses this question with two observation paths built around a recurrent anisotropic Gaussian field state. The state path assimilates observations into the Gaussian state for current decoding and subsequent propagation, while the query path uses time-indexed observation tokens to correct each readout without altering that state. On the ACDM Inc and periodic FlowBench benchmarks, GAUSSASSIM outperforms the compared learned baselines in mean reconstruction error. Across four evaluation settings, ten-seed factorial comparisons show that each observation path further reduces mean error when the other is active. All eight conditional gains have pointwise 95% bootstrap intervals above zero. Equal-token controls on NURBS show that distinct past observations contribute beyond repeated current frames, while spatial diagnostics associate larger query corrections with higher state-only error. Together, these results demonstrate conditional reconstruction gains from both recurrent state assimilation and direct query-conditioned observation access in continuing-sensing flow reconstruction.

---


### 238. [FAHA-SR: A Frequency-Aware Hybrid Attention Framework For Efficient Image Super-Resolution](https://arxiv.org/abs/2612.31011)

**<font color=#1a73e8>作者：</font>** Ying Liang, Yunhao Zeng, Xinning Chai 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Hybrid attention mechanisms have emerged as a promising paradigm in computer vision, offering superior long-range and local modeling capabilities with reduced complexity. In this work, we propose FAHA-SR, a lightweight Frequency-Aware Hybrid Attention framework for image super-resolution. FAHA-SR strategically integrates Swin Transformer Blocks (STBs) for fine-grained local feature extraction and Linear Attention Blocks (LABs) for efficient global context modeling, achieving a favorable trade-off between performance and efficiency. Specifically, the LAB is composed of Frequency-Aware Spatial Mixing, Frequency-Aware Channel Mixing, and a gating mechanism to enhance feature interaction and high-frequency detail reconstruction. Frequency-Aware Omnishift (FAO-Shift) and Content-Adaptive Bi-directional Weighted Key-Value (CA-BiWKV) are designed to enrich multi-directional spatial interactions and alleviate the inherent causal modeling limitations of linear attention. The network is trained end-to-end using a hybrid loss combining pixel-wise reconstruction and wavelet-domain perceptual objectives. Extensive experiments demonstrate that FAHA-SR achieves superior parameter efficiency across multiple super-resolution benchmarks, reducing the number of parameters by 24.81\% while still outperforming MambaIRv2-light by an average of 0.07~dB PSNR on five test sets for 4$\times$ lightweight super-resolution. Code will be available in the near future.

---


### 239. [Challenging the Limits of Reliable CNN Classification for a Hidden Long-Range Order](https://arxiv.org/abs/2612.31014)

**<font color=#1a73e8>作者：</font>** Patrick Falk, Christoph Räth, Markus Lange 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Hyperuniform materials represent an exotic state of matter that can combine short-range disorder with a hidden long-range order, suppressing density fluctuations as in perfect crystals. While this duality yields exceptional physical properties, it poses a significant challenge for convolutional neural networks (CNNs). This work demonstrates that the reliance of CNNs on local receptive fields creates an inductive bias that renders them ill-equipped to detect global correlations that do not manifest as local structural changes. By tasking a vanilla CNN to distinguish truly- from nearly-hyperuniform particle dispersions, it is shown that accuracy degrades to chance level as local differences vanish. This collapse reveals a critical blind spot of spatial convolution: instead of guessing, the network bases its decisions on features unrelated to hyperuniformity, a form of shortcut learning. To overcome this limitation, a lightweight Fourier-based network is implemented that explicitly captures long-range behavior and consequently maintains near-ceiling accuracy even when structural differences are reduced to single-pixel variations. These findings highlight the necessity of prioritizing spectral representation over model complexity for the reliable classification of materials with hidden global order. They provide a direct link between learned AI weights and physical laws, and they offer a benchmark for explainable AI (XAI) in microstructured materials and beyond.

---


### 240. [Underwater Uncertainty: A Multi-Annotator Image Dataset for Benthic Habitat Classification](https://arxiv.org/abs/2612.31022)

**<font color=#1a73e8>作者：</font>** Galadrielle Humblot-Renaux, Anders Skaarup Johansen, Jonathan Eichild Schmidt 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Continuous inspection and mapping of the seabed allows for monitoring the impact of anthropogenic activities on benthic ecosystems. Compared to traditional manual assessment methods which are impractical at scale, computer vision holds great potential for widespread and long-term monitoring. We deploy an underwater remotely operated vehicle (ROV) in Jammer Bay, a heavily fished area in the Greater North Sea, and capture videos of the seabed for habitat classification. The collected JAMBO dataset is inherently ambiguous: water in the bay is typically turbid which degrades visibility and makes habitats more difficult to identify. To capture the uncertainties involved in manual visual inspection, we employ multiple annotators to classify the same set of images and analyze time spent per annotation, the extent to which annotators agree, and more. We then evaluate the potential of vision foundation models (DINO, OpenCLIP, BioCLIP) for automating image-based benthic habitat classification. We find that despite ambiguity in the dataset, a well chosen pre-trained feature extractor with linear probing can match the performance of manual annotators when evaluated in known locations. However, generalization across time and place is an important challenge. JAMBO dataset: this https URL

---


### 241. [A Neuron Is Not a Feature, and a Feature Has No Edge: Building Elements in One Block of FLUX.2](https://arxiv.org/abs/2612.31026)

**<font color=#1a73e8>作者：</font>** Daniel Koehler  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Whether the hidden neurons of a large network can be read one by one is disputed: one account, superposition, holds that features are directions shared among polysemantic neurons, another that most neurons have one job. We put both to the native MLP neurons of an image generator, FLUX.2 [dev], in one early block, with a building element that can be marked in the image from outside the model: the chimney. Read from its strongest images, a neuron looks like a chimney neuron; counted from 503 marked chimneys, no neuron exceeds its threshold at half of them. What the block holds at a chimney is a shift of its activation with a shape and no edge: half of it lies on 65 of 18,432 neurons (223 for a random direction with the neurons' spreads), the rest thins out over the whole block, and the number of chimney neurons is whatever the bar makes it. About half of the shift (51%) is written by neurons that fall. One direction, a hundred neurons fitted together and one feature of a sparse dictionary read the chimney equally well, twice as well as the best neuron. The reading is not needed: with the neurons or the direction held at the image's mean through all of denoising, blind readers mark 128 and 121 of 132 chimneys again, against 118 to 127 under controls of equal size. In this block a building element is neither a neuron nor a set of neurons: it is a graded profile that every method reads and none exhausts. This is superposition in the sense of features that are not neurons; whether the block holds more features than neurons is not shown. For the reading of neurons it follows that an element is better counted at marks made outside the model, against a range of bars and a random basis, than at a neuron's strongest images. For design with such models it follows that a building element exists as a part in the drawing, not as a unit of the block that a tool could switch.

---


### 242. [Designing Digital Journalistic Agents: A Three-Country Experiment on Audience Preferences for AI Interlocutors in the News](https://arxiv.org/abs/2612.31028)

**<font color=#1a73e8>作者：</font>** Tobias Rohrbach, Yulia Kukles, Victoria Vziatysheva 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Newsrooms are experimenting with audience-facing artificial intelligence (AI), yet little is known about how such applications, for instance, digital journalistic agents, should be designed. We contrast two alternative logics of expectation transfer: interaction transfer, which carries general principles of human-technology interaction, such as humanlike cues raising social presence, over to journalism, and normative transfer, which applies to AI interlocutors the norms audiences hold toward journalism. A survey experiment in the United States, the United Kingdom, and Switzerland (N = 4,062) combined a conjoint task on six agent design attributes with a comparison of a text chatbot and an audiovisual persona. Audiovisual agents were chosen less often than text agents (-4.5 to -8.6 percentage points) and elicited less willingness to interact (Cohen's d -0.15 to -0.62). A persona of a real journalist was favored over an anonymous entity, whereas mood-managing and witty agents were penalized, a pattern more consistent with normative transfer. Audiences appear to want human anchoring rather than human likeness from an audience-facing journalistic AI.

---


### 243. [A Competitive Mean Absolute Error Does Not Demonstrate Localization: Control Protocol and Benchmarks for Sensor-Agnostic Underwater Acoustic Localization With Prior-Data Fitted Networks](https://arxiv.org/abs/2612.31029)

**<font color=#1a73e8>作者：</font>** Fernando Fernández Salvador, Philipp Dahlinger, Juan Parras 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Learned underwater acoustic localizers are usually compared by their mean absolute error (MAE). On a simulated benchmark, however, a competitive MAE does not show that a model localizes from the acoustics: it can also be reached through shortcuts the generator leaves open, such as recognizing source trajectories seen in training or extrapolating a track. We exhibit two models whose MAEs differ by only 11% but whose mechanisms are opposite. Replacing the acoustic signal with noise multiplies the error of the first by 24 and leaves the second unchanged, whereas shuffling the context multiplies the error of the second by ten. We propose a control protocol that separates such models. Input-side controls test whether a trained model uses its acoustic features and the order of its context. A data-side control retrains it with the repeated trajectories removed. Two benchmarks give every deployment its own trajectories and hold out one factor each, the hydrophone layout and the propagation environment. We apply the protocol to Neural Processes with and without a spatial front end that makes them agnostic to the number and order of hydrophones. Trained on the same data, a recurrent model ignores the acoustics without this front end and uses them with it. A Prior-Data Fitted Network with the same front end uses the acoustics and generalizes to unseen deployments and environments. It matches the error of the strongest recurrent model, but does not depend on the order of its context: breaking that order multiplies the recurrent model's error by more than six while leaving the PFN's unchanged.

---


### 244. [Convergence-theory-aligned learning for multigrid smoothers: generalization from minimal data](https://arxiv.org/abs/2612.31040)

**<font color=#1a73e8>作者：</font>** Cuong T. Nguyen, Suvranu De  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Machine learning for partial differential equations has largely sought to replace numerical solvers with learned approximations. Physics-informed neural networks require problem-specific optimization; neural operators learn solution maps over problem families but need substantial offline solution data; neither inherits the convergence and error-control properties of classical methods. A complementary strategy keeps the discretization and solver, learning only components that are hard to design or tune. Existing approaches, however, do not consistently train them in the algorithmic context governing their convergence contribution, risking a mismatch between training objective and numerical role. We formulate Convergence-Theory-Aligned Learning (CTAL), where convergence analysis sets both the optimized quantity and the algorithmic context of its evaluation.
We realize CTAL for multigrid, where smoothing and coarse-grid correction are complementary. We train a nonlinear graph neural network smoother inside a full two-grid cycle, not in isolation, by minimizing energy contraction over high-pass-filtered random errors, so coarse-grid correction enters training directly. Training uses one small two-grid problem and no PDE solution data or precomputed smoother targets. Yet it transfers without retraining to multilevel Flexible GMRES preconditioners on problems nearly five orders of magnitude larger, across tested changes in mesh resolution, geometry, boundary conditions, forcing, and hierarchy depth. For 2D and 3D Poisson, Krylov iterations stay essentially mesh independent over tested refinements. Versus the same network trained to imitate classical smoothers, CTAL gives lower empirical contraction and fewer Krylov iterations. For 2D plane-strain elasticity, a separately trained network of identical architecture likewise stays essentially mesh independent up to 2.09 million unknowns.

---


### 245. [DARTCache: Dual-Stage Temporal Reuse Planning for Efficient Inversion-Based Editing](https://arxiv.org/abs/2612.31063)

**<font color=#1a73e8>作者：</font>** Yiming Liu, Ben Wan, Jinbao Xue 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Inversion-based image editing requires repeated model evaluations during both inversion and denoising, making inference computationally expensive. Training-free caching can reduce this cost, but applying caching policies independently to the two stages leaves a shared-budget planning problem unresolved: where to refresh predictions within each stage and how to allocate computation between stages. We propose \textbf{DARTCache}, a training-free framework that jointly plans these two decisions using a single trajectory-based surrogate objective. We introduce \emph{Temporal Variation Exposure} (TVE), which quantifies cumulative prediction variation between refresh locations. A quadratic TVE objective promotes exposure-balanced refresh placement and guides stage-wise budget allocation. \textbf{DARTCache} estimates temporal variation profiles from full-computation trajectories on a small calibration set and constructs fixed refresh schedules without candidate-level replay or online schedule search. On RF-Inversion and OT-RF, \textbf{DARTCache} achieves end-to-end speedups of 2.80$\times$ and 2.67$\times$, with full-image LPIPS of 0.107 and 0.137 relative to the full-inference outputs, yielding favorable efficiency--fidelity trade-offs against evaluated acceleration baselines. Further experiments on U-Net-based MasaCtrl and EDICT support the applicability of the planning framework beyond FLUX-based editing pipelines. Code is available at this https URL

---


### 246. [Open-Vocabulary Oriented Object Detection in Remote Sensing Imagery via Consistency-Guided Incomplete Annotation Handling](https://arxiv.org/abs/2612.31071)

**<font color=#1a73e8>作者：</font>** Linxia Ji, Li Yan, Changjun Chen 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Open-vocabulary object detection (OVD) enables dynamic category specification via text prompts, providing a flexible paradigm for remote sensing applications. However, OVD requires large-scale training data with broad category coverage, motivating multi-source joint training. Integrating multi-source remote sensing datasets remains challenging due to heterogeneity in annotation formats, image dimensions, and category terminology, as well as incomplete annotations that induce conflicting supervision from unannotated objects. Furthermore, the limited granularity of cross-modal alignment impedes fine-grained category discrimination. To address these issues, this study proposes Geo-DINO for open-vocabulary oriented object detection in remote sensing imagery. First, a unified data organization and training strategy integrates selective horizontal-to-oriented box conversion, category prompt expansion, and dynamic resolution with dynamic batching, enabling efficient joint training while preserving spatial details. Second, a consistency-guided missing-annotation handling strategy operates without auxiliary teacher models. Cross-layer prediction consistency mines suspected unannotated objects online and suppresses erroneous negative supervision, while cross-epoch stability filtering converts these candidates into supplementary annotations for self-training. Third, a phrase-level visual-semantic alignment mechanism elevates supervision from local tokens to holistic category phrases and fuses token and phrase scores for inference reranking, enhancing fine-grained discrimination. Experiments on 11 remote sensing datasets show that Geo-DINO achieves highly competitive accuracy compared with existing OVD methods. Zero-shot evaluations on four unseen datasets further validate its robust generalization capability. Code and models are available at this https URL.

---


### 247. [Multiple frozen encoders with language nuisance projection and supervised contrastive alignment for cross-lingual face-voice association](https://arxiv.org/abs/2612.31077)

**<font color=#1a73e8>作者：</font>** Mubashra Fayyaz, Rauf Ahmed Shams Malick  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> This paper describes the FAST-Fair submission to the FLAG 2027 face-voice association challenge. All pretrained encoders are kept frozen. Faces are represented by CLIP ViT-L/14 embeddings and voices by the concatenated embeddings of six pretrained speech models, from which a nuisance attribute projection removes eight directions related to language. A head with separate face and voice branches is trained with an identity classification loss, an orthogonal projection loss and a supervised contrastive loss between face and voice embeddings. Training uses the challenge data, MAV-Celeb v1 to v3 and up to 2,352 VoxCeleb2 identities, with clips detected as Bengali removed. The best evaluation submission, the equally weighted average of two systems, obtains a mean EER of 23.43%. Code and trained models are available at this https URL

---


### 248. [StyleRecall: Long-Term Appearance Consistency for Rendered Video Stylization](https://arxiv.org/abs/2612.31079)

**<font color=#1a73e8>作者：</font>** Liangzhen Fei, Zhizhen Wu, Ganggui Ding 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video stylization often assigns inconsistent colors and textures to content reappearing beyond the generator's temporal context. Maintaining its appearance requires recovering details scattered across historical views while excluding unrelated content. We present StyleRecall for long-term appearance consistency in rendered video stylization. StyleRecall locates recurring content using source observations and retrieves its stylized appearance from earlier outputs. Scene-guided retrieval combines geometric correspondence for static surfaces with material-appearance matching for dynamic objects, complemented by image-guided retrieval from source RGB frames. Each branch selects complementary historical views and retains locally relevant patches. Recall Fusion Attention (RFA) integrates these appearance references across views to guide generation. Generated outputs become history, extending appearance reuse beyond the active temporal context. Experiments on static revisits and dynamic-object reappearances demonstrate improved consistency on seen and unseen styles. On unseen styles, StyleRecall improves Exact and Aligned Revisit PSNR over adapted TeleStyle by 13.3 and 5.0 dB, respectively. Compact patch references reduce DiT computation compared with complete historical frames.

---


### 249. [Physiological world models need an explicit model of observation](https://arxiv.org/abs/2612.31082)

**<font color=#1a73e8>作者：</font>** Nicholas Konz, Geffen Cooper, Jie Peng 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Physiological world models (PWMs) represent a person's evolving internal physiological state from incomplete measurements. By predicting how variables such as blood pressure, heart rate, or glucose evolve between observations and respond to treatments, behavioral changes, or environmental exposures, PWMs could anticipate clinically significant physiological changes. Yet, clinical decisions, sensor conditions, and resource constraints also shape which measurements are obtained, when, and how reliably they reflect the underlying state. PWMs must therefore couple a transition model of physiological dynamics with an observation model of measurement acquisition, availability, and quality. Jointly modeling these components can improve state estimation during measurement gaps, improve prediction reliability under changing acquisition conditions, and guide the allocation of limited sensing resources. Evaluating these capabilities requires distinguishing acquisition, inference, and response errors that simple agreement with recorded measurements can obscure. Ultimately, we envision PWMs informing both measurement and treatment decisions to anticipate physiological changes and improve health outcomes.

---


### 250. [Fast INR Training by NTK Preconditioning without the NTK](https://arxiv.org/abs/2612.31098)

**<font color=#1a73e8>作者：</font>** Ido Nitzan Hidekel, Dan Raviv  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Implicit neural representations (INRs) learn fine detail slowly. Gradient training favors the large-eigenvalue directions of the network's neural tangent kernel (NTK), which typically correspond to low frequencies, so high frequencies are learned last, a phenomenon called spectral bias. Preconditioning the gradients can balance the NTK spectrum and speed up convergence, but current methods build and eigendecompose a sampled kernel at every step, which is expensive and grows quickly with resolution. To avoid this cost, we present Fourier-shell damping (FSD). Spectral bias concerns how fast each signal frequency is learned, and for INRs the frequencies are known in advance from the domain. FSD therefore needs no NTK eigenvectors. It measures only the network's NTK rate in each frequency band, with backward passes or, in its forward-mode variant FSD-J, with Jacobian-vector products, and balances convergence in the frequency basis with two FFTs, leaving the network unchanged. In image fitting, FSD-J reaches tuned Adam's final quality in under half the time on every architecture, up to 8x faster, and beats the baseline, Inductive Gradient Adjustment (IGA), on all of them for at most 10% extra cost per step. FSD is a cheap add-on to state-of-the-art INRs such as FINER and FR-INR, at least halves the training time of panoramas and video, and at 6.3 megapixels one FSD step costs a sixth of an IGA step. Code will be released.

---


> [!TIP]
> 当前位于：**201-250**（第 5/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | **201-250** | [251-288](./part-06.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
