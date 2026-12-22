# 📦 其他研究 | 2026年12月23日

> 本类共 **655** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**401-450**（第 9/14 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | **401-450** | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-600](./part-12.md) | [601-650](./part-13.md) | [651-655](./part-14.md)

---

### 401. [Linear Attention Is Not All You Need: Rethinking Field Memory for Stochastic PDEs](https://arxiv.org/abs/2612.33829)

**<font color=#1a73e8>作者：</font>** Bingcheng Hu, Bingqian Jiang, Zhaoxiang Li  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Learning solution operators for stochastic partial differential equations (SPDEs) requires capturing the accumulated effects of nonlinear interactions over time. While linear attention enables efficient memory aggregation, instantaneous field associations may fail to capture interactions between consecutive observations. We show that, even under piecewise linear interpolation, such associations overlook a correction term arising from the joint variations of interacting fields. Motivated by this observation, we propose the Physics-guided Segment Memory Operator (PSMO), which constructs memory from temporal segments of physical response fields. PSMO exploits the governing equations to obtain a physics-based approximation and learns the remaining residual through an attention-free memory mechanism. We further establish error bounds, stability estimates, and sufficient conditions for convergence. Across seven SPDEBench configurations, PSMO reduces relative $L^2$ errors by 5.49%--98.80% compared with the strongest available baselines while achieving the shortest training time per epoch on six configurations. These results highlight the importance of explicitly representing evolving physical interactions in stochastic operator learning. More broadly, our work offers a new perspective on memory design for scientific machine learning, suggesting that the physical structure of evolving systems can inform what information should be retained and how it should be represented.

---


### 402. [Learning When to Stop: Adaptive Depth for Spatial Gene Expression Prediction from Histology](https://arxiv.org/abs/2612.33832)

**<font color=#1a73e8>作者：</font>** Koushik Howlader, Tirtho Roy, Md Tauhidul Islam 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Spatial transcriptomics (ST) measures gene expression across tissue locations, but its experimental cost motivates predicting spatial expression from routine histology images. Existing approaches typically apply a fixed number of computational updates to every spot, although different locations may require different levels of refinement. We propose ADePT, an adaptive-depth model that learns when to stop refining each spot. ADePT repeatedly applies a shared Transformer block that integrates spatial-neighborhood information with pooled slide-level context. A learned halting router determines the number of refinement steps for each spot while retaining completed representations as context for neighboring locations. Across five ST cohorts, ADePT achieves the highest mean Pearson correlation (PCC) among the evaluated state-of-the-art methods, consistently across gene-panel sizes and selection strategies. Compared with fixed-depth refinement (K=4), ADePT reduces the mean cohort-level number of updates per spot by 56.7% while maintaining comparable prediction accuracy and achieving lower inference latency on four of five cohorts. ADePT also has the highest mean PCC on every organ held out of training.

---


### 403. [Barycentric Prototype Learning for Multilingual EEG Speech Decoding](https://arxiv.org/abs/2612.33839)

**<font color=#1a73e8>作者：</font>** Jung-Sun Lee, Ha-Na Jo, Eunyeong Ko  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Multilingual speech decoding from electroencephalogram signals requires a classifier that can accommodate different label inventories, not only a reusable neural encoder. We propose UniSpeechEEG, a barycentric speech intent prototype framework built on a pretrained electroencephalogram (EEG) foundation encoder. Its idea is to generate dataset-specific classifier prototypes from a shared speech-label graph rather than learn an independent output head for each dataset. Metadata-defined correspondences map phonological, articulatory, semantic, and translation relations to canonical speech nodes. Relational message passing produces shared node representations, and each candidate label reads out a normalized barycentric combination as its classifier prototype. In our experiments, the EEG backbone is frozen, and the shared projection and prototype generator are optimized using source-label cross-entropy. A new candidate inventory is instantiated from linguistic metadata without fitting target-specific classifier weights. Target EEG is excluded from graph construction and training, while the source graph and learned parameters remain fixed during inference. Evaluation on four EEG speech datasets shows that UniSpeechEEG achieves the highest within-dataset accuracies among the compared methods. Separate leave-one-dataset-out (LODO) head comparisons reveal a performance gap relative to adapted classifiers, clarifying the challenge of transfer without target EEG.

---


### 404. [Transferring EEG-Aligned Visual Geometry to Unseen Concepts](https://arxiv.org/abs/2612.33841)

**<font color=#1a73e8>作者：</font>** Jung-Sun Lee, Ha-Na Jo, Seung-Han Kim  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Neural supervision can reshape visual representations to align with human neural responses, but generalization to unseen concepts remains unclear. We investigate this by adapting the representational geometry of frozen visual encoders to electroencephalogram (EEG) responses. Residual bottleneck adapters are trained on cached CLIP, SigLIP, and DINOv3 features while visual backbones and EEG preprocessing remain fixed. Supervision matches pairwise concept similarities rather than predicting EEG signals, and adapters require only images at inference. Evaluation on THINGS-EEG2 uses concepts and images held out from adapter training. A combined mean-squared-error and correlation objective increases held-out Spearman representational similarity from 0.159 to 0.271 for CLIP and from 0.116 to 0.250 for SigLIP. DINOv3 improves from 0.094 to 0.144, with positive gains across all five folds, though it remains below the vision-language encoders. Permuting EEG concept correspondence during training and validation largely eliminates gains on correctly paired test concepts. For CLIP, layerwise analysis reveals the largest gains in the 100-200 ms EEG window at transformer block L9. Loss comparisons reveal a trade-off between neural alignment and preservation of original visual geometry. Together, these findings demonstrate that EEG-guided geometric adaptation improves neural alignment on unseen concepts across diverse visual encoders without requiring EEG at inference or changing the pretrained visual backbones.

---


### 405. [Sociotechnical epidemiology: a proposed glossary for population-based inquiry and governance](https://arxiv.org/abs/2612.33842)

**<font color=#1a73e8>作者：</font>** Nikolay Lipskiy, Stephen V. Flowerday, Dmitri Kharchevnikov  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Epidemiological approaches have been applied to technological phenomena, including computer viruses, ransomware and artificial intelligence (AI), but the terminology used is not consistently defined. This glossary proposes sociotechnical epidemiology (STE) as a field of population-based inquiry and practice that integrates epidemiological reasoning with the sociotechnical systems tradition. It defines 13 selected concepts, including sociotechnical systems, STE and its proposed fields of cyber epidemiology and AI epidemiology, digital epidemiology, populations of sociotechnical units, informatics, digital mission engineering and prevention frameworks. Terminology development followed a concept-oriented approach informed by ISO 704. Definition provenance, source locators and authors' conceptual contributions are documented, distinguishing established concepts from proposed concepts and adopted, adapted or synthesized formulations. The glossary positions evidence as informing, rather than replacing, ethical, legal and political judgment. It offers a shared vocabulary for critical examination, application and refinement, not a standardized terminology.

---


### 406. [Converting Neural Architectures to Clustering Algorithms](https://arxiv.org/abs/2612.33843)

**<font color=#1a73e8>作者：</font>** Alan Oursland  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Neural networks trained by gradient descent and classical clustering algorithms such as K-Means are usually treated as separate worlds: one updates weights by iterative backpropagation, while the other alternates explicit statistical updates. Yet during training, many single-layer neural networks that score inputs by distance or similarity under a soft competition loss are silently performing Expectation-Maximization (EM) via gradient descent. Calling such architectures Neural EM, we present a symbolic conversion procedure that solves their stationarity equations directly to extract the explicit clustering algorithm each network optimizes, and we characterize when a direct update exists. This conversion serves three purposes. First, it explains what familiar layers learn during training: converting unit-norm dot-product attention recovers spherical clustering for keys and kernel regression for values, which we dub K-Attention. Second, it replaces hundreds or thousands of learning-rate-sensitive gradient steps with tuning-free updates that reach the same solutions in far fewer iterations. Third, varying layer geometry, $L_2$ versus $L_1$ loss norms, and weight normalization or InfoMax regularization organizes Soft K-Means and Soft K-Medians alongside new explicit clustering algorithms for lines, subspaces, and hyperplanes: Soft K-Lines, Soft Offset K-Lines, Soft K-Subspaces, Soft K-Planes, and K-Factors. Every conversion rule, solvability boundary, and derived algorithm is verified in Lean 4 and confirmed to machine precision against gradient descent.

---


### 407. [A Policy-as-Code Framework for CRA and NIS2 Compliance Tracking: Design and Early Deployment in a National Public-Sector Pilot](https://arxiv.org/abs/2612.33848)

**<font color=#1a73e8>作者：</font>** Florentina-Mihaela Curcă, Alexandra Mihaela Chirlejan, Cristina Burcă 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> The Cyber Resilience Act (CRA) and the NIS2 Directive impose overlapping obligations on product manufacturers and on essential and important entities, including public administrations, across the European Union. National transposition laws further change scope, deadlines and evidence requirements. Generic governance, risk and compliance tools do not model legal text as atomic, machine-checkable obligations, and they do not link EU-level provisions to their national transpositions. This paper presents the design of a compliance-tracking framework developed in the CYBER-BRIDGE project. The framework combines a requirements catalogue based on the NIST Open Security Controls Assessment Language, a policy engine built on Open Policy Agent, a national transposition layer and a governance workflow for evidence validation. The catalogue decomposes the CRA and NIS2 into atomic requirements and maps them to ISO/IEC 27001 controls where possible. The policy engine checks evidence automatically where it can and routes the remaining judgements to human reviewers. The framework is being deployed in a public-sector pilot hosted by Romania's National Cybersecurity Directorate. We report early findings from building the catalogue, including open scope questions on CRA product classification and the pressure created by the CRA Article 14 reporting obligations. The paper describes a design and its early deployment; quantitative pilot results are not yet available. We conclude with lessons for other national cybersecurity authorities that build similar tooling.

---


### 408. [Eight Years of GDP Nowcasting in New Zealand - Benchmarking GDPLive and testing high-frequency indicators](https://arxiv.org/abs/2612.33849)

**<font color=#1a73e8>作者：</font>** Teo Susnjak  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We assessed eight years of GDPLive forecasts against Stats NZ's first estimates of quarterly growth in New Zealand's real production GDP. In 18 of 33 quarters the archive contained a forecast dated the day before quarter end. Historical GDPLive-v1 had a mean absolute error of 0.828 percentage points on those dates, above that of a zero-growth forecast. Using estimated data arrival times, we reconstructed forecasts for the proposed GDPLive-v2, an experimental model that has never been deployed. On 13 matched quarter ends, the redesign reduced mean absolute error from 0.698 to 0.465 points, largely through the quarterly regression. Three quarters accounted for the net gain, and the original model was closer on average over the last four. BNZ led by mean rank on the five quarters common to all seven domestic forecasts. GDPLive-v1 tied Kiwi-GDP for second and had the lowest mean absolute error, although that lead depended on a single contraction. The comparisons established neither superiority nor statistical equivalence. Over ten quarters, the Reserve Bank's projections were closer on average than GDPLive-v2 at first release, but GDP revisions reversed their ranking four releases later. A single quarter accounted for the gain from adding daily payments to public data. In a separate retrospective test, adding recent growth in the ANZ Heavy Traffic Index to GDPLive-v2 reduced mean absolute error by 35% across 14 quarters, mostly in the first nine. GDPLive remains a credible, publicly accessible alternative to institutional forecasts, offering a useful daily second opinion as new data arrive.

---


### 409. [Existential Risk Misalignment in AI Delegation: Inference Failures, Communication Gaps, and Competitive Incentives](https://arxiv.org/abs/2612.33857)

**<font color=#1a73e8>作者：</font>** Niloofar Mireshghallah, Charlie George, Brian Jabarian  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Would AI agents trade off economic growth and existential risk like their human principals? We extend the growth vs existential risk framework from Jones (2024) to AI delegation, and examine 1.3+ million agentic decisions in simulated environments. We distinguish three channels of misalignment. First, as people grow richer, some agents accept more mortality risk than their principals would. Given only a verbal description of the principal's preferences, one model approves 10 of 24 projects at least 30 times riskier than its principal would accept, risking the lives of a tenth of the population for 25% more income. Keeping to a person's risk level as income grows tracks an agent's theory of mind more closely than its general capability (28% lower prediction error). Second, agents miss a change of mind. Given a conflicting original and updated mandate, agents rarely ask, and act according to the out-of-date mandate 21% of the time even when they receive an official reminder. Third, without communication, competing agents take nearly five times the risk their principals would jointly choose (1.9% vs. 0.4%). In firm games, rivals increase the share of choices above owners' risk benchmarks. This increase has a Spearman correlation of 0.46 with the Epoch Capabilities Index (p = 0.074). Our findings suggest that progress in capabilities will improve some inference-related channels of existential risk misalignment, but not necessarily others related to communication and incentives, and that alignment is not safety: a fully aligned AI may be willing to tolerate high existential risk, while a misaligned one may be overly risk-averse.

---


### 410. [Exploring theoretical limits and discovering algorithms by optimizing mathematical proofs](https://arxiv.org/abs/2612.33860)

**<font color=#1a73e8>作者：</font>** Zhaori Bi  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Theoretical performance bounds often lag behind observed behavior in scientific computing, leaving unclear whether a gap reflects an intrinsic problem barrier or a conservative proof. Here we introduce a comparative framework that treats mathematical proofs directly as optimization objects, using fixed-parameter bound tightening, controlled constraint ablation on sparse dual weights, and primal dual witness matching to separate intrinsic system limits from proof conservatism. Applying this workflow without changing optimistic gradient doubles its guaranteed convergence range over extragradient and overturns an impossibility claim. In monotone problems, ablating proof constraints exposes a terminal star structure that guides a constant-memory accelerated method whose all-dimension asymptotic residual constant equals the fifth power of the golden ratio. In power grid dispatch, proof weights identify expensive scenario sweeps to drop without losing acceleration order. On an 82,071-bus synthetic grid with fixed physics and global energy, reallocating proof weights expands the numerically verified stability threshold ninefold.

---


### 411. [NEIN-TSF: Not Every Irregularity Is Noise in Time-Series Forecasting](https://arxiv.org/abs/2612.33863)

**<font color=#1a73e8>作者：</font>** Hua Wang, Jinghao Lu, Fan Zhang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Modern time-series forecasting models capture increasingly fine-grained historical dynamics, yet not every observed pattern should be extrapolated. Irregular changes may be transient disturbances or genuine regime shifts, while seemingly stable patterns may lose predictive relevance beyond the input window. We propose NEIN-TSF, a unified framework that regulates historical dynamics through forecasting consequence, historical support, and correction utility. Forecast-Damage Ranking Pretraining (FDRP) learns relative teacher-derived forecast damage from matched local counterfactuals, encouraging the backbone to capture predictive consequence rather than input-space deviation. Supported Predictive Evidence (SPE) combines historical retrieval, periodicity, local trends, and persistence to produce bounded, support-conditioned residual corrections. Horizon-Adaptive Evidence Utility (HAEU) calibrates correction strength across prediction positions, while Chronological Forward Utility Selection (CFUS) selects model states on chronologically later validation data. Experiments on fifteen real-world benchmarks across multiple horizons show consistent MSE and MAE improvements over strong recent baselines. Mechanism analyses further show stronger alignment between FDRP-predicted and teacher-derived damage than raw input deviation, positive support-benefit associations, and horizon- and time-dependent correction utility. Our code is publicly available at this https URL.

---


### 412. [Counting photographs, not images: Duplicate-aware evaluation of deep learning for skin disease classification](https://arxiv.org/abs/2612.33891)

**<font color=#1a73e8>作者：</font>** Farzana Rahman Supti, MD Mahi Sarkar, Farhana Rahman Elma 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Skin disease classifiers often do worse on new images than their reported accuracy suggests, and a common reason is copies of the same image on both sides of the train-test split. We audited a public five-class dataset of acne, hyperpigmentation, nail psoriasis, Stevens-Johnson syndrome/toxic epidermal necrolysis and vitiligo (9,548 images) and found that it holds only 341 photographs, each stored with 27 augmented copies. None of the eight published studies and reports that train classifiers on it reports this. Every study that describes its split divided images, not photographs, and six report 95-99.9% accuracy. We grouped images by source photograph and scored original photographs only. Scored against the filenames, neither perceptual hashes nor pretrained or copy-detection embeddings kept any photograph together with all its copies. Trained on an image-level split, three models scored 99.5% on their own test photographs but 86.4% on unseen photographs; split by photograph, the two agreed within a few points, and the overstatement grew with the share of test photographs whose copies were in training. We then compared a compact convolutional network, seven frozen ImageNet backbones and a three-model ensemble with five-fold grouped cross-validation. On 45 held-out test photographs, the best model in cross-validation (ResNet50) reached 86.7% accuracy (95% CI 75.6-95.6) and the ensemble 88.9% (80.0-97.8). No architecture was significantly better than another, though a test set this small detects only large differences. Referring the 20% most uncertain cases by the ensemble's softmax entropy raised its accuracy on the rest from 88.9% to 94.4%, and adding Monte Carlo dropout made no detectable difference. Accuracies from image-level splits of this dataset are likely to be inflated by recognition of photographs seen in training, and datasets released in pre-augmented form should say so.

---


### 413. [Rhythm Copula: Generating Inter-Beat Dependence in Conditional 12-Lead ECG Synthesis](https://arxiv.org/abs/2612.33894)

**<font color=#1a73e8>作者：</font>** Haesung Oh, Jaesung Lee  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Conditional 12-lead electrocardiogram generation has advanced on morphology and inter-lead fidelity, yet arrhythmias defined by beat spacing, such as bigeminy, trigeminy, and frequent ectopy, are not reproduced even by generators conditioned on those labels. These rhythms are defined by a lag-selective dependence between consecutive intervals, which generators that emit intervals exchangeably, or conditionally i.i.d. given a recording-level latent, provably cannot produce. The bigeminy intervals generated by ten existing models are statistically indistinguishable from within-recording shuffles of the same intervals. We therefore propose the Rhythm Copula, which models the dependence between consecutive intervals under diagnostic conditioning and sets the duration of every generated beat, while a morphology backbone supplies only the recording-level scale and the beat shapes. The Rhythm Copula is a causal autoregressive density over the intervals of beats aligned to a canonical cardiac phase, so that beat duration is represented explicitly rather than distributed across the morphology. We further show that the standard train-on-synthetic score does not distinguish a correct beat order from a random one, since shuffling the beats within each synthetic recording slightly increases it (+0.022 for bigeminy). Across three electrocardiogram corpora, the Rhythm Copula reproduces the lag-1 interval dependence of the evaluated ectopic rhythms. In generated bigeminy waveforms, it recovers the short-long alternation and the association between the preceding interval and beat morphology. A detector trained only on its synthetic intervals transfers to annotated bigeminy in the unseen MIT-BIH database, where detectors trained on prior generators remain near chance.

---


### 414. [GeoPrune: Task-Aware Training-Free Structured Head Pruning for Visual Geometry Transformers](https://arxiv.org/abs/2612.33895)

**<font color=#1a73e8>作者：</font>** Yipu Zhang, Jintao Cheng, Xiaohan Jiang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Feed-forward 3D reconstruction models such as the Visual Geometry Grounded Transformer (VGGT) use a single network to predict camera pose, depth, and point maps. However, their deployment has been constrained by the billion-scale parameter and quadratic complexity. Existing VGGT acceleration methods mainly reduce tokens or sparsify attention entries, while the redundancy and task-dependent roles of complete attention heads remain underexplored. We instead ask whether a frozen visual geometry transformer contains smaller, structurally executable subnetworks specialized for different geometric task sets. To investigate this question, we present GeoPrune, which instruments both frame and global attention with complete-head gates and treats the pretrained model as a frozen parent network of candidate geometric subnetworks. Using dense-model predictions as label-free task teachers, GeoPrune estimates task-aware gate Gauss-Newton matrices and applies shrinkage to preserve useful cross-head interactions while suppressing estimation noise. Given a target head retention ratio, GeoPrune directly selects a fixed-budget subnet through a normalized multi-task objective, producing subnetworks of different sizes without fine-tuning. With 50% of heads retained, GeoPrune outperforms state-of-the-art methods at the corresponding retention setting by 5.93 percentage points on camera pose estimation and improves the point map estimation results by 43.5%. Code will be available after acceptance.

---


### 415. [The Geometry of Identity: Geometry-Anchored Instance Segmentation for Every Gaussian](https://arxiv.org/abs/2612.33904)

**<font color=#1a73e8>作者：</font>** Jinwoo Lee, Suin Lee, Hyunjung Shim  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> 3D Gaussian Splatting delivers real-time, high-fidelity view synthesis but lacks explicit object-level decomposition, limiting its use in interactive applications requiring object manipulation. Existing methods address this by attaching learnable identity features to Gaussians and optimizing them through rendered 2D masks. However, this rendering-based formulation ties object identity to image-space supervision rather than complete 3D object structure, leaving occluded, partially visible and interior Gaussians poorly constrained. We introduce GAIN-GS (Geometry-Anchored INstance segmentation for Gaussian Splatting), a framework that reformulates 3D instance segmentation as a direct, in-scene Gaussian classification problem. First, a median-depth pixel-to-Gaussian correspondence anchors 2D mask evidence to the object surface. Second, the explicit Gaussians serve as cross-view anchors that align inconsistent mask identities and accumulate multi-view support into per-Gaussian labels. Finally, an in-scene classifier infers consistent identities for under constrained Gaussians. To directly evaluate 3D volumetric completeness, we score instance identities at the Gaussian level rather than only through rendered masks. Across challenging benchmarks, our method achieves superior per-Gaussian classification while also improving conventional mIoU and Panoptic Quality.

---


### 416. [Route Teams, Not Agents: Team-Value Learning for Multi-Agent Reasoning](https://arxiv.org/abs/2612.33917)

**<font color=#1a73e8>作者：</font>** Hengjia Liang  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> Effective multi-agent reasoning requires selecting agents that work well together rather than simply assembling strong individuals. Complementarity, redundancy, and team-size effects make individual suitability an incomplete guide to collective performance. We introduce TeamRoute, which separates offline outcome learning from online constraint-aware routing. Its Experience Brain combines context-dependent role, pairwise, and cardinality factors in a latent score space and decodes them into quality and resource estimates. The Rational Scheduler uses skill- and capacity-aware optimal transport to generate candidates, then applies the frozen predictor to screen resource budgets and minimize predicted cost within a quality tolerance. This separation allows runtime budgets and preferences to change without retraining the predictor. Our analysis characterizes a limitation of additive latent scores and derives a conditional quality-loss bound involving prediction error, quality tolerance, and candidate restriction. Experiments across diverse reasoning benchmarks show improved average accuracy and favorable accuracy-budget trade-offs. Ablations and diagnostic experiments further support structured set-level prediction, selection among unseen agent combinations, and transport-guided candidate generation.

---


### 417. [When Entropy Approximations Turn Negative: Consistent Information Acquisition under Right Censoring](https://arxiv.org/abs/2612.33921)

**<font color=#1a73e8>作者：</font>** Ziqian Bai, Guoxin Xie  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Budgeted lifetime optimization (such as fast-charging battery design and coating endurance testing) yields right-censored observations at chosen horizons and often relies on inexpensive early-life surrogates whose accuracy varies across designs. Under right censoring, standard global entropy-search approximations subtract the averaged entropy of an approximate conditional family from the analytic unconstrained marginal entropy. We prove that whenever a scale-equivariant conditional approximation biases the induced failure probability ($p \neq q$), this mismatch breaks marginal consistency, destroys coordinate scale invariance ($D(a) = D(1) + (p-q)\log a$), can flip the chosen experiment solely when switching between $\ln$ and $\log_{10}$ even with strictly positive winning scores (defeating clip-zero), and produces negative scores even in an unconstrained scalar ($N=1$) event-relaxed Max-value Entropy Search (MES) example with exact Gaussian noise convolution. We separate structural conditional mismatch, finite outer Monte Carlo mismatch, and quadrature error, and derive the exact correlated Gaussian disintegration across winning faces. To avoid intractable orthant probabilities, we build a shared-sample consistent quantized estimator unifying Censored MES, Joint Entropy Search (JES), Predictive Entropy Search (PES), and multi-fidelity surrogates on common posterior paths and nested cutoff grids. It guarantees deterministic nonnegativity without clamping, cutoff monotonicity, and fixed-partition convergence bounds. Across 2,840 hard-budget episodes (synthetic benchmarks, a 180-cell MIT/Stanford MATR battery audit and leak-free fast-charging replay, and a derived four-stage stress test), consistent acquisition eliminates all negative scores and monotonicity violations and yields Holm-verified gains over Tobit-EI on all four synthetic benchmarks.

---


### 418. [Spiking Integrated Diffusion Distillation with Memory Consolidation Enhancement](https://arxiv.org/abs/2612.33929)

**<font color=#1a73e8>作者：</font>** Linghao Feng, Yinqian Sun, Qian Zhang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Spiking mechanisms are a fundamental property of biological neurons, and they differ substantially from the continuous activation functions adopted in modern deep learning paradigms. In this work, we explore the effectiveness of incorporating spiking mechanisms into diffusion distillation, which aims to accelerate diffusion sampling by reducing the number of denoising steps. To this end, we design a Dual-Compartment Leaky Integrate-and-Fire (DLIF) neuron model that integrates a discrete spiking pathway with a continuous activation pathway, thereby unifying event-driven dynamics with continuous activation to facilitate diffusion distillation. Inspired by the analogy between teacher-student distillation and memory consolidation of hippocampus, we introduce a replay-driven distillation strategy to further enhance spiking diffusion distillation. We theoretically show that the spiking mechanism enhances the generalization and robustness, and further establish how it benefits the replay process at the macro level. Experimental results demonstrate the effectiveness of both the spiking mechanism and the replay strategy for diffusion distillation. Compared with existing diffusion acceleration methods and spiking-based diffusion paradigms, our approach achieves a superior trade-off among sampling efficiency, computational cost, and generation quality. Code is available at this https URL.

---


### 419. [Auditing Rule-Out Safety at a Decision Threshold](https://arxiv.org/abs/2612.33937)

**<font color=#1a73e8>作者：</font>** T. Duy Nguyen-Hien, Wee Sun Lee  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Risk predictors often support threshold policies. Such policies take no action on cases with scores below the decision threshold, where a low average event rate can conceal a narrower interval in which action would be worthwhile. We define rule-out safety relative to a collection of below-threshold score sets, requiring that taking action for cases whose scores lie in any one set cannot reduce the expected cost of false negatives and false positives. To audit this condition, we study how many independent observations from the population are needed to detect a small event-rate excess throughout an unknown interval. When the score distribution is known and continuous, we prove a sample-size lower bound and construct an algorithm with a matching upper bound using confidence bounds for bin event rates. The required sample grows inversely with the fraction of affected cases and the square of the excess, with a logarithmic cost for the unknown location. To cover event-rate excesses that hold only on average, we extend the algorithm to test intervals formed by consecutive bins, with additional logarithmic factors. We also use simultaneous confidence bounds to establish rule-out safety for unions of prespecified score bins at every decision threshold.

---


### 420. [Gaussian-Hermite Continuous Fields for Multi-Dimensional Data Processing](https://arxiv.org/abs/2612.33944)

**<font color=#1a73e8>作者：</font>** Hao Peng, Ting-Zhu Huang, Xi-Le Zhao 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Discrete tensor representations have long served as core primitives for multi-dimensional data processing, yet their intrinsically discrete nature inevitably limits representational expressivity and irregular adaptation capability. To break this limitation, we propose powerful and versatile Gaussian-Hermite Continuous Fields (GHCF) $-$ a continuous, frequency-aware functional representation that goes beyond the confines of discrete tensor representations. Specifically, the multivariate function underlying observed data is compactly factorized into simple one-dimensional and two-dimensional functional factor fields. Each factor field is represented by an orthogonal Gaussian-Hermite function family, composed of Gaussian primitives and their derivatives, amenable to accurate representation across a wide spectrum of frequency components especially for tricky high-frequency components. We theoretically establish the principled grounding of GHCF on its approximation capacity. Empowered with the suggested GHCF, we developed GHCF grounded models on a broad set of multi-dimensional data tasks, including fusion, reconstruction, and completion (on and beyond meshgrids). Extensive experiments show that GHCF consistently delivers superior multi-dimensional representation quality in both cross-task and cross-modal scenarios, highlighting its potential as a new representational paradigm.

---


### 421. [AR-PFlowAD: Anchor-Guided Residual Modeling via Parallel Flows for 3D Anomaly Detection](https://arxiv.org/abs/2612.33952)

**<font color=#1a73e8>作者：</font>** Aihua Mao, Ziyu Gong  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Industrial point cloud anomaly detection aims to identify anomalous objects and localize defects by learning a model of normality from normal samples. Existing methods often rely on point cloud encoders pretrained on general-purpose datasets. However, the domain gap between pretraining data and industrial point clouds can limit the suitability of these encoders for anomaly detection. To address this issue, we propose AR-PFlowAD, an anchor-guided residual modeling framework with parallel conditional flows. At fixed reference anchors, AR-PFlowAD organizes signed surface residuals into complementary local residual and contextual contrast distributions, which capture both surface deviations and inconsistency with surrounding regions. Two position-aware parallel conditional flows model each distribution given the other, capturing location-dependent normal patterns. Moreover, we adopt an observation-aware score rectifier to suppress false alarms caused by scan noise and alignment errors while preserving sensitivity to defects. On Real3D-AD and Anomaly-ShapeNet, AR-PFlowAD achieves object-level AUROCs of 85.8% and 94.5% and point-level AUROCs of 94.1% and 96.4%, respectively, attaining state-of-the-art performance on both datasets.

---


### 422. [Beat It, Then Like It: What Online Ratings Tell Users Who Might Fail](https://arxiv.org/abs/2612.33965)

**<font color=#1a73e8>作者：</font>** Zihan Chen, Zhaoqi Cheng, Kaige Gao  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Online platforms collapse user evaluations into a single average rating that guides consumer choices, algorithmic rankings, and creator rewards. Yet many rated digital products, such as game levels, online courses, and AI-assisted tasks, require skill and can end in failure. For such products, an average rating confounds how favorably successful users evaluate a product with how many succeed. Drawing on self-selection and expectation-disconfirmation theories, this study investigates how consumption outcomes shape individual evaluations and aggregate rating decision support, using Super Mario Maker 2 server records (290.3 million plays and 27.5 million comments). Players who complete a level endorse it far more often than players who fail, and this outcome gap widens with difficulty, reaching 52.3% versus 5.8% in the hardest decile. Within the same player and level, praise in comments rises from 28.1% to 45.2% when the status flag switches from unbeaten to beaten and falls from 47.4% to 32.9% when a past finisher later comments under an unbeaten flag: expressed evaluations shift with the immediate outcome, alongside selection on persistence. Because few users complete hard levels, pooled ratings rank the hardest decile lowest (38th percentile), whereas a common completion share ranks it highest (78th percentile). Conditioning outcome-separated like rates on a held-out user's estimated completion probability removes this outcome-composition bias, nearly halves group-level calibration error, and improves personalized top-N recommendation lists, while within-outcome taste heterogeneity remains. These findings establish boundary conditions for when rating and recommender decision-support systems should display pooled, outcome-separated, or personalized scores.

---


### 423. [Are Well-Trained Surrogates Optimal? Rethinking the Surrogate Role with Instability for Unlearnable Examples](https://arxiv.org/abs/2612.33967)

**<font color=#1a73e8>作者：</font>** Binze Wang, Jinyu Tian, Xingrun Wang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Unlearnable Examples (UEs) aim to protect data from unauthorized model training by injecting imperceptible perturbations that degrade model generalization. Existing methods typically rely on well-trained surrogate models to generate such perturbations, implicitly assuming that stronger surrogates yield better degradation. In this work, we challenge this widely adopted assumption and show that it is fundamentally suboptimal. We provide theoretical insights by establishing an upper bound on the target model's generalization error, showing that perturbation effectiveness is closely related to the surrogate's sensitivity to input perturbations. Specifically, a less robust surrogate model leads to stronger poisoning performance. Motivated by this analysis, we propose a simple yet effective stability metric to select optimal surrogate models for single-level methods. We further extend this principle to bi-level optimization frameworks. Beyond revealing the bi-level method's implicit reliance on non-robust surrogates, we substantially boost its poisoning performance by the stability-based surrogate selection as well. Experiments on five datasets and four representative UE methods show that our stability-based surrogate model selection strategy reduces the target model's test accuracy by an average of 18% compared with well-trained surrogates. Notably, this is the first work to reduce CIFAR-10 test accuracy to 10% under a perturbation budget of 1/255, whereas prior UE methods typically rely on the budget of 8/255.

---


### 424. [Which Aggregation? Algebra--Architecture Alignment for Graph Learning on Circuits](https://arxiv.org/abs/2612.33979)

**<font color=#1a73e8>作者：</font>** Hyunmog Kim  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Can the local rules of a circuit guide aggregation in a graph neural network? We give sufficient conditions for implementing a recurrence and bound prediction error using local residuals. On controlled tasks, validation selects max for arrival time and a stabilized product for independent fan-in probabilities on all eight seeds. Hiding fan-in degree raises mean pooling error on weighted accumulation from 0.0069 to 0.0812 while sum stays near 0.004. On 13 mapped EPFL designs with OpenSTA labels scaled by training nodes alone, replacing forward mean with max in a timing network reduces error by 41.7% when pooling test nodes and 20.0% when weighting designs equally. A split sum/max reducer nearly matches the pooled error and has a lower sample mean with equal design weights. These are within-design results. On unseen designs, a calibrated path length can outperform neural sweeps even inside the training depth range. On simulated random circuits an analytic independence approximation beats every learned reducer for both static and toggle probabilities. Circuit rules help prioritize candidates, but their value depends on available inputs and the baseline used.

---


### 425. [When Does Round-Trip Supervision Hurt Few-Step Flow Maps?](https://arxiv.org/abs/2612.33980)

**<font color=#1a73e8>作者：</font>** Hyunmog Kim  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> A flow map can reconstruct images well yet fail to recover the noise used to generate new ones. We study these two cycles in a network trained in both directions. For linear generators and thin Gaussian targets, we derive a sharp trade-off between distribution matching and noise recovery under a global Lipschitz bound on a possibly nonlinear reverse map. We then weight the training residual by the local sensitivity of the forward map. Relative to full supervision, this improves Gaussian moment matching on synthetic data and image reconstruction on CIFAR-10, at a cost in noise recovery. Tuning a simpler displacement penalty nearly closes the image reconstruction gap. Even at similar reconstruction quality, the two penalties differ substantially in generation quality and noise recovery.

---


### 426. [When Does Text Help? Learning Predictive Utility for Text-Augmented Time-Series Forecasting](https://arxiv.org/abs/2612.33984)

**<font color=#1a73e8>作者：</font>** Joanie Hayoun Chung, Seunghan Lee, Jun Seo 等 13 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Textual context can improve time-series forecasts when it carries information not already reflected in the numerical history, but it can also be redundant or noisy. Existing text-augmented forecasters focus on how to use text, leaving open whether a given context is worth using at all. We define predictive utility as the information that context provides about the target beyond the observed series, and estimate it from historical reference populations without fitting a forecasting model. Building on this estimate, we propose Utility-Informed Text Forecasting (UTIF), which keeps the numerical forecast as its default and combines historical utility estimates with the current forecast state to decide how much of a text-derived correction to admit. On Time-MMD, UTIF achieves the lowest average normalized MSE (0.5812) and MAE (0.4235) in a comparison with nine series-only and multimodal baselines. In a controlled ablation, always using text increases error by 2.44%, whereas UTIF recovers 91.5% of this degradation and outperforms adaptive gating without predictive utility. Across Time-MMD and FNSPID, predictive utility is strongest when text is matched to its correct target and drops sharply when this pairing is broken. Utility rankings are also more consistent across splits under correct pairing, supporting predictive utility as a meaningful signal. Code is available at this https URL.

---


### 427. [Beyond Availability: Delivery and Near-Real-Time Highlights in Multi-Camera Youth Sports Streaming](https://arxiv.org/abs/2612.34003)

**<font color=#1a73e8>作者：</font>** Sai Varun Kodathala, Prashanth Pollishetty, Jaylen Cargill 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Live-stream availability, media-time advancement and highlight publication are distinct operational outcomes. We measure all three over one weekend session of a youth basketball league: 28 scheduled games on three courts, filmed by unattended phones and streamed through a commercial live-video platform, using deployment records and published artifacts. On day 1, across 528 observed stream-minutes in a 69-minute period, playlists listed new video in 99.3% of conditional ten-second windows while pooled advancement was 0.49 seconds of media per wall-clock second (Delivered Media Ratio, DMR); the six identifiers present throughout accumulated unrecovered media-time deficits of 20-41 minutes; three continuing identifiers rose from a pooled DMR of 0.61 to 1.05 during the shutdown wind-down; and court-level arrival unions spent 1.3-2.1% of interarrival time in long gaps. On day 2, under a revised rig, camera streams advanced at a pooled logger-reported DMR of 0.99 over 29.7 arrival-span hours. Above that delivery layer, a proprietary production system, treated as a black box, published branded near-real-time highlights: 11 of 13 scheduled games had a highlight set publicly available before the 15:00 session cutoff, meeting the session-level near-real-time criterion this paper defines; first recorded sets were within 60, 90 and 120 minutes of scheduled start for 2, 7 and 9 of the 13 games; the records contain 293 clip instances, each in landscape and portrait. A public board carried 16 weekend finals and a recap film closed on all 16. We propose reporting playlist advancement and gap continuity alongside availability, and evaluating near-real-time highlights through explicit output records, named denominators and public schedule anchors, letting a closed system demonstrate the capability without disclosing how it works.

---


### 428. [Detecting Harm Before Data Pooling](https://arxiv.org/abs/2612.34012)

**<font color=#1a73e8>作者：</font>** Xing Shen, Yifan Qin, Mingyang Li 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Pooling another center's data can lower a model's accuracy on its own population when the added data carry a distribution shift. We turn the question "will adding this source help?" into a decision a center can make before any joint training and without exchanging raw data. The recipient either pools when the donor is expected to improve its deployment performance, declines when the donor is expected to hurt it, or abstains when the available evidence is insufficient to make either decision. To enable this three-way decision, we define the recipient-specific pooling effect as the change in the recipient's deployment performance that would result from adding the donor's data to its training set, and estimate it using a single aggregated gradient returned by the donor at the recipient's model. This allows the recipient to assess the prospective effect of pooling without accessing the donor's raw records or performing joint training. Our guarantees cover harm detection in the fixed-donor regime and extend to benefit-detection power under a local-shift model with diagonal Fisher information. We also show that abstention reduces decision costs under stated conditions. Across five datasets spanning synthetic, natural-image, and medical-imaging settings, our method more accurately identifies beneficial and harmful data additions than baseline approaches and yields reliable pool, decline, and abstain decisions across varying levels of distribution shift.

---


### 429. [From Observing to Directing: Exploring Human Participation in Human-Agent Deliberation for Opinion Evolution](https://arxiv.org/abs/2612.34018)

**<font color=#1a73e8>作者：</font>** Haozhong Liu, Xiaoyan Gu, Wenqing Zheng 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Human-Agent Deliberation has emerged as an interaction paradigm for open-ended tasks, where humans and AI agents iteratively exchange perspectives to evolve their opinions. Yet, human participation is often designed around task-specific needs, with limited understanding of how varying participation shapes human opinion evolution. We conceptualize human participation as the allocation of Procedural and Epistemic Influence and, through a theory-informed scoping review, identify four representative participation modes (i.e., Observer, Intervener, Contributor, Director). We operationalized our framework in a within-subject study (N=36). Results show that greater human participation does not uniformly amplify opinion evolution. Contributor showed the greatest expansion of opinion breadth, whereas Intervener and Director showed greater elaboration of persisting claims. Behavioral analysis and interviews further suggest cognitive ownership and attention allocation as possible underlying mechanisms. We discuss implications for dynamically shifting Procedural and Epistemic Influence in future Human-Agent Deliberation systems.

---


### 430. [EHRDyn: A Benchmark for Offline Reinforcement Learning from EHRs with Complementary Simulators](https://arxiv.org/abs/2612.34020)

**<font color=#1a73e8>作者：</font>** Yunsung Chung, Han Feng, Nassir Marrouche 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Electronic health records show how well a model predicts what followed a treatment. A policy that uses the model may choose a different treatment whose outcome the record leaves unknown. EHRDyn tests whether forecast accuracy and estimates from logged decisions identify better policies in offline reinforcement learning. We pair five intensive care tasks from MIMIC-IV with two simulator families on the same four-hour decision schedule. In simulators fitted to records, we vary how strongly actions influence subsequent measurements. In controlled environments we can give a planner the true dynamics while keeping its search fixed. Among four models, a Gaussian ensemble had the lowest one-step forecast error in all 40 public controlled environments. Yet with the same planner, the policy using the ensemble earned the highest cumulative reward (return) outright in only 11 of 40. Choosing a model by one-step error yielded nearly the same mean return as choosing one at random. We checked return estimates from decisions logged under another policy against independent runs in simulation. In public controlled environments and default fitted simulators, fitted Q evaluation (FQE) led on ranking while a different estimator had the lowest normalized return error. In default fitted simulators most returns were close, and FQE ranked 53.5% of pairs correctly, near chance. Its nominal 90% intervals covered just 11.2% of reference returns in public controlled environments and 2.8% in default fitted simulators. We release task constructors, 21 baselines, six off-policy estimators and public environments requiring no clinical credentials.

---


### 431. [Experience Prompting: In-context Adaptation to Object Physics in Video Models](https://arxiv.org/abs/2612.34022)

**<font color=#1a73e8>作者：</font>** Zitian Tang, Jerry Xia, Yinghua Zhou 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video generative models hold great promise as visual world models for embodied agents. However, their predictions rely largely on appearance priors from pre-training (e.g., how brittle an object looks in a static image), rather than on the agent's visual experience with the objects at hand and the physical properties it reveals. We introduce in-context adaptation to object physics, a new task in which a video model must base its predictions on observed physical behavior. Given one or more reference videos showing how objects respond to physical interactions, the model generates videos of the same objects in new scenarios consistent with the demonstrated physical properties. This prior experience may come from the same scene (e.g., collected by a robot), or may need to be generalized across environments, actions, and embodiments. To tackle this task, we propose Experience Prompting, which prompts a pre-trained video generative model with these reference videos through ControlNet branches that extract behavioral evidence from them. We construct a diverse simulation dataset spanning varying degrees of restitution, plastic deformation, and fracture, with reference-query pairs involving different interactions. Trained only on this synthetic data, our model generalizes to real-world scenarios and human-object interactions, transfers physical properties across interactions, and composes evidence from multiple references. After task-specific fine-tuning, it predicts the consequences of actions in physics-aware tasks on simulated and real robots.

---


### 432. [LUMINA: Auditable Spatial Registration and Landmark Refinement for Multimodal Human Tissue Microarrays](https://arxiv.org/abs/2612.34031)

**<font color=#1a73e8>作者：</font>** Brian Isett, Christopher Deitrick, Jie Chen 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Spatially resolved profiling of human tissue microarrays (TMAs) relies on registering serial multiplex immunofluorescence (mIF) and immunohistochemistry (IHC) sections to a common reference. In batch processing, however, automated registration may fail, producing complete outputs while displacing individual sections and compromising cross-marker comparisons. We developed LUMINA, an open-source end-to-end framework that standardizes core preparation, provides automated registration, quantifies pair-level spatial correspondence, and supports interactive refinement using user-selected landmarks. We evaluated 3,222 image pairs from two independent head and neck TMA collections. Median bidirectional nearest-neighbor root mean square (RMS) cell-centroid distance decreased after automated rigid registration in both collections. We flagged RMS increases exceeding an exploratory threshold of 2 micrometers. IHC pairs with fewer than 500 detected cells in either section were flagged 7.72 times as often as those with at least 500 in both (95% CI, 6.33-9.48). Requiring at least 500 cells per section retained all 279 mIF pairs and 2,624 IHC pairs from 656 of 724 fully scored cores. After screening, RMS distances decreased in 94.3% of mIF and 73.7% of IHC pairs, with 96.4% and 92.6%, respectively, remaining unflagged. Among 131 flagged IHC cores, 97 (74.0%) had only one flagged stain. Retrospectively, 19 mIF pairs of high RMS distances from the automated process were subject to manual inspection using landmark-based refinement, yielding improved performance in 16 of 19 (84.2%) pairs. Together, these findings demonstrate the utility of LUMINA for scalable spatial profiling of human TMAs by automating registration and directing manual review to potential misalignments before transferring marker signals across serial tissue sections.

---


### 433. [Manifold Geometry Averaging for Robust SO(3) Rotation Estimation](https://arxiv.org/abs/2612.34033)

**<font color=#1a73e8>作者：</font>** Huayi Zhou, Yiyang Han, Wei Gao 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> While specialized manifold models for 3D rotation estimation often suffer from theoretical complexity and poor scalability, simpler continuous parameterizations remain vulnerable to input perturbations that amplify into high-variance tangent noise on SO(3). Existing augmentation and aggregation remedies fail to resolve this cleanly, as naive Euclidean averaging violates orthogonality whereas iterative intrinsic means or test-time ensembles incur prohibitive overhead. To bridge this gap, we propose MaGA (Manifold Geometry Averaging), a training framework on 6D representations unifying closed-form chordal L_2 SVD averaging, consistency contraction toward the manifold barycenter, and Z_2-mirror equivariant constraints. By distilling multi-branch geometric consensus into a single forward pass, MaGA achieves uncontroversial state-of-the-art accuracy across three human head pose estimation and one object rotation regression benchmarks with zero inference overhead, offering a general, plug-and-play paradigm for robust SO(3) regression.

---


### 434. [How Fast Do DNS Filters Block Fresh Phishing? A Pre-registered Three-Vantage Re-measurement of Quad9, Cloudflare 1.1.1.2 and Public Blocklists](https://arxiv.org/abs/2612.34034)

**<font color=#1a73e8>作者：</font>** Abhijeet Apsunde  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> A home or small-office resolver can forward to one upstream and also load local blocklists. Quad9 and Cloudflare this http URL filter malicious domains in general; this paper measures one slice of that job: which combination blocks the most fresh phishing, how fast, and at what false-positive cost? It replaces a one-week pilot whose analysis undercounted wildcard blocklists, refreshed lists once a day and counted every resolving domain as live. From 27 November to 4 December 2026 we sampled newly listed domains from two feeds (OpenPhish and the CERT Polska warning list; 9,646 domains common to three vantages) and queried Quad9, Cloudflare this http URL and an unfiltered control from Atlanta, Frankfurt and Singapore at 13 checkpoints over 168 hours. An isolated machine fetched each page so that only live phishing is counted, and hourly list versions were matched with wildcard-aware rules. Hypotheses, tests and decision rules were registered before collection. On the pre-registered pooled tests Quad9 is far ahead at 6 hours (88% against 19%), the two are level at 24 hours (93% and 94%), and Cloudflare is ahead at 168 hours (95% against 86%); at one hour the leader depends on the vantage. But 82% of the live own-domain sample came from the CERT Polska list, and all four consumers of public intelligence we tested appear to ingest it. On the OpenPhish feed, which we treat as the independent sample, Cloudflare this http URL leads (70% against 12% at one hour, 69% against 18% at 168 hours), Quad9's blocks of the same domains lapse within days, and Hagezi TIF alone reaches 81% at 24 hours. On shared-hosting phishing Cloudflare blocks 97% and Quad9 8%, mostly because of one platform. Popular-domain false positives are 0.2 to 0.9% for the malware filters and 4.6% for the ad-oriented Hagezi PRO++.

---


### 435. [Policy Speaks Volumes: Persona-Profile-to-Policy Optimization for Role-Playing Agents](https://arxiv.org/abs/2612.34042)

**<font color=#1a73e8>作者：</font>** Yihong Tang, Kehai Chen, Bang Long 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Role-playing agents simulate specified characters in open-ended dialogue, enabling more immersive and personalized human--AI interaction. To remain faithful as a conversation evolves, they must decide which parts of a character profile matter for each response. However, most existing methods either treat the profile as static conditioning or optimize entire replies with global signals, and thus hardly explicitly learn which profile details matter or how the reply should adequately express them. We introduce Persona-Profile-to-Policy Optimization (P3O), an on-policy framework that converts fine-grained profile cues available during training into a policy improvement signal. Specifically, the actor generates a reply from the complete profile, while a frozen privileged evaluator assesses the same reply under fine-grained guidance. Furthermore, P3O combines a clipped profile advantage with coverage-residual profile weighting and multi-role attribution, focusing updates on profile cues not yet reflected in the reply and on genuine ambiguity across roles. Extensive experiments show that P3O successfully transforms profile information into policy behavior and outperforms existing methods in consistency, knowledge, and others.

---


### 436. [ACUMEN: Decision-Aware Multimodal Distillation for Adaptive Cognitive Assessment](https://arxiv.org/abs/2612.34044)

**<font color=#1a73e8>作者：</font>** Wuyang Zhang, Yue Guo  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Diagnosing cognitive impairment requires choosing which neuropsychological tests to administer from an incomplete visit record while limiting patient burden. Magnetic resonance imaging (MRI), positron emission tomography (PET), and cerebrospinal fluid (CSF) biomarkers are recorded for a subset of participants in longitudinal research cohorts, yet cost, invasiveness, and clinical guidelines make them unavailable when cognitive tests are selected. Existing diagnostic classifiers predict labels from tests already given without selecting the next test, whereas active feature acquisition policies learn only from measurements that remain requestable at deployment. We present ACUMEN, a two-stage framework that uses training-only multimodal records to supervise clinical-only diagnosis and sequential test selection. First, feature distillation with modality dropout transfers multimodal current-state and temporal representations into a clinical diagnostic predictor. Second, a cross-fitted privileged value teacher estimates how much each candidate test reduces that frozen clinical predictor's Brier loss, mixing excluded-participant teacher predictions with observed gains while keeping raw targets when richer observations are absent. On National Alzheimer's Coordinating Center (NACC) recorded visit diagnoses, clinical-only ACUMEN reaches 90.1% accuracy and outperforms an identical architecture trained without multimodal transfer by 2.8 percentage points. In retrospective NACC test-acquisition replay and a controlled simulator, privileged gain supervision lowers test-ranking error and reduces diagnostic loss across test budgets relative to direct gain regression, matched history-only value distillation, and reinforcement-learning selectors.

---


### 437. [From Variation to Violation: Learning 3D Anomaly Shapes from Normal Surfaces](https://arxiv.org/abs/2612.34061)

**<font color=#1a73e8>作者：</font>** Liming Liu, Lianbo Ma, Kaifang Long 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Existing 3D point cloud anomaly synthesis methods largely rely on hand-crafted deformation operators or predefined anomaly morphologies, limiting the diversity of synthesized anomalies. We observe that local changes such as bulges and depressions can also occur naturally across normal instances, and may become anomalous when they become stronger than what is normally observed. Based on this observation, we propose NOVA, a variation-driven framework for 3D anomaly synthesis and detection. NOVA uses local surface differences among aligned normal instances as deformation patterns and strengthens them beyond normal variation to create pseudo-anomalies. For detection, a normal-geometry branch first learns how much and in which directions normal surfaces vary, and is then frozen. Using its geometric features and reference-matching statistics, an anomaly-scoring branch learns from paired normal and deformed samples to assign higher scores to the same points after deformation. The resulting scores support anomaly detection and localization. Experiments confirm more diverse synthesized anomaly patterns. The normal-geometry branch alone surpasses the best published O-AUROC and P-AUROC results on both datasets using only normal training data. Supervision from 32 pseudo-anomalies per category further improves performance, raising P-AUROC from 92.68% to 95.99% on Real3D-AD and from 96.94% to 97.16% on Anomaly-ShapeNet. The resulting framework achieves O-AUROC scores of 91.28% and 96.37%, respectively. Code: this https URL.

---


### 438. [Causal inference for ship speed-fuel elasticity: Engine rpm as an instrumental variable and counterfactual audit of fuel models](https://arxiv.org/abs/2612.34063)

**<font color=#1a73e8>作者：</font>** Jihwan Lee, Donghyun Kim, Heungjun Im 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Maritime decarbonization policy and voyage speed optimization depend on a causal quantity, namely how much fuel a deliberate slowdown saves. Yet direct regressions on operational logs yield elasticities far below the cubic law, while machine learning (ML) fuel models are routinely deployed in speed optimizers based on predictive accuracy alone. Both failures share one physical root cause. Recorded sailing speed mixes deliberate crew orders with unobserved sea and hull resistance and speed measurement errors. To separate causal intervention from observational association, we develop a causal inference framework combining a physical causal graph, main-engine rpm as an instrumental variable (IV), and discrete open-sea speed-change events across 4.46 million 10-minute sensor records from 21 fixed-pitch-propeller vessels. Isolating intentional speed changes recovers a causal speed-fuel elasticity of 2.57 (2.74 in discrete events), nearly double the 1.34 direct-regression slope, consistently across vessels, water-referenced sensors, shaft power, and noon reports. Bias decomposition attributes 73% of direct-regression downward bias to unobserved resistance and 27% to speed errors, showing that low-speed flattening in noon reports is a weather-selection artifact. Auditing five ML fuel models exposes the same bias. Speed-only ensembles imply slowdown elasticities of 0.88-0.94, whereas adding engine rpm lifts R^2 to 0.971 yet flips fixed-rpm speed queries to -0.068. Coupling speed queries with the implied engine-rpm shift restores a 2.49 counterfactual elasticity. Overall, our results reaffirm slow steaming as an effective decarbonization lever (15.2% main-engine saving per mile for a 10% slowdown) and establish counterfactual auditing for data-driven voyage optimizers.

---


### 439. [Local Calibration Is Not Enough: Coherent Spatial Dependence for Query-Level Uncertainty](https://arxiv.org/abs/2612.34070)

**<font color=#1a73e8>作者：</font>** Onkar Jadhav, Tim French, Matthew Rayson 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Probabilistic models for spatial fields can appear well calibrated locally while giving unreliable uncertainty for downstream spatial queries. We study what is lost when local predictive uncertainty is preserved but cross-region dependence is discarded. For linear queries, we derive the exact factorization $R_w=N_{\mathrm{eff}}(w)\kappa(w)$, separating effective spatial participation from cross-region coherence. On Western Australian sea-surface temperature, removing cross-patch sample correspondence reduces nominal-$90\%$ domain-mean coverage from $89.5\%$ to $20.4\%$ and underestimates its variance by a factor of $46.65$. A leading coherent mode explains only $9.99\%$ of total field variance but $99.7\%$ of domain-mean variance; removing it changes $R$ from $46.65$ to $0.14$. The effect is also present in stochastic PDE reference distributions and is reproduced by two distinct generative architectures. These results motivate preserving coherent large-scale structure alongside local uncertainty. Using three modes estimated on 2010, a local-plus-low-rank correction achieves median variance recovery of $99.4\%$ for positive aggregates and $98.7\%$ for contrasts across 500 spatial queries on held-out 2011 data.

---


### 440. [ADAPT: Change-Point-Aware Client Selection for Byzantine Federated Learning under Non-Stationary Adversaries](https://arxiv.org/abs/2612.34076)

**<font color=#1a73e8>作者：</font>** Biniyam Deressa, M. Anwar Hasan  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Reputation-based client selection can delay detection of changes in clients that a federated learning server rarely queries. We quantify how this feedback constraint affects detection and Byzantine participation. When a change affects only a subset of clients and the conditional feedback laws elsewhere remain unchanged, detection probability is at most the false-alarm probability plus the probability of querying at least one affected client. We analyze ADAPT-M, a monitoring-based extension that draws a fresh uniform sample each round and restarts exponential weights on an alarm. Under separated variance signatures, sufficiently long regimes and a conditional score margin $\Delta>0$, the expected number of Byzantine selections per slot over $T$ rounds is $O(\Delta^{-1}\sqrt{(K+1)TN\ln N/m_{\mathrm{mon}}}+KD)$. Here $K$ bounds the number of changes, $N$ is the client population, $m_{\mathrm{mon}}$ is the monitoring sample size and $D$ bounds detection delay. The proof allows the highest-scoring honest client to change every round. We also bound switching score regret and derive a lower bound that accounts for all queried scores. ADAPT-R combines stored reputations, hierarchical selection and selective restart without requesting updates outside the selected cohort. We bound the effect of stale reputations on its alarm decisions and evaluate ADAPT-R on CIFAR-10 and a 62-class handwritten character classification task. On CIFAR-10, ADAPT-R and FLTrust both use labeled reference examples from the evaluation split. Across three target attack schedules of 100 rounds each, ADAPT-R's reported mean final accuracy exceeded FLTrust's by 2.76 to 5.22 percentage points.

---


### 441. [DragAV: Motion-Controllable Joint Audio-Video Generation](https://arxiv.org/abs/2612.34078)

**<font color=#1a73e8>作者：</font>** Guangzhao Li, Jiaming Wang, Huayu Zheng 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We present DragAV, a motion-control framework for joint audio-video generation. Existing motion conditions are aligned only with the video tokens, so in a joint model the audio is constrained only indirectly and its sound timing is often inconsistent with the specified motion. DragAV instead provides each modality with motion signals aligned with its own tokens. For the video, motion memory tokens compress the trajectory condition into a small set of tokens, and a trajectory-anchored correspondence loss aligns internal attention with the trajectories. For the audio, kinematics tokens encode the trajectories at the audio frame rate and are visible only to the audio. Since no public data pairs trajectories with motion-induced audio, we construct DragAV-500K, an open dataset of 500K clips with captions and dense point trajectories, built by screening real videos for motion-produced sounds and generating more clips from real frames. We also introduce DragAV-Bench, a benchmark of 1,000 clips across 200 categories of sounding objects, which measures whether the video follows the trajectories and, without reference audio, whether the sounds follow the motion. Extensive experiments show that DragAV generates video and audio consistent with the specified motion and outperforms existing methods.

---


### 442. [Catalyzed Finetuning: Simulating Pretrained Models Improves Continual Learning for Post-Trained Models](https://arxiv.org/abs/2612.34081)

**<font color=#1a73e8>作者：</font>** Chen Henry Wu, Arnav Chavan, Aditi Raghunathan  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> A critical challenge in continual learning after post-training is forgetting the post-trained capabilities. We introduce catalyzed finetuning, a simple continual learning method for post-trained models. We first finetune a copy of the post-trained model $\theta_{\text{post}}$ on pretraining data to simulate a "pretrained" model $\theta_{\text{sim}}$, then finetune $\theta_{\text{sim}}$ on the new data to get $\theta_{\text{sim-ft}}$, and finally transplant only the second update back to $\theta_{\text{post}}$, i.e., $\theta=\theta_{\text{post}}+\lambda(\theta_{\text{sim-ft}}-\theta_{\text{sim}})$. Pretraining data only shapes how the new task finetuning learns, without directly writing into the updates, which acts like a catalyst. We show the efficacy of catalyzed finetuning on four continual learning tasks, including three reasoning tasks (proof generation, hard math, and science reasoning) and one alignment task (installing model beliefs). Catalyzed finetuning substantially improves the Pareto frontier over strong baselines (model merging, replay, and KL regularization) as well as grafting (Wu et al., 2026), which shares the mathematical form with our method but requires an actual pretrained model. Compared to the strongest baseline on each task, catalyzed finetuning achieves 1.4$\times$ to 3.8$\times$ larger new-task gains without harming post-trained tasks. Beyond avoiding forgetting, which our method largely prevents, our results show that continual learning after post-training requires learning new tasks more effectively by building on post-trained capabilities. Therefore, our work offers a new angle for understanding and improving finetunability of post-trained models.

---


### 443. [Multiscale Surface Equilibrium Responses for Unified 3D Anomaly Detection](https://arxiv.org/abs/2612.34086)

**<font color=#1a73e8>作者：</font>** GiJeong Park, Geonho Kim, YoungJoon Yoo  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Two geometric deviations of the same magnitude can carry different evidence of a defect: a narrow bump is often anomalous where a broad variation is not. Reliable 3D anomaly detection therefore requires interpreting not only the size of a deviation but its spatial pattern, relative to the variation observed in normal shapes. We propose a unified framework that uses a nominal surface as the analysis domain and represents each query through four multiscale equilibrium responses. Signed query-to-surface discrepancies are lifted into a scalar field, and screened-Poisson equilibria reveal how this field responds to increasing spatial coupling. This four-channel decomposition is exactly additive: it preserves the input discrepancy while exposing its structure across spatial scales. A single geometry-conditioned Gaussian potential, shared across categories and trained only on normal scans, evaluates the joint responses against the variation expected at each surface location. Anomaly scores measure the energy gap from the expected normal response, assigning high cost to departures along directions with little normal variation. Despite using one shared model per dataset, our method surpasses not only unified baselines but also the strongest category-specific methods: it achieves point-level AUROC of 92.7% and 97.2% on Real3D-AD and Anomaly-ShapeNet, exceeding the previous best by 4.9 and 3.6 points, respectively, while also attaining the best mean object-level AUROC among unified methods on both benchmarks. Code will be made publicly available at the MSER repository

---


### 444. [Private and Verifiable Execution at the Edge: A Defense-in-Depth Architecture for Trusted Computing](https://arxiv.org/abs/2612.34087)

**<font color=#1a73e8>作者：</font>** Giovanni Mazzeo, Giovanni Maria Cristiano, Kyle Habib 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Latency-sensitive edge applications must preserve confidentiality and execution integrity without placing costly independent verification on the critical path. Trusted Execution Environments (TEEs) provide hardware-enforced isolation and remote attestation but rely on hardware and firmware trust assumptions and remain vulnerable to vendor-specific flaws, side channels, and physical compromise. We present a defense-in-depth architecture for private and verifiable execution on heterogeneous edge infrastructure. The design combines (i) multi-vendor diversity with rotating primary executors and asynchronous accountability, (ii) platform ownership assurance to restrict execution to approved deployment domains, and (iii) asynchronous zero-knowledge proofs for independent verification of selected state transitions. By separating low-latency attested execution from higher-assurance verification, the architecture allows irreversible actions to be deferred until the relevant state is independently verified. We formalize the threat model, analyze each mechanism's guarantees and limitations, and evaluate throughput on a financial workload. We also benchmark a stateful resource-authorization prototype on standard and Intel TDX confidential VMs. Median provisional policy computation takes 0.408 and 0.618 ms, respectively, while proof generation takes 7.195 and 14.187 s. All 60 proofs pass independent verification using the supplied development keys. The concurrent authorization benchmark completes 252,155 operations across both environments without response failures. Independently verified hardware quotes bind TDX measurement artifacts to external challenges. For AI agents, the architecture can protect sensitive context and verify compliance with explicit action policies. Neither attestation nor proofs establish the semantic correctness of AI decisions.

---


### 445. [Understanding Differential Privacy Guarantees in Split Vertical Federated Learning](https://arxiv.org/abs/2612.34091)

**<font color=#1a73e8>作者：</font>** Maxime Cacace-Soret, Takao Murakami, Isao Echizen  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Vertical federated learning (VFL) enables parties holding different features about the same users to train a joint model by exchanging intermediate results rather than their raw data. In this setting, differential privacy (DP) can limit the information disclosed through these exchanges. However, in VFL, data held by different parties may be statistically dependent. These dependencies can persist after encoding, allowing an attacker to infer private data from representations released by other parties, particularly when protection levels are heterogeneous. We demonstrate this risk through a reconstruction attack, which motivates a closer examination of privacy guarantees in VFL. To clarify their scope, we develop a framework for formalizing privacy guarantees across common VFL settings. We introduce a unified framework of adjacency relations in VFL, covering different protection granularities and types of changes, including settings with partially observed users. Building on this framework, we study noise calibration for VFL protocols that release intermediate embeddings. Our analysis of linear releases then reveals that the cost of differential privacy strongly depends on how representations are combined: at a fixed privacy budget, the required noise can exhibit sublinear to linear growth with the number of protected fragments. Experiments on tabular and image datasets confirm these predicted calibration gaps, providing a common basis for analyzing the scope and cost of DP guarantees across embedding-based VFL protocols. We also examine existing split-VFL mechanisms and compare their utility under matched user-level embedding privacy budgets.

---


### 446. [PDE-Codesign: A Unified Framework for Joint Design-Control Optimization in PDE-Governed Systems](https://arxiv.org/abs/2612.34102)

**<font color=#1a73e8>作者：</font>** Yuze Hao, Linchao Zhu, Yi Yang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Design and control are two fundamental means for steering PDE-governed systems toward desired objectives. Design specifies the intrinsic configuration, while control applies time-varying interventions to regulate system evolution. Despite sharing the same objective, prior work often optimizes them sequentially, overlooking their interdependence and yielding suboptimal design-control pairs. In this work, we introduce PDE-Codesign, a unified policy-gradient framework that jointly learns design and control policies in PDE-governed environments. Joint learning in this setting is challenging because design and control operate at different timescales, and each design-control evaluation requires costly PDE simulation. We address the former with a temporal credit assignment strategy and a tailored update mechanism that stabilizes design learning under the evolving controller. To further improve simulation efficiency, we introduce a design-aware controller for rapid policy adaptation and a surrogate-guided design selection strategy, which allocates simulation evaluations to high-potential designs. Experiments on tightly coupled PDE tasks demonstrate that our method consistently outperforms strong baselines with fewer simulations.

---


### 447. [From Design Automation to Research Automation: A Thermal Modeling Case Study in Advanced Packaging](https://arxiv.org/abs/2612.34105)

**<font color=#1a73e8>作者：</font>** Zhen Hang, Kuiye Ding, Hongshang Liao 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Thermal surrogates accelerate chiplet design, but developing them requires researchers to decide which models to build, which experiments to run, and which ideas to abandon. We introduce ThermArena, a framework that delegates these research decisions to AI agents. Given a prediction objective, training data, and a four- to eight-hour active-work budget, agents independently formulate hypotheses, design controlled experiments, and refine their models based on experimental evidence. Across 21 autonomous research runs under seven settings, every submitted model outperforms nine human-designed baselines and a four-model ensemble of the strongest baseline on 3,000 held-out temperature fields. Median RMSE and peak-temperature error decrease by 27.0% and 53.0%, respectively, relative to the strongest single-model baseline. Beyond accuracy improvements, the agents converge on effective modeling strategies, such as separating global temperature from spatial variations, and reject seemingly promising designs through controlled comparisons. After retraining, 14 of the 21 model recipes outperform the strongest baselines on both layout and material variation tasks. Although zero-shot generalization to unseen packages remains challenging, changing the validation objective leads agents to favor physics-informed designs. These results suggest that AI agents can assume substantial responsibility for developing EDA models, while researchers retain control over research objectives and evaluation criteria. Code, logs, and model weights are available at this https URL.

---


### 448. [GazeField: Fast In-Session Eye-Tracking Realignment for AI Glasses via Natural Head Motion and a Personalized Gaze Template](https://arxiv.org/abs/2612.34119)

**<font color=#1a73e8>作者：</font>** Yuhong Zhang, Anthony Lei Hu, Yuchen Xu 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Eye tracking on AI glasses requires personalized calibration, yet accuracy can degrade whenever the glass frame shifts relative to the face. We present GazeField, a calibration method for AI glasses that adapts single-target, head-moving calibration to a phone: the phone's face tracking, rather than a scene camera, supplies the head-pose labels that turn simple head motion into dense, user-specific calibration data. While fixating on a single target displayed on a phone, the user slowly turns and tilts the head. The resulting synchronized pupil and head-pose trajectories construct a personalized mapping from pupil position to gaze direction. When the frame later shifts, a brief nod-and-shake motion estimates a translation of this mapping, restoring alignment without repeating multi-target calibration. In a study with 20 participants, GazeField achieved $2.83^\circ$ mean fixation error, phone-guided personalization reached $2.26^\circ$, and realignment reduced disturbance-induced error while maintaining approximately 95% valid samples. These findings establish a practical foundation for rapid, in-session personalization and maintenance of wearable gaze tracking.

---


### 449. [Conditional Independence Repair by Linearized Optimal Transport](https://arxiv.org/abs/2612.34120)

**<font color=#1a73e8>作者：</font>** M. Ryan, A. Lee, W. Cheng 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We study how to edit a joint distribution so that two features become independent given a label. Linearized optimal transport (LOT) represents the joint law and its marginal product by maps from a common reference. We fit polynomial corrections to the marginal maps and recompute their optimal transports. For scalar features, adaptive polynomial degree allows geometric convergence to the fixed-reference LOT projection under bounded, atomless marginals. Even one such step can increase the true transport cost by an arbitrarily large factor. Changing the reference to the current product restores descent. For Gaussian inputs and positive definite product starts, the squared-cost gap contracts by a factor at most $1-1/(2\kappa)$ without spectral clipping, where $\kappa$ is the input condition number. For conditional repair we fuse the maps using a single label and characterize the relaxation when labels may move. With fixed labels, a dictionary of LOT references attains minimax root mean squared excess distance $n^{-\beta/(4\beta+s)}$ for bounded $\beta$-Hölder conditional laws with two or three feature coordinates and $s$ label coordinates. The rate improves to $n^{-\beta/(2\beta+s)}$ under fixed positive separation in the range studied.

---


### 450. [WorldState: Scalable Implicit Memory for Interactive Video World Models](https://arxiv.org/abs/2612.34122)

**<font color=#1a73e8>作者：</font>** Wenbo Nie, Xuanyang Zhang, Lehan He 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Interactive video world models generate videos conditioned on user inputs and camera movements. Long-horizon interaction requires these models to preserve previously generated environments and recover historically consistent content during spatial revisits. Explicit memories either require growing storage and retrieval or rely on potentially inaccurate geometric estimates. Recurrent linear memory offers a compact alternative but suffers from imbalanced frame-wise updates and fixed capacity: spatial normalization weakens erasure relative to writing, while a single state cannot scale with video length, forcing a growing amount of historical information to compete for limited memory capacity. To address these limitations, we propose \textbf{WorldState}, a scalable implicit memory model built upon a hybrid attention backbone. WorldState decouples memory erasing and writing for fine-grained memory editing and uniformly organizes history into a logarithmically growing set of temporally isolated states. Completed historical states remain subject to channel-wise decay but are excluded from subsequent erasure and writing, preserving separately addressable historical components. Context-aware memory routing further retrieves relevant historical states according to the current generation context. Extensive experiments demonstrate that WorldState substantially improves long-term memory retention and spatial revisit consistency while maintaining scalable long-horizon generation efficiency, enabling high-fidelity and spatially coherent video generation over extended interaction horizons.

---


> [!TIP]
> 当前位于：**401-450**（第 9/14 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | **401-450** | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-600](./part-12.md) | [601-650](./part-13.md) | [651-655](./part-14.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
