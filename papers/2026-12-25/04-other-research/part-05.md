# 📦 其他研究 | 2026年12月25日

> 本类共 **287** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**201-250**（第 5/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | **201-250** | [251-287](./part-06.md)

---

### 201. [Radiology-Pathology Fusion for Multi-Task Glioma Characterization](https://arxiv.org/abs/2612.39023)

**<font color=#1a73e8>作者：</font>** Bokai Zhao, Yiyang Zhang, Zihao Yin 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Magnetic resonance imaging (MRI) and histopathology capture different features of gliomas. We investigated whether combining them improves prediction of molecular status and survival. We developed RPG to predict isocitrate dehydrogenase (IDH) mutation status, 1p/19q codeletion in patients with an IDH mutation, and overall survival (OS). A cross-scale adapter combines patch morphology with surrounding tissue structure. Each endpoint has a learned query that pools features from whole-slide images and four MRI sequences. We evaluated RPG in 1,848 patients using five-fold cross-validation with two random seeds in one development cohort and testing in three held-out cohorts. RPG had the highest mean score among four fusion methods for each endpoint in all four cohorts. In the External-1 cohort, the mean area under the precision-recall curve (PR-AUC) was 0.8587 for IDH and 0.7858 for 1p/19q. Harrell's C-index for OS averaged 0.6731. With paired inputs, joint training yielded higher mean scores than single-task training for all three endpoints in every cohort. Under joint training, the bimodal model achieved higher mean IDH PR-AUC than either unimodal model in all four cohorts.

---


### 202. [TES-Attn: Sparse Attention via Spatial Tessellation and Moment Matching](https://arxiv.org/abs/2612.39026)

**<font color=#1a73e8>作者：</font>** Hanxiao Sun, Mingxin Yang, Zebin He 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Diffusion transformers enable detailed 3D and video generation, but long token sequences make dense attention a major inference bottleneck. Training-free sparse attention reduces computation by retaining selected interactions, yet existing methods face a tradeoff between selection cost and granularity, while coarse approximations of discarded tokens lose query-dependent value responses. We introduce TES-Attn, a training-free sparse attention framework that combines spatial token tessellation with joint key-value (KV) moment matching. Spatial tessellation organizes queries and keys into local groups and cells, enabling inexpensive global candidate retrieval followed by fine-grained token selection. For unselected tokens, joint K-V moment matching constructs two paired nodes per cell that capture key variation and its associated value variation, recovering a nonlinear, query-dependent response. Selected tokens and paired nodes share a single softmax, combining exact interactions with compact approximations of the remaining contributions. To reduce search cost, we reuse selected KV indices across denoising steps while recomputing attention weights and paired nodes from current features. Across the evaluated 3D and video generation settings, TES-Attn improves fidelity and reduces denoising latency relative to the compared sparse attention methods, achieving up to $1.61\times$ speedup over dense attention. Integrating block caching increases denoising speedup to $3.31\times$ on the same hardware, while eight-GPU parallel execution reaches up to $17.82\times$ relative to single-GPU dense inference.

---


### 203. [SimGuard: Context-Aware Anomaly Filtering via Similarity-Guided Error Detection](https://arxiv.org/abs/2612.39027)

**<font color=#1a73e8>作者：</font>** Amir Raza, Mayank Jauhari, Vikash Sharma 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Given millions of invoices flagged daily by enterprise anomaly detectors, how can we reliably separate genuine errors from benign anomalies without drowning human investigators, when a single missed error can cost millions and vendor-specific retraining is infeasible? We present SimGuard, a context-aware error-detection framework built on two ideas: asymmetric temperature decoupling in the InfoNCE loss, which prevents feature suppression on heterogeneous tabular data, and a curriculum over the denominator temperature $\tau_{\mathrm{denom}}$ and corruption rate $p_{\mathrm{corr}}$ that sharpens hard-negative discrimination without losing rare-error sensitivity. At inference, SimGuard retrieves the k most similar historical cases within a vendor partition and filters anomalies that match known benign patterns via a similarity-weighted vote over investigator-verified labels. SimGuard operates as a post-hoc filtering layer downstream of foundation-model classifiers such as TabPFN (Hollmann et al., 2025), whose high recall (0.92) generates excessive false positives that domain-specific filtering must resolve. On enterprise-scale invoice datasets SimGuard reduces flagged anomalies by 15% while keeping recall loss below 1%; paired with TabPFN on public fraud benchmarks it achieves Santander F1 of 0.53 (vs. TabPFN alone 0.51) and Credit Card Fraud F1 of 0.77 to 0.78 (vs. 0.73) at volume reductions of 9.4% to 31.0%. Each SimGuard prediction comes with its retrieved neighbors as case-level explanations, and the system absorbs new error patterns by adding investigator-labeled cases to the repository, with no retraining required (full results in App. D).

---


### 204. [InkFlow: Beyond Style Transfer via Writing Flow Learning for Online Handwriting Generation](https://arxiv.org/abs/2612.39032)

**<font color=#1a73e8>作者：</font>** Wei Pan, Xuhan Zheng, Hiuyi Cheng 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Stylized handwriting generation aims to synthesize new content with specific writer characteristics from reference handwriting samples. Existing methods typically follow the style transfer paradigm, extracting content-independent style features from reference handwriting and fusing them with target text features to generate stylized handwriting. In contrast, we view handwriting style as being reflected in the consistent writing patterns of a writer across different texts. A complete text--trajectory pair thus provides a concrete realization of a writer's style under a given content condition. Based on this observation, we introduce writing flow, which characterizes handwriting through textual content and its corresponding handwritten realization rather than separately extracted style features. We propose InkFlow, a writing-flow learning framework for online handwriting generation. InkFlow employs a latent diffusion framework with a task-aware VAE to learn a content- and style-aware handwriting latent space, and a reference--target conditioned Diffusion Transformer to learn transferable writing patterns directly from complete handwriting demonstrations within a unified feature space. Furthermore, we introduce a writing-flow alignment objective to better preserve reference writing characteristics. Extensive experiments on the IAM-OnDB and OLHWDB-2.0-2.2 benchmarks demonstrate that InkFlow achieves strong performance in both content fidelity and writing style reproduction.

---


### 205. [Universal Approximation by Neural Flows with Separation Structure](https://arxiv.org/abs/2612.39034)

**<font color=#1a73e8>作者：</font>** Yongqiang Cai, Xue-Cheng Tai  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> The choice of a fixed activation affects which maps a neural network can approximate. To study this dependence, we consider neural flows with a fixed locally Lipschitz nonlinear field and full affine control. We show that in dimension at least two the flow maps can approximate every orientation-preserving diffeomorphism uniformly on compact sets if and only if the field has nonconstant weak divergence and is not projective. In fact, constant weak divergence forces each flow map to scale all volumes by the same factor, while for a projective field the image of any line segment contained in the domain of a flow map is again a line segment. For globally Lipschitz fields, the divergence condition alone suffices. We extend this divergence criterion to a locally Lipschitz field shared by all pixels of an image grid with at least two pixels. It holds even when the affine controls are restricted to zero-padded convolutions of odd kernel size at least three and a single shared bias. Operator splitting relates the nonlinear field to the activation through an implicit step. This allows us to study the flows associated with layer normalization, softmax, and proximal maps of image regularizers in variational models.

---


### 206. [Rethinking EEG-to-Image Decoding: From Fine-Grained Temporal Encoding to Hierarchy-Consistent Design](https://arxiv.org/abs/2612.39051)

**<font color=#1a73e8>作者：</font>** Yuchen Wang, Yu Guo, Haonan Wang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Existing EEG-to-image methods commonly use specialized encoders, cross-modal alignment, and generative decoders, but it remains unclear what each stage actually requires or whether added model complexity helps. In this work, we systematically revisit each stage of this common pipeline and introduce TRACE (Temporal Resolution-Aware Complementary EEG Decoding) based on our analysis. At the encoder level, controlled comparisons reveal a counterintuitive trend where a minimal MLP outperforms Transformer-based and large pretrained baselines; our further analysis shows that decoding performance depends strongly on fine-grained temporal encoding, whereas increasing encoder capacity provides no systematic benefit. At the alignment and decoder levels, our analysis identifies unclear separation of level-specific evidence and hierarchical conditioning mismatches. We therefore propose Complementary Dual-Subspace Alignment to organize high-level and low-level visual cues into complementary subspaces, alongside Hierarchy-Consistent Injection to route them through a coarse-to-fine visual autoregressive (VAR) generator. On THINGS-EEG, TRACE achieves state-of-the-art retrieval and reconstruction performance. Averaged across ten subjects, it achieves the highest Top-1/Top-5 retrieval accuracy (77.5%/96.2%) and improves six of seven reconstruction metrics over prior methods. Code is available at this https URL.

---


### 207. [SPS: Sufficient Patch Selection for Information-Preserving Time Series Forecasting](https://arxiv.org/abs/2612.39054)

**<font color=#1a73e8>作者：</font>** Artyom Stitsyuk, Jaesik Choi  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Patch-based tokenization has become a standard design choice for time series forecasting. Most existing methods treat patching as a fixed tokenization step, generating local windows and passing all resulting patches to the forecasting model regardless of their predictive utility. We instead formulate patching as a two-stage process: candidate generation followed by candidate selection. Building on this view, we propose the Sufficient Patch Selector (SPS), a plug-in module for information-preserving patch selection. SPS constructs spectrally guided multi-scale candidate intervals from dominant temporal periods, then learns to retain a compact subset that preserves the predictive distribution induced by the full lookback sequence. To train SPS, we introduce an approximate posterior-preservation objective that matches the selected-patch predictive distribution to a full lookback reference, encouraging retained patches to be sufficient for prediction. We further propose Information Preservation Sufficiency (IPS), a metric that quantifies how well a patching strategy preserves full lookback predictive information. Across standard multivariate forecasting benchmarks and multiple patch-based backbones, SPS improves information preservation and achieves strong forecasting accuracy while retaining fewer patches than existing patching baselines.

---


### 208. [When Combining Sources Improves Estimation but Hurts Retrieval](https://arxiv.org/abs/2612.39071)

**<font color=#1a73e8>作者：</font>** Anuar Aimoldin, Ayana Mussabayeva, Yankai Chen 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Combining a few relevant examples with an independent source can improve our estimate of what to look for yet leave us with fewer relevant results. We study few-shot retrieval in a high-dimensional Gaussian model. In the large-pool limit, we show when competition from irrelevant records creates two thresholds in the fraction returned. Below the first, the examples alone maximize precision, while the weight best for estimation helps only above the second. In between, that weight hurts retrieval, yet a smaller one beats both inputs. The precision-optimal source weight never decreases as the list grows. We observe estimation gains carrying over to image retrieval and trace precision losses to competition in text and EEG retrieval. In EEG-based image retrieval, adding a detector trained on two categories to 16 examples from one improves estimation. All 28 held-out participants show the predicted reversal relative to the examples alone. Mean precision falls 6.8 percentage points in the top five and rises 5.0 in the top fifty. Removing the competing category turns the loss into a gain. Removing as many background images does not.

---


### 209. [Binary Imbalanced Classification under Random Classification Noise](https://arxiv.org/abs/2612.39080)

**<font color=#1a73e8>作者：</font>** Dimitrios I. Diochnos, Keng-Hung Steven Lin, Ting-Hung Yu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We study binary classification in Leslie Valiant's Probably Approximately Correct (PAC) model of learning with the additional requirements of establishing high recall and high precision. We do so when the training examples have been corrupted by random classification noise, as in the model of Angluin and Laird, and neither the noise rate $\eta<1/2$ nor the minority-class prevalence $p$ is known ahead of time. Under the assumption that a hypothesis space $\mathcal{H}$ of finite VC dimension is at least as expressive as the concept class $\mathcal{C}$ (that is, $\mathcal{C} \subseteq \mathcal{H}$), applying a single time the empirical risk minimization (ERM) principle, we isolate the noise rate $\eta$ within an interval of prescribed length. Furthermore, we provide an adaptive refinement procedure that yields two-sided, constant-factor bounds on $p$. Composing these estimates with a final application of ERM yields a hypothesis that satisfies the PAC requirements for risk at most $\varepsilon$, recall at least $1-\gamma$, and precision at least $1-\vartheta$ with high probability. For VC dimension $d$, our procedure uses $\widetilde{O}(d/(\min\{\varepsilon,\gamma p,\vartheta p\}^2(1-2\eta)^2))$ noisy examples; for finite $\mathcal{H}$, $d$ is replaced by $\ln|\mathcal{H}|$, and $\widetilde{O}(\cdot)$ ignores poly-logarithmic factors.

---


### 210. [Explainable AI for Scientific Discovery](https://arxiv.org/abs/2612.39083)

**<font color=#1a73e8>作者：</font>** Susana Nunes, Catia Pesquita  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Artificial intelligence is used across the natural sciences, yet discovery demands more than accurate prediction: it calls for explanations that expose mechanisms and guide what to test next. This survey reviews 110 studies (2021-2025) and introduces a two-dimensional taxonomy linking four discovery goals (hypothesis generation, validation, candidate prioritization, and experimental design) with three methodological families distinguished by how they use scientific knowledge. The synthesis reveals an emphasis on hypothesis generation and attribution-based methods, with little work on interpretable experimental design or prospective validation of explanations. The taxonomy exposes methodological gaps and provides a framework for analyzing AI-driven discovery systems.

---


### 211. [Balanced Supervoxel Clustering for Large-Scale Urban Meshes](https://arxiv.org/abs/2612.39108)

**<font color=#1a73e8>作者：</font>** Qiaoyu Zhu, Guoqing Yang, Hui Huang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We present a balanced supervoxel clustering framework for large-scale urban meshes. Our method operates directly on mesh faces and combines mesh-aware feature learning with differentiable region partitioning. Under a target region budget, the partitioning loop alternates geometry-aware soft face assignments with updates of feature, spatial, and normal region representatives, while face adjacency supports feature propagation and regularizes assignments during training. After hard assignment, a lightweight connectivity enforcement step removes most residual disconnected components. Experiments on SUM and Wuhan show balanced semantic alignment, boundary preservation, and geometric regularity, with the highest ASA, GR, and Boundary F1 across all target budgets in the reported face-based evaluation. EV is highest at all seven budgets on Wuhan and six of seven on SUM. In downstream tests, pooling predictions from a fixed face classifier within our supervoxels yields the highest mIoU and overall accuracy on both datasets.

---


### 212. [Learning-Guided ALNS for Guillotine Container Loading with Practical Constraints](https://arxiv.org/abs/2612.39109)

**<font color=#1a73e8>作者：</font>** Isabel Pretterhofer, Eranda Çela, Bettina Klinz 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> The aim of the Single Container Loading Problem is to select and orthogonally arrange a subset of three-dimensional boxes within a container while maximizing volume utilization. We consider a guillotine-constrained variant and incorporate support, orientation, priority, positioning, stacking, weight, and load-balancing constraints. To address this problem, we propose a block-based Adaptive Large Neighborhood Search that operates on a guillotine-tree representation and uses specialized destroy and repair operators. The search temporarily permits infeasible solutions and progressively increases the penalties for constraint violations. The algorithm's heterogeneous parameter space, including variable-size pools of parameterized neighborhood operators, is calibrated using a data-driven learning procedure that combines random exploration with random-forest-based Bayesian optimization. Computational experiments on 1,000 benchmark instances demonstrate that the proposed approach outperforms state-of-the-art guillotine algorithms on medium and highly heterogeneous instances. Furthermore, experiments on benchmark instances incorporating practical loading constraints indicate that the method accommodates these constraints more effectively than previous algorithms.

---


### 213. [CoastWM: Cross-Modal Outage-Aware Spatiotemporal World Model for Visible-Thermal Tracking](https://arxiv.org/abs/2612.39117)

**<font color=#1a73e8>作者：</font>** Hongrui Liang, Yunfeng Yan  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Dual-modality tracking over visible and thermal infrared imagery relies on current-frame appearance matching and therefore loses targets during prolonged simultaneous outages. To bridge such outages, we propose CoastWM, a 17.69M-parameter Cross-Modal Outage-Aware Spatiotemporal World Model pairing a frozen dual-modality observer with a learnable dynamics module. From a short observation history, CoastWM sequentially predicts optical flow, warps observer features via forward splatting to estimate relative 3D point maps, and generates future latent features. Differential template readout decodes these latent features into multi-step motion priors, followed by damped velocity extrapolation beyond the rollout horizon. During online inference, pixel-level self-detection, on-demand rollout, and anti-deadlock gating coordinate tracking, coasting, and relocking without external outage flags. Evaluations on LasHeR, zero-shot VTUAV sequences, and real-world unmanned aerial vehicle clips show that CoastWM outperforms larger Transformer trackers under dual-modality outages while preserving clean-sequence accuracy at low rollout overhead. The project page, code, and pretrained models are available at this https URL.

---


### 214. [MUDA-PAAL: Multi-Source Unsupervised Domain Adaptation with Prototype Aggregation and Adversarial Learning](https://arxiv.org/abs/2612.39119)

**<font color=#1a73e8>作者：</font>** Xuwen Zhang, Fuwei Zhang, Zijian Lu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Visual recognition systems often encounter an unlabeled target domain that differs from multiple labeled source domains. Multi-source unsupervised domain adaptation (MUDA) transfers knowledge from these sources, but many methods treat class correspondence and source relevance separately, which can align target features with wrong classes or unreliable sources. This paper proposes Multi-source Unsupervised Domain Adaptation with Prototype Aggregation and Adversarial Learning (MUDA-PAAL), a prototype-guided framework that couples the two signals through a unified source-class assignment. In Stage I, MUDA-PAAL learns one prototype set for each source and fixes these references. In Stage II, Joint Source-Class Prototype Aggregation (JSC-PA) aggregates relevant prototypes using assignment weights, while Dynamic Adversarial Learning (DAL) combines the same assignment with target confidence to weight adversarial alignment. Experiments on Office-31, Office-Caltech10, and ImageCLEF-DA achieve average accuracies of 91.1%, 97.7%, and 91.5%.

---


### 215. [The Data Foundations of Multimodal Intelligence: Part 1 Constructing Text and Visual Data for Pretraining and Mid-training](https://arxiv.org/abs/2612.39124)

**<font color=#1a73e8>作者：</font>** Di Yin, Junru Lu, Xinyi Dai 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Training corpora drawn from the same sources can supply different supervision. Extracting a table as prose may retain its values but lose their units. Keeping a search result in an agent's context does not require training the model to predict that result. We survey how such decisions shape text and visual data for pretraining and mid-training, including continued pretraining and annealing. For text, we examine web pages, specialist documents, books, code, and synthetic corpora, followed by multilingual alignment, long-context examples, and interaction trajectories. For vision, we trace how interleaved documents and videos are collected and how captions, spatial annotations, and multi-image tasks are derived from them. Within each category, we distinguish reuse of source material from reuse of methods, reconstruct the common processing steps, and compare the targets and verification procedures of individual datasets. These distinctions clarify what corpus statistics alone cannot establish: whether synthetic text adds independent evidence, whether evaluation data have been excluded, which material can be redistributed, and the model's exposure to each modality.

---


### 216. [Visual Coding: From Human Intent to Executable Visual Artifacts](https://arxiv.org/abs/2612.39129)

**<font color=#1a73e8>作者：</font>** Yuzhu Wang, Tianfei Ren, Junyan Ye 等 22 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Visual coding translates human intent into visual artifacts by generating, editing, and verifying executable programs, declarative specifications, and native object models. Spanning web interfaces, scientific visualizations, structured graphics, CAD and procedural 3D scenes, animations and games, and documents and design, it recasts visual creation from opaque pixel synthesis into an inspectable, programmable, and revisable process. This paper presents a comprehensive technical account of visual coding through the joint design of a learned policy, an executable representation, and a runtime that observes and revises its consequences. Across six connected perspectives---foundations, technical evolution, runtime harnesses, learning and optimization, artifact domains, and open frontiers---we formalize visual programs and distinguish construction, controlled editing, and interactive or temporal behavior; trace the accumulating roles of specialized program inference, multimodal translation, and execution-guided authoring; and compare mechanisms for workflows, state management, tool interfaces, orchestration, validation gates, recovery, and verification. We further examine architectural and representation choices, executable data synthesis, multimodal alignment, correction supervision, preference and reinforcement learning, reusable abstractions, and experience reuse and adaptation, before grounding them in domain interfaces and benchmarks across six artifact families. Synthesizing 105 curated works, we identify nine research directions across generalization, reliability, efficiency, and human control toward visual coding systems that faithfully realize human intent and support continued authorship.

---


### 217. [Probabilistic Robust Multi-Objective Bayesian Optimization via Path-wise Risk Measures of the Realized Front](https://arxiv.org/abs/2612.39133)

**<font color=#1a73e8>作者：</font>** Alireza Hosseinzadeh, Mauricio A. Álvarez, Richard Allmendinger  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Real-world optimization often involves multiple conflicting objectives that are highly sensitive to input perturbations and requires risk-averse guarantees. For expensive black-box objectives, Bayesian optimization is widely used, and its probabilistic robust multi-objective form commonly scores a set of designs by the hypervolume of the union of their multivariate value-at-risk (MVaR) sets. This study identifies two limitations of that score. Points within a single MVaR set are thresholds met by different noise draws, so its hypervolume is not a quantile of any realized volume, and the union combines outcomes that do not occur jointly. Furthermore, when the noise has fewer dimensions than the objectives, almost all MVaR thresholds are unattainable at almost every risk level. To address these issues, we introduce a path-wise measure that implements all designs under joint realizations and applies a lower-tail risk functional to the hypervolume of the realized Pareto fronts. A unified representation shows that, under conditional value-at-risk, existing scores bound ours from below. The associated acquisition function is a one-dimensional expected improvement relative to realized incumbents on posterior sample paths and is differentiable almost everywhere. On 45 problems, the variant tailored to each noise coupling (independent, common shock or a hybrid shared factor) ranked highest among the risk-averse methods of a field of up to 41. Under independent noise, it matched the reference method at one-fifth of its runtime and led in all six configurations with unattainable thresholds. It outperformed the reference method under the common shock and the shared factor.

---


### 218. [TECU-Net: Target-Time Event Conditioning and Color Unmixing for Intra-Exposure Image Reconstruction](https://arxiv.org/abs/2612.39141)

**<font color=#1a73e8>作者：</font>** Xingzhen Song, Chun Xie, Qingyu Wang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Event-based intra-exposure image reconstruction aims to recover sharp RGB images at arbitrary times within the exposure interval from a single motion-blurred RGB image and its corresponding event stream. Existing methods use temporal information from events to model motion during exposure, but aggregating event features across time can obscure the spatial displacements between each temporal bin and the target time. Color mixing can also persist near motion boundaries in the reconstructed frames. To address these issues, we propose the Target-Time Event Conditioning and Unmixing Network (TECU-Net), which incorporates target-time event conditioning and motion-guided color unmixing. TECU-Net aligns event features from each temporal bin to the target time and encodes the corresponding sampling offsets. Together, the aligned features and encoded offsets form a motion context that captures both the scene structure at the target time and how it moves throughout the exposure. This context guides spatial and local frequency-domain processing to address spatially varying motion blur. The color unmixing module uses the same motion context to adaptively sample colors from the blurred image and recombine them using signed weights to suppress unwanted color contributions. With 2.465 M parameters, TECU-Net achieves RGB PSNRs of 33.26 dB on GoPro and 35.18 dB on HighREV. Our code repository is available at this https URL.

---


### 219. [Expertise-Aware Curriculum Planning over Skill Hierarchies under Uncertainty about the Learner](https://arxiv.org/abs/2612.39150)

**<font color=#1a73e8>作者：</font>** Sharmil Basa, Ayush Raj, Keerthana Urella 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> It is essential for a teacher to know what a learner can already do in order to teach them efficiently. However, the problem of planning what to teach next under uncertainty about the learner's existing skills is relatively understudied. This paper presents a new approach, Expertise-aware Curriculum Planning (ECP), for computing personalized curricula over hierarchies of skills, where a teacher can either demonstrate a skill or query the learner on it. We formulate this problem as a stochastic shortest path problem over the teacher's beliefs about the learner, and identify structural properties that reduce the size of the search. Theoretical analysis shows that, for the teacher's model of the learner, the proposed heuristic is admissible and the planning problem decomposes exactly into independent sub-problems. Empirical evaluation on robot skills, handwriting, and symbolic hierarchical planning domains shows that this approach efficiently computes personalized curricula that teach simulated learners at a 9-17% lower cost than fixed curricula when the learners use the teacher's knowledge curve, and at a 2-8% lower cost for other learners.

---


### 220. [Not All Token Flips Matter: Measuring Functional Fragility of Neural Speech Tokenizers](https://arxiv.org/abs/2612.39151)

**<font color=#1a73e8>作者：</font>** Mohammad Khalooei, Mohammad Sabokrou  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Discrete speech tokenizers are unstable: small perturbations flip most of their tokens. Whether those flips matter downstream is a different question. We propose functional critical token mass (F-CTM), an oracle counterfactual protocol that restores changed-cell subsets to their clean values, re-decodes, and measures the recovered share of a downstream automatic speech recognition (ASR) loss gap. Two choices make it measurable: the changed set is never subsampled, so full restoration recovers the gap by construction, and cells are ranked with one recognizer but scored with two held-out recognizers, removing the winner's-curse inflation of in-sample attribution, whose predicted dependence on noise and gap we derive and test. On LibriSpeech with DAC, Mimi and SpeechTokenizer under Gaussian, colored, real, codec and CTC-PGD corruptions, token change rate stays at 0.47-0.99 while transcript damage ranges from 6% to 66% of utterances; on damaged utterances the oracle-ranked 5% of changed cells recovers a median 64-70% of the gap, the first RVQ stage alone recovers half or more, and stage order or codeword displacement recover most of the oracle curve without any decode. After same-utterance severity matching, adversarial damage is modestly more concentrated than Gaussian noise on two of three codecs. Code and per-utterance results are released at this https URL

---


### 221. [Group Associations in Perspectives (GrAPe): Modeling Annotator Diversity in Subjective Tasks via a Two-Tower Framework](https://arxiv.org/abs/2612.39156)

**<font color=#1a73e8>作者：</font>** Negar Mokhberian, Anahita Babaie, Kian Ahrabian 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Annotator disagreement in subjective labeling tasks often reflects meaningful differences in human perception rather than random noise. Such differences may arise from individual experiences, demographic background, and broader social context, making disagreement an important signal for building fair and interpretable NLP systems. We introduce GrAPe (Group Associations in Perspectives), a two-tower framework that jointly learns annotator and text representations to predict individual labeling decisions. By embedding annotators and items in a shared latent space, GrAPe models personalized judgments while capturing similarities in annotator behavior. We further propose a representation-based metric for identifying demographic and intersectional groups whose labeling patterns are systematically distinct. We evaluate GrAPe on a subjective offensiveness dataset. Results show that GrAPe accurately predicts individual annotations and reveals interpretable group-level structure in labeling behavior. These findings demonstrate that learned annotator representations can support both personalized prediction and analysis of disagreement in subjective annotation tasks.

---


### 222. [Mathformer: Controlled Agentic Reasoning for Real-world Autoformalization](https://arxiv.org/abs/2612.39160)

**<font color=#1a73e8>作者：</font>** Danilo Gusicuma, Lan Zhang, Xin Quan 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Mathematical proofs are mostly communicated in textbooks and papers, where a single argument can depend on definitions introduced several sections earlier, results cited from other work, and intermediate steps left to the reader. Autoformalizing such a proof requires reconstructing those dependencies, deciding which formal objects capture the author's meaning, and establishing the claim under the intended assumptions. To address the problem of real-world autoformalization, we present Mathformer, a framework for controlled agentic reasoning targeting complex autoformalizations. Its 16 workflows specify 302 reasoning and control steps coordinating over 180 skills. The workflows communicate through the artifacts and judgments they exchange, from source-linked proof obligations and library bindings to checked derivations and critic findings. Across Wikipedia articles and ICML papers, Mathformer surpassed the same-model, single-call baseline by 44 percentage points in strict Lean compilation rate.

---


### 223. [The wearable as part of the N-of-1 trial: measurement error, feedback and the role of agentic artificial intelligence](https://arxiv.org/abs/2612.39165)

**<font color=#1a73e8>作者：</font>** Miguel Baidal, Erik Derner, Petr Kadera  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> N-of-1 trials compare an intervention with a control in the same person, and wearable devices can support them by recording digital biomarkers, such as pulse rate variability, over long periods and outside the clinic. The wearable can easily be treated as a fixed ruler, whose measurement error is the same in every period and cancels out when the periods are compared. We argue that, in an N-of-1 trial, the wearable is part of what is being tested: its error can differ between people and change with the intervention and the measurement conditions, and the readings it shows can change the behavior of the person who sees them. Following the trial from its design to the reading of its result, we describe how the wearable can bias the estimated treatment effect, from changes in the measurement chain to feedback that changes the person, and what this requires of those who design such trials. We then discuss how agentic artificial intelligence (AI) could support this work alongside fixed rules for routine checks, by collecting context, deciding when to ask and reporting each reading with its uncertainty, within rules set before the trial, although it cannot establish whether the device measures correctly, and leaving decisions to humans. This argument has yet to be tested in real trials. Treating the wearable as part of the trial, and not as a fixed instrument outside it, can make wearable-based N-of-1 trials more trustworthy for personalized medicine.

---


### 224. [The Agent That Didn't Look: Causally Verified Detection of Investigative Omission as Insider Risk in Autonomous Agents](https://arxiv.org/abs/2612.39179)

**<font color=#1a73e8>作者：</font>** Malvika Singh  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Autonomous AI agents with standing credentials are a new kind of insider, yet every detector for them scores only the actions an agent executed. This paper studies the opposite failure: an agent that never takes a high-value investigative action it could have taken, through negligence, evasion or compromise. We call this investigative omission and formalize it with Value of Information (VoI). We propose Interventional Omission Verification (IOV), which forks the agent's session, performs the omitted action for real and checks whether the outcome changes. We also release AgentInsiderBench, a synthetic benchmark with exact ground-truth VoI. Experiments show that commission-only detectors miss most omission-heavy behavior, that 18.6% of flagged omissions change the investigation outcome, that the agent scaffold alone shifts adequacy by up to 0.166, and that a single-agent detector recalls only 1.0\% of collusive team failures. Two results are negative: VoI weighting ties a naive count of omissions, and loses to it under distribution shift.

---


### 225. [MetaEnv: Learning to Build an Agent-Native World](https://arxiv.org/abs/2612.39189)

**<font color=#1a73e8>作者：</font>** Zihao Li, Sirui Chen, Xuying Ning 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> While much of AI agent research asks how agents can adapt to the real world, the world is not necessarily well-suited to AI agents. We advance an alternative perspective that the world itself can be adapted to better support AI agents. We introduce Agentic World Optimization, a new optimization paradigm that adapts the interconnected ecosystem of human-oriented environments to the distinct capabilities and constraints of AI agents. As an initial step toward realizing this paradigm in existing human-oriented environments, we introduce MetaEnv, an experience-guided framework that uses shared human-centered conventions to motivate experience transfer across environments. MetaEnv draws on adaptation experience at two complementary levels: it distills general principles reflecting differences between agents and humans in their capabilities and constraints, and retrieves environment-specific experiences based on similarity to the target environment, combining experience with local exploration to construct environment-specific adapters. Theoretically, we analyze the gain from experience transfer and the expressiveness of MetaEnv adapters. We evaluate MetaEnv across a diverse set of benchmarks spanning various real-world scenarios. Compared with a range of baselines, MetaEnv consistently achieves state-of-the-art performance.

---


### 226. [CineRef: Cinematic Reference-Guided Video Generation](https://arxiv.org/abs/2612.39190)

**<font color=#1a73e8>作者：</font>** Qihang Zhou, Chuming Lin, Bin-Bin Gao 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Cinematic reference-guided video generation synthesizes videos conditioned on reference images and audio under complex cinematic scenarios. A key challenge lies in establishing strong and persistent connections between references and generated content, particularly under large camera motions and frequent shot transitions. However, existing open-source methods primarily treat references as passive conditioning signals, making reference following unreliable. Explicitly supervising reference-to-generation correspondence for arbitrary objects remains difficult due to the lack of reliable and standardized identity measures. Our key insight is that human identity, characterized by highly discriminative facial features and supported by well-established recognition models, provides a reliable and measurable supervision signal for learning such correspondence. Building on this insight, we propose \textbf{CineRef}, a unified framework that leverages human identity supervision to establish and maintain strong reference-to-generation connections throughout the generated video. This supervision enables robust reference following for human subjects. More importantly, the learned reference-to-generation correspondence can generalize beyond human identities to non-human objects. Extensive experiments demonstrate that CineRef achieves superior identity preservation under diverse camera motions and frequent shot transitions, while also generalizing to non-human objects.

---


### 227. [Clarus: Semantically Grounded Targets for Masked Image Modeling](https://arxiv.org/abs/2612.39192)

**<font color=#1a73e8>作者：</font>** Gabriel Y. Arteaga, Marius Aasan, Thalles Silva 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We show that DINOv2's masked image modeling (MIM) objective exhibits progressive loss of semantic structure in its learned prototype space. To address this, we introduce Clarus, which grounds prototype learning in directly observed visual content through visible-token alignment while stopping its gradients at the encoder to discourage local shortcuts that exploit low-level visual cues, such as color and texture. Through an information-theoretic analysis and empirical evaluation, we show that Clarus produces more semantically informative targets with reduced positional dependence and stronger contextual supervision. These improvements translate into stronger representations across a wide selection of downstream tasks.

---


### 228. [See2Work: Benchmarking Working Agents in Realistic Visual Workspaces](https://arxiv.org/abs/2612.39200)

**<font color=#1a73e8>作者：</font>** Zhen Fang, Xinyu Liu, Zhiming Zhang 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> AGI holds the promise of freeing people from the burden of work. Working agents offer a path toward that goal, but real work demands more than interpreting a single input or generating a fluent response. Agents must reconcile multiple materials, carry decisions across stages, and produce structured deliverables that satisfy professional requirements. We introduce See2Work, a benchmark of 120 visual working tasks across nine occupational domains and 24 scenarios. The tasks connect observations from images and videos to professional judgments and usable work products. Our construction pipeline begins with occupational demands, assembles realistic workspaces, and inspects their materials to build evidence maps. These maps ground task design, public queries, and grading rubrics, with human review of the evidence, assignments, and assessment criteria. Each task also provides a production skill tailored to its workflow. Evaluation focuses on final artifacts through validity checks, content assessment, and dual-agent verification of functionality, with independent adjudication by a stronger model when judgments disagree. Across nine model-harness configurations, rubric pass rates range from 46.3% to 68.9%, while only 2.5% to 11.7% of tasks satisfy every criterion. These results reveal a substantial gap between partial fulfillment and complete delivery of professional work.

---


### 229. [Predicting Chess Puzzle Outcomes from Pre-Move EEG: Towards a Human Model of Multi-Step Problem Solving](https://arxiv.org/abs/2612.39227)

**<font color=#1a73e8>作者：</font>** Vladislav Sukhorukov, Gang Li  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Understanding and predicting human performance during complex multi-step tasks remains a challenge for human-computer interaction. Chess provides a contained environment for investigating multi-step cognition, supported by prior theories of expertise and pattern recognition. Using pre-move EEG data from 21 participants completing 23 chess puzzles, our research extends previous chess expertise classification by developing an EEG-based model predicting individual puzzle outcomes, whilst incorporating intermediate-level players who blur separation boundaries, providing a more realistic analytical challenge. Two prediction models were developed: a Puzzle-agnostic model, achieving 70.7% accuracy, and a Puzzle-informed model incorporating encoded puzzle features, achieving 73.5%. The importance of specific EEG patterns was defined by the novel combination of minimum redundancy maximum relevance, generalized linear mixed models (GLMM), and SHAP contribution analysis. While GLMM identified F3 and F4 as individually significant, contribution-based analyses revealed a broader distribution of important features, with a strong preference for T7-alpha activity. Furthermore, our proposed Difference features, representing changes between resting and task states, consistently outperformed Task-only features. The identified EEG patterns were interpreted alongside established chess theories to create a two-stage human model of puzzle-solving success, providing the foundation for a generalisable human model of multi-step cognition. Thereby, supporting future adaptive human-computer interaction systems capable of anticipating errors, automatic skill assessment and neurofeedback-enhanced performance. Data and code are available at this https URL

---


### 230. [DashFORL: Stabilizing and Accelerating Contact-Rich First-Order Reinforcement Learning](https://arxiv.org/abs/2612.39249)

**<font color=#1a73e8>作者：</font>** Derek Fan, Ben Gu, Thomas Chun Fai Lee 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Zeroth-order reinforcement learning (ZORL) algorithms such as Proximal Policy Optimization (PPO) treat simulators as black boxes. First-order reinforcement learning (FORL) methods instead backpropagate through differentiable simulators to obtain low-variance analytic policy gradients. However, FORL has historically struggled with stability, scalability, and training speed, especially on contact-rich tasks. We first analyze common pitfalls in differentiating through collision detection and contact solvers. Next, to address these issues, we propose DashFORL, a training framework spanning simulator, learning algorithm, and network architecture improvements. Its accompanying algorithm, BatchSHAC, extends Short-Horizon Actor-Critic (SHAC) with truncated batching, to improve its state coverage, and includes modern reinforcement learning architectures and training practices that stabilize its networks. Finally, DashFORL is ablated and benchmarked on standard locomotion and manipulation tasks in MuJoCo Playground, demonstrating a severalfold reduction in training time relative to previous ZORL and FORL algorithms.

---


### 231. [MV-JEPA: A World Model for Planning across Observation Conditions](https://arxiv.org/abs/2612.39254)

**<font color=#1a73e8>作者：</font>** Kaibo Xiang, Qingfeng Liu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Goal-conditioned planning can fail when the current observation and the goal image differ in camera pose or background, even if the world model has encountered both observation conditions during training. We propose the Multi-View Joint-Embedding Predictive Architecture (MV-JEPA), a latent world model for planning across observation conditions. The key idea is cross-view prediction. Given synchronized views of a trajectory, MV-JEPA makes a single action-conditioned prediction per view at each time step and matches it to the latent representations of the next world state across all views. We show that the resulting prediction loss decomposes exactly into a consensus prediction term and a pairwise alignment term, explaining how cross-view prediction encourages invariance to observation conditions. At planning time, MV-JEPA requires only a single current view and one goal image. Across three simulated environments, mean planning success under mismatched observation conditions is 1.2% for the original LeWorldModel and 0.6% for a baseline trained on both views without cross-view prediction. With the same paired training data, MV-JEPA outperforms this baseline under mismatched conditions in all 18 combinations of environment, model capacity and training seed. Its mean success rate reaches 28.6% under mismatched conditions, close to its 27.4% under matched conditions.

---


### 232. [A New Definition of True Negatives in Multiclass Classification](https://arxiv.org/abs/2612.39271)

**<font color=#1a73e8>作者：</font>** Spencer Angus Thomas  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In classification tasks, a true negative (TN) is defined as an instance correctly identified as not pertaining to the target class. This conventional definition is sufficient for binary cases, though when extending to multiclass problems is unreliable and inflates TN-based performance scores. We demonstrate with a range of classification models and datasets that non-TN based metrics decrease with increasing number of classes, while TN-based performance metrics remain near constant due to increasing proportion of TNs relative to the other components of the confusion matrix. TN-base metrics reward instances correctly identified as not the target class, regardless of if they are correctly assigned or not. We present new definitions for true negatives in multiclass classification problems: TN$^\alpha$ the number of instances correctly not pertaining to the target class, that are assigned to the correct target class; and TN$^\beta$ the number of instances correctly not pertaining to the target class, that are not assigned to the correct target class. This decouples true negatives in the multiclass case as TN = TN$^\alpha$ + TN$^\beta$. We propose the use of TN$^\alpha$ in TN-based metrics as more reliable performance indicators for classification models, demonstrating across a range of models and datasets. Finally, we highlight additional potential issues due to the fixed proportion of elements in the confusion matrix for true positives as other terms scale with the number of classes, which may also lead to unreliable metrics for multiclass classification.

---


### 233. [Spatial Supervision from Reference Masks for 3D Hippocampal Segmentation under Limited Training Budgets](https://arxiv.org/abs/2612.39278)

**<font color=#1a73e8>作者：</font>** Filippo Focaccia, Luca Bergamin, Fabio Aiolli 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Hippocampal segmentation supports measurements of structure size and shape, but expert annotations are costly and three-dimensional training can be computationally demanding. We study whether geometry already present in a small set of reference masks can make supervision more effective under limited training budgets. Four auxiliary objectives emphasize boundary membership, signed changes between neighboring predictions, classwise signed distance, and depth-weighted class errors. They require no additional annotations or inference-time geometry. We evaluate fourteen combinations, including the baseline, across four datasets: the hippocampus task of the Medical Segmentation Decathlon (MSD), the Montreal Neurological Institute hippocampal subfield dataset (MNI-HISUB25), scans from the Alzheimer's Disease Neuroimaging Initiative (ADNI), and the Henry Ford Hospital (HFH) hippocampus dataset. On each of the four datasets, we train four architectures from scratch and fine-tune the pretrained medical segmentation model MedSAM3. Each condition uses three partitions and three optimization seeds. On all four datasets, each architecture trained from scratch achieved higher mean validation Dice with at least one constraint combination than with its matched baseline. Compared to their matched baselines, the highest-scoring constraint combinations improved relative mean validation Dice by approximately +1.2% to +22% across models trained from scratch and by +4.6% to +7% across the four MedSAM3 fine-tuning experiments. The full set of comparisons shows that adding a spatial objective can reduce Dice and that higher overlap can recover missed tissue while increasing false positives. The benefit of spatial supervision under limited training budgets depends on the architecture, dataset, and constraint combination.

---


### 234. [Motion-Equivariant Pseudo-Video Augmentation: Video-Style Generalization from a Single Static Polyp Dataset](https://arxiv.org/abs/2612.39286)

**<font color=#1a73e8>作者：</font>** Zhuoyu Wu, Wenhui Ou, Qinchen Wu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Endoscopic polyp segmentation models are commonly trained as still-image segmenters, yet their clinical deployment faces video-style failures caused by camera displacement, motion blur, transient defocus, and quality fluctuation. Static augmentation can diversify appearances, but it still treats each manual mask as an isolated supervision event. We propose MEPVA, a motion-cued pseudo-video augmentation framework that turns one static image-mask pair into a short mask-consistent episode with controlled inter-frame displacement and motion-coupled degradation. Because the dominant displacement is known from the generator, the model can be trained with an explicit mask-propagation objective rather than relying on noisy estimated flow or real video annotation. The learned model remains an ordinary single-frame segmenter at test time, adding no parameters, temporal memory, optical-flow module, or multi-frame inference cost. Trained only on Kvasir-SEG and evaluated zero-shot on external polyp benchmarks, MEPVA improves degraded-set Dice from 0.652 with AugMix to 0.725 under three-seed SegFormer-B0 experiments, with consistent gains across multiple backbones. Under data scarcity, MEPVA remains effective with only 12.5% of the training images, supporting the view that pseudo-video episodes amortize scarce static annotations into richer motion-structured supervision. Ablations show that episode generation is the main source of robustness, while correct displacement cues provide targeted benefit on video-derived evaluation and expose a trade-off between context invariance and temporal consistency in augmentation design. Code is available at this https URL

---


### 235. [Strategic Planning for Full Clearances in Chinese Eight-Ball Billiards](https://arxiv.org/abs/2612.39292)

**<font color=#1a73e8>作者：</font>** Dehan Yuan, Yixuan Li, Lifan Mei  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Clearing a billiard table requires both accurate shot execution and careful planning of ball order and cue-ball positioning. In Chinese Eight-Ball (Heyball), players can pocket the balls in their assigned group in any order, and the easiest shot is not necessarily the best choice for completing a clearance. Moreover, even when the intended ball is successfully pocketed, small execution errors may alter the final cue-ball position and affect subsequent shot selection. We present a decision support system for full-clearance planning in Heyball and establish a mathematical framework incorporating shot difficulty assessment, shot recommendation, execution uncertainty modelling and clearance strategy scoring. The system employs physics-based simulation to predict possible cue-ball positions and evaluates the corresponding continuations using a weighted scoring method. To reduce computational cost, we employ rolling-horizon search, search tree pruning and parallel computation. On a simulated 16-ball layout, four-shot look-ahead achieved a clearance strategy score of 97.07 points and reduced search time by 9.50% compared with three-shot look-ahead. A case study further demonstrates that a difference of only 5.08 mm in cue-ball position can alter subsequent pocket selections and ball order.

---


### 236. [What Attention Attends to in Hyperbolic PDE Operator Learning with PITT](https://arxiv.org/abs/2612.39322)

**<font color=#1a73e8>作者：</font>** Shuyang Xiang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Transformers such as the Physics-Informed Token Transformer (PITT) are increasingly applied to time-dependent PDEs, yet what their attention actually does, or whether it is even used, is rarely tested. Attention maps offer only correlational evidence: a model can achieve comparable accuracy while ignoring attention. We therefore intervene directly on the attention mechanism of a lightweight grid-token variant of PITT on inviscid Burgers and variable-coefficient linear advection, testing whether it performs characteristic backtracking, that is, attending upstream along the characteristic line. On multi-jump Burgers, blocking attention to the characteristic key set raises the $L_1$ error $57$--$263\times$ more than blocking a mass-matched control, and the attended offset correlates with the backtracking displacement (Spearman $\rho=+0.608\pm0.091$ over three seeds). Tracking is however bounded: on single Riemann problems it is partial, with causal dependence but contracted offset magnitude. On single Riemann problems we rule out a diagnostic artifact, but the residual contraction remains unattributed. On variable-coefficient advection it is strong at large gaps but reverses sign at short gaps; under the pre-registered criterion the overall verdict is negative. Moreover, attention does not reduce error relative to a parameter-matched convolution: the learned model nearly matches the convolution control in $L_1$ on Burgers. The contribution is given as a causal, scenario- and gap-bounded account of characteristic-line backtracking rather than an accuracy gain.

---


### 237. [Evaluating Antimicrobial Resistance Prediction Across Bacterial Pathogens and Unseen Lineages](https://arxiv.org/abs/2612.39329)

**<font color=#1a73e8>作者：</font>** Kshitiz Regmi  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Randomly splitting bacterial isolates into training and test sets does not account for genetic relationships between isolates. Closely related bacteria often have many genes in common. This can cause us to overestimate how well patterns we discover apply to unseen bacterial types or lineages. In this study, we investigated the effect of this problem using association rule mining and antibiotic resistance prediction. We analyzed 4,775 unique isolates sampled from 1.84 million NCBI Pathogen Detection records across five bacterial species. Using multilocus sequence typing (MLST), we grouped closely related isolates into families and compared three data splitting strategies: random, sequence-type, and family-based splitting. On average, 86.8% of test isolates had close relatives in the training set under random splitting and 68.0% under sequence-type splitting, while family-based splitting eliminated this overlap. We applied the FP-Growth algorithm to discover resistance gene associations in the training set and evaluated their validity in the test set. Across the five species, median association rule retention averaged 81.5%, 69.3%, and 63.8% under the three splitting strategies, respectively. We also evaluated four classification algorithms for predicting resistance to gentamicin and ciprofloxacin. Using only acquired resistance genes, balanced accuracy averaged across the four classifiers decreased from 91.3% to 88.0% for gentamicin and from 85.8% to 70.5% for ciprofloxacin when moving from random to family-based splitting. Including point mutations raised the four-classifier average for ciprofloxacin to 87.9% under family-based splitting. These findings highlight the importance of lineage-aware data splitting when evaluating whether gene associations and antibiotic resistance predictions generalize to unseen bacterial lineages.

---


### 238. [Contrastive Learning via Geometric Variational Analysis of Score Landscapes](https://arxiv.org/abs/2612.39334)

**<font color=#1a73e8>作者：</font>** Weikun Zhou, Haiqing Fu, Yu Zang 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We study contrastive learning in tasks where predictions are selected from a learned score landscape and correctness is defined by task-specific tolerances. We develop a geometric bridge from these tolerances to parameter-space learning directions, providing a task-derived reference for evaluating comparison-based updates. Specifically, we quantify the extent of acceptable hypotheses that outrank all unacceptable alternatives, turning the model's realization of task tolerance into a regional objective. Applying Hadamard's first-variation formula, we derive the steepest direction for first-order regional expansion and connect it to the direction governing region formation. These directions allow the task utility of individual training comparisons and their aggregation by contrastive losses to be assessed within a common framework. Empirical analyses on real-world datasets support the theoretical predictions and link regional expansion to improved task performance. Together, these results establish a geometric bridge between contrastive learning updates and task-defined regions of correct prediction.

---


### 239. [Beyond the Handshake: Unsupervised C2 Detection in TLS 1.3](https://arxiv.org/abs/2612.39344)

**<font color=#1a73e8>作者：</font>** Elia Ziviani, Salvatore Manfredi, Riccardo Germenia 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> The increasing adoption of TLS 1.3 severely limits the plaintext information available for network inspection, making the detection of Command and Control (C2) communications particularly challenging. C2 denotes the encrypted channels through which an adversary maintains remote control over an already compromised host, issuing commands to it and collecting data in return. Existing approaches either rely on handshake fields that are progressively encrypted (fingerprinting), require active interaction with the target server (active probing), or depend on brittle side-channel features that an adversary can manipulate through protocol-compliant obfuscation (anomaly detection). Although some state-of-the-art flow-based classifiers approach the detection of fully encrypted traffic, they are not designed to be robust to protocol-compliant obfuscation, and degrade sharply when facing obfuscated communications. We propose ARTS (AML-Robust TLS Sentinel), an unsupervised framework for detecting C2 traffic in TLS 1.3 flows using only behavioural flow metadata. It uses contrastive learning to compare original and obfuscated versions of the same flow, learning behavioural patterns that persist under protocol-compliant obfuscation. ARTS learns a profile of benign behaviour from unlabelled flows and flags deviations from this profile as potential C2 traffic. In experiments on over 815,000 TLS 1.3 flows, ARTS achieves a mean F1-score above 0.97, with a variation of only 0.31 percentage points across the seven evaluation scenarios. This robustness, combined with the ability to train and recalibrate the detector without manual labelling or decryption, makes ARTS practical to deploy and maintain in operational networks.

---


### 240. [Multivac-RSI: Enabling General Recursive Self-Improvement with a Unified Loop and Gate](https://arxiv.org/abs/2612.39353)

**<font color=#1a73e8>作者：</font>** Guanxu Chen, Qihao Lin, Jingyi Yang 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> We present Multivac-RSI, a platform for general recursive self-improvement aimed at evolving arbitrary objects toward diverse objectives. Acting as a mediated bridge between improvement algorithms and experimental environments, the platform pairs a Unified Loop with a Unified Gate. The Unified Loop supports flexible composition and dynamic rewriting of evolutionary algorithms. Its self-similar recursive nesting further enables agents to iterate on their own improvement methods. The Unified Gate provides controlled access to heterogeneous devices and operating environments. This standardized boundary guarantees safe execution and reliable evaluation across diverse tasks. We validate \texttt{Multivac-RSI} across multimodal channels (text, image, video, and audio) and heterogeneous devices (CPUs, GPUs, KVM desktops, containers, and 3D simulators). Experiments spanning scientific discovery, computer use, embodied manipulation, and network optimization demonstrate both live self-adjustment of evolutionary algorithms and seamless integration of diverse scenarios.

---


### 241. [Towards Minimax Optimal Regret Bounds for Stochastic Contextual MDPs](https://arxiv.org/abs/2612.39355)

**<font color=#1a73e8>作者：</font>** Orin Levy, Aviv Rosenberg, Alon Cohen 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We study regret minimization in stochastic Contextual Markov Decision Processes (CMDPs), where the learner accesses finite realizable function classes $\mathcal{F}$ and $\mathcal{P}$ through offline regression oracles for the squared loss and the log loss. In this setting, the best known regret bound that is tight in the numbers of states $|S|$ and actions $|A|$ scales as $H^4$ in the horizon $H$, while the best known lower bound assumes known dynamics and scales as $\sqrt{H}$. We present OVI-CMDP, an optimistic value-iteration algorithm with counterfactual occupancy bonuses, and prove a regret bound of $\tilde{O}(H\sqrt{T|S||A|\log|\mathcal{P}|} + \sqrt{TH|S||A|\log|\mathcal{F}|})$ over $T$ episodes. Our analysis measures the error of the estimated dynamics by the squared Hellinger distance between trajectory distributions, and proves a trajectory-level confidence bound, which saves horizon factors and may be of independent interest. The same tools improve the regret bound of the policy optimization algorithm OPO-CMDP (Levy et al., 2026) from $H^4$ to $H^{3/2}$; only the values of its tuning parameters change. We also prove a lower bound of $\tilde{\Omega}(H\sqrt{T|S||A|\log|\mathcal{P}|} + \sqrt{T|S||A|\log|\mathcal{F}|})$ that accounts for the unknown dynamics; it matches our upper bound up to logarithmic factors in the dynamics term, and as a whole whenever $|\mathcal{F}|\le|\mathcal{P}|^{H}$.

---


### 242. [With Secret Steps, Thou Walkest: Privacy-Aware Continual Gait Recognition with Task-Specific Modulation and Wavelet Replay](https://arxiv.org/abs/2612.39364)

**<font color=#1a73e8>作者：</font>** Mattia Tamiazzo, Tommaso Danieli, Simone Milani  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Continual learning allows biometric identification systems to enroll new subjects without full retraining, but sequential fine-tuning causes catastrophic forgetting. Moreover, the shared parameters that retain old knowledge also expose information about the training samples to membership inference attacks (MIA). Code Division Modulation Layers (CDML) conceal task embeddings behind secret pseudo-random sequences reducing MIA success, but the limits introduced by a shared backbone decrease accuracy unless replay is used. This paper proposes a task-specific adapt-and-modulate strategy for continual gait identification: after the first task the backbone is frozen, each task trains only a Low-Rank Adaptation (LoRA) adapter pair, and a CDML layer modulates the embedding with a per-task secret; Wavelet Generative Replay (WGR) can further replace stored samples with synthetic ones. We evaluate the proposed configurations against replay, regularization, and MIA-defense baselines on three IMU gait datasets (whuGAIT, UCI-HAR, WISDM) with a convolutional and a selective state-space backbone (FB-Mamba), under six inference attacks. With the correct task configuration, adding adapters to CDML improves final mean identification accuracy by 20.5 to 51.5 percentage points across the six dataset--backbone combinations. Moreover, under four different adversarial scenarios with increasing levels of access, membership inference performance remains close to chance when the attacker lacks the task-specific components or possesses those of another task. In contrast, conventional CL adapters and replay-based strategies mitigate forgetting but, without CDML, exhibit greater information leakage.

---


### 243. [Benchmarking Tool-Grounded Intent Classification of Multimodal Agents with Everyday Requests and Twin Tools](https://arxiv.org/abs/2612.39366)

**<font color=#1a73e8>作者：</font>** Jungmyung Wi, Jihyuk Byun, Geewook Kim  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Users rarely name the tool they need. They write "take the hat off my cat," not "run object removal." An agent in a real service must map such a request to an action over a long tool list: call the right tool, ask a question, say it cannot help, or answer directly, for instance from an attached image, video, or audio file. We call this tool-grounded intent classification. Real tool lists make it hard because they are long and contain twins, tools that differ in one property, such as object removal and background removal. Existing benchmarks often use short lists, state the operation explicitly, use synthetic distractors, or score only the tool call or the final outcome. We introduce TwIntent-Bench, a benchmark of 2,226 multimodal requests over lists of 66.2 released tools on average. Each intent has three phrasings that fix the goal, details, and tools but vary how directly they state the operation. Tool-call lists include the correct tool and its twin; most unable-to-answer lists keep the twin but omit the correct tool. We run each request to completion in a simulated world and score both the first decision and task success. Across seventeen models, agents misjudge intent more often for everyday requests and often call the twin when no listed tool fits. We will release the data, code, and runs.

---


### 244. [Cluster Structure Predicts and Improves Transfer Across Graphs](https://arxiv.org/abs/2612.39367)

**<font color=#1a73e8>作者：</font>** Ayan Chatterjee  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Graph foundation models (GFMs) must classify the nodes of graphs they were not trained on, from a few labels per class. We show that cluster structure helps them in two places, at test time and in pretraining, and that in both what counts is whether the clusters follow the new graph's classes. At test time, we treat the clusters of the target graph, found without labels, as domains under label shift. We prove that re-weighting a model's posterior by the class prior of its cluster is then at least as accurate as both the model and the purity of the clusters, with a gain bounded by how much the clusters depend on the classes. Cluster-prior inference (CPI), a training-free step built on this result, runs after any model that outputs class scores. With every confirmatory test registered before it was run, CPI raised the few-shot accuracy of GraphAny, a published GFM, by 1.9 points over 16 graphs with up to 2.4 million nodes (95% CI 0.8 to 3.1, better on 13; 7.5 points on ogbn-arxiv) and that of four simpler models by 1.7 to 3.7 points. The gain grew with the class dependence of the clusters, as the bound predicts. In pretraining, raising the weight of a prototype loss shared across source graphs raised accuracy on 12 held-out graphs by 4.5 points on average, but the change on each graph followed the change in agreement between its clusters and its classes (Spearman 0.82), not the change in how tight the clusters were (0.09). Shuffled clusters lowered every model's accuracy under CPI, and frozen encoders like ours still trail their own input features on average.

---


### 245. [M2E: Lightweight Motion-to-Emotion Inference for Edge-Oriented Micro-Expression Recognition](https://arxiv.org/abs/2612.39371)

**<font color=#1a73e8>作者：</font>** Jing He, Minghui Zhang, Tingting Li 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Micro-expression recognition (MER) requires capturing subtle facial movements with low computational cost and providing interpretable decision evidence for edge deployment, yet existing deep models typically learn latent representations from facial images, incurring substantial resource overhead and offering limited process-level interpretability. In this paper, we propose M2E, a lightweight MER framework that encodes compensated facial dynamics as a compact, semantically explicit 12-dimensional regional representation. M2E suppresses head-motion interference, transforms compensated onset-apex optical flow into FACS-guided regional features, and employs an RBF-SVM with class weighting for efficient and interpretable classification. Under the MEGC2019 Composite Database Evaluation protocol, the lightweight anchor-based configuration achieves 76.94% UF1 and 79.99% UAR on the 3DB dataset, outperforming LAENet, the most lightweight existing baseline, by 1.26 and 5.94 percentage points, respectively, with lower computational overhead. When equipped with MEFlowNet, a more computationally intensive learning-based optical-flow compensation network executed on a GPU, M2E further achieves 79.80% UF1 and 83.20% UAR on the 3DB dataset and matches or surpasses high-capacity expert models on several benchmark metrics. Raspberry Pi experiments, ablation studies, and SHAP analyses further demonstrate its edge applicability, component effectiveness, and process-level interpretability, while evaluations on MMEW and CK+ show its cross-dataset and cross-domain generalization. Code and data are available at this https URL.

---


### 246. [PARA: Patch-based Adaptive multi-Resolution, time-Advancing and scale-equivariant neural hyperbolic PDE solver](https://arxiv.org/abs/2612.39386)

**<font color=#1a73e8>作者：</font>** Christopher Sven Olsson, Chi-Keung Tang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We present PARA, a simple and yet effective unified framework for advancing multi-resolution states of hyperbolic PDEs. By representing the spatial solution as a tree of independent local patches at varying resolutions (TreeGrid), PARA shifts structural complexity out of the neural network. The future state of each patch is predicted concurrently using a lightweight network from its localized neighborhood (stencil). Restricting the network to the stencil of a patch gives it an inductive bias towards locality while errors fall and flatten once the stencil captures the physical domain of dependence, in contrast to whole-frame models which capture the entire domain yet yield higher errors. Crucially, we introduce scale normalization, which uses the scaling symmetry of the Euler equations to make the solver scale-equivariant by construction, so a single network learns the solution map in dimensionless units. By expanding the TreeGrid into a hierarchy of dense grids, one per resolution level (MultiGrid), PARA cuts every patch with its halo into a stencil of one shape, so all levels advance in a single batched tensor operation. On the $\gamma = 1.4$ subset of the Well's challenging compressible Euler benchmark, our symmetry-driven, patch-based approach achieves exceptional accuracy and generalization across spatial resolutions, outperforming whole-frame single-resolution SOTA neural solvers in one-step accuracy and in autoregressive rollouts under identical capacity restrictions. Without retraining, PARA also generalizes to an unseen flow, the Kelvin-Helmholtz instability.

---


### 247. [Marginal Optimization Value of Evidence for Constrained Allocation](https://arxiv.org/abs/2612.39396)

**<font color=#1a73e8>作者：</font>** Hengguan Huang, Yixuan Zhang, Yang Song 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Allocating limited resources under incomplete information requires choosing which evidence to acquire before choosing an allocation. Yet reducing uncertainty need not resolve which feasible allocation is preferable. We introduce Marginal Optimization Value of Evidence (MOVE), an acquisition rule that targets uncertainty in utility differences between feasible allocations. MOVE pairs predicted covariance reduction with the sensitivity of an entropy-smoothed allocation value, so that constraints shape which observations are useful. We establish an exact allocation-contrast interpretation and connect the implemented score to reoptimization value through explicit virtual-update and prediction-error terms, without assuming that the learned model is a coherent posterior. A masked-evidence model supplies query estimates, and an exact discrete solver returns the final allocation. In an end-to-end comparison across 96 held-out allocation instances spanning 32 county subsets and three objectives, MOVE achieves higher overall utility than all evaluated baselines with the same query budget.

---


### 248. [Temporal Prediction and Perception-Guided Compression of Roadside LiDAR Features for Cooperative 3D Detection and Tracking](https://arxiv.org/abs/2612.39400)

**<font color=#1a73e8>作者：</font>** Zhenwei Yang, Ruiguo Liu, Yibo Ai 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Roadside LiDAR provides geometric information on vehicles that are occluded or outside the field of view of an onboard camera. During transmission, a moving vehicle may travel several meters from its observed position. In this article, we propose a temporal prediction and perception-guided compression method for cooperative 3D detection and tracking under a limited message budget. Given a scheduled query time, the roadside unit estimates a velocity field from two successive scans. A learned gate combines the latest features with those transported to the query time by midpoint integration. To preserve the geometric cues used in camera-LiDAR fusion, we train a multiscale codec with classification and bounding box regression losses from the vehicle perception network. We evaluate the method on real and simulated validation sequences sampled at 10 and 5Hz, respectively, with delays of 200 and 400ms and budgets of 25,000 and 50,000 bytes. We train separate perception-guided codecs for observed and predicted features. At 400ms and 50,000 bytes, replacing the latest observation with the prediction increases the mean average precision for cars from 30.26% to 45.28% on the real sequences and from 47.45% to 53.41% on the simulated sequences. Average multi-object tracking accuracy increases from 32.78% to 52.20% and from 45.39% to 52.54%, respectively. The corresponding average multi-object tracking precision values decrease from 1.405 to 1.141m and from 1.036 to 0.989m. For the predicted features, perception supervision improves all three metrics over reconstruction alone in all eight settings.

---


### 249. [Multiparameter Persistent Topological Laplacians for Drug Discovery](https://arxiv.org/abs/2612.39413)

**<font color=#1a73e8>作者：</font>** Md Joshem Uddin, Kaiyue He, Guo-Wei Wei  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Drug discovery benefits from computational methods that connect molecular structure with target binding, biological activity, and safety-related properties to support compound screening and prioritization. Topological methods have demonstrated utility for these tasks. However, many existing approaches rely on single-parameter filtrations, which impose a single ordering on the data and can limit the joint exploration of complementary molecular attributes. We develop a multiparameter persistent topological Laplacian (MPTL) framework that integrates complementary attributes through a multiparameter filtration to construct molecular fingerprints. These fingerprints combine harmonic information with non-harmonic spectral summaries and can be paired with conventional machine learning models. We evaluate MPTL on protein--ligand binding-affinity prediction using CASF-2007, CASF-2013, and CASF-2016 and on molecular classification tasks relevant to drug discovery using six Open Graph Benchmark (OGB) datasets. MPTL achieves Pearson correlations of 0.826, 0.788, and 0.834 on the three CASF benchmarks, respectively. Among the selected external baselines, it achieves the highest mean ROC-AUC on three of six classification datasets, the lowest average deviation from the best result per dataset, and the lowest average rank. Ablation studies show consistent benefits from multiparameter filtrations and additional gains from non-harmonic features on most evaluated datasets.

---


### 250. [Plug-in Posteriors: From Point Estimates to Structured and Interpretable Uncertainty](https://arxiv.org/abs/2612.39430)

**<font color=#1a73e8>作者：</font>** Teo Deveney, Ivor Simpson, Neill Campbell  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reconstructions from imaging inverse-problem solvers typically come with little or no usable notion of uncertainty. In this work we propose plug-in posteriors, a lightweight postprocessing method that can be added to any baseline reconstruction method to provide accurately structured and interpretable uncertainty quantification. Our method defines a local prior distribution, that is specified around an existing reconstruction and endows it with a learned, data-geometry-aware Gaussian trained to directly capture the local, second-order geometry of the data distribution. Conditioning this on the observations gives the plug-in posterior in closed form, an analytic and interpretable approximation with sufficient expressivity to visually describe the structure of the reconstruction error without requiring ground truth. The posterior mean improves on the baseline reconstruction in terms of accuracy in most cases, often by significant margins. The posterior covariance balances the local data distribution against the likelihood in a probabilistically consistent manner, giving posteriors that are calibrated in terms of pixelwise uncertainty and, more distinctively, spatial correlation lengthscales. This allows us to precisely understand how large (in pixels) a coherent yet uncertain correlated structure can be, as well as the amplitude and location of these structures, potentially giving greater insight into hallucinations. Across a range of image restoration and MRI reconstruction tasks, several datasets and a wide range of baseline estimation methods, one configuration used out of the box consistently improves pixelwise accuracy over the unaugmented baselines, while providing analytically tractable and spatially resolved uncertainty that existing methods cannot produce. Computationally our approach is fast and scalable, providing full posteriors from a point estimate in a fraction of a second.

---


> [!TIP]
> 当前位于：**201-250**（第 5/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | **201-250** | [251-287](./part-06.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
