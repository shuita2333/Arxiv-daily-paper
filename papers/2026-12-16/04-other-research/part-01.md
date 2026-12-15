# 📦 其他研究 | 2026年12月16日

> 本类共 **595** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**1-50**（第 1/12 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：**1-50** | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-595](./part-12.md)

---

### 1. [Future-Context Requirements for Streaming Accent Conversion: A Controlled Study Using Causal Phone Translation](https://arxiv.org/abs/2612.19050)

**<font color=#1a73e8>作者：</font>** Dipesh Tripathi  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Streaming foreign accent conversion systems choose a lookahead budget and report a single end-to-end latency, but to our knowledge no prior work densely sweeps that budget while reporting algorithmic and computational latency separately. Using a causal phone translator as a controlled probe, we sweep 21 lookahead budgets from 0 to 640 ms with every other factor held fixed, and report five results. First, phone error rate falls smoothly at -0.045 PER per doubling (R^2 = 0.98) with no locatable knee: a piecewise fit is preferred under every axis treatment, yet the breakpoint moves between 40 and 180 ms and the narrowest bootstrap interval spans 2.6 octaves. We instead identify saturation onset near 340 ms against a repeatability floor measured from deliberate fixed-seed repeats, leaving 45.3% relative PER reduction unclaimed at a 40 ms budget. Second, a pre-specified hypothesis that vowels and approximants benefit more from future context than stops, fricatives, affricates and nasals is not supported: bootstrapping over speakers rather than phone tokens, the between-group difference is +0.040 with a 95% interval of [-0.010, +0.101]. Third, canonical-phone prediction benefits more than realized-phone transcription at matched capacity (1.55x), and more still at canonical-deviation positions (1.32x). Fourth, repeating the sweep on a second causalised encoder changes the answer: wav2vec 2.0 starts within 0.011 PER of WavLM at zero lookahead yet gains 3.9% from 640 ms against WavLM's 63.3%, with a weak non-monotonic response (R^2 = 0.10 against 0.99) reproduced at a second seed and unchanged at five times the training budget. Neither the exchange rate nor the curve shape is a universal property of the task. Fifth, per-chunk compute depends only weakly on lookahead, moving at most 7.6% across a 17x change in algorithmic latency. We release the harness and per-condition outputs.

---


### 2. [The Last Mile of Model Safety: Targeted Model Repair](https://arxiv.org/abs/2612.19057)

**<font color=#1a73e8>作者：</font>** Pratinav Seth, Ashim Dhor, Saisab Sadhu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> An organization may depend on a foundation model that meets its requirements for capability, latency, infrastructure, and workflow integration, yet fails one bounded behavioral requirement. It then needs to correct the failed behavior without reopening behavior it has already tested and approved. We study targeted model repair: a controlled offline update to an existing checkpoint, evaluated against a specification of what must change and what must remain intact. We turn an audit or production finding into a scoped correction, regression-test the resulting checkpoint, and return it with the evidence needed to accept, revise, or reject it. We apply the workflow to two selectivity problems, multilingual safety and cybersecurity assistance. Both repairs improve their target and carry a cost elsewhere: the multilingual repair raises benign over-refusal and stereotype-confirming answers, and the cybersecurity repair refuses more legitimate security requests. A candidate is useful only when its effects on legitimate utility, capability, fairness, and linguistic behavior remain acceptable for the deployment in question.

---


### 3. [CloudGym: Can AI Agents Manage Shared Cloud Infrastructure?](https://arxiv.org/abs/2612.19067)

**<font color=#1a73e8>作者：</font>** Minghao Li, Ziqian Liu, Daqian Ding 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Managing cloud infrastructure requires substantial expertise and operational effort, motivating automation with AI agents. As cloud infrastructure is inherently shared, cloud management agents must coordinate with other participants whose actions can invalidate their plans or block their operations. Existing evaluations largely focus on static plans or isolated execution, leaving coordination in shared environments insufficiently tested. We present CloudGym, a benchmark for evaluating cloud management agents in live, shared cloud infrastructure, with 102 cases spanning 19 AWS services and 65 resource types. Each case introduces controlled concurrent participants whose actions create incompatible requirements, ambiguous targets, or temporary execution conflicts. Semantic oracles use initial and final cloud states and the record of activated participants to check whether outcomes satisfy the task intent under a specified resolution policy. To support reliable evaluation, an automated pipeline generates these cases from existing management tasks and certifies their behavior through execution against AWS. Our evaluation shows that frontier agents perform poorly on CloudGym, with the top-performing model, Opus 5.5, achieving an overall pass rate of 34.3% compared with 97.1% in isolated execution. This gap highlights coordination as a major obstacle to agentic cloud management. We open-source the CloudGym dataset and evaluation framework on Github to enable future research.

---


### 4. [Implementing Equivariant Neural Networks: A Survey of Representations, Operators, and Readouts](https://arxiv.org/abs/2612.19084)

**<font color=#1a73e8>作者：</font>** Mingzhe Xuan  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Equivariant neural networks encode how predictions must change when an input is transformed. Their implementations nevertheless differ in a more consequential respect: which geometric information they store, which interactions they permit, and which outputs they can recover. This survey develops a mathematical account of these choices, emphasizing three-dimensional geometry while connecting Euclidean point clouds to group signals and fields on manifolds. We organize the subject around feature representations, equivariant operators, and readout maps, and use this organization to relate invariant and scalar--vector networks, irreducible and Cartesian tensor networks, group convolutions, local frames, geometric algebras, and implicit directional fields. Throughout, we distinguish equivalent coordinate realizations from restricted operator families, exact continuous constructions from their discretizations, and equivariant outputs from additional physical properties such as conservativity. Low-order decompositions and symmetric configurations expose differences that architectural names can obscure. A common account of angular bandwidth, multiplicity, body order, output size, and numerical error then supplies conditions for meaningful comparisons of expressivity and computational cost. Elementary defect bounds and a reproducible quadrature study illustrate how finite implementations depart from continuous equivariance. The aim is to make the mathematics sufficiently explicit to guide implementation without identifying equivariance alone with information preservation, universality, or efficiency.

---


### 5. [Applications of Number Theory in Cryptography](https://arxiv.org/abs/2612.19121)

**<font color=#1a73e8>作者：</font>** Navita Mishra, Razvan Teodorescu  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> We explore an application of the statistics of the nontrivial Riemann zeta zeros to cryptography. These zeros are closely tied to the distribution of the primes, and their normalized nearest-neighbor spacings appear to follow the eigenvalue statistics of the Gaussian Unitary Ensemble (GUE), a conjectured connection known as the Montgomery-Odlyzko law that is supported by extensive numerical evidence. We give a self-contained introduction to the relevant random matrix theory, including a maximum-entropy derivation of the Gaussian distribution and an explicit computation of the GUE eigenvalue distribution in the $2\times 2$ case. We then propose an encryption scheme in which the secret key is the index $n$ of a zeta zero $a_N(n)$ and the challenge is to count the zeros in the interval $[\alpha\, a_N(n), \beta\, a_N(n)]$ for public $1<\alpha<\beta<2$. With the key, the answer requires a search of order $O(n)$; without it, we argue that an attacker succeeds with probability of order $N^{-1}$, where $N$ is the number of publicly tabulated zeros.

---


### 6. [UC-DiffuMambaNet: a diffusion-aware Mamba--attention network for Mayo endoscopic severity grading in ulcerative colitis](https://arxiv.org/abs/2612.19125)

**<font color=#1a73e8>作者：</font>** Pan Ma, Hao Zhou, Hao Wu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reliable Mayo endoscopic severity grading is important for treatment selection and mucosal-healing assessment in ulcerative colitis (UC). However, automated grading is difficult because inflammatory signs are fine-grained, spatially diffuse, and ordinal. We propose a diffusion-aware Mamba-attention network for UC severity grading, called UC-DiffuMambaNet. UC-DiffuMambaNet contains three novel modules: (1) the Severity Mamba Mixer (SMM), which first enhances lesion-relevant tokens. It then uses dual-time-constant selective state-space modeling to preserve local lesion texture and carry attenuated inflammatory evidence across weak or discontinuous mucosal regions; (2) the Medical Window Attention (MWA), which further combines local window details with cross-window context from representative tokens, using a lesion-aware gate to balance local and global cues; and (3) the Auxiliary Hierarchical Classification Head (AHCH), which provides auxiliary coarse-to-fine ordinal regularization. On a private clinical dataset (Dataset A) and the public LIMUC dataset (Dataset B), UC-DiffuMambaNet achieved ACC/QWK/F1 scores of 91.49\%/96.39\%/90.93\% and 80.01\%/87.60\%/74.19\%, respectively. Ablation studies showed that SMM provided the largest single-module gain. SWA improved robustness on heterogeneous public images, and the hierarchical head served as an auxiliary ordinal constraint in the full model. This framework demonstrates potential as a computer-aided tool for endoscopic grading, assisting clinicians in more efficient and consistent UC severity assessment.

---


### 7. [Solar Radio Burst Detection Based on Multi-Prototype Guided Semi-Supervised DETR](https://arxiv.org/abs/2612.19127)

**<font color=#1a73e8>作者：</font>** Qiao Cheng, Hao Zhou, Hao Wu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Real-time detection of solar radio bursts (SRBs) is essential for solar physics research and space weather warning. Labeling spectra from solar radio spectrometers requires domain expertise in astronomy, as burst events exhibit large scale variations, weak signatures, complex noise, and a long-tailed distribution. Current fully supervised models require extensive manual annotation. Semi-supervised models require only limited annotations and are more suitable for this application. But existing semi-supervised object detection (SSOD) frameworks for SRB detection still exhibit insufficient detection accuracy and unstable this http URL this paper, we propose a multi-prototype-guided SSOD transformer for SRB detection (Multi-Prototype Guided Semi-Supervised Detection Transformer for Solar Radio Burst, MGSDETR4SRB). It aims to reduce label dependence through multi-dimensional prototype-guided pseudo-label filtering, improving supervision for tail classes and low-quality samples. We design structure-guided prototype consistency learning and uncertainty-based consistency learning, suppress noise propagation, and enhance the recognition accuracy of weak-signal bursts and multi-scale bursts. The model exhibits stable training and achieves high-precision detection of Type II, Type III, Type III s, Type IV, and Type V bursts. Experimental results show that the $mAP_{50}$ of the proposed model reaches 87.9\%, and the recall increases from 83.3\% to 91.7\%. In particular, the detection performance is significantly improved for the tail class Type IV as well as for Type III and Type III s bursts, which are easily confused with noise. The proposed method achieves high-precision SRB detection, providing a useful reference for other astronomical information processing tasks with limited annotated data.

---


### 8. [LightningHead: Audio-Driven DiT with Motion-Appearance Warping for Real-Time One-Shot Portrait Animation](https://arxiv.org/abs/2612.19132)

**<font color=#1a73e8>作者：</font>** Yudi Ruan, Eric Sheen, Huaiqu Feng 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Diffusion-based models have demonstrated strong generative capacity for portrait animation, yet their substantial computational overhead hinders deployment in real-time, interactive avatar systems. We introduce LightningHead, a lightweight, audio-driven portrait animation framework that supports real-time, one-shot, and arbitrarily long talking-head generation on consumer-grade GPUs. Given a single reference image, LightningHead enables full-duplex interaction, yielding expressive facial dynamics during speech and natural, responsive behaviors during listening. We first train a motion-appearance warping model that separates avatar videos into appearance features and motion latents. A KL-regularized motion encoder extracts motion latents on a smooth, motion-structured manifold suitable for diffusion-based motion synthesis. An audio-conditioned Diffusion Transformer (DiT) is subsequently trained to generate temporally coherent motion latents within this manifold. To retain rich audio semantics in a streaming setting, we propose Contextual Audio Queuing (CAQ), a mechanism that encodes long-range audio context while computing features only for the current temporal window. In addition, we introduce a latent contrastive synchronization loss to improve audio-lip alignment directly in the motion latent space. To facilitate comprehensive evaluation, we construct LightningBench, a benchmark comprising carefully curated in-the-wild videos. Extensive experiments show that LightningHead attains state-of-the-art performance, while achieving 27.4 FPS on a single NVIDIA L4 GPU.

---


### 9. [Physiologically Guided Assessment of Left Ventricular Function and Measurement Reliability in Echocardiography](https://arxiv.org/abs/2612.19134)

**<font color=#1a73e8>作者：</font>** James Wilson, Daniel Miller, Thomas Clark  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> \textbf{Background:} Echocardiographic estimation of left ventricular ejection fraction (LVEF) depends on identifying cardiac phases and integrating information across repeated beats. Fixed-length video analysis may overlook beat-to-beat variability and variation in image quality, potentially affecting the reliability of automated measurements.
\textbf{Methods:} We present EchoCycle, a physiologically guided framework for analyzing long echocardiographic recordings. A soft cardiac-phase tokenizer identifies candidate cardiac cycles and aligns their temporal coordinates. Hierarchical state-space encoders summarize myocardial motion within individual cycles and integrate information across cycles. A quality-aware aggregation mechanism and a robust cycle-consistency objective separate unreliable image observations from meaningful physiologic variability. The evaluation uses the EchoNet-Dynamic dataset to assess LVEF regression, reduced-LVEF classification, robustness to temporal and acquisition perturbations, and the utility of uncertainty for identifying predictions that warrant review.
\textbf{Interpretation:} This framework provides a physiology-informed, quality-aware approach to quantifying cardiac function and assessing measurement reliability across clinical cohorts.

---


### 10. [Omni Referring Expression Segmentation for Earth Observation](https://arxiv.org/abs/2612.19142)

**<font color=#1a73e8>作者：</font>** Junjie Zhou, Liang Yao, Chuanyi Zhang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Referring expression segmentation has shown promise as a unified interface for diverse Earth observation tasks. Yet this unification has primarily expanded task coverage, while target specification remains predominantly text-based. This leaves a gap between model capability and natural user interaction. Users may specify a target through text, speech, or a visual example, alone or in combination. To accommodate diverse forms of user input, we study omni referring expression segmentation, where a single model supports text, speech, and visual references in all seven non-empty combinations. We start with data and modeling perspectives. On the data side, we construct OmniRSeg-70K by extending existing image-text-mask annotations with speech and category-matched visual references, yielding 69,853 samples across 26 categories with shared target masks. On the modeling side, we develop OmniRSeg, which maps available prompts into a common condition-token interface, allowing heterogeneous cues to jointly guide target-image feature extraction and mask prediction. By combining full-prompt and individual-prompt supervision with coordinated gradient updates, OmniRSeg enables multimodal collaboration while preserving the standalone capability of each modality. OmniRSeg achieves the best segmentation performance among the evaluated modality-specific methods. With all three prompts, it outperforms the strongest evaluated multimodal fusion baseline by 18.96 percentage points, while reducing computational overhead. Models and data are publicly available at this https URL.

---


### 11. [Within Budget: Embedded mmWave Human Pose Estimation](https://arxiv.org/abs/2612.19145)

**<font color=#1a73e8>作者：</font>** Nicole Rosi, Andreas Nicolaou, Chang Gao 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Millimeter-wave (mmWave) radar is increasingly used for human pose estimation (HPE) because it operates in poor lighting and captures less identifiable information than cameras. However, existing models target GPU- and CPU-based workstations that consume several tens of watts and cost hundreds of dollars. Moving HPE to microcontrollers (MCUs) would reduce cost and power consumption, enabling battery-powered deployment and keeping sensor data on-device. The key challenge is fitting the complete pipeline within MCU memory budgets. Existing models can exceed MCU flash capacity by $100\times$ and contain operators unsupported by embedded runtimes. We present mMCUPose, to our knowledge the first fully embedded mmWave HPE system, running preprocessing and inference on an MCU with 1 MB of flash and 320 KB of RAM. Starting from an established high-end HPE model, we resolve runtime incompatibilities, simplify its architecture, and redesign its temporal backbone to recover accuracy, evaluating the resulting architecture across three public datasets. We then optimize preprocessing and jointly configure the input dimensions, reducing model flash and RAM requirements by $28.4\times$ and $30.4\times$ relative to the runtime-compatible baseline. The complete MCU-side pipeline occupies 202.0 KB of flash and 246.8 KB of RAM while consuming 2.2 W. Evaluated on a newly collected dataset from seven participants, our system achieves a within-subject MPJPE of 5.16 cm, a 29.0% increase over the high-end baseline, while producing 8.7 pose estimates per second. These results demonstrate the feasibility of mmWave HPE on MCUs with roughly $30\times$ smaller model memory requirements and $40\times$ lower computing power consumption, with the reported accuracy tradeoff.

---


### 12. [Acquisition-Consistent Evidence Assessment for Local Findings in Sparse-View Computed Tomography](https://arxiv.org/abs/2612.19146)

**<font color=#1a73e8>作者：</font>** Oliver Bennett, Emily Carter, Thomas Clark 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> \textbf{Background:} Sparse-view computed tomography (CT) can introduce spatially structured artifacts that resemble small focal abnormalities. A high-confidence image-based prediction is therefore insufficient to establish that the evidence underlying a candidate finding is stable under changes in angular sampling.
\textbf{Methods:} We develop ViewGuard, a lightweight evidence assessment framework that combines reconstruction from all acquired angles with two reconstructions from complementary interleaved angular subsets. A shared regional classifier estimates evidence within each subset, and a validation-fitted fusion model combines the full-acquisition score, subset mean, and disagreement. A separate review-priority score evaluates whether disagreement adds information beyond classifier confidence. We performed a computational study with 480 thoracic cases, including a held-out set of 80 cases, across 12, 24, and 48 projection angles.
\textbf{Results:} At 12 views, fusion achieved an AUROC of 0.922 and a Brier score of 0.111, compared with 0.920 and 0.122 for the all-acquired reconstruction classifier. At 24 and 48 views, fusion did not improve AUROC or Brier score. Adding subset disagreement to confidence did not improve selective classification at the sampled retention fractions. Paired bootstrap intervals for AUROC differences included zero at all budgets.
\textbf{Interpretation:} Complementary angular reconstructions provide an explicit representation of regional evidence stability without collecting additional projections. The findings identify conditions and limitations for evaluation across CT acquisitions.

---


### 13. [Generalized Multimodal Industrial Anomaly Detection](https://arxiv.org/abs/2612.19150)

**<font color=#1a73e8>作者：</font>** Zhe Zhang, Mingxiu Cai, Gaochang Wu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multimodal industrial anomaly detection (MIAD) aims to detect and localize subtle defects from sensor inputs (e.g., RGB images (R), point clouds (P)), and/or text descriptions (T). Despite great advances, a couple of limitations remain: (1) Separate investigation of individual problem settings (e.g., distinct inputs), leading to minimal knowledge transfer and sharing of technical insights in between. (2) Limited study of generalizable detectors able to tackle varying settings all together. In response, we put forward the \textit{generalized MIAD} task, a unified perspective characterized by (1) maximizing the joint use of whatever data are available for model training; (2) maximizing the usability and harnessing of such a trained model across diverse deployment settings. As the first attempt to address this, we introduce \textit{GemiAD}, a generalized MIAD framework that supports a variety of input configurations (e.g., R, P, R+P, R+T, R+P+T) in a single architecture. This is made possible by learning per-modality representations and learning to aggregate heterogeneous matching cues from whatever input modalities are in place end to end. To enhance optimization, we generate synthetic anomalies spatially aligned across images and point clouds in the feature space of training data, and derive a modality dropout scheme. Extensive experiments on two standard benchmarks, MVTec 3D-AD and Eyecandies, show that GemiAD consistently outperforms state-of-the-art methods across a variety of input configurations and evaluation conditions (e.g., full-shot single-class and multiclass learning, zero-shot cross-class and cross-dataset transfer). Code and models will be publicly available.

---


### 14. [Is One Direction Enough? Visual Embedding Rankability for Image Quality Assessment](https://arxiv.org/abs/2612.19151)

**<font color=#1a73e8>作者：</font>** Arpita Nema, Rajesh Sureddi, Weisi Lin 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Image quality assessment (IQA) models are evaluated by how well their predicted scores correlate with human mean opinion scores (MOS). This evaluation does not quantify the extent to which their hidden representations are ordered by quality scores. We estimate a single linear direction in frozen IQA representations, the rank-axis, and measure how well the projections of images onto it are ordered by quality scores (rankability). We further propose the Rank-Axis Isometry Score (RAIS) for spacing along the axis, and quality-embedding alignment (QEA) measures for the native feature geometry. Across nine IQA models, three layer depths and eight benchmarks, a rank-axis outperforms the model's own fine-tuned head in 52 of 70 encoder-dataset pairs and retains 97.8% of the performance of a nonlinear upper bound. The native latent space is only weakly ordered by quality scores (mean Anchor-QEA: 0.35). Our findings demonstrate that a single linear direction effectively captures perceptual quality ordering in IQA representations, even when such ordering is not explicit in their latent-space geometry.

---


### 15. [DCDformer: All-in-One Weather Restoration with Cross-Scale Linear Log-Normal Attention](https://arxiv.org/abs/2612.19152)

**<font color=#1a73e8>作者：</font>** Linge Li, Chao Mu, Jiyu Wang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> All-in-One weather image restoration aims to recover images degraded by diverse adverse weather conditions. Many unified methods rely on a global conditioning signal, which can be suboptimal when degradations vary spatially within an image. We propose a degradation-conditioned dyadic Transformer (DCDformer) that performs region-aware processing via two complementary streams. The alignment-centric stream adopts deformable attention to capture locally structured degradations. The cross-scale stream introduces Cross-Scale Linear Log-Normal Attention, which applies degradation-conditioned temperature/bias modulation and cross-scale key/value augmentation to improve long-range context modeling with linear complexity. To couple the two streams, a Degradation-Conditioned Router (DCR) produces a pixel-wise routing map to adaptively integrate the two streams without explicit weather labels, and a Dyadic Confidence Modulator (DCM) further applies confidence-based weighting to the multi-stage integration of paired features. Experiments on WeatherBench, RESIDE-SOTS, and Test2800 demonstrate improvements over unified baselines.

---


### 16. [ProSGS: Spatiotemporal Turbulence Generation via Probabilistic Subgrid-Scale Closure](https://arxiv.org/abs/2612.19157)

**<font color=#1a73e8>作者：</font>** Can Yang, Xin Zhang, Zhenzhong Wang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Existing diffusion-based approaches for physical modeling often produce overly smooth turbulent flow fields with degraded fine-scale structures. A resolved turbulent flow can admit many plausible fine-scale realizations, making their generation particularly challenging. To address this, we propose ProSGS, a physics-guided diffusion framework that reformulates subgrid-scale (SGS) closure as a physics-aligned generative process. ProSGS uses hierarchical large eddy simulation (LES) filtering as the primary forward degradation, defining resolved-flow targets at successive scales. The reverse process progressively reconstructs unresolved SGS structures from coarse representations, enabling high-fidelity spatiotemporal flow generation. The filtered targets support physics-informed regularization at each scale during training, helping preserve spectral, vortical, and dissipative structures. Across realistic flow benchmarks, ProSGS ranks among the leading methods on most pointwise and physical-fidelity metrics. It also achieves the lowest Jensen--Shannon distance to the observed flow distributions on most statistical comparisons.

---


### 17. [Cross-Marker Correlation Improves Masked Autoencoding of Multiplexed Images](https://arxiv.org/abs/2612.19160)

**<font color=#1a73e8>作者：</font>** Adriano Martinelli, Marianna Kruithof-de Julio, Marianna Rapsomaniki  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Masked autoencoders (MAEs) are increasingly applied to multiplexed tissue images, although their standard reconstruction objective was developed for natural images and does not explicitly account for the distinct statistical and biological properties of multiplexed tissue images. To address this gap, we augment MAE pretraining with an auxiliary loss for predicting whole-tile cross-marker correlations from partially masked imaging mass cytometry images and examine signal-conditional reconstruction loss weighting. We evaluate frozen representations in lung (Cords) and breast (Danenberg) cancer cohorts using tile-level cell-type abundance regression and patient-level clinical classification. Using common downstream readouts, we compare our models against vanilla MAEs, channel statistics, untrained encoders and VirTues, a foundation model for spatial proteomics. To distinguish objective effects from model capacity, we vary encoder and decoder capacity independently, evaluating four configurations. Correlation supervision improves five-fold mean scores at every matched capacity across all six endpoints. Furthermore, the smallest correlation-supervised MAE exceeds every evaluated vanilla configuration in mean score across all six endpoints, and VirTues on five of six. Simple image statistics remain competitive, with channel correlations achieving higher mean scores than the default vanilla MAE and VirTues on several endpoints. Signal-conditional weighting improves vanilla MAE abundance prediction on Cords but provides no additional benefit alongside correlation supervision. Increasing encoder capacity improves abundance prediction, whereas decoder scaling yields smaller gains on average. These results show that adapting the training objective provides larger and more consistent gains than increasing model capacity, while highlighting the importance of statistical and untrained controls.

---


### 18. [JEPAGeneralist: Generalizing Action-Conditioned Latent World Models with Video Model Rewards](https://arxiv.org/abs/2612.19163)

**<font color=#1a73e8>作者：</font>** Haichao Zhang, Yijiang Li, Shwai He 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> JEPA-style latent world models offer efficient future prediction in representation space, but their action-conditioned predictors are typically trained on narrow embodied datasets and struggle to generalize beyond the training distribution. In contrast, large controllable video world models encode broad visual-dynamics priors through large-scale video pretraining, but are too computationally expensive for online rollout and lack a direct interface to latent action-conditioned prediction. We introduce JEPAGeneralist, a framework that transfers generalist motion priors from video world models to efficient action-conditioned JEPA predictors. Rather than directly distilling generated futures, whose latents entangle useful action dynamics with source-mismatched content and generation artifacts, JEPAGeneralist factorizes future latent prediction into source-conditioned content continuation and action-induced dynamics. Controllable video world models serve as same-action environment randomizers to construct an offline motion-reward bank. Generated rollouts are encoded with a frozen JEPA encoder, and only their patch-level temporal deltas are distilled as motion rewards, while real future latents anchor the full prediction. This preserves the efficiency of latent rollout without requiring video generation at inference. We evaluate JEPAGeneralist on EgoDex for held-out subtask generalization and action recoverability, BAIR robot pushing for latent prediction and action sensitivity, and Physion for physical contact readout. On EgoDex, motion rewards improve action-relevant prediction over real-only training and naive generated-latent distillation. Across benchmarks, JEPAGeneralist improves latent prediction, action sensitivity, action recoverability, and physical contact readout, suggesting a scalable training path for more generalist action-conditioned latent world models.

---


### 19. [Exploring Contextual and Interpretable Spectral Learning for Active Fire Segmentation using Multi-Sensor Landsat-8 and Sentinel-2 Data](https://arxiv.org/abs/2612.19165)

**<font color=#1a73e8>作者：</font>** André M. Fusioka, Gabriel H. de Almeida Pereira, Bogdan T. Nassu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Active fire detection from satellite imagery is critical for environmental monitoring, disaster response, and climate studies. However, existing methods suffer from the lack of interpretability in deep learning models and the rigidity of threshold-based methods, especially under multi-sensor scenarios. To address these limitations, in this work we propose a hybrid dual-branch architecture that integrates hierarchical semantic feature extraction from deep architectures, with an explicit learnable spectral decision module. The proposal is explicitly designed for joint Landsat-8 and Sentinel-2 data, exploring spectral wavelength similarities for active fire. A key novelty of our architecture is a lightweight modular differentiable threshold-based branch, which requires only 13 learnable parameters per sensor, and that can operate either independently or jointly with different deep backbones to explicitly learn spectral index-based decision rules. Experiments on representative wildfire segmentation datasets show that the proposed method outperforms a traditional thresholding method, standalone deep models, and a recent foundation model, reaching 89.0% precision, 85.1% recall, and 86.8% F1-score. An extensive ablation study analyzes the learned spectral parameters and its resulting decision boundaries, offering quantitative and qualitative evidence of the model's interpretability and adaptability across satellite sensors. Code, datasets, and trained models are publicly available on GitHub: this https URL.

---


### 20. [PB-Flow: Preserving Background via Spatial Proximal Control for Flow-Based Local Image Editing](https://arxiv.org/abs/2612.19169)

**<font color=#1a73e8>作者：</font>** Enze Jiang, Jinwei He, Zheng Ma  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Local image editing should realize a requested transformation while preserving unrelated source content. Flow-based editors provide effective semantic updates, yet these updates can also alter regions outside the intended edit. We propose PB-Flow, a training-free editor that estimates joint semantic support within a single editing trajectory and recurrently controls accumulated source-relative residuals. Each controlled state becomes the starting point for the next update, regulating both existing and newly proposed changes. Early source and target attention define fixed editing, uncertainty, and background regions. A closed-form proximal step implements spatial residual shrinkage with a step-dependent coefficient. Optional RGB compositing further restores source pixels outside the estimated support. We assess edit completion with model-assessed edit success rate, target-prompt alignment with CLIP-T, and background preservation with background LPIPS. On the FlowEdit benchmark with SD3 Medium and FLUX.1-dev, PB-Flow substantially improves background preservation over FlowEdit while maintaining competitive edit success and target alignment. Controlled studies support the complementary roles of spatial residual control, early joint support, and RGB preservation.

---


### 21. [KwaiMuse Technical Report](https://arxiv.org/abs/2612.19171)

**<font color=#1a73e8>作者：</font>** Boheng Zhang, Dewen Fan, Fan Yang 等 15 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video generation models can now synthesize compelling content with smooth motion, yet e-commerce applications impose additional requirements on representation. Product videos must faithfully preserve brand features and structural details, present each product from suitable viewpoints, and maintain plausible and continuous interactions. We present KwaiMuse, a video generation framework that combines high-quality synthesis with domain-specific capabilities for e-commerce. KwaiMuse integrates a commerce-oriented data pipeline, a Skill-guided prompting mechanism, a joint training strategy, and a dedicated E-ComVideoBench. The data pipeline constructs approximately 288K video-text pairs through quality filtering, systemic annotation, and multi-granularity caption refinement. We develop presentation Skills from high-performing videos. It can expand brief user requests into product-appropriate prompts. We perform supervised fine-tuning on general and e-commerce data, adapting the model to multiple reference types, including multi-view images and diverse keyframes. We then apply specialized rewards to improve overall video quality. For few-step generation, we develop a joint training strategy, allowing the quality of the final demonstration to guide earlier denoising steps. We introduce E-ComVideoBench to evaluate visual quality, consistency and product fidelity. KwaiMuse achieves the highest imaging quality and motion smoothness among the evaluated image-to-video systems. Among the evaluated closed-source baselines, KwaiMuse surpasses Vidu Q3 by 8.74% and ranks first on three of the four audio-visual alignment metrics. In pairwise human evaluations, KwaiMuse holds an overall preference advantage over HappyHorse 1.0, with its strongest result on product fidelity. Evaluators prefer KwaiMuse to Kling O3 on all four dimensions, with the largest margin in audio-visual alignment.

---


### 22. [Checkpoint-selection strategies can strongly impact generalization and hyperparameter selection in molecular machine learning](https://arxiv.org/abs/2612.19174)

**<font color=#1a73e8>作者：</font>** Amin Alibakhshi, Giovanni Bussi, Daniel Heinlein 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> While molecular machine-learning research has devoted substantial attention to representations, architectures, and hyperparameter optimization, the impact of checkpoint selection is frequently underreported and has received limited direct study for molecular-modeling applications. In the present study, by analyzing 107,078 completed training trajectories for two low-data molecular machine learning case studies, we investigate, in several machine-learning models, the impact of checkpoint selection on generalization and hyperparameter selection. In the present study we demonstrate that i) checkpoint-selection strategies can strongly impact molecular machine-learning outcomes such as generalization and sensitivity to hyperparameter choices, and ii) although patience-based early stopping was reported more frequently than post-hoc validation-best or final-checkpoint selection in extensive corpora of recent publications in the molecular machine-learning literature examined here, post-hoc validation-best selection yields the best generalization among the evaluated strategies in a large majority of our case studies.

---


### 23. [Reference key and value guidance for rectified flow image editing with latent look ahead](https://arxiv.org/abs/2612.19179)

**<font color=#1a73e8>作者：</font>** Lei Yurun, Deli Chen, Zhen Tong 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Text-guided image editing aims to apply prompt-specified changes while keeping unedited regions intact. In this paper, we present a training-free editing method for rectified flow transformers that combines budget-preserving reference key/value (K/V) guidance with latent look-ahead correction. At the attention level, our method retrieves source image tokens while keeping the native text-attention weight constant at each modified layer, which preserves prompt alignment. At the trajectory level, latent look-ahead estimates future state drift by running a short virtual rollout and comparing its endpoint against the inverted reference state at the same timestep. Using a local identity-transport approximation and root-mean-square (RMS) update clipping, this future residual corrects the current latent state before the virtual rollout is discarded. Experiments on PIE-Bench with FLUX.1-dev show that combining attention feature reuse with look-ahead correction improves background preservation while maintaining competitive text alignment compared to recent flow-based editing baselines.

---


### 24. [Anatomical relation graphs and certified relaxation for structure-consistent multi-class segmentation of tomographic images](https://arxiv.org/abs/2612.19188)

**<font color=#1a73e8>作者：</font>** Petr A. Pylov  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Segmentations of CT and MRI used for volumetry and patient-specific modelling must respect relations between anatomical structures (inclusion, adjacency, separation, order) and topological requirements (connectivity, no cavities or tunnels). Deep networks reach high average overlap but still produce anatomically impossible results in a noticeable share of cases, while classical graph and variational models express only some of these relations. We present an operator-graph framework that makes such requirements part of the problem. An anatomical relation graph with four relation types and a hardness flag reduces hard inclusion and separation to forbidden class contacts; topological requirements are admissible values of digital Betti numbers of class masks and their nested unions. The resulting class $\mathcal{L}_A$ of admissible labelings has a linear-time membership test and a local criterion, based on multi-class simple points, for label changes that keep a labeling in $\mathcal{L}_A$. A relaxation method minimises an operator-graph energy on $\mathcal{L}_A$; we prove invariance of $\mathcal{L}_A$, monotone descent, finite termination, stationarity and stability under perturbations of the membership field. A lower bound from a dual LP relaxation with infinite penalties is valid on $\mathcal{L}_A$ and certifies the distance to the global optimum. We also give an exact multilevel coarsening, an eight-colour parallel scheme whose output is bitwise independent of the number of threads, and a hybrid model coupling a network with a contractive differentiable relaxation layer and the discrete method. Experiments on open data (ACDC, M&Ms-1, MM-WHS, KiTS21, phantoms) confirm the guarantees in every test volume. On 344 M&Ms-1 frames the hybrid model reduced the share of results violating hard constraints from 7.0% (network) and 3.2% (largest-component post-processing) to 0.3% at unchanged Dice.

---


### 25. [Promptable interactive segmentation for 3D tumour delineation: a systematic benchmark and international multi-reader study](https://arxiv.org/abs/2612.19190)

**<font color=#1a73e8>作者：</font>** Jaeyoung Cho, Aditya Rastogi, Jingyu Liu 等 24 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Segmentation of tumours on cross-sectional imaging underpins volumetric response assessment, radiotherapy planning, and quantitative imaging research, yet automated algorithms see limited clinical adoption owing to narrow scope and lack of expert control. We benchmark promptable interactive segmentation, in which a few expert prompts guide AI-driven 3D delineation, and validate its clinical utility in a multi-reader study. We evaluated SAM2, SAM3, MedSAM2, and nnInteractive on CT and MRI of 100 patients from 67 institutions spanning 10 solid tumour entities, simulating an initial prompt plus corrective prompts against expert ground truth. The best approach was validated by 12 radiologists from nine institutions in Europe, Asia, and the USA, who compared AI-assisted segmentation with manual measurement of the largest tumour diameters. After a single prompt, nnInteractive achieved a median DICE of 0.90 (IQR 0.85-0.94), significantly higher than all SAM-based models (p<0.001). With refinement, nnInteractive reached DICE >0.90 in 92% of cases versus at most 25% for SAM-based models, despite at least 23-fold longer inference per prompt. Median peak DICE was at least 0.92 in every entity and 0.95 on CT and MRI. Radiologists achieved a median DICE of 0.91 in 15.1 s per case with one corrective prompt. AI-assisted volumes varied less across readers than manual diameters (median coefficient of variation 2.7% vs 5.2%), and two readers measuring the same unchanged tumour met the progression criterion in 0.5% of pairs with volumetry versus 2.8% with diameters (difference 2.3 points, 95% CI 1.3-3.3). Human-in-the-loop interactive segmentation delivers accurate, reproducible 3D tumour delineation within seconds across entities and modalities, supporting broader clinical evaluation. We release an open-source OHIF viewer extension integrating these capabilities: this https URL

---


### 26. [MEATUS: Motion-compensated Ensemble Aggregation for Temporally Unified Segmentation of Purulence in Nasal Endoscopy](https://arxiv.org/abs/2612.19193)

**<font color=#1a73e8>作者：</font>** Aakash Agarwal, Roger T. Neuberger, Miguel Quintanilla 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Chronic rhinosinusitis (CRS) is a common inflammatory disorder of the nose and paranasal sinuses that substantially reduces quality of life. Nasal endoscopy allows clinicians to inspect the sinus drainage pathways for purulence, a visible sign of inflammation that can help assess a suspected CRS exacerbation, but identifying subtle purulence depends on specialist expertise that is not available in every clinical setting. Previous machine learning methods detect sinusitis-related findings and segment mucus in nasal endoscopy images, but they analyse each frame independently and may miss purulence that is more clearly visible in a neighbouring frame. Clinical endoscopy datasets typically provide pixel-level annotations only on sparse keyframes, as dense frame-by-frame labelling is prohibitively costly, so multi-frame models cannot be readily trained. We therefore propose MEATUS, a training-free Motion-compensated Ensemble Aggregation for Temporally Unified Segmentation of Purulence in Nasal Endoscopy that leverages unlabelled neighbouring frames at inference time to refine target-frame predictions. First, a segmenter trained on annotated keyframes generates a pixel-wise purulence probability map for the target frame and each neighbour. Next, to account for endoscope motion, dense optical flow aligns the neighbouring maps with the target frame before aggregation, helping detect purulence that is difficult to see in the target frame but more visible in a neighbouring one. Finally, a region-level temporal consensus filter removes candidate regions with insufficient support from neighbouring frames, suppressing transient false detections. Evaluated with two frame-level segmentation backbones, U-Net and Swin-T, MEATUS yields an average relative increase of 5.6% in Dice and an average reduction of 32.0% in false alarms per minute on control videos.

---


### 27. [Position: A Blueprint for the Reflect-Abstract-Integrate Architecture for Agent Self-Evolution from Production Failures](https://arxiv.org/abs/2612.19200)

**<font color=#1a73e8>作者：</font>** Rudrendu Kumar Paul, Sourav Nandy  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Production AI agents fail regularly on multi-step tasks, yet most agent frameworks discard failure information after logging an error. We propose the Reflect-Abstract-Integrate (RAI) architecture for parameter-free agent self-evolution from production failures. Reflect performs causal chain extraction on a failed trajectory, identifying the step at which execution diverged from the goal state instead of only recording that the episode failed. Abstract generalizes the resulting causal chain into a transferable conditional avoidance rule by replacing task-specific identifiers with structural type variables, so that a single failure can inform structurally similar tasks in other domains. Integrate continually maintains the resulting rule set through importance weighting, accumulating each rule's measured contribution to failure prevention over its application history and pruning low-value rules to guard against both rule bloat and degradation of previously successful strategies. RAI requires no parameter updates: self-improvement from environment feedback happens entirely in-context, through rule injection at planning time rather than weight updates. We position RAI against reflect-only methods such as Reflexion and Self-Refine, experience-accumulation methods such as ExpeL and EvolveR, and training-based methods such as ETO, and argue from the structure of the architecture and from gaps in the failure-analysis literature that step-level causal grounding combined with importance-weighted integration addresses weaknesses that instance-specific reflection and untargeted experience accumulation do not. This paper presents RAI as a proposed architecture and a mechanistic argument for its design. We have not executed a controlled empirical evaluation, and we describe, as future work, the evaluation methodology such a test would require.

---


### 28. [How much ground truth does a zero-cost proxy need? A benchmark and specialization study for speech architectures](https://arxiv.org/abs/2612.19202)

**<font color=#1a73e8>作者：</font>** Naeem Shahabi Sani, Ferial Najiantabriz, Shayan Shafaei 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Zero-cost proxies rank untrained networks from a single forward/backward pass. But automatic proxy design has been studied primarily in vision. We introduce SC-ZCP-Bench, a keyword-spotting proxy-evaluation benchmark with 1{,}000 trained DS-CNN- and TC-ResNet-style architectures and three seeds per evaluation architecture. We report what is, to our knowledge, the first test-retest noise ceiling for a speech NAS resource ($\rho=0.953$ \ci{0.922}{0.972} on the TC-ResNet-style family). We ask how much in-domain ground truth is needed for automatic proxy specialization. Proxies evolved on vision only with genetic programming transfer weakly to the TC-ResNet-style family ($\rho=0.46\pm0.19$), while specialization with 50 speech models increases this to $0.70\pm0.06$. Specialization does not surpass current rankers: \texttt{nwot} reaches $0.864$, while FLOPs has the highest point estimate, $0.879$ \ci{0.837}{0.910} (CI overlapping \texttt{nwot}'s), and lies $0.07$ \ci{0.04}{0.11} below the ceiling. The protocol and success criteria were pre-registered, and the major results are reproduced on 550 additional architectures trained after the claims were fixed.

---


### 29. [Spike-driven Drifting Model for Image Generation](https://arxiv.org/abs/2612.19206)

**<font color=#1a73e8>作者：</font>** Wenjie Wei, Zijian Zhou, Yu Liang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Spiking neural networks (SNNs) offer a promising paradigm for energy-efficient image generation through binary spikes and event-driven computation. Recent studies have advanced SNNs' generative capabilities through diffusion modeling. However, these models rely on iterative denoising, with each iteration requiring a full network evaluation over multiple internal spiking time steps. This repeated computation incurs substantial inference costs. In this paper, we propose Spike-Drift, the first spike-driven drifting model for direct image generation. Specifically, we first construct a baseline that combines a diffusion transformer-based spiking image generator with a feature-space drifting objective. This baseline maps random noise directly to images in a single forward pass. However, we identify it suffers from an update prediction mismatch: parameter updates predicted to bring generated features closer to the drifting target may instead move them farther away, hindering effective training. To address this mismatch, we propose spike change calibration (SCC), which computes a correction matrix online using changes in input currents and output spikes across parameter updates. SCC calibrates predicted spike changes against actual changes and applies the same correction to modulate gradients during subsequent backpropagation. Experiments across multiple datasets demonstrate the effectiveness of Spike-Drift with SCC. On CelebA, our generator achieves an FID of 14.81 with 5.93M parameters, reducing FID by 23.5% and network evaluations from 1,000 to one compared with an advanced spiking diffusion method. These results position Spike-Drift as a promising step toward energy-efficient generative modeling on resource-constrained devices.

---


### 30. [Quantifying Identity Leakage in Repeated-Measurement Machine Learning](https://arxiv.org/abs/2612.19212)

**<font color=#1a73e8>作者：</font>** Mihir Parashar, Aarya Bajaj  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In repeated-measurement data, each subject contributes many trials or windows, so a model evaluated with a record-wise split can score well by recognizing the subject instead of solving the task. Subject-disjoint evaluation avoids this, but it cannot say whether an existing record-wise result is evidence. We show that a record-wise protocol admits a classifier of accuracy at least $\tilde\rho\kappa$, where $\tilde\rho$ is subject re-identifiability and $\kappa$ is the share of records whose label equals their subject's modal training label. Both factors are estimated from the data before the target model is trained, and the classifier that attains the bound is identity prediction followed by a training-label lookup. On two gait datasets, this identity-only classifier reaches 99.3% and 96.1% window-level accuracy, matching or exceeding every model trained on the diagnosis, while the best window-level subject-disjoint accuracies are 75.7% and 63.7%. When we vary $\kappa$ by relabeling gaitndd, a random forest's leakage gap tracks it ($r=0.98$), and on EEG, the audit predicted a large effect before any task model was trained (identity-only accuracy 94.6%). On EEG, the restricted permutation test passes a random forest whose record-wise score the audit flags, because the two answer different questions. We also measure a model-selection channel that subject-disjoint splitting does not close, and show that folds formed over walk files rather than subjects account for part of a published gaitpdb result.

---


### 31. [ForgeNet: A Deep Learning-Based Surrogate Model for Cold Forging Simulation With Adaptive Remeshing](https://arxiv.org/abs/2612.19214)

**<font color=#1a73e8>作者：</font>** Sachin Saud, Tulsi Shrestha, Bipin Shrestha 等 15 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Cold forging simulation relies on nonlinear FEM to capture large plastic deformations and high contact pressures, but adaptive remeshing breaks the node correspondence that standard sequence models require. We address this by projecting FEM output at every timestep onto a fixed 512 x 512 Eulerian grid via Delaunay triangulation with adaptive alpha-shape filtering and exact barycentric interpolation, converting each remeshed simulation into a temporally consistent spatial sequence.
On this representation, we train two independent Transolver-based models on cold forging trajectories generated in ANSYS: a node-type model that predicts the binary metal/air activity mask, and a stress model that predicts the equivalent von Mises stress field. We present a framework that combines fixed-grid projection of an adaptively remeshed simulation with a two-model decomposition treating boundary evolution and stress evolution as separate prediction problems. For cold forging surrogates, this combination has not appeared in prior work to our knowledge.
Prior to full model coupling, isolated autoregressive rollouts demonstrate that both models are highly stable: the node-type model sustains IoU above 0.99 across all 2000 simulation timesteps, and the stress model exhibits bounded MAE drift under 2% of peak observed stress with R^2 value of 0.924. When coupled in full cascade, this stability does not transfer, and the joint rollout degrades within the earlier time steps. We identify this coupled autoregressive instability as the central open problem from this work and outline directions for follow-up investigation.

---


### 32. [EA-ChebyKANConv: A Kolmogorov--Arnold Convolutional Layer with Learnable Local Normalisation for Image Classification and Physics-Informed PDE Solving](https://arxiv.org/abs/2612.19216)

**<font color=#1a73e8>作者：</font>** E. Simon Njitchoua, H. Donfack, P. Njionou Sadjang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We present \texttt{EA-ChebyKANConv}, a local convolutional layer that improves \texttt{ChebyKAN} by representing the univariate transformations associated with the components of a neighbourhood by finite expansions in Chebyshev polynomials of the first kind. Each component is normalised by a learnable shift and scale, then projected onto the polynomial basis; the contributions are aggregated by means of trainable coefficients. We establish the tensor formulation of the layer and analyse its additive structure, its parameter cost and its main numerical properties, showing how this parameterisation improves image classification performance while reducing the parameter cost compared with the dense \texttt{ChebyKAN} baseline (see subsubsection~\ref{subsubsec:results}, \emph{Results and discussion}). The method is positioned with respect to Chebyshev-based KANs, convolutional KANs and existing physics-informed networks, from which it differs by its local convolutional parameterisation. Its evaluation is considered in two complementary but independent settings: image classification on Fashion-MNIST and EuroSAT, on the one hand, and the solution of partial differential equations, on the other. For this second setting, we define an experimental variant, \texttt{EA-ChebyKANConv-PICN}, which integrates \texttt{EA-ChebyKANConv} into the generator module of the Physics-Informed ConvNet while preserving the fixed differential operators and the interpolation mechanism of the reference PICN.

---


### 33. [AI-based classification and prioritization of melanocytic skin lesions from histopathology images](https://arxiv.org/abs/2612.19220)

**<font color=#1a73e8>作者：</font>** Ruben T. Lucassen, Marjanna Romers, Pieter A. Valkema 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> As the incidence of cutaneous melanoma continues to rise, pathologists face a growing caseload of melanocytic lesions requiring examination. With the ongoing transition to digital pathology, artificial intelligence (AI) has the potential to optimize workflows and support pathologists. Here we present AI models for predicting the subtype (24 classes plus co-occurring non-melanocytic pathologies) and diagnostic category (benign, intermediate, or malignant) of cutaneous melanocytic lesions from hematoxylin and eosin-stained whole slide images (WSIs). The models were developed and internally evaluated on 68,989 WSIs from 33,191 specimens collected at the University Medical Center Utrecht, the Netherlands. External evaluation was performed on 468 specimens from two centers. Using features extracted with the H-optimus-1 foundation model, subtype prediction reached a macro-averaged F1-score of 0.59 (95% CI, 0.55-0.62) and top-3 accuracy of 0.982 (95% CI, 0.979-0.985) on the internal evaluation set, and diagnostic category prediction an F1-score of 0.80 (95% CI, 0.78-0.82) and accuracy of 0.931 (95% CI, 0.925-0.937). For efficient clinical deployment, distilling H-optimus-1 into a smaller model with less than 2% of its parameters enabled 43 times faster feature extraction, with a 0.04 (95% CI, 0.01-0.07) decrease in macro-averaged F1-score. In a worklist simulation, AI-guided prioritization allowed 96.2% of malignant and 87.0% of intermediate lesions to be examined within the first quarter of the specimens on the worklist, versus 25% with random ordering, potentially enabling earlier ancillary testing and diagnosis.

---


### 34. [Beyond the Final Surface: Recovering Construction Elements from Point Clouds](https://arxiv.org/abs/2612.19221)

**<font color=#1a73e8>作者：</font>** Xiangtai Yang, Hao Deng, Shaoyi Du  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Parametric CAD models describe objects through geometric operations that can be executed and modified, so recovering them from point clouds sampled on the final surface requires more than reconstructing the observed surface alone. Boolean operations may disconnect evidence of one operation and bring surfaces from different operations into contact, so connected surface regions do not reliably indicate the construction elements underlying the model. We formulate CAD reverse engineering as construction element recovery: each element couples the membership of sampled boundary points with executable parameters comprising a local frame, cross-sectional profile, forward and backward extents, Boolean operation, and execution order. To recover these elements, we predict attractive and repulsive affinities over a candidate graph to associate distributed boundary points with element supports. We train the affinity model with a structured objective that emphasizes the affinity errors most likely to corrupt an entire support. An element encoder and parameter decoders then recover each element's parameters from its support before CAD reconstruction. On Fusion 360 Gallery, structured supervision reduces fragmentation count from 16.35 to 2.67 and improves solid IoU from 69.05% to 71.82%, with a modest increase in merge impurity. On DeepCAD, our method achieves 83.2% solid IoU. These results support construction elements as effective recovery units for executable CAD reconstruction.

---


### 35. [Fast and Reliable TCAD Surrogate Modeling for Design-Technology Co-Optimization with Uncertainty-Guided Recovery](https://arxiv.org/abs/2612.19223)

**<font color=#1a73e8>作者：</font>** Lyu Lyu, Guangxi Fan, Leyi Han 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Surrogate models have emerged as a promising approach to improve the computational efficiency in design-technology co-optimization (DTCO). However, the reliability of surrogate models and the impact of unavoidable surrogate errors on cross-level optimizations haven't been well addressed. To tackle these challenges, this paper proposes a unified DTCO framework for 2 nm GAAFETs, integrating a GNN-based TCAD surrogate model, conformal prediction (CP), and sparse-data-based recovery. The proposed surrogate model predicts I-V/C-V characteristics and electrostatic potential distributions, achieving an approximately 3,300x speedup over conventional TCAD simulations. A tailored CP method, termed Conformal Generalized Emulation Regression (CGER), provides narrower prediction intervals while maintaining the desired coverage, enabling reliability assessment and uncertainty-guided TCAD sampling for unreliable devices. Experiments on real DTCO trajectories show an error below 2% on representative standard cells and ring oscillators and an overall 58.2x speedup compared with TCAD simulation.

---


### 36. [Forward Proposals, Backward Anchors: Bidirectional Planning in Hierarchical World Models](https://arxiv.org/abs/2612.19224)

**<font color=#1a73e8>作者：</font>** Yican Zhao, Haoyu Liu, Ruizhe Wang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Hierarchical world models plan from pixels by searching for action sequences whose predicted outcome matches a goal. Every plan grows forward from the current state, so when the direct route is blocked the most promising candidates all lead into the obstacle. We introduce FoBA, a planner for frozen hierarchical JEPA models that pairs learned forward proposals with a backward module. The module generates backward anchors, candidate plan endings conditioned on the goal that are spliced onto forward prefixes, and a reachability head that rejects splices moving away from the goal and ranks all candidates with a penalty calibrated to its held-out error. Without fine-tuning the world model, FoBA beats every released LeWM, H-JEPA and HWM model with its official planner on all seven standard and hard tasks of Push-T, Cube, AntMaze and FourRoom. On the same frozen model it lifts the official planner's success rate by up to 47 percentage points (pp), from 56.5% to 96.8% on Cube, 68.7% to 96.3% on AntMaze, 55.0% to 95.8% on a hard FourRoom layout and 3.5% to 50.5% on the hardest one, using no more model FLOPs per episode than the official planner (63% of them on AntMaze). With search budgets of up to eight times the default, the official planner's best tested configuration stays 5 to 39 pp below FoBA. On harder task variants the backward module adds up to 12.7 pp and cuts closed-door stalls by a quarter.

---


### 37. [Transferable Adversarial Attacks via Evidence-Augmented Gradient Construction](https://arxiv.org/abs/2612.19225)

**<font color=#1a73e8>作者：</font>** Yaohua Liu, Yifan Guo, Jiaxin Gao 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Existing transferable adversarial attacks mainly refine optimization trajectories, input transformations, or surrogate models, yet rarely examine how each single-step attack gradient itself is constructed. However, the instantaneous cross entropy gradient conflates multiple competing class boundaries and can inherit representation biases specific to the surrogate, causing optimization to favor directions that are locally effective yet poorly transferable across unseen models. We propose Evidence-Augmented Gradient Construction (EAGC), a training-free and plug-compatible framework that reconstructs each attack update using complementary classifier boundary and self-supervised semantic evidence. At each iteration, EAGC first extracts a locally supported consensus direction from a family of competitive rival boundaries together with complementary classifier probes, and then probes the semantic motion induced by this direction through a frozen self-supervised observer to obtain direction-conditioned semantic evidence. Both auxiliary sources are integrated with the original attack objective through conflict-restricted composition while preserving the optimization pipeline. Extensive evaluations across diverse attack families, heterogeneous victim architectures, defense mechanisms, and surrogate backbones demonstrate that EAGC consistently strengthens existing transferable attacks without altering their original optimization procedures. Code is available at this https URL.

---


### 38. [cohere-transcribe-2.0: Robust speech recognition with timestamps](https://arxiv.org/abs/2612.19230)

**<font color=#1a73e8>作者：</font>** Julian Mack, Ekagra Ranjan, Shaun Cassini 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We introduce cohere-transcribe-2.0, a family of two open automatic speech recognition models with 2B and 0.5B parameters, supporting
14 languages and released under the Apache 2.0 license. The 2B model ranks first among open models (third overall) on the Open ASR
Leaderboard and also leads on the Far-field ASR Leaderboard. Both models produce high-precision, robust word-level timestamps from the
same forward pass as the transcription by upsampling the encoder's frame output from an 80 ms resolution to a 10 ms resolution. Our
timestamp prediction method also enables the encoder to operate as a standalone forced aligner. The model family tops the ranked
FA-Bench leaderboard in both timestamping its own transcriptions and forced alignment. Both models additionally support automatic
language identification and controllable verbatim and clean transcription. Through a redesigned architecture, both models lie on the
accuracy-throughput Pareto frontier for open ASR models. When serving with word timestamps in vLLM, the 2B and 0.5B models deliver
4.3x and 6.6x the throughput of the fastest competing open model.

---


### 39. [RedTideBench: How Far Beyond Persistence and Climatology Can Learned Models Go?](https://arxiv.org/abs/2612.19231)

**<font color=#1a73e8>作者：</font>** Shengji Jin, Yao Yao, Haibo Xu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Forecasting harmful algal blooms (HABs) requires not only predicting the evolution of existing blooms but also anticipating when and where new blooms will emerge. However, it remains unclear how much predictive skill modern spatiotemporal models can achieve beyond simple persistence and climatological patterns. To systematically investigate this challenge, we introduce RedTideBench, a multi-source benchmark for weekly Karenia brevis bloom forecasting on the West Florida Shelf. RedTideBench aligns 870 weeks of 1-km bloom maps with 23 input channels from 10 data sources and establishes unified evaluation protocols for two complementary tasks: forecasting active blooms and anticipating bloom emergence under bloom-free conditions. These tasks present substantial challenges, as blooms occupy less than 1% of shelf pixels, satellite-derived labels contain observation gaps, and simple historical and seasonal priors provide strong forecasts. We systematically evaluate nine deep spatiotemporal models and four classical machine learning methods against persistence, climatology, and other task-specific baselines. Even the best-performing learned method improves forecasting CSI over persistence by only 0.0088, while active-bloom onset warning barely exceeds a simple spatial dilation baseline. Under bloom-free conditions, the best onset-warning F1 reaches 0.352, compared with 0.290 for seasonal climatology. Furthermore, incorporating additional environmental sources or even providing oracle future drivers does not consistently improve performance. These findings expose a fundamental challenge for current spatiotemporal forecasting methods: extracting predictive information about rare bloom events beyond strong historical and seasonal priors. RedTideBench provides a standardized testbed for investigating this challenge and advancing geospatial forecasting under sparse and incomplete observations.

---


### 40. [CRARL: Certified, Reliability-Aware Amortised Optimisation of Airfoil Shapes](https://arxiv.org/abs/2612.19232)

**<font color=#1a73e8>作者：</font>** Piyush S. Bhati, Taksh A. Mehta, Harshal D. Akolekar  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Surrogate-driven shape optimisation has been widely used to improve airfoil performance, replacing costly flow analyses with fast predictions across many operating conditions. However, three difficulties limit how far its results can be trusted: (i) conventional airfoil parameterisations can yield self-intersecting shapes, (ii) the optimiser may exploit surrogate errors or move into regions where the surrogate's training labels are unreliable, and (iii) the final design is returned without a quantitative statement of its reliability. These motivate four requirements: valid geometry, plausible designs, uncertainty-aware prediction and a reliability guarantee. We propose CRARL (Certified, Reliability-Aware, Amortised, Risk-averse Learning), which addresses each requirement with a distinct mechanism: (i) a camber-thickness class-shape transformation (CT-CST) under which every parameter vector yields an airfoil free of self-intersection, (ii) a corpus of real sections that supplies the training shapes and every search start, (iii) a quantile ensemble for lift and log-drag, whose member disagreement measures epistemic uncertainty, with a reliability head that predicts the confidence of the analysis, and (iv) a conformal certificate calibrated against an out-of-loop solver that gives a finite-sample, distribution-free lower bound on the performance of the selected design. An amortised policy proposes a design in a single forward pass, so most of the search is completed before any costly analysis is called. On 100 held-out operating conditions, with NeuralFoil as the metered oracle, the design CRARL returns after a single oracle call is preferred by XFoil on 99 conditions to the design of each baseline after 64 calls. It matches the design that sequential quadratic programming reaches after 564 calls. The certificate holds on 92% of held-out conditions at a nominal level of 90%.

---


### 41. [Survival Meta-Learning for Time-to-Event Treatment Effect: A Theory-to-Practice Blueprint](https://arxiv.org/abs/2612.19235)

**<font color=#1a73e8>作者：</font>** Marco Barbero-Mota, Audrey Poinsot  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Knowing how a treatment changes the timing of an event, such as relapse, death, or churn, is what practitioners need to decide whom to treat and when. Survival meta-learners, which combine survival data fitting procedures with causal meta-learning strategies, have become a natural way to answer these questions by estimating how the treatment effect on time-to-event outcomes varies across individuals. Yet the number of possible combinations of survival data adaptation, meta-learning, and machine learning algorithms constituting survival meta-learners grows rapidly while no common formalism this http URL a result, it is unclear which assumptions each choice brings, which component should be swapped to better fit the realistic assumptions of the studied use case, and which combinations remain unexplored. This work bridges this gap for the static treatment setting by introducing a modular taxonomy of survival meta-learners. From this taxonomy, we de rive a step-by-step blueprint to build new survival meta-learners together with their identification assumptions. Finally, we provide theoretical and empirical arguments for adopting Survival Stacking as the default configuration, since it enables practitioners to use state-of-the machine learning architectures without bespoke survival adaptations.

---


### 42. [Diagnosing Outer Step Computation in Tiny Recursive Models](https://arxiv.org/abs/2612.19236)

**<font color=#1a73e8>作者：</font>** Christopher Banner, Yousef Nijim  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Final accuracy and the step at which an answer first appears do not establish how a recurrent model computed it. We train Tiny Recursive Model (TRM) variants to compose four random permutations with all input maps visible, then exchange their carried prediction and latent states between inputs. Evaluation uses a held-out test set that training never touched, with 20 donors per recipient and bootstrap intervals. In a post-normalization, detached-training fit, replacing both states immediately before the first accurate outer step preserved the recipient answer (100.0%, 95% CI 99.9-100.0). In two pre-normalization, full-backpropagation fits whose accurate answers likewise first appeared at step 2, replacing the prediction state at that boundary instead produced the donor answer on 98.8% and 96.9% of swaps. One of these fits received no final-answer or halt loss before step 3. After the answer appeared, every fit we tested behaved alike: the prediction state decided the output, and the latent state could be exchanged freely. The same signature appears in a publicly released TRM trained by others on Sudoku-Extreme, where swapping the prediction state left 0.0% of recipient puzzles solved while swapping the latent state cost almost nothing. Identical answer timing can therefore accompany quite different dependence on the carried state. We do not identify which training difference produces each pattern.

---


### 43. [TokCap: All-in-Tokens Real-Time World-Grounded Video Motion Capture](https://arxiv.org/abs/2612.19271)

**<font color=#1a73e8>作者：</font>** Jun Dong, Zhongyuan Hu, Ronghui Li 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Streaming monocular motion capture must carry a person's motion state across partial observations and place the recovered motion in a metric world frame as the camera moves. We present TokCap, which predicts articulation, root motion, and body shape through a common categorical interface. Hard token indices carry the recovered state across windows, while distribution-based decoding reconstructs continuous motion. A frame-aligned masked predictor uses video and token history to recover the target frames in parallel within each bounded window. Finally, causal metric visual odometry and geometric updates based on image alignment and foot contact place the decoded body in world coordinates. Among existing streaming methods, TokCap achieves state-of-the-art local pose accuracy, temporal smoothness, and world-space trajectory fidelity across 3DPW and EMDB while reaching an estimated end-to-end throughput of 52.11 FPS on an RTX 4090, with the core two-stage discrete token generator reaching 1,350 FPS (0.74 ms/frame). This work establishes a homogeneous discrete supervision paradigm for human motion capture and provides a natural token policy-space foundation for downstream reinforcement learning.

---


### 44. [Continual evolution of TCR-pMHC binding prediction with a multi-agent virtual dry-wet loop](https://arxiv.org/abs/2612.19276)

**<font color=#1a73e8>作者：</font>** Yuyan Zhang, Yiling Zhou, Xinyuan Zhu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Predicting T-cell receptor (TCR) recognition of peptide-major histocompatibility complex (pMHC) targets facilitates antigen discovery, vaccine design and immunotherapy. Progress comes from advances in computational modeling and wet-lab experiments, yet the two communities remain poorly connected, leaving predictors slow to incorporate new experimental data and predictions struggling to reach wet-lab researchers. To bridge this divide, we present Agentic-TPH, a multi-agent framework establishing a virtual dry-wet loop across distributed laboratories. Specialized agents continuously curate binding data from new studies, retrain predictors and recommend candidate pMHCs and TCRs to researchers. Agentic-TPH assembled a cross-species paired TCR-pMHC dataset 3.15 times the largest published, achieved relative AUROC gains from continual updates of 13.2% on an external benchmark and 22%-29% on closely related unseen peptides, and reached 44.3% mean top-100 target recall on researchers' subsequent studies. By continually linking predictor development and wet-lab research, Agentic-TPH supports community-scale TCR-pMHC discovery.

---


### 45. [Myocardial Infarction Detection from Dual-View Echocardiographic Clips by Intermediate Fusion of Deep Convolutional Embeddings](https://arxiv.org/abs/2612.19293)

**<font color=#1a73e8>作者：</font>** Diego Leandro Urturi, Guido Sergio Sottile, Gastón Contardi 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Myocardial infarction (MI) can manifest as regional alterations in ventricular wall motion, that can be detected in echocardiographic videos. However, its identification depends on the specialist's experience, image quality, and the echocardiographic view under consideration. This work proposes a deep learning model for the binary detection of MI from two complementary apical views. The approach integrates apical four-chamber (A4C) and two-chamber (A2C) views, learning spatio-temporal representations directly from the video clips and combining them through an intermediate fusion strategy. Furthermore, the impact of different input time lengths is evaluated, considering clips of 6, 8, 10,16 and 20 frames. The model's performance is compared with works based on single-view 3D networks and multi-view methods relying on manually designed motion features.

---


### 46. [Gradient-Descent Based Convergence, Error Analysis, and Sampling Guarantees for Flow Matching in Deep ReLU Networks](https://arxiv.org/abs/2612.19301)

**<font color=#1a73e8>作者：</font>** Emile Anand, Archer Wang, Marin Soljačić  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Flow matching has proven to be a highly efficient technique for generative modeling of complex data. It learns the velocity field of a continuous normalizing flow by least-squares regression on simple displacement labels. Most existing theoretical analyses of flow models assume that the velocity has already been approximated to a certain accuracy, and then use this a priori bound to control the error of generation. We provide a quantitative understanding of the whole generation process, from training to sampling. Given $n$ observations from a target on $[0,1]^d$, we pair each target and training time with an independent Gaussian source and run full-batch gradient descent on every weight and hidden bias of a fully connected ReLU network of any fixed depth. The trained network generates samples by explicit Euler integration. For fixed $d>4$, the root-mean-square terminal Wasserstein-2 error of this sampler is $O_d(n^{-1/d})$. Our bound separates the contributions of optimization, finite width and training grid, target estimation, stopping time, and Euler discretization. We also show that vanishing training loss can coexist with a large terminal error for a bias-free network trained only in its hidden layers.

---


### 47. [Free360Head: Continuous-View Full-Head Generation via 3D-Aware Guidance](https://arxiv.org/abs/2612.19307)

**<font color=#1a73e8>作者：</font>** Weichao Liu, Weijie Wang, Jichao Zhang 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Generating a continuous free-viewpoint video of a complete human head from a single portrait requires plausible completion of unseen regions, identity preservation, precise trajectory control, and cross-view consistency. Existing 3D-based approaches provide consistent rendering but are limited by the quality of single-image reconstruction, whereas generative approaches produce realistic details but may drift in geometry and identity under large viewpoint changes. We present Free360Head, to the best of our knowledge the first reference-independent 3D-aware trajectory control framework, combining the strengths of both routes. Our method explicitly disentangles identity from trajectory: an arbitrary-view reference portrait specifies identity without defining any output viewpoint, while an identity-agnostic depth sequence independently controls the target trajectory. Compared with camera-pose conditioning, the depth sequence provides dense, frame-aligned cues for projected silhouette, visible surface, and depth ordering, enabling fine-grained geometric control. Built on the pretrained Open-Sora video diffusion Transformer, Free360Head uses a reference-prefixed latent injection scheme to propagate identity throughout depth-guided video generation. Experiments demonstrate improved target-view fidelity, identity preservation, and trajectory control over existing approaches.

---


### 48. [CELAD: Compositional Evaluation for Logical Anomaly Detection](https://arxiv.org/abs/2612.19309)

**<font color=#1a73e8>作者：</font>** Ehsan Hassanbeygi, Javad Kavian, Kiarash Kiani Feriz 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Anomaly detection (AD) has attracted significant research interest and now achieves near-perfect performance on most existing benchmarks. However, the majority of prior work has focused on detecting structural anomalies, where anomalies manifest as localized defective regions. Recently, logical anomaly detection (LAD) has emerged, extending AD to cases where violations occur at the level of compositional or relational rules rather than individual regions, a setting particularly relevant for industrial inspection. Despite its importance, LAD research remains hindered by limited dedicated datasets, raising concerns about the generalization ability of current methods. We address this gap with two contributions. First, we introduce CELAD, a controlled, complementary benchmark designed to test compositional understanding in LAD. CELAD features greater variation in both normal and anomalous samples, along with more intricate anomaly types, resulting in a substantial performance drop in state-of-the-art methods. Second, we propose ROMAD, a simple yet effective framework that leverages DETR, an object detector with strong relational modeling, to construct rich object embeddings. ROMAD computes anomaly scores via a training-free matching pipeline and requires only a small number of annotated samples. Extensive experiments demonstrate that ROMAD achieves state-of-the-art performance across benchmarks in both full-shot and few-shot settings. In the full-shot setting, ROMAD outperforms the next-best method by 1.01 percentage points on average, with its largest margin of 14.7 points on CELAD. In few-shot settings, ROMAD also achieves the best average performance, demonstrating its ability to generalize beyond memorization and capture the underlying logical rules. Code and data are available at: this https URL.

---


### 49. [Lessons Learnt and Quantified: Residual Connections, Similarity Losses and Cross-Modality Reuse](https://arxiv.org/abs/2612.19311)

**<font color=#1a73e8>作者：</font>** Andreas Maier, Sheethal Bhat, Daniel Mosig 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Modular networks with known operators promise reuse across imaging modalities. Fu's full method uses a U-Net-type preprocessing net followed by Frangi-Net for vessel extraction. Treating the identity as a known operator, we relate residual gradient steps and similarity-regularized image minimizers to explicit and implicit Euler updates of the same gradient flow for general differentiable downstream mappings under smoothness assumptions. We study 18 labelled datasets from eight modality groups, evaluating one-to-one transfer from CHASE_DB1 and RECOVERY-FA19 to each source's 17 other datasets with source models and thresholds fixed. We compare Fu's original configuration, Revised Fu (residual), Revised Fu (similarity), U-Net, nnU-Net, and Fu's nnU-Net. Both revised forms use nnU-Net's training recipe. The preprocessing net preserves image characteristics while reinforcing vessels in our and nnU-Net's pipelines. The identity ablation yields close mean transfer scores for both forms, above the variant without identity, corroborating their first-order correspondence; in-domain Dice is unchanged. Qualitative evidence supports complementary, combinable routes to reuse through known-operator design and strongly augmented training. Several target references nevertheless omit or misrepresent visible anatomy. Dice penalises correct detections: RECOVERY-FA19-trained models recover omitted fine vessels and nerve branches, whereas CHASE_DB1-trained omissions can score higher. Rankings, including nnU-Net versus Fu's nnU-Net, therefore do not fully capture anatomical recovery. Several published vessel databases require scrutiny. Code and results: this https URL

---


### 50. [Simulating Non-Linear Epidemic Dynamics: An Agent-Based Evaluation of Intervention Strategies and Metapopulation Interactions](https://arxiv.org/abs/2612.19328)

**<font color=#1a73e8>作者：</font>** Paweł B. Raif, Janusz A. Starzyk, Przemysław Stokłosa 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> This article presents the results of simulation studies evaluating various interventions designed to limit the spread of COVID-19. The simulations were carried out using an agent-based model. We describe the architecture of the multi-agent simulation system we developed, outline the key assumptions underlying our models, and present a series of computational experiments. Specifically, we report on four experiments illustrating different trajectories of virus transmission depending on the interventions applied and the configuration of the population. Our aim is to build a system that enables in-silico exploration of possible epidemic scenarios, especially those that are not obvious or easily predictable, and therefore difficult to capture with other modeling approaches. Visualizations of the simulation results are available as Supplementary Material.

---


> [!TIP]
> 当前位于：**1-50**（第 1/12 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：**1-50** | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-595](./part-12.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
