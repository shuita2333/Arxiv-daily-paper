# 📦 其他研究 | 2026年12月09日

> 本类共 **679** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**551-600**（第 12/14 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | **551-600** | [601-650](./part-13.md) | [651-679](./part-14.md)

---

### 551. [MSESpace: Benchmarking Multi-Shot Video Editing](https://arxiv.org/abs/2612.10998)

**<font color=#1a73e8>作者：</font>** Jiayang Xu, Majun Zhang, Xiaoda Yang 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multi-shot video editing requires models to identify the intended edit scope, propagate changes across discontinuous target occurrences, and preserve unrelated content---capabilities not isolated by existing clip-level benchmarks. We introduce MSESpace, a benchmark comprising 560 human-verified source-video--instruction pairs across nine task families, spanning per-entity, global, and shot-specific complex edits. We further construct a real-source split with 270 annotated editing pairs to examine source-domain effects for a selected subset of systems. MSESpace provides shot-level annotations and a diagnostic protocol covering shot-count reliability, frame-level visual quality, edit success, cross-shot propagation, content preservation, and temporal-anchor fidelity. Evaluations of open- and closed-source systems show that visually plausible outputs often mask weak structural control: stronger edits can compromise preservation, while conservative edits remain incomplete or inconsistently propagated. MSESpace supports systematic diagnosis and development of more controllable multi-shot video editors. Project repository: this https URL.

---


### 552. [Inspiration Sliders: Exploring Inspiration with Training-Free Image Editing](https://arxiv.org/abs/2612.11002)

**<font color=#1a73e8>作者：</font>** Hila Manor, Matan Kleiner, Tomer Michaeli  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Inspiration is a catalyst for creativity, as novel ideas often originate from existing sources. However, translating influences into concrete visual creations is a challenging process. While image editing models hold great promise for bridging this gap, they ask users to express their desired changes through carefully crafted textual prompts, requiring users to articulate an outcome they may not yet envision. Visual references offer a more intuitive means of conveying creative intent. Yet, existing reference-based image editing approaches typically produce a single interpretation of a source-reference pair, leaving unexplored the broader Inspiration Space - the many ways one image can inspire the transformation of another. Inspirational editing can range from modifying subtle visual features while preserving the original structure to making substantial transformations that completely alter a subject's form. To give users access to this space, we propose Inspiration Sliders, a training-free method that uses a pretrained image-editing model to provide complementary controls over the spatial scales and the degree to which a reference image influences the edit. By allowing users to explore how a reference can inspire an edit result, Inspiration Sliders opens new possibilities for visual ideation and creative discovery. Code and additional examples can be found in this https URL .

---


### 553. [AV-DuplexBench: Benchmarking Interaction Dynamics in Full-Duplex Audio-Visual Dialogue](https://arxiv.org/abs/2612.11004)

**<font color=#1a73e8>作者：</font>** Yijing Chen, Shaojie Zhang, Kaipeng Huang 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Natural human-AI interaction in real-world settings is inherently audio-visual and full-duplex: whether speaking or silent, an assistant must continuously integrate incoming audio and visual streams to determine when to change its behavior and when to preserve it. However, existing benchmarks capture only partial interaction dynamics and lack a unified evaluation of both behavioral change and preservation across assistant states and cue modalities. To address this gap, we introduce AV-DuplexBench, a unified benchmark for full-duplex audio-visual interaction. AV-DuplexBench organizes interactions along three orthogonal dimensions: assistant state (speaking vs. silent), cue modality (audio vs. visual), and expected behavior (change vs. preserve), forming a 2x2x2 taxonomy. These eight combinations are further instantiated into nine interaction tasks across 845 curated audio-video clips. Across these tasks, our benchmark employs task-specific metrics to evaluate whether an assistant appropriately changes or preserves its behavior, and aggregates paired change-and-preservation performance via harmonic means into an overall interaction score. Comprehensive evaluations of existing real-time audio-visual interaction systems reveal substantial performance gaps: current models struggle to ground interaction decisions in continuous visual streams, especially while they are speaking, and fail to balance timely behavior change with robust behavior preservation. We hope AV-DuplexBench facilitates the development of more natural and capable full-duplex audio-visual interaction assistants.

---


### 554. [AGORA: Actor-centric Graph Organization for Relational Activities](https://arxiv.org/abs/2612.11009)

**<font color=#1a73e8>作者：</font>** Lea Zancani, Astrid Sabourin, Bertrand Luvison  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Group activity detection requires recognizing collective activities in crowded social scenes, where different actors can provide different visual evidence for the same interaction. While existing methods typically aggregate actor evidence into a scene- or group-level representation before the final decision, we propose AGORA, an Actor-centric Graph Organization for Relational Activities framework that keeps group reasoning grounded in each actor's point of view. Using foundation-model features, AGORA lets every detected person generate actor-conditioned hypotheses over candidate members and relational activities. Each hypothesis then induces a candidate graph, where a geometry-biased graph transformer refines membership by injecting relative person-box geometry into attention between candidate members. Finally, an actor-hypothesis consensus module merges multiple views from different actor perspectives, preserving correct groups that may be visible from only a subset of actors. Experiments on Café and NVI-DET show that AGORA achieves state-of-the-art performance on both datasets. Code is available at this https URL.

---


### 555. [Combining Shapes and Rules](https://arxiv.org/abs/2612.11016)

**<font color=#1a73e8>作者：</font>** Shqiponja Ahmetaj, Iovka Boneva, Jan Hidders 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Shape languages such as SHACL allow verifying structural properties of graph-shaped data. The current standardization effort on SHACL 1.2 aims to enrich the language with a Datalog-like rule-based inference mechanism. While the semantics of the two formalisms are currently defined independently, rules and shapes can naturally interact: rules could allow inferring facts that affect shape validation, and validation results could trigger new rules. In this paper, we explore a natural method of defining global semantics for interacting rules and shapes, based on a semantics of rules and a semantics of shapes. We apply it to the stable model semantics for rules and three different semantics for shapes - supported models, least fixed point, and greatest fixed point - and show that in all three cases validation is NP-complete in data complexity and NExp-Time-complete in combined complexity. We also propose syntactic restrictions and an abstract semantic notion of stratification for interacting rules and shapes that ensures PTime validation.

---


### 556. [MonoManiac: A Discriminative Method for Flying-Pixel-Free Monocular Metric Geometry Estimation Without Compromising Surface Smoothness](https://arxiv.org/abs/2612.11021)

**<font color=#1a73e8>作者：</font>** Alexandre Olech, Santiago Velasco-Forero, Jean-Emmanuel Deschaud  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Monocular depth estimation aims to recover a scene's 3D geometry from a single image. At occlusion boundaries, interpolating between foreground and background depths creates spurious 3D points known as flying pixels. Although recent works have suggested that only generative approaches could overcome flying-pixel artifacts, we show that a problem reformulation enables flying-pixel-free depth estimation with a discriminative model, preserving the substantial inference-speed advantage of discriminative approaches. We further observe that anti-flying-pixel monocular depth methods tend to compromise surface smoothness. We present MonoManiac, a framework for flying-pixel-free metric depth estimation that preserves surface smoothness. MonoManiac reformulates depth estimation as structural graph prediction through a combination of regression and classification tasks, explicitly predicting geometric boundaries and interpolation relations between points. From the same trained neural network, we derive two inference methods: (1) a standalone depth estimator and (2) a plug-and-play enhancer that provides anti-flying-pixel capabilities to any depth estimator, without fine-tuning, additional training, or method-specific configuration. MonoManiac achieves state-of-the-art performance in standard and boundary-focused depth metrics on zero-shot indoor benchmarks, while directly producing metric predictions, unlike previous anti-flying-pixel approaches. The predicted structural graph also enables 3D mesh extraction without external reconstruction algorithms. We release the code, pretrained model, and data-processing, training, benchmarking, and visualization scripts.

---


### 557. [State-Assisted Guidance for Efficient Visual Reinforcement Learning](https://arxiv.org/abs/2612.11022)

**<font color=#1a73e8>作者：</font>** Xiaosong Jing, Zeyu Wang, Xin Li 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Visual reinforcement learning often suffers from poor sample efficiency because extracting control-relevant features from high-dimensional images is difficult. Simulator-provided physical state vectors can support training even when the deployed policy must act from images alone. We propose State-Assisted Guidance for Efficient visual reinforcement learning (SAGE), which uses these vectors to improve visual representation and policy learning. Asymmetric contrastive learning aligns visual features with state features, while auxiliary dynamics and reward prediction regularize both encoders. A jointly trained state-based teacher provides action targets for policy distillation and value targets for a separate visual critic. SAGE progressively increases the visual student's share of environment interaction, reducing the distribution mismatch between teacher-assisted data collection and vision-only deployment. Experiments on the DeepMind Control Suite, Meta-World, and Adroit show improved sample efficiency and final performance over the evaluated visual reinforcement learning baselines. Comparisons with state-assisted methods and component ablations support the coordinated use of representation, action, and value guidance with progressive policy handover. Only the image encoder and visual actor are required at evaluation time.

---


### 558. [Spectral Flow Matching: Stabilizing Stochastic GFlowNets via Frequency-Domain Regularization](https://arxiv.org/abs/2612.11033)

**<font color=#1a73e8>作者：</font>** Nadhir Hassen, Johan Verjans  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Generative Flow Networks (GFNs) offer a powerful paradigm for diverse sampling, yet they often exhibit instability and poor convergence when applied to stochastic or sparse-reward environments. To mitigate the high variance inherent in these settings, we propose a fundamental re-framing of the GFlowNet training objective within the frequency domain. We present \textbf{Spectral Time-Dependent GFlowNets (ST-GFNs)}, a framework that leverages Fourier analysis to enforce smoothness and stability in learned policies. Our theoretical analysis shows that, under a variance-proxy assumption, our proposed spectral loss is equivalent to regularized value iteration, acting as a principled low-pass filter that separates signal from noise. Furthermore, we tackle the challenge of exploration in sparse landscapes by introducing an online autocorrelated intrinsic reward derived from the Wiener-Khinchin theorem. Through extensive experiments ranging from adversarial games and noisy sequence generation to high-dimensional single-cell perturbation modeling, we demonstrate that ST-GFNs significantly outperform existing baselines in terms of robustness, sample efficiency, and mode discovery.

---


### 559. [VibeShaping: Visual-Physical 3D Scene Reconstruction from a Single Image](https://arxiv.org/abs/2612.11034)

**<font color=#1a73e8>作者：</font>** Tianyi Zhang, Jinxi Li, Jianing Chen 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Compositional 3D scene reconstruction from a single-view image faces a fundamental dilemma: prioritizing visual alignment induces severe physical interpenetration and instability, while enforcing physical constraints in isolation distorts appearance. To resolve this, we present VibeShaping, a new framework that achieves both visual fidelity and physical plausibility through in-scene geometric shaping. Our pipeline comprises four synergistic modules: a causal scene anchoring module to determine structural dependencies, a coarse-to-fine shape refinement module for collision-free spatial shaping, a visual-physical aligned regeneration module to restore structural integrity, and a differentiable mesh settlement module ensuring simulation-ready stability. Extensive experiments on multiple benchmarks demonstrate superior visual and physical realism.

---


### 560. [PaperAvocado: Text-to-SVG Generation for Academic Illustrations](https://arxiv.org/abs/2612.11037)

**<font color=#1a73e8>作者：</font>** MarkX Qian, Biao Wu, Yiran Wang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Academic methodology diagrams are widely used to illustrate model architectures and algorithmic workflows. However, existing generation methods often rely on raster images and iterative visual refinement, limiting editability and increasing inference costs. Although autoregressive models can generate SVG code directly, predicting graphical elements in a flat coordinate space often leads to overlapping modules, misplaced text, and disconnected arrows. In this paper, we introduce PaperAvocado, a framework for single-pass generation of editable academic diagrams from methodology descriptions. PaperAvocado combines a Port-Contracted Container-Tree representation with Dual-Channel Spatial Reinforcement Learning from Self-Distillation (Spatial RLSD). Specifically, the hierarchical representation organizes diagram elements using local coordinates and symbolic ports, while Spatial RLSD incorporates topological contracts and browser-based geometric diagnostics to improve spatial consistency during training. We construct Text2SVG-11K, containing 11,511 methodology-to-SVG pairs, and Text2SVG-Bench, a benchmark of 500 academic diagrams. Experiments on Text2SVG-Bench and PaperBananaBench show that PaperAvocado achieves Overall scores of 94.35 and 65.8, respectively, outperforming existing academic diagram generation baselines. Our model also achieves 98.4% Non-Overlap and 100.0% Port Attachment, with a single-pass generation latency of 1.20 seconds. These results demonstrate the effectiveness of combining hierarchical representations with spatial self-distillation for editable academic diagram generation.

---


### 561. [VFNO: A Tensorized Volterra-Fourier Framework for Nonlinear Neural Operator Learning](https://arxiv.org/abs/2612.11041)

**<font color=#1a73e8>作者：</font>** Xiaomin Zhang, Boyue Wang, Junbin Gao 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Learning solution operators for nonlinear partial differential equations (PDEs) requires simultaneously capturing non-local spatial dependencies and complex multi-modal interactions. Although Fourier Neural Operators (FNOs) have achieved remarkable success via global spectral convolutions, their spectral transformation remains strictly linear within each layer, delegating nonlinear modal interactions entirely to implicit pointwise activations across layers. To overcome this limitation, we propose a novel Volterra-Fourier Neural Operator (VFNO), an expressive and scalable framework that systematically integrates high-order polynomial nonlinearities into spectral operator learning. We provide a generalized multilinear spectral convolution theorem that rigorously maps arbitrary-order spatial Volterra kernels to frequency mixing subject to exact frequency conservation. To tackle the resulting high complexity, we develop structured low-rank tensor parameterization strategies based on classical tensor decompositions. Then, we prove that this strategy dramatically reduces parameter complexity from exponential scaling to linear or low-order polynomial scaling without sacrificing multilinear expressivity. Moreover, we conduct rigorous theoretical analyses on real-valued Hermitian symmetry preservation and tight complexity bounds. Comprehensive experiments on several challenging benchmarks demonstrate that the proposed method significantly outperforms existing neural operator baselines in capturing complex nonlinear dynamics.

---


### 562. [On Counterfactual Explanations and~Adversarial Examples for~Set-Valued Classifiers](https://arxiv.org/abs/2612.11051)

**<font color=#1a73e8>作者：</font>** Victor F. Lopes de Souza, Christophe Marsala, Abdelhak Imoussaten  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Counterfactual explanations and adversarial examples are established tools for understanding and evaluating machine learning classifiers. Counterfactual explanations address ``why'' questions by identifying minimal input changes that alter predictions, while adversarial examples expose vulnerabilities by fooling models into incorrect outputs. Although both concepts are well-studied for point-prediction classifiers, extending them to set-valued classifiers, which output subsets of classes to express epistemic uncertainty, poses new challenges. In particular, set-valued predictions allow for multiple meaningful contrastive questions beyond simply asking about alternative classes. We propose a general framework for counterfactual explanations in this setting, based on foiled predicates that specify conditions the current prediction fails to satisfy. We also extend adversarial examples to set-valued classifiers, distinguishing between possible adversarial examples, which introduce uncertainty about the true class, and certain adversarial examples, which guarantee misclassification. We illustrate our framework with examples from medical diagnosis and experiments on the Fashion MNIST dataset.

---


### 563. [SciNA-Bloom: Science-guided AI model for cyanobacterial bloom prediction and quantitative analysis for bloom development and toxicity](https://arxiv.org/abs/2612.11059)

**<font color=#1a73e8>作者：</font>** Syed Usama Imtiaz, Mitra Nasr Azadani, Nasrin Alamdari  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> AI for environmental science is crucial for early-warning predictions, quantitative ecological analysis, and contamination modeling. Recently, AI models have improved generalization through large-scale environmental analysis, yet intrinsic interpretability, in particular for microbial models remains elusive. This limitation occurs mainly because microbial proliferation pathways are often latent and environmental sampling observations are poorly available for analysis. Here we developed SciNA-Bloom a science-guided neural architecture that constrains environmental variables to ecological concepts for both quantitative prediction and causal intervention analysis. To support this paradigm, we curated large-scale diverse environmental feature dataset (n=313) in predicting one week ahead cyanobacteria bloom intensity and toxicity detection. Across extensive held-out future-year examples (34,884) from 1,587 lakes, SciNA-Bloom achieved R2=0.661 and average precision of 0.883 and 0.754 for elevated and severe bloom states; during peak bloom season (June-October) R2 reached 0.680 and average precision reached 0.917 and 0.759. With no prior knowledge of bloom state on never seen 206 lakes (i.e. zero-shot test) R2 remained 0.500. We further validated the model in 72 independently withheld lakes to predict field-sampled microcystin detection with 0.743 precision and demonstrated that toxicity is not synonymous with bloom intensity. Most importantly, causal inference analysis shows that environmental conditions act in concert for bloom initiation: specifically, when weekly mean air temperature conditions range from < 20C to > 22C and rainfall activate competing delivery and flushing pathways. Together, these results establish that SciNA-Bloom model elevates environmental understanding for bloom development and prediction to intrinsic domain guided representation for water science modelling.

---


### 564. [Learning to Match Latent Features for Object-Level Scanpath Prediction](https://arxiv.org/abs/2612.11060)

**<font color=#1a73e8>作者：</font>** Shih-Yao Su, I-Han Cho, Ting-Wei Lai 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Predicting human gaze scanpaths is essential for understanding visual attention and building interactive systems that can anticipate human behavior in target-driven visual search. Recent object-level scanpath models predict fixation sequences as ordered selections among candidate objects in a visual display. However, most existing methods select the next fixation by directly mapping decoder representations to object-wise probabilities, which leaves the latent representation of the intended next fixation implicit. This direct prediction paradigm leads to limited consideration of how each candidate object aligns with the current search context and spatial transition cues. To address this limitation, we propose a predictive latent matching framework for object-level scanpath prediction. Instead of directly predicting object probabilities, our method first generates candidate-wise latent fixation representations conditioned on the current scanpath context and positional feature queries. Each candidate is therefore explicitly represented as a possible future fixation before final object selection. A dedicated Reference Encoder provides stable candidate features as consistent anchors, and the next fixation is subsequently selected via feature matching between the predicted candidate representations and their corresponding reference features. To improve feature-space compatibility before matching, we further integrate a lightweight latent alignment module that refines the predicted representations with residual corrections. This formulation reframes scanpath prediction as a candidate-wise feature matching problem rather than a direct classification task. Extensive experiments on the Amazon Book Cover and Wine/Yogurt product-search benchmarks demonstrate that our method consistently achieves state-of-the-art results, validating the effectiveness of the proposed architecture.

---


### 565. [ReFuzzRTL: Fuzzing RISC-V RTL with Reinforcement Learning and Mined Assertions](https://arxiv.org/abs/2612.11070)

**<font color=#1a73e8>作者：</font>** Mohammad Reza Heidari Iman, Oscar Francisco Lopez Carrasco, Giorgio Di Natale  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Modern hardware verification faces escalating challenges as processor designs grow increasingly complex, with traditional verification approaches struggling to provide adequate design behavior coverage while maintaining efficiency. Random testing fails to systematically explore critical corner cases, whereas formal verification suffers from scalability limitations and requires significant manual effort. Furthermore, emerging machine learning-guided verification techniques are limited by the lack of high-quality assertion datasets and intelligent stimulus generation strategies. This paper presents ReFuzzRTL, a reinforcement learning-based RTL fuzzing framework that combines intelligent mutation selection with adaptive assertion processing and validation. Our framework introduces two key innovations: (i) a Multi-Armed Bandit mutation engine (UCB1, $\varepsilon$-greedy) that dynamically optimizes stimulus generation, and (ii) a systematic assertion fault-tagging and filtering procedure that identifies potentially unreliable mined assertions. Together, these components enable adaptive mutation selection and provide complementary property-level validation during fuzzing. Evaluation on three RISC-V processor architectures (Boom, Rocket, and CVA6) demonstrates improvements in coverage and differential-mismatch detection efficiency, together with successful detection of all nine injected Hardware Trojans. In addition to immediate verification gains, ReFuzzRTL establishes an open research platform with automated reporting and standardized datasets to support future ML-assisted verification. ReFuzzRTL thus advances RTL verification by delivering both practical improvements in fuzzing effectiveness and a long-term foundation for intelligent, data-driven hardware verification.

---


### 566. [LDP-GB-MST: A Granular Ball MST Clustering Algorithm for Large-Scale Datasets](https://arxiv.org/abs/2612.11072)

**<font color=#1a73e8>作者：</font>** Dongdong Cheng, Taotao Ran, Baoyu Yang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Graph-based clustering can incur high costs in nearest-neighbor construction and graph partitioning, while noisy samples may introduce spurious connections that distort cluster boundaries. We propose LDP-GB-MST, a clustering method based on a granular ball graph and a minimum spanning forest (MSF). The method first extracts local density representatives and the mapping from samples to representatives. It then generates granular balls from these representatives using neighborhood structure and local density, limiting the interference of noisy samples and anomalous boundary relations during ball formation. A sparse graph is constructed on the granular balls, with edge weights jointly determined by center distance, ball radius, and shared-neighborhood density. An MSF is partitioned under a minimum-cluster-size constraint, and the resulting labels are propagated to all original samples. Performing graph construction and partitioning on granular balls reduces the number of objects involved in these stages. We evaluated LDP-GB-MST against 12 representative clustering methods in 25 datasets. The method achieves competitive quality and efficiency by comparing state-of-the-art algorithms. Especially on two datasets with a scale of 100 million and complex distribution structures, our algorithm can achieve good clustering results in just ten minutes on a computer with a 16-core Intel Core i7-13700 CPU and 64 GB of RAM, maintaining high clustering accuracy while running 2-3 times faster by compared to algorithms that can obtain results on 100 million-scale datasets. The source code is available at this https URL.

---


### 567. [Artificial Intelligence-Based Carotid Plaque Risk Stratification in Ultrasound: A Large-Scale Multi-Center Retrospective and Prospective Study](https://arxiv.org/abs/2612.11078)

**<font color=#1a73e8>作者：</font>** Tianhong Tang, Zhiyuan Zhu, Jiongquan Chen 等 39 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Carotid plaque rupture is a leading cause of ischemic stroke, yet the heterogeneity and complex morphology of plaques contribute to substantial diagnostic uncertainty. We developed a multi-view deep learning model (MVP) for carotid plaque risk assessment using ultrasound images, aiming to assist clinical plaque risk stratification. A total of 4,536 images from 2,019 participants across 10 Chinese hospitals were used for model development and testing. On the internal test set, MVP achieved an AUC of 0.922 (95% CI: 0.884-0.953), outperforming the best middle and junior radiologists (AUC: 0.841 and 0.722). On the external test set, MVP achieved an AUC of 0.869 (95% CI: 0.818-0.916), outperforming all middle and junior radiologists. AI-assisted diagnosis substantially improved radiologists' performance, with average ACC gains of 21% and 22% for middle radiologists on the internal and external test sets, respectively, and 31% and 16% for junior radiologists. Explainability analyses further demonstrated the model's capacity to integrate complementary multi-view information for improved diagnostic accuracy, reinforcing its clinical applicability. These findings highlight the value of AI-based multi-view analysis as a decision-support tool that can mitigate diagnostic subjectivity and reduce missed diagnoses among junior and middle radiologists.

---


### 568. [SHARD: Sub-Transformer Harnessing for Adaptive Resource-Aware Deployment](https://arxiv.org/abs/2612.11081)

**<font color=#1a73e8>作者：</font>** Sudaksh Kalra, Rob Bieman, Dolly Sapra  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Edge AI systems must deliver on-device inference under strict latency, energy, and memory constraints while adapting to dynamically varying resource budgets at runtime. Vision Transformers (ViTs) achieve state-of-the-art accuracy, but their fixed compute and memory demands hinder edge deployment. We propose SHARD, a sub-transformer harnessing framework that converts a pretrained ViT into a hierarchy of nested sub-transformers for resource-aware adaptive inference. SHARD introduces Head-Aware Sharding, which preserves all attention heads while proportionally scaling their embedding subspaces, maximizing parameter sharing without accuracy degradation. A complementary Delta Runtime Manager enables low-overhead transitions between configurations via incremental parameter loading. On NVIDIA Jetson Orin, SHARD achieves up to 2x faster inference and 65% lower energy per inference than existing approaches, while achieving a more favorable accuracy-FLOPs Pareto frontier.

---


### 569. [Temperature Guidance For Robust Reward Conditioning In Diffusion Planning](https://arxiv.org/abs/2612.11086)

**<font color=#1a73e8>作者：</font>** Johannes V. S. Busch, Roberto Calandra  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Diffusion planners enable long-horizon planning through a generative process over full trajectories, mitigating compounding errors of autoregressive methods while handling multimodal futures. Reward conditioning via classifier-free guidance (CFG) yields high-performing plans but is brittle with respect to per-task hyperparameter choices, limiting its scalability. Our analysis reveals that guidance performance hinges on careful adaptation to the data manifold and reward distribution, contributing to CFG's hyperparameter fragility. We propose temperature-guided diffusion planning (TGDP), which adapts CFG to self-calibrate to these characteristics through temperature-conditioned sample reweighting during training and adaptive guidance at inference. TGDP mitigates the hyperparameter fragility of CFG and achieves competitive performance across standard benchmarks without per-task tuning, thus enabling more robust and practical diffusion-based planning.

---


### 570. [Generative Modeling via Nonparametric Kernel Score Matching](https://arxiv.org/abs/2612.11087)

**<font color=#1a73e8>作者：</font>** Deheng Yuan, Zhongjian Wang, Zhongyi Huang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> One-step generative models map noise to data with a single network evaluation, avoiding the iterative sampling of multi-step models such as diffusion models. In this paper, we present a novel one-step generative model based on the nonparametric kernel score matching estimator (NKSME). The generator is trained from scratch by directly minimizing the Kullback--Leibler (KL) divergence between the generated and target distributions, where the gradient of this objective with respect to each generated sample is the difference between their scores. To estimate the gradient, we exploit NKSME, a closed-form score estimator obtained by regularized score matching in a reproducing kernel Hilbert space. Each training step thus reduces to two score estimates on a mini-batch, without auxiliary networks. Our NKSME-based model descends the unsmoothed KL divergence, unlike the recent drifting model and its variants, which rely on kernel-smoothed score estimates. Moreover, NKSME approximates the scores in a flexible small space, spanned by kernels centered at a few random samples, which reduces the computational cost to nearly linear in the number of samples. Our NKSME-based generative model performs comparably to drifting models on CIFAR-10 image generation, and is more flexible and scalable.

---


### 571. [GVF: XYT 3D Gaussian Video Field for Generic Video Representation and Real-Time Rendering](https://arxiv.org/abs/2612.11094)

**<font color=#1a73e8>作者：</font>** Xuyang Tang, Keyu Chen, Yuxiang Sun  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Accurate and efficient video representations with fine-grained details and high perceptual quality is essential for recent emerging video applications, such as large foundation model-based video understanding and generation. However, conventional video coding techniques rely on carefully designed handcrafted descriptors, while implicit neural representations for videos suffer from blurring, artifacts, slow rendering, and prohibitive training costs. To address these issues, we propose the XYT 3D Gaussian video field (GVF), a pioneering paradigm of generic video representation using continuous XYT 3D Gaussian fields. We formulate not only a temporally sliced rasterization process with improved tile-based intersection algorithm, but also a slab-based rasterization process in a fully 3D intersection and rendering manner for video synthesis with XYT 3D Gaussians. The forward propagation and backward gradients of both rasterization processes are analytically derived and efficiently implemented in CUDA kernels. In addition, we introduce a sliding-chunk training strategy and a spatiotemporal Gaussian densification strategy to accelerate training and capture fine details. Extensive experiments on both artificial and real captured films demonstrate the superior performance of GVF in terms of video synthesis quality, rendering speed, training efficiency, and memory consumption.

---


### 572. [Dynamic Feedback-Guided Anomaly Detection under Adaptive Threats](https://arxiv.org/abs/2612.11099)

**<font color=#1a73e8>作者：</font>** Ahamed Foisal, Mohamad Altrabulsi, Asif Tauhid 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Rare attacks hide among large volumes of benign activity, and analysts can inspect only a short queue of alerts. Adaptive attacker--defender loops are a natural way to stress-test anomaly rankers in this setting, but a rising detection curve may reflect a stronger defender, a weaker generator, or feedback that was never inspected. We formulate an oracle-mediated Red Queen loop: an oracle mixes generated anomalies into benign batches and reveals labels only for the defender's top-$k$ records. The generator never sees labels; it receives a compressed summary of missed positives and a surrogate of the defender's post-feedback scores, which reflect confirmed labels only indirectly. The defender learns ensemble weights over fixed detectors and reranks by similarity to confirmed threats. Across eleven provenance, network and tabular datasets, three generators and five seeds, we run 2{,}805 matched runs in three studies: frozen-component controls, single-detector and ablation conditions, and a held-out evaluation on real anomalies the loop never sees. Generator adaptation evades fixed defenders, lowering inspection recall in 19 of 33 settings. Ensemble-weight learning never reduces recall: it improves it in 11 settings on identical payloads and in 21 against adaptive generators. Similarity reranking helps modestly, and the ensemble is outperformed by its own autoencoder in 20 settings. On held-out real anomalies the full loop improves ranking on three datasets (AUC 0.65 to 0.86 on aPascal, 0.73 to 0.87 on CICIoMT2024), has no clear effect on six, is mixed on CelebA-bald, and hurts on Covertype, whose real attacks duplicate benign records. Transfer from simulated to real attacks is therefore dataset-dependent.

---


### 573. [SceneFabric: Compiling Language into Executable Dynamic Scenes](https://arxiv.org/abs/2612.11115)

**<font color=#1a73e8>作者：</font>** Xiangjun Chen, Peng Li, Xinyang Ding 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Generating executable dynamic scenes from natural language is essential for simulation, interactive content creation, and embodied environments. Existing approaches produce dynamic scenes through animations, generated programs, or continuous spatiotemporal representations, where scene evolution is rarely formulated as an explicit executable abstraction. We present SceneFabric, a training-free framework that compiles natural language into Scene Evolution Programs (SEPs), an explicit executable representation of scene evolution. SEPs model scene entities, spatial and physical properties, semantic events, persistent states, state transitions, behavioral controllers, and terminal conditions. A hybrid logic--physics runtime executes SEPs by integrating symbolic reasoning with physical simulation through event lifting and action lowering, producing executable dynamic scenes together with structured execution traces. To enable systematic evaluation, we introduce SceneFabric-Bench, which provides executable scene specifications and trace-based metrics for object and rule alignment. Experiments demonstrate improved execution reliability over representative baselines and further reveal that visually plausible scenes frequently violate executable semantics, highlighting the importance of representing and evaluating scene evolution rather than visual dynamics alone.

---


### 574. [ClickWise: From Target Presence to Actionability in GUI Grounding](https://arxiv.org/abs/2612.11116)

**<font color=#1a73e8>作者：</font>** Yoonsik Park, Doohyuk Jang, Hyun Ryu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> GUI agents complete tasks by grounding each instruction to a click. Each click sets up the screen for the next step, so one wrong click can derail the whole task. An agent must therefore know not only where to click but also when not to click. However, existing grounding benchmarks focus on target localization and test refusal only when the target is missing, not when it is visible but blocked by a dialog or disabled. We introduce ClickWise, a benchmark of 3,473 instruction-screenshot pairs from 97 real applications, to evaluate grounding on actionability: a model should click a target if it is visible, reachable, and enabled in the current UI state, and refuse otherwise. Beyond refusal, ClickWise tests whether the model can recover actionability, for example by closing the dialog. Among 15 models, the GUI-specialized ones refuse up to 42% of Missing instructions but at most 2% of Blocked or Disabled ones. Yet the same models reject many of their own clicks on these targets when asked to judge them. Training-free Ground-then-Judge exploits this grounding-judgment gap, raising the average of click accuracy and mean refusal rate from 55.9 to 75.4 across all 15 models. These findings highlight the need to evaluate actionability in GUI grounding and show that models' own judgments can improve decisions to click or refuse. The benchmark and code will be publicly released.

---


### 575. [Transfer Learning Framework for Data-Efficient Optimization of Synaptic Transistor Operation](https://arxiv.org/abs/2612.11117)

**<font color=#1a73e8>作者：</font>** Benius Dunn, Lily Spencer, Mark Lee 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Using neuromorphic devices with short-term memory response to process signals requires optimal operating parameters to match the internal physical transient dynamics. In this work, we apply a transfer learning optimization framework to maximize the separability of history-dependent output states in a synaptic thin-film transistor for neuromorphic computing. We test this framework on both synthetic functions and real-world experiments to establish best practices for obtaining optimal device operating parameters with lower experimental cost than traditional methods. We then validate our results by applying the optimal parameters to classification tasks. The demonstrated framework holds promise for a wider range of engineering problems in which the optimization cost scales with output complexity.

---


### 576. [Applying the Blackwell-Cover Guessing Strategy to Multi-armed Bandits](https://arxiv.org/abs/2612.11118)

**<font color=#1a73e8>作者：</font>** James D. Stein  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> The Blackwell-Cover Guessing Strategy for Bernoulli trials (which can be thought of as the arms of a multi-armed bandit) allows us to guess which of two Bernoulli trials has the higher success probability by combining a random variable with a single observation of one of the trials. In this paper we investigate variations of this strategy when we have either more than two trials, more than a single observation, or both. We restrict ourselves to situations in which there are at most as many observations as there are bandit arms, as there is an extensive literature on strategies such as Thompson sampling when the number of observations greatly outnumber the number of arms. Two classically-used methods for determining the best competitor via head-on-head matches are King of the Hill and tournament. We investigate both in the context of the Blackwell-Cover Guessing Strategy, and include a tournament simulation program.

---


### 577. [AcePlayer: A Generalist 3D Game Player via Action-Conditioned Embedding Prediction of Scene Dynamics](https://arxiv.org/abs/2612.11122)

**<font color=#1a73e8>作者：</font>** Ruoxuan Zhang, Kailing Li, Zheyuan Zhou 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Instruction-conditioned control in 3D games requires agents to continuously adapt their actions as viewpoints and target distances change, even when task goals remain unchanged. However, existing methods rely largely on behavioral imitation and semantic alignment, leaving action-induced scene dynamics inadequately represented and limiting precise closed-loop control. We develop AcePlayer, a lightweight generalist agent that combines a learned spatial encoder with a 2B-parameter language backbone for instruction-conditioned, closed-loop keyboard-and-mouse control. To learn this spatial encoder, we propose AceTrack, a geometric representation learning framework that couples action-conditioned future feature prediction with joint point trajectory and depth reconstruction. By decoding these geometric quantities from predicted future features, AceTrack supervises the shared visual encoder to explicitly capture action-induced spatial evolution. We also propose AceAction, a cross-game dataset comprising 5,979 hours of gameplay and 340.34M actions across 41 games, with verified, temporally aligned hierarchical instructions to support representation learning and policy training. In closed-loop evaluations, AcePlayer achieves state-of-the-art average success rates among the evaluated methods: 57.2% on the full MCU benchmark, 38.13% across three in-domain games (Peacekeeper Elite, Counter-Strike, and GTA5), and 31.53% across three unseen games (Black Myth: Wukong, Genshin Impact, and Rust). Representation analysis further shows that AceTrack reduces cross-frame target correspondence error from 18.58 to 7.71 pixels compared with V-JEPA 2.1. We will publicly release the AceAction dataset and the AcePlayer model.

---


### 578. [GeoWeave: Aligned Cross-View Benchmark and Method for 3D City Scene Generation](https://arxiv.org/abs/2612.11123)

**<font color=#1a73e8>作者：</font>** Xinyu Wang, Muhammad Ibrahim, Atif Mansoor 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Surveying every street for 3D city reconstruction is time-consuming and often impractical, leaving gaps in city surveys and driving datasets. We introduce GeoWeave, an aligned benchmark and method for completing these gaps from sparse street-level RGB images and LiDAR point clouds, together with overhead RGB, available elevation data and map semantics. GeoWeave-Bench provides more than 420,000 frame entries in 3,734 candidate gap windows from four driving datasets, linking ground observations to overhead layers in a common geographic coordinate system. To account for residual misregistration, GeoWeave-MF retains alternative alignments and models the registration error shared by observations from each source. Within each alignment hypothesis, Schur-complement marginalisation discounts structural constraints that can be explained by source registration errors. The remaining structural information defines the coordinates used for both flow training and sampling. We use joint Gaussian and layered-road decoding to produce one persistent 3D scene across overlapping tiles. We evaluate rendering fidelity against real reference frames and spatial placement through retrieval-based localisation. Experiments on TruckDrive, ZOD, and Waymo datasets show that GeoWeave-MF achieves the best PSNR and the lowest localization error. In zero-shot setting on nuScenes dataset, it achieves a midpoint retrieval error reduction of 22.4% compared to VACE-14B. We will release the benchmark, including registration transforms, gap definitions, splits and evaluation code.

---


### 579. [MicroHAR: Kernel-Aware Design for Efficient Human Activity Recognition on Resource-Constrained Microcontrollers](https://arxiv.org/abs/2612.11125)

**<font color=#1a73e8>作者：</font>** Maximilian Burzer, Tobias King, Till Riedel 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Human activity recognition (HAR) on the microcontrollers (MCUs) of wearable devices needs models that are accurate yet small and fast, as latency also sets the energy per inference. Such models are typically designed to minimize multiply-accumulate operations (MACs), assuming fewer MACs mean lower latency. In practice, profiling int8 CMSIS-NN kernels on the Arm Cortex-M33 of an nRF5340 shows that this assumption does not hold, because the cost per MAC depends on the kernel and the shape of each layer, so that operators with few MACs can dominate the latency of a model. We therefore build a cost model of these kernels that predicts the kernel latency of unseen models with a median error of 4.5%, against 46% for MACs. Guided by it, we design MicroHAR, a convolutional architecture of optimized kernels that views each window at two time scales, for brief and sustained patterns. On 16 datasets, MicroHAR matches the most accurate of seven baselines, TinierHAR, in macro-F1 (80.6 against 80.3%), with 6.26x lower measured latency and 12x lower peak RAM, and is 2.65x faster on the board than the fastest neural baseline, LITEWAY-Light, at a higher macro-F1 (80.6 against 79.0%). Kernel costs, not MACs, should thus guide MCU model design. We release all code, firmware, and measurements.

---


### 580. [TSDF Surface Verification in Stereo SLAM](https://arxiv.org/abs/2612.11133)

**<font color=#1a73e8>作者：</font>** Artemii Mavlitov, Sviatoslav Gladyshev  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We measure how visibility filtering affects the first depth returned by a passive-stereo map. Five TSDF fusion variants receive the same stereo measurements, camera poses and query rays. The evaluation uses corrected crossing normals and conservative bounds for projecting surface disks. On three analytic scenes, full crossing verification raises the fraction of depths within 5 cm of the reference by 8.81-13.11 percentage points over uniform fusion. A support-aware free-space gate accounts for most of the increase. With registered poses on two ETH3D sites, this gate raises the same score from 9.80% to 29.16% and from 3.47% to 13.56%. Requiring additional surface support reduces premature hits on both sites at a small cost in accuracy and coverage. With stereo-estimated poses on two EuRoC clips, verified maps reach 13.77% and 16.82% within 5 cm of Leica scan depth, with corresponding coverage of 98.37% and 94.90%. A matched comparison with pretrained S2M2 and HITNet shows that verification can improve neural stereo maps and that the magnitude and coverage cost vary by scene and frontend.

---


### 581. [Equal ε, Unequal Exposure: Re-identification Disparities in LDP for Music](https://arxiv.org/abs/2612.11144)

**<font color=#1a73e8>作者：</font>** Najla Sadek, Razane Tajeddine  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Local differential privacy (LDP) provides a formal $(\varepsilon,\delta)$-guarantee. Under pure LDP ($\delta=0$), mechanisms with the same $\varepsilon$ satisfy the same worst-case indistinguishability bound, yet this does not imply the same empirical re-identification risk. We design two $\varepsilon$-LDP randomised-response mechanisms for melodies that act independently on each note (per-note $\varepsilon$-LDP over pitch classes): with probability $p(\varepsilon)$ the note is kept, otherwise it is replaced by a note drawn from a replacement set. The mechanisms differ only in this set: a structure-agnostic one uses a random set of seven pitch classes drawn per melody, while a structure-aware one uses the C-major scale. Using a 1-nearest-neighbour retrieval attack with a length-normalised melodic distance on 200 Essen folksongs, we show that the structure-aware mechanism leaks up to 2.9x more melodic identity at $\varepsilon=\ln 4$ (572 vs. 195 correct retrievals of 6,000 queries; non-monotonic in $\varepsilon$). A naive mechanism-agnostic evaluator would overstate this gap (up to 4.8x). On Meertens 500 (Dutch folk, $\chi=8.8\%$, where $\chi$ is the fraction of notes outside C major) and SymbTr 200 (Turkish makam, $\chi=21.5\%$), the gap varies with chromaticity, reaching 3.4x and 2.1x respectively, with the SymbTr gap shrinking to parity or a slight reversal at high $\varepsilon$. On the highly chromatic Weimar Jazz Database ($\chi=37.9\%$), the effect reverses under our retrieval-based attackers (ratio $<1$ for all $\varepsilon$), although a likelihood-based attacker restores a modest ratio $>1$, so the direction depends on the attacker as well as the corpus. Equal $\varepsilon$ therefore does not ensure equal privacy exposure: risk also depends on the structural relationship between the corpus and the replacement set, which practitioners must audit independently of $\varepsilon$.

---


### 582. [Morpheme Boundary Marker Placement in Korean-English Neural Machine Translation](https://arxiv.org/abs/2612.11146)

**<font color=#1a73e8>作者：</font>** Jimin Ha, Sumin An, Heeyoul Choi  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Segmenting Korean words into morphemes before applying Byte Pair Encoding (BPE) has been shown to benefit neural machine translation (NMT), but how the resulting morpheme boundaries should be represented in the token sequence has received relatively little attention. We investigate this question by attaching a boundary marker (##) either to the morpheme that follows a boundary (Pre##) or to the one that precedes it (Post##), and contrast these strategies with two marking conventions for BPE boundaries. Using Transformer-based NMT models trained on approximately 1.6 million Korean-English sentence pairs, we observe BLEU differences of at most 0.24 points between the two BPE marking conventions, whereas Pre##+BPE outperforms Post##+BPE by 3.38 BLEU points on Korean-to-English test data. Pre##+BPE achieves the highest observed BLEU scores in both translation directions, with 24.1% fewer duplicated vocabulary entries and 1.5% fewer training tokens than Post##+BPE. These findings suggest that prefix marking may reduce boundary-induced fragmentation of lexical representations in Korean and highlight the importance of boundary representation in morphology-aware tokenization.

---


### 583. [DUEL: multiclass feature selection for nearest-neighbour classifiers with one error account per class pair](https://arxiv.org/abs/2612.11147)

**<font color=#1a73e8>作者：</font>** Mohamed Alimoussa, Amal El Kaid  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Feature selection criteria usually judge a feature by one aggregate over the classes. With many classes, this aggregate is dominated by pairs already separated, while a nearest-neighbour classifier errs on the few still confused. We present DUEL, a forward selector for nearest-neighbour classifiers with one error account per class pair. Each account holds the saturating two-class Gaussian error of its pair, so new features are credited where pairs remain confused; their mean is a classical Bayes-error bound. DUEL makes it usable in high dimension with two estimates: a pooled covariance whose correlations enter at half strength, suited to a classifier that sums coordinate-wise distances, and a term for correlations that differ between classes. Its hybrid version, DUEL-H, lets the cross-validated classifier choose the subset size. Design choices used nine development datasets; claims rest on fourteen held-back datasets (2 to 476 classes, up to 49,151 features), evaluated once under a protocol fixed in advance against 21 selectors sharing classifier, cross-validation and size rule. DUEL-H had the highest mean accuracy of the 22 hybrids, significantly above 8 of them; its lead over the median hybrid, positive on every dataset, did not grow with the number of classes, contrary to our prediction. The filter, DUEL-F, was significantly more accurate than 17 of the 18 other filters and tied with a Jeffries-Matusita selector given DUEL's covariance estimate; with class covariances it was 1.4 points below DUEL-F. The gain thus comes from the saturating accounts and the covariance estimate, not the form of the bound.

---


### 584. [Skill-Routed Agentic Delegation for Tool-Integrated Visual Reasoning](https://arxiv.org/abs/2612.11154)

**<font color=#1a73e8>作者：</font>** Yuji Wang, Jilin Yu, Xiaoyu Wang 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Existing Tool-Integrated Visual Reasoning (TIVR) systems predominantly adopt a single-agent ReAct paradigm, where reasoning history, intermediate visual observations, and tool execution traces accumulate within a shared context window. As user queries become more complicated, this increasingly cluttered context degrades planning efficiency and limits scalability on complicated visual reasoning tasks. We present \textbf{SAGE}, a unified agentic harness for scalable TIVR through \emph{skill-routed agentic delegation}. SAGE dynamically decomposes complex tasks into localized subtasks and delegates them to transient subagents operating in isolated contexts. Beyond routing task instructions, the orchestrator additionally dispatches reusable procedural skills that encapsulate effective tool-use strategies, enabling subagents to perform efficient visual reasoning without repeatedly reconstructing execution procedures. To support this architecture, we develop an automatic orchestration data engine for training the orchestrator and a trajectory-driven pipeline for constructing reusable visual skills. Extensive experiments across ten challenging visual reasoning benchmark settings demonstrate that SAGE achieves leading or competitive performance, while its context-isolated architecture provides better separation of global planning and local execution contexts. Our results show that skill-routed delegation provides an effective and scalable paradigm for complex tool-integrated visual reasoning.

---


### 585. [FuseBack: Fusion-to-Encoder Feedback for RGB-IR Object Detection](https://arxiv.org/abs/2612.11157)

**<font color=#1a73e8>作者：</font>** Xianhui Liu, Kunyu Peng, Siqi Jiang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> RGB-infrared (RGB-IR) object detection enables robust perception under adverse illumination by leveraging the complementary properties of visible and thermal imagery. However, existing methods largely follow one-way feed-forward pipelines, in which fused multimodal semantics are used only for downstream detection and never refine the upstream modality-specific representations. Degraded features therefore persist uncorrected and carry spectral noise and background clutter into fusion as cross-modal interference. We propose FuseBack, a feedback-driven framework that establishes an explicit fusion-to-encoder feedback path: the fused semantics obtained at one pyramid level are fed back as a top-down corrective signal that guides modality-specific feature extraction at the next level, within a single forward pass. A Spectro-Semantic Purifier (SSP) suppresses spectral noise and background clutter before fusion, and a Modality-Decoupled Fusion Feedback (MDFF) module fuses decoupled shared and specific representations and routes the fused consensus back to recalibrate the modality-specific encoders. To stress-test fusion on tiny targets, we further introduce UAV2UAV, the first large-scale geometrically aligned RGB-IR air-to-air benchmark for multi-rotor UAV detection, with 11,203 aligned pairs spanning day-night conditions and every target under 5% of the image area. FuseBack achieves state-of-the-art results on LLVIP and UAV2UAV and the best mAP@50 on FLIR, generalizes to one-stage, two-stage, and transformer-based detectors, and measurably raises the target-to-background distinctiveness of the features it refines.

---


### 586. [Sheaf-Based Geometric Transport for Structure-Based Drug Design](https://arxiv.org/abs/2612.11198)

**<font color=#1a73e8>作者：</font>** Alessio Borgi, Mario Severino, Andrea Rubbi 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Structure-based drug design (SBDD) requires generative models that produce chemically plausible molecules while capturing the geometric constraints imposed by a target protein pocket. While equivariance ensures that molecular representations transform consistently under rigid motions, it does not prescribe how geometric information is communicated between interacting atoms. Equivariant Graph Neural Networks (EGNNs) encode such interactions primarily through invariant messages and displacement-based coordinate updates, motivating a richer mechanism for directional information propagation. To this end, we introduce Gen-ESNN, a pocket-conditioned molecular generative framework that integrates Equivariant Sheaf Neural Networks into diffusion and flow matching. Our approach learns edge-dependent transport operators that act separately on radial and tangential vector components, enabling geometry-dependent propagation and aggregation of directional information while preserving equivariance. We establish sufficient conditions for conditional equivariance and isolate the contribution of learned transport through approximately parameter-matched comparisons with EGNNs and their identity-transport sheaf counterparts. Across four experimental settings spanning two generative formulations on full-atom and $C_\alpha$-only resolutions, Gen-ESNN improves across all seven primary metrics, reducing intraligand steric clashes by 43--81\%. Comparisons with identity transport further demonstrate improvements in steric validity, bond-angle distributions, protein--ligand interaction recovery and drug-likeness. These results suggest that the effectiveness of equivariant generative models depends not only on the symmetries they respect, but also on the mechanisms through which geometric information is exchanged, positioning learned geometric transport as a promising inductive bias for molecular generation.

---


### 587. [Terminal-Bench-Science: A Task-Level Analysis](https://arxiv.org/abs/2612.11203)

**<font color=#1a73e8>作者：</font>** Jiahao Zhao, Fengwei Teng, Haoran Zhang 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> AI agents could help researchers design more effective studies and accelerate scientific discovery. Terminal-Bench-Science 0.1 (TBS) provides a common benchmark grounded in research across five disciplines. Its combination of domain expertise and long-horizon reasoning creates an asymmetry for AI researchers seeking to establish the limits of agent capabilities. With limited scientific domain knowledge, they struggle both to identify the knowledge and core capabilities each task requires and to judge whether an agent's reasoning is sound and where it stalls over a long trajectory. For each task, we explain the domain knowledge behind its design and identify which data properties, constraints, or feedback make a particular step difficult and why, so researchers can see what the task tests. We then trace how experts and frontier models use evidence, make judgments, and choose their next steps, comparing the decisions encoded in expert reference solutions with model behavior at the same steps to establish the limits of model capabilities and pinpoint where models fail. Full task analyses and updates are available at this https URL.

---


### 588. [SAIL-RL: Supervising Diffusion Reinforcement Learning with Agents in the Loop](https://arxiv.org/abs/2612.11205)

**<font color=#1a73e8>作者：</font>** Junyi Wu, Yuchao Gu, Junyu Chen 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Diffusion reinforcement learning (RL) improves image generation during post-training by using reward feedback to correct generation errors and enhance visual quality. Prior work has largely focused on reward models and optimization algorithms, while often relying on fixed, handcrafted training prompts and scoring criteria. Static supervision falls behind when training tasks no longer expose the model's errors or rubrics fail to distinguish them. To bridge this gap, we introduce SAIL-RL, a training-time harness for diffusion RL that uses rollout feedback to adapt training prompts and rubrics to the model's evolving weaknesses. To achieve this, SAIL-RL co-evolves Prompt Skills and Rubric Skills, reusable strategies for task construction and evaluation. The agent reviews groups of generated images alongside their question-level scores to decide which requirements future prompts should emphasize and which errors their rubrics should penalize. Experiments on FLUX.2 and Z-Image show that SAIL-RL consistently outperforms RL with fixed, handcrafted prompts and rubrics throughout training. With the same RL optimization algorithm, SAIL-RL achieves higher final scores on FLUX.2 than fixed supervision on both CVTG word accuracy (59.53 vs. 41.73) and GenEval2 GM (39.92 vs. 36.10), highlighting the potential of incorporating agents into the RL post-training loop.

---


### 589. [Evaluating the Usability of Password Managers in Virtual Reality](https://arxiv.org/abs/2612.11220)

**<font color=#1a73e8>作者：</font>** Emiram Kablo, Vanessa Susewind, Patricia Arias-Cabarcos 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> As virtual reality (VR) expands beyond gaming, secure and usable authentication becomes increasingly important. Although textual passwords remain dominant, they are cumbersome to enter in VR and vulnerable to shoulder surfing. Password managers (PMs) may mitigate these issues, yet user experiences in VR remain largely unexplored. We present the first in-lab study of four VR PMs with 73 VR-experienced participants completing standardized tasks. Using PACMAD usability measures, SUS, physical load, and perceived security, we identify: Only one PM reached the acceptable SUS range, with browser-based solutions generally outperforming the native VR app. Missing or difficult-to-find functions reduced effectiveness and increased cognitive workload. Participants used multiple PMs to compensate for fragmented functionality, struggled with security settings, and considered migration to a VR PM a barrier for continued use. As headsets are often shared, participants desired separate, protected vaults for multiple users. We derive recommendations for VR-platform providers, PM developers, and researchers.

---


### 590. [StructGeo: Beyond Element Similarity via Scene Structure Consistency for UAV-Satellite Geo-Localization](https://arxiv.org/abs/2612.11223)

**<font color=#1a73e8>作者：</font>** Xuhao Chen, Zhiwei Wei, Yuanben Zhang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> UAV-satellite geo-localization casts the positioning of unmanned aerial vehicles (UAVs) as a retrieval problem, yet drastic view discrepancies make reliable cross-view representations difficult to learn. Existing methods mainly derive retrieval evidence from the discriminability of individual visual elements, whose appearances frequently recur across regions and thus remain ambiguous; we instead exploit their scene structure, which describes how local scene elements are arranged and provides more distinctive and view-robust cues. Based on this observation, we propose StructGeo, which localizes UAV images by learning scene structure and encouraging its consistency across views. StructGeo first models how local scene elements semantically interact and are spatially arranged, transforming isolated patches into relation-enhanced representations. It then aggregates these representations into compact structural components through prototypes shared by the two views, yielding comparable descriptors without any explicit local correspondence. Rather than aligning images only at the holistic level, StructGeo further encourages consistency between these structural components of matched UAV-satellite pairs, making it more robust to partial and repetitive scenes than conventional pairwise contrastive learning. Extensive experiments on GTA-UAV, XIAN-VisLoc, and University-1652 demonstrate that StructGeo consistently outperforms state-of-the-art methods, reducing the top-1 localization error (Dis@1) by 54.8% over the best competitor on XIAN-VisLoc under the cross-area setting.

---


### 591. [Peekaboo: Visibility-Adaptive World-Action Models for Occlusion-Robust UAV Tracking](https://arxiv.org/abs/2612.11224)

**<font color=#1a73e8>作者：</font>** Zile Guo, Enze Zhu, Zhan Chen 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Unmanned aerial vehicle (UAV) active tracking has shown promise in applications such as public security, search and rescue, and wildlife conservation. However, occlusions encountered during tracking degrade target observations, requiring the UAV to exploit reliable temporal cues to infer target motion and perform corrective maneuvers to restore tracking. Existing UAV tracking benchmarks rarely combine expert demonstrations of proactive visibility maintenance and occlusion recovery with systematic closed-loop evaluation, making it difficult for models to learn visibility-adaptive prediction and corrective control. We propose Peekaboo, a dual--stream world--action framework centered on Visibility-Modulated Adaptive Coordination (VMAC). VMAC uses target visibility scores to coordinate world modeling and action generation, selectively weighting historical world features for action planning while coupling predicted dynamics with control through observation gaps. We further introduce PeekTrack, a benchmark combining four target-motion patterns with five visibility regimes. PeekTrack provides 200K expert-demonstration windows with visibility scores to support Peekaboo's two-stage visibility curriculum. The fixed test set of 248 held-out routes enables systematic closed-loop evaluation of tracking continuity and occlusion recovery, including zero-shot cross-environment generalization. Peekaboo achieves 95.83% reacquisition success rate, exceeding the strongest baseline by 14.58 percentage points, demonstrating effective visibility-adaptive coordination for robust UAV tracking under occlusion.

---


### 592. [Enhancing Neural Network-Based CFD Prediction Through Synthetic Vascular Data Augmentation](https://arxiv.org/abs/2612.11233)

**<font color=#1a73e8>作者：</font>** Alankar Agarwal, Yann Favennec, Christophe Josset 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Although AI-based tools are already available -and quite effective- to assist neuroradiologists in aneurysm detection, predicting aneurysm formation, growth, and potential rupture remains a major challenge. Computational fluid dynamics (CFD) provides valuable insights into the hemodynamic conditions within aneurysms, particularly the stresses exerted on the arterial wall, which may help clinicians assess the risk of aneurysm progression. However, CFD simulations are computationally expensive and time-consuming, limiting their routine clinical application. Neural networks offer a promising alternative by enabling rapid prediction of hemodynamic parameters, but their training is often hindered by the limited availability of annotated medical data and corresponding CFD simulations. To address this limitation, we propose a synthetic cerebral vascular tree model to generate additional training data. We investigate whether a dedicated data augmentation strategy based on this model can improve the performance of neural networks in estimating CFD-derived hemodynamic parameters.

---


### 593. [AHEAD: Association Hypergraph Enhanced Adaptive Dual-pathway Reasoning for Temporal Knowledge Graph Extrapolation](https://arxiv.org/abs/2612.11236)

**<font color=#1a73e8>作者：</font>** Wenlong Liu, Boyan Liu, Shiqi Fan 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Temporal knowledge graph extrapolation predicts future events from historical snapshots. Existing methods rely on direct historical evidence under the query pattern, overlooking associative signals from semantically or behaviorally related relations that can also reveal latent tendencies, especially when direct historical context is limited. To exploit such associative evidence, we propose AHEAD, an Association Hypergraph Enhanced Adaptive Dual-pathway model for TKG extrapolation. AHEAD encodes recent entity-level behavioral profiles via a Local-context Encoder and aggregates full history evidence via a Global-context Encoder. An Association Hypergraph enhances the Global-context Encoder with subject-aware supplementary events and hypergraph-guided attention biases to calibrate their contributions. A Distillation-driven Hypergraph Updater further keeps the association structure adaptive by feeding reliable local relation co-occurrence signals back to continuously update the hypergraph. Experiments on three ICEWS benchmarks show that AHEAD consistently outperforms competitive baselines.

---


### 594. [SignFML: Gloss-Free Sign Language Production via Multi-Scale Latent Flow Matching](https://arxiv.org/abs/2612.11238)

**<font color=#1a73e8>作者：</font>** Kieu T. T. Vo, Tho T. Quan  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Sign Language Production (SLP) aims to generate realistic signing motion from spoken text. However, it remains notoriously challenging due to the high dimensionality of pose sequences and the inherently one-to-many nature of sign language. While recent diffusion-based methods improve visual fidelity, they incur prohibitive computational costs and often suffer from temporal inconsistencies when operating directly in high-dimensional pose spaces. To address these limitations, we propose SignFML, a novel gloss-free framework that models sign motion within a compact latent space via conditional flow matching. By decoupling representation learning from generation, SignFML ensures stable training even under the low-resource regimes typical of SLP. Our architecture introduces a multi-scale flow mechanism with coarse-to-fine velocity decomposition to jointly capture global trajectory structures and fine-grained articulatory dynamics. Furthermore, an SLT Perceptual Loss explicitly enforces sentence-level linguistic fidelity through back-translation supervision. Extensive experiments on the PHOENIX-2014T benchmark demonstrate that SignFML establishes highly competitive performance among gloss-free methods, achieving a BLEU-4 of 12.58 and a WER of 81.51. Notably, our approach rivals strong gloss-conditioned baselines while requiring up to an order of magnitude fewer function evaluations (NFEs) than diffusion-based approaches. Code and pretrained checkpoints are available at this https URL.

---


### 595. [CEFFYL: Modelling Deformable Object Shape for Improved Point Tracking](https://arxiv.org/abs/2612.11240)

**<font color=#1a73e8>作者：</font>** Rhodri Guerrier, Ahmad Darkhalil, Adam W. Harley 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Point tracking algorithms have consistently struggled with long-term and complex motion of objects. We introduce CEFFYL, a shape modelling method that utilises Canonical shape Embeddings and Feature Filtering to Yield Long-term point tracks. Specifically, we model the amodal representation of each pixel as a set of points on the rest pose of the object category. Once this mapping is established, correspondence and point tracking is estimated from this shared canonical space. We additionally learn a richer descriptor feature for local correspondences within the canonical space. We train CEFFYL on synthetic data of horses, particularly difficult objects to track due to their deformable nature and complex leg motion at speed. CEFFYL outperforms state-of-the-art point tracker AllTracker by 9.1 and 15.2 points on Horse10 and long Showground videos, respectively. We also outperform the single-frame DualPM shape model, the most recent work of this type, increasing performance by 9.9 and 8.1 points on the same metrics. We demonstrate generality to additional categories by training dog and cat models, with comparable gains (13.4 and 15.6 points respectively over AllTracker).

---


### 596. [Exact Hessian-Commutant Learning of Orthogonal Multi-Head Softmax Attention](https://arxiv.org/abs/2612.11244)

**<font color=#1a73e8>作者：</font>** Yutong Zhang, Yifan Zhu, Yaoran Yang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> A scalar-output attention layer combines the responses of all its heads. We recover each head's merged score matrix and value vector under an unknown orthogonal decomposition of the entire input space. Each head scores queries and keys using only its own subspace, has a nonzero value vector there, and has a score matrix invertible on that subspace. In input dimension $d$, we query $d$ first-token Hessian matrices and $d$ scalar outputs on pairs of tokens. A matrix commutes with all the probe Hessians if and only if it acts as one scalar on each head subspace. We find such a matrix with distinct scalars. Its eigenspaces reveal the head subspaces and their dimensions. Repeated-token outputs then give the sum of the value vectors. Projecting this sum separates the values, and the Hessians give the score matrices. This recovers the heads up to permutation in polynomial time in an exact-real spectral model. For noisy queries, we bound the error in the estimated space of commuting matrices and use observed eigenvalue gaps to certify head subspaces. Experiments measure parameter recovery from noisy Hessians and noisy scalar outputs.

---


### 597. [Complete Basis Canonicalization of Laplacian Eigenspaces with Moment n-Tuples](https://arxiv.org/abs/2612.11247)

**<font color=#1a73e8>作者：</font>** Omar Tahri  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Laplacian eigenvectors are a standard positional encoding for graph neural networks, but an eigenspace of dimension d has no preferred basis: any rotation or reflection in O(d) gives another valid one. Canonicalization methods such as MAP and OAP fix a basis from hashed node projections; whether a permutation-equivariant method can canonicalize every canonicalizable eigenspace has been left open. We treat the rows of an eigenbasis as a point cloud in R^d and use moment n-tuples, functions of the row moments that transform exactly like a vector of R^d. We prove that the values of all moment n-tuples span exactly the subspace fixed by the symmetry group of the eigenspace. Their rank therefore equals d if and only if the eigenspace is canonicalizable, and for symmetric eigenspaces the rank certifies which part can be fixed. The proof is elementary and constructive, and shows that existing methods use node weights that are too coarse on strongly regular and distance-regular graphs. On 700 symmetric graphs with 605 eigenspaces of dimension 4 to 35, the original MAP, FA-lap and OAP algorithms canonicalize none of the 102 canonicalizable eigenspaces and report hundreds of invalid successes; local moment n-tuples canonicalize all 102 in milliseconds, and a certified variant recovers the exact symmetry in all 605 cases. On 9,831 molecules from MOLTOX21 and ZINC, the baselines return a canonical basis that provably cannot exist for 87-97% of degenerate eigenspaces; our method never does and is exact on all 9,682 of them. On CFI graphs the baselines claim a basis for 87-99% of eigenspaces, none of which is canonicalizable. As a positional encoding on ZINC and MOLTOX21, our method matches the accuracy of existing canonicalizations while adding exact invariance and a certificate.

---


### 598. [Cross-Token Linear Adapter Modules for Efficient Text-to-Image Finetuning of Diffusion Transformers](https://arxiv.org/abs/2612.11251)

**<font color=#1a73e8>作者：</font>** Aryan Das, Rini Smita Thakur, Vinod K. Kurmi 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Text-to-Image generation has evolved from GAN-based approaches to diffusion models, with Diffusion Transformers (DiTs) emerging as efficient alternatives to U-Net architectures. Despite their promise, parameter and computation efficient adaptation methods for DiTs remain underexplored, with LoRA-based adapters trailing full finetuning in our experiments. We address these limitations by introducing Cross-Token Linear Adapter Modules (CLAM), a plug-and-play framework compatible with any DiT backbone that enables efficient finetuning while preserving image quality. Building on principles from Linear Attention, CLAM adds a cross-token memory updated with the Gated Delta Rule, where each write corrects the memory by its own prediction error. We further propose Progressive Correction Guidance (PCG), which applies the same error correction across depth by reading the noise estimate of each late block through the model's fixed output head, adding no parameters. With it, CLAM at 12 sampling steps outperforms full finetuning at 20 steps in FID on all five datasets, a 40% reduction in denoising steps. Across five datasets, with three training runs each, CLAM achieves the best FID and CLIP Score against nine parameter-efficient baselines and full finetuning while training only 0.77% of the backbone's parameters, validating its efficacy for efficient DiT adaptation.

---


### 599. [miniREM: a few-pass EM algorithm for Gaussian mixtures](https://arxiv.org/abs/2612.11252)

**<font color=#1a73e8>作者：</font>** Eyal Weiss  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Expectation-maximization (EM) for Gaussian mixtures reads the whole dataset at every iteration, and standard practice needs tens to hundreds of such passes. GPU implementations make each pass faster without reducing their number. However, online EM, the mini-batch alternative, is in no widely used library after a quarter of a century, because its batch and step sizes must be tuned per problem. We propose miniREM (mini-batch revival EM), which fits a diagonal Gaussian mixture in a few passes, whose number is its only setting. miniREM takes its batch and step sizes, unchanged, from the formulas of e-means, a few-pass replacement for k-means. Where e-means removes small clusters and reuses them to split large ones, miniREM removes a component and reuses it to split another only if the estimated gain in log-likelihood of the split exceeds the estimated cost of the removal. Both are computed from the responsibilities at no extra pass. We show that this cost approximates the loss of likelihood when the other components are held fixed and is not determined by the size of the component, so a rare component that alone explains some of the data is kept unless a split elsewhere gains more. We evaluate on embeddings with up to ten million rows and on classical benchmarks, all run only after method and protocol were fixed (one is a new setting of a dataset from the design). On them, miniREM reaches the held-out likelihood of exact EM at scikit-learn's stopping rule in two to five passes by the median over seeds, over ten times fewer than EM takes (up to ten passes when a confidence bound is required). On them, every existing method that we ran, including tuned online EM, is behind miniREM at equal passes. On the datasets used in the design, it needs up to twenty by the same median. miniREM supports diagonal covariances only and has no convergence guarantee. Code, protocol, and run records are public.

---


### 600. [RGB SLAM with Deep Flow Priors and Per-Pixel Planar Gaussian Representations](https://arxiv.org/abs/2612.11255)

**<font color=#1a73e8>作者：</font>** Pengchong Hu, Zhizhong Han  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> RGB SLAM aims to jointly estimate scene geometry and camera poses from an RGB image sequence. The problem becomes even more challenging with a growing demand for novel view synthesis in VR and AR. Recent methods map scenes and estimate camera poses with 3D Gaussian functions by minimizing rendering errors through 3D Gaussian Splatting (3DGS). However, the performance in image rendering and camera pose estimation is still limited due to issues including the lack of depth information, inadequate Gaussians under limited memory, and poor robustness in indoor or outdoor environments. To resolve these issues, we propose an RGB SLAM method. Our key idea is to employ a pretrained flow prior to estimate depth maps and camera poses during tracking, and learn per-pixel planar Gaussian functions for high-fidelity rendering in mapping. We leverage depth maps estimated with the flow prior to bridge tracking and mapping, which are highly parallelized for better efficiency. We report numerical and visual comparisons on widely used benchmarks to evaluate performance and validate our design choices. Extensive evaluations show great advantages over state-of-the-art methods in accuracy and robustness. Project page: this https URL .

---


> [!TIP]
> 当前位于：**551-600**（第 12/14 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | **551-600** | [601-650](./part-13.md) | [651-679](./part-14.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
