# 📦 其他研究 | 2026年12月14日

> 本类共 **262** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**1-50**（第 1/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：**1-50** | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-262](./part-06.md)

---

### 1. [PRISM: Toward Simple, Robust, and Efficient Any-to-Any Multimodal Object Re-Identification](https://arxiv.org/abs/2612.15501)

**<font color=#1a73e8>作者：</font>** Chengbo Huang, Jun-Jie Huang, Tianrui Liu 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multimodal object Re-identification (ReID) integrates complementary cues from multiple sensing modalities, whereas objects may have different modality compositions, making arbitrary retrieval challenging. Existing methods primarily optimize matching when query and gallery share the same modality composition, and recent attempts to handle divergent configurations resort to cross-modal alignment undermining the complementary cues essential for discriminative fusion. This reveals an inherent conflict between preserving discriminative modality cues and achieving cross-modal identity consistency. In this work, we propose Partitioned Robust In- and crosS-modal Matching (PRISM), a unified framework for Any-to-Any Multimodal ReID. PRISM resolves this conflict by forming a congruent representation for modality-complementary fusion and an incongruent representation for cross-modal alignment. Moreover, we propose to optimize them at three scales: globally, it enforces cross-modal identity consistency without erasing modality-specific variation; locally, it preserves fine-grained complementary cues; semantically, it uses modality-agnostic text priors to stabilize cross-modal identity representations during training, with no text required at inference. Extensive experiments on four benchmarks demonstrate that PRISM achieves state-of-the-art performance, surpassing the strongest prior results in overall performance by an average of 4.5% mAP and 4.1% in Rank-1, with particularly consistent improvements under modality-incongruent retrieval.

---


### 2. [ChronoRAG-G: Slot-Grounded Temporal Evidence Resolution With Ordered Obligations Over a Graph-Structured Context Corpus](https://arxiv.org/abs/2612.15511)

**<font color=#1a73e8>作者：</font>** Shreyas Gowda S, Shivakumara Palaiahnakote, Thippeswamy G  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Temporal questions fail when retrieval loses one entity, metric, or period even though the corpus contains every required fact. Pooled queries favor dominant passages, while early conflict resolution can collapse revisions, guidance, or historical values that remain valid for different periods. ChronoRAG-G converts a question into ordered evidence obligations, where each obligation names one required answer fact, and preserves a stable slot identity for that fact through retrieval, allocation, and grounding. Its Graph Temporal Context Corpus (GTCC) stores linked temporal records, stable identities, provenance, and unresolved alternatives. The graph structure organizes relational and temporal context, while the frozen path expands underfilled obligations through additional dense retrieval rather than unrestricted graph traversal. Temporal and semantic compatibility checks, slot-preserving allocation, structured generation, and a single bounded correction step then produce the answer. On 1,005 questions over 480 updated earnings-call transcripts, ChronoRAG-G reached 80.70% audited answer accuracy (95% Wilson confidence interval (CI): 78.14%-83.02%), 95.92% strict trace-derived slot coverage (94.40%-97.04%), 98.66% micro required-slot coverage (98.25%-98.98%), and 97.31% hybrid evidence resolution (96.12%-98.15%). Strict coverage requires every required fact to resolve per question; micro coverage counts resolved facts across all required facts; hybrid resolution counts an accepted answer or a complete evidence trace. Complete traces still accompanied 167 rejected answers, locating the main remaining failure in answer construction. ChronoRAG-G treats temporal inconsistency as evidence to organize, not noise to erase before the question defines which state matters.

---


### 3. [The Occupancy Curve: Why Note-Placement Accuracy Depends on How Full the Folder Already Is](https://arxiv.org/abs/2612.15573)

**<font color=#1a73e8>作者：</font>** Prakhar Khatri  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> When an agent writes a note, something has to decide which folder it goes in. Recent work scores that decision with a single accuracy number. We show that number is an average over two very different situations: filing into a folder that already holds a dozen similar notes, and filing into a folder the system has never seen used. We call the number of notes already in the target folder its occupancy, and we report accuracy separately at each occupancy level. Four methods (prompting with the whole folder list, lexical and embedding nearest-neighbour retrieval, a retrieve-then-pick cascade, and a fine-tuned 8B model) were run on three corpora: one private working directory, 27 public personal note vaults, and 16 public software repositories. No method wins everywhere, and the ordering itself moves. On 27 public vaults the cascade ranks second of five when the gold folder holds one or two notes and fourth when it holds ten or more, while embedding kNN moves in the opposite direction, from fourth to first. The cascade that wins outright on our private tree loses on both public corpora. We tested the obvious explanation for that reversal (tree size) at the correct unit of analysis and it did not hold. We therefore recommend three reporting changes for this task: break accuracy out by occupancy, always include a retrieval-only baseline, and always include an evaluation on folders that have never been used.

---


### 4. [A Reproducible Multi-Camera Framework for Synchronized Video Acquisition, Calibration, 3D Human Pose Reconstruction, and Markerless Gait Analysis](https://arxiv.org/abs/2612.15574)

**<font color=#1a73e8>作者：</font>** Sergio Mejia-Romero, Joseph Paul Nemargut  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Quantitative gait analysis provides objective measures of human locomotion that are useful in biomechanics, rehabilitation, mobility assessment, and movement research. Conventional three-dimensional motion-capture systems provide accurate measurements but require specialized laboratory infrastructure, calibrated capture volumes, reflective markers, and dedicated hardware. We present a reproducible markerless multi-camera framework that integrates synchronized video acquisition, camera calibration, two-dimensional human pose estimation, confidence-aware multi-view triangulation, three-dimensional reconstruction, temporal quality control, and quantitative gait analysis within a single traceable workflow. The current implementation uses two USB cameras and preserves intermediate calibration, timing, keypoint-confidence, and reprojection information so that errors can be localized across the measurement chain rather than assessed only from the final 3D skeleton. We evaluated the system at the camera-calibration, temporal-synchronization, geometric-reconstruction, human-pose-reconstruction, and gait-analysis levels. Intrinsic calibration produced sub-pixel reprojection errors, software-level temporal correspondence remained within one nominal frame for all analyzed pairs, and level walking produced a continuous metric 3D trajectory from which preliminary spatiotemporal gait variables were extracted. A stair-descent trial provided an additional physical-scale diagnostic. The principal contribution is the reproducible integration and staged validation of the complete acquisition-to-gait-analysis pipeline, providing a practical basis for extensions involving additional cameras, inertial sensors, and more complex locomotor tasks.

---


### 5. [Darija Transformer: A From-Scratch Transformer Encoder for Algerian Dialect Sentiment Classification](https://arxiv.org/abs/2612.15576)

**<font color=#1a73e8>作者：</font>** Lotfi Djebbar  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Algerian Darija is a low-resource language for NLP: it has no standardized orthography and is written with a constant mix of Arabic script, French, and arabizi (Latin-script Arabic with digits standing in for letters), often within a single message. We implement a Transformer encoder entirely from scratch in PyTorch and train it, without any pretraining, for binary sentiment classification of Algerian social-media comments, then place it between two controlled reference points evaluated on the identical split: a TF-IDF linear SVM and a fine-tuned DziriBERT. Before training, we audit candidate corpora quantitatively and reject two commonly used "Algerian dialect" datasets, one of which contains no Latin-script text at all. On the retained corpus (11,658 comments), the 4.65M-parameter from-scratch model reaches 79.4% test accuracy (macro-F1 0.794). This is well above the neural baselines published with the corpus, but below a character n-gram TF-IDF SVM trained on the same split (84.5%) and below DziriBERT (87.4%, 124M parameters); all pairwise differences are statistically significant. With roughly 9,000 labelled examples, self-attention trained from scratch therefore does not match sparse lexical features, and pretraining is what moves beyond them. Finally, a manual re-annotation of a stratified sample of test errors indicates that about a quarter of all apparent errors, and a majority of the errors shared by both neural models, are corpus labelling mistakes rather than model mistakes.

---


### 6. [$f$-Differential Privacy Auditing without Distributional Assumptions](https://arxiv.org/abs/2612.15603)

**<font color=#1a73e8>作者：</font>** Antti Koskela  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Empirical auditing of differential privacy guarantees is commonly carried out by reducing a mechanism's output to a one-dimensional score and sweeping a threshold to infer whether a sample was used in training. Such a sweep is able to recover the full trade-off curve only if the score distributions have a monotone likelihood ratio. Notably, this is a property of the chosen score and not of the mechanism, and arbitrary post-processing does not generally preserve this property. Moreover, fitting a parametric trade-off curve to test points can produce invalid privacy lower bounds. Due to these reasons, most of the existing auditing methods may either lead to pessimistic lower bounds or give false lower bounds. We propose an auditing method that assumes neither monotonicity nor smoothness nor a parametric trade-off family, is able to accurately approximate the trade-off function and comes with high-confidence guarantees. On toy problems with non-monotone likelihood ratios and in black-box auditing of DP-SGD, it gives considerably tighter high-confidence bounds than threshold-based audits, whereas baselines without confidence guarantees can overstate the privacy loss.

---


### 7. [Beyond Repository Search: Using Knowledge Graphs to Support Semantic Discovery of Machine Learning Resources](https://arxiv.org/abs/2612.15608)

**<font color=#1a73e8>作者：</font>** Aline Menin, Zachari Arnaud, Ana{ï}s Ollagnier 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> The rapid growth of publicly available datasets and machine learning (ML) models has made the discovery and exploration of relevant ML resources increasingly challenging. While repositories such as Hugging Face provide access to millions of resources, their metadata remain heterogeneous, incomplete, and weakly structured, limiting advanced search and exploration capabilities. In this paper, we present Datalens, a semantic approach for discovery and exploration of ML resources published on the Web. Datalens combines an OWL ontology and a task-oriented SKOS thesaurus to provide a unified semantic layer over ML metadata, and is instantiated as an RDF knowledge graph (KG) describing datasets and models from the Hugging Face ecosystem. The KG explicitly represents tasks, provenance relationships, usage indicators, and links to external resources. We evaluate the approach through competencyquestion-driven exploration scenarios, a comparative analysis with the Hugging Face repository interface, and an analysis of metadata coverage. The results illustrate how semantic representations support multi-criteria discovery, relationship-based exploration, and repository-level analysis, while revealing important limitations in the metadata available in current ML repositories.

---


### 8. [SafeDecontam: Risk-Controlled Benchmark Decontamination](https://arxiv.org/abs/2612.15610)

**<font color=#1a73e8>作者：</font>** Chuhong Xu, Hang Xiao, Zhaoyi Li  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Benchmark corpus filtering requires an explicit operating point: permissive rules leave leakage in place, whereas aggressive rules delete legitimate related material. SafeDecontam is a source-level deletion rule applied after an upstream retriever returns candidate documents for known benchmark items. Its evidence adapter combines lexical similarity, constraint agreement, answer support, chronology, and page-level pooling; the scorer is fixed before calibration. For each source item, calibration applies an exact one-sided tolerance procedure to the largest score among retain-labeled candidates, and the method abstains when the clean calibration reservoir cannot support the requested collateral-deletion budget. We evaluate SafeDecontam on constructed pairs from public benchmark artifacts and on raw web-search evidence; in a blinded and adjudicated Massive Multitask Language Understanding (MMLU) audit, it achieves 81.71 percent recall, 100 percent precision, and 0.9894 area under the receiver operating characteristic curve (AUROC), with no clean removals among 71 items (one-sided 95 percent exact upper bound 4.13 percent). Recall drops on external benchmark families and a cross-lingual probe, so evidence coverage and calibration data must be established for each family. SafeDecontam is thus a corpus-deletion policy for retrieved candidates with an explicit damage budget and abstention condition; it does not establish model training exposure or score inflation.

---


### 9. [Revisiting Backdoor Evaluation: A Joint Framework for Assessing the Stealthiness and Cross-Domain Transferability of Backdoor Attacks](https://arxiv.org/abs/2612.15615)

**<font color=#1a73e8>作者：</font>** Le Yang, Dongru Wu, Huajie Chen 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Backdoor attacks threaten deep neural networks by inducing targeted misclassifications while preserving benign performance. As defenses against such attacks advance, extensive research has focused on detection stealthiness, while recent work has moved beyond the training distribution to examine cross-domain transferability. However, existing studies typically evaluate these two dimensions in isolation and thus cannot reliably capture practical backdoor risks under natural distribution shifts, which commonly occur in real-world deployments. To address this limitation, we propose a unified three-stage framework that jointly assesses backdoor stealthiness and transferability. Specifically, it first verifies backdoor formation in the source domain, then evaluates stealthiness using diverse backdoor detectors, and finally measures cross-domain transferability on target-domain inputs with the trained model and trigger held fixed. We further introduce the Joint Stealthiness--Transferability Score (JSTS) to summarize joint performance. Our experiments across two natural distribution shifts, eight backdoor attacks, and three neural network architectures show that greater stealthiness does not necessarily imply stronger joint performance. In particular, conventional attacks can outperform some recent attacks designed for stealth. We also observe an overall negative association between source-domain stealthiness and cross-domain transferability. These findings highlight the need to reassess backdoor attacks by considering stealthiness and transferability jointly rather than in isolation.

---


### 10. [Preference-Guided Algorithms for Multi-objective Boolean Optimisation Problems](https://arxiv.org/abs/2612.15677)

**<font color=#1a73e8>作者：</font>** Manuel G. Carvalho, Vasco Manquinho, Andreia P. Guerreiro  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Multi-Objective Boolean Optimisation (MOBO) problems have seen a recent surge of approaches that employ SAT-based techniques to enumerate all Pareto-optimal solutions. Propositional logic strategies have been shown to be effective in solving these problems, particularly for highly constrained instances. However, when the number of Pareto-optimal solutions is high, computing the whole Pareto front may be undesirable due to the required computational effort, and the user may not be interested in analysing all optimal solutions.
In MOBO problems, it is difficult to define a strict order of preference among objective functions. However, it is often easier for users to define preferred points in the objective space that represent a trade-off between the different objectives. Hence, an alternative to enumerating the entire Pareto front is to find a good approximation to these user preferences. A strategy that has proven successful in the multi-objective optimisation field is incorporating quality indicators into the search for such approximations. In this work, we propose new SAT-based algorithms for MOBO problems where the goal is to find the best approximation to the user preferences. These new algorithms compute a set of solutions of limited size that minimises the IGD$^+$ indicator parameterised with user preferences. Moreover, our new algorithms are shown to find a solution set that approximates such user preferences, while being significantly faster to compute than state-of-the-art approaches that enumerate the Pareto front.

---


### 11. [FORM-HOI: A Large-Scale 4D Dataset and Markerless Pipeline for Human-Object Interactions](https://arxiv.org/abs/2612.15683)

**<font color=#1a73e8>作者：</font>** Daniel Zou, Shalin Jain, Xianghui Xie 等 17 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Learning to reconstruct, forecast, and imitate human-object interactions (HOI) requires 4D data that records how both the person and the object move. Existing 4D HOI datasets, however, remain small, because they rely on markers, wearable sensors, or manual annotation. We introduce FORM-HOI, a large-scale 4D HOI dataset captured without markers or wearable sensors, with 43.6 hours of multiview stereo video of 50 subjects interacting with 96 everyday objects. An automatic pipeline annotates the recordings by fusing per-view predictions of vision foundation models into whole-body motion and metric 6-DoF object trajectories. Automated checks and a lightweight human review then flag failure segments without changing any pose. Against marker-based motion capture, the annotations reach centimeter-level accuracy. We further retarget the interactions onto a humanoid robot and learn loco-manipulation policies in physics simulation, yielding successful policy trajectories for every object. Training with FORM-HOI improves the cross-domain generalization of 4D HOI reconstruction and motion forecasting methods. It also makes humanoid policy learning substantially more reliable. Project page: this https URL

---


### 12. [ARAL RGB+D: A Multi-View Surveillance Benchmark for Generalizable Action Recognition](https://arxiv.org/abs/2612.15711)

**<font color=#1a73e8>作者：</font>** Armin Danesh Pazho, Ghazal Alinezhad Noghre, Shanle Yao 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Action recognition research has advanced rapidly, yet widely used benchmarks still underrepresent the conditions encountered in real-world surveillance, where cameras are elevated, viewpoints are oblique, and subjects are frequently distant or seen from the back. We introduce ARAL RGB+D, a large-scale surveillance-oriented dataset comprising 139,171 videos and 35,181,725 frames across 60 actions, captured simultaneously by seven time-synchronized cameras at 1920$\times$1080 resolution and 60 frames per second. The multi-camera rig provides frontal, angled, high-angle, and back-view recordings of every instance. Each sample includes RGB video, monocular depth maps, human bounding boxes with track identities, and two-dimensional pose keypoints. To probe the factors that govern deployment robustness, we define three intra-dataset evaluation protocols that isolate identity (cross-subject), scene background (cross-setup), and camera viewpoint (cross-angle), along with a symmetric cross-dataset transfer protocol that imposes realistic domain shift across fully independent capture environments. Benchmarking state-of-the-art appearance-based and pose-based methods reveals a consistent pattern: models that rely on RGB appearance degrade most under viewpoint and scene change, whereas skeleton-based representations transfer more reliably, with depth augmentation further improving viewpoint robustness. These findings establish a clear link between modality choice and shift type, and demonstrate that high in-distribution accuracy systematically overstates real-world robustness. These also reframe generalization as a property that must be explicitly designed for and measured, and ARAL provides the infrastructure to do so. The dataset will be publicly available to the research community. Dataset details and release information are available at this https URL.

---


### 13. [What the DOM Forgets: Provenance, Relevance, and Browser-Agent Security](https://arxiv.org/abs/2612.15715)

**<font color=#1a73e8>作者：</font>** Hyejun Jeong, Peter Snyder, Yan Zhu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Browser agents operate on browsers optimized around human limitations, despite facing very different constraints. Humans need browsers to be fast and highly interactive, and often struggle to make accurate security decisions from the single URL presented in the address bar. As a result, browsers discard enormous amounts of information that is too costly or confusing for human users, including which actors created or edited which elements in the page. The different trade-offs faced by agentic browsers make it practical to track this per-element edit history and use it to make better security and privacy decisions.
We propose ProvDOM, an agent-optimized system for improving agentic security in two steps. First, ProvDOM tracks which actors (i.e., script origins) created and edited each element on the page. This is achieved by instrumenting the browser's execution runtime, and so is transparent to the webpage. Second, a task-conditioned relevance scorer identifies which page content the user's task needs, so that irrelevant content can be filtered out before it reaches the agent.
We then demonstrate that ProvDOM protects against attacks that current systems fail to defend against. We define a category of attack we call In-Page State Forgery, in which an attacker rewrites task-relevant portions of the page to alter an agent's decision-making, exploiting multi-principal composition against agents fed a representation built for humans. ProvDOM records which actors created or modified each element, hence it can identify when a third-party script directly edits first-party content. Across four attacks on WebArena-Verified shopping tasks, our strongest enforcement policy reduces attack success from 72.7-96.4% without a defense, to at most 10.5%, while keeping benign task success at 79.2% (84.7% undefended).

---


### 14. [On Compressed Bitstream Collisions in Neural Image Compression](https://arxiv.org/abs/2612.15741)

**<font color=#1a73e8>作者：</font>** Jordan Madden, Lhamo Dorje, Xiaohua Li  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Neural Image Compression (NIC) has emerged as a promising alternative to traditional codecs due to its strong performance. However, the robustness and security of NIC models remain largely underexplored. In this paper, we reveal a previously overlooked vulnerability, bitstream collisions, in which semantically different images are compressed into identical bitstreams. Collision images are generated for the first time using the proposed white-box adversarial attack algorithms, which can mask or swap image patches while preserving the original bitstream. This vulnerability is systematically evaluated by both experiments and mathematical analysis. The results demonstrate that the vulnerability is inherent to all examined NIC models, but not to the conventional JPEG compression method. The implications of this unexpected vulnerability for future NIC applications, especially in security-sensitive scenarios, are also discussed.

---


### 15. [Unsupervised Compositional Generalization with Linear Additive Energy Models](https://arxiv.org/abs/2612.15750)

**<font color=#1a73e8>作者：</font>** Julia Kostin, Sébastien Lachapelle, Fanny Yang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Can a model learn to recombine k latent binary attributes when neither their labels nor all $2^k$ of their combinations are observed? Motivated by recent work using additive energy distributions (AEDs) to represent and compose visual concepts, we provide novel theoretical results for when such compositional structure is identifiable from unlabeled data. Specifically, we study AEDs with latent binary attributes and energies linear in the observations. Assuming that the energy difference vectors are linearly independent, we show that, when all combinations of attributes are observed, exact fitting of the unlabeled data marginal p(x) identifies the attributes up to permutation and independent bit flips. Next, we consider a harder task of compositional generalization, in which a mixture of an unknown subset of all groups is observed. We characterize the geometry of such partial supports which enable disentanglement of attributes, and thus Cartesian-product extrapolation. We further show existence of small good supports that satisfy this geometry, as well as bad supports of size $\Theta(2^k)$ on which disentanglement still fails. When the partial support is formed from $O(k)$ uniformly drawn groups, we show that both disentanglement and Cartesian-product extrapolation hold with high probability.

---


### 16. [Multi-Level Drift Consolidation for Prompt-Based Domain-Incremental Recognition](https://arxiv.org/abs/2612.15751)

**<font color=#1a73e8>作者：</font>** Yu Ji, Ruihan Liu, Xueyi Zhang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Domain-incremental recognition requires a model to adapt to a sequence of visually shifted domains while retaining previously acquired knowledge, without access to domain identities at test time. Although prompt-based learners provide a compact means of storing reusable domain knowledge, errors can propagate throughout the prediction pipeline: prompt retrieval may be visually mismatched to the input, the resulting representation may retain residual domain bias, and the classifier may drift away from previously learned decision geometry. We identify this coupled failure as cascaded drift and propose a multi-level drift consolidation framework with three stage-specific components. First, Feature-Domain-Routed Prompting (FDR-Prompt) combines prompt-key compatibility with frozen feature-domain memory to construct sample-adaptive mixtures of historical prompts. Second, Task-Adaptive Feature Modulation (TAFM) learns a bounded residual correction for each prompt-conditioned feature, reducing remaining domain bias before classification. Third, Dual-Anchor Unified Classifier Tuning (DUCT) aligns classifier directions with both historical classifier anchors and accumulated class prototypes. A stage-wise risk decomposition connects the three components to prompt-routing error, representation mismatch, and classifier drift. On ImageNet-R, the complete framework improves final average accuracy from $70.75 \pm 0.22$ to $75.13 \pm 0.09$ while reducing forgetting; experiments on DomainNet, ImageNet-C, and ImageNet-Mix provide additional cross-dataset evidence for the proposed framework. These results demonstrate that reusable prompt knowledge is most effective when prompt selection, representation formation, and classifier geometry are consolidated jointly.

---


### 17. [Inter-domain Inference for Gaussian Process Variational Autoencoders](https://arxiv.org/abs/2612.15755)

**<font color=#1a73e8>作者：</font>** Xinxing Shi, Xiaoyu Jiang, Mauricio Álvarez  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Gaussian Process Variational Autoencoders (GPVAEs) effectively model sample dependencies via latent GP priors, but their inference remains computationally prohibitive at scale. Existing methods typically rely on inducing points, which are restricted to evaluations in the input domain and provide limited control over inductive bias. We introduce a scalable inference framework for GPVAEs that uses inducing variables defined as general linear functionals of the latent GPs, rather than point evaluations. Our formulation recovers the standard inducing-point GPVAE inference as a special case and yields a simplified reconstruction-minus-KL training objective that makes this connection explicit. More broadly, it provides a principled interface for incorporating operator-dependent representations and computational structures via the choice of inducing features. In particular, we instantiate this framework using Fourier features to capture global spectral correlations and B-spline features to induce efficient banded covariances. Across multiple tasks in representation learning, imputation, and conditional generation, our method offers a competitive accuracy--efficiency trade-off to existing approaches.

---


### 18. [Clustering Analysis for Error Detection in Named Entity Recognition Datasets](https://arxiv.org/abs/2612.15763)

**<font color=#1a73e8>作者：</font>** Matthew Flynn, Timothy Obiso, Sam Newman 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> This paper introduces a method for the automatic detection of annotation errors and corrections in named entity recognition datasets using a novel two-stage dimension reduction of dense sentence embeddings. We first find the top-$n$ principal components of an embedding and then use UMAP for second-stage, non-linear dimension reduction and clustering using different distance metrics. We analyze these entity-type clusters using silhouette scores to flag outlier mentions for correction. Using the corrections in the CoNLL# dataset as a benchmark, all of the top-five outliers needed correction, as did seven of the top-10. This approach also identified 32 of the top-50 outlier mentions that are corrections. This method offers a relatively low-effort way to leverage text embeddings and dimension reduction to identify likely annotation errors. We release related code and data at this https URL.

---


### 19. [Application-Independent Circuits Protection Against Website Fingerprinting](https://arxiv.org/abs/2612.15765)

**<font color=#1a73e8>作者：</font>** Dheekshith Mekala, Chuxu Song, Richard P. Martin  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Modern website fingerprinting (WF) classifiers can infer the websites users visit with high accuracy. Recent work argues that WF defenses belong in the host network stack, below the browser. We argue that kernel network traffic control approaches are insufficient because these mechanisms only transform packets the application already sends via pads and delays. They do not transmit when the application is quiet so bursts and idle gaps can still be learned by a machine learning classifier. Constant-rate defenses such as BuFLO and Tamaraw avoid many gaps, but defend individual page loads and must detect where pages begin and end, an assumption incompatible with the modern web and seamless WF attacks. In addition, inter-page gaps remain visible. Our approach instead maintains an application-independent circuit: a fixed-size, fixed-rate channel held for the entire session, with authenticated chaff filling idle slots and no notion of page boundaries. We realized privacy enhancing circuits with two implementations: EERS, an in-kernel eBPF system that pads and paces packets with a strict leaky-bucket scheduler, and VERS, a user-space VPN tunnel that maintains the circuit. We found that against an adaptive classifier, packet-triggered shaping alone reduces accuracy only from 93.2% to 85.8% even with sizes and gaps both normalized, whereas our circuit approach reduces it to a 5.0% random-guessing baseline across 20 websites. We measured the circuit's cost as a workload-independent 24 Mbps per direction, enough for two or three protected streams on a median U.S. uplink. We conclude that the open problem in WF defense is no longer how to perturb packets, but when to activate a circuit, at what rate, and how to share its cover traffic.

---


### 20. [Learning Curves: Mathematics, Psychology, Cybernetics, Machine Learning](https://arxiv.org/abs/2612.15778)

**<font color=#1a73e8>作者：</font>** Dmitry A. Novikov  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> The monograph is devoted to mathematical models of iterative learning - the repeated performance, by a learning system (natural or artificial), of the same actions under constant external conditions and an unchanging goal. It systematizes more than thirty models of learning curves proposed over the past century in psychology, cybernetics, control theory, and machine learning. The core of the book is a general mathematical model of activity and experience formation, within which these approaches turn out to be special cases of a single construction: the shape of the learning curve is determined by the probability distribution of the states of the uncertainty factor, by the probabilities of mastering and forgetting, and by the structure of interaction among the components of activity. Exponential, logistic, and power-law curves are obtained as special cases of this model; problems of optimal learning and models of fatigue, rest, and self-reflection are presented. A separate chapter addresses learning curves in machine learning: the three distinct meanings of this notion, scaling laws, nonmonotonic curves, and the problem of choosing the training distribution. The book concludes with a computational experiment that measures the distinguishability of the mechanisms generating learning curves and quantitatively separates the contributions of the environment and the learner to the shape of the curve. The book is intended for researchers, university teachers, doctoral candidates, and students specializing in mathematical psychology, cybernetics, and machine learning.

---


### 21. [DynaSlice: Multi-Class 4D Neural SDF Reconstruction from Dynamic Cross Sections](https://arxiv.org/abs/2612.15779)

**<font color=#1a73e8>作者：</font>** Thomas Walker, Jõao Paulo Lima, Diana Aldana 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Surface reconstruction from planar cross-sections is a long-standing problem in medical imaging and scientific visualization. Because observations are sparse in both space and time, with no data between slicing planes, 4D reconstruction is underconstrained and susceptible to spurious surfaces, while standard point-cloud and interpolation-based methods often produce laddering artifacts and temporally inconsistent geometry. Recent implicit neural representation (INR) approaches effectively recover static surfaces from sparse slices, but their extension to dynamic, multi-class settings remains unexplored.
We propose DynaSlice, an INR framework that reconstructs 4D signed distance fields (SDFs) directly from temporal slices. DynaSlice represents evolving geometry as a single, multichannel 4D neural SDF parameterized by a sinusoidal network (SIREN). Joint optimization across space and time eliminates the need for per-frame fitting and explicit surface correspondences. We show that SIRENs smoothly interpolate across space and time, enabling coherent surface evolution between observations. To stabilize reconstruction in unobserved intervals, we introduce explicit temporal frequency control, which reduces high-frequency temporal oscillations while preserving spatial detail. The multichannel formulation simultaneously reconstructs multiple structures within a unified INR, whose shared parameters capture common spatiotemporal features. Experiments on synthetic and real medical data show that DynaSlice improves geometric accuracy while training orders of magnitude faster than existing approaches.

---


### 22. [EgoStage: Scene-Grounded Egocentric Video and 3D Hand Motion Generation](https://arxiv.org/abs/2612.15791)

**<font color=#1a73e8>作者：</font>** Bikram Boote, Ozgur Kara, Junho Kim 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Everyday procedural activities require humans to move between multiple fixtures while manipulating objects, posing two challenges for egocentric video generation: maintaining spatial consistency under camera motion and modeling interactions that alter the environment. Existing scene-grounded HOI simulators rely on prescribed hand trajectories and rendered scene observations, while joint hand--video generators lack explicit grounding in the surrounding 3D environment. To bridge this gap, we introduce EgoStage, a unified diffusion framework that jointly generates egocentric video and 3D bimanual hand trajectories within real-world environments. Rather than prescribing future RGB scene appearance, EgoStage leverages view-aligned depth and semantic cues from reconstructed 3D environments to maintain spatial grounding while allowing interaction-induced visual changes. A temporal hand decoder predicts 3D trajectories directly from intermediate video diffusion features, eliminating the need for prescribed future hand motion. To support this formulation, we introduce an automated annotation pipeline that augments HD-EPIC with metric 3D hand trajectories, tracked object masks, and interaction labels, yielding EgoStage-Bench. Experiments on two unseen environments demonstrate strong video generation quality, alongside improved 3D hand trajectory accuracy and generalization to unseen datasets.

---


### 23. [SER-RS: Selection-Evidence Recycling for Randomized Smoothing](https://arxiv.org/abs/2612.15797)

**<font color=#1a73e8>作者：</font>** Jong-Ik Park, Shreyas Chaudhari, José M. F. Moura 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Randomized smoothing (RS) certifies that a classifier's prediction is unchanged within an $\ell_2$ radius, but requires many forward passes under Gaussian noise. Standard RS uses one set of noisy predictions to select a class and a fresh set to certify it, and discards the selection set because a bound for a class chosen from the data would be biased. Sequential methods shorten certification to a few thousand samples on average but still discard the selection set, which can make up half of all forward passes. We propose SER-RS, which stops early like sequential methods and also reuses the selection set. For a target radius fixed in advance, SER-RS accumulates evidence that stays valid at every sample size and stops once it can claim that the radius is certified or that it cannot be. To make this reuse valid, it corrects the evidence for the choice of class by a factor that depends only on the number of classes. A false claim then has probability at most $\alpha$ for any selection rule, and the certificate is unchanged. On CIFAR-10, Speech Commands, and ESC-50, SER-RS uses 0.2-29.7% fewer forward passes on average than the same method without reuse, with 99.97% identical outcomes.

---


### 24. [Module Map-Assisted Double Metric Learning for Graph Construction in Graph Neural Network-Based Particle Tracking](https://arxiv.org/abs/2612.15804)

**<font color=#1a73e8>作者：</font>** Chikara Oe, Jay Chan, Xiangyang Ju 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Graph neural network-based pipelines have emerged as a prominent approach for particle tracking at the High-Luminosity Large Hadron Collider. They typically consist of three stages: graph construction, edge classification, and graph segmentation. Two complementary approaches are used for graph construction. The Module Map approach constructs candidate edges using a lookup table of allowed module-to-module connections, followed by geometric cuts derived from simulation. It is computationally efficient because it relies on fast lookup operations and simple geometric cuts, but its edge selection can be limited by hand-crafted geometric features and criteria. In contrast, the Double Metric Learning (DML) approach uses a neural network trained on simulated data to embed detector hits into a learned latent space in which hits associated with the same particle trajectory are brought closer together. Candidate edges are constructed through nearest-neighbor search in this latent space. This trainable approach can capture the geometry of particle trajectories through learned latent representations of hits, but nearest-neighbor search is computationally expensive. We introduce a new edge-filtering method, the Latent Cut, which exploits the latent geometry learned by the DML model, and develop a Module Map-assisted Double Metric Learning approach that leverages the efficient candidate edge generation of the Module Map and filters these edges with the Latent Cut. Evaluation on $t\bar{t}$ events from the ColliderML dataset shows that this approach achieves a graph construction efficiency comparable to that of the DML approach, while producing a much smaller graph and running substantially faster.

---


### 25. [UDH: Uncertainty-driven Depth Hypotheses for Sparse-View Gaussian Splatting](https://arxiv.org/abs/2612.15805)

**<font color=#1a73e8>作者：</font>** Harish N Sathishchandra, Liyan Chen, Philippos Mordohai  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reconstructing accurate geometry with Gaussian Splatting from sparse views remains challenging: limited multi-view supervision allows floaters and misplaced Gaussians to explain the training images, trapping photometric loss in local minima. We introduce UDH, Uncertainty-driven Depth Hypotheses for Sparse-View Gaussian Splatting, which periodically generates and selects reliable target depths to guide geometric optimization. UDH learns per-Gaussian uncertainty from inconsistencies measured over nearby virtual-camera renderings, aggregating supervision across all training views. Central to escaping local minima are two uncertainty-guided randomized selection processes: sampling target pixels for depth update and selecting reliable splats to propose depth and normal hypotheses along their viewing rays. Experiments on Tanks and Temples and DTU datasets demonstrate improved surface reconstruction.

---


### 26. [Instance-Dependent Conformal Prediction with Temporal Adaptation for Time-Series Forecasting](https://arxiv.org/abs/2612.15806)

**<font color=#1a73e8>作者：</font>** Gilad Aviv, Yoli Shavit, Jacob Goldberger  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Time-series forecasting requires reliable uncertainty estimates for risk-aware decision making. Although conformal prediction provides model-agnostic prediction intervals with finite-sample, distribution-free coverage guarantees under exchangeability, applying it to time-series data is challenging because temporal dependence and nonstationarity generally violate exchangeability. Existing conformal approaches for time series primarily adapt calibration to temporal distribution changes, while the resulting intervals may not adequately reflect the difficulty of individual forecast instances. We propose a conformal framework that combines two complementary forms of adaptation: instance-dependent adaptation, obtained by normalizing residuals using model-predicted uncertainty, and temporal adaptation, obtained through a continuously updated conformal calibration window. We instantiate the framework using probabilistic forecasting models whose predictive variance provides an input-dependent uncertainty estimate. Experiments on standard multivariate time-series benchmarks show that the proposed approach maintains empirical coverage close to the target level while reducing average prediction-interval width by approximately 30% relative to the CQR baseline. Our code is available at this https URL

---


### 27. [Preserving Classifiers Across Encoder Updates Without Labels](https://arxiv.org/abs/2612.15840)

**<font color=#1a73e8>作者：</font>** Rahath Malladi, Rajesh K. Gupta, Tauhidur Rahman  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> An encoder update can invalidate a classifier whose original labels are unavailable for refitting. We study how to transport a linear classifier to a fixed replacement encoder using unlabeled inputs embedded by both encoders. For a linear update on the span of the original paired embeddings, the stored scores are recoverable exactly when they are constant along the directions the update collapses. On the main vision benchmarks, direct score regression improves mean accuracy over Procrustes transport by 0.0573 (95% interval [0.0294, 0.0832]). It gives the same classifier as backward ridge composition under matched centering, offsets, and effective penalties. Kernel regression improves accuracy further at the cost of retaining the paired embeddings. A shift in the distribution of fitting pairs can reduce accuracy even when the stored scores on those pairs are well represented. On the deployment distribution, disagreement between the fixed classifiers bounds the magnitude of the accuracy change. Its sign generally depends on the labels where the classifiers disagree.

---


### 28. [A Protocol-Based XAI Framework for 5G Intrusion Detection](https://arxiv.org/abs/2612.15844)

**<font color=#1a73e8>作者：</font>** Laura Batista, Pedro Marques, Filipe Pinto 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Machine learning intrusion detection in 5G networks needs explanations that analysts can trust. This work proposes an XAI framework based on interventional TreeSHAP in which each flow is explained against a background set of the same protocol, so that values of different protocols are never mixed. The framework is applied to the 5G-NIDD dataset under binary, multiclass and one-vs-rest formulations, and evaluated for descriptive accuracy, sparsity and stability. Decisions are explained by behavioural features, such as connection counts, destination ports and traffic volumes, rather than the protocol, and removing the top-ranked features degrades detection more than removing random ones.

---


### 29. [Adversarial Transferability as a Layerwise Representation Probe in Robust Deep Neural Networks](https://arxiv.org/abs/2612.15845)

**<font color=#1a73e8>作者：</font>** Kyle West, Theodor Schnitzler, Bastian Küppers 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Deep Neural Networks (DNNs) have achieved strong performance on image classification tasks; however, they remain highly vulnerable to adversarial examples - small, often imperceptible, perturbations that can cause confident misclassification. A particularly important related phenomenon is adversarial transferability: adversarial examples crafted for one model can also frequently fool other models trained for the same task, even when these models have different architectures or training procedures. Transferability suggests that different models may share internal representations that are exploited by the same perturbations. In this paper, we adopt this perspective as motivation to use transferability as a tool for representation analysis. Rather than asking only whether models fail, we ask what this shared failure reveals about the representations learned inside the models, with an emphasis on robust models. If two models are fooled by the same perturbations, this may indicate alignment in their latent spaces. We quantify the correlation between representational similarity and adversarial transferability, and conduct a comprehensive empirical evaluation. In essence, our work constitutes a systematic investigation into the relationship between layerwise representational similarity and adversarial transferability.

---


### 30. [ChemWind-GNN: A Physics-Informed Graph Neural Network for Joint PM2.5 and O3 Forecasting](https://arxiv.org/abs/2612.15849)

**<font color=#1a73e8>作者：</font>** Douaa Elagrari, Zineb Bouaziz, Seif Eddine Bouziane  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Accurate short-term forecasting of particulate matter (PM2.5) and ground-level ozone (O3) is essential for effective air-quality management, yet PM2.5-O3 dynamics are governed by tightly coupled transport and photochemical processes that most forecasting models leave implicit and unverified. We propose ChemWind-GNN, a physics-guided, chemistry-aware graph neural network (GNN) for joint PM2.5 and O3 forecasting that makes these mechanisms explicit and testable. The framework combines a dynamic wind-directed graph for atmospheric transport, a cross-species attention operator for PM2.5-O3 coupling, and a physics-informed objective enforcing consistency with atmospheric dynamics. Crucially, we introduce a counterfactual intervention framework that perturbs wind transport and cross-species coupling in the trained model to establish, rather than assume, causal reliance on these mechanisms. Across two geographically distinct regions of the KnowAir-V2 dataset, ChemWind-GNN achieves competitive forecasting and event-detection accuracy, with the interventions providing direct, quantitative evidence that this reliance is causal, not merely correlational.

---


### 31. [SPINventory: A Dataset for Subpart Instance Segmentation](https://arxiv.org/abs/2612.15866)

**<font color=#1a73e8>作者：</font>** Zhuoheng Li, Danna Gurari  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Subpart instance segmentation entails recognizing and segmenting every instance belonging to predefined subpart categories within an object. We introduce SPINventory, the first dataset with exhaustive subpart instance segmentation annotations for natural images. It contains 111,468 instances across 9,170 images and 171 subpart categories. We first characterize SPINventory and then benchmark 26 models representing four model families on it: open-vocabulary instance segmentation, object decomposition, interactive segmentation, and segmentation-free instance recognition models. Our results reveal that existing models struggle to distinguish individual subpart instances, even when provided with ground-truth category labels or spatial cues. SPINventory is available at this https URL.

---


### 32. [A Multimodal Interaction Design Agenda for Future Remote Patient Care Technologies](https://arxiv.org/abs/2612.15872)

**<font color=#1a73e8>作者：</font>** Menglin Zhao, Jingfei Huang, Zhihan Jiang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Remote patient care requires patients, caregivers, and clinicians to coordinate when patients rest at home. HCI researchers have explored and designed wearables, phone-based sensing, and conversational agents for this care, but each often addresses a single stage of the care pathway with limited consideration of how its output reaches the next person who must act on it. We call this pattern design fragmentation. This workshop establishes a foundational design agenda for multimodal remote care technologies that span the full pathway from data collection through clinical interpretation to coordinated action. Bringing together HCI researchers, designers, and practitioners, we will identify where designs fragment care, articulate how technologies can connect stakeholders, and set design priorities for combining modalities while addressing AI trustworthiness, privacy, and control. Across two in-person sessions, participants will present their work and join theme-based discussion tables, producing design concepts and a co-authored white paper.

---


### 33. [RoLGaL: Robust Learning for CVR Prediction via Guardrail-Guided Labeling](https://arxiv.org/abs/2612.15876)

**<font color=#1a73e8>作者：</font>** Xiaoli Gao, Qiuping Xu, Amir Roshankar 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Modern ads ranking systems update models daily or hourly to track shifting user behavior. However, continual training exposes CVR prediction to heterogeneous and non-stationary label noise from accidental clicks, delayed attribution, and system artifacts. Such noisy updates can overwrite stable user preference patterns, leading to catastrophic forgetting.
We introduce RoLGaL (Robust Learning with Guardrail-Guided Labeling), a framework for robust continual CVR training. RoLGaL combines label diffusion, guardrail-guided correction, and a multi-head auxiliary architecture to construct adjusted labels for auxiliary supervision. Rather than replacing the serving target, RoLGaL applies these adjusted labels solely to an auxiliary task, improving representation robustness while preserving primary-head calibration and adding zero inference latency.
On the Criteo Attribution dataset, RoLGaL improves AUC by 0.25% and reduces LogLoss by 0.55%. Under simulated label corruption, it achieves 0.31% and 0.34% AUC lifts at 1% and 5% noise, respectively. In large-scale A/B testing at a leading advertising platform, RoLGaL achieves a statistically significant 0.23% lift in a primary revenue-related business metric with zero inference overhead, and has since been deployed across 10+ production CVR models.

---


### 34. [LENS: Too Much of Hidden ''Smoothness" in AI-Generated Videos](https://arxiv.org/abs/2612.15883)

**<font color=#1a73e8>作者：</font>** Jianchong Chen, Debottam Dutta, Xinzhuo Li 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We aim to detect AI-generated videos without assuming knowledge about the generative model that generated the video. Existing approaches typically use global representations for each video-frame and look for patterns in their temporal evolution. Understandably, global representations lose local structural variations, causing detectors to collapse many fine-grained temporal changes into coarse-grained motion. Our idea is to factor out coarse-grained motion and focus on how the relationships between local/neighboring image patches warp between consecutive frames. We call this ''residual'' motion and find that its distribution over the local neighborhoods diverges slowly, smoothly, in AI-generated videos. In comparison, real videos are far less smooth along that same residual divergence metric, offering an imperceptible signature to separate real from fake. Exactly why an AI model learns this smoothness is difficult to tell; we speculate that generative models tend to under-estimate the independence in motion dynamics among real-world objects. We evaluate our proposed detector, Local Evolution of Neighborhood Structures (LENS), across 4 benchmarks covering 37 generator subsets. Extensive evaluation shows that LENS achieves an average AUC of 87.3%, outperforming the strongest SOTA training-free baseline by 12.8%.

---


### 35. [LASER: Layered Assessment of Supply-Chain Exposure and Recovery for Critical Energy Systems](https://arxiv.org/abs/2612.15905)

**<font color=#1a73e8>作者：</font>** S M Zia Ur Rashid, Suman Rath, Vivek Kumar Singh  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Critical energy systems increasingly operate as Industrial Internet of Things (IIoT) systems whose supply chains span field devices, operational-technology platforms, control-center applications, and cloud artificial intelligence (AI) services. Deciding which part of that stack to review first is a prioritization problem that existing governance, threat-modeling, and risk-quantification instruments address only in part, since they score vulnerabilities rather than assets, presuppose AI, or require probability and loss estimates that early screening cannot yet support. This paper proposes and illustrates LASER (Layered Assessment of Supply-chain Exposure and Recovery), an asset-level screening protocol that assigns each asset to one of five IIoT-to-cloud layers and scores it on five risk dimensions and one resilience dimension against constructed-scale anchors recorded with their evidence class. The inherent-exposure tier, a weighted geometric aggregate, governs assurance attention; recovery posture is reported on a separate axis that cannot lower that tier; and a non-compensatory override forces review whenever a level-5 impact, autonomy, or propagation score would otherwise be averaged away. Autonomy is defined by the decision authority a compromise could exercise rather than by the presence of AI, placing conventional automation and AI-enabled systems on one scale. We examine the protocol on a five-layer case study, outcome-aware retrospectives of the SolarWinds, Triton, and Pipedream scenarios, and a full input-space enumeration, across which the exposure and recovery-adjusted bands differ for 27.8% of enumerated profiles. LASER forms assurance-review cohorts and escalation cases rather than estimating compromise probability or loss, and assessor agreement and operational usefulness remain to be established.

---


### 36. [Self-Supervised Camera-Controllable World Models with Latent Transform Attention](https://arxiv.org/abs/2612.15909)

**<font color=#1a73e8>作者：</font>** Youngjoon Jeong, Hyunwoo Ryu, Jinwoo Kim 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Latent actions learned from unlabeled video are a promising alternative to action labels for training controllable video world models. However, a latent action only relates a pair of views, so a set of latent actions can be locally sound yet globally unsound: each is valid for its own pair of views, but together they may not correspond to any globally consistent whole. Recent methods address this by regularizing latent actions to be compositional, but such regularization is often too strict and does not necessarily make the model exploit this structure. We instead let compositionality emerge from the way the model uses latent actions. To this end, we introduce Latent Transform Attention (LTA), which represents latent actions as orthogonal matrices and uses them inside attention as relative transformations between views. In this way, reconstruction itself depends on compositions of latent actions, which encourages compositionality without explicit regularization. We learn compositional, order-dependent actions through novel view synthesis with only a reconstruction loss and transfer them to a pretrained video diffusion model to train the camera-controllable video world model. Across novel view synthesis and video world models, LTA controls camera motion more accurately than prior latent action models, with larger gains for more views and longer videos than seen in training. It is also competitive with conditioning on estimated SE(3) camera poses, suggesting that an explicit SE(3) parameterization may not be required.

---


### 37. [StruC: Structured SVG Generation via Contour Latent Flow](https://arxiv.org/abs/2612.15910)

**<font color=#1a73e8>作者：</font>** Mingrui Zhao, Pengkai Zhu, Sunil Hadap 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recovering editable vector graphics from a raster image requires inferring the shapes, paint assignments, and drawing order underlying its flattened appearance. We present StruC, an image-conditioned SVG generation method that couples the learning of these properties within a spatially structured contour representation. An SVG is represented by coarse contour occupancy across ordered layers, together with local contour fragments carrying geometry and appearance attributes. We represent contour geometry through spatially sampled on-contour points, decoupling geometric learning from authored curve parameterizations. Structured latent flow models generate contour support and its associated local content, which is decoded and assembled into editable SVGs supporting open strokes, closed shapes, and compound fills. Experiments on the SVG-Stack dataset show that StruC outperforms the evaluated baselines in structural recovery and editability, while maintaining strong raster fidelity and efficient inference. Project Page: this https URL

---


### 38. [FerroLens: Detecting Flawed Safety Comments and Resulting Soundness Bugs in Rust-for-Linux](https://arxiv.org/abs/2612.15912)

**<font color=#1a73e8>作者：</font>** Priya Govindasamy, Dylan Zueck, Yuan Tan 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> The Rust language's type system and ownership model guarantee memory safety, eliminating many classes of bugs at compile time. As a result, Rust is being adopted in critical system software, including the Linux kernel, which now supports writing kernel modules and drivers in Rust, under the name Rust-for-Linux (R4L).
Unfortunately, the aforementioned guarantees only apply to safe Rust code. However, safe Rust restricts certain operations that are necessary in the kernel, such as managing raw pointers and interacting with C code. As a result, in the Linux kernel, unsafe Rust code is used heavily for these operations. Since the compiler cannot guarantee the soundness of such code, developers are required to write down their reasoning for why the code is sound in the form of safety comments. Unfortunately, as we will show, developers make mistakes in their reasoning, resulting in flawed safety comments, which can result in soundness bugs.
In this paper, we introduce a tool named FerroLens, which searches R4L's codebase for flawed safety comments as well as soundness bugs that can result from them. FerroLens has already found 391 flawed comments. Additionally, it has helped us detect 26 soundness bugs in the kernel.

---


### 39. [CET Shadow Stacks Demystified](https://arxiv.org/abs/2612.15916)

**<font color=#1a73e8>作者：</font>** Anand Balaji, Abhishek Sharma, Taehyun Noh 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Hardware Shadow Stacks were supposed to provide robust protection against return-oriented programming at lower overhead than software-only mitigations. Intel and AMD CPUs have supported Hardware shadow stacks since 2020, as part of the Control-Flow Enforcement Technology. Six years later, no operating system (and no mainstream Linux distribution) enables shadow stacks by default in userspace; those who tried have run into unexpected obstacles. Why?
We show that, far from being trivial to enable in software, shadow stacks require significant software support, with design trade-offs that affect usability and backwards compatibility. Responsibility for enabling shadow stack spans many system components, whose developers all have veto power.
We also find that, despite being implemented in hardware, shadow stacks do not always have "minimal performance impact." Shadow stacks slow the SPECspeed integer suite by 1-2% and 4-6% (geomean) across multiple generations of Intel and AMD CPUs respectively, with some benchmarks slowed by more than 10%. We attribute the overhead differences to microarchitectural implementation choices made by Intel and AMD. Along the way, we identify an apparent erratum in Zen 4 cores when shadow stacks are enabled that contributes to high overheads.
The news is not all bad. We show that shadow stacks can scale to support even the most complex software systems, by implementing support for shadow stacks in the Firefox browser, including its JavaScript just-in-time compiler. Our modified version of Firefox is the first browser that passes its full test suite with CET shadow stacks enabled. We successfully upstreamed these patches to Firefox.

---


### 40. [From Stable Semantics to Fine-grained Signals: Hierarchical Semantic Residual Learning for Scalable, Robust and Predictable Recommendation](https://arxiv.org/abs/2612.15929)

**<font color=#1a73e8>作者：</font>** Yue Zhang, Jingyi Guan, Fei Jia 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Industrial-scale recommendation systems commonly employ multi-stage ranking architectures, progressing from coarse retrieval to fine-grained scoring. However, as the candidate corpus expands, driven by automated creation and generative content, these systems face three compounding challenges: (1) Scalability, where candidate growth outpaces compute and latency budgets, forcing aggressive early-stage truncation that reduces ranking coverage and limits the marginal value of increased candidate diversity; (2) Sparsity, where growing cardinality fragments per-entity supervision, amplifying variance and weakening cold-start and long-tail generalization; and (3) Predictability, where the lack of explicit control over how heterogeneous signals are consumed can cause minor input or configuration perturbations to trigger disproportionate shifts in prediction and delivery outcomes, undermining system stability and user experience. In this paper, we propose Hierarchical Semantic Residual Learning (HSRL), a hierarchical semantic paradigm that systematically allocates model capacity across coarse-to-fine semantic tiers. Coarse tiers operate on stable semantic units with shared computation and aggregated supervision, producing robust and stable baseline predictions, while finer tiers apply lightweight residual refinements under explicit regularization to capture granularity and distinctions while bounding their influence on overall predictions. We tested HSRL in Meta's recommender system at retrieval and ranking stages, demonstrating significant gain across offline and online A/B experiments, together with enhanced scalability, stability and predictability under incremental updates. Although evaluated in the ads stack, HSRL is a general framework and can be applied broadly to large-scale recommendation and retrieval systems facing similar scaling, sparsity, and stability challenges.

---


### 41. [Recurrent Vision in Parallel: Spectral Convolutional State Space Models](https://arxiv.org/abs/2612.15938)

**<font color=#1a73e8>作者：</font>** Drew Linsley, Grégoire Dhimoïla, Alekh Karkada Ashok 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Brains and deep neural networks share the goal of building rich and robust visual representations but pursue it through different means. Cortical circuits route sensory signals through re-entrant feedback, refining their representations iteratively over time. Deep neural networks (DNNs), by contrast, refine theirs across layers of distinct parameters, in a single feedforward pass. This distinction becomes especially pronounced for high-dimensional signals like video, where capturing rich spatiotemporal structure either demands many sequential refinement steps or a rapid growth in model size to encode it all at once. Brains take the first route via recurrence, but its sequential nature does not translate easily to GPUs. Here, we close this gap with a parallelizable state space model (SSM) formulation that lifts convolutional recurrence into the spectral domain, where composing convolutions reduces to pointwise multiplication and yields linear-time scaling. We instantiate this idea as spectral convolutional state space models (sCSSMs): a drop-in primitive that composes with other SSM circuits including Mamba and Gated Delta Networks. A single sCSSM layer approaches published human accuracy on visual reasoning challenges where transformers fail, and parallels the time-accuracy tradeoff that humans display on these tasks. Replacing self-attention with sCSSMs on ImageNet-1K and as a LoRA adapter on a video generation model beats Standard and Transformer baselines with fewer parameters on VideoPhy-2.

---


### 42. [Who explains the explanations? Correctness, Memory, Shape and Streams](https://arxiv.org/abs/2612.15941)

**<font color=#1a73e8>作者：</font>** Sudipto Guha  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Explainability matters most when a decision is about to be acted on. We posit that algorithms that produce a quantity should explain it themselves. In many legacy ML applications, however, third-party explainers fill the gap, often with assumptions and methods that may not fit the context. TreeSHAP gives a concrete case. Its fast implementations integrate over exponentially many subsets with powerful but context-limited numerical methods: fixed quadrature rules, roots of unity, and long products of small probabilities. Each is exact only under conditions, a bounded degree or infinite precision, that are checked on finite benchmarks before use. Fixing parameters on benchmarks leaves correctness a derived, unchecked quantity. Where the computation succeeds, checking it is cheap; the failures likely need different, correct algorithms. Explanations are sought precisely when simple downstream rules have failed and imminent action is considered; benchmark averages do not represent how these algorithms behave in actual use. This issue will be increasingly germane in decentralized, agentic ML.
One-pass streaming algorithms meet the same issue by certifying their own work and replaying under a revised guess. We apply this to tree explanations: each answer carries a bound, a decision is released only when the bound certifies it, and otherwise the query moves to a costlier rung or is returned undecided. Formats, quadrature orders and schedules become rungs, so correctness stays fixed while time and memory vary. We provide space-efficient midpoint recovery for low-resource settings, a subset table for squared loss on forests, and certification on a GPU (Apple Metal). Designed in, certification is not only inexpensive, but also allows for optimization and some of our certified kernels improve the state of the art in several cases.

---


### 43. [BOING: Optimizing Bayesian Optimization with Information Geometry](https://arxiv.org/abs/2612.15950)

**<font color=#1a73e8>作者：</font>** Saksham Kiroriwal, Julius Pfrommer, Jürgen Beyerer  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> As the dimensionality of Bayesian Optimization (BO) increases, maximizing the Acquisition Function (AF) becomes the dominant computational bottleneck, even outweighing the cost of updating the model with new evidence. Previous methods rely on iterative numerical optimization, such as gradient-based ADAM, L-BFGS, or trust-region optimization. We introduce BOING, a single-step AF optimizer that exploits the information geometry of the statistical manifold on which the AF is defined. It performs optimization on the manifold (2-dimensional for Gaussian Processes) instead of the high-dimensional input space. BOING achieves competitive or superior BO performance on a wide range of benchmark examples and acquisition functions. We report better AF optimization and multifold computation speedups compared to L-BFGS for high-dimensional BO while using similar GPU memory as other iterative methods like L-BFGS or Adam.

---


### 44. [RF-Keypoint: Continuous Density for Efficient Pose Estimation](https://arxiv.org/abs/2612.15952)

**<font color=#1a73e8>作者：</font>** Isaac Robinson, Sergii Bondariev, Jiří Borovec  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> The most accurate keypoint estimators lean on choices tied to one domain: pretraining on a corpus curated for humans, extra pose datasets, anatomical priors built into the architecture, or hand-tuned heatmap bandwidths. Each must be redone for a new set of keypoints. We introduce RF-Keypoint, a top-down pose estimator that uses none of them. RF-Keypoint is a pure ViT on a foundation backbone pretrained on general web images. It accepts native-aspect-ratio crops and processes them in a dense batch with no distortion and minimal padding. It predicts a continuous (possibly multimodal) Gaussian-mixture density over each keypoint's location and reads out the pose with an efficient mode-seeking step. With 40x fewer FLOPs, our largest model edges out Sapiens-2B on COCO (82.4 vs. 82.2 AP) and surpasses it on COCO-WholeBody (75.9 vs. 74.5 AP), establishing new state-of-the-art results. Despite our high accuracy, all our models run in real time on a T4 GPU, and our smallest model reaches 61.0 AP on COCO-WholeBody in ~1ms per crop. Beyond humans, RF-Keypoint also sets a new state of the art of 84.1 AP on AP-10K. All results use no pose data beyond each benchmark's own training set, except that our COCO-WholeBody models are initialized from COCO.

---


### 45. [AnchorPoser: Real-Time Avatar Video from Noisy Wearables via Physics-Grounded Denoising and Room-Anchored Pose](https://arxiv.org/abs/2612.15958)

**<font color=#1a73e8>作者：</font>** Tarik Reza Toha, Gengwei Zhang, Zhenyu Wang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video is the most direct record of human activity, but cameras are often unwelcome in private spaces. We ask whether wearable sensors can produce video of a person in their own room with no camera at run time. Existing wearable methods either drift or cannot place the person in the room. We present AnchorPoser, which reads six body-worn tags, each recording inertial (IMU) motion and distances to fixed ultra-wideband (UWB) anchors. A physics-grounded denoiser keeps the sensor physics and corrects each tag's readings with a predicted uncertainty, and a per-tag tracker combines the corrected distances with the IMU's motion. A recurrent network then predicts the full-body pose and places the body around the waist tag's track, and the pose drives a 3D Gaussian avatar in a scan of the room. We collect W2V, a dataset of 264 sessions (1.6 h) from 13 subjects with wearable sensors, RGB-D video and a 3D scan of the room. AnchorPoser places the body 7.6 cm from the reference on W2V, against 11.6 cm for the best baseline, and processes each 30 Hz tick in 27.5 ms. It has the lowest placement and body-floor contact error on W2V and three public datasets with simulated anchors, and the lowest pose error in most cases. Its avatar matches the person in the real camera as closely as a render of the reference does. As the avatar shows none of the wearer's appearance, such video could support home rehabilitation and elder care.

---


### 46. [Surrogate Choice Shapes Black-Box Optimization Benchmarking Conclusions: An Industrial Case Study](https://arxiv.org/abs/2612.15966)

**<font color=#1a73e8>作者：</font>** Huanran Li, Zeinab Sadeghipour, Majid Laali 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Surrogate-based benchmarking replaces expensive function evaluations in black-box optimization (BBO) with a cheap regression model fit to logged data. But conclusions drawn on the surrogate are useful only if they transfer to the objective it replaces. Using 585 datasets from industrial Ads-ranking tuning campaigns, we fit nine surrogate models and compare Bayesian Optimization (BO) against Random Search (RS) on the induced objectives, treating the well-documented BO advantage under direct evaluation as a diagnostic anchor for surrogate reliability. Predictive and ranking fidelity prove dissociable: tree-based surrogates generalize best under cross-validation, yet recover the anchor ordering less reliably than linear surrogates, whose smooth landscapes match the assumptions of BO's internal Gaussian Process (GP). Cross-validated accuracy is therefore not sufficient to certify a surrogate benchmark, and with fewer than 30 samples no surrogate class we evaluate recovers the anchor consistently. Code and data are available at this https URL.

---


### 47. [MEMO: Memory-Guided Error Momentum for Prompt Optimization in Long-Context Reasoning](https://arxiv.org/abs/2612.15968)

**<font color=#1a73e8>作者：</font>** Hang Li, Yichi Zhang, Chenyang Zhu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> While automatic prompt optimization (APO) provides a powerful framework for test-time learning, extending it to long-context reasoning (LCR) introduces new optimization challenges. The substantially increased context length makes joint reflection over large batches impractical, forcing existing approaches to rely on single-example updates that can introduce substantial optimization noise. To address this challenge, we propose MEMO (Memory-Guided Error Momentum), a framework that accumulates textual feedback from individual reflections through an error-frequency memory unit. MEMO aggregates error signals across iterations and incorporates them into subsequent reflections as prior knowledge, enabling single-example reflections to capture recurring error patterns without jointly processing multiple long-context samples. In addition, MEMO tracks error frequencies and suppresses stochastic noise by triggering prompt updates only when recurring errors exceed a predefined frequency threshold. Together, these designs resemble momentum in gradient-based optimization by leveraging accumulated historical signals to suppress sample-specific noise, enabling more effective and context-efficient optimization. Experiments on the LCR benchmark Oolong demonstrate that MEMO consistently outperforms existing APO methods across different backbone models, yielding average improvements ranging from 1% to 4%. Ablation studies and case analyses further validate the effectiveness of MEMO key components.

---


### 48. [Optimal Crystal Flow for Fast and Reliable Crystal Generation](https://arxiv.org/abs/2612.15987)

**<font color=#1a73e8>作者：</font>** Seunghoon Yi, Youngwoo Cho, Jaehoon Hahm 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> De novo crystal generation aims to discover novel materials by exploring the vast combinatorial space of atomic species and lattice geometries. While recent models based on diffusion and flow matching have shown strong generative capabilities, they often require a large number of sampling steps. More importantly, they struggle to generate reliable structures in out-of-distribution regimes, especially for systems larger than those seen during training. To address these limitations, we introduce Optimal Crystal Flow (OCFlow), a flow matching framework that shortens conditional coordinate displacements by resolving intra-sample ambiguity within each crystal. Experiments on the MP-20 and MPTS-52 benchmarks show that OCFlow is superior to or competitive with state-of-the-art baselines in sample validity and stability, with particularly strong performance on larger out-of-distribution systems while remaining effective with as few as ten network function evaluations. Together, these results show that per-structure optimal couplings provide both efficient sampling and robust generalization in crystal generation.

---


### 49. [Record Grouping and Reconstruction from Repeated Private Aggregates](https://arxiv.org/abs/2612.15990)

**<font color=#1a73e8>作者：</font>** Chenyue Zhang, Andrew Campbell, Anna Scaglione 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Private aggregate releases with the same record-level differential privacy guarantee and the same distribution of their average can still permit different reconstruction accuracy when the same records are grouped differently across rounds. We show that this difference arises only when the other records are unknown: records shared across rounds make the uncertainty structured rather than independent. At the same total guarantee, repeating one aggregate adds no information; what matters is whether changing participation reveals the unknown records. We characterize when averaging all releases is the best unbiased linear estimate, namely when rounds have equal total reuse, and we compare repeated releases with a one-time private mean, showing that records present in every round do not average out. We further show that rounds without the target can improve reconstruction despite its stronger guarantee. Learned attacks on bounded data show the same orderings.

---


### 50. [Looking Outside the Box: Leveraging Context for Generative Super-Resolution](https://arxiv.org/abs/2612.15991)

**<font color=#1a73e8>作者：</font>** Asvin Kumar Venkataramanan, Abhiram Gnanasambandam, Abhinau K. Venkataramanan 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Modern smartphone cameras achieve wide zoom ranges by combining optical and digital zoom. In digital zoom, the region of interest (ROI) is cropped from the sensor-captured frame and processed through an image signal processing (ISP) pipeline to upsample it to the desired resolution. State-of-the-art super-resolution (SR) algorithms take the low-quality (LQ) output of this pipeline as input. However, the lack of access to the discarded pixels outside the ROI causes these algorithms to miss rich surrounding context that could guide reconstruction. To address this limitation, we propose a novel image SR pipeline --- Looking Outside the Box (LOB-SR) --- that co-designs the capture-time ISP and the post-processing algorithm to leverage the surrounding context. At capture time, our system preserves surrounding context. To jointly process the cropped LQ image and its surrounding context, we introduce LOB-Gen, a generative super-resolution method built on a custom multi-stream Diffusion Transformer (DiT) backbone and smart fractional positional IDs (SmartRoPE). LOB-Gen effectively utilizes the surrounding semantic and structural signals from the context. Through extensive synthetic experiments, we demonstrate the effectiveness of LOB-SR, showing marked improvements in no-reference metrics (MUSIQ, MANIQA, and CLIPIQA) alongside significant qualitative enhancements on real smartphone captures.

---


> [!TIP]
> 当前位于：**1-50**（第 1/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：**1-50** | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-262](./part-06.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
