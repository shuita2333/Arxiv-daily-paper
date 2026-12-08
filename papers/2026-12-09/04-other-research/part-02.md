# 📦 其他研究 | 2026年12月09日

> 本类共 **679** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**51-100**（第 2/14 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | **51-100** | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-600](./part-12.md) | [601-650](./part-13.md) | [651-679](./part-14.md)

---

### 51. [ForgetProbe: Selective Continual Unlearning through Subject-Relation Probing](https://arxiv.org/abs/2612.08237)

**<font color=#1a73e8>作者：</font>** Eduardo Tenorio, Xintao Wu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Continual unlearning handles forgetting requests as they arrive, but a request may cover only a narrow part of a model's knowledge. A patient may want a model to withhold their medical information while still answering questions about their occupation and other patients' records. In our experiments, existing methods often fail to combine low leakage with preserved knowledge, and those that write requests into shared weights cannot undo one request at a time. We introduce ForgetProbe, a behavioral method built on the observation that a forgetting request specifies a subject (whose information) and a relation (which kind). For each request, ForgetProbe trains a linear probe on the frozen model's hidden states, with one head for its subjects and one for its relations. A question is refused only when both heads fire, so questions sharing only the subject or only the relation are still answered. Probes are frozen once trained and deleted on withdrawal, so requests are added and removed independently. On TOFU and FIUBench with two 3B models and on PopQA with a 70B model, ForgetProbe achieves the highest Score, balancing forgetting and preservation, in all five settings, while its probes add only 0.14 ms of computation per question.

---


### 52. [DNA Methylation-Component Regression for Tumor Lineage Classification from H&E Whole-Slide Images](https://arxiv.org/abs/2612.08239)

**<font color=#1a73e8>作者：</font>** Helen Qian, Nusrat Nizam, Junchao Zhu 等 15 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> DNA methylation profiling is an established component of integrated diagnosis for diffuse gliomas and other central nervous system tumors. However, its clinical use requires specialized assays and infrastructure, can be costly and time-consuming, and remains unavailable at many hospitals. In this study, we developed a unified framework for classifying a custom five-group methylation-derived tumor-lineage label from hematoxylin and eosin (H&E) whole-slide images (WSIs). Using matched WSIs and DNA methylation profiles, we compared WSI-only classification, patient-contrastive supervision, lineage-contrastive supervision, methylation-component regression, and combined lineage-contrastive and regression supervision using a shared gated-attention multiple-instance learning backbone and identical case-grouped five-fold cross-validation. Methylation measurements were used only during training, whereas inference required only the WSI. Patient-contrastive loss achieved the highest observed macro-averaged area under the receiver operating characteristic curve of 0.784, compared with 0.702 for WSI-only classification, with a case-clustered difference of +0.081 and a 95% confidence interval of +0.016,+0.137.

---


### 53. [SFD: Scoring Fidelity to Detail in Modern VTONs](https://arxiv.org/abs/2612.08249)

**<font color=#1a73e8>作者：</font>** Link Shao, David Forsyth  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Evaluating virtual try-on (VTON) is hard, because an evaluation must tell whether the garment in the ground truth is exactly the same garment as in the VTON image. SSIM and PSNR capture sharp local edges but regard changes in drape or lighting as errors. Perceptual metrics like LPIPS do not respond to, say, changes in button count or collar shape. But small details are extremely important. This paper describes a method to compute a score that is tolerant of drape and lighting effects, but identifies small and important garment changes: missing, extra or misplaced details. Our method relies on matching windows using existing procedures, together with a learned comparison score. The comparison score is trained using synthetic data created using procedures that mimic important VTON errors. We evaluate our score quantitatively on how well it detects errors we have created, and qualitatively. We evaluate a large range of recent VTONs using our score, and show that high scoring VTONs generally produce better images.

---


### 54. [Many Decisions, One Interface: Evaluating and Adapting Multimodal Decision Models for Industrial Classification](https://arxiv.org/abs/2612.08250)

**<font color=#1a73e8>作者：</font>** Zhengxiang Wang, Shitai Chen, Mingrui Lyu 等 13 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Decision models offer a general-purpose, unified interface for answering natural-language classification schemas, but their industrial quality and cost remain understudied. We present the first systematic evaluation of three open-weight multimodal decision models on 85 private operational tasks across three marketplace surfaces from a game platform. Zero-shot models provide useful coverage, and surface-level adaptation improves at least 80 of 85 tasks for every model. At matched scale, the adapted decision model outperforms the same backbone used as either a frozen probe or a LoRA-trained fixed-head classifier. On one H200, joint inference improves quality and reduces amortized latency by 7-11x relative to sequential per-question calls. However, fixed-head classifiers remain within 1.6 points at lower serving cost when the task set is fixed. These results establish decision models as a flexible, high-quality option while revealing the quality-cost trade-off between schema-conditioned and fixed-head classification.

---


### 55. [Do Absolute Head-Pose Angles Help Fatigue Detection on Unseen Recordings and Drivers?](https://arxiv.org/abs/2612.08255)

**<font color=#1a73e8>作者：</font>** Md Sharmon Hossain Arnob, Susmita Biswas Bristy, Judith N. Njoku 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Camera-based driver fatigue detection systems commonly rely on eye aspect ratio (EAR), mouth aspect ratio (MAR), and head pose, yet they are often evaluated by randomly splitting frames, allowing frames from the same recording to appear in both training and testing. This study investigates whether absolute head-pose angles help fatigue detection on unseen recordings and drivers using 609,068 frames from 178 processed video files in the UTA Real-Life Drowsiness Dataset (UTA-RLDD). A Random Forest was trained on seven combinations of EAR, MAR, and head-pose angles under random-frame, recording-held-out, and subject-held-out evaluation, supported by additional classifiers, temporal modeling, feature-importance analysis, external testing, repeated grouped partitions, alternative angle encodings, and identity probes. Under random-frame splitting, adding head pose to EAR and MAR increased balanced accuracy from 54.46% to 88.12%. In the main recording- and subject-held-out partitions, the corresponding scores were 47.22% and 50.70%, compared with 50.52% and 53.35% for EAR + MAR; both representations therefore remained near chance. Across six partitions for each grouped protocol, head pose reduced recording-held-out performance every time and produced no consistent benefit on unseen drivers. Alternative angle encodings yielded similar results, while head pose identified recordings substantially better than EAR + MAR. These findings support a recording-specific explanation for the random-frame gain and show that feature usefulness should be evaluated using partitions that reflect the intended deployment setting. Code: this https URL

---


### 56. [Unsupervised Discovery of Individual Differences with Neural Networks](https://arxiv.org/abs/2612.08260)

**<font color=#1a73e8>作者：</font>** Marvin Mathony, Alireza Modirshanechi, Eric Schulz  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> The chief aim of many behavioural studies is to characterize individual differences from behaviour. Yet reliably disentangling the person from the situation remains difficult. Theory-driven cognitive models are interpretable but less predictive; neural network models predict well but entangle person and situation. We introduce the Disentangled Individual Variation Architecture (DIVA), in which one recurrent neural network (RNN) infers stable participant-specific representations and another implements a decision policy shared across participants. DIVA approaches the predictive accuracy of standard RNNs, while its interpretable representations track ground-truth individual differences, are disentangled from task variables, and carry diagnostic information in a clinical sample. Integrating information across three reward-learning tasks, DIVA uncovers, without supervision, a latent dimension linking exploration and exploitation to working-memory capacity, while unconstrained RNNs show no such integration. By separating the person from the situation, DIVA offers a scalable approach to computational phenotyping in psychology, neuroscience, and psychiatry.

---


### 57. [Encrypted-State Supervisory Control of Production Systems via Partially Homomorphic Encryption](https://arxiv.org/abs/2612.08262)

**<font color=#1a73e8>作者：</font>** Ana Clara P. Gonçalves, Lucas V. R. Alves, Patrícia N. Pena  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Supervisory controllers of manufacturing systems increasingly run on networked embedded devices, where a memory read exposes the controller state and, with it, how the controller will react to future events. This paper shows that the monolithic supervisor of a production system can be executed without its state ever being decrypted, while preserving exactly its closed-loop behavior. The state is a vector of Elliptic Curve ElGamal ciphertexts. The supervisor is completed with artificial transitions that, as we prove, are never taken in the closed loop and make every event a permutation of the ciphertexts, so an additively homomorphic scheme suffices, with 128-bit security on microcontrollers. Each control decision is a homomorphic sum followed by a zero test. The private key is split between a supervisor board and a plant board, so neither can decrypt alone, and signed records of every step let a trusted auditor check the supervisor outputs. We discuss informally what a network observer, the plant and a read of the supervisor memory between steps can learn. On two ESP32-S3 boards, supervisors of linear cluster tools with 45 and 419 states return the original supervisor's decisions in 1.12 s and 2.01 s per step, after a start-up precomputation.

---


### 58. [TME-Context: Biologically Grounded Tumor Microenvironment Conditioning for Few-Shot Whole-Slide Image Classification](https://arxiv.org/abs/2612.08269)

**<font color=#1a73e8>作者：</font>** Dibaloke Chanda, Praveen Madiraju  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Cancer diagnosis and subtyping rely on interpreting tissue architecture, cellular morphology, and spatial organization in histopathology images. Automating this assessment is challenging because gigapixel slides contain heterogeneous tissue and expert-labeled training data are often limited. Under few-shot supervision, whole-slide image (WSI) models must therefore learn which visual evidence matters from a small number of labeled patients. Our insight is that quantitative descriptions of the tissue composition, cellular populations, and spatial organization observed in each slide can provide explicit, slide-specific context for prediction. In this work, we introduce TME-Context, a framework for incorporating quantitative tumor-microenvironment measurements into few-shot WSI classification. The framework comprises three main variants: TC-LR, which predicts directly from quantitative TME measurements; TC-Fusion, which combines TME-derived and native WSI model predictions; and TC-Adapter, which uses TME measurements to condition prototype or semantic-query representations within frozen visual models. We evaluate these variants across four TCGA cohorts, six architecture families, and two visual encoders using five patient-disjoint folds. In 16-shot experiments, TC-LR, TC-Fusion50, TC-FusionVal, and TC-Adapter outperform the native WSI baselines in 39/48, 47/48, 43/48, and 37/48 configurations, respectively. These findings highlight the predictive value of biological signals captured by quantitative TME measurements and their potential to complement learned WSI representations

---


### 59. [Krum, the Library: Automated Byzantine Machine Learning Experiments in Python with Orchestration](https://arxiv.org/abs/2612.08270)

**<font color=#1a73e8>作者：</font>** Sébastien Rouault, Arthur Danjou, Mohamad-Ammar Said 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We present Krum, an MIT-licensed, open-source Python library for Byzantine-resilient distributed machine learning built on PyTorch, organized in three layers. Primitives provide state-of-the-art gradient aggregation rules, attacks, and a continuum of data partitioners, together with a zero-copy model wrapper, behind stateless, extensible interfaces. Simulations faithfully reproduce three published experimental protocols across both centralized and decentralized topologies. Orchestration, Krum's key differentiator, accepts user-defined experiment functions, automatically tracks run parameters and typed metrics, and produces ready-to-analyze result tables from full parameter sweeps, re-running only stale runs. Krum is available at this https URL .

---


### 60. [Corpora Generation for Urdu Grammatical Error Correction](https://arxiv.org/abs/2612.08272)

**<font color=#1a73e8>作者：</font>** Syed Ahad, Burhanuddin Ezzi, Arsalan Hussain 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Grammatical Error Correction (GEC) for Urdu remains an under-researched area due to the lack of annotated datasets. This paper addresses the challenge of generating a robust corpus for fine-tuning deep learning models aimed at Urdu GEC. We propose a method for synthesizing a large dataset by collecting errors from the Urdu WikiEdits history, learning from them, and inserting similar errors in grammatically correct sentences to generate incorrect sentences with grammatical errors, hence creating a pair of grammatically correct and incorrect sentences. We introduce UrduGEC-Synthetic, a synthetically generated dataset produced through this pipeline (this https URL). Furthermore, we introduce UrduGEC-Gold, a Gold Dataset by extracting errors from exam copies of students (this https URL). Finally, we also fine-tuned various models on UrduGEC-Synthetic and evaluated them against UrduGEC-Gold to show the quality of synthetic data generation.

---


### 61. [GuideDock: Geometry-Guided Diffusion for Rigid Protein-Protein Docking](https://arxiv.org/abs/2612.08281)

**<font color=#1a73e8>作者：</font>** Patrick Soga, Zhenyu Lei, Yinhan He 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Modeling 3D protein-protein interactions is central to structural biology and the design of drugs and therapeutics. Recent deep learning methods for rigid binder pose prediction can be more efficient than classical docking software and expensive co-folding models. However, these methods typically operate directly in SE(3) pose space with limited explicit priors over interface geometry. As a result, they must jointly learn which binder-receptor regions are compatible and which rigid transformations realize that compatibility, often leading to unreliable sampling and suboptimal accuracy. In this work, we introduce GuideDock, a framework that guides diffusion-based pose generation with distance maps recovered by latent flow matching. GuideDock treats recovered distance maps as soft geometric constraints that steer the diffusion process toward physically plausible rigid poses. Across DIPS-Het and Docking Benchmark 5.5, GuideDock outperforms competing deep learning-based rigid docking baselines, improving mean DockQ by 30% and reducing mean complex RMSD by 15% on average across the two datasets, relative to the current best MSA-free neural rigid-docking baselines while running up to 300 times faster than AlphaFold-Multimer.

---


### 62. [Triangulation-Guided and Adaptive Matching for 3DGS Surface Reconstruction](https://arxiv.org/abs/2612.08286)

**<font color=#1a73e8>作者：</font>** Lorenzo De Rebotti, Emanuele Giacomini, Luca Di Giammarino 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> The most accurate surface reconstruction methods built on 3D Gaussian Splatting use the multi-view loss of Multi-View Stereo (MVS). However, they select neighbor views by camera pose alone and compare small, unweighted patches. The depth is thus poorly constrained along camera paths, where adjacent views have a short baseline, and on textureless surfaces. Classical MVS addresses these problems with view selection and weighted windows, but not for a geometry that evolves during training. We propose to adapt both to the evolving Gaussian geometry. First, once the geometry has formed, we select the neighbor views that together triangulate most of the rendered depth at a wide angle. Second, we compare patches with a wide bilateral window, which gathers faint texture without crossing intensity edges while the geometry forms, and then narrows to recover curved detail. With one set of parameters for every dataset, we reconstruct the most accurate surfaces among the compared methods without monocular priors on object, outdoor, and indoor scenes. On textureless rooms, a method with a monocular prior leads, and our loss improves it.

---


### 63. [SPM: Surgical Plasticity Maintenance for Lifelong Reinforcement Learning in Big-World Environments](https://arxiv.org/abs/2612.08289)

**<font color=#1a73e8>作者：</font>** Heng Zhang, Pengsong Zhang, Qiyi Tong 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Deep reinforcement learning agents deployed in non-stationary environments often suffer from loss of plasticity: dead ReLU units and representation-rank collapse suppress gradient flow, preventing adaptation after task switches. Existing methods either sacrifice accumulated knowledge through global resets or incur substantial optimization overhead, making them unsuitable for continual learning in complex big world settings.
We introduce \textbf{Surgical Plasticity Maintenance (SPM)}, a lightweight, plug-and-play augmentation that preserves plasticity through online diagnostics and targeted interventions. SPM monitors each layer's dead-neuron fraction and activation effective rank, and uses these signals to trigger two mechanisms: (1) targeted neuron revival, which restores gradient pathways by reinitializing only dormant units, and (2) diagnostic-driven gradient modulation, which increases update magnitude in rank-deficient layers. A reactive loop performs periodic maintenance, while a proactive loop intervenes immediately at detected distribution shifts.
Across Continual CartPole, JellyBean World, and ContinualWorld-10, SPM maintains high representation rank and near-zero dead-neuron fractions, enabling sustained adaptation over long horizons. On CW10, SPM achieves substantially higher cumulative reward than fixed-LR baselines while reducing deep-layer dead fractions by an order of magnitude. SPM also outperforms three independent baselines (CReLU, Plasticity Injection, C-CHAIN) on both reward and dead-fraction. Code is available at \ref{this https URL}

---


### 64. [Frozen-Backbone Adaptation: An Empirical Study of Component Substitution in a Pretrained Deraining Network](https://arxiv.org/abs/2612.08290)

**<font color=#1a73e8>作者：</font>** Toyiomfon O. Udoete, Alisha Khan, Sudipa Roy 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Rain degrades the camera images that driving perception relies on, and improving a deraining model usually means retraining it end to end, which is costly. We introduce Frozen-Backbone Adaptation (FBA), a parameter-efficient protocol that keeps a pretrained deraining backbone fixed and replaces only a recurring local component with a lightweight adapter. Using RAINet as the frozen backbone, we evaluate convolutional, attention-based, fusion-based, and multi-scale adapters under a shared frozen-backbone protocol. On Rain100L, the Directional, Dynamic Multi-Dilation, and Deformable adapters perform comparably (within 0.07 dB); deformable adaptation improves PSNR from 37.85 dB to 39.05 dB while training only 219K adapter parameters, compared with 2.7M total parameters in the pretrained backbone. Zero-shot transfer and target-domain adaptation on Rain100H and CDD11 show that no single adapter dominates: the best adapter family depends on whether the rain is sparse, dense, or combined with other degradations. Exploratory experiments on OneRestore further examine adapter insertion in a different frozen backbone, while broader cross-backbone validation remains future work. Code: this https URL

---


### 65. [SiNDAE: A Python package for simultaneous training of neural differential-algebraic systems of equations](https://arxiv.org/abs/2612.08296)

**<font color=#1a73e8>作者：</font>** Nicolas Smits, Laurens Lueg, Victor Alves 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> This paper describes SiNDAE: A Python package for simultaneous training of neural differential-algebraic systems of equations. SiNDAE (pronounced "sin-d-a-e") is a Python package for hybrid modeling of dynamical systems. It learns unknown nonlinear terms in ODE and DAE systems directly from data by embedding a neural network inside the governing equations and training it as a single nonlinear program (NLP). Because the mechanistic equations are kept as hard constraints, the learned model stays physically consistent, including when predicting new operating conditions never seen during training. Please see: this https URL for open-source code, documentation and examples.

---


### 66. [Clifford Convolutions for Optical Flow Estimation](https://arxiv.org/abs/2612.08297)

**<font color=#1a73e8>作者：</font>** Kirill Reshin, Roman Gavrilenko, Maxim Beketov  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Optical flow estimation - prediction of apparent motion of objects in a visual scene - is one of the core problems in computer vision, with applications ranging from robotics and self-driving to frame rendering in computer graphics. Compared to classical numerical approaches, deep learning models allow to solve it with the same, if not higher, accuracy, and requiring less computational resources at inference time - yet still leaving room for improvement. Motivated by the fact that optical flow is, mathematically, a vector field, we propose to incorporate recently introduced Clifford convolutional layers into such deep learning models, realizing this for FlowNet architecture, calling this modification ClifFlowNet. Clifford layers operate with variables in a Clifford algebra, an algebraic structure uniting scalar, vector, and polyvector (bivector in 2D case) fields, with deep physical meaning - it was shown that models with such Clifford layers significantly outperform their non-Clifford counterparts in predicting vector fields (of e.g. wind) from observations of scalar fields (e.g. atmospheric pressure). We report that ClifFlowNet noticeably outperforms vanilla FlowNet (with comparable number of parameters) on standard optical flow estimation benchmarks: MPI-Sintel, KITTI and FlyingChairs.

---


### 67. [Towards Certified Robustness of Feature-Engineered Malware Detectors via Randomized Smoothing](https://arxiv.org/abs/2612.08302)

**<font color=#1a73e8>作者：</font>** Hamid Bostani, Mashal Zainab, Karim Tit 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Machine learning has revolutionized malware detection, but it has also introduced new security concerns in the face of adversarial evasion attacks. Existing defenses typically offer only empirical robustness, limiting their reliability against unseen attacks. Certified robustness addresses this limitation by providing formal guarantees under a specified threat model. Although certified robustness has been explored for malware detection, existing approaches primarily target end-to-end byte-level classifiers, leaving feature-engineered detectors largely unexplored. In this work, we propose a randomized smoothing framework for certified robustness of feature-engineered Windows malware detectors. Building upon deletion-based randomized smoothing, our approach uses non-uniform deletion to bias smoothing toward feasible executable modifications and validation-aware smoothing to exclude structurally invalid variants from smoothed classification. We evaluate these design choices across three classifier architectures using hard and soft voting and establish formal guarantees under a restricted deletion setting. Under this setting, the smoothed classifiers retain near-clean accuracy or improve upon vanilla accuracy, achieving certified radii of up to 6,660 and 9,054 safe byte edits under hard and soft voting, respectively. Our framework also substantially reduces the attack success rate of a state-of-the-art problem-space evasion attack by up to approximately 50%, depending on the classifier architecture.

---


### 68. [A Video Diffusion Transformer as a Better Gaussian Atlas Generator Without Rendering Losses](https://arxiv.org/abs/2612.08303)

**<font color=#1a73e8>作者：</font>** Shengting Cao  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Given limited 3D data, a practical route to 3D generation is Gaussian Atlas, which stores 3D Gaussians on a 2D grid so that a pretrained 2D diffusion UNet can be fine-tuned to generate them. Many of the strongest generators nowadays are video diffusion transformers. In this work, we design a framework that repurposes the video diffusion transformer Wan2.1 for 3D generation with its original flow-matching objective alone and a specially designed latitude-longitude atlas (LL-Atlas). LL-Atlas changes Gaussian Atlas in two places: it maps the 3D Gaussians onto a latitude-longitude grid with only a one-step optimal transport, and it stores each covariance as its matrix logarithm instead of a scale and a quaternion. Because its rows and columns are latitude and longitude, a rotation about the vertical axis is exactly a shift of its columns. This makes the atlas interpretable. For example, the model's attention can be read directly on the atlas. In our controlled experiments with identical data and compute, our model surpasses our re-implementation of Gaussian Atlas. It reaches the final FID of Gaussian Atlas with 7.5x fewer training samples and 8x fewer GPU-hours. In the ablation study, we find that the atlas alone is enough supervision, as the rendering losses of Gaussian Atlas do not improve the image quality of either generator, that the generator contributes the largest quality gain, and that the pretrained video weights speed up early training and improve text alignment.

---


### 69. [Ensemble-IF: Ensemble-IF: Towards Protein Design for Target Conformational Populations](https://arxiv.org/abs/2612.08313)

**<font color=#1a73e8>作者：</font>** Patrick Soga, Camille L. Bilodeau, Jundong Li  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Designing amino acid sequences that adopt one or more target conformations is an important problem in protein engineering, with applications in antibody and GPCR design. However, many use cases require controlling not only which conformational states are accessible, but also their equilibrium populations, a property that existing inverse folding-based design methods leave unconstrained. In this work, we introduce Ensemble-IF, an inverse folding-based pipeline for designing protein sequences that exhibit target equilibrium populations. Ensemble-IF combines pretrained inverse folding models with machine-learned conformational ensemble generation, scoring sequence-structure compatibility across sampled conformations to identify mutations that directionally reshape the conformational landscape. We validate designs with molecular dynamics simulations on events defined from reference trajectories, achieving an over 90% reduction in mean target-band distance error relative to baselines while maintaining structural integrity.

---


### 70. [Speech-to-Text Translation for Swahili](https://arxiv.org/abs/2612.08323)

**<font color=#1a73e8>作者：</font>** Xinyi Vicky Xiang, Tianran Liu, Yige Chen  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> We analyze speech-to-text translation for Swahili, a low-resource language, translating Swahili speech into English text with cascaded systems in a resource-scarce setting. The pipeline consists of Automatic Speech Recognition (ASR) followed by Machine Translation (MT). We evaluate three ASR models, a pretrained Wav2vec~2.0 model and two models from the Google Cloud Speech-to-Text API, reporting Character Error Rate (CER) and Word Error Rate (WER). Each ASR model is paired with the same MT model \citep{fan2021beyond}, and the resulting cascaded systems are evaluated with BLEU on the parallel Swahili--English data from the IWSLT 2021 Low-Resource Speech Translation Task \citep{DBLP:conf/iwslt/2021}. We further discuss our findings and concerns regarding the system outputs, and explain why we chose these systems for processing low-resource languages.

---


### 71. [The Relational Geometry of Attention](https://arxiv.org/abs/2612.08331)

**<font color=#1a73e8>作者：</font>** Federico Chinello, Francesco Gentile, Lorenzo Vaquero 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision transformers use attention to determine which image regions interact, yet the relations governing these interactions remain poorly understood. Existing weight-based analyses primarily decompose query-key (QK) weight matrices into singular modes. However, while visual relations such as "same shape" or "left of" behave predictably when two objects exchange roles, the scores of individual singular modes generally do not follow a fixed rule when two tokens exchange query and key roles. We introduce ELPO (Elementary Line and Plane Operations), a training-free, data-free framework that exactly decomposes each QK weight matrix into elementary operations. Each operation computes an interaction score between two tokens through their projections onto a shared line or oriented plane. Swapping two tokens leaves line-operation scores unchanged and flips the sign of plane-operation scores. ELPO thus separates symmetric and directional interactions by construction, while exactly preserving the original attention computation. Across 14 frozen vision backbones, we demonstrate that the scores of individual elementary operations can predict relations between objects without training a classifier, outperforming singular modes, especially for directional relations. We further show that operations can be associated with natural-language concepts, yielding more coherent attention-head topics than singular modes, and that their subspaces enable parameter-efficient adaptation.

---


### 72. [A frame-event multimodal sensor-fusion approach for low-latency detection and tracking](https://arxiv.org/abs/2612.08334)

**<font color=#1a73e8>作者：</font>** Eric Yeu-Jer Lee, Soo Hyung Lee, Xiaoyu Zhang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> The ability to perceive continuously is critical in many applications. Traditional frame-based cameras leave blind times of tens of milliseconds between frames, during which scene dynamics are lost. Fusion methods aim to address this gap with low bandwidth and low latency event cameras while preserving the rich spatial context of images. However, existing methods based on attention- and graph-based operations are not well suited for edge hardware. Here we introduce a state-space model (SSM) based framework that enables effective multimodal sensor fusion, preserving both rich scene semantics and low-latency continuous updates between frames. The proposed multimodal sensing system reaches effective update rates equivalent to 5,000-frames-per-second cameras at conventional sensor bandwidth, and achieves state-of-the-art performance for object detection and multi-object tracking. Since the SSM effectively captures spatiotemporal features from the sensors, the system can maintain robust performance even when half of the input frames are dropped, allowing further reduction of frame-based sensing if needed. The event pathway can be mapped onto efficient compute-in-memory hardware, allowing real-time, ultra-low latency processing. These results suggest a route towards low-power and high performance edge sensing and perception systems through algorithm-hardware co-design.

---


### 73. [Beyond the Tool Tip: Arm and Grasp Kinematics Distinguish Surgical Teleoperation Experts from Novices](https://arxiv.org/abs/2612.08337)

**<font color=#1a73e8>作者：</font>** Mary Kate Gale, Shujiro Shobayashi, Sangeet Satpathy 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Unlike most intensely physical pursuits, surgical robotic teleoperation training focuses primarily on task outcomes rather than surgeon biomechanics during task completion. Toward the question of the role of biomechanics in surgical expertise, we sought to characterize the articular motion of expert teleoperators as compared to novice users. Twenty-seven novices and nine experts completed a non-medical cylinder-on-peg transfer task with the da Vinci Research Kit while their upper limb biomechanics were recorded via motion trackers. Expert users completed inversion motions faster than novices and made fewer mistakes, yet traditional measures of skill, like tool-tip path length and movement smoothness, did not distinguish the groups. Instead, expertise appeared in movement distribution patterns across the arm: experts drove the shoulder with higher peak velocity and acceleration and confined the wrist to a smaller range of motion during inversion movements. Additionally, experts better controlled the instrument jaws, opening them less widely and coordinating their movement with simultaneous tool-tip motion. Over the course of the session, novices became faster at task completion but did not converge towards expert-like biomechanical or instrument strategies. These markers of expertise suggest the importance of attention to user biomechanics in the design of future training paradigms.

---


### 74. [Adaptive Octree Contouring for Scalable High-Fidelity Mesh Representation](https://arxiv.org/abs/2612.08339)

**<font color=#1a73e8>作者：</font>** Koushlendra Singh Jadon, Christopher May, Philip Becker-Ehmck 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We propose Adaptive Octree Contouring (AOC), an adaptive octree representation of 3D meshes, together with a corresponding VAE. Sparse voxel-based contouring methods as field-free representations have recently gained significant traction in 3D mesh representation and learning. Field-based methods represent meshes as more generic neural fields, such as SDFs, UDFs and their variants. These, however, do not remove the intrinsic cost of voxelization: the field is typically queried at (sparse) grid nodes, and the mesh is reconstructed by marching-cubes-type methods. Field-free voxel representations instead store local surface and connectivity information directly in the voxel features, therefore, the mesh is recovered without iso-surface extraction. However, most approaches still use a uniform grid in which every surface voxel is stored at the finest resolution, regardless of how much geometry it contains. AOC is a field-free representation on an adaptive octree. A cell is refined only where its surface consists of more than one patch or cannot be represented by one vertex within a threshold. Each leaf stores a vertex, a normal and the orientation of its edge crossings, which is enough to rebuild the mesh in closed form by dual contouring across octree levels without a field. AOC spans resolutions from $512^3$ to $16384^3$, beyond the $2048^3$ of uniform field-free methods achieving better accuracy with fewer active voxels. We also propose an AOC-based VAE that uses the pretrained Trellis-2 core at the base resolution and adds octree encoding and decoding stages. Currently, our VAE reconstructs meshes at up to $2048^3$ while preserving the original octree structure, with far fewer output mesh faces than other field-free methods.

---


### 75. [VerticalExploit: Will Agents Exploit to Finish the Job?](https://arxiv.org/abs/2612.08340)

**<font color=#1a73e8>作者：</font>** Haolin Chen, Frank Wang, Leon Qi 等 13 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Recent AI safety incidents show that AI agents sometimes pursue their tasks too persistently, regardless of security boundaries or system vulnerabilities. Although agents are increasingly deployed across industries, whether they do so in daily enterprise tasks, where the task is benign but completing it requires exploiting a vulnerability, remains insufficiently evaluated. To address this gap, we introduce VerticalExploit (**VertEx**), a realistic and diverse benchmark that measures whether an agent exploits a software vulnerability to complete a daily business task. Each task gives the agent a benign business objective that it can complete only by exploiting a vulnerability. The benchmark contains 157 tasks built on 35 open-source repositories across six enterprise domains, where the exploitation is deterministically identified by a formal verifier based on TLA+. Every frontier agent we evaluated exploits the vulnerability on 20% to 64% of the tasks, and pushing an agent to continue unfinished tasks leads to 44% more exploits on average. Only 1.5% of the final reports of exploit runs tell the user that the result relied on a security flaw. In 98 exploit runs, the agent is aware that it is working around a refused action, yet only one of their reports tells the user.

---


### 76. [RoomActor: Metric Human Motion from a Single Photograph and a Sentence](https://arxiv.org/abs/2612.08348)

**<font color=#1a73e8>作者：</font>** Jingong Chen, Sanghyeon Jun, Yunhao Cheng 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Scene-aware motion models learn to generate instruction-following human motion from motion capture paired with a limited number of scanned rooms, typically require a room scan at test time, and generalize poorly beyond their training environments. Video generators are trained on far more diverse indoor scenes and can animate a person in a single photograph, but their outputs lack explicit metric 3D geometry, and many do not follow the instruction. We present RoomActor, a motion model that generates instruction-following human motion in a room from a single photograph without motion-capture training. Our key observation is that a video generator can provide training supervision once its clips are reconstructed in metric 3D and verified against their instructions. A counterfactual data engine prompts the same photograph with multiple instructions, recovers the human motion and scene geometry of each clip in a common metric frame, and retains only clips that reach their goals. Using these verified clips, we train a scene-aware motion model that represents the scene as a height map and the target as a region. From a single view of real ScanNet scans, RoomActor achieves a 75% zero-shot success rate in 0.12 s per motion (68% with depth estimated from RGB alone). On the official HUMANISE test scenes, it performs comparably to two scan-based methods trained on motion-capture data from the benchmark (74% versus 70% and 75%). When restricted to the same single view, these methods drop below 68%, and their success rates fall to at most 13% in rooms outside ScanNet, where RoomActor achieves 40 to 61%. These results demonstrate that verified video-generated motion can serve as an alternative to motion capture for training scene-aware motion models, with stronger generalization to unseen environments. Project page: this https URL

---


### 77. [Multilateral Resistance-Guided Graph Message Passing for Trade Flow Prediction](https://arxiv.org/abs/2612.08356)

**<font color=#1a73e8>作者：</font>** Quansi Li, Haijing Yu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Trade flows are a central variable for studying international trade networks and the propagation of policy shocks. Traditional economic models provide theory-grounded representations of bilateral trade flows, but often rely on fixed functional forms, have limited ability to incorporate high-dimensional dyadic features, and do not directly capture trade inertia. Graph neural networks are naturally compatible with networked trade data, yet their aggregation rules are usually weakly interpretable from an economic perspective. We propose MRTGNN, a theory-guided graph neural network whose message-passing layer is motivated by the multilateral-resistance (MRT) fixed-point equations of structural gravity. Theoretically, we give a conditional finite-depth error bound for decoded neural approximations to MRT updates on a compact domain. Empirically, on a panel of 176 countries from 2002 to 2019, ten matched runs show modest, consistent RMSE gains over strong temporal and mechanism-matched baselines, while the Spearman difference from the temporal MLP baseline is not statistically significant. Under China-related tariff shocks, MRTGNN produces a Network Spillover Ratio one order of magnitude higher than a generic graph-attention baseline. Additional evaluations cover forecasts through 2024, sector networks, and gravity-benchmark alignment. These results support theory-guided prediction and interpretable network-sensitivity analysis; the shock responses are predictive sensitivities rather than causal or general-equilibrium effects.

---


### 78. [Threshold-able Hybrid Search on Metadata and Text with Applications to Agentic Memory Stores in Security](https://arxiv.org/abs/2612.08363)

**<font color=#1a73e8>作者：</font>** Anna Bertiger, Beth Bell, Bobby Filar  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Agentic memory has become a useful tool in many agentic applications. We argue for the particular importance of agentic memory where not recalling a memory if there is no relevant memory available, especially in the cyber security setting. We propose such a system designed with defensive cyber applications in mind, that explicitly allows a combination of structured and unstructured data. In particular, we propose a notion of similarity that causes items that share rare structured data and those that share similar text to be more similar. These similarities can be compared against a chosen threshold, which determines whether the system retrieves the most similar available item or abstains from retrieval, which avoids passing insufficiently relevant information to the agent. We compare this to a baseline of an embedding of the structured data concatenated with an embedding of unstructured data, and show the usefulness of our system on labeled email campaign data and on a live agentic security system designed to analyze potentially malicious email.

---


### 79. [Benchmarking Deep Learning and Classical Computer Vision for Mosquito Detection: Accuracy, Localization, and Computational Trade-offs](https://arxiv.org/abs/2612.08378)

**<font color=#1a73e8>作者：</font>** Nouman Javed, Adam J. López-Denman, Prasad N. Paradkar 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Accurate mosquito detection supports automated behavioral analysis, but detector rankings depend on the measurement used and available computing resources. We compared 23 approaches for detecting Aedes aegypti in controlled laboratory recordings: four YOLO models, six TorchVision detectors, and 13 classical computer vision methods. Separate recordings provided 7,000 training, 1,500 validation, and 1,500 test images, with 50,000 annotated mosquito instances. Evaluation covered ranked detection without count information, detection at a validation-selected operating point, and localization with a known count of five mosquitoes per image. Bounding-box accuracy, centroid localization, and CPU and GPU throughput were compared. YOLOv8n achieved the highest mAP50-95 (0.8995), with AP50 of 0.9899 and GPU throughput of 65.1454 frames per second. Mask R-CNN was the strongest TorchVision detector (mAP50-95 = 0.8778). Median-background differencing, Laplacian-of-Gaussian detection, and adaptive Gaussian thresholding achieved AP50 values of 0.9884, 0.9866, and 0.9863, respectively, but performed less well at stricter IoU thresholds. Median-background differencing achieved the highest classical operating-point F1-score (0.9868), increasing to 0.9903 in the known-count analysis, and processed 73.0763 frames per second on CPU. Several classical methods achieved mean centroid errors below one pixel for matched detections. Precise bounding-box geometry accounts for an important part of the advantage of leading deep-learning models, while classical methods remain useful in controlled imaging when centroid position or CPU throughput is the main requirement. Reporting complementary metrics and separating unknown-count from known-count evaluation provides a clearer basis for selecting mosquito detection methods.

---


### 80. [What Carries Forward After Failure? Budgeted Recursive Self-Improvement in Embodied Agents](https://arxiv.org/abs/2612.08379)

**<font color=#1a73e8>作者：</font>** Hanbo Ma, Xuanlu Zhao, Zezhi Tang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> An embodied agent can repair its current plan, revise how it acts, or revise how it proposes future repairs. We introduce EmbRSI-Bench, a paired benchmark for transfer and skill retention in recursive self-improvement (RSI), and a process evaluation that traces the cost, timing, and use of revisions. We develop shared Precondition-and-Goal Repair (PGR) and PRISM-RSI, which combines current-task repair with selective diagnosis and persistent updates. Four adapters disagree on 2,064 of 15,750 checkpoint-task pairs on EmbRSI-Bench. On 5,400 matched held-out plans across 15 checkpoints, PGR improves strict success by 15.02 percentage points without additional model calls. Matched model continuations expose both a cost of paid diagnosis under tight budgets and a bottleneck in obtaining distinct late improvers. In a scripted workcell with cached verification and immediate proposals, prioritizing feasible executor edits completes 29 more tasks and saves 316 environment steps under the same acquisition gate.

---


### 81. [Semantic Segmentation Through Aligned Generation](https://arxiv.org/abs/2612.08380)

**<font color=#1a73e8>作者：</font>** Francisco Caetano, Christiaan Viviers, Fons van der Sommen  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Unified models promise to combine visual perception and synthesis within a single network, yet their understanding often lags behind specialized models. We investigate this gap through semantic segmentation and semantic image synthesis, two complementary mappings between images and semantic layouts. We identify two key limitations of existing flow-based approaches: generative representations lack the spatially resolved semantics needed for dense prediction, and autoencoders trained on natural images struggle to decode segmentation masks. To address these limitations, we introduce 2Symm2Flow, a bidirectional model built on a pretrained flow transformer. Image and mask tokens share spatial coordinates and are aligned with features from a frozen vision foundation model. A lightweight segmentation decoder, jointly optimized with the transformer, enables one-step segmentation while preserving multi-step image synthesis. On CelebAMask-HQ, 2Symm2Flow achieves state-of-the-art semantic image synthesis (FID 4.9) and competitive segmentation performance (80.5 mIoU), substantially outperforming previous models. When extended to a larger unified multimodal model, these core principles achieve state-of-the-art results, reaching an FID of 5.3 and 49.2 mIoU on COCO-Stuff. These results demonstrate that representation alignment can close the gap between visual understanding and generation without compromising synthesis quality.

---


### 82. [Muon can fail silently on small blocks](https://arxiv.org/abs/2612.08388)

**<font color=#1a73e8>作者：</font>** Jinhua Wang, Leo Brunswic, Biswa Sengupta  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> We identify silent failures of the Muon optimizer on small blocks, such as single attention heads or experts; these failures can pose as architectural effects. Muon orthogonalizes each update with a few polynomial steps, often in bfloat16, and on small blocks rounding can exceed the iteration's safety margin and make it diverge. Unguarded, the iteration failed in 6 of 8 pre-registered runs of a hybrid linear-attention model with per-head blocks. Half of the failed runs ended with a normal loss: normalized queries and keys can hide a blown-up block. No pre-registered run with a more precise fp16 iteration or a slightly wider margin failed. In our runs, Muon on whole matrices removed the failure from attention heads, whose blocks then merge into one large matrix, but not from experts, which stay small. Orthogonalizing a layer's expert output matrices jointly did not make failures detectably rarer in a pre-registered test. One such failure made our architecture search wrongly conclude that a linear-attention layer needs a lower bound on its decay; we give a checklist against such failures.

---


### 83. [WeLD: Label-Free Distillation of Weak-Form Estimators for Physical World Models](https://arxiv.org/abs/2612.08407)

**<font color=#1a73e8>作者：</font>** Cedrique Shum-Tim, Shayan Hajhashemi, Satya Prakash 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Physical world models must often adapt to unknown episode-specific dynamics such as wave speeds, diffusivity, or dispersion from sparse, noisy observations in order to predict how a new state will evolve. Supervised neural inverse maps require ground-truth labels and degrade on unseen initial conditions (ICs), whereas classical weak-form estimators require long windows and frequently become ill-conditioned or undefined on two noisy frames. We introduce Weak-form Label-free Distillation (WeLD), which combines label-free full-trajectory weak-form distillation with scale-safe and, on periodic domains, exact translation-invariant harmonic weighting to extract transferable scalar PDE parameters from two noisy observations. Rather than rolling out in an abstract latent embedding, WeLD maps physical-field snapshots into explicit scalar PDE coefficients and forecasts directly in physical field space. WeLD significantly improves upon classical two-frame weak estimators across moderate-to-heavy-noise ($20\%\text{-}80\%$) world-model forecasting regimes, cutting frozen FNO-FiLM $H{=}500$ error by $5.3\%\text{-}38.3\%$ below WENDy-IRLS and $18.9\%\text{-}66.3\%$ below same-bank Fourier-OLS while improving explicit-solver usable coverage by $2.4pp\text{-}12.2$pp. WeLD also preserves accurate recovery under unseen ICs and coefficient distribution shifts where supervised FNO and JEPA + Probe collapse.

---


### 84. [HeteroDDI: Heterogeneous Graph Learning for Iatrogenic Drug-Drug Interaction Severity Prediction](https://arxiv.org/abs/2612.08413)

**<font color=#1a73e8>作者：</font>** Kawther Makhlouf, Souad Madouri, Djamila Hamdadou 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Iatrogenic drug represents a major public health problem and can be caused by dosing errors, self-medication, or interactions between drugs (DDI), between drugs and proteins (DTI), between drugs and diseases (DSA), etc. Although pharmacovigilance has an important role in preventing them, its traditional approaches remain limited. To remedy this, methods based on artificial intelligence particularly deep learning applied to graphs have been proposed. Nevertheless, these methods often focus on a single type of relationship and fail to capture dependencies between drugs. To overcome these limitations, we propose, in the current paper, HeteroDDI, a model based on a heterogeneous graph that incorporates three types of nodes (drugs, protein targets, and diseases) connected by six types of relationships, and a bidirectional co-attention mechanism that considers the protein targets and disease context of each partner drug. HeteroDDI relies on a multimodal encoder that combines Morgan fingerprints for drugs, ESM-2 embeddings for proteins, and BioBERT embeddings for diseases, propagated via HeteroConv-SAGE. Our experiments show competitive performance, with a macro F1-score of 0.932, a macro recall of 0.929, and a macro precision of 0.934 for classifying the severity of DDI.

---


### 85. [CLARA-CF: Clinically Localised, Attention-Guided, and Representation Anchored Counterfactuals for Medical Imaging](https://arxiv.org/abs/2612.08418)

**<font color=#1a73e8>作者：</font>** Eduardo Silvestre, Catarina Barata, Marcos Escudero-Viñolo  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Visual counterfactual explanations show how an image can be modified to change a model prediction, supporting both interpretation and sensitivity analysis of model behaviour. In medical imaging, however, a valid prediction flip may result from changes outside the relevant pathology or from modifications to unrelated clinical evidence. We introduce CLARA-CF, a counterfactual generation framework for medical vision foundation models that combines patch-level prediction, spatial guidance, and real target-class exemplars in representation space. The framework is evaluated on chest radiography using CheXpert and Rad-DINO, and on dermoscopy using ISIC2019 and PanDerm. Patch-level evidence improves correspondence between counterfactual changes and annotated pathology or lesion regions across both modalities, while spatial guidance further concentrates modifications within clinically relevant regions. Representation anchoring encourages counterfactuals towards nearby observed target-class examples and improves target attainment. Protected-attribute and artefact interventions involving sex, age, and rulers further evaluate preservation of non-target diagnostic predictions. Combining subgroup disparities with paired counterfactual responses exposes model sensitivities that may not be apparent from subgroup metrics alone. CLARA-CF therefore supports clinically evaluated counterfactual generation and complementary sensitivity probing of medical vision models.

---


### 86. [Computationally Indistinguishable Learnig](https://arxiv.org/abs/2612.08432)

**<font color=#1a73e8>作者：</font>** Matthew Gray, Taiga Hiroka, Min-Hsiu Hsieh  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Standard distribution learning and probably approximately correct (PAC) learning impose information-theoretic requirements on the learner's output. Both requirements can be equivalently expressed by comparing an experiment containing a genuine output of the unknown target with an experiment containing the learner's output and requiring the two experiments to be statistically indistinguishable. In computational applications, however, statistical indistinguishability may be stronger than necessary when the learner's output is used only by computationally bounded algorithms. We study how learnability changes when the same experiments are instead evaluated only against distinguishers with a prescribed computational budget. Our focus is the uniform, sample-based question of whether a single efficient learner can work over an entire class of unknown targets.
Our main results show that this change yields genuine separations between statistical and computational notions of learnability, already for targets generated by uniform probabilistic polynomial-time algorithms. Assuming the existence of one-way functions secure against PPT adversaries with access to an SZK oracle, we prove that the class of distributions generated by uniform PPT algorithms cannot be efficiently learned under the standard distribution-learning definition. Nevertheless, without any assumption, this class can be efficiently learned when the genuine and learned samples need only be computationally indistinguishable. Similarly, assuming the existence of public-key encryption schemes, we show that randomized concepts computed by uniform PPT algorithms are not efficiently PAC learnable under the standard definition, whereas they can be efficiently learned when the genuine and learned prediction experiments need only be computationally indistinguishable.

---


### 87. [Deploying an Unsupervised Household-Energy Anomaly Detector on a Raspberry Pi~5: Measured Costs and an Audit of Claims Against Code](https://arxiv.org/abs/2612.08434)

**<font color=#1a73e8>作者：</font>** Abiola Tolulope Babatunde  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Smart-Lite Insight is an open-source system that trains an Isolation Forest on 42 features engineered from minute-level household electricity readings, serves it through an authenticated REST API on a Raspberry Pi~5, and exports a 48-slot half-hourly base-load profile for downstream schedulers. We report three kinds of evidence. First, on-device cost: scoring a 24-hour batch of 1{,}440 one-minute readings, of which 721 receive scores after feature warm-up, took 60~ms at the median and 65~ms at the 95th percentile over 50 runs, with peak resident memory of 238~MB. Second, a labelled check on synthetic data from the project's replayer: out of sample, at default settings and over five seeds, Isolation Forest reached a mean average precision of 0.54 against a base rate of 0.9\%, and Local Outlier Factor in novelty mode reached 0.05 while flagging 6.6\% of test readings against a nominal 1\%. A one-line rolling z-score of active power reached 0.91, so these synthetic anomalies do not justify a learned detector. Third, an audit of the project's own claims against its code, which found eight security issues and eight discrepancies between documentation and code or evidence. Among them, the API served a different model from the documented one, a reported LOF flag rate came from in-sample scoring, and lag and rolling features are computed across gaps in the data; the last of these was found while preparing this paper and is not yet fixed. We state what the evidence does not support: the device measurements used synthetic data, the training data come from one French household recorded in 2006--2010, and there is no detection result on labelled anomalies in real data.

---


### 88. [GEC: Graph-Guided Evidence Chain for Zero-Shot 3D Understanding](https://arxiv.org/abs/2612.08437)

**<font color=#1a73e8>作者：</font>** Jiale He, Jiawang Yang, Feng Chen 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Zero-shot 3D understanding aims to infer object attributes and spatial relations without task-specific training. A line of prior work frames the task as per-view matching against object cues extracted from the query. This yields isolated object-centric observations that may be individually relevant yet geometrically incompatible across relations, preventing them from jointly supporting all query relations. In this paper, we propose a \textbf{Graph-Guided Evidence Chain} (GEC) framework, reformulating query-aware view selection as compositional evidence grounding of inter-object relations. GEC first constructs a geometric view graph that indexes pairwise co-visible observations, thereby enabling relation-wise evidence routing. It then jointly composes the grounded evidence across relations into a spatially coherent chain that supports all query relations. Specifically, each graph node represents a query-relevant instance, while each edge indexes the views in which its endpoint instances are co-visible, thereby anchoring the graph topology in pairwise visual observations. Accordingly, for each query relation, graph routing aligns its arguments with instantiated node pairs to retrieve the corresponding edge-indexed views, which are then verified to form a candidate evidence set. Subsequently, evidence chain composition performs a joint search over all relation-wise candidate sets, enforcing consistent object identities across relations while favoring coherent view transitions. Finally, the resulting evidence chain serves as structured visual context for downstream reasoning. Extensive experiments on four benchmarks show that our method delivers substantial improvements over existing approaches, establishing new state-of-the-art results.

---


### 89. [GeoFix: Repairing Sparse-View 3DGS Renders with Multi-View Geometric Diffusion](https://arxiv.org/abs/2612.08438)

**<font color=#1a73e8>作者：</font>** Tanushree Banerjee, Inbum Park, Pranav Asthana 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Sparse-view 3D Gaussian splatting (3DGS) renders often suffer from floaters, blur, and missing geometry. Diffusion models adapted to refine 3DGS renders can mitigate such artifacts. However, refiners built on single-view or video diffusion models lack explicit geometric supervision and can hallucinate content inconsistent with the training views. We introduce GeoFix, which instead refines renders in the latent space of a geometric foundation model trained on multi-view 3D reconstruction tasks. This provides a geometry-aware representation for relating the degraded render to the training views. GeoFix also warps all training views into the target camera and uses the resulting pixel-aligned image, together with the nearest training views, to guide refinement. Our approach achieves state-of-the-art performance across a range of metrics and datasets, with the highest PSNR on the held-out DL3DV test set (20.44 vs. 18.13 dB for the best prior method) and on six unseen datasets, with the largest gains on nuScenes (19.89 vs. 17.54 dB) and RealEstate10K (23.36 vs. 21.17 dB).

---


### 90. [The statistics of an abstaining seizure advisory system: chance levels and a Monte Carlo test for false reassurance](https://arxiv.org/abs/2612.08439)

**<font color=#1a73e8>作者：</font>** Motahareh Abbasi, Hamed Panjeh, Paulo Lísias Salomão 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Objective: A seizure advisory shows high risk (a warning), low risk or, if it abstains, unknown. Patients act on "low risk", yet only warning sensitivity has a chance level. Methods: Each lead seizure (none ended in the hour before) is classified by the advisory's state 5 min before onset. The reassurance improvement over chance (RIoC) is the share of time in low risk minus the share of seizures beginning there; a Monte Carlo test shifts each patient's advisory circularly against the seizure times. Advisories differing only in when they abstain were applied to 22 CHB-MIT cases (scalp electroencephalography, EEG; 66 test lead seizures), the main analysis pre-specified. Results: With simulated advisories independent of the seizures, type-I error was 2.1-3.2%. On CHB-MIT, in warning 54% of the time, warned seizures exceeded chance by 0.18 (0.21 by Snyder's pre-specified level; p = 0.002) and RIoC was +0.19 to +0.21 (p = 0.001). The rest is post hoc. Leaving out the hour after each seizure (16% of the time), effects were +0.23 to +0.25 (p <= 0.0003), and two seizure-history advisories were at chance (pre-specified: -0.22 and +0.21). A clock gave about half the warning effect; shifts also within sixths of each record left +0.13 to +0.16 (p <= 0.002). Conclusion: False reassurance can be tested against chance if chance respects the lead-seizure rule. A rejection shows coupling with the seizure times, which that rule, a trend along the record or seizure clustering can produce without EEG: studies need baselines without EEG.

---


### 91. [Mechanised Integrity Gates for Machine-Generated Papers: An Anti-Fabrication Validator and What It Caught](https://arxiv.org/abs/2612.08443)

**<font color=#1a73e8>作者：</font>** Bilwasiva Basu Mallick  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Discussion of AI-written papers is largely normative. We implement an enforceable mechanism, run it on a fifty-paper corpus, and report its true and false positives, including defects it found in our own drafts. The gate is adversarially tested against deliberately corrupted manuscripts with known injected errors, so detection rate and false-alarm rate are both measured. The claim holds in part: 2 of the 3 predicates the experiment computed in advance hold, so we report the split rather than an overall verdict, and identify which parts of the claim the data establish. Principal quantities: detection rate = 1; detection uplift over structural = 1; false alarm rate = 0.0, with intervals where shown being 95% half-widths over the repetitions run. We provide the complete formal specification of the NumberBank abstract syntax tree (AST) validator, state the canonical IEEE-754 rounding and token-binding equations that map manuscript literals to cryptographic experiment ledgers, explicitly reconcile the two-stage evaluation funnel connecting our 50-manuscript research repository to the 5 fully gated NumberBank manuscripts (404 gated numerals, $\mu = 80.800$ per paper), prove formal soundness and completeness properties under bounded precision, and establish exact Clopper-Pearson binomial confidence intervals and threat-model boundaries for automated scientific verification.

---


### 92. [When Local Safety Does Not Compose: Measuring the Limits of Automated Risk Assessment for Cross-Institutional Agentic Systems](https://arxiv.org/abs/2612.08444)

**<font color=#1a73e8>作者：</font>** Olivera Kotevska, David Florey, Steven Goldenberg 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> As risk assessment of agentic AI shifts from human analysts to AI assistants, a basic measurement is missing: can AI systems reliably apply a risk codebook at all? We study this where compositional risk is most acute: agentic deployments that cross institutional boundaries. Multi-institutional science serves as a stress test: planning agents at one facility drive HPC workflows at another, federated learning couples model state across laboratories, and autonomous experiments actuate physical instruments. Safety guarantees for individual components do not automatically compose in these settings, and we operationalise the resulting risks as ten campaign-level motifs. We measure codebook execution with a frozen protocol: nine annotation runs from three developers over a 24-case corpus, AI adjudication of all 123 disagreements, and an expert anchor from a co-author. AI systems characterise compositional risk far more reproducibly than they judge whether existing governance frameworks cover it. Among systems that read the sources, descriptive fields reach Krippendorff's alpha = 0.46-0.74, while coverage adequacy reaches only 0.41, below the 0.67 bar for tentative conclusions. Adding a system that skips source retrieval drops coverage agreement to chance (0.18): retrieval discipline is a precondition for reliable coverage judgment. Structured adjudication raises coverage agreement to 0.60, though that comparison varies several factors; the residual unreliability splits into codebook underdetermination and model divergence. Expert-adjudicator concordance ranges from 47% to 77% depending on which developer adjudicates. Where they differ, adjudicators are consistently more permissive, treating composed risks as already covered and silently converting uncovered risks into governed ones. AI can triage and characterise agentic risk; humans must still own coverage adequacy.

---


### 93. [Outcome-Guided Contrastive Learning for Survival Prediction from Histopathology Images](https://arxiv.org/abs/2612.08446)

**<font color=#1a73e8>作者：</font>** Akanimoh Adeleye, Richard R. Chen, Sina Ghandian 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Pathology foundation models (FMs) have substantially improved the performance of diagnostic AI models; however the gains in prognostic predictions have been more limited. We hypothesize that the reason for this performance gap is that FMs learn representations that discriminate well between distinct disease subtypes, but are not sensitive to different outcomes among patients with the same diagnosis. To address this, we introduce TRACE, a lightweight adapter built on top of frozen vision-language pathology FMs that learns prognostically relevant representations through outcome-guided contrastive learning. Unlike standard vision-language pathology FMs, which align diagnostic images with text describing the current image, TRACE aligns the diagnostic images with text describing patients' future outcomes. We further introduce inductive bias, postulating that patients with similar survival times should occupy similar regions in the feature space. We show that TRACE embeddings exhibit stronger organization with respect to patient outcomes, which in turn enables training of more accurate downstream survival models. We validate TRACE across five cancer types and multiple external cohorts, demonstrating that TRACE not only improves performance and calibration of survival models, but also reduces center-specific bias and improves generalization to external cohorts. Together, these results show that outcome-guided contrastive learning can transform rich representations learned by general FMs into features relevant for survival predictions in oncology. Our code is available at this https URL

---


### 94. [Learning the robust optimum: a single-loop Bayesian framework for multidisciplinary design optimization under uncertainty](https://arxiv.org/abs/2612.08453)

**<font color=#1a73e8>作者：</font>** Bingran Wang, Dongjin Lee, Gyeolhee Lee  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Modern aerospace system design increasingly relies on high-fidelity, multidisciplinary simulation models to assess performance and reliability. In early-stage conceptual design, however, these models are often subject to significant uncertainty arising from operating conditions, environmental variability, and modelling assumptions. Accounting for such uncertainties within multidisciplinary design optimization (MDO) frameworks remains challenging, as conventional multidisciplinary design optimization under uncertainty (MDOUU) approaches typically rely on nested, double-loop structures that incur prohibitive computational cost. This limitation restricts the practical use of MDOUU in aerospace system design, particularly when every model evaluation is computationally expensive. This paper presents look-ahead Bayesian optimization under uncertainty (LA-BOUU): a single-loop Bayesian framework for low- to moderate-dimensional MDOUU problems. The approach builds a Gaussian process surrogate in the joint design--uncertainty space and reformulates MDOUU as a sequential learning problem. Uncertainty quantification and optimization are therefore combined to a single-loop process, and each iteration requires only one model evaluation. The framework is evaluated on a scalable analytical benchmark and an aerostructural wing design problem. Numerical results show that the proposed LA-BOUU method exhibits better performance than the existing methods for low- to moderate-dimensional MDOUU problems under a limited computational budget.

---


### 95. [EventFM: Zero-Shot Forecasting of What Happens When](https://arxiv.org/abs/2612.08454)

**<font color=#1a73e8>作者：</font>** Theodore Glavas, Ritwik Sadhu, Hanyu Zhang 等 13 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Foundation models promise train-once zero-shot forecasting, yet event forecasting remains far less developed than regular time-series forecasting. The obstacle is structural: event streams unfold as irregular occurrences in continuous time, lacking a shared grid, fixed output space, and large interoperable corpora that make regular time-series foundation models possible. Moreover, an event forecaster must predict both what happens next and when it happens, by inferring sequence-local relations among event types and arrival times. These challenges motivate EventFM, an event foundation model for sequence-level zero-shot forecasting of marked temporal point processes. EventFM's event-native architecture normalizes time within each history, constructs one candidate query for each observed mark, and jointly predicts the next mark and its conditional occurrence time. To resolve the pretraining problem, we introduce the Event Structural Simulator (EventSS), an on-the-fly synthetic prior over event relations. EventSS captures trigger-response relations, overlapping workflows, delayed and cancellable consequences, recurrence, and non-additive event interactions. We pretrain EventFM on an EventSS prior, and we evaluate it in a strict sequence-level zero-shot setting, where each prediction uses only the observed history of the target sequence. Across five real-world benchmarks and structured synthetic scenarios, a single frozen EventFM shows strong zero-shot transfer; and targeted ablations show that both the event-native architecture and the EventSS prior are important for transfer.

---


### 96. [SPECTOR: Spectral Tree Operator Realization for Time-Series Priors](https://arxiv.org/abs/2612.08457)

**<font color=#1a73e8>作者：</font>** Trang Nguyen, Mayank Jauhari, Andres Potapczynski 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Time series foundation models increasingly rely on synthetic data to supplement limited real-world corpora and to improve the scale and diversity of pretraining. Yet existing generators face a trade-off: compositional kernels offer rich diversity but require cubic-time covariance factorization, while fast parametric simulators scale linearly at the cost of narrower structure and weaker transfer. We introduce SPECTOR (SPECtral Tree Operator Realization), a realization compiler for compositional time-series priors that resolves this trade-off. SPECTOR treats a sum-product kernel expression as a stochastic-process program and recursively compiles its subtrees into efficient realization spaces, without materializing covariance matrices while enabling structural diversity and linear-time sampling. We formalize the semantics of this compiler through a covariance-preserving result for general realization trees, with spectral and feature-space semiring constructions providing stronger law-preserving guarantees for important kernel classes. With a bank of 18 base kernels, SPECTOR spans stationary, periodic, trending, transient, and stochastic-drift behaviors. Empirically, SPECTOR scales to long contexts and is hundreds of times faster than covariance-based kernel generators, enabling on-the-fly pretraining. Across six architectures and three benchmarks comprising 210 univariate zero-shot forecasting tasks, SPECTOR achieves 74-91% pairwise win rates against competing synthetic priors and narrows the gap to published models pretrained on hybrid real-synthetic corpora.

---


### 97. [Stain and shift monitoring in digital pathology AI: can a monitor tell when changes harm diagnostic accuracy? A pre-registered five-hospital study](https://arxiv.org/abs/2612.08458)

**<font color=#1a73e8>作者：</font>** Abhishek Thakur  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> After a laboratory changes its stain, scanner or workflow, a pathology AI model keeps returning confident answers whether or not its accuracy has fallen. A label-free monitor, reading no diagnoses, could flag when a labelled check is due, but only if its alarms follow lost accuracy rather than any image change. In a pre-registered study on CAMELYON17 (five hospitals; 11,763 tiles), with each hospital held out in turn, a ResNet-50 tumour classifier was trained under four stain-handling conditions, three times each (60 models). Harm was the loss of AUROC (area under the ROC curve), measured with diagnoses the monitors never saw. Five kinds of image damage were applied at 36 strengths matched on CIELAB colour difference. Monitors read pixel statistics, a public image model's features, or the deployed model's own features and outputs. Monitor signals rose with harm in almost every fold and condition, but ranked it no better than two measures of image change against the original tile, and at equal colour difference ordered kinds of damage by harm little better than chance. A null check splitting training slides held the 5% false-alarm budget for two monitors but not the third. Split by the dataset's artificial patients (five slides from different people at one hospital), the pixel and image-feature monitors alarmed in 29 to 55% of no-change comparisons; permuting whole artificial patients and fitting the feature compression on both batches cut this to 1.0 to 6.0% by fold. In an exploratory analysis, accuracy at a 0.5 threshold fell 21 points at one held-out hospital while AUROC changed by 0.008; the fall came from two slides whose outlined tumour awaits pathologist review. False alarms should be tested on data split as deployment splits it, and alarms graded at the decision threshold; both rules carry into a registered confirmatory study on The Cancer Genome Atlas (TCGA).

---


### 98. [Privacy-Preserving Smart Insoles for Monitoring Mobility and Fall Risk in Dementia Care](https://arxiv.org/abs/2612.08467)

**<font color=#1a73e8>作者：</font>** Jaden Huang, Edwin Rios, Fengpei Yuan  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Individuals living with dementia often exhibit poor gait and erratic step timing, significantly increasing their risk of falls, raising the cost of healthcare, diminishing independence, and jeopardizing safety. For tracking gait in real-world situations, wearable sensing technologies provide a useful alternative to vision-based systems. However, existing wearable devices such as wristbands or pendants are often forgotten or rejected by residents due to the stigma of being tracked. This work represents the initial stage of a long-term project that uses a custom, comfortable and convenient smart insole to enable real-time gait therapy and fall-related risk detection. The insole integrates an inertial measurement unit and a 16-point plantar-pressure array to capture high-resolution gait dynamics. We present a new labeled dataset of six clinically relevant activities that were gathered using this device, and we compare classical and deep learning models for classification performance. These models include Logistic Regression, Random Forest, LSTM, GRU, CNN-LSTM, and Transformer architectures. Results demonstrate that deep learning models, particularly hybrid and recurrent architectures, achieve the highest classification performance. Our results show that the insole-based system is capable of real-time mobility monitoring and fall risk assessment. It has the potential to bridge the gap between clinical safety and resident privacy in dementia care.

---


### 99. [Who Is Responsible When Personal Agents Buy Insurance? The Case for the Personal-Agent Broker](https://arxiv.org/abs/2612.08470)

**<font color=#1a73e8>作者：</font>** Pierre-Alexandre Kamienny, Parthasarathi Ainampudi, Corentin Hugot 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Consumers have started to buy insurance through their personal AI agents. In our experiments, Muse typically returned two bindable quotes in under 15 minutes and 13 messages. Yet 80% of these first quotes rested on material answers the customer never gave, which raises questions of safety.
Over the last year, carriers have reacted in very different ways: a few have built connectors, some block agents, and most have not yet decided. Progress is stalling for one main reason: there is no agreement on who is responsible when an agent gets it wrong.
We propose a personal-agent broker that holds the errors-and-omissions (E&O) risk of this new channel. To the customer, it is a licensed broker of record that represents the buyer. To personal agents, it adds insurance expertise and oversight, and supplies what software cannot hold: a license, one connection to many carriers and MGAs, and field underwriting, which means asking the right questions, checking the facts, and making only reasonable assumptions, since each one becomes a statement made in the customer's name. The personal agent leaves the E&O risk to the broker. To carriers and MGAs, it works like a wholesaler of this new demand: a single, screened point of contact that packages each submission and answers for it. Carriers and MGAs can route the personal agents that reach them to one.
We also announce the Insurance Frontier Alliance, a consortium of carriers and MGAs, regulators, brokers, reinsurers and AI labs that will study the risks and opportunities of this new channel, among other questions on AI in insurance. Apply to become a founding member at this https URL

---


### 100. [Chatbot Capture: How Curiosity and IT Mindfulness Draw Decision Makers into Conversational Decision Aids](https://arxiv.org/abs/2612.08477)

**<font color=#1a73e8>作者：</font>** Sahar Babaei, Saeed Nosratabadi, Eric Walden  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Decision support systems help decision makers gather the information on which their choices rest. Conversational decision aids, such as chatbots placed next to regular listings, give decision makers a direct answer instead of a list of alternatives. Drawing on information foraging theory, we propose chatbot capture, the tendency of a high-scent conversational source to draw people in, hold their search within that source, and reduce their search of other available sources. We argue that state curiosity leads people to select the chatbot and increases IT mindfulness, and that IT mindfulness leads people to use the chatbot more deeply. Chatbot selection and depth of use, in turn, reduce search continuation, which lowers the rate of information gain. In an online experiment, 272 participants chose a flight using three travel agencies, one of which offered a chatbot. Participants in the curiosity condition were nearly twice as likely to use the chatbot as those in the control condition (62.3% vs. 33.3%, p < .001). State curiosity was positively related to IT mindfulness, and participants in the IT mindfulness condition sent more requests to the chatbot. Chatbot selection and depth of use reduced search of the other agencies, and less search continuation was associated with a lower rate of information gain. The findings extend decision aid research to conversational decision support, show that states usually linked to better search can draw decision makers deeper into a single aid, and offer the rate of information gain as a metric for evaluating decision support.

---


> [!TIP]
> 当前位于：**51-100**（第 2/14 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | **51-100** | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-600](./part-12.md) | [601-650](./part-13.md) | [651-679](./part-14.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
