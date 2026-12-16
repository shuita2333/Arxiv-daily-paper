# 📦 其他研究 | 2026年12月17日

> 本类共 **288** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**101-150**（第 3/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | **101-150** | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-288](./part-06.md)

---

### 101. [When HardNegatives Give Away the Answer in Cross-Modal Retrieval](https://arxiv.org/abs/2612.23813)

**<font color=#1a73e8>作者：</font>** Menghao Fang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Selecting distractors that resemble the correct image can make the answer predictable from the candidate set alone. We reconstruct EVD-Bench Hard-10 from its published sampling rule. Choosing the image most similar on average to the other nine achieves 85% accuracy, against 10% by chance. We define gallery leakage as the advantage of the optimal gallery-only predictor over random guessing. We prove that this advantage vanishes if and only if the target distribution is uniform within every gallery of positive probability. Holding the gallery fixed and rotating each image into the target role with its own genuine query enforces this condition. In eight-way retrieval across three electroencephalography (EEG) cohorts, adding gallery centrality to the retrieval score improves accuracy with anchored targets but reduces it under uniform rotation. To retain hard negatives, we introduce Coverage-maximin. It weights galleries to equalize target frequencies across the image pool and guarantee minimum exposure to designated neighbors in multiple visual spaces. Across two text-to-image datasets and one speech-to-image dataset, it covers 100% of the designated hard negatives in both four- and eight-way retrieval. At matched candidate similarity and identical query and scoring budgets, it reduces the root mean squared error in estimating full-protocol Top-1 accuracy by 0.428-0.672 percentage points relative to multi-space Symmetric-Hard. We recommend reporting both gallery-only accuracy and the gain attributable to correctly paired queries.

---


### 102. [Vector length shifts MTEB classification rankings under a fixed-penalty probe](https://arxiv.org/abs/2612.23818)

**<font color=#1a73e8>作者：</font>** Miit Daga, Swarna Priya Ramu  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Text-embedding models for routing and filtering documents are often chosen with the Massive Text Embedding Benchmark (MTEB). Its classification tasks score a model by training a logistic-regression probe with a fixed $\ell_2$ penalty on a few frozen vectors per class, and rescaling the vectors by $c$ is equivalent to dividing that penalty by $c^2$. An audit of the 254 English models with all classification scores finds 58 that return unnormalised vectors by their configuration and 7 more that probably do. Thirty-seven of them were re-scored through the benchmark's own pipeline with each vector normalised to unit length (83% of official task scores reproduce within half a point). At unit length, Banking77 accuracy falls for all 37 models and TweetSentimentExtraction accuracy rises for 35. In the seven-task classification ranking, Kendall's $\tau_b$ is 0.955 and 715 model pairs swap order. Thirty of the 37 models fall, by up to 58 places, and six of the seven that rise are static word-embedding models; the best-ranked of the 37 is 79th. In a 115-model subset, 34 of 37 rank changes keep their sign at ten times unit length and 21 at one tenth. On the Polish suite (30 models re-scored), $\tau_b$ is 0.928, supportive only, as just 76% of official scores reproduce. Standardising features before the probe makes it invariant to global scale; its scores are a median 0.37 points below the official probe's. Users should check whether each model normalises its output.

---


### 103. [Warrant: The Wearable as Judge for Depth-Based Stress and Craving Sensing](https://arxiv.org/abs/2612.23822)

**<font color=#1a73e8>作者：</font>** Harshit Sharma, Asif Salekin  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Depth cameras could monitor stress and craving in people recovering from opioid use disorder (OUD), in inpatient care and at home, without identifiable color video or a worn sensor. The task is hard: internal-state effects are subtle and person-dependent, while body shape and position dominate each frame. On a new synchronized depth-wrist corpus of 71 participants (22 with OUD, 49 controls), frozen depth models from different pretraining families detect both states but disagree: the best model varies across people, and depth alone cannot select it. A wrist sensor can be worn during enrollment but not at deployment, making it privileged information, yet distilling its predictions into depth does not help: all six distillation methods we test score below the best depth model they distill into. We introduce Warrant, which uses the wearable as a judge instead. During one unlabeled enrollment block, it weights each frozen depth model by how closely its ranking of the person's windows matches the wearable's. Enrollment is closed-form and training-free; deployment uses depth alone. We show that, under independent sensor errors, each model's agreement with the wearable is its agreement with the true state times a shared factor, so a weaker wearable shrinks the weights without reordering them in expectation. Warrant reaches 0.749 AUC for stress and 0.847 for craving, outperforming all six distillation methods on both tasks and all nine ensemble baselines for stress.

---


### 104. [Tomori: Constraining Sparse-view Tomography with Geometry-preserving Gaussian Refinement](https://arxiv.org/abs/2612.23843)

**<font color=#1a73e8>作者：</font>** Linrui Dai, Jinxiu Liang, Chu Zhou 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Unlike RGB imaging, transmissive modalities such as X-ray CT provide no occlusion or depth-ordering cues for localizing scene structure. Under sparse views, reconstruction becomes severely under-constrained, since multiple primitive configurations are equally consistent with the observed projections. We observe, however, that these same sparse projections preserve coarse, low-frequency geometry reliably enough to guide the reconstruction of finer details. Motivated by this observation, we present Tomori, a novel sparse-view CT framework that distributes modeling capacity across structural granularities through multiple resolution levels. Within this representation, fine-scale primitives are anchored to more reliable coarse parents and progressively refined against band-limited projections of increasing bandwidth. We enforce consistency across scales through cross-level geometric constraints, and preserve this structure during adaptive densification and pruning through dedicated modules. Together, these designs restrict physically implausible primitive configurations without reliance on occlusion cues, dense-view measurements or data-driven priors. Across synthetic and captured scenes under multiple scanner geometries, Tomori achieves statistically significant performance gains, suppressing sparse-view artifacts while preserving fine structural detail.

---


### 105. [Motion Before Appearance: Synthetic Motion Pretraining for Multi-Frame Tiny Object Perception](https://arxiv.org/abs/2612.23846)

**<font color=#1a73e8>作者：</font>** Youssef Beshir, Youssef Korny, Vithurshan Suthakar 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Tiny-object perception in video is limited by weak single-frame appearance and scarce temporal annotations. We introduce Motion Before Appearance (MBA), an architecture-agnostic pretraining principle and framework that teaches standard video backbones how tiny objects move before adapting to their appearance. An online generator produces grayscale clips in which moving targets and camera-locked distractors share one appearance distribution, making motion the discriminative cue; a disposable CenterNet-style head supervises localization and multi-lag association, and only the backbone weights transfer downstream. Applied to MViTv2-S and Slow-R50, continuing Kinetics-400 pretraining with MBA raises DUST detection AP by 8.00 points, MIST-Hard segmentation mIoU by 2.78 points, and ITSDT-15K detection mAP$_{50}$ by 2.57 points, and MBA outperforms supervised and self-supervised Kinetics-400 initializations in all but one architecture-matched comparison. Frozen-feature probes further show that MBA backbones encode velocity far more strongly than Kinetics-400 initializations, both under held-out synthetic shapes and backgrounds and on MIST benchmark data. Code and pretrained checkpoints will be made publicly available.

---


### 106. [ReliMVTON: Multi-View Virtual Try-On via Target-Conditioned View Reliability](https://arxiv.org/abs/2612.23853)

**<font color=#1a73e8>作者：</font>** Quyen Nguyen Duc, Phuong Dam, Minh Son Hoang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recent diffusion-based virtual try-on methods have made rapid progress, yet they still rely on restrictive garment inputs: a single frontal image or, at most, a predefined front-back pair. These settings fall short in realistic multi-view scenarios, where garment views can be unordered, incomplete, variable in number, and unevenly relevant to the target pose. We study a more general multi-view virtual try-on setting, in which the model synthesizes a try-on image from a variable-size set of available garment views. The central challenge is view reliability: identifying which regions from which views should guide generation. We introduce ReliMVTON, a reliability-aware diffusion framework for this more general multi-view setting. Rather than uniformly aggregating all garment views, ReliMVTON predicts target-conditioned reliability heatmaps for each view and regularizes them with weak correspondence cues. The resulting reliability maps guide both global semantic fusion and spatial multi-view attention inside the denoising network, enabling selective use of complementary garment evidence while suppressing target-irrelevant view features. On DeepFashion, ReliMVTON reduces paired/unpaired FID from 6.65/8.79 to 4.76/7.70, showing clear gains over the strongest multi-view baseline. It also achieves strong results on VITON-HD and DressCode, suggesting that view-reliability modeling improves multi-view synthesis while preserving competitiveness in single-view try-on.

---


### 107. [ReasAtlas: Shared Expositions as a Representation for Mathematical Knowledge](https://arxiv.org/abs/2612.23854)

**<font color=#1a73e8>作者：</font>** Chenyi Li, Zaiwen Wen  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Mathematical knowledge is developed through expositions that organize definitions, theorems, and algorithms around related mathematical objects. Such organization situates individual statements within broader mathematical contexts and can serve as a representation of mathematical knowledge. We introduce ReasAtlas, which organizes mathematical knowledge from heterogeneous sources within a shared hierarchical exposition. Each statement can consolidate formulations across sources while preserving their source-specific content and provenance throughout structural revisions. The hierarchy provides each statement with a primary organizational context, while relations and cross-topic links capture mathematical connections beyond the primary hierarchy. To build this representation, ReasAtlas aligns source-local expositions, retrieves relevant regions of the shared organization, and uses source context to place new statements and revise the structure. The resulting atlas provides a shared organizational context for locating and retrieving mathematical knowledge across sources. Its hierarchy also identifies mathematical neighborhoods in which relevant statements must be distinguished from nearby alternatives. We introduce information-calibrated margin cross-entropy (IC-MCE), which uses shared ancestry to strengthen these comparisons during training while the resulting encoder operates on statement text alone at inference time. Our evaluation examines whether shared exposition can support both the localization of mathematical knowledge and the learning of retrieval representations, while also assessing the mathematical coherence of the resulting topic organization. ReasAtlas is available at this https URL.

---


### 108. [Factorized Fast Memories for Linearizing Vision Transformers](https://arxiv.org/abs/2612.23861)

**<font color=#1a73e8>作者：</font>** Yuxin Mao, Yuting He, Zhen Qin 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Linearizing pretrained Vision Transformers into test-time training (TTT) layers replaces softmax attention with fast memories updated on the current image. A single fast memory superimposes the associations of all patches, so queries from different regions retrieve similar responses, while replicating complete fast learners repeats feature adaptation for every copy. Since the adapted feature map describes the whole image, we propose Factorized Fast Memories (FFM), which factorize a fast learner into one image-adaptive feature map shared within each head and multiple bank-specific associative states. Each additional bank adds only an associative matrix and reuses query features computed once. Learned write assignments distribute patches across banks and summarize each bank's keys into an image-dependent address, through which each query reads a content-based mixture of banks. The same assignments define bank-level relational distillation, which aggregates teacher attention into query-to-bank targets that supervise these reads. Memory computation remains linear in token count for a fixed bank count and feature dimension. By linearizing pretrained Transformers, FFM achieves 72.19/79.41/81.32% top-1 accuracy on DeiT-T/S/B, reduces DiT-XL/2 FID from 3.21 to 2.40, and reaches 0.74 on GenEval benchmark.

---


### 109. [Multi-Source Adaptive Fusion for Improving the Explainability of Object Detection Models: A Multi-Criteria Framework for YOLOv8](https://arxiv.org/abs/2612.23862)

**<font color=#1a73e8>作者：</font>** FatemehSadat Seyedmomeni, Mohammad Ali Keyvanrad  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Post-hoc explanations of object detectors face trade-offs among spatial localization, background suppression, and causal faithfulness in multi-object scenes. This study presents an instance-aware explainability framework for YOLOv8, adapting seven classification-oriented methods and integrating five detection-specific explainers across gradient-, activation-, perturbation-, and relevance-propagation paradigms. Two refinements are introduced: Modified FullGrad-CAM++, using a weighted multi-detection objective, and Modified Local Concept Relevance Propagation (L-CRP), using a CRP-guided non-negative post-processing filter. A pixel-wise Adaptive Soft Gate is proposed to fuse Modified FullGrad-CAM++, Modified L-CRP, and Detection-Morphological Fragmental Perturbation Pyramid (DMFPP) after power normalization; it is compared with six baseline fusion strategies. Experiments use YOLOv8s on 100 multi-object images of the person class from Microsoft COCO 2017. Eight metrics assess localization, causal faithfulness, and detection-specific behavior at per-image and per-object levels, with qualitative and runtime analyses. Modified FullGrad-CAM++ improves per-image EBPG from 0.9331 to 0.9836 and Insertion from 0.6046 to 0.6321, while reducing per-object Deletion from 0.1163 to 0.0922. Modified L-CRP improves all eight metrics over standard L-CRP, raising per-image PG from 0.9683 to 0.9970 and EBPG from 0.7475 to 0.8136, while reducing Confidence Drop from 0.1383 to 0.1169. With power normalization, Adaptive Soft Gate achieves the lowest per-object inter-metric variance (0.0363) and per-image d-Min-Subset (0.1372) among evaluated fusion strategies. These findings indicate a more balanced trade-off between localization and causal faithfulness, although evaluation across more classes, datasets, and detector architectures is needed to establish generalizability.

---


### 110. [A trainable world-model environment platform for embodied animal simulation](https://arxiv.org/abs/2612.23869)

**<font color=#1a73e8>作者：</font>** Chenxi He  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Current animal simulators lock environmental interactions and sensory physics inside simulator-specific, prewritten modules that do not scale with empirical data or transfer across simulators and physical media. Here we present a trainable world-model environment platform across six worm, fly and fish simulation systems with each simulator's neural circuits and motor controllers held fixed. The platform operates either as a live solver-stage feedback module coupled to a host body integrator or as a solver-free dynamics engine. Broader platform training coverage cuts 60-s held-out worm rollout speed error by 96%. Learned operators also reduce held-out load prediction error by 42-94% relative to nearest-neighbor lookup. Evaluated against recorded worms and flies across unseen environments, platform-coupled simulations reduce multi-trait squared errors by up to 89% and match real animals more closely than unmodified simulators achieve in their native environments. A single tangential-contact operator trained on NeuroMechFly cuts clearance error by 95% and transfers zero-shot to flybody with 34% lower clearance error. Learned force and sensory models reproduce cross-medium neural-knockout contrasts with over 98% accuracy, capture a 2.3x wet-granular propulsion speedup at 99.8% fidelity, and drive zero-shot connectome stumbling reflexes in MaleCNS with tenfold lower speed error. Coupled to 136-neuron BAAIWorm circuits, solver-free rollouts lower planar head-path RMSE against recorded N2 worms and accelerate execution up to 21.0x over coupled finite elements with remote procedure calls.

---


### 111. [LargeGS: Efficient Gaussian Splatting Training for Large-Scale UAV Scene Reconstruction](https://arxiv.org/abs/2612.23870)

**<font color=#1a73e8>作者：</font>** Lin Chen, Yuhang Guo, Zhenyu Xia 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Aerial surveys acquired by unmanned aerial vehicles (UAVs) can contain thousands of overlapping photographs. Reconstructing a large scene from these images with 3D Gaussian splatting enables interactive inspection from new viewpoints, but training can exceed the memory of a single graphics processing unit (GPU). Keeping appearance parameters and optimizer states in host memory alleviates this constraint at the cost of frequent data transfers and repeated copying. We propose LargeGS, a view-adaptive training pipeline that uses the Gaussians selected for each camera to organize appearance transfers and size temporary rendering buffers. Within this pipeline, a factored spherical harmonic gradient representation allows the host optimizer to update 48 color coefficients per Gaussian from six values per view. During density control, a lineage-based refinement algorithm tracks how Gaussians inherit appearance and rebuilds the higher-order appearance tables only once per refinement event. We evaluated LargeGS on two real UAV surveys from Mill19 and four synthetic configurations from MatrixCity. LargeGS trained 1.53 to 2.11 times as fast as a baseline using the same host offloading policy. Both systems produced similar image quality on held-out views. On Mill19 Building, training time fell from 59.7 to 28.3 minutes while mean peak GPU memory remained below 4.3 GiB. The number of Gaussians selected for individual cameras varied ninefold within this survey, even at a fixed resolution. This variation helps explain why the total population alone cannot predict the communication required for a view. On the larger synthetic aerial scene, LargeGS trained a model with 29.9 million Gaussians on a workstation where GPU-only training ran out of memory, at the cost of higher host memory use than the offloaded baseline.

---


### 112. [Enhancing Slide Presentation Accessibility for Blind and Low-Vision Audiences Through Delay-Buffered Editing](https://arxiv.org/abs/2612.23879)

**<font color=#1a73e8>作者：</font>** Azizul Haque, Jonggi Hong  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Slide presentations are central to classrooms and conferences but remain inaccessible to blind and low vision (BLV) audiences. Presenters rarely describe visual content or announce slide changes, leaving BLV participants with fragmented access. We present a delay-buffered editing approach that trims redundant speech and inserts concise slide descriptions at transition points in recorded presentations, operating within a five-second buffer. An exploratory study showed that trimming filler speech created sufficient space for descriptions and that added descriptions improved comprehension and orientation. Building on these findings, we developed an automated editing pipeline that processes recorded presentation videos and evaluated it with 12 BLV participants. Edited audios improved comprehension (from 50.0% to 88.9%), slide detection (from 16.7% to 100%), and recognition of visual elements, while participants also noted challenges in timing and prosody. These results establish delay-buffered editing as a promising approach for enhancing accessibility of recorded presentations with slides, and suggest design directions for future live deployment.

---


### 113. [Channel-wise Latent Space Decorrelation for 3D Brain MRI Generation](https://arxiv.org/abs/2612.23881)

**<font color=#1a73e8>作者：</font>** Wonyoung Jang, Junho Lee, Youngyoon Choi 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Latent generative models have emerged as a promising framework for high-fidelity 3D brain MRI generation. However, we identify that the high anatomical similarity across subjects causes the encoder to under-utilize the allocated latent capacity. It tends to produce redundant latent representations that reduce the effectiveness of downstream generative training. To address this, we propose DeCo-VAE (Decorrelation VAE), a VAE that improves latent space efficiency by a channel-wise decorrelation approach. Specifically, we introduce two novel regularization losses -- a scale-invariant decorrelation loss and a variance-anchored decorrelation loss -- to encourage the encoder to distribute information more uniformly across channels. Our analysis suggests that the proposed method significantly reduces channel redundancy and improves latent space utilization. Experimental results show that our approach consistently improves both reconstruction fidelity and final 3D brain MRI generation quality, outperforming the state-of-the-art MAISI baseline.

---


### 114. [Control First, Robustness Next: Decoupled Representation Learning for Visual RL Generalization](https://arxiv.org/abs/2612.23883)

**<font color=#1a73e8>作者：</font>** Chanyong Heo, Hyelyn Jeong, Jongchan Park 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Visual reinforcement learning (RL) is promising for real-world problems such as autonomous driving, robotic locomotion, and manipulation, but remains highly vulnerable to visual distribution shifts between training and deployment. Existing methods improve robustness through Q-consistency regularization, masking, and auxiliary objectives, yet most of them follow a coupled representation learning paradigm in which control-oriented and robustness-oriented representation learning are jointly optimized within the same training framework. We argue that this coupled structure can introduce harmful interference between control learning and robustness learning, degrading original-environment control performance and limiting generalization under visual shifts. To address this issue, we propose Separate Then Align Representations (STAR), which reformulates visual RL generalization as a problem of decoupled representation learning. Specifically, we first learn a control-relevant reference representation through online RL under weak augmentation, and then perform an offline post-representation alignment stage that maps strongly augmented inputs back to this reference representation. Experiments on RL-ViGen benchmarks spanning DMControl and Robosuite show that STAR achieves strong generalization under visual distribution shifts while better preserving performance in the original environment than prior coupled approaches. Our project page is available at this https URL

---


### 115. [SmallVoro: Allocating Angular Detail in Power Foam](https://arxiv.org/abs/2612.23892)

**<font color=#1a73e8>作者：</font>** Tianyu Xiong  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> In the Power Foam models we study, a surface cell stores directional color at eight detail sites. Even when nearby sites see almost constant color, a fixed-width dictionary representation stores direction and color indices for every lobe. SmallVoro allocates angular resolution once per cell according to the visible error from reducing its support. Each site keeps its own response around a shared parent color, and a one-lobe site needs no direction index. A tile rasterizer reads the packed labels, evaluates site colors and blends them at the surface hit. On 11 trained Power Foam scenes, the standalone models are 20.05-21.94 times smaller than the original checkpoints at a mean held-out PSNR cost of 0.31 dB. With fixed geometry and a common 5% file-size cap, SmallVoro gains 3.33 dB over eight-lobe product quantization and 0.66 dB over a uniform two-lobe quantizer. When each SmallVoro file must fit within its two-lobe counterpart's actual bytes, it gains 0.32 dB on average. Median savings are 10.0% in live tensors and 1.6% in resident process memory. A separate comparison matches eight-lobe quantization to SmallVoro within 0.1 dB on both validation and test views for four scenes. On those four, eight-lobe quantization uses 1.65-2.00 times the live model memory and 1.09-1.19 times the resident process memory. Across all scenes, median rendering throughput reaches 93% of the original Power Foam viewer.

---


### 116. [Online Continual AI-Generated Image Detection via Residual Expert Adaptation](https://arxiv.org/abs/2612.23897)

**<font color=#1a73e8>作者：</font>** Yabin Wang, Jie Wang, Xiaopeng Hong 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Continual learning is important for AI-generated image detectors as novel generators proliferate. In real-world deployments, detectors should be able to adapt online to a changing mix of images from different generators, yet few continual detectors can do so. To study boundary-free online continual AI-generated image detection, we introduce GenStream, a large-scale benchmark that covers 50 diverse generators and simulates blurry boundaries between successive stages. With only binary labels for supervision, the detector must decide when and how to adapt effectively during a single pass over the stream. We therefore propose RACE (Residual Adaptive Continual Experts), which continuously tracks distribution shifts and incorporates emerging forensic cues through residual expert adaptation. During online learning, RACE compares the forgery-discriminative features from recent images with the active expert's reference distribution. When a persistent shift is detected, RACE automatically creates and trains a lightweight residual expert to correct the predictions of the frozen base detector. At inference, stored expert feature signatures route images to compatible experts without generator identities. Experiments show that RACE improves Final AP over the strongest continual baseline by up to 6.29 points, while retaining only a small replay buffer and incurring minimal parameter overhead.

---


### 117. [Hook First, Play Real: Balancing Personalization and Gameplay Fidelity in Game Video Advertising](https://arxiv.org/abs/2612.23903)

**<font color=#1a73e8>作者：</font>** Ruoxuan Xia, Yiyan Xu, Xinting Hu 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Game video advertising plays an important role in attracting potential players on short-video platforms. Existing rule-based editing approaches preserve gameplay fidelity but offer limited personalization and diversity, whereas directly generating video ads may introduce hallucinated game visuals and mechanics, potentially misleading users. To balance these objectives, we introduce a hybrid generation paradigm that combines personalized generative hooks with authentic gameplay footage, enabling engaging, interest-aligned advertising without compromising gameplay fidelity. To achieve this, we propose GameHook, a hook-centric multi-agent framework that coordinates personalized hook generation and its seamless integration with authentic gameplay. Specifically, GameHook models user preferences at the group level and employs specialized agents to jointly plan ad narratives, generate and refine personalized hooks, and compose coherent audiovisual ads grounded in real gameplay. Furthermore, we develop a two-stage optimization strategy that combines supervised fine-tuning for personalized hook planning with reinforcement learning guided by a reward model trained on 14 million real-world user interaction records. Real-world online A/B experiments demonstrate significant improvements in advertising engagement and game participation, validating the effectiveness of GameHook at industrial scale.

---


### 118. [Rethinking Classical Priors in Deep Microscopy Super-Resolution: A Hypothesis-Driven Analysis](https://arxiv.org/abs/2612.23905)

**<font color=#1a73e8>作者：</font>** Debasish Dutta, Deepjyoti Chetia, Sanjib Kr. Kalita  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Microscopy image super-resolution has increasingly utilized deep learning techniques to address the limitations of diffraction-limited optics and poor signal-to-noise ratios. Recent studies have examined hybrid frameworks that integrate classical approaches, such as deconvolution and denoising algorithms, into deep learning pipelines, driven by their interpretability and grounding in imaging physics. However, the practical effectiveness of these combinations remains unclear. This study critically assesses how classical priors enhance or impede the performance of neural super-resolution models on the SRCACO-2 confocal fluorescence microscopy dataset. Additionally, the study benchmarks standard deep learning architectures (SRCNN, EDSR) in both baseline and hybrid configurations, incorporating priors such as Wiener filtering, Richardson-Lucy deconvolution, and BM3D denoising. Results indicate that while specific priors can slightly improve reconstruction quality, such as by 0.01 dB, under well-aligned degradation models, their simplistic and fixed integration introduces artifacts, suppresses learned features, or misleads the training process. These findings challenge the notion that physics-based preprocessing inherently improves learning-based restoration outcomes. This work also advocates for thoughtful and co-optimized integration strategies, such as learnable priors or plug-and-play modules, specifically designed for microscopy-related degradation and noise types. This study highlights the importance of combining expert knowledge with adaptive learning to develop robust and generalizable super-resolution pipelines for microscopy imaging.

---


### 119. [A mathematical framework to evaluate Artificial Intelligence in science](https://arxiv.org/abs/2612.23914)

**<font color=#1a73e8>作者：</font>** Gennaro Auricchio, Barbara Tarantino, Paolo Giudici 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Predictive accuracy is a standard criterion for evaluating artificial intelligence models in scientific applications. However, accurate predictions on observed data do not necessarily imply consistency with the scientific properties of the underlying phenomenon. We develop a mathematical framework for assessing the response of predictive probability laws to scientifically informed input transformations. The framework combines discrepancies between probability measures with prior information on transformations expected to preserve or alter the underlying phenomenon. We investigate the properties of these discrepancies and establish conditions under which observable changes in predictive distributions yield bounds on their deviation from the underlying conditional laws. We first apply the framework to Galton-board models, for which the probability law is known and has a closed form. We then consider a biological problem, which concerns interactions between drugs and proteins. Structural information about the protein region involved in drug binding is used to define sensitive and invariant transformations for evaluating three predictors. The results reveal differences in structural sensitivity that are not captured by conventional measures of predictive discrimination. In particular, the expected sensitivity ordering is observed in a model trained to mitigate target-related statistical bias, but not in the model achieving the highest predictive discrimination. These findings establish distributional auditing as a complementary approach to evaluating the behaviour of data driven predictors under structurally informed transformations.

---


### 120. [IG-FM: Imputation-Guided Flow Matching for Multivariate Time-Series Generation](https://arxiv.org/abs/2612.23917)

**<font color=#1a73e8>作者：</font>** Ling Cheng, Kexin Wei, Viktor Schlegel 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> High-fidelity multivariate time-series generation requires preserving not only per-channel marginals and temporal dynamics, but also cross-channel dependencies and latent factor structure. We propose IG-FM (Imputation-Guided Flow Matching), a generative flow-matching framework that uses imputation as an auxiliary task. Under the flow matching framework, at each step, a shared flow velocity predictor (analogous to the noise predictor in Denoising Diffusion Probabilistic Models-DDPM) is trained with both an unconditional generation loss and a masked conditional velocity loss. The auxiliary branch randomly masks observed cells across variables and time, conditions on the remaining cells, and predicts the clean-data velocity on the hidden targets, while a detached clean-sample estimate from the unconditional branch is reused as a soft prior. We further introduce bottleneck decorrelation and cross-correlation-map regularization to encourage non-redundant, correlation-aware latent factors. On four public multivariate time-series benchmarks, IG-FM achieves the best result in 14 of 16 headline comparisons, outperforming the strongest baseline with an average reduction of 45.4% in Context-FID, while obtaining the best predictive score on all four datasets and the best correlation score on three of four datasets. Long-horizon, ablation, and feature- and population-level analyses further indicate that the gains are mainly driven by the imputation-guided co-task and extend to temporal, marginal, and cross-channel dependency statistics.

---


### 121. [Accessible Slide Presentation via Intelligent Real-time Editing: Insights from a Wizard-of-Oz Study](https://arxiv.org/abs/2612.23923)

**<font color=#1a73e8>作者：</font>** Azizul Haque, Jonggi Hong  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Live presentations often pose accessibility challenges for blind and low vision (BLV) audiences due to limited verbal references to slide content. We propose a novel approach that introduces a short temporal buffer to the live stream, enabling the removal of redundant speech (such as filler phrases, repetitions, and side remarks) and the insertion of concise slide descriptions in the resulting gaps. To explore the effectiveness of this method, we conducted a Wizard-of-Oz-inspired study using pre-recorded videos that simulate real-time editing using edited presentation videos that included slide numbers, titles, and image descriptions. Four blind participants viewed both edited and unedited versions and shared their experiences in post-task interviews. Participants reported clearer transitions, better comprehension of slide content, and improved ability to mentally visualize slide layouts in the edited condition. We also analyze the types of removable speech and outline key design and technical challenges in building a real-time, automated version of the system. Our findings highlight the potential of near-real-time editing as a lightweight strategy to enhance the accessibility of live spoken content. While the study simulates live accessibility using pre-recorded content, it provides valuable insight into future real-time applications.

---


### 122. [Fuse-to-Imagination: Geometrically Grounded Progressive Spatial Reasoning](https://arxiv.org/abs/2612.23932)

**<font color=#1a73e8>作者：</font>** Haoyu Guo, Zeren Chen, Xiaoya Lu 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multi-view spatial reasoning requires integrating partial observations of a scene and interpreting spatial relationships across viewpoints. Recent work has explored using unified multimodal models (UMMs) to interleave textual reasoning with generated views. However, intermediate views generated directly from partial observations may distort scene geometry or fail to reveal the spatial relationships needed to answer the question, especially when the relevant evidence is spread across input views. We propose METHOD, a geometrically grounded reasoning paradigm that couples progressive scene fusion with task-adaptive viewpoint imagination in UMMs. The model integrates complementary observations into fused scene views, using earlier fused views as context for subsequent fusion steps. When the question calls for a specific viewpoint, the model uses the scene context to imagine a target view from that perspective. It interleaves these visual states with textual planning and interpretation to derive the answer. To internalize this paradigm into UMMs, we construct approximately 31K interleaved reasoning trajectories using a pipeline that plans task-specific camera poses and uses reconstructed 3D geometry to guide view synthesis and verify candidate views. Fine-tuned on these trajectories, BAGEL-7B-MoT achieves a mean accuracy of 47.9 across multiple spatial reasoning benchmarks, an 18.9 relative improvement over the strongest baseline, demonstrating the effectiveness of our paradigm for robust multi-view spatial reasoning.

---


### 123. [An Agent-Assisted Modular Linux Malware Detection Platform Using YARA, eBPF, and Host Telemetry](https://arxiv.org/abs/2612.23934)

**<font color=#1a73e8>作者：</font>** Subhankar Roy, Satya Jyoti Borah  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Linux endpoints are now common in cloud workloads, edge gateways, and developer systems, yet many host defenses still rely on single-source signals and static signatures. This paper presents a modular Linux malware detection platform that combines YARA signature matching, eBPF-based runtime sensing, and host telemetry correlation with an agent-assisted analyst loop. The platform is designed for practical deployment: components can run independently, exchange normalized events, and degrade gracefully when one telemetry source is unavailable. We evaluate the implementation using project-generated evidence artifacts over 67 analyzed samples and NDJSON telemetry streams. The results show complete YARA/ML coverage in the evaluated set, incident outcomes in the correlation-stage 63/67, and low benchmark latency (median 3.2782 ms, p95 15.66 ms for a synthetic benchmark of 50-events). The study also documents operational lessons around feature drift, explainability, and safe human-in-the-loop automation for security operations teams.

---


### 124. [EGRGC: Evidence-Gated Reference Group Consistency for Long-Tailed Deep Metric Learning](https://arxiv.org/abs/2612.23949)

**<font color=#1a73e8>作者：</font>** Zhenyang Niu, Xin Yuan, Yan Yang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Deep metric learning (DML) learns transferable embeddings for unseen-class retrieval; proxy-based objectives optimize efficiently using one learned representative per training class. In class-disjoint long-tailed DML, class-balanced sampling equalizes batch exposure, but proxy estimates and inter-class references still rely on unequal numbers of distinct class observations. Prior approaches rebalance sample influence or regularize proxy structure, but generally do not explicitly separate reference construction from target-specific correction strength. We propose Evidence-Gated Reference Group Consistency (EGRGC), a plug-in regularizer that decouples these decisions. Probabilistic Reference Group (PRG) jointly resamples target and support-eligible provider observations in a fixed pretrained space to estimate target-specific reference composition and chance-adjusted reproducibility. Evidence-Gated Consistency (EGC) forms detached references from moving-average provider proxies, gating one-way correction by reproducibility and target need. Across seven controlled and natural long-tailed settings on CUB, Cars, and Pl@ntNet-300K, EGRGC achieves the best R@1 and MAP@R among the compared methods. Margins over the strongest baseline are $0.44\% \sim 2.63\%$ R@1 and $0.24\% \sim 2.40\%$ MAP@R. Matched factorial ablations show complementary gains from PRG and EGC, while transfer tests yield consistent R@1 improvements across three proxy objectives. These results support decoupling reference construction from use to regularize proxy geometry and improve unseen-class retrieval under unequal class evidence while retaining the base inference network without auxiliary branches at test time.

---


### 125. [Still a Gold Mine: Algorithm-Engineering Case Studies and Open Questions in Computational Statistics](https://arxiv.org/abs/2612.23956)

**<font color=#1a73e8>作者：</font>** Robin Nunkesser  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Fifty years ago, Michael Ian Shamos described statistics as a "gold mine" for applied computational complexity. This perspective argues that AI-assisted mathematical reasoning and agentic research-software engineering have changed how researchers can explore it: they make it practical to connect statistical bottlenecks with established algorithmic ideas, identify promising problems, and test candidate formulations through prototypes at a breadth and pace that would otherwise be difficult to achieve. We present six illustrative proof-of-concept studies, all identified and developed with AI assistance, spanning generalized medians, streaming $Q_n$ estimation, non-negative best-subset regression, Friedman rank-sum distributions, Ising-lattice dynamic programming, and U-statistic variance estimation. The studies apply established algorithmic techniques rather than propose a unified new algorithmic framework. On the tested instances, complete combinatorial methods can be practical, while floating-point arithmetic, finite-tolerance solvers, and exponential state spaces set important limits. A provisional exploratory keyword-based screen of the contemporary literature suggests further problems that may benefit from algorithm-engineering approaches. Eight research targets are presented for further investigation, not as confirmed gaps in the state of the art. The research workflow builds on the AI-assisted research-software and evidence-gating practices described in our prior work. This paper is a perspective and research agenda, not a systematic review or a controlled evaluation of AI's effects. It reports the verification scope and benchmark provenance of each case and identifies questions for further work.

---


### 126. [FlexAvatar++: Reconstructing Animatable Gaussian Head Avatars from a Single Image](https://arxiv.org/abs/2612.23969)

**<font color=#1a73e8>作者：</font>** Cheng Peng, Zhuo Su, Liao Wang 等 14 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Building practical avatar creation systems from casually captured portraits remains challenging, as they must reconstruct photorealistic and animatable 3D head avatars while jointly satisfying identity fidelity, flexible acquisition, efficient creation without per-subject optimization, and real-time animation under limited input observations. To address these challenges, we present FlexAvatar++, a practical single-image avatar creation framework that reconstructs animatable Gaussian head avatars from a casually captured portrait and supports real-time driving on mobile devices. Our key idea is to convert under-constrained single-image reconstruction into better-conditioned multi-view reconstruction through a reconstruction-oriented multi-view synthesizer (RMS), which generates same-expression views under controlled cameras. A feed-forward reconstruction model aggregates these views into a UV-aligned latent representation and decodes a static Gaussian avatar. A lightweight UV-space dynamic branch then predicts position-map-guided expression residuals and decodes dynamic Gaussians for mobile real-time driving. We further build a large-scale hybrid data engine by combining captured 3D data with generated pseudo-4D data under hybrid supervision, improving identity diversity and robust generalization. Extensive experiments show that FlexAvatar++ achieves a strong balance among reconstruction fidelity, single-image usability, cross-identity generalization, and animation efficiency, outperforming existing methods in visual quality, 3D consistency, and real-time drivability. Project page: this https URL.

---


### 127. [Enhancing Trust in Automated Banking: An Explainable Deep Learning Approach to Forged Cheque Signature Verification](https://arxiv.org/abs/2612.23970)

**<font color=#1a73e8>作者：</font>** Gopinath Behera, Vadlamani Ravi  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Signature verification on cheques is still central to how banks confirm a transaction is legitimate. Despite the rise of digital payments, cheques remain common, especially among corporate and institutional users. Manual verification is slow, depends on the reviewer's judgment, and doesn't hold up when banks process large volumes daily. An automated system that produces consistent, explainable decisions would help. This paper presents a two-stage framework for cheque signature verification: detection, then verification. The detection stage uses a YOLO-based object detector trained to locate cheque components (signature, date, payee, legal amount, courtesy amount). One risk with this setup is positional bias: the model learns where a field usually appears instead of what it looks like. To prevent that, we trained on ten cheque layouts with fields in different positions, forcing the model to learn each component's visual and semantic features rather than its typical location. Once a signature is detected, we crop it, convert it to RGB, resize it while preserving aspect ratio, and normalise it using ImageNet statistics. A fine-tuned ResNet50 then classifies it as genuine or forged in a writer-dependent setup. We also apply XAI methods so decisions come with a visual explanation instead of a black-box output.

---


### 128. [ReScene: Editable Cinematic Transfer from a Reference Scene](https://arxiv.org/abs/2612.23980)

**<font color=#1a73e8>作者：</font>** Seunghyun Shin, Sangeyl Lee, Seungho Park 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Cinematic direction is shaped by how visual elements such as actor blocking, camera movement, and color palettes work together to present a scene. In this paper, we formulate cinematic transfer as reusing directing choices to generate scenes with new actors and backgrounds. To this end, we present ReScene, a framework that jointly generates multiple shots using a factorized directing representation extracted from a reference scene. This representation comprises coarse, oriented 3D head and body volumes for each actor, camera trajectories, and shot-level color palettes. To guide generation, we encode actor geometry and camera trajectories in a single guidance video by rendering the volumes against a world-fixed grid, providing distinct actor and camera motion cues. The palettes are converted into color reference images for each shot. The generator combines these visual conditions with target actor and background references to synthesize a new scene. We apply masked attention based on the projected actor volumes to associate each actor reference with its intended regions across shots. The representation also allows users to edit individual directing factors while keeping the other input conditions fixed. Extensive experiments, including user studies, demonstrate the effectiveness of ReScene in transferring cinematic direction while maintaining intended actor assignments across shots and supporting selective editing of directing factors.

---


### 129. [Rethinking Capture for Security-Oriented Provenance](https://arxiv.org/abs/2612.23988)

**<font color=#1a73e8>作者：</font>** Paul Houssel, Omar Anser, Léo Lavaur 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Provenance supports security monitoring and forensics by capturing causal relationships between system objects and representing them as provenance graphs. On Linux, eBPF has become the preferred capture means for provenance, but key design decisions for security-oriented capture remain unsettled: i) where to capture in the kernel execution flow; ii) what kernel hooks to instrument; and iii) how to model objects as graph nodes. We analyze how these choices affect the portability, robustness, performance, and downstream usability of capture systems. We find recurring pitfalls in existing systems, such as unsound graphs due to incomplete node attributes, dangling edges, or kernel objects that cannot be uniquely identified without a patched kernel. From these findings, we derive recommendations for robustly capturing sound and concise graphs: i) capture at the Linux Security Module (LSM) interface, immune to TOCTOU attacks; ii) instrument a curated set of LSM hooks tailored to intrusion detection and forensics; and iii) version objects only on modification and identify them uniquely via an atomic UUID counter. We implement and empirically validate them in RECAP, a configurable LSM-based reference implementation instrumenting 43 LSM hooks. Against state-of-the-art baselines, our recommended design yields sound and $11$--$20\times$ more concise graphs and improves performance by $7.6$--$13\times$ for intrusion detection and by $4\times$ for signature-based forensics, while reducing data loss and imposing similar or lower overhead. We release RECAP and a dataset of graphs captured by its variants and the compared systems in benign and malicious scenarios.

---


### 130. [Separate Changes from Differences: Common-Feature Learning for Multimodal Remote Sensing Change Detection](https://arxiv.org/abs/2612.23991)

**<font color=#1a73e8>作者：</font>** Kan Wei, Jiahui Cui, Enze Zhu 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multimodal change detection is essential for Earth observation yet remains challenging due to pervasive spatial misregistration and domain discrepancies. Existing approaches either address these issues in isolation or struggle to exploit Vision Foundation Models (VFMs) under severe cross-sensor domain shifts. We propose CoReFlow, a unified framework that bridges cross-sensor gaps by coupling common-feature representation learning (CFRL) with bidirectional flow matching. In CoReFlow, a generative reconstruction paradigm with dual modality-specific decoders and a re-encoding consistency loop drives a frozen VFM to distill modality-invariant features during training, while all generative components are discarded at inference, therefore incurring zero additional cost. Furthermore, a mutual flow matching (MFM) module performs symmetric spatial alignment to eliminate single-anchor bias, while a parameter-free similarity-guided token exchange (SGTE) mechanism suppresses pseudo-variations. Experiments on benchmarks covering binary change detection, semantic change detection, and building damage assessment demonstrate that CoReFlow achieves leading performance and strongest resilience to misregistration with a compact parameter footprint and low memory consumption.

---


### 131. [A Geometric and Vertical Assessment of GlobalBuildingAtlas (GBA) Against 3D-BAG in the Netherlands](https://arxiv.org/abs/2612.23994)

**<font color=#1a73e8>作者：</font>** Farnia Ayati, Daniel Khosravi, Abbas Azari  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> The growing availability of large-scale 3D building datasets creates new opportunities for urban analysis and geospatial applications. However, differences in data sources, geometric representations, acquisition times, and height estimation methods make cross-dataset comparisons challenging. This study evaluates the geometric and vertical consistency of the GlobalBuildingAtlas (GBA) against the Dutch 3D BAG dataset in Amsterdam and Utrecht, covering 474,635 reference building records. Geometric agreement is assessed through polygon-based spatial matching and metrics including Intersection over Union (IoU), precision, recall, and F1-score. Matching configurations (one-to-one, many-to-one, one-to-many, and many-to-many) and unmatched features are also examined. Vertical consistency is evaluated using Mean Absolute Error (MAE) and Root Mean Square Error (RMSE). After preprocessing, GBA contains 512,325 buildings, 7.94% more than the 3D BAG reference. The results provide a broader assessment of dataset agreement across geometric representation and building height. Importantly, these comparisons measure inter-dataset agreement rather than independently verified absolute accuracy. The findings demonstrate that building counts or footprint overlap alone are insufficient for evaluating global building datasets. Differences in height definitions, data sources, and temporal coverage must also be considered when assessing their suitability for urban-scale applications.

---


### 132. [Learning After Commitment: Minimax Rates for Irreversible Shortlists Across Related Bandits](https://arxiv.org/abs/2612.24009)

**<font color=#1a73e8>作者：</font>** Guobiao Wang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Staggering irreversible shortlists can reduce minimax regret across related tasks. We consider $m$ bandits with $m$ actions each. Sampling an action more than $L$ times requires first retaining at most $k$ actions for that task. Each observation is a Bernoulli draw with mean affine in an entry of a row-stochastic matrix. We characterize minimax average simple regret uniformly in the budget, cap, list size and tolerance on column sums for a fixed channel. As the excluded fraction $q=1-k/m$ vanishes, staggering commitments can improve regret by a factor of order $\log(1/q)$ under exact column sums. A fixed positive tolerance reduces the largest gain to order $\log\log(1/q)$. With unrestricted column sums the two risks coincide exactly. A multiscale sampling rule attains the staggered rate using only retained actions after commitment. The converse controls how often an adaptive learner can identify columns whose remaining entries are safe to exclude.

---


### 133. [DESPINA: Synthesis of High-Fidelity Planetary Horizon Reconstructions Using DEM-Guided Diffusion](https://arxiv.org/abs/2612.24010)

**<font color=#1a73e8>作者：</font>** Adam Nelson-Archer, Raunak Sarbajna, Christoph F. Eick  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Ground-level horizon imagery is scarce across planetary bodies, making representation-centred approaches attractive for downstream geospatial tasks. We present DESPINA, a geospatial representation system that converts digital elevation models (DEMs) into structured neural embeddings of terrain geometry that condition a diffusion model to produce geometry-preserving, terrain-consistent visual reconstructions for a specified location and view direction.
Our pipeline integrates numeric elevation data (DEMs), structural embeddings (inverse-depth and soft edges), and textual priors, unifying heterogeneous geospatial signals into a shared, metric conditioning space. Using a Stable Diffusion model constrained with ControlNet, we can generate geologically consistent yet texturally diverse horizon datasets. Appearance priors are learned from historical surface photography to capture realistic textures and lighting cues, and geometric validation is performed against DEM-derived skylines and depth structure, independent of photographic training data. Through quantitative evaluation and a pilot qualitative study, DESPINA maintains skyline fidelity and geological boundaries while improving structural similarity relative to an image-conditioned baseline. Although our experiments use lunar DEMs and historical surface photography, the method is domain-agnostic and applicable to Earth, Mars, and other planetary DEMs.

---


### 134. [OFIM: An Optical Flow-Driven Frame Interpolation Model for Infrared-Visible Video Fusion](https://arxiv.org/abs/2612.24024)

**<font color=#1a73e8>作者：</font>** Xinyang Deng, Zeyu Wang, Kedi Lyu  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Infrared-visible video fusion (IVVF) combines infrared thermal information and visible textures into fused videos. However, existing IVVF methods cannot generate fused frames when both source modalities are missing. Directly applying RGB video interpolation faces two challenges: (1) RGB interpolation methods may blur thermal boundaries and oversmooth temporal variations, especially under consecutive frame loss; and (2) fused frames lack unique physical ground truth because their appearance depends on the fusion algorithm. To address these challenges, we propose OFIM, an optical flow-driven frame interpolation model for IVVF. OFIM consists of bidirectional flow candidate construction (BFCC), infrared feature extraction (IFE), and optical flow correction and fused-frame reconstruction (OFF). BFCC derives target-position flows from the bidirectional motion between two known fused frames and propagates their content to construct two candidates, helping preserve the observed fusion appearance. IFE extracts features from the corresponding known infrared frames, providing thermal guidance for flow correction. OFF employs Spatial Mamba to predict corrected sampling flows to the initial flows and blending weights, and uses the corrected flows to reconstruct the missing fused frames. During training, we introduce a self-supervised strategy that regularizes candidate weights with a temporal prior and reconstructs each known frame from the opposite-side candidate, without using fused-frame targets at the missing positions. Experimental results demonstrate state-of-the-art this http URL:this https URL

---


### 135. [Dual-Fovea Retrieval and the Role of Object Scale in Frozen Vision Encoders](https://arxiv.org/abs/2612.24025)

**<font color=#1a73e8>作者：</font>** Binhan Luo, Wenhua Nie, Ching-Wen Ma  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A tight crop can reveal a small object to a frozen encoder or cut a large one in half. Dual-Fovea stores a global view and four crops chosen by weighted coverage, then uses the query to place three new crops in each of 50 shortlisted images. On four ILIAS vision-language tasks a fixed-width variant with 640 code bytes per image outperforms a static 21 KiB grid at the cost of online reads. With equal reranking, the adaptive index leads a five-view wide grid by 6.47 mAP points on tiny targets and trails by 1.49 on large ones. A test on 64 logo queries supports this relative size effect on two encoders, although saliency peaks reproduce the trend. In an exploratory comparison, the adaptive index gains 1.46 and 1.09 points over peaks overall, but the gap on tiny logos nearly vanishes at equal window width.

---


### 136. [PanoTVP: Panorama-Aware Text-Visual Prompt Collaboration for Open Panoramic Segmentation](https://arxiv.org/abs/2612.24028)

**<font color=#1a73e8>作者：</font>** Yitao Zhu, Hang Xu, Xinyuan Liu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Open panoramic segmentation (OPS) trains models on labeled pinhole images and evaluates them on panoramic scenes under an open target vocabulary. Existing methods mainly adapt visual features to latitude-dependent equirectangular projection (ERP) distortion, while their mask classifiers continue to rely primarily on category-name text prompts, leaving localized source-region appearance cues underexploited. Directly transferring pinhole-derived visual prompts is ineffective because they do not capture ERP distortion and may introduce source-category bias when source and target vocabularies differ. We propose PanoTVP, a source-only framework for panorama-aware text-visual prompt collaboration. Its core Text-Visual Prompt Collaboration (TVPC) module uses frozen target-class text embeddings to retrieve source-region visual evidence and incorporates it into mask-classification logits through a compatibility-gated bounded residual, preserving text-based open-vocabulary recognition. Multi-Latitude Panoramic Distortion Synthesis (ML-PDS) generates matched panorama-like views for segmentation training and prompt-bank construction, while Distortion-Consistent Prompt Adaptation (DCPA) enforces structural, prompt-level, and semantic consistency across original and distorted views. To our knowledge, PanoTVP is the first framework to incorporate text-visual prompt collaboration into OPS. Experiments on Stanford2D3D, DensePASS, and Matterport3D demonstrate an average mIoU improvement of 2.40 points over OOOPS and an average Open mIoU of 48.65.

---


### 137. [Think Silently, Zoom-In Out Loud: Hybrid Latent Reasoning for Long-Video Agents](https://arxiv.org/abs/2612.24034)

**<font color=#1a73e8>作者：</font>** Ines Riahi, Abduljalil Radman, Jorma Laaksonen  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Latent reasoning lets multimodal models carry out intermediate reasoning steps in a continuous latent space instead of in written text. Latent visual reasoning methods, however, largely assume that the required evidence is already in the given image or frames. In long videos it often is not: the decisive moment may last only seconds and fall between sampled frames, yet the video agents that zoom in to find it reason entirely in written text. We introduce SilentZoom, an agentic model that thinks silently and zooms out loud: it writes out the reasoning behind each zoom and the decisive evidence, and carries other steps as latent states. In the training trajectories, each reasoning sentence is labelled by its role; a sentence is assigned to latent reasoning only when its role allows it and the base model predicts it with high confidence. After supervised fine-tuning and reinforcement learning with an answer-only reward, SilentZoom improves its base model by 11.1 points on seven long-video and video-reasoning benchmarks. Training on hybrid trajectories also outperforms training on their fully textual counterparts by 1.8 points when a small share of the reasoning is latent. We will release the cleaned and hybrid trajectories of both the training and the held-out split, their sentence labels, and the trained model.

---


### 138. [Certified Capability Identification in Controlled Probabilistic Automata](https://arxiv.org/abs/2612.24038)

**<font color=#1a73e8>作者：</font>** Armita Kazeminajafabadi, Tian Lan, Mohsen Imani 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> A probing agent interacting with a system to decide which of its hidden properties is active often faces constraints that standard active testing ignores. For instance, a probe could become available only after earlier actions establish it, and it may irreversibly destroy evidence that a later decision would need. Despite usual setup with freely repeatable queries, this analysis focuses on identification through action relations within a single realized run. While the information a policy gather may increase indefinitely in expectation, in a single run the necessary evidence may remain unattainable. This highlights a fundamental challenge in the problem's complexity. We capture an agent's knowledge with a controlled probabilistic automaton and make three contributions. First, a stopping rule that declares the target property with a prescribed error rate under any policy. Second, a completion analysis showing that a positive per-run evidence rate suffices to decide, while mutually exclusive irreversible branches make such a rate unattainable for all policies. Third, we formulate worst-case probe planning as a linear program over automaton node-edge visit counts and approximate it with a receding-horizon planner. On a synthetic cyber-defense task, the planner identifies the active capability from fewer probes than strong baselines and adapts as the target property changes.

---


### 139. [ScatterFoam: Relightable 3D Shape Reconstruction of Translucent Objects with Subsurface Scattering on Voronoi Tessellations](https://arxiv.org/abs/2612.24039)

**<font color=#1a73e8>作者：</font>** Yu Fan, Briac Toussaint, Jean-Sébastien Franco 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We present ScatterFoam, a physically-based approach for reconstructing and relighting translucent objects from multi-view images under known point lights. Translucent appearance depends on light scattering inside the material, so an opaque reconstruction mistakes the scattered light for shape, while neural rendering methods learn the appearance without modeling light transport or recovering accurate geometry. ScatterFoam represents the object as a signed distance field on an adaptive centroidal Voronoi tessellation, whose cells both define the geometry and discretize light diffusion inside the object. While the surface forms, the scattered light is a diffusion of the irradiance along the surface cells, and the image loss is back-propagated through this diffusion to the SDF; on the recovered shape, the same cells become the finite-volume mesh of the volumetric diffusion equation, through which a physical material is fitted without any network. Geometry, material and illumination are explicitly separated, so the object is relit under unseen point lights and environment maps without retraining. Experiments show that ScatterFoam recovers surfaces several times more accurate than those fused from relightable Gaussian splatting and generalizes better to new lighting.

---


### 140. [Frequency-Aware Spatial Alignment for Oriented Object Detection in Remote Sensing Images](https://arxiv.org/abs/2612.24041)

**<font color=#1a73e8>作者：</font>** Changyu Gu, Ying Fu, Linwei Chen 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Feature Pyramid Networks (FPNs) are widely used for multi-scale oriented object detection in remote sensing images. In the top-down pathway of FPN, deep semantic features are upsampled and fused with shallow features. This design propagates semantic information, but fine object-boundary cues in deep features can be weakened after repeated downsampling. Shallow features retain rich high-frequency boundary details, yet simply injecting them into the pyramid is not reliable in complex aerial scenes. The main difficulty lies in two aspects: object-boundary details from shallow features can be spatially misaligned with deep semantic responses, and background edges or textures can produce strong high-frequency responses that interfere with object localization. To address these problems, we propose Frequency-Aware Spatial Alignment (FASA), which serves as a plug-in enhancement for FPN. FASA first extracts shallow high-frequency details and uses Deformable Wavelet Alignment to align them under deep semantic guidance. It then applies Semantic Gating to suppress background high-frequency responses without object-level support. Finally, Wavelet-Guided Feature Reconstruction generates enhanced pyramid features from the aligned and filtered high-frequency components. Experiments on DOTA-v1.0, DOTA-v1.5, DIOR-R, and HRSC2016 show that our FASA can consistently improve representative detectors under different settings, validating the efficacy of our approach. The code is made publicly available at this https URL

---


### 141. [Bad Seeds to Faithful Images - Noise Backstepping for Compositional T2I Alignment](https://arxiv.org/abs/2612.24045)

**<font color=#1a73e8>作者：</font>** Hasindu Dewasurendra, Hyun-Soo Kang, Taejoon Kim  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Text-to-image (T2I) synthesis has been revolutionized by diffusion models. However, state-of-the-art (SOTA) like Stable Diffusion still suffers from well-known alignment issues like subject mixing and subject neglect when composing from multi-subject prompts. While recent efforts aim to address these misalignment issues, they remain vulnerable to bad initial noise seeds. We propose ReSeed: a training-free pipeline that improves T2I alignment even under poor initializations, by explicitly modifying the initial latent representation. Alignment failures observed in multi-subject settings can be attributed to cross-attention overlap and inadequate subject semantics, both of which fundamentally stem from a poor initial noise. To this end, ReSeed performs spatial disentanglement on the initial latent to mitigate subject mixing. Our core insight is that diffusion models, despite sub-optimal seeds, can still reliably synthesize individual subjects and their attributes. Accordingly, we introduce a partial denoising scheme to generate early semantic features for individual subjects and attributes. By injecting representative features into the disentangled latent, ReSeed successfully guides the denoising process towards more faithful generations. Extensive experiments demonstrate the superiority of our method compared to existing SOTA approaches.

---


### 142. [PointDPS: Diffusion Posterior Sampling for Point Cloud Inverse Problems](https://arxiv.org/abs/2612.24048)

**<font color=#1a73e8>作者：</font>** Changgyoon Oh, Seonkyu Song, Yuhwan Jeong 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Diffusion posterior sampling solves inverse problems by guiding a pre-trained diffusion prior with a measurement likelihood. For point clouds, however, this formulation breaks down. Permutation invariance and cardinality-changing measurements render the standard element-wise residual ill-defined. We propose PointDPS, an operator-flexible diffusion posterior sampling framework for zero-shot point cloud inverse problems under explicit forward measurement operators. First, a forward-backward decoupled routing strategy fixes the discrete selection as a routing state during differentiation, propagating routing-conditioned measurement gradients through the coordinates retained by a cardinality-changing operator. Second, we define a permutation-invariant measurement likelihood based on the Energy Distance, whose global attraction toward the measurement set and self-repulsion among predicted points encourage well-distributed reconstructions. Experiments on ShapeNet and real-scanned USSPA show strong gains over zero-shot inverse-problem baselines across multiple measurement operators.

---


### 143. [Everyone's a Director: A Trip to the Moon, recreated by 4.8 Million Votes](https://arxiv.org/abs/2612.24058)

**<font color=#1a73e8>作者：</font>** Mehul Agarwal, Gauri Agarwal, Aryaman Jain 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We re-create Georges Méliès' Le Voyage dans la Lune (1902), the first science-fiction film, as two complete short films in which every aesthetic decision is delegated to a human preference ranking. The production runs on FilmArena, our live, task-specific preference leaderboard in which over 4.8 million blind pairwise votes rank 55 generative image and video models across 24 production tasks. For each of the film's fourteen tableaux, a classifier decides what kind of shot it is, and the leaderboard decides which model has earned the right to make it. Version 1 animates human-staged reference frames with each task's top-ranked video model; Version 2 withholds all reference imagery, reconstructing every set, character, and motion from language alone through ranked image and video models. The model behind every shot is chosen by millions of voters who never knew they were directing a film.

---


### 144. [Beyond Structural Preservation: Semantic Representation Alignment for Adversarially Robust Diffusion Image Editing](https://arxiv.org/abs/2612.24065)

**<font color=#1a73e8>作者：</font>** Zhenbang Peng, Jianqi Chen, Jinxi Ye 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Diffusion-based image editors are vulnerable to imperceptible malicious perturbations in the source image, which can trigger an unintended edit or produce semantically implausible content. Existing adversarial-training defenses primarily stabilize the structure of intermediate features or outputs to improve robustness. However, we show that structural preservation alone is insufficient. A model can retain plausible feature structure while misinterpreting object identity, visual attributes, or instruction grounding, a failure we term semantic drift. To address this failure, we propose Semantic Representation Alignment (SRA), a robustness-driven adversarial training method that stabilizes the semantic representations of diffusion models against perturbations. Specifically, we observe that pretrained visual encoders provide a high-quality semantic representation space that faithfully captures semantic drift, enabling direct semantic alignment to reduce this drift. We then project intermediate diffusion features from both the clean- and adversarial-conditioned forward passes into this semantic space and align them with a reference semantic representation. In this way, SRA complements current structure-preserving adversarial training methods by directly addressing the semantic failures that they leave unresolved. Experiments show that SRA at least improves the average CLIP-based editing score by $22.9\%$ and reduces FID and clean-to-perturbed perceptual deviation (LPIPS) by at least $9.1\%$ relative to the current adversarial-training baselines. A separate CLIP-based diagnostic further reports a $43.8\%$ reduction in projected semantic drift within the edit region, directly supporting the intended effect of semantic alignment.

---


### 145. [How Feedback Granularity Shapes Sample Thresholds for Average Precision](https://arxiv.org/abs/2612.24073)

**<font color=#1a73e8>作者：</font>** Binhan Luo, Wenhua Nie, Ching-Wen Ma  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Two logging policies can retain the same number of positive labels on average yet require different sample sizes for the same gain in average precision (AP). We study one ranking of $n$ items learned from $\lfloor cn\rfloor$ independent records. Each record reveals a uniform subset of its $p$ positives, with size $R\ge2$ drawn independently. For fixed $p,c$ and equal item marginals, the minimax ratio of expected AP to optimal population AP tends to $b=2/(p+1)$. The excess over $b$ has order $1/\log n$ for $c\le 1/\mathbb{E}[R(R-1)]$ and $\log\log\log n/\log\log n$ above this threshold. In the latter regime, a deterministic polynomial-time search places dense groups of different sizes in successive rank intervals, guaranteeing excess $\Omega((\log n)^{-1/3})$. We also obtain matching statistical bounds in this regime as the allowed marginal deviation $d$ varies. For fixed $d>0$, counts from one uniformly sampled positive per record attain the optimal excess rate over $b/(1+d)$ for every fixed $c>0$.

---


### 146. [From Label Smoothing to Label Relaxation](https://arxiv.org/abs/2612.24085)

**<font color=#1a73e8>作者：</font>** Julian Lienen, Eyke Hüllermeier  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Regularization of (deep) learning models can be realized at the model, loss, or data level. As a technique somewhere in-between loss and data, label smoothing turns deterministic class labels into probability distributions, for example by uniformly distributing a certain part of the probability mass over all classes. A predictive model is then trained on these distributions as targets, using cross-entropy as loss function. While this method has shown improved performance compared to non-smoothed cross-entropy, we argue that the use of a smoothed though still precise probability distribution as a target can be questioned from a theoretical perspective. As an alternative, we propose a generalized technique called label relaxation, in which the target is a set of probabilities represented in terms of an upper probability distribution. This leads to a genuine relaxation of the target instead of a distortion, thereby reducing the risk of incorporating an undesirable bias in the learning process. Methodically, label relaxation leads to the minimization of a novel type of loss function, for which we propose a suitable closed-form expression for model optimization. The effectiveness of the approach is demonstrated in an empirical study on image data.

---


### 147. [From mentoring to co-creation: research visions for trustworthy data \&amp; AI pipelines from the ADBIS 2025 doctoral consortium school](https://arxiv.org/abs/2612.24091)

**<font color=#1a73e8>作者：</font>** Luis Filipe Campos Cardoso, Bingxiang Chen, Pedro Natanael da Silva 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> This paper reports on the ADBIS 2025 Doctoral Consortium School (DCS), a mentor-supported and collaboration-oriented format that rethinks traditional doctoral consortia through collective problem framing, interdisciplinary exchange, and community building. Its methodology supports the agile identification of timely research challenges and the co-construction of research proposals around a common topic defined by the participants. Structured group work enabled participants to align vocabularies, surface methodological assumptions, negotiate perspectives, and develop shared research visions. The main contributions are the DCS collaborative methodology, TEmporal Multisource Processing for Unified Semantics (TEMPUS), a bias-aware clinical data error-detection agent, and a policy-aware governance layer for federated learning. Together, these contributions promote a view of trustworthy data and AI systems as auditable sociotechnical pipelines integrating data quality, fairness, privacy, human oversight, and governance. The DCS also illustrates the feasibility of research coconstruction within an intersectionally and multidimensionally diverse group spanning institutions, disciplinary and educational backgrounds, graduate-study levels, working cultures, gender, and research experience.

---


### 148. [Smoothed Online Learning with Strongly Convex Losses](https://arxiv.org/abs/2612.24094)

**<font color=#1a73e8>作者：</font>** Hengyi Li, Lijun Zhang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Smoothed online learning (SOL) extends online convex optimization by penalizing the learner for both the hitting cost and the switching cost between consecutive decisions. While strong convexity substantially improves strongly adaptive regret and dynamic regret in standard online learning, whether similar gains remain achievable in smoothed online learning has remained open, in part due to an earlier $\Omega(\sqrt{T})$ adaptive lower-bound claim for strongly convex losses. In this paper, we resolve this question by uncovering a hitting-cost cancellation flaw in that $\Omega(\sqrt{T})$ argument and establish new strongly adaptive and dynamic lower bounds under strong convexity. To match these lower bounds, we design a meta-expert algorithm that adapts movement-penalized exponential weighting to strong convexity. Theoretical analyses show our algorithm attains $O(\log T)$ strongly adaptive regret with switching cost, while a sparse expert variant achieves logarithmic per-round space and computation at the cost of an extra logarithmic factor in regret. Adapting an unbiased random comparator sequence reduction to SOL then lifts these interval guarantees directly to $\widetilde{O}(T^{1/3}P_T^{2/3})$ dynamic regret with switching cost, where $P_T$ denotes the comparator path length.

---


### 149. [SolarJEPA: Multimodal Self-Supervision for Solar Forecasting with Transition Alignment](https://arxiv.org/abs/2612.24096)

**<font color=#1a73e8>作者：</font>** Mengqi Han, Haozhe Cao, Jin Liu 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Short-term solar forecasting requires understanding how cloud dynamics influence subsequent changes in irradiance and photovoltaic power. Although multimodal self supervised learning exploits complementary visual and numerical observations, existing objectives often emphasize visual reconstruction or concurrent modal agreement rather than future solar state transitions. The joint embedding predictive architecture (JEPA) enables predictive learning of state transitions, yet identifying future targets that reflect the causal influence of cloud dynamics remains challenging. Variable delays between cloud evolution and solar responses further introduce supervision noise under fixed temporal correspondence. To address these challenges, we propose Solar Joint Embedding Predictive Architecture (SolarJEPA), a multimodal predictive framework for learning solar state evolution. SolarJEPA conditions latent prediction on cloud dynamics and jointly aligns cloud representations with subsequent solar state transitions, guiding visual learning toward cloud motions relevant to future solar changes. A temporally weighted alignment objective further incorporates nearby cloud and transition pairs, mitigating supervision noise from uncertain temporal correspondence. Experiments on three benchmarks demonstrate the advantages of SolarJEPA across full-modality forecasting, missing-input forecasting, and cross-site transfer.

---


### 150. [RIVEL: Target-Rival Contrast for Open-Vocabulary Audio-Visual Event Localization](https://arxiv.org/abs/2612.24100)

**<font color=#1a73e8>作者：</font>** Seunggyu Jeong, Seong-Eun Kim  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Open-vocabulary audio-visual event localization (OV-AVEL) identifies jointly audible and visible events, including events from classes unseen during training. We present RIVEL, a target-rival localization method that compares segment-level evidence for a retrieved target with evidence from high-scoring non-target alternatives. A temporal decoder maps this comparison to a scalar target-rival contrast score $\tau$, which adjusts the target and background logits. RIVEL achieves a benchmark average (Avg) of 64.1% on OV-AVEBench, improving on the fine-tuned ImageBind baseline reported in the original benchmark by 6.3 percentage points. Under a role-group intervention that swaps the target and rival evidence groups and their role features, the sign of $\tau$ changes from positive to negative for $76.7 \pm 4.4$% of all foreground segments, showing sensitivity to the assignment of target and rival roles. When retrieval is correct, the mean per-video foreground true-positive rates computed from the sign of $\tau$ are statistically equivalent for seen and unseen classes within a $\pm 2$ percentage-point margin. Our gap analysis shows that retrieval and target-conditioned localization both contribute to the seen-unseen gap. An oracle indicator of foreground presence, combined with validation-selected calibration, raises retrieval accuracy from 70.9% to an upper bound of 89.1%, identifying foreground-background detection as the main retrieval bottleneck. When transferred zero-shot from OV-AVEBench to AVE, RIVEL achieves $64.4 \pm 0.5$% accuracy.

---


> [!TIP]
> 当前位于：**101-150**（第 3/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | **101-150** | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-288](./part-06.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
